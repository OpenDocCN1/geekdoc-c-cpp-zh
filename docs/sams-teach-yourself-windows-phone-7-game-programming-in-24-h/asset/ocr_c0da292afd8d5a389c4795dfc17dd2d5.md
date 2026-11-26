# # HOUR 21

# # Finite State Gameplay

What You'll Learn in This Hour:

+   - Finite state gameplay
+   - Finite state theory
+   - State-driven game entity behavior
+   - Adaptive states: rudimentary A.I.
+   - Testing game state

This hour begins work on the first stage of a sample game that will demonstrate all the concepts covered up to this point in the book. The first stage of the game will see the game screens developed and displayed based on the current state, as well as early state-based behaviors for gameplay objects. The game is an interesting take on the space theme we've been using all along. There will be a black hole and gameplay will revolve around it—literally!

# ## Finite State Gameplay in Theory

Finite state refers to a condition that will have a limited number of possible values. The age of a person is a finite state value range from 0 to around 80, with no exceptions. To ensure that an age does not exceed the bounds, the actual limits must be used, not just the most common limits. So, age really should be 0 to 120, because even today there are a few people still alive who were born in the nineteenth century. Let's study finite state theory and then write some sample code to see how well it works in a game.

# ## Finite State Theory

The speed of a car is a finite state range from 0 to around 100. But what if we're dealing with a sports car? In that case, the speed might go up to 200 or more (the