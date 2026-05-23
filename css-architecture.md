# CSS Architecture

> Analysed: `internal/renderer/assets/component.css` (1245 lines),
> `colors_and_type.css`, `highlight.css`, and `renderer.templ`.  
> Date: 2026-05-23

The stylesheet has grown organically, one block type at a time. The result is
significant duplication: 44 occurrences of `font-family: var(--font-mono)`, 24
`text-transform: uppercase`, five independent copies of the elevated card
surface, and four separate implementations of markdown prose typography. Each
new component reaches directly into the design-token layer and reassembles the
same structures from scratch.

The cause is a missing architectural layer between tokens and components.
Naming that layer — and defining the structural primitives it contains —
resolves every finding in one move.

---

## The missing layer

The current file structure implies a two-layer architecture:

```
Layer 0  Design tokens      colors_and_type.css  ← variables, type scale, palette
         (nothing here)
Layer N  Components         component.css        ← everything lands here
```

`colors_and_type.css` already defines utility classes (`.eyebrow`, `.cataloged`,
`.mono`, `.display`) intended to be shared. None appear in `component.css`.
Instead, components bypass them and re-specify their properties directly.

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
— the label and window-dots get clipped. This is a bug in the current
`toolResultBlock` and `userBashResultBlock`, where `.clamp > .clamp-body >
.term > .chrome + pre` means the terminal chrome is inside the clamped region.
The correct structure puts the clamp on the body section only, leaving the
chrome unconditionally visible.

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
piece of content. The thinking block currently does this and it is a bug.
The compaction summary is the correct model: disclosure only, prose body shown
in full when open.

---

## Content types

Every `.card-body` contains one of four content types. The type determines how
content inside the body is styled; it is applied as a class alongside `.card-body`.

### Prose — `.ct-prose`

Markdown rendered by `renderMarkdown()`. Requires paragraph spacing, heading
hierarchy, inline code treatment, list margins, and table styles. Currently
styled four times independently (`.block.assistant .body`, `.plan-body`,
`.tn-result`, `.cs-body`). A single `.ct-prose` ruleset replaces all four.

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

Used by: `toolResultBlock` (normal path), `userBashResultBlock`.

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
| `thinking` | `details.disclosure` | `summary` | direct | prose |
| `redactedThinking` | none | `.role` | direct | callout |
| `toolCall` | `.card` | `.card-chrome` | — | — (body delegated to toolBody) |
| `toolBody` (default) | — | — | clamp | chroma |
| `toolBody` (WebSearch/Fetch) | — | — | direct | custom |
| `toolBody` (TodoWrite) | — | — | direct | custom |
| `toolBody` (AskUser) | — | — | direct | custom |
| `toolBody` (Task) | — | — | direct + clamp | custom + prose |
| `toolBody` (Plan) | — | — | clamp | prose |
| `toolBody` (MCP) | — | — | clamp | chroma |
| `toolResult` | `.card.card--dark` ⚠ | `.card-chrome` | clamp ⚠ outside card | terminal |
| `taskNotification` | `.card` | `.card-chrome` | direct | prose |
| `userBashInput` | `.card` | `.card-chrome` | clamp | chroma |
| `userBashResult` | `.card.card--dark` ⚠ | `.card-chrome` | clamp ⚠ outside card | terminal |
| `image` | `.card` | `.card-chrome` | direct | `<img>` |
| `compactionSummary` | `details.disclosure` | `summary` | direct | prose |
| `raw` | `details.disclosure` | `summary` | direct | chroma |
| `localCommand` | `block.slash-cmd` _(is card)_ | none | direct | custom |
| `system (cmd_output)` | none | none | direct | callout |
| `system (meta)` | none | `.meta-bar` | direct | `<pre>` |
| `hookInjection` | none | `.meta-bar` | direct | _(label only)_ |
| `requestInterrupted` | none | `.meta-bar` | direct | _(label only)_ |
| `teammateMessage` | none | `.meta-bar` | clamp | prose |
| `systemXML` | none | `.meta-bar` | clamp | chroma |
| `error` | none | `.role` | direct | callout |
| `apiError` | none | none | direct | callout |

⚠ marks the two blocks where the clamp currently wraps the card from outside.

---

## Findings

Seven specific duplication problems. Each maps to a primitive in the
[proposed layer](#the-proposed-primitive-layer).

### 1 · Design-system utility classes unused

`.eyebrow`, `.cataloged`, `.mono`, `.display`, `.display-i`, and `.ui` are
defined in `colors_and_type.css` as shared building blocks. None appear in
`component.css`. The mono-uppercase metadata voice is hand-rolled in **24
separate rule-sets**, each independently specifying:

```css
font-family: var(--font-mono);
font-size: 11.5px;
letter-spacing: 0.04em;      /* = var(--tracking-wide) */
text-transform: uppercase;
```

**Resolved by:** using `.eyebrow` from the token layer, or absorbing it into
`.card-chrome` which carries this voice by definition.

### 2 · Five copies of the elevated card surface

Five selectors independently declare the same four properties:

| Selector | `overflow:hidden` | Variation |
|---|---|---|
| `.tool-card` | ✓ | — |
| `.block.conversation` | — | adds accent `border-left` |
| `.image-card` | ✓ | — |
| `.task-notif` | ✓ | — |
| `.session-result` | — | — |

**Resolved by:** the `.card` primitive.

### 3 · Six copies of inline `code` in prose

The inline-code treatment — mono, `0.88em`, small padding, `bg-sunk`, 3–4 px
radius — appears six times. `.cs-body code` uses `var(--bg)` instead of
`var(--bg-sunk)`; that context renders the same markdown as `.plan-body`, so
the difference appears accidental.

**Resolved by:** `.ct-prose code` in the prose content-type ruleset. The user
block's teal-tinted code stays separate as it is genuinely different.

### 4 · Prose typography styled four times independently

Four contexts receive `renderMarkdown()` output — `.block.assistant .body`,
`.plan-body`, `.tn-result`, `.cs-body` — but define their own `p`, `li`,
`code`, and heading rules in isolation. Any change to paragraph spacing must be
applied in four places. This is the highest latent-divergence risk: spacing
drift is invisible until it looks wrong.

**Resolved by:** the `.ct-prose` content-type class.

### 5 · Three `<details>` elements copy identical disclosure boilerplate

`details.thinking`, `details.compact-summary`, and `details.unknown-block` each
independently define the triangle-indicator `::before` rule, the
`-webkit-details-marker` suppression, and the open-state rotation.

**Resolved by:** the `.disclosure` primitive applied to all three `<details>`
elements.

### 6 · Window-chrome dots duplicated

`.term .chrome .dots` and `.tn-dots` produce identical three-dot decorations
from identical markup. Only the dot colour differs.

**Resolved by:** `.window-dots` with `--dot-color`.

### 7 · Attribute selectors substituting for marker classes

19 `[data-tool="X"]` rules assign icon tints. Tools that share a colour
(Read + Write; Edit + MultiEdit) require separate rules because the grouping is
not expressed in the markup.

**Resolved by:** semantic classes on the icon element (`icon--file-op`,
`icon--file-edit`, etc.), reducing 19 rules to ~7.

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

### `.card--dark` — always-dark terminal variant

```css
.card--dark {
  background: var(--bg-terminal);
  color: var(--fg-on-dark);
  color-scheme: dark;
}
.card--dark .card-chrome {
  background: #050717;
  border-bottom-color: #1F2740;
  color: var(--ink-300);
}
```

### `.card-chrome` — sunk flex header bar

Absorbs the `.eyebrow` voice (resolves finding 1) and replaces five differently
named chrome bars (`.head`, `.chrome`, `.tn-chrome`, `.image-head`, `.meta-bar`).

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

### `.ct-terminal` — terminal output content type

Only used inside `.card--dark`. The `<pre>` inside needs padding; no additional
background is required as the card sets it.

```css
.ct-terminal { padding: 0; }      /* override .card-body padding */
.ct-terminal pre {
  margin: 0;
  padding: 16px 18px;
  white-space: pre;
  overflow: auto;
}
```

### `.window-dots` — three-dot window decoration

Resolves finding 6.

```css
.window-dots { display: flex; gap: 5px; }
.window-dots span {
  width: 9px; height: 9px;
  border-radius: 50%;
  background: var(--dot-color, var(--border-strong));
}
.card--dark .window-dots { --dot-color: #2C3656; }
```

### `.disclosure` — collapsible details/summary

Resolves finding 5.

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

```html
<article class="block tool-result">
  <div class="role"><span class="tag">tool_result</span></div>
  <div class="card card--dark">
    <div class="card-chrome">
      <div class="window-dots"><span></span><span></span><span></span></div>
      <span>bash</span>
    </div>
    <div class="card-body ct-terminal clamp">
      <div class="clamp-body"><pre>…ANSI output…</pre></div>
      <button class="clamp-toggle" type="button">
        <span class="label">Show more</span>
      </button>
    </div>
  </div>
</article>
```

The chrome (dots + label) sits outside `.clamp`. When the output is short, JS
adds `.is-fit` and hides the toggle; the card still renders correctly.

### Thinking — disclosure with direct prose body

The disclosure controls whether reasoning is shown. Once open, the full content
is visible. No clamp is needed — a second expand interaction on top of the
disclosure toggle would be redundant.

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

### Slash command: block-as-card

The slash command block is structurally close to correct: the content is
a short, fixed inline row (slash glyph + command name + args) that never
needs a clamp, and there is no chrome bar. The two problems are both
inherited from the base `.block` rule:

1. `border-left: 2px solid var(--rule-color)` renders an accent line to
   the *left of* the inner `.slash-card`, not on it.
2. `padding-left: 22px` indents the `.slash-card` away from that border.

`.block.conversation` solves this by overriding both properties so the
block itself becomes the card surface. `.block.slash-cmd` needs the same
override. The inner `.slash-card` div can then be flattened into the block
body directly, or kept as a content container with its own padding removed:

```css
.block.slash-cmd {
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-left: 3px solid var(--rule-color);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-1);
  padding: 12px 24px;
}
```

The content inside (`.slash`, `.cmd`, `.args` spans) stays as-is. No clamp
or disclosure is needed — the command is always a single short line.

### Callouts: a second envelope family

Several blocks display flat, non-elevated panels without card structure:

| Current class | Block | Character |
|---|---|---|
| `.redacted-note` | redacted thinking | sunk |
| `.cmd-output-body` | system output | sunk |
| `.err-callout` | parse error | coloured |
| `.api-error-card` | API error | coloured |

These share consistent padding, border, and radius but have no base class.
A `.callout` primitive (with `.callout--sunk` and `.callout--error` modifiers)
closes the remaining gap in the taxonomy.

---

## Priority

| Finding | Impact | Priority |
|---|---|---|
| Prose typography (×4 contexts) | Accidental divergence confirmed (`.cs-body code`) | **High** |
| Inline `code` in prose (×6 copies) | Same | **High** |
| Clamp outside terminal card (×2 blocks) | Chrome clipped by gradient mask | **High** |
| Clamp inside thinking disclosure (×1) | Two expand interactions for one piece of content | **High** |
| Slash command outer border + indent | `.block` base bleeds through; card not elevated | **High** |
| Eyebrow / mono-uppercase labels (×24) | No divergence yet; large noise | **High** |
| Elevated card surface (×5) | Clean-up; no divergence | Medium |
| Per-tool icon attribute selectors (×19) | Readability | Medium |
| `<details>` disclosure boilerplate (×3) | Clean-up | Low |
| Window-chrome dots (×2) | Trivial | Low |
