# Editor architecture

**English** · [简体中文](https://github.com/Pudding-Evan/DungeonCraft/wiki/%E7%BC%96%E8%BE%91%E5%99%A8%E6%9E%B6%E6%9E%84)

The main **DungeonCraft** toolbar button opens a window with two tabs, **Entities** and **Dungeon**. **Element Library** in the lower-left corner of **Entities** opens **Elements** as a separate window.

## Modules

[`Source/DungeonCraftEditor/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor) contains the editor UI. [`DungeonCraftEditorModule.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/DungeonCraftEditorModule.cpp) registers the toolbar button, the editor tab and the sample maps in **Tools**. [`Widgets/SDungeonCraftEditor.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Widgets/SDungeonCraftEditor.cpp) builds the two tabs. [`Views/Entities/SDungeonEntityPanel.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Views/Entities/SDungeonEntityPanel.cpp) opens and closes the element library.

[`Source/DungeonCraftRuntime/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftRuntime) contains the asset classes, entity builders, layout generator and world subsystem. Editor previews and games use the same runtime code.

## Model, view and presenter

| Layer | Directory in `DungeonCraftEditor` | Responsibility |
| --- | --- | --- |
| View | [`Views/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Views) | Builds Slate widgets, receives input and draws previews. Start here to change a button or an editor gesture. |
| Presenter | [`Presenters/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Presenters) | Handles commands from the view, tracks selection and previews, and asks services to edit or save assets. |
| Model | [`Models/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Models) | Defines list entries, tree items and filters used by the panels. The saved Element, Entity and dungeon assets are runtime classes. |
| Editor services | [`Services/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Services) | Read and write assets, record undoable edits, and change parts, placements and cells. |
| Shared UI | [`Shared/Widgets/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Shared/Widgets) and [`Shared/Preview/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Shared/Preview) | Provide tag pickers, thumbnails, preview scenes and lighting. |

## Panels

| Panel | View | Presenter | Main editing service |
| --- | --- | --- | --- |
| [Elements](https://github.com/Pudding-Evan/DungeonCraft/wiki/Elements-Panel) | [`Views/Elements/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Views/Elements) | [`Presenters/Elements/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Presenters/Elements) | [`Services/ElementAssetEditor.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Services/ElementAssetEditor.cpp) |
| [Entities](https://github.com/Pudding-Evan/DungeonCraft/wiki/Entities-Panel) | [`Views/Entities/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Views/Entities) | [`Presenters/Entities/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Presenters/Entities) | [`Services/Entities/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Services/Entities) |
| [Dungeon](https://github.com/Pudding-Evan/DungeonCraft/wiki/Dungeon-Panel) | [`Views/Dungeons/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Views/Dungeons) | [`Presenters/Dungeons/`](https://github.com/Pudding-Evan/DungeonCraft/tree/HEAD/Source/DungeonCraftEditor/Presenters/Dungeons) | [`Services/DungeonDefinitionEditor.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Services/DungeonDefinitionEditor.cpp) |

Project settings are declared in [`Settings/DungeonCraftEditorSettings.h`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Settings/DungeonCraftEditorSettings.h). The plugin ships its defaults in [`Config/DefaultDungeonCraft.ini`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Config/DefaultDungeonCraft.ini). For Content Browser filtering and opening DungeonCraft assets, see [`Assets/DungeonCraftAsset.cpp`](https://github.com/Pudding-Evan/DungeonCraft/blob/HEAD/Source/DungeonCraftEditor/Assets/DungeonCraftAsset.cpp).

[Runtime integration](https://github.com/Pudding-Evan/DungeonCraft/wiki/Runtime-Integration) · [Home](https://github.com/Pudding-Evan/DungeonCraft/wiki/Home)
