
## Scope and Clarity

This is how most classes begin life, with just some public properties that could have been equally well defined in a struct. In fact, if you just want to create a quick container for a few variables and don't want to deal with a class, go ahead and do it. Structures (defined as struct) can even have constructor methods to initialize their properties, as well as normal methods. But in a struct, there is no scope; everything is public. In contrast, everything in a class is private by default. This would work, for example:

```
struct Sprite
{
    Texture2D image;
    Vector2 position;
    Color color;
}
```

But one limitation with a struct is room for growth; with a class, we can make changes to scope (which means changing whether individual properties and methods are visible outside of the class). At this simplistic level, there's very little difference between a class and a struct. Some programmers differentiate between them by using structs only as property containers, with no methods, reserving methods only for defined classes. It's ultimately up to you!

An OOP (object-oriented programming) “purist” would demand that our image, position, and color properties be defined with private scope, and accessed via property methods. The difference between property variables and property methods is fuzzy in C#, whereas they are very clear-cut in a more highly precise language such as C++. Let’s see what the class will look like when the three variables (image, position, and color) are converted into private properties with public accessor methods.

```
public class Sprite2 //"good" OOP version
{
    Texture2D p_image;
    Vector2 p_position;
    Color p_color;

    public Texture2D p_image
    {
        get { return p_image; }
        set { p_image = value; }
    }
    public Vector2 position
    {
        get { return p_position; }
        set { p_position = value; }
    }
    public Color color
    {
        get { return p_color; }
        set { p_color = value; }
    }
}
```

### By the Way

In general, I prefer to not hide property variables (such as public Texture2D image in the Sprite class), because it just requires extra code to access the property later. This is, again, a matter of preference, and might be dependent on the coding standards of your team or employer. If it’s up to you, just focus on writing clean, tight code, and don’t worry about making your code “OOP safe” for others.

## Initializing the Sprite Class with a Constructor

Compared to the original Sprite class defined in Game1.cs, what do you think of the “safe” version (renamed to Sprite2 to avoid confusion)? The three variable names have had “p_” added (to reflect that they are now private in scope), and now in their place are three “properly defined” properties. Each property now has an accessor method (get) and a mutator method (set). If you prefer this more highly structured form of object-oriented C#, I encourage you to continue doing what works best for you. But for the sake of clarity, I will use the original version of Sprite with the simpler public access property variables.

Let’s give the Sprite class more capabilities. Currently, it’s just a container for three variables. A constructor is a method that runs automatically when an object is created at runtime with the new operator, for example:

```
Sprite sun = new Sprite();
```

The term Sprite(), with the parentheses, denotes a method—the default method since it requires no parameters. Here is ours:

```
public class Sprite
{
    public Texture2D image;
    public Vector2 position;
    public Color color;

    public Sprite()
    {
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }
}
```

Here, we have a new constructor that initializes the class's properties to some initial values. This is meant to avoid problems later if one forgets to initialize them manually. In our program now, since color is automatically set to Color.White, we no longer need to manually set it, which cleans up the code in LoadContent() a bit.

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);

    //get screen dimensions
    viewport = GraphicsDevice.Viewport;

    //create sun sprite
    sun = new Sprite();
    sun.image = Content.Load<Texture2D>("sun");

    //center sun sprite on screen
    float x = (viewport.Width - sun.image.Width) / 2;
    float y = (viewport.Height - sun.image.Height) / 2;
    sun.position = new Vector2(x, y);
}
```

## Writing Reusable Code with Abstraction

A usual goal for an important base game class like Sprite is to abstract the XNA code, at least somewhat, to make the class stand on its own as much as possible. This becomes a priority when you find yourself writing games on several platforms. Within the XNA family, we have Windows, Xbox 360, and Windows Phone. But on a larger scale, it's fairly common to port games to other systems. After you have rewritten your Sprite class a few times for different platforms (and even languages, whether we write it or not), you begin to see similarities among the different systems, and begin to take those similarities into account when writing game classes.

There are two aspects that I want to abstract in the Sprite class. First, there's loading the image. This occurs in LoadContent() when we simply expose the image property to Content.Load(). Second, there's drawing the sprite. This occurs in Draw(), also when we expose the image property. To properly abstract the class away from XNA, we need our own Load() and Draw() methods within Sprite itself. To do this, the Sprite class must have access to both ContentManager and SpriteBatch. We can do this by passing these necessary runtime objects to the Sprite class constructor. Listing 6.4 contains the new source code for the Sprite class.

### LISTING 6.4 Source code for the expanded Sprite class.

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Color color;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        color = Color.White;
    }

    public bool load(string assetName)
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
        p_spriteBatch.Draw(image, position, color);
    }
}
```

Putting our new changes into action (in Listing 6.5) reveals some very clean-looking code in LoadContent() and Draw(), with the output shown in Figure 6.2.

### LISTING 6.5 Modifications to the project to support the new Sprite features.

```
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    viewport = GraphicsDevice.Viewport;

    //create sun sprite
    sun = new Sprite(Content, spriteBatch);
    sun.Load("sun");

    //center sun sprite on screen
    float x = (viewport.Width - sun.image.Width) / 2;
    float y = (viewport.Height - sun.image.Height) / 2;
    sun.position = new Vector2(x, y);
}

protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();
    sun.Draw();
    spriteBatch.End();
    base.Draw(gameTime);
}
```

![](img/d41fcfb94f02022f7416ccf67661ae3f_99_0.png)

FIGURE 6.2 Demonstrating the Sprite class.

## Error Handling

The Sprite.Load() method has error handling built in via a try...catch block. Inside the try block is a call to Content.Load(). If the passed asset name is not found, XNA generates an exception error, as shown in Figure 6.3. We don't want the end user to ever see an exception error, and in a very large game project, it is fairly common for asset files to be renamed and generate errors like this—it's all part of the development process to track down and fix such common bugs.

To assist, the code in Sprite.Load() returns false if an asset is not found—rather than crashing with an exception error. The problem is, we can't exit on an error condition from within LoadContent(); XNA is just not in a state that will allow the program to terminate at that point. What we need to do is set a flag and look for it after LoadContent() is finished running.

I have an idea. What if we added a feature to display an optional error message in a pre-shutdown process in the game loop? All it needs to do is check for this error state and then print whatever is in the global errorMessage variable. The user would then read the message and manually shut down the program by closing the window. Let's just try it out; this won't be a permanent fixture in future chapters, but you may continue to use it if you want to. First, we need some new variables.
