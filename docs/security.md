# Security

This document describes the security model of the Java Content Management API, how secrets are handled, and what to harden before a production deployment.

## Authentication model

| Aspect | Implementation |
|---|---|
| Credential storage | BCrypt (`BCryptPasswordEncoder`, Spring Security) |
| Token format | JWT, signed with **HMAC-SHA512** (`jjwt` 0.11) |
| Token subject | User ID (UUID) |
| Token lifetime | `jwt.sessionTime` seconds (default 24h) |
| Transport | `Authorization: Token <JWT>` header |
| Session state | None (`SessionCreationPolicy.STATELESS`) |

```mermaid
flowchart LR
    R[Incoming request] --> H{Authorization<br/>header?}
    H -- no --> AN[Anonymous]
    H -- yes --> V{Signature valid<br/>and not expired?}
    V -- no --> AN
    V -- yes --> U{User exists?}
    U -- no --> AN
    U -- yes --> AU[Authenticated principal<br/>in SecurityContext]
    AN --> RULES{Route rule}
    AU --> RULES
    RULES -- public --> OK[Handler]
    RULES -- authenticated & anonymous --> E401[401]
    RULES -- authenticated & principal --> OK
    OK --> OWN{Ownership check<br/>AuthorizationService}
    OWN -- fail --> E403[403]
    OWN -- pass --> D[2xx]
```

`JwtTokenFilter` never rejects a request by itself. It only sets up the security context when the token is valid. Access decisions are left to the route rules in `WebSecurityConfig` and to ownership checks in the domain.

## Authorization

**Route level** (`WebSecurityConfig`):

| Rule | Routes |
|---|---|
| Public | `OPTIONS *`, `POST /users`, `POST /users/login`, `GET /articles/**`, `GET /profiles/**`, `GET /tags`, `/graphql`, `/graphiql` |
| Authenticated | `GET /articles/feed` and everything else |

**Resource level** (`io.spring.core.service.AuthorizationService`):

- Update or delete an article: the article's author only.
- Delete a comment: the comment's author or the article's author.

**GraphQL:** `/graphql` is open at the route level because one endpoint serves both public and private operations. Each protected resolver calls `SecurityUtil.getCurrentUser()` and raises a typed `UNAUTHENTICATED` error when there is no principal. Ownership is checked with the same `AuthorizationService` used by REST.

## Secret management

The JWT signing key is read **only** from the `JWT_SECRET` environment variable:

```properties
jwt.secret=${JWT_SECRET}
```

- If the variable is missing, the application **fails at startup** instead of running with a predictable key.
- The key must be at least **64 bytes** (512 bits) to match HS512.
- Tests receive a random key generated for each Gradle run (`build.gradle`), so no key of any kind is committed.

> **Rotation notice:** earlier revisions of this codebase (and the upstream project it derives from) committed a JWT signing key in `application.properties`. That key is in public Git history and must be treated as compromised. Never reuse it. Any deployment that ran with it should generate a new key; all tokens issued under the old key then stop working. Removing the key from the current files does not remove it from Git history, and rotating it is the only real fix.

Recommended handling in deployed environments: inject `JWT_SECRET` from a secret manager (GitHub Actions secrets, Kubernetes Secrets, AWS Secrets Manager, Vault, etc.). Never put it in a Dockerfile, image layer, or committed `.env` file.

## Deliberate design decisions

| Decision | Rationale |
|---|---|
| CSRF disabled | Authentication uses a header token, not cookies, so browsers do not attach credentials automatically. |
| CORS `*` with credentials disabled | Lets any RealWorld frontend talk to this demo API. Bearer tokens are sent explicitly, not as cookies. |
| Invalid tokens treated as anonymous | Public endpoints keep working with a stale token. Protected endpoints still return 401. |

## Known limitations

- No token revocation, logout, or refresh tokens. A stolen token stays valid until it expires.
- No rate limiting or account lockout on `/users/login`.
- No password-strength policy beyond "not blank".
- `GET /articles/**` is public, so drafts or private content would need a new model and rules.
- SQL debug logging is enabled for MyBatis mappers in `application.properties`. Turn it down outside local development.

## Production hardening checklist

- [ ] Provide `JWT_SECRET` from a secret manager. Rotate it periodically and after any suspected exposure.
- [ ] Restrict CORS `allowedOrigins` to known frontend domains.
- [ ] Serve only over HTTPS (TLS at the load balancer or the app).
- [ ] Add rate limiting on authentication endpoints.
- [ ] Shorten the token lifetime and add refresh tokens if sessions need to last longer.
- [ ] Lower log levels (`logging.level.io.spring.infrastructure.mybatis.*`).
- [ ] Disable `/graphiql` in production, or put it behind authentication.
- [ ] Consider GraphQL query depth and complexity limits.
- [ ] Move to a managed relational database with least-privilege credentials, supplied through environment variables.
- [ ] Enable dependency vulnerability scanning (Dependabot, OWASP Dependency-Check) and keep Spring Boot on a supported line.

## Reporting a vulnerability

Please do not open a public issue for security problems. Contact the maintainer, [@nicobaluyut1999](https://github.com/nicobaluyut1999), privately through GitHub.
