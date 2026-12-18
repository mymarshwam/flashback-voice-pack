# Flashback voice pack

The speech model that the **Flashback Clipping** app for Meta Quest downloads when a player turns on
**Voice Clipping in Headset**. It lets the headset hear "clip that" on its own, fully offline.
Nothing is ever uploaded: the app only downloads this file.

The app checks the file's SHA-256 fingerprint before using it:

| File | Size | SHA-256 |
|---|---|---|
| `flashback-voice-en-1.zip` | 28,304,596 bytes | `46ce6965796c827cd5ae1758cfa24de6202994a449d218c5b67be9fff3d0ba1d` |

## Credits and license

Based on [Vosk](https://alphacephei.com/vosk/) `vosk-model-small-en-us-0.15`,
Copyright 2020 Alpha Cephei Inc., licensed under the Apache License 2.0 (see `LICENSE`).

Changed for Flashback: removed `graph/Gr.fst` (the general English language model, unused when
listening for a fixed list of phrases) and added `graph/words.txt`, the word list taken from it.
Everything else is unchanged.
