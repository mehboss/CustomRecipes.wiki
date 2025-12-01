# Creating New HavenBags Recipes
All recipes are located in `../plugins/CustomRecipes/recipes`.<br>
To create your own, simply copy any of the template ones, and change their values.<br>
Down below you can find information regarding each config entry.

These recipes are specifically for the plugin [**HavenBags**](https://www.spigotmc.org/resources/havenbags-shulker-like-player-bound-bags-1-17-1-21-1.110420/).<br>
*(Requires HavenBags v1.25.0 or newer in order to work)*

## Structure
```yaml
RecipeName: 
  Enabled: true
  Shapeless: false
  Identifier: 'havenbags-custom_boundbag1'
  Permission: 'crecipe.recipe.boundbag1'
  Item: PLAYER_HEAD
  Bag-Texture: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNGNiM2FjZGMxMWNhNzQ3YmY3MTBlNTlmNGM4ZTliM2Q5NDlmZGQzNjRjNjg2OTgzMWNhODc4ZjA3NjNkMTc4NyJ9fX0='
  Custom-Model-Data: 0
  Bag-Size: 27
  Can-Bind: true
  ItemCrafting:
   - 'LLL'
   - 'LDL'
   - 'LLL'
  Ingredients:
    D:
      Material: DIAMOND
      Identifier: none
      Amount: 1
      Name: 'Diamond Shrine'
    L:
      Material: 'LEATHER'
      Identifier: none
      Amount: 2
      Name: 'Rough Leather'
  Disabled-Worlds: []
```

## Config Values

### Recipe Header
`RecipeName:`<br>
This must be the same as the name of the recipe file, without `.yml`.<br>
(CaPs sensitive)

### Enabled
Whether or not this recipe is enabled.<br>
Boolean value. `true` / `false`

### Shapeless
Whether the recipe should be Shaped or Shapeless.<br>
Shaped: The recipe must be put exactly the way described in [**ItemCrafting**](https://github.com/mehboss/CustomRecipes/wiki/HavenBags-Recipes#itemcrafting).<br>
Shapeless: Items can be anywhere inside the crafting table, regardless of shape in [**ItemCrafting**](https://github.com/mehboss/CustomRecipes/wiki/HavenBags-Recipes#itemcrafting).<br>
Boolean value. `true` / `false`

### Identifier
Unique identification of the custom item.<br>
You MUST keep the identifier prefix "havenbags-" in order for CR to detect that it is a haven bag.<br>
String value. `'havenbags-SampleText'` 

### Permission
If defined, this permission is required in order to craft this recipe.<br>
String value. `'SampleText'` 

### Item
The material of the crafted item.<br>
You can find all accepted materials here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html<br>
*(Material names may be different in older versions of Minecraft.)*<br>
String value. `'SampleText'` 

### Bag-Texture
The texture of the crafted bag.<br>
You can find a plethera of heads to choose from on [Minecraft-Heads](https://minecraft-heads.com/custom-heads).<br>
Choose your head, and copy the "Value" down in the section "For Developers".<br>
If this is set empty or 'none', the recipe will take the texture from HavenBag's configuration.<br>
*(Only works when Item is set to PLAYER_HEAD)*<br>
String value. `'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvODI4ZDZkMGVhNDY0MjJiYTE0OTAyYzc0M2MwMjRjMGIyNGJlMDYyZTRlYmRlMzA2MzVmYTA3ZjVmNDIzYzA5NCJ9fX0='` 

### Custom-Model-Data
The CustomModelData value of the crafted bag.<br>
Used to specify a specific texture from a custom resourcepack.<br>
If set to 0 it will be ignored.<br>
*(Only works when Item is **NOT** set to PLAYER_HEAD)*<br>
Number value. `1234567` 

### Bag-Size
The size of the crafted bag.<br>
Used to specify how many rows of slots the bag should contain.<br>
*(Multiples of 9 - 9, 18, 27, 36, 54)*<br>
Number value. `9` 

### Can-Bind
Whether the crafted bag can bind.<br>
Used to specify if the bag can be used by everyone, or only the player it binds to.<br>
*(if set to false, everyone can use the bag)*<br>
Boolean value. `true` / `false`

### ItemCrafting
Shape of the recipe in any crafting table.<br>
If the recipe is marked [**Shapeless**](https://github.com/mehboss/CustomRecipes/wiki/HavenBags-Recipes#shapeless) the position of each ingredient is ignored.<br>
Entries into this are the letters defined in [**Ingredients**](https://github.com/mehboss/CustomRecipes/wiki/HavenBags-Recipes#ingredients).<br>
String List value.
```yaml
- 'LLL'
- 'LDL'
- 'LLL'
```
*NOTE: X is always used to define air/empty.*

### Ingredients
Ingredients used in the recipe.<br>
Section values.
```yaml
D: #Ingredient Identification
 Material: 'DIAMOND'
 Identifier: #Ingredient must have this identifier. Helpful for making custom items craft more custom items. Overrides name. (Can be left empty to ignore)
 Amount: 1
 Name: 'Diamond Shrine' #Ingredient must have this custom name. (Can be left empty to ignore)
L: #Ingredient Identification
 Material: 'LEATHER'
 Identifier: #Ingredient must have this identifier. Helpful for making custom items craft more custom items. Overrides name. (Can be left empty to ignore)
 Amount: 2
 Name: 'Rough Leather' #Ingredient must have this custom name. (Can be left empty to ignore)
```

### Disabled-Worlds
Worlds that this recipe can not be crafted in. Message configuration is found in the blacklisted.yml <br>
String List value.
```yml
Disabled-Worlds:
 - Worldname
 - Worldname_nether
 - Worldname_the_end
```

## Creating Bag Size Requirements
1. Define the item in the `Items` folder
2. Use that item in your recipe by setting the ingredient identifier

Or alternatively, you can set the ingredient identifier to `havenbags:size:material:customModelData:canBind:texture`

<img width="1436" height="497" alt="image" src="https://github.com/user-attachments/assets/ea91e4d8-72a2-4a5e-876e-0246f27d3cb9" />
<img width="1449" height="646" alt="image" src="https://github.com/user-attachments/assets/132b77c8-7f0b-454a-9a6a-72ed9163aeed" />

This creates a size 18 bag, which is crafted by using a size 9 bag.
