Crafting Framework comes with a variety of default crafting sounds to choose from, however you can also register your own. A "SoundType" is essentially a list of sounds registered to an id. When a recipe is registered with a given SoundType, a random sound will be picked from the SoundType and played when the recipe is crafted. 

# Recipe

## SoundType.register(params: [[SoundTypeData]])

Registers a new SoundType. If the SoundType is already registered, the sound paths will be merged into the existing list. 

### Example
```lua
CraftingFramework.SoundType.register{
  id = "metal",
  soundPaths = {
    "mymod\\metal_01.wav",
    "mymod\\metal_02.wav",
  }
}
```

## SoundType.play(id)
Play a random sound of the given sound type.

### Example
```lua
SoundType.play("metal")
