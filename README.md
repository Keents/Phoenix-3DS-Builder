# Phoenix 3DS Builder

**[Download the Windows builder · V23 Beta 2](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-23.0.0-beta.2-English.zip)**   [Release notes](https://github.com/Keents/Phoenix-3DS-Builder/releases/tag/phoenix-beta)   [Setup guide](SETUP.md)   [Join our Discord](https://discord.gg/9aMBkVS5aq)

Phoenix builds a New Nintendo 3DS application on your Windows PC from your own **Mario Kart Wii** disc and **Retro Rewind** files. This repository distributes the English builder and its signed updates. The full Windows ZIP includes the application, the source kit and the setup guide.

| Beta 2 support | Required |
| --- | --- |
| Handheld | New Nintendo 3DS family |
| Game | Original PAL Mario Kart Wii (RMCP01) |
| Mod | Retro Rewind 6.14.3 |
| PC | Windows 10 or 11, 64-bit, 8 GB RAM and at least 10 GB free on the output drive |
| Build tools | Python 3.14+, LLVM 23, devkitPro with 3ds-dev, WiiCompiled 0.2.36 for PC |

## First build

1. Download **WiiCompiler-ARM11-23.0.0-beta.2-English.zip** above. Use the full ZIP even if you tried V22 or the local V23 preview. The green **Code** button downloads the distribution page and notices.
2. Extract the entire archive into its own local folder. Run **WiiCompiler ARM 11.exe** and select your game, the original `RetroRewind6` folder and a new empty PC output folder.
3. Click **Recheck**, then **Build**. The standard R4 engine is included. No separate launcher is needed.
4. Wait for **Build complete**. Back up your card and saves, then follow [Set up your console](SETUP.md#set-up-your-console). Keep your generated files private.

## Updating

Open **Update Center → Beta → Check GitHub**. Review the supported pack and changes before installing. The updater verifies a signed release manifest and downloads only changed components. The **Beta** channel is the first active channel.

![V23 Update Center showing the Windows builder, Phoenix engine and supported Retro Rewind pack](docs/update-center.png)

If GitHub is unavailable on the target PC, transfer a newer [signed offline update ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-23.0.0-beta.2.zip) and select **Open offline update…** without extracting it. The offline ZIP for this release contains the same version as the full download.

Each update keeps your previous PC installation beside the new one. Open the new executable and rebuild from your own files for engine changes to reach the game. Keep both folders to use **Restore previous version…**. Updates leave your SD card and saves alone.

## Beta feedback

[Report an issue](https://github.com/Keents/Phoenix-3DS-Builder/issues/new/choose) with your release, hardware model, game mode, track, driver count and steps to reproduce it. Please remove private paths and identifiers. Never attach keys, NAND dumps, saves, game files or generated builds. Performance varies on hardware. A sustained 60 FPS has not been verified.

This independent fan project includes no game image, mod pack or personal console data. See [third-party notices](credits/THIRD-PARTY-NOTICES.md).
