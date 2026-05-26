# Design System v2

Implement the relic design system v2 phase by phase.

## Background documents

- **PRD**: `.wiki-sync/design-system-v2.prd.md`
- **Plan**: `.wiki-sync/design-system-v2.plan-1.md` — authoritative for phases, decisions, acceptance criteria, and verification steps
- **Research**: `.wiki-sync/design-system-v2.rnd.md` — read in full before starting; defines the primitive layer and maps each primitive to the duplication finding it resolves
- **Progress**: `.wiki-sync/design-system-v2.progress-1.md`

The PRD describes outcomes; the research doc describes the solution shape; the plan describes how to build it in order. Read all three before writing files.

## Resuming

1. Open `.wiki-sync/design-system-v2.progress-1.md` and identify the first unchecked phase.
2. Open that phase section in the plan and read it in full.
3. Run the phase's P0 / carry-forward checks as specified in the plan before starting work.
4. Implement the phase against its acceptance criteria.

## Sign-off (per phase)

1. Verify **every acceptance criterion** for the phase against the plan — observable criteria via the verification method the plan specifies (typically a Dollop-published URL recorded in progress), structural criteria via grep / DOM inspection / file diff as the plan directs.
2. Run all structural and quality-gate checks the plan specifies for the phase.
3. Mark the phase complete in `.wiki-sync/design-system-v2.progress-1.md` (check both boxes) and update the visual verification URL fields the plan requires.
4. Sync the wiki: `/wiki-sync design-system-v2`.
5. Do not ask the user for sign-off — verification and recording is your responsibility.

## Stopping rule

If a phase completes with > 100k tokens in context, stop. Mark progress, run `/wiki-sync design-system-v2`, then stop. Any context the next session needs that is **not already in the plan or progress file** must be added to this prompt file before stopping.

## Tooling

- This is static HTML/CSS work — no Go toolchain, no `just` targets.
- Use `bash` for file operations (copy, grep, diff).
- Use `dollop create --days 7 design-system/upd` for visual verification when a phase produces or updates an HTML file, then record the resulting base URL and concrete artifact URL(s) in `.wiki-sync/design-system-v2.progress-1.md` (per the plan's verification steps).
- Do not modify any file outside the output directory the plan specifies.
