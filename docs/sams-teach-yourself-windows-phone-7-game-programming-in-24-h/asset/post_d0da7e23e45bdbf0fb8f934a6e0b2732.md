
![](img/d41fcfb94f02022f7416ccf67661ae3f_121_0.png)

**FIGURE 8.5** The sprite now rotates correctly, with the origin set to the center of the image.

## Sprite Rotation Demo

For this rotation demo, we will use user input to rotate the sprite either right or left, depending on where the screen is touched, on the right side or left side of the screen. The second screenshot of this demo is shown in Figure 8.5, referenced earlier. Now the sprite is centered on the screen and rotating from the center. Listing 8.2 contains the source code for the test program.

### LISTING 8.2 Test program for the new rotation capability of our Sprite class.

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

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

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width/2, screen.Height/2);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();

        //look at all touch points (usually 1)
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.velocityAngular = 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.velocityAngular = -0.05f;
        }

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);
        spriteBatch.Begin();

        ship.Rotate();
        ship.Draw();

        string text = "Rotation: " + ship.rotation.ToString("N4");
        Vector2 size = font.MeasureString(text);
        float x = (screen.Width - size.X) / 2;
        spriteBatch.DrawString(font, text, new Vector2(x, 440), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## Scaling a Sprite

Sprite scaling is also handled by SpriteBatch.Draw(), but it doesn't hurt to learn a little bit about how scaling happens. Like rotation, scaling occurs in relation to the origin of the Cartesian coordinate system, used for many trigonometry functions, although the most common we use in game programming are sine() and cosine(). Figure 8.6 shows a before-and-after result of an object (represented with just two points, which might be a line). The points are scaled by a factor of 0.5 (50%), resulting in the new positions shown.

![](img/d41fcfb94f02022f7416ccf67661ae3f_123_0.png)

In our previous example on rotation, the scale factor was hard-coded in the Sprite.Draw() method like so:

```csharp
public void Draw()
{
    Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
    float scale = 1.0f;
    p_spriteBatch.Draw(image, position, null, color, rotation,
        origin, scale, SpriteEffects.None, 0.0f);
}
```

We need to delete this out of Draw() and add a new variable to the class's public declaration, with a new initializer in the constructor.

```csharp
private ContentManager p_content;
private SpriteBatch p_spriteBatch;
public Texture2D image;
public Vector2 position;
public Vector2 velocityLinear;
public float rotation;
public float rotationVelocity;
public float rotationAngular;
public Vector2 scale;
public Sprite(ContentManager content, SpriteBatch spriteBatch)
{
    p_content = content;
    p_spriteBatch = spriteBatch;
    image = null;
    position = Vector2.Zero;
    velocityLinear = Vector2.Zero;
    color = Color.White;
    rotation = 0.0f;
    velocityAngular = 0.0f;
    scale = new Vector2(1.0f);
}
```

The scale variable is no longer just a mere float, but has been upgraded to a Vector2. This will allow us to scale the sprite horizontally and vertically at different rates, if desired. This can be annoying, however. Every time you need to change the scale value, a Vector2 has to be set. I would much rather just set the scale as a float by default, and have the option of setting the scale individually for the horizontal or vertical axes. This is not because setting a Vector2 is time-consuming, but because the scale will most often be uniform on both axes. We want the most often-used properties and methods to reflect the most common need, not unusual needs.

We need to rename the scale variable to scaleV, and add a new property called scale. After making the modification, scaleV is initialized in the constructor, which sets both the X and the Y values. Anytime Sprite.scale is changed, both the X and the Y properties are changed.

```csharp
scaleV = new Vector2(1.0f);
```

The new scale property looks like this:

```csharp
public float scale
{
    get { return scaleV.X; }
    set {
        scaleV.X = value;
        scaleV.Y = value;
    }
}
```

In the Sprite Scaling Demo coming up shortly, we can scale the sprite very large or very small by simply modifying the Sprite.Draw() method to use Sprite.scaleV (which is a Vector2). It is also now possible to scale the width and height of a sprite. See Figure 8.7.

We're not going to add a scale velocity because that is so rarely needed that if the need does arise, it can be done with a global variable outside of the Sprite class. Or you can go ahead and add that capability to your version of the Sprite class if you want! In fact, let's see the complete new version of the Sprite class (in Listing 8.3), just to be thorough, since that was a lot of new information to sort out.

![](img/d41fcfb94f02022f7416ccf67661ae3f_125_0.png)

FIGURE 8.7 Scaling a sprite up to 5x the normal size.

### LISTING 8.3 Source code for the updated Sprite class with new scaling abilities.

```csharp
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocityLinear = Vector2.Zero;
    public float rotation;
    public float rotationVelocity;
    public float rotationAngular;
    public Vector2 scaleV;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        rotationAngular = 0.0f;
        scaleV = new Vector2(1.0f);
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
            image = p_content.Load<Texture2D>(assetName);
        }
        catch (Exception) { return false; }
        return true;
    }

    public void Draw()
    {
        Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
        p_spriteBatch.Draw(image, position, null, color, rotation,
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
            rotation = (float)Math.PI * 2;
    }
}
```

The complete Sprite Scaling Demo is found in Listing 8.4. A view of the program with the scale set very small is shown in Figure 8.8.

FIGURE 8.8 Scaling a sprite down to 10% of normal size.

![](img/d41fcfb94f02022f7416ccf67661ae3f_126_0.png)

### LISTING 8.4 Source code for the updated Sprite class with new scaling abilities.

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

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

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width / 2, screen.Height / 2);

        //rotate the sprite to the right
        ship.rotation = MathHelper.ToRadians(90.0f);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.scale += 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.scale -= 0.05f;
        }

        //keep the scaling within limits
}
```
