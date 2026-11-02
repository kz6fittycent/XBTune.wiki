# Command line

`xbtune.cli` does everything the app does. `xbtune.cli <command> --help`
shows all options. Connection options: `--bt ADDR` (Bluetooth),
`--serial /dev/ttyUSB0` (USB), `--sim` (simulator), `--race` (factory race ECM).

| Command | What it does |
|---|---|
| `doctor` | Snap interfaces, paths and the bike profile in use |
| `scan` / `ports` | Bluetooth adapters / USB serial ports |
| `ecms` / `defs ID` | Supported ECMs / one ECM's definition |
| `info` | Identify the ECM and check the link |
| `dump -o tune.xbt` | Read and save the EEPROM (verified); `--xpr` for EcmDroid |
| `show FILE [VARS]` | Decode an image; maps as tables |
| `setup FILE` | The Setup screen: named switches and values |
| `diff A B` / `convert` | Compare images / .xbt <-> .xpr |
| `live` | Live data in the terminal (`--channels`, `--all`, `--list`) |
| `log -o ride.csv` | Log live data (`--duration`, `--note`, `--wideband PORT`) |
| `codes [--clear]` | Current and stored trouble codes |
| `test NAME` / `test --list` | Actuator tests (locked until unlocked) |
| `tps-reset` / `afv-reset` | Resets (locked until unlocked) |
| `set FILE NAME=V -o OUT` | Offline edit; `NAME[r,c]=V` for map cells |
| `copy-table FROM INTO VARS -o OUT` | Copy maps/values between images |
| `fold-afv FILE -o OUT` | Fold AFV into the fuel maps |
| `burn TUNE --vars a,b` / `--all` | Write to the ECM (backup, review, verify) |
| `restore BACKUP` | Write a backup back |
| `logstats LOG...` | Log summary, O2 statistics, anomalies |
| `autotune --tune T LOG... -o OUT` | Fuel map corrections (`--min-clt --max-wue --min-hits --max-change`; `--wideband --target --lag`; targets as `load:AFR` or `load:lambda`, e.g. `40:14.7,80:13.5` or `40:1.00,80:0.92`) |
| `log-convert IN -o OUT` | .csv / .bin / .msl conversions |
| `remote host` / `remote join CODE` | Remote tuning from the terminal |

The command line uses the [[bike profile|Bike-Profiles]] picked in the
app: backups, logs and burn history go in that bike's folder. On Windows
it's `xbtune-cli.exe` in the same folder as the app, with `--serial COM5`
for a port.

Commands that change the bike ask you to type a word (`yes`, `burn`,
`restore`, `reset`) unless you pass `--yes`.

```
xbtune.cli info --bt 00:11:22:AA:BB:CC
xbtune.cli dump --bt 00:11:22:AA:BB:CC -o ~/stock.xbt
xbtune.cli set ~/stock.xbt KRPM_Hard_Hi=7450 -o ~/new.xbt
xbtune.cli diff ~/stock.xbt ~/new.xbt
xbtune.cli burn --bt 00:11:22:AA:BB:CC ~/new.xbt --vars KRPM_Hard_Hi --note "rev limit"
```
