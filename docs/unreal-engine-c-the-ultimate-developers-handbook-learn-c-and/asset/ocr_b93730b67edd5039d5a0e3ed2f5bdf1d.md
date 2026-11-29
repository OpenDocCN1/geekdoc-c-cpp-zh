+   - Nav Modifier Volume : We learn about how we can add volumes that modify the Nav Mesh.
+   - Rebuilding Nav Mesh at Runtime : We learn how to set the Nav Mesh to rebuild at runtime to accommodate for moving geometry in the game.

By the end of this chapter, we will have created a working AI non-player character. Let’s get started!

# Finding the Path to an Actor

Unreal Engine contains built-in functions designed to make Artificial Intelligence easier. One of the most fundamental AI capabilities is finding a path from one location to another. This may seem relatively simple when you think about the path from one object to another being a straight line. However, when obstacles exist between the two objects, a straight line from one object to the other isn’t going to cut it. There needs to be a way for the path to go around the obstacle (otherwise the path would go straight through the obstacle). Algorithms designed to solve this problem are called **pathfinding algorithms** and they are well understood in computer science. Unreal Engine has pathfinding built-in and for game developers, finding a path from one object to another is as simple as understanding how to use these functions.

# Adding a Nav Mesh Bounds Volume

In order for pathfinding to work in Unreal Engine, a **Nav Mesh** must be added – a volume placed in the level to designate an area for AI navigation.

+   1. Add a Nav Mesh Bounds Volume to the level by going to the **Modes** panel and searching for “nav” and dragging in a **Nav Mesh Bounds Volume** .