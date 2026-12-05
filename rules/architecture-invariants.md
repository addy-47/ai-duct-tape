---
description: Structural architecture invariants for code organization, package boundaries, encapsulation, constants, and clean-cut refactoring across all stacks. Read before creating or restructuring modules, packages, or services.
---

# Architecture & Module Invariants

Durable structural standards for organizing code into deep, low-coupling modules. Check `PRODUCT.md` first for the repository's **Maturity Tier** (`POC` | `MVP` | `Production`) and apply the promotion gate before shipping production paths.

---

## 1. Feature-First Layout & Acyclic Dependency Flow

- **Organize by domain/feature first, never by technical layer.** Co-locate a feature's entry handler, domain logic, and data contracts together.
- **Ban catch-all packages.** Directories named `models/`, `services/`, `handlers/`, `common/`, `helpers/`, or `utils/` are forbidden. If a package cannot be named after a single domain or capability, split it by domain.
- **Enforce one-way imports (`Composition Root → Feature → Leaf`):**
  - **Composition Root (`main`):** Wires dependencies, configures middleware, and mounts routes only. Feature packages never wire themselves or register their own routes.
  - **Feature Modules:** Own domain workflows and call downward into leaf adapters. A feature never imports another feature's internal handlers, repositories, or private state.
  - **Leaf Packages (`platform/`, external SDK adapters, storage, serialization):** Depend on nothing above them. Run a dependency-cycle check after structural changes.

---

## 2. Deep Modules, Facades & Consumer-Owned Contracts

- **Build deep modules with narrow Facades:** Every package exposes a small, stable front door (Facade) and keeps internal helpers unexported/private by default. Avoid horizontal sprawl where dozens of internal functions are publicly callable.
- **Define interfaces/traits at the consumer:** The package that *uses* a capability defines the minimal interface/trait it needs; leaf packages return concrete types.
- **Wire via Factories/Constructors:** Construct modules through explicit constructors (`NewX(...)`) that inject dependencies and validate configuration at startup—never via mutable package globals.

---

## 3. Clean Cuts, No Thin Wrappers & Boundary-Driven Splits

- **Zero backward-compatibility shims:** When replacing an internal interface or promoting `POC → Production`, delete legacy fallbacks, dual routing, and compatibility bridges in the same change. Maintain one canonical path.
- **Ban pass-through wrappers and pointer-mutation helpers:** Do not write thin functions that merely forward arguments or mutate caller structs in place. Pass explicit, immutable inputs and return new values.
- **Split files by boundary, not line count:** Keep cohesive domain code in one file even when it grows large. Any new file under 100 lines requires an explicit justification (an import cycle, a trust/layer boundary, or generated code). When a refactor shrinks a file into a thin shell, fold it into its natural sibling immediately.

---

## 4. Constants, Naming & Truthful Metrics

- **Named constants at the top:** Hoist thresholds, timeouts, buffer sizes, and repeated literals to named constants at the top of the file (or domain root). Secrets live in `.env`; non-sensitive runtime config lives in explicit config files.
- **Exact names & concise doc comments:** Name files, types, and functions after their exact behavior (`repository.go`, `ResolveTenantScope`), never vague nouns (`data.go`, `manager.go`, `processThing`). Document every exported/non-trivial function with a concise 1–3 line comment covering inputs, invariants, and outputs.
- **Zero simulated metrics or hardcoded heuristics in production:** Never ship keyword decision trees, magic score multipliers, or placeholder metrics as production logic. Derived values must come from real data aggregates or an explicit model/service call.

---

## 5. Batch Completion Gate

Before closing any implementation batch:
1. **Verify mechanically:** Run the repository's formatter, linter/vet, build, and targeted verification commands in a single batch—leave zero warnings or dead code.
2. **Record state:** Append a concise entry (changes made, verification command + result, open blockers) to `work_log.md` if the repository maintains one.