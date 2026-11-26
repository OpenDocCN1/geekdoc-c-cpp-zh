# # When Objects Collide

What You'll Learn in This Hour:

+   - Boundary collision detection
+   - Radial collision detection
+   - Assessing the damage

Thus far, we have learned a lot about drawing things on the small but high-resolution screen of WP7 devices. Drawing is only the first step in making a game. There must be some way for objects to interact, to affect each other during gameplay. This interaction usually involves bumping into each other, which might be a rocket hitting an alien ship, a soldier jumping on top of a crate, a plumber bonking an evil turtle, a blue hedgehog grabbing coins, a yellow mouth eating dots. The list goes on and on. In every case, there is a situation in which one sprite “touches” another, triggering some event. Detecting when that occurs is not automatic, not built into XNA. We have to write the code to detect sprite collisions on our own. XNA does provide a very easy-to-use method to help you do that, however. The focus of this hour is not just on detecting collisions, but on learning what to do afterward—collision handling or response.

# ## Boundary Collision Detection

The first type of collision test we’ll examine uses the boundaries of two rectangles for the test condition. Also called “bounding box” collision detection, this technique is simple and fast, which makes it ideal in situations in which a lot of objects are interacting on the screen at once. Not as precise as the radial technique (coming up next), boundary collision detection does return adequate results for a high-speed arcade game. Interestingly, this is also useful in a graphical user interface (GUI), comparing the boundary of the mouse cursor with GUI objects for highlighting and selection purposes. On the WP7, however, we can’t actually track mouse movement because a “mouse” does not even exist on Windows Phone, only touch points.