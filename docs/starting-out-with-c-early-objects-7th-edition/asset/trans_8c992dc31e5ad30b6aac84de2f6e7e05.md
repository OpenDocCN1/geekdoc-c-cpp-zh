

sizeof 运算符用于确定计算机上所有数据类型的大小。
程序 2.9 使用 int、无符号整数和长整数变量。

## 程序 2.9

```
/* This program has variables of several of the integer types. */
#include <iostream>
using namespace std;

int main()
{
    int checking;
    unsigned int miles;
    long days;

    checking = -20;
    miles = 4276;
    days = 190000;

    cout << "We have made a long journey of " << miles << " miles.";
    cout << "\nOur checking account balance is " << checking << "\n";
    cout << "About " << days << " days ago Columbus "
         << "stood on this spot.";
    return 0;
}
```

程序输出
We have made a long journey of 4276 miles.
Our checking account balance is -20
About 190000 days ago Columbus stood on this spot.

在大多数程序中，你需要多个同一数据类型的变量。如果程序使用两个整数 length 和 width，可以分别定义，如下所示：

```
int length;
int width;
```

也可以将两个变量定义合并到一条定义语句中：

```
int length, width;
```

不过，许多教师更倾向于让每个变量独占一行：

```
int length,
width;
```

无论你是将多个变量放在同一行，还是让每个变量独占一行，当在单条语句中定义多个同类型变量时，只需用逗号分隔它们的名称。整个定义语句的末尾使用分号。程序 2-10 说明了这一点。该程序还展示了如何在定义变量时为其赋予初始值。

## 程序 2-10

```
// This program defines three variables in the same statement.
// They are given initial values at the time they are defined.
// Include iostream...
#include <iostream>
using namespace std;
int main()
{
   int floors = 15,
       rooms = 300,
       suites = 30;
   cout << "The Grande Hotel has " << floors << " floors\n"
       << rooms << " rooms and " << suites
       << " suites.\n";
   return 0;
}
```

### 程序输出

```
The Grande Hotel has 15 floors
300 rooms and 30 suites.
```

## 整数和长整数常量

请看程序 2-10 中的以下语句：

```
int Coerce = 25,
    score = 95,
    total = 42;
```

该语句包含三个整数常量。在 C++ 中，整数常量通常以 int 的形式存储在内存中。

C++ 语言的一个令人愉悦的特性是，它允许你在程序的几乎任何方面进行编程。如果你需要节省内存，整数会存储在内存中。为此提供了相应的工具。例如，假设你有一个整数常量，但需要将其作为长整数存储在内存中，该怎么办？（请放心，这是可行的。）在 C++ 中，你可以在数字末尾添加字母 L 作为后缀，以强制将整数常量视为长整数。以下是一个示例：

在使用 2 字节整数和 4 字节长整数的计算机上，该常量将占用 4 字节。这称为长整数常量。

> 注意：虽然 C++ 允许使用大写或小写 L，但小写 l 与数字 1 太过相似，因此你应始终使用大写 L。

## 十六进制和八进制常量（拓展）

程序员通常使用十进制（或基数 10）以外的进制来表示数值。十六进制（基数 16）和八进制（基数 8）很受欢迎，因为它们在某些编程任务中比十进制数字更方便。

默认情况下，C++ 假设所有整数常量都以十进制表示。你通过在十六进制数前加上 0x 来表示十六进制数。（这是零-x，不是字母 o-x。）以下是十六进制数 F4 在 C++ 中的表示方法：

八进制数必须以 0（零，不是字母 o）开头。例如，八进制数 31 将写作 031。

> 注意：在一段时间内，你不需要编写涉及此类操作的程序。然而，优秀的程序员会培养阅读他人源代码的技能。你可能会发现自己在阅读使用长整数、十六进制或八进制常量等项目的程序。

## 检查点

### 2.10 以下哪些是非法的 C++ 变量名，原因是什么？

- net-sales
- salary
- grossPay
- monthly_sales
- 3d
- grade_report

### 2.11 变量名 sales 和 Sales 是否相同？为什么或为什么不相同？

### 2.12 针对这些问题，请参考表 2-6 中列出的数据类型。

A) 如果变量需要保存 32 到 6,000 范围内的数字，哪种数据类型最合适？

B) 如果变量需要保存 -40,000 到 +40,000 范围内的数字，哪种数据类型最合适？

C) 以下哪个常量占用更多内存，20 还是 20L？

### 2.13 哪些整数数据类型只能保存非负值？

### 2.14 如何将以下变量定义和赋值语句合并为一条语句？

int age;
age = 29;

## 2.8 char 数据类型

**概念：** char 数据类型的变量只能保存一个字符。

你可能会好奇，为什么没有 1 字节的整数数据类型。实际上是有的。它被称为 char 数据类型，这个名字源自单词 "character"。定义为 char 的变量可以保存一个字符，但严格来说，它是一种整数数据类型。

**注意：** 在某些系统中，char 数据类型大于 1 字节。

使用整数数据类型来存储字符的原因是，字符在内部由数字表示。每个可打印字符以及许多不可打印字符都被分配了一个唯一的数字。用于编码字符的最常用方法是 ASCII，即美国信息交换标准代码。（还有其他代码，例如 EBCDIC，许多 IBM 大型机使用这些代码。）

当字符存储在内存中时，实际存储的是数字代码。当计算机被指示在屏幕上打印该值时，它会显示与数字代码对应的字符。

你可能需要参考附录 A，其中显示了 ASCII 字符集。请注意，数字 65（即 A 的编码，66 是 B 的编码，以此类推）。程序 2-11 演示了，当你处理字符时，实际上是在处理数字。

## 程序 2-11

```
// This program demonstrates the close relationship between
// characters and integers.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << endl;
   cout << static_cast<int>(letter) << endl;
   return 0;
}
```

图 2-4 说明，当你想到 A、B 和 C 等字符存储在内存中时，实际存储的是数字 65、66 和 67。

## 图 2-4

![](img/c9f24889fd2f47832bbfd58a740f2229_130_0.png)

## 字符和字符串常量

虽然程序 2-11 很好地说明了字符如何由数字表示，但没有必要直接使用 ASCII 代码。程序 2-12 是另一个以相同方式工作的版本。

## 程序 2-12

```
// This program uses character constants.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << endl;

   letter = 'B';
   cout << letter << endl;
   return 0;
}
```

### 程序输出

```
A
B
```

程序 2-12 将字符常量赋给变量 letter。每当程序处理字符变量时，它在内部都使用表示该字符的代码，因此该程序仍然将值 65 和 66 赋给 letter。

字符常量只能保存一个字符。要在常量中存储一系列字符，需要字符串常量。在以下示例中，'A' 是字符常量，"A" 是字符串常量。请注意，字符常量用单引号括起来，而字符串常量用双引号括起来。

```
cout << "It's ok, ok." << endl;
```

字符串允许将一系列字符存储在连续的内存位置中，长度几乎可以任意。这意味着程序必须有某种方式来知道字符串的长度

