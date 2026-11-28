
许多属性在访问单个字段时提供逻辑，就像 **宽度** 对 **_宽度** 所做的那样。在这种情况下，该字段称为属性的 *支撑字段* 或 *支撑存储*。在大多数情况下，属性及其支撑字段共享相同的名称，除了下划线和大小写之外，这有助于你跟踪哪个属性与哪个字段绑定。

属性不需要同时拥有获取器和设置器。你可以有一个 **获取**-only 属性或一个 **设置**-only 属性。一个 **获取**-only 属性适用于无法从外部更改的内容。矩形的面积就是这样。我们可以为它创建一个 **获取**-only 属性：

```
public float Area
{
    get => _width * _height;
}
```

如果属性是 **获取**-only 且获取器具有表达式主体，我们可以进一步简化它：

```
public float Area => _width * _height;
```

因此，基于属性的 **矩形** 类的初步尝试可能如下所示：

```
public class Rectangle
{
    private float _width;
    private float _height;

    public Rectangle(float width, float height)
    {
        _width = width;
        _height = height;
    }

    public float Width
    {
        get => _width;
        set => _width = value;
    }

    public float Height
    {
        get => _height;
        set => _height = value;
    }

    public float Area => _width * _height;
}
```

最大的好处体现在外部世界，现在可以使用类似字段的方式访问属性，而不是类似方法的方式：

```
Rectangle r = new Rectangle(2, 3);
r.Width = 5;
Console.WriteLine($"A {r.Width}x{r.Height} rectangle has an area of {r.Area}.");
```

在上述代码中，行 **r.宽度 = 5;** 将调用 **宽度** 属性的设置器，当设置器代码运行时，特殊 **值** 变量将是 **5**。

在最后一行，引用 **宽度**、**高度** 和 **面积** 属性将分别调用这些属性的获取器。

我们的代码可以使用简洁、简单的语法，而无需放弃信息隐藏和抽象！属性的获取器和设置器不需要具有相同的可访问性级别。获取器或设置器可以降低属性的可访问性。如果我们希望属性具有公共获取器和私有设置器，我们可以这样做：

```
public float Width
{
    get => _width;
    private set => _width = value;
}
```

## 自动实现的属性

某些属性的获取器、设置器或两者都会有复杂的逻辑。但其他属性不需要任何花哨的东西，最终看起来像这样：

```
public class Player
{
    private string _name;

    public string Name
    {
        get => _name;
        set => _name = value;
    }
}
```

由于这些属性很常见，因此有一种简洁的方法来定义此类属性，称为 *自动实现属性* 或 *自动属性*：

```
public class Player
{
    public string Name { get; set; }
}
```

你不需要为获取器或设置器定义主体，甚至不需要定义支撑字段。你只需在获取器和设置器后加上分号。编译器将为该属性生成一个支撑字段，并围绕它创建基本的获取器和设置器方法。

支撑字段在你的代码中不再直接可访问，但这很少是个问题。然而，一个棘手的地方是将支撑字段初始化为特定的起始值。我们仍然可以通过自动属性来解决这个问题，如下所示：

```
public string Name { get; set; } = "Player";
```

不要忘记行末的分号！如果忘记，它将无法编译。使用自动属性的 **矩形** 类版本可能如下所示：

```
public class Rectangle // Note how short this code got with auto-properties.
{
    public float Width { get; set; }
    public float Height { get; set; }
    public float Area => Width * Height;

    public Rectangle(float width, float height)
    {
        Width = width;
        Height = height;
    }
}
```

## 不可变字段和属性

自动属性可以是 get-only，就像常规属性一样。（它们不能是 set-only；没有任何场景这样有用，因为这会成为数据的黑洞。）这使得属性 _不可变_，"im-" 表示 "不"，"mutable" 表示 "可变"。当属性是 get-only 时，它仍然可以被赋值，但只能在构造函数内部。这些有时也被称为 _只读属性_。当属性是不可变时，它的行为就像混凝土或纹身。在对象创建期间，你拥有完全的控制权，但一旦对象创建完成，就无法再更改。

考虑 **玩家** 类的这个版本，它将 **名称** 设为不可变：

```
public class Player
{
    public string Name { get; } = "Player 1";

    public Player(string name)
    {
        Name = name;
    }
}
```

获取器是公共的，因此我们始终可以检索 **名称** 的当前值。即使没有设置器，我们仍然可以在初始化器或构造函数中为 **名称** 赋值。但在创建后，我们无法从类内部或外部更改 **名称**。

虽然这听起来很受限，但不可变性有很多好处。例如，我们花了很多时间担心 **矩形** 类的面积会与其宽度和高度不一致。如果我们使 **矩形** 的所有属性都不可变，并且只在构造函数中为它们赋值，之后数据就不可能变得不一致。

如果不可变属性有好处，那字段呢？如果你有一个不希望在构造后更改的字段，可以将 **只读** 关键字应用于它作为修饰符：

```
public class Player
{
    private readonly string _name;

    public Player(string name)
    {
        _name = name;
    }
}
```

与不可变属性一样，这可以作为初始化器内联赋值，或在构造函数中赋值，但不能在其他地方。

当类的所有属性和字段都是不可变的（get-only 自动属性和 **只读** 字段）时，整个对象就是不可变的。并非每个对象都应该被设为不可变。但当可以这样做时，它们更容易使用，因为你知道对象不会改变。

## 对象初始化器语法和 Init 属性

虽然构造函数应该让对象进入良好的起始状态，但某些初始化最好在对象构建完成后立即 *进行*，在构建后立即更改少数属性的值。这就像在混凝土仍在干燥时进行一些最终调整。假设我们有这个 **圆形** 类：

```
public class Circle
{
    public float X { get; set; } = 0; // The x-coordinate of the circle's center.
    public float Y { get; set; } = 0; // The y-coordinate of the circle's center.
    public float Radius { get; set; } = 0;
}
```

使用此定义，我们可以创建一个新圆并像这样设置其属性：

```
Circle circle = new Circle();
circle.Radius = 3;
circle.X = -4;
```

C# 提供了一种在创建对象时立即设置属性的简单语法，称为 *对象初始化器语法*，如下所示：

```
Circle circle = new Circle() { Radius = 3, X = -4 };
```

如果构造函数是无参数的，你甚至可以省略括号：

```
Circle circle = new Circle { Radius = 3, X = -4 };
```

你不能将对象初始化器语法与 **获取**-only 属性一起使用。虽然你可以在构造函数中为它们赋值，但对象初始化器语法在构造函数完成后才执行。这是一个两难局面，因为这意味着你必须使属性可变（具有设置器）才能在对象初始化器语法中使用它们，在某些情况下这过于强大。

折中方案是 **初始化** 访问器。这是一种在有限情况下可用的设置器，包括与内联初始化器（下面的 **0**）以及在构造函数中，但也可在对象初始化器语法中使用：

```
public class Circle
{
    public float X { get; init; } = 0;
    public float Y { get; init; } = 0;
    public float Radius { get; init; } = 0;
}
```

可以这样使用：

```
Circle circle = new Circle { X = 1, Y = 4, Radius = 3 };

// This would not compile if it were not a comment:
// circle.X = 2;
```

- 挑战 箭的属性 100 XP
- Vin Fletcher 再次跑来找你帮忙处理他的箭。“对不起，程序员！这将是我最后一次打扰你。我们表亲，Flynn Vetcher，是该地区唯一的另一位箭匠。他不关心自己的工艺，制造出狂野危险且过大的箭。但人们继续购买它们，因为他们认为我的 GetLength() 方法比他的 public
