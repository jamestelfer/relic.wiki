# Pickup

## Prompt

Implement the publish-to-gist feature phase by phase using strict TDD (one test → one implementation → repeat).
The plan is at `plans/publish-to-gist.md` and the PRD is at `docs/publish-to-gist.prd.md`.
Phase sign-off is tracked in `.wiki-sync/publish-to-gist.progress.md`.

> **Note:** `plans/` is in `.gitignore` — do **not** create or commit files there.
> All plan/progress state lives in `.wiki-sync/` and is pushed to the GitHub wiki.

### Sign-off rules

After completing each phase:
1. Verify **every acceptance criterion** listed in the plan for that phase — run the specific
   commands given and check outputs match requirements.
2. Mark the phase complete in `.wiki-sync/publish-to-gist.progress.md` yourself (check both boxes).
3. Sync the wiki:
   ```
   cd .wiki-sync && git add -A && git commit -m "progress: phase N complete" && git push && cd ..
   ```
4. Do not ask the user for sign-off — it is your responsibility to verify and record it.
5. If `just verify` fails, fix it before signing off.

### Stopping rule

If a phase completes with > 100k tokens in context, stop. Update progress, sync the wiki,
and stop. Only add a note to `.wiki-sync/pickup.md` if there is something the next session
needs to know that is **not already covered** by the plan or progress file.

### Tooling rules

- Use `run_checks` (not bare `bash`) for all `just` and `go` commands so output is compact.
- Use `just <recipe>` directly — mise tools are on PATH after shell restart.
- All Go commands must run under `GOEXPERIMENT=jsonv2` (the justfile exports this automatically).
- Never use real `~/.claude/projects/` session files as test fixtures — generate synthetic test data.
- **Commit after every phase** — do not accumulate multiple phases in one commit.

### TDD rules (from skill)

- Vertical slices only: one RED test → minimal GREEN implementation → repeat.
- Tests verify observable behaviour through public interfaces, not implementation details.
- Snapshots are updated with `just update-snaps` only when the change is intentional.

---

## Current state

Check `.wiki-sync/publish-to-gist.progress.md` for completed phases, then resume at the next
unchecked phase in `plans/publish-to-gist.md`.

Before writing any code:
1. Read the next phase section in `plans/publish-to-gist.md` in full.
2. Run `just test ./...` to confirm no regressions from prior work.
3. Write the first failing test, then implement, then repeat.
