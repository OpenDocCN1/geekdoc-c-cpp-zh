# Q&A

Q. When an object gets too close to the black hole, it is “sucked in” and goes into an orbit using the OrbitMovement class. Why?

A. Due to the way the “gravity” code affects acceleration, any sprite that goes through the center of the black hole will be flung off the screen at a high velocity. To keep this from happening, we simulate the object being captured by the black hole in a low orbit.

Q. What would happen if the other objects in the game influenced the black hole back, rather than just having the black hole exert gravity on everything?

A. For the simulation, masses are exaggerated, with the black hole having a much smaller mass than a real black hole would have. So if we apply the gravity acceleration code to the black hole from all other objects, the black hole will move around a bit, perhaps even go off the screen. Go ahead and try it for yourself!

# Workshop

# Quiz

+   1. What trig functions do we use to rotate an object at a fixed radius?
+   2. What are the XNA versions of these trig functions?
+   3. Which custom class in our state system will be used for primary gameplay?

# Answers

+   1. Sine and cosine
+   2. Math.Sin() and Math.Cos()
+   3. PlayingModule