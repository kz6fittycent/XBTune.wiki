# XBTune on Windows

XBTune runs on **Windows 10 and 11 (64-bit)**. It's the same version as
the Linux snap, with the same features where Windows allows. Linux stays
the main platform: new things are tested there first.

## Install

1. Open the [releases page](https://github.com/kz6fittycent/XBTune/releases)
   and download `xbtune-windows-x64.zip` from the newest release. A
   *pre-release* is the version being tested (the snap's `candidate`).
2. Unzip it anywhere, e.g. your Desktop. To update, replace the old
   folder: your files are kept elsewhere.
3. Run `xbtune.exe`. The build isn't code-signed, so Windows may show
   **"Windows protected your PC"**: click **More info -> Run anyway**.

The zip also has `xbtune-cli.exe`, the [[command line|Command-Line]], and
`XBTune-Guide.pdf`: this wiki as one PDF, as it was when that build was
made, for reading offline. It's on the release page too.

### Testing the newest build

The pre-release
[**windows-test**](https://github.com/kz6fittycent/XBTune/releases/tag/windows-test)
is rebuilt from every change pushed to the code, often several times a
day, before it has a version of its own. Its page says which change it
was built from. Install it the same way. It's for testers: things may be
half-finished there.

## Connect to the bike

- **BuellTooth (Bluetooth):** pair it once in **Settings -> Bluetooth &
  devices -> Add device** (the PIN is usually `1234`). Windows then gives
  it two COM ports. In XBTune -> **Connect**, under *Bluetooth or USB
  cable*, use the one marked **outgoing: use this one**; ignore the one
  marked *incoming*.
- **USB cable:** plug it in; it shows up as a COM port.

Ignition ON, engine off for the first connection. Everything else works
as described in [[Adapters and connecting|Adapters-and-Connecting]]; the
Bluetooth scan there is Linux only.

## Where things are

| What | Where |
|---|---|
| Your tunes, backups, logs, history, bike profiles | `Documents\XBTune` (change it in Settings) |
| Settings, safety locks | `%APPDATA%\xbtune\config` |
| App log | `%APPDATA%\xbtune\data\app-log\app.log` |

Paste a `%APPDATA%\...` path into the Explorer address bar to open it.

## New versions

Once a day, at start, XBTune asks GitHub whether a newer full release is
out. If so, a banner offers **Download** (opens the release page),
**Skip this version**, or × to close it. It never downloads or installs
anything itself. Turn it off, or check now, in **Settings -> Updates**.
Pre-releases are not offered.

![Update banner](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/update.png)

## Status

Built and tested on Windows by GitHub's build machines and against the
simulator. It hasn't been tried on a bike yet: on the first try, stick to
reading (connect, live data, codes, a backup) and please
[report](https://github.com/kz6fittycent/XBTune/issues) how it goes, or
use **Report a problem** in the side bar.
