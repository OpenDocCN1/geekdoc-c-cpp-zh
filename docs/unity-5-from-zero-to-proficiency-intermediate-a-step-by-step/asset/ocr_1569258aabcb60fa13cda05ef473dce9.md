+   • We also declare a new ray called rayFromPlayer that will also be used for our ray casting.

+   • In the method Start, this camera is then initialized with the camera that is linked to the First-Person Controller.

Since the game, in this scene, will be using a First-Person view, the scene will be viewed through the eyes of the player; so we will cast a ray as if it was originating from the eyes of the player; since the scene is rendered through the camera attached to the First-Person controller, we will cast a ray from the middle of this lens (or the screen) and forward.

+   • You may just check that there is a camera attached to the First-Person Controller using the Inspector window: if you click on the object FPSController, you will see an object within called FirstPersonCharacter. If you click on this object (i.e., FirstPersonCharacter), and look at the Inspector window, you will see that, amongst other things, it includes a camera component.

![](bbox=[0.085, 0.375, 0.535, 0.575])

Figure 4-2: Checking the camera for the FPC

So again, this camera is linked to the object FirstPersonCharacter (and not the FPSController); this is really important because the script will be linked to the latter. If you were to add this script to the object FPSController instead, an error would occur because this object does not have a camera component.

+   • Let's further modify this script as follows.