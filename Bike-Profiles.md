# Bike profiles

Working on more than one bike? A **bike profile** gives each bike its own
folder for tunes, backups, logs and burn history, and XBTune reopens it
as you left it: the connection, gauges and charts, the open tune and map,
the compare file, the open logs, the auto-tune choices and the view.

Without a profile, XBTune works as before, from the files folder itself.

## Making one

Click the button at the top of the side bar (**No bike profile**) ->
**New bike profile...**

![New bike profile](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/bike-profile.png)

- **Name**, **Model**, **Year** and **Notes** are for you.
- **ECM** is learned the first time you connect with the profile in use.
- **Start with the current settings** copies the connection, gauges, open
  tune and logs into the new profile.
- For your first profile, XBTune can **move the tunes, backups, logs and
  history** already in your files folder into the bike's folder. Leave
  that unticked if those files are from other bikes.

**Edit this profile...** in the same menu changes the details later.
Profiles can't be deleted in the app, because the folder holds your
files; delete the folder in `Bikes/` yourself if you want to.

## Switching

Pick another bike (or **No profile**) from the side bar button. XBTune
saves the one you're leaving, keeps unsaved tune edits in a recovery
file, disconnects unless it's the same bike, and opens the other bike as
it was left. Switching waits until a remote session, a burn or an ECM
read has finished.

## On connect

- A profile that doesn't know its ECM yet learns it.
- If the ECM is a different model from the profile's (say a BUEIB under
  a DDFI-3 bike's profile), a banner offers to **use** the matching
  profile, make a **new** one, or **keep** the current one.
- Connected without a profile, XBTune offers once per run to save the
  bike as a profile (**Don't ask again** turns that off).

Two bikes with the same ECM model can't be told apart (the version
string is shared), so XBTune never asks in that case: pick the profile
yourself.

## Files

Each profile is a folder in `Bikes/` inside your files folder (see
[[Files and folders|Files-and-Folders]]), with a `bike.toml` and the usual
`Tunes/ Backups/ Logs/ History/ Remote/`. The [[command line|Command-Line]]
uses the profile picked in the app.
