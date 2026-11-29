UStaticMeshComponent class contains a member called StaticMesh , and we can select the value for this member in the Details panel. With MeshComponent selected, in the Details panel, find Static Mesh and click the dropdown and select Shape_Sphere . You will see the sphere appear in the Blueprint Viewport .

Next, select the CameraBoom component in the Components panel. You will see the Spring Arm Component become visible in the Blueprint Viewport . If you hit the E key to enter Rotation Mode, you will find that rotating the spring arm results in the camera following, because it is attached to the socket at the end of the spring arm. Rotate the spring arm by 20 degrees as in the following image.

![](bbox=[0.302, 0.353, 0.697, 0.583])

**Figure 6.13: Spring Arm Component Rotated 20 Degrees**

Now from the Level Editor , press Play . Notice that we can see the sphere, and we are looking from the point of view of the camera, angled downward at 20 degrees.

# # Creating Functions for the Action and Axis Mappings

Now we are ready to create functions and bind them to action and axis mappings in order to move our Pawn. Recall that there are already action and axis mappings set up from the template project. We will now be using some of these, so let's open Project Settings once more and take a look. We won't be needing the ResetVR action