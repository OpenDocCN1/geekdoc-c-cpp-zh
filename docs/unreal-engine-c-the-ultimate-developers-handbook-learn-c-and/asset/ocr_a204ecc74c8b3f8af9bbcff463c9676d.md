Loco . Next, right-click on the graph and type “State Machine” and select Add New State Machine to create a new State Machine. Rename it Locomotion . Double-click this new State Machine to enter it.

+   2. Create new States according to the following figure:

![](bbox=[0.26, 0.23, 0.73, 0.45])

Figure 7.41: New States in the Locomotion State Machine

+   3. We will use this State Machine to determine when the Character should play jumping animations. For the transition rule between the Idle/Jogs State and the Jumps State, we will simply need to check the IsInAir Boolean variable. Double-click this transition rule, right-click in the graph and search for “IsInAir” and select Get Is In Air . Connect the pin to Can Enter Transition .

![](bbox=[0.33, 0.66, 0.66, 0.72])

Figure 7.42: Transition Rule Between the Idle/Jogs State and the Jump State

+   4. For the transition rule between Jumps and Jump/Land , we will simply check if the Is In Air variable is false, using the NOT Boolean node. Double-click this transition rule to enter it, and get the Is In Air Variable . Create a NOT Boolean node and plug Is In Air into it, then connect it to Can Enter Transition .