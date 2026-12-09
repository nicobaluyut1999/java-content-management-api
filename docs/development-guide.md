# Development Guide

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| JDK | 11 (up to 17 works with the Gradle 7.4 wrapper) | CI uses Zulu JDK 11 |
| Gradle | Not required | Use the included wrapper (`./gradlew`) |
| Docker | Optional | Only for `bootBuildImage` |

No external database is needed. SQLite runs embedded and writes to `dev.db` in the project root (git-ignored).

## Configuration

Configuration lives in [`src/main/resources/application.properties`](../src/main/resources/application.properties). Secrets are **never** stored there. They are read from environment variables.

| Setting | Source | Default |
|---|---|---|
| `jwt.secret` | `JWT_SECRET` env var (**required**, ≥ 64 bytes) | none: startup fails if unset |
| `jwt.sessionTime` | property | `86400` seconds |
| `spring.datasource.url` | property | `jdbc:sqlite:dev.db` |
| `image.default` | property | default avatar URL for new users |

Any property can be overridden with standard Spring Boot mechanisms: environment variables (`SPRING_DATASOURCE_URL`), `--key=value` command-line arguments, or a profile-specific `application-<profile>.properties`.

### Generating `JWT_SECRET`

```bash
export JWT_SECRET="$(openssl rand -base64 64 | tr -d '\n')"
```

```powershell
$bytes = New-Object byte[] 64; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
$env:JWT_SECRET = [Convert]::ToBase64String($bytes)
```

Changing the key invalidates every token already issued. Users have to log in again.

## Common tasks

| Task | Command |
|---|---|
| Run the app | `./gradlew bootRun` |
| Run all tests | `./gradlew test` |
| Run one test class | `./gradlew test --tests io.spring.api.ArticlesApiTest` |
| Build a runnable jar | `./gradlew bootJar` → `build/libs/*.jar` |
| Run the jar | `java -jar build/libs/<name>-0.0.1-SNAPSHOT.jar` |
| Build a container image | `./gradlew bootBuildImage --imageName=java-content-management-api` |
| Check formatting | `./gradlew spotlessCheck` |
| Apply formatting | `./gradlew spotlessApply` |
| Regenerate GraphQL types | `./gradlew generateJava` (also runs automatically before compilation) |
| Reset local database | `./gradlew clean` (also deletes `dev.db`) |

On Windows, use `gradlew.bat` instead of `./gradlew`.

## IDE setup

- Import as a **Gradle** project (IntelliJ IDEA or VS Code with the Java extension pack).
- Enable **annotation processing** for Lombok.
- GraphQL types are generated into `build/generated`. If the IDE reports missing `io.spring.graphql.types.*` classes, run `./gradlew generateJava` and refresh the Gradle project.
- To run the app from the IDE, set `JWT_SECRET` in the run configuration's environment.

## Making changes

### Adding a REST endpoint

1. Add or extend a controller in `io.spring.api`.
2. Put business logic in an application service (`io.spring.application`), not in the controller.
3. For reads, add a query method backed by a MyBatis read service and XML mapper. For writes, go through the domain entity and repository.
4. Update `WebSecurityConfig` if the route should be public.
5. Add a `@WebMvcTest` (see `ArticlesApiTest`) and, where SQL changed, a `@MybatisTest` (see `DbTestBase`).

### Adding a GraphQL field

1. Edit `src/main/resources/schema/schema.graphqls`.
2. Build (or run `generateJava`) to regenerate types and `DgsConstants`.
3. Add a `@DgsQuery` / `@DgsMutation` / `@DgsData` method in `io.spring.graphql` that delegates to an application service.

### Changing the database schema

1. Add a new file `src/main/resources/db/migration/V<N>__<description>.sql`. Never modify an applied migration.
2. Update the MyBatis XML mappers in `src/main/resources/mapper`.
3. Run `./gradlew test`. Tests apply all migrations to a fresh in-memory database.

## Testing strategy

| Type | Annotation / base class | Database | Purpose |
|---|---|---|---|
| Unit | none | – | Domain logic (`ArticleTest`, `DefaultJwtServiceTest`) |
| Web slice | `@WebMvcTest` + `TestWithCurrentUser` | – (services mocked) | HTTP contract, security rules, JSON shape |
| Persistence slice | `@MybatisTest` via `DbTestBase` | in-memory SQLite | SQL mappings, query services |
| Integration | `@SpringBootTest` | in-memory / file SQLite | Context wiring, transactions |

Tests activate the `test` profile (`application-test.properties`, in-memory SQLite) where needed. The Gradle `test` task injects a random, per-run `jwt.secret`, so tests never depend on a real key.

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `Could not resolve placeholder 'JWT_SECRET'` at startup | Export `JWT_SECRET` (see above). |
| `WeakKeyException` | `JWT_SECRET` is shorter than 64 bytes. Generate a longer key. |
| Frontend gets 404 on `/api/...` | This API has no `/api` prefix. Point the frontend at `http://localhost:8080`. |
| Stale or unexpected local data | Stop the app and run `./gradlew clean` to delete `dev.db`. |
| Missing generated GraphQL classes in the IDE | Run `./gradlew generateJava` and reload the Gradle project. |
