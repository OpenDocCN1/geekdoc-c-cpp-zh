

当它被调用时，仿佛是类型为 Action<Derived> 的委托，其参数必须为 Derived 类型。此参数始终可以安全地传递给底层方法，因为该方法的参数为 Base 类型。

一般来说，协变类型参数可以用作委托的返回类型，而逆变类型参数可以视为参数类型。

基本上，协变和逆变统称为变体。未设置为协变或逆变的泛型类型参数称为不变。关于公共语言运行时中变体的事实摘要如下：

- 变体类型参数仅限于泛型接口和泛型委托类型。
- 泛型接口或泛型委托类型可以同时拥有协变和逆变类型参数。
- 变体仅适用于引用类型；如果为变体类型参数指定值类型，则该类型参数对于生成的构造类型是不变的。
- 变体不适用于委托组合。也就是说，给定类型为 Action<Derived> 和 Action<Base>（Visual Basic 中为 Action(Of Derived) 和 Action(Of Base)）的两个委托，你不能将第二个委托与第一个组合，尽管结果将是类型安全的。
- 变体允许将第二个委托分配给类型为 Action<Derived> 的变量，但委托只能在类型完全匹配时才能组合。

现在让我们来看下面的示例，以详细说明协变类型参数。该示例定义了两种类型：Base 具有一个名为 PrintBases 的静态方法，该方法接受 IEnumerable<Base>（Visual Basic 中为 IEnumerable(Of Base)）并打印元素。Derived 继承自 Base。该示例创建一个空的 List<Derived>（Visual Basic 中为 List(Of Derived)），并演示该类型可以在不进行强制转换的情况下传递给 PrintBases 并分配给类型为 IEnumerable<Base> 的变量。List<T> 实现 IEnumerable<T>，后者具有一个协变类型参数。

```csharp
using System;
using System.Collections.Generic;
class Base
{
    public static void PrintBases(IEnumerable<Base> bases)
    {
        foreach(Base b in bases)
        {
            Console.WriteLine(b);
        }
    }
}
class Derived : Base
{
    public static void Main()
    {
        List<Derived> dlist = new List<Derived>();
        Derived.PrintBases(dlist);
        IEnumerable<Base> bEnum = dlist;
    }
}
```

## 具有逆变类型参数的泛型接口

多个泛型接口具有逆变类型参数；例如：IComparer<T>、IComparable<T> 和 IEqualityComparer<T>。这些接口仅具有逆变类型参数，因此类型参数仅用作接口成员中的参数类型。

为了说明如何使用逆变类型参数，让我们来看下面的示例。该示例定义了一个带有 Area 属性的抽象（Visual Basic 中为 MustInherit）Shape 类。它还定义了一个实现 IComparer<Shape>（Visual Basic 中为 IComparer(Of Shape)）的 ShapeAreaComparer 类。IComparer<T>.Compare 方法的实现基于 Area 属性的值，因此可以使用 ShapeAreaComparer 按面积对 Shape 对象进行排序。

你还可以观察 Circle 类如何继承 Shape 并重写 Area。该示例创建一个 Circle 对象的 SortedSet<T>，使用接受 IComparer<Circle>（Visual Basic 中为 IComparer(Of Circle)）的构造函数。但是，示例传递的是 ShapeAreaComparer 对象（实现 IComparer<Shape>），而不是 IComparer<Circle>。当代码需要更派生类型（Circle）的比较器时，示例可以传递较不派生类型（Shape）的比较器，因为 IComparer<T> 泛型接口的类型参数是逆变的。

同时，该方法的参数类型（Shape）比正在传递的类型（Circle）派生程度低，因此调用是类型安全的。逆变使 ShapeAreaComparer 能够对任何单一类型的集合以及从 Shape 派生的类型的混合集合进行排序。⁸
⁸ https://csisolutions.wordpress.com/tag/generic-type/, Wordpress

```csharp
using System;
using System.Collections.Generic;

abstract class Shape
{
    public virtual double Area { get {
    return 0; }}
}

class Circle : Shape
{
    private double r;
    public Circle(double radius) { r = radius; }
    public double Radius { get { return r; } }
    public override double Area { get {
    return Math.PI * r * r; }}
}

class ShapeAreaComparer : System.Collections.Generic.IComparer<Shape>
{
    int IComparer<Shape>.Compare(Shape a,
    Shape b)
    {
    if (a == null) return b == null ?
    0 : -1;
    return b == null? 1 : a.Area.CompareTo(b.Area);
    }
}
class Program
{
    static void Main()
    {
        // You can pass ShapeAreaComparer,
        // which implements IComparer<Shape>,
        // even though the constructor for
        // SortedSet<Circle> expects
        // IComparer<Circle>, because type
        // parameter T of IComparer<T> is
        // contravariant.
        SortedSet<Circle> circlesByArea =
        new SortedSet<Circle>(new ShapeAreaComparer())
        { new Circle(7.2), new Circle(100), null, new Circle(.01) };
        foreach (Circle c in circlesByArea)
        {
            Console.WriteLine(c == null? "null" :
            "Circle with area " + c.Area);
        }
    }
}
/* This code example produces the following
output:
null
Circle with area 0.00031458979
Circle with area 162.8613162095
Circle with area 31415.92653
*/
```

# C# 中的函数式编程和 Lambda

## 本章内容

- 函数式编程
- Lambda 表达式
- LINQ

我们在上一章中介绍了泛型及其方法，现在将讨论函数式编程。函数式编程及其概念对于软件行业和数据驱动型应用程序变得越来越重要。但是，要从函数式编程中受益，我们不必使用像 Haskell 这样严格的函数式语言。

C# 通过委托支持高阶函数。这意味着我们可以将函数作为参数接受，也可以返回函数。换句话说，函数在 C# 中是一等公民，这意味着我们可以像函数式语言一样以函数式方式构建程序。

函数式编程比计算机更古老。它基本源于数理逻辑（λ演算）。在函数式编程中，我们使用函数进行编程，函数不会更改或突变任何内容。它们将输入映射到输出。

## 函数式编程

函数式编程是一种编程范式，开发者尝试将一切都绑定为纯数学函数风格。程序员构建函数并将其发送给计算机后，就轮到计算机执行其工作了。一般来说，计算机的角色是评估函数中的表达式并返回结果。我们可以把计算机想象成计算器，因为它会分析函数中的表达式，并以打印格式将结果输出给用户。计算器将评估由作为参数传递的变量和构成函数体的表达式组成的函数。它们的值替换表达式中的变量。我们可以使用代数运算符给出简单表达式和复合表达式。由于没有赋值的表达式永远不会改变值，子表达式只需评估一次。

假设函数中有表达式 3 + 5。计算机会在彻底评估后立即返回 8 作为结果。然而，这只是计算机在评估表达式时行为的一个简单示例。程序员可以通过在函数中创建复杂的定义和表达式来增强计算机的能力。计算机不仅可以评估简单表达式，还可以评估复杂计算，而表达式是一种声明式编程风格。其主要关注点是如何解决问题，而不是指令式风格（其中确切的方向是如何解决问题）。它使用表达式而不是语句。表达式被评估以创建值，而语句被执行以分配变量。

## 函数式编程的优点¹

- 纯函数使推理我们的代码变得更简单。

帮助我们更好地理解一段代码的最重要的事情之一，是知道变化的来源是什么。这一点至关重要，因为如果我们确切知道一段代码做了什么和没做什么，那么我们就可以更有信心地修改代码。这种代码清晰度带来的另一个好处是，当我们需要在系统中查找问题或进行调试时。

- 测试纯函数更容易。

