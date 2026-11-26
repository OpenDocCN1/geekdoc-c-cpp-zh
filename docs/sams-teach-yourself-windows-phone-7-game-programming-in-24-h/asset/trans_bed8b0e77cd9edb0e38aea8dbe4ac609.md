

this.velocity = velocity;
angleDist = 0.0f;
}

public override float ModifyRotation(float original)
{
    if (animating)
    {
        float fullCircle = (float)(2.0 * Math.PI);
        angleDist += velocity;
        if (angleDist > fullCircle)
        {
            animating = false;
        }

        original += velocity;
    }

    return original;
}

接下来是 Throb 类，它通过在开始和结束缩放值之间循环来对精灵进行缩放“搏动”。该类仅实现 ModifyScale()，因为它不需要触及任何其他属性。源代码在清单 13.6 中。

## 清单 13.6 Throb 类的源代码

```csharp
public class Throb : Animation
{
    public float startScale, endScale, speed;
    private bool p_started;

    public Throb(float startScale, float endScale, float speed)
    : base()
    {
        p_started = false;
        animating = true;
        this.startScale = startScale;
        this.endScale = endScale;
        this.speed = speed;
    }

    public override Vector2 ModifyScale(Vector2 original)
    {
        if (!animating) return original;
        Vector2 modified = original;
        if (!p_started)
        {
            modified.X = startScale;
            modified.Y = startScale;
            p_started = true;
        }

        modified.X += speed;
        modified.Y += speed;
        if (modified.X >= endScale)
            speed *= -1;
        else if (modified.X <= startScale)
            animating = false;

        return modified;
    }
}
```

## 多动画演示

有了所有这些增强功能，我们现在可以为每个精灵执行多个动画。请记住，动画的行为完全取决于你，所以如果你不喜欢动画完成后自动被移除的方式，那就修改它！图 13.3 显示了示例程序。Throb 动画会在所有动画都完成时自动续期。另外，你可以点击屏幕来添加 Spin 动画。这个演示的有趣之处在于，你可以反复点击屏幕来让精灵进行超快旋转！也就是说，你可以一直这样做，直到每个 Spin 都完成其 360 度旋转并被移除。清单 13.7 包含源代码。

图 13.3 同时使用 Spin 和 Throb 动画测试多个动画。

![](img/d41fcfb94f02022f7416ccf67661ae3f_206_0.png)

### 清单 13.7 多动画演示程序的源代码

```csharp
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    TouchLocation oldTouch;
    Random random;
    SpriteFont font;
    Sprite ship;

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

        ship = new Sprite(Content, spriteBatch);
        ship.Load("ship");
        ship.position = new Vector2(400, 240);
        ship.rotation = (float)rand.NextDouble();

        ship.animations.Add(new Spin(0.1f));
        ship.animations.Add(new Throb(0.5f, 3.0f, 0.2f));
    }

    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed
            this.Exit();

        //get state of touch input
        TouchCollection touchInput = TouchPanel.GetState();
        if (touchInput.Count > 0)
        {
            TouchLocation touch = touchInput[0];
            if (touch.State == TouchLocationState.Pressed &
                oldTouch.State == TouchLocationState.Released)
            {
                oldTouch = touch;
                ship.animations.Add(new Spin(0.1f));
            }
            oldTouch = touch;
        }

        ship.Rotate();
        ship.Move();

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        ship.Animate();

        //reset throb
        if (ship.animations.Count == 0)
            ship.animations.Add(new Throb(0.5f, 3.0f, 0.2f));

        ship.Draw();

        int anims = ship.animations.Count;
        spriteBatch.DrawString(font, "Tap screen to add animation...",
            new Vector2(0,0), Color.White);
        spriteBatch.DrawString(font, "Animations: " + anims.ToString(),
            new Vector2(200,0), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

## 总结

这一小时太棒了！我们现在已经建立了一个极其通用的精灵动画系统，甚至还没有涉及帧动画，而帧动画通常是所有动画的唯一重点。仅使用简单的美术资源而不使用帧动画，我们就能做这么多事情；想象一下使用帧动画能做什么！太好了，这就是下一小时的主题。

## 问答

> Q. 使用自定义动画可以更改哪三种主要变换？还应包含哪些其他属性？
> 
> A. 位置、旋转和缩放。这一点有待讨论。

> Q. 是否可以创建一个“动画链”，其中一个完成的动画触发另一个动画的开始？请解释这可能如何工作。
> 
> A. 可以。答案不一。

## 工作坊

### 测验

- 1. Sprite 类使用什么来实现多个动画？
- 2. Animation 中哪个更新方法会更改精灵的位置？
- 3. 哪个 Animation 方法会更改动画帧？

### 答案

- 1. 一个 List 变量
- 2. ModifyPosition()
- 3. 无；这尚未完成！

## 练习

本小时的示例有如此多的可能性，以至于很难决定从哪里开始！不言而喻，你应该创建自己的新动画类，并尝试与其他动画同时组合使用。看看你能想出什么有趣的组合！同时组合 Spin 和 ReverseSpin 怎么样？

本页故意留空

## 第 14 小时

### 精灵帧动画

### 本小时你将学到：

- 绘制动画帧
- 准备动画
- 计算帧位置
- 随时间变化的动画

我们终于来到了精灵 _帧动画_ 这一小时，尽管我们谈论了这么久。这是一个重要主题，与过去两个小时开发的颜色或变换动画完全无关，但我们还是要让它们协同工作！再重申一遍，精灵是游戏实体的 2D 表示，通常必须以某种方式与玩家交互。汽车或房屋可能以 2D 渲染，并通过单纯挡路、通过碰撞物理阻止玩家的方式与玩家交互，我们在小时 10“当对象碰撞时”中学习过这一点。

精灵动画之所以成为可能，是因为 `SpriteBatch.Draw()`，我们已经广泛使用它了。绘制精灵不是问题——我们已经可以做到。然而，到目前为止，我们的精灵一直基于作为纹理加载的单个图像并整体绘制。这称为 _光栅化_，将图像缓冲区中的颜色数据转换为屏幕上的像素颜色。我们需要为现有的 `Sprite` 类添加动画支持，并使动画能与过去两个小时介绍的现有颜色和变换“动画”协同工作。最终结果将是具有相同颜色和变换效果的帧动画！

### 绘制动画帧

让我们深入探讨精灵动画的细节。大多数初学者通过从单独的位图文件加载每个帧并将帧存储在数组或列表中来创建动画序列。这种方法的明显缺点是，即使是行走角色或其他游戏对象的基本动画也需要许多文件，这通常涉及 50 到 100 个或更多帧。虽然可以这样做，但这是一种缓慢且容易出错的处理动画的方式。相反，最好使用动画表。

### 准备动画

精灵动画表是一张包含许多按行和列排列的帧的单个位图，如图 14.1 所示。在这个精灵表（动画小行星）中，横向有八列，总共有 64 帧。这里的动画是从 3D 模型渲染而来，这就是为什么它在屏幕上动画时看起来如此出色！可能会出现的一个问题是，你在哪里获得动画？大多数游戏美术是由专业艺术家专门为某一款游戏创建的，然后就不再使用了（通常是因为游戏工作室拥有资产）。然而，网上有几个很好的免费美术来源，例如 Reiner's Tilesets (http://www.reinerstilesets.de)。

图 14.1 小行星的动画帧精灵表。

![](img/d41fcfb94f02022f7416ccf67661ae3f_212_0.png)

