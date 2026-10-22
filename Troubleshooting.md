# Troubleshooting

**`xbtune.cli doctor` first.** It lists the snap interfaces and paths.

### No Bluetooth devices / "Host is down"
- `sudo snap connect xbtune:bluez`, then restart XBTune.
- Bluetooth switched on? The adapter paired in your desktop settings?
- The BuellTooth only powers up with the ignition on.

### "Device or resource busy" right after switching the ignition
BlueZ still holds the old link for ~20 s. XBTune keeps retrying and
reconnects by itself.

### No USB ports listed
`sudo snap connect xbtune:raw-usb`, then unplug and replug the cable.

### The ECM never answers
- Ignition ON and kill switch on RUN.
- Check **ECM type** on the Connect screen: *Stock* for street ECMs,
  *Factory race* only for engraved race ECMs (and 19200 baud).

### Slow or patchy live data with the engine running
Normal over Bluetooth: expect 4-6 Hz with a few percent errors. Lost
frames are logged as `# event:` lines; nothing is retried late.

### "Locked on real hardware"
Tests, resets and writing are off until you unlock them in
**Settings -> Safety locks**.

### Something else
Use **Report a problem** in the side bar (see [[Reporting problems|Reporting-Problems]]).
