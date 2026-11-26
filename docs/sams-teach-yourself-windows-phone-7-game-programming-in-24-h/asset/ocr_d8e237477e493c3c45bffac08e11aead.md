![](bbox=[0.135, 0.115, 0.715, 0.355])

FIGURE 10.6 The ship now has a rudimentary intelligence to avoid collisions.

# LISTING 10.3 Source code for the new boundary collision program with collision-avoidance A.I.

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    Viewport screen;
    SpriteFont font;
    Texture2D[] asteroids;
    Sprite ship;
    int collisions = 0;
    int escapes = 0;
    int hits = 0;
    int level = 0;
    const float SHIP_VEL = 1.5f;
    const float SHIP_ACCEL = 0.2f;
    const float ESCAPE_VEL = 2.5f;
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