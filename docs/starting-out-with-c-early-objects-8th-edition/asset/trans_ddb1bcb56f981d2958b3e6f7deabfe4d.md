

## 程序 2-20（续）

```
// Calculate total wages
totalWages = regularWages + overtimeWages;
// Display total wages
cout << "Wages for this week are $" << totalWages << endl;
return 0;
}
```

### 程序输出

```
Wages for this week are $1003.8
```

请注意，输出显示工资为 $1003.8，小数点后只有一位数字。在第 3 章中，你将学习如何格式化输出，以便控制其显示方式。

下面是一个说明另外两个算术运算符的程序。它使用整数除法和取模运算符将秒转换为分钟和秒。

## 程序 2-21

```cpp
// This program converts seconds to minutes and seconds.
// It uses integer division and the modulus operator.
#include <iostream>
using namespace std;

int main()
{
   int totalSeconds = 125,       // Number of seconds to be converted
       minutes,                  // Number of minutes in totalSeconds
       seconds;                  // Number of seconds remaining

   // Calculate the number of minutes
   minutes = totalSeconds / 60;

   // Calculate the remaining seconds
   seconds = totalSeconds % 60;

   // Display the results
   cout << totalSeconds << " seconds is equivalent to ";
   cout << minutes << " minutes and " << seconds << " seconds. \n";
   return 0;
}
```

### 程序输出

```
125 seconds is equivalent to 2 minutes and 5 seconds.
```

## 检查点

- 2.25 下面的赋值语句是有效的还是无效的？如果无效，为什么？

  `72 = amount;`

- 2.26 下面的程序有什么问题？你该如何更正？

```cpp
#include <iostream>
using namespace std;
int main()
{
   critter = 62.7;
   double critter;
   cout << critter << endl;
   return 0;
}
```

- 2.27 下面每条语句中，x 会被赋予什么值？

x = 8 + 3;
x = 8 - 3;
x = 8 * 3;
x = 8 % 3;

- 2.28 下面是整数除法还是浮点除法的示例？将显示什么值？

cout << 16 / 3;

## 2.16 注释

**概念：** 注释是用于说明并文档化程序行或部分的注释。

你可能会感到惊讶，程序中最重要的部分之一对程序的运行方式完全没有影响。我们说的，当然是注释。注释是程序的一部分，但编译器会忽略它们。它们是为可能阅读源代码的人准备的。

一些程序员不愿意在源代码中放入超过几条注释的内容。毕竟，输入实际执行操作的程序部分可能已经是足够的工作量了。然而，养成彻底使用描述性注释对代码进行注释的习惯至关重要。现在可能需要花费额外的时间，但几乎肯定会在未来节省时间。

想象一下，编写一个中等复杂度的程序，包含大约 8000 到 10000 行 C++ 代码。当你编写完代码并成功调试后，你高兴地把它放一边，转而进行下一个项目。十个月后，有人要求你对程序进行修改（或者更糟的是，追踪并修复一个难以捉摸的错误）。你拿出包含源代码的巨大文件堆，盯着成千上万条语句，却发现它们现在完全说不通了。你发现变量名像 z2 这样的，记不起它们的用途。要是当初给自己留下一些注释，解释程序的所有细节和特殊之处就好了。但现在为时已晚。剩下要做的只是决定哪样花费的时间更少：弄懂旧程序，还是完全重写它！

这个场景可能听起来很极端，但这是你不希望发生在自己身上的事情。现实世界中的程序庞大而复杂。文档齐全的程序会让你的生活更轻松，更不用说未来可能需要阅读你代码的其他程序员的工作了。除了说明程序的功能和描述变量的用途外，注释还可以用来解释代码中的复杂过程，并提供诸如谁编写了程序、何时编写或最后修改等信息。

### 单行注释

你已经见过在 C++ 程序中放置注释的一种方法了。如本章程序所示，你只需在想要注释开始的地方放置两个正斜杠（//）。编译器会忽略从该点到行尾的所有内容。这称为单行注释。

### 多行注释

C++ 中的第二种注释类型是多行注释。多行注释以 /*（正斜杠后跟星号）开始，以 */（星号后跟正斜杠）结束。这些标记之间的所有内容都会被忽略。程序 2-22 说明了多行注释和单行注释的用法。多行注释从第 1 行的 /* 符号开始，在第 6 行的 */ 符号结束。

```cpp
1 /*
2 PROGRAM: Payroll.cpp
3 Written by Herbert Dorfmann
4 This program calculates company payroll
5 Last modified: 8/20/2012
6 */
7 #include <iostream>
8 using namespace std;
9
10 int main()
11 {
12 int employeeID; // Employee ID number
13 double payRate; // Employees hourly pay rate
14 double hours; // Hours employee worked this week
(The remainder of this program is left out.)
```

请注意，与以 // 开头的注释不同，多行注释可以跨越多行。这使得编写大块注释更加方便，因为你不需要标记每一行。另一方面，多行注释对于编写单行注释来说不太方便，因为你必须同时输入开始和结束注释符号。

> 注意：许多程序员使用单行注释和多行注释的组合，如之前的示例程序所示。通常由便利性决定使用哪种样式。

使用多行注释时：

- 小心不要将开始符号与结束符号颠倒。
- 确保不要忘记结束符号。

这两种错误都可能难以追踪，并会阻止程序正确编译。

## 2.17 编程风格

概念：编程风格是指程序员使用标识符、空格、制表符、空行和标点字符来以视觉方式安排程序源代码的方式。这些只是编程风格的部分元素，但并非全部。

在第 1 章中，你学习了语法规则规定语言的使用方式。C++ 的语法规则规定如何以及在哪里放置关键字、分号、逗号、花括号和语言的其他组件。编译器的工作是检查语法错误，如果没有错误，则生成目标代码。

当编译器读取程序时，它将其视为一个长字符流。编译器不受每条语句是否单独一行，或空格是否将运算符与操作数分开的影响。然而，人类发现很难阅读那些没有以视觉悦目的方式编写的程序。以程序 2-23 为例。

## 程序 2-23

```cpp
1 #include <iostream>
2 using namespace std;int main(){double shares=220.0;double
3 avgPrice=14.67;cout
4 <<"There were "<<shares<<" shares sold at $"<<avgPrice<<
5 " per share.\n";return 0;}
```

### 程序输出

共有 220 股以每股 $14.67 的价格出售。

虽然该程序在语法上是正确的（它没有违反任何 C++ 规则），但难以阅读。相同的程序在程序 2-24 中以更清晰的风格显示。

## 程序 2-24

```cpp
1 // This program is visually arranged to make it readable.
2 #include <iostream>
3 using namespace std;
4
int main()
{
   double shares = 220.0;
   double avgPrice = 14.67;
   cout << "There were " << shares << " shares sold at $";
   cout << avgPrice << " per share.\n";
   return 0;
}
```

### 程序输出

共有 220 股以每股 $14.67 的价格出售。

编程风格是指源代码的视觉安排方式。理想情况下，它是在程序中放置空格和缩进的一种一致方法，以便创建视觉提示。这些提示会快速告诉程序员关于程序的重要信息。

例如，请注意在程序 2-24 中，main 函数的开始和结束花括号对齐，花括号内的每一行都有缩进。缩进花括号内的所有行是常见的 C++ 风格。你还会注意到变量定义和 cout 语句之间的空行。这是为了在视觉上将定义与可执行语句分开。

> 注意：虽然你可以自由发展自己的风格，但应该遵循常见的编程惯例。这样做，你将编写出对其他程序员来说在视觉上易于理解，并最大限度地降低出错可能性的程序。

编程风格的另一个方面是如何处理太长而无法放在一行上的语句。因为 C++ 是一种自由格式语言，通常可以将语句分布在多行上。例如，这里是一个使用四行的 cout 语句：

```
cout << "The Fahrenheit temperature is "
     << fahrenheit
     << " and the Celsius temperature is "
     << celsius << endl;
```

这条语句的工作方式与输入在一行上完全相同。你已经见过变量定义也得到类似处理：

```
int fahrenheit,
    celsius,
    kelvin;
```

与编程风格相关的其他问题将在本书后面介绍。

