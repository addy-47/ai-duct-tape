---
name: create-eval
description: Design and run rigorous evaluation harnesses for prompts, RAG pipelines, classifiers, and AI agents. Starts with a /grill-me alignment gate to lock the Eval Card, uses Error Analysis before writing rubrics, prioritizes deterministic code-based graders over calibrated LLM judges, and measures failure distributions, near-misses, and pass@k / pass^k reliability instead of bare averages. Trigger on "build an eval for", "create eval", "benchmark LLM outputs", "evaluate this agent/prompt", "design test metrics for AI pipeline", or "how do we evaluate this".
---

An evaluation is not asking "did this work?" It asks "where exactly does this stop working, by how much, and with what reliability across runs?" Agents default to doing evals worst: inventing generic rubrics before looking at real data, grading with uncalibrated LLM judges, inspecting a handful of easy cases, and reporting a round average.

This protocol enforces a strict backbone: **Interrogate & Specify (`Eval Card`) → Inspect Real Traces (`Error Analysis`) → Build Balanced Tasks → Grade Deterministically First → Measure Distributions & Reliability**.

---

## Core Vocabulary & Grader Hierarchy

| Term | Meaning | Why it governs the eval |
| :--- | :--- | :--- |
| **Eval Card** | Decision record locking the SUT, **Critical User Journeys (CUJs)**, **anti-goals**, evaluation dimensions, dataset splits, and ship thresholds. | Prevents building an eval for the wrong behavior or moving goalposts after seeing scores. |
| **Capability vs. Regression Eval** | **Capability**: "what can it do?" (starts at low pass rates). **Regression**: "did we break what works?" (CI gate targeting ~100% pass rate). | Determines task difficulty, trial count, and whether a failing run blocks shipping. |
| **Error Analysis (Open → Axial Coding)** | Inspecting 30–100 real traces, writing freeform failure notes (**open coding**), and clustering them into a **failure taxonomy** (**axial coding**) before writing graders. | Prevents **criteria drift** and wasted rubrics for hypothetical failures that never happen. |
| **Grader Hierarchy** | **1. Code-based (deterministic)** → **2. Calibrated Model-based (LLM-as-judge)** → **3. Human spot-checks**. | Deterministic checks are fast, cheap, and exact. LLM judges are a last resort for subjective criteria code cannot express. |
| **Outcome vs. Trajectory Eval** | **Outcome**: checks final world/DB/output state. **Trajectory**: checks intermediate tool calls, arguments, and routing. | Grade **final outcomes** by default so valid alternative paths aren't penalized; use trajectory checks only when path constraints are load-bearing. |
| **Judge Calibration ($\text{TPR}$, $\text{TNR}$, $\kappa$)** | Validating an LLM judge on a held-out human-labeled split using **True Positive Rate** (fail recall), **True Negative Rate** (pass recall), and **Cohen's $\kappa$**. | Raw accuracy hides rare failures on imbalanced data. An uncalibrated judge is an untested classifier. |
| **`pass@k` vs. `pass^k`** | **`pass@k`**: probability at least 1 of $k$ trials succeeds (capability ceiling). **`pass^k`**: probability all $k$ trials succeed (production consistency). | Surfaces non-deterministic variance: a 50% random pass rate and a 50% deterministic pass rate require completely different fixes. |

---

## Stage 0 — The Interrogation Gate (`/grill-me` → Eval Card)

Before designing tasks, datasets, or graders, invoke `/grill-me` to eliminate ambiguity about what is actually being evaluated and why. Do not guess at evaluation pillars or ship criteria.

Lock the **Eval Card** with the user before proceeding:

1. **System Under Test (SUT) & Execution Shape:** Single prompt, retrieval/RAG stage, router/classifier, multi-turn agent, or staged multimodal pipeline (e.g., separate router, editor, and publication gates)? What is the atomic unit the system processes (request, session, item, turn)?
2. **Critical User Journeys (CUJs) & Anti-Goals:** What concrete user workflows must succeed, and what must the system **never** do (hallucinated edits, unauthorized actions, silent drops, policy breaches)?
3. **Evaluation Pillars (Dimensions):** Which distinct axes matter (task completion, faithfulness/groundedness, tool-argument accuracy, latency, token/dollar cost, safety)? Distinct mechanisms must never be collapsed into one blended score.
4. **Eval Mode & Public Benchmark Check:**
   - Is this a **Capability Eval** (exploring limits) or a **Regression Eval** (CI ship gate)?
   - If the goal is merely **base model selection**, check established public benchmarks first instead of building a custom harness from scratch — watching for benchmark contamination:
     - *Coding / Repo agents:* **SWE-bench Pro** (prefer over deprecated SWE-bench Verified)
     - *CLI / Environment execution:* **Terminal-Bench v2**
     - *Multi-turn tool & policy adherence:* **$\tau$-bench / $\tau^2$-bench** (scored with `pass^k`)
     - *Function calling & argument schemas:* **BFCL v4**
     - *Desktop / GUI agents:* **OSWorld 2.0**
   - For **application-specific behavior**, public benchmarks are insufficient — build a custom domain eval below.
5. **Data Availability & Ship Threshold:** Do we have 30–100 real production/staging traces for Error Analysis, or do we need to synthesize initial cases (handing off to `/create-dataset` if a large labeled corpus is required)? What metric threshold justifies shipping or updating a cutoff?

---

## Stage 1 — Error Analysis & Telemetry Capture (Before Rubrics)

Never write grading rubrics in a vacuum before looking at real system behavior.

1. **Run Open → Axial Coding on Real Traces:**
   - Collect 30–100 representative runs (from logs, staging, or an initial baseline run).
   - Read each trace and note the **first upstream failure** (**open coding**).
   - Cluster those notes into named failure categories with counts (**axial coding**). Your graders in Stage 3 must target this empirical **failure taxonomy**.
2. **Capture Rejected & Near-Miss Telemetry (Threshold / Retrieval / Routing Systems):**
   - The most dangerous blind spot is what never reached final output.
   - For every cutoff, similarity threshold, or confidence gate in the SUT, log the **near-miss band** (items just below the threshold), raw scores, rejection reasons, and whether inputs came from cold-start vs. steady-state sources.

---

## Stage 2 — Dataset & Task Construction

Build a task suite that is unambiguous, balanced, and leak-free (use `/create-dataset` when generating or auditing large ground-truth sets):

- **Unambiguous Specs & Reference Solutions:** Two domain experts reading a task must agree on pass/fail. If frontier models score $0\%$ `pass@k`, inspect the task spec for hidden ambiguity before blaming the model.
- **Balanced Problem Sets:** Include both **positive cases** (behavior/tool/refusal *should* trigger) and **negative cases** (behavior *should not* trigger — testing over-triggering and false refusals).
- **Strict Split Hygiene:** Separate the **dev/tuning split** (used to inspect failures, tune prompts, and pick few-shot examples) from the **held-out test split** (never inspected during prompt/judge tuning; used only to report final numbers).

---

## Stage 3 — Grader Design (Deterministic Backbone First)

Assign graders per evaluation pillar using the strictest tier possible:

### Tier 1 — Deterministic / Code-Based Graders (Default Backbone)
Use programmatic assertions for every objective check:
- Structural & schema validity (JSON/YAML parsing, types, required fields, regex invariants).
- Execution & state verification (unit/integration test suites, compiler/linter exit codes, database/filesystem state diffs after agent runs).
- Tool-call & boundary checks (exact tool names, valid argument types, forbidden-tool guards, call-count/loop ceilings).
- Operational budgets (wall-clock latency ceiling, token/cost budget).
- **Prefer final outcome state over brittle exact step sequences** unless step order is itself a safety or contract requirement.

### Tier 2 — Calibrated LLM-as-Judge (Subjective Pillars Only)
Use a model-based judge **only** when Tier 1 cannot express the criterion (e.g., faithfulness to retrieved context, clinical/editorial tone, semantic equivalence):
- **One binary `PASS` / `FAIL` verdict per pillar** — ban 1–5 Likert scales (models cluster on 3–4 and hide real regressions).
- **Chain-of-thought before verdict:** Require the judge to cite specific evidence from the trace before emitting `PASS` or `FAIL`.
- **Mitigate judge bias:** Use a different model family from the SUT where possible (avoid self-preference), randomize candidate order in pairwise comparisons, and anchor criteria with concrete examples from the dev split.
- **Mandatory Judge Calibration (Evaluate the Eval):**
  - Run the judge on a human-labeled validation split ($n \ge 30$–$50$ covering both passes and failures).
  - Compute **$\text{TPR}$** (fraction of true failures caught), **$\text{TNR}$** (fraction of true passes preserved), and **Cohen's $\kappa$** ($\kappa \ge 0.75$ before trusting automated runs).
  - If $\text{TPR}$ or $\text{TNR}$ is low, refine the judge prompt on the dev split — never trust an uncalibrated judge score.

### Tier 3 — Human Spot-Checks
Inspect a stratified sample of transcripts (especially judge disagreements and borderline failures) every eval cycle to catch **judge drift** and unfair task specs.

---

## Stage 4 — Execution Harness, Distributions & Synthesis

1. **Use a Proven Harness with Trial Isolation:**
   - Prefer established runners (**Inspect AI**, **Promptfoo**, **Harbor**, or deterministic `pytest` harnesses) over ad-hoc scripts.
   - Enforce **clean environment isolation per trial** (fresh filesystem/DB/container state) so trial $N$ never leaks state into trial $N+1$.
2. **Scope Context per Judgment:**
   - Never dump hundreds of raw outputs into a single judge prompt (context exhaustion causes superficial skimming). Grade at the SUT's atomic execution unit with full decision telemetry attached.
3. **Report Distributions & Reliability, Never Bare Averages:**
   - For non-deterministic agents, run $k \ge 3$–$5$ trials per task and report both **`pass@k`** (capability) and **`pass^k`** (consistency), alongside 95% confidence intervals.
   - For threshold/scoring pipelines, plot **score distributions / histograms per independent axis** showing where signal separates from noise, including near-miss recall gaps.
   - Report **P50/P95 latency and token cost per successful task** (a cheaper model that fails twice can cost more per success than a stronger model).
4. **Independent Failure Synthesis:**
   - Aggregate per-task results in a separate synthesis pass from grading.
   - Attribute every failure to a named category from the Stage 1 **failure taxonomy** (e.g., retrieval miss, threshold cutoff, invalid tool arg, hallucinated state, refusal drift) — never generic "model error."
   - Never adjust a production prompt or threshold based on a single anecdote; require full distribution evidence across the dev split, then confirm once on the held-out test split.

---

## Hard Rules

- Never design graders or rubrics before running `/grill-me` (Stage 0) and inspecting real traces via Error Analysis (Stage 1) when traces exist.
- Never use an LLM judge for a check that deterministic code can verify.
- Never trust an LLM judge without measuring $\text{TPR}$, $\text{TNR}$, and Cohen's $\kappa$ against human labels.
- Never collapse distinct evaluation pillars or scoring mechanisms into one blended score.
- Never tune prompts or thresholds on the held-out test split, and never touch a production cutoff on fewer than a full distribution's worth of evidence.