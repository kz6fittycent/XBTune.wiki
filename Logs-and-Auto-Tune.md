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
  Only samples with a warm engine (80 °C or more), closed loop, steady RPM
  and throttle and no accel/decel/WOT enrichment count.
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

EGO starts from AFV, so after writing corrections do an **AFV reset**,
ride and log again: EGO in those cells should sit nearer 100%.

## Getting good logs

Warm the engine fully, then hold different steady throttle/RPM points for
10 s or more each. Closed-loop cells are cruise and light load.
