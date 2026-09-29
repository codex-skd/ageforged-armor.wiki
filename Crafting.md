# Crafting

> Applies to all versions (26.1.2 and 26.2).

Ageforged Armor pieces are **not craftable**. There are no crafting recipes in the mod: the recipes that once existed were removed because the armor is intended to be found as loot. Instead, every set is injected into vanilla structure chests through global loot modifiers.

Two things control loot generation (see [Configuration](Configuration)):

- `generateArmorLoot` — master switch for all armor loot. Default `true`.
- One `generate*Armor` toggle per set, all default `true`. These only have an effect while the master switch is on.

When a modifier fires it picks **one random piece** from its set and adds it to the chest. The piece spawns damaged according to the modifier's `armor_state`: the final damage value is `(1 − armor_state) × max durability`, so `armor_state` 1.0 means an undamaged piece and 0.0 means a fully damaged piece.

## Loot tables

| Set | Structure chest | Chance | armor_state |
|---|---|---|---|
| Bamboo Hat | Abandoned mineshaft | 35% | 1.0 |
| Bamboo Hat | Shipwreck supply | 35% | 1.0 |
| Bamboo Hat | Village taiga house | 35% | 1.0 |
| Bamboo Hat | Village snowy house | 35% | 1.0 |
| Bamboo Hat | Village desert house | 35% | 1.0 |
| Anubis | Desert pyramid | 40% | 0.15 |
| Centurion | Shipwreck treasure | 12% | 0.0 |
| Exalted Aurum | Ancient city | 10% | 0.10 |
| Exalted Aurum | Bastion treasure | 15% | 0.0 |
| Holy | Stronghold library | 10% | 0.10 |
| Holy | Stronghold corridor | 5% | 0.10 |
| Iron Plate | Igloo chest | 30% | 0.50 |
| Dō-maru | Jungle temple | 60% | 0.50 |
| O-Yoroi | Ruined portal | 10% | 0.30 |
| Pharaoh | Desert pyramid | 20% | 0.15 |
| Quetzalcoatl | End city treasure | 30% | 0.0 |
| Raijin | End city treasure | 30% | 0.0 |

Notes:

- The chance is a random-chance condition on top of the chest's own loot. Each chest can roll each applicable modifier independently.
- The desert pyramid can generate both Anubis and Pharaoh pieces, and the end city treasure can generate both Quetzalcoatl and Raijin pieces.

## Repair

Armor materials declare an item tag `ageforged_armor:repair/<set>` as their repair ingredient (for example `ageforged_armor:repair/anubis`). This branch does not ship the contents of those tags, so no specific repair item can be confirmed from the code.

The Bamboo Hat is the exception that is fully defined in code: it is repaired with **Bamboo**, as shown in its tooltip.
