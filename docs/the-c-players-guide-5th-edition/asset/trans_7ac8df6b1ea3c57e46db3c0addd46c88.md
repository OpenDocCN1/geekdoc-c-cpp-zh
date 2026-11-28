

```csharp
public Asteroid(float positionX, float positionY,
    float velocityX, float velocityY)
{
    PositionX = positionX;
    PositionY = positionY;
    VelocityX = velocityX;
    VelocityY = velocityY;
}

public void Update()
{
    PositionX += VelocityX;
    PositionY += VelocityY;
}
```

```csharp
public class AsteroidsGame
{
    private Asteroid[] _asteroids;

    public AsteroidsGame()
    {
        _asteroids = new Asteroid[5];
        _asteroids[0] = new Asteroid(100, 200, -4, -2);
        _asteroids[1] = new Asteroid(-50, 100, -1, +3);
        _asteroids[2] = new Asteroid(0, 0, 2, 1);
        _asteroids[3] = new Asteroid(400, -100, -3, -1);
        _asteroids[4] = new Asteroid(200, -300, 0, 3);
    }

    public void Run()
    {
        while (true)
        {
            foreach (Asteroid asteroid in _asteroids)
                asteroid.Update();
        }
    }
}
```

即使制作了CRC卡片，将某物转化为代码的行为仍然需要大量的决策。CRC卡片不会捕获每一个细节，只捕获大局。

在编写代码时，你会发现改进设计的其他方法。例如，Asteroid 上的那四个属性让我感到困扰。以相同方式开始和结束的变量通常表明你可能缺少某种类。我们可以创建一个带有 X 和 Y 属性的 Coordinate 或 Velocity 类，并将其简化为两个属性。X 和 Y 部分紧密相关，作为单个对象更合理。

这段代码中有几个悬而未决的问题让我困扰，尽管我们目前还没有工具来把它做好（就我看来）。以下是几个突出的问题：

- 我不喜欢我们对那五颗小行星的起始位置进行硬编码。我们每次都会玩同样的游戏。在第 32 级，我们将学习 Random 类，并了解它如何为这种情况生成随机数。
- 数组实例一旦创建后大小保持不变。目前，拥有一个固定的小行星列表是可以接受的，但我们最终将从列表中添加和删除小行星。在第 32 级，我们将学习 List 类，它在改变大小方面比数组更好。
- 我的另一个抱怨是 while (true) 循环。在我们有赢或输游戏的方法之前，无限循环是可以的，但这个循环以人类可能的最快速度更新小行星。（以计算可能的最快速度？）一轮直接导致下一轮。AsteroidsGame 类承担着这一责任，它完成了工作；只是做得不好。在迭代之间等待一段时间（第 43 级）或允许小行星知道过去了多少时间并相应地更新（第 32 级）将是改进。

## 如何协作

对象通过调用它们需要帮助的对象上的成员（方法、属性等）来协作。调用方法很简单。棘手的部分是：一个对象最初如何了解其协作者？这种情况有多种发生方式。

## 创建新对象

获取对象引用的第一种方法是使用 new 关键字创建新实例。上面的代码中，AsteroidsGame 对象正是通过这种方式获得对游戏小行星的引用。这些对新 Asteroid 实例的引用被放入数组并稍后使用。

## 构造函数参数

第二种方法是：在创建对象时，由其他东西作为构造函数参数将引用交给它。我们本可以像这样通过构造函数将小行星传递给游戏：

```csharp
public class AsteroidsGame(Asteroid[] startingAsteroids)
{
    _asteroids = startingAsteroids;
}
```

创建我们 AsteroidsGame 实例的 main 方法随后将创建游戏的小行星。仔细想一想，创建初始小行星列表是一项我们从未明确分配给任何对象的责任。我将小行星创建放在了 AsteroidsGame 中，但我们也可以将此责任交给另一个类（也许是 AsteroidGenerator 类？）。如果一个对象从一开始就需要另一个对象，但不能或不应该仅使用 new 来创建一个新对象，那么通过构造函数参数传入对象是一种流行的选择。

## 方法参数

另一方面，如果一个对象只需要在单个方法中引用某物，它可以作为方法参数传入。

我们最终没有实现使用 AsteroidDriftingSystem 类的设计。如果我们那样做了，游戏对象可能会将小行星作为方法参数传给这个对象：

```csharp
public class AsteroidDriftingSystem
{
    public void Update(Asteroid[] asteroids)
    {
        foreach (Asteroid asteroid in asteroids)
        {
            asteroid.PositionX += asteroid.VelocityX;
            asteroid.PositionY += asteroid.VelocityY;
        }
    }
}
```

## 询问另一个对象

对象还可以通过请求第三个对象提供引用来获取协作者的引用。假设 `AsteroidsGame` 有一个公共 **小行星** 属性，用于返回小行星列表。然后 `AsteroidDriftingSystem` 对象可以将游戏作为参数（而不是小行星），并通过调用其 **小行星** 属性请求游戏提供列表：

```csharp
public void Update(AsteroidsGame game)
{
    foreach (Asteroid asteroid in game.Asteroids)
    {
        asteroid.PositionX += asteroid.VelocityX;
        asteroid.PositionY += asteroid.VelocityY;
    }
}
```

## 通过属性或方法提供引用

假设你无法在构造函数中提供对象的引用，但需要在多个方法中使用它。另一种选择是让外部世界通过属性或方法调用提供引用，然后将引用保存到字段中以供以后使用。`AsteroidDriftingSystem` 可以这样做：

```csharp
public class AsteroidDriftingSystem
{
    // Initialize this to an empty array, so we know it will never be null.
    public Asteroid[] Asteroids { get; set; } = new Asteroid[0];

    public void Update()
    {
        foreach (Asteroid asteroid in Asteroids)
        {
            asteroid.PositionX += asteroid.VelocityX;
            asteroid.PositionY += asteroid.VelocityY;
        }
    }
}
```

在这个对象的 **更新** 方法运行之前，`AsteroidsGame` 对象必须确保已设置此属性。（虽然只需设置一次，而不需要在每次 **更新** 之前设置。）

## 静态成员

最后一种方法是使用静态属性、方法或字段。如果是公共的，这些可以从任何地方访问。例如，我们可以在 `AsteroidsGame` 中创建此属性来存储最后创建的游戏：

```csharp
public class AsteroidsGame
{
    public static AsteroidsGame Current { get; set; }
}
```

```csharp
} // ...
```

当 main 方法运行时，它可以为此赋值：

```csharp
AsteroidsGame.Current = new AsteroidsGame();
// ...
```

然后 **小行星漂移系统** 可以通过静态属性访问游戏：

```csharp
public void Update()
{
    foreach (Asteroid asteroid in AsteroidsGame.Current.Asteroids)
    {
        asteroid.PositionX += asteroid.VelocityX;
        asteroid.PositionY += asteroid.VelocityY;
    }
}
```

在大多数情况下，我不建议使用这种方法，因为它是全局状态（第 21 级），但它偶尔有用。

## 选择，选择

你可以看到，构建互连对象网络有很多选择——几乎太多了。但如果我们做出了错误的选择，随时可以回头更改。

## 小步前进

如果你是面向对象编程和设计的新手，本级别信息量很大。请记住以下几点：

你不需要第一次就做对。随时可以更改。（在不改变代码功能的情况下更改代码结构称为 _重构_.）

你不需要一次性想出一个解决所有问题的设计。软件通常是一点一点构建的，先让一个或几个紧密相关的需求工作，再进入下一个。遵循这种模式，可以确保没有单个设计周期太令人生畏。

不要害怕深入尝试。你的最初几次尝试可能会粗糙或丑陋。但如果你开始尝试，看看什么对你有效、什么无效，你的技能会迅速增长。（别担心，整个下一级别都会让你更多地练习这些内容。）

