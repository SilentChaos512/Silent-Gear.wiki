Silent Gear allows additional tool/armor materials to be defined with JSON files. Place the files in `config/silentchaos512/silentgear/materials`. The file name must be in the form `type_name.json`, where `type` is the part type (main, rod, tip, bowstring, etc.) and `name` is your choice, but try to _make it unique so it does not override another part_.

If you add a file with the same name as an existing material (main_iron.json, for example), you can override properties of the material. You only need to include the data you want to change when overriding.

**This was written for preview build 3 on Minecraft 1.12.2.** It is likely things will change in 1.13, thanks in part to the removal of metadata from most items. If I have not updated this, go bug me on my **Discord server** (https://discord.gg/gh84eWK)

# How Stats Work

Stats are calculated with a modifier system (the `stats` array in the JSON files). Modifiers have a value and an operator. The operator is often omitted in mains, and it defaults to `AVG`. When an item calculates it stats, it collects all the modifiers from all its parts and applies them in the order of operations (which is a bit different than you may expect).

**Operations** (in order they are applied):
* AVG - Weighted average. Used for mains, may not work correctly for other parts.
* ADD - Adds the value to the current value
* MUL1 - Multiplies the post-ADD value by (1+value). The multipliers are effectively added together.
* MUL2 - Multiplies the current value by (1+value). The multipliers are effectively multiplied by one another.
* MAX - Takes the maximum of the calculated value and the material's value

This is a bit more advanced, but you can also have more than one modifier for any given stat on a single material. Just add another line to the `stats` array. For example, adding a modifier with `"op": "MUL1"` would add a multiplier to the entire stat calculation, which affects other parts on the same item.

# Examples

Here are some simple, if slightly silly examples. In most cases, you will want to leave the structure of the file alone and just change the values. Note that `texture_suffix` for all the examples is `iron`. Iron is a good choice because it is technically white, then we just apply a color (`texture_color`) on top of that.

### Note On Textures

I have not tested this yet, but it should be possible to add unique textures for user-defined materials. A resource pack might work for this purpose. Otherwise, I guess modifying the JAR file would be the only way. But for most purposes, recolored iron should be fine.

### Mains (Tool Heads and Armor)

main_red.json
```json
{
    "type": "main",
    "stats": [
        {"name": "durability",      "value":  999},
        {"name": "enchantability",  "value":   30},
        {"name": "harvest_level",   "value":    1},
        {"name": "harvest_speed",   "value":   20},
        {"name": "melee_damage",    "value":    5},
        {"name": "magic_damage",    "value":    5},
        {"name": "attack_speed",    "value":  0.5},
        {"name": "armor",           "value":   10},
        {"name": "armor_toughness", "value":    2},
        {"name": "magic_armor",     "value":   10},
        {"name": "ranged_damage",   "value":    4},
        {"name": "ranged_speed",    "value":  0.5},
        {"name": "rarity",          "value":   10}
    ],
    "crafting_items": {
        "normal": {
            "item": "minecraft:dye",
            "data": 1,
            "oredict": "dyeRed"
        }
    },
    "display": {
        "hidden": false,
        "texture_suffix": "iron",
        "texture_color": "FF0000",
        "broken_color": "FF0000",
        "override_localization": "Red"
    },
    "availability": {
        "enabled": true,
        "tier": 1,
        "tool_blacklist": []
    }
}
```

### Rods

rod_cactus.json
```json
{
    "type": "rod",
    "stats": [
        {"name": "durability",      "value":  0.0, "op": "MUL2"},
        {"name": "enchantability",  "value":  0.2, "op": "MUL2"},
        {"name": "harvest_level",   "value":    0, "op": "ADD"},
        {"name": "harvest_speed",   "value":  0.1, "op": "MUL2"},
        {"name": "melee_damage",    "value":  0.3, "op": "MUL2"},
        {"name": "magic_damage",    "value": -0.3, "op": "MUL2"},
        {"name": "attack_speed",    "value":  0.0, "op": "ADD"},
        {"name": "ranged_damage",   "value":  0.0, "op": "MUL2"},
        {"name": "ranged_speed",    "value":  0.0, "op": "MUL2"},
        {"name": "rarity",          "value":    7}
    ],
    "crafting_items": {
        "normal": {
            "item": "minecraft:cactus"
        }
    },
    "display": {
        "hidden": false,
        "texture_suffix": "iron",
        "texture_color": "11801E",
        "broken_color": "11801E",
        "override_localization": "Cactus"
    },
    "availability": {
        "enabled": true,
        "tier": 1,
        "tool_blacklist": []
    }
}
```

### Tips

tip_dirt.json
```json
{
    "type": "tip",
    "stats": [
        {"name": "durability",      "value":    3, "op": "ADD"},
        {"name": "enchantability",  "value":    1, "op": "ADD"},
        {"name": "harvest_level",   "value":    0, "op": "MAX"},
        {"name": "harvest_speed",   "value": -1.0, "op": "ADD"},
        {"name": "melee_damage",    "value": -0.5, "op": "ADD"},
        {"name": "magic_damage",    "value":  0.0, "op": "ADD"},
        {"name": "attack_speed",    "value": -0.1, "op": "ADD"},
        {"name": "ranged_damage",   "value":  0.0, "op": "ADD"},
        {"name": "ranged_speed",    "value":  0.0, "op": "ADD"},
        {"name": "rarity",          "value":    0}
    ],
    "crafting_items": {
        "normal": {
            "item": "minecraft:dirt"
        }
    },
    "display": {
        "hidden": false,
        "texture_suffix": "iron",
        "texture_color": "B9855C",
        "broken_color": "B9855C",
        "name_color": "underline",
        "override_localization": "Dirt-Coated"
    },
    "availability": {
        "enabled": true,
        "tool_blacklist": []
    }
}
```