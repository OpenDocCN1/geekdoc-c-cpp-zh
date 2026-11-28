

我建议你在开始使用 C# 时跳过 **var** 并使用特定类型。这样做有助于你更仔细地思考类型。经过一些练习后，如果你想切换到 **var**，大胆去做吧。

我想让下一点非常清楚，所以请注意：使用 **var** 的变量仍然有特定类型。它不是神秘类型、可变类型或万能类型。它仍然有特定类型；我们只是没有写出来。这行不通：

```csharp
var something = "Hello";
something = 3; // ERROR. Cannot store an int in a string-typed variable.
```

## CONVERT 类和 PARSE 方法

我们有 14 种类型可用，有时需要在类型之间进行转换。最简单的方法是使用 **Convert** 类。**Convert** 类类似于 **Console** 类——系统中提供一组可执行任务或功能的东西。**Convert** 类用于在这些不同的内置类型之间进行转换。举例说明：

```csharp
Console.Write("What is your favorite number?");
string favoriteNumberText = Console.ReadLine();
int favoriteNumber = Convert.ToInt32(favoriteNumberText);
Console.Write(favoriteNumber + " is a great number!");
```

你可以看到，**Convert** 的 **ToInt32** 方法需要一个 **string** 作为输入，并返回一个 **int** 作为结果，在此过程中转换文本。**Convert** 类具有 **ToWhatever** 方法，用于在内置类型之间进行转换：

| 方法名称 | 目标类型 |
|-------------|-------------|
| ToByte | byte |
| ToInt16 | short |
| ToInt32 | int |
| ToInt64 | long |
| ToChar | char |
| ToSingle | float |
| ToDecimal | decimal |
| ToSByte | sbyte |
| ToUInt16 | ushort |
| ToUInt32 | uint |
| ToUInt64 | ulong |
| ToString | string |
| ToDouble | double |
| ToBoolean | bool |

上面的大多数名称都很直观，尽管少数几个需要一些解释。这些名称并不完全匹配，因为 **Convert** 类是 .NET 基类库的一部分，所有 .NET 语言都使用它。没有两种语言对 **int** 和 **double** 等事物使用相同的名称。

**short**、**int** 和 **long** 类型使用单词 **Int** 和它们使用的位数。例如，**short** 使用 16 位（2 字节），因此 **ToInt16** 转换为 **short**。**ushort**、**uint** 和 **ulong** 也是如此，只是使用 **UInt**。

另一个惊喜是，转换为 **float** 是 **ToSingle** 而不是 **ToFloat**。但 **double** 被视为“双精度”，而 **float** 是“单精度”，名称由此而来。

控制台窗口的所有输入最初都是 **strings**。我们的许多程序都需要将用户的文本转换为另一种类型才能使用。分析文本、将其拆分并将其转换为其他数据的过程称为解析。Convert 类是解析文本的一个很好的起点，尽管我们也会随时间学习其他解析工具。

### Parse 方法

一些 C# 程序员更喜欢 Convert 类的替代方案。这些类型中的许多都有一个 Parse 方法，用于将字符串转换为该类型。例如：

```csharp
int number = int.Parse("9000");
```

有些人更喜欢这种风格，而不是大致等效的 Convert.ToInt32。我通常会在这本书中使用 Convert 类。但如果你更喜欢，请随意使用第二种方法。

| 知识检查 | 类型系统 | 25 XP |
| :--- | :--- | :---: |

通过以下问题检查你的知识：

- 1. 判断题。int 类型可以存储任何可能的整数。
- 2. 按范围大小从小到大排序以下类型：short、long、int、byte。
- 3. 判断题。byte 类型是有符号的。
- 4. int 和 uint 哪个可以存储更大的数字？
- 5. 哪三种类型可以存储浮点数？
- 6. 问题 5 中的哪个选项可以容纳最大的数字？
- 7. 问题 5 中的哪个选项最精确？
- 8. 文字值 "8"（包括引号）是什么类型？
- 9. 哪种类型存储 true 或 false 值？

答案：(1) 错误。(2) byte、short、int、long。(3) 错误。(4) uint。(5) float、double、decimal。(6) double。(7) decimal。(8) string。(9) bool。

下一页包含一个总结 C# 类型系统的图表。它包括我们在本级中讨论的所有内容，以及我们将来将讨论的许多其他类型和类别。

## C# Types

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_0.png)

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_1.png)

整型：所有整数类型和 char  
简单类型：支持文字的值类型  
常量。

| 范围 | |
|---|---|
| sbyte | -128 到 127 |
| short | -32,768 到 32,767 |
| int | -2,147,483,648 到 2,147,483,647 |
| long | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| byte | 0 到 255 |
| ushort | 0 到 65,535 |
| uint | 0 到 4,294,967,295 |
| ulong | 0 到 18,446,744,073,709,551,615 |

| 浮点类型 | 范围 | 精度 |
|---|---|---|
| float | 1.5 x 10e-45 到 ±3.4 x 10e38 | |
| double | 4.9 x 10e-324 到 ±1.7 x 10e308 | 15 到 16 位精度 |
| decimal | 1.0 x 10^-28 到 ±7.9228 x 10^28 | 28 到 29 位精度 |

![](img/9ce8c0e963fe8294e46e67b61b01d03b_68_2.png)

### 由其他元素组成

### 你可以定义自己的

## 速通

- 加法 (+)、减法 (-)、乘法 (*)、除法 (/) 和取余 (%) 都可以用于在表达式中进行数学运算：`int a = 3 + 2 / 4 * 6;`
- + 和 - 运算符也可用于指示符号（或对值取反）：+3、-2 或 -a。
- 运算顺序与数学世界一致。乘法和除法在加法和减法之前进行，并且从左到右求值。
- 使用括号对希望先执行的内容进行分组，以更改顺序。
- 复合赋值运算符（+=、-=、*=、/=、%=）是快捷方式，用于通过数学运算调整变量。`a += 3;` 与 `a = a + 3;` 相同。
- 自增和自减运算符加 1 和减 1：`a++; b--;`
- 每种数值类型都为其范围定义特殊值（`int.MaxValue`、`double.MinValue` 等），浮点类型还定义 `PositiveInfinity`、`NegativeInfinity` 和 `NaN`。
- 整数除法会丢弃余数，而浮点除法不会。在任何系统中除以零都是不好的。
- 可以通过强制转换在类型之间转换：`int x = (int)3.3;`
- `Math` 和 `MathF` 类包含一组实用方法，用于处理常见的数学运算，例如用于求绝对值的 `Abs`、用于幂和平方根的 `Pow` 和 `Sqrt`，以及用于正弦、余弦和正切三角函数的 `Sin`、`Cos` 和 `Tan`，还有圆周率的定义（`Math.PI`）

计算机是为数学而生的，是时候让我们看看如何让计算机进行一些基本算术运算了。

## 运算和运算符

让我们先定义几个术语。运算是一种计算，它（通常）获取两个数字，并通过某种方式组合它们来产生单个结果。每个运算符指示数字如何组合，每个运算符都由特定符号表示。例如，2 + 3 是一个运算。这里的运算是加法，用 + 符号表示。运算使用的东西——这里的 2 和 3——称为操作数。

大多数运算符需要两个操作数。这些称为二元运算符（“二元”意为“由两个事物组成”）。需要一个操作数的运算符是一元运算符，需要三个操作数的是三元运算符。C# 有许多二元运算符、少数一元运算符和一个三元运算符。

## 加法、减法、乘法和除法

C# 尽可能从数学世界借用运算符符号。例如，将 2 和 3 相加并将结果存储到变量中，如下所示：

```csharp
int a = 2 + 3;
```

2 + 3 是一个运算，但所有运算也是表达式。当我们的程序运行时，它将获取这两个值并使用列出的运算对其进行求值。该表达式求值为 5，即放入 a 内存中的结果。

减法也是如此：

```csharp
int b = 5 - 2;
```

这样的算术可以用于任何表达式，而不仅仅是在初始化变量时：

```csharp
int a;
// Declaring the variable a.
a = 9 - 2;
// Assigning a value to a, using some math.
a = 3 + 3;
// Another assignment.
```

```csharp
int b = 3 + 1;
// Declaring b and assigning a value to b all at once.
b = 1 + 2;
// Assigning a second value to b.
```

运算符不需要文字值；它们可以使用任何表达式。例如，下面的代码使用包含变量的更复杂的表达式：

```csharp
int a = 1;
int b = a + 4;
int c = a - b;
```

这很重要。运算符和表达式允许我们逐步处理某个过程（有时称为算法）来计算我们关心的结果。随着我们的过程运行，变量可以随时间更新。

乘法使用星号 (*) 符号：

```csharp
float totalPies = 4;
float slicesPerPie = 8;
float totalSlices = totalPies * slicesPerPie;
```

除法使用正斜杠 (/) 符号。

```csharp
double moneyMadeFromGame = 100000;
double totalProgrammers = 4;
double moneyPerPerson = moneyMadeFromGame / totalProgrammers;
```

