# C 语言编程入门指南






## 登录说明

浏览器最低要求：Internet Explorer 7.0+、Firefox 3.6+、Safari 4.0+ 和 Chrome 9.0+。您的浏览器还必须启用 JavaScript。某些在线出版物可能需要额外的免费浏览器插件（例如，Flash、Adobe Acrobat）。

前往：http://webcom8.grtxle.com/comp1020

您仅在首次访问此页面时需要设置帐户。设置帐户并创建用户名和密码后，您将能够进入此页面的现有用户部分。

### 设置新帐户：

- 1. 在首次用户部分，输入下方提供的访问代码。
- 2. 单击 SUBMIT 按钮。这将带您进入新用户帐户页面，您将在其中创建用户名和密码。（请记下您的用户名和密码，以确保初始设置后能成功登录网站。）
- 3. 输入您的信息，阅读网站条件，然后单击 CONFIRM 按钮。
- 4. 您现在将看到一个链接“单击此处登录”。单击此链接以登录网站。
- 5. 在页面的现有用户部分输入您新创建的用户名和密码以登录网站。单击 SUBMIT 按钮。
- 6. 如果在设置帐户时遇到困难，请勿尝试创建第二个帐户。如有帐户设置困难或其他技术协助需求，请联系：websupport@kendallhunt.com

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_1_0.png)




## 导言

本 **C 语言编程导论** 是一门面向非计算机科学专业学生的课程。它讨论了 C 语言及编程的大多数常见方面，专为几乎没有计算机编程背景的初学者量身定制。

这些笔记旨在作为课堂讲授的补充。它们旨在课堂上使用这些页面的在线版本进行呈现，使您可以轻松跟进，而无需痛苦地尝试将编程示例复制到个人笔记中。这些页面的格式旨在方便您在课堂上讲授材料时在页面上添加自己的笔记。

文本中的编程示例在在线版本中以“实时”编码示例的形式呈现；也就是说，它们使用 webCompiler 环境（由作者开发）显示，这使得学生可以在不安装开发环境或编译器的情况下轻松编译和运行示例程序。这使您能够立即体验编写程序的过程，这在入门级别尤其重要。

学生们常常好奇如果对代码进行自己的修改，程序结果会如何变化。webCompiler 系统便于此操作，使您可以非常轻松地直接从笔记网页修改代码并自行尝试。讲师将在课堂上更多地讨论 webCompiler。

学习编程是一项需要大量练习的技能。大量练习！运行笔记中的程序示例是一个好的开始，但对大多数学生来说，这通常还不够。大多数初学者的一个问题是，他们不确定尝试什么，或者不知道如何想出要编写的编程练习。这就是为什么，在本文展示的许多程序示例之后，都有补充编程问题，它们在性质上都与笔记中的相应练习类似。这些旨在让您有机会尽情练习。

**唐·雷茨拉夫** 是北德克萨斯大学计算机科学系的首席讲师。他教授编程已有四十多年，其中三十三年在北德克萨斯大学（UNT）任教。他于 1978 年获得北德克萨斯州立大学（后来更名为 UNT）计算机科学硕士学位，并自那时起在北德克萨斯大学教授过多种软件开发本科课程，包括 Basic、Pascal、C、C++、Java 和 PHP。他还是该系高年级软件开发课程的协调员和主要讲师，学生在其中开发和维护大型基于 Web 的应用程序。

对于 Don 教授的大多数课程，他都开发了自己定制的课程笔记集，利用各种编程功能和 Web 来增强学生的学习体验。

Don 喜欢与妻子 Elsa 一起旅行、写作、编程，并在家与他们的四只猫共度时光。





## 编程步骤

- 1. 定义要解决的问题。
- 2. 制定解决问题的算法（逻辑步骤）。
  - 示例：给汽车加油
- 3. 使用编程语言编写描述计算机算法的程序。你使用文本编辑器（如记事本）输入程序，并将其保存为通常称为源文件的文件。请注意，不应使用类似 Microsoft Word 的“文字处理器”来编辑源文件。
- 4. 然后将程序翻译成机器语言：使用称为编译器的软件应用程序编译（翻译），并使用链接程序将组成程序的各个模块组合（链接），以创建程序源的可执行映像。
- 5. 最后，你执行（运行）程序，测试程序以查看它是否解决了问题。
- 6. 重复这些步骤，直到程序按你想要的方式运行。

## 编程步骤

这里以更图形化的方式再次展示了编程步骤。

- 编辑源代码
- 使用文本编辑器编写程序
- 编译源代码
- 使用编译器编译和链接程序以创建程序的“可执行”映像
- 运行可执行文件
- 运行程序

## 编程常见注意事项

- 在任何编程语言中编程都需要极度关注细节；编程语言的语法规则非常具体且不可忽视；如果你忽视，你将无法编译程序，挫败感将是你唯一的回报。
- 虽然你可以持续重用从编写其他程序中学到的技能和技巧，但新程序总会需要你无疑从未做过的事情。
- 编程需要彻底理解解决问题的技能和逻辑思维；如果你无法定义解决问题所需的步骤或进行逻辑思考，编程对你来说将只是虚有其表。

### 本非专业C语言入门课程的目的

C是一种功能极其强大、语法丰富的编程语言。因此，本课程将仅讨论基本概念。

由于我们针对非计算机科学专业学生的入门教学方法，将跳过一些专门的命令和功能。

学期结束时，你将了解在C语言中编程的基本过程。

你将打下坚实基础，以便开始进一步学习C语言及其所有强大功能。

## 编程规则与含义

### 语法

与编程语言相关的语法规则。

```
English: subject predicate.
variable = expr op expr;
```

### 语义

编程语言中语句的含义。

```
Result = A - B;
```

从变量A的值中减去变量B的值，并将差值赋给变量Result。

### C语言的历史

C是由AT&T贝尔实验室的丹尼斯·里奇设计的通用编程语言。

它于1972年首次在PDP-11（一种小型计算机系统）上实现。

肯·汤普森（AT&T的另一位研究人员）使用了C的前身（一种称为B的语言）对UNIX操作系统进行了初步开发。

C最初声名鹊起是因为UNIX是用C语言编写的，因此UNIX是第一个完全用高级编程语言编写的操作系统。在那个时间点之前，操作系统是用汇编语言编写的，汇编语言是一种非常接近机器语言的编程语言。

1980年，ANSI（美国国家标准学会）定义了“ANSI C”或“标准C”，标准化了该语言，使得不同编程语言开发者的语言实现都支持相同的语言定义。

本课程将使用名为gcc的基于UNIX的C编译器版本。

C编译器的使用（以及本课程的所有编程和实验室/作业提交流程）将由基于Web的编译器系统管理。

## C语言概述

C是一种结构化语言，支持三种基本编程结构：

- 简单顺序
- if-then-else（条件测试）
- 循环（重复指令）

C通过扩展支持这些结构化语言结构。

编写的每个程序都可以使用这三种标准语言结构来编写。

C是一种面向流的语言：

- 操作可以自动继续到新行。
- 一行可以出现多个命令。
- 命令由分号分隔。

```
double num1,
             totalSalary,
             shares;
```

```
x = y +
numValues - 3
* totalCount;
```

```
cout << "The value is " <<
(x << 12) << endl;
```

```
x = 5; shares = 7.25;
```

C语言中的命令区分大小写（小写字母和大写字母被视为不同）：

```
if is different than IF
```

关键字（有时也称为保留字）是语言中具有特定含义且只能用于该目的的单词。

| auto | double | int | struct |
|------|--------|-----|--------|
| break | else | long | switch |
| case | enum | register | typedef |
| char | extern | return | union |
| const | float | short | unsigned |
| continue | for | signed | void |
| default | goto | sizeof | volatile |
| do | if | static | while |

*特定编译器实现中可能包含其他关键字。*

没有必要背诵关键字，因为编译器会立即告知你是否错误地使用了关键字。

## C语言支持“子程序”

子程序是设计用于在程序中执行特定操作的命名代码模块。编写程序时，我们可以将语句分组并赋予名称，以便在程序的其他地方轻松引用它们。这是编程中一种极其强大且有用的功能，节省了大量重复编码的时间。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_13_0.png)

当子程序被“调用”时，控制权转移到子程序，然后执行其指令。子程序完成后，控制权自动返回到调用指令集，并从中断处继续。

你通过指定子程序名称来引用子程序（注意括号）：

```
displayResults();
```

值（通常称为参数或实参）可以传递给子程序以修改或改变子程序的操作，或者它们修改子程序操作的数据：

```
displayMessage ("Hi there!");
answer1 = sqrt(x);
answer2 = sqrt(y);
```

在C语言中，子程序通常称为函数。

## C语言注释

注释（程序员备注）允许程序员用英语术语而非C代码描述程序中使用的算法和方法。

应在程序中大量包含注释，但不要过度。这些笔记中的示例展示了程序员注释的合理用法。

注释的语法有两种形式：

- 一对分隔符：

```
/* and */
```

用于包围注释。这种形式通常用于多行注释。

- 单个分隔符：

```
//
```

放在注释之前。当前源行的其余部分都被视为注释的一部分。

注释示例：

```
/* Anything inside these delimiter characters */
```

```
/* Comments can also be continued onto multiple lines, if you wish */
```

```
// Single line comments
```

## C程序的基本结构

一本典型的书由一系列章节组成：

- 标题页
- 作者致谢
- 目录
- 若干内容章节
- 附录
- 索引

C程序也由一系列必须按特定顺序出现的章节组成：

- 标识程序、其作者和程序主要目的的介绍性注释
- “包含文件”（程序将使用的其他代码模块的描述）
- 全局变量定义（整个程序中使用的值）
- 函数（子程序）定义。
- 主（主要）函数定义（程序将开始执行的位置）：

```
int main() {
    Local variable definitions
    Instructions
}
```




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

### C 标识符

标识符用于我们 C 程序中变量和子程序的名称。

变量表示我们试图操作的程序中的各种值，例如我们试图在支票簿中相加的支票金额，或用于计算圆面积的公式中的值。程序可以使用变量存储不同的值，以便程序可以对完全不同的值执行类似的计算，而无需更改程序代码本身。这些名称称为“变量”，因为它们可以在程序的一次执行到下一次执行之间更改其值。

如前文所述，子程序是命名的指令组，用于在程序内执行一系列操作，例如打印报告。

C 程序的这两个主要组成部分都属于标识符编程类别，基本上是一种在我们的程序中一致命名（和标识）这些组件的方式。

### 标识符语法：

所有标识符都采用特定的表示法编写。该表示法仅由以下内容组成：

- 字母 (A-Z, a-z)
- 数字 (0-9)
- 下划线 ( _ )

标识符名称必须以字母或下划线开头。

标识符名称长度可达 128 个字符。

标识符不能是关键字（参见前文中的列表），但它们可以将关键字作为名称的一部分（`auto` 不能用作变量或子程序名称，而 `automobile` 可以用作标识符）。

### 标识符示例：

```
i count Total TOTAL message numOccur
arrayofvalues counter12 sum_of_digits
salary balance interest deposit
```

### 标识符问题（这些是有效的标识符吗？）:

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

### 基本 C 数据类型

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

### float

浮点数（小数）（始终带有小数点的数字）

float 常量示例：

```
123.4F 0.0F -12.34F
```

### double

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

### char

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





### 字符串

字符串是一串字符，后跟一个特殊的终止字符（称为空字符）；当使用双引号（"）指定字符串时，假定存在终止空字符。

### 字符串常量示例：

- "零个或多个字符"
- "这是一条消息。\n"
- "这\t包含\t制表符。"
- "A"
- ""

请注意字符串 "A" 与字符 'A' 之间的区别——字符串 "A" 实际上包含两个字符：'A' 和终止空字符。C 编译器认为 "A" 和 'A' 是两种完全不同的类型。

### 数据类型问题：以下常量的数据类型是什么？

- 27
- 2.32
- "name"
- 'X'
- 0X245F
- stuff
- -123.456
- $12.22
- 10234
- -90.4321F
- 234X
- dollar
- "Name"
- 'X'
- ""
- 1.212862

### C 变量声明

如前所述，变量表示程序运行过程中值可改变的程序中的值。

C 语法要求所有变量必须在程序中使用前定义。您通过将数据类型与变量关联来定义变量，使用以下语法：

### C 变量声明语法：

```
type identifier;
type identifier1, identifier2;
type identifier = value;
```

type 是我们之前讨论过的五种基本 C 数据类型之一：

```
int float double char string
```

identifier 是您为要在程序中声明的变量选择的名称。变量语法受之前概述的 C 标识符规则限制。

在单个声明语句中，您可以声明任意数量的相同类型的变量。只需用逗号分隔每个变量名来创建变量列表即可。

您也可以在声明语句中初始化（立即赋值）变量，方法是在标识符名称后跟等号和要赋予的值。

与 C 中的所有命令一样，C 变量声明以分号结束。

### C 变量声明示例：

```
int x;

string FirstName;

float percentage;

int total, sum, value;
```

```
double money = 1234.23;
char Grade = 'A';
int a,
    b,
    c;
```

### 变量定义问题：根据英文描述定义以下变量组：

- 名为 "count" 的整型变量：
- 名为 "Area" 的双精度变量：
- 名为 "Sum" 和 "Difference" 的两个整型变量：
- 初始化为 27.3 的名为 "Total" 的浮点型变量：
- 名为 "LetterGrade" 的字符型变量：
- 初始化为 100 的名为 "ExamGrade" 的整型变量：
- 名为 "EmployeeName" 的字符串变量：
- 初始化为 123.45 的名为 "Circumference" 的双精度变量：
- 名为 "Product"、"SubTotal" 和 "Balance" 的三个浮点型变量：

### C 算术运算符

计算机最初发明的主要目的是快速且准确地执行数学计算。这要求我们在程序中对存储和使用的值进行数学操作。

C 提供了一组基本的数学运算，可用于我们的变量和常量：

- * 乘法
- / 除法
- % 取模（余数）
- + 加法
- - 减法

使用这些运算符的数学表达式的简单示例可能如下所示：

```
23 + 15
78.23 / 10.2
6.234 * 1.2
16.2 + 5.4 * 43.2
```

当同一数学表达式中使用两个或多个运算符时，运算符优先级规则生效。

运算符优先级定义了哪些运算符优先（首先执行）。C 的运算符优先级规则简单明了，与我们在数学中通常学到的相符：

- * / %（从左到右处理）
- + -（从左到右处理）
- 可以通过将操作括在括号（ ）中来更改优先级规则。

以下是使用数学运算符、数值常量和变量的 C 数学表达式的其他示例：

```
num1 + num2
a - b * c
(a - b) * c
1.0 / (Total * 5.12 - 1.3)
Num % 10
```

### 整数算术

使用整数变量和常量进行计算时，适用特殊的整数算术规则：

下面是“长除法”的可视化表示，以及用于定义操作各主要组成部分的术语。还给出了一个实际示例：

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_27_0.png)

除法运算符 / 在与整数值一起使用时，将产生除法结果的商部分：127 / 5 的结果为 25。

取模运算符 % 在与整数值一起使用时，将产生除法结果的余数部分：127 % 5 的结果为 2。

除法运算符在与 float 或 double 值一起使用时，将产生预期的小数结果：127.0 / 5.0 的结果为 25.4。

### 整数算术问题：

以下基于整数的数学表达式的结果是什么？

- 12 + 7
- 10 / 4
- 27 / 6
- 12 % 20
- 22 % 5
- 125 % 10
- 66 % 11
- 70 % 11
- 6 % 15
- 23 % 2
- 18 % 2
- 126 % 2
- 75 % 2

### C 变量赋值

### C 变量赋值语法：

```
variable = expression;
```

```
var1 = var2 = expression;
```

### C 变量赋值语义：

求解右侧表达式的值，并将求解后的表达式值赋给赋值运算符 = 左侧的每个变量。

请始终记住，在 C 中，等号运算符 (=) 始终表示赋值，绝不表示“等于”。

### C 赋值语句示例：

```
interest = 10;
```

```
total = sum * 5 - 1;
```

```
num1 = num2 = 0.0;
```

```
count = sum = val = total / (interest + 1);
```

当赋值语句存在某些语法问题时，编译器通常会产生以下特殊术语：

lvalue - 可以出现在赋值运算符左侧的内容

rvalue - 可以出现在赋值运算符右侧的内容

```
lvalue = rvalue;
```

```
x + 1 = y;
```

（这会产生“非法 lvalue”语法错误）

为了确保您牢固掌握赋值语句背后的概念，以下指令是否有效，如果有效，它是什么意思？

```
int x = 5;
```

```
x = x + 1; // a valid command?
```

首先，这是一个合法的 C 赋值语句。为什么？因为它符合赋值语句的语法规则。等号（赋值）运算符右侧有一个合法的数学表达式，等号运算符左侧有一个单个变量名。那么，如果该命令合法，它是什么意思（其语义是什么）？

请记住，您始终首先求解赋值运算符右侧的数学表达式。表达式 x + 1 表示取 x 的当前值（5），然后加 1。计算机不会将 1 加到 x；它会临时存储加法结果而不更改变量。结果表达式的值为 6。然后该值通过赋值运算符赋给 x。

解释该语句的另一种方式：

```
x = x + 1;
```

这是给 x 加 1 的数学概念。虽然这种语句初次看到时看起来有点奇怪，但当您完全理解赋值运算符 = 的含义时，它们就完全合理了。

- 以下是一些供您学习的类似问题：
- 将以下英文短语翻译为 C 赋值语句：
  - 将 1 加到变量 a。
  - 从变量 y 减去 1。
  - 将变量 total 乘以 10。
  - 将 5 加到变量 counter。
  - 将变量 box 除以 12.2。
  - 将 100 加到变量 percent。

### 赋值语句和 C 数据类型

使用 C 的赋值语句和算术表达式时，应注意语句中引用的变量和常量所使用的数据类型。如果可能，所有变量和常量应始终为相同类型：

```c
double num1, num2, num3;

num1 = 12.3;
num2 = 43.7;
num3 = num1 + num2;
```

但是，有时可能需要混合变量和常量的类型。程序员需要了解编译器将进行的数值转换类型。基本数值转换规则如下：

- 如果同一数学表达式中混合了两个或多个数值数据类型，则将使用两种类型中“更宽”（或更精确）的类型进行计算。
- 当使用赋值运算符（等号 =）将数学表达式的结果赋给变量时，计算结果会自动采用赋值运算符左侧变量的类型。

例如，如果在表达式中将整数和 float 在数学上组合，例如：

```
10.2F + 5
```

加法操作发生前，整数值（5）将暂时转换为其 float 等效值（5.0f）。请注意，您不会直观地看到此转换发生；编译器会为您透明地处理此转换。

如果在表达式中将整数和 double 在数学上组合，例如：

```
12 * 78.43
```

乘法发生前，12 将暂时转换为 double（12.0）。





如果在表达式中组合使用 float 和 double，例如：

```cpp
10.2F / 5.003
```

编译器在执行除法之前，会暂时将 float 值转换为 double。

在以下赋值示例中，因为接收结果的变量是 float，所以结果值将被转换为 float（在此示例中为 60.0F），尽管数学表达式仅涉及整数。

```cpp
float num;
num = 12 + 48;
```

在以下示例中，数学表达式的初始计算结果为 double，因为变量 total 是 double，并且它是表达式中三个值中最精确的。但是，因为被赋值结果的变量是 float，所以结果将由编译器自动转换为 float（在此示例中，值为 48.0F）。

```cpp
float num;
int sum = 50;
double total = 1.2;
num = sum + total - 3.2F;
```

无论数学表达式多么精确，当赋值语句的结果变量是整数时，结果将始终转换为整数。请参见以下示例：

```cpp
float num = 31.2F;
double total = 1.2;
int result;
```

```cpp
result = 34.2 + 21.117; // 55
```

```cpp
result = total - num + 5; // -25
```

```cpp
result = num + 0.7; // 31
```

在这些示例中还需要注意的另一件重要事情是，整数算法会截断 float 或 double 值；也就是说，在赋值时不会保留小数部分。尽管数学包括舍入规则，但 C 在将值赋给整数时不使用这些规则。

虽然这些数值转换会自动发生，但程序员应该意识到它们，因为执行转换需要时间，这意味着程序会因为它们而运行得更慢。因此，应尽可能避免转换。

### 类型转换问题

假设有以下变量声明，表达式/赋值的结果数据类型是什么？

```cpp
int num1, num2;
float num3;
double num4, num5;
```

```cpp
num1 + num3
num3 - num5
num1 / num4
num1 * num2 + 5
num1 - num2 * 10.2F
num5 * num4 - 12.34
```

```cpp
num1 = num2 + 5;
num2 = num1 - num3;
num3 = num2 - 54 * num4;
num4 = 12;
num1 = num4 * 10.0 + num5;
num1 + num2 = num3;
```

虽然整数算法默认不提供舍入，但你能想到一种数学方法来实现它吗？

例如，假设你的程序中有以下几行：

```cpp
int num;
float num1 = 27.76F;
```

如果你想将 float 变量 num1 的值赋给整数变量 num，但希望结果是舍入而不是截断，该如何实现？

### 包含 C 头文件

C 头文件包含有关其他 C 代码模块的信息，例如函数规范、常量和其他用户定义的类型。通过提供一种简单的方式来包含这些附加信息（而无需自己全部输入），这对程序员的编码时间是巨大的节省。

```cpp
Including Header file Syntax:
#include <headerfile_name>
```

| 头文件 | 描述 |
|-------------|-------------|
| #include <iostream> | 标准键盘和屏幕相关操作 |
| #include <cctype> | 关于常见转换和测试函数的信息，例如测试字符是否为大写，或将大写字母转换为小写 |
| #include <cmath> | 提供对常见数学运算的访问，例如 sqrt() 和 abs() |

你将一个或多个这些 #include 语句放在程序开头，具体取决于你希望在程序中使用哪些库。

随着学期的进行，我们会指出每个程序适合使用哪些库。但是，总的来说，我们始终包含 iostream 库：

```cpp
#include <iostream>
```

### 简单的 C 输出：cout

cout 输出流是向屏幕显示输出最常用的方法：

```cpp
cout output stream Syntax:
cout << value << endl;
The output operator << is used to separate the individual values displayed.
The special I/O-manipulator endl can be used to move the output stream to a new line (the same as pressing the Enter key in a word processor).
```

cout 命令示例：

```cpp
cout << "This is a message." << endl;
cout << "More text but" << endl
<< "on two lines." << endl;
cout << "A long string" << endl
<< "that appears on more than "
<< "one line; two in fact." << endl;
```

变量（甚至数学表达式）可以包含在输出流中，它们的值将被显示。包含变量时应小心，因为间距可能是一个问题。

```cpp
cout << "The answer is " << num << endl;

cout << num1 << " " << num2 << endl;

cout << "Num1: " << num1 << endl
<< "Num2: " << num2 << endl;

cout << "The result is " << num1 + num2 << endl;
```

### 使用 cout 命令的完整 C 程序示例

以下是两个完整的 C 程序，演示 cout 以及我们已经学过的一些其他语句：

coutExample1.cpp

```cpp
// cout output stream Example

#include <iostream>

int main() {
    cout << "This is nothing but text." << endl;

    cout << "So is this" << endl
    << "but on two lines." << endl << endl;

    return 0;
}
```

```cpp
// cout output stream Example

#include <iostream>

int main() {
    int intnum;
    float floatnum;
    double doublenum;

    cout << "This program demonstrates displaying "
         << endl
         << "output with variable references."
         << endl << endl;

    intnum = 209;
    cout << "Result: " << intnum << endl;

    floatnum = 20.12F;
    cout << "Result: " << floatnum << endl;

    doublenum = 123.456;
    cout << "Result: " << doublenum << endl;

    cout << "Two values: "
         << intnum << " "
         << floatnum << endl;

    return 0;
}
```

### 你可以尝试作为单独练习的此示例程序的可能修改：

- 包含一个输出语句，在同一行显示你的名和姓。
- 包含一个输出语句，在两行分别显示你的名和姓。
- 包含一系列输出语句，在你的名字周围都显示星号，例如：

```
**************
* Sally Sweet *
**************
```

- 包含一个输出语句，在两行分别显示两个变量“intnum”和“floatnum”的值。
- 包含一个输出语句，在三行分别显示本程序中所有三个变量的值。
- 修改程序，使三个变量被赋予不同于所示的值，并显示它们的值。
- 修改程序，将浮点值（如 12.345）赋给整数变量，然后显示它；考虑你得到的输出。这是你预期的吗？
- 修改程序，将整数值（如 562）赋给 float 变量，然后显示它；考虑你得到的输出……这是你预期的吗？
- 修改程序，先将浮点值赋给 float 变量，然后将 float 变量赋给整数变量，然后显示整数变量；考虑你得到的输出。这是你预期的吗？
- 声明一个额外的整数变量并为其赋值，然后显示它。
- 包含一个输出语句，显示两个整数变量（来自上一个练习），中间没有任何空格；输出看起来像你预期的吗？
- 定义一个整数变量并为其赋予一个非常大的数字（例如 7500000000）。使用 cout 命令显示该整数变量的值。看起来正确吗？如果不是，可能出了什么问题？
- 定义一个 float 变量并为其赋予一个非常大的小数值（例如 1.234 x 10^30）。使用 cout 命令显示该 float 变量的值。看起来正确吗？如果不是，可能出了什么问题？





### 从用户获取输入：cin 流

cin 输入流命令提供了一种与用户交互的简便方法。在许多情况下，程序可以设计为处理各种输入数据。该命令旨在接收用户输入的数据值。正如你所料，它使用变量来存储用户输入的这些值。

### cin 输入流语法：
cin >> variable;

### cin 输入流语义：
"从用户的键盘接受用户输入的内容，并将该值存储在指定变量中。"

为简单起见，通常只以这种方式指定输入单个变量。

下面是几个示例，展示如何提示用户输入，然后使用 cin 命令接受该输入并将其存储在指定变量中：

```
int numChildren;
float salary;

cout << "Enter children: ";
cin >> numChildren;

cout << "Enter your salary: ";
cin >> salary;
```

### cin 和 cout 示例

```
cin coutExample1.cpp

// cin and cout stream example

#include <iostream>

int main() {
  int intnum;
  float floatnum;
  double doublenum;

  // Use a "prompt" to identify for the user what
  // the program wants him/her to enter
  cout << "Enter an integer: ";
  cin >> intnum;

  cout << "The value was "
       << intnum << endl << endl;

  cout << "Enter a float: ";
  cin >> floatnum;
  cout << "Result: " << floatnum << endl << endl;

  cout << "Enter a double: ";
  cin >> doublenum;
  cout << "Result: " << doublenum << endl << endl;

  cout << "Display all three values:"
       << endl
       << doublenum << " " << floatnum << " "
       << intnum << endl;

  return 0;
}
```

### cin_coutExample2.cpp

```
// cin and cout example that performs math

#include <iostream>

int main() {
    int num1, num2, sum;

    cout << "Enter your first number: ";
    cin >> num1;

    cout << "Enter your second number: ";
    cin >> num2;

    sum = num1 + num2;

    cout << endl
    << "Their sum is " << sum << endl;

    cout << "Another way: " << num1 + num2 << endl;

    return 0;
}
```

### 你可以尝试对本示例程序进行的可能修改（作为独立练习）：

- 修改程序，使其包含一个表示学生等级的字符变量，提示用户输入等级字母，并将该字母赋值给字符变量。
- 修改程序，使其包含两个表示学生名和姓的字符串变量。然后提示用户输入名，接受用户输入，接着提示用户输入姓，接受用户输入。
- 然后在两行分别显示用户的名和姓。
- 然后在同一行显示用户的名和姓，中间用空格分隔。
- 然后再次显示用户的姓名，但这次先显示姓，后跟逗号和空格，然后是名；例如：Rettlaff, Donald
- 在学生姓名周围添加星号，如：*** Rettlaff, Don ***
- 提示用户并接受五个独立的整数值，并计算这五个值的平均值（作为整数结果）。
- 提示用户并接受五个独立的整数值，并计算这五个值的平均值（作为小数结果）。
- 编写一个简单的行程规划器。提示用户输入乘客数量（整数）、行程长度（英里，浮点数）、油箱容量（加仑，浮点数）、汽油价格（浮点数）以及汽车的每加仑英里数（浮点数）。程序应计算所需的油箱数量、所需汽油的总价格，以及如果费用平均分摊，每位乘客的价格。
- 编写一个找零计算器。提示用户输入找零金额（例如 87¢），并确定该金额可以分成多少个25美分硬币、10美分硬币、5美分硬币和1美分硬币。
- 提示用户并接受一个表示英热单位（Btu's，British Thermal Units）值的小数值（double），并将该值转换为焦耳，其中 1 焦耳 = 0.948 英热单位。
- 提示用户并接受一个表示节（knots）值的小数值（float），并将该值转换为英里/小时，已知 1 节 = 101.269 英尺/分钟，1 英里 = 5280 英尺。
- 提示用户并接受天数（整数），计算并显示对应的秒数。
- 提示用户并接受秒数（整数），并将该值作为午夜过后的秒数，以便按 hours:minutes:seconds 格式显示时间。
- 提示用户并接受披萨的半径（浮点数）以及披萨的总价格（浮点数）。假设披萨将被分成8个大小相等的片。计算并显示披萨的平方英寸数、每片的价格以及每平方英寸的价格。
- 提示用户并接受华氏温度（double）。计算并显示该温度对应的摄氏度，已知转换公式为 Celsius = (Fahr - 32.0) * 5.0 / 9.0。

### 关于 cout 和 cin 语法的注意事项

你可能已经注意到，cout 和 cin 命令的语法在多个方面非常相似。其中最重要的是使用特殊运算符 << 和 >>。这些运算符在两个命令之间**不可互换**。

- << 只能与 cout 命令一起使用。
- >> 只能与 cin 命令一起使用。

```
cout << num << endl; // Correct!
cout >> num >> endl; // INCORRECT !!
```

```
cin >> num; // Correct!
cin << num; // INCORRECT !!
```

一个可能有助于你记住哪个是哪个的心理技巧是，认为运算符 << 和 >> 指示数据流向；也就是说，输出被发送到 cout 命令进行显示，因此方向指示如下：

```
cout << num << endl;
```

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_43_0.png)

而输入是从 cin 命令设置并由你指定的变量接收：

```
cin >> num;
```

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_43_1.png)

幸运的是（？），C编译器理解这种区别，如果你将运算符与错误的命令一起使用，将会收到语法错误。

### 处理语法错误和逻辑错误

无论我们喜不喜欢，程序中的语法错误和逻辑错误都是程序员生活中的常态。我们是人类；无论我们多么优秀或编程多久，语法错误和逻辑错误都会发生。

因为它们是我们编程现实的一部分，当它们发生时，我们该如何应对？大多数语法问题相对简单——在你弄懂它们之后！在找到解决方案之前，你可以做些什么来帮助发现问题，而不必一定去找别人寻求帮助？

我们可以从小时候玩的益智游戏中汲取经验——找不同游戏——你需要查看两张图片，并尝试找出两张图片之间的区别。例如：

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_44_0.png)

© rtscheister, 2011. 根据 Shutterstock, Inc. 的授权使用。

使用同样的技巧，当你的程序中出现语法问题时，你需要将源代码行与命令的语法规则以及我们在笔记中呈现的许多示例进行比较，看看它们有何不同和相同之处。语句的写法上的差异通常会给出语法问题存在的线索。例如：

```
varname = expression; // assignment stmt syntax
	total = a + b - c; // legal
	result = balance * interest; // legal

x + y = z; // ???
```

最后一条赋值语句会产生语法错误。为什么？它与合法示例中的语法有何不同？

这个赋值语句呢？它合法吗？：

a = a + 1;

你应该始终花时间回顾课程笔记以及在笔记和课堂上呈现的示例，复习笔记中每个部分的内容，并将示例与看似有问题的语句进行比较。

当语句涉及变量时，请始终记住，你使用的每个变量都必须先声明。未声明的变量也可能导致语法错误。

你能独立解决的错误越多，你就会成为越好的程序员，当你再次遇到语法错误（你一定会再次遇到语法错误）时，你也会更有准备去解决它。

对于运行时逻辑错误，它们通常要难得多。这些通常需要你花时间查看你试图解决的问题，以及你解决问题的算法是否正确，以及你是否正确地编码了该算法。





### 变量赋值回顾

在我们学习 C 语言的迄今为止，我们已经见过三种给变量赋值的不同方式。作为本节笔记结束时的提醒，我们再次呈现这三种方式：

### 当声明变量时

当你首次声明变量时，可以选择在此时立即为变量赋值。以下是一些示例：

```
int num = 5;

float total = 0.0F;

string name = "Fred Farkle";

char grade = 'A';
```

请记住，如果你在声明变量时没有为其赋初始值，那么在使用其他方法之一为其赋值之前，其值都是未知的。你不应该在先为变量赋值之前引用一个从未被赋值的变量；否则，使用该变量进行的任何计算结果都将不可预测。

### 使用赋值运算符为变量赋值时

为变量赋值最常用的命令是赋值语句。该语句使用赋值运算符（=）。你可以将常量值、另一个变量的值或数学表达式的结果赋给变量。

以下是使用赋值运算符进行变量赋值的几个示例：

```
x = 5;
name = "Sally Smith";
a = x;
total = sum + value - 3;
```

请务必记住，先计算赋值运算符右侧的值，然后将结果赋给运算符左侧的变量。

### 从用户输入中读取变量时

为变量赋值的第三种方法是使用 cin 语句。它从输入中读取一个值，并将其赋给语句中指示的变量。以下是几个示例：

```
cin >> data;
cin >> num1;
cin >> x;
```

## 第 3 节 - 条件语句

### if 条件语句

### 比较运算

if 条件语句使我们能够在程序中提出问题（例如：“变量 x 是否等于变量 y？”），并根据比较结果执行不同的任务。这种逻辑比较能力是计算机区别于普通电子计算器的关键要素之一。

```
if Conditional Syntax:

if (expression) statement;

if Conditional Semantics:

"If the expression is true, then execute statement, else continue to next instruction "
```

表达式通常涉及两个或多个值的逻辑比较，例如：

```
discount < 10.0
```

表达式始终被解释为真/假结果。

C 甚至可以将标准数学表达式解释为逻辑表达式。C 认为任何非零值都为真，而任何计算结果为 0 的值都被视为假。

### 比较运算符

进行比较时，通常涉及程序中两个或多个值的比较问题。C 语言支持多种比较运算符，其中大多数你从数学背景中应该已经熟悉：

| 运算符 | 含义 |
|---|---|
| < | 小于 |
| <= | 小于或等于 |
| > | 大于 |
| >= | 大于或等于 |
| == | 等于 |
| != | 不等于 |
| && | 与 |
| || | 或（两个竖线） |
| ! | 非 |

### C if 条件语句示例：

```
if (result > 200) total = result + 5;

if (discount < 10.0)
    cout << "Low discount" << endl;

// a "compound" comparison that uses && (and)
if (num < 10 && total <= 5) x = 7;

// a "compound" comparison that uses || (or)
if (interest == 5.5 || debt < 10000.0)
    cout << interest << " " << debt << endl;
```

```
// Example without using a comparison operator:
// "if the difference between total and value1
// is non zero, display total."
if (total - value1) cout << total << endl;
```

```
// The hard way to do more than one thing
// as a result of a conditional
if (sum > 50) total = sum * sum;
if (sum > 50) cout << total << endl;
```

每当需要执行等值比较时，你都应非常谨慎。这需要使用双等号（==）运算符：

```
if (total == 12.5) cout << total;
```

意外使用单等号（=）：

这可不一样！请记住，单等号是赋值运算符，它的意思是取等号右侧的值并将其赋给左侧的变量。它不表示比较。这是 C 语言编程中最常见的错误之一。

### if 条件语句代码示例

ifExample1.cpp

```
// if Conditional Example 1

#include <iostream>

int main() {
    int counter;

    cout << "if Conditional Example 1" << endl << endl;

    cout << "Enter a number: ";
    cin >> counter;

    if (counter > 100)
        cout << "The number is > 100." << endl;

    return 0;
}
```

```
// if Conditional Example 2
// Determine if the value entered is negative,
// positive, or zero

#include <iostream>

int main() {
double counter;

cout << "If Conditional Example 2" << endl << endl;

cout << "Enter a number: ";
cin >> counter;

if (counter < 0.0)
cout << "The value entered is negative." << endl;

if (counter == 0.0)
cout << "The value entered is 0." << endl;

if (counter > 0.0)
cout << "The value entered is positive." << endl;

return 0;
}
```

### C 语言代码块

语句可以通过用花括号括起来分组为代码块：
{ }

代码块对于 if 条件语句至关重要，用于处理当条件为真时希望执行两条或多条指令的情况。

涉及 if 条件语句中代码块的 C 语言代码示例：

```
// Without a block
if (a > b) sum = sum + total;
if (a > b)
cout << "The sum is " << sum << endl;
```

```
// With a block
if (a > b) {
sum = sum + total;
cout << "The sum is " << sum << endl;
}
```

```
if (numValues > 0 && test <= 5) {
cout << "Enter new value: ";
cin >> value;
numValues = numValues + 1;
if (x == y) value = value - numValues;
}
```

```
if (interest_rate > 10.0F) {
cout << "High interest rate." << endl;
if (mortgage > 100000.00F) {
total = total + 1;
finance = mortgage * 0.004F;
}
}
```

请注意前面代码示例中**缩进**的使用。使用缩进对于显示程序的嵌套逻辑非常重要。

当程序中存在多个代码块时，它们相互嵌套，每个块完全包含在另一个块内，类似于套娃，或者**俄罗斯套娃**。

程序员需要始终意识到的一个目标是，他们的源代码格式应便于其他程序员（以及他们的老师！）阅读。如果没有缩进，代码块可能会难以理解得多：

```
if (interest_rate > 10.0F) {
    cout << "High interest rate." << endl;
    if (mortgage > 100000.0F) {
        total = total + 1;
        finance = mortgage * 0.004F;
    }
}
```

这些指令的执行顺序是什么？是简单的顺序吗？缩进当然暗示了这一点。第二个执行什么？第三个？等等。如果没有使用缩进来帮助澄清执行顺序，这并不明显。

术语提醒：

### 复合 if：

当复合比较运算符 && 或 || 用于 if 语句中时：

```
if (n > 5 && a == 10)
    cout << "message" << endl;
```

### 嵌套 if：

当一个 if 位于另一个 if 语句的主体内时：

```
if (n > 5) {
    if (a == 10)
        cout << "message" << endl;
}
```

### if-else 条件语句

在进行比较时，有时你希望根据比较结果为真或假执行两种截然不同的操作。如果使用已经讨论过的基本 if 条件语句，这将需要两个独立的 if 语句来产生两个结果：

```
if (value >= 7.2)
    cout << "Display one thing." << endl;

if (value < 7.2)
    cout << "Display something else." << endl;
```

if-else 条件语句是为了简化这种比较形式而创建的：

if-else 条件语句语法：

```
if (expression) statement1;
else statement2;
```

if-else 条件语句语义：

> "如果表达式为真（非 0），则执行语句 1，否则执行语句 2。"

if-else 条件语句示例：

```
// find the largest of a and b;
// save in z
if (a > b) z = a;
else z = b;
```

```
if (value >= 7.2)
    cout << "Display one thing." << endl;
else
    cout << "Display something else." << endl;
```


if-else 命令产生一种称为 *互斥* 的代码效果。互斥简单来说就是，如果有一系列两个或更多可供选择的值，则其中只有一个会被实际选中。当多个 if-else 语句组合在一起时，只会出现一个结果：

```
if (counter < 0.0)
    cout << "Value is negative." << endl;
else if (counter > 0.0)
    cout << "Value is positive." << endl;
else
    cout << "Value is 0." << endl;
```

在这个示例中，这三条 cout 输出语句被认为是 *互斥* 的，因为无论 counter 的值是什么，其中只有一条会显示其输出。if-else-if-else 序列创建了这种互斥逻辑。

### if-else 条件代码示例

### ifelseExample1.cpp

```
// if-else Conditional Example 1

#include <iostream>

int main() {
  int counter;

  cout << "if-else Conditional Example 1" << endl << endl;
  cout << "Enter a number: ";
  cin >> counter;

  if (counter > 100)
    cout << "The number is > 100." << endl;
  else
    cout << "The number is <= 100." << endl;

  cout << endl << "Enter another number: ";
  cin >> counter;

  if (counter > 100)
    cout << "The number is > 100." << endl;
  else if (counter <= 0)
    cout << "The number is <= 0." << endl;
  else
    cout << "The number is between 0 and 100." << endl;

  return 0;
}
```

你可以尝试对本示例程序进行的可能修改（作为独立练习）：

- 从用户处获取一个整数值，仅当输入的值小于 0 时显示一条消息。
- 从用户处获取一个整数值，仅当输入的值小于或等于 0 时显示一条消息。
- 从用户处获取两个整数值，将它们相加，然后如果输入值的和大于或等于 50，显示一条消息。
- 从用户处获取两个整数值，将它们相乘，然后如果输入值的积大于 100，显示一条消息。
- 从用户处获取两个整数值，并显示两个值中较大的那个值。
- 从用户处获取两个整数值，并显示两个值中较小的那个值。
- 从用户处获取两个整数值，并指示这两个值是否相等。
- 从用户处获取三个整数值，并指示这三个值中最小的值。
- 从用户处获取三个整数值，并指示这三个值中最大的值。
- 对 float 变量进行类似练习。
- 从用户处获取两个整数值，并显示一条消息，指示第二个数是否能整除第一个数（没有余数）。
- 一个棘手的练习：从用户处获取一个整数值，然后显示一条消息，指示输入的值是偶数还是奇数。（提示：取模（余数）运算符在此处可能会很有用。）

### ifelseExample2.cpp

```
// if-else Conditional Example 2
// This example includes compound-if comparisons

#include <iostream>

int main() {
  int counter;

  cout << "if-else Conditional Example 2" << endl << endl;

  cout << "Enter a number: ";
  cin >> counter;
  if (counter > 0 && counter < 100)
    cout << "The number is between 1 and 100." << endl;
  else
    cout << "The number is not between 1 and 100." << endl;

  cout << endl << "Enter a number: ";
  cin >> counter;
  if (counter < 1 || counter > 100)
    cout << "The number is not between 1 and 100." << endl;
  else
    cout << "The number is between 1 and 100." << endl;

  return 0;
}
```

### 你可以尝试对本示例程序进行的可能修改（作为独立练习）：

- 从用户处获取一个整数值，并通过判断其是否能被 2 整除，显示一条消息指示该值“可能”是质数。
- 从用户处获取一个整数，并显示一条消息，指示输入的值是否在 10 到 20 的范围内（包含端点）。
- 从用户处获取一个整数，并显示一条消息，指示输入的值是否在 -25 到 0 的范围内（包含端点）。
- 从用户处获取一个小数（带小数部分的数字），并显示一条消息，指示输入的值是否在 10.6 到 20.23 的范围内（包含端点）。
- 从用户处获取一个小数（带小数部分的数字），并显示一条消息，指示输入的值是否在 1.0 和 2.0 之间的范围内（不包含端点，即如果是 1.0 或 2.0，则不在范围内）。

### ifelseExample3.cpp

```
// if-else Conditional Example 3

#include <iostream>

int main() {
int counter;

cout << "if-else Conditional Example 3" << endl << endl;

cout << "Enter a value: ";
cin >> counter;

// Example that includes multiple statements (block)
if (counter < 0) {
cout << "The number is negative, "
"so turn it to positive." << endl;
counter = -counter;
}
else {
cout << "The number is positive, so double it."
<< endl;
counter = counter + counter;
}

cout << endl << "Enter a number: ";
cin >> counter;
if (counter < 10)
if (counter < 5)
cout << "The number is less than 5." << endl;
else ; // do nothing -- "null else"
else if (counter > 20)
    cout << "The number is greater than 20." << endl;
else
    cout << "The number is between 10 and 20." << endl;

// Same code using a block instead
cout << endl << "Enter a number: ";
cin >> counter;
if (counter < 10) {
    if (counter < 5)
        cout << "The number is less than 5." << endl;
}
else if (counter > 20)
    cout << "The number is greater than 20." << endl;
else
    cout << "The number is between 10 and 20." << endl;

return 0;
}
```

### 你可以尝试对本示例程序进行的可能修改（作为独立练习）：

- 从用户处获取一个整数值，并判断其是否大于 100。如果是，将该值乘以 5，从该结果中减去 8，并显示结果。如果该值小于或等于 100，则从用户处获取第二个值，将两个值相加，并显示它们的和。
- 从用户处获取两个小数（float）。你打算用第一个数除以第二个数，但要确保不尝试除以 0。如果第二个数是 0.0f，显示一条适当的消息；否则显示第一个数除以第二个数的结果。
- 提示用户以小写字符串形式输入当前月份（如 "september"）。显示他们指定月份的天数，已知九月、四月、六月和十一月有 30 天，二月有 28 天，其余月份都有 31 天。
- 提示用户以整数代码形式输入当前月份（1 表示一月，2 表示二月，以此类推，12 表示十二月）。显示他们指定月份的天数，已知九月、四月、六月和十一月有 30 天，二月有 28 天，其余月份都有 31 天。
- 提示用户以整数形式输入其课程成绩。确定并显示其对应的等级，假设 A: 90–100，B: 80–89，C: 70–79，D: 60–69，F: 0–59。
- 提示用户以小数值（float）形式输入其课程成绩。确定并显示其对应的等级，假设 A: 89.5–100，B: 79.5–89.5，C: 69.6–79.6，D: 59.5–69.5，F: 0–59.5。

### 关于复合 if 的更多讨论

如前所述，复合 if 涉及使用 &&（与）和 ||（或）运算符，它们提供了一种在单个 if 命令中进行多个比较的简便方法。

```
if (x > y && a == b)
```

```
if (num1 < total || sum <= balance)
```

正确组合逻辑表达式至关重要。

对同一值进行多个比较时要非常小心；在这种情况下，&& 和 || 运算符必须由有效的逻辑表达式包围。

英语中我们采用的简写方式在 C 语言中不适用；例如，下面的短语：

```
If the variable X is less than 10 and greater than 0...
```

在 C 语言中不能完全按此方式编写：

```
if (X < 10 && > 0) // WRONG !!
```

你必须生成格式正确的逻辑表达式，该表达式不允许两个运算符并排出现（如上述错误语句中的两个 && 运算符）；相反，上述逻辑在 C 语言中必须表示为：

```
if (X < 10 && X > 0)
```




compifEx1.cpp

```cpp
// Compound if Example 1

#include <iostream>

int main() {
    int num;

    cout << "Compound if Example 1" << endl << endl;
    cout << "Enter a number: ";
    cin >> num;

    if (num >= 0 && num <= 100)
        cout << "Number is in the range 0-100." << endl;
    else
        cout << "Number is NOT in the range of 0-100." << endl;

    if (num == 5 || num == 120)
        cout << "Number is either 5 or 120." << endl;
    else
        cout << "Number is NOT 5 or 120." << endl;

    return 0;
}
```

```
// Compound if Example 2

#include <iostream>

int main() {
	char letter;

	cout << "Compound if Example 2" << endl << endl;

	cout << "Enter a letter: ";
	cin >> letter;

	if (letter == 'A' || letter == 'E' || letter == 'I' ||
		letter == 'O' || letter == 'U')
		cout << "The letter is a vowel." << endl;
	else
		cout << "The letter is a consonant." << endl;

	return 0;
}
```

在上面的第二个程序示例中，我们假设用户总是输入字母表中的一个字母。如果用户没有输入字母，程序会错误地显示“辅音”消息。要专门测试每个辅音，最好的情况也是繁琐的。还有其他方法可以处理这个问题吗？

一种简单的方法是首先确定用户输入的字符是否为字母。幸运的是，已经存在一个专门用于该测试的函数。库函数 isalpha() 可用于测试字符是否为字母（字母表字符）：

```
if (isalpha(letter))
```

另外，之前的程序没有考虑用户输入小写字母的情况——它只关心大写字母。我们也可以测试小写元音，但同样会不必要地使测试复杂化。

另一个库函数 toupper() 可用于自动将任何小写字符转换为其大写等效字符：

```
letter = toupper(letter);
```

这两个库函数都定义在 cctype 库中，因此你应该在程序开头包含适当的 #include 语句：

```
#include <cctype>
```

compifEx3.cpp

```cpp
// Compound if Example 3
#include <iostream>
#include <cctype>
int main() {
  char letter;
  cout << "Compound if Example 3" << endl << endl;
  cout << "Enter a letter: ";
  cin >> letter;
  if (isalpha(letter)) {
    letter = toupper(letter);
    if (letter == 'A' || letter == 'E' || letter == 'I' ||
        letter == 'O' || letter == 'U')
      cout << "The letter is a vowel." << endl;
    else
      cout << "The letter is a consonant." << endl;
  }
  else
    cout << "You did not enter a letter." << endl;
  return 0;
}
```

### C 表达式和赋值

所有 C 表达式都有值：

```
num + 5
```

```
x + y - z
```

它们的值是所执行计算的结果。

所有 C 赋值语句也有值：即赋值运算符左侧变量的值。

```
x = y;
```

```
x = a + b - c;
```

这些赋值表达式的值是赋值操作完成后变量 `x` 的值。

因此，我们可以将 C 赋值语句用作比较操作值的一部分。下面是一个示例：

```
if ((total = sum + 1) < 5)
    cout << total << endl;
```

这些语句的语义（含义）是：首先将变量 `sum` 加 1 的值赋给 `total`；然后如果 `total` 小于 5，显示 `total` 的值。

这种简化方法的优点是从程序中消除一条额外的指令：

```
total = sum + 1;
if (total < 5)
    cout << total << endl;
```

如果你利用赋值运算符的这一特性，请小心。我们在笔记的前一部分中指出，常见的错误是不小心将赋值运算符 (=) 用于本意是使用相等比较运算符 (==) 的情况，如下面的示例：

```
if (x = 1)
cout << "Will always happen!" << endl;
```

如果在编写相等比较时始终采用一种简单的技巧，可以避免此错误：

- 将变量与常量值进行比较时，始终先写常量值。

```
if (1 = x)
cout << "Syntax error!!" << endl;
```

此版本的比较会导致编译器产生语法错误，而之前的版本不会导致语法错误，但在程序运行时会产生逻辑错误。

## 第 4 节 - 其他 C 运算符

### 递增和递减变量

我们已经学习了 C 的基本数学运算符：

- +
- -
- *
- /
- %

虽然这些运算符适合执行常见的数学表达式，但在编程中，经常会出现仅对某个值加 1 或减 1 的情况。

由于这是一种常见情况，C 增加了一对额外的运算符，专门用于将值递增（“加 1”）或递减（“减 1”）1。

- ++ 将操作数递增 1
- -- 将操作数递减 1

```
// conventional method of adding 1 to
// the variable b
n = n + 1;

n++; // using post-increment ++ operator
++n; // using pre-increment ++ operator

longvariablename = longvariablename + 1;

// see how this new operator simplifies this
// type of operation
longvariablename++;
```

当你仅对某个值递增或递减 1 时，可以自由使用后置或前置格式；在这种语句形式中，后置和前置格式具有相同的含义。当它们与其他运算符一起使用时，含义会发生变化。

### 递增和递减运算符 ++ --

当表达式中还出现其他运算时，如果运算符 (++ 或 --) 放在操作数之前（前置）或之后（后置），其含义会有所不同。

当运算符 ++ 和 -- 出现在变量之前时，递增/递减操作会在语句中的所有其他操作之前发生。这称为前置递增或前置递减。

```
n = 5;
x = ++n; // both x and n will equal 6

n = 10;
x = --n; // both x and n will equal 9
```

当运算符 ++ 和 -- 出现在变量之后时，递增/递减操作会在语句中的所有其他操作之后发生。这称为后置递增或后置递减。

```
n = 5;
x = n++; // x will equal 5; n will equal 6

n = 10;
x = n--; // x will equal 10; n will equal 9
```

递增/递减运算符 (++ 和 --) 仅适用于单个变量参数。不允许使用这些运算符对表达式进行递增/递减，例如：

```
(i+j)++; // illegal!
```

递增/递减运算符可以与我们学过的其他运算符一起使用，以大幅简化某些算术操作。以下是一些示例：

```
same as:
x = x + 1;
n = x + y;
y = y - 1;
```

```
x = 5;
y = 7;
n = ++x + y--;
cout << x << " " << y << " " << n << endl;
```

```
6 6 13
```

```
b = 2;
c = 8;
a = b++ * --c;
cout << a << " " << b << " " << c;
```

```
14 3 7
```

```
b = 1;
c = 3;
d = 2;
a = ++b - ++c + --d;
cout << a << " " << b << " " << c << " "
     << d << endl;
```

```
-1 2 4 1
```

### 其他赋值运算符

如我们所见，除了五个基本数学运算符 ( + - * / % ) 之外，C 还支持专门的递增和递减 ( ++ -- ) 运算符，用于执行对变量值加 1 或减 1 这一非常具体的数学操作。

有时你希望以非 1 的方式修改变量的值，例如给变量加 5、减 3 或将变量乘以 10。如果需要，可以使用标准赋值运算符来实现此目的；例如：

```
total = total + 5;
counter = counter - 3;
percentage = percentage * 10;
```

但这要求你在语句中两次指定变量名，这需要更多的输入，并可能导致拼写错误和语法错误。

C 提供了几个专门的运算符来简化此类赋值语句。这些运算符的一般语法如下：

```
Original assignment syntax:

variable = variable op (expression);

Using the new operator, the syntax becomes:

variable op= expression;
```

使用此格式的五个特殊运算符是

- +=
- -=
- *=
- /=
- %=





使用这些运算符的赋值语句示例如下：

```
i = i + 2;
i += 2;
```

```
a = a + b - c;
a += b - c;
```

```
longvariablename = longvariablename * 5;
longvariablename *= 5;
```

在将这些运算符用于更复杂的表达式时，要非常小心它们的使用方式。运算符右侧的_expression_必须用括号括起来；在处理减法、乘法和除法等运算符时，这一点至关重要。你应该意识到，有些赋值语句组合无法使用这些新运算符进行简化。

```
x = x * (y + 1); // watch out!
x *= y + 1; // correct
```

```
x = x * y + 1; // cannot be converted
```

使用这些特殊的赋值运算符尝试以下练习：

鉴于以下变量声明和赋值，每个变量中将存储什么值？

```
int x=5, y=8, z=2;
```

```
x += 2;
x *= 5;
y -= 6;
z /= 2;
x %= 2;
```

```
x += z + 3;
x -= 5 - y;
z *= x + y;
y /= y - x;
x %= y / 2;
x += x + y + z;
```

以下常规赋值语句如何使用新的赋值运算符重写？（注意有些可能无法转换。）

```
x = x + 3;
a = a - b;
y = a + b * c;
x = x * (y + 5);
b = b / 5 + 2;
c = d + 2 + c;
x = x % 6;
```

## 第 5 节 - 循环

在我们的介绍性讨论中，我们了解到所有程序都可以由三种特定的编程语言结构构建。

### 编程语言结构：

### 简单序列

### 条件（if/else）

### 重复/循环
(while, do, for)

循环使我们能够通过以下方式重复一系列指令：

- 预定义的次数
- 基于用户提供的信息确定的次数
- 基于计算结果的次数

> 将使用的具有相同含义的常见术语
> （指执行指示次数的操作）。
> >
> loop（循环） repeat（重复） repetition（重复）
> iterate（迭代） iteration（迭代）

### while 循环命令

我们将学习的C语言中第一个循环命令是while循环：

### while 循环语法：

```
while (expression) statement;
```

### while 循环语义：

只要表达式 != 0（真），语句就会继续执行。

语句将执行0次或多次。

如果循环内有多条语句，请使用块 { } 将语句括起来。

简单的while循环示例：

```
loopvar = 1;
while (loopvar < 20) loopvar++;
```

```
count = 1;
while (count < 10) {
  cout << count << endl;
  count++;
}
```

```
count = 1;
while (count <= 10)
  cout << count++ << endl;
```

```
cout << "Enter a number from 1 to 10: ";
cin >> num;
while (num < 1 || num > 10) {
  cout << "Out of range. Try again: ";
  cin >> num;
}
```

### whileLoopEx1.cpp

```
// while Loop Example 1

#include <iostream>

int main() {
    int counter, num, numValues;
    cout << "Loop Examples 1" << endl << endl;
    counter = 1;
    while (counter <= 10)
        cout << counter++ << endl;
    return 0;
}
```

### whileLoopEx2.cpp

```
// while Loop Example 2

#include <iostream>

int main() {
    int counter, num, numValues;
    cout << "Loop Examples 2" << endl << endl;
    counter = 0;
    while (counter < 10)
        cout << ++counter << endl;
    return 0;
}
```

我们还可以使用循环从用户那里获取一系列值。循环将极大地简化此过程，因为您不需要为每个值单独提示用户并获取它们。这种重复操作都可以在循环内处理，因此代码只需编写一次。

### whileLoopEx4.cpp

```cpp
// while Loop Example 4

#include <iostream>

int main() {
    int numEntered, // used to store each value
        numValues; // entered by the user
    // counter to count the current
    // number of values entered
    // by the user

    cout << "while Loop Example 4" << endl << endl;

    cout << "Please enter 5 values:" << endl << endl;

    // initiate counter to keep track of how many times
    // we've executed the loop
    numValues = 0;

    // start the loop...
    while (numValues < 5) {
        numValues++; // keep track of the values entered

        // prompt user for each value and include which
        // number it is in the prompt
        cout << "Enter value " << numValues << ": ";
        cin >> numEntered;

        cout << "Last value was: " << numEntered << endl;
    }

    return 0;
}
```

```cpp
// while Loop Example 5

// Prompt the user to specify how many double values they
// would like to enter, then get that number of values
// and add them together to form their sum.

#include <iostream>

int main() {
    int numValuesEnteredSoFar=0;
    int numValuesToEnter;
    double numEntered, sum;

    cout << "while Loop Example 5" << endl << endl;

    cout << "How many numbers would you like to enter? ";
    cin >> numValuesToEnter;

    sum = 0.0; // initializing accumulated sum

    // start the loop...
    while (numValuesEnteredSoFar < numValuesToEnter) {
        numValuesEnteredSoFar++; // keep track of the values entered

        // prompt user for each value and include which
        // number it is in the prompt
        cout << "Enter value " << numValuesEnteredSoFar << ": ";
        cin >> numEntered;

        sum = sum + numEntered;
    }

    cout << "The sum of the values entered was "
         << sum << endl;

    return 0;
}
```

最后这两个程序示例演示了开发一种非常常见且有用的循环形式（即计数循环）过程中的几个关键要素。计数循环实际上是遍历一系列值，这些值通常在程序本身中指定或由用户指定。

因此，计数循环用于重复一系列操作指定的次数。在此过程中，我们可以与用户交互，例如这些示例接受来自用户的值并对它们执行某些操作（例如将它们相加）。

在理解这种计数循环时，一个关键的编程技巧是为用户输入的每个值重复使用同一个变量。因为while循环将管理获取正确数量值的过程，我们只需要一个变量来存储用户的数据值，而不必为每个值定义和引用单独的变量。

如果我们想从用户那里获取大量值，定义单独的变量可能会很快变得乏味。使用循环且只使用一个变量，我们可以用很少的额外编码工作从用户那里获取大量值。

### 可以尝试作为单独练习的示例程序可能的修改：

- 编写一个while循环，显示-5到5的值，每次递增1。
- 编写一个while循环，显示10到30的值，每次递增2。
- 编写一个while循环，显示5到-50的值，每次递减1。
- 编写一个while循环，显示30到10的值，每次递减2。
- 编写一个while循环，显示-5到4的值，每次递增3。
- 编写一个while循环，显示10到30的值，每次递增5。
- 编写一个while循环，显示浮点值1.0到2.0，每次循环递增0.1。
- 提示用户并接受他想要显示的星号（*）数量，然后使用循环显示该数量的星号。
- 编写一个while循环，从10倒计时到0，然后显示消息"Liftoff!"。
- 编写一个while循环，提示用户输入五个浮点值。输入数字后，显示它们的和与平均值（请记住，求和可以在循环内进行）。

## 无限循环

创建循环时常见的一种可能产生灾难性后果的副产品是无限循环——基本上是一个永远不会终止的循环。在大多数情况下，无限循环是由程序算法中的错误引起的。

无限循环最常见于计数循环，因为计数器在每次循环迭代中没有被正确更改。例如：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
}
```

在这个简短的示例中，循环结构本身设置正确，但程序员忘记包含递增循环计数器count到下一个值的命令。这个简单疏忽的结果是输出页面上基本上永远显示一系列的1。它应该这样写：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
    count++;
}
```

可以包含计数器更改命令，但可能编码错误：

```
int count;
// loop to display 1 through 10 down the page
count = 1;
while (count <= 10) {
    cout << count << endl;
    count--;
}
```



在这个示例中，我们将得到一系列类似的值：

```
1
0
-1
-2
-3
-4
```

如此无限下去。这是因为while循环的条件（count <= 20）始终为真，因为count在每次循环中都会变小。

循环条件测试中也可能存在错误，例如：

```
int count;
// display odd numbers from 1 - 19
count = 1;
while (count != 20) {
    cout << count << endl;
    count = count + 2;
}
```

在这个无限循环示例中，计数器变量count永远不会正好等于20——它会是17，然后是19，然后是21，依此类推，永远不等于20。基于count的变化值，这个测试始终为真。

由此可见，无限循环可能以多种方式发生，在一般编程中很少有用；因此应避免。始终要注意管理循环的组件，并确保它们不会创建导致循环永远执行的情况。

### do-while 命令

我们将学习的第二个C循环命令是do-while。它与刚才学习的while循环目的相似，但更专业。do-while主要设计用于处理与用户的交互。

### do-while 命令语法：

do statement while (expression);

### do-while 命令语义：

"statement"会继续执行，只要表达式 != 0（真）。

statement至少会执行一次。如果循环内有多个语句，请使用块{ }来括起来这些语句。

do-while循环命令最适合处理与用户的交互（向用户提问并期望特定类型的响应），因为do-while保证至少执行一次，而且每当程序需要与用户交互时，你都希望至少向用户提问一次。do-while循环命令示例：

```
// Simple counting loop using do-while
count = 1;
do {
cout << count << endl;
count++;
} while (count <= 10);
```

```
// Asking the user to enter a value within a
// specified range of values (1 to 10)
do {
cout << "Enter a number from 1 to 10: ";
cin >> num;
if (num < 1 || num > 10)
cout << "Number is not in proper range!"
<< endl;
} while (num < 1 || num > 10);

cout << "You entered " << num << endl;
```

### do-while 循环代码示例

dowhileEx1.cpp

```
// do-while Loop Example 1

#include <iostream>

int main () {
    int counter;

    cout << "do-while Loop Example 1"
         << endl << endl;

    counter = 1;
    do {
        cout << counter << endl;
        counter++;
    } while (counter <= 10);

    return 0;
}
```

第二个示例展示了要求用户在特定范围内输入值的经典方法。请密切关注所使用的测试，因为它需要复合比较来正确测试所需的值范围。还要注意，显示“超出范围”消息的测试和继续循环的测试是完全相同的。

doWhileEx2.cpp

```
// do-while Loop Example 2

#include <iostream>

int main() {
    int num;

    cout << "do-while Loop Example 2"
         << endl << endl;

    // asking the user to enter a value within a
    // specified range of values (1 to 10)
    do {
        cout << "Enter a number from 1 to 10: ";
        cin >> num;

        if (num < 1 || num > 10)
            cout << "Number is not in proper range!"
                 << endl;
    } while (num < 1 || num > 10);

    cout << endl << "You entered " << num << endl;

    return 0;
}
```

```
// do-while Loop Example 3
#include <iostream>
int main ( ) {
    int counter;
    double numEntered, sum;
    cout << "do-while Loop Example 3"
         << endl << endl;
    // asking the user to enter up to 10 values
    // or -1 to end the loop prematurely; find
    // the values' sum and average
    sum = 0.0;
    counter = 0;
    do {
        counter++;
        cout << "Enter a value: ";
        cin >> numEntered;
        sum = sum + numEntered;
    } while ( counter < 10 && numEntered != -1.0 );
    cout << "The sum is " << sum
         << " and the average is "
         << sum / counter << endl;
    return 0;
}
```

在下一个do-while循环示例中，我们要求用户输入三个特定字符值中的一个。每个值都需要单独测试，这使得测试变得复杂。

循环的第一个版本使用了与前一个示例相同的技术，即我们测试用户输入的值，以查看是否需要显示错误消息，并测试该值以查看是否可以终止循环。这要求复杂的复合比较需要写两次。因此，这可能导致输入错误和语法问题，特别是如果我们需要测试更多数量的值（例如元音）时。

循环的第二个版本使用了一种不同的技术，使得你只需要指定一次复杂的比较。它利用一种称为标志的技术——一个单独的变量，根据是否输入了正确的值而设置为1或0。

这个标志变量（在本程序中名为legal）最初设置为0，假设用户不会输入终止循环的正确值；如你所见，这就是循环中while测试所测试的内容。如果用户输入了正确的值之一，if语句中的else将被执行，这将把标志变量设置为1，从而在下一次测试时终止循环。

dowhileEx4.cpp

```
// do-while Loop Example 4

#include <iostream>

int main () {
   char resp;
   int legal;

   cout << "do-while Loop Example 4"
        << endl << endl;

   // Get A, B, or C from the user
   do {
      cout << "Please enter either A, B or C: ";
      cin >> resp;
      if (resp != 'A' || resp != 'B' || resp != 'C')
         cout << "Invalid response, try again."
              << endl;
   } while (resp != 'A' || resp != 'B' || resp != 'C');

   cout << "Your valid entry was " << resp <<
        endl << endl;
}
```

```
// Get A, B, or C from the user using a
// different programming technique
// legal = 0; // assume response will be illegal
do {
   cout << "Please enter either A, B or C: ";
   cin >> resp;
   if (resp != 'A' && resp != 'B' && resp != 'C')
       cout << "Invalid response, try again."
           << endl;
   else legal = 1;
} while (legal == 0);
cout << "Your valid entry was " << resp <<
    endl << endl;
return 0;
}
```

在以下示例程序中，我们要求用户输入3到6范围内的整数值。程序使用标准do-while循环来完成此交互。

用户输入该范围内的值后，将使用while循环从用户那里获取指定数量的double值。在此过程中，它会跟踪用户输入的最大值。

由于这是通过循环完成的，可以使用简单的算法来确定最大值。该算法基本上说：

- 假设最大值是输入的第一个值。可以通过检查循环计数器变量是否等于1来实现，这只会在第一次循环时发生。
- 如果输入的值不是第一个，则将该值与先前确定的最大值进行比较，如果新值更大，则用用户输入的新值替换最大变量中的值。

同样的方法也可以用来跟踪输入的最小值。

```
// do-while and while Loop Example 5
// Get 3-6 values from the user, and remember
// the largest of those values

#include <iostream>

int main () {
    int counter, numValues;
    double numEntered, largest;

    cout << "do-while & while Loop Example 5"
         << endl << endl;

    // get from the user a number in the range
    // of 3 to 6
    do {
        cout << "Enter value in range of 3 to 6: ";
        cin >> numValues;

        if (numValues < 3 || numValues > 6)
            cout << "Value out of range. Try again."
                 << endl;
    } while (numValues < 3 || numValues > 6);
    cout << endl;

    // get that number of values from the user,
    // remember the value of the largest of
    // the values entered
    counter = 1;
    while (counter <= numValues) {
        cout << "Enter value " << counter << ": ";
        cin >> numEntered;

        // assume the largest is the first value;
        if (counter == 1) largest = numEntered;
        // if not first value entered, compare largest
        // to the currently-entered user value
        else if (numEntered > largest)
            largest = numEntered;

        counter++;
    }

    cout << endl << "The largest value entered was "
         << largest << endl;
}
```





```
return 0;
}
```

### 您可以尝试对本示例程序进行的可能修改（作为独立练习）：

- 编写一个 do-while 循环，它将显示 -5 到 5 的值，每次递增 1。
- 编写一个 do-while 循环，它将显示 10 到 50 的值，每次递增 2。
- 编写一个 do-while 循环，它将显示 5 到 -5 的值，每次递减 1。
- 编写一个 do-while 循环，它将显示 30 到 10 的值，每次递减 2。
- 编写一个 do-while 循环，它将显示 -5 到 4 的值，每次递增 3。
- 编写一个 do-while 循环，它将显示 10 到 30 的值，每次递增 5。
- 编写一个 do-while 循环，它将显示浮点值 1.0 到 2.0，每次循环递增 0.1。
- 提示用户并接受用户想要显示的星号（“*”）数量，然后使用 do-while 循环显示该数量的星号。
- 编写一个 do-while 循环，它将从 10 倒计时到 0，然后显示消息 "Liftoff!"。
- 编写一个 do-while 循环，它将提示用户输入 5 个浮点值。输入数字后，显示它们的和与平均值（请记住，求和可以在循环内进行）。
- 编写一个 do-while 循环，它提示并接受用户输入一个大写字母；如果用户没有输入大写字母，则显示错误消息并再次提示用户。
- 编写一个 do-while 循环，它提示并接受用户输入一个小写字母；如果用户没有输入小写字母，则显示错误消息并再次提示用户。
- 编写一个 do-while 循环，它提示用户输入一个正整数；如果用户没有输入正整数，则显示错误消息并再次提示用户。

### 嵌套循环

当一个循环定义在另一个循环的主体内部时，这些循环被称为 *嵌套循环*。这创建了一种强大的编程机制，用于各种应用，尤其是在 *数学矩阵* 的操作中，我们将在讨论 *数组* 时更详细地探讨这一点。

当两个循环同时执行时，循环过程中涉及两个 *循环计数器*——*外层循环计数器* 和 *内层循环计数器*。在处理嵌套循环时，可以直观地看到几个重要特征：

- 两个计数器以不同的速度递增，内层计数器移动得比外层计数器快。
- 内层计数器会在外层计数器的每次单独迭代中完成其值的一个完整周期。
- 内层循环将执行的总次数将是外层循环迭代次数乘以内层循环迭代次数的数学乘积。

这个想法类似于老式模拟时钟上的时针和分针。分针完成一整圈旋转，而时针只旋转了其整个旋转的十二分之一。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_90_0.png)

在下面的代码示例中，嵌套循环演示了两个循环产生的输出模式：

```
int outer, inner;

outer = 0;
while (outer < 2) {
    inner = 0;
    while (inner < 3) {
        cout << outer << " " << inner
             << endl;
        inner++;
    }
    outer++;
}
```

| 外层 | 内层 |
|------|------|
| 0 | 0 |
| 0 | 1 |
| 0 | 2 |
| 1 | 0 |
| 1 | 1 |
| 1 | 2 |

nestedLoopEx1.cpp

```
// Nested Loop Example 1
#include <iostream>
int main() {
    int outer, inner;

    outer = 5;
    while (outer <= 10) {
        inner = 3;
        while (inner >= 1) {
            cout << inner << " " << outer << " ";
            cout << inner + outer << endl;
            inner--;
        }
        outer++;
    }

    return 0;
}
```

此示例演示了如何使用表示小时和分钟的计数器，通过嵌套循环模拟时钟的工作原理。此示例还利用了一种简单的编程技巧，为小于 10 的值添加前导 0。（请注意，正如您所料，此程序将产生大量输出。）

nestedLoopEx2.cpp

```
// Nested Loop Example 2
#include <iostream>
int main() {
  int hour, minute;
  hour = 0;
  while (hour < 12) {
    minute = 0;
    while (minute < 60) {
      if (hour < 10) cout << "0";
      cout << hour << ":";
      if (minute < 10) cout << "0";
      cout << minute << endl;
      minute++;
    }
    hour++;
  }
  return 0;
}
```

### for 循环命令

循环最常见的形式是计数循环，正如我们在之前的笔记中讨论过的。计数循环通常有四个关键组件：

- 1. 循环计数器变量的初始化
- 2. 测试循环计数器变量以确定循环是否应继续处理
- 3. 在循环内部执行的工作
- 4. 更改循环计数器以进入循环的下一次迭代

我们可以在已经学习过的 while 和 do-while 循环中看到这种计数循环结构：

```
int loopCounter;
```

```
// while 循环版本的计数循环：
```

```
loopCounter = 1; // (1) 初始化循环计数器
while (loopCounter <= 10) { // (2) 测试循环计数器
cout << loopCounter << endl; // (3) 要执行的工作
loopCounter++; // (4) 更改计数器
}
```

```
// do-while 循环版本的计数循环：
```

```
loopCounter = 1; // (1) 初始化循环计数器
do {
cout << loopCounter << endl; // (3) 要执行的工作
loopCounter++; // (4) 更改计数器
} while (loopCounter <= 10); // (2) 测试循环计数器
```

因为大多数计数循环由这四个组件组成，所以设计了一种专门的循环结构来简化编写此类循环——`for`。它具有以下语法和语义：

### for 循环语法：

```
for (initialize; test; change)
statement;
```

如果循环内有多条语句，请使用块 { } 将语句括起来。

### for 循环语义：

执行循环的语义与以下 while 循环相同：

```
initialize;
while (test) {
    statement;
    change;
}
```

### for 循环代码示例：

```
for (count=1; count <= 10; count++)
    cout << count << endl;
```

```
sum = 0;
for (num=1; num <= 10; num++) {
    sum += num;
    cout << sum << " " << num << endl;
}
```

### for 循环代码示例

forLoopEx1.cpp

```
// for Loop Example 1
#include <iostream>
int main() {
   int count;
   cout << "for Loop Example 1 " << endl << endl;
   for (count=1; count <= 10; count++)
      cout << count << endl;
   return 0;
}
```

for 循环同样适用于浮点值。

forLoopEx2.cpp

```
// for Loop Example 2
#include <iostream>
int main() {
   double count;
   cout << "for Loop Example 2 " << endl << endl;
   for (count=20.2; count <= 31.4; count += 0.2)
      cout << count << endl;
   return 0;
}
```

由于舍入误差可能带来潜在问题，应谨慎将浮点值用作循环的基础。应始终避免基于相等的比较，例如 count == 31.4。

控制 `for` 的各种值不必是常量；它们可以由用户控制：

forLoopEx3.cpp

```
// for Loop Example 3

#include <iostream>

int main() {
  int counter, startvalue, endvalue;

  cout << "for Loop Example 3" << endl << endl;

  cout << "Enter Starting value: ";
  cin >> startvalue;

  cout << "Enter Ending value: ";
  cin >> endvalue;

  for (counter=startvalue; counter <= endvalue; counter++)
    cout << counter << endl;

  return 0;
}
```

此示例是对之前循环示例的重访，该示例从用户处接收一系列值并确定用户输入的最大值。此版本为输入的每个值包含单独的消息，指示其相对于当前最大值的大小。

forLoopEx4.cpp

```
// for Loop Example 4
#include <iostream>

int main() {
  int counter, largest, num;

  cout << "for Loop Example 4" << endl << endl;

  for (counter=1; counter <= 8; counter++) {
    cout << "Enter a number: ";
    cin >> num;

    if (counter == 1) {
      cout << "First value; largest by default." << endl;
      largest = num;
    }
    else if (num == largest)
      cout << "Your number is the same as the largest." << endl;
    else if (num > largest) {
      cout << "Your number is the new largest!" << endl;
      largest = num;
    }
    else
      cout << "Your number is smaller than the largest." << endl;
  }

  cout << endl << "The largest number you entered was "
    << largest << endl;

  return 0;
}
```



### forLoopEx5.cpp

```cpp
// for loop Example 5 - nested loops

#include <iostream>

int main () {
  int outer, inner;

  for (outer=5; outer <= 10; outer++) {
    for (inner=3; inner >= 1; inner--) {
      cout << inner << " " << outer << " "
           << inner + outer << endl;
    }
  }

  return 0;
}
```

嵌套循环的另一个用途是构建信息表，例如加法表。下面是使用一对嵌套 `for` 循环的经典加法表版本。请注意，在处理内层循环后单独写入一个 `endl`——这正是输出看起来像普通行/列表格的原因。还使用了一种编程技术来帮助使所有列均匀对齐。

### forLoopEx6.cpp

```cpp
// for loop Example 6 - Addition Table

#include <iostream>

int main () {
  int rows, cols, sum;

  for (rows=0; rows < 10; rows++) {
    for (cols=0; cols < 10; cols++) {
      sum = rows + cols;
      if (sum < 10) cout << " ";
      cout << sum << " ";
    }
    cout << endl;
  }

  return 0;
}
```

本示例使用嵌套 `for` 循环绘制余弦曲线的简单图形。嵌套循环用于将标记移动足够多的空格，以帮助我们可视化数值的图形。请注意，添加了 `<cmath>` 库以访问 cos（余弦）数学函数。

### forLoopEx7.cpp

```cpp
// for loop Example 7 - Simple Cosine Graph

#include <iostream>
#include <cmath>

int main ()
{
    double range, value;
    int offset, sp;

    for (range=0.0; range <= 20.0; range += 0.5) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as number of blanks to display
        offset = (value + 1.0) * 15.0;

        // display the indicated number of blanks
        for (sp=0; sp < offset; sp++)
            cout << " ";

        // display the marker for the graph
        cout << "*" << endl;
    }

    return 0;
}
```

如前一示例所述，将浮点值用作循环计数器可能会导致问题，因为在执行重复操作时会出现浮点舍入误差。本示例是上一程序的重写，这次使用整数计数器作为循环计数器。

### forLoopEx8.cpp

```cpp
// for loop Example 8 - Simple Cosine Graph (Rewrite)
#include <iostream>
#include <cmath>

int main () {
    double range, value;
    int count, offset, sp;

    range = 0.0;
    for (count = 1; count <= 40; count++) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as number of blanks to display
        offset = (value + 1.0) * 15.0;

        // display the indicated number of blanks
        for (sp=0; sp < offset; sp++)
            cout << " ";

        // display the marker for the graph
        cout << "*" << endl;

        range += 0.5;
    }

    return 0;
}
```

本示例是前面笔记中小时:分钟时钟显示嵌套循环示例的重写。这次使用了 `for` 的简化语法。

### forLoopEx9.cpp

```cpp
// for loop Example 9 - hour:minute clock display

#include <iostream>

int main () {
    int hour, minute;
    for (hour=0; hour < 12; hour++)
        for (minute=0; minute < 60; minute++) {
            if (hour < 10) cout << "0";
            cout << hour << ":";
            if (minute < 10) cout << "0";
            cout << minute << endl;
        }
    return 0;
}
```

### 可以尝试作为独立练习的本示例程序的可能修改：

- 编写一个 `for` 循环，显示从 -5 到 5 的值，每次递增 1。
- 编写一个 `for` 循环，显示从 10 到 30 的值，每次递增 2。
- 编写一个 `for` 循环，显示从 5 到 -5 的值，每次递减 1。
- 编写一个 `for` 循环，显示从 30 到 10 的值，每次递减 2。
- 编写一个 `for` 循环，显示从 -5 到 4 的值，每次递增 3。
- 编写一个 `for` 循环，显示从 10 到 30 的值，每次递增 5。
- 编写一个 `for` 循环，显示浮点值 1.0 到 2.0，每次循环递增 0.1。
- 提示用户并接受他想要显示的星号（*）数量，然后使用 `for` 循环显示该数量的星号。
- 编写一个 `for` 循环，从 10 开始倒数到 0，然后显示消息 "发射！"。
- 编写一个 `for` 循环，提示用户输入五个浮点值。输入数字后，显示它们的和与平均值（请记住，求和可以在循环内进行）。
- 重写上面的加法表示例，添加图例行和列，以便清楚每一行和每一列代表什么。
- 重写上面的加法表示例，使其显示乘法表而不是加法表。
- 重写上面的余弦图示例，使其改为显示正弦图。
- 重写上面的余弦图示例，先提示用户输入用于图形显示的初始值、最终值和增量值。
- 重写示例，使其使用三个循环来正确显示十二小时制的 `hour:minute:second` 显示。
- 编写一个程序，提示用户输入 0 到 5 之间的小时和 0 到 59 之间的分钟（使用 `do-while` 循环验证用户输入），然后使用嵌套 `for` 循环从该时间开始，每分钟倒计时一次，直到小时和分钟都为 0。

## 第 6 节 - 字符串

### C 字符串简介

字符串是一系列字符的组合，用于表示名称或任何其他需要多个字符才能定义的值。

大多数人并不天生理解字符串数据的处理过程，就像理解数学数值运算一样。

我们从小学就学习如何执行常见的数学运算，例如加法、减法、乘法和除法。

即使是不太常见的运算（例如对数和三角函数）也经常被学习和理解。然而，大多数人并不完全理解处理字符串（例如基于文本的数据）的过程。我们直观地理解（例如在一段文本中挑出单词），但不会去思考大脑用来完成此任务的实际过程。

就像处理数字一样，我们对字符串（文本）数据也有常见的操作。以下是常见操作列表：

- 确定字符串的长度（字符串中当前存储的字符数）。
- 查看字符串中单个字符的值。
- 查看字符串内的一系列字符（通常称为 *子字符串*）。
- 将两个或多个字符串组合成一个新字符串（*串联*）。
- 确定某个字符序列是否存在于字符串中
- 比较两个字符串的长度，看一个是比另一个短、长还是相同。
- 比较两个字符串的值，看一个在 *词汇顺序*（字母顺序）上是比另一个小、大还是相同（字符 *排序*）。

我们还定义了某些字符分类，例如：

- 大写字母（'A' 到 'Z'）
- 小写字母（'a' 到 'z'）
- 标点字符（'.', ',', ':', ';', '!', '-', '?', "'", '"', '~'）
- 空白字符（' ' 空格, `'\t'` 制表符, `'\n'` 换行符）

### 字符串术语回顾

**字符** 一个字符，在 C 中使用类型 `char` 表示，常量表示法使用单引号，例如，'A'。

**字符串** 一系列字符，例如某人的姓名或一个单词，在 C 中使用类型 `string` 表示，常量表示法使用双引号，例如，"C Programming"。

**串联** (con-cat-e-na-tion) 将两个或多个字符串相邻放置，以形成一个由两者内容组成的新字符串。以这种方式组合两个字符串通常称为 *串联* 字符串。

**连续** 具有共同边界或边缘；接触；相邻；并排。当两个字符串已被 *串联* 时，它们被认为是 *连续* 的。C 中字符串的字符元素在内存中是 *连续存储* 的；也就是说，它们存储在连续的内存位置中。

**词汇顺序** 字符串通常排序的顺序。术语 *词汇* 源自 *lexicon*，意为字典。词汇顺序与单词在字典中出现的顺序相同：首先是以 A 开头的单词，然后是 B，等等。





### ASCII 字符集

计算机所使用的字符集的预定义数字映射。因为计算机内部的一切都以数字存储，即使是我们常用的字符也必须等同于数值。ASCII（“美国信息交换标准代码”的缩写）是大多数计算机制造商用于在其硬件中表示字符的通用代码。以下是可打印（ASCII 字符集的可视部分）的显示（十进制值在左，字符值在右）：

| 代码 | 字符 | 代码 | 字符 | 代码 | 字符 | 代码 | 字符 |
|---|---|---|---|---|---|---|---|
| 32 | 空格 | 56 | 8 | 80 | P | 104 | h |
| 33 | ! | 57 | 9 | 81 | Q | 105 | i |
| 34 | " | 58 | : | 82 | R | 106 | j |
| 35 | # | 59 | ; | 83 | S | 107 | k |
| 36 | $ | 60 | < | 84 | T | 108 | l |
| 37 | % | 61 | = | 85 | U | 109 | m |
| 38 | & | 62 | > | 86 | V | 110 | n |
| 39 | ' | 63 | ? | 87 | W | 111 | o |
| 40 | ( | 64 | @ | 88 | X | 112 | p |
| 41 | ) | 65 | A | 89 | Y | 113 | q |
| 42 | * | 66 | B | 90 | Z | 114 | r |
| 43 | + | 67 | C | 91 | [ | 115 | s |
| 44 | , | 68 | D | 92 | &#92; | 116 | t |
| 45 | - | 69 | E | 93 | ] | 117 | u |
| 46 | . | 70 | F | 94 | ^ | 118 | v |
| 47 | / | 71 | G | 95 | _ | 119 | w |
| 48 | 0 | 72 | H | 96 | &#96; | 120 | x |
| 49 | 1 | 73 | I | 97 | a | 121 | y |
| 50 | 2 | 74 | J | 98 | b | 122 | z |
| 51 | 3 | 75 | K | 99 | c | 123 | { |
| 52 | 4 | 76 | L | 100 | d | 124 | &#124; |
| 53 | 5 | 77 | M | 101 | e | 125 | } |
| 54 | 6 | 78 | N | 102 | f | 126 | ~ |
| 55 | 7 | 79 | O | 103 | g | | |

### 字符串常量和字符串声明

字符串常量，如同数值常量，是永不改变其值的字符串。它们是一系列被双引号包围的字符。一些示例是

```
"This is a string constant."
"Donald Alan Retzlaff"
"C Programming"
"A"
```

字符串变量是在程序执行过程中可以改变其值的字符串。字符串变量的声明方式如下：

### 字符串变量声明语法：

```
string name;
string name = initvalue;
string name(initvalue) ;
```

第二种和第三种形式允许程序员在首次声明字符串时为其赋予初始值。这两种语法形式具有相同的含义。

以下是声明字符串变量的几个示例：

```
string Name;
string Address;
string State = "TX" ;
string SSN("123-45-6789") ;
```

### strvar.length()

返回 strvar 的当前长度。

```
string str = "This is a test";
// 01234567890123
//
int len;

len = str.length();
cout << "Length is " << len << endl; // 14
cout << str.length() << endl; // 14
```

stringLen.cpp

```
#include <iostream>

int main() {
  string str = "This is a test";
  // 01234567890123
  //
  int len;

  len = str.length();
  cout << "Length is " << len << endl; // 14
  cout << str.length() << endl; // 14

  return 0;
}
```

### strvar.substr(start,length)

返回 strvar 的指定部分（子字符串）。start 是从字符串开头开始的距离（从 0 开始计数）；例如，字符串中的第一个字符位于位置 0。length 是子字符串中应包含的字符数量。

```
string str = "This is a test.";
// 012345678901234
// 11111
string strResult;

strResult = str.substr(5,2);
cout << strResult << endl; // is
cout << str.substr(0,4) << endl; // This
cout << str.substr(10,5) << endl; // test.
cout << str.substr(str.length()-5,5) << endl; // test.
```

stringSubstr.cpp

```
#include <iostream>

int main() {
  string str = "This is a test.";
  // 012345678901234
  // 11111
  string strResult;

  strResult = str.substr(5,2);
  cout << strResult << endl; // is
  cout << str.substr(0,4) << endl; // This
  cout << str.substr(10,5) << endl; // test.
  cout << str.substr(str.length()-5,5)
  << endl; // test.

  return 0;
}
```

### str1 + str2

将 `str2` 连接（追加）到 `str1` 以形成结果字符串。连接运算符 + 可以在一个操作中多次使用。

```
string s1("Test"), s2("String");
string result;

result = s1 + " " + s2;
cout << result << endl; // Test String

result = result + " and more!";
cout << result << endl; // Test String and more!
```

stringConcat.cpp

```
#include <iostream>

int main() {
string s1("Test"), s2("String");
string result;

result = s1 + " " + s2;
cout << result << endl; // Test String

result = result + " and more!";
cout << result << endl; // Test String and more!

return 0;
}
```

关于 C 语言使用加号运算符进行连接存在一些争议，因为这可能会令人困惑：你是想将操作数相加，还是将它们连接起来？

这种运算符重载（使用同一运算符执行两种完全不同的操作）的做法仍然很常见，尽管在某些编程语言中被避免。它之所以有效，是因为 C 编译器会查看运算符两侧的两个操作数以确定该做什么：如果操作数是字符串，它就知道要将它们连接起来；如果操作数是数字，它就知道要将它们相加。

### strvar[location]

返回 strvar 中指定位置处的单个字符。（请记住，单个字符位置是从位置 0 开始计算的。）

```
string test = "Test string.";
//       012345678901
//
char first;

first = test[0];
cout << first << endl; // T
cout << test[5] << endl; // s
cout << test[test.length()-1] << endl; // .
```

stringLocation.cpp

```
#include <iostream>

int main() {
  string test = "Test string.";
  //       012345678901
  //
  char first;

  first = test[0];
  cout << first << endl; // T
  cout << test[5] << endl; // s
  cout << test[test.length()-1] << endl; // .

  return 0;
}
```

### strvar.find(strarg,index)

返回 strarg 在 strvar 中首次出现的位置，起始位置为 index；如果未找到，则返回 string::npos。

```
string str = "This is a test";
// 01234567890123
//          1111
int pos;

pos = str.find("is",0);
cout << pos << endl; // 2

pos = str.find(" is ",0);
cout << pos << endl; // 4

pos = str.find("is",4);
cout << pos << endl; // 5

// Should display: Could not find 'stuff'
if (str.find("stuff",0) == string::npos)
    cout << "Could not find 'stuff'" << endl;
else
    cout << "Found 'stuff'???" << endl;
```

```
#include <iostream>

int main() {
    string str = "This is a test";
    // 01234567890123
    //
    1111
    int pos;

    pos = str.find("is",0);
    cout << pos << endl; // 2

    pos = str.find(" is ",0);
    cout << pos << endl; // 4

    pos = str.find("is",4);
    cout << pos << endl; // 5

    // Should display: Could not find 'stuff'
    if (str.find("stuff",0) == string::npos)
        cout << "Could not find 'stuff'" << endl;
    else
        cout << "Found 'stuff'???" << endl;

    return 0;
}
```

```
#include <iostream>

int main() {
    string str = "This is a test of looking for stuff in a string.";
    // 0123456789012345678901234567890123456789012345678901234567
    //
    // 111111111122222222223333333333333333344444444444
    string lookfor;
    int pos, index=0;

    cout << "Enter string to look for: ";
    cin >> lookfor;
    while ((pos = str.find(lookfor, index)) != string::npos) {
        cout << " Found " << lookfor << " at " << pos << endl;
        index = pos + lookfor.length(); // move past this occurrence
    }

    return 0;
}
```

### strvar.insert(index, strarg)

在 strvar 的指定索引位置插入 strarg。该函数会更改 strvar 的值，你可以直接在 cout 命令中使用修改后的值。

```
string str = "This test";
// 012345678

str.insert(4, " is a");
cout << str << endl; // This is a test

str = "George Bush";
// 01234567890
// 1

cout << str.insert(7, "W. ") << endl; // George W. Bush
cout << str << endl; // George W. Bush
```

stringInsert.cpp

```
#include <iostream>
int main() {
    string str = "This test";
    // 012345678
    str.insert(4, " is a");
    cout << str << endl; // This is a test
    str = "George Bush";
    // 01234567890
    // 1
    cout << str.insert(7, "W. ") << endl; // George W. Bush
    cout << str << endl; // George W. Bush
    return 0;
}
```

### strvar.replace(index, length, strarg)

用 strarg 替换 strvar 的一部分，从 index 开始替换 length 个字符。该函数会更改 strvar 的值，你可以直接在 cout 命令中使用修改后的值。

```
string str = "This is a test.";
// 012345678901234
// 1111
str.replace(5,4,"small");
cout << str << endl; // This small test
cout << str.replace(5,6,"") << endl; // This test
cout << str << endl; // This test
```





### stringReplace.cpp

```cpp
#include <iostream>

int main() {
    string str = "This is a test.";
    // 012345678901234
    //
    // 11111

    str.replace(5,4,"small");
    cout << str << endl; // This small test

    cout << str.replace(5,6,"") << endl; // This test
    cout << str << endl; // This test

    return 0;
}
```

### stringEx1.cpp

```cpp
// String Function Example 1
#include <iostream>
int main() {
    string Name;
    string FirstName, LastName;
    int NameLength;
    cout << "String Function Example 1" << endl << endl;
    cout << "Enter your first name: ";
    cin >> FirstName;
    cout << "Enter your last name: ";
    cin >> LastName;
    Name = LastName + ", " + FirstName;
    cout << endl << "Your full name is: " << Name << endl;
    NameLength = Name.length();
    cout << "The length of your name is: " << NameLength
    << endl << endl;
    if (Name == "Smith, Emmitt")
        cout << "Hello, Emmitt!" << endl;
    else cout << "You must not be Emmitt Smith." << endl;
    return 0;
}
```

本示例演示了第二组字符串相关函数：substr()、连接、find()、insert() 和 replace()。

### stringEx2.cpp

```cpp
// String Function Example 2

#include <iostream>

int main() {
    string str("This is a test string.");
    // 0123456789012345678901
    //
    //         1         2

    string word1, word2, result;
    int pos;

    cout << "String Function Example 2" << endl << endl;

    word1 = str.substr(0,4);
    cout << word1 << endl; // This

    word2 = str.substr(15,6); // string
    cout << word2 << endl;

    result = word1 + " " + word2;
    cout << result << endl; // This string

    pos = str.find("is",0);
    cout << pos << endl; // 2

    pos = str.find("junk",0);
    if (pos != string::npos )
        cout << "Found junk at " << pos
        << "???" << endl;
    else
        cout << "Didn't find junk" << endl;

    str.insert(10,"stuff ");
    cout << str << endl;
    // This is a stuff test string.

    cout << str.replace(2,2,"at") << endl;
    // This at a stuff test string.

    cout << "The fifth character is "
    << str[5] << endl; // i

    return 0;
}
```

尝试使用这些特殊的赋值运算符进行练习：

给定以下变量声明和赋值，每个变量中将存储什么值？

```cpp
string s1,s2,s3,s4;
char ch;
int pos;

s1 = "This is a long string with text in it.";
// 01234567890123456789012345678901234567
s2 = "A completely different string.";
// 012345678901234567890123456789
s3 = "long";

ch = s2[0];
ch = s1[5];
ch = s3[s3.length() -1];

pos = s1.find("long",0);
pos = s2.find("er",0);
pos = s1.find("i",10);
pos = s1.find(s3,5);
pos = s1.find("long",20);

s1.insert(10,"very ");
s2.insert(1,"nother");

s1.replace(10, 4, "data");
s1.replace(21,16, "");
s2.replace(2,10,"new,");
```

### 字符串输入

当用户输入字符串时，有两种不同的处理方式。

第一种方法是使用标准 cin 命令，就像我们在这些笔记中一直使用的那样：

```cpp
string name;
cin >> name;
```

当使用 cin 命令获取字符串时，它会自动读取输入中下一组非空白字符，然后停止读取。

例如，如果在输入流中输入了以下内容：

This is input data

每次执行 cin 命令时，会按顺序逐个读取下划线标记的字符序列。对于上述数据，需要四个变量和最多四个 cin 命令才能全部读取。

要读取多个序列，需要多个 cin。

```cpp
string firstName, lastName;
cin >> firstName;
cin >> lastName;
cin >> firstName >> lastName;
```

cin 命令也可用作 while 循环的条件，这样您就可以轻松地为每个读取的非空白字符序列重复使用同一个字符串变量。

```cpp
string name;
while (cin >> name)
    cout << name << endl;
```

如果未指定用户输入，cin 将失败，这会导致上面的 while 循环失败，循环将停止。

凭借这种访问每个单独非空白字符序列（我们可以将其松散定义为“单词”）的能力，这为我们提供了执行一整套与处理用户输入的单词和单词组相关的可能程序所需的基础，包括（但不限于）：

- 统计输入的单词数量
- 统计各种单词分类（大写、已知名词、动词或其他词性）
- 确定不严格被视为单词的字符序列（例如数字）
- 识别标点符号，以便找到句子或引用等内容
- 对文本进行统计，例如确定最长和最短的单词，或平均单词长度
- 确定句子的长度，以便计算写作的复杂程度
- 查找感兴趣的特定关键字
- 等等

要将整行读取为单个字符串，使用 `getline()` 字符串相关函数：

### `getline()` 函数语法：

```cpp
getline(cin, stringvar)
```

### `getline()` 函数语义：

"读取下一行完整的输入，将其存储在 `stringvar` 参数中，并返回 `true`。如果没有更多行，则返回 `false`。"

还要注意，行末输入的回车键会作为换行字符（`'\n'`）包含在字符串末尾。

```cpp
string line;
```

```cpp
getline(cin, line);
```

类似于 `cin` 在 while 循环中失败的情况，`getline()` 函数也会以同样的方式失败：

```cpp
string line;
// read all the lines of input
while (getline(cin,line))
    cout << line << endl;
```

### 更多字符串程序示例

使用 cin 读取单个字符序列的示例。请注意，此程序使用一种常见的编程技术来验证字符串的可视内容；也就是说，输出行用定界字符（在此例中为单引号）包围字符串的显示：

`cout << "'" << word << "'" << endl;`

这有助于澄清字符串内容实际开始和结束的位置。当字符串包含无法直观看到的前导或尾随空格时，有时有必要这样做；定界符有助于识别可能存在前导或尾随空格。

### stringEx3.cpp

```cpp
// String Example 3 - Reading Words

#include <iostream>

int main() {
    string word;
    int wordCount = 0;

    cout << "String Example 3" << endl << endl;

    while (cin >> word) {
        wordCount++;
        cout << wordCount << ": '" << word << "'" << endl;
    }

    return 0;
}
```

### 使用 `getline()` 将整行读入字符串的示例。

### stringEx4.cpp

```cpp
// String Function Example 4 - Reading Lines

#include <iostream>

int main() {
    string line;
    int count;

    cout << "String Example 4" << endl << endl;
    cout << "Enter a single line of text:" << endl;
    getline(cin,line);
    cout << "The line you entered was:" << endl
         << line << endl << endl;

    cout << "Now enter a series of lines:" << endl;
    count=1;
    while (getline(cin,line)) {
        cout << "Line " << count << ": ";
        cout << line << endl;
        count++;
    }

    return 0;
}
```

### 您可以尝试作为单独练习的此示例程序的可能修改：

- 编写一个程序，从用户那里获取一系列输入行，并显示每行的长度。
- 编写一个程序，从用户那里获取一系列输入行，并记住最长行的长度。
- 编写一个程序，从用户那里获取一系列输入行，并记住最短行的长度。

## 第 7 节 - 函数

### 用户定义的 C 函数

如前面笔记中所述，C 函数（也称为子程序）是命名的指令集，通常在一个或多个程序的不同位置多次使用。

所有 C 函数都在外部声明（彼此分开）。

所有 C 函数都可以返回一个值。

可以向函数传递任意数量的值（参数，也称为消息）。

要使函数执行其任务，必须调用它（也称为调用函数，即在程序中引用其名称）。

### 函数类比

假设你有一位非常要好的朋友，他是个非常好的厨师。每当你想吃特别的饭菜时，你就去他/她家，他/她会为你做任何你要求的饭菜（我们说过他/她是一位非常要好的朋友）。

我们可以说，你的朋友是一个函数（子程序），其特定任务是为你做特别的饭菜。每当你想吃饭时，你就打电话给朋友，请他们做饭，并告诉他们这次你想要他们做什么（因为他们可以做各种美味的菜肴）。你给朋友打电话并说：“朋友，请为我做我最喜欢的饭菜，瑞典肉丸。”

实际上，你已经通过请求他/她（发送消息）表示你想要瑞典肉丸，来调用你的朋友（子程序）来做特定的饭菜。

然后你的朋友会继续为你做那顿饭。我们刚刚经历了调用函数（子程序）并向其传递特定信息的基本过程。





以下是 C 函数的基本语法结构：

```
C Function Definition Syntax:
returntype name (messages) {
    local variable definitions
    function code
}
```

### C 函数定义与使用的带注释示例

```cpp
#include <iostream>

int total; // global variable (always exists)

// function return type
// (this one does not return anything)
void printValue (float value) // formal parameter
                             // (considered as a local
                             // automatic variable in
                             // the function)
{
    float count; // local automatic variable
                 // (does not exist outside
                 // of function)

    count = value * 10.0F;
    cout << count << " " << value << " " 
         << total << endl;
} // printValue
```

```cpp
int main() { // local variable in main()
    float num=34.1F;

    total = 23;
    printValue (num); // message (actual parameter)
                      // passed to function
    printValue (16.2F);
    return 0; // two invocations (calls)
              // to function printValue()
} // main
```

```cpp
// Example of Function Definition and Use
#include <iostream>

int total;

void printValue (float value) {
    float count;
    count = value * 10.0F;
    cout << count << " " << value << " "
         << total << endl;
} // printValue

int main() {
    float num=34.1F;
    total = 23;
    printValue (num);
    printValue (16.2F);
    return 0;
} // main
```

### 函数头

```
returntype name (messages) {
    local variable definitions
    function code
}
```

在函数的头部中，指定了几个关键信息：

- 函数的**名称**。每次想要*调用*（调用）该函数时都会使用此名称。
- 函数将返回的值的**返回类型**（数据类型）。这通常是我们的标准基础数据类型之一（`int`、`float`、`double`、`char`、`string`），或者是这里用来指示函数不返回任何内容的新特殊类型 `void`。当函数在其自身代码中完成所有工作且不需要向调用例程返回任何特定内容时，这很有用。
- **消息**（或*形式参数*），用于指示传递给函数的信息。消息用于控制函数的操作或指定函数将处理的数据。

形式参数的语法与声明变量非常相似；事实上，这些参数实际上在函数代码中充当*局部变量*。对于每个参数，你需要为其指定一个在函数内部使用的名称及其数据类型。唯一的语法区别如下：

- 当有两个或更多参数时，它们的声明之间用逗号分隔：
  `int findSum (int arg1, float arg2, char arg3)`
- 参数不能共享相同的数据类型名称，因此如果你有两个或更多相同类型的参数，它们必须分别声明：
  `int calcResults (int arg1, int arg2) // correct`
  `int calcResults (int arg1, arg2) // incorrect!`

### 函数头示例

对于下面的每个示例头，回答与每个相关的问题：

```
int test (int num1, int num2) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

```
void print_results (void) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

```
float check (int n, int a, float f, char c) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

```
char display (char value, float numIn) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

```
int determineResults (int count) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

```
void showName (string Last, string First) {
}
```

- 函数的名称是什么？
- 函数将返回什么类型的数据？
- 将向函数传递多少个参数（消息）？
- 参数的名称是什么？
- 参数的数据类型是什么？

### 简单函数示例

本示例演示如何构建不向调用函数返回值的简单函数（注意 **void** 返回类型。下面展示了 **printHeading()** 函数的几种变体，说明各种参数如何使函数泛化，并在各种情况和程序中更加有用。

### FunctionEx2.cpp

```cpp
// Simple Function Example 1

#include <iostream>

void programHeader1() {
    cout << "Student Assignment Number 1" << endl
         << "Student: Don Retzlaff donr@unt.edu"
         << endl << endl;
} // programHeader1

void programHeader2(int assignmentNumber) {
    cout << "Student Assignment Number "
         << assignmentNumber << endl
         << "Student: Don Retzlaff donr@unt.edu"
         << endl << endl;
} // programHeader2

void programHeader3(int assignmentNumber,
                    string studentInfo) {
    cout << "Student Assignment Number "
         << assignmentNumber << endl
         << "Student: " << studentInfo
         << endl << endl;
} // programHeader3

void programHeader4(int assignmentNumber,
                    string studentName,
                    string studentEmail) {
    cout << "Student Assignment Number "
         << assignmentNumber << endl
         << "Student: " << studentName << " "
         << studentEmail << endl << endl;
} // programHeader4

int main() {
string Student = "Jeff Jeffries";
int Assignment = 1;
cout << "Simple Function Example 2"
<< endl << endl;
programHeader1();
programHeader2(3);
programHeader2(6);
programHeader3(2, "Fred Jones fred@fred.com");
programHeader3(Assignment, "Sammy Sams sams@sams.com");
programHeader4(5, "Don Retzlaff", "donr@unt.edu");
programHeader4(10, Student, "");
programHeader4(Assignment, Student, "jeff@jeffry.com");
return 0;
} // main
```

### FunctionEx3.cpp

本示例演示如何向函数传递各种值，从而使其对各种数据执行操作。尽管此计算相当简单，但相同的过程可用于更复杂的数学表达式集。

```cpp
// Simple Function Example 3

#include <iostream>

void displaySum(double n1, double n2) {
    cout << n1 + n2 << endl;
} // displaySum

int main() {
    double t1 = 16.3, t2 = 98.23, t3 = 32.1,
           n1 = -3.2, n2 = 5.55;

    cout << "Simple Function Example 3"
         << endl << endl;

    displaySum(12.003, 54.7);
    displaySum(59.23, t1);
    displaySum(t2, 106.33);
    displaySum(t1, t2);
    displaySum(t1, t1);
    displaySum(n2, n1);
    displaySum(t1+t2, t3-t2+2.2);

    return 0;
} // main
```

### FunctionEx4.cpp

本示例演示如何在函数内部指定更复杂的问题来求解。在经常需要进行类似计算的程序场景中，函数可以大大简化编码问题。此函数还包含其他局部变量（sum 和 smallest），用于确定传递给函数的参数的总和和最小值。

```cpp
// Simple Function Example 4

#include <iostream>

void displaySumSmallest
(double n1, double n2, double n3, double n4) {

double sum, smallest; // local variables

cout << "Values: " << n1 << " " << n2 << " "
<< n3 << " " << n4 << endl;

sum = n1 + n2 + n3 + n4;
cout << "The sum is: " << sum << endl;

// find the smallest, assuming the first is
// initially the smallest
smallest = n1;

if (n2 < smallest) smallest = n2;
if (n3 < smallest) smallest = n3;
if (n4 < smallest) smallest = n4;

cout << "The smallest was " << smallest
<< endl << endl;

} // displaySumSmallest

int main() {
double t1=16.3, t2=98.23, t3=32.1, n1=-3.2, n2=5.55;
cout << "Simple Function Example 4" << endl << endl;

displaySumSmallest(t1,t2,t3,n1);
displaySumSmallest(1.2, 4.5, -2.2, -10.1);
displaySumSmallest(n1,n1,n2,n2);
displaySumSmallest(n1+n2, 3.2, t3-t2, 0.123);
displaySumSmallest(4,3,2,1);

return 0;
} // main
```


本示例演示了如何在函数内部获取输入；请记住，你可以在函数内部完成本课程讨论过的所有操作。该函数（`displaySumSmallest()`）仅传递一个整数，指示要从用户处获取多少个值，然后函数计算这些值的总和、平均值和最小值。

还添加了第三个函数（`exampleHeader()`），以表明你可以在程序中定义任意数量的函数。

### FunctionEx5.cpp

```cpp
// Simple Function Example 5

#include <iostream>

void exampleHeader(int exampleNumber) {
    cout << "Sample Function Example "
         << exampleNumber << endl << endl;
} // exampleHeader

void displaySumSmallest ( int numValues ) {
    int count; // local variables
    double sum, value, average, smallest;

    cout << "Please enter " << numValues << " values:" << endl;

    sum = 0.0;
    for (count=1; count <= numValues; count++) {
        cin >> value;

        sum = sum + value;

        // if this is the first value entered, assume it is the smallest
        // (count == 1)
        if (count == 1)
            smallest = value;
        else // otherwise compare it against what we think is the smallest
            if (value < smallest)
                smallest = value;
    }

    average = sum / numValues;
    cout << "The sum is: " << sum << endl
         << "The average is: " << average << endl
         << "The smallest is: " << smallest << endl << endl;
} // displaySumSmallest

int main() {
    exampleHeader(5);

    displaySumSmallest(5);
    displaySumSmallest(3);
    displaySumSmallest(8);

    return 0;
} // main
```

### 从 C 函数返回值

函数能够向调用例程返回一个单一值。当函数设计用于执行产生单一值的计算时，这主要很有用。

在函数内部，你使用 return 命令指定希望返回的值。

```
return command Syntax:

**return value;**

return command Semantics:

"The function immediately returns to the calling function when the return statement is executed."

return can appear many times in a function definition.
```

下面的示例展示了两个简短而强大的返回值函数的定义和用法。

upper() 函数旨在将单个字符参数转换为其大写形式。它只转换小写字母，其他所有字符保持不变。它返回结果字符。

larger() 函数旨在返回传递给它的两个整数值中较大的一个。请注意，一个示例使用该函数来简化查找三个然后四个值中最大值的过程。

```cpp
// Simple Function Example 6

#include <iostream>

int larger (int a, int b) {
    if (a > b)
        return a;
    else
        return b;
} // larger

char upper (char ch) {
    if (ch >= 'a' && ch <= 'z')
        return ch-32;
    else return ch;
} // upper

int main() {
    int x=5, y=10, z=2, bigger;
    char f='f', ch1, ch2;

    cout << "Function Example 6" << endl << endl;

    bigger = larger(x,y);
    cout << "bigger=" << bigger << endl;

    cout << "Larger of 20 and 15: "
         << larger(20,15) << endl;

    bigger = larger(x,larger(y,z));
    cout << "Larger of x, y, z: " << bigger << endl;

    cout << "Larger of 1, 2, 6, and 4: "
         << larger(larger(1,2),larger(6,4))
         << endl << endl;

    ch1 = upper('a');
    ch2 = upper('d');
    cout << "upper: " << ch1 << " "
         << ch2 << " " << upper(f)
         << " " << upper('T') << endl;

    return 0;
} // main
```

本示例演示了如何在其他函数内部引用函数。min3() 函数查找三个指定值中的最小值，但它使用 min() 来辅助，从而简化了计算。

### FunctionEx7.cpp

```cpp
// Function Example 7

#include <iostream>

void displayTitle() {
    cout << "C Function Example 7." << endl << endl;
} // displayTitle

float min (float n1, float n2) {
    if (n1 < n2) return n1;
    else return n2;
} // min

float max (float n1, float n2) {
    if (n1 > n2) return n1;
    else return n2;
} // max

float min3 (float n1, float n2, float n3) {
    return min(min(n1,n2),n3);
} // min3

int main() {
    float a,b,c;

    displayTitle();

    cout << "Enter three numbers: ";
    cin >> a >> b >> c;

    cout << "The larger of a and b is "
         << max(a,b) << endl;

    cout << "The smaller of a and b is "
         << min(a,b) << endl;

    cout << "The smaller of a, b and c is "
         << min3(a,b,c) << endl;

    return 0;
} // main
```

下面的示例演示了几个 *通用* 函数，可用于各种应用。因为它们是作为函数编写的，所以将它们包含在其他程序中并引用它们将非常容易。

**lower()** 函数是我们之前研究过的 **upper()** 函数的对应函数，它返回传入的任何大写字母的小写版本，并保持所有其他字符不变。

**getIntRange()** 函数功能强大，它提示用户输入一个在指定范围内的值，该范围作为传递给函数的两个参数指定。它返回该范围内输入的值。

**getYesNo()** 函数是另一个用户提示函数，但在此情况下，它只希望用户用 Yes 或 No 进行响应，由字母 'Y' 或 'N' 表示。该函数将继续提示用户，直到他/她输入大写或小写的 Y 或 N。

### FunctionEx8.cpp

```cpp
// Function Example 8

#include <iostream>

char lower( char ch ) {
 if ( ch >= 'A' && ch <= 'Z') return ch+32;
 else return ch;
} // lower

int getIntRange( int minValue, int maxValue ) {
 int numEntered, error=1;

 do {
 cout << "Enter an integer in the range "
 << minValue << " to " << maxValue << ": ";

 cin >> numEntered;

 if (numEntered < minValue || numEntered > maxValue)
    cout << "Number out of range. Try again." << endl;
 else error = 0;
 } while (error == 1);
 return numEntered;
} // getIntRange

char getYesNo (void) {
char response;
do {
cout << "Enter Y(es or N)o: ";
cin >> response;
response = lower(response);
} while (response != 'y' && response != 'n');
return response;
} // getYesNo

int main() {
char answer;
int num;
cout << "Function Example 8" << endl << endl;
num = getIntRange (10,20);
cout << "User entered " << num << endl << endl;
cout << "This time, user entered "
<< getIntRange (100,250)
<< endl << endl;
answer = getYesNo();
cout << "User answered " << answer << endl;
return 0;
} // main
```

### NFL 四分卫评分公式

近年来，NFL 评论员经常谈论四分卫评分，并引用一个公式来计算四分卫的评分。以下是 NFL 用来计算其四分卫评分的官方公式：

```
a = (((Comp/Att) * 100) - 30) / 20
b = ((TDs/Att) * 100) / 5
c = (9.5 - ((Int/Att) * 100)) / 4
d = ((Yards/Att) - 3) / 4
```

a、b、c 和 d 不得大于 2.375 或小于零。

```
QB Rating = (a + b + c + d) / .06
```

下面的示例程序对用户提供的一组给定数据值执行此计算。它在一个带有一系列值参数的函数中执行计算，并从函数返回计算结果。

### FunctionEx9.cpp

```cpp
// Function Example 9
// NFL Quarterback Rating Formula

#include <iostream>

float max(float a, float b) {
    if (a > b) return a;
    return b;
    // max
}

float min(float a, float b) {
    if (a < b) return a;
    return b;
    // max
}

float calcQuarterbackRating (float Comp, float Att,
                             float TDs, float Int, float Yards) {
    float a,b,c,d;

    a = (((Comp/Att) * 100.0F) -30.0F) / 20.0F;
    b = ((TDs/Att) * 100.0F) / 5.0F;
    c = (9.5F - ((Int/Att) * 100.0F)) / 4.0F;
    d = ((Yards/Att) - 3.0F) / 4.0F;
```




```cpp
// a, b, c and d can not be greater
// than 2.375 or less than zero.
a = min(max(a,0.0F),2.375F);
b = min(max(b,0.0F),2.375F);
c = min(max(c,0.0F),2.375F);

return (a + b + c + min(max(d,0.0F),2.375F)) / .06F;
} // calcQuarterbackRating

int main() {
    float Comp, Att, TDs, Int, Yards;
    string Quarterback;

    cout << "Function Example 9" << endl
         << "NFL Quarterback Rating Calculation"
         << endl << endl;

    cout << "Enter Quarterback Name: ";
    cin >> Quarterback;
    cout << "Enter Completions: "; cin >> Comp;
    cout << "Enter Attempts: "; cin >> Att;
    cout << "Enter TDs: "; cin >> TDs;
    cout << "Enter Interceptions: "; cin >> Int;
    cout << "Enter Passing yards: "; cin >> Yards;

    cout << endl << Quarterback << "'s rating is: "
         << calcQuarterbackRating(Comp, Att, TDs, Int, Yards)
         << endl;

    return 0;
} // main
```

### 在 C 函数中更改参数值

当你需要从函数中返回多个值时，可以通过将一个或多个参数设为引用参数来更改其值。具体做法是在参数列表中，在形式参数名前加上 &（与符号）。

下面的示例展示了如何利用临时第三个位置来交换两个值，如右侧图片所示。

两个引用参数 a 和 b 用于将要交换的值传递给函数，并保存交换后的结果值。

```cpp
void swap (int &a, int &b) {
    int temp;
    temp = b;
    b = a;
    a = temp;
} // swap
```

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_143_0.png)

```cpp
// sample call:
int x = 5, y = 10;
swap (x,y);
cout << x << " " << y << endl; // 10 5
```

```cpp
// Function Example 10 - Reference Parameters
#include <iostream>

void swap (int &a, int &b) {
    int temp;

    temp = b;
    b = a;
    a = temp;
    // swap
}

void swapWrong (int a, int b) {
    int temp;

    temp = b;
    b = a;
    a = temp;
    // swapWrong
}

int main() {
    int x = 5, y = 10;

    swap (x,y);
    cout << x << " " << y << endl;

    swapWrong (x,y);
    cout << x << " " << y << endl;

    return 0;
} // main
```

### 引用参数示例

本示例提供了传递引用参数的其他函数示例（**swap** 和 **order**）。

FunctionEx11.cpp

```cpp
// Function Example 11 - More Reference Parameters

#include <iostream>

void swap(double &n1, double &n2) {
    double temp;

    temp = n1;
    n1 = n2;
    n2 = temp;
} // swap

double order(double &n1, double &n2, double &n3) {
    double sum;

    if (n2 < n1) swap(n1,n2);
    if (n3 < n2) swap(n2,n3);
    if (n2 < n1) swap(n1,n2);

    return n1 + n2 + n3;
} // order

int main() {
    double sum;
    double n1, n2, n3;

    cout << "Enter three values:" << endl;
    cin >> n1 >> n2 >> n3;

    sum = order(n1,n2,n3);

    cout << "Values ordered: " << n1 << " "
         << n2 << " " << n3 << endl
         << "Sum: " << sum << endl;

    return 0;
} // main
```

该函数应从用户处接受指定数量的值，然后获取用户输入的该数量的值，并确定这些值中的最大值和最小值，将这些值作为引用值返回；此外，该函数还应使用之前讨论过的返回语法返回输入值的总和。

FunctionEx12.cpp

```cpp
// Function Example 12 - More Reference Parameters

#include <iostream>

float calc(int numValues, float &largest, float &smallest) {
    float value, sum=0.0F;
    int i;

    cout << "Enter " << numValues << " values:" << endl;
    for (i=1; i <= numValues; i++) {
        cout << "Enter value " << i << " : ";
        cin >> value;
        sum += value;
        if (i == 1) // first value
            largest = smallest = value;
        else {
            if (value < smallest) smallest = value;
            if (value > largest) largest = value;
        }
    }
    return sum;
} // calc

int main () {
    float largest, smallest, sum;

    cout << "Function Example 12" << endl << endl;
    sum = calc(6,largest,smallest);
    cout << endl << "The sum is: " << sum << endl
        << "The largest is: " << largest << endl
        << "The smallest is: " << smallest << endl << endl;

    sum = calc(8,largest,smallest);
    cout << endl << "The sum is: " << sum << endl
        << "The largest is: " << largest << endl
        << "The smallest is: " << smallest << endl;

    return 0;
} // main
```

## 第 8 节 - 数组

### C 数组简介

数组是一种数据结构，它允许你表示相关的数据值，而无需为每个值定义单独的变量名。

在编程中，就像在现实世界中一样，我们需要将事物分组，以便轻松组织和管理它们。在现实世界中，我们会创建同类物品的清单：库存零件、学生考试成绩、学生姓名、购物清单、待办事项清单、课程作业、亲属、银行账户、前夫/前妻等；清单还在继续。

为这些组中的每个元素指定单独的变量名，轻则繁琐。数组极大地简化了此类数据的存储和检索过程。

### 数组数据结构的图示

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_147_0.png)

数组在计算机内存中存储的几个关键特征如下：

- 声明数组时，必须在程序中指定数组中元素的总数。
- 数组的每个元素必须是相同的类型（即，在单个数组中，每个元素都必须是 int、float、double、char 或 string）。你的程序中可以有多个包含不同类型数据的数组，但每个单独的数组必须具有相同的数据类型。这就是为什么数组有时被称为同质（全部相同）数据结构的原因。

- 数组的每个元素都使用 _索引_ 来引用。这是一个范围在 0 到数组元素数量减一之间的整数值。这些整数索引（索引）指示特定元素距数组开头的距离（这类似于我们在字符串中学习的字符偏移量）。事实证明，字符串只不过是 _字符数组_。

- 数组中的所有元素在计算机内存中都是 _连续_ 存储（并排）的。这简化了计算机快速定位数组中单个元素的过程。

### 数组声明

在程序中声明数组的方式与声明其他所有变量类似。你为它们命名并指定数据类型。此外，数组会指定特定数量的元素。声明数组的基本语法如下所示：

### 数组声明语法：

```
type arrayname[rows] ;
type arrayname[rows][columns] ;
type arrayname[rows][columns][levels] ;
```

### 数组声明语义：

紧跟在数组名后面的每一对方括号（[]）值称为 _维度_。

一维数组的示例是 _向量_。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_148_0.png)

二维数组的示例是 _矩阵_。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_148_1.png)

三维数组的示例是 _立方体_。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_149_0.png)

索引 rows、columns 和 levels 表示数组每个维度中的元素数量。

所有维度都从索引 0 开始，并且必须用整数常量表示，这意味着你在编写程序时必须知道每个数组的大小。

上述语法图显示最多三个维度。不过，你可以根据需要指定任意数量的维度，上限为计算机内存的限制。

索引的另一个常用词是下标，该术语来自数学，例如 data3。

数组中的元素总数是各维度元素数量的乘积。例如，对于以下数组声明：

```cpp
int Data[3][4][5];
```

该数组将拥有 60（3*4*5）个总元素。





### 声明数组示例

```
int A[10]; // locations/indices 0-9
float Employees[100]; // 0-99
char LetterGrades[30]; // 0-29
float B[10][5]; // 0-9 rows and 0-4 columns
```

如果您希望在声明数组时对其进行初始化，则需要特殊的表示法：

### 声明和初始化数组语法：

```
type arrayname[size] = { values };
```

### 声明和初始化数组语义：

values 是您希望最初分配给数组的值列表。它们按您指定的顺序存储，从数组的索引 0 开始。

如果您的值列表大小小于声明的数组大小，编译器将自动在所有剩余索引位置加载 0。

对于多维数组，值按其存储顺序指示。这种顺序称为行主序，即行一个接一个地存储。该表示法要求每个行都单独用花括号 { } 包围。

此特殊表示法的示例如下所示：

```
int C[8] = { 1, 2, 3, 4, 5, 6, 7, 8 };
char name[5] = { 'B','o','s','c','o' };
double interestRates[6] =
   { 1.2, 10.2, 0.6, 25.1, 6.3, 5.0 };
string animals[3] = { "Horse", "Cow", "Chicken" };
int some[10] = { 1,2,3 /* rest will be 0 */ };
int D[3][2] = { {12,42}, {29,-6}, {0,100} };
```

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_151_0.png)

### 引用数组索引

要引用数组中单个元素的值，使用特殊的表示法：

### 数组引用语法：

```
arrayname[indexpos]
```

### 数组引用语义：

indexpos 被评估为整数，以指示指示数组 arrayname 中的特定位置。

此表示法既可用于引用数组中的元素，也可通过将表示法放在赋值语句的左侧来更改它们。

要引用多维数组中的元素，每个元素索引（行/列等）都在各自独立的方括号对内引用。

```
arrayname[row_index] [column_index]
```

```
arrayname[row] [column] [level]
```

```
int A[10], C[5], D[3][2];
char name[5];
name[2] = 'X';
A[9] = C[3];
D[0][0] = 50;
```

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_152_0.png)

// Array Example 1 - Index Referencing

#include <iostream>

int main() {
    int i, j, A[10],
        C[5] = { 5, 4, 3, 2, 1 };
    double D[3][2] = { 0.0 };

    cout << C[0] << endl; // 5

    A[3] = C[1];
    cout << A[3] << endl; // 4

    A[6] = C[2] + C[3] + 3;
    cout << A[6] << endl; // 8

    cout << C[0] << " " << C[1] << " "
        << C[2] << " " << C[3] << " "
        << C[4] << endl << endl;

    D[2][1] = 127.3;
    D[0][0] = 45.75;
    D[0][1] = -65.8;

    // Loop examples that display entire arrays

    for (i=0; i < 5; i++)
        cout << C[i] << " ";
    cout << endl << endl;

    // Display matrix array elements all on one line

    for (i=0; i < 3; i++)
        for (j=0; j < 2; j++)
            cout << D[i][j] << " ";
    cout << endl << endl;

    // Display matrix array elements like a matrix

    for (i=0; i < 3; i++) {
        for (j=0; j < 2; j++)
            cout << D[i][j] << " ";
        cout << endl;
    }
    cout << endl;

    return 0;
} // main

### 数组程序示例

此示例演示了多种代码示例，用于执行常见的数组操作，包括用户输入数据数组、显示数组以及对数组数据执行计算的各种处理循环。

### ArrayEx2.cpp

```
// Array Example 2 - Manipulation of array data

#include <iostream>

int main(void) {
   double Num[10], largest, smallest, sum, average;
   int i;

   cout << "Enter a series of 10 numbers:" << endl;
   for (i=0; i < 10; i++)
       cin >> Num[i];

   // Now determine the various values
   sum = 0.0;

   // Assume the largest and smallest is the value
   // of the first element in the array
   largest = smallest = Num[0];
   for (i=0; i < 10; i++) {
       sum += Num[i];
       if (Num[i] > largest) largest = Num[i];
       else if (Num[i] < smallest) smallest = Num[i];
   }

   // Display the various values
   cout << "The sum is " << sum << endl <<
       "The average is " << sum / 10.0 << endl <<
       "The largest value is " << largest << endl <<
       "The smallest value is " << smallest << endl << endl;

   // Finally, display only the positive values that
   // the user entered
   for (i=0; i < 10; i++)
       if (Num[i] > 0.0F) cout << Num[i] << " ";

   return 0;
}
```

此示例演示了数组的一些其他操作，包括矩阵。请注意，引用数组中每个元素的每个循环都以相同的方式编写。例如，处理包含 20 个元素的数组中所有元素的循环始终如下所示：

**for (i=0; i < 20; i++)**

在循环的比较部分，运算符始终是小于 (<)，循环计数器比较的值始终与数组中的元素数量相同。

### ArrayEx3.cpp

```
// Array Examples 3

#include <iostream>

int main () {
    float F[5];
    float F1[5] = { 1.2, 1.1, -10.9, 7.34 }; // rest will be 0
    int TableA[3][4] = { {6,15,-2,0}, {12,90,5,43}, {-50,20,1,10} };
    int i,j,sum;

    for (i=0; i < 5; i++)
        cin >> F[i];
    cout << endl;

    for (i=0; i < 5; i++)
        cout << F[i] << endl;

    sum = 0;
    for (i=0; i < 3; i++)
        for (j=0; j < 4; j++)
            sum += TableA[i][j];

    cout << endl;
    for (i=0; i < 3; i++)
        for (j=0; j < 4; j++)
            if (TableA[i][j] > 0)
                cout << "Position " << i << ", " << j
                << " is positive: " << TableA[i][j]
                << endl;

    return 0;
}
```

此示例包括将数组传递给函数。请注意将数组传递给函数时使用的特殊表示法：

```
void printFloatArray (float arrayIn[], int numRows)
```

将一维数组作为参数传递给函数时，无需指示数组参数中的元素数量；但是，需要通过在数组名后包含空方括号 ([]) 将其指示为数组（这向 C++ 编译器指示您正在传递数组）。您还必须作为单独的参数传递数组的实际大小。这实际上是一个巨大的优势，因为您可以使用同一个函数来处理多个大小不同的数组，这在 `main()` 中的这些调用中得到了演示：

```
printFloatArray (F1,10);
printFloatArray (F2,4);
```

当您需要将多维数组（如矩阵）传递给函数时，仍然需要指定数组中有多少列，但不需要指定行数：

```
void printMatrixVersion1 (int arrayIn[][4], int numRows)
```

这是由于数组的存储方式，编译器可以在编译时不知道实际行数的情况下，仍然计算出正确的内存地址。

### ArrayEx4.cpp

```
// Array Example 4 - Passing Arrays to Functions

#include <iostream>

void printFloatArray (float arrayIn[], int numRows) {
    int i;

    for (i=0; i < numRows; i++)
        cout << arrayIn[i] << " ";
    cout << endl << endl;
} // printFloatArray

void printMatrixVersion1
    (int arrayIn[][4], int numRows) {
    int i,j;

    for (i=0; i < numRows; i++) {
        for (j=0; j < 4; j++)
            cout << arrayIn[i][j] << " ";
        cout << endl;
    }
cout << endl;
} // printMatrixVersion1
```

```
void printMatrixVersion2
(int arrayIn[][4], int numRows) {
    int i,j;
    for (i=0; i < numRows; i++, cout << endl)
        for (j=0; j < 4; j++)
            cout << arrayIn[i][j] << " ";
    cout << endl << endl;
} // printMatrixVersion2

int main () {
    float F1[10] = {1.2F,1.1F,-10.9F,7.34F};
    float F2[4] = {5.4F,2.21F,-12.2F,0.01F};
    int TableA[3][4] =
    {{6,15,-2,0}, {12,90,5,43}, {-50,20,1,10} };

    printFloatArray (F1,10);
    printFloatArray (F2,4);
    printFloatArray (F1,6);

    printMatrixVersion1 (TableA,3);

    printMatrixVersion1 (TableA,3);
    printMatrixVersion2 (TableA,2);

    return 0;
} // main





### 数组程序示例 - 冒泡排序

本示例演示了如何使用常见排序算法——冒泡排序的一个非常简单的实现来对数组进行排序。

冒泡排序的思路是：如果相邻元素的顺序不正确，则交换它们。如果你观察排序过程的图形表示，你会看到最小的元素被“冒泡”到顶部，而在每一趟遍历中，最大的元素会下沉到底部。

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_158_0.png)

| 索引 | 值 |
|---|---|
| 0 | 39 |
| 1 | 66 |
| 2 | 57 |
| 3 | 77 |
| 4 | 86 |
| 5 | 27 |
| 6 | 75 |
| 7 | 24 |
| 8 | 35 |
| 9 | 90 |
| 10 | 72 |
| 11 | 63 |
| 12 | 64 |
| 13 | 46 |
| 14 | 91 |
| 15 | 40 |
| 16 | 91 |
| 17 | 39 |
| 18 | 31 |
| 19 | 88 |

比较和交换操作在代码的 sort() 函数内部处理。我们将数组和数组中的元素个数传递给该函数。这使得该函数非常易于用于不同大小的数组，程序正是如此，因为它处理了三个不同的数组：Data1、Data2 和 Data3。

Data1 从程序内部加载数据；Data2 从用户处交互式获取数据；Data3 加载随机选择的数据值。

随机值的生成由两个特殊的内置 C 函数处理：srand() 和 rand()。

大多数计算机随机数生成器使用数学算法来计算每个新的随机值。这种方法要求算法最初需要设置种子值。这是通过 srand() 函数处理的。你将一个种子值传递给 srand()。常用的种子是当前时间。time() 函数将以秒为单位返回当前时间。

要生成一个新的随机值，使用 rand() 函数。它返回一个计算出的随机值，范围是 0 到一个预定义的非常大的数字。为了将值降至更合理的范围内（对于本问题，我们希望值在 0 到 100 之间），我们使用取模运算（%）。

请注意，sort() 函数不是冒泡排序算法最高效的实现。如果数组在遍历完所有 for 循环之前就已经完全排序，则需要额外的代码来加快过程。

### ArrayEx5.cpp

```
// Array Example 5 - Sorting an array

#include <iostream>
#include <cstdlib> // for srand() & rand()
#include <ctime> // for time()

// perform Bubble Sort on passed array
void sort (int array[], int size) {
    int x,y, temp;

    for (x = 0; x < size; x++)
        for (y = 0; y < size-1; y++)
            if (array[y] > array[y+1]) {
                // swap the two array elements
                temp = array[y+1];
                array[y+1] = array[y];
                array[y] = temp;
            } // sort
}

void print (int array[], int size) {
    int i;

    for (i=0; i < size; i++)
        cout << array[i] << " ";
    cout << endl << endl;
} // print

int main() {
    int Data1[5] = {5,10,2,6,3},
    Data2[10], Data3[30], i;

    sort (Data1,5);
    cout << "Sorted: ";
    print (Data1,5);

    cout << " Read 10 values: ";
    for (i=0; i < 10; i++)
        cin >> Data2[i];
    cout << endl;

    sort (Data2,10);
    cout << "Sorted: ";
    print (Data2,10);

    srand(time(NULL));
    for (i=0; i < 30; i++)
        Data3[i] = rand() % 100;

    cout << "Unsorted: ";
    print (Data3,30);

    sort (Data3,30);
    cout << "Sorted: ";
    print (Data3,30);

    return 0;
} // main
```

在本数组示例中，我们演示了二维数组（矩阵）的一种用途。如果你记得，在这些笔记的循环部分，我们使用了一种基础的文本方法来绘制余弦曲线。我们使用的方法的一个问题是，曲线是沿页面向下绘制的，而不是像通常显示的那样横向绘制。

要横向绘制曲线，我们需要记住显示在同一行上的多个值。我们可以通过将输出显示视为单个字符的矩阵来实现这一点。使用这种方法，在计算图表值时，我们可以根据需要加载矩阵中的各个位置。当所有值都计算完成后，我们可以使用嵌套 for 循环显示整个矩阵。

为了对比正弦曲线和余弦曲线的区别，下面的程序同时绘制两条曲线，使用星号（*）表示余弦曲线，使用井号（#）表示正弦曲线。

```cpp
// Array Example - Display Sine and Cosine Curve
// using Two-Dimensional Array

#include <iostream>
#include <cmath>

int main ( )
{
    double range, value;
    int count, offset, sp, row, col;
    char screen[15][31]; // define screen matrix

    cout << " Array example: Sine/Cosine curve using Matrix"
         << endl << endl;

    // load screen matrix with blanks
    for (row=0; row < 15; row++)
        for (col=0; col < 31; col++)
            screen[row][col] = ' ';

    range = 0.0;
    for (count = 0; count < 31; count++) {
        value = cos(range); // calculate value

        // convert decimal value into integer to use
        // as offset in the matrix
        offset = (value + 1.0) * 7.0;

        // set the specified location in matrix to a star
        screen[offset][count] = '*';
    }

    // now do the same calculation for the sine function
    value = sin(range);
    offset = (value + 1.0) * 7.0;
    screen[offset][count] = '#';

    range += 0.5;
    }

    // now display the screen matrix
    for (row=0; row < 15; row++) {
        for (col=0; col < 31; col++)
            cout << screen[row][col] << " ";
        cout << endl;
    }

    return 0;
}
```

## 附录

### C 中最常见的十大错误

- 10: 混淆 &&、||、& 和 |
- 9: 要么忘记声明正在使用的变量，要么拼写与定义时不同
- 8: 向函数传递错误数量的参数
- 7: 忘记在 if/else 和循环命令中将多个语句括在 { } 块内
- 6: cout 或 cin 命令格式不正确
- 5: 应使用 string 时却使用了 char（或反之亦然）
- 4: 忘记包含适当的头文件
- 3: 复合 if 逻辑表达式格式不正确
- 2: 向函数传递错误类型的参数
- 1: 使用 = 而不是 ==

### C 优先级表

| 运算符 | 结合性 |
| :--- | :--- |
| 主要: ( ) [ ] -> . | 从左到右 |
| 单目: ! - ++ -- - (type) * & sizeof | 从右到左 |
| 乘法: * / % | 从左到右 |
| 加法: + - | 从左到右 |
| 移位: << >> | 从左到右 |
| 关系: < <= > >= | 从左到右 |
| 相等: == != | 从左到右 |
| 位运算: & | 从左到右 |
| 位运算: ^ | 从左到右 |
| 位运算: \| | 从左到右 |
| 逻辑: && | 从左到右 |
| 逻辑: \|\| | 从左到右 |
| 条件: ?: | 从右到左 |
| 赋值: = += -= 等 | 从右到左 |
| 逗号: , | 从左到右 |

### 常用 C 库

下面列出的每个库条目中，除了每个函数的名称外，还指示了函数的返回类型，以及参数列表及其类型。

### <cmath>

double sin (double x)
x 的正弦

double cos (double x)
x 的余弦

double tan (double x)
x 的正切

double asin (double x)
sin⁻¹(x)

double acos (double x)
cos⁻¹(x)

double atan (double x)
tan⁻¹(x)

double atan2 (double y, double x)
tan⁻¹(y/x)

double sinh (double x)
x 的双曲正弦

double cosh (double x)
x 的双曲余弦

double tanh (double x)
x 的双曲正切

double exp (double x)
指数函数 eˣ

double log (double x)
自然对数 ln(x)，x > 0

double sqrt (double x)
x 的平方根，x >= 0

double ceil (double x)
不小于 x 的最小整数，以 double 形式返回

double floor (double x)
不大于 x 的最大整数，以 double 形式返回

### <ctype.h>

[所有这些函数都返回非零（真）或零（假）。]

int isalnum (int c)
isalpha (c) 或 isdigit (c) 为真

int isalpha (int c)
isupper (c) 或 islower (c) 为真

int iscntrl (int c)
控制字符

int isdigit (int c)
十进制数字

int isgraph (int c)
除空格外的可打印字符

int islower (int c)
小写字母

int isprint (int c)
包括空格在内的可打印字符

int ispunct (int c)
除空格、字母或数字外的可打印字符

int isspace (int c)
空格、换页符、换行符、回车符、制表符、垂直制表符



int isupper(int c)
大写字母

int isxdigit(int c)
十六进制数字

int tolower(int c)
将 c 转换为小写

int toupper(int c)
将 c 转换为大写

### <stdio>

### FILE *fopen(char *filename, char *mode)
打开指定文件并返回文件流，如果尝试失败则返回 NULL。mode 的合法值包括：

| 模式 | 说明 |
|------|------|
| "r" | 以只读方式打开文本文件。 |
| "w" | 以写入方式打开文本文件，若存在则丢弃之前的内容 |
| "a" | 追加；打开或创建文件以在文件末尾进行写入 |
| "r+" | 以读写方式打开文本文件（更新） |
| "w+" | 创建文件以供更新，若存在则丢弃之前的内容 |
| "a+" | 追加；打开或创建文本文件以供更新，在文件末尾写入 |

添加 "b" 以使用二进制模式。

### FILE *freopen(char *filename, char *mode, FILE *stream)
以指定模式打开文件并将流与其关联。返回 stream，如果发生错误则返回 NULL。通常与 stdin、stdout 或 stderr 关联。

### int fflush(FILE *stream)
对于输出流文件，它会将任何缓冲的未写入数据写出；对于输入流，效果未定义。

### int fclose(FILE *stream)
刷新流中的任何未写入数据，丢弃任何未写入的缓冲输入并关闭流。如果发生任何错误则返回 EOF，否则返回零。

### int remove(char *filename)
删除（移除）指定文件。如果尝试失败则返回非零值。

### int rename(char *oldname, char *newname)
更改文件名。如果尝试失败则返回非零值。

### FILE *tmpfile(void)
创建模式为 "wb+" 的临时文件，该文件在关闭或程序终止时会自动删除。

### int fprintf(FILE *stream, char *format, ...)
在 format 的控制下将输出转换并写入 stream。返回值为写入的字符数，如果发生错误则为负值。

### int printf(char *format, ...)
等效于 fprintf(stdout, ...)。

### int sprintf(char *s, char *format, ...)
与 printf 相同，只是输出写入字符串 s。

### int fscanf(FILE *stream, char *format, ...)
在 format 的控制下从 stream 转换并读取数据。返回读取的项目数，在文件末尾或出错时返回 EOF。

### int scanf(char *format, ...)
等效于 fscanf(stdin, ...)。

### int sscanf(char *s, char *format, ...)
与 scanf() 相同，只是输入从字符串 s 读取。

### int fgetc(FILE *stream)
以整数形式返回 stream 的下一个字符，如果文件结束或发生错误则返回 EOF。

### char *fgets(char *s, int n, FILE *stream)
最多将接下来的 n-1 个字符读入字符串 s，遇到换行符时停止。如果文件结束或发生错误则返回 s 或 NULL。

### int fputc(int c, FILE *stream)
将字符 c（转换为 unsigned char）写入 stream。返回写入的字符，如果发生错误则返回 EOF。

### int fputs(char *s, FILE *stream)
写入字符串 s（后跟 \n）。出错时返回 EOF，否则返回非负值。

### int getchar(void)
等效于 fgetc(stdin)。

### char *gets(char *s)
将下一行输入读入字符串 s，并将终止符 \n 替换为 \0。如果文件结束或发生错误则返回 s 或 NULL。

### int putchar(int c)
等效于 fputc(c, stdout)。

### int puts(char *s)
将字符串 s 和一个 \n 写入 stdout。如果出错则返回 EOF，否则返回非负值。

### int ungetc(int c, FILE *stream)
将 c 推回 stream，它将作为下一个读取的字符返回。返回推回的字符，如果发生错误则返回 EOF。

### size_t fread(void *ptr, size_t size, size_t nobj, FILE *stream)
从 stream 读取最多 nobj 个大小为 size 的对象到数组 ptr。返回读取的对象数。必须使用 feof() 和 ferror() 来确定状态。

### size_t fwrite(void *ptr, size_t size, size_t nobj, FILE *stream)
从数组 ptr 写入 nobj 个大小为 size 的对象到 stream。返回写入的对象数，出错时小于 nobj。

### int fseek(FILE *stream, long offset, int origin)
设置 stream 的文件位置；随后的读取或写入将从新位置开始访问数据。参数 origin 可以是 SEEK_SET（开头）、SEEK_CUR（当前位置）或 SEEK_END（文件末尾）。出错时返回非零值。

### long ftell(FILE *stream)
返回 stream 的当前文件位置，出错时返回 -1L。

### void rewind(FILE *stream)
等效于 fseek(stream, 0L, SEEK_SET)。

### void clearerr(FILE *stream)
清除 stream 的文件结束和错误指示器。

### int feof(FILE *stream)
如果 stream 的文件结束指示器被设置，则返回非零值。

### int ferror(FILE *stream)
如果 stream 的错误指示器被设置，则返回非零值。

### <stdlib>

### double atof(char *str)
将字符串参数 str 转换为 double。

### int atoi(char *str)
将字符串参数 str 转换为整数。

### long atol(char *str)
将字符串参数 str 转换为 long。

### int rand(void)
返回 0 到 RAND_MAX 范围内的伪随机整数，RAND_MAX 至少为 32767。

### void srand(unsigned int s)
使用 s 作为新伪随机数序列的种子。初始种子为 1。

### void *calloc(size_t nobjs, size_t s)
返回指向 nobjs 个对象（每个大小为 s）的数组空间的指针，如果请求无法满足则返回 NULL。

### void *malloc(size_t s)
返回指向大小为 s 的对象空间的指针，如果请求无法满足则返回 NULL。该空间未初始化。

### void *realloc(void *p, size_t s)
将指针 p 指向的对象大小更改为 s。返回指向新空间的指针，如果请求无法满足则返回 NULL。

### void free(void *p)
释放 p 指向的空间。如果 p 为 NULL 则不执行任何操作。参数 p 必须是之前由 calloc()、malloc() 或 realloc() 分配的空间的指针。

### void abort(void)
导致程序异常终止。

### void exit(int status)
导致程序正常终止。参数 status 返回给操作环境。

### int system(char *str)
将字符串 str 传递给操作系统执行。返回值取决于实现。

### char *getenv(char *name)
返回与 name 关联的环境字符串，如果不存在该字符串则返回 NULL。

### void qsort(void *base, size_t n, size_t s, int (*cmp)(void *, void *))
将大小为 s 的对象数组 base[0] ... base[n-1] 按升序排序。它使用比较函数 cmp。

### int abs(int n)
返回整数参数 n 的绝对值。

006.6633 R441

Retzlaff, Donald Alan，
C 语言程序设计
导论 /
中央非小说类
07/16

![](img/e4ab70a55cc35b7c1f1af01627dbdb60_171_0.png)

### C 语言程序设计导论

Donald Retzlaff

Kendall Hunt 出版公司

