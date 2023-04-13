Create an itemFilter to be used with a [[CarryableContainer]].

# ItemFilter

| function | description |
| --- | --- |
| ItemFilter.register([params](#itemfilterregister-params)) | Register a new ItemFilter. |

### ItemFilter.register() Params
| Key | Type | Description |
| :--| :--- | :---------- |
| `id` |  string | **Required** The id of this filter |
| `name` |  string | **Required** The name shown in the UI |
| `description` | string | The description shown in the UI |
| `objectTypes` |  table<tes3.objectType, boolean> | object types that are allowed through this filter |
| `isValidItem` | function(item, itemData): boolean | A function that returns true if the item is allowed through this filter |
| `getInvalidMessage` | function(self, item, itemData): string | A function that returns a message to display if the item is not allowed through this filter |

## Default Item Filters
- `apparatus`
- `armor`
- `books`
- `clothing`
- `ingredients`
- `lights`
- `thiefTools` - picks and probes
- `miscellanous`
- `potions`
- `repairItems`
- `weapons`
- `attire` - armor and clothing
- `equipment` - armor and weapons
- `jewelry` - rings and amulets

### Example
```lua
CraftingFramework.ItemFilter.register{
id = "equipment",
name = "Equipment",
objectTypes = {
  [tes3.objectType.armor] = true,
  [tes3.objectType.weapon] = true
}
```

## ItemFilter.getFilter(id: string)
Get an Item Filter by ID

### Example
```lua
CraftingFramework.ItemFilter.getFilter("equipment")
```
