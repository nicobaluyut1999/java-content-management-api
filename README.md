# Java Content Management API

[![Java CI](https://github.com/nicobaluyut1999/java-content-management-api/actions/workflows/gradle.yml/badge.svg)](https://github.com/nicobaluyut1999/java-content-management-api/actions/workflows/gradle.yml)
![Java 11](https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white)
![Spring Boot 2.6](https://img.shields.io/badge/Spring%20Boot-2.6.3-6DB33F?logo=springboot&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-Netflix%20DGS-E10098?logo=graphql&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A Spring Boot backend for a multi-user publishing platform (articles, comments, tags, user profiles, follows, favorites). The same domain is exposed through a **REST API** and a **GraphQL API**. It is built on **Domain-Driven Design**, **CQRS**, and the **Data Mapper** pattern with MyBatis, and is secured with stateless **JWT** authentication through Spring Security.

The API follows the [RealWorld](https://github.com/gothinkster/realworld) backend specification, so any compliant RealWorld frontend can use it as a drop-in backend.

---

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Domain Model](#domain-model)
- [REST API](#rest-api)
- [GraphQL API](#graphql-api)
- [Authentication & Authorization](#authentication--authorization)
- [Database](#database)
- [Design Patterns & Engineering Principles](#design-patterns--engineering-principles)
- [Getting Started](#getting-started)
- [Testing](#testing)
- [CI/CD](#cicd)
- [Security Considerations](#security-considerations)
- [Future Improvements](#future-improvements)
- [Documentation](#documentation)
- [License](#license)
- [Maintainer](#maintainer)

---

## Key Features

- **Two API styles over one domain:** a REST API (Spring MVC) and a GraphQL API (Netflix DGS) share the same application services and domain model.
- **User accounts:** registration, login, profile updates, and BCrypt password hashing.
- **Stateless JWT authentication** through a custom Spring Security filter.
- **Content management:** create, read, update, and delete articles. Slugs are generated from titles, and articles can be tagged.
- **Social features:** follow and unfollow authors, favorite articles, and read a personalized feed of followed authors.
- **Comments** on articles, with ownership-based delete rules.
- **Pagination:** offset/limit for REST. Relay-style **cursor-based pagination** (`first`/`after`, `last`/`before`) for GraphQL.
- **Declarative validation** with Bean Validation and custom constraints (duplicate email, username, and article slug).
- **Consistent error contracts:** `422 Unprocessable Entity` with per-field messages for REST, and typed errors for GraphQL.
- **Versioned schema migrations** with Flyway.
- **Automated tests** at the domain, repository, application-service, and web layers.

---

## Technology Stack

| Category | Technologies |
|---|---|
| **Language** | Java 11 |
| **Framework** | Spring Boot 2.6.3, Spring MVC, Spring Validation (Jakarta Bean Validation) |
| **API** | REST (JSON), GraphQL via [Netflix DGS](https://netflix.github.io/dgs/) 4.9 with schema-first code generation |
| **Security** | Spring Security, JWT (`jjwt` 0.11, HS512), BCrypt password hashing |
| **Persistence** | MyBatis 2.2 (XML mappers), SQL, SQLite, Flyway migrations |
| **Build & Tooling** | Gradle 7.4 (wrapper), Lombok, Joda-Time, Spotless with google-java-format |
| **Testing** | JUnit 5, Spring Boot Test, `@WebMvcTest`, `@MybatisTest`, Mockito, Rest Assured (MockMvc) |
| **CI** | GitHub Actions |

---

## Architecture

The code is organized in layers following DDD ideas. REST and GraphQL are **adapters**: each translates its protocol into calls on the same application layer, so the domain stays the same whichever API is used.

```mermaid
flowchart TB
    Client([Client / Frontend])

    subgraph Adapters["Interface Adapters"]
        REST["REST Controllers<br/><code>io.spring.api</code>"]
        GQL["GraphQL Data Fetchers & Mutations<br/><code>io.spring.graphql</code>"]
        SEC["JwtTokenFilter + Spring Security"]
    end

    subgraph App["Application Layer — io.spring.application"]
        CMD["Command Services<br/>ArticleCommandService, UserService"]
        QRY["Query Services<br/>ArticleQueryService, CommentQueryService, ..."]
        DTO["Read Models / DTOs<br/>ArticleData, ProfileData, ..."]
    end

    subgraph Core["Domain Layer — io.spring.core"]
        ENT["Entities & Aggregates<br/>User, Article, Comment, ArticleFavorite, FollowRelation"]
        REPO["Repository Interfaces"]
        DS["Domain Services<br/>AuthorizationService, JwtService"]
    end

    subgraph Infra["Infrastructure — io.spring.infrastructure"]
        MREPO["MyBatis Repositories<br/>(write side)"]
        READ["MyBatis Read Services<br/>(read side)"]
        JWT["DefaultJwtService"]
    end

    DB[(SQLite<br/>Flyway-managed schema)]

    Client -->|HTTP / JSON| SEC --> REST
    Client -->|POST /graphql| SEC --> GQL
    REST --> CMD & QRY
    GQL --> CMD & QRY
    CMD --> ENT
    CMD --> REPO
    QRY --> READ
    QRY --> DTO
    REPO -.implemented by.-> MREPO
    DS -.implemented by.-> JWT
    MREPO --> DB
    READ --> DB
```

**CQRS in practice:** writes go through domain entities and repository interfaces (`ArticleRepository`, `UserRepository`, ...). Reads skip the domain model: query services call dedicated MyBatis *read services* that return flat DTOs shaped for the API. Each side can then be tuned on its own terms. For example, list queries fetch IDs first, then hydrate the rows in bulk.

For more detail (request lifecycle, pagination internals, package responsibilities), see [docs/architecture.md](docs/architecture.md).

---

## Project Structure

```text
src/main/java/io/spring
├── api/                      # REST adapter (Spring MVC controllers)
│   ├── exception/            # Global exception handling → RealWorld error format
│   └── security/             # Spring Security config + JWT filter
├── graphql/                  # GraphQL adapter (DGS data fetchers, mutations)
│   └── exception/            # GraphQL error mapping
├── application/              # Application services (use cases)
│   ├── article/              # Article commands, params, validators
│   ├── user/                 # User registration/update, validators
│   ├── data/                 # Read-model DTOs
│   └── *QueryService, Cursor*  # Query services and pagination primitives
├── core/                     # Domain model (framework-independent)
│   ├── article/  comment/  favorite/  user/
│   └── service/              # Domain services (authorization rules, JWT contract)
└── infrastructure/           # Technical implementations
    ├── mybatis/mapper/       # Write-side MyBatis mappers
    ├── mybatis/readservice/  # Read-side MyBatis query services
    ├── repository/           # Repository implementations
    └── service/              # DefaultJwtService

src/main/resources
├── application.properties    # Runtime configuration (secrets via env vars)
├── db/migration/             # Flyway migrations
├── mapper/                   # MyBatis XML SQL mappings
└── schema/schema.graphqls    # GraphQL schema (source for DGS codegen)
```

---

## Domain Model

| Aggregate / Entity | Responsibility |
|---|---|
| `User` | Identity, credentials (BCrypt hash), profile (bio, image). Partial updates ignore empty fields. |
| `Article` | Title, description, body, tags. The URL slug is derived from the title and regenerated when the title changes. Tracks `createdAt` / `updatedAt`. |
| `Tag` | Tag value attached to articles (deduplicated per article). |
| `Comment` | Comment body linked to an article and its author. |
| `ArticleFavorite` | A user favoriting an article. |
| `FollowRelation` | One user following another. |

**Business rules** are kept in the domain and application layers, not in controllers:

- Only the **author** of an article can update or delete it (`AuthorizationService.canWriteArticle`).
- A comment can be deleted by its **author** or by the **author of the article** it belongs to (`AuthorizationService.canWriteComment`).
- Email, username, and article slug must be **unique**. Custom Bean Validation constraints enforce this before persistence (`@DuplicatedEmailConstraint`, `@DuplicatedUsernameConstraint`, `@DuplicatedArticleConstraint`).
- The personalized **feed** contains only articles by authors the current user follows.

---

## REST API

The base URL is `http://localhost:8080` (no `/api` prefix). Request and response bodies use the RealWorld root-wrapped JSON format (`{"user": {...}}`, `{"article": {...}}`).

| Method | Endpoint | Auth | Description |
|---|---|:---:|---|
| `POST` | `/users` | – | Register a new user |
| `POST` | `/users/login` | – | Log in, returns a JWT |
| `GET` | `/user` | ✔ | Get the current user |
| `PUT` | `/user` | ✔ | Update the current user |
| `GET` | `/profiles/{username}` | optional | Get a profile |
| `POST` / `DELETE` | `/profiles/{username}/follow` | ✔ | Follow / unfollow a user |
| `GET` | `/articles` | optional | List articles; filter by `tag`, `author`, `favorited`; page with `offset`, `limit` |
| `GET` | `/articles/feed` | ✔ | Articles from followed authors |
| `POST` | `/articles` | ✔ | Create an article |
| `GET` | `/articles/{slug}` | optional | Get an article |
| `PUT` | `/articles/{slug}` | ✔ (author) | Update an article |
| `DELETE` | `/articles/{slug}` | ✔ (author) | Delete an article |
| `POST` / `DELETE` | `/articles/{slug}/favorite` | ✔ | Favorite / unfavorite |
| `GET` | `/articles/{slug}/comments` | optional | List comments |
| `POST` | `/articles/{slug}/comments` | ✔ | Add a comment |
| `DELETE` | `/articles/{slug}/comments/{id}` | ✔ (owner) | Delete a comment |
| `GET` | `/tags` | – | List all tags |

**Status codes:** `200 OK`, `201 Created` (registration, new comment), `204 No Content` (deletes), `401 Unauthorized`, `403 Forbidden` (not the owner), `404 Not Found`, `422 Unprocessable Entity` (validation errors).

### Example: register, then create an article

```bash
# Register
curl -s -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"user":{"username":"jane","email":"jane@example.com","password":"change-me"}}'
# → 201 {"user":{"email":"jane@example.com","username":"jane","bio":"","image":"...","token":"<JWT>"}}

# Create an article with the returned token
curl -s -X POST http://localhost:8080/articles \
  -H "Content-Type: application/json" \
  -H "Authorization: Token <JWT>" \
  -d '{"article":{"title":"Hello DDD","description":"Intro","body":"...","tagList":["java","ddd"]}}'
```

Validation error example:

```json
{ "errors": { "email": ["duplicated email"] } }
```

Full endpoint reference with request and response shapes: [docs/api-reference.md](docs/api-reference.md).

---

## GraphQL API

- **Endpoint:** `POST /graphql`
- **Interactive IDE:** `GET /graphiql` (GraphiQL, served by DGS)
- **Schema:** [`src/main/resources/schema/schema.graphqls`](src/main/resources/schema/schema.graphqls)

The schema is **schema-first**: the DGS Gradle code generator turns `schema.graphqls` into Java types and constants (`io.spring.graphql.types`, `DgsConstants`). Resolvers are therefore checked against the schema at compile time.

| Queries | Mutations |
|---|---|
| `article(slug)`, `articles(first, after, last, before, authoredBy, favoritedBy, withTag)`, `feed(...)`, `me`, `profile(username)`, `tags` | `createUser`, `login`, `updateUser`, `followUser`, `unfollowUser`, `createArticle`, `updateArticle`, `deleteArticle`, `favoriteArticle`, `unfavoriteArticle`, `addComment`, `deleteComment` |

Lists are exposed as **Relay-style connections** (`edges { cursor node }`, `pageInfo { hasNextPage hasPreviousPage startCursor endCursor }`), backed by timestamp cursors. Nested fields such as `Article.author`, `Article.comments`, and `Profile.articles` are resolved by dedicated `@DgsData` fetchers.

```graphql
query RecentJavaArticles {
  articles(first: 5, withTag: "java") {
    edges {
      cursor
      node { slug title favoritesCount author { username } }
    }
    pageInfo { hasNextPage endCursor }
  }
}
```

```graphql
mutation {
  createArticle(input: { title: "Hello GraphQL", description: "Intro", body: "...", tagList: ["graphql"] }) {
    article { slug title createdAt }
  }
}
```

Send the same `Authorization: Token <JWT>` header for authenticated operations. A schema visualization is in [graphql-schema.png](graphql-schema.png).

---

## Authentication & Authorization

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtTokenFilter
    participant J as JwtService
    participant R as UserRepository
    participant A as Controller / Data Fetcher

    C->>A: POST /users/login {email, password}
    A->>A: BCrypt matches(password, hash)
    A-->>C: { user: { token: <JWT> } }

    C->>F: Request + "Authorization: Token <JWT>"
    F->>J: verify signature & expiry (HS512)
    J-->>F: subject = userId
    F->>R: findById(userId)
    F->>F: set SecurityContext (stateless)
    F->>A: continue filter chain
    A->>A: AuthorizationService ownership checks
    A-->>C: 2xx / 401 / 403
```

- **Stateless sessions** (`SessionCreationPolicy.STATELESS`). No server-side session state is kept.
- Tokens are signed with **HMAC-SHA512**. The subject is the user ID, and the lifetime is configurable (`jwt.sessionTime`, 24h by default).
- **Route-level rules** in `WebSecurityConfig`: public reads (`GET /articles/**`, `/profiles/**`, `/tags`), public registration and login, everything else authenticated.
- **Resource-level rules** in the domain (`AuthorizationService`) enforce ownership for updates and deletes.
- GraphQL requests pass through the same filter. Resolvers that need a user call `SecurityUtil.getCurrentUser()` and raise a typed `UNAUTHENTICATED` error when there is none.

See [docs/security.md](docs/security.md).

---

## Database

The schema is managed by **Flyway** (`src/main/resources/db/migration`) and applied automatically at startup. SQL lives in **MyBatis XML mappers** (`src/main/resources/mapper`), which keeps queries explicit and reviewable.

```mermaid
erDiagram
    USERS ||--o{ ARTICLES : writes
    USERS ||--o{ COMMENTS : writes
    ARTICLES ||--o{ COMMENTS : has
    USERS ||--o{ ARTICLE_FAVORITES : favorites
    ARTICLES ||--o{ ARTICLE_FAVORITES : "favorited in"
    ARTICLES ||--o{ ARTICLE_TAGS : tagged
    TAGS ||--o{ ARTICLE_TAGS : labels
    USERS ||--o{ FOLLOWS : "follows (user_id → follow_id)"

    USERS { varchar id PK
            varchar username UK
            varchar email UK
            varchar password
            text bio
            varchar image }
    ARTICLES { varchar id PK
               varchar user_id
               varchar slug UK
               varchar title
               text description
               text body
               timestamp created_at
               timestamp updated_at }
    COMMENTS { varchar id PK
               varchar article_id
               varchar user_id
               text body
               timestamp created_at }
    TAGS { varchar id PK
           varchar name }
```

- **SQLite** is used for zero-setup local development (file `dev.db`). Tests use an in-memory SQLite database (`application-test.properties`).
- Primary keys are application-generated **UUIDs**.
- Using another relational database means swapping the JDBC driver and `spring.datasource.*` settings. The MyBatis SQL is mostly portable.

---

## Design Patterns & Engineering Principles

| Pattern / Principle | Where it shows up |
|---|---|
| **Domain-Driven Design** | `core` holds entities, repository contracts, and domain services, with no web or persistence code. |
| **CQRS** | Command services and repositories on the write side. Query services and MyBatis read services that return DTOs on the read side. |
| **Repository** | `ArticleRepository`, `UserRepository`, ... are defined in `core` and implemented in `infrastructure.repository`. |
| **Data Mapper** | MyBatis maps between relational rows and domain objects, so entities stay persistence-agnostic. |
| **Ports & Adapters** | REST and GraphQL are interchangeable adapters over the same application layer. `JwtService` is a port with a `DefaultJwtService` adapter. |
| **Dependency Injection** | Constructor injection throughout (Lombok `@AllArgsConstructor`). |
| **Declarative validation** | Bean Validation plus custom `ConstraintValidator`s for uniqueness rules. |
| **Cursor-based pagination** | `CursorPageParameter`, `CursorPager`, `DateTimeCursor` (fetches `limit + 1` rows to detect further pages). |
| **Schema-first API design** | GraphQL types are generated from `schema.graphqls`. |
| **Centralized error handling** | `@RestControllerAdvice` (`CustomizeExceptionHandler`) and a DGS `DataFetcherExceptionHandler`. |
| **Consistent code style** | Spotless + google-java-format. |

---

## Getting Started

### Prerequisites

- **JDK 11** (the Gradle 7.4 wrapper supports JDK 11 to 17)
- No database installation needed (SQLite is embedded)

### Configuration

| Variable / Property | Required | Description |
|---|:---:|---|
| `JWT_SECRET` | ✔ | HMAC-SHA512 signing key, **at least 64 bytes**. The application will not start without it. |
| `jwt.sessionTime` | – | Token lifetime in seconds (default `86400`) |
| `spring.datasource.url` | – | JDBC URL (default `jdbc:sqlite:dev.db`) |

Generate a key and export it:

```bash
# macOS / Linux
export JWT_SECRET="$(openssl rand -base64 64 | tr -d '\n')"
```

```powershell
# Windows PowerShell
$bytes = New-Object byte[] 64; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
```

### Run locally

```bash
git clone https://github.com/nicobaluyut1999/java-content-management-api.git
cd java-content-management-api
./gradlew bootRun            # Windows: gradlew.bat bootRun
```

Check that it is running:

```bash
curl http://localhost:8080/tags
```

Then open GraphiQL at <http://localhost:8080/graphiql>.

### Run with Docker

The Spring Boot Gradle plugin builds an OCI image with Cloud Native Buildpacks (no Dockerfile needed):

```bash
./gradlew bootBuildImage --imageName=java-content-management-api
docker run -p 8080:8080 -e JWT_SECRET="$JWT_SECRET" java-content-management-api
```

### Use with a frontend

Any [RealWorld frontend](https://codebase.show/projects/realworld) can talk to this API. Point it at `http://localhost:8080` (**not** `/api`).

More setup details, IDE notes, and troubleshooting: [docs/development-guide.md](docs/development-guide.md).

---

## Testing

```bash
./gradlew test
```

The suite covers several layers:

| Layer | Approach | Examples |
|---|---|---|
| Domain | Plain JUnit 5 unit tests | `ArticleTest` (slug generation) |
| Web (REST) | `@WebMvcTest` slices with Rest Assured MockMvc and mocked services | `ArticlesApiTest`, `UsersApiTest`, `CommentsApiTest` |
| Application | `@MybatisTest` against in-memory SQLite | `ArticleQueryServiceTest`, `ProfileQueryServiceTest` |
| Infrastructure | Repository integration tests, transactional behavior | `MyBatisArticleRepositoryTest`, `ArticleRepositoryTransactionTest` |
| Security | JWT generation, validation, expiry | `DefaultJwtServiceTest` |

The Gradle `test` task generates a random, throwaway JWT key for each run, so `JWT_SECRET` is not needed for tests.

Code formatting:

```bash
./gradlew spotlessCheck      # verify
./gradlew spotlessApply      # fix
```

---

## CI/CD

GitHub Actions ([`.github/workflows/gradle.yml`](.github/workflows/gradle.yml)) runs on every push and pull request:

1. Checkout
2. Set up JDK 11 (Zulu)
3. Restore the Gradle cache
4. `./gradlew clean test`

There is no deployment stage at the moment. See [Future Improvements](#future-improvements).

---

## Security Considerations

- **No secrets in source control:** the JWT signing key comes only from the `JWT_SECRET` environment variable. An earlier version of this codebase committed a signing key to `application.properties`. That key is public and **must not be used anywhere**; any environment that used it should rotate.
- Passwords are stored as **BCrypt** hashes, both at registration and when a password is changed.
- CSRF protection is disabled on purpose: the API is stateless and authenticates with a bearer token in a header, not cookies.
- CORS currently allows **all origins** (credentials disabled), which suits a public demo API. Restrict it for real deployments.
- There is no token revocation or refresh flow. Tokens stay valid until they expire.

Details and a hardening checklist: [docs/security.md](docs/security.md).

---

## Future Improvements

- Externalize CORS allowed origins into configuration.
- Add refresh tokens and token revocation.
- Add rate limiting on authentication endpoints.
- Add a PostgreSQL profile and Testcontainers-based integration tests.
- Add foreign-key constraints and indexes (`articles.user_id`, `comments.article_id`, `article_tags`) in a new Flyway migration.
- Publish OpenAPI documentation for the REST API.
- Add Spring Boot Actuator health checks and a container publishing stage to CI.
- Upgrade to Spring Boot 3 / Java 17+ (Jakarta namespace, `SecurityFilterChain` configuration).
- Add `spotlessCheck` and test coverage reporting to CI.

---

## Documentation

| Document | Contents |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Layers, CQRS flow, request lifecycle, pagination internals |
| [docs/api-reference.md](docs/api-reference.md) | REST and GraphQL reference with payloads |
| [docs/development-guide.md](docs/development-guide.md) | Setup, configuration, workflows, troubleshooting |
| [docs/security.md](docs/security.md) | Authentication model, secret management, hardening checklist |

---

## License

Released under the [MIT License](LICENSE).

This project is derived from [gothinkster/spring-boot-realworld-example-app](https://github.com/gothinkster/spring-boot-realworld-example-app) © 2022 Aisensiy and contributors, which is MIT-licensed. The original copyright notice is kept in [LICENSE](LICENSE) as the license requires. The API contract follows the [RealWorld](https://github.com/gothinkster/realworld) specification.

---

## Maintainer

**Nico Baluyut** · [@nicobaluyut1999](https://github.com/nicobaluyut1999)

Repository: <https://github.com/nicobaluyut1999/java-content-management-api>

Issues and pull requests are welcome.
