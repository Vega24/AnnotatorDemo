# Work orders

There is one file per PR. The strategic layer issues them in the order given in `docs/pr-sequence.md`.

## Rules that apply to every work order (not repeated in each file)
- **Governing instructions:** read `AGENTS.md`, plus `frontend/AGENTS.md` and/or `backend/AGENTS.md` for the folders you touch. If a work order conflicts with them, stop and report.
- **Current verified state:** every work order it depends on (`docs/pr-sequence.md`) is merged into `main`. Before issuing a work order, the strategic layer adds the current `main` SHA and any differences from the plan. If the live repository differs, report it before writing code.
- **Local setup:** install whatever you need inside the execution VM, and record it in `scripts/` and `docs/dev-setup.md`. Never ask the human to do routine setup (AGENTS.md §9).
- **Documentation:** update `docs/requirements-status.md` for every ID you touch, plus every document required by AGENTS.md §11.
- **Workflow:** start from fresh `main`. Branch `wo-<NNN>-<slug>`. Commit only related files. Push, and open a PR titled `WO-<NNN>: …`. **Do not merge.**
- **Report:** AGENTS.md §14, exactly, as the PR body.
- **Tests:** follow AGENTS.md §10. Name tests with the IDs they prove. `make check` must pass. Report `make test-e2e` and `make bench` once they exist.
- **Done means:** every acceptance criterion is met **and** proven by a named test, or explicitly reported as not met. A partly finished work order is reported as partial. It is never stretched into a "done" claim.
