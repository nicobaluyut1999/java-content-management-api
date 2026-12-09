# API Reference

Base URL for local development: `http://localhost:8080`

The REST API implements the [RealWorld API specification](https://realworld-docs.netlify.app/specifications/backend/introduction/). The GraphQL API exposes the same capabilities with cursor-based pagination.

## Conventions

- **Content type:** `application/json`
- **Envelope:** request and response bodies are wrapped in a root key (`user`, `article`, `comment`, `profile`).
- **Authentication:** `Authorization: Token <JWT>`. On endpoints marked *optional*, a valid token adds per-user fields (`following`, `favorited`).
- **Timestamps:** ISO-8601 strings.

### Error format

Validation failures return **422 Unprocessable Entity**:

```json
{
  "errors": {
    "email": ["should be an email"],
    "username": ["duplicated username"]
  }
}
```

| Status | Meaning |
|---|---|
| 401 | Missing or invalid token on a protected endpoint |
| 403 | Authenticated, but not the owner of the resource |
| 404 | Resource not found |
| 422 | Validation failure, or invalid login credentials (`{"message": "..."}`) |

---

## REST endpoints

### Users & authentication

#### `POST /users`: register

```json
{ "user": { "username": "jane", "email": "jane@example.com", "password": "change-me" } }
```

Response **201**:

```json
{ "user": { "email": "jane@example.com", "username": "jane", "bio": "", "image": "https://...", "token": "<JWT>" } }
```

Validation: `username`, `email`, `password` are required; `email` must be valid; email and username must be unique.

#### `POST /users/login`: log in

```json
{ "user": { "email": "jane@example.com", "password": "change-me" } }
```

Response **200**: same shape as registration.

#### `GET /user`: current user · auth required

#### `PUT /user`: update current user · auth required

Any subset of `email`, `username`, `password`, `bio`, `image`. Empty fields are ignored. A new password is BCrypt-hashed before it is stored.

```json
{ "user": { "bio": "Backend engineer", "image": "https://example.com/me.png" } }
```

### Profiles

| Method | Path | Auth |
|---|---|---|
| `GET` | `/profiles/{username}` | optional |
| `POST` | `/profiles/{username}/follow` | required |
| `DELETE` | `/profiles/{username}/follow` | required |

```json
{ "profile": { "username": "jane", "bio": "", "image": "https://...", "following": false } }
```

### Articles

#### `GET /articles`: list · auth optional

| Query param | Description | Default |
|---|---|---|
| `tag` | Filter by tag | – |
| `author` | Filter by author username | – |
| `favorited` | Filter by username who favorited | – |
| `offset` | Items to skip | `0` |
| `limit` | Page size | `20` |

```json
{
  "articles": [
    {
      "slug": "hello-ddd",
      "title": "Hello DDD",
      "description": "Intro",
      "body": "...",
      "tagList": ["ddd", "java"],
      "createdAt": "2026-01-01T10:00:00.000Z",
      "updatedAt": "2026-01-01T10:00:00.000Z",
      "favorited": false,
      "favoritesCount": 0,
      "author": { "username": "jane", "bio": "", "image": "https://...", "following": false }
    }
  ],
  "articlesCount": 1
}
```

#### `GET /articles/feed`: followed authors · auth required

Supports `offset` and `limit`.

#### `POST /articles`: create · auth required

```json
{ "article": { "title": "Hello DDD", "description": "Intro", "body": "...", "tagList": ["java", "ddd"] } }
```

Response **200** `{"article": {...}}`. The slug is derived from the title and must be unique.

#### `GET /articles/{slug}`: fetch · auth optional

#### `PUT /articles/{slug}`: update · author only

Any subset of `title`, `description`, `body`. Changing the title regenerates the slug.

#### `DELETE /articles/{slug}`: delete · author only → **204**

#### `POST` / `DELETE /articles/{slug}/favorite`: favorite / unfavorite · auth required

Returns the updated article.

### Comments

| Method | Path | Auth | Response |
|---|---|---|---|
| `GET` | `/articles/{slug}/comments` | optional | `{"comments": [...]}` |
| `POST` | `/articles/{slug}/comments` | required | **201** `{"comment": {...}}` |
| `DELETE` | `/articles/{slug}/comments/{id}` | comment author or article author | **204** |

```json
{ "comment": { "body": "Great article!" } }
```

### Tags

`GET /tags` → `{"tags": ["java", "ddd"]}`

---

## GraphQL

- **Endpoint:** `POST /graphql` with body `{"query": "...", "variables": {...}}`
- **IDE:** `GET /graphiql`
- **Schema:** [`src/main/resources/schema/schema.graphqls`](../src/main/resources/schema/schema.graphqls)

### Queries

| Field | Arguments | Returns | Auth |
|---|---|---|---|
| `article` | `slug!` | `Article` | optional |
| `articles` | `first, after, last, before, authoredBy, favoritedBy, withTag` | `ArticlesConnection` | optional |
| `feed` | `first, after, last, before` | `ArticlesConnection` | required |
| `me` | – | `User` | required |
| `profile` | `username!` | `ProfilePayload` | optional |
| `tags` | – | `[String]` | – |

### Mutations

| Field | Arguments | Returns |
|---|---|---|
| `createUser` | `input: CreateUserInput` | `UserResult` (`UserPayload \| Error`) |
| `login` | `email!, password!` | `UserPayload` |
| `updateUser` | `changes: UpdateUserInput!` | `UserPayload` |
| `followUser` / `unfollowUser` | `username!` | `ProfilePayload` |
| `createArticle` | `input: CreateArticleInput!` | `ArticlePayload` |
| `updateArticle` | `slug!, changes: UpdateArticleInput!` | `ArticlePayload` |
| `favoriteArticle` / `unfavoriteArticle` | `slug!` | `ArticlePayload` |
| `deleteArticle` | `slug!` | `DeletionStatus` |
| `addComment` | `slug!, body!` | `CommentPayload` |
| `deleteComment` | `slug!, id!` | `DeletionStatus` |

### Pagination

Use `first` + `after` to page forward and `last` + `before` to page backward. Pass `pageInfo.endCursor` (or `startCursor`) from the previous response as the next cursor.

```graphql
query NextPage($after: String) {
  articles(first: 10, after: $after) {
    edges { cursor node { slug title createdAt } }
    pageInfo { hasNextPage hasPreviousPage startCursor endCursor }
  }
}
```

### Examples

Register (union result: handle both the success and the validation-error branch):

```graphql
mutation {
  createUser(input: { email: "jane@example.com", username: "jane", password: "change-me" }) {
    ... on UserPayload { user { username token } }
    ... on Error { message errors { key value } }
  }
}
```

Nested query: an article with its author and first page of comments:

```graphql
query {
  article(slug: "hello-ddd") {
    title
    favoritesCount
    author { username following }
    comments(first: 5) {
      edges { node { id body author { username } } }
      pageInfo { hasNextPage endCursor }
    }
  }
}
```

With curl:

```bash
curl -s http://localhost:8080/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: Token <JWT>" \
  -d '{"query":"{ me { username email } }"}'
```
