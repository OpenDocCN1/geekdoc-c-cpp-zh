

后跟两个空格。循环前的输出语句在第一列上方输出四个空格和一个竖线，第一列包含行标题。随后在列标题下方显示一系列下划线字符。

嵌套循环生成表格的主要内容。外层循环对每一行重复一次，因此 i 是行号。输出语句

```
cout << endl
<< setw(3) << i << " | "; // Output row label
```

换行以开始新行，然后以字段宽度为三输出由 i 的值给出的行标题，后跟一个空格和一个竖线。

内层循环生成一行数值：

```
for(j = 1; j <= size; j++) // Inner loop for the rest of the row
cout << setw(3) << i*j << " "; // End of inner loop
```

该循环输出值 i*j，对应当前行值 i 与 j 从 1 变化到 size 的每个列值的乘积。因此，外层循环的每次迭代，内层循环执行 size 次迭代。数值的定位方式与列标题相同。当外层循环完成时，执行 return 以结束程序。

## C++/CLI 编程

本章讨论的所有内容在 C++/CLI 程序中同样适用。为了说明这一点，我们可以查看一些 CLR 控制台程序示例，这些示例演示了你在本章中迄今所学的部分内容。以下是一个 CLR 程序，它是 Ex3_01 的一个小变体。

## 试一试：使用嵌套 if 语句的 CLR 程序

使用默认代码创建一个 CLR 控制台程序，并像这样修改 main() 函数：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_198_0.png)

// Ex3_15.cpp : main project file.

#include "stdafx.h"

using namespace System;

int main(array<System::String ^> ^args)
{
   wchar_t letter;   // Corresponds to the C++/CLI Char type
   Console::Write(L"Enter a letter: ");
   letter = Console::Read();

   if(letter >= 'A')
      if(letter <= 'Z') // Test for 'A' or larger
         // Test for 'Z' or smaller
      {
         Console::WriteLine(L"You entered a capital letter.");
         return 0;
      }

   if(letter == 'a') // Test for 'a' or larger
      if(letter <= 'z') // Test for 'z' or smaller
      {
         Console::WriteLine(L"You entered a small letter.");
         return 0;
      }

   Console::WriteLine(L"You did not enter a letter.");
   return 0;
}

一如既往，阴影行是你应该添加的新代码。

## 工作原理

逻辑与 Ex3_01 示例相同——事实上，所有语句都相同，除了产生输出和 letter 声明的语句。我将类型更改为 wchar_t，因为 System::Char 类型具有一些我将提到的额外功能。Console::Read() 函数从键盘读取一个字符。因为你使用 Console::Write() 函数输出初始提示，所以不会发出换行符；因此，你可以在提示符同一行上输入字母。

.NET Framework 在 Char 类中提供了将字符代码转换为大写或小写的自身函数。这些函数是 Char::ToUpper() 和 Char::ToLower()；你将要转换的字符放在括号内作为函数的参数。例如：

```
wchar_t uppercaseLetter = Char::ToUpper(letter);
```

当然，你可以像下面这样将转换结果存回原始变量：

```
letter = Char::ToUpper(letter);
```

Char 类还提供 IsUpper() 和 IsLower() 函数，用于测试字母是大写还是小写。你将要测试的字母作为参数传递给函数，函数返回一个 bool 值作为结果。你可以使用这些函数以截然不同的方式编写 main() 函数。

```
wchar_t letter;
Console::Write(L"Enter a letter: "); // Corresponds to the C++/CLI Char type
letter = Console::Read();
wchar_t upper = Char::ToUpper(letter);
if(upper >= 'A' && upper <= 'Z') // Test for between 'A' and 'Z'
   Console::WriteLine(L"You entered a {0} letter.",
                      Char::IsUpper(letter) ? "capital" : "small");
else
   Console::WriteLine(L"You did not enter a letter.");
return 0;
```

这大大简化了代码。将字母转换为大写后，你测试大写值以检查它是否在 'A' 和 'Z' 之间。如果是，你输出一条消息，该消息取决于构成 WriteLine() 函数第二个参数的条件运算符表达式的结果。如果 letter 是大写，条件运算符表达式求值为 "capital"，如果不是，则求值为 "small"，并且此结果根据格式字符串 {0} 的位置插入输出中。

尝试另一个 CLR 示例，该示例在循环中使用 Console::ReadKey() 函数并进一步探索 ConsoleKeyInfo 类。

## 试一试：读取按键

创建一个 CLR 控制台程序，并将以下代码添加到 main()：

// Ex3_16.cpp : main project file.
// Testing key presses in a loop.
#include "stdafx.h"
using namespace System;

int main(array<System::String ^> ^args)
{
   Console::WriteLine(L"Press a key combination - press Escape to quit.");

   ConsoleKeyInfo keyPress;

   do
   {
      keyPress = Console::ReadKey(true);
      Console::WriteLine(L"You pressed");

      if(safe_cast<int>(keyPress.Modifiers) > 0)
         Console::WriteLine(L"({0}, ", keyPress.Modifiers);
      Console::WriteLine(L" {0} which is the {1} character",
                         keyPress.Key, keyPress.KeyChar);
   }while(keyPress.Key != ConsoleKey::Escape);

   return 0;
}

以下是该程序的一些示例输出：

```
Press a key combination - press Escape to quit.
You pressed Shift, B which is the B character
You pressed Shift, Control, N which is the ? character
You pressed Oem1 which is the ; character
You pressed Oem3 which is the ' character
You pressed Shift, Oem3 which is the @ character
You pressed Shift, Oem7 which is the ~ character
You pressed D3 which is the 3 character
You pressed Shift, D3 which is the # character
You pressed D8 which is the 8 character
You pressed Oem8 which is the ¿ character
You pressed Escape which is the ? character
```

当然，有些按键组合不代表可显示字符，在这些情况下输出中没有字符。如果你按 Ctrl+C，程序也会结束，因为操作系统将其识别为结束程序的命令。

## 工作原理

按键在 do-while 循环中进行测试，该循环持续运行直到按下 Esc 键。Console::ReadKey() 函数在循环中被调用，结果存储在名为 keyPress 的变量中，该变量的类型是 ConsoleKeyInfo。ConsoleKeyInfo 类有三个属性，你可以访问这些属性来帮助识别按下的键或按键——Key 属性标识按下的键，KeyChar 属性表示键的 Unicode 字符代码，Modifiers 属性是表示 Shift、Alt 和 Ctrl 键的 ConsoleModifiers 常量的按位组合。ConsoleModifiers 是在 System 库中定义的枚举；枚举中定义的常量名称为 Alt、Shift 和 Control。

如你从最后一条输出语句中 WriteLine() 函数的参数所见，要访问对象的属性，你将属性名放在对象名之后，中间用句点分隔；句点称为成员访问运算符。要访问对象 keyPress 的 KeyChar 属性，你写 keyPress.KeyChar。

程序的操作非常简单。在循环中，你调用 ReadKey() 函数读取按键，结果存储在变量 keyPress 中。接下来，你使用 Write() 函数将输出的初始部分写入命令行；由于在这种情况下没有写入换行，因此下一条输出语句在同一行上写入。然后你测试 Modifiers 属性是否大于零。如果是，则按下了修饰键，你输出它们；否则，跳过修饰键的输出。你可能记得，C++/CLI 枚举常量是一个对象，在将其用作数值之前必须显式转换为整数类型——因此在 if 表达式中进行了向 int 类型的强制转换。

Modifiers 值的输出很有趣。如你从输出中所见，当按下多个修饰键时，你会从单个输出语句中得到所有修饰键。这是因为 Modifiers 枚举是使用位标志定义的。如你在第 2 章中所见，这允许枚举类型的变量由多个 OR 在一起的标志组成，并且单个标志由 Write() 或 WriteLine() 函数识别和输出。

只要条件 keyPress.Key != ConsoleKey::Escape 为真，循环就继续。当 keyPress.Key 属性等于 ConsoleKey::Escape 时，条件为假，即按下 Esc 键时。

