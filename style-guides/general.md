---
trigger: model_decision
description: Coding best practices that must be followed after planning stage - this includes implementation rules for frontend. backend. infra. cli execution, modularity, api structure and packaging.
---

## Code Style

### Modularity
- No hardcoding. Constants defined at top of file.
- No hardcoded heuristics, keyword decision trees, or simulated metrics in production. Derived values must come from real data aggregates or an explicit model call.
- Shared constants go in config — sensitive values in `.env`, non-sensitive in `config.yaml`
- Modular structure always. One responsibility per module. Boundaries, not line counts, decide when code splits into files. Keep cohesive code in one file even when it grows large.
- Never use TypeScript `any` — if types get complex, define them explicitly. `any` is treated the same as a hardcoded secret: flag it, fix it

### Architecture & Package Layout
- Organize code by feature or domain first, not by layer or type. Co-locate each feature's handler, DTO, and route declarations.
- Ban catch-all packages named `models`, `services`, `handlers`, `common`, or `helpers`. A package that cannot be named after a single domain is a catch-all.
- Shared infrastructure lives in leaf packages (for example a `platform` directory: database, storage, LLM clients, rate limiting, serialization). Leaves depend on nothing above them.
- Imports flow one way: entry point → feature → leaf. A leaf package never imports a feature. A feature never imports another feature's handler, service, or repository. Keep the dependency graph acyclic and verify it with a cycle check after each batch.
- The entry point is the composition root. It wires dependencies and mounts routes only. Feature packages never wire themselves or register their own routes.
- Route declarations live in the entry point; handlers and business logic live in their feature files.

### Middleware-First Cross-Cutting Concerns
- From the first commit, put authentication, RBAC, scope or tenant resolution, request tracing, panic recovery, and CORS in global middleware. Do not add them later inside handlers.
- Handlers receive pre-validated, canonical context only. A handler never re-reads a header that middleware already resolved, and never repeats an authorization check.
- Retrieve resolved context through a single accessor (for example `GetScope(c)` or `c.UserContext()`). Never fetch raw jurisdiction or identity headers inside a handler.
- Fail closed. If middleware did not run, the resolved context is empty and the handler denies the request. Never default to an unrestricted context.
- Define and document the middleware order in the composition root.

### Naming & Function Contracts
- File and function names state their behavior exactly. Rename vague names (`api.go`, `helpers.go`, `thing`, `data`) to exact ones (`handler.go`, `repository.go`, `GetProgress`).
- Every function has a concise doc comment directly above it (inputs, execution flow, invariants, return values). No bare, uncommented functions.
- Function logic comments: 1–2 lines preferred, 3–4 lines maximum for complex functions.
- Use one identifier for a service across routes, containers, and code. Service name, container name, and route prefix must match.

### No Shims, No Thin Wrappers, No File-Size Fragmentation
- When promoting a POC to production, delete legacy fallbacks and backward-compatibility shims. Keep one canonical path. No dual routing, no "is legacy present" checks.
- Ban pointer-mutation helpers and pass-through wrappers that only forward a call. Pass clean, immutable structs.
- File size never decides a split. Boundary cleanliness does. Keep cohesive code in one file even when it is long.
- A new file under 100 lines must carry a written defense: an import cycle, a layer boundary, or a generated-file constraint. "Separation of concerns" alone is not a defense.
- When a refactor shrinks a file, fold it into its natural sibling in the same change. Do not leave a small wrapper behind.

### POC → Production Promotion Gate
- No hardcoded heuristics, keyword decision trees, or simulated metrics. Derived values come from real aggregates or an explicit model call.
- Each missing or invalid input field gets its own client-safe message. Never collapse several failures into one generic string.
- Never return raw DB errors, stack traces, or provider details. Map provider failures to a generic retry message.
- Map statuses consistently: validation 400, not found 404, conflict 409, dependency unavailable 503, server failure 500.
- End every change batch with a named verification gate (format, vet, build, test, lint or dead-code check as the stack requires) and a work-log entry when the consuming project keeps one.

### Frontend Structure
- All API and external service calls centralized in `src/services/` — never fragmented across components
- Mock data and static UI data live in `src/data/` — never defined inline in components or individual files
- Components consume data; they do not own or fetch it directly
- Global or shared state in `src/context/` — but only for slow-changing state (auth, theme, user preferences, feature flags). Never use context for frequently-updating state — it causes full subtree re-renders
- Reusable stateful logic extracted to `src/hooks/` when the same logic appears in 2+ components, or when effect/state logic inside a component grows complex enough to obscure what the component renders. Components should read as layout + wiring, not logic

### Backend Structure
- Cross-cutting concerns live in middleware. See Middleware-First Cross-Cutting Concerns above. Handlers receive pre-validated context and parse only endpoint-specific domain arguments.
- Validate all untrusted input at the boundary — middleware for auth, scope, and identity; handlers for endpoint-specific domain arguments. Never trust incoming data.
- Never return raw DB errors or stack traces to the client — sanitize all error responses. See the client error contract under POC → Production Promotion Gate.
- Every list endpoint must have pagination — never return unbounded queries
- Any operation spanning multiple tables must use a transaction — not optional
- One shared DB connection pool per service — never a new connection per request. Use one canonical database; no dual-pool routing or legacy-presence checks in production.
- Graceful shutdown — drain in-flight requests before exiting
- Health check endpoint from day one (`/health` or `/healthz`)
- Structured logging with levels (info / warn / error) — not scattered print statements

### API Standardisation
- Every service has a versioned base path from the first commit: `/api/v1/<service-name>` (e.g. `/api/v1/orchestrator`). Keep one canonical versioned surface; do not leave backward-compatibility shims or dual paths after promotion.
- Route definitions live in the main entry file (`main.go`, `main.py`, etc.) — just the definitions, not the logic. Handlers and business logic live in their own feature files (see Architecture & Package Layout).
- All endpoints across all services return the same response envelope. Success responses use `{ data, meta }`. Failures use a dedicated error envelope (`{ detail, code, ... }`). Do not use `{ data, error, meta }`.
- **Request Tracing & Correlation IDs:** Standardize `X-Request-ID` (or W3C `traceparent`) across incoming requests and propagate downstream in all multi-service calls and logs.
- **Idempotency for Mutating Actions:** Non-idempotent mutations (POST/PUT payments, orders, side-effect triggers) should accept an `Idempotency-Key` header and guard against duplicate execution.
- HTTP status codes must be used consistently across all services — pick a convention and document it. Do not mix `400` and `422` for the same class of error across services

### Package Managers & Environments
- Frontend: always use `pnpm`, never `npm`
- Python: always use `venv` for any Python service or script
- Never install packages globally unless explicitly asked
- Never add a new dependency without explicit approval

### CLI
- Long-running or important commands: `cmd 2>&1 | tee process.log` — output visible live and persisted
- Background processes: `cmd > process.log 2>&1 &` — always capture PID with `echo $!`
- Never chain commands with `&&` without confirming the previous step can be trusted to succeed silently — prefer explicit exit code checks for anything consequential
- Build and install output always redirected to a log file — never let it scroll off with no record

### Security Basics
- Never hardcode secrets, API keys, or credentials — not even in test files
- Never commit `.env` files — always provide `.env.example` with placeholder values
- Never log sensitive values even in debug paths
- Every database must be secured — no open instances

**Database credentials:**
- Redis and Qdrant have no auth by default — always configure passwords explicitly
- Never use default Postgres credentials (`postgres`/`postgres`) — always create a named user with a strong password
- Dev passwords: memorable and project-themed is fine (e.g. `@ProjectName2025!!`) — but still in `.env`, never hardcoded
- Production passwords: proper secrets management, not hardcoded anywhere

### Docker
- Always multi-stage builds — separate build and runtime stages
- Always non-root user in the final image
- Runtime image must be minimal — no build tools, no dev dependencies
- **Never choose base images from internal knowledge** — AI training data includes outdated and vulnerable image tags (e.g. `postgres:15` has known CVEs). Web search for the current stable/LTS tag before writing any `FROM` line. This applies to Dockerfiles and any compose files.

### Infra Files
- Docker Compose files, nginx configs, and other infra files live in `infra/`
- Container names in compose files must match the service name used in route prefixes and code — one name, used everywhere

### .gitignore (Required for Every Project)
Every project must have a `.gitignore` that covers its stack from day one. At minimum:

| Stack | Entries |
|-------|---------|
| Python | `venv/`, `__pycache__/`, `*.pyc`, `.env` |
| Node/Frontend | `node_modules/`, `.env`, `dist/`, `.next/` |
| Rust | `target/` |
| General | `*.log`, `.DS_Store`, `*.env*.local` |

Never commit generated build artifacts, dependency directories, secrets, or log files.


---
