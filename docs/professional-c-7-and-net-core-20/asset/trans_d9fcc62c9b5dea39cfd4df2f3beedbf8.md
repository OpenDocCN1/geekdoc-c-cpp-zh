

如果实现是单行代码，表达式体方法（使用 lambda 运算符）也可以与 virtual 关键字一起使用。此语法可独立于应用的修饰符使用：

```
public class Shape
{
    public virtual void Draw() =>
        Console.WriteLine($"Shape with {Position} and {Size}");
}
```

也可以将属性声明为 virtual。对于 virtual 或被重写的属性，语法与非 virtual 属性相同，只是在定义中添加了 virtual 关键字。语法如下：

```
public virtual Size Size { get; set; }
```

当然，也可以为 virtual 属性使用完整的属性语法。以下代码片段使用了 C# 7 表达式体属性访问器：

```
private Size _size;
public virtual Size Size
{
    get => _size;
    set => _size = value;
}
```

为简单起见，以下讨论主要关注方法，但同样适用于属性。

C# 中虚函数背后的概念与标准 OOP 概念相同。你可以在派生类中重写一个 virtual 函数；当调用方法时，会调用适合对象类型的相应方法。在 C# 中，函数默认不是 virtual（构造函数除外），但可以显式声明为 virtual。这遵循了 C++ 方法论：出于性能原因，除非另有说明，否则函数不是 virtual。相比之下，在 Java 中，所有函数都是 virtual。不过，C# 与 C++ 语法不同，因为它要求你在派生类的函数重写另一个函数时使用 override 关键字进行声明（代码文件 VirtualMethods/DerivedShapes.cs）：

```
public class Rectangle : Shape
{
    public override void Draw() =>
        Console.WriteLine($"Rectangle with {Position} and {Size}");
}
```

这种方法重写语法消除了 C++ 中可能轻易出现的潜在运行时错误：当派生类中的方法签名与基类版本无意中略有不同时，会导致方法无法重写基类版本。在 C# 中，这会被捕获为编译时错误，因为编译器会看到标记为 override 的函数，但找不到可供其重写的基类方法。

Size 和 Position 类型重写了 ToString 方法。该方法在基类 object 中声明为 virtual：

```
public class Position
{
    public int X { get; set; }
    public int Y { get; set; }
    public override string ToString() => $"X: {X}, Y: {Y}"
}
```

```
public class Size
{
    public int Width { get; set; }
    public int Height { get; set; }
    public override string ToString() => $"Width: {Width}, Height: {Height}"
}
```

> 注意 基类 Object 的成员在第 3 章中有说明。

> 注意 重写基类方法时，签名（所有参数类型和方法名）和返回类型必须完全匹配。如果不是这种情况，则可以创建一个不重写基类成员的新成员。

在 Main 方法中，实例化一个名为 r 的矩形，初始化其属性，并调用 Draw 方法（代码文件 VirtualMethods/Program.cs）：

```
var r = new Rectangle();
r.Position.X = 33;
r.Position.Y = 22;
r.Size.Width = 200;
r.Size.Height = 100;
r.Draw();
```

运行程序以查看 Draw 方法的输出：

Rectangle with X: 33, Y: 22 and Width: 200, Height: 100

成员字段和静态函数都不能声明为 virtual。这个概念对于除实例函数成员以外的任何类成员都没有意义。

## 多态性

使用多态性时，被调用的方法是在运行时动态确定的，而不是在编译时确定的。编译器会创建一个虚方法表（vtable），列出运行时可以调用的方法，并根据运行时的类型调用方法。

让我们看一个示例。DrawShape 方法接收一个 Shape 参数，并调用 Shape 类的 Draw 方法（代码文件 VirtualMethods/Program.cs）：

```
public static void DrawShape(Shape shape) => shape.Draw();
```

使用之前创建的矩形来调用该方法。尽管该方法声明接收一个 Shape 对象，但任何从 Shape 派生的类型（包括 Rectangle）都可以传递给此方法：

运行程序以查看 Rectangle.Draw 方法而非 Shape.Draw 方法的输出。输出行以 Rectangle 开头。如果基类的方法不是 virtual 或派生类的方法未被重写，则将使用声明对象类型（即 Shape）的 Draw 方法，因此输出将以 Shape 开头：

Rectangle with X: 33, Y: 22 and Width: 200, Height: 100

## 方法隐藏

如果在基类和派生类中都声明了具有相同签名的方法，但这些方法分别未声明为 virtual 和 override 修饰符，则派生类版本被认为隐藏了基类版本。

在大多数情况下，你希望重写方法而不是隐藏它们。通过隐藏方法，你可能会为给定的类实例调用错误的方法。然而，如以下示例所示，C# 语法旨在确保开发者在编译时收到关于此潜在问题的警告，因此如果你确实有意隐藏方法，这样做更安全。这也为类库开发者带来了版本控制方面的好处。

假设你在类库中有一个名为 Shape 的类：

```
public class Shape
{
    // various members
}
```

将来某个时间点，你编写一个名为 Ellipse 的派生类，为 Shape 基类添加一些功能。特别是，你添加了一个名为 MoveBy 的方法，该方法在基类中不存在：

```
public class Ellipse: Shape
{
    public void MoveBy(int x, int y)
    {
        Position.X += x;
        Position.Y += y;
    }
}
```

稍后，基类的开发者决定扩展基类功能，并巧合地添加了一个也称为 MoveBy、具有与你相同的名称和签名的方法；然而，它可能不执行相同的操作。这个新方法可能被声明为 virtual，也可能不是。

如果你重新编译派生类，会因为潜在的方法冲突而收到编译器警告。然而，也很容易发生在不重新编译派生类的情况下使用新基类；它只是替换了基类程序集。基类程序集可以安装在全局程序集缓存中（许多框架程序集都是这样做的）。

现在假设基类的 MoveBy 方法被声明为 virtual，并且基类本身调用 MoveBy 方法。将调用哪个方法？是基类的方法，还是之前定义的派生类的 MoveBy 方法？因为派生类的 MoveBy 方法未使用 override 关键字定义（这在之前是不可能的，因为基类的 MoveBy 方法当时不存在），编译器假设派生类的 MoveBy 方法是一个完全不同的方法，与基类的方法没有任何关系；它只是名称相同。该方法的处理方式与其名称不同完全相同。

编译 Ellipse 类会生成一个编译警告，提醒你使用 new 关键字来隐藏方法。在实践中，不使用 new 关键字具有相同的编译结果，但可以避免编译器警告：

```
public class Ellipse: Shape
{
    new public void Move(Position newPosition)
    {
        Position.X = newPosition.X;
        Position.Y = newPosition.Y;
    }
    // ... other members
}
```

除了使用 new 关键字，你还可以重命名方法，或者如果基类方法被声明为 virtual 且用途相同，则重写基类方法。但是，如果其他方法已经调用此方法，简单的重命名可能会导致其他代码中断。

> 注意 new 方法修饰符不应故意用于隐藏基类成员。此修饰符的主要目的是处理版本冲突，并对派生类完成后对基类所做的更改做出反应。

