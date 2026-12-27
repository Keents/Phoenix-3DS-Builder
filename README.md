# Phoenix 3DS Builder

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.2-English.zip"><img src="docs/download-builder-v24.svg" alt="Download Phoenix 3DS Builder V24 Beta 2 for Windows (ZIP, 5.4 MiB)" width="500"></a>
</p>

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.2-English.zip"><strong>Windows ZIP</strong></a> &nbsp; · &nbsp;
  <a href="SETUP.md#windows-tool-downloads">Tool downloads</a> &nbsp; · &nbsp;
  <a href="SETUP.md">Setup guide</a> &nbsp; · &nbsp;
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/tag/phoenix-beta">Release notes</a> &nbsp; · &nbsp;
  <a href="https://discord.gg/9aMBkVS5aq">Join our Discord</a>
</p>

**To start, extract the full ZIP and double-click `WiiCompiler ARM 11.exe`.** If you see a folder called `Phoenix-3DS-Builder-main`, you downloaded the documentation through **Code → Download ZIP**. Use the blue button above for the Windows app.

Phoenix builds a New Nintendo 3DS application on your PC from your own **Mario Kart Wii** disc and **Retro Rewind** files. V24 Beta 2 adds **Restart & Launch New Version** to Update Center. If you already built your game with V24 Beta 1, you can leave your build and SD card as they are.

## Discord channels

- [#faq](https://discord.com/channels/1586545971733598364/1586551898390003846) — Check system requirements and troubleshoot common build problems.
- [#downloads](https://discord.com/channels/1586545971733598364/1586772258830163998) — Get the Windows builder, required tools and setup guide.
- [#releases](https://discord.com/channels/1586545971733598364/1586546497288405202) — Read the latest release notes and find out how to update.

## What you need

For your first build, follow the [Windows setup checklist](SETUP.md#before-you-build).

| Component | Requirement |
| --- | --- |
| Handheld | New Nintendo 3DS, New Nintendo 3DS XL or New Nintendo 2DS XL with [Luma3DS](https://github.com/LumaTeam/Luma3DS/releases/latest) |
| Game | Original PAL Mario Kart Wii (RMCP01) |
| Mod | [Retro Rewind 6.14.3 (full ZIP, 2.06 GB)](https://cdn.update.rwfc.net/RetroRewind/zip/6.14.3-full.zip) · Extract the `RetroRewind6` folder |
| PC | Windows 10 or 11, 64-bit, 8 GB RAM and at least 10 GB free on the output drive |
| Build tools | [Python 3.14+](https://www.python.org/downloads/release/python-31411/), [LLVM 23](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.3), [devkitPro](https://devkitpro.org/wiki/Getting_Started) with `3ds-dev`, [WiiCompiled 0.2.36 for PC](https://github.com/patchzyy/Wiicompiled/releases/tag/v0.2.36) |

## First build

1. In the builder, select your original PAL game and the `RetroRewind6` folder. See the [setup guide](SETUP.md#before-you-build) for supported formats and optional console files.
2. Choose an empty output folder on a local PC drive outside cloud sync. Click **Recheck**, then **Build**.
3. Wait for **Build complete**. Back up your card and saves, then follow [Set up your console](SETUP.md#set-up-your-console) for the first installation. Keep your generated files private.

## Updating to V24 Beta 2

1. In V23 Beta 2 or V24 Beta 1, go to **Update Center → Beta → Check GitHub**. Review the release and choose **Download & install…**.
2. After installation, click **Open folder** in Update Center and run `WiiCompiler ARM 11.exe` there. Check for **Kit V24 Beta 2** in the top right. This is the last manual switch from those versions.
3. For **future updates** installed from Beta 2, click **Restart & Launch New Version**. Phoenix verifies the files and waits for the new window before closing the old one. Reopen Update Center to find an installed update on the same channel.

**Offline update** — Keep the [signed offline ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-24.0.0-beta.2.zip) compressed. In step 1, choose **Open offline update… → Install update…** instead.

![V24 Beta 2 Update Center showing Windows builder 24.0.1, engine R5 and Retro Rewind 6.14.3](docs/update-center.png)

**Coming from V23?** Rebuild from your own files to use engine R5. Smart rebuild checks which work it can reuse. **Versions** lets you verify and open a previous installation.

For an existing Phoenix installation, open **SD card** to preview a [launcher-only or full update](SETUP.md#updating-an-existing-sd-card). The builder checks the card and backs up affected files and recognized saves to your PC before writing.

## Beta feedback

[Report an issue](https://github.com/Keents/Phoenix-3DS-Builder/issues/new/choose) with your release, hardware model, game mode, track, driver count and steps to reproduce it. Please remove private paths and identifiers. Never attach keys, NAND dumps, saves, game files or generated builds. Performance varies on hardware. A sustained 60 FPS has not been verified.

This independent fan project includes no game image, mod pack or personal console data. See [third-party notices](credits/THIRD-PARTY-NOTICES.md).
