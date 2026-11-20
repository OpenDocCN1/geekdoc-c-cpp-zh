With our first block of code we'll use a check to see if there is a human or a zombie component attached to the game object in the allObjects array. To confirm the component, use a null check for !isHuman and isZombie. We've used this method to find specific game objects before where we had zombies searching for humans. However, we have to check how they are different, yet actually quite similar.

# 6.17.4.1 Breakpoint, Observing Inheritance

To observe how class inheritance and casting behaves add a breakpoint. To look at what was added to the zombies ArrayList we'll have to add a break point to the point after it's been filled. The importance of learning how to use breakpoints to debug code is difficult to fully express. Hours can be wasted searching for a bug that could easily be found by stepping through code.

![](bbox=[0.1, 0.3, 0.88, 0.58])

To observe something easily overlooked, we'll add the breakpoint to where zombie array list is used. For the debugger in Visual Studio to work, have Unity up and running in the background where Scene has the script with the added breakpoint.

![](bbox=[0.25, 0.68, 0.75, 0.72])

Click the Attach to Unity button and wait for Visual Studio to make the connection to Unity. After a moment, Visual Studio will build the source code and indicate it's ready for the Scene to start playing in editor. In the Unity Editor, press the Pause button before pressing the Play button. Starting the game paused will ensure that we catch the first update loop of the scene. If we haven't hit the breakpoint, then Unity will wait for the step button to be pressed.

![](bbox=[0.4, 0.83, 0.6, 0.87])

The third button will step Unity a single update cycle at a time. Visual Studio's debugger should catch the update of the zombie ArrayList.