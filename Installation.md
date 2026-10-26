# Installation

On Linux, XBTune ships as a snap for 64-bit Linux (amd64). Any
distribution with snapd works: Ubuntu, Debian, Fedora, Linux Mint,
Manjaro and others.

On **Windows 10/11 (64-bit)** it's a zip on the
[releases page](https://github.com/kz6fittycent/XBTune/releases): see
[[XBTune on Windows|Windows]]. macOS is planned.

## Install

```
sudo snap install xbtune --candidate     # while it's in testing
sudo snap install xbtune                 # once it reaches stable
```

Or search for **XBTune** in Ubuntu's App Center / Snap Store.

## Connect the interfaces

Snaps are confined: XBTune can't use Bluetooth or USB adapters until
you allow it. Run these once after installing:

```
sudo snap connect xbtune:bluez
sudo snap connect xbtune:raw-usb
sudo snap connect xbtune:removable-media
```

| Interface | Why |
|---|---|
| `bluez` | Bluetooth adapters (BuellTooth and other SPP adapters): scanning, pairing state and the RFCOMM link |
| `raw-usb` | USB serial cables (`/dev/ttyUSB*`, `/dev/ttyACM*`) and the wideband cable |
| `removable-media` | Opening and saving tunes and logs on USB sticks |
| `home`, `network` | Connected automatically. Your files in `~/XBTune`; bug reports and remote tuning |

The **Getting started** guide in the app shows which interfaces are
connected (green dot) and which are missing (red dot). On the command
line, `xbtune.cli doctor` checks the same.

## Start it

Open **XBTune** from the app menu, or run `xbtune`. The command line is
`xbtune.cli` (see [[Command line|Command-Line]]).

## Channels

| Channel | What's there |
|---|---|
| `latest/candidate` | Each new version (0.2.0, 0.2.1, ...); a testing issue is opened for each one |
| `latest/stable` | Candidates promoted after testing |

Each new version also gets a GitHub pre-release with the Windows zip.
When the version goes to `stable`, the GitHub release becomes the latest
full release too.

Switch with `sudo snap refresh xbtune --channel latest/candidate` (or
`latest/stable`). Your tunes, logs and settings are kept.

## Removing

`sudo snap remove xbtune`. Your tunes, backups and logs in `~/XBTune`
are **not** deleted; XBTune's own settings go with the snap.

## Building from source

```
git clone https://github.com/kz6fittycent/XBTune.git
cd XBTune
cargo run -p xbtune-app            # the app
cargo run -p xbtune-cli -- --help  # the command line
snapcraft pack                     # the snap
```

Needs a current stable Rust, plus `pkg-config`, `libdbus-1-dev`, `libudev-dev`,
`libfreetype-dev` and `libfontconfig-dev` (Debian/Ubuntu names). On
Windows, a current stable Rust (MSVC) is enough.
