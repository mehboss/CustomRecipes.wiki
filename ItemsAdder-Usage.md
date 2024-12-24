# How to Use Custom Items with ItemsAdder

This guide explains how to use and configure custom items with the ItemsAdder plugin. 
Below is an example configuration for a custom item called **Cursed Axe**, along with key usage instructions.

## Example Configuration: Cursed Sword

```yaml
CursedAxe: 
  Enabled: true
  Shapeless: true
  Cooldown: -1
  Item: 'itemsadder:BEDROCK_AXE'
  Item-Damage: 'none'
  Amount: 1
  Placeable: true
  Ignore-Data: false
  Ignore-Model-Data: false
  Custom-Tagged: true
  Identifier: 'CURSED_AXE'
  Converter: none
  Permission: 'crecipe.recipe.cursedaxe'
  Name: '&cCursed Axe'
  Lore:
   - '&fThe Cursed Axe'
  Effects: []
  Hide-Enchants: true
  Enchantments:
   - 'DURABILITY:255'
  ItemCrafting:
   - 'XDX'
   - 'XBX'
   - 'XBX'
  Ingredients:
    D:
      Material: DIAMOND
      Identifier: itemsadder:curseddiamond
      Amount: 1
      Name: '&oDiamond Shrine'
    B:
      Material: OAK_PLANKS
      Identifier: itemsadder:cursedplanks
      Amount: 1
      Name: '&oWooden Board'
  Custom-Tags: []
  Item-Flags: []
  Attribute: []
  Custom-Model-Data: none
  Disabled-Worlds: []
```

To use custom items in the crafting result or ingredients, you must include the supported plugin name divided by a hyphen.
You may use them within the recipe result or ingredients identifier section.

```yaml
itemsadder:Custom_Item
```
Replace Custom_Item with the custom item's identifier (e.g., CURSED_SWORD in the example above).

Reminder: The identifier section overrides other fields within the ingredient and seeks out an ItemStack with predefined data.