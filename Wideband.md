# Wideband O2

XBTune reads an **Innovate LC-2** (or another Innovate MTS device) through
its own USB serial cable on the controller's serial OUT, separate from the
ECM adapter. XBTune only listens to the controller.

1. Plug the LC-2's cable in (`raw-usb` must be connected on Linux; on
   Windows it shows up as a COM port).
2. **Connect -> Wideband O2** -> pick its port, and whether to show
   **AFR** or **lambda**. Then connect to the bike.
3. The header shows a dot and the reading once the sensor has warmed up;
   the dashboard gets a *Wideband* gauge; logs get `wb_lambda`, `wb_afr`
   and `wb_status` columns.

![Wideband gauge](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/wideband.png)

## AFR or lambda

The choice on the Connect screen (also in the Auto-tune dialog) switches
the header reading, the gauge, the map overlay and the auto-tune targets.
Targets are typed in the same unit: AFR 9-17 or lambda 0.6-1.2.

![Average lambda overlay](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/wideband-lambda.png)

## Using the logs

With a wideband log open in **Logs**, a fuel map can show **Average AFR**
(or lambda) per cell, and **Auto-tune...** offers the *Wideband* mode:
target by load, sensor delay. See [[Logs and auto-tune|Logs-and-Auto-Tune]].

`.msl` logs from other tools work too: a column named like AFR, lambda or
wideband is read as the wideband.

A tune file holds no logged data: the AFR overlay needs a log recorded
with the wideband.

## Wideband logging mode

Some tuners log with the ECM's own corrections switched off, as is
usually done with ECMSpy: closed loop off (EGO correction held at 100%) and AFV held
at 100%, so the ECM doesn't correct the mixture being measured. The
**Setup** screen's **Wideband logging mode** card does this in the open
tune:

- **Switch on in the tune** sets EGO correction min/max and AFV min/max
  to 100%, AFV to 100%, and turns closed loop off where the ECM has that
  switch. The list shows each change (old -> new).
- **Restore normal mode** puts the limits and the switch back as they
  were. AFV stays at 100%, as after an AFV reset.
- Both only change the tune: [[burn it|Burning-a-Tune]] as usual.

![Logging mode](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/setup.png)

XBTune's wideband auto-tune doesn't need this: it takes EGO out of the
result. The XB ECMs such as the BUEIB have no closed-loop switch, so the
mode holds EGO at 100% through its limits instead; the first log made
with it should show EGO Corr. at 100 throughout. Please
[report](https://github.com/kz6fittycent/XBTune/issues) whether it does.

## Command line

`xbtune.cli live --bt ADDR --wideband /dev/ttyUSB0` (Windows: `COM6`),
`xbtune.cli log ... --wideband PORT`, and
`xbtune.cli autotune --tune T LOG --wideband --target 20:14.2,80:12.8`
(target by load, straight lines between; lambda works too:
`40:1.00,80:0.92`).

**Simulated LC-2** is there for trying it without hardware; its values are
made up, so set the wideband back to *None* afterwards.

Built from Innovate's published ISP2 protocol and tested against a
simulated LC-2 only. If you have one, please
[report](https://github.com/kz6fittycent/XBTune/issues) how it goes.
