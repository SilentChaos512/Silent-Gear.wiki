Stats are what make each gear item unique. Stats are (re)calculated when an item is crafted or modified, when a certain percentage of its durability is used up, or when the player who has the item logs into the world (to allow stats to update if part properties are changed). Stats can be added by other mods, but most will be defined by Silent Gear. For the most part, stats have very high caps on their values, except where something in vanilla Minecraft forces a restriction ~(durability, for instance)~.

Most of this page is intended for pack creators who are making custom materials, but the stat list below is worth a quick read for anyone.

## Locked Stats?

If an item contains a _missing/invalid part configuration_, it will be considered to have **locked stats**. Items with locked stats will never recalculate stats, using the values already stored in their NBT instead. You can also lock the stats of gear with the command `/sgear_lock_stats` (`/sgear lock_stats in 1.12.2) while holding the item in your main hand. Manually locking stats is not recommended for standard play, but may be useful to pack/map creators to create custom rewards/loot.

Note that **armor has its own durability stat**. This was originally done to fix armor durability bugs (and get rid of funky calculations with lots of [magic numbers](https://en.wikipedia.org/wiki/Magic_number_(programming))), but it has some nice benefits. You could, for example, make a material that provides highly durable armor, but poor tools, or vice versa.

# List of All Known Stats

Includes the **identifier used in JSON files** (which are always in `snake_case`), as well as the min and max values if the limits are noteworthy. Minimum values are typically zero, with a few exceptions.

## Common

* **Durability** (`silentgear:durability`) (min 0, 2,147,483,647) - Max damage of tools, not armor. Any item with max durability is considered to be unbreakable and will not take damage.
    * **NOTE**: Minecraft does not allow durability to be higher than 32767 in 1.12.2, because the value is stored with a short (16-bit integer). In 1.13+, durability is a 32-bit integer, so it cap at over 2 billion.

* **Armor Durability** (`silentgear:armor_durability`) (min 0, max 268,435,455) - Multiplier for durability of armor. Each armor type has a base durability which is multiplied by this value:
  * Helmet = 11
  * Chestplate = 16
  * Leggings = 15
  * Boots = 13
For reference, iron armor is 15 and diamond is 33. **NOTE**: See note for durability stat as well. The same applies here, but the cap is 16x lower because of how the math works out.

* **Repair Efficiency** (`silentgear:repair_efficiency`) (defaults to 1) - Multiplier for durability restored when repairing the item, both in anvils and quick repair (crafting grid repairs). Most tools have a repair efficiency base modifier, but most are just default. Some upgrade parts boost repair efficiency. It's best not to put repair efficiency modifiers on materials. Also see the repair value stat.

* **Repair Value** (`silentgear:repair_value`) (defaults to 1) - Multiplier for durability restored by the material. This stat is for materials only and is not stored on gear items.

* **Enchantability** (`silentgear:enchantability`) - Item enchantability, affects what enchantments (and level of enchantment) you could get out of an enchanting table, just like vanilla Minecraft.

* **Rarity** (`rarity`) - Affects a couple of things, most notably **synergy calculations**. Main materials with similar rarities will mix together better, producing higher stat bonuses. Also affects name color.

### Harvest Tools

* **Harvest Level** (`silentgear:harvest_level`) - Mining/harvest level. Determines what blocks a tool can mine. Harvest level is usually calculated differently from most stats, taking the highest number from all parts used. Grades and synergy have no affect.

* **Harvest Speed** (`silentgear:harvest_speed`) - How quickly a tool can mine blocks it is effective on.

* **Reach Distance** (`silentgear:reach_distance`) - Changes the player's reach distance by this many blocks when holding the tool. Can be a negative number, shortening the wielder's reach.

### Melee Weapons

* **Melee Damage (Attack Damage)** (`silentgear:melee_damage`) - Standard attack damage.

* **Magic Damage** (`silentgear:magic_damage`) - _Currently unused_, this is a relic of the Silent's Gems tool system and may or may not be removed some time in the future.

* **Attack Speed** (`silentgear:attack_speed`) (min -3.9, max 4.0) (materials should be +/- a few tenths) - Recovery speed after swinging the item (tools, melee weapons). The way Minecraft handles attack speed is weird: it is stored as a negative number, but is displayed as that number plus four. **Materials should have attack speeds close to zero, as the value gets added to the base attack speed of the tool.**

### Ranged Weapons and Projectiles/Ammo

* **Ranged Damage** (`silentgear:ranged_damage`) - Damage added to projectiles fired by ranged weapons (bows).

* **Ranged Speed** (`silentgear:ranged_speed`) (max 10) - Draw speed for ranged weapons. Unlike the funky attack speed for melee weapons, this is straight multiplier. Bows are currently the only ranged weapon. Note that bows clamp their draw speed to between 0.5 and 5 seconds (standard is 1 second), so the max is more like 2 for bows.

* **Projectile Speed** (`silentgear:projectile_speed`) - Multiplier for speed of projectiles when fired

* **Projectile Accuracy** (`silentgear:projectile_accuracy`) - Higher values will reduce the inaccuracy added by weapons such as bows, reducing spread

### Armor

For materials, armor stats are listed as the value you would get from a full set. For example, diamond has 20 armor, but each individual piece gives only part of that.

* **Armor** (`silentgear:armor`) (max 40) - Standard armor/protection value.

* **Armor Toughness** (`silentgear:armor_toughness`) - Armor toughness. In vanilla, only diamond and netherite have non-zero toughness.

* **Knockback Resistance** (`silentgear:knockback_resistance`) Armor knockback resistance, same as in vanilla

* **Magic Armor** (`silentgear:magic_armor`) - Offers some protection against magic damage (such as potions)

### Silent's Gems

* **Chargeability** (`silentgems:chargeability`) - Affects the new supercharging system in Silent's Gems (not classic supercharged gems). Materials with a higher chargeability stat will get bigger bonuses from supercharging. The exact math varies by stat, but most will multiple chargeability by the supercharged enchantment level and do something with that.