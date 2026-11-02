# Logs and auto-tune

## Logs view

**Logs -> Open log...** (XBTune `.csv`, EcmDroid `.bin`, MegaLogViewer
`.msl`, or drag them in). It shows duration and rate, narrowband O2
statistics (rich/lean/error %), anomalies (gaps, temperature jumps,
battery out of range) and charts. Click a chart to move the playhead;
**Play** replays the log through the Dashboard, Charts and the map's live
point (while not connected). **Export .msl** writes a MegaLogViewer file.

`.msl` columns are matched to the ECM's channels by name; a column named
like AFR, lambda or wideband becomes the wideband. Columns XBTune can't
use are listed in amber instead of being dropped silently.

![Logs](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/logs.png)

## Map overlays

With a log open, a fuel map can show **Samples per cell**, **Average EGO**
(blue below 100%: the ECM removed fuel; red above: it added fuel) or
**Average AFR** (or lambda) from a wideband. The wideband choice is always
there; when it's greyed out, hovering says what it needs (a log recorded
with the wideband).

![Overlay](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/tune-overlay.png)

## Auto-tune

**Auto-tune...** on a fuel map proposes corrections from the open logs.

- **Narrowband (stock O2):** uses the ECM's closed-loop correction (EGO).
  Only samples that are in closed loop (the ECM's own flag), steady RPM
  and throttle, with a warm engine (80 °C or more), warm-up enrichment
  done (102% or less) and no accel/decel/WOT enrichment, count. The first
  second after closed loop starts is skipped while EGO settles.
- **Front and rear:** the XB has one O2 sensor, so both maps get the same
  correction. On DDFI-3 ECMs with their own front loop, the front map is
  corrected from the front cylinder's own EGO, AFV and load.
- **Wideband:** corrects toward a target AFR (or lambda) per load, open
  loop and WOT included, with a sensor delay setting. Cells running lean
  at high load (AFR above 14 at load 80 or more) are listed separately.

Every cell needs enough samples (30 by default) and changes are capped
(±10% by default). Review the cells, untick any you don't want, then
**Apply** (one undo step). Nothing is written to the ECM.

![Auto-tune](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/autotune.png)

![Auto-tune, wideband in lambda](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/autotune-wideband.png)

If a log lacks a channel auto-tune needs (RPM, Load, EGO Corr.), the
dialog says which.

### AFV: fold first, don't reset afterwards

In closed loop the ECM uses EGO alone, not EGO on top of AFV, so a cell's
average EGO is already its whole correction. AFV only adds fuel in open
loop (warm-up, high load, WOT). Resetting AFV after writing corrections
would take that fuel out of the open-loop areas.

If AFV isn't 100%, the best order is:

1. **Fold AFV into the maps** (Tune) and burn that.
2. Ride and log.
3. Auto-tune and burn the corrections. Leave AFV alone.

After that, ride and log again: EGO in the corrected cells should sit
nearer 100%. If the logs were made with a different AFV than the tune
holds (folded or reset since), auto-tune says so: log again first.

## Getting good logs

Warm the engine fully (until it has stopped adding warm-up fuel; the
dialog counts samples "warming up"), then hold different steady
throttle/RPM points for 10 s or more each. Closed-loop cells are cruise and light load.
