# FEATURES​
## NO LIMITS
Create any recipe to make any item you desire. Anything that is in-game can be done using CR!

## SEPARATE RECIPE FILES
All recipes are stored in their own file found in a 'recipes' folder. This makes for the best organization and makes it easier when working with tons of recipes.

## PER-WORLD RECIPES
You have the ability to disable your recipes in specific worlds while leaving them enabled for others allowing for per-world recipes. You can configure the resulting action within the blacklisted.yml file under the "recipe-disabled-message:" section.

## DISABLE CRAFTING RECIPES
Disable any vanilla recipe completely or override the recipe so you can change how it is traditionally crafted! Toggle a chat/action bar message to the player if the recipe has been disabled! Refer to the blacklisted.yml for help!

Blacklisting a recipe listens for the result while crafting, triggering any response or messages to the player, while overriding a recipe completely removes the recipe key from the server which allows you to "change" how a vanilla recipe is crafted.

## RECIPE PERMISSIONS
Require a user to have specified permission in order to see or craft the custom recipe. Option to send a customized chat/action bar message along with it.

## PLACEHOLDER SUPPORT
Ability to use placeholders in the lore of your custom items via placeholderAPI. There are also custom plugin-sided placeholders found below. If you have any suggestions for more please let me know.

Requires PlaceholderAPI to be installed on your server.

Other placeholders are found [here.](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders)
Current placeholders:
(recipeName is replaced with the name of your recipe (likely the file name))
(slot is replaced with the slot (1-9) in the crafting table)

```yaml
Returns the material of the ingredient in the specified slot:
- %customrecipes_recipeName_ingredient_slot%
Returns the name of the ingredient in the specified slot:
- %customrecipes_recipeName_ingredient_name_slot%
Returns the required amount of the ingredient in the specified slot:
- %customrecipes_recipeName_ingredient_amount_slot%
Returns the identifier of the ingredient in the specified slot:
- %customrecipes_recipeName_ingredient_identifier_slot%
```

## NBT SUPPORT
Ability to detect custom recipe item names, if it was renamed using an anvil, specific lores, specific material types, specific color codes, and if it has a specific custom identifier.

For versions 1.14+ there is added support for CustomModelData used for texture packs and such. Set a specific custom model data to change the look of a vanilla item while using texture packs!

You have the option to ignore meta-data - 'Ignore-Data' in the config.

You have the option to choose whether buckets get consumed or emptied. Added the string 'Consume-Bucket: false' to empty buckets instead of consuming them.

You have the option to add effects to your weapons, such as poison, which will apply the poison affect to your enemy.

You can add item [attributes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) to your recipes (v1.12+). Item attributes let you change specific attributes on items such as attack damage, knockback, etc.
Code (Text):
    Attribute:
     - ATTRIBUTE:AMOUNT:EQUIPMENTSLOT
Adds a given amount of a specified attribute to the custom item.
 

## ITEM FLAGS
Ability to add item flags to your custom items. You can hide attributes and more by utilizing this feature. You can also choose whether or not this recipe can be placed down (Placeable: false). All of the item flags can be found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html).

## INGREDIENT AMOUNTS
Ability to set and require ingredient amounts. I have implemented checks that detect whether or not the amounts of your ingredients match what is set in your recipe. Works for both shift and non-shift clicks.

## SHAPED OR SHAPELESS RECIPES
Ability to create shapeless recipes (any order in the crafting table) OR shaped recipes (must have specific materials in specific slots of the crafting table)

## CRATE SUPPORT
Implement your custom recipes into crates! Utilize the give recipe command in your crates plugin to use these custom recipes as a reward for landing on it.

## EXTREMELY CONFIGURABLE
You have the ability to configure pretty much everything with the plugin. You can configure the messages, the permissions, the recipe name, lore, enchantments, effects, etc!

## TAB COMPLETION
Integrated tab completion for every aspect of the plugin. This ensures ease of use while typing commands and giving recipes.

## RECIPE BOOKLET
Added GUI that shows all active recipes that the player has permission to craft. Once a recipe is clicked on, it will then display how to craft the recipe. This makes it easier for players to remember how to craft your custom items.

## CONVENIENT
Integrated reload command, give recipe command, and a fully integrated GUI that is in the works. This plugin supports paper spigot and regular spigot from versions ranging from 1.8.x to the latest version. In addition, this plugin should be completely bug-free and efficient.

## COMING SOON
Integrated GUI to add, edit, or remove custom recipes quick and smoothly.
Easily edit nbt data on items in-game [/edititem (lore,name,enchants,etc)]
Rankup plugin support to add custom item requirements

## PERMISSIONS
aliases: crecipes, customrecipe, customrecipes, customr, cr​
```yaml
crecipe.help
/crecipe - Displays the help page

crecipe.gui
/crecipe gui - Opens the GUI (NOT FINISHED)

crecipe.book
/crecipe book - Opens the recipe booklet

crecipe.reload
/crecipe reload - Reloads the recipes and configs

crecipe.give
/crecipe give <player> <recipename> - Gives a player a custom recipe.

crecipe.debug
/crecipe debug - Enables/disables debug mode

crecipe.list
/crecipe list - Lists all active custom recipes

crecipe.admin
/edititem - Help with managing item tags and data in-game
```

You also are defining your own permissions in the config to craft a custom recipe!​

## HOW TO USE​
1. Create a .yml file in the 'recipes' folder
2. Configure recipes into the file using the template
3. Arrange ingredients how you desire.
4. Add custom display names or other metadata
5. Type '/crecipe reload' or restart your server.
6. Craft your newly created recipe!