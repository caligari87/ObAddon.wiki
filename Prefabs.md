**Prefabricates** are user-made constructions that Oblige can use to further add a human touch to its procedurally-generated levels.

Prefabs in Oblige use two files: a typical Doom WAD containing models, and an accompanying LUA script to determine how the prefab is to be used in-game.

# Types of Prefabs

There are three basic kinds of prefabs:
* **Edge prefabs** are wall sections. They are typically 128-units tall and wide, and 16-units deep. (important to note, Oblige refers to a single 'grid space' as 'seeds' as per the glossary, and represents a space that is 128-units on that x and y-axis.)
* **Point prefabs** are various doodads that are placed directly on the floor, such as crates, pillars, and other freestanding decorative objectives. They are NOT actually placed on a seed, but instead on the corners of seeds. Point prefabs often have different sizes, and Oblige will attempt to place them wherever it fits based on a provided size. The lowest room in Oblige is 128 units tall,
* **Seed prefabs** are prefabs that occupy especially designated sections of a map. Things such as lifts, stairs, doors (switch-locked and key-locked or otherwise), traps, and cages all fall under seed prefabs.

# What's in Your WAD

# What's in Your LUA