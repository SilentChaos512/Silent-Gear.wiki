Existing materials can be overridden by placing a JSON file with the same name in the config folder (`config/silentchaos512/silentgear/materials`). For example, you could copy the `main_iron.json` file from Silent Gear to tweak the stats of iron tools and armor. Note that the **base files included in the mod's JAR file are still loaded**, but _before_ config overrides. This means any objects/fields omitted from the override file will be left unchanged from default.

For details on the material JSON files, please see the [user defined materials page](https://github.com/SilentChaos512/Silent-Gear/wiki/User-Defined-Materials-(Custom-Parts)).

## Where are the files?

Silent Gear's materials can be found in the assets folder [here](https://github.com/SilentChaos512/Silent-Gear/tree/1.12/src/main/resources/assets/silentgear/materials), or you can pull them out of the JAR file (same path). In 1.13, these will move from 'assets' to 'data' from what I understand.