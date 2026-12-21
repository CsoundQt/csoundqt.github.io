---
title: CsoundQt 7.5.0 Alpha 3 Released
date: 2026-12-18
authors:
  - eduardo
tags:
  - release
  - alpha
  - widgets
---

**CsoundQt 7.5.0-alpha3** is the third alpha preview of CsoundQt 7.5.0. It adds
PVS support and new point rendering modes to the Spectrograph, a widget
property browser and widget transforms, opcode-signature lookup and a reworked
Insert Opcode panel, a new Widgets menu with Preset Manager access, editor
channel-name autocompletion for widget properties, live carriage-return console
updates, and numerous widget, help, example and stability fixes.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/7.5.0-alpha.3>.

## Spectrograph, PVS and rendering

- The **Spectrograph** can display a **PVS (f-signal) channel** as well as an
  audio channel. In PVS mode it reads the PVS frame directly (sent via `pvsout`)
  and supports **Points** and **Gaussian Hull**, showing the real frequencies of
  each bin.
- **Gaussian Hull** draws an optimized summed Gaussian outline and fill over
  the spectrum with configurable **Gaussian Width**. Points have configurable
  **Point Radius** and **Point Opacity**. Render modes are restricted according
  to whether real frequencies are used.
- Added the `Spectrograph_PVS_Widget.csd` example.

![Spectrograph displaying a PVS channel](../../images/v7.5.0-alpha3-spectrograph-pvs.png)

## Widgets and property editing

- A new **widget properties browser** (Show Properties) displays abbreviated
  types (`int`, `str`, `bool`), the current value of each property and
  editable checkboxes for boolean properties.
- Reworked, more compact **Button**, **Slider** and **Knob** property dialogs
  with grouped Appearance controls, a wider font selector, and button Baseline
  moved into Text.
- New context-menu widget transforms:
  - Spinbox ↔ ScrollNumber
  - Controller → Slider
  - Label → Text Browser
- Copy/paste can remap UUIDs across files; panel-focused Copy, Cut and Paste
  use the panel edit history.
- Sliders gain double-click value entry and dedicated Value/Appearance controls.
  ScrollNumber **Step** and **Resolution** are separate, with existing panel
  migration.
- Spinbox editing improvements: Escape returns focus, arrow keys preserve
  selection and typing replaces the value cleanly.
- Labels support bold text; VU meter painting is faster through cached
  rulers/gradients and dirty-region updates; Scope and ruler zoom calculations
  were corrected.
- Sliders, spin boxes and other widgets no longer cause shutdown crashes from
  late `stop()` calls, and latched button state is persisted in panel XML.

## Console, zoom and panel workflow

- **Console** output is now terminal-like: `\r` returns to column 0, following
  characters overwrite the current line in place and incomplete lines render
  live. Status updates such as `printsk("\r%03d dB ...", ...)` are visible
  without waiting for a newline.
- The Console widget has configurable font and colours with theme-aware
  defaults and keeps messages when restyled or zoomed.
- A new **Widgets** menu collects widget-panel actions: Name Overlay, Toolbar,
  Zoom In/Out, Reset Zoom, Properties, **Preset Manager**, Dock/Undock, Edit
  Mode, Add Widget and MIDI Learn. Wrap Lines and Show Line Numbers moved to the
  Edit menu.
- **Dock / Undock Widgets** (`Ctrl+T, D`) detaches the current panel into a
  scroll-area window and docks it back. Widget-Only mode ignores `Ctrl+E`,
  disables editing there and restores editor focus/state on return.
- **Zoom In / Zoom Out / Reset Zoom** apply to the focused target: editor, code
  pad, docked console or widget panel. Editor, code-pad and console
  magnification is session-only and leaves configured base font sizes
  untouched. `Ctrl+wheel` chooses its target at gesture start.
- **Preset Manager** is available from the Widgets menu and through the new
  reserved button channel `_PresetManager`.
- Widget channel fields autocomplete literal channel names from the document's
  Csound code; button channel fields also suggest reserved channels
  (`_Browse`, `_Browse1`, `_Browse2`, `_SaveBrowse`, `_Locate`, `_Play`,
  `_Pause`, `_Stop`, `_Render`, `_MBrowse`, `_PresetManager`).
- Opening a plain `.csd` without widgets no longer creates or saves a default
  `<bsbPanel>` block; the panel is created only when the first widget is added.
- The Button Property placeholder reads `<name>/<boolproperty>` with clearer
  wording explaining that it works even when Csound is not running.

## Opcode reference, Insert Opcode and help

- Added **Query Opcode Signatures**, backed by `csoundNewOpcodeList()`, to
  inspect the actual runtime opcode catalogue; its cache refreshes when the
  plugin manager changes plugins.
- Improved **Insert Opcode** panel:
  - opcode descriptions and expandable runtime variants;
  - full search across descriptions and signatures with relevance sorting;
  - persistent Lines/Full controls;
  - Tab expands one opcode and Shift+Tab folds it;
  - Opcode Help for the selected opcode.
- Added **Settings → General → Focus Help Panel after help action** (default on),
  so help requested from Insert Opcode keeps focus where you are working.
- Help pages load asynchronously on a worker thread, with pending loads
  cancelled on navigation and the manual preloaded only when the Help dock is
  active.
- Fusion-style flat scrollbars are applied consistently through a global event
  filter, and the Settings dialog layout was tidied.

## Examples and platform integration

- Broad modernization of bundled examples to Csound 7 syntax and cleaner
  Csound code, including Live Collection, FLOSS Manual, McCurdy Modulation,
  Reverb and sample examples. Some obsolete examples were removed.
- Updated `AudioMidiTest.csd`, button templates and widget examples for current
  widget styling and geometry.
- The desktop file name is set on the application, so Wayland compositors
  match the window with the desktop entry and show the correct icon.

## Getting CsoundQt 7.5.0-alpha3

Download the alpha binaries from the
[7.5.0-alpha.3 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/7.5.0-alpha.3).
The complete changelog is in the
[7.5.0-alpha3 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.5.0-alpha3.md).
