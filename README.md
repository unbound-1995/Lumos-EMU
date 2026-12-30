# Lumos EMU

A fast, clean emulator for Game Boy, Game Boy Color and Game Boy Advance on Windows.
Its emulation core is written from scratch.

![The library](dd045ecb-01cf-4231-bf7c-5586ccb34672.png)

## Download

Get the latest version from the [Releases](https://github.com/unbound-1995/Lumos-EMU/releases/latest) page and run it.
There is nothing to install. **Settings > Gameplay > Check for updates** tells you when there is a newer one.

Windows may show a "Windows protected your PC" notice the first time, because the program is new and not signed.
Choose **More info**, then **Run anyway**.

## What it does

- Plays GBA, GBC and GB games, each in its own window
- Rewind on a picture timeline: pause, pick a moment and carry on from there
- Instant response, which hides the delay between a button and the picture
- Cheats for GameShark, Action Replay, CodeBreaker and Game Genie, recognized automatically
- One ROM folder that Lumos looks through by itself, with box art for your games
- Save states, plus importing and exporting `.sav` files
- PlayStation, Xbox and other controllers, with a live button test
- Can wait in the tray while you play
- OpenGL or Vulkan graphics
- Optional BIOS files; games run without them

| | |
|---|---|
| ![A game](a10640b1-5677-4778-9688-12e533b93fee.png) | ![The rewind timeline](42c4365f-be56-4d7a-a6fd-d1a97f9d7cb0.png) |

![Controls](d6618576-9f6e-4fd6-b5b4-4a8c7c883bed.png)

## Games

Lumos EMU does not come with games or BIOS files. Use copies you have made from your own cartridges and console.

## Something not working?

Turn on **Settings > Gameplay > Debug log** and play until it happens again, pressing **F1** at that moment.
Then open an [issue](https://github.com/unbound-1995/Lumos-EMU/issues) with the name of the game and attach the log. It lists file names, but not folders.

## License

Free to use. The source code is not public and may not be copied or reused. See [LICENSE.txt](https://github.com/unbound-1995/Lumos-EMU/blob/main/LICENSE.txt).
Open-source components are listed in [THIRD-PARTY.txt](https://github.com/unbound-1995/Lumos-EMU/blob/main/THIRD-PARTY.txt).

Lumos EMU is an independent project with no connection to Nintendo. Game Boy, Game Boy Color and
Game Boy Advance are trademarks of Nintendo.

Made by Unbound1995
