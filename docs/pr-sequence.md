# PR sequence: one-day OAP build

This is the order in which work orders are issued. The strategic layer maintains this file, and the human lead approves changes to it.
Every work order is written in advance in `docs/work-orders/`. Before issuing one, the strategic layer updates its "Current verified state" from the live `main`.

## Plan of the day

```
            ┌─ Lane B: WO-002 ─► WO-003 ─► WO-010 ──────────────┐
WO-001 ─────┤                                                   ├─► WO-011 ─► WO-012 ─► WO-013 ─► VO-01 ─► AUDIT-01 ─► repairs
            └─ Lane A: WO-004 ─► (WO-005 after WO-002) ─► WO-006 ─► WO-007 ─► WO-008 ─► WO-009 ┘
```

- **Lane A** is the front-end editor. **Lane B** is contracts, infrastructure, and backend. The two lanes touch different folders, so their PRs rarely conflict.
- Merge order inside a lane is strict. A work order starts only after the work orders it depends on are **merged**.
- Every merge is a human decision based on the strategic decision brief (AGENTS.md §13).

| WO | Title | Depends on | Spec increment | Main IDs |
|---|---|---|---|---|
| WO-001 | Scaffold, canonical commands, CI, requirements check | — | M0 | NFR-OBS-01/02 |
| WO-002 | Document/taxonomy models, contracts pipeline, fixtures, CI benches | 001 | M0 | INV-04/07, NFR-SEC-03 |
| WO-003 | Compose stack: Caddy + api-a/api-b, health checks, headers | 002 | M0 | NFR-SEC-04, NFR-OBS-02 |
| WO-004 | Viewer and workspace shell, keymap registry, cheat sheet, E2E harness | 001 | M1 | FR-VIEW, FR-IMG-05/06, FR-UI, FR-KEY-02/03 |
| WO-005 | Editor core: geometry, tree, invariants, commands, history, hit index | 002 | M2 | FR-HIST, INV-02/03/06 |
| WO-006 | Tool framework, Select and Rectangle tools, editing, flat layers list, bench-render | 004, 005 | M2 | FR-DRAW-01/02, FR-EDIT-01/02/04/05 |
| WO-007 | Remaining shapes, vertex editing, z-order, snapping | 006 | M3 | FR-DRAW-03…09, FR-EDIT-03/06/07/08 |
| WO-008 | Labels, names, attributes, overlay controls, context menu | 007 | M4 | FR-LBL, FR-OVL, FR-KEY-05 |
| WO-009 | Groups and hierarchy, layers tree | 008 | M5 | FR-GRP |
| WO-010 | Backend persistence: DB, upload, annotations API, locks | 003 | M6 | FR-PERS (server), FR-IMG-01…04, NFR-REL-02/03 |
| WO-011 | Front-end sync engine, projects, image queue, recovery, conflicts | 009, 010 | M6 | FR-PERS, FR-QUEUE, FR-PROJ, E2E-01/02/03/05 |
| WO-012 | Updates with no downtime: rollout, update banner, runbooks, E2E-04 | 011 | M7 | NFR-ZDU, NFR-REL-04 |
| WO-013 | Export/import (native, COCO), keymap settings, accessibility pass | 012 | M8 | FR-IO, FR-KEY-04, NFR-UX-02/03 |

## End-of-day gates

| Step | What | Who |
|---|---|---|
| VO-01 | Verification-only run on `main` (OAP Appendix C): `make check`, `make test-e2e`, `make bench`, `make audit`. No edits. | Execution agent |
| AUDIT-01 | A cross-model audit (by a different model family) of architecture, INV-01 (no lost work), save safety, zero-downtime rollout, test meaning, and documentation honesty. Archived in `docs/reviews/`. Accepted findings go into `docs/remediation-matrix.md`. | Strategic layer + external model |
| Repairs | Each accepted current-scope finding becomes a narrow repair work order (`WO-R01…`). | Execution agent |
| Release decision | The strategic release brief (OAP §V.2), then the human decision. The status stays **"pre-alpha, in development"** unless the human decides otherwise. | Human lead |

## Honest limits of a one-day build

These cannot truthfully be finished by agents in one day. They stay open in `docs/requirements-status.md` until they are done:
- **Reference-tier performance** (NFR-PERF fps and frame-time targets): needs a run of `make bench-render` on the reference machine.
- **Usability with domain experts** (NFR-UX-01) and every `Validated` status: these need real experts.
- Any requirement whose work order slips stays `Not started` or `In progress`. It is never marked done to fit the schedule.

## Running parallel lanes
- Use one execution VM per lane, or separate clones. Never let two agents share one working tree.
- When a lane must rebase on a newly merged `main`, the agent rebases, reruns `make check`, and reports the result.
