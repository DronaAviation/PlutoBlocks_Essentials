# PlutoBlocks Essentials

The Pluto C++ library and the ARM build tools that the PlutoBlocks app downloads to build and flash C++ projects. The app reads this repo's releases and `plutoblocks.json`. Nothing here ships inside the app.

## What's here

| Path | What it is |
| --- | --- |
| `magis-lib/` | Library for **PrimusX** and **PrimusV4** (both use `libPRIMUSX`): `API/`, `PlutoPilot.h`, `version` |
| `magisv2-lib/` | Library for **PrimusX2** and **PrimusV5**: `API/`, `PlutoPilot.h`, `lib/Version/`, `version` |
| `ld/` | Linker scripts |
| `Makefile` | The reference build; the app runs the same steps without `make` |
| `version` | `Repo_Version`: the library version, matching the release tag |
| `families.json` | The boards each library folder builds for |
| `plutoblocks.json` | Which library version the app gives each board family |

The compiled libraries (`lib<TARGET>_<FW>.a`, 85–160 MB each) are too big for git. They live only in the releases, inside `Pluto_Libs_v<version>.zip`.

## Releases

| Release | Assets |
| --- | --- |
| `v<version>` (e.g. `v3.0.1`) | `Pluto_Libs_v<version>.zip`, built by the **Release library** action |
| `v1.0.0` (build tools) | `mac_gcc_arm64_toolchain.zip` (ARM GCC 14.2.1, Apple Silicon), `windows_gcc_toolchain.zip` (ARM GCC 14.2.1, Windows x64), and `Pluto_Libs_v3.0.0.zip` |

The app takes the build tools from the newest release that has them, by these exact file names. Don't rename or delete them: every installed copy of PlutoBlocks relies on them.

To publish a new library version, see [RELEASING.md](RELEASING.md). In short:

### Release checklist

Do the steps in this order. Students get nothing until step 6.

1. **Sync the headers from the firmware.** Copy the public API headers from the firmware repo into the family's `API/` folder:

   | Family | Firmware repo | Headers from |
   | --- | --- | --- |
   | `magisv2-lib` | MagisV2 | `src/main/API/*.h` |
   | `magis-lib` | Magis | `src/main/API/*.h` |

   - Keep the lib's flat layout. Rewrite firmware-only includes: `"API/<name>.h"` becomes `"<name>.h"`, and `"common/axis.h"` becomes `"Comman.h"`. Keep `Comman.h` in step with the firmware's `axis_e` and `angle_e`.
   - Add any new header to `PlutoPilot.h`. Delete headers the firmware removed.
   - Save files with CRLF line endings. `.gitattributes` keeps every byte, so LF files show up as whole-file changes.
   - Check that `PlutoPilot.cpp` still compiles: `arm-none-eabi-g++ -std=gnu++17 -fsyntax-only -I <family> -I <family>/API <family>/PlutoPilot.cpp`.
2. **Set the family's `version`** to the firmware's `FW_Version` and `API_Version`, taken from the firmware `Makefile`.
3. **Set `Repo_Version`** in the top-level `version` file to the new library release number, for example `3.1.0`. This is the library version, not the firmware version.
4. **Commit and push to `main`.** The **Check** action must pass.
5. **Build and publish.** Build each board's `lib<TARGET>_<FW_Version>.a` from the matching firmware. To list the exact names, run `bash .github/scripts/library.sh expect <Repo_Version>`. Publish a release tagged `v<Repo_Version>` with those files attached. The **Release library** action builds `Pluto_Libs_v<Repo_Version>.zip`. Download it and check it.
6. **Roll out.** Set `plutoblocks.json` on `main` to the new `Repo_Version` for each family that changed. Apps install it on their next launch. Do this last: until then, the release reaches nobody.

To roll back, set `plutoblocks.json` to the previous version again.

## How the app picks a version

`plutoblocks.json` on `main` names a library version for each board family:

```json
{ "magis-lib": "3.0.0", "magisv2-lib": "3.0.0" }
```

The app checks it when it starts and installs the named version in the background. It finds that version by the zip's name (`Pluto_Libs_v3.0.0.zip`) on any release. A family can move to an older version the same way. If the file is missing or broken, the app keeps its last good choice. Students can go back one version in Settings › Tools.

An optional `"toolchain": "<release tag>"` pins the build tools to one release.
