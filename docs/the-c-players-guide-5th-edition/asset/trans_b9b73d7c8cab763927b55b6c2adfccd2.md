

## LEVEL 41

### 运算符重载

### 速览

- 运算符重载让你可以定义你自己创建的类型上某些运算符的工作方式：+、-、*、/、%、++、--、==、!=、<=、>=、<、>。例如：`public static Point operator +(Point p1, Point p2) => new Point(p1.X + p2.X, p1.Y + p2.Y);`
- 所有运算符都必须是 public 和 static 的。
- 索引器让你可以使用类似属性的语法来定义你的类型上索引运算符的工作方式：`public double this[int index] { get => items[index]; set => items[index] = value; }`
- 自定义转换允许系统将类型转换为你的类型或从你的类型进行转换：`public static implicit operator Point3(Point2 p) => new Point3(p.X, p.Y, 0);`
- 自定义转换可以是隐式的或显式的。当没有数据丢失时使用 `implicit`；当有数据丢失时使用 `explicit`。

内置类型具有一些迄今为止我们的类型所缺少的功能。例如，使用 `int` 时，你可以使用 `+` 运算符进行加法：

```csharp
int a = 2;
int b = 3;
int c = a + b;
```

使用数组、列表和字典时，你可以使用索引运算符：

```csharp
int[] numbers = new int[] { 1, 2, 3 };
numbers[1] = 88;
Console.WriteLine(numbers[1]);
```

你还可以将某些类型转换为其他类型。这段代码将 `char` 转换为 `short`：

```csharp
char theLetterA = 'a';
short theNumberA = (short)theLetterA;
```

你可以定义你创建的类型上运算符、索引器和强制转换的工作方式。这就是本级的主题。

### 运算符重载

在我们的学习过程中，我们遇到了许多不同的运算符。你可以定义这些运算符中某些运算符在你创建的新类型上的工作方式。定义这些运算符的工作方式称为*运算符重载*。例如，**string** 类已经对 **+** 这样做了，以允许像 `"Hello" + "World!"` 这样的操作。

你不能重载所有运算符，但大多数运算符都可以。例如，你可以重载常见的数学运算符：+、-、*、/ 和 %，一元 + 和 −（正号和负号），以及 ++ 和 --。你也可以重载关系运算符（>、<、>=、<=、== 和 !=），但这些必须成对进行。如果你重载了 ==，则也必须重载 !=，< 和 > 也是如此，>= 和 <= 也是如此。你不能直接重载复合赋值运算符（+=、-= 等），但当你重载 + 时，+= 会自动为你处理。你不能重载本节中描述的索引运算符（[ ]），但可以改用下一节中描述的索引器。

在 C# 中你无法发明新的运算符。我想创建我所谓的*营销运算符*，<=>，用于那些"切换后你可能节省 15% 或更多"（*savings* <=> 0.15）的情况。唉，这不可能。（但你随时可以创建一个方法。）

### 定义运算符重载

在重载运算符之前，我们需要一个运算符有意义的类。我们将在这里使用以下 **Point** 记录，但你可以在任何类或结构上重载运算符。

```csharp
public record Point(double X, double Y); // Could have also made a simple class.
```

数学世界中对点相加有明确的定义：将每个对应的分量相加。给定点 **(2, 3)** 和 **(1, 8)**，加法是这样进行的：**(2+1, 3+8)** 或 **(3, 11)**。在代码中定义它如下所示：

```csharp
public record Point(double X, double Y)
{
    public static Point operator +(Point a, Point b) =>
        new Point(a.X + b.X, a.Y + b.Y);
}
```

运算符本质上是一种特殊的静态方法。它们必须同时标记为 **public** 和 **static**，并且你不能在不相关的类型中定义运算符。至少一个参数必须与你放置运算符的类型匹配。

区分运算符和简单静态方法的是 **operator** 关键字以及运算符的符号，而不是名称。

上述代码使用了表达式体，但也可以像任何方法一样使用块体。定义此运算符后，我们可以使用它：

```csharp
Point a = new Point(2, 3);
Point b = new Point(1, 8);

Point result = a + b;
Console.WriteLine($"{result.X}, {result.Y}");
```

让我们举第二个例子：标量乘法。标量乘法是指取一个点并将其乘以一个数字。它的效果是按数字指示的量缩放点。点 (1, 3) 乘以 3 得到点 (1*3, 3*3) 或 (3, 9)。

```csharp
public static Point operator *(Point p, double scalar) =>
    new Point(p.X * scalar, p.Y * scalar);
```

```csharp
public static Point operator *(double scalar, Point p) => p * scalar;
```

我定义了两个 * 运算符，而不是一个。稍后会详细说明，但这两个运算符允许我们这样做：

```csharp
Point p = new Point(1, 3);
Point q = p * 3;
Point r = 3 * p;
```

当运算符使用不同类型时，顺序通常很重要。如果你想支持两种顺序，则必须定义两次运算符，每种顺序一次。一个可以调用另一个，因此你不必复制粘贴代码。如果我们省略第二个定义，该类将支持 p * 3 但不支持 3 * p。

如果你正在定义一元运算符之一，你的运算符只有一个参数，例如这个取负运算符：

```csharp
public static Point operator -(Point p) => new Point(-p.X, -p.Y);
```

### 何时重载运算符

在任何可能重载运算符的情况下，你也可以选择使用方法。你如何决定使用哪个？使用能让你的代码最易理解的版本。使用运算符的语法非常简洁（a - b 比 a.Subtract(b) 短得多），但只有当你的类型中减法的含义直观时，它才能帮助提高可理解性。

## 索引器

你可以通过创建一个或多个索引器来定义索引运算符（[ ]）如何与你的类一起工作。它们与运算符有一些共同点，但与属性更为相似。在某些方面，它们就像带参数的属性，有些人将它们称为带参数的属性。（这有点拗口；我更喜欢索引器。）

下面是简单 Pair 类中索引器的示例：

```csharp
public class Pair
{
    public int First { get; set; }
    public int Second { get; set; }
    public double this[int index]
    {
        get
        {
            if (index == 0) return First;
            else return Second;
        }
        set
        {
            if (index == 0) First = value;
            else Second = value;
        }
    }
}
```

你可以看到这与属性之间的相似之处。两者都有 getter 和 setter，并且 setter 中都有那个隐式 `value` 参数，等等。唯一真正的区别是，你还可以访问方括号中定义的参数——你的索引变量。索引变量在 getter 和 setter 中都可访问。

索引器不必仅限于 **int**。下面的示例允许使用 'a' 和 'b'：

```csharp
public double this[char letter]
{
    get
    {
        if (letter == 'a') return First;
        else return Second;
    }
    set
    {
        if (letter == 'a') First = value;
        else Second = value;
    }
}
```

在这种情况下，我通常建议直接使用 **First** 和 **Second** 属性，但当允许的索引很大或事先未知时，索引器非常有意义。

索引器也可以有多个参数。下面的索引器允许你访问二维数字网格（矩阵）中的项：

```csharp
public int this[int row, int column]
{
    // ...
}
```

一个类型可以根据需要定义任意数量的索引器，只要它们的参数不同即可。

### 索引初始化器语法

任何定义索引器的类型都可以利用*索引初始化器语法*。与对象初始化器语法类似，你可以使用它通过索引器来设置对象：

```csharp
Pair p = new Pair()
{
    [0] = 1,
    [1] = -4
};
```

上述代码几乎与以下代码相同：

```csharp
Pair p = new Pair();
p[0] = 1;
p[1] = -4;
```

也许更能说明这种语法的是 **Dictionary** 类。下面的代码使用索引初始化器语法根据名称设置颜色字典：

