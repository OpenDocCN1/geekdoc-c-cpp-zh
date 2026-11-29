# # Chapter 8 – Collision

In all video games, collision comes into play in some way. Whether you are bashing through walls, toppling towers, or hitting a baseball, objects will be colliding or overlapping with other objects, and when this happens, we will almost always want some sort of functionality to be triggered. In this chapter, we will cover how to detect when collision and overlap occurs in the game, and how to fire off our own code in response to it. Specifically, we will cover:

+   - Overlap Events : When objects are set to overlap with one another, we can create functions that will be called at the beginning of the overlap as well as at the end of the overlap.

+   - Hit Events : Some objects are not allowed to overlap. Instead, they will collide upon contact, and the physics engine will impart forces on these objects. This results in the objects bouncing off one another. When this happens, we can detect the collision and fire off code in response.

+   - Collision Presets : We have the option to determine exactly how certain objects behave in relation to one another. An object may be set to collide, overlap, or ignore others. Whether we wish for the object to behave the same toward all other objects or differently depending on properties of those objects, we must decide and configure it to do so.

+   - Collision Hulls : Objects that are intended to collide with others have collision hulls , or geometry designed to handle collision. We will learn how to see the collision hulls for meshes, and if they have none, we will learn how to add them.

# ## Working with Overlap Events

Overlap Events are used for many things in games. In a racing game, the first person to cross the finish line wins. An overlap volume is the perfect way to determine who gets there first. As soon as the leading