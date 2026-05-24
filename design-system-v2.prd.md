# Design System v2 — Structured CSS Architecture

## Problem Statement

The `design-system/` directory contains a fully implemented design system for
relic: design tokens, component CSS, and static HTML preview files that define
the visual language for rendered transcripts. A detailed CSS architecture
review (`.wiki-sync/css-architecture.research.rnd.md`) found that the
stylesheet has grown organically, one block type at a time, with a critical
architectural layer missing between the token definitions and the components.

The consequence is pervasive duplication: 44 occurrences of
`font-family: var(--font-mono)`, 24 re-implementations of the mono-uppercase
eyebrow voice, five independent copies of the elevated card surface, four
separate prose typography rulesets, and two structural bugs where the clamp
modifier wraps a terminal card from the outside, causing the chrome bar to be
gradient-masked. Each block independently assembles the same structures from
raw token values. Any cross-cutting change must be applied everywhere; the
risk of divergence compounds with each new block.

The current two-layer model:

```
Layer 0  Design tokens      colors_and_type.css  — variables, type scale, palette
(gap)    Structural prims   (missing)
Layer N  Components         component.css        — everything assembled here
```

The gap is the problem. Without a named primitive layer, there is no shared
vocabulary for the recurring shapes — card, chrome, clamp, disclosure — and no
single place to change them.

## Solution

Build a new design system under `design-system/upd/`, using the existing
`design-system/` as its basis, that closes the architectural gap by introducing
a four-layer model:

```
Layer 0  Design tokens      tokens.css      — carried forward from existing system
Layer 1  Primitives         primitives.css  — card, chrome, clamp, content types (NEW)
Layer 2  Scaffold           scaffold.css    — article.block, role, turn layout
Layer 3  Compositions       compositions.css — role colours, tool tints, overrides
```

Layer 1 is where the recurring structural shapes are named once. Every block
then composes from those named primitives rather than re-specifying properties
from raw tokens. The research document defines the exact primitive set and maps
each primitive to the duplication finding it resolves.

Alongside the CSS, two static HTML files define the component system:

- **`components.html`** — the definitive reference for every block type,
  organised by structural family. Families are defined first (the canonical
  exemplar), then each specialisation within the family. This file is the
  authority: its HTML structure defines what the production renderer must emit
  when it adopts this system.
- **`transcript.html`** — a complete multi-turn session rendered with the new
  component HTML and CSS, exercising every structural family end-to-end.

The new system also corrects the two known structural bugs identified in the
research document, and replaces `[data-tool]` attribute selectors with semantic
icon classes.

This work is entirely within `design-system/upd/`. It is independent of the
production renderer (`internal/renderer/`). The goal is a coherent, correct,
design-authoritative system — the production adoption is a separate subsequent
step.

## Requirements

### CSS Architecture

1. The design system shall organise CSS into four separate files: `tokens.css`,
   `primitives.css`, `scaffold.css`, and `compositions.css`.

2. `tokens.css` shall be the single source of truth for all design tokens
   (colour, typography, spacing, radius, shadow).

3. `primitives.css` shall define the structural building blocks: `.card`,
   `.card--dark`, `.card-chrome`, `.card-body`, the clamp modifier on
   `.card-body`, `.disclosure`, `.window-dots`, `.callout`, and the three
   content-type classes (`.ct-prose`, `.ct-code`, `.ct-terminal`).

4. `scaffold.css` shall define the block wrapper structure: `article.block`,
   `.role`, and turn-level layout.

5. `compositions.css` shall define per-role colours, per-tool icon tints via
   semantic classes, and any block-specific overrides that cannot be expressed
   through primitives alone.

6. `highlight.css` and `terminal.css` shall be copied from
   `internal/renderer/assets/` unchanged.

### Card Anatomy

7. The `.card` primitive shall be the sole elevated surface used by all
   card-based blocks; no block shall independently re-specify the card surface
   properties (background, border, radius, shadow).

8. The `.card-chrome` primitive shall carry the eyebrow typographic voice
   (monospace, uppercase, `var(--tracking-wide)`) as a base style; no block
   shall re-specify these properties outside `.card-chrome`.

9. The clamp modifier shall be applied to `.card-body` only; it shall never
   wrap the `.card` element from the outside.

10. If a terminal block has a `.card-chrome`, then the chrome shall sit outside
    the clamped region so it is never subject to the gradient mask or
    `max-height` constraint.

11. If a block uses a `<details>` disclosure element, then the body shall not
    also use the clamp modifier.

12. When the clamp content fits within its `max-height`, the system shall hide
    the toggle button without removing it from the DOM.

### Content Types

13. All blocks that render markdown prose shall use `.ct-prose` as their sole
    source of prose typography rules; no block shall independently specify
    paragraph spacing, heading scale, inline code treatment, or list margins.

14. All blocks that render Chroma syntax-highlighted output shall use `.ct-code`
    as their content-type class.

15. All blocks that render ANSI terminal output shall use `.ct-terminal` inside
    a `.card--dark` variant; the dark card shall set the terminal background
    and colour scheme.

### Dark Mode

16. While `prefers-color-scheme: dark` is active, the system shall apply
    dark-mode token overrides to all surfaces, text colours, and borders.

17. While `prefers-color-scheme: dark` is active, the `.card--dark` terminal
    variant shall remain visually distinct from the surrounding dark page
    surface.

### Icon Tints

18. Tool icon tints shall be expressed using semantic icon classes (e.g.
    `icon--shell`, `icon--file-op`, `icon--file-read`, `icon--web`,
    `icon--task`) applied to the icon element.

19. No `[data-tool]` attribute selector shall appear in any stylesheet of the
    new system.

### Structural Families

Five structural families cover all block types. The family determines the HTML
skeleton; primitives from Layer 1 compose within it. Every block belongs to
exactly one family.

**Card** — `article.block` wraps a `.card` div. The card is the elevated
surface; the block wrapper and card are separate elements. An optional
`.card-chrome` provides a header bar. One or more `.card-body` sections hold
content, each optionally clamped.

```
article.block.<role>
└── div.card [.card--dark]
    ├── div.card-chrome          ← optional
    └── div.card-body[.clamp] .ct-*
        ├── div.clamp-body       ← when clamped
        └── button.clamp-toggle ← when clamped
```

Members: `toolCall`, `toolBody`, `toolResult`, `userBashInput`,
`userBashResult`, `image`, `taskNotification`.

**Conversation block** — `article.block` is both the block wrapper and the
card surface; there is no inner `.card` div. The role indicator sits inside the
block. Used exclusively for the human and assistant voice, where the block *is*
the elevated enclosure and a left-border rule expresses the role rather than a
chrome bar.

```
article.block.conversation.<role>
├── div.role
└── div.card-body[.clamp] .ct-*
    ├── div.clamp-body
    └── button.clamp-toggle
```

Members: `userText`, `assistantText`, `localCommand`.

**Disclosure** — A `<details>` element where `<summary>` acts as the chrome
and the body follows directly. Controls whether content is visible at all:
open or closed, binary. Never combined with clamp — disclosure already provides
the single-interaction reveal; adding clamp would require two expand
interactions for one piece of content.

```
article.block.<role>
└── details.card.disclosure
    ├── summary.card-chrome
    └── div.card-body .ct-*
```

Members: `thinking`, `compactionSummary`, `rawBlock`.

**Callout** — A flat, non-elevated panel. No `.card`, no chrome, no body
sections. A coloured or sunk box for content that needs visual emphasis without
lifting off the page surface.

```
article.block.<role>
└── div.callout [.callout--sunk | .callout--error]
```

Members: `redactedThinking`, `error`, `apiError`.

**Meta-bar** — A thin ruled strip marking a system-level event. Not a content
container. Minimal structure: a single bar with a label or short inline
content. Distinct from callout in intent — a meta-bar marks that something
happened; a callout holds content to be read.

```
article.block.<role>
└── div.meta-bar
```

Members: `hookInjection`, `requestInterrupted`, `teammateMessage`, `systemXML`,
`systemMeta`.

20. The design system shall define exactly five structural families: card,
    conversation block, disclosure, callout, and meta-bar, each with a
    distinct HTML skeleton as specified above.

21. Every block type shall belong to exactly one structural family.

### Component Reference (`components.html`)

22. `components.html` shall contain a documented entry for every block type in
    the block inventory (all rows of the inventory table from the CSS
    architecture research).

23. When `components.html` introduces a structural family, the canonical family
    exemplar shall appear before any specialisation of that family.

24. Each entry in `components.html` shall show the expected rendered output and
    the corresponding HTML source.

### Transcript (`transcript.html`)

25. `transcript.html` shall render a complete multi-turn session exercising
    every structural family and at least one representative of each block type.

26. `transcript.html` shall reproduce the page layout of
    `design-system/preview/render.html` — rail, session header, turn
    grouping, and footer — with visually identical appearance. The CSS
    delivery mechanism (linked files vs inline) and the component HTML
    inside turns are not constrained by this requirement.

### General

27. If a block type has no chrome, then the first `.card-body` within that
    block shall not render a top border separator.

28. The new design system files shall contain no references to external
    resources other than Google Fonts.

## Implementation Decisions

**Four-file CSS split.** The layer boundary is enforced by file, not just by
comment. `primitives.css` has no knowledge of specific blocks; `compositions.css`
has no knowledge of raw token values — it composes only through primitive
classes and Layer 0 variables.

**`tokens.css` is a copy, not a symlink.** The new system is self-contained;
it does not reference the parent `design-system/` directory.

**`highlight.css` and `terminal.css` are copied verbatim.** They are stable,
well-tested outputs of the Chroma and ANSI pipelines. Changing them is out of
scope.

**`components.html` is the authority, not a prototype.** Its HTML structure
defines what the production renderer must emit when this system is adopted.
Comments in the file should be explicit about the required class combinations
for each block type.

**Clamp is a modifier on `.card-body`, not a wrapper element.** The correct
structure is `div.card-body.clamp > div.clamp-body + button.clamp-toggle`. The
toggle is always in the DOM; JS adds `.is-fit` when content fits and `.is-open`
when the user expands. The existing `render.html` JS uses `btn.closest(".clamp")`
to find the clamp container; `transcript.html` must update this to
`btn.closest(".card-body.clamp")` to match the new structure.

**Disclosure and clamp are orthogonal.** Disclosure (`<details>`) controls
visibility of the entire card body. Clamp controls overflow within an already-
visible body. They answer different questions and are never applied to the same
content.

**Semantic icon classes replace attribute selectors.** Tools that share a
visual treatment share a class. The mapping (e.g. Read + Write → `icon--file-op`,
Edit + MultiEdit → `icon--file-edit`) is defined once in `compositions.css`.

**`transcript.html` page structure is frozen.** The rail, session header,
turn grouping, and footer carry forward from `render.html`. This PRD's scope
is the component layer, not the page layout.

## Testing Decisions

This is a static design system with no Go code. Verification is visual and
structural rather than automated.

- **CSS layer compliance**: verified by reading — `primitives.css` shall contain
  no block-specific selectors; `compositions.css` shall contain no raw token
  re-declarations.
- **Structural bug fixes**: verified by inspecting the rendered HTML in a
  browser — terminal card chrome is visible when content is clamped; thinking
  block has one expand interaction, not two.
- **Dark mode**: verified by toggling `prefers-color-scheme` in browser devtools.
- **All block types present**: verified by cross-referencing `components.html`
  against the block inventory table.

## Verification

Done is:

1. `design-system/upd/` contains exactly: `tokens.css`, `primitives.css`,
   `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`,
   `components.html`, `transcript.html` — all CSS files are at the top level
   of the directory (no `styles/` subdirectory) so they can be published as a
   flat multi-file gist and referenced by relative URL from the HTML files.
2. Publishing `components.html` and all CSS files as a public gist and opening
   the gisthost preview URL displays all structural families with exemplar
   before specialisation and shows the HTML source for each entry.
3. Publishing `transcript.html` and all CSS files as a public gist and opening
   the gisthost preview URL renders a complete multi-turn session. The page
   layout — rail, session header, turn grouping, footer — is visually identical
   to `design-system/preview/render.html`. The component HTML inside turns uses
   the new structure.
4. With `prefers-color-scheme: dark` active in the browser, both files render
   correctly with dark surfaces throughout, and terminal cards remain visually
   distinct.
5. Expanding a terminal card's clamp shows the chrome unconditionally — the
   gradient mask does not touch the chrome bar.
6. A thinking block has exactly one expand interaction (the `<details>` toggle);
   opening it shows the full prose body with no secondary clamp toggle.
7. No `[data-tool]` selector appears in any file under `design-system/upd/`.

## Out of Scope

- Wiring the new system into the production renderer (`internal/renderer/`).
- Updating Go snapshot tests.
- Print CSS (`@media print`).
- Keyboard navigation (J/K//) — the rail hints remain decorative.
- Changes to the rail, session header, or turn-level page structure.
- Changes to `highlight.css` or `terminal.css`.

## Further Notes

The CSS architecture research document (`.wiki-sync/css-architecture.research.rnd.md`)
is the primary source for this work. It contains the full block inventory
table, the seven duplication findings mapped to specific primitives, the
proposed CSS snippets for each Layer 1 primitive, composition examples showing
the correct HTML structure for key block types, and the priority ranking of
findings. Implementors should read it before beginning — this PRD describes
outcomes; the research document describes the shape of the solution.
