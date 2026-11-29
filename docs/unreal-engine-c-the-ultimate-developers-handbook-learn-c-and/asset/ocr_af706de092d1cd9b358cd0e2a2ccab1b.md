object is traveling at constant speed, its acceleration is zero. But if the object is either speeding up or slowing down, its acceleration is non-zero. Thus, we want to make sure the Character is indeed slowing down while deciding whether or not to transition back into the Idle State.

Finally, we can tweak some parameters to make these animations look a bit more agile. Double-click the JogStart State to enter it and click on Jog_Fwd_Start . In the Details panel, under Settings , set the Start Position value to 0.32 . This will result in starting the animation 32% of the way into it, to shave off a small bit of time from the beginning of the animation. Enter the JogStop State and do the same for Jog_Fwd_Stop , except use a value of 0.6. These are things a developer can do if the animations don't look quite right as-is.

Now, with our code compiled, we can assign the MainAnim_BP Animation Blueprint to the Character. Open the MainCharacter_BP Blueprint, select Mesh and in the Details panel, in the Animation section, set Animation Mode to Use Animation Blueprint and set Anim Class to MainAnim_BP .

Enter the Level Editor and press Play and run around with the Character! The Character will play the correct animations for running and stopping.

Now, this would behave just fine if we didn't have the ability to move sideways with the A , D , Left , and Right keys. Notice while using these keys, the Character moves sideways, but the mesh continues to face the direction of the Camera. This is not ideal, so we will need a more sophisticated way to handle the MoveForward and MoveRight functions. Let's fix this now.

# Creating More Sophisticated MoveForward and MoveRight Functions

We have seen that we can use the mouse to control the rotation of the Controller. We would, however, like for the Character to be able to move in the direction of its own movement, regardless of the direction of the Controller, so we will make the following changes to our code.