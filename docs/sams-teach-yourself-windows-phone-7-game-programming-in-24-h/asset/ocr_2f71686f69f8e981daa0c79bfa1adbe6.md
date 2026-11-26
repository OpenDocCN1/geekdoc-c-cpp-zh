```
SpriteFont font;
Texture2D shapeImage;
List<Sprite> shapes;
CycleColor cycleRed, cycleGreen, cycleBlue;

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
    redBox.velocityAngular = 0.85f;
    redBox.color = new Color(255, 0, 0);

    Sprite greenBox = new Sprite(Content, spriteBatch);
    greenBox.image = shapeImage;
    greenBox.position = new Vector2(400, 240);
    greenBox.origin = new Vector2(64, 64);
    greenBox.velocityAngular = 0.05f;
    greenBox.color = new Color(0, 255, 0);

    Sprite blueBox = new Sprite(Content, spriteBatch);
    blueBox.image = shapeImage;
    blueBox.position = new Vector2(600, 240);
    blueBox.origin = new Vector2(64, 64);
    blueBox.velocityAngular = 0.05f;
    blueBox.color = new Color(0, 0, 255);

    cycleRed = new CycleColor(1, 0, 0, 0);
    redBox.SetAnimation(cycleRed);

    cycleGreen = new CycleColor(0, -1, 0, 0);
    greenBox.SetAnimation(cycleGreen);

    cycleBlue = new CycleColor(0, 0, -1, 0);
    blueBox.SetAnimation(cycleBlue);

    shapes = new List<Sprite>();
    shapes.Add(redBox);
```