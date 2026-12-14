---
name: ui-engineering-invariants
description: >-
  ALWAYS read before building, styling, editing, or reviewing any web app,
  frontend UI, CSS/Tailwind layout, or interactive component (buttons, pills,
  inline icons, tabs, sidebars, navigation, hover cards, popovers, tooltips,
  modals, timelines, forms, scrollable overlays, sticky headers, or numeric
  readouts). Enforces measurable optical, interaction, layout-stability, and
  accessibility invariants strictly without prescribing or altering colors,
  typography, radii, spacing scales, or visual aesthetics.
---

# UI Engineering Invariants

Apply these rules only when the corresponding component or pattern is already
present in the UI being built or modified. Every rule is a measurable geometric,
ergonomic, or contrast invariant that adapts to the project's existing design
tokens.

**CSS Baseline & Styling Stacks:**
- Rules assume Baseline 2023+ browser support (`lh`, `cap`, `pi`, `subgrid`,
  `scroll-padding-*`, `scroll-margin-*`, `overscroll-behavior`,
  `scrollbar-gutter`, logical properties). For older targets, gate optical math
  on all three primitives together—`@supports (padding: calc(1lh + 1cap * pi))`
  (never `1cap` alone; Firefox shipped `cap` several releases before `lh`
  in v120)—and
  fall back to numeric equivalents derived from existing font size,
  line-height, and `0.2146` (`1 - π/4`).
- In utility-first codebases (Tailwind, UnoCSS), bind local custom properties
  (`--py`, `--bw`, `--r`, `--icon-size`) directly from the existing utility
  scale rather than refactoring away from utility classes.
- **Bind every referenced token before use.** An undefined custom property
  makes the whole declaration invalid at computed-value time, so the property
  silently falls back to its initial value (e.g., `border-radius` resets to `0`
  and a pill renders square). Map `--py`, `--bw`, `--icon-size`, etc. to the
  project's existing values, or give each `var()` a fallback
  (`var(--py, 0px)`).

## Taste-Preservation Guardrails

- **Never prescribe visual taste.** Do not dictate or alter colors, font
  families, font weights, border styles, shadows, corner-radius sizes, density,
  or visual themes.
- **Never suggest adding or replacing UI patterns.** Do not recommend switching
  to or introducing pill buttons, tabs, hover cards, indicator bars, or other
  components unless the design already uses them.
- **Keep every rule conditional.** Apply a rule only when its trigger condition
  matches the component under construction, and compute values from whatever
  tokens (`--py`, `--r`, `--icon-size`, `lh`, `cap`, surface colors) already
  exist.
- **Never flatten editorial or creative layouts.** App-chrome rules (sidebars,
  tabs, forms, dropdowns, inspector cards) are ignored completely unless those
  components exist; never let these invariants restrain expressive typography,
  bespoke hero/canvas artwork, or low-contrast decorative surface fills.
- **Use measurable criteria only.** Rely on CSS math, pointer/keyboard state
  machines, layout geometry, and WCAG contrast ratios. Never justify changes
  with subjective descriptors ("clean", "soft", "modern", "sleek", "minimal").

## Cross-Cutting Invariant: Theme-Adaptive Contrast

Verify across every theme the project supports (light, dark, high-contrast):
- **Normal text:** ≥ `4.5:1` contrast against its background.
- **Large text** (≥ `24px` regular or ≥ `18.67px` bold): ≥ `3:1`.
- **Interactive non-text UI** (control boundaries required to identify hit
  areas, focus rings, meaningful icons, active indicators): ≥ `3:1` against
  adjacent surfaces.
- **WCAG exemptions (do not override intentional styling):** Disabled
  (non-operable) controls, purely decorative borders or dividers not needed to
  identify an interactive boundary or state, and logotypes are exempt.
  Text-labeled buttons, nav links, and pill links whose text already meets
  `4.5:1` do **not** require a `3:1` fill or outer border contrast against the
  page background—`3:1` boundaries are required only when the boundary itself
  is needed to identify an interactive control (empty `<input>` fields,
  checkboxes, switches, or textless targets). WCAG's "inactive" means
  disabled, not unselected: unselected tabs, nav items, and toggles are still
  operable and their labels/icons must meet contrast.

---

## Trigger-Based Rules

### 1. Pill Buttons — Concentric Icon End & Optical Text End
**When building** a single-line full-radius pill (capsule) control containing text, a leading circular icon, or a trailing circular icon:
- Do not rely on `border-radius: 999px` with symmetric horizontal padding—a pill with a circular icon on one side and text on the other requires **asymmetric** end padding so the circular icon shares the end-cap's center while the text side retains full optical clearance.
- Compute the capsule radius (`--pill`), arc compensation (`--edge`), concentric circular-icon end padding (`--icon-end`), and compensated text end padding (`--text-end`):
  ```css
  .pill {
    --bw: 0px;       /* set to border-width when bordered */
    --min-h: 0px;    /* set to min-height or fixed height when constrained */
    --pill: max(var(--py) + 0.5lh + var(--bw), var(--min-h) / 2);
    --r: var(--pill);
    --edge: calc(var(--r) * (1 - pi / 4));
    --icon-end: calc(var(--pill) - var(--bw) - var(--icon-size) / 2); /* = (inner_h - d) / 2 */
    --text-end: calc(var(--px) + var(--edge));
    border-radius: var(--r);
  }
  ```
- **Apply per side:**
  - **Text-only pill:** use `var(--text-end)` on both inline ends.
  - **Leading circular icon + text:** `padding-inline-start: var(--icon-end); padding-inline-end: var(--text-end);`
  - **Text + trailing circular icon:** `padding-inline-start: var(--text-end); padding-inline-end: var(--icon-end);`
- **Concentricity for any height/icon size:** Because `var(--icon-end)` equals `(inner_h - icon_size) / 2` (where `inner_h = height - 2 * var(--bw)`), the circular icon's center automatically coincides with the capsule end-cap center at every height (e.g., `H = 30px`, `d = 14px` → `8px` icon-end padding; `H = 24px`, `d = 14px` → `5px` icon-end vs `base + 3px` text-end), and top, bottom, and outer-end gaps are identical (`r_inner = max(0px, var(--r) - inset)`). On fixed-height bordered pills, keep `inner_h - icon_size` an even pixel count to avoid `0.5px` blur.
- *Sub-pill generalization:* If scaling `--edge` down for rounded rectangles (`--r < var(--pill)`), multiply by the unitless ratio `r / pill` using unitless tokens (dividing two `<length>` values inside `calc()` requires CSS Values 4 typed arithmetic, which has narrower browser support than `lh`, `cap`, and `pi`).

### 2. Buttons & Inline Icons — Half-Leading Compensation
**When building** a button or inline control with text and optional icons:
- Do not use arbitrary symmetric padding that ignores `line-height` half-leading, and do not resize existing icon-grid tokens (`16px`, `20px`, etc.) to `1lh` unconditionally.
- *Scope of change:* This rule re-derives `padding-inline` from `--py` and line-height while keeping `--py` and the project's spacing scale unchanged. On fixed-height controls (`height: var(--h); padding-block: 0`), compute effective `--py` as `calc((var(--h) - 1lh) / 2)` (never `0px`), and treat `--px` (or `--px + --edge` on pills) as a minimum optical floor—do not shrink or rewrite horizontal padding that already meets or exceeds it.
- Derive horizontal padding from `--py` plus vertical half-leading, bind `--icon-size` to the design system's existing icon size (defaulting to `1lh`), and pull only outer-edge icons inward via `:first-child` / `:last-child` so outer horizontal clearance matches vertical clearance without collapsing the icon-to-label gap:
  ```css
  .btn {
    --px: calc(var(--py) + (1lh - 1cap) / 2);
    --icon-size: 1lh; /* override with existing pixel-grid icon size if fixed */
    --icon-pull: calc(var(--py) - var(--px) + max(0px, (1lh - var(--icon-size)) / 2));
    padding-block: var(--py);
    padding-inline: var(--px);
  }
  .btn > .icon {
    width: var(--icon-size);
    height: var(--icon-size);
  }
  .btn > .icon:first-child {
    margin-inline-start: var(--icon-pull);
  }
  .btn > .icon:last-child {
    margin-inline-end: var(--icon-pull);
  }
  ```
- **Icon-only vs. icon+text:** On an icon-only button (a single `.icon` child and no text), matching both `:first-child` and `:last-child` is **intentional**—it equalizes both inline edges to match the vertical clearance. When pairing an icon with text, wrap the label in an element (e.g., `<span>`) or use explicit `.icon-start` / `.icon-end` classes, because bare text nodes are invisible to `:first-child`/`:last-child` and would cause a leading/trailing icon to match both selectors and collapse the inner gap.
- **Script note:** `(1lh - 1cap) / 2` calibrates for Latin/alphabetic cap-height; for CJK-primary labels where glyphs fill nearly `1ic`, use `(1lh - 1ic) / 2` (or keep existing script-tuned padding tokens).
- **Composing Rule 1 + Rule 2 (`.btn.pill`):** Set `padding-inline: var(--text-end)` (`calc(var(--px) + var(--edge))`) so text edges get both half-leading and arc compensation. On an outer-edge **circular** icon (leading or trailing—avatar, checkmark badge, circular arrow), pull inward by `calc(var(--icon-end) - var(--text-end))` (`calc(var(--pill) - var(--bw) - var(--icon-size) / 2 - var(--px) - var(--edge))`) so its outer padding equals `var(--icon-end)` and its center stays concentric with the pill arc in both intrinsic and fixed-height pills (which simplifies to `var(--py) - var(--px) - var(--edge)` when intrinsic height wins and `--icon-size` is `1lh`). On an outer-edge **non-circular** icon, keep `--icon-pull` so it retains `--edge` arc clearance.

### 3. Icons Next to Wrapping Text, Card Headings & Title–Subtitle Rows
**When placing** an icon beside text that wraps to multiple lines or stacks a title above a subtitle (alerts, two-line list rows, card headers, multi-line buttons, controls with descriptions):
- Never use `align-items: center` on the flex row (centering against the full multi-line or title+subtitle block pulls the icon down below the first line).
- Use `align-items: start`, anchor the icon's vertical center to the vertical center of the first line via `margin-top`, and balance container padding/gap with `--px: calc(var(--py) + (1lh - 1cap) / 2)`.
- **Match the first line's `lh` context:** `1lh` resolves against the icon's own computed `line-height`, not a sibling heading's. When an icon sits beside a heading or row title (e.g., `<h3>`) whose `font-size` or `line-height` differs from the flex container, inherit or share the first line's line-height token (`--first-line-lh`) on the icon before computing `margin-top: calc((var(--first-line-lh, 1lh) - var(--icon-size)) / 2)` (or `0` when `--icon-size` equals `--first-line-lh`; if `--icon-size > --first-line-lh`, verify row top padding accommodates the negative offset without clipping).
- `--first-line-lh` must be a `<length>`. If the project stores line-height as a unitless multiplier (e.g., `1.25`), convert it first (`--first-line-lh: calc(1.25 * 1.5rem)`, using the heading's multiplier and font size); a unitless value makes the `calc()` invalid.

### 4. Destructive Actions — Close & Delete Controls
**When building** closable tabs, dismissible chips, or items with inline destructive buttons (such as `×`):
- Never hide destructive actions behind `:hover`. Keep them persistently visible and keyboard-focusable.
- Enforce a minimum hit target on the destructive control: ≥ `24px × 24px` CSS pixels on fine pointers (WCAG 2.5.8 Target Size Minimum, AA) and ≥ `44px × 44px` on coarse pointers (WCAG 2.5.5 Target Size Enhanced, AAA; adopted here as the coarse-pointer target).
- **Non-overlap on coarse pointers:** When expanding a destructive hit area beyond its visual glyph (e.g., via padding or `::after`), verify WCAG 2.5.8 target spacing—the expanded hit box must never overlap adjacent controls or swallow the parent chip/tab's selection target. Increase inter-item spacing or container size rather than letting hit targets collide.
- Give closable tabs a minimum width so the non-destructive selection area reliably outweighs the destructive close target. Default to `min-width: 8em` unless the project already sets a tab minimum width.
- Reserve hover/focus-within reveal strictly for non-destructive secondary menu triggers (such as `⋮`), and keep them visible under `@media (hover: none)` so touch users can reach them.

### 5. Collapsible Sidebar Button Toggles
**When building** a collapsible sidebar or drawer controlled by a **header- or rail-anchored toggle button** (not a border-mounted split-pane drag/collapse handle on the divider edge):
- Never place the button where expanding or collapsing shifts its horizontal position.
- Anchor it in a fixed horizontal slot (constant `inset-inline-start` offset in both states) so consecutive clicks never require moving the pointer.

### 6. Hover Cards & Interactive Popovers
**When building** pointer-triggered hover cards, interactive tooltips, or flyout submenus:
- Do not rely solely on a close delay timer or a single-origin safe triangle.
- Use a **safe-pentagon pointer corridor** covering the trigger rect and the two diagonal tangents connecting the trigger/pointer to the card's near corners: keep the card open inside the union of trigger, card, and corridor, and close immediately on exit so diagonal travel never flickers and lateral travel to adjacent triggers is never blocked.
- **Prefer existing primitives:** If the project already uses a positioning/overlay library with safe-polygon support (e.g., Floating UI `safePolygon`, Radix submenu pointer grace areas, Ariakit), use it instead of hand-rolling polygon geometry across placements, scroll containers, and zoom levels. Radix `HoverCard` uses open/close delays, not a polygon, so it does not satisfy this rule on its own.
- **WCAG 1.4.13 parity:** Ensure the card is hoverable, keyboard-focus accessible, persistent until dismissed/unhovered/unfocused, and dismissible via `Escape` without moving pointer or focus.

### 7. Scrollable Tab Bars
**When building** a horizontally scrollable tab strip:
- Hide native scrollbars (`scrollbar-width: none` / `::-webkit-scrollbar { display: none }`) without removing scroll affordances:
  - Render CSS edge fades (`mask-image`) on any side with remaining overflow across all pointer types (covers touchscreens, hybrid laptops, and trackpad horizontal gestures).
  - Additionally layer `<` / `>` scroll chevrons **only** on sides with hidden tabs under `@media (hover: hover) and (pointer: fine)`.
- **Boundary click-through lock:** When a click reaches the start or end scroll boundary while the pointer is still hovering the chevron, keep that chevron mounted and `disabled` until `pointerleave` before hiding it—never unmount it directly under an active pointer.
- **Keyboard focus clearance:** Set `scroll-padding-inline` on the scroll container to at least the width of the fade or chevron overlay so keyboard-focused tabs scroll clear of overlays.
- **Concentric nested radii:** When tabs sit inside a rounded track, follow Rule 27 (`r_inner = R - (padding + outer_border)` in the tightly nested zone) using the container's existing radius, border-width, and padding tokens.

### 8. Active Navigation Indicators
**When indicating** the active item in a navigation bar, sidebar, or tab list:
- Do not rely solely on low-contrast background tints or font-weight shifts; include a non-color or ≥ `3:1` contrast structural cue.
- **Prevent scrollbar collision and bezel clipping:** When using a vertical indicator bar, never let it collide with or sit occluded beneath a scrollable container's scrollbar (reserve trailing clearance beyond the scrollbar gutter), and never let it clip against rounded display bezels, notches, or OS window corners (respect `env(safe-area-inset-*)` and corner inset clearance). Flush rail-edge indicators remain valid on unobstructed flat chrome.

### 9. Timelines & Connector Rails
**When building** a vertical timeline or stepper with rails connecting circular node markers:
- Maintain equal, measurable top and bottom optical gaps where vertical rail segments meet each circular marker (`top-gap === bottom-gap`, zero stroke-to-circle collisions).
- Implement via an explicit flex/grid marker column where upper and lower rail segments are separated from the circle by `row-gap: var(--rail-gap)`, **or** via a continuous rail masked behind the circle with a uniform cutout (`mask-image` or ring offset).

### 10. Multi-Row Forms — Scoped Subgrid & Label–Control Baseline
**When building** horizontally aligned label-control forms across sibling rows or nested fieldsets:
- Use `grid-template-columns: subgrid` scoped to viewports where labels and controls sit side by side (do not force subgrid onto stacked narrow-viewport layouts). Each row or fieldset must itself be a grid item spanning the parent's tracks (`display: grid; grid-column: 1 / -1`), or `subgrid` has no tracks to inherit.
- Bound the label track (e.g., `minmax(auto, 24ch)` or a project token) so an unusually long label wraps rather than pushing every input column away from shorter labels.
- **Align text baselines, not outer boxes:** On horizontal single-line rows pairing a label with `<input>`, `<select>`, or a dropdown trigger, use `align-items: baseline` instead of `align-items: center` so the label text and the text inside the control sit on the exact same baseline despite `height`, `line-height`, or `border-width` differences. Keep `align-items: center` for textless switches/checkboxes, and `align-items: start` for multi-line `<textarea>` rows. On custom non-native `<button>`/`<div>` triggers, put `overflow: hidden; text-overflow: ellipsis` on the inner text `<span>` rather than the outer trigger box so the trigger exports its text baseline instead of its bottom border edge.

### 11. Sidebar Section-Header Alignment
**When building** a navigation sidebar whose interactive items have padded hover or active background boxes:
- Align section headers vertically with the `inline-start` edge of the nav item **icons** (and top brand mark), never with the outer edge of the hover/active box.
- Either match section header `padding-inline-start` to the interactive items, **or** bleed the item hover/active box outward with a matching negative inline margin (`margin-inline: calc(-1 * var(--item-px)); padding-inline: var(--item-px);`) so brand mark, section headers, and nav icons share one vertical optical axis.

### 12. Focus-Ring Clipping & Forced-Colors Safety
**When placing** focusable controls inside `overflow: hidden` or `overflow: clip` containers (scroll strips, cards, collapsible panels, toolbars):
- Reserve container padding ≥ `outline-width + outline-offset` on all clipped edges, **or** use an inset `outline` (`outline-offset: calc(-1 * var(--focus-width))`) so `:focus-visible` rings are never clipped.
- **Windows High Contrast (`forced-colors: active`):** Browsers strip `box-shadow` in forced-colors mode. Prefer `outline` over `box-shadow` for focus indicators; if an inset `box-shadow` is used, pair it with `outline: 2px solid transparent; outline-offset: -2px;` so forced-colors mode still renders a visible ring.

### 13. Scroll Chaining Containment
**When building** independently scrollable sidebars, drawers, popovers, dialogs, or hover cards:
- Declare `overscroll-behavior: contain` on the scroll container so wheel and touch scroll momentum stops at its boundary instead of scrolling the underlying page.

### 14. Tabular Numerals for Dynamic or Columnar Data
**When rendering** live counters, timers, numeric badges, progress percentages, or vertically aligned numeric table columns:
- Apply `font-variant-numeric: tabular-nums` so digit updates do not trigger horizontal layout jitter and decimal points/columns stay vertically aligned.
- This only works when the font provides the OpenType `tnum` feature. If it does not, verify by measuring digit widths (e.g., `1111` vs `0000`); do not change the font family to get it.

### 15. Layout-Shift-Free Scrollbar Transitions
**When building** containers or document roots that toggle between non-overflowing and overflowing states (modals with scroll lock, expandable lists, route transitions):
- Prevent horizontal jumps on classic-scrollbar platforms (Windows/Linux) via `scrollbar-gutter: stable`—or `scrollbar-gutter: stable both-edges` for centered containers/modals so reserving only the inline-end gutter does not nudge centered content off-axis (or compensate by measured scrollbar width when locking root scroll). Note that overlay scrollbars (macOS default, mobile) consume `0px` regardless.

### 16. Active & Hover Font-Weight Jitter
**When interactive** horizontal nav items, tabs, or inline labels increase `font-weight` on `:hover` or active state:
- Reserve the bold text width—via an invisible bold `::after` copy (`content: attr(data-label); height: 0; overflow: hidden; visibility: hidden; font-weight: var(--active-weight)`) stacked in the same grid cell, or via a variable font's `GRAD` axis if the existing font supports it—so state changes never shift sibling positions.

### 17. Sticky Chrome `scroll-margin-block`
**When sticky** headers, toolbars, or footers can overlap keyboard-focused elements or `#fragment` anchor targets:
- Set `scroll-padding-block` on the scroll container (or `scroll-margin-block` on focusable/anchor targets) to at least the sticky chrome's block size so focus and anchor jumps land fully visible.

### 18. Reduced Motion Ergonomics
**When a component** uses spatial or sliding transitions (collapsible drawers, sliding active nav indicators, hover card entrances/exits):
- Replace spatial movement with opacity cross-fades or instant state switches inside `@media (prefers-reduced-motion: reduce)`.

### 19. Titles Stacked with Pill Controls — Optical Edge Alignment
**When placing** an unboxed title, heading, or section label directly above or below pill-shaped buttons, chips, tags, or large-radius controls (`border-radius: var(--r)`) **within the same local component or section group** (not an independent page header nav bar sitting above a hero `<h1>` on the shared page gutter):
- Do not align the title flush at `inline-start: 0` against the pills' outer bounding-box tangent. Because a pill's semicircular shoulder recedes inward by `--edge` (`calc(var(--r) * (1 - pi / 4))`) and its label sits further inset at `padding-inline-start`, a flush title overhangs past the pills' visible left contour and appears misaligned behind the pills.
- Restore a single vertical optical axis with one of two measurable alignments:
  - **Inset the title** by the pill's optical arc offset (`padding-inline-start: var(--edge)` to align with the pill's curved silhouette, or `padding-inline-start: var(--pill-px)` to align with the pill's inner label axis), **or**
  - **Outset the pill row** with a matching negative margin (`margin-inline-start: calc(-1 * var(--edge))` or `calc(-1 * var(--pill-px))`) when the title is anchored to the page's primary content gutter and the parent container does not clip `inline-start` overflow.
- Do not apply this offset to titles stacked above square or small-radius blocks, or titles already enclosed in their own padded container.

### 20. Stacked Sibling Dropdowns & Controls — Uniform Column Width
**When stacking** sibling dropdowns, `<select>` controls, or value pickers in the same key-value form or inspector section (where a shared width fits without truncating labels):
- Do not size each control independently to its selected option's intrinsic width (`width: auto` aligned to `inline-end`), which creates ragged `inline-start` edges across stacked rows and causes a control to jump horizontally whenever a different option is selected.
- Place sibling controls in a shared CSS Grid / `subgrid` column track with `width: 100%` on each control (or a shared `--control-w` sized to the widest sibling) so both `inline-start` and `inline-end` edges align vertically and stay fixed across option changes.

### 21. Side-by-Side Full-Width Buttons — Equal Inline Breathing Room
**When placing** sibling buttons with differing label lengths side by side in a container-filling row:
- Do not force equal box widths (`flex: 1 1 0` or `grid-template-columns: repeat(n, 1fr)`) when label lengths diverge—doing so cramps the longer label's horizontal padding while giving shorter siblings oversized empty left/right margins.
- Use `flex: 1 1 auto` with uniform base `padding-inline: var(--px)` so flexbox distributes only the remaining free space equally on top of each button's intrinsic content width, yielding identical left and right optical padding on every button while the row still fills 100% of the container.
- *Exception:* Keep equal `1fr` widths only when symmetric hit-area geometry is explicitly required (e.g., icon-only toolbars or equal-length segmented controls).

### 22. Text Containers & Headers — Symmetric Block Padding
**When placing** a heading, empty-state/status message, banner, or standalone text block inside a container, header bar, or section band whose vertical position is **not** intentionally anchored to one edge (excluding intentionally top-pinned prose, bottom-pinned captions, or baseline-aligned cells):
- Match the visible optical clearance above the text (top border or preceding element to cap-height) and below the text (baseline to bottom border, divider, or following element)—avoid mismatched `padding-block-start` vs `padding-block-end`, a fixed `min-height` that leaves empty space on only one side, or asymmetric top padding vs bottom gap between a header and its content.
- **Descender caution with `text-box`:** Reserve `text-box: trim-both cap alphabetic` (inside `@supports (text-box: trim-both cap alphabetic)`) for uppercase or descender-free display headings. On mixed-case buttons, pills, and `<select>` controls containing descenders (`g`, `p`, `q`, `y`), `cap alphabetic` strips all descender clearance and lifts text visibly too high—preserve descender space (e.g., `cap text` or a small metric-aware offset verified against `gpqy`).

### 23. Card Internal Axis & Non-Jumping Expand/Collapse
**When building** cards, inspector panels, or collapsible sections containing headers, pills/summaries, sub-panels, and form fields:
- Align top-level sibling elements inside a card—header icon/title, summary text, pills/chips, nested sub-panel containers, section headings, form labels, and footer CTAs—on one shared card-level `inline-start` axis (anchor exterior decorative handles or connector dots to the outer border rather than offsetting inner rows inconsistently). Sibling rows inside a padded sub-panel share their own internal icon and text axes; do not force the outer card's header icon to indent to match smaller inset icons inside a distinct sub-panel.
- Expanding or collapsing a section must reveal additional fields in place without reordering or teleporting already-visible sections or toggles. Keep disclosure chevrons stateful (`aria-expanded`, rotated or swapped glyph between collapsed and expanded, ≥ `24px × 24px` fine / ≥ `44px × 44px` coarse hit target).

### 24. Shared Control-Family Consistency & DPI-Safe Chevrons
**When fixing** height, optical padding, alignment, or chevron geometry on a reusable control type (`<select>`, buttons, inputs, pills):
- Apply the fix at the shared control primitive or token layer (with explicit density tokens where compact variants exist) and audit every instance across cards, modals, popovers, sidebars, and settings—never patch one container selector in isolation while leaving sibling instances inconsistent.
- Render custom `<select>` and disclosure chevrons as a single-path SVG (never split two-gradient CSS triangles, which develop a visible 1px center seam at fractional DPI zoom).

### 25. Dynamic-Label Overflow Guards (`min-width: 0`)
**When placing** dynamic text, long names, or `<select>` controls inside compact flex or grid rows:
- Declare `min-width: 0` on the flex/grid item and pair it with `overflow: hidden; text-overflow: ellipsis` or an explicit multi-row wrap so long values never overflow the parent container or crush adjacent controls.

### 26. Immediate Visible Feedback on Async Actions
**When wiring** any user-triggered async, network, or background action (form submit, send, save, background job):
- Emit observable UI state feedback within one frame (pending/loading indicator, disabled/busy state, or optimistic entry) so in-progress work is never indistinguishable from an ignored click.

### 27. Nested Border Radii — Concentric Piecewise Curve
**When nesting** a rounded element (inner card, sub-panel, button, media frame, tab) inside a rounded outer container (`border-radius: R`, `border-width: bw`, inner padding `p`), where the inner element's own design-token radius is `r_default`:
- **Include the outer border in the total inset:** Compute `d = p + bw` (outer edge of outer container to outer edge of inner element—e.g., `R = 12`, `bw = 1`, `p = 4` → `d = 5`, `r_inner = 7`; `R = 28`, `bw = 0`, `p = 12` → `r_inner = 16`). Never omit `bw`.
- **Do not naively clamp `R - d` down to `0px` at medium or large insets.** Let `r_min = min(r_default, R / 2)` (never inflating above `r_default`) and follow the 4-zone piecewise curve:
  - **`0 ≤ d ≤ R / 2` (tightly nested):** Strict concentricity: `r_inner = min(r_default, R - d)`.
  - **`R / 2 < d ≤ 1.25 * R` (mid-inset plateau):** Hold at `r_inner = r_min` so inner corners never collapse to sharp `0px` squares inside a rounded card.
  - **`1.25 * R < d < 2 * R` (linear recovery):** Interpolate from `r_min` back toward `r_default`: `r_inner = r_min + (r_default - r_min) * (d - 1.25 * R) / (0.75 * R)`.
  - **`d ≥ 2 * R` (visually decoupled):** Keep `r_default` untouched—beyond twice the outer radius, the arcs no longer read as nested.

---

## Pre-Ship Verification Checklist

Run each applicable pass/fail check before shipping:

- [ ] **Tokens untouched:** Zero unrequested changes to colors, fonts, radii, shadows, spacing scale, icon sizes, or UI patterns (Rule 2's re-derived `padding-inline` is the one intended exception).
- [ ] **Tokens bound:** Every custom property the rules reference is mapped to an existing project value or has a `var()` fallback; no declaration is invalid at computed-value time.
- [ ] **Contrast & exemptions:** Every theme passes ≥ `4.5:1` normal text, ≥ `3:1` large text and active UI/focus cues (including unselected but operable tabs and nav items), without overriding intentionally muted disabled or decorative elements.
- [ ] **Pill & button math:** Intrinsic and fixed/`min-height` pills use asymmetric end padding (`--icon-end = (inner_h - icon_size) / 2` on leading or trailing circular-icon ends, `--text-end = --px + --edge` on text ends, no `999px` with symmetric padding); unboxed titles stacked with pills in the same group align optically via `--edge`/`--pill-px` inset (or negative-margin pill outset); `--icon-size` preserves pixel-grid icons and outer pulls never collapse icon-label gaps; fallbacks gate on `@supports (padding: calc(1lh + 1cap * pi))`.
- [ ] **Wrapped-line & title–subtitle icons:** Icons beside wrapping text or title+subtitle rows align vertically to the center of line 1 (matching heading `lh`, no `align-items: center`).
- [ ] **Destructive targets:** Close/delete controls stay visible without hover, meet ≥ `24px` (fine) / ≥ `44px` (coarse) hit targets with zero target overlap, closable tabs enforce a minimum width (default `8em`), and hover-revealed `⋮` triggers stay visible under `(hover: none)`.
- [ ] **Sidebar toggle & axis:** Header/rail toggle buttons keep a constant `x` coordinate across clicks; brand mark, section headers, and nav icons share one `inline-start` axis.
- [ ] **Hover cards:** Diagonal pointer travel never flickers, lateral travel to siblings is unblocked, and `Escape` + keyboard focus work.
- [ ] **Scrollable tabs:** Edge fades track overflow on all devices; desktop chevrons stay `disabled` at boundaries until `pointerleave`; Tab focus clears overlays; nested radii are concentric.
- [ ] **Active indicator & weight stability:** Active item stays distinct beyond low-contrast tint/weight, indicator bars clear scrollbars and `safe-area-inset` / rounded bezels, and bolding on hover/active causes zero sibling shift.
- [ ] **Timelines, forms & stacked controls:** Equal top/bottom rail-to-circle gaps (`row-gap` or cutout); horizontal forms use bounded-label `subgrid`, stack vertically when narrow, and align label + `<input>`/`<select>` rows via `align-items: baseline`; stacked sibling dropdowns share one column width and stay width-stable across option changes; dynamic-text flex/grid items set `min-width: 0`.
- [ ] **Cards, nested radii, control families & text symmetry:** Top-level card siblings (header, summary, sub-panels, labels, CTAs) share one `inline-start` axis, rows inside a sub-panel share their own icon/text axes, and expand/collapse never teleports existing controls or leaves static chevrons; nested radii include outer `border-width` (`d = p + bw`) and follow the 4-zone concentric curve (`R - d` for `d ≤ R/2`, floor `min(r_default, R/2)` up to `1.25R`, linear recovery to `r_default` by `2R`); optical control fixes apply consistently across all instances with single-path SVG chevrons; full-width mixed-length button rows use `flex: 1 1 auto`; non-edge-anchored headings/text bands keep equal upper/lower clearance without over-lifting mixed-case descenders via `cap alphabetic`.
- [ ] **Focus, scroll, numbers, feedback & motion:** Focus rings never clip inside `overflow: hidden/clip` and remain visible in `forced-colors: active`; sticky chrome clears via `scroll-padding-block`/`scroll-margin-block`; scrollable overlays set `overscroll-behavior: contain`; dynamic/columnar numbers use `tabular-nums` (font has `tnum`); scrollbar toggles avoid horizontal/centering shift (`stable` / `stable both-edges`); async actions show immediate pending feedback; spatial animations reduce under `prefers-reduced-motion: reduce`.
