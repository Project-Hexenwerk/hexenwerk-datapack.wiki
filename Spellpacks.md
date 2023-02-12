Spellpacks allow anyone with basic datapacking experience to add their own spells to hexenwerk without editing the datapack itself  <br>
They can be installed with ease, just like every other datapack and should be compitable with other spellpacks 99% of the time <br>
**IMPORTANT: Long lasting spell events (like used in Terrae Motus and Circulum Sanitatem) currently aren't supported in spellpacks**

# Installing Spellpacks
To install a Spellpack just drag it into the datapacks folder of your world, just like you would do with any other datapack. After you did that you just need to reload that world via `/reload` and everything should be setup and ready to use!

# Creating Spellpacks
Spellpacks basically allow you to inject code into specific places of Hexenenwerk without needing to actually edit anything of the original files and interferring with other Spellpacks, here is how you do it!

## Adding Spellbook Items
Spellbooks that hold your custom Spells are the most important part of your Spellpack since they hold all of the information about your spell!
For your Spells to be easily obtainable we reccomend putting them into a loot table or a function granting them to the player. The list below only shows nbt tags added by the datapack and does not account ones already present in vanilla like `CustomModelData`(`1725` for empty spells), `display.Name` (`{\"translate\":\"item.hexenwerk.spellbook\",\"color\":\"#62DEDE\",\"italic\":false}'`) and `display.Lore` (`['{\"text\":\"<spell name>\",\"color\":\"<spell color>\",\"italic\":false}']`) <br>
This is all the information stored in Spellbooks:

to be continued