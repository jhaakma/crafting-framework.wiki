The recipe object holds information about what object a recipe will craft, what materials are required, and how it will be displayed in the menu. While there are a large number of options here, a simple recipe may simply consist of an id, description and list of materials. 

## Recipe

| Key | Type | Description |
| :--| :--- | :---------- |
| id | string | **Required** The id of the object crafted by this recipe. |
| materials | table | **Required.** A table with the materials required by this recipe. |
| description | string | The description of the recipe. Used in various UIs. |
| category | string | *Default*: `"Other"`. This is the category in which the recipe will appear in the crafting menu. |
| name | string | The name of the recipe displayed in the menu. If not set, it will use the name of the crafted object. |
| knownByDefault | boolean | *Default*: `true`. Controls whether the player knows this recipe from the game start. |
| resultAmount | number | The amount of the item to be crafted. |
| customRequirements | table| A table with the custom requirements that need to be met in order to craft the associated item. |
| skillRequirements | table| A table with the skill requirements needed to craft the associated item. |
| toolRequirements | table| A table with the tool requirements needed to craft the associated item. |
| mesh | string | This is the mesh override for the preview pane in the crafting menu. If no mesh is present, the 3D model of the associated item will be used. |
| rotationAxis | boolean | *Default* `z` Determines about which axis the preview mesh will rotate around. Adding a `-` prefix will flip the mesh 180 degrees. Valid values: "x", "y", "z", "-x", "-y", "-z". |
| previewScale | number | *Default* `1` Determines the scale of the preview mesh. |
| placedObject | string | If the object being placed is different from the object that is picked up by the player, use `id` for the held object id and `placedObject` for the id of the object that is placed in the world. |
| uncarryable | boolean | Treats the crafted item as uncarryable even if the object type otherwise would be carryable. This will make the object be crafted immediately into the world and remove the Pick Up button from the menu. Not required if the crafted object is already uncarryable, such as a static or activator. |
| additionalMenuOptions | table | A list of additional menu options that will be displayed in the crafting menu. |
| soundId | string | Provide a sound ID (for a sound registered in the CS) that will be played when the object is crafted. |
| soundPath | string | Provide a custom sound path that will be played when an object is crafted. |
| soundType | string | Determines the crafting sound used, using sounds from the framework or added by interop. These include: "fabric", "wood", "leather", "rope", "straw", "metal" and "carve". |
| materialRecovery | number | The percentage of materials used to craft the item that will be recovered. Overrides the default amount set in the Crafting Framework MCM. |
| maxSteepness | number | The max angle a crafted object will be oriented to while repositioning. |
| recoverEquipmentMaterials | boolean | When set to true, and the crafted object is an armor or weapon item, equipping it when it has 0 condition will destroy it and salvage its materials. |
| destroyCallback | function | Custom function called after a crafted object has been destroyed. |
| placeCallback | function | Custom function called after a crafted object has been placed. |
| craftCallback | function | Custom function called after a crafted object has been crafted. |


### Material Requirements



## Simple Example

```lua
--A recipe for a toy car that would get added to the player's inventory. Requires one "misc_toy_body" and 4 "misc_wheel" items to craft
local toyCarRecipe = Recipe:new{
  id = "misc_toy_car",
  description = "A toy car made of a plastic body and four wheels,
  materials = {
    { material = "misc_toy_body", count = 1 },
    { material = "misc_wheel", count = 4 },
  },
  category = "Toys"
```