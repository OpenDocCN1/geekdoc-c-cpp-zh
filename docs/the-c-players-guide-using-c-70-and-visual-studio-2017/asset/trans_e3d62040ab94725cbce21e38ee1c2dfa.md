
yield return 语法不能在任何地方使用，只能在返回 `IEnumerator<T>` 或 `IEnumerable<T>` 及其非泛型对应类型的方法内使用。

## 命名迭代器

实现迭代器的第二种方法。与其实现 `IEnumerable<T>` 接口并添加 `GetEnumerator` 方法不同，你可以创建一个返回 `IEnumerable<T>` 的方法。然后你可以随时在 `foreach` 循环中使用此方法。这种方法允许你为单个数据集合类拥有多个迭代器，并允许这些方法带有参数：

```csharp
class Counter
{
    public IEnumerable<int> CountUp(int start, int end)
    {
        int current = start;
        while (current < end)
        {
            yield return current;
            current++;
        }
    }

    public IEnumerable<int> CountDown(int start, int end)
    {
        int current = start;
        while (current > end)
        {
            yield return current;
            current--;
        }
    }
}
```

然后你可以这样调用这些迭代器：

```csharp
Counter counter = new Counter();

foreach (int number in counter.CountUp(5, 50))
    Console.WriteLine(number);

foreach (int number in counter.CountDown(100, 90))
    Console.WriteLine(number);
```

## 常量

我们花了很多时间讨论变量。顾名思义，变量的内容……嗯……是可以变化的。但有时我们想要给某个东西赋值并防止它再次更改。C# 提供了两种解决方法：`const` 和 `readonly` 关键字。

如果你用其中任何一个标记变量，那么以后将不允许更改变量的值。两者有细微差别。让我们先从 `const` 关键字开始。在本书中，我们多次使用了 `Math.PI`。如果我们自己创建一个 `Math.PI` 变量，可以使用 `const` 关键字这样定义 `PI`：

```csharp
public const double PI = 3.1415926;
```

添加 `const` 告诉编译器我们正在为其赋值，并且它永远不会改变。事实上，如果我们在程序的某个地方尝试为其赋值，将会得到编译器错误。如果你有一个已知永远不会改变的值，最好通过添加 `const` 关键字将其设为常量。这样，没有人会意外地搞乱它。

任何标记为 const 的内容都会自动被视为 static。由于这是默认（且必需）的，你不需要（也不能）自己将其设为 static。

readonly 关键字与此类似，但有一个重要区别。任何标记为 const 的内容必须在程序编译时立即赋值。因此，它们通常被称为编译时常量。标记为 readonly 的内容仍然可以在构造函数或声明处赋值，但之后不能再赋值。这些被称为运行时常量。

运行时常量在编译时是未知的，但一旦被赋值，就无法修改。例如，我们可以创建一个 Point 类，以这种方式存储 x 和 y 坐标：一旦创建，就无法更改这些值。

```csharp
public class Point
{
    private readonly double x;
    private readonly double y;

    public double X { get { return x; } } // We could have also just used a readonly property
    public double Y { get { return y; } } // for these, but this illustrates the point well.

    public Point(double x, double y)
    {
        this.x = x;
        this.y = y;
    }
}
```

然后我们可以使用这个类，创建两个值不同的点，但两者都不可更改：

```csharp
Point p1 = new Point(5, -2);
Point p2 = new Point(-3, 7);
```

顺便说一句，这是构建不可变类型的绝佳方式，就像我们在第 21 章中讨论的那样。

## 特性

特性允许你向代码元素添加元数据。它们可以添加到你创建的类型或其成员上。它们甚至可以应用于方法的参数和返回类型。

这些特性可以由编译器、外部代码工具（如单元测试框架）检测到，甚至可以在代码运行时使用反射进行检测。（我们稍后将讨论反射。）

.NET 平台附带了数百种特性类型。我们无法全部介绍。当你学习使用特性的工具时，它会引导你了解需要了解的特性。

但为了说明特性的使用基础，我们将查看一个名为 Obsolete 特性的特定但简单的特性。你可以使用它来标记过时且不应再使用的类和方法。要将特性应用于方法，请将特性名称放在方括号（[ 和 ]）中，位于元素上方：

```csharp
[Obsolete]
private void OldDeadMethod()
{
}
```

取决于特性所在的命名空间，它们可能需要额外的 using 指令。

编译器使用这个特定的特性来检测对过时方法的调用，并向程序员发出警告。如果你使用带有此特性的方法，你会在错误列表中看到一条警告，告知你这一点。

许多特性都有可设置的某些参数，包括 Obsolete 特性：

```csharp
[Obsolete("Use NewDeadMethod instead.", true)]
private void OldDeadMethod()
{
}
```

在这种情况下，第一个参数是将在警告消息中显示的文本，第二个参数指示编译器是否应将问题视为错误而不是警告。

特性只是派生自 Attribute 类的类，你可以创建自己的特性。当我们使用特性时，本质上是在为该类调用构造函数。

可以将多个特性应用于一个元素：

```csharp
[Attribute1]
[Attribute2]
[Attribute3]
public class MagicClass
{
}
```

创建特性时，人们通常会在特性名称末尾加上 Attribute（例如 ObsoleteAttribute）。在这种情况下，你可以使用 [Obsolete] 或较长的 [ObsoleteAttribute]。

有关如何创建自己的特性的具体说明，请参见：http://msdn.microsoft.com/en-us/library/84a2f5e6.aspx。

## 'nameof' 运算符

想要对属性、方法、类型或其他代码片段的名称做些什么，这是非常常见的需求。除此之外，这在调试以及在 WPF 或 Windows Forms 等 UI 框架中进行数据绑定时非常有用，因为在这些框架中经常使用属性名称。

让我们考虑一个与调试相关的非常简单的示例，我们想要打印出对象的属性及其值。假设我们有如下的 Book 类：

```csharp
class Book
{
    public string Title { get; set; }
    private string Author { get; set; }
    private int Pages { get; set; }
    private int WordCount { get; set; }

    public Book(string title)
    {
        this.Title = title;
    }
}
```

假设我们想要重写 ToString 方法以显示每个属性的值：

```csharp
public override string ToString()
{
    return $"[Book Title={Title} Author={Author} Pages={Pages} WordCount={WordCount}]";
}
```

这样我们就可以通过将其写入控制台窗口或在 Visual Studio 的调试器中查看书籍的详细信息，揭示所有属性的值。它将显示如下：

```
[Book Title=There and Back Again Author=Bilbo Baggins Pages=118 WordCount=54386]
```

这都很好，但当我们决定更改某个名称时会发生什么？例如，假设我们决定将 WordCount 重命名为 Words 以与 Pages 属性对应。重构属性名称很容易（Ctrl + R, Ctrl + R），但在这种情况下，我们的文本保持不变。我们仍然会打印出相同的文本，但现在名称不正确了。

这时 nameof 运算符就派上用场了。nameof 运算符允许你引用变量、类型或成员，编译器会将其转换为与名称匹配的字符串。例如，考虑以下 nameof 运算符的用法：

```csharp
Book book = new Book("There and Back Again") { Author = "Bilbo Baggins", Pages = 118, WordCount = 54386 };
Console.WriteLine(nameof(book));
Console.WriteLine(nameof(Book));
Console.WriteLine(nameof(book.Pages));
```

这将产生以下输出：

```
Book
book
Pages
```

仔细看看它是如何工作的。Microsoft 特意确保它以直观的方式工作。对于类型，它会给出不带命名空间的类型名称。对于变量名，它会给出变量的名称。当你访问像 Book.Pages 这样的属性时，你会得到属性的名称。这种语法很特殊，因为通常你不能这样访问类的属性，除非它们是静态属性（而这里不是）。

如果我们更新本节前面的 ToString 重写以使用 nameof 运算符，可以使代码对代码中的更改更具弹性：

```csharp
public override string ToString()
{
    return $"{nameof(Book)} {nameof(Title)}={Title} {nameof(Author)}={Author} + " +
           $"{nameof(Pages)}={Pages} {nameof(WordCount)}={WordCount}";
}
```

现在，对变量、属性或类名称的任何更改都将在代码中正确反映。

## 'sizeof' 运算符

sizeof 运算符与 nameof 运算符非常相似。出乎意料的是，它返回特定类型的字节大小。

例如，如果你执行 sizeof(int)，它将返回 4，因为 int 类型占用四个字节。如果你忘记了且手头没有方便的参考（比如本书后面的表格），这实际上是确定任何内置类型大小的一种快速便捷的方法。

当你在代码中进行字节操作时，这通常最有用，但这并不适用于你可能制作的所有应用程序。但它确实有其用途。

例如，以下代码将创建一个足够容纳六个整数的字节数组：

```csharp
byte[] byteArray = new byte[sizeof(int) * 4];
```

对于大多数内置类型，sizeof 运算符被视为常量值，decimal 和 string 除外。（也就是说，byte、short、int、long、sbyte、ushort、uint、ulong、float、double、char 和 bool 都有已知的预定义值，这些值会在编译时被替换。）

理论上，任何其他类型都可以与 sizeof 运算符一起使用，但大小更复杂。首先，它不是常量。这意味着它不能放在 const 中。它必须在运行时确定。并且
