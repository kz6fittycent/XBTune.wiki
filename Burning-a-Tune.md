# Writing a tune to the ECM

Writing ("burning") needs **Settings -> Safety locks -> Allow writing to
the ECM**. Try it on the demo first: it's always unlocked.

## Before you start

- Engine **off**, ignition **on**, battery healthy.
- Keep the laptop close to the bike (or use a USB cable).
- Have your original backup somewhere safe.

## Steps

1. Open the edited tune -> **Burn to ECM...**
2. XBTune checks the link and that the engine is stopped, then reads the
   whole ECM and saves a verified backup (`~/XBTune/Backups/..._before-burn.xbt`).
3. **Review**: every variable that differs, old -> new in real units. Your
   edits are ticked; untick anything you don't want. Add a note.
4. Tick the confirmation and **Write**. Only the 16-byte chunks that
   change are written, then read back and compared.
5. Switch the ignition off and on. XBTune reconnects by itself.

![Burn review](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/burn.png)

If anything fails, the dialog shows exactly which pages differ, with
**Retry** and **Restore backup**.

## History

Each verified burn gets a folder in `~/XBTune/History` with the ECM before
and after, and `burn.txt` listing the changed variables (old -> new), the
note and "verified: yes".

## Restoring

**Restore backup** in the burn dialog, or
`xbtune.cli restore --bt ADDR <backup.xbt>`.
