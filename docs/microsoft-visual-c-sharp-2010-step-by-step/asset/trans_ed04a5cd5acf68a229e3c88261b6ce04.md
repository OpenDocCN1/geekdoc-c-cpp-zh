

- 11. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

- 12. 修改 DoWork 方法中的第一条语句，将第一个变量初始化为 Month.December，如下面的粗体所示：

```
static void DoWork()
{
    Month first = Month.December;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

- 13. 在“调试”菜单上，单击“不启动调试”。

Visual Studio 2010 生成并运行程序。这次，单词 December 会写入控制台，后跟数字 12。虽然可以对枚举进行算术运算，但如果运算结果超出枚举器定义的值范围，运行时所能做的就是将变量的值解释为相应的整数值。

- 14. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

## 使用结构

在第 8 章中，你了解到类定义的引用类型始终在堆上创建。在某些情况下，类包含的数据非常少，以至于管理堆的开销变得不成比例。在这种情况下，最好将类型定义为结构。结构是值类型。因为结构存储在栈上，只要结构大小合理，内存管理开销通常会降低。

与类一样，结构可以拥有自己的字段、方法和构造函数（本章后面将讨论一个重要例外）。

## 常见结构类型

你可能没有意识到，但你已经在本书的前面练习中使用过结构了。在 C# 中，原始数值类型 int、long 和 float 分别是结构 System.Int32、System.Int64 和 System.Single 的别名。这些结构拥有字段和方法，你实际上可以在这些类型的变量和常量上调用方法。例如，所有这些结构都提供一个 ToString 方法，可将数值转换为其字符串表示形式。下面的语句在 C# 中都是合法语句：

```
int i = 99;
Console.WriteLine(i.ToString());
Console.WriteLine(55.ToString());
float f = 98.765F;
Console.WriteLine(f.ToString());
Console.WriteLine(98.765F.ToString());
```

你不常看到这种 ToString 方法的用法，因为 Console.WriteLine 方法在需要时会自动调用它。使用这些结构公开的静态方法要常见得多。例如，在前面的章节中，你使用了静态 int.Parse 方法将字符串转换为相应的整数值。你实际做的是调用 Int32 结构的 Parse 方法。

```
string s = "42";
int i = int.Parse(s); // exactly the same as Int32.Parse
```

这些结构还包含一些有用的静态字段。例如，Int32.MaxValue 是 int 可以容纳的最大值，Int32.MinValue 是可以存储在 int 中的最小值。

下表显示了 C# 中的原始类型及其在 Microsoft .NET Framework 中的等效类型。请注意，string 和 object 类型是类（引用类型）而不是结构。

| 关键字 | 等效类型 | 类或结构 |
|---|---|---|
| bool | System.Boolean | 结构 |
| byte | System.Byte | 结构 |
| decimal | System.Decimal | 结构 |
| double | System.Double | 结构 |
| float | System.Single | 结构 |
| int | System.Int32 | 结构 |
| long | System.Int64 | 结构 |
| object | System.Object | 类 |
| sbyte | System.SByte | 结构 |
| short | System.Int16 | 结构 |
| string | System.String | 类 |
| uint | System.UInt32 | 结构 |
| ulong | System.UInt64 | 结构 |
| ushort | System.UInt16 | 结构 |

## 声明结构

若要声明自己的结构类型，请使用 struct 关键字，后跟类型名称，再后跟位于大括号之间的结构体。例如，下面是一个名为 Time 的结构，包含三个名为 hours、minutes 和 seconds 的公共 int 字段：

```
struct Time
{
    public int hours, minutes, seconds;
}
```

与类一样，在大多数情况下，不建议将结构的字段设为公共；无法控制公共字段中保存的值。例如，任何人都可以将 minutes 或 seconds 的值设置为大于 60 的值。更好的做法是将字段设为私有，并为结构提供构造函数和方法来初始化和操作这些字段，如本示例所示：

```
struct Time
{
    public Time(int hh, int mm, int ss)
    {
        hours = hh % 24;
        minutes = mm % 60;
        seconds = ss % 60;
    }

    public int Hours()
    {
        return hours;
    }
    ...
    private int hours, minutes, seconds;
}
```

> 注意 默认情况下，你不能在自己的结构类型上使用许多常用运算符。例如，你不能在自己的结构类型变量上使用相等运算符 (==) 和不等运算符 (!=) 等运算符。但是，你可以为自己的结构类型显式声明和实现运算符。此语法在第 21 章“运算符重载”中介绍。

使用结构来实现以值为主要特征的简单概念。当你复制值类型变量时，会得到两个值的副本。相比之下，当你复制引用类型变量时，会得到指向同一对象的两个引用。总之，对于小型数据值，如果复制值的效率与复制地址一样高或几乎一样高，则使用结构；对于太大而无法高效复制的更复杂数据，则使用类。

## 了解结构和类的区别

结构和类在语法上相似，但存在一些重要区别。让我们来看看其中的一些区别：

- 不能为结构声明默认构造函数（无参数的构造函数）。如果 Time 是类，下面的示例可以编译，但因为 Time 是结构，所以不能：

```
struct Time
{
    public Time() { ... } // compile-time error
    ...
}
```

之所以不能为结构声明自己的默认构造函数，是因为编译器始终会生成一个。在类中，编译器仅在你自己未编写构造函数时才生成默认构造函数。编译器为结构生成的默认构造函数始终将字段设置为 0、false 或 null——与类相同。因此，你应确保由默认构造函数创建的结构值在使用这些默认值时表现合理且合乎逻辑。如果不想使用这些默认值，可以通过提供非默认构造函数将字段初始化为不同值。但是，如果在非默认结构构造函数中未初始化某个字段，编译器不会为你初始化它。这意味着，你必须在所有非默认结构构造函数中显式初始化所有字段，否则会出现编译时错误。例如，如果 Time 是类，下面的示例可以编译并静默地将 seconds 初始化为 0，但因为 Time 是结构，所以编译失败：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm)
    {
        this.hours = hh;
        this.minutes = mm;
    } // compile-time error: seconds not initialized
}
```

- 在类中，可以在声明处初始化实例字段。在结构中，不能。如果 Time 是类，下面的示例可以编译，但因为 Time 是结构，所以会导致编译时错误：

```
struct Time
{
    private int hours = 0; // compile-time error
    private int minutes;
    private int seconds;
    ...
}
```

下表总结了结构和类之间的主要区别。

| 问题 | 结构 | 类 |
| :--- | :--- | :--- |
| 这是值类型还是引用类型？ | 结构是值类型。 | 类是引用类型。 |
| 实例位于栈上还是堆上？ | 结构实例称为值，位于栈上。 | 类实例称为对象，位于堆上。 |
| 可以声明默认构造函数吗？ | 否 | 是 |
| 如果声明了自己的构造函数，编译器是否仍会生成默认构造函数？ | 是 | 否 |
| 如果在自己的构造函数中未初始化某个字段，编译器是否会自动为你初始化它？ | 否 | 是 |
| 是否允许在声明处初始化实例字段？ | 否 | 是 |

关于继承，类和结构之间还有其他区别。这些区别在第 12 章中介绍。

## 声明结构变量

定义结构类型后，可以像使用任何其他类型一样使用它。例如，如果已定义 `Time` 结构，则可以创建类型为 `Time` 的变量、字段和参数，如本示例所示：

```
struct Time
{
    private int hours, minutes, seconds;
    ...
}

class Example
{
    private Time currentTime;
    public void Method(Time parameter)
    {
        Time localVariable;
        ...
    }
}
```

> 注意 可以使用 ? 修饰符创建结构变量的可空版本。然后可以将 null 值赋给变量：

```
Time? currentTime = null;
```

