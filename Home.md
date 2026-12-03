# Ageforged Armor

Ageforged Armor adds 11 armor sets inspired by different cultures and eras of history, each with custom 3D models, configurable stats, set bonuses, and loot-only acquisition. The armor is themed around Japan (Dō-maru, O-Yoroi, Raijin, Bamboo Hat), Egypt (Pharaoh, Anubis), Mesoamerica (Quetzalcoatl), antiquity (Centurion, Holy, Exalted Aurum) and medieval Europe (Iron Plate). Every piece is fully configurable through an in-game screen, and select sets support cosmetic skin variants.

## Versions

| Minecraft | Loader | Ageforged Armor | Branch |
|---|---|---|---|
| 26.2 | NeoForge 26.2.0.57 | 1.2.13 | `minecraft/26.2/neoforge-26.2.0.57/main` |
| 26.1.2 | NeoForge 26.1.2.78 | 1.0.10 | `minecraft/26.1.2/neoforge-26.1.2.78/main` |

Both versions ship the same gameplay content: the same 11 armor sets and pieces, the same stats and config defaults, the same set-bonus effects, the same loot tables and the same skin variants. The two versions differ only in version numbers, loader targets, and the client rendering implementation: the 26.2 line builds its armor models on `PlayerModel` (so animation mods such as PlayerAnimationLib/BetterCombat stay in sync) and renders custom armor on non-player wearers such as Armor Stands and item preview tooltips, while the 26.1.2 line uses `HumanoidModel` and the older render signatures.

## Requirements

| Requirement | 26.2 | 26.1.2 |
|---|---|---|
| Minecraft | 26.2 | 26.1.2 |
| NeoForge | 26.2.0.57 or newer | 26.1.2.78 or newer |
| Java | 25 | 25 |
| Mod loader | JavaFML (`javafml`, `loaderVersion [4,)`) | JavaFML (`javafml`, `loaderVersion [4,)`) |
| Yet Another Config Lib (`yet_another_config_lib_v3`) | 3.0 or newer — required, client side | 3.0 or newer — required, client side |

NeoForge and Minecraft are required on both sides. Yet Another Config Lib (YACL) is required on the client.

## Pages

| Page | Contents |
|---|---|
| [Armor sets](Armor-Sets) | Every set, its pieces, stats, set bonus and models |
| [Crafting](Crafting) | How each piece is obtained (loot generation) |
| [Configuration](Configuration) | Every config option: key, type, default and side |
| [Models](Models) | Custom 3D model system, body type and skins |
| [Changelog](Changelog) | Per-version history |

## Credits

Ageforged Armor is a fork of [Armor of the Ages](https://www.curseforge.com/minecraft/mc-mods/armor-of-the-ages) by AlxR00T, maintained by Stalking Dragons, and is licensed under the MIT License.

---
Ageforged Armor is a fork of [Armor of the Ages](https://www.curseforge.com/minecraft/mc-mods/armor-of-the-ages) by AlxR00T, maintained by Stalking Dragons. Licensed under the MIT License.
