

本页故意留空

## 第 3 章 表达式与交互性

- 3.1 cin 对象
- 3.2 数学表达式
- 3.3 数据类型转换与类型转换
- 3.4 溢出与下溢
- 3.5 命名常量
- 3.6 多重与组合赋值
- 3.7 格式化输出
- 3.8 字符与字符串操作
- 3.9 使用 C 字符串
- 3.10 更多数学库函数
- 3.11 调试聚焦：手动跟踪程序
- 3.12 绿田园林景观案例研究——第 1 部分
- 3.13 综合运用：单词游戏

### 3.1 cin 对象

概念：cin 可用于读取从键盘输入的数据。

到目前为止，你编写的程序都带有内置信息。你已使用必要的初始值对变量进行初始化，而不允许用户输入自己的数据。这类程序仅限于使用单一组初始信息来执行任务。如果你决定更改任何变量的初始值，则必须修改并重新编译程序。

![](img/9245f44394d422ccff065269d9e9978e_103_0.png)

实际上，大多数程序会要求输入将赋值给变量的值。这意味着，如果用户想要使用不同的信息集多次运行程序，则无需修改程序。例如，计算圆面积的程序可能会要求用户输入圆的半径。计算并打印圆面积后，程序可以再次运行，并输入不同的半径。

正如 C++ 提供 cout 对象来生成控制台输出一样，它还提供一个名为 cin 的对象，用于读取控制台输入。（你可以将 cin 理解为控制台输入。）程序 3-1 展示了 cin 用于读取用户输入值的情况。请注意，第 2 行有一个 #include 语句来包含 iostream 文件。任何使用 cin 的程序都必须包含此文件。

### 程序 3-1

```
// This program calculates and displays the area of a rectangle.
#include <iostream>
using namespace std;

int main()
{
   int length, width, area;

   cout << "This program calculates the area of a rectangle.\n";
   // Have the user input the rectangle's length and width
   cout << "What is the length of the rectangle? ";
   cin >> length;
   cout << "What is the width of the rectangle? ";
   cin >> width;

   // Compute and display the area
   area = length * width;
   cout << "The area of the rectangle is " << area << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

此程序计算矩形的面积。
矩形的长度是多少？10[回车]
矩形的宽度是多少？20[回车]
矩形的面积是 200。

与计算一个矩形的面积不同，此程序可用于计算任何矩形的面积。length 和 width 变量中存储的值是在程序运行时由用户输入的。请查看第 12 行和第 13 行。

```
cout << "What is the length of the rectangle? ";
cin >> length;
```

在第 12 行，cout 用于显示问题“矩形的长度是多少？”这称为提示。它让用户知道预期会有输入，并提示他们必须输入什么。当将使用 cin 从用户处获取输入时，应始终在其前面加上提示。

第 13 行使用 cin 从键盘读取一个值。>> 符号是流提取运算符，它从输入流中提取字符，以便在程序中使用。更具体地说，流提取运算符从其左侧的流对象获取字符，并将其存储在右侧出现名称的变量中。在此示例行中，cin 读取的字符来自 cin 对象，并存储在 length 变量中。

从用户处收集输入通常是一个两步过程：

- 1. 使用 cout 在屏幕上显示提示。
- 2. 使用 cin 从键盘读取一个值。

提示应向用户提出问题，或告知用户输入特定值。例如，我们刚刚从程序 3-1 中检查的代码显示以下提示：

矩形的长度是多少？

这告诉用户输入矩形的长度。提示显示后，程序使用 cin 从键盘读取一个值并将其存储在 length 变量中。

请注意，<< 和 >> 运算符似乎指向数据流动的方向。将它们视为箭头总是有帮助的。在使用 cout 的语句中，<< 运算符始终指向 cout，如所示。这表明数据正在从变量或字面量流向 cout 对象。

```
cout << "What is the length of the rectangle? ";
```

在使用 cin 的语句中，>> 运算符始终指向接收值的变量。这表明数据正在从 cin 对象流向变量。

```
cin >> length;
```

cin 对象会导致程序等待，直到在键盘上输入数据并按下 [回车] 键。在 cin 获取其输入之前，不会执行其他行。

当用户从键盘输入字符时，它们会暂时放置在称为输入缓冲区或键盘缓冲区的内存区域中。当 cin 读取它们时，它会自动将它们转换为将存储输入数据的变量的数据类型。例如，如果用户键入 10，它会被读取为字符 '1' 和 '0'，但 cin 足够智能，知道在将其存储在 length 之前必须将其转换为 int 值 10。但是，如果用户输入像 10.7 这样的浮点数，则会出现问题。cin 知道这样的值无法存储在整数变量中，因此在遇到小数点时停止读取，将小数点和其余数字留在输入缓冲区中。这在读取下一个值时可能会引起问题。程序 3-2 说明了此问题。

### 程序 3-2

```
// This program illustrates what can happen when a
// floating-point number is entered for an integer variable.
#include <iostream>
using namespace std;
int main()
{
   int intNumber;
   double floatNumber;
   cout << "Input a number. ";
   cin >> intNumber;
   cout << "Input a second number.\n";
   cin >> floatNumber;
   cout << "You entered: " << intNumber
       << " and " << floatNumber << endl;
17     return 0;
18 }
```

### 程序输出（示例输入以粗体显示）

输入一个数字。12.3[回车]
输入第二个数字。
您输入了：12 和 0.3

让我们更仔细地看看程序 3-2 中发生了什么。在提示输入第一个数字时，用户从键盘输入了 12.3。但是，因为 cin 正在将值读入 intNumber（一个整数变量），所以在遇到小数点时停止读取，并将 12 存储在 intNumber 中。当第二个 cin 语句需要一个值来读入 floatNumber 时，它发现输入缓冲区中已经有一个值，即用户第一次输入剩下的 3。它没有等待用户输入第二个数字，而是读取了 3 并将其存储在 floatNumber 中。

稍后你将学习如何防止这种情况发生，但目前这说明了向用户提供清晰提示的必要性。如果用户被明确提示为第一个数字输入整数，那么出现问题的机会就会小一些。

> 注意：在任何使用 cout 或 cin 的程序中，请记住包含 iostream 文件。

### 输入多个值

你可以使用 cin 一次输入多个值。程序 3-3 是程序 3-1 的修改版本，用于实现此功能。

### 程序 3-3

```
1  // This program calculates and displays the area of a rectangle.
2  #include <iostream>
3  using namespace std;
4
5  int main()
6  {
7     int length, width, area;
8
9     cout << "This program calculates the area of a rectangle.\n";
10
11    // Have the user input the rectangle's length and width
12    cout << "Enter the length and width of the rectangle ";
13    cout << "separated by a space.\n";
14    cin >> length >> width;
```

