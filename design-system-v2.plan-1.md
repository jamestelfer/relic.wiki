# Plan: Design System v2 - Structured CSS Architecture

> Source PRD: `.wiki-sync/design-system-v2.prd.md`
> Research: `.wiki-sync/design-system-v2.rnd.md`

## Architectural decisions

Durable decisions that apply across all phases:

- **Output location**: `design-system/upd/` — entirely separate from `design-system/`. No files in the parent directory are modified.
- **Source of truth for visual identity**: the existing `design-system/` directory — chiefly `internal/renderer/assets/component.css` (1483 lines), plus `colors_and_type.css`, `terminal_chrome.css`, and the preview HTML — is the source from which the deduplicated primitive layer is extracted. Every primitive in Layer 1 names a shape these stylesheets already produce; padding, type sizes, colours, radii, shadows, and spacing carry forward unchanged. Where the existing rules diverge (e.g. `.cs-body code` using the wrong background), the divergence is corrected to match the dominant pattern, not replaced with a new value. Agents implementing each phase read the relevant existing rules and absorb them into the matching primitive.
- **CSS files**: exactly six — `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`. No others. **`terminal_chrome.css` is not present**; its rules fold into the primitive layer.
- **Flat directory — no `styles/` subdirectory**: all CSS files sit alongside the HTML files directly in `design-system/upd/`. This allows the full set to be published as a single directory via Dollop and referenced by simple relative URL (`<link href="tokens.css">`) from the HTML files.
- **Visual verification via Dollop**: the environment is headless. After each phase that produces or updates an HTML file, publish `design-system/upd/` with `dollop create --days 7 design-system/upd`, open the relevant HTML file under the returned directory URL, and record the published URL(s) in `.wiki-sync/design-system-v2.progress-1.md`.
- **Layer boundary enforced by file**: `primitives.css` contains no block-specific selectors; `compositions.css` contains no raw token re-declarations (uses only primitive classes and Layer 0 variables).
- **tokens.css is a copy**, not a symlink. Self-contained; does not reference `design-system/`.
- **`highlight.css` and `terminal.css` are carried forward as palette files** from `internal/renderer/assets/`, with one explicit exception: remove any legacy `.term` surface selector, `.term`-scoped override, or `.term`-referencing comment inherited from the old dark-surface implementation. The remaining palette rules (`.chroma .k`, `.term-fg30`, etc.) are otherwise preserved.
- **`terminal_chrome.css` is deleted, not copied**. Its `.term`, `.term .chrome`, `.term .chrome .dots`, and `.term pre` rules are authored structural CSS that duplicate primitives. They are absorbed into `.card.card--dark`, `.card-chrome` (with a `.card--dark .card-chrome` override in `compositions.css`), `.window-dots`, and `.ct-terminal`.
- **`.card--dark` is a colour-scheme modifier, not a structural variant**. It sets `color-scheme: dark` and pins surface/border/chrome tokens to their dark values regardless of page theme. The structure (`.card-chrome`, `.card-body`, `.clamp`, `.window-dots`) is identical to a light card.
- **Disclosure chevron is a primitive responsibility**. `.disclosure > summary::after` supplies a right-aligned, CSS-drawn chevron that rotates on `[open]`. Compositions (Phase 6: thinking, compactSummary, rawBlock, slashMerged) must **not** add their own chevron span (`thinking-chevron`, `cs-chevron`, `ub-chevron`, `sm-chevron` are all retired). The summary content is the composition's responsibility; the chevron is not.
- **Clamp toggle is normal-flow**, a sibling of `.clamp-body` inside `.card-body.clamp`. It is not absolute-positioned. The mask gradient on `.clamp-body` fades content into whatever background the surrounding `.card-body` inherits (paper for light cards, terminal-dark for dark cards) and the toggle sits below as an edge-to-edge strip with a `border-top` separator.
- **Conversation clamp escapes the conversation card's inset padding** via a Layer 3 composition override (`.block.conversation > .card-body.clamp { margin: 10px -24px -20px; border-top: 1px solid var(--border); }`). `.block.conversation` has `overflow: hidden` in `scaffold.css` so the card's `border-radius` clips the clamp's square corners.
- **`.ct-terminal` is a content type**, peer of `.ct-code` and `.ct-prose`. It is the context the verbatim `terminal.css` ANSI palette expects, and only ever appears inside a `.card--dark` card (since `terminal.css` uses `light-dark()` keyed on `color-scheme: dark`).
- **No `.term` selector** exists in any authored stylesheet. The `.term-fg*` / `.term-bg*` ANSI classes in `terminal.css` are unaffected — they are different identifiers from the deleted `.term` surface selector.
- **Clamp is a modifier on `.card-body`**: `div.card-body.clamp > div.clamp-body + button.clamp-toggle`. Identical for light and dark cards. Never wraps `.card` from outside.
- **One JS clamp selector**: `btn.closest(".card-body.clamp")`. Because dark cards share the same clamp structure as light cards, one selector covers every clamp in the system.
- **Disclosure and clamp are orthogonal**: never applied to the same content.
- **`:has()` workaround band is deleted**: no `:has(.term)` or `:has(.result-card)` rules exist in the new system.
- **toolResult**: terminal-shell results (bash) → `.card.card--dark` + `.ct-terminal`; all other tool results → `.card` + `.ct-code` or `.ct-prose`.
- **Semantic icon classes** replace `[data-tool]` attribute selectors. Tools sharing a tint share a class (e.g. `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task`).
- **`components.html` is the authority**: its HTML structure defines what the production renderer must emit when this system is adopted. Each entry shows rendered output and HTML source.
- **`transcript.html` page structure is frozen**: rail, session header, turn grouping, and footer carry forward from `design-system/preview/render.html`. JS clamp selector updated to `btn.closest(".card-body.clamp")`.
- **`localCommandBlock` is retired**: slash commands are modelled solely as `slashMerged` in the disclosure family.
- **`design-system/SKILL.md` must not be updated until `components.html` is complete** (end of Phase 7). The SKILL.md rewrite is derived from `components.html` as the source of truth — it must not be written speculatively. The v1 vocabulary in the current SKILL.md (old class names, `[data-tool]` references, `.term` surface, wrong clamp structure) remains in place until then.
- **Google Fonts `@import`** in `tokens.css` is the sole permitted external resource.

## P0 baseline and standard quality gate

This is a static design system. There is no build pipeline or test suite. Verification is structural (grep) and visual (Dollop-published directory URLs).

**Structural checks** (run before Phase 1 and before each phase completion):

```sh
# No data-tool attribute selectors in any stylesheet
grep -r '\[data-tool' design-system/upd/ --include='*.css' && echo FAIL || echo PASS

# No :has(.term) or :has(.result-card) workaround rules
grep -rE ':has\(\.(term|result-card)\)' design-system/upd/ --include='*.css' && echo FAIL || echo PASS

# No legacy .term surface selector, .term-scoped override, or .term comment.
# The .term-fg* / .term-bg* ANSI classes are different identifiers — they
# match \.term- with a hyphen and remain allowed.
grep -rE '\.term([^-a-zA-Z0-9_]|$)' design-system/upd/ --include='*.css' && echo FAIL || echo PASS

# No terminal_chrome.css file in the output directory
test -e design-system/upd/terminal_chrome.css && echo FAIL || echo PASS

# No raw token re-declarations in compositions.css
# (no var(--color-*), var(--font-*), var(--radius-*) etc. — only via primitives)
grep -E 'var\(--(font|color|radius|shadow|leading|tracking)-' design-system/upd/compositions.css && echo FAIL || echo PASS

# No block-specific selectors in primitives.css
# (no .tool, .assistant, .user, .thinking, .hook etc.)
grep -E '\.(tool|assistant|user|thinking|hook|bash|image|task|error|raw|redacted|compaction|api|system|local|teammate)' design-system/upd/primitives.css && echo FAIL || echo PASS
```

**P0 baseline** (run before Phase 1):
- [ ] `internal/renderer/assets/component.css` exists and is readable — primary source for the deduplicated primitive layer
- [ ] `design-system/colors_and_type.css` exists and is readable — source for `tokens.css`
- [ ] `internal/renderer/assets/highlight.css` exists and is readable — source palette, carried forward with the `.term` cleanup exception
- [ ] `internal/renderer/assets/terminal.css` exists and is readable — source palette, carried forward with the `.term` cleanup exception
- [ ] `design-system/preview/render.html` exists — page layout reference for `transcript.html`

**Visual verification** (headless — publish via Dollop):
```sh
# From repo root — publish the whole output directory and keep the link stable
BASE_URL="$(dollop create --days 7 design-system/upd)"
printf '%s\n' "$BASE_URL"
# Then open the specific artifact:
# ${BASE_URL%/}/components.html
# ${BASE_URL%/}/transcript.html
# Record the base URL and the concrete artifact URL(s) in
# .wiki-sync/design-system-v2.progress-1.md
```
Dark mode: enable `prefers-color-scheme: dark` via browser devtools on the published page.

Re-run structural checks before marking each phase complete.

---

## Phase 1: CSS Layer Structure

**EARS requirements**: R1, R2, R3, R4, R5, R6, R14, R17, R20, R21, R31

### Why this phase exists

Establishes the six-file CSS structure and defines all Layer 1 primitives, including the `.card--dark` colour-scheme modifier and the `.ct-terminal` content type that together absorb `terminal_chrome.css`. Nothing is rendered yet, but the full vocabulary that every subsequent phase composes from is locked in. Getting this layer right before any HTML is written prevents structural rework across 25+ block entries.

### Locked decisions (non-negotiable)

- Six files, exact names: `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`. All placed directly in `design-system/upd/` — no subdirectory.
- `primitives.css` defines: `.card`, `.card--dark` (colour-scheme modifier), `.card-chrome`, `.card-body`, `.card-body.clamp` (with `.clamp-body` and `.clamp-toggle`), `.disclosure`, `.window-dots`, `.meta-bar`, `.callout` (`.callout--sunk`, `.callout--error`), `.ct-prose`, `.ct-code`, `.ct-terminal`.
- `compositions.css` includes the dark-card chrome and window-dots overrides (`.card--dark .card-chrome`, `.card--dark .window-dots`) using only Layer 0 token values.
- `compositions.css` uses only primitive classes and Layer 0 variables — no raw token values inside primitive rule blocks.
- No `[data-tool]` selector anywhere.
- No `:has(.term)` or `:has(.result-card)` rules anywhere.
- No legacy `.term` surface selector, `.term`-scoped override, or `.term`-referencing comment. The `.term-fg*` / `.term-bg*` ANSI palette classes in `terminal.css` are unaffected.
- Icon tint classes defined: `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task` (and any others needed for full tool coverage).
- Google Fonts `@import` in `tokens.css` only. No other external resource references.

### Flex zone (implementation choice allowed)

- Exact token values and property counts inside each primitive (follow the research doc as the guide, but small adjustments are fine).
- Whether `scaffold.css` includes turn-level layout or defers it to Phase 8.
- Ordering of rules within each file.
- Whether `compositions.css` in Phase 1 is a stub (role colours + icon tints + dark-card overrides only) with block-specific overrides deferred to their phases.
- The exact rule structure for `.card--dark` — could be a class, an attribute, or a `:where()` scoped block — as long as it pins `color-scheme: dark` and the surface/border/chrome tokens.

### End-to-end behaviour to implement

`design-system/upd/` is created with all six CSS files at the top level. `tokens.css` contains all design tokens from `colors_and_type.css` including the Google Fonts import. `primitives.css` contains all Layer 1 structural building blocks including `.card--dark` and `.ct-terminal`. `scaffold.css` defines the block wrapper and role structure. `compositions.css` defines per-role colour variables, all semantic icon tint classes, and the `.card--dark` chrome/dots overrides. `highlight.css` and `terminal.css` are carried forward from `internal/renderer/assets/` with only the explicit `.term` cleanup exception applied.

### Acceptance criteria

- [ ] `[structural]` `design-system/upd/` contains exactly: `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css` — no subdirectory, no other CSS files, no `terminal_chrome.css`.
- [ ] `[structural]` `highlight.css` and `terminal.css` differ from their counterparts in `internal/renderer/assets/` only where required to remove legacy `.term` surface selectors, `.term`-scoped overrides, or `.term`-referencing comments.
- [ ] `[structural]` No `[data-tool]` selector appears in any CSS file under `design-system/upd/`.
- [ ] `[structural]` No `:has(.term)` or `:has(.result-card)` rule appears in any CSS file under `design-system/upd/`.
- [ ] `[structural]` No legacy `.term` surface selector, `.term`-scoped override, or `.term`-referencing comment exists in any CSS file under `design-system/upd/`. (`.term-fg*` and `.term-bg*` ANSI classes remain allowed.)
- [ ] `[structural]` `.card--dark` rule sets `color-scheme: dark` and pins surface/border colour tokens to their dark values.
- [ ] `[structural]` `.ct-terminal` is defined as a content-type class on `.card-body` (peer of `.ct-code` and `.ct-prose`).
- [ ] `[structural]` `compositions.css` contains no raw token variable references matching `var(--(font|color|radius|shadow|leading|tracking)-)` outside the `.card--dark` overrides (which by intent compose Layer 0 tokens into a primitive variant).
- [ ] `[structural]` `primitives.css` contains no block-specific selectors (`.tool`, `.assistant`, `.user`, `.thinking`, etc.).
- [ ] `[structural]` All icon tint semantic classes (`icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task`) are defined in `compositions.css`.
- [ ] `[structural]` `tokens.css` contains the Google Fonts `@import` and no other external URL references.

### Verification

Run all structural grep checks from the quality gate — all must produce `PASS`. Diff `highlight.css` and `terminal.css` against their sources. No HTML file exists yet at this phase — no Dollop publish required.

### Replan triggers

- A required primitive cannot be expressed within the layer boundary rules (e.g. a block-specific override genuinely belongs in `primitives.css`).
- Research doc primitives require token values not present in `colors_and_type.css`.
- `.card--dark` cannot be expressed without re-specifying raw token values inside `compositions.css` overrides in a way that violates the layer-boundary rule. (If so, adjust the rule to permit Layer 0 token use inside `.card--dark .*` overrides — they are the dark-variant composition of primitives, not block-specific.)

---

## Phase 2: components.html - Five Family Exemplars

**EARS requirements**: R7, R8, R9, R10, R11, R12, R13, R15, R16, R17, R18, R19, R22, R23, R26, R27, R30

**Carry-forward**: Re-run structural CSS checks from Phase 1. All must pass before starting.

### Why this phase exists

Establishes one canonical exemplar per structural family — plus both light and dark colour-scheme variants of the card family — before any specialization work begins. This is the validation gate for the primitive layer: every primitive gets exercised, the structural clamp bugs (in both light and dark forms) are confirmed fixed, the `.card--dark` modifier is confirmed to work end-to-end with the verbatim `terminal.css` palette, and dark mode is verified. If any exemplar is structurally wrong, it surfaces here rather than after 25 block entries have been built on a faulty foundation.

### Locked decisions (non-negotiable)

- `components.html` contains exactly six exemplar entries at the start of this phase (one per family, plus a colour-scheme variant of the card family), in this order:
  1. **Card (light)** — `article.block` → `div.card` + `.card-chrome` + clamped `.ct-code` body. Canonical light card skeleton.
  2. **Card (dark)** — `article.block` → `div.card.card--dark` + `.card-chrome` + clamped `.ct-terminal` body containing `<pre>` with `.term-fg*` spans. Canonical dark card; identical structure to the light variant, only colour scheme differs.
  3. **Conversation block** — `article.block.conversation.<role>` as card surface + `.role` + clamped `.ct-prose` body. No inner `.card` div.
  4. **Disclosure** — `details.card.disclosure` + `summary.card-chrome` + direct `.ct-prose` body. No clamp.
  5. **Callout** — `div.callout.callout--error` flat panel. No card, no chrome.
  6. **Meta-bar** — `div.meta-bar` strip. Minimal structure.
- Each entry shows both the rendered preview and the HTML source (R27).
- Exemplar-before-specialisation order is established here and must be maintained throughout subsequent phases (R26).
- Clamp is on `.card-body` only — never wraps `.card` from outside — for both light and dark cards (R9, R10, R11).
- Disclosure exemplar has no clamp in the body (R12).
- Toggle button present in DOM for clamped exemplars; JS adds `.is-fit` / `.is-open` (R13). JS uses `btn.closest(".card-body.clamp")`.
- Card (light) exemplar: first `.card-body` with no preceding chrome omits top border (R30).

### Flex zone (implementation choice allowed)

- Exact prose / code / terminal content used in exemplar entries (placeholder text is fine).
- Whether the HTML source is shown as a `<pre>` block below the rendered component or in a split-pane layout.
- Exact JS implementation for clamp toggle and `.is-fit` detection, as long as the selector is `btn.closest(".card-body.clamp")`.
- Page layout of `components.html` itself (header, section headings, nav) — not constrained.

### Open questions / risk burn-down

- Does the `.card--dark` modifier, combined with the verbatim `terminal.css`'s `light-dark()` palette, produce visually correct ANSI output in both light and dark page modes? Verify by including ANSI-coloured content in the dark exemplar and toggling page theme.
- Does the dark-card chrome (`.card--dark .card-chrome`) sit visually flush against the dark surface without an unwanted border? Inspect at exemplar level.
- Does the clamp JS correctly detect `.is-fit` for short content? Add a short-content variant alongside the clamped exemplar to exercise both states.

### End-to-end behaviour to implement

`design-system/upd/components.html` is created, referencing all six CSS files by relative URL (e.g. `<link href="tokens.css">`). Published via `dollop create --days 7 design-system/upd` and viewed at the resulting `components.html` URL, it shows six labelled exemplar entries. The card (light) and card (dark) are visually distinct (different surface, chrome, dot colours) but structurally identical. Dark mode toggle in devtools correctly inverts page surface, text, and borders; the card (dark) exemplar remains darker than the surrounding dark page surface. All five families are visually identifiable. Clamp toggle operates correctly on both light and dark cards. Disclosure toggle operates correctly with no secondary clamp inside.

### Acceptance criteria

- [ ] `[observable]` `components.html`, published via Dollop and recorded in `.wiki-sync/design-system-v2.progress-1.md`, displays all six exemplar entries with no console errors.
- [ ] `[observable]` In dark mode (devtools), all surfaces invert correctly; the card (dark) exemplar remains visually distinct from the surrounding dark page background (R18, R19).
- [ ] `[observable]` ANSI content inside the card (dark) exemplar renders with the expected dark-mode `.term-fg*` colours in **both** page modes (light and dark) — the `.card--dark` modifier supplies `color-scheme: dark` to the terminal palette.
- [ ] `[observable]` Clicking the clamp toggle on the card (light) exemplar expands the body; a short-content variant shows no toggle button (R13).
- [ ] `[observable]` Clicking the clamp toggle on the card (dark) exemplar expands the body; `.card-chrome` remains fully visible at all times, unaffected by the gradient mask or `max-height` (R10).
- [ ] `[observable]` Opening the disclosure exemplar reveals the prose body; no secondary toggle appears (R12).
- [ ] `[structural]` In both card exemplars, `.card-body.clamp` does not wrap `.card-chrome` — chrome always precedes the clamped body as a sibling (R9, R10, R11).
- [ ] `[structural]` The card (light) exemplar with no preceding chrome has no `border-top` on its first `.card-body` (R30).
- [ ] `[structural]` Each exemplar entry contains an HTML source block showing the exact markup (R27).
- [ ] `[structural]` Card (dark) exemplar uses `.card.card--dark` + `.ct-terminal`; card (light) exemplar uses `.card` + `.ct-code` (R15, R16, R17).
- [ ] `[structural]` Conversation exemplar uses `.ct-prose` and has no inner `.card` div.
- [ ] `[structural]` No `.term` surface selector and no `terminal_chrome` reference appears in `components.html`.

### Verification

Publish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Record the returned base URL and the concrete `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. Open that URL. Toggle dark mode in devtools. Expand/collapse each clamped block and each disclosure. Inspect DOM to confirm clamp structure (chrome sibling of `.card-body.clamp`, not parent, in both card variants). Run all structural CSS checks.

### Regression watchpoints

- Phase 1 CSS layer boundaries — adding JS or inline styles to `components.html` must not introduce external resource references.
- `.card--dark` modifier behaviour — verify by inspecting `getComputedStyle(...).colorScheme` on the dark card; it must be `"dark"`.

### Replan triggers

- Any family exemplar requires a CSS primitive not defined in Phase 1 (add to primitives before proceeding).
- Dark mode contrast for `.card--dark` is insufficient — token adjustments needed before specializations begin.
- The verbatim `terminal.css` palette does not resolve correctly inside `.card--dark` in light page mode — would indicate `color-scheme: dark` is not propagating to the ANSI spans.

---

## Phase 3: Card Family Specializations (Light)

**EARS requirements**: R20, R21, R25, R26, R27 (light-card members)

**Carry-forward**: Before starting, re-verify Phase 2 acceptance criteria in full — all six exemplars must render correctly and dark mode must pass. Fix any regressions before proceeding.

### Why this phase exists

The light card family is the largest member group and exercises the widest range of `.card-body` content variants (chroma, prose, custom structured, `<img>`). Completing it first confirms that `compositions.css` icon tints work across all tool types and that the structural fix to the non-terminal `result-card` clamp bug holds across every tool path that produces a non-terminal result.

### Locked decisions (non-negotiable)

- All light card-family specializations appear after the card (light) exemplar in `components.html`, in a logical grouping (e.g. by tool category).
- Light members (per PRD): `toolCall`, `toolBody` (all variants), non-terminal `toolResult` (the `.result-card` path), `userBashInput`, `image`, `taskNotification`, `sessionResult`.
- Non-terminal `toolResult` uses standard `.card` + `.ct-code` (chroma) or `.ct-prose` (markdown) per tool. The clamp, when used, is on `.card-body`; `.card-chrome` always sits outside the clamped region (R11).
- Each tool icon uses its semantic class — no `[data-tool]` attributes on any element (R20, R21).
- toolBody variants: default chroma; WebSearch/Fetch direct custom; TodoWrite direct custom; AskUser direct custom; Task direct + clamp (custom + prose); Plan clamp prose; MCP clamp chroma.
- `sessionResult` uses the `.card` surface with no chrome and a direct custom body.

### Flex zone (implementation choice allowed)

- Exact placeholder content per block entry.
- Whether toolBody variants are shown as sub-entries under their toolCall or as standalone entries.
- Order of tool entries within the card family section.
- Exact icon glyphs/SVGs used for tool icons (structural class matters; visual icon is deferred to production adoption).

### End-to-end behaviour to implement

All light card-family block types are added to `components.html` after the card (light) exemplar: toolCall (multiple tool variants with correct icon classes), toolBody variants, non-terminal toolResult (chroma / prose), userBashInput (chroma), image (chrome + direct `<img>` body), taskNotification (chrome + prose body), sessionResult (no chrome + custom body).

### Acceptance criteria

- [ ] `[observable]` All light card-family entries render at the recorded Dollop `components.html` URL without visual breakage.
- [ ] `[observable]` Non-terminal `toolResult` clamp expands cleanly; `.card-chrome` is visible at all times, never masked by the gradient (R11).
- [ ] `[structural]` No `[data-tool]` attribute appears on any element in `components.html` (R21).
- [ ] `[structural]` Each tool icon uses a semantic class from: `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task` (R20).
- [ ] `[structural]` All light card-family entries appear after the card (light) exemplar (R26).
- [ ] `[structural]` Each entry includes an HTML source block (R27).
- [ ] `[structural]` `sessionResult` uses `.card` with no chrome; no other surface class is hand-rolled (R7).

### Verification

Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Update the base URL and `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. View that URL and scroll the card family section. Toggle dark mode. Grep for `[data-tool]` in `components.html` — must produce no output. Cross-reference entries against light-card rows in the block inventory table in the research doc.

### Regression watchpoints

- Phase 2 exemplars — new entries must not displace or reorder the exemplars.
- The non-terminal `result-card` clamp fix (R11) — verify by expanding every clamped light card-family entry; chrome stays visible.

### Replan triggers

- A tool's body type cannot be expressed with existing content-type classes (new `.ct-*` class needed — add to primitives and replan).
- Custom structured body types (TodoWrite, AskUser, WebSearch) require primitives not yet defined.

---

## Phase 4: Card Family Specializations (Dark)

**EARS requirements**: R9, R10, R17, R19, R25, R26, R27 (dark-card members)

**Carry-forward**: Smoke-check light card family entries still render correctly before starting.

### Why this phase exists

The dark card members (bash `toolResult`, `userBashResult`) are the system's two terminal-shell blocks and the only consumers of `.card--dark` + `.ct-terminal`. They exhibit two of the three known structural clamp bugs in the current system; completing them confirms both bugs are fixed and that the `.card--dark` modifier works end-to-end with the verbatim `terminal.css` ANSI palette across multiple representative block instances.

### Locked decisions (non-negotiable)

- Dark members (per PRD): terminal-shell `toolResult` (the bash path) and `userBashResult`.
- Both use `article.block.<role>` → `div.card.card--dark` → `div.card-chrome` (with `.window-dots` and label) + `div.card-body.clamp.ct-terminal` (containing `.clamp-body > pre` + `.clamp-toggle`).
- `.card-chrome` is **always** a sibling of `.card-body.clamp`, never inside it (R9, R10).
- Terminal output uses `.ct-terminal` and lives inside `.card--dark` so that `terminal.css`'s `light-dark()` palette resolves dark (R17).
- Specializations appear after the card (dark) exemplar (R26).

### Flex zone (implementation choice allowed)

- Exact ANSI output used as placeholder content.
- Whether the two entries are presented together or with intervening commentary.
- Whether short-content variants are shown alongside long-content ones.

### End-to-end behaviour to implement

The bash-path `toolResult` and `userBashResult` entries are added to `components.html` after the card (dark) exemplar. Both use `.card.card--dark` with the standard card structure; both keep `.card-chrome` outside the clamped region.

### Acceptance criteria

- [ ] `[observable]` Both dark-card entries render at the recorded Dollop `components.html` URL with the dark surface; `.card-chrome` is fully visible in both collapsed and expanded states (R10).
- [ ] `[observable]` In both light and dark page modes (devtools), the ANSI spans inside the `.ct-terminal` body resolve to their dark-palette colours — `.card--dark` propagates `color-scheme: dark` to the verbatim `terminal.css` palette.
- [ ] `[observable]` In dark mode (devtools), the dark card remains visually distinct from the surrounding dark page (R19).
- [ ] `[structural]` In every dark-card entry, `.card-body.clamp` is a sibling of `.card-chrome` inside `.card.card--dark`, never containing `.card-chrome` (R9, R10).
- [ ] `[structural]` Every dark-card entry uses `.ct-terminal` on its `.card-body` (R17).
- [ ] `[structural]` No `.term` surface selector and no `terminal_chrome` reference in any dark-card entry.
- [ ] `[structural]` All dark-card entries appear after the card (dark) exemplar (R26).
- [ ] `[structural]` Each entry includes an HTML source block (R27).

### Verification

Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Update the base URL and `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. View that URL. Expand and collapse each dark-card entry; `.card-chrome` must remain visible throughout. Toggle dark mode and inspect ANSI span colours. Inspect DOM: `.card-body.clamp` is always a sibling of `.card-chrome` inside `.card.card--dark`. Grep `components.html` for `\.term[^-]` and `terminal_chrome` — both must return zero matches.

### Regression watchpoints

- Phase 3 light card-family entries — adding dark entries must not affect light card rendering.
- The clamp JS selector — must work uniformly across light and dark cards.

### Replan triggers

- ANSI spans inside `.ct-terminal` resolve to light-palette colours in light page mode — indicates `.card--dark` is not establishing `color-scheme: dark` correctly.
- The dark card chrome cannot be visually flush with the dark surface using only Layer 0 tokens — may need a new token.

---

## Phase 5: Conversation Family Specializations

**EARS requirements**: R25, R26, R27 (conversation family rows)

**Carry-forward**: Smoke-check dark card family entries still render correctly before starting.

### Why this phase exists

Conversation blocks use a distinct structural pattern (block-as-card, no inner `.card` div) that diverges from the card family. Completing this family confirms that the conversation primitives in `scaffold.css` are correct and that the role-border composition works independently of the card surface.

### Locked decisions (non-negotiable)

- `article.block.conversation.<role>` is both block wrapper and card surface — no inner `.card` div.
- Family members (per PRD): `userText`, `assistantText`. One is the Phase 2 exemplar; the other is the Phase 5 specialisation.
- The non-exemplar member appears after the exemplar (R26).
- `.role` div is an in-card header, not an above-card chrome.
- **`localCommand` is not a conversation member** — it is retired and does not appear in the new system at all (R24).

### Flex zone (implementation choice allowed)

- Which of `userText` / `assistantText` is the exemplar and which is the specialisation.
- Placeholder content.

### End-to-end behaviour to implement

The non-exemplar conversation member is added to `components.html` after the conversation exemplar, with a visually distinct role colour.

### Acceptance criteria

- [ ] `[observable]` The conversation specialisation renders at the recorded Dollop `components.html` URL with a visually distinct role colour from the exemplar.
- [ ] `[structural]` No inner `.card` div in any conversation entry — `article.block.conversation` is the card surface.
- [ ] `[structural]` No `localCommand` entry appears anywhere in `components.html` (R24).
- [ ] `[structural]` The conversation specialisation appears after the conversation exemplar (R26).
- [ ] `[structural]` The entry includes an HTML source block (R27).

### Verification

Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Update the base URL and `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. View that URL and inspect the conversation section. Verify DOM: no `.card` child inside `.block.conversation`. Grep `components.html` for `localCommand` and `local-command` — both must return zero matches. Cross-reference against conversation-family rows in the block inventory.

### Replan triggers

- The two conversation members cannot be visually distinguished using role-colour primitives alone.

---

## Phase 6: Disclosure Family Specializations

**EARS requirements**: R12, R24, R25, R26, R27 (disclosure family rows)

**Carry-forward**: Smoke-check conversation family entries still render correctly before starting.

### Why this phase exists

Disclosure is the family where the clamp/disclosure orthogonality requirement (R12) must be consistently enforced across all members. It is also where the retired `localCommandBlock` resurfaces as `slashMerged` — the slash-command path's sole representative in the new system.

### Locked decisions (non-negotiable)

- Family members (per PRD): `thinking` (Phase 2 exemplar), `compactionSummary`, `rawBlock`, `slashMerged`.
- No disclosure entry uses `.clamp` on its `.card-body` (R12).
- No disclosure composition adds its own chevron span. The chevron is supplied by the `.disclosure > summary::after` primitive and rotates on `[open]`. The v1 `thinking-chevron`, `cs-chevron`, `ub-chevron`, and `sm-chevron` spans are retired.
- `thinking` specialisation: violet (`--role-thinking-*`) tinting on `.card`, `.card-chrome`, and `.ct-prose` body; the in-summary peek text (the previously-named `thinking-peek`) is part of this composition and lives inside the `summary.card-chrome` as a non-chevron child.
- Specializations appear after the disclosure exemplar (R26).
- `rawBlock` uses `.ct-code` body (chroma content, shown when details open).
- `slashMerged` uses a custom body inside the disclosure — it is the sole model for slash commands in the new system (R24).

### Flex zone (implementation choice allowed)

- Placeholder content.
- Whether `compactionSummary` shows summary text inline or as a block inside the body.
- The exact custom structure for `slashMerged`'s body, as long as it stays inside the disclosure shell.

### End-to-end behaviour to implement

`compactionSummary` (disclosure + prose body), `rawBlock` (disclosure + chroma body), and `slashMerged` (disclosure + custom body) are added to `components.html` after the thinking exemplar.

### Acceptance criteria

- [ ] `[structural]` No `.card-body.clamp` appears inside any disclosure entry (R12).
- [ ] `[observable]` `compactionSummary`, `rawBlock`, and `slashMerged` open/close correctly as `<details>` elements at the recorded Dollop `components.html` URL.
- [ ] `[structural]` All disclosure entries appear after the disclosure exemplar (R26).
- [ ] `[structural]` `slashMerged` is the sole slash-command representative; no other slash-command block type appears anywhere in `components.html` (R24).
- [ ] `[structural]` Each entry includes an HTML source block (R27).

### Verification

Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Update the base URL and `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. View that URL. Open/close each disclosure entry. Inspect DOM — no `.clamp` class inside any `<details>`. Cross-reference against disclosure-family rows in the block inventory.

### Replan triggers

- Any disclosure body type requires a content-type class not already defined.
- `slashMerged`'s custom body cannot fit inside the disclosure shell without breaking the no-clamp constraint.

---

## Phase 7: Callout + Meta-bar Family Specializations + SKILL.md Rewrite

**EARS requirements**: R25 (completes all rows), R26, R27 (callout and meta-bar family rows)

**Carry-forward**: Smoke-check disclosure family entries still render correctly before starting.

### Why this phase exists

Completes `components.html`. Callouts (flat non-elevated panels) and meta-bars (thin ruled strips) are both small families that share the property of being non-card surfaces; combining them in one phase keeps the phase count tight without compromising clarity. Closes R25 — all block types in the inventory are present. Once `components.html` is verified complete, `design-system/SKILL.md` is rewritten from it as the source of truth.

### Locked decisions (non-negotiable)

- Callout family members (per PRD): `redactedThinking`, `error` (one of which is the Phase 2 exemplar), `apiError`, `system (cmd_output)`.
- No callout entry uses `.card` — flat surface only.
- `redactedThinking` uses `.callout--sunk`; `apiError` uses `.callout--error` (or equivalent modifier).
- Meta-bar family members (per PRD): `hookInjection` (Phase 2 exemplar), `requestInterrupted`, `teammateMessage`, `systemXML`, `system (meta)`, `compactionBoundary`.
- All meta-bar entries are thin strips — not content containers.
- `teammateMessage` and `systemXML` use clamp (prose and chroma bodies respectively) within the meta-bar structure.
- All specializations appear after their respective exemplars (R26).
- After this phase, `components.html` contains an entry for every block type in the research doc inventory table (R25).
- **`localCommand` does not appear anywhere in `components.html`** (R24).

### Flex zone (implementation choice allowed)

- Exact visual treatment for the meta-bar strip (border-top/bottom, background tint).
- Whether `system (meta)` uses a `<pre>` inline or a custom structure.
- Whether `compactionBoundary` is shown as a standalone entry or annotated as a rule between two other entries.
- Whether additional callout modifiers beyond `--sunk` and `--error` are needed for `system (cmd_output)`.
- Order in which callout and meta-bar sections appear within the phase.

### End-to-end behaviour to implement

All remaining callout members (`redactedThinking`, `apiError`, `system (cmd_output)`) and all remaining meta-bar members (`requestInterrupted`, `teammateMessage`, `systemXML`, `system (meta)`, `compactionBoundary`) are added to `components.html` after their respective exemplars. `components.html` is now complete.

### Acceptance criteria

- [ ] `[structural]` Cross-referencing `components.html` against the block inventory table in the research doc finds no missing block types (R25).
- [ ] `[observable]` Callout entries render with visually distinct treatments — sunk vs error vs default — all distinguishable from one another.
- [ ] `[observable]` `teammateMessage` clamp toggle operates correctly within the meta-bar structure at the recorded Dollop `components.html` URL.
- [ ] `[structural]` No `.card` element inside any callout entry.
- [ ] `[structural]` All callout entries appear after the callout exemplar; all meta-bar entries appear after the `hookInjection` exemplar (R26).
- [ ] `[structural]` Each entry includes an HTML source block (R27).
- [ ] `[structural]` No `localCommand` / `local-command` / `localCommandBlock` reference anywhere in `components.html` (R24).

### Verification

Side-by-side: block inventory table from research doc vs `components.html` entries. Every row in the inventory must have a matching entry (with `localCommand` explicitly absent). Run all structural CSS checks. Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`, update the base URL and `components.html` URL in `.wiki-sync/design-system-v2.progress-1.md`, and do a full scroll of that published page with no visual breaks.

### Regression watchpoints

- The full `components.html` is now large — verify no CSS selector specificity conflicts have accumulated across all seven phases.

### Additional deliverable: SKILL.md rewrite

Once `components.html` is verified complete and correct, rewrite `design-system/SKILL.md`:

- **Carry forward**: design principles, token listing, don'ts.
- **Replace entirely**: the component vocabulary section — all v1 class names, `[data-tool]` attribute references, `.term` surface references, and old clamp structure (`div.clamp > div.clamp-body` wrapping a card from outside) are replaced with v2 equivalents drawn directly from `components.html`.
- **Source of truth**: derive class names, HTML skeletons, and structural descriptions from `components.html` entries, not from memory or the v1 SKILL.md.
- **Dark cards**: SKILL.md must explicitly document that terminal output composes as `.card.card--dark` + `.ct-terminal`; that `.card--dark` is a colour-scheme-pinning modifier (not a structural variant); and that no `.term` surface selector or `terminal_chrome.css` file exists.

The updated SKILL.md must not reference any v1-only class (`.tool-card`, `.term` as a surface, `.slash-card`, `.clamp` as a standalone surface wrapper, `localCommand`, etc.) or any `[data-tool]` pattern.

### Replan triggers

- A block type in the inventory has no clear family assignment.
- `teammateMessage` clamp cannot be expressed within the meta-bar structure without card primitives — may need reclassification.
- A callout variant requires structure (chrome bar, body sections) that the flat callout model cannot support — may need reclassification.

---

## Phase 8: transcript.html

**EARS requirements**: R28, R29

**Carry-forward**: Full `components.html` must be complete, visually verified at a recorded Dollop URL in `.wiki-sync/design-system-v2.progress-1.md`, and `SKILL.md` rewritten, before starting. Re-run all structural checks. Do not start `transcript.html` work until the catalogue is visually correct and nailed down.

### Why this phase exists

Delivers the second HTML artifact: a complete, realistic session render that exercises every family end-to-end and proves the system works at page scale, not just at component scale. The page layout reproduction (R29) validates that the system integrates correctly with the existing rail/session-header/footer structure.

### Locked decisions (non-negotiable)

- `transcript.html` reproduces the rail, session header, turn grouping, and footer from `design-system/preview/render.html` with visually identical appearance.
- JS clamp selector updated to `btn.closest(".card-body.clamp")` — the old `btn.closest(".clamp")` is not used.
- Session contains at least one representative of every structural family and every block type in the inventory (R28). Both light and dark card variants are exercised.
- CSS delivered via `<link>` to files in the same directory (e.g. `<link href="tokens.css">`) — same as `components.html`, not inlined. This file is a design reference, not a production artifact.

### Flex zone (implementation choice allowed)

- Exact session content (can be representative/synthetic — real-looking but not a real session).
- Turn count and order.
- Whether the rail is populated with real-looking session metadata or placeholder text.

### Open questions / risk burn-down

- Does the existing `render.html` JS (keyboard nav, rail interaction, clamp handler) transfer cleanly? Inspect `render.html` JS before starting — identify all `.clamp` references and update to `.card-body.clamp`.

### End-to-end behaviour to implement

`design-system/upd/transcript.html` is created, referencing all six CSS files by relative URL. Published via `dollop create --days 7 design-system/upd` and viewed at the resulting `transcript.html` URL, it shows a multi-turn session with: human turns (conversation), assistant turns with tool calls (light card family, multiple tool variants), at least one bash result (dark card), at least one thinking block (disclosure), at least one error or callout, at least one meta-bar strip. The page chrome — rail, session header, footer — is visually identical to `render.html`. Clamp and disclosure toggles operate correctly throughout, in both light and dark cards.

### Acceptance criteria

- [ ] `[observable]` `transcript.html`, published via Dollop and recorded in `.wiki-sync/design-system-v2.progress-1.md`, renders a full session with no console errors.
- [ ] `[observable]` Page layout — rail, session header, turn grouping, footer — is visually identical to `design-system/preview/render.html` when viewed side-by-side.
- [ ] `[observable]` In dark mode (devtools), all surfaces invert correctly; dark cards remain distinct (R18, R19).
- [ ] `[observable]` Clamp toggles operate on all clamped blocks (light and dark cards); short-content blocks show no toggle.
- [ ] `[observable]` Disclosure toggles operate on all disclosure blocks.
- [ ] `[observable]` Expanding dark-card clamps and non-terminal `result-card` clamps leaves `.card-chrome` fully visible at all times.
- [ ] `[structural]` `transcript.html` contains at least one representative of each structural family (R28), including both light and dark card variants.
- [ ] `[structural]` JS clamp handler uses `btn.closest(".card-body.clamp")` — grep for `.closest(".clamp")` produces no output.
- [ ] `[structural]` No `[data-tool]` attribute in `transcript.html`.
- [ ] `[structural]` No `:has(.term)` or `:has(.result-card)` rule introduced in any inline `<style>` block.
- [ ] `[structural]` No `.term` surface selector and no `terminal_chrome` reference in `transcript.html`.
- [ ] `[structural]` No `localCommand` reference in `transcript.html` (R24).

### Verification

Republish `design-system/upd/` via `dollop create --days 7 design-system/upd`. Update the base URL and `transcript.html` URL in `.wiki-sync/design-system-v2.progress-1.md`. Open that URL. Open `render.html` locally for side-by-side layout comparison. Toggle dark mode. Exercise all interactive elements (clamp on both light and dark cards, disclosure). Grep for `[data-tool]`, `.closest(".clamp")`, `:has(.term)`, `:has(.result-card)`, `terminal_chrome`, and `localCommand` in `transcript.html` — all must be empty. Cross-reference session content against family checklist.

### Regression watchpoints

- `components.html` — `transcript.html` shares the same CSS; any additions made to `components.html` stylesheet scope must not break `transcript.html`.

### Replan triggers

- Page layout from `render.html` uses CSS that conflicts with the new component CSS — scoping or specificity adjustments needed.
- JS clamp adaptation reveals that the `.card-body.clamp` structure is incompatible with existing toggle logic.

---

## Requirements coverage matrix

| Requirement ID | Phase(s) | Notes |
|---|---|---|
| R1 | 1 | Four authored CSS files (tokens, primitives, scaffold, compositions) |
| R2 | 1 | `tokens.css` sole source of truth for design tokens |
| R3 | 1 | `primitives.css` defines all named Layer 1 building blocks including `.card--dark` and `.ct-terminal` |
| R4 | 1 | `scaffold.css` defines `article.block`, `.role`, turn layout |
| R5 | 1 | `compositions.css` defines role colours, icon tints, `.card--dark` overrides |
| R6 | 1 | `highlight.css` and `terminal.css` carried forward with the explicit legacy `.term` cleanup exception; `terminal_chrome.css` deleted |
| R7 | 2, 3, 4 | `.card` is sole elevated surface (light and dark via `.card--dark`) |
| R8 | 2 | `.card-chrome` carries eyebrow voice; dark override in compositions.css |
| R9 | 2, 3, 4 | Clamp on `.card-body` only — never wraps card |
| R10 | 2, 4 | Dark-card clamp keeps `.card-chrome` outside clamped region |
| R11 | 2, 3 | Non-terminal clamp keeps `.card-chrome` outside clamped region |
| R12 | 2, 6 | No clamp inside disclosure |
| R13 | 2 | `.is-fit` hides toggle in DOM |
| R14 | 1 | No `:has(.term)` or `:has(.result-card)` rules |
| R15 | 2, 3-7 | `.ct-prose` used in all prose blocks |
| R16 | 2, 3 | `.ct-code` used in all chroma blocks |
| R17 | 1, 2, 4 | `.ct-terminal` is content type; lives inside `.card--dark`; no `.term` surface |
| R18 | 2, 8 | Dark mode token overrides |
| R19 | 2, 4, 8 | `.card.card--dark` distinct from dark page surface |
| R20 | 1, 3 | Semantic icon classes defined (Ph 1); used in HTML (Ph 3) |
| R21 | 1, 3-7 | No `[data-tool]` — enforced in CSS (Ph 1) and HTML (Ph 3-7) |
| R22 | 2 | Exactly five families defined with distinct skeletons |
| R23 | 2-7 | Every block in exactly one family |
| R24 | 5, 6, 7, 8 | `localCommandBlock` retired; slashMerged is sole slash representative |
| R25 | 3-7 | All inventory rows present; completed in Ph 7 |
| R26 | 2-7 | Exemplar-before-specialisation order established in Ph 2, maintained throughout |
| R27 | 2-7 | HTML source shown per entry — established in Ph 2, maintained throughout |
| R28 | 8 | `transcript.html` exercises every family + at least one rep of each block type |
| R29 | 8 | `transcript.html` page layout reproduces `render.html` |
| R30 | 2 | No top border on first `.card-body` when no preceding chrome |
| R31 | 1 | Google Fonts only external resource — enforced in CSS; maintained in HTML |
| SKILL.md | 7 | Rewritten from `components.html` after it is complete; v1 vocabulary fully replaced |
