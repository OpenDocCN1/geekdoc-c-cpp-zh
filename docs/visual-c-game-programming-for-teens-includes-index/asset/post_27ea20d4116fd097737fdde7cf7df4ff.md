
p_pb.Parent = p_frm;
p_pb.Dock = DockStyle.Fill;
p_pb.BackColor = Color.Black;

//create graphics device
p_surface = new Bitmap(p_frm.Size.Width, p_frm.Size.Height);
p_pb.Image = p_surface;
p_device = Graphics.FromImage(p_surface);
}

## Game Class Destructor

The destructor method is called automatically when the object is about to be deleted from memory (i.e., destroyed). In C#, or, more specifically, in .NET, the name of the destructor is Finalize(), but we create a sub-class destructor using the tilde character (~) followed by the class name. So, if our class name is Game, then the destructor method will be ~Game(). In this method, we again send a message sent to the output console using System.Diagnostics.Trace.WriteLine(). Feel free to use Trace any time you need to see debugging information, as it will be sent to the output window. Note that p_frm is not disposed—leave that alone as it is just a reference to the actual form.

```
~Game()
{
    Trace.WriteLine("Game class destructor");
    p_device.Dispose();
    p_surface.Dispose();
    p_pb.Dispose();
}
```

## Bitmap Loading

Our first reusable method for the Game class is LoadBitmap:

```
public Bitmap LoadBitmap(string filename)
{
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(filename);
    }
    catch (Exception ex) { }
    return bmp;
}
```

## Game Updates

We probably will not need an Update() function at this early stage but it’s here as an option should you wish to use it to update the PictureBox any time drawing occurs on the “device.” In due time, this function will be expanded to do quite a bit more than its meager one line of code currently shows. Also shown here is a Property called Device. A Property allows us to write code that looks like just a simple class property is being used (like p_device), when in fact a function call occurs.

```
public Graphics Device
{
    get { return p_device; }
}

public void Update()
{
    //refresh the drawing surface
    p_pb.Image = p_surface;
}
```

So, for example, if we want to get the value returned by the Device property, we can do that like so:

```
Graphics G = game.Device;
```

Note that I did not include parentheses at the end of Device. That’s because it is not treated as a method, even though we are able to do something with the data before returning it. The key to a property is its get and set members. Since I did not want anyone to modify the p_device variable from outside the class, I have made the property read-only by using a get without a corresponding set member. If I did want to make p_device writable, I would use a set member.

Properties are really helpful because they allow us to protect data in the class! You can prevent changes to a variable by making sure the change value is in a valid range before allowing the change—so in that sense, a property is like a “variable with benefits.”

## Framework Demo

The code in this Framework demo program produces pretty much the same output as what we’ve seen earlier in the chapter (drawing a purple planet). The difference is, thanks to the new Game class, the source code is *much*, much shorter! Take a look.

```
using System;
using System.Drawing;
using System.Windows.Forms;

public partial class Form1 : Form
{
    public Game game;
    public Bitmap planet;

    public Form1()
    {
        InitializeComponent();
    }

    private void Form1_Load(object sender, EventArgs e)
    {
        // set up the form
        this.Text = "Framework Demo";

        //create game object
        game = new Game(this, 600, 500);

        // load bitmap
        planet = game.LoadBitmap("planet.bmp");
        if (planet == null)
        {
            MessageBox.Show("Error loading planet.bmp");
            Environment.Exit(0);
        }

        //draw the bitmap
        game.Device.DrawImage(planet, 10, 10);
        game.Device.DrawImage(planet, 400, 10, 100, 100);
        game.Update();
    }
    private void Form1_FormClosed(object sender, FormClosedEventArgs e)
    {
        //delete game object
        game = null;
    }
}
```

Eliminating any reusable source code by moving it into a support file is like reducing a mathematical formula, rendering the new formula more *powerful* than it was before. Any code that does *not* have to be written increases your productivity as a programmer. So, look for every opportunity to cleanly and effectively recycle code, but don't reduce just for the sake of code reuse—make sure you keep variables and functions together that belong together and don't mish-mash them all together.

## LEVEL UP!

This chapter gave us the ability to create a rendering system in code and bypass the Form Designer by creating controls at runtime instead of design time. Using this technique, we created a PictureBox for use in rendering. We also learned how to work with bitmaps and manipulate them in interesting ways that will be very useful in a game. We have now learned enough about 2D graphics programming to begin working with sprites in the next chapter!

## CHAPTER 3

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_67_0.png)

## SPRITES AND REAL-TIME ANIMATION

This chapter will show how to create a sprite using the code developed in the previous chapter for working with bitmaps. We have a lot of ground to cover here, and we’ll be going through it thoroughly because this is the foundation of the Dungeon Crawler game. You will finish this chapter with a solid grasp of sprite programming knowledge, with the ability to load a sprite sheet and draw a sprite with timed animation. Because we want a sprite to draw transparently over any background image in a game, we’ll also learn how to work with an alpha channel in a bitmap image to render an image with transparency. This chapter moves along at a pretty good clip, so you don’t want to skip ahead or you might miss some important detail.

Here’s what we’ll cover in this chapter:

- What is a sprite?
- Sprite animation theory
- Creating a `Sprite` class
- Improving the `Game` class
- Adding a real-time game loop
- Gameplay functions

## WHAT IS A SPRITE?

The first question that often arises when the discussion of sprites comes up is, “What is a sprite?” To answer this question simply, a sprite is a small, transparent, animated game object that usually moves on the screen and interacts with other sprites. You might have trees or rocks or buildings in your game that don’t move at all, but because those objects are loaded from a bitmap file when the game starts running, and drawn in the game separately from the background, it is reasonable to call them sprites. There are two basic types of sprites. One type of sprite is the “normal” sprite that I just described, which I refer to as a dynamic sprite. This type of sprite is often called an actor in game design theory. The other type of sprite might be called a static sprite; it is the sort that doesn’t move or animate. A static sprite is used for scenery or objects that the player uses (such as items that might be picked up in the game world). This type of sprite is often called a prop.

## Definition

> A sprite is a small, transparent, animated game object that usually moves on the screen and interacts with other sprites. There are two types of sprites: actors and props.

I’m going to treat any game entity that is loaded and drawn separately from the background as a sprite. So, I might have a whole house, which normally would be considered part of the background, as a sprite. I use that concept in the sample program later in this chapter.

Figure 3.1 shows an example sprite of a dragon. The sprite is really just the detailed pixels that you see at the center of the image, showing the dragon flying. The sprite itself only takes up about half of the actual size of the image because the computer only sees sprites in the shape of a rectangle. It is physically impossible to even store a sprite without the rectangular boundary because bitmap images are themselves rectangular. The real problem with a sprite is what to do about all the transparent pixels that should not be shown when the image is displayed on the screen (or rather, on the back buffer surface).

The amateur game programmer will try to draw a sprite using two loops that go through each pixel of the sprite’s bitmap image, drawing only the solid pixels. Here is some pseudo-code for how one might do this:
