# Supported ECMs

`xbtune.cli info` shows which ECM your bike really has (ECMs get swapped).

| ECM ID | Family | Bikes | Tested |
|---|---|---|---|
| BUEGC, BUEIA, BUEJA, BUEKA | DDFI | Tube frame 1999-2002 | Simulator |
| BUECB | DDFI-2 | XB9 2003 | Simulator |
| BUEGB | DDFI-2 | XB 2004 | Simulator |
| BUEIB | DDFI-2 | XB 2005-2007 | **On a 2005 XB9SX** |
| BUEIC | DDFI-2 | XB 2005-2007, Japan | Simulator |
| BUEOD, BUEWD, BUEYD, BUEZD, BUE1D, BUE2D, BUE3D | DDFI-3 | XB (and 1125) 2008+ | Simulator |
| Factory race ECMs | | engraved race ECMs (address 0x55, 19200 baud) | Simulator |

"Simulator" means every feature was tested against XBTune's simulated ECM
with that ECM's layout, but not on a real one yet. If you have one, a
read-only check (`info`, `dump`, `live`, `codes`) and a
[report](https://github.com/kz6fittycent/XBTune/issues) helps a lot.

The full table with EEPROM sizes, pages and data notes is in
[docs/SUPPORTED_ECMS.md](https://github.com/kz6fittycent/XBTune/blob/main/docs/SUPPORTED_ECMS.md).
