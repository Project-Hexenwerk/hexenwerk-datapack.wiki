Spellpacks allow anyone with basic datapacking experience to add their own spells to hexenwerk without editing the datapack itself  <br>
They can be installed with ease, just like every other datapack and should be compitable with other spellpacks 99% of the time <br>
**IMPORTANT: Long lasting spell events (like used in Terrae Motus and Circulum Sanitatem) currently aren't supported in spellpacks**

# Installing Spellpacks
To install a Spellpack just drag it into the datapacks folder of your world, just like you would do with any other datapack. After you did that you just need to reload that world via `/reload` and everything should be setup and ready to use!

# Creating Spellpacks
Spellpacks basically allow you to inject code into specific places of Hexenenwerk without needing to actually edit anything of the original files and interferring with other Spellpacks, here is how you do it!

## Adding Spellbook Items
Spellbooks are the most important part of your Spellpack since they hold most of the information about your spell!
For your Spells to be easily obtainable we reccomend putting them into a loot table or a function granting them to the player. The list below only shows nbt tags added by the datapack and does not account ones already present in vanilla like `CustomModelData`(`1725` for empty spells), `display.Name` (`{\"translate\":\"item.hexenwerk.spellbook\",\"color\":\"#62DEDE\",\"italic\":false}'`) and `display.Lore` (`['{\"text\":\"<spell name>\",\"color\":\"<spell color>\",\"italic\":false}']`) <br>

This is all the information stored in Spellbooks:<br>
`hexenwerk-spellbook`: Required to be `1b` for the datapack to recognize the book as Spellbook Item (boolean) <br>
`hexenwerk-contained_spell`: Stores the ID of the spell (int) <br>
`hexenwerk-mana_cost`: How much mana the casting the spell cost (int) <br>
`hexenwerk-chat_display`: How the spell is displayed in chat (when cast or when switching spell slots) (json text component) <br>
`hexenwerk-lore_display`: How the spell is displayed in the lore of Wands it is applied to, reccomended to be started with `\u2022 ` (json text component) <br>
`hexenwerk-spell_display`: How the spell is displayed on your screen when selected in a wand (Unicode Character, displayed with color `#FF0000` in a json text component) <br>

## Adding Display Textures
Display textures are used to display the spell on your screen and are saved as a custom unicode character (we'd advise you to use a custom font for that) which then are saved in the Spellbooks nbt data as you can see above. An example of an display texture can be found [here](https://github.com/Hexenwerk-Studios/hexenwerk-recources/blob/main/assets/minecraft/textures/item/gui/spell_display/ardo.png) in the official hexenwerk recourcepack

