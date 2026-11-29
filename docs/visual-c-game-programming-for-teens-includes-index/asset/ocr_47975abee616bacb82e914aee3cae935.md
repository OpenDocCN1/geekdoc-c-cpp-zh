# # CHAPTER 9

![](bbox=[0.595, 0.12, 0.905, 0.375])

# # GOING DEEPER INTO THE DUNGEON WITH PORTALS

Up to this point, we have learned quite a bit about creating a game world, and we just started to interact with the game world in the previous chapter. We need to bump it up a notch now by adding to both the editor and the game project the ability to create and use _portals_. A portal is an opening that connects two worlds or allows someone to cross over from one area into another. In terms of a tiled game world, we need a portal that will teleport the player to another location on the map, as well as specify a position on a _different_ level file entirely. Once the code to teleport to a new location on a map is understood, adding the ability to teleport to a new level is just a matter of loading that new level file with the `Level` class and then setting the scroll position to the target X,Y position. The level editor already has fields for portals built in to the tile structure, which we will learn to use in this chapter.

Here's what we'll cover in this chapter:

+   - Updating the level editor
+   - Level class modifications
+   - Teleporting to another dimension
+   - Looking for tile collisions