# Blue Archive for Obsidian

A fan-made theme for your existing vault. Kivotos appears behind the file explorer, game icons mark commands and file types, and the ribbon uses angled formation buttons. Light mode pairs white pages with sky blue. Dark mode uses navy controls and a night skyline.

**[Download Blue Archive](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest)** · Obsidian 1.15.0 or later is recommended. Manual installation is available through GitHub.

| Light | Dark |
| --- | --- |
| [![Blue Archive 3.0.0 light mode with Daylight Frosted chrome, dossier properties, and Kivotos skyline](previews/light.png)](previews/light.png) | [![Blue Archive 3.0.0 dark mode with 3D Bases cards, compact toolbar, and Kivotos night skyline](previews/dark.png)](previews/dark.png) |

## Install

1. Download [manifest.json](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest/download/manifest.json) and [theme.css](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest/download/theme.css).
2. Place both files in `.obsidian/themes/Blue Archive/` inside your vault.
3. Select **Blue Archive** in **Settings → Appearance → Themes**.
4. Choose **Light** or **Dark** under **Base color scheme**.

## Try the example vault

Download **Source code (zip)** from the [latest release](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest) and extract it. In Obsidian, choose **Open folder as vault** and select **SCHALE Field Office**. The theme is already installed there.

Start with **Field briefing** for a checklist, a standard note callout, and linked test materials. **Bench test** includes an audio clip and a waveform. **Test log** groups the checks in Bases, and **Signal route** connects them on a Canvas. Try **Mission dossier**, **Operations desk**, and **Schale lobby** to preview the opt-in `ba-dossier`, `ba-nav-cards`, and `ba-lobby` layouts and `[!schale]` / `[!momotalk]` callouts. [Browse the example files](SCHALE%20Field%20Office/)

## Window and icons

The ribbon uses angled formation buttons that lift on hover and depress on click. The active tab, file selection, and keyboard focus each have a visible accent. These controls appear on ordinary notes in any vault.

The theme uses game UI glyphs from [Blueicons](https://millennium-robotics-lab.github.io/blueicons/). Search uses the game magnifier. Templates use the Starting Skill cards. Bookmarks use the Café Presets star. Single-color symbols follow the control color in both modes. Commands without a matching game glyph keep their registered symbol. The Settings sidebar uses game glyphs for its built-in rows. Plugin rows with an unfamiliar icon use the Blueicons gear.

The Files pane shows Kivotos at up to 22% opacity. Light mode uses the day scene from [BlueX](https://github.com/Millennium-Robotics-Lab/bluex/tree/main/assets). Dark mode uses the supplied night scene, `BA Kivotos (AI).png`. All theme artwork is embedded in `theme.css` for offline use. Blue Archive artwork belongs to NEXON Games and the respective rights holders.

## Customize the workspace

The theme works on its own. If you use the **Style Settings** community plugin, open **Settings → Style Settings → Blue Archive**.

| Control | Effect |
| --- | --- |
| Academy colors | Choose from 9 academies: SCHALE, Millennium, Abydos, Gehenna, Trinity, Hyakkiyako, Shanhaijing, Red Winter, or Arius. Updates links, section markers, tags, file selection, and the vault switcher insignia. |
| Light chrome style | Switch Light mode window chrome between **Navy Command Frame** and in-game **Daylight Frosted Bar**. |
| Note surface pattern | Choose **Clean paper**, **Dot grid**, or **Shittim crystal facets** behind Markdown notes. |
| Kivotos sidebar scenery | Set the file explorer skyline to **Default**, **Subtle**, or **Hidden**. |
| Minimal properties box | Hide the spiral-notebook dossier trim on note Properties. |
| Readable line width | Set the note width from 32 to 72 rem when Obsidian’s readable line length is enabled. |
| Compact file explorer | Fit more rows in the file explorer while keeping filenames at their usual size. |

## Notes and callouts

Headings (`H1`–`H4`), dossier properties, warm yellow `==highlights==`, tactile `<kbd>` keycaps, speech-bubble blockquotes, tables, code blocks, and rounded-square checklists pick up the theme automatically. Standard Obsidian callouts use tuned light/dark contrast palettes, `[!tip]` displays a skewed cyan `Tips` pill badge, and optional `[!momotalk]`, `[!schale]`, and `[!banner]` callouts are included.

Modals use crystal-faceted headers with a yellow title underline and a 3-tier skewed button system. Menus and dialogs enter over 180 ms. Action buttons respond to presses. The theme respects the system’s reduced-motion preference.

## Bases, Canvas, and keyboard navigation

Grouped card views use slanted navy group banners, 3D roster-style cards with crystal-faceted cover backdrops, and styled toolbar pills. Table views use heavier column labels and a focus outline for the active cell. Canvas nodes map colors 1–6 to Blue Archive tactical attribute tones. The quick switcher and command palette mark keyboard selection with a vertical line.

## File explorer

Folders use the Blueicons folder symbol. Obsidian’s disclosure arrow shows whether each folder is expanded. Files have separate icons for Markdown, images, audio, video, documents, PDFs, code, structured data, tables, canvases, and archives. Other extensions use a plain file icon.

## Format a note

Add any of the built-in opt-in classes to a note’s `cssclasses` property:

| Class | Effect |
| --- | --- |
| `ba-roster` | Full-width directory table in Reading view. |
| `ba-wide` | Wider note column (`68rem`). |
| `ba-nav-cards` | Turns bullet link lists into angled parallelogram navigation cards. |
| `ba-dossier` | Renders `H2` headings as slanted navy dossier section banners. |
| `ba-lobby` | Styles a `> [!ba-lobby]` callout as a crystal-faceted vault dashboard. |
| `ba-clean-page` | Hides the inline title and Properties box in Reading view. |

```yaml
---
cssclasses: [ba-roster, ba-wide]
---
```

## Verification

The previews show Blue Archive 3.0.0 running in Obsidian 1.15.1 in Light mode (Daylight Frosted chrome, dossier Properties, dot-grid surface, and daytime Kivotos skyline) and Dark mode (3D Bases cards, compact responsive Bases toolbar, and night skyline). Desktop checks covered the ribbon, file icons, folder expansion, empty-tab crest legibility in light and dark modes, palette search icon spacing and Daylight contrast, Bases toolbar alignment across narrow and wide panes, grouped cards, table headings, syntax highlighting, and keyboard selection in the quick switcher and command palette. Native mobile behavior remains unverified.

## License and artwork

The original theme code uses the [MIT License](LICENSE). Game artwork and supplied scenery have separate rights. See the [artwork credits](ARTWORK.md).
