Some versions (all alpha versions and higher versions containing '+d' on the end of the version id) you download may contain features which either aren't completely implemented or are helpful when developing datapacks. These features are so called "Dev Features" which, of course, help me speeding up the development process but can also be used to just play around or find bugs quicker! However, note that these features themselves might contain bugs which i might not end up fixing simply it would take too much effort, just for something barely anyone would use, as long as it doesn't affect the overall functionallity of the features.

### `hexenwerk.ignore_mana_cost`
Granting yourself this tag using `/tag @s add hexenwerk.ignore_mana_cost` will stop you from consuming mana when using spells, essentially granting you infinite mana

### `hexenwerk.announce_spell_uses`
Granting yourself this tag using `/tag @s add hexenwerk.announce_spell_uses` will announce spells being cast in chat using this format: `<Player Name> Spell!` <br> (This might be enabled for all players by default in future updates)

### `hexenwerk.ignore_default_mana_max`
Granting yourself this tag using `/tag @s add hexenwerk.ignore_default_mana_max` will allow you to set your own maximum amount of mana to whatever value you want, ignoring the one set in the config file using `/scoreboard players set @s hexenwerk.mana_max <value>`

### Amogius Spell
This spell instantly regnerates 10 [Mana](https://github.com/Flynecraft/Hexenwerk-Datapack/wiki/Mana) when used and can be cheated in just like any other Spell

### Developer's Stone
This item can be cheated in using `/loot give @s loot hexenwerk:items/dev_stone` and allows you to toggle between `Debug`, `Dev` and `Disabled` mode by simply `rightclicking`

### Dev Mode
Activated by using Developer's Stone allows you to increase (`F`) or decrase (`F + Shift`) the ID of the first Spell on your Wand by 1. Please note that this will only update the stored Spell-ID and none of the other information stored in the Wand which ~might~ WILL cause the spell name to display wrongly in various places and also WILL NOT change the amount of Mana that is used to cast the Spell, since these values are stored in different parts of the Wand's NBT data, which I can not manipulate that easily. 

### Debug Mode
Activated by using Developer's Stone, replaces the Mana Bar with some additional information about your current and maximum amount of mana, ID of your currently selected Spell and selected Wand slot

### Pages Relevant This One
* [Mana](https://github.com/Flynecraft/Hexenwerk-Datapack/wiki/Mana)
* [Wand](https://github.com/Flynecraft/Hexenwerk-Datapack/wiki/Items/Wand)
* [Spells/Spell IDs](https://github.com/Flynecraft/Hexenwerk-Datapack/wiki/Spells/list-of-all-spells)