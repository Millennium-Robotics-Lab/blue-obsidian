# Blue Archive for Obsidian

A fan-made theme for your existing vault. Kivotos appears behind the file explorer, game icons mark commands and file types, and the ribbon uses angled formation buttons. Light mode pairs white pages with sky blue. Dark mode uses navy controls and a night skyline.

**[Download Blue Archive](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest)** · Requires Obsidian 1.15.0 or later. Manual installation is available through GitHub.

| Light | Dark |
| --- | --- |
| [![Listening test note in light mode](previews/light.png)](previews/light.png) | [![The same note in dark mode](previews/dark.png)](previews/dark.png) |

## Install

1. Download [manifest.json](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest/download/manifest.json) and [theme.css](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest/download/theme.css).
2. Place both files in `.obsidian/themes/Blue Archive/` inside your vault.
3. Select **Blue Archive** in **Settings → Appearance → Themes**.
4. Choose **Light** or **Dark** under **Base color scheme**.

## Try the example vault

Download **Source code (zip)** from the [latest release](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest) and extract it. In Obsidian, choose **Open folder as vault** and select **SCHALE Field Office**. The theme is already installed there.

Start with **Field briefing** for a checklist, a standard note callout, and linked test materials. **Bench test** includes an audio clip and a waveform. **Test log** groups the checks in Bases, and **Signal route** connects them on a Canvas. [Browse the example files](SCHALE%20Field%20Office/)

## Window and icons

The ribbon uses angled formation buttons that lift on hover and depress on click. The active tab, file selection, and keyboard focus each have a visible accent. These controls appear on ordinary notes in any vault.

The theme uses game UI glyphs from [Blueicons](https://millennium-robotics-lab.github.io/blueicons/). Search uses the game magnifier. Templates use the Starting Skill cards. Bookmarks use the Café Presets star. Single-color symbols follow the control color in both modes. Commands without a matching game glyph keep their registered symbol. The Settings sidebar uses game glyphs for its built-in rows. Plugin rows with an unfamiliar icon use the Blueicons gear.

The Files pane shows Kivotos at up to 22% opacity. Light mode uses the day scene from [BlueX](https://github.com/Millennium-Robotics-Lab/bluex/tree/main/assets). Dark mode uses the supplied night scene, `BA Kivotos (AI).png`. All theme artwork is embedded in `theme.css` for offline use. Blue Archive artwork belongs to NEXON Games and the respective rights holders.

## Customize the workspace

The theme works on its own. If you use the **Style Settings** community plugin, open **Settings → Style Settings → Blue Archive**.

| Control | Effect |
| --- | --- |
| Academy colors | Choose SCHALE blue, Abydos teal, Gehenna red, or Trinity gold for links, section markers, tags, and file selection. The vault switcher shows the selected academy’s insignia. |
| Grid paper | Add a dot grid to Markdown views. |
| Readable line width | Set the note width from 32 to 72 rem when Obsidian’s readable line length is enabled. |
| Compact file explorer | Fit more rows in the file explorer while keeping filenames at their usual size. |

## Notes and callouts

Headings, properties, links, tables, code blocks, and checklists pick up the theme automatically. Standard Obsidian callouts use their native icons, colors, and fold controls. The example notes also work with Obsidian’s default theme.

Menus and dialogs enter over 180 ms. Action buttons respond to presses. The theme respects the system’s reduced-motion preference.

## Bases and keyboard navigation

Grouped card views mark each group name with the academy accent. Table views use heavier column labels and a focus outline for the active cell. The quick switcher and command palette mark the keyboard selection with a vertical line.

## File explorer

Folders use the Blueicons folder symbol. Obsidian’s disclosure arrow shows whether each folder is expanded. Files have separate icons for Markdown, images, audio, video, documents, PDFs, code, structured data, tables, canvases, and archives. Other extensions use a plain file icon.

## Format a note

Add `ba-roster` to the note’s `cssclasses` property for a full-width directory table in Reading view. Add `ba-wide` for a wider note. The classes also work together.

```yaml
---
cssclasses: [ba-roster, ba-wide]
---
```

## Verification

The workspace screenshots show an ordinary note in Obsidian 1.15.1. The field briefing screenshots show a standard note callout, tasks, links, and a table. Desktop checks covered the ribbon, file icons, folder expansion, grouped cards, table headings, syntax highlighting, and keyboard selection in the quick switcher and command palette. The briefing also opened at a 390-pixel desktop viewport. Native mobile behavior remains unverified.

## License and artwork

The original theme code uses the [MIT License](LICENSE). Game artwork and supplied scenery have separate rights. See the [artwork credits](ARTWORK.md).
