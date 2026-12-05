# AI Duct Tape

Source-of-truth library for AI coding agent context: rules, roles, skills, templates, and recipes.

This repo is not a product and not a dependency. Copy or install its pieces into a target project.

**Repo:** https://github.com/addy-47/ai-duct-tape

## Quickstart (recommended)

1. Install the setup skill:

```bash
npx skills add addy-47/ai-duct-tape --skill setup-ai-duct-tape
```

2. Run the skill in your target repo:

```text
/setup-ai-duct-tape
```

The setup skill interviews you, installs the selected bundle, and calibrates project files (`PRODUCT.md`, `AGENTS.md`) for the target repo.

## v2 Layout

```text
ai-duct-tape/
├── AGENTS.md                 # Maintainer router for editing this repo
├── README.md                 # This file
├── rules/                    # Stable contracts/invariants loaded by agents
├── roles/                    # Persona boundaries and ownership
├── skills/                   # Workflows grouped by category
│   ├── discovery/            # shape-first, grill-me, validate, architect
│   ├── planning/             # create-spec, create-plan, modify-plan, create-loop, create-tickets, create-sprints
│   ├── execution/            # implement, orchestrate, delegate
│   ├── verification/         # create-test, qa, mutate, review, feedback-review, rca, trace, rustress
│   ├── ml/                   # create-dataset, create-eval
│   └── meta/                 # handoff, retro, report, writing-for-agents, setup-ai-duct-tape
├── templates/                # Calibratable starters (GLOBAL_RULES.md, AGENTS.md, PRODUCT.md)
└── recipes/                  # Task-specific cloud/infra recipes
```

## Skill Categories

| Category | Purpose | Skills |
| --- | --- | --- |
| `discovery/` | Clarify problem and pressure-test direction | `shape-first`, `grill-me`, `validate`, `architect` |
| `planning/` | Turn decisions into specs/plans/tickets | `create-spec`, `create-plan`, `modify-plan`, `create-loop`, `create-tickets`, `create-sprints` |
| `execution/` | Implement and delegate work | `implement`, `orchestrate`, `delegate` |
| `verification/` | Test, review, debug, and prove behavior | `create-test`, `qa`, `mutate`, `review`, `feedback-review`, `rca`, `trace`, `rustress` |
| `ml/` | Dataset and eval workflows | `create-dataset`, `create-eval` |
| `meta/` | Session/docs/setup workflows | `handoff`, `retro`, `report`, `writing-for-agents`, `setup-ai-duct-tape` |

## Host Placement Matrix

| Host | Rules / Roles | Skills | Global rules / instructions |
| --- | --- | --- | --- |
| **Antigravity / `.agents`** | `.agents/rules/` | `.agents/skills/<skill>/` | `~/.gemini/GEMINI.md` (optional) |
| **Claude Code** | `.claude/rules/` or project rules location | `.claude/skills/<skill>/` | `~/.claude/CLAUDE.md` (optional) |
| **OpenCode** | project rules / `.agents/rules/` | `.opencode/skills/<skill>/` or `~/.config/opencode/skills/<skill>/` | `~/.config/opencode/` (optional) |
| **Cursor / Windsurf** | `.cursor/rules/` or `.windsurfrules` | host workflows/skills location | host global config (optional) |

Use the host's native skill location. Keep skill leaf names unchanged.

## Upgrade Model (SemVer)

- Treat tagged releases as SemVer.
- **Patch:** wording/clarity fixes, no workflow contract change.
- **Minor:** new skills/rules/templates or backward-compatible additions.
- **Major:** renamed/removed skills, path changes, or contract changes requiring migration.
- For installed projects, re-run:

```bash
npx skills add addy-47/ai-duct-tape --skill setup-ai-duct-tape
```

Then run `/setup-ai-duct-tape` in upgrade mode (manifest-aware). It should update library files and propose diffs for calibrated project files; it must not overwrite calibrated `AGENTS.md`, `PRODUCT.md`, or `stack-conventions.md` silently.

## Manual Copy (fallback)

If you do not use `npx skills`, copy only what the target project needs:

- `rules/*.md` -> target rules dir
- `roles/*.md` -> target rules/roles dir
- `skills/<category>/<name>/` -> target skills dir as `<name>/`
- `templates/GLOBAL_RULES.md`, `templates/AGENTS.md`, `templates/PRODUCT.md` -> calibrate, then place

## Navigation

- Maintainers editing this repo: [AGENTS.md](AGENTS.md)
- Skill index: [skills/README.md](skills/README.md)
- Rules index: [rules/README.md](rules/README.md)
- Roles index: [roles/README.md](roles/README.md)
- Templates: [templates/README.md](templates/README.md)
- Recipes: [recipes/README.md](recipes/README.md)
- Third-party attribution: [THIRD_PARTY.md](THIRD_PARTY.md)
