The TT Games engine has various file types used for map loading. The following are supported by BrickBench:

* GSC (Game Scene): This file contains the map scene. This includes all rendering related objects, splines, culling portals, and others.
* TER (Terrain): This file contains all collision related objects. This includes terrain groups, infinite walls, and terrain platforms.
* GIZ (Gizmo): This file contains all gizmos for the map. Gizmos include most interactable objects, but do not include their graphical elements (the actual panel for GizPanel, textures for GizPickup, etc), as those are either in THINGS.GSC or in the map GSC file.
* AI2 (AI): This file contains data relating to AI characters, known in the engine as creatures. This includes their spawn locations, locators for use in script files, and the AI pathfinding mesh.
* TXT: This file contains various miscellaneous pieces of information about the map. It contains various values to pre-make storage for game objects, sets up cameras and doors, and creastes various objects that rely on data from multiple files.