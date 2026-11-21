

5. 在“代码和文本编辑器”窗口中显示 Program.cs 文件。

与前面章节的练习一样，Main 方法调用 DoWork 方法并捕获发生的任何异常。

6. 在“代码和文本编辑器”窗口中，向 DoWork 方法添加一条语句，声明名为 first 的 Month 类型变量，并将其初始化为 Month.January。再添加一条语句，将 first 变量的值写入控制台。

DoWork 方法应如下所示：

```
static void DoWork()
{
    Month first = Month.January;
    Console.WriteLine(first);
}
```

> 注意 键入 Month 后面的句点时，Microsoft IntelliSense 将自动显示 Month 枚举中的所有值。

7. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行程序。确认控制台中写入了单词 January。

8. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

9. 向 DoWork 方法添加两条更多语句，以递增 first 变量并将其新值显示到控制台，如下面加粗所示：

```
static void DoWork()
{
    Month first = Month.January;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

10. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行程序。确认控制台中写入了单词 January 和 February。

请注意，对枚举变量执行数学运算（例如递增运算）会更改变量的内部整数值。当将变量写入控制台时，将显示相应的枚举值。

11. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

12. 修改 DoWork 方法中的第一条语句，以将 first 变量初始化为 Month.December，如下面加粗所示：

```
static void DoWork()
{
    Month first = Month.December;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

13. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行程序。这次控制台中写入了单词 December，后跟数字 12。虽然可以对枚举进行算术运算，但如果运算结果超出枚举器定义的值范围，运行时所能做的就是将变量的值解释为相应的整数值。

14. 按 Enter 关闭程序并返回到 Visual Studio 2010 编程环境。

## 使用结构

您在第 8 章中了解到，类定义始终在堆上创建的引用类型。在某些情况下，类包含的数据如此之少，以至于管理堆的开销变得不成比例。在这些情况下，最好将类型定义为结构。结构是值类型。因为结构存储在堆栈上，只要结构大小合理，内存管理开销通常会降低。

与类一样，结构可以拥有自己的字段、方法和构造函数（本章后面将讨论一个重要例外）。

## 常见结构类型

您可能没有意识到，但您已经在本书的前面练习中使用过结构。在 C# 中，原始数值类型 int、long 和 float 分别是结构 System.Int32、System.Int64 和 System.Single 的别名。这些结构具有字段和方法，您实际上可以在这些类型的变量和常量上调用方法。例如，所有这些结构都提供一个 ToString 方法，可将数值转换为其字符串表示形式。以下语句在 C# 中都是合法语句：

```
int i = 99;
Console.WriteLine(i.ToString());
Console.WriteLine(55.ToString());
float f = 98.765F;
Console.WriteLine(f.ToString());
Console.WriteLine(98.765F.ToString());
```

您不常看到这种 ToString 方法的用法，因为 Console.WriteLine 方法在需要时会自动调用它。使用这些结构公开的静态方法要常见得多。例如，在前面的章节中，您使用了静态 int.Parse 方法将字符串转换为相应的整数值。您实际做的是调用 Int32 结构的 Parse 方法：

```
string s = "42";
int i = int.Parse(s); // exactly the same as Int32.Parse
```

这些结构还包含一些有用的静态字段。例如，Int32.MaxValue 是 int 可以容纳的最大值，Int32.MinValue 是可以存储在 int 中的最小值。

下表显示了 C# 中的原始类型及其在 Microsoft .NET Framework 中的等效类型。请注意，string 和 object 类型是类（引用类型），而不是结构。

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

要声明您自己的结构类型，请使用 `struct` 关键字，后跟类型名称，再后跟位于开括号和闭括号之间的结构体。例如，下面是一个名为 `Time` 的结构，它包含三个名为 `hours`、`minutes` 和 `seconds` 的 `public int` 字段：

```
struct Time
{
    public int hours, minutes, seconds;
}
```

与类一样，在大多数情况下，不建议将结构的字段设为 `public`；无法控制 `public` 字段中保存的值。例如，任何人都可以将 `minutes` 或 `seconds` 的值设置为大于 60 的值。更好的做法是将字段设为 `private`，并为结构提供构造函数和方法来初始化和操作这些字段，如本示例所示：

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

> **注意** 默认情况下，您不能在自己的结构类型上使用许多常用运算符。例如，您不能在自己的结构类型变量上使用等于运算符 (`==`) 和不等于运算符 (`!=`) 等运算符。但是，您可以为自己的结构类型显式声明和实现运算符。第 21 章“运算符重载”中介绍了此语法。

使用结构来实现主要特征是其值的简单概念。当复制值类型变量时，您会得到两个值的副本。相比之下，当复制引用类型变量时，您会得到指向同一对象的两个引用。总之，对于小数据值，如果复制值与复制地址一样或几乎一样高效，请使用结构；对于太大而无法高效复制的更复杂数据，请使用类。

## 了解结构和类之间的差异

结构和类在语法上相似，但存在一些重要差异。让我们来看看其中的一些差异：

- 不能为结构声明默认构造函数（无参数的构造函数）。如果 Time 是类，则以下示例可以编译，但因为 Time 是结构，所以不能：

```
struct Time
{
    public Time() { ... } // compile-time error
    ...
}
```

您无法为结构声明自己的默认构造函数的原因是编译器始终会生成一个。在类中，只有当您自己未编写构造函数时，编译器才会生成默认构造函数。编译器为结构生成的默认构造函数始终将字段设置为 0、false 或 null——与类一样。因此，您应确保由默认构造函数创建的结构值在使用这些默认值时表现合理且有意义。如果您不想使用这些默认值，可以通过提供非默认构造函数将字段初始化为不同值。但是，如果您在非默认结构构造函数中未初始化某个字段，编译器不会为您初始化它。这意味着您必须在所有非默认结构构造函数中显式初始化所有字段，否则会出现编译时错误。例如，如果 Time 是类，则以下示例可以编译并悄悄将 seconds 初始化为 0，但因为 Time 是结构，所以编译失败：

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

- 在类中，可以在声明处初始化实例字段。在结构中，不能。如果 Time 是类，则以下示例可以编译，但因为 Time 是结构，所以会导致编译时错误：

```
struct Time
{
    private int hours = 0; // compile-time error
    private int minutes;
    private int seconds;
    ...
}
```

