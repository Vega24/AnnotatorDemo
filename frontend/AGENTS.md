# frontend/AGENTS.md: front-end rules

These rules add to the root `AGENTS.md`. They do not replace it.

## Layers and imports
- The folder layout and dependency direction are as in root §4. They are enforced by the ESLint import-boundaries config. **Never** turn off a boundary rule with an inline comment.
- `src/core/**` must not import from `react`, `konva`, `zustand`, `dexie`, `src/store`, `src/render`, `src/ui`, `src/sync`, or `src/api`. It must not use `window`, `document`, timers, or `fetch` (INV-06).
- `src/api/generated/**` is written only by `make contracts` (INV-07).

## Document and state
- The annotation document lives in `store/document`. It changes **only** by dispatching commands from `core/commands` (INV-03). React components never hold copies of the document in `useState`.
- History is built on Immer `produceWithPatches`. Each history entry stores its patches, inverse patches, a name, and the selection before and after.
- Node IDs are UUIDv7 (`uuid` package, `v7()`), created on the client and never reused.
- View state (`store/view`) is kept in `localStorage` per project and per user. It is never written into the document (INV-05).

## Rendering (Konva, used directly)
- Use `konva` directly from code behind the `Renderer` interface in `render/`. **No `react-konva`.**
- There are three layers: image, annotations, and an interaction overlay. Each subscribes to the store slices it needs and redraws only the nodes that changed. Use Konva caching for static layers.
- Strokes, handles, and hit tolerances have a constant size **on screen**. Compute them from the zoom level; never store them in image units (FR-VIEW-04).
- Screen ↔ image conversion exists only in `render/viewport.ts` (INV-02).
- Hot paths (pointer move, drag, pan, zoom): no React re-render per event, no new objects per frame where it can be avoided, and updates batched with `requestAnimationFrame`.

## Tools
- A tool is a finite state machine in `core/tools/` that implements `Tool { id; cursor; onActivate; onDeactivate; onPointerDown; onPointerMove; onPointerUp; onKeyDown; onKeyUp }`. It returns commands and a preview, and never changes stores directly.
- Use Pointer Events only: no mouse or touch events (FR-KEY-06).
- Shortcuts go through the `keymap/` action registry by action ID. Never compare raw key codes in components (INV-11).

## UI
- Dark neutral theme through Tailwind design tokens. Colors on annotations come only from label classes (FR-UI-03).
- Use the system font stack, or fonts bundled in the build. Nothing from a CDN (INV-14).
- Radix primitives for menus, popovers, and dialogs. Visible focus everywhere. Text contrast meets WCAG 2.1 AA (NFR-UX-02).
- Names, notes, and attribute values are rendered as text nodes only.

## Tests
- Unit and property tests for `core/` (Vitest and `fast-check`). Component tests for panels (Testing Library). User paths with Playwright in `tests/e2e/`. Benchmarks in `tests/perf/`.
- Playwright tests use synthetic fixtures from `scripts/fixtures`, and select elements with `data-testid` or accessible roles, not CSS class names.
