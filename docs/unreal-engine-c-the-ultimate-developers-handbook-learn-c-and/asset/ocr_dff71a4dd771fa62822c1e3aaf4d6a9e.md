has mountains in the distance or rolling green hills, the sky light will use this information to influence the appearance of the map.

![](bbox=[0.37, 0.145, 0.63, 0.285])

Figure 3.38: The Icon for a Sky Light

By default, the sky light is designed to construct the light from information captured from the scene. You can instead choose to use a cube map , an image designated to provide the lighting information used by the sky light.

We now have an understanding of the main types of lights used in Unreal Engine. A typical level has a directional light if it's in an outdoor setting. A sky light is also added to give additional lighting information to make the scene feel more realistic. Spot lights and point lights are added to scenes to illuminate the areas depending on the unique needs of the scene. A lamp may require a point light or a spot light to appear realistic and cast shadows by nearby objects.

It is important to understand the different light types and when to use them so that you can illuminate the level properly and draw the player's attention to the most important aspect of the game. You can come back to this section if you are unsure how to use lights in the different parts of the game while you are developing.

# Summary

We have learned about materials and how to create them and apply them to meshes in our game. We have learned about material instances and how they can be utilized to save development time by reusing properties of a parent material on numerous instances of that material. We have created parameters that we can change on our individual material instances. We have also seen that adding