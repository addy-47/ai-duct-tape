---
description: Cross-stack testing governance, maturity-tier calibration, clean-room subagent separation, skill-chain routing (/create-test, /qa, /mutate), and core test invariants. Read before designing, writing, or executing tests, evals, or benchmarks.
---

# Testing & Verification Governance

Durable governance for test depth, role separation, and verification across all stacks. Procedural mechanics live in the testing skills—do not duplicate them here.

---

## 1. Maturity-Tier Calibration

Read `PRODUCT.md` first to calibrate test scope to the repository's **Maturity Tier**:

| Tier | Required Verification Scope |
| :--- | :--- |
| **POC** | Critical-path E2E or smoke verification only. Skip unit-test ceremony and mutation runs. |
| **MVP** | Black-box integration/seam tests on Critical User Journeys (happy path + primary failure path). |
| **Production** | Full seam coverage (unit + integration + E2E), negative/suppression paths, and post-green mutation verification on load-bearing logic. |

---

## 2. Skill Discovery & Workflow Chain

Before authoring or running tests, check the active agent harness (`.agents/skills/`, `.claude/skills/`, `.opencode/skills/`) for the testing skill suite:

- **If `/create-test`, `/qa`, and `/mutate` are installed:** Execute them in strict sequence—never collapse them into one unstructured pass:
  1. **`/create-test`** — Design and write black-box seam tests with intent blocks (`SCENE`, `SEAM`, `ASSERTS`, `MUTANT`).
  2. **`/qa`** — Execute tests in the target profile and emit a verifiable coverage and evidence report.
  3. **`/mutate`** — Inject targeted silent behavioral defects on load-bearing seams to confirm tests fail for the predicted reason.
- **If the skills are absent:** Stop and ask the user how they want tests structured, executed, and verified before writing test files.

---

## 3. Clean-Room Verification Separation

- **Never self-certify implementation:** The agent that authored production code must not design or sign off on the formal verification suite for that change.
- **Spawn or hand off:** Delegate test authoring and execution to a fresh subagent (or prompt the user to run verification in a clean session) so tests are anchored on `PRODUCT.md` and `docs/specs/` rather than implementation shortcuts.

---

## 4. Non-Negotiable Test Invariants

1. **Enter at the Real Production Seam:** Drive tests through the real upstream trigger (HTTP request, event, queue, user action)—never bypass routing or middleware to test an internal leaf unless testing pure stateless math.
2. **Logic-Free & Refactor-Safe:** Keep test bodies linear (zero `if`/`for`/`match` branching and zero mirror production helpers). Assert on observable exits (persisted state, responses, emitted events), never private fields or call counts.
3. **Quiescence Over Sleeps:** Prove negative or suppression paths via capture sinks, closed channels, or post-commit counts—never `sleep` + non-blocking poll.
4. **Red Tests Are Findings:** When a new test exposes a production defect, record the finding (`test name`, `symptom`, `file:line`) and stop—never patch production code or weaken assertions just to turn the suite green.