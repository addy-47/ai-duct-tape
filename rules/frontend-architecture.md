---
description: Cross-stack frontend architecture invariants covering unidirectional layering, deep UI modules, state machines, library-first research, copy dictionaries, the 5 core UI states, typed error contracts, and lifecycle hygiene. Read before creating or modifying frontend pages, components, state, or API clients.
---

# Frontend Architecture & UI Invariants

Durable standards for building maintainable, low-coupling user interfaces across any frontend framework. Check `PRODUCT.md` first for the repository's **Maturity Tier** (`POC` | `MVP` | `Production`) and **Design & Domain Principles** so polish and performance gates match the build tier without compromising accessibility or boundary separation.

---

## 1. Four-Layer Unidirectional Architecture

Keep data transport, state transitions, static content, and visual rendering strictly separated (`Services → State/Machines → Layout/Components`):

1. **`services/` (Transport & DTO Boundary):** Centralize all HTTP, WebSocket, and native IPC calls here. Components never invoke `fetch`, SDK clients, or raw IPC directly. Map wire payloads to typed domain models and normalized backend error codes at this boundary.
2. **`machines/` / `stores/` / `hooks/` (Stateful Logic):** Encapsulate async workflows, caching, and multi-step interactions in deep stateful modules so pages and components read as declarative layout + wiring.
3. **`data/` (Static Content & Copy Dictionaries):** Store static configurations, fixtures, and `<feature>Copy` dictionaries outside components. Keep zero inline UI strings, labels, or mock arrays inside view markup.
4. **`pages/` & `components/` (Presentation Only):** Organize components into feature/domain subdirectories (ban flat, uncategorized `components/` dumps). Pages compose layouts and bind state—they never contain raw network calls or heavy data transformations.

---

## 2. State Machines & State Granularity

- **Model Explicit States Over Colliding Booleans:** Replace combinations of independent flags (`isLoading`, `isError`, `isEmpty`, `isRetrying`) with an explicit discriminated union or finite state machine (`idle | loading | ready | empty | error`) and legal transitions (`SUBMIT`, `RESOLVE`, `FAIL`, `RETRY`) so impossible UI states cannot occur.
- **Isolate Slow Global State from Volatile Local State:** Keep slow-changing state (auth session, theme, feature flags) in global context/stores with targeted selectors. Keep high-frequency updates (streaming tokens, live timers, scroll/pointer coordinates) in local state or mutable refs so they never trigger subtree re-render cascades.
- **Strict Type Safety:** Define explicit interfaces for all component props, state transitions, and service payloads. Treat untyped escapes (`any`) as boundary defects and fix them immediately.

---

## 3. Library-First Research Gate (Anti-NIH)

Before hand-rolling any non-trivial interactive widget, layout primitive, or domain UI (such as accessible overlays, command palettes, data grids, virtualized lists, rich editors, charts, or AI chat interfaces):
1. **Check Existing Primitives:** Inspect installed dependencies and the project's design system first.
2. **Research Maintained Ecosystem Libraries:** Search for battle-tested, accessible libraries compatible with the stack and present a brief build-vs-buy recommendation before writing custom widget logic from scratch.

---

## 4. Copy Architecture & Layman Language

- **Centralized Copy Dictionaries (`<feature>Copy`):** Every feature maintains an immutable copy dictionary (`as const`) for headings, labels, empty states, tooltips, ARIA labels, and user-facing errors.
- **Plain Layman Language:** Write all user-facing copy in active, human-first language focused on user outcomes and recovery. Never expose internal engineering jargon (`"invalid payload schema"`, `"entity instantiation failed"`, `"token expired; re-authenticate"`) in the UI.

---

## 5. Five Core UI States & Typed Error Contracts

Every asynchronous or data-driven view must explicitly handle all **5 Core UI States**:

| State | Required Behavior |
| :--- | :--- |
| **1. Initial / Idle** | Clean baseline layout prior to user action or network fetch. |
| **2. Loading / Skeleton** | Layout-matched skeletons mirroring final dimensions to prevent Cumulative Layout Shift (CLS); disable submit triggers while in flight. |
| **3. Empty State** | Clear visual indicator, concise explanation, and one primary recovery/creation CTA. |
| **4. Success / Optimistic** | Immediate visual feedback; pair optimistic updates with automatic state rollback and a user-safe error toast on failure. |
| **5. Error / Degraded** | Safe, plain-language recovery message plus an explicit retry action (preserve stale data on background revalidation where safe). |

- **Branch on Typed Error Codes Only:** UI error handling must switch on structured backend `error.code` values (`AUTH_REQUIRED`, `SCOPE_FORBIDDEN`, `RATE_LIMITED`)—never by regex-matching or substring-checking human `error.message` strings.

---

## 6. Design Tokens, Accessibility & Lifecycle Hygiene

- **Semantic Tokens Over Raw Values:** Reference semantic design tokens (`color-bg-surface`, `color-text-primary`, `z-modal`) rather than hardcoded hex colors or arbitrary `z-index: 9999` values.
- **Accessibility Baseline (WCAG AA):** Use native semantic elements (`<button>`, `<nav>`, `<dialog>`, `<main>`), enforce keyboard navigation (`Tab`, `Escape` closing only the innermost active overlay), trap focus inside open modals/drawers, maintain `>= 4.5:1` text contrast, and honor `prefers-reduced-motion`.
- **Dormant Closed Subtrees & Clean Teardown:** Closed modals, drawers, and inactive tabs execute zero network calls, timers, or animation loops. Track every timer, observer, subscription, and animation/GPU handle and dispose of it deterministically on unmount.