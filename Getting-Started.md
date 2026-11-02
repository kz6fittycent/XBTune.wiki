# Getting started

## First start

A short splash screen (a tachometer needle sweeping up and back) comes
first; a click or a key skips it, and Settings -> Startup turns it off.

XBTune then opens with the engine-damage warning. Tick the box and press
**Continue** (or **Quit**). It only appears again if the text changes.

![Warning](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/disclaimer.png)

Then the **Getting started** guide walks through safety, the adapter and
snap interfaces, connecting, the demo, backing up first, and reporting
problems. Tick *Don't show this at startup* to turn it off; it stays in
the side bar.

![Getting started](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/wizard-adapter.png)

## A safe first session

1. Try the **demo** first (Connect -> Start demo).
2. Connect to the bike, ignition on, engine off.
3. **Tune -> Read from ECM.** This saves a verified backup of your ECM in
   `~/XBTune/Backups`. Keep a copy somewhere else too.
4. Look around the **Dashboard**, **Live data** and **Diagnostics**. None
   of that changes anything on the bike.
5. Working on more than one bike? Make a [[bike profile|Bike-Profiles]]
   for each (the button at the top of the side bar).

## Finding your way

The side bar groups the views: **Connect**; **Ride** (Dashboard, Live
data, Charts, Logs); **Tune** (Tune, Setup, Remote); **Service**
(Diagnostics, Resets). Support XBTune, Getting started, Report a problem
and Settings sit at the bottom, with the version and whether writing is locked. The
sun/moon button in the header switches between dark and light.

## Safety locks

On a real bike, XBTune can only read until you unlock more in
**Settings -> Safety locks**:

- **Allow ECM commands**: actuator tests, clearing stored codes, TPS reset.
- **Allow writing to the ECM**: burning tunes, restoring a backup, AFV reset.

The demo is always unlocked, so you can practise there first.

![Settings](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/settings.png)
