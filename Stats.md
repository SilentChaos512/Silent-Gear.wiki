Stats are what make each gear item unique. Stats are (re)calculated when an item is crafted or modified, when a certain percentage of its durability is used up, or when the player who has the item logs into the world (to allow stats to update if part properties are changed). Stats can be added by other mods, but most will be defined by Silent Gear. For the most part, stats have very high caps on their values, except where something in vanilla Minecraft forces a restriction ~(durability, for instance)~.

Most of this page is intended for pack creators who are making custom materials, but the stat list below is worth a quick read for anyone.

## Locked Stats?

If an item contains a _missing/invalid part configuration_, it will be considered to have **locked stats**. Items with locked stats will never recalculate stats, using the values already stored in their NBT instead. You can also lock the stats of gear with the command `/sgear_lock_stats` (`/sgear lock_stats in 1.12.2) while holding the item in your main hand. Manually locking stats is not recommended for standard play, but may be useful to pack/map creators to create custom rewards/loot.

Note that **armor has its own durability stat**. This was originally done to fix armor durability bugs (and get rid of funky calculations with lots of [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming))), but it has some nice benefits. You could, for example, make a material that provides highly durable armor, but poor tools, or vice versa.

# List of All Known Stats

Includes the **identifier used in JSON files** (which are always in `snake_case`), as well as the min and max values if the limits are noteworthy. Minimum values are typically zero, with a few exceptions.

### Common
* **Durability** (`durability`) (min 0, ~32767~ 2,147,483,647) - Max damage of tools, not armor. Any item with max durability is considered to be unbreakable and will not take damage.
    * **NOTE**: Minecraft does not allow durability to be higher than 32767 in 1.12.2, because the value is stored with a short (16-bit integer). In 1.13+, durability is a 32-bit integer, so it cap at over 2 billion.
* **Armor Durability** (`armor_durability`) (min 0, max ~2047~ 268,435,455) - Multiplier for durability of armor. Each armor type has a base durability which is multiplied by this value:
  * Helmet = 11
  * Chestplate = 16
  * Leggings = 15
  * Boots = 13
For reference, iron armor is 15 and diamond is 33. **NOTE**: See note for durability stat as well. The same applies here, but the cap is 16x lower because of how the math works out.
* **Repair Efficiency** (`repair_efficiency`) (defaults to 1) - Multiplier for durability restored when repairing the item, both in anvils and quick repair (crafting grid repairs). Most tools have a repair efficiency base modifier listed in their JSON file, but most are just default (shovels being a notable exception, with 2x repair efficiency). Some upgrade parts boost repair efficiency.
* **Enchantability** (`enchantability`) - Item enchantability, affects what enchantments (and level of enchantment) you could get out of an enchanting table, just like vanilla Minecraft.
* **Rarity** (`rarity`) - Affects a couple of things, most notably **synergy calculations**. Main materials with similar rarities will mix together better, producing higher stat bonuses. Also affects name color.

### Harvest Tools
* **Harvest Level** (`harvest_level`) - Mining/harvest level. Determines what blocks a tool can mine. Harvest level is usually calculated differently from most stats, taking the highest number from all parts used. Grades and synergy have no affect.
* **Harvest Speed** (`harvest_speed`) - How quickly a tool can mine blocks it is effective on.
* **Reach Distance** (`reach_distance`) - Changes the player's reach distance by this many blocks when holding the tool. Can be a negative number, shortening the wielder's reach. This is filed under harvest tools, but it **applies to weapons as well**.

### Melee Weapons
* **Melee Damage** (`melee_damage`) - Standard attack damage.
* **Magic Damage** (`magic_damage`) - _Currently unused_, this is a relic of the Silent's Gems tool system and may or may not be removed some time in the future.
* **Attack Speed** (`attack_speed`) (min -4, max 0?) - Recovery speed after swinging the item. The way Minecraft handles attack speed is weird: it's stored as a negative number, but is displayed as that number plus four (might need to verify that).

### Ranged Weapons
* **Ranged Damage** (`ranged_damage`) - Damage added to projectiles fired by ranged weapons (bows).
* **Ranged Speed** (`ranged_speed`) (max 10) - Draw speed for ranged weapons. Unlike the funky attack speed for ranged weapons, this is straight multiplier. Bows are currently the only ranged weapon. Note that bows clamp their draw speed to between 0.5 and 5 seconds (standard is 1 second), so the max is more like 2 for bows.

### Armor
For materials, armor stats are listed as the value you would get from a full set. For example, diamond has 20 armor, but each individual piece gives only part of that.
* **Armor** (`armor`) (max 40) - Standard armor/protection value.
* **Armor Toughness** (`armor_toughness`) - Armor toughness. In vanilla, diamond is the only armor type with non-zero toughness.
* **Magic Armor** (`magic_armor`) - Another relic from Silent's Gems, may be removed in the future.

### Silent's Gems
* **Chargeability** (`chargeability`) - Affects the new supercharging system in Silent's Gems (not classic supercharged gems). Materials with a higher chargeability stat will get bigger bonuses from supercharging. The exact math varies by stat, but most will multiple chargeability by the supercharged enchantment level and do something with that.