---
title: Version 7.4.1 Released
date: 2026-10-21
authors:
  - eduardo
tags:
  - release
  - editor
  - themes
---

**CsoundQt 7.4.1** reworks panels and their shortcuts, separates editor syntax
themes from the application colour theme, adds user-definable syntax themes
and a **Go to Source** action, and brings a long list of editor, help and
playback improvements.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.1>.

## Panels and shortcuts

- **Ctrl+T followed by a key** toggles a panel: `E` for the editor, `W` for
  Widgets, `H` for Help, `I` for Inspector and `C` for the Console. View menu
  entries are toggles whose checked state follows visibility.
- The Widgets tab now comes before Help, matching the focus shortcuts (`Ctrl+1`
  Widgets, `Ctrl+2` Help). **Insert Opcode** is `F2`.
- The editor and dock column keep their share of the window when resizing, and
  the virtual keyboard keys fill their window when it is resized.
- Toolbars can be locked by right-clicking them.

## Editor themes are data, and you can write your own

The syntax highlighting theme is no longer tied to the application colour
theme. **Settings → Editor** has an **Editor theme** dropdown (*auto*, *light*,
*dark*, *light classic*), so a light editor can be combined with dark chrome.

Themes are JSON files read from the user theme folder
(`~/.local/share/csoundqt/themes` on Linux,
`~/Library/Application Support/csoundqt/themes` on macOS,
`%LOCALAPPDATA%\csoundqt\themes` on Windows). A theme file only needs a name
and foreground/background colours; every other role falls back to its base
theme. **Duplicate** and **Open Themes Folder** beside the dropdown let you
copy and edit a theme without leaving the application.

## Go to Source

The editor can jump from a use of a name to the place where it is defined. The
action is in the Edit menu (`Ctrl+B`) and in the editor context menu, where the
name under the mouse is used. User-defined opcodes, named instruments, macros
and the struct types of Csound 7 are recognised; definitions inside comments
and strings are ignored.

## Editor and code intelligence

- The autocomplete menu width and maximum number of visible rows are
  configurable in **Settings → Editor** (default 20 rows). Local variable
  suggestions are limited to the instrument or opcode under the cursor.
- Context-aware completion offers instrument names for `schedule` and widget
  channel names inside `chnget`/`chnset`.
- **Channel highlighting** has four modes (Never, Cursor only, Mouse only,
  Full), and editor lines that reference a widget's channels can be marked or
  pinned.
- One character-based **Tab Size** replaces the old pixel Tab Width and
  Spaces per Tab pair.
- **Find/replace** stays in its bar: Tab/Shift+Tab cycle its controls and
  Enter selects the next match.
- Csound 7 syntax is highlighted, including UDO signatures, `for … in … do`,
  `switch`/`case`/`default`/`endsw` and `struct` forms. Bracket pairs are
  background-highlighted again, with brackets inside strings and comments
  ignored.
- The opcode list follows the new mkdocs manual, with Csound 7 opcode names
  and old names kept as aliases.

## Help, playback and application

- The help panel can be zoomed with `Ctrl+wheel` and `Ctrl+plus`/`Ctrl+minus`.
  The manual reloads when its path changes in Settings, and `~` paths are
  expanded.
- **Playback runs what is in the editor**, also for read-only bundled
  examples. Playback copies live in a guarded session directory and can be
  recovered after a crash; temporary files open as unsaved documents.
- **Quit when all tabs are closed** is a new setting, and `--force-new` starts
  a second CsoundQt on purpose.
- A new logging system replaces the old Log file setting: **Settings →
  Environment** has *Log debug info* and an *Open log* button, useful on
  Windows and macOS.
- The Qt **Widget Style** can be chosen in **Settings → Advanced**; styles
  that do not follow the application palette get CsoundQt's colour theme.
- Crash recovery copies include the complete CSD, widgets and presets.
- The Examples menu is found again in out-of-tree/development builds.

## Removed or changed

- **Python support is gone**, along with the Create App wizard/`<CsApp>`, the
  CsLADSPA section command and the code graph.
- Saving on run is off by default. Old pre-7 settings are no longer migrated.
- The obsolete *Tab key always indents* option was removed; Tab with no
  selection inserts a tab or the configured spaces, and Tab with a selection
  indents.

## Getting CsoundQt 7.4.1

Download the binaries from the
[v7.4.1 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.1).
The complete changelog is in the
[v7.4.1 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.4.1.md).
