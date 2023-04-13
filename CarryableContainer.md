In vanilla, container objects can not be carried. The CarryableContainer object allows you to register a carryable object, such as a misc item, as a container. You can access the container's inventory by equipping it while in your own inventory, or by activating it when placed in the world. There is functionality for adding item filters, weight modifiers, and setting whether the placed container has collision or not. 

## CarryableContainer
| function | description |
| --- | --- |
| CarryableContainer.register(params: [[CarryableContainerData]]) | Register a new carryable container. |

### Example
```lua
CraftingFramework.CarryableContainer.register{
  itemId = "some_misc_item_01",
  filter = "armor",
  capacity = 500,
  hasCollision = true,
  weightModifier = 0.5,
},

