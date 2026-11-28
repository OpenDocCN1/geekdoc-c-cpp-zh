

**Asteroid**、**Bullet** 和 **Ship** 类的实例。数组对此没问题，因为这三种类型都派生自 **GameObject**。

事情变得有趣的地方在这里：

```
foreach (GameObject item in gameObjects)
{
    item.Update();
}
```

尽管我们总共涉及四个类（一个基类和三个派生类），但我们可以在其中任何一个上调用 **Update** 方法，因为它是由 **GameObject** 定义的。所有派生类都保证拥有该方法。

继承是单向的。当需要 **GameObject** 时，你可以使用 **Asteroid**，但当需要 **Asteroid** 时，你不能使用 **GameObject**。同样，当需要 **Ship** 或 **Bullet** 时，你也不能使用 **Asteroid**：

```
Asteroid asteroid = new GameObject(); // COMPILER ERROR!
Ship ship = new Asteroid(); // COMPILER ERROR!
```

通过继承相关联的一组类（例如这四个类）称为 _继承层次结构_。

继承层次结构可以根据需要设得尽可能深。例如：

```
public class Scout : Ship { /* ... */ }
public class Bomber : Ship { /* ... */ }
```

**Bomber** 和 **Scout** 类派生自 **Ship**，而 **Ship** 派生自 **GameObject**，**GameObject** 又派生自 **object**。你可以在任何需要 **Ship**、**GameObject** 或 **object** 的地方使用 **Bomber**。

但是，类只能选择一个基类。你不能直接从多个类派生。在某些情况下，这有些限制，但由此会带来复杂性，因此 C# 语言禁止从多个基类继承。

## 构造函数

派生类从基类继承大多数成员，但不包括构造函数。构造函数将新对象置于有效的初始状态。基类中的构造函数无法保证派生类对象的有效性。因此，构造函数不会被继承，派生类必须提供自己的构造函数。但是，在派生类中创建新构造函数时，我们可以——并且必须——利用基类中定义的构造函数。

如果基类中存在无参构造函数，派生类中的构造函数将在运行其自身代码之前自动调用它。请记住：如果一个类没有定义任何构造函数，编译器将生成一个简单的无参构造函数。编译器生成的构造函数在此处完全足够。这正是我们简单继承层次结构中发生的情况。**GameObject** 和 **Asteroid** 都没有专门定义任何构造函数。编译器在两个类中都生成了默认的无参构造函数，**Asteroid** 中的构造函数自动调用了 **GameObject** 中的构造函数。

如果你手动创建了无参构造函数，也会发生同样的情况：

```
public class GameObject
{
    public GameObject()
    {
        PositionX = 2; PositionY = 4;
    }

    // Properties and other things here.
}
```

```
public class Asteroid : GameObject
{
    public Asteroid()
    {
        RotationAngle = -1;
    }

    // Properties and other things here.
}
```

在这里，**Asteroid** 的无参构造函数将自动调用 **GameObject** 的无参构造函数。调用 `new Asteroid()` 将进入 **Asteroid** 的构造函数，立即跳转到 **GameObject** 的无参构造函数以设置 **PositionX** 和 **PositionY**，然后返回到 **Asteroid** 的构造函数以设置 **RotationAngle**。

假设基类有多个构造函数或不包含无参构造函数（这两种情况都很常见）。在这种情况下，你需要明确说明派生类中任何新构造函数应基于哪个基类构造函数。

假设 **GameObject** 只有这个构造函数：

```
public GameObject(float positionX, float positionY,
    float velocityX, float velocityY)
{
    PositionX = positionX; PositionY = positionY;
    VelocityX = velocityX; VelocityY = velocityY;
}
```

由于没有可调用的无参构造函数，**Asteroid** 中定义的任何构造函数都需要明确指示它正在使用这个其他构造函数，并为其参数提供参数：

```
public Asteroid() : base(0, 0, 0, 0)
{
}
```

将当前构造函数的参数传递给基类构造函数是相对常见的做法，因此以下情况可能更常见：

```
public Asteroid(float positionX, float positionY,
    float velocityX, float velocityY) : base(positionX, positionY, velocityX, velocityY)
{
}
```

（注意，由于印刷媒体的限制，我将此行换行了两次。在实际代码中，我可能会将花括号之前的所有内容放在一行上。）

我们在第 18 级中见过类似的情况，只是使用关键字 **this** 而不是 **base**。它的工作方式相同，只是访问基类的构造函数而不是当前类的构造函数。你不能在构造函数上同时使用 **this** 和 **base**，但构造函数可以使用 this 调用同一类中的另一个构造函数，而不是使用 base。由于使用 this 的构造函数调用不能创建循环，最终，某个地方需要选择基类中的一个构造函数。

这些规则有点复杂，所以让我们回顾一下。构造函数不像其他成员那样被继承。派生类中的构造函数必须调用基类中的一个构造函数（使用 base）来构建。或者，它们可以调用同一类中的另一个构造函数（使用 this）。如果存在无参构造函数（包括编译器生成的），则不需要显式使用 base 来声明它。但不用担心；编译器会帮助你发现任何问题。

## 类型转换和类型检查

如果你有一个基类型但需要从中获取派生类型，你有几种选择。考虑这种情况：

```
GameObject gameObject = new Asteroid();
Asteroid asteroid = gameObject; // ERROR!
```

gameObject 变量只能保证它拥有一个 GameObject。它可能引用更具体的东西，比如 Asteroid。在上面的代码中，我们知道这是真的。通过转换，我们可以让编译器将对象视为更专业的类型：

```
GameObject gameObject = new Asteroid();
Asteroid asteroid = (Asteroid)gameObject; // Use with caution.
```

转换告诉编译器，“我比你更了解这个，将其视为小行星是安全的。”编译器将允许此代码编译，但如果你错了，程序在运行时会崩溃。上面的代码保证是安全的，但下面的代码不是：

```
Asteroid probablyAnAsteroid = (Asteroid)CreateAGameObject();
```

```
GameObject CreateAGameObject() { ... }
```

此转换有风险。它假设你会得到一个 Asteroid，但这并非保证。如果 CreateAGameObject 返回其他任何东西，此程序将崩溃。

从基类到派生类的转换称为向下转型。顺便说一句，做这种转换时你应该有这种感觉。你通常不应该这样做，通常只有在先检查正确类型时才这样做。执行此检查有三种方法。

第一种方法是使用 object 的 GetType() 方法和 typeof 关键字：

```
if (gameObject.GetType() == typeof(Asteroid)) { ... }
```

对于程序使用的每种类型，C# 运行时都会创建一个表示该类型信息的对象。这些对象是 Type 类的实例，Type 类是包含程序中其他类型元数据的类型。调用 GetType() 返回与实例类关联的类型对象。如果 gameObject 是 Asteroid，它将返回表示 Asteroid 类的 Type 对象。如果它是 Ship，GetType 将返回表示 Ship 类的 Type 对象。typeof 关键字允许你按名称访问这些特殊对象。使用这样的代码，你可以查看对象的类型是否与某个特定类匹配。

使用 typeof 和 .GetType() 只有在完全匹配时才有效。如果你有一个 Asteroid 实例并执行 asteroid.GetType() == typeof(GameObject)，则结果为 false。表示 Asteroid 和 GameObject 类的类型实例是不同的。这可能对你有利也可能不利，但请务必牢记这一点。

另一种方法是通过 **as** 关键字：

```
GameObject gameObject = CreateGameObject();
Asteroid? asteroid = gameObject as Asteroid;
```

**as** 关键字同时执行检查 **和** 转换。如果 gameObject 是 Asteroid（或从 Asteroid 派生的某个东西），则变量 asteroid 将包含对该对象的引用，现在已知它是 Asteroid。如果 gameObject 是 Ship 或 Bullet，则 asteroid 将为 null。这意味着你在使用该变量之前需要进行 null 检查。

第三种方法是使用 **is** 关键字。**is** 关键字功能强大，是使用模式的一种方式，模式是第 40 级的主题。但它经常被用来简单地检查类型并将其分配给新变量。使用它的最常见方式如下：

```
if (gameObject is Asteroid asteroid)
{
    // You can use the 'asteroid' variable here.
}
```

如果你不需要此处创建的变量，可以省略名称：

```
if (gameObject is Asteroid) { ... }
```

## protected 访问修饰符

我们在过去遇到过三个可访问性修饰符：**private**、**public** 和 **internal**。第四个可访问性修饰符是 **protected** 关键字。如果某个成员是 protected，则它在类及其任何派生类中都可访问。例如：

```
public class GameObject
{
    public float PositionX { get; protected set; }
    public float PositionY { get; protected set; }
    public float VelocityX { get; protected set; }
    public float VelocityY { get; protected set; }
}
```

如果我们将这些 setters 设为 **protected** 而不是 **public**，则只有 GameObject 及其派生类（如 Asteroid 和 Ship）可以更改这些属性；外部世界不能。

## 密封类

如果你想禁止其他人从特定类派生，可以通过在类定义中添加 **sealed** 修饰符来防止：

```
public sealed class Asteroid : GameObject
{
    // ...
}
```

