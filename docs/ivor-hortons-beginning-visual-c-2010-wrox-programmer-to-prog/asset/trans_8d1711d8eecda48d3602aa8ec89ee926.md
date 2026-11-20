

在子字符串 (1:F2) 中，冒号分隔了索引值 1（用于标识要选择的参数）和随后的格式说明 F2。格式说明中的 F 表示输出应采用“dddd.dd...”形式（其中 d 表示数字），而 2 表示你希望小数点后保留两位小数。该语句生成的输出将是：

> 共有 25 个包裹，重量为 7.50 磅。

通常，你可以将格式说明写成 (n,w : Axx) 的形式，其中 n 是选择格式字符串后面参数的索引值，w 是可选的字段宽度说明，A 是指定值格式方式的单个字母，而 xx 是指定值精度的可选一位或两位数字。字段宽度说明是一个带符号的整数。如果 w 为正，值将在字段中右对齐；如果 w 为负，则左对齐。如果值占用的位置少于 w 指定的位置数，输出将用空格填充；如果值所需的位置多于 w 指定的位置，则忽略宽度说明。下面是另一个示例：

```
Console::WriteLine(L"Packages:{0,3} Weight: {1,5:F2} pounds.",
packageCount, packageWeight);
```

包计数的字段宽度为 3，重量的字段宽度为 5，因此输出将是：

> 包数: 25 重量: 7.50 磅。

有其他格式说明符可让你以不同方式呈现各种类型的数据。下面是一些最有用的格式说明：

| 格式说明符 | 说明 |
|---|---|
| C 或 c | 将值作为货币金额输出。 |
| D 或 d | 将整数作为十进制值输出。如果指定的精度超过位数，数字将在左侧用零填充。 |
| E 或 e | 以科学计数法（即带有指数）输出浮点值。精度值将指示小数点后要输出的位数。 |
| F 或 f | 将浮点值作为 +dddd.dd... 形式的定点数输出。 |
| G 或 g | 根据值的类型以及是否指定了精度，以最紧凑的形式输出值。如果不指定精度，将使用默认精度值。 |
| N 或 n | 将值作为定点十进制值输出，在必要时在每三位数字组之间使用逗号分隔符。 |
| X 或 x | 将整数作为十六进制值输出。十六进制数字将根据指定的是 X 还是 x 而输出大写或小写。 |

这为你在输出方面打下了足够的基础，以便继续学习更多 C++/CLI 示例。现在，你将快速查看其中一些内容的实际应用。

## 试一试：格式化输出

下面是一个计算地毯价格的示例，用于演示 CLR 控制台程序中的输出：

```
// Ex2_12.cpp : main project file.
// Calculating the price of a carpet
#include "stdafx.h"
using namespace System;
int main(array<System::String ^> ^args)
{
    double carpetPriceSqYd = 27.95;
    double roomWidthd = 13.5; // In feet
    double roomLength = 24.75; // In feet
    const int feetPerYard = 3;
    double roomWidthdYds = roomWidthd/feetPerYard;
    double roomLengthYds = roomLength/feetPerYard;
    double carpetPrice = roomWidthdYds*roomLengthYds*carpetPriceSqYd;
    Console::WriteLine(L"Room size is {0:F2} yards by {1:F2} yards",
    roomWidthdYds, roomWidthdYds);
    Console::WriteLine(L"Room area is {0:F2} square yards",
    roomLengthYds*roomWidthdYds);
    Console::WriteLine(L"Carpet price is ${0:F2}", carpetPrice);
    return 0;
}
```

代码片段 Ex2_12.cpp

输出应为：

```
Room size is 8.25 yards by 4.50 yards
Room area is 37.13 square yards
Carpet price is $1037.64
```

## 工作原理

房间尺寸以英尺指定，而地毯按平方码定价，因此你定义了一个常量 feetPerYard，用于从英尺到码的转换。在转换每个尺寸的表达式中，你正在将 double 类型的值除以 int 类型的值。编译器会在执行乘法之前插入代码，将 int 类型的值转换为 double 类型。将房间尺寸转换为码后，你通过将码中的尺寸相乘来计算平方码面积，然后再乘以每平方码的价格，从而得出地毯价格。

输出语句使用 F2 格式说明将输出值限制为两位小数。如果没有此说明，输出中将有更多的小数位，这不太合适，尤其是对于价格。你可以尝试删除格式说明以查看差异。

## 从键盘输入 C++/CLI

使用 .NET Framework 控制台程序时，可用的键盘输入功能有些有限。你可以使用 Console::ReadLine() 函数将一整行输入读取为字符串，也可以使用 Console::Read() 函数读取单个字符。还可以使用 Console::ReadKey() 函数读取按下的键。

你可以这样使用 Console::ReadLine() 函数：

```
String^ line = Console::ReadLine();
```

这将读取一整行输入文本，按 Enter 键结束。变量 line 的类型为 String^，存储对执行 Console::ReadLine() 函数所得字符串的引用；类型名称 String 后面跟着的小插入符号 ^ 表示这是一个引用 String 类型对象的句柄。你将在第 4 章中了解更多关于 String 类型和 String 对象句柄的内容。

从键盘读取单个字符的语句如下：

```
char ch = Console::Read();
```

使用 Read() 函数，你可以逐字符读取输入数据，然后分析读取的字符并将输入转换为相应的数值。

Console::ReadKey() 函数将按下的键作为 ConsoleKeyInfo 类型的对象返回，这是 System 命名空间中定义的值类类型。下面是读取按键的语句：

```
ConsoleKeyInfo keyPress = Console::ReadKey(true);
```

传递给 ReadKey() 函数的参数 true 会导致按键不在命令行上显示。参数值 false（或省略参数）会导致显示按键对应的字符。执行函数的结果将存储在 keyPress 中。要标识按键（或按键）对应的字符，请使用表达式 keyPress.KeyChar。因此，你可以使用以下语句输出与按键相关的消息：

```
Console::WriteLine(L"The key press corresponds to the character: {0}", keyPress.KeyChar);
```

按下的键由表达式 `keyPress.Key` 标识。该表达式引用一个 C++/CLI 枚举值（你很快就会了解），用于标识按下的键。`ConsoleKeyInfo` 对象的内容不仅限于我在这里描述的。你将在书中后面再次遇到它们。

在学习过程中，C++/CLI 控制台程序没有格式化输入略显不便，但在实际中，这是一个小限制。你可能编写的几乎所有实际程序都将通过窗口组件接收输入，因此通常不需要从命令行读取数据。但是，如果需要，相当于基本类型的值类可以提供帮助。

从命令行读取数值将涉及使用一些我尚未讨论的设施。你将在书中后面了解这些内容，因此我现在将略过一些细节。

如果使用 `Console::ReadLine()` 函数读取包含整数值的字符串，`Int32` 类中的 `Parse()` 函数会将其转换为 32 位整数。下面是使用该方法读取整数的示例：

```
Console::Write(L"Enter an integer: ");
int value = Convert::ToInt32(Console::ReadLine());
Console::WriteLine(L"You entered {0}", value);
```

第一条语句只是提示所需的输入，第二条语句读取输入。`Console::ReadLine()` 函数返回的字符串作为参数传递给 `Int32` 类所属的 `Parse()` 函数。这将把字符串转换为 32 位整数并将其存储在 `value` 中。最后一条语句输出该值以表明一切正常。当然，如果你输入的不是整数，灾难肯定会随之而来。

与本机 C++ 基本类型对应的其他值类也定义了 `Parse()` 函数，因此，例如，当你想要从键盘读取浮点值时，可以将 `Console::ReadLine()` 返回的字符串传递给 `Double::Parse()` 函数。结果将是 `double` 类型的值。

## 使用 safe_cast

`safe_cast` 操作用于 CLR 环境中的显式转换。在大多数情况下，你可以在 C++/CLI 程序中使用 `static_cast` 将一种类型转换为另一种类型而不会出现问题，但由于存在会导致错误消息的异常，因此最好使用 `safe_cast`。使用 `safe_cast` 的方式与 `static_cast` 完全相同。例如：

```
double value1 = 10.5;
double value2 = 15.5;
int whole_number = safe_cast<int>(value1) + safe_cast<int>(value2);
```

最后一条语句在将每个 `double` 类型的值转换为 `int` 类型后将它们相加，并将结果存储在 `whole_number` 中。

