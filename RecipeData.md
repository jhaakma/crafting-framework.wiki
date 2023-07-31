| Key | Type | Description |
| --- | --- | --- |
| id | string | **Required** This is the unique identifier used to identify this `recipe`. This id is used when fetching an existing Recipe from the `Recipe` API. |
| craftableId | string | **Required.** The id of the object crafted by this recipe |
| description | string | The description of the recipe, displayed in the crafting menu. |
| persist | boolean | *Default*: `true`. If `false`, the recipe will not be saved to the global recipe list and can't be accessed with Recipe.getRecipe. |
| noResult | boolean | *Defualt*: `false`. If `true`, no object or item will actually be crafted. Instead, use craftCallback to implement a custom result. |
| materials | CraftingFramework.MaterialRequirement[] | **Required.** A table with the materials required by this recipe. |
| timeTaken | number | The time taken to craft the associated object. Currently, doesn't serve a purpose within Crafting Framework, but it can be used to implement custom mechanics. |
| knownByDefault | boolean | *Default*: `true`. Controls whether the player knows this recipe from the game start. |
| knowledgeRequirement | fun(self: CraftingFramework.Recipe): boolean | A callback which determines whether the player should know how to craft this recipe at the time the menu is opened. This is an alternative approach to using the knownByDefault/learn/unlearn params, and will override their functionality. |
| skillRequirements | CraftingFramework.SkillRequirement.data[] | A list of skill requirements needed to craft the associated item. |
| toolRequirements | CraftingFramework.ToolRequirement.data[] | A list of tool requirements needed to craft the associated item. |
| customRequirements | CraftingFramework.CustomRequirement.data[] | A list of custom requirements needed to craft the associated item. |
| category | string | *Default*: `"Other"`. This is the category in which the recipe will appear in the crafting menu. |
| name | string | The name of the craftable displayed in the menu. If not set, it will use the name of the craftable object |
| placedObject | string | If the object being placed is different from the object that is picked up by the player, use `id` for the held object id and `placedObject` for the id of the object that is placed in the world |
| containerConfig | CarryableContainer.containerConfig | If provided, crafted item will be registered as a carryable container. |
| uncarryable | boolean | Treats the crafted item as uncarryable even if the object type otherwise would be carryable. This will make the object be crafted immediately into the world and remove the Pick Up button from the menu. Not required if the crafted object is already uncarryable, such as a static or activator |
| additionalMenuOptions | craftingFrameworkMenuButtonData[] | A list of additional menu options that will be displayed in the craftable menu |
| soundId | string | Provide a sound ID (for a sound registered in the CS) that will be played when the craftable is crafted |
| soundPath | string | Provide a custom sound path that will be played when an craftable is crafted |
| soundType | CraftingFramework.Craftable.SoundType | Determines the crafting sound used, using sounds from the framework or added by interop. These include: "fabric", "wood", "leather", "rope", "straw", "metal" and "carve." |
| materialRecovery | number | The percentage of materials used to craft the item that will be recovered. Overrides the default amount set in the Crafting Framework MCM |
| maxSteepness | number | The max angle a crafted object will be oriented to while repositioning |
| resultAmount | number | The amount of the item to be crafted |
| scale | number | *Default*: `1.0`. The scale the item will be set to when placed. |
| recoverEquipmentMaterials | boolean | When set to true, and the craftable is an armor or weapon item, equipping it when it has 0 condition will destroy it and salvage its materials |
| destroyCallback | fun(self : CraftingFramework.Craftable, e: CraftingFramework.Craftable.callback.params) | Called when the object is destroyed |
| placeCallback | fun(self : CraftingFramework.Craftable, e: CraftingFramework.Craftable.callback.params) | Called when the object is placed |
| positionCallback | fun(self : CraftingFramework.Craftable, e: CraftingFramework.Craftable.callback.params) | Called when the object is positioned |
| craftCallback | fun(self: CraftingFramework.Craftable, e: CraftingFramework.Craftable.craftCallback.params) | Called when the object is crafted |
| quickActivateCallback | fun(self: CraftingFramework.Craftable, e: CraftingFramework.Craftable.callback.params) | Called when the object is shift-activated |
| successMessageCallback | fun(self: CraftingFramework.Craftable, e: CraftingFramework.Craftable.SuccessMessageCallback.params): string | A function that returns a string to be displayed when the craftable is crafted. If not set, the default message will be used. |
| previewMesh | string | This is the mesh override for the preview pane in the crafting menu. If no mesh is present, the 3D model of the associated item will be used. |
| previewImage | string | The path to the image that will be displayed in the preview pane in the crafting menu. If no image is present, the 3D model of the associated item will be used. |
| rotationAxis | craftingFrameworkRotationAxis | **Default "z"** Determines about which axis the preview mesh will rotate around. Defaults to the z axis. |
| previewScale | number | **Default 1** Determines the scale of the preview mesh. |
| previewHeight | number | **Default 0** Determines the height of the mesh in the preview window. |
| additionalUI | fun(self: CraftingFramework.Indicator, parent: tes3uiElement) | A function that adds additional UI elements to the tooltip. |
| craftedOnly | boolean | **Default true** If true, the object must be crafted in order to have the functionality and tooltips registered by the recipe. If false, any object of this type will have the position menu and tooltips etc applied. You should only set this to false for objects that are unique to your mod. |
| keepMenuOpen | boolean | **Default false** If true, the menu will not close after the object is crafted. This is useful for objects that have additional options in the menu. |
| placementSetting | CraftingFramework.Positioner.PlacementSetting | **Default "default"** Determines the placement setting used by the positioner. This can be used to override the default placement setting for a specific recipe. |
| blockPlacementSettingToggle | boolean | **Default false** If true, the placement setting toggle will be disabled for this recipe. This is useful for recipes that have a specific placement setting. |
| pinToWall | boolean | **Default false** If true, the object will be pinned to the wall when placed. This is useful for objects that are intended to be placed on walls. |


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
| `hasCollision` | boolean | If set to true, the in-world reference will be an actual container, rather than the placed misc item. This will give it collision, but also means it can't be as easily moved. |
| `weightModifier` | number | The weight of the contents of this container will be multiplied by this value. |