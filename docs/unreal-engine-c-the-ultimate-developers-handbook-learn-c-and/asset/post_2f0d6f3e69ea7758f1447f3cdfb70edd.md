
- 6. Drag off of the white output execution pin on Event Blueprint Update Animation and search for “UpdateAnimationProperties.” Select our BlueprintCallable function.

![](img/a1b5599f48baeb859393ce93e4e978a5_270_0.png)

Figure 7.35: Calling Update Animation Properties in the Event Graph

Now, Update Animation Properties will be called each frame, and the C++ code we added to this function in MainAnimInstance.cpp will run, updating the MovementSpeed and bIsInAir variables.

Now we can access the information we need in order to provide logic to our State Machine so it knows when to transition between States. We will fill in this logic now.

## Providing Logic for the Transition Rules in the State Machine

Return to the AnimGraph in the Animation Blueprint, enter the Ground Locomotion State Machine, and hover your mouse cursor over the transition rule between the Idle and JogStart States. A window will popup that says Idle to JogStart and will show False, indicating that this transition rule will never succeed.

- 1. Double-click on the circle icon to enter the transition rule.

![](img/a1b5599f48baeb859393ce93e4e978a5_270_1.png)

Figure 7.36: The Transition Rule Between the Idle and JogStart States

- 2. From within the transition rule, right-click and search for “movement speed,” and select Get Movement Speed to get a node for the Movement Speed variable.

- 3. Do the same for “is in air.” These values are accessible because we provided these variables with the BlueprintReadOnly specifier in their UPROPERTY macros in MainAnimInstance.h.

- 4. Drag off of the Movement Speed's green output pin and search for the greater-than sign ( > ) and select float > float. This will create a node that takes two float inputs and returns a value of true if the first is greater than the second.

The green wire connected from Movement Speed to the first node will result in the value for Movement Speed being passed in as the first input. Leaving the second input blank will result in a default value of zero passed in, thus the node checks to see if Movement Speed is greater than zero, and returns true if it is, and false if it is not.

- 5. Drag off of the red output pin from Is In Air (remember, Boolean variables exposed to Blueprints will not show the prefixed “b” at the beginning of the name) and search for the logical NOT sign (!). Choose NOT Boolean.

This will create a NOT node, which takes a Boolean value as input and returns the opposite of that value as output. Thus if the Character is in the air, the value of Is In Air will be true and the NOT node will return false. Likewise, if the Character is not in the air (i.e. on the ground), the value of Is In Air will be false and the NOT node will return true. We only want to enter the transition from Idle to JogStart if both of these are true, i.e., Movement Speed is greater than zero and the Character is not in the air. We can achieve this with an AND Boolean node. Drag off of the red output pin from the float > float node, search for “and” and choose AND Boolean. This node will take two Boolean inputs and return true only if they are both true. If one or the other or both is false, the node will return false. Make sure both Boolean outputs from the float > float and NOT nodes are connected to the AND Boolean node, and the output from the AND Boolean is connected to the Can Enter Transition node, as shown in the following figure.

![](img/a1b5599f48baeb859393ce93e4e978a5_272_0.png)

Figure 7.37: Transition Rule from the Idle State to the JogStart State

Now for the transition from the JogStart to the Run State, we want the transition to occur immediately, as soon as a certain fraction of the JogStart animation is complete.

- 6. We can configure this by clicking on the transition rule (single-click) and in the Details panel, under transition, checking the checkbox next to Automatic Rule Based on Sequence Player in State. In Blend Settings, set Duration to 0.8. Now at approximately 80% through the Jog_Fwd_Start animation, the animation will begin to fade into the Jog_Fwd animation, which we assigned in the Run State.

- 7. Now, for the transition rule between the Run and JogStop States, we wish to transition if we are no longer accelerating. Double-click on this transition rule, right-click and search for “is accelerating,” select Get Is Accelerating. Drag off of this node, type “not” and select NOT Boolean, then connect the NOT node’s output pin to Can Enter Transition.

![](img/a1b5599f48baeb859393ce93e4e978a5_272_1.png)

Figure 7.38: Transition Rule from the Run State to the JogStop State

- 8. Now select the transition rule between JogStop and Idle (single-click), and in the Details panel under Transition, check the checkbox next to Automatic Rule Based on Sequence Player in State, and set the Duration under Blend Settings to 0.4. This will transition between States when the animation for Jog_Fwd_Stop is 40% complete. In addition, we want to make sure we are not accelerating, so hover your mouse over the border of the JogStop State, drag out and connect another arrow to the Idle State.

![](img/a1b5599f48baeb859393ce93e4e978a5_273_0.png)

Figure 7.39: A Second Transition Rule

Make sure you select the new transition rule icon you can be certain if the Automatic Rule Based on Sequence Player in State checkbox is unchecked in the Details panel.

- 9. For this second transition rule, double-click its circle icon, right-click and search for “is accelerating,” and select Get Is Accelerating, and connect it to Can Enter Transition, as in the following figure.

![](img/a1b5599f48baeb859393ce93e4e978a5_273_1.png)

Figure 7.40: Transition Rule between the JogStop State and the Idle State

You may be wondering why we would want to ensure that we are accelerating when transitioning from the JogStop to the Idle State. The truth is that the acceleration vector for an object will be non-zero if the object's velocity is changing. That's the definition of acceleration: the change in an object's velocity. So if an object is sitting still, or the object is traveling at constant speed, its acceleration is zero. But if the object is either speeding up or slowing down, its acceleration is non-zero. Thus, we want to make sure the Character is indeed slowing down while deciding whether or not to transition back into the Idle State.

Finally, we can tweak some parameters to make these animations look a bit more agile. Double-click the JogStart State to enter it and click on Jog_Fwd_Start. In the Details panel, under Settings, set the Start Position value to 0.32. This will result in starting the animation 32% of the way into it, to shave off a small bit of time from the beginning of the animation. Enter the JogStop State and do the same for Jog_Fwd_Stop, except use a value of 0.6. These are things a developer can do if the animations don't look quite right as-is.

Now, with our code compiled, we can assign the MainAnim_BP Animation Blueprint to the Character. Open the MainCharacter_BP Blueprint, select Mesh and in the Details panel, in the Animation section, set Animation Mode to Use Animation Blueprint and set Anim Class to MainAnim_BP.

Enter the Level Editor and press Play and run around with the Character! The Character will play the correct animations for running and stopping.

Now, this would behave just fine if we didn't have the ability to move sideways with the A, D, Left, and Right keys. Notice while using these keys, the Character moves sideways, but the mesh continues to face the direction of the Camera. This is not ideal, so we will need a more sophisticated way to handle the MoveForward and MoveRight functions. Let's fix this now.

## Creating More Sophisticated MoveForward and MoveRight Functions

We have seen that we can use the mouse to control the rotation of the Controller. We would, however, like for the Character to be able to move in the direction of its own movement, regardless of the direction of the Controller, so we will make the following changes to our code.
