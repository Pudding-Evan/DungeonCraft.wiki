# Caverns and fog

**English** · [简体中文](https://github.com/Pudding-Evan/DungeonCraft/wiki/%E6%B4%9E%E7%AA%9F%E4%B8%8E%E9%9B%BE%E6%B0%94)

In **Dungeon → Generation settings → Cavern**, set the outer walls and depth fog around the dungeon. **World → World Settings** points to the shared materials and mesh used by this dungeon definition.

![Outer wall dimensions, exterior fog, and the world settings asset](images/cavern-fields.png)

## Outer walls

| Setting | Effect |
| --- | --- |
| Outer Wall Offset | Distance in meters from the dungeon’s rectangular bounds to the front of the outer wall buttresses. |
| Wall Height Above Floor | Distance in meters from the walkable floor to the top of the wall. |
| Wall Depth Below Floor | Distance in meters from the floor to the bottom of the wall. |

Use nonnegative distances. The height or depth must be greater than zero. Click **Generate** after changing the wall dimensions to rebuild the geometry.

## Depth fog

| Setting | Effect |
| --- | --- |
| Floor-Level Fog Density | Sets the starting density outside rooms and corridors at floor height. |
| Fog Density Doubling Depth | Vertical distance in meters over which fog density doubles. The minimum is 5 m. Smaller distances make the fog thicken faster below the floor. |
| Fog Color | Tints the exterior fog. |
| Fog Fill | Adds light to parts of the fog that receive little scene lighting. Raise it to brighten those areas. |

With a generated preview and unchanged wall geometry, these four controls update the fog immediately. Exterior fog is included in the GitHub edition. The Fab edition’s exploration shading is described under [Visibility and occlusion](https://github.com/Pudding-Evan/DungeonCraft/wiki/Visibility-and-Occlusion).

## Environment assets

Open `/DungeonCraft/Data/dungeon/DA_DungeonWorldSettings`. Each slot in **Cavern Assets** overrides one resource. An empty slot uses the corresponding value from `Config/DefaultDungeonCraft.ini`.

![Four empty overrides in the Cavern Assets group](images/cavern-assets.png)

| Slot | Configured fallback |
| --- | --- |
| Cavern Material | `/DungeonCraft/Materials/MI_CavernRock` shades the cavern rock. |
| Outer Wall Material | `/DungeonCraft/Architecture/Materials/MI_BridgeStone` shades the outer walls. |
| Exterior Fog Material | `/DungeonCraft/Materials/M_DungeonCavernFog` renders the exterior depth fog. |
| Fog Volume Mesh | `/Engine/BasicShapes/Cube` supplies the volume on which the fog material is rendered. |

[Dungeon generation](https://github.com/Pudding-Evan/DungeonCraft/wiki/Dungeon-Generation)
