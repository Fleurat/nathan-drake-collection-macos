# Fix for the crash a few seconds into gameplay

For app version **1.5.0** (PC port 0.8.6).

The game exits shortly after you start moving. The log shows `signal 11` at guest offset
`0x547bc1` (Uncharted 1) or `0xc47db1` (Uncharted 2).

## What it does

The game uses a number read back from the GPU as a list index without checking it. This adds
the bounds check, changing a few bytes of the game's code in memory as it loads. Game files
on disk are not modified.

## Credit

Root cause and fix by **joseramosdarias**, posted in
[issue 6 of the original project](https://github.com/macgametest/nathan-drake-collection-macos/issues/6).
Their file was based on an older version, so only the fix was carried over to 1.5.0.

## Status

Applies cleanly to all three games (CUSA02320, update 1.02) in a trial run.
**Not yet confirmed in actual play.**

## Apply

Quit the app, then from the folder holding this README:

```bash
patch -b -p1 -d ~/"Library/Application Support/NathanDrakeCollection/runtime/tools" < mesh-raycast-fg-guard.patch
```

An app update overwrites the fix. `probe_uncharted.py` here is the complete patched script.
