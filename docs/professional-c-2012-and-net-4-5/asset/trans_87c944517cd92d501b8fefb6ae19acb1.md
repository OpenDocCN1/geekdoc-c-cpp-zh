

```csharp
Console.WriteLine("vect2==vect3 returns " + (vect2==vect3));
Console.WriteLine();
Console.WriteLine("vect1<=vect2 returns " + (vect1<=vect2));
Console.WriteLine("vect1<=vect3 returns " + (vect1<=vect3));
Console.WriteLine("vect2>=vect3 returns " + (vect2>=vect3));
}
```

编译此代码（代码下载中的 Vectors3.cs 示例）会生成以下编译器警告，因为你尚未为 Vector 重写 Equals()。就我们在此处的目的而言，这并不重要，因此我们将忽略它：

```
Microsoft (R) Visual C# 2010 Compiler version 4.0.21006.1
for Microsoft (R) .NET Framework version 4.0
Copyright (C) Microsoft Corporation. All rights reserved.

Vectors3.cs(5,11): warning CS0660: 'Wrox.ProCSharp.OOCSharp.Vector' defines
operator == or operator != but does not override Object.Equals(object o)
Vectors3.cs(5,11): warning CS0661: 'Wrox.ProCSharp.OOCSharp.Vector' defines
operator == or operator != but does not override Object.GetHashCode()
```

运行示例在命令行中生成以下结果：

## 向量3

```
vect1==vect2 returns True
vect1==vect3 returns False
vect2==vect3 returns False

vect1!=vect2 returns False
vect1!=vect3 returns True
vect2!=vect3 returns True
```

## 哪些运算符可以重载？

不可能重载所有可用运算符。你可以重载的运算符在下表中列出：

| CATEGORY | OPERATORS | RESTRICTIONS |
|---|---|---|
| 算术二元 | +, -, *, /, % | 无 |
| 算术一元 | +, -, ++, -- | 无 |
| 位运算二元 &, \|, ^, ~, <<, >> | 无 |
| 位运算一元 | !, true, false | true 和 false 运算符必须成对重载。 |
| 比较 ==, !=, <, >, <=, >= | 比较运算符必须成对重载。 |
| 赋值 +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= | 你不能显式重载这些运算符；当你重载单个运算符（如 +、-、% 等）时，它们会被隐式重写。 |
| 索引 [] | 你不能直接重载索引运算符。第 2 章讨论的索引器成员类型允许你在类和结构上支持索引运算符。 |
| 强制转换 () | 你不能直接重载强制转换运算符。用户定义的强制转换（下文讨论）允许你定义自定义强制转换行为。 |

## 用户定义的强制转换

本章前面（请参阅“显式转换”部分），你已了解可以通过强制转换过程在预定义数据类型之间转换值。你还了解到 C# 允许两种不同类型的强制转换：隐式和显式。本节将探讨这些类型的强制转换。

对于显式强制转换，你在代码中通过在括号内包含目标数据类型来显式标记强制转换：

```csharp
int i = 3;
long l = i;        // implicit
short s = (short)l; // explicit
```

对于预定义数据类型，如果强制转换可能失败或可能丢失一些数据，则需要显式强制转换。以下是一些示例：

- 将 int 转换为 short 时，short 可能不足以容纳 int 的值。
- 将有符号类型转换为无符号数据类型时，如果有符号变量持有负值，则会返回错误结果。
- 将浮点类型转换为整数数据类型时，数字的小数部分将丢失。
- 将可空类型转换为非可空类型时，null 值会导致异常。

通过在代码中将强制转换显式化，C# 迫使你确认你了解存在数据丢失的风险，因此推测你已编写代码来考虑此问题。

由于 C# 允许你定义自己的数据类型（结构和类），因此你需要机制来支持向这些数据类型及从这些数据类型进行强制转换。该机制是将强制转换定义为相关类之一的成员运算符。你的强制转换运算符必须标记为 `implicit` 或 `explicit`，以指示你打算如何使用它。预期是你遵循与预定义强制转换相同的准则：如果你知道强制转换始终安全，无论源变量持有什么值，则将其定义为 `implicit`。相反，如果你知道对于某些值存在出错的风险——也许会丢失一些数据或抛出异常——则应将强制转换定义为 `explicit`。

> 注意 如果存在任何导致强制转换失败的源数据值，或者存在抛出异常的风险，则应将编写的任何自定义强制转换定义为 explicit。

定义强制转换的语法与本章前面讨论的重载运算符的语法类似。这并非巧合——强制转换被视为一种运算符，其效果是将源类型转换为目标类型。为了说明语法，以下内容摘自本节稍后介绍的名为 Currency 的示例结构：

```csharp
public static implicit operator float (Currency value)
{
    // processing
}
```

运算符的返回类型定义了强制转换操作的目标类型，单个参数是转换的源对象。此处定义的强制转换允许你将 Currency 的值隐式转换为 float。请注意，如果转换已声明为 `implicit`，则编译器允许以隐式或显式方式使用它。如果已声明为 `explicit`，则编译器仅允许以显式方式使用它。与其他运算符重载一样，强制转换必须同时声明为 `public` 和 `static`。

> 注意 C++ 开发者会注意到这与 C++ 不同，在 C++ 中，强制转换是类的成员。

### 实现用户定义的强制转换

本节通过名为 SimpleCurrency 的示例（和往常一样，可在代码下载中获得）说明了隐式和显式用户定义强制转换的用法。在此示例中，你定义一个名为 Currency 的结构，它持有正的美元 ($) 货币值。C# 提供了 decimal 类型用于此目的，但如果你需要执行复杂的财务处理，因此希望在此类类上实现特定方法，你仍可能希望编写自己的结构或类来表示货币值。

> 注意 强制转换的语法对结构和类相同。此示例恰好是针对结构的，但如果将 Currency 声明为类，也同样适用。

最初，Currency 结构的定义如下：

```csharp
struct Currency
{
    public uint Dollars;
    public ushort Cents;

    public Currency(uint dollars, ushort cents)
    {
        this.Dollars = dollars;
        this.Cents = cents;
    }

    public override string ToString()
    {
        return string.Format("${0}.{1:00}", Dollars,Cents);
    }
}
```

为 Dollar 和 Cents 字段使用无符号数据类型可确保 Currency 实例只能持有正值。此限制旨在说明后面关于显式强制转换的一些要点。你可能希望使用这样的类来存储，例如，公司员工的薪资信息（人们的薪资通常不是负数）。为了保持类的简单性，字段是公共的，但通常你会将它们设为私有，并为美元和美分定义相应的属性。

首先假设你希望能够将 Currency 实例转换为 float 值，其中 float 的整数部分表示美元。换句话说，你希望能够编写如下代码：

```csharp
Currency balance = new Currency(10,50);
float f = balance; // We want f to be set to 10.5
```

为了做到这一点，你需要定义一个强制转换。因此，向你的 Currency 定义中添加以下内容：

```csharp
public static implicit operator float (Currency value)
{
    return value.Dollars + (value.Cents/100.f);
}
```

前面的强制转换是隐式的。在此情况下，这是一个合理的选择，因为从 Currency 的定义中应该清楚，任何可以存储在货币中的值也可以存储在 float 中。此强制转换绝不会出错。

