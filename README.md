# Nobunaga's Ambition: Soutenroku with Power Up Kit – unofficial English patch (Steam)

A free fan translation of the PC version ([Steam app 628130](https://store.steampowered.com/app/628130/)), which is only sold in Japanese.
**You need the original game.** This download contains only the differences; the English files are made from your own copy.

> **This is an AI translation.** The text was translated with an AI model (Claude), staying close to the Japanese.
> No fluent Japanese speaker has proofread it. Expect some mistakes, and please report them.

## What is in English
- Menus, buttons, labels and menu graphics
- Dialogue, events and tutorials, with their screenshots
- Officer, clan, castle and place names, biographies and scenario texts
- The launcher, the Readme and the PDF manual, with most of its screenshots

## Install
1. Close the game and its launcher.
2. Download `Soutenroku-English-Patch.exe` from the [Releases page](../../releases/latest) and start it. It looks for the Steam game by itself; otherwise choose the folder with `Nobunaga10WPK.exe`.
3. Click **Install English**.

Windows may warn about an unknown publisher, because the program is not signed. The full source is in `src`, and `src/build.cmd` builds the program with the compiler that comes with Windows.

**Updating from an older version of this patch:** let Steam verify the game files first (see below), then install the new version.

If you use another patch or mod, let Steam verify the game files first. The patch needs the original files and stops, without changing anything, if it finds others.

## Back to Japanese
1. Steam > right-click the game > Properties > Installed Files > *Verify integrity of game files*. No backup is made.
2. Delete `KOEILWO.dll` and `WINSPOOL.DRV` in the game's folder. Steam does not remove them. Do not delete them while the patch is installed. `KOEILW.dll` (without the second O) belongs to the game.

If Steam updates or verifies the game, install the patch again.

## Known issues
- The game sometimes crashes in the battle tutorials. In our tests this also happened with the untouched Japanese files, so save often.
- "Sum" (summer) is cut off at the edge of the date box on the map.
- Narrow labels use abbreviations.
- The logos and the clan symbols and site symbols on the map are still Japanese, and so are the readings of names (kana). One small picture (p. 9) and one name (p. 2) in the manual too.
- Not checked in the game yet: the Victory and Defeat banners, the endings. Biographies have been checked only as text.
- Start a new game. Saves made in Japanese will probably keep Japanese names.

Please report problems with a screenshot under [Issues](../../issues).

## Legal
Unofficial, not connected with or approved by KOEI TECMO GAMES. All rights to the game belong to them. The patch is free; please do not sell it, and do not upload patched game files. It does not remove any copy protection of the game and does not work without it.
