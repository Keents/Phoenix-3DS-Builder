# Phoenix 3DS Builder

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.1-English.zip"><img src="docs/download-builder-v24.svg" alt="Download Phoenix 3DS Builder V24 Beta 1 for Windows (ZIP, 5.4 MiB)" width="500"></a>
</p>

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.1-English.zip"><strong>Windows ZIP</strong></a> &nbsp; · &nbsp;
  <a href="SETUP.md">Setup guide</a> &nbsp; · &nbsp;
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/tag/phoenix-beta">Release notes</a> &nbsp; · &nbsp;
  <a href="https://discord.gg/9aMBkVS5aq">Join our Discord</a>
</p>

**To start, extract the full ZIP and double-click `WiiCompiler ARM 11.exe`.** If you see a folder called `Phoenix-3DS-Builder-main`, you downloaded the documentation through **Code → Download ZIP**. Use the blue button above for the Windows app.

Phoenix builds a New Nintendo 3DS application on your PC from your own **Mario Kart Wii** disc and **Retro Rewind** files. V24 Beta 1 includes the R5 engine, Smart Rebuild, signed updates and an SD card updater with verified PC backups.

## What you need

| Component | Requirement |
| --- | --- |
| Handheld | New Nintendo 3DS, New Nintendo 3DS XL or New Nintendo 2DS XL with Luma3DS |
| Game | Original PAL Mario Kart Wii (RMCP01) |
| Mod | Retro Rewind 6.14.3 |
| PC | Windows 10 or 11, 64-bit, 8 GB RAM and at least 10 GB free on the output drive |
| Build tools | Python 3.14+, LLVM 23, devkitPro with 3ds-dev, WiiCompiled 0.2.36 for PC |

## First build

1. In the builder, select your original PAL game and the `RetroRewind6` folder. See the [setup guide](SETUP.md#before-you-build) for supported formats and optional console files.
2. Choose an empty output folder on a local PC drive outside cloud sync. Click **Recheck**, then **Build**.
3. Wait for **Build complete**. Back up your card and saves, then follow [Set up your console](SETUP.md#set-up-your-console) for the first installation. Keep your generated files private.

## Updating

**Already using V23 Beta 2?** Open **Update Center → Beta → Check GitHub** and review the V24 release. You can also download the [signed offline update ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-24.0.0-beta.1.zip) and choose **Open offline update…**. Leave that ZIP compressed.

![V24 Update Center with the R5 engine and Retro Rewind 6.14.3](docs/update-center.png)

Open the new builder and rebuild from your own files. Smart Rebuild checks which work it can reuse. **Versions** lets you verify and open a previous installation.

For an existing Phoenix installation, open **SD card** to preview a [launcher-only or full update](SETUP.md#updating-an-existing-sd-card). The builder checks the card and backs up affected files and recognized saves to your PC before writing.

## Beta feedback

[Report an issue](https://github.com/Keents/Phoenix-3DS-Builder/issues/new/choose) with your release, hardware model, game mode, track, driver count and steps to reproduce it. Please remove private paths and identifiers. Never attach keys, NAND dumps, saves, game files or generated builds. Performance varies on hardware. A sustained 60 FPS has not been verified.

This independent fan project includes no game image, mod pack or personal console data. See [third-party notices](credits/THIRD-PARTY-NOTICES.md).
