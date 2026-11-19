
## 简单 C 程序示例

simpleExample.cpp

```
/* C Program Example - Course: C Programming
programmer: Don Retzlaff donr@unt.edu

C program to accept two numbers from user and
add the numbers together.
*/
#include <iostream> // include system information

int main() {
 int num1, num2, sum;

 // display initial program identification
 cout << "Simple C Program - Don Retzlaff "
 << "donr@unt.edu" << endl << endl;

 // prompt the user for input
 cout << "Please enter first number: ";
 cin >> num1;
 cout << "Please enter second number: ";
 cin >> num2;

 sum = num1 + num2;
 cout << "The sum is " << sum << endl;

 return 0;
}
```

你可以尝试对本示例程序进行的可能修改，作为独立的练习：

- 修改注释部分和代码部分中的文本，使程序包含你的姓名和电子邮件地址，而不是你的讲师的。
- 将输入值更改为不同的数字，并验证程序是否继续为输入的数字生成正确的输出。
- 将程序中的变量名更改为 "value1"、"value2" 和 "result"（请记住更改行中对变量的所有引用）。
- 修改程序中的某一行，使其不再匹配我们讨论过的语法，并编译程序以查看语法错误消息；将程序恢复到其原始的可编译状态，并验证它将成功编译并生成正确的输出。
- 修改程序，使其提示用户输入三个值而不是两个，并让程序计算输入的三个值的和。
- 修改程序中的计算，使其查找两个值之间的差，而不是和（请记住也要更改输出消息，以指示结果是差而不是和，并将变量名从 sum 改为 difference）。
- 修改程序中的计算，使其查找两个值的乘积，而不是和（请记住也要更改输出消息，以指示结果是乘积而不是和，并将变量名从 sum 改为 product）。

## 与此简单示例相关的常见 C 特性

多行注释由 /* 和 */ 包围

```
/* C Program Example - Course: C Programming
   programmer: Don Retzlaff donr@unt.edu

   C program to accept two numbers from user and
   add the numbers together. */

// single-line comments begin with //

#include <iostream.h> // include system information

int main()      // every C program has a main block
{  int num1, num2, sum;

   // display initial program identification
   cout << "Simple C Program - Don Retzlaff "
        << "donr@unt.edu" << endl << endl;

   // prompt the user for input
   cout << "Please enter first number: ";
   cin >> num1;
   cout << "Please enter second number: ";
   cin >> num2;

   sum = num1 + num2;
   cout << "The sum is " << sum << endl;

   return 0;
}
```

单行注释以 // 开头

- 每个 C 程序都有一个 main 块（过程）；这指示程序开始执行的位置
- 变量在 main 过程开始处定义
- endl 关键字表示输出换行符（回车）
- 花括号 { } 表示 C 程序中代码块的开始和结束
- cin 用于从用户获取输入值
- cout 用于将信息输出到屏幕
- 每条语句以分号结尾（类似于英语中的句子）
- 每个 C 程序的 main 过程应返回一个值
- 赋值运算符 (=) 用于为变量赋值，例如数学表达式

## 第 2 节 - C 基础

就像一本书一样，C 程序由按特定顺序组合在一起的单词、短语、数字和符号组成，以传达某种含义。我们对这些单词、短语、数字和符号的研究始于构成 C 程序的主要组成部分之一：标识符。

## C 标识符

标识符用于我们 C 程序中变量和子程序的名称。

变量表示我们试图操作的程序中的各种值，例如我们试图在支票簿中相加的支票金额，或用于计算圆面积的公式中的值。程序可以使用变量存储不同的值，以便程序可以对完全不同的值执行类似的计算，而无需更改程序代码本身。这些名称称为“变量”，因为它们可以在程序的一次执行到下一次执行之间更改其值。

如前文所述，子程序是命名的指令组，用于在程序内执行一系列操作，例如打印报告。

C 程序的这两个主要组成部分都属于标识符编程类别，基本上是一种在我们的程序中一致命名（和标识）这些组件的方式。

## 标识符语法：

所有标识符都采用特定的表示法编写。该表示法仅由以下内容组成：

- 字母 (A-Z, a-z)
- 数字 (0-9)
- 下划线 ( _ )

标识符名称必须以字母或下划线开头。

标识符名称长度可达 128 个字符。

标识符不能是关键字（参见前文中的列表），但它们可以将关键字作为名称的一部分（`auto` 不能用作变量或子程序名称，而 `automobile` 可以用作标识符）。

## 标识符示例：

```
i count Total TOTAL message numOccur
arrayofvalues counter12 sum_of_digits
salary balance interest deposit
```

## 标识符问题（这些是有效的标识符吗？）:

- decimal
- fido
- DeCimal
- 1234
- Kounter12
- sum_of_digits
- $number
- 5and10
- x
- a+b
- _Total
- This&That
- Bob's

## 基本 C 数据类型

### C 存储信息的方式

当我们希望在 C 程序中处理各种值（主要是数值数据，但也包括其他类型的数据）时，C 语言的语法要求我们明确指示计划使用的数据类型。这主要是为了让编译器可以分配适当的计算机内存来存储我们的值。

C 支持一组基本数据类型，即语言在计算机内存中存储相应数据的方式。这些基本数据类型的标识符名称为：

- int（用于整数：整数的花哨说法）
- float（小数）
- double（高精度小数）
- char（用于字符，如字母），以及
- string（一组字符）

当我们编写不变的数值时，这些称为常量。我们有为每种基本数据类型编写常量的方法：

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_20_0.png)

## float

浮点数（小数）（始终带有小数点的数字）

float 常量示例：

```
123.4F 0.0F -12.34F
```

## double

双精度浮点数（用于更精确的数字）

double 常量示例：

```
1234.56789 -5.8 0.0
```

此处的精度是指计算机能够为数字保持的有效数字的位数。例如，1234000000.0 和 0.000001234 这两个数字具有相同数量的有效数字（4）。

float 值有 7 位有效数字，而 double 值有 16 位有效数字。

### 有效数字问题：

这些数字中有多少位有效数字？

- 12.345
- 0.000120034
- 1203.405
- 00001230.0056000
- 3210000
- 780.000000001

将以下值转换为最多只有三位有效数字：

```
0.0012345
12.345
12345.0
76.34562
87.000012
6000.76
```

## char

单个字符

字符常量是由单引号 ( ' ) 包围的单个字符

字符常量示例：

```
'A' 'a' '0' '?'
```

特殊字符常常（实际上由两个字符组成，第一个字符是反斜杠 ( \ ) ：

- \n - 换行符（在输出中移到下一行开头）
- \t - 制表符（增加项目之间的间距）
- \" - 双引号
- \' - 单引号
- \\ - 反斜杠

