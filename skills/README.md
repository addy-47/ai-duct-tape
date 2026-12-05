# Skills Library

A collection of **29 structured agent workflows** designed for autonomous pair programming and AI agent orchestration.

A skill in this repo is an executable standard operating procedure (SOP) that guides an AI agent through a specific engineering discipline — complete with discovery steps, human-in-the-loop checkpoints, and strict verification gates.

---

## ⚡ Quick Decision Matrix

| If your goal is to...                                                          | Run Skill             |
| ------------------------------------------------------------------------------ | --------------------- |
| Figure out what we are actually building before writing code                   | `/shape-first`        |
| Pressure-test a new product idea, feature, or tech choice                      | `/grill-me`           |
| Validate a proposed tech stack swap, dependency, or architectural pivot        | `/validate`           |
| Draft a high-level (HLD) or low-level (LLD) system architecture                | `/architect`          |
| Create a language-agnostic behavioral specification                            | `/create-spec`        |
| Break architecture down into a step-by-step phased execution plan              | `/create-plan`        |
| Adjust an existing implementation plan mid-thread                              | `/modify-plan`        |
| Build an autonomous loop skeleton with multi-phase agent checkpoints           | `/create-loop`        |
| Audit a plan or bug report against the actual code before touching anything    | `/feedback-review`    |
| Perform an adversarial senior code review for scale and maintainability        | `/review`             |
| Construct a test structurally capable of catching real failures                | `/create-test`        |
| Execute tests and report evidence with an audit trail                          | `/qa`                 |
| Run autonomous subagent loops and milestone checkpoints                        | `/orchestrate`        |
| Empirically prove a test catches regressions via deliberate fault injection    | `/mutate`             |
| Apply a simple mechanical rule or style check across a large surface           | `/create-sprints`     |
| Apply an emergency surgical patch to a broken production system                | `/hotfix`             |
| Steer the agent while it writes or fixes code after a plan exists              | `/implement`          |
| Break a plan or conversation into tickets with blocking edges                  | `/create-tickets`     |
| Reconstruct a runtime flow into a plain-English, citation-grounded walkthrough | `/trace`              |
| Investigate the root cause of a regression or unexpected bug                   | `/rca`                |
| Generate a curated, gated ground-truth dataset for fine-tuning/eval            | `/create-dataset`     |
| Design a rigorous evaluation framework for probabilistic/scored AI systems     | `/create-eval`        |
| Write a comprehensive evidence-based report or state analysis artifact         | `/report`             |
| Write or improve skills and other documents agents consume                     | `/writing-for-agents` |
| Summarize context and produce a structured handover for the next thread        | `/handoff`            |
| Run a retrospective on a coding session to improve future runs                 | `/retro`              |
| Spin up isolated, persona-based subagents in Antigravity                       | `/agy-subagent` ⚠️    |

---

## 🧭 Skills by Engineering Phase

### 1. 🎯 Discovery & Alignment

- [skills/shape-first/SKILL.md](shape-first/SKILL.md) — Aligns mental models on user outcomes and constraints before any planning or code begins.
- [skills/grill-me/SKILL.md](grill-me/SKILL.md) — Relentlessly grills the user about design decisions, tradeoffs, and edge cases.
- [skills/validate/SKILL.md](validate/SKILL.md) — Deep, evidence-backed validation of proposed architectural changes or new dependencies.

### 2. 🏗️ Architecture & Planning

- [skills/architect/SKILL.md](architect/SKILL.md) — Iterative system design producing High-Level (HLD) or Low-Level (LLD) architecture docs.
- [skills/create-spec/SKILL.md](create-spec/SKILL.md) — Language-agnostic behavioral specification (defines _what_ must be true, never _how_).
- [skills/create-plan/SKILL.md](create-plan/SKILL.md) — Phased implementation planning (Phase 1 planned in detail; later phases kept high-level).
- [skills/modify-plan/SKILL.md](modify-plan/SKILL.md) — Mid-thread adaptation of active implementation plans in response to discoveries.
- [skills/create-loop/SKILL.md](create-loop/SKILL.md) — Autonomous loop skeleton with layers, sub-agents, gates, and scheduled check-ins.
- [skills/orchestrate/SKILL.md](orchestrate/SKILL.md) — Execution and monitoring of autonomous subagent loops, lifecycle transitions, and milestone checkpoints.

### 3. 🔬 Review, Testing & Verification

- [skills/feedback-review/SKILL.md](feedback-review/SKILL.md) — Pre-implementation audit: checks proposals against real codebase reality to eliminate hallucinations.
- [skills/review/SKILL.md](review/SKILL.md) — Adversarial senior code review hunting for complexity, scale breaks, and anti-patterns with drop-in replacements.
- [skills/create-test/SKILL.md](create-test/SKILL.md) — Structural test design ensuring production entry seams, boundaries, and False-Green tables are designed before writing test code.
- [skills/qa/SKILL.md](qa/SKILL.md) — Test execution with verifiable audit trail, explicit coverage statement, and human-owned pass/fail decision.
- [skills/mutate/SKILL.md](mutate/SKILL.md) — Post-green mutation validation seeding deliberate defects into production code to empirically confirm the test catches them.

### 4. 🛠️ Execution & Refactoring

- [skills/create-sprints/SKILL.md](create-sprints/SKILL.md) — Sprint batching and persistent checklists for mechanical breadth tasks across many files.
- [skills/hotfix/SKILL.md](hotfix/SKILL.md) — Abbreviated, surgical emergency fix for broken systems with mandatory rollback steps.
- [skills/implement/SKILL.md](implement/SKILL.md) — Implementation steering: task sizing, evidence-first execution, and verified steps while writing or fixing code.

### 5. 🧠 Machine Learning & Evaluation

- [skills/create-dataset/SKILL.md](create-dataset/SKILL.md) — Ground-truth dataset creation with auditing, deduplication, and quality gating.
- [skills/create-eval/SKILL.md](create-eval/SKILL.md) — Robust evaluation harness design for probabilistic systems, LLM outputs, and scoring classifiers.

### 6. 🔍 Analysis, Ops & Handoff

- [skills/trace/SKILL.md](trace/SKILL.md) — Faithful, plain-English reverse engineering of runtime call flows with explicit actors, triggers, citations, and zero opinions.
- [skills/rca/SKILL.md](rca/SKILL.md) — Investigative root-cause analysis for regressions and outages.
- [skills/report/SKILL.md](report/SKILL.md) — Generates formal written report artifacts with evidence and data flow analysis.
- [skills/writing-for-agents/SKILL.md](writing-for-agents/SKILL.md) — Guidance for writing skills, agent instructions, and other documents agents consume.
- [skills/handoff/SKILL.md](handoff/SKILL.md) — End-of-thread context consolidation and structured prompt for resuming in a fresh session.
- [skills/agy-subagent/SKILL.md](agy-subagent/SKILL.md) ⚠️ — Antigravity CLI orchestration for launching dedicated subagents in separate sessions.
- [skills/create-tickets/SKILL.md](create-tickets/SKILL.md) — Break a plan, spec, or conversation into tracer-bullet tickets with blocking edges, published to a tracker.
- [skills/retro/SKILL.md](retro/SKILL.md) — Retrospective on a coding session: environment improvements for future runs.

---

## 📦 How to Copy Skills into Projects

Skills are formatted according to the universal Agent Skills standard: a directory named after the skill containing a `SKILL.md` with YAML frontmatter.

| Agent Host                      | Target Destination                                |
| ------------------------------- | ------------------------------------------------- |
| **Antigravity**                 | `.agents/skills/<skill-name>/SKILL.md`            |
| **Gemini / Antigravity (home)** | `~/.gemini/config/skills/<skill-name>`            |
| **OpenCode (Project)**          | `.opencode/skills/<skill-name>/SKILL.md`          |
| **OpenCode (Global)**           | `~/.config/opencode/skills/<skill-name>/SKILL.md` |
| **Claude Code**                 | `.claude/skills/<skill-name>/SKILL.md`            |

_(Note: Items marked with ⚠️ are Antigravity-specific and should be omitted on other hosts.)_
