appears right after the sequence of steps.

# First time through

In the initial state, p_enemies starts off as NULL; in other words, there are no enemies (we will always use NULL to indicate that we are at the end of the list)

+   1. A new ship, p_ship, is located—now we have an enemy that I call SHIP 1, which is not yet in the list of links—in the diagram, you can see that p_next_enemy has not yet been set, and points to unknown memory
+   2. The p_next_enemy field of SHIP 1 is set to point to the current list of enemies (which in this case is NULL)
+   3. Then p_enemies is updated to point to our newly created ship
+   4. Our function now returns p_ship to the caller for whatever use is needed, while p_enemies provides access to the entire list (which happens to be only a single element so far)

# Initial State

![](bbox=[0.142, 0.382, 0.471, 0.408])

# Step 1: Create ship

![](bbox=[0.142, 0.471, 0.801, 0.552])

# Steps 2 and 3: Update p_next_enemy and

![](bbox=[0.142, 0.602, 0.871, 0.692])

# Second time through

When we start going through the second time, p_enemies is pointing to the ship we just created

+   1. A new ship, p_ship, is allocated—now we have a second enemy, which again has a p_next_enemy that points to unknown memory
+   2. Next p_next_enemy is set to point to the current list of enemies, in this case the enemy that we created the first time through
+   3. Then p_enemies is updated to point to our newly created ship (it now points to the second ship, which points to the first ship)
+   4. Our function now returns p_ship to the caller for whatever use is needed, while p_enemies