# Introduction

Grades are one way of enhancing materials. Grades will apply a bonus multiplier on most, but not all stats. Only main parts can be upgraded, and an item can only be graded once. There is a small exploit for some items, but I won't give it away.

To check the grade on a part, look in the tooltip. If see "Grade: ..." below the "Main Part" label and list of traits, the part is already graded. If this does not appear until you press the Ctrl key, it is not graded.

**Possible grades:** E, D, C, B, A, S, SS, SSS

This is very much like the grade system in Silent's Gems, except the multipliers are a bit different. Grade C has no bonus (0%), D and E have negative values (-4%, -8%) and will reduce stats slightly. B and up are positive bonuses between 5% and 40%. _These values are from version 0.3.2. Not likely to change, but possible._

# How to Apply

Grades can be applied in two ways in survival (one better than the other), and one other way with cheats. One interesting quirk with grades is they are **not completely random**. It follows a normal distribution (bell curve). That means there is an average value that is most likely, and the chance goes down the further out the grade is. So, **both low and high grades are less common**. The average value and max grade vary by the method used.

## Part Analyzer

The part analyzer block is the best method for survival gameplay. When grading this way, the **average is B and any grade is possible** (E~SSS). It is relatively inexpensive and requires no energy to run. But it does have a small internal inventory; nothing some hoppers can't fix though.

### Analyzer Catalyst

New in 1.13.2, the part analyzer can now accept a "catalyst" item to improve grading. These increase the _mean grade_, so it improves the chance of higher grades and reduces the chance of lower grades.

There are two catalyst tiers. The items that can be used are controlled with item tags, so they can be overridden or added to. The tags are `data/silentgear/tags/items/analyzer_catalyst/tier1.json` and `data/silentgear/tags/items/analyzer_catalyst/tier2.json`. The default items are **glowstone dust** (tier 1) and **glittery dust** (tier 2).

## Random Grading

If you construct a gear item without grading one or more parts, they will be assigned random grades soon after entering your inventory. However, these **grades are often lower than what the part analyzer can produce**. The average is randomly select to be D, C, or B and the max possible grade is only S (E~S). The lower average grade increases the chance of getting E or D.

## Adding Grades Via Command (Cheats Enabled)

Whether your lost your stuff in an unfortunate accident or you are a map/modpack maker, you can spawn in graded items with the vanilla `give` command. In 1.13.2+, you can modify existing tools with the `/sgear_parts` command, which also allows the grade to be set.

### With `/give`

Something like this:

1.13+: `/give @p <item>{silentgear_grade: "<grade>"} [count]`  
1.12.2: `/give @p <item> <count> <meta> {silentgear_grade: "<grade>"}`

Where `<grade>` is replaced by the grade level (keep the quotes, not the brackets).  

Here's a more specific example:

1.13+: `/give @p minecraft:diamond{silentgear_grade: "SSS"} 64`  
1.12.2: `/give @p minecraft:diamond 64 0 {silentgear_grade: "SSS"}`

This gives a stack of SSS grade diamonds. This will of course "work" on any item, but it's only *useful* for main parts.

### With `/sgear_parts` (1.13.2+)

First hold the item you wish to modify _in your main hand_. This must be a "gear item" from Silent Gear.

**To add a part**, use `/sgear_parts add`:

`/sgear_parts add <partID> [grade]`

An example:

`/sgear_parts add silentgear:main/crimson_steel SSS`

...which adds a SSS-grade crimson steel main part to the tool. This does not replace existing parts, it simply adds a new one. _It does not matter if the number of main parts matches the usual recipe for the item, it can have more or less._

**To remove a part**, use `/sgear_parts remove`:

`/sgear_parts remove <partID or partIndex>`

...where part ID is a part ID (same as in `add`), or part index is the zero-based index of the part (0 = 1st part, 1 = 2nd, etc.) If you use the part ID, the first match is removed. If you need to remove multiple part of the same type, you will need to run the command that many times.
