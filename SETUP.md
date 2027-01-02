# Phoenix 3DS Builder · V24 Beta 14 · English

Build a New Nintendo 3DS application from your own **Mario Kart Wii (PAL, RMCP01)** disc and **Retro Rewind 6.14.3**. The builder runs locally on Windows. The kit includes no game image, mod pack, console identity or console keys.

**First installation** — Extract the entire [V24 Beta 14 Windows ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/WiiCompiler-ARM11-24.0.0-beta.14-English.zip) into its own folder on a fixed local drive. Open **WiiCompiler ARM 11.exe**. Choose an empty output folder on the PC outside cloud sync. Keep your previous builder and saves. See [Before you build](#before-you-build) for tool downloads.

**Upgrading for public online races?** Back up your existing launcher. Rebuild from your PAL RMCP01 revision 0 files with Retro WFC enabled, then update the root `boot.3dsx` on your card. Installing the Windows app alone leaves your console unchanged.

1. Choose **Update Center → Beta → Check GitHub → Download & install…**. In V24 Beta 2 through 12, click **Restart & Launch New Version**. In V23 Beta 2 or V24 Beta 1, click **Open folder** and run **WiiCompiler ARM 11.exe** in the new folder.
2. Check for **Kit V24 Beta 14** (Windows builder **24.0.14**). Select your game, Retro Rewind 6.14.3 and the existing PC output folder. Keep **Smart rebuild** checked. Click **Build** and choose **Yes** for [Retro WFC](#retro-wfc-on-pal). Choose **No** if you only play offline.
3. After **Build complete**, use [Performance only · boot.3dsx](#updating-an-existing-sd-card) for a matching installation. Check the [network files](#retro-wfc-on-pal) if you chose online play. Keep your existing 178 MiB launch setup if it already works.

**Python installed but Update Center disabled?** Follow the full Windows ZIP instructions above. An older builder needs Python even for offline updates. In Beta 14, check **System requirements** for the detected Python version. If needed, click **Choose Python…** and select the actual `python.exe` from your trusted Python 3.14+ installation. Phoenix remembers that file for your Windows account. You can leave your system PATH unchanged.

## Discord channels

If you’re new to the server, [join Project Phoenix on Discord](https://discord.gg/9aMBkVS5aq) before opening these links.

- [#faq](https://discord.com/channels/1586545971733598364/1586551898390003846) — Check system requirements and troubleshoot common build problems.
- [#downloads](https://discord.com/channels/1586545971733598364/1586772258830163998) — Get the Windows builder, required tools and setup guide.
- [#releases](https://discord.com/channels/1586545971733598364/1586546497288405202) — Read the latest release notes and find out how to update.

## Update Center

The release number identifies a combination of the Windows builder, Phoenix engine and supported Retro Rewind packs. A new combination can reuse the same Windows application. The installed release notes list changes. This beta starts on the **Beta** channel.

1. Click **Update Center**. The first screen checks your local installation without contacting GitHub. Keep all original builder files together and unmodified.
2. Select **Stable**, **Beta** or **Experimental**. Click **Check GitHub** to request signed release information from the Keents/Phoenix-3DS-Builder GitHub release for that channel. If it is private or unpublished, ask for a signed offline update. No token, console data or game files are sent.
3. For an offline update, choose the correct channel and click **Open offline update…**. Select the [signed V24 Beta 14 offline ZIP](https://github.com/Keents/Phoenix-3DS-Builder/releases/download/phoenix-beta/Phoenix-Offline-Update-24.0.0-beta.14.zip) without extracting it. The full Windows builder ZIP is for a fresh installation.
4. Review changes and confirm **Download & install…** or **Install update…**. V24 tries a smaller block patch for changed components when available. It verifies all resulting files against the signed inventory and falls back to full verified components if needed. V23 and offline installs use full changed components.
5. From V24 Beta 2 onward, click **Restart & Launch New Version** after installing an update. Phoenix verifies the files again and waits for the new builder window before closing the old one. Reselect your inputs there. If you close Update Center, reopen it to find the update on the same channel. **Open folder** is still available.
6. Start the build from the updated **Kit V24 Beta 14** window. If a build step reports an unexpected text or object, verify the original PAL revision, the Retro Rewind 6.14.3 pack and LLVM 23.1.3. Try a new empty PC output folder before changing your SD card.
7. **Versions** lists signed sibling installations and checks the selected folder before launch. Keep only the extracted release files there. Choose the entire compatible release. Switching versions leaves previous outputs and cards in place. Experimental is an opt-in channel. Use a separate output for untested changes.

**Return to a previous release** — Keep the two builder folders side by side with their original names. From the newer one choose **Restore previous version…**. After verification open the previous folder and start its executable. You can also start the previous builder directly. This switches the PC tools only. If the card has already changed, use your own backups.

A new Retro Rewind pack needs a matching signed profile. Updates never include a game or mod pack. Keep the files in the extracted kit together.

## Engine R9

Beta 14 brings engine R9. It is R8 with a wider view of the course, a steadier picture in full online rooms and a fix for losing Wi-Fi during a race. The builder translates your game once, writes most functions in a faster form and adds changed copies for the second and third core. The finished code is made on your PC. Rebuild there to apply engine updates, then follow [Updating an existing SD card](#updating-an-existing-sd-card). R9 needs exactly LLVM 23.1.3. The system check stops early with another version.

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

**Keep WiiCompiled 0.9.14 or 0.9.15 installed.** If an older Phoenix builder asks you to switch to 0.2.36, update Phoenix and check for **Kit V24 Beta 14**. Select your WiiCompiled installation and click **Recheck**. You should see **R5 compatibility**. If you already use WiiCompiled 0.2.36, skip to [Build on your PC](#build-on-your-pc).

Engine R9 uses the translator and some source files from WiiCompiled 0.2.36 alongside your installed files. When you click **Build** for the first time, choose one of these options.

- **Download** fetches the official WiiCompiled 0.2.36 Windows setup from GitHub (386 MB).
- **Choose setup…** lets you build offline with a copy of [WiiCompiled-Setup.exe from the 0.2.36 release](https://github.com/patchzyy/Wiicompiled/releases/tag/v0.2.36). Select the file in Phoenix and leave the installer closed. The Phoenix offline update ZIP is separate and contains no WiiCompiled setup file.

Phoenix verifies the setup file’s SHA-256 checksum and reads the required files without running the installer. It stores a 39 MB cache in `%LOCALAPPDATA%\Phoenix 3DS Builder`. Future builds can use that cache offline. Your installed copy and WheelWizard settings stay unchanged.

## Build on your PC

1. Extract the entire ZIP into a local folder. Keep the executable, `kit`, `games` and `wiicompiler` together.
2. Open **WiiCompiler ARM 11.exe**. Under **Wii disc image or extracted game folder**, choose **File…** or **Folder…**.
3. Under **Wii or vWii console files**, add console keys if needed. To import Miis and a save, select your own Wii `nand.bin` or vWii `slccmpt.bin` and the matching keys. Skip the import to use the Miis from your 3DS.
4. Select **RetroRewind6** or its parent folder. Choose a dedicated **Output folder** on a local drive. Keep this folder separate from the input files.
5. Check **System requirements**. After fixing a missing file or freeing up space, click **Recheck**. Click **Build** and follow the [R5 compatibility prompt](#r5-compatibility) if it appears.
6. In **Retro WFC • V24 Beta 14**, choose **Yes** to include the PAL module or **No** to build for offline play. **Cancel** returns to the builder.
7. Wait for **Build complete**, then click **Open folder**.

Keep `phoenix-build.json`, `phoenix-complete.json`, `SD-Card` and `work` together. Smart rebuild checks content, dependencies, compiler and previously generated objects. Compatible patches can reuse work even when the builder moves. An interrupted build must finish before an SD update. Choose an empty output for a different game or pack. Keep the output off the SD card and separate from any V22 installation.

## Retro WFC on PAL

**Yes** downloads the [PAL module](https://rwfc.net/api/wfc/payload?g=RMCPD00) from `rwfc.net` for this build. Phoenix checks the 30,720-byte file against the Beta 14 SHA-256 checksum. WiiCompiled validates the module, and Phoenix checks that the online initialization and rating functions were included in the translation. The module becomes part of your private `boot.3dsx`.

If the service changes the file, the build stops. Keep your working launcher and check [#releases](https://discord.com/channels/1586545971733598364/1586546497288405202) for a compatible version. You can also choose **No** to build for offline play. That build disables game networking even if your SD card still has online settings. To enable Retro WFC later, rebuild with **Yes** and update the launcher.

**No button is needed.** Builds before Beta 12 connected you to other players only if you held **R** while Phoenix started.

**Check these files before going online.** For a fresh online build, Phoenix creates `wc-phoenix-net.txt` and `wc-phoenix-hosts.txt` in the root of the PC's `SD-Card` folder. A rebuild preserves files already there. The SD updater leaves both files on your card alone.

- If either file is missing on the card, copy it from the root of the completed online build's `SD-Card` folder to the card root.
- A value of `1` in `wc-phoenix-net.txt` enables networking for an online build. If you previously turned it off, review that choice before changing it. Preserve custom host rules and compare them with a fresh online build if login fails.
- Keep your own private profile. After login, check that your VR and BR match the [Retro WFC Room Browser](https://rwfc.net/rooms) before racing. Stop if either rating is missing or incorrect.

The [signed offline update](#update-center) installs the PC tools. It contains neither the PAL module nor the WiiCompiled compatibility setup. To include a verified local module without downloading it during the build, use [the command line](#command-line).

### Race performance in Beta 14

The new engine works in every mode without extra settings. Drawing, sound, effects and parts of the scene and kart calculations run on the second and third core. When the game falls behind, Phoenix leaves out the next picture before its calculation starts. The race keeps its 60 steps per second. No changes to Dev1 or network settings are needed for a working online installation.

**Used an earlier test build?** If the root of your SD card contains a custom `wc-phoenix-vs.txt`, it overrides the new drawing settings. To use the Beta 14 defaults, move that file to your PC backup before starting Phoenix. Restore it to recover your previous settings. If the file is absent, skip this step.

On a New 3DS, the Beta 13 engine ran in nine online races with three to twelve drivers without a crash. A test build with the wider view ran in five online races with nine to eleven drivers at 27 to 43 pictures per second. Courses and rooms differ a lot. The simpler distant boxes and the Wi-Fi fix have been tested on the PC. Results from a console are pending for Beta 14.

**Steadier picture in full rooms:** this is on by default and starts working when an online race drops to about 30 pictures per second. To turn it off, create a text file named `wc-phoenix-takt.txt` in the root of your SD card with the single character `0`.

**Keep the lid open while you are online.** Closing it turns Wi-Fi off and ends your online session. Press **A** on the connection error to return to the menu and go online again.

**Did the game stop with text on the lower screen?** Take a photo and press **START**. Beta 14 shows an address behind `missing-guest-target`. Include that photo when you report the crash.

To help test Beta 14, record the course, driver count and any stutter or visual glitches during the race. Include any disconnects when you [report an issue](https://github.com/Keents/Phoenix-3DS-Builder/issues/new/choose). Keep network logs and personal identifiers private.

## If the audio check fails

The runtime requires exactly 4,096 bytes in `dsp_coef.bin`. A missing or truncated file can cause startup error 81. Repair your WiiCompiled installation on the PC and click **Recheck**. The builder checks `BuildWorkspace/runtime/assets/dsp/dsp_coef.bin` before compilation. It compares the staged audio file with the installation again before replacing `boot.3dsx`. This checks size and copy integrity. It cannot identify an incorrect 4,096-byte source file.

For incremental builds the builder compares the contents of `version.txt`, `Binaries/Code.pul` and `boot.3dsx` even when their sizes and timestamps match. It updates the launcher last. If a build stops, rerun it before copying any files to the card.

## Set up your console

1. Back up the entire SD card to your PC, including your original root `boot.3dsx`, `luma/config.ini` and saves. Resolve any card errors before copying files. **Phoenix replaces the root launcher.** The Homebrew Launcher icon will then open Phoenix.
2. Copy the **contents** of the completed `SD-Card` folder to the card root. Preserve existing saves and settings when merging folders. Leave `work` on your PC. For online play, [check the network files](#retro-wfc-on-pal).
3. V24 requires the New 3DS **178 MiB** memory layout. Keep a working launch setup or configure [optional Dev1 autoboot](#optional-dev1-autoboot-on-new-3ds) after the manual installation. Setting the memory value alone does not enable autoboot. Starting V24 in normal memory can show error 82.
4. Safely eject the card, insert it with the console off, then power on. Allow extra time for the first start.

To change the in-game language after the title screen, choose **Settings → Settings → Misc → Language → Save**. The builder remains in English.

Retro Rewind keeps a separate save on the Wii SD card. If needed, back up your saves first and copy the `RetroWFC` folder from `riivolution/save/` to `3ds/wiicompiled-arm11/private-profile/NAND/riivolution-sd/riivolution/save/`. Keep the finished card folder private. It contains game files and may contain your personal saves. The builder does not copy your console keys to the card.

## Updating an existing SD card

1. Back up the whole card first. Use an existing Phoenix installation on a healthy removable FAT32 card. Windows must confirm its health. For first-time setup follow [Set up your console](#set-up-your-console).
2. Select **SD card**. Choose the PC output containing `work` and `SD-Card`, then the correct removable drive. **Performance only · boot.3dsx** replaces just the root launcher after checking the matching game, pack, audio and bundle index. Use **Update changed installation files** for a full comparison if assets changed. Both actions preserve Luma settings and your [network files](#retro-wfc-on-pal).
3. Choose **Preview changes**. Check the drive, file count and backup size before selecting **Apply changes…**. Before writing, Phoenix verifies a private backup under `SD-Backups` in your PC output. It includes the existing boot file, affected files and recognized Phoenix saves. Keep the backup private.
4. Keep the card connected until verification finishes. On error, stop using the card and keep the PC backup. **Restore from a PC backup** accepts the matching backup folder and same volume. It restores installation files, leaves live saves in place and may remove unchanged files added by that update. It refuses to overwrite a later conflicting change.

### Optional Dev1 autoboot on New 3DS

**Phoenix will start whenever you power on the console.** This separate SD card action also updates changed installation files and replaces the root `boot.3dsx`. If you already have a working 178 MiB setup, you can skip it.

1. Confirm you have a New 3DS, New 3DS XL or New 2DS XL with the standard Homebrew Launcher title installed and working. The PC cannot check the model or title. This option supports the [Luma3DS v13.5](https://github.com/LumaTeam/Luma3DS/releases/tag/v13.5) configuration format 3.16 with the default title and HOME Menu launch path. Phoenix leaves DSi autoboot, custom title takeovers and direct NS launch setups alone.
2. Choose **SD card → Phoenix + Dev1 autoboot (New 3DS)**. Select your completed Beta 14 PC output and the existing card. If the game, pack, audio or bundle differs, review a full SD update first.
3. Choose **Preview changes** and check the drive, file count and startup settings. **Apply changes…** asks for confirmation. Phoenix verifies the PC backup, updates changed files and installs the launcher before enabling autoboot. In `luma/config.ini`, it sets `autoboot_mode = 3ds` under `[boot]` and `autoboot_3ds_app_mem_type = 1` under `[autoboot]`. It leaves `boot.firm`, `use_dev_unitinfo` and other Luma settings unchanged.
4. Save the backup path. Once verification finishes, eject the card safely and power on with the card inserted. Dev1 provides 178 MiB during autoboot. A regular launch from the HOME Menu still uses normal memory.

**To undo the change**, use Beta 14 and choose **SD card → Restore from a PC backup**. Select the same card and the matching folder inside `SD-Backups`, preview the changes and confirm. This restores the launcher, affected files and startup settings from immediately before that update. Your current saves stay in place. If you copied Phoenix manually first, keep your separate original launcher backup. Versions before V24 Beta 6 cannot read Dev1 backups.

A firmware, configuration or file change after the backup can block automatic restore. Keep your original card backup for recovery.

### Luma3DS configuration

Use this menu to check the autoboot setting or to turn it off if startup fails. **Selecting 3DS here does not set Dev1.** Phoenix still needs the [178 MiB memory setting](#optional-dev1-autoboot-on-new-3ds).

1. Turn the console fully off. Hold **SELECT**, then press **POWER** while keeping **SELECT** held until **Luma3DS Configuration** appears. Holding **START** while powering on opens GodMode9 or the chainloader instead. See the [3DS Hacks Guide](https://3ds.hacks.guide/finalizing-setup.html).
2. Check the boot source at the bottom of the screen. The photo shows **Booted from CTRNAND via B9S**. If your console shows this too, verify which configuration it uses before making changes. Phoenix edits only `luma/config.ini` on the SD card.
3. Use the D-pad to select **Hbmenu autoboot** and press **A** until **3DS** is marked with an **x**. Choose **Off** to stop automatic startup. Your root launcher stays in place.
4. **Optional CPU setting** — The photo shows **New 3DS CPU → Clock+L2**. To match it, highlight that row and press **A** until **Clock+L2** is marked. This setting is separate from Dev1. Luma warns that it can cause problems in some games. If that happens, restore your previous CPU setting. Leave unrelated options unchanged.
5. Press **START** to save and exit.

<a href="docs/luma3ds-autoboot.png"><img src="docs/luma3ds-autoboot.png" alt="Luma3DS v13.5 showing New 3DS CPU set to Clock+L2 and Hbmenu autoboot set to 3DS" width="460"></a>

*Luma3DS v13.5 with Clock+L2 and 3DS selected. Click the photo to enlarge it.*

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

The example builds for offline play. For Retro WFC, replace `--offline` with `--download-wfc` or `--wfc-module "D:\Downloads\payload.RMCPD00.bin"`. Without any of these flags, Phoenix checks for a compatible module in the selected WiiCompiled installation. A missing or mismatched module stops that build.

For the first `build` with WiiCompiled 0.9.14 or 0.9.15, append `--download-r5` for a one-time download or `--r5-setup "D:\Downloads\WiiCompiled-Setup.exe"` to use the official 0.2.36 setup file offline. Once Phoenix has verified and cached the files, you can omit that option. To select a specific installation, add `--wiicompiled "D:\WheelWizard Data\Recomp\Install"` to `check` or `build`.

```powershell
python -B -m wiicompiler check
python -B -m wiicompiler look "D:\Games\My disc.rvz"
python -B -m wiicompiler pack "D:\Mods\RetroRewind6"
python -B -m wiicompiler build "D:\Games\My disc.rvz" --out "D:\Builds\PAL" --retro-rewind "D:\Mods\RetroRewind6" --jobs 4 --smart --offline
python -B -m wiicompiler updates versions
python -B -m wiicompiler sd launcher "D:\Builds\PAL" --card F:\
```

## Development

- The Python package in `wiicompiler/` uses the standard library. Run `python -B -m unittest discover -s tests` for its tests.
- Run `python app/build_app.py` to rebuild the C# window on Windows.
- `games/` describes supported game revisions. `kit/` holds runtime sources and the changes applied to files from the user's own WiiCompiled installation.
- The ARM lookup logic is in `kit/guest/src/call_table.S`. The builder generates the address tables for each game build. Run `python -B -m unittest discover -s tests -p test_dispatch.py` to check cache hits and misses.
- The resulting application uses WiiCompiled and code from Dolphin (GPL-2.0-or-later). Read the [third-party notices](credits/THIRD-PARTY-NOTICES.md) and [GNU GPL version 2](credits/GPL-2.0.txt).
