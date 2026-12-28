# Medical 91 - English patches (PC and PSP)

Fan-made English patches for the visual novel *Medical 91*. **No game files are included: you need your own copy of the game.**

| Version | File | Use it on |
|---|---|---|
| PC | `Medical91_English_PC.zip` | the installed Japanese PC game |
| PSP | `Medical91_PSP_Honorifics.zip` | the existing English PSP ISO |

## What the translation is like

- Accurate rather than localized: honorifics, senpai/kouhai and family titles are kept.
- Names are in Japanese order, with long vowels written out (Hyouma, Satou, Yuuko).

## PC version

- Story, choices, nameplates, character profiles and menus in English. The separate Help file stays in Japanese.
- Voices keep playing when you click to finish the text.
- The space bar advances the text.
- **Save anywhere:** F11 saves and F12 loads while a line of text is on screen (also in the File menu). Not while a choice is open. After starting the game, begin a New Game or load a normal save first, then press F12. This has only been tested on the first day of the story, so keep normal saves too.
- The intro video plays at about 20% of its original volume.
- **No disc needed** once all files are on the hard drive. If `WAVEDATA.ARC`, `WAVEDATA.BIN`, `SEDATA.ARC` and `SEDATA.BIN` are not in the game's folder, copy them there from the `MEDICAL91` folder on your own game disc (about 235 MB). Without them the game asks for the disc as before.

**Install**

1. Unzip, and put the `Medical91_English_PC` folder inside the game's folder, next to `GSS.EXE`.
2. Close the game.
3. Right-click `INSTALL.bat` and choose "Run as administrator".
4. Start the game and begin a new game.

To remove it, run `UNDO.bat` the same way. Keep the folder: it holds the backup of your original files. The installer checks your files first and changes nothing if they are a different version.

## PSP version

This patch changes the existing English version; it does not work on the Japanese ISO.

- Honorifics and Japanese name order restored.
- Voiced lines are no longer cut off when you advance the text.
- Long lines are no longer cut off after 80 letters.
- Music is 50% quieter at every volume setting.

**Install**

1. Open Delta Patcher (or another xdelta tool).
2. Original file: your English ISO. Patch: `medical91_honorifics.xdelta`.
3. Apply, and keep a copy of your original ISO.

The expected ISO checksums are in the README inside the zip. Start a new game or load an in-game save, not an emulator save state.

## Credits

- **Original English PSP translation:** dorifutokurasu - [PSP Medical91 - Complete English Patch](https://retrogametalk.com/threads/psp-medical91-complete-english-patch.72089/) on RetroGameTalk. Both patches here build on that work.
- **This version:** Radamantis07. The script was checked against the Japanese original with Claude, with another pass using ChatGPT. The technical changes were made with Claude.

## Notes

*Medical 91* belongs to its developers and publishers. This is an unofficial, free fan project.
