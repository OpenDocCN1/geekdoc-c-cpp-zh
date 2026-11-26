# # Q&A

Q. How does the black hole sprite seem to "shimmer" over the background stars?
A. The PNG file has an alpha channel, and the whole image is partially translucent.

Q. When the ship gets pulled into the black hole, what should happen to it?
A. That is the end of the game, but we haven't added such "polish" to the game yet.

# # Workshop

# # Quiz

+   1. What is the name of the method that causes two objects to affect each other's acceleration and velocity (that is, "gravity")? Note: This method was developed in the previous hour, and used in this hour.
+   2. What type of variable is objects?
+   3. What collision function is used to detect when an object falls into the black hole?

# # Answers

+   1. MassiveObject.Attract()
+   2. List<MassiveObject>
+   3. RadialCollision()

# # Exercises

Experiment with the mass values for the objects in the simulation to see what happens. Does more mass increase the acceleration of an object? What happens if you increase the mass of the black hole to a gigantic number like one million?