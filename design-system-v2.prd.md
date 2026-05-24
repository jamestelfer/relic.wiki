# Design System v2 — Structured CSS Architecture

## Problem Statement

The `design-system/` directory contains a fully implemented design system for
relic: design tokens, component CSS, and static HTML preview files that define
the visual language for rendered transcripts. A detailed CSS architecture
review (`.wiki-sync/design-system-v2.rnd.md`) found that the stylesheet has
grown organically, one block type at a time, with a critical architectural
layer missing between the token definitions and the components.

The consequence is pervasive duplication: 46 hand-rolled rule-sets of the
mono-uppercase eyebrow voice, five independent copies of the elevated card
surface, five separate prose typography contexts (one of which —
`.cs-body code` — has already drifted, using `var(--bg)` instead of
`var(--bg-sunk)`), five independent inline-code rules, four `<details>`
elements each redefining the same disclosure boilerplate, and **three**
structural clamp-wraps-card bugs (terminal `toolResult`, `userBashResult`, and
the non-terminal `result-card` path) where the clamp wraps a card from the
outside, causing chrome to be gradient-masked. A band of `:has(.term)` /
`:has(.result-card)` workaround CSS has accumulated to mask the symptoms.

Each block independently assembles the same structures from raw token values.
Any cross-cutting change must be applied everywhere; the risk of divergence
compounds with each new block — and divergence has already occurred.

The current two-layer model:

```
Layer 0  Design tokens      colors_and_type.css  — variables, type scale, palette
(gap)    Structural prims   (missing)
Layer N  Components         component.css        — everything assembled here
```

The gap is the problem. Without a named primitive layer, there is no shared
vocabulary for the recurring shapes — card, chrome, clamp, disclosure,
callout, window-dots — and no single place to change them.

## Solution

Build a new design system under `design-system/upd/`, using the existing
`design-system/` as its basis, that closes the architectural gap by
introducing a four-layer model:

```
Layer 0  Design tokens      tokens.css         — carried forward from existing system
Layer 1  Primitives         primitives.css     — card, chrome, clamp, disclosure,
                                                 callout, window-dots, content types (NEW)
Layer 2  Scaffold           scaffold.css       — article.block, role, turn layout
Layer 3  Compositions       compositions.css   — role colours, tool tints, overrides
```

Layer 1 is where the recurring structural shapes are named once. Every block
then composes from those named primitives rather than re-specifying properties
from raw tokens. The research document defines the exact primitive set and
maps each primitive to the duplication finding it resolves.

**Scope boundary — the terminal pipeline.** `terminal_chrome.css`,
`terminal.css`, and `highlight.css` are stable, scoped outputs of the ANSI and
Chroma pipelines. They are carried forward verbatim and are not folded into
the primitive layer. The terminal surface (`.term`) is owned by
`terminal_chrome.css`; the primitive layer composes around it, not over it.
There is no `.card--dark` primitive and no `.ct-terminal` content-type class —
`.term` is both the surface and the typographic context for terminal output.

**Intent — preserve the visual identity.** This is a structural refactor, not
a redesign. Every primitive names a shape the current stylesheet already
produces; rendered output is visually equivalent to today's, pixel-for-pixel
where practical. Padding, type sizes, colours, radii, shadows, and spacing
all come from the existing rules. Where rules diverge (the `.cs-body code`
background bug), the divergence is corrected to match the dominant pattern,
not replaced with a new one. Retuning the type scale, reworking colour roles,
or restructuring the page layout are out of scope.

Alongside the CSS, two static HTML files define the component system:

- **`components.html`** — the definitive reference for every block type,
  organised by structural family. Families are defined first (the canonical
  exemplar), then each specialisation within the family. This file is the
  authority: its HTML structure defines what the production renderer must
  emit when it adopts this system.
- **`transcript.html`** — a complete multi-turn session rendered with the new
  component HTML and CSS, exercising every structural family end-to-end.

The new system also corrects the three known structural clamp bugs identified
in the research document, deletes the `:has()` workaround band, and replaces
`[data-tool]` attribute selectors with semantic icon classes.

This work is entirely within `design-system/upd/`. It is independent of the
production renderer (`internal/renderer/`). The goal is a coherent, correct,
design-authoritative system — production adoption is a separate subsequent
step.

## Requirements

### CSS Architecture

1. The design system shall organise CSS into four authored files: `tokens.css`,
   `primitives.css`, `scaffold.css`, and `compositions.css`.

2. `tokens.css` shall be the single source of truth for all design tokens
   (colour, typography, spacing, radius, shadow).

3. `primitives.css` shall define the structural building blocks: `.card`,
   `.card-chrome`, `.card-body`, the clamp modifier on `.card-body`,
   `.disclosure`, `.window-dots`, `.callout` (with `.callout--sunk` and
   `.callout--error` modifiers), and the prose and code content-type classes
   (`.ct-prose`, `.ct-code`).

4. `scaffold.css` shall define the block wrapper structure: `article.block`,
   `.role`, and turn-level layout.

5. `compositions.css` shall define per-role colours, per-tool icon tints via
   semantic classes, context-specific overrides (e.g. plan-body uppercase
   headings), and any block-specific rules that cannot be expressed through
   primitives alone.

6. `highlight.css`, `terminal.css`, and `terminal_chrome.css` shall be carried
   forward verbatim into `design-system/upd/`; they are out of scope for
   restructuring.

### Card Anatomy

7. The `.card` primitive shall be the sole elevated light surface used by all
   non-terminal card-based blocks; no block shall independently re-specify the
   card surface properties (background, border, radius, shadow). The terminal
   `.term` surface is exempt — it is the dark equivalent owned by
   `terminal_chrome.css`.

8. The `.card-chrome` primitive shall carry the eyebrow typographic voice
   (monospace, eyebrow size, `var(--tracking-wide)`, uppercase where used) as
   a base style; no block outside `.card-chrome` shall hand-roll this voice
   from raw tokens. The terminal `.term .chrome` is exempt and remains owned
   by `terminal_chrome.css`.

9. The clamp modifier shall be applied to `.card-body` only (and, for terminal
   blocks, to the body container inside `.term`); it shall never wrap a card
   from the outside.

10. If a terminal block uses the clamp, then the clamp shall sit inside
    `.term` such that `.term .chrome` is never subject to the gradient mask
    or `max-height` constraint.

11. If a non-terminal card block uses the clamp, then the clamp shall sit on
    `.card-body` such that `.card-chrome` is never subject to the gradient
    mask or `max-height` constraint.

12. If a block uses a `<details>` disclosure element, then its body shall not
    also use the clamp modifier.

13. When clamp content fits within its `max-height`, the system shall set
    `.is-fit` on the clamp container and hide the toggle button without
    removing it from the DOM.

14. No stylesheet in `design-system/upd/` shall contain a `:has(.term)` or
    `:has(.result-card)` rule — the structural fix in requirements 9–11
    obviates the workaround.

### Content Types

15. All blocks that render markdown prose shall use `.ct-prose` as their sole
    source of prose typography rules; no block shall independently specify
    paragraph spacing, heading scale, inline code treatment, or list margins.
    Context-specific overrides (e.g. plan-body heading scale) are permitted in
    `compositions.css` as overrides on top of `.ct-prose`.

16. All blocks that render Chroma syntax-highlighted output shall use
    `.ct-code` as their content-type class on the `.card-body`.

17. Terminal output shall be rendered inside the `.term` shell from
    `terminal_chrome.css`; the `.term pre` rules in that file own the
    terminal typographic context. No `.ct-terminal` class shall exist.

### Dark Mode

18. While `prefers-color-scheme: dark` is active, the system shall apply
    dark-mode token overrides to all surfaces, text colours, and borders.

19. While `prefers-color-scheme: dark` is active, the terminal `.term` surface
    shall remain visually distinct from the surrounding dark page surface.

### Icon Tints

20. Tool icon tints shall be expressed using semantic icon classes (e.g.
    `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`,
    `icon--task`) applied to the icon element. Tools that share a visual
    treatment shall share a class.

21. No `[data-tool]` attribute selector shall appear in any stylesheet of the
    new system.

### Structural Families

Six structural families cover all block types. The family determines the HTML
skeleton; primitives from Layer 1 compose within it. Every block belongs to
exactly one family.

**Card** — `article.block` wraps a `.card` div. The card is the elevated
light surface; the block wrapper and card are separate elements. An optional
`.card-chrome` provides a header bar. One or more `.card-body` sections hold
content, each optionally clamped.

```
article.block.<role>
└── div.card
    ├── div.card-chrome          ← optional
    └── div.card-body[.clamp] .ct-*
        ├── div.clamp-body       ← when clamped
        └── button.clamp-toggle  ← when clamped
```

Members: `toolCall`, `toolBody`, non-terminal `toolResult` (`.result-card`),
`userBashInput`, `image`, `taskNotification`, `sessionResult`.

**Terminal card** — `article.block` wraps a `.term` div (the dark surface
owned by `terminal_chrome.css`). The clamp, when used, lives inside `.term`
on the `pre` body container; `.term .chrome` always sits above it.

```
article.block.<role>
└── div.term
    ├── div.chrome               ← terminal_chrome.css
    └── div.clamp                ← optional; wraps pre when content may overflow
        ├── div.clamp-body
        │   └── pre              ← ANSI output
        └── button.clamp-toggle
```

Members: `toolResult` (terminal path), `userBashResult`.

**Conversation block** — `article.block` is both the block wrapper and the
card surface; there is no inner `.card` div. The role indicator sits inside
the block. Used exclusively for the human and assistant voice, where the
block *is* the elevated enclosure and a left-border rule expresses the role
rather than a chrome bar.

```
article.block.conversation.<role>
├── div.role
└── div.card-body[.clamp] .ct-*
    ├── div.clamp-body
    └── button.clamp-toggle
```

Members: `userText`, `assistantText`.

**Disclosure** — A `<details>` element where `<summary>` acts as the chrome
and the body follows directly. Controls whether content is visible at all:
open or closed, binary. Never combined with clamp.

```
article.block.<role>
└── details.card.disclosure
    ├── summary.card-chrome
    └── div.card-body .ct-*
```

Members: `thinking`, `compactionSummary`, `rawBlock`, `slashMerged`.

**Callout** — A flat, non-elevated panel. No `.card`, no chrome, no body
sections. A coloured or sunk box for content that needs visual emphasis
without lifting off the page surface.

```
article.block.<role>
└── div.callout [.callout--sunk | .callout--error]
```

Members: `redactedThinking`, `error`, `apiError`, `system (cmd_output)`.

**Meta-bar** — A thin ruled strip marking a system-level event. Not a content
container. Minimal structure: a single bar with a label or short inline
content. Distinct from callout in intent — a meta-bar marks that something
happened; a callout holds content to be read.

```
article.block.<role>
└── div.meta-bar
```

Members: `hookInjection`, `requestInterrupted`, `teammateMessage`,
`systemXML`, `system (meta)`, `compactionBoundary`.

22. The design system shall define exactly six structural families: card,
    terminal card, conversation block, disclosure, callout, and meta-bar,
    each with a distinct HTML skeleton as specified above.

23. Every block type in the inventory shall belong to exactly one structural
    family.

24. The retired `localCommandBlock` shall not appear in the new system; slash
    commands shall be modelled solely as `slashMerged` in the disclosure
    family.

### Component Reference (`components.html`)

25. `components.html` shall contain a documented entry for every block type
    in the block inventory (every row of the inventory table in
    `.wiki-sync/design-system-v2.rnd.md`).

26. When `components.html` introduces a structural family, the canonical
    family exemplar shall appear before any specialisation of that family.

27. Each entry in `components.html` shall show the expected rendered output
    and the corresponding HTML source.

### Transcript (`transcript.html`)

28. `transcript.html` shall render a complete multi-turn session exercising
    every structural family and at least one representative of each block
    type.

29. `transcript.html` shall reproduce the page layout of
    `design-system/preview/render.html` — rail, session header, turn
    grouping, and footer — with visually identical appearance. The CSS
    delivery mechanism (linked files vs inline) and the component HTML
    inside turns are not constrained by this requirement.

### General

30. If a card block has no chrome, then the first `.card-body` within that
    block shall not render a top border separator (achieved by dropping
    `.card-body`'s border-top — via padding-only — when no chrome precedes
    it).

31. The new design system files shall contain no references to external
    resources other than the Google Fonts `@import` in `tokens.css`.

## Implementation Decisions

**Four-file CSS split.** The layer boundary is enforced by file, not just by
comment. `primitives.css` has no knowledge of specific blocks;
`compositions.css` has no knowledge of raw token values — it composes only
through primitive classes and Layer 0 variables.

**`tokens.css` is a copy, not a symlink.** The new system is self-contained;
it does not reference the parent `design-system/` directory.

**`highlight.css`, `terminal.css`, and `terminal_chrome.css` are copied
verbatim.** They are stable, well-tested outputs of the Chroma and ANSI
pipelines. Changing them is out of scope. The primitive layer composes around
`.term`; it does not replace it. There is no `.card--dark` primitive.

**`components.html` is the authority, not a prototype.** Its HTML structure
defines what the production renderer must emit when this system is adopted.
Comments in the file should be explicit about the required class combinations
for each block type.

**Clamp is a modifier, not a wrapper element.** For non-terminal cards the
structure is `div.card-body.clamp > div.clamp-body + button.clamp-toggle`.
For terminal cards the clamp lives inside `.term` as
`div.clamp > div.clamp-body > pre`, alongside `div.chrome`. The toggle is
always in the DOM; JS adds `.is-fit` when content fits and `.is-open` when
the user expands. The JS selector that finds the clamp container must be
generalised from `btn.closest(".clamp")` so that it matches both
`.card-body.clamp` and the in-`.term` `.clamp` container.

**The `:has()` workaround band is deleted.** Rules of the form
`.clamp:not(.is-fit):has(.term) { … }`,
`.clamp:has(.term) .clamp-toggle { … }`,
`.clamp:not(.is-fit):has(.result-card) { … }`, and
`.clamp:has(.result-card) .clamp-toggle { … }` from the current
`component.css` are not carried forward. They exist only to mask the
clamp-wraps-card bug, which the structural fix obviates.

**Vestigial thinking-clamp CSS is removed.** Rules of the form
`details.thinking .thinking-body:has(.clamp)` from earlier iterations are not
carried forward. The production renderer does not emit a clamp inside
thinking; disclosure and clamp are orthogonal.

**Disclosure and clamp are orthogonal.** Disclosure (`<details>`) controls
visibility of the entire card body. Clamp controls overflow within an
already-visible body. They answer different questions and are never applied
to the same content.

**Semantic icon classes replace attribute selectors.** Tools that share a
visual treatment share a class. The mapping (e.g. Read + Write →
`icon--file-op`, Edit + MultiEdit → `icon--file-edit`) is defined once in
`compositions.css`, collapsing ~18 `[data-tool]` rules to ~7 semantic ones.

**`.window-dots` covers light cards only.** The terminal chrome's dots
(`.term .chrome .dots`) stay in `terminal_chrome.css` because they belong to
the terminal surface. `.window-dots` (with a `--dot-color` custom property)
replaces the `.rc-dots` rule on the `result-card` chrome.

**`transcript.html` page structure is frozen.** The rail, session header,
turn grouping, and footer carry forward from `render.html`. This PRD's scope
is the component layer, not the page layout.

## Testing Decisions

This is a static design system with no Go code. Verification is visual and
structural rather than automated.

- **CSS layer compliance**: verified by reading — `primitives.css` shall
  contain no block-specific selectors (no `.tool`, `.assistant`, `.user`,
  `.thinking`, etc.); `compositions.css` shall contain no raw token
  re-declarations (no `var(--font-…)`, `var(--color-…)`, `var(--radius-…)`,
  `var(--shadow-…)`, etc. — it composes through primitive classes).
- **Structural bug fixes**: verified by inspecting the rendered HTML in a
  browser — chrome of terminal and non-terminal cards is visible when the
  body content is clamped; thinking block has one expand interaction, not
  two.
- **`:has()` workaround removed**: grep for `:has(.term)` and
  `:has(.result-card)` across all files — must return zero matches.
- **Dark mode**: verified by toggling `prefers-color-scheme` in browser
  devtools.
- **All block types present**: verified by cross-referencing
  `components.html` against the block inventory table in the research
  document.
- **Visual regression baseline**: side-by-side comparison of `transcript.html`
  against `design-system/preview/render.html`. Any unintended visual
  difference is a bug in the refactor.

## Verification

Done is:

1. `design-system/upd/` contains exactly: `tokens.css`, `primitives.css`,
   `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`,
   `terminal_chrome.css`, `components.html`, `transcript.html` — all files
   at the top level of the directory (no subdirectories) so they can be
   published as a flat multi-file gist and referenced by relative URL from
   the HTML files.

2. Publishing `components.html` together with all CSS files as a public gist
   and opening the gisthost preview URL displays every structural family with
   the canonical exemplar appearing before any specialisation, and shows the
   HTML source for each entry.

3. Publishing `transcript.html` together with all CSS files as a public gist
   and opening the gisthost preview URL renders a complete multi-turn
   session. The page layout — rail, session header, turn grouping, footer —
   is visually identical to `design-system/preview/render.html`. The
   component HTML inside turns uses the new structure.

4. With `prefers-color-scheme: dark` active in the browser, both files render
   correctly with dark surfaces throughout, and terminal `.term` cards
   remain visually distinct from the surrounding page.

5. Expanding the clamp on a terminal `toolResult`, a `userBashResult`, and a
   non-terminal `result-card` (`toolResult` or `taskNotification`) shows the
   chrome unconditionally — the gradient mask never touches the chrome bar.

6. A thinking block has exactly one expand interaction (the `<details>`
   toggle); opening it shows the full prose body with no secondary clamp
   toggle.

7. The following greps over `design-system/upd/` all return zero matches:
   - `\[data-tool` in any `.css` file
   - `:has\(\.term\)` in any `.css` file
   - `:has\(\.result-card\)` in any `.css` file
   - Block-class selectors (`\.tool`, `\.assistant`, `\.user`, `\.thinking`,
     `\.hook`, `\.bash`, `\.image`, `\.task`, `\.error`, `\.raw`,
     `\.redacted`, `\.compaction`, `\.api`, `\.system`, `\.local`,
     `\.teammate`) in `primitives.css`
   - Raw token vars (`var\(--(font|color|radius|shadow|leading|tracking)-`)
     in `compositions.css`

8. Side-by-side visual comparison of `transcript.html` against
   `design-system/preview/render.html` shows no unintended visual differences
   in colours, type, spacing, radii, or shadows.

## Out of Scope

- Wiring the new system into the production renderer (`internal/renderer/`).
- Updating Go snapshot tests.
- Print CSS (`@media print`).
- Keyboard navigation (J/K/`/`) — the rail hints remain decorative.
- Changes to the rail, session header, or turn-level page structure.
- Changes to `highlight.css`, `terminal.css`, or `terminal_chrome.css` — they
  are carried forward verbatim.
- Retuning the type scale, colour roles, padding, radii, or shadows. This
  refactor preserves the current visual identity pixel-for-pixel where
  practical.
- A `.card--dark` primitive or `.ct-terminal` content-type class — the
  terminal surface is owned by `.term` in `terminal_chrome.css`.
- The retired `localCommandBlock` and standalone command-output block —
  superseded by `slashMerged`.

## Further Notes

The CSS architecture research document (`.wiki-sync/design-system-v2.rnd.md`)
is the primary source for this work. It contains the full block inventory
table, the eight duplication findings mapped to specific primitives, the
proposed CSS snippets for each Layer 1 primitive, composition examples
showing the correct HTML structure for key block types (including the
terminal card with clamp inside `.term`), the special-case treatment for
conversation blocks and callouts, and the priority ranking of findings.
Implementors should read it before beginning — this PRD describes outcomes;
the research document describes the shape of the solution.
