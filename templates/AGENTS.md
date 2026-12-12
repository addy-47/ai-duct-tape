# AGENTS.md — <Product or Service Name>

> **Context Router:** Keep this file thin (under 100 lines). It loads on every turn—store only non-obvious repo paths, verification gates, and pointers to `.agents/rules/`. Do not duplicate rules or directory listings the codebase already reveals.

---

## 1. Grounding & Session Continuity

- **Product & Calibration Tier:** Read `PRODUCT.md` first (`Maturity Tier`, `Codebase Mode`, `Critical User Journeys`, and any project-specific overrides).
- **Post-Task Work Log Hook:** After completing any implementation, test, or infra batch, append a concise entry (what changed, exact verification command + result, open blockers) to `work_log.md`.

---

## 2. Key Paths & Non-Obvious Boundaries

| Path | Ownership & Invariants |
| :--- | :--- |
| `PRODUCT.md` | Living product brief, active maturity tier (`POC` \| `MVP` \| `Production`), and non-goals. |
| `docs/specs/` | Authoritative behavioral contracts *(active in Greenfield or spec-driven features)*. Never contradict silently. |
| `work_log.md` | Append-only session and batch ledger for instant resumption across threads. |
| `.agents/rules/` | Installed architectural, contract, and role rules—consult the matching file before acting. |
| `<src-entry-path>` | Composition root: wires dependencies, middleware pipeline, and route table only. |
| `<src-platform-path>` | Leaf infrastructure adapters (`db`, `telemetry`, `llm`, `storage`)—depend on nothing above them. |
| `infra/` | Container definitions, compose manifests, and deployment configs. |

---

## 3. Canonical Verification Gates

Run the repository's deterministic checks in a single batch before closing work—never run incremental per-file compile loops:

- **Format & Lint:** `<exact format & lint command, e.g., pnpm lint | golangci-lint run | ruff check .>`
- **Typecheck & Build:** `<exact build command, e.g., pnpm build | go build ./... | cargo check --release>`
- **Targeted Tests:** `<exact test runner command, e.g., pnpm test | go test ./... | pytest>`

---

## 4. Rule & Skill Routing

Load the matching rule in `.agents/rules/` and invoke the corresponding skill before acting—never guess when a contract applies:

| Activity | Required Rule (`.agents/rules/`) | Primary Skill(s) |
| :--- | :--- | :--- |
| **Discovery & Alignment** | `PRODUCT.md` | `/shape-first`, `/grill-me`, `/validate` |
| **Architecture & Planning** | `architecture-invariants.md` | `/architect`, `/create-spec`, `/create-plan` |
| **Backend Services & APIs** | `architecture-invariants.md`, `backend-contracts.md`, `telemetry-seams.md` | `/implement` |
| **Frontend & UI** | `architecture-invariants.md`, `frontend-architecture.md` | `/implement` |
| **CLI & Terminal UI** | `cli-and-tui.md`, `architecture-invariants.md` | `/implement` |
| **Docker, Env & Deployment** | `infra-and-security.md` | `/implement`, `/validate` |
| **Testing, QA & Mutation** | `testing-governance.md` *(fresh subagent / clean session only)* | `/create-test`, `/qa`, `/mutate` |
| **Code Review & Debugging** | Matching layer rules above | `/review`, `/rca`, `/trace` |

---

## 5. Project-Specific Invariants & Gotchas

*(Populated during `/setup-ai-duct-tape` calibration—record only unwritten conventions, hardware/runtime constraints, or custom overrides that tools cannot infer.)*

- `<Invariant 1 — e.g., Canonical service identifier and base route prefix /api/<service>/v1>`
- `<Invariant 2 — e.g., Local telemetry JSONL tee path in dev mode>`