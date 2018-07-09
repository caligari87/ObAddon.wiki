**Prefabricates** are user-made constructions that Oblige can use to further add a human touch to its procedurally-generated levels.

Prefabs in Oblige use two files: a typical Doom WAD containing models, and an accompanying LUA script to determine how the prefab is to be used in-game.

# Types of Prefabs

There are three basic kinds of prefabs:
* **Edge prefabs** are wall sections. They are typically 128-units tall and wide, and 16-units deep. (important to note, Oblige refers to a single 'grid space' as 'seeds' as per the glossary, and represents a space that is 128-units on that x and y-axis.)
* **Point prefabs** are various doodads that are placed directly on the floor, such as crates, pillars, and other freestanding decorative objectives. They are NOT actually placed on a seed, but instead on the corners of seeds. Point prefabs often have different sizes, and Oblige will attempt to place them wherever it fits based on a provided size. The lowest room in Oblige is 128 units tall. Taller point prefabs will not fit in rooms with ceilings lower than the actual designated height.
* **Seed prefabs** are prefabs that occupy especially designated sections of a map. Things such as lifts, stairs, doors (switch-locked and key-locked or otherwise), traps, and cages all fall under seed prefabs.

# What's in Your WAD

A typical prefab WAD can contain multiple prefabs, spread over different MAPs. It is probably preferable to separate prefabs into different WAD's entirely to make it easier to add, remove, and modify what already exists.

In order to start, first create a large room - the actual size of your initial room doesn't matter as it will just house your prefab. Assign all surfaces of this room with the texture '**_NOTHING**'. All surfaces marked with _NOTHING are essentially ignored by Oblige, allowing the room the prefab is to be placed in to fill in these areas instead.

The following are special texture names Oblige uses for dynamic texturing:
* **_WALL** - Surfaces marked with this will use the wall texture of the room it's in.
* **_FLOOR** - Surfaces marked with this will use the floor texture of the room it's in.
* **_OUTER** - If your prefab connects to another room, _OUTER surfaces will be replaced with the wall textures of that room.
* **_FLOOR2** - If your prefab connects to another room, _FLOOR2 surfaces will use the texture of that other room.
* **_LIQUID** - This surface will be changed to the liquid texture chosen for that room. If this room has no liquid, it will default to the METAL texture instead.

If you are making edge or seed prefabs, the south-west bounding box corner of your prefab is the origin point ( 0,0 ). If are making a point prefab, the center of the object is the origin.

# What's in Your LUA