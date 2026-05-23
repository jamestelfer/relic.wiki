# CSS Audit: Duplication & Organisation

> Analysed: `internal/renderer/assets/component.css` (1245 lines),
> `colors_and_type.css`, and `highlight.css`.  
> Date: 2026-05-23

The stylesheet has grown organically — one block type at a time — and now
carries significant duplication. The seven findings below each include a
problem description with line-count evidence, and a concrete suggestion for
consolidation.

---

## 1. Design-system utility classes go entirely unused

`colors_and_type.css` defines `.eyebrow`, `.cataloged`, `.mono`, `.display`,
`.display-i`, and `.ui` as reusable building blocks. **None of them appear
anywhere in `component.css`.**

Instead, every component hand-rolls the same combination from scratch. The
mono-uppercase-metadata voice alone appears in **24 separate rule-sets**:
`.session-foot`, `.turn-meta`, `.turn-foot`, `.catalog`, `.clamp-toggle`,
`.theme-toggle`, `.tool-card .head`, `.tn-chrome`, `.ask-header`, `.ub-tag`,
`.ws-label`, `.meta-bar`, `.task-badge`, `.task-type`, `.session-result .sr-label`,
and more. Each carries the same four properties independently:

```css
font-family: var(--font-mono);
font-size: 11.5px;          /* or var(--text-xs) */
letter-spacing: 0.04em;     /* = var(--tracking-wide) */
text-transform: uppercase;
```

**Suggestion:** Use the `.eyebrow` class in templates where this pattern
appears, or — if the class cannot be placed on the element directly — define a
CSS `@layer` rule so the component can `@apply` it. Either way, there should be
one source of truth for the "metadata label" voice rather than 24.

---

## 2. Five copies of the elevated card pattern

These five selectors carry an identical combination of surface, border, radius,
and shadow:

| Selector | `overflow: hidden` | Note |
|---|---|---|
| `.tool-card` | ✓ | |
| `.block.conversation` | — | adds accent `border-left` |
| `.image-card` | ✓ | |
| `.task-notif` | ✓ | |
| `.session-result` | — | |

All five repeat:

```css
background: var(--bg-paper);
border: 1px solid var(--border);
border-radius: var(--radius-md);
box-shadow: var(--shadow-1);
```

**Suggestion:** Extract a `.card` utility:

```css
.card {
  background: var(--bg-paper);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-1);
}
```

Specialisations then only carry what differs. `.tool-card`, `.image-card`, and
`.task-notif` add `overflow: hidden`. `.block.conversation` adds its accent
`border-left`. This removes roughly 20 lines of duplicated declarations and
means adding a new card type is a single-line difference rather than
re-specifying all five properties.

---

## 3. Six copies of inline `code` in prose

The inline-code treatment — mono font, `0.88em`, small padding, `bg-sunk`
background, 3–4 px radius — appears six times with minor padding
inconsistencies:

| Context | Padding | Background |
|---|---|---|
| `.block.user .body code` | `1.5px 6px` | teal-tinted rgba (intentionally different) |
| `.block.assistant .body code, .block.error .body code, details.thinking .preview code` | `1.5px 6px` | `rgba(255,255,255,0.08)` |
| `.task-prompt code` | `1px 5px` | `var(--bg-sunk)` |
| `.plan-body code` | `1px 5px` | `var(--bg-sunk)` |
| `.cs-body code` | `1px 5px` | `var(--bg)` ← likely accidental |
| `.ask-freetext code` | `1px 5px` | `var(--bg-sunk)` |

The `.cs-body code` rule uses `var(--bg)` instead of `var(--bg-sunk)`. That
context renders markdown the same as `.plan-body` does, so the difference looks
accidental.

**Suggestion:** Introduce a `.md-body code` (or `.prose code`) rule for the
shared `0.88em` / `bg-sunk` treatment and apply it once. The user block's
teal-tinted code stays separate as it is genuinely different.

---

## 4. Markdown-rendered bodies styled in every context independently

There are four places that receive `renderMarkdown()` output but define their
own paragraph, list, and heading spacing rules independently:

| Context | Properties defined |
|---|---|
| `.block.assistant .body` | `p`, `h1`–`h6`, `code`, `pre`, `strong` |
| `.plan-body` | `h3`, `ol`, `ul`, `li`, `p`, `code` |
| `.tn-result` | `p`, `strong`, `ul`, `ol`, `li` |
| `.cs-body` | `p`, `code` |

These four contexts all receive identical markdown output but are styled in
isolation. Any future change to paragraph spacing, list margins, or inline code
must be made in up to four places. The `.plan-body h3` rule diverges
intentionally (uppercase eyebrow heading), but paragraph and list styling is
identical.

**Suggestion:** Create a single `.md-body` context class. Apply it in the
templates wherever `renderMarkdown()` output is dropped. Define `p`, `li`,
`code`, `pre`, `strong`, and heading rules once under `.md-body`. Contexts
that need visual adjustments (e.g. the plan body's uppercase H3) add a thin
modifier on top:

```css
.plan-body.md-body h3 {
  font-size: 13px;
  text-transform: uppercase;
  color: var(--fg-muted);
}
```

This is the single largest source of latent divergence — spacing drift across
contexts is invisible until it looks wrong.

---

## 5. Three `<details>` disclosure patterns with copied boilerplate

`details.thinking`, `details.compact-summary`, and `details.unknown-block`
each independently define:

```css
summary::-webkit-details-marker { display: none; }
summary::before { content: "▸"; font-size: 10px; transition: transform 0.15s; }
[open] summary::before { transform: rotate(90deg); }
```

`details.thinking` and `details.compact-summary` are nearly identical for
their chrome — background, border, radius, padding, and mono-font summary.
Only colours differ (violet tint vs. neutral).

**Suggestion:** Extract a `.disclosure` base class:

```css
.disclosure summary::-webkit-details-marker { display: none; }
.disclosure summary::before {
  content: "▸";
  font-size: 10px;
  transition: transform 0.15s;
}
.disclosure[open] summary::before { transform: rotate(90deg); }
```

`details.thinking` and `details.compact-summary` then override only background
and colour. `details.unknown-block` adds `border-style: dashed`. The template
adds `class="disclosure"` to each `<details>` element.

---

## 6. Window-chrome dots duplicated

`.tn-dots` (task notification) and `.term .chrome .dots` (terminal result block)
produce identical three-dot window decorations from the same markup pattern
(`<span></span><span></span><span></span>`):

```css
/* .term .chrome .dots */
display: flex; gap: 5px;
span { width: 9px; height: 9px; border-radius: 50%; background: #2C3656; }

/* .tn-dots */
display: flex; gap: 5px;
span { width: 9px; height: 9px; border-radius: 50%; background: var(--border-strong); }
```

The only difference is the dot colour — the terminal uses a hardcoded dark
value because `.term` forces `color-scheme: dark`.

**Suggestion:** A `.window-dots` utility with a `--dot-color` CSS custom
property unifies the two:

```css
.window-dots { display: flex; gap: 5px; }
.window-dots span {
  width: 9px; height: 9px;
  border-radius: 50%;
  background: var(--dot-color, var(--border-strong));
}
/* Terminal override */
.term .window-dots { --dot-color: #2C3656; }
```

---

## 7. Complex attribute selectors substituting for marker classes

Per-tool icon tints use 19 `[data-tool="X"]` attribute selector rules:

```css
.tool-card[data-tool="Read"]      .head .icon { background: var(--lapis-600); }
.tool-card[data-tool="Write"]     .head .icon { background: var(--lapis-600); }
.tool-card[data-tool="Edit"]      .head .icon { background: var(--lapis-700); }
.tool-card[data-tool="MultiEdit"] .head .icon { background: var(--lapis-700); }
/* … 15 more */
```

Read and Write share the same colour; Edit and MultiEdit share theirs. The
grouping is only visible by reading the repeated colour values — it is not
expressed in the selector structure.

**Suggestion:** Emit a semantic class on the `.icon` element in the template
(e.g. `icon--file-read`, `icon--file-write`/`icon--file-edit` etc.), grouping
tools that share a visual identity. The 19 attribute rules collapse to 6–8
class rules, the specificity is lower and more predictable, and the visual
grouping is explicit in both HTML and CSS.

---

## Summary

| Finding | Duplicate rule-sets | Priority |
|---|---|---|
| Eyebrow / mono-uppercase labels unused from design system | ~20 | High |
| Elevated card chrome | 5 | Medium |
| Inline `code` in prose | 6 | High — has accidental divergence |
| Markdown body typography | 4 | High — worst latent drift risk |
| `<details>` disclosure boilerplate | 3 | Low |
| Window-chrome dots | 2 | Low |
| Per-tool icon attribute selectors | 19 rules | Medium |

The three high-priority items (1, 3, 4) address places where the duplication
already has or will produce visible inconsistencies. Items 2, 5, 6, and 7 are
clean-up that reduce future maintenance burden without an urgency to act now.
