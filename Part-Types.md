Updated on 2018-11-08, for version 0.3.0

All parts will fall under a particular _part type_. Part types are used to limit the parts that can be applied to a tool (having two rods on a shovel wouldn't make sense, right?) These are also part of the file name for part JSONs in 1.12.2 and used to list required crafting components in equipment JSONs.

Like with many other things in Silent Gear, part types can be added by other mods. Any part types Silent's Gems may add in the future will be listed here. For other mods, you will need to check their documentation.

## List

This is a list of all part types added by Silent Gear and Silent's Gems. These values must be listed in the `type` property of part JSON files.
* Silent Gear
    * `binding` - No bindings are currently defined by Gear, by can be added as user-defined parts. Example use: change tool recipes to require a binding part.
    * `bowstring` - Used for bows. You _could_ specify these as recipes components for tools, if so inclined.
    * `grip` - Optional upgrade for all tools, only one per tool.
    * `highlight` - An extra "shine" on top of the tool head. **You should not create new parts of this type!** _Yes, it really is a "part". It was the cleanest way to add an extra render layer._
    * `main` - Used to craft tool, weapons, and armor.
    * `rod` - Used to craft tools.
    * `tip` - Optional upgrade for all tools, only one per tool.
* Silent's Gems
    * `silentgems:gear_soul` - Gear souls, the equivalent of tool souls from Silent's Gems 1.12.2. **You should not create new parts of this type!** These are available in an upcoming release of Silent's Gems for Minecraft 1.13.2 (probably version 3.0.9).

## Adding New Types

Mods can add additional part types if needed. Simply call `PartType#create` as soon as your mod begins constructing. You will also need to create a valid serializer for the part type.