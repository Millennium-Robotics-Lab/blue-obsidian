# Blue Archive

A fan-made Obsidian theme for a Kivotos field notebook. Light mode pairs white note pages with navy type and sky-blue navigation. Cyan marks the active tab and section headings.

![Obsidian showing a plain meeting note with the formation-style ribbon and Kivotos file explorer](previews/workspace-light.png)

[Dark workspace](previews/workspace-dark.png) · [Field briefing](previews/light.png) · [Open the example vault](SCHALE%20Field%20Office/)

## Window and icons

The ribbon uses angled formation buttons that lift on hover and depress on click. The active tab, file selection, and keyboard focus each have a visible accent. These controls appear on ordinary notes in any vault.

The theme maps 153 Obsidian icon identifiers to 61 game UI glyphs from [Blueicons](https://millennium-robotics-lab.github.io/blueicons/). Search uses the game magnifier. Templates use the Starting Skill cards. Bookmarks use the Café Presets star. Single-color symbols follow the control color in both modes. Commands without a matching game glyph keep their registered symbol.

The Files pane shows Kivotos at up to 22% opacity. Light mode uses the day scene from [BlueX](https://github.com/Millennium-Robotics-Lab/bluex/tree/main/assets). Dark mode uses the supplied night scene, `BA Kivotos (AI).png`. All theme artwork is embedded in `theme.css` for offline use. Blue Archive artwork belongs to NEXON Games and the respective rights holders.

## Install

1. Use Obsidian 1.15.0 or later.
2. Create `.obsidian/themes/Blue Archive/` inside your vault.
3. Copy the release attachments `manifest.json` and `theme.css` into that folder.
4. Select **Blue Archive** in **Settings → Appearance → Themes**.
5. Choose **Light** or **Dark** under **Base color scheme**.

To explore the theme separately, choose **Open folder as vault** and select **SCHALE Field Office**. Start with **Field briefing**. Four notes connect a two-student roster, a Canvas board, and a playable signal test. The vault includes the theme. To use its optional controls, install **Style Settings** by mgmeyers from Community plugins.

## Customize the workspace

The theme works on its own. If you use the **Style Settings** community plugin, open **Settings → Style Settings → Blue Archive**.

| Control | Effect |
| --- | --- |
| Academy colors | Choose SCHALE blue, Abydos teal, Gehenna red, or Trinity gold for links, section markers, tags, and file selection. The vault switcher shows the selected academy’s insignia. |
| Grid paper | Add a dot grid to Markdown views. |
| Readable line width | Set the note width from 32 to 72 rem when Obsidian’s readable line length is enabled. |
| Compact file explorer | Reduce the spacing between files and folders. |

## Dispatch and motion

Use a dispatch for a mission entry point. Its link opens an ordinary note. Operations links can open notes, Bases, or Canvas boards.

```markdown
> [!dispatch|shiroko] The second chime
> Shiroko has the timings. Aris is ready for playback.
>
> [[Bench test|Start bench test]]

> [!operations] Operations
> - [[Student directory.base|Student directory]]
> - [[Signal route.canvas|Signal board]]
```

Shiroko also appears on the new-tab screen. Menus and in-app dialogs enter over 180 ms. Action buttons compress on press. The theme respects the system’s reduced-motion preference.

The character artwork is from Blue Archive and is included locally for offline use. Asset sources are [Shiroko’s portrait](https://schaledb.com/images/student/portrait/10010.webp), [Shiroko’s card](https://schaledb.com/images/student/collection/10010.webp), and [Aris’s card](https://schaledb.com/images/student/collection/10015.webp).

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

Use `[!mission]` for checklists and `[!schale]` for references. Obsidian’s usual fold markers work with both. Nest student and Sensei replies inside a MomoTalk callout to display a conversation.

```markdown
> [!momotalk] MomoTalk
> > [!student] Shiroko
> > Sensei, are you free after lessons?
>
> > [!sensei] Sensei
> > See you at the station.
```

## Verification

The workspace screenshots show an ordinary note in Obsidian 1.15.1. The field briefing screenshots show the example vault’s custom callouts. Desktop checks covered the ribbon, file icons, folder expansion, grouped cards, table headings, syntax highlighting, and keyboard selection in the quick switcher and command palette. The briefing also opened at a 390-pixel desktop viewport. Native mobile behavior remains unverified.

## License and artwork

The original theme code uses the [MIT License](LICENSE). Game artwork and supplied scenery have separate rights. See the [artwork credits](ARTWORK.md).
