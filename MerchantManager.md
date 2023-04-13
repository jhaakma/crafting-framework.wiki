The MerchantManager class allows you to dynamically add items to a merchant's stock. Simply define a list of items and their counts, a container object which maps item lists to a merchant, and then initialise a new MerchantManager with a list of containers to manage.

## MerchantManager 
| function | description |
| --- | --- |
| MerchantManager.new([params](#merchantmanagernew-params)) | Creates a new MerchantManager object. |
| MerchantManager:registerEvents() | Registers the events needed to add items to the merchant's stock. |
| MerchantManager:processMerchant([reference](https://mwse.github.io/MWSE/types/tes3reference/)) | Processes a merchant, creating a container if it doesn't exist, and populating it with the contents list. |
| MerchantManager:processMerchantsInCell([cell](https://mwse.github.io/MWSE/types/tes3cell/)) | Processes all merchants in a cell. |
| MerchantManager:processMerchantsInActiveCells() | Processes all merchants in all active cells. |

### MerchantManager.new() Params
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
    modName = "[modName]",
    containers = containers
}
--Set the log level to debug, check MWSE.log to check if the manager was initialised.
myMerchantManager.logger:setLogLevel("DEBUG")
--Register the events
myMerchantManager:registerEvents()
```

## Example with MCM Merchant List
This example shows how you can have a customisable list of merchants in your MCM, and register events so their inventories get updated in real time.

### In your MCM script
Create an ExclusionsPage, filtered on whatever kinds of merchant references you want. use the template.onClose function to trigger a custom event which we'll use to reprocess the merchant inventories. 
```lua
local config = require("[modName].config")
local template = mwse.mcm.createTemplate{ name = "[modName]" }
template:createExclusionsPage{
    label = "Supplies Merchants",
    description = "Select which merchants sell supplies.",
    leftListLabel = "Supplies Merchants",
    rightListLabel = "Excluded Merchants",
    filters = {
        {
            label = "",
            callback = function()
                local npcs = {}
                for obj in tes3.iterateObjects(tes3.objectType.npc) do
                    ---@cast obj tes3npc
                    if obj.class and obj.class.bartersMiscItems then
                        local id = obj.id:lower()
                        npcs[id] = true
                    end
                end
                local npcsList = {}
                for npc, _ in pairs(npcs) do
                    table.insert(npcsList, npc)
                end
                table.sort(npcsList)
                return npcsList
            end
        }
    },
    variable = mwse.mcm.createTableVariable{
        id = "suppliesMerchants",
        table = config,
    },
}

--Trigger an event when the MCM is closed, so we can update the merchant inventories
template.onClose = function()
    mwse.saveConfig("[modName]", config)
    event.trigger("[modName]:McmUpdated")--rename this event
end
template:register()
```

### In your main script
When registering your MerchantManager, create a container for each merchant in the MCM list. In this example we have a single list of supplies which are shared with all merchants registered in the MCM.
```lua
local CraftingFramework = require("CraftingFramework")
local config = require("[modName].config")

--List of supplies stocked by all registered merchants
local supplies = {
    misc_com_bottle_01 = 5,
    misc_com_plate_01 = -1,
}

--Create a container for each merchant registered in the MCM
local containers = {}
for merchantId, active in pairs(config.suppliesMerchants) do
    if active then
        table.insert(containers, {
          merchantId = merchantId,
          contents = supplies,
          enabled = function (e)
              Disables the inventory if the merchant is later removed from the list in the MCM
              return config.suppliesMerchants[merchantId] == true
          end
      })
    end
end

local myMerchantManager= CraftingFramework.MerchantManager.new{
  modName = "[modName]",
  containers = containers
}
--Register the events
myMerchantManager:registerEvents()
--Register the event you triggered in the MCM .onClose, register any new merchants with teh manager, and update the inventories
event.register("[modName]:McmUpdated", function()
    --Compare list of suppliesMerchants against registeredMerchants and register any missing
    for merchantId, active in pairs(config.suppliesMerchants) do
        merchantId = string.lower(merchantId)
        if active then
            if not manager.registeredContainers[merchantId] then
                manager:registerMerchantContainer(createRegisterContainerConfig(merchantId, config.merchantPaintingSupplies))
            end
        end
    end
    manager:processMerchantsInActiveCells()
end)
```

### [modName].config.lua example
An example of a config that can be used across multiple scripts, with a default list of supplies merchants.
```lua
return mwse.loadConfig("[modName]", {
    mcm = {
        suppliesMerchants = {
            ["arrille"] = true,
            ["ra'virr"] = true,
        }
    }
})
```