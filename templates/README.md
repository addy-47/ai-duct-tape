# Templates

Starter files calibrated by `/setup-ai-duct-tape`. Copy them into a target project, then replace placeholders.

## Files

| Template | Place in target project | Purpose |
| --- | --- | --- |
| [GLOBAL_RULES.md](GLOBAL_RULES.md) | Global agent config (`~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md`, or host global rules) | Universal behavioral/epistemic invariants across all projects |
| [AGENTS.md](AGENTS.md) | Project root `AGENTS.md` (or host equivalent) | Thin repo router: paths, verification commands, rule/skill routing |
| [PRODUCT.md](PRODUCT.md) | Project root `PRODUCT.md` | Product brief, maturity tier, codebase mode, CUJs, non-goals |

## Calibration

1. Run `/setup-ai-duct-tape` (after installing it with `npx skills add addy-47/ai-duct-tape --skill setup-ai-duct-tape`).
2. Pass 1 installs selected `rules/`, `roles/`, and `skills/`.
3. Pass 2 inspects the target repo and fills placeholders in `AGENTS.md` and `PRODUCT.md`.
4. Keep `AGENTS.md` under ~100 lines. Keep `PRODUCT.md` under ~100 lines. Put detailed contracts in `docs/specs/` or `rules/`.

Do not commit unresolved `<...>` placeholders.
