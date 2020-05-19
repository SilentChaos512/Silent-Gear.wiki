**Updated for version 1.7.0 on 2020-05-18**
 
Traits are unique abilities or properties of materials. Some will increase or decrease stats (often based on remaining durability), some give the user potion effects, and some change damage dealt to certain types of mobs. They can be attached to any part type, even upgrade parts.
 
These lists are more-or-less a copy-paste from the en_us.lang file of multiple mods, so excuse the rough descriptions. I'll try to refine the lists as each mod develops more.
 
## Built-In Trait List
 
### Adamant
- `silentgear:adamant`
- Armor increases damage resistance, tools deal more damage to mobs with a base health of more than 10 hearts
- Max Level: 5
### Ancient
- `silentgear:ancient`
- Increases XP dropped by blocks and mobs
- Max Level: 5
### Aquatic
- `silentgear:aquatic`
- Full set of armor gives water breathing, deals more damage to aquatic mobs
- Max Level: 5
### Brittle
- `silentgear:brittle`
- Gear sometimes takes extra damage (cancels with Malleable)
- Max Level: 5
### Bulky
- `silentgear:bulky`
- TODO, not tested
### Chilled
- `silentgear:chilled`
- Deals more damage the Nether and fire-immune mobs
- Max Level: 5
### Chipping
- `silentgear:chipping`
- Reduces armor protection or increases harvest speed as gear is damaged
- Max Level: 5
### Crude
- `silentgear:crude`
- Reduces synergy (cancels with Synergy Boost)
- Max Level: 5
### Eroded
- `silentgear:eroded`
- Increases harvest speed and decreases attack damaged as gear is damaged
- Max Level: 5
### Fiery
- `silentgear:fiery`
- Adds Fire Aspect or Flame to appropriate gear
- Max Level: 2
### Flame Ward
- `silentgear:flame_ward`
- Gives fire resistance on armor (full set only)
- Max Level: 1
### Flexible
- `silentgear:flexible`
- Gear occasionally takes less damage (cancels with Brittle)
- Max Level: 5
### Holy
- `silentgear:holy`
- Deals extra damage to the undead
- Max Level: 5
### Indestructible
- `silentgear:indestructible`
- Items with this trait will no longer lose durability, but will retain the damage they had when given the trait. Indestructible items can still be repaired.
- Max Level: 1
### Jagged
- `silentgear:jagged`
- Increases attack damage as tool is damaged
- Max Level: 5
### Lucky
- `silentgear:lucky`
- Tools gain a luck-increasing attribute (amount depends on level)
- Max Level: 5
### Lustrous
- `silentgear:lustrous`
- Tools gain a large harvest speed boost when in light
- Max Level: 5
### Magmatic
- `silentgear:magmatic`
- Auto-smelts mined blocks
- Max Level: 1
### Malleable
- `silentgear:malleable`
- Gear sometimes takes less damage (cancels with Brittle)
- Max Level: 5
### Multi-break
- `silentgear:multi_break`
- TODO, not coded
### Organic
- `silentgear:organic`
- Gains enchantability, but loses magic damage as the item is damaged
- Max Level: 5
### Radiation Protection
- `silentgear:nc_radiation_protection`
- Example trait
### Refractive
- `silentgear:refractive`
- Place phantom lights ~in dark areas nearby~ by right-clicking (costs 5 durability per use)
- Max Level: 5
### Silky
- `silentgear:silky`
- Adds Silk Touch to harvest tools
- Max Level: 1
### Soft
- `silentgear:soft`
- Reduces harvest speed as tool is damaged
- Max Level: 5
### Spoon
- `silentgear:spoon`
- Allows pickaxes (and only pickaxes) to work as both a pickaxe and shovel
- Max Level: 1
### Stellar
- `silentgear:stellar`
- Armor gives speed and jump boost, items slowly repair themselves
- Max Level: 5
### Synergistic
- `silentgear:synergistic`
- Gear gets a synergy bonus (if base value is more than 100%)
- Max Level: 5
 
## Silent's Gems Tool Trait List
 
### Chaotic
- `silentgems:chaotic`
- Generates chaos when used
- Max Level: 5
### Critical
- `silentgems:critical`
- Adds a chance of regular attacks being critical hits
- Max Level: 5
### Entropy
- `silentgems:entropy`
- Increases block breaking speed base on chaos levels
- Max Level: 5
### Flame Aura
- `silentgems:flame_aura`
- Armor gives fire resistance (full set)
- Max Level: 1
### Ice Aura
- `silentgems:ice_aura`
- Armor gives insulated effect (full set)
- Max Level: 1
### Imperial
- `silentgems:imperial`
- Sometimes increases gems dropped from blocks (ores). Works on any item tagged as `forge:gems`, which includes diamonds and more.
- Max Level: 5
### Ironclad
- `silentgems:ironclad`
- Armor gives damage resistance effect (full set)
- Max Level: 1
### Lightning Aura
- `silentgems:lightning_aura`
- Armor gives grounded effect (full set)
- Max Level: 1
### Luna
- `silentgems:luna`
- Attacks sometimes deal more damage during the night
- Max Level: 5
### Runic
- `silentgems:runic`
- Deals additional magic damage, base on magic damage stat
- Max Level: 1
### Sol
- `silentgems:sol`
- Attacks sometimes deal more damage during the day
- Max Level: 5
 
## Silent's Gems Gear Soul Trait List
 
### Aerial
- `silentgems:soul/aerial`
- Reduces mining speed penalty when airborne
- Max Level: 5
### Aquatic
- `silentgems:soul/aquatic`
- Reduces mining speed penalty when underwater
- Max Level: 5
### Chill
- `silentgems:soul/chill`
- [UNKNOWN](W)
- Max Level: 3
### Coffee Pot
- `silentgems:soul/coffee_pot`
- [UNKNOWN](W)
- Max Level: 1
### Persistence
- `silentgems:soul/persistence`
- The item will slowly repair itself
- Max Level: 5
### Skull Collector
- `silentgems:soul/skull_collector`
- Adds a chance for some mobs to drop a head/skull when killed
- Max Level: 5
### Warm
- `silentgems:soul/warm`
- [UNKNOWN](W)
- Max Level: 3
 
### Harden
- `silentgems:soul/armor`
- Increases armor by 5% per level
- Max Level: 10
### Reinforce
- `silentgems:soul/durability`
- Increases max durability by 5% per level
- Max Level: 10
### Lighten
- `silentgems:soul/harvest_speed`
- Increases mining speed by 5% per level
- Max Level: 10
### Focus
- `silentgems:soul/magic_damage`
- Increases magic damage by 5% per level
- Max Level: 10
### Sharpen
- `silentgems:soul/melee_damage`
- Increases attack damage by 5% per level
- Max Level: 10
 
## JSON Files
 
All traits require a JSON file, but not all properties of traits can be controlled via JSON. Traits that require additional code will require a mod. See the list of built-in traits below for examples.

These are the available trait types at time of writing:

- `silentgear:simple_trait` - Does nothing by itself, typically used by mods for adding new behaviors. Could also be used as a "marker" trait, which could be [checked in loot tables](https://github.com/SilentChaos512/Silent-Gear/wiki/Loot-Table-Stuff#has_trait). [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/lustrous.json)
- `silentgear:durability_trait` - Gives a random chance of taking extra durability damage (brittle) or not taking damage (flexible, malleable) [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/malleable.json)
- `silentgear:enchantment_trait` - Adds enchantments to a gear item when crafted. Note that this will prevent the item from being enchanted through an enchanting table! Other means of enchanting (books, etc.) will still work of course. [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/fiery.json)
- `silentgear:nbt_trait` - Adds arbitrary NBT to a gear item when crafted. This could be used to enable features from other mods. [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/nc_radiation_protection.json)
- `silentgear:potion_effect_trait` - Gives potion effects when gear is equipped. Effects can vary by gear type and can require full suits of armor (each piece has the trait). [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/stellar.json)
- `silentgear:stat_modifier_trait` - Adjusts the stats of the item based on durability. [Example](https://github.com/SilentChaos512/Silent-Gear/blob/1.15/src/main/resources/data/silentgear/silentgear_traits/chipping.json)
 
Built-In Trait JSON files can be found in these locations:
- [1.15.2](https://github.com/SilentChaos512/Silent-Gear/tree/1.15/src/main/resources/data/silentgear/silentgear_traits)
- [1.14.x](https://github.com/SilentChaos512/Silent-Gear/tree/1.14/src/main/resources/data/silentgear/silentgear_traits)
- [1.13.x](https://github.com/SilentChaos512/Silent-Gear/tree/1.13/src/main/resources/data/silentgear/silentgear/traits)
- [1.12.2](https://github.com/SilentChaos512/Silent-Gear/tree/1.12/src/main/resources/assets/silentgear/traits)