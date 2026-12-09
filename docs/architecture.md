# Architecture

This document describes how the Java Content Management API is structured and why. It complements the [README](../README.md#architecture).

## Goals

1. **Keep the domain independent of delivery mechanisms.** REST and GraphQL are two adapters over one application core.
2. **Separate reads from writes (CQRS)** so that each side can use the model that suits it best.
3. **Keep SQL explicit.** MyBatis XML mappers keep every query visible and reviewable. There is no ORM-generated SQL.

## Layers and dependency direction

```mermaid
flowchart LR
    api["api<br/>(REST)"] --> application
    graphql["graphql<br/>(DGS)"] --> application
    application --> core
    infrastructure --> core
    infrastructure --> application
    api -.-> core
    graphql -.-> core
```

| Package | Responsibility | Depends on |
|---|---|---|
| `io.spring.core` | Entities (`User`, `Article`, `Comment`, `ArticleFavorite`, `FollowRelation`), repository interfaces, domain services (`AuthorizationService`, `JwtService` contract) | Nothing framework-specific except Lombok / Joda-Time |
| `io.spring.application` | Use cases: command services (`ArticleCommandService`, `UserService`), query services (`ArticleQueryService`, `CommentQueryService`, `ProfileQueryService`, `TagsQueryService`, `UserQueryService`), DTOs, validation, pagination primitives | `core`, and read-service interfaces implemented in `infrastructure` |
| `io.spring.api` | REST controllers, RealWorld JSON error format, Spring Security configuration, JWT filter | `application`, `core` |
| `io.spring.graphql` | DGS data fetchers and mutations, GraphQL error mapping, current-user helper | `application`, `core`, generated types |
| `io.spring.infrastructure` | MyBatis mappers and repository implementations (write side), MyBatis read services (read side), `DefaultJwtService` | `core`, `application` DTOs |

The domain layer has no dependency on Spring MVC, DGS, or MyBatis. Repository interfaces are declared in `core` and implemented in `infrastructure.repository`. This is the dependency-inversion pattern central to DDD and ports-and-adapters designs.

## CQRS: write path vs. read path

```mermaid
flowchart TB
    subgraph Write["Write path (commands)"]
        direction LR
        W1[Controller / Mutation] --> W2[Command service<br/>+ Bean Validation]
        W2 --> W3[Domain entity<br/>Article.update, new User]
        W3 --> W4[Repository interface]
        W4 --> W5[MyBatis repository + mapper]
    end
    subgraph Read["Read path (queries)"]
        direction LR
        R1[Controller / Data fetcher] --> R2[Query service]
        R2 --> R3[MyBatis read service]
        R3 --> R4[DTOs: ArticleData,<br/>CommentData, ProfileData]
    end
    W5 --> DB[(SQLite)]
    R3 --> DB
```

- **Commands** load or create domain entities, apply behavior (`Article.update` regenerates the slug when the title changes, for example), and persist through repositories. Authorization checks (`AuthorizationService`) run before mutations.
- **Queries** never touch domain entities. Read services return DTOs shaped for the API. Per-user information (`favorited`, `following`) is added afterwards in batch by `ArticleQueryService.fillExtraInfo`, which avoids N+1 lookups per article.
- **List queries in two phases:** first select only the matching article IDs, with filters and pagination applied, then hydrate the full rows for those IDs in one query.

## Request lifecycle (REST)

```mermaid
sequenceDiagram
    participant C as Client
    participant SF as Spring Security chain
    participant JF as JwtTokenFilter
    participant Ctl as ArticleApi
    participant Q as ArticleQueryService
    participant Cmd as ArticleCommandService
    participant Repo as ArticleRepository

    C->>SF: PUT /articles/{slug}  (Authorization: Token ...)
    SF->>JF: doFilterInternal
    JF-->>SF: SecurityContext populated with User
    SF->>Ctl: authorized request (route rule: authenticated)
    Ctl->>Repo: findBySlug(slug)
    Ctl->>Ctl: AuthorizationService.canWriteArticle(user, article)
    alt not owner
        Ctl-->>C: 403 Forbidden
    else owner
        Ctl->>Cmd: updateArticle(article, param)  [@Valid]
        Cmd->>Repo: save(article)
        Ctl->>Q: findBySlug(newSlug, user)
        Ctl-->>C: 200 {"article": {...}}
    end
```

GraphQL requests follow the same path after the security chain, except that DGS dispatches to `@DgsMutation` / `@DgsData` methods instead of a controller.

## GraphQL design

- **Schema-first:** `src/main/resources/schema/schema.graphqls` is the source of truth. The `com.netflix.dgs.codegen` Gradle plugin generates Java types and `DgsConstants` into `io.spring.graphql` at build time.
- **Field-level resolution:** relationships (`Article.author`, `Article.comments`, `Comment.article`, `Profile.articles`, `Profile.favorites`, `Profile.feed`, `User.profile`) are resolved by separate `@DgsData` methods. Each resolver does only its own job, and clients fetch only what they ask for.
- **Local context:** parent resolvers pass data to child resolvers through DGS local context, so nested fields can reuse already-loaded DTOs.
- **Errors:** `GraphQLCustomizeExceptionHandler` maps authentication failures to typed `UNAUTHENTICATED` errors and Bean Validation failures to the schema's `Error` / `ErrorItem` types.

## Pagination

| API | Strategy | Classes |
|---|---|---|
| REST | Offset/limit (RealWorld spec) | `Page` |
| GraphQL | Cursor-based, Relay connection model | `CursorPageParameter`, `CursorPager`, `PageCursor`, `DateTimeCursor`, `Node` |

How the cursor implementation works:

1. The cursor is the article or comment `createdAt` timestamp, serialized as epoch milliseconds (`DateTimeCursor`).
2. `CursorPageParameter` holds the cursor, the direction (`NEXT` for `first`/`after`, `PREV` for `last`/`before`), and a limit (default 20, capped at 1000).
3. The read service queries **`limit + 1`** rows. The extra row only signals whether another page exists, and is then dropped.
4. For `PREV` pages, results are queried in reverse order and then flipped back so that items always come out newest-first.
5. `CursorPager` exposes `hasNext` / `hasPrevious` and the start and end cursors, which the data fetchers map onto `PageInfo`.

Cursor pagination stays stable while new content is inserted, and it avoids the cost of large `OFFSET` scans.

## Persistence

- **Flyway** applies `db/migration/V*__*.sql` on startup. Schema changes are made by adding a new versioned migration, never by editing an applied one.
- **MyBatis** settings (`application.properties`): `map-underscore-to-camel-case`, a custom Joda `DateTimeHandler` type handler, and XML mappers in `src/main/resources/mapper`. `TransferData.xml` holds shared result maps.
- **Transactions:** repository methods that write several tables (an article plus its tags, for example) run inside a transaction. `ArticleRepositoryTransactionTest` checks this.

## Cross-cutting concerns

| Concern | Implementation |
|---|---|
| JSON envelope | `spring.jackson.deserialization.UNWRAP_ROOT_VALUE=true` + `@JsonRootName` on request params; responses are wrapped explicitly |
| Validation | Jakarta Bean Validation on params + `@Validated` services; custom uniqueness validators query the database |
| Error format | `CustomizeExceptionHandler` → `{"errors": {"field": ["message"]}}` with HTTP 422 |
| Date/time | Joda-Time `DateTime`, serialized as ISO-8601 via `JacksonCustomizations` |
| Code style | Spotless + google-java-format |
