The MerchantManager class allows you to dynamically add items to a merchant's stock. 

## MerchantManager 
| function | description |
| --- | --- |
| MerchantManager.new([params](#merchantmanagernewparams)) | Creates a new MerchantManager object. |
| MerchantManager:registerEvents() | Registers the events needed to add items to the merchant's stock. |
| MerchantManager:processMerchant([reference](https://mwse.github.io/MWSE/types/tes3reference/)) | Processes a merchant, creating a container if it doesn't exist, and populating it with the contents list. |
| MerchantManager:processMerchantsInCell([cell](https://mwse.github.io/MWSE/types/tes3cell/)) | Processes all merchants in a cell. |
| MerchantManager:processMerchantsInActiveCells() | Processes all merchants in all active cells. |

## Types

### MerchantManager.new.params
| Param | Type | Description |
| --- | --- | --- |
| modName | string | **Required** The name of your mod. Must be unique.  |
| containers | [MerchantManager.ContainerData](#merchantmanagercontainerdata)[] | **Required** A list of containers to add to the merchant's stock. |
| logger? | [Logger](https://mwse.github.io/MWSE/guides/logging/) | An optional logger to use for logging. If none is provided, a logger will be created using `modName`. You can then change its log level using `manager.logger:setLogLevel("DEBUG")` |

### MerchantManager.ContainerData
| Param | Type | Description |
| --- | --- | --- |
| merchantId | string | **Required** The object id of the merchant to add stock to |
| contents | table<string, number> | **Required** A table of item ids and quantities to add to the merchant's stock. |
| enabled? | function([tes3reference](https://mwse.github.io/MWSE/types/tes3reference/)) | A function that returns a boolean. If true, the container will be enabled. If false, the container will be disabled. |


## Full Example:
```lua
--Get Crafing Framework interop
local CraftingFramework = require("CraftingFramework")
--Create a list of containers
local containers = {
  {
    merchantId = "ra'virr",
    --ra'virr will always have these items in his stock
    contents = {
      misc_com_wood_spoon_01 = 1,
    }
  },
  {
    merchantId = "arrille",
    --arrille will have these items in his stock if he has above 50% health
    contents = {
      misc_com_bottle_01 = 5,
      misc_com_plate_01 = -1,
    },
    enabled = function(merchantReference)
      --Check if the merchant has more than 50% health
      return merchantReference.mobile.health.normalized > 0.5 
    end
  }
}
--Create a new MerchantManager
local myMerchantManager= CraftingFramework.MerchantManager.new{
  modName = "myModName",
  containers = containers
}
--Set the log level to debug, check MWSE.log to check if the manager was initialised.
myMerchantManager.logger:setLogLevel("DEBUG")
--Register the events
myMerchantManager:registerEvents()
```