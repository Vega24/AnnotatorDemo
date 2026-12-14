# Project Handoff

*Maintained by the strategic layer. It is a memory aid, not the truth: always check the live repository first (OAP manual §IV.5).*

**Last updated:** 2026-12-14 · **By:** strategic layer (discovery session)

## Current truth
- **Main branch state:** documentation only (constitution, product spec, keymap, PR sequence, work orders WO-001…013).
- **Open PRs:** none.
- **Recently merged PRs:** none.
- **Known CI status:** no CI yet (added in WO-001).

## Product goal
- A browser-based, professional image annotation tool for domain experts (spec §1).
- **Current milestone:** M0 (Foundations). The plan is a **one-day build** in two parallel lanes (`docs/pr-sequence.md`).
- **Release target:** the MVP (spec §3.1). Release wording: **"pre-alpha, in development"**.

## Implemented
- Nothing yet.

## Missing
- Everything in M0–M8 (`docs/pr-sequence.md`).

## Non-negotiable rules (full list in AGENTS.md §5)
- No lost work (INV-01). Image coordinates follow one convention (INV-02). Every document change is a command (INV-03).
- `core/` is pure (INV-06). Contracts are generated (INV-07). API v1 is additive only (INV-08). Migrations are expand/contract (INV-09).
- Performance budgets are never loosened (INV-13). No outside hosts at runtime (INV-14).

## Open questions for the human lead (spec §14)
1. Image domain, resolution, and bit depth. Are TIFF or DICOM likely soon?
2. Rough size of the label taxonomies. Are typed attributes needed from the start?
3. Are rotated boxes, masks, or skeletons needed early?
4. Is a review workflow needed soon after the MVP?
5. Data sensitivity and regulatory needs.
6. Export formats the training pipeline needs.
7. Product name.
8. The reference machine for performance measurements (NFR-PERF): which actual machine?

## Next recommended task
- **WO-001**: scaffold, canonical commands, CI (`docs/work-orders/WO-001.md`).
- After it is merged, start both lanes: **Lane A** with WO-004, and **Lane B** with WO-002.

## Do not do next
- Do not run two agents in the same working tree.
- Do not start WO-011 until both WO-009 and WO-010 are merged.
- Do not mark anything `Validated`, or claim that an NFR-PERF fps target is met, today. Both need the human, real experts, or the reference machine.
