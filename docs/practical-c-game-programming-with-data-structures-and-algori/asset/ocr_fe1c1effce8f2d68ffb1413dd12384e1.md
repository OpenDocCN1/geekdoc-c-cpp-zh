The steering process is used to control and adjust the NPC’s movement. One apparent outcome is that it prevents characters from overlapping with one another. Let’s explore how this process works in the next section.

# Steering for movement

Steering behaviors are widely used in games to manage the dynamic and smooth movement of characters, such as NPCs or vehicles. Typical steering behaviors include tasks such as seeking, fleeing, arriving, and wandering, where an AI character adapts its movement based on environmental factors or specific objectives.

To better understand how steering controls an NPC’s movement and maneuvering, we use Figure 9.5 to illustrate an example of an NPC avoiding overlapping with the player character:

![](bbox=[0.13, 0.37, 0.87, 0.57])

Figure 9.5 – An NPC steering move example

Let’s understand what’s going on in Figure 9.5, as follows:

+   1. a: Both the player and the NPC are moving at speeds Vp and Vn, respectively, and their paths intersect, leading to a potential collision.
+   2. b: When the player and NPC come close enough to block each other’s movement, a push-away velocity (Vpush) is applied to the NPC to resolve the obstruction.
+   3. c: The player continues moving along its path, while the NPC is pushed to the right to clear the way for the player. The push-away velocity (Vpush) remains applied to the NPC until it has completely moved away from the player.