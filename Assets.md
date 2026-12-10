# Assets

**English** · [简体中文](https://github.com/Pudding-Evan/DungeonCraft/wiki/%E8%B5%84%E4%BA%A7)

A **mesh or Actor class** supplies geometry or behavior. A Static Mesh can provide a wall panel. A Blueprint Actor can provide a door that opens.

An **Element** references one of these resources and describes how DungeonCraft can use it. For example, a wall Element records its tags, shape, and placement against the floor. Many rooms can share the same Element.

An **Entity** describes a room, a corridor, or a door. It combines Elements with placement or assembly rules, occupied cells, and openings.

## Element library

Open **DungeonCraft → Entities**. Click the **Element Library** chest in the lower-left corner to open the floating **Elements** window. Click the chest again to close the window.

![The Entities panel with the Element Library chest at the lower left](images/entities-entry.png)

To place an Element in a manual room, drag its thumbnail from the library into the room viewport.

![The closed and open states of the Element Library chest](images/library-icons.png)

## Asset management

[Element library](https://github.com/Pudding-Evan/DungeonCraft/wiki/Element-Library) covers creating, finding, editing, renaming, saving, and deleting Elements.

## Asset requirements

[Element types and tags](https://github.com/Pudding-Evan/DungeonCraft/wiki/Element-Types-and-Tags) covers supported resources, gameplay tags, and which part slots accept them.

[Dimensions and pivots](https://github.com/Pudding-Evan/DungeonCraft/wiki/Dimensions-and-Pivots) covers floor and wall sizes, corner alignment, floor seams, wall bases, and door clearance.

[Home](https://github.com/Pudding-Evan/DungeonCraft/wiki/Home)
