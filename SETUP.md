# Phoenix 3DS Builder · V24 Beta 5 · English

Build a New Nintendo 3DS application from your own **Mario Kart Wii (PAL, RMCP01)** disc and **Retro Rewind 6.14.3**. The builder runs locally on Windows. The kit includes no game image, mod pack, console identity or console keys.

**First installation** — Extract the entire [V24 Beta 5 Windows ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.5-English.zip) into its own folder on a fixed local drive. Open **WiiCompiler ARM 11.exe**. Choose an empty output folder on the PC outside cloud sync. Keep your previous builder and saves. See [Before you build](#before-you-build) for tool downloads.

**Upgrading to V24 Beta 5** — Choose **Update Center → Beta → Check GitHub → Download & install…**. In V24 Beta 2, 3 or 4, click **Restart & Launch New Version**. In V23 Beta 2 or V24 Beta 1, click **Open folder** and run **WiiCompiler ARM 11.exe** in the new folder. Look for **Kit V24 Beta 5**. Rebuild if you are upgrading from V23 and want engine R5. This release updates the Windows builder to **24.0.4**. Existing V24 games and SD cards need no changes.

**Python installed but Update Center disabled?** Follow the full Windows ZIP instructions above. An older builder needs Python even for offline updates. In Beta 5, check **System requirements** for the detected Python version. If needed, click **Choose Python…** and select the actual `python.exe` from your trusted Python 3.14+ installation. Phoenix remembers that file for your Windows account. You can leave your system PATH unchanged.

## Discord channels

If you’re new to the server, [join Project Phoenix on Discord](https://discord.gg/9aMBkVS5aq) before opening these links.

- [#faq](https://discord.com/channels/1586545971733598364/1586551898390003846) — Check system requirements and troubleshoot common build problems.
- [#downloads](https://discord.com/channels/1586545971733598364/1586772258830163998) — Get the Windows builder, required tools and setup guide.
- [#releases](https://discord.com/channels/1586545971733598364/1586546497288405202) — Read the latest release notes and find out how to update.

## Update Center

The release number identifies a combination of the Windows builder, Phoenix engine and supported Retro Rewind packs. A new combination can reuse the same Windows application. The installed release notes list changes. This beta starts on the **Beta** channel.

1. Click **Update Center**. The first screen checks your local installation without contacting GitHub. Keep all original builder files together and unmodified.
2. Select **Stable**, **Beta** or **Experimental**. Click **Check GitHub** to request signed release information from the Keents/Phoenix-3DS-Builder GitHub release for that channel. If it is private or unpublished, ask for a signed offline update. No token, console data or game files are sent.
3. For an offline update, choose the correct channel and click **Open offline update…**. Select the [signed V24 Beta 5 offline ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-24.0.0-beta.5.zip) without extracting it. The full Windows builder ZIP is for a fresh installation.
4. Review changes and confirm **Download & install…** or **Install update…**. V24 tries a smaller block patch for changed components when available. It verifies all resulting files against the signed inventory and falls back to full verified components if needed. V23 and offline installs use full changed components.
5. From V24 Beta 2 onward, click **Restart & Launch New Version** after installing an update. Phoenix verifies the files again and waits for the new builder window before closing the old one. Reselect your inputs there. If you close Update Center, reopen it to find the update on the same channel. **Open folder** is still available.
6. To install an engine update and rebuild in one step, select the game, pack and output in the main window first. Choose **Install performance patch & rebuild** when the update changes the engine. The current window runs the new engine with your inputs. Reopen **Update Center** after the build to switch to the new window.
7. **Versions** lists signed sibling installations and checks the selected folder before launch. Keep only the extracted release files there. Choose the entire compatible release. Switching versions leaves previous outputs and cards in place. Experimental is an opt-in channel. Use a separate output for untested changes.

**Return to a previous release** — Keep the two builder folders side by side with their original names. From the newer one choose **Restore previous version…**. After verification open the previous folder and start its executable. You can also start the previous builder directly. This switches the PC tools only. If the card has already changed, use your own backups.

A new Retro Rewind pack needs a matching signed profile. Updates never include a game or mod pack. Keep the files in the extracted kit together.

## Engine R5

The standard builder includes R5. It checks vertex data and skips redundant graphics commands where the renderer can verify the same state. Rebuild on your PC to apply engine updates, then follow [Updating an existing SD card](#updating-an-existing-sd-card). Actual frame rates vary by scene and device.

## Before you build

| Requirement | What to provide |
|---|---|
| Console | New Nintendo 3DS, New Nintendo 3DS XL or New Nintendo 2DS XL with [Luma3DS](https://github.com/LumaTeam/Luma3DS/releases/latest). Earlier models are unsupported. |
| Windows PC | Windows 10 or 11, 64-bit, 8 GB RAM and at least 10 GB of free space on the output drive. |
| Build tools | Install the [four Windows tools](#windows-tool-downloads) below. |
| Game | An unmodified PAL disc image in ISO, WBFS, CISO, GCZ, RVZ or WIA format, or an extracted game folder. |
| Mod | Extract [Retro Rewind 6.14.3 (full ZIP, 2.06 GB)](https://cdn.update.rwfc.net/RetroRewind/zip/6.14.3-full.zip). Select the `RetroRewind6` folder containing `Binaries/Code.pul`. An update patch alone is incomplete. |
| Console files | RVZ, WIA and extracted folders work without a key file. For encrypted discs, select your own `keys.bin` or `otp.bin`. |

Other disc regions and games can be identified. Only the PAL version with this mod pack has a complete build profile. The window checks your game revision, the mod version, the mod binary and your installed tools before enabling **Build**.

### Windows tool downloads

Install these tools on your PC before your first build. If you already have a compatible version, keep it.

| Tool | What to choose on 64-bit Windows |
| --- | --- |
| [Python 3.14.11](https://www.python.org/downloads/release/python-31411/) | Use the **Windows installer (64-bit)** if you need to install Python. Phoenix accepts Python 3.14 or newer. Enabling **Add python.exe to PATH** is optional for the builder. |
| [LLVM 23.1.3](https://github.com/llvm/llvm-project/releases/tag/llvmorg-23.1.3) | Under **Assets**, choose `LLVM-23.1.3-win64.msi`. Keep the default install location so Phoenix can find `clang++.exe`. Phoenix requires LLVM 23. |
| [devkitPro](https://devkitpro.org/wiki/Getting_Started) | Use the graphical installer and select **3DS Development** (`3ds-dev`). This provides devkitARM, libctru, citro3d and the 3DS tools. |
| [WiiCompiled for PC 0.9.15](https://github.com/patchzyy/Wiicompiled/releases/tag/v0.9.15) | For a new installation, open **Assets**, download `WiiCompiled-Setup.exe` and finish setup. If you already have **0.9.15**, **0.9.14** or **0.2.36**, keep it. See [R5 compatibility](#r5-compatibility) for the first build with 0.9.14 or 0.9.15. |

Close and reopen **WiiCompiler ARM 11.exe** after installing the tools. In **System requirements**, click **Recheck**.

If a tool is still missing, check its installation folder.

- **LLVM** — Phoenix looks for `clang++.exe` in `C:\Program Files\LLVM\bin` first, then on `PATH`.
- **devkitPro** — For a custom location, set `DEVKITPRO` to the folder containing `devkitARM`, `libctru` and `tools`.
- **WiiCompiled on another drive** — Phoenix checks WheelWizard’s configured data folder, the default `%APPDATA%\CT-MKWII\Recomp\Install` location and registered standalone installations. You can keep Phoenix and WiiCompiled on separate local drives. If the check fails, click **Choose WiiCompiled…** and select your WheelWizard data folder or the `Recomp\Install` folder containing both `Toolkit` and `BuildWorkspace`. Select the folder itself. The optional `WIICOMPILED_HOME` variable still works.
- **More than one copy?** Automatic detection skips incomplete copies and incompatible versions. Hover over the detected drive letter to see the path. Phoenix remembers a working selection for this Windows account. If it disappears, click **Recheck** to search again. If a translator, project file or DSP check fails, repair your installed version or select a complete, supported installation.

Keep your game files, console keys, NAND dumps, saves and generated builds private. If you need help, share the name of the failed check in [our Discord](https://discord.gg/9aMBkVS5aq) and remove personal paths from any screenshots.

### R5 compatibility

**Keep WiiCompiled 0.9.14 or 0.9.15 installed.** If an older Phoenix builder asks you to switch to 0.2.36, update Phoenix and check for **Kit V24 Beta 5**. Select your WiiCompiled installation and click **Recheck**. You should see **R5 compatibility**. If you already use WiiCompiled 0.2.36, skip to [Build on your PC](#build-on-your-pc).

Engine R5 uses the translator and some source files from WiiCompiled 0.2.36 alongside your installed files. When you click **Build** for the first time, choose one of these options.

- **Download** fetches the official WiiCompiled 0.2.36 Windows setup from GitHub (386 MB).
- **Choose setup…** lets you build offline with a copy of [WiiCompiled-Setup.exe from the 0.2.36 release](https://github.com/patchzyy/Wiicompiled/releases/tag/v0.2.36). Select the file in Phoenix and leave the installer closed. The Phoenix offline update ZIP is separate and contains no WiiCompiled setup file.

Phoenix verifies the setup file’s SHA-256 checksum and reads the required files without running the installer. It stores a 39 MB cache in `%LOCALAPPDATA%\Phoenix 3DS Builder`. Future builds can use that cache offline. Your installed copy and WheelWizard settings stay unchanged.

## Build on your PC

1. Extract the entire ZIP into a local folder. Keep the executable, `kit`, `games` and `wiicompiler` together.
2. Open **WiiCompiler ARM 11.exe**. Under **Wii disc image or extracted game folder**, choose **File…** or **Folder…**.
3. Under **Wii or vWii console files**, add console keys if needed. To import Miis and a save, select your own Wii `nand.bin` or vWii `slccmpt.bin` and the matching keys. Skip the import to use the Miis from your 3DS.
4. Select **RetroRewind6** or its parent folder. Choose a dedicated **Output folder** on a local drive. Keep this folder separate from the input files.
5. Check **System requirements**. After fixing a missing file or freeing up space, click **Recheck** to refresh the results. Click **Build** and follow the [R5 compatibility prompt](#r5-compatibility) if it appears.
6. Wait for **Build complete**, then click **Open folder**.

Keep `phoenix-build.json`, `phoenix-complete.json`, `SD-Card` and `work` together. Smart rebuild checks content, dependencies, compiler and previously generated objects. Compatible patches can reuse work even when the builder moves. An interrupted build must finish before an SD update. Choose an empty output for a different game or pack. Keep the output off the SD card and separate from any V22 installation.

### If the audio check fails

The runtime requires exactly 4,096 bytes in `dsp_coef.bin`. A missing or truncated file can cause startup error 81. Repair your WiiCompiled installation on the PC and click **Recheck**. The builder checks `BuildWorkspace/runtime/assets/dsp/dsp_coef.bin` before compilation. It compares the staged audio file with the installation again before replacing `boot.3dsx`. This checks size and copy integrity. It cannot identify an incorrect 4,096-byte source file.

For incremental builds the builder compares the contents of `version.txt`, `Binaries/Code.pul` and `boot.3dsx` even when their sizes and timestamps match. It updates the launcher last. If a build stops, rerun it before copying any files to the card.

## Set up your console

1. Back up your card and any existing `boot.3dsx`. If your card has read or write errors, resolve those before copying files.
2. Copy the **contents** of the finished card folder to the root of your SD card. Keep existing saves and configuration files when merging folders. Leave `work` on your PC.
3. Check that `autoboot_3ds_app_mem_type` in `luma/config.ini` is set to `1`. A value of `0` can cause startup error 82.
4. Safely eject the card and launch the game through your Homebrew Launcher setup. Allow extra time for the first start.

The game starts offline. To change the in-game language after the title screen, choose **Settings → Settings → Misc → Language → Save**. The builder remains in English.

Retro Rewind keeps a separate save on the Wii SD card. If needed, back up your saves first and copy the `RetroWFC` folder from `riivolution/save/` to `3ds/wiicompiled-arm11/private-profile/NAND/riivolution-sd/riivolution/save/`. Keep the finished card folder private. It contains game files and may contain your personal saves. The builder does not copy your console keys to the card.

## Updating an existing SD card

1. Back up the whole card first. Use an existing Phoenix installation on a healthy removable FAT32 card. Windows must confirm its health. For first-time setup follow [Set up your console](#set-up-your-console).
2. Select **SD card**. Choose the PC output containing `work` and `SD-Card`, then the correct removable drive. **Performance only** updates just `boot.3dsx` after checking the matching game, pack, audio and bundle index. Use **Update changed installation files** for a full comparison, including updated assets. This can take several minutes.
3. Use **Preview changes**. Check the drive, file count and backup size before applying. Phoenix makes a verified private backup under `SD-Backups` in your PC output. It includes the existing boot file, affected files and recognized Phoenix saves. It leaves live saves, settings and console keys alone. Never share the backup.
4. Keep the card connected until verification finishes. On error, stop using the card and keep the PC backup. **Restore from a PC backup** accepts the matching backup folder and same volume. It restores installation files, leaves live saves in place and may remove unchanged files added by that update. It refuses to overwrite a later conflicting change.

## Check your launcher

This version keeps the verified launcher checks from V22-R3. The window shows **Updated** or **Reused** in the build log, followed by the verified byte count and SHA-256. Before replacing the existing launcher, the builder reads the new copy back and compares it with the original link record. A failed launcher check leaves the previous launcher in place. Other output files can already have changed. Wait for **Build complete** before copying anything.

To check the launcher again, open PowerShell in this kit folder and run the command below. Replace the example with the PC output folder that contains both work and SD-Card.

~~~powershell
python -B -m wiicompiler verify "D:\Builds\PAL"
~~~

The command reads three PC files. It compares the final link record, the linked launcher and the copy in the output folder. It works with an existing R3 build, including the previous folder name where applicable. If the check fails, rebuild in the same PC output folder. Keep the work folder if you want to run this check again.

This check covers the launcher on your PC. It does not test the console, the SD card, a mod pack or a save, and it cannot authenticate a build record that someone has changed.

## Command line

Run these commands from the extracted kit folder. Each command prints JSON records. Use `--help` for the full list of options.

For the first `build` with WiiCompiled 0.9.14 or 0.9.15, append `--download-r5` for a one-time download or `--r5-setup "D:\Downloads\WiiCompiled-Setup.exe"` to use the official 0.2.36 setup file offline. Once Phoenix has verified and cached the files, you can omit that option. To select a specific installation, add `--wiicompiled "D:\WheelWizard Data\Recomp\Install"` to `check` or `build`.

```powershell
python -B -m wiicompiler check
python -B -m wiicompiler look "D:\Games\My disc.rvz"
python -B -m wiicompiler pack "D:\Mods\RetroRewind6"
python -B -m wiicompiler build "D:\Games\My disc.rvz" --out "D:\Builds\PAL" --retro-rewind "D:\Mods\RetroRewind6" --jobs 4 --smart
python -B -m wiicompiler updates versions
python -B -m wiicompiler sd launcher "D:\Builds\PAL" --card F:\
```

## Development

- The Python package in `wiicompiler/` uses the standard library. Run `python -B -m unittest discover -s tests` for its tests.
- Run `python app/build_app.py` to rebuild the C# window on Windows.
- `games/` describes supported game revisions. `kit/` holds runtime sources and the changes applied to files from the user's own WiiCompiled installation.
- The ARM lookup logic is in `kit/guest/src/call_table.S`. The builder generates the address tables for each game build. Run `python -B -m unittest discover -s tests -p test_dispatch.py` to check cache hits and misses.
- The resulting application uses WiiCompiled and code from Dolphin (GPL-2.0-or-later). Read the [third-party notices](credits/THIRD-PARTY-NOTICES.md) and [GNU GPL version 2](credits/GPL-2.0.txt).
