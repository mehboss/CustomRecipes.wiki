# Using NBT Data with the 'Custom-Tags' Section in ItemsAdder

This guide explains how to use the Custom-Tags section in ItemsAdder configuration to apply NBT data to custom items. Below are examples of how to use Custom-Tags to set various properties such as spawner IDs, attribute modifiers, and leather armor colors.

## Example: Set Mobs to an Empty Spawner

```yaml

Custom-Tags:
  - path:
    - SpawnerID
    value: Zombie
```
This configuration sets the SpawnerID to spawn a Zombie.

## Example: Add Attribute Modifier (Attack Damage)
```yaml
Custom-Tags:
  - path:
    - AttributeModifiers
    value:
    - Name: CustomAttackDamage
      AttributeName: generic.attackDamage
      Amount: 100.0
      Operation: 0
      Slot: mainhand
```
This configuration applies a custom attribute modifier that increases attack damage by 100.0 when the item is held in the main hand.

## Example: Set Leather Armor Color
```yaml
Custom-Tags:
  - path:
    - display
    - color
    value: 16711680
```
This configuration sets the leather armor color to red using the RGB value 16711680 (hex: #FF0000).

# Key Notes

### NBT Paths: The path field defines the specific NBT path for the property being set. Each segment of the path should be listed as an array item.

## Value Format: The value field specifies the value to assign at the specified NBT path. For nested structures, use arrays and key-value pairs as needed.

## Compatibility: Ensure that the NBT tags you use are compatible with the Minecraft version and the item or entity you are modifying.

## Example Usage in Recipes

To use a custom-tagged item as an ingredient in a recipe, ensure that the Identifier and Custom-Tags fields are included correctly:
```yaml
Ingredients:
  S:
    Material: itemsadder:Custom_Item
    Identifier: 'CUSTOM_ITEM_ID'
    Custom-Tags:
      - path:
        - AttributeModifiers
        value:
        - Name: CustomAttackDamage
          AttributeName: generic.attackDamage
          Amount: 100.0
          Operation: 0
          Slot: mainhand
```
This ensures that the ingredient in the recipe includes the specified NBT data.