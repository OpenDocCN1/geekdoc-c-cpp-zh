Now we can compile and see the 3D Widgets for our Patrol Point vectors and we can set them at various locations in the level. Drag each one to a desired location. Now the AI Character will patrol between the various points in the world.

If you press Play however, you will notice that the AI Character doesn't look quite right when running. It starts the running animation, but it doesn't continue to run while moving. We can see the reason for this if we return to the Content Browser and open the Chapter7 folder. Open MainAnim_BP. Click on the AnimGraph tab, then double-click the GroundLocomotion State Machine. Double-click on the transition rule between the Run and the JogStop States.

![](bbox=[0.23, 0.35, 0.77, 0.49])

Figure 12.19: Transition Rule Between Run and JogStop

Recall that we are checking the IsAccelerating Boolean value and only entering the transition if this value is false . For the MainCharacter class, this value is updated in MainAnimInstance.cpp , in the UpdateAnimationProperties function. In this function, we have the following lines:

```
if (Main)
{
    if (Main->GetCharacterMovement()-
    >GetCurrentAcceleration().Size() > 0)
    {
        bIsAccelerating = true;
    }
    else
    {
        bIsAccelerating = false;
    }
}
```