You can register a static object with an indicator, which will give it a tooltip with the given name when hovered over.

## Indicator

### Indicator.register

Register an object with an Indicator. This will give it a tooltip with the provided name.

```lua
CraftingFramework.Indicator.register{
    objectId = "my_object_01",
    name = "My Object",
    additionalUI = function(indicator, parentElement)
       parentElement:createLabel{ text = "Text that displays below the header in the tooltip" }
    end
}
```