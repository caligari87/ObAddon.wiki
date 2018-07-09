**Prefabricates** are user-made constructions that Oblige can use to further add a human touch to its procedurally-generated levels.

Prefabs in Oblige use two files: a typical Doom WAD containing models, and an accompanying LUA script to determine how the prefab is to be used in-game.

# Types of Prefabs

There are three basic kinds of prefabs:
* **Edge prefabs** are wall and fence sections. They are typically 128-units tall and wide, and 16-units deep. (important to note, Oblige refers to a single 'grid space' as 'seeds' as per the glossary, and represents a space that is 128-units on that x and y-axis.)
* **Diagonal prefabs** are diagonal wall and fence sections.
* **Point prefabs** are various doodads that are placed directly on the floor, such as crates, pillars, and other freestanding decorative objectives. They are NOT actually placed on a seed, but instead on the corners of seeds. Point prefabs often have different sizes, and Oblige will attempt to place them wherever it fits based on a provided size. The lowest room in Oblige is 128 units tall. Taller point prefabs will not fit in rooms with ceilings lower than the actual designated height.
* **Seed prefabs** are prefabs that occupy especially designated sections of a map. Things such as lifts, stairs, doors (switch-locked and key-locked or otherwise), traps, and cages all fall under seed prefabs. Seed prefabs heavily rely on Oblige's shape grammer system.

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

Each prefab has its own LUA definitions that change how Oblige will treat this prefab. If you have a box.wad prefab, for example, your script file must be box.lua.

## Fields
* **file** - this field simply specifies which WAD is to be loaded. e.g. file = "decor/box.wad"
* **map** - specifies which map to use for this template.
* **prob** - the probability for this object to be spawned.
* **where** - specifies what kind of prefab this is and where it is to be placed. Options are stated as per above as follows: **edge, diagonal, seed, point** 
* **env** - specifies the kind of room this prefab should be in. Options are **cave, outdoor, building** with 'building' meaning interior. You can append a ! as a not-operator e.g. !cave means not in caves. Not declaring this field means having the prefab spawn in any type of room outdoor or not.
* **theme** - specifies what theme this prefab can be used in. The themes are **tech, urban, hell**. Much like the env field, you can use a not-operator as well. Not declaring this field means this prefab will spawn in all themes.
* **long**
* **deep**
* **height** - specifies the minimum height of the room this object can spawn in.
* **bound_z1** - the lower bound of this object's bounding box. With this, you can create objects that sink under the floor by having your prefab go below 0 on the z-axis.
* **bound_z2** - the upper bound of this object's bounding box. Same as bound_z1, you can extend your prefab into the cieling above. **As a note, your bound_z's usually would just start from 0 and and at the ceiling of your prefab**
* **[axis]_fit** - replacing [axis] with x, y, or z. This specifies how your prefab will be stretched into the location its in. Usually, only a z-fit is necessary. Options are **stretch, frame, {lower bound, upper bound}**.
* * **Stretch** means your prefab is literally rubberband-stretched from end-to-end.
* * **Frame** means your prefab will never be stretched, which means it won't spawn outside of strictly the specified **height**.
* * 