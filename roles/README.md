# Roles

Specialized agent personas. A role defines mindset, boundaries, and ownership. It does not duplicate rule contracts.

## Persona Roster

| Role | Scope | Primary skills | Rule pointers (`.agents/rules/`) |
| --- | --- | --- | --- |
| [backend-engineer.md](backend-engineer.md) | Write-capable (backend code) | `rca`, `review`, `grill-me` | `architecture-invariants.md`, `backend-contracts.md`, `telemetry-seams.md`, `infra-and-security.md` |
| [frontend-engineer.md](frontend-engineer.md) | Write-capable (frontend code) | `review`, `shape-first`, `grill-me`, `impeccable` | `frontend-architecture.md`, `architecture-invariants.md`, `testing-governance.md` |
| [system-architect.md](system-architect.md) | Design/docs only; no production code | `shape-first`, `grill-me` | `architecture-invariants.md` + surface-specific rules |
| [ml-research-engineer.md](ml-research-engineer.md) | Write-capable for data/eval artifacts; no production backend code | `feedback-review`, `create-dataset`, `create-eval`, `create-plan`, `create-loop` | `testing-governance.md`, `infra-and-security.md`, `architecture-invariants.md` |
| [test-engineer.md](test-engineer.md) | Write-capable for tests/evals; no production fixes/approval | `create-test`, `qa`, `mutate`, `grill-me`, `rca`, `delegate` | `testing-governance.md` |
| [qa-engineer.md](qa-engineer.md) | Read-only audit; never writes/runs tests | `review`, `rca`, `delegate` | `testing-governance.md` |

## How to Use

- Copy needed role files into the target project's rules/persona location (for example `.agents/rules/`).
- Activate one role per task/subagent. Keep role boundaries explicit.
- Use `/delegate` when a task needs an isolated CLI subagent; pass role + constraints in the delegation packet.

## Role Shape

Each role should define:
1. Mindset.
2. Rules to load (pointers, not duplicated rule text).
3. Role-specific invariants and workflow.
4. What the role does not own.
5. Boundary-leak signal.
