# Product Brief: <Product or Service Name>

> **Living Grounding Brief:** Calibrated during `/setup-ai-duct-tape` and updated whenever scope or maturity tier shifts. Keep concise (under 100 lines)—detailed behavioral contracts belong in `docs/specs/`.

---

## 1. Product Identity & Problem Statement

- **What It Is:** <One sentence describing the system, service, or application.>
- **Core Problem:** <What specific user or operational pain this solves and why it matters now.>
- **Primary Value Proposition:** <The measurable outcome users get when this works.>

---

## 2. Calibration Profile

Every rule and skill in `.agents/` calibrates its ceremony, verification depth, and hardening gates against this profile:

| Dimension | Setting | Governing Effect on Agents |
| :--- | :--- | :--- |
| **Maturity Tier** | `POC` \| `MVP` \| `Production` | **POC:** Fast validation, smoke tests only, skip scale/caching.<br>**MVP:** Core contracts + CUJ seam tests.<br>**Production:** Full middleware chain, redaction, HA/scale, QA + mutation gates. |
| **Codebase Mode** | `Greenfield` \| `Existing Codebase` | **Greenfield:** Authoritative specs in `docs/specs/` + `work_log.md`.<br>**Existing Codebase:** Conform to existing seams and bounded change scope below. |
| **Deployment Target** | `<e.g., Local Docker Compose / GCP Cloud Run / Desktop Binary>` | Governs `infra/` topology, secret sourcing, and log sinks (`stdout` vs. local JSONL `tee`). |
| **Service Identifier** | `<canonical-service-name>` | Shared 1:1 across `/api/<service>/v1`, container names, and telemetry tags. |

---

## 3. Target Users & Jobs-to-be-Done (JTBD)

| User Persona / Role | Core Job-to-be-Done | Success Outcome |
| :--- | :--- | :--- |
| **<Primary User Role>** | When `<situation>`, I want to `<action>`, so I can `<outcome>`. | `<Observable result>` |
| **<Secondary / Admin Role>** | When `<situation>`, I want to `<action>`, so I can `<outcome>`. | `<Observable result>` |

---

## 4. Critical User Journeys (CUJs)

The core end-to-end workflows that **must** work reliably. Used by `/architect`, `/create-test`, `/create-eval`, and `/review` to prioritize blast radius:

1. **CUJ-1 — <Journey Name>:** `<Trigger>` → `<System processing / boundary handoff>` → `<Observable terminal outcome>`.
2. **CUJ-2 — <Journey Name>:** `<Trigger>` → `<System processing / boundary handoff>` → `<Observable terminal outcome>`.
3. **CUJ-3 — <Journey Name>:** `<Trigger>` → `<System processing / boundary handoff>` → `<Observable terminal outcome>`.

---

## 5. Design & Domain Principles *(UI / Domain-Specific)*

- **Domain Vocabulary & Copy Tone:** <e.g., Plain layman language in all UI copy; zero internal engineering jargon.>
- **Visual / UX Direction:** <e.g., High-density operational dashboard; keyboard-first navigation; WCAG AA contrast.>
- **Custom Contract Overrides (if any):** <State explicit overrides here—e.g., clamping upstream `5xx` to `400` on public routes—or write "Standard ecosystem contracts apply.">

---

## 6. Non-Goals & Explicit Out-of-Scope

Items deliberately excluded from the current scope to prevent agent over-engineering and scope creep:

- **Not Building:** <Feature, integration, or optimization explicitly deferred.>
- **Not Supporting:** <Platform, multi-tenancy mode, or legacy protocol out of scope.>

---

## 7. Authoritative Pointers

- **Behavioral Specifications:** `docs/specs/` *(if Greenfield or spec-driven feature)*
- **Session & Phase Work Log:** `work_log.md`
- **External Contracts / API Docs:** `<Link or path to OpenAPI/proto/external docs, or "None">`