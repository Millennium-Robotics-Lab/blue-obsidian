# Blue Archive

A fan-made Obsidian theme for everyday notes, projects, and research. Light mode pairs white note pages with navy type and sky-blue navigation. Cyan marks the active tab and section headings.

![Obsidian showing an audio test note with the formation-style ribbon and Kivotos file explorer](previews/workspace-light.png)

[Dark workspace](previews/workspace-dark.png) · [Field briefing](previews/light.png) · [Open the example vault](SCHALE%20Field%20Office/)

## Window and icons

The ribbon uses angled formation buttons that lift on hover and depress on click. The active tab, file selection, and keyboard focus each have a visible accent. These controls appear on ordinary notes in any vault.

The theme maps 153 Obsidian icon identifiers to 61 game UI glyphs from [Blueicons](https://millennium-robotics-lab.github.io/blueicons/). Search uses the game magnifier. Templates use the Starting Skill cards. Bookmarks use the Café Presets star. Single-color symbols follow the control color in both modes. Commands without a matching game glyph keep their registered symbol.

The Files pane shows Kivotos at up to 22% opacity. Light mode uses the day scene from [BlueX](https://github.com/Millennium-Robotics-Lab/bluex/tree/main/assets). Dark mode uses the supplied night scene, `BA Kivotos (AI).png`. All theme artwork is embedded in `theme.css` for offline use. Blue Archive artwork belongs to NEXON Games and the respective rights holders.

## Install

1. With Obsidian 1.15.0 or later, download the two files from the [latest GitHub release](https://github.com/Millennium-Robotics-Lab/blue-obsidian/releases/latest).
2. Create `.obsidian/themes/Blue Archive/` inside your vault.
3. Copy the release attachments `manifest.json` and `theme.css` into that folder.
4. Select **Blue Archive** in **Settings → Appearance → Themes**.
5. Choose **Light** or **Dark** under **Base color scheme**.

To explore the theme separately, choose **Open folder as vault** and select **SCHALE Field Office**. Start with **Field briefing**. Four ordinary notes connect a recording checklist, a Bases test log, a Canvas board, and a playable reference clip. The vault includes the theme. To use its optional controls, install **Style Settings** by mgmeyers from Community plugins.

## Customize the workspace

The theme works on its own. If you use the **Style Settings** community plugin, open **Settings → Style Settings → Blue Archive**.

| Control | Effect |
| --- | --- |
| Academy colors | Choose SCHALE blue, Abydos teal, Gehenna red, or Trinity gold for links, section markers, tags, and file selection. The vault switcher shows the selected academy’s insignia. |
| Grid paper | Add a dot grid to Markdown views. |
| Readable line width | Set the note width from 32 to 72 rem when Obsidian’s readable line length is enabled. |
| Compact file explorer | Reduce the spacing between files and folders. |

## Notes and callouts

Headings, properties, links, tables, code blocks, and checklists pick up the theme automatically. Standard Obsidian callouts use their native icons, colors, and fold controls. The example notes also work with Obsidian’s default theme.

Menus and dialogs enter over 180 ms. Action buttons respond to presses. The theme respects the system’s reduced-motion preference.

## Bases and keyboard navigation

Grouped card views mark each group name with the academy accent. Table views use heavier column labels and a focus outline for the active cell. The quick switcher and command palette mark the keyboard selection with a vertical line.

## File explorer

Folders change icons when you expand them. Files have separate icons for Markdown, images, audio, video, documents, PDFs, code, structured data, tables, canvases, and archives. Other extensions use a plain file icon.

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
