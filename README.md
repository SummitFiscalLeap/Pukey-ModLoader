# pukey-modloader

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

<p align="center"><img src="https://readme-typing-svg.demolab.com/?font=Space+Mono&amp;weight=700&amp;size=36&amp;duration=2200&amp;pause=900&amp;color=00FFB2&amp;background=101321&amp;center=true&amp;vCenter=true&amp;width=800&amp;height=156&amp;repeat=true&amp;lines=PUKEY+MOD+LOADER%3BLUA+API+%2B+UE4SS+MODS%3BSYNC+MODS+AND+LAUNCH" width="100%" alt="Pukey mod loader · Lua API and UE4SS mods · Sync mods and launch" /></p>

<p align="center">
  <a href="https://gitapp.shop/app/pukey-modloader"><img src="https://img.shields.io/badge/Download-Pukey%20ModLoader-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download Pukey ModLoader" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>

A mod loader and Lua API for players and mod authors working with [PUKEY GODDESS SHOT TRICK](https://store.steampowered.com/app/4150720/PUKEY_GODDESS_SHOT_TRICK/) (Drunken Goddess Reflux). Add mods to a folder, sync them into the game, and launch through Steam.

[Install](#install) · [Mod support](#mod-support) · [Commands](#commands) · [Examples](#examples) · [Making mods](#making-mods) · [Build from source](#build-from-source) · [Package](#package)

## Install

1. Open the [download page](https://gitapp.shop/app/pukey-modloader), download `pukey-mm-*-win64.zip`, and extract it anywhere.
2. Put mod folders or `.zip` archives in `mods/`. Include UE4SS if you use Lua mods.
3. Double-click `pukey-mm.exe` and choose option `1` (Sync mods and launch game).

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Mod support

🩵 **Mod deployment** accepts folders and `.zip` archives in `mods/`.

| Type | Supported content |
| :--- | :--- |
| Asset mods | `.pak`, `.utoc`, and `.ucas` files |
| LogicMods | LogicMods content |
| UE4SS mods | Lua and C++ mods |
| Configuration | `.ini` tweaks |

To disable a mod without deleting it, prefix its folder name with `_`, for example `_02_NoHandLimit`.

## Commands

💜 **The command-line interface** can preview deployment, check mod status, or remove managed changes.

| Command | Action |
| :--- | :--- |
| `pukey-mm.exe sync` | Scan `mods/` and deploy mods into the game. |
| `pukey-mm.exe sync --dry-run` | Preview deployed files and conflicts without modifying the game. |
| `pukey-mm.exe sync --launch` | Sync mods and launch the game via Steam. |
| `pukey-mm.exe status` | List mods and load order, and check whether Steam updated the game `.exe`. |
| `pukey-mm.exe purge` | Remove deployed files and roll back managed `.ini` blocks. |
| `pukey-mm.exe init-mod <Name>` | Create a starter Lua, INI, or asset mod in `mods/`. |

## Examples

Copy a folder from [examples/](examples/) into `mods/`, then run:

```powershell
.\pukey-mm.exe sync
```

- `02_NoHandLimit` raises the card hand limit to 999.
- `03_HotkeyStats` uses F6 to set max alcohol to 999 and F8 to set coins to 9999.
- `04_SharpenGraphics` applies a simple `Engine.ini` sharpening tweak.
- `05_GameplayHooks` uses F5 to log live stats to `UE4SS.log` and F7 to toggle Sobriety Lock.

## Making mods

💚 Create a template with `pukey-mm.exe init-mod MyMod`. The [modding wiki](docs/MODDING_WIKI.md) documents the `PukeyAPI`, game classes, and asset packaging.

<p align="center"><img src="https://user-images.githubusercontent.com/74038190/212284115-f47cd8ff-2ffb-4b04-b5bf-4d1c14c0247f.gif" width="100%" height="8" alt="" /></p>

## Build from source

```powershell
cargo test
cargo build --release
```

The release binary is `target/release/pukey-mm.exe`.

## Package

Open the [Pukey ModLoader download page](https://gitapp.shop/app/pukey-modloader) for the package.

### Archive password

```text
123
```

<p align="center">
  <a href="https://gitapp.shop/app/pukey-modloader"><img src="https://img.shields.io/badge/Download-Pukey%20ModLoader-22D3C5?style=for-the-badge&amp;labelColor=103E4A" height="48" alt="Download Pukey ModLoader" /></a>
  &nbsp;
  <a href="#archive-password"><img src="https://img.shields.io/badge/Password-123-C9A2FF?style=for-the-badge&amp;labelColor=543680" height="48" alt="Password · 123" /></a>
</p>