

这是程序员所说的 *is-a 关系*，或者 *is-a 特殊类型关系*。它非常普遍，以至于面向对象编程语言有一种特殊的方式来促成这种事情。这被称为 **继承**。继承允许我们创建一个 **Polygon** 类，以及一个基于 **Polygon** 的 **Square** 类。这使得它 *继承*（或复用）其所基于的 **Polygon** 类中的一切。我们对 **Polygon** 类所做的任何更改也会自动反映在 **Square** 类中。

类支持继承，但结构体和其他类型不支持。这是两者之间的关键区别。

## 基类

*基类*（或 *超类* 或 *父类*）是任何被另一个类用于继承的普通类。在我们的讨论中，**Polygon** 类将是一个基类。

例如，我们可以有一个如下所示的类：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Inheritance
{
    // Nothing special about this class. It will be used as the base class.
    class Polygon
    {
        public int NumberOfSides { get; set; }

        public Polygon()
        {
            NumberOfSides = 0;
        }

        public Polygon(int numberOfSides)
        {
            NumberOfSides = numberOfSides;
        }
    }
}
```

## 派生类

*派生类*（或 *子类*）是基于另一个类并对其进行扩展的类。在我们的示例中，**Square** 类是一个基于 **Polygon** 类的派生类。我们会说 **Square** 类是 *派生自* **Polygon** 类的。

你可以像创建任何其他类一样创建派生类，只需添加一小部分来指示其基类是哪个。要指示 **Square** 类派生自 **Polygon** 类，我们使用冒号（":”）并命名基类：

```
class Square : Polygon // Inheritance!
{
    //...
}
```

在类内部，我们只需指示 **Square** 类拥有而 **Polygon** 类没有的任何新内容。我们完成的 **Square** 类可能如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace Inheritance
{
    class Square : Polygon
    {
        public float Size { get; set; }
        public Square(float size)
        {
            Size = size;
            NumberOfSides = 4;
        }
    }
}
```

现在，一个正方形将有一个 **Size** 属性，此外，它还继承了 **Polygon** 类中的实例变量、属性和方法。因此，**Square** 类还有一个从 **Polygon** 类继承的 **NumberOfSides** 属性。

这里还应该提到一点：一个类可以继承自另一个继承自其他类的类。你可以拥有任意多层继承。（不过深层次的层次结构有其自身的一系列问题。）

## 使用派生类

派生类就像任何其他类一样，可以像任何其他类一样用作类型。从基本角度来看，使用它们没有什么特别之处：

```
Polygon polygon = new Polygon(3); // a triangle
Square square = new Square(4.5f); // a square, which is a polygon with 4 sides of length 4.5.
```

但有趣的是，因为计算机知道 **Square** 只是 **Polygon** 的一种特殊类型，所以你实际上可以在任何可以使用 **Polygon** 类型的地方使用 **Square** 类型。毕竟，**Square** 就是 **Polygon**！

```
Polygon polygon = new Square(4.5f);
```

在程序运行时，当我们使用 **polygon** 变量时，我们只能访问 **Polygon** 所拥有的内容。因此，我们可以检查它具有的 **NumberOfSides**。但在程序运行时，我们只能将其视为 **Polygon**。它有可能是 **Square**（或另一个派生类），但计算机不会假设它是。因此，在这种情况下，我们无法自动使用 **Square** 类中创建的内容。因为我们的变量使用 **Polygon** 类型，我们只能处理 **Polygon** 类型定义的内容。

虽然我们可以将 **Square** 放入 **Polygon** 类型的变量中，但不能反过来。你不能将 **Polygon** 对象赋值给类型为 **Square** 的变量，例如：

```
Square square = new Polygon(3); // Does not compile.
```

这是因为虽然所有正方形都是多边形，但并非所有多边形都是正方形。

```
Polygon polygon = new Square(4.5f);

if (polygon is Square)
{
    Square square = (Square) polygon;
    // We can now do what we want with the square.
}
```

## `as` 关键字

除了强制转换，还有另一种方法可以将一个对象类型转换为另一种。这是通过使用 **as** 关键字来完成的，如下所示：

```
Polygon polygon = new Square(4);
Square square = polygon as Square;
```

使用 **as** 关键字与强制转换之间有几个区别，事实证明，在这种情况下使用 **as** 关键字通常是更好的选择。

为了充分理解这一点，让我们假设，除了我们一直在研究的 **Polygon** 和 **Square** 类之外，还有一个 **Triangle** 类。假设我们有一个 **Polygon** 类型的变量，并将其赋值为一个新的 **Triangle** 实例，但随后我们无意中试图将其转换为 **Square**：

```
Polygon polygon = new Triangle();
Square square = (Square) polygon;
```

在这种情况下，程序会崩溃，并给出无效强制转换的错误。另一方面，如果我们使用 **as** 关键字，程序不会崩溃，而是会得到 **null**，我们可以对此做出响应：

```
Polygon polygon = new Triangle();
Square square = polygon as Square;

if (square != null)
{
    // ...
}
```

## 在数组中使用继承

鉴于我们刚才讨论的内容，值得注意的是，你可以创建一个基类数组，并将任何派生类放入其中。这与我们之前看到的非数组变量的情况类似，因此不应该太令人惊讶：

```
Polygon[] lotsOfPolygons = new Polygon[5];
lotsOfPolygons[2] = new Square(2.1f);
lotsOfPolygons[3] = new Triangle();
```

在任何可以使用基类的地方，你始终可以用派生类来替代。

## 构造函数和继承

我之前提到过，在派生类中，所有属性、实例变量和方法都被继承。而构造函数则不是。

你不能使用基类中的构造函数来创建派生类。例如，我们的 **Polygon** 类有一个接受 **int** 的构造函数，用于多边形的边数。你不能使用该构造函数来创建 **Square**。这是有充分理由的。请记住，构造函数是特殊方法，旨在概述如何构建特定类型的新实例。在继承中，基类中的构造函数不知道如何设置派生类的新部分。要创建类的实例，必须使用在该特定类中定义的构造函数之一。

当派生类定义构造函数时，它需要调用基类中的一个构造函数。默认情况下，派生类中的构造函数将使用基类的无参数构造函数。（请记住，如果你自己没有定义任何构造函数，将为你创建一个默认的无参数构造函数。）如果基类没有无参数构造函数，或者你希望派生类中的构造函数使用不同的构造函数，则需要指示要使用哪个构造函数。这是通过使用冒号和 base 关键字以及我们想要使用的构造函数的参数来完成的，如下所示：

```
public Square(float size) : base(size) // Uses the Polygon(int numberOfSides) constructor in the base class.
{
    Size = size;
}
```

## 'protected' 访问修饰符

在过去，我们讨论过 private 和 public 访问修饰符。回顾一下，请记住 public 意味着任何人都可以访问成员（变量、方法、属性等），而 private 意味着你只能从所属类内部访问它。

在继承中，我们增加了另一个选项：protected。如果类的成员使用 protected 可访问性级别，那么类内部以及任何派生类都可以使用它。它比 private 稍宽，但仍比 public 更严格。

如果 Polygon 类将 NumberOfSides 属性设为 protected 而不是 public，那么你可以从 Polygon 类的任何位置以及 Square 类和任何其他派生类访问它，但不能从这些类之外访问。

## 万物的基类：object

不指定任何要继承的类，你创建的任何类仍然派生自一个特殊的基类，它是万物的基类。这就是 object 类。默认情况下，所有类都派生自这个类，除非你指定不同的类。但是，即使你指定不同的类作为基类，该类也将派生自 object 类。如果你沿着继承层次结构向上追溯，一切最终都会回到 object 类。

你可以在代码中使用 object 关键字（它是 System.Object 的别名）来使用此类型。还记得我之前说过，你可以将派生类存储在基类型中，如下面的代码所示吗？

```
Polygon polygon = new Square(4.5f);
```

你也可以将其放入 object 类型中：

```
object anyOldObject = new Square(4.5f);
```

由于 object 类型是所有类的基类，任何和每种类型的对象都可以存储在其中。

## 密封类

可能会有这样一个时刻，你希望防止类被继承。如果你想确保没有人从特定类派生任何东西，就会发生这种情况。

你可以使用 sealed 关键字，通过将其添加到类定义中，使得没有任何东西可以从特定类继承：

```
sealed class Square : Polygon
{
    // ...
}
```

