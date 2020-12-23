This is a quick reference to what the objects in the top bar and search area are:
* **Static render mesh** is used to identify parts of the viewable scene that cannot change.
* **Special objects** are rendered objects that can be moved. These are often used as a base to attach other objects to (eg. A PushBlock might attach itself to a special object to keep track of the block's position)
* **Splines** are a list of points in space, often representing a line, used for a variety of tasks. Some examples are for camera paths, vehicle paths in levels like Podrace, and to define
areas for doors. 
* **Terrain Group/Terrain Platform** refers to the mesh used for 3D collision. Each section is known as a **terrain group**. Each triangle in the terrain group can have special properties attached like
slipperiness, killplanes, etc. A collision mesh that moves is attached to a special object, and is known as a **terrain platform**.
* **Collision walls** are areas that represent an infinite vertical wall used for collision. These are always static.
* **Gizmos** are a broad category of objects that have some interactive behavior. Some examples are pickup coins, panels, and pushable blocks
* **Triggers** are boxes in space that can be used by scripts to define custom behavior, such as spawning enemies when the player enters an area.
* **Doors** represent transitions between and within levels. Each door has a door area that defines where the entry is, and a spline coming out that defines where the players are dropped off. In most cases in TCS, if a door has a different map as its target, an identically named door should exist in the other map, and the spline leading from that identical door in the other level (the door is usually located out of the boundaries of the map), will lead to where you end up after transitioning.
* **AI locators** are points in space that the AI can use in scripts as targets.
* **Creature spawns** are locations where creatures (enemies, friends, vehicles, etc) spawn when the level loads.
* **Portals** are used to define zones for rendering culling.

If you want more detail or to find where these objects are stored, please consult the documentation at (NOT DONE YET)