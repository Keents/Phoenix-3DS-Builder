# Phoenix 3DS Builder

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.14-English.zip"><img src="docs/download-builder-v24.svg" alt="Download Phoenix 3DS Builder V24 Beta 14 for Windows (ZIP)" width="500"></a>
</p>

<p align="center">
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.14-English.zip"><strong>Windows ZIP</strong></a> &nbsp; · &nbsp;
  <a href="SETUP.md#windows-tool-downloads">Tool downloads</a> &nbsp; · &nbsp;
  <a href="SETUP.md">Setup guide</a> &nbsp; · &nbsp;
  <a href="https://github.com/Keents/Phoenix-3DS-Builder/releases/tag/phoenix-beta">Release notes</a> &nbsp; · &nbsp;
  <a href="https://discord.gg/9aMBkVS5aq">Join our Discord</a>
</p>

**To start, extract the full ZIP and double-click `WiiCompiler ARM 11.exe`.** If you see a folder called `Phoenix-3DS-Builder-main`, you downloaded the documentation through **Code → Download ZIP**. Use the blue button above for the Windows app.

Phoenix builds a New Nintendo 3DS application on your PC from your own **Mario Kart Wii** disc and **Retro Rewind** files.

**V24 Beta 14 lets you see the whole course.** The road no longer ends a short distance ahead of you, and item boxes show up from far away. In full online rooms, the pictures come more evenly. Losing Wi-Fi during an online race no longer crashes the game. The fixes of Beta 13 and the performance work of Beta 11 are included. Drawing, sound, effects and parts of the scene and kart calculations run on the second and third core. Late pictures are left out before their calculation starts, and the race keeps its 60 steps per second. Lightning bolts no longer stall the drawing, and karts stay visible after a bolt in online races.

**[Rebuild your launcher](#updating-to-v24-beta-14) with [Retro WFC](SETUP.md#retro-wfc-on-pal) enabled and update `boot.3dsx` on your SD card.** You can keep your working Dev1 settings. On a New 3DS, the Beta 13 engine ran in nine online races with three to twelve drivers without a crash. A test build with the wider view ran in five online races with nine to eleven drivers at 27 to 43 pictures per second. Frame rates vary by course and room. The simpler distant boxes and the Wi-Fi fix have been tested on the PC. Results from a console are pending for Beta 14.

V24 needs the New 3DS **178 MiB** memory layout. Keep your working setup or review [optional Dev1 autoboot](SETUP.md#optional-dev1-autoboot-on-new-3ds) to start Phoenix at power-on. This changes how the console starts and replaces the root launcher. See [the Luma3DS photo guide for SELECT + POWER, 3DS autoboot and optional Clock+L2](SETUP.md#luma3ds-configuration).

**Keep WiiCompiled 0.9.14 or 0.9.15 installed.** The first build with either version needs a [one-time download or local setup file](SETUP.md#r5-compatibility) for engine R9. WiiCompiled 0.2.36 still works directly.

Phoenix and WheelWizard can be on different local drives. If Phoenix misses your copy, click **System requirements → Choose WiiCompiled…**, select your WheelWizard data folder or its `Recomp\Install` folder, then click **Recheck**.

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
| Build tools | [Python 3.14+](https://www.python.org/downloads/release/python-31411/), [LLVM 23.1.3](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.3), [devkitPro](https://devkitpro.org/wiki/Getting_Started) with `3ds-dev`, [WiiCompiled for PC](SETUP.md#windows-tool-downloads) (0.9.15, 0.9.14 or 0.2.36) |

## First build

1. In the builder, select your original PAL game and the `RetroRewind6` folder. See the [setup guide](SETUP.md#before-you-build) for supported formats and optional console files.
2. Choose an empty output folder on a local PC drive outside cloud sync. Click **Recheck**, then **Build**.
3. If prompted for R5 files, choose **Download** (386 MB) or **Choose setup…** to use an existing copy of the official WiiCompiled 0.2.36 Windows setup. Phoenix reads the file without running the installer.
4. When asked whether to include Retro WFC, choose **Yes** to download and verify the PAL module from `rwfc.net`, **No** for an offline build or **Cancel** to return to the builder.
5. Wait for **Build complete**. Back up your card and saves, then follow [Set up your console](SETUP.md#set-up-your-console). Keep your generated files private.

![Phoenix 3DS Builder showing WiiCompiled detection and R5 compatibility under System requirements](docs/update-center.png)

## Updating to V24 Beta 14

**Is Update Center disabled?** Download the full **Windows ZIP** above and extract it to a new folder. Run `WiiCompiler ARM 11.exe` there. This also works if your old builder cannot find Python.

1. If Update Center opens, choose **Beta → Check GitHub → Download & install…**.
2. In **V24 Beta 2 through 13**, click **Restart & Launch New Version**. In **V23 Beta 2** or **V24 Beta 1**, click **Open folder** and run `WiiCompiler ARM 11.exe` in the new folder.
3. Open **Kit V24 Beta 14** (Windows builder **24.0.14**). Select your PAL game, Retro Rewind 6.14.3 and the existing PC output folder. Leave **Smart rebuild** checked. Click **Build**, select your [Retro WFC option](SETUP.md#retro-wfc-on-pal) and wait for **Build complete**.
4. Back up your card. For a matching PAL 6.14.3 installation with working Dev1 settings, use **SD card → Performance only · boot.3dsx** to [update the root launcher](SETUP.md#updating-an-existing-sd-card). If you chose Retro WFC, [check the two network files](SETUP.md#retro-wfc-on-pal) separately. The SD updater preserves your settings.

**Offline update** — Keep the [signed offline ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-24.0.0-beta.14.zip) compressed. In step 1, choose **Open offline update… → Install update…** instead.

You can verify either ZIP against the [SHA-256 checksums for the current beta](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/SHA256SUMS.txt).

**Coming from V23?** Rebuild from your own files for engine R9. Review the [full SD update](SETUP.md#updating-an-existing-sd-card) if game files have changed. **Versions** lets you verify and open a previous installation.

**Testing online?** If you used a test build, check for [custom drawing settings](SETUP.md#race-performance-in-beta-14). Verify your VR and BR in the [Room Browser](https://rwfc.net/rooms) before racing. Stop if your ratings are missing or incorrect. If you see stutter, note the course, driver count and when it happens.

## Beta feedback

[Report an issue](https://github.com/Keents/Phoenix-3DS-Builder/issues/new/choose) with your release, hardware model, game mode, track, driver count and steps to reproduce it. Please remove private paths and identifiers. Never attach keys, NAND dumps, saves, game files or generated builds.

This independent fan project includes no game image, mod pack or personal console data. See [third-party notices](credits/THIRD-PARTY-NOTICES.md).
