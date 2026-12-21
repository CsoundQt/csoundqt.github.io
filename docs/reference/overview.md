---
title: Overview
---

CsoundQt is a frontend for [Csound](https://csound.com) featuring a highlighting editor with autocomplete, interactive widgets and integrated help. It is a cross-platform and aims to be a simple yet powerful and complete development environment for Csound.

> CsoundQt 7 requires **Qt 6** and **Csound 7**. 

![CsoundQt 7.2 main window (Fusion, dark theme) — editor on the left, widget panel on the right](../images/7.2-main-window-dark.png)

The main parts of CsoundQt are:

+ The [**Editor**](editor.md) which offers syntax highlighting, self-completion of opcode names and other parts of the code, optional split view including a spread-sheet like display of the score, an inline find bar, and the integrated Csound Manual with whole-manual search.

+ The [**Widgets**](widgets.md) panel, allows to create an interactive user interface with any number of widgets (sliders, knobs, vu meters, buttons) and live analysis views (spectrograph, spectrogram, scope, etc). Widgets communicate through csound channels, mainly via the `chnget` and `chnset` optocdes. Any widget property can be modified from csound with `outvalue "<channel>/<property>", value`.

+ The [**Help Panel**](helppanel.md) shows the integrated Csound Manual for the opcode under the editor cursor (*Shift+F1*), with whole-manual search, history, zoom and text selection. It also displays opcode quick-reference cards and Markdown docstrings for user-defined opcodes and instruments.
  
CsoundQt 7 is a major modernization: it runs on **Qt 6** and **Csound 7**, with a new panel and focus system, a reworked editor (inline find bar, Go to Source and Go to Anything, type-aware completion, user-editable syntax themes), an expanded widget toolkit (flat-styled widgets, bundled fonts, Spectrogram/Spectrograph and VUMeter widgets, animated properties, detachable widget windows and Kiosk mode), a rewritten Help panel, a plugin manager and a render manager

* [**Menu Short Reference**](csoundqt-menus.md): all menu items in short.  
* [**Configuration**](configuring-csoundqt.md): configuration settings
