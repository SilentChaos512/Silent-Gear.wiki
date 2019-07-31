silent Gear expands the crafting system a bit with some new ingredient and recipe types.

# Ingredient Types

## Part Type - `silentgear:part_type`

Matches any item that corresponds to a part of the given type. This is absolutely essential for gear crafting recipes! Using this ingredient type, you can modify recipes to require parts of any type. A list of part types can be found [here](https://github.com/SilentChaos512/Silent-Gear/wiki/Part-Types).

Note that if that namespace is omitted, it defaults to `silentgear` instead of `minecraft`. So, `main` is the same as `silentgear:main`.

```json
{
    "type": "silentgear:part_type",
    "part_type": "silentgear:main"
}
```

## Custom Tipped Upgrades - `silentgear:custom_tipped_upgrade`

This matches a custom tipped upgrade item with a given part ID. _You should not need to use this in most cases_, this ingredient type is created for custom tipped upgrade parts when needed.

```json
{
    "type": "silentgear:custom_tipped_upgrade",
    "part": "datapack:tip/my_part"
}
```

# Recipe Types

## Shapeless Gear Crafting - `silentgear:gear_crafting`

The recipe type used by most built-in gear recipes. The format is identical to vanilla shapeless recipes. Should be used with `silentgear:part_type` ingredients, but other ingredient types can be used in addition to that.

Examples can be found [here](https://github.com/SilentChaos512/Silent-Gear/tree/1.14/src/main/resources/data/silentgear/recipes/gear)

## Shaped Gear Crafting - `silentgear:shaped_gear_crafting`

The recipe type used by rough tool recipes, but could be used for normal gear recipes if you want to do so. The format is identical to vanilla shaped recipes. Should be used with `silentgear:part_type` ingredients, but other ingredient types can be used in addition to that.

Examples can be found [here](https://github.com/SilentChaos512/Silent-Gear/tree/1.14/src/main/resources/data/silentgear/recipes/gear/rough)
