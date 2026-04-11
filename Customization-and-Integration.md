By default, this mod supports vanilla foods, Pam's HarvestCraft, Farmer's Delight, Simple Farming, Create, PneumaticCraft, MineColonies, Simply Tea, Tinkers Construct, Alex's Mobs, Inspirations, Quark, AquaCulture 2, Vanilla Cookbook, Environmental, Atmospheric, and Upgrade Aquatic with the 5 basic nutrients: Protein, Vegetables, Fruit, Carbs and Sugar. This mod list is likely to grow over time. It is **very** easy to add support for new mods.

### Changing and Adding Nutrients
Nutrients are defined by item tags which can be customized with Data Packs.
Items tagged with forge:nutrient/*nutrientname* will get the nutrient defined by *nutrientname*.
In this way you can easily use data packs within your modpack or mod to add nutrients to foods and even create
new nutrients.

Alternatively, you can use the config file to simply add item ids (i.e."modname:itemname")
and tags (i.e. "#forge:tag") to the predefined nutrients.

**Keep in mind that only raw ingredients need be tagged.** Nutritional Balance will traverse through crafting
ingredients to discover a food's nutrients.

Use command `/nutritionalbalance get_unassigned_foods` for a list of food items that do not have nutrients assigned.

### Adding New Nutrient Categories

To add new nutrients, simply add a tag to any food with the name of your new nutrient.
For instance, if you want to add a Dairy nutrient, create a dairy.json file in your datapack at 
data/forge/tags/items/nutrients/dairy.json. Your foods will then have the tag forge:nutrients/dairy.
You will then need to add localization text for "nutritionalbalance.nutrient.dairy".

#### A note about Data Packs

To learn more about data packs, see the [Data Packs](https://minecraft.gamepedia.com/Data_Pack) page on the official Minecraft Wiki.

Normally, data packs can only be applied to individual worlds. But, there are several mods, such as
[Universal Data Pack](https://www.curseforge.com/minecraft/mc-mods/universal-data-pack), 
[Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader) or
[Global Data & Resource Packs](https://www.curseforge.com/minecraft/mc-mods/drp-global-datapack)
which allow data packs to be applied to entire Minecraft instances.

### Adjusting Levels

All levels can be adjusted in the server config file (see note below about server config files).
You can change the target, upper and lower limits, initial value, increment rate, decay rate,
and which nutrients are "non-essential" and which are "always good".
The config file is well documented, and it should be pretty easy to figure out how to get the balance that you want.

### Buffs and Debuffs

There are 6 different possible buffs/debuffs that can be applied to the player: max health, knockback resistance, attack damage, mining speed (attack speed), movement speed and knockback. You can set the value for each of these attributes for each of the 3 nutritional statuses: nourished, malnourished and engorged. By default, only a few of these are actually used, and the others are set to 0. You can change these all in the server config file (see note below about server config files).

You can run the `/reload` command in-game to apply new settings. If the player already has an effect applied, you will need to run `/nutritionalbalance reset_player_effects` for the new settings to apply to the player.

For testing, you can set player nutrients using `/nutritionalbalance set_nutrient <nutrient> <value>`. This command is only available if cheats are enabled or to players with server op permissions.

### A note about config files

Beginning with Minecraft 1.16 up until Minecraft 1.20.*, server side configs were stored inside the world file in a folder called serverConfig.
You will not find this config file until you create a world.
If you want your config changes to apply to all worlds in a pack, you need to copy it from the
world/serverConfig folder to the defaultconfigs folder at the Minecraft instance root. It will then apply to any new words created after that point. For any preexisting worlds, you'll need to update configs in the world/serverConfig folder.
From 1.21.* on, server configs have returned to the root config folder, and the serverConfig folder within the world is now just use to override pack server configs for a world.
