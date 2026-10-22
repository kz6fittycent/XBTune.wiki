# XBTune

XBTune is free, open-source diagnostics, logging and tuning software for
**Buell DDFI motorcycles** on Linux: the XB9 and XB12 (DDFI-2 and DDFI-3,
2003-2009), the tube-frame bikes (DDFI, 1999-2002) and factory race ECMs.
It talks to the ECM over a Bluetooth adapter (BuellTooth and other SPP
adapters) or a USB serial cable.

No price, no ads, no account.

![Dashboard](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/dashboard.png)

> **A bad tune can damage your engine.** Running lean or with too much
> spark advance can destroy pistons and valves in seconds under load.
> Check every change before you write it, change a little at a time and
> keep your original backup. XBTune comes with **no warranty** (GPL-3.0).

## What it does

- Identifies the ECM and reads and saves the whole EEPROM. Every chunk is
  read twice and must match.
- Live data: a dashboard with gauges, a full table, charts and CSV logging,
  plus an optional Innovate LC-2 wideband.
- Trouble codes (current and stored), clearing codes, actuator tests, and
  TPS and AFV resets.
- Offline tune editing: fuel and spark maps with a heat map, 3D view,
  smoothing and interpolation, compare, copy/paste, and undo.
- A log viewer with playback and map overlays. Auto-tune proposes fuel map
  corrections from your logs (narrowband EGO, or toward a target AFR with a
  wideband).
- Writing tunes ("burning"): a verified backup first, a review of exactly
  what changes, only the changed bytes written, then everything read back.
- Remote tuning: a tuner can work on your tune over the internet,
  end-to-end encrypted, with only the permissions you give for that session.
- A command line (`xbtune.cli`) for all of it.

## Pages

1. [[Installation]]
2. [[Adapters and connecting|Adapters-and-Connecting]]
3. [[Getting started|Getting-Started]]
4. [[Dashboard, live data and charts|Live-Data]]
5. [[Diagnostics and resets|Diagnostics-and-Resets]]
6. [[Reading and editing tunes|Editing-Tunes]]
7. [[Logs and auto-tune|Logs-and-Auto-Tune]]
8. [[Wideband O2|Wideband]]
9. [[Writing a tune to the ECM|Burning-a-Tune]]
10. [[Remote tuning|Remote-Tuning]]
11. [[Command line|Command-Line]]
12. [[Supported ECMs|Supported-ECMs]]
13. [[Files and folders|Files-and-Folders]]
14. [[Troubleshooting]]
15. [[Reporting problems|Reporting-Problems]]

## Status

XBTune has been tested end to end on a 2005 XB9SX (BUEIB, DDFI-2) over a
BuellTooth: reads identical to EcmDroid's, live data, codes, tests, burns,
AFV reset and remote tuning. The other ECMs, USB cables, factory race ECMs
and the wideband have been tested against the built-in simulator only, so
please [report](https://github.com/kz6fittycent/XBTune/issues) how they go.

## Credits

The protocol code is a Rust port of [EcmDroid](https://github.com/ecmdroid/ecmdroid)
by Michel Marti (GPL-3.0); the ECM definitions come from EcmDroid's
database (originally from ECMSpy), used with permission.
