---
description: Cross-stack telemetry and structured logging invariants for HTTP middleware, W3C traceparent correlation, two-phase caller enrichment, zero-join downstream/AI sub-spans, PII/secret redaction, and environment-calibrated log sinks. Read before implementing or modifying transport middleware, logging, or external service/AI wrappers.
---

# Telemetry & Observability Middleware

Durable standards for entry-to-exit request observability and downstream event correlation across all backend services. Calibrate sink destinations and sub-span verbosity against the repository's **Maturity Tier** (`POC` | `MVP` | `Production`) in `PRODUCT.md`, while keeping correlation headers and boundary redaction active from the first commit.

---

## 1. Entry-to-Exit Envelope Logging

- **One Canonical Request Log per Request:** Mount telemetry middleware before authentication and routing so every request—including unauthenticated `401`/`403` rejections and panics—produces a single structured JSON log line upon exit.
- **No Scattered Print Logs:** Replace ad-hoc `fmt.Println` / `print` / `console.log` debugging inside handlers with structured, leveled logs (`INFO`, `WARNING`, `ERROR`) bound to the request context.
- **Mandatory Exit Fields:** Every HTTP exit log records:
  - `time` (ISO-8601 UTC), `severity`, `service`, `env`, `event` (`"http_request"`).
  - Correlation IDs: `request_id`, `trace_id`, `span_id`.
  - Request metadata: `method`, `path`, `route` (matched pattern, never raw path alone), `client_ip`, `user_agent`.
  - Outcome metadata: `status_code`, `status_class` (`2xx` | `4xx` | `5xx`), `latency_ms`, `error_code` (when failed), `cache_status` (`hit` | `miss` | `none`), and byte sizes derived from headers or stream counters (never force-buffering streaming payloads just to measure length).

---

## 2. W3C Trace Context & Correlation Propagation

- **Inbound Resolution & Generation:**
  - Resolve `X-Request-Id` (falling back to `X-Correlation-Id`, or generating a new UUID if absent).
  - Parse W3C `traceparent` (`00-<32-hex-trace-id>-<16-hex-parent-span-id>-<flags>`); if missing or malformed, generate a new 32-hex `trace_id`. Always mint a fresh 16-hex `span_id` for the current service hop.
- **Outbound & Response Propagation:**
  - Echo `X-Request-Id`, `traceparent`, `X-Trace-Id`, and `X-Span-Id` on every HTTP response and expose them in `Access-Control-Expose-Headers`.
  - Inject the updated `traceparent` (`00-<trace_id>-<current_span_id>-01`) and `X-Request-Id` into all outbound HTTP/gRPC/queue calls to downstream services.

---

## 3. Two-Phase Identity Enrichment

Because telemetry runs *before* authentication, caller identity is unknown at request entry:
1. **Entry Phase:** Initialize `TelemetryContext` in the request context with correlation IDs, route, method, client IP, `service`, and `env` (loaded from explicit env config—never hardcoded fallback service or project IDs).
2. **Post-Auth Enrichment Hook:** Immediately after authentication and tenant/scope middleware succeed, run an enrichment hook (`EnrichTelemetry`) that updates `TelemetryContext` in place with `user_id` / `customer_id`, `auth_type`, `roles`, and tenant/jurisdiction scope—so both the final HTTP exit log and any downstream sub-spans carry full caller provenance.

---

## 4. Zero-Join Downstream & AI Sub-Span Events

- **Denormalized Child Events:** When a request invokes an LLM, vector store, external API, or background job, emit a structured child event (`event: "ai_trace"` or `"external_call"`) linked via `trace_id` and `parent_span_id` (the HTTP hop's `span_id`).
- **Carry Caller Provenance Forward:** Copy `request_id`, `trace_id`, `user_id`/`customer_id`, tenant scope, and domain correlation IDs (`session_id`, `job_id`, `idempotency_key`) directly onto the child event so incident queries never require cross-log joins.
- **AI Inference Telemetry:** Record `provider`, `model`, `prompt_version`, `cache_hit`, `input_tokens`, `output_tokens`, `cached_input_tokens`, `total_tokens`, `latency_ms`, and `status`.

---

## 5. Boundary Redaction & Truncation

- **Sanitize Before Serialization:** Pass all logged prompts, model responses, query strings, headers, and error messages through a central redaction and length-truncation helper *before* marshaling JSON.
- **Mandatory Strips:** Mask email addresses, phone numbers, authorization headers, cookies, and URL query tokens (`key`, `api_key`, `access_token`, `refresh_token`), and truncate oversized text fields with an explicit `…[truncated]` marker. Never log raw secrets even in `dev` mode.

---

## 6. Environment-Calibrated Sinks

| Maturity / Environment | Log Sink Behavior |
| :--- | :--- |
| **`production` / `prod`** | Write single-line structured JSON strictly to `stdout` (formatted for Cloud Logging, Datadog, or OpenTelemetry collectors). Never write local disk log files in production. |
| **`dev` / `local` (`POC` / `MVP` / `Prod` dev)** | Write structured JSON to `stdout` **and** atomically `tee` lines to a gitignored local JSONL telemetry file (configured via `LOCAL_TELEMETRY_FILE`) so developers and debugging agents can inspect live request and AI traces directly without cloud log access. |