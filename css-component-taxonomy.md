# CSS Component Taxonomy

> Companion to: [CSS Audit](css-audit)  
> Date: 2026-05-23

The [CSS Audit](css-audit) catalogued seven areas of duplication. This page
explains the underlying cause: the stylesheet currently has no structural
middle layer between design tokens and fully-realised components. Every
component is a bespoke assembly of raw token values. The fix is to name and
define the structural layer that is already implicit in the markup.

---

## The missing layer

The current architecture has two layers:

```
Layer 0  Design tokens          colors_and_type.css
         ↕  (nothing here)
Layer 2  Components             component.css  ← everything lands here
```

The audit found 44 occurrences of `font-family: var(--font-mono)`, 24
`text-transform: uppercase`, 16 `border-radius: var(--radius-md)`, and five
copies of the elevated card surface — all because components reach directly
into the token layer and reassemble the same structures from scratch.

What is missing is a **structural primitive layer** that names the recurring
shapes:

```
Layer 0  Design tokens          colors_and_type.css  (exists)
Layer 1  Structural primitives  (missing)
Layer 2  Block scaffold         article.block + div.role  (partially exists)
Layer 3  Compositions           component-specific rules  (currently: everything)
Layer 4  Role variants          accent colours, per-tool tints
```

---

## Structural audit of every block type

Mapping the 21 block templates to their structural parts reveals that every
block is a combination of at most four structural pieces:

| Block | Outer shell | Chrome bar | Content |
|---|---|---|---|
| `userText` | `block.conversation` _(is the card)_ | `.role` | `.md-body` |
| `assistantText` | `block.conversation` _(is the card)_ | `.role` | `.md-body` |
| `thinking` | `block.thinking` | `details summary` | `.md-body` |
| `redactedThinking` | `block` | `.role` | inline callout |
| `toolCall` | `block.tool` | `.tool-card .head` | code / structured |
| `toolResult` | `block.tool-result` | `.term .chrome` (.dots + label) | `pre` (ANSI) |
| `taskNotification` | `block.tool-result` | `.tn-chrome` (.tn-dots + badge) | `.md-body` + footer |
| `userBashInput` | `block.user-bash` | `.tool-card .head` | highlighted code |
| `userBashResult` | `block.user-bash-result` | `.term .chrome` (.dots + label) | `pre` (ANSI) |
| `image` | `block.image-block` | `.image-head` | `<img>` |
| `compactionSummary` | `block.meta` | `details summary` | `.md-body` |
| `systemXML` | `block.meta` | `.meta-bar` | highlighted code |
| `system (meta)` | `block.meta` | `.meta-bar` | `pre code` |
| `hookInjection` | `block.meta` | `.meta-bar` | _(inline only)_ |
| `requestInterrupted` | `block.meta` | `.meta-bar` | _(inline only)_ |
| `teammateMessage` | `block.meta` | `.meta-bar` | `.md-body` |
| `localCommand` | `block.slash-cmd` | _(none)_ | inline callout |
| `system (cmd_output)` | `block.cmd-output` | _(none)_ | inline callout |
| `error` | `block.error` | `.role` | inline callout |
| `apiError` | `block.api-error` | _(none)_ | inline callout |
| `raw` | `block.meta` | `details summary` | highlighted JSON |

The chrome bar alone is named five different things (`.head`, `.chrome`,
`.tn-chrome`, `.image-head`, `.meta-bar`) but shares the same structure in
every case. The content type `.md-body` is implemented separately six times.

---

## The proposed primitive layer

These seven primitives cover the recurring shapes. Together they form **Layer 1**.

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

Replaces the five independent copies on `.tool-card`, `.image-card`,
`.task-notif`, `.ask-result`, and `.session-result`. The conversation blocks
are a deliberate exception — see [Conversation blocks as
cards](#conversation-blocks-as-cards).

### `.card-chrome` — sunk flex header bar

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

Replaces `.tool-card .head`, `.image-head`, `.tn-chrome`, and `.term .chrome`
— four different names for the same pattern.

### `.card-section` — content section within a card

```css
.card-section {
  padding: 12px 16px;
  border-top: 1px solid var(--border);
}
```

Replaces the eight independent `border-top: 1px solid var(--border)` body
separators across `.ask-list`, `.task-delegation`, `.websearch-body`,
`.todo-list`, `.plan-body`, `.diff-body`, `.tn-footer`, and the MCP server bar.
Padding varies slightly; modifiers (`.card-section--lg` for 16px 20px) cover
the range.

### `.card--dark` — terminal display variant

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

The `.term` element is structurally a card with a dark-forced colour scheme.
Making it a modifier unifies the structure while preserving the intentional
dark-always treatment.

### `.md-body` — markdown prose context

```css
.md-body { font-size: 15.5px; line-height: 1.65; }
.md-body p { margin: 0 0 0.85em; }
.md-body p:first-child { margin-top: 0; }
.md-body p:last-child { margin-bottom: 0; }
.md-body strong { font-weight: 600; }
.md-body h1, .md-body h2, /* … */ .md-body h6 {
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
.md-body pre { /* … */ }
.md-body ul, .md-body ol, .md-body li { /* … */ }
.md-body table { /* … */ }
```

Applied to every element that receives `renderMarkdown()` output:
`.block.conversation .body`, `.plan-body`, `.tn-result`, `.cs-body`,
`.task-prompt`, and `.block.thinking .preview`.

### `.window-dots` — three-dot window decoration

```css
.window-dots { display: flex; gap: 5px; }
.window-dots span {
  width: 9px; height: 9px;
  border-radius: 50%;
  background: var(--dot-color, var(--border-strong));
}
```

With one override for the always-dark terminal context:

```css
.card--dark .window-dots { --dot-color: #2C3656; }
```

Replaces `.term .chrome .dots` and `.tn-dots` — identical markup, identical
structure, different colour context.

### `.disclosure` — collapsible details/summary

```css
.disclosure > summary::-webkit-details-marker { display: none; }
.disclosure > summary { list-style: none; cursor: pointer; }
.disclosure > summary::before {
  content: "▸";
  font-size: 10px;
  flex-shrink: 0;
  transition: transform 0.15s;
}
.disclosure[open] > summary::before { transform: rotate(90deg); }
```

Applied to `details.thinking`, `details.compact-summary`, and
`details.unknown-block`. Each still carries its own background, border, and
colour overrides as Layer 3 rules.

---

## How blocks compose from primitives

Under this taxonomy a new block is assembled from named pieces rather than
freshly specified. Three examples:

### Tool call

```html
<article class="block tool">
  <div class="role"><span class="tag">tool_use</span></div>
  <div class="card" data-tool="Bash">
    <div class="card-chrome">
      <span class="icon icon--bash">$</span>
      <span class="name">Bash</span>
      <span class="arg">…</span>
    </div>
    <div class="card-section">
      <!-- highlighted code -->
    </div>
  </div>
</article>
```

CSS additions needed: zero for structure. Only the `icon--bash` tint is new.

### Terminal result

```html
<article class="block tool-result">
  <div class="role"><span class="tag">tool_result</span></div>
  <div class="clamp">
    <div class="clamp-body">
      <div class="card card--dark">
        <div class="card-chrome">
          <div class="window-dots"><span></span><span></span><span></span></div>
          <span class="label">bash</span>
        </div>
        <pre>…</pre>
      </div>
    </div>
    <button class="clamp-toggle" type="button">…</button>
  </div>
</article>
```

CSS additions needed: zero. The dark terminal is now `card card--dark`.

### Task notification

```html
<div class="card">
  <div class="card-chrome">
    <div class="window-dots">…</div>
    <span class="tn-badge completed">completed</span>
    <span class="tn-summary">…</span>
  </div>
  <div class="card-section md-body">…</div>
  <div class="card-section card-section--footer">…</div>
</div>
```

CSS additions needed: `.tn-badge` styling only. Chrome, dots, body section,
markdown prose, and footer separator all come for free.

---

## Conversation blocks as cards

The `user` and `assistant` conversation blocks are a deliberate exception. The
`article.block.conversation` element _is_ the card surface — it carries the
paper background, border, radius, and shadow. This is intentional: conversation
turns should feel different from tool outputs (no internal chrome bar, the role
tag is part of the card rather than above it).

This pattern can be preserved explicitly in the taxonomy as:

```css
.block.conversation {
  /* composes .card visually but is not the .card element —
     the block and the card are the same element here */
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-left: 3px solid var(--rule-color);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-1);
  padding: 18px 24px 20px;
}
```

This should be documented as an intentional exception, not treated as a missing
`.card` class.

---

## Callouts: a second envelope family

Not everything is a card. Several blocks display flat, non-elevated panels:

| Current class | Used in |
|---|---|
| `.err-callout` | parse errors |
| `.api-error-card` | API errors |
| `.redacted-note` | redacted thinking |
| `.slash-card` | local commands |
| `.cmd-output-body` | system output |
| `.meta-bar` | hook/system/interrupt inline metadata |

These are a separate structural family: **callouts**. They sit directly on the
page background (or slightly sunk) without elevation. A `.callout` base — or
at minimum a `.callout--sunk` and `.callout--warning` — would unify the
consistent padding, border, and radius pattern these share, while keeping them
visually distinct from cards.

---

## Relationship to the audit findings

Each audit finding maps to a primitive in this taxonomy:

| Audit finding | Resolved by |
|---|---|
| Eyebrow labels (×20) | `.eyebrow` in `colors_and_type.css` — already defined, just unused |
| Elevated card chrome (×5) | `.card` primitive |
| Inline `code` in prose (×6) | `.md-body code` rule |
| Markdown body typography (×4) | `.md-body` context class |
| `<details>` boilerplate (×3) | `.disclosure` primitive |
| Window-chrome dots (×2) | `.window-dots` primitive |
| Per-tool icon attribute selectors (×19) | semantic classes on `.icon` in Layer 4 |

Introducing the primitive layer (Layer 1) and applying it consistently would
also make the callout family a first-class concept rather than a collection of
one-off rules — closing the remaining gap between the token layer and
component-specific CSS.
