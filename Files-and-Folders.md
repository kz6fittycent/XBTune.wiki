# Files and folders

Your files live in **`~/XBTune`** on Linux and **`Documents\XBTune`**
on Windows (change it in Settings -> Your files):

| Folder | What's in it |
|---|---|
| `Tunes/` | Tunes you save |
| `Backups/` | Every Read from ECM, and the backup before every burn. Never overwritten |
| `Logs/` | Recorded logs (`.csv`) and exports (`.msl`) |
| `History/` | One folder per verified burn: before/after images and `burn.txt` |
| `Remote/` | Remote sessions' journals and logs a tuner received |
| `Bikes/` | One folder per [[bike profile|Bike-Profiles]], each with its own `Tunes/ Backups/ Logs/ History/ Remote/` and a `bike.toml` |

With a bike profile in use, new files go in that bike's folder; the
command line follows the same profile.

This folder survives snap refreshes, reverts and even removing the snap.

XBTune's own files (settings, safety locks, the app log) are in
`~/snap/xbtune/common/` (snap) or `%APPDATA%\xbtune` (Windows).

## Formats

- **`.xbt`**: XBTune's EEPROM image, a readable text (TOML) file with a
  checksum and notes.
- **`.xpr`**: EcmDroid's image; opened and saved as is.
- **`.csv`** logs: one line per frame, with the raw frame so it can be
  decoded again later.
- **`.bin`** (EcmDroid) and **`.msl`** (MegaLogViewer) logs: read; `.msl`
  is also written.

Details: [docs/FILE_FORMATS.md](https://github.com/kz6fittycent/XBTune/blob/main/docs/FILE_FORMATS.md).
