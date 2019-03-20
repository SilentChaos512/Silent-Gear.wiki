**Note**: _This feature is no longer available as of Minecraft 1.13.2_.

Gear classes (tools, weapons, and armor) have many of their properties defined in JSON files. Like materials, these can be overridden in the config folder. To override, make a copy of the JSON, place it in `config/silentchaos512/silentgear/equipment`, and modify it. There are currently three main objects in the file, `modifiers`, `base_modifiers`, and `crafting`.

_This page was written around the release of 0.2.0 for Minecraft 1.12.2. If something seems wrong, message me somewhere (like my Discord server: https://discord.gg/gh84eWK)._

## Where are the files?

Equipment JSONs can be found [here](https://github.com/SilentChaos512/Silent-Gear/tree/1.12/src/main/resources/assets/silentgear/equipment) or in the assets folder in the JAR

# File Structure

## Base Modifiers

Base modifiers (object `base_modifiers`) are the starting values for stat calculations. A single base modifier (only one, no more) can be set for any stat (even stats added by other mods). If omitted, the base modifier for a stat is zero.

## Modifiers

Modifiers (object `modifiers`) are additional stat modifiers applied to the base modifier and with modifiers from materials. Typically you would want these to be multipliers, but you could select any operator. Unlike materials, **you can only have one modifier per stat**.

## Crafting

The `crafting` object allows you to determine what types of parts and how many are required to craft an item. As of 0.2.0, these **can be any registered part type for tools**, even types added by other mods. These include `binding`, `bowstring`, `grip`, `main` (number of pieces to craft the head), `rod`, and `tip`. Normal crafting rules still apply, so mains will always go to tool heads and can be mixed, other part types may not be mixed. **Armor can only be crafted from mains**, regardless of what you add to the JSON.