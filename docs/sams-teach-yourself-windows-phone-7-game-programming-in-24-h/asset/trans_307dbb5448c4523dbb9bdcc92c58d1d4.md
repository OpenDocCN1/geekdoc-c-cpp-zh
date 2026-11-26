

![](img/d41fcfb94f02022f7416ccf67661ae3f_121_0.png)

**图 8.5** 精灵现在旋转正确，原点设置为图像中心。

## 精灵旋转演示

对于此旋转演示，我们将使用用户输入将精灵向右或向左旋转，具体取决于屏幕触摸位置是在屏幕右侧还是左侧。此演示的第二张屏幕截图如图 8.5 所示（如前所述）。现在精灵位于屏幕中心并从中心旋转。清单 8.2 包含测试程序的源代码。

### 清单 8.2 我们 Sprite 类新旋转功能的测试程序。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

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

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width/2, screen.Height/2);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();

        //look at all touch points (usually 1)
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.velocityAngular = 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.velocityAngular = -0.05f;
        }

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);
        spriteBatch.Begin();

        ship.Rotate();
        ship.Draw();

        string text = "Rotation: " + ship.rotation.ToString("N4");
        Vector2 size = font.MeasureString(text);
        float x = (screen.Width - size.X) / 2;
        spriteBatch.DrawString(font, text, new Vector2(x, 440), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 缩放精灵

精灵缩放也由 SpriteBatch.Draw() 处理，但了解缩放发生的方式也无妨。与旋转一样，缩放发生在笛卡尔坐标系的原点相对位置，该坐标系用于许多三角函数，尽管我们在游戏编程中最常用的是 sine() 和 cosine()。图 8.6 显示了一个对象（仅用两个点表示，可能是一条线）的前后结果。这些点按 0.5（50%）的因子缩放，从而得到所示的新位置。

![](img/d41fcfb94f02022f7416ccf67661ae3f_123_0.png)

在我们之前的旋转示例中，缩放因子在 Sprite.Draw() 方法中被硬编码，如下所示：

```csharp
public void Draw()
{
    Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
    float scale = 1.0f;
    p_spriteBatch.Draw(image, position, null, color, rotation,
        origin, scale, SpriteEffects.None, 0.0f);
}
```

我们需要从 Draw() 中删除此内容，并向类的公共声明添加一个新变量，并在构造函数中添加一个新初始化器。

```csharp
private ContentManager p_content;
private SpriteBatch p_spriteBatch;
public Texture2D image;
public Vector2 position;
public Vector2 velocityLinear;
public float rotation;
public float rotationVelocity;
public float rotationAngular;
public Vector2 scale;
public Sprite(ContentManager content, SpriteBatch spriteBatch)
{
    p_content = content;
    p_spriteBatch = spriteBatch;
    image = null;
    position = Vector2.Zero;
    velocityLinear = Vector2.Zero;
    color = Color.White;
    rotation = 0.0f;
    velocityAngular = 0.0f;
    scale = new Vector2(1.0f);
}
```

scale 变量不再仅仅是一个 float，而是已升级为 Vector2。这样，如果需要，我们可以以不同的比率在水平和垂直方向上缩放精灵。然而，这可能会令人烦恼。每次需要更改缩放值时，都必须设置一个 Vector2。我更希望默认将 scale 设置为 float，并有选择地单独设置水平或垂直轴的缩放。这并非因为设置 Vector2 很耗时，而是因为缩放在两个轴上大多数情况下是统一的。我们希望最常用的属性和方法反映最常见的需求，而不是不寻常的需求。

我们需要将 scale 变量重命名为 scaleV，并添加一个名为 scale 的新属性。进行修改后，scaleV 在构造函数中初始化，设置 X 和 Y 值。每当更改 Sprite.scale 时，X 和 Y 属性都会更改。

`scaleV = new Vector2(1.0f);`

新的 scale 属性如下所示：

```csharp
public float scale
{
    get { return scaleV.X; }
    set {
        scaleV.X = value;
        scaleV.Y = value;
    }
}
```

在即将到来的精灵缩放演示中，我们可以通过简单修改 Sprite.Draw() 方法以使用 Sprite.scaleV（它是一个 Vector2）来将精灵缩放得非常大或非常小。现在也可以缩放精灵的宽度和高度。请参见图 8.7。

我们不会添加缩放速度，因为这非常少用，如果确实需要，可以在 Sprite 类之外使用全局变量来完成。或者，如果你愿意，可以直接将该功能添加到你自己的 Sprite 类版本中！事实上，让我们看看 Sprite 类的完整新版本（在清单 8.3 中），以便周全，因为这是需要理清的大量新信息。

![](img/d41fcfb94f02022f7416ccf67661ae3f_125_0.png)

图 8.7 将精灵缩放至正常大小的 5 倍。

### 清单 8.3 具有新缩放功能的更新 Sprite 类的源代码。

```csharp
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocityLinear = Vector2.Zero;
    public float rotation;
    public float rotationVelocity;
    public float rotationAngular;
    public Vector2 scaleV;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        velocityLinear = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        rotationAngular = 0.0f;
        scaleV = new Vector2(1.0f);
    }

    public float scale
    {
        get { return scaleV.X; }
        set
        {
            scaleV.X = value;
            scaleV.Y = value;
        }
    }

    public bool Load(string assetName)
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
        Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
        p_spriteBatch.Draw(image, position, null, color, rotation,
            origin, scaleV, SpriteEffects.None, 0.0f);
    }

    public void Move()
    {
        position += velocityLinear;
    }

    public void Rotate()
    {
        rotation += velocityAngular;
        if (rotation > Math.PI * 2)
            rotation -= (float)Math.PI * 2;
        else if (rotation < 0.0f)
            rotation = (float)Math.PI * 2;
    }
}
```

完整的精灵缩放演示见清单 8.4。缩放设置得非常小的程序视图如图 8.8 所示。

图 8.8 将精灵缩放至正常大小的 10%。

![](img/d41fcfb94f02022f7416ccf67661ae3f_126_0.png)

### 清单 8.4 具有新缩放功能的更新 Sprite 类的源代码。

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Viewport screen;
    SpriteFont font;
    Sprite ship;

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

        //create the font
        font = Content.Load<SpriteFont>("WascoSans");

        //create the ship sprite
        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(screen.Width / 2, screen.Height / 2);

        //rotate the sprite to the right
        ship.rotation = MathHelper.ToRadians(90.0f);
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        //get state of touch inputs
        TouchCollection touchInput = TouchPanel.GetState();
        foreach (TouchLocation touch in touchInput)
        {
            if (touch.Position.X > screen.Width / 2)
                ship.scale += 0.05f;
            else if (touch.Position.X < screen.Width / 2)
                ship.scale -= 0.05f;
        }

        //keep the scaling within limits
}
```

