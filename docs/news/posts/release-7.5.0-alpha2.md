---
title: CsoundQt 7.5.0 Alpha 2 Released
date: 2026-12-14
authors:
  - eduardo
tags:
  - release
  - alpha
  - widgets
---

**CsoundQt 7.5.0-alpha2** is the second alpha preview of CsoundQt 7.5.0. It
includes everything from the first alpha plus widget-panel scaling and zoom,
smoother panel editing, reworked slider/VU-meter geometry, new knob and button
controls, and many widget, rendering and example refinements. This is an alpha
build intended for testing.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/7.5.0-alpha.2>.

## Text Browser widget

A new read-only widget shows **Markdown** or **HTML** with native scrolling,
meant for documentation, help pages and longer explanations inside a widget
panel.

- Per-widget CSS stylesheet, links ignored or opened externally, and starting
  templates in the properties dialog.
- Content can be replaced at runtime with
  `outvalue "<name>/setmarkdown", "..."` or
  `outvalue "<name>/sethtml", "..."`.
- Fenced `csound` code blocks are syntax highlighted; inline and fenced code
  styles are independent.
- Font Size is the base for the whole document, including headings, lists,
  code and tables.

![Markdown in a Text Browser](../../images/v7.5.0-alpha2-textbrowser-markdown.png)

![Csound code in a Text Browser](../../images/v7.5.0-alpha2-textbrowser-csound.png)

## Tab Container widget

A new container groups widgets into tabs. Widgets stay ordinary panel widgets,
and the container records which tab each one belongs to.

- Tabs can be Left Aligned, Extend or Join; colours, bold flags, padding and
  border are configurable.
- Widgets belong to at most the topmost container that contains them. Dragging
  a container moves its members.
- In edit mode, clicking a tab switches pages, and widgets on inactive tabs do
  not show an edit frame.
- New containers default to the Extend style and 300×200 size.

![Tab Container widget](../../images/v7.5.0-alpha2-tab-container.png)

![Tab Container properties](../../images/v7.5.0-alpha2-tab-container-properties.png)

## Zoom: logical units, panel scale and zoom

Widget geometry, fonts and visual dimensions are now stored in one abstract
unit, the **csoundqt point** (`pt`); one point is one pixel at 100% scale.
Legacy pixel panels are converted once on load so old layouts look the same.

- **Settings → Widgets → Widget scale** (25–400%, default 100%) scales every
  open panel coherently, including fonts, borders, paddings, rulers, plot
  labels and edit frames.
- Panels can be zoomed in place with `Ctrl++`/`Ctrl+-` (10% steps) and
  `Ctrl+wheel` (proportional smooth steps anchored under the cursor).
- Per-panel **Zoom** is saved in `<bsbPanel>` as the startup magnification and
  multiplies with the global widget scale. The effective magnification is shown
  in the edit toolbar; clicking it resets zoom (`Ctrl+Alt+0` by default).
- **Enable Zoom while playing** (default off) prevents accidental zooming during
  performance.

![Widget scale setting](../../images/v7.5.0-alpha2-widget-scale.png)

![Zoom indicator in the edit toolbar](../../images/v7.5.0-alpha2-zoom-indicator.png)

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.5.0-alpha2-zoom1.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.5.0-alpha2-zoom2.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Rulers

Showing a ruler on sliders and VU meters used to change the size of the widget
itself. Now the rectangle always makes room for the ruler, which can be shown
compact or full, or hidden. Ruler label gaps, padding, tick lengths and minimum
tick spacing scale with magnification, and existing files are converted once on
load so widgets do not move or resize.

## Widgets and panel editing

- **Knobs** gain a **Step** value, **Value padding** and a **1 Decimal**
  format. Auto precision now derives from the width of the value range.
- **Buttons** gain the **Property** type, which sets another widget's boolean
  property while pressed or latched and works even when Csound is stopped — for
  example showing/hiding a Markdown Text Browser without any Csound scripting.
  Buttons also gain **Horizontal Align**.
- Widget name/channel badges are drawn by a panel-level overlay, extend outside
  narrow widgets and support the configurable peek chord, opacity and **Crisp**
  ProggyTinyTT text. Holding the peek chord (default **Alt+Shift**) shows
  widget channels, names and keyboard shortcuts.
- **Ctrl+arrow** panel navigation uses a consistent band/midpoint rule; **Align
  Left/Right/Top/Bottom** are configurable panel shortcuts (default
  `Ctrl+Shift+arrows`) enabled only in widget edit mode.
- **Alt+Enter** accepts the dialog which owns keyboard focus from any control;
  plain Enter remains available to multi-line fields.
- Waveform selection requests made before table/sample rate is readable are
  kept in seconds and survive stop/restart; Shift+drag selection works again.
- Moving widgets with the keyboard or align/distribute updates stored
  coordinates; distributing fewer than three widgets no longer locks the panel.
- Spectrogram colormap/range changes are recoloured in slices so
  `outvaluek "spec/colormap", ...` no longer stalls the GUI or causes xruns.

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.5.0-alpha2-name-overlay-peek.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.5.0-alpha2-colormap.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Csound interface, rendering and plugins

- The performed document's directory is passed to Csound as `CSQT_CSD_DIR`
  (`--env:CSQT_CSD_DIR=...`) for realtime play, widget-only play and renders.
  Relative command-line file names are resolved to absolute paths before being
  sent to a running instance over the local socket.
- **Rendering**: a dedicated **Render** dialog selects file type (WAV, AIFF,
  FLAC, CAF, WAV64), sample format, filename, sample rate, ksmps, optional end
  time and whether to disable displays. **Disable Sound Output** renders with
  `--nosound`; soundless renders appear in Render History with no sound file.
  The status bar shows per-tab progress, elapsed score time, file size, a Stop
  button and Render History; Render History offers locate, rename and reveal.
- The Plugins window checks PyPI for risset updates and offers **Upgrade
  risset** (`uv tool upgrade risset`); failed lookups stay silent.
- Autocomplete inserts only the selected name, never the full signature.

## Examples and developer tooling

- New `Translations` example category with translations of synthesis snippets
  from languages such as tpzl and SuperCollider.
- Added the **Knob** widget example, knob template and a refreshed AudioMidiTest
  layout.
- Removed obsolete examples (`Event_Panel.csd`, `Matrix.csd`, `Play Buffer with
  Looping.csd`, `Snippets Player.csd`, `String_Channels.csd`).
- All bundled panels were migrated to `<bsbPanel units="pt">`; native sliders
  were replaced by flat sliders and more examples were modernized to Csound 7.
- New `util/dev/migrate-widget-panels.py`, recursive slider migration,
  refreshed `src/opcodes.xml`, and expanded `--debug-ui-script` screenshot and
  test tooling.

## Getting CsoundQt 7.5.0-alpha2

Download the alpha binaries from the
[7.5.0-alpha.2 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/7.5.0-alpha.2).
The complete changelog is in the
[7.5.0-alpha2 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.5.0-alpha2.md).
