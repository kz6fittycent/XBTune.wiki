# Adapters and connecting

![Connect](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/connect.png)

## Which adapter

- **Bluetooth (recommended):** a BuellTooth or another Bluetooth Classic
  serial (SPP) adapter on the bike's diagnostic connector. Pair it first in
  your desktop's Bluetooth settings (or with `bluetoothctl`). XBTune
  connects on RFCOMM channel 1.
- **USB serial cable:** FTDI, CH340 or CP210x based cables, seen as
  `/dev/ttyUSB*` or `/dev/ttyACM*`.

On Windows a paired Bluetooth adapter shows up as a COM port instead: see
[[XBTune on Windows|Windows]].

Both run at the K-line speed (9600 baud for street ECMs), so live data
runs at about 6-7 updates per second either way.

## Connecting in the app

1. Ignition **ON**, kill switch on **RUN**. The engine can be off.
2. **Connect** -> pick the adapter under *Paired Bluetooth devices* or
   *USB serial ports*, or type a Bluetooth address.
3. The header shows **Live**, the ECM's version string and the family
   (DDFI, DDFI-2 or DDFI-3), and the link rate.

XBTune remembers the last adapter (**Last used**) and can connect to it at
start (Settings -> Startup). With [[bike profiles|Bike-Profiles]], each
bike remembers its own adapter.

If the link drops (ignition off, out of range), XBTune shows
*reconnecting* and comes back by itself.

## ECM type: stock or factory race

The **ECM type** card is first on the Connect screen:

- **Stock**: every street ECM, and the printed "P&A race" ECMs.
- **Factory race**: the engraved factory race ECMs. They answer on a
  different address (0x55) and need **19200 baud**. A USB cable is
  switched automatically; a Bluetooth adapter has to be set to 19200 with
  its own tool (XBTune can't change a BuellTooth's speed).

If the wrong type is picked, the ECM never answers. After three silent
tries XBTune stops and says so.

## Wideband O2

The **Wideband O2** card picks an Innovate LC-2 beside the ECM, and
whether readings and targets show as **AFR** or **lambda**. See
[[Wideband O2|Wideband]].

## Demo

**Start demo** connects to a built-in simulated ECM (a BUEIB with a
made-up 30 s ride), so you can try everything, including writing, without
a bike.
