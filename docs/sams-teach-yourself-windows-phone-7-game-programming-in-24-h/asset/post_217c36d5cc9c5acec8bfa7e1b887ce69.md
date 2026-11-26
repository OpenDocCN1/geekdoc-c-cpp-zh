
```csharp
public void Update(TouchLocation touch, GameTime gameTime)
{
    blackHole.Update(gameTime);
    blackHole.Rotate();
    superCore.Update(gameTime);
    superCore.Rotate();

    int tapped = -1;
    int n = 0;
    foreach (Button btn in btnMenu)
    {
        btn.Update(touch);
        btn.Animate();
        if (btn.Tapped)
            tapped = n;
        n++;
    }

    switch (tapped)
    {
        case 0:
            game1.gameState = Game1.GameState.PLAYING;
            break;
        case 1:
            game1.gameState = Game1.GameState.OPTIONS;
            break;
        case 2:
            game.Exit();
            break;
    }
}

public void Draw(GameTime gameTime)
{
    background.Draw();
    superCore.Draw();
    blackHole.Draw();
    lblTitle.Draw();
    foreach (Button btn in btnMenu)
    {
        btn.Draw();
    }
}
```

## Game1 Class

The primary source code for the game is found in Listing 24.5, for the Game1 class. Only a minor change is needed to support the new Reset() method. This makes it easier to manage swapping between modules. For instance, exiting the PlayingModule and returning to the TitleScreen, then back to PlayingModule, we need to make sure the game is reset. That happens inside Game1. A new state backup variable is also needed, oldState, to keep track of when the state changes, in order to know when to call Reset().

## LISTING 24.5 Source Code for the Game1 Class

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    public enum GameState
    {
        TITLE = 0,
        PLAYING = 1,
        OPTIONS = 2,
        GAMEOVER = 3
    }

    public GraphicsDeviceManager graphics;
    public SpriteBatch spriteBatch;
    public GameState gameState, oldState;
    public Color backColor;
    Random random;
    TouchLocation oldTouch;
    IGameModule[] modules;
    public bool globalAudio;
    public SpriteFont font, guifont, bigfont;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
        random = new Random();
        backColor = new Color(32, 32, 32);
        globalAudio = true;
        gameState = GameState.TITLE;
        oldState = gameState;
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");
        guifont = Content.Load<SpriteFont>("GUIFont");
        bigfont = Content.Load<SpriteFont>("BigFont");

        modules = new IGameModule[4];
        modules[0] = new TitleScreenModule(this);
        modules[1] = new PlayingModule(this);
        modules[2] = new OptionsModule(this);
        modules[3] = new GameOverModule(this);

        foreach (IGameModule mod in modules)
        {
            mod.LoadContent(Content);
        }
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
            this.Exit();

        TouchCollection touchInput = TouchPanel.GetState();
        TouchLocation touch = new TouchLocation();
        if (touchInput.Count > 0)
        {
            touch = touchInput[0];
            oldTouch = touch;
        }

        if (gameState != oldState)
        {
            oldState = gameState;
            modules[(int)gameState].Reset();
        }

        //update current module
        modules[(int)gameState].Update(touch, gameTime);

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(backColor);
        spriteBatch.Begin(SpriteSortMode.Deferred,
            BlendState.AlphaBlend);

        //draw current module
        modules[(int)gameState].Draw(gameTime);

        spriteBatch.End();
        base.Draw(gameTime);
    }

    public bool BoundaryCollision(Rectangle A, Rectangle B)
    {
        return A.Intersects(B);
    }

    public bool RadialCollision(Sprite A, Sprite B)
    {
        float radius1 = A.image.Width / 2;
        float radius2 = B.image.Width / 2;
        return RadialCollision(A.position, B.position, radius1,
            radius2);
    }

    public bool RadialCollision(Vector2 A, Vector2 B, float radius1,
        float radius2)
    {
        float dist = Distance(A, B);
        return (dist < radius1 + radius2);
    }

    public float Distance(Vector2 A, Vector2 B)
    {
        double diffX = A.X - B.X;
        double diffY = A.Y - B.Y;
        double dist = Math.Sqrt(Math.Pow(diffX, 2) +
        Math.Pow(diffY, 2));
        return (float)dist;
    }

    public float TargetAngle(Vector2 p1, Vector2 p2)
    {
        return TargetAngle(p1.X, p1.Y, p2.X, p2.Y);
    }

    public float TargetAngle(double x1, double y1, double x2,
        double y2)
    {
        double deltaX = (x2 - x1);
        double deltaY = (y2 - y1);
        return (float)Math.Atan2(deltaY, deltaX);
    }
}
```

## MassiveObject Class

In an earlier hour, we introduced the new MassiveObject class to make working with “gravity” calculations a bit easier than using global variables (or worse, having to modify Sprite). So, this class just inherits from Sprite and adds a few new tidbits of its own. Well, the class is now a full-blown entity that draws and updates, so we need to take a look at the changes. Listing 24.6 shows the source code for the class.

## LISTING 24.6 Source Code for the MassiveObject Class

```csharp
class MassiveObject : Sprite
{
    public string name;
    public double mass;
    public float? acceleration;
    public float radius;
    public bool captured;

    public int lifetime, startTime;

    public MassiveObject(ContentManager content,
        SpriteBatch spriteBatch)
        : base(content, spriteBatch)
    {
        name = "object";
        mass = 1.0f;
        acceleration = Vector2.Zero;
        radius = 50.0f;
        angle = 0.0f;
        this.captured = false;
        lifetime = 0;
        startTime = 0;
    }

    public void Update(GameTime gameTime)
    {
        position.X += velocityLinear.X;
        position.Y += velocityLinear.Y;
    }

    public override void Draw()
    {
        base.Draw();
    }

    public void Attract(MassiveObject other)
    {
        //calculate DISTANCE
        double distX = this.position.X - other.position.X;
        double distY = this.position.Y - other.position.Y;
        double dist = distX*distX + distY*distY;
        double distance = 0;

        if (dist != 0.0) distance = 1 / dist;

        //update ACCELERATION (mass * distance)
        this.acceleration.X = (float)(-1 * other.mass * distX
            * distance);
        this.acceleration.Y = (float)(-1 * other.mass * distY
            * distance);

        //update VELOCITY
        this.velocityLinear.X += this.acceleration.X;
        this.velocityLinear.Y += this.acceleration.Y;

        //update POSITION
        this.position.X += this.velocityLinear.X;
        this.position.Y += this.velocityLinear.Y;
    }
}
```

## PlayingModule Class

Now we come to the primary game class of the game, PlayingModule. There's quite a bit of code here, so I won't break it up; it will just be listed without interruption. The gameplay could use some fine-tuning and tweaking, but the gist of it is that the player is the captain of a spaceship (insert filler story here). The ship has been caught in the strong gravity field of a black hole and you must help it to escape. Or the ship is mining the black hole for energy and gets caught. Whatever the story, it's a compelling little game that's worth your time to study.

As for the logic, when the energy level goes below 50, the ship begins to rotate around the black hole. When the energy reaches 0, the ship begins to also lose its orbit and slowly move inward, closer and closer to the event horizon. The player helps the ship stay out of the black hole by launching satellites/probes to collect energy. When the satellites are caught by the ship again, they will have gathered energy from the radiation field surrounding the black hole. If the ship has at least 1 or more energy, it will begin moving outward away from the black hole. When at least 50 energy is accumulated again, the ship will stop rotating. Remaining fixed in one position is definitely the preferred way to play, since you can launch satellites into a “known good” angle where the return will maintain your energy. That’s it! Short and sweet.

Figure 24.5 shows the game running. The source code to the class is found in Listing 24.7.

![](img/d41fcfb94f02022f7416ccf67661ae3f_363_0.png)

> The black hole simulated in this game uses a mass factor of only 100 total (between the blackHole and superCore objects), which is only 100 times more massive than the asteroids and satellites. It’s this way for gameplay, but in the real universe, a typical black hole will be much more massive than a typical star. Plus, there is a supermassive black hole at the center of the Milky Way galaxy with a mass 4 million times greater than that of the Sun!

## LISTING 24.7 Source Code for the PlayingModule Class

```csharp
public class PlayingModule : IGameModule
{
    Game game;
    Button btnFire, btnQuit;
    Label lblAngle, lblPower;
    HSlider hsAngle, hsPower;
    Random rand;
}
```
