# Blue Archive 3.0.0

## Release notes

### New in 3.0.0
- **Surface DNA & dialogs**: Modals use crystal-faceted headers with centered titles and a golden-yellow underline bar; action buttons use a 3-tier skewed button system (yellow CTA, sky-cyan primary, frosted ice secondary, crimson warning) with upright text.
- **Settings & navigation**: Active Settings tabs use slanted navy-and-gold highlight flags; view headers use circular navigation arrows and cyan breadcrumb slashes; pinned tabs show a golden ring badge; status bar uses compact slanted dividers.
- **Native controls & empty states**: Custom slim navy scrollbars, skewed cyan/navy toggles, corner-caret dropdowns, Lesson-rank style sliders and progress bars, a crystal-faceted SCHALE empty-tab screen (with auto-height card framing for Obsidian 1.15 pill actions and dark-mode contrast for all academy emblems), crisp palette search icon alignment in both Navy and Daylight chrome, navy cyan-edged notices, and matching tooltips.
- **Notes & callouts**: Spiral-notebook Dossier Properties card (with an opt-out toggle), complete `H1`–`H4` hierarchy, diamond horizontal rules, warm yellow `==highlight==` marker, tactile `<kbd>` keycaps, rounded-square checkboxes, speech-bubble blockquotes, upgraded tables and code blocks, high-contrast dark-mode callouts, skewed cyan `[!tip]` pill badge, and custom `[!momotalk]`, `[!schale]`, and `[!banner]` callouts.
- **Bases, Canvas & plugins**: Roster-grade Bases cards with 3D ledges and faceted cover backdrops, slanted navy group banners, flush compact Bases toolbar pills with responsive icon collapse and clean wrapping (no horizontal overhang or scrollbar-gutter mismatch in embeds), BA tactical Canvas color palette, framed media/audio, and lightweight harmony for Quiet Outline, Grid Explorer, Strange New Worlds, and Code Styler.
- **Style Settings & opt-in layouts**: Expanded from 4 to **9 Kivotos academies** (adding Millennium, Hyakkiyako, Shanhaijing, Red Winter, and Arius with embedded Blueicons emblems), plus **Light chrome style** (`Navy Command Frame` / `Daylight Frosted Bar`), **Note surface pattern** (`Clean paper` / `Dot grid` / `Shittim crystal facets`), **Kivotos sidebar scenery** visibility (`Default` / `Subtle` / `Hidden`), and new `cssclasses` (`ba-nav-cards`, `ba-dossier`, `ba-lobby`, `ba-clean-page`).

### Obsidian theme review fixes
- Removed unknown `modes` field from `manifest.json`.
- Eliminated all `:has()` selectors across `theme.css` (Settings navigation icons, prompt header, and pinned tab badges now use direct selectors).
- Re-encoded embedded WebP artwork and minified `theme.css` from 561 KB down to ~195 KB while preserving all offline glyphs, skylines, and 9 academy emblems.

Requires Obsidian 1.15.0 or later. Supports light and dark modes.

## Directory submission

| Field | Value |
| --- | --- |
| Theme name | Blue Archive |
| Release tag | `3.0.0` |
| Release attachments | `manifest.json` and `theme.css`, uploaded individually from the repository root |
| Screenshot path | `screenshot.png` |
| Supported modes | Light and Dark |
| Minimum Obsidian version | `1.15.0` |

Asset provenance is recorded in the [artwork credits](ARTWORK.md).

To submit or update the listing, use the [theme repository](https://github.com/Millennium-Robotics-Lab/blue-obsidian) and the screenshot path and modes above. [Obsidian submission guide](https://docs.obsidian.md/themes/app-themes/submit-theme)
