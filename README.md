# ui-engineering-invariants

skill that enforces measurable optical, interaction, layout-stability, and accessibility rules when building or reviewing web UI components. It never changes colors, typography, radii, spacing scales, or visual style. Basically it covers some mistakes that LLM makes when they are making UI but not changing any of the visual style.

## When it triggers

Building or reviewing any of these, when the project already uses them:

- Buttons, pill buttons, and inline icons
- Icons next to wrapping text and card headings
- Closable tabs, dismissible chips, and inline delete controls
- Collapsible sidebars, sidebar section headers, and active navigation indicators
- Hover cards, interactive tooltips, and flyout submenus
- Scrollable tab bars
- Timelines and steppers
- Multi-row label/control forms
- Scrollable overlays, sticky chrome, and numeric readouts

## What it checks

- **Optical math:** pill radius and arc compensation (`r × (1 − π/4)`), exact integer concentric avatar insets, 4-zone concentric nested border radii (`d = p + bw`, floor at `R/2`, recovery to `r_default` by `2R`), half-leading padding (`(1lh − 1cap) / 2`), optical alignment of titles stacked with pills, symmetric block clearance on headings/text bands (without over-lifting descenders), single-path SVG chevrons, and first-line icon anchoring (including title+subtitle rows).
- **Interaction:** visible destructive controls with 24px / 44px hit targets, fixed-position sidebar toggles, safe-polygon hover cards, scroll-boundary chevron behavior, stateful non-jumping expand/collapse, and immediate pending feedback on async actions.
- **Layout stability:** `scrollbar-gutter`, `tabular-nums`, bold-width reservation, `subgrid` forms with `align-items: baseline` label-control alignment, uniform widths on stacked sibling dropdowns, equal-padding `flex: 1 1 auto` button rows, `min-width: 0` overflow guards, shared control-family consistency, single card left axes, and `scroll-padding` under sticky chrome.
- **Accessibility:** WCAG contrast in every theme, unclipped focus rings, `forced-colors` support, `overscroll-behavior: contain`, and `prefers-reduced-motion`.

Each rule applies only when its trigger matches, and every value is computed from the project's existing tokens. The skill ends with a pass/fail pre-ship checklist.

## Install

### Claude Code (Windows PowerShell)

```powershell
git clone https://github.com/acus9345/ui-engineering-invariants "$env:USERPROFILE\.claude\skills\ui-engineering-invariants"
```

### Claude Code (macOS / Linux)

```bash
git clone https://github.com/acus9345/ui-engineering-invariants ~/.claude/skills/ui-engineering-invariants
```

### Antigravity (Windows PowerShell)

```powershell
git clone https://github.com/acus9345/ui-engineering-invariants "$env:USERPROFILE\.gemini\config\skills\ui-engineering-invariants"
```

### Antigravity (macOS / Linux)

```bash
git clone https://github.com/acus9345/ui-engineering-invariants ~/.gemini/config/skills/ui-engineering-invariants
```

## Files

| File | Purpose |
| :--- | :--- |
| `SKILL.md` | Skill frontmatter, guardrails, 27 trigger-based rules, and the pre-ship checklist |

## License

MIT
