---
title: Version 7.4.6 Released
date: 2026-11-14
authors:
  - eduardo
tags:
  - release
  - widgets
  - editor
---

**CsoundQt 7.4.6** brings the widget panel closer to a small GUI toolkit: flat
sliders, menus and checkboxes, Markdown and vertical text, display bold, widget
name overlays and a searchable New Widget palette. The editor gains a new
scanning pipeline, **Go to Anything**, embedded files, docstring help and
type-aware completion, while large documents and widget editing are
substantially faster.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.6>.

## Widget panel

**New Widget palette** — double-click the empty panel, press `N` while the
panel has focus in edit mode, or choose **Edit → Add Widget** to open a palette
with large icons, shortcut hints and arrow-key navigation. Widgets are created
at the mouse position, and an adaptive edit-mode toolbar sits at the right edge
of the panel.

![New Widget palette](../../images/v7.4.6-new-widget-palette.png)

**Flat sliders** have a self-painted style with configurable background,
border, foreground and fill colours, border width and radius, thumb width,
padding and roundness, thumb-only or filled display, nudge/jump background
clicks and exponential value mapping. A compact or full ruler can be shown with
linear or dB scales. Slider and VU meter now share the same `WidgetRuler`
implementation.

![Flat sliders](../../images/v7.4.6-flat-sliders.png)

**Flat menus** have a self-painted closed box and popup, configurable colours,
border width and radius, and font settings. The menu widget also gained string
methods:

- `invalue("<menu>/menuitems")` returns the item names.
- `outvalue "<menu>/menuitems", "a,b,c"` replaces them.
- `invalue("<menu>/getitem")` returns the selected item text.
- `outvalue "<menu>/setitem", "item"` selects an item by exact text.

![Flat menus](../../images/v7.4.6-flat-menus.png)

**More widgets**:

- Flat checkboxes with `x` or `full` marks, configurable colours, border
  radius/width and padding.
- Markdown labels rendered with Qt's built-in parser, switchable at runtime
  with `outvalue "<name>/textformat", "markdown"`.
- Displays with a Bold option.
- **Vertical text** for labels and displays (bottom-to-top or top-to-bottom),
  useful for narrow overlays on sliders and labels with little room. The
  orientation is saved as `<textorientation>` and can be changed at runtime with
  `outvalue "<name>/textorientation", "vertical-up"`.
- SpinBox **Show Arrows**, table plots with line width, line/bar/filled-line
  types, point markers, horizontal zoom/pan and sample-rate x-axis; graphs and
  scopes with configurable background colours and scope antialiasing.
- Widget names in tooltips and highlighting, and an edit-mode name overlay
  (`Ctrl+T, N`) showing the widget Name and channel as a badge.
- **Copy Style** now also stores width and height; **Apply Style and Geometry**
  applies appearance and size while keeping the destination position.
- Display printf-style **Format** fields, click-through labels/displays as
  overlays, Ctrl-click reset to initial values, and tidier property groups.

![Vertical labels](../../images/v7.4.6-vertical-labels.png)

## Editor and code intelligence

- **New scanning pipeline**: `CodeScan`, `IncludeCache` and `ScanService` parse
  the document and `#include` files, including preprocessor conditionals,
  guards, UDO signatures, instruments, structs, macros and local variable
  types.
- **Go to Source** jumps from a name to its definition in the current or an
  included file, covering opcodes, named instruments, macros, structs, include
  paths and variables.
- **Go to Anything** (`Ctrl+Shift+P`) is a fuzzy command palette over opcodes,
  instruments and score tags in the current document and its includes.
- **Inspector** updates are debounced, mark the instrument/opcode containing
  the cursor and list embedded files.
- **Autocomplete** scrolls, shows aligned columns, ranks opcodes by output
  type, completes local/global variables, widget channels and names in
  `invalue`/`outvalue`, `<name>/<property>` paths, include names and
  `CsOptions`.
- **Quick reference and docstrings**: `F1` opens a Quick Reference card for
  opcodes, UDOs and instruments. UDO and instrument docstrings render as
  Markdown in the help panel, with the first sentence in the status bar.
- **Type-aware editing**: Show Type, Show Occurrences, variable-type-aware
  highlighting and type-ranked completion.
- Editor line actions (Kill Line, Kill to End of Line, Duplicate Line, Move
  Line Up/Down), **Embedded Files** manager for `<CsFileB>` entries, and
  **Export to PDF** (`Ctrl+P`) replacing the system print dialog.
- `--readonly` opens a visible READONLY document; `--noeditor` opens a detached
  widget-only window.
- **Codepad** (formerly ScratchPad) uses the editor theme and highlights
  orchestra code.
- **Faster large documents**: rehighlighting suspends layout, reducing load time
  for a large file by a factor of 30; widget edit mode draws frames directly,
  reducing setup by a factor of 12.
- Smaller improvements: `F3` Find next, bracket pair background selection,
  automatic `endin`/`endop`/`od` closing, fractional editor font sizes and new
  *midnight*, *neon* and *paper* themes.

## Audio, MIDI and rendering

- **Realtime audio settings** now reflect the modules, devices and rates the
  installed Csound build can actually use; JACK ports are aggregated by
  client and unsupported modules are hidden.
- Channel setup can use the Device, an Override or the Orchestra, with explicit
  `nchnls`/`nchnls_i` and samples-per-cycle configuration.
- **Pre-play validation** reports an unavailable module/device or fixed-rate
  mismatch before Csound starts.
- **RtMidi** is the default and is built from the bundled submodule; a machine
  without a MIDI subsystem now starts CsoundQt without MIDI instead of
  aborting.
- Recording is always available. Render settings follow document Csound
  options, have a configurable Render Folder, show a progress bar and can pass
  `--nodisplay`; **Render History** lists rendered files in the session.
- Faster startup by caching audio devices and discovering Csound modules once
  per session.

## Application and settings

- The Settings dialog pages were reorganised with What's This help on every
  setting, and **Keyboard Shortcuts** is now the Shortcuts tab of Settings with
  conflict detection, default markers and per-scope shortcuts.
- Dock panels share title-bar handling, can hide docked titles and can be
  floated by dragging tabs. Tooltip delay is configurable.
- Icons are SVG with dark variants; session restore opens the previously
  selected file first; tab tooltips show full paths.
- Wayland: Qt Quick uses its software scene graph, so the virtual MIDI keyboard
  no longer slows down widget painting or leaves the main window inactive.

## Removed or changed

- The split editor view and its section actions were removed; a single editor
  remains. Printing was replaced by PDF export.
- The Python and XML editor modes were removed, `.udo` files cannot be run
  directly, and File → Switch orc/sco plus Convert to .csd cover the separate
  orchestra/score workflow.
- CMake is no longer maintained on the `csoundqt7` branch; qmake is the build
  system there.

## Getting CsoundQt 7.4.6

Download the binaries from the
[v7.4.6 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.6).
The complete changelog is in the
[v7.4.6 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.4.6.md).
