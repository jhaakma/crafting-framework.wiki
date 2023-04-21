The recipe object holds information about what object a recipe will craft, what materials are required, and how it will be displayed in the menu. While there are a large number of options here, a simple recipe may simply consist of an id, description and list of materials. 

Recipes are highly configurable. See the [[RecipeData]] page for a full list of options. 

## Recipe
### Recipe:new(recipeData: [[RecipeData]]): [[Recipe]]
Constructs a new Recipe that can be added to an existing MenuActivator.
#### Example
```lua
CraftingFramework.Recipe:new{
    id = "recipe_toy_car_01",
    craftableId = "misc_toy_car",
    description = "A toy car made of a plastic body and four wheels,
    materials = {
        { material = "wood", count = 1 },
        { material = "misc_wheel_01", count = 4 },
    },
    category = "Toys",
},
```

### Recipe.getRecipe(recipeId: string): [[Recipe]]
Gets a Recipe object from a recipe id. 

#### Example
```lua
local recipeId = "misc_crafted_item_01"
local recipe = CraftingFramework.Recipe.getRecipe(recipeId)
```

### Recipe:learn()
Adds a recipe to the `knownRecipes` list for the player, allowing it to appear in crafting menus.

*Note: Recipes are known by default unless the `knownByDefault` flag is set to false in the [RecipeData] when creating a recipe. 

#### Example
```lua
local recipe = CraftingFramework.Recipe.getRecipe(recipe_id)
recipe:learn()
```

### Recipe:unlearn()
Removes a recipe from the `knownRecipes` list for the player, so it will no longer show up in crafting menus.

*Note: Recipes are known by default unless the `knownByDefault` flag is set to false in the [RecipeData](Recipe#recipeData) when creating a recipe. 

#### Example
```lua
local recipe = CraftingFramework.Recipe.getRecipe(recipe_id)
recipe:unlearn()
```

## Recipe Examples

A recipe for a toy car that would get added to the player's inventory. Requires one "misc_toy_body" and 4 "misc_wheel" items to craft:
```lua
local CraftingFramework = include("CraftingFramework")
if not CraftingFramework then return end
local recipes = {
    {
        id = "recipe_toy_car_01",
        craftableId = "misc_toy_car",
        description = "A toy car made of a plastic body and four wheels,
        materials = {
            { material = "wood", count = 1 },
            { material = "misc_wheel_01", count = 4 },
        },
        category = "Toys",
    },
    {
        id = "recipe_portable_chair_01",
        craftableId = "portable_chair_misc",
        placedObject = "portable_chair_activator",
        materials = {
            { material = "wood", count = 6 }
        }
        category = "Furniture"
    }
}

CraftingFramework.MenuActivator:new{
    id = "activator_id",
    type = "activate",
    recipes = recipes
}
```

Getting an existing recipe and learning it (when `knownByDefault` is false):
```lua
local recipe = CraftingFramework.Recipe.getRecipe(recipe_id)
recipe:learn()
```

Adding a recipe to an existing crafting menu from another mod:
```lua
local recipes = {
   --add standard crafting framework recipe configs here
}

local function registerAshfallRecipes(e)
    ---@type CraftingFramework.MenuActivator
    local bushcraftingActivator = e.menuActivator
    if bushcraftingActivator then
        for _, recipe in ipairs(recipes) do
          bushcraftingActivator:registerRecipe(recipe)
        end
    end
end
event.register("Ashfall:ActivateBushcrafting:Registered", registerAshfallRecipes)
```
