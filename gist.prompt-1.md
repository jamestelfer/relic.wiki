Implement the publish-to-gist feature phase by phase using strict TDD.
The plan is at `gist.plan-1.md` and the PRD is at `gist.prd.md`.
Phase sign-off is tracked in `gist.progress-1.md`.

Before writing any code, read and follow the TDD skill at
`/home/jamestelfer/.agents/skills/tdd/SKILL.md` in full. Do not summarise or
reinterpret it — apply it exactly as written.

> **Note:** `plans/` is in `.gitignore` — do **not** create or commit files there.
> All plan/progress state lives in `.wiki-sync/` and is pushed to the GitHub wiki.

### Sign-off rules

After completing each phase:
1. Verify **every acceptance criterion** listed in the plan for that phase — run the specific
   commands given and check outputs match requirements.
2. Mark the phase complete in `gist.progress-1.md` yourself (check both boxes).
3. Sync the wiki using the wiki-sync action: `/wiki-sync gist`
   Do **not** use git directly in `.wiki-sync/`.
4. Do not ask the user for sign-off — it is your responsibility to verify and record it.
5. If `just verify` fails, fix it before signing off.

### Stopping rule

If a phase completes with > 100k tokens in context, stop. Mark progress, run `/wiki-sync gist`,
then stop. Any context the next session needs that is **not already in the plan or progress file**
must be added to this prompt file before stopping — do not rely on a separate notes file.

### Tooling rules

- Use `run_checks` (not bare `bash`) for all `just` and `go` commands so output is compact.
- Use `just <recipe>` directly — mise tools are on PATH after shell restart.
- All Go commands must run under `GOEXPERIMENT=jsonv2` (the justfile exports this automatically).
- Never use real `~/.claude/projects/` session files as test fixtures — generate synthetic test data.
- **Commit after every phase** — do not accumulate multiple phases in one commit.

---

## Current state

Check `gist.progress-1.md` for completed phases, then resume at the next
unchecked phase in `gist.plan-1.md`.

Before writing any code:
1. Read the TDD skill at `/home/jamestelfer/.agents/skills/tdd/SKILL.md` in full.
2. Read the next phase section in `gist.plan-1.md` in full.
3. Run `just test ./...` to confirm no regressions from prior work.
4. Write the first failing test, then implement, then repeat.
