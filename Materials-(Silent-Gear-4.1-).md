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