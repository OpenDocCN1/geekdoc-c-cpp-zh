+   • Display the Animator window.

+   • In the Animator window, click on the state FOLLOW_PLAYER.

+   • Using the search field that is within the Project window, look for all animations in the Project by typing t:animation.

![](bbox=[0.12, 0.19, 0.85, 0.4])

Figure 5-27: Searching for all the animations included in the project

+   • You can then drag and drop the animation walking from the results to the empty field for the attribute Motion of the state FOLLOW_PLAYER. This is another simple way of selecting an animation for a particular state.

Last but not list, we will add a mechanism that makes the ray casting from the NPC a bit more efficient; this will consist in creating an empty object, adding this object as a child of the FPSCController, and using it as a target for the NPC when it casts rays to detect and follow the player.

+   • Please create an empty object and rename it playerMiddle.

+   • Add this object as a child of the object FPSCController.

+   • Change its position to (0, -0.67, 0).

Once this is done, we just need to modify our script:

+   • Please open the script ControlNPCFSM.

+   • Replace the line...

```
transform.LookAt(GameObject.Find("FPSCController").transform);
```

...with the following code (we just specify that we now look at the centre of the FPSCController, where the object playerMiddle has been added).