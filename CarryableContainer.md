In vanilla, container objects can not be carried. The CarryableContainer object allows you to register a carryable object, such as a misc item, as a container. You can access the container's inventory by equipping it while in your own inventory, or by activating it when placed in the world. There is functionality for adding item filters, weight modifiers, and setting whether the placed container has collision or not. 

## CarryableContainer
| function | description |
| --- | --- |
| CarryableContainer.register([params](#carryablecontainerregister-params)) | Register a new carryable container. |

### CarryableContainer.register() Params
| Key | Type | Description |
| :--| :--- | :---------- |
| `itemId` | string | **Required** The id of the item to use for the container |
| `filter` | string | **Required** The id of the [[itemFilter]] to use for the container |
| `capacity` | number | **Required** The capacity of the container |
| `hasCollision` | boolean | *Default: false* If set to true, the in-world reference will be an actual container, rather than the placed misc item. This will give it collision, but also means it can't be as easily moved |
| `weightModifier` | number | *Default: 1.0* The weight of the contents of this container will be multiplied by this value. |
| `scale` | number | *Default: 1.0* The scale the placed container will be set to. |

### Example
```lua
CraftingFramework.CarryableContainer.register{
  itemId = "some_misc_item_01",
  filter = "armor",
  capacity = 500,
  hasCollision = true,
  weightModifier = 0.5,
},
```
