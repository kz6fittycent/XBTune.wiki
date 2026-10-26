# Dashboard, live data and charts

## Dashboard

Gauges for the main channels (RPM, temperatures, battery, spark, fuel
pulse width, TPS, O2 and more, plus wideband AFR or lambda with an LC-2). Right-click a gauge to change or remove
it; **Add gauge** adds one. Below are the named inputs and outputs (fan,
fuel pump, CEL and others) and any current trouble codes.

![Dashboard](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/dashboard.png)

## Live data

Every runtime value the ECM sends, decoded with units.

![Live data](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/live-data.png)

## Charts

Stacked charts with a shared time axis.

![Charts](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/charts.png)

## Recording

Press **Record** in the header to log to CSV in `~/XBTune/Logs`. Logs
open in the [[Logs view|Logs-and-Auto-Tune]] and in other tools (export
to MegaLogViewer `.msl`).

Hover over the status in the header for the link: updates per second,
round trip time, error rate and reconnects. With a BuellTooth expect about 6-7 Hz with the engine
off and a little less with it running.

## Light theme

The sun/moon button in the header switches between dark and light.

![Light theme](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/light-dashboard.png)
