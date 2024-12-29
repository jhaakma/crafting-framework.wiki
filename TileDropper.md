The TileDropper allows you to combine items in your inventory by dragging one on top of the other. When an item is picked up in your cursor, any compatible tiles are highlighted. When you drop that item directly onto a compatible tile, the onDrop callback is executed. 

## TileDropper

| function | description |
| :--| :--- |
| TileDroper.register([params](#tiledropperregister-params)) | Register a new TileDropper. |

### TileDropper.register() Params
| Key | Type | Description |
| :--| :--- | :---------- |
| name | string | The name of the dropper |
| highlightColor | The color of the border displayed on compatible tiles. Defaults to { 0, 1, 0 } (green). |
| isValidTarget | function | A callback to determine if the tile can be dropped onto. This is checked once when the tile is created. |
| canDrop | function | A callback to determine if the tile being held can be dropped. |
| onDrop | function | A callback to run when the item is dropped. |
| logger | mwseLoggerLogLevel | (Optional) A logger to use for this dropper. |

### Example

```lua
local TileDropper = require("CraftingFramework").TileDropper

TileDropper.register{
    name = "MyTileDropper",
    isValidTarget = function(params)
        return params.item.id == "myItem"
    end,
    canDrop = function(params)
        return params.held.item.id == "myOtherItem"
    end,
    onDrop = function(params)
        tes3.messageBox("Dropped %s onto %s", params.held.item.id, params.target.item.id)
    end
}
```