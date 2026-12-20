# Chirpy

Chirpy is a REST API written in Go that implements the backend of a small social messaging service.

I built Chirpy to work through the problems that appear when an HTTP service grows beyond simple request handling: persistent state, authentication, authorization, token lifecycle management, database access, ownership rules, external webhooks, configuration, and consistent API responses.

The application uses Go's standard `net/http` package, PostgreSQL for persistence, `sqlc` for type-safe database access, and JWTs for authentication.

## What It Does

Chirpy supports:

- User registration and authentication
- Password hashing
- JWT access tokens
- Persistent refresh tokens
- Refresh-token revocation
- Authenticated user updates
- Creation and retrieval of short messages ("chirps")
- Author-based chirp filtering
- Ascending or descending chronological sorting
- Ownership-based chirp deletion
- Chirp validation and profanity filtering
- API-key authenticated webhook processing
- Health and administrative endpoints
- Request metrics for the application file server

## Architecture

At a high level, Chirpy separates HTTP handling, authentication concerns, and persistence:

```text
Client
  |
  v
net/http ServeMux
  |
  v
HTTP Handlers
  |
  +------> internal/auth
  |          |
  |          +-- password hashing
  |          +-- bearer-token extraction
  |          +-- JWT validation
  |          +-- refresh-token generation
  |          +-- API-key extraction
  |
  v
sqlc-generated database layer
  |
  v
PostgreSQL
```

The HTTP layer is responsible for translating requests into application operations and returning appropriate HTTP responses. Authentication helpers are isolated under `internal/auth`, while SQL statements are kept under `sql/` and compiled by `sqlc` into Go code under `internal/database`.

This keeps SQL explicit while avoiding handwritten row-scanning and database mapping throughout the HTTP handlers.

## Request Flow

A protected operation such as creating a chirp follows this path:

```text
HTTP request
    |
    v
Decode and validate JSON
    |
    v
Extract bearer token
    |
    v
Validate JWT
    |
    v
Recover authenticated user ID
    |
    v
Execute database operation
    |
    v
Map database result to API response
    |
    v
Return JSON + HTTP status
```

Authorization is enforced separately from authentication where necessary. For example, deleting a chirp requires both a valid JWT and verification that the authenticated user owns the requested chirp.

## Authentication Model

Chirpy uses two token types with different responsibilities.

### Access tokens

Successful login returns a signed JWT containing the user's UUID as the subject. Access tokens expire after one hour and are used to authorize protected API operations.

### Refresh tokens

Login also creates a persistent refresh token. A valid refresh token can be exchanged for a new access token through `/api/refresh`.

Refresh tokens can be explicitly revoked through `/api/revoke`, allowing a session to be invalidated without changing the user's credentials.

This separates short-lived authorization credentials from longer-lived session state.

## Persistence

Chirpy uses PostgreSQL as its persistent data store.

Database schemas and queries live under:

```text
sql/
├── schema/
└── queries/
```

`sqlc` generates the Go database-access layer into:

```text
internal/database/
```

The data model includes users, chirps, and refresh-token state. Chirps reference their owning user through a foreign key, and deleting a user cascades to that user's chirps.

UUIDs are used for entity identifiers.

## API

The application currently exposes the following routes:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/healthz` | Service health check |
| `POST` | `/api/users` | Create a user |
| `PUT` | `/api/users` | Update authenticated user's email/password |
| `POST` | `/api/login` | Authenticate and receive access/refresh tokens |
| `POST` | `/api/refresh` | Exchange a refresh token for a new access token |
| `POST` | `/api/revoke` | Revoke a refresh token |
| `POST` | `/api/chirps` | Create an authenticated chirp |
| `GET` | `/api/chirps` | Retrieve chirps |
| `GET` | `/api/chirps/{chirpID}` | Retrieve one chirp |
| `DELETE` | `/api/chirps/{chirpID}` | Delete a chirp owned by the authenticated user |
| `POST` | `/api/polka/webhooks` | Process authenticated account-upgrade webhooks |
| `GET` | `/admin/metrics` | View file-server request metrics |
| `POST` | `/admin/reset` | Reset users in development mode |

### Filtering and sorting

`GET /api/chirps` accepts optional query parameters.

Filter by author:

```text
GET /api/chirps?author_id=<uuid>
```

Sort newest first:

```text
GET /api/chirps?sort=desc
```

Ascending chronological order is the default.

## External Webhook

`POST /api/polka/webhooks` represents an external service integration.

Webhook requests require an API key. The `user.upgraded` event updates the corresponding user's Chirpy Red status. Unsupported events are acknowledged without changing state.

This endpoint uses API-key authentication rather than user JWT authentication because the caller is another service rather than an authenticated Chirpy user.

## Configuration

Chirpy reads runtime configuration from environment variables.

Create a `.env` file based on `.env.example`:

```env
DB_URL="postgres://postgres:postgres@localhost:5432/chirpy?sslmode=disable"
PLATFORM="dev"
Secret=your_jwt_secret_here
POLKA_KEY=your_api_key_here
```

Do not commit real secrets.

## Running Locally

### Requirements

- Go
- PostgreSQL
- `sqlc`
- `goose` for database migrations

Create a PostgreSQL database named `chirpy`, configure the connection string in `.env`, and apply the migrations under `sql/schema`.

Then run:

```bash
go run .
```

The server listens on:

```text
localhost:8080
```

A simple health check is available at:

```bash
curl http://localhost:8080/api/healthz
```

A healthy instance returns:

```text
OK
```

## Design Decisions

### Standard library HTTP server

Chirpy uses Go's `net/http` rather than a web framework. This keeps routing and request handling explicit and makes the HTTP lifecycle visible instead of hiding it behind framework abstractions.

### Explicit SQL with generated Go bindings

SQL remains visible in the repository rather than being hidden behind an ORM. `sqlc` provides compile-time Go types and generated query methods while preserving control over the underlying SQL.

### Short-lived JWTs plus persistent refresh tokens

Access tokens are deliberately short-lived. Persistent refresh tokens provide session continuity while still allowing server-side revocation.

### Ownership enforced at the API boundary

Possession of a valid JWT proves identity, but it does not automatically grant permission to modify another user's resources. Chirp deletion therefore checks resource ownership independently after authentication.

### Environment-dependent destructive operations

The administrative reset endpoint is restricted to the development platform so that destructive development tooling is not exposed in other environments.

## Current Limitations

Chirpy is a learning and portfolio project rather than a production service.

Areas I would revisit in a subsequent version include:

- Broader automated test coverage
- More consistent handler organization
- Stronger input validation
- Structured application logging
- Centralized middleware for repeated authentication behavior
- Database transaction boundaries where multi-step operations require atomicity
- More explicit configuration validation at startup
- Production deployment and observability

The intent is to preserve this version as a working architectural checkpoint rather than continually rewriting its history. Future iterations can then demonstrate how the design changes as requirements and engineering judgment evolve.

## Tech Stack

- **Go**
- **PostgreSQL**
- **sqlc**
- **JWT**
- **UUID**
- **`net/http`**
- **Goose migrations**
- **Git / GitHub**

## Horizon-01 Integration

This application was originally authored by Timothy Treem as part of the Boot.dev curriculum, with AI-assisted instruction.

- Original repository: https://github.com/tjtreem/Chirpy
- Source commit: `99f9c95`
- Integration date: December 20, 2026

The application is incorporated into Horizon-01 to demonstrate the DevSecOps lifecycle using an existing Go REST API.

The original application logic and Go module identity are preserved at import. The original logo, local credentials, compiled binaries and Git metadata are excluded.

Compilation and existing authentication tests were successfully verified following import.
