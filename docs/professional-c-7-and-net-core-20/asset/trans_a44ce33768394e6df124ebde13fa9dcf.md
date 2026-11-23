

```csharp
public void Foo(int x) =>
Console.WriteLine("Foo(int x)");

public void Foo<T1, T2>(T1 obj1, T2 obj2) =>
Console.WriteLine($"Foo<T1, T2>(T1 obj1, T2 obj2): T1 obj1: {obj1.GetType().Name}, T2 obj2: {obj2.GetType().Name}");

public void Foo<T>(int obj1, T obj2) =>
Console.WriteLine($"Foo<T>(int obj1, T obj2): {obj1.GetType().Name}");

public void Bar<T>(T obj) => Foo(obj);
```

Foo 方法现在可以使用任何参数类型进行调用。示例代码传递 int 和 string 值来调用所有四个 Foo 方法：

```csharp
static void Main()
{
    var test = new MethodOverloads();
    test.Foo(33);
    test.Foo("abc");
    test.Foo("abc", 42);
    test.Foo(33, "abc");
}
```

运行程序，你可以从输出中看到，会选择匹配度最高的方法：

```
Foo(int x)
Foo<T>(T obj), obj type: String
Foo<T1, T2>(T1 obj1, T2 obj2): String, Int32
Foo<T>(int obj1, T obj2): String
```

请注意，调用的方法是在编译时而非运行时定义的。这可以通过添加一个调用 Foo 方法的泛型 Bar 方法并传递泛型参数值来轻松演示：

```csharp
public class MethodOverloads
{
    // ...

    // public void Bar<T>(T obj) =>
    //     Foo(obj);
}
```

现在 Main 方法已更改为调用 Bar 方法并传递 int 值：

```csharp
static void Main()
{
    var test = new MethodOverloads();
    test.Bar(44);
}
```

从控制台输出可以看到，Bar 方法选择的是泛型 Foo 方法，而不是带 int 参数的重载。这是因为编译器在编译时选择 Bar 方法调用的方法。由于 Bar 方法定义了泛型参数，并且存在与该类型匹配的 Foo 方法，因此会调用泛型 Foo 方法。当向 Bar 方法传递 int 值时，运行时不会改变这一点：

```
Foo<T>(T obj), obj type: Int32
```

## 摘要

本章介绍了 CLR 的一个非常重要的特性：泛型。使用泛型类可以创建与类型无关的类，泛型方法允许与类型无关的方法。接口、结构体和委托也可以以泛型方式创建。泛型使新的编程风格成为可能。你已经看到，算法（特别是操作和谓词）可以实现为可与不同类一起使用，并且全部是类型安全的。泛型委托使将算法与集合解耦成为可能。

你将在本书中看到更多泛型特性和用法。第 8 章介绍通常作为泛型实现的委托；第 10 章提供有关泛型集合类的信息；第 12 章“语言集成查询”讨论泛型扩展方法。下一章将重点介绍运算符和强制类型转换。

## 运算符和强制类型转换

### 本章内容

- C# 中的运算符
- 使用 nameof 和空条件运算符
- 隐式和显式转换
- 使用装箱将值类型转换为引用类型
- 比较值类型和引用类型
- 为自定义类型重载标准运算符
- 实现索引运算符
- 通过强制类型转换在引用类型之间进行转换

### 本章的 Wrox.com 代码下载

本章的 Wrox.com 代码下载位于 www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 OperatorsAndCasts 目录中找到。

本章的代码分为以下主要示例：

- OperatorsSample
- BinaryCalculations
- OperatorOverloadingSample
- OperatorOverloadingSample2
- OverloadingComparisonSample
- CustomIndexerSample
- CastingSample

## 运算符和强制类型转换

前几章已介绍使用 C# 编写有用程序所需的大部分内容。本章将继续讨论基本语言元素，并说明 C# 的一些强大功能，这些功能使你能够扩展其功能。

本章介绍了使用运算符的相关信息，包括 C# 6 中添加的运算符，例如空条件运算符和 `nameof` 运算符，以及 C# 7 的运算符扩展，例如使用 `is` 运算符进行模式匹配。本章后面将介绍如何重载运算符。本章还展示了如何在使用运算符时实现自定义功能。

### 运算符

C# 运算符与 C++ 和 Java 运算符非常相似，但存在一些差异。

C# 支持下表列出的运算符：

| 类别 | 运算符 |
| :--- | :--- |
| 算术 | + - * / % |
| 逻辑 | & | ^ ! ~ && || |
| 字符串连接 | + |
| 自增和自减 | ++ -- |
| 位移 | << >> |
| 比较 | == != < > <= >= |
| 赋值 | = += -= *= /= %= &= |= ^= <<= >>= |
| 成员访问（用于对象和结构体） | . |
| 索引（用于数组和索引器） | [] |
| 强制类型转换 | () |
| 条件（三元运算符） | ?: |
| 委托连接和移除（在第 8 章“委托、Lambda 表达式和事件”中讨论） | + - |
| 对象创建 | new |
| 类型信息 | sizeof is typeof as |
| 溢出异常控制 | checked unchecked |
| 间接寻址和地址 | * [] |
| 命名空间别名限定符（在第 2 章“核心 C#”中讨论） | :: |
| 空合并运算符 | ?? |
| 空条件运算符 | ?. ?[] |
| 标识符名称 | nameof() |

注意 请注意，四个特定运算符（sizeof、*、-> 和 &）仅在非安全代码（绕过 C# 类型安全检查的代码）中可用，这在第 17 章“托管和非托管内存”中讨论。

使用 C# 运算符时需要注意的最大陷阱之一是，与其他 C 风格语言一样，C# 为赋值 (=) 和比较 (==) 使用不同的运算符。例如，以下语句表示“让 x 等于三”：

```
x = 3;
```

如果你现在想将 x 与某个值进行比较，则需要使用双等号 ==

幸运的是，C# 的严格类型安全规则防止了在 C 语言中非常常见的错误，即在逻辑语句中执行赋值而不是比较。这意味着在 C# 中，以下语句将生成编译器错误：

```
if (x = 3) // compiler error
{
}
```

习惯使用和号 (&) 字符来连接字符串的 Visual Basic 程序员需要进行调整。在 C# 中，改用加号 (+) 进行连接，而 & 符号表示两个不同整数值之间的逻辑 AND。管道符号 | 使你可以对两个整数执行逻辑 OR。Visual Basic 程序员也可能不认识取模 (%) 算术运算符。它返回除法后的余数，因此，例如，如果 x 等于 7，则 x % 5 返回 2。

在 C# 中你将很少使用指针，因此也很少使用间接运算符。更具体地说，你只会在非安全代码块中使用它们，因为这是 C# 中允许使用指针的唯一位置。指针和非安全代码在第 17 章中讨论。

### 运算符快捷方式

下表显示了 C# 中可用的所有简化赋值运算符：

| 简化运算符 | 等效于 |
|---|---|
| x++, ++x | x = x + 1 |
| x--, --x | x = x - 1 |
| x += y | x = x + y |
| x -= y | x = x - y |
| x *= y | x = x * y |
| x /= y | x = x / y |
| x %= y | x = x % y |
| x &= y | x = x & y |
| x >>= y | x = x >> y |
| x <<= y | x = x << y |
| x |= y | x = x | y |
| x ^= y | x = x ^ y |

你可能会好奇，为什么 `++` 自增运算符和 `--` 自减运算符各有两个示例。将运算符置于表达式 _之前_ 称为 **前缀**；将运算符置于表达式 _之后_ 称为 **后缀**。请注意，它们的行为存在差异。

自增和自减运算符既可以作为完整的表达式，也可以用于表达式之中。当单独使用时，前缀和后缀版本的效果相同，对应于语句 `x = x + 1`。当在较大的表达式中使用时，前缀运算符会在表达式求值 _之前_ 递增 `x` 的值；换句话说，`x` 会被递增，并且新值会在表达式中使用。相反，后缀运算符会在表达式求值 _之后_ 递增 `x` 的值——表达式使用 `x` 的原始值进行求值。以下示例以自增运算符 (`++`) 为例，演示前缀和后缀行为之间的差异（代码文件 `OperatorsSample/Program.cs`）：

```
int x = 5;
if (++x == 6) // true - x is incremented to 6 before the evaluation
{
    Console.WriteLine("This will execute");
}
if (x++ == 7) // false - x is incremented to 7 after the evaluation
{
    Console.WriteLine("This won't!");
}
```

第一个 `if` 条件的求值结果为 `true`，因为 `x` 在表达式求值 _之前_ 从 5 递增到 6。然而，第二个 `if` 语句的条件为 `false`，因为 `x` 仅在整个表达式求值后才递增到 7（此时 `x == 6`）。

前缀和后缀运算符 `--x` 和 `x--` 的行为方式相同，但它们是递减而非递增操作数。

其他简化运算符（例如 `+=` 和 `-=`）需要两个操作数，并用于通过对第一个操作数执行算术或逻辑运算来修改其值。例如，以下两行是等效的：

```
x += 5;
x = x + 5;
```

以下各部分将介绍你在 C# 代码中经常使用的一些主要运算符和强制类型转换运算符。

### 条件表达式运算符 (? :)

条件表达式运算符 (`? :`)（也称为三元运算符）是 `if` ... `else` 结构的简写形式。它之所以得名，是因为它涉及三个操作数。它允许你求解一个条件，如果该条件为 true，则返回一个值；否则返回另一个值。语法如下：

```
condition ? true_value : false_value
```

在此，`condition` 是要求解的布尔表达式，`true_value` 是 `condition` 为 true 时返回的值，而 `false_value` 则是否则返回的值。

适度使用条件表达式运算符可以为你的程序增添简洁之美。它在为正在调用的函数提供几个参数中的一个时特别有用。你可以使用它快速将布尔值转换为字符串值 `true` 或 `false`。它还适用于显示单词的正确单数或复数形式（代码文件 `OperatorsSample/Program.cs`）：

```
int x = 1;
string s = x + " ";
```

