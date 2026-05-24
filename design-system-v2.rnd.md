# Design System v2 — Research & Discovery

> Analysed: `internal/renderer/assets/component.css` (1483 lines),
> `colors_and_type.css`, `highlight.css`, `terminal_chrome.css`, `terminal.css`,
> and `renderer.templ`.  
> Date: 2026-05-24 (re-run against current branch)

## Intent

The goal is to **preserve the current visual identity** while giving it a
stable, composable, maintainable base. This is a structural refactor, not a
redesign. Every primitive proposed here exists to name a shape the current
stylesheet already produces; the rendered output should be
visually equivalent to today's, pixel-for-pixel where practical.

Three consequences follow:

- **No new visual decisions.** Padding, type sizes, colours, radii, shadows,
  and spacing all come from the existing rules. Where rules diverge (e.g.
  `.cs-body code` using the wrong background), the divergence is corrected to
  match the dominant pattern, not replaced with a new one.
- **Visual identity is the regression baseline.** The verification step is
  side-by-side comparison with the current renderer output. Any unintended
  visual difference is a bug in the refactor.
- **Improvement ideas are out of scope.** Opportunities to retune the type
  scale, rework the colour roles, or restructure the page layout are not part
  of this work. The objective is composability and maintainability of what
  already exists.

The two structural bugs that *are* fixed — the clamp wrapping card chrome from
the outside, and the `:has()` workaround that papers over it — are corrected
because their current behaviour is itself a visual defect (clipped chrome on
long terminal output). Fixing them brings the rendered result closer to the
intended identity, not further from it.

---

The stylesheet has grown organically, one block type at a time. The result is
significant duplication: 46 occurrences of `font-family: var(--font-mono)` in
`component.css`, 24 `text-transform: uppercase`, six independent copies of the
elevated card surface, five separate prose content contexts with independently
specified typography, and five separate inline-code rules. Each new component
reaches directly into the design-token layer and reassembles the same
structures from scratch.

`terminal.css` and `highlight.css` are out of scope and carried forward
verbatim. They are stable, scoped outputs of the ANSI and Chroma pipelines —
colour-palette stylesheets keyed to classes that those pipelines emit
(`.term-fg30`, `.chroma .k`, etc.). The primitive layer composes around them
by providing content-type classes (`.ct-terminal`, `.ct-code`) that establish
the context they expect.

`terminal_chrome.css` is **in scope and folds into the primitive layer**. Its
contents (`.term`, `.term .chrome`, `.term .chrome .dots`, `.term pre`) are
authored structural CSS — a dark card surface, a chrome bar, window dots, and
a pre body — that duplicate primitives the rest of the system needs anyway.
They are absorbed into `.card` + `.card-chrome` + `.window-dots` +
`.ct-terminal`, under a colour-scheme-pinning modifier (`.card--dark`) that
forces `color-scheme: dark` and locks surface tokens to their dark values
regardless of page theme. After absorption, `terminal_chrome.css` is deleted.

The cause is a missing architectural layer between tokens and components.
Naming that layer — and defining the structural primitives it contains —
resolves every finding in one move.

---

## The missing layer

The current file structure implies a two-layer architecture:

```
Layer 0  Design tokens      colors_and_type.css  ← variables, type scale, palette
         (nothing here)
Layer N  Components         component.css        ← everything assembled here
```

`colors_and_type.css` already defines utility classes (`.eyebrow`, `.cataloged`,
`.mono`, `.display`) intended to be shared. None appear in `component.css`.
Instead, components bypass them and re-specify their properties directly.

The syntax-highlight and ANSI-palette stylesheets (`highlight.css`,
`terminal.css`) sit alongside `component.css` as scoped colour palettes for
classes emitted by the Chroma and terminal-to-html pipelines. They are
verbatim outputs and not redesigned here. `terminal_chrome.css`, by
contrast, is authored structural CSS that duplicates card primitives; it is
folded into the primitive layer and deleted.

A four-layer model describes what the codebase needs:

```
Layer 0  Design tokens          colors_and_type.css  (exists, partially used)
Layer 1  Structural primitives  (missing — defined below)
Layer 2  Block scaffold         article.block + div.role  (partially exists)
Layer 3  Compositions           role colours, per-tool tints, unique overrides
```

Layer 1 is where recurring shapes are named. Without it, every component
independently assembles the same structures from raw token values, and any
change must be applied everywhere.

---

## Card anatomy

Every non-trivial block renders its content inside a **card**: an elevated
surface with an optional chrome bar and one or more body sections. The card is
the unit of visual enclosure; its anatomy has three parts.

```
┌─────────────────────────────────┐
│  .card                          │  elevated surface
│  ┌───────────────────────────┐  │
│  │  .card-chrome  (optional) │  │  sunk header — icon, label, metadata
│  └───────────────────────────┘  │
│  ┌───────────────────────────┐  │
│  │  .card-body               │  │  content section (one or more)
│  │  + content-type class     │  │
│  │  + collapsibility mode    │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

**Chrome is optional.** Several cards have no chrome bar: `image-card`,
`ask-result`, `session-result`, and `block.conversation` all go straight to
content. A card-chrome is only present when there is metadata to display above
the body.

**Body sections may be direct or collapsible.** When the content is
short or fixed-size, the body renders directly in `.card-body`. When the
content may be long — code, prose, terminal output — the body uses the clamp
mechanism.

### The clamp

The clamp is a collapsibility modifier on `.card-body`. It is structural: the
toggle button is always present in the HTML, and JS decides at layout time
whether to show it. If the content fits within the max-height, JS adds
`.is-fit` to the `.clamp` container and the toggle disappears. If the content
overflows, the toggle is visible. The user can then expand to `.is-open`, which
removes the height cap.

```
.card-body.clamp
├── .clamp-body          ← receives max-height and gradient mask
│   └── content
└── button.clamp-toggle  ← always in DOM; hidden by .is-fit when not needed
```

**The clamp must always live inside the card, on the body section.** It must
never wrap the card from the outside. When the clamp encloses a `.card-chrome`
as well as the body, the chrome is subject to the gradient mask and height cap
— the label and window-dots get clipped.

This is a bug in **three** current block paths:

1. `toolResultBlock` (terminal path): `.clamp > .clamp-body > .term > .chrome + pre` —
   the `.term .chrome` is inside the clamped region.
2. `userBashResultBlock`: same structure — `.clamp > .clamp-body > .term > .chrome + pre`.
3. `toolResultBlock` (non-terminal path): `.clamp > .clamp-body > .result-card > .rc-chrome` —
   the `.rc-chrome` is also inside the clamped region.

A band of workaround CSS was added to compensate — `.clamp:not(.is-fit):has(.term)`,
`.clamp:has(.term) .clamp-toggle`, `.clamp:not(.is-fit):has(.result-card)`, and
`.clamp:has(.result-card) .clamp-toggle` rules that forcibly merge the clamp
background into the card appearance to mask the visual artefacts. The
workaround is itself a problem: it couples the generic clamp primitive to two
specific card variants via `:has()`, every new card variant that needs to be
clamp-compatible would have to add another `:has()` arm, and the fundamental
clipping of the chrome is only partially hidden. Moving the clamp inside the
card onto the body section deletes all of these rules — the chrome sits above
the clamped region by structure, and the clamp no longer needs to know what
card it lives in.

### Disclosure

The `<details>` element is a **card variant** — it is not a body-section
modifier and is not related to the clamp. Where the clamp manages content
overflow within an open body, the disclosure manages whether the card's content
is visible at all. The `<summary>` acts as the card-chrome; the element
following it is the card-body.

```
details.card.disclosure
├── summary              ← acts as .card-chrome
└── .card-body           ← shown when [open]; direct or clamp
    └── content
```

Clamp and disclosure are orthogonal and should not be combined on the same
content. The `<details>` element controls whether the content is visible at
all; once open, the full content is shown. Adding a clamp inside a disclosure
body would mean the user clicks once to reveal the card and immediately sees a
truncated view requiring a second interaction to read — two affordances for one
piece of content.

The current production renderer does **not** combine clamp inside thinking
(the thinking templ emits a direct body, no clamp). Vestiges of clamp support
remain in the CSS (`.details.thinking .thinking-body:has(.clamp)` rules) from
an earlier design-system iteration; they are not exercised in production and
should be removed.

---

## Content types

Every `.card-body` contains one of four content types. The type determines how
content inside the body is styled; it is applied as a class alongside `.card-body`.

### Prose — `.ct-prose`

Markdown rendered by `renderMarkdown()`. Requires paragraph spacing, heading
hierarchy, inline code treatment, list margins, and table styles. Currently
styled in at least five independent contexts (see Finding 4). A single
`.ct-prose` ruleset replaces all of them.

Used by: `userText`, `assistantText`, `thinking`, `compactionSummary`,
`taskNotification`, `teammateMessage`, `planBody`.

### Chroma — `.ct-code`

Syntax-highlighted HTML produced by the Chroma renderer. Wraps a `<pre>` with
`.chroma` class. Requires the code background, no additional padding (the
Chroma `<pre>` handles it), and `overflow-x: auto`. For Edit/MultiEdit the
output is a diff structure rather than a straight `<pre>`.

Used by: `toolBody` (Bash, Read, Write, Edit, MultiEdit), `mcpBody` (JSON),
`systemXML` (XML), `userBashInput`, `rawBlock` (JSON).

### Terminal — `.ct-terminal`

ANSI-converted output rendered by `safeANSI` / `bashEnrichmentHTML`. Always
dark-themed (`color-scheme: dark`). Content is a `<pre>` with ANSI colour
classes. The card itself must be the dark variant (`.card--dark`), which sets
the background, colour scheme, and chrome colours. The body requires no
additional padding beyond what the `<pre>` provides.

Used by: `toolResultBlock` (terminal path), `userBashResultBlock`.

### Custom structured

A small set of blocks render purpose-built structured content — todo checklists,
ask-question option lists, websearch query rows, task delegation metadata. These
have no shared content-type class; each is specific enough to warrant its own
component rules. What they do share is the card-section separator pattern
(`border-top: 1px solid var(--border)` + padding), which the `.card-body` base
rule provides.

Used by: `todoWriteBody`, `askUserQuestionBody`, `askResultBody`,
`webSearchBody`, `taskBody`.

---

## Block inventory

Every block mapped to its card structure, content type, and collapsibility:

| Block | Card shell | Chrome | Body mode | Content type |
|---|---|---|---|---|
| `userText` | `block.conversation` _(is card)_ | `.role` | clamp | prose |
| `assistantText` | `block.conversation` _(is card)_ | `.role` | clamp | prose |
| `thinking` | `details.thinking` | `summary` | direct | prose |
| `redactedThinking` | none | `.role` | direct | callout |
| `toolCall` | `.tool-card` | `.head` | — | — (body delegated to toolBody) |
| `toolBody` (default) | — | — | clamp ⚠ wraps tool-card | chroma |
| `toolBody` (WebSearch/Fetch) | — | — | direct | custom |
| `toolBody` (TodoWrite) | — | — | direct | custom |
| `toolBody` (AskUser) | — | — | direct | custom |
| `toolBody` (Task) | — | — | direct + clamp | custom + prose |
| `toolBody` (Plan) | — | — | clamp on plan-body | prose |
| `toolBody` (MCP) | — | — | clamp | chroma |
| `toolResult` (terminal) | none ⚠ | none ⚠ | clamp ⚠ wraps `.term` | terminal |
| `toolResult` (result-card) | `.result-card` ⚠ | `.rc-chrome` ⚠ inside clamp | clamp ⚠ | chroma / custom |
| `toolResult` (ask enrichment) | none | none | clamp | custom |
| `taskNotification` (subagent / team / task) | `.result-card` | `.rc-chrome` | direct | prose |
| `userBashInput` | `.tool-card` | `.head` | clamp | chroma |
| `userBashResult` | none ⚠ | none ⚠ | clamp ⚠ wraps `.term` | terminal |
| `image` | `.image-card` | `.image-head` | direct | `<img>` |
| `compactionSummary` | `details.compact-summary` | `summary` | direct | prose |
| `raw` | `details.unknown-block` | `summary` | direct | chroma |
| `slashMerged` | `details.slash-merged` | `summary` | direct | custom |
| ~~`localCommand`~~ | _retired — folded into `slashMerged`_ | | | |
| `system (cmd_output)` | none | none | direct | custom (cmd-output-body) |
| `system (meta)` | none | `.meta-bar` | direct | `<pre>` |
| `compactionBoundary` | none | none | — | `.meta-separator` (rule) |
| `hookInjection` | none | `.meta-bar` | direct | _(label only)_ |
| `requestInterrupted` | none | `.meta-bar` | direct | _(label only)_ |
| `teammateMessage` | none | `.meta-bar` | clamp | prose |
| `systemXML` | none | `.meta-bar` | clamp | chroma |
| `sessionResult` | `.session-result` | none | direct | custom |
| `error` | none | `.role` | direct | callout |
| `apiError` | none | none | direct | callout |

⚠ marks structural problems: clamp wrapping a card from outside, or a card/chrome
that has no unified base class.

---

## Findings

Eight specific duplication problems, updated against the current codebase.
Each maps to a primitive in the [proposed layer](#the-proposed-primitive-layer).

### 1 · Design-system utility classes unused

`.eyebrow`, `.cataloged`, `.mono`, `.display`, `.display-i`, and `.ui` are
defined in `colors_and_type.css` as shared building blocks. None appear in
`component.css`. The mono-uppercase metadata voice is hand-rolled in **46
separate rule-sets** in `component.css`. Each independently specifying:

```css
font-family: var(--font-mono);
font-size: 11.5px;
letter-spacing: 0.04em;      /* = var(--tracking-wide) */
text-transform: uppercase;
```

**Resolved by:** using `.eyebrow` from the token layer, or absorbing it into
`.card-chrome` which carries this voice by definition.

### 2 · Five copies of the elevated card surface

Five distinct selectors in `component.css` independently declare the elevated
surface properties (background, border, radius, shadow):

| Selector | Equivalent role |
|---|---|
| `.tool-card` | tool call card |
| `.block.conversation` | user / assistant card (block-as-card) |
| `.image-card` | image block |
| `.session-result` | session result banner |
| `.result-card` | task notification / non-terminal tool result |

A sixth selector, `.term` (in `terminal_chrome.css`), independently declares
the equivalent **dark** elevated surface. It uses different colour tokens but
the same shape (background, border, radius, font-family, overflow).

**Resolved by:** the `.card` primitive plus a `.card--dark`
colour-scheme-pinning modifier. `.card--dark` sets `color-scheme: dark` and
locks surface/border/chrome tokens to their dark values regardless of page
theme. The `.term` selector and `terminal_chrome.css` are deleted; bash and
terminal results compose as `.card.card--dark`.

### 3 · Five copies of inline `code` in prose

The inline-code treatment — mono, `0.88em`, small padding, `bg-sunk`, 3–4 px
radius — appears in five distinct rule blocks:

1. `.block.assistant .body code` + `.block.error .body code` + `details.thinking .preview code` (combined)
2. `.ask-freetext code`
3. `.task-prompt code`
4. `.plan-body code`
5. `.cs-body code` — uses `var(--bg)` instead of `var(--bg-sunk)`; divergence confirmed

**Resolved by:** `.ct-prose code` in the prose content-type ruleset.

### 4 · Prose typography styled in five independent contexts

Five contexts receive `renderMarkdown()` output but define their own `p`, `li`,
`code`, and heading rules in isolation:

1. `.block.assistant .body` — assistant reply prose
2. `.plan-body` — plan content
3. `.cs-body` — compaction summary
4. `.rc-body` — task notification result (added since original research)
5. `details.thinking .preview` — reasoning body

Any change to paragraph spacing must be applied in five places.

**Resolved by:** the `.ct-prose` content-type class.

### 5 · Four `<details>` elements copy identical disclosure boilerplate

`details.thinking`, `details.compact-summary`, `details.unknown-block`, and
`details.slash-merged` each independently define the triangle-indicator
`::before` rule (or a `::border` chevron variant), the
`-webkit-details-marker` suppression, and the open-state rotation. The
`details.slash-merged` block was added since the original research; it
contributes a fourth copy.

**Resolved by:** the `.disclosure` primitive applied to all four `<details>`
elements.

### 6 · Window-chrome dots duplicated

`.term .chrome .dots` (in `terminal_chrome.css`) and `.rc-dots` (in
`component.css`) produce identical three-dot decorations from identical markup.
Only the dot colour differs. `.rc-dots` was renamed from `.tn-dots` when the
task notification block was redesigned.

**Resolved by:** `.window-dots` with `--dot-color`. The dark-card override
for the dot colour ships as part of `.card--dark .window-dots`.

### 7 · Attribute selectors substituting for marker classes

18 `[data-tool="X"]` rules assign icon tints. Tools that share a colour
(Read + Write; Edit + MultiEdit) require separate rules because the grouping is
not expressed in the markup.

**Resolved by:** semantic classes on the icon element (`icon--shell`,
`icon--file-op`, `icon--file-edit`, etc.), reducing 18 rules to ~7.

### 8 · Three clamp-wraps-card structural bugs (plus the `:has()` workaround)

The clamp element currently wraps entire card structures from outside instead of
being applied to the card-body section alone. The affected paths are:

- `toolResultBlock` (terminal): `.clamp > .clamp-body > .term > .chrome + pre`
- `userBashResultBlock`: `.clamp > .clamp-body > .term > .chrome + pre`
- `toolResultBlock` (non-terminal): `.clamp > .clamp-body > .result-card > .rc-chrome + …`

In all three cases the chrome bar is inside the clamped region and is subject
to the gradient mask and `max-height` constraint.

A band of workaround CSS using `:has(.term)` and `:has(.result-card)` was
added to compensate — forcing the clamp background to match the card surface
and restyling the clamp toggle per card variant. **This workaround is itself
follow-up debt to remove**, not a fix to preserve. It couples the generic
clamp primitive to two specific card classes; every new card that needs to be
clamp-compatible would have to extend the `:has()` chain.

**Resolved by:** moving the clamp to `.card-body.clamp` and placing the chrome
at `.card-chrome` above it (for both light and dark cards). The chrome then
sits above the clamped region by structure, and every `:has(.term)` /
`:has(.result-card)` rule deletes.

---

## The proposed primitive layer

These primitives form Layer 1. Each resolves one or more findings above.

### `.card` — elevated surface

```css
.card {
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-1);
}
```

Replaces: `.tool-card`, `.image-card`, `.session-result`, `.result-card`,
`.term`.

### `.card--dark` — colour-scheme-pinning modifier

A modifier on `.card` (not a structural variant) that forces the card to
render in dark colours regardless of page theme. Used by terminal blocks
(bash result, userBashResult) so that ANSI output, which is rendered by
`terminal.css` using `light-dark()` against `color-scheme: dark`, resolves to
its dark palette unconditionally.

```css
.card--dark {
  color-scheme: dark;
  background: var(--bg-terminal);
  color: var(--fg-on-dark);
  /* surface/border/chrome tokens pinned to dark values; chrome and
     window-dots overrides ship as .card--dark .card-chrome and
     .card--dark .window-dots in compositions.css */
}
```

The modifier is purely colour scheme. The structure (`.card-chrome`,
`.card-body`, `.clamp`, `.window-dots`) is identical to a light card. This
is what allows the terminal `:has()` workaround to delete: the clamp lives
on `.card-body` exactly as it does on a light card, with the dark chrome
sitting above it as a structural sibling.

Replaces: `.term` (deleted) and `terminal_chrome.css` (deleted).

### `.card-chrome` — sunk flex header bar

Absorbs the `.eyebrow` voice (resolves finding 1) and replaces five
differently named chrome bars: `.head`, `.rc-chrome`, `.image-head`,
`.meta-bar` (for card-type blocks), and `.term .chrome`. The dark-card
override (`.card--dark .card-chrome`) ships in `compositions.css` and supplies
the darker background / dimmer label colour that `.term .chrome` produces
today.

```css
.card-chrome {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 14px;
  background: var(--bg-sunk);
  border-bottom: 1px solid var(--border);
  font-family: var(--font-mono);
  font-size: 11.5px;
  letter-spacing: var(--tracking-wide);
}
```

### `.card-body` — content section

Provides the border-top separator that every card body section shares. A
padding modifier handles the two sizes in use.

```css
.card-body {
  padding: 12px 16px;
  border-top: 1px solid var(--border);
}
.card-body--lg { padding: 16px 20px; }
```

Not all cards need a separator — when the card has no chrome, the first
`.card-body` omits its top border by dropping `.card-body` in favour of padding
alone.

### `.clamp` — collapsible body modifier

Applied to `.card-body` when content may overflow. The toggle button is always
rendered; JS adds `.is-fit` when content fits, hiding the button.

```css
.card-body.clamp .clamp-body {
  max-height: var(--clamp-h, 12em);
  overflow: hidden;
  mask-image: linear-gradient(to bottom, #000 calc(100% - 36px), transparent);
}
.card-body.clamp.is-open .clamp-body {
  max-height: none;
  mask-image: none;
}
.card-body.clamp.is-fit .clamp-body { max-height: none; mask-image: none; }
.card-body.clamp.is-fit .clamp-toggle { display: none; }
```

The JS selector that finds the clamp container changes from
`btn.closest(".clamp")` to `btn.closest(".card-body.clamp")`. Because
terminal cards now use the same `.card-body.clamp` structure as light cards
(under the `.card--dark` modifier), one selector covers every clamp in the
system.

### `.ct-prose` — markdown prose content type

Resolves findings 3 and 4.

```css
.ct-prose { font-size: 15.5px; line-height: 1.65; }
.ct-prose p { margin: 0 0 0.85em; }
.ct-prose p:first-child { margin-top: 0; }
.ct-prose p:last-child  { margin-bottom: 0; }
.ct-prose strong { font-weight: 600; }
.ct-prose h1, .ct-prose h2, .ct-prose h3,
.ct-prose h4, .ct-prose h5, .ct-prose h6 {
  font-family: var(--font-ui);
  font-weight: 600;
  margin: 1rem 0 0.4rem;
  line-height: var(--leading-snug);
}
.ct-prose code {
  font-family: var(--font-mono);
  font-size: 0.88em;
  padding: 1px 5px;
  background: var(--bg-sunk);
  border-radius: 3px;
}
.ct-prose pre {
  background: var(--bg-code);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 1rem;
  overflow-x: auto;
  margin: 0.75rem 0;
}
.ct-prose pre code { background: none; padding: 0; }
.ct-prose table, .ct-prose ul, .ct-prose ol { /* … */ }
```

Context-specific heading overrides are Layer 3 rules:

```css
/* Plan body: uppercase eyebrow headings */
.plan-card .ct-prose h3 {
  font-size: 13px;
  text-transform: uppercase;
  color: var(--fg-muted);
}
```

### `.ct-code` — chroma content type

The Chroma renderer emits its own `<pre class="chroma">` with internal padding.
The card-body acts as a transparent host.

```css
.ct-code { padding: 0; }           /* override .card-body padding */
.ct-code .chroma { background: var(--bg-code); }
```

### `.ct-terminal` — terminal-to-html content type

ANSI-converted output rendered by `safeANSI` / `bashEnrichmentHTML`. Peer of
`.ct-code`: a content-type class on `.card-body` that establishes the
context the verbatim pipeline palette (`terminal.css`) expects. The body is
a `<pre>` containing `.term-fg*` / `.term-bg*` spans.

```css
.ct-terminal { padding: 0; }                  /* pre supplies its own */
.ct-terminal pre {
  margin: 0;
  padding: 16px 18px;
  white-space: pre;
  overflow: auto;
  font-family: var(--font-mono);
  font-size: 13px;
  line-height: 1.65;
}
```

`terminal.css` keys off `color-scheme: dark`; that context is supplied by the
surrounding `.card--dark` modifier. The two are designed together: every
`.ct-terminal` body lives inside a `.card--dark` card.

### `.window-dots` — three-dot window decoration

Resolves finding 6 for both light and dark cards. `.rc-dots` and
`.term .chrome .dots` both delete; light and dark cards use the same
`.window-dots` primitive, with the dark variant supplying its dot colour via
`.card--dark .window-dots { --dot-color: …; }`.

```css
.window-dots { display: flex; gap: 5px; }
.window-dots span {
  width: 9px; height: 9px;
  border-radius: 50%;
  background: var(--dot-color, var(--border-strong));
}
```

Used by `.result-card` / `taskNotification` chromes (subagents, agent teams,
and tasks) on light cards, and by bash/terminal-result chromes on dark cards
(via `.card--dark .window-dots`).

### `.disclosure` — collapsible details/summary

Resolves finding 5. Applies to `details.thinking`, `details.compact-summary`,
`details.unknown-block`, and `details.slash-merged` (the canonical slash form).
Each keeps its specific summary markup as a Layer 3 composition; the
open/close mechanics, marker suppression, and chevron rotation come from the
primitive.

```css
.disclosure > summary { list-style: none; cursor: pointer; }
.disclosure > summary::-webkit-details-marker { display: none; }
.disclosure > summary::before {
  content: "▸";
  font-size: 10px;
  flex-shrink: 0;
  transition: transform 0.15s;
}
.disclosure[open] > summary::before { transform: rotate(90deg); }
```

---

## Composition examples

### Tool call — chrome + collapsible chroma body

```html
<article class="block tool">
  <div class="role"><span class="tag">tool_use</span></div>
  <div class="card" data-tool="Bash">
    <div class="card-chrome">
      <span class="icon icon--shell">$</span>
      <span class="name">Bash</span>
      <span class="arg">…</span>
    </div>
    <div class="card-body ct-code clamp">
      <div class="clamp-body">…chroma output…</div>
      <button class="clamp-toggle" type="button">
        <span class="label">Show more</span>
      </button>
    </div>
  </div>
</article>
```

The chrome is outside `.clamp` — it is never gradient-masked.

### Terminal result — dark card, chrome unconditionally visible

A terminal result is a regular `.card` with the `.card--dark` colour-scheme
modifier. The structure is identical to a light card; only the colour scheme
is pinned. The clamp sits on `.card-body` exactly as on a light card.

```html
<article class="block tool-result">
  <div class="role"><span class="tag">tool_result</span></div>
  <div class="card card--dark">
    <div class="card-chrome">
      <span class="window-dots"><span></span><span></span><span></span></span>
      <span class="label">bash</span>
    </div>
    <div class="card-body ct-terminal clamp">
      <div class="clamp-body"><pre>…ANSI output with .term-fg* spans…</pre></div>
      <button class="clamp-toggle" type="button">
        <span class="label">Show more</span>
      </button>
    </div>
  </div>
</article>
```

The chrome sits outside `.clamp` by virtue of the standard card structure.
The `.card--dark` modifier sets `color-scheme: dark`, which is the context
that the verbatim `terminal.css` palette (`light-dark(...)` calls) keys off.
All `:has(.term)` and `:has(.result-card)` workaround rules are deleted.

### Thinking — disclosure with direct prose body

The disclosure controls whether reasoning is shown. Once open, the full content
is visible. No clamp is used — a second expand interaction on top of the
disclosure toggle would be redundant. The production renderer already does not
use a clamp inside thinking; any vestigial clamp CSS should be removed.

```html
<article class="block thinking">
  <details class="card disclosure">
    <summary class="card-chrome">Internal reasoning</summary>
    <div class="card-body ct-prose">…rendered markdown…</div>
  </details>
</article>
```

### Image — chrome with no clamp

Not all cards have collapsible content. Image has a chrome (meta + hint) and a
direct body with no clamp needed.

```html
<article class="block image-block">
  <div class="role"><span class="tag">image</span></div>
  <div class="card">
    <div class="card-chrome">
      <span class="image-meta">…</span>
      <span class="image-hint">click to expand</span>
    </div>
    <img class="image-preview" …/>
  </div>
</article>
```

---

## Special cases

### Conversation blocks: block-as-card

The `user` and `assistant` blocks are a deliberate exception. The
`article.block.conversation` element is both the block wrapper and the card
surface — it carries the paper background, border, radius, and shadow. This is
intentional: conversation turns feel different from tool outputs (no chrome bar;
the role tag sits inside the card rather than above it).

```css
.block.conversation {
  /* The block IS the card for conversation turns.
     Shares card visual properties but the block and card are one element. */
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-left: 3px solid var(--rule-color);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-1);
  padding: 18px 24px 20px;
}
```

The `.role` div serves as an in-card header rather than an above-card chrome.
The clamp is the card body.

### Slash command: merged is the only form

Slash commands render as `slashMergedBlock` — a `details.slash-merged`
disclosure that combines the command and its output in a single collapsible
row. This is the canonical form going forward.

The separate `localCommandBlock` (flat command, no output) and the paired
standalone command-output block are both retired. Where they still appear in
the current renderer they are transitional. The new design system models the
merged form only.

Structurally the merged slash command is a disclosure — `details.disclosure`
with the summary acting as the card-chrome. The summary contents (the
`slash`/`cmd`/`args` triplet and the inline `sm-out-peek`) are a Layer 3
composition; the chevron and open/close mechanics come from `.disclosure`.

### Callouts: a second envelope family

Several blocks display flat, non-elevated panels without card structure:

| Current class | Block | Character |
|---|---|---|
| `.redacted-note` | redacted thinking | sunk |
| `.cmd-output-body` | system command output | sunk |
| `.err-callout` | parse error | coloured |
| `.api-error-card` | API error | coloured |

These share consistent padding, border, and radius but have no base class.
A `.callout` primitive (with `.callout--sunk` and `.callout--error` modifiers)
closes the remaining gap in the taxonomy.

---

## Priority

| Finding | Impact | Priority |
|---|---|---|
| Clamp wraps card from outside (×3 paths) + `:has()` workaround to delete | Chrome clipped by gradient mask; band-aid CSS to remove | **High** |
| Prose typography (×5 contexts) | Accidental divergence confirmed (`.cs-body code` uses wrong bg) | **High** |
| Inline `code` in prose (×5 copies) | Divergence confirmed | **High** |
| Eyebrow / mono-uppercase labels (×46) | No divergence yet; large noise | **High** |
| Elevated card surface (×5 light cards) | Clean-up; no divergence | Medium |
| Per-tool icon attribute selectors (×18) | Readability | Medium |
| `<details>` disclosure boilerplate (×4) | Clean-up | Low |
| `localCommand` retired in favour of `slashMerged` | Already in flight | Low |
| Window-chrome dots on light cards (×1 `.rc-dots`) | Trivial | Low |
| Vestigial thinking-clamp CSS | Dead code | Low |
