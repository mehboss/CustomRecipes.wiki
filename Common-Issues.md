# Could not find configuration section CursedPick in the recipe file: CursedPick.yml - (CaSeSeNsItIvE) - Skipping this recipe

This error usually happens when the plugin can not find a section "CursedPick:" within the yml file. There must be a section that matches the file in order for the recipe to work.

## Example
```yaml
CursedPick:
  Enabled: true # Whether or not this recipe is enabled
  Shapeless: false # Whether or not you want it to have specific order in crafting
  Item: 'DIAMOND_PICKAXE' # Item ID
  Item-Damage: 'none' # Used for when you need a specific type of item with a "19/00" or "13:4". leave to none if non exists.
  Amount: 1 # When you craft this item, this is the amount you will get from it.
  Placeable: true # If it is a block, you can choose to make it unplaceable.
  Ignore-Data: false # Whether or not metadata should be considered as a requirement for crafting
  Ignore-Model-Data: false # Whether or not you want model data to be considered even if ignore-data is set to true
  Custom-Tagged: true # Whether or not you want this item to be tagged with a custom item tag.
  Durability: '100' # 1-100. Remove section if not needed.
  Identifier: 'CURSED_PICKAXE' # Give your new recipe an identifier :).
```

As you can see, at the very top of the CursedPick.yml file, there is a section that matches the name of the YML file -- "CursedPick:"

# I tried to craft my recipe, but it isn't working. Please help!!

If you are encountering issues with your custom recipe, 9 times out of 10 console will let you know what happened. Whether it be a formatting issue, invalid enchantments, invalid material types, etc. If you still cannot figure out why it isn't working, please open up a new issue ticket for additional help.