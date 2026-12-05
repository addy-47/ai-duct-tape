---
name: create-dataset
description: Source, transform, validate, and scale ground-truth datasets for model fine-tuning, preference alignment, classifiers, or evaluation. Enforces mandatory public seed discovery on Hugging Face/GitHub/web, forward-direction LLM transformations, a 4-rung Data Scaling Ladder, deterministic quality gates, and blind human-in-the-loop acceptance sampling before full-scale generation. Trigger on "build a training dataset", "create dataset", "generate ground truth pairs", "curate fine-tuning data", or "source data for training/eval".
---

A bad row in a dataset fails silently — it bakes into model weights or corrupts benchmark scores weeks later with no stack trace. **Never synthesize from scratch what you can curate and transform; never transform in the hard direction when the inverse is easier; never scale a pipeline until a small pilot slice has cleared both blind human acceptance sampling and a downstream smoke check.**

## Core Data Engineering Vocabulary

| Term | Meaning | Why it governs the pipeline |
| :--- | :--- | :--- |
| **Seed-Grounded Adaptation** | Sourcing real public/domain corpora (**exact** or **sibling** datasets) and transforming them into the target schema instead of generating rows from thin air. | Preserves real-world entropy, edge cases, and linguistic noise that pure LLM synthesis collapses into repetitive "AI-isms." |
| **Forward vs. Inverse Asymmetry** | Running LLMs in the **easy** direction (`messy/noisy -> clean/structured`) rather than asking them to simulate realistic human noise (`clean -> messy`). | LLMs excel at denoising and structuring real messy inputs, whereas asking them to invent human disfluencies or edge cases produces scripted artifacts. |
| **Data Scaling Ladder** | Progressive validation rungs: **Rung 0 (Schema Canary)** $\rightarrow$ **Rung 1 (Pilot + HITL Gate)** $\rightarrow$ **Rung 2 (Downstream Smoke Test)** $\rightarrow$ **Rung 3 (Full Scale)**. | Proves data shape, parser compatibility, and downstream signal on hundreds of rows before burning tokens or GPU hours on $50\text{k}+$. |
| **Verifier Bias & Model Collapse** | The failure mode where one LLM generates data and another LLM grades it with correlated blind spots and shrinking variance. | An LLM judge cannot validate itself; deterministic checks and blind human sampling must anchor ground truth. |
| **Acceptance Quality Limit (AQL)** | Statistical acceptance sampling on a **strictly random, uncurated sample** scaled to the user's review budget. | Prevents cherry-picked demos: if $1$ of $5$ random rows fails, observed corruption is $20\%$ (and $95\%$ upper confidence bound is $\sim 66\%$). |
| **Quarantine Provenance** | Saving rejected rows alongside exact failure codes and batch metadata rather than silently discarding them. | Rejected rows expose prompt flaws, seed bias, or ambiguous definitions before you scale. |

## Stage 0 — Purpose Calibration & Interrogation (`/grill-me`)

Before searching or writing any pipeline script, invoke `/grill-me` to lock the **Dataset Spec**:

1. **Downstream Consumer & Stakes:**
   * *SFT / LoRA fine-tuning:* demands high input diversity, authentic domain noise, and strict target cleanliness.
   * *Preference alignment (DPO / GRPO):* demands calibrated chosen/rejected contrast pairs with clear margin separation.
   * *Classifier / Router:* demands balanced class coverage and hard boundary negatives.
   * *Evaluation / Benchmark:* demands unambiguous ground truth and held-out split isolation (if an eval harness does not exist yet, pair with `/create-eval`).
2. **Exact Input / Output Schema & Invariants:** Field names, types, token/length ceilings, forbidden trivial cases (e.g., excluding simple filler-word deletions when targeting structural speech repairs), and what makes a row invalid or ambiguous.
3. **Target Volume & Stratification:** Desired row count and required slice distribution across difficulty tiers, edge cases, or domains.
4. **Human Review Budget:** How many random rows the user is willing to inspect per validation rung (*Quick Sanity: 10–15*, *Standard Production: 30–50*, *Gold/Eval: 100+*).

Do not proceed on assumed label definitions or unstated downstream formats.

## Stage 1 — Mandatory Seed Discovery & Direction Check

**This step is mandatory for every dataset, without exception.** Do not write a from-scratch generation loop before exhausting public and sibling corpora.

1. **Dispatch Dedicated Dataset Research:**
   * If a researcher sub-agent is available, spawn it specifically to search **Hugging Face Hub**, **GitHub**, **Papers With Code**, and **academic/web corpora**; otherwise execute this search directly.
   * Search for **both**:
     * **Exact datasets** matching the target task/domain, and
     * **Sibling datasets** containing *either* authentic raw inputs (e.g., verbatim conversational speech, raw bug reports, messy logs) *or* clean targets that can be reshaped deterministically or via an LLM.
   * Check whether any candidate dataset already carries **deterministic verification signals or executable scores** (unit tests, compiler checks, execution outputs, human annotations, acoustic/alignment timestamps) — prioritize these first.
   * Verify license compatibility and split structure for each candidate but never silently ignore a candidate if its gated or private , ask user that if they can give access to it .
2. **Present Candidate Seeds & Direction Plan to User:**
   * Present the top 2–3 discovered datasets (with source URLs/IDs, row counts, licenses, and sample rows) and recommend the **Sourcing Strategy**:
     * **Strategy A — Curate & Deterministic Reshape (Preferred):** Filter, join, or transform existing datasets using deterministic scripts.
     * **Strategy B — Seed-Grounded LLM Transformation:** Pull real inputs/targets from the seed corpus and transform with an LLM.
     * **Strategy C — Pure Synthesis (Last Resort Only):** Allowed *only* when research confirms zero usable exact or sibling corpora exist. Must use combinatorial scenario/persona grids to prevent mode collapse.
3. **Lock Task Direction (Exploit Asymmetry):**
   * Explicitly check whether `Seed -> Target` runs in the **forward (easy)** direction or **inverse (hard)** direction.
   * *Rule:* If the target model must map `messy -> clean` (e.g., disfluent speech $\rightarrow$ clean dictation), source **real messy human utterances** as seeds and run the LLM in the easy `messy -> clean` direction — never ask an LLM to synthesize fake messiness from clean text.

## Stage 2 — The Data Scaling Ladder (Prove the Floor First)

Never jump straight to full-scale generation. Climb the ladder one gate at a time:

| Rung | Volume | What it proves | Mandatory Exit Gate |
| :--- | :--- | :--- | :--- |
| **Rung 0: Schema Canary** | $10\text{–}20$ rows | Exact JSONL/Parquet schema, column types, null rates, token lengths, and parser compatibility. | Zero schema or formatting errors; sample rows match Stage 0 contract. |
| **Rung 1: Pilot Batch** | $100\text{–}500$ rows | End-to-end seed loading, LLM/script transformation, deterministic filters, and **blind HITL quality**. | Clears Layer 1 deterministic gates **and** Stage 3 HITL AQL gate. |
| **Rung 2: Downstream Smoke** | $500\text{–}2,000$ rows | Actual training dataloader, 1-epoch/short-step loss curve, or baseline eval harness runs cleanly without shape/format surprises. | Confirmed working inside the real consumer pipeline before scaling. |
| **Rung 3: Full Scale** | Target ($5\text{k–}50\text{k}+$) | Full dataset production in checkpointed, atomic micro-batches with quarantine logging and cross-batch deduplication. | Every batch passes deterministic gates + periodic random HITL spot-checks. |

If any rung fails, **halt immediately**, inspect the failure modes, and fix the seed filter, transformation prompt, or schema at the root before spending more compute.

## Stage 3 — Verification Ladder & Blind HITL Gate

Apply verification in strict order of reliability:

### Layer 1 — Deterministic Programmatic Gates (Mandatory, Zero LLM Cost)
Run automated checks on $100\%$ of rows before any model judge or human sees them:
* **Schema & Integrity:** Valid types, non-empty required fields, zero `input == output` no-ops (unless explicitly valid), and token/character length bounds.
* **Task-Specific Structural Invariants:** Programmatic rules enforcing Stage 0 constraints (e.g., minimum edit distance or structural diff check proving a row is not a trivial filler-word deletion).
* **Exact & Near Deduplication:** Hash deduplication + embedding/MinHash similarity filtering both *within* the batch and *against* previously committed splits (preventing train/test leakage).

### Layer 2 — Independent Model Judge (Optional Supplement Only)
* Use a separate model family from the generator at `temperature = 0` with binary `PASS` / `FAIL` criteria.
* Never treat Layer 2 agreement alone as proof of dataset cleanliness.

### Layer 3 — Mandatory Blind HITL Acceptance Sampling
Draw a **strictly random, uncurated sample** (using a logged random seed) from rows that passed Layer 1 and present them to the user for verification according to their Stage 0 review budget:

| Review Tier | Sample Size ($n$) | Pass Condition (AQL) | Action on Failure |
| :--- | :--- | :--- | :--- |
| **Quick Sanity** | $10\text{–}15$ rows | $0$ errors allowed | Even $1$ error ($\ge 7\text{–}10\%$ observed corruption) $\rightarrow$ **halt**, diagnose cause, fix pipeline, re-sample. |
| **Standard Production** | $30\text{–}50$ rows | $\le 1\text{–}2$ errors ($\le 3\text{–}5\%$) | $> 2$ errors $\rightarrow$ **halt**, refine transform/filters on quarantined examples, re-run Rung 1. |
| **Gold / Eval Set** | $100+$ rows | $100\%$ verified | Fix or discard every defective row; log inter-annotator/user resolution notes. |

## Stage 4 — Quarantine Provenance & Final Manifest

1. **Atomic Batch Commitment:** Commit only rows that pass all active gates into clean `train` / `val` / `test` splits with zero cross-split overlap.
2. **Quarantine Artifact:** Write all rejected rows to a separate quarantine file tagged with exact rejection codes (`schema_fail`, `trivial_edit`, `duplicate`, `judge_fail`, `hitl_fail`) so failure rates can be audited.
3. **Dataset Card / Manifest:** Emit a concise manifest alongside the dataset recording:
   * Seed dataset IDs, URLs, licenses, and exact transformation direction.
   * Rows processed $\rightarrow$ quarantined (by failure code) $\rightarrow$ committed per split.
   * Exact blind HITL sample size, random seed, observed error rate, and any mid-run definition changes.

## Hard Rules

* Never skip Stage 1 public/sibling dataset discovery on Hugging Face, GitHub, and the web.
* Never generate synthetic noise from clean text when real noisy seeds exist and the `noisy -> clean` forward transformation is available.
* Never scale past Rung 1 ($500$ rows) without clearing a blind random HITL acceptance check, or past Rung 2 without a downstream consumer smoke check.
* Never cherry-pick examples for human review — always sample randomly with a recorded seed.
* Never delete rejected rows without logging their failure reasons in the quarantine artifact.
