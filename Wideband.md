# Wideband O2

XBTune reads an **Innovate LC-2** (or another Innovate MTS device) through
its own USB serial cable on the controller's serial OUT, separate from the
ECM adapter. XBTune only listens to the controller.

1. Plug the LC-2's cable in (`raw-usb` must be connected).
2. **Connect -> Wideband O2** -> pick its port.
3. The header shows a dot and the AFR once the sensor has warmed up; the
   dashboard gets a *Wideband AFR* gauge; logs get `wb_lambda`, `wb_afr`
   and `wb_status` columns.

Command line: `xbtune.cli live --bt ADDR --wideband /dev/ttyUSB0`, and
`xbtune.cli autotune --tune T LOG --wideband --target 20:14.2,80:12.8` (target AFR by load, straight lines between).

**Simulated LC-2** is there for trying it without hardware; its values are
made up, so set the wideband back to *None* afterwards.

Built from Innovate's published ISP2 protocol and tested against a
simulated LC-2 only. If you have one, please
[report](https://github.com/kz6fittycent/XBTune/issues) how it goes.
