Table 8-1 Differences between CGShading and CGGradient objects

| CGGradient | CGShading |
| :--- | :--- |
| Can use the same object to draw axial and radial gradients. | Need to create separate objects for axial and radial gradients. |
| Set the geometry of the gradient at drawing time. | Set the geometry of the gradient at object creation time. |
| Quartz calculates the colors for each point in the gradient. | You must supply a callback function that calculates the colors for each point in the gradient. |
| Easy to define more than two locations and colors. | Need to design your callback to use more than two locations and colors, so it takes a bit more work on your part. |

# Extending Color Beyond the End of a Gradient

When you create a gradient, you have the option of filling the space beyond the ends of the gradient with a solid color. Quartz uses the color defined at the boundary of the gradient as the fill color. You can extend beyond the start of a gradient, the end of a gradient, or both. You can apply the option to an axial or radial gradient created using either a CGShading object or a CGGradient object. Each type of object supplies constants you can use to set the extension option, as you’ll see in “Using a CGGradient Object” (page 110) and “Using a CGShading Object” (page 113).

Figure 8-7 shows an axial gradient that extends at both the starting and ending locations. The line in the figure shows the axis of the gradient you can see. As you can see, the fill colors correspond to the colors at the starting and ending points.

Figure 8-7 Extending an axial gradient

![](bbox=[0.172, 0.632, 0.59, 0.858])