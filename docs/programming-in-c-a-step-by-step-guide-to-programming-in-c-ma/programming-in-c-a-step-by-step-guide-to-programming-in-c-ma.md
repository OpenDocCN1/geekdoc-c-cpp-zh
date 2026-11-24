# C 语言编程：C 语言编程循序渐进指南 掌握基础 解锁编程潜能

## 第1单元 C 语言编程简介

### 结构：

- 1.1 简介
- 学习目标
- 1.2 C 语言特性及其基本结构
- 1.3 简单 C 程序
- 1.4 常量
- 整型常量
- 实型常量
- 字符型常量
- 字符串常量
- 反斜杠字符常量
- 1.5 整数与变量的概念
- 1.6 变量命名规则及为变量赋值的规则
- 1.7 小结
- 1.8 终结问题
- 1.9 自测题答案
- 1.10 终结问题答案
- 1.11 习题

### 1.1 简介

C 是一种通用的结构化编程语言。其指令由类似代数表达式的术语组成，并辅以某些英语关键字，如 if、else、for、do 和 while。C 是 20 世纪 60 年代在剑桥大学开发的名为 B 的“基本组合编程语言”（BCPL）的后代。B 语言由 Dennis Ritchie 修改，并于 1972 年在贝尔实验室实现。这种新语言被命名为 C。由于它与 UNIX 操作系统一起开发，因此与 UNIX 有着密切的关联。这种操作系统也是在贝尔实验室开发的，几乎完全用 C 语言编写。

在 C 语言中，变量的类型决定了它可以取什么样的值。对象的类型决定了它可以拥有的值的集合以及可以对其执行什么操作。这是对类型的一种相当正式的数学定义，但它是传统的（且有意义的）。有几点需要记住：

- 1. “值的集合”是有限的。C 的 int 类型无法表示所有整数；其 float 类型无法表示所有浮点数。
- 2. 当你使用某种类型的对象（即变量）时，可能需要记住它可以取什么值以及可以对其执行什么操作。例如，有几个运算符用于操作整数的二进制（位级）表示，但这些运算符对浮点操作数没有意义，且不能应用于浮点操作数。
- 3. 在声明新变量并为其选择类型时，你需要牢记将要使用的值和操作。

本单元将通过简单示例，向你介绍 C 语言编程的各种特性、结构以及 C 程序的构建方法。

### 学习目标：
学习本单元后，你应该能够：

- 讨论 C 语言编程语言的特性
- 解释 C 程序的基本结构
- 编写简单的 C 程序
- 构建并使用常量和整数的概念
- 在 C 语言中使用变量及其声明

### 1.2 C 语言特性及其基本结构

C 语言的一个显著特点是能够编写非常简洁的源程序，这在一定程度上归功于语言中包含的大量运算符。

它拥有相对较小的指令集，尽管实际实现包括大量增强基本指令的库函数。该语言鼓励用户编写自己的额外库函数。因此，语言的特性和功能可以由用户轻松扩展。

各种大小的计算机上都有 C 编译器可用。这些编译器通常体积小巧，与其他高级语言编译的程序相比，它们生成的目标程序体积小且效率高。

C 语言的另一个重要特性是其程序具有高度可移植性，甚至比其他高级语言更强。原因在于 C 将大多数依赖计算机的特性交给其库函数处理。因此，每个版本的 C 都附带自己的一组库函数，这些函数是针对宿主计算机的特定特性编写的。

C 程序可以看作是一组称为函数的构建块。函数是一种子程序，可以包含一个或多个旨在执行特定任务的语句。编写 C 程序时，我们先创建函数，然后将它们组合在一起。C 程序可能包含图 1.1 所示的一个或多个部分。

文档部分由一组注释行组成，用于给出程序名称、作者以及程序员以后想要使用的其他详细信息。只要注释放在分隔符 /* 和 */ 之间（例如，/*this is a comment*/），注释可以出现在程序中的任何位置。此类注释有助于识别程序的主要特征或解释各种程序特征的底层逻辑。

- 文档部分
- 链接部分
- 定义部分
- 全局声明部分
- main() 函数部分 {
- 声明部分
- 可执行部分
- }
- 子程序部分
- 函数 1
- 函数 2
- .
- .
- 函数 n

### 图 1.1：C 程序中的各个部分

链接部分向编译器提供指令，以链接系统库中的函数。定义部分定义所有符号常量。

有些变量在多个函数中使用。此类变量称为 *全局* 变量，并在所有函数之外的全局声明部分中声明。

每个 C 程序必须有一个 **main** 函数部分。该部分包含两个部分：声明部分和可执行部分。声明部分声明可执行部分中使用的所有变量。可执行部分中至少有一条语句。这两个部分必须出现在开括号和闭括号（{ 和 }）之间。程序执行从开括号开始，到闭括号结束。main 函数部分的闭括号是程序的逻辑结束。声明部分和可执行部分中的所有语句都以分号 (;) 结尾。

子程序部分包含在 **main** 函数中调用的所有用户定义函数。用户定义函数通常紧跟在 **main** 函数之后，尽管它们可以按任何顺序出现。

除 **main** 函数部分外，所有部分在不需要时都可以缺失。

### 自测题

- 1. 使用 C 语言，程序员可以编写自己的库函数。
- (正确/错误)
- 2. C 是一种 ______ 级编程语言。
- 3. 文档部分包含一组 ______ 行。
- 4. 每个 C 程序必须有一个 **main**() 函数。(正确/错误)

### 1.3 简单 C 程序

让我们看下面给出的简单 C 程序：#include <stdio.h>

```
main()
{
printf("Hello, world!\n");
return 0;
}
```

如果你有一个 C 编译器，首先要做的是想办法输入这个程序，编译它，运行它，并查看其输出去了哪里。

第一行基本上是样板代码；它将出现在我们编写的几乎所有程序中。它要求将一些与“标准 I/O 库”相关的定义包含在我们的程序中；如果我们要正确调用库函数 printf，则需要这些定义。

第二行表明我们正在定义一个名为 main 的函数。大多数时候，我们可以随意命名函数，但函数名 main 是特殊的：它是程序开始运行时首先被“调用”的函数。空的一对括号表明我们的 main 函数不接受参数，也就是说，调用函数时不需要传入任何信息。

花括号 { 和 } 在 C 语言中包围一系列语句。在这里，它们包围构成 main 函数的语句列表。

下面这一行
printf("Hello, world!\n");
是程序中的第一条语句。它要求调用函数 printf；printf 是一个打印格式化输出的库函数。括号包围 **printf** 的参数列表：即传递给它并由其处理的信息。行末的分号终止该语句。

**printf** 的第一个（也是在此例中唯一的）参数是它应该打印的字符串。该字符串用双引号 ("") 括起来，由单词“Hello, world!”后跟一个特殊序列 \n 组成。在字符串中，任何以反斜杠 `\` 开头的两字符序列都表示一个特殊字符。序列 \n 表示“‘新行’字符”，它打印回车或换行，或无论需要什么来结束一行输出并移动到下一行。（此程序只打印一行输出，但终止它仍然很重要。）

**main** 函数中的第二行是
**return 0;**

一般来说，函数可以向其调用者返回一个值，**main** 也不例外。当 **main** 返回（即到达末尾并停止工作）时，程序结束，**main** 的返回值告诉操作系统（或调用该程序的任何东西，即 **main** 是其主函数的东西）程序是否成功。按照惯例，返回值 0 表示成功。

### 程序 1.1：圆的面积

下面是一个初级 C 程序，它读取圆的半径，计算面积，然后输出计算结果。

```
#include <stdio.h> /* Library file access */
/* program to calculate the area of a circle */ /* Title (Comment) */ main() /* Function heading */
{
float radius, area; /*Variable declarations */
printf("Radius=?"); /* Output statement(prompt) */
```



```c
scanf("%f", &radius); /* Input statement */
area=3.14159*radius*radius; /* Assignment statement */
printf("Area=%f",area); /* Output statement */
}
```

### 程序 1.2：打印几个数字

下面是一个用于说明简单循环的程序。

```c
#include <stdio.h>
/* print a few numbers, to illustrate a simple loop */
main()
{
int i;
for(i = 0; i < 10; i = i + 1) /* Looping statement */
printf("i is %d\n", i);
return 0;
}
```

### 程序 1.3：求两个数之和的程序

```c
#include <stdio.h>
main()
{
int i,j,k; // Defining variables
i = 6; // Assign values
j = 8;
k = i + j;
printf("sum of two numbers is %d\n", k); // Printing results
}
```

### 自测题

- 5. 调用函数时需要传递的信息是 _____。
- 6. main() 函数不返回任何值。（正确/错误）

### 1.4 常量

C 语言中的常量是指在程序执行过程中不改变的固定值。C 支持多种类型的常量，如图 1.1 所示。

- 常量
- 数值常量 字符常量
- 整型常量 实型常量 单字符常量 字符串常量

![](img/c7b2cbb2f955507c006f5e692cf7124e_9_0.png)

#### 1.4.1 整型常量

整型常量是指一串数字。整数有三种类型，即十进制、八进制和十六进制。

十进制整数由一组数字（0 到 9）组成，前面可以带可选的 – 或 + 号。

示例：12, -546, 0, 354647, +56

八进制整型常量由 0 到 7 的任意数字组合组成，并以 0 开头。

示例：045, 0, 0567

以 0x 或 0X 开头的一串数字被视为 *十六进制* 整数。它们还可以包含字母 A 到 F 或 a 到 f。字母 A 到 F 表示数字 10 到 15。

示例：0X6, 0x5B, 0Xbcd, 0X

可存储的最大整数值取决于机器。在 16 位机器上为 32767，在 32 位机器上为 2,147,483,647。在这些机器上，也可以通过在常量后附加 *限定符*（如 U、L 和 UL）来存储更大的整型常量。

示例：54637U 或 54637u（无符号整数）
65757564345UL 或 65757564345ul（无符号长整数）
7685784L 或 7685784l（长整数）

### 程序 1.1：在 16 位计算机上表示整型常量的程序

```c
/* Integer numbers on 16-bit machine */
main()
{
printf("Integer values\n\n");
printf("%d %d %d\n", 32767, 32767+1, 32767+10);
printf("\n");
printf("Long integer values\n\n");
printf("%ld %ld %ld\n", 32767L, 32767L+1L, 32767L+10L);
}
```

键入并执行上述程序，观察输出。

#### 1.4.2 实型常量

带有小数部分的数字（如 67.45）称为实型（或浮点型）常量。

示例：0.0045, -8.5, +345.678

实数也可以用指数（科学）计数法表示。一般形式为：

尾数 e 指数

尾数可以是用十进制表示法表示的实数，也可以是整数。指数是一个带有可选加号或减号的整数。分隔尾数和指数的字母 e 可以写成小写或大写。

示例：04e4, 12e-2, -1.3E-2

7500000000 可以写成 7.5E9 或 75E8。

浮点型常量通常表示为双精度数量。但是，可以使用后缀 f 或 F 强制单精度，并使用 l 或 L 进一步扩展双精度。

#### 1.4.3 字符常量

单字符常量（或简单字符常量）包含一对单引号括起来的单个字符。

示例：‘6’, ‘X’, ‘，’

字符常量具有称为 ASCII 值的整数值。例如，语句

```c
printf("%d", 'a');
```

将打印数字 97，即字母 a 的 ASCII 值。同样，语句

```c
printf("%c", 97);
```

将打印字母 a。

#### 1.4.4 字符串常量

字符串常量是一对双引号括起来的字符序列。字符可以是字母、数字、特殊字符和空格。

示例：“Hello!”, “1947”, “5 + 3”

#### 1.4.5 反斜杠字符常量

C 支持一些特殊的反斜杠字符常量，用于输出函数。表 1.1 列出了这些反斜杠字符常量。请注意，每个常量都代表一个字符，尽管它们由两个字符组成。这些字符组合称为 *转义序列*。

### 表 1.1：反斜杠字符常量

| 常量 | 含义 |
|---|---|
| '\b' | 退格 |
| '\f' | 换页 |
| '\n' | 换行 |
| '\r' | 回车 |
| '\t' | 水平制表符 |
| '\v' | 垂直制表符 |
| '\'' | 单引号 |
| '\"' | 双引号 |
| '\\' | 反斜杠 |
| '\0' | 空字符 |

### 自测题

- 7. 八进制整型常量由 ______ 到 ______ 的任意数字组合组成。
- 8. 以 0x 或 0X 开头的一串数字被视为 ______ 整数。
- 9. 字符串常量是一对双引号括起来的 ______ 序列。

### 1.5 整数和变量的概念

整数是特定机器支持的具有取值范围的整数。通常，整数占用一个字的存储空间，由于不同机器的字长不同（通常为 16 或 32 位），可存储的整数大小取决于计算机。如果使用 16 位字长，整数值的大小限制在 -32768 到 +32767 的范围内（即 -2^15 到 +2^15 - 1）。有符号整数使用 1 位表示符号，15 位表示数字的大小。同样，32 位字长可以存储从 -2,147,483,648 到 2,147,483,647 的整数。

为了对数字范围和存储空间进行一定控制，C 语言有三类整数存储，即 **短整型（short int）**、**整型（int）** 和 **长整型（long int）**，均有有符号和无符号两种形式。例如，**短整型（short int）** 表示相当小的整数值，所需存储空间仅为常规 **整型（int）** 一半。有符号整数使用 1 位表示符号，15 位表示数字的大小，因此，对于 16 位机器，无符号整数的范围将是 0 到 65,535。我们声明长整型和无符号整型以扩大取值范围。在整数上使用限定符 signed 是可选的，因为默认声明假设为有符号数。表 1.2 显示了在 16 位机器上允许的基本类型和限定符的所有组合及其大小和范围。

### 表 1.2：基本类型、限定符及其大小

| 类型 | 大小（位） | 范围 |
|---|---|---|
| int 或 signed int | 16 | -32,768 到 32,767 |
| unsigned int | 16 | 0 到 65535 |
| short int 或 signed short int | 8 | -128 到 127 |
| unsigned short int | 8 | 0 到 255 |
| long int 或 signed long int | 32 | -2,147,483,648 到 2,147,483,647 |
| unsigned long int | 32 | 0 到 4,294,967,295 |

非正式地说，变量（也称为对象）是存储值的地方，以便你可以明确地引用它。变量需要一个名称。你可以把程序中的变量想象成一组盒子，每个盒子上贴有名称标签；你可以想象，将值存储“在”变量中，相当于将值写在一张纸条上并放入盒子中。

现在让我们看看如何声明整数和变量。声明告诉编译器你将在程序中使用的变量的名称和类型。在最简单的形式中，声明由类型、变量名和一个终止分号组成：

```c
int i;
```

上述语句声明了一个整型变量 i。

```c
long int i1, i2;
```

我们也可以在一个声明中声明多个相同类型的变量，如上所示，用逗号分隔。

声明的位置很重要。你不能随意放置它们（即它们不能与程序中的其他语句交错）。它们必须放在函数的开头，或放在由花括号括起来的语句块的开头，或放在任何函数之外。此外，声明的位置及其存储类控制着其可见性和生存期的几个方面，我们将在后面看到。

你可能会问，为什么变量必须在使用前声明。有两个原因：

- 1. 这在某种程度上使编译器更容易；它立即知道要分配什么类型的存储以及发出什么代码来存储和操作每个变量；它不必试图猜测程序员的意图。
- 2. 这对程序员施加了一点有用的纪律：你不能随意引入变量；你必须足够思考它们，为它们选择适当的类型。（编译器的错误消息告诉你，你显然忘记声明一个变量，它们既常常有帮助，也常常令人讨厌：当它们告诉你拼错了变量名，或者忘记思考如何使用它时，它们是有帮助的。）

大多数时候，建议每行写一个声明。在大多数情况下，编译器不关心声明的顺序。你可以按字母顺序排列声明，也可以按使用顺序排列，或者将相关声明放在一起。将相同类型的所有变量收集在同一行中，本质上是按类型排序声明，这不是一个非常有用的顺序（它只比随机顺序稍微有用一点）。

变量的声明也可以包含一个初始值。这个初始化器由一个等号和一个表达式组成，通常是一个单一常量：



```
int i = 1;
int i1 = 10, i2 = 20;
```

### Self Assessment Questions

- 10. The size of the Integers in C language is same in all the machines. (True/False)
- 11. A ______ is a place where we can store values.
- 12. Size of int is ______ bits.
- 13. Which of the following tells the compiler the name and type of a variable you'll be using in your program? (declaration)
- (a) declaration
- (b) variables
- (c) integers
- (d) assignments
- 14. The ______ consists of an equal sign and an expression, which is usually a single constant. (initializer)
- 15. A single declaration statement can contain variables of different types. (True/False)

### 1.6 Rules for naming Variables and assigning values to variables

Within limits, you can give your variables and functions any names you want. These names (the formal term is “identifiers”) consist of letters, numbers, and underscores. For our purposes, names must begin with a letter. Theoretically, names can be as long as you want, but extremely long ones get tedious to type after a while, and the compiler is not required to keep track of extremely long ones perfectly. (What this means is that if you were to name a variable, say, supercalafragalisticespialidocious, the compiler might get lazy and pretend that you’d named it super calafragalisticespialidocio, such that if you later misspelled it supercalafragalisticespialidociouz, the compiler wouldn’t catch your mistake. Nor would the compiler necessarily be able to tell the difference if for some perverse reason you deliberately declared a second variable named supercalafragalisticexpialidociouz.)

The capitalization of names in C is significant: the variable names variable, Variable, and VARIABLE (as well as silly combinations like variAble) are all distinct.

A final restriction on names is that you may not use keywords (the words such as int and for which are part of the syntax of the language) as the names of variables or functions (or as identifiers of any kind).

Now let us see how you can assign values to variables. The assignment operator = assigns a value to a variable. For example,

```
x = 1;
```

sets x to 1, and

```
a = b;
```

sets a to whatever b's value is. The expression

```
i = i + 1;
```

is, as we've mentioned elsewhere, the standard programming idiom for increasing a variable's value by 1: this expression takes i's old value, adds 1 to it, and stores it back into i. (C provides several “shortcut” operators for modifying variables in this and similar ways, which we'll meet later.)

We've called the = sign the “assignment operator” and referred to “assignment expressions” because, in fact, = is an operator just like + or -. C does not have “assignment statements”; instead, an assignment like a = b is an expression and can be used wherever any expression can appear. Since it's an expression, the assignment a = b has a value, namely, the same value that's assigned to a. This value can then be used in a larger expression; for example, we might write

```
c = a = b;
```

### Which is equivalent to?

```
c = (a = b);
```

and assigns b's value to both a and c. (The assignment operator, therefore, groups from right to left.) Later we'll see other circumstances in which it can be useful to use the value of an assignment expression.

It's usually a matter of style whether you initialize a variable with an initializer in its declaration or with an assignment expression near where you first use it. That is, there's no particular difference between

```
int a = 10;
```

and

```
int a;
```

```
/* later... */
```

```
a = 10;
```

### Self Assessment Questions

- 16. In C, variable names are case sensitive. (True/False)
- 17. A variable name in C consists of letters, numbers and ______.

### 1.7 Summary

C is a general-purpose, structured programming language. Its instructions consist of terms that resemble algebraic expressions, augmented by certain English keywords such as if, else, for, do and while. C is characterized by the ability to write very concise source programs, due in part to the large number of operators included within the language.

Every C program consists of one or more functions, one of which must be called **main**. The program will always begin by executing the **main** function. Additional function definitions may precede or follow **main**.

Integers are whole numbers with a range of values supported by a particular machine. Generally, integers occupy one word of storage, and since the word sizes of machines vary (typically, 16 or 32 bits) the size of an integer that can be stored depends on the computer. A *variable* (also called an *object*) is a place where you can store a value. A *declaration* tells the compiler the name and type of a variable you'll be using in your program. The assignment operator = assigns a value to a variable.

### 1.8 Terminal Questions

- 1. Explain the history of C language.
- 2. What are the advantages of C language?
- 3. What are the major components of a C program?
- 4. What significance is attached to the function **main**?
- 5. What are arguments? Where do arguments appear within a C program?
- 6. Distinguish between signed and unsigned integers.
- 7. What are the components of declaration statement?
- 8. State the rules for naming a variable in C.
- 9. What is assignment operator and what are its uses?

### 1.9 Answers to Self Assessment Questions

- 1. True
- 2. High
- 3. Comment
- 4. True
- 5. Arguments
- 6. False
- 7. (0, 7)
- 8. Hexadecimal
- 9. characters
- 10. False
- 11. Variable
- 12. 16
- 13. (a) declaration
- 14. initializer
- 15. False
- 16. True
- 17. Underscores

### 1.10 Answers to Terminal Questions

- 1. C was developed by Dennis Ritchie and came after B in the year 1972. (Refer Section 1.1 for more details)
- 2. C is fast, efficient and structured. (Refer to section 1.2 for more details)
- 3. Documentation section, Link section, Definition section, Global declaration section, main() function section, Subprogram section
- 4. main() is the function that will be “called” first when our program starts running.
- 5. The arguments are symbols that represent information being passed between the function and other parts of the program. They appear in the function heading.
- 6. A signed integer uses one bit for sign and remaining bits for the magnitude of the number, whereas an unsigned integer uses all the bits to represent magnitude.
- 7. A declaration consists of the type, the name of the variable, and a terminating semicolon.
- 8. Variables (the formal term is “identifiers”) consist of letters, numbers, and underscores. The capitalization of names in C is significant. You may not use keywords (the words such as int and for which are part of the syntax of the language) as the names of variables or functions (or as identifiers of any kind).
- 9. The assignment operator (=) assigns a value to a variable.

### 1.11 Exercises

- 1. Explain the basic structure of a C program with an example.
- 2. What are the different steps in executing a C program?
- 3. Write a C program to convert Celsius to Fahrenheit and vice versa.
- 4. Write a program in C to add, subtract, multiply any 3 numbers.

## Unit 2 Operators and Expressions

- Structure:
- 2.1 Introduction
- Objectives
- 2.2 Arithmetic Operators
- 2.3 Unary Operators
- 2.4 Relational and Logical Operators
- 2.5 The Conditional Operator
- 2.6 Library Functions
- 2.7 Bitwise Operators
- 2.8 The Increment and Decrement Operators
- 2.9 The Size of Operator
- 2.10 Precedence of operators
- 2.11 Summary
- 2.12 Terminal Questions
- 2.13 Answers to Self Assessment Questions
- 2.14 Answers to Terminal Questions
- 2.15 Exercises

### 2.1 Introduction

In the previous unit, you learned about the various features and structure of C programs. You also learned how the variables in C are declared. In this unit, you will learn about the operators that are available in C and how the expressions can be formed to get the solutions of any problems.

C supports a rich set of operators. An operator is a symbol that tells the computer to perform certain mathematical or logical manipulations. Operators are used in programs to manipulate data and variables. They usually form a part of the mathematical or logical expressions.

C operator can be classified into a number of categories. They include:

- 1. Arithmetic operators
- 2. Unary operator
- 3. Relational operators
- 4. Logical operators
- 5. Conditional operator
- 6. Bitwise operators
- 7. Increment and Decrement operators

- **Objectives:**
- After studying this subject, you should be able to: explain different categories of operators
- use operators on many operands
- distinguish precedence and associativity of operators explain library functions and their use
- write small programs using different types of operators





### 2.2 算术运算符

用于执行算术运算的基本运算符在许多计算机语言中都是相同的：

- + 加法
- - 减法
- * 乘法
- / 除法
- % 取模（余数）

- 运算符可以用于两种方式：相减两个数字（如 a - b），或对一个数字取负（如 -a + b 或 a + -b）。

当应用于整数时，除法运算符 / 会丢弃任何余数，因此 1 / 2 是 0，7 / 4 是 1。但当任一操作数是浮点数量（实数）时，除法运算符会产生浮点结果，可能带有非零的小数部分。因此 1 / 2.0 是 0.5，7.0 / 4.0 是 1.75。取模运算符 % 在两个整数相除时给出余数：1 % 2 是 1；7 % 4 是 3。（取模运算符只能应用于整数。）

你可能还会好奇的一个额外算术运算是乘方。有些语言有乘方运算符（通常是 ^ 或 **），但 C 没有。（要对一个数求平方或立方，只需将其乘以它自身即可。）

乘法、除法和取模都比加法和减法具有更高的优先级。“优先级”一词指的是运算符与其操作数（即它们作用的对象）绑定的“紧密”程度。在数学中，乘法的优先级高于加法，因此 1 + 2 * 3 是 7，而不是 9。换句话说，1 + 2 * 3 等价于 1 + (2 * 3)。C 语言也是如此。

所有这些运算符都从左到右“结合”，这意味着当两个或多个运算符具有相同的优先级并在表达式中相邻出现时，求值在概念上从左到右进行。例如，1 - 2 - 3 等价于 (1 - 2) - 3，结果为 -4，而不是 +2。（“结合”有时也称为结合性，尽管该术语在编程中的用法与数学中略有不同。并非所有 C 运算符都从左到右结合；少数几个从右到左结合。）

每当默认优先级或结合性无法给你想要的分组时，你始终可以使用显式括号。例如，如果你想先将 1 加到 2，然后将结果乘以 3，可以写成 (1 + 2) * 3。

### 程序 2.1：展示使用整数算术将给定天数转换为月和天的程序。

```c
/* Program to convert days to months and days */
main()
{
int months, days;
printf("Enter days\n");
scanf("%d",&days);
months=days/30;
days=days%30;
printf("Months=%d Days=%d",months,days);
}
```

### 自测题

- 1. 算术表达式 14 % 3 + 7 % 2 的值是多少 (a)1 (b) 2 (c)3 (d)4
- 2. ________ 运算符只能应用于整数。

### 2.3 一元运算符

一元运算符作用于单个操作数以产生一个新值。

### 一元负号

最著名的一元运算符是负号，即减号位于常量、变量或表达式之前。在 C 语言中，所有数值常数都是正数。因此，负数实际上是一个由一元负号前置的正常数，例如：

```
-3
```

### 2.4 关系和逻辑运算符

像这样的 if 语句
```c
if(x > max)
    max = x;
```
也许看似简单。在概念上，我们说它检查条件 x > max 是“真”还是“假”。然而，C 语言对“真”和“假”概念的底层机制值得一些解释。我们需要了解真和假值是如何表示的，以及像 if 这样的语句如何解释它们。

就 C 语言而言，真/假条件可以表示为整数。（整数可以表示许多值；这里我们只关心两个值：“真”和“假”。仅涉及两个值的数学研究称为布尔代数，以完善这一研究的数学家乔治·布尔命名。）在 C 语言中，“假”由值 0（零）表示，“真”由任何非零值表示。由于有许多非零值（对于 int 类型的值至少有 65,534 个），当我们需要为“真”选择一个特定值时，我们会选择 1。

关系运算符，例如 <、<=、> 和 >=，实际上是运算符，就像 +、-、* 和 / 一样。关系运算符获取两个值，查看它们，并根据被测试的关系是真还是假“返回”值 1 或 0。C 语言中的完整关系运算符集如下：

- - < 小于
- - <= 小于或等于
- - > 大于
- - >= 大于或等于
- - == 等于
- - != 不等于

例如，1 < 2 为真(1)，3 > 4 为假(0)，5 == 5 为真(1)，6 != 6 为假(0)。

等性测试运算符是 ==，而不是单个 =（后者是赋值）。如果你意外地写成 if(a = 0)（你很可能会在某个时刻这么做；每个人都会犯这个错误），它不会测试 a 是否为零，正如你可能本意的那样。相反，它会将 0 赋值给 a，然后如果 a 非零，就执行 if 语句的“真”分支。但 a 刚刚被赋值为 0，因此“真”分支永远不会被执行！（调试时这可能会让你抓狂——你本想在 a 为 0 时做某事，测试后 a 为 0，无论它本应不应如此，但“真”分支仍然不会被执行。）

关系运算符适用于任意数字并生成真/假值。你也可以使用布尔运算符（也称为逻辑运算符）来组合真/假值，它们以真/假值作为操作数并计算新的真/假值。三个布尔运算符是：

- && 与
- || 或
- !非（获取一个操作数，“一元”）

&&（“与”）运算符获取两个真/假值，如果两个操作数都为真（即左侧为真 **且** 右侧为真），则产生真 (1) 结果。||（“或”）运算符获取两个真/假值，如果任一操作数为真，则产生真 (1) 结果。!（“非”）运算符获取一个单一的真/假值并对其取反，将假变为真，将真变为假（0 变为 1，非零变为 0）。当我们想要测试多个条件并做出决策时，会使用逻辑运算符 && 和 ||。

例如，要测试变量 i 是否介于 1 和 10 之间，你可以使用

```c
if(1 < i && i < 10)
```

...

在这里，我们将关系“i 介于 1 和 10 之间”表达为“1 小于 i **且** i 小于 10。”

理解为什么更明显的表达式 if(1 < i < 10) /* 错误 */ 不会工作很重要。表达式 1 < i < 10 由编译器解析，类似于 1 + i + 10。表达式 1 + i + 10 解析为 (1 + i) + 10，意思是“将 1 加到 i，然后将结果加到 10。”同样，表达式 1 < i < 10 解析为 (1 < i) < 10，意思是“看看 1 是否小于 i，然后看看结果是否小于 10。”但在这种情况下，“结果”是 1 或 0，取决于 i 是否大于 1。由于 0 和 1 都小于 10，表达式 1 < i < 10 在 C 语言中始终为真，无论 i 的值如何！

关系和布尔表达式通常用于 if 语句等上下文中，其中某事将根据某个条件执行或不执行。在这些情况下，实际检查的是表示条件的表达式是否具有零或非零值。只要表达式是关系或布尔表达式，解释就是我们想要的。例如，当我们写
```c
if(x > max)
```
时，> 运算符如果 x 大于 max 则产生 1，否则产生 0。if 语句将 0 解释为假，将 1（或任何非零值）解释为真。

但如果表达式不是关系或布尔表达式呢？就 C 语言而言，控制表达式（如 if 这样的条件语句）实际上可以是任何表达式：它不必“看起来像”布尔表达式；它不必包含关系或逻辑运算符。C 语言关注的一切（在评估 if 语句，或任何其他需要真/假值的地方）是表达式是否求值为 0 或非零。例如，如果你有一个变量 x，并且想在 x 非零时做某事，可以写成
```c
if(x)
```
语句

如果 x 非零，则该语句将被执行（因为非零意味着“真”）。

这种可能性（if 语句的控制表达式不必“看起来像”布尔表达式）既有用又可能令人困惑。当你有一个“概念上是布尔”的变量或函数时，这很有用，也就是说，你认为它持有真或假值（实际上是非零或零）的变量或函数。例如，如果你有一个变量



verbose which contains a nonzero value when your program should run in verbose mode and zero when it should be quiet, you can write things like if(verbose)

```
printf("Starting first pass\n");
```

and this code is both legal and readable, besides which it does what you want. The standard library contains a function isupper() which tests whether a character is an upper-case letter, so if c is a character, you might write if(isupper(c))

...

Both of these examples (verbose and isupper()) are useful and readable. However, you will eventually come across code like

```
if(n)
```

```
average = sum / n;
```

where n is just a number. Here, the programmer wants to compute the average only if n is nonzero (otherwise, of course, the code would divide by 0), and the code works, because, in the context of the if statement, the trivial expression n is (as always) interpreted as “true” if it is nonzero, and “false” if it is zero.

“Coding shortcuts” like these can seem cryptic, but they're also quite common, so you'll need to be able to recognize them even if you don't choose to write them in your own code. Whenever you see code like if(x)

```
or
```

```
if(f())
```

where x or f() do not have obvious “Boolean” names, you can read them as “if x is nonzero” or “if f() returns nonzero.”

### Self Assessment Questions

3. The logical operators ________ and ________ are used when we want to test more than one condition and make decisions.

4. State whether the following statement is correct or not. (Correct/Incorrect)
if(a<4<c)
b=c;

### 2.5 The Conditional Operator

The Conditional operator (ternary operator) pair “?:” is available in C to construct conditional expressions of the form
expr1?expr2:expr3
where expr1, expr2 and expr3 are expressions.

The operator ? : works as follows: expr1 is evaluated first. If it is nonzero(true), then the expression expr2 is evaluated
and becomes the value of the expression. If expr1 is false, expr3 is evaluated and its value becomes the value of the
expression. For example, consider the following statements:

```
a=100;
b=200;
c=(a>b)?a:b;
```

In this example, c will be assigned the value of b. This can be achieved using the if..else statements as follows:

```
if(a>b)
c=a;
else
c=b;
```

### 2.6 Library Functions

The C language is accompanied by a number of library functions or built in functions that carry out various commonly used operations or calculations. There are library functions that carry out standard input/output operations, functions that perform operations on characters, functions that perform operations on strings and functions that carry out various mathematical calculations.

Functionally similar library functions are usually grouped together as object programs in separate library files.
A library function is accessed simply by writing the function name, followed by a list of arguments that represent information being passed to the function. A function that returns a data item can appear anywhere within an expression in place of a constant or an identifier. A function that carries out operations on data items but does not return anything can be accessed simply by writing the function name.

A typical set of library functions will include a large number of functions that are common to most C compilers, such as those shown in table 2.1.

### Table 2.1

| Function | Purpose |
|----------|---------|
| abs(i) | Return the absolute value of i (i is integer) |
| ceil(d) | Round up to the next integer value (the smallest integer that is greater than or equal to d) |
| cos(d) | Return the cosine of d |
| exp(d) | Raise e to the power d (e=Napierian constant) |
| fabs(d) | Return the absolute value of d (d is double) |
| floor(d) | Round down to the next integer value (the largest integer that does not exceed d) |
| getchar() | Enter a character from the standard input device |
| log(d) | Return the natural logarithm of d |
| pow(d1,d2) | Return d1 raised to the power d2 |
| putchar(c) | Send a character to the standard output device |
| rand() | Return a random positive integer |
| sin(d) | Return sine of d |
| sqrt(d) | Return the square root of d |
| tan(d) | Return the tangent of d |
| toascii(c) | Convert value of argument to ASCII |
| tolower(c) | Convert letter to lowercase |
| toupper(c) | Convert letter to uppercase |

### Program 2.2: Program to convert lowercase to uppercase

```c
#include <stdio.h> /* Input/Output functions are available in stdio.h */
#include <ctype.h> /* Character functions are available in the file ctype.h */
main()
/* read a lowercase character and print its uppercase equivalent */ {
int lower, upper;
lower=getchar();
upper=toupper(lower);
putchar(upper);
}
```

### Program 2.3: Program to illustrate the use of library functions

```c
#include <stdio.h>
#include <ctype.h>
#include <math.h> /* Mathematical functions are available in math.h */
main()
{
int i=-10, e=2, d=10;
float rad=1.57;
double d1=2.0, d2=3.0;
printf("%d\n", abs(i));
printf("%f\n", sin(rad));
printf("%f\n", cos(rad));
printf("%f\n", exp(e));
printf("%d\n", log(d));
printf("%f\n", pow(d1,d2));
}
```

Execute the above program and observe the result

### Self Assessment Questions

5. ______________ are built-in functions that carry out various commonly used operations or calculations

6. Fill in the blanks as indicated by alphabets. The value of (a) floor(5.8), (b) floor(-5.8), (c) ceil(5.8) and (d) ceil(-5.8) are ______ (a) ____, ____ (b) ____, ____ (c) ____ and ____ (d) ____ respectively.

### 2.7 Bitwise Operators

The bitwise operators &, |, ^, and ~ operate on integers thought of as binary numbers or strings of bits. The & operator is bitwise AND, the | operator is bitwise OR, the ^ operator is bitwise exclusive-OR (XOR), and the ~ operator is a bitwise negation or complement. (&, |, and ^ are “binary” in that they take two operands; ~ is unary.) These operators let you work with the individual bits of a variable; one common use is to treat an integer as a set of single-bit flags. You might define the 3rd bit as the “verbose” flag bit by defining

```
#define VERBOSE 4
```

Then you can “turn the verbose bit on” in an integer variable flags by executing

```
flags = flags | VERBOSE;
```

and turn it off with

```
flags = flags & ~VERBOSE;
```

and test whether it’s set with

```
if(flags & VERBOSE)
```

The left-shift and right-shift operators << and >> let you shift an integer left or right by some number of bit positions; for example, value << 2 shifts value left by two bits.

The comma operator can be used to link the related expressions together. The expressions are executed one after the other. The most common use for comma operators is when you want multiple variables controlling a for loop, for example:
for(i = 0, j = 10; i < j; i++, j--)

### Self Assessment Questions

7. __________ let you work with the individual bits of a variable;
one common use is to treat an integer as a set of single-bit flags.

8. Fill in the blanks as indicated by alphabets. If flag1 = 5,
flag2 = 8, then (a) flag1&flag2, (b) flag1|flag2, (c) ~flag1 and (d) flag1^flag2 is computed to be ____ (a) ____, ____ (b)
____, ____ (c) ____
and ____ (d) ____ respectively.

### 2.8 Increment and Decrement Operators

When we want to add or subtract constant 1 to a variable, C provides a set of shortcuts: the autoincrement and autodecrement operators. In their simplest forms, they look like this:

- ++i add 1 to i
- --j subtract 1 from j

These correspond to the forms i = i + 1 and j = j - 1. They are also equivalent to the short hand forms i+=1 and j-=1. C has a set of ‘shorthand’ assignment operators of the form:

v op=exp;
where v is a variable, exp is an expression and op is a C binary arithmetic operator.

### The assignment statement

v op=exp;
is equivalent to
v = v op(exp);

### Example:

x+=y+1;
This is same as the statement
x=x+(y+1);

The ++ and -- operators apply to one operand (they're unary operators). The expression ++i adds 1 to i, and stores the incremented result back in i. This means that these operators don't just compute new values; they also modify the value of some variable. (They share this property -- modifying some variable -- with the assignment operators; we can say that these operators all have side effects. That is, they have some effect, on the side, other than just computing a new value.)

The incremented (or decremented) result is also made available to the rest of the expression, so an expression like
k = 2 * ++i

means “add one to i, store the result back in i, multiply it by 2, and store that result in k.” (This is a pretty meaningless expression; our actual uses of ++ later will make more sense.)

Both the ++ and -- operators have an unusual property: they can be used in two ways, depending on whether they are written to the left or the right of the variable they're operating on. In either case, they increment or decrement



它们正在操作的变量；区别在于旧值还是新值被“返回”给周围表达式。*前缀*形式 ++i 递增 i 并返回递增后的值。*后缀*形式 i++ 递增 i，但返回*先前*的、未递增的值。稍微改写一下我们之前的示例，表达式 k = 2 * i++

意思是“取 i 的旧值并将其乘以 2，递增 i，将乘法结果存储在 k 中。”

++ 和 -- 的前缀和后缀形式之间的区别起初可能显得牵强，但一旦我们开始在更现实的场景中使用这些运算符，它就会变得更有意义。

例如，

```
a[i] = c;
i = i + 1;
```

使用 ++ 运算符，我们可以简单地写成

```
a[i++] = c;
```

我们希望在决定存储到数组的哪个元素*之后*递增 i，因此后缀形式 i++ 是合适的。

请注意，++ 和 -- 运算符只能应用于变量（或其他“容器”，例如 a[i]）。说诸如

```
1++
or
(2+3)++
```

之类的话是没有意义的。

++ 运算符不仅仅意味着“加一”；它意味着“向变量*加一*”或“使变量的值比之前多一”。但是 (1 + 2) 不是变量，它是表达式；因此 ++ 没有地方来存储递增后的结果。

另一个不幸的例子是

```
i = i++;
```

一些困惑的程序员有时会这样写，presumably 是因为他们想确保 i 被

递增 1。但是 i++ 单独使用就足以将 i 递增 1；对 i 的额外（显式）赋值是不必要的，而且实际上适得其反、毫无意义且不正确。如果你想递增 i（即，向其加一，并将结果存回 i），可以使用

```
i = i + 1;
```

```
i += 1;
```

```
++i;
```

```
i++;
```

在最后这个示例中，使用 ++i 还是 i++ 都无关紧要？请记住，两种形式之间的区别在于传递给周围表达式的值（旧值或新值）。如果没有周围表达式，如果 ++i 或 i++ 单独出现，只为了递增 i 而不做其他事情，你可以使用任一形式；没有区别。（表达式“单独出现”、“没有周围表达式”的两种方式是：作为以分号结尾的表达式语句，如上所示，或者作为 for 循环的控制表达式之一。）例如，两个循环

```
for(i = 0; i < 10; ++i)
printf("%d\n", i);
```

和

```
for(i = 0; i < 10; i++)
printf("%d\n", i);
```

的行为完全相同，产生完全相同的结果。（在实际代码中，后缀递增可能更常见，尽管前缀肯定也有其用途。）

## 自评问题

- 9. 递增和递减运算符是二元运算符。（正确/错误）
- 10. 递增 i 的前缀形式是 ______，而递增 i 的后缀形式是 ______。

### 2.9 sizeof 运算符

sizeof 是一个编译时运算符，当与操作数一起使用时，它返回操作数占用的字节数。操作数可以是变量、常量或数据类型限定符。

### 示例

```
m=sizeof(sum);
n=sizeof(long int);
k=sizeof(235L);
```

sizeof 运算符通常用于确定数组和结构的长度，当程序员不知道它们的大小时。它还用于在程序执行期间动态地为变量分配内存空间。

### 程序 2.4：说明 sizeof 运算符用法的程序

```
#include<stdio.h>
main()
{
int i=10;
printf("integer: %d\n", sizeof(i));
}
```

上述程序可能生成以下输出：

integer: 2

因此我们看到，这个版本的 C 为每个整数量分配 2 个字节。

### 程序 2.5：说明算术运算符的程序

```
#include<stdio.h>
main()
{
int a, b, c, d;
a=10;
b=15;
c=++a-b;
printf("a=%d b=%d c=%d\n", a, b, c);
d=b++ + a;
printf("a=%d b=%d d=%d\n", a, b, d);
printf("a/b=%d\n", a/b);
printf("a%b=%d\n", a%b);
printf("a*=b=%d\n", a*=b);
printf("%d\n", (c>d)?1:0);
printf("%d\n", (c<d)?1:0);
}
```

执行上述程序并观察结果。

### 2.10 运算符优先级

C 运算符的优先级决定了表达式内求值的顺序。此处介绍的运算符优先级在表 2.2 中总结。最高优先级的运算符排在前面。

### 运算符和结合性

| 运算符 | 结合性 |
|-----------|---------------|
| `() -> .` | 从左到右 |
| `! ~ - + ++ -- & *` | 从右到左 |
| `*/ %` | 从左到右 |
| `+ -` | 从左到右 |
| `< <= > >=` | 从左到右 |
| `== !=` | 从左到右 |
| `&` | 从左到右 |
| `|` | 从左到右 |
| `&&` | 从左到右 |
| `||` | 从右到左 |
| `= *= /= %= += -=` | 从右到左 |

表 2.2

### 程序 2.6：说明表达式求值的程序

```
#include<stdio.h>
main()
/* Evaluation of expressions */
{
float a, b, c, x, y, z;
a=20;
b=2;
c=-23;
x = a + b / (3 + c * 4 - 1);
y = a - b / (3 + c) * (4 - 1);
z = a - ( b / (3 + c) * 2 ) - 1;
printf( "x=%f\n", x);
printf( "y=%f\n", y);
printf( "z=%f\n", z);
}
```

执行上述程序并观察结果。

### 程序 2.7：将秒转换为分钟和秒的程序

```
#include <stdio.h>
#define SEC_PER_MIN 60 // seconds in a minute
int main(void)
{
int sec, min, left;

printf("Convert seconds to minutes and seconds!\n"); printf("Enter the number of seconds you wish to convert.\n");
scanf("%d", &sec); /* number of seconds is read in */
min = sec / SEC_PER_MIN; /* truncated number of minutes */
left = sec % SEC_PER_MIN; /* number of seconds left over */
printf("%d seconds is %d minutes, %d seconds.\n", sec, min, left);
return 0;
}
```

### 2.11 总结

C 支持一组丰富的运算符。运算符是一个符号，告诉计算机执行某些数学或逻辑操作。运算符在程序中用于操作数据和变量。二元运算符作用于两个操作数。一元运算符作用于单个操作数以产生新值。乘法、除法和取模的优先级都高于加法和减法。关系表达式和布尔表达式通常用于 if 语句等上下文中，其中根据某个条件决定是否执行某项操作。C 语言附带许多库函数或内置函数，用于执行各种常用操作或计算。

**sizeof** 运算符通常用于确定数组和结构的长度，当程序员不知道它们的大小时。它还用于在程序执行期间动态地为变量分配内存空间。结合性是同一优先级组内连续操作的执行顺序。

### 2.12 章末问题

- 1. 如果 i=10 且 j=12，执行以下程序段后 c 和 d 的值是多少：

```
i++;
c=j++ + i;
d=++i + j++;
```

- 2. 假设 x、y 和 z 是已分别赋值为 2、3 和 4 的整数变量。求值以下表达式并确定 x 的值。

```
x *= -2 * (y + z) / 3
```

- 3. 假设 i 是值为 7 的整数变量，c 是表示字符 'w' 的字符变量，求值以下逻辑表达式：

```
(i>=6) && (c=='w')
```

- 4. 假设 i 是值为 7 的整数变量，f 是值为 8.5 的浮点变量。求值以下表达式：

```
(i + f) %4
```

- 5. 什么是结合性？

### 2.13 自评问题答案

- 1. 3
- 2. %（取模）
- 3. &&, ||
- 4. 不正确
- 5. 库函数
- 6. (a) 5, (b) -6, (c) 6, (d) -5
- 7. 位运算符
- 8. (a) 0, (b) 13, (c) 10, (d) 13
- 9. 错误
- 10. ++i, i++

### 2.14 章末问题答案

- 1. c=23 且 d=25
- 2.
- 3. true
- 4. 给定表达式无效，因为浮点变量不能用于取模运算。
- 5. 结合性是同一优先级组内连续操作的执行顺序。

### 2.15 练习

- 1. 假设 a=3、b=5、c=8 和 d=4，给出以下内容的输出：a) x=a*b-c/d+4 b) z=a-b/d*c+10
- 2. 假设 i=5、j=8、k=10，那么，以下内容的输出是什么：a) x=a++ - -j b) y=k++ + *j—
- 3. 运算符的优先级是什么？如何使用优先级来求值表达式？
- 4. 假设 a=7、b=11，找出以下内容的输出：a) x=(a>b)?b:a b) x=(a<b)?a:b
- 5. 结合合适的示例解释位运算符的用法。





## 第3单元 数据类型与输入/输出运算符

### 结构：

- 3.1 简介
- 学习目标
- 3.2 浮点数
- 整数与浮点数的相互转换 混合模式表达式
- 3.3 类型转换运算符
- 3.4 字符类型
- 3.5 关键字
- 3.6 字符输入与输出
- 3.7 格式化输入与输出
- 3.8 gets() 和 puts() 函数
- 3.9 交互式编程
- 3.10 小结
- 3.11 章末问题
- 3.12 自测题答案
- 3.13 章末问题答案
- 3.14 练习

### 3.1 简介

在上一单元中，你学习了 C 编程语言支持的运算符。你还学习了运算符如何用于 C 程序的表达式中。在本单元中，你将学习 C 中支持的数据类型。你还将学习输入/输出运算符，这使得 C 成为最高效、最强大的编程语言。整数是基本数据类型之一。所有 C 编译器都支持四种基本数据类型，即整型（int）、字符型（char）、浮点型（float）和双精度浮点型（double）。与整型一样，其他数据类型也提供扩展数据类型，如长双精度型（long double）和有符号字符型（signed char）。

C 支持一组丰富的运算符。我们已经使用过其中几个，例如 =、+、-、*、/ 和 %。运算符是一个符号，用于指示计算机执行特定的数学或逻辑操作。运算符在程序中用于操作数据和变量。它们通常构成数学或逻辑表达式的一部分。可以在算术表达式中组合不同数据类型的操作数。此类表达式称为混合模式算术表达式。

C 语言附带了一些库函数来处理输入/输出（I/O）操作。在本单元中，我们将使用六个 I/O 函数：getchar()、putchar()、scanf()、printf()、gets() 和 puts()。这些函数用于在计算机与标准输入/输出设备之间传输信息。在整个课程中，我们假设键盘是标准输入设备，用户屏幕是标准输出设备。前两个函数 getchar() 和 putchar() 允许单个字符传入和传出计算机；函数 scanf() 和 printf() 允许传输单个字符、数值和字符串；函数 gets() 和 puts() 便于字符串的输入和输出。这些函数可以通过在程序中包含头文件 stdio.h 来访问。

### 学习目标：

学习本单元后，你应该能够：

- 在 C 中应用实数和字符的概念
- 组合不同的数据类型并形成更复杂的算术表达式
- 在计算机与 I/O 设备之间传输字符、数值和字符串
- 使用 I/O 函数编写程序来处理单个字符、数值和字符串

### 3.2 浮点数

浮点数（或实数）在所有 16 位和 32 位机器上占用 32 位存储，精度为 6 位数字。在 C 中，浮点数由关键字 **浮点型（float）** 定义。当 **浮点型（float）** 数提供的精度不足时，可以使用类型 **双精度型（double）** 来定义数字。**双精度型（double）** 数据类型的数字使用 64 位，精度为 14 位数字。这些称为双精度数字。为了进一步扩展精度，可以使用 **长双精度型（long double）**，它使用 80 位。表 3.1 显示了 16 位机器上所有允许的浮点数及其限定符组合，以及它们的大小和范围。

表 3.1：16 位机器上浮点数及其限定符的大小和范围。

| 类型 | 大小（位） | 范围 |
|---|---|---|
| 浮点型 | 32 | 3.4E-38 到 3.4E+38 |
| 双精度型 | 64 | 1.7E-308 到 1.7E+308 |
| 长双精度型 | 80 | 3.4E-4932 到 1.1E+4932 |

### 程序 3.1：以下程序说明了各种类型变量的典型声明、赋值和存储值。

```
main()
{
/* .....DECLARATIONS..................*/
float x, p;
double y, q;
unsigned k;
/* .....DECLARATIONS AND ASSIGNMENTS.....*/
int m=54321;
long int n=1234567890;
/* .....ASSIGNMENTS.....*/
x = 1.234567890000;
y = 9.87654321;
k = 54321;
p=q=1.0;
/* .....PRINTING.....*/
printf("m=%d\n",m);
printf("n=%ld\n",n);
printf("x=%-.12lf\n",x);
printf("x=%f\n",x);
printf("y=%-.12lf\n",y);
printf("y=%lf\n",y);
printf("k=%u p= %f q=%.12lf\n",k,p,q);
}
```

### 输出

```
m = -11215
n = 1234567890
x = 1.234567880630
x = 1.234568
y = 9.876543210000
y = 9.876543
k = 54321 p = 1.000000 q= 1.000000000000
```

### 程序 3.2：计算 N 个数平均值的程序

```
#define N 10 /* SYMBOLIC CONSTANT */
main()
{

int count; /* DECLARATION OF float sum, average, number; VARIABLES */
sum = 0; /* INITIALIZATION OF VARIABLES */
count = 0;
while (count<N)
{
scanf("%f", &number);
sum = sum + number;
count = count + 1;
}
average = sum / N;
printf("N = %d Sum = %f ", N, sum);
printf("Average = %f", average);
```

### 输出

```
1
2.3
4.67
1.42
7
3.67
4.08
2.2
4.25
8.21
N= 10 Sum= 38.799999 Average= 3.880000
```

### 程序 3.3：计算一元二次方程根的程序

```
#include <math.h>
main()
{
float a,b,c,discriminant, root1, root2;
printf("input the values of a,b and c\n");
scanf("%f %f %f", &a, &b, &c);
discriminant = b * b - 4 * a * c;
if (discriminant<0)
printf("roots are imaginary\n");
else
{
root1 = (-b + sqrt(discriminant)) / (2 * a);
root2 = (-b - sqrt(discriminant)) / (2 * a);
printf ("Root1 = %5.2f \n Root2 = %5.2f \n", root1, root2);
}
}
```

**输出**
请输入 a、b 和 c 的值
2 4 -16
根1 = 2.00
根2 = -4.00
请输入 a、b 和 c 的值
1 2 3
根为虚数

#### 3.2.1 整数与浮点数的相互转换

C 允许在表达式中混合不同类型的常量和变量，但在求值过程中遵循非常严格的类型转换规则。我们知道，计算机一次只考虑一个运算符，涉及两个操作数。

如果操作数类型不同，在操作进行之前，‘较低’类型会自动转换为‘较高’类型。结果为较高类型。

求值表达式时应用的规则顺序如下。

所有短整型都会自动转换为 int；然后

- 1. 如果一个操作数是 long double，另一个将被转换为 long double，结果将是 long double；
- 2. 否则，如果一个操作数是 double，另一个将被转换为 double，结果将是 double；
- 3. 否则，如果一个操作数是 float，另一个将被转换为 float，结果将是 float；
- 4. 否则，如果一个操作数是 unsigned long int，另一个将被转换为 unsigned long int，结果将是 unsigned long int；
- 5. 否则，如果一个操作数是 long int 而另一个是 unsigned int，那么：

如果 unsigned int 可以转换为 long int，则 unsigned int 操作数将按此转换，结果将是 long int；否则，两个操作数都将转换为 unsigned long int，结果将是 unsigned long int；

- 6. 否则，如果一个操作数是 long int，另一个将被转换为 long int，结果将是 long int；

- 7. 否则，如果一个操作数是 unsigned int，另一个将被转换为 unsigned int，结果将是 unsigned int；

表达式的最终结果在赋值之前会转换为赋值号左侧变量的类型。然而，在最终赋值过程中会引入以下变化：

- 1. float 到 int 会导致小数部分被截断。
- 2. double 到 float 会导致数字舍入。
- 3. long int 到 int 会导致丢弃多余的高位。

#### 3.2.2 混合模式表达式





当一个操作数是实数而另一个是整数时，该表达式称为混合模式算术表达式。如果任一操作数是实数类型，则仅执行实数运算，结果始终为实数。因此 25 / 10.0 = 2.5 而 25 / 10 = 2

- 1. 当浮点数提供的精度不足时，可以使用长浮点型（long float）来定义数字。（判断题）
- 2. double 数据类型使用 ________ 位。
- 3. 如果操作数的数据类型不同，则在操作进行之前，'较低' 类型会自动转换为 '较高' 类型。（判断题）
- 4. 在最终赋值期间，_______ 到 int 会导致丢弃多余的高位。
- 5. 表达式 22.0/10 的值是 ________。

### 3.3 类型转换运算符

C 会自动执行类型转换。但是，有时我们希望以不同于自动转换的方式强制进行类型转换。例如，考虑计算一个城镇中医生与工程师的比例。

```
Ratio = doctor_number / engineer_number
```

由于 doctor_number 和 engineer_number 在程序中被声明为整数，除法结果的小数部分将丢失，Ratio 将表示一个错误的数值。可以通过像下面所示那样局部将其中一个变量转换为浮点数来解决此问题：Ratio = (float) doctor_number / engineer_number

运算符 (float) 将 doctor_number 转换为浮点数，以用于表达式求值。然后使用自动转换规则，以浮点模式执行除法，从而保留结果的小数部分。请注意，运算符 (float) 绝不会影响变量 doctor_number 的值。此外，doctor_number 的类型在程序的其他部分仍保持为 int。

这种局部转换的过程称为对值进行强制类型转换。强制类型转换的一般形式为：(type-name) expression，其中 type-name 是标准 C 数据类型之一。expression 可以是常量、变量或表达式。表 3.2 显示了一些强制类型转换的示例及其操作：

### 表 3.2：强制类型转换的使用

| 示例 | 操作 |
|------|------|
| X=(int) 8.5 | 通过截断将 8.5 转换为整数。 |
| A=(int) 21.3 / (int) 4.5 | 求值为 21/4，结果为 5。 |
| B=(double) sum/n | 以浮点模式执行除法。 |
| Y= (int) (a+b) | 将 a+b 的结果转换为整数。 |
| Z= (int) a+b | 将 a 转换为整数，然后加上 b。 |
| P=cos((double)x) | 在使用 x 之前将其转换为 double。 |

### 程序 3.4：以下程序展示了强制类型转换的使用

```
main()
{
/* Program to find average of two integers */
float avg;
int n=2,n1,n2;
printf("enter any 2 numbers\n");
scanf("%d %d",&n1,&n2);
avg=(n1+n2)/(float)n;
printf(" their average is\n",avg);
}
```

强制类型转换可用于对给定值进行四舍五入。考虑以下语句：

```
X= (int) (y+0.5);
```

如果 y 为 37.7，则 y+0.5 为 38.2，强制类型转换后结果变为 38，即赋值给 X 的值。当然，被转换的表达式本身不变。在表达式中组合两种不同类型的变量时，切勿假设自动转换规则。显式强制转换始终是一种良好实践。它更安全且更具可移植性。例如，当 y 和 p 为 double 而 m 为 int 时，以下两条语句等价。

```
y = p + m;
y = p + (double)m;
```

不过，第二条语句更可取。它在所有机器上的工作方式相同，且更易读。

- 6. 强制类型转换可用于对给定值进行四舍五入。（判断题）
- 7. 表达式 A=(int)11.35/(int)14.5 中 A 的值是 ________。
- 8. 如果 X 的值为 35.2，则表达式 A = (int)(X+0.5); 中 A 的值是 ________。

### 3.4 char 类型

单个字符可以定义为字符（char）类型数据。字符通常存储在 8 位（一个字节）的内部存储中。限定符 signed 或 unsigned 可以显式应用于 char。无符号 char 的值范围为 0 到 255，而有符号 char 的值范围为 -128 到 127。

字符常量是通过将字符放在一对单引号内形成的。因此，'b'、'.' 和 '5' 都是字符常量的有效示例。请注意，字符常量（即单引号内的单个字符）与字符串（即双引号内的任意数量字符）不同。

格式字符 %c 可用于 printf 语句中，以在终端显示 char 变量的值。

### 程序 3.5：以下程序说明了如何使用 char 数据类型。

```
#include<stdio.h>
main()
{
char c='A';
int a=65;
printf("%c\n", c);
printf("%d\n", c);
printf("%c\n",a);
}
```

### 输出

```
A
65
A
```

请注意，使用格式字符 %d 时，将显示字符的 ASCII 编码。使用格式字符 %c 时，将显示给定 ASCII 编码对应的字符。

### 自测题

- 9. 显示 char 变量值的格式字符是什么？
- 10. 以下 C 语句的输出是 _______：printf("%c", 70);

### 3.5 关键字

关键字是编程语言的保留字。所有关键字都有固定含义，且这些含义不可更改。关键字是程序语句的基本构建块。ANSI C 中的所有关键字列表如表 3.3 所示。

### 表 3.3：ANSI C 关键字

| 关键字 | 关键字 |
|---------|---------|
| auto | break |
| case | char |
| const | continue |
| default | do |
| double | int |
| else | long |
| enum | register |
| extern | return |
| float | short |
| for | signed |
| goto | sizeof |
| if | static |
| struct | switch |
| typedef | union |
| unsigned | void |
| volatile | while |

所有关键字必须以小写编写。某些编译器可能使用其他关键字，必须从 C 手册中识别。

### 自测题

- 11. 所有关键字必须以 __________ 编写。
- 12. default 不是 C 中的有效关键字。（判断题）

### 3.6 字符输入和输出

读取输入的最基本方法是调用函数 getchar()。getchar() 从“标准输入”中读取一个字符，通常是用户的键盘。getchar() 返回（显而易见地）它读取的字符，或者，如果没有更多字符可用，则返回特殊值 EOF（“文件结束”）。该值将在 stdio.h 文件中定义。通常，EOF 将被赋值为 -1，但这可能因编译器而异。

getchar() 函数的语法写作如下

```
character variable= getchar()
```

其中 character variable 指的是先前声明的某个字符变量。

Example:

```
char c;
```

...

```
c=getchar();
```

第一条语句声明 c 是字符类型变量。第二条语句会从键盘输入一个字符，然后将其赋值给 c。

配套函数是 **putchar()**，它将一个字符写入“标准输出”。（标准输出通常是用户的屏幕。）

**putchar()** 函数的语法写作如下

```
putchar(character variable)
```

其中 character variable 指的是先前声明的某个字符变量。

Example:

```
char c;
```

...

```
putchar(c);
```

第一条语句声明 c 是字符类型变量。第二条语句会将 c 的当前值传输到用户显示器上进行显示。

使用这两个函数，我们可以编写一个非常基本的程序，以一次一个字符的方式将输入复制到输出：

### 程序 3.6：以一次一个字符的方式将输入复制到输出的程序

```
#include <stdio.h>
/* copy input to output */
main()
{
int c;
c = getchar();
while(c != EOF)
{
putchar(c);
c = getchar();
}
return 0;
}
```

执行上述程序并观察结果。

它读取一个字符，如果不是 EOF 代码，则进入 while 循环，打印一个字符并读取另一个，只要读取的字符不是 EOF。char 变量可以存储与字符集值对应的整数，而 int 可以存储更任意的整数（从 -32768 到 +32767）。由于大多数字符集包含几百个字符（远小于 32767），int 变量通常可以舒适地容纳所有 char 值，甚至更多。因此，将 c 声明为 int 没有问题。但实际上，这样做很重要，因为 getchar() 可以返回每个字符值，加上那个特殊的非字符值 EOF，指示没有更多字符。char 类型只保证能容纳所有字符值；不保证能容纳 EOF 值而不与某个实际字符值混淆。因此，请始终记住，为任何你要赋值 getchar() 返回值的变量使用 int。

当你运行字符复制程序，它开始将输入（你正在输入的内容）复制到输出（你的屏幕）时，你可能会想知道如何停止它。它在接收到文件结束（EOF）时停止，但如何发送 EOF？答案取决于你使用的计算机类型。在 Unix 和类 Unix 系统上，几乎总是 control-D。在 MS-DOS 机器上，是 control-Z 后跟回车键。






(同样要注意，你从键盘输入以生成文件结束条件的字符与 **getchar()** 返回的特殊 EOF 值*并不相同*。**getchar()** 返回的 EOF 值是一个代码，指示输入系统已检测到文件结束条件，无论它是读取键盘、文件、磁带、网络连接还是其他任何东西。至少在磁盘文件中，文件中不太可能有与 EOF 对应的字符；就你的程序而言，EOF 指示没有更多字符可读。)

在进行任何类型的编程时，另一件需要知道的好事是如何终止一个失控的程序。如果程序一直在等待输入而无法结束，你通常可以通过发送文件结束符（如上所述）来停止它，但如果程序在*不*等待任何东西的情况下一直运行，你就不得不采取更极端的措施。在 Unix 下，control-C（或者偶尔是 DELETE 键）几乎无论什么情况都会终止当前程序。在 MS-DOS 下，control-C 或 control-BREAK 有时会终止当前程序。

## 自评问题

- 13. getchar() 函数是一个输出函数。（正确/错误）
- 14. 为了停止读取输入字符，你可以使用一个名为 ____________ 的值。

### 3.7 格式化输入和输出

输入数据可以通过标准 C 库函数 **scanf()** 从标准输入设备输入到计算机中。该函数可用于输入任何数值、单个字符和字符串的组合。该函数返回已成功输入的数据项数量。

scanf 函数的语法如下：

```
scanf(control string, arg1, arg2, ...argn)
```

其中 control string 是指包含某些必需格式信息的字符串，arg1、arg2、...、argn 是代表各个输入数据项的参数。这些参数表示指针，指示计算机内存中数据项的地址。

控制字符串由控制字符、空白字符和非空白字符组成。控制字符前面带有 % 符号，如表 3.4 所示。

## 表 3.4：控制字符及其说明

| 控制字符 | 说明 |
|---|---|
| %c | 单个字符 |
| %d | 十进制整数 |
| %i | 整数 |
| %e, %f, %g | 浮点数 |
| %o | 八进制数 |
| %s | 字符串 |
| %x | 十六进制数 |
| %p | 指针 |
| %n | 截至目前已读取字符数的整数 |
| %u | 无符号整数 |
| %[] | 字符集 |
| %% | 百分号 |

scanf() 读取输入，并与格式中的字符进行匹配。读取控制字符时，它会将值放入下一个变量中。空白字符（制表符、空格等）会被跳过。非空白字符会与输入匹配，然后被丢弃。如果 % 符号和控制字符之间有一个数字，则只有那么多字符会被输入到变量中。如果 scanf() 遇到由 %[] 控制字符表示的一组字符，则括号内找到的任何字符都会被读入变量中。scanf() 的返回值是成功赋值的变量数量，如果出错则为 EOF。

## 程序 3.7：使用 scanf() 从用户读取整数、浮点数、字符和字符串的程序。

```
#include<stdio.h>
main()
{
int i;
float f;
char c;
char str[10];
scanf("%d %f %c %s", &i, &f, &c, str);
printf("%d %f %c %s", i, f, c, str);
}
```

执行此程序并观察结果。

请注意，对于 scanf() 函数，int、float 和 char 类型变量的地址用作参数。但这对字符串变量不适用，因为字符串名称本身即指字符串变量的地址。

%s 控制字符用于将字符串输入到字符串变量中。不能输入包含空白字符的字符串。处理包含空白字符的字符串有多种方法。一种方法是在循环中使用 getchar() 函数。另一种方法是使用将在后面讨论的 gets() 函数。

也可以使用 **scanf()** 函数输入此类字符串。为此，必须将 s 控制字符替换为用方括号括起来的一系列字符，即 [...]。方括号内可以包含空白字符，从而容纳包含此类字符的字符串。

示例：

```
#include<stdio.h>
main()
{
char str[80];
...
scanf("%[ ABCDEFGHIJKLMNOPQRST]", str);
...
}
```

本示例说明了如何使用 scanf() 函数输入由大写字母和空格组成的字符串。请注意，如果要允许输入小写字母，则控制字符串列表中必须包含所有小写字母（即从 a 到 z）。

## 格式化输出

可以使用库函数 **printf()** 将输出数据从计算机写入到标准输出设备。该函数可用于输出任何数值、单个字符和字符串的组合。它与输入函数 **scanf()** 类似，只是其目的是显示数据，而不是将数据输入计算机。

**printf** 函数的语法可以写成如下形式：

```
printf(control string, arg1, arg2, ..., argn)
```

其中 control string 是指包含格式信息的字符串，arg1、arg2、...、argn 是代表各个输出数据项的参数。参数可以写成常量、单个变量或数组名，或更复杂的表达式。

### 示例：

```
printf("Hello, world!\n");
printf("i is %d\n", i);
printf("%d", 10);
printf("%d", i+j);
```

第一条语句只是显示作为参数传递给 printf() 函数的字符串。在第二条语句中，printf() 函数将两个字符 %d 替换为变量 i 的值。在第三条语句中，要打印的参数是一个常量，在第四条语句中，参数是一个表达式。

printf() 有相当多的格式说明符，其中一些列于表 3.5 中。

## 表 3.5：printf() 的格式说明符。

| 说明符 | 说明 |
|---|---|
| %d | 以十进制打印 int 参数 |
| %ld | 以十进制打印 long int 参数 |
| %c | 打印一个字符 |
| %s | 打印一个字符串 |
| %f | 打印 float 或 double 参数 |
| %e | 与 %f 相同，但使用指数计数法 |
| %g | 使用 %e 或 %f，以较好的为准 |
| %o | 以八进制（基数 8）打印 int 参数 |
| %x | 以十六进制（基数 16）打印 int 参数 |
| %% | 打印一个单独的 % |

还可以指定插入数字和字符串时的宽度和精度。例如，%3d 表示在至少 3 个字符宽的字段中打印 int；%5.2f 表示在至少 5 个字符宽的字段中打印 float 或 **double**，且小数点右侧有两位。

为了进一步说明，以下是几个示例：调用

```
printf("%c %d %f %e %s %d%%\n", '3', 4, 3.24, 66000000, "nine", 8);
```
将打印

3 4 3.240000 6.600000e+07 nine 8%

调用

```
printf("%d %o %x\n", 100, 100, 100);
```
将打印

100 144 64

连续调用 **printf()** 只是逐步构建输出，因此调用

```
printf("Hello, ");
```

```
printf("world!\n");
```
也会打印 Hello, world!（在一行输出中）。

此前我们了解到，C 在内部将字符表示为与机器字符集（通常是 ASCII）中的字符值对应的小整数。这意味着在 C 中，字符和整数之间其实没有太大区别；大部分区别在于我们选择将整数解释为整数还是字符。

**printf** 正是我们可以做出这种选择的一个地方：%d 将整数值打印为表示其十进制值的数字字符串，而 %c 打印与字符集值对应的字符。因此，以下代码

```
char c = 'A';
int i = 97;
printf("c = %c, i = %d\n", c, i);
```
将把 c 打印为字符 A，把 i 打印为数字 97。但如果我们反过来调用

```
printf("c = %d, i = %c\n", c, i);
```





我们将看到字符 'A' 的十进制值（由 %d 打印），后跟碰巧具有十进制值 97 的字符（无论它是什么）。

调用 printf() 时必须小心。除了在格式字符串中查找格式说明符外，它无法知道你传递了多少参数或参数的类型是什么。如果格式说明符（即 % 符号）的数量多于参数，或者参数的类型与格式说明符不匹配，printf() 可能会表现得非常糟糕，经常打印出毫无意义的数字，或者（更糟的是）打印出误导你认为程序其他部分出了问题的数字。

由于存在一些我们尚未介绍的自动转换规则，你在作为参数传递给 printf() 的表达式的类型上有一定的灵活性。%c 的参数可以是 char 或 int 类型，%d 的参数也可以是 char 或 int 类型。%s 的字符串参数可以是字符串常量、字符数组或指向某些字符的指针。最后，与 %e、%f 和 %g 对应的参数可以是 float 或 double 类型。但其他组合不可靠：%d 不会打印 long int、float 或 double；%ld 不会打印 int；%e、%f 和 %g 不会打印 int。

### 自我评估问题

- 15. ______ 字符串由控制字符、空白字符和非空白字符组成。
- 16. 用于读取十六进制字符的控制字符串是 ______。
- 17. scanf() 函数需要将要读取的数据项的地址作为参数。（正确/错误）
- 18. 以下语句的输出是 ______。printf("%d %o %x\n", 64, 10, 75);
- 19. 要以八进制打印 int 参数，可以使用 ______ 格式字符串。

- 20. 以下程序段的输出是 ______。int a=97;
printf("%c", a);

### 3.8 gets() 和 puts() 函数

gets() 和 puts() 函数有助于在计算机与标准输入/输出设备之间传输字符串。这些函数各接受一个参数。参数必须是表示字符串（字符数组）的数据项。字符串可以包含空白字符。对于 gets()，字符串将从键盘输入，并以换行符结束（即当用户按下 RETURN 键时字符串结束）。

示例：读取和写入一行文本。

```
#include <stdio.h>
main()
{
char line[80];
gets(line);
puts(line);
}
```

该程序使用 gets() 和 puts() 函数，而不是 scanf() 和 printf()，将文本行传入和传出计算机。

### 自我评估问题

- 21. gets() 是格式化输入语句。（正确/错误）

- 22. gets() 和 puts() 函数的参数是 _________ 变量。
- 23. 使用 gets() 函数时，不能在输入字符串中包含空白字符。（正确/错误）

### 3.9 交互式编程

在计算机与用户之间创建交互式对话是一种现代编程风格。这些对话通常涉及某种形式的问答交互，计算机提出问题，用户提供答案，或者反之。

在 C 语言中，可以通过交替使用 scanf() 和 printf() 函数来创建此类对话。

### 程序 3.8：计算单利的程序

```
#include <stdio.h>
main()
{
/* Sample interactive program*/
float principle, rate, time, interest;
printf(" Please enter the principle amount: ");
scanf("%f", &principle);
printf(" Please enter the rate of interest: ");
scanf("%f", &rate);
printf(" Please enter the period of deposit: ");
scanf("%f", &time);
interest=principle*rate*time/100.0;
printf("Principle=%7.2f\n", principle);
printf("Rate of interest=%5.2f\n",rate);
printf("Period of deposit=%5.2f\n", time);
printf("Interest=%7.2f\n", interest);
}
```

执行上述程序并观察结果。

### 3.10 总结

浮点数（或实数）存储在 32 位中（在所有 16 位和 32 位机器上），精度为 6 位数字。在 C 语言中，浮点数由关键字 **float** 定义。当 **float** 数提供的精度不足时，可以使用类型 **double** 来定义数字。字符通常存储在 8 位（一个字节）的内部存储中。与整数数据类型一样，其他数据类型也提供扩展数据类型，如 **long double** 和 **signed char**。C 允许在表达式中混合不同类型的常量和变量，但在求值过程中遵循非常严格的类型转换规则。当一个操作数是实数而另一个是整数时，该表达式称为混合模式算术表达式。有时我们希望以不同于自动转换的方式强制类型转换。即，通过使用类型转换运算符。所有关键字都有固定含义，这些含义不可更改。

**getchar()**、**putchar()**、**scanf()**、**printf()**、**gets()** 和 **puts()** 是 C 语言中常用的输入/输出函数。这些函数用于在计算机与标准输入/输出设备之间传输信息。**getchar()** 和 **putchar()** 是读写单个字符的两个函数。**scanf()** 和 **printf()** 是两个格式化输入/输出函数。这些函数还可以处理字符、数值和字符串。**gets()** 和 **puts()** 函数用于处理字符串。**scanf()**、**printf()**、**gets()** 和 **puts()** 函数用于交互式编程。

### 3.11 终端问题

- 1. 以下哪些算术表达式是有效的？如果有效，给出表达式的值；否则给出原因。
   - a) 7.5 % 3
   - b) 14 % 3 + 7 % 2
   - c) 21 % (int) 4.5
   - d) 15.25 + - 5.0

- 2. 查找以下声明语句中的错误（如果有）：
```
Int x;
float letter, DIGIT;
double = p, q
exponent alpha, beta;
m,n,z:INTEGER

short char c;
long int m; count;
long float temp;
```

- 3. 执行以下语句后 x 的值是多少？
```
int x, y = 10;
char z = 'a';
x = y + z;
```

- 4. ______ 字符的值范围是 -128 到 127。

- 5. C 语言中常用的输入/输出函数有哪些？如何访问它们？
- 6. 区分 **getchar()** 和 **putchar()** 函数？
- 7. 使用 **scanf()** 函数输入字符串时，如何输入包含空白字符的单个字符串？
- 8. 区分 **gets()** 和 **scanf()** 函数。

- 9. 一个 C 程序包含以下语句：

```
#include <stdio.h>
int i, j, k;
```

编写一个适当的 **scanf()** 函数来为 i、j 和 k 输入数值，假设：
   - a) i、j 和 k 的值将是十进制整数
   - b) i 的值将是十进制整数，j 是八进制整数，k 是十六进制整数。
   - c) i 和 j 的值将是十六进制整数，k 是八进制整数。

### 3.12 自我评估问题答案

- 1. 错误
- 2. 64
- 3. 正确
- 4. long int
- 5. 2.2
- 6. 正确
- 7. 0
- 8. 35
- 9. %c
- 10. 错误
- 11. 小写
- 12. 错误
- 13. 错误
- 14. EOF
- 15. 控制
- 16. %x
- 17. 正确
- 18. 64, 12, 4B
- 19. %o
- 20. a
- 21. 错误
- 22. 字符串
- 23. 错误

### 3.13 终端问题答案

- 1. a) 无效，因为 % 只能用于整数。
   b) 有效，答案是 3
   c) 有效，答案是 1
   d) 有效，答案是 10.25

- 2. 以下语句中的错误

- i) Int x;
  可以写为
  int x;

- ii) double = p, q
  可以写为
  double p,q;

- iii) exponent alpha, beta;
  C 语言中没有名为 exponent 的数据类型。

- iv) m,n,z:INTEGER
  可以写为
  int m,n,z;

- v) short char c;
  C 语言中没有名为 short char 的数据类型。

- vi) long int m; count;
  可以写为
  long int m,count;

- vii) long float temp;
  C 语言中没有名为 long float 的数据类型





5. C中常用的输入/输出函数有：**getchar()**、**putchar()**、**scanf()**、**printf()**、**gets()** 和 **puts()**。这些函数可以通过在程序中包含头文件 stdio.h 来访问。

6. **getchar()** 函数用于从键盘接受单个字符，**putchar()** 函数用于在用户屏幕上显示单个字符。

7. 通过使用控制字符串 %[]。

8. **gets()** 不是格式化输入函数，但 **scanf()** 函数是格式化输入函数。

9. a) scanf("%d %d %d", &i, &j, &k);
   b) scanf("%d %o %x", &i, &j, &k);
   c) scanf("%x %x %o", &i, &j, &k);

### 3.14 练习

1. 使用科学计数法表示以下数字：
   a) 0.001
   b) -1.5

2. 将以下科学计数法数字转换为十进制表示法：
   a) 1.0E+2
   b) 0.001E-2

3. 什么是 unsigned char？请解释。

4. 什么是 short int？请解释。

5. 区分 float 和 double 数据类型。

6. 编写一个程序来打印给定数字的因数。

7. 给定边长，编写一个 C 程序来计算正方体的表面积和体积。

8. 编写一个程序来反转一个数字并求其各位数字之和。

9. 编写一个程序来打印任何给定数字的乘法表。

10. 编写一个程序来检查给定数字是否为回文数。

## 第4单元 控制语句与决策

- 结构：
- 4.1 引言
- 目标
- 4.2 goto 语句
- 4.3 if 语句
- if-else 语句
- if 语句的嵌套
- 4.4 条件表达式
- 4.5 switch 语句
- 4.6 while 循环
- 4.7 do...while 循环
- 4.8 for 循环
- for 循环的嵌套
- 4.9 **break** 语句和 **continue** 语句
- 4.10 总结
- 4.11 终结问题
- 4.12 自测题答案
- 4.13 终结问题答案
- 4.14 练习

### 4.1 引言

在上一单元中，你学习了 C 语言支持的数据类型以及 C 语言中可用的输入/输出运算符类型。本单元将使你能够使用各种控制语句在 C 语言中进行决策。语句是程序的“步骤”。大多数语句计算并赋值或调用函数，但我们最终还会遇到几种其他类型的语句。默认情况下，语句按顺序逐个执行。然而，我们可以通过使用*控制流结构*来修改该顺序，使得语句或语句组仅在某个条件为真或假时才执行。这涉及一种决策过程，以查看特定条件是否发生，然后相应地指导计算机执行某些语句。
C 语言具有这种决策能力，并支持以下被称为*控制*或*决策*语句的语句。

- if 语句
- **switch** 语句
- **goto** 语句
- 条件运算符语句

你还将在本单元中学习循环。循环通常由两部分组成：一个或多个控制表达式（用于控制循环的执行）和循环体（即反复执行的语句或语句集）。

就 C 语言而言，真/假条件可以表示为整数。（整数可以表示许多值；这里我们只关心两个值：“真”和“假”。仅涉及两个值的数学研究称为布尔代数，以数学家乔治·布尔的名字命名，他完善了这项研究。）在 C 语言中，“假”由值 0（零）表示，“真”由任何非零值表示。由于存在许多非零值（对于 int 类型至少有 65,534 个），当我们需要为“真”选择一个特定值时，我们将选择 1。

do...while 循环用于需要在执行测试之前先执行循环体的情况。for 循环用于执行指定次数的循环体。break 语句用于退出任何循环。

### 目标

- 使用双向决策和多路决策控制语句的执行流程。
- 在程序中从一个点无条件分支到另一个点。
- 求值条件表达式。
- 在执行循环体之前检查条件以及在循环结束时检查条件，以重复执行语句。
- 根据某些条件退出循环。
- 中断当前迭代并继续循环的下一次迭代。

### 4.2 goto 语句

C 语言支持 goto 语句，以便在程序中从一个点无条件分支到另一个点。虽然在像 C 这样高度结构化的语言中使用 **goto** 语句可能并非必不可少，但在某些情况下，使用 **goto** 可能是可取的。

**goto** 语句需要一个 _标签_ 来标识分支的目标位置。_标签_ 是任何有效的变量名，并且必须后跟一个冒号。_标签_ 放置在控制要转移到的语句之前。**goto** 和 _标签_ 语句的一般形式如下：

```
goto label; label:
-------- statement;
-------- --------
-------- --------
label: --------
statement; goto label;
(i)Forward jump(ii)Backward jump
```

_标签_ 可以位于程序中的任何位置，无论是在 **goto** 之前还是在 **goto** _标签_; 语句之后。在程序执行过程中，当遇到类似 `goto first;` 的语句时，控制流将跳转到标签 **first** 之后的语句。此过程无条件发生。

请注意，**goto** 会打破程序的正常顺序执行。如果 _标签_ 位于语句 `goto label;` 之前，将形成一个循环，一些语句将被重复执行。这种跳转称为 _后向跳转_。另一方面，如果标签放在 goto label; 之后，一些语句将被跳过，这种跳转称为前向跳转。

goto 语句常用于程序末尾，以将控制转移到输入语句，以读取更多数据。请考虑以下示例：

### 程序 4.1：演示无条件分支的程序

```c
main()
{
    double a, b;
    read:
    printf("enter the value of a\n");
    scanf("%f", &a);
    if (a < 0) goto read;
    b = sqrt(a);
    printf("%f %f \n", a, b);
    goto read;
}
```

该程序用于计算从终端读取的一系列数字的平方根。该程序使用两个 goto 语句，一个在末尾，打印结果后将控制转移回输入语句，另一个在数字为负数时跳过任何进一步的计算。

由于末尾的无条件 **goto** 语句，控制始终会转移回输入语句。事实上，该程序使计算机进入一个称为 *无限循环* 的永久循环。

### 自测题

1. goto 需要一个 ______ 来标识分支的目标位置。
2. goto 是一个无条件分支语句。（正确/错误）

### 4.3 if 语句

修改程序控制流的最简单方法是使用 if 语句，其最简单形式如下：

```c
if(x > max)
max = x;
```

即使你不懂任何 C 语言，也可能很明显地看出，这里发生的情况是：如果 x 大于 max，则将 x 赋值给 max。（我们会使用这样的代码来跟踪我们见过的 x 的最大值——对于每个新的 x，我们将其与旧的最大值 max 进行比较，如果新值更大，我们就更新 max。）

更一般地说，我们可以说 if 语句的语法是：if( *表达式* ) *语句*

其中 *表达式* 是任何表达式，*语句* 是任何语句。

如果你有一系列语句，所有这些语句都应该根据某个条件是否为真而一起执行或根本不执行，该怎么办？答案是将它们用大括号括起来：

```c
if( expression )
{
statement 1;
statement 2;
statement n;
}
```

作为一般规则，在 C 语法要求语句的任何地方，你都可以编写一系列用大括号括起来的语句。（你不需要，也不应该在右大括号后加分号，因为用大括号括起来的一系列语句本身并不是一个简单的表达式语句。）

### 程序 4.2：计算整数绝对值的程序

```c
#include <stdio.h>
void main( )
{
    int number;
    printf( "Type a number:");
    scanf( "%d", &number);
    if (number < 0) /* check whether the number is a negative number */ number = - number; /* If it is negative then convert it into positive. */ printf( "The absolute value is %d\n", number);
}
```

### 4.3.1 if-else 语句

if 语句还可以选择包含第二个语句，即“else 子句”，当条件不满足时执行该子句。以下是一个示例：



```
if(n > 0)
average = sum / n;
else {
printf("can't compute average\n");
average = 0;
}
```

当条件为真时，执行第一条语句或语句块；当条件不为真时，执行第二条语句或语句块（即关键字 else 之后的部分）。在本示例中，只有当 n 大于 0 时，才能计算出有意义的平均值；否则，我们将打印一条消息，说明无法计算平均值。因此，if 语句的一般语法如下

```
if( expression )
statement(s)
else
statement(s)
(if there are more than one statements, they should be enclosed within braces).
```

## 程序 4.3：判断一个数是负数还是正数

```
#include <stdio.h>

void main()
{
int num;
printf("Enter the number");
scanf("%d", &num);
if (num < 0)
printf("The number is negative");
else
printf("The number is positive");
}
```

### 4.3.2 if 语句的嵌套

也可以将一个 `if` 语句嵌套在另一个 `if` 语句中。（事实上，通常可以将任何类型的语句或控制流结构嵌套在另一个之中。）例如，下面是一小段代码，它根据 x 值（向东行走时为正）和 y 值（向北行走时为正）来大致判断你正在走向罗盘的哪个象限：

```
if(x > 0)
{
if(y > 0)

printf("Northeast.\n");
else printf("Southeast.\n");
}
else {
if(y > 0)
printf("Northwest.\n");
else printf("Southwest.\n");
}
```

当一个 `if` 语句（或循环）嵌套在另一个之中时，最好像示例中那样使用显式的花括号 `{}`，以便清楚地表明（对你和编译器而言）它们是如何嵌套的，以及哪个 `else` 对应哪个 `if`。同样，最好像示例中那样对各个层级进行缩进，以便让代码对人类更易读。为什么两者都要做？你使用缩进是为了让代码对你自己和其他人类更具可读性，但编译器不会关注缩进（因为所有空白字符本质上是等价的，并且基本上会被忽略）。因此，你还必须确保标点符号正确。

下面是 if 和 else 的另一种常见排列示例。假设我们有一个名为 grade 的变量，包含学生的数字成绩，我们想打印出对应的字母成绩。下面是完成这项工作的代码：

```
if(grade >= 90)
printf("A");
else if(grade >= 80)
printf("B");
else if(grade >= 70)
printf("C");
else if(grade >= 60)
printf("D");
else printf("F");
```

这里发生的情况是，五个 printf 调用中恰好有一个会被执行，具体取决于哪个条件为真。每个条件会依次进行测试，如果某个条件为真，则执行对应的语句，其余语句被跳过。如果没有任何条件为真，则会执行最后一个，打印“F”。

在级联的 if/else/if/else/... 链中，每个 else 子句都是另一个 if 语句。如果我们重新格式化示例，包括每一组花括号，并将每个 if 语句相对于前一个进行缩进，这可能一开始更明显：

```
if(grade >= 90)
{
printf("A");
}
else {
if(grade >= 80)
{
printf("B");
}
else {
if(grade >= 70)
{ printf("C");
} else {
if(grade >= 60)
{
printf("D");
}
else {
printf("F");
}
}
}}
```

通过这种方式检查代码，应该很明显：恰好有一个 **printf** 调用会被执行，并且一旦发现某个条件为真，就不需要再检查其余条件，链中后面的任何语句都不会被执行。但一旦你自己确信这一点并学会识别这种惯用法，通常更倾向于像第一个示例那样安排语句，而不必尝试将每个后续的 **if** 语句进一步缩进一个制表符。

## 程序 4.4：打印三个数中最大值的程序

```
#include<stdio.h>
main()
{
int a,b,c,big;
printf("Enter three numbers");

scanf("%d %d %d",&a,&b,&c);
if(a>b) // check whether a is greater than b if true then
if(a>c) // check whether a is greater than c
big = a ; // assign a to big
else big = c ; // assign c to big
else if (b>c) // if the condition (a>b) fails check whether b is greater than c big = b ; // assign b to big
else big = c ; // assign C to big
printf("Largest of %d,%d,%d = %d",a,b,c,big);
}
```

## 自我评估问题：

- 3. 简单 if 语句中表达式后面由花括号括起来的一系列语句本身是一个简单表达式语句。（正确/错误）
- 4. 在级联的 if/else/if/else/... 链中，每个 else 子句都是另一个 ______ 语句。

### 4.4 条件表达式

条件运算符 (?:) 接受三个操作数。它测试第一个操作数的结果，然后根据第一个操作数的结果对另外两个操作数中的一个进行求值。考虑以下示例：

```
E1 ? E2 : E3
```

如果表达式 E1 非零（真），则求值 E2，这就是条件表达式的值。如果 E1 为 0（假），则求值 E3，这就是条件表达式的值。条件表达式从右到左结合。在以下示例中，条件运算符用于获取 x 和 y 的最小值：

```
a = (x < y) ? x : y; /* a= min(x, y) */
```

第一个表达式（E1）之后有一个序列点。以下示例的结果是可预测的，不会受到非计划副作用的影响：i++ > j ? y[i] : x[i]；

条件运算符不会产生左值。因此，像 a ? x : y = 10 这样的语句是无效的。

### 4.5 switch 语句

switch case 语句是长 if 语句的替代品，用于将变量与多个“整型”值进行比较（“整型”值只是可以表示为整数的值，例如 char 的值）。switch case 的基本用法如下。传递给 switch 的变量的值将与每个 case 后面的值进行比较，当某个值与变量的值匹配时，计算机将从该点继续执行程序。

```
switch ( <variable> ) {
case this-value:
Code to execute if <variable> == this-value
break;
case that-value:
Code to execute if <variable> == that-value
break;
...
default:
Code to execute if <variable> does not equal the value following any of the cases
break;
}
```

switch 语句的条件是一个值。case 表示如果它的值等于 case 后面的值，则执行冒号后面的内容。break 用于跳出 case 语句。break 是一个关键字，用于跳出它所在的代码块（通常由花括号包围）。在这种情况下，break 防止程序贯穿并执行所有其他 case 语句中的代码。关于 switch 语句需要注意的重要一点是，case 值只能是常量整型表达式。不能这样使用 case：int a = 10；

```
int b = 10;
int c = 20;
switch ( a ) {
case b:
/* Code */
break;
case c:
/* Code */
break;
default:
/* Code */
break;
}
```

**default** case 是可选的，但最好包含它，因为它可以处理任何意外情况。如果你不希望代码进入 **default** case，放入某种输出来提醒你可能会很有用。当条件满足时，switch 语句是编写长 **if** 语句的一种简单方法。它通常可用于处理用户输入。

**示例：** 下面是一个示例程序，其中并非所有适当的函数都实际声明了，但它展示了如何在程序中使用 switch。

```
#include <stdio.h>
void playgame();
void loadgame();
void playmultiplayer();
int main()
{
int input;
printf( "1. Play game\n" );
printf( "2. Load game\n" );
printf( "3. Play multiplayer\n" );
printf( "4. Exit\n" );
printf( "Selection: " );
scanf( "%d", &input );
switch ( input ) {
case 1: /* Note the colon, not a semicolon */
playgame();

break;
case 2:
loadgame();
break;
case 3:
playmultiplayer();
break;
case 4:
printf( "Thanks for playing!\n" );
break;
default:
printf( "Bad input, quitting!\n" );
break;
}
getchar();
}
```





这段程序可以编译，但在未定义的函数给出函数体之前无法运行，但它可以作为处理输入的一个简单模型。如果你不理解这一点，可以尝试在脑海中为 **case** 语句添加 **if** 语句。**default** 只是跳出 **switch case** 结构，允许程序自然终止。如果你不喜欢这样，可以在整个结构外面加一个循环，以便等待有效输入。如果你愿意测试代码，可以轻松编写几个小函数。

### 自评问题：

- 5. 条件运算符不产生左值。(真/假)
- 6. switch 语句的条件是一个 _______。
- 7. switch 语句是无条件分支语句。(真/假)

### 4.6 while 循环

循环通常由两部分组成：一个或多个*控制表达式*用于控制循环的执行，以及*循环体*，即被反复执行的语句或语句组。

C 语言中最基本的*循环*是 **while** 循环。**while** 循环有一个控制表达式，只要该表达式为真，就会一直执行。在执行循环体之前，会先测试条件。因此它被称为**入口控制**循环。以下示例反复将数字 2 加倍（2, 4, 8, 16, ...），并打印结果数字，只要它们小于 1000：

```
int x = 2;
while(x < 1000)
{
printf("%d\n", x);
x = x * 2;
}
```

（再次说明，我们使用花括号 {} 来括起来一组作为循环体一起执行的语句。）

while 循环的一般语法为
while( expression )
statement(s)

while 循环起初类似于 if 语句：如果表达式表示的条件为真，则执行该语句。但是，执行该语句后，会再次测试条件，如果条件仍为真，则再次执行该语句。（presumably，条件取决于循环体中被更改的某个值。）只要条件保持为真，循环体就会反复执行。（如果条件在一开始就为假，则循环体根本不会执行。）另一个示例，如果你想打印若干个空行，且变量 n 保存要打印的空行数，你可以使用类似这样的代码：

```
while(n > 0)
{
printf("\n");
n = n - 1;
}
```

循环结束后（当控制权“退出”循环时，因为条件为假），n 的值将为 0。

当你有一条或一组语句可能需要执行多次才能完成任务时，使用 while 循环。控制表达式表示“循环未完成”或“还有工作要做”的条件。只要表达式为真，就会执行循环体；presumably，它在任务上至少取得了一些进展。当表达式变为假时，任务完成，程序的其余部分（循环之外）可以继续。当我们这样思考循环时，可以看到一个额外的重要属性：如果在第一次进入循环之前表达式的值为“假”，则循环执行零次。换句话说，如果任务已经完成（即没有工作要做），循环体根本不会执行。（在代码中考虑“边界条件”总是个好主意，并确保当没有工作要做或只有微不足道的任务（例如对只有一个数字的数组进行排序）时，代码能正确工作。经验表明，边界条件处的 bug 非常常见。）

### 程序 4.5：查找 n 个数中最大值的程序

```
main()
{
int num, large, n, i;
clrscr();
printf("enter number of numbers \n");
scanf("%d",&n);
large=0;
i=0;
while(i<n)
{
printf("\n enter number "); scanf("%d", &num);
if(large<num)
large=num;
i++;
}
printf("\n large = %d", large);
}
```

### 程序 4.6：根据精度计算正弦级数 sin(x)=x-x^3/3!+x^5/5!-x^7/7!+----- 的程序

```
#### include<stdio.h>
#### include <math.h>
void main()
{
int n, i=1,count;
float acc, x, term, sum;
printf("enter the angle\n");
scanf("%d", &x);
x=x*3.1416/180.0;
printf("\nenter the accuracy)");
scanf("%f", &acc);
sum=x;
term=x;
while ((fabs(term))>acc)
{
term=-term*x*x/((2*i)*(2*i+1));
sum +=term;
i ++;
}
printf("\nsum of sine series is %f", sum);
}
```

### 自评问题

- 8. 一个 __________ 循环起初类似于 if 语句。
- 9. while 是入口控制循环。(真/假)

### 4.7 do...while 循环

do...while 循环用于需要在执行测试之前先执行循环体的情况。因此，如果在第一次尝试时条件不满足，循环体可能根本不会执行。而 while 循环在执行循环体之前会先测试条件。

出于上述原因，while 循环称为入口控制循环，do..while 循环称为出口控制循环。do while 循环采用以下形式：

```
do
{
Body of the loop
}
while ( expression);
```

到达 do 语句时，程序首先执行循环体。在循环结束时，计算 while 语句中的条件表达式。如果表达式为真，程序将再次执行循环体。只要表达式为真，此过程就会继续。当表达式变为假时，循环将终止，控制权转移到 while 语句后面紧跟的语句。

使用 do 循环时，无论表达式如何，循环体至少会执行一次。

### 程序 4.7：使用 do-while 循环打印从 1 x 1 到 10 x 10 的乘法表，如下所示。

```
1 2 3 4 ................... 10
2 4 6 8 ................... 20
3 6 9 12 .................. 30
4 ......................... 40
..
..
..
10 100
```

```
// Program to print multiplication table
main()
{
int rowmax=10,colmax=10,row,col,x;
printf(" Multiplication table\n");
printf("..........................\n");
row=1;
do
{
col=1;
do
{
x=row*col;
printf("%4d", x);
col=col+1;
}
while (col<=colmax);
printf("\n");
row=row+1;
}
while(row<=rowmax);
printf("....................................................\n");
}
```

### 自评问题：

- 10. 使用 ______ 时，无论表达式如何，循环体至少会执行一次。
- 11. do...while 是入口控制循环。(真/假)

### 4.8 for 循环

for 循环用于重复执行一组语句固定次数。for 循环也是入口控制循环。

一般来说，for 循环的语法为
for(expr1; expr2; expr3) statement(s)
（这里可以看到 **for** 循环有三个控制表达式。与往常一样，语句可以是一个由花括号括起来的块。）

许多循环的设置是为了让某个变量遍历一系列值，或者更一般地说，是设置初始条件，然后修改某个值，只要某个条件为真就执行每个后续循环。**for** 循环中的三个表达式封装了这些条件：expr1 设置初始条件，expr2 测试是否应该再次执行循环，expr3 在每次循环之后和下一次循环之前递增或更新内容。请考虑以下示例：

```
for (i = 0; i < 10; i = i + 1)
printf("i is %d\n", i);
```

在上述示例中，expr1 为 i = 0，expr2 为 i < 10，expr3 为 i = i + 1，而对 **printf** 的调用作为语句，即循环体。因此，循环首先将 i 设置为 0，只要 i 小于 10 就继续执行，在每次循环中打印 i 的值，并在每次循环之间给 i 加 1。

当编译器看到 for 循环时，首先计算 expr1。然后计算 expr2，如果为真，则执行循环体（语句）。然后计算 expr3 以进入下一步，并再次计算 expr2，以查看是否有下一步。在 for 循环执行期间，顺序为：

- expr1
- expr2
- statement
- expr3
- expr2





```
statement
expr3
...
expr2
statement
expr3
expr2
```

执行的第一件事是 expr1。expr3 在每次循环迭代后求值。最后执行的始终是 expr2，因为当 expr2 求值为 false 时，循环退出。

for 循环的三个表达式均为可选。如果省略 expr1，则根本没有初始化步骤，并且循环中使用的变量最好已经初始化。如果省略 expr2，则没有测试，for 循环的默认行为是应该再次执行循环（除非以其他方式跳出，否则循环将永远运行）。如果省略 expr3，则没有增量步骤。

分号分隔 for 循环的三个控制表达式。（顺便说一句，这些分号与语句终止符无关。）如果省略一个或多个表达式，分号仍然保留。因此，在 C 中编写故意无限循环的一种方法是

```
for(;;)
...
```

值得注意的是，for 循环可以用于比我们迄今看到的简单迭代示例更通用的方式。for 循环的“控制变量”不必是整数，也不必按加法增量递增。如果需要，它可以按乘法因子（1、2、4、8、...）“递增”，也可以是浮点变量，或者是我们尚未遇到的另一种变量类型，它将遍历数组或其他数据结构的元素，而不是数值。

严格来说，**for 循环**根本不必有“控制变量”；三个表达式可以是任何内容，尽管如果它们相关并共同构成预期的初始化、测试、增量序列，循环才最有意义。

使用 **for** 的二的幂示例如下：

```
int x;
for(x = 2; x < 1000; x = x * 2)
    printf("%d\n", x);
```

**while** 循环与 for **循环**之间没有天翻地覆或根本性的区别。事实上，给定通用的 for 循环 for(expr1; expr2; expr3) 语句，你通常可以将其重写为 while 循环，将初始化和增量表达式移到循环前后的语句中：expr1; while(expr2) { statement expr3; }

同样，给定通用的 while 循环 while(expr) 语句，你可以将其重写为 for 循环：for(; expr; ) statement

**for** 和 **while** 循环之间的另一个对比是，虽然 **for** 循环中的测试表达式（expr2）是可选的，但在 **while** 循环中是必需的。如果省略 **while** 循环的控制表达式，编译器会报语法错误。（要编写故意无限的 **while** 循环，必须提供一个始终非零的表达式。最明显的一个就是 while(1)。）

如果可以将 **for** 循环重写为 **while** 循环，反之亦然，为什么两者都存在？应该选择哪一个？一般来说，当你选择 for 循环时，其三个表达式都应操作同一个变量或数据结构，并遵循初始化、测试、增量模式。如果它们不操作同一个变量或不遵循该模式，将它们强行放入 **for** 循环中毫无益处，使用 **while** 循环可能更清晰。（一个循环比另一个更清晰的原因很简单：当你看到 **for** 循环时，你期望看到单个变量的惯用初始化/测试/增量，如果你看到的 **for** 循环最终不符合该模式，你就会被暂时误导。）

## 程序 4.8：计算数字阶乘的程序

```
void main()
{
int M,N;
long int F=1;
clrscr();
printf("enter the number\n");
scanf("%d",&N);
if(N<=0)
F=1;
else
{
for(M=1;M<=N;M++)
F*=M;
}
printf("the factorial of the number is %ld",F); getch();
}
```

## 自我评估问题

- 12. for 循环是退出控制循环。（正确/错误）
- 13. for 循环的“控制变量”不必是整数。（正确/错误）

### 4.8.1 for 循环的嵌套

在 C 中允许嵌套 for 循环，即在一个 for 语句中嵌套另一个 for 语句。例如，两个循环可以嵌套如下：.........

```
........
for(i= 1;i< 10;i++)
{
........
........
for(j= 1;j< 5;j++)
{
......
......
}
........
........
}
```

### 4.9 break 语句和 continue 语句

break 语句的目的是跳出循环（while、do while 或 for 循环）或 switch 语句。当在循环内部遇到 break 语句时，循环会立即退出，程序继续执行循环后紧随的语句。当循环嵌套时，break 只会退出包含它的循环。也就是说，break 只会退出单个循环。

语法：break;

## 程序 4.9：说明 break 语句用法的程序。

```
void main ()
{
int x;
for (x=1; x<=10; x++)
{
if (x== 5)
break; /*break loop only if x== 5 */
printf("%d", x);
}
printf ("\nBroke out of loop");
printf( "at x =%d");
}
```

上述程序显示 1 到 4 的数字，并打印消息“当遇到 5 时跳出循环。”

### continue 语句

continue 语句用于跳过循环体的一部分，继续执行循环的下一次迭代（for、do/while 或 while 循环）。continue 语句不适用于 switch，这与 break 语句不同。与会导致循环终止的 break 不同，continue 会在跳过中间任何语句后，使循环继续执行下一次迭代。

**语法：** continue;

## 程序 4.10：说明 continue 语句用法的程序。

```
void main ( ) {
int x;
for (x=1; x<=10; x++)
{ if (x==5)
continue; /* skip remaining code in loop
only if x == 5 */
printf( "%d\n", x);
}
printf("\nUsed continue to skip");
}
```

上述程序显示 1 到 10 的数字，但数字 5 除外。

## 程序 4.11：交互式求和整数的程序

```
#include <stdio.h>
int main(void)
{
long num;
long sum = 0L; /* initialize sum to zero */
int status;

printf("Please enter an integer to be summed. "); printf("Enter q to quit.\n");
status = scanf("%ld", &num);
while (status == 1)
{
sum = sum + num;
printf("Please enter next integer to be summed. "); printf("Enter q to quit.\n");
status = scanf("%ld", &num);
}
printf("Those integers sum to %ld.\n", sum); return 0;
}
```

### 4.10 总结

在 C 中，默认情况下，语句按顺序逐个执行。但是，我们可以通过使用*控制流结构*来修改该顺序。C 语言具有决策能力，并支持以下称为*控制*或*决策*语句的语句：*goto、if、switch*。**goto** 语句用于在程序中无条件地从一个点分支到另一个点。修改程序控制流的最简单方法是使用 **if** 语句。**switch** 语句在满足要求时，作为编写长 **if** 语句的简单方式。

C 中最基本的*循环*是 **while** 循环。**while** 循环有一个控制表达式，只要该表达式为真，就会执行。**do..while 循环**用于在执行测试之前需要先执行循环体的情况。**for** 循环用于固定次数重复执行一组语句。它是入口控制循环。**break** 语句用于退出任何循环。与会导致循环终止的 **break** 不同，**continue** 会在跳过中间任何语句后，使循环继续执行下一次迭代。

### 4.11 终结问题

- 1. 考虑以下程序片段：

```
x=1;
y=1;
if (n>0)
x=x+1;
y=y-1;
printf("%d %d",x,y);
```

- 如果 n 取值为 (a) 1 和 (b) 0，x 和 y 的值将是多少。
- 2. 不使用复合关系重写以下内容：
  if (grade<=59 && grade>=50)
  second = second + 1;

- 3. 编写一个程序来检查输入的数字是奇数还是偶数。
- 4. 编写以下 C 程序将生成的输出：

```
void main()
{
int i=0, x=0;
while (i<20)
{
if (i%5 == 0)
{
x+=i;
printf("%d\t", i);
}
i++;
}
printf("\nx=%d", x);
}
```

- 5. 编写以下 C 程序将生成的输出：



```
void main()
{
int i=0, x=0;
do
{
if (i%5 == 0)
{
x++;
printf("%d\\t", x);
}
++i;
} while (i<20);
printf("\\nx=%d", x);
}
```

### 4.12 自我评估问题答案

- 1. 标签
- 2. 真
- 3. 假

### 4.13 终端问题答案

- 1. (a) x=2, y=0
- (b) x=1, y=0

```
2. if (grade<=59)
if (grade>=50)
second = second+1;
```

```
3. void main()
{
int no;
printf("enter a number\n");
scanf("%d",&no);
if(no%2==0)
printf("even number\n"); else printf("odd number\n");
}
```

- 4. 0 5 10 15 x = 30
- 5. 1 2 3 4 x = 4

### 4.14 练习

- 1. 用示例解释不同类型的 if 语句。
- 2. 用示例解释 switch 语句的语法。
- 3. 编写一个程序，使用 switch 语句检查给定数字是奇数还是偶数。
- 4. 编写一个程序，使用 if-else 语句找出 3 个数字中的最小值。
- 5. 编写一个程序求一元二次方程的根。
- 6. 比较以下语句
  - a) while 和 do...while
  - b) break 和 continue
- 7. 编写一个程序，使用 while 循环计算给定数字各位数字之和。
- 8. 编写一个程序，读取一个正整数，并使用 do...while 循环确定并打印其二进制等效值。
- 9. 序列中的数字
  1 1 2 3 5 8 13 .......
  称为斐波那契数。编写一个程序，使用 do...while 循环计算并打印前 n 个斐波那契数。
- 10. 找出以下每个片段中的错误（如果有）。假设所有变量都已声明并赋值。
  - (a)
  ```
  while (count != 10);
  {
  count = 1;
  sum = sum + x;
  count = count + 1;
  }
  ```
  - (b)
  ```
  do;
  total = total + value;
  scanf("%f", &value);
  while (value != 999);
  ```
- 11. 编写一个程序，使用 for 循环打印以下输出。(a) 1   (b) 1
  2 22   2
  3 3 3 3 3 3
  4 4 4 4 4 4 4 4
- 12. 编写一个程序，读取 100 人的年龄，并统计年龄在 50 到 60 岁之间的人数。使用 for 和 continue 语句。
- 13. 编写一个程序，使用嵌套 for 循环打印乘法表。

## 第5单元 函数

结构：

- 5.1 简介
- 目标
- 5.2 函数基础
- 5.3 函数原型
- 5.4 递归
- 5.5 函数哲学
- 5.6 总结
- 5.7 终端问题
- 5.8 自我评估问题答案
- 5.9 终端问题答案
- 5.10 练习

### 5.1 简介

在上一单元中，你学习了 C 语言中的控制语句及其用法。你还学习了当问题中存在各种类型的条件和选项时，这些控制语句如何帮助做出决策。

在本单元中，你将学习什么是函数。

函数是一个“黑箱”，我们将程序的一部分锁定在其中。函数背后的理念是，它将程序的一部分模块化，特别是，函数内的代码具有一些有用的属性：

它执行某个明确定义的任务，这对程序的其他部分很有用。它也可能对其他程序有用；也就是说，我们可能能够重用它（而无需重写它）。

程序的其余部分不需要知道函数实现的细节。这可以使程序的其余部分更容易思考。函数执行其任务良好。它可能被编写为比第一个调用它的程序所要求的多做一点，预期调用程序（或其他程序）以后可能需要额外的功能或改进的性能。（重要的是，一个完成的函数要把自己的工作做好，否则可能会不愿意调用它，因此可能无法实现重用性的目标。）

通过将执行有用任务的代码放入函数中，并在程序需要执行该任务的其他部分简单地调用该函数，程序的其余部分变得更加清晰：而不是在执行任务的每个地方都重复一段大型、复杂、难以理解的代码，我们只有一个简单的函数调用，函数的名称提醒我们正在执行哪个任务。

由于程序的其余部分不需要知道函数实现的细节，因此程序的其余部分不关心函数是否以后以某种不同的方式重新实现（只要它继续执行相同的任务，当然！）。这意味着程序的一部分可以被重写，以提高性能或添加新功能（或仅仅是修复错误），而无需重写程序的其余部分。

函数可能是我们在与软件复杂性作斗争中最重要的武器。你会想要学习什么时候适合将处理拆分为函数（以及什么时候不适合），以及如何设置函数接口以最好地实现上述品质：重用性、信息隐藏、清晰性和可维护性。

### 目标：

学习本单元后，你应该能够：

- 解释函数的重要性
- 实现形式参数和实际参数的概念，解释函数声明（函数原型）
- 和函数定义，使用递归的概念
- 解释函数的概念如何减少软件复杂性

### 5.2 函数基础

函数是一个自包含的程序段，用于执行某个特定的、明确定义的任务。每个 C 程序包含一个或多个函数。其中一个函数必须称为 main。程序执行将始终从执行 main 中的指令开始。其他函数将从属于 main，并可能彼此从属。

那么什么定义了一个函数？它有一个你用来调用它的名称，以及一个零个或多个参数或形参的列表。参数（也称为形式参数）或实参是通过它们可以将信息传递给函数的特殊标识符。函数有一个主体，包含执行函数 supposed to perform 的任务的实际指令（语句）；并且它可能会返回一个特定类型的返回值。

一般来说，第一行可以写成

```
data-type name(data-type parameter 1, data-type parameter 2, ..., data-type parameter n)
```

示例 5.1：这是一个非常简单的函数，它接受一个参数，将其乘以 4，并将该值返回。

```
int multbyfour(int x)
{
int retval;
retval = x * 4;
return retval;
}
```

在第一行，我们看到函数的返回类型（int）、函数的名称（multbyfour）以及用括号括起来的函数参数列表。每个参数都有一个名称和一个类型；multbyfour 接受一个参数，类型为 int，名为 x。名称 x 是任意的，仅在 multbyfour 的定义中使用。调用此函数的函数只需要知道期望一个类型为 int 的单个参数；调用者不需要知道函数在内部引用该参数时会使用什么名称。（特别是，调用者不必传递名为 x 的变量的值。）

接下来，我们看到，被熟悉的花括号包围的函数主体本身。这个函数由一个声明（局部变量 retval）和两条语句组成。第一条语句是一个常规表达式语句，它计算并赋值给 retval，第二条语句是一个 return 语句，它导致函数返回到其调用者，并指定函数返回给其调用者的值。

一般来说，return 语句写成

```
return expression
```

return 语句可以返回任何表达式的值，所以我们实际上不需要局部变量 retval；这个函数也可以写成

```
int multbyfour(int x)
{
return x * 4;
}
```





我们如何调用函数？从第一天起我们就一直在非正式地这样做，但现在我们有机会详细地调用一个我们自己编写的函数。函数调用中的参数被称为 *实际参数或实参*，与函数定义第一行出现的形式参数相对。

下面是一个用于调用 multbyfour 的微型骨架程序：

```
#include <stdio.h>
extern int multbyfour(int);
int main()
{
    int i, j;
    i = 5;
    j = multbyfour(i);
    printf("%d\n", j);
    return 0;
}
```

这与我们的其他测试程序非常相似，除了新的一行 extern int multbyfour(int);

这是一个 *外部函数原型声明*。它是一个外部声明，因为它声明了在其他地方定义的内容。（我们已经见过函数 **multbyfour** 的定义实例，但编译器可能尚未见过它。）函数原型声明包含调用者需要知道的关于函数的三个信息：函数名、返回类型和参数类型。由于我们不关心 **multbyfour** 函数将用什么名称来引用其第一个参数，因此无需提及它。（另一方面，如果函数有多个参数，在原型中为它们命名可能更容易记住哪个是哪个，因此名称可以可选地用于函数原型声明。）最后，为了提醒我们这是一个外部声明而不是定义实例，原型前面加上关键字 extern。

函数原型声明的存在让编译器知道我们打算调用这个函数 multbyfour。原型中的信息让编译器能够生成调用函数的正确代码，并且还能让编译器检查我们的代码（例如，确保我们向每个调用的函数传递正确数量的参数）。

在 main 函数体中，函数调用的操作应该很明显：该行 j = multbyfour(i);

调用 multbyfour，将 i 的值作为参数传递给它。当 multbyfour 返回时，返回值被赋给变量 j。（请注意，main 的局部变量 i 的值将变成 multbyfour 的参数 x 的值；这绝对不是问题，而是正常的情况。）

这个例子是用“长形式”写出来的，以使每个步骤都等价。变量 i 其实不是必需的，因为我们完全可以直接调用 j = multbyfour(5);

变量 j 也不是必需的，因为我们完全可以直接调用 printf("%d\n", multbyfour(5));

在这里，对 multbyfour 的调用是一个子表达式，作为 printf 的第二个参数。multbyfour 返回的值会立即传递给 printf。（这里，如同通常情况一样，我们看到了 C 语言中表达式的灵活性和通用性。传递给函数的参数可以是任意复杂的子表达式，而函数调用本身也是一个表达式，可以作为子表达式嵌入到任意复杂的周围表达式中。）

我们应该再多说一点关于参数从调用者传递到函数的机制。从形式上讲，C 是按值调用，这意味着函数接收其参数值的副本。我们可以用一个例子来说明。假设，在我们的 multbyfour 实现中，我们去掉了不必要的 retval 变量，像这样：

```
int multbyfour(int x)
{
    x = x * 4;
    return x;
}
```

我们可能会想，如果我们这样写，当我们调用 j = multbyfour(i); 时，变量 i 的值会发生什么？

当我们的 multbyfour 实现更改 x 的值时，这是否会更改调用者中的 i 的值？答案是否定的。x 接收 i 值的副本，因此当我们更改 x 时，我们不会更改 i。

然而，这条规则有一个例外。当你传递给函数的参数不是单个变量，而是数组时，函数不会接收数组的副本，因此它可以修改调用者中的数组。原因是复制整个数组可能代价太高，此外，函数写入调用者的数组可能很有用，作为一种返回比函数单个返回值所能容纳的更多数据的方式。我们稍后将讨论将数组作为参数传递给函数的更多内容。

程序中可能从不同位置对同一个函数进行多次不同的调用。实际参数可能从一个函数调用到另一个有所不同。但是，在每个函数调用中，实际参数必须与函数定义中的形式参数对应；即，实际参数必须在数量和类型上与相应的形式参数匹配。

## 程序 5.1：查找三个整数中最大值的程序

```
#include<stdio.h>
main()
{
int x, y, z, w;
/* read the integers */
int max(int, int);
printf("\nx= ");
scanf("%d", &x);
printf("\ny= ");
scanf("%d", &y);
printf("\nz= ");
scanf("%d", &z);
/* Calculate and display the maximum value */
w= max(x,y);
printf("\n\nmaximum=%d\n", max(z,w));
}
int max(int a, int b)
{
int c;
c=(a>=b)?a:b;
return c;
}
```

请执行此程序并观察结果。

函数调用可以在程序中跨越多个层级；函数 A 可以调用函数 B，函数 B 可以调用函数 C，以此类推。

## 程序 5.2：检查给定整数是否为完全平方数的程序

```
#include<stdio.h>
main()
{
int psquare(int);
int num;
printf(" Enter the number:");
scanf("%d", &num);

if(psquare(num)) /* main() calls the function psquare() */ {
printf("%d is a perfect square\n");
else
printf("%d is not a perfect square\n");
}
}

int psquare(int x)
{
int positive(int);
float sqr;
if(positive(x)) /* psquare() in turn calls the function positive() */ {
sqr=sqrt(x);
if(sqr-(int)sqr==0)
return 1;
else
return 0;
}
}

int positive(int m)
{
if(m>0)
return 1;
else return 0;
}
```

执行上述程序并观察结果。

在上述程序中，**main** 函数调用函数 psquare()，而 psquare() 又调用函数 positive()，以检查要检查是否为完全平方数的数字是否为正数，然后再进行检查。

**return** 语句可以完全缺失于函数定义中，尽管这通常被视为不良的编程实践。如果函数到达块末尾而未遇到 return 语句，控制权将简单地返回到程序的调用部分，而不返回任何信息。建议使用空 return 语句（不带伴随表达式）。

## 自我评估问题

- 1. 函数 main() 在 C 程序中是可选的。（正确/错误）
- 2. 如果函数在其他地方定义（不在调用它的同一程序中），函数原型必须前面加上关键字 ________。
- 3. 出现在函数定义中的参数称为 _______ 参数，而函数调用时出现的参数是 _______ 参数。
- 4. 返回数据类型、函数名和括号内的形式参数列表由 ________ 分隔。

### 5.3 函数原型

在现代 C 编程中，为你调用的所有函数使用原型声明被视为良好实践。

正如我们提到的，这些原型有助于确保编译器能够为调用函数生成正确代码，同时也让编译器能够捕捉你可能犯的某些错误。

一般来说，函数原型可以写成 `data-type name(type1, type2, ..., type n)`。

示例：
int sample(int, int) 或 int sample(int a, int b);
float fun(int, float) 或 float fun( int a, float b);
void demo(void); 这里 **void** 表示函数既不向调用者返回任何值，也没有任何参数。

如果你在调用者函数定义之后编写函数定义，那么在调用者中需要原型；但如果你在调用者函数定义之前编写函数定义，则原型是可选的。但无论在哪里定义函数，包含函数原型都是良好的编程实践。

如果原型是个好主意，并且我们打算养成习惯，为我们自己编写并调用的函数（例如 multbyfour）编写函数原型声明，那么对于库函数（例如 **printf**）呢？它们的原型在哪里？答案就在我们一直在程序顶部包含的那行样板代码中

```
#include <stdio.h>
```

stdio.h 在概念上是一个充满外部声明和其他信息的文件，涉及“标准 I/O”库函数，包括 **printf**。#include 指令会将 **stdio.h** 中所有被编译器考虑的声明排列起来，就好像我们亲自输入了它们一样。在这些声明中某处，有一个针对 **printf** 的外部函数原型声明，它满足该规则



每个我们调用的函数都应该有一个原型。（对于我们调用的其他标准库函数，会有其他“头文件”需要包含。）最后，关于外部函数原型声明还有一点：我们说过，外部声明与普通变量的定义实例之间的区别取决于关键字 extern 的存在与否。对于函数，情况略有不同。函数的“定义实例”就是函数本身，包括其函数体（即实现函数的声明和语句的花括号括起来的列表）。函数的外部声明，即使没有关键字 extern，也与函数声明完全不同。因此，在函数原型声明中，关键字 extern 是可选的。如果你愿意，可以写 int multbyfour(int)；这与外部函数原型声明 extern int multbyfour(int)；完全一样。（在第一种形式中，没有 extern，一旦编译器看到分号，它就知道不会看到函数体，因此该声明不能是定义。）你可能希望养成在所有外部声明中使用 extern 的习惯，包括函数声明，因为“extern = 外部声明”是一个更容易记住的规则。

### 程序 5.3：说明在调用函数中函数原型是可选的程序。该程序用于将字符从小写转换为大写。

```
#include<stdio.h>
char lower_to_upper(char ch) /* Function definition precedes main()*/ {
char c;
c=(ch>='a' && ch<='z') ? ('A'+ch-'a'):ch;
return c;
}
main()
{
char lower, upper;
/* char lower_to_upper(char lower); */ /* Function prototype is optional here*/
printf("Please enter a lowercase character:");
scanf("%c", &lower);
upper=lower_to_upper(lower);
printf("\nThe uppercase equivalent of %c is %c\n", lower, upper); }
```

### 自我评估问题

- 5.函数原型也称为 _______。
- 6.函数原型是可选的。（正确/错误）
- 7.库函数的函数原型位于相应的 _______ 文件中。
- 8.下面 main() 中调用的函数 fun() 的函数原型是 _______________。

```
main()
{ double x, y, z; ...
z=fun(x, y); ...
}
```

### 5.4 递归

递归是一个函数反复调用自身，直到满足某个指定条件的过程。该过程用于重复计算，其中每个动作都用前一个结果来表示。许多重复性问题都可以以这种形式编写。

要递归地解决问题，必须满足两个条件。首先，问题必须以递归形式编写；其次，问题描述必须包含停止条件。

### 示例 5.3：数的阶乘。

假设我们想要计算正整数 n 的阶乘。我们通常将此问题表示为 n!=1 x 2 x 3 x ... x n。

这也可以写成 n!=n x (n-1)!。这是问题的递归表述，其中所需动作（计算 n!）用之前的结果（假设已知的 (n-1)! 的值）来表示。此外，根据定义，我们知道 0!=1。这个表达式为递归提供了停止条件。

因此，求正整数 n 阶乘的递归定义可以写成：

```
fact(n)={ 1 if n=0
n x fact(n-1) otherwise}
```

### 程序 5.4：查找给定正整数阶乘的程序

```
#include<stdio.h>

main()
{
int n;
long int fact(int);
/* Read in the integer quantity*/
scanf("%d", &n);
/*calculate and display the factorial*/
printf("n!=%ld\n", fact(n));
}
long int fact(int n)
{
if(n==0)
return(1);
else
return (n*fact(n-1));
}
```

请执行此程序并观察结果。

### 示例 5.4：汉诺塔。

汉诺塔是一种使用三根杆和若干不同大小的圆盘进行的游戏。每个圆盘中心都有一个孔，允许它套在任何一根杆上。最初，圆盘按递减大小顺序堆放在最左边的杆上，即最大的在底部，最小的在顶部，如图 5.1 所示。

![](img/c7b2cbb2f955507c006f5e692cf7124e_130_0.png)

图 5.1：汉诺塔示意图

游戏的目标是将圆盘从最左边的杆移动到最右边的杆，且绝不能将较大的圆盘放在较小的圆盘之上。每次只能移动一个圆盘，并且每个圆盘必须始终套在某根杆上。

一般策略是将一根杆视为起点，另一根视为终点。第三根杆将用于中间存储，从而允许圆盘在不将较大圆盘放在较小圆盘之上的情况下移动。假设有 n 个圆盘，按图 5.1 所示从小到大编号。如果圆盘最初堆放在左杆上，则将所有 n 个圆盘移动到右杆的问题可以以以下递归方式表述：

- 1. 将左杆上的顶部 n-1 个圆盘移动到中杆。
- 2. 将第 n 个圆盘（最大的圆盘）移动到右杆。
- 3. 将中杆上的 n-1 个圆盘移动到右杆。

对于任何大于 0 的 n 值（n=0 表示停止条件），该问题都可以求解。

为了编程实现这个游戏，我们首先给杆贴标签，使左杆表示为 L，中杆表示为 C，右杆表示为 R。让我们分别使用 char 类型变量 from、to 和 temp 来指代起点、终点和临时存储的各个杆。

### 程序 5.5：解决汉诺塔问题的递归程序。

```
#include<stdio.h>
main()
{
void Recursive_Hanoi(int, char, char, char);
int n;
printf(" Towers of Hanoi\n\n");
printf(" How many disks?");
scanf("%d", &n);
printf("\n");
Recursive_Hanoi(n, 'L', 'R', 'C');
}

void Recursive_Hanoi(int n, char from, char to, char temp)
{
/* Transfer n disks from one pole to another */
/* n= number of disks
from=origin
to=destination
temp=temporary storage */
if(n>0){
/* move n-1 disks from origin to temporary */ Recursive_Hanoi(n-1, from, temp, to);
/* move nth disk from origin to destination */ printf(" Move disk %d from %c to %c\n", n, from, to);
/* move n-1 disks from temporary to destination */
Recursive_Hanoi(n-1, temp, to, from);
}
return;
}
```

请执行此程序并观察结果

### 自我评估问题

- 9.__________ 是函数反复调用自身，直到满足某个指定条件的过程。
- 10.递归定义中必须存在停止条件。（正确/错误）
- 11.以下程序的输出是 ___________。

```
#include<stdio.h>
main()
{
int n=5;
int fun(int n);
printf("%d\n", fun(n));
}
int fun(int n)
{
if(n==0)
return 0;
else
return (n+fun(n-1));
}
```

### 5.5 函数哲学

什么是好的函数？一个好的“建筑块”最重要的方面是它有一个单一且明确定义的任务要执行。当你发现程序难以管理时，通常是因为它没有被清晰地设计和拆分为函数。将代码下移到函数中的两个明显原因是：

- 1. 它在主程序中出现了多次，因此将其作为函数，只需编写一次，以前出现的几个位置可以替换为对新函数的调用。
- 2. 主程序变得太大，因此可以通过切掉一部分并将其作为函数，变得（presumably）更小、更易于管理。

这两个原因很重要，它们代表了精心选择的函数的显著好处，但它们不足以自动识别一个好的函数。正如我们一直在暗示的那样，一个好的函数至少具有以下两个额外属性：

- 3. 它只执行一个明确定义的任务，并且执行得好。
- 4. 它与程序其余部分的接口是干净且窄的。

属性 3 只是对我们上面说过的两件事的重述。属性 4 表示，调用函数时不应该需要跟踪太多事情。如果你知道一个函数应该做什么，并且它的任务简单且明确定义，那么你只需给它少量信息供其处理，并且它完成后只会返回一两个信息给你。如果你发现自己需要向函数传递大量信息，或者需要记住其内部实现的细节以确保这次它能正常工作，这通常是一个迹象，表明该函数定义得不够充分。（定义不良的函数可能是从一个变得太大的主程序中剥离出来的任意代码块，因此它基本上需要访问该主函数的所有局部变量。）





将程序拆分成函数的整个要点在于，你不必一次性思考整个程序；理想情况下，你一次只需思考一个函数。我们说一个好的函数是一个“黑盒”，这本意是要暗示它所在的“容器”是不透明的——调用者看不到内部（函数内部也看不到外部）。当你调用一个函数时，你只需要知道它做什么，而不需要知道它是如何做到的。当你编写一个函数时，你只需要知道它应该做什么，而不需要知道为什么或者在什么情况下它的调用者会调用它。（在设计函数时，我们或许应该考虑调用者，仅足以确保我们设计的函数易于调用，并且我们没有无意中设置让调用者必须考虑任何内部细节的情况。）

有些函数可能难以编写（如果它们有艰巨的任务，或者很难让它们真正做好），但这种困难应该与函数本身一起被模块化。一旦你写好了一个“艰难”的函数，你就应该能够坐下来放松，看着它在程序其他部分调用时完成那项艰苦的工作。理想情况下，你会欣喜地注意到，既然艰苦的工作可以推迟给这个主力函数，程序的其余部分写起来要容易得多。

（事实上，如果一个难以编写的函数的接口定义良好，你或许可以先编写该函数的一个快速而粗糙的版本，以便开始测试程序的其余部分，然后稍后再回去重写该函数以完成困难的部分。只要函数的原始接口预见到了困难的部分，当你修复该函数时，就不必重写程序的其余部分。）

函数之所以重要，理由远比仅仅节省打字时间要重要得多。有时，我们会编写一个只调用一次的函数，仅仅是因为将其拆分为一个函数能让事情变得更清晰、更容易。

如果你发现困难贯穿整个程序，困难的部分无法被埋藏在黑盒函数中然后被遗忘；如果你发现有涉及多个函数之间复杂交互的困难部分，那么该程序可能需要重新设计。

出于解释的目的，我们迄今似乎只谈论“主程序”及其调用的函数，以及将某段代码从“主程序”移到函数中的理由。但在现实中，显然没有必要将自己局限于两层方案。我们编写的任何函数，通常都适合用子函数、子子函数等来编写。

### 程序 5.6：创建一个连续打印 65 个星号的函数的程序

```c
/* letterhead1.c */
#include <stdio.h>
#define NAME "MEGATHINK, INC."
#define ADDRESS "10 Megabuck Plaza"
#define PLACE "Megapolis, CA 94904"
#define LIMIT 65
void starbar(void); /* prototype the function */

int main(void)
{
starbar();
printf("%s\n", NAME);
printf("%s\n", ADDRESS);
printf("%s\n", PLACE);
starbar(); /* use the function */
return 0;
}

void starbar(void) /* define the function */
{
int count;
for (count = 1; count <= LIMIT; count++)
putchar('*');
putchar('\n');
}
```

## 自评问题

- 12. 通过将问题模块化为不同的子问题。每个子问题可以实现为一个 _______。
- 13. 函数的主要目的是节省打字时间。（正确/错误）

### 5.6 总结

函数是一个自包含的程序段，用于执行某个特定且明确定义的任务。当你发现一个程序难以管理时，通常是因为它没有被清晰地设计和拆分为函数。函数是一个我们将部分程序锁定其中的“黑盒”。函数背后的理念是，它将程序的一部分模块化。函数 main() 是每个 C 程序中必须的。函数原型只不过是函数声明。递归是一个函数反复调用自身的过程，直到满足某个指定条件为止。

### 5.7 终结问题

- 1. 关键字 ‘void’ 的意义是什么？
- 2. 函数声明和函数定义有什么区别？
- 3. 编写一个递归函数，计算从 2 到 10 的偶数之和。
- 4. 编写一个递归定义，求两个数的最大公约数。
- 5. 编写一个递归定义，求第 n 个斐波那契数。斐波那契数列形成一个数字序列，其中每个数字等于前两个数字之和。换句话说，

  Fi = Fi-1 + Fi-2

  其中 F 指的是第 i 个斐波那契数。前两个斐波那契数是 0 和 1，即，F1=0, F2=1；
- 6. 以下程序的输出是什么？

  ```c
  #include<stdio.h>
  main()
  {
  int m, count;
  int fun(int count);
  for(count=1;count<=10;count++) {
  m=fun(count);
  printf("%d", m);
  }
  }
  int fun(int n)
  {
  int x;
  x= n*n;
  return x;
  }
  ```

### 5.8 自评问题答案

- 1. 错误
- 2. extern.
- 3. 形式参数，实际参数
- 4. 逗号。
- 5. 函数声明
- 6. 错误
- 7. 头部
- 8. double fun(double, double);
- 9. 递归。
- 10. 正确
- 11. 15
- 12. 函数
- 13. 错误

### 5.9 终结问题答案

- 1. 'void' 是用于指定函数不返回任何值的关键字。它也可用于指定没有参数。
- 2. 函数声明是向编译器指示函数返回的数据类型、函数名称以及关于参数的指令，而函数定义则是实际编写函数体以及函数头。
- 3.

  ```c
  #include<stdio.h>
  main()
  {
  int n=10;
  int fun(int n);
  printf("%d", fun(n));
  }
  int fun(int n)
  {
  if(n>0) return (n+fun(n-2));
  }
  ```
- 4.

  ```
  gcd(m,n)= {m or n if m=n
  GCD(m, m-n) if m>n
  GCD(n,m) if m<n }
  ```
- 5.

  ```
  fib(i)= { 0 if i=1
  1 if i=2
  fib(i-1)+fib(i-2) otherwise}
  ```
- 6. 显示 1 到 10 的整数的平方。

### 5.10 练习

- 1. 假设函数 F1 在 C 程序中调用函数 F2。函数定义的顺序有任何影响吗？解释。
- 2. 当包含递归函数调用的程序执行时，递归函数中的局部变量是如何被解释的？
- 3. 将以下代数公式表示为递归形式：
  Y = (x1+x2+...+xn)
- 4. 编写一个函数，允许将浮点数提升到整数幂。
- 5. 编写一个函数，使用按值传递技术交换两个数字。该函数的缺点是什么？

## 第 6 单元 存储类

- 结构：
  - 6.1 简介
  - 目标
  - 6.2 存储类和可见性
  - 6.3 自动或局部变量
  - 6.4 全局变量
  - 6.5 静态变量
  - 6.6 外部变量
  - 6.7 总结
  - 6.8 终结问题
  - 6.9 自评问题答案
  - 6.10 终结问题答案
  - 6.11 练习

### 6.1 简介

在上一单元中，你学习了函数。你了解到函数可以如何用于将大问题分解为小问题并求解。你学习了函数如何可以被反复调用并反复使用。在本单元中，你将学习 C 语言中使用的存储类类型。你将学习这些存储类如何有助于使 C 语言成为一种非常强大的计算语言。

变量是程序内部的通信渠道。你在程序的某一点将变量设置为一个值，并在另一点（或几点）再次读取该值。这两点可能位于相邻的语句中，也可能位于程序相隔很远的部分。变量能持续多久？程序中设置和读取部分可以相隔多远，以及变量被设置后能持续多久？取决于变量及其使用方式，你可能希望对这些问题有不同的答案。例如，在某些情况下，引入某些在整个程序中（或在程序的主要部分中，例如两个或多个函数）都被识别的“全局”变量可能是可取的。此类变量的定义方式与通常的“局部”变量不同，局部变量仅在单个函数内被识别。





我们还将考虑静态变量的问题，静态变量可以保留其值，以便函数以后可以重新进入并恢复计算。

最后，我们可能需要根据几个独立的文件开发一个大型多功能程序，每个文件中定义少量函数。在这样的程序中，各个函数可以在单个文件中局部定义和访问，也可以在多个文件中全局定义和访问。

### Objectives

学习本单元后，你应该能够：

- 实现存储类和变量可见性的概念，解释自动变量、全局变量、静态变量和外部变量之间的区别。
- 编译和执行由多个源文件组成的程序。

### 6.2 Storage Classes and Visibility

对变量进行分类有两种方式：按数据类型和按存储类。数据类型指变量所表示的信息类型，例如整数、浮点数、字符等。存储类指变量的持久性及其在程序中的作用域，即变量被识别的程序部分。

本单元讨论了 C 语言中以下几种存储类说明符：全局、自动或局部、静态和外部。为变量建立存储类的确切过程取决于特定的存储类以及程序的组织方式（即单文件与多文件）。

变量的*可见性*决定了程序的其余部分有多少可以访问该变量。你可以安排变量仅在一个函数的一部分、一个函数、一个源文件或程序中的任何位置可见。

你为什么想要限制变量的可见性？为了最大灵活性，如果所有变量都可能随处可见，难道不方便吗？然而，这种安排会*过于*灵活：在程序的任何地方，你都必须跟踪程序其他任何地方声明的所有变量名，以免意外重复使用一个。如果变量错误地持有了错误的值，你将不得不搜索整个程序来查找错误，因为整个程序中的任何语句都可能修改了该变量。你会不断地在程序的两个部分使用像 i 这样的常见变量名而自相踩踏，导致一段代码意外覆盖另一部分代码正在使用的值。

### Self Assessment Questions

- 1. 变量的可见性决定了程序的其余部分有多少可以访问该变量。（正确/错误）
- 2. __________ 类指变量的持久性及其在程序中的作用域，即变量被识别的程序部分。
- 3. 可见性为程序中使用的数据提供安全性。（正确/错误）

### 6.3 Automatic or local variables

在函数的花括号 {} 内声明的变量仅在该函数内可见；在函数内声明的变量称为*局部变量*。它们的作用域局限于该函数。你可以使用关键字 **auto** 来声明自动变量，但这不是必须的。如果程序其他地方的另一个函数声明了同名的局部变量，则它是完全不同的变量，两者不会相互冲突。但是，如果自动变量未以某种方式初始化，则其初始值将不可预测并包含一些垃圾值。

### Program 6.1: Program to find factorial of a number

```
#include<stdio.h>
main()
{
auto int n; /* Here the keyword auto is optional */
long int fact(int);
printf("read the integer n:");
scanf("%d", &n);
printf("\nn!=%ld", fact(n));
}
long int fact(auto int n) /* n is local to the function fact() and auto is optional*/ {
auto int i; /* Here the keyword auto is optional */
auto long int factorial=1; /* Here the keyword auto is optional */ while(n>0)
{
factorial=factorial*n;
n=n-1;
}
return factorial;
}
```

一旦控制权转移出定义自动变量的函数，自动变量就不再保留其值。因此，在函数内分配给自动变量的任何值在函数退出后都会丢失。

### Self Assessment Questions

- 4. 自动变量的作用域在其声明的__________中。
- 5. 一旦控制权转移出定义自动变量的函数，自动变量是否保留其值？（是/否）
- 6. 关键字 auto 在声明自动变量时是必须的。（正确/错误）

### 6.4 Global Variables

在任何函数外部声明的变量是全局变量，它可能在程序的任何位置可见。当你确实希望在程序的任何部分使用变量时，会使用全局变量。声明全局变量时，通常会给它一个更长、更具描述性的名称（而不是像 i 这样通用的名称），以便每次使用它时都会记住它在任何地方都是同一个变量。全局变量中存储的值会一直保留，直到程序结束。（当然，这些值通常仍然可以被覆盖，因此不一定永久保留。）

### Program 6.2: Program to find average length of several lines of text

```
#include<stdio.h>
/* Declare global variables outside of all the functions*/
int sum=0; /* total number of characters */
int lines=0; /* total number of lines */
main()
{
int n; /* number of characters in given line */
float avg; /* average number of characters per line */
void linecount(void); /* function declaration */
float cal_avg(void);
printf("Enter the text below:\n");
while((n=linecount()))>0) {
sum+=n;
++lines;
}

avg=cal_avg();
printf("\nAverage number of characters per line: %5.2f", avg);
}
void linecount(void)
{
/* read a line of text and count the number of characters */
char line[80];
int count=0;
while((line[count]=getchar())!='\n')
++count;
return count;
}
float cal_avg(void)
{
/* compute average and return*/
return (float)sum/lines;
}
```

在上述程序中，变量 sum 和 lines 是全局声明的，因此可以在 main() 和 cal_avg() 两个函数中使用。

### Self Assessment Questions

- 7. 在 main() 函数中声明的变量是全局变量。（正确/错误）
- 8. 全局变量比程序中的自动变量更安全。（正确/错误）

### 6.5 Static Variables

静态变量在单个函数内定义，因此与自动变量具有相同的作用域，即它们局限于声明它们的函数。然而，与自动变量不同，静态变量在整个程序生命周期内保留其值。因此，如果退出函数然后稍后重新进入，该函数内定义的静态变量将保留其先前的值。此功能允许函数在程序执行期间永久保留信息。静态变量可以在函数内以与其他变量相同的方式使用。它们不能在定义函数之外访问。

要声明静态变量，使用关键字 static，如下所示：
static int count;

你可以定义与全局变量同名的自动变量或静态变量。在这种情况下，局部变量优先于全局变量，尽管对局部变量的任何操作都不会影响全局变量的值。

静态变量声明中可以包含初始值。与初始化相关的规则与自动变量或全局变量的初始化相同。它们是：

- 1. 初始值必须是常量，而不是表达式。
- 2. 初始值在程序执行开始时分配给各自的变量。变量在整个程序生命周期内保留这些值，除非在计算过程中分配了不同的值。
- 3. 将零分配给所有声明中未包含显式初始值的静态变量。

### Program 6.3: Program to generate Fibonacci numbers.

```
#include<stdio.h>
main()
{
int count, n;
long int fib(int);
```





```c
printf("\n How many Fibonacci numbers?");
scanf("%d\n", &n);
for(count=1;count<=n;count++)
{
printf("\ni=%d F=%ld", count, fib(count));
}
```

```c
long int fib(int count)
{
/* calculate a Fibonacci number using the formula if i=1, F=0; if i=2, F=1, and F=F1+F2 for i>=3 */
static long int f1=0, f2=1; /* declaration of static variables */ long int f;
if (count==1)
f=0;
else if (count==2)
f=1;
else
f=f1+f2;
f2=f1;

f1=f; /* f1 and f2 retain their values between different calls of the function*/
return f;
}
```

### Self Assessment Questions

- 9. 静态变量和自动变量的作用域相同。(正确/错误)
- 10. ________ 变量在程序的整个生命周期内保留其值。因此，如果函数退出后稍后重新进入，该函数中定义的静态变量将保留其先前的值。
- 11. 默认情况下，静态变量被初始化为 ________。

### 6.6 外部变量

将函数拆分为多个源文件是可能的，以便于维护。当多个源文件合并为一个程序时，编译器必须有一种方法来关联可能用于在多个源文件之间通信的变量。此外，如果变量要用于通信，则必须恰好有一个：你不希望一个源文件中的函数将值存储在名为 externvar 的一个变量中，然后另一个源文件中的另一个函数从另一个名为 externvar 的变量读取。因此，变量应该在一个源文件的一个位置恰好有一个定义实例。如果同一个变量要在其他地方使用（即在其他源文件或文件中），则该变量在其他文件中用外部声明进行声明，这不是定义实例。外部声明告诉编译器，该变量将在当前源文件中使用，但在其他源文件中定义。因此，编译器不会为此变量在当前源文件中分配空间。

要使变量成为在其他地方定义的外部声明，请在其前加上关键字 extern：

```c
extern int j;
```

### 程序 6.4：说明外部变量概念的程序。

将以下程序类型并保存在名为 `externvariables.h` 的源文件中。

```c
int principal=10000;
float rate=5.5;
int time=2;
float interest;
```

将以下程序类型并保存在名为 `demoexternvar.c` 的单独源文件中。

```c
#include<stdio.h>
#include "externvariables.h" /* the source file where the external variables are defined should be included here.*/
main()
{
/* external declarations of the variables which are defined in externvariables.h */
extern int principal;
extern float rate;
extern int time;
extern float interest;
/*compute interest*/
interest= principal*rate*time/100.0;
printf("Interest=%f\n", interest);
}
```

编译 demoexternvar.c 并执行程序。

外部存储类的概念也可以扩展到函数。一个源文件可以访问在任何其他源文件中定义的函数，前提是该源文件被包含在你访问该函数的源文件中。

### 程序 6.5：说明外部函数概念的程序。

将以下程序类型并保存在名为 externfunction.h 的文件中。

```c
void output(void)
{
printf(" Hi, Manipal!\n");
return;
}
```

将以下程序类型并保存在名为 demoexternfun.c 的单独源文件中。

```c
#include<stdio.h>
#include " externfunction.h"
extern void output(void);
main()
{
output();
}
```

编译并执行上述程序并观察结果。但是，在某些 C 编译器中，关键字 extern 是可选的。

### Self Assessment Questions

- 12. 使用外部变量的主要目的是在不同的 __________ 文件中访问同一个变量。
- 13. 编译器不会为在其中访问的外部变量分配内存。(正确/错误)
- 14. 全局变量和外部变量具有相同的作用域。(正确/错误)

### Example 6.1: Here is an example demonstrating almost everything we've seen so far:

```c
int globalvar = 1;
extern int anotherglobalvar;
static int privatevar;
f()
{
int localvar;
int localvar2 = 2;
static int persistentvar;
}
```

这里我们有六个变量，三个在函数外声明，三个在函数 f() 内声明。

**全局变量** 是一个全局变量。我们看到的声明是它的定义实例（它也碰巧包含一个初始值）。**全局变量** 可以在这个源文件的任何地方使用，也可以在其他源文件中使用（只要在那些其他源文件中发出相应的外部声明）。

**另一个全局变量** 是第二个全局变量。它*未*在此定义；它的定义实例（及其初始化）在别处。

**私有变量** 是一个“私有”全局变量。它可以在这个源文件的任何地方使用，但其他源文件中的函数无法访问它，即使它们试图为它发出外部声明。（如果其他源文件试图声明一个名为“私有变量”的全局变量，它们会得到自己的变量；它们不会共享这个。）由于它具有静态生存期且没有显式初始化，privatevar 将被初始化为 0。

localvar 是函数 f() 内的局部变量。它只能在函数 f() 内访问。（如果程序的其他部分声明了一个名为“localvar”的变量，该变量将与我们这里看到的变量不同。）从概念上讲，localvar 每次调用 f() 时都会被“创建”，并在 f() 返回时消失。上次 f() 运行时存储在 localvar 中的任何值都将丢失，下次调用 f() 时将不可用。此外，由于它没有显式初始化器，localvar 的值在每次调用 f() 时通常都是垃圾值。

localvar2 也是局部变量，我们关于 localvar 所说的一切都适用于它，只不过由于其声明包含显式初始化器，它每次调用 f() 时都会被初始化为 2。

最后，persistentvar 同样局限于 f()，但它在 f() 调用之间保持其值。它具有静态生存期但没有显式初始化器，因此其初始值将为 0。

“声明”这一术语是一个一般性术语，涵盖了定义实例和外部声明；定义实例和外部声明是两种不同的声明。此外，任一类型的声明都足以让编译器知道特定变量（或函数）的名称和类型。如果在源文件中有全局变量的定义实例，该源文件的其余部分可以使用该变量而无需发出任何外部声明。只有在未见过定义实例的源文件中，才需要外部声明。

你有时会听到定义实例简称为“定义”，也会听到外部声明简称为“声明”。这些用法略有歧义，因为脱离上下文你无法判断“声明”是泛指声明（可能是定义实例或外部声明），还是特指不是定义实例的外部声明。同样，在 C 中还有其他可以称为“定义”的结构，即预处理器宏、结构体和 typedef 等的定义。

### Program 6.6: Program to illustrate the hiding of variables in blocks

```c
/* hiding.c -- variables in blocks */
#include <stdio.h>
int main()
{
int x = 30;
printf("x in outer block: %d\n", x);
{
int x = 77; /* new x, hides first x */
printf("x in inner block: %d\n", x);
}
printf("x in outer block: %d\n", x);
while (x++ < 33)
{
int x = 100; /* new x, hides first x */
x++;
printf("x in while loop: %d\n", x);
}
return 0;
}
```

### 6.7 Summary

变量是程序内部的通信渠道。存储类指的是变量的持久性及其在程序中的作用域，即变量被识别的程序部分。局部或自动变量的作用域局限于定义它的函数。全局变量在定义它的程序中可能随处可见。静态变量在程序的整个生命周期内保留其值。因此，如果函数退出后稍后重新进入，该函数中定义的静态变量将保留其先前的值。外部变量声明告诉编译器，全局变量将在当前源文件中使用，但在其他源文件中定义。

### 6.8 Terminal Questions

- 1. 列出 C 中可用的一些存储类。
- 2. 头文件的用途是什么？使用头文件是否绝对必要？
- 3. 函数的声明和定义有什么区别？
- 4. 外部声明的意义是什么？
- 5. 你如何证明变量是程序中的通信渠道？

## 6.9 Answers to Self Assessment Questions

- 1. 正确





- 2. 存储
- 3. 真
- 4. 它被声明的函数。
- 5. 否
- 6. 假
- 7. 假
- 8. 假
- 9. 真
- 10. 静态。
- 11. 零
- 12. 源
- 13. 真
- 14. 假

### 6.9 终端问题答案

- 1. automatic, global, static, extern
- 2. 头文件用于在库中单独定义一些变量和函数。如果要访问其中定义的变量和函数，内置头文件是绝对必要的。
- 3. 声明只不过是包含返回数据类型、函数名和参数类型的原型。但定义包含函数头和函数体。
- 4. 外部声明告诉编译器，该变量将在本源文件中使用，但在其他源文件中定义。

5. 你在程序的某一点将变量设置为一个值，在另一点（或多点）再次读取该值。因此，程序中一个点到另一点的信息传递只不过是通信。

### 6.10 练习

- 1. 区分以下内容
  - i. 全局变量和局部变量
  - ii. 自动变量和静态变量
  - iii. 全局变量和外部变量
- 2. 编写一个程序，使用静态变量统计函数被调用的次数。
- 3. 编写一个函数prime，如果其参数是质数则返回1，否则返回零。
- 4. 编写一个函数，将浮点数四舍五入到指定的小数位。例如，数字12.456在四舍五入到两位小数时将得到值12.46。
- 5. 编写一个程序来说明外部变量的概念。

## Unit 7 数组和字符串

### 结构：

- 目标
- 7.2 一维数组
- 将数组传递给函数
- 7.3 多维数组
- 7.4 字符串
- 7.5 摘要
- 7.6 终端问题
- 7.7 自我评估问题答案
- 7.8 终端问题答案
- 7.9 练习

### 7.1 简介

在上一单元中，你学习了C语言中使用的各种存储类类型。你学习了这些存储类在C语言不同场景中的使用方法。在本单元中，你将学习数组和字符串。你将学习数组和字符串是如何形成和操作的。

许多应用程序需要处理具有共同特征的多个数据项。在这种情况下，将数据项放入数组中总是很方便，它们将共享相同的名称。数组是相同类型元素的集合。数组中的所有元素都通过数组名引用。由于数组保存一组数据，对一组数据执行循环和算术运算非常容易。本章涵盖一维数组和二维数组的处理。

### 目标：

学习本单元后，你应该能够：

- 声明、初始化和处理一维数组和二维数组
- 解释字符串以及如何处理它们
- 描述C语言中可用于处理字符串的库函数

### 7.2 一维数组

到目前为止，我们一直在声明简单变量：声明
int i;

声明一个名为i、类型为int的单个变量。也可以声明由多个元素组成的数组。声明
int a[10];

声明一个名为a、由十个元素组成的数组，每个元素类型为int。简单来说，数组是一个可以容纳多个值的变量。你通过使用数字下标来指定任何给定时间你所引用的几个值中的哪一个。（编程中的数组类似于数学中的向量或矩阵。）我们可以用如下图片表示上面的数组a：

a:

[0] [1] [2] [3] [4] [5] [6] [7] [8] [9]

在C语言中，数组是基于零的：10个元素的数组的十个元素编号从0到9。指定数组单个元素的下标只是方括号中的一个整数表达式。数组的第一个元素是a[0]，第二个元素是a[1]，等等。你可以在任何可以使用简单变量名的地方使用这些“数组下标表达式”，例如：

```
a[0] = 10;
a[1] = 20;
a[2] = a[0] + a[1];
```

请注意，带下标的数组引用（即a[0]和a[1]这样的表达式）可以出现在赋值运算符的任一侧。

下标不必是像0或1这样的常量；它可以是任何整数表达式。例如，遍历数组中所有元素很常见：

```
int i;
for(i = 0; i < 10; i = i + 1)
a[i] = 0;
```

此循环将数组a的所有十个元素设置为0。

数组对许多问题非常方便，但C语言不会自动为你做太多事情。特别是，你既不能一次性设置数组的所有元素，也不能将一个数组赋值给另一个数组；以下两种赋值

```
a = 0; /* WRONG */
```

和

```
int b[10];
b = a; /* WRONG */
```

都是非法的。

要将数组的所有元素设置为某个值，你必须像上面的循环示例中那样逐个设置。要将一个数组的内容复制到另一个数组，你也必须逐个复制：

```
int b[10];
for(i = 0; i < 10; i = i + 1)
b[i] = a[i];
```

请记住，对于声明的数组

```
int a[10];
```

不存在元素a[10]；最高元素是a[9]。这是C语言中零基循环也很常见的原因之一。

请注意，for循环for(i = 0; i < 10; i = i + 1)

...

在此情况下正好做你想要的事：它从0开始，数字10（正确地）暗示它经过10次迭代，但小于比较意味着最后一次循环中i设置为9。（比较i <= 9也可行，但不够清晰，因此风格较差。）在迄今的小示例中，我们始终遍历示例数组a的所有10个元素。然而，使用比必需更大的数组很常见，并使用第二个变量来跟踪当前正在使用的数组元素数量。例如，我们可能有一个整数变量

```
int na; /* number of elements of a[] in use */
```

然后，当我们想要对a做某事（例如打印它）时，循环将从0运行到na，而不是10（或a的任何大小）：

```
for(i = 0; i < na; i = i + 1)
printf("%d\n", a[i]);
```

当然，我们必须确保na的值始终小于或等于a中实际声明的元素数量。

数组不仅限于int类型；你可以有char或double或任何其他类型的数组。

以下是数组使用的一个稍大示例。假设我们想要研究掷两个骰子的行为。总点数可以在2到12之间，我们想要统计每个点数出现的频率。我们将使用数组来跟踪计数：a[2]将计算我们掷出2的次数，等等。

我们将通过调用C的随机数生成函数rand()来模拟掷骰子。每次调用rand()时，它都会返回一个不同的伪随机整数。rand()返回的值通常跨度很大，因此我们将使用C的取模（或“余数”）运算符%来生成我们想要范围内的随机数。表达式rand() % 6生成0到5范围内的随机数，rand() % 6 + 1生成1到6范围内的随机数。

### Program 7.1: 模拟掷骰子的程序

```
#include <stdio.h>
#include <stdlib.h>
main()
{
int i;
int d1, d2;
int a[13]; /* uses [2..12] */

for(i = 2; i <= 12; i = i + 1) a[i] = 0;

for(i = 0; i < 100; i = i + 1) {
d1 = rand() % 6 + 1;
d2 = rand() % 6 + 1;
a[d1 + d2] = a[d1 + d2] + 1; }

for(i = 2; i <= 12; i = i + 1) printf("%d: %d\n", i, a[i]);

return 0;
}
```

我们包含头文件<stdio.h>，因为它包含rand()函数所需的声明。我们声明大小为13的数组，以便其最高元素为a[12]。（我们浪费了a[0]和a[1]；这没什么大不了的。）变量d1和d2包含两个单独骰子的点数；我们将它们相加以决定递增数组的哪个单元，在行

```
a[d1 + d2] = a[d1 + d2] + 1;
```

100次掷骰后，我们打印出数组。通常，我们会看到大部分是7，而2和12相对较少。

#### 7.2.1 将数组传递给函数

数组名可以用作函数的参数，从而允许将整个数组传递给函数。要将数组传递给函数，数组名必须单独出现，不带括号或下标，作为函数调用中的实际参数。相应的形式参数以相同的方式编写，尽管它必须在形式参数声明中声明为数组。在将一维数组声明为形式



参数，数组名写成一对空方括号。数组的大小在形式参数声明中未指定。

## Program 7.2

以下程序说明了如何将数组从 main 传递到函数。该程序用于求 n 个浮点数的平均值。

```c
#include<stdio.h>
main()
{
int n, i;
float avg;
float list[100];
float average(int, float[]); /* function prototype */
printf("How many numbers:");
scanf("%d", &n);
printf(" Enter the numbers:");
for(i=1;i<=n;i++)
scanf("%f", &list[i]);
avg=average(n, list); /* Here list and n are actual arguments */
printf("Average=%f\n", avg);
}

float average(int a, float x[])
{
float avg;
float sum=0;
int i;
for(i=0;i<a;i++)
sum=sum+x[i]; /* find sum of all the numbers */
avg=sum/a; /* find average */
return avg;
}
```

## 自我评估问题

- 1. 在 C 中，数组下标从 __________ 开始
- 2. 数组名是一个指针。（正确/错误）
- 3. 以下程序段会出现编译错误吗？（是/否）

```c
int a[5] = {1, 2, 3, 4, 5};
int b[5] = {5, 4, 3, 2, 1};
int c[5][5];
...
c=a+b;
...
```

### 7.3 多维数组

C 语言允许定义任意维度的数组。在本节中，我们将了解二维数组。二维数组最自然的应用之一出现在矩阵的情况中。在 C 中，二维矩阵可以按如下方式声明：

```c
int array[3][6];
```

以下是声明并初始化二维数组的方式。

```c
int array[3][6] = {
{4,5,6,7,8,9},
{1,5,6,8,2,4},
{0,4,4,3,1,1}
};
```

访问此类数组的方式如下：

```c
array[1][4]= -2;
if (array[2][1] > 0) {
printf( "Element [2][1] is %d", array[2][1]);
}
```

请记住，与普通数组一样，二维数组的编号从 0 开始。因此，上述数组的元素从 array[0][0] 到 array[2][5]。

## Program 7.3: 两个矩阵相加的程序

```c
#include <stdio.h>
main()
{
int a[5][5], b[5][5], c[5][5];
int i, j, m, n;
printf("Enter the order of the matrices:");
scanf("%d%d", &m, &n);
printf(" Enter the elements of A matrix:\n");
for(i=0;i<m;i++)
for(j=0;j<n;j++)
scanf("%d", &a[i][j]);
printf("Enter the elements of B matrix:\n");
for(i=0;i<m;i++)
for(j=0;j<n;j++)
scanf("%d", &b[i][j]);
/* Add the matrices */
for(i=0;i<m;i++)
for(j=0;j<n;j++)
c[i][j] = a[i][j] + b[i][j];
/* Print the sum */
printf("The sum of matrices:\n");
for(i=0;i<m;i++)
{
for(j=0;j<n;j++)
printf("%d\t", c[i][j]);
printf("\n");
}
}
```

多维数组的处理方式与一维数组相同，逐元素进行。但是，将多维数组传递给函数时需要注意一些事项。特别是，函数定义中的形式参数声明必须在除第一个下标位置外的所有下标位置中包含显式的大小说明。这些大小说明必须与调用程序中相应的大小说明一致。第一个下标位置可以写成一对空方括号，与一维数组一样。相应的函数原型也必须以同样的方式编写。但在调用函数时，数组名可以作为实际参数传递，如同一维数组的情况。例如：

```c
void process_array (int [][6]); /* function prototype */
void process_array (int array[][6])/*function definition */
{
...
}
```

## 自我评估问题

- 4. 在二维矩阵中，声明中的第一个下标指定 __________ 的数量。
- 5. 二维数组被视为一维数组的数组。（正确/错误）

### 7.4 字符串

在 C 中，字符串由字符数组表示。字符串的末尾用一个特殊字符标记，即空字符，其值为 0。（空字符除了名称外与空指针无关。在 ASCII 字符集中，空字符名为 NULL。）空字符或字符串终止字符由另一个字符转义序列 \0 表示。

由于 C 没有用于操作整个数组（复制、比较等）的内置功能，因此它也只有很少用于操作字符串的内置功能。

事实上，C 唯一真正内置的字符串处理功能是允许我们在代码中使用 *字符串常量*（也称为 *字符串字面量*）。每当我们写一个用双引号括起来的字符串时，C 会自动为我们创建一个包含该字符串的字符数组，并以 \0 字符结尾。例如，我们可以声明并定义一个字符数组，并用字符串常量对其进行初始化：

```c
char string[] = "Hello, world!";
```

在这种情况下，我们可以省略数组的维度，因为编译器可以根据初始化器的大小（14，包括终止符 \0）为我们计算它。然而，这是编译器为我们确定字符串数组大小的唯一情况；在其他情况下，*我们* 必须决定用于存储字符串的数组和其他数据结构有多大。

要对字符串做其他任何事情，我们通常必须调用函数。C 库包含一些基本的字符串操作函数，要了解更多关于字符串的知识，我们将研究这些函数可能的实现方式。

由于 C 永远不允许我们赋值整个数组，我们使用 **strcpy** 函数将一个字符串复制到另一个字符串：

```c
#include <string.h>
char string1[] = "Hello, world!";
char string2[20];
strcpy(string2, string1);
```

目标字符串是 **strcpy** 的第一个参数，因此对 **strcpy** 的调用模拟了赋值表达式（目标在左侧）。请注意，我们必须分配足够大的 string2 来容纳要复制到其中的字符串。另外，在任何使用标准库字符串处理函数（如 **strcpy**）的源文件顶部，都必须包含以下行

```c
#include <string.h>
```

该行包含这些函数的外部声明。

由于 C 也不允许我们比较整个数组，因此我们也必须调用函数来完成此操作。标准库的 **strcmp** 函数比较两个字符串，如果它们相同则返回 0，如果第一个字符串按字母顺序“小于”第二个字符串则返回负数，如果第一个字符串“大于”第二个字符串则返回正数。（粗略地说，一个字符串“小于”另一个字符串的意思是它会先出现在字典或电话簿中，尽管存在一些例外。）以下是一个示例：

```c
char string3[] = "this is";
char string4[] = "a test";
if (strcmp(string3, string4) == 0)
    printf("strings are equal\n");
else
    printf("strings are different\n");
```

这段代码片段将打印“strings are different”。请注意，**strcmp** 不返回布尔值、真/假、零/非零答案，因此不建议编写类似

```c
if (strcmp(string3, string4))
```

...

因为它的行为会与你合理预期的相反。（尽管如此，如果你开始阅读他人的代码，你可能会遇到类似 if(strcmp(a, b)) 或 even if(!strcmp(a, b)) 的条件语句。第一个在字符串不相等时执行某些操作；第二个在字符串相等时执行某些操作。如果你暂时假装 **strcmp** 的名字是 **strdiff**，就可以更容易地阅读这些代码。）

另一个标准库函数是 **strcat**，用于连接字符串。它并不是将两个字符串连接在一起并给你一个第三个新字符串；它真正做的是将一个字符串追加到另一个字符串的末尾。（如果它给你一个新字符串，就必须在某处为其分配内存，而标准库字符串函数通常不会自动为你这样做。）以下是一个示例：

```c
char string5[20] = "Hello, ";
char string6[] = "world!";
printf("%s\n", string5);
strcat(string5, string6);
printf("%s\n", string5);
```

第一次调用 **printf** 打印“Hello, ”，第二次打印“Hello, world!”，表明 string6 的内容已被追加到 string5 的末尾。请注意，我们为 string5 声明了额外空间，以便为追加的字符腾出位置。

如果你有一个字符串并想知道其长度（也许是为了检查它是否适合你为其分配的其他数组），可以调用 **strlen**，它返回字符串的长度（即其中的字符数），不包括 \0：

```c
char string7[] = "abc";
int len = strlen(string7);
printf("%d\n", len);
```

最后，你可以使用 **printf** 和 %s 格式说明符打印字符串，就像我们在这些示例中已经做的那样（例如 printf("%s\n", string5);）。

由于字符串只是一个字符数组，我们刚刚看到的所有字符串处理函数都可以相当简单地编写，使用的技术不会比我们已知的更复杂。事实上，研究这些函数可能的实现方式非常有教育意义。以下是 **strcpy** 的一个版本：

```c
mystrcpy(char dest[], char src[])
{
int i = 0;
```



while(src[i] != '\0')
{
	dest[i] = src[i];
	i++;
}
dest[i] = '\0';

我们将其命名为 mystrcpy 而不是 strcpy，以免与标准库中已有的版本冲突。其操作很简单：它一次查看 src 字符串中的一个字符，只要它们不是 \0，就将它们逐个赋值给 dest 字符串中对应的位置。完成后，它通过追加 \0 来终止 dest 字符串。（退出 while 循环后，i 保证比 src 中最后一个字符的下标大 1。）为了对比，下面是使用 for 循环编写相同代码的一种方式：

```
for(i = 0; src[i] != '\0'; i++)
dest[i] = src[i];
dest[i] = '\0';
```

第三种可能是将对终止 \0 字符的测试从 for 循环头移到循环体中，使用显式的 if 和 break 语句，这样我们可以在赋值后执行测试，因此可以在循环内使用赋值语句也将 \0 复制到 dest：for(i = 0; ; i++)

```
{
	dest[i] = src[i];
	if(src[i] == '\0')
	break;
}
```

（实际上，编写 strcpy 的方法有很多，很多。许多程序员喜欢将赋值和测试合并，使用类似 (dest[i] = src[i]) != '\0' 的表达式）

下面是 strcmp 的一个版本：

```
mystrcmp(char str1 [], char str2 [])
{
int i = 0;

while(1)
{
if(str1[i] != str2[i])
return str1[i] - str2[i];
if(str1[i] == '\0' || str2[i] == '\0') return 0;
i++;
}
}
```

字符是逐个比较的。如果某个位置上的两个字符不同，则字符串不同，并且如果第一个字符串（str1）在字母顺序上小于第二个字符串，我们应该返回一个小于零的值。由于 C 中的字符由其数字字符集值表示，并且大多数合理的字符集都按字母顺序为字符分配值，我们可以简单地将两个不同的字符相减：如果 str1 的第 i 个字符小于 str2 中对应的字符，表达式 str1[i] - str2[i] 将产生负结果。（事实证明，在比较大写和小写字母时，这会表现得有点奇怪，但这是传统方法，标准版本的 strcmp 倾向于使用。）如果字符相同，我们继续循环，除非我们刚刚比较的字符都是 \0，在这种情况下，我们到达了两个字符串的末尾，并且它们相等。请注意，我们使用了乍看之下可能是无限循环的结构——控制表达式是常量 1，它始终为真。实际情况是，循环会运行直到两个 return 语句中的一个跳出它（以及整个函数）。还要注意，当一个字符串比另一个长时，第一个测试会注意到这一点（因为一个字符串在 [i] 位置包含一个真实字符，而另一个包含 \0，它们不相等），返回值将通过从 0 中减去真实字符的值（或反过来）来计算。（因此，较短的字符串将被视为“小于”较长的字符串。）

最后，下面是 strlen 的一个版本：

```
int mystrlen(char str[])
{
int i;
for(i = 0; str[i] != '\0'; i++)
{
}
return i;
```

在这种情况下，我们所要做的就是找到终止字符串的 \0，结果发现 for 循环的三个控制表达式完成了所有工作；循环体中无事可做。因此，我们使用一对空花括号 {} 作为循环体。等价地，我们可以使用一个空语句，即一个分号：

```
for(i = 0; str[i] != '\0'; i++)
;
```

到目前为止我们所看到的一切都来自 C 的标准库。作为最后一个示例，让我们编写一个 substr 函数，用于从较大的字符串中提取子字符串。我们可能会这样调用它：

```
char string8[] = "this is a test";
char string9[10];
substr(string9, string8, 5, 4);
printf("%s\n", string9);
```

其思路是提取长度为 4 的子字符串，从 string8 的第 5 个字符（从 0 开始计数）开始，并将子字符串复制到 string9。与 strcpy 一样，我们有责任声明目标字符串（string9）足够大。下面是 substr 的一个实现。不出所料，它与 strcpy 非常相似：

```
substr(char dest[], char src[], int offset, int len)
{
int i;
for(i = 0; i < len && src[offset + i] != '\0'; i++)
dest[i] = src[i + offset];
dest[i] = '\0';
}
```

如果将此代码与 mystrcpy 的代码进行比较，你会发现唯一的区别是字符是从 src[offset + i] 而不是 src[i] 获取的，并且循环在复制了 len 个字符后停止（或者当 src 字符串字符用完时停止，以先发生者为准）。在处理字符串时，牢记字符和字符串之间的区别很重要。我们还必须偶尔记住字符的表示方式，以及字符值与整数之间的关系。

正如我们多次提到的，字符在内部表示为一个小整数，其值取决于所使用的字符集。例如，我们可能会发现 'A' 的值为 65，'a' 的值为 97，'+' 的值为 43。（这些实际上是 ASCII 字符集中的值，大多数计算机都使用它。但是，你不需要学习这些值，因为绝大多数时间，你使用字符常量来引用字符，编译器会为你处理这些值。使用字符常量而非原始数值也会使你的程序更具可移植性。）

我们可能也提到过，字符和字符串之间有很大区别，即使是只包含一个字符（\0 除外）的字符串也是如此。例如，'A' *不* 与 "A" 相同。为了强调这一点，让我们通过几个示例来说明。

如果你有一个字符串：
char string[] = "hello, world!";
你可以通过以下方式修改其第一个字符：
string[0] = 'H';

（当然，第一个字符并没有什么神奇之处；你可以用这种方式修改字符串中的任何字符。但请注意，这样原地修改字符串并不总是安全的）由于你正在替换一个字符，你需要一个字符常量，'H'。写 string[0] = "H"; /* WRONG */ 将是 *不* 正确的。

因为 "H" 是一个字符串（字符数组），而不是一个单字符。（赋值的目标 string[0] 是 char，但右侧是一个字符串；这些类型不匹配。）

另一方面，当你需要一个字符串时，必须使用字符串。要打印一个换行符，可以调用
printf("\n");

调用
printf('\n'); /* WRONG */
将是 *不* 正确的。
printf 始终希望其第一个参数是一个字符串。（作为最后一个示例，putchar 需要一个单字符，因此 putchar('\n') 是正确的，而 putchar("\n") 是不正确的。）

我们还必须记住字符串和整数之间的区别。如果我们将字符 '1' 视为整数，也许通过说
int i = '1';

我们可能会 _不_ 在 i 中得到值 1；我们会得到机器字符集中字符 '1' 的值。（在 ASCII 中，它是 49。）当我们确实需要查找数字字符的数值（或者反过来，获取具有特定值的数字字符）时，我们可以利用这样一个事实：在 C 使用的任何字符集中，数字字符的值，无论它们是什么，都是连续的。换句话说，无论 '0' 和 '1' 具有什么值，'1' - '0' 都将是 1（显然，'0' - '0' 将是 0）。因此，对于存储某个数字字符的变量 c，表达式

```
c - '0'
```

将给出其值。（同样，对于整数值 i，i + '0' 将给出相应的数字字符，只要 0 <= i <= 9。）

正如字符 '1' 不是整数 1 一样，字符串 "123" 也不是整数 123。当我们有一串数字字符时，可以通过调用标准函数 atoi 将其转换为相应的整数：

```
char string[] = "123";
int i = atoi(string);
int j = atoi("456");
```

## 自我评估问题：

- 6. 以下程序会出现编译错误吗？（是/否）。char str1[10];
  str1="Hello, world";
  printf("%s", str1);





- 7. 用于将一个字符串复制到另一个字符串的库函数是 _______________。
- 8. 库函数 atoi 可用于任何字符串。（正确/错误）

### 7.5 总结

数组是一个可以容纳多个值的变量。在 C 语言中，数组从零开始索引。数组名可以作为函数的参数，从而允许将整个数组传递给函数。C 语言允许定义任意维度的数组。二维数组最自然的应用之一出现在矩阵的情况中。C 语言中的字符串由字符数组表示。C 语言内置了库函数来执行一些字符串操作。

### 7.6 终结问题

- 1. 编写一个程序，对一个数的平方进行 10 次累加求和。
- 2. 以下声明中的数组可以容纳多少个元素？
  `int a[3][4][5];`
- 3. 以下数组声明和初始化是否正确？
  `int a[2][2]={1,2,3,4};`
- 4. 当你将数组作为参数传递给函数时，整个数组会被复制并可供函数使用。请证明该陈述是正确还是错误。
- 5. 编写一个使用循环进行数组处理的程序。

### 7.7 自我评估问题答案

- 1. 0
- 2. 正确
- 3. 是
- 4. 行
- 5. 正确
- 6. 编译错误
- 7. strcpy
- 8. 错误

### 7.8 终结问题答案

1. 
```c
#include<stdio.h>
main()
{

int i=0, sum=0, x; printf("Enter a number:");
scanf("%d", &x);
while(i<10)
{
sum+=x*x;
i++;
}
printf("Sum=%d", sum);
}
```

2. 60

3. 是的，它是正确的。

4. 该陈述是错误的。

5. // 用于数组处理的循环

```c
#include <stdio.h>
#define SIZE 10
#define PAR 72
int main(void)
{
int index, score[SIZE];
int sum = 0;
float average;
printf("Enter %d golf scores:\n", SIZE);
for (index = 0; index < SIZE; index++)
scanf("%d", &score[index]); /*read in the ten scores
printf("The scores read in are as follows:\n");
for (index = 0; index < SIZE; index++)
printf("%5d", score[index]); /*verify input
printf("\n");
for (index = 0; index < SIZE; index++)
sum += score[index]; /*add them up
average = (float) sum / SIZE; /* time-honored method
printf("Sum of scores = %d, average = %.2f\n", sum, average);
printf("That's a handicap of %.0f.\n", average - PAR);
return 0;
}
```

### 7.9 练习

- 1. 编写一个程序，统计给定字符串中元音字母和辅音字母的数量。
- 2. 编写一个程序，将一组数字按升序排列。
- 3. 编写一个程序，计算两个矩阵的乘积。
- 4. 编写一个程序，将给定字符串按字母顺序重写。
- 5. 编写一个程序，转置给定的矩阵。

## 第 8 单元 指针 – I

结构：
- 8.1 简介
- 目标
- 8.2 指针基础
- 8.3 指针与一维数组
- 指针运算
- 指针减法与比较
- 指针与一维数组的相似之处
- 8.4 总结
- 8.5 终结问题
- 8.6 自我评估问题答案
- 8.7 终结问题答案
- 8.8 练习

### 8.1 简介

在上一单元中，你学习了数组和字符串。你学习了如何声明和操作数组和字符串，使 C 成为一种更简单、更强大的编程语言。在本单元中，你将学习指针，这是另一个使 C 成为最强大编程语言的有用主题。你将学习指针的基础知识和指针运算。

指针是一个指向或引用另一个变量的变量。也就是说，如果我们有一个类型为“指向 int 的指针”的指针变量，它可能指向 int 变量 i，或 int 数组 a 中的任何一个位置。给定一个指针变量，我们可以提出诸如“此指针指向的变量的值是什么？”之类的问题。

我们为什么想要一个引用另一个变量的变量？为什么不直接使用那个变量本身呢？指针在 C 语言中被频繁使用，因为它们有许多有用的应用。例如，指针可用于在函数及其引用点之间来回传递信息。特别是，指针提供了一种通过函数参数从函数返回多个数据项的方法。指针还允许将对其他函数的引用指定为给定函数的参数。这相当于将函数作为参数传递给给定函数。

指针还与数组密切相关，因此提供了访问单个数组元素的另一种方式。当我们使用指针来访问单个数组元素时，指针能使程序更高效。在本单元中，你将学习指针的基础知识及其在一维数组中的用法。

## 目标：

学习本单元后，你应该能够：

- 在程序中实现指针
- 编写与数组相关并使用指针的程序
- 求解并说明 C 语言中指针运算的用法
- 指出指针与一维数组之间的相似之处

### 8.2 指针基础

指针是一个包含另一个变量在内存中地址的变量。我们可以拥有指向任何变量类型的指针。在学习指针之前，你应当注意实现指针时经常使用的某些符号。我们使用符号 &，它给出“变量的地址”，被称为一元运算符或单目运算符。我们使用另一个符号 *，它给出“指针所指向对象的内容”，我们称其为间接运算符或解引用运算符。

使用指针首先要做的事情是声明一个指针变量，将其设置为指向某个位置，最后操作它所指向的值。一个简单的指针声明具有以下通用格式：

```
datatype *variablename
```

其中 datatype 表示指针 variablename 所指向的数据类型。简单来说，variablename 保存类型为 datatype 的值的地址。

例如，

```
int *ip;
```

此声明与我们之前的声明类似，有一个明显的区别：即星号。星号意味着 ip，即我们声明的变量，不是 int 类型，而是指向 int 的指针类型。（另一种看法是，*ip，即我们将看到的由 ip 指向的值，将是一个 int。）

我们可以将设置指针变量指向另一个变量视为一个两步过程：首先生成指向该其他变量的指针，然后将这个新指针赋值给指针变量。我们可以说（但在表述时需小心）指针变量有一个值，其值是“指向该其他变量的指针”。当我们看到如何生成指针值时，这将更有意义。

指针（即指针值）是通过“取地址”运算符 & 生成的，我们也可以将其视为“指向”运算符。我们通过声明（并初始化）一个 int 变量 i，然后将 ip 设置为指向它来演示这一点：

```
int i = 5;
ip = &i;
```

赋值表达式 ip = &i; 包含“两步过程”的两个部分：&i 生成指向 i 的指针，赋值运算符将新指针赋值给（即放入）变量 ip。现在 ip“指向” i，我们可以用这张图来演示：

![](img/c7b2cbb2f955507c006f5e692cf7124e_187_0.png)

i 是 int 类型的变量，因此其框中的值是一个数字，5。ip 是指向 int 的指针类型的变量，因此其框中的“值”是一个指向另一个框的箭头。再次回到设置指针变量的“两步过程”：& 运算符为我们绘制指向 i 框的箭头，赋值运算符 =，其左侧是指针变量 ip，将箭头的另一端固定在 ip 的框中。

我们使用“内容”运算符 * 来发现指针所指向的值。放在指针前面时，* 运算符访问该指针所指向的值。换句话说，如果 ip 是一个指针，那么表达式 *ip 将给出 ip 所指向的变量或位置中的任何内容。例如，我们可以写类似 printf("%d\n", *ip); 的东西；

这将打印 5，因为 ip 指向 i，而 i 目前是 5。

（你可能会疑惑，星号 * 既是乘法运算符，又如何能成为指针内容运算符。这里没有歧义：当它位于两个变量之间时，它是乘法运算符；当它位于单个变量前面时，它是内容运算符。这种情况类似于减号：在两个变量或表达式之间，它是减法运算符，但在单个运算符或表达式前面，它是否定运算符。你可能会听到用于描述这些不同角色的技术术语是一元和二元：二元运算符作用于两个操作数，通常位于其两侧，而一元运算符作用于单个操作数。）





“取内容”运算符 * 不仅可以通过指针获取值，还可以通过指针设置值。我们可以写类似 *ip = 7; 的内容，

这意味着“将 ip 所指向的内容设置为 7。”同样，* 告诉我们去 ip 所指向的位置，但这次，该位置不是用来获取值的——因为我们在赋值运算符的左侧，所以 *ip 告诉我们要存储的位置。（这种情况与我们已经看到的数组下标表达式（如 a[3]）没有区别，它们可以出现在赋值语句的两边。）

赋值 *ip = 7 的结果是 i 的值变为 7，图像变为：

![](img/c7b2cbb2f955507c006f5e692cf7124e_188_0.png)

如果我们再次调用 printf("%d\n", *ip)，现在它将打印 7。

此时，你可能会问，如果我们想将 i 设置为 7，为什么不直接这样做？我们接下来将开始探讨这一点，但首先让我们注意改变指针（即改变它指向的变量）和改变它所指向位置的值之间的区别。当我们写 *ip = 7 时，我们改变了 ip 所指向的值，但如果我们声明另一个变量 j：

```
int j = 3;
```

并写

```
ip = &j;
```

我们就改变了 ip 本身。图像现在如下所示：

![](img/c7b2cbb2f955507c006f5e692cf7124e_188_1.png)

当我们说指针赋值改变了“指针所指向的内容”时，必须小心。我们之前的赋值

```
*ip = 7;
```

改变了 ip 所指向的值，但这个较新的赋值 ip = &j;

改变了 ip 指向的变量。诚然，“ip 所指向的内容”已经改变，但这次改变的原因不同。i（仍然是 7）和 j（仍然是 3）都没有改变。（改变的是 ip 的值。）如果我们再次调用

```
printf("%d\n", *ip);
```

这次它将打印 3。

我们也可以将指针值赋给其他指针变量。如果我们声明第二个指针变量：

```
int *ip2;
```

那么我们可以说

```
ip2 = ip;
```

现在 ip2 指向 ip 指向的地方；我们本质上制作了箭头的一个“副本”：

![](img/c7b2cbb2f955507c006f5e692cf7124e_189_0.png)

现在，如果我们将 ip 重新指向 i：ip = &i;

两个箭头指向不同的位置：

![](img/c7b2cbb2f955507c006f5e692cf7124e_190_0.png)

我们现在可以看到，这两个赋值

```
ip2 = ip;
```

和

```
*ip2 = *ip;
```

做两件非常不同的事情。第一个会使 ip2 再次指向 ip 指向的地方（换句话说，再次指回 i）。第二个会在 ip2 所指向的位置存储 ip 所指向的值的副本；换句话说（如果 ip 和 ip2 分别仍然指向 i 和 j），它会将 j 设置为 i 的值，即 7。

在脑海中清楚地区分 *指针* 和 *它所指向的内容* 非常重要。不能混淆它们。你不能通过写类似这样的内容来“将 ip 设置为 5”：

```
ip = 5; /* WRONG */
```

5 是整数，但 ip 是指针。你可能想要“将 ip 所指向的值设置为 5”，你可以通过写来表达：

```
*ip = 5;
```

同样，你不能通过写 printf("%d\n", ip); /* WRONG */ 来“查看 ip 是什么”。

同样，ip 是指向 int 的指针，但 %d 期望一个 int。要打印 ip 所指向的内容，请使用 printf("%d\n", *ip);

最后，关于指针声明的几点补充说明。指针声明中的 * 与取内容运算符 * 有关，但不同。在声明指针变量 int *ip; 之后，表达式 ip = &i 设置 ip 所指向的内容（即它指向的位置），而表达式 *ip = 5 设置 ip 所指向位置的值。另一方面，如果我们声明一个指针变量并包含初始化器：int *ip3 = &i;

我们正在为 ip3 设置初始值，即 ip3 将指向的位置，因此该初始值是一个指针。（换句话说，声明 int *ip3 = &i; 中的 * 不是取内容运算符，而是指示 ip3 是指针的标记。）如果你有一个包含初始化的指针声明，并且你有机会将其拆分为简单的声明和常规赋值，请这样做：

```
int *ip3;
ip3 = &i;
```

不要写

```
int *ip3;
*ip3 = &i;
```

否则你将试图混淆指针和它所指向的值。另外，当我们写 int *ip; 时，虽然星号影响 ip 的类型，但它与标识符名称 ip 相关联，而不是与左侧的类型 int 相关联。要一次声明两个指针，声明如下：

```
int *ip1, *ip2;
```

有些人这样写指针声明：

```
int* ip;
```

这对一个指针有效，因为 C 基本上忽略空白。但如果你写

```
int* ip1, ip2; /* PROBABLY WRONG */
```

它将声明一个指向 int 的指针 ip1 和一个普通的 int ip2，这可能不是你的本意。

这一切有什么用？如果仅仅是为了将 i 之类的变量从 5 改为 7，那用处不大。它的用处之一是，出于各种原因，我们不知道确切想要改变哪个变量。

## 程序 8.1：一个简单的程序，用于说明两个整数变量、它们对应的地址及其关联指针之间的关系。

```
#include<stdio.h>
main()
{
int x=5;
int y;
int *px; /* pointer to an integer */
int *py; /* pointer to an integer */
px=&x; /* assign address of x to px */
y=*px; /* assign value of x to y */
py=&y; /* assign address of y to py */
printf("\nx=%d &x=%u px=%u *px=%d", x, &x, px, *px);
printf("\ny=%d &y=%u py=%u *py=%d", y, &y, py, *py);
}
```

执行此程序并观察结果。

## 自我评估问题

- 1. 解引用运算符也称为 _______________。
- 2. 指针是包含另一个变量地址的变量。（正确/错误）
- 3. 判断以下语句是否正确：（正确/错误）int a, b; b=&a；
- 4. 取内容运算符 * 不仅可以通过指针获取值，还可以通过指针设置值。（正确/错误）

### 8.3 指针和一维数组

指针不必指向单个变量。它们也可以指向数组的单元格。例如，我们可以写

```
int *ip;
int a[10];
ip = &a[3];
```

这样 ip 就会指向数组 a 的第四个单元格（记住，数组是从 0 开始的，所以 a[0] 是第一个位置）。我们可以这样说明情况：

![](img/c7b2cbb2f955507c006f5e692cf7124e_194_0.png)

我们将像上一节中使用那个 ip 一样使用这个 ip：*ip 给出 ip 所指向的内容，在此例中即 a[3] 中的值。

### 8.3.1 指针运算

一旦我们有了一个指向数组的指针，就可以开始进行指针运算了。假设 ip 是指向 a[3] 的指针，我们可以给 ip 加 1：

```
ip + 1
```

给指针加 1 是什么意思？在 C 中，它给出指向下一个单元格的指针，在此例中是 a[4]。为了说明这一点，让我们将这个新指针赋给另一个指针变量：

```
ip2 = ip + 1;
```

现在图像如下所示：

![](img/c7b2cbb2f955507c006f5e692cf7124e_195_0.png)

如果我们现在执行

```
*ip2 = 4;
```

我们就将 a[4] 设置为 4。但不需要将新指针值赋给指针变量才能使用它；我们也可以计算一个新指针值并立即使用：

```
*(ip + 1) = 5;
```

在最后这个例子中，我们又更改了 a[4]，将其设置为 5。需要括号，因为一元“取内容”运算符 * 的优先级高于加法运算符（即结合更紧密）。如果我们写 *ip + 1，没有括号，我们将获取 ip 所指向的值，并向该值加 1。另一方面，表达式 *(ip + 1) 访问 ip 所指向的值之后的下一个值。

既然我们可以给指针加 1，那么我们也可以加减其他数字，这并不奇怪。如果 ip 仍然指向 a[3]，那么

```
*(ip + 3) = 7;
```

将 a[6] 设置为 7，并且

```
*(ip - 2) = 4;
```

将 a[1] 设置为 4。





如前所述，我们给 ip 加上了 1，并将新指针赋值给 ip2，但我们完全可以给指针加 1 并改变同一个指针：ip = ip + 1；

现在 ip 指向它原来位置之后的一个位置（如果在此期间我们没有修改它，则是 a[4]）。这些快捷方式也适用于指针：我们也可以使用以下方式递增指针：

```
ip += 1;
```

或

```
ip++;
```

当然，指针不仅限于 int。使用指向其他类型（尤其是 char）的指针非常常见。

### 示例 8.1：下面是一个使用指针逐字符比较两个字符串的程序片段。

```
char *p1 = &str1[0], *p2 = &str2[0];
while(1)
{
if(*p1 != *p2)
return *p1 - *p2;
if(*p1 == '\0' || *p2 == '\0')
return 0;
p1++;
p2++;
}
```

自增运算符 ++（及其伴随运算符 --）使一次完成两件事变得容易。我们见过类似 a[i++] 的惯用法，它访问 a[i] 并同时递增 i，使其引用数组 a 的下一个单元。我们可以对指针做同样的事情：像 *ip++ 这样的表达式让我们访问 ip 所指向的内容，同时递增 ip，使其指向下一个元素。前置递增形式也适用：*++ip 先递增 ip，然后访问它所指向的内容。同样，我们可以使用 *ip-- 和 *--ip 等表示法。

### 示例 8.2：下面是一个使用指针将一个字符串复制到另一个字符串的程序片段：

```
char *dp = &dest[0], *sp = &src[0];
while(*sp != '\0')
*dp++ = *sp++;
*dp = '\0';
```

（一个常见的问题是：表达式 *p++ 是递增 p 还是递增它所指向的内容。答案是它递增 p。要递增 p 所指向的内容，可以使用 (*p)++。）

进行指针运算时，必须记住指针所指向数组的大小，以免指向数组外部。如果数组 a 有 10 个元素，则不能访问 a[50]、a[-1] 甚至 a[10]（请记住，10 元素数组的有效下标范围是 0 到 9）。同样，如果 a 有 10 个元素且 ip 指向 a[3]，则不能计算或访问 ip + 10 或 ip - 5。（有一种特殊情况：在这种情况下，你可以计算，但不能访问，指向数组末尾之后不存在元素的指针，即 &a[10]。在进行指针比较时，这将很有用，我们将在下一节讨论。）

### 程序 8.2：说明数组与指针关系的程序。

```
#include<stdio.h>
main()
{
int a[10];
int i;
for(i=0;i<10;i++)
scanf("%d",&a[i]);
for(i=0;i<10;i++)
printf("\ni=%d a[i]=%d *(a+i)=%d &a[i]=%u a+i=%u", i, a[i], *(a+i), &a[i], a+i); }
```

执行此程序并观察结果。

#### 8.3.2 指针减法与比较

如前所述，你可以将整数加到指针上以获得一个新指针，指向原位置之后的某个位置（只要它们在同一个数组中）。例如，你可以写
ip2 = ip1 + 3;

运用一点代数知识，你可能会想知道
ip2 - ip1 = 3

答案是肯定的。当你减去两个指针时，只要它们指向同一个数组，结果就是它们之间相隔的元素个数。你还可以询问（同样，只要它们指向同一个数组）一个指针是否大于或小于另一个：如果一个指针指向另一个指针之后的位置，则它“大于”另一个指针。你还可以比较指针的相等与不相等：如果两个指针指向同一个变量或数组中的同一个单元，则它们相等；否则（显然）不相等。（在测试相等或不相等时，两个指针不必指向同一个数组。）

指针比较的一个常见用途是使用指针复制数组。

### 示例 8.3：下面是一个代码片段，它使用指针将 10 个元素从 array1 复制到 array2。它使用一个结束指针 endptr 来跟踪何时应停止复制。

```
int array1[10], array2[10];
int *ip1, *ip2 = &array2[0];
int *endptr = &array1[10];
for(ip1 = &array1[0]; ip1 < endptr; ip1++)
*ip2++ = *ip1;
```

如前所述，不存在元素 array1[10]，但计算指向这个（不存在）元素的指针是合法的，只要我们仅在像这样的指针比较中使用它（也就是说，只要我们从不尝试获取或存储它所指向的值）。

### 程序 8.3：在以下程序中，两个不同的指针变量分别指向整数数组的第一个元素和最后一个元素。

```
#include<stdio.h>
main()
{
int *px, *py;
int a[5]={1, 2, 3, 4, 5};
px=&a[0];
py=&a[4];
printf("px=%u py=%u", px, py);
printf("\n\n py-px=%u", py-px);
}
```

执行此程序并观察结果。

#### 8.3.3 指针与一维数组的相似之处

在 C 语言中，数组和指针之间存在许多相似之处。如果你有一个数组
int a[10];
你可以引用 a[0]、a[1]、a[2] 等，或者引用 a[i]（其中 i 是 int）。如果你声明一个指针变量 ip 并将其设置为指向数组的开头：int *ip = &a[0];
你可以引用 *ip、*(ip+1)、*(ip+2) 等，或者引用 *(ip+i)（其中 i 是 int）。

当然，也存在差异。你不能给两个数组赋值；下面的代码
int a[10], b[10];
a = b; /* WRONG */
是非法的。

不过，如前所述，你可以给两个指针变量赋值：int *ip1, *ip2;
ip1 = &a[0];
ip2 = ip1;

指针赋值很简单；左边的指针只是被指向右边指针所指向的位置。我们没有复制所指向的数据（数据仍只有一份，在同一位置）；我们只是让两个指针指向同一个位置。

数组与指针之间的相似性最终非常有用，事实上 C 语言正是基于这种相似性，形成了所谓的“C 语言中数组与指针的等价性”。当我们谈论这种“等价性”时，并不意味着数组和指针是同一事物（它们实际上截然不同），而是指它们可以以相关的方式使用，并且某些操作可以在它们之间进行。

第一种操作是，可以（表面上）将数组赋值给指针：

```
int a[10];
int *ip;
ip = a;
```

这意味着什么？在最后一次赋值 ip = a 中，C 语言定义该赋值的结果是 ip 接收指向 a 第一个元素的指针。换句话说，就好像你写了

```
ip = &a[0];
```

等价性的第二个方面是，你也可以在指针上使用“数组下标”表示法 [i]。如果你写

```
ip[3]
```

就好像你写了

```
*(ip + 3)
```

因此，当你有一个指向内存块（例如数组或数组的一部分）的指针时，你可以将该指针“视为”数组，使用方便的 [i] 表示法。换句话说，在本节开头我们讨论 *ip、*(ip+1)、*(ip+2) 和 *(ip+i) 时，本可以写成 ip[0]、ip[1]、ip[2] 和 ip[i]。正如我们将看到的，这可能非常有用（或者至少很方便）。

等价性的第三个方面（实际上是我们提到的第一个方面的更通用版本）是：每当你在需要数组“值”的上下文中提到数组名时，C 语言会自动生成指向数组第一个元素的指针，就好像你写了 &array[0]。当你写类似下面的内容时

```
int a[10];
int *ip;
ip = a + 3;
```

就好像你写了

```
ip = &a[0] + 3;
```

（你可以自己验证一下）这与写下面的内容给出的结果相同

```
ip = &a[3];
```

例如，如果字符数组

```
char string[100];
```

包含某个字符串，这里是查找其长度的另一种方法：

```
int len;
char *p;
for(p = string; *p != '\0'; p++)
;
len = p - string;
```

循环结束后，p 指向终止字符串的 '\0'。表达式 p - string 等价于 p - &string[0]，并给出字符串的长度。（当然，我们也可以调用 strlen；事实上，这里我们基本上编写了 strlen 的另一个实现。）

## 自评问题

- 5. 你可以对指针执行任何类型的算术运算。（正确或错误）
- 6. 对于 int 数组 a[10]，如果你声明一个指针变量 ip，则可以通过以下方式将其设置为指向数组的开头：int *ip = ________。
- 7. 指针比较的一个常见用途是使用指针复制数组。（正确/错误）
- 8. 要递增 p 所指向的内容，可以使用表达式 ________。

### 8.4 总结

指针是指向或引用另一个变量的变量。简单指针声明的一般格式为：datatype *variablename。我们使用“内容”运算符 * 来发现指针所指向的值。当你想通过指向来引用某个其他变量时，指针非常有用。指针不仅指向单个变量



但也可以指向数组的单元。指针与数组也密切相关，因此提供了一种访问单个数组元素的替代方法。一旦我们有了一个指向数组的指针，就可以进行一些指针运算——向变量加上常量，或从指针减去常量，或者你可以相减两个指针。在某些方面，指针和一维数组之间存在相似之处，尽管它们是完全不同的概念，在其他方面也存在差异。

### 8.5 Terminal Questions

- 1. 如何声明指向浮点数量和双精度数量的指针？请举例说明。
- 2. 以下声明的意义是什么？请用示例说明。
  int *p(int a)
- 3. 以下声明的意义是什么？请用示例说明。
  int (*p) (int a)
- 4. 请用示例说明如何使用指针运算。

### 8.6 Answers to Self Assessment Questions

- 1 间接寻址
- . 运算符。正确
- 2 错误
- . 正确
- 3 错误
- . &a[0];
- 4 正确
- . (*p)++.
- 5

### 8.7 Answers to Terminal Questions

- 1. 我们声明指向浮点数量和双精度数量的指针如下：
  float *fptr;
  double *dptr;
  （有关更多详细信息，请参阅第 8.2 节和 8.3 节）
- 2. int *p(int a) 定义了一个接受整数参数并返回指向整数的指针的函数。（有关更多详细信息，请参阅第 8.2 节和 8.3 节）
- 3. int (*p) (int a) 表示一个指向函数的指针，该函数接受整数参数并返回整数。（有关更多详细信息，请参阅第 8.2 节和 8.3 节）
- 4. 你可以对指针应用加法、减法或比较。（有关更多详细信息，请参阅第 8.2 节和 8.3 节）

### 8.8 Exercise

- 1. 编写一个使用指针运算的程序。
- 2. 编写一个可以接受任意 5 个数据并使用指针将其按升序排序的程序。
- 3. 在指针的帮助下，编写一个使用函数交换数据的程序。
- 4. 在程序中实现指针时使用了哪些运算符？请用示例说明。

## Unit 9 Pointers – II

- Structure:
- 结构：
- 9.1 Introduction
- 9.1 简介
- Objectives
- 目标
- 9.2 Null pointers
- 9.2 空指针
- 9.3 Pointers as Function Arguments
- 9.3 作为函数参数的指针
- 9.4 Pointers and Strings
- 9.4 指针和字符串
- 9.5 Pointers and two-dimensional arrays
- 9.5 指针和二维数组
- Arrays of Pointers
- 指针数组
- 9.6 Summary
- 9.6 总结
- 9.7 Terminal Questions
- 9.7 终端问题
- 9.8 Answers to Self Assessment Questions
- 9.8 自我评估问题答案
- 9.9 Answers for Terminal Questions
- 9.9 终端问题答案
- 9.10 Exercises
- 9.10 练习

### 9.1 Introduction

在上一单元中，你阅读了指针的基础知识。指针是一个指向或引用另一个变量的变量。当你想通过指向来引用某个其他变量时，指针非常有用。指针不仅指向单个变量，还可以指向数组的单元。指针提供了一种方便的方式来表示多维数组，允许用一个较低维度的指针数组来替代单个多维数组。此功能允许将一组字符串表示在单个数组中，尽管各个字符串的长度可能不同。

在本单元中，你将阅读关于空指针的内容，以及如何使用指针来操作字符串以及指针在二维数组中的用法。你还将简要阅读指针数组的内容。

### Objectives:

学习本单元后，你应该能够：

- explain a null pointer
- 解释空指针
- use pointers as function arguments ?
- 使用指针作为函数参数？
- manipulate strings by the help of pointers
- 在指针的帮助下操作字符串
- explain arrays of pointers
- 解释指针数组

### 9.2 Null Pointers

我们说过，指针变量的值是指向某个其他变量的指针。指针可能还有一个值：它可以被设置为空指针。空指针是一个已知不指向任何地方的特殊指针值。这意味着，没有其他有效的指针（指向任何其他变量、数组单元或任何其他东西）会与空指针相等。

在程序中“获取”空指针最直接的方法是使用预定义常量 NULL，它由多个标准头文件为你定义，包括 <stdio.h>、<stdlib.h> 和 <string.h>。要将指针初始化为空指针，你可以使用如下代码：

```
#include <stdio.h>
int *ip = NULL;
```

并在检查所指向的值之前测试它是否为空指针，你可以使用如下代码：

```
if(ip != NULL)
```

```
printf("%d\n", *ip);
```

也可以使用常量 0 来引用空指针，你会看到一些代码通过简单地执行以下操作来设置空指针：

```
int *ip = 0;
```

（实际上，NULL 是一个预处理器宏，通常具有值或替换文本 0。）

此外，由于 C 中“真”的定义是不等于 0 的值，你会看到使用缩写代码测试非空指针的代码，例如：

```
if(ip)
printf("%d\n", *ip);
```

这与我们之前的示例具有相同的含义；if(ip) 等同于 if(ip != 0) 和 if(ip != NULL)。

所有这些用法都是合法的，尽管为了清晰起见建议使用常量 NULL，但你会遇到其他形式，因此你应该能够识别它们。

你可以使用空指针作为占位符，提醒自己（或者更重要的是，帮助你的程序记住）指针变量当前不指向任何地方，并且你不应该对其使用“内容”运算符（也就是说，你不应该尝试检查它指向什么，因为它不指向任何东西）。当函数无法执行其任务时，返回指针值的函数可以返回空指针。（以这种方式使用的空指针类似于 getchar 等函数返回的 EOF 值。）

例如，让我们编写标准库函数 strstr 的自己的版本，该函数在一个字符串中查找另一个字符串，如果可以，则返回指向该字符串的指针，如果不能，则返回空指针。

#### Example 9.1:

以下是该函数，使用明显的暴力算法：在输入字符串的每个字符处，代码检查那里是否有模式字符串的匹配：

```
#include <stddef.h>

char *mystrstr(char input[], char pat[])
{
char *start, *p1, *p2;
for(start = &input[0]; *start != '\0'; start++)
{ /* for each position in input string... */
p1 = pat; /* prepare to check for pattern string there */ p2 = start;
while(*p1 != '\0')
{
if(*p1 != *p2) /* characters differ */
break;
p1++;
p2++;
}
if(*p1 == '\0') /* found match */
return start;
}
}return NULL;
```

start 指针逐个遍历输入字符串中的每个字符位置。在每个字符处，内部循环使用 p1 遍历模式字符串（pat），使用 p2 遍历输入字符串（从 start 开始），以检查那里是否有匹配。我们比较连续字符，直到（a）到达模式字符串的末尾（*p1 == '\0'），或（b）找到两个不同的字符。当内部循环结束时，如果我们到达了模式字符串的末尾（*p1 == '\0'），这意味着所有前面的字符都匹配，我们找到了从 start 开始的模式的完整匹配，因此返回 start。否则，我们再次进入外部循环，尝试另一个起始位置。如果我们用完了这些位置（如果 *start == '\0'），而没有找到匹配，我们返回一个空指针。

请注意，该函数被声明为返回（并且确实返回）指向 char 的指针。
一般来说，C 不会为你将指针初始化为空，也不会在使用指针之前测试它们是否为空。如果你程序中的某个指针有时指向某个位置，但并非总是如此，那么一个很好的惯例是：当它不指向任何有效位置时将其设置为空指针，并在使用之前测试它是否为空指针。但是，你必须使用显式代码将其设置为 NULL，并针对 NULL 进行测试。（换句话说，只是将未使用的指针变量设置为 NULL 并不能保证安全；你还必须在使用指针之前检查空值。）另一方面，如果你知道某个特定的指针变量始终有效，那么在使用它之前不需要插入针对 NULL 的偏执测试。

### Self Assessment Questions

- 1. ____ 是一个已知不指向任何地方的特殊指针值。
- 2. 一个返回 ______ 值的函数



当它无法执行任务时，可能返回空指针。

- 3. 一般来说，C 语言不会为你将指针初始化为空，而且在使用指针之前也从不检查指针是否为空。（判断题）

### 9.3 作为函数参数的指针

此前，我们了解到 C 语言中的函数接收的是参数的副本。（这意味着 C 使用按值调用；这意味着函数可以修改其参数，而不会修改调用者中的值。）

请看下面交换两个整数的函数

```c
void swap(int x, int y)
{
    int temp;
    temp = x;
    x = y;
    y = temp;
    return;
}
```

这个函数的问题是，由于 C 语言在参数传递中使用按值调用技术，调用者无法获得函数中所做的更改。可以通过使用指针来实现这一点，如下面的程序所示。

### 程序 9.2：使用指针交换两个整数的程序

```c
#include <stdio.h>
main()
{
    int a, b;
    void swap(int *a, int *b);
    printf("Read the integers:");

    scanf("%d%d", &a, &b);
    swap(&a, &b); /* call by reference or call by address*/
    printf("\nAfter swapping:a=%d b=%d", a, b);
}
void swap(int *x, int *y)
{
    int temp;
    temp = *x;
    *x = *y;
    *y = temp;
    return;
}
```

执行此程序并观察结果。
由于使用了按引用调用，函数 swap() 中所做的更改在 main() 中也可用。

### 9.4 指针与字符串

由于数组和指针的相似性，将字符串作为字符指针（即 char * 类型）来引用和操作是非常常见的。事实上，这如此常见，以至于人们很容易忘记字符串是数组，并想象它们是由指针表示的。（实际上，对于字符串来说，即使这种区别变得有些模糊，也可能无关紧要；将适当初始化的字符指针称为“字符串”当然没有任何问题。）让我们看看其中的一些含义：

任何操作字符串的函数实际上都会将其作为 char * 参数接受。调用者可以传递包含字符串的数组，但函数将接收指向数组（字符串）第一个元素（字符）的指针。

printf 中的 %s 格式期望一个字符指针。

虽然你必须使用 strcpy 将字符串从一个数组复制到另一个数组，但你可以使用简单的指针赋值将字符串赋给指针。被赋值的字符串可能位于数组中，也可能由另一个指针指向。换句话说，给定

```c
char string[] = "Hello, world!";
char *p1, *p2;
```

以下两者
`p1 = string`
和
`p2 = p1`

都是合法的。（不过请记住，当你赋值一个指针时，你复制的是指针本身，但 _不是_ 它所指向的数据。在第一个示例中，p1 最终指向 string 中的字符串。在第二个示例中，p2 最终指向与 p1 相同的字符串。无论如何，在指针赋值之后，如果你更改了所指向的字符串（或其他数据），该更改对两个指针都“可见”。）

许多程序完全使用字符指针来操作字符串，从不显式声明任何实际数组。只要这些程序小心地为字符串分配适当的内存，它们就是完全有效和正确的。

然而，当你开始大量使用字符串时，你必须了解一个微妙的事实。

当你用字符串常量初始化字符数组时：

```c
char string[] = "Hello, world!";
```

你最终得到一个包含该字符串的数组，可以随心所欲地修改数组的内容：

```c
string[0] = 'J';
```

但是，你可以在代码的其他地方使用字符串常量（正式术语是 *字符串字面量*）。由于它们是数组，编译器在表达式中使用它们时，像往常一样生成指向其第一个元素的指针。也就是说，如果你说

```c
char *p1 = "Hello";
int len = strlen("world");
```

这几乎等同于你说了

```c
char internal_string_1[] = "Hello";
char internal_string_2[] = "world";
```

```c
char *p1 = &internal_string_1[0];
int len = strlen(&internal_string_2[0]);
```

这里，名为 internal_string_1 和 internal_string_2 的数组旨在表明，编译器实际上每次在代码中使用字符串常量时都会生成小的临时数组。*然而*，微妙的事实是，字符串常量“背后”的数组 *不一定* 可修改。特别是，编译器可能将它们存储在只读内存中。因此，如果你写

```c
char *p3 = "Hello, world!";

p3[0] = 'J';
```

你的程序可能会崩溃，因为它可能试图将一个值（在此例中为字符 'J'）存储到不可写内存中。
其教训是，每当你构建或修改字符串时，都必须确保你构建或修改它们所在的内存是可写的。该内存应该是你分配的数组，或者是你动态分配的某些内存。确保程序的任何部分都不会尝试修改一个实际上是编译器为你响应某个字符串常量而生成的未命名、不可写数组的字符串。（唯一的例外是数组初始化，因为如果你向这样的数组写入数据，你写入的是数组，而不是你用来初始化数组的字符串字面量。）

### 示例 9.3：将一行拆分为“单词”

首先，将行拆分为一系列由空白符分隔的单词。为此，我们将使用一个指向 char 的 _指针数组_，也可以将其视为“字符串数组”，因为字符串是 char 数组，而指向 char 的指针可以轻松指向一个字符串。这样的数组声明如下：

```c
char *words[10];
```

这是我们看到的第一个复杂的 C 声明：它表示 words 是一个包含 10 个指向 char 的指针的数组。我们将编写一个名为 getwords 的函数，可以这样调用它：

```c
int nwords;
nwords = getwords(line, words, 10);
```

其中 line 是我们要拆分为单词的行，words 是要用（指向单词的）指针填充的数组，nwords（getwords 的返回值）是函数找到的单词数量。（与 getline 类似，我们告诉函数数组的大小，以防行中恰好包含比这更多的单词，从而不会溢出数组。）

以下是 getwords 函数的定义。它找到每个单词的开头，将指向它的指针放入数组，找到该单词的结尾（由至少一个空白字符标志），并在其后放置一个 '\0' 字符来终止单词。（'\0' 字符将覆盖单词后的第一个空白字符。）请注意，原始输入字符串因此被 getwords 修改：如果你在调用 getwords 后尝试打印输入行，它看起来将只包含第一个单词（因为插入了第一个 '\0'）。

```c
#include <stddef.h>
#include <ctype.h>
getwords(char *line, char *words[], int maxwords)
{
    char *p = line;
    int nwords = 0;
    while (1)
    {
        while (isspace(*p)) p++;
        if (*p == '\0')
            return nwords;
        words[nwords++] = p;
        while (!isspace(*p) && *p != '\0')
            p++;
        if (*p == '\0')
            return nwords;
        *p++ = '\0';
        if (nwords >= maxwords)
            return nwords;
    }
}
```

每次遍历外部 while 循环时，函数都会尝试查找另一个单词。首先它会跳过空白符（可能是行首的空格，或分隔当前单词与前一个单词的空格）。isspace 函数是新的：它在标准库中，在头文件 <ctype.h> 中声明，如果你传给它的字符是空白字符（空格、制表符或可能存在的任何其他空白字符），它将返回非零（“真”）。

当函数找到一个非空白字符时，它就找到了另一个单词的开头，因此将指向该字符的指针放入 words 数组的下一个单元中。然后它遍历单词，查看非空白字符，直到找到另一个空白字符或行末的 \0。如果找到 \0，则整行处理完毕；否则，它将空白字符更改为 \0，以终止刚找到的单词，并继续。（如果找到的单词数量已达到 words 数组能容纳的数量，它会提前返回。）

每次找到一个单词时，函数都会递增它找到的单词数（nwords）。由于 C 语言中的数组从 [0] 开始，函数迄今找到的单词数也是 words 数组中下一个单词应存储的单元索引。函数实际上在一个表达式中分配下一个单词并递增 nwords：


words[nwords++] = p;

你应该让自己相信这种安排是有效的，并且（在这种情况下）前自增形式 words[++nwords] = p; /* WRONG */

不会按预期工作。

当函数完成时（当它找到终止输入行的 \0，或当 words 数组中的单元用完时），它将返回找到的单词数量。

以下是调用 getwords 的完整示例：

```
char line[] = "this is a test";
int i;
nwords = getwords(line, words, 10);
for(i = 0; i < nwords; i++)
    printf("%s\n", words[i]);
```

## 自我评估问题

- 4. 字符数组称为 ______。
- 5. 你可以使用指针表示字符串数组，即使用一个指向字符的 ______ 数组。
- 6. 字符串必须始终以 ______ 字符结尾。

### 9.5 指针与二维数组

由于一维数组可以用指针（数组名）和偏移量（下标）来表示，因此合理地预期二维数组也可以用等效的指针表示法来表示。二维数组实际上是一组一维数组。因此，我们可以将二维数组定义为指向一组连续一维数组的指针。二维数组声明可以写为：

```
data-type (*ptr)[expression]
```

其中 data-type 是数组元素的类型，expression 是指示二维数组每行列数的正值整数表达式。

### 示例 9.5

假设 x 是一个具有 10 行 20 列的二维整数数组。我们可以将 x 声明为 int (*x)[20];

在这种情况下，x 被定义为指向一组连续的一维、20 元素整数数组的指针。因此，x 指向第一个 20 元素数组，即原始二维数组的第一行（行 0）。同样，(x+1) 指向第二个 20 元素数组，即原始二维数组的第二行（行 1），以此类推。

## 指针数组

二维数组也可以用指针数组来表示，而不是作为指向一组连续数组的指针。数组中的每个元素都是指向二维数组中单独一行的指针。一般来说，二维数组可以定义为指针的一维数组，写法如下：

```
data-type *ptr[expression]
```

其中 data-type 是数组元素的类型，expression 是指示行数的正值整数表达式。

### 示例 9.6

假设 x 是一个具有 10 行 20 列的二维数组，我们可以通过编写将 x 定义为指针的一维数组

```
int *x[10];
```

因此，x[0] 指向第一行的开头，x[1] 指向第二行的开头，以此类推。

可以通过编写来访问单个数组元素，例如 x[2][4]

```
*(x[2]+4)
```

在这个表达式中，x[2] 是指向第 2 行第一个元素的指针，因此 (x[2]+5) 指向第 2 行中的元素 4（实际上是第五个元素）。该指针的元素 *(x[2]+4) 因此引用 x[2][4]。

## 自我评估问题

- 7. 我们可以将二维数组定义为指向一组连续 ______ 维数组的指针。
- 8. 二维数组也可以用一个 ______ 的指针来表示，而不是作为指向一组连续数组的指针。

### 9.6 总结

指针是表示数据项位置的变量，例如变量或数组元素。指针可以设置为空指针。空指针是一种已知不指向任何位置的特殊指针值。将指针作为参数传递给函数称为按引用传递。由于数组和指针的相似性，将字符串作为字符指针来引用和操作是非常常见的。我们可以将二维数组定义为指向一组连续一维数组的指针。二维数组也可以用指针数组来表示，而不是作为指向一组连续数组的指针。

### 9.7 期末问题

- 1. 解释什么是空指针。用示例说明。
- 2. 如何将指针用作函数参数？用示例说明。
- 3. 借助示例区分按值传递和按引用传递。
- 4. 如何使用字符指针操作字符串？借助示例说明。

### 9.8 自我评估问题答案

- 1 空指针
- 2 指针
- 3 真
- 4 字符串
- 5 指针
- 6 空
- 7 一
- 8 数组

### 9.9 期末问题答案

- 1. 空指针是一种已知不指向任何位置的特殊指针值，通过使用预定义常量 NULL 实现，该常量由多个标准头文件定义，包括 <stdio.h>、<stdlib.h> 和 <string.h>。（有关更多详细信息，请参阅第 9.2 节）
- 2.（有关更多详细信息，请参阅第 9.2 节）
- 3. 在按值传递技术中，实际值被传递给函数，而在按引用传递中，地址被传递给函数。
- 4. 你可以将字符串视为数组并使用字符串指针及其（字符串的）第一个元素，即字符。printf 中的 %s 格式期望一个字符指针。（有关更多详细信息，请参阅第 9.4 节和第 9.5 节）

### 9.10 练习

- 1. 编写一个程序，使用指针查找字符串中的字符数。
- 2. 编写一个程序，使用指针乘以两个矩阵。
- 3. 假设函数定义中的形式参数是指向另一个函数的指针。形式参数如何声明？在形式参数声明中，数据类型指的是什么？
- 4. 编写一个程序来连接两个字符串。
- 5. 编写一个函数，使用指针对数字数组进行排序。

## 第 10 单元 结构体与共用体

结构体：

- 10.1 简介
- 目标
- 10.2 结构体基础
- 10.3 结构体与函数
- 10.4 结构体数组
- 10.5 结构体指针
- 10.6 自引用结构体
- 10.7 共用体
- 10.8 总结
- 10.9 期末问题
- 10.10 自我评估问题答案
- 10.11 期末问题答案
- 10.12 练习

### 10.1 简介

在之前的单元中，你学习了指针作为 C 编程语言中最强大的工具。正是由于指针，C 才成为最优美的语言。在本单元中，你将学习另一种使程序更简单、更高效的有用方法。本单元将使你能够学习结构体和共用体。

众所周知，数组是一种所有元素都是相同数据类型的数据结构。我们现在将注意力转向结构体，结构体是一种各个元素可以是不同类型的数据结构。因此，一个结构体可能包含整数元素、浮点元素和字符元素。指针、数组和其他结构体也可以作为元素包含在结构体中。

本单元涉及在 C 程序中使用结构体。我们将看到如何定义结构体，以及如何在程序中访问和处理其各个成员。

与结构体密切相关的是共用体，它也包含多个成员。然而，与结构体不同，共用体的成员共享同一存储区域，尽管各个成员的类型可能不同。

### 目标：

学习本单元后，你应该能够：

- 处理一组称为结构体的逻辑相关数据项。
- 声明一个结构体数组，数组的每个元素代表一个结构体变量。
- 将结构体作为参数传递给函数，并从函数返回结构体。
- 引用（即指向）不完整类型，包括其自身。
- 使用共用体处理一组逻辑相关的数据项。

### 10.2 结构体基础

C 支持一种称为结构体的构造数据类型，这是一种打包不同类型数据的方法。结构体是处理一组逻辑相关数据项的便捷工具。结构体帮助以更有意义的方式组织复杂数据。这是一个我们在程序设计中经常需要使用的强大概念。

### 结构体定义：

结构体定义创建一个可用于声明结构体变量的格式。例如，考虑一个包含书名、作者、页数和价格的图书数据库。

```
struct book_bank
{
char title[20];
char author[15];
int pages;
```



float price;
};

关键字 **struct** 声明一个结构体，用于保存四个字段的详细信息，分别是 title、author、pages 和 price。这些字段称为结构体元素或成员。每个成员可以属于不同的数据类型。book_bank 是结构体的名称，称为结构体标签。标签名称随后可用于声明具有该标签结构的变量。请注意，上述声明未声明任何变量。它只是描述一种称为模板的格式，用于表示如下所示的信息：

```
struct book_bank
array of 20 characters title
author array of 15 characters
pages integer
price float
```

我们可以在程序中的任何位置使用标签名称声明结构体变量。例如，语句：

```
struct book_bank book1, book2, book3;
```

将 book1、book2 和 book3 声明为 **book_bank** 类型的变量。这些变量中的每一个都有模板指定的四个成员。完整的声明可能如下所示：

```
struct book_bank
{
char title[20];
char author[15];
int pages;
float price;
};
```

```
struct book_bank book1, book2, book3;
```

还允许将模板声明和变量声明合并在一条语句中。

## struct book_bank

```
struct book_bank
{
char title[20];
char author[15];
int pages;
float price;
} book1, book2, book3;
```

## 结构体定义的一般格式：

结构体定义的一般格式如下：

```
struct tag_name
{
data_type member1;
data_type member2;
-----
};
```

在定义结构体时，你可能需要注意以下语法：

- 1. 模板以分号结束。
- 2. 虽然整个声明被视为一条语句，但模板内的每个成员都在单独的语句中独立声明其名称和类型。
- 3. 标签名称（如 tag_name）可在程序稍后用于声明其类型的结构体变量。

## 为成员赋值：

结构体成员需要与结构体变量关联，才能成为有意义的成员。成员与变量之间的链接通过成员运算符 ‘.’ 建立，该运算符也称为‘点运算符’或‘句点运算符’。

以下是如何为 book1 的成员赋值。

```
strcpy(book1.title,"BASIC");
strcpy(book1.author,"Balagurusamy");
book1.pages = 250;
book1.price = 28.50;
```

我们也可以通过键盘给值。

```
gets(book1.title);
gets(book1.author);
printf("%d",book1.pages);
printf("%f",book1.price);
```

## 结构体初始化

```
void main( )
{
struct st_record
{
char name[20];
int weight;
float height;
};
```

```
static struct st_record student1 = {"Suresh", 60, 180.75}; static struct st_record student2 = {"Umesh", 53, 170.60}; }
```

## 程序 10.1：打印某人的入职日期

```
#include<conio.h>
#include<stdio.h>
struct personal
{
char name[30];
int day;
int month;
int year;
float salary;
};
void main()
{
struct personal p;
printf("Enter the name:\n");
gets(p.name);
printf("Enter the day of joining:\n");
scanf("%d",&p.day);
printf("Enter the month of joining:\n");
scanf("%d",&p.month);
printf("Enter the year of joining:\n");
scanf("%d",&p.year);
printf("Enter the salary:\n");
scanf("%f", & p.salary);
printf("\nName:",p.name);
printf("\nDate of joining:%d %d %d",p.day,p.month,p.year);
printf("Salary:",p.salary);
getch();
}
```

## 结构体变量的比较

相同结构体类型的两个变量可以像普通变量一样进行比较。如果 person1 和 person2 属于同一结构体，则以下操作有效：

| 操作 | 含义 |
|-----------|---------|
| person1 = person2 | 将 person2 赋值给 person1 |
| person1 == person2 | 比较 person1 和 person2 的所有成员，如果相等则返回 1，否则返回 0。 |
| person1 != person2 | 如果所有成员都不相等则返回 1，否则返回 0。 |

## 程序 10.2：比较结构体变量

```
#include <stdio.h>
#include<conio.h>
struct stclass{
int number;
char name[20];
float marks;
};

void main() {
int x;
static struct stclass student1 = {111,"Rao",72.50};
static struct stclass student2 = {222,"Reddy",67.00};
struct stclass student3;
student3 = student2;

x=((student3.number == student2.number) && (student3.marks == student2.marks))? 1:0;
if(x=1)
{
printf("\nStudent2 and Student3 are same ");
printf(" %d\t %s\t %f\t",student3.number,student3.name,student3.marks); }
else
{
printf("\nStudent2 and student3 are different");
}
getch();
}
```

## 自我评估问题

- 1. ______ 是处理一组逻辑相关数据项的便捷工具。
- 2. 我们可以在程序中的任何位置使用标签名称声明结构体变量。（正确/错误）
- 3. ______ 是打包不同类型数据的方法。
- 4. 如果 person1 和 person2 是相同类型结构体的变量，则表达式 person1>person2 是有效的。（正确/错误）
- 5. ______ 是打包不同类型数据的方法。
- 6. 成员与变量之间的链接是通过成员运算符 ______ 建立的。

### 10.3 结构体与函数

我们可以使用模块化编程来编写带有结构体的程序。我们可以编写一个返回结构体的函数。编写函数时，应指示函数返回的结构体类型。return 语句应使用变量返回结构体。可以将结构体作为参数传递。我们可以通过将结构体作为参数来修改结构体的成员。函数对成员所做的更改会保留在被调用模块中。这不违反按值调用原则，因为我们不是修改结构体变量，而是修改结构体的成员。

## 程序 10.3：说明结构体与函数的概念

```
struct student
{
char name[30];
float marks;
};
void main ()
{
struct student student1;
student1 = read_student ();
print_student( student1);
read_student_p(student1);
print_student (student1);
}
struct student read_student()
{
struct student student2;
gets(student2.name);
scanf("%d",&student2.marks);
return (student2);
}
void print_student (struct student student2)
{
printf( "name is %s\n", student2.name);
printf( "marks are%d\n", student2.marks);
}
```

```
void read_student_p(struct student student2)
{
gets(student2.name);
scanf("%d",&student2.marks);
}
```

## 说明

- 1. 函数 read_student 读取结构体中的值并返回结构体。
- 2. 函数 print_student 以结构体变量作为输入并打印结构体中的内容。
- 3. 函数 read_student_p 类似于 read_student 读取结构体中的数据。它将结构体 student 作为参数并将数据放入结构体中。由于结构体成员的数据被修改，即使结构体成员被修改，也不需要将结构体作为指针传递。在这里，你不是修改结构体，而是通过结构体修改结构体成员。

## 自我评估问题

- 7. 我们不能编写返回结构体的函数。（正确/错误）
- 8. 我们可以通过将结构体作为 ____________ 来修改结构体的成员。

### 10.4 结构体数组

我们可以使用结构体来描述多个相关变量的格式。例如，在分析一个班级学生获得的分数时，我们可以使用模板来描述学生姓名和各科获得的分数，然后将所有学生声明为结构体变量。在这种情况下，我们可以声明一个结构体数组，数组的每个元素代表一个结构体变量。例如，struct stclass student[100]; 定义一个名为 student 的数组，包含 100 个元素。每个元素定义为 struct stclass 类型。考虑以下声明：

```
struct marks
{
int subject1;
int subject2;
int subject3;
};
```

```
main()
{
static struct marks student[3] = {{45,68,81},{75,53,69},{57,36,71}};
}
```

这将 student 声明为包含三个元素 student[0]、student[1] 和 student[2] 的数组，并按以下方式初始化它们的成员：student[0].subject1 = 45;
student[0].subject2 = 68;
.........
student[2].subject3 = 71;

## 程序 10.4：使用结构体处理员工详细信息

```
#include<conio.h>
#include<stdio.h>
struct employee
{
```




```c
struct employee {
int empno;
char name[30];
int basic;
int hra;
};
void main()
{
int i,j,n,net[50];
float avg;
struct employee e[50];
printf("\nEnter the number of employees:");
scanf("%d", &n);
printf("\nEnter Empno.\tName\tBasic\tHra of each employee:\n");
for(i=0;i<n;i++)
{
scanf("%d",&e[i].empno);
gets(e[i].name);
scanf("%d",&e[i].basic);
scanf("%d",&e[i].hra);
net[i]= e[i].basic+e[i].hra;
avg=avg+net[i];
avg=avg/n;
printf("\nEmpno.\tName\tNetpay\n");
for(i=0;i<n;i++)
{
if(net[i]>avg)
{
printf("%d\t", e[i].empno);
printf("%s\t", e[i].name);
printf("%d\n", net[i]);
}
}
getch();
}
```

### 程序 10.5：使用结构体处理学生详细信息

```c
#include<conio.h>
#include<stdio.h>
struct student
{
int rollno;
char name[30];
int marks1;
int marks2;
int marks3;
};
void main()
{
int i,j,n,tot[50],t;
struct student s[50],temp;
printf("\nEnter the number of students:");
scanf("%d",&n);
printf("\nEnter Rollno.\tName\tMarks1 \tMarks2 \tMarks3 of each student:\n");
for(i=0;i<n;i++)
{
scanf("%d",&s[i].rollno);
gets(s[i].name);
scanf("%d",&s[i].marks1);
scanf("%d",&s[i].marks2);
scanf("%d",&s[i].marks3);
tot[i] = s[i].marks1+s[i].marks2+s[i].marks3;
}
for(i=0;i<n-1;i++)
{
for(j=i+1;j<n;j++)
{
if(tot[i]<tot[j])
{
temp=s[i];
s[i]=s[j];
s[j]=temp;
t=tot[i];
tot[i]=tot[j];
tot[j]=t;
}
}
}
printf("\nRollno.\tName\tTotal marks in decreasing order of total marks is:\n");
for(i=0;i<n;i++)
{
printf("%d\t",s[i].rollno);
printf("%s\t",s[i].name);
printf("%d\t",tot[i]);
}
getch();
}
```

### 自评问题

- 9. 我们可以使用结构体来描述多个相关变量的格式。（正确/错误）
- 10. 你可以声明一个结构体数组，其中每个元素定义为 _______ 类型。

### 10.5 结构体指针

如果按值传递，当结构体很大（即拥有许多成员）时，效率可能非常低。它们具有相同的声明语法和成员访问方式，但用途截然不同。定义指针类型与定义基本类型变量的方式相同。

### 示例：

```c
struct Point {
int x;
int y;
};
struct Rectangle {
struct Point topleft;
struct Point bottomright;
};
struct Point pt = { 50, 50 };
struct Point *pp;
pp = &pt;
(*pp).x = 100; /* pt.x is now 100. */
```

注意解引用指针周围的圆括号。

```c
(*pp).x = 100;
```

这是为了强制执行正确的优先级所必需的。

另一种表示法允许更简单地通过指针访问结构体成员。`(*pp).x = 100;`

```c
pp->x = 100; /* equivalent */
```

另一个示例，

```c
struct Rectangle rect, *pr = &rect;
rect.topleft.x = 50; /* equivalent operations */
(*pr).topleft.x = 50;
pr->topleft.x = 50;
```

### 自评问题

- 11. 解引用指针周围的圆括号对于强制执行正确的 ______ 是必需的。
- 12. 除点运算符外，允许更简单地通过指针访问结构体成员的另一种表示法是 ______。

### 10.6 自引用结构体

能够引用（即指向）不完整类型（包括其自身）的能力，是构建各种数据结构的重要属性。例如：链表、二叉树、图、哈希表等。

链表有两种基本类型：单向链表和双向链表。这里我们描述一个简单的单向链表版本。

链表由一组节点组成，每个节点包含一个数据项和一个指向另一个链表节点的指针。

```c
struct List {
int item;
struct List *next;
};
```

关于链表的更多内容，您将在后续单元中学习。

### 10.7 联合体

联合体与结构体外观相似。它们具有相同的声明语法和成员访问方式，但用途截然不同。

```c
union Utype {
int ival;
float fval;
char *sval;
};
```

```c
union Utype x, y, z;
```

访问联合体成员是通过“.”成员运算符，或者对于联合体指针，使用 -> 运算符。

联合体一次只保存一个变量的值。编译器为联合体中最大的成员分配存储空间。从联合体中检索的类型必须是最近存储的类型。否则，结果取决于实现。

```c
union Utype x;
x.fval = 56.4; /* x holds type float. */
printf("%f\n", x.fval); /* OK. */
printf("%d\n", x.ival); /* Implementation dependent. */
```

联合体用于存储一组不同类型中的一种。这些通常用于实现“变体”数组。（这是一种泛型编程形式。）还有其他用途，但它们相当高级（例如，涉及联合体的对齐属性）。

### 自评问题

- 13. __________ 一次只保存一个变量的值。
- 14. 编译器为联合体中最小的成员分配存储空间。（正确/错误）

### 10.8 总结

结构体是处理一组逻辑相关数据项的便捷工具。结构体成员需要与结构体变量关联，才能成为有意义的成员。我们可以使用模块化编程来编写结构体程序。我们可以使用结构体来描述多个相关变量的格式。传递结构体指针通常比复制结构体本身要高效得多。能够引用（即指向）不完整类型（包括其自身）的能力，是构建各种数据结构的重要属性。

联合体具有相同的声明语法和成员访问方式，但用途截然不同。联合体一次只保存一个变量的值。编译器为联合体中最大的成员分配存储空间。

### 10.9 终结问题

- 1. 编写以下 C 程序将生成的输出：

```c
typedef struct {
char *a;
char *b;
char *c;
} colors;
void main()
{
void fun(colors sample);
static colors sample = {"red", "green", "blue"};
printf("%s %s %s\n", sample.a, sample.b, sample.c);
fun(sample);
printf("%s %s %s\n", sample.a, sample.b,
sample.c);
}

void fun(colors sample)
{
strcpy(sample.a, "cyan");
strcpy(sample.b, "magenta");
strcpy(sample.c, "yellow");
printf("%s %s %s\n", sample.a, sample.b, sample.c);
return;
}
```

- 2. 描述以下程序生成的输出。区分有意义的输出和无意义的输出。

```c
#include <stdio.h>
main()
{
union {
int i;
float f;
double d;
} u;
printf("%d\n", sizeof(u));
u.i = 100;
printf("%d %f %f\n", u.i, u.f, u.d);
u.f = 0.5;
printf("%d %f %f\n", u.i, u.f, u.d);
u.d = 0.0166667;
printf("%d %f %f\n", u.i, u.f, u.d);
}
```

第一行显示联合体的大小（8 字节，以容纳 double 数据）。在第二行中，只有第一个值（100）是有意义的。在第三行中，只有第二个值（0.500000）是有意义的。在最后一行中，只有最后一个值（0.016667）是有意义的。

### 10.10 自评问题答案

- 1. 结构体
- 2. 正确
- 3. 数组
- 4. 错误
- 5. 结构体
- 6. 点(.)
- 7. 正确
- 8. 参数。
- 9. 正确
- 10. struct
- 11. 优先级
- 12. ->
- 13. 联合体
- 14. 错误

### 10.11 终结问题答案

- 1.

```
red green blue
cyan magenta yellow
red blue green
```

- 2.

```
8
100 0.0000000 -0.0000000
0 0.5000000 -0.0000000
-25098 391364288.0000000 0.016667
```

第一行显示联合体的大小（8 字节，以容纳 double 数据）。在第二行中，只有第一个值（100）是有意义的。在第三行中，只有第二个值（0.500000）是有意义的。在最后一行中，只有最后一个值（0.016667）是有意义的。

### 10.12 练习

- 1. 什么是结构体？结构体与数组有何不同？
- 2. 什么是成员？成员与结构体之间有什么关系？
- 3. 描述以下结构体声明中有什么问题：

```c
struct
{
int number;
float price;
}
main()
{
..........
............
}
```

- 4. 用示例程序描述结构体数组。
- 5. 定义一个名为 cricket 的结构体，用于描述以下信息：
(i) 球员姓名 (ii) 球队名称 (iii) 打击平均分

使用 cricket，声明一个包含 50 个元素的 player 数组，并编写一个程序来读取所有 50 名球员的信息，并按球队打印包含球员姓名的列表，以及按球队打印包含球员姓名及其打击平均分的列表。
- 6. 结构体类型指针变量如何声明？
- 7. 编写一个程序，使用指针查找字符串中的字符数。





## Unit 11 预处理器

## 结构：

- 11.1 简介
- 目标
- 11.2 文件包含
- 11.3 宏定义与替换
- 带参数的宏
- 宏的嵌套
- 11.4 条件编译
- 11.5 小结
- 11.6 单元末问题
- 11.7 自评问题答案
- 11.8 单元末问题答案
- 11.9 练习

### 11.1 简介

在上一单元中，你学习了 C 语言中的结构体和联合体。你学习了如何使用这些结构体和联合体来绑定相似类型的数据结构。在本单元中，你将学习预处理器。预处理器是 C 语言的一个独特特性。C 预处理器提供了其他高级语言中不可用的几种工具。从概念上讲，“预处理器”是一个在编译器正式处理源代码之前应用于源代码的翻译阶段。（曾几何时，预处理器是一个独立的程序，就像今天编译器和链接器可能仍然是独立的程序一样。）一般来说，预处理器以三种方式对源代码进行文本替换：

- **文件包含：** 将另一个文件的内容插入到你的源文件中，就好像你在那里输入了一样。

- **宏替换：** 将一段文本的实例替换为另一段文本。

- **条件编译：** 根据各种情况，安排源代码的某些部分被编译器看到或根本看不到。

接下来的三个部分将介绍这三种预处理功能。预处理器的语法在多个方面与 C 语言其余部分的语法不同。首先，预处理器是“基于行的。”我们将要学习的每个预处理器指令（所有指令都以 # 字符开头）必须位于行首，并且在行尾结束。（C 语言其余部分将行尾视为普通空白字符，不关心程序文本如何分行。）其次，预处理器不了解 C 语言的结构——关于函数、语句或表达式。可以通过预处理器玩一些奇怪的把戏，将看起来不像 C 的东西变成 C（或反之）。当预处理器替换没有按你预期的方式工作时，也可能会遇到问题，因为预处理器不尊重 C 语言语句和表达式的结构（但你期望它尊重）。对于我们将要讨论的预处理器的简单用途，你不应该遇到这些问题，但在对预处理器做任何棘手或离谱的事情之前，你会想要小心。（碰巧的是，在某些圈子里，玩预处理器的棘手和离谱的把戏被认为是有趣的，但它很快就会失控，并可能导致令人困惑的难以理解的程序。）

## 目标：

学习本单元后，你应该能够：

- 解释什么是预处理器
- 在源程序中包含文件
- 解释和实现宏定义与替换
- 在宏定义中使用括号

### 11.2 文件包含

形式如下的行

```
#include <filename.h>
```

或

```
#include "filename.h"
```

会导致文件 filename.h 的内容在该点被读取、解析和编译。（处理完 filename.h 后，编译继续在 #include 行的下一行。）例如，假设你厌倦了在每个源文件顶部重复输入外部函数原型，例如

```
extern int getline(char [], int);
```

你可以将原型放在头文件中，也许是 getline.h，然后简单地放置

```
#include "getline.h"
```

在每个调用 getline 的源文件顶部。（你可能不觉得为单个函数创建整个头文件值得，但如果你有一组几个相关函数，将它们的所有声明放在一个头文件中可能非常有用。）正如我们可能已经提到的，标准头文件（如 stdio.h）正是各种标准库函数相关的声明（包括外部函数原型声明）的集合。当你使用 #include 读取头文件时，你会自动获得它包含的原型和其他声明，你 *应该* 使用头文件，正是为了获得它们包含的原型和其他声明。

<> 和 "" 形式之间的区别在于预处理器搜索 filename.h 的位置。作为一般规则，它搜索 <> 中的文件在中央标准目录中，并搜索 "" 中的文件在“当前目录”或包含源文件的目录中。因此，"" 通常用于你自己编写的头文件，而 <> 通常用于为你提供的头文件（由其他人编写）。

顺便说一句，扩展名 ".h" 简单地代表 "header"，并反映了 #include 指令通常位于源文件的顶部（头部），并包含你否则会放在那里的全局声明和定义。（该扩展名不是强制性的，你理论上可以将头文件命名为任何你想要的名称，但 .h 是传统的，并且推荐的。）

正如我们已经开始看到的，将某物放在头文件中，然后使用 #include 将该头文件拉入多个不同的源文件，是当该东西（无论是什么）必须在所有源文件中一致地声明或定义时的原因。如果，而不是使用头文件，你将该东西直接输入到每个源文件中，并且该东西发生了变化，你将不得不编辑所有这些源文件，如果你漏掉了一个，你的程序可能会以微妙（或严重）的方式失败，因为声明不匹配（即由于一个源文件中的新声明与你忘记更改的源文件中的旧声明之间的不兼容性）。将常见的声明和定义放入头文件意味着，如果它们发生变化，它们只需要在一个地方更改，这是一个更可行的系统。

### 应该把什么放在头文件中？

全局变量和函数的外部声明。我们说过，全局变量必须恰好有一个定义实例，但它可以在许多地方有外部声明。我们说过，在一个地方发出外部声明说变量或函具有一种类型，而另一个地方的定义实例实际上用另一种类型定义它，是一个严重的错误。（如果两个地方是两个分别编译的源文件，编译器可能甚至不会捕捉到差异。）但是，如果你将外部声明放在头文件中，并在需要的地方包含头文件，声明几乎可以保证是一致的。

在定义实例出现的源文件中包含头文件也是个好主意，这样编译器可以检查声明和定义是否匹配。（也就是说，如果你更改了类型，你仍然需要在两个地方更改它：在定义实例出现的源文件中，以及外部声明出现的头文件中。但至少你不需要在任意数量的地方更改它，并且，如果你设置正确，编译器可以捕捉任何剩余的错误。）

- 预处理器宏定义（我们将在下一节中遇到）。
- 结构体定义
- 类型定义声明

但是，有一些事情不应该放在头文件中：

全局变量的定义实例。如果你将这些放在头文件中，并在多个源文件中包含头文件，变量最终会被多次定义。

函数体（也是定义实例）。你不想将这些放在头文件中，原因相同——你可能最终会得到函数的多个副本，从而导致“多次定义”错误。

人们有时将常用函数放在头文件中，然后使用 #include 将它们（一次）带入每个使用该函数的程序中，或使用 #include 将组成程序的多个源文件合并在一起，



但这两种方法都不是好主意。学习如何使用编译器或链接器将分别编译的目标文件组合在一起要好得多。

由于头文件通常只包含外部声明，并且*不应*包含函数体，因此你需要理解当你 #include 一个头文件时到底会发生什么、不会发生什么。头文件可能会提供某些函数的声明，以便编译器在你调用它们时能生成正确的代码（并且可以确保你正确地调用它们），但头文件*不会*将函数本身提供给编译器。实际的函数将在编译结束时由编译器中称为*链接器*的部分合并到你的程序中。链接器可能需要从库中获取这些函数，或者你可能需要告诉编译器/链接器在哪里找到它们。特别是，如果你试图使用包含一些有用函数的第三方库，该库通常会附带一个描述这些函数的头文件。因此，使用库是一个两步过程：你必须在调用库函数的文件中 #include 该头文件，*并且*你必须告诉链接器从库本身读入这些函数。

## 自评问题

- 1. #include 称为 ______。
- 2. 不允许嵌入包含的文件。（正确/错误）
- 3. 不建议在头文件中定义全局变量的实例。（正确/错误）

### 11.3 宏定义与替换

形式如下的预处理行

```
#define name text
```

定义一个给定名称的宏，其值为给定的替换文本。此后（在当前源文件的其余部分中），预处理器每次看到该名称时，都会将其替换为替换文本。名称遵循与普通标识符相同的规则（只能包含字母、数字和下划线，且不能以数字开头）。由于宏的行为与普通变量（或函数）有很大不同，习惯上给它们命名为全大写字母（或至少以大写字母开头）。替换文本可以是任何东西。它不限于数字、简单字符串或任何东西。

宏最常见的用途是传播各种常数并使其更具自我文档化。我们一直在说诸如 char line[100]; ... getline(line, 100); 之类的话，

但这既不可读也不可靠；程序中散落的所有那些 100 代表什么并不一定显而易见，如果我们决定 100 对于存储行的数组大小来说太小，我们将不得不记住在两个（或更多）地方更改该数字。一个更好的解决方案是使用宏：

```
#define MAXLINE 100
char line[MAXLINE];
...
getline(line, MAXLINE);
```

现在，如果我们想更改大小，只需在一个地方进行更改，并且程序中撒落的 MAXLINE 这个词比魔术数字 100 更能清楚地表明其含义。

由于预处理器宏的替换文本可以是任何东西，它也可以是一个表达式，尽管你必须意识到，与往常一样，文本是稍后替换（并可能求值）的。定义宏时不执行任何求值。例如，假设你写了类似这样的内容

```
#define A 2
#define B 3
#define C A + B
```

（这是一个相当无意义的示例，但这种情况在实践中确实会出现）。然后，稍后，假设你写了

```
int x = C * 2;
```

如果 A、B 和 C 是普通变量，你会期望 x 最终得到值 10。但让我们看看会发生什么。

预处理器总是严格按照你编写的内容替换宏的文本。因此，它首先替换宏 C 的替换文本，得到

```
int x = A + B * 2;
```

然后它替换宏 A 和 B，得到

```
int x = 2 + 3 * 2;
```

只有当预处理器完成所有这些替换后，编译器才会介入。但是，当它计算该表达式时（使用乘法高于加法的正常优先级），它最终会将 x 初始化为值 8！

为了防止这种问题，在包含表达式的宏定义中始终包含显式括号是个好主意。如果我们将宏 C 定义为

```
#define C (A + B)
```

那么 x 的声明最终将扩展为

```
int x = (2 + 3) * 2;
```

并且 x 将被初始化为 10，这可能是我们所期望的。

请注意，#define 行末尾不必（实际上通常*没有*）分号。（这只是预处理器语法与 C 语言其余部分不同的一种方式。）如果你不小心输入

```
#define MAXLINE 100; /* WRONG */
then when you later declare
char line[MAXLINE];
the preprocessor will expand it to
char line[100;]; /* WRONG */
```

这是一个语法错误。这就是我们所说的预处理器对 C 语法几乎一无所知的意思。在这个最后的示例中，宏 MAXLINE 的*值*或替换文本是 4 个字符 100;，而这正是预处理器所替换的内容（即使这毫无意义）。

像 MAXLINE 这样的简单宏有点像小变量，其值是常量（或常量表达式）。也有可能拥有看起来像小函数的宏（也就是说，你使用看起来像函数调用语法的方式调用它们，它们会扩展为替换文本，该文本是它们被调用时实际参数的函数），但我们暂时不会讨论这些。

#### 11.3.1 带参数的宏

预处理器允许我们定义更复杂、更有用的替换形式。它采用以下形式：

```
#define identifier(f1, f2, ..., fn) string
```

请注意，宏标识符和左括号之间没有空格。标识符 f1, f2, ..., fn 是形式宏参数，类似于函数定义中的形式参数。

上述简单替换与带参数的宏替换之间存在基本区别。带参数的宏的后续出现称为*宏调用*。当调用宏时，预处理器替换*字符串*，用实际参数替换形式参数。

带参数的宏的一个简单示例是

```
#define CUBE(x) (x*x*x)
```

如果程序中稍后出现以下语句

```
volume=CUBE(side);
```

则预处理器将把该语句扩展为：

```
volume=(side*side*side);
```

考虑以下语句：

```
volume=CUBE(a+b);
```

这将扩展为：

```
volume=(a+b*a+b*a+b);
```

这显然不会产生正确的结果。这是因为预处理器对参数 a+b 执行盲文本替换，将其代替 x。可以通过在*字符串*中对每个形式参数的出现使用括号来纠正这一缺陷。

示例：

```
#define CUBE(x) ((x)*(x)*(x))
```

这将导致 CUBE(a+b) 的正确扩展，如下所示：volume=((a+b)*(a+b)*(a+b));

一些常用定义如下：

```
#define MAX(a,b) (((a) > (b))?(a):(b))
```

```
#define MIN(a,b) (((a) < (b))?(a):(b))
```

```
#define ABS(x) (((x) > 0)?(x):(-(x)))
```

#### 11.3.2 宏嵌套

我们还可以在另一个宏的定义中使用一个宏。也就是说，宏定义可以嵌套。例如，考虑以下宏定义：

```
#define M 5
#define N M+1
#define SQUARE(x) ((x)*(x))
#define CUBE(x) (SQUARE(x)*(x))
#define SIXTH(x) (CUBE(x)*CUBE(x))
```

## 自评问题

- 4. 预处理器在宏替换中的作用是根据宏定义进行 __________ 替换。
- 5. 宏和函数是同义词。（正确/错误）
- 6. 不允许宏嵌套。（正确/错误）

### 11.4 条件编译

我们将要介绍的最后一个预处理指令是 #ifdef。如果你有以下序列

```
#ifdef name
program text
#else
more program text
#endif
```





在你的程序中，被编译的代码取决于名为该名称的预处理器宏是否已定义。如果已定义（即，存在针对名为 name 的宏的 #define 行），则会编译 "program text"，而 "more program text" 会被忽略。如果未定义该宏，则会编译 "more program text"，而 "program text" 会被忽略。这看起来很像 if 语句，但其行为完全不同：if 语句控制程序在运行时执行哪些语句，但 #ifdef 控制程序的哪些部分实际被编译。

与 if 语句一样，#ifdef 中的 #else 是可选的。还有一个配套指令 #ifndef，用于在未定义宏时编译代码（尽管如果宏已定义，则 #ifndef 指令的 "#else 子句" 将被编译）。还有一个 #if 指令，用于根据编译时表达式为真或假来编译代码。（然而，#if 指令中允许的表达式有些受限，因此我们不会在此多谈 #if。）

条件编译在两类一般情况下很有用：

你正在尝试编写可移植程序，但执行某项操作的方式取决于你使用的编译器、操作系统或计算机。你将代码的不同版本（每种情况一个）放在合适的 #ifdef 指令之间，并在特定环境中编译程序时，安排定义选择该环境所需变体的宏名称。

（出于这个原因，编译器通常提供从调用命令行或配置文件中定义宏的方法，许多编译器还会预定义与所用操作系统、处理器或编译器相关的某些宏名称。这样，你在不同环境中编译程序时，就不需要为了更改 #define 行而修改代码。）

例如，在 ANSI C 中，删除文件的函数是 remove。然而，在较旧的 Unix 系统上，该函数称为 unlink。因此，如果 filename 是包含要删除的文件名的变量，并且你希望能够在这些较旧的 Unix 系统上编译程序，

你可以编写

```
#ifdef unix
unlink(filename);
#else
remove(filename);
#endif
```

然后，在旧 Unix 系统上编译时，你可以将以下行放在文件顶部：

```
#define unix
```

（由于你使用宏 unix 仅用于控制 #ifdef，因此根本不需要为其提供任何替换文本。任何宏定义，即使替换文本为空，都会导致 #ifdef 成功。）（事实上，在这个示例中，你甚至根本不需要定义宏 unix，因为旧 Unix 系统上的 C 编译器通常会为你预定义它，正是为了让你进行此类测试。）

你希望编译程序的多个不同版本，不同版本中包含不同的功能。你使用 #ifdef 指令将每个功能的代码括起来，并（与前一种情况一样）安排定义或不定义正确的宏，以便随时构建你想要的版本。这样，你可以从同一源代码构建多个不同的版本。（一个常见的示例是是否打开或关闭调试语句。你可以用 #ifdef DEBUG 和 #endif 将每个调试输出括起来，然后仅在需要时启用调试。）

例如，你可以使用类似这样的行：

```
#ifdef DEBUG
printf("x is %d\n", x);
#endif
```

以便在程序的某个点打印变量 x 的值，查看它是否符合预期。要启用调试输出，请在文件顶部插入以下行：

```
#define DEBUG
```

要关闭它们，请删除该行，但调试输出会悄悄地保留在你的代码中，暂时被禁用，但如果你后来发现自己需要它们，可以随时重新激活。（此外，与其插入和删除 #define 行，不如使用编译器标志（如 -DDEBUG）从编译器调用行定义宏 DEBUG。）

条件编译非常方便，但也可能滥用。当程序的大块代码根据（例如）编译目标操作系统而完全不同时，通常最好将不同版本放在单独的源文件中，然后在任何给定系统上仅使用其中一个文件（对应其中一个版本）来构建程序。此外，如果你使用的是 ANSI 标准编译器并编写 ANSI 兼容代码，通常不需要那么多条件编译，因为标准规定了编译器必须如何执行某些操作，以及必须提供哪些库函数，因此你不需要费力去适应编译器和库之间的旧差异。

## 自我评估问题

- 7. 在 ANSI C 中，删除文件的函数是 ______ 。
- 8. 在较旧的 Unix 系统上，该函数称为 ______ 。
- 9. 你可以使用 ______ 指令，它根据编译时表达式为真或假来编译代码。

### 11.5 总结

预处理器是 C 语言的一个独特功能。C 预处理器提供了其他高级语言中不可用的几种工具。预处理器是一个在源代码通过编译器之前对其进行处理的程序。宏替换是将程序中的标识符替换为预定义文本的过程。预处理器允许我们使用带参数的宏来定义更复杂、更有用的替换形式。还允许宏嵌套，以简化复杂的宏定义。包含函数或宏定义的外部文件可以作为程序的一部分被包含。

### 11.6 终结问题

- 1. 宏调用与函数调用有什么区别？
- 2. 列出一些编译器控制预处理器指令。
- 3. 区分以下宏定义：
- #include "filename" 和 #include <filename>
- 4. 用于取消定义宏的预处理器指令是什么？请用示例说明。
- 5. 编写一个查找数字平方的宏定义。请借助示例进行说明。

### 11.7 自我评估问题答案

- 1 预处理器指令
- False
- 2 True
- Text
- 3 False
- False
- 4 remove
- unlink.
- 5 #if

### 11.8 终结问题答案

- 1. 当调用宏时，带有字符串替换的宏定义将插入到源程序的调用位置，而在函数调用中，执行控制将转移到函数。
- 8
- 2. #ifdef, #ifndef, #if, #else

### 11.9 练习

- 1. 编写一个查找三个数中最大值的宏定义。
- 2. 编写一个比较两个数的宏定义。
- 3. 在程序中使用宏定义有哪些优点？
- 4. 定义一个名为 PRINT_VALUE 的宏，可用于打印任意类型的两个值。
- 5. 找出以下宏定义中的错误（如果有）。
- #define ABS(x) (x>0)?(x):(-x)

## 第 12 单元 动态内存分配和链表

- 结构：
- 12.1 简介
- 目标
- 12.2 动态内存分配
- 使用 malloc 分配内存
- 使用 calloc 分配内存
- 释放内存
- 重新分配内存块
- 12.3 指针安全
- 12.4 链表概念
- 使用递归程序插入节点
- 对链表进行排序和反转
- 删除单链表中的指定节点
- 12.5 总结
- 12.6 终结问题
- 12.7 自我评估问题答案
- 12.8 终结问题答案
- 12.9 练习

### 12.1 简介

在上一单元中，你学习了 C 语言的预处理器。你了解到预处理器是一个在源代码通过编译器之前对其进行处理的程序，因此可以用来使 C 成为一种简单高效的语言。在本单元中，你将学习动态内存分配技术。你还将学习链表，这是使用 C 语言的另一种有用应用。

当你想要处理相同数据类型的数据并且知道数据大小时，可以使用数组。有时，你可能想要处理数据，但不知道数据的大小。一个例子是当你从文件或键盘读取并想要处理这些值时。在这种情况下，数组不太有用，因为



你不知道数组的维度应该是多少。C 语言提供了动态内存分配功能。使用此功能，你可以为存储分配内存。分配在运行时完成。当你的工作完成后，你可以释放内存。内存分配使用三个函数：malloc、calloc 和 realloc。这些函数返回指向 void 的指针，因此可以将其强制转换为任何数据类型，从而使这些函数具有通用性。这些函数以内存需求的大小作为输入。

## 目标：

学习本单元后，你应该能够：

- 解释动态内存分配
- 实现动态内存分配函数，如 malloc、calloc 和 realloc
- 解释链表的概念
- 讨论链表上的不同操作

### 12.2 动态内存分配

在运行时分配内存的过程称为动态内存分配。虽然 C 语言本身不具备此功能，但有四个称为“内存管理函数”的库例程可用于在程序执行期间分配和释放内存。它们列在表 12.1 中。这些函数帮助我们构建能够智能使用可用内存的复杂应用程序。

表 12.1: 用于动态内存分配及其任务的函数

| 函数 | 任务 |
|------|------|
| malloc | 分配请求的字节大小，并返回指向所分配空间第一个字节的指针 |
| calloc | 为元素数组分配空间，将其初始化为零，然后返回指向内存的指针 |
| free | 释放先前分配的空间 |
| realloc | 修改先前分配空间的大小 |

图 12.1 显示了 C 程序在内存中存储的概念视图。

- 局部变量
- 空闲内存
- 全局变量
- C 程序指令

图 12.1: C 程序的存储 - 一个概念视图

程序指令和全局及静态变量存储在称为 *永久存储区* 的区域中，局部变量存储在称为 *栈* 的另一个区域中。位于这两个区域之间的内存空间在程序执行期间可用于动态分配。这个空闲内存区域称为 *堆*。由于函数和块中局部变量的创建和销毁，堆的大小在程序执行期间不断变化。因此，在动态分配过程中可能会遇到内存“溢出”。

#### 12.2.1 使用 malloc 分配内存

许多简单程序（尤其是我们迄今编写的小型教学程序）存在一个问题，即它们倾向于使用固定大小的数组，这些数组可能足够也可能不够。我们有一个由 100 个 int 组成的数组，用于存储用户输入并希望求平均值的数字，如果用户输入了 101 个数字怎么办？我们有一个由 100 个字符组成的数组，传递给 getline 以接收用户输入，如果用户输入了一行 200 个字符怎么办？

如果我们运气好，程序的相关部分会检查已使用的数组大小，并在数组溢出之前打印错误消息或优雅地中止。如果我们运气不佳，程序可能会越过数组末尾，覆盖其他数据并表现得非常糟糕。无论哪种情况，用户都无法完成工作。我们如何避免固定大小数组的限制？

答案都涉及标准库函数 malloc。简单来说，malloc 返回一个指向 n 字节内存的指针，我们可以随意使用。如果我们不想将输入行读入固定大小的数组，可以改用 malloc。它采用以下形式：

```
ptr = (cast-type *)malloc(byte-size)
```

其中 ptr 是 cast-type 类型的指针。malloc 返回一个指向大小为 byte-size 的内存区域的 cast-type 指针。

这是一个示例

```
#include <stdlib.h>
char *line;
int linelen = 100;
line = (char *)malloc(linelen);
/* incomplete -- malloc's return value not checked */
getline(line, linelen);
```

malloc 在 <stdlib.h> 中声明，因此我们在任何调用 malloc 的程序中都 #include 该头文件。在 C 语言中，“字节”定义为适合存储一个字符的存储量，因此上述 malloc 调用给我们正好是我们请求的 char 数量。我们可以这样说明生成的指针：

![](img/c7b2cbb2f955507c006f5e692cf7124e_268_0.png)

line 指向的 100 个字节内存（并非全部显示）是由 malloc 分配的。（它们是全新的内存，从概念上与编译器为我们常规变量自动安排分配的内存略有不同。图中的 100 个框旁边没有名称，因为它们不是我们声明的变量的存储。）

作为第二个示例，我们可能需要分配一块内存，并使用 strcpy 将字符串复制到其中：

```
char *p = (char *)malloc(15);
/* incomplete -- malloc's return value not checked */
strcpy(p, "Hello, world!");
```

复制字符串时，请记住所有字符串都有一个终止 \0 字符。如果你使用 strlen 来计算字符串中的字符数，该计数 *不* 包括尾随 \0，因此在调用 malloc 之前必须加 1：

```
char *somestring, *copy;
...
copy = (char *)malloc(strlen(somestring) + 1); /* +1 for \0 */
/* incomplete -- malloc's return value not checked */
strcpy(copy, somestring);
```

如果我们分配的不是字符，而是整数怎么办？如果我们想分配 100 个 int，那是多少字节？如果我们知道机器上 int 的大小（即取决于我们使用的是 16 位还是 32 位机器），我们可以尝试自己计算，但让 C 为我们计算要安全和可移植得多。C 有一个 sizeof 运算符，它计算变量或类型的大小（以字节为单位）。在调用 malloc 时，这正是我们需要的。要为 100 个 int 分配空间，我们可以调用

```
int *ip = (int *)malloc(100 * sizeof(int));
```

sizeof 运算符的使用看起来像函数调用，但它实际上是一个运算符，并在编译时完成其工作。

由于我们可以在指针上使用数组索引语法，因此在调用 malloc 后，我们可以将指针变量几乎完全视为数组。特别是，在上述 malloc 调用将 ip 初始化为指向 100 个 int 存储空间后，我们可以访问 ip[0]、ip[1]，…… 直到 ip[99]。这样，即使在运行时才知道“数组”应该有多大，我们也可以获得数组的效果。（在后面的章节中，我们将看到如何处理即使在开始使用时也不确定“数组”最终需要多大的情况。）

迄今为止，我们的示例都有一个重大遗漏：它们没有检查 malloc 的返回值。显然，没有真正的计算机拥有无限的可用内存，因此无法保证 malloc 能给我们请求的那么多内存。如果我们调用 malloc(100000000)，或者调用 malloc(10) 10,000,000 次，我们可能会耗尽内存。

当 malloc 无法分配请求的内存时，它返回一个空指针。请记住，空指针明确指向无处。它是一个“不是指针”标记；它不是你可以使用的指针。因此，每当你调用 malloc 时，在使用之前检查返回的指针至关重要！如果你调用 malloc，它返回一个空指针，而你却像它指向某个位置一样使用该空指针，你的程序可能不会持续很久。相反，程序应立即检查空指针，如果收到一个空指针，它至少应该打印错误消息并退出，或者设法在没有请求的内存的情况下继续。但是，它绝不能以任何方式使用从 malloc 获得的空指针，因为该空指针定义上指向无处。（“不能以任何方式使用空指针”意味着程序不能在这样的指针值上使用 * 或 [] 运算符，或将其传递给期望有效指针的任何函数。）带有错误检查的 malloc 调用通常如下所示：int *ip = (int *)malloc(100 * sizeof(int));

```
if(ip == NULL)
{
printf("out of memory\n");
exit or return
}
```

打印错误消息后，此代码应返回到其调用者，或完全退出程序；它不能继续执行本应使用 ip 的代码。

当然，迄今为止，我们的示例仍将自己限制在“固定大小”的内存区域，因为我们一直使用固定参数（如 10 或 100）调用 malloc。（我们对 getline 的调用仍然限制为 100 字符的行，或我们设置 linelen 变量的任何数字；我们的 ip 变量仍然只指向 100 个 int。）然而，由于大小现在是原则上可以在运行时确定的值，我们至少已经超越了必须重新编译程序（使用更大的数组）以容纳更长行的阶段，并且经过一些额外工作，我们可以安排“数组”自动增长到所需的大小。（例如，我们可以编写类似 getline 的东西，它可以读取实际看到的最长输入行。）

#### 12.2.2 使用 calloc 分配内存

calloc 是另一种内存分配函数，通常用于在运行时请求内存空间以存储数组和结构等派生数据类型。与 malloc 分配单个存储块不同，calloc 分配多个大小相同的存储块，然后将所有字节设置为零。calloc 的一般形式为：
ptr = (cast-type *)calloc(n, elem-size);





上述语句为 n 个块分配连续空间，每个块的大小为 elem-size 字节。所有字节均初始化为零，并返回指向分配区域第一个字节的指针。如果空间不足，则返回 NULL 指针。

## 程序 12.1 说明 malloc 和 calloc 函数用法的程序

```
#include <stdio.h>
#include <malloc.h>
main()
{
int *base;
int i;
int cnt=0;
int sum=0;
printf("how many integers you have to store\n");
scanf("%d",&cnt);
base = (int *)malloc(cnt * sizeof(int));
printf("the base of allocation is %16lu\n",base);
if(!base)
printf("unable to allocate size\n");
else
{
for(int j=0;j<cnt;j++)
*(base+j)=5;
}
sum = 0;
for(int j=0;j<cnt;j++)
sum = sum + *(base+j);
printf("total sum is %d\n",sum);
free(base);
printf("the base of allocation is %16lu\n",base);
base = (int *)malloc(cnt * sizeof(int));
printf("the base of allocation is %16lu\n",base);
base = (int *)malloc(cnt * sizeof(int));
printf("the base of allocation is %16lu\n",base);
base = (int *)calloc(10,2);
printf("the base of allocation is %16lu\n",base);
}
```

#### 12.2.3 释放内存

使用 malloc 分配的内存会保留你想要的时间。它不会在函数返回时自动消失，就像自动变量那样，但也不必在整个程序运行期间一直存在。正如你可以使用 malloc 来精确控制何时以及分配多少内存一样，你也可以精确控制何时释放它。

事实上，许多程序以临时方式使用内存。它们分配一些内存，使用一段时间，但随后会到达不再需要该特定内存块的地步。由于内存不是取之不尽的，因此释放（即释放或 free）不再使用的内存是个好主意。

动态分配的内存通过 free 函数释放。如果 p 包含之前由 malloc 返回的指针，你可以调用
free(p);

这会将内存“归还”给内存存储区（有时称为“arena”或“pool”），malloc 请求正是从中得到满足。调用 free 可以说是终极回收：它几乎不花任何代价，你归还的内存立即可供程序的其他部分使用。（理论上，它甚至可能可供其他程序使用。）

（释放未使用的内存是个好主意，但不是强制性的。当你的程序退出时，任何已分配但未释放的内存都应该自动释放。如果你的计算机仅仅因为程序忘记释放内存而“丢失”内存，那将表明操作系统存在问题或缺陷。）

当然，一旦释放了一些内存，你就必须记住不再使用它。在调用
free(p);

之后，p 很可能仍然指向同一块内存。但是，既然我们已经将其归还，它现在处于“可用”状态，随后对 malloc 的调用可能会将该内存分配给程序的其他部分。如果变量 p 是全局变量或会保留一段时间，一个很好的方法是将其设置为空指针，以记录不再使用它的事实：free(p);
p = NULL;

现在我们甚至不再拥有指向已释放内存的指针了，并且（只要在使用前检查 p 是否非 NULL），我们就不会通过指针 p 滥用任何内存。

在思考 malloc、free 和动态分配内存时，再次记住指针与其指向内容之间的区别。如果你调用 malloc 分配一些内存，并将 malloc 给你的指针存储在一个局部指针变量中，那么当包含该局部指针变量的函数返回时会发生什么？如果局部指针变量具有 *自动存储期*（这是默认情况，除非变量被声明为 static），它将在函数返回时消失。但是，指针变量的消失并不意味着它所指向的内存也消失了！该内存仍然存在，就 malloc 和 free 而言，仍然是已分配状态。唯一消失的是你曾经用来指向已分配内存的那个指针变量。（此外，如果它包含了你拥有的指针的唯一副本，一旦它消失，你将无法释放该内存，也无法使用它。使用内存和释放内存都要求你至少拥有一个指向该内存的指针！）

#### 12.2.4 重新分配内存块

起初，你不一定确定需要多少内存。例如，如果你需要存储从用户读取的一系列项目，而知道有多少个项目的唯一方法是读取直到用户输入某种“结束”信号，那么在开始读取和存储前几个项目时，你无法知道在看到那个“结束”标记之前会看到多少个项目。你可能想为比如说 100 个项目分配空间，如果用户在输入“结束”标记之前输入了第 101 个项目，你可能希望有一种方式说：“呃，malloc，还记得我申请的那 100 个项目吗？我能改变主意，要 200 个而不是 100 个吗？”

事实上，你可以使用 realloc 函数做到这一点。你将一个旧指针（例如来自最初 malloc 调用的指针）和一个新大小交给 realloc，realloc 会尽力为你提供足够大的内存块来容纳新大小。例如，如果我们想让前面示例中的 ip 变量指向 200 个 int 而不是 100 个，可以尝试调用

```
ip = realloc(ip, 200 * sizeof(int));
```

由于你始终希望每个动态分配的内存块都是连续的（以便可以将其视为数组），你和 realloc 必须考虑 realloc 无法“原地”扩大旧内存块，而是必须将其重新定位到其他地方以找到足够连续空间来容纳新请求大小的情况。realloc 通过返回一个新指针来实现这一点。如果 realloc 能够扩大旧内存块，它返回相同的指针。如果 realloc 必须去其他地方获取足够的连续内存，它会在将旧数据复制到那里后，返回指向新内存的指针。（在这种情况下，复制完成后，它会释放旧块。）最后，如果 realloc 根本找不到足够的内存来满足新请求，它返回一个空指针。因此，你通常不希望在用 realloc 的返回值覆盖旧指针之前先对其进行测试，以确保它不是空指针。你可以使用如下代码：

```
int *newp;
newp = realloc(ip, 200 * sizeof(int));
if(newp != NULL)
ip = newp;
else {
printf("out of memory\n");
/* exit or return */
/* but ip still points at 100 ints */
}
```

如果 realloc 返回的不是空指针，则表示成功，我们将 ip 设置为它返回的值。（我们要么将 ip 设置回原来的值，要么设置为一个新指针，但无论哪种情况，它都指向我们数据当前所在的位置。）但是，如果 realloc 返回一个空指针，我们就保留 ip 中的旧指针，它仍然指向我们原来的 100 个值。

将所有这些结合起来，下面是一段代码，它从用户读取文本行，通过调用 atoi 将每行视为整数，并将每个整数存储在动态分配的“数组”中：

```
#define MAXLINE 100
char line[MAXLINE];
int *ip;
int nalloc, nitems;
nalloc = 100;
ip = (int *)malloc(nalloc * sizeof(int)); /* initial allocation */ if(ip == NULL)
{
printf("out of memory\n");
exit(1);
}

nitems = 0;

while(getline(line, MAXLINE) != EOF) {
if(nitems >= nalloc)
{ /* * increase allocation */
int *newp;
nalloc += 100;
newp = realloc(ip, nalloc * sizeof(int)); if(newp == NULL)
{
printf("out of memory\n");
exit(1);
}
ip = newp;
}
ip[nitems++] = atoi(line);
}
```

我们使用两个不同的变量来跟踪 ip 指向的“数组”。nalloc 是我们已分配的元素数量，nitems 是当前正在使用的元素数量。每当我们即将向“数组”中存储另一个项目时，如果 nitems >= nalloc，旧“数组”就已满，是时候调用 realloc 来扩大它了。

最后，我们可能会问 malloc 和 realloc 的返回类型是什么，如果它们能够返回指向 char 的指针或指向 int 的指针，或者（虽然我们还没见过）指向任何其他类型的指针。答案是，这两个函数都声明（在 <stdlib.h> 中）为返回一种我们未曾见过的类型，即 void *（也就是指向 void 的指针）。我们也还没有真正见过 void 类型，但这里的情况是，void * 被特别定义为一种“通用”指针类型，可以用于（严格地说，赋值给或从中赋值）任何指针类型。

## 自我评估问题

- 1. 在运行时分配内存的过程称为 ________________。
- 2. malloc() 函数返回指向整数的指针。（正确/错误）
- 3. 释放内存时，可以使用 ________ 函数。
- 4. 用于更改先前分配的块大小的函数是 ________________。

### 12.3 指针安全

指针的难点不在于操作它们，而在于确保它们指向的内存是有效的。当指针没有指向你认为的位置，如果你意外访问或修改它指向的内存时，



你可能会损坏程序的其他部分，或者（在某些情况下）其他程序或操作系统本身！

当我们使用指向简单变量的指针时，出错的可能性不大。当我们使用指向数组的指针，并开始移动这些指针时，我们必须更加小心，以确保移动的指针始终保持在数组的边界内。当我们开始将指针传递给函数，尤其是当我们开始从函数返回指针时，我们必须更加小心，因为使用指针的代码可能与拥有或分配内存的代码相距甚远。

一个特别的问题涉及返回指针的函数。返回的指针指向的内存在哪里？在函数返回时，该内存是否仍然存在？strstr 函数（如前一单元所述）返回一个空指针（明确指向无处，调用者大概会检查它），或者返回一个指向调用者提供的输入字符串的指针，这相当安全。然而，函数绝不能做的一件事是返回指向其自身局部自动数组的指针。请记住，自动变量（包括所有非静态局部变量），包括自动数组，在函数返回时会被释放并消失。如果函数返回指向局部数组的指针，那么当调用者尝试使用它时，该指针将无效。

最后，当我们使用 malloc、calloc、realloc 和 free 进行动态内存分配时，我们必须最加小心。动态分配在程序如何使用内存方面给了我们更大的灵活性，但随之而来的责任是我们要仔细管理动态分配的内存。指针指向错误及其引起的混乱的可能性，在大量使用动态内存分配的程序中最大。你可以通过设计程序来减少这些可能性，使得很容易确保指针被正确使用，并且内存始终被正确分配和释放。（另一方面，如果你的程序设计使得满足这些保证变得乏味且麻烦，迟早你会忘记或忽略，维护将成为噩梦。）

### 12.4 链表的概念

在处理许多问题时，我们需要一个动态列表，这里的“动态”是指列表的大小要求不必在编译时已知。因此，列表在运行时可能会增长或缩小。链表是一种用于建模此类动态数据项列表的数据结构，因此将链表作为一种数据结构进行研究很重要。

数组在内存中使用顺序映射表示，其特点是元素之间的距离固定。但这有以下缺点：它使得在数组中任何任意位置进行插入或删除成为一项代价高昂的操作，因为这涉及移动一些现有元素。

当我们想要使用大小不一的数组来表示多个列表时，要么我们为每个列表使用一个单独的最大大小数组来表示，要么我们使用一个单一数组来表示每个列表。第一种方法会导致存储浪费，第二种方法会涉及大量的数据移动。

因此，我们必须使用一种替代表示法来克服这些缺点。一种替代方案是链式表示。在链式表示中，元素不必位于固定距离处。相反，我们可以将元素放在内存中的任何位置，但为了使其成为同一列表的一部分，元素必须与列表中的前一个元素链接。这可以通过在前一个元素本身中存储下一个元素的地址来实现。这要求每个元素都能够存储数据以及下一个元素的地址。因此，每个元素必须是一个至少包含两个字段的结构，一个用于存储数据值（我们称之为数据字段），另一个用于存储下一个元素的地址（我们称之为链接字段）。

因此，链表是一组元素列表，其中列表的元素可以放在内存中的任何位置，并且这些元素通过显式链接字段相互链接，即通过在前一个元素的链接字段中存储下一个元素的地址。

### 程序 12.2：这是一个用于构建和打印链表元素的程序

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    struct node *temp;
    /* if the existing list is empty then insert a new node as the
    starting node */
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node)); /* creates new node data value passes as parameter */
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = p; /* makes the pointer pointing to itself because it
        is a circular list*/
    }
    else
    {
        temp = p;
        /* traverses the existing list to get the pointer to the last node of it */
        while (temp->link != p)
            temp = temp->link;
        temp->link = (struct node *)malloc(sizeof(struct node)); /* creates new node using data value passes as parameter and
        puts its address in the link field of last node of the existing list*/
        if(temp->link == NULL)
        {
            printf("Error\n");
            exit(0);
        }
        temp = temp->link;
        temp->data = n;
        temp->link = p;
    }
    return (p);
}
void printlist ( struct node *p )
{
    struct node *temp;
    temp = p;
    printf("The data values in the list are\n");
    if(p!= NULL)
    {
        do
        {
            printf("%d\t",temp->data);
            temp=temp->link;
        } while (temp!= p);
    }
    else
        printf("The list is empty\n");
}

void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d",&n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d",&x);
        start = insert(start, x);
    }

    printf("The created list is\n");
    printlist(start);
}
```

#### 12.4.1 使用递归程序插入节点

链表是一种递归数据结构。递归数据结构是指无论数据大小如何，形式都相同的数据结构。你可以轻松地为这种数据结构编写递归程序。

### 程序 12.3

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node));
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = NULL;
    }
    else
    {
        p->link = insert(p->link,n);/* the while loop replaced by recursive call */
        return (p);
    }
}
```

```c
void printlist ( struct node *p )
{
    printf("The data values in the list are\n");
    while (p!= NULL)
    {
        printf("%d\t",p->data);
        p = p->link;
    }
}
```

```c
void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d",&n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d",&x);
        start = insert(start, x);
    }
    printf("The created list is\n");
    printlist(start);
}
```

#### 12.4.2 对链表进行排序和反转

要对链表进行排序，首先我们遍历列表查找数据值最小的节点。然后我们删除该节点并将其追加到另一个最初为空的列表中。我们对剩余列表重复此过程，直到列表变为空，最后，我们返回一个指向所有节点被移动到的列表开头的指针。

要反转列表，我们分别维护指向前一个节点和下一个节点的指针，然后使当前节点的链接字段指向前一个节点，使前一个节点等于当前节点，并使当前节点等于下一个节点。

因此，反转列表所需的代码是

```c
prev = NULL;
while (curr != NULL)
{
    next = curr->link;
    curr->link = prev;
    prev = curr;
    curr = next;
}
```

### 程序 12.4：对列表进行排序的示例。

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};
struct node *insert(struct node *p, int n)
{
    if(p==NULL)
    {
        p=(struct node *)malloc(sizeof(struct node));
        if(p==NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
```



p->link = NULL;
}
else
{
    temp = p;
    while (temp->link != NULL)
        temp = temp->link;

    temp->link = (struct node *)malloc(sizeof(struct node));
    if(temp->link == NULL)
    {
        printf("Error\n");
        exit(0);
    }
    temp = temp->link;
    temp->data = n;
    temp->link = NULL;
}
return(p);
}
```

```c
void printlist(struct node *p)
{
    printf("The data values in the list are\n");
    while (p != NULL)
    {
        printf("%d\t", p->data);
        p = p->link;
    }
}
```

```c
/* a function to sort reverse list */
struct node *reverse(struct node *p)
{
    struct node *prev, *curr;
    prev = NULL;
    curr = p;
    while (curr != NULL)
    {
        p = p->link;
        curr->link = prev;
        prev = curr;
        curr = p;
    }
    return(prev);
}
```

```c
/* a function to sort a list */
struct node *sortlist(struct node *p)
{
    struct node *temp1, *temp2, *min, *prev, *q;
    q = NULL;
    while (p != NULL)
    {
        prev = NULL;
        min = temp1 = p;
        temp2 = p->link;
        while (temp2 != NULL)
        {
            if (min->data > temp2->data)
            {
                min = temp2;
                prev = temp1;
            }
            temp1 = temp2;
            temp2 = temp2->link;
        }
        if (prev == NULL)
            p = min->link;
        else
            prev->link = min->link;
        min->link = NULL;
        if (q == NULL)
            q = min; /* moves the node with lowest data value in the list pointed to by p to the list pointed to by q as a first node*/
        else
        {
            temp1 = q;
            /* traverses the list pointed to by q to get pointer to its last node */
            while (temp1->link != NULL)
                temp1 = temp1->link;

            temp1->link = min; /* moves the node with lowest data value in the list pointed to by p to the list pointed to by q at the end of list pointed by q*/
        }
    }
    return(q);
}
```

```c
void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d", &n);
    while (n > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d", &x);
        start = insert(start, x);
    }
    printf("The created list is\n");
    printlist(start);
    start = sortlist(start);
    printf("The sorted list is\n");
    printlist(start);
    start = reverse(start);
    printf("The reversed list is\n");
    printlist(start);
}
```

#### 12.4.3 删除单链表中指定的节点

要删除一个节点，首先确定要删除的节点编号（此操作基于假设：链表中的节点从 1 到 n 依次编号）。然后遍历链表，获取指向编号为给定值的节点的指针，以及指向要删除节点之前的节点的指针。接着，将要删除节点之前的节点的链接字段指向要删除节点之后的节点，并释放要删除的节点。

### 程序 12.5：操作节点示例。

```c
#include <stdio.h>
#include <stdlib.h>
struct node *delet(struct node *, int);
int length(struct node *);
struct node
{
    int data;
    struct node *link;
};
```

```c
struct node *insert(struct node *p, int n)
{
    struct node *temp;
    if (p == NULL)
    {
        p = (struct node *)malloc(sizeof(struct node));

        if (p == NULL)
        {
            printf("Error\n");
            exit(0);
        }
        p->data = n;
        p->link = NULL;
    }
    else
    {
        temp = p;
        while (temp->link != NULL)
            temp = temp->link;

        temp->link = (struct node *)malloc(sizeof(struct node));
        if (temp->link == NULL)
        {
            printf("Error\n");
            exit(0);
        }

        temp = temp->link;
        temp->data = n;
        temp->link = NULL;
    }

    return (p);
}
```

```c
void printlist(struct node *p)
{
    printf("The data values in the list are\n");
    while (p != NULL)
    {
        printf("%d\t", p->data);
        p = p->link;
    }
}
```

```c
void main()
{
    int n;
    int x;
    struct node *start = NULL;
    printf("Enter the nodes to be created \n");
    scanf("%d", &n);
    while (n-- > 0)
    {
        printf("Enter the data values to be placed in a node\n");
        scanf("%d", &x);
        start = insert(start, x);
    }
    printf(" The list before deletion is\n");
    printlist(start);
    printf("\n Enter the node no \n");
    scanf(" %d", &n);
    start = delet(start, n);
    printf(" The list after deletion is\n");
    printlist(start);
}
```

```c
/* a function to delete the specified node*/
struct node *delet(struct node *p, int node_no)
{
    struct node *prev, *curr;
    int i;

    if (p == NULL)
    {
        printf("There is no node to be deleted \n");
    }
    else
    {
        if (node_no > length(p))
        {
            printf("Error\n");
        }
        else
        {
            prev = NULL;
            curr = p;
            i = 1;
            while (i < node_no)
            {
                prev = curr;
                curr = curr->link;
                i = i + 1;
            }
            if (prev == NULL)
            {
                p = curr->link;
                free(curr);
            }
            else
            {
                prev->link = curr->link;
                free(curr);
            }
        }
    }
    return(p);
}
```

```c
/* a function to compute the length of a linked list */
int length(struct node *p)
{
    int count = 0;
    while (p != NULL)
    {
        count++;
        p = p->link;
    }
    return(count);
}
```

## 自我评估问题

5. 链表是一种用于建模动态数据项列表的数据结构，是 _______ 的集合。

6. 链表使用 ________ 内存分配技术。

### 12.5 总结

在运行时分配内存的过程称为动态内存分配。内存分配使用三个函数：malloc、calloc 和 realloc。这些函数返回 void 指针，因此可以将其强制转换为任何数据类型，从而使这些函数具有通用性。程序执行期间用于动态分配的内存空间称为堆。当指针没有指向你认为的位置，如果你无意中访问或修改它所指向的内存，可能会损坏程序的其他部分。因此，在动态内存分配中，指针的安全性至关重要。链表是动态内存分配的应用之一。

### 12.6 终结问题

- 1. 假设存在带有结构标签 student 的结构定义，编写 malloc 函数为结构分配空间。
- 2. 编写一个结构定义，表示链表中的节点，包含两个整型数据字段。
- 3. 如果 ptr 指向一个节点，且 link 是节点的地址字段，如何从该节点移动到下一个节点？
- 4. 解释链表。

### 12.7 自我评估问题答案

- 1. 动态内存分配。
- 2. 错误
- 3. free()
- 4. realloc()
- 5. 节点。
- 6. 动态

### 12.8 终结问题答案

```c
1 ptr=(struct student *) malloc(sizeof(struct student));
2 struct node
{
    int data1;
    int data2;
    struct node *link;
};

3 ptr=ptr->link;
4 A linked list is a data structure that is used to model a dynamic list of data items and is a collection of nodes. (Refer to section 12.4 for more details)
```

### 12.9 练习

- 1. 编写一个菜单驱动程序，创建一个班级学生的链表并执行以下操作。
  - i. 输出列表的内容
  - ii. 编辑指定学生的详细信息
  - iii. 统计超过指定年龄和体重的学生人数

- 2. 编写一个程序，在链表中指定节点之后插入一个节点。

- 3. 编写一个程序，统计链表中的节点数量。

- 4. 编写一个程序，合并两个已排序的列表。

- 5. 简要说明如何使用链表表示多项式。编写一个程序来相加两个多项式。

## 第 13 单元 文件管理

### 结构：

- 13.1 简介
- 目标
- 13.2 定义和打开文件
- 13.3 关闭文件
- 13.4 文件的输入/输出操作
- 预定义流
- 13.5 I/O 操作期间的错误处理
- 13.6 文件的随机访问
- 13.7 命令行参数
- 13.8 总结
- 13.9 终结问题
- 13.10 自我评估问题答案
- 13.11 终结问题答案
- 13.12 练习

### 13.1 简介

在几乎所有之前的单元中，到目前为止，我们一直在调用 **printf** 将格式化输出打印到“标准输出”（无论它在哪里）。我们还一直在调用 **getchar** 从“标准输入”读取单个字符，并调用 **putchar** 将单个字符写入标准输出。“标准输入”和“标准输出”是两个预定义的 I/O _流_，对我们隐式可用。在本单元中，你将学习如何通过打开我们自己的流（可能连接到数据文件）来控制输入和输出，我们可以从中读取并写入。

### 目标：

学习本单元后，你应该能够：

- 打开文件并控制输入和输出
- 连接到文件，并使用文件指针从文件读取和写入文件。
- 检查文件 I/O 操作期间的错误。
- 实现随机访问函数，以允许控制文件中的隐式读/写位置。
- 在使用命令行参数调用程序时，向程序提供参数。

### 13.2 定义和打开文件

我们将如何指定要访问特定数据文件？理论上，每次想要读取或写入文件时都可以提及文件名。但这种方法有很多缺点。相反，通常的方法（也是 C 标准库 stdio 采用的方法）是提及文件名



打开文件时，一次性完成。此后，你会使用一个小标记，即文件指针，它会跟踪（无论是为了你还是为了库）你正在讨论哪个文件。每当你想要读取或写入正在使用的某个文件时，你都通过使用其文件指针来标识该文件（即，你在打开文件时获得的文件指针）。正如我们将看到的，你将文件指针存储在变量中，就像存储任何其他操作的数据一样，因此可以同时打开多个文件，只要使用不同的变量来存储文件指针即可。

你声明一个变量来存储文件指针，如下所示：

```
FILE *fp;
```

FILE 类型由 <stdio.h> 为你预定义。它是一个数据结构，保存了标准 I/O 库为你跟踪文件所需的信息。出于历史原因，你声明一个指向此 FILE 类型的指针变量。变量名（与任何变量一样）可以由你任意选择；传统上在变量名中使用字母 fp（因为我们讨论的是文件指针）。如果你同时从两个文件读取，你可能会使用两个文件指针：

```
FILE *fp1, *fp2;
```

如果你正在从一个文件读取并写入另一个文件，你可能会声明一个输入文件指针和一个输出文件指针：

```
FILE *ifp, *ofp;
```

与任何指针变量一样，文件指针在初始化为指向某个对象之前都无效。（实际上，任何类型的变量在初始化之前都没什么用。）要实际打开文件，并接收你将存储在文件指针变量中的“标记”，你需要调用 fopen。fopen 接受一个文件名（作为字符串）和一个模式值，该值指示（除其他外）你打算读取还是写入此文件。（模式变量也是字符串。）要打开 input.dat 文件进行读取，你可以调用：

```
ifp = fopen("input.dat", "r");
```

模式字符串 "r" 表示读取。模式 "w" 表示写入，因此我们可以这样打开 output.dat 文件进行输出：

```
ofp = fopen("output.dat", "w");
```

模式字符串的其他值使用频率较低。第三种主要模式是 "a"，用于追加。（如果你使用 "w" 写入一个已存在的文件，其旧内容将被丢弃。）你还可以在模式字符串中添加 "+" 字符，以表示你想要同时读取和写入，或者添加 "b" 字符，以表示你想要执行“二进制”（与文本相对）I/O。

打开文件时需要注意的一件事是，这是一个可能失败的操作。请求的文件可能不存在，或者可能受到读取或写入保护。（这些可能性本应显而易见，但很容易被遗忘。）如果 fopen 无法打开请求的文件，它将返回一个空指针，在将 fopen 的返回值用作文件指针之前，检查这种情况非常重要。每次调用 fopen 之后通常都会跟随一个测试，如下所示：

```
ifp = fopen("input.dat", "r");
if(ifp == NULL)
{
printf("can't open file\n");
exit or return
}
```

如果 fopen 返回一个空指针，而你将其存储在文件指针变量中并尝试使用它进行 I/O，你的程序通常会崩溃。将 fopen 调用和赋值合并到测试中是很常见的：

```
if((ifp = fopen("input.dat", "r")) == NULL)
{
printf("can't open file\n");
exit or return
```

如果你不习惯使用这些“合并”的测试，不必编写它们，但你会在其他人的代码中看到它们，因此你应该能够读懂它们。

## 自我评估问题

- 1. FILE 类型在头文件 _______ 中预定义。
- 2. 我们可以在 fopen 函数的模式字符串中添加“+”字符，以表示我们想要同时读取和写入。（正确/错误）

### 13.3 关闭文件

虽然你可以打开多个文件，但一次能打开的文件数量是有限制的。如果你的程序会依次打开许多文件，你会希望在使用完每个文件后将其关闭；否则，标准 I/O 库可能会耗尽用于跟踪打开文件的资源。关闭文件只需调用 fclose 并将文件指针作为其参数：

```
fclose(fp);
```

调用 fclose 会安排（如果文件是打开用于输出的）任何最后的缓冲输出最终写入文件，并释放操作系统（和 C 库）为此文件使用的资源。如果你忘记关闭文件，它将在程序退出时自动关闭。

## 自我评估问题

- 3. 关闭文件只需调用 fclose 并将 ________ 作为其参数。
- 4. 如果你忘记关闭文件，它将在程序退出时自动关闭。（正确/错误）

### 13.4 文件上的输入/输出操作

对于我们迄今使用的每个 I/O 库函数，都有一个配套函数，它接受一个额外的文件指针参数，告诉它从哪里读取或写入。printf 的配套函数是 fprintf，文件指针参数排在第一位。要向我们在上一节中打开的 output.dat 文件打印一个字符串，我们可以调用：

```
fprintf(ofp, "Hello, world!\n");
```

getchar 的配套函数是 getc，文件指针是它的唯一参数。要从我们在上一节中打开的 input.dat 文件读取一个字符，我们可以调用：

```
int c;
c = getc(ifp);
```

putchar 的配套函数是 putc，文件指针参数排在最后。要向 output.dat 写入一个字符，我们可以调用
putc(c, ofp);

putchar 的配套函数是 putc，文件指针参数排在最后。要向 output.dat 写入一个字符，我们可以调用
putc(c, ofp);

我们自己的 getline 函数调用 getchar，因此始终读取标准输入。我们可以编写一个配套的 fgetline 函数，它从任意文件指针读取：

```
#include <stdio.h>

/* Read one line from fp, */
/* copying it to line array (but no more than max chars). */
/* Does not place terminating \n in line array. */
/* Returns line length, or 0 for empty line, or EOF for end-of-file. */

int fgetline(FILE *fp, char line[], int max)
{
int nch = 0;
int c;
max = max - 1; /* leave room for '\0' */

while((c = getc(fp)) != EOF)
{
if(c == '\n')
break;
if(nch < max)
{
line[nch] = c;
nch = nch + 1;
}
if(c == EOF && nch == 0) return EOF;

line[nch] = '\0';
return nch;
}
```

现在我们可以通过调用 char line[MAXLINE];
...
fgetline(ifp, line, MAXLINE); 从 ifp 读取一行：

## 程序 13.1：将数据写入文件

```
#include <stdio.h>
main()
{
FILE *fp;
char stuff[25];
int index;
fp = fopen("TENLINES.TXT","w"); /* open for writing */
strcpy(stuff,"This is an example line.");
for (index = 1; index <= 10; index++)
fprintf(fp,"%s Line number %d\n", stuff, index);
fclose(fp); /* close the file before ending program */
}
```

#### 13.4.1 预定义流

除了我们通过调用 fopen 显式打开的文件指针之外，还有三个预定义流。stdin 是一个常量文件指针，对应标准输入，stdout 是一个常量文件指针，对应标准输出。这两个都可以在任何需要文件指针的地方使用；例如，getchar() 与 getc(stdin) 相同，putchar(c) 与 putc(c, stdout) 相同。第三个预定义流是 stderr。与 stdout 类似，stderr 默认通常连接到屏幕。区别在于，当标准输出被重定向时，stderr 不会被重定向。例如，在 Unix 或 MS-DOS 下，当你调用

```
program > filename
```

任何打印到 stdout 的内容都会被重定向到文件 filename，但任何打印到 stderr 的内容仍然会输出到屏幕。stderr 的初衷是它是“标准错误输出”；打印到它上面的错误消息不会消失到输出文件中。例如，当文件无法打开时，打印错误消息的更现实的方法是：

```
if((ifp = fopen(filename, "r")) == NULL)
{
fprintf(stderr, "can't open file %s\\n", filename);
exit or return
}
```

其中 filename 是一个字符串变量，指示要打开的文件名。错误消息不仅打印到 stderr，而且更具信息性，因为它提到了无法打开的文件名。




## 程序 13.2：读取数据文件 input.dat

假设你有一个由行和列组成的数字数据文件：

```
1 2 34
5 6 78
9 10 112
```

假设你想将这些数字读入数组。（实际上，数组将是数组的数组，或“多维”数组；）我们可以通过组合几个部分来编写代码来实现这一点：我们刚刚展示的 fgetline 函数，以及将每行拆分为单词的 getwords 函数。假设数据文件名为 input.dat，代码如下所示：

#define MAXLINE 100

```
#define MAXROWS 10
#define MAXCOLS 10
int array[MAXROWS][MAXCOLS]; char *filename = "input.dat"; FILE *ifp;
char line[MAXLINE];
char *words[MAXCOLS];
int nrows = 0;
int n; int i;

ifp = fopen(filename, "r");
if(ifp == NULL)
{
fprintf(stderr, "can't open %s\n", filename); exit(EXIT_FAILURE);
}
```

```
while(fgetline(ifp, line, MAXLINE) != EOF) {
if(nrows >= MAXROWS)
{
fprintf(stderr, "too many rows\n");
exit(EXIT_FAILURE);
}
```

```
n = getwords(line, words, MAXCOLS);

for(i = 0; i < n; i++)
array[nrows][i] = atoi(words[i]);
nrows++;
}
```

循环的每次迭代都使用 fgetline 从文件中读取一行。每行都使用 getwords 拆分为“单词”；每个“单词”实际上是一个数字。然而，这些数字仍然表示为字符串，因此在存储到数组之前，每个数字都通过调用 atoi 转换为 int。代码检查两种不同的错误条件（无法打开输入文件，以及输入文件中的行数过多），如果发生其中一种条件，它会打印错误消息并退出。exit 函数是一个标准库函数，用于终止你的程序。它在 <stdlib.h> 中声明，并接受一个参数，即程序的退出状态。EXIT_FAILURE 也是由 <stdlib.h> 定义的一个代码，表示程序失败。成功由 EXIT_SUCCESS 代码或简单的 0 表示。（这些值也可以从 main() 返回；用特定状态值调用 exit 本质上等同于从 main() 返回相同的状态值。）

### 自我评估问题

- 5. putchar 的配套函数是 putc，文件指针参数排在第一位。（正确/错误）
- 6. 除了通过调用 fopen 显式打开的文件指针外，还有 __________ 个预定义流。
- 7. getchar() 与 getc(stdin) 相同。（正确/错误）

### 13.5 I/O 操作期间的错误处理

标准 I/O 函数为每个打开的流维护两个指示器，以显示流的文件结束和错误状态。可以通过以下函数对其进行查询和设置：

```
#include <stdio.h>
void clearerr(FILE *stream);
int feof(FILE *stream);
int ferror(FILE *stream);
void perror(const char *s);
```

clearerr 清除流的错误和 EOF 指示器。

如果流的 EOF 指示器被设置，feof 返回非零值，否则返回零。如果流的错误指示器被设置，ferror 返回非零值，否则返回零。

perror 在程序的标准输出上打印一条单行错误消息，前面加上 s 指向的字符串，并附加冒号和空格。错误消息由 errno 的值决定，旨在对导致错误的条件进行一些说明。例如，此程序会产生显示的错误消息：

```c
#include <stdio.h>
main(){

fclose(stdout);
if(fgetc(stdout) >= 0){
fprintf(stderr, "What - no error!\n");
exit(EXIT_FAILURE);
}
perror("fgetc");
exit(EXIT_SUCCESS); }
```

/* Result */
fgetc: Bad file number

### 自我评估问题

- 8. __________ 清除流的错误和 EOF 指示器。
- 9. 如果流的错误指示器被设置，__________ 返回非零值，否则返回零。

### 13.6 文件随机访问

文件 I/O 例程的工作方式都相同；除非用户采取明确步骤更改文件位置指示器，否则文件将按顺序读取和写入。读取后跟写入，再跟读取（如果文件以允许该操作的模式打开），会导致第二次读取从刚写入的数据末尾立即开始。（请记住，stdio 要求用户在读-写-读循环的每个元素之间插入缓冲区刷新操作。）

为了控制这一点，随机访问函数允许控制文件中的隐式读/写位置。无需读取或写入即可移动文件位置指示器，并指示文件上下一次操作的目标字节。

存在三种允许检查或更改文件位置指示器的函数。它们的声明和描述如下。#include <stdio.h>

```
/* return file position indicator */
long ftell(FILE *stream);
int fgetpos(FILE *stream, fpos_t *pos);

/* set file position indicator to zero */
void rewind(FILE *stream);

/* set file position indicator */
int fseek(FILE *stream, long offset, int ptrname);
int fsetpos(FILE *stream, const fpos_t *pos);
```

**ftell** 如果 stream 指向二进制文件，则返回文件位置指示器的当前值（以字符为单位）。对于文本文件，将返回一个“魔法”数字，该数字仅可在随后对 **fseek** 的调用中用于重新定位到当前文件位置指示器。如果失败，则返回 -1L 并设置 **errno**。

**rewind** 将当前文件位置指示器设置为 stream 指示的文件开头。通过调用 rewind 重置文件的错误指示器。不返回任何值。

**fseek** 允许将 stream 的文件位置指示器设置为任意值（针对二进制文件），或者对于文本文件，仅设置为从 ftell 获得的位置，如下所示：

在一般情况下，文件位置指示器设置为从由 ptrname 值确定的文件中的某个点开始的 offset 个字节（字符）。

Offset 可以是负数。ptrname 的值可以是 SEEK_SET（将文件位置指示器相对于文件开头设置）、SEEK_CUR（将文件位置指示器相对于其当前值设置）和 SEEK_END（将文件位置指示器相对于文件末尾设置）。后者不一定保证在二进制流上正常工作。

对于文本文件，offset 必须为零或为同一流之前对 ftell 调用返回的值，并且 ptrname 的值必须是 SEEK_SET。

fseek 清除给定流的文件结束指示器，并擦除任何 ungetc 的记忆。它适用于输入和输出。

成功返回零，禁止的请求返回非零值。

请注意，对于 ftell 和 fseek，必须能够将文件位置指示器的值编码为 long。这对于非常长的文件可能不起作用，因此标准引入了 fgetpos 和 fsetpos，它们的规定方式消除了该问题。

fgetpos 将 stream 的当前文件位置指示器存储在 pos 指向的对象中。存储的值是“魔法”值，仅用于使用 fsetpos 返回到同一流的指定位置。

fsetpos 按上述方式工作，同时也清除流的文件结束指示器并忘记任何 ungetc 操作的影响。

对于这两个函数，成功时返回零；失败时返回非零值并设置 errno。

### 自我评估问题

- 10. 如果 stream 指向二进制文件，__________ 函数返回文件位置指示器的当前值（以字符为单位）。
- 11. fseek 允许将 stream 的文件位置指示器设置为任意值。（正确/错误）
- 12. __________ 将 stream 的当前文件位置指示器存储在 pos 指向的对象中。

### 13.7 命令行参数

我们多次提到，如果程序每次运行都做完全相同的事情，那么它很少有用。另一种给程序提供可变输入的方法是使用命令行参数调用它。它是在调用程序时提供给程序的参数。

（我们或许应该承认，命令行用户界面有点老式，目前有些不受欢迎。如果你使用过 Unix 或 MSDOS，你就知道什么是命令行，但如果你的经验仅限于 Macintosh、Microsoft Windows 或其他图形用户界面，你可能从未见过命令行。事实上，如果你在 Mac 或 Windows 下学习 C，要给程序提供命令行可能会很棘手。）

C 对命令行的模型是它由一系列单词组成，通常由空白字符分隔。你的主程序可以将这些单词作为字符串数组接收，每个字符串一个单词。事实上，C 运行时启动代码总是愿意将此数组传递给你，你要做的就是将 main 声明为接受两个参数，如下所示：int main(int argc, char *argv[])


{
...
}
```

当 main 被调用时，argc 将是命令行参数数量的计数，而 argv 将是参数本身的数组（“向量”）。由于每个单词都是一个字符串，表示为指向字符的指针，argv 是指向字符的指针数组。由于我们不是 *定义* argv 数组，而只是声明一个引用其他地方数组的参数（即 main 的调用者，运行时启动代码），我们不需要为 argv 提供数组维度。（实际上，由于 C 中函数永远不会将数组作为参数接收，argv 也可以被视为指向指向字符的指针，即 char **。但多维数组和指向指针的指针可能会令人困惑，我们还没有涵盖它们，因此我们将把 argv 当作数组来讨论。）（另外，argc 和 argv 的名称并没有什么神奇之处。你可以为 main 的两个参数起任何你喜欢的名字，只要它们具有适当的类型即可。argc 和 argv 的名称是传统的。）

在尝试 argc 和 argv 时，要编写的第一个程序是一个简单打印其参数的程序：

### 程序 13.3：说明命令行参数的使用
#include <stdio.h>

```
main(int argc, char *argv[])
{
int i;

for(i = 0; i < argc; i++)
printf("arg %d: %s\n", i, argv[i]);
return 0;
}
```

（此程序本质上是 Unix 或 MS-DOS 的 echo 命令。）

如果你运行此程序，你会发现构成命令行的“单词”集合包括你键入的用于调用程序的命令（即你的程序的名称）。换句话说，argv[0] 通常指向你的程序的名称，而 argv[1] 是第一个参数。

关于程序应如何解释其命令行，没有绝对的规则。Unix 有一套约定，MS-DOS 有一套，VMS 也有一套。通常你会遍历参数，也许将一些视为选项标志，将另一些视为实际参数（输入文件等），对每个参数进行解释或采取行动。由于每个参数都是一个字符串，你将不得不使用 strcmp 或类似函数将参数与你可能查找的任何模式进行匹配。请记住，argc 包含命令行上的单词数量，且 argv[0] 是命令名，因此如果 argc 为 1，则没有参数可供检查。（你永远不想查看 argv[i]，其中 i >= argc，因为它将是空指针或无效指针。）

以下是 argc 和 argv 使用的另一个示例：

### 程序 13.4：说明命令行参数的使用

```
void main(int argc, char *argv[])
{
if (argc != 2) {
printf("Specify a password");
exit(1);
}
if (!strcmp(argv[1], "password"))
printf("Access Permitted");
else
{
printf("Access denied");
exit(1);
}
program code here ......
}
```

只有在命令行参数中输入正确密码时，此程序才允许访问其代码。命令行参数有许多用途，它们可以是一个强大的工具。

另一个示例是，这是一个将一个或多个输入文件复制到其标准输出的程序。由于“标准输出”默认通常是屏幕，因此这是一个用于显示文件的有用程序。（它类似于名称晦涩的 Unix cat 命令，以及 MS-DOS type 命令。）

### 程序 13.5：将一个或多个输入文件复制到标准输出
#include <stdio.h>

```
main(int argc, char *argv[])
{
int i;
FILE *fp;
int c;

for(i = 1; i < argc; i++)
{
fp = fopen(argv[i], "r");
if(fp == NULL)
{
fprintf(stderr, "cat: can't open %s\n", argv[i]); continue;
}
while((c = getc(fp)) != EOF) putchar(c);
fclose(fp);
}
return 0;
}
```

作为历史注记，Unix cat 程序之所以这样命名，是因为它可以用于将两个文件连接在一起，如下所示：
cat a b > c

这说明将错误消息打印到 stderr 是个好主意，这样它们就不会被重定向。本示例中的“无法打开文件”消息还包括程序名称以及文件名。

错误消息中通常还适合包含的另一条信息是操作失败的原因（如果已知）。对于操作系统问题，例如无法打开文件，表示错误的代码通常存储在全局变量 errno 中。标准库函数 strerror 将把 errno 值转换为人类可读的错误消息字符串。因此，更具信息量的错误消息输出将是

```
fp = fopen(argv[i], "r");
if(fp == NULL)
fprintf(stderr, "cat: can't open %s: %s\n",
argv[i], strerror(errno));
```

如果你使用这样的代码，可以 #include <errno.h> 来获取 errno 的声明，以及 <string.h> 来获取 strerror() 的声明。

最后一个示例程序接受两个命令行参数。第一个是文件名，第二个字符。程序搜索指定的文件，查找该字符。如果文件中包含至少一个这样的字符，它会报告这一事实。该程序使用 argv 来访问文件名和要搜索的字符。

### 程序 13.6：搜索指定文件，查找字符

```
/*Search specified file for specified character. */
#include <stdio.h>
#include <stdlib.h>
void main(int argc, char *argv[])
{
FILE *fp; /* file pointer */
char ch;

/* see if correct number of command line arguments */ if(argc != 3) {
printf("Usage: find <filename> <ch>\n");
exit(1);
}

/* open file for input */
if ((fp = fopen(argv[1], "r")) == NULL) { printf("Cannot open file \n");
exit(1);
}
/* look for character */
while ((ch = getc(fp)) != EOF) /* where getc() is a */
if (ch == *argv[2]) { /* function to get one char */
printf("%c found", ch); /* from the file */
break;
}
fclose(fp);
}
```

## 自我评估问题

- 13. 命令行参数是在程序调用时提供给程序的参数。（正确/错误）
- 14. 在 main() 的命令行参数中，argv 是指向________的指针数组。
- 15. __________ 是在程序调用时提供给程序的参数。

### 13.8 总结

“标准输入”和“标准输出”是两个预定义的 I/O 流，对我们而言是隐式可用的。要实际打开一个文件，并接收你将存储在文件指针变量中的“标记”，你需要调用 fopen。fopen 接受一个文件名（作为字符串）和一个模式值，该值指示（其中包括）你打算读取还是写入此文件。文件指针会跟踪（无论是为了你还是为了库）你正在讨论哪个文件。

对于我们已有的每个 I/O 库函数，都有一个配套函数，它接受一个额外的文件指针参数，告诉它从哪里读取或写入。标准 I/O 函数为每个打开的流维护两个指示器，以显示流的文件结束和错误状态。随机访问函数允许控制文件中的隐式读/写位置。命令行参数是在程序调用时提供给程序的参数。

### 13.9 终端问题

- 1. 以下显示了 C 程序的骨架轮廓：#include <stdio.h>
  main()
  {
  FILE *pt1, *pt2; char name[20];
  pt1 = fopen("sample.old", "r"); pt2 = fopen("sample.new","w"); .........
  fclose(pt1);
  fclose(pt2);
  }
  a) 从数据文件 sample.old 读取由 name 表示的字符串。
  b) 在屏幕上显示它
  c) 输入更新后的字符串。
  d) 将新字符串写入数据文件 sample.new

- 2. 什么是命令行参数及其用途？请解释

### 13.10 自我评估问题答案

- 1. stdio.h
- 2. 正确
- 3. 文件指针
- 4. 正确
- 5. 错误
- 6. 三
- 7. 正确
- 8. clearerr
- 9. ferror
- 10. ftell
- 11. 正确
- 12. fgetpos
- 13. 正确
- 14. char
- 15. 命令行参数

### 13.11 终端问题答案

- 1. a) fscanf(pt1, "%s", name);
  b) printf("Name: %s\n", name);





c)puts("New Name:");
gets(name);
d)fputs(name, pt2);

- 2. 命令行参数是程序被调用时提供给程序的参数。（有关更多详细信息，请参阅 13.7）

### 13.12 练习

- 1. 描述函数 getc() 和 putc() 的用法。
- 2. 打开数据文件是什么意思？如何实现？
- 3. 区分以下函数：
  - a) getc 和 getchar
  - b) printf 和 fprintf
  - c) feof 和 ferror
- 4. 解释 fseek 函数的一般语法。
- 5. 编写一个程序，将一个文件的内容复制到另一个文件。
- 6. 两个数据文件 DATA1 和 DATA2 包含已排序的整数列表。编写一个程序，生成第三个文件 DATA，其中包含这两个列表的单个已排序合并列表。使用命令行参数指定文件名。
- 7. 下面显示了 C 程序的骨架轮廓。

```
#include <stdio.h>
main()
{
FILE *pt1, *pt2;
int a;
float b;
char c;
pt1 = fopen("sample.old", "r");
pt2= fopen ("sample.new","w");
......
fclose(pt1);
fclose(pt2);
}
```

- a) 从数据文件 sample.old 读取 a、b 和 c 的值。
- b) 在屏幕上显示每个值并输入更新后的值。
- c) 将新值写入数据文件 sample.new。格式化浮点值，使写入 sample.new 的小数位数不超过两位。

## 第 14 单元 高级数据表示

### 结构：

- 目标
- 14.2 探索数据表示
- 14.3 抽象数据类型
- 14.4 作为抽象数据类型的栈
- 栈的数组实现
- 使用链式表示实现栈
- 栈的应用
- 14.5 作为抽象数据类型的队列
- 队列的数组实现
- 使用链表表示实现队列
- 循环队列
- 队列的应用
- 14.6 总结
- 14.7 终结问题
- 14.8 自我评估问题答案
- 14.9 终结问题答案
- 14.10 练习

### 14.1 简介

学习计算机语言就像学习音乐、木工或工程。起初，你使用行业工具，练习音阶，学习锤子哪一端该握、哪一端该避开，解决无数涉及下落、滑动和平衡物体的问题。迄今为止，你在这本书中一直在获取和练习技能，学习创建变量、结构、函数等等。然而，最终你会进入更高级的阶段，使用工具变得得心应手，真正的挑战是设计和创建项目。你会培养将项目视为一个连贯整体的能力。本单元专注于这个更高级别。你可能会发现这里的内容比前面的单元稍微有挑战性一些，但你也可能会觉得它更有回报，因为它帮助你从学徒的角色转变为工匠的角色。

我们将从检查程序设计的一个重要方面开始：程序表示数据的方式。程序开发中最重要的方面通常是找到程序所操作数据的良好表示。正确处理数据表示可以使编写程序的其余部分变得简单。到目前为止，你已经了解了 C 的内置数据类型：简单变量、数组、指针、结构和联合。

然而，找到正确的数据表示通常不仅仅是选择一种类型。你还应该考虑哪些操作是必要的。也就是说，你应该决定如何存储数据，并定义对该数据类型有效的操作。例如，C 实现通常将 C int 类型和 C 指针类型都存储为整数，但这两种类型有不同的有效操作集。例如，你可以将一个整数乘以另一个整数，但不能将指针乘以指针。你可以使用 * 运算符解引用指针，但该操作对整数没有意义。C 语言为其基本类型定义了有效操作。但是，当你设计数据表示方案时，你可能需要自己定义有效操作。在 C 中，你可以通过设计 C 函数来表示所需的操作来做到这一点。简而言之，设计数据类型包括决定如何存储数据以及设计一组函数来管理数据。你还将研究一些算法，即操作数据的配方。作为程序员，你将掌握一系列这样的配方，并一遍又一遍地应用于类似问题。

本单元探讨设计数据类型的过程，该过程将算法与数据表示相匹配。在其中，你将遇到一些常见的数据形式，例如栈和队列。

你还将接触抽象数据类型（ADT）的概念。ADT 以面向问题而非面向语言的方式封装方法和数据表示。设计 ADT 后，你可以轻松地在不同情况下重复使用它。理解 ADT 在概念上为你进入面向对象编程（OOP）和 C++ 语言的世界做好准备。

### 目标：

- 学习本单元后，你应该能够：
  - 使用 C 表示各种数据类型
  - 实现新算法并提高从概念上开发程序的能力
  - 实现抽象数据类型 (ADT)
  - 实现两种抽象数据类型——栈和队列；讨论栈和队列的应用

### 14.2 探索数据表示

让我们先思考一下数据。假设你必须创建一个通讯录程序。你会使用什么数据形式来存储信息？由于每个条目都关联着各种信息，因此用结构表示每个条目是合理的。你如何表示多个条目？使用标准结构数组？使用动态数组？使用其他形式？条目应该按字母顺序排列吗？你应该能够按邮政编码搜索条目吗？按区号？你想要执行的操作可能会影响你决定如何存储信息。简而言之，在开始编码之前，你有很多设计决策需要做。

你会如何表示要存储在内存中的位图图形图像？位图图像是屏幕上的每个像素单独设置的图像。在黑白屏幕时代，你可以使用一个计算机位（1 或 0）来表示一个像素（开或关），因此得名位图。使用彩色显示器时，描述一个像素需要不止一位。例如，如果你为每个像素专门分配 8 位，可以获得 256 种颜色。现在，行业已转向 65,536 种颜色（每像素 16 位）、16,777,216 种颜色（每像素 24 位）、2,147,483,648 种颜色（每像素 32 位），甚至更多。如果你有 1600 万种颜色，且显示器分辨率为 1024x768，你将需要 1890 万位（2.25 MB）来表示一屏位图图形。这是正确的方法吗，还是你可以开发一种压缩信息的方法？这种压缩应该是无损的（无数据丢失）还是有损的（丢失相对不重要的数据）？同样，在深入编码之前，你有很多设计决策需要做。让我们来处理表示数据的一个特定案例。假设你想编写一个程序，使你能够输入一年中看过的所有电影（包括录像带）列表。对于每部电影，你想记录各种信息，例如标题、上映年份、导演、主演、时长、电影类型（喜剧、科幻、爱情、烂片等等）、你的评价等等。这表明为每部电影使用结构，为列表使用结构数组。为了简化问题，让我们将结构限制为两个成员：电影标题和你的评价，即 0 到 10 级的排名。程序 6.1 显示了使用这种方法的精简实现。

### 程序 14.1：films1.c 程序

```
/* films1.c -- using an array of structures */
#include <stdio.h>
#define TSIZE 45 /* size of array to hold title */
#define FMAX 5 /* maximum number of film titles */
struct film {
char title[TSIZE];
```





```c
int rating;
} ;

int main(void)
{
    struct film movies[FMAX];
    int i = 0;
    int j;

    puts("Enter first movie title:");
    while (i < FMAX && gets(movies[i].title) != NULL && movies[i].title[0] != '\0')
    {
        puts("Enter your rating <0-10>:");
        scanf("%d", &movies[i++].rating);
        while (getchar() != '\n')
            continue;
        puts("Enter next movie title (empty line to stop):");
    }
    if (i == 0)
        printf("No data entered. ");
    else
        printf("Here is the movie list:\n");
    for (j = 0; j < i; j++)
        printf("Movie: %s Rating: %d\n", movies[j].title,
               movies[j].rating);
    printf("Bye!\n");
    return 0;
}
```

该程序创建一个结构体数组，并用用户输入的数据填充该数组。输入将持续进行，直到数组已满（FMAX 测试）、到达文件末尾（NULL 测试），或用户在行首按下回车键（'\0' 测试）。

这种表述存在一些问题。首先，该程序很可能会浪费大量空间，因为大多数电影的标题并不长达 40 个字符，但有些电影的标题确实很长。其次，许多人会觉得每年限制五部电影过于严格。当然，你可以提高这个限制，但什么值才是合适的？有些人一年会看 500 部电影，所以你可以将 FMAX 增加到 500，但这对某些人来说可能仍然太小，而对另一些人来说又可能浪费大量内存。此外，有些编译器会为自动存储类变量（如 movies）设置默认内存限制，如此大的数组可能会超过该值。你可以通过将数组设为静态数组或外部数组，或指示编译器使用更大的栈来解决这个问题，但这并未解决真正的问题。

这里的真正问题是数据表示过于不灵活。你必须在编译时做出一些本应在运行时做出的决定。这表明应切换到使用动态内存分配的数据表示。

你可以尝试如下做法：

```c
#define TSIZE 45 /* size of array to hold title */
struct film {
    char title[TSIZE];
    int rating;
};
...
int n, i;
```

```c
struct film *movies; /* pointer to a structure */
...
printf("Enter the maximum number of movies you'll enter:\n");
scanf("%d", &n);
movies = (struct film *)malloc(n * sizeof(struct film));
```

在这里，你可以像使用数组名一样使用指针 `movies`：`while (i < FMAX && gets(movies[i].title) != NULL && movies[i].title[0] != '\0')`

通过使用 `malloc()`，你可以将元素个数的确定推迟到程序运行时，因此如果只需要 20 个元素，程序无需分配 500 个元素。然而，这将提供正确条目数量的负担放在了用户身上。

## 自我评估问题

- 1. __________ 图像是指屏幕上的每个像素单独设置的图像。
- 2. 当对象所需的内存位置数量事先未知时，分配内存位置的最佳解决方案是使用 __________ 内存分配。

### 14.3 抽象数据类型

抽象数据类型（ADT）是一种以如下方式组织的数据类型：对象的规范和对象操作的规范与对象的表示及操作的实现相分离。

某些编程语言提供显式机制来支持规范与实现之间的区别。虽然 C 语言没有实现 ADT 的显式机制，但使用相同的概念来设计数据类型仍然是可能的，也是可取的。

ADT 的操作规范与操作实现有何不同？规范包括每个函数的名称、其参数的类型及其结果的类型。还应有对函数功能的描述，但不涉及内部表示或实现细节。这一要求非常重要，它意味着抽象数据类型与实现无关。此外，可以将数据类型的函数分为几个类别：

- 1) 创建者/构造函数：这些函数创建指定类型的新实例。
- 2) 转换器：这些函数也创建指定类型的实例，通常通过使用一个或多个其他实例。
- 3) 观察者/报告器：这些函数提供关于类型实例的信息，但不会更改该实例。

通常，ADT 定义将包含这三个类别中每个类别的至少一个函数。

### 14.4 作为抽象数据类型的栈

栈只是一个元素列表，允许在一端（称为栈顶）进行插入和删除。这意味着可以按元素插入栈的逆序从栈中删除元素。因此，栈数据结构表现出 LIFO（后进先出）属性。Push（压入）和 pop（弹出）分别是用于向栈中插入元素和从栈中删除元素的操作。图 14.1 显示了 push 和 pop 操作对栈的影响。

```
B C
A A A A A
Empty stack Push(A) Push(B) Pop() Push(C) Pop()

Indicates stack top position
```

## 图 14.1：栈操作

由于栈基本上是一个列表，它可以使用数组或链式表示来实现。

#### 14.4.1 使用数组实现栈

当使用数组实现栈时，push 和 pop 操作通过数组可用的操作来实现。数组实现的局限性在于，栈无法根据要求动态增长和收缩。

## 程序 14.2：使用数组实现栈的完整 C 程序如下：

```c
#include <stdio.h>

#define MAX 10 /* The maximum size of the stack */
#include <stdlib.h>

void push(int stack[], int *top, int value)
{
    if (*top < MAX)
    {
        *top = *top + 1;
        stack[*top] = value;
    }
    else
    {
        printf("The stack is full cannot push a value\n");
        exit(0);
    }
}

void pop(int stack[], int *top, int *value)
{
    if (*top >= 0)
    {
        *value = stack[*top];
        *top = *top - 1;
    }
    else
    {
        printf("The stack is empty cannot pop a value\n");
        exit(0);
    }
}

void main()
{
    int stack[MAX];
    int top = -1;
    int n, value;
    do
    {
        do
        {
            printf("Enter the element to be pushed\n");
            scanf("%d", &value);
            push(stack, &top, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to pop an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            pop(stack, &top, &value);
            printf("The value popped is %d\n", value);
            printf("Enter 1 to pop an element\n");
            scanf("%d", &n);
        }

        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

#### 14.4.2 使用链式表示实现栈

最初列表为空，因此顶指针为 NULL。push 函数将现有列表的指针作为第一个参数，将要压入的数据值作为第二个参数，使用该数据值创建一个新节点，并将其添加到现有列表的顶部。pop 函数将现有列表的指针作为第一个参数，将用于返回弹出值的数据对象的指针作为第二个参数。因此，它检索顶指针所指向节点的值，将顶指针移至下一个节点，并销毁原顶指针所指向的节点。

如果使用此策略创建包含四个数据值（10、20、30 和 40）的栈，则栈将如图 14.2 所示创建。最初 top=NULL。

![](img/c7b2cbb2f955507c006f5e692cf7124e_336_0.png)

图 14.2：链式栈

## 程序 14.3：使用链表实现栈的完整 C 程序如下

```c
#include <stdio.h>
struct node
{
    int data;
    struct node *link;
};
struct node *push(struct node *p, int value)
{
    struct node *temp;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node
    using data value
    passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->link = p;
    p = temp;
    return (p);
}
```



struct node *pop(struct node *p, int *value) {
    struct node *temp;
    if (p == NULL) {
        printf(" The stack is empty can not pop Error\n");
        exit(0);
    }
    *value = p->data;
    temp = p;
    p = p->link;
    free(temp);
    return(p);
}

void main() {
    struct node *top = NULL;
    int n, value;
    do {
        do {
            printf("Enter the element to be pushed\n");
            scanf("%d", &value);
            top = push(top, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to pop an element\n");
        scanf("%d", &n);
        while (n == 1) {
            top = pop(top, &value);
            printf("The value popped is %d\n", value);
            printf("Enter 1 to pop an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}

#### 14.4.3 栈的应用

栈的一个应用是表达式求值。像 a = b + c*d/ e–f 这样的复杂赋值语句可能有多种不同的解释。因此，为了赋予唯一含义，使用了优先级和结合性规则。但是，以当前形式（称为中缀表示法）由计算机求值表达式仍然很困难。在中缀表示法中，二元运算符位于操作数之间。一元运算符位于操作数之前。为了对其求值，首先将其转换为后缀形式，其中运算符位于操作数之后。例如，表达式 a*(b–c)/d 的后缀形式是 abc-*d/。后缀表达式的好处在于，它们不需要任何优先级规则或括号来进行唯一定义。因此，可以使用基于栈的算法对后缀表达式进行求值。

## 程序 14.4：将中缀表达式转换为前缀形式的程序

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#define N 80
typedef enum {FALSE, TRUE} bool;
#include "stack.h"
#include "queue.h"
#define NOPS 7

char operators[] = "()/^*+-";
int priorities[] = {4, 4, 3, 2, 2, 1, 1};
char associates[] = " RLLLL";

char t[N]; char *tptr = t; // this is where prefix will be saved.
int getIndex(char op) {
    /*
    *returns index of op in operators.
    */
    int i;
    for (i = 0; i < NOPS; ++i)
        if (operators[i] == op)
            return i;
    return -1;
}
int getPriority(char op) {
    /*
    *returns priority of op.
    */
    return priorities[getIndex(op)];
}

char getAssociativity(char op) {
    /*
    *returns associativity of op.
    */
    return associates[getIndex(op)];
}
void processOp(char op, queue *q, stack *s) {
    /*
    *performs processing of op.
    */
    switch (op) {
    case ')':
        printf("\tS pushing )...\n");
        sPush(s, op);
        break;
    case '(':
        while (!qEmpty(q)) {
            *tptr++ = qPop(q);
            printf("\tQ popping %c...\n", *(tptr - 1));
        }
        while (!sEmpty(s)) {
            char popop = sPop(s);
            printf("\tS popping %c...\n", popop);
            if (popop == ')')
                break;
            *tptr++ = popop;
        }
        break;
    default: {
        int priop; // priority of op.
        char topop; // operator on stack top.
        int pritop; // priority of topop.
        char assstop; // associativity of topop.
        while (!sEmpty(s)) {
            priop = getPriority(op);
            topop = sTop(s);
            pritop = getPriority(topop);
            assstop = getAssociativity(topop);
            if ((pritop < priop) || (pritop == priop && assstop == 'L') || (topop == ')'))
                break;
            while (!qEmpty(q)) {
                *tptr++ = qPop(q);
                printf("\tQ popping %c...\n", *(tptr - 1));
            }
            *tptr++ = sPop(s);
            printf("\tS popping %c...\n", *(tptr - 1));
        }
        printf("\tS pushing %c...\n", op);
        sPush(s, op);
        break;
    }
    }
}
bool isop(char op) {
    /* is op an operator? */
    return (getIndex(op) != -1);
}
char *in2pre(char *str) /* returns valid infix expr in str to prefix. */
{
    char *sptr;
    queue q = {NULL};
    stack s = NULL;
    char *res = (char *)malloc(N * sizeof(char));
    char *resptr = res;
    tptr = t;
    for (sptr = str + strlen(str) - 1; sptr != str - 1; sptr--) {
        printf("processing %c tptr-t=%d...\n", *sptr, tptr - t);
        if (isalpha(*sptr)) // if operand.
            qPush(&q, *sptr);
        else if (isop(*sptr)) // if valid operator.
            processOp(*sptr, &q, &s);
        else if (isspace(*sptr)) // if whitespace.
            ;
        else {
            fprintf(stderr, "ERROR:invalid char %c.\n", *sptr);
            return "";
        }
    }
    while (!qEmpty(&q)) {
        *tptr++ = qPop(&q);
        printf("\tQ popping %c...\n", *(tptr - 1));
    }
    while (!sEmpty(&s)) {
        *tptr++ = sPop(&s);
        printf("\tS popping %c...\n", *(tptr - 1));
    }
    *tptr = 0;
    printf("t=%s.\n", t);
    for (tptr--; tptr != t - 1; tptr--) {
        *resptr++ = *tptr;
    }
    *resptr = 0;
    return res;
}
int main() {
    char s[N];

    puts("enter infix freespaces max 80. ");
    gets(s);
    while (*s) {
        puts(in2pre(s));
        gets(s);
    }

    return 0;
}
```

## 说明

1. 在中缀表达式中，二元运算符分隔其操作数（一元运算符位于其操作数之前）。在后缀表达式中，运算符的操作数位于运算符之前。在前缀表达式中，运算符位于其操作数之前。与后缀类似，前缀表达式也是无括号的，也就是说，任何中缀表达式都可以无歧义地写成其前缀等价形式，而不需要括号。

2. 要将中缀表达式转换为逆前缀，需从右到左扫描。维护一个操作数队列，需注意中缀和前缀中操作数的顺序保持不变。因此，在扫描中缀表达式时，每当遇到操作数，就将其入队。如果扫描的元素是右括号（')'），则将其压入运算符栈。如果扫描的元素是左括号（'('），则将操作数队列清空到前缀输出，接着弹出运算符栈中直到（但不包括）右括号的所有运算符。

3. 如果扫描的元素是任意运算符 o，则检查运算符栈中优先级高于 o 的运算符。这些运算符在清空操作数队列后被弹出并写入前缀输出。最后，运算符 o 被压入栈中。

4. 当中缀表达式扫描完成后，首先清空操作数队列，然后清空运算符栈到前缀输出。中缀输入中的任何空白字符都被忽略。因此，可以反转前缀输出以获得中缀输入所需的前缀表达式。

## 示例

如果中缀表达式是 a*b + c/d，则从右到左扫描表达式时算法的不同快照如表 14.1 所示。

| 步骤 | 表达式元素 | 剩余操作数 | 已扫描运算符队列 | 前缀输出栈 |
|------|-----------|-----------|----------------|-----------|
| 0 | a*b+c/d | 无 | 空 | 空 |
| 1 | a*b+c/d | d | 空 | 无 |
| 2 | a*b+ c / d | / | 空 | |
| 3 | a*b+ c d | c | / | 无 |
| 4 | a*b + | + | dc/ | |
| 5 | a* b | + | dc/ | |
| 6 | A * b | +dc/ | | |
| 7 | 无 | A b | a *+dc/ | |
| 8 | 无 | 无 | 空 | dc/ba*+ |

得到的最终前缀输出是 dc/ba*+，其逆序为 +*ab/cd，即输入中缀表达式 a*b + c/d 的前缀等价形式。请注意，在步骤 1、3、5 和 7 中，所有操作数都只是被推入队列。在步骤 2 中，运算符 / 被推入空的运算符栈。

在步骤 4 中，运算符 + 与栈中的元素进行比较。由于 /（除法）的优先级高于 +（加法），队列被清空到前缀输出（因此得到输出 ‘dc’），然后写入运算符 /（因此得到输出 ‘dc/’）。接着将运算符 + 压入栈。在步骤 6 中，运算符 * 与栈元素进行比较。由于 *（乘法）的优先级高于 +（加法），* 被压入栈。步骤 8 表示中缀表达式已全部扫描。因此，操作数队列被清空到前缀输出（得到 ‘dc/ba’），接着清空运算符栈（得到 ‘dc/ba*+’）。

## 要点

- 1. 前缀表达式是无括号的。
- 2. 要将中缀表达式转换为前缀等价形式，需从右到左扫描。得到的前缀表达式是所需前缀等价形式的逆序。
- 3. 中缀到前缀的转换需要一个操作数队列和一个栈，这与中缀到后缀的转换类似。
- 4. 前缀表达式中操作数的顺序与其中缀等价形式相同。
- 5. 如果扫描的运算符 o1 与栈顶运算符 o2 优先级相同，则检查 o2 的结合性。如果 o2 是右结合的，则将其从栈中弹出。

## 自我评估问题：

- 3. 栈也被称为 ______ 数据结构。





- 4. 使用数组实现栈的缺点是：
  - (a) 栈不能增长
  - (b) 栈可以增长
  - (c) 即使栈为空，数组也不能增长
  - (d) 数组可以无限增长

- 5. 后缀表达式用于表达式求值。（判断题）

### 14.5 作为抽象数据类型的队列

队列也是一种元素列表，允许在一端进行插入（称为 rear，即队尾），在另一端进行删除（称为 front，即队头）。这意味着队列中元素的删除顺序与元素插入队列的顺序相同。因此，队列数据结构表现出 FIFO（先进先出）属性。插入和删除分别是用于向队列插入元素和从队列删除元素的操作。图 14.3 显示了 insert 和 delete 操作对队列的影响。最初，front 和 rear 均初始化为 -1。

![](img/c7b2cbb2f955507c006f5e692cf7124e_349_0.png)

图 14.3: 队列操作

#### 14.5.1 队列的数组实现

当使用数组实现队列时，insert 和 delete 操作是通过数组可用的操作来实现的。数组实现的局限在于，队列无法根据要求动态增长和收缩。

### 程序 14.5：这里展示了一个使用数组实现队列的完整 C 程序

```c
#include <stdio.h>
#define MAX 10 /* The maximum size of the queue */
#include <stdlib.h>

void insert(int queue[], int *rear, int value)
{
    if (*rear < MAX - 1)
    {
        *rear = *rear + 1;
        queue[*rear] = value;
    }
    else
    {
        printf("The queue is full can not insert a value\n");
        exit(0);
    }
}

void delete(int queue[], int *front, int rear, int *value)
{
    if (*front == rear)
    {
        printf("The queue is empty can not delete a value\n");
        exit(0);
    }
    *front = *front + 1;
    *value = queue[*front];
}

void main()
{
    int queue[MAX];
    int front, rear;
    int n, value;
    front = rear = -1;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(queue, &rear, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(queue, &front, rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

#### 14.5.2 使用链表表示法实现队列

最初，列表为空，因此 front 和 rear 指针均为 NULL。insert 函数创建一个新节点，将新数据值放入其中，将其附加到现有列表，并使 rear 指针指向它。delete 函数检查队列是否为空，如果不为空，则获取 front 指向的节点的数据值，推进 front，并释放已检索数据值的节点的存储空间。

如果使用上述策略创建包含四个数据值（10、20、30 和 40）的队列，则队列将如图 14.4 所示创建。

![](img/c7b2cbb2f955507c006f5e692cf7124e_353_0.png)

图 14.4: 链式队列

### 程序 14.6：这里展示了一个使用链表实现队列的完整 C 程序

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};

void insert(struct node **front, struct node **rear, int value)
{
    struct node *temp;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node using data value passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->link = NULL;
    if (*rear == NULL)
    {
        *rear = temp;
        *front = *rear;
    }
    else
    {
        (*rear)->link = temp;
        *rear = temp;
    }
}

void delete(struct node **front, struct node **rear, int *value)
{
    struct node *temp;
    if ((*front == *rear) && (*rear == NULL))
    {
        printf("The queue is empty cannot delete Error\n");
        exit(0);
    }
    *value = (*front)->data;
    temp = *front;
    *front = (*front)->link;
    if (*rear == temp)
        *rear = (*rear)->link;
    free(temp);
}

void main()
{
    struct node *front = NULL, *rear = NULL;
    int n, value;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(&front, &rear, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(&front, &rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

#### 14.5.3 循环队列

之前实现的问题是，即使有相当一部分空间空闲，insert 函数也会发出队列已满的信号。这是因为队列有向右移动的趋势，除非‘front’赶上‘rear’并且两者在删除过程中再次重置为 0。为了解决这个问题，每次删除时都需要将数组元素向左移动一位。但这会使删除过程变得低效。因此，解决这个问题的高效方法是将数组视为循环数组，如图 14.5 所示。最初，front 和 rear 均初始化为 0。

![](img/c7b2cbb2f955507c006f5e692cf7124e_357_0.png)

图 14.5: 循环队列

### 程序 14.7：这里展示了一个实现循环队列的完整 C 程序

```c
#include <stdio.h>
#define MAX 10 /* The maximum size of the queue */
#include <stdlib.h>

void insert(int queue[], int *rear, int front, int value)
{
    *rear = (*rear + 1) % MAX;
    if (*rear == front)
    {
        printf("The queue is full can not insert a value\n");
        exit(0);
    }
    queue[*rear] = value;
}

void delete(int queue[], int *front, int rear, int *value)
{
    if (*front == rear)
    {
        printf("The queue is empty can not delete a value\n");
        exit(0);
    }
    *front = (*front + 1) % MAX;
    *value = queue[*front];
}

void main()
{
    int queue[MAX];
    int front, rear;
    int n, value;
    front = 0;
    rear = 0;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(queue, &rear, front, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(queue, &front, rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

#### 14.5.4 队列的应用

队列数据结构的一个应用是操作系统调度器所需维护的优先级队列的实现。这是一种每个元素都有优先级值的队列，元素需要按优先级递减的顺序插入队列。这需要更改用于向队列插入元素的函数。delete 函数不需要更改。

### 程序 14.8：这里展示了一个实现优先级队列的完整 C 程序

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    int priority;
    struct node *link;
};
void insert(struct node **front, struct node **rear, int value, int priority)
{
    struct node *temp, *temp1;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node using data value passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->priority = priority;
    temp->link = NULL;
    if (*rear == NULL) /* This is the first node */
    {
        *rear = temp;
        *front = *rear;
    }
    else
    {
        if ((*front)->priority < priority)
        /* the element to be inserted has highest priority hence should be the first element*/
        {
            temp->link = *front;
            *front = temp;
        }
        else
        if ((*rear)->priority > priority)
        /* the element to be inserted has lowest priority hence should be the last element*/
        {
            (*rear)->link = temp;
            *rear = temp;
        }
        else
        {
            temp1 = *front;
            while ((temp1->link)->priority >= priority)
            /* find the position and insert the new element */
```





```c
temp1=temp1->link;
temp->link = temp1->link;
temp1->link = temp;
}
}

void delete(struct node **front, struct node **rear, int *value, int *priority) {
struct node *temp;
if((*front == *rear) && (*rear == NULL))
{

printf("The queue is empty cannot delete Error\n");
exit(0);
}

*value = (*front)->data;
*priority = (*front)->priority;
temp = *front;
*front = (*front)->link;
if(*rear == temp)
*rear = (*rear)->link;
free(temp);
}


void main()
{
struct node *front=NULL,*rear = NULL;
int n,value, priority;
do
{
do
{
printf("Enter the element to be inserted and its priority\n");
scanf("%d %d",&value,&priority);
insert(&front,&rear,value,priority);
printf("Enter 1 to continue\n");
scanf("%d",&n);
} while(n == 1);
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
while( n == 1)
{
delete(&front,&rear,&value,&priority);

printf("The value deleted is %d and its priority is %d\n",value,priority);
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
}
printf("Enter 1 to delete an element\n");
scanf("%d",&n);
} while( n == 1);
}
```

## 自评问题

- 6. 队列也被称为________数据结构。
- 7. 在队列的链式实现中，新添加的元素是前端元素。（判断正误）
- 8. ________队列的一个应用是在操作系统调度器需要维护的优先级队列的实现中。

### 14.6 总结

程序开发最重要的方面是为程序所操作的数据找到一个良好的表示。栈和队列是计算机编程中常用的抽象数据类型（ADT）的示例。栈基本上是一个列表，只允许从一端（称为栈顶）进行插入和删除，因此它是一种表现出LIFO（后进先出）属性的数据结构。栈的一个重要应用是在编程语言中实现递归。队列也是一个列表，允许从一端（称为队尾）进行插入，从另一端（称为队头）进行删除，因此它是一种表现出FIFO（先进先出）属性的数据结构。当栈/队列的大小事先已知时，可以使用数组实现，并且效率更高。

当栈/队列的大小事先未知时，则使用链式表示。它提供了更多灵活性。循环队列是一种队列，其中最后一个元素的下一个元素是第一个元素。

### 14.7 终端问题

1. 将以下中缀表达式转换为后缀表达式：
   a/b-c+d*e-a*c
2. 将以下中缀表达式转换为前缀表达式：
   a*(b+c)/d-g
3. 编写一个表达式，使循环队列中的front指针指向下一个位置？
4. 判断正误：
   - 栈用于递归程序。
5. 运行时内存分配也称为____。

### 14.8 自评问题答案

- 1. 位图
- 2. 动态
- 3. LIFO
- 4. (a) 栈不能增长
- 5. 正确
- 6. FIFO
- 7. 错误
- 8. 优先级

### 14.9 终端问题答案

- 1. ab/c-de*+ac*
- 2. -/*a+bcdg
- 3. *front = (*front + 1) % MAX;
- 4. 正确
- 5. 动态内存分配。

### 14.10 练习

1. 编写一个C程序来实现字符栈。
2. 编写一个C程序来实现双端队列，即允许在任一端执行插入和删除操作的队列。使用链式表示。
3. 编写一个程序来反转链表。
4. 编写一个程序来从链表中删除一个节点。
5. 编写一个程序在链表中将一个节点插入到给定节点之后。
6. 什么是后缀表达式？编写一个程序将中缀表达式转换为后缀表达式。
7. 编写一个程序来求值后缀表达式。
8. 编写一个函数来检查栈是否已满。
9. 编写一个函数来检查队列是否为空。
10. 为什么栈和队列被称为抽象数据类型？请解释。

## 参考文献:

- 1. E. Balagurusamy, “Programming with ANSI C”, Tata McGraw-Hill Publishers, New Delhi.
- 2. Byron S. Gottfried, Schaum’s Outline Series, “Theory and Problems of Programming with C”, Tata McGraw-Hill Publishers, New Delhi.
- 3. Stephen C. Kochan, “Programming in C”, CBS Publishers, Revised Edition, New Delhi.
- 4. Brian W. Kernighan and Dennis M. Ritchie, “The C Programming Language”, Second Edition, Prentice-Hall of India, New Delhi.

