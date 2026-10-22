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

- Select cells by dragging, shift-click, or click row/column headers.
- Toolbar: set, add, multiply, percent, smooth, interpolate rows/columns.
- **Copy/Paste** as tab-separated text (works with spreadsheets).
- **Link front/rear** edits both cylinders' maps together.
- Undo/redo: Ctrl+Z / Ctrl+Y. Save: Ctrl+S.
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
status.

![Setup](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/setup.png)

## Fold AFV into the maps

On a fuel map: **Fold AFV into the maps...** multiplies the fuel maps by
the AFV the ECM has learned and sets AFV to 100%. Preview first, then one
undo step. Write the result and do an AFV reset.

![Fold AFV](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/fold-afv.png)

Unsaved edits are kept in a recovery file if the app closes.
