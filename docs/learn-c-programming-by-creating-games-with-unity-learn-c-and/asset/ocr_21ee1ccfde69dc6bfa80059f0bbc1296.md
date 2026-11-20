![](bbox=[0.122, 0.078, 0.477, 0.246])

Figure 1-13: Creating a hierarchy between objects

We can also notice that all cubes are grouped under a “folder” (in Unity, this can be created as an empty object in the scene), which means that:

All four cubes are children of the object called
The object group_of_cubes is the parent of the four cubes.
If a transformation (i.e., scale or rotate) is applied to the parent (e.g., group of
cubes) it will also be applied to the children (i.e., Cube(3) and

To change the hierarchy of the scene and make some objects children of a particular object, we only need to drag these objects atop the parent object.

# The project view

This view includes and displays all the assets employed in your project
(and across scenes), including: audio files, textures, scripts (e.g., scripts
written in C#), materials, 3D models, scenes, or packages (i.e., zipped
resources for Unity). All these assets, once present in the Project view, can be
shared across scenes.

In other words, if we create a project and then a scene, and import assets
for the game, these assets will be available from any other scene within the
same project.

As for the Hierarchy view, built-in folders and search capabilities are
included to ease the management of all your assets.

By default, the Project view includes two windows divided vertically (left
and right columns). As illustrated on the next figure, the left window includes