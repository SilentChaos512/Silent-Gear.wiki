This is a beginner's guide with a walkthrough of early mod progression.

**Please install JEI (Just Enough Items)** if you have not already. It shows recipes in-game. It's invaluable for playing with mods!

With some exceptions, crafting recipes will not be shown here. JEI shows you almost everything. When in doubt, try putting items into a crafting grid together. That is how most upgrades are applied (although some require the smithing table).

# Terminology

- **Gear Item** (or just "gear") - A tool/weapon/armor/other item that is created using _parts_ (and typically a blueprint). All instances of any given type of gear is associated with a single item, and distinguished by their NBT.
- **Part** (or "gear part") - Something used to create gear items. They are associated with an item. Most parts are made of _materials_ (such parts are called **compound parts**), but some are not. Many require a blueprint to craft.
- **Material** - Something used to create compound parts. These are the main contributors of _stats_ and _traits_. Most have at least one ingredient associated with them, just like recipes. Most materials use an item tag (`forge:ingots/iron`) or item ID (`minecraft:iron_ingot`). Any item that matches the ingredient can be used as that material.
- **Stat** - A value that determines some property of an item, such as harvest speed or attack damage. _Materials_ and _parts_ can provide **stat modifiers** which contribute to the final stat value of the gear item. Stats can sometimes be modified by traits.
- **Trait** - Gives unique abilities/properties to gear items. Some will increase/decrease stats as durability is lost, provide potion effects to the user or attack target, give right-click abilities, and many other things. Most traits come from _materials_, but sometimes _parts_ will give traits by themselves.

# From the Beginning

When you first spawn into the world, you may (depending on the config) spawn with a [blueprint package](https://github.com/SilentChaos512/Silent-Gear/wiki/Blueprint-Package). Using it will place several blueprints into your inventory, so you may want to wait until you have picked a spot to set up.
By default, this only gives a few basic blueprints. You will need to craft blueprints or templates for other items.

If you choose to wait on opening the blueprint package, you can use vanilla tools for now. You can also place vanilla tools back into your crafting grid to **convert them into equivalent Silent Gear tools**. _Not all vanilla tools support conversion by default, but new recipes can be added with data packs._

# Crafting with Templates

Templates are like blueprints, but can only be used once. Blueprints can be used infinitely. Templates are good if you don't yet have paper or blue dye to craft blueprint paper.

Templates require template boards. Template boards require a dagger to craft. Sometimes knives from other mods may work (anything tagged as `forge:knives`). You can craft certain tools without blueprints or templates by using rough rods (read next section). Your blueprint package may have given you a dagger blueprint. If not, use one of the crude tool recipes.

## Crude Tools

Craft some rough rods with two sticks in a diagonal. Then craft a single main material (cobblestone, flint, wood, etc.) with a rough rod below it (shaped recipe). Finally, craft the dagger with any log to make template boards. The dagger will take a small amount of damage with each use.

![](https://imgur.com/GmPUsVx.png)

![](https://imgur.com/9p63MeM.png)

![](https://imgur.com/C6Sg2dE.png)

From this point on it would be best to avoid rough rods, as they reduce the item's stats.

# Materials

Materials are things that can be used to craft gear parts, which in turn are used to craft gear items. Materials have at least one ingredient associated with them, just like recipes. Most materials use an item tag (`forge:ingots/iron`) or item ID (`minecraft:iron_ingot`). Any item that matches the ingredient can be used as the material.

## What Materials Are Available?

This question cannot be properly answered in a wiki, considering the data-driven nature of the mod. Other mods, data packs, and mod packs can all add or modify materials.

Currently there is no in-game guide book. _I will work on it... eventually. It's a difficult task from the coding side._

### Spreadsheet Dump Command

The best solution right now is the use the `/sgear_mats dump` command. This should be done on a singleplayer world with cheats enabled. The resulting TSV file can be imported into any spreadsheet program (Google Sheets, LibreOffice Calc, Excel, etc.) Clicking the path of the file in chat will attempt to open it.

### In JEI

The easiest method is to search for "#material" in JEI (note the "#", which means "search in tooltip"). The results should be all items that can serve as a material.

# Enchanting

Silent Gear items can be enchanted in the same ways as any other item. This includes the enchanting table and enchanted books. Items with an enchantability stat of zero cannot be enchanted.

## Enchantment Traits

Traits can add enchantments to items as well. Enchantment traits can be added with data packs. Unfortunately, items that receive enchantments through traits will not be enchantable in the enchanting table.