
```csharp
image1 = Content.Load<Texture2D>("sun");
image2 = Content.Load<Texture2D>("planet1");
image3 = Content.Load<Texture2D>("planet2");
image4 = Content.Load<Texture2D>("planet3");
image5 = Content.Load<Texture2D>("planet4");

position1 = new Vector2(100, 240-64);
position2 = new Vector2(300, 240-32);
position3 = new Vector2(400, 240-32);
position4 = new Vector2(500, 240-16);
position5 = new Vector2(600, 240-16);
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
        ButtonState.Pressed)
        this.Exit();

    base.Update(gameTime);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);

    spriteBatch.Begin();
    spriteBatch.Draw(image1, position1, Color.White);
    spriteBatch.Draw(image2, position2, Color.White);
    spriteBatch.Draw(image3, position3, Color.White);
    spriteBatch.Draw(image4, position4, Color.White);
    spriteBatch.Draw(image5, position5, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

## Running into Limits with Global Variables

The Many Bitmaps Demo program wasn't too difficult to deal with, was it? I mean, there were only five bitmaps to draw, so we needed five position variables. But what if there were 20, or 50, or 100? With so many game objects, it would be impossible to manage them all with global variables. Furthermore, that's bad programming style when there are better ways to do it. Obviously, I'm talking about arrays and collections. But not only is it a quantity issue with regard to the global variables, but if we want to add another property to each object, we're talking about adding another 20, 50, or 100 variables for that new property!

Let's rewrite the program using an array. Later in the hour, we'll work with a list, which is a container class, but for this next step, an array is a little easier to follow. Here is a new version using arrays. The new source code is found in Listing 6.2.

### LISTING 6.2 New source code for the program rewritten to more efficiently store the planet bitmaps and vectors in arrays.

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Texture2D[] images;
    Vector2[] positions;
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
        images = new Texture2D[5];
        images[0] = Content.Load<Texture2D>("sun");
        images[1] = Content.Load<Texture2D>("planet1");
        images[2] = Content.Load<Texture2D>("planet3");
        images[3] = Content.Load<Texture2D>("planet2");
        images[4] = Content.Load<Texture2D>("planet4");
        positions = new Vector2[5];
        positions[0] = new Vector2(100, 240-64);
        positions[1] = new Vector2(300, 240-32);
        positions[2] = new Vector2(400, 240-16);
        positions[3] = new Vector2(500, 240-16);
        positions[4] = new Vector2(600, 240-16);
    }
    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();
        base.Update(gameTime);
    }
    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();
        for (int n = 0; n < 5; n++)
        {
            spriteBatch.Draw(images[n], positions[n], Color.White);
        }
        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

As you examine the code in this version of the program, what stands out? I notice that in LoadContent(), the initialization code is actually a bit more complicated than it was previously, but the code in Draw() is shorter. We're not counting lines of code, but in Draw(), the for loop could accommodate 100 or 1,000 objects with the same amount of code. This is the most significant difference between this and the previous program—we now can handle any arbitrary number of objects.

We could shorten the code in LoadContent() even further by building the filename for each planet. The key is to make the asset names consistent. So, if we rename “sun” to “planet0”, then loading the assets becomes a simple for loop. Here is an improvement:

```csharp
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    images = new Texture2D[5];
    positions = new Vector2[5];
    for (int n = 0; n < 5; n++)
    {
        string filename = "planet" + n.ToString();
        images[n] = Content.Load<Texture2D>(filename);
    }

    positions[0] = new Vector2(100, 240 - 64);
    positions[1] = new Vector2(300, 240 - 32);
    positions[2] = new Vector2(400, 240 - 32);
    positions[3] = new Vector2(500, 240 - 16);
    positions[4] = new Vector2(600, 240 - 16);
}
```

The positions array must still be set manually due to the differences in the sizes of the planet images. But I think we could automate that as well by looking at the width and height of each image. The point is not just to make the code shorter, but to find ways to improve the code, make it more versatile, more reusable, and easier to modify. Using a consistent naming convention for asset files will go a long way toward that end.

## Creating a Simple Sprite Class

Now let's experiment with some code that actually does something interesting besides drawing fixed images. We'll start by creating a simple class to encapsulate a sprite, and then add some features to make the Sprite class useful. This will be a hands-on section where we build the Sprite class in stages. If you are an experienced programmer, you may skip this section.

### Creating the Sprite Class

Let's begin with a new project. The project type will be, as usual, Windows Phone (4.0), and the name is Sprite Demo. In the Game1.cs file, which is the main source code file for the game, we're going to add the new Sprite class to the top of the file, above the Game1 class. After a while, the Sprite class can be moved into its own file called Sprite.cs. I find this more convenient while working on a new class. See Listing 6.3 for the complete source code.

Classes do not need to be stored in unique source code files; that's a practice to keep a large project tidy and easier to maintain. But it is acceptable (and often practical) to define a new class inside an existing file. This is especially true when several classes are closely related and you want to better organize the project. The best practice, though, for large classes, is to define each class in its own file.

### LISTING 6.3 Source code for the new project with included Sprite class.

```csharp
public class Sprite
{
    public Texture2D image;
    public Vector2 position;
    public Color color;
}

public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport viewport;
    Sprite sun;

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

        //get screen dimensions
        viewport = GraphicsDevice.Viewport;

        //create sun sprite
        sun = new Sprite();
        sun.image = Content.Load<Texture2D>("sun");
        //center sun position on screen
        float x = (viewport.Width - sun.image.Width) / 2;
        float y = (viewport.Height - sun.image.Height) / 2;
        sun.position = new Vector2(x, y);

        //set color
        sun.color = Color.White;
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);

        spriteBatch.Begin();
        //draw the sun
        spriteBatch.Draw(sun.image, sun.position, sun.color);
        spriteBatch.End();

        base.Draw(gameTime);
    }
}
```

## By the Way

The code listings in this book omit the using statements at the beginning of every XNA project, as well as the namespace line and surrounding brackets, to focus on just the functional part of a program, only when that code is generated by Visual Studio. You should assume that those lines are _required_ to compile every example listed herein.
