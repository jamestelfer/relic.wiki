# Pickup — resume at Phase 10

## State as of commit `5cc9c09`

Phases 1–9 complete and passing. `just verify` green on main branch.

---

## Next phase: Phase 10 — Syntax highlighting and dark mode

**Requirements**: R28, R29, R34, R35

### What needs doing

- New `internal/highlight` package: `Highlight(code, lang string) (template.HTML, error)`
  wrapping Chroma `HTMLFormatter` with `WithClasses(true)`. Unknown/empty lang → plain `<pre>`.
- Two Chroma CSS rule sets injected into `<head>` once:
  - `github` theme — default (no media query)
  - `github-dark` theme — inside `@media (prefers-color-scheme: dark)`
- No `style="color:..."` inline attributes — class-based only.
- Language inference for `tool_use` code args (R29):
  - `Bash` → `bash`; `Write`/`Edit`/`MultiEdit` → from file extension; `Read` → from extension
- goldmark code fences (Phase 6) updated to call `highlight.Highlight` with fence lang.
- Default theme `github`; `--theme` flag (Phase 11) will pass alternative through.

### Key Chroma API to verify before writing code

```
go doc github.com/alecthomas/chroma/v2/formatters/html
go doc github.com/alecthomas/chroma/v2
```

Chroma is already in go.mod (pulled via goldmark). Check it's at v2.

### Acceptance criteria (from plan)

- `just test ./internal/highlight/...` passes: known lang → non-empty HTML with `<` escaped;
  unknown lang → plain `<pre>`, no error.
- E2E snapshot updated: `<head>` has Chroma CSS for both themes;
  `grep -c 'prefers-color-scheme' fixture.html` ≥ 1.
- No `style="color:` inline attrs in rendered output (class-based only).
- `grep 'src=' fixture.html` empty (self-contained still holds).
- `just verify` passes.

---

## How to resume

```
cd /home/jamestelfer/src/relic
just test ./...          # confirm green baseline
```

Then open `.wiki-sync/kickoff.plan-1.md`, read the Phase 10 section in full,
and begin with one failing test.

After Phase 10 completes:
- Mark done in `.wiki-sync/kickoff.progress-1.md`
- `cd .wiki-sync && git add -A && git commit -m "progress: phase 10 complete" && git push`

---

## Package layout (current)

```
cmd/relic/              main.go + execute() + tests
internal/parser/        Parse() → []Message, []ParseError, error
                        Types: TextBlock, ToolUseBlock, ToolResultBlock,
                               ThinkingBlock, RawBlock, ErrorBlock
internal/renderer/      Render() → HTML via templ components
                        renderMarkdown(), toolIcon(), toolPrimaryArg(),
                        toolResultSummary(), preview consts
internal/ansi/          Convert() wrapping terminal-to-html
```

## Key constraints

- `GOEXPERIMENT=jsonv2` set in justfile — use `encoding/json/v2` throughout
- `plans/` is in `.gitignore` — do NOT create or commit files there
- All plan/progress state lives in `.wiki-sync/` and is pushed to the GitHub wiki
- Snapshots committed; update with `just update-snaps` only for intentional changes
- No JS except the single copy-to-clipboard `<script>` (from Phase 6)
