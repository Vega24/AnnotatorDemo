# AGENTS.md: Annotation Studio Project Constitution

> These are the rules for every coding agent working in this repository. Read the whole file before starting any task.
> It applies to the entire repository. `frontend/AGENTS.md` and `backend/AGENTS.md` add rules for those folders.
> `CLAUDE.md` imports this file, so Codex CLI and Claude Code follow the same rules.
>
> If a work order conflicts with this file, **stop and report the conflict**. Do not resolve it by guessing.
> Product requirements (the *what*) are in `docs/product-spec.md` and have stable IDs (`FR-…`, `NFR-…`).
> This file says *how to work*.

---

## 1. Mission

Annotation Studio is a browser-based, professional image annotation tool for computer vision projects. Domain experts use it in long, focused sessions to draw, name, label, and group regions on images. The results become training data.

These promises must never be broken:

1. **Annotator work is never lost.** This holds through crashes, network loss, and backend redeploys.
2. **Geometry is exact.** All annotation geometry is stored in image pixel coordinates, using one convention throughout.
3. **The workspace is fast and keyboard-driven.** The flow of an expert must not be interrupted.
4. **Backend updates do not disrupt annotators who are working.**

---

## 2. Discovery summary

- **Domain problem:** domain experts must annotate large numbers of images precisely and quickly. The only client is a web browser, and the tool runs on our own server.
- **Product shape:** a single-page vector annotation editor (the main investment) with a minimal backend API. SQLite and a filesystem image store behind it, all behind the Caddy reverse proxy. Two identical API instances allow rolling updates with no downtime.
- **Stack:** TypeScript (strict), React, and Vite. Konva, used directly from code behind a `Renderer` interface. Zustand and Immer, with patches for undo/redo. rbush for hit-testing. Dexie for the IndexedDB write-ahead queue. Python with FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, and Pillow. SQLite in WAL mode. Caddy. Docker Compose. Vitest, Playwright, and pytest. Full rationale: spec §9.
- **Alternatives rejected:**
  - react-konva: React reconciliation costs too much at our shape counts.
  - SVG/DOM rendering: too slow.
  - PixiJS: kept as the future upgrade path behind `Renderer`.
  - Redux.
  - PostgreSQL for the MVP: kept as the upgrade path.
  - A Node backend: the CV ecosystem is in Python.
  - Microservices.
  - Authentication in the MVP.
- **First release scope:** the MVP in spec §3.1, delivered as increments M0–M8 (spec §12, `docs/pr-sequence.md`).
- **Explicit non-goals for the MVP (spec §3.2):**
  - authentication and roles;
  - two people editing the same image at once;
  - review workflows;
  - model-assisted labeling;
  - masks and brushes, rotated boxes, skeletons;
  - video and 3D;
  - gigapixel, TIFF, DICOM, and 16-bit images;
  - mobile and touch;
  - running on more than one host.

  Do not build any of these, even partly, unless a work order says so.

---

## 3. Domain

- **Domain authority:** the human lead (the product owner). The strategic AI turns domain intent into work orders. The executor never decides product behavior.
- **Vocabulary:** spec §4. Use these terms exactly in code, UI text, and docs: *Project, Image, Annotation document, Node, Shape, Group, Label class, Attribute, View state, Image coordinates, Revision*.
- **Core workflow:** open image → draw → label → name → group → finish and advance (`Ctrl+Enter`) → next image.
- **Domain failure modes, ranked by cost.** Design and test against these:
  1. Work silently lost, or silently overwritten by a stale save or another annotator.
  2. Coordinates off by half a pixel, or a different coordinate convention between the UI, the stored data, and the export.
  3. The wrong label applied silently, or a shape changed by accident (for example, a click that moves a shape slightly).
  4. UI lag, or modal dialogs, breaking the expert's flow.
  5. Label colors that cannot be told apart, or overlays that hide image detail.
  6. An export that does not match what was drawn.

---

## 4. Architecture (summary; spec §7–§9 has the detail)

```
frontend/src/
  core/      pure TS domain: geometry, document tree, commands, invariants, tools (FSMs), hit index
  store/     Zustand stores: document+history, editor (tool/selection), view (persisted locally)
  render/    Renderer interface + Konva implementation; viewport (screen<->image transforms)
  tools/     tool registration/wiring (FSM logic lives in core/tools)
  ui/        React panels and chrome
  sync/      IndexedDB write-ahead queue + server sync + locks + recovery
  api/       generated OpenAPI client (generated/ is never hand-edited)
  keymap/    action registry; default keymap generated from docs/keymap.md
backend/app/
  api/ → services/ → repositories/ ; models/ (Pydantic = contract source of truth) ; migrations/
schemas/     generated JSON Schema + OpenAPI (committed, CI-checked for drift)
deploy/      docker-compose.yml, Caddyfile, rollout.sh, backup.sh
```

Dependencies point one way only: `ui → store → core`, and `render → store/core`, and `sync → store/core/api`. **`core/` imports nothing** from React, Konva, DOM globals, stores, or the network. Lint enforces this.

---

## 5. Non-negotiable invariants

Each invariant must be enforced by at least one automated test. Breaking an invariant is a blocking defect, however good the rest of the change is.

| ID | Invariant | Refs |
|---|---|---|
| INV-01 | **No lost work.** Every document change goes through `sync/`. It is written to IndexedDB before any network write. Never bypass or remove the local queue. Never drop pending changes on an error. Never discard local changes automatically when there is a conflict. | NFR-REL-01, FR-PERS-* |
| INV-02 | **Coordinates.** All stored geometry uses image coordinates: `(0,0)` is the top-left *corner* of the top-left pixel, and values are floats. Conversion between screen and image coordinates happens **only** in `render/viewport`. | spec §4 |
| INV-03 | **Commands only.** Every change to the document is a named command in `core/commands` that produces Immer patches. Nothing else writes to the document state. One user gesture is one history entry. | FR-HIST-01 |
| INV-04 | **Validated documents.** The tree, ID, and label invariants (spec §7.3) are checked by the client before a save and by the server on every write. The server **rejects** an invalid document (`422`). It never repairs one silently. | NFR-SEC-03 |
| INV-05 | **View state is separate.** Visibility, lock, expanded/collapsed state, zoom, and image adjustments are never part of the annotation document or of any export. | FR-OVL-06 |
| INV-06 | **`core/` is pure.** No React, Konva, DOM, store, timer, or network imports. It is deterministic and fully unit-testable. | spec §8.2 |
| INV-07 | **Contracts are generated.** Never hand-edit `schemas/` or `frontend/src/api/generated/`. Change the Pydantic models, then run `make contracts`. | spec §8.3 |
| INV-08 | **API v1 is additive only.** Never remove or rename a field, endpoint, or status code, or change its meaning. Clients ignore unknown fields. | NFR-ZDU-03 |
| INV-09 | **Expand/contract migrations.** Every migration must work with the code of the previous release. A contract migration (drop or rename) needs human approval and its own PR. | NFR-ZDU-04 |
| INV-10 | **Safe saves.** Saves are atomic, revision-checked (`If-Match`), and idempotent (`Idempotency-Key` = `mutation_id`). | NFR-REL-02/03 |
| INV-11 | **Keyboard parity.** Every new user action gets an action ID, an entry in `docs/keymap.md` (with a key, or `—` with a stated reason), and an entry in the cheat sheet. | FR-KEY-01/02 |
| INV-12 | **No modal dialogs** in the draw–label–group loop. | FR-UI-04 |
| INV-13 | **Performance budgets are fixed.** Never raise a threshold, update a baseline to hide a regression, or disable a benchmark to make a PR pass. | NFR-PERF-* |
| INV-14 | **Self-contained.** No runtime loading from outside hosts (CDNs, web fonts, analytics, error trackers). The app must work on an isolated internal network. | NFR-SEC-01 |
| INV-15 | **No forced reloads.** Open sessions are never reloaded automatically. An update is announced with a non-blocking banner only. | NFR-ZDU-02 |

---

## 6. Forbidden actions

Unless a work order explicitly says otherwise, never:

- push to `main`, merge any PR, force-push to `main`, or rewrite its history;
- edit `docs/product-spec.md` (requirement text), `AGENTS.md`, `CLAUDE.md`, nested `AGENTS.md` files, perf thresholds or baselines, or the list of required CI checks;
- add a dependency without following §7;
- use react-konva, another canvas or WebGL library, another state library, or a UI kit beyond Radix primitives and Tailwind;
- commit real images, customer data, or annotation exports from real projects. Fixtures must be **synthetic** and produced by `scripts/fixtures`;
- commit secrets or real `.env` values, or access any production or staging server. Run `deploy/rollout.sh` only against the local Compose stack;
- disable, skip, `xfail`, weaken, or delete a test to make the build green. A flaky test is reported, not hidden;
- swallow errors with catch-all handlers in `sync/`, persistence, or the save API;
- call real outside services from tests;
- add telemetry that sends data anywhere except our own backend;
- store annotation data in `localStorage` (it is for view state and settings only);
- refactor or reformat code outside the scope of the work order;
- write `production-ready`, `stable`, `complete`, or `release` in docs, README, UI, or PR text (see §11).

---

## 7. Dependencies

**Approved runtime dependencies**
- Frontend: `react`, `react-dom`, `konva`, `zustand`, `immer`, `rbush`, `dexie`, `@radix-ui/*`, `@tanstack/react-virtual`, `@dnd-kit/*`, `openapi-fetch`, `uuid`.
- Backend: `fastapi`, `uvicorn`, `pydantic`, `pydantic-settings`, `sqlalchemy`, `alembic`, `pillow`, `python-multipart`.
- Infrastructure: `caddy`, Docker Compose.

**Approved dev dependencies**
- Frontend: `vite`, `typescript`, `tailwindcss`, `vitest`, `@testing-library/*`, `@playwright/test`, `fast-check`, `fake-indexeddb`, `eslint` and plugins (including an import-boundaries plugin), `prettier`, `openapi-typescript`.
- Backend: `pytest`, `pytest-cov`, `httpx`, `hypothesis`, `ruff`, `mypy`, `pip-audit`.

**Rules**
- Any other dependency may only be added in a PR with a **"New dependencies"** section that gives: name, pinned version, license, reason, size impact (gzipped bundle change for the frontend), and the alternative that was considered. The strategic review decides whether it stays.
- Licenses: MIT, BSD, Apache-2.0, or ISC. Anything else (including MPL, LGPL, GPL, AGPL, and unlicensed) needs human approval.
- Versions are pinned through `pnpm-lock.yaml` and `uv.lock`. Use the current Node.js LTS (`.nvmrc`) and Python ≥ 3.12 (`.python-version`).
- Before relying on a package, **check that it exists and that the import works.** Do not trust an API from memory: check the installed version's docs or types.

---

## 8. Workflow

1. One work order → one branch → one PR. Branch name: `wo-<NNN>-<short-slug>`.
2. Start from a fresh `origin/main`. If the repository differs from the work order's "Current verified state", report the difference before writing code.
3. Make small commits using Conventional Commits that name the requirement IDs. Example: `feat(draw): close polygon on Enter [FR-DRAW-03]`.
4. Commit only files related to the work order.
5. PR title: `WO-<NNN>: <summary>`. The PR body is the final report (§14).
6. Do not merge. Do not start the next work order.
7. **Repair work orders** fix only the named issue, on the same branch. No new behavior.
8. If you are blocked by something outside the execution VM (missing access, an approval gate, a contradiction in the spec), stop and report the blocker with the evidence. Do not work around it.

---

## 9. Local setup (execution VM)

- You **may and should** install anything the task needs **inside the execution VM**: Node, pnpm, Python, uv, Docker, Playwright browsers, and system libraries. **Do not ask the human to do routine setup.** Report what you installed.
- Durable setup goes into `scripts/` and `docs/dev-setup.md`. The repository must bootstrap on a fresh Ubuntu LTS machine with `make setup`.
- **Canonical commands.** These are a contract. They are created in WO-001 and must keep working. A target whose increment has not landed yet must exit **non-zero** and say which work order adds it. It must never pretend to succeed.

  | Command | Does |
  |---|---|
  | `make setup` | Install toolchains and dependencies |
  | `make dev` | Run frontend and backend dev servers |
  | `make lint` / `make typecheck` | Linters and type checkers (frontend and backend) |
  | `make test` | Unit and integration tests (frontend and backend) |
  | `make test-e2e` | Playwright end-to-end tests against the local stack |
  | `make bench` | CI-tier benchmarks compared with committed baselines |
  | `make bench-render` | Render/fps benchmarks (reference machine only, see §10) |
  | `make contracts` | Regenerate `schemas/` and the TS client; `make contracts-check` fails on drift |
  | `make audit` | `pnpm audit --prod`, `pip-audit`, secret scan |
  | `make check` | lint + typecheck + test + contracts-check + requirements check |
  | `make up` / `make down` | Start or stop the local Docker Compose stack |

- There are no production credentials in the VM. If you ever find any, stop and report.

---

## 10. Testing

**What each kind of change needs**

| Change | Required tests |
|---|---|
| `core/` logic | Unit tests with edge cases and negative cases. Property tests (`fast-check`) for geometry and tree operations. |
| Tools and interactions | Tests of the tool's state machine, plus at least one Playwright test of the user path. |
| API | pytest for the success path **and** the failure statuses (`409`, `412`/`428`, `413`, `422`). Contracts regenerated. |
| `sync/` and persistence | Tests against `fake-indexeddb` and a real test server, not stubbed functions. E2E-02/03 must stay green. |
| Migrations | Upgrade from the previous migration head **with data**. The previous release's code must still work against the new schema. |
| Bug fixes | A regression test that fails before the fix. |

**Rules**
- Test names contain the requirement ID or invariant ID they prove. Example: `test("FR-GRP-02 ungroup preserves child order", …)`.
- The end-to-end scenarios E2E-01…06 (spec §11) must stay green once their milestone has landed.
- Do not mock the thing under test. The question to ask is: *if this broke in the dangerous way, would this test fail?*
- Coverage: `frontend/src/core/` ≥ 90% of lines. Do not write tests just to raise coverage.

**Performance: two tiers. Be honest about which one you ran.**
- **CI tier (`make bench`):** deterministic microbenchmarks of core operations (hit-test, tree operations, command apply, serialization, validation) against committed baselines. A regression above 10% fails.
- **Reference tier (`make bench-render`):** fps, frame time, and time to switch images. These **cannot be measured reliably in headless CI**. They run on the reference machine at milestone sign-off, and the results are committed to `docs/perf/<date>-<milestone>.md`. **Never claim an NFR-PERF fps target is met based on a headless CI run.**

**Reporting vocabulary (use these words exactly):** `passed`, `failed`, `skipped`, `not run`, `blocked`, `out of scope`.
- A skipped test is not a passing test. A test that was not run is not evidence.
- Write "all tests passed" only if the full `make check` **and** `make test-e2e` actually ran and passed.

---

## 11. Documentation contract

These documents must change in the same PR as the behavior they describe:

| Document | Changes when |
|---|---|
| `docs/requirements-status.md` | A requirement's status changes. Status values: `Not started`, `In progress`, `Implemented (unverified)`, `Verified` (automated tests named as evidence), `Validated` (confirmed by a domain expert; **only the human sets this**). |
| `docs/keymap.md` | Any shortcut is added or changed (the source of the generated default keymap). |
| `docs/formats/native.md`, `docs/formats/coco.md` | The format or export mapping changes. |
| `schemas/` | Pydantic models change (generated). |
| `docs/dev-setup.md` | Setup or toolchain changes. |
| `docs/deploy.md`, `docs/runbooks/*` | Deployment, rollout, backup, or restore changes. |
| `docs/adr/NNNN-*.md` | Any departure from spec §8–§9 (for example a new library or a changed boundary). |

- `docs/handoff.md` is maintained by the strategic layer. The executor may propose updates in its report.
- **Release language:** the product is **"pre-alpha, in development"** until the human lead declares otherwise in writing. Docs must state limitations plainly. "Implemented" does not mean "verified", and "verified" does not mean "validated by experts".

---

## 12. Security

- Validate uploads by **content** (magic bytes, then decoding with Pillow) and by size limits. Store files under their content hash, never under the file name the user gave.
- Treat names, notes, and attribute values as untrusted text. Render them as text only: no `innerHTML`, `eval`, or `new Function` with user data.
- Strict CSP with no inline scripts. Security headers are set in the `Caddyfile`.
- No secrets in the repository. Use placeholders such as `AS_EXAMPLE_ONLY`. If a secret appears in output, stop and report.
- Logs: structured JSON. Never log image bytes or full annotation documents at `info` level or above.
- Every PR report includes the safety checks: `git diff --check`, the secret scan from `make audit`, and the dependency audit result.

---

## 13. Approval gates (the human decides, through the strategic layer)

- Merging any PR.
- A new dependency outside §7, or a license not on the approved list.
- Any API change that is not purely additive. Any bump of the document `schema_version`.
- Contract migrations (dropping or renaming columns, tables, or fields).
- Changes to this constitution, the product spec, perf thresholds or baselines, or required CI checks.
- Anything in `deploy/` that targets a real server. Any production deployment.
- Changing the product's release-status wording.

---

## 14. Final report (required; it is also the PR body)

```markdown
## Agent Report: WO-<NNN>

Branch: wo-<NNN>-<slug>
Commit(s): <sha>[, …]
Pull request: <URL, or "not opened: <reason>">   ← never invent a URL

### Summary
- <what changed, in domain terms>

### Requirements
- Implemented: <IDs>
- Partially implemented: <IDs, and what is missing>
- requirements-status.md changes: <ID: old → new>

### Files changed
- <path>: <why>

### Tests (exact commands and results; vocabulary from §10)
- `make check`: passed / failed (<details>)
- `make test-e2e`: <result> (<scenarios>)
- `make bench`: <result vs. baseline, % change for each bench>
- <other commands>: <result>

### Documentation impact
- <docs changed, or "none needed because …">

### New dependencies
- <none> | <name@version, license, reason, size impact, alternative considered>

### Local setup performed in the VM
- <tools installed or configured; whether captured in scripts/docs>

### Safety confirmations
- [ ] No secrets or real data committed (secret scan: <result>)
- [ ] No files changed outside the work-order scope
- [ ] No test skipped, weakened, or reported as passed without running
- [ ] Invariants INV-01…15 respected (list any that were touched: <…>)
- [ ] Dependency audit: <result>

### Deviations from the work order
- <none> | <what and why>

### Known limitations / risks
- …

### Questions for the strategic layer
- … (product or architecture questions only; never routine setup chores)
```
