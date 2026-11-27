

get 函数和 >> 运算符之间的唯一区别在于，get 会读取用户输入的第一个字符，即使它是空格、制表符或 [Enter] 键。

## 混合使用 cin >> 和 cin.get

将 cin.get 与 cin >> 混合使用可能会引起一个令人烦恼且难以查找的问题。例如，请查看以下语句：

```
char ch; // Define a character variable.
int integer; // Define an integer variable.
cout << "Enter a number: ";
cin >> integer; // Read an integer.
cout << "Enter a character: ";
cin.get(ch); // Read a character.
cout << "Thank You\n";
```

这些语句可能允许用户输入数字，但无法输入字符。看起来 cin.get 语句被跳过了。这是因为 cin >> 和 cin.get 都从键盘缓冲区读取用户的按键。在用户响应第一个提示输入数字后，他或她会按下 Enter 键。按下 Enter 键会导致换行字符 ('\n') 被存储在键盘缓冲区中。例如，假设用户输入 100 并按下 Enter。输入将按图 3-6 所示存储在键盘缓冲区中。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_150_0.png)

当 cin >> 语句从键盘缓冲区读取数据时，它会在 Enter 键生成的换行字符处停止读取。这个换行字符留在键盘缓冲区中。这意味着 cin.get 读取的第一个字符将是换行字符。因此，cin.get 语句只会读取键盘缓冲区中剩余的换行字符，看起来 cin.get 语句并未执行。您可以通过使用下一节中描述的 cin.ignore 函数来补救这种情况。

## 使用 cin.ignore

要解决之前描述的问题，可以使用 cin.ignore 成员函数。cin.ignore 告诉 cin 对象跳过键盘缓冲区中的字符。其一般形式如下：

```
cin.ignore(n, c);
```

括号中显示的参数是可选的。如果使用它们，n 是整数，c 是字符。它们告诉 cin 跳过 n 个字符，或直到遇到字符 c 为止。例如，以下语句会导致 cin 跳过接下来的 20 个字符，或直到遇到换行符，以先发生者为准：

```
cin.ignore(20, '\n');
```

如果不使用参数，cin 只会跳过紧接着的下一个字符。示例如下：

```
cin.ignore();
```

之前混合使用 cin >> 和 cin.get 的语句可以通过在 cin >> 语句后插入 cin.ignore 语句来修复：

```
char ch;       // Define a character variable.
int number;    // Define an integer variable.
cout << "Enter a number: ";
cin >> number; // Read an integer.
cin.ignore();  // Skip the newline character.
cout << "Enter a character: ";
cin.get(ch);   // Read a character.
cout << "Thank You!" << endl;
```

## 面向对象编程聚焦：关于成员函数的更多内容

概念：成员函数是用 C++ 代码编写的、作为对象一部分的过程。成员函数会导致其所属的对象执行一个操作。

面向对象编程（OOP）的概念在第 1 章第 1.7 节（过程式和面向对象编程）中介绍过。回顾该节内容可知，对象是包含数据和操作数据的过程的编程元素。将数据与数据相关的过程封装在对象中，称为封装。

在 C++ 中，作为对象一部分的过程称为成员函数。之所以称它们为成员函数，是因为它们是属于对象或归对象所有的函数。使用成员函数可以简化编程并减少错误。在使用对象的任何地方，它不仅包含数据，还包含处理数据的正确算法和操作。如果您是对象的用户（就像您是 cout 和 cin 的用户一样），则不需要编写自己的代码来操作对象的数据。所需要的就是学习对象的成员函数及其使用方法。

在本章中，您已使用了 cin 对象的以下成员函数：

- getline
- get
- ignore

调用对象的成员函数会导致对象执行某个操作。例如，调用 cin 的 getline 成员函数会导致 cin 从键盘读取一行输入。

在 OOP 术语中，调用成员函数也可描述为向对象传递消息。例如，可以将以下语句视为向 cin 对象发送消息，指示它从键盘读取一个字符，然后将字符存储在 ch 变量中。

```
cin.get(ch);
```

cin 的所有成员函数均用 C++ 代码编写。在第 13 章中，您将学习设计自己的对象，并配备成员函数。

## 3.11 更多数学库函数

概念：C++ 运行时库提供了多个用于执行复杂数学运算的函数。

本章前面您学习了如何使用 pow 函数来计算一个数的幂。C++ 库还有许多其他用于执行专业数学运算的函数。这些函数在科学和特殊用途程序中很有用。表 3-13 显示了其中几个函数，每个函数都需要 cmath 头文件。

| 函数 | 示例 | 描述 |
| :--- | :--- | :--- |
| abs | y = abs(x); | 返回参数的绝对值。参数和返回值均为整数。 |
| cos | y = cos(x); | 返回参数的余弦。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点数。 |
| exp | y = exp(x); | 计算参数的指数函数，即 x。返回类型和参数均为双精度浮点数。 |
| fmod | y = fmod(x, z); | 以双精度浮点数形式返回第一个参数除以第二个参数的余数。其工作方式类似于取模运算符，但参数为双精度浮点数。（取模运算符仅适用于整数。）注意不要将零作为第二个参数传递。这样做会导致除以零。 |
| log | y = log(x); | 返回参数的自然对数。返回类型和参数均为双精度浮点数。 |
| log10 | y = log10(x); | 返回参数的以 10 为底的对数。返回类型和参数均为双精度浮点数。 |
| sin | y = sin(x); | 返回参数的正弦。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点数。 |
| sqrt | y = sqrt(x); | 返回参数的平方根。返回类型和参数均为双精度浮点数。 |
| tan | y = tan(x); | 返回参数的正切。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点数。 |

这些函数的使用都和 pow 函数一样简单。以下程序段演示了 sqrt 函数，该函数返回一个数的平方根：

```
cout << "Enter a number: ";
cin >> num;
s = sqrt(num);
cout << "The square root of " << num << " is " << s << endl;
```

以下是该程序段的输出，用户输入的数字为 25：

请输入一个数字：25
25 的平方根是 5

程序 3-25 展示了如何使用 sqrt 函数来计算直角三角形的斜边。该程序使用以下公式，该公式源自勾股定理：

$c = \sqrt{a^2 + b^2}$

在公式中，c 是斜边的长度，a 和 b 是三角形其他两边的长度。

## 程序 3-25

```
// This program asks for the lengths of the two sides of a
// right triangle. The length of the hypotenuse is then
// calculated and displayed.
#include <iostream>
#include <iomanip> // For setprecision
#include <cmath> // For the sqrt and pow functions
using namespace std;

int main()
{
   double a, b, c;

   cout << "Enter the length of side a: ";
   cin >> a;
   cout << "Enter the length of side b: ";
   cin >> b;

   c = sqrt(pow(a, 2.0) + pow(b, 2.0));
   cout << "The length of the hypotenuse is ";
   cout << setprecision(2) << c << endl;
   return 0;
}
```

## 程序输出，示例输入以粗体显示

请输入边 a 的长度：**5.0** [Enter]
请输入边 b 的长度：**12.0** [Enter]
斜边的长度是 13

以下语句摘自程序 3-25，用于计算三角形两边平方和的平方根：

```
c = sqrt(pow(a, 2.0) + pow(b, 2.0));
```

