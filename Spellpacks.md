Spellpacks allow anyone with basic datapacking experience to add their own spells to hexenwerk without editing the datapack itself  <br>
They can be installed with ease, just like every other datapack and should be compitable with other spellpacks 99% of the time <br>
**IMPORTANT: Long lasting spell events (like used in Terrae Motus and Circulum Sanitatem) currently aren't supported in spellpacks**

# Installing Spellpacks
To install a Spellpack just drag it into the datapacks folder of your world, just like you would do with any other datapack. After you did that you just need to reload that world via `/reload` and everything should be setup and ready to use!
Note that recourcepacks of different spellpacks might have to be merged with each other as well as with the original hexenwerk recourcepack.

# Creating Spellpacks
Spellpacks basically allow you to inject code into specific places of Hexenenwerk without needing to actually edit anything of the original files and interferring with other Spellpacks, here is how you do it!

## Adding Spellbook Items
Spellbooks are the most important part of your Spellpack since they hold most of the information about your spell and use vanilla minecraft books as base item!
For your Spells to be easily obtainable we reccomend putting them into a loot table or a function granting them to the player. The list below only shows nbt tags added by the datapack and does not account ones already present in vanilla like `CustomModelData`(`1725` for empty spells), `display.Name` (`{\"translate\":\"item.hexenwerk.spellbook\",\"color\":\"#62DEDE\",\"italic\":false}'`) and `display.Lore` (`['{\"text\":\"<spell name>\",\"color\":\"<spell color>\",\"italic\":false}']`) <br>

This is all the information stored in Spellbooks:<br>
`hexenwerk-spellbook`: Required to be `1b` for the datapack to recognize the book as Spellbook Item (boolean) <br>
`hexenwerk-contained_spell`: Stores the ID of the spell (<1000 for unranged spells and >1000 for ranged spells) (int) <br>
`hexenwerk-mana_cost`: How much mana the casting the spell cost (int) <br>
`hexenwerk-chat_display`: How the spell is displayed in chat (when cast or when switching spell slots) (json text component) <br>
`hexenwerk-lore_display`: How the spell is displayed in the lore of Wands it is applied to, reccomended to be started with `\u2022 ` (json text component) <br>
`hexenwerk-spell_display`: How the spell is displayed on your screen when selected in a wand (Unicode Character, displayed with color `#FF0000` in a json text component) <br>

## Adding Display Textures
Display textures are used to display the spell on your screen and are saved as a custom unicode character (we'd advise you to use a custom font for that) which then are saved in the Spellbooks nbt data as you can see above. An example of an display texture can be found [here](https://github.com/Hexenwerk-Studios/hexenwerk-recources/blob/main/assets/minecraft/textures/item/gui/spell_display/ardo.png) in the official hexenwerk recourcepack

## Adding Spellbook Textures
Spellbook textures work like any other custom minecraft textures you would add using custom model data, so there is not just to explain here, just define them like you would for any other item

## Adding Spell Functionality
Till now you mainly setup how spells will be displayed visually (as in chat, lore, on screen, when selected etc.) but now we're getting to actually adding functionality to them. The datapack currently allows you to add two types of spells via Spellpacks, ranged and unranged spells. Since you have already advanced to this section you probably already decided which type of spell you want to create and definded so in your spellbooks `hexenwerk-contained_spell` tag, if not you should probably do that!
<br> <br>
Before we start actually coding your new spell, here are all values that you can read from (changing these values is possible but not recommended) while executing your spell (stored in scoreboards). These scoreboards are already part of the original Hexenwerk datapack and you don't need to create them yourself: <br>
`hexenwerk.spell_slot`: The slot the caster, any player, currently has selected <br>
`hexenwerk.mana_cost`: The cost of the spell casted by any player, previously defined in the Spellbook's nbt data <br>
`hexenwerk.mana_max`: The maximum amount of mana any player can store <br>
`hexenwerk.mana_percentage`: The current amount of mana any player has left (in percent) <br>
`hexenwerk.selected_minecraft_slot`: The hotbar slot any player currently has selected <br>
`hexenwerk.selected_minecraft_slot_old`: The hotbar slot any player had selected one tick ago <br>
(Although i don't know why anyone would use any of those, it still might be interesting to know about 'em) <br> 
<br>
Now let's get to actually executing code for specfic spells! <br>
First you need to define some function tags in your datapack. Note that all of these need to be placed in a namespace called `hexenwerk_spellpack`! <br>
Once you created that folder as well as the ones needed for function tags, open the `functions` tag inside of the `tags` folder and create two new folders: `raycast` and `no raycast`.
### Raycast
All files in this folder will be needed for ranged spells!
Create 3 files: <br>
`block_impact_run.json` <br>
`entity_impact.json` <br>
`particles.json` <br>
In these files paste this:
```json
{
    "replace": false,
    "values":["path:to/file/location"] 
}
```
Make sure to replace `path:to/file/location` with paths redirecting to the correct function file(s) (files referenced here should not be placed in the `hexenwerk_spellpack` namespack but rather another unique one)! <br> <br>
**block_impact_run.json** <br>
The file referenced here will be run when any spell hits a block and you should ideally check which of your spells was actually landed here (you don't need to check for spells contained in Hexenwerk itself!). <br>
A function referenced here could look something like this and will be executed `at` the spell's landing position but `as` the caster:
```mcfunction
#block_impact_run
execute if score .current hexenwerk.spell_id matches 2001 run function path:to/function/that/will/be/executed/on/block/impact
```
<br>

**entity_impact.json** <br>
The file referenced here will be run when any spell hits an entityand you should ideally check which of your spells was actually landed here (you don't need to check for spells contained in Hexenwerk itself!). <br>
A function referenced here could look something like this and will be executed `at` the spell's landing position but `as` the caster:
```mcfunction
#entity_impact
execute if score .current hexenwerk.spell_id matches 2001 as @e[type=#hexenwerk:mob,dx=0.05,dy=0.05,dz=0.05,tag=!hexenwerk.spell.caster,limit=1,sort=nearest] at @s run function path:to/function/that/will/be/executed/on/entity/impact
```
<br>

**particles.json** <br>
The file referenced here will be run while the raycast is currently cast every 0.1 blocks and can for example be used to display particles fitting your spell!
The function referenced here could look something like this and will be executed `at` the raycasts current position and `as` the caster:
```mcfunction
#particles
execute if score #current hexenwerk.spell_id matches 2001 if predicate hexenwerk:percent/20 run particle flame^ ^ ^-0.1 0 0 0 0 5 force
```

### No Raycast
All files in this folder will be needed for unranged spells! <br>
You only need to create one file: <br>
`main.json` <br> <br>
Fill it the same way you would have done of any of the raycast files. <br>
The file referenced here will be run whenever any player uses a spell, as well as `as` and `at` that player and can be used to check which spell the player actually cast
```mcfunction
#no_raycast/main
execute if score @s hexenwerk.spell_id matches 201 at @s run function path:to/function/that/will/be/executed/on/use
```

### Impact/Use Functions
What the spells do when used or on impact were just linked by you in the function files and you can basically put whatever you want into them!

### Example Spellpack
An example Spellpack containing both a raned and an unraged spell can be found here: <br>
https://github.com/Hexenwerk-Studios/example-spellpack <br>
(Note that this is only the datapack and not an example for the recourcepack)

