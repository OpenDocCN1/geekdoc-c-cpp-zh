# HOUR 22

# # The Physics of Gravity

What You'll Learn in This Hour:

+   > Simulating gravity
+   > Escape velocity
+   > Calculating “gravity”
+   > The Gravity Demo

This hour digs into some trigonometry again in order to explore the fascinating subject of game physics. Although the overall topic is broad, we will focus solely on the calculations for computing one effect of gravity on two massive objects. This hour, along with the preceding one, is developing code and concepts that will be used in sample game that will be completed by Hour 24. The gameplay will involve simulating the construction of a Hawking radiation reactor. The theory proposed by Stephen Hawking states that black holes emit a small amount of radiation from the poles of a black hole. The game will involve shooting energy satellites into orbit around the black hole with the goal of establishing a stable orbit. While satellites are orbiting, they are gathering energy and beaming it back to the player’s ship, like a solar power satellite, but the energy is beamed away from the black hole toward the ship where it is gathered. It’s a simple concept for a game, with simple rules, but the gameplay should be fun.

# ## Simulating Gravity

Gravity is an interesting phenomenon of physics. Every moment of every day, you are literally falling inward toward the center of the earth. The surface of the earth keeps you from falling farther, but the same force that causes a person parachuting out of an airplane to fall downward, which is the same force that causes satellites in orbit to gradually lose position and require constant adjustments, causes you to fall downward at every moment. It actually takes quite a bit of energy to stand up against the force of the earth’s gravity. Fortunately, a human body is relatively