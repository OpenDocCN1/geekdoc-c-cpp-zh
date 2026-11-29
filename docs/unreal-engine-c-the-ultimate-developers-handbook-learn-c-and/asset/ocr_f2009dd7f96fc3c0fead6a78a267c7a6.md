+   3. Change the Value property for the Constant node to 1.0 by making sure it is selected and entering 1.0 for the Value property in the Details panel.

+   4. Notice the change in the previewed material in the Viewport. Next to the Save and Browse icons in the tool bar, click on the Apply icon. This will apply the change to all meshes using this material in the world without saving the material.

+   5. Maneuver to the Level Editor and observe the change to the cube mesh in the world.

![](bbox=[0.333, 0.333, 0.656, 0.543])

Figure 3.17: Cube Colored with a Metallic Value of 1.0

Metallic objects reflect light differently than non-metallic objects. While you can pick a value from 0.0 to 1.0 for the metallic channel, only a value of 0.0 or 1.0 is typically chosen, and seldom a value in between. This is because in reality objects are either metallic or they aren't, and to a material which is partially metallic is not realistic. Now we won't examine the Specular channel.

# Specular

The Specular channel allows us to provide information regarding how shiny a material is. Specularity is typically a value between 0 and 1, with 0 resulting in no light reflectance and 1 reflecting the maximum amount of light.

Hold the ALT key while left-clicking on the output pin of the Constant node (or the input pin of the Metallic node) to break the connection.