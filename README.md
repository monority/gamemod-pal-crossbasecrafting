# CrossBaseCrafting

A Palworld mod that shares regular chests and food containers between bases in the same guild. Crafting and building can use resources from another base without moving items by hand.

## What it does

- Shares regular storage chests and food containers between bases in the same guild.
- Uses shared materials for crafting and building.
- Discovers storage modules as bases load and unload.
- Restores tracked container registrations when changing worlds.
- Disables sharing safely if an unexpected runtime error occurs.

## Requirements

- Palworld for Windows.
- UE4SS with support for native C++ mods.
- The `UE4SSExperimentalPW` dependency included with the Workshop package.

## Installation

Subscribe to CrossBaseCrafting on Steam Workshop: https://steamcommunity.com/sharedfiles/filedetails/?id=3777415700

Launch Palworld once, then enable CrossBaseCrafting in UE4SS Mod Management. Apply the change and restart the game if requested.

For a manual install, the mod directory must contain `Info.json` and `dlls/main.dll`. Do not copy C++ source files or build folders into the game.

## Configuration

Settings are optional and live in `config.txt` next to the installed mod. Restart the game to apply changes.

| Setting | Default | Purpose |
|---|---:|---|
| `verbose` | `true` | Write detailed diagnostics to `UE4SS.log` |
| `reconcile_interval_s` | `120` | Full safety reconciliation interval; `0` runs only after world load |
| `post_load_delay_ms` | `3000` | Delay before the first reconciliation after world load |
| `container_classes` | `PalMapObjectItemChestModel, PalMapObjectPalFoodBoxModel` | Storage classes shared between bases |
| `camp_class` | `PalBaseCampModel` | Internal base class name |
| `storage_class` | `PalBaseCampModuleItemStorage` | Internal storage module class name |
| `register_function` | `OnAvailableConcreteModel_ServerInternal` | Internal storage registration function |
| `unregister_function` | Auto-detected | Set only when an update renames the function |

## Compatibility

- Supported in single-player and host or listen-server worlds.
- Dedicated servers are not supported by this build.
- Shared storage is limited to bases belonging to the same guild.
- Palworld updates may require a compatibility update.

## Development

Build with CMake 3.22 or later, Ninja, an x64 MSVC toolchain, and a checked-out RE-UE4SS source tree:

```powershell
cmake -S . -B build -G Ninja -DRE_UE4SS_DIR="<path-to-RE-UE4SS>" -DCMAKE_BUILD_TYPE=Game__Shipping__Win64
cmake --build build --target CrossBaseCrafting
```

The result is `CrossBaseCrafting.dll`, packaged as `dlls/main.dll`.

## License

Proprietary, use-only. See LICENSE. Source redistribution and derivative works are not permitted.
