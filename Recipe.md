The recipe object holds information about what object a recipe will craft, what materials are required, and how it will be displayed in the menu. While there are a large number of options here, a simple recipe may simply consist of an id, description and list of materials. 

## Recipe
### Recipe:new([RecipeData](Recipe#recipeData)): Recipe
Constructs a new Recipe that can be added to an existing MenuActivator.
#### Example
```lua
CraftingFramework.Recipe:new{
    id = "misc_toy_car",
    description = "A toy car made of a plastic body and four wheels,
    materials = {
        { material = "wood", count = 1 },
        { material = "misc_wheel_01", count = 4 },
    },
    category = "Toys",
},
```

#### RecipeData
| Key | Type | Description |
| :--| :--- | :---------- |
| id | string | **Required** The id of the object crafted by this recipe. |
| materials | [MaterialRequirements](Recipe#material-requirements) | **Required.** A table with the materials required by this recipe. |
| description | string | The description of the recipe. Used in various UIs. |
| category | string | *Default*: `"Other"`. This is the category in which the recipe will appear in the crafting menu. |
| name | string | The name of the recipe displayed in the menu. If not set, it will use the name of the crafted object. |
| placedObject | string | If the object being placed is different from the object that is picked up by the player, use `id` for the held object id and `placedObject` for the id of the object that is placed in the world. |
| knownByDefault | boolean | *Default*: `true`. Controls whether the player knows this recipe from the game start. |
| resultAmount | number | The amount of the item to be crafted. |
| customRequirements | [CustomRequirements](Recipe#custom-requirements)| A table with the custom requirements that need to be met in order to craft the associated item. |
| skillRequirements | [SkillRequirements](Recipe#skill-requirements)| A table with the skill requirements needed to craft the associated item. |
| toolRequirements | [ToolRequirements](Recipe#tool-requirements)| A table with the tool requirements needed to craft the associated item. |
| mesh | string | This is the mesh override for the preview pane in the crafting menu. If no mesh is present, the 3D model of the associated item will be used. |
| rotationAxis | boolean | *Default* `z` Determines about which axis the preview mesh will rotate around. Adding a `-` prefix will flip the mesh 180 degrees. Valid values: "x", "y", "z", "-x", "-y", "-z". |
| previewScale | number | *Default* `1` Determines the scale of the preview mesh. |
| uncarryable | boolean | Treats the crafted item as uncarryable even if the object type otherwise would be carryable. This will make the object be crafted immediately into the world and remove the Pick Up button from the menu. Not required if the crafted object is already uncarryable, such as a static or activator. |
| additionalMenuOptions | [AdditionalMenuOptions](Recipe#additional-menu-options) | A list of additional menu options that will be displayed in the crafting menu. |
| soundId | string | Provide a sound ID (for a sound registered in the CS) that will be played when the object is crafted. |
| soundPath | string | Provide a custom sound path that will be played when an object is crafted. |
| soundType | string | Determines the crafting sound used, using sounds from the framework or added by interop. These include: "fabric", "wood", "leather", "rope", "straw", "metal" and "carve". |
| materialRecovery | number | The percentage of materials used to craft the item that will be recovered. Overrides the default amount set in the Crafting Framework MCM. |
| maxSteepness | number | The max angle a crafted object will be oriented to while repositioning. |
| recoverEquipmentMaterials | boolean | When set to true, and the crafted object is an armor or weapon item, equipping it when it has 0 condition will destroy it and salvage its materials. |
| destroyCallback | function | Custom function called after a crafted object has been destroyed. |
| placeCallback | function | Custom function called after a crafted object has been placed. |
| craftCallback | function | Custom function called after a crafted object has been crafted. |

#### Material Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| material | `string` | **Required.** The id of either a [[Material]] or an object id. Using an object id will automatically register a [[Material]] where the object itself is the only valid item.]. |
| count | `number` | *Default*: `1`. The required amount of the material. |

#### Custom Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| getLabel | function | **Required.** This method should return the text that needs to be displayed for this `customRequirement` in the Crafting Menu. |
| description | string | The description for the requirement. |
| check | function | **Required.** This method will be called on this `customRequirement` object when performing checks whether an item can be crafted. The function should return `false` if the conditions aren't met, and also a reason (string), why the item can't be crafted. |
| showInMenu | boolean | *Default*: `true`. This property controls if this `customRequirement` will be shown in the Crafting Menu. |

#### Skill Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| skill | string | **Required.** The name of the skill of this `skillRequirement`. If vanilla skill, it needs to be a camelCased name of the skill. Supports skills added with the Skills Module. |
| requirement | number | **Required.** The needed skill value to pass this `skillRequirement`'s skill check. |
| maxProgress | number | *Default*: `30`. The maximal amount of experience the player can get, when crafting an item that has this `skillRequirement`. |

#### Tool Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| tool | string | **Required.** The id of the required tool. This is the id used as the tool's unique identifer within Crafting Framework. It shouldn't be confused with item ids defined in the Construction Set. |
| equipped | boolean | When `true`, the player needs to have the tool equipped to be considered valid. |
| count | number | How many instances of the tool need to be in the player's inventory. |
| conditionPerUse | number | Tool's condition will be reduced by this value per use. |

#### Additional Menu Options
| Field | Type | Description |
| ----- | ---- | ----------- |
| text | string | **Required** The label on the button. |
| callback | function | **Required** The function to call when this button is clicked. |
| showRequirements | function | If set, the button will only be visible if this function returns true. |
| enableRequirements | function | function that, if provided, determines whether the button will be call the callback when clicked, or be disabled + greyed out. |
| tooltip | [Tooltip](Recipe#tooltip) | table with header and text that will display as a tooltip when the button is hovered over. |
| tooltipDisabled | [Tooltip](Recipe#tooltip) | tooltip for when a button has been disabled. |

#### Tooltip
| Field | Type | Description |
| ----- | ---- | ----------- |
| header | string | The header at the top of the tooltip |
| text | string | The text in the body of the tooltip |

### Recipe.getRecipe(recipeId): [[Recipe]]
Gets a Recipe object from a recipe id. 

#### Example
```lua
local recipeId = "misc_crafted_item_01"
local recipe = CraftingFramework.Recipe.getRecipe(recipeId)
```

### Recipe:learn()
Adds a recipe to the `knownRecipes` list for the player, allowing it to appear in crafting menus.

*Note: Recipes are known by default unless the `knownByDefault` flag is set to false in the [RecipeData](Recipe#recipeData) when creating a recipe. 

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

```lua
local CraftingFramework = include("CraftingFramework")
if not CraftingFramework then return end

--A recipe for a toy car that would get added to the player's inventory. Requires one "misc_toy_body" and 4 "misc_wheel" items to craft
local recipes = {
    {
        id = "misc_toy_car",
        description = "A toy car made of a plastic body and four wheels,
        materials = {
            { material = "wood", count = 1 },
            { material = "misc_wheel_01", count = 4 },
        },
        category = "Toys",
    },
    {
        id = "portable_chair_misc",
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

--Getting an existing recipe and learning it (when `knownByDefault` is false)
local recipe = CraftingFramework.Recipe.getRecipe(recipe_id)
recipe:learn()
}
```
