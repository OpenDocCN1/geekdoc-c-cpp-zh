the float > float and NOT nodes are connected to the AND Boolean node, and the output from the AND Boolean is connected to the Can Enter Transition node, as shown in the following figure.

![](bbox=[0.226, 0.163, 0.773, 0.276])

# Figure 7.37: Transition Rule from the Idle State to the JogStart State

Now for the transition from the JogStart to the Run State, we want the transition to occur immediately, as soon as a certain fraction of the JogStart animation is complete.

+   6. We can configure this by clicking on the transition rule (single-click) and in the Details panel, under transition, checking the checkbox next to Automatic Rule Based on Sequence Player in State . In Blend Settings , set Duration to 0.8. Now at approximately 80% through the Jog_Fwd_Start animation, the animation will begin to fade into the Jog_Fwd animation, which we assigned in the Run State.

+   7. Now, for the transition rule between the Run and JogStop States, we wish to transition if we are no longer accelerating. Double-click on this transition rule, right-click and search for “is accelerating,” select Get Is Accelerating. Drag off of this node, type “not” and select NOT Boolean , then connect the NOT node’s output pin to Can Enter Transition .

![](bbox=[0.276, 0.723, 0.723, 0.803])

# Figure 7.38: Transition Rule from the Run State to the JogStop State

+   8. Now select the transition rule between JogStop and Idle (single-click), and in the Details panel under Transition , check the