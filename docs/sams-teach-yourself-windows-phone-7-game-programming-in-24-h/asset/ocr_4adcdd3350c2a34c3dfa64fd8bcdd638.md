# LISTING 13.2 Source Code for the Transform Animation Demo Program

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    SpriteFont font;
    Texture2D asteroidImg;
    List<Sprite> objects;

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
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        objects = new List<Sprite>();

        Sprite blackhole = new Sprite(Content, spriteBatch);
        blackhole.Load("blackhole");
        blackhole.position = new Vector2(400, 240);
        blackhole.scale = 0.5f;
        blackhole.origin = new Vector2(64, 64);
        blackhole.velocityAngular = 1.0f;
        objects.Add(blackhole);

        asteroidImg = Content.Load<Texture2D>("asteroid");
        for (int n = 0; n < 500; n++)
        {
            Sprite ast = new Sprite(Content, spriteBatch);
            ast.image = asteroidImg;
            ast.origin = new Vector2(32, 32);
            ast.scale = 0.25f + (float)(rand.NextDouble() * 0.5);
            ast.velocityAngular = (float)(rand.NextDouble() * 0.1);
            Vector2 pos = new Vector2(300 + rand.Next(400),
                rand.Next(400));
            ast.position = pos;
            double angle = rand.NextDouble() * 6.0;
            int radius = rand.Next(60, 400);
            float velocity = (float)(rand.NextDouble() * 0.01 *
                (400 - radius) / 0.1);
            ast.AddMovement(OrbitalMovement(pos, radius,
                angle, velocity));
        }
    }
```