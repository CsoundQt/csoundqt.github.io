---
title: Version 7.3.0 Released
date: 2026-10-14
authors:
  - eduardo
tags:
  - release
  - widgets
  - editor
---

**CsoundQt 7.3.0** makes widget panels look the same on every platform by
bundling a curated set of open source fonts, adds **Copy Style / Apply Style**
for widgets, a new **VUMeter widget**, a drag & drop menu for non-Csound files,
a unified panel focus system, spaces-for-tabs editor support and a safer
**0dBFS fallback** setting.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.3.0>.

## Bundled, platform-independent widget fonts

A widget panel now looks the same regardless of which fonts are installed on
the machine. CsoundQt ships **11 font families** under the SIL OFL 1.1 license:
Sans (Liberation Sans, Noto Sans, Inter, Source Sans 3, IBM Plex Sans), Serif
(Liberation Serif, IBM Plex Serif, Source Serif 4) and Mono (Liberation Mono,
IBM Plex Mono, JetBrains Mono). The files and their licenses are embedded as Qt
resources.

- The widget font picker is limited to these families, with each entry shown in
  its own typeface and the closed box previewing the current selection. Editor,
  console and configuration fonts can still be any system font.
- Existing widget fonts are normalized to a bundled family. Well-known
  equivalents are mapped silently, for example Arial/Helvetica → Liberation
  Sans, Times New Roman → Liberation Serif, Courier → Liberation Mono.
- Files using a font that is not bundled get a transient notification instead
  of a modal dialog.

![Bundled widget font picker](../../images/v7.3-widget-fonts.png)

## Copy Style / Apply Style

Right-click a widget → **Copy Style** stores everything that defines its look
in a per-widget-type clipboard. **Apply Style** is offered on widgets of the
same type and can apply the stored style to a whole multi-selection at once.

## VUMeter widget

A new flexible peak-meter widget is available, with a
`C Widgets/VUMeter_Widget.csd` example. The AudioMidiTest example was updated
to use it as well.

![VUMeter widget](../../images/v7.3-vumeter-widget.png)

## Drag & drop onto the editor

Dropping `.csd`, `.udo` or `.orc` files opens them as before. Anything else
offers a menu at the drop point to:

- insert an absolute or relative path (quoting-aware);
- read a soundfile as `ftgen` (in the orchestra global code or at the cursor)
  or as a score table at the top of the score, using the next free table
  number.

## Panel focus system

The status bar shows which panel holds keyboard focus
(`[Editor]`/`[Widgets]`/`[Help]`/`[Inspector]`/`[Console]`/`[HTML]`/`[CodePad]`)
with a brief fading outline flash. Focus actions (`Ctrl+0`…`Ctrl+3`) jump to
editor, widgets, help and inspector, and a single checkable **Maximize Panel**
action (`Alt+Ctrl+M`) replaces the four per-panel fullscreen actions.

## Editor

- **Spaces instead of tabs**: new settings for inserting spaces instead of tabs
  and spaces per tab, honored by Tab/Shift+Tab, auto-indent and indent actions,
  plus **Edit → Convert Tabs to Spaces**.
- **Insert Opcode**: a dedicated opcode list with search bar, duplicate opcodes
  removed, extended opcode-under-cursor detection and a filter in the keyboard
  shortcut list.

![Insert Opcode action](../../images/v7.3-insert-opcode.png)

- **0dBFS fallback**: the old combo is replaced by a **Fallback 0dBFS = 1.0**
  checkbox. Checked passes `--0dbfs=1` only when the document does not set
  `0dbfs` or `--0dbfs=` itself.

## Widget editing

Every widget gains a persisted `enabled` flag, configurable label/display
padding, label-only lock, Shift-drag rubber-band selection from widget frames,
Alt-click cycling through overlapping widgets, Tab traversal, Ctrl+arrow
directional navigation and stacking shortcuts.

![Widget editing](../../images/v7.3-widget-editing.png)

## Improvements and fixes

- Autocomplete positions correctly relative to the viewport, flips above the
  cursor near the screen edge, scrolls when capped, and no longer fires on
  paste or inside string literals.
- Undo/redo during performance is safe: geometry steps move widgets in place
  and nothing is deleted while Csound is running.
- Fixed a crash when writing to a channel after a widget was deleted, latched
  button flicker on mouse release, and duplicate Recent files entries.
- Inspector navigation fixes, correct initial widget-panel geometry, and the
  legacy MacCsound (`io*`) widget format was removed.

## Getting CsoundQt 7.3.0

Download the binaries from the
[v7.3.0 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.3.0).
The complete changelog is in the
[v7.3.0 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.3.0.md).
