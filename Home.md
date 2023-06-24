
 # HOW TO ADD A NEW RECIPE
NOTE: Asterisks mean that this section is optional. ***

> ### 1. Recipe Header
 Create a new recipe header

`ExampleRecipe:`

> ### 2. Enabled
Decide whether you want it enabled or not

`    Enabled: true`

> ### 3. Recipe Material
Define the material of the recipe result

`    Item: 'DIAMOND_PICKAXE'`

> ### 4. Ignore Data
Decide whether or not you want your recipe to ignore metadata (i.e lore, enchantments, displayname, etc). This can be useful if your result goal is a vanilla item: ***

`    Ignore-Data: false`

> ### 5. Custom Tagged
CustomRecipes tags its recipes with a special tag so that we know it was not renamed in an anvil, so you need to decide if you want this recipe to be tagged: ***

`    Custom-Tagged: true`

> ### 6. Item Damage
Specify whether or not your item has any item-damage. By item-damage, we are referring to special item IDs. This was proactively used in older versions and may not be needed any longer: ***

`    Item-Damage: 'none'`

> ### 7. Amount
How many should there be of this recipe when you have all of the required ingredients?

`    Amount: 1`

> ### 8. Durability
Specify the item durability (whether or not the item should have pre-existing damage when crafted) - 100 is no-damage: ***

`    Durability: '100'`

> ### 9. Shapeless
Define whether or not the recipe should be shaped or shapeless (any order in the crafting table/ set order in the table):

`    Shapeless: false`

> ### 10. Identifier
Define the custom 'key' for your recipe. This is used A. to tag your item if #5 is set to true and B. for back-end stuff on newer versions:

`    Identifier: 'CURSED_PICKAXE'`

> ### 11. Permission
Define whether or not you want there to be required permission to craft your recipe: ***

`    Permission: 'crecipe.recipe.cursedpick'`

> ### 12. Displayname
Give your recipe a displayname: ***

`    Name: '&4&lCursed Pick'`

> ### 13. Lore
Give your recipe a lore: *** Use brackets to remove --> Lore: []

`    Lore:`

`     - '&c&lThe Cursed Pickaxe'`

> ### 14. Effects
Give your recipe potion effects (for attacking): *** Use brackets to remove --> Effects: []

`    Effects:`

`     - 'POISON:20:2'`

> ### 15. Hide Enchants
Do you want any applied enchants to be visible on your recipe?

`    Hide-Enchants: true`

> ### 16. Enchantments
Do you want any enchants on your recipe? *** Use brackets to remove --> Enchantments: []

`    Enchantments:`

`     - 'DURABILITY:300'`

> ### 17. Crafting Map
Here you will define the shape of your recipe, using a different letter for each ingredient you intend to use:
Ingredients paired are found below. X refers to air.

`    ItemCrafting:`

`     - 'DDD' --> First row in the crafting table`

`     - 'XPX' --> Second row in the crafting table`

`     - 'XPX' --> Third row in the crafting table`

> ### 18. Ingredients
Refer back to #17 to create pairs for the letters you have used:

The displayname and identifier argument is optional, and it does support color codes.

`    Ingredients:`

`      D:`

`        Material: DIAMOND`

`        Identifier: none`

`        Amount: 1`

`        Name: 'Diamond Shrine'`

`      P:`

`        Material: OAK_PLANKS`

`        Identifier: none`

`        Amount: 1`

`        Name: 'Wooden Board'`

> ### 19. Attributes
Apply attributes to your recipe: *** Use brackets to remove --> Attribute: []

https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html 


`    Attribute:`

`     - ATTRIBUTE:AMOUNT:SLOT`

> ### 20. Custom Model Data
Define custom model data to your recipe. Only for versions 1.14+ ***

`    Custom-Model-Data: none`

> ### FINISHED LOOK:
`  CursedPick:`

`    Enabled: true`

`    Item: 'DIAMOND_PICKAXE'`

`    Ignore-Data: false`

`    Custom-Tagged: true`

`    Item-Damage: 'none'`

`    Amount: 1`

`    Durability: 100`

`    Shapeless: false`

`    Identifier: 'CURSED_PICKAXE'`

`    Permission: 'crecipe.recipe.cursedpick'`

`    Name: '&4&lCursed Pick'`

`    Lore:`

`     - '&c&lThe Cursed Pickaxe'`

`    Effects:`

`     - 'POISON:20:2'`

`    Hide-Enchants: true`

`    Enchantments:`

`     - 'DURABILITY:300'`

`    ItemCrafting:`

`     - 'EEE'`

`     - 'XIX'`

`     - 'XIX'`

`    Ingredients:`

`      D:`

`        Material: DIAMOND`

`        Identifier: none`

`        Amount: 1`

`        Name: 'Diamond Shrine'`

`      P:`

`        Material: OAK_PLANKS`

`        Identifier: none`

`        Amount: 1`

`        Name: 'Wooden Board'`

`    Attribute:`

`     - ATTRIBUTE:AMOUNT:SLOT`

`    Custom-Model-Data: none`


