**Written for version 0.5.1 on 2019-02-06**

Traits are unique abilities or properties of materials. Some will increase or decrease stats (often based on remaining durability), some give the user potion effects, and some change damage dealt to certain types of mobs. They can be attached to any part type, even upgrade parts.

## Built-In Trait List

This list is more-or-less a copy-paste from the en_us.lang file, so excuse the rough descriptions. I'll try to refine the list as the mod develops more.

### Adamant
- `silentgear:adamant`
- Armor increases damage resistance, tools deal more damage to mobs with a base health of more than 10 hearts
### Ancient
- `silentgear:ancient`
- Increases XP dropped by blocks and mobs
### Aquatic
- `silentgear:aquatic`
- Full set of armor gives water breathing, deals more damage to aquatic mobs
### Brittle
- `silentgear:brittle`
- Gear sometimes takes extra damage (cancels with Malleable)
### Bulky
- `silentgear:bulky`
- TODO, not tested
### Chilled
- `silentgear:chilled`
- Deals more damage the Nether and fire-immune mobs
### Chipping
- `silentgear:chipping`
- Reduces armor protection or increases harvest speed as gear is damaged
### Crude
- `silentgear:crude`
- Reduces synergy (cancels with Synergy Boost)
### Eroded
- `silentgear:eroded`
- Increases harvest speed and decreases attack damaged as gear is damaged
### Holy
- `silentgear:holy`
- Deals extra damage to the undead
### Jagged
- `silentgear:jagged`
- Increases attack damage as tool is damaged
### Magmatic
- `silentgear:magmatic`
- Auto-smelting
### Malleable
- `silentgear:malleable`
- Gear sometimes takes less damage (cancels with Brittle)
### Multi-break
- `silentgear:multi_break`
- TODO, not coded
### Refractive
- `silentgear:refractive`
- Places lights in dark areas nearby
### Soft
- `silentgear:soft`
- Reduces harvest speed as tool is damaged
### Stellar
- `silentgear:stellar`
- Armor gives speed and jump boost, items slowly repair themselves
### Lustrous
- `silentgear:speed_boost_light`
- Tools gain a large harvest speed boost when in light
### Synergistic
- `silentgear:synergy_boost`
- Gear gets a synergy bonus (if base value is more than 100%)

## JSON Files

All traits require a JSON file, but not all properties of traits can be controlled via JSON. Currently there are two types that allow custom traits, stat modifier traits (type `stat_modifier`) and potion effect traits (type `potion_trait`). In version 0.5.1, custom potion traits will not load, this should be fixed in 0.5.2.

Trait JSON files can be found in these locations:
- 1.12.2 - https://github.com/SilentChaos512/Silent-Gear/tree/1.12/src/main/resources/assets/silentgear/traits
- 1.13 - https://github.com/SilentChaos512/Silent-Gear/tree/1.13/src/main/resources/data/silentgear/silentgear/traits