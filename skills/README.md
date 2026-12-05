# Skills Library

A collection of **28 structured agent workflows** designed for autonomous pair programming and AI agent orchestration.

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
| Delegate a task to another CLI coding harness as an isolated process          | `/delegate`           |
| Steer the agent while it writes or fixes code after a plan exists              | `/implement`          |
| Break a plan or conversation into tickets with blocking edges                  | `/create-tickets`     |
| Reconstruct a runtime flow into a plain-English, citation-grounded walkthrough | `/trace`              |
| Investigate the root cause of a regression or unexpected bug                   | `/rca`                |
| Generate a curated, gated ground-truth dataset for fine-tuning/eval            | `/create-dataset`     |
| Design a rigorous evaluation framework for probabilistic/scored AI systems     | `/create-eval`        |
| Write a comprehensive evidence-based report or state analysis artifact         | `/report`             |
| Write or improve skills and other documents agents consume                     | `/writing-for-agents` |
| Install/calibrate ai-duct-tape into a target repo or harness                   | `/setup-ai-duct-tape` |
| Summarize context and produce a structured handover for the next thread        | `/handoff`            |
| Run a retrospective on a coding session to improve future runs                 | `/retro`              |

---

## 🧭 Skills by Engineering Phase

### 1. 🎯 Discovery

- [skills/discovery/shape-first/SKILL.md](discovery/shape-first/SKILL.md) — Aligns mental models on user outcomes and constraints before any planning or code begins.
- [skills/discovery/grill-me/SKILL.md](discovery/grill-me/SKILL.md) — Relentlessly grills the user about design decisions, tradeoffs, and edge cases.
- [skills/discovery/validate/SKILL.md](discovery/validate/SKILL.md) — Deep, evidence-backed validation of proposed architectural changes or new dependencies.
- [skills/discovery/architect/SKILL.md](discovery/architect/SKILL.md) — Iterative system design producing High-Level (HLD) or Low-Level (LLD) architecture docs.

### 2. 🏗️ Planning

- [skills/planning/create-spec/SKILL.md](planning/create-spec/SKILL.md) — Language-agnostic behavioral specification (defines _what_ must be true, never _how_).
- [skills/planning/create-plan/SKILL.md](planning/create-plan/SKILL.md) — Phased implementation planning (Phase 1 planned in detail; later phases kept high-level).
- [skills/planning/modify-plan/SKILL.md](planning/modify-plan/SKILL.md) — Mid-thread adaptation of active implementation plans in response to discoveries.
- [skills/planning/create-loop/SKILL.md](planning/create-loop/SKILL.md) — Autonomous loop skeleton with layers, sub-agents, gates, and scheduled check-ins.
- [skills/planning/create-tickets/SKILL.md](planning/create-tickets/SKILL.md) — Break a plan, spec, or conversation into tracer-bullet tickets with blocking edges.
- [skills/planning/create-sprints/SKILL.md](planning/create-sprints/SKILL.md) — Sprint batching and persistent checklists for mechanical breadth tasks across many files.

### 3. 🛠️ Execution

- [skills/execution/implement/SKILL.md](execution/implement/SKILL.md) — Implementation steering: task sizing, evidence-first execution, and verified steps while writing or fixing code.
- [skills/execution/orchestrate/SKILL.md](execution/orchestrate/SKILL.md) — Execution and monitoring of autonomous subagent loops, lifecycle transitions, and milestone checkpoints.
- [skills/execution/delegate/SKILL.md](execution/delegate/SKILL.md) — Delegate tasks to another CLI coding harness with verified flags and resumable sessions.

### 4. 🔬 Verification

- [skills/verification/create-test/SKILL.md](verification/create-test/SKILL.md) — Structural test design ensuring production entry seams, boundaries, and False-Green tables are designed before writing test code.
- [skills/verification/qa/SKILL.md](verification/qa/SKILL.md) — Test execution with verifiable audit trail, explicit coverage statement, and human-owned pass/fail decision.
- [skills/verification/mutate/SKILL.md](verification/mutate/SKILL.md) — Post-green mutation validation seeding deliberate defects into production code to empirically confirm the test catches them.
- [skills/verification/review/SKILL.md](verification/review/SKILL.md) — Adversarial senior code review hunting for complexity, scale breaks, and anti-patterns with concrete fixes.
- [skills/verification/feedback-review/SKILL.md](verification/feedback-review/SKILL.md) — Pre-implementation audit: checks proposals against real codebase reality to eliminate hallucinations.
- [skills/verification/rca/SKILL.md](verification/rca/SKILL.md) — Investigative root-cause analysis for regressions and outages.
- [skills/verification/trace/SKILL.md](verification/trace/SKILL.md) — Faithful, plain-English reverse engineering of runtime call flows with explicit actors, triggers, citations, and zero opinions.
- [skills/verification/rustress/SKILL.md](verification/rustress/SKILL.md) — HTTP load testing with the RuStress CLI.

### 5. 🧠 ML

- [skills/ml/create-dataset/SKILL.md](ml/create-dataset/SKILL.md) — Ground-truth dataset creation with auditing, deduplication, and quality gating.
- [skills/ml/create-eval/SKILL.md](ml/create-eval/SKILL.md) — Robust evaluation harness design for probabilistic systems, LLM outputs, and scoring classifiers.

### 6. 🧾 Meta

- [skills/meta/handoff/SKILL.md](meta/handoff/SKILL.md) — End-of-thread context consolidation and structured prompt for resuming in a fresh session.
- [skills/meta/retro/SKILL.md](meta/retro/SKILL.md) — Retrospective on a coding session: environment improvements for future runs.
- [skills/meta/report/SKILL.md](meta/report/SKILL.md) — Generates formal written report artifacts with evidence and data flow analysis.
- [skills/meta/writing-for-agents/SKILL.md](meta/writing-for-agents/SKILL.md) — Guidance for writing skills, agent instructions, and other documents agents consume.
- [skills/meta/setup-ai-duct-tape/SKILL.md](meta/setup-ai-duct-tape/SKILL.md) — Install/calibrate ai-duct-tape into a target repo or user harness.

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
