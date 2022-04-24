Tools are like materials except they are not used up when crafting (although equipped tools can have their condition degraded with each use). You can also require that a tool actually be equipped in order to be valid.

The Tool itself simply defines what objects count as a tool. The specific tool requirements (whether it needs to be equipped etc) is defined on the Recipe's [toolRequirements](Recipe#tool-requirements) field.

## Tool:new(data: [[ToolData]]): [[Tool]]
Creates and registers a new Tool.

## Tool.getTool(id: string): [[Tool]]
Gets a Tool from an id.

## Examples
```lua
local CraftingFramework = include("CraftingFramework")
if not CraftingFramework then return end

--An example of a Tool requirement with a list of valid object ids
CraftingFramework.Tool:new{
    id = "hammer",
    name = "Hammer",
    ids = {
        "hammer_01",
        "dwrv_hammer_01"
    },
}

--An example of a custom requirement for a tool. In this case a knife is a short bladed weapon
CraftingFramework.Tool:new{
    id = "knife",
    name = "Knife",
    ---@param itemStack tes3itemStack
    requirement = function(itemStack)
        return itemStack.object.objectType == tes3.objectType.weapon
        and itemStack.object.type == tes3.weaponType.shortBladeOneHand
    end,
}

```