| Key | Type | Description |
| :--| :--- | :---------- |
| `id` |  string | **Required** The id of this filter |
| `name` |  string | **Required** The name shown in the UI |
| `description` | string | The description shown in the UI |
| `objectTypes` |  table<tes3.objectType, boolean> | object types that are allowed through this filter |
| `isValidItem` | function(item, itemData): boolean | A function that returns true if the item is allowed through this filter |
| `getInvalidMessage` | function(self, item, itemData): string | A function that returns a message to display if the item is not allowed through this filter |
