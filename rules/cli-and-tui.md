---
description: Cross-stack invariants for building command-line tools (CLIs) and interactive terminal interfaces (TUIs), covering stdout/stderr separation, exit codes, 4-tier config precedence, library decoupling, RAII terminal state restoration, and non-interactive CI compatibility. Read before creating or modifying CLI binaries, subcommands, argument parsers, or TUI screens.
---

# CLI & Terminal UI Standards

Durable architectural standards for building scriptable command-line binaries and interactive terminal UIs across any language. Check `PRODUCT.md` first for the repository's Maturity Tier (`POC` | `MVP` | `Production`) so flag breadth and packaging polish match the build tier without compromising stream hygiene or terminal state safety.

---

## 1. Stream Separation (stdout vs. stderr)

- **stdout is strictly for primary output:** Emit only machine-parseable results (JSON, CSV, generated IDs, file paths) to stdout. Never print banners, spinners, progress bars, or diagnostic logs to stdout — they break pipes (`jq`, CI scripts, subshell capture).
- **stderr is strictly for diagnostics and UX:** Route all warnings, progress indicators, interactive prompts, and error messages to stderr.
- **Machine-readable & TTY-aware modes:** Provide `--json` (or `--output json`) for structured scripting output and `--quiet` / `--verbose` verbosity flags. Automatically disable ANSI escape codes, colors, and animated spinners whenever stdout is not a TTY (`!isatty`) or `NO_COLOR` is set in the environment.

---

## 2. Deterministic Exit Codes & Actionable Errors

- **Standard POSIX exit codes:** Return consistent exit codes across every subcommand:
  - `0`: Success.
  - `1`: General runtime, network, or operational failure.
  - `2`: Invalid CLI flags, missing required arguments, or malformed config usage.
  - `130`: Interrupted by user (SIGINT / Ctrl+C).
- **Actionable errors on stderr:** State what failed, why, and how to fix it in plain language. Never dump raw stack traces or panics to end users unless `--debug` is explicitly passed.

---

## 3. Strict 4-Tier Configuration Precedence

Resolve runtime settings in a deterministic, unidirectional override order:

```text
CLI Flags  >  Environment Variables  >  Project / User Config File  >  Built-in Defaults
```

- **Explicit vs. default config files:** If the user passes `--config <path>` and the file is missing or unreadable, fail fast with exit code `2`. If a default user config path (`~/.config/<app>/config.toml`) does not exist, fall back silently to built-in defaults.
- **Validate startup inputs upfront:** Parse and validate headers, URLs, numeric bounds, and credentials at startup before spawning workers or mutating state.

---

## 4. Thin CLI Entrypoint → Deep Core Library

- **Decouple parsing from domain logic:** Keep argument parsing (clap, cobra, typer, commander) confined to a thin CLI command layer. All domain workflows, state machines, and network clients live in an importable library package/crate.
- **No subprocess-only testing:** Because core logic lives in library modules, integration and unit tests invoke library facades directly rather than shelling out to the compiled binary for every behavior check.

---

## 5. Terminal Safety & Concurrency (Interactive TUIs)

- **Structural RAII terminal restoration:** Encapsulate raw mode, alternate screen buffers, and cursor hiding inside a single guard type (`TerminalGuard` / defer teardown) that restores normal terminal state on normal exit, error, SIGINT/SIGTERM, and panic.
- **Ban `panic = "abort"` in TUI binaries:** Unwinding destructors (`Drop` / defer) must always run so a runtime panic never leaves the user's shell corrupted in raw mode.
- **Non-blocking event loop:** Keep the terminal render and keyboard-input loop decoupled from blocking network, file, or worker tasks so Ctrl+C (SIGINT) and Quit respond immediately without UI freezes.

---

## 6. Non-Interactive & CI Compatibility

- **Never hang on prompts in headless shells:** Every destructive or interactive confirmation prompt must accept a `--yes` / `--force` flag.
- **Fail fast when non-interactive:** If stdin is not a TTY and `--yes` was not supplied, exit immediately with code `2` and an actionable message (`non-interactive shell detected; pass --yes to confirm`) rather than blocking forever waiting for keyboard input.
