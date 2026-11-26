# LISTING 12.7 Source Code to the Color Bouncing Program

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    SpriteFont font;
    Texture2D shapeImage;
    List<Sprite> shapes;
    CycleColorBounce cycleRed, cycleGreen, cycleBlue;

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
        font = Content.Load<SpriteFont>("WascoSans");
        shapeImage = Content.Load<Texture2D>("box");

        Sprite redBox = new Sprite(Content, spriteBatch);
        redBox.image = shapeImage;
        redBox.position = new Vector2(200, 240);
        redBox.origin = new Vector2(64, 64);
        redBox.color = new Color(255, 0, 0);

        Sprite greenBox = new Sprite(Content, spriteBatch);
        greenBox.image = shapeImage;
        greenBox.position = new Vector2(400, 240);
        greenBox.origin = new Vector2(64, 64);
        greenBox.color = new Color(0, 255, 0);

        Sprite blueBox = new Sprite(Content, spriteBatch);
        blueBox.image = shapeImage;
        blueBox.position = new Vector2(600, 240);
        blueBox.origin = new Vector2(64, 64);
        blueBox.color = new Color(0, 0, 255);

        cycleRed = new CycleColorBounce(-5, 0, 0, 0);
        cycleRed.min = 100;
        cycleRed.max = 200;
        redBox.SetAnimation(cycleRed);

        cycleGreen = new CycleColorBounce(0, -10, 0, 0);
        cycleGreen.min = 150;
        cycleGreen.max = 255;
        greenBox.SetAnimation(cycleGreen);
```