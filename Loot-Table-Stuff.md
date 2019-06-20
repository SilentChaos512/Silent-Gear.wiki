Silent Gear adds some conditions and functions you can use in loot tables. For example, you can modify the drops of a block if the tool being used has certain parts or traits.

## Important Note

Loot tables are loaded **before parts and traits**. This means Silent Gear cannot warn you if a part/trait ID you entered does not exist.

## Where to Find IDs?

* Parts
    * You can use the `sgear_parts list` command to see a list of registered parts.
    * The "parts GUI", which can be accessed from the crafting station, also shows IDs on the right side when you click on 
a part.
    * Parts usually follow this naming convention: `mod_id:type/name`
* Traits
    * There is currently no command or any easy way to find trait IDs (I'm working on it).
    * For now, you can just look at the files: https://github.com/SilentChaos512/Silent-Gear/tree/1.14/src/main/resources/data/silentgear/silentgear/traits

# Conditions

## `has_part`

Checks if a tool has a particular part. You can also check for a specific range of grades, although this is optional. This evaluates to false if the part does not exist.

### Format

* `part` - The trait ID
* `grade` - A specific grade or range of grades the match. Can be string or object. If omitted, all grades including `NONE` will match. The `min` and `max` properties are optional. Note that NONE is considered to be less than E.
    * `min` - The lowest grade to match (defaults to NONE)
    * `max` - The highest grade to match (defaults to SSS)

### Example

```json
{
    "condition": "silentgear:has_part",
    "part": "silentgear:main/diamond",
    "grade": {
        "min": "C",
        "max": "SSS"
    }
}
```

## `has_trait`

Checks if a tool has a particular trait. Can also check the level of the trait. This evaluates to false if the trait does not exist.

### Format

* `trait` - The trait ID
* `level` - The level or range of levels to match. Can be int or object. If omitted, matches level 1 and higher. The `min` or `max` property can be omitted.
    * `min` - The smallest level to match (defaults to 1)
    * `max` - The highest level to match (defaults to Integer.MAX_VALUE)

### Example

```json
{
    "condition": "silentgear:has_trait",
    "trait": "silentgear:magmatic",
    "level": {
        "min": "1",
        "max": "1"
    }
}
```

# Functions

## `select_tier`

When applied to a gear item, this will randomize its parts, with the main parts being of the given tier.

### Format

* `tier` - The tier of main parts to select (defaults to 2)

### Example

```json
{
    "function": "silentgear:select_tier",
    "tier": 3
}
```

## `set_parts`

Allows specific parts to be set on a gear item. You can set grades on each part. Remember that grades only apply to main parts. I also recommend **putting all main parts at the start of the parts list**. Also remember the order of main parts does matter.

### Format

* `parts` - The part list (please put all main parts first). Each element is an object:
    * `part` - The part ID (required). If the part does not exist, it will be ignored. The _number of main parts_ does not need to match the "normal" number for the item. It can have less or more.
    * `grade` - The grade of the part (optional). If omitted, the part is left ungraded (and thus receives a random grade).

### Example

```json
{
    "function": "silentgear:set_parts",
    "parts": [
        {
            "part": "silentgear:main/diamond",
            "grade": "S"
        },
        {
            "part": "silentgear:main/diamond",
            "grade": "S"
        },
        {
            "part": "silentgear:main/emerald",
            "grade": "S"
        },
        {
            "part": "silentgear:rod/blaze"
        },
        {
            "part": "silentgear:tip/redstone"
        }
    ]
}
```