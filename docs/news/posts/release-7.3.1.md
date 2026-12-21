---
title: Version 7.3.1 Released
date: 2026-10-15
authors:
  - eduardo
tags:
  - release
  - widgets
---

**CsoundQt 7.3.1** improves widget-panel editing and graph control, and smooths
out several panel, theme and notification interactions.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.3.1>.

## More flexible widget editing

- Edit-frame colours are configurable in **Settings → Widgets**, and widgets
  can be resized from either the top-left or bottom-right corner.
- Locked widgets have a distinct dotted frame and are skipped by rubber-band
  selection and Select All.
- **Escape** clears the selection, and **Enter** opens the properties dialog
  for a single selected widget.
- Widgets can be locked to make editing GUI panels easier: a locked widget
  cannot be moved or mass-selected. A locked widget is recognised by its
  dotted frame.

![Widget edit frames](../../images/v7.3.1-widget-edit-frames.png)

## Widgets can be disabled

Any widget can be turned on or off at runtime with:

```csound
outvalue "<widgetname>/enabled", 1 or 0
```

For example, the Audio MIDI Test disables widgets for channels that are not
available.

## Keyboard-centred widget navigation

Press `Ctrl+<direction>` to move to the widget in that direction. Widget
panels are now much more comfortable to lay out without the mouse.

<video controls preload="metadata" style="width:100%; max-width:960px;">
  <source src="/videos/v7.3.1-keyboard-navigation.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Graph controls as methods

Graph widgets support property-style commands such as:

```csound
outvalue "graph1/findfft", "asig"
```

The available methods are `findfft`, `findaudio`, `findtable`, `freeze` and
`peakchannel`. They act immediately and are not saved as widget settings. The
old graph `@` commands (`@set`, `@find`, `@freeze`, `@showPeak`, `@getPeak`)
have been removed.

## Fixes and improvements

- Widget property messages can identify a widget by its **Name** as well as by
  its channel, even when channels are shared.
- Labels no longer change in response to values sent to their channel, while
  displays retain value updates and show descriptions as tooltips.
- Dark themes: the Table Editor and Virtual Keyboard Quick Controls now use the
  application palette, fixing unreadable text.
- Docked Widgets and Help panels hide their title bars and offer Float/Dock
  from the context menu.
- Reloading an unchanged file shows a transient notification instead of a
  modal dialog.
- Examples were refreshed for the current widget format and graph methods,
  including AudioMidiTest, Hello World, VUMeter and the Spectrum Analyzer.

## Getting CsoundQt 7.3.1

Download the binaries from the
[v7.3.1 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.3.1).
The complete changelog is in the
[v7.3.1 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.3.1.md).
