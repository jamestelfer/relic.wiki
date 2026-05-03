# Plan: relic — Claude Code session → shareable HTML

> Source PRD: `prd.md` (relic v1)

---

## ⚠️ Critical: Go 1.26 alignment

**Go 1.26 was released after the training data cutoff of most models. Do not assume
you know what Go 1.26 looks like. Before writing any code:**

1. Run `go doc builtin` and `go doc` on any stdlib package you intend to use
   to confirm the actual API available in the installed toolchain.
2. Run `go tool fix help` to see all available fixers and their descriptions.
3. Check `go help` for any unfamiliar subcommands — some commands changed shape.
4. **Do not invent APIs.** If uncertain whether a function or type exists,
   use `go doc <pkg>.<Symbol>` to verify before writing code that calls it.
5. Prefer `encoding/json/v2` (enabled by `GOEXPERIMENT=jsonv2`, already set in
   the justfile) over `encoding/json` everywhere in this project. The v2 API
   differs materially from v1 — confirm with `go doc encoding/json/v2` before use.
6. Use the idioms that `go fix` promotes: `any` over `interface{}`, `min`/`max`
   builtins, `slices.*`/`maps.*` functions, `for range N` integer loops.
   Running `go fix ./...` after each phase catches regressions automatically.

---

## Architectural decisions

Durable decisions that apply across all phases:

- **Module path**: `github.com/jamestelfer/relic` (single module, root `go.mod`)
- **Go version**: `go 1.26` in `go.mod`
- **GOEXPERIMENT**: `jsonv2` — set unconditionally in the justfile for all
  recipes; `encoding/json/v2` used throughout instead of `encoding/json`.
- **Package layout**:
  ```
  cmd/relic/          # entrypoint + testable run function
  internal/parser/    # JSONL → []Message (extended incrementally per phase)
  internal/renderer/  # []Message → HTML (templ components)
  internal/highlight/ # Chroma wrapper (Phase 10)
  internal/ansi/      # terminal-to-html wrapper (Phase 9)
  internal/picker/    # huh-based interactive file picker (Phase 12)
  ```
- **Templating**: `templ` (`github.com/a-h/templ`) acquired as a Go tool
  dependency (`go get -tool github.com/a-h/templ/cmd/templ@latest`), invoked
  as `go tool templ`. Generated `*_templ.go` files are committed to the repo.
- **HTML collapsibles**: CSS `<details>`/`<summary>` for all collapsible blocks.
  No JavaScript except the copy-to-clipboard snippet (~10 lines, inline `<script>`).
- **Navigation**: fragment anchors (`#turn-N`), CSS `:target`, no JavaScript.
- **Chroma strategy**: `WithClasses(true)` — CSS emitted once into `<head>`,
  not inline per token. Two `@media`-scoped rule sets: `github` (default) and
  `github-dark` (dark mode).
- **CLI framework**: `github.com/urfave/cli/v2`
- **Logging**: `log/slog` with `github.com/charmbracelet/log` as the slog
  handler; all output to stderr. Stdout reserved for `--output -` HTML streaming.
- **Exit codes**: 0 success · 1 user error (bad flag, file not found) ·
  2 internal error (render failure).
- **Output path resolution order**:
  1. `--output -` → stdout
  2. `--output <path>` → that path
  3. default → input path with `.jsonl` replaced by `.html`
- **Session name resolution order**: `--name` flag → stem of input filename →
  `"untitled"`
- **Testable entrypoint**: `cmd/relic` exposes an internal `execute` function
  accepting parsed options (including an explicit `io.Writer` for HTML output
  and one for log output). `main` wires OS streams; tests call `execute` directly
  without shelling out. This is active from Phase 1.
- **Snapshot testing**: `github.com/gkampitakis/go-snaps` used throughout —
  parser struct snapshots, renderer component snapshots, and full e2e HTML
  snapshots. Update with `just update-snaps`. Snapshots are committed.
- **Tooling acquired via `mise`** (see `.mise.toml`):
  - `go@1.26.0`
  - `golangci-lint@2.11.4`
  - `just@1.49.0`
- **`templ` acquired as a Go tool dependency** — `go get -tool github.com/a-h/templ/cmd/templ@latest`
  adds a `tool` directive to `go.mod`; invoked as `go tool templ`.

---

## Normalization notes

Requirements R1–R35 in the PRD map cleanly to EARS patterns with minor wording
tightening:

- R10, R13: If…then (defensive/error paths).
- R5, R6, R7, R8, R33, R35: Optional Feature (Where).
- R2: Event-driven (When invoked with no arguments…).
- R3: Event-driven (When a path argument is provided…).
- R11 spans Phases 1 and 2 — top-level fields parsed first, content array added
  in Phase 2 as text blocks are introduced.
- R12 spans Phases 2, 8, 9 — parser extended incrementally as each block type
  is rendered.

---

## P0 baseline and standard quality gate

### Tooling setup (run once before Phase 1)

**.mise.toml**
```toml
[tools]
go = "1.26.0"
"golangci-lint" = "2.11.4"
just = "1.49.0"
```

After `go mod init`, acquire templ as a Go tool dependency:
```
go get -tool github.com/a-h/templ/cmd/templ@latest
```
This adds a `tool` directive to `go.mod`. Invoke as `go tool templ`.

**justfile**
```just
# All go commands run under GOEXPERIMENT=jsonv2.
# This enables encoding/json/v2 in the standard library.
export GOEXPERIMENT := "jsonv2"

# Run templ code generation (must run before build/test).
# templ is a Go tool dependency (go.mod 'tool' directive); no separate install needed.
generate:
    go tool templ generate ./...

# Apply go fix upgrades (run after generate, before lint/test).
fix:
    go fix ./...

# Format
fmt:
    go fmt ./...

# Build
build: generate
    go build ./...

# Lint
lint: generate
    golangci-lint run ./...

# Test — accepts optional arguments to target specific packages or tests.
# Examples:
#   just test                                    # run all tests
#   just test ./internal/parser/...             # one package
#   just test -run TestParse -v ./...           # named test, verbose
test *args="./...": generate
    go test {{args}}

# Update go-snaps golden snapshots.
# Examples:
#   just update-snaps                            # update all
#   just update-snaps ./internal/parser/...     # one package
update-snaps *args="./...": generate
    UPDATE_SNAPS=true go test {{args}}

# Full verify: generate → fix → fmt → build → lint → test
verify: generate fix fmt build lint test
```

### P0 checklist (must pass before Phase 1)

- [ ] `mise install` completes without error
- [ ] `go version` reports `go1.26.0`
- [ ] `go mod init github.com/jamestelfer/relic` succeeds; `go.mod` has `go 1.26`
- [ ] `go get -tool github.com/a-h/templ/cmd/templ@latest` adds `tool` directive to `go.mod`
- [ ] `go tool templ` prints usage
- [ ] `just generate` succeeds (no-op on empty project)
- [ ] `just build` succeeds
- [ ] `just test` passes (0 tests, exit 0)
- [ ] `just lint` passes
- [ ] `just verify` passes end-to-end

**If any P0 item fails, stabilize before starting Phase 1.
Re-run `just verify` before marking each phase complete.**

---

## Phase 1: Tracer bullet — file → unstyled header

**EARS requirements**: R1, R4, R11 (partial: `role`, `timestamp`, `model`), R16

### Why this phase exists

Establish that the full pipeline fires: a real JSONL file goes in, a real HTML
file comes out. Every later phase enriches a working artifact. The e2e snapshot
test wired here becomes the quality gate for all subsequent phases.

### Locked decisions (non-negotiable)

- `parser.Parse(r io.Reader) ([]Message, error)` — `Message` carries `Role`,
  `Timestamp` (`*time.Time`, best-effort parse), `Model`; `Content` field not
  yet populated (or typed as `json.RawMessage` to be decoded later).
- Turn count = number of messages where `Role == "user"`.
- `renderer.RenderHeader` (or equivalent templ component) produces a minimal
  valid HTML document containing the session banner only — unstyled, no external
  refs required yet.
- Session banner fields: session name (filename stem), file path, date of first
  message, total turn count (R16).
- Output written to input path with `.jsonl` replaced by `.html` (R4). No flags yet.
- Testable entrypoint active: `execute(opts options, out, errOut io.Writer) error`
  in `cmd/relic`. `main` calls it with OS streams. Tests call it directly.
- E2E snapshot test in `cmd/relic/` uses `go-snaps`: call `execute` with a
  fixture path and a temp output path, read the resulting `.html`, call
  `snaps.MatchSnapshot(t, html)`.

### Flex zone (implementation choice allowed)

- Whether `Content` is `json.RawMessage` or simply omitted from the struct for now.
- Exact CSS (none is fine — "unstyled" is the goal).
- How `Timestamp` parse failure is handled (zero value or nil pointer).

### Open questions / risk burn-down

- **jsonv2 and top-level decode**: Before writing the parser, run
  `go doc encoding/json/v2.Unmarshal` to confirm the call signature and options
  pattern. It differs from v1.
- **Real JSONL shape**: Inspect an actual `~/.claude/projects/**/*.jsonl` file
  before finalising struct tags. The PRD describes the schema but field names
  must be verified against real data.

### End-to-end behaviour to implement

`relic session.jsonl` reads the file, parses each line to extract top-level
message fields, counts user-role messages as turns, and writes a minimal HTML
file to `session.html`. The HTML contains a session banner with name, path,
first-message date, and turn count. No styling required.

### Acceptance criteria

- [ ] `[observable]` `relic testdata/fixture.jsonl` exits 0 and writes
  `testdata/fixture.html` containing the session banner.
- [ ] `[observable]` E2E snapshot test passes: `just test ./cmd/relic/...`
  produces a committed snapshot of the HTML output.
- [ ] `[observable]` Parser snapshot test passes: `just test ./internal/parser/...`
  produces a committed snapshot of the parsed `[]Message` struct for the fixture.
- [ ] `[observable]` `just verify` passes.

### Verification

`just test -v ./...`. Open `testdata/fixture.html` in a browser and confirm the
banner renders. Run `just verify`.

### Replan triggers

- `encoding/json/v2` unmarshal API requires a substantially different parser
  structure than anticipated — spike decode of a single message before writing
  the full parser.
- Real JSONL field names differ from PRD assumptions — update struct tags and
  replan if the schema diverges significantly.

---

## Phase 2: Text content — parse and render message bodies

**EARS requirements**: R9, R11 (complete), R12 (text blocks only), R20 (partial)

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

The Phase 1 output is a header with no content. This phase makes the rendered
HTML actually show what was said — the messages appear in order with their text
bodies. Sessions become readable for the first time.

### Locked decisions (non-negotiable)

- `parser.Parse` extended: `Message.Content` decoded as `[]ContentBlock`.
  `ContentBlock` is an interface; `TextBlock` is the only concrete type added
  this phase. Unknown types stored as opaque `RawBlock` (rendered plainly for
  now; proper error handling comes in Phase 7).
- Each line of the JSONL file is decoded independently (R9). A decode failure
  at this stage is a fatal parse error (non-fatal skipping comes in Phase 7).
- Messages rendered in document order (R20 partial — grouping into turns deferred
  to Phase 3).
- Text block content rendered as plain text (no Markdown yet — that is Phase 6).
- Parser snapshot tests extended to cover `TextBlock` decode round-trip.
- E2E snapshot updated to include message bodies.

### Flex zone (implementation choice allowed)

- Whether `RawBlock` stores raw bytes or a decoded `map[string]any`.
- Visual separation between messages (a horizontal rule, role label, or nothing
  at this stage — function over form).

### End-to-end behaviour to implement

`relic session.jsonl` now produces HTML that lists each message in order with
its role and text content rendered as plain text. Non-text content blocks appear
as a placeholder or are silently skipped (formal handling in Phase 7).

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated and passing: HTML contains message
  bodies in fixture order.
- [ ] `[observable]` Parser snapshot covers: single text block, multiple text
  blocks in one message, message with no content.
- [ ] `[structural]` `ContentBlock` interface and `TextBlock` concrete type
  defined; `RawBlock` defined for unknown types.
- [ ] `[observable]` `just verify` passes.

### Verification

`just test -v ./...`. Open updated `fixture.html` and confirm message text
is visible. Run `just update-snaps` only when snapshot changes are intentional.

### Replan triggers

- The `ContentBlock` interface design proves awkward for the templ component
  type switch — reconsider the interface shape before adding more block types.

---

## Phase 3: Document structure + timestamps

**EARS requirements**: R14, R20 (complete), R21, R22

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

The output is currently a flat list of messages with no structure. This phase
groups messages into turns, makes the HTML self-contained (no external refs),
and adds timestamps so each message is temporally anchored.

### Locked decisions (non-negotiable)

- A **turn** = one user message and the assistant response(s) that follow it.
  Turn sections are rendered with `id="turn-N"` (1-indexed, counting user turns).
- Self-contained HTML (R14): all CSS is inline in `<head>`; no `<link>`,
  no `<script src>`, no external URLs. Verified by test.
- Timestamp display (R21): relative time (e.g. `"2m later"`) in the message
  header; absolute ISO timestamp as `title` attribute.
- First message shows absolute timestamp, not relative (R22).
- Relative time is calculated from the session's first message timestamp.

### Flex zone (implementation choice allowed)

- CSS design — functional over aesthetic at this stage.
- Relative time formatting helper (e.g. `"2m"`, `"1h 3m"`, `"just now"`).
- Whether turns are `<section>`, `<article>`, or `<div>` elements.

### End-to-end behaviour to implement

Output HTML groups messages into turn sections, each with an `id`. The document
`<head>` contains all styles inline. Each message header shows a timestamp:
the first message shows an absolute date/time; all others show relative elapsed
time with the absolute value in a `title` attribute.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated: output contains `id="turn-1"` etc.,
  timestamp elements on each message, first message has absolute timestamp.
- [ ] `[observable]` `grep -c 'https\?://' fixture.html` returns 0 (no external
  resources).
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- Turn count in the banner (Phase 1) must still equal the number of `id="turn-N"`
  sections.

### Replan triggers

- Timestamp field is absent from most real messages — if relative time
  calculation is not feasible, simplify to absolute-only and update R21/R22
  acceptance criteria.

---

## Phase 4: TOC and prev/next navigation

**EARS requirements**: R17, R18

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Long sessions are hard to scan without navigation. TOC and prev/next controls
let the user jump directly to a turn and step through the session linearly.

### Locked decisions (non-negotiable)

- TOC contains one entry per user turn, labelled with the first line of the
  user message text truncated to ≤80 characters (R17).
- TOC entries are fragment links (`href="#turn-N"`).
- Prev/next controls are `<a>` tags pointing to `#turn-(N-1)` and `#turn-(N+1)`.
  First turn has no prev; last turn has no next.
- Turn `id` attributes established in Phase 3 are the stable anchor targets —
  do not change them.

### Flex zone (implementation choice allowed)

- TOC placement (sidebar, top of page, floating).
- Prev/next button styling.
- Truncation: truncate at 80 chars on the first line of the text block; if the
  first content block is not a text block, use `"(non-text message)"` or similar.

### End-to-end behaviour to implement

Rendered HTML includes a TOC listing each user turn with a truncated label and
a fragment link. Prev/next `<a>` controls appear per turn. Clicking TOC entries
and prev/next links in a browser navigates to the correct turn section.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated: TOC present, entry count equals
  number of user turns in fixture, prev/next links present on turn sections.
- [ ] `[observable]` Manual browser check: TOC links scroll to correct turn;
  prev/next move sequentially.
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- Self-contained constraint (R14) — TOC must not introduce external refs.

### Replan triggers

- Fixture has only one turn — extend fixture to at least three turns so
  prev/next is meaningfully testable before writing the phase.

---

## Phase 5: J/K keyboard navigation

**EARS requirements**: R19

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Keyboard navigation makes the rendered HTML usable as a document browser
without reaching for the mouse. Implemented entirely in CSS — no JavaScript.

### Locked decisions (non-negotiable)

- Implemented via CSS `:target` pseudo-class and anchor links only. Zero
  JavaScript (R19 is explicit).
- `J` navigates to the next turn; `K` to the previous turn. Implemented as
  visually positioned `<a>` elements that receive keyboard focus and activate
  on Enter, or as CSS `:target`-driven visibility of per-turn next/prev anchors.
- The approach must not break existing prev/next `<a>` links from Phase 4.

### Flex zone (implementation choice allowed)

- Exact CSS `:target` selector strategy. One known approach: each turn section
  contains hidden `<a>` links to adjacent turns; `:target ~ .controls` CSS
  makes the relevant controls visible when that turn is targeted.
- Whether `J`/`K` are literal `<a accesskey="j">` elements or purely
  CSS-driven.

### Open questions / risk burn-down

- **CSS-only keyboard nav feasibility**: Prototype the `:target` approach in
  isolation in a scratch HTML file before integrating. Verify in at least one
  real browser. If CSS-only is not achievable without JS for this UX, flag
  immediately and replan — do not silently add JavaScript.

### End-to-end behaviour to implement

With a multi-turn session open in a browser, pressing J moves focus to the next
turn (or activates the next-turn link); pressing K moves to the previous turn.
Behaviour is purely CSS and anchor-link driven.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated (minimal HTML change expected — mostly
  added anchor elements or CSS rules).
- [ ] `[observable]` Manual browser check: J/K navigate between turns; no
  JavaScript executes (browser DevTools shows no JS events fired).
- [ ] `[structural]` No new `<script>` tags introduced.
- [ ] `[observable]` `just verify` passes.

### Replan triggers

- CSS-only J/K is not achievable in a usable way — document the constraint,
  remove R19 from scope or accept a JS fallback, and update the plan.

---

## Phase 6: Markdown rendering

**EARS requirements**: R15, R23

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Text blocks in Claude Code sessions are Markdown. Rendering them as plain text
(current state) loses all structure — headings, lists, code fences. This phase
makes the output readable as a document rather than raw text.

### Locked decisions (non-negotiable)

- `text` content blocks are rendered through goldmark (R23). Plain text
  rendering from Phase 2 is replaced entirely.
- Copy-to-clipboard `<script>` block is added in this phase, scoped to code
  blocks produced by goldmark (R15). It is the **only** `<script>` block in
  the document — verified by test from this phase onward.
- Code blocks rendered by goldmark at this stage are unstyled (syntax
  highlighting comes in Phase 10).

### Flex zone (implementation choice allowed)

- goldmark extension configuration (tables, strikethrough, etc. — enable
  sensible defaults).
- Copy-to-clipboard script implementation (~10 lines; copy button per `<pre>`).

### End-to-end behaviour to implement

Text blocks in the rendered HTML are processed through goldmark: headings,
bold, italic, lists, and code fences render as HTML elements. Code blocks have
a copy-to-clipboard button. The document contains exactly one `<script>` block.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated: Markdown structure visible in output
  (e.g. `<h1>`, `<ul>`, `<code>` elements present for fixture content containing
  Markdown).
- [ ] `[observable]` `grep -c '<script' fixture.html` returns exactly 1.
- [ ] `[observable]` Renderer snapshot tests for the text block templ component
  cover: plain text, heading, code fence, inline code.
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- Self-contained constraint (R14) — goldmark must not emit external image/link
  refs that break the no-external-resource rule.
- Turn count and anchor IDs from Phase 3 — Markdown rendering must not alter
  document structure outside the message content area.

### Replan triggers

- goldmark's output requires sanitization for XSS in real session content —
  evaluate and add a sanitization step if needed.

---

## Phase 7: Error handling

**EARS requirements**: R10, R13

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Real session files may contain malformed lines or future content block types
not yet supported. Crashing or silently dropping content is worse than a
visible, positioned error callout. This phase makes `relic` robust against
dirty input.

### Locked decisions (non-negotiable)

- A malformed JSONL line (R10): skip the line; emit a `slog.Warn` to stderr;
  include a visible error callout element in the rendered HTML at the position
  of the failed line, showing the line number and error.
- An unknown content block `type` (R13): produce a `RawBlock` that renders as
  a fenced raw JSON block in the output. Not an error — just unknown content,
  preserved verbatim.
- `parser.Parse` returns `([]Message, []ParseError, error)` — `[]ParseError`
  for per-line non-fatal failures; `error` for terminal I/O failure.
  (Adjust from Phase 1 signature if needed — this is the finalised shape.)
- `ParseError` carries: line number, raw line bytes, underlying error.

### Flex zone (implementation choice allowed)

- Visual styling of the error callout (a red box, a `<details>` with the raw
  line, etc.).
- Whether `RawBlock` renders the type name in the fence header.

### End-to-end behaviour to implement

Given a fixture JSONL with one malformed line and one unknown block type:
the output HTML contains all valid messages, an error callout at the position
of the malformed line, and a fenced JSON block where the unknown content type
appears. `slog.Warn` is emitted to stderr for the malformed line.

### Acceptance criteria

- [ ] `[observable]` Parser snapshot test covers: malformed line produces
  `ParseError` with correct line number; remaining messages are parsed correctly.
- [ ] `[observable]` E2E snapshot updated with error-fixture: error callout and
  raw JSON fence present in output HTML.
- [ ] `[observable]` `just test -run TestMalformed -v ./...` emits a warning
  to stderr and exits 0.
- [ ] `[observable]` `just verify` passes.

### Replan triggers

- Changing `parser.Parse` return signature from Phase 1 cascades into the
  renderer and `cmd/relic` — make the signature change first and fix all
  call sites before proceeding.

---

## Phase 8: tool_use and thinking blocks

**EARS requirements**: R12 (tool_use, thinking), R24, R26, R30, R31, R32, R33

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

`tool_use` and `thinking` blocks are the primary non-text content in Claude Code
sessions. Without rendering them, the output shows only the conversational text
and hides all agentic action. This phase makes tool calls and internal reasoning
visible as navigable, collapsible sections.

### Locked decisions (non-negotiable)

- `ToolUseBlock` and `ThinkingBlock` added as concrete `ContentBlock` types;
  parser extended to decode them.
- `tool_use` rendered as `<details>`/`<summary>` (R24). Summary line: tool icon
  + tool name + first line of primary argument (command, path, or query).
- `thinking` rendered as `<details>`/`<summary>` labelled "Internal reasoning"
  with initial visible height controlled by `THINKING_PREVIEW_LINES` (R26).
- Preview line constants defined in a single co-located block in
  `internal/renderer/` with comment marking them as tuning targets (R30):
  ```go
  // Tuning targets: adjust to control initial visible line counts.
  const (
      ToolUsePreviewLines    = 5
      ToolResultPreviewLines = 10
      ThinkingPreviewLines   = 8
  )
  ```
- Collapsed sections use CSS `max-height` (line-height × preview constant) on
  the content child; `[open]` removes `max-height` (R31). No JavaScript.
- Tool icon map as a package-level `var` (maps cannot be `const`) with all R32
  entries; missing keys fall back to `⚙` (R33).

### Flex zone (implementation choice allowed)

- Which argument field counts as "primary" for each tool name (command for
  `Bash`, path for `Read`/`Write`/`Edit`, etc.).
- Line-height value used for `max-height` calculation (a reasonable default
  such as `1.5em` is sufficient).

### End-to-end behaviour to implement

A session fixture containing `tool_use` and `thinking` blocks produces HTML
with collapsible `<details>` sections. `tool_use` summaries show icon, name,
and argument preview. `thinking` sections show "Internal reasoning" with a
fixed preview height. All sections expand on click with no JavaScript.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated: `<details>` elements present for
  each `tool_use` and `thinking` block in fixture.
- [ ] `[observable]` `grep -c '<details' fixture.html` equals count of tool_use
  + thinking blocks in fixture.
- [ ] `[observable]` Renderer snapshot tests for `ToolUseBlock` and
  `ThinkingBlock` components.
- [ ] `[structural]` Preview constants defined in single co-located block with
  tuning comment.
- [ ] `[structural]` Tool icon map has all R32 entries; `⚙` fallback covered
  by a unit test.
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- TOC entry labels (Phase 4) derive from the first content block of each user
  turn — if a user turn starts with a `tool_use` block, the truncation logic
  must handle a non-text first block gracefully.

### Replan triggers

- `ToolUseBlock` input schema differs from PRD assumptions — inspect a real
  session file for `tool_use` field names before implementing.

---

## Phase 9: tool_result and ANSI conversion

**EARS requirements**: R12 (tool_result), R25, R27

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

`tool_result` blocks carry the output of every tool call — terminal output,
file contents, search results. They are often the most information-dense part
of a session. ANSI sequences from terminal output must be converted to styled
HTML spans rather than appearing as raw escape characters.

### Locked decisions (non-negotiable)

- `ToolResultBlock` added as concrete `ContentBlock` type; parser extended.
- `tool_result` rendered as `<details>`/`<summary>` (R25). Summary: exit status
  or first line of output.
- `internal/ansi` package: `Convert(raw string) template.HTML` wrapping
  `terminal.Render([]byte)` from `github.com/buildkite/terminal-to-html/v3`.
  Used as a library, not shelled out.
- `tool_result` content containing ANSI sequences passed through `ansi.Convert`
  before rendering (R27). Plain content passes through unchanged.
- `ToolResultPreviewLines` constant from Phase 8 applies to `tool_result`
  collapsed height.

### Flex zone (implementation choice allowed)

- ANSI detection strategy: checking for ESC byte (`\x1b`) presence before
  calling `ansi.Convert`, or always passing through (terminal-to-html is
  idempotent on plain text).

### End-to-end behaviour to implement

A session fixture with `tool_result` blocks containing ANSI sequences produces
HTML where those sequences are rendered as styled `<span>` elements — no raw
escape characters in the output. Plain `tool_result` content renders as-is.

### Acceptance criteria

- [ ] `[observable]` E2E snapshot updated: `tool_result` `<details>` blocks
  present; ANSI escape byte (`\x1b`) absent from rendered HTML.
- [ ] `[observable]` `just test ./internal/ansi/...` passes: a string with a
  known ANSI colour code produces an HTML `<span>` with a `style` attribute;
  plain text passes through unchanged.
- [ ] `[observable]` Renderer snapshot test for `ToolResultBlock` component.
- [ ] `[observable]` `just verify` passes.

### Replan triggers

- `terminal-to-html` library API differs from `terminal.Render([]byte)` — run
  `go doc github.com/buildkite/terminal-to-html/v3` before implementing.

---

## Phase 10: Syntax highlighting and dark mode

**EARS requirements**: R28, R29, R34, R35

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Code is everywhere in Claude Code sessions — bash commands, file contents,
diffs. Unstyled monospace is functional but hard to read. Syntax highlighting
and dark mode support complete the rendering quality for technical content.

### Locked decisions (non-negotiable)

- `internal/highlight` package: `Highlight(code, lang string) (template.HTML, error)`.
  Wraps Chroma `HTMLFormatter` with `WithClasses(true)`. Unknown/empty `lang`
  returns the code in a plain `<pre>` without error.
- Two Chroma CSS rule sets injected into `<head>` (R34, R35):
  - `github` theme: default, no media query wrapper.
  - `github-dark` theme: inside `@media (prefers-color-scheme: dark)`.
- No inline `style="color: ..."` attributes on tokens — class-based only.
- Language inference for `tool_use` code arguments (R29):
  - `Bash` → `bash`
  - `Write`, `Edit`, `MultiEdit` → inferred from file extension in path argument
  - `Read` → inferred from file extension
  - Unknown tool → no highlighting (plain `<pre>`)
- Default theme is `github`; `--theme` flag (Phase 11) will pass an alternative
  name through to `highlight.Highlight`.
- goldmark code fences from Phase 6 are updated to use `highlight.Highlight`
  with the language from the fence info string.

### Flex zone (implementation choice allowed)

- Whether Chroma CSS strings are computed in a `sync.Once` or per render call.
- Exact CSS scoping for light/dark rule sets (body class vs media query only).

### End-to-end behaviour to implement

Code fences in text blocks and code arguments in `tool_use` blocks are
syntax-highlighted using Chroma. The document `<head>` contains both `github`
and `github-dark` CSS. Dark mode switches themes automatically based on system
preference.

### Acceptance criteria

- [ ] `[observable]` `just test ./internal/highlight/...` passes: known language
  produces non-empty HTML with `<` escaped in code body; unknown language
  returns plain `<pre>` without error.
- [ ] `[observable]` E2E snapshot updated: `<head>` contains Chroma CSS for
  both themes; `grep -c 'prefers-color-scheme' fixture.html` ≥ 1.
- [ ] `[structural]` No `style="color:` inline attributes in rendered output
  (class-based only).
- [ ] `[observable]` `grep 'src=' fixture.html` returns empty (self-contained
  constraint still holds after adding Chroma CSS).
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- Self-contained constraint (R14) — Chroma CSS must be emitted inline into
  `<head>`, never as an external file reference.
- The single `<script>` constraint (R15) — adding Chroma must not introduce
  additional script blocks.

### Replan triggers

- Chroma v2 `HTMLFormatter` API differs from expected — run
  `go doc github.com/alecthomas/chroma/v2/formatters/html` before implementing.

---

## Phase 11: CLI flags

**EARS requirements**: R3, R5, R6, R7, R8

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

The binary currently has a hardwired output path and no way to override the
theme or session name. This phase exposes the full flag surface, making `relic`
usable as a composable tool (`--output -` for piping, `--theme` for
customisation, `--name` for labelling).

### Locked decisions (non-negotiable)

- `github.com/urfave/cli/v2` for flag parsing and `--help` generation.
- Flags: `--output` (string, default `""`), `--theme` (string, default
  `"github"`), `--name` (string, default `""`).
- Exit codes: 0 success · 1 user error (bad flag, file not found) ·
  2 internal error (render failure). Enforced via `cli.ExitErrHandler` or
  explicit `os.Exit` calls.
- `--output -` writes HTML to stdout; no other code path writes to stdout (R6).
- `--theme <name>` passed through to `highlight.Highlight`; an unknown theme
  name is a user error (exit 1) (R7).
- `--name <label>` overrides the banner session name (R8).
- When a path argument is provided, the picker is not invoked (R3). This is
  the explicit complement to Phase 12's picker.
- E2E snapshot tests extended to cover: `--output -` (snapshot stdout),
  `--name` override visible in banner, unknown file exits 1.

### Flex zone (implementation choice allowed)

- Whether unknown `--theme` values are validated eagerly (at flag parse) or
  lazily (at render time).
- `--help` text wording.

### End-to-end behaviour to implement

All flag combinations work: `relic session.jsonl`, `relic --output out.html
session.jsonl`, `relic --output - session.jsonl`, `relic --theme monokai
session.jsonl`, `relic --name "My run" session.jsonl`. Bad input exits 1.
Render failures exit 2. `--help` describes all flags.

### Acceptance criteria

- [ ] `[observable]` `relic --output - fixture.jsonl` writes HTML to stdout,
  nothing else to stdout.
- [ ] `[observable]` `relic nonexistent.jsonl` exits 1.
- [ ] `[observable]` `relic --help` output lists all three flags with
  descriptions.
- [ ] `[observable]` E2E snapshot tests cover `--output -` and `--name`
  permutations.
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- `--output -` must not interleave with `slog` output — confirm no log handler
  writes to stdout.

### Replan triggers

- `urfave/cli/v2` API has changed — run `go doc github.com/urfave/cli/v2`
  before implementing.

---

## Phase 12: Interactive session picker

**EARS requirements**: R2

**Carry-forward**: Re-run `just test ./...` before starting. Fix regressions.

### Why this phase exists

Make `relic` ergonomic when invoked bare. A user who can't remember the exact
path to their session file gets an interactive menu rather than an error.

### Locked decisions (non-negotiable)

- `internal/picker.Pick() (string, error)` — returns chosen path or error.
  User abort (Ctrl-C / Esc) returns a sentinel error; `main` exits 0 cleanly
  on abort.
- Discovery: `fs.WalkDir(os.DirFS(homeDir), ".claude/projects", ...)` filtering
  `.jsonl` files. Avoids the `**` glob limitation of `filepath.Glob`.
- Sort: by file modification time, descending (most recent first).
- Display: paths relative to `~` (e.g. `~/.claude/projects/foo/bar.jsonl`).
- `huh` imported only in `internal/picker/`; no other package imports it.
- Invoked from `main` only when `cli.Args().First()` is empty (R2 / R3
  complement).
- No `.jsonl` files found → exit 1 with a human-readable message.

### Flex zone (implementation choice allowed)

- `huh` form/select configuration (title, height, filter-as-you-type).
- Whether `Pick` accepts an `io.Writer` for the TUI output or uses the default
  terminal.

### Open questions / risk burn-down

- **`fs.WalkDir` with `os.DirFS`**: confirm the API for obtaining mtime from
  `fs.DirEntry` — run `go doc io/fs.DirEntry` and `go doc io/fs.FileInfo`
  before implementing.

### End-to-end behaviour to implement

`relic` with no arguments scans `~/.claude/projects/` recursively, presents a
`huh` select menu sorted most-recent-first with `~`-relative paths, and on
selection writes the HTML file to the default output path. Aborting the menu
exits 0.

### Acceptance criteria

- [ ] `[observable]` `just test ./internal/picker/...` passes for all
  unit-testable logic: path discovery, mtime sort, relative path display.
  (Snapshot the sorted path list from a fixture directory tree.)
- [ ] `[structural]` `huh` is imported only in `internal/picker/`.
- [ ] `[observable]` When no `.jsonl` files exist, picker returns an error and
  `main` exits 1 with a human-readable message.
- [ ] `[observable]` Manual end-to-end: `relic` with no args in a real terminal
  shows the picker; selecting a session produces an HTML file.
- [ ] `[observable]` `just verify` passes.

### Regression watchpoints

- Phase 11 flag wiring — `--output`, `--theme`, `--name` flags must still apply
  when the session path comes from the picker, not from a positional argument.

### Replan triggers

- `huh` API has changed — run `go doc github.com/charmbracelet/huh` before
  implementing.
- `fs.WalkDir` symlink behaviour causes issues with the projects directory —
  evaluate and replan if needed.

---

## Requirements coverage matrix

| Requirement ID | Phase(s) | Notes |
|---|---|---|
| R1 | 1 | Positional file arg, wired from Phase 1 |
| R2 | 12 | Interactive picker |
| R3 | 11 | "When path provided, skip picker" — meaningful once picker exists |
| R4 | 1 | Default output path derivation |
| R5 | 11 | `--output <path>` flag |
| R6 | 11 | `--output -` stdout path |
| R7 | 10, 11 | Theme logic in Phase 10; flag wired in Phase 11 |
| R8 | 11 | `--name` flag + session name resolution |
| R9 | 2 | Line-by-line independent parse |
| R10 | 7 | Malformed line → skip + warn + error callout |
| R11 | 1, 2 | Top-level fields in Phase 1; content array in Phase 2 |
| R12 | 2, 8, 9 | text in Phase 2; tool_use + thinking in Phase 8; tool_result in Phase 9 |
| R13 | 7 | Unknown block type → RawBlock → fenced JSON |
| R14 | 3 | Self-contained HTML; verified by grep in tests |
| R15 | 6 | Copy-to-clipboard the only script; verified from Phase 6 onward |
| R16 | 1 | Session banner |
| R17 | 4 | Table of contents |
| R18 | 4 | Prev/next navigation |
| R19 | 5 | J/K CSS `:target` keyboard navigation |
| R20 | 2, 3 | Message order in Phase 2; turn grouping in Phase 3 |
| R21 | 3 | Relative timestamps with `title` attribute |
| R22 | 3 | Absolute timestamp on first message |
| R23 | 6 | Markdown → HTML via goldmark |
| R24 | 8 | `tool_use` collapsible block |
| R25 | 9 | `tool_result` collapsible block |
| R26 | 8 | `thinking` collapsible block |
| R27 | 9 | ANSI → HTML via terminal-to-html |
| R28 | 10 | Chroma highlighting for text code fences |
| R29 | 10 | Chroma highlighting for tool_use code arguments |
| R30 | 8 | Preview line constants co-located block |
| R31 | 8 | CSS `<details>` preview + expand, no JS |
| R32 | 8 | Tool icon map |
| R33 | 8 | `⚙` fallback for unknown tools |
| R34 | 10 | Chroma `github` light theme |
| R35 | 10 | Chroma `github-dark` dark-mode theme |
