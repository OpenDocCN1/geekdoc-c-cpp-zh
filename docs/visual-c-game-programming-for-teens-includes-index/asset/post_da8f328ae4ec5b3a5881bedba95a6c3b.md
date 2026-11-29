
```csharp
return bmp;
}

public void DrawBitmap(ref Bitmap bmp, float x, float y)
{
    p_device.DrawImageUnscaled(bmp, (int)x, (int)y);
}

public void DrawBitmap(ref Bitmap bmp, float x, float y, int width,
    int height)
{
    p_device.DrawImageUnscaled(bmp, (int)x, (int)y, width, height);
}

public void DrawBitmap(ref Bitmap bmp, Point pos)
{
    p_device.DrawImageUnscaled(bmp, pos);
}

public void DrawBitmap(ref Bitmap bmp, Point pos, Size size)
{
    p_device.DrawImageUnscaled(bmp, pos.X, pos.Y, size.Width,
    size.Height);
}
}
}
```

## Form1 Source Code

The Form source code will be on the short side because its job is now only to pass control to the Main() method and pass along events to the gameplay methods. This code is found in the Form1.cs file in the project. Note that each event calls only one method, and we haven't seen them before. The main gameplay code will also be located in the Form1.cs file.

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Sprite_Demo
{
    public partial class Form1 : Form
    {
        private bool p_gameOver = false;
        private int p_startTime = 0;
        private int p_currentTime = 0;
        public Game game;
        public Bitmap dragonImage;
        public Sprite dragonSprite;
        public Bitmap grass;
        public int frameCount = 0;
        public int frameTimer = 0;
        public float frameRate = 0;
        public PointF velocity;
        public int direction = 2;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            Main();
        }

        private void Form1_KeyDown(object sender, KeyEventArgs e)
        {
            Game_KeyPressed(e.KeyCode);
        }

        private void Form1_FormClosed(object sender, FormClosedEventArgs e)
        {
            Shutdown();
        }
    }
}
```

## Adding a Real-Time Game Loop

As you'll recall, in past chapters we used a Timer control to make things happen. In those cases, the Timer was sort of the engine for the program, causing something to happen automatically. Otherwise, the only thing we can do in our code is respond to events from the controls on a Form. The Timer control works pretty well for this, but we need to dig a bit deeper to get more performance out of our code, and to do that we have to use our own timed loop. The function below is called Main(), which makes it somewhat resemble the main() function of a C++ program, or the WinMain() function of a Windows program. Before the While loop gets started, we create the game object and call Game_Init(), which is sort of the gameplay loading function where you can load game assets before the timed loop begins. After the loop exits, then the gameplay function Game_End() is called, followed by End.

```csharp
public void Main()
{
    Form form = (Form)this;
    game = new Game(ref form, 800, 600);

    //load and initialize game assets
    Game_Init();

    while (!p_gameOver)
    {
        //update timer
        p_currentTime = Environment.TickCount;

        //let gameplay code update
        Game_Update(p_currentTime - p_startTime);

        //refresh at 60 FPS
        if (p_currentTime > p_startTime + 16)
        {
            //update timing
            p_startTime = p_currentTime;

            //let gameplay code draw
            Game_Draw();
        }

        //give the form some cycles
        Application.DoEvents();

        //let the game object update
        game.Update();

        frameCount += 1;
        if (p_currentTime > frameTimer + 1000)
        {
            frameTimer = p_currentTime;
            frameRate = frameCount;
            frameCount = 0;
        }
    }

    //free memory and shut down
    Game_End();
    Application.Exit();
}
```

Calling the Shutdown() function from anywhere in the program causes it to end. No other code is needed besides setting p_gameOver to true, because that variable controls the real-time game loop, and when that ends, then two things will happen: 1) Game_End() is called, allowing the gameplay code to clean up; 2) Application.Exit() is called, which closes the program.

```csharp
public void Shutdown()
{
    p_gameOver = true;
}
```

## Gameplay Functions

We're continuing to work on the Form1.cs source code file, now moving into the gameplay methods. I call them by that name because the Main() method and everything else might be thought of as the game engine code, and now we're dealing with just gameplay code (that is, code that directly interacts with the player). While the engine code seldom changes, the gameplay code changes frequently and certainly will be different from one game to the next. There is no rule that we must use these particular method names—you are welcome to change them if you wish.

- 1. The first method to run is Game_Init(), and this is where you can load game assets.
- 2. The Game_Update() method is called repeatedly in the untimed portion of the game loop, so it will be running code as fast as the processor can handle it.
- 3. The Game_Draw() method is called from the timed portion of the game loop, running at 60 FPS.
- 4. The Game_End() method is called after the game loop exits, allowing for cleanup code such as removing gameplay assets from memory.
- 5. The Game_KeyPressed() method is called from Form1_KeyDown(), and receives the code of any key being pressed. This is a bit of a workaround, when we could have just responded to the key press directly in Form1_KeyDown(), but we want the gameplay code to be separated. Eventually we'll have mouse input as well.

```csharp
public bool Game_Init()
{
    this.Text = "Sprite Drawing Demo";
    grass = game.LoadBitmap("grass.bmp");
    dragonImage = game.LoadBitmap("dragon.png");
    dragonSprite = new Sprite(ref game);
    dragonSprite.Image = dragonImage;
    dragonSprite.Width = 256;
    dragonSprite.Height = 256;
    dragonSprite.Columns = 8;
    dragonSprite.TotalFrames = 64;
    dragonSprite.AnimationRate = 20;
    dragonSprite.X = 250;
    dragonSprite.Y = 150;
    return true;
}
```

```csharp
//not currently needed
public void Game_Update(int time) { }
```

```csharp
public void Game_Draw()
{
    //draw background
    game.DrawBitmap(ref grass, 0, 0, 800, 600);

    //move the dragon sprite
    switch (direction)
    {
        case 0: velocity = new Point(0, -1); break;
        case 2: velocity = new Point(1, 0); break;
        case 4: velocity = new Point(0, 1); break;
        case 6: velocity = new Point(-1, 0); break;
    }
    dragonSprite.X += velocity.X;
    dragonSprite.Y += velocity.Y;

    //animate and draw dragon sprite
    dragonSprite.Animate(direction * 8 + 1, direction * 8 + 7);
    dragonSprite.Draw();
    game.Print(0, 0, "Press Arrow Keys to change direction");
}
```

```csharp
public void Game_End()
{
    dragonImage = null;
    dragonSprite = null;
    grass = null;
}
```

```csharp
public void Game_KeyPressed(System.Windows.Forms.Keys key)
{
    switch (key)
    {
        case Keys.Escape: Shutdown(); break;
        case Keys.Up: direction = 0; break;
        case Keys.Right: direction = 2; break;
        case Keys.Down: direction = 4; break;
        case Keys.Left: direction = 6; break;
    }
}
```

## LEVEL UP!

The most remarkable accomplishment in this chapter is the creation of a robust Sprite class. Any time we need to give our sprites some new feature or behavior, it will be possible with this class. But no less significant is the start of a reusable game engine in C#! From the new real-time game loop to the new sprite animation code to the new gameplay functions, it’s been quite a romp in just a few pages! But we’ve set a foundation now for the Dungeon Crawler game, and in a very short time we will begin discussing the design of the game and begin working on the editors. But first, there are a couple more essential topics that must be covered—collision detection and audio.

This page intentionally left blank
