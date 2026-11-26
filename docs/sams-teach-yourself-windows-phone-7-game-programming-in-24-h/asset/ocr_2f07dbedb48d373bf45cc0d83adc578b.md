# More Sprite Transforms: Rotation and Scaling

What You'll Learn in This Hour:

+   - Rotating a sprite
+   - Scaling a sprite

This hour continues the discussion of sprite transforms started in the preceding hour. We learned that a transform involves changing the properties of a game object so that it is altered in some way. In the context of graphics programming, a transform can be translation (movement), rotation, scaling, or any combination of the three. We also learned the difference between image rotation and position rotation, to prepare for this hour. Now we go beyond basic translation into the more complex transforms of rotation and scaling. The basic tenets of this hour (rotation and scaling) lead to very interesting, useful concepts, such as pointing toward a certain direction, and firing bullets, missiles, or other projectiles with the same angle as the ship or airplane that fired them. These are real, actual, applied techniques that you can use right away in your own games!

# Rotating a Sprite

XNA performs sprite rotation for us. That, in a nutshell, is the gist of this section on the subject. Digging into the trigonometry reveals that rotation calculations are in relation to the origin of the coordinate system at (0,0). It is possible to rotate a sprite the “hard way” by rotating each pixel of the sprite using the trigonometry functions sine() and cosine() (the way they were used in the previous hour to rotate planets around the sun in the Solar System Demo. The same basic principle is used to rotate a sprite, but it is done very quickly in XNA thanks to a very fast SpriteBatch.Draw() method that can handle rotation like a cinch.