# Design System v2

Implement the relic design system v2 phase by phase.

- **Plan**: `.wiki-sync/design-system-v2.plan-1.md`
- **PRD**: `.wiki-sync/design-system-v2.prd.md`
- **Research** (read this before starting): `.wiki-sync/css-architecture.research.rnd.md`
- **Design skill** (tokens, component vocabulary): `design-system/SKILL.md`
- **Progress**: `.wiki-sync/design-system-v2.progress-1.md`
- **Output**: `design-system/upd/` — all files at this level, no subdirectories

## Before starting

Read the research document in full. It defines the primitive layer in detail, maps each
primitive to the duplication finding it resolves, and includes the correct HTML structure
for key block types. The PRD describes outcomes; the research doc describes the solution shape.

Also read the design SKILL.md — it documents the design tokens, component vocabulary,
and visual principles you must carry forward.

## Source files to copy (do not modify originals)

- `design-system/colors_and_type.css` → `design-system/upd/tokens.css`
- `internal/renderer/assets/highlight.css` → `design-system/upd/highlight.css` (verbatim)
- `internal/renderer/assets/terminal.css` → `design-system/upd/terminal.css` (verbatim)
- `design-system/preview/render.html` → layout reference for `transcript.html` (read only)

## Sign-off rules

After completing each phase:

1. Run all three structural grep checks from the plan's quality gate — all must pass:
   ```sh
   grep -r '\[data-tool' design-system/upd/ --include='*.css' && echo FAIL || echo PASS
   grep -E 'var\(--(font|color|radius|shadow|leading|tracking)-' design-system/upd/compositions.css && echo FAIL || echo PASS
   grep -E '\.(tool|assistant|user|thinking|hook|bash|image|task|error|raw|redacted|compaction|api|system|local|teammate)' design-system/upd/primitives.css && echo FAIL || echo PASS
   ```
2. For phases that produce or update an HTML file: publish as a public gist and confirm
   the gisthost preview URL loads and renders correctly:
   ```sh
   gh gist create --public design-system/upd/components.html design-system/upd/*.css
   # View: https://gisthost.github.io/?{gistID}/components.html
   ```
3. Verify **every acceptance criterion** for the phase against the plan — check observable
   criteria via gisthost, structural criteria via grep/DOM inspection.
4. Mark the phase complete in `.wiki-sync/design-system-v2.progress-1.md` (check both boxes).
5. Sync the wiki: `/wiki-sync design-system-v2`
6. Do not ask the user for sign-off — verification and recording is your responsibility.

## Stopping rule

If a phase completes with > 100k tokens in context, stop. Mark progress, run
`/wiki-sync design-system-v2`, then stop. Any context the next session needs that is
**not already in the plan or progress file** must be added to this prompt file before stopping.

## Tooling rules

- Use `bash` for all file operations (copy, grep, diff).
- No `just` or Go toolchain — this is static HTML/CSS only.
- Use `gh gist create --public` for visual verification after each HTML-producing phase.
- All CSS files go directly in `design-system/upd/` — no subdirectories.
- Do not inline, base64-encode, or symlink CSS into the HTML files — use relative `<link>` tags.
- Do not modify any file outside `design-system/upd/`.
- Google Fonts `@import` in `tokens.css` is the only permitted external resource reference.

---

## Current state

Check `.wiki-sync/design-system-v2.progress-1.md` for completed phases, then resume at
the next unchecked phase in `.wiki-sync/design-system-v2.plan-1.md`.

Before writing any files:
1. Read `.wiki-sync/css-architecture.research.rnd.md` in full.
2. Read `design-system/SKILL.md` in full.
3. Read the next phase section in the plan in full.
4. Run the P0 baseline checks to confirm source assets are present.
