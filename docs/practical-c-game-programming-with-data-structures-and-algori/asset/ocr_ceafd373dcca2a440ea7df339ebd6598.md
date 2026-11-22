```
if (currentAngle > 360) currentAngle -= 360;
DrawTexturePro(texture, sr, dr, origin, currentAngle, WHITE);
```

In the above code, we use the more advanced version of the texture drawing function DrawTexturePro(). This allows us to control the rotation of the texture and specify which region of the source texture needs to be used.

Since we want to keep the texture rotating, each frame's currentAngle is increased by 40* timeDiff. This is how we use the time difference between two consecutive frames to achieve a smooth rotation animation.

Of course, when the value of currentAngle is over 360 degrees, we need to trim the value within the valid range.

# Color blending

Color blending is a technique used in computer graphics to combine two colors (a source color and a destination color) to produce a final color, based on certain blending modes or operations. It is primarily used in 2D and 3D rendering to simulate various visual effects such as transparency, lighting, shadows, and more complex graphical styles like glowing, additive effects, or darkening.

In color blending, each pixel has a source color (usually from a texture or a graphic being drawn) and a destination color (typically the color of the pixel already on the screen). The final output color is determined by combining these two colors based on a specific blend operation. The basic components for a color blending operation are:

+   - Source color (SRC): The color of the pixel that is being drawn.
+   - Destination color (DST): The color of the pixel already present on the screen.
+   - Source alpha (SRC_ALPHA): The alpha (opacity) value of the source pixel, ranging from 0 (fully transparent) to 1 (fully opaque).
+   - Destination alpha (DST_ALPHA): The alpha value of the destination pixel.

The demo class ColorBlendingDemo demonstrates how to use color blending to simulate the different lighting cycles from dawn to dusk for a still image. The first thing is we will need a color or table in the following code snippet (defined as an array of Color dayToNightCycle), which contains 32 colors to represent the different times in a full dawn to dusk cycle. For any moment of the day, we can pick the color value from the array with the closest time to draw the image. This makes the final color of each pixel on the screen modulated by the color specified in the dayToNightCycle array.