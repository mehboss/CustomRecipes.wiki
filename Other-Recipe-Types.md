> For `SHAPED` or `SHAPELESS` keep `Converter` set to `none` and utilize the `Shapeless` option.
# Creating Other Recipe Types
All recipes are located in 'plugins/CustomRecipes/recipes'.<br>
To create your own, simply copy any of the template ones, and change their values.<br>
Down below you can find information regarding each config entry.

*It does not matter what slot(s) you place your ingredient abbreviation(s) in.*<br>
*What matters are the amounts of ingredients per recipe type.*<br>

## Supported Recipe Types
`FURNACE` `BLASTFURNACE` `SMOKER` `CAMPFIRE` `STONECUTTER` `ANVIL` `GRINDSTONE` `BREWING`

## Cooking Recipe Structure (Furnace)
```yaml
WheatSand:
  Enabled: true
  Exact-Choice: true
  Auto-Discover-Recipe: true
  Book-Category: 'MISC'
  Item: SAND
  Amount: 1
  Identifier: WHEATSAND
  Converter: FURNACE
  Cooktime: 20 # In ticks - 20 ticks per second
  Experience: 1 # In points, not levels
  ItemCrafting:
  - WXX
  - XXX
  - XXX
  Ingredients:
    W:
      Name: none
      Material: WHEAT_SEEDS
      Identifier: none
      Amount: 1
  Item-Flags: []
  Attribute: []
  Disabled-Worlds: []
  Custom-Tags: []
```
## Anvil Recipe Structure
```yaml
AnvilRecipe:
  Enabled: true
  Exact-Choice: true
  Auto-Discover-Recipe: true
  Book-Category: 'MISC'
  Item: DIAMOND_SWORD
  Amount: 1
  Identifier: ANVILRECIPE
  Converter: ANVIL
  Repair-Cost: 1 # repair costs of anvil
  ItemCrafting:
  - FSX
  - XXX
  - XXX
  Ingredients:
    F:
      Name: none
      Material: EMERALD
      Identifier: none
      Amount: 1
    F:
      Name: none
      Material: IRON_INGOT
      Identifier: none
      Amount: 1
  Item-Flags: []
  Attribute: []
  Disabled-Worlds: []
  Custom-Tags: []
```
## Stonecutter Recipe Structure
```yaml
StoneCutter:
  Enabled: true
  Shapeless: false
  Converter: STONECUTTER
  Group: 'scutter' # define a group to show other recipe outputs
  Item: IRON_INGOT
  Amount: 1
  Identifier: StoneCutterRecipe
  Permission: crecipe.recipe.stonecutter
  Auto-Discover-Recipe: true
  Book-Category: MISC
  ItemCrafting:
  - XXX
  - XDX
  - XXX
  Ingredients:
    D:
      Material: PAPER
      Identifier: none
      Amount: 1
  Custom-Tags: []
  Item-Flags: []
  Attribute: []
  Custom-Model-Data: none
  Disabled-Worlds: []
```
## Grindstone Recipe Structure
```yaml
Grindstone:
  Enabled: true
  Shapeless: false
  Converter: GRINDSTONE
  Experience: 1.0 # in points
  Item: CURSED_PICKAXE
  Amount: 1
  Identifier: CursedPickRepair
  Permission: crecipe.recipe.cprepair
  ItemCrafting:
  - XXX
  - PDX
  - XXX
  Ingredients:
    P:
      Material: DIAMOND_PICKAXE
      Identifier: CURSED_PICKAXE
      Amount: 1
    D:
      Material: DIAMOND
      Identifier: none
      Amount: 2
  Disabled-Worlds: []
```