# CSS Architecture

> Analysed: `internal/renderer/assets/component.css` (1245 lines),
> `colors_and_type.css`, `highlight.css`, and `renderer.templ`.  
> Date: 2026-05-23

The stylesheet has grown organically, one block type at a time. The result is
significant duplication: 44 occurrences of `font-family: var(--font-mono)`, 24
`text-transform: uppercase`, five independent copies of the elevated card
surface, and six separate implementations of markdown prose typography. Each
new component reaches directly into the design-token layer and reassembles the
same structures from scratch.

The cause is a missing architectural layer between tokens and components.
Naming that layer — and defining the seven structural primitives it contains —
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
`.mono`, `.display`) intended to be shared. None of them appear in
`component.css`. Instead, components bypass them and re-specify their
properties directly.

A four-layer model describes what the codebase needs:

```
Layer 0  Design tokens          colors_and_type.css  (exists, partially used)
Layer 1  Structural primitives  (missing)
Layer 2  Block scaffold         article.block + div.role  (partially exists)
Layer 3  Compositions           role colours, per-tool tints, unique overrides
```

Layer 1 is where recurring shapes are named. Without it, every component
independently assembles the same structures from raw token values, and any
change to those structures must be applied everywhere.

---

## Block inventory

Every block in `renderer.templ` decomposes into at most four structural slots.
The table below maps all 21 types:

| Block | Outer shell | Chrome bar (current name) | Body content |
|---|---|---|---|
| `userText` | `block.conversation` _(is the card)_ | `.role` | prose |
| `assistantText` | `block.conversation` _(is the card)_ | `.role` | prose |
| `thinking` | `block.thinking` | `details > summary` | prose |
| `redactedThinking` | `block` | `.role` | callout |
| `toolCall` | `block.tool` | `.tool-card .head` | code / structured |
| `toolResult` | `block.tool-result` | `.term .chrome` | terminal `<pre>` |
| `taskNotification` | `block.tool-result` | `.tn-chrome` | prose + footer |
| `userBashInput` | `block.user-bash` | `.tool-card .head` | highlighted code |
| `userBashResult` | `block.user-bash-result` | `.term .chrome` | terminal `<pre>` |
| `image` | `block.image-block` | `.image-head` | `<img>` |
| `compactionSummary` | `block.meta` | `details > summary` | prose |
| `systemXML` | `block.meta` | `.meta-bar` | highlighted code |
| `system (meta)` | `block.meta` | `.meta-bar` | `<pre><code>` |
| `hookInjection` | `block.meta` | `.meta-bar` | _(label only)_ |
| `requestInterrupted` | `block.meta` | `.meta-bar` | _(label only)_ |
| `teammateMessage` | `block.meta` | `.meta-bar` | prose |
| `localCommand` | `block.slash-cmd` | _(none)_ | callout |
| `system (cmd_output)` | `block.cmd-output` | _(none)_ | callout |
| `error` | `block.error` | `.role` | callout |
| `apiError` | `block.api-error` | _(none)_ | callout |
| `raw` | `block.meta` | `details > summary` | highlighted JSON |

Three patterns stand out immediately:

- The chrome bar is named **five different things** (`.head`, `.chrome`,
  `.tn-chrome`, `.image-head`, `.meta-bar`) but shares the same structure in
  every case: a sunk flex row with mono metadata text and a bottom border.
- Blocks that render prose (`.body`, `.tn-result`, `.cs-body`, `.task-prompt`,
  `.plan-body`) style `p`, `li`, `code`, and headings **independently, six times**.
- Three `<details>` elements copy the same triangle-indicator boilerplate word
  for word.

---

## Findings

The seven specific problems, with evidence. Each maps to a primitive in the
[proposed layer](#the-proposed-primitive-layer).

### 1 · Design-system utility classes unused

`.eyebrow`, `.cataloged`, `.mono`, `.display`, `.display-i`, and `.ui` are
defined in `colors_and_type.css` as shared building blocks. None appear in
`component.css`. The mono-uppercase metadata voice alone is hand-rolled in
**24 separate rule-sets**, each independently specifying the same four
properties:

```css
font-family: var(--font-mono);
font-size: 11.5px;
letter-spacing: 0.04em;      /* = var(--tracking-wide) */
text-transform: uppercase;
```

Appears in: `.session-foot`, `.turn-meta`, `.turn-foot`, `.catalog`,
`.clamp-toggle`, `.theme-toggle`, `.tool-card .head`, `.tn-chrome`,
`.ask-header`, `.ub-tag`, `.ws-label`, `.meta-bar`, `.task-badge`, `.task-type`,
`.session-result .sr-label`, and more.

**Resolved by:** using `.eyebrow` from the existing token layer, or wiring
`.card-chrome` (see §2) to carry that voice as part of its definition.

---

### 2 · Five copies of the elevated card surface

Five selectors independently declare the same four properties:

| Selector | `overflow:hidden` | Variation |
|---|---|---|
| `.tool-card` | ✓ | — |
| `.block.conversation` | — | adds accent `border-left` |
| `.image-card` | ✓ | — |
| `.task-notif` | ✓ | — |
| `.session-result` | — | — |

```css
/* repeated verbatim in each */
background: var(--bg-paper);
border: 1px solid var(--border);
border-radius: var(--radius-md);
box-shadow: var(--shadow-1);
```

**Resolved by:** the `.card` primitive.

---

### 3 · Six copies of inline `code` in prose

The inline-code treatment — mono, `0.88em`, small padding, `bg-sunk`,
3–4 px radius — appears six times. Padding is inconsistent across them (1px 5px
vs. 1.5px 6px), and `.cs-body code` uses `var(--bg)` instead of
`var(--bg-sunk)`. That context renders the same markdown as `.plan-body`, so
the difference appears accidental rather than intentional.

| Context | Padding | Background |
|---|---|---|
| `.block.user .body code` | `1.5px 6px` | teal-tinted rgba _(intentionally different)_ |
| `.block.assistant .body code` + `.block.error .body code` + `details.thinking .preview code` | `1.5px 6px` | `rgba(255,255,255,0.08)` |
| `.task-prompt code` | `1px 5px` | `var(--bg-sunk)` |
| `.plan-body code` | `1px 5px` | `var(--bg-sunk)` |
| `.cs-body code` | `1px 5px` | `var(--bg)` ← likely accidental |
| `.ask-freetext code` | `1px 5px` | `var(--bg-sunk)` |

**Resolved by:** `.md-body code` in the `.md-body` primitive. The user block's
teal-tinted code is genuinely different and stays separate.

---

### 4 · Markdown body typography styled four times independently

Four contexts receive `renderMarkdown()` output but define their own `p`, `li`,
`code`, and heading rules in isolation:

| Context | Properties defined |
|---|---|
| `.block.assistant .body` | `p`, `h1`–`h6`, `code`, `pre`, `strong` |
| `.plan-body` | `h3`, `ol`, `ul`, `li`, `p`, `code` |
| `.tn-result` | `p`, `strong`, `ul`, `ol`, `li` |
| `.cs-body` | `p`, `code` |

Any change to paragraph spacing or list margins must be applied in up to four
places. The `.plan-body h3` treatment (uppercase eyebrow heading) is
intentionally different; paragraph and list styling is not.

This is the highest latent-divergence risk: spacing drift across contexts is
invisible until it looks wrong.

**Resolved by:** the `.md-body` primitive applied once at the element that
wraps `renderMarkdown()` output, with a narrow override for the plan heading.

---

### 5 · Three `<details>` elements copy identical disclosure boilerplate

`details.thinking`, `details.compact-summary`, and `details.unknown-block` each
independently define:

```css
summary::-webkit-details-marker { display: none; }
summary::before { content: "▸"; font-size: 10px; transition: transform 0.15s; }
[open] summary::before { transform: rotate(90deg); }
```

`details.thinking` and `details.compact-summary` are also near-identical in
their chrome — background, border, radius, padding, and mono summary font.
Only colours differ (violet vs. neutral).

**Resolved by:** the `.disclosure` primitive.

---

### 6 · Window-chrome dots duplicated

`.term .chrome .dots` (terminal result) and `.tn-dots` (task notification)
produce the same three-dot window decoration from identical markup. The only
difference is dot colour — the terminal hardcodes dark because `.term` forces
`color-scheme: dark`.

```css
/* .term .chrome .dots */
display: flex; gap: 5px;
span { width: 9px; height: 9px; border-radius: 50%; background: #2C3656; }

/* .tn-dots */
display: flex; gap: 5px;
span { width: 9px; height: 9px; border-radius: 50%; background: var(--border-strong); }
```

**Resolved by:** `.window-dots` with `--dot-color`.

---

### 7 · Attribute selectors substituting for marker classes

Per-tool icon tints use 19 `[data-tool="X"]` attribute-selector rules. Tools
that share a colour (Read + Write; Edit + MultiEdit) each require a separate
rule because the grouping is not expressed in the markup:

```css
.tool-card[data-tool="Read"]      .head .icon { background: var(--lapis-600); }
.tool-card[data-tool="Write"]     .head .icon { background: var(--lapis-600); }
.tool-card[data-tool="Edit"]      .head .icon { background: var(--lapis-700); }
.tool-card[data-tool="MultiEdit"] .head .icon { background: var(--lapis-700); }
/* … 15 more */
```

**Resolved by:** emitting a semantic class on the icon element in the template
(`icon--file-op`, `icon--file-edit`, etc.) so that 19 attribute rules collapse
to ~7 class rules and the visual grouping is explicit in both HTML and CSS.

---

## The proposed primitive layer

Seven classes form Layer 1. Each directly resolves one or more findings above.

### `.card` — elevated surface

Resolves finding 2.

```css
.card {
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: var(--shadow-1);
}
```

### `.card-chrome` — sunk flex header bar

Resolves finding 1 (carries the mono-uppercase voice) and unifies the five
differently-named chrome bars from the block inventory.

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

### `.card-section` — body section within a card

Covers the eight independent `border-top: 1px solid var(--border)` body
separators (`.ask-list`, `.task-delegation`, `.websearch-body`, `.todo-list`,
`.plan-body`, `.diff-body`, `.tn-footer`, MCP server bar). A `.card-section--lg`
modifier handles the 16px 20px padding variant.

```css
.card-section {
  padding: 12px 16px;
  border-top: 1px solid var(--border);
}
.card-section--lg { padding: 16px 20px; }
```

### `.card--dark` — always-dark terminal variant

The `.term` element is structurally a card with a forced dark colour scheme.
A BEM modifier preserves the intent explicitly.

```css
.card--dark {
  background: var(--bg-terminal);
  color: var(--fg-on-dark);
  color-scheme: dark;
  font-size: 13px;
  line-height: 1.65;
}
.card--dark .card-chrome {
  background: #050717;
  border-bottom-color: #1F2740;
  color: var(--ink-300);
}
```

### `.md-body` — markdown prose context

Resolves findings 3 and 4. Applied once to every element that wraps
`renderMarkdown()` output.

```css
.md-body { font-size: 15.5px; line-height: 1.65; }
.md-body p { margin: 0 0 0.85em; }
.md-body p:first-child { margin-top: 0; }
.md-body p:last-child  { margin-bottom: 0; }
.md-body strong { font-weight: 600; }
.md-body h1, .md-body h2, .md-body h3,
.md-body h4, .md-body h5, .md-body h6 {
  font-family: var(--font-ui);
  font-weight: 600;
  margin: 1rem 0 0.4rem;
  line-height: var(--leading-snug);
}
.md-body code {
  font-family: var(--font-mono);
  font-size: 0.88em;
  padding: 1px 5px;
  background: var(--bg-sunk);
  border-radius: 3px;
}
.md-body pre {
  background: var(--bg-code);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 1rem;
  overflow-x: auto;
  margin: 0.75rem 0;
}
.md-body pre code { background: none; padding: 0; font-size: var(--text-sm); }
.md-body table { border-collapse: collapse; margin: 0.5em 0 1.1em; }
.md-body table th, .md-body table td { /* … */ }
```

The plan body's uppercase heading override is a thin Layer 3 rule:

```css
.plan-body.md-body h3 {
  font-size: 13px;
  text-transform: uppercase;
  color: var(--fg-muted);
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

Each `<details>` element retains its own background and colour as a Layer 3
rule. `details.unknown-block` adds `border-style: dashed`.

---

## Composition examples

Under this taxonomy, adding a new block type requires naming only what is
unique to it. Three current blocks shown under the proposed structure:

### Tool call — zero new structural CSS

```html
<article class="block tool">
  <div class="role"><span class="tag">tool_use</span></div>
  <div class="card" data-tool="Bash">
    <div class="card-chrome">
      <span class="icon icon--shell">$</span>
      <span class="name">Bash</span>
      <span class="arg">…</span>
    </div>
    <div class="card-section">
      <!-- highlighted code -->
    </div>
  </div>
</article>
```

Only `icon--shell` is new. Card surface, chrome bar, body separator, and mono
label text are all inherited.

### Terminal result — zero new structural CSS

```html
<article class="block tool-result">
  <div class="role"><span class="tag">tool_result</span></div>
  <div class="clamp">
    <div class="clamp-body">
      <div class="card card--dark">
        <div class="card-chrome">
          <div class="window-dots"><span></span><span></span><span></span></div>
          <span>bash</span>
        </div>
        <pre>…</pre>
      </div>
    </div>
    <button class="clamp-toggle" type="button">…</button>
  </div>
</article>
```

The dark terminal is `card card--dark`. No new CSS.

### Task notification — only the badge is new

```html
<div class="card">
  <div class="card-chrome">
    <div class="window-dots"><span></span><span></span><span></span></div>
    <span class="tn-badge completed">completed</span>
    <span class="tn-summary">…</span>
  </div>
  <div class="card-section md-body">…</div>
  <div class="card-section card-section--footer">…</div>
</div>
```

`.tn-badge` is the only component-specific rule. Chrome, dots, body section,
markdown prose, and footer separator all come from Layer 1.

---

## Special cases

### Conversation blocks are block-as-card

The `user` and `assistant` blocks are a deliberate structural exception. The
`article.block.conversation` element is both the block wrapper and the card
surface — it carries the paper background, border, radius, and shadow directly.
This is intentional: conversation turns should feel different from tool outputs
(no internal chrome bar; the role tag sits inside the card rather than above it).

This should be documented as a named exception, not treated as a missing `.card`
instance:

```css
.block.conversation {
  /* The block IS the card for conversation turns.
     Shares visual properties with .card but is not composed from it —
     the block and card are the same element. */
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-left: 3px solid var(--rule-color);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-1);
  padding: 18px 24px 20px;
}
```

### Callouts are a second envelope family

Not every block uses a card. Several blocks display flat, non-elevated panels
that sit directly on the page background or in a sunk surface:

| Current class | Block | Elevation |
|---|---|---|
| `.redacted-note` | redacted thinking | sunk |
| `.slash-card` | local command | sunk |
| `.cmd-output-body` | system output | sunk |
| `.err-callout` | parse error | coloured |
| `.api-error-card` | API error | coloured |
| `.meta-bar` | hook / system / interrupt | flat |

These share a consistent padding, border, and radius pattern but currently have
no base class. A `.callout` primitive (with `.callout--sunk` and
`.callout--error` modifiers) would give this family a name and close the
remaining gap in the taxonomy.

---

## Priority

| Finding | Impact | Priority |
|---|---|---|
| Markdown body typography (×4 contexts) | Latent divergence already present (`.cs-body code` accidental) | **High** |
| Inline `code` in prose (×6 copies) | Accidental divergence confirmed | **High** |
| Eyebrow / mono-uppercase labels (×24) | Noise; no divergence yet | **High** |
| Elevated card surface (×5) | Clean-up; no divergence | Medium |
| Per-tool icon attribute selectors (×19) | Clean-up; improves readability | Medium |
| `<details>` disclosure boilerplate (×3) | Clean-up | Low |
| Window-chrome dots (×2) | Trivial | Low |
