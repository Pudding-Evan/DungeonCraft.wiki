# Dungeon panel

**English** · [简体中文](https://github.com/Pudding-Evan/DungeonCraft/wiki/%E5%9C%B0%E7%89%A2%E7%BC%96%E8%BE%91%E5%99%A8)

**Dungeon** edits a dungeon definition and previews a generated layout. The controls live in [`Source/DungeonCraftEditor/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor). The layout and the actors shown in the preview are built by [`Source/DungeonCraftRuntime/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftRuntime).

![Dungeon toolbar, candidate and instance lists, preview, and details](images/dungeon-overview.png)

## Controls and source

| Editor feature | Source in `DungeonCraftEditor` |
| --- | --- |
| **Seed**, **Random**, **Generate**, **Save**, **Plan / 3D**, **Focus** | [`Views/Dungeons/SDungeonPanel.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Views/Dungeons/SDungeonPanel.cpp) binds the controls. [`Presenters/Dungeons/DungeonPresenter.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Presenters/Dungeons/DungeonPresenter.cpp) tracks the definition, the seed, generation requests and the selection. [`Services/DungeonDefinitionEditor.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Services/DungeonDefinitionEditor.cpp) updates and saves the definition. |
| Candidate tabs, checkboxes, filters and **Edit** | [`Views/Dungeons/SDungeonEntityChecklist.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Views/Dungeons/SDungeonEntityChecklist.cpp) builds the candidate list. The presenter applies changes to the definition. Runtime validation is in [`Source/DungeonCraftRuntime/Generation/DungeonDefinition.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Generation/DungeonDefinition.cpp). |
| **Generated instances**, **Room Names**, **Opening Markers** and 3D picking | [`Models/Dungeons/DungeonPageItems.h`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Models/Dungeons/DungeonPageItems.h) supplies list entries. [`Views/Dungeons/SDungeonFloorPlan.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Views/Dungeons/SDungeonFloorPlan.cpp) draws the plan. [`SDungeonViewport.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Views/Dungeons/SDungeonViewport.cpp) in the same directory handles 3D selection and framing. The list and both views share a selected instance. |
| Generation settings, cavern fog and **Edit Source Entity** | `Views/Dungeons/SDungeonPanel.cpp` builds the details pane. The presenter distinguishes changes that need a new layout from fog changes it can apply to the existing cavern. |

## Preview generation

1. **Generate** gives the preview world's `UDungeonWorldSubsystem` the active `UDungeonDefinition` and its `PreviewSeed`. **Random** replaces this seed for the next generation. **Save** writes the current seed, candidates and settings to the definition asset.
2. In `Source/DungeonCraftRuntime/`, [`Generation/DungeonGenerator.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Generation/DungeonGenerator.cpp) lays out rooms, corridors and doors. [`Entity/DungeonEntityOpeningMatcher.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Entity/DungeonEntityOpeningMatcher.cpp) checks which openings can connect. [`Generation/DungeonLayout.h`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Generation/DungeonLayout.h) defines the resulting instances, transforms, connections and warnings.
3. [`Generation/DungeonWorldSubsystem.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Generation/DungeonWorldSubsystem.cpp) spawns the entity actors and the cavern. [`Generation/DungeonValley.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftRuntime/Generation/DungeonValley.cpp) builds the surrounding geometry. **Plan** and **3D** then show two views of the same layout.

[Dungeon generation](https://github.com/Pudding-Evan/DungeonCraft/wiki/Dungeon-Generation) · [Layout and spawning](https://github.com/Pudding-Evan/DungeonCraft/wiki/Layout-and-Spawning) · [Editor architecture](https://github.com/Pudding-Evan/DungeonCraft/wiki/Editor-Architecture)
