# AlphaWinters

[![Modrinth Downloads](https://img.shields.io/modrinth/dt/alphawinters?logo=modrinth&label=downloads)](https://modrinth.com/mod/alphawinters)
![Minecraft](https://img.shields.io/badge/Minecraft-Beta%201.7.3-green)
![License](https://img.shields.io/github/license/0xPayne/AlphaWinters)
![Release](https://img.shields.io/github/v/release/0xPayne/AlphaWinters)

Adds constant snowfall to all overworld biomes, recreating the winter mode from Alpha.

**[Download on Modrinth](https://modrinth.com/mod/alphawinters)** · [GitHub Releases](../../releases)

Thank you to everyone who has downloaded the mod!

> [!WARNING]
> **Back up your world before using.** This mod disables rain and makes it snow in every biome. Water may freeze where there's no nearby light source, which can permanently change your world.

## Features

- **Constant snowfall** in all overworld biomes
- **Toggle on/off** from the options and in-game menus

## Compatibility

- **Minecraft version:** Beta 1.7.3 (client only)
- **OptiFine:** not compatible since v1.1 (v1.0 works with OptiFine but has no toggle)
- **Other jar mods:** AlphaWinters replaces `co.class`, `fd.class`, `kd.class`, `kv.class` and `oz.class`. Any other mod that replaces the same files will conflict with it.

## Screenshots

| | |
|:-:|:-:|
| ![Snowy overworld landscape with AlphaWinters](screenshots/v1.0_gargamel_0.png) | ![Snow falling over terrain with AlphaWinters](screenshots/v1.0_gargamel_1.png) |

## Installation

### Method 1: MultiMC instance (recommended)

1. **Download** the pre-configured MultiMC instance from [Releases](../../releases)
2. **Import** the instance into MultiMC
3. **Launch**

### Method 2: Jar mod (manual)

1. **Back up your minecraft.jar** (located in `.minecraft/bin/`)
2. **Download** the latest AlphaWinters jar mod from [Releases](../../releases)
3. **Open minecraft.jar** with WinRAR, 7-Zip, etc.
4. **Delete** the `META-INF` folder from minecraft.jar
5. **Extract** the mod files and **copy** them into minecraft.jar
6. **Launch** Minecraft

## Uninstalling

- **MultiMC:** delete the instance.
- **Jar mod:** replace `.minecraft/bin/minecraft.jar` with the backup you made during installation.

Snow and ice that already formed in your world stay after uninstalling.

## Changelog

### v1.1 (2025-06-23)
- Added an option to turn AlphaWinters on or off from the options and in-game menus
- No longer compatible with OptiFine

### v1.0 (2025-06-22)
- Initial release for Beta 1.7.3
- Jar mod and MultiMC instance
- Compatible with OptiFine

## Support

If you run into problems or have suggestions, please [open an issue](../../issues) or comment on the [Modrinth page](https://modrinth.com/mod/alphawinters).

## License

[MIT](LICENSE)
