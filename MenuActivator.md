The MenuActivator determines what your crafting menu will look like, what recipes it will have, and how/when it is opened. The menu can be opened by activating or equipping an item, or through a custom Lua event triggered in your mod.

## MenuActivator

### MenuActivator:new([MenuActivatorData](MenuActivator#MenuActivatorData)): [[MenuActivator]]

#### Example
```lua
    CraftingFramework.MenuActivator:new{
        id = "MyMod:CustomActivatorEvent",
        type = "event",
        name = "Crafting Menu",
        recipes = {
            {
                id = "misc_crafted_item_01",
                description = "A misc item crafted from my_activator_01",
                materials = {
                    { material = "wood", count = 1 }
                }
            }
        },
    }, 
```

### MenuActivator:registerRecipes([RecipeData](Recipe#recipedata)[])
Register a list of RecipeData and adds them to this menuActivator

#### Example
```lua
local menuActivator = CraftingFramework.MenuActivator:new(menuActivatorData)
local recipes ={
    {
        id = "misc_crafted_item_01",
        description = "A misc item crafted from my_activator_01",
        materials = {
            { material = "wood", count = 1 }
        }
    },
    {
        id = "misc_crafted_item_02",
        description = "A misc item crafted from my_activator_01",
        materials = {
            { material = "wood", count = 1 }
        }
    },
}
menuActivator:registerRecipes(recipes)
```

## More Examples

```lua
    local CraftingFramework = include("CraftingFramework")
    if not CraftingFramework then return end

    --A MenuActivator where the menu is opened by activating a tes3Activator `my_activator_01`
    CraftingFramework.MenuActivator:new{
        id = "my_activator_01",
        type = "activate",
        name = "Crafting Menu",
        recipes = {
            {
                id = "misc_crafted_item_01",
                description = "A misc item crafted from my_activator_01",
                materials = {
                    { material = "wood", count = 1 }
                }
            }
        },
    },


    --A MenuActivator where the menu is opened by equipping a misc item `my_misc_activator_01` from the player's inventory
    CraftingFramework.MenuActivator:new{
        id = "my_misc_activator_01",
        type = "equip",
        name = "Crafting Menu",
        recipes = {
            {
                id = "misc_crafted_item_01",
                description = "A misc item crafted from my_activator_01",
                materials = {
                    { material = "wood", count = 1 }
                }
            }
        },
    }, 


    --A MenuActivator where the menu is opened when a custom event is triggered. 
    CraftingFramework.MenuActivator:new{
        id = "MyMod:CustomActivatorEvent",
        type = "event",
        name = "Crafting Menu",
        recipes = {
            {
                id = "misc_crafted_item_01",
                description = "A misc item crafted from my_activator_01",
                materials = {
                    { material = "wood", count = 1 }
                }
            }
        },
    }, 
```