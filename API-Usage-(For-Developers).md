# RecipeUtil API Usage Guide

This guide will help you understand how to use the `RecipeUtil` class for creating and managing custom recipes in your Minecraft plugin. The `RecipeUtil` class allows for easy addition, removal, and retrieval of recipes, along with handling their ingredients and crafting results.

## 1. Overview of the `RecipeUtil` Class

The `RecipeUtil` class contains methods to manage recipes, including adding, removing, and retrieving them. Each recipe can have a name, a set of ingredients, a result item, and additional metadata like tags.

### Key Components:

- **Recipe Management**: Add, remove, and retrieve recipes.
- **Ingredient Handling**: Define and manage the ingredients needed for crafting.
- **Recipe Types**: Support for both shaped and shapeless recipes.
- **NBT Support**: Set custom tags on items using NBT (Named Binary Tag).

## 2. Adding a Recipe

### Step 1: Create an Instance of `RecipeUtil`

Before you can add a recipe, you need to create an instance of the `RecipeUtil` class.

```java
RecipeUtil recipeUtil = new RecipeUtil();
tttttttt