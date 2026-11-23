

当您尝试运行此代码时，将收到如下错误消息：

```
Unhandled Exception: System.OverflowException: Arithmetic operation resulted in an
overflow at Wrox.ProCSharp.Basics.OverflowTest.Main(String[] args)
```

![](img/70ec1e507fa16a933b9a183760a019c9_216_0.png)

如果要禁用溢出检查，可以将代码标记为 unchecked：

```
byte b = 255;
unchecked
{
    b++;
}
Console.WriteLine(b.ToString());
```

在这种情况下，不会引发异常，但您会丢失数据——因为 byte 类型无法容纳 256 的值，溢出的位将被丢弃，您的 b 变量将保存值零 (0)。

请注意，unchecked 是默认行为。您可能需要显式使用 unchecked 关键字的唯一情况是，在较大的块中需要几行未检查的代码，而该较大块已被显式标记为 checked。

## is 运算符

is 运算符允许您检查对象是否与特定类型兼容。“兼容”意味着对象要么是该类型，要么是从该类型派生的。例如，要检查变量是否与 object 类型兼容，可以使用以下代码：

```
int i = 10;
if (i is object)
{
    Console.WriteLine("i is an object");
}
```

int 与所有 C# 数据类型一样，继承自 object；因此，在这种情况下，表达式 i is object 将计算为 true，并显示相应的消息。

## as 运算符

as 运算符用于执行引用类型的显式类型转换。如果被转换的类型与指定类型兼容，则转换将成功执行。但是，如果类型不兼容，as 运算符将返回 null 值。如以下代码所示，尝试将对象引用转换为字符串，如果对象引用实际上不引用字符串实例，则将返回 null：

```
object o1 = "Some String";
object o2 = 5;
string s1 = o1 as string; // s1 = "Some String"
string s2 = o2 as string; // s2 = null
```

as 运算符允许您在单个步骤中执行安全的类型转换，而无需先使用 is 运算符测试类型，然后再执行转换。

## sizeof 运算符

可以使用 sizeof 运算符确定值类型在堆栈上所需的大小（以字节为单位）：

```
Console.WriteLine(sizeof(int));
```

这将显示数字 4，因为 `int` 长度为 4 字节。

如果将 `sizeof` 运算符与复杂类型（而非原始类型）一起使用，则需要将代码放在 `unsafe` 块中，如下所示：

```
unsafe
{
    Console.WriteLine(sizeof(Customer));
}
```

第 13 章将更详细地介绍非安全代码。

## typeof 运算符

`typeof` 运算符返回表示指定类型的 `System.Type` 对象。例如，`typeof(string)` 将返回表示 `System.String` 类型的 `Type` 对象。当您想要使用反射动态查找对象信息时，这很有用。第 14 章“反射”将介绍反射。

## 可空类型和运算符

考虑到布尔类型，您可以为其分配 true 或 false 值。但是，如果您想将类型的值定义为未定义，该怎么办？这时使用可空类型可以为您的应用程序带来独特的价值。如果在程序中使用可空类型，则必须始终考虑 `null` 值与各种运算符一起使用时可能产生的影响。通常，在将一元或二元运算符与可空类型一起使用时，如果一个或两个操作数为 `null`，则结果将为 `null`。例如：

```
int? a = null;
int? b = a + 4;    // b = null
int? c = a * 5;    // c = null
```

但是，在比较可空类型时，如果只有一个操作数为 `null`，则比较始终等于 false。这意味着您不能仅因为条件的反面为 false 就假设该条件为 true，这在使用非可空类型的程序中经常发生。例如：

```
int? a = null;
int? b = -5;
if (a > b)
{
    Console.WriteLine("> a > b");
}
else
Console.WriteLine("< a < b");
```

> `null` 值的可能性意味着您不能在表达式中自由组合可空类型和非可空类型。这将在本章后面的“类型转换”部分中讨论。

## 空合并运算符

空合并运算符 (??) 提供了一种简写机制，用于处理使用可空类型和引用类型时可能出现的 `null` 值。该运算符放置在两个操作数之间——第一个操作数必须是可空类型或引用类型，第二个操作数必须与第一个操作数的类型相同，或者是可以隐式转换为第一个操作数类型的类型。空合并运算符的求值方式如下：

- 如果第一个操作数不为 null，则整个表达式的值为第一个操作数的值。
- 如果第一个操作数为 null，则整个表达式的值为第二个操作数的值。

例如：

```
int? a = null;
int b;
b = a ?? 10; // b has the value 10
a = 3;
b = a ?? 10; // b has the value 3
```

如果第二个操作数无法隐式转换为第一个操作数的类型，则会生成编译时错误。

## 运算符优先级

以下表格显示了 C# 运算符的优先级顺序。表格顶部的运算符具有最高优先级（即在包含多个运算符的表达式中首先求值的运算符）。

| 组 | 运算符 |
|---|---|
| 主要 | ( ) . [ ] x++ x-- new typeof sizeof checked unchecked |
| 一元 | + - ! ~ ++x --x and casts |
| 乘法/除法 | * / % |
| 加法/减法 | + - |
| 位移运算符 | << >> |
| 关系 | < > <= >= is as |
| 比较 | == != |
| 按位与 | & |
| 按位异或 | ^ |
| 按位或 | \| |
| 布尔与 | && |
| 布尔或 | \|\| |
| 条件运算符 | ?: |
| 赋值 | = += -= *= /= %= &= |= ^= <<= >>= |

> 在复杂表达式中，应避免依赖运算符优先级来产生正确结果。使用括号指定希望应用运算符的顺序可以澄清代码并防止潜在的混淆。

## 类型安全

第 1 章“.NET 架构”指出，中间语言 (IL) 对其代码强制实施强类型安全。强类型使 .NET 提供的许多服务成为可能，包括安全性和语言互操作性。正如您所期望的，作为编译为 IL 的语言，C# 也是强类型的。其中，这意味着数据类型并不总是可以无缝互换。本节将介绍原始类型之间的转换。

C# 还支持不同引用类型之间的转换，并允许您定义创建的数据类型在转换为其他类型或从其他类型转换时的行为。这两个主题将在本章后面讨论。另一方面，泛型允许您避免一些最常见的需要执行类型转换的情况。有关详细信息，请参见第 5 章“泛型”和第 10 章“集合”。

## 类型转换

通常，您需要将数据从一种类型转换为另一种类型。请考虑以下代码：

```
byte value1 = 10;
byte value2 = 23;
byte total;
total = value1 + value2;
Console.WriteLine(total);
```

当您尝试编译这些行时，将收到以下错误消息：

```
Cannot implicitly convert type 'int' to 'byte'
```

这里的问题是，当将 2 个字节相加时，结果将作为 int 返回，而不是另一个字节。这是因为 byte 只能包含 8 位数据，因此将 2 个字节相加很容易产生无法存储在单个字节中的值。如果确实想将此结果存储在 byte 变量中，则需要将其转换回 byte。以下部分将介绍 C# 支持的两种转换机制——隐式和显式。

## 隐式转换

类型之间的转换通常只有在能保证值不会以任何方式更改时，才能自动（隐式）完成。这就是前面代码失败的原因；尝试从 int 转换为 byte 时，您可能会丢失 3 个字节的数据。除非您明确告诉编译器您想要这样做，否则编译器不会允许您这样做。但是，如果将结果存储在 long 而不是 byte 中，则不会有问题：

```
byte value1 = 10;
byte value2 = 23;
long total;
total = value1 + value2; // this will compile fine
Console.WriteLine(total);
```

此时，您的程序已无错误地编译，因为 long 比 byte 包含更多字节的数据，因此没有数据丢失的风险。在这种情况下，编译器很乐意为您进行转换，而无需您明确请求。

以下表格显示了 C# 支持的隐式类型转换：

| 从 | 到 |
| :--- | :--- |
| sbyte | short, int, long, float, double, decimal, BigInteger |
| byte | short, ushort, int, uint, long, ulong, float, double, decimal, BigInteger |
| short | int, long, float, double, decimal, BigInteger |
| ushort | int, uint, long, ulong, float, double, decimal, BigInteger |
| int | long, float, double, decimal, BigInteger |
| uint | long, ulong, float, double, decimal, BigInteger |

