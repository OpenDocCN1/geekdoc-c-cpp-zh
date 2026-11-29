+   6. Drag off of the white output execution pin on Event Blueprint Update Animation and search for “UpdateAnimationProperties.” Select our BlueprintCallable function.

![](bbox=[0.25, 0.17, 0.75, 0.31])

Figure 7.35: Calling Update Animation Properties in the Event Graph

Now, Update Animation Properties will be called each frame, and the C++ code we added to this function in MainAnimInstance.cpp will run, updating the MovementSpeed and bIsInAir variables.

Now we can access the information we need in order to provide logic to our State Machine so it knows when to transition between States. We will fill in this logic now.

# Providing Logic for the Transition Rules in the State Machine

Return to the AnimGraph in the Animation Blueprint, enter the Ground Locomotion State Machine, and hover your mouse cursor over the transition rule between the Idle and JogStart States. A window will popup that says Idle to JogStart and will show False , indicating that this transition rule will never succeed.

+   1. Double-click on the circle icon to enter the transition rule.

![](bbox=[0.35, 0.74, 0.65, 0.89])