Welcome to the Silent-Gear wiki! Below are **two sections**, one with pages that should be useful for **those just playing** with the mod, the other for **those who are creating a mod/data pack**.

# For Players

* Starter Guide [(Silent Gear 4)](https://github.com/SilentChaos512/Silent-Gear/wiki/Starter-Guide-(Silent-Gear-4))/[(Silent Gear 3)](https://github.com/SilentChaos512/Silent-Gear/wiki/Starter-Guide) - An incomplete walkthrough, but it will get you started and answer some common questions
* [Blueprint Package](https://github.com/SilentChaos512/Silent-Gear/wiki/Blueprint-Package) - You may have spawned with this
* [Gear Classes](https://github.com/SilentChaos512/Silent-Gear/wiki/Gear-Classes) - Descriptions of most gear items which can be crafted
* [Parts](https://github.com/SilentChaos512/Silent-Gear/wiki/Parts) - A list of part types and their purposes
* [Repairing Gear](https://github.com/SilentChaos512/Silent-Gear/wiki/Repairing-Gear) - How to repair your tools, weapons, and armor (repair kits)
* [Paint Mixer and Paint](https://github.com/SilentChaos512/Silent-Gear/wiki/Paint-Mixer-and-Paint) - Colorize gear items however you want!
* [Synergy](https://github.com/SilentChaos512/Silent-Gear/wiki/Synergy) - Mixing materials for additional bonuses _(OUTDATED, but still useful)_
* [Grades](https://github.com/SilentChaos512/Silent-Gear/wiki/Grades) - Grading and the material grader (formerly "part analyzer")
* [Stats](https://github.com/SilentChaos512/Silent-Gear/wiki/Stats) - I recommend players at least skim over the list of stats
* Traits- A list of traits, those things that many materials have
  * [1.21.x (Silent Gear only)](https://github.com/SilentChaos512/Silent-Gear/wiki/Traits-(1.21.x))
  * [Pre-1.21](https://github.com/SilentChaos512/Silent-Gear/wiki/Trait-List)
  * [Extended Trait List](https://github.com/SilentChaos512/Silent-Gear/wiki/Trait-List-with-Add-ons) - Generated with several add-on mods installed. May not be updated as regularly as the main list.
* [Blueprint Book](https://github.com/SilentChaos512/Silent-Gear/wiki/Blueprint-Book) - Efficient storage for blueprints
* [Commands](https://github.com/SilentChaos512/Silent-Gear/wiki/Commands) - List of available commands _(BADLY OUTDATED!)_
* [Stone Anvil](https://github.com/SilentChaos512/Silent-Gear/wiki/Stone-Anvil) - Crafts one item into another by using a tool
* [Starlight Charger](https://github.com/SilentChaos512/Silent-Gear/wiki/Starlight-Charger) - Gives big stat bonuses to materials
* [Supercharger](https://github.com/SilentChaos512/SilentGems/wiki/Supercharger-(SGear)) (_Silent's Gems_) - Supercharging parts greatly increases their stats

# For Mod/Pack Makers

Pages useful for anyone creating a mod, mod pack, or data pack. Remember to **check the log file** if things are not working out! If Silent Gear is unable to read a file you created, it will tell you _why_ it failed, giving you clues of how to fix it.

* [Gear Types](https://github.com/SilentChaos512/Silent-Gear/wiki/Gear-Types)
* [Part Types](https://github.com/SilentChaos512/Silent-Gear/wiki/Part-Types)
* Materials [1.21.1 and up](https://github.com/SilentChaos512/Silent-Gear/wiki/Materials-(1.21-and-up)) | [1.16.x-1.20.x](https://github.com/SilentChaos512/Silent-Gear/wiki/Materials-(1.16-to-1.20))
    * [~Old page on gear parts~](https://github.com/SilentChaos512/Silent-Gear/wiki/Gear-Parts) - Add new parts which can be used to craft tools and armor _(Minecraft 1.14.4 and 1.15.2 only)_
    * [~Even older Page for 1.12.2~](https://github.com/SilentChaos512/Silent-Gear/wiki/User-Defined-Materials-(Custom-Parts)) - _Why you do this to yourself?_
* [Recipes and Ingredients](https://github.com/SilentChaos512/Silent-Gear/wiki/Recipes-and-Ingredients) - Change recipes, use materials in recipes, etc.
* [Loot Table Stuff](https://github.com/SilentChaos512/Silent-Gear/wiki/Loot-Table-Stuff) - If you want to add custom gear to loot tables, or consider the properties of tools when selecting drops
* [Stats](https://github.com/SilentChaos512/Silent-Gear/wiki/Stats) - All the nitty-gritty details

## For Mod Developers

(**1.21 and beyond**)  
Silent Gear now uses registries for anything not directly loaded from a JSON file. Part types, gear types, trait effect types, and more are now registries. Simply create a `DeferredRegister` with the appropriate registry in `SgRegistries` and register your new objects!

(Original text)  
If you want to add new parts or traits with your mod, the process is very similar to creating a data pack. Just create the part/trait JSON files and make sure they are in the [correct location](https://github.com/SilentChaos512/Silent-Gear/wiki/Gear-Parts#adding-parts).

If you are adding a new part type or none of the existing trait types do what you need, ~~you will need to register a new serializer for them. See the `register` method in `PartSerializers` and `TraitSerializers`.~~ Creating a new [part type](https://github.com/SilentChaos512/Silent-Gear/wiki/Part-Types) as soon as your mod begins constructing should also register the serializer for you. The concept is very similar to vanilla's recipe serializers and the like.

# When Something Goes Wrong...

## Check Your Logs!

Because it's worth saying a second time. The logs will give you clues when something fails. Don't forget to _load a world first_, as most files are loaded after the world starts loading, same as other data pack resources.

Silent Gear should never crash (keyword being _should_) because of malformed JSON files. Such files will either be ignored or partially loaded, to whatever extent the mod is able to do so.

### Missing Parts/Traits, Cannot Craft Gear

This lovely bug is caused when something goes wrong when loading data files, usually in another mod. This causes all files that would have loaded after the error to not load, including files from unrelated mods.

**You can identify the problem by searching your log file for "Failed to reload data packs".** The stacktrace after that will usually mention the offending mod.

### Or If All Else Fails...

You can ask me on my Discord server: https://discord.gg/Adyk9zHnUn. Please do not direct message (DM) me. But you will get a response to questions in the `#silent-gear` or `tech-support` channels.

If your are sure something is actually broken or you feel it could be improved, open a new issue on the [issue tracker](https://github.com/SilentChaos512/Silent-Gear/issues). Issues are the best way to ensure bugs get fixed.