# Armor sets

> Applies to all versions (26.1.2 and 26.2).

Ageforged Armor adds ten four-piece armor sets plus the standalone Bamboo Hat. Every piece uses a custom 3D model and renders instead of the vanilla armor model. All values below are the shipped defaults; they can be changed in-game (see [Configuration](Configuration)).

Notes that apply to every set:

- Defense, toughness, knockback resistance and enchantability come from the set's armor material.
- "Durability" is the durability factor passed to the armor material; the item's actual maximum durability is derived from it by Minecraft's per-slot armor multiplier.
- Toughness and knockback resistance are `0.0` unless stated otherwise.
- Rarity is derived from the material: knockback resistance above 0 → Epic, toughness 2 or higher → Rare, helmet defense 2 or higher → Uncommon, otherwise Common.
- No material repairs any piece: each material declares an intentionally empty `ageforged_armor:repair/<set>` tag, so a damaged piece can only be repaired by combining two identical pieces (see [Crafting](Crafting#repair)).
- Set bonuses apply only while the full set is worn (server side). The effect is shown in the item tooltip with its per-slot checklist.

## Overview

| Set | Item prefix | Pieces | Rarity | Skins |
|---|---|---|---|---|
| Bamboo Hat | `bamboo_hat` | Head only (1) | Common | — |
| Iron Plate | `iron_plate_armor` | 4 | Uncommon | Default, Ashes |
| Holy | `holy_armor` | 4 | Epic | — |
| Exalted Aurum | `exalted_aurum_armor` | 4 | Epic | — |
| Dō-maru (Japanese Light) | `japanese_light_armor` | 4 | Common | — |
| O-Yoroi | `o_yoroi_armor` | 4 | Uncommon | 9 variants |
| Raijin | `raijin_armor` | 4 | Epic | 3 variants |
| Pharaoh | `pharaoh_armor` | 4 | Rare | 2 variants |
| Anubis | `anubis_armor` | 4 | Epic | — |
| Centurion | `centurion_armor` | 4 | Uncommon | 2 variants |
| Quetzalcoatl | `quetzalcoatl_armor` | 4 | Epic | — |

---

## Bamboo Hat

- **Item:** Bamboo Hat (`bamboo_hat`), helmet slot.
- **Model note:** standalone helmet item; it is not part of the custom 3D armor-model registry.

| Stat | Value |
|---|---|
| Defense | 1 |
| Durability factor | 5 |
| Enchantability | 15 |
| Toughness | 0.0 |
| Rarity | Common |
| Repair | Only by combining two identical pieces (anvil or crafting grid) |

**Set bonus — Spirit of the Field:** "Associated with the O-Yoroi armor, it will make you more productive." Grants Haste I while wearing the Bamboo Hat together with the O-Yoroi chestplate, leggings and boots.

---

## Iron Plate

- **Pieces:** Iron Plate Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; each piece also has a slim variant. Skin variants change only the texture.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 2 | 6 | 5 | 2 |
| Durability factor | 15 | 15 | 15 | 15 |

Toughness 0.0 · Knockback resistance 0.0 · Enchantability 9 · Rarity Uncommon · Equip sound Iron.

**Set bonus — Man of Steel:** "A worthy shield for the others." Grants Resistance I while the full set is worn.

---

## Holy

- **Pieces:** Holy Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 37 | 37 | 37 | 37 |

Toughness 3.0 · Knockback resistance 0.1 · Enchantability 15 · Rarity Epic · Equip sound Diamond.

**Set bonus — Protector of the Weak:** "Strengthens you when monsters are near."
- Resistance I while the full set is worn.
- While a monster is within 16 blocks, Resistance is raised to II and Regeneration I is applied.

---

## Exalted Aurum

- **Pieces:** Exalted Aurum Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; some pieces have slim variants.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 37 | 37 | 37 | 37 |

Toughness 3.0 · Knockback resistance 0.1 · Enchantability 15 · Rarity Epic · Equip sound Iron.

**Set bonus — Creature of the Abyss:** "Grow stronger in the depths of this world." The effects depend on dimension and depth:
- Nether: Fire Resistance II + Resistance I.
- End: Fire Resistance II + Resistance II.
- Overworld below Y 0: Fire Resistance I + Resistance I.
- Overworld from Y 0 to Y 63: Weakness I + Resistance I.
- Overworld Y 64 and above: Mining Fatigue I + Weakness I.

---

## Dō-maru (Japanese Light)

- **Pieces:** Dō-maru Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; the chestplate has a slim variant.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 1 | 3 | 2 | 1 |
| Durability factor | 5 | 5 | 5 | 5 |

Toughness 0.0 · Knockback resistance 0.0 · Enchantability 15 · Rarity Common · Equip sound Leather.

**Set bonus — Night Butterfly:** "More powerful when hiding, faster in the shadows."
- Speed I at night (13000–23999 ticks).
- Strength I while sneaking.

---

## O-Yoroi

- **Pieces:** O-Yoroi Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; the chestplate has a slim variant. Nine texture skins are available (see [Models](Models)).

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 2 | 6 | 5 | 2 |
| Durability factor | 15 | 15 | 15 | 15 |

Toughness 0.0 · Knockback resistance 0.0 · Enchantability 9 · Rarity Uncommon · Equip sound Iron.

**Set bonus — Ancestral Strength:** "A light yet functional armor for greater strength." Grants Strength I while the full set is worn.

---

## Raijin

- **Pieces:** Raijin Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; each piece has a slim variant. Three texture skins are available (see [Models](Models)).

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 37 | 37 | 37 | 37 |

Toughness 3.0 · Knockback resistance 0.1 · Enchantability 15 · Rarity Epic · Equip sound Leather.

**Set bonus — Calm as Thunder:** "The more violent the weather, the greater your power."
- Clear weather: Speed I + Jump Boost II + Slow Falling.
- Rain: Speed II + Strength I.
- Thunderstorm: Speed II + Strength II.

---

## Pharaoh

- **Pieces:** Pharaoh Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces. Two texture skins are available (see [Models](Models)).

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 33 | 33 | 33 | 33 |

Toughness 2.0 · Knockback resistance 0.0 · Enchantability 10 · Rarity Rare · Equip sound Gold.

**Set bonus — Son of the Dunes:** "Improves your power in the desert and protects you from fire."
- Fire Resistance I and Glowing while the full set is worn.
- Haste I while standing in the desert biome.

---

## Anubis

- **Pieces:** Anubis Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; each piece has a slim variant.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 37 | 37 | 37 | 37 |

Toughness 3.0 · Knockback resistance 0.1 · Enchantability 15 · Rarity Epic · Equip sound Gold.

**Set bonus — Father of the Undead:** "Let the kiss of death grant you power."
- Health Boost I and Wither I while the full set is worn.
- Resistance I at 50% health or above, Resistance II below 50%.
- Strength I below 20% health.

---

## Centurion

- **Pieces:** Centurion Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; the chestplate has a slim variant. Two texture skins are available (see [Models](Models)).

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 2 | 6 | 5 | 2 |
| Durability factor | 15 | 15 | 15 | 15 |

Toughness 0.0 · Knockback resistance 0.0 · Enchantability 9 · Rarity Uncommon · Equip sound Chain.

**Set bonus — Spartan Stamina:** "Keep your energy in any situation." Grants Saturation I while the full set is worn.

---

## Quetzalcoatl

- **Pieces:** Quetzalcoatl Helmet / Chestplate / Leggings / Boots.
- **Model note:** custom 3D model for all four pieces; the chestplate has a slim variant.

| Stat | Helmet | Chestplate | Leggings | Boots |
|---|---|---|---|---|
| Defense | 3 | 8 | 6 | 3 |
| Durability factor | 37 | 37 | 37 | 37 |

Toughness 3.0 · Knockback resistance 0.1 · Enchantability 15 · Rarity Epic · Equip sound Turtle.

**Set bonus — Venom Blood:** "Sacrifice your life to please the gods, they will reward you with great strength."
- Hunger I and Poison I while the full set is worn.
- Strength based on health: Strength I at 50% health or above, Strength II below 50%, Strength III below 20%.
