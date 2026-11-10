# CrossBaseCrafting

Share regular chests and food containers across your Palworld bases so crafting and building can use resources without manually moving items.

## Features

- Share regular storage chests and food containers between bases in the same guild.
- Use shared materials for crafting and building.
- Discover storage modules as bases load and unload.
- Restore tracked container registrations when changing worlds.
- Disable sharing safely if an unexpected runtime error occurs.

## Requirements

- Palworld for Windows.
- UE4SS with support for native C++ mods.
- The `UE4SSExperimentalPW` dependency included with the Workshop package.

## Installation

Subscribe to [CrossBaseCrafting on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3777415700), launch Palworld once, then enable **CrossBaseCrafting** in UE4SS Mod Management. Apply the change and restart the game if requested.

For a manual installation, the installed mod directory must contain `Info.json` and `dlls/main.dll`. Do not copy the C++ source files or build folders into the game.

## Configuration

All settings in `config.txt` are optional. Edit the file next to the installed mod and restart the game to apply changes.

| Setting | Default | Description |
|---|---:|---|
| `verbose` | `true` | Write detailed diagnostics to `UE4SS.log`. |
| `reconcile_interval_s` | `120` | Full safety reconciliation interval in seconds; `0` runs only after world load. |
| `post_load_delay_ms` | `3000` | Delay before the first reconciliation after world load. |
| `container_classes` | `PalMapObjectItemChestModel, PalMapObjectPalFoodBoxModel` | Comma-separated storage classes shared between bases. |
| `camp_class` | `PalBaseCampModel` | Internal base class name. |
| `storage_class` | `PalBaseCampModuleItemStorage` | Internal storage module class name. |
| `register_function` | `OnAvailableConcreteModel_ServerInternal` | Internal storage registration function. |
| `unregister_function` | Auto-detected | Set only when an update renames the corresponding function. |

## Compatibility

- Supported in single-player and host/listen-server worlds.
- Dedicated servers are not supported by this build.
- Shared storage is limited to bases belonging to the same guild.
- Palworld updates may require a compatibility update.

## Development

Build with CMake 3.22+, Ninja, an x64 MSVC toolchain, and a checked-out RE-UE4SS source tree:

```powershell
cmake -S . -B build -G Ninja -DRE_UE4SS_DIR="<path-to-RE-UE4SS>" -DCMAKE_BUILD_TYPE=Game__Shipping__Win64
cmake --build build --target CrossBaseCrafting
```

The resulting native library is named `CrossBaseCrafting.dll`. The packaged mod loads it as `dlls/main.dll`.

## Links

- [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3777415700)
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)

## License

See [LICENSE](LICENSE). The mod is free to use under the included use-only terms; source redistribution and derivative works are not permitted.