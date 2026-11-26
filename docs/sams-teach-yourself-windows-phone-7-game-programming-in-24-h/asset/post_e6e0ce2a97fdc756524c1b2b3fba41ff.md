
changed from the center of the sprite, the boundary will return an incorrect result! Therefore, if you change the origin, it's up to you to take that into account when calculating boundaries. The Sprite class does not account for such changes. The calculation for the boundary might be done like so at this point:

```
int halfw = image.Width / 2;
int halfh = image.Height / 2;
return new Rectangle(
    (int)position.X - halfw,
    (int)position.Y - halfh,
    image.Width,
    image.Height);
```

## Accounting for Scaling

That should work nicely, all things being equal. But another important factor that must be considered is scaling. Has the scale been changed from 1.0, or full image size? If so, that will affect the boundary of the sprite, and we have to account for that or else false results will come back while the game is running, causing a sprite to collide when it clearly did not touch another sprite (due to scaling errors). When the boundary is calculated, not only the origin must be accounted for, but the scaling as well, which adds a bit of complexity to the Boundary() method. Not to worry, though—it's calculated by the method for us. Here is a new version that takes into account the scaling factor:

```
int halfw = (int)(((float)(image.Width / 2) * scaleV.X));
int halfh = (int)(((float)(image.Height / 2) * scaleV.Y));
return new Rectangle(
    (int)position.X - halfw,
    (int)position.Y - halfh,
    halfw * 2,
    halfh * 2);
```

What is happening in this code is that the width and height are each divided by two, and the scaling is multiplied by these halfw and halfh values to arrive at scaled dimensions, which are then multiplied by two to get the full width and height when returning the Rectangle.

## Sprite Class Changes

To simplify the code, we can add a new method to the Sprite class that will return the boundary of a sprite at its current location on the screen. While we're at it, it's time to give Sprite a new home in its own source code file. The new file will be called Sprite.cs. The namespace is a consideration, because the class needs a home. I propose just calling it GameLibrary, and in any program that uses Sprite, a simple using statement will import it.

The new version of this class includes the Boundary() method discussed earlier. An additional new method is also needed for debugging purposes. Every class has the capability to override the ToString() method and return any string value. We can override ToString() and have it return information about the sprite. This string can be logged to a text file if desired, but it is easier to just print it on the screen. The code in ToString() is quite messy due to all the formatting codes used, but the result looks nice when printed. It can be very helpful to add a ToString() to a custom class for this purpose, for quick debugging. For example, it is helpful to see the position and boundary of a sprite to verify whether collision is working correctly. See the demo coming up shortly to see an example of this in action. Our Sprite class, the source code for which is shown in Listing 10.1, sure has grown since its humble beginning!

## LISTING 10.1 Revised source code for the Sprite class.

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D Image;
    public Vector2 position;
    public Vector2 velocityLinear;
    public Color color;
    public float rotation;
    public Vector2 velocityAngular;
    public Vector2 scaleV;
    public Vector2 origin;
    public bool alive;
    public bool visible;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        Image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        velocityAngular = 0.0f;
        scaleV = new Vector2(1.0f);
        origin = Vector2.Zero;
        alive = true;
        visible = true;
    }

    public float scale
    {
        get { return scaleV.X; }
        set
        {
            scaleV.X = value;
            scaleV.Y = value;
        }
    }

    public bool Load(string assetName)
    {
        try
        {
            Image = p_content.Load<Texture2D>(assetName);
            origin = new Vector2(Image.Width / 2, Image.Height / 2);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        p_spriteBatch.Draw(Image, position, null, color, rotation,
            origin, scaleV, SpriteEffects.None, 0.0f);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation -= (float)Math.PI * 2;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2 - rotation;
    }

    public Rectangle Boundary()
    {
        int halfW = (int)(((float)(Image.Width / 2) * scaleV.X));
        int halfH = (int)(((float)(Image.Height / 2) * scaleV.Y));

        return new Rectangle(
            (int)position.X - halfW,
            (int)position.Y - halfH,
            halfW * 2,
            halfH * 2);
    }

    public override string ToString()
    {
        string s = "Texture {" + Image.Width.ToString() +
            "H: " + Image.Height.ToString() + "}" + "\n" +
            "Position {X: " + position.X.ToString("N2") + " Y: " +
            position.Y.ToString("N2") + "}\n" +
            "Lin Vel " + velocityLinear.ToString() + " \n" +
            "Ang Vel {" + velocityAngular.ToString("N2") + "}\n" +
            "Rotation " + rotation.ToString() + " \n" +
            "Radius " + radius.ToString() + " \n" +
            "Pivot " + origin.ToString() + " \n";
        Rectangle B = Boundary();
        s += "Boundary {X: " + B.X.ToString() + " Y: " +
            B.Y.ToString() + " W: " + B.Width.ToString() +
            " H: " + B.Height.ToString() + "\n";

        return s;
    }
}
```

> When animation support is added to the Sprite class, we will have to remember to update the Sprite.Boundary() method to take into account the width and height of a single frame rather than the width and height of the whole image as is currently being done. Frame animation is covered in Hour 14, "Sprite Frame Animation."

## Boundary Collision Demo

Let's put the new Sprite method to use in an example. This example has four asteroids moving across the screen, and our spaceship pilot must cross the asteroid belt without getting hit by an asteroid. This example is automated—there's no user input. So just watch it run this time. The source code is found in Listing 10.2, while Figure 10.2 shows a screenshot of the program running. When the ship collides with an asteroid, it simply stops until the asteroid goes on by. But to give the ship more survivability, additional intelligence code has to be added.

FIGURE 10.2 The ship tries to dodge asteroids as it crosses the asteroid field.

![](img/d41fcfb94f02022f7416ccf67661ae3f_150_0.png)

When the demo is completed later in the hour, it will also have dodging capability. If an asteroid is directly above or below the ship when a "grazing" collision occurs, the ship can simply stop to avoid being destroyed. But if an asteroid is coming from the left or right, destruction is imminent. When this happens, the pilot has to use emergency thrusters to quickly move forward to get out of the way of the asteroid. This is also automated, so again, just watch it run, as input is ignored. We'll start by just having the ship stop when a collision occurs, and add the capability to speed up in the section coming up on collision response.

Note that the using statements are included here just to show that GameLibrary must be included (the namespace containing the Sprite class), but they will again be omitted in future listings.

## LISTING 10.2 Source code for the boundary collision demo program.

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Audio;
using Microsoft.Xna.Framework.Content;
using Microsoft.Xna.Framework.GamerServices;
using Microsoft.Xna.Framework.Graphics;
using Microsoft.Xna.Framework.Input;
using Microsoft.Xna.Framework.Input.Touch;
using Microsoft.Xna.Framework.Media;
using GameLibrary;

namespace Bounding_Box_Collision
{
    public class Game1 : Microsoft.Xna.Framework.Game
    {
        GraphicsDeviceManager graphics;
        SpriteBatch spriteBatch;
        Random rand;
        Viewport screen;
        SpriteFont font;
        Sprite asteroid;
        Sprite ship;
        const float SHIP_VEL = -1.5f;
        int collisions = 0;
        int escapes = 0;

        public Game1()
        {
            graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
            TargetElapsedTime = TimeSpan.FromTicks(333333);
        }

        protected override void Initialize()
        {
            base.Initialize();
        }

        protected override void LoadContent()
        {
            spriteBatch = new SpriteBatch(GraphicsDevice);
            screen = GraphicsDevice.Viewport;
            rand = new Random();
            font = Content.Load<SpriteFont>("WascoSans");
```
