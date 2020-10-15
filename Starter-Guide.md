This is a beginner's guide with a walkthrough of early mod progression.

**Please install JEI (Just Enough Items)** if you have not already. It shows recipes in-game. It's invaluable for playing with mods!

With some exceptions, crafting recipes will not be shown here. JEI shows you almost everything.

# From the Beginning

When you first spawn into the world, you may (depending on the config) spawn with a [blueprint package](https://github.com/SilentChaos512/Silent-Gear/wiki/Blueprint-Package). Using it will place several blueprints into your inventory, so you may want to wait until you have picked a spot to set up.
By default, this only gives a few basic blueprints. You will need to craft blueprints or templates for other items.

If you choose to wait on opening the blueprint package, you can use vanilla tools for now. You can also place vanilla tools back into your crafting grid to **convert them into equivalent Silent Gear tools**. _Not all vanilla tools support conversion by default, but new recipes can be added with data packs._

# Crafting with Templates

Templates are like blueprints, but can only be used once. Blueprints can be used infinitely. Templates are good if you don't yet have paper or blue dye to craft blueprint paper.

Templates require template boards. Template boards require a dagger to craft. Sometimes knives from other mods may work (anything tagged as `forge:knives`). You can craft certain tools without blueprints or templates by using rough rods (read next section).

## Crude Tools

Craft some rough rods with two sticks in a diagonal. Then craft a single main material (cobblestone, flint, wood, etc.) with a rough rod below it (shaped recipe). Finally, craft the dagger with any log to make template boards. The dagger will take a small amount of damage with each use.

![](https://imgur.com/GmPUsVx.png)

![](https://imgur.com/9p63MeM.png)

![](https://imgur.com/C6Sg2dE.png)

From this point on, it would be best to avoid rough rods. The "crude" trait they have reduces the item's stats.

# Materials

Materials are things that can be used to craft gear parts, which in turn are used to craft gear items. Materials have at least one ingredient associated with them, just like recipes. Most materials use an item tag (`forge:ingots/iron`) or item ID (`minecraft:iron_ingot`). Any item that matches the ingredient can be used as the material.

## What Materials Are Available?

This question cannot be properly answered in a wiki, considering the data-driven nature of the mod. Other mods, data packs, and mod packs can all add or modify materials.

Currently there is no in-game guide book. _I will work on it when I am feeling better..._

### Spreadsheet Dump Command

The best solution right now is the use the `/sgear_mats dump` command. This should be done on a singleplayer world with cheats enabled. The resulting TSV file can be imported into any spreadsheet program (Google Sheets, LibreOffice Calc, Excel, etc.) Clicking the path of the file in chat will attempt to open it.

### In JEI

The easiest method is to search for "#material" in JEI (note the "#", which means "search in tooltip"). The results should be all items that can serve as a material.