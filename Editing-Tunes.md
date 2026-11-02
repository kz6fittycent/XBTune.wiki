# Reading and editing tunes

Editing happens on a **file**. Nothing changes on the bike until you
[write the tune](Burning-a-Tune).

## Getting a tune

- **Tune -> Read from ECM**: reads the whole EEPROM (about 10 s on an XB),
  every chunk twice, and saves it as a backup in `~/XBTune/Backups`.
  The backup is never overwritten: saving asks for a new name.
- **Open...**: XBTune `.xbt` files and EcmDroid `.xpr` files. You can also
  drag files onto the window.

## The map editor

![Fuel map](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/tune-map.png)

Maps show RPM rising from left to right, as in most tuning tools.

- **Select cells**: click one; drag or Shift-click for a block; Ctrl-click
  to add; click a row or column heading for the whole line. Arrow keys
  move the selection.
- **Type straight into the map** (0.2.3 and later): click a cell and type
  a number; it appears in the cell (and in the toolbar's **number** box).
  Then either:
  - press **Enter** to set it (every selected cell, if you selected
    several), or
  - press a toolbar button to use it: **=** set, **+**
    add, **−** subtract, **×** multiply, **%** change by that percentage.

  **Esc** cancels. Clicking elsewhere closes the cell without changing
  anything and keeps the number for the buttons. **Double-click** a cell
  (or press **F2**) to change the value that's there. A comma works as the
  decimal point too. Cells can't be typed into while they show a
  comparison or log overlay.
- You can also type the number into the toolbar's **number** box
  directly. **Smooth**, **fill across** (a straight line along each row)
  and **fill down** (along each column) need no number.
- **Copy/Paste** as tab-separated text (works with spreadsheets).
- **Link front/rear** edits both cylinders' maps together.
- Undo/redo: Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z). Save: Ctrl+S.
- The **?** button lists all of this and the shortcuts.
- While connected, a circle marks the engine's current RPM/load cell.
- Edited values are highlighted; **Compare** with another tune marks
  differences (≠) or shows a difference view.

### 3D view

![3D view](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/tune-3d.png)

Drag to rotate.

## Values and switches

Scalars (rev limits, fan temperatures, idle speed and so on) step by the
ECM's own scale; flag bytes show as checkboxes.

## Setup screen

**Setup** shows the ECM's main settings by name, as EcmDroid's Setup
screen does: switches and values, and the airbox pressure / baro sensor
status. Changes there edit the open tune like any other edit (Undo works);
**Burn to ECM...** writes them. The **Wideband logging mode** card at the
top is described on the [[Wideband O2|Wideband]] page.

![Setup](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/setup.png)

## Fold AFV into the maps

On a fuel map: **Fold AFV into the maps...** multiplies the fuel maps by
the AFV the ECM has learned and sets AFV to 100%. Preview first, then one
undo step. Burning the result writes AFV 100% too. Do this before
auto-tuning, not after: auto-tuned cells already hold their whole
correction (see [[Logs and auto-tune|Logs-and-Auto-Tune]]).

![Fold AFV](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/fold-afv.png)

Unsaved edits are kept in a recovery file if the app closes.
