| Key | Type | Description |
| :--| :--- | :---------- |
| `itemId` | string | **Required** The id of the item to use for the container |
| `filter` | string | **Required** The id of the [[itemFilter]] to use for the container |
| `capacity` | number | **Required** The capacity of the container |
| `hasCollision` | boolean | *Default: false* If set to true, the in-world reference will be an actual container, rather than the placed misc item. This will give it collision, but also means it can't be as easily moved |
| `weightModifier` | number | *Default: 1.0* The weight of the contents of this container will be multiplied by this value. |
| `scale` | number | *Default: 1.0* The scale the placed container will be set to. |
