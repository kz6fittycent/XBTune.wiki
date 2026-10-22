# Diagnostics and resets

## Trouble codes

**Diagnostics** shows current and stored codes with their meanings. A
current code also shows in red in the header. **Clear stored codes** needs
*Allow ECM commands* (Settings -> Safety locks).

![Diagnostics](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/diagnostics.png)

## Actuator tests

Fan, fuel pump, front/rear coil, front/rear injector, tachometer, and exhaust valve, active intake and shift light where fitted. Engine **off**,
ignition on. Each test asks for confirmation with a safety note first. The
ECM runs the test for a few seconds and XBTune shows when it's done.

## Resets

**Resets** shows the live TPS reading and AFV.

- **TPS reset**: sets the throttle position zero. Follow the steps shown
  (throttle fully closed). Not available on DDFI-3.
- **AFV reset**: sets the adaptive fuel value back to 100%. AFV lives in the
  EEPROM, so this is a small write and needs *Allow writing to the ECM*. It
  takes a backup first like any burn.

![Resets](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/resets.png)
