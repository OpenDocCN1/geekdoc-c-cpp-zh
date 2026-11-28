

## 多个和零参数

Lambda 表达式可以有多个参数。要使用多个参数，只需在括号中列出它们，并用逗号分隔：

```csharp
(x, y) => x * x + y * y;
```

只有一个参数时，括号是可选的，因此在前面的示例中，我省略了它们。

上面的示例也可以改写为如下方法：

```csharp
public int HypotenuseSquared(int x, int y)
{
    return x * x + y * y;
}
```

同样，你也可以编写没有参数的 Lambda 表达式：

```csharp
() => Console.WriteLine("Hello World!")
```

## 类型推断失败与显式类型

C# 编译器的类型推断足够智能，可以查看大多数 Lambda 表达式并推断出你正在使用的变量类型和返回类型，但在某些情况下，类型推断会失败，你必须回退到显式声明正在使用的类型，否则代码无法编译。

如果发生这种情况，你需要显式指定变量的类型，如下所示：

```csharp
(int x) => x % 2 == 0;
```

在 Lambda 表达式中使用显式类型始终是一个选项，而不仅仅是在编译器无法推断类型时才使用。大多数 C# 程序员通常会在可能的情况下利用 Lambda 表达式中的类型推断，但如果你更喜欢这种语法，或者它能让某些特定情况更清晰，请随意使用命名类型，而不仅仅是使用类型推断，即使这不是必需的。

## 语句 Lambda

到目前为止，你已经看到，大多数方法都不止一行。虽然 Lambda 表达式特别适合非常短的单行方法，但有时你会想要一个不止一行的 Lambda 表达式。这会使事情稍微复杂一点，因为现在你需要添加分号、花括号和 `return` 语句，但仍然可以做到：

```csharp
(int x) => { bool isEven = x % 2 == 0; return isEven; }
```

我们之前使用的形式称为*表达式 Lambda*，因为它只包含一个表达式。这种新形式称为*语句 Lambda*。随着语句 Lambda 变长，你可能应该考虑将其提取到自己的方法中。

## Lambda 表达式中的作用域

根据我们迄今所见，Lambda 表达式基本上表现得像普通方法，只是嵌入在代码中并使用不同、更简洁的语法。但现在我要向你展示一些会让你感到困惑的东西。

在 Lambda 表达式内部，你可以访问 Lambda 表达式所在位置的作用域内的变量。例如，请看下面的代码：

```csharp
int cutoffPoint = 5;
List<int> numbers = new List<int>() { 1, 7, 4, 2, 5, 3, 9, 8, 6 };
IEnumerable<int> numbersLessThanCutoff = numbers.Where(x => x < cutoffPoint);
```

如果我们的 Lambda 表达式被转换为方法，我们将无法访问该 **cutoffPoint** 变量。（除非我们将其作为参数提供。）这实际上为 Lambda 表达式的工作方式增加了大量功能，因此了解这一点很有好处。

（顺便说一句，匿名方法也具有相同的功能。）

## 表达式主体成员

Lambda 表达式在 C# 3.0 版本中引入，正如我之前提到的，它的一大吸引力在于语法更加简洁。这对于短方法非常有用，否则定义它们需要大量样板代码。

C# 6.0 进一步扩展了这一点，允许你使用相同的表达式语法在类中定义普通非 Lambda 方法。例如，请看下面的方法：

```csharp
public int ComputeSquare(int value)
{
    return value * value;
}
```

既然我们了解了 Lambda 表达式及其语法，那么指出这个方法也可以使用相同的表达式语法实现是有意义的：

```csharp
public int ComputeSquare(int value) => value * value;
```

只有当方法可以转换为单个表达式时，这才有效。换句话说，我们可以使用表达式 Lambda 语法，但不能使用语句 Lambda 语法。如果我们需要语句 Lambda，我们只需编写普通方法即可。

这种语法不仅限于方法。类型的任何类方法成员都可以使用相同的语法。因此，这包括索引器、运算符重载和属性（但这仅适用于只读属性，其中你的表达式定义 getter 且属性没有 setter）。下面的简单类展示了所有四种用法：

```csharp
public class SomeSortOfClass
{
    // These two private instance variables are used by the methods below.
    private int x;
    private int[] internalNumbers = new int[] { 1, 2, 3 };

    // Property (read-only, no setter allowed)
    public int X => x;

    // Operator overload
    public static int operator +(SomeSortOfClass a, SomeSortOfClass b) => a.X + b.X;

    // Indexer
    public int this[int index] => internalNumbers[index];

    // Normal method
    public int ComputeSquare(int value) => value * value;
}
```

## Lambda 与局部函数

在所有可能使用 Lambda 的地方，你也可以使用局部函数，它在第 28 章中引入。你可能使用 Lambda 的场景也非常适合局部函数，两者甚至可以结合使用，即使用表达式主体的局部函数。为了说明这一点，请考虑以下三个功能等效的方法：

```csharp
public static IEnumerable<int> FindEvenNumbers1(List<int> numbers)
{
    return numbers.Where(x => x % 2 == 0); // Plain lambda expression.
}

public static IEnumerable<int> FindEvenNumbers2(List<int> numbers)
{
    bool IsEven(int number) // Local function.
    {
        return number % 2 == 0;
    }

    return numbers.Where(IsEven);
}

public static IEnumerable<int> FindEvenNumbers3(List<int> numbers)
{
    bool IsEven(int number) => number % 2 == 0; // Expression-bodied local function.
    return numbers.Where(IsEven);
}
```

上述三个选项在功能上等效，但语法相当不同。第一个是普通 Lambda 表达式。这可能是三者中最简洁的一种，对于熟悉 Lambda 表达式的人来说，也非常易读。

第二个是局部函数。它不那么简洁，但有给功能命名的优势。

第三个是带有表达式主体的局部函数。这在某种程度上是两者的折中。

上述每个选项在不同场景下都可能是最佳选择。各有其用途。请为任何给定情况选择产生最易读代码的选项。

> **试一试！**
> 
> Lambda 表达式测验。回答以下问题以检查你的理解。完成后，将你的答案与下面的答案进行核对。如果有遗漏，请回去复习相关章节。
> 
> 1. 判断题。Lambda 表达式是一种特殊的方法。
> 2. 判断题。可以为 Lambda 表达式命名。
> 3. Lambda 表达式中使用什么运算符？
> 4. 将以下内容转换为 Lambda 表达式：`bool IsNegative(int x) { return x < 0; }`
> 5. 判断题。Lambda 表达式只能有一个参数。
> 6. 判断题。Lambda 表达式可以访问其出现所在方法中的局部变量。

## 查询表达式

### 概要

- 查询表达式是 C# 中的一种特殊语句，允许你从数据集合中提取某些部分，并以特定格式或组织方式返回。
- 查询表达式由多个子句组成：
  - from 子句指示正在查询的集合。
  - select 子句指示要返回的特定数据。
  - where 子句在查询中执行筛选。
  - let 子句允许你为查询的一部分命名以便稍后引用。
  - join 子句允许你将多个集合合并在一起。
  - orderby 子句允许你选择结果的顺序。
  - group 子句允许你将一组数据分组或分区为相关块。
  - into 子句在查询原本会终止时继续查询。
- 所有查询都可以使用查询语法或普通方法调用来完成。

你会遇到的常见编程任务之一是：获取数据集合，提取某些部分，并以特定形状或特定方式组织返回。这种数据提取和转换通常称为查询。

以下是一些查询示例：

- 在房地产系统中，你可能需要查找价格低于 300,000 美元且至少有两个浴室和至少三个卧室的房屋。
- 在项目管理工具中，你可能需要搜索某个项目中的所有任务，以找到分配给特定团队成员的任务。
- 在视频游戏中，你可能需要查找游戏世界中爆炸一定距离内且可受损的所有对象。

## LINQ 查询与声明式编程

C# 查询表达式的语法受 SQL 启发，SQL 是一种数据库查询语言。C# 的查询语法称为语言集成查询，简称 LINQ。它实际上与 C# 其余语法有很大不同。LINQ 查询使用了九个在其他地方不使用的关键字。

