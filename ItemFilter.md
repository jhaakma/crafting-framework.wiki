Create an itemFilter to be used with a [[CarryableContainer]].

# ItemFilter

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

## ItemFilter.register(params: [[ItemFilterData]])

Register a new ItemFilter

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
