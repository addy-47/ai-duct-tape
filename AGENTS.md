# AGENTS.md

Maintainer router for agents/contributors editing this repository (`ai-duct-tape`).

This repo is a source-of-truth library. Do not make project-specific assumptions.

## Repo Map

```text
AGENTS.md      Maintainer router (this file)
README.md      User-facing overview + install flow
rules/         Stable rule contracts (architecture/backend/frontend/infra/telemetry/testing)
roles/         Persona boundaries and ownership (no rule duplication)
skills/        Workflows by category
  discovery/   shape-first, grill-me, validate, architect
  planning/    create-spec, create-plan, modify-plan, create-loop, create-tickets, create-sprints
  execution/   implement, orchestrate, delegate
  verification/create-test, qa, mutate, review, feedback-review, rca, trace, rustress
  ml/          create-dataset, create-eval
  meta/        handoff, retro, report, writing-for-agents, setup-ai-duct-tape
templates/     Calibrated starters: GLOBAL_RULES.md, AGENTS.md, PRODUCT.md
recipes/       Task-specific infra/cloud guides
THIRD_PARTY.md Third-party attribution
```

## Editing Rules (use `writing-for-agents`)

- Keep rules, roles, skills, templates, and recipes separated by concern.
- Rules = durable contracts. Roles = persona/boundaries. Skills = procedures. Templates = starters. Recipes = task guides.
- Do not duplicate rule text inside roles; roles must point to `.agents/rules/<file>.md`.
- Keep `AGENTS.md` files thin routers. Do not dump catalogs or long tutorials.
- Prefer concrete repo paths/commands over prose. No stale references.
- Use Simplified Technical English. No filler.

## Skill Authoring

- Skill path: `skills/<category>/<name>/SKILL.md`.
- Frontmatter: `name` matches directory name; `description` states when to use it.
- Keep skill names stable. If renamed/removed, update all refs, README indexes, templates, and symlinks.
- Before finishing skill/doc edits, run a cross-reference check for renamed/removed skill names and old paths.

```bash
rg -n "rules/global-rules\\.md" AGENTS.md README.md roles rules templates recipes skills THIRD_PARTY.md
```

## Symlinked Local Installs

Source of truth is `skills/<category>/<name>/`. Local harness dirs use flat symlinks:

```bash
name=<name>
category=<discovery|planning|execution|verification|ml|meta>
for d in ~/.agents/skills ~/.gemini/config/skills ~/.config/opencode/skills; do
  ln -sfn "/home/addy/projects/ai-duct-tape/skills/$category/$name" "$d/$name"
done
```

Real (non-symlink) dirs in those locations are third-party installs (see `THIRD_PARTY.md`, `~/skills-lock.json`).

## When Editing This Repo

| Task | Read first |
| --- | --- |
| Any edit | `AGENTS.md` + target file's local `README.md` |
| Rule change | `rules/README.md` + affected `rules/*.md` |
| Role change | `roles/README.md` + affected `roles/*.md` + relevant `rules/*.md` |
| Skill change | `skills/README.md` + `skills/meta/writing-for-agents/SKILL.md` + target skill |
| Template/setup flow | `templates/README.md` + `skills/meta/setup-ai-duct-tape/SKILL.md` |
| Recipe change | `recipes/README.md` + target recipe |

## Cross-Reference Invariant

Every `/name` skill reference must resolve to `skills/<category>/<name>/SKILL.md`. If a reference points nowhere, fix it in the same change.
