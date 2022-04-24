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

#### MenuActivatorData
| Field | Type | Description |
| --- | --- | --- |
| id | `string` | **Required** Usually, this is the in-game id of the object used as this Crafting Station. If your `menuActivator.type == 'event'`, then the `id` needs to be the id of the event on which this Crafting Station's crafting menu will be opened. Typically a custom event triggered by your mod. |
| name | `string` | The name appears on the Crafting Menu when this Crafting Station is used. If no name is given for activator Crafting Stations, the in-game name of the associated object will be used. |
| type | [MenuActivatorType](MenuActivator#menuactivatortype) | **Required** The type controls how the Crafting Station can be interacted with. |
| recipes | [RecipeData](Recipe#recipedata)[] | A list of [recipes](Recipe) that will appear (if known) when the menu is activated. |
| defaultFilter | [MenuActivatorFilter](MenuActivator#menuactivatorfilter) | *Default*: `"all"`. The filter controls which recipes will appear in the Crafting Menu. |
| defaultSort | [MenuActivatorSort](MenuActivator#menuactivatorsort) | *Default*: `"name"`. This controls how the recipe list in the Crafting Menu is sorted. |
| defaultShowCategories | `boolean` | *Default*: `true`. This controls whether by default the recipes will be grouped in categories or not. |


#### MenuActivatorType
| Value | Description |
| --- | --- |
| `activate` | These Stations are objects in the game world, and their Crafting Menu is opened when they are activated. |
| `equip` | These Stations are used by equipping them. Suitable for carriable Crafting Stations. |
| `event` | These Stations are used when a certain event is triggered. Typically used with custom events triggered by your mod. |


#### MenuActivatorFilter
| Value | Description |
| --- | --- |
| `all` | This filter will make all the recipes that can possibly be crafted on this Crafting Station appear in the Crafting Menu. |
| `canCraft` | This filter will make only the recipes that the player can currently craft appear in the Crafting Menu. |
| `materials` | This filter will make only the recipes that the player has enough materials for, and has the required tools, appear in the Crafting Menu. |
| `skill` | This filter will make only the recipes that the player's skills allow crafting appear in the Crafting Menu. |


#### MenuActivatorSort
| Value | Description |
| --- | --- |
| `name` | This will sort the recipe list in the Crafting Menu by name of the craftable item alphabetically. |
| `skill` | This will sort the recipe list in the Crafting Menu by the average skill level required to craft the recipe (ascending). |
| `canCraft` | This will sort the recipe list in the Crafting Menu by putting the recipes the player can craft at the top. |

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