---
title: Version 7.4.7 Released
date: 2026-11-16
authors:
  - eduardo
tags:
  - release
  - plugins
  - widgets
---

**CsoundQt 7.4.7** adds a complete plugin manager built on risset and automatic
detection of missing plugin dependencies. It also lets you create widgets by
dragging them from the edit-mode overlay and reorganizes the bundled examples.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.7>.

## Plugin manager

**File → Plugins...** opens the plugin manager. When risset is not available,
the window explains what risset is and offers **Install risset (plugin
manager)**, installing it into the user's CsoundQt data directory without
administrator rights.

Once risset is available, the window lists plugins that have a binary for the
current platform and Csound version. Each row shows the plugin name, installed
version, latest version, short description, an **Info** button for
`risset show` output and an upgrade column. Checking a row installs the plugin;
unchecking removes it; **Apply** or **OK** performs the changes.

- **Upgrades**: installed plugins with a newer compatible version get an
  upgrade checkbox, and an **All** row selects every available upgrade.
- **Update** runs `risset update`; **Update Documentation** runs
  `risset makedocs`, with collapsible output that remains available after an
  error.
- Risset 4 compatibility is built in. After plugins change, risset's
  `opcodes.xml` is regenerated and the editor's highlighter, completion data
  and opcode insert bar refresh without restarting CsoundQt.
- Risset's HTML manual is registered as a help search root when available.

![Plugin manager](../../images/v7.4.7-plugin-manager.png)

## Plugin dependencies

CSD files can declare required plugins in a TOML `plugins` array inside
`<CsMeta>`:

```text
<CsMeta>
plugins = ["klib", "else"]
</CsMeta>
```

When no declaration is present, CsoundQt detects plugin opcodes used in the
orchestra against a bundled opcode map. Detection ignores comments and strings,
lets UDOs shadow plugin opcodes and never treats variable names as opcodes.

A banner above the editor reports missing dependencies, naming each plugin and
up to three triggering opcodes with line numbers:

```text
Detected missing plugin klib, opcodes: dict_new (line 8)
```

**Install Plugins** opens the Plugins window in a filtered mode showing only
the missing plugins, already selected. If a dependency has no compatible
binary for the platform or Csound version, the banner offers **Manage
Plugins** instead. If risset itself is not installed, Manage Plugins opens the
full window to install risset first.

![Plugin dependency banner](../../images/v7.4.7-plugin-dependencies.png)

## Creating widgets by dragging

Widgets can be created by dragging an icon from the edit-mode create overlay
onto the panel. The new widget is centred on the drop point, while clicking the
same overlay button still creates the widget in the centre of the panel.

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.4.7-widget-drag.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Examples and application

- Bundled examples were reorganised into clearly named folders without the old
  letter prefixes: Getting Started, Csound 7, Widgets, Useful, Synths, Music,
  Miscellaneous, Live Collection, HTML5 Support and External Plugins.
- The Examples menu honours an optional `.order` file in any example folder.
- `External Plugins/CircularBuffer.csd` declares its `klib` and `else`
  dependencies in `<CsMeta>`.
- Menu icons exported to a desktop global menu carry their freedesktop icon
  names, so they follow the system icon theme.
- CsoundQt now starts cleanly on machines without a MIDI subsystem; missing
  MIDI is reported as a warning instead of aborting startup.

## Getting CsoundQt 7.4.7

Download the binaries from the
[v7.4.7 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.7).
The complete changelog is in the
[v7.4.7 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.4.7.md).
