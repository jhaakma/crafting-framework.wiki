| Field | Type | Description |
| ----- | ----- | ----------- |
| `id` | string |  **Required.**  This will be the unique identifier used internally by Crafting Framework to identify this `material`. By convention it should be all lowercase, with a simple name such as "wood" or "metal", to maximise the odds of different mods registering the same material type. |
| `name` | string |  The name of the material. Used in various UIs. |
| `ids` | string[]  | **Required.**  This is the list of item ids that are considered as identical material. |