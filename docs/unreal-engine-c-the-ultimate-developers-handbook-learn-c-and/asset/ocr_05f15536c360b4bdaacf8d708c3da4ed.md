"show col" and several options will be visible. These are console commands.

![](bbox=[0.23, 0.14, 0.77, 0.28])

Figure 8.27: The Show Collision Console Command

Finish typing “show collision” and hit enter. Not only do we see the collision hull for the wide capsule, but for all objects, including our Character.

![](bbox=[0.23, 0.4, 0.77, 0.69])

Figure 8.28: Showing Collision at Runtime

Now we see the collision hull for the wide capsule, as well as the Collision Capsule for our Character and even the collision components in her Physics Asset. The Collision Capsule is used for handling the Character’s collision because its actual mesh consists of literally thousands of polygons. For the engine to calculate potential collisions for that many polygons, it would require so much computational power that it would slow the game down.