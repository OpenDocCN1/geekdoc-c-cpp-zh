There's a great tutorial lesson on all the functions of trigonometry on Wikipedia here: http://en.wikipedia.org/wiki/Trigonometric_functions.

# # Apache Helicopter Demo

The example for this section is included in the hour resource files, so you may open the project while studying the code in Listing 9.2. This demo draws a small sprite of an Apache helicopter firing bullets at whatever angle it is facing. Touching the top of the screen will cause the chopper's nose to rotate upward. Likewise, touching the bottom of the screen will rotate the chopper's nose downward. Touching the center of the screen will cause the chopper to fire its bullets in its current facing angle. Figure 9.3 shows the program running, and it looks almost like the start of a game! It could be, with a little work! As we continue to improve the Sprite class, the source code for our example programs continue to shrink!

Did you Know?

![](bbox=[0.14, 0.42, 0.72, 0.65])

**FIGURE 9.3** The Apache helicopter demo.

# ## LISTING 9.2 Source code to the Apache helicopter demo utilizing the improved Sprite class.

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite chopper;
    Texture2D bullets;
    Sprite[] bullet;
    float rotation;
}
public Game1()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
```