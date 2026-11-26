```
public Game1()
{
    graphics = new GraphicsDeviceManager(this);
    Content.RootDirectory = "Content";
    TargetElapsedTime = TimeSpan.FromTicks(333333);
    oldTouch = new TouchLocation();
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

    //create object list
    objects = new List<Sprite>();

    //create fighter sprite
    fighter = new Sprite(Content, spriteBatch);
    fighter.Load("fighter");
    fighter.position = new Vector2(40, 240);
    fighter.rotation = MathHelper.ToRadians(90);

    //create asteroid sprites
    for (int n = 0; n < 20; n++)
    {
        Sprite ast = new Sprite(Content, spriteBatch);
        ast.Load("asteroid");
        ast.size = new Vector2(60, 60);
        ast.position = new Vector2(30, 30);
        float x = 800 + (float)rand.Next(800);
        float y = (float)rand.Next(480);
        ast.position = new Vector2(x, y);
        ast.columns = 8;
        ast.totalFrames = 64;
        ast.frameRate = 64;
        x = (float)(rand.NextDouble() * rand.Next(1, 10));
        y = 0;
        ast.velocityLinear = new Vector2(-x, y);
        objects.Add(ast);
    }
}

protected override void Update(GameTime gameTime)
{
    if (GamePad.GetState(PlayerIndex.One).Buttons.Back == ButtonState.Pressed)
        this.Exit();

    //get state of touch input
    TouchCollection touchInput = TouchPanel.GetState();
    if (touchInput.Count > 0)
    {
```