Tools are like materials except they are not used up when crafting (although equipped tools can have their condition degraded with each use). You can also require that a tool actually be equipped in order to be valid.

The Tool itself simply defines what objects count as a tool. The specific tool requirements (whether it needs to be equipped etc) is defined on the Recipe's [toolRequirements](Recipe#tool-requirements) field.

## Tool
| Field | Type | Description |
| ----- | ----- | ----------- |
| id |  string |  **Required.**  This will be the unique identifier used internally by Crafting Framework to identify this `tool`. |
| name |  string |  The name of the tool. Used in various UIs. |
| ids |  table | <number, string> **Required.**  This is the list of item ids that are considered identical tool. |
| requirement |  function(tes3itemStack): boolean |  Optionally, you can provide a function that will be used to evaluate if a certain item in the player's inventory can be used as a tool. It will be called with a `tes3itemStack` parameter, that it needs to evaluate if it should be recognized as a tool. When that is the case the function needs to return `true`, `false` otherwise. Used when no `ids` are provided. |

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