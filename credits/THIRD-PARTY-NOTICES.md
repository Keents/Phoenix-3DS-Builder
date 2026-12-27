# Third-party notices

These notices identify material used by Phoenix and by the tools it works with. Each notice applies to the material it names. This document does not assign a license to Phoenix as a whole.

## Dolphin Emulator

[Dolphin Emulator](https://github.com/dolphin-emu/dolphin) provides code and technical references used in the runtime. The Dolphin-derived material identified below is licensed under the GNU General Public License, version 2 or any later version (`GPL-2.0-or-later`). See the accompanying [GNU GPL version 2](GPL-2.0.txt).

The Phoenix source file `kit/runtime/src/parts/net/es/es_device.cpp` credits Dolphin's `Source/Core/Core/IOS/IOSC.cpp` for the shared default identity constants. The following credits come from the corresponding WiiCompiled runtime headers and source files.

| Component | Upstream material | Copyright notice |
|---|---|---|
| Console identity and certificate formats in `wii_es_crypto.h` | `Source/Core/Core/IOS/IOSC.cpp` and `Source/Core/Common/Crypto/ec.cpp` | Copyright 2010 Dolphin Emulator Project. Copyright 2007,2008 Segher Boessenkool. |
| PowerPC reciprocal and reciprocal square root estimates in `ppc_isa_float.h` | `Source/Core/Common/FloatUtils.cpp` | Copyright 2018 Dolphin Emulator Project. |
| Riivolution parsing and path resolution in `riivolution_contract.h` and `riivolution.cpp` | `DiscIO/RiivolutionParser.h`, `DiscIO/RiivolutionParser.cpp` and `DiscIO/RiivolutionPatcher.cpp` | Copyright 2021 Dolphin Emulator Project. |

The builder's RVZ and WIA reader also cites Dolphin's `docs/WiaAndRvz.md` format documentation.

## Separately installed software and user inputs

The build uses the user's own WiiCompiled installation. Phoenix supplies source changes and build instructions. The build references dependencies including Crypto++, pugixml and toml11 from the local toolchain. See the respective distributions for their notices and license terms.

The builder requires a compatible game and Retro Rewind pack supplied by the user. Game data, mod files and personal console data are outside this source kit. Keep your generated console build and personal files private.
