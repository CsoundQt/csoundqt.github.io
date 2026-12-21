---
title: Editor
---

You can find a short description of all Menu Items in the [Menu](csoundqt-menus.md) section of this documentation. This page focusses on some features of the CsoundQt Editor.

## Code completion

While you type, CsoundQt opens a completion popup after a few characters. The
popup lists opcodes with their arguments and output type (`:i`, `:k`, `:a`,
`:S`, `:pvs`, ...), variables in scope and other names that fit the current
context. It scrolls when there are more rows than fit, and the row height and
maximum width can be adjusted in the editor settings.

![code completion](../images/editor_complete_1.png)

Use the mouse or the arrow keys (and PageUp/PageDown) to select an entry, then
press **Enter** or **Tab** to insert it. **Esc** closes the popup; continuing to
type keeps it open and filters the list. Completion starts automatically after
three characters — **Ctrl+M** (or *Edit > Autocomplete*) also opens it for a
shorter prefix or on demand.

Autocomplete is aware of the surrounding code:

- Local variables are offered only from the instrument or opcode block that
  contains the cursor; `@global` variables are available everywhere.
- If you are assigning the result to a variable whose type is known (`asig` or
  `value:k`), opcodes returning that type are ranked first.
- The selected name is inserted without its full signature, so you can fill in
  the arguments yourself.

### Context-aware completion

In several places completion switches to a fixed set of suitable candidates
instead of opcode names:

- **Widget channels.** Inside `chnget`, `chnset`, `invalue` or `outvalue`, the
  first string argument completes to the channels and widget names of the
  current document's widget panel (and to literal channel names found in the
  code):

  ![channel name completion](../images/editor_complete_channels.png)

- **Widget properties.** After typing the `/` in an `invalue`/`outvalue`
  address, the popup lists the properties of that widget, together with their
  type and description. The resulting address is `"channel/property"` or
  `"widgetName/property"`:

  ![widget property completion](../images/editor_complete_properties.png)

- **File paths.** A double-quoted string that starts with `./`, `../`, `/` or
  `~/` completes directories and sound files, relative to the document's
  directory (or the absolute path you typed). Completing a directory keeps the
  popup open so the next path segment can be completed as well:

  ![path completion](../images/editor_complete_paths.png)

- **Instrument names.** After `schedule` or `schedulek`, the first argument
  offers the named instruments in the document. In the unquoted function form
  it also offers string variables in scope:

  ![instrument name completion](../images/editor_complete_schedule.png)

- **Command-line options.** Inside `<CsOptions>`, long options after `--`,
  real-time options after `-+`, and `--env:` environment variable names are
  completed. A quoted path after `--env:VAR=` completes like a file path.

### Code completion with include files

In `#include` directives, completion lists the files that can be included:
`.udo`, `.inc`, `.csd`, `.txt`, `.orc` and `.sco` files. It searches the
document's directory first, then the configured include paths (CsoundQt's
`INCDIR` setting and the document's own `--env:INCDIR`), then the working
directory. Both `#include "file"` and `#include <file>` forms are supported.

![include file completion](../images/editor_complete_includes.png)

The editor's scanner follows `#include` directives, so the definitions from
included files also take part in code completion, syntax highlighting,
**Go to Source**, **Go to Anything** and the Inspector.

## Insert Opcode and opcode signatures

*Edit > Insert Opcode* (**F2**) opens a searchable opcode panel at the top of
the editor. Type part of an opcode name to filter the list; each row shows the
opcode name and its description. Enable **Full** to search descriptions and
runtime signatures as well, and use **Lines** to choose how many rows are shown.
The panel is backed by Csound's runtime opcode catalogue, so plugin opcodes are
included.

![Insert Opcode panel with variants](../images/editor_insert_opcode_1.png)

Opcodes with several overloads have expandable variant rows. With an opcode row
selected, **Tab** expands its variants (for example the audio and control-rate
signatures of `linseg`) and **Shift+Tab** folds them again. Press **Enter** to
insert the selected opcode at the cursor, **Esc** to close the panel, and
**Shift+F1** to show the manual entry for the selected opcode.

To browse the complete runtime signature list in a separate window, use
*Edit > Query Opcode Signatures* (**Ctrl+H, S**). Type in the filter field to
narrow the list; **Enter** or a double-click on a signature inserts that opcode
at the editor cursor.

![Query Opcode Signatures](../images/editor_opcode_signatures_1.png)

## Go to Anything

*Edit > Go to Anything* (**Ctrl+Shift+P**) opens a command-palette style bar at
the top of the editor. It lists the user-defined opcodes, named instruments and
the `<CsScore>` tag in the current document and in its included files. Entries
from included files show their file name and line number.

![Go to Anything](../images/editor_goto_anything_1.png)

Start typing to filter with fuzzy matching — the letters only have to appear in
order, so `dmf` can match `demoFilter`. Press **Enter** to jump to the selected
entry (opening an included file if necessary), or **Esc** to close the bar.

## Go to Source

*Edit > Go to Source* (**Ctrl+B**) jumps from the name under the cursor to its
definition. It recognises user-defined opcodes, named instruments, macros,
structs, include paths and variables. Definitions in an included file open that
file at the right line. The editor context menu offers the same action for the
name under the mouse.

![Go to Source: call site](../images/editor_goto_source_before.png)

After **Go to Source**, the cursor is placed on the definition:

![Go to Source: definition](../images/editor_goto_source_after.png)

Use *Edit > Go Back* (**Alt+Left**) to return to the previous position.

## Show all occurrences of word

*Edit > Show all occurrences of word* (**Ctrl+Shift+A**) highlights every
whole-word occurrence of the identifier under the cursor (or of the selected
identifier) within the current instrument or opcode. This makes it easy to see
where a variable or opcode result is used and modified. **Esc** or moving the
cursor clears the highlights.

![show all occurrences](../images/editor_occurrences_1.png)

## Highlight the widget for a channel

Widgets and Csound code are connected by channel names. When the cursor is
inside a quoted channel literal in the editor — for example in
`chnget "frequency"` or `outvalue "frequency/color"` — CsoundQt outlines the
widgets in the widget panel that use that channel. With the *Channel highlight
mode* setting in the editor configuration set to *Full* or *Mouse only*, it is
also shown when hovering a channel literal with the mouse.

![widget highlighted from editor channel](../images/editor_channel_highlight_1.png)

The action **Highlight Widgets for Channel** (**Ctrl+Shift+H**) performs the
same lookup explicitly for the channel at the cursor; it is available in the
keyboard shortcuts list. Clicking in the panel or pressing **Esc** clears the
outline. In the opposite direction, selecting a widget and using **Highlight
Selected Widget Channels** (**Ctrl+Shift+J**) marks the editor lines that
reference that widget's channels (and widget name); the widget context menu
also offers *Highlight Widget Channels*.

## Inline find bar

CsoundQt 7 replaces the old find-and-replace dialog with an inline floating
find bar: incremental matching, automatic wrap-around, highlighting of all
matches, and jumping between matches. Open it with *Ctrl+F* (find next/previous
with *Ctrl+G* / *Shift+Ctrl+G*).

![inline find bar](../images/editor_find_1.png)

## Other editor features

- Auto-reload when the file changes on disk; open files by drag & drop.


## Csound Help

Selecting *Help > Show Opcode Entry* (or Shift+F1) shows the manual page for the opcode
under the cursor or the nearest opcode in the line

The manual viewer supports whole-manual search, a find box, history, zoom and text selection.
You can also find a short info about the opcode at the bottom of the Editor's panel.


## Inspector

When you click on the *Inspector* button (or *View > Inspector*), you get a panel which is quite useful for extended Csound code:

![inspector](../images/editor_inspector_1.png)

You can navigate easily to any part of the code, or in the score.


## Recompile live / evaluate code

Since Csound 6, it is possible to change any instrument definition while Csound is running. CsoundQt provides an easy way of recompiling, and can also evaluate code against a running instance (live code evaluation) plus a Scratch Pad. This be your Csound code:

```csound

instr 1
  if metro(1) == 1 then
     schedulek(2, 0, 1)
  endif
endin
 
instr 2
  prints "Hello\n"
endin

schedule(1, 0, 20)
```

Run this code and change the print statement in instrument 2. Nothing will happen, as Csound needs a 
command to recompile instrument 2. Now place the cursor anywhere in instrument 2, go to the 
Edit menu, and select *Evaluate Section/Line*. You will see a message in the console: "Csound code evaluated.", 
and after this message you will see the new printout.

