# Plan: Design System v2 - Structured CSS Architecture

> Source PRD: `.wiki-sync/design-system-v2.prd.md`
> Research: `.wiki-sync/css-architecture.research.rnd.md`

## Architectural decisions

Durable decisions that apply across all phases:

- **Output location**: `design-system/upd/` — entirely separate from `design-system/`. No files in the parent directory are modified.
- **CSS files**: exactly six — `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`. No others.
- **Flat directory — no `styles/` subdirectory**: all CSS files sit alongside the HTML files directly in `design-system/upd/`. This allows the full set to be published as a flat multi-file gist and referenced by simple relative URL (`<link href="tokens.css">`) from the HTML files.
- **Visual verification via gist**: the environment is headless. After each phase that produces or updates an HTML file, publish the HTML + all CSS files as a public gist with `gh gist create --public` and view the result at the gisthost preview URL.
- **Layer boundary enforced by file**: `primitives.css` contains no block-specific selectors; `compositions.css` contains no raw token re-declarations (uses only primitive classes and Layer 0 variables).
- **tokens.css is a copy**, not a symlink. Self-contained; does not reference `design-system/`.
- **highlight.css and terminal.css are copied verbatim** from `internal/renderer/assets/`. Not modified.
- **Clamp is a modifier on `.card-body`**: `div.card-body.clamp > div.clamp-body + button.clamp-toggle`. Never wraps `.card` from outside.
- **Disclosure and clamp are orthogonal**: never applied to the same content.
- **`card--dark`** is a structural variant, not a colour-only override. It sets background, colour-scheme, and overrides chrome colours. Only used for terminal output (bash tool result, userBashResult).
- **toolResult**: bash result → `.card.card--dark` + `.ct-terminal`; all other tool results → standard `.card` + `.ct-code` or `.ct-prose` depending on tool.
- **Semantic icon classes** replace `[data-tool]` attribute selectors. Tools sharing a tint share a class (e.g. `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task`).
- **`components.html` is the authority**: its HTML structure defines what the production renderer must emit when this system is adopted. Each entry shows rendered output and HTML source.
- **`transcript.html` page structure is frozen**: rail, session header, turn grouping, and footer carry forward from `design-system/preview/render.html`. JS clamp selector updated to `btn.closest(".card-body.clamp")`.
- **`design-system/SKILL.md` must not be updated until `components.html` is complete** (end of Phase 7). The SKILL.md rewrite is derived from `components.html` as the source of truth — it must not be written speculatively. The v1 vocabulary in the current SKILL.md (old class names, `[data-tool]` references, wrong clamp structure) remains in place until then.
- **Google Fonts `@import`** in `tokens.css` is the sole permitted external resource.

## P0 baseline and standard quality gate

This is a static design system. There is no build pipeline or test suite. Verification is structural (grep) and visual (gist + gisthost).

**Structural checks** (run before Phase 1 and before each phase completion):

```sh
# No data-tool attribute selectors in any stylesheet
grep -r '\[data-tool' design-system/upd/ --include='*.css' && echo FAIL || echo PASS

# No raw token re-declarations in compositions.css
# (no var(--color-*), var(--font-*), var(--radius-*) etc. — only via primitives)
grep -E 'var\(--(font|color|radius|shadow|leading|tracking)-' design-system/upd/compositions.css && echo FAIL || echo PASS

# No block-specific selectors in primitives.css
# (no .tool, .assistant, .user, .thinking, .hook etc.)
grep -E '\.(tool|assistant|user|thinking|hook|bash|image|task|error|raw|redacted|compaction|api|system|local|teammate)' design-system/upd/primitives.css && echo FAIL || echo PASS
```

**P0 baseline** (run before Phase 1):
- [ ] `design-system/colors_and_type.css` exists and is readable — source for `tokens.css`
- [ ] `internal/renderer/assets/highlight.css` exists and is readable — copied verbatim
- [ ] `internal/renderer/assets/terminal.css` exists and is readable — copied verbatim
- [ ] `design-system/preview/render.html` exists — page layout reference for `transcript.html`

**Visual verification** (headless — publish as gist, view via gisthost):
```sh
# From repo root — publish HTML file(s) + all CSS as a public multi-file gist
gh gist create --public design-system/upd/components.html design-system/upd/*.css
# Output includes a gist URL; view at:
# https://gisthost.github.io/?{gistID}/components.html
```
Dark mode: enable `prefers-color-scheme: dark` via browser devtools on the gisthost page.

Re-run structural checks before marking each phase complete.

---

## Phase 1: CSS Layer Structure

**EARS requirements**: R1, R2, R3, R4, R5, R6, R18, R19, R28

### Why this phase exists

Establishes the six-file CSS structure and defines all Layer 1 primitives. Nothing is rendered yet, but the full vocabulary that every subsequent phase composes from is locked in. Getting this layer right before any HTML is written prevents structural rework across 25+ block entries.

### Locked decisions (non-negotiable)

- Six files, exact names: `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css`. All placed directly in `design-system/upd/` — no subdirectory.
- `primitives.css` defines: `.card`, `.card--dark`, `.card-chrome`, `.card-body`, `.card-body.clamp` (with `.clamp-body` and `.clamp-toggle`), `.disclosure`, `.window-dots`, `.callout` (`.callout--sunk`, `.callout--error`), `.ct-prose`, `.ct-code`, `.ct-terminal`.
- `compositions.css` uses only primitive classes and Layer 0 variables - no raw token values.
- No `[data-tool]` selector anywhere.
- Icon tint classes defined: `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task` (and any others needed for full tool coverage).
- Google Fonts `@import` in `tokens.css` only. No other external resource references.

### Flex zone (implementation choice allowed)

- Exact token values and property counts inside each primitive (follow the research doc as the guide, but small adjustments are fine).
- Whether `scaffold.css` includes turn-level layout or defers it to Phase 8.
- Ordering of rules within each file.
- Whether `compositions.css` in Phase 1 is a stub (role colours + icon tints only) with block-specific overrides deferred to their phases.

### End-to-end behaviour to implement

`design-system/upd/` is created with all six CSS files at the top level. `tokens.css` contains all design tokens from `colors_and_type.css` including the Google Fonts import. `primitives.css` contains all Layer 1 structural building blocks. `scaffold.css` defines the block wrapper and role structure. `compositions.css` defines per-role colour variables and all semantic icon tint classes. `highlight.css` and `terminal.css` are byte-for-byte copies from `internal/renderer/assets/`.

### Acceptance criteria

- [ ] `[structural]` `design-system/upd/` contains exactly: `tokens.css`, `primitives.css`, `scaffold.css`, `compositions.css`, `highlight.css`, `terminal.css` — no subdirectory, no other CSS files.
- [ ] `[structural]` `highlight.css` and `terminal.css` are identical to their counterparts in `internal/renderer/assets/` (diff produces no output).
- [ ] `[structural]` No `[data-tool]` selector appears in any CSS file under `design-system/upd/`.
- [ ] `[structural]` `compositions.css` contains no raw token variable references matching `var(--(font|color|radius|shadow|leading|tracking)-)`.
- [ ] `[structural]` `primitives.css` contains no block-specific selectors (`.tool`, `.assistant`, `.user`, `.thinking`, etc.).
- [ ] `[structural]` All icon tint semantic classes (`icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task`) are defined in `compositions.css`.
- [ ] `[structural]` `tokens.css` contains the Google Fonts `@import` and no other external URL references.

### Verification

Run the three structural grep checks from the quality gate — all must produce `PASS`. Diff `highlight.css` and `terminal.css` against their sources. No HTML file exists yet at this phase — no gist publish required.

### Replan triggers

- A required primitive cannot be expressed within the layer boundary rules (e.g. a block-specific override genuinely belongs in `primitives.css`).
- Research doc primitives require token values not present in `colors_and_type.css`.

---

## Phase 2: components.html - Six Family Exemplars

**EARS requirements**: R7, R8, R9, R10, R11, R12, R13, R14, R15, R16, R17, R20, R21, R23, R24, R27

**Carry-forward**: Re-run structural CSS checks from Phase 1. All must pass before starting.

### Why this phase exists

Establishes one canonical exemplar per family - plus both light and dark card variants - before any specialization work begins. This is the validation gate for the primitive layer: every primitive gets exercised, both structural bugs are confirmed fixed, and dark mode is verified. If any exemplar is structurally wrong, it surfaces here rather than after 25 block entries have been built on a faulty foundation.

### Locked decisions (non-negotiable)

- `components.html` contains exactly six exemplar entries at the start of this phase, in this order:
  1. **Card (light)** - chrome + clamped `.ct-code` body. Canonical card skeleton.
  2. **Card (dark)** - `.card.card--dark` + chrome + clamped `.ct-terminal` body. Dark variant canonical form.
  3. **Conversation** - `article.block.conversation` as card surface + `.role` + clamped `.ct-prose` body.
  4. **Disclosure** - `details.card.disclosure` + `summary.card-chrome` + direct `.ct-prose` body. No clamp.
  5. **Callout** - `div.callout.callout--error` flat panel. No card, no chrome.
  6. **Meta-bar** - `div.meta-bar` strip. Minimal structure.
- Each entry shows both the rendered preview and the HTML source (R24).
- Exemplar-before-specialisation order is established here and must be maintained throughout subsequent phases (R23).
- Clamp is on `.card-body` only - never wraps `.card` from outside (R9/R10 confirmed correct at exemplar level).
- Disclosure exemplar has no clamp in the body (R11 confirmed correct).
- Toggle button present in DOM for clamped exemplars; JS adds `.is-fit` / `.is-open` (R12).
- Card (light) exemplar: first `.card-body` with no preceding chrome omits top border (R27).

### Flex zone (implementation choice allowed)

- Exact prose content used in exemplar entries (placeholder text is fine).
- Whether the HTML source is shown as a `<pre>` block below the rendered component or in a split-pane layout.
- Exact JS implementation for clamp toggle and `.is-fit` detection, as long as it uses `btn.closest(".card-body.clamp")`.
- Page layout of `components.html` itself (header, section headings, nav) - not constrained.

### Open questions / risk burn-down

- Do dark mode token overrides in `tokens.css` produce sufficient contrast for `.card--dark` against the dark page surface? Verify in devtools before closing phase.
- Does the clamp JS correctly detect `.is-fit` for short content? Add an exemplar with short content alongside the clamped one to exercise both states.

### End-to-end behaviour to implement

`design-system/upd/components.html` is created, referencing all six CSS files by relative URL (e.g. `<link href="tokens.css">`). Published as a gist alongside the CSS files and viewed via gisthost, it shows six labelled family exemplars. The card (light) and card (dark) are visually distinct. Dark mode toggle in devtools correctly inverts page surface, text, and borders; `.card--dark` remains darker than the surrounding surface. All five families are visually identifiable. Clamp toggle operates correctly. Disclosure toggle operates correctly with no secondary clamp inside.

### Acceptance criteria

- [ ] `[observable]` `components.html` published as a gist and viewed via gisthost displays all six exemplar entries with no console errors.
- [ ] `[observable]` In dark mode (devtools), all surfaces invert correctly; `.card--dark` remains visually distinct from the surrounding dark page background (R16, R17).
- [ ] `[observable]` Clicking the clamp toggle on a card (light) exemplar expands the body; a short-content card shows no toggle button (R12).
- [ ] `[observable]` Opening the disclosure exemplar reveals the prose body; no secondary toggle appears (R11).
- [ ] `[structural]` No `.card-body.clamp` wraps a `.card-chrome` sibling - chrome always precedes the clamped body as a sibling, not a child (R9, R10).
- [ ] `[structural]` The card (light) exemplar with no preceding chrome has no `border-top` on its first `.card-body` (R27).
- [ ] `[structural]` Each exemplar entry contains an HTML source block showing the exact markup (R24).
- [ ] `[structural]` Dark card exemplar uses `.ct-terminal` inside `.card--dark`; light card exemplar uses `.ct-code` (R14, R15).
- [ ] `[structural]` Conversation exemplar uses `.ct-prose` (R13).

### Verification

Publish `components.html` + all CSS as a public gist (`gh gist create --public design-system/upd/components.html design-system/upd/*.css`). Open the gisthost preview URL. Toggle dark mode in devtools. Expand/collapse each clamped block and each disclosure. Inspect DOM to confirm clamp structure (chrome sibling of `.card-body.clamp`, not parent). Run structural CSS checks.

### Regression watchpoints

- Phase 1 CSS layer boundaries - adding JS or inline styles to `components.html` must not introduce external resource references.

### Replan triggers

- Any family exemplar requires a CSS primitive not defined in Phase 1 (add to primitives before proceeding).
- Dark mode contrast for `.card--dark` is insufficient - token adjustments needed before specializations begin.
- Clamp JS cannot correctly target `.card-body.clamp` with the proposed structure.

---

## Phase 3: Card Family Specializations

**EARS requirements**: R18, R22, R23, R24 (card family rows)

**Carry-forward**: Before starting, re-verify Phase 2 acceptance criteria in full - all six exemplars must render correctly and dark mode must pass. Fix any regressions before proceeding.

### Why this phase exists

The card family is the largest and most structurally complex family, containing both the structural bug cases (dark terminal cards) and the greatest variety of body types (chroma, prose, terminal, custom structured). Completing it first exercises the full range of card-body combinations and confirms compositions.css icon tints work across all tool types.

### Locked decisions (non-negotiable)

- All card-family specializations appear after the two card exemplars in `components.html`, in a logical grouping (e.g. by tool category).
- toolResult (bash) uses `.card.card--dark` + `.ct-terminal` + `.card-chrome` outside the clamp. Chrome is never inside `.card-body.clamp`.
- toolResult (non-bash) uses standard `.card` + `.ct-code` (chroma output) or `.ct-prose` (markdown output) as appropriate per tool.
- Each tool icon uses its semantic class - no `[data-tool]` attributes on any element (R18, R19).
- toolBody variants: default chroma; WebSearch/Fetch direct custom; TodoWrite direct custom; AskUser direct custom; Task direct+clamp (custom+prose); Plan clamp prose; MCP clamp chroma.

### Flex zone (implementation choice allowed)

- Exact placeholder content per block entry.
- Whether toolBody variants are shown as sub-entries under their toolCall or as standalone entries.
- Order of tool entries within the card family section.
- Exact icon glyphs/SVGs used for tool icons (structural class matters; visual icon is deferred to production adoption).

### End-to-end behaviour to implement

All card-family block types are added to `components.html` after the two exemplars: toolCall (multiple tool variants with correct icon classes), toolBody variants, toolResult (bash - dark terminal; other tools - standard chroma/prose), userBashInput (chroma), userBashResult (dark terminal), image (chrome + direct img body), taskNotification (chrome + prose body).

### Acceptance criteria

- [ ] `[observable]` All card-family entries render via gisthost without visual breakage; dark terminal cards are visually distinct from light cards.
- [ ] `[structural]` `toolResult` bash entry uses `.card.card--dark` with `.card-chrome` as a sibling of `.card-body.clamp`, not inside it (R9, R10).
- [ ] `[structural]` `userBashResult` entry has the same structure as bash toolResult (R9, R10).
- [ ] `[structural]` No `[data-tool]` attribute appears on any element in `components.html` (R19).
- [ ] `[structural]` Each tool icon uses a semantic class from: `icon--shell`, `icon--file-op`, `icon--file-edit`, `icon--web`, `icon--task` (R18).
- [ ] `[structural]` All card-family entries appear after the two card exemplars (R23).
- [ ] `[structural]` Each entry includes an HTML source block (R24).

### Verification

Publish updated `components.html` + all CSS as a gist. View via gisthost and scroll card family section. Toggle dark mode — bash result and userBashResult cards remain dark. Grep for `[data-tool]` in `components.html` — must produce no output. Cross-reference entries against card-family rows in the block inventory table in the research doc.

### Regression watchpoints

- Phase 2 exemplars - new entries must not displace or reorder the exemplars.
- Dark card styling - adding new dark-card entries must not affect light card rendering.

### Replan triggers

- A tool's body type cannot be expressed with existing content-type classes (new `.ct-*` class needed - add to primitives and replan).
- Custom structured body types (TodoWrite, AskUser, WebSearch) require primitives not yet defined.

---

## Phase 4: Conversation Family Specializations

**EARS requirements**: R22, R23, R24 (conversation family rows)

**Carry-forward**: Smoke-check card family entries still render correctly before starting.

### Why this phase exists

Conversation blocks use a distinct structural pattern (block-as-card, no inner `.card` div) that diverges from the card family. Completing this family confirms the conversation primitives in `scaffold.css` are correct and that the role-border composition works independently of the card surface.

### Locked decisions (non-negotiable)

- `article.block.conversation` is both block wrapper and card surface - no inner `.card` div.
- Conversation specializations (userText, localCommand) appear after the conversation exemplar (assistantText) (R23).
- `.role` div is an in-card header, not an above-card chrome.

### Flex zone (implementation choice allowed)

- Placeholder content per entry.
- Whether localCommand shows a custom structured body or a simplified form.

### End-to-end behaviour to implement

`userText` (human voice, role colour distinct from assistant) and `localCommand` (slash command, inherits conversation structure with `slash-cmd` modifier class) are added to `components.html` after the conversation exemplar.

### Acceptance criteria

- [ ] `[observable]` userText entry renders via gisthost with a visually distinct role colour from assistantText.
- [ ] `[structural]` No inner `.card` div in any conversation entry - `article.block.conversation` is the card surface (R20).
- [ ] `[structural]` All conversation entries appear after the conversation exemplar (R23).
- [ ] `[structural]` Each entry includes an HTML source block (R24).

### Verification

Publish updated `components.html` + all CSS as a gist. View via gisthost and inspect conversation section. Verify DOM: no `.card` child inside `.block.conversation`. Cross-reference against conversation-family rows in the block inventory.

### Replan triggers

- localCommand structure cannot be expressed as a conversation variant - may need its own family classification.

---

## Phase 5: Disclosure Family Specializations

**EARS requirements**: R11, R22, R23, R24 (disclosure family rows)

**Carry-forward**: Smoke-check conversation family entries still render correctly before starting.

### Why this phase exists

Disclosure is the family where the clamp/disclosure orthogonality requirement (R11) must be consistently enforced across all members. compactionSummary is the correct model (disclosure only); rawBlock adds a chroma body variant.

### Locked decisions (non-negotiable)

- No disclosure entry uses `.clamp` on its `.card-body` (R11).
- Specializations (compactionSummary, rawBlock) appear after the disclosure exemplar (thinking) (R23).
- rawBlock uses `.ct-code` body (chroma content, shown when details open).

### Flex zone (implementation choice allowed)

- Placeholder content.
- Whether compactionSummary shows summary text inline or as a block inside the body.

### End-to-end behaviour to implement

`compactionSummary` (disclosure + prose body) and `rawBlock` (disclosure + chroma body) are added to `components.html` after the thinking exemplar.

### Acceptance criteria

- [ ] `[structural]` No `.card-body.clamp` appears inside any disclosure entry (R11).
- [ ] `[observable]` compactionSummary and rawBlock open/close correctly as `<details>` elements when viewed via gisthost.
- [ ] `[structural]` All disclosure entries appear after the disclosure exemplar (R23).
- [ ] `[structural]` Each entry includes an HTML source block (R24).

### Verification

Publish updated `components.html` + all CSS as a gist. View via gisthost. Open/close each disclosure entry. Inspect DOM — no `.clamp` class inside any `<details>`. Cross-reference against disclosure-family rows in the block inventory.

### Replan triggers

- Any disclosure body type requires a content-type class not already defined.

---

## Phase 6: Callout Family Specializations

**EARS requirements**: R22, R23, R24 (callout family rows)

**Carry-forward**: Smoke-check disclosure family entries still render correctly before starting.

### Why this phase exists

Callouts are flat non-elevated panels. This phase confirms that the `.callout--sunk` and `.callout--error` modifier variants are visually correct and that the family can accommodate blocks with meaningfully different visual treatments.

### Locked decisions (non-negotiable)

- No callout entry uses `.card` - flat surface only (R20).
- Specializations (redactedThinking, apiError) appear after the callout exemplar (error) (R23).
- redactedThinking uses `.callout--sunk`; apiError uses `.callout--error` (or appropriate modifier).

### Flex zone (implementation choice allowed)

- Placeholder content.
- Whether additional modifiers beyond `--sunk` and `--error` are needed.

### End-to-end behaviour to implement

`redactedThinking` (sunk callout) and `apiError` (coloured callout) are added to `components.html` after the callout exemplar.

### Acceptance criteria

- [ ] `[observable]` redactedThinking renders via gisthost with a visually sunken/muted appearance; apiError renders with a coloured (error-state) appearance, distinguishable from each other and from the error exemplar.
- [ ] `[structural]` No `.card` element inside any callout entry (R20).
- [ ] `[structural]` All callout entries appear after the callout exemplar (R23).
- [ ] `[structural]` Each entry includes an HTML source block (R24).

### Verification

Publish updated `components.html` + all CSS as a gist. View via gisthost. Inspect callout section — all three entries visible. Toggle dark mode — callout variants remain visually distinct. Cross-reference against callout-family rows in the block inventory.

### Replan triggers

- A callout variant requires structure (chrome bar, body sections) that the flat callout model cannot support - may need reclassification.

---

## Phase 7: Meta-bar Family Specializations

**EARS requirements**: R22 (completes all rows), R23, R24 (meta-bar family rows)

**Carry-forward**: Smoke-check callout family entries still render correctly before starting.

### Why this phase exists

Completes `components.html`. The meta-bar family contains the most structurally varied members (label-only strip through to clamped prose) while sharing the same thin-ruled-strip intent. Completing this phase closes R22 - all block types in the inventory are present.

### Locked decisions (non-negotiable)

- All meta-bar entries are thin strips - not content containers (R20).
- teammateMessage and systemXML use clamp (prose and chroma bodies respectively) within the meta-bar structure.
- Specializations appear after the hookInjection exemplar (R23).
- After this phase, `components.html` contains an entry for every block type in the research doc inventory table (R22).

### Flex zone (implementation choice allowed)

- Exact visual treatment for the meta-bar strip (border-top/bottom, background tint).
- Whether systemMeta uses a `<pre>` inline or a custom structure.

### End-to-end behaviour to implement

`requestInterrupted`, `teammateMessage` (clamped prose), `systemXML` (clamped chroma), and `systemMeta` are added to `components.html` after the hookInjection exemplar. `components.html` is now complete.

### Acceptance criteria

- [ ] `[structural]` Cross-referencing `components.html` against the block inventory table in the research doc finds no missing block types (R22).
- [ ] `[observable]` teammateMessage clamp toggle operates correctly within the meta-bar structure when viewed via gisthost.
- [ ] `[structural]` All meta-bar entries appear after the hookInjection exemplar (R23).
- [ ] `[structural]` Each entry includes an HTML source block (R24).

### Verification

Side-by-side: block inventory table from research doc vs `components.html` entries. Every row in the inventory must have a matching entry. Run all structural CSS checks. Publish final `components.html` + all CSS as a gist and view via gisthost — full scroll with no visual breaks.

### Regression watchpoints

- The full `components.html` is now large - verify no CSS selector specificity conflicts have accumulated across all seven phases.

### Additional deliverable: SKILL.md rewrite

Once `components.html` is verified complete and correct, rewrite `design-system/SKILL.md`:

- **Carry forward**: design principles, token listing, don'ts.
- **Replace entirely**: the component vocabulary section — all v1 class names, `[data-tool]` attribute references, and old clamp structure (`div.clamp > div.clamp-body`) are replaced with v2 equivalents drawn directly from `components.html`.
- **Source of truth**: derive class names, HTML skeletons, and structural descriptions from `components.html` entries, not from memory or the v1 SKILL.md.

The updated SKILL.md must not reference any v1-only class (`.tool-card`, `.term`, `.slash-card`, `.clamp` as a standalone element, etc.) or any `[data-tool]` pattern.

### Replan triggers

- A block type in the inventory has no clear family assignment.
- teammateMessage clamp cannot be expressed within the meta-bar structure without card primitives — may need reclassification.

---

## Phase 8: transcript.html

**EARS requirements**: R25, R26

**Carry-forward**: Full `components.html` must be complete and verified before starting. Re-run all structural checks.

### Why this phase exists

Delivers the second HTML artifact: a complete, realistic session render that exercises every family end-to-end and proves the system works at page scale, not just at component scale. The page layout reproduction (R26) validates that the system integrates correctly with the existing rail/session-header/footer structure.

### Locked decisions (non-negotiable)

- `transcript.html` reproduces the rail, session header, turn grouping, and footer from `design-system/preview/render.html` with visually identical appearance.
- JS clamp selector updated to `btn.closest(".card-body.clamp")` - the old `btn.closest(".clamp")` is not used.
- Session contains at least one representative of every structural family and every block type.
- CSS delivered via `<link>` to files in the same directory (e.g. `<link href="tokens.css">`) — same as `components.html`, not inlined. This file is a design reference, not a production artifact.

### Flex zone (implementation choice allowed)

- Exact session content (can be representative/synthetic - real-looking but not a real session).
- Turn count and order.
- Whether the rail is populated with real-looking session metadata or placeholder text.

### Open questions / risk burn-down

- Does the existing `render.html` JS (keyboard nav, rail interaction) transfer cleanly, or does it need adaptation for the new clamp structure? Inspect `render.html` JS before starting - identify all `.clamp` references and update to `.card-body.clamp`.

### End-to-end behaviour to implement

`design-system/upd/transcript.html` is created, referencing all six CSS files by relative URL. Published as a gist alongside the CSS files and viewed via gisthost, it shows a multi-turn session with: human turns (conversation), assistant turns with tool calls (card family, multiple tool variants), at least one bash result (dark terminal card), at least one thinking block (disclosure), at least one error or callout, at least one meta-bar strip. The page chrome — rail, session header, footer — is visually identical to `render.html`. Clamp and disclosure toggles operate correctly throughout.

### Acceptance criteria

- [ ] `[observable]` `transcript.html` published as a gist and viewed via gisthost renders a full session with no console errors.
- [ ] `[observable]` Page layout — rail, session header, turn grouping, footer — is visually identical to `design-system/preview/render.html` when viewed side-by-side.
- [ ] `[observable]` In dark mode (devtools), all surfaces invert correctly; terminal cards remain distinct.
- [ ] `[observable]` Clamp toggles operate on all clamped blocks; short-content blocks show no toggle.
- [ ] `[observable]` Disclosure toggles operate on all disclosure blocks.
- [ ] `[structural]` `transcript.html` contains at least one representative of each structural family: card (light), card (dark), conversation, disclosure, callout, meta-bar (R25).
- [ ] `[structural]` JS clamp handler uses `btn.closest(".card-body.clamp")` - grep for `.closest(".clamp")` produces no output.
- [ ] `[structural]` No `[data-tool]` attribute in `transcript.html`.

### Verification

Publish `transcript.html` + all CSS as a gist (`gh gist create --public design-system/upd/transcript.html design-system/upd/*.css`). View via gisthost. Open `render.html` locally for side-by-side layout comparison. Toggle dark mode. Exercise all interactive elements (clamp, disclosure). Grep for `.closest(".clamp")` in `transcript.html` — must be empty. Cross-reference session content against family checklist.

### Regression watchpoints

- `components.html` - `transcript.html` shares the same CSS; any additions made to `components.html` stylesheet scope must not break `transcript.html`.

### Replan triggers

- Page layout from `render.html` uses CSS that conflicts with the new component CSS - scoping or specificity adjustments needed.
- JS clamp adaptation reveals the new `.card-body.clamp` structure is incompatible with existing toggle logic.

---

## Requirements coverage matrix

| Requirement ID | Phase(s) | Notes |
|---|---|---|
| R1 | 1 | Four-file CSS split (+ highlight + terminal = six files total) |
| R2 | 1 | `tokens.css` sole source of truth for design tokens |
| R3 | 1 | `primitives.css` defines all named Layer 1 building blocks |
| R4 | 1 | `scaffold.css` defines `article.block`, `.role`, turn layout |
| R5 | 1 | `compositions.css` defines role colours, icon tints, overrides |
| R6 | 1 | `highlight.css` and `terminal.css` copied verbatim |
| R7 | 2 | `.card` is sole elevated surface - confirmed at exemplar level |
| R8 | 2 | `.card-chrome` carries eyebrow voice - confirmed at exemplar level |
| R9 | 2, 3 | Clamp on `.card-body` only - exemplar + dark card specializations |
| R10 | 2, 3 | Chrome outside clamped region - exemplar + bash result specializations |
| R11 | 2, 5 | No clamp inside disclosure - exemplar + disclosure specializations |
| R12 | 2 | Toggle always in DOM; `.is-fit` hides it - confirmed at exemplar level |
| R13 | 2 | `.ct-prose` used in conversation exemplar; all prose blocks in Ph 3-7 |
| R14 | 2 | `.ct-code` used in card exemplar; all chroma blocks in Ph 3-7 |
| R15 | 2 | `.ct-terminal` inside `.card--dark` exemplar; bash blocks in Ph 3 |
| R16 | 2 | Dark mode token overrides - confirmed at exemplar level |
| R17 | 2 | `.card--dark` distinct from dark page surface - confirmed at exemplar level |
| R18 | 1, 3 | Semantic icon classes defined in CSS (Ph 1); used in HTML (Ph 3) |
| R19 | 1, 3-7 | No `[data-tool]` - enforced in CSS (Ph 1) and HTML (Ph 3-7) |
| R20 | 2 | Exactly five families defined with distinct skeletons |
| R21 | 2-7 | Every block in exactly one family |
| R22 | 3-7 | All inventory rows present; completed in Ph 7 |
| R23 | 2-7 | Exemplar-before-specialisation order established in Ph 2, maintained throughout |
| R24 | 2-7 | HTML source shown per entry - established in Ph 2, maintained throughout |
| R25 | 8 | `transcript.html` exercises every family + at least one rep of each block type |
| R26 | 8 | `transcript.html` page layout reproduces `render.html` |
| R27 | 2 | No top border on first `.card-body` when no preceding chrome |
| R28 | 1 | Google Fonts only external resource — enforced in CSS; maintained in HTML |
| SKILL.md | 7 | Rewritten from `components.html` after it is complete; v1 vocabulary fully replaced |
