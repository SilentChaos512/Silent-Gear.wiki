# Traits

Generated in-game by `sgear_traits dump_md` command on 2020/11/15 15:26:54

This data may or may not be accurate depending on the mod pack you are playing and the mods or data packs installed.

## Trait Types

These are trait serializers. You can define custom instances of these types using data packs.
Code for traits and their serializers can be found in `net.silentchaos512.gear.gear.trait`.

Note that "simple" traits are often used where custom code is required.
They are not especially useful when just defined by a data pack.

- `silentgear:synergy`
- `silentgear:durability_trait`
- `silentgear:stat_modifier_trait`
- `silentgear:nbt_trait`
- `silentgear:target_effect`
- `silentgear:enchantment_trait`
- `silentgear:simple_trait`
- `silentgear:block_placer`
- `silentgear:attribute_trait`
- `silentgear:damage_type_trait`
- `silentgear:potion_effect_trait`

## List of Traits
### [Accelerate](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/accelerate.json)
- Gains harvest speed, attack speed, and ranged speed as damaged
- Found On: Azure Electrum (Main, Tool Rod)
- ID: `silentgear:accelerate`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Extra Info:
  - Ranged Speed: 0.01 * level * damage
  - Attack Speed: 0.01 * level * damage
  - Harvest Speed: 2.0 * level * damage

### [Adamant](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/adamant.json)
- Armor increases damage resistance, tools deal more damage to mobs with a base health of more than 10 hearts
- Found On: Nothing
- ID: `silentgear:adamant`
- Type: `silentgear:potion_effect_trait`
- Max Level: 5
- Extra Info:
  - armor
    - Resistance: [1, 1, 1, 2]

### [Ancient](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/ancient.json)
- Increases XP dropped by blocks and mobs
- Found On: End Stone (Main, Tool Rod), Stone (Main)
- ID: `silentgear:ancient`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Aquatic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/aquatic.json)
- Full set of armor gives water breathing, deals more damage to aquatic mobs
- Found On: Prismarine (Coating)
- ID: `silentgear:aquatic`
- Type: `silentgear:potion_effect_trait`
- Max Level: 5
- Extra Info:
  - armor
    - Water Breathing: [1] (full set required)

### [Brilliant](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/brilliant.json)
- Shiny! Piglin like.
- Found On: Blaze Gold (Main), Gold (Main)
- ID: `silentgear:brilliant`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Brittle](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/brittle.json)
- Gear sometimes takes extra damage (cancels with Malleable)
- Found On: Basalt (Main, Tool Rod), Blackstone (Main, Tool Rod), Diamond (Tip Upgrade, Main, Tool Rod), Emerald (Tip Upgrade, Main, Tool Rod), Flint (Tool Rod), Obsidian (Tool Rod), Quartz (Tool Rod), Stone (Tool Rod), Terracotta (Main, Tool Rod)
- ID: `silentgear:brittle`
- Type: `silentgear:durability_trait`
- Max Level: 5
- Cancels With: silentgear:malleable
- Extra Info:
  - 1.0 damage with a 10% chance per level

### [Bulky](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/bulky.json)
- TODO, not tested
- Found On: Nothing
- ID: `silentgear:bulky`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Extra Info:
  - Attack Speed: -0.075 * level * damage

### [Chilled](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/chilled.json)
- Deals more damage the Nether and fire-immune mobs
- Found On: Nothing
- ID: `silentgear:chilled`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Chipping](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/chipping.json)
- Reduces armor or increases harvest speed as gear is damaged
- Found On: Basalt (Main, Tool Rod), Bone (Main), Obsidian (Tool Rod), Quartz (Tip Upgrade), Terracotta (Main)
- ID: `silentgear:chipping`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Extra Info:
  - Harvest Speed: 0.25 * level * damage * value
  - Armor: -0.075 * level * damage * value

### [Confetti!](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/confetti.json)
- I like big boom boom
- Found On: Nothing
- ID: `silentgear:confetti`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Crude](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/crude.json)
- Reduces synergy (cancels with Synergy Boost)
- Found On: Rough Wood (Tool Rod)
- ID: `silentgear:crude`
- Type: `silentgear:synergy`
- Max Level: 5
- Cancels With: silentgear:synergistic, silentgear:rustic
- Extra Info:
-0.04 synergy if greater than 0.0

### [Crushing](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/crushing.json)
- Increases armor or decreases attack damage as gear is damaged
- Found On: Obsidian (Main), Quartz (Main), Stone (Tool Rod), Terracotta (Tool Rod)
- ID: `silentgear:crushing`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Extra Info:
  - Attack Damage: -0.1667 * level * damage * value
  - Armor: 0.05 * level * damage * value

### [Cursed](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/cursed.json)
- Reduces luck, how unfortunate
- Found On: Nothing
- ID: `silentgear:cursed`
- Type: `silentgear:attribute_trait`
- Max Level: 7
- Cancels With: silentgear:lucky
- Extra Info:
  - all/mainhand
    - minecraft:generic.luck: ADDITION [-0.5, -1.0, -1.5, -2.0, -3.0, -4.0, -5.0]
  - all/offhand
    - minecraft:generic.luck: ADDITION [-0.5, -1.0, -1.5, -2.0, -3.0, -4.0, -5.0]

### [Eroded](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/eroded.json)
- Increases harvest speed and reduces attack damage as gear is damaged
- Found On: Netherrack (Main, Tool Rod)
- ID: `silentgear:eroded`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Cancels With: silentgear:jagged
- Extra Info:
  - Attack Damage: -0.15 * level * damage * value
  - Harvest Speed: 0.15 * level * damage * value

### [Fiery](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/fiery.json)
- Adds Fire Aspect or Flame to appropriate gear
- Found On: Blaze Gold (Tip Upgrade), Crimson Iron (Tip Upgrade)
- ID: `silentgear:fiery`
- Type: `silentgear:enchantment_trait`
- Max Level: 2
- Extra Info:
  - ranged_weapon
    - minecraft:flame: [1]
  - melee_weapon
    - minecraft:fire_aspect: [1, 2]

### [Flame Ward](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/flame_ward.json)
- Gives fire resistance on armor (full set only)
- Found On: Crimson Steel (Main)
- ID: `silentgear:flame_ward`
- Type: `silentgear:potion_effect_trait`
- Max Level: 1
- Extra Info:
  - armor
    - Fire Resistance: [1] (full set required)

### [Flammable](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/flammable.json)
- Takes damage when on fire and can be used as fuel
- Found On: Wooden (Main)
- ID: `silentgear:flammable`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Flexible](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/flexible.json)
- Gear occasionally takes less damage (cancels with Brittle)
- Found On: Azure Electrum (Tool Rod), Azure Silver (Tool Rod), Blaze Gold (Tool Rod), Bone (Tool Rod), Flax (Binding), Leather (Grip), Netherrack (Main, Tool Rod), Netherwood (Main, Tool Rod), Sinew (Binding, Bowstring), String (Binding), Wooden (Main, Tool Rod)
- ID: `silentgear:flexible`
- Type: `silentgear:durability_trait`
- Max Level: 5
- Cancels With: silentgear:brittle
- Extra Info:
  - -1.0 damage with a 5% chance per level

### [Hard](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/hard.json)
- Increases harvest speed or decreases ranged damage as item is damaged (cancels with Soft)
- Found On: Blackstone (Main, Tool Rod), Crimson Iron (Main), Crimson Steel (Main)
- ID: `silentgear:hard`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Cancels With: silentgear:soft
- Extra Info:
  - Ranged Damage: -0.1 * level * damage * value
  - Harvest Speed: 0.05 * level * damage * value

### [Heavy](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/heavy.json)
- Armor decreases movement speed
- Found On: Nothing
- ID: `silentgear:heavy`
- Type: `silentgear:attribute_trait`
- Max Level: 5
- Cancels With: silentgear:light
- Extra Info:
  - armor/head
    - minecraft:generic.movement_speed: MULTIPLY_BASE [-0.01, -0.02, -0.03, -0.04, -0.05]
  - armor/feet
    - minecraft:generic.movement_speed: MULTIPLY_BASE [-0.01, -0.02, -0.03, -0.04, -0.05]
  - armor/legs
    - minecraft:generic.movement_speed: MULTIPLY_BASE [-0.01, -0.02, -0.03, -0.04, -0.05]
  - armor/chest
    - minecraft:generic.movement_speed: MULTIPLY_BASE [-0.01, -0.02, -0.03, -0.04, -0.05]

### [Holy](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/holy.json)
- Deals extra damage to the undead
- Found On: Lapis Lazuli (Tip Upgrade)
- ID: `silentgear:holy`
- Type: `silentgear:damage_type_trait`
- Max Level: 5

### [Indestructible](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/indestructible.json)
- Prevents durability loss
- Found On: Nothing
- ID: `silentgear:indestructible`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Jabberwocky](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/jabberwocky.json)
- ’Twas brillig, and the slithy toves / Did gyre and gimble in the wabe
- Found On: Nothing
- ID: `silentgear:jabberwocky`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Jagged](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/jagged.json)
- Increases attack damage or decreased ranged damage as item is damaged
- Found On: Blackstone (Main, Tool Rod), End Stone (Main, Tool Rod), Flint (Main, Tool Rod), Netherwood (Main), Obsidian (Main), Quartz (Tip Upgrade, Main), Wooden (Main)
- ID: `silentgear:jagged`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Cancels With: silentgear:eroded
- Extra Info:
  - Ranged Damage: -0.1667 * level * damage * value
  - Attack Damage: 0.1667 * level * damage * value

### [Light](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/light.json)
- Armor increases movement speed
- Found On: Azure Electrum (Main)
- ID: `silentgear:light`
- Type: `silentgear:attribute_trait`
- Max Level: 5
- Cancels With: silentgear:heavy
- Extra Info:
  - armor/head
    - minecraft:generic.movement_speed: MULTIPLY_BASE [0.01, 0.02, 0.03, 0.04, 0.05]
  - armor/feet
    - minecraft:generic.movement_speed: MULTIPLY_BASE [0.01, 0.02, 0.03, 0.04, 0.05]
  - armor/legs
    - minecraft:generic.movement_speed: MULTIPLY_BASE [0.01, 0.02, 0.03, 0.04, 0.05]
  - armor/chest
    - minecraft:generic.movement_speed: MULTIPLY_BASE [0.01, 0.02, 0.03, 0.04, 0.05]

### [Lucky](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/lucky.json)
- Adds luck when held (this is not Fortune)
- Found On: Lapis Lazuli (Tip Upgrade)
- ID: `silentgear:lucky`
- Type: `silentgear:attribute_trait`
- Max Level: 7
- Cancels With: silentgear:cursed
- Extra Info:
  - all/mainhand
    - minecraft:generic.luck: ADDITION [0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 5.0]
  - all/offhand
    - minecraft:generic.luck: ADDITION [0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 5.0]

### [Lustrous](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/lustrous.json)
- Tools gain a large harvest speed boost when in light
- Found On: Diamond (Tip Upgrade, Main, Tool Rod), Glowstone (Tip Upgrade)
- ID: `silentgear:lustrous`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Magmatic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/magmatic.json)
- Auto-smelting
- Found On: Crimson Steel (Tip Upgrade)
- ID: `silentgear:magmatic`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Magnetic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/magnetic.json)
- Pulls in nearby items
- Found On: Iron (Main, Tool Rod)
- ID: `silentgear:magnetic`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Malleable](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/malleable.json)
- Gear sometimes takes less damage (cancels with Brittle)
- Found On: Azure Electrum (Tip Upgrade, Main), Azure Silver (Tip Upgrade, Main), Blaze Gold (Main), Crimson Iron (Main, Tool Rod), Crimson Steel (Main, Tool Rod), Gold (Tip Upgrade, Main, Tool Rod), Iron (Tip Upgrade, Main)
- ID: `silentgear:malleable`
- Type: `silentgear:durability_trait`
- Max Level: 5
- Cancels With: silentgear:brittle
- Extra Info:
  - -1.0 damage with a 10% chance per level

### [Moonwalker](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/moonwalker.json)
- I don't believe in gravity!
- Found On: Azure Silver (Main)
- ID: `silentgear:moonwalker`
- Type: `silentgear:attribute_trait`
- Max Level: 5
- Extra Info:
  - boots/feet
    - forge:entity_gravity: MULTIPLY_BASE [-0.15, -0.3, -0.45000002, -0.6, -0.75]

### [Multi-break](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/multi_break.json)
- TODO, not coded
- Found On: Nothing
- ID: `silentgear:multi_break`
- Type: `silentgear:simple_trait`
- Max Level: 5

### [Organic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/organic.json)
- Gains enchantability, but loses magic damage as the item is damaged
- Found On: String (Bowstring)
- ID: `silentgear:organic`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Cancels With: silentgear:eroded
- Extra Info:
  - Enchantability: 0.1 * level * damage * value
  - Magic Damage: -0.15 * level * damage * value

### [Racker](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/racker.json)
- Places netherrack at the cost of durability
- Found On: Nothing
- ID: `silentgear:racker`
- Type: `silentgear:block_placer`
- Max Level: 1
- Extra Info:
  - Places: minecraft:netherrack
  - Durability Cost: 3

### [Refractive](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/refractive.json)
- Place phantom lights when used
- Found On: Glowstone (Tip Upgrade)
- ID: `silentgear:refractive`
- Type: `silentgear:block_placer`
- Max Level: 1
- Extra Info:
  - Places: silentgear:phantom_light
  - Durability Cost: 5

### [Rustic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/rustic.json)
- Increases synergy if it's 100% or less
- Found On: Terracotta (Main, Tool Rod)
- ID: `silentgear:rustic`
- Type: `silentgear:synergy`
- Max Level: 5
- Cancels With: silentgear:synergistic
- Extra Info:
+0.05 synergy if between 0.749 and 1.001

### [Silky](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/silky.json)
- Adds Silk Touch to harvest tools
- Found On: Nothing
- ID: `silentgear:silky`
- Type: `silentgear:enchantment_trait`
- Max Level: 1
- Extra Info:
  - harvest_tool
    - minecraft:silk_touch: [1]

### [Soft](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/soft.json)
- Reduces harvest speed as tool is damaged (cancels with Hard)
- Found On: Azure Silver (Tip Upgrade, Main), Blaze Gold (Tip Upgrade, Main), Gold (Tip Upgrade, Main)
- ID: `silentgear:soft`
- Type: `silentgear:stat_modifier_trait`
- Max Level: 5
- Cancels With: silentgear:hard
- Extra Info:
  - Harvest Speed: -0.15 * level * damage * value

### [Spoon](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/spoon.json)
- Pickaxes can mine soil
- Found On: Nothing
- ID: `silentgear:spoon`
- Type: `silentgear:simple_trait`
- Max Level: 1

### [Stellar](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/stellar.json)
- Armor gives speed and jump boost, items slowly repair themselves
- Found On: Nothing
- ID: `silentgear:stellar`
- Type: `silentgear:potion_effect_trait`
- Max Level: 5
- Extra Info:
  - armor
    - Speed: [0, 1, 2, 3]
    - Jump Boost: [1, 2, 3, 4]

### [Synergistic](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/synergistic.json)
- Gear gets a synergy bonus (if base value is more than 100%)
- Found On: Blaze Gold (Tool Rod), Emerald (Tip Upgrade, Main, Tool Rod), Flax (Bowstring), Wool (Grip)
- ID: `silentgear:synergistic`
- Type: `silentgear:synergy`
- Max Level: 5
- Cancels With: silentgear:crude
- Extra Info:
+0.04 synergy if greater than 1.0

### [Terminus](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/terminus.json)
- Creates and places stone blocks when used
- Found On: Nothing
- ID: `silentgear:terminus`
- Type: `silentgear:block_placer`
- Max Level: 1
- Extra Info:
  - Places: minecraft:stone
  - Durability Cost: 3

### [Venom](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/venom.json)
- Poisons the target when attacked
- Found On: Nothing
- ID: `silentgear:venom`
- Type: `silentgear:target_effect`
- Max Level: 5
- Extra Info:
  - tool
    - Level 1:
      - effect.minecraft.poison, Duration: 80
    - Level 2:
      - effect.minecraft.poison, Duration: 160
    - Level 3:
      - effect.minecraft.poison, Duration: 240
    - Level 4:
      - effect.minecraft.poison, Duration: 320
    - Level 5:
      - effect.minecraft.poison, Duration: 400

### [Vulcan](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/vulcan.json)
- Places obsidian at a high durability cost
- Found On: Nothing
- ID: `silentgear:vulcan`
- Type: `silentgear:block_placer`
- Max Level: 1
- Extra Info:
  - Places: minecraft:obsidian
  - Durability Cost: 20
  - Cooldown: 100

### [trait.silentgear.nc_radiation_protection](https://github.com/SilentChaos512/Silent-Gear/tree/1.16.x/src/generated/resources/data/silentgear/silentgear_traits/nc_radiation_protection.json)
- trait.silentgear.nc_radiation_protection.desc
- Found On: Nothing
- ID: `silentgear:nc_radiation_protection`
- Type: `silentgear:nbt_trait`
- Max Level: 5

