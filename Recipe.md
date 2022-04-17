## Input Parameters

| key | type | description |
| :--| :--- | :---------- |
| id | string | This is the unique identifier used internally by Crafting Framework to identify this `recipe`. |
| description | string | The description of the recipe. Used in various UIs. |
| materials | table | **Required.** A table with the materials required by this recipe. |
| timeTaken | string | The time taken to craft the associated object. Currently, doesn't serve a purpose within Crafting Framework, but it can be used to implement custom mechanics. |
| knownByDefault | boolean | *Default*: `true`. Controls whether the player knows this recipe from the game start. |
| customRequirements | table| A table with the custom requirements that need to be met in order to craft the associated item. |
| skillRequirements | table| A table with the skill requirements needed to craft the associated item. |
| toolRequirements | table| A table with the tool requirements needed to craft the associated item. |
| category | string | *Default*: `"Other"`. This is the category in which the recipe will appear in the crafting menu. |
| mesh | string | This is the mesh override for the preview pane in the crafting menu. If no mesh is present, the 3D model of the associated item will be used. |
| alternatePreviewPosition | boolean | If set to true, the object will be rotated 90 degrees in the crafting menu preview window. Use this for flat objects. |
