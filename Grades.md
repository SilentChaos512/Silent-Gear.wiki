# Introduction

Grades are one way of enhancing materials. Grades will apply a bonus multiplier on most, but not all stats. Only main parts can be upgraded, and an item can only be graded once. There is a small exploit for some items, but I won't give it away.

To check the grade on a part, look in the tooltip. If see "Grade: ..." below the "Main Part" label and list of traits, the part is already graded. If this does not appear until you press the Ctrl key, it is not graded.

**Possible grades:** E, D, C, B, A, S, SS, SSS

This is very much like the grade system in Silent's Gems, except the multipliers are a bit different. Grade C has no bonus (0%), D and E have negative values (-4%, -8%) and will reduce stats slightly. B and up are positive bonuses between 5% and 40%. _These values are from version 0.3.2. Not likely to change, but possible._

# How to Apply

Grades can be applied in two ways in survival (one better than the other), and one other way with cheats. One interesting quirk with grades is they are **not completely random**. It follows a normal distribution (bell curve). That means there is an average value that is most likely, and the chance goes down the further out the grade is. So, **both low and high grades are less common**. The average value and max grade vary by the method used.

## Part Analyzer

The part analyzer block is the best method for survival gameplay. When grading this way, the **average is B and any grade is possible** (E~SSS). It is relatively inexpensive and requires no energy to run. But it does have a small internal inventory; nothing some hoppers can't fix though.

## Random Grading

If you construct a gear item without grading one or more parts, they will be assigned random grades soon after entering your inventory. However, these **grades are often lower than what the part analyzer can produce**. The average is randomly select to be D, C, or B and the max possible grade is only S (E~S). The lower average grade increases the chance of getting E or D.

## Adding Grades Via Command (Cheats Enabled)
Whether your lost your stuff in an unfortunate accident or you are a map/modpack maker, you can spawn in graded items with the vanilla `give` command. Something like this:

`/give @p <item> <count> <meta> {silentgear_grade: "<grade>"}` (no meta in 1.13+)

Where `<grade>` is replaced by the grade level (keep the quotes, not the brackets).  
Here's a more specific example:

`/give @p minecraft:diamond 64 0 {silentgear_grade: "SSS"}` (remove the 0 in 1.13+)

This gives a stack of SSS grade diamonds. This will of course "work" on any item, but it's only *useful* for main parts.