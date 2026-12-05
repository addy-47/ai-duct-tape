---
description: Cross-stack backend contracts for API versioning, response/error envelopes, HTTP status mapping, middleware-first cross-cutting concerns, request normalization, pagination, and database lifecycle. Read before designing or modifying backend endpoints or services.
---

# Backend API & Service Contracts

Durable standards for HTTP APIs, middleware pipelines, and data boundaries across all backend languages. Check `PRODUCT.md` first for the repository's **Maturity Tier** (`POC` | `MVP` | `Production`) so caching and scale controls match the build tier without compromising security or contract shape.

---

## 1. Service Routing & Versioning

- **Versioned Service Base Path:** Mount every service under a canonical versioned prefix from the first commit: `/api/<service>/v1` (e.g., `/api/orchestrator/v1`, `/api/pipeline/v1`).
- **Single Identifier Everywhere:** Use the exact same `<service>` identifier across route prefixes, container names, configuration keys, and telemetry `service` tags.
- **Composition-Root Route Table:** Declare all routes in the entry point (`main`). Feature modules export handlers and domain logic—never self-registering global routers.
- **Health Endpoint from Day One:** Expose an unauthenticated, lightweight `/health` (or `/healthz`) probe checking process liveness and critical dependency readiness.

---

## 2. Response & Error Envelopes

All endpoints across all services return one of two mutually exclusive top-level JSON envelopes. Never return `{ data, error, meta }` together, and never return bare arrays or unwrapped primitives.

### Success Envelope (`{"data": ..., "meta": ...}`)
- **`data`:** The domain payload—an object for single-resource responses or an array for collections (never nested under `data.items` or `data.details`).
- **`meta`:** Provenance and pagination metadata:
  - `count` (integer): Number of items returned in `data` (`1` for a single object, `0` for an empty list).
  - `cache` (string): `"hit"` | `"miss"` | `"none"`.
  - `request_id` (string): Mirrors `X-Request-Id` so body-only logs retain trace correlation.
  - Pagination (when returning a collection): `limit`, `offset` (or `next_cursor` and `has_more` for cursor pagination), and optional `total`.
  - AI endpoints (optional `omitempty`): `model`, `prompt_version`, `generated_at` (ISO-8601 UTC).
- **CORS Header Exposure:** Explicitly expose `X-Request-Id, traceparent, X-Trace-Id, X-Span-Id, X-Count, X-Cache` via `Access-Control-Expose-Headers`.

### Failure Envelope (`{"error": ...}`)
```json
{
  "error": {
    "code": "INVALID_PARAMETER",
    "message": "one or more parameters are invalid",
    "param": "email",
    "request_id": "req_01J...",
    "timestamp": "2026-01-01T00:00:00Z",
    "details": [
      { "param": "email", "code": "INVALID_FORMAT", "message": "must be a valid email address" }
    ]
  }
}
```
- **`code`:** Stable `SCREAMING_SNAKE_CASE` machine identifier (`AUTH_REQUIRED`, `SCOPE_FORBIDDEN`, `RESOURCE_NOT_FOUND`, `DUPLICATE_CONFLICT`). Clients branch on `code`, never by parsing `message`.
- **Field-Level Validation (`details[]`):** Report every invalid field in one round-trip with its own client-safe message.
- **Strict Sanitization:** Never expose raw SQL errors, stack traces, internal file paths, or upstream provider internals to callers.

---

## 3. HTTP Status Code Mapping

Pick one consistent mapping across every service—never mix `400` and `422` for validation errors across endpoints:

| Status | Meaning & Required Contract |
| :--- | :--- |
| **`200 OK`** | Successful read (`GET`) or synchronous update (`PUT`/`PATCH`). |
| **`201 Created`** | New resource created (`POST`); include a `Location` header pointing to the created resource. |
| **`202 Accepted`** | Asynchronous job queued; return `job_id` and status polling endpoint in `data`. |
| **`204 No Content`** | Successful deletion with empty body. |
| **`400 Bad Request`** | Malformed JSON, missing required field, or parameter validation failure (`INVALID_PARAMETER` / `INVALID_REQUEST_BODY`). |
| **`401 Unauthorized`** | Missing, malformed, or expired credentials (`AUTH_REQUIRED` / `INVALID_TOKEN`). |
| **`403 Forbidden`** | Valid identity lacking required role, scope, or tenant jurisdiction (`ROLE_FORBIDDEN` / `SCOPE_FORBIDDEN`). |
| **`404 Not Found`** | Target resource does not exist (or is hidden by tenant isolation). |
| **`409 Conflict`** | Duplicate unique key, version mismatch, or invalid state transition. |
| **`429 Too Many Requests`** | Rate or quota limit exceeded; include `Retry-After` header. |
| **`500` / `502` / `503`** | Unhandled server fault (`500`) or upstream dependency failure (`502`/`503`) with a generic, sanitized retry message—unless the project's `PRODUCT.md` explicitly defines a custom error-clamping policy. |

---

## 4. Middleware-First Cross-Cutting Concerns

Mount cross-cutting concerns in the composition root in a deterministic pipeline order—never inside individual route handlers:

```text
Panic Recovery → Telemetry (Trace/Request ID) → CORS & Security Headers → Rate Limit → AuthN (Identity) → AuthZ (RBAC/Scope) → Input Normalization → Handler
```

- **Single Canonical Context Accessor:** Middleware resolves identity, roles, and tenant scope once and attaches them to the request context. Handlers retrieve them through a single typed accessor (`GetScope(ctx)`, `TelemetryContextFromContext(ctx)`) and never re-read raw auth/scope headers.
- **Fail Closed:** If authentication or scope middleware did not populate context, the accessor returns empty/unauthorized and the handler denies the request immediately. Never default to unrestricted access.
- **Centralized Input Normalization:** Trim strings, clamp pagination bounds (default `limit`, hard ceiling `max_limit`), coerce query types, and validate schemas at the boundary before business logic executes.

---

## 5. Naming, Idempotency & Data Lifecycle

- **Uniform Naming & Wire Formats:** Enforce one field casing (`snake_case` by default) across all JSON bodies, query params, and path params. Serialize all timestamps as ISO-8601 UTC (`RFC3339`) and expose opaque string IDs (UUID/ULID) rather than raw auto-increment integers.
- **Idempotency Keys on Mutations:** Non-idempotent `POST` endpoints (creating records, triggering side effects, queuing AI jobs) accept an `Idempotency-Key` header and deduplicate retries safely.
- **Mandatory Pagination:** Every collection endpoint enforces bounded pagination (`limit`/`offset` or cursor). Unbounded `SELECT *` list endpoints are forbidden.
- **Transactional Atomicity:** Any write spanning multiple tables or state records executes inside a single database transaction with explicit rollback on error.
- **Single Connection Pool & Graceful Shutdown:** Initialize one shared database/client pool per service at startup (never per-request connections). On `SIGINT`/`SIGTERM`, stop accepting new requests, drain in-flight work within a bounded timeout, and close pools cleanly.