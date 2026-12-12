# Rules

Stable, stack-agnostic contracts for agents. Load only the rule files that match the task.

## Rule Index

| Rule | Load when | Core focus |
| --- | --- | --- |
| [architecture-invariants.md](architecture-invariants.md) | Creating/restructuring modules, packages, or services | Feature-first layout, acyclic deps, facades, constants, clean-cut refactors |
| [backend-contracts.md](backend-contracts.md) | Designing/modifying backend endpoints or services | Versioned routes, envelopes/errors, middleware-first concerns, pagination, DB lifecycle |
| [telemetry-seams.md](telemetry-seams.md) | Adding/changing transport middleware, logging, or external/AI wrappers | Entry-to-exit logs, trace correlation, caller enrichment, redaction, log sinks |
| [frontend-architecture.md](frontend-architecture.md) | Creating/modifying frontend pages, components, state, or API clients | Four-layer flow, UI state machines, library-first, copy/i18n, 5 UI states, typed errors |
| [cli-and-tui.md](cli-and-tui.md) | Creating/modifying CLI binaries, subcommands, argument parsers, or TUI screens | stdout/stderr separation, exit codes, 4-tier config precedence, library decoupling, RAII terminal restoration, CI compatibility |
| [infra-and-security.md](infra-and-security.md) | Changing Docker/compose/cloud/env/deploy/CLI execution | Env topology, secrets, DB credentials, container hardening, CLI safety |
| [testing-governance.md](testing-governance.md) | Designing/writing/executing tests, evals, or benchmarks | Maturity-tier test depth, clean-room subagent, `/create-test` -> `/qa` -> `/mutate` routing |

## Maturity-Tier Calibration

Every rule checks `PRODUCT.md` for `Maturity Tier` before applying depth:

- **POC:** fastest proof. Keep contracts/boundaries intact; use smoke-level verification.
- **MVP:** core contracts and Critical User Journey (CUJ) seam tests; basic hardening.
- **Production:** full middleware/telemetry/redaction/scale controls and strict QA/mutation gates.

Rules define invariants. Skills define procedure. Roles define ownership.
