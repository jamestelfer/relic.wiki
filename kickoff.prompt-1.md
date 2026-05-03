# Pickup

## Prompt

Implement `relic` phase by phase using strict TDD (one test → one implementation → repeat).
The plan is at `plans/relic.md` and the PRD is at `plans/prd.md`.
Phase sign-off is tracked in `plans/progress.md`.

### Sign-off rules

After completing each phase:
1. Verify **every acceptance criterion** listed in the plan for that phase — run the specific
   commands given and check outputs match requirements.
2. Mark the phase complete in `progress.md` yourself (check both boxes).
3. Do not ask the user for sign-off — it is your responsibility to verify and record it.
4. If `just verify` fails, fix it before signing off.

### Stopping rule

If a phase completes with > 100k tokens in context, stop and write current state to `pickup.md`.

### Tooling rules

- Use `run_checks` (not bare `bash`) for all `just` and `go` commands so output is compact.
- Use `just <recipe>` directly — mise tools are on PATH after shell restart.
- All Go commands must run under `GOEXPERIMENT=jsonv2` (the justfile exports this automatically).
- Never use real `~/.claude/projects/` session files as test fixtures — generate synthetic test data.

### TDD rules (from skill)

- Vertical slices only: one RED test → minimal GREEN implementation → repeat.
- Tests verify observable behaviour through public interfaces, not implementation details.
- Snapshots are updated with `just update-snaps` only when the change is intentional.

---

## Current state

Check `plans/progress.md` for completed phases, then resume at the next unchecked phase in
`plans/relic.md`.

Before writing any code:
1. Read the next phase section in `plans/relic.md` in full.
2. Run `just test ./...` to confirm no regressions from prior work.
3. Write the first failing test, then implement, then repeat.
