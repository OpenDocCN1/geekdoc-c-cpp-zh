
将 shape 字段实例化为新的 Ellipse 对象。Circle 类的完整代码应如下所示：

```csharp
class Circle : DrawingShape, IDraw, IColor
{
    public Circle(int radius) : base(radius)
    {
    }

    public override void Draw(Canvas canvas)
    {
        if (this.shape != null)
        {
            canvas.Children.Remove(this.shape);
        }
        else
        {
            this.shape = new Ellipse();
        }

        base.Draw(canvas);
    }
}
```

- 8. 在“调试”菜单上，单击“启动但不调试”。当“绘图垫”窗口出现时，验证当你在窗口中左键单击时出现 Square 对象，当你在窗口中右键单击时出现 Circle 对象。
- 9. 关闭“绘图垫”窗口，并返回到 Visual Studio。

在本章中，你已了解如何定义和实现接口及抽象类。下表总结了在为接口和类定义方法时，各种有效（yes）、无效（no）和必需（required）的关键字组合。

| 关键字 | 接口 | 抽象类 | 类 | 密封类 | 结构 |
|---|---|---|---|---|---|
| abstract | 否 | 是 | 否 | 否 | 否 |
| new | 是¹ | 是 | 是 | 是 | 否² |
| override | 否 | 是 | 是 | 是 | 否³ |
| private | 否 | 是 | 是 | 是 | 是 |
| protected | 否 | 是 | 是 | 是 | 否⁴ |
| public | 否 | 是 | 是 | 是 | 是 |
| sealed | 否 | 是 | 是 | 必需 | 否 |
| virtual | 否 | 是 | 是 | 否 | 否 |

¹ 接口可以扩展另一个接口，并引入具有相同签名的新方法。
² 结构隐式派生自 System.Object，其中包含结构可以隐藏的方法。
³ 结构隐式派生自 System.Object，其中不包含虚方法。
⁴ 结构是隐式密封的，不能被派生。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 14 章。
- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到“保存”对话框，单击“是”并保存项目。

## 第 13 章 快速参考

| 要 | 执行操作 |
|---|---|
| 声明接口 | 使用 interface 关键字。例如：<br>interface IDemo<br>{<br> string Name();<br> string Description();<br>} |
| 实现接口 | 使用与类继承相同的语法声明类，然后实现接口的所有成员函数。例如：<br>class Test : IDemo<br>{<br> public string IDemo.Name()<br> {<br> ...<br> }<br> public string IDemo.Description()<br> {<br> ...<br> }<br>} |
| 创建只能用作基类且包含抽象方法的抽象类 | 使用 abstract 关键字声明类。对于每个抽象方法，使用 abstract 关键字声明方法且不带方法体。例如：<br>abstract class GrazingMammal<br>{<br> abstract void DigestGrass();<br> ...<br>} |
| 创建不能用作基类的密封类 | 使用 sealed 关键字声明类。例如：<br>sealed class Horse<br>{<br> ...<br>} |

## 第 14 章
### 使用垃圾回收和资源管理

完成本章后，你将能够：

- 使用垃圾回收管理系统资源。
- 使用析构函数编写在对象终结时运行的代码。
- 编写 try/finally 语句，以异常安全的方式在已知时间点释放资源。
- 编写 using 语句，以异常安全的方式在已知时间点释放资源。

你在前面的章节中已了解如何创建变量和对象，并且应当理解创建变量和对象时内存是如何分配的。（以防你不记得，值类型在栈上创建，引用类型从堆中分配内存。）计算机的内存不是无限的，因此当变量或对象不再需要时，必须回收内存。值类型在超出作用域时会被销毁并回收其内存。这是简单的部分。引用类型呢？你使用 new 关键字创建对象，但对象如何以及何时被销毁？本章正是讲述此内容。

### 对象的生存期

首先，让我们回顾创建对象时会发生什么。

你通过使用 new 运算符创建对象。下面的示例创建你在第 13 章“创建接口和定义抽象类”中遇到的 Square 类的新实例：

```csharp
Square mySquare = new Square(); // Square is a reference type
```

从你的角度来看，new 操作是原子的，但底层对象创建实际上是一个两阶段过程：

- 1. new 操作从堆中分配一块原始内存。你无法控制对象创建的这一阶段。
- 2. new 操作将一块原始内存转换为对象；它必须初始化该对象。你可以通过使用构造函数来控制这一阶段。

> **注意** C++ 程序员应注意，在 C# 中，你不能重载 `new` 以控制分配。

创建对象后，你可以使用点运算符 (.) 访问其成员。例如，`Square` 类包含一个名为 `Draw` 的方法，你可以运行：

```csharp
mySquare.Draw();
```

> **注意** 此代码基于从 `DrawingShape` 抽象类继承且未显式实现 `IDraw` 接口的 `Square` 类版本。有关详细信息，请返回第 13 章查看。

你可以让其他引用变量引用同一个对象：

```csharp
Square referenceToMySquare = mySquare;
```

你可以创建多少个对象的引用？随你便！这会影响对象的生存期。运行时必须跟踪所有这些引用。如果变量 `mySquare` 消失（超出作用域），其他变量（如 `referenceToMySquare`）可能仍然存在。对象的生存期不能绑定到特定的引用变量。只有当对它的 **所有** 引用都消失时，才能销毁对象并回收其内存。

与对象创建一样，对象销毁也是一个两阶段过程。销毁的两个阶段与创建的两个阶段完全对应：

- 1. 运行时必须执行一些清理工作。你可以通过编写析构函数来控制此过程。
- 2. 运行时将以前属于对象的内存返回到堆中；对象所占用的内存必须被释放。你无法控制这一阶段。

销毁对象并将内存返回到堆的过程称为垃圾回收。

> **注意** C++ 程序员应注意，C# 没有 delete 运算符。运行时控制对象何时被销毁。

### 编写析构函数

你可以使用析构函数在对象被垃圾回收时执行所需的任何清理工作。析构函数是一种特殊方法，有点像构造函数，只不过运行时会在对象的最后一个引用消失后调用它。编写析构函数的语法是波浪号 (~) 后跟类名。例如，下面是一个简单的类，它在构造函数中递增静态变量并在析构函数中递减同一静态变量，以统计现有实例的数量：

```csharp
class Tally
{
    public Tally()
    {
        this.instanceCount++;
    }

    ~Tally()
    {
        this.instanceCount--;
    }

    public static int InstanceCount()
    {
        return this.instanceCount;
    }

    ...

    private static int instanceCount = 0;
}
```

析构函数有一些非常重要的限制：

- 析构函数仅适用于引用类型。你不能在值类型（如 struct）中声明析构函数。

```csharp
struct Tally
{
    ~Tally() { ... } // compile-time error
}
```

- 你不能为析构函数指定访问修饰符（如 public）。你永远不会在自己的代码中调用析构函数——运行时的一部分（即垃圾回收器）会为你执行此操作。

```csharp
public ~Tally() { ... } // compile-time error
```

- 析构函数不能接受任何参数。同样，这是因为你永远不会自己调用析构函数。

```csharp
~Tally(int parameter) { ... } // compile-time error
```

在内部，C# 编译器会自动将析构函数转换为 Object.Finalize 方法的重写。编译器将以下析构函数转换为：

```csharp
class Tally
{
    ~Tally() { // your code goes here }
}
```
