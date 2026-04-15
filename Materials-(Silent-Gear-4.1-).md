Materials are used to craft compound parts, such as tool heads, rods, and other parts. A single material often supports multiple part types. Materials are linked to items with ingredients, just like how items are specified in recipes. Any single item cannot be linked to multiple materials.

A material is valid for a given part type if it has a `properties` object assigned to that part type, even if the properties object is empty.

See also: [Part Types](https://github.com/SilentChaos512/Silent-Gear/wiki/Part-Types)

## File Location

All material data files should be placed in `data/my_namespace/silentgear_materials`, where `my_namespace` is a namespace that you have chosen for your data pack or mod. All files in `data/*/silentgear_materials` will be considered as materials.

**You should never use the `silentgear` namespace** unless you are overriding existing materials!

## Examples

Data packs are a vanilla Minecraft feature, so there is plenty of information and tutorials online. These examples should be more than enough to get you started, assuming you already know the basics of data packs from vanilla.

### Built-in Files

Built-in data files can be found here on GitHub or in the mod JAR file.

Material data files:
[26.1.x](https://github.com/SilentChaos512/Silent-Gear/tree/26.1.x/src/generated/resources/data/silentgear/silentgear_materials) |
[1.21.1](https://github.com/SilentChaos512/Silent-Gear/tree/1.21.1/src/generated/resources/data/silentgear/silentgear_materials)

# Specification

This is an outline of the JSON format. Many items are described in greater detail below.

- `type` (string) - The material type, which is typically `silentgear:simple`
- `parent` (string) - The parent for the material, which can be `silentgear:empty` if it has no parent. Most materials have no parent.
- `crafting` (object) - An object containing crafting-related properties of the material
  - `can_salvage` (boolean) - Indicates whether or not the material can be salvaged
  - `categories` (list) - A list of **material categories** the material falls into (empty lists are highly discouraged)
  - `gear_type_blacklist` (list) - A list of gear types the material is not allowed to be used in (may be empty)
  - `ingredient` (ingredient string/object) - An ingredient (exactly like what is used in recipes) to match items to the material
  - `part_substitutes` (object) - A map of part type -> ingredient that allows items to be substituted as parts made of this material for crafting purposes.
- `display` (object) - Contains visual properties of the material
  - `color` (string) - A color for the material, specified as a Silent Lib Color, which allows common CSS color names and an RGB hex format (e.g. "#FFDC143C")
  - `equippable` (object, MC 1.21.11+ only) - An Equippable data component to attach to armor, which sets the visual properties of armor.
  - `main_texture_type` (string) - A basic texture for parts made of this material (can be either "HIGH_CONTRAST" or "LOW_CONTRAST").
  - `name` (text component object) - The name of the material displayed in game. Built-in materials use translated text, while data packs will typically use literal text.
  - `name_prefix` (text component object) - An optional name prefix (may be `""` if no prefix is needed). Prefixes are rarely needed.
- `properties` (object) - A map of part type -> property map (property maps may be empty, but must exist for all supported part types)
  - `<part_type_id> (object) - map of property -> property value

# Details for data files

## Type

Material types include `silentgear:simple`, `silentgear:compound`, `silentgear:custom_compound`, and `silentgear:processed`. The vast majority of materials will be `silentgear:simple`, but `silentgear:custom_compound` may be useful for some data packs.

## Parent

Materials will inherit some properties from their parents. Most materials do not need a parent, in which case it can be `silentgear:empty`, indicating no parent. Examples of materials with parents include different wood and wool types. Each block has it's own material so it can have a different color, but they share many properties. So specifying a parent reduces the amount of duplicate data in your JSON files.

Materials have have parents are called "child" materials. Child materials will be matched with items before their parents. For example, the "wood" material matches all `#minecraft:planks`, but any child materials that match specific planks (such as oak planks or spruce planks) will match the child material instead. The parent material will match any items that child materials do not match, such as modded planks. _In older versions of Silent Gear, a special "exclusion ingredient" on the parent material was needed to accomplish this, but not anymore._

## Crafting

All crafting-related properties that match materials to items, combined into a single object.

### `categories`

Categories determine synergy when mixing materials in alloy makers, as well as what alloy makers will accept the materials. Some recipes (like elytra wings) will also restrict materials to certain categories.

While a set of categories is defined by the mod, you can simply enter any string to create a new category. This also means you need to be cautious when entering categories, as a typo will create a new category rather than causing an error.

A list of built-in categories at time of writing (2026-04-15):
- metal
- gem
- rock
- dust
- cloth
- fiber
- wood
- organic
- slime
- sheet
- intangible
- basic
- intermediate
- advanced
- endgame

### `ingredient`

The item(s) that match the material for crafting parts. This is specified as an `Ingredient`, which is how items are specified in recipes. The exact JSON format will depend on the Minecraft version. Some common examples are shown below, but anything that works in a recipe ingredient should work here as well.

Note that child materials will always match to items before their parents, so it is okay for parent ingredients to contain their children (see the "Parent" section above).

#### Minecraft 1.21.11+

Most ingredients will be simply a string containing either the item ID or tag ID (with leading "#" for tags only)

```json
"ingredient": "#c:ingots/iron"
```

or...

```json
"ingredient": "minecraft:iron_ingot"
```

#### Minecraft 1.21.1

All ingredients are packed into an object, typically containing either an "item" or "tag" field. There is no "#" before tags, unlike newer versions.

```json
"ingredient": {
  "tag": "c:ingots/iron"
}
```

or...

```json
"ingredient": {
  "item": "minecraft:iron_ingot"
}
```

