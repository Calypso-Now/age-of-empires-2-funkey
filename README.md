# Age of Empires II for the FunKey S and the RG Nano

Age of Empires II: The Age of Kings (1999) on a 240x240 screen. An add-on for [Calypso OS](https://github.com/Calypso-Now/Calypso-OS), made by fans, for free, on the free engine [OpenAoK](https://github.com/Zaydme/openaok).

**No game files are inside.** You need your own CD. This is not made, approved or paid for by Microsoft.

![The first start: it asks for your CD's folders, gets the game ready, and is done](pictures/first_start.png)

## What you need

- Your own CD of **Age of Empires II: The Age of Kings, PC version of 1999**. Not The Conquerors, not the HD or Definitive Edition.
- About 400 MB of free space on the card, besides the CD's files. About 310 MB stay in use.

## Install

1. Download `Age-of-Empires-II-addon.zip` from the [releases page](https://github.com/Calypso-Now/age-of-empires-2-funkey/releases), unpack it, and copy its folders `PORTS` and `FunKey` to the top of the console's SD card. Merge them.
2. Copy the folders `GAME` and `SYSTEM` from your CD into `FunKey/.aoe2/disc` on the card. One plain `.iso` image of your CD in that folder works too. `.aoe2` is a hidden folder.
3. Take the card out safely, start the console and open PORTS, Age of Empires II. The first start gets the game ready from your files. In our run that took about 3 minutes. Best on the charger.
4. After that you can delete `GAME`, `SYSTEM` or the `.iso` from the card.

If something is missing, the screen says what.

To remove it, delete `Age of Empires II.opk` and `.png` in `PORTS`, its `.fkc` in `PORTS/previews`, and `FunKey/.aoe2`. Your saved games are in `FunKey/.aoe2/SaveGame`.

## Playing

New games against up to 3 computer players, the campaigns with their told stories, and five places to save.

| Button | |
|---|---|
| D-pad | moves the pointer; at the edge the map scrolls |
| A | select; hold it and move for a box; twice for all of a kind |
| B | order: go, attack, gather, build; back in menus |
| X | commands: build, train, research |
| L / R | next villager without work / next Town Center |
| Y + D-pad | scroll the map |
| Y + A | add to the selection |
| Y + L / Y + R | next idle soldier / all soldiers on the screen |
| Y + X | to where something happened |
| Start | pause, save, load, orders, diplomacy |
| Menu | volume, brightness, music, ADVANCED (four views, FPS), exit |

Closing the lid of the FunKey S or switching off keeps the running game. The CD's music tracks are not used.

## What was tested, and what wasn't

- This package passed a short run on one FunKey S: ready from a CD image in 172 seconds, then about 30 pictures a second.
- Not tried on a console with this package: the CD's files as folders instead of an image, closing the lid, and sound by ear.
- **Never tried on an RG Nano.**
- **On a card made from the Calypso OS image** it was only started in the emulator.

## Source code

`Age-of-Empires-II-FunKey-source.tar.xz` on the [releases page](https://github.com/Calypso-Now/age-of-empires-2-funkey/releases) has the full source with our changes, and how to build it is in its BUILD.txt.

## Licences

The cover picture and the clip for the menu: copyright Calypso-Now, all rights reserved. Free to use with this add-on, but they may not be sold. What the clip shows of the game belongs to Microsoft. The rest is open code:

The engine is under the MIT licence. The package as a whole is under the GPL, version 2 or later, and its first-start program under version 3. All parts: [LICENCES.txt](LICENCES.txt). Thank you to the OpenAoK contributors.

Age of Empires is a trademark of Microsoft. Is something of yours in here and you don't want that? Open an issue and we'll take it out.
