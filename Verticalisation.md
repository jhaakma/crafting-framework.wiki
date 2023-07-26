## Overview

Verticalisation is a powerful mechanic that allows modders to define specific parts of a mesh that remain vertical while the rest of the mesh rotates. This feature is particularly useful for crafted statics that can be placed on uneven terrain, but which include parts that would be affected by gravity, such as fire particles, hanging lanterns etc. 

## How Verticalisation Works

Verticalisation is implemented by adding a special named NiNode called "ALIGN_VERTICAL" to the mesh. Inside this node, you place the parts of the mesh that need to remain vertical. During rotations, these components will rotate around the origin point of the "ALIGN_VERTICAL" node, preserving their vertical orientation.

Multiple "ALIGN_VERTICAL" nodes can be used to allow different points of rotation, enabling more complex arrangements and precise control over the vertical elements in the mesh.

## Implementing Verticalisation

To enable the verticalisation feature in your mod, follow these steps:

### Step 1: Set up the Mesh

Create or import your mesh into the project. Ensure that all the parts requiring verticalisation are properly separated and organized within the mesh.

### Step 2: Add "ALIGN_VERTICAL" Nodes

Identify the parts of the mesh that need to remain vertical. Add a named NiNode called "ALIGN_VERTICAL" for each group of components you want to keep upright during rotations. Place the respective components inside these nodes.

### Step 3: Include the Verticaliser Module

In your mod's `main.lua` file or the appropriate script, include the `CraftingFramework.components.Verticaliser` module. This will ensure that verticalisation is active so long as the user has both your mod and Crafting Framework installed. 