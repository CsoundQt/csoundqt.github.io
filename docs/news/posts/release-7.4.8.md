---
title: Version 7.4.8 Released
date: 2026-11-28
authors:
  - eduardo
tags:
  - release
  - widgets
---

**CsoundQt 7.4.8** focuses on widgets and spectrum displays. It adds an **Image**
widget and two spectrum widgets, lets a document's widget panel live in its own
window, reworks the virtual keyboard and makes widget panels much more
keyboard-friendly. The obsolete Python/EventSheet scripting stack is gone.

The source and binaries can be downloaded from:
<https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.8>.

## Images in widget panels

The new **Image** widget displays static pictures in a widget panel. It behaves
like a label: it has no Csound channel, is addressed by widget Name only, does
not appear in presets and is click-through during performance.

- The picture keeps its aspect ratio when scaled to the widget; the properties
  dialog opens automatically when the widget is created.
- The path can be relative to the document, and the file can be embedded in
  the `.csd`.
- SVG and SVGZ files are rendered as vectors at the current widget size and
  device pixel ratio, so they stay sharp when enlarged.

![Image widget](../../images/v7.4.8-image-widget.png)

## Spectrogram and Spectrograph widgets

Two new widgets analyze a named Csound audio channel in CsoundQt:

**Spectrogram** shows a scrolling time/frequency image with an FFT size of
512–8192, update frequency of 1–30 Hz, Hann/Hanning/Kaiser windows,
configurable frequency and dB ranges, and Viridis, Magma, Inferno, Plasma,
Grayscale or Hot colormaps. Clicking selects a peak and shows its frequency,
note name and cent deviation. History spans 1–60 seconds (default 10). Drag to
pan both axes, scroll to pan frequency/time (or Shift+scroll for time),
Ctrl+scroll to zoom time and Ctrl+Shift+scroll to zoom frequency.

![Spectrogram widget](../../images/v7.4.8-spectrogram.png)

**Spectrograph** shows the current magnitude spectrum instead, with selectable
background, foreground and axis/grid colours, configurable FFT size, update
rate, window, frequency/amplitude ranges and `line`, `fill`, `step` or
`step-filled` rendering modes. It supports pan/zoom from mouse, scroll and
keyboard, double-click view reset and an optional **Peak Channel** that
receives the nearest peak frequency while the mouse is pressed.

![Spectrograph widget](../../images/v7.4.8-spectrograph.png)

The old **Graph** widget is deprecated: it remains available from the palette
and context menu for existing documents, but no longer appears in the edit-mode
toolbar. Scopes also gained a **Source** menu (Output Channel or Named
Channel), configurable foreground and grid colours, an optional ruler, a
channel-overlay toggle and default antialiasing.

![Scope properties](../../images/v7.4.8-scope-properties.png)

## Detachable widget windows and Kiosk mode

- **Detach as Window** moves a document's live widget layout into its own
  top-level window, preserving values and channel bindings. A detached window
  stays visible when switching document tabs; **Attach as Panel** returns it to
  the dock.
- **File → Switch to Kiosk mode** converts the current editor tab into a
  widget-only top-level window using the live buffer, including unsaved
  changes. **Switch to Normal Mode** recreates the editor tab.

## Rebuilt virtual keyboard

The virtual keyboard has compact flat rotary CC knobs, eight keyboard layouts
(US, French, German, Spanish, UK, Italian, Swiss and Nordic), adaptive octave
count based on available width, MIDI note numbers above every C, Shift-click
sustained notes and an optional **Click→Velocity** mode. Layout, channel,
velocity, octave and click-position velocity are remembered between sessions.
A bug where CC controls sent the controller number as both controller and value
was fixed.

![Virtual keyboard](../../images/v7.4.8-virtual-keyboard.png)

## Keyboard-first widget control

- Buttons and checkboxes have a **Shortcut** field in their properties dialog,
  stored in the `.csd` and settable through
  `outvalue "<channel>/keyboardShortcut", "Shift+A"`.
- Buttons have a **Press Time** value next to Latch so external activation
  gives the same visual feedback as a click, and reserved channels such as
  `_Play`, `_Stop`, `_Pause` and `_Render` work for any button type.
- A focused widget shows corner brackets during performance (configurable in
  **Settings → Widgets → Focus Indicator**). Tab/Shift+Tab cycle focus among
  panel widgets, Shift+click focuses without activating, and `+`/`-`, arrow
  keys and Enter operate focused widgets.

![Focus indicator](../../images/v7.4.8-focus-indicator.png)

## Widget dialogs and presets

- **Presets** now have a name-based **Presets** dialog with Manage, New, Update,
  editing, deletion and undo (`Ctrl+Z`/`Cmd+Z`).
- Sliders gain **Step** values for discrete rest states; knobs replace
  *Integer* with a **Format** menu (Auto, Int, 3/4/5 Digits); checkboxes are
  square with an optional flat **Circle**.
- Labels can render Markdown, support locking and background opacity; displays
  keep their descriptions as tooltips.
- Scroll Number gets an optional Max/MSP-style triangle prefix.
- Table plots gained faster pan/zoom, configurable axis/grid colours and much
  faster wide line/filled/bar drawing. Waveforms gained Shift+drag selection
  with `selection` channel access and a **Selection Changed Instrument**.
- Property dialogs are reorganised into Geometry, Value, Appearance, Prefix,
  Widget and MIDI groups. Widget toolbar toggle moved to **View → Widget
  Toolbar**.

![Scroll Number prefix](../../images/v7.4.8-scroll-number.png)

## More improvements

- **Crash recovery** offers to restore documents that were being played after
  an abnormal exit, including widgets and presets.
- Playback fixes: 0dBFS defaults to 1 unless a document asks for 32768;
  `_Play` works from any button type; widget play/stop actions survive tab
  switches and undo/redo.
- Translations were refreshed: German and Spanish are fully translated; French,
  Italian, Portuguese, Russian, Turkish, Persian, Finnish and Korean were
  updated.
- The obsolete Python/EventSheet scripting support was removed.
- Examples include new **Spectrogram** and **Spectrograph** examples, a new
  *Spectrum Analyzer2* and a FLAC-compressed example set. *Pipe Synth* was
  optimized with a lower-CPU example (~25% of one core instead of ~150% for ten
  voices).
- Plugin manager: risset runs in a uv-managed Python, version is passed via
  `LIBCSOUND_VERSION`, requires risset 4.1.3+, offers **Reinstall risset** when
  needed and a **Diagnostics** action.

## Getting CsoundQt 7.4.8

Download the binaries from the
[v7.4.8 release page](https://github.com/CsoundQt/CsoundQt/releases/tag/v7.4.8).
The complete changelog is in the
[v7.4.8 release notes](https://github.com/CsoundQt/CsoundQt/blob/csoundqt7/release_notes/Release%20notes%20v7.4.8.md).
