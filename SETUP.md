# WiiCompiler ARM 11 · V23 Beta 2 · English

Build a New Nintendo 3DS application from your own **Mario Kart Wii (PAL, RMCP01)** disc and **Retro Rewind 6.14.3**. The builder runs locally on Windows. The kit includes no game image, mod pack, console identity or console keys.

**First installation** — Extract the full Windows ZIP into its own folder on a fixed local drive. Open **WiiCompiler ARM 11.exe**. Use an empty PC output folder for your first V23 build. Keep your previous builder, game output and saves. If you have the local V23 preview, use the full public ZIP once to switch update sources. See **Before you build** below for tools.

## Update Center

The release number identifies one tested combination of the Windows builder, Phoenix engine and supported Retro Rewind packs. A new combination can reuse the same Windows application. The installed release notes list changes. This beta starts on the **Beta** channel.

1. Click **Update Center**. The first screen checks your local installation without contacting GitHub. Keep all original builder files together and unmodified.
2. Select **Stable**, **Beta** or **Experimental**. Click **Check GitHub** to request signed release information from the Keents/Phoenix-3DS-Builder GitHub release for that channel. If it is private or unpublished, ask for a signed offline update. No token, console data or game files are sent.
3. For an offline update, choose the correct channel and click **Open offline update…**. Select the complete Phoenix offline update ZIP without extracting it. The full Windows builder ZIP is for a fresh installation.
4. Review the version, components, supported packs and release notes. Confirm **Download & install…** or **Install update…**. GitHub downloads only changed components. The program checks the signature and file hashes before completing a new folder next to this builder.
5. Click **Open folder**, close this builder, then start **WiiCompiler ARM 11.exe** in the new folder. Both versions remain available. No game output, console files or SD card are updated by this operation.
6. Build again from your own game and supported mod pack to get engine fixes. Use a fresh output when prompted. Keep your old output for comparison. Back up the entire SD card and saves before transferring files.

**Return to a previous release** — Keep the two builder folders side by side with their original names. From the newer one choose **Restore previous version…**. After verification open the previous folder and start its executable. You can also start the previous builder directly. This switches the PC tools only. If the card has already changed, use your own backups. **Restore standard…** is a different operation for a private C76IP launcher.

A new Retro Rewind folder needs an approved profile matching both its version and its original Code.pul. Changes to the game code may need a new engine or translator. An update does not supply the mod pack. Do not edit the profile or replace individual files inside the kit.

## Engine R4

**Build** compiles the R4 stream helper and graphics comparisons directly from source. You need your own game and mod files. No separate launcher is required for these changes.

The stream helper keeps the first fourteen 16 KiB blocks of an eligible course stream for later reuse. It falls back to the original read path when the data is unavailable. The extra buffer reserves 224 KiB plus a small amount of tracking state. The render thread compares the same raster and pixel bytes in aligned groups on supported layouts. Other layouts keep the existing comparison.

The V23 standard kit retains the V22 scheduler, vertex checks and game-specific lookup tables. It does not regenerate the C76IP scene worker, recorder branch, layout-specific prefetch tables or full rendering pipeline. Use the optional launcher switch below if you already have the exact C76IP binary. No frame rate is guaranteed.

The earlier R3 change reduces waiting during some function lookups in the generated game. It keeps the same address checks and fallback. This update requires no firmware change. Its effect on frame rate has yet to be measured on a New 3DS.

The kit still checks for a contiguous block of memory before keeping an optional texture copy larger than 1 MiB. If the check fails, the game can still display the texture. It may have to convert it again later. This check targets memory pressure in menus.

The kit retains R1's faster calculation for eligible square roots and the scheduler check for the main game thread's next wake-up time. The standard calculation handles values outside the optimized range. This kit has its own version number and does not include the experimental race worker from C51HP.

## Optional private C76IP launcher

The **Build** button compiles the standard **R4** runtime from your own files. The separate **Use C76IP…** button accepts an existing **New 3DS Phoenix R** binary for a completed PC output. The kit contains a release fingerprint only. It cannot compile C76IP from this kit or obtain a launcher for you.

1. Finish a standard PAL build with Retro Rewind 6.14.3 and wait for **Build complete**. For an existing build, choose the PC output folder that holds both **work** and **SD-Card**. Keep the folder private, outside cloud sync. Close any other builder using it.
2. Click **Use C76IP…** and choose your separately supplied C76IP .3dsx on a fixed PC drive. Check the destination and fingerprint. Choose **Yes** to switch, or **No** to leave your files unchanged.
3. Wait for verification. The log shows the new SHA-256 and a unique backup in **work**. Only the launcher's copy in the PC card folder changes. Previous backups, saves, settings and the original linked launcher stay in place. The tool makes no connection to an online service and never installs a file on a physical card.
4. To go back, select the same PC output and click **Restore standard…**. This uses the original linked launcher and also backs up the active beta. Restore before rebuilding here. You can also build into a different folder.

The beta check compares the private launcher with the release fingerprint in this kit. It also checks the standard link record, staged PAL executable and static module, mod version and binary, audio file length and profile marker. It does not check every asset or establish hardware performance. Only use a trusted, complete kit. A local checksum cannot authenticate its own release. If verification fails after replacement, leave the output on the PC and inspect the backup before proceeding.

The **verify** command checks the standard output. With C76IP active, use **beta** instead. The examples below only inspect the PC output. To authorize a change from the command line, repeat the selected action with **--expect** followed by the current launcher's SHA-256 from the review result. A plain **beta** command without an action never writes a file.

~~~powershell
python -B -m wiicompiler beta "D:\Builds\PAL"
python -B -m wiicompiler beta "D:\Builds\PAL" --file "D:\Private\C76IP.3dsx"
python -B -m wiicompiler beta "D:\Builds\PAL" --restore
~~~


## Check your launcher

This version keeps the verified launcher checks from V22-R3. The window shows **Updated** or **Reused** in the build log, followed by the verified byte count and SHA-256. Before replacing the existing launcher, the builder reads the new copy back and compares it with the original link record. A failed launcher check leaves the previous launcher in place. Other output files can already have changed. Wait for **Build complete** before copying anything.

To check the launcher again, open PowerShell in this kit folder and run the command below. Replace the example with the PC output folder that contains both work and SD-Card.

~~~powershell
python -B -m wiicompiler verify "D:\Builds\PAL"
~~~

The command reads three PC files. It compares the final link record, the linked launcher and the copy in the output folder. It works with an existing R3 build, including the previous folder name where applicable. If the check fails, rebuild in the same PC output folder. Keep the work folder if you want to run this check again.

This check covers the launcher on your PC. It does not test the console, the SD card, a mod pack or a save, and it cannot authenticate a build record that someone has changed.

## Before you build

| Requirement | What to provide |
|---|---|
| Console | New Nintendo 3DS, New Nintendo 3DS XL or New Nintendo 2DS XL with Luma3DS. Earlier models are unsupported. |
| Windows PC | Windows 10 or 11, 64-bit, 8 GB RAM and at least 10 GB of free space on the output drive. |
| Build tools | Python 3.14 or newer, LLVM 23, devkitPro with the `3ds-dev` package and WiiCompiled 0.2.36 for PC. |
| Game | An unmodified PAL disc image in ISO, WBFS, CISO, GCZ, RVZ or WIA format, or an extracted game folder. |
| Mod | The `RetroRewind6` folder for 6.14.3, including the original `Binaries/Code.pul`. |
| Console files | RVZ, WIA and extracted folders work without a key file. For encrypted discs, select your own `keys.bin` or `otp.bin`. |

Other disc regions and games can be identified. Only the PAL version with this mod pack has a complete build profile. The window checks your game revision, the mod version, the mod binary and your installed tools before enabling **Build**.

## Build on your PC

1. Extract the entire ZIP into a local folder. Keep the executable, `kit`, `games` and `wiicompiler` together.
2. Open **WiiCompiler ARM 11.exe**. Under **Wii disc image or extracted game folder**, choose **File…** or **Folder…**.
3. Under **Wii or vWii console files**, add console keys if needed. To import Miis and a save, select your own Wii `nand.bin` or vWii `slccmpt.bin` and the matching keys. Skip the import to use the Miis from your 3DS.
4. Select **RetroRewind6** or its parent folder. Choose a dedicated **Output folder** on a local drive. Keep this folder separate from the input files.
5. Check **System requirements**. After fixing a missing file or freeing up space, click **Recheck** to refresh the results. Click **Build**, then **Open folder** once the build finishes.

Keep the output record `phoenix-build.json` alongside `SD-Card` and `work`. The card folder holds the files for your console. The work folder holds intermediate files. You can resume an interrupted build or repeat it with matching inputs. If the game, profile, pack code or build sources change, choose a new empty local PC folder. Never point the output at an SD card or an old V22 installation.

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

## Command line

Run these commands from the extracted kit folder. Each command prints JSON records. Use `--help` for the full list of options.

```powershell
python -m wiicompiler check
python -m wiicompiler look "D:\Games\My disc.rvz"
python -m wiicompiler pack "D:\Mods\RetroRewind6"
python -m wiicompiler build "D:\Games\My disc.rvz" --out "D:\Builds\PAL" --retro-rewind "D:\Mods\RetroRewind6" --jobs 4
```

## Development

- The Python package in `wiicompiler/` uses the standard library. Run `python -B -m unittest discover -s tests` for its tests.
- Run `python app/build_app.py` to rebuild the C# window on Windows.
- `games/` describes supported game revisions. `kit/` holds runtime sources and the changes applied to files from the user's own WiiCompiled installation.
- The ARM lookup logic is in `kit/guest/src/call_table.S`. The builder generates the address tables for each game build. Run `python -B -m unittest discover -s tests -p test_dispatch.py` to check cache hits and misses.
- The resulting application uses WiiCompiled and code from Dolphin (GPL-2.0-or-later). Read the [third-party notices](credits/THIRD-PARTY-NOTICES.md) and [GNU GPL version 2](credits/GPL-2.0.txt).
