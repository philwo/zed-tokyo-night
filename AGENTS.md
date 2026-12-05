# zed-tokyo-night

Agent and maintainer guide for this repository.

## Architecture

- `themes/tokyo-night.json`: single Zed theme family file (schema v0.2.0)
  containing all five variants:
  - **Tokyo Night** (dark): Night master palette.
  - **Tokyo Night Storm** (dark): lighter blue-grey backgrounds, same accents.
  - **Tokyo Night Moon** (dark): folke's Moon palette.
  - **Tokyo Night Day** (light): folke's light palette (`#e1e2e7` bg).
  - **Tokyo Night Light** (light): enkia's current light palette (`#e6e7ed` bg).
- `extension.toml`: Zed extension metadata (`id = "tokyo-night"`, `schema_version = 1`).
- `scripts/check_variants.py`: structural and color validator. Always run
  `python3 scripts/check_variants.py` after any edit to `themes/tokyo-night.json`.
  It checks that all five variants share the exact same style keys, syntax
  keys, and player count (8), have no null or malformed hex colors (across
  `style`, `syntax`, `players`, and `accents`), and keep disabled control
  backgrounds distinct from `text.disabled` / `icon.disabled`.

## Palette and alignment rules

- **Alignment with `tokyo-night-islands` (JetBrains):** Syntax tokens,
  selection, search highlights, document read/write highlights, scroll bars,
  diff overlays, and the 16-color ANSI palette are kept aligned with the
  JetBrains `tokyo-night-islands` theme.
  - Diff / VCS hunk backgrounds use alpha overlays matching `tokyonight.nvim`
    4.0 (25% `#40` for added/deleted, 15% `#26` for modified/conflict), which
    Zed composites identically to the pre-blended solids in JetBrains.
  - Comments (`comment`, `comment.doc`, `comment.documentation`) are italic
    and use `#565f89` in Night and Storm, `#636da6` in Moon, `#848cb5` in
    Day, `#888b94` in Light.
  - String escapes (`string.escape`, `character.special`) are magenta;
    properties (`property`, `variable.member`) are cyan; parameters
    (`variable.parameter`) are yellow.
  - `tab.active_background` matches each variant's `editor.background` so the
    active tab blends cleanly into the editor canvas (matching upstream).
  - `element.disabled` / `ghost_element.disabled` use `surface.background`
    while `text.disabled` / `icon.disabled` use the muted `dark3` / comment
    foreground so disabled labels remain legible.
  - In Light, `players[0].selection` (`#b7c4dc`) and `element.selected`
    (`#b7c4dc`) stay clearly darker than `editor.active_line.background`
    (`#dcdee3`) and `element.hover` (`#cdced1`), and the four achromatic ANSI
    slots (`black`, `white`, `bright_black`, `bright_white`) stay distinct
    (`#343b58`, `#484c61`, `#707280`, `#888b94`).
  - `terminal.ansi.dim_*` colors are blended halfway (50%) toward each
    variant's `terminal.background`.

## Local development and screenshots

- **Dev install in Zed:** Open the command palette -> `zed: install dev
  extension` -> select this repository directory (a dev extension overrides
  the official registry extension with the same id). Reload after edits via
  `zed: reload extensions` and re-select via `theme selector: toggle`.
- **Zed hot-reload quirk when taking screenshots:** Switching themes via
  `settings.json` while the cursor sits on a bracket leaves the previous
  theme's `editor.document_highlight.bracket_background` cached on the
  bracket pair. Restart Zed per variant (or move the cursor off brackets)
  when recapturing `screenshots/*.png`.
