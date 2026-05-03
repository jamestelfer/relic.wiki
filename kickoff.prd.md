# relic

## Problem Statement

Claude Code sessions are stored as JSONL files in `~/.claude/projects/`. They are rich artifacts — containing user intent, assistant reasoning, tool calls, terminal output, and thinking blocks — but are unreadable outside the CLI. There is no way to share a session as a document, review a past session conveniently, or archive agentic work for later reference.

## Solution

`relic` is a single Go binary that reads a Claude Code JSONL session file and produces a self-contained, shareable HTML document. The HTML renders all message types with appropriate formatting, is navigable by turn via a table of contents and prev/next controls, and requires no external dependencies to view.

---

## Requirements

### Input & Invocation

1. The tool shall accept a JSONL file path as a positional argument.
2. When invoked with no arguments, the tool shall scan well-known Claude Code session paths (`~/.claude/projects/**/*.jsonl`) and present an interactive terminal selection menu using `huh`.
3. When a path argument is provided, the tool shall parse that file directly without presenting a selection menu.
4. The tool shall derive the output filename from the input filename by replacing the `.jsonl` extension with `.html`, writing to the same directory as the input.
5. Where `--output <path>` is specified, the tool shall write the HTML to that path instead.
6. Where `--output -` is specified, the tool shall write the HTML to stdout.
7. Where `--theme <name>` is specified, the tool shall use the named Chroma style for syntax highlighting; otherwise it shall default to `github`.
8. Where `--name <label>` is specified, the tool shall use that label as the session name in the HTML banner; otherwise it shall derive the name from the input filename stem.

### Parsing

9. The tool shall parse each line of the JSONL file independently.
10. If a JSONL line fails to unmarshal, the tool shall skip that line, emit a warning to stderr, and include a visible error callout in the rendered HTML at the position of the failed line.
11. The tool shall extract the following fields from each message where present: `role`, `content` (array of typed blocks), `timestamp`, and `model`.
12. The tool shall support content block types: `text`, `tool_use`, `tool_result`, `thinking`.
13. If an unknown content block type is encountered, the tool shall render it as a fenced raw JSON block rather than silently dropping it.

### Rendering — Structure

14. The tool shall produce a single self-contained HTML file with all CSS inlined and no external resource references.
15. The tool shall include a `<script>` block only for copy-to-clipboard on code blocks; all other behaviour shall be implemented in CSS.
16. The tool shall render a session banner at the top of the page containing: session name, file path, date of first message, and total turn count.
17. The tool shall render a table of contents containing one entry per human turn, labelled with the truncated first line of the user message (≤80 characters).
18. The tool shall render prev/next navigation controls that move between human turns.
19. The tool shall apply `J`/`K` keyboard navigation between human turns using CSS `:target` and anchor links without JavaScript.

### Rendering — Messages

20. The tool shall render each message in document order, grouped by turn (a turn = one user message and its following assistant response).
21. The tool shall render a timestamp for each message, displayed at the far right of the message header, showing relative time (e.g. "2m later") with the absolute ISO timestamp as a `title` attribute.
22. The first message shall show its absolute timestamp rather than a relative time.
23. The tool shall render `text` content blocks through a Markdown-to-HTML pipeline (goldmark).
24. The tool shall render `tool_use` blocks as a collapsible section with a collapsed summary line showing: a tool icon, the tool name, and the first line of the primary argument (command, path, or query as appropriate).
25. The tool shall render `tool_result` blocks as a collapsible section with a collapsed summary line showing: exit status or first line of output.
26. The tool shall render `thinking` blocks as a collapsible section labelled "Internal reasoning", with a fixed initial visible height defined by `THINKING_PREVIEW_LINES`.
27. The tool shall pass `tool_result` content that contains ANSI escape sequences through `buildkite/terminal-to-html` before rendering.
28. The tool shall syntax-highlight code blocks in `text` content using Chroma, emitting CSS-class-based markup with styles inlined in the document `<head>`.
29. The tool shall syntax-highlight code arguments in `tool_use` blocks using Chroma, inferring language from the tool name (e.g. `Bash` → `bash`, `Write`/`Edit` → inferred from file extension).

### Rendering — Collapsed Previews

30. The tool shall define the following named constants controlling initial visible line counts, co-located in a single configuration block:
    - `TOOL_USE_PREVIEW_LINES` (default: 5)
    - `TOOL_RESULT_PREVIEW_LINES` (default: 10)
    - `THINKING_PREVIEW_LINES` (default: 8)
31. Collapsed sections shall show exactly the preview line count and be expandable to full height on click with no JavaScript, using CSS `<details>`/`<summary>`.

### Rendering — Tool Icons

32. The tool shall map tool names to single-character Unicode labels using a `map[string]string` constant:
    - `Bash` → `$`
    - `Read` → `📄`
    - `Write` → `📄`
    - `Edit` → `✏️`
    - `MultiEdit` → `✏️`
    - `WebSearch` → `🔍`
    - `WebFetch` → `🔍`
    - `TodoWrite` → `✓`
    - `TodoRead` → `✓`
    - Unknown → `⚙`
33. Where a tool name is not present in the icon map, the tool shall fall back to `⚙`.

### Light/Dark Theme

34. The tool shall apply the Chroma `github` theme as the default light-mode style.
35. Where the system prefers dark mode (`@media (prefers-color-scheme: dark)`), the tool shall apply the Chroma `github-dark` style.

---

## Implementation Decisions

### Binary & Entrypoint

- Single `main` package; no sub-commands needed at v1.
- Flag parsing via `flag` stdlib; `huh` pulled in only for the interactive picker path.
- Exit codes: 0 success, 1 user error (bad flag, file not found), 2 internal error (render failure).

### Module Structure

| Module | Responsibility | Interface shape |
|---|---|---|
| `parser` | JSONL → `[]Session` (typed Go structs) | `Parse(r io.Reader) ([]Message, error)` |
| `renderer` | `[]Message` → `template.HTML` | `Render(msgs []Message, opts RenderOptions) ([]byte, error)` |
| `picker` | scan paths, invoke huh, return chosen path | `Pick() (string, error)` |
| `highlight` | wrap Chroma; expose per-language HTML | `Highlight(code, lang string) (template.HTML, error)` |
| `ansi` | wrap terminal-to-html | `Convert(raw string) template.HTML` |
| `main` | wire urfave/cli app → picker/parser/renderer → output | — |

The `renderer` module owns the templ components. Preview line constants live in `renderer` as package-level `const` with a comment marking them as tuning targets.

### HTML Template Strategy

- `templ` (`github.com/a-h/templ`) for all HTML generation — compiled to Go, type-safe, no runtime template parsing. The `renderer` package is structured as a set of templ components (document skeleton, turn, tool_use block, tool_result block, thinking block, TOC).
- Chroma CSS emitted once into the document `<head>` component (both light and dark variants, wrapped in `@media` blocks) as a raw string passed through `templ.Raw`.
- `<details>`/`<summary>` for all collapsible sections. CSS `max-height` + `overflow: hidden` on the `<details>` content child controls preview truncation before open; once `[open]`, `max-height` is removed.
- TOC anchors use fragment links (`#turn-N`); prev/next buttons are `<a>` tags pointing to adjacent anchors.
- `templ generate` is a required build step; the generated `*_templ.go` files are committed to the repo.

### CLI & Logging

- `github.com/urfave/cli/v2` for flag/argument parsing and `--help` generation. Flags (`--output`, `--theme`, `--name`) defined as `cli.Flag` values; the positional argument is `cli.Args().First()`.
- `log/slog` for all diagnostic output (warnings about skipped lines, progress if needed).
- `github.com/charmbracelet/log` as the slog handler for formatted terminal output — errors and warnings rendered with Charm's styled output rather than plain key=value.
- Log output goes to stderr only; stdout is reserved for `--output -` HTML streaming.

### Dependencies

| Package | Purpose |
|---|---|
| `github.com/a-h/templ` | Type-safe HTML templating |
| `github.com/alecthomas/chroma/v2` | Syntax highlighting |
| `github.com/buildkite/terminal-to-html/v3` | ANSI → HTML |
| `github.com/yuin/goldmark` | Markdown → HTML |
| `github.com/charmbracelet/huh` | Interactive file picker |
| `github.com/urfave/cli/v2` | Flag parsing and CLI structure |
| `github.com/charmbracelet/log` | slog handler for styled terminal output |

No runtime JS frameworks. The single inline `<script>` (~10 lines) handles copy-to-clipboard only.

### JSONL Schema Assumptions (Claude Code)

Messages are newline-delimited JSON objects. Each object has:
- `role`: `"user"` | `"assistant"`
- `content`: array of typed blocks
- `timestamp`: RFC3339 string (optional)
- `model`: string (optional, on assistant messages)

Content block discriminator is `type`. Known types: `text`, `tool_use`, `tool_result`, `thinking`. The parser produces a typed sum type (`ContentBlock` interface with concrete implementations).

---

## Testing Decisions

Tests are concentrated where correctness is high-impact and regressions are likely.

**`parser` package** — table-driven unit tests covering: valid multi-turn session round-trip, unknown content block type preserved as raw, malformed line skipped with error recorded, missing `timestamp` handled gracefully, empty file produces empty slice. Parser is a pure function over `io.Reader` — fast and hermetic.

**`renderer` package** — golden-file tests: render a fixture session (covering all content block types) and diff against a checked-in `.html` golden file. Update goldens with a `-update` flag. Tests verify: TOC entry count matches human turn count, all `tool_use` blocks produce `<details>` elements, ANSI sequences in `tool_result` are absent in output (converted), no external resource URLs appear in output.

**`highlight` package** — unit tests: known language produces non-empty HTML with no raw `<` in the code body (i.e. escaped), unknown language falls back without error.

**`ansi` package** — unit test: a string containing a known ANSI colour code produces an HTML `<span>` with a `style` attribute; plain text passes through unchanged.

Integration test (in `main_test.go` or a `testdata/` golden pipeline): run the full binary against a fixture JSONL, assert the output HTML parses as valid HTML5 and contains expected landmark elements.

No tests planned for `picker` (UI interaction) or `main` wiring beyond the integration golden.

---

## Out of Scope

- stdin input (follow-on after path + picker modes are stable)
- Multi-session batch mode (`relic *.jsonl`)
- claude.ai export format (non-Claude Code JSONL)
- Dark/light theme toggle UI control (system preference only)
- Search within the rendered HTML
- Streaming / watch mode
- PDF or Markdown export targets

---

## Further Notes

- The `TOOL_USE_PREVIEW_LINES`, `TOOL_RESULT_PREVIEW_LINES`, and `THINKING_PREVIEW_LINES` constants are explicitly called out in code comments as user-tunable. A follow-on could expose them as CLI flags, but hardcoded constants are sufficient for v1.
- `terminal-to-html` is a CLI tool as well as a library; use it as a library (`terminal.Render([]byte)`) to avoid shelling out.
- Chroma's `HTMLFormatter` with `WithClasses(true)` keeps the CSS separate from the markup, which is what allows the `@media` dark-mode swap to work cleanly — emit two CSS rule sets, one per theme, each scoped to a media query.
- The `huh` picker should display session paths relative to `~` for readability, and sort by modification time descending (most recent first).
- Session name resolution order: `--name` flag → stem of input filename → `"untitled"`.
