

## 调用基类版本的方法

C# 有一种特殊语法，用于从派生类中调用基类版本的方法：`base.<MethodName>`。例如，你在基类 `Shape` 中声明了 `Move` 方法，并希望在派生类 `Rectangle` 中调用它，以使用基类的实现。要添加派生类的功能，可以使用 `base` 调用它（代码文件 VirtualMethods/Shape.cs）：

```csharp
public class Shape
{
    public virtual void Move(Position newPosition)
    {
        Position.X = newPosition.X;
        Position.Y = newPosition.Y;
        Console.WriteLine($"{nameof(Shape)} moves to {Position}");
    }
    //...other members
}
```

`Move` 方法在 `Rectangle` 类中被重写，以向控制台添加术语 `Rectangle`。写入此文本后，使用 `base` 关键字调用基类的方法（代码文件 VirtualMethods/ConcreteShapes.cs）：

```csharp
public class Rectangle: Shape
{
    public override void Move(Position newPosition)
    {
        Console.WriteLine("Rectangle ");
        base.Move(newPosition);
    }
    //...other members
}
```

现在将矩形移动到新位置（代码文件 VirtualMethods/Program.cs）：

```csharp
r.Move(new Position { X = 120, Y = 40 });
```

运行应用程序，查看 `Rectangle` 和 `Shape` 类中 `Move` 方法产生的输出：

Rectangle moves to X: 120, Y: 40

> **注意** 使用 `base` 关键字，可以调用基类的任何方法——而不仅仅是被重写的方法。

## 抽象类和方法

C# 允许将类和方法声明为抽象。抽象类不能被实例化，而抽象方法没有实现，必须在任何非抽象派生类中重写。显然，抽象方法自动是虚拟的（虽然你不需要提供 `virtual` 关键字，如果这样做会导致语法错误）。如果任何类包含任何抽象方法，该类也是抽象的，并且必须声明为抽象类。

让我们将 `Shape` 类更改为抽象类。这样一来，就必须从此类派生。新方法 `Resize` 被声明为抽象，因此它不能在 `Shape` 类中有任何实现（代码文件 VirtualMethods/Shape.cs）：

```csharp
public abstract class Shape
{
    public abstract void Resize(int width, int height); // abstract method
}
```

从抽象基类派生类型时，必须实现所有抽象成员。否则，编译器会报错：

```csharp
public class Ellipse : Shape
{
    public override void Resize(int width, int height)
    {
        Size.Width = width;
        Size.Height = height;
    }
}
```

当然，实现也可以如下示例所示。抛出类型为 NotImplementedException 的异常也是一种实现，只不过不是本意的实现，通常只是开发过程中的临时实现：

```csharp
public override void Resize(int width, int height)
{
    throw new NotImplementedException();
}
```

> 注意 异常在第 14 章“错误和异常”中有详细说明。

使用抽象 Shape 类和派生的 Ellipse 类，你可以声明一个 Shape 类型的变量。你不能实例化它，但可以实例化一个 Ellipse 并将其赋值给 Shape 变量（代码文件 VirtualMethods/Program.cs）：

```csharp
Shape s1 = new Ellipse();
DrawShape(s1);
```

## 密封类和方法

如果不允许创建从你的类派生的类，则你的类应该是密封的。向类添加 sealed 修饰符不允许创建其子类。密封方法意味着无法重写此方法。

```csharp
sealed class FinalClass
{
    //...
}
class DerivedClass: FinalClass // wrong. Cannot derive from sealed class.
{
    //...
}
```

你最可能将类或方法标记为 sealed 的情况是，当该类或方法是你正在编写的库、类或其他类的内部操作时，以确保任何试图重写其某些功能的行为都可能导致代码不稳定。例如，也许你没有测试继承，也没有为继承的设计决策进行投资。如果是这种情况，最好将你的类标记为 sealed。

密封类还有另一个原因。使用密封类时，编译器知道不可能存在派生类，因此可减少或消除用于虚拟方法的虚拟表，从而提高性能。string 类是密封的。据我所知，没有任何应用程序不使用字符串，因此最好让此类型尽可能高效。将类设为密封是对编译器的一个良好提示。

将方法声明为 sealed 的目的与类类似。该方法可以是来自基类的重写方法，但在以下示例中，编译器知道另一个类无法扩展此方法的虚拟表；它到此结束。

```csharp
class MyClass: MyBaseClass
{
    public sealed override void FinalMethod()
    {
        // implementation
    }
}

class DerivedClass: MyClass
{
    public override void FinalMethod() // wrong. Will give compilation error
    {
    }
}
```

要在方法或属性上使用 sealed 关键字，它必须首先从基类重写。如果你不希望基类中的方法或属性被重写，那么请不要将其标记为 virtual。

## 派生类的构造函数

第 3 章讨论了如何将构造函数应用于单个类。当你开始为层次结构中的类定义自己的构造函数时，会出现一个有趣的问题，这些类继承自可能也有自定义构造函数的其他类。

假设你没有为任何类定义显式构造函数。这意味着编译器为所有类提供默认的零初始化构造函数。幕后实际上发生了很多事情，但编译器能够安排使得整个类层次结构中一切运行良好，并且每个类中的每个字段都初始化为其默认值。然而，当你添加自己的构造函数时，你实际上是在接管构造过程。这会影响整个派生类层次结构，因此你必须确保不会无意中做任何阻止层次结构中构造顺利进行的事情。

你可能会好奇，派生类为什么会有特殊问题。原因是，当你创建派生类的实例时，不止一个构造函数在起作用。你实例化的类的构造函数本身不足以初始化该类；基类的构造函数也必须被调用。这就是为什么我们一直在讨论层次结构中的构造过程。

使用前面的 Shape 类型示例，属性已使用自动属性初始化器进行初始化：

```csharp
public class Shape
{
    public Position Position { get; } = new Position();
    public Size Size { get; } = new Size();
}
```

幕后，编译器为类创建一个默认构造函数，并将属性初始化器移动到此构造函数中：

```csharp
public class Shape
{
    public Shape()
    {
        Position = new Position();
        Size = new Size();
    }

    public Position Position { get; };
    public Size Size { get; };
}
```

当然，实例化从 Shape 类派生的 Rectangle 类型时，Rectangle 需要 Position 和 Size，因此在构造派生对象时会调用基类的构造函数。

如果你不在默认构造函数中初始化成员，编译器会自动将引用类型初始化为 null，将值类型初始化为 0。布尔类型初始化为 false。布尔类型是值类型，false 与 0 相同，因此适用于布尔类型的也是同一规则。

对于 Ellipse 类，如果基类定义了默认构造函数，并且你可以接受将所有成员初始化为默认值，则无需创建默认构造函数。当然，你仍然可以提供一个构造函数，并使用构造函数初始化器调用基类构造函数：

```csharp
public class Ellipse : Shape
{
    public Ellipse()
    : base()
    {
    }
}
```

构造函数始终按照层次结构的顺序调用。System.Object 类的构造函数首先被调用，然后继续沿层次结构向下，直到编译器到达正在实例化的类。对于实例化 Ellipse 类型，Shape 构造函数在 object 构造函数之后调用，然后是 Ellipse 构造函数。这些构造函数中的每一个都处理其自身类中字段的初始化。

现在，对 Shape 类的构造函数进行更改。不要使用 Size 和 Position 属性进行默认初始化，而是在构造函数中赋值（代码文件 InheritanceWithConstructors/Shape.cs）：

```csharp
public abstract class Shape
{
    public Shape(int width, int height, int x, int y)
    {
        Size = new Size { Width = width, Height = height };
        Position = new Position { X = x, Y = y };
    }

    public Position Position { get; }
    public Size Size { get; }
}
```

删除默认构造函数并重新编译程序后，Ellipse 和 Rectangle 类无法编译，因为编译器不知道应该将哪些值传递给基类的唯一非默认构造函数。在这里，你需要在派生类中创建一个构造函数，并使用构造函数初始化器初始化基类构造函数（代码文件 InheritanceWithConstructors/ConcreteShapes.cs）：

```csharp
public Rectangle(int width, int height, int x, int y)
: base(width, height, x, y)
{
}
```

将初始化放在构造函数块内太晚了，因为基类的构造函数在调用派生类的构造函数之前被调用。这就是为什么有一个在构造函数块之前声明的构造函数初始化器。

如果你想允许使用默认构造函数创建 Rectangle 对象，仍然可以这样做。即使基类的构造函数没有默认构造函数，也可以这样做。你只需要如示例所示，在构造函数初始化器中为基类构造函数赋值。在以下代码片段中，使用了命名参数，因为否则很难区分传递的 width、height、x 和 y 值。

