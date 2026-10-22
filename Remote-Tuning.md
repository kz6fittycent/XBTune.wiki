# Remote tuning

A tuner can work on your bike's tune over the internet while you're with
the bike. You (the **host**) connect to the bike; the tuner (**guest**)
joins with a code you read out to them.

![Remote](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/remote.png)

## Starting a session

1. Host: connect to the bike, open a tune (Read from ECM or a backup),
   **Remote -> Start session**. A code like `47-381926` appears.
2. Tell the tuner the code (phone, message). The tuner: **Remote -> Join**,
   types it in.
3. Both sides then share an end-to-end encrypted link (SPAKE2 pairing,
   ChaCha20-Poly1305). The relay only forwards ciphertext. A wrong code
   closes the room.

## What the tuner sees and does

- Live data, dashboard and charts from your bike.
- Your open tune. Their edits arrive as **proposals** you Accept or Reject
  (Remote panel and a Tune banner), unless you tick *Edit the tune
  directly*.
- Tests, resets and burns are **requests**. Without permission you get a
  prompt and the normal review. With permission you get a **10 s countdown
  with Stop** before anything runs.
- Logs you send with **Send to tuner**.
- Whether they may save a copy of your tune (your choice).

All permissions are off at the start of every session. Everything is
journaled in `~/XBTune/Remote`.

![First-use guide](https://raw.githubusercontent.com/wiki/kz6fittycent/XBTune/images/remote-guide.png)
