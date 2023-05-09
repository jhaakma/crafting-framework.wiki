| Key | Type | Description |
| :--| :--- | :---------- |
| `id` | string | **Required** A unique identifier for this recipe, so it can be retrieved later. |
| `craftableId` | string  | **Required** The id of the object crafted by this recipe. |
| `materials` | list<[MaterialRequirements](RecipeData#material-requirements)> | **Required.** A list of materials required by this recipe. |
| `description` | string | The description of the recipe. Used in various UIs. |
| `category` | string | *Default*: `"Other"`. This is the category in which the recipe will appear in the crafting menu. |
| `name` | string | The name of the recipe displayed in the menu. If not set, it will use the name of the crafted object. |
| `placedObject` | string | If the object being placed is different from the object that is picked up by the player, use `craftableId` for the held object id and `placedObject` for the id of the object that is placed in the world. If no object exists with the `placedObject` id, then a static object will be created using the name and mesh of the `craftableId` object. This allows a carryable item to have collision when placed. Incompatible with the `containerConfig` field. |
| `noResult` | boolean | *Defualt*: `false`. If `true`, no object or item will actually be crafted. Instead, use craftCallback to implement a custom result. |
| `persist` | boolean |  *Default*: `true`. If `false`, the recipe will not be saved to the global recipe list and can't be accessed with Recipe.getRecipe. |
| `previewMesh` | string | This is path (relative to Data Files/Meshes) to the mesh override for the preview pane in the crafting menu. If no mesh is present, the 3D model of the associated item will be used. |
| `previewImage` | string | The path to the image (relative to Data Files) that will be displayed in the preview pane in the crafting menu. Supercedes `previewMesh` and object mesh. Recommended size: 256x256. Example: `previewImage = "textures\\my_image.tga"` |
| `soundId` | string | Provide a sound ID (for a sound registered in the CS) that will be played when the object is crafted. |
| `soundPath` | string | Provide a custom sound path that will be played when an object is crafted. |
| `soundType` | string | Determines the crafting sound used, using sounds from the framework or added by the [[SoundType]] interop. Defaults include: "fabric", "wood", "leather", "rope", "straw", "metal" and "carve". |
| `resultAmount` | number | *Default*: `1`. The amount of the item to be crafted. |
| `scale` | number | *Default*: `1.0` The scale the placed reference will be set to. Only works when registered with a placedObject or a containerConfig. |
| `materialRecovery` | number | The percentage of materials used to craft the item that will be recovered. Overrides the default amount set in the Crafting Framework MCM. |
| `maxSteepness` | number | The max angle in degrees a crafted object will be oriented to while repositioning. If not set, this value is calculated according to the type of object and how top-heavy the mesh is. |
| `previewScale` | number | *Default* `1`. Determines the scale of the preview mesh. |
| `knownByDefault` | boolean | *Default*: `true`. Controls whether the player knows this recipe from the game start. |
| `rotationAxis` | boolean | *Default* `z`. Determines about which axis the preview mesh will rotate around. Adding a `-` prefix will flip the mesh 180 degrees. Valid values: "x", "y", "z", "-x", "-y", "-z". |
| `uncarryable` | boolean | *Default*: `false`. Treats the crafted item as uncarryable even if the object type otherwise would be carryable. This will make the object be crafted immediately into the world and remove the Pick Up button from the menu. Not required if the crafted object is already uncarryable, such as a static or activator. |
| `recoverEquipmentMaterials` | boolean | *Default*: `false`. When set to true, and the crafted object is an armor or weapon item, equipping it when it has 0 condition will destroy it and salvage its materials. |
| `craftedOnly`| boolean | *Default:* `true`. If set to false, the menu and tooltips set up in this recipe will apply to all instances of this object, even if they weren't crafted. |
| `containerConfig` | [ContainerConfig](RecipeData#container-config) | If provided, crafted item will be registered as a [[CarryableContainer]] with the given configs. Incompatible with the `placedObject` field. |
| `customRequirements` | list<[CustomRequirements](RecipeData#custom-requirements)> | A list of custom requirements that need to be met in order to craft the associated item. |
| `skillRequirements` | list<[SkillRequirements](RecipeData#skill-requirements)> | A list of skill requirements needed to craft the associated item. |
| `toolRequirements` | list<[ToolRequirements](RecipeData#tool-requirements)> | A list of tool requirements needed to craft the associated item. |
| `additionalMenuOptions` | list<[AdditionalMenuOptions](RecipeData#additional-menu-options)> | A list of additional menu options that will be displayed in the crafting menu. |
| `destroyCallback` | function(self, { reference }) | Called when the object is destroyed |
| `placeCallback` | function(self, { reference }) | Called when the object is placed |
| `positionCallback` | function(self, { reference }) | Called when the object is positioned |
| `craftCallback` | function(self, { reference, item, materialsUsed }) | Called when the object is crafted |
| `quickActivateCallback` | function(self, { reference }) | Called when the object is shift-activated |
| `successMessageCallback` | function(self, {reference, item, materialsUsed, resultAmount }) | A function that returns a string to be displayed when the craftable is crafted. If not set, the default message will be used. |
| `additionalUI` | function(indicator, parentElement) | A function that adds additional UI elements to the tooltip |


## Material Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| `material` | string | **Required.** The id of either a [[Material]] or an object id. Using an object id will automatically register a [[Material]] where the object itself is the only valid item.]. |
| `count` | number | *Default*: `1`. The required amount of the material. |

## Custom Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| `getLabel` | function | This method should return the text that needs to be displayed for this `customRequirement` in the Crafting Menu. Required if showInMenu is not set to false. |
| `description` | string | The description for the requirement. |
| `check` | function | **Required.** This method will be called on this `customRequirement` object when performing checks whether an item can be crafted. The function should return `false` if the conditions aren't met, and also a reason (string), why the item can't be crafted. |
| `showInMenu` | boolean | *Default*: `true`. This property controls if this `customRequirement` will be shown in the Crafting Menu. |

## Skill Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| skill | string | **Required.** The name of the skill of this `skillRequirement`. If vanilla skill, it needs to be a camelCased name of the skill. Supports skills added with the Skills Module. |
| `requirement` | number | **Required.** The needed skill value to pass this `skillRequirement`'s skill check. |
| `maxProgress` | number | *Default*: `30`. The maximal amount of experience the player can get, when crafting an item that has this `skillRequirement`. |

## Tool Requirements
| Field | Type | Description |
| ----- | ---- | ----------- |
| `tool` | string | **Required.** The id of the required tool. This is the id used as the tool's unique identifer within Crafting Framework. It shouldn't be confused with item ids defined in the Construction Set. |
| `equipped` | boolean | When `true`, the player needs to have the tool equipped to be considered valid. |
| `count` | number | How many instances of the tool need to be in the player's inventory. |
| `conditionPerUse` | number | Tool's condition will be reduced by this value per use. |

## Additional Menu Options
| Field | Type | Description |
| ----- | ---- | ----------- |
| `text` | string | **Required** The label on the button. |
| `callback` | function | **Required** The function to call when this button is clicked. |
| `showRequirements` | function | If set, the button will only be visible if this function returns true. |
| `enableRequirements` | function | function that, if provided, determines whether the button will be call the callback when clicked, or be disabled + greyed out. |
| `tooltip` | [TooltipData](RecipeData#tooltipdata) | table with header and text that will display as a tooltip when the button is hovered over. |
| `tooltipDisabled` | [TooltipData](RecipeData#tooltipdata) | tooltip for when a button has been disabled. |

## TooltipData
| Field | Type | Description |
| ----- | ---- | ----------- |
| `header` | string | The header at the top of the tooltip |
| `text` | string | The text in the body of the tooltip |

## Container Config
| Field | Type | Description |
| ----- | ---- | ----------- |
| `capacity` | number | **Required** The capacity of the container |
| `filter` | string | The id of the filter to use for the container |
| `hasCollision` | boolean | If set to true, the in-world reference will be an actual container, rather than the  |placed misc item. This will give it collision, but also means it can't be as easily moved
| `weightModifier` | number | The weight of the contents of this container will be multiplied by this value. |