

using namespace std;
int main()
{
    double payRate; // Holds the hourly pay rate
    double hours; // Holds the hours worked
    int employNumber; // Holds the employee number

(本程序的其余部分已省略。)

与以 // 开头的注释不同，多行注释可以跨越多行。这使得编写大块注释更加方便，因为您不需要标记每一行。因此，多行注释不适合编写单行注释，因为您必须同时输入开始和结束注释符号。

> 注意：许多程序员在其程序中结合使用单行注释和多行注释。通常由便利性决定使用哪种样式。

使用多行注释时请记住以下建议：

- 小心不要将开始符号与结束符号颠倒。
- 确保不要忘记结束符号。

这两个错误都可能难以追踪，并会阻止程序正确编译。

## 16 命名常量

概念：字面量可以被赋予名称，以在程序中符号化地表示它们。

假设以下语句出现在一个计算贷款相关数据的银行程序中：

```
amount = balance * 0.069;
```

在这样的程序中，会出现两个潜在问题。首先，除了原始程序员之外，任何人都不清楚 0.069 是什么。它看起来像是一个利率，但在某些情况下，贷款支付会有相关费用。在不仔细检查程序其余部分的情况下，如何确定此语句的目的？

第二个问题是，如果此数字在程序中的其他计算中使用，并且需要定期更改。假设该数字是利率，如果利率从 6.9% 变为 7.2% 怎么办？程序员将不得不在源代码中搜索该数字的每个出现位置。

这两个问题都可以通过使用命名常量来解决。命名常量类似于变量，但其内容是只读的，在程序运行期间不能更改。以下是命名常量的定义：

```
const double INTEREST_RATE = 0.069;
```

它看起来就像常规变量定义，只是关键字 const 出现在数据类型名称之前，并且变量名全部采用大写字母。关键字 const 是一个限定符，告诉编译器将变量设为只读。其值在程序执行期间将保持不变。不要求变量名全部采用大写字母，但许多程序员更喜欢这样写，以便它们易于与常规变量名区分。

在使用 const 限定符定义常量时，必须给出初始化值，否则程序编译时会出现错误。如果程序中有任何语句尝试更改命名常量的值，也会导致编译器错误。

使用命名常量的一个优点是它们使程序更具自我文档化。以下语句

```
amount = balance * 0.069;
```

可以更改为读取

```
amount = balance * INTEREST_RATE;
```

新程序员可以阅读第二条语句并知道正在发生什么。很明显，balance 正在乘以利率。这种方法的另一个优点是，可以轻松地对程序进行广泛更改。假设利率在程序中的十几条不同语句中出现。当利率更改时，命名常量定义中的初始化值是唯一需要修改的值。如果利率增加到 7.2%，则定义更改为以下内容：

```
const double INTEREST_RATE = 0.072;
```

然后程序即可重新编译。每条使用 INTEREST_RATE 的语句都将使用新值。

命名常量还可以帮助防止程序代码中的拼写错误。例如，假设您在执行各种几何计算的程序中使用数字 3.14159 作为圆周率 pi 的值。每次在程序代码中键入数字 3.14159 时，都有可能在一个或多个数字上出错。结果，程序将无法产生正确的结果。为了帮助防止此类错误，您可以为 pi 定义一个命名常量，并用正确的值进行初始化，然后在所有需要其值的公式中使用该常量。程序 28 显示了一个示例。它计算直径为 10 的圆的周长。

## 程序 28

```
// This program calculates the circumference of a circle.
#include <iostream>
using namespace std;

int main()
{
   // Constants
   const double PI = 3.14159;
   const double DIAMETER = 10.0;

   // Variable to hold the circumference
double circumference;

// Calculate the circumference.
circumference = PI * DIAMETER;

// Display the circumference.
cout << "The circumference is: " << circumference << endl;
return 0;
}
```

## 程序输出

The circumference is: 31.4159

让我们更仔细地查看该程序。第 8 行定义了一个名为 PI 的常量 double，并用值 3.14159 进行初始化。该常量将用于程序计算中的圆周率 π 值。第 9 行定义了一个名为 DIAMETER 的常量 double，并用值 10 进行初始化。这将用于圆的直径。第 12 行定义了一个名为 circumference 的 double 变量，用于保存圆的周长。第 15 行通过将 PI 乘以 DIAMETER 来计算圆的周长。计算结果被赋给 circumference 变量。第 18 行显示圆的周长。

## 检查点

- 2.5 使用 const 限定符编写语句，为以下字面量值创建命名常量：

| 字面量值 | 描述 |
| :--- | :--- |
| 2.71828 | 欧拉数（在数学中称为 e） |
| 5.256E5 | 一年中的分钟数 |
| 32.2 | 重力加速度常数（英尺/秒²） |
| 9.8 | 重力加速度常数（米/秒²） |
| 1609 | 一英里中的米数 |

## 编程风格

概念：编程风格是指程序员使用标识符、空格、制表符、空行和标点符号来以视觉方式安排程序源代码的方式。这些只是编程风格的一些，但不是全部元素。

语法规则规定了语言的使用方式。C++ 的语法规则规定了如何以及在哪里放置关键字、分号、逗号、大括号和其他语言组件。编译器的工作是检查语法错误，如果没有错误，则生成目标代码。

当编译器读取程序时，它将其作为一个长字符流来处理。编译器不关心每条语句是否在单独一行，或者空格是否将运算符与操作数分开。然而，人类发现很难阅读那些没有以视觉悦目的方式编写的程序。以程序 29 为例。

## 程序 29

```
#include <iostream>
using namespace std;
int main() { double shares=220.0;
double avgPrice=14.67; cout << "There were " << shares
<< " shares sold at $" << avgPrice << " per share.\n";
return 0;}
```

## 程序输出

There were 220 shares sold at $14.67 per share.

尽管该程序在语法上是正确的（它没有违反任何 C++ 规则），但它非常难以阅读。相同的程序在程序 30 中以更合理的风格显示。

## 程序 30

```
// This example is much more readable than Program 29.
#include <iostream>
using namespace std;
int main()
{
   double shares = 220.0;
   double avgPrice = 14.67;
   cout << "There were " << shares << " shares sold at $";
   cout << avgPrice << " per share.\n";
   return 0;
}
```

## 程序输出

There were 220 shares sold at $14.67 per share.

编程风格是指源代码的视觉排列方式。理想情况下，它是在程序中放置空格和缩进的一种一致方法，以便创建视觉提示。这些提示可以快速告诉程序员有关程序的重要信息。

例如，请注意在程序 30 中，main 函数的大括号内的每一行都有缩进。缩进大括号内的所有行是常见的 C++ 风格。您还会注意到变量定义和 cout 语句之间的空行。这是为了在视觉上将定义与可执行语句分开。

注意：虽然您可以自由地发展自己的风格，但应该遵循常见的编程惯例。这样做，您将编写出对其他程序员来说在视觉上有意义的程序。

