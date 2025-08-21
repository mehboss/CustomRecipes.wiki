# Creating Other Recipe Types
All recipes are located in 'plugins/CustomRecipes/recipes'.<br>
To create your own, simply copy any of the template ones, and change their values.<br>
Down below you can find information regarding each config entry.

## Supported Recipe Types
FURNACE, BLASTFURNACE, SMOKER, CAMPFIRE, STONECUTTER, ANVIL, BREWING

## Furnace Recipe Structure
```yaml
WheatSand:
  Enabled: false
  Exact-Choice: true
  Auto-Discover-Recipe: true
  Book-Category: 'MISC'
  Item: SAND
  Amount: 1
  Identifier: WHEATSAND
  Converter: FURNACE
  Cooktime: 20 # In ticks - 20 ticks per second
  Experience: 1
  ItemCrafting:
  - WXX
  - XXX
  - XXX
  Ingredients:
    W:
      Material: WHEAT_SEEDS
      Identifier: none
      Amount: 1
  Item-Flags: []
  Attribute: []
  Disabled-Worlds: []
  Custom-Tags: []
```