

注意：你可能已经在输出中注意到，对于某些月份（例如第 5 个月和第 6 个月），利息金额加上本金金额并不等于每月还款额。另外，对于某些月份，之前的余额减去已付本金并不完全等于新余额。这些问题源于 *舍入误差*，这是由计算机内部存储的值的精度与其显示的值的精度之间的差异引起的。暂时不必担心这个问题。你稍后将学习如何处理这个问题。

## 测试程序

测试程序已作为练习留给你完成。使用你在第 5.13 节中关于开发良好测试用例所学的知识，开发一组可用于测试程序 5-25 的用例。该程序运行正确，除了一个特殊情况会失败。程序设计未能意识到需要以不同于处理其他数据的方式来处理这个特殊情况。尝试为测试用例想出能揭示错误的输入数据。然后，一旦你发现了问题，看看是否可以修改程序来修复它。程序 5-25 的修正版本可以在书籍配套网站的第 5 章程序文件夹中的 `pr5-25B.cpp` 文件中找到。

## 光明球道案例研究

以下附加案例研究（包含第 5 章介绍的材料的应用）可在书籍配套网站上找到。

每周二下午，光明球道保龄球馆开设特别课程，教孩子们打保龄球。每个球道都有一位教练，负责指导一支由四名学生保龄球手组成的团队，在他们投掷三局（即三场比赛）时进行指导。光明球道的管理层要求你开发一个程序，用于报告每位学生的三局平均分，并将其与他们上周投出的平均分进行比较。这样，学生们就能看到自己进步了多少。该程序将使用在第 5 章中学习的循环结构和数据验证技术。

## 5.15 综合起来：多彩的世界

在第 5 章的“综合起来”部分中，我们将探讨如何使用本章学到的循环结构，以及彩色输出字符，来创建有趣的屏幕显示。

到目前为止，你所看到的所有 C++ 程序都生成黑色背景上的白色输出。这是因为它们使用标准 C++ `iostream` 库，这些库只能以这两种颜色显示输出。但是，C++ 编译器提供了其他库，你可以使用这些库来调用操作系统函数，这些函数可以以多种颜色显示输出。由于这些库是针对特定操作系统定制的，因此使用它们的程序只能在编写它们的系统上运行。

以下是如何使用 Microsoft Windows 函数来创建可以在 Windows 2000 及更新操作系统上运行的彩色输出程序。

你需要做的第一件事是在程序中包含以下文件，以便你能够使用所需的函数：

```
#include <windows.h>
```

接下来，因为程序实际上可以同时访问多个屏幕设备，你需要指示你希望设置的颜色出现在哪个屏幕上。cout 对象向标准输出屏幕写入。你可以通过提供一个句柄来在此屏幕上设置颜色。句柄是 HANDLE 类型的对象，由 Microsoft Windows 定义。以下是如何获取标准输出屏幕的句柄：

```
HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
```

GetStdHandle 是 Windows 特定的库函数，STD_OUTPUT_HANDLE 是 Windows 特定的常量。

设置颜色的最简单方法是调用 SetConsoleTextAttribute 函数，并向其传递输出屏幕句柄的名称以及一个数字，该数字指示你希望输出文本以什么颜色显示。表 5-5 显示了与每种颜色对应的数字。

### 表 5-5 Windows 文本颜色

| 编号 | 文本颜色 | 编号 | 文本颜色 |
|---|---|---|---|
| 0 | 黑色 | 8 | “亮”黑色 |
| 1 | 蓝色 | 9 | 亮蓝色 |
| 2 | 绿色 | 10 | 亮绿色 |
| 3 | 青色 | 11 | 亮青色 |
| 4 | 红色 | 12 | 亮红色 |
| 5 | 紫色 | 13 | 亮紫色 |
| 6 | 黄色 | 14 | 亮黄色 |
| 7 | 白色 | 15 | 亮白色 |

一旦你设置了颜色，它将对所有输出文本保持有效，直到你设置新的颜色为止。

以下代码段展示了如何将字符串“红”写成红色，“白”写成白色，“蓝”写成蓝色，以及“亮黄”写成亮黄色。

```
SetConsoleTextAttribute(screen, 4);
cout << "Red" << endl;
SetConsoleTextAttribute(screen, 7);
cout << "White" << endl;
SetConsoleTextAttribute(screen, 1);
cout << "Blue" << endl;
SetConsoleTextAttribute(screen, 14);
cout << "Bright Yellow" << endl;
```

这里有两个使用颜色的程序。它们都不需要任何输入。尝试运行它们，查看以颜色显示的输出。程序 5-26 使用循环在黑色背景上以表 5-5 中显示的 16 种颜色各显示一次“Hello World”。

### 程序 5-26

```
1 // This program demonstrates Windows functions to print colored
2 // text. It displays " Hello World!" in 16 different colors.
3 #include <iostream>
4 #include <windows.h> // Needed to display colors and call Sleep
5 using namespace std;
6
7 int main()
8 {
9 // Create a handle to the computer screen.
10 HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
11
12 // Write 16 lines in 16 different colors.
13 for (int color = 0; color < 16; color++)
14 {
15 SetConsoleTextAttribute (screen, color);
16 cout << " Hello World!" << endl;
17 Sleep(400); // Pause between lines to watch them appear
18 }
19 // Restore the normal text color
20 SetConsoleTextAttribute(screen, 7);
21 return 0;
22 }
```

注意，在程序 5-26 中，每个 cout 语句都以 endl 结尾。这是为了“刷新”缓冲区，以确保在更改为另一种颜色之前，所有输出都已写入屏幕。'\n' 不行，因为它会导致输出换行，但不会刷新输出缓冲区。

程序 5-27 提供了创建彩色输出的另一个示例。它使用循环以彩色打印字母表，在亮绿色、红色和黄色之间交替。

### 程序 5-27

```
1 // This program writes the ABCs in green, red, and yellow.
2 #include <iostream>
3 #include <windows.h> // Needed to display colors and call sleep
4 using namespace std;
5
6 int main()
7 {
8 // Bright Green = 10 Bright Red = 12 Bright Yellow = 14
9
10 // Get the handle to standard output device (the console)
11 HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
12
13 // Write the ABCs using 3 colors
14 int color = 10;    // Starting color = green
15 for (char letter = 'A'; letter <= 'Z'; letter++)
16 {
17     SetConsoleTextAttribute (screen, color); // Set the color
18     cout << letter << " " << endl;   // Print the letter
19
20     color += 2;      // Choose next color
21     if (color > 14)
22         color = 10;
23
24     Sleep(280);  // Pause between characters to watch them appear
25 }
26 // Restore normal text attribute (i.e. white)
27 SetConsoleTextAttribute(screen, 7);
28 return 0;
29 }
```

使用颜色时有三点需要牢记：

- 包含 <windows.h> 头文件。
- 每个 cout 语句后跟一个 endl。
- 在退出前，始终将文本颜色设置回正常（即白色）。

## 复习问题与练习

### 填空题

- 1. 要______一个值，意味着将其加一。
- 2. 要______一个值，意味着将其减一。
- 3. 当递增或递减运算符位于操作数之前（或在操作数的左侧）时，该运算符正处于______模式下使用。
- 4. 当递增或递减运算符位于操作数之后（或在操作数的右侧）时，该运算符正处于______模式下使用。
- 5. 被重复的语句或块称为循环的______。
- 6. 循环的每次重复称为一次______。
- 7. 在每次重复之前对其测试表达式求值的循环是______循环。
- 8. 在每次重复之后对其测试表达式求值的循环是______循环。
- 9. 没有停止方式的循环是______循环。
- 10. ______ 是一个“计数”循环重复次数的变量。

