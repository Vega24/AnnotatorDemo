# Default keymap

This file is the **source of truth** for keyboard shortcuts (FR-KEY-02, INV-11). A build script (`scripts/gen-keymap`, added in WO-004) reads the tables below. It generates the default keymap and the in-app cheat sheet from them.

**Format rules (the script relies on them):** keep exactly four columns: `Action ID | Keys | Context | Req`.
- `Keys`: several alternatives are separated by ` / `.
- `Ctrl` means `Cmd` on macOS.
- `hold:` means the action is active only while the key is held down.
- `—` means there is no default key. The reason must be given in the Req column.

**Context:** `global` · `canvas` (the canvas has focus) · `drawing` (a shape is being drawn) · `selection` (at least one node is selected).

**Browser conflicts:** combinations that browsers reserve (for example `Ctrl+W`, `Ctrl+T`, `Ctrl+N`, `Ctrl+Tab`, and `Ctrl+1…9`/`Alt+1…8` for switching tabs) are never used (FR-KEY-03). WO-004 adds a Playwright check that every default key below can be captured in Chrome, Edge, and Firefox. Any key that fails is reported to the strategic layer. It is never replaced silently.

## Tools

| Action ID | Keys | Context | Req |
|---|---|---|---|
| tool.select | V | canvas | FR-DRAW-01 |
| tool.rectangle | R | canvas | FR-DRAW-02 |
| tool.polygon | P | canvas | FR-DRAW-03 |
| tool.polyline | L | canvas | FR-DRAW-04 |
| tool.circle | C | canvas | FR-DRAW-05 |
| tool.ellipse | E | canvas | FR-DRAW-06 |
| tool.point | K | canvas | FR-DRAW-07 |
| tool.hand | H | canvas | FR-DRAW-08 |
| tool.freehandPolygon | Shift+P | canvas | FR-DRAW-09 |

## Drawing

| Action ID | Keys | Context | Req |
|---|---|---|---|
| draw.finish | Enter | drawing | FR-DRAW-03 |
| draw.removeLastVertex | Backspace | drawing | FR-DRAW-03 |
| draw.cancel | Escape | drawing | FR-DRAW-00c |
| draw.constrain | hold:Shift | drawing | FR-DRAW-02/03 |
| draw.fromCenter | hold:Alt | drawing | FR-DRAW-02/05 |

## View

| Action ID | Keys | Context | Req |
|---|---|---|---|
| view.panHold | hold:Space | canvas | FR-VIEW-02 |
| view.fit | F / Shift+1 | canvas | FR-VIEW-03 |
| view.actualSize | Shift+0 | canvas | FR-VIEW-03 |
| view.zoomToSelection | Shift+2 | canvas | FR-VIEW-03 |
| view.zoomIn | = / + | canvas | FR-VIEW-03 |
| view.zoomOut | - | canvas | FR-VIEW-03 |
| view.toggleAnnotations | O | canvas | FR-OVL-02 |
| view.peekImage | hold:` | canvas | FR-OVL-02 |
| view.onlySelection | Shift+O | canvas | FR-OVL-04 |
| view.toggleCrosshair | X | canvas | FR-VIEW-06 |
| view.resetAdjustments | Shift+R | canvas | FR-IMG-05 |

## Selection and editing

| Action ID | Keys | Context | Req |
|---|---|---|---|
| select.deselect | Escape | canvas | FR-DRAW-00c |
| select.all | Ctrl+A | canvas | FR-EDIT-08 |
| select.sameLabel | Alt+A | selection | FR-EDIT-08 |
| select.next | Tab | canvas | FR-EDIT-05 |
| select.previous | Shift+Tab | canvas | FR-EDIT-05 |
| group.exitEntered | Escape | canvas | FR-GRP-05 |
| edit.delete | Delete / Backspace | selection | FR-EDIT-04 |
| edit.duplicate | Ctrl+D | selection | FR-EDIT-04 |
| edit.copy | Ctrl+C | selection | FR-EDIT-04 |
| edit.cut | Ctrl+X | selection | FR-EDIT-04 |
| edit.paste | Ctrl+V | canvas | FR-EDIT-04 |
| edit.nudgeLeft | ArrowLeft | selection | FR-EDIT-02 |
| edit.nudgeRight | ArrowRight | selection | FR-EDIT-02 |
| edit.nudgeUp | ArrowUp | selection | FR-EDIT-02 |
| edit.nudgeDown | ArrowDown | selection | FR-EDIT-02 |
| edit.nudgeLeft10 | Shift+ArrowLeft | selection | FR-EDIT-02 |
| edit.nudgeRight10 | Shift+ArrowRight | selection | FR-EDIT-02 |
| edit.nudgeUp10 | Shift+ArrowUp | selection | FR-EDIT-02 |
| edit.nudgeDown10 | Shift+ArrowDown | selection | FR-EDIT-02 |
| edit.bringForward | Ctrl+] | selection | FR-EDIT-06 |
| edit.sendBackward | Ctrl+[ | selection | FR-EDIT-06 |
| edit.bringToFront | Ctrl+Shift+] | selection | FR-EDIT-06 |
| edit.sendToBack | Ctrl+Shift+[ | selection | FR-EDIT-06 |
| edit.rename | F2 | selection | FR-LBL-03 |
| edit.disableSnapHold | hold:Alt | canvas | FR-EDIT-07 |
| group.group | Ctrl+G | selection | FR-GRP-01 |
| group.ungroup | Ctrl+Shift+G | selection | FR-GRP-02 |
| history.undo | Ctrl+Z | global | FR-HIST-01 |
| history.redo | Ctrl+Shift+Z / Ctrl+Y | global | FR-HIST-01 |

## Labels

| Action ID | Keys | Context | Req |
|---|---|---|---|
| label.slot1 … label.slot9 | 1 … 9 | canvas | FR-LBL-02 |
| label.slot10 | 0 | canvas | FR-LBL-02 |
| label.quickPicker | Q | canvas | FR-DRAW-00e |

`label.slotN` applies the label with project hotkey `N` to the selection. When nothing is selected, it sets the active label. Attribute hotkeys defined in a label class (FR-LBL-06) must not clash with this table. The taxonomy editor rejects a clash.

## Images and saving

| Action ID | Keys | Context | Req |
|---|---|---|---|
| image.previous | A / PageUp | global | FR-QUEUE-02 |
| image.next | D / PageDown | global | FR-QUEUE-02 |
| image.finishAndNext | Ctrl+Enter | global | FR-QUEUE-03 |
| save.now | Ctrl+S | global | FR-PERS-02 |

## Help

| Action ID | Keys | Context | Req |
|---|---|---|---|
| help.cheatSheet | ? | global | FR-UI-06 |

Shortcuts are switched off while a text field has focus, except `Escape` and `Ctrl+S` (FR-KEY-03).
