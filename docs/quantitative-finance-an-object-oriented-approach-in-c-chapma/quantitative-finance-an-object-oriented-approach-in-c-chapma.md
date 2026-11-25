# 量化金融：C++ 面向对象方法（Chapman and Hall/CRC 金融数学系列）





本页故意留空

# 献给 Jesus

本页故意留空






# 前言

自 Black 和 Scholes (1973) 的奠基性文章发表以来的四十年里，定量方法已成为金融风险评估、定价和对冲中不可或缺的工具。这一点在定价衍生金融工具所使用的技术中表现得最为明显，但也渗透到金融的所有领域。事实上，期权定价范式本身正越来越多地应用于超越传统看涨期权和看跌期权的场景。除了包含多种风险来源的更复杂衍生品和结构化金融产品之外，期权定价技术还被应用于从信用风险评估到实物（例如厂房）投资替代方案估值等各种场景。

随着定量金融变得更加复杂，它也变得更加计算密集。为了使大多数技术在实践中有用，需要高效的计算机实现。模型，尤其是那些包含多种风险来源的模型，也变得更加复杂。尽管如此，它们在底层方法和方法上往往表现出惊人的模块化和共性。理想情况下，人们希望在实现模型时利用这一点。

C++ 是定量金融中的事实行业标准，很可能正是出于这两个原因。特别是对于主要金融机构内部实现的模型，计算密集型算法通常使用 C++ 编码，并链接到充当前端的电子表格软件包。C++ 的面向对象和泛型编程特性，当正确使用时，允许在不同模型之间高度重用代码，并且在定义良好的接口下封装算法和数据的可能性使已实现模型的维护容易得多。

面向对象编程（OOP）是一个带有多重含义的概念，关于其优缺点已有大量论述，并伴随着学术界努力界定其与其他编程范式（如泛型编程）之间的边界。本书并非意识形态宣言。如果这里的方法中有任何教条，那可能是追求“一次实现”，即软件中的任何特定功能在代码中只应在一个位置实现——其他一切都采取务实的方式，遵循“各显神通”的格言。虽然本书展示的代码中当然有许多传统的“对象”，例如第 2 章中的 C++ 抽象基类 `TermStructure`，C++ 模板（一种更多属于泛型编程而非 OOP 的语言元素）也被广泛使用，尤其是在更纯粹的面向对象解决方案会带来性能损失的地方。因此，本书是关于实用解决方案的实践方法，其中许多解决方案以随书提供的 C++ 代码形式提供。如果有一份影响代码开发的宣言，那就是 Gamma、Helm、Johnson 和 Vlissides (1995) 的著作，书名为“设计模式：可复用面向对象软件的基础”，其实践中的设计模式往往以模板形式实现。

本书的目的是从 C++ 实现的角度，为定量金融的关键方法和模型提供基础。因此，它可以以两种方式阅读。

一方面，它是一本教材，以务实的方式介绍计算金融，侧重于实际实现。除了包含完整功能的 C++ 代码（包括附加 C++ 源文件和更多示例）之外，本书的配套网站²还为每一章提供了一套实践练习，涵盖不同难度和问题复杂度。虽然代码旨在传达概念，而非作为成品软件，但它确实可以编译、运行，并处理完整的问题，而非“玩具”问题。

基于 C++ 类和模板的方法突出了各种方法和模型共同的基本原则，实际的算法实现引导学生获得更深入的理解。通过从纯粹的理论处理转向使用事实行业标准编程语言对模型进行实际实现，学生也大大提升了在该领域的职业机会。

另一方面，本书也可以作为希望在交易或研究环境中实现模型的人的参考。在此功能下，它为风险管理和期权定价中一些最常见的方法提供了配方和大量代码构建块。

本书分为八章。第 1 章介绍 C++ 编程语言所需的要素。目标是尽可能使本书自包含，尽管没有 C++ 基础的读者也可能希望查阅关于此主题的众多优秀教材之一。

第 2 章提供了一些基本构建块，这些构建块将用于后续章节中金融模型的实现。更通用的（即非金融）构建块在很大程度上源自优秀的开源项目，具体来说是 Boost 库，以及用于数值数组的 Blitz++。数值积分、优化和根搜索也按后续章节所需的程度进行了讨论（和实现）。本章余下部分涉及利率期限结构的表示和操作。此时讨论了期限结构拟合、插值和基本固定收益工具定价。

期权定价的几乎所有基本结果都可以在树格模型中得到说明，它们本身也是有效的数值方法。这是第 3 章的主题。在统一框架下考虑了两大类树格模型：单一基础资产的二叉树模型和利率期限结构模型。

转向连续时间框架，第 4 章介绍了 Black/Scholes 模型，该模型在广泛的应用中仍然是主导范式。关键假设是基础资产表现出确定性比例波动性。每当该假设成立时，通常会得出 Black/Scholes 类型的衍生品定价公式。这些定价公式特定于每个期权收益，但具有强烈的共性，可以利用这些共性在单个（“精髓”）公式中定价大量收益类别。从确定性比例波动性的特定函数形式中抽象是一个重要的面向对象特性。

如第 4 章所示，衍生金融工具的无套利价格可以表示为偏微分方程的解。在无法解析求解的情况下，有限差分方案提供了一组替代数值方法。第 5 章在统一接口下介绍了这些方法中的一部分。

第 6 章注意到，许多期权合约现在在市场上活跃交易，因此已成为信息的载体，模型需要对此进行校准。在极端情况下，给定一系列行权价的（市场报价）期权价格，可以提取基础资产未来价格的隐含风险中性分布。在实践中，此类隐含分布的构建与隐含波动率的无套利插值相关。隐含波动率随期权的实值程度而变化这一事实使 Black/Scholes 的确定性比例波动性假设失效，因此将随机波动性视为一种替代方案。

第 7 章介绍了蒙特卡洛模拟方法。在许多情况下，MC 模拟是最容易实现的数值方法，对于高维问题，它通常是最有效的。这种效率可以通过各种方差缩减技术显著提高。我们还将考虑通过模拟进行估值不直接的情况，即具有提前行权可能性的期权。本章最后讨论了准随机方法作为伪随机蒙特卡洛的替代方案。

作为压轴，第 8 章涵盖了可处理的多因子连续时间利率期限结构模型的实现，即 Heath、Jarrow 和 Morton (1992) 的高斯/马尔可夫情况。它大量借鉴了前几章介绍的构建块，例如第 2 章中的利率期限结构、第 4 章的确定性比例波动性解析解以及第 7 章的蒙特卡洛模拟引擎。

1 这通常意味着在开发过程中软件的部分内容不得不重写多次。





在附录中，读者将找到有用的补充信息。附录 A 展示了如何使用 Microsoft Excel 作为 C++ 实现模型的前端，使实现者免于编程图形用户界面的繁琐任务。使用免费可用的软件工具从适当注释的 C++ 源代码生成 HTML 文档在附录 B 中有所说明。

量化金融已成为一个非常广泛的领域，本书涵盖的模型和方法仅是一个入门子集。除此之外，还有关键的模型和方法，无疑也具有非常高的实用重要性。仅举几例，这包括更复杂的有限差分方法、局部波动模型、早期行权溢价的上界蒙特卡洛估计器以及 LIBOR 市场模型。尽管如此，如第 8 章所展示的，本书采用的基于 C++ 类和模板的方法允许重用在更简单上下文中引入的内容，以解决更复杂上下文中的类似问题。

# 免责声明

本书及配套网站中的软件按“原样”提供，任何明示或暗示的担保，包括但不限于对适销性和特定用途适用性的暗示担保，均被否认。在任何情况下，本书作者均不承担任何直接、间接、偶发、特殊、惩罚性或后果性损害赔偿责任（包括但不限于替代商品或服务的采购；使用、数据或利润的损失；或业务中断）；无论出于何种原因，无论基于何种责任理论，无论是合同、严格责任还是侵权（包括疏忽或其他），均不例外，即使已被告知可能发生此类损害。

# 致谢

首先，我要感谢 CRC Press/Taylor & Francis Group 的 Sunil Nair 及其团队鼓励我着手这个项目，结果这被证明是一段比我天真预期的要长得多的旅程。多年来，许多同事和学生不吝赐教，对手稿的早期版本提供了建设性的反馈。特别是，我谨感谢 Kristoffer Glover、Mark Capogreco、Boda Kang、Henry Leung、Niko Kunkelas 和 Karl Gellert 的有益意见。最后，也是最重要的是，我感谢我的妻子 Jesu，没有她坚定不移的支持和理解，本书永远不会面世。

Erik Schlögl，悉尼，2013 年 7 月

本页故意留空

# C++ 编程语言简要回顾

本章的目的是向读者介绍本书中使用的 C++ 编程语言的要素。为了尽可能使本书自包含，简要讨论了语言的关键特性。然而，没有 C++ 基础的读者可能希望通过查阅众多优秀教材之一（如 Shtern (2000)，或由 C++ 发明者 Bjarne Stroustrup 撰写的 C++ 书籍）¹ 来补充本章。已经熟悉 C++ 的读者可以安全地跳过本章。本章及后续章节中讨论的所有 C++ 源代码均可从此书的网站下载，网址为 http://www.schlogl.com/QF。

## 1.1 入门

介绍一种编程语言的标准方法是展示一个“Hello World”程序，然后可以对其进行修改以尝试语言的各种元素。请参阅清单 1.1。在屏幕上显示“Hello World！”消息的 C++ 语句是

```
cout << "Hello World!" << endl;
```

这是通过将“Hello World！”推送到标准输出流 cout，后跟换行标记 endl 来完成的。C++ 程序语句以分号结束。

我们的 C++ 程序主体包含在函数

```
int main (int argc, char *argv[])
```

基本上，这是程序调用时操作系统调用的函数。

注释可以以两种方式包含在源代码中：双正斜杠（//）右侧的任何内容都会被编译器忽略，源文件中由 /* 和 */ 分隔的部分（即多行注释）也会被忽略。²

¹ 参见例如 Stroustrup (1997)。

² 列表顶部的多行注释特定格式允许使用 Doxygen，这是一种用于从 C++ 源代码自动生成程序文档的工具。该工具在附录 B 中讨论。

```cpp
/* * file Hello.cpp
\brief "Hello world!" program.
* */
#include <cstdlib>
#include <iostream>
using namespace std;
int main(int argc, char *argv[])
{
    // Display "Hello World!" message
    cout << "Hello World!" << endl;
    return EXIT_SUCCESS;
}
```

### 清单 1.1：“Hello World！”程序

允许我们在语句 (1.1) 中将“Hello World！”写入标准输出流的功能在 C++ 标准库中定义和实现。要使用此功能，我们必须包含头文件 iostream。预处理器指令 #include <iostream> 实际上会导致编译器读取文件 iostream 的内容，仿佛它被插入到源代码的此位置。所需的所有定义（cout、endl 和流运算符 <<）都位于此头文件中。在特定 C++ 源代码文件中使用的任何功能必须要么在该文件中定义，要么通过头文件包含其定义。标准库的不同部分需要使用不同的头文件，而制作自定义 C++ 库（如我们将在本书过程中进行的）需要创建声明功能的 C++ 头文件以及实现功能的 C++ 源代码文件。

请注意，我们在此实现的程序在 Microsoft Windows 术语中被称为控制台应用程序，即没有图形用户界面 (GUI) 的程序，它从命令窗口调用并将其输出写入同一窗口。我们将使用此类控制台应用程序作为 C++ 库的测试平台。对于用户友好的应用程序，Microsoft Excel 将充当库代码的前端。C++ 与 Excel 之间的接口在附录 A 中讨论。

C++ 应用程序通常使用集成开发环境 (IDE) 编写。在网站上，读者将找到项目文件

³ 事实上，cout 和 endl 是在标准库的 std 命名空间中定义的。语句 using namespace std; 使该命名空间中定义的变量和函数在当前上下文中易于访问。参见第 1.6 节。

```cpp
/*\file Declare.cpp
\brief Example program for variable declarations.
   Copyright 2005 by Erik Schlögl
*/

#include <cstdlib>
#include <iostream>

using namespace std;

int main(int argc, char *argv[])
{
   int i = -3;
   cout << "An integer: " << i << endl;
   double x = 3.5;
   cout << "A double precision floating point number: ";
   cout << x << endl;
   bool b = true;
   cout << "A Boolean value: " << b << endl;
   char c = '$';
   cout << "A character: " << c << endl;

   return EXIT_SUCCESS;
}
```

### 清单 1.2：变量声明示例

这些文件是编译和链接本书中讨论的 C++ 程序所必需的，适用于 Eclipse CDT 和 Microsoft Visual Studio IDE。

## 1.2 C++ 中的过程式编程

虽然 C++ 是一种完全支持面向对象编程的语言（我们将在后续章节中广泛使用此特性），但算法仍需要使用迭代、条件语句等来实现。语言的这些基本特性将在本节中介绍。

### 1.2.1 内置数据类型以及变量的定义和声明

在 C++ 中，变量的定义将名称与类型关联，并在机器内存中为变量分配空间。相比之下，声明仅将名称与类型关联；假设变量所需的空间已在其他地方分配。每个变量必须定义恰好一次，而其声明可以（需要）重复。在大多数情况下，声明





## 4 C++ 编程语言简述

and definition are identical, and we will use the two roughly synonymously in the sequel.<sup>4</sup>

The following fundamental data types are available in C++:

- Integers, declared as `int`.
- Floating point numbers, declared as `float` or `double` (these days, most programs use `double`).
- Booleans (variables which can hold the value `true` or `false`), declared as `bool`.
- Characters, declared as `char`.

Integers can also be declared using the additional modifiers `unsigned` (for non-negative integer variables) and `long` or `short`. Variables declared as `long` or `short` may represent a greater or smaller range of possible integers, but the actual implementation is machine and/or compiler dependent (See Stroustrup (1997)).

Within a given scope, all variables used in a C++ program must be declared exactly once. Variables may be declared anywhere within a program, but the scope of a declaration is limited by the brackets `{ }`. The outermost scope is given by a source file itself — variables declared outside any `{ }` block are called `global`. Variables are assigned values using the operator `=`. Listing 1.2 gives examples of variable declarations.

C++ also allows the declaration of pointers and references to variables. A pointer is the machine memory address holding a variable of a particular type, and a `reference` refers to contents of a particular block of machine memory. The statement

```cpp
double& x;
```

declares `x` to be a reference to a variable of type `double`. Thus the following statements

```cpp
double y = 0.0;
double& x = y;
x = 1.0;
cout << y << endl;
```

will print 1, whereas omitting the ampersand `&` in the declaration of `x` would result in 0 being displayed.

The statement

```cpp
double* p;
```

declares `p` to be a pointer variable to hold the address of a `double`. The ampersand operator can be used to determine the pointer to an existing variable. Conversely, a pointer is `de-referenced` (i.e. the contents of the memory to which it points is accessed) using the operator *. Thus

```cpp
double y = 0.0;
double* x = &y;
*x = 1.0;
cout << y << endl;
```

will again print 1.

Arrays of any data type can be created using square brackets. Thus

```cpp
int integer_array[5];
```

creates an array of five integers. Array elements can be accessed using the operator [ ], e.g.

```cpp
integer_array[2] = 213;
```

Note that the base index of such arrays is zero, i.e. the first element of the above array is accessed by integer_array[0]. The variable integer_array itself is a pointer to the first element in the array, thus

```cpp
int integer_array[5];
int* p = integer_array;
p[0] = 105;
cout << integer_array[0] << endl;
```

will display 105. Note also that the size of the array must be a constant known at compile time. Arrays, the size of which is only known at run time, must be dynamically allocated using the new operator (see Section 1.2.5). However, the object-oriented features of C++ allow such dynamic memory allocation to be encapsulated in utility classes, e.g. for vectors and matrices, obviating the need to worry about these issues when writing higher level programs.

Constants can be declared using the qualifier const, e.g.

```cpp
const int one = 1;
```

They must be initialised (assigned a value) at the time of declaration and cannot be modified. Additionally, sets of constant integer values can be defined as so-called enumerations using enum, e.g.

```cpp
enum currency {USD, EUR, JPY, AUD};
```

defines a new type currency, which may take the values USD, EUR, JPY or AUD (defined by default to be represented as integers 0, 1, 2, 3). We can then declare a variable domestic to be of type currency and initialise it to the value USD with the statement

```cpp
currency domestic = USD;
```

| Operator | Description | Usage |
| :--- | :--- | :--- |
| + | addition | expr + expr |
| + | unary plus | + expr |
| - | subtraction | expr - expr |
| - | unary minus | - expr |
| * | multiplication | expr * expr |
| / | division | expr / expr |
| % | modulo division (remainder) | expr % expr |

Table 1.1 Arithmetic operators in C++

### 1.2.2 Statements, expressions and operators

Each operation in a program is expressed by a statement. A statement may be a declaration, as in the previous section, a function call (see Section 1.2.4), or, in the most common case, an assignment of the form

```cpp
lvalue = expression;
```

An lvalue is a variable that can be assigned a value (i.e. not a constant), while expressions can be formed using the various C++ operators, e.g.

```cpp
x + y
```

is an expression.

C++ provides a variety of operators to produce the expressions, which make up the program statements. The assignment operator =, the "address of" operator &, the de-referencing operator * and the subscripting operator [ ] were already introduced in the previous section. The purpose of this section is to review the commonly used operators on built-in data types. Note that it is important to distinguish between unary operators (those that take one argument) and binary operators (those that take two, one on each side). For example, the unary operator * (de-referencing) has a quite different meaning than the binary operator * (multiplication).

Table 1.1 summarises the arithmetic operators available in C++.7 We can override operator precedence using parentheses, i.e.

```cpp
a + b*c
```

means

```cpp
a + (b*c)
```

7 Note that C++ does not provide an exponentiation operator. The operator ^ commonly used for this purpose is defined as bitwise exclusive OR in C++. Bit-level operators are not needed for our purposes, and thus not discussed here.

| Operator | Description | Usage |
| :--- | :--- | :--- |
| += | add and assign | lvalue += expr |
| -= | subtract and assign | lvalue -= expr |
| *= | multiply and assign | lvalue *= expr |
| /= | divide and assign | lvalue /= expr |
| %= | modulo division and assign | lvalue %= expr |

Table 1.2 Arithmetic assignment operators in C++

(no parentheses required). Thus parentheses are needed for

```cpp
(a + b)*c
```

The arithmetic operator symbols can also be combined with assignment operator symbol = to form operators such as

```cpp
x += 2; (add and assign)
```

This is equivalent to

```cpp
x = x + 2;
```

See Table 1.2 for a list of operators of this type. Furthermore, there are special unary operators to increment or decrement a value by 1. The statements

```cpp
x = x + 1;
x += 1; (add and assign)
x++; (post-increment)
++x; (pre-increment)
```

all have the same effect on x, and similarly

```cpp
y = y - 1;
y -= 1; (subtract and assign)
y--; (post-decrement)
--y; (pre-decrement)
```

all have the same effect on y.

Expressions typically result in a value, while assignments result in a reference. Thus

```cpp
a = b = 2;
```

which is interpreted as

```cpp
a = (b = 2); (1.2)
```

first assigns the value 2 to b. (b = 2) results in a reference to b, thus in this

| Operator | Description |
| :--- | :--- |
| == | equal |
| != | not equal |
| < | less than |
| <= | less than or equal |
| > | greater than |
| >= | greater than or equal |

Table 1.3 Comparison operators in C++

example the value of both a and b will be 2. This is what distinguishes the post-increment x++ from the pre-increment ++x, i.e.

```cpp
x = 3;
y = ++x;
```

will set both x and y to 4.

The comparison operators available in C++ are summarised in Table 1.3. These operators return Boolean values, i.e. true or false. Note the difference between the assignment operator = and the equality comparison operator ==, i.e.

```cpp
(x = 2)
```

will set x to the value 2 and the expression returns a reference to x (as in the example 1.2, above), which evaluates to true as x has value 2 and any non-zero value converts to a Boolean value of true. On the other hand,

```cpp
(x == 2)
```

does not modify x and returns true only if x has the value 2. The operators required to form Boolean expressions are summarised in Table 1.4. Using Boolean expressions, we can also create conditional expressions of the form

```cpp
expr1 ? expr2 : expr3
```

which returns the value of the expression expr2 if expr1 evaluates to true; otherwise it returns the value of expr3. Thus

```cpp
mx = (x>y) ? x : y;
```

will set mx to the greater of x and y.

### 1.2.3 Control flow

Control flow statements, i.e. conditional execution and loops, are the key elements of a programming language, which allow us to express algorithms as computer code. Simple conditional execution is controlled using if/else blocks, i.e.



| 运算符 | 描述 |
|---|---|
| && | 逻辑 "与" |
| \|\| | 逻辑包含 "或" |
| ! | 逻辑 "非" |

## 表 1.4 C++ 中的逻辑运算符

```
switch (c) {
 case 1: cout << "Sunday" << endl;
 break;
 case 2: cout << "Monday" << endl;
 break;
 case 3: cout << "Tuesday" << endl;
 break;
 case 4: cout << "Wednesday" << endl;
 break;
 case 5: cout << "Thursday" << endl;
 break;
 case 6: cout << "Friday" << endl;
 break;
 case 7: cout << "Saturday" << endl;
 break;
 default: cout << "Invalid input" << endl;
 break;
 }
```

## 清单 1.3：switch 语句的示例用法

```
if (x>y) {
 cout << x << endl;
 }
else {
 cout << y << endl;
 }
```

将打印 x 和 y 中较大的值。由花括号 { } 分隔的每个块可以包含任意数量的语句，包括嵌套的 if/else 语句（或其他控制流语句）。else 块可以省略。如果 if 或 else 后面只跟一条语句，则可以省略括号，即

带有多个分支的条件执行可以使用 switch 语句实现，如清单 1.3 所示。执行会跳转到与 switch 语句条件变量的值匹配的 case。如果未找到匹配项，执行会跳转到 default 标签。请注意，如果移除每个 case 末尾的 break; 语句，执行将简单地继续，直到遇到 break; 或 switch 语句结束。因此，如果清单 1.3 中 c 为 5，程序将打印“Thursday”；但是，如果移除了 break; 语句，它将打印

- 星期四
- 星期五
- 星期六
- 无效输入

循环可以使用 for、while 或 do/while 实现。for 循环的语法是

```
for (initialisation; continuation condition; step expression)
{
    program statement;
    ...
}
```

初始化表达式在进入循环之前执行。循环体（由括号 { } 分隔）中的程序语句会重复执行，只要继续条件的求值结果为 true。步进表达式在每次循环迭代结束时求值。因此

```
for (i=1; i<=10; i++) cout << i << endl;   (1.3)
```

打印 1 到 10 的所有整数。请注意，如果循环体只包含一条语句，则不需要括号 { }。可以省略初始化、继续条件和/或步进表达式，break 语句是终止循环的另一种方式。因此

```
i = 1; // replaces initialisation
for (;;) {
    cout << i << endl;
    i = i + 1; // replaces step expression
    if (i>10) break; // replaces continuation condition
}
```

与 (1.3) 达到相同的结果，尽管方式不那么优雅。

while 循环的语法是

```
while (continuation condition) {
    program statement;
    ...
}
```

其中，只要继续条件的求值结果为 true，循环体中的程序语句就会重复执行。使用 while 循环的 (1.3) 等效语句为

```
i = 1;
while (i<=10) cout << i++ << endl;
```

或者，可以使用 do/while 在循环结束时求值继续条件，即

```
do {
    program statement;
    ...
} while (continuation condition)
```

实现 (1.3) 的等效功能，

```
int i = 1;
do {
    cout << i++ << endl; } while (i<10);
```

while 循环与 do/while 循环的区别在于，do/while 循环的循环体至少执行一次，因为继续条件在循环结束时求值；而 while 循环的循环体如果在开始时继续条件求值为 false，则根本不会执行。

### 1.2.4 函数

函数允许我们通过将（通常反复需要的）任务的实现封装在具有明确接口的子程序中，来构建我们的程序。在此，区分函数声明与定义（实现）非常重要。函数必须在使用前声明。在特定源文件中使用但未定义的函数的声明，通常通过 #include 相应的头文件导入到该源文件中。例如，语句

```
double my_function(double x, int i);
```

声明 my_function() 接受两个参数，第一个参数类型为 double，第二个参数类型为 int。位于函数名前的类型关键字 double 声明函数的返回值类型为 double。如果函数不返回任何值，则在声明中使用关键字 void 位于函数名前表示此意。

函数在声明之后的一个程序语句块（由花括号 { } 分隔）中定义（即实现），例如

```
int sum (int a, int b)
{
    return a + b;
}
```

语句 return expr; 导致函数退出并返回表达式 expr 的值。请注意，return 可以在函数内的任何位置使用，例如

```
int max(int a, int b)
{
    if (a>b) return a;
    else return b;
}
```

如上声明，函数 my_function()、sum() 和 max() 都是按值传递参数。网站上的程序 funccall.cpp 展示了三种传递函数参数的替代方式：按值传递、按引用传递和按指针传递。按值传递参数的效果是创建一个带有该值的新变量。该变量仅存在于被调用函数内部，对其值的任何修改都不会对函数作用域之外产生任何影响。相比之下，按引用传递的参数是对现有变量的句柄；因此，在被调用函数内部对变量所做的任何修改在函数退出后都会保留。同样，如果按指针传递参数，则对指针所指向变量的值的任何修改也会保留。

函数返回类型也可以声明为引用或指针。结合语言的一些面向对象特性时，这特别有用，因此我们将此类示例推迟到 1.3.1 节。由于函数体代表一个由 { } 分隔的作用域，在函数内部声明的任何变量都是该函数的局部变量，并且仅在函数执行期间存在。可以使用关键字 static 在变量声明中使此类局部变量的值在函数调用之间保持。网站上的程序 Static.cpp 给出了此示例。

### 1.2.5 动态内存分配

如前所述，下标运算符 [ ] 允许我们声明如下数组

```
double my_array[4];
```

但是，只有在数组大小是编译时已知的常量时，此类声明才有效。要创建仅在运行时才知道大小的可变大小数组，必须使用 new 运算符动态分配内存。以下代码创建一个包含 n 个双精度浮点数的数组（其中 n 是整数）：

```
double* my_array = new double[n];
```

然后可以像使用 (1.4) 声明的那样使用 my_array，例如（前提是 n > 3）

```
my_array[3] = 3.14;
```

或者，等价地，作为指针，

```
*(my_array + 3) = 3.14;
```

使用 new 运算符分配的内存在不再需要时必须释放——否则我们的程序会出现所谓的内存泄漏，使用越来越多的计算机内存直到无内存可用。释放运算符是 delete，即要释放上面分配的内存，

```
delete[] my_array;
```

附加到 `delete` 的方括号表示要释放一个数组。

也可以为非数组类型分配内存，例如

```
double* px = new double;
```

为一个 `double` 类型的变量分配内存。这对于内置基本类型不太有用，但常用于实例化类（见下文 1.3.1 节）。以这种方式分配的内存相应地通过以下方式释放

```
delete px;
```

**重要警告：** 内存管理错误是 C++ 程序崩溃（或看似无法解释的程序行为）的最常见原因之一。这包括

- 向数组写入超出其分配长度的值，例如

```
double* my_array = new double[4];
my_array[4] = 1.0;
```

- 向未成功分配的数组写入值或对其执行 `delete`。特别是在分配大数组时，应始终检查 `new` 运算符返回的指针。不成功的内存分配请求返回一个 `NULL`（值为零）指针。例如，以下是一种安全的处理方式：

```
double* my_array;
if (NULL != (my_array = new double [n])) {
... // perform some operations using my_array
delete[] my_array; }
```

内存管理曾给一代 C 程序员带来头痛，C 是 C++ 的非面向对象前身。幸运的是，C++ 的面向对象特性允许我们将其封装在程序员定义的类型中，从而在编写高级程序时无需过多担心内存管理。

## 1.3 C++ 的面向对象特性

C++ 语言支持面向对象编程的关键概念，包括

- 聚合与封装

- 运算符重载

- 继承与多态

这些概念将在下文中逐一讨论。此外，还将介绍使用模板创建元类型以及使用异常处理错误。这



将通过为矩阵创建用户定义类型来说明各种语言特性。一方面，矩阵是一个相对简单且基本的对象，从而便于阐述；但另一方面，它并未包含在C++标准模板库。9

### 1.3.1 类

类是一种用户定义类型。因此，定义

```
class Matrix {
/* ... */
};
```

我们可以声明Matrix类型的变量，例如

```
Matrix neo;
```

除了创建用户定义类型之外，类还允许我们将数据与对该数据的操作关联起来，即一个类具有数据成员和成员函数。通常，数据成员用于表示所涉及的对象。矩阵是一个数字数组，由行数和列数来表征。因此，我们可以将Matrix类的数据成员指定为

```
class Matrix {
/* ... */
int r; //< number of rows
int c; //< number of columns
double* d; //< array of doubles for the matrix contents
/* ... */ };
```

为了使该类有用，我们必须以成员函数的形式添加一些功能。首先，我们必须确保每当创建Matrix类型的变量时，其内部表示都有定义。这是通过一种称为构造函数的特殊成员函数来完成的。构造函数是名称与类名相同的成员函数，例如

```
class Matrix {
/* ... */
Matrix(int nrows, int ncols, double ini = 0.0);
};
```

我们定义此函数以初始化一个具有nrows行和ncols列的矩阵，并将矩阵中的所有条目设置为值ini：

9 由于没有普遍接受的数值数组类型标准定义，因此存在多种不同的实现，包括可自由获得的实现，如newmat（参见http://www.robertnz.net/）、模板数值工具包（参见http://math.nist.gov/tnt/）或书籍《C++ is for Numerical Methods》（参见http://www.damtp.cam.ac.uk/user/na/Examples/cxx-index.html）。后续章节将使用基于模板的Blitz++实现（参见http://www.oonumerics.org/blitz/），该内容将在2.3节中讨论。

```
Matrix::Matrix(int nrows, int ncols, double ini)
{
  int i;
  r = nrows;
  c = ncols;
  d = new double [nrows*ncols];
  double* p = d;
  for (i = 0; i < nrows*ncols; i++) *p++ = ini;
}
```

因此，构造函数负责为nrows乘以ncols的双精度浮点数矩阵分配足够的内存。请注意，在构造函数的声明(1.7)中，我们为构造函数的第三个参数定义了默认值。如果构造函数仅用两个参数调用，则ini将被设置为0.0（这或许是最常见的情况，即将矩阵的所有元素初始化为零）。在使用此类的代码中，我们现在可以简单地通过

```
Matrix mat(n,m);
```

来创建一个n×m矩阵，而无需显式执行任何内存分配。创建由类给定类型的变量也称为实例化该类。mat是一个Matrix的实例。

读者可能还记得，从1.2.5节可知，任何使用new运算符分配的内存，在不再需要时也必须通过调用delete运算符来释放。对于我们的Matrix类型，当变量不再存在时，分配的内存就不再需要，例如当声明该变量的函数退出时。当变量被销毁时，一种称为析构函数的特殊成员函数会被自动调用。析构函数是名称与类名相同但前面带有波浪号~的成员函数。它不接受任何参数。对于Matrix类，我们定义

```
Matrix::~Matrix()
{
  delete[] d;
}
```

现在我们可以使用Matrix类型的变量而无需担心内存管理问题。然而，为了有效地使用表示矩阵的类型，我们（至少）需要一个下标运算符。C++允许我们定义用户定义类型上运算符的行为（这称为运算符重载）。为此，我们选择定义函数调用运算符`()`，而不是下标运算符`[]`。这是因为矩阵索引由两个整数（行索引和列索引）组成，而下标运算符`[]`只接受一个参数，而运算符`()`可以定义为接受任意数量的逗号分隔参数。因此，对于Matrix类，定义下标运算如下

```
class Matrix {
/* ... */
inline double operator()(int i, int j) const;
inline double& operator()(int i, int j);
};
```

运算符`()`被重载了两次。第一个版本用于读取Matrix中第i行第j列的值，其实现如下

```
inline double Matrix::operator()(int i, int j) const
{
    return d[i*c + j];
}
```

而第二个版本返回矩阵元素的引用：

```
inline double& Matrix::operator()(int i, int j)
{
    return d[i*c + j];
}
```

虽然两个版本表面上相似，但关键区别在于(1.13)返回一个左值，即可以被赋值的内容（从而更改Matrix的内容），而(1.12)仅返回一个数字，保持Matrix内容不变。由于(1.12)不修改类的实例，该成员函数被声明为const。对于声明为const的类实例，只能调用const成员函数。10 重载运算符`()`的各种合法用法在清单1.4中有所说明。最后，请注意(1.12)和(1.13)被声明为inline。这意味着每当调用(1.12)或(1.13)时，编译器都不会创建函数调用；相反，运算符定义的函数体会在编译时插入到代码中。这会使生成的程序变大，但节省了函数调用所需的执行时间——这更高效，特别是对于预期经常被调用的短操作，尤其是在循环中。声明为inline的函数和运算符的定义（实现）必须在使用此类函数/运算符的代码被编译时可用。出于此原因，inline函数/运算符的定义通常位于相应的头文件中。传统的（即非成员）函数和运算符也可以重载。例如，我们可能希望为两个Matrix实例应用的运算符+定义为逐元素加法，如在11

```
Matrix operator+(const Matrix& A, const Matrix& B);
```

并且还可以将其定义为Matrix与double之间应用时的逐元素加法，如在

```cpp
/* \file MatrixIdx.cpp
\brief Example program demonstrating usage of overloaded
operator () for subscripting.
Copyright 2005 by Erik Schoenl
*/
#include <iostream>
#include "Matrix.h"
using namespace std;
int main(int argc, char *argv[])
{
 int i,j;
 Matrix A(3,2);
// assign values to matrix elements
 for (i=0;i<3;++i)
 for (j=0;j<2;++j) A(i,j) = 0.1*i+j;
// access matrix elements
 double sum = 0.0;
 for (i=0;i<3;++i)
 for (j=0;j<2;++j) sum += A(i,j);
 cout << "The sum of the matrix elements is ";
 cout << sum << endl;
return EXIT_SUCCESS;
}
```

## 清单 1.4: 用于矩阵下标的重载运算符()的用法

```
Matrix operator+(const Matrix& A, double x); (1.15)
```

只要每个版本可以通过其参数的类型来区分，函数和运算符就可以被重载多次。类成员函数/运算符还可以通过声明为const来区分，参见上述(1.12)和(1.13)。请注意，仅通过更改返回类型来重载函数/运算符是不合法的，例如

```
double my_func(int i);
double& my_func(int i); /* illegal, the compiler cannot distinguish this version of my_func() from the one above. */
```

既然构造函数负责创建类的适当内部表示，而成员函数和运算符允许我们在不引用其内部表示的情况下操作该类，那么我们就拥有了所谓的_封装_。例如，通过运算符`()`访问`Matrix`元素的`Matrix`类用户不需要知道（或



```cpp
class Matrix {
private:
    int r; // number of rows
    int c; // number of columns
    double d; // array of doubles for matrix contents
public:
    Matrix(int nrows, int ncols, double ini = 0.0);
    Matrix();
    inline double operator()(int i, int j) const;
    inline double& operator()(int i, int j);
    friend Matrix operator+(const Matrix &A, const Matrix &B);
    friend Matrix operator*(const Matrix &A, double x);
    /* ... */
};
```

清单 1.5: Matrix 类定义（节选）

care whether the contents of the Matrix is represented internally row by row (as in the present implementation) or column by column. In fact, one should be able to change the internal representation without impacting on the users' code, as long as the functionality supplied by the member functions/operators remains the same. The member functions/operators present the interface of the class to the user; this is all that should be accessible. This encapsulation improves the maintainability of the code by localising the impact of changes in implementation and providing a library of well-defined (and testable) building blocks. Encapsulation is enforced in C++ via the keywords private and public (cf. Listing 1.5). Only those function, operator and data members under the label public can be accessed outside the class. Function, operator and data members under the label private can only be accessed by member functions of the class itself. For the overloaded operator +, which for efficiency reasons needs to access the internal representation of Matrix directly, we must make an explicit exception. This operator, which is not a member, is declared to be a friend in the class Matrix. Functions and operators declared friend have the same access privileges as class members. Arguably, this is justifiable in the case of overloading an operator such as this, as defining arithmetic operations on a type can be seen as an integral part of the functionality of that type. However, friend should be used sparingly in order to maintain encapsulation as much as possible.

Given a set of arithmetic operators defined element-wise on instances of Matrix, we may wish to evaluate expressions like

Matrix C(A + B); (1.16)

or

C = A + B*C; (1.17)

12 We choose to define the operator * as element-wise multiplication, rather than matrix multiplication, which is defined separately.

```cpp
// Copy constructor.
Matrix::Matrix(const Matrix& mat)
{
  // Initialise data members.
  r = mat.r;
  c = mat.c;
  d = new double[r*c];
  // Copy data.
  int i;
  for (i = 0; i < r*c; i++) d[i] = mat.d[i];
}

// Assignment operator.
Matrix& Matrix::operator=(const Matrix& mat)
{
  // Make sure we're not assigning a matrix to itself.
  if (this == &mat) {
    // Check size and allocate new memory if necessary.
    if (r != mat.r || c != mat.c) {
      delete[] d;
      d = new double[mat.r * mat.c];
    }
    // Initialise data members.
    r = mat.r;
    c = mat.c;
    // Copy data.
    int i;
    for (i = 0; i < r*c; i++) d[i] = mat.d[i];
  }
  return *this;
}
```

清单 1.6: Matrix 复制构造函数和赋值运算符

where A and B are instances of Matrix of equal dimensions. The definition of the operators alone is insufficient for this to work. Additionally, a constructor needs to be defined, which takes an instance of a Matrix as an argument and creates a copy — the so-called _copy constructor_. Furthermore, since C already exists in (1.17), the assignment operator needs to be defined for the class Matrix. The corresponding declarations to be added to class Matrix are

```cpp
class Matrix {
  /* ... */
  public:
  Matrix(const Matrix& mat);
  Matrix& operator=(const Matrix& mat);
  /* ... */
};
```

The copy constructor is invoked whenever an object is passed by value (such as for example the return value of operator + in (1.16)) or when an object is explicitly constructed from an instance of the same class (as for example Matrix C in (1.16)).

The implementation of the copy constructor and Matrix assignment operator is given in Listing 1.6. Note that the assignment operator is defined to return a reference to a Matrix. Specifically, the return statement reads

return *this; (1.19)

this is a pointer to the current instance of the class, thus the expression (1.17) returns a reference to the instance C of the class Matrix. This is consistent with the behaviour of the assignment operator on built-in types as described in Section 1.2.1. The assignment operator also uses the pointer this to check for self-assignment (i.e. whether the objects on either side of the assignment operator = are identical), in which case no action needs to be taken.

Additional member functions may be added to broaden the available functionality of the class Matrix. For example, we may define a member function

Matrix transpose() const; (1.20)

to create a transpose of a matrix. Member functions are called using the operator . (dot). Thus

Matrix A(3, 2); (1.21)

will create a Matrix with 3 rows and 2 columns. Subsequently,

Matrix A_T = A.transpose(); (1.22)

will set A_T to the transpose of A. Member functions can also be accessed using the operator -> on pointers to classes, e.g.

Matrix* p = &A;
Matrix A_T = p->transpose(); (1.23)

### 1.3.2 Composition and inheritance

Classes are meant to represent conceptual units in the problem domain. Thus we may define classes to represent mathematical concepts such as matrices or probability distributions, or financial objects such as assets or a term structure of interest rates. Semantically, the most basic relationships between objects at different levels of abstraction can be expressed in terms of “has a” or “is a”. For example, a matrix has a certain number of rows and an option has an underlying asset, while the identity matrix is a matrix and a down-and-out call option is an option. In C++, “has a” relationships are typically represented by composition, i.e. if object X “has an” object Y, Y is a data member of X. In the Matrix implementation of the previous section, the number of rows was a data member of the class Matrix. Any defined type, including user-defined classes, can be used as data members of a class.

If a class contains user-defined types as data members, care must be taken to ensure that instances of the class are constructed properly. If a default constructor (a constructor which does not take any arguments) has been defined for each such data member, this is not an issue: The default constructor for the data members is invoked automatically when the enclosing class is constructed. However, consider the following

class my_class {
    Matrix A;
    Matrix B;
};
(1.24)

where the default constructor of the class Matrix is not well-defined. Then any constructor of my_class must explicitly call a Matrix constructor for A and B. This is done using the following syntax:

my_class::my_class()
    : A(4, 4), B(3, 2)
{
    /* ... */
}
(1.25)

This causes A to be initialised to a 4 by 4 Matrix and B to a 3 by 2 Matrix every time this constructor is used to instantiate my_class.

“is a” relationships are typically expressed in C++ via inheritance in a class hierarchy. A class can inherit from another class (called its base class) all members and member functions. A class may have multiple base classes from which it inherits, and more than one different class may be derived from any given base class. Derived classes may become base classes of other derived classes. The total of all inheritance relationships between a given set of classes make up the class hierarchy. Inheritance, in combination with polymorphism (to be discussed below) is the most important mechanism for creating a truly object-oriented library of classes, and thus will be used extensively throughout the book.

To begin with a simple example, consider a class to represent a square matrix. A square matrix is a matrix, and all the operations that were defined for the class Matrix are also valid for this special case, but additional operations not valid for a general matrix can also be defined. Defining a derived class SquareMatrix by

class SquareMatrix : public Matrix {
public:
    SquareMatrix(int nrows);
    double determinant() const;
};
(1.26)

provides a class which has all the functionality of a Matrix, and additionally allows the determinant to be calculated via the member function

SquareMatrix::determinant()
(1.27)

Thus the overloaded operator () used for accessing elements of the matrix is already defined, and if A and B are instances of SquareMatrix, the expression A + B will call the overloaded (non-member)




```
class Matrix {
protected:
    int r; //< number of rows
    int c; //< number of columns
    double d; //< array of doubles for matrix contents
public:
    Matrix(int nrows,int ncols,double ini = 0.0);
    Matrix();
    inline double operator()(int i,int j) const;
    inline double& operator()(int i,int j);
    friend Matrix operator+(const Matrix &A,const Matrix &B);
    friend Matrix operator*(const Matrix &A,double x);
    /* ... */
};
```

清单 1.7: 带有受保护数据成员的 Matrix 类定义

operator+(const Matrix &A, const Matrix &B) (1.28)

请注意，在此情况下 A + B 将返回一个 Matrix，而非 SquareMatrix，因此可能希望还重载 operator + 为

SquareMatrix operator+(const SquareMatrix &A, const SquareMatrix &B); (1.29)

SquareMatrix 与 Matrix 之间的继承关系使用以下语法定义：

class SquareMatrix : public Matrix { (1.30)

其中关键字 public 表示 Matrix 中声明为 public 的所有成员也将是 SquareMatrix 的 public 成员 14

鉴于 Listing 1.5 中 Matrix 类的定义方式，SquareMatrix 的成员函数无法访问 Matrix 的数据成员——它们是私有的。因此，SquareMatrix::determinant() 需要使用公共的 Matrix::operator()() 来访问矩阵元素。如果这不是我们想要的，即如果我们希望在不将这些成员设为公共的情况下授予派生类对某些成员的访问权限，则可以将其声明为 protected。因此，用清单 1.7 中给出的定义替换之前的 Matrix 定义，将允许 SquareMatrix::determinant() 访问 Matrix 的数据成员。然而，这未必是个好主意，因为这意味着对 Matrix 内部表示的任何更改都可能影响所有派生类。

最后，请注意，在 (1.26) 中，为 SquareMatrix 声明了一个构造函数，尽管该类定义本身没有数据成员。15 在这里，构造函数的唯一目的是使用以下语法调用基类的构造函数：

```
SquareMatrix::SquareMatrix(int nrows)
: Matrix(nrows, nrows) { }
```

### 1.3.3 多态性

假设现在我们想向库中添加一个表示对角矩阵的类。对角矩阵是方阵，因此一种可能性是从 SquareMatrix 派生一个 DiagonalMatrix 类。然而，鉴于当前的矩阵类定义，这样做既不高效，也不安全。之所以不高效，是因为 Matrix 为矩阵的所有元素分配内存，包括非对角元素，而在对角矩阵中这些元素已知为零。之所以不安全，是因为用户可以使用重载的 operator () 将 DiagonalMatrix 的非对角元素改为非零值。本质上，我们希望 DiagonalMatrix 从其父类继承接口（即公共成员函数的声明），同时能够重写此功能的实现。天真地，有人可能通过定义以下内容来实现这一点：

```
class DiagonalMatrix : public SquareMatrix {
public:
DiagonalMatrix(int nrows);
double& operator()(int i, int j);
double operator()(int i, int j) const;
};
```

将 operator()(int i, int j) 声明为 DiagonalMatrix 的成员，将允许我们以特定于 DiagonalMatrix 的方式实现此运算符——它将“隐藏”基类中定义的 Matrix::operator()。然而，请考虑以下程序语句：

```
DiagonalMatrix D(n);
Matrix& M = D;
M(1,2) = 1.3;
```

这是合法的 C++ 代码，因为 DiagonalMatrix “是一个” Matrix（即 Matrix 是 DiagonalMatrix 的基类）。然而，最后一条语句将调用 Matrix::operator()，而非 DiagonalMatrix::operator()，可能导致意外后果。可以通过将派生类可能重写的任何成员函数声明为 virtual 来避免此问题。如果 Matrix 的定义如下：

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_40_0.png)

```
class Matrix {
/* ... */
virtual double& operator()(int i, int j);
virtual double operator()(int i, int j) const;
/* ... */
};
```

并且在 (1.32) 中，(1.33) 中的最后一条语句将按预期调用 DiagonalMatrix::operator()()。这就是多态性：基类定义接口，即使我们通过基类引用派生类实例，也会调用派生类实例的正确成员函数。这样做的优点是，我们现在可以编写仅依赖于基类公共成员函数正确实现的代码——该代码将无需修改即可在所有从基类派生的类上工作。

尚待解决的问题是，如果 DiagonalMatrix 将其填充为大部分零值，则 Matrix 的内部表示相当浪费——即，人们可能希望派生类具有不同于其基类的内部表示。解决此问题的方法是将 Matrix 定义为抽象基类，如清单 1.8 所示。Matrix 的类定义列出了表示对任意矩阵进行操作的成员函数。这些函数在此抽象级别未实现，它们是纯虚函数，通过在成员函数/运算符声明中添加 = 0 来指示。带有纯虚函数的类是抽象类；它们不能被实例化——只有实现了基类中定义的所有纯虚函数的具体派生类才能被实例化。矩阵内部表示的实际实现被推迟到更具体的派生类。请考虑图 1.1 中的类层次结构。我们现在将 SquareMatrix 定义为

```
class Matrix {
public:
    virtual ~Matrix();
    virtual double operator()(int i, int j) const = 0;
    virtual double& operator()(int i, int j) = 0;
    virtual Matrix transpose() = 0;
    /* ... ... */
};
```

清单 1.8: 作为抽象基类的 Matrix

```
class SquareMatrix : public Matrix {
public:
    double determinant() const;
};
```

它仅提供一个额外的成员函数 `determinant()`，但不实现其父类中声明的纯虚函数；因此 `SquareMatrix` 也是一个抽象类。请注意，`determinant()` 不需要是虚函数，因为它可以通过运算符 `()` 访问矩阵元素来实现，该运算符将由具体派生类提供。16 `DenseMatrix` 是一个具体类，其实现基本与我们最初的 `Matrix` 实现相同。可以使用多重继承来创建具体类 `DenseSquareMatrix`，而 `DiagonalMatrix` 是一个具有不同内部表示的具体类。请注意，由于我们现在有不同的矩阵内部表示，其内存必须在构造函数中分配并在析构函数中释放，因此析构函数也必须声明为虚函数，以确保为派生类调用正确的析构函数。

## 1.4 模板

假设现在我们希望实现一组矩阵类，其中矩阵的内容是 `double` 以外的某种类型，例如 `complex` 类型，其中 `complex` 是一个用于表示复数的类。如果所有必需的运算符都已重载为能够正确处理 `complex` 类型的参数，那么如图 1.1 所示的复数矩阵类层次结构实现与 `double` 矩阵的实现相同，唯一的区别是所有声明中的类型 `complex` 替换了 `double`。然而，通过从我们的 `double` 矩阵实现复制粘贴来实现复数矩阵既耗时、不优雅又容易出错。幸运的是，C++ 提供了一种语言设施，即 `templates`，即接受一个或多个类型作为参数的元类和元函数。例如，将 `Matrix` 实现为模板而不是


template<class T> class Matrix {
public:
virtual ~Matrix();
virtual T operator()(int i,int j) const;
virtual T& operator()(int i,int j);
virtual Matrix<T> transpose();
// ... };
```

清单 1.9: 作为类模板的 Matrix

对于一个类，我们用清单 1.9 替换清单 1.8，其他类亦然。随后，double 和复数矩阵通过^17 实例化

```
DenseMatrix<double> D(n,m);
DenseMatrix<complex> C(n,m); (1.36)
```

使用模板确实意味着在组织源代码时必须小心。^18 一种可能性是将类模板的完整定义放在头文件中，并在使用模板时包含该头文件。这是许多标准模板库（STL）^19 实现以及本书中创建的类模板所采用的策略。

给定如清单 1.9 这样的模板定义，当需要 Matrix<double> 时，编译器会通过用 double 替换模板中每个出现的占位符 T 来生成 Matrix<double> 的代码。如果在程序中某处使用了 Matrix<complex>，则以同样的方式生成一组单独的 Matrix<complex> 代码。模板定义可以允许不止一个占位符，用逗号分隔，例如：

```
template <class T, class U>
class Example2 { /* ... */ }; (1.37)
```

C++ 允许对模板进行特化，以针对特定情况覆盖“主”模板中的定义。与从基类派生的类不同，模板特化没有必须与“主”模板具有相同接口的要求（尽管保持相同接口通常是良好的编程实践）。定义

```
template <>
class Matrix<int> {
/* ... */
}; (1.38)
```

当编译器为 Matrix<int> 生成代码时，这将取代清单 1.9。模板还可以通过仅指定特定成员函数进行部分特化，即，如果 void func() 是 DenseMatrix 模板的成员函数，可以定义仅适用于复数 DenseMatrix 的 func() 的特定实现，如下所示：

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_43_0.png)

图 1.2 标准库异常层次结构

```
template <>
void DenseMatrix<complex>::func() {
/* ... */
}
(1.39)
```

本书伴随代码中使用部分模板特化的一个示例是第 7 章中类模板 MCGatherer 的成员函数 max_stddev()。

## 1.5 异常

在编写类和函数库时，希望有一种机制使这些类和函数能以健壮的方式向客户端代码报告错误。例如，在我们的 Matrix 类中，我们可能希望实现范围检查，以便捕获

```
DenseMatrix D(4,5);
int i = 4;
D(i,i) = 1.0;
(1.40)
```

在运行时被捕获，而不是在分配的内存边界之外写入值并可能导致程序崩溃（或至少表现出意外行为）。同样，打开文件的函数如果找不到文件可能需要报告错误。异常为 C++ 中的函数向客户端代码报告错误提供了一种机制。

任何具体的 C++ 类都可以用作异常，尽管通常会显式创建异常类来表示错误。因此，对于示例 (1.40)，我们可能希望创建一个

```
class index_error {
/* ... */
};
```

函数可以通过“抛出”异常来报告错误，例如：

```
double& DenseMatrix::operator()(int i, int j)
{
if ((i>=rows)||(j>=cols)||((i<0)||(j<0)))
throw index_error();
else return d[i*cols+j];
}
```

客户端代码负责通过“捕获”异常来处理错误。在此情况下，(1.40) 变为

```
try {
DenseMatrix D(4,5);
int i=4;
D(i,i) = 1.00; }
catch (index_error& idx) {
cout << "Index error" << endl;
// ...some other statements to handle the error
}
```

如果在 try { } 块中直接或间接调用的任何函数抛出了 index_error，则将执行 catch { } 块中的代码。如果未抛出异常，则效果是 try 块中的语句仿佛没有外围 try 块一样执行，catch 块中的代码被忽略。

异常作为类，可以是类层次结构的一部分。标准库提供了这样一个层次结构（参见图 1.2）。通过适当构建 catch 语句，我们可以有选择地处理不同类型的异常。因此

```
try {
  // some statements
}
catch (domain_error& domerr) {
  // handle domain errors
}
catch (length_error& lenerr) {
  // handle length errors
}
catch (logic_error& logerr) {
  // handle all logic errors not caught previously
} (1.44)
catch (exception& except) {
  // handle all exceptions that have
  // the class exception as their base
  // and have not been caught previously
}
catch (...) {
  // catch (...) catches all exceptions
  // (regardless of their class)
  // not caught previously
}
```

catch 语句将捕获特定类的所有异常以及从此类派生的任何异常。因此，如果我们将

```
catch (logic_error& logerr)
```

作为 try 块后的第一个 catch 语句，则 domain_error 和 length_error 的单独 catch 块将永远不会被调用，即异常将由第一个匹配的 catch 语句捕获。但是，异常在被捕获后可以重新抛出，例如：

```
catch (logic_error& logerr) {
  // do some error handling
  throw;
} (1.46)
```

当存在多个嵌套 try 块层级时，这可能很有用，例如，一个函数在 try 块中被调用，而该函数本身也包含一个 try 块。

## 1.6 命名空间

在大型软件项目中，尤其是涉及多个开发人员或使用第三方库的项目，不可避免地存在名称冲突的危险——同一个类或函数名称在项目的不同部分被不同地定义（并且可能用于不同的目的）。可以尝试通过用某个希望唯一的标识符作为前缀来避免名称冲突，例如：

```
#include <iostream>

int main(int argc, char *argv[])
{
    std::cout << "Hello World!" << std::endl;
    std::cout << "It's a fine day!" << std::endl;
    return EXIT_SUCCESS;
}
```

清单 1.10: 访问命名空间 std 中的名称

ErikSchloglMatrix，而不是 Matrix，但这变得相当冗长和乏味。为了便于在唯一的公共标识符下对声明进行逻辑分组，C++ 提供了命名空间机制。例如，C++ 标准库提供的函数和类被分组在命名空间 std^20 中。我们可以通过将声明包含在命名空间块中来创建自己的命名空间，例如：

```
namespace mynamespace {
double func1(double x);
class Matrix {
/* ... */;
class string {
/* ... */;
}
```

确保我们的 string 类不会与标准库 string 冲突，我们的 Matrix 类不会与其他 Matrix 实现冲突。在给定命名空间之外，名称使用双冒号 :: 语法访问。例如：

```
std::string A;
mynamespace::string B;
```

声明 A 为标准库 string，而 B 是 mynamespace 中实现的 string。在特定命名空间的类或函数作用域内，所有未显式限定的名称默认都被假定来自该命名空间，即：

```
double mynamespace::func1(double x)
{
std::string A;
string B;
/* ... */;
}
```

将声明 A 和 B，如同在 (1.48) 中一样。

20 参见第 2 章第 2.1 节。请注意，某些编译器实现不完全符合标准，因此某些根据标准应位于命名空间 std 中的函数并不在其中。

```
#include <iostream>

int main(int argc, char *argv[])
{
    using std::cout;
    using std::endl;

    cout << "Hello World!" << endl;
    cout << "It's a fine day!" << endl;
    return EXIT_SUCCESS;
}
```

清单 1.11: 使用 using 声明创建本地同义词

如果某个命名空间中的名称被频繁使用，通过 using 声明创建本地同义词来缩短表示法可能很有用。清单 1.10 中的程序将一些输出写入标准输出流 std::cout，并用 std::endl 终止每个输出行。在清单 1.11 中，两个 using 声明在 main() 函数的作用域内为 cout 和 endl 创建了本地同义词，这可以说使程序编码不那么乏味。使用 using 指令可以实现类似效果，参见例如清单 1.1。这会将命名空间 std 中的所有名称导入当前上下文，在此例中是整个源文件。正如 Stroustrup (1997) 所指出的，using 指令主要设计用于在编译编写于命名空间出现之前的旧代码时应用；在所有其他情况下，最好通过应用 using 声明来明确哪些名称应具有本地同义词。

同样，using 指令可用于将整个命名空间导入另一个命名空间，using 声明可用于导入单个名称。^21 因此

```
namespace my_namespace {
    using namespace std;
    /* ... */ }
```

这意味着命名空间 std 中的所有名称也在命名空间 my_namespace 中，而

```
namespace my_namespace {
    using std::cout;
    /* ... */ }
```

仅导入名称 cout。
最后，请注意，命名空间（与类不同）是开放的，这意味着名称可以在多个命名空间声明中添加到一个命名空间中——这实际上正是标准库 #include 文件中命名空间 std 的情况。

21 Stroustrup (1997) 分别称此为命名空间组合和选择。





This page intentionally left blank

# 基本构建块

学习语言元素只是使用 C++ 在金融中实现定量模型的第一步。许多实现的基本构建块已经在经过良好测试的代码库中可用，正如俗话所说，无需“重复造轮子”。这使我们能够专注于更高层次的金融模型实现任务，在重新实现不会增加面向对象金融建模方法价值的地方，有选择地使用现有解决方案。虽然各种供应商确实生产了有用的商业 C++ 库，但我们将专注于那些免费可用的库，无论是作为 C++ 标准库的一部分，还是作为开源开发工作的成果。

在后续章节中，库模板、类和函数的使用将在需要时的上下文中介绍，即为了解决定量金融中的特定问题。然而，本章提供了一些基本构建块，从标准模板库中尤其相关的部分开始。接着简要介绍一些 Boost 库，这是一个开源项目，提供标准库中没有的非常有用的通用功能库。向量、矩阵和线性代数的基本运算对数学建模至关重要，因此接下来进行介绍。此外，利率期限结构所代表的货币时间价值是金融的基本概念之一。这个基本构建块在所有后续章节中都需要用于贴现未来现金流，其在这里的介绍也作为面向对象设计的第一个案例研究。期限结构拟合、插值和基本固定收益工具定价在此讨论。

## 2.1 标准模板库 (STL)

与它的前身 C 一样，C++ 的“词汇”相当精简，高级编程所需的大部分功能由标准库提供——字面意义上的标准，即库的内容受 ISO 标准约束。C++ 标准库包括 C 标准库，大部分额外的 C++ 特定功能以 C++ 模板的形式在标准模板库 (STL) 中提供。本节的目的是介绍标准库中在后续章节涵盖的代码中广泛使用的一些特性。

### 2.1.1 数学函数

许多标准数学函数在头文件 <cmath> 中声明。通常，这些函数被重载以接受 float、double 或 long double 参数，并分别返回 float、double 或 long double 结果。它们包括：sqrt()，返回其参数的平方根，参数必须非负；exp()，返回参数 x 的 e^x；log()，返回其参数的自然对数（底数 e）；abs()，返回其参数的绝对值；以及 pow()，它接受两个参数（例如 pow(x,y)）并返回 x^y。后一个函数进一步重载，以提供第二个参数为 int 的版本。在良好的库实现中，这些版本执行速度比非整数幂的版本快得多，因此在可能的情况下，应确保在调用 pow(x,y) 时将 y 声明为 int。

### 2.1.2 复数

表示复数的类模板在头文件 <complex> 中声明。为 complex<float>、complex<double> 和 complex<long double> 提供了模板特化。构造函数接受两个参数；第一个用于实部，第二个用于复数的虚部。对于现有的 complex 实例，这些部分可以分别通过成员函数 real() 和 imag() 访问。提供了赋值构造函数，并适当定义了所有算术运算符，包括 += 等算术赋值运算符，以及所有比较运算符。一组针对复数参数定义良好的数学函数也通过头文件 <complex> 提供，包括 sqrt()、exp()、log()、abs() 和 pow()。

### 2.1.3 字符串

其他编程语言（如 BASIC）中常见的一种聚合数据类型是字符串，本质上是字符数组。C++ 与 C 完全向后兼容，因此支持 C 风格字符串，例如

```
char cstring1[] = "Hello world!"; (2.1)
```

例如，可以使用以下方式将其写入 cout：

```
std::cout << cstring1 << std::endl; (2.2)
```

与 C 一样，标准库函数 atoi() 将整数的有效字符表示转换为 int，例如

```
char cstring2[] = "123";
int i = std::atoi(cstring2); (2.3)
```

`std::cout << i+1 << std::endl;` 将打印 124。同样，atof() 将字符串转换为浮点数。

在 C++ 中，标准模板库提供了在头文件 <string> 中定义的 string 类。STL 字符串可以从 C 风格字符串构造，例如

```
std::string my_string(cstring1);
or
std::string my_string("Hello world!");
```

string 类通过其成员函数提供便捷功能，例如 my_string.length() 将返回 my_string 中的字符数。+ 运算符被重载以实现连接，因此在

```
std::string str1("Very");
std::string str2(" ");
std::string str3("good");
std::string str4 = str1 + str2 + str3;
```

之后，str4 将包含 “Very good”。比较运算符 < 以适当方式重载，以允许对字符串进行排序（参见下文 2.1.5 节）。有关更多字符串功能，请参阅 STL 文档或 Lischner (2003)。

### 2.1.4 容器和迭代器

容器用于存储对象集合，迭代器用于访问容器的元素。C++ 标准库将许多容器实现为类模板，允许为任何类型（内置或用户定义）创建容器，只要该类型的对象可以自由复制和赋值，1 某些容器还规定了额外要求。本书中使用的标准容器是 list、map 和 vector。

每个容器都有一个默认构造函数，用于将容器初始化为空。还定义了一个复制构造函数，用原始容器中所有对象的副本初始化容器。对于更多容器，2 序列容器和关联容器之间存在区别。前者按对象添加到容器的顺序存储对象，而后者按升序维护其内容以加快搜索，顺序关系可以通过构造函数中的额外参数由用户指定。就我们的目的而言，默认构造函数和复制构造函数通常就足够了。

要访问容器中的元素，有五类迭代器：输入、输出、前向、双向和随机访问。本质上，迭代器是指针的抽象——事实上，随机访问迭代器表现得像 C++ 指针。它可以使用 * 运算符解引用，并使用 ++ 和 -- 运算符递增或递减（分别迭代到容器中的下一个或前一个元素）。它支持使用 [] 访问相对于随机访问迭代器当前位置的序列中的任何索引，并且迭代器可以向前或向后移动任意步数，方法是

- 1 请注意，即使对象本身不满足此要求，指向对象的指针也会满足此要求。
- 2 还有允许用户指定分配器的构造函数，以替换用于在容器中管理内存的 new 和 delete 运算符。然而，这超出了本讨论的范围。有关详细信息，请参见例如 Lischner (2003)。




添加或减去整数值。与指针一样，迭代器本质上是不安全的——无法保证它们指向有效容器中的有效元素。迭代器的使用者有责任确保不会超出容器的边界进行迭代，或解引用指向不再存在的容器的迭代器。

其余四类迭代器是随机访问迭代器的限制。双向迭代器仅支持解引用运算符 * 以及递增和递减运算符 ++ 和 --。正向迭代器进一步限制了这一点，不允许递减 --。输入迭代器和输出迭代器是正向迭代器，分别仅允许在一次遍历中从序列读取或写入序列。特定容器支持的迭代器属性取决于容器的类型。

list 模板定义在头文件 <list> 中。这种序列容器允许用户在任何位置快速插入或删除对象，但不支持随机访问。为了说明一些关键功能，请考虑下面的整数列表示例：3 首先声明一个整数列表，使用

```cpp
std::list<int> my_list;
```

此列表最初为空。列表成员函数 push_back() 将元素追加到列表末尾。如果 i 是 int，则可以通过以下方式用 1 到 10 的整数填充列表：

```cpp
for(i=1;i<=10;i++) my_list.push_back(i);
```

要访问列表中的元素，请声明一个列表迭代器，

```cpp
std::list<int>::iterator my_iter;
```

使用此迭代器，可以接着打印列表的元素，

```cpp
for(my_iter=my_list.begin();
my_iter!=my_list.end();my_iter++)
std::cout << *my_iter << ' ' << std::flush;
```

其中列表的成员函数 begin() 返回指向列表第一个元素的迭代器，而 end() 返回指向列表最后一项之后位置的迭代器。请注意，for 循环中的延续条件必须是

```cpp
my_iter!=my_list.end();
```

而不是

```cpp
my_iter < my_list.end();
```

因为列表迭代器对象不支持 < 比较。

成员函数 insert() 用于在列表中插入元素，即

```cpp
my_list.insert(my_iter,j);
```

将 j 插入到 my_iter 当前指向的元素之后。相反地，

3 有关完整功能的更详细文档，请参见例如 Lischner (2003)。包含此处讨论的代码的示例程序可以在本书网站的文件 ListExample.cpp 中找到。

```cpp
my_list.erase(my_iter); (2.14)
```

从列表中删除 `my_iter` 当前指向的元素。

`vector` 模板定义在头文件 `<vector>` 中。这种序列容器支持 `list` 支持的所有操作，并且还允许随机访问。4 因此可以通过以下方式创建一个包含 1 到 10 的整数的向量：

```cpp
std::vector<int> my_vector(10);
for(i=1;i<=10;i++) my_vector[i-1] = i; (2.15)
```

并通过以下方式打印向量中的所有元素：

```cpp
for(i=0;i<my_vector.size();i++)
    std::cout << my_vector[i] << ' ' << std::flush; (2.16)
```

其中成员函数 `size()` 返回向量中的元素数量。请注意，如 (2.15) 所示，在向量中使用随机访问运算符 `[]` 为元素赋值要求该位置已存在一个元素，这就是为什么向量被显式构造为大小为 10（而不是使用默认构造函数，否则会导致长度为零的向量）。此外，如果向量被调整大小，无论是通过显式调用成员函数 `resize()`，还是因为 `insert()` 操作隐式需要，整个向量的内容都将失效，因此通常应避免对向量进行 `resize()` 和 `insert()` 操作。

`map` 模板定义在头文件 `<map>` 中。这种关联容器存储 `keys` 和 `values` 的对，其中每个键被假设为唯一。映射中的元素可以通过使用运算符 `[]` 通过其键来访问。如果访问映射中不存在的键，则会创建带有该键的元素。因此可以通过以下方式创建一个空映射，例如键为字符串、值为双精度浮点数：

```cpp
std::map<std::string,double> my_map; (2.17)
```

并通过为唯一键赋值来填充映射中的元素，如清单 2.1 所示。

映射按升序组织其元素，默认情况下通过使用运算符 `<` 比较键来确定。5 因此，清单 2.1 末尾的 `for` 循环将按键的字母顺序遍历元素。（这是标准模板库中 `std::string` 重载运算符 `<` 的方式。）解引用映射迭代器返回一个键和相应值的 `std::pair`，分别通过 `pair` 的成员函数 `first()` 和 `second()` 访问。

4 示例程序可以在网站的文件 VectorExample.cpp 中找到。

5 可以修改此行为（有关详细信息，请参见例如 Lischner (2003)），但这超出了本讨论的范围。

### 2.1.5 <algorithm> 头文件

此头文件定义了各种通用算法函数模板，特别是那些作用于迭代器的模板，但也包括诸如两个值的最小值或最大值等标准操作，分别声明为

```cpp
template <typename T>
const T& max(const T& a, const T& b);
```

同样，要交换同类型两个变量的值，请使用模板

```cpp
template <typename T>
void swap(T& a,T& b);
```

作为作用于迭代器的算法示例，假设希望将函数 f 应用于容器中给定范围内的每个元素，该范围由指向范围内第一个元素和最后一个元素之后位置的输入迭代器给出。可以使用

```cpp
template <typename Iter, typename Func> Func
for_each(Iter first, Iter last, Func f);
```

请注意，函数对象（仿函数）被传入 for_each 并按值返回，因此它必须具有有效的拷贝构造函数。作为示例，清单 2.2 中的类模板实现了一个仿函数，当应用于范围内的每个元素时，它会计算该元素集合中每个值的出现次数。typedef 运算符 std::map<T,int>::iterator 被重载以允许访问包含结果的映射：计数完成后。清单 2.3 显示了如何使用 for_each() 模板函数将仿函数应用于整数列表。6

6 有关完整可运行的源代码，请参见网站上的 for_eachExample.cpp。

```cpp
template <typename T>
class number_of_occurrences {
private:
    std::map<T,int> count_occurrences;
public:
    inline void operator()(const T &x) {
        count_occurrences[x]++;
    }
    inline operator std::map<T,int>&() {
        return count_occurrences;
    }
};
```

清单 2.2: 用于计算元素集合中值出现次数的仿函数

```cpp
int main(int argc,char *argv[])
{
    int i;
    // Declare list.
    std::list<int> my_list;
    // Fill with integers 1 to 10.
    for (int i=1;i<10;i++) my_list.push_back(i);
    // Append another 5 and another 3
    my_list.push_back(5);
    my_list.push_back(3);
    // instantiate counting functor
    number_of_occurrences<int> f;
    // count occurrences of each integer using the for_each
    // algorithm template
    number_of_occurrences<int> g =
        for_each(my_list.begin(),my_list.end(),f);
    // Print number of occurrences of each integer
    std::map<int,int>::iterator my_itr;
    for (my_itr=occurrences.begin(); my_itr!=occurrences.end();my_itr++)
        std::cout << "The integer " << my_itr->first
        << " occurs " << my_itr->second
        << " times in the list. " << std::endl;
}
```

清单 2.3: 使用 for_each() 计算元素集合中值出现次数

本章及后续章节中讨论的部分代码还使用了 sort 函数模板，例如

```cpp
template <typename RandIter>
void sort(RandIter first,RandIter last);   (2.21)




```cpp
#include <iostream>
std::ostream& operator<<(std::ostream& os, const Matrix& A)
{
    int i,j;
    for (i=0;i<A.rows();i++) {
        for (j=0;j<A.columns()-1;j++) os << A(i,j) << ',';
        os << A(i,j) << std::endl;
    }
    return os;
}
```

**清单 2.4：用于将 Matrix 写入 ostream 的重载运算符**

其中 RandIter 必须是随机访问迭代器。对容器中由 [first, last) 界定的范围应用 sort() 会导致该范围内的元素原地排序（即原始容器中元素的顺序被修改）。该模板函数使用 < 运算符按升序排序。此行为可在 template <typename RandIter, typename Compare> void sort(RandIter first, RandIter last, Compare comp); (2.22) 中修改，其中仿函数 Compare comp(a,b) 如果 a 应该在排序范围中位于 b 之前则应返回 true，否则返回 false。

### 2.1.6 流

C++ 中的输入和输出由标准模板库中的流抽象管理，其功能过于广泛，无法在此完全介绍。相反，让我们仅限于后续章节中使用的 C++ 流特性。我们已经遇到了标准输出流对象 cout，它在头文件 <iostream> 中声明。使用重载运算符 << 写入 cout 的对象会出现在控制台窗口中，例如 std::cout << "Hello world!" << std::endl; (2.23)

其中 std::endl 向 std::cout 发送换行信号。运算符 << 为所有内置数据类型（例如 char、int、double 等）以及某些 STL 类（如 string）都有适当的定义。对于用户定义的类，可以创建运算符 << 的自定义重载。

以第 1.3.1 节中定义的类 Matrix 为例。清单 2.4 定义了一个运算符 <<，它将 Matrix 写入 ostream（如 cout），每行一行，每个值之间用逗号分隔。这是 CSV（逗号分隔值）格式；如果将此输出定向到文件，则该文件可以直接加载到电子表格程序中，例如 Microsoft Excel。生成此类文件的最简单方法是将输出写入 cout，如程序 MatrixOut.cpp（清单 2.5）所示。如果将 MatrixOut.cpp 编译为程序 MatrixOut.exe，并从命令行窗口运行（如图 2.1 所示），则 Matrix 的内容将显示在窗口中。但是，如果将输出重定向到文件，如

```
MatrixOut > Matrix.csv
```

则 Matrix 的内容将写入文件 Matrix.csv，而不是显示器。这通常足以在项目开发阶段创建测试输出。

7 代码经过充分测试后，可以集成到更用户友好的环境中，例如作为可从 Microsoft Excel 使用的 XLL——参见附录 A。

```cpp
#include <iostream>
#include "Matrix.h"

using namespace std;

int main(int argc, char *argv[])
{
	int i,j;
	Matrix A(3,4),B(3,4);
	// assign values to matrix elements
	for (i=0;i<3;i++)
		for (j=0;j<4;j++)
			A(i,j) = 0.1*i+j;
	B(i,j) = 1.0 - A(i,j);
	cout << "Matrix A:\n" << A;
	cout << "Matrix B:\n" << B;
	return EXIT_SUCCESS;
}
```

**清单 2.5：将矩阵写入 cout**

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_57_0.png)

图 2.1 从命令行窗口运行 MatrixOut.exe

```cpp
#include <fstream>
#include "Matrix.h"

using namespace std;

int main(int argc, char *argv[])
{
    int i,j;
    Matrix A(3,4),B(3,4);
    // assign values to matrix elements
    for (i=0;i<3;i++) {
        for (j=0;j<4;j++) {
            A(i,j) = 0.1+i*j;
            B(i,j) = 1.0 - A(i,j); }}
    // open output file
    std::ofstream fout("Matrix.csv");
    fout << "Matrix A:\n" << A;
    fout << "Matrix B:\n" << B;

    return EXIT_SUCCESS;
}
```

**清单 2.6：将矩阵写入文件**

或者，可以使用 ofstream 的实例（在头文件 <fstream> 中声明）而不是 cout 将输出直接定向到文件，如清单 2.6 所示。请注意，ofstream 的构造函数以文件名作为其参数。

要控制通过 ostream 的输出格式，可以使用流对象的成员函数，或者将操纵器对象传递给流。在清单 2.7 中，一个 setprecision 操纵器（在头文件 <iomanip> 中声明）在 Matrix B 之前传递给 cout，将流的输出精度设置为 12 位有效数字。

```cpp
#include <iostream>
#include <iomanip>
#include <cmath>
#include "Matrix.h"

using namespace std;

int main(int argc, char *argv[])
{
    int i,j;
    Matrix A(3,4),B(3,4);
    // assign values to matrix elements
    for (i=0;i<3;i++) {
        for (j=0;j<4;j++) {
            A(i,j) = 0.1*i+j;
            B(i,j) = std::sqrt(1.0 - A(i,j)); }
    }
    cout << "Matrix B:\n" << std::setprecision(12) << B;
    return EXIT_SUCCESS;
}
```

**清单 2.7：将操纵器对象应用于流**

可以使用重载运算符 >> 从输入流读取数据。头文件 <iostream> 提供 cin 以从命令提示符窗口读取，而 <fstream> 声明了 ifstream 类。但是，对于除最简单的输入以外的所有情况，最好使用库类（非 STL 提供）来方便地将输入数据解析为 C++ 数据结构。8

## 2.2 Boost 库

Boost 项目 (www.boost.org) 提供了一组高质量、专家设计并经过同行评审的 C++ 库，以补充标准库。一些 Boost 库已被纳入 C++ 标准委员会的库技术报告⁹，作为成为未来标准库一部分的第一步。在接下来的章节中，我们将主要使用 Boost 库中的三个特性：仿函数（表示函数的类）、智能指针（有助于内存管理的 C++ 指针包装器类）以及表示概率分布的类。Boost 的这部分主要基于模板，因此只需 `#include` 相应的头文件，无需链接到库文件。

9 参见国际标准化组织 (2005)。

### 2.2.1 智能指针

智能指针被构想为“拥有”其所引用的对象。因此，删除动态分配对象的责任可以委托给智能指针，即智能指针会跟踪对特定对象的引用（通过智能指针），并在最后一个引用它的智能指针被销毁时删除该对象。因此，智能指针只应用于指向动态分配的对象；并且在使用运算符 new 动态创建对象时，最好始终将生成的“原始”指针包装在智能指针中。

允许动态分配对象共享所有权的智能指针在类模板 `shared_ptr`（用于单个对象）和 `shared_array`（用于对象数组）中实现。它们可以自由复制，从而允许动态分配的对象安全地在函数之间传递，包括作为返回值。清单 2.8 给出了一个玩具示例。

```cpp
#include <iostream>
#include <boost/shared_ptr.hpp>

boost::shared_ptr<double> create_a_double(double d)
{
    boost::shared_ptr<double> result(new double(d));
    return result;
}

int main(int argc, char* argv[])
{
    boost::shared_ptr<double> creation =
        create_a_double(5.3);
    std::cout << *creation << std::endl;
    /* Note: No need to explicitly call "delete" - the
       shared_ptr object takes care of this. */
}
```

**清单 2.8：shared_ptr 使用示例**

有关在后续章节中开发和讨论的库代码上下文中的正确使用示例，请参见第 7 章中的类 MCEpayofflist，它在 MCEngine.hpp 中声明，并在本书网站的 MCEngine.cpp 中实现。

### 2.2.2 函数

使用类来表示函数（此类类也称为仿函数）有两个主要原因。一是它允许函数轻松地作为其他函数的参数传递，二是这样可以将函数与数据（例如函数系数）关联起来。头文件 <boost/function.hpp> 提供了一个模板，以便于并标准化前者。假设您希望声明一个仿函数 f，它包装一个接受两个整数参数并返回 double 的函数。首选语法10 是

```
boost::function<double(int x, int y)> f; (2.25)
```

Boost 仿函数默认为空，可以用全局函数或类对其进行初始化，如清单 2.9 所示，之后 f 可以像 C++ 函数一样使用，或传递给另一个函数。

10 “首选语法”适用于大多数现代编译器，包括 Microsoft Visual C++ 7.1 及以上版本。但是，“boost/function.hpp” 还提供了一种“可移植语法”，应该适用于所有编译器。上述示例的可移植语法是 boost::function2<double, int, int>。





```cpp
#include <iostream>
#include <boost/function.hpp>

void calculate_and_print(boost::function<double (int x,int y)> g)
{
  std::cout << "Result: " << g(2,3) << std::endl;
}

double divide(int a,int b)
{
  return ((double)a)/b;
}

class multiply {
public:
  double operator()(int a,int b) { return a*b; };
};

int main(int argc,char* argv[])
{
  boost::function<double (int x,int y)> f;
  f = divide;
  calculate_and_print(f);
  f = multiply();
  calculate_and_print(f);
}
```

### 清单 2.9: boost::function 用法示例

要将 Boost 函数对象与数据关联，必须将其“绑定”到类的特定实例上。可以借助 boost::bind 和 boost::mem_fn 实现，它们分别定义在头文件 <boost/bind.hpp> 和 <boost/mem_fn.hpp> 中。请参考清单 2.10 中的玩具示例。函数 boost::mem_fn 作用于成员函数指针（在此例中为 operator()），以获得适合与 boost::bind 一起使用的函数对象。11 该函数对象比它所代表的成员函数多接受一个参数：其第一个参数是类 multiply 实例的指针，第二个参数是成员 operator() 的原始参数——因此，对具有两个参数的成员函数应用 boost::mem_fn 将返回一个接受三个参数的函数对象，以此类推。在清单 2.10 中调用 boost::bind 会将第一个参数绑定到 multiply 实例（mult）的指针上，而占位符 _1 则保留第二个参数——它成为函数对象 f 的第一个也是唯一的参数。

11 由 boost::mem_fn 返回的函数对象与 STL 和 Boost 中大多数需要此类对象的场景兼容，例如在 std::for_each 算法中。

```cpp
#include <iostream>
#include <boost/function.hpp>
#include <boost/bind.hpp>
#include <boost/mem_fn.hpp>

void calculate_and_print(boost::function<double (int x)> g)
{
    std::cout << "Result: " << g(3) << std::endl;
}

class multiply {
private:
    double coefficient;
public:
    multiply(double x) : coefficient(x) { };
    double operator()(int a) { return a*coefficient; };
};

int main(int argc,char* argv[])
{
    boost::function<double (int x)> f;
    multiply mult(3.5);
    f = boost::bind(mult::mem_fn(&multiply::operator()), &mult, _1);
    calculate_and_print(f);
}
```

### 清单 2.10: boost::bind 用法示例

一般来说，boost::bind 的目的是将函数的任何参数绑定到特定值，并将输入参数路由到任意位置。考虑函数

```cpp
int g(int x, int y, int z)
```

设置

```cpp
boost::function< int (int x, int y) > f;
f = boost::bind(g, _1, 8, _2);
```

意味着函数调用 f(2,3) 等价于 g(2,8,3)。如果改为设置

```cpp
f = boost::bind(g, 8, _2, _1);
```

则 f(2,3) 等价于 g(8,3,2)。

有关 boost::function、boost::mem_fn 和 boost::bind 在后续章节开发的库代码中的用法示例，请参见第 101 页的清单 3.2（二项树模型）和第 186 页的清单 6.1（Black/Scholes 隐含波动率计算）。

### 2.2.3 概率分布

多种概率分布在定量金融应用中发挥着重要作用，最著名的是正态（高斯）分布、二项分布和非中心卡方分布。这些及其他一元分布在 Boost.Math 库中实现。对分布的操作实现为全局函数，而非成员函数。这些函数的第一个参数是表示分布的对象，后跟评估操作所需的任何其他参数。

例如，要计算标准正态分布的累积分布函数（CDF），首先创建表示正态分布的类的实例。

```cpp
boost::math::normal norm;
```

它默认构造一个均值为零、标准差为单位的正态分布。对于 double x，

```cpp
boost::math::cdf(norm,x)
```

将返回 x 处的标准正态 CDF 值。同样，对于 [0,1] 中的 double p，

```cpp
boost::math::quantile(norm,p)
```

将返回 p 处的 CDF 逆函数。

```cpp
boost::math::pdf(norm,x)
```

返回 x 处的概率密度函数（PDF）值。此外，该库还实现了各种分布属性的访问器，例如 mean、standard_deviation、skewness 和 kurtosis，它们作用于表示分布的对象，例如

```cpp
boost::math::mean(norm)
```

有关可用函数的完整列表，请参阅 Boost.Math 文档。

## 2.3 数值数组

在前一章中，矩阵类层次结构被用作示例，以介绍 C++ 的面向对象特性。其中，该示例广泛使用了多态性。虽然这种方法确实生成了相当用户友好的矩阵类库，但它生成的计算机代码相对低效，这在数值密集型应用中是一个劣势。这种低效的主要来源是虚函数调用带来的计算开销，以及在创建和销毁矩阵对象时频繁调用 new 和 delete 运算符。

第一个问题可以通过使用类模板库而不是派生自抽象基类的类来避免：模板元编程可以消除对多态性的需求。14

第二个问题通常源于在评估涉及矩阵对象的表达式时，编译器过度创建临时对象。假设 A、B、C 和 D 是大小相同的矩阵，并且按第 1.3.1 节建议的方式使用运算符重载实现了逐元素算术运算。那么语句

```cpp
D = A + B*C; (2.34)
```

将导致创建两个（或可能更多，取决于编译器）临时矩阵对象：一个是 B*C 的结果，另一个是将 A 与 B*C 的结果相加的结果。此外，语句 (2.34) 生成的代码将涉及多个循环。理想情况下，希望对所有矩阵元素执行单个循环，在每个元素上执行操作 (2.34)。这可以通过使用表达式模板来实现（并避免临时矩阵对象）。15

对通过标准模板库 (STL) 中的 valarray<> 模板实现的数值数组和基本线性代数操作的广泛不满，导致了大量替代实现的出现，其中许多可免费获得。一个开源项目 Blitz++16 使用了表达式模板。正如 Lischner (2003) 所说，“在某些方面，它本应是 valarray<> 的样子。”Blitz++ 在本书需要数值数组时使用。该库还提供第 7 章中使用的一些随机数生成器。

14 参见第 2.5 节以了解示例。15 表达式模板是 C++ 模板特性的高级用法，其详细讨论超出了本书范围。出于当前目的，只需注意，从计算效率角度来看，实现使用表达式模板进行数值数组操作的库是可取的。有关表达式模板的进一步阅读，请参见例如 Veldhuizen (1995, 1998) 和 Veldhuizen 和 Gannon (1998)。16 Blitz++ 主页位于 http://blitz.sourceforge.net/。17 请注意，blitz/ 的父目录必须在编译器的包含路径中。Blitz++ 库包含一些全局数据，必须链接到最终可执行文件。例如，g++ -c -O2 foo.C 和 g++ -O2 -o foo foo.o -lblitz 是编译和链接设置。或者，带有正确设置以编译示例代码的 Microsoft Visual Studio 项目文件可在本书网站上获得。





```
#include <iostream>
#include <blitz/array.h>

int main(int argc, char *argv[])
{
    using std::cout;
    using std::endl;
    using blitz::Array;

    Array<double,2> A(3,3);
    Array<double,2> B(3,3);
    Array<double,2> C(3,3);
    Array<double,2> D(3,3);

    A = 1.0;
    B = 1.0, 0.0, 1.0,
        0.0, 1.0, 0.0,
        1.0, 0.0, 1.0;
    blitz::firstIndex i;
    blitz::secondIndex j;
    C = 1.0 + j + i*3.0;
    D = A + B + C;
    D(0,0) = 0.0;
    cout << A << endl << B << endl << C << endl << D << endl;
    return EXIT_SUCCESS;
}
```

## 清单 2.11: Blitz++ 简单用法

维度在构造函数中指定；因此在当前示例中，A、B、C 和 D 都是 3×3 矩阵。矩阵可以通过多种方式填充值：A 被赋予一个标量，这意味着 A 的所有元素都设置为该值。B 用一组元素初始化——逗号运算符已被 Blitz++ 适当重载。请注意，将此语句的源代码格式化为三行仅为了可读性。矩阵 C 的初始化是使用 Blitz++ 中称为索引占位符的功能实现的。以下语句

```
blitz::firstIndex i;
blitz::secondIndex j;
C = 1.0 + j + i * 3.0;
```

这将 i 和 j 声明为索引占位符，第三条语句分别对 C 的第一和第二维上的所有 i 和 j 求值，将右侧产生的值分配给相应的矩阵元素 C(i,j)。矩阵 D 被赋予语句 (2.34) 按元素求值的结果。最后，矩阵元素可以通过重载的 operator() 直接访问，即

```
D(0,0) = 0.0
```

将 D 左上角的元素设置为零。

请注意，从另一个 `Array` 构造 `Array` 会导致两个 `Array` 引用相同的数据，对其中一个的任何更改都会改变另一个。18 因此

```
Array<double,2> A(3,3);
A = 1.0;
Array<double,2> B = A;
B(1,2) = 2.0;
cout << A(1,2);
```

将打印 2，而不是 1。要让 B 拥有数据的副本，请使用成员函数 copy()：

```
Array<double,2> A(3,3);
A = 1.0;
Array<double,2> B = A.copy();
B(1,2) = 2.0;
cout << A(1,2);
```

将打印 1。

要访问数组的子数组和切片，Blitz++ 提供了 Range 类。假设 A 是一个 4×4 矩阵，我们想要访问右下角的 2×2 子矩阵。可以通过以下方式实现

```
Array<double,2> B = A(Range(2,3),Range(2,3));
```

同样，B 将引用 A 的部分数据，因此

```
A = 1.0;
B(0,0) = 2.0;
cout << A(2,2);
```

将打印 2，而不是 1。特殊的 Range 对象 Range::all() 表示特定维度上索引的完整范围。因此

```
Array<double,2> B = A(Range::all(),Range(3,3));
```

这将导致 B 引用 A 的最后一列。但是，B 仍然是一个矩阵，尺寸为 4×1。要创建表示 A 的最后一列作为向量的切片，请使用整数（而不是 Range）作为列索引：

```
Array<double,1> B = A(Range::all(),3);
```

Blitz++ 重载了 ANSI C++ 数学函数，使其在数组上按元素工作。因此 C = sqrt(A) 将数组 C 的元素设置为矩阵 A 中相应元素的平方根。同样，C = pow(A,B) 计算 A 中每个元素 a 与 B 中相应元素 b 的 a^b（A 和 B 的维度必须一致）。用户定义的函数可以使用 Blitz++ 提供的 BZ_DECLARE_FUNCTION 宏轻松声明以表现出相同的行为。因此，清单 2.12 中的代码将允许我们在数组上按元素使用函数 add_one()：

18 此功能在按值将数组传递给函数时尤其棘手。因为这会调用从数组构造数组，函数内修改数组的操作也会影响原始数组。

```
using namespace blitz;
double add_one(double x)
{
    return x*1.0;
}
BZ_DECLARE_FUNCTION(add_one)
```

## 清单 2.12: 定义标量函数以在数组上按元素操作

C = add_one(A)。有关返回类型与参数类型不同，或标量函数接受两个参数的更多示例，请参阅网站上的示例程序 BlitzScalarFunction.cpp。

此外，提供了一组函数用于对数组执行规约操作。对数组表达式的完全规约会产生一个标量；例如 sum(A) 计算数组 A 中所有元素的和。部分规约将 N 维数组转换为 N-1 维数组。例如，以下语句计算矩阵 A 中每行元素的和：

```
blitz::secondIndex j;
Array<double,1> rowsum(A.extent(blitz::firstDim)); (2.43)
rowsum = sum(A,j);
```

因此，部分规约由重载函数 sum() 执行，其第二个参数是要执行规约的维度的索引占位符。就当前实现而言，部分规约只能沿最后一个维度进行。

如果希望通过对每列求和来规约 A，则必须首先重新排序维度，即 (2.43) 变为

```
blitz::firstIndex i;
blitz::secondIndex j;
Array<double,1> colsum(D.extent(blitz::secondDim)); (2.44)
colsum = sum(D(i,j),j);
```

还要注意，用于接收规约数组的变量必须正确设置维度，例如在 (2.43) 中，rowsum 是一个一维数组，大小等于 A 中的行数。可以使用成员函数 extent() 来确定，它返回数组在所选维度上的大小，其中 blitz::firstDim 表示第一维，blitz::secondDim 表示第二维，以此类推。

### 2.3.2 线性代数

前一节讨论的 Blitz++ 功能，特别是索引占位符对象、按元素操作和规约操作，使得以帮助编译器生成高效代码的方式编写基本线性代数操作变得非常容易。例如，两个向量 x 和 y 的点积可以轻松计算如下：

```
dot_product = sum(x*y);
```

矩阵 A 和 B 的矩阵乘法可以编码为

```
Array<double,2>
C(B.extent(blitz::firstDim),
A.extent(blitz::secondDim));
C = sum(B(i,k)*A(k,j),k);
```

其中 C 保存 B 乘以 A 的矩阵乘积。

定量金融中的许多数值算法需要更高级别的线性代数操作，例如矩阵求逆或线性方程求解器。然而，可自由获得的此类 C++ 代码相对较少，而 LAPACK 为这些目的提供了高效的 FORTRAN 例程。LAPACK 的 FORTRAN 例程已使用 f2c 自动翻译为 C，并以 CLAPACK 的名称在 Internet 上提供。因此，访问后续章节讨论的算法所需的高级别线性代数操作的高效实现的最简单方法，是为所需的 CLAPACK 例程创建基于 Blitz++ 数组的用户友好型 C++ 接口。

头文件 InterfaceCLAPACK.hpp 声明了接口例程。

例如，考虑线性方程组

```
AX = R
```

其中 A 是一个 N×N 矩阵，X 和 R 是 N×M 矩阵。要在给定 A 和 R 的情况下确定 X，请使用函数

```
void SolveLinear(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R)
```

请注意，目标矩阵 X 作为非 const 引用传递给函数，并且需要被正确设置为 N×M 矩阵以保存解。有关用法示例，请参阅网站上的 BlitzLinearAlgebra.cpp。

同样，函数

```
void SolveTridiagonal(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R);
void SolveTridiagonalSparse(const Array<double,2>& A,
Array<double,2>& X,
const Array<double,2>& R);
```

确定 X 以求解线性系统 AX = R，但假设 A 是三对角矩阵。SolveTridiagonalSparse() 与……不同



与 SolveTridiagonal() 不同，在前者中，\( N \times N \) 三对角矩阵 \( A \) 被表示为一个 \( N \times 3 \) 的数组 A，其中中间列是对角线，第一列和第三列分别是次对角线和超对角线。A(1,0) = \( A_{2,1} \) 是次对角线的第一个元素，A(0,2) = \( A_{1,2} \) 是超对角线的第一个元素。因此 A(N-1,2) 和 A(0,0) 未被使用。

The functions

```
void Cholesky(const Array<double,2>& A,
              Array<double,2>& triangular,
              char LOrU);
void PositiveSymmetricMatrixInverse(
              const Array<double,2>& A,
              Array<double,2>& inverseA);
double PositiveSymmetricMatrixDeterminant(
              const Array<double,2>& A);
```

作用于正定矩阵 A。Cholesky() 在输出数组 triangular 中返回 A 的 Cholesky 分解，即如果 LOrU = 'L'，triangular 包含一个下三角矩阵 L，使得

\( LL^T = A \)

而如果 LOrU = 'U'，triangular 包含一个上三角矩阵 U，使得

\( U^T U = A \)

PositiveSymmetricMatrixInverse() 在输出数组 inverseA 中返回 A 的矩阵逆，PositiveSymmetricMatrixDeterminant() 返回 A 的行列式 |A|。

For more general \( M \times N \) matrices A, we have

```
void SingularValueDecomposition(const Array<double,2>& A,
                                Array<double,2>& U,
                                Array<double,1>& sigma,
                                Array<double,2>& V);
```

它计算一个 \( M \times M \) 正交矩阵 U，一个 \( M \times N \) 矩阵 \( \Sigma \)（除了其 min(M,N) 个对角元素外均为 0），以及一个 \( N \times N \) 正交矩阵 V，使得

\( U \Sigma V^T = A \)

\( \Sigma \) 的对角元素 \( \Sigma_{ii} 作为 Array<double,1>& sigma 输出。这些是 A 的奇异值；它们是实数且非负，并在 sigma 中按降序排列。如果定义对角矩阵 \( \Sigma^{-1} \) 为

\( \Sigma_{ii}^{-1} = \begin{cases} \frac{1}{\Sigma_{ii}} & \text{if } \Sigma_{ii} > 0 \\ 0 & \text{otherwise} \end{cases} \)

则

\( A^{-1} := V \Sigma^{-1} U^T \)

给出 A 的 Moore/Penrose 逆。这个广义矩阵逆与经典矩阵逆在后者存在时一致，即当 A 是方阵且具有满秩时。函数

```
void MoorePenroseInverse(const Array<double,2>& A,
                         Array<double,2>& inverseA,
                         double eps = 1e-6);
```

计算 Moore/Penrose 逆，其中参数 eps 表示所有小于 eps 的 \( \Sigma \) 元素被视为数值零。

对称矩阵 \( A \) 的特征值和特征向量由函数

```
void SymmetricEigenvalueProblem(const Array<double,2>& A,
                                Array<double,1>& eigval,
                                Array<double,2>& eigvec,
                                double eps = 1e-12);
```

计算。输出 Array<double,1>& eigval 包含 A 的非零特征值，eigvec 的相应列包含相应的特征向量。参数 eps 设置了幅度阈值，低于该阈值的特征值被视为数值零。

有关 CLAPACK 例程接口函数的完整列表，请参见 Interface-CLAPACK.hpp 及其附带文档。仅为本书讨论的定量金融算法所需的 CLAPACK 函数提供了接口函数。但是，有经验的 C++ 程序员可以轻松调整现有接口函数，以访问更多 CLAPACK 功能。

## 2.4 数值积分

衍生金融工具的价格通常可以表示为期望，而期望又通常可以表示为（可能是多维的）积分。数值积分的文献非常庞大，本书甚至无法尝试呈现概述。然而，在本书的定量金融模型实现中使用了两种方法，即用于一维积分的高斯求积法，以及用于多维积分的对超立方体上向量值被积函数的 cubature。下面将讨论高斯求积法，而对于 cubature，我们将限制于与 Steven G. Johnson 编写的 C 代码进行接口。22 后者在定量金融背景下的关键应用是计算多元正态分布的累积分布函数。

### 2.4.1 高斯求积法

高斯求积法的思想是通过在选定的一组点（抽点）上计算被积函数的加权和来近似积分。

权重 $w_j$ 和抽点 $x_j$ 被选择，使得近似

\(\int_a^b W(x)f(x)dx \approx \sum_{j=0}^{N-1} w_j f(x_j)\) (2.54)

在给定的积分区间 $(a, b)$ 和已知函数 $W(x)$ 下，当 $f(x)$ 是次数为 $2N-1$ 或更低的多项式时是精确的，即如果 $f(x)$ 可以用多项式很好地近似，则近似效果良好。权函数 $W(x)$ 和积分区间 $(a, b)$ 定义了一组正交多项式 $p_i(x)$。对于 (2.54) 中选定的次数 $N$，抽点 $x_j$ 由次数为 $N$ 的正交多项式 $p_N(x)$ 的 $N$ 个根给出。然后可以确定权重 $w_j$，使得 (2.54) 对 $f(x)$ 等于前 $N$ 个正交多项式中的任何一个都精确成立。有关更详细的概述，请参见 Press, Teukolsky, Vetterling 和 Flannery (2007)。

抽象基类 GaussianQuadrature 在成员函数中实现了 (2.54)

```
double integrate(boost::function<double (double t)> f) const;
```

而派生类 GaussHermite 和 GaussLaguerre 用于 $W(x)$、$a$ 和 $b$ 的不同选择，即对于 GaussHermite，$W(x) = e^{-x^2}$，$-\infty < x < \infty$；对于 GaussLaguerre，$W(x) = e^{-x}$，$0 < x < \infty$。在每种情况下，权重 $w_j$ 和抽点 $x_j$ 在构造函数中适当初始化。

### 2.4.2 Cubature

Cubature 指多维数值积分。函数

```
int cubature(boost::function<void
                 (const Array<double,1>&,
                  Array<double,1>&)> f,
                 const Array<double,1>& xmin,
                 const Array<double,1>& xmax,
                 unsigned maxEval,
                 double reqAbsError,
                 double reqRelError,
                 Array<double,1>& val,
                 Array<double,1>& err);
```

在 InterfaceCubature.hpp 中声明，作为 Steven G. Johnson 的 C 代码的 C++ 接口，该代码实现了对超立方体上向量值被积函数的自适应多维积分。对于函数

$f : \mathbb{R}^m \to \mathbb{R}^n$

它计算（通常是向量值的）积分

\(\int_{a_1}^{b_1} \int_{a_2}^{b_2} \cdots \int_{a_m}^{b_m} f(x) d^m x\) (2.56)

其中 x 是一个 m 维向量。f 作为 boost::function 对象传递给 cubature()，表示一个函数，其第一个参数是 x 的 const Array<double,1> 引用，第二个参数是用于保存 f(x) 输出的 Array<double,1> 引用。xmin 和 xmax 是表示积分界限 a 和 b 的 m 维向量。maxEval 指定函数求值的最大次数。当满足以下条件之一时，积分停止：

- maxEval，向上取整为子区域求值的整数次数，达到
- 数值积分的估计误差小于积分绝对值乘以 reqAbsError
- 数值积分的估计误差小于积分绝对值乘以 reqRelError

如果三个条件中的任何一个设置为零，则将其忽略。val 是一个输出数组，包含数值积分的 n 维向量值结果，err 是一个 n 维输出数组，包含误差估计。

正如 Johnson 例程文档所建议的，通过变量变换可以实现对无限或半无限区间的积分。该变换可以分别应用于 x 的每个维度，注意对每个被变换的维度将被积函数乘以相应的雅可比因子。在一维中，对于半无限区间，设置 x = a + t/(1 - t)，使得

\(\int_a^\infty f(x)dx = \int_0^1 f\left(a + \frac{t}{1-t}\right) \frac{1}{(1-t)^2} dt\) (2.57)

和

\(\int_{-\infty}^b f(x)dx = \int_{-b}^\infty f(-x)dx = \int_0^1 f\left(b - \frac{t}{1-t}\right) \frac{1}{(1-t)^2} dt\) (2.58)

对于无限区间，设置 x = t/(1 - t^2)，使得

\(\int_{-\infty}^\infty f(x)dx = \int_{-1}^1 f\left(\frac{t}{1-t^2}\right) \frac{1+t^2}{(1-t^2)^2} dt\) (2.59)

### 2.4.3 多元正态分布

多元正态分布在定量金融的许多应用中很重要，特别是其累积分布函数 (CDF) 用于计算第 4 章和第 8 节中一些解析期权定价公式。

令 Sigma 为一组 m 个随机变量 X1 的协方差矩阵，其中



are assumed to be jointly normally distributed. Not necessarily requiring \(\Sigma\) to be of full rank, the probability density function (PDF) of this joint distribution is then as given in van Perlo-Kleijf (2004),

\(f(x) = (2\pi)^{-\frac{1}{2}k}(\det \Sigma)^{-\frac{1}{2}} \exp \left( -\frac{1}{2}(x - \mu)^\top \Sigma^+(x - \mu) \right), \quad x \in \mathbb{R}^m \quad (2.60)\)

where \(\mu \in \mathbb{R}^m\) is the vector of the expectations \(\mu_i = E[X_i]\), \(\Sigma^+\) is the Moore/Penrose inverse of \(\Sigma\), \(k\) is the rank of \(\Sigma\), and \(\det_\Sigma\) is the product of the positive eigenvalues of \(\Sigma\).

In general, the CDF is an \(m\)-dimensional integral of (2.60). However, note that the \(X_i\) can be represented by a linear combination of \(k\) independent univariate standard normal random variables \(Y_j\): Denote by \(\lambda_j\) the \(k\) non-zero eigenvalues of \(\Sigma\), and by \(\Lambda\) an \(m \times k\) matrix, the columns of which are the corresponding eigenvectors of \(\Sigma\). Then one can set\(^{25}\)

\(X_i = \mu_i + \sum_{j=1}^k \sqrt{\lambda_j} Y_j \Lambda_{ij} \quad (2.61)\)

and the CDF becomes a \(k\)-dimensional integral. In particular, if \(k=1\),

\(P\{X_i \le c_i \forall 1 \le i \le m\}\)
\(= P\{\mu_i + \sqrt{\lambda_1} Y_1 \Lambda_{i1} \le c_i \forall 1 \le i \le m\}\)
\(= P \left\{ Y_1 \le \frac{c_i - \mu_i}{\sqrt{\lambda_1} \Lambda_{i1}} \forall 1 \le i \le m \right\}\)
\(= P \left\{ Y_1 \le \min_{1 \le i \le m} \frac{c_i - \mu_i}{\sqrt{\lambda_1} \Lambda_{i1}} \right\}\)
\((2.62)\)

which can be evaluated using the univariate standard normal CDF.

Unfortunately, there is no general, fast and accurate algorithm for the CDF of an \(m\)-variate normal distribution. In fact, even for the bivariate and trivariate normal CDF, many available implementations tend to be problematic. West (2005) discusses this issue and provides improved code for normal CDFs up to dimension 3, based on Genz (2004).

Consequently, the class `MultivariateNormal` in `MultivariateNormal.hpp` on the CD-ROM implements the CDF in different ways depending on the dimension \(m\). The constructor

```
`MultivariateNormal(const Array<double,2>& covar);` (2.63)
```

25 This relationship can also be used to generate realisations of the \(X_i\) from realisations of the independent standard normal variables \(Y_j\) for Monte Carlo simulation. This is implemented in

```
`void MultivariateNormal::operator()(Array<double,1>& x);`
```

which fills the output `Array` x with a random realisation of the \(X_i\). Similarly,

```
`void MultivariateNormal::transform_random_variables()(Array<double,1>& x);`
```

uses (2.61) to transform a vector of independent standard normal random variates x into correlated random variates (also output in x) with covariances given by \(\Sigma\).

takes the covariance matrix \(\Sigma\) as its argument; the expectations are assumed to have been normalised to zero. The member function

```
double CDF(const Array<double,1>& d,
unsigned long n = 1000000,
bool quasi = false);
```

calculates the CDF at d, i.e. it evaluates the integral

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_74_0.png)

with $f(x)$ given by (2.60). The methods used are:

- If $k=1$, the univariate normal CDF from the Boost library.
- If $m=2, k=2$, the bivariate CDF as implemented by West (2005).
- If $m=3, k \ge 2$, the trivariate CDF as implemented by West (2005).
- If $4 \le m \le 7, k \ge 2$, (2.65) is evaluated using the cubature() function (2.55). In this case, if $k < m$ the dimension of the numerical integration is larger than strictly necessary, but if one uses (2.61) to reduce the dimension of the integral, the integration is in general no longer over a hypercube. Thus (2.65) is used instead, as this fits easily into cubature().
- If $m > 7, k \ge 2$, (2.65) is evaluated by Monte Carlo integration.

The parameter n of CDF() is used as the maxEval parameter of cubature() in case 4, or as the number of Monte Carlo points in case 5. The boolean quasi signals to use quasi-random Monte Carlo if true, pseudo-random Monte Carlo if false.

## 2.5 Optimisation and root search

One of the key tasks in the practical implementation of the models of quantitative finance discussed in subsequent chapters is model calibration, i.e. determining the model parameters in such a way as to obtain a fit to market data. Typically, model prices for market instruments, e.g. swaps or options, depend on the model parameters in a non-linear way. Model calibration involves finding the values of these parameters such that the distance between model prices and those observed in the market is minimised, by some metric. Thus calibration becomes a (possibly multidimensional) non-linear optimisation problem. If there is a sufficient number of parameters that an exact fit is possible (and required), calibration becomes a root-finding problem.

While there are many commercial packages available that handle these two tasks, there is no widely available open-source C++ library that provides the optimisation and root search facilities needed for model calibration.27 In this section, we consider some algorithms suitable for the purposes of the subsequent chapters. They do not necessarily represent the most efficient solution in all cases, but they are relatively simple, easy to use and sufficient for present purposes. Each algorithm is implemented as a C++ template class. This avoids excessive (computationally costly) virtual function calls in the inner loops, while retaining the flexibility to apply the algorithm to any function with the appropriate interface. The presentation of the algorithms follows Press, Teukolsky, Vetterling and Flannery (2007), who also provide more sophisticated alternatives.

### 2.5.1 A simple bisection template

In the simplest case of a one-dimensional root search, suppose that we are looking for x such that

```
f(x) = y_0
```

for some continuous, one-dimensional function f. If there are x1, x2 such that f(x1) < y0 and f(x2) > y0, then there exists a solution to (2.66). If f is monotonic, the solution is unique.

A simple strategy to find the solution to (2.66) thus is to start with an interval [a, b] in which the solution might lie. If f(a) and f(b) are either both less than or greater than y0, expand the interval until f(a) and f(b) bracket y0. Then there is a solution within the interval and we evaluate the function at a point in the interval, say the midpoint (a + b)/2. We then move either the lower or the upper interval boundary to the midpoint, such that the values of the function evaluated at the new interval boundaries still bracket the target value y0. Continue to bisect the interval until (2.66) is met to the desired accuracy.

This algorithm is implemented as a template class in Rootsearch.hpp,28 as part of the C++ library accompanying this book. The template parameters are

```
template <class F,class argtype,class rettype>
class Rootsearch
```

where F is a user-defined class representing the function f, i.e F must provide the member operator

```
rettype operator()(argtype x)
```

The Rootsearch constructor is used to set up the root-finding problem. Table 2.1 lists the constructor arguments. Once the problem is set up, calling the member function solve() of Rootsearch returns a solution to (2.66), if it exists. If the maximum number of iterations is exceeded in search for a solution, Rootsearch will throw a std::out_of_range exception.

The file RootsearchExample.cpp gives a usage example for this template. Note that when the function is not monotonic, (2.66) may have multiple solutions. In this case, which solution is found depends on the starting point. This

28 Found in the folder Include on the website for this book.

| Type | Argument | Default value |
| :--- | :--- | :--- |
| F& | The function. | |
| rettype | Function target value y0. | |
| argtype | Initial point in root search. | |
| argtype | Initial width of search interval for bisection algorithm. | |
| argtype | Lower bound for function argument (for functions not defined on \((-\infty, \infty)\)). | |
| argtype | Upper bound for function argument (for functions not defined on \((-\infty, \infty)\)). | |
| double | Desired accuracy. | 1E-9 |
| unsigned long | Maximum number of iterations. | 100000 |

Table 2.1 `Rootsearch` constructor arguments

template is also used, for example, in Chapter 6 to calculate Black/Scholes implied volatility.

### 2.5.2 Newton/Raphson in multiple dimensions

Consider now equation (2.66) where both \(x\) and \(y_0\) are \(n\)-dimensional vectors. In this case one typically needs to make use of some knowledge of the function \(f\) in order to find a solution. Newton/Raphson is arguably the simplest method, and one that works well if the starting point is sufficiently close to the solution and/or the function is sufficiently well-behaved with regard to monotonicity. Expanding \(f\) in a Taylor series, we have, in matrix notation,

```
\(f(x + \Delta x) = f(x) + J(x)\Delta x + \mathcal{O}(\Delta x^2)\) (2.69)
```

where \(x\) and \(\Delta x\) are \(n\)-dimensional vectors and \(J\) is the Jacobian matrix of partial derivatives, i.e.

```
\(J_{ij} = \frac{\partial f_i}{\partial x_j}\)
```

is the derivative of the \(i\)-th component of the vector-valued function \(f\) with respect to the \(j\)-th component of the argument vector \(x\). Setting \(f(x+\Delta x) = y_0\) in (2.69) and ignoring the higher order terms in the expansion, we have the linear system of equations

```
\(J(x)\Delta x = y_0 - f(x)\) (2.70)
```

which is then solved for \(\Delta x\). \(x\) is updated by adding \(\Delta x\) and the process repeated until (2.66) is met to the desired accuracy.

This algorithm is implemented as a template class in `NewtonRaphson.hpp`.

The template parameter is


template <class F> class NewtonRaphson

其中 F 是表示函数 f 的用户定义类，即 F 必须提供一个返回函数值的成员

```
Array<double,1> operator()( Array<double,1> x)
```

一个返回雅可比矩阵的成员

```
Array<double,2> Jacobian(Array<double,1> x)
```

以及成员函数

```
int argdim() // The dimension of the argument vector.
int redim() // The dimension of the result vector.
```

请注意，此模板不如前一节中的模板那么通用：该函数被明确假设以 Blitz++ double 数组作为参数并返回 Blitz++ double 数组。NewtonRaphson 构造函数

```
NewtonRaphson(F& xf,double xeps,
unsigned long xmaxit = 100000)
```

以函数对象、所需精度和算法的最大迭代次数作为其参数。一旦问题设置完成，调用 NewtonRaphson 的成员函数

```
Array<double,1> solve(Array<double,1>& x,
const Array<double,1>& x0)
```

如果找到解，则返回 (2.66) 的一个解。这里 x 是根搜索的起始点，y0 是目标函数值 y0。请注意，如果当前点 x 不再变化超过所需精度，或目标函数值在所需精度内达到，则算法终止。如果在搜索解的过程中超过最大迭代次数，NewtonRaphson 将抛出 std::runtime_error 异常。

如果显式实现函数 f 的雅可比矩阵过于繁琐，则仅通过 operator() 提供函数值的类可以使用 NewtonRaphson.hpp 中也提供的 NumericalJacobian 模板通过有限差分数值计算的雅可比矩阵进行“装饰”29。

29 这是“装饰器”面向对象设计模式的应用，该模式在 Gamma、Helm、Johnson 和 Vlissides (1995) 的开创性著作中有所描述，唯一的修改是附加功能不是在运行时动态添加，而是在编译时添加，因为出于效率原因我们使用模板而非继承。

文件 NewtonRaphson_example.cpp 为该模板以及 NumericalJacobian 模板提供了用法示例。请注意，当函数不单调时，(2.66) 可能有多个解。在这种情况下，找到哪个解取决于起始点。此模板还可用于，例如，将利率期限结构拟合到数据（见下文 2.6.3 节）。

### 2.5.3 Brent 线搜索与 Powell 最小化算法

许多金融问题涉及多维非线性优化。例如，将模型校准到市场数据可能通过最小化市场价格与模型价格之间的平方差之和来完成，其中模型价格是模型参数的非线性函数。本节介绍一种相对稳健的非线性优化算法，它特别易于使用，因为它不需要目标函数的导数。要解决的问题是

$$\min_x f(x)$$

其中

$$f : \mathbb{R}^d \to \mathbf{D}$$

是一个带有向量参数并在实数线上某个范围 D 内返回标量的函数。

该算法通过执行一系列一维最小化（线搜索）来构建，因此作为第一个构建块，我们需要一个例程，该例程沿着通过 \(\mathbb{R}^d\) 的特定方向 \(\Delta x\) 最小化 \(f(x)\)。如果我们在 \(\mathbb{R}^d\) 中的当前位置是 \(x_0\)，则此一维问题可以写成

$$\min_{\lambda \in \mathbb{R}} f(x_0 + \lambda \Delta x)$$

该问题可以使用 Brent 线搜索进行数值求解，该方法基于抛物插值。为了简化记号，设

$$g(\lambda) = f(x_0 + \lambda \Delta x)$$

假设我们在三个点 \(\lambda_1, \lambda_2, \lambda_3\) 处评估了 \(g(\cdot)\)。那么通过这些点的抛物线的最小值的横坐标 \(\lambda\) 由以下公式给出

$$\lambda = \lambda_2 - \frac{1}{2} \frac{(\lambda_2 - \lambda_1)^2(g(\lambda_2) - g(\lambda_3)) - (\lambda_2 - \lambda_3)^2(g(\lambda_2) - g(\lambda_1))}{(\lambda_2 - \lambda_1)(g(\lambda_2) - g(\lambda_3)) - (\lambda_2 - \lambda_3)(g(\lambda_2) - g(\lambda_1))}$$

除非三个点位于一条直线上，否则这总是为 \(\lambda\) 得到一个有效值。在这种情况下，代码必须做得健壮，如同通过三个点的抛物线有极大值而非极小值的情况一样。

假设已知求解 (2.78) 的 \(\lambda\) 位于区间 \((a, b)\) 中（因为，比如说，对于某个 \(c \in (a, b)\)，有 \(g(a) > g(c)\) 和 \(g(b) > g(c)\)）。其思路是，如果可能，首先使用 (2.80) 计算 \(\lambda\)。只有当 \(\lambda \in (a, b)\) 且，为了防止算法中出现非收敛循环，与前一个“最佳” \(\lambda\) 的变化小于上一步中 \(\lambda\) 对应变化的一半时，此 \(\lambda\) 才被接受为线搜索的下一步。如果抛物线 \(\lambda\) 根据这些标准不可接受，则通过简单的二分法找到一个新的 \(\lambda\)。这样，（希望）通过抛物插值实现快速收敛到最小值，而简单的二分法步骤则确保算法的稳健性。该算法在文件 Linesearch.hpp 中实现为

```
template <class F, class realtype>
class GeneralBrentLinesearch
```

30 请注意，给定一个求解最小化问题的算法，可以通过设置 \(f(x) = -g(x)\) 来最大化函数 \(g(x)\)。

在命名空间 quantfin::opt 中。类 F 表示函数 $f(x)$ 并必须提供一个

```
rettype operator()(Array <rettype, 1>& x)
```

其中 rettype 是返回值的类型以及函数参数 x 中每个元素的类型——通常，rettype 将被设置为 double。GeneralBrentLinesearch 提供一个

```
rettype operator()(F& f,
Array <rettype, 1>& curpos,
const Array <rettype, 1>& xdirection,
rettype eps,
unsigned long maxit);
```

其中 curpos 表示 (2.78) 中的起始点 $x_0$，xdirection 表示线搜索的方向 \(\Delta x\)，eps 表示识别最小值时的数值容差，maxit 表示搜索最小值时允许的最大迭代次数。

现在我们有了一个沿 \(\mathbf{R}^d\) 中任意方向最小化 \(f(x)\) 的线搜索算法，我们可以解决完整的多维最小化问题 (2.77)。同样，基本思想非常简单：沿着 \(\mathbf{R}^d\) 中的不同方向依次最小化 \(f(x)\)，重复该过程直到达到多维最小值。主要问题（也是区分不同求解方法的一点）是找到一个“良好”的方向选择。特别是，人们希望避免一种情况：沿一个方向进行最小化所取得的进展，在随后沿另一个方向进行的最小化中某种程度上丢失。形式上，这可以这样实现：如果算法沿方向 u 移动到一个最小值，那么在该点 \(f\) 的梯度 \(\nabla f\) 必然与 u 正交。如果在沿新方向 v 移动时保持这种正交性，那么沿 v 的任何新点仍将是沿方向 u 的一个最小值，沿 u 的最小化将不必重复。理想情况下，人们希望在所有后续线搜索方向上都保持此条件。显然，这只有在二阶偏导数的黑塞矩阵是常数时才可能，即函数 f(x) 可以写成二次型

```
$$f(x) = c - bx + \frac{1}{2}x^T A x \ , \quad b \in \mathbf{R}^d, A \in \mathbf{R}^{d \times d}$$
```

在这种情况下，\(\nabla f = A x - b\)，因此作为新方向 v，梯度 \(\nabla f\) 随 \(Av\) 变化，正交性条件变为 \(Av \perp u\)，即

```
$$u^T A v = 0$$
```

满足此条件的两个向量被称为共轭。给定一组 d 个线性无关的共轭方向，最小化算法将在 d 次线搜索后必然收敛。当然，在实践中，(2.83) 仅近似成立（在某点 \(x^{(0)}\) 附近对 f 进行泰勒展开的意义上），因此需要重复进行 d 次线搜索的集合。

Powell 方法是一种生成 d 个互为共轭方向的方法，使用

- 1. 将初始 d 条线搜索方向 u^(i) 设置为基向量。
- 2. 将 x^(0) 设置为起始位置。
- 3. 对 i = 1 到 d，沿方向 u^(i) 从 x^(i-1) 移动到线搜索最小值，并将该点保存为 x^(i)。
- 4. 对 i = 1 到 d - 1，设置 u^(i) = u^(i+1)。
- 5. 设置 u^(d) = x^(d) - x^(0)。
- 6. 沿方向 u^(d) 从 x^(d) 移动到线搜索最小值。如果该最小值小于 f(x^(0))，则将 x^(0) 设置为该新最小值的位置。
- 7. 转到 3。

## Algorithm 2.1: Generating conjugate directions by Powell's method

无需了解 f 的黑森矩阵（当然也无需了解梯度）。算法 2.1 描述了该过程。

经过 d 次迭代后，该过程得到一组完整的共轭方向，并能精确最小化二次型 (2.83)。

然而，Press, Teukolsky, Vetterling 和 Flannery (2007) 指出存在一个问题：在算法 2.1 的每次迭代中，用 x^(d) - x^(0) 替换掉 u^(0)，可能会导致一组线性相关的方向，这意味着最小值的搜索仅在 R^d 的子空间中进行，从而找不到真正的最小值。他们列出了几种防止这种情况的方法，其中最简单的是在算法每 d 次迭代后，将线搜索方向 u^(i) 重新初始化为基向量。

该算法在文件 Powell.hpp 中实现，如下所示

```cpp
template <class F, class retty, class linesearch> class GeneralPowell
```

在命名空间 quantfin::opt 中。linesearch 表示一维线搜索算法，通常由以下给出

```cpp
GeneralBrentLinesearch<F, retty>
```

但这可以被任何恰当定义 operator() 且类似于 GeneralBrentLinesearch 的类所替代。如前所述，F 表示函数 f(x) 并必须提供算子 (2.82)。GeneralPowell 的用法在网站上的文件 PowellDemo.cpp 中有演示。

在某些情况下，最小化问题 (2.77) 可能会施加额外的约束。与线性或二次优化不同，在一般非线性情况下，不存在真正的约束优化算法，即不存在在每个中间步骤都满足约束的算法。通常，人们会对任何约束违反行为施加数值惩罚，将此惩罚加到要最小化的函数值上。希望，这样可以在所有约束都满足的点上得到目标函数的最小值。

然而，在某些情况下，函数参数存在必须遵守的边界，以使函数值有定义。在此，可以使用函数参数的逻辑映射将一个函数

$$
f : (a, b) \to \mathbf{D}
$$

转换为一个等价函数 \(g(z)\)

$$
g : \mathbf{R} \to \mathbf{D}
$$

通过设置

$$
x = a + \frac{b - a}{1 + e^{-z}} \tag{2.86}
$$

$$
\Leftrightarrow z = \ln\left(\frac{x - a}{b - x}\right) \tag{2.87}
$$

并且 \(g(z) = f(x(z))\)。\(g\) 在 \(z_{\min} \in \mathbf{R}\) 处的最小值将对应于 \(f\) 在 \(x_{\min} = x(z_{\min}) \in [a, b]\) 处的最小值。同样的映射过程可以逐元素地应用于多维函数参数 \(x\)，前提是允许的 \(x\) 集合由一个超立方体给出。这意味着 \(x\) 的每个分量 \(x^{(i)}\) 的允许范围必须由一个区间 \((a_i, b_i)\) 给出，且与 \(x\) 的所有其他分量 \(x^{(j)}\)（\(i \neq j\)）无关。

更一般地，\(x\) 的允许范围可以由一个凸集 \(\mathbf{G}\) 给出，其中各个分量 \(x^{(i)}\) 的边界彼此不独立。在这种情况下，可以在每次线搜索中对 \(x\) 施加边界：假设 \(x_0 \in \mathbf{G}\)。进一步假设，给定搜索方向 \(\Delta x\)，存在一种方法可以确定 \(\underline{\lambda}\) 和 \(\overline{\lambda}\)，使得

$$
x_0 + \lambda \Delta x \in \mathbf{G} \quad \text{if} \quad \lambda \in (\underline{\lambda}, \overline{\lambda}) \quad x_0 + \lambda \Delta x \notin \mathbf{G} \quad \text{if} \quad \lambda \notin (\underline{\lambda}, \overline{\lambda}) \tag{2.88}
$$

注意，\(\underline{\lambda}\) 和 \(\overline{\lambda}\) 必须存在（尽管可能 \(\underline{\lambda} = -\infty\) 和/或 \(\overline{\lambda} = \infty\)），这是 \(\mathbf{G}\) 凸性的结果。然后我们可以将方向 \(\Delta x\) 的线搜索限制为求解

$$
\min_{\lambda \in (\underline{\lambda}, \overline{\lambda})} f(x_0 + \lambda \Delta x) \tag{2.89}
$$

如果 \(f(x_0 + \lambda \Delta x)\) 在 \((\underline{\lambda}, \overline{\lambda})\) 上是单调的，因此没有内部最小值，那么在稍微更严格的假设下，即用 (2.90) 替换 (2.88)：

$$
x_0 + \lambda \Delta x \in \mathbf{G} \text{ if and only if } \underline{\lambda} \le \lambda \le \overline{\lambda} \tag{2.90}
$$

我们可以设置线搜索在 \(\underline{\lambda}\) 或 \(\overline{\lambda}\) 处返回最小值，具体视情况而定。

此受约束的线搜索通过 `GeneralBrentLinesearch` 构造函数的一个可选参数实现，这是一个 Boost 函数对象

```cpp
boost::function<void (Array<realtype,1>&,
const Array<realtype,1>&,
double&,double&)> xset_bounds;
```
(2.91)

这表示一个函数，按此顺序将当前位置 \(x_0\)、搜索方向 \(\Delta x\) 作为输入参数，并将双精度数 \(\underline{\lambda}\) 和 \(\overline{\lambda}\) 的引用作为输出参数，即 `xset_bounds` 根据 \(x_0\) 和 \(\Delta x\) 计算 \(\underline{\lambda}\) 和 \(\overline{\lambda}\)。如果函数指针为 NULL（默认值），则不对 \(\lambda\) 施加边界。31

## 2.6 利率期限结构

### 2.6.1 固定收益术语

本节将介绍的术语的基本统一概念是零息债券，简称“零息债券”。

**Definition 2.1** 零息债券价格 \(B(t, T)\) 是时间\(^{32} t\) 时一份在时间 \(T\) 支付 1 货币单位的证券的价值。\(T\) 称为零息债券的到期日；\(T - t\) 是距到期的时间。

\(B(t, T)\) 也可以解释为一个*贴现因子*，即必须将时间 \(T\) 的确定收益乘以该因子，才能计算其在时间 \(t\) 的现值。虽然零息债券通常是虚构的，意味着这些证券很少存在流动市场，但它们是定义其余固定收益术语的基本构建块。在“同一价格定同一资产”这一常设假设下，即具有相同未来收益的证券必须具有相同的现值，零息债券可以被视为具有确定性收益的资产空间的标准向量基。例如，附息债券可以表示为零息债券的总和（或组合）：

**Definition 2.2** 附息债券 \(V(t, \mathbb{T}, k)\) 在每个付息日 \(T_i \in \mathbb{T}, 1 \le i < n\) 支付 \(k\)，并在债券到期日 \(T_n\) 支付 \(1 + k\)。集合 \(\mathbb{T} = \{T_0, T_1, \dots, T_n\}\)，其中所有 \(0 \le i \le n\) 都有 \(T_i > T_{i-1}\)，称为附息债券的期限结构。

进一步定义 \(\eta(t)\) 为期限结构中下一个日期的索引，即

$$
\eta(t) = \min\{0 < i \le n \mid t < T_i\}, \tag{2.92}
$$

附息债券在时间 \(t\) 的价值 \(V(t, \mathbb{T}, k)\) 可以通过分别计算每笔付款的现值得到；因此，附息债券的价格可以写为

$$
V(t, \mathbb{T}, k) = B(t, T_n) + k \sum_{i=\eta(t)}^n B(t, T_i). \tag{2.93}
$$

### Definition 2.3 根据利息的复利方式，利率定义如下：

- 单利或精算利率 \(r_a(t,T)\) 由\(^{33}\) 给出
  \[
  B(T,t) = (1 + (T-t)r_a(t,T))^{-1}.
  \]
- 有效收益率 \(y_e(t,T)\) 由以下给出
  \[
  B(T,t) = (1 + y_e(t,T))^{-(T-t)}.
  \]
- 连续复利收益率 \(y(t,T)\) 由以下给出
  \[
  B(T,t) = \exp\{-(T-t)y(t,T)\}.
  \]

因此，给定零息债券价格，上述每种利率都可以轻松计算，反之亦然。对于给定的时间 \(t\)，我们可以将*利率期限结构*（简称“期限结构”）表示为任意映射 \(T \rightarrow B(t,T)\)、\(T \rightarrow r_a(t,T)\)、\(T \rightarrow y_e(t,T)\) 或 \(T \rightarrow y(t,T)\)。

利率期限结构的理论模型中最常遇到的利率，是一个纯粹的数学构造：

### Definition 2.4 假设对数零息债券价格关于到期日连续可微。连续复利短期利率（或简称“短期利率”）\(r(t)\) 由以下给出

$$
r(t) = \lim_{T \searrow t} y(t,T) = - \frac{\partial \ln B(t,T)}{\partial T} \bigg|_{T=t}.
$$

与定义 2.3 中的利率不同，短期利率仅在立即开始的无穷小时间段内有效。理论上的*储蓄账户*正是根据这一利率定义的，它可以解释为在时间 0 时以一货币单位进行初始投资，并按短期利率持续再投资（“展期”）的价值：

### Definition 2.5 储蓄账户的价值 \(\beta(t,T)\) 由以下给出

$$
\beta(t,T) = \exp \left\{ \int_t^T r(s) ds \right\}.
$$

后续章节中另一个重要工具是*远期合约*：

### Definition 2.6 远期合约是买入（或分别卖出）资产 \(S(T)\) 在时间 \(T\) 的权利和义务，价格为远期价格 \(F(S,t,T)\)，该价格在时间 \(t\) 预先确定，使得合约在时间 \(t\) 的价值为零。

\(^{33}\) 注意，通常只有期限不超过一年的利率以这种方式报价。




## 命题 2.7
远期价格 $F(S, t, T)$ 由以下公式给出

$$F(S, t, T) = \frac{S(t)}{B(t, T)}$$

**证明：** 考虑以下策略：

| 时间 | t | T |
| :--- | :--- | :--- |
| 现金流 | $F(S, t, T)B(t, T)$ | $-F(S, t, T)$ |
| | $-S(t)$ | $S(T)$ |

在时间 $t$ 时，我们卖出 $F(S, t, T)$ 份零息债券 $B(t, T)$ 并买入资产 $S(t)$。当零息债券在 $T$ 到期时，我们需要支付 $F(S, t, T)$，而我们持有的资产价值为 $S(T)$。因此，在 $T$ 时，我们的头寸与做多远期合约（即承诺在 $T$ 以远期价格 $F(S, t, T)$ 买入资产）的头寸相同。因此，根据一价定律，如果签订远期合约在时间 $t$ 不产生支付义务，则我们策略的初始价值也必须为零，从而得到所提的恒等式。

远期利率或称远期利率，通过将 2.3 中的零息债券价格替换为远期债券价格 $B(t, T_2)/B(t, T_1)$ 来定义：

## 定义 2.8
根据利息的复利方式，远期利率定义如下：

- 单利或精算远期利率 $f_a(t, T_1, T_2)$ 由以下公式给出
  $$B(t, T_2)/B(t, T_1) = (1 + (T_2 - T_1)f_a(t, T_1, T_2))^{-1}.$$

- 有效远期收益率 $f_e(t, T_1, T_2)$ 由以下公式给出
  $$B(t, T_2)/B(t, T_1) = (1 + f_e(t, T_1, T_2))^{-(T_2 - T_1)}.$$

- 连续复利远期收益率 $f(t, T_1, T_2)$ 由以下公式给出
  $$B(t, T_2)/B(t, T_1) = \exp\{-(T_2 - T_1)f(t, T_1, T_2)\}.$$

远期利率 $f(t, T_1, T_2)$ 可解释为从 $T_1$ 到 $T_2$ 投资资金的利率，且该投资已在 $t$ 时商定。此外，如果对数零息债券价格是连续可微的，则有

## 定义 2.9
瞬时远期利率 $f(t, T)$ 由以下公式给出

$$f(t, T) = - \frac{\partial \ln B(t, u)}{\partial u} \bigg|_{u=T}$$

或者替代地

$$B(t, T) = \exp \left\{ - \int_t^T f(t, v) dv \right\}.$$

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_85_0.png)

注意，$f(t, t) = r(t)$，即连续复利短期利率。给定映射 \( T \to f(t, T) \)，我们得到利率期限结构的另一种替代表示。

通常，互换是一种交换一笔现金流与另一笔现金流的合约。与远期合约类似，互换通常设计为在启动时净现值为零。同样与远期合约类似，互换的价值可以用更基本的金融工具来表示。因此，互换和远期合约是衍生金融工具（简称衍生品）的简单示例。

标准型（plain vanilla）$^{34}$ 利率互换是一种合约，其中一方向另一方支付互换名义本金上的固定利息，并收到可变（“浮动”）利率作为回报。图 2.2 示意性地展示了这种现金流交换。例如，固定利息支付可以每半年支付一次，以当前六个月伦敦银行同业拆借利率（LIBOR）确定的可变支付为对价，LIBOR 是银行在同业市场提供资金利率的指数。固定利率，也称为互换收益率或互换利率，在合约开始时确定，使得互换的初始价值为零。为简化起见，我们将限制于期末结算的互换，即期末的“浮动”支付由该期初的可变利率确定。因此我们可以陈述

## 命题 2.10
设互换的名义本金为 1，固定支付 \(\ell(T_0, T)\) 在时间 \(T_i \in T, 0 < i \le n\) 发生，直至合约在 \(T_n\) 到期。那么，在 \(T_0\) 签订的互换的互换收益率 \(\ell(T_0, T)\) 必须等于按面值报价的附息债券的票面利率，即价格为 \(V(T_0, T, \ell(T_0, T)) = 1\)。

**证明：** 考虑支付固定利率 \(\ell(T_0, T)\) 并收取可变利息支付（例如三个月 LIBOR）的一方的头寸。请注意，我们的论证不取决于如何选择浮动利率；我们只需要可变利息支付按每个复利期的“市场利率”（我们以 LIBOR 为代理）进行调整。因此，如果浮动支付每六个月而非每三个月发生，我们将采用六个月 LIBOR 而非三个月 LIBOR。在时间 \(T_0\) 的合约开始时，设支付固定利率的一方也购买附息债券 \(V(T_0, \mathbb{T}, \ell(T_0, \mathbb{T}))\)。他们可以通过从债券收到的票息支付来履行互换合约中的义务，并在到期 \(T_n\) 时剩下名义本金 1 的偿还义务。此外，支付固定利率的一方从时间 \(T_0\) 借入一单位货币，直到收到来自互换的第一笔可变利息支付。他们可以使用这笔可变利息支付来支付贷款利息，并借入 1 以偿还本金。他们将这种“展期”策略一直持续到互换合约在 \(T_n\) 到期，此时剩余的一单位货币义务使用到期附息债券收到的金额来偿还。因此，来自互换、附息债券和展期策略在时间 \(T_0\) 之后的所有现金流相互抵消，因此在 \(T_0\) 时购买附息债券的现金流 \(-V(T_0, \mathbb{T}, \ell(T_0, \mathbb{T}))\) 和按可变利率借入的 +1 也必须加起来为零，从而得到所提的恒等式。

**注 2.11** 使用 (2.93)，互换利率可以用零息债券表示为

$$0 = (1 - B(T_0, T_n)) - \ell(T_0, \mathbb{T}) \sum_{i=1}^n (T_i - T_{i-1}) B(T_0, T_i)
\Leftrightarrow \ell(T_0, \mathbb{T}) = \frac{1 - B(T_0, T_n)}{\sum_{i=1}^N (T_i - T_{i-1}) B(T_0, T_i)} \tag{2.94}$$

求和

$$\sum_{i=1}^N (T_i - T_{i-1}) B(T_0, T_i)$$

通常称为基点现值（PVBP），因为它代表了互换利率 $\ell(T_0, \mathbb{T})$ 变动的美元价值。

远期起始互换是一种在某个时间 $t < T_0$（即第一个计息期 $[T_0, T_1]$ 开始之前）签订的互换。远期互换利率 $\ell(t, \mathbb{T})$ 在时间 $t$ 设定，使得合约的净现值为零。在这种情况下，(2.94) 变为

$$\ell(t, \mathbb{T}) = \frac{B(T_0, t_0) - B(T, t_n)}{\sum_{i=1}^N (T_i - T_{i-1}) B(t, T_i)} \tag{2.95}$$

### 2.6.2 期限结构插值

传统上，连续时间期限结构模型假设利率期限结构在某个时间范围$^{35}$内对连续的到期日给定，无论是以零息债券价格的形式，还是以收益率或瞬时远期利率的形式。这给任何试图在实践中应用这些模型的人带来两个问题：首先，零息债券价格或收益率在市场上通常无法直接观察，瞬时远期利率也是如此。其次，可用数据并不覆盖连续范围。相反，人们只能使用附息债券价格、互换收益率或利率期货，并为离散数据点之间的插值指定函数形式。

这就提出了插值规则应从哪个函数族中选择的问题。对这个问题的回答通常非常基于务实的考虑，即该问题与利率演变的任何模型完全分开处理。始终施加的唯一经济要求是，插值后的期限结构在某种意义上应与观察数据一致。如果只有少量数据点可用，例如在互换或期货市场中，通常要求与观察值完美拟合。在附息债券市场中，可用数据更多，但完美拟合要么不可能，要么会产生高度不稳定的结果。即使在应用任何插值规则之前，正如 Frachot (1994) 所指出的$^{36}$，不同债券的付息日通常不重合的事实增加了必须估计的零息债券价格的数量，同时降低了估计的精度。从数值角度来看，关系 (2.93) 隐含的零息债券价格线性方程组通常接近奇异性。因此，在这种情况下，采用包含误差项的统计模型来解释观察价格与理论价格的偏差，从而得到插值期限结构的最小二乘估计。

出于简单性和稳健性的务实考虑，线性插值经常被应用，无论是对收益率、零息债券价格还是对数零息债券价格。给定零息债券价格 $B(t, T_1)$ 和 $B(t, T_2)$，通过对数线性插值，对于 $T_1 \le T_i \le T_2$ 我们有

$$\ln B(t, T_i) = \ln B(t, T_1) + \frac{T_i - T_1}{T_2 - T_1} \ln \left( \frac{B(t, T_2)}{B(t, T_1)} \right), \quad (2.96)$$

这意味着瞬时远期利率为

$$-\frac{\partial \ln B(t, u)}{\partial u} \bigg|_{u=T_i} = \frac{\ln B(t, T_1) - \ln B(t, T_2)}{T_2 - T_1}$$

对于所有 $T_i \in [T_1; T_2]$ 均为常数。





![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_88_0.png)

## 图 2.3 插值瞬时远期利率

相反，对连续复利收益率进行线性插值可得

```
\( y(t, T_1) = \left( 1 - \frac{T_i - T_1}{T_2 - T_1} \right) y(t, T_1) + \frac{T_i - T_1}{T_2 - T_1} y(t, T_2) \quad (2.97) \)
\(\Leftrightarrow \ln B(t, T_1) = \left( 1 - \frac{T_i - T_1}{T_2 - T_1} \right) \frac{T_i \ln B(t, T_i)}{T_2 - T_1} + \frac{T_i - T_1}{T_2 - T_1} \frac{T_i \ln B(t, T_2)}{T_2}\)
```

这导致关于 \( T_i \) 线性的瞬时远期利率：

```
\( - \frac{\partial}{\partial u} \ln B(t, u) \Big|_{u=T_i} = - \frac{\ln B(t, T_1)}{T_1} + \frac{2T_i - T_1}{T_2 - T_1} \left( \frac{\ln B(t, T_1)}{T_1} - \frac{\ln B(t, T_2)}{T_2} \right). \)
```

上述结果在图 2.3 中得到验证。1、2、3、4 和 5 年期的零息债券价格被外生设定。两种方法都会导致区间边界处的远期利率不连续，这一事实与大多数期限结构模型难以调和。

McCulloch (1971, 1975) 和 Vasicek 与 Fong (1982) 分别提出了使用多项式样条和指数样条的更复杂的期限结构插值方法。前一种方法源于魏尔斯特拉斯定理（Weierstrass Theorem），该定理指出，在某个区间上，连续函数可以由定义在同一区间上的多项式以任意精度逼近。然而，使用高次多项式会导致在较大范围内可能剧烈波动的逼近。这可以通过使用分段定义为低次多项式的逼近函数来解决，这类分段定义的函数称为样条37。样条方法同样可用于对互换收益率进行完美拟合，或从更大的零息债券价格数据集中估计期限结构，在完美拟合与最小二乘估计之间的选择取决于可用数据点数与自由参数数量的对比。McCulloch (1971) 使用二次样条函数从美国国债和公司债券发行中估计零息债券价格，而在 McCulloch (1975) 中，他采用了一种构造方式，使得样条函数值、一阶和二阶导数在子区间边界处相等。因此，远期利率是连续可微的。

正如 Shea (1985) 所指出的，使用多项式样条逼近利率期限结构的主要缺点在于，它们“通常会得出不稳定、波动剧烈，并且常常漂移到非常大甚至负值的远期利率结构估计”。38 相比之下，Vasicek 和 Fong (1982) 断言，他们使用分段指数函数的插值方法“对于长期期限具有理想的渐近性质，并且既表现出足够的灵活性来拟合期限结构的各种形状，又表现出足够的稳健性来产生稳定的远期利率曲线”。39 他们的方法基于贴现函数主要是指数衰减的假设，因此指数样条应比多项式提供更好的拟合。然而，正如 Shea (1985) 所观察到的，在构建样条时，我们关注的是对某个（可能是指数的）函数进行局部多项式逼近，因此 Vasicek 和 Fong 支持指数样条而非多项式样条的论点并不像表面上看起来那样有分量，特别是考虑到 Shea 的结果表明指数样条表现出与多项式相同的不稳定性。这导致 Shea (1985) 建议出于计算简单性的原因使用多项式。

Adams 和 van Deventer (1994) 关注的要求是：除了对观测数据给出良好的拟合外，插值方法还应产生尽可能平滑的远期利率曲线。因此，他们通过要求最大平滑度，扩展了 McCulloch 的以及 Vasicek/Fong 的样条方法，最大平滑度由数学上严格的最小化准则形式化：

```
\int_0^T (f''(0,s))^2 ds
```

其中双素数表示瞬时远期利率对期限的二阶导数。这是工程应用中常用的平滑性数学定义。40 下面的定理，

37 关于利率期限结构样条逼近的分析，参见 Shea (1984)。
38 参见 Shea (1985)，第 320 页。他在 Shea (1984) 中给出了支持该说法的示例。
39 Vasicek 和 Fong (1982)，第 340 页。
40 Adams 和 van Deventer (1994) 指出，最平滑期限结构问题的解取决于所采用的特定平滑度准则。他们还给出了一种对远期利率曲线旋转不变的替代平滑度度量。

该定理归因于 Oldrich Vasicek，给出了所有对一组观测到的零息债券价格进行插值的函数形式中具有最大平滑度的期限结构。

## 定理 2.12 (Vasicek)

满足最大平滑度准则的瞬时远期利率期限结构 \(f(0, t), 0 \le t \le T\)，

\(\min \int_0^T (f''(0, s))^2 ds\)

同时拟合期限为 \(t_1, t_2, \cdots, t_m\) 的零息债券观测价格 \(B(0, t_1), B(0, t_2), \cdots, B(0, t_m)\) 是一个无立方项的四阶样条，给出如下

\(f(0, t) = c_i t^4 + b_i t + a_i \quad \text{for} \quad t_{i-1} \le t < t_i, \quad \text{with} \quad i = 1, 2, \cdots, m+1 \quad \text{where} \quad 0 = t_0 < t_1 < \cdots < t_m < t_{m+1} = T.\)

系数 \(a_i, b_i, c_i, i = 1, 2, \cdots, m+1\) 满足以下方程

\(c_i t_i^4 + b_i t_i + a_i = c_{i+1} t_i^4 + b_{i+1} t_i + a_{i+1}, \quad i = 1, 2, \cdots, m\)
\(4 c_i t_i^3 + b_i = 4 c_{i+1} t_i^3 + b_{i+1}, \quad i = 1, 2, \cdots, m\)

\(\frac{1}{5} c_i (t_i^5 - t_{i-1}^5) + \frac{1}{2} b_i (t_i^2 - t_{i-1}^2) + a_i (t_i - t_{i-1}) = - \log \left( \frac{B(0, t_i)}{B(0, t_{i-1})} \right), \quad i = 1, 2, \cdots, m \quad (2.98)\)

和

\(c_{m+1} = 0\)

证明：参见 Adams 和 van Deventer (1994)。\(\square\)

如果施加额外要求，即远期利率曲线在时间水平处的导数为零

\(f'(0, T) = 0 \Leftrightarrow b_{m+1} = 0,\)

这在考虑期限结构渐近行为的常规智慧下是合理的，并且将短期利率固定为某个已知值，从而得到

\(a_1 = r(0).\)

那么插值函数的系数将被唯一确定。否则，可以使用最小化问题产生的一阶条件来覆盖剩余的自由度。41 无论如何，给定零息债券价格后，系数是通过求解线性方程组来计算的。

然而，如前所述，零息债券的市场价格通常不可用。要应用给定互换收益率 \(\ell(0, t_i)\) 的插值方法，

41 参见 Adams 和 van Deventer (1994)，第 55-56 页。

我们必须用42替换条件 (2.98)

1 = \exp \left\{ - \int_0^{t_i} f(0,s) ds + \sum_{j=1}^i \ell(0,t_i) \cdot \exp \left\{ - \int_0^{t_j} f(0,s) ds \right\} \right\},

i = 1, 2, \cdots, m (2.99)

在这种情况下，确定系数涉及一个必须数值求解的定点问题。

### 2.6.3 实现利率期限结构

在前面的章节中，我们已经看到，利率期限结构最基本的表示是一组零息债券价格，主要的实现决策是如何在零息债券之间进行插值。所有人们期望能够对表示利率期限结构的对象执行的操作，都可以在给定抽象基类 TermStructure 的前提下实现，该类确定了所有期限结构共有的接口（即公共成员函数），并实现了无需明确了解插值方案即可实现的一切内容。插值方案本身在派生类中实现。TermStructure 只包含一个纯虚函数，

```
virtual double operator()( double t ) const = 0; (2.100)
```

期限结构在内部由两个受保护的成员变量表示

```
Array <double,1> T;
Array <double,1> B; (2.101)
```

表示一组期限及其相关的零息债券价格（标面金额归一化为单位）。请注意，B(0) 始终设置为 1，因此如果 T(0) 对应于"今天"之后的日期，则数组 B 中的价格实际上是时间 T(0) 的远期零息债券价格。大多数成员函数都简单明了，不言自明。例如，

```
double swap( const Array <double,1>& tenor ) const; (2.102)
```

根据第 2.6.1 节中的公式 (2.95)，从（可能已插值的）零息债券价格计算（远期）互换利率，其中 tenor 包含定义互换期限的时间（以年为单位的小数）t0, t1, ..., tn（即互换在时间 ti，1 <= i <= n 处为计提期 [ti-1, ti] 追偿支付）。清单 2.13 列出了用于访问由 TermStructure 给出的利率和贴现因子的成员函数。





### 2.6.4 将期限结构拟合到市场

### 列表 2.13：用于访问 TermStructure 中信息的成员函数

```cpp
class TermStructure : public QFNestedVisitable {
public:
/** The maturity t, time T(0) forward zero coupon bond price. */
virtual double operator()(double t) const = 0;
/** Continuously compounded forward yields for the accrual periods
defined by the Array of dates xt. */
Array<double,1> ccfwd(Array<double,1> xt) const;
// Get all delta-compounded forward rates for tenor structure xt.
Array<double,1> simple_rate(const Array<double,1>& xt, double delta)
const;
/** Get the delta-compounded forward rate, observed today,
for the forward date xt. */
double simple_rate(double xt,double delta) const;
/** Get all co-terminal delta-compounded forward swap rates */
Array<double,1> swaps(const Array<double,1>& xt,double delta)
const;
/** Get forward swap rate, valid today. */
double swap(double To, // <== Start date of the forward swap.
int n, // <== Length of the swap in delta periods.
double delta // <== Length of time between two payments.
) const;
/** Get forward swap rate, valid today, for a given tenor. */
double swap(const Array<double,1>& yk tenor // <== Swap tenor structure
);
};
```

从 TermStructure 派生的最简单具体类是 FlatTermStructure 类，其构造函数为

```
FlatTermStructure(double lvl,
double zero,
double horizon);
```

其中 lvl 是连续复利利率的平坦水平，tzero 是起点，horizon 是到期时间线的终点。该类主要用于测试目的。更实用的期限结构类按其拟合市场的方式进行分类，这将在下一节中讨论。

给定利率期限结构，可以计算任何确定性现金流（即一组在已知未来日期的已知未来付款）的现值。反之，可以将利率期限结构拟合到给定的确定性现金流市场价值集合。这总可以近似完成（例如，以最小二乘意义），并且如果给定现金流集合中没有冗余，也可以精确完成，即没有任何现金流可以表示为其他现金流的线性组合。

确定性现金流在 DeterministicCashflow 类中实现。其构造函数为

```
DeterministicCashflow(const Array<double,1>& timeline,
 const Array<double,1>& cashflow,
 double marketval)
```

其中 timeline 是付款时间数组，cashflow 包含相应的付款金额，而 marketval 是现金流的给定市场价值。因此，要创建一个表示三年期票面利率为 4%、面值为 1 的票息债券且市场价值为面值的 DeterministicCashflow 实例，请设置

```
Array<double,1> timeline(3),cashflow(3);
timeline = 1.0, 2.0, 3.0;
cashflow = 0.04, 0.04, 1.04;
DeterministicCashflow couponbond(timeline,cashflow,1.0);
```

DeterministicCashflow 提供以下成员函数

```
double market_value() const;
void set_market_value(double v);
```

分别用于读取和修改现金流的市场价值，以及成员函数

```
double NPV(const TermStructure& ts) const;
```

用于在给定期限结构 ts 的情况下计算现金流的现值。因此，以下语句序列将票息债券的市场价值设置为与连续复利为 6% 的平坦期限结构一致的价格：

```
FlatTermStructure ts(0.06,0,0,0,10.0);
couponbond.set_market_value(couponbond.NPV(ts));
```

请注意，将期限结构近似拟合到给定的确定性现金流市场价值集合（例如，票息债券价格或市场利率）可以在 TermStructure 类级别以非常通用的方式实现，尽管不一定非常高效。这是在成员函数中完成的

```
virtual void
 approximate_fit(std::vector<DeterministicCashflow>
                  cashflows,
                  double eps = 1E-09);
```

在文件 TermStructure.cpp 中实现。近似拟合是通过最小化市场价值与现金流净现值之间的平方差之和来实现的，后者使用 TermStructure 进行贴现计算。该目标函数作为私有嵌套类 TermStructure::fit_func 实现，然后将其输入 GeneralPowell 多维优化模板。该方法极其灵活，可以拟合任意数量的现金流，并在可能时实现精确拟合（或在精确拟合不唯一时实现可能的精确拟合之一）。因此，在图 2.4 的类层次结构中的任何派生类中都无需重写此虚拟成员函数。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_94_0.png)

图 2.4 TermStructure 类层次结构

但是，给定特定的插值方案知识时，可用高效的校准方法，尤其是在可能实现精确拟合时。对于基本插值方案，44 该方案仅使用 B(Ti) 和 B(Ti+1) 计算 Ti < T < Ti+1 的 B(t, T)，可以通过引导技术实现精确拟合，首先将最短的零息债券 B(t, Ti) 拟合到最短现金流的市场价值，然后将 B(t, T2)（给定 B(t, Ti)）拟合到第二短的现金流，以此类推。这在每个步骤中只需要一维根搜索：在第 i 步中，第 i 个现金流中在 Ti+1 或之前发生的所有未来付款基于（现在已给出的）贴现因子 B(t, T0) = 1、B(t, Ti)、...、B(t, Ti-1) 及其之间的插值进行贴现。因此，任务是找到一个 B(t, T)，使得第 i 个现金流中在 Ti-1 和 Ti 之间发生的付款，在由 B(t, Ti) 和任何所需的插值贴现因子贴现后，使现金流的总净现值等于其市场价值。这是作为成员函数实现的

```
void bootstrap(std::vector<DeterministicCashflow>
               cashflows,
               double eps = 1E-12);
```

在 TSBootstrap 中，这是适用于此拟合方法的所有期限结构的抽象基类。

在最大平滑度插值的情况下，实现在 TSMaxSmooth 中，获得精确拟合稍微复杂一些。在构造函数中将样条系数拟合到零息债券价格

```
TSMaxSmooth(const Array<double,1>& xT, // Time line.
            const Array<double,1>& xB, //< ZCB prices.
            double xrzero //< Initial short rate.
            );
```

需要求解定理 2.12 给出的线性方程组，可以使用 CLAPACK 实现。对于一组更任意现金流的市场价值的精确拟合，必须求解一组非线性方程。为了推导这些方程，请注意，在定理 2.12 中设置 \(b_{m+1} = 0\) 和 \(c_{m+1} = 0\) 后，可以通过将 \(b_i, c_i, i = 1, 2, ..., m+1\) 表示为 \(a_i, i = 1, 2, ..., m+1\) 的函数来消除这些变量。此外，设置 \(a_1 = r(0)\)，即初始连续复利短期利率。然后，每个零息债券价格，进而任何现金流的净现值，都可以计算为变量 \(a_i, i = 2, ..., m+1\) 的非线性函数。给定 \(m\) 个不同现金流的市场价值，可以使用 `NewtonRaphson` 模板找到 \(a_i\)。

请注意，在每个将 `TermStructure` 精确拟合到一组现金流市场价值的情况下，构成期限结构内部表示的零息债券的到期时间线必须从现金流的结束日期构建，即如果现金流按从短到长排序，则 T(1) 将是第一个现金流的最后付款日期，以此类推。（T(0) 将是代表“今天”的时间，因此通常 T(0) = 0。）

44 例如，零息债券价格的对数线性插值（2.96）或连续复利收益率的线性插值（2.97）。





# 期权定价的格点模型

格点方法是定价衍生金融工具最常见且历史最悠久的方法之一，可追溯至 Cox、Ross 和 Rubinstein (1979) 的开创性工作，他们引入了用于期权定价的二叉树格点模型$^1$。几乎所有基于套利论证的定价基本结果都可以在此模型中说明，而格点模型本身也是一种有效的数值方法。

本章将考虑两大类模型：针对单一标的资产的二叉树模型以及利率期限结构模型。将讨论在这些模型中对标准和异国衍生品的定价。连接所有格点模型的共同概念将在 C++ 实现中体现，并且其中许多概念将在第 5 章介绍的有限差分方案中再次出现。

## 3.1 基于套利的定价基本概念

### 3.1.1 一个简单示例

请参考图 3.1。假设今天澳元兑换 50 美元美分。假设澳大利亚和美国的一年期利率分别为 4% 和 5%。假设我们知道，一年后一美元将价值 2.20 澳元或 1.80 澳元，两种结果的可能性相等。

一年后以 200 澳元购买 100 美元的期权今天的价值是多少？这个问题可以通过一个简单的对冲论证来回答。

通过在时间 \(t_0\) 时持有 \(\phi_1\) 澳元和 \(\phi_2\) 美元的头寸，我们可以复制时间 \(t_1\) 的期权收益，选择 \(\phi_1\) 和 \(\phi_2\) 的方式使得无论汇率上涨还是下跌，时间 \(t_1\) 的头寸价值都与期权收益相匹配。因此我们需要：

```
1.04\phi_1 + 2.31\phi_2 = 20
1.04\phi_1 + 1.89\phi_2 = 0

\Rightarrow
\phi_1 = -\frac{4500}{52} \quad \phi_2 = \frac{1000}{21}
```

即以 4% 借入 \(\phi_1\) 澳元，并以 5% 投资 \(\phi_2\) 美元。

$^1$ 此类模型常常（有些误导性地）被称为二叉树模型。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_98_0.png)

图 3.1 澳大利亚视角

复制组合的初始价值为

\(\phi_1 + 2\phi_2 = 8.69963\)

这也必须是期权的价格，因为否则就会存在套利机会，即无风险获利的机会：

- 如果期权交易价格高于此值，我们可以通过卖出期权并做多复制组合来获得无风险利润。
- 如果期权交易价格低于此值，我们可以通过买入期权并做空复制组合来获得无风险利润。

请注意，任何时间 \(t_1\) 的收益都可以以这种方式定价。特别是，我们可以定义

**定义 3.1** 状态价格是明天仅在世界某一状态下支付一美元的今天价值。具有此类收益的资产也被称为 Arrow/Debreu 证券，以 Arrow (1964) 和 Debreu (1959) 命名。

由于期权在“上涨”状态下支付 20 美元，在“下跌”状态下不支付，且价值为 8.69963，因此“上涨”状态的状态价格 \(\pi_{up}\) 必须为

\(\pi_{up} = \frac{8.69963}{20} = 0.434982\)

或者，可以通过构建一个在“上涨”状态下支付 1 美元、在“下跌”状态下不支付的组合来推导此值。

要计算“下跌”状态的状态价格，请考虑以下情况。如果我们在“上涨”状态下有一美元，在“下跌”状态下也有一美元，那么在时间 \(t_1\) 我们确定拥有一美元。这在时间 \(t_0\) 的价值必须等于

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_99_0.png)

图 3.2 看跌期权收益

贴现因子：

\(\pi_{up} + \pi_{down} = \frac{1}{1.04} \Rightarrow \pi_{down} = 0.526557\)

或者，可以通过构建一个在“下跌”状态下支付 1 美元、在“上涨”状态下不支付的组合来推导此值。

给定状态价格，我们可以轻松定价其他或有收益。例如，在时间 \(t_1\) 以 200 澳元卖出 100 美元的期权价值是多少（图 3.2）？使用先前计算的状态价格，我们得到 \(0 \cdot \pi_{up} + 20 \cdot \pi_{down} = 10.5311\)

由于 Arrow/Debreu 证券的收益在一种状态下为正、在所有其他状态下为零，为了避免套利，状态价格必须始终为正。此外，我们已经指出它们的和等于贴现因子。如果我们通过除以贴现因子来归一化状态价格，

\(p_{up} = \frac{\pi_{up}}{\pi_{up} + \pi_{down}} = 0.452381 \quad p_{down} = \frac{\pi_{down}}{\pi_{up} + \pi_{down}} = 0.547619\)

看涨期权的价值可以计算为

\(8.69963 = \frac{1}{1.04}(p_{up} \cdot 20 + p_{down} \cdot 0)\)

这样归一化状态价格得到的数字可以解释为概率（它们介于零和一之间，且和为一），并且任何时间 \(t_1\) 收益的时间 \(t_0\) 价值必须等于在这些概率下的贴现预期收益。

然而，这种关系不仅适用于衍生品；相反，

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_100_0.png)

图 3.3 美国视角

任何资产的当前价值必须等于其贴现预期收益。例如，100 美元的当前价值为

$$200 = \frac{1}{1.04}(p_{up} \cdot 231 + p_{down} \cdot 189)$$

通过贴现预期收益来定价资产在效用理论意义上被认为是风险中性的。² 这导致以下

### 定义 3.2 归一化的状态价格称为风险中性概率。

重要的是要注意，风险中性概率由市场价格决定，而非由事件发生的“现实世界”概率决定。它们被称为“风险中性概率”仅是因为这些是风险中性投资者（如果存在的话）必须用来计算期望以得出无套利价格的概率。然而，无套利价格不需要风险中性来证明；无风险获利的论证要基本和有说服力得多。特别是，请回顾，“现实世界”概率和投资者的偏好都未纳入期权价格的计算。

现在让我们从美国视角考虑前面的示例。那么，看涨期权变成了看跌期权，以美元表示的收益为

² 相比之下，风险厌恶投资者会将风险收益估值低于其贴现预期值。然而，请注意，风险中性和风险厌恶的概念是指根据投资者假设的某些主观概率，或事件发生的客观“现实世界”概率计算的期望——而不是通过归一化状态价格得出的人为概率。

在图 3.3 中。那么，在 \(t_1\) 以 100 美元卖出 200 澳元的期权在 \(t_0\) 的价值是多少？

与之前一样，通过持有 \(\phi_1\) 澳元和 \(\phi_2\) 美元的头寸，我们可以复制该期权。

```
0.4727\phi_1 + 1.05\phi_2 = 100 - 200 \cdot 0.4545 = 9.09
0.5778\phi_1 + 1.05\phi_2 = 0
\Rightarrow \phi_1 = -\frac{4500}{52} \quad \phi_2 = \frac{1000}{21}
```

澳元和美元的头寸与从澳大利亚视角复制期权时相同。复制组合的初始价值为

```
0.5\phi_1 + \phi_2 = 4.34982 \text{ USD} = 8.69963 \text{ AUD}
```

因此，不出所料，无论我们采取哪种视角，期权的价值都是相同的。

然而，美元状态价格为

```
\tilde{\pi}_{\text{up}} = \frac{4.34982}{9.09} = 0.478480
\tilde{\pi}_{\text{down}} = \frac{1}{1.05} - \tilde{\pi}_{\text{up}} = 0.473901
```

而风险中性概率为

```
\tilde{p}_{\text{up}} = 1.05 \cdot \tilde{\pi}_{\text{up}} = 0.502404 \quad \tilde{p}_{\text{down}} = 1.05 \cdot \tilde{\pi}_{\text{down}} = 0.497596
```

因此，美元风险中性概率与澳元风险中性概率不同。这是因为风险中性概率与我们用来衡量价值的资产相关联：对于澳元，该资产是澳元货币市场账户，在 \(t_0\) 时价值 1 澳元，在 \(t_1\) 时价值 1.04 澳元，或在 \(t_0\) 时价值 0.50 美元，在 \(t_1\) 时价值 0.4727 美元或 0.5778 美元。对于美元，该资产是美元货币市场账户，在 \(t_0\) 时价值 1 美元，在 \(t_1\) 时价值 1.05 美元，或在 \(t_0\) 时价值 2 澳元，在 \(t_1\) 时价值 2.31 澳元或 1.89 澳元。

我们选择用来衡量价值的资产称为计价资产。在与特定计价资产相关联的风险中性概率下，所有资产的当前价值由各自收益的期望值给出，并由计价资产贴现。任何具有严格正收益的资产都是有效的计价资产。然而，通常在未明确提及计价资产的情况下谈论风险中性概率时，默认计价资产是本币储蓄账户。

### 3.1.2 一般单期情况

假设现在在时间 \(t_1\) 有 \(N\) 种可能的世界状态。此外，假设市场上有 \(M\) 种不同的资产，用 \(S_{ij}\) 表示第 i 种资产在状态 j 下的时间 \(t_1\) 价格，用 \(S_i\) 表示第 i 种资产的时间 \(t_0\) 价格。用 \(\phi = \{\phi^{(1)}, \dots, \phi^{(M)}\}\) 表示这些资产的一个组合，



where \(\phi^{(i)}\) 是投资组合中资产 \(i\) 的单位数量。投资组合在时间 \(t_0\) 的价值则由

\(\displaystyle V_0(\phi) = \sum_{i=1}^M \phi^{(i)} S_i\)

给出，其在状态 \(j\) 下时间 \(t_1\) 的价值 \(V_j(\phi)\) 为

\(\displaystyle V_j(\phi) = \sum_{i=1}^M \phi^{(i)} S_{ij}\)

在此设定下，我们可以陈述

## 定义 3.3 套利机会是一个投资组合 \(\phi \in \mathbb{R}^M\)，使得

\(\displaystyle V_0(\phi) < 0 \quad \text{且，对于所有状态 } j \quad V_j(\phi) \ge 0 \quad (3.1)\)

(3.1) 有时被称为强套利，而弱套利则是一个投资组合 \(\phi\)，使得

\(\displaystyle V_0(\phi) \le 0 \quad \text{且，对于所有状态 } j \quad V_j(\phi) \ge 0 \quad (3.2)\)

并且至少存在一个状态 \(j\) 使得 \(V_j(\phi) > 0\)。

在以下内容中，不失一般性，我们将取 \(S_1\) 作为计价资产。

## 定理 3.4 不存在套利等价于存在风险中性概率测度。

证明：为了表明存在风险中性概率测度意味着不存在套利，令 \(p_j\) 表示状态 \(j\) 的风险中性概率。那么任何投资组合 \(\phi\) 在时间 \(t_0\) 的价值由其折现预期收益给出，即

\(\displaystyle \frac{V_0(\phi)}{S_1} = \sum_{j=1}^N p_j \sum_{i=1}^M \phi^{(i)} \frac{S_{ij}}{S_1} = \sum_{j=1}^N p_j \frac{V_j(\phi)}{S_{1j}}\)

如果对于所有 \(j\) 都有 \(V_j(\phi) \ge 0\)，则这意味着 \(V_0(\phi) \ge 0\)，因为 \(p_j \ge 0\)。因此不存在强套利机会。如果此外所有状态都有正概率（\(p_j > 0\)），则不存在弱套利机会。

为了表明不存在套利意味着存在风险中性概率测度，我们需要以下

## 引理 3.5 (Minkowski/Farkas-引理) 设 \(S\) 为一个实 \(M \times N\) 矩阵，\(\mathcal{A} = \{ \phi \in \mathbb{R}^M | S^\top \phi \ge 0 \}\)。那么存在一个向量 \(\lambda \in \mathbb{R}^M\)，使得

\(\displaystyle \lambda^\top \phi \ge 0 \quad \forall \phi \in \mathcal{A}, \quad (3.3)\)

当且仅当存在一个非负向量 \(\pi \in \mathbb{R}^N\)，使得

\(\lambda^\top = \pi^\top S^\top. \quad (3.4)\)

在定理 3.4 的当前设定中，\(S\) 是资产未来收益的矩阵，即

\[
S = \begin{pmatrix} S_{11} & S_{12} & \cdots & S_{1N} \\ S_{21} & S_{22} & \cdots & S_{2N} \\ \vdots & \vdots & \ddots & \vdots \\ S_{M1} & S_{M2} & \cdots & S_{MN} \end{pmatrix}
\]

因此 \(\mathcal{A}\) 可以解释为所有具有非负收益的投资组合的集合。不存在套利则要求存在一个价格向量 \(\lambda\)（其中 \(\lambda_i = S_i\) 是第 \(i\) 个资产在时间 \(t_0\) 的价格），使得

\(\lambda^\top \phi \ge 0 \quad \forall \phi \in \mathcal{A},\)

引理 3.5 则意味着存在一个非负向量 \(\pi\) 满足 (3.4)，它可以解释为状态价格向量。如第 3.1.1 节所示对状态价格进行归一化，我们得到一个风险中性概率测度，即

\(p_j = \frac{\pi_j}{\sum_{j=1}^N \pi_j}\)

## 定义 3.6

- 收益向量 \(Z = \{Z_1, \dots, Z_N\}\) 称为可实现，如果存在一个投资组合 \(\phi\)，使得对于所有状态 \(j\)，\(V_j(\phi) = Z_j\)。
- 该投资组合称为收益 \(Z\) 的复制投资组合（或对冲投资组合）。
- 如果第 \(i\) 个资产的收益可以由剩余资产的投资组合复制，则第 \(i\) 个资产称为冗余资产。
- 如果所有可能的收益 \(Z \in \mathbb{R}^N\) 都可实现，则市场是完备的。

显然，要使市场完备，必须有 \(M \ge N\)。如果没有冗余证券，则 \(M \le N\)。

## 示例 3.7

套利机会？考虑图 3.4 中的三个价格过程。注意第一个资产显然是无风险的，利率为零，因此在此情况下状态价格与风险中性概率相同。三个资产中的任意两个都能使市场完备，我们可以使用任意两个资产来推导状态价格。使用第一个和第二个资产，我们有

\(100\phi_1 + 75\phi_2 = 1\)
\(100\phi_1 + 25\phi_2 = 0\)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_104_0.png)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_104_1.png)

图 3.4 套利机会？

图 3.5 不完整的市场

这给出

\(\Rightarrow \quad \phi_1 = -0.005 \quad \phi_2 = 0.02\)
\(\Rightarrow \quad p_{up} = \pi_{up} = 100\phi_1 + 50\phi_2 = 0.5\)
\(\Rightarrow \quad p_{down} = 0.5\)

然而，第三个资产的当前价值不等于其折现预期未来价值：

\(80 \neq 40p_{up} + 160p_{down} = 100\)

因此，我们可以通过 *买入* 第三个资产并 *做空* 复制投资组合来获得无风险利润，其可通过以下方式计算

\(100\phi_1 + 75\phi_2 = 40\)
\(100\phi_1 + 25\phi_2 = 160\)

得到

\(\Rightarrow \quad \phi_1 = 2.2 \quad \phi_2 = -2.4\)

很容易验证，如果我们买入一单位第三个资产，卖出 2.2 单位第一个资产并买入 2.4 单位第二个资产，所有未来收益都会抵消，我们将立即获得 20 的套利利润。

请注意，在此示例中，不存在风险中性概率测度，因为使用三个资产价格过程中的任意两个推导出的任何概率测度都将与剩余资产的价格过程不一致。

## 示例 3.8 *一个不完整的市场。*

考虑图 3.5 中的两个价格过程。试图通过复制来定价第二个资产上行权价为 80 的看涨期权，导致以下方程组

\(100\phi_1 + 150\phi_2 = 70\)
\(100\phi_1 + 100\phi_2 = 20\)
\(100\phi_1 + 50\phi_2 = 0\)

该方程组无解，因此期权无法复制且市场不完备。

一组有效的风险中性概率（将第一个资产作为计价资产）将是

\(p_1 = \frac{1}{3} \quad p_2 = \frac{1}{3} \quad p_3 = \frac{1}{3}\)

因为这确保了所有资产在时间 \(t_0\) 的价值等于其折现预期收益。然而，任何满足

\(100 = 100(p_1 + p_2 + p_3) \quad (3.5)\)
\(100 = 150p_1 + 100p_2 + 50p_3 \quad (3.6)\)

的 \(p_1, p_2, p_3\) 集合也将构成一个有效的风险中性概率测度，例如，\(p_1 = \frac{1}{7}, p_2 = \frac{1}{7}, p_3 = \frac{1}{2}\)。在此情况下，存在无限多个风险中性概率测度和一系列无套利期权价格——风险中性概率仅在市场完备时才是唯一的。

为了确定期权的无套利价格边界，我们用其中一个变量（例如 \(p_1\)）来求解方程 (3.5)-(3.6)：

\(p_3 = p_1 \quad p_2 = 1 - 2p_1\)

那么期权价格必须满足

\(C = 70p_1 + 20p_2 + 0p_3\)
\(= 70p_1 + 20(1 - 2p_1) = 20 + 30p_1 \quad (3.7)\)

因此，当 \(p_1 = 0\) 时，我们有最小无套利价格 20；当 \(p_1 = 1\) 时，最大无套利价格为 50。

如果期权价格超出这些边界，则存在套利机会。假设期权价格为 10，即期权过便宜。因此，我们可以通过买入期权并在两个原始资产中建立对冲头寸来获得无风险利润。为了制定套利策略，将 \(C = 10\) 代入 (3.7)，得到 \(p_1 = p_3 = -1/3\)。由于状态 1 和 3 的风险中性概率（因此也是状态价格）为负，任何在这些状态上具有正收益（在状态 2 中为零）的投资组合都代表一个套利机会。令 \(\phi_3\) 表示期权中的头寸，并求解

\(100\phi_1 + 150\phi_2 + 70\phi_3 = 1\)
\(100\phi_1 + 100\phi_2 + 20\phi_3 = 0\)
\(100\phi_1 + 50\phi_2 + 0\phi_3 = 1\)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_106_0.png)

图 3.6 一期二叉树模型

得到

\(\phi_1 = \frac{1}{30} \quad \phi_2 = -\frac{7}{150} \quad \phi_3 = \frac{1}{15}\)

该投资组合具有非负的未来收益，初始价格为

\(100\phi_1 + 100\phi_2 + 10\phi_3 = -\frac{2}{3}\)

即，建立该投资组合将立即产生 0.67 的无风险利润。

## 3.2 二叉树模型中的对冲与无套利定价

### 3.2.1 一期情况

图 3.6 显示了一个典型的一期二叉树模型。风险资产的初始值为 \(S\)，它可以以乘数因子 \(u\) 上涨或以因子 \(d\) 下跌。无风险资产由累积因子 \(R\) 表示，其中 \(R = 1 + r\) 当 \(r\) 为采用单利的无风险利率时。

期权的定价采用与第 3.1 节相同的对冲论证。考虑一个在“上涨”状态下支付 \(f_{up}\)、在“下跌”状态下支付 \(f_{down}\) 的衍生品。复制投资组合 \((\phi_1, \phi_2)\) 由以下方程确定

\(\phi_1 u S + \phi_2 R = f_{up}\)
\(\phi_1 d S + \phi_2 R = f_{down}\)





![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_107_0.png)

```
⇒ \quad \phi_1 = \frac{f_{up} - f_{down}}{(u-d)S} \quad \phi_2 = \frac{u f_{down} - d f_{up}}{(u-d)R}
```

衍生品的价格等于复制组合中的初始投资，\(\phi_1 S + \phi_2\)。

状态价格可以通过设置 \(f_{up} = 1\) 和 \(f_{down} = 0\) 来得到 \(\pi_{up}\)：

```
\pi_{up} = \frac{1}{(u-d)} - \frac{d}{(u-d)R} = \frac{R-d}{(u-d)R}
```

类似地

```
\pi_{down} = \frac{u-R}{(u-d)R}
```

因此风险中性概率为

```
p_{up} = \frac{\pi_{up}}{\pi_{up} + \pi_{down}} = R \cdot \pi_{up} = \frac{R-d}{u-d} \tag{3.8}

p_{down} = R \cdot \pi_{down} = \frac{u-R}{u-d}
```

### 3.2.2 二叉树格

一期情况易推广至多期。考虑图 3.7 中的两期示例。模型参数为 \(S = 100\)、\(r = 10\%\)、\(u = 1.2\) 和 \(d = 0.8\)。注意，由于 \(Sud = Sdu\)，该树格会重组。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_108_0.png)

图 3.8 通过树格回滚收益

从计算角度看，这是模型的一个重要特征，因为这意味着第 i 期后的节点数为 i + 1，因此 n 期树格中的节点总数为 (n + 1)(n + 2) / 2。如果二叉树路径不重组，节点数将呈指数增长，严重限制在合理时间内可计算的期数。

要对在第二期末以行权价 90 购买标的资产的期权进行定价，可以按照以下步骤，如图 3.8 所示，将折现预期收益逆向回滚通过树格：

- 1. 计算到期收益：两期后的最上层状态下，收益为 144 - 90 = 54，中间状态下为 96 - 90 = 6，在最低状态下期权到期时处于价外状态，因此收益为零。

- 2. 计算期望时，需要风险中性概率：

  $$p_{up} = \frac{R - d}{u - d} = \frac{1.1 - 0.8}{1.2 - 0.8} = \frac{3}{4}$$

- 3. 我们可以将两期树格视为由三个一期树格组成：第一期一个，第二期两个。要将第二期末（即到期时的期权收益）的期权价值回滚至第二期期初/第一期期末，我们计算折现预期值。对于第一期末的最上层节点，我们有

  ```
  \frac{1}{1.1} \left( \frac{3}{4} \cdot 54 + \frac{1}{4} \cdot 6 \right) = 38.1818
  ```

  对于最下层节点

  ```
  \frac{1}{1.1} \left( \frac{3}{4} \cdot 6 + \frac{1}{4} \cdot 0 \right) = 4.0909
  ```

3 在这种情况下，可以准确地说是二叉树。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_109_0.png)

图 3.9 在二叉树格中对美式看跌期权进行定价

4. 将第一期末计算出的期权价值回滚至期初，我们有

  ```
  \frac{1}{1.1} \left( \frac{3}{4} \cdot 38.1818 + \frac{1}{4} \cdot 4.0909 \right) = 26.9628
  ```

  这就是我们希望计算的期权价格。

或者，也可以直接通过折现预期值计算期权价格：

  ```
  \frac{1}{1.21} \left( 54 \cdot \left( \frac{3}{4} \right)^2 + 6 \cdot 2 \cdot \frac{3}{4} \cdot \frac{1}{4} + 0 \cdot \left( \frac{1}{4} \right)^2 \right) = 26.9628 \quad (3.9)
  ```

  其中中间末端节点（收益为 6）的权重系数为 2，因为两条路径（上-下或下-上）会导致该收益。

上述回滚程序易推广至任意期数，直接估值方法（如 (3.9) 所示）亦然。关于后者，请参见下文第 3.2.3 节。前者主要用于对（通常为路径相关）期权进行定价，这类期权没有直接估值公式，例如美式看跌期权。4 由于持有者可以在期权存续期内的任何时间行权美式看跌期权，我们必须检查提前行权是否最优。在每个节点，（回滚后的）期权价格代表持有继续价值的价值。

4 在没有股利的情况下，Merton (1973a) 的结果适用于美式看涨期权，即提前行权美式看涨期权是不理性的。因此，美式看涨期权的价格与相应的欧式看涨期权相同。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_110_0.png)

图 3.10 在二叉树格中对美式看跌期权进行对冲

如果在该节点行权产生的收益大于继续价值，则必须在继续通过树格回滚之前，用该收益替换回滚后的期权价格。图 3.9 给出了一个例子：在四期树格中对行权价为 100 的美式看跌期权进行定价，模型参数与前一示例相同。黑色高亮显示的是即时行权价值大于继续价值的两个节点。

同样，可以将单期二叉树对冲推广至多期。为此，我们给出

> **定义 3.9** 如果一项交易策略在初始设置后，在策略结束前不需要从对冲组合中流入或流出资金，则称为自融资策略。

在多期二叉树格中，可以通过将多期情况视为一系列单期二叉树步骤来构建自融资动态对冲策略。在每个步骤开始时，必须以这样的方式选择标的资产和无风险资产的头寸，使得无论发生上涨还是下跌，期末对冲组合的价值均等于期权价值。通过使用上述回滚程序构建期权价格树格，可以确保期权在期末的价值等于下一期所需的对冲组合价值。因此，在从对冲组合初始设置到期权到期（或可能提前行权）之间的每个节点，对冲组合通过在标的资产头寸和无风险资产之间转移资金进行再平衡，但不会向组合中注入额外资金或从组合中提取资金。

图 3.10 说明了图 3.9 中美式看跌期权的对冲策略，给出了树格每个节点中标的资产和现金的再平衡头寸。对冲头寸的价值与每个节点中的期权价格相匹配，并与末端节点的期权收益相匹配。请注意，当期权提前行权时，对冲策略终止，因此股价经历两次下跌后的节点（股价等于 64）不出现在该策略中。

### 3.2.3 二叉树期权定价公式

将方程 (3.9) 中折现预期值的直接计算方法推广到具有 n 个时间步的二叉树格，我们得到考克斯、罗斯和鲁宾斯坦 (1979) (CRR) 的二叉树期权定价公式：

**提议 3.10** 在具有 n 个时间步的二叉树格模型中，在每个时间步中，标的资产价格 S 可以上涨因子 u 或下跌因子 d，且一期累积因子为 R，则行权价为 K、在 n 期后到期的欧式看涨期权价值由以下公式给出

```
\[ C = \frac{1}{R^n} \sum_{i=a}^n \binom{n}{i} p^i (1-p)^{n-i} (u^i d^{n-i} S - K) \quad (3.10) \]
```

欧式看跌期权价值由以下公式给出

```
\[ P = \frac{1}{R^n} \sum_{i=0}^{a-1} \binom{n}{i} p^i (1-p)^{n-i} (K - u^i d^{n-i} S) \quad (3.11) \]
```

其中 a 是使得以下不等式成立的最小“上涨”次数

```
\[ u^a d^{n-a} S > K \]
```

公式 (3.10) 和 (3.11) 可以使用上一节的逆向归纳法证明。请注意

```
\[ \binom{n}{i} = \frac{n!}{i!(n-i)!} \]
```

是所谓的 _二项式系数_，表示恰好有 i 次“上涨”和 n - i 次“下跌”的路径数量。

我们也可以从另一个角度看待 CRR 公式。设

```
\[ \tilde{p} = p \cdot \frac{u}{R} \]
```

则

```
\[ \begin{aligned} 1 - \tilde{p} &= 1 - \frac{R - d}{R} - \frac{u}{R} = \frac{(u - d)R - (R - d)u}{(u - d)R} \\ &= \frac{(u - R)d}{(u - d)R} = (1 - p) \cdot \frac{d}{R} \end{aligned} \]
```

我们可以将 (3.10) 写为

```
\[ C = S \sum_{i=a}^n \binom{n}{i} \tilde{p}^i (1-\tilde{p})^{n-i} - \frac{K}{R^n} \sum_{i=a}^n \binom{n}{i} p^i (1-p)^{n-i} \quad (3.12) \]
```

可以证明，\(\tilde{p}, (1-\tilde{p})\) 是以 S 为计价货币相关的风险中性概率。因此 (3.12) 将看涨期权价格表示为两者之差



- 基础资产 $S$ 的现值乘以期权被行权的风险中性概率（以 $S$ 为计价货币）和
- 行权价格的现值乘以期权被行权的风险中性概率（以无风险资产为计价货币）。

**备注 3.11** 对于固定的时间跨度 $T$，Cox、Ross 和 Rubinstein (1979) 设置周期长度 $\Delta t = T/n$ 并

$$
u = e^{\sigma\sqrt{\Delta t}} \qquad d = e^{-\sigma\sqrt{\Delta t}} \qquad R = e^{r\Delta t} \tag{3.13}
$$

其中 $\sigma$ 是基础资产的年化波动率，$r$ 是连续复利利率。如果 $S_0$ 是初始股价，则时间 $T$ 的股价由下式给出

$$
u^i d^{n-i} S_0 = \exp\{\ln S_0 + i \ln u + (n-i) \ln d\} \tag{3.14}
$$

其中 $i$ 是二叉树模型中“上涨”次数的（随机）数量。我们有

$$
i \ln u + (n-i) \ln d = 2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t} \tag{3.15}
$$

并且，利用二项分布的性质，

$$
E[2i\sigma\sqrt{\Delta t} - n\sigma\sqrt{\Delta t}] = 2\sigma\sqrt{T}\sqrt{np} - \sigma\sqrt{T}\sqrt{n} \tag{3.16}
$$

$$
\text{Var}[2i\sigma\sqrt{\Delta t}] = 4\sigma^2 T p(1-p) \tag{3.17}
$$

根据中心极限定理，当 $n$ 趋于无穷大时，$2i\sigma\sqrt{\Delta t}$ 的分布将趋近于均值和方差匹配的正态分布，即

$$
\lim_{n \to \infty} E[2\sigma\sqrt{\Delta t}i - n\sigma\sqrt{\Delta t}] = \lim_{n \to \infty} \sigma\sqrt{T}\sqrt{n} \frac{2(e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}) - e^{\sigma\frac{\sqrt{T}}{\sqrt{n}}} + e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}}{e^{\frac{\sigma}{\sqrt{n}}\sqrt{T}} - e^{-\sigma\frac{\sqrt{T}}{\sqrt{n}}}} = \lim_{\Delta t \to 0} \sigma T \frac{2e^{r\Delta t} - e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}}}{\sqrt{\Delta t}(e^{\sigma\sqrt{\Delta t}} - e^{-\sigma\sqrt{\Delta t}})} \tag{3.18}
$$

5 参见例如 Kendall 和 Stuart (1969)。

并使用洛必达法则⁶

$$
= \sigma T \lim_{\Delta t \to 0} \frac{2re^{\Delta t} + (e^{-\sigma \sqrt{\Delta t}} - e^{\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}}{\frac{1}{2}\Delta t^{-\frac{1}{2}}(e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}}) + \sqrt{\Delta t}(e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}} \tag{3.19}
$$

此外，再次使用洛必达法则，我们可以写出

$$
\lim_{\Delta t \to 0} \frac{e^{\sigma \sqrt{\Delta t}} - e^{-\sigma \sqrt{\Delta t}}}{\sqrt{\Delta t}} = \lim_{\Delta t \to 0} \frac{(e^{\sigma \sqrt{\Delta t}} + e^{-\sigma \sqrt{\Delta t}})\frac{1}{2}\sigma \Delta t^{-\frac{1}{2}}}{\frac{1}{2}\Delta t^{-\frac{1}{2}}} = 2\sigma \tag{3.20}
$$

因此，利用极限的性质，(3.18) 变为

$$
\lim_{n \to \infty} E[2i\sigma \sqrt{\Delta t} - n\sigma \sqrt{\Delta t}] = \sigma T \frac{2r - \sigma^2}{\sigma + \sigma} = rT - \frac{1}{2}\sigma^2 T \tag{3.21}
$$

同样，在 \(\tilde{p}$ 下

$$
\lim_{n \to \infty} \tilde{E}[2i\sigma \sqrt{\Delta t} - n\sigma \sqrt{\Delta t}] = rT + \frac{1}{2}\sigma^2 T \tag{3.22}
$$

并且在 $p$ 以及 $\tilde{p}$ 下

$$
\lim_{n \to \infty} \text{Var}[2i\sigma \sqrt{\Delta t}] = \sigma^2 T \tag{3.23}
$$

因此

$$
\lim_{n \to \infty} \sum_{i=0}^n \binom{n}{i} \tilde{p}^i (1 - \tilde{p})^{n-i} = N(h_1) \tag{3.24}
$$

$$
\lim_{n \to \infty} \sum_{i=0}^n \binom{n}{i} p^i (1 - p)^{n-i} = N(h_2) \tag{3.25}
$$

其中 \(N(\cdot)\) 是标准正态分布的累积分布函数，并且

$$
h_{1,2} = \frac{\ln \frac{S}{K} + (r \pm \frac{1}{2}\sigma^2)T}{\sigma \sqrt{T}} \tag{3.26}
$$

因此 (3.12) 变为

$$
C = SN(h_1) - Ke^{-rT}N(h_2) \tag{3.27}
$$

因此，Cox、Ross 和 Rubinstein (1979) 期权定价公式的极限是著名的 Black 和 Scholes (1973) 公式。事实上，当人们考虑的不仅仅是终端分布，而是整个二叉树价格过程时，它

⁶ 对于当前计算，我们使用洛必达法则的版本，该版本规定，如果 f 和 g 是包含 x₀ 的开区间上的可微函数，且区间内所有 x 的 g'(x) ≠ 0，并且如果

$$
\lim_{x \to x_0} f(x) = \lim_{x \to x_0} g(x) = 0 \quad \text{and} \quad \lim_{x \to x_0} \frac{f'(x)}{g'(x)} = c,
$$

那么

$$
\lim_{x \to x_0} \frac{f(x)}{g(x)} = c.
$$

可以证明，根据函数中心极限定理$^7$，价格过程收敛于第 4 章讨论的 Black/Scholes 模型所基于的几何布朗运动。从这个意义上说，二叉树格代表了一种可能的数值方法，用于计算例如 Black/Scholes 模型中的美式看跌期权价格。

### 3.2.4 二叉树模型中的分红资产

许多现实资产会随时间向持有人支付收入流；例如，股票支付股息，外币工具产生利息，持有商品可能会产生仓储成本（产生负收入）。股票指数是成分股的投资组合，其股息支付通常汇总为假设连续支付的*股息收益率*。

为了保持市场完备性（使我们能够通过套利论证对期权定价），我们假设基础资产产生的任何现金流都是确定性的。为此，有三种常见的建模选择：

- 1. 连续支付的股息收益率（以单利或连续复利表示）。
- 2. 在离散时间点支付的比例股息。
- 3. 在离散时间点支付的固定股息。

在现有模型框架中处理股息收益率相对简单。给定股息收益率 $y_d$，定义

$D = 1 + \Delta t y_d$ (3.28)

用于单利，或

$D = e^{y_d \Delta t}$ (3.29)

用于连续复利，对于每个长度为 $\Delta t$ 的周期。然后，如果股息被再投资，期初价格为 $S$ 的一股股票在期末的价值将变为 $uSD$ 或 $dSD$。无套利要求

$S = \frac{1}{R}(puSD + (1-p)dSD)$ (3.30)

\(\Longleftrightarrow p = \frac{R-d}{u-d}\) (3.31)

即，股息收益率可以通过简单调整风险中性概率来纳入现有的二叉树框架。

假设现在不是每个周期都收到股息，而是仅在设定的时间点收到离散股息。在模型中保持无套利，且风险中性概率不变，这意味着当股票除息时，每股价格下降股息金额。这意味着重组格只能为与股价成比例的股息构建：给定时间 \(t_i$ 的股息 \(\delta_t$，考虑

\((S(t_{i-1})u)(1-\delta_t)d = (S(t_{i-1})d)(1-\delta_t)u\) (3.32)

即，左边表示从时间 \(t_{i-1}$ 到 \(t_i$ 的股价“上涨”以及从 \(t_i$ 到 \(t_{i+1}$ 的“下跌”，等于右边，表示“下跌”接着“上涨”。因此格重组。如果股息以固定绝对金额给出，则该属性丢失，即

\((S(t_{i-1})u - \delta_t)d \neq (S(t_{i-1})d - \delta_t)u\) (3.33)

这大大增加了给定时间轴细化所需的节点数量。因此，最好使用其他方法来处理这种情况。

## 3.3 定义通用格模型接口

如第 3.2.2 节所述，在二叉树格模型中对期权等或有索偿定价的一般方法是计算到期时每个状态的收益，然后通过在每个时间步计算折现期望值将该收益“回滚”通过格，途中可能应用额外条件（例如美式期权的提前行权条件）。在清单 3.1 中，我们定义了一个类 BinomialLattice^8，它代表通用二叉树格模型并提供执行这些任务的公共成员函数。

构造函数接受设置模型所需的参数：一个封装基础资产 S 相关特征的对象、恒定连续复利利率 r、时间跨度 T 和时间点数量 N（这包括初始时间点 t0 = 0，因此时间步数为 n = N − 1）。由于根据备注 3.11 二叉树格可以被视为 Black 和 Scholes (1973) 模型的离散化，基础资产由类 BlackScholesAsset^9 的实例表示，可以查询诸如时刻零（“今天”）资产价值和资产的确定性波动率 σ 等属性。

成员函数 apply_payoff(i, f) 将收益函数 f 应用于第 i 期每个节点中的基础资产。收益函数表示为接受 double 参数并返回 double 的 boost::function 对象。^10 然后可以使用成员函数 rollback() 将收益从第 i 期“回滚”到第 0 期，并使用成员函数 result() 读取时刻零的期权价值。在清单 3.2 中，一个欧洲看涨期权



```cpp
class BinomialLattice {
protected: /* ... */
public:
BinomialLattice(const BlackScholesAsset& xS, ///< Underlying asset.
double rX, ///< Risk-free interest.
double xT, ///< Time horizon.
int xN ///< Number of time steps.
);
void set_CoxRossRubinstein();
void set_JarrowRudd();
void set_Tian();
void set_LeisenReimer(double K);
/// Calculate value of the underlying asset at a given grid point.
inline double underlying(int i, ///< Time index
int j ///< State index
) const;
// Calculate all values of the underlying for a given time slice.
inline void underlying(int i, Array<double,1>& uN) const;
// Apply the (payoff) function f to values for a given time slice.
inline void apply_payoff(int i,boost::function<double (double)> f);
// Roll back (via discounted expected values)
// from a given time to a given time.
inline void rollback(int from,int to);
// Rollback with early exercise (or similar) condition
// represented by the function f.
inline void rollback(int from,int to,
boost::function<double (double,double)> f);
// Access the (time zero) result.
inline double result() const;
};
```

## Listing 3.1: BinomialLattice 的公共成员函数

以这种方式定价。请注意，回报由类 Payoff 的一个实例给出，该类定义在 Payoff.hpp 中，它重载了

```
double Payoff::operator()(double S)
```

以返回期权回报作为 S 的函数，其中 S 是到期时标的资产的价格。

对于美式期权或具有类似路径依赖的期权，到期时的回报必须使用重载的成员函数 rollback(from,to) 通过树格回推，其中 f 现在是一个 boost::function 对象，接受两个 double 参数（延续价值和标的资产价值）并返回一个 double。在清单 3.2 中，这用于对美式看跌期权和下行触出障碍看涨期权进行定价。在美式看跌期权的情况下，f 由 EarlyExercise 提供，并返回延续价值和提前行权回报中的较大值。下行触出障碍

## 欧式看涨期权

```
ConstVol vol(sgm);
BlackScholesAsset stock(avol,initial_stockprice);
BinomialLattice btree(stock,r,maturity,N);
Payoff call(strike);
boost::function<double (double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()),&call,_1);
btree.apply_payoff(N-1,f);
btree.rollback(N-1,0);
cout << "Binomial call (CRR) : " << btree.result() << endl;
```

## 美式看跌期权

```
ConstVol vol(sgm);
BlackScholesAsset stock(avol,initial_stockprice);
BinomialLattice btree(stock,r,maturity,N);
Payoff put(strike,-1);
boost::function<double (double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()),&put,_1);
EarlyExercise ampt(put);
boost::function<double (double)> g;
g = boost::bind(std::mem_fn(&EarlyExercise::operator()),
                &ampt,_1,_2);
btree.apply_payoff(N-1,f);
btree.rollback(N-1,0,g);
cout << "Binomial American put (CRR) : " << btree.result() << endl;
```

## 下行触出障碍看涨期权

```
ConstVol vol(sgm);
BlackScholesAsset stock(avol,initial_stockprice);
BinomialLattice btree(stock,r,maturity,N);
Payoff call(strike);
boost::function<double (double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()),&call,_1);
KnockOut down_and_out(barrier);
boost::function<double (double)> g;
g = boost::bind(std::mem_fn(&KnockOut::operator()),
                &down_and_out,_1,_2);
btree.apply_payoff(N-1,f);
btree.rollback(N-1,0,g);
cout << "Binomial down and out call (CRR) : "
     << btree.result() << endl;
```

## 清单 3.2: 在 BinomialLattice 中对期权进行定价

看涨期权是一种期权，仅当标的资产价格在期权存续期间未跌破给定障碍时，在到期时才具有标准看涨回报——否则回报为零。在这种情况下，f 由

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_118_0.png)

图 3.11 二叉树看涨期权价格（实线）收敛到连续极限（虚线）。模型：Cox/Ross/Rubinstein，初始股价 S = 100，行权价 K = 110，利率 r = 0.05，到期 T = 1.5，波动率 sigma = 0.3。

KnockOut，如果障碍被突破则返回零，否则返回延续价值。11

## 3.4 实现二叉树模型

成员函数 apply_payoff()、rollback() 和 result() 可以为所有具有恒定转移概率 p 和上涨/下跌因子 u 和 d 的二叉树模型进行泛型实现。

文献中常引用的四种模型仅在 p、u 和 d 的确定方式上有所不同。这通过成员函数 setCoxRossRubinstein()、setJarrowRudd()、setTian() 和 setLeisenReimer() 实现，它们分别将 p、u 和 d 设置为 Cox、Ross 和 Rubinstein (1979)、Jarrow 和 Rudd (1983)、Tian (1993) 以及 Leisen 和 Reimer (1996) 提出的值。12 请注意，在每种情况下，当 n 趋于无穷大时，二叉树都会收敛到 Black 和 Scholes (1973) 模型。除了备注 3.11 中给出的 Cox/Ross/Rubinstein 值之外，我们还有 Jarrow 和 Rudd (1983) 的方法，即

```
u = exp(r - 1/2 sigma^2) Delta t + sigma sqrt(Delta t)   (3.35)
```

```
d = exp(r - 1/2 sigma^2) Delta t - sigma sqrt(Delta t)   (3.36)
```

其中 p 设置为 0.5。选择 u 和 d 的这种方式是为了确保任何细化的二叉树中对数收益的前两个矩与连续极限完全匹配。在这种情况下，该模型严格来说仅在极限下是无套利的，因为对于任何 Delta t > 0，关于风险中性概率的无套利条件 (3.8) 仅近似成立。

或者，遵循 Tian (1993)，我们可以设置

```
v = e^{sigma^2 Delta t}   (3.37)
```

```
u = 1/2 v e^{r Delta t} (v + 1 + sqrt(v^2 + 2v - 3))   (3.38)
```

```
d = 1/2 v e^{r Delta t} (v + 1 - sqrt(v^2 + 2v - 3))   (3.39)
```

并且 p 使用 (3.8) 计算。与 Jarrow 和 Rudd 的方法一样，Tian 旨在匹配来自二叉树的离散分布与连续极限的矩。在两种情况下，都可以应用备注 3.11 的论证来表明，当 Delta t -> 0 时，这些模型收敛到 Black/Scholes。然而，如图 3.11 中 Cox/Ross/Rubinstein 模型所示，在所有这些模型中，途中都存在相当大的振荡和波浪模式，并且不能保证使用 n+1 或 n+2 步二叉树计算的期权价格比使用 n 步树格计算的价格更接近连续极限。

这一现象由 Leisen 和 Reimer (1996) 详细研究；这是由于概率质量在二叉树节点上的集中方式造成的。他们提出了一种替代方法来设置 u 和 d，使得对于给定的细化 n 和行权价 K，(3.24) 和 (3.25) 中的等式已经精确成立，而不仅仅是在极限下。因此，在他们的方法中，欧式期权价格以阶数 2 收敛到其连续极限，而上述模型的收敛阶数为 1。13 此外，收敛是单调的。

Leisen 和 Reimer (1996) 的关键观察是，二叉树价格收敛到 Black/Scholes 极限是由 con- 驱动的。

11 类 EarlyExercise 和 KnockOut 定义在 Payoff.hpp 中。欧式看涨期权、美式看跌期权和下行触出障碍看涨期权的完整清单分别可在网站上的文件 BinomialCall.cpp、BinomialAmPut.cpp 和 BinomialDownOut.cpp 中找到。

12 一种替代设计是，可以创建一个定义二叉树模型接口的抽象基类，然后为每个特定模型派生具体类。

13 如果存在一个常数 c > 0，使得对于所有 n ∈ N，连续极限与使用 n 步树格计算的值之间的差异最多为 c n^-p，则说用于计算期权价格的一系列 n 步树格以阶数 p > 0 收敛。





![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_120_0.png)

图 3.12 使用 Cox/Ross/Rubinstein (CRR)、Jarrow/Rudd (JR)、Tian 和 Leisen/Reimer (LR) 方法计算的美式看跌期权价格均方根误差的对数/对数图。

收敛性

```
\sum_{i=0}^n \binom{n}{i} p^i (1-p)^{n-i} \xrightarrow{n \to \infty} N(h) \quad \underbrace{= \Phi(a;n,p)} \tag{3.40}
```

当 \(\Phi(a;n,p)\) 是互补二项分布函数时。因此他们设定 \(\bar{p}\) 使得 \(\Phi(a;n,p) = N(h_1)\)，并设定 \(p\) 使得 \(\Phi(a;n,p) = N(h_2)\)。在我们的实现中，这是通过使用 Peizer 和 Pratt (1968) 方法 2 的反演，\(^{14}\) 实现的，设定

```
p(h) = 0.5 \mp \sqrt{0.25 - 0.25 \exp \left\{ - \left( \frac{h}{n + \frac{1}{3} + \frac{0.1}{n+1}} \right)^2 \left( n + \frac{1}{6} \right) \right\}} \tag{3.41}
```

和 \(a = (n-1)/2\)。给定 \(p\) 和 \(\bar{p}\)，随后可以利用无套利条件计算

```
u = R \frac{\bar{p}}{p} \quad \text{and} \quad d = \frac{R - pu}{1 - p}
```

请注意，概率是作为 \(h_1\) 和 \(h_2\) 的函数选择的，因此特定于所定价的合约。

\(^{14}\) Leisen 和 Reimer (1996) 还提到了替代方法。

因此，Leisen 和 Reimer (1996) 的收敛结果不容易应用于欧洲看涨和看跌期权以外的期权；事实上，他们表明在其方法中，如同在先前模型中一样，美式看跌期权价格以 1 阶收敛。然而，这里在图 3.12 中再现的证据表明，尽管收敛阶数相同，Leisen/Reimer 树格的初始误差较低，从而在相同的计算工作量下达到显著更高的精度。15

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_121_0.png)

图 3.13 一个简单的利率树格...

图 3.14 ... 以及 p = 0.5 时对应的零息债券价格。

## 3.5 利率期限结构的树格模型

### 3.5.1 一般构造

假设现在我们希望将利率的演变建模为随机过程。天真地，我们可能如图 3.13 那样为单期利率构建一个带有单利复利的二项树格。然后就会出现如何选择风险中性概率以排除套利的问题。可以通过以下论证看出这是一个非平凡的问题：通过关系

```
B_{i,j}(t_i, t_{i+1}) = (1 + (t_{i+1} - t_i)r_{ij})^{-1} (3.42)
```

我们可以计算每个周期 i 中每个节点 j 的一期零息债券价格。此外，给定风险中性转移概率 p，可以通过下一周期的一期零息债券价格，利用

```
B_{i,j}(t_i, t_{i+2}) = \underbrace{B_{i,j}(t_i, t_{i+1})}_{discounting} \left( pB_{i+1,j+1}(t_{i+1}, t_{i+2}) + (1-p)B_{i+1,j}(t_{i+1}, t_{i+2}) \right) \underbrace{}_{expected future value} (3.43)
```

计算周期 i 中每个节点 j 的两期零息债券价格。

15 如同 Leisen 和 Reimer (1996)，图 3.12 绘制了使用“正确”美式看跌期权价格（来自三叉树美式模型所用时间步数的对数）计算的 2500 次随机复制中二项看跌期权价格均方根误差（RMSE）的对数，与 Cox/Ross/Rubinstein 模型所用步数的对数相比，在非常高的 20,000 时间步数精细度下（图 3.12 中使用的最大时间步数为 800）。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_122_0.png)

以这种方式“回滚”树格中所有可用的债券价格，如图 3.14 中 p = 0.5 所示，在 n 步树格中，我们得到所有初始（“时刻零”）零息债券价格 \( B_0(t_0, t_1), \dots, B_0(t_0, t_{n+1}) \)。无套利要求以这种方式计算的价格必须与市场中观察到的相应价格相匹配。构建无套利利率模型与构建股票、商品或汇率模型的关键区别在于，无套利必须不仅针对单一资产的演变强制执行，而且针对整个零息债券价格期限结构强制执行。在二项树格模型中，实现这一点的最通用方法是通过前向替代技术构建模型。\(^{16}\) 从这个角度来看，在满足套利约束后，剩余的建模自由度也变得显而易见。

考虑图 3.15。初始单期利率 \( r_{0,0} \) 设置为与当前观察到的单期贴现因子相匹配，即

\( r_{0,0} = \frac{1}{t_1 - t_0} \left( \frac{1}{B(0, t_1)} - 1 \right) \) (3.44)

时刻 \( t_1 \) 两个节点的状态价格随后由

\( \pi_{1,1} = \frac{p_{0,0}}{1 + (t_1 - t_0)r_{0,0}} \quad \text{and} \quad \pi_{1,0} = \frac{1 - p_{0,0}}{1 + (t_1 - t_0)r_{0,0}} \) (3.45)

给出，且对于任何转移概率 \( p_{0,0} \) 的选择，条件 \( \pi_{1,1} + \pi_{1,0} = B(0, t_1) \) 都平凡地满足。假设现在对于时刻 \( t_1 \)，单期利率在“上升”状态下为 \( r_{1,1} \)，在“下降”状态下为 \( r_{1,0} \)。那么一期零息债券价格分别为 \( (1 + (t_2 - t_1)r_{1,1})^{-1} \) 和 \( (1 + (t_2 - t_1)r_{1,0})^{-1} \)。这是在时刻 \( t_1 \) 定价的在 \( t_2 \) 到期的债券，我们可以通过用相应的状态价格对其可能的时刻 \( t_1 \) 值进行加权来计算该债券在时刻 \( t_0 \) 的价值，即

\( B(0, t_2) = \hat{\pi}_{1,j} + \hat{\pi}_{1,0} \) (3.46)

其中

\( \hat{\pi}_{1,j} = \frac{\pi_{1,j}}{1 + (t_2 - t_1)r_{1,j}} \quad j = 0, 1 \)

\( B(0, t_2) \) 是市场中观察到的初始贴现因子，(3.46) 必须满足以避免套利。因此，一般来说，我们有自由要么外生地固定 \( r_{1,0} \) 和 \( r_{1,1} \)，在这种情况下 (3.46) 将确定风险中性概率 \( p_{0,0} \)，或者我们可以外生地设定风险中性概率，在这种情况下 \( r_{1,0} \) 和 \( r_{1,1} \) 必须被选择使得 (3.46) 得到满足。

在下一步，从 \( t_0 \) 角度看，时刻 \( t_2 \) 三个可能状态的状态价格可以使用先前确定的 \( \pi_{1,j} \) 和转移概率 \( p_{1,j} \)（一般来说可能是状态依赖的）来计算：

\( \pi_{2,0} = (1 - p_{1,0})\hat{\pi}_{1,0} \)
\( \pi_{2,1} = (1 - p_{1,1})\hat{\pi}_{1,1} + p_{1,0}\hat{\pi}_{1,0} \)
\( \pi_{2,2} = p_{1,1}\hat{\pi}_{1,1} \)

类似于 (3.46)，对于在时刻 \( t_3 \) 到期的初始零息债券，我们有

\( B(0, t_3) = \sum_{j=0}^{2} \hat{\pi}_{2,j}, \quad \hat{\pi}_{2,j} = \frac{\pi_{2,j}}{1 + (t_3 - t_2)r_{2,j}} \)

这对 \( p_{1,j} \) 和 \( r_{2,j} \) 的选择施加了套利限制。模型的进一步构造则通过前向归纳进行，即

\( \pi_{i,j} = \begin{cases} (1 - p_{i-1,0})\hat{\pi}_{i-1,0} & \text{if } j = 0 \\ (1 - p_{i-1,j})\hat{\pi}_{i-1,j} + p_{i-1,j-1}\hat{\pi}_{i-1,j-1} & \text{if } 0 < j < i \\ p_{i-1,j-1}\hat{\pi}_{i-1,j-1} & \text{if } j = i \end{cases} \) (3.47)

\( \hat{\pi}_{i,j} = \frac{\pi_{i,j}}{1 + (t_{i+1} - t_i)r_{i,j}} \)

其中 \( p_{i-1,j} \) 和 \( r_{i,j} \) 被选择以满足

```
\( B(0, t_{i+1}) = \sum_{j=0}^{i} \hat{\pi}_{i,j} \quad (3.48) \)
```

并保证相对于市场给定的贴现因子不存在套利。

**备注 3.12** 值得仔细研究在当前框架内风险中性转移概率和状态价格之间的关系。请注意，在通过计算贴现期望值（如方程 (3.43) 所示）“回滚”资产价值时，贴现因子 \( B_{i,j}(t_i, t_{i+1}) \) 取决于状态 \( j \)。从时刻 \( t_0 \) 来看，在时刻 \( t_n \) 支付 \( X(t_n) 的或有索赔价值可以计算为期望贴现值

```
\( X(t_0) = E \left[ X(t_n) \prod_{i=0}^{n-1} B(t_i, t_{i+1}) \right] \quad (3.49) \)
```

其中期望是在风险中性概率下取的。

定义*离散滚存储蓄账户*，即最初以单期利率投资 1 美元，每期将包括利息在内的收益再投资的价值，为

```
\( A(t_k) = \prod_{i=0}^{k-1} (1 + r_{t_i} \cdot (t_{i+1} - t_i)) = \prod_{i=0}^{k-1} B(t_i, t_{i+1})^{-1} \quad (3.50) \)
```

(3.49) 可以写成

```
\( \frac{X(t_0)}{A(t_0)} = E \left[ \frac{X(t_n)}{A(t_n)} \right] \)
```

即离散滚存储蓄账户是当前框架中与风险中性概率相关的计价资产。因为 \( A \) 随着单期利率的变化而随机演变，贴现仍然留在期望内部，(3.49) 必须通过在二项树格中进行后向归纳（“回滚”）来计算。对于没有路径依赖特征的资产和或有索赔，例如欧洲期权或零息债券本身，这是不必要的繁琐：假设一个或有索赔在时刻 \( t_n \) 的状态 \( j \) 中支付 \( X_j(t_n) \)。给定状态价格 \( \pi_{n,j} \)，这可以直接估值为

```
\( X(t_0) = \sum_{j=0}^{n} \pi_{n,j} X_j(t, n) \quad (3.51) \)
```

此外，如同在第 3.1 节中，请注意状态价格为正且其和等于贴现因子，

```
\( B(t_0, t_n) = \sum_{j=0}^{n} \pi_{n,j} \quad (3.52) \)
```





所以归一化的状态价格

$$\bar{p}_{n,j} := \frac{\pi_{n,j}}{B(t_0, t_n)}$$ (3.53)

可以解释为概率，我们可以写成

$$X(t_0) = B(t_0, t_n) \sum_{j=0}^n \bar{p}_{n,j} X_j(t, n)$$ $$\Leftrightarrow \frac{X(t_0)}{B(t_0, t_n)} = E_{t_n} \left[ \frac{X(t_n)}{B(t_n, t_n)} \right]$$

其中期望 \(E_{t_n}[\cdot]\) 是在概率 \(\bar{p}_{n,j}\) 下取的，这些概率是与将到期于 \(t_n\) 的零息债券作为数目币相关的风险中性概率。由于资产价格除以零息债券价格即为远期价格，人们也将概率 \(\bar{p}_{n,j}\) 称为 *时间 \(t_n\) 前向测度下的概率*。隐含地，这种简化计算的方法已在二叉树框架的构建中使用，即 (3.48) 只不过是

$$B(t_0, t_{i+1}) = \sum_{j=0}^i \pi_{i,j} B_j(t_i, t_{i+1}) = B(t_0, t_i) E_{t_i} [B(t_i, t_{i+1})]$$ (3.54)

### 3.5.2 具体模型

文献中出现的第一个无套利期限结构模型是 Ho and Lee (1986)。在这个模型中，风险中性转移概率被设为外生的，并且在时间和状态上保持不变。从一个时间步移动到下一个时间步，所有零息债券都以相同的方式围绕其（一步）远期值进行扰动，即设定

$$B_{j+1}(t_{i+1}, t_{i+1}) = \frac{B_j(t_i, t_{i+1})}{B_j(t_i, t_{i+1})} \psi(l - i)$$ (3.55)

$$B_j(t_{i+1}, t_{i+1}) = \frac{B_j(t_i, t_{i+1})}{B_j(t_i, t_{i+1})} \psi^*(l - i)$$ (3.56)

其中

$$\psi(k) = \frac{1}{p + (1 - p)\delta^k}$$ (3.57)

$$\psi^*(k) = \frac{\delta^k}{p + (1 - p)\delta^k} = \psi(k)\delta^k$$ (3.58)

其中 \(\delta > 0\) 是一个额外的模型参数；\(\delta\) 离 1 越远，债券价格和利率的波动性就越大。请注意，扰动函数 \(\psi\) 和 \(\psi^*\) 的选择确保了

\(B_j(t_i, t_{i+1}) = B_j(t_i, t_{i+1})(p B_{j+1}(t_{i+1}, t_{i+1}) + (1-p) B_j(t_{i+1}, t_{i+1}))\) (3.59)

因此，该模型在构建时即无套利，并满足约束 (3.48)。然而，(3.55)-(3.58) 中假设的特定债券价格动态允许零息债券价格大于 1（从而产生负利率）。18 该模型还缺乏灵活性，因为它不允许时间依赖的波动性，而这对于校准市场上观察到的平价利率期权价格是必需的。19

Black、Derman 和 Toy (1990) 以及 Sandmann 和 Sondermann (1989, 1991) 独立地各自提出了一种二叉树期限结构模型，该模型不会产生负利率，并且可以轻松适应时间依赖的波动性。这就是在 TS.binomial.hpp 和 TS.binomial.cpp20 中定义和实现的模型。同样，风险中性转移概率被设为外生的，并且通常（尽管不一定）在时间和状态上保持不变——我们的实现只是将它们设置为 \(p = 0.5\)。作为外生风险度量，指定了对数单期利率的局部标准差（波动性）\(\sigma_{i,j}\)。21 因此，对于时间 \(t_i\) 处的节点 \(j$，我们有

\(\sigma_{i,j}^2 = \text{Var}[\ln r_{i+1, .} | r_{i,j}] = p_{i,j}(1-p_{i,j}) \left( \ln \frac{r_{i+1,j+1}}{r_{i+1,j}} \right)^2\)
\(\Leftrightarrow r_{i+1,j+1} = r_{i+1,j} \exp \left\{ \frac{\sigma_{i,j}}{\sqrt{p_{i,j}(1-p_{i,j})}} \right\} > r_{i+1,j}\)

因此，时间 \(t_{i+1}\) 处单期利率的所有可能实现都可以用最低可能利率 \(r_{i+1,0}\) 表示：

\(r_{i+1,j} = r_{i+1,0} \prod_{k=0}^{j-1} \exp \left\{ \frac{\sigma_{i,k}}{\sqrt{p_{i,k}(1-p_{i,k})}} \right\} \quad \forall 1 \le j \le i+1\) (3.60)

在我们的实现中，当 \(\sigma\) 依赖于时间但不依赖于状态时，这简化为

\(r_{i+1,j} = r_{i+1,0} \exp \left\{ \frac{j \sigma(t_i)}{\sqrt{p(1-p)}} \right\}\) (3.61)

```
class TSBinomialLatticeNode {
private:
    double Q; //< State price of this node
    //< as viewed from the initial node.
    double r; //< Short rate realisation in this node.
public:
    TSLoglinear* ts; //< Term structure realisation in this node.
    inline TSBinomialLatticeNode() {};
    inline double state_price() const { return Q; };
    inline double& state_price() { return Q; };
    inline double short_rate() const { return r; };
    inline double& short_rate() { return r; };
};
```

## 列表 3.3: 类 TSBinomialLatticeNode

通过前向归纳构建模型时，将 (3.60) 或 (3.61) 代入 (3.48) 会得到一个一维定点问题，以确定最低利率 \(r_{i+1,0}$，使得 \(B(t_0, t_{i+2})\) 的模型价格与观察到的市场价格相匹配。用 \(r_{i+1,0}$ 表示 \(B(t_0, t_{i+2})\)，(3.48) 变为

\(B(t_0, t_{i+2}) = \sum_{j=0}^{i+1} \pi_{i+1,j} \left( 1 + (t_{i+2} - t_{i+1}) r_{i+1,0} \exp \left\{ \frac{j \sigma(t_i)}{\sqrt{p(1-p)}} \right\} \right)^{-1}\)

对于 \(r_{i+1,0} = 0$，

\(B(t_0, t_{i+2}) = \sum_{j=0}^{i+1} \pi_{i+1,j} B(t_0, t_{i+1})\)

并且当 \(r_{i+1,0} \to \infty$ 时，\(B(t_0, t_{i+2})$ 将趋于零。此外，由 (3.62) 给出的 \(B(t_0, t_{i+2})$ 关于 \(r_{i+1,0}$ 是单调的。因此，如果市场 \(B(t_0, t_{i+1}) > B(t_0, t_{i+2})$（如果远期利率为正则成立）且 \(B(t_0, t_{i+2}) > 0$（由无套利性得出），那么存在唯一的 \(r_{i+1,0} > 0$，使得由 (3.62) 给出的模型价格与市场价格相匹配，并且可以通过简单的一维根搜索找到。

在类 `TSBinomialMethod` 中，二叉树被表示为

```
`std::vector<std::vector<TSBinomialLatticeNode*>>`
```

即指向节点对象 `TSBinomialLatticeNode` 向量的指针向量，如列表 3.3 所示。每个节点由其状态价格 \(\pi_{ij}$ 和该节点中的单期利率 \(r_{ij}$ 来表征。`TSBinomialMethod` 构造函数的参数包括一个 `TermStructure` 对象的引用，表示市场上观察到的初始利率期限结构；对数单期利率的波动性（可以是表示恒定年化波动性的 `double`，也可以是一个 `Array` 双精度数，对树中的每个时间段有一个波动性）；最后是一个表示树中时间线离散化的 `Array` 双精度数。请注意，时间步长不需要相等长度。构造函数首先调用私有成员函数 `allocateLength()`，该函数为树节点分配内存并初始化第一个节点（状态价格等于 1，单期利率等于初始期限结构中的相应利率）。随后，构造函数调用 `createLattice()`，如列表 3.4 所示，它通过归纳计算上述的 $r_{i,j}$ 和 $r_{i,j}$ 来构建模型。这里，为满足 (3.62) 而寻找 $r_{i+1,0}$ 的根搜索是通过将第 2 章中描述的 Rootsearch 模板应用于私有成员函数 `bond\_r(double r)` 来实现的，该函数对“当前周期”计算 (3.62) 的右侧，用于 $r_{i+1,0} = r$。`TSBinomialMethod` 对象使用数据成员 `current\_period` 来跟踪树前向构建中的“当前周期”。在 Rootsearch 实例 `rs` 上调用 `rs.solve()` 将返回 $r_{i+1,0}$，它将 (3.62) 的右侧设置为初始零息债券价格 $B(t_0, t_{i+2})$。

由于该模型允许时间依赖的波动性，它还可以校准到一系列欧洲利率衍生品的市场价格，其收益取决于单期利率。通常，这些将是平价利率期权。22 成员函数 `calibrate()` 以指向 `TSEuropeanInstrument` 对象的 std::vector 指针作为其参数，并按以下方式进行。首先，按到期日递增顺序对校准工具进行排序。然后，从最短到期日开始进行归纳波动性校准：以类似于将模型校准到初始零息债券价格的方式，使用私有成员函数 `price\_current\_instrument(double setup)` 设置根搜索。假设波动性已校准至时间 $t_i$，当前工具的到期日为 $t_k > t_i$，根搜索试图找到一个常数 $\sigma$，使得如果我们对所有 $i \le l < k$ 设置 $\sigma(t_i) = \sigma$，则该工具的模型价格等于其市场价格。请注意，每当 $\sigma(t_i)$ ($i \le l < k$) 发生变化时，就会在时间 $t_k$ 处调用 `price\_current\_instrument()`（通过在 `price\_current\_instrument()` 中调用 `createLattice(i,k)`）对树进行定价。

如果需要，每个节点中的完整零息债券价格集必须通过后向归纳如方程 (3.43) 所示进行计算。这是通过调用公共成员函数 `rollbackTermstructures()` 完成的（该函数将有效 `TermStructure` 对象23 的指针分配给每个节点的 `ts` 数据成员）。





```cpp
void TSBinomialMethod::createLattice(int from,int to)
{
    int i;
    std::vector<TSBinomialLatticeMode>::iterator j,k;
    factor = exp(sgm/std::sqrt(p*(1-p)));
    double lowest_rate = node(0,0)->short_rate();
    boost::function<double (double)> f;
    // Define Functor for root search.
    f = boost::bind(std::mem_fun(&TSBinomialMethod::bond_r),this,_1);
    for (int i=from;i<to;i++) {
        // Calculate state prices for new nodes.
        double prev_part = 0.0;
        k = nodes[i+1]->begin();
        for (j=nodes[i]->begin();j!=nodes[i]->end();j++) {
            double new_part =
                (j)->state_price()/(1.0+d(i)*(*j)->short_rate());
            (*k)->state_price = (1.0-p)*prev_part + p*new_part;
            k++;
            prev_part = new_part;
        }
        (*k)->state_price = (1.0-p)*prev_part;
        // Calculate lowest interest rate.
        set_current_period(i+1);
        boost::function<double (double),double,double>
            rs(f,initial_ts(T(i+2)),lowest_rate,0.8,lowest_rate+0.4,0.0);
        double r = lowest_rate = rs.solve();
        // Set short rates.
        for (j=nodes[current_period]->begin();
            j!=nodes[current_period]->end();j++) {
            (*j)->short_rate() = r;
            r = rfactor(i);
        }
    }
}
```

清单 3.4: 为期限结构模型创建二叉树格。

使用 TSBinomialMethod 对或有权益进行定价的接口例程设计与 BinomialLattice 类似。我们有以下公共成员函数。

```cpp
void applyPayoff(int i,
boost::function<double (const TermStructure&)> f)
```

其中，收益根据时刻 $t_i$ 实现的期限结构计算，并且

```cpp
void rollback(int from,int to)
```

和

这可以被任何从 TermStructure 派生的类所取代，该类可从零息债券价格构建。

```cpp
void rollback(int from,int to,
boost::function<double(double,const TermStructure &)> f)
```

通过树格回滚收益，无论是否带有提前行权条件，或者另一种方式

```cpp
void rollback(int from)
```

直接使用状态价格对路径无关收益进行定价。本书网站上的示例程序 TSBinomialExample.cpp 展示了如何使用这些函数对利率下限、障碍上限、欧洲式和百慕大式互换期权进行定价。

# 布莱克/舒尔斯世界

金融工程师手头拥有一套数学“强力工具”，这些工具在布莱克和舒尔斯 (1973) 以及默顿 (1973b) 的开创性论文发表后成为期权定价的标准方法，尽管这些技术此前早已为数学家、物理科学领域的理论家和从业者所知。这些方法将主要在原始布莱克/舒尔斯框架内进行讨论和使用，该框架在广泛的应用范围内仍然是主导范式。然而，应当注意的是，这些方法同样适用于此后提出的模型的众多扩展、推广和修改，尽管往往伴随着相当高的技术复杂性。

布莱克/舒尔斯模型的关键假设是基础资产表现出确定性的比例波动性。只要该假设成立，布莱克/舒尔斯类型的衍生品定价公式即成立。¹ 此特性被纳入面向对象框架中，并将成为后续章节中使用的构建模块之一。除了标准看涨期权和看跌期权外，本章还涵盖了在布莱克/舒尔斯框架内具有封闭形式定价公式的一系列 exotic 期权。

## 4.1 马丁格尔

考虑一个随机过程 X，定义在概率空间 $(\Omega, \mathcal{F}, P)$ 上，作为随机变量 $X_t(\omega)$ 的集合，其中 $t \in T$ 且 $\omega \in \Omega$。$T$ 是一组索引（离散或连续），通常被解释为时间。$\omega$ 是某个空间 $\Omega$ 的元素，通常被解释为可能的“世界状态”集合。$P$ 是该空间上的概率测度，为所有 $A \in \mathcal{F}$ 分配概率 $P(A)$，其中 $\mathcal{F}$ 是一个 $\sigma$-场，表示所有可测事件（即 $\Omega$ 的子集，可以为其分配概率）。

在随机过程数学的语境中，任何特定时刻 $t$ 的信息都由 $\sigma$-场 $\mathcal{F}_t$ 表示。

定义 4.1 $\Omega$ 上的一个 $\sigma$-场 $\mathcal{F}$ 是满足以下条件的 $\Omega$ 的子集集合：
- 1. $\Omega \in \mathcal{F}, \emptyset \in \mathcal{F}$，其中 $\emptyset$ 表示空集。
- 2. 若 $A \in \mathcal{F}$，则 $A^c \in \mathcal{F}$，其中 $A^c$ 表示 $A$ 的补集，即 $\Omega$ 中所有不在 $A$ 中的元素的集合。
- 3. 若 $A_1, A_2, \dots \in \mathcal{F}$，则
  $$
  \bigcap_{i=1}^\infty A_i \in \mathcal{F} \quad \text{and} \quad \bigcup_{i=1}^\infty A_i \in \mathcal{F}
  $$

即，$\mathcal{F}$ 中任意有限或无限交集或并集也属于 $\mathcal{F}$。

我们假设随着时间推移不会遗忘任何信息，因此对于 $s \le t$ 有 $\mathcal{F}_s \subseteq \mathcal{F}_t$。$\Omega$ 上满足此性质的 $\sigma$-场集合 $\{\mathcal{F}_t\}_{t \in T}$ 称为滤族。

$\mathcal{F}_t$ 可以解释为在时刻 $t$ 已知其真伪的陈述集合。这解释了为何要求 $\mathcal{F}_t$ 是一个 $\sigma$-场：

- 1. $\Omega$ 表示平凡已知为真的陈述，例如，“掷骰子的结果将是 1、2、3、4、5 或 6。” $\emptyset$ 表示该陈述的否定。
- 2. 若已知某陈述是否为真，则也已知其否定是否为真。
- 3. 若已知若干（独立）陈述是否为真，则也已知由这些陈述通过“或”（并集）或“与”（交集）组合而成的陈述是否为真。

随机变量 $Y$ 所取值的知识所包含的信息由 $Y$ 生成的 $\sigma$-场 $\sigma(Y)$ 表示。其定义为包含所有集合 $\{\omega | a < Y(\omega) \le b\}$（对所有 $-\infty < a < b < \infty$）的最小 $\sigma$-场。

对于随机过程 $X$，如果在时刻 $t$（或更早）观察到随机变量 $X_t$ 的值，这可以表示为 $\sigma(X_s) \subseteq \mathcal{F}_t$。在这种情况下，称 $X$ 相对于滤族 $\{\mathcal{F}_t\}_{t \in T}$ 是 *适应* 的。

随机变量 $Y$ 未来值的最佳预测由其期望值给出，记作 $E[Y]$。给定 $\sigma$-场 $\mathcal{F}$ 包含的信息下，$Y$ 的最佳预测由 *条件期望* 给出。该条件期望定义为随机变量 $E[Y|\mathcal{F}]$，其不包含比 $\mathcal{F}$ 更多的信息，即 $\sigma(E[Y|\mathcal{F}]) \subseteq \mathcal{F}$，并且对所有 $A \in \mathcal{F}$ 满足关系式 $E[Y \mathbb{I}_A] = E[E[Y|\mathcal{F}] \mathbb{I}_A]$。$\mathbb{I}_A$ 表示指示函数，即若 $\omega \in A$ 则 $\mathbb{I}_A(\omega) = 1$，否则 $\mathbb{I}_A(\omega) = 0$。因此，$E[Y|\mathcal{F}]$ 是随机变量 $Y$ 的一个更粗糙的版本，因为 $E[Y|\mathcal{F}](\omega)$ 对于 $\mathcal{F}$ 中所有“初等”集合 $A \in \mathcal{F}$ 内的所有 $\omega$ 都是常数，即不存在 $B \in \mathcal{F}$ 使得 $B \subset A$ 的 $A \in \mathcal{F}$。注意，如果 $\mathcal{F}$ 包含关于 $Y$ 的所有信息，即 $\sigma(Y) \subseteq \mathcal{F}$，则 $E[Y|\mathcal{F}] = Y$。

鉴于上述概念，现在可以正式陈述：

### 定义 4.2

在概率空间 $(\Omega, \mathcal{F}, P)$ 上的随机过程 $\{M_t\}_{t \in T}$，若相对于滤族 $\{\mathcal{F}_t \subseteq \mathcal{F}\}_{t \in T}$ 和概率测度 $P$ 是 *马丁格尔*，则需满足：

- (i) $M_t$ 相对于 $\{\mathcal{F}_t\}_{t \in T}$ 是 *适应* 的

1 关于此假设作为导致布莱克/舒尔斯类型公式的更一般框架的特例的意义的简明论述，参见 Rady (1997)。





- (ii) \( E[|M_t|] < \infty \text{ 对所有 } t \in T \)

- (iii) \( E[M_t | \mathcal{F}_s] = M_s \text{ 对 } s \le t \)

If condition (iii) is replaced by \( E[M_t | \mathcal{F}_s] \le M_s \) (\( E[M_t | \mathcal{F}_s] \ge M_s \)), the process \( M \) is said to be a supermartingale (submartingale). From a more technical viewpoint, for the purposes of many applications the conditions in the above definition can be relaxed to some extent, in which case one speaks of a local martingale (see for example Protter (1990) for a rigorous definition of this concept).

In financial engineering applications, asset price processes are commonly modelled as _semimartingales_. These are processes which can be decomposed into the sum of a local martingale and an adapted process of finite variation, where the latter represents the drift of the asset price process.

## 4.2 连续时间中的期权定价

In models for option pricing, the stochastic process of the underlying asset price is typically driven by Brownian motion (also called Wiener process, denoted \( W(t) \)). This is a stochastic process starting at 0, with continuous sample paths and independent, stationary, Gaussian increments. This is to say that for all \( t > s \), the increments \( W(t) - W(s) \) of standard Brownian motion are normally distributed with mean zero and variance \( t - s \), and are independent of \( W(s) \). If one considers the asset price over time to be subjected to an aggregate of many small influences too complex to model individually, the functional central limit theorem\(^2\) suggests Brownian motion as a natural way of modelling the uncertainty of the price process. Furthermore, Brownian motion satisfies the Markov property that for all \( u > t \), the distribution of \( W(u) \) given \( W(t) \) is independent of all \( W(s) \) with \( s < t \). In other words, all information, present \( W(t) \) and past \( W(s) \), relevant for predicting the future value \( W(u) \), is contained in the current value \( W(t) \). This is consistent with the efficient markets hypothesis\(^3\) that all information about an asset is aggregated into its current market price.

\(^2\) Also called Donsker's Invariance Principle -- see e.g. Theorem 4.20 of Karatzas and Shreve (1991).

\(^3\) For a review of the efficient markets hypothesis, see Fama (1970).

Suppose that the dynamics of the asset \( X(t) \) underlying an option are given by a semimartingale, i.e. by some trend plus a random term. If this random term is given by Brownian motion, then in a continuous-time framework one can write, in differential notation,

```
\( dX(t) = \mu(t, X(t))dt + \sigma(t, X(t))dW(t) \) (4.1)
```

where \( \mu(t, X(t)) \) is the drift (or trend) and \( \sigma(t, X(t)) \) is the volatility term, by which the infinitesimal increments \( dW(t) \) of standard Brownian motion are scaled. Brownian motion is of unbounded variation on every interval and thus the integral

```
$$ \int_a^b f(t, X(t)) dW(t) \qquad (4.2) $$
```

cannot be defined in the classical (Lebesgue/Stieltjes) manner. To deal with stochastic differential equations such as (4.1), Itô calculus (introduced by K. Itô in 1944) is required. The fundamental result, on which this calculus is based, is the Itô lemma.

**Theorem 4.3** Let \( f : [0, T] \times \mathbb{R} \to \mathbb{R} \) be a function continuously differentiable in its first argument and twice continuously differentiable in its second argument. Then the dynamics of \( Y(t) = f(t, X(t)) \) are given by

```
$$ df(t, X(t)) = \partial_t f(t, X(t)) dt + \partial_2 f(t, X(t)) dX(t) + \frac{1}{2} \partial_2^2 f(t, X(t)) d\langle X \rangle(t) $$
```

where \( \partial_t \) denotes the derivative with respect to the first argument and \( d\langle X \rangle(t) = (dX(t))^2 \) is the quadratic variation of \( X \), calculated according to the rules \( (dt)^2 = 0 \), \( dt \cdot dW(t) = 0 \) and \( (dW(t))^2 = dt \).

Setting \( \mu(t, X(t)) \equiv \mu \) and \( \sigma(t, X(t)) \equiv \sigma \), the solution to (4.1) becomes

```
$$ X(t) = X(0) + \mu t + \sigma W(t) \qquad (4.3) $$
```

which is commonly termed generalised Brownian motion. In the Black/Scholes framework, proportional returns of a stock \( S(t) \) are modelled by a trend plus a random term, i.e.

```
$$ dS(t) = S(t)(\mu dt + \sigma dW(t)) \qquad (4.4) $$
```

Setting \( dX(t) \equiv dW(t) \) and \( f(t, X(t)) = e^{(\mu - \frac{1}{2}\sigma^2)t + \sigma X(t)} \) in the Itô lemma, one easily verifies that the geometric Brownian motion

```
$$ S(t) = S(0) \exp \left\{ \left( \mu - \frac{1}{2} \sigma^2 \right) t + \sigma W(t) \right\} \qquad (4.5) $$
```

solves (4.4).

### 4.2.1 The Black/Scholes partial differential equation

To value an option, Black and Scholes (1973) use an arbitrage pricing approach. Since the stock price is the only source of uncertainty in this framework, suppose that a European call option paying

```
$$ C(T, S(T)) = \max(0, S(T) - K) \qquad (4.6) $$
```

at time \( T \) has a time \( t \le T \) price \( C(t, S(t)) \), which is a function of time and the current stock price. Consider a portfolio in \( V(t, S(t)) \) consisting of a long position in the call and a short position in

```
$$ \Delta = \partial_2 C(t, S(t)) \qquad (4.7) $$
```

shares. Applying Theorem 4.3 to \( V(t, S(t)) = C(t, S(t)) - \Delta S(t) \), the stochastic terms cancel and

```
dV(t, S(t)) = \left( \partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 \right) dt \quad (4.8)
```

Thus, the portfolio is locally riskless and in order to avoid arbitrage must earn a return equal to the riskfree rate of interest \( r \). This results in the Black/Scholes partial differential equation (PDE)

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - \partial_2 C(t, S(t)) S(t)) \quad (4.9)
```

This PDE must hold for any derivative depending solely on \( S \). The type of derivative determines the terminal and boundary conditions under which (4.9) must be solved, e.g. (4.6) for a European call option. For some terminal/boundary conditions and some specifications of the underlying dynamics, (4.9) can be solved explicitly, e.g. for a European call or put option in the original Black/Scholes framework; in other cases one must resort to numerical methods, such as the finite difference schemes covered in Chapter 5.

### 4.2.2 The probabilistic approach

Alternatively, one can price an option by calculating the expected discounted payoff under the risk-neutral probabilities. The equivalence between the two approaches is established by the Feynman/Kac formula, which states that given the dynamics (4.1), under some technical conditions on \( \mu(\cdot, \cdot) \) and \( \sigma(\cdot, \cdot) \), the solution \( f(t, x) \) to the PDE

```
\partial_1 f(t, x) + \mu(t, x) \partial_2 f(t, x) + \frac{1}{2} \sigma^2(t, x) \partial_{2,2} f(t, x) = 0 \quad (4.10)
```

with the terminal condition \( f(T, x) = g(x) \), can be written as

```
f(t, x) = E[X(T)|X(t) = x] \quad (4.11)
```

Setting \( f(t, x) = e^{-(T-t)r} C(t, x) \), \( \mu(t, x) = xr \) and \( \sigma(t, x) = x\sigma \), (4.10) is equivalent to (4.9) and therefore

```
C(t, S(t)) = e^{-(T-t)r} E[C(T, S(T))|S(t)] \quad (4.12)
```

where \( S(t) \) evolves according to (4.4) with \( \mu = r \), i.e. the expectation is calculated using a probability measure under which the drift of the underlying asset is equal to the riskfree rate. This is called the risk-neutral or spot martingale measure, as the price process of any traded asset discounted by the riskfree rate must be a martingale to avoid the possibility of arbitrage. The continuously compounded savings account \( \beta(t) = \exp\{rt\} \) is the numeraire associated with this martingale measure.

Again, different derivatives can be priced by evaluating different payoffs inside the expectation. When (4.9) cannot be solved explicitly, this representation suggests Monte Carlo simulation as an alternative numerical method (see Chapter 7). In cases where it is possible to find a closed form solution, one may favour probabilistic methods to solve (4.12) instead of (4.9). Then it is often convenient to change probability measure to another, equivalent measure under which asset prices discounted by different numeraires are martingales. This is the continuous-time analogue of the probability measures associated with different numeraires in the discrete-time setting of Chapter 3. Recall in particular the interpretation of the Cox/Ross/Rubinstein binomial option pricing formula (3.12) in terms of the probability of exercise under different probability measures. In fact, in the Black/Scholes framework considered here, we have continuous-time analogues of all the results derived in the case of one period and a finite state space in Section 3.1.2\(^6\) Firstly, the market is complete in the Harrison and Pliska (1981, 1983) sense, that is, the terminal value of every contingent claim can be replicated with a self-financing portfolio strategy. Secondly, the absence of arbitrage is equivalent to the existence of a unique equivalent martingale measure for each valid choice of numeraire, leading to unique arbitrage-free prices for derivative financial instruments. A valid numeraire is any asset or self-financing portfolio strategy, the value of which is a strictly positive semimartingale.

Girsanov's Theorem establishes the link between equivalent probability measures. In what follows below, let E_P denote the expectation operator under the measure P. A probability measure Q is said to be equivalent to a probability measure P on a σ-field F if the two measures agree on null sets, i.e. for any A ∈ F, Q(A) = 0 implies P(A) = 0 and vice versa.

**Theorem 4.4** Let W be a standard d-dimensional Brownian motion on a probability space (Ω, F, P) with filtration {F_t}_{t∈[0,∞)}. Assume λ to be an adapted real-valued d-dimensional process such that the process

```
Z(t) := \exp \left\{ \sum_{i=1}^d \int_0^t \lambda_i(s) dW_i(s) - \frac{1}{2} \int_0^t \|\lambda(s)\|^2 ds \right\} (4.13)
```

is a martingale under the probability measure P. Define a process

```
\tilde{W}_i(t) := W_i(t) - \int_0^t \lambda_i(s) ds, \quad 1 \le i \le d, t \in [0, \infty). (4.14)
```

Then for each fixed T ∈ [0, ∞), the process {W̃_t, F_t, 0 ≤ t ≤ T} is a standard d-dimensional Brownian motion on (Ω, F_T, P̃_T), where P̃_T is a probability measure equivalent to P on F_T, defined by

```
\tilde{P}_T(A) := E_P[\mathbb{1}_A Z(T)] \quad \text{for all } A \in \mathcal{F}_T. (4.15)
```

6 For a rigorous treatment, see e.g. Musiela and Rutkowski (1997).
7 See Karatzas and Shreve (1991), p. 191.





概率测度 \(\bar{P}_T\) 也可以通过其 Radon/Nikodym 导数等价地定义

\[
\frac{d\bar{P}_T}{dP} = Z(T), \quad P\text{-a.s.} \tag{4.16}
\]

在变换度量下计算条件期望时，适用一个贝叶斯定理的版本：

### 定理 4.5
设 \(\bar{P}_T\) 相对于 \(P\) 的 Radon/Nikodym 导数由 (4.16) 给出，并考虑概率空间 \((\Omega, \mathcal{F}_T, P)\) 上的一个随机变量，该变量对 \(P\) 和 \(\bar{P}_T\) 都是可积的。此外，设 \(\sigma\)-代数 \(\mathcal{F}_t\) 是 \(\mathcal{F}_T\) 的子集。则

\[
E_{\bar{P}_T}[X(T)|\mathcal{F}_t] = \frac{E_P[X(T)Z(T)|\mathcal{F}_t]}{E_P[Z(T)|\mathcal{F}_t]} \tag{4.17}
\]

以下关键结果有助于通过变换度量/变换计价数来推导期权定价公式：

### 定理 4.6 (Geman, El Karoui 和 Rochet (1995))
设 \(S_0\) 为不支付股息的计价数，\(Q_0\) 为相应的鞅测度。设 \(S_1\) 为另一个严格正的资产价格过程。则存在一个等价概率测度 \(Q_1\)，其相对于 \(Q_0\) 的 Radon/Nikodym 导数定义如下

\[
\frac{dQ_1}{dQ_0}\bigg|_{\mathcal{F}_T} = \frac{S_0(0)S_1(T)}{S_1(0)S_0(T)}
\]

使得

- i) 相对于计价数 \(S_1\) 的基本证券价格是 \(Q_1\)-鞅。
- ii) 如果一个或有索赔在 \((S_0, Q_0)\) 下具有公平价格（由复制自融资组合策略的贴现价值过程的期望给出），那么它在 \((S_1, Q_1)\) 下也具有相同的公平价格，且复制自融资组合策略（简称“对冲策略”）相同。

为说明这一技术，考虑将 Black/Scholes 公式应用于货币期权的推导。设国内和外币的连续复利储蓄账户分别由

\[
\beta(t) = e^{rt}, \quad \tilde{\beta}(t) = e^{\tilde{r}t} \tag{4.18}
\]

在国内风险中性测度 \(Q\) 下，以每单位外币对应的国内货币单位计价的即期汇率 \(X\) 被假设遵循几何布朗运动

\[
X(t) = X(0) \exp \left\{ \mu t - \frac{1}{2} \sigma_X^2 t + \sigma_X W(t) \right\}. \tag{4.19}
\]

外币储蓄账户 \(\tilde{\beta}\) 是以外币计价的资产，而 \(X(t)\tilde{\beta}(t)\) 是以国内货币计价的资产。因此

\[
\frac{X(t)e^{\tilde{r}t}}{e^{rt}} = X(0)e^{(\mu - \tilde{r} - r)t} e^{\sigma_X W(t) - \frac{1}{2}\sigma_X^2 t} \tag{4.20}
\]

必须在 \(Q\) 下是一个鞅。因此必须有 \(\mu = r - \tilde{r}\)。考虑一个货币看涨期权，其在时间 \(T\) 支付 \(\max(0, X(T) - K)\)。在时间零，我们可以这样对其定价

\[
E_Q[e^{-rT} \max(0, X(T) - K)] = e^{-rT} E_Q[X(T) \mathbb{1}_{\{X(T) > K\}}] - e^{-rT} K E_Q[\mathbb{1}_{\{X(T) > K\}}] \tag{4.21}
\]

由 (4.19) 可得

\[
E[\mathbb{1}_{\{X(T) > K\}}] = N \left( \frac{\ln \frac{X(0)}{K} + (r - \tilde{r})T - \frac{1}{2}\sigma_X^2 T}{\sigma_X \sqrt{T}} \right) \tag{4.22}
\]

其中 \(N(\cdot)\) 是标准正态分布的累积分布函数。

为了计算 (4.21) 右侧的第一个期望，转换为外国风险中性测度 \(\tilde{Q}\)，计价数为 \(\tilde{\beta}(t) = e^{\tilde{r}t}\)：

\[
\frac{d\tilde{Q}}{dQ} = \frac{X(T)\tilde{\beta}(T)\beta(0)}{X(0)\tilde{\beta}(0)\beta(T)} = \exp \left\{ -\frac{1}{2}\sigma_X^2 T + \sigma_X W(T) \right\} \tag{4.23}
\]

因此，根据 Girsanov 定理，\(d\tilde{W}(t) = dW(t) - \sigma_X dt\)。在 \(\tilde{Q}\) 下，

\[
dX(t) = X(t)((r - \tilde{r})dt + \sigma_X^2 dt + \sigma_X d\tilde{W}) \tag{4.24}
\]

得到

\[
e^{-rT} E_Q[X(T) \mathbb{1}_{\{X(T) > K\}}] \tag{4.25}
\]

\[
= e^{-rT} E_{\tilde{Q}} \left[ X(T) \mathbb{1}_{\{X(T) > K\}} \frac{X(0)\tilde{\beta}(0)\beta(T)}{X(T)\tilde{\beta}(T)\beta(0)} \right] \tag{4.26}
\]

\[
= \frac{\beta(0)}{\beta(T)} \frac{X(0)\tilde{\beta}(0)\beta(T)}{\tilde{\beta}(T)\beta(0)} \tilde{Q}\{X(T) > K\} \tag{4.27}
\]

\[
= X(0)e^{-rT} N \left( \frac{\ln \frac{X(0)}{K} + (r - \tilde{r} + \frac{1}{2}\sigma_X^2)T}{\sigma_X \sqrt{T}} \right) \tag{4.28}
\]

因此 Black/Scholes 期权价格为\(^9\)

\[
X(0)e^{-rT} N(h_1) - K e^{-rT} N(h_2) \tag{4.29}
\]

\(^8\) 注意，即期汇率 \(X(t)\) 本身不是资产，因此仅用计价数贴现汇率本身并不能得到一个鞅。

\(^9\) 此版本的 Black/Scholes 公式最初由 Garman 和 Kohlhagen (1983) 推导。

其中

\[
h_{1,2} = \frac{\ln \frac{X(0)}{K} + (r - \tilde{r})T \pm \frac{1}{2}\sigma_X^2 T}{|\sigma_X|\sqrt{T}} \tag{4.30}
\]

同样，可以使用变换度量技术推导股票期权的经典 Black/Scholes 公式。然而，货币期权示例尤其具有说明性，因为——如第 3 章所示——计价数变换可以解释为从以国内货币计量价值转变为以外币计量价值。注意，\(N(h_1)\) 是期权在外国风险中性测度下实值的概率，而 \(N(h_2)\) 是期权在国内风险中性测度下实值的概率。

最后，考虑两个任意资产 \(X\) 和 \(Y\)，它们具有确定性的、时间相关的比例波动率，并支付连续股息收益率 \(d_x\) 和 \(d_y\)。将模型扩展到多个（任意相关）资产的同时随机动态的最简单方法是将 \(\sigma\) 重新解释为向量，将 \(W\) 重新解释为标准 \(d\) 维布朗运动（如定理 4.4 所示）。向量之间的任何乘法随后应解释为求和乘积，即

\[
\int_s^t \sigma(u)dW(u) = \sum_{i=1}^d \int_s^t \sigma^{(i)}(u)dW^{(i)}(u) \tag{4.31}
\]

其中上标 \((i)\) 分别表示波动率向量和 \(d\) 维布朗运动的第 \(i\) 个分量。在这种对 \(\sigma\) 和 \(W\) 的重新解释下，之前的推导保持不变（即它们对向量值的 \(\sigma\) 和 \(W\) 同样有效）。由于只有一个驱动所有资产价格过程的向量值布朗运动，无需显式处理相关性，大大简化了记法。然而，任何所需的相关性都可以通过适当选择波动率向量来实现：分别用 \(\sigma_X(t)\) 和 \(\sigma_Y(t)\) 表示资产 \(X\) 和 \(Y\) 的向量值波动率函数。资产动态的瞬时相关性由

\[
\rho_{XY}(t) = \frac{\sigma_X(t)\sigma_Y(t)}{\sqrt{\sigma_X^2(t)}\sqrt{\sigma_Y^2(t)}} \tag{4.32}
\]

而从时间 \(t\)（“现在”）看，\(\ln X(T)\) 和 \(\ln Y(T)\) 之间的相关性由

\[
\text{Corr}[\ln X(T), \ln Y(T)] = \frac{\int_t^T \sigma_x(s)\sigma_y(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds \int_t^T \sigma_y^2(s)ds}} \tag{4.33}
\]

在时间零投资于 \(X\) 并再投资所有股息的自融资策略的价值过程为 \(X(t)e^{d_x \cdot t}\)。类似于 (4.20)，无套利要求在国内即期鞅测度下，

\[
dX(t) = X(t)((r_d - d_x)dt + \sigma_x(t)dW(t)) \tag{4.34}
\]

\[
dY(t) = Y(t)((r_d - d_y)dt + \sigma_y(t)dW(t)) \tag{4.35}
\]

根据 Itô 引理

\[
X(t) = X(0) \exp \left\{ (r_d - d_x)t + \int_0^t \sigma_x(s)dW(s) - \frac{1}{2} \int_0^t \sigma_x^2(s)ds \right\} \tag{4.36}
\]

\[
Y(t) = Y(0) \exp \left\{ (r_d - d_y)t + \int_0^t \sigma_y(s)dW(s) - \frac{1}{2} \int_0^t \sigma_y^2(s)ds \right\} \tag{4.37}
\]

再次使用变换度量技术，可以证明

### 定理 4.7
在上述假设下，考虑一个在到期日 \(T\) 将 \(X\) 交换为 \(K\) 单位 \(Y\) 的期权，即一个收益为 \([X(T) - KY(T)]^+\) 的欧洲期权。

- 1. 时间 \(0 \le t \le T\) 时的期权价值由

\[
X(t)e^{-d_x(T-t)}N(h_1(t)) - KY(t)e^{-d_y(T-t)}N(h_2(t)) \tag{4.38}
\]

给出，其中

\[
h_{1,2}(t) = \frac{\ln \frac{X(t)}{KY(t)} + (d_y - d_x)(T-t) \pm \frac{1}{2} \int_t^T (\sigma_x(s) - \sigma_y(s))^2 ds}{\sqrt{\int_t^T (\sigma_x(s) - \sigma_y(s))^2 ds}} \tag{4.39}
\]

- 2. 该期权的对冲组合（以 \(X\) 和 \(Y\) 表示）由

\[
e^{-d_x(T-t)}N(h_1(t)) \quad \text{units of } X
\]

\[
e^{-d_y(T-t)}N(h_2(t))K \quad \text{units of } Y
\]

给出。

该定理涵盖所有标准欧洲期权作为特例。例如，货币看涨期权公式 (4.29) 可通过设置 \(d_x = \tilde{r}\)、\(\sigma_x(t) = \sigma_x\)（常数）、\(Y(t) = 1\)、\(d_y = r\) 和 \(\sigma_y(t) = 0\) 得到。若设置 \(X(t) = \bar{K}\)、\(d_x = r\)、\(\sigma_x = 0\) 和 \(K = 1\)，则可得到对 \(Y\) 的行权价为 \(\bar{K}\) 的看跌期权公式。

定理 4.7 允许连续股息收益率。第 3.2.4 节中引入的另外两种股息建模情况也可以轻松集成到公式中：由于看涨期权持有者在期权行权前不收到股息，而看跌期权持有者也不需要放弃任何股息，因此可以简单地通过减去（已知）未来股息的现值来调整当前资产价格 \(X(t)\) 和 \(Y(t)\)，这些股息将在策略对应于投资于外国储蓄账户 \(e^{\tilde{r}t}\) 之前支付，从而得到价值过程 \(X(t)e^{\tilde{r}t}\)，与之前一样。





欧式期权的到期日。$^{13}$ 假设资产 $X$ 在时间 $t < \tau < T$ 时支付固定股息 $\delta_x$。则看涨期权变为

$$(X(t) - \delta_x e^{-r(T-t)})N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.40)$$

with

$$h_{1,2} = \frac{\ln \frac{X(t) - \delta_x e^{-r(T-t)}}{K} + r(T - t) \pm \frac{1}{2} \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.41)$$

If one instead makes the modelling assumption that $X$ pays a *proportional* dividend of $\delta_x$ some time $\tau$ between $t$ and $T$, i.e. the amount paid as a dividend will be $\delta_x X(\tau)$, then the present value of this dividend is $\delta_x X(t)$ (regardless of $\tau$), and the call option formula becomes

$$(1 - \delta_x)X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \quad (4.42)$$

with

$$h_{1,2} = \frac{\ln \frac{(1-\delta_x)X(t)}{K} + r(T - t) \pm \int_t^T \sigma_x^2(s)ds}{\sqrt{\int_t^T \sigma_x^2(s)ds}} \quad (4.43)$$

### 4.2.3 随时间变化的利率和股息收益率

Theorem 4.7 is easily extended to deterministically time-varying interest rates and dividend yields. First of all, one should note that the distinction between interest rates and dividend yields is purely semantic in the context of the present model: E.g. when using Theorem 4.7 to price a call option on foreign currency, we set the dividend yield of $X$ to the foreign interest rate and the dividend yield of $Y$ to the domestic interest rate. The exchange rate $X(t)$ gives the value in domestic currency at time $t$ of a position in one unit of foreign currency, and foreign currency generates income at the foreign rate of interest, while the “strike” $Y$ is paid in domestic currency, a position in which generates income at the domestic rate of interest. Making the domestic and foreign continuously compounded spot interest rates $r$ and $\bar{r}$ deterministically time-varying, one unit of domestic currency invested at time $t$ accumulates to

$$\exp \left\{ \int_t^T r(s)ds \right\}$$

at $T$, while the value in domestic currency at time $T$ of one unit of foreign currency invested at time $t$ is

$$X(T) \exp \left\{ \int_t^T \bar{r}(s)ds \right\}$$

As long as $r$ and $\tilde{r}$ are deterministic,$^{14}$ we can replace $(T - t)d$ in Theorem 4.7 by $\int_t^T r(s)ds$ to obtain the currency call option formula

$X(t) \exp \left\{ - \int_t^T r(s)ds \right\} \mathcal{N}(h_1(t)) - K \exp \left\{ - \int_t^T r(s)ds \right\} \mathcal{N}(h_2(t))$ (4.44)

with

$h_{1,2}(t) = \frac{\ln \frac{X(t)}{K} + \int_t^T (r(s) - \tilde{r}(s)) ds \pm \frac{1}{2} \int_t^T \sigma_X^2(s)ds}{\sqrt{\int_t^T \sigma_X^2(s)ds}}$ (4.45)

or in terms of the zero coupon bond prices (discount factors)

$B(t, T) = \exp \left\{ - \int_t^T r(s)ds \right\}$ (4.46)

one can write (4.44) as

$B(t, T) \left( \frac{X(t)\tilde{B}(t, T)}{B(t, T)} \mathcal{N}(h_1(t)) - K \mathcal{N}(h_2(t)) \right)$ (4.47)

with

$h_{1,2}(t) = \frac{\ln \frac{X(t)\tilde{B}(t, T)}{B(t, T)} \pm \frac{1}{2} \int_t^T \sigma_X^2(s)ds}{\sqrt{\int_t^T \sigma_X^2(s)ds}}$ (4.48)

Written in this form, this is the Black (1976) formula for a currency call option.

## 4.3 具有解析解的异国期权

An option to exchange one asset for another, the option priced in Theorem 4.7 would commonly be considered an “exotic” option, as opposed to the standard “plain vanilla” European calls and puts. However, this case also illustrated how standard options are special cases of a more general, “exotic” payoff structure. Skipper and Buchen (2003) took this to the next level with their “Quintessential Option Pricing Formula.”$^{15}$ It covers a very large class of derivatives, the payoff of which may depend on several underlying assets and several *event dates*, e.g. discrete barrier or lookback monitoring dates. For derivatives with continuous monitoring, the work of Buchen and Konstandatos$^{16}$ points the way toward a similarly comprehensive framework.$^{17}$

14 Chapter 8 shows how to extend this to stochastic interest rates.
15 See also Buchen (2012).
16 See Buchen (2001), Konstandatos (2004, 2008) and Buchen and Konstandatos (2005).
17 As will be seen in what follows, the formulae for the case of discrete “event dates” can be written to allow for a non-flat term structure of interest rates and time-varying (but still deterministic) volatility. For the continuous monitoring case, this is not straightforward; see, for this case, Ait-Sahalia and Carr (1997) for the standard literature on closed form solutions for exotic option (see e.g. Zhang (1998)) and restrict ourselves to constant interest rates and constant volatility.

In either case, a generalisation of binary options$^{18}$ is used to form the building blocks from which the exotic options are assembled. This leads intuitively to a highly flexible approach to implementing exotic option pricing formulae.

18 These derivatives are also known as digital options.

### 4.3.1 M-二元期权与“五要素期权定价公式”

Consider a set of assets \(X_i, i = 1, ..., N\), with dividend yield \(d_X\). As discussed in Section 4.2.3, we generalise the previously used dynamics (4.36) by allowing for deterministically time-varying interest rates and dividend yields.$^{19}$ In analogy to zero coupon bond prices, define the “dividend discount factors”

\(D_l(t, T) = \exp \left\{ - \int_t^T d_X(s) ds \right\}\) (4.49)

Under the risk neutral measure, the assets follow the dynamics

\(X_l(t) = \frac{X_l(0)D_l(0, t)}{B(0, t)} \exp \left\{ \int_0^t \sigma_X(s) dW(s) - \frac{1}{2} \int_0^t \sigma_X^2(s) ds \right\}\) (4.50)

Skipper and Buchen (2003) define an M-Binary as a derivative financial instrument, the payoff of which depends on the prices of a subset of the assets \(X_i\) observed at a set of discrete times \(T_k, k = 1, ..., M\), and can be represented as

\(V_{T_M} = \underbrace{\left( \prod_{j=1}^n (X_{\tilde{i}(j)}(T_{\tilde{k}(j)}))^{\alpha_j} \right)}_{\text{payoff amount}} \underbrace{\prod_{l=1}^m \mathbb{I} \left\{ S_{l,l} \prod_{j=1}^n (X_{\tilde{i}(j)}(T_{\tilde{k}(j)}))^{A_{l,j}} > S_{l,l} a_l \right\}}_{\text{payoff indicator}}\) (4.51)

The M-Binary is a European derivative in the sense that payoff is assumed to occur at time \(T_M\). \(n\) is the payoff dimension, i.e. the number of (asset, time) combinations, on which the payoff of the M-Binary depends. Thus \(1 \le n \le N \cdot M\) and the index mapping functions \(\tilde{i}(\cdot)\) and \(\tilde{k}(\cdot)\) serve to select (asset, time) combinations from the \(X \times T\) set of possible combinations. \(m\) is the exercise dimension, i.e. the number of indicator functions of events determining whether a payoff occurs or not. The payoff amount must be representable as a product of powers \(\alpha_j\) of asset prices.$^{20}$ Similarly, the indicator functions condition on the product of (possibly different) powers \(A_{l,j}\) of asset prices being greater than some constants \(a_l\), where this inequality can be reversed by setting \(S_{l,l} = -1\) (instead of \(S_{l,l} = 1\) for the “greater than” case). The products of powers of lognormally distributed asset prices are also

19 Skipper and Buchen (2003) assume constant r, d and \(\sigma\), but their results are immediately applicable to the case of time-dependent interest rates, dividend yields and volatilities. Chapter 8 shows how to integrate stochastic interest rates into the present setting.
20 This is also excluded by this representation: the arithmetic average or Asian option. This option does not have a closed form solution; it is priced numerically in Chapter 7.

lognormal, allowing one to calculate the time \( t < T_1 \) value of the M-Binary as

\( V_i = B(t, T_m) E[V_{T_m}] = \beta N_m(Sh; SCS) \prod_{j=1}^n (X_{i(j)}(t))^{\alpha_j} \quad (4.52) \)

where \( N_m(\cdot; SCS) \) is the cumulative distribution function of the \( m \)-variate normal distribution with mean 0 and covariance matrix \( SCS \), and

\(\begin{aligned} \beta &= B(t, T) \exp \left\{ \alpha^\top \mu + \frac{1}{2} \alpha^\top \Gamma \alpha \right\} & \text{scalar} \\ h &= D^{-1}(\ell + A(\mu + D \alpha)) & \text{vector} \\ C &= D^{-1}(A \Gamma A^T) D^{-1} & \text{matrix} \end{aligned}\)

\( A \) and \( S \) are matrices and \( \alpha \) is a vector as per (4.51), and \( \mu \) is an \( n \)-dimensional vector with

\( \mu_j = - \ln \frac{B(t, T_{k(j)})}{T_{k(j)}(t, T_{k(j)})} - \frac{1}{2} \int_t^{T_{k(j)}} \sigma^2_{X_{i(j)}}(s) ds \quad (4.53) \)

\( \Gamma \) is the \( n \times n \) covariance matrix of logarithmic asset prices for the \( n \) (asset,time) combinations, i.e.,

\( \Gamma_{jl} = \int_t^{\min(T_{k(j)}, T_{k(l)})} \sigma_{X_{i(j)}}(s) \sigma_{X_{i(l)}}(s) ds \quad (4.54) \)

Furthermore, \( \ell \) is an \( m \)-dimensional vector with

\( \ell_i = \left( \sum_{j=1}^n A_{ji} \ln X_{i(j)}(t) \right) - \ln a_i \quad (4.55) \)

Lastly, \( D \) is an \( m \times m \) diagonal matrix given by

\( D^2 = \text{diag}(A \Gamma A^T) \quad (4.56) \)

### 4.3.2 行权维度为一的 M-二元期权

In (4.52), the dimension of the required normal distribution is the *exercise dimension*, i.e. the number of indicator functions multiplied together to form the “payoff indicator”. For a substantial number of common exotic payoffs, this dimension is one, and thus only a univariate normal distribution is required to price these options.

The simplest M-Binary is a cash-or-nothing option with payoff

\( \mathbb{I}\{S X_1(T_1) > a_1\} \quad (4.57) \)

i.e. we have \( N = M = n = m = 1 \) and

\( \alpha = 0 \quad A = 1 \quad a = a_1 \quad i(1) = 1 \quad \bar{k}(1) = 1 \)

where \( S = 1 \) or \( -1 \) depending on whether we have an “up” or “down” type


二元。遵循 Buchen 和 Konstandatos (2005) 使用的记号，我们将 (4.57) 在时间 \( t \) 的值写为

\( B_{a_1}^S(X_1(t), \tau) = B(t, t+\tau) E [\mathbb{I}\{SX_1(T_1) > a_1\}] \\
= B(t, T_1) \mathcal{N} \left( S \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \right) \) (4.58)

与 \(\tau = T_1 - t\) 为距离到期的时间。

资产或无期权的收益为

\( X_1(T_1)\mathbb{I}\{SX_1(T_1) > a_1\} \) (4.59)

相同，只是这里 \(\alpha = 1\)。因此 (4.59) 在时间 \( t \) 的值为

\( A_{a_1}^S(X_1(t), \tau) = X_1(t) D_1(t, T_1) \mathcal{N} \left( S \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \right) \) (4.60)

持有一单位"上行"（4.59）的多头头寸并持有 \( a_1 \) 单位"上行"（4.57）的空头头寸，将产生行权价为 \( a_1 \) 的 \( X_1 \) 欧洲看涨期权的收益，即

\( X_1(T_1)\mathbb{I}\{SX_1(T_1) > a_1\} - a_1\mathbb{I}\{SX_1(T_1) > a_1\} \) (4.61)

并应用 (4.52) 得到当前设置下的 Black-Scholes 公式，即

\( X_1(t) D_1(t, T_1) \mathcal{N}(h') - B(t, T_1) a_1 \mathcal{N}(h) \)

与

\( h' = \frac{\ln \frac{X_1(t) D_1(t, T_1)}{a_1 B(t, T_1)} + \frac{1}{2} \int_t^{T_1} \sigma_{X_1}^2(s) ds}{\sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds}} \\
\( h = h' - \sqrt{\int_t^{T_1} \sigma_{X_1}^2(s) ds} \)

设置 \( S = -1 \) 并反转多头和空头头寸，将得到相应的看跌期权。对于一种期权，以 \( K_2 \) 单位的资产 \( X_2 \) 交换取得 \( K_1 \) 单位的资产 \( X_1 \)，通过设置 \( N = n = 2, M = m = 1, i(t) = i, \hat{k}(k) = 1 \) 定义两个 M-二元 \( V^{(1)} \) 和 \( V^{(2)} \)，并

\( \alpha^{(1)} = \binom{1}{0} \quad S^{(1)} = 1 \quad A^{(1)} = (1-1) \quad a^{(1)} = \frac{K_2}{K_1} \\
\alpha^{(2)} = \binom{0}{1} \quad S^{(2)} = 1 \quad A^{(2)} = (1-1) \quad a^{(2)} = \frac{K_2}{K_1} \)

使用 (4.52) 计算 \( K_1 V_t^{(1)} - K_2 V_t^{(2)} \) 的值，得到定理 4.7 的交换期权定价公式。

*离散几何均值期权。* 这些衍生品赋予持有者在离散时间点 \( T_k \) 观察到的资产价格几何均值的交换权，即

\(\bar{X}_{\text{Geo}}(T_{\bar{N}}) = \sqrt[\bar{N}]{\prod_{k=1}^{\bar{N}} X(T_k)}\) (4.62)

用于交换现金金额（“固定行权价”情况）或到期时标的资产的价值（“浮动行权价”情况）。因此，时间 \( T_N \) 的收益由以下给出

\(\left( \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} - K \right) \mathbb{I} \left\{ \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} > K \right\}\) (4.63)

和

\(\left( X(T_{\bar{N}}) - K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right) \mathbb{I} \left\{ X(T_{\bar{N}}) > K \prod_{k=1}^{\bar{N}} X(T_k)^{1/\bar{N}} \right\}\) (4.64)

分别。如果期权已经存在一段时间，当前基于 \(\bar{N}\) 次观测的几何均值为 \(\bar{X}_{\text{Geo}}(t)\)，那么，假设还有 \( N \) 次观测将随后进行，(4.62) 变为

\(X_{\text{Geo}}(T_{\bar{N}}) = (X_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} \prod_{k=1}^{\bar{N}} X(T_k)^{\frac{1}{\pi+N}}\) (4.65)

收益表达式相应变化。对于后一种更一般的情况，我们将固定行权价几何平均期权的价格写为

\((\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(1)} - K V_t^{(2)}\) (4.66)

以及浮动行权价几何平均期权的价格为

\(V_t^{(1)} - K(\bar{X}_{\text{Geo}}(t))^{\frac{\pi}{\pi+N}} V_t^{(2)}\) (4.67)

其中，(4.52) 的输入用于在两种情况下分别计算 \( V_t^{(1)} \) 和 \( V_t^{(2)} \)，如表 4.1 所示。

*远期起始期权。* 这些是到期时间为 \( T_2 \) 的期权，其行权价设定为在某个（预先确定的）未来日期 \( T_1 < T_2 \) 观察到的资产价格 \( X_1(T_1) \)。因此，远期起始看涨期权在时间 \( T_2 \) 的收益为

\(\max(X_1(T_2) - X_1(T_1), 0)\)

并且 Skipper/Buchen 的输入为 \( N = 1, M = n = 2, m = 1, \bar{i}(i) = 1, \bar{k}(k) = k \),

\(S = 1 \quad A = (-1 \ 1) \quad a = 1\)

| | 固定行权价 | | 浮动行权价 | |
|---|---|---|---|---|
| | V<sup>(1)</sup> | V<sup>(2)</sup> | V<sup>(1)</sup> | V<sup>(2)</sup> |
| 资产数量 N = | 1 | | 1 | |
| 收益维度 n = | $\bar{N}$ | | $\bar{N}$ | |
| 观测时间数量 M = | $\bar{N}$ | | $\bar{N}$ | |
| 行权维度 m = | 1 | | 1 | |
| 资产索引映射 \(\tilde{i}(i) = \) | 1 | | 1 | |
| 时间索引映射 \(\tilde{k}(k) = k \) | k | | k | |
| 收益幂 \(\alpha\) | $\frac{1}{N+\bar{N}}$ | 0 | $\alpha_{\bar{N}} = 1$<br>$\alpha_{i \neq \bar{N}} = 0$ | $\frac{1}{N+\bar{N}}$ |
| 符号矩阵 S | 1 | 1 | 1 | 1 |
| 指示函数幂 A | $\frac{1}{N+\bar{N}}$ | $\frac{1}{N+\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ | $A_{1,\bar{N}} = 1 - \frac{1}{\bar{N}}$<br>$A_{1,j \neq \bar{N}} = -\frac{1}{\bar{N}}$ |
| 阈值 a | $K(\bar{X}_{\text{Geo}}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{\frac{N}{N+\bar{N}}}$ | $K(\bar{X}_{\text{Geo}}(t))^{-\frac{\bar{N}}{N+\bar{N}}}$ |

表 4.1 使用 Skipper/Buchen 公式计算固定和浮动行权价离散监测几何平均期权价格的输入。

并且收益幂分别为，

\(\alpha^{(1)} = \binom{0}{1} \text{ and } \alpha^{(2)} = \binom{1}{0}\)

用于时间 \(t\) 期权价格中的 M-二元 \(V^{(1)}\) 和 \(V^{(2)}\)，由以下给出

\(S(V_t^{(1)} - V_t^{(2)})\)

对于远期起始看跌期权，所有输入保持不变，除了 \(S = -1\)。

### 4.3.3 具有更高行权维度的 M-二元

离散监测障碍期权。这些期权的收益指示函数取决于标的资产价格在期权存续期间是否在任何监测时间突破了预设障碍。例如，资产 \(X_1\) 上行权价为 \(K\)、障碍为 \(H\) 的向下敲出看涨期权的收益可以写为

\((X(T_M) - K)\mathbb{I}\{X(T_M) > K\} \prod_{k=1}^M \mathbb{I}\{X(T_k) > H\} \quad (4.68)\)

即，该期权的收益与欧洲看涨期权相同，当且仅当资产价格在所有监测时间均高于障碍（否则期权被"敲出"而无价值）。因此，该期权的行权维度为 \(m = M + 1\)。

相反，如果期权仅在资产价格在所有监测时间均低于障碍时支付，则称为向上敲出期权。由于向上敲出和向下敲出既可以是看涨期权也可以是看跌期权，因此总共有四种不同的"敲出"期权，其 Skipper/Buchen 输入分别列于表 4.2 和表 4.3 中。

或者，与被"敲出"不同，期权也可以被"敲入"，即期权的收益与欧洲期权相同，当且仅当障碍在至少一个监测时间被突破。此条件不符合 M-二元框架。然而，敲出期权与相应敲入期权之和等于相应标准期权的观察，例如

向下敲出看涨期权 + 向下敲入看涨期权 = 标准欧洲看涨期权

这使得敲入期权可以定价为标准期权与敲出期权之差，从而使我们能够对所有八种可能的障碍期权进行定价。

21 严格来说，这随后需要评估一个非常高维的多元正态分布，但可以通过仅关注协方差矩阵最显著的特征值来降低维度（参见第 4.4 节）。在极限情况下，对于连续监测的障碍，得到的公式可以用一元标准正态分布的累积分布函数表示（参见第 4.3.5 节）。



表 4.2. 使用 Skipper/Buchen 公式计算离散监控下行触出障碍期权价格的输入。期权值对看涨期权由 $V^{(1)} - K V^{(2)}$ 给出，对看跌期权由 $K V^{(2)} - V^{(1)}$ 给出。

| | 看涨 $V^{(1)}$ | 看涨 $V^{(2)}$ | 看跌 $V^{(1)}$ | 看跌 $V^{(2)}$ |
|---|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 | 1 |
| 支付维度 $n =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 观察时间数量 $M =$ | $M$ | $M$ | $M$ | $M$ |
| 行权维度 $m =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 | 1 |
| 时间索引映射 $k(k) =$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } 1 \le k \le M \\ M & \text{if } k = M + 1 \end{cases}$ |
| | $V^{(1)}$ | $V^{(2)}$ | $V^{(1)}$ | $V^{(2)}$ |
| 支付幂 $\alpha$ | $\alpha_{M+1} = 1 \quad \alpha_{j \neq M+1} = 0$ | $\alpha_j = 0$ | $\alpha_{M+1} = 1 \quad \alpha_{j \neq M+1} = 0$ | $\alpha_j = 0$ |
| 符号矩阵 $S$ | $S_{j,j} = 1$ | $S_{j,j} = 1$ | $S_{j,j} = \begin{cases} 1 & \text{if } j \le M \\ -1 & \text{if } j = M + 1 \end{cases}$ | $S_{j,j} = \begin{cases} 1 & \text{if } j \le M \\ -1 & \text{if } j = M + 1 \end{cases}$ |
| 指示幂 $A$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ | $A_{j,l} = 1$ |
| 阈值 $a$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ | $a_{M+1} = K \quad a_{j \neq M+1} = H$ |

表 4.3 使用 Skipper/Buchen 公式计算离散监控上行触出障碍期权价格的输入。期权值对看涨期权由 \( V^{(1)} - KV^{(2)} \) 给出，对看跌期权由 \( KV^{(2)} - V^{(1)} \) 给出。

| | 看涨 $V^{(1)}$ | 看涨 $V^{(2)}$ | 看跌 $V^{(1)}$ | 看跌 $V^{(2)}$ |
|---|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 | 1 |
| 支付维度 $n =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 观察时间数量 $M =$ | $M$ | $M$ | $M$ | $M$ |
| 行权维度 $m =$ | $M + 1$ | $M + 1$ | $M + 1$ | $M + 1$ |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 | 1 |
| 时间索引映射 $\bar{k}(k) =$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ | $\begin{cases} k & \text{if } k \le M \\ M & \text{if } k = M + 1 \end{cases}$ |
| | $V^{(1)}$ | $V^{(2)}$ | $V^{(1)}$ | $V^{(2)}$ |
| 支付幂 $\alpha$ | $\alpha_{M+1} = 1 \\ \alpha_{i \neq M+1} = 0$ | $\alpha_j = 0$ | $\alpha_{M+1} = 1 \\ \alpha_{i \neq M+1} = 0$ | $\alpha_j = 0$ |
| 符号矩阵 $S$ | $S_{i,j} = \begin{cases} -1 & \text{if } j \le M \\ 1 & \text{if } j = M + 1 \end{cases}$ | $S_{i,j} = \begin{cases} -1 & \text{if } j \le M \\ 1 & \text{if } j = M + 1 \end{cases}$ | $S_{i,j} = -1$ | $S_{i,j} = -1$ |
| 指示幂 $A$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ | $A_{i,l} = 1$ |
| 阈值 $a$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ | $a_{M+1} = K \\ a_{i \neq M+1} = H$ |

表 4.4 使用 Skipper/Buchen 公式计算看涨对看涨复合期权价格的输入。

| | $V^{(1)}$ | $V^{(2)}$ | $V^{(3)}$ |
|---|---|---|---|
| 资产数量 $N =$ | 1 | 1 | 1 |
| 支付维度 $n =$ | 2 | 2 | 1 |
| 观察时间数量 $M =$ | 2 | 2 | 1 |
| 行权维度 $m =$ | 2 | 2 | 1 |
| 资产索引映射 $i(i) =$ | 1 | 1 | 1 |
| 时间索引映射 $k(k) =$ | $k$ | $k$ | 1 |
| 支付幂 $\alpha$ | $\begin{pmatrix} 0 & 0 \end{pmatrix}$ | $\begin{pmatrix} 0 & 0 \end{pmatrix}$ | 0 |
| 符号矩阵 $S$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | 1 |
| 指示幂 $A$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | 1 |
| 阈值 $a$ | $\begin{pmatrix} a_1 & a_2 \end{pmatrix}$ | $\begin{pmatrix} a_1 & a_2 \end{pmatrix}$ | $a_1$ |

复合期权。这些是期权的期权，例如，看涨对看涨复合期权赋予持有者在时间 \( T \) 以现金金额 \( K_1 \) 购买看涨期权的权利，该看涨期权基于某资产 \( X_1 \)，在时间 \( T_2 > T_1 \) 到期，行权价为 \( K_2 \)。如果在时间 \( T_1 \) 该期权价值高于 \( K_1 \)，持有者将行使购买 \( T_2 \) 期权的权利。为了用 M-Binaries 表示复合期权，必须用涉及 \( X_1(T_1) \) 的不等式来表达此条件。由于时间 \( T_1 \) 时基于 \( X_1 \) 的 \( T_2 \) 期权价值关于 \( X_1(T_1) \) 单调，我们可以（通过简单的根搜索）找到一个 \( a_1 \)，使得对于任何 \( X_1(T_1) > a_1 \)，持有者都将行使复合期权。看涨对看涨复合期权在时间 \( T_2 \) 的支付则变为^22

\[
(X_1(T_2) - K_2)\mathbb{I}\{X_1(T_2) > K_2\}\mathbb{I}\{X_1(T_1) > a_1\} - \frac{K}{B(T_1, T_2)}\mathbb{I}\{X_1(T_1) > a_1\} \quad (4.69)
\]

因此，复合期权由三个 M-Binaries 组成，前两个涉及二元正态分布。表 4.4 列出了该期权的 Skipper/Buchen 输入。其他三个一阶^23 复合期权仅在符号矩阵 \( S \) 以及三个 M-Binaries \( V^{(1)} \)、\( V^{(2)} \) 和 \( V^{(3)} \) 组合形成期权价格的方式上有所不同。为了计算这些选项在时间 $t < T_1$ 时的价值，我们设

看涨对看涨: $V_t^{(1)} - K_2 V_t^{(2)} - K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)}$
$S^{(1)} = S^{(2)} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} \quad S^{(3)} = 1$

看涨对看跌: $K_2 V_t^{(2)} - V_t^{(1)} - K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)}$
$S^{(1)} = S^{(2)} = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix} \quad S^{(3)} = -1$

看跌对看涨: $K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)} - (V_t^{(1)} - K_2 V_t^{(2)})$
$S^{(1)} = S^{(2)} = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \quad S^{(3)} = -1$

看跌对看跌: $K_1 \frac{B(t, T_1)}{B(t, T_2)} V_t^{(3)} + (V_t^{(1)} - K_2 V_t^{(2)})$
$S^{(1)} = S^{(2)} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \quad S^{(3)} = 1$

将 (4.52) 应用于这些输入，得到了 Geske (1979) 首先推导的复合期权公式。

### 4.3.4 极大值或极小值期权

双色彩虹期权。这些期权是两个资产的最大值或最小值的看涨期权或看跌期权。例如，两个资产最大值的看涨期权的支付由

\[
\max(\max(X_1(T_1), X_2(T_1)) - K, 0) \quad (4.70)
\]

表 4.5 使用 Skipper/Buchen 公式计算两个资产最大值看涨期权价格的输入。期权值可表示为 \( V^{(1)} + V^{(2)} - K(V^{(3)} + V^{(4)}) \) 或 \( V^{(1)} + V^{(2)} - K(V^{(5)} + V^{(6)} - V^{(7)}) \)。

| | $V^{(1)}$ | $V^{(2)}$ | $V^{(3)}$ | $V^{(4)}$ | $V^{(5)}$ | $V^{(6)}$ | $V^{(7)}$ |
|---|---|---|---|---|---|---|---|
| 资产数量 $N =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 支付维度 $n =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 观察时间数量 $M =$ | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 行权维度 $m =$ | 2 | 2 | 2 | 2 | 1 | 1 | 2 |
| 资产索引映射 $\bar{\imath}(j) =$ | $j$ | $j$ | $j$ | $j$ | 1 | 2 | $j$ |
| 时间索引映射 $\bar{k}(k) =$ | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 支付幂 $\alpha$ | $(1 \ 0)$ | $(0 \ 1)$ | $(0 \ 0)$ | $(0 \ 0)$ | 0 | 0 | $(0 \ 0)$ |
| 符号矩阵 $S$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | $S_{i,j} = 1$ | | | |
| 指示幂 $A$ | $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$ | $\begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}$ | $\begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$ | 1 | 1 | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ |
| 阈值 $a$ | $(1 \ K)$ | $(1 \ K)$ | $(1 \ K)$ | $(1 \ K)$ | $K$ | $K$ | $(K \ K)$ |




使用指示函数记法，这可以写成

```
X_1(T_1) \left\{ \frac{X_1(T_1)}{X_2(T_1)} > 1 \right\} \mathbb{I}\{X_1(T_1) > K\}
\underbrace{}_{V_{T_1}^{(1)}}
+ X_2(T_1) \mathbb{I} \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\} \mathbb{I}\{X_2(T_1) > K\}
\underbrace{}_{V_{T_1}^{(2)}}
- K \mathbb{I} \left\{ \frac{X_1(T_1)}{X_2(T_1)} > 1 \right\} \mathbb{I}\{X_1(T_1) > K\} - K \mathbb{I} \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\} \mathbb{I}\{X_2(T_1) > K\}
\underbrace{}_{V_{T_1}^{(3)}} \underbrace{}_{V_{T_1}^{(4)}}
```

注意，\(V^{(3)}\) 和 \(V^{(4)}\) 中的支付事件是不相交的（即互斥的），我们可以写成

```
\left( \left\{ \frac{X_1(T_1)}{X_2(T_1)} > 1 \right\} \cap \{X_1(T_1) > K\} \right) \cup \left( \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\} \cap \{X_2(T_1) > K\} \right)
= \left( \left\{ \frac{X_1(T_1)}{X_2(T_1)} > 1 \right\} \cup \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\} \right) \cap \{X_1(T_1) > K\} \cup \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\}
\cap \left( \left\{ \frac{X_1(T_1)}{X_2(T_1)} > 1 \right\} \cup \{X_2(T_1) > K\} \right) \cap (\{X_1(T_1) > K\} \cup \{X_2(T_1) > K\})
= \Omega \cap \left( \{X_1(T_1) > K\} \cup \{X_2(T_1) > K\} \cup \left\{ \frac{X_2(T_1)}{X_1(T_1)} \ge 1 \right\} \right)
\cap \left( \{X_1(T_1) > K\} \cup \{X_2(T_1) > K\} \cup \left\{ \frac{X_2(T_1)}{X_1(T_1)} > 1 \right\} \right)
= (\{X_1(T_1) > K\} \cup \{X_2(T_1) > K\})
\cap (\{X_1(T_1) > K\} \cup \{X_2(T_1) > K\})
```

因此

```
K(V_{T_1}^{(3)} + V_{T_1}^{(4)}) = K \mathbb{I} \{ \{X_1(T_1) > K\} \cup \{X_2(T_1) > K\} \}
= K \underbrace{\mathbb{I} \{X_1(T_1) > K\}}_{V_{T_1}^{(3)}} + K \underbrace{\mathbb{I} \{X_2(T_1) > K\}}_{V_{T_1}^{(4)}}
- K \underbrace{\mathbb{I} \{X_1(T_1) > K\} \mathbb{I} \{X_2(T_1) > K\}}_{V_{T_1}^{(7)}}
```

将一个双变量正态累积分布函数的计算替换为两个一元正态累积分布函数的计算，在计算上稍微高效一些。\(V_{T_1}^{(4)}\) 到 \(V_{T_1}^{(7)}\) 的 Skipper/Buchen 输入见表 4.5。

### 推广。

Skipper 和 Buchen (2003) 提供了一个有用的定理，允许对取决于一组资产价格最大值或最小值的或有支付进行统一处理。直接用 (4.51) 中的 M-Binary 支付记法表示，它如下

## 定理 4.8

设 $X$ 如在 (4.51) 中，且 $K$ 为正标量。那么 $X_{l(p)}(T_{k(p)})$ 是所有 $X_{l(\cdot)}(T_{k(\cdot)})$ 和 $K$ 的最大值（resp. 最小值），当且仅当

\(\prod_{l=1}^m \mathbb{I} \left\{ S_{l,l} \prod_{j=1}^n X_{l(j)}^{A_{l,j}}(T_{k(j)}) > S_{l,l} a_l \right\} = 1 \quad (4.71)\)

其中对所有 $l$，$S_{l,l} = 1$ 对应最大值，$S_{l,l} = -1$ 对应最小值，且

\(A_{l,j} = \left\{ \begin{array}{ll} 1 & \text{if } j=p \\ -1 & \text{if } l=j \neq p \\ 0 & \text{otherwise} \end{array} \right. \quad a_l = \left\{ \begin{array}{ll} K & \text{if } l=p \\ 1 & \text{if } l \neq p \end{array} \right.\)

支付维度 $n$ 和行权维度 $m$，以及索引映射函数 $\iota(\cdot)$ 和 $\bar{k}(\cdot)$，由特定的支付确定。例如，当有 $N$ 种资产 $X_t$ 在单一时间点 $T_1$ 观察到，且支付由特定资产 $X_p(T_1)$ 的一单位给出，条件是 $X_p(T_1)$ 是所有 $X_i(T_1)$ 和 $K$ 的最大值，那么我们就有 Skipper 和 Buchen (2003) 所称的 *quality binary* 的情况。然后，为了使用 (4.52) 和上述定理对该支付进行定价，设置 $M=1, m=N, n=N$ 并

\(\tilde{\iota}(i) = i \quad \bar{k}(k) = 1 \quad \alpha_j = \left\{ \begin{array}{ll} 1 & \text{if } j=p \\ 0 & \text{if } j \neq p \end{array} \right.\)

用 $Q_t^T(X, K, p)$ 表示第 $p$ 种资产作为现金金额 $K$ 和 $n$ 种资产价格 $X_{i(t)}(T_{\bar{k}(t)})$（组装成 $n$ 维向量 $X$）的最大值的 quality binary 在时间 $t$ 的价格，并用 $Q_t^T(X, K, p)$ 表示相应的最小值 quality binary 的价格。这些随后可用作构建块，以组装某些 *multicolour rainbow options* 的价格。在 Rubinstein (1991) 考虑的支付中，Skipper 和 Buchen (2003) 表明有两种类型可以用 quality binaries 来表示：Best/worst options 和对多种资产最大值或最小值的 calls/puts。

### 最优和最劣期权。

这些期权支付现金金额 $K$ 和一组 $N$ 种资产价格 $X_i(T_1)$ 的最大值（“最优”）或最小值（“最劣”）。The$^{24}$ Rubinstein (1991) 给出了 *two-colour rainbow options* 的公式。对于这种情况，如同前一段所述，Skipper-Buchen 公式得出相同的结果。然而，Rubinstein 考虑的一种支付无法用乘积形式 (4.51) 表示，特别是，对多种类似行权价的期权的最大值或最小值的期权。构成这些支付的对数正态随机变量的和和/或差不是对数正态的，对于这些情况没有封闭形式的定价公式。time \( t \) value of a "best" option is given by

```
\(\sum_{p=1}^N Q_t^+(X, K, p) + K V_t^-\)
```

where \( K V_t^- \) represents the value of the cash amount \( K \) paid if

```
\(\max_{1 \le i \le N} X_i(T_t) < K\)
```

\( V_t^- \) 按照定理 4.8 的思路计算，但设置 \( S_{l,t} = -1 \) 和

```
\( A_{l,j} = \begin{cases} 1 & \text{if } l = j \\ 0 & \text{otherwise} \end{cases} \quad a_l = K \forall l \)
```

with \( M=1, m=N, n=N \) and

```
\(\bar{i}(i) = i \quad \bar{k}(k) = 1 \quad \alpha_j = 0 \forall j\)
```

同样，time \( t \) value of a "worst" option is

```
\(\sum_{p=1}^N Q_t^-(X, K, p) + K V_t^+\)
```

with \( V_t^+ \) defined as \( V_t^- \), except that \( S_{l,t} = 1 \forall l \).

### 对最大值或最小值的期权。

这些期权最初由 Johnson (1987) 定价，应用 Skipper/Buchen 方法得出相同结果。对于 \( N \) 种资产最大值上的看涨期权，即支付为

```
\(\left( \max_{1 \le i \le N} X_i(T_t) - K \right) \mathbb{I} \left\{ \max_{1 \le i \le N} X_i(T_t) > K \right\} \quad \text{(4.72)}\)
```

time \( t < T_1 \) value is

```
\(\sum_{p=1}^N Q_t^+(X, K, p) + K V_t^- - K B(t, T_1)\)
```

and, similarly, the value of a put on the minimum of the \( N \) assets is

```
\( K B(t, T_1) - \left( \sum_{p=1}^N Q_t^-(X, K, p) + K V_t^+ \right)\)
```

对最大值的看跌期权和对最小值的看涨期权不能直接用定理 4.8 定义的 quality binaries 来表示。相反，定理 4.8 中的矩阵 \( A \) 和向量 \( a \) 必须适当重新定义——这留给读者作为练习。

### 离散回望期权。

定理 4.8 也可应用于取决于单一资产$^\text{25}$ X_1 在离散监测时间 \( T_k, 1 \le k \le M \) 观察到的 \( M \) 种价格 \( X_i(T_k) \) 的最大值或最小值的支付。25 这也可以以简单的方式扩展到在离散监测时间观察到的多种资产。再次遵循 Skipper 和 Buchen (2003)，定义回望二元期权 \( L^+(X, K, p) \) 为一种期权，当且仅当

\(\max_{1 \le k \le M} X_1(T_k) = X_1(T_p) \quad \text{and} \quad X_1(T_p) > K\)

时在时间 \( T_M \) 支付 \( X_1(T_p) \)。

Conversely, \( L^-(X, K, p) \) pays \( X_1(T_p) \) if and only if

\(\min_{1 \le k \le M} X_1(T_k) = X_1(T_p) \quad \text{and} \quad X_1(T_p) < K\)

为了使用 (4.52) 和定理 4.8 对这些回望二元期权进行定价，设置 \( m = M \)，\( n = M \) 并

\(\tilde{i}(i) = 1 \quad \tilde{k}(k) = k \quad \alpha_j = \begin{cases} 1 & \text{if } j = p \\ 0 & \text{if } j \neq p \end{cases}\)

time \( t < T_1 \) price of a fixed strike discrete maximum lookback call, with payoff

\(\left( \max_{1 \le k \le M} X_1(T_k) - K \right) \mathbb{I} \left\{ \max_{1 \le k \le M} X_1(T_k) > K \right\}\)

is then given by

\(\sum_{p=1}^M L_1^+(X, K, p) - K(B(t, T_M) - \tilde{V}_t^-(K))\)

where \( \tilde{V}_t^-(K) \) is calculated in line with Theorem 4.8, but setting \( S_{t,l} = -1 \) and

\( A_{l,j} = \begin{cases} 1 & \text{if } l = j \\ 0 & \text{otherwise} \end{cases} \quad \alpha_l = K \forall l \quad \alpha_j = 0 \forall j \)

如果某些监测日期在过去，那么在那些日期观察到的资产价格上已经存在一个现有的最大值 \( X_{\max}(t) \)（或最小值 \( X_{\min}(t) \)）。在这种情况下，支付变为

\(\left( \max \left( X_{\max}(t), \max_{1 \le k \le M} X_1(T_k) \right) - K \right) \mathbb{I} \left\{ \max \left( X_{\max}(t), \max_{1 \le k \le M} X_1(T_k) \right) > K \right\}\)

and the time \( t < T_1 \) price is

\(\sum_{p=1}^M L_1^+(X, \max(X_{\max}(t), K), p) - KB(t, T_M) + \max(X_{\max}(t), K)\tilde{V}_t^-(\max(X_{\max}(t), K)) \quad (4.73)\)

共有八种离散回望期权变体：可以是固定行权价或浮动行权价，看涨或看跌，针对最大值或最小值，不过



| | 看涨 | 看跌 |
|---|---|---|
| | \(\sum_{p=1}^M L_t^+(t, X_{max}(X_{max}(t), K), p) - KB(t, T_M) + \max(X_{max}(t), K)V_t^-(\max(X_{max}(t), K))\) | \(\sum_{p=1}^M \left( L_t^+(t, X, p) - L_t^+(t, X_{max}(t), p) \right)\) if \(X_{max}(t) \ge K\) <br> \(+ KV_t^-(K) - X_{max}(0)V_t^-(X_{max}(0))\) if \(X_{max}(t) < K\) |
| 资产数量 \(N =\) | | 1 |
| 支付维度 \(n =\) | | \(M\) |
| 观察时间数量 \(M =\) | | \(M\) |
| 行权维度 \(m =\) | | \(M\) |
| 资产索引映射 \(i(t) =\) | | 1 |
| 时间索引映射 \(k(k) =\) | | \(k\) |
| | \(L_t^+(\cdot, \xi, p)\) | \(V_t^-(\xi)\) |
| 支付幂次 \(\alpha\) | \(\alpha_j = \begin{cases} 1 & \text{if } j = p \\ 0 & \text{if } j \neq p \end{cases}\) | \(\alpha_j = 0\) |
| 符号矩阵 \(S\) | \(S_{ij} = 1\) | \(S_{ij} = -1\) |
| 指示幂次 \(A\) | \(A_{i,j} = \begin{cases} 1 & \text{if } j = p \\ -1 & \text{if } l = j \neq p \\ 0 & \text{otherwise} \end{cases}\) | \(A_{i,j} = \begin{cases} 1 & \text{if } l = j \\ 0 & \text{otherwise} \end{cases}\) |
| 阈值 \(a\) | \(a_i = \begin{cases} \xi & \text{if } l = p \\ 1 & \text{if } l \neq p \end{cases}\) | \(\xi\) |

表 4.6 使用 Skipper/Buchen 公式计算离散监控固定行权价最大回望期权价格的输入。期权价值由 (4.73) 给出用于看涨期权，看跌期权类似。

| | 看涨 | 看跌 |
|---|---|---|
| | \(\begin{cases} X_{\min(t)}(t)\hat{V}_t^+(X_{\min(t)}(t) - K V_t^+(K)) & \text{if } X_{\min(t)} \le K \\ - \sum_{p=1}^M \binom{M}{p} L_t^-(X, K, p) & \text{if } X_{\min(t)} > K \\ - L_t^-(X, X_{\min(t)}, p) \end{cases}\) | \(K B(t, T_M) - \sum_{p=1}^M \binom{M}{p} L_t^-(X, \min(X_{\min(t)}, K), p) - \min(X_{\min(t)}, K) \hat{V}_t^+(\min(X_{\min(t)}, K))\) |
| 资产数量 \(N =\) | \(1\) | |
| 支付维度 \(n =\) | \(M\) | |
| 观察时间数量 \(M =\) | \(M\) | |
| 行权维度 \(m =\) | \(M\) | |
| 资产索引映射 \(i(t) =\) | \(1\) | |
| 时间索引映射 \(k(k) =\) | \(k\) | |
| | \(L_t^-(\cdot, \xi, p)\) | \(\hat{V}_t^+(\xi)\) |
| 支付幂次 \(\alpha\) | \(\alpha_j = \begin{cases} 1 & \text{if } j=p \\ 0 & \text{if } j \neq p \end{cases}\) | \(\alpha_j = 0\) |
| 符号矩阵 \(S\) | \(S_{jj} = -1\) | \(S_{jj} = 1\) |
| 指示幂次 \(A\) | \(A_{l,j} = \begin{cases} 1 & \text{if } j=p \\ -1 & \text{if } l=j \neq p \\ 0 & \text{otherwise} \end{cases}\) | \(A_{l,j} = \begin{cases} 1 & \text{if } l=j \\ 0 & \text{otherwise} \end{cases}\) |
| 阈值 \(a\) | \(a_i = \begin{cases} \xi & \text{if } l=p \\ 1 & \text{if } l \neq p \end{cases}\) | \(\xi\) |

表 4.7 使用 Skipper/Buchen 公式计算离散监控固定行权价最小回望期权价格的输入。

某些组合意义不大——浮动行权价最小看跌期权将支付

```
\(\left( \min_{1 \le k \le M} X_1(T_k) - X(T_M) \right) \left\{ \left\{ \min_{1 \le k \le M} X_1(T_k) > X(T_M) \right\} \right\}\)
```

但指示函数始终将求值为零。同样，浮动行权价最大看涨期权永远不会被行权。相反，浮动行权价最小看涨期权和浮动行权价最大看跌期权将始终被行权，为这些情况实现定价公式是有意义的。四个固定行权价离散回望期权的 Skipper/Buchen 输入列于表 4.6 和 4.7。两个浮动行权价离散回望期权使用相同的构建块 \(L_t^-, L_t^+, V_t^-\) 和 \(V_t^+\)，浮动行权价最小看涨期权由

```
\(X(t) - \sum_{p=1}^M L_t^-(X, X_{\min}(t), p) - X_{\min}(t) V_t^-(X_{\min}(t)) \quad (4.74)\)
```

看跌期权由

```
\(\sum_{p=1}^M L_t^+(X, X_{\max}(t), p) + X_{\max}(t) V_t^+(X_{\max}(t)) - X(t) \quad (4.75)\)
```

请注意，另一种异国期权，即 _一团期权_，可以轻松表示为离散回望期权。例如，Zhang (1998) 给出了一团看涨期权的收益为（转换为我们的记法）

```
\(\max(X_1(T_2) - K, X_1(T_1) - K, 0)\)
```

这等价于

```
\(\max(\max(X_1(T_1), X_1(T_2)) - K, 0)\)
```

即两个监控日期 \(T_1\) 和 \(T_2\) 的固定行权价最大看涨期权的收益。

### 4.3.5 连续监控与像法

对于离散监控的障碍期权和回望期权，行权维度随监控日期数量增加而增加，迅速增加了定价所需的计算工作量。虽然在实践中不存在真正的连续监控——任何一组资产价格观察必然是离散的——因此用连续情况来近似非常频繁的监控是有意义的。在一系列论文中，Buchen 和 Konstados 展示了如何使用一组通用的构建块来表示广泛连续监控障碍期权和回望期权的价格。26

障碍期权。对于八种标准连续监控障碍期权，我们将看到，一旦其中一种的价格被推导出来，其余七种将以直接的方式得出。遵循 Buchen (2001)，我们从下和外看涨期权（down-and-out call）开始。在 Black/Scholes 框架中，任何衍生金融工具都必须满足偏微分方程 (4.9)，并带有适当的边界和终端条件。在当前分析中将 \(\sigma\) 和 \(r\) 视为常数，我们有下和外期权的价值 \(V_{do}\)

```
\(\mathcal{L}V_{do}(x,t) = \frac{\partial V_{do}}{\partial t} - rV_{do} + rx \frac{\partial V_{do}}{\partial x} + \frac{1}{2}\sigma^2 x^2 \frac{\partial^2 V_{do}}{\partial x^2} = 0 \quad (4.76)\)
\(V_{do}(b,t) = 0\)
\(V_{do}(x,T) = f(x)\)
```

在 \(x > b, t < T\) 上，其中 \(f(x)\) 是期权收益。使用像法求解 Black/Scholes 方程 (4.76) 的关键由以下内容给出27

### 定理 4.9

为了求解问题 (4.76)，首先求解带有初始条件中指示函数的相关全范围问题：

```
\(\mathcal{L}V_b(x,t) = 0 \quad \text{for } x > 0 \text{ and } t < T \quad (4.77)\)
\(V_b(x,T) = f(x)\mathbb{I}_{\{x>b\}}\)
```

\(V_{do}(x,t)\) 的解随后由以下给出

```
\(V_{do}(x,t) = V_b(x,t) - V_b^*(x,t) \quad (4.78)\)
```

其中

```
\(V_b^*(x,t) = \left(\frac{b}{x}\right)^\alpha V_b\left(\frac{b^2}{x}, t\right), \quad \alpha = 2r/\sigma^2 - 1 \quad (4.79)\)
```

是 \(V_b(x,t)\) 相对于算子 \(\mathcal{L}\) 和障碍 \(b\) 的像。

可以轻松验证 \(V_b^*(x,t)\) 满足像函数的五个属性：

- 1. 像的像是原函数，即

```
\(\left(V_b^*(x,t)\right)^* = \left(\frac{b}{x}\right)^\alpha \left(\frac{b^2}{b^2/x}\right)^\alpha V_b\left(\frac{b^2}{b^2/x}, t\right) = V_b(x,t) \quad (4.80)\)
```

- 2. 如果 \(V_b(x,t)\) 满足 Black/Scholes 偏微分方程 \(\mathcal{L}V_b = 0\)，则可推出 \(V_b^*(x,t)\) 也满足 \(\mathcal{L}V_b^* = 0\)，因为应用 Black/Scholes 算子 \(\mathcal{L}\)

```
$$
\begin{aligned}
\mathcal{L}\dot{V}_b^* &= \left(\frac{b}{x}\right)^\alpha \partial_x V_b - r \left(\frac{b}{x}\right)^\alpha V_b + rx \left(-\frac{\alpha b^\alpha}{x^{\alpha+1}} V_b - \left(\frac{b}{x}\right)^{\alpha+2} \partial_x V_b \right) \\
&+ \frac{1}{2} \sigma^2 x^2 \left( (\alpha+1) \frac{\alpha b^\alpha}{x^{\alpha+2}} V_b + \frac{\alpha b^\alpha}{x^{\alpha+1}} \left(\frac{b}{x}\right)^2 \partial_x V_b \right. \\
&\left. + \frac{b^{\alpha+2}}{x^{\alpha+3}} (\alpha+2) \partial_x V_b + \left(\frac{b}{x}\right)^{\alpha+4} \partial_{x,x} V_b \right) \\
&= \left(\frac{b}{x}\right)^\alpha \left( \partial_x V_b - r V_b + r \frac{b^2}{x^2} \partial_x V_b + \frac{1}{2} \sigma^2 \left( \frac{b^2}{x} \right)^2 \partial_{x,x} V_b \right) \\
&= \left(\frac{b}{x}\right)^\alpha \mathcal{L} V_b \left( \frac{b^2}{x}, t \right) = 0
\end{aligned}
$$
```

- 3. 当 \(x=b\) 时，\(\dot{V}_b^*(b,t) = \left(\frac{b}{b}\right)^\alpha V_b \left(\frac{b^2}{b}, t \right) = V_b(b,t)\)

- 4. 如果 \(x > b\)（分别 \(x < b\)）是 \(V_b(x,t)\) 的活跃域，则 \(x < b\)（分别 \(x > b\)）是 \(\dot{V}_b(x,t)\) 的活跃域。

- 5. 像算子是线性：

```
\((cV_1(x,t) + dV_2(x,t))^* = \left(\frac{b}{x}\right)^\alpha \left( cV_1 \left( \frac{b^2}{x}, t \right) + dV_2 \left( \frac{b^2}{x}, t \right) \right)\)
\(= c\dot{V}_1^*(x,t) + d\dot{V}_2^*(x,t)\)
```

下和外期权价格的表示 (4.78) 随后从以下论证得出。我们需要验证 \(V_b(x,t) - \dot{V}_b(x,t)\) 求解 (4.76)：

- 1. 由于假设 \(V_b(x,t)\) 求解 (4.77)，可推出 \(\dot{V}_b(x,t)\) 也满足 \(\mathcal{L}\dot{V}_b = 0\)，因此，由于算子 \(\mathcal{L}\) 的线性，\(\mathcal{L}V_{do} = 0\)。

- 2. 由于 \(V_b(b,t) = \dot{V}_b(b,t)\)，\(V_{do}(b,t) = 0\)。

- 3. 对于终端值 \(V_{do}(x,T)\)，只有 \(x > b\) 的情况相关，因为否则期权已在障碍 \(b\) 被敲出。对于 \(x > b\)，\(V_b(x,T) = f(x)\) 且 \(V_b^*(x,T) = V_{do}(x,T) = f(x)\)，符合要求。因此只剩下获得 \(V_b(x,t)\)。(4.77) 是带有时间 \(T\) 收益 \(f(X(T))\mathbb{I}\{X(T) > b\}\) 的欧洲期权的 Black/Scholes 定价问题。

如果 \(f(X(T))\) 是看涨期权收益

```
\((X(T) - K)\mathbb{I}\{X(T) > K\}\)
```



然后

\( V_b(X(T), T) = \begin{cases} (X(T) - K)\mathbb{I}\{X(T) > K\} & \text{for } b \le K \\ X(T)\mathbb{I}\{X(T) > b\} - K\mathbb{I}\{X(T) > b\} & \text{for } b > K \end{cases} \)

并且对于 \( t < T \)，\( V_b(X(t), t) \) 的值可以通过简单的静态复制论证，用已知的 Black-Scholes 解来表示（无需显式求解 (4.77)）。如果 \( b \le K \)，则收益 \( V_b(X(T), T) \) 与欧洲看涨期权的收益相同；而对于 \( b > K \)，\( V_b \) 可以表示为资产或无期权（4.59）（也称为 _资产二元期权 _）与 \( K \) 个现金或无期权（4.57）（也称为 _债券二元期权 _）之差。

将这些结果具体化为障碍为 \( b > K \) 的下行敲出看涨期权的情况，我们有

\( V_{do}(X(t), t) = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \) (4.81)

\( h_{1,2} = \frac{\ln \frac{X(t)}{b} + (r \pm \frac{1}{2}\sigma^2)(T-t)}{\sigma \sqrt{T-t}} \)

因此

\( V_{do}(X(t), t) = V_b(X(t), t) - \dot{V}_b(X(t), t) \)

\( = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) - \left( \frac{b}{X(t)} \right)^{\frac{2r}{\sigma^2}-1} \left( \frac{b^2}{X(t)} N(h_1^*) - Ke^{-r(T-t)} N(h_2^*) \right) \) (4.82)

其中

\( h^*_{1,2} = \frac{\ln \frac{b}{X(t)} + (r \pm \frac{1}{2}\sigma^2)(T-t)}{\sigma \sqrt{T-t}} \)

这与 Reiner 和 Rubinstein (1991) 给出的相应公式一致。

给定下行敲出看涨期权的价格，下行敲入看涨期权的价格可以通过入场/出场平价获得，即

\( V_{di}(X(t), t) = V_O(X(t), t) - V_{do}(X(t), t) \) (4.83)

其中 \( V_O \) 是标准看涨期权的价格。

为了获得“上行”期权，我们可以利用 Buchen (2001) 所称的 _上行/下行对称性_，这给出了

\( V_{uo}(X(t), t) = \dot{V}_{di}(X(t), t) \) (4.84)

要验证该性质成立，只需注意

\( V_{ui}(b, t) = \dot{V}_{di}(b, t) = V_O(b, t) \),

上行敲入期权的有效域与下行敲入期权的镜像均为 \( x < b \)，且在两种情况下，到期时的终值（若未触及障碍）均为零。总之，我们有 Buchen (2001) 的主要结果：

```
V_{dio} = V_b - \dot{V}_b^* \qquad (4.85)
V_{di} = V_O - (V_b - \dot{V}_b) \qquad (4.86)
V_{ii} = \dot{V}_O^* - (\dot{V}_b^* - V_b) \qquad (4.87)
V_{uo} = (V_O - \dot{V}_O^*) - (V_b - \dot{V}_b^*) \qquad (4.88)
```

该结果对看跌期权同样适用，在这种情况下 \(V_O\) 是标准欧洲看跌期权的价格，且

```
V_b(X(T), T) = \begin{cases} (K - X(T)) I[\{X(T) < K\}] & \text{for } b > K \\ K I[\{X(T) < b\}] - X(T) I[\{X(T) < b\}] & \text{for } b \le K \end{cases}
```

可以表示为标准看跌期权，或 \(K\) 个债券二元期权与一个资产二元期权之差。(4.85)-(4.88) 则变为（注意“上行”与“下行”的颠倒）

```
V_{uo} = V_b - \dot{V}_b^* \qquad (4.89)
V_{di} = V_O - (V_b - \dot{V}_b) \qquad (4.90)
V_{ii} = \dot{V}_O^* - (\dot{V}_b^* - V_b) \qquad (4.91)
V_{dio} = (V_O - \dot{V}_O^*) - (V_b - \dot{V}_b^*) \qquad (4.92)
```

用 \(V_O\)、\(V_b\) 及其镜像来推导障碍期权价格的方法，关于收益函数 \(f(x)\) 相当通用。因此，只要能够计算 \(V_O\) 和 \(V_b\)，这种方法就可以直接应用于将异域收益函数 \(f(x)\) 与障碍特征相结合的期权定价。

回看期权（Lookback options）。Buchen 和 Konstandatos (2005) 进一步发展了前一节回顾的方法，为回看期权提供了类似的模块化定价方法。回看期权与障碍期权之间的这种类比并不令人惊讶；例如，下行敲出期权（down-and-out option）以基础资产在整个期权存续期内的最小值为条件，其含义是：当且仅当该最小值低于障碍时，期权才会被敲出。

分析的起点是期权价格的偏微分方程（PDE）表示，可以表述如下

### 定理 4.10

设 \(X\) 为遵循 Black-Scholes 类型动态、具有恒定连续复利利率 $r$ 和波动率 $\sigma$ 的不派息资产的价格过程。记

$Y(t) = \min_{0 \le s \le t} X(\tau)$
$Z(T) = \max_{0 \le s \le t} X(\tau)$

为从期权合约开始到时间 $t$ 期间资产价格的连续监控最小值和最大值。那么，到期收益为时间 $T$ 的欧洲期权价格 $U$

$U(x, y, T) = f(x, y) \quad \text{resp.} \quad U(x, z, T) = F(x, z)$

满足

$\mathcal{L}U = -\frac{\partial U}{\partial t} + rU - rx \frac{\partial U}{\partial x} - \frac{1}{2} \sigma^2 x^2 \frac{\partial^2 U}{\partial x^2} = 0$ (4.93)

其中

$U(x, y, T) = f(x, y) \quad \text{and} \quad \partial_y U(y, y, t) = 0$

分别

$U(x, z, T) = F(x, z) \quad \text{and} \quad \partial_z U(z, z, t) = 0$

这是一个常被引用但并非平凡的结果，因为最大值（分别最小值）的角色已从变量降为参数。值得概述其推导过程，该推导见于 Wilmott, Howison and Dewynne (1995)。定义

$I_n(t) = \int_0^t (X(s))^n ds$ (4.94)

以及

$Z_n(t) = (I_n(t))^{\frac{1}{n}}$ (4.95)

在 Black-Scholes 假设下，过程 $X(s)$ 的样本路径几乎可以肯定是连续的，并且如 Wilmott 等人所指出的，随机微积分的结果使我们可以在不失一般性的前提下假设连续性。因此，

$\lim_{n \to \infty} Z_n(t) = \max_{0 \le s \le t} X(\tau)$ (4.96)
$\lim_{n \to -\infty} Z_n(t) = \min_{0 \le s \le t} X(\tau)$ (4.97)

根据其作为积分 (4.94) 的定义，（因此 $Z_n(t)$）遵循有限变差过程，因而

$dZ_n(t) = \frac{1}{n}(I_n(t))^{\frac{1}{n}-1} dI_n(t) = \frac{1}{n} \frac{X(t)^n}{Z_n(t)^{n-1}} dt$ (4.98)

用 $U(x, z_n, t)$ 近似 $U(x, z, t)$ 并应用 Itô 引理，我们有

$dU_n = \frac{\partial U}{\partial t} dt + \frac{\partial U}{\partial X} dX + \frac{\partial U}{\partial Z_n} dZ_n + \frac{1}{2} \frac{\partial^2 U}{\partial X^2} (dX)^2$ (4.99)

其中任何涉及 $Z_n$ 的二阶项均消失，因为 $Z_n$ 是有限变差过程。构建一个投资组合

\(\Pi = U - \Delta X \quad \text{with} \quad \Delta = \frac{\partial U}{\partial X}\)

我们得到局部无风险动态

\(d\Pi = \frac{\partial U}{\partial t} dt + \frac{\partial U}{\partial Z_n} dZ_n + \frac{1}{2} \frac{\partial^2 U}{\partial X^2} (dX)^2 \quad (4.100)\)

另一方面，这必须等于

\(d\Pi = r \Pi dt = r \left( U - \frac{\partial U}{\partial X} X \right) dt \quad (4.101)\)

为了排除套利机会。结合 (4.100) 和 (4.101) 并代入 \(Z_n$ 和 \(X$ 的动态，得到偏微分方程

\(\frac{\partial U}{\partial t} + \frac{\partial U}{\partial Z_n} \frac{1}{n} \frac{X(t)^n}{Z_n(t)^{n-1}} + \frac{\partial U}{\partial X} X + \frac{1}{2} \sigma^2 X^2 \frac{\partial^2 U}{\partial X^2} - rU = 0 \quad (4.102)\)

由于

\(X(t) \le \max_{0 \le r \le t} X(\tau) = \lim_{n \to \infty} Z_n(t),\)

关于 \(Z_n$ 的偏导数的系数在 \(n$ 趋于无穷大时趋于零，当 \(n$ 趋于负无穷大时也是如此，因为

\(X(t) \ge \min_{0 \le r \le t} X(\tau) = \lim_{n \to -\infty} Z_n(t).\)

因此 (4.93) 必须成立。

关于回看期权价格对最大值（分别最小值）的偏导数的边界条件可以这样证明：当基础资产的当前价格等于当前最大值（分别最小值）时，根据布朗运动的性质，期权到期时当前最大值（分别最小值）的概率为零。因此，在这种情况下，期权价格对极值的微小变化必须不敏感。□

Buchen 和 Konstandatos (2005) 接着指出，定理 4.10 的最小值类型回看期权定价问题“与障碍水平为 \(x=y\) 的下行敲出障碍期权所规定的偏微分方程密切相关，唯一的区别在于 \(x=y$ 处的边界条件。”28 当考虑 \(V := \partial_2 U$ 必须满足的偏微分方程时，这种相似性变得显而易见。由于 \(U$ 的第二个参数在偏微分方程 (4.93) 中仅作为参数，\(\mathcal{L}U = 0$ 意味着 \(\mathcal{L}V = 0$。边界条件变为 \(V(x, y, T) = \partial_2 f(x, y)$（分别 \(V(x, z, T) = \partial_2 f(x, y)$）和 \(V(y, y, t) = 0$（分别 \(V(z, z, t) = 0$）。对于最小值类型回看期权，此问题与 (4.76) 匹配，即下行敲出障碍期权所满足的偏微分方程和边界条件，而最大值类型回看期权可以类似地与一个



向上敲出障碍。根据定理 4.9，随后可知 V 的终止条件（其“收益”）可以等价地表示为

$$
V_{eq}(x, y, T) = \partial_2 f(x, y) \mathbb{I}\{x > y\} - (\partial_2 f(x, y))^* \mathbb{I}\{x < y\} \quad (4.103)
$$

即

$$
V_{eq}(x, z, T) = \partial_2 F(x, z) \mathbb{I}\{x < z\} - (\partial_2 F(x, z))^* \mathbb{I}\{x > z\} \quad (4.104)
$$

其中 * 表示前一节引入的像算子。对第二个变量积分可得

## 定理 4.11 欧式回望期权的收益 f(x, y)（即 F(x, z)）可以表示为

$$
U_{eq}(x, y, T) = f(x, y) \mathbb{I}\{x > y\} + g(x, y) \mathbb{I}\{x < y\} \quad (4.105)
$$

即

$$
U_{eq}(x, z, T) = F(x, z) \mathbb{I}\{x < z\} + G(x, z) \mathbb{I}\{x > z\} \quad (4.106)
$$

其中

$$
g(x, y) = f(x, x) - \int_x^y (\partial_2 f(x, \xi))^* d\xi
$$

$$
G(x, z) = F(x, x) + \int_z^x (\partial_2 F(x, \xi))^* d\xi
$$

采用模块化方法，Buchen 和 Konstandatos (2005) 运用此结果对两个构建模块进行定价，随后可从中组装出各种回望期权的价格：一个支付观察到的最小值的期权（即 f(x, y) = y）和一个支付观察到的最大值的期权（即 F(x, z) = z）。回顾像算子的定义 (4.79)，最小值的等价收益为

$$
\begin{aligned}
m_{eq} &= y \mathbb{I}\{x > y\} + \left( x - \int_x^y \left( \frac{\xi}{x} \right)^\alpha d\xi \right) \mathbb{I}\{x < y\} \\
&= y \mathbb{I}\{x > y\} + x \mathbb{I}\{x < y\} - \frac{x}{\alpha + 1} \left( \left( \frac{y}{x} \right)^{\alpha + 1} - 1 \right) \mathbb{I}\{x < y\} \\
&= y \mathbb{I}\{x > y\} + \left( 1 + \frac{1}{\alpha} \right) x \mathbb{I}\{x < y\} - \frac{y}{\alpha + 1} \left( \frac{y}{x} \right)^\alpha \mathbb{I}\left\{ y < \frac{y^2}{x} \right\}
\end{aligned}
$$

因此，此构建模块可利用之前遇到的三个二元期权进行静态复制：

- y 份现金或无二元期权 \(\mathbb{I}\{x > y\}\)
- \((1 + \frac{1}{\alpha})\) 份资产或无二元期权 \(x \mathbb{I}\{x < y\}\)
- \(-y(\alpha + 1)^{-1}\) 份现金或无二元期权像 \(\mathbb{I}^*\{x > y\} = \left( \frac{y}{x} \right)^\alpha \mathbb{I}\left\{ y < \frac{y^2}{x} \right\}\)

类似地，最大值的等价收益为

$$
\begin{aligned}
M_{eq} &= z \mathbb{I}\{x < z\} + \left( x + \int_z^x \left( \frac{\xi}{x} \right)^\alpha d\xi \right) \mathbb{I}\{x > z\} \\
&= z \mathbb{I}\{x < z\} + \left( 1 + \frac{1}{\alpha} \right) x \mathbb{I}\{x > z\} - \frac{z}{\alpha + 1} \left( \frac{z}{x} \right)^\alpha \mathbb{I}\left\{ z > \frac{z^2}{x} \right\}
\end{aligned}
$$

静态复制与最小值的情况相同，只是指示函数中的不等式方向相反。

转向第 4.3.4 节中讨论的离散回望期权的连续对应物，请注意，我们已经能够对两个有意义的浮动行权价回望期权进行定价。浮动行权价最小看涨期权的收益为

$$
\max \left( 0, X(T) - \min_{t \le \tau \le T} X(\tau) \right)
$$

这将总是被行权，因此其时刻 \( t \) 的价值可以写为

$$
X(t) - m_{eq}(X(t), Y(t), t)
$$

其中 \( m_{eq}(x, y, t) \) 由上述三个二元期权在时刻 \( t \) 的价格组装而成。类似地，浮动行权价最大看跌期权将在到期时总是被行权，其时刻 \( t \) 的价格为

$$
M_{eq}(X(t), Z(t), t) - X(t)
$$

为了将固定行权价回望期权简化为更简单的构建模块，请注意，如果将当前最大值 \( Z(t) \) 替换为 \( \max(Z(t), K) \)（其中 \( K \) 为某个现金金额），即 \( M_{eq}(X(t), \max(Z(t), K), t) \)，这将确保“最大二元期权” \( M_{eq} \) 的终止收益为 \( K \) 和终止最大值 \( Z(T) \) 中的较大者。类似地，\( m_{eq}(X(t), \min(Y(t), K), t) \) 得到一种工具，其支付 \( K \) 和终止最小值 \( Y(T) \) 中的较小者。因此，四种固定行权价回望期权可以用现有的构建模块表示，如表 4.8 所总结。

| 收益 | 静态复制 |
|---|---|
| \([Y(T) - K]^+\) | \(m_{eq}(X(T), Y(T), T) - m_{eq}(X(T), \min(Y(T), K), T)\) |
| \([Z(T) - K]^+\) | \(M_{eq}(X(T), \max(Z(T), K), T) - K\) |
| \([K - Y(T)]^+\) | \(K - m_{eq}(X(T), \min(Y(T), K), T)\) |
| \([K - Z(T)]^+\) | \(M_{eq}(X(T), \max(Z(T), K), T) - M_{eq}(X(T), Z(T), T)\) |

表 4.8 使用“回望二元期权” \(m_{eq}\) 和 \(M_{eq}\) 对固定行权价回望期权进行静态复制

该表示基于到期时收益的静态复制：因此，任何 \( t < T \) 时刻回望期权的价值由复制组合各组成部分在时刻 \( t \) 的价值给出。例如，收益为 \( [Z(T) - K]^+ \) 的固定行权价最大看涨回望期权在时刻 \( t \) 的价值为

$$
M_{eq}(X(t), \max(Z(t), K), t) - e^{-(T-t)} K
$$

具有更复杂收益的连续监控期权。上述用于定价连续监控障碍期权和回望期权的技术，也可用于推导更复杂的路径依赖收益的封闭式或近似封闭式定价表达式。Buchen 和 Konstandatos (2005) 提出了两个例子：部分价格回望期权和部分时间回望期权。

对于部分价格回望期权，29 期权收益中的极值由一个常数缩放，通常以这种方式以降低期权价格。例如，部分价格浮动行权价最小看涨回望期权的收益为 \([X(T) - \lambda Y(T)]^+\)，通常 \(\lambda \ge 1\)<sup>30</sup>。要应用定理 4.11，设置 \(f(x, y) = (x - \lambda y)\mathbb{I}\{x > \lambda y\}\) 以及（当 \(\lambda \ge 1\) 时）\(f(x, x) = 0\)，\(\partial_x f(x, y) = -\lambda \mathbb{I}\{x > \lambda y\}\)。那么，用已知构建模块表示的静态复制如下给出

$$
\begin{aligned}
(x - \lambda y)\mathbb{I}\{x > \lambda y\}\mathbb{I}\{x > y\} + \mathbb{I}\{x < y\} \int_x^y \lambda \left(\frac{\xi}{x}\right)^\alpha \mathbb{I}\left\{\frac{\xi^2}{x} > \lambda y\right\} d\xi \\
= (x - \lambda y)\mathbb{I}\{x > \lambda y\} + \mathbb{I}\{x < y\} \int_x^y \lambda \left(\frac{\xi}{x}\right)^\alpha \mathbb{I}\{\xi > \lambda x\} d\xi \\
= x\mathbb{I}\{x > \lambda y\} - \lambda y\mathbb{I}\{x > \lambda y\} - \frac{\lambda^{\alpha+2}}{\alpha+1} x \mathbb{I}\left\{x < \frac{y}{\lambda}\right\} \\
+ \frac{\lambda y}{\alpha+1} \left(\frac{y}{x}\right)^\alpha \mathbb{I}\left\{\lambda y < \frac{y^2}{x}\right\}
\end{aligned}
$$

即持有以下头寸：

- 1 份资产或无二元期权 \(\mathbb{I}\{x > \lambda y\}\)
- \(-\lambda y\) 份现金或无二元期权 \(\mathbb{I}\{x > \lambda y\}\)
- \(-\lambda^{\alpha+2}/(\alpha+1)\) 份资产或无二元期权 \(\mathbb{I}\{x < y/\lambda\}\)
- \(\lambda/(\alpha+1)\) 份现金或无二元期权像 \(\mathbb{I}\{x > \lambda y\}\)（像在 \(y\) 处取值）<sup>31</sup>

30 请注意，在这种情况下，期权 *并非* 总是被行权，所有四种可能的部分价格浮动行权价回望期权（即看涨/看跌、最大/最小）都可能具有非平凡收益

31 Buchen 和 Konstandatos (2005) 使用略有不同的记号，并在 \(y/\lambda\) 处取像。

复制该期权。明确写出时刻 \( t \) 的期权价格，我们有

$$
\begin{aligned}
X(t)\mathcal{N}\left( \frac{\ln \frac{X(t)}{Y(t)} + (r + \frac{1}{2}\sigma^2)(T-t)}{\sigma\sqrt{T-t}} \right) - \lambda Y(t)e^{-r(T-t)}\mathcal{N}\left( \frac{\ln \frac{X(t)}{Y(t)} + (r - \frac{1}{2}\sigma^2)(T-t)}{\sigma\sqrt{T-t}} \right) - \frac{\lambda^{\alpha+2}}{\alpha+1} X(t)\mathcal{N}\left( -\frac{\ln \frac{X(t)}{Y(t)} + (r + \frac{1}{2}\sigma^2)(T-t)}{\sigma\sqrt{T-t}} \right) + \frac{\lambda}{\alpha+1} Y(t)e^{-r(T-t)}\mathcal{N}\left( \frac{\ln \frac{X(t)}{Y(t)} + (r - \frac{1}{2}\sigma^2)(T-t)}{\sigma\sqrt{T-t}} \right) \left( \frac{Y(t)}{X(t)} \right)^\alpha
\end{aligned} \quad (4.107)
$$

其中，如定理 4.9 所定义，\(\alpha = 2r/\sigma^2 - 1\)。此结果与 Conze 和 Viswanathan (1991) 方程 (22) 中给出的该期权定价公式一致。部分价格浮动行权价回望期权的其他三种情况可以类似地求解。

部分时间回望看涨期权在时刻 \( T_2 \) 的收益为 \( [X(T_2) - Y(T_1)]^+ \)，即它是一种浮动行权价最小看涨回望期权，其中最小值在时刻 \( T_1 \) “冻结”。从另一个角度看，它是一种远期起始看涨期权，其行权价由截至时刻 \( T_1 \) 的观察最小值给出，而非时刻 \( T_1 \) 的资产价格：从时刻 \( T_1 \) 开始，该期权是一种行权价为 \( Y(T_1) \) 的标准看涨期权。因此可以设置 \( f(x,y) = C(x,y,\tau) \)，其中这表示在当前资产价格 \( x \) 下，行权价为 \( y \) 且到期时间为 \( \tau = T_2 - T_1 \) 的看涨期权的 Black/Scholes 价格。应用定理 4.11，时刻 \( T_1 \) 的收益可以表示为

$$
C(x,y,\tau)\mathbb{I}\{x > y\} + \left( C(x, x, \tau) + \int_x^y (\partial_2 C(x, \xi, \tau))^* d\xi \right) \mathbb{I}\{x < y\} \quad (4.108)
$$

首先考虑 \( \tau = 0 \) 的不定积分：

$$
\begin{aligned}
\int (\partial_2 C(x, \xi, 0))^* d\xi &= \int \mathbb{I}^*\{x > \xi\} d\xi = \int \left( \frac{\xi}{x} \right)^\alpha \mathbb{I}\left\{ \frac{\xi^2}{x} > \xi \right\} d\xi \\
&= \frac{1}{\alpha+1} \left( \xi \left( \frac{\xi}{x} \right)^\alpha - x \right) \mathbb{I}\left\{ \frac{\xi^2}{x} > \xi \right\} = \frac{1}{\alpha+1} \left( \xi \mathbb{I}\{x > \xi\} - x \mathbb{I}\{ \xi > x \} \right)
\end{aligned} \quad (4.109)
$$

由于 \( C \) 满足 Black/Scholes 偏微分方程，其导数 \( \partial_2 C \) 也满足，因为 \( C \) 的第二个参数只是一个参数。应用像算子，然后对参数 \( \xi \) 进行积分，保持这一性质，



因此

$$\int \{\partial_2 C(x, \xi, \tau)\}^* d\xi$$ (4.110)

满足 Black/Scholes 偏微分方程，(4.109) 的右边给出了收益的等价表达。因此，对于任何到期时间 \(\tau = T_2 - T_1\)，(4.110) 的值都可以通过 \(\xi(\alpha + 1)^{-1}\) 单位的现金或无二元期权 \(\mathbb{I}\{x > \xi\}\) 和 \(-(\alpha + 1)^{-1}\) 单位的资产或无二元期权 \(\mathbb{I}\{\xi > x\}\) 进行静态复制。使用 Buchen/Konstandatos 记号（见方程 (4.59) 和 (4.60)），(4.110) 的值可写为

$$\frac{\sigma^2}{2\tau} \left( \xi B_{\xi}^{+^*}(x, \tau) - A_{\xi}^{-}(x, \tau) \right)$$

将其代入 (4.108)，可得

$$C(x, y, \tau) \mathbb{I}\{x > y\} + \left( C(x, y, \tau) + \frac{\sigma^2}{2\tau} \left( y B_y^{+^*}(x, \tau) - A_y^{-}(x, \tau) - x B_x^{+^*}(x, \tau) + A_x^{-}(x, \tau) \right) \right) \mathbb{I}\{x < y\}$$ (4.111)

如第 4.3.2 节所述，标准看涨期权价格 \(C\) 同样可以用现金或无二元期权和资产或无二元期权表示，例如

$$C(x, y, \tau) = A_y^+(x, \tau) - y B_y^+(x, \tau)$$

此外，请注意，在平价时，即行权价等于标的资产当前价值时，二元构件简化为

$$A_2^+(x, \tau) = x \mathcal{N}(s \bar{h}_1 \sqrt{\tau})$$ $$B_2^+(x, \tau) = e^{-r\tau} \mathcal{N}(s \bar{h}_2 \sqrt{\tau})$$

其中

$$\bar{h}_{1,2} = \frac{r \pm \frac{1}{2} \sigma^2}{\sigma}$$

因此 (4.111) 变为

$$(A_y^+(x, \tau) - y B_y^+(x, \tau)) \mathbb{I}\{x > y\} + \eta(\tau) x \mathbb{I}\{x < y\} + \frac{\sigma^2}{2\tau} \left( y B_y^{+^*}(x, \tau) - A_y^{-}(x, \tau) \right) \mathbb{I}\{x < y\}$$ (4.112)

其中

$$\eta(\tau) = \mathcal{N}(\bar{h}_1 \sqrt{\tau}) - e^{-r\tau} \mathcal{N}(\bar{h}_2 \sqrt{\tau}) + \frac{\sigma^2}{2\tau} \left( \mathcal{N}(-\bar{h}_1 \sqrt{\tau}) - e^{-r\tau} \mathcal{N}(\bar{h}_2 \sqrt{\tau}) \right)$$

对于 \(T_1\) 时刻的以下类型收益

$$A_{\xi_2}^{+^*}(X(T_1), \tau) \mathbb{I}\{s_1 X(T_1) > s_1 \xi_1\}$$ (4.113)

Buchen 和 Konstandatos (2005) 引入了记号 \(A_{\xi_1, \xi_2}^{+^*, s_2}\)，并称其为二阶资产二元期权。(4.113) 表示 \(T_1\) 时刻的价值 \( A_{\xi_1\xi_2}^{s_1s_2} \)，因此其 \(T_2\) 时刻的收益可写为

\( X(T_2)\mathbb{I}\{s_2X(T_2) > s_2\xi_2\}[\mathbb{I}\{s_1X(T_1) > s_1\xi_1\} \)

因此 \( A_{\xi_1\xi_2}^{s_1s_2} \) 有两个预期日期 \( T_1 \) 和 \( T_2 \)，其在 \( t < T_1 \) 时刻的价值可以使用 Skipper/Buchen 公式 (4.52) 计算，输入为 \( N=1, n=M=m=2, (i)(i)=1, k(k)=k \) 以及

\( \alpha = \left( \begin{array}{ c } 0 \\ 1 \\ 0 \end{array} \right) \quad S = \left( \begin{array}{ c c } s_1 & 0 \\ 0 & s_2 \end{array} \right) \quad A = \left( \begin{array}{ c c } 1 & 0 \\ 0 & 1 \end{array} \right) \quad a = \left( \begin{array}{ c } \xi_1 \\ \xi_2 \end{array} \right) \quad \text{(4.114)} \)

同样，二阶债券二元期权 \( B_{\xi_1\xi_2}^{s_1s_2} \) 在 \( T_2 \) 时刻的收益为

\( \mathbb{I}\{s_2X(T_2) > s_2\xi_2\}[\mathbb{I}\{s_1X(T_1) > s_1\xi_1\} \)

这导致相同的 Skipper/Buchen 输入 (4.114)，除了 \( \alpha = (0 \ 0)^\top \)。现在所有构件都已就绪，可以用一阶和二阶二元期权及其镜像来写出部分时间回看看涨期权等价收益 (4.112) 在 \( t < T_1 \) 时刻的价值为

\( A_{yy}^{++}(X(t), \tau_1, \tau_2) - Y(t)B_{yy}^{++}(X(t), \tau_1, \tau_2) + \eta(T_2 - T_1)A_y^-(X(t), \tau_1) + \frac{\sigma^2}{2\tau} \left( Y(t)\dot{B}_{\xi y}^{++}(X(t), \tau_1, \tau_2) - A_{yy}^{--}(X(t), \tau, \tau_2) \right) \)

其中 \( \tau_i := T_i - t \)。

镜像方法可以进一步运用，为越来越复杂的收益提供同样模块化的封闭形式和近似封闭形式表达式。Konstandatos (2004) 沿着这条路径，为具有部分时间、多窗口和双屏障特征的回看期权和障碍期权提供了解决方案，有时将其中几种特征组合在单一期权中，并印象深刻地展示了这种方法的强大功能。就我们的目的而言，正是 Skipper 和 Buchen (2003) 以及 Buchen 和 Konstandatos (2005) 结果的模块化特性，使得期权定价公式的面向对象实现成为可能。这是下一节的主题。

## 4.4 封闭形式解的实现

如前几节所示，Skipper 和 Buchen (2003) 的“精髓期权定价公式” (4.52) 涵盖了在 Black/Scholes 框架下，具有一组离散事件日期的期权价格几乎所有可用封闭形式的情况。它还允许对构件进行定价，通过镜像方法，持续监控的障碍期权和回看期权可以分解为这些构件。因此，该公式是构建期权定价公式 C++ 实现的理想中心。它在类 `MBinary` 中实现，该类的数据成员收集收益表示 (4.51)、标的资产 \( X \) 以及当前（确定性）利率期限结构——所有这些都是通过 (4.52) 在 `MBinary::price()` 中计算期权价格所必需的。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_173_0.png)

图 4.1 表示确定性波动性函数的类

利率期限结构可以由从抽象基类 TermStructure 派生的任何类表示，而标的资产 X 则作为指向 BlackScholesAsset 对象的 std::vector 指针给出。类 BlackScholesAsset 用于表示具有确定性比例波动性的资产。我们在第 3.4 节中简要遇到过这个类，当时它用于表示在二叉树中建模的标的资产。在当前上下文中，BlackScholesAsset 的关键特征是其确定性波动性。

### 4.4.1 用 Black/Scholes 类型动态表示资产的确定性波动性

尽管在 Black 和 Scholes (1973) 的开创性工作中假设波动性是常数，但我们已经看到，允许波动性对时间具有确定性依赖性仍然会导致 Black/Scholes 类型的期权定价公式。这种时间依赖性可以有多种形式，包括常数（原始假设）、分段常数（允许拟合“波动性期限结构”的最简单形式）和指数（例如，出现在利率期限结构的高斯模型中——参见第 8 章）。抽象基类 DeterministicAssetVol 定义了接口，实现确定性波动性函数的类必须满足该接口，图 4.1 显示了当前实现中确定性波动性不同表示的类层次结构。标的资产的波动性通过对数资产价格的协方差矩阵（由 (4.54) 给出）进入定价公式 (4.52)。因此，我们需要能够计算波动性乘积之和的积分（回顾，每个资产价格过程由 d 维布朗运动驱动，波动性相应地是 d 维向量）。这是通过成员函数 DeterministicAssetVol::volproduct(t, ttm, v) 完成的，该函数定义为返回 t 到 t+ttm 之间 this 和 DeterministicAssetVol v 所给出的波动性之间的乘积之和的积分。然而，对具体情况实现 volproduct() 是一件非平凡的事情，因为以封闭形式计算积分需要了解 this 和 v 的波动性的具体函数形式。在虚函数 volproduct() 内部，我们知道 this 的波动性函数的具体类型，但不知道 v 的。在某些情况下，这可以相对容易地解决。当 this 表示常数或分段常数波动性时，常数可以移到积分之外，例如

\(\int_t^{t+\Delta t} \sigma_1(s)\sigma_2(s)ds = \sigma_1(t) \int_t^{t+\Delta t} \sigma_2(s)ds \quad (4.115)\)

如果 \(\sigma_1(s)\) 在 \(s \in [t, t + \Delta t]\) 上是常数。然后可以通过在 DeterministicAssetVol v 上调用成员函数 v->integral(t, \(\Delta t\)) 来计算 (4.115) 右边的积分。在其他情况下，情况并非如此简单。

那么问题是，如何实现 volproduct()，使得每次添加新的波动性类时，都不必修改每个现有波动性类的实现，而它们似乎是不可分割地交织在一起的。Gamma、Helm、Johnson 和 Vlissides (1995) 建议使用 Mediator 设计模式来处理这种情况，他们写道，Mediator 是“封装一组对象如何交互的对象。Mediator 通过防止对象显式地相互引用来促进松耦合，并允许独立地改变它们的交互。”在我们的情况中，DeterministicVolMediator 将从 DeterministicAssetVol 派生的类之间的交互收集在一个地方，因此只有在这里才需要在派生新的 DeterministicAssetVol 类型时添加额外功能。这不一定减少编程工作量，但它确实将所需的更改本地化到单个类中。因此，在 ExponentialVol 的实例上调用虚函数 volproduct() 会导致调用 DeterministicVolMediator::volproductExponentialVol，从而将调用者标识为 ExponentialVol。DeterministicVolMediator 的成员函数然后根据第二个波动性 v 的类型计算所需的积分，如果从 DeterministicAssetVol 派生了其他类，就需要在这里添加更多情况（请注意，波动性类的虚成员函数 type() 返回的类标识符 FLAT 和 EXPONENTIAL 在 DeterministicVolMediator 的枚举中定义——因此如果需要任何其他类型，同样只需修改此类）。

为方便起见，BlackScholesAsset 还实现了交换一种资产为另一种资产的期权的定价公式（即定理 4.7），包括一般情况以及标准看涨和看跌期权。在一般情况下，我们利用两种资产商数的比例波动性仅仅是两种波动性之差这一事实——该差异由 DeterministicAssetVolDiff 表示，它本身也是从 DeterministicAssetVol 派生的类。

DeterministicAssetVol 的接口还提供了若干进一步的



```
class MBinary {
public:
MBinary(
    /// Vector of pointers to underlying assets.
    const std::vector<const BlackScholesAsset&> xUnderlying,
    /// (Deterministic) term structure of interest rates.
    const TermStructure& xts,
    /// Time line collecting all event dates.
    const Array<double,1>& xtimeline,
    /// A 2 x N matrix of indices, where each column represents
    /// the indices of an (asset,time) combination affecting
    /// the payoff.
    const Array<int,2>& xindex,
    /// Payoff powers.
    const Array<double,1>& xalpha,
    /// Exercise indicators.
    const Array<int,2>& xS,
    /// Exercise condition matrix.
    const Array<double,2>& xA,
    /// Strike vector.
    const Array<double,1>& xa
);
/* ... */
};
```

清单 4.1: MBinary 构造函数的声明。

函数。然而，这些将在第 7 章和第 8 章的相关上下文中讨论。

### 4.4.2 具有离散事件日期的期权的价格和对冲敏感度

考虑第 4.3 节中描述的任何一种具有离散事件日期的期权，例如表 4.2 中的障碍期权——连同一组事件日期 \(T_k\) 和一个基础 BlackScholesAsset，此表中的条目完全表征了期权。因此，一般来说，类 `MBinary` 的构造函数需要清单 4.1 中的输入，其中向量 `a`（输入 `xa`）、\(\alpha\)（输入 `xalpha`）和矩阵 `S`（输入 `xS`）、`A`（输入 `xA`）定义如 (4.51) 所示，而 \(2 \times n\) 索引矩阵表示索引映射 \(\tilde{i}(i)\) 和 \(\tilde{k}(k)\)（回顾 \(n\) 是收益表示的 `payoff` 维度）。因此，对于单一基础资产且有 4 个监测日期的障碍期权，其中 \(\tilde{i}(i) = 1\) 和 \(\tilde{k}(k) = k\)，我们有（注意资产索引的偏移，因为 C++ 索引从零开始）：

```
xindex = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 1 & 2 & 3 & 4 \end{pmatrix} (4.116)
```

| 1 | 4.475086394 |
|---|---|
| 2 | 0.494481802 |
| 3 | 0.176394120 |
| 4 | 0.089075387 |
| 5 | 0.053365158 |
| 6 | 0.035431662 |
| 7 | 0.025206325 |
| 8 | 0.018846073 |

表 4.9 一年内在 52 个每周事件日期对基础资产进行观察的协方差矩阵的前八个特征值。基础资产的波动率恒定为每年 42%。

对于支付两个资产最大值的 M-Binary，其中 \(\tilde{i}(i) = i\) 和 \(\tilde{k}(k) = 1\)，我们有

```
xindex = \left( \begin{array}{ c c }
0 & 1 \\
1 & 1
\end{array} \right)
```

有了这些输入，我们就可以按照第 4.3.1 节中定义的方式初始化变量 \(\beta\)、\(h\) 和 \(C\)。这是在 `MBinary::initialise()` 中完成的。

要通过 (4.52) 对期权进行定价，可以调用成员函数 `price()`。在这里，唯一剩下的任务是计算多元正态分布的累积分布函数。此任务委托给第 2.2.3 节中介绍的类 `MultivariateNormal` 的一个实例。

对于某些类型的收益，例如事件日期数量众多的障碍期权或回顾期权，人们可能会质疑 Skipper/Buchen 方法的实用性：如果评估非常高维正态分布的最佳方法是蒙特卡洛方法，那么直接通过蒙特卡洛模拟实现期权价格（如第 7 章所做）是否不是更好？人们可能会说，如果多元累积分布函数是通过蒙特卡洛模拟计算的，那么这两种方法在本质上是等价的。34 然而，尤其是在事件日期数量众多时，协方差矩阵在数值上不会具有满秩，这意味着并非所有特征值都足够不同于零以在计算中发挥作用。例如，表 4.9 给出了一年内 52 个每周事件日期集合的协方差矩阵的前八个特征值。只有主导特征值足够大以具有相关性，从而显著降低计算工作量——在此示例中，第一个特征值覆盖了超过 80% 的变异性，前两个覆盖了约 90%，前五个超过 95%，前八个约 97.5%。这尤其重要

34 诸如 (4.52) 的公式仍通常被视为“闭式”，尽管评估高维正态累积分布函数远非如此，这表明“闭式”与数值解之间的区别更多是语义上的而非实际的。

在使用准随机方法时。35 此外，在近乎连续监测（例如障碍期权或回顾期权）的情况下，相应的连续监测期权对正确价格给出了非常接近的近似。第 4.3.5 节中提出的公式将这些期权表示为构建块的组合，这些构建块是行权维度非常低（例如 1 或 2）的 M-Binary。从我们的角度来看，Skipper/Buchen 公式的主要优势在于它允许我们采用“一次实现”的方法，即定价公式只需实现一次，只需指定其收益即可对非常大的一类异国期权进行定价。

这一“一次实现”策略也适用于对冲敏感度（“希腊字母”）。如果 V_t 表示时间 t 时 M-Binary 的价格，我们主要关心 V_t 相对于基础资产的第一阶和第二阶导数（期权的 delta 和 gamma）以及相对于波动率的第一阶导数（期权的 vega）。36

为了执行所需的微分，我们将 (4.52) 中的多元正态累积分布函数表示为多重积分

```
\int_{-\infty}^{a_1} \cdots \int_{-\infty}^{a_n} (2\pi)^{-\frac{1}{2}p} \det_p(\rho SCS)^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} z^\top (SCS)^+ z \right\} dz \quad (4.118)
```

其中 z 是一个 m 维向量。van Pelt–ten Kleij (2004) 的这种多元正态密度表示允许奇异协方差矩阵 SCS，在这种情况下 (SCS)^+ 是 SCS 的 Moore/Penrose 逆37。p 是协方差矩阵的秩，det_p SCS 是 p 个正特征值的乘积。当 p = m 时，(4.118) 与文献中通常见到的多元正态表示一致。38

为了便于实现，将 V_t 表示为 P_t I_t，其中 I_t 由 (4.118) 给出，并且

```
P_t = \beta \prod_{j=1}^n (X_{(j|t)}(t))^{\alpha_j}
```

对于期权 delta，我们有

```
\frac{\partial V_t}{\partial X_t(t)} = P_t \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial P_t}{\partial X_t(t)} \quad (4.119)
```

这两个偏导数在私有成员函数 dPX(int i) 和 dIX(int i) 中实现。对于前者，

```
\frac{\partial P_t}{\partial X_t(i)} = \tilde{\alpha}_i \frac{P_t}{X_t(i)} \quad (4.120)
```

其中 \(\tilde{\alpha}_i\) 是所有 \(\bar{t}(j) = i\) 的 \(\alpha_j\) 之和。要实现 dIX(int i)，请注意这可以写成

```
\frac{\partial I_t}{\partial X_t(i)} = \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(i)} \int_{-\infty}^{h_1} \dots \int_{-\infty}^{h_{m-(i)}} (2\pi)^{-\frac{1}{2}p} (\det p_j \hat{C}^{(j)})^{-\frac{1}{2}} \exp \left\{ -\frac{1}{2} (\underline{z}^{(j)})^T (\hat{C}^{(j)})^+ \underline{z}^{(j)} \right\} d\underline{z}^{(j)} \quad (4.121)
```

为了得到“帽”参数，通过“冻结” \(z_j = h_j\) 将多维积分 (4.118) 的维度减一，因为我们正在应用链式法则并对 \(h_j\) 求导，\(h_j\) 是其中一个积分的上限）：通过定义来简化符号

```
\hat{C} = SCS \quad \text{and} \quad \eta = (2\pi)^{-\frac{1}{2}p} \det(p_t S C S)^{-\frac{1}{2}}
```

密度变为

```
\eta \exp \left\{ -\frac{1}{2} \sum_{l=1}^m \sum_{k=1}^m z_l \hat{C}_{lk}^{+-} z_k \right\}
```

在设置 \(z_j = h_j\) 之后，

```
\eta \exp \left\{ -\frac{1}{2} \sum_{\substack{l \neq j \\ k \neq j}} z_l \hat{C}_{lk}^{+-} z_k - \frac{1}{2} \sum_{l \neq j} h_j \hat{C}_{jl}^{+-} z_l - \frac{1}{2} h_j^2 \hat{C}_{jj}^{+-} \right\} \quad (4.122)
```

请注意 39 对于任何有效的协方差矩阵 \(H\) 和 n 维向量 \(\mu\) 和 \(y

```
\exp \left\{ -\frac{1}{2} (y - H\mu)^T H^+ (y - H\mu) \right\} = \exp \left\{ \mu^T \underline{y} - \frac{1}{2} \mu^T H \mu \right\} \exp \left\{ -\frac{1}{2} \underline{y}^T H^+ \underline{y} \right\} \quad (4.123)
```

现在通过设置来定义一个新的 \((n-1) \times (m-1)\) 矩阵 \(\hat{C}^{(j)}\)

```
(\hat{C}^{(j)})_{kl}^+ = \hat{C}_{lk}^{+-} \text{ for } l, k \neq j \quad (4.124)
```

并删除第 j 行和第 j 列，\(\hat{C}^{(j)}\) 然后通过计算得到

```
\hat{C}^{(j)} = \left( (\hat{C}^{(j)})^+ \right)^+
```

35 有关此问题的进一步讨论，请参见第 7 章。36 其他敏感度，例如相对于时间、利率和行权价的敏感度，可以类似地计算，但实际意义较小。时间和行权价只是期权合约的特征，而利率的任何不确定性通常由基础资产的波动率主导——当这种情况不成立时，可以显式建模随机利率；请参见第 8 章。37 在我们的上下文中，SCS 是正半定矩阵，矩阵 A 的 Moore/Penrose 逆 A^+ 是奇异值分解（SVD）。如果 SCS 的 SVD 是 UAU^T，其中 A 是 SCS 的特征值对角矩阵，那么 (SCS)^+ = UA^+U^T，其中 A^+ 是对角矩阵，其 (A^+)^{ii} = (A_{ii})^{-1}。38 参见例如 Kotz, Balakrishnan and Johnson (2000)。





此外，定义 $(m-1)$-向量 $\hat{\mu}^{(j)}$ 和 $\hat{z}^{(j)}$ 如下

$$\hat{z}_k^{(j)} = z_k$$ $$\hat{\mu}_k^{(j)} = -\frac{1}{2} h_j \bar{C}_{jk}^+ \quad \text{for } k \neq j$$

那么 (4.122) 可以写成

$$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} + (\hat{\mu}^{(j)})^\top \hat{z}^{(j)} - \frac{1}{2} h_j^2 \bar{C}_{jj}^+ \right\} =$$ $$\eta \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)})^\top (\bar{C}^{(j)})^+ (\hat{z}^{(j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}) \right\} \cdot \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$ (4.125)

如果 $\bar{p}_j$ 是 $\bar{C}^{(j)}$ 的秩，且 $(m-1)$-向量 $\bar{h}^{(j)}$ 定义为

$$\bar{h}^{(j)} = h^{(-j)} - \bar{C}^{(j)} \hat{\mu}^{(j)}$$ (4.126)

其中 $h^{(-j)}$ 是去掉第 $j$ 个元素后的向量 $h$，于是我们得到表示式 (4.121)，其中

$$\hat{\kappa}_j = \sqrt{\frac{\det_{p_j} \bar{C}^{(j)}}{(2\pi)^{p_j - \bar{p}_j} \det_{p_j} C}} \exp \left\{ \frac{1}{2} \left( (\hat{\mu}^{(j)})^\top \bar{C}^{(j)} \hat{\mu}^{(j)} - h_j^2 \bar{C}_{jj}^+ \right) \right\}$$

同样，对于期权伽马我们有

$$\frac{\partial^2 V_t}{\partial X_t^2(t)} = P_t \frac{\partial^2 I_t}{\partial X_t^2(t)} + 2 \frac{\partial P_t}{\partial X_t(t)} \frac{\partial I_t}{\partial X_t(t)} + I_t \frac{\partial^2 P_t}{\partial X_t^2(t)}$$ (4.127)

其中

$$\frac{\partial^2 P_t}{\partial X_t^2(t)} = \bar{\alpha}_i(X_i(t))^{-2} \left( X_i(t) \frac{\partial P_t}{\partial X_i(t)} - P_t \right) = \bar{\alpha}_i(\bar{\alpha}_i - 1) \frac{P_t}{(X_i(t))^2}$$ (4.128)

以及

$$\frac{\partial^2 I_t}{\partial X_t^2(t)} = \sum_{j=1}^m \frac{\partial^2 h_j}{\partial X_t^2(t)} \hat{\kappa}_j$$ $$\cdot \underbrace{\int_{-\infty}^{\hat{h}_1^{(j)}} \cdots \int_{-\infty}^{\hat{h}_{m-1}^{(j)}} (2\pi)^{-\bar{p}_j (\det_{p_j} \bar{C}^{(j)})^{-1} \star \exp \left\{ -\frac{1}{2} (\hat{z}^{(j)})^\top (\bar{C}^{(j)})^+ \hat{z}^{(j)} \right\} d\hat{z}^{(j)}}_{I_j^{(j)}}$$ $$+ \sum_{j=1}^m \frac{\partial h_j}{\partial X_t(t)} \left( \frac{\partial \hat{\kappa}_j}{\partial X_t(t)} \hat{I}_j^{(j)} + \hat{\kappa}_j \frac{\partial \hat{I}_j^{(j)}}{\partial X_t(t)} \right)$$ (4.129)

多元正态积分 $\hat{I}_j^{(j)}$ 对 $X_l(t)$ 的导数可以通过在相应的 MultivariateNormal 对象上使用 dIDX() 来计算。

我们将期权维加定义为对波动率函数平行移动的敏感性，即将 \(\sigma_{X_t}(s)$ 替换为

\(\tilde{\sigma}_{X_t}(s) = \tilde{\sigma}_{X_t} \sigma_{X_t}(s) \quad (4.130)\)

其中 \(\tilde{\sigma}_{X_t}$ 是关于 $s$ 的标量常数，并在 \(\tilde{\sigma}_{X_t} = 1$ 处对 \(\tilde{\sigma}_{X_t}$ 求 \(V_t$ 的导数。

## 4.5 美式期权

与欧洲期权不同，美式期权不仅可以在到期时行权，也可以在任何先前时间行权。对于持有成本大于或等于无风险利率 \(r \ge 0,^{40}$ 的资产上的美式看涨期权，根据默顿（1973b）的结果，提前行权永远不合理。考虑一个行权价为 \(K$、到期时间为 \(T$ 的期权。对于时间 \(t < T$ 时的期权价格 \(C(t)$，

\(\begin{aligned} C(t) &= e^{-r(T-t)} E \left[ (S(T) - K)^+ | \mathcal{F}_t \right] \\ \Rightarrow C(t) \ge e^{-r(T-t)} E \left[ S(T) - K | \mathcal{F}_t \right] \\ &= S(t) - e^{-r(T-t)} K \\ &> S(t) - K \end{aligned}\)

因此，到期前的期权价值 \(C(t)$ 始终大于在时间 \(t$ 行权获得的收益。由于因此提前行权永远不合理，该权利毫无价值，美式看涨期权的价格等于欧洲看涨期权的价格，后者可使用 Black/Scholes 公式计算。

一般而言，对于美式看跌期权，以及当持有成本低于无风险利率时的美式看涨期权，提前行权的权利可能具有价值。在这种情况下，期权价格没有闭式公式，必须使用数值方法，例如第 3 章的二叉树或第 5 章的有限差分方案。然而，这些方法计算量相当大。Barone-Adesi 和 Whaley (1987) 以及 Geske 和 Johnson (1984) 提出了近似闭式解，我们将依次讨论。

### 4.5.1 Barone-Adesi 和 Whaley 方法

Barone-Adesi 和 Whaley (1987) 的方法基于对提前行权溢价偏微分方程的二次近似。出发点是观察到，提前行权溢价 \(\epsilon$ 定义为否则相同的美式

40 当以连续复利定义时，持有成本为 \(r - q$，其中 \(r$ 是无风险利率，\(q > 0$ 表示资产获得的连续收入流，而 \(q < 0$ 表示持有资产产生的连续成本流（例如仓储成本）。

和欧洲期权之间的价值差，也必须满足 Black/Scholes 偏微分方程 (4.9)，即

\(\frac{1}{2}\sigma^2 S^2 \frac{\partial^2 \epsilon}{\partial S^2} - r\epsilon + (r-q)S \frac{\partial \epsilon}{\partial S} + \frac{\partial \epsilon}{\partial t} = 0 \quad (4.131)\)

令 \(\tau = T - t, M = 2r/\sigma^2$ 和 \(N = 2(r-q)/\sigma^2$，(4.131) 变为

\(S^2 \frac{\partial^2}{\partial S^2}\epsilon - M\epsilon + NS \frac{\partial}{\partial S}\epsilon - \frac{M}{r} \frac{\partial}{\partial t}\epsilon = 0 \quad (4.132)\)

定义 \(\epsilon(S, \kappa) = \kappa(\tau) f(S, \kappa)$ 并代入 (4.132)，我们得到

\(S^2 \frac{\partial^2}{\partial S^2} f + NS \frac{\partial}{\partial S} f - Mf \left( 1 + \frac{\frac{\partial}{\partial \tau} \kappa}{\kappa} \left( 1 + \frac{\frac{\partial}{\partial f} \kappa}{f} \right) \right) = 0 \quad (4.133)\)

当选择 \(\kappa(\tau) = 1 - e^{-r\tau}$ 时，变为

\(S^2 \frac{\partial^2}{\partial S^2} f + NS \frac{\partial}{\partial S} f - \frac{M}{\kappa} f - \underbrace{(1-\kappa)M \frac{\partial}{\partial \kappa} f}_{(*)} = 0 \quad (4.134)\)

Barone-Adesi 和 Whaley (1987) 的“二次近似”现在在于论证项 (*) 接近于零，即可以通过丢弃 (*) 来近似 (4.134)，从而得到一个二阶常微分方程 (ODE)。该 ODE 有两个线性无关解，形式为 \(aS^b$。将 \(f = aS^b$ 代入 ODE，我们得到

\(aS^b \left( b^2 + (N-1)b - \frac{M}{\kappa} \right) = 0 \quad (4.135)\)

因此

\(b_{1,2} = \frac{1}{2} \left( -(N-1) \pm \sqrt{(N-1)^2 + 4 \frac{M}{\kappa}} \right) \quad (4.136)\)

和 ODE 的通解为

\(f(S) = a_1 S^{b_1} + a_2 S^{b_2} \quad (4.137)\)

为了确定 \(a_1$ 和 \(a_2$，我们必须区分看涨期权和看跌期权。对于看涨期权，我们只关心提前行权溢价（因此也是 (4.137)）在区间 \((0, S^*]$ 上的行为，其中某个临界值 \(S^* < \infty$，高于该值期权将被提前行权，期权价值将等于提前行权所得 \(S - K$。相反，对于看跌期权，感兴趣的区间是 \([S^*, \infty)$，其中某个临界值 \(S^*$，低于该值期权将被提前行权。

由于 \(M/\kappa > 0$，有 \(b_1 > 0$ 且 \(b_2 < 0$。对于美式看涨期权的提前行权溢价，这意味着 \(a_2$ 必须等于零，因为否则当 \(S$ 趋于零时，提前行权溢价将趋于无穷大，这与看涨期权价格必须随 \(S$ 增加的事实相矛盾。对于看跌期权，当 \(S$ 趋于无穷大时，提前行权溢价必须趋于零，因此必须有 \(a_1 = 0$。表达美式看涨期权价格

41 我们不能有 \(a_2 < 0$，因为提前行权溢价必须始终非负。





用欧洲看涨期权 \(c(S, \tau)\) 和提前行权溢价来表示 \(C(S, \tau)\)，则有

\(C(S, \tau) = c(S, \tau) + \kappa a_1 S^{b_1} \tag{4.138}\)

看跌期权同理

\(P(S, \tau) = p(S, \tau) + \kappa a_2 S^{b_2} \tag{4.139}\)

在临界资产价格 \(S^*\) 和 \(S^*\) 处，美式期权价格等于提前行权所得。

\(C(S^*, \tau) = S^* - K \tag{4.140}\)
\(P(S^*, \tau) = K - S^* \tag{4.141}\)

令 (4.140) 和 (4.141) 两侧的斜率相等，得到附加方程

\(\frac{\partial}{\partial S} C(S^*, \tau) = 1 \tag{4.142}\)
\(\frac{\partial}{\partial S} P(S^*, \tau) = -1 \tag{4.143}\)

联立 (4.140) 和 (4.142) 以消去 \(\kappa a_1\)，得到

\(S^* - K = c(S^*, \tau) + (1 - e^{-q\tau} N(h_1(S^*))) \frac{S^*}{b_1} \tag{4.144}\)

其中

\(h_1(S^*) = \frac{\ln \frac{S^*}{K} + (r - q + \frac{1}{2}\sigma^2) \tau}{\sigma \sqrt{\tau}}\)

可使用根搜索算法求解 (4.144) 得到 \(S^*\)。将此 \(S^*\) 代回 (4.142)，并利用该结果在 (4.138) 中消去 \(\kappa a_1\)，可得到近似美式看涨期权公式

\(C(S, \tau) = \begin{cases} c(S, \tau) + A_1 (\frac{S}{S^*})^{b_1} & \text{for } S < S^* \\ S - K & \text{for } S \ge S^* \end{cases} \tag{4.145}\)

其中

\(A_1 = (1 - e^{-q\tau} N(h_1(S^*))) \frac{S^*}{b_1}\)

同理，(4.141) 和 (4.143) 对 \(S^*\) 构成不动点问题，

\(K - S^* = p(S^*, \tau) + (1 - e^{-q\tau} N(-h_1(S^*))) \frac{S^*}{b_2} \tag{4.146}\)

由此得到的近似美式看跌期权公式为

\(P(S, \tau) = \begin{cases} p(S, \tau) + A_2 (\frac{S}{S^*})^{b_2} & \text{for } S > S^* \\ K - S & \text{for } S \le S^* \end{cases} \tag{4.147}\)

其中

\(A_2 = (e^{-q\tau} N(-h_1(S^*)) - 1) \frac{S^*}{b_2}\)

作为求解 (4.144) 和 (4.146) 根搜索的初始点，Barone-Adesi 和 Whaley (1987) 建议最简单的方法是将行权价格 \(K\) 作为 \(S^*\) 的初始猜测值。或者，他们推导出近似行权值

```
\(\begin{aligned} S^* &= K + (S^*(\infty) - K)(1 - e^{d_1}) \\ d_1 &= -((r - q)\tau + 2\sigma\sqrt{\tau}) \frac{K}{S^*(\infty) - K} \end{aligned}\) (4.148)
```

并且

```
\(\begin{aligned} S^* &= S^*(\infty) + (K - S^*(\infty))e^{d_2} \\ d_2 &= ((r - q)\tau - 2\sigma\sqrt{\tau}) \frac{K}{K - S^*(\infty)} \end{aligned}\) (4.149)
```

其中 \(S^*(\infty)\) 和 \(S^*(\infty)\) 是期权到期时间无限时的临界值，即

```
\(S^*(\infty) = \frac{K}{1 - 2(-(N - 1) + \sqrt{(N - 1)^2 + 4M})^{-1}}\) (4.150)
```

```
\(S^*(\infty) = \frac{K}{1 - 2(-(N - 1) - \sqrt{(N - 1)^2 + 4M})^{-1}}\) (4.151)
```

### 4.5.2 Geske 和 Johnson 的复合期权近似方法

Geske 和 Johnson (1984) 指出，百慕大期权（即仅能在到期前的离散时间点集合中行权的期权）可以作为多重复合期权进行估值，并可采用闭式解定价（直到计算适当维度的多元正态累积分布函数）。他们分别计算具有一、两、三和四个均匀间隔的潜在行权时间的期权价值，然后使用 Richardson 外推法确定极限值（即潜在提前行权时间为连续集合的情况，也就是美式期权）。

当只有一个行权时间时，我们得到欧洲期权价格；将其记为 \(P_1(X(T_0), T_0, \overline{T})\)。对于两个潜在行权时间 \(T_1\) 和 \(T_2\)，时间线如下

```
\(\left\{ \begin{aligned} T_0^{(2)} &= T_0, T_1^{(2)} = T_0 + \frac{\overline{T} - T_0}{2}, T_2^{(2)} = \overline{T} \end{aligned} \right\}\) (4.152)
```

其中 \(T_0^{(2)} = T_0\) 表示“今天”，\(\overline{T}\) 是期权的到期时间。一旦到达 \(T_2^{(2)}\)，只剩下一个未来的行权时间，因此在时间 \(T_1^{(2)}\) 持有期权的价值由欧洲期权价格 \(P_1(X(T_1^{(2)}), T_1^{(2)}, \overline{T})\) 给出，该价值取决于基础资产 \(X\) 在时间 \(T_1^{(2)}\) 时的价值 \(X(T_1^{(2)})\)。如果 \(K\) 是看跌期权的行权价，则在 \(T_1^{(2)}\) 行权期权的价值为（如果期权处于实值状态）

\(K - X(T_1^{(2)})\) (4.153)

由于看跌期权的 Delta 始终大于 -1，不动点问题 \(X(T_1^{(2)})\)

\(K - X(T_1^{(2)}) = P_1(X(T_1^{(2)}), T_1^{(2)}, \overline{T})\) (4.154)

具有唯一解 \(\overline{\mathbf{X}}_1^{(2)}\)（临界股价），并且当且仅当 \(X(T_1^{(2)}) < \overline{\mathbf{X}}_1^{(2)}\) 时才会提前行权。因此，具有两个潜在行权时间的看跌期权在时间 \(T_1^{(2)}\) 的收益为

\((K - X(T_1^{(2)})) \mathbb{I}_{\{X(T_1^{(2)}) < \overline{\mathbf{X}}_1^{(2)}\}}\) (4.155)

以及在时间 \(\overline{T}\) 的收益为

\((K - X(T_2^{(2)})) \mathbb{I}_{\{X(T_2^{(2)}) < K\}} \mathbb{I}_{\{X(T_1^{(2)}) \ge \overline{\mathbf{X}}_1^{(2)}\}}\) (4.156)

注意这两个收益是互斥的。这些收益可以表示为 M-Binaries (4.51) 并使用 Skipper/Buchen 公式进行估值，其中 (4.156) 的估值涉及二元正态累积分布函数。将此值记为 \(P_2(X(T_0), T_0, \overline{T})\)。

接下来，考虑三个潜在行权时间，即时间线

\(\left\{ T_0^{(3)} = T_0, T_1^{(3)} = T_0 + \frac{\overline{T} - T_0}{3}, T_2^{(3)} = T_0 + \frac{2(\overline{T} - T_0)}{3}, T_3^{(3)} = \overline{T} \right\}\) (4.157)

然后，时间 \(T_2^{(3)}\) 处的临界股价 \(\overline{\mathbf{X}}_2^{(3)}\) 求解不动点问题

\(K - X(T_2^{(3)}) = P_1(X(T_2^{(3)}), T_2^{(3)}, \overline{T})\) (4.158)

时间 \(T_1^{(3)}\) 处的临界股价 \(\overline{\mathbf{X}}_1^{(3)}\) 求解

\(K - X(T_1^{(3)}) = P_2(X(T_1^{(3)}), T_1^{(3)}, \overline{T})\) (4.159)

（因为在 \(T_1^{(3)}\) 之后还剩下两个潜在行权时间）。期权随后具有三个互斥的收益：

\((K - X(T_1^{(3)})) \mathbb{I}_{\{X(T_1^{(3)}) < \overline{\mathbf{X}}_1^{(3)}\}}\) (4.160)

在时间 \(T_1^{(3)}\)，以及

\((K - X(T_2^{(3)})) \mathbb{I}_{\{X(T_2^{(3)}) < \overline{\mathbf{X}}_2^{(3)}\}} \mathbb{I}_{\{X(T_1^{(3)}) \ge \overline{\mathbf{X}}_1^{(3)}\}}\) (4.161)

在时间 \(T_2^{(3)}\)，以及

\((K - X(T_3^{(3)})) \mathbb{I}_{\{X(T_3^{(3)}) < K\}} \mathbb{I}_{\{X(T_2^{(3)}) \ge \overline{\mathbf{X}}_2^{(3)}\}} \mathbb{I}_{\{X(T_1^{(3)}) \ge \overline{\mathbf{X}}_1^{(3)}\}}\) (4.162)

在时间 \(T_3^{(3)} = \overline{T}\)。使用 Skipper/Buchen 公式对这些收益进行估值，我们得到价格 \(P_3(X(T_0), T_0, \overline{T})\)。

在 \(n\) 个潜在行权时间的一般情况下，我们有时间线

\(\left\{ T_0^{(n)} = T_0, \dots, T_k^{(n)} = T_0 + k \frac{\overline{T} - T_0}{n}, \dots, T_n^{(n)} = \overline{T} \right\}\) (4.163)

\(n-1\) 个临界股价 \(\overline{\mathbf{X}}_k^{(n)}, 1 \le k < n\)，求解

\( K - X(T_k^{(n)}) = P_{n-k}(X(T_k^{(n)}), T_k^{(n)}, \overline{\mathbf{T}}) \quad (4.164) \)

根据 Skipper/Buchen 公式 (4.52)，我们可以写成

\( P_n(X(T_0), T_0, \overline{\mathbf{T}}) = \sum_{i=1}^n K V_{i,n}^{(1)}(T_0) - V_{i,n}^{(2)}(T_0) \quad (4.165) \)

其中折现预期收益为

\( V_{\ell,n}^{(j)}(T_0) = B(T_0, \overline{T}) E[V_{\ell,n}^{(j)}(T_k^{(n)})] \quad j=1,2 \quad (4.166) \)

\( V_{\ell,n}^{(j)}(T_k^{(n)}) \) 的 Skipper/Buchen 输入为（使用 (4.51) 的记法）：

- \( S \) 是一个 \( i \times i \) 对角矩阵，当 \( \ell < i \) 时 \( S_{\ell,\ell} = 1 \)，且 \( S_{i,i} = -1 \)。
- \( A \) 是一个 \( i \times i \) 单位矩阵。
- \( a \) 是一个 \( i \) 维向量，当 \( \ell < n \) 时 \( a_\ell = \overline{\mathbf{X}}_\ell^{(n)} \)，当 \( \ell = n \) 时 \( a_\ell = K \)（即仅当 \( i=n \) 时 a 才包含 \( K \)）。
- \( \alpha \) 是一个 \( i \) 维向量，当 \( j=1 \) 时恒等于零。当 \( j=2 \) 时，\( \alpha \) 的所有元素均为零，除了 \( \alpha_i = 1 \)。

\( P_n(X(T_0), T_0, \overline{\mathbf{T}}) \) 在私有成员函数中计算

```
double Pnformula(double S,
                 double maturity,
                 double strike,
                 const TermStructure& ts,
                 int n,
                 double today = 0.0);
```

类 `GeskeJohnsonAmericanPut` 在文件 `AnalyticalAmericanPut.cpp` 中。给定 \( n=1, 2, \dots, \Pi \) 的 \( P_n(X(T_0), T_0, \overline{\mathbf{T}}) \)，可以按照 Geske 和 Johnson (1984) 应用多项式 Richardson 外推法来近似连续提前行权极限。

令 \( \Delta t = (\overline{T} - T_0)/\Pi \) 为计算期权价格时潜在行权时间之间的最小步长。记

\( F(\xi_n \Delta t) = P_n(X(T_0), T_0, \overline{T}) \quad \text{with} \quad \xi_n = \frac{\pi}{n} \quad (4.167) \)

假设截断的泰勒级数关系

\( F(\xi_n \Delta t) = F(0) + \sum_{i=1}^{\pi-1} (\xi_n \Delta t)^i b_i + \mathcal{O}((\xi_n \Delta t)^\pi) \quad (4.168) \)

其中 \( F(0) \) 表示要近似的连续提前行权极限。舍去阶数为 \( \mathcal{O}((\xi_n \Delta t)^\pi) \) 的项后，这可以写成


如

\[
\left( \begin{matrix} F(\xi_1 \Delta t) \\ \vdots \\ F(\xi_{\overline{n}-1} \Delta t) \end{matrix} \right)^\top_F = F(0) + \left( \begin{matrix} b_1 \Delta t \\ b_2 \Delta t^2 \\ \vdots \\ b_{\overline{n}-1} \Delta t^{\overline{n}-1} \end{matrix} \right)^\top_b \left( \begin{matrix} \xi_1 & \xi_2 & \dots & \xi_{\overline{n}-1} \\ \xi_1^2 & \xi_2^2 & \dots & \xi_{\overline{n}-1}^2 \\ \vdots & \vdots & \ddots & \vdots \\ \xi_1^{\overline{n}-1} & \xi_2^{\overline{n}-1} & \dots & \xi_{\overline{n}-1}^{\overline{n}-1} \end{matrix} \right)_\Xi
\]
(4.169)

求解该关于 \(b\) 的方程组得

\[
b^\top = (F^\top - F(0))\Xi^{-1}
\]
(4.170)

将其代回 (4.168) 并取 \(n = \overline{n}\)，再求解 \(F(0)\) 得

\[
F(\Delta t) = F(0) + (F^\top - F(0))\Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix}
\]
\[
\Rightarrow F(0) = \left( F(\Delta t) - F^\top \Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix} \right) \left( 1 - (1 \ 1 \ \dots \ 1) \Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix} \right)^{-1}
\]

因此得到多项式 Richardson 外推法

\[
F(0) = \sum_{n=1}^{\overline{n}} c_n F(\xi_n \Delta t)
\]
(4.171)

其中系数 \(c_n\) 由下式给出

\[
c_n = \begin{cases} - \{ \Xi^{-1} (1 \ 1 \ \dots \ 1)^\top \}_n c_0^{-1} & \text{当 } 1 \le n < \overline{n} \\ c_0^{-1} & \text{当 } n = \overline{n} \end{cases}
\]
(4.172)

且 \(c_0 = 1 - (1 \ 1 \ \dots \ 1) \Xi^{-1} (1 \ 1 \ \dots \ 1)^\top\)，其中 \(\{ \dots \}_n\) 表示由括号内表达式给出的向量的第 \(n\) 个元素。系数 \(c_n, 1 \le n \le \overline{n}\)，由类 **PolynomialRichardsonExtrapolation** 的成员函数 **coefficients()** 返回。

给定通用公式 \(P_n(X(T_0, T_0, T))\) 以及 \(\overline{n}\) 次 Richardson 外推法的系数，我们在成员函数中实现了 \(\overline{n}\) 次 Geske-Johnson 美式看跌期权价格近似

| r | strike | σ | expiry | Geske/Johnson | C++ |
|---|--------|---|--------|---------------|-----|
| 0.0488 | 35 | 0.2 | 0.0833 | 0.0062 | 0.0062 |
| 0.0488 | 35 | 0.2 | 0.3333 | 0.1999 | 0.2001 |
| 0.0488 | 35 | 0.2 | 0.5833 | 0.4321 | 0.4321 |
| 0.0488 | 40 | 0.2 | 0.0833 | 0.8528 | 0.8521 |
| 0.0488 | 40 | 0.2 | 0.3333 | 1.5807 | 1.5808 |
| 0.0488 | 40 | 0.2 | 0.5833 | 1.9905 | 1.9906 |
| 0.0488 | 45 | 0.2 | 0.0833 | 4.9985 | 4.9969 |
| 0.0488 | 45 | 0.2 | 0.3333 | 5.0951 | 5.0949 |
| 0.0488 | 45 | 0.2 | 0.5833 | 5.2719 | 5.2718 |
| 0.0488 | 35 | 0.3 | 0.0833 | 0.0774 | 0.0774 |
| 0.0488 | 35 | 0.3 | 0.3333 | 0.6969 | 0.6969 |
| 0.0488 | 35 | 0.3 | 0.5833 | 1.2194 | 1.2191 |
| 0.0488 | 40 | 0.3 | 0.0833 | 1.3100 | 1.3101 |
| 0.0488 | 40 | 0.3 | 0.3333 | 2.4817 | 2.4841 |
| 0.0488 | 40 | 0.3 | 0.5833 | 3.1733 | 3.1718 |
| 0.0488 | 45 | 0.3 | 0.0833 | 5.0599 | 5.0599 |
| 0.0488 | 45 | 0.3 | 0.3333 | 5.7012 | 5.7011 |
| 0.0488 | 45 | 0.3 | 0.5833 | 6.2365 | 6.2365 |
| 0.0488 | 35 | 0.4 | 0.0833 | 0.2466 | 0.2466 |
| 0.0488 | 35 | 0.4 | 0.3333 | 1.3450 | 1.3452 |
| 0.0488 | 35 | 0.4 | 0.5833 | 2.1568 | 2.1543 |
| 0.0488 | 40 | 0.4 | 0.0833 | 1.7679 | 1.7682 |
| 0.0488 | 40 | 0.4 | 0.3333 | 3.3632 | 3.3888 |
| 0.0488 | 40 | 0.4 | 0.5833 | 4.3556 | 4.3556 |
| 0.0488 | 45 | 0.4 | 0.0833 | 5.2855 | 5.2858 |
| 0.0488 | 45 | 0.4 | 0.3333 | 6.5093 | 6.5093 |
| 0.0488 | 45 | 0.4 | 0.5833 | 7.3831 | 7.3813 |

表 4.10 Geske 和 Johnson (1984) 的美式看跌期权价值与 C++ 实现的价值对比。初始股价为 $40。

```cpp
double GeskeJohnsonAmericanPut::
    option(double maturity,
           double strike,
           const TermStructure& ts,
           int number_of_terms);
```

其中 \(\overline{n} = \text{number\_of\_terms}\)。表 4.10 复现了 Geske 和 Johnson (1984) 表 I 中给出的结果，其中使用了 \(\overline{n} = 4\)。与 Geske 和 Johnson 的数值略有差异是由于数值积分的不准确所致。42 对于低波动率和极短期限的情况，特别是四维正态分布的数值积分变得过于不准确，以至于 Richardson 外推法无法得出合理值。在函数 GeskeJohnsonAmericanPut::option() 中，通过丢弃任何 $P_4(X(T_0), T_0, T) < P_1(X(T_0), T_0, T)$（即任何低于欧洲期权价格的百慕大期权价格）并使用较少项数进行 Richardson 外推法来修复此问题。

42 在计算累积分布函数时，Geske 和 Johnson (1984) 利用了多元正态分布协方差矩阵的特殊结构，该结构适用于假设基础资产波动率为常数的情况。此处提出的实现允许更一般的时间变化波动率情况，因此不能假设该特殊结构。

# 偏微分方程的有限差分方法

期权定价问题通常可以表示为带有边界条件的偏微分方程（PDE），例如第 4.2.1 节中的 Black/Scholes PDE 或第 6.3 节中存在随机波动率时的期权定价 PDE。有限差分方法的思想是用差商近似 PDE 中的偏导数，例如

\[
\partial_1 C(t, S(t)) \approx \frac{C(t + \Delta t, S(t)) - C(t, S(t))}{\Delta t} \quad (5.1)
\]

\[
\partial_2 C(t, S(t)) \approx \frac{C(t, S(t) + \Delta S) - C(t, S(t))}{\Delta S} \quad (5.2)
\]

因此，PDE 在时间和空间维度上都被离散化，随着离散化网格变得越来越细，所得解趋于连续（真实）解。潜在上可能存在多个空间维度，例如在随机波动率下。然而，有限差分方案存在“维度灾难”，即随着空间维度数量增加，计算工作量呈指数增长。因此，对于涉及超过两个空间维度的问题，通常首选蒙特卡洛模拟。

本章旨在介绍有限差分方法及其面向对象实现，因此重点介绍三种最常见的一维方案：显式、隐式和 Crank/Nicolson。

## 5.1 面向对象接口

表示有限差分方案的类的接口和用法与第 3.3 节中描述的通用树格模型相同。即，成员函数 `apply::payoff(i,f)` 用于将收益函数 `f`（表示为接受 double 参数并返回 double 的 `boost::function` 对象）应用于每个网格节点中的基础资产，在第 `i` 期，通常为期权到期时。与二叉树模型类似，然后使用成员函数 `rollback()` 将收益从第 `i` 期“回滚”到第 0 期（“今天”），并可以使用成员函数 `result()` 读取时刻零的期权价值。有限差分方法的实现方式使得期权价格的计算也会生成输出（见下文），从而易于确定期权的 delta 和 gamma，

```cpp
// underlying asset
BlackScholesAsset stock(&vol,S);
/* closed-form price, with
   mat - time to maturity
   K - strike
   r - interest rate */
double FCall = stock.option(mat,K,r);
cout << "Time line refinement: " << N << endl;
cout << "NState space refinement: " << Nj << endl;
FiniteDifference fd(stock,r,mat,N,Nj);
Payoff call(K);
boost::function<double (double)> f;
f = boost::bind(std::mem_fn(&AmericanPayoff::operator()),&call,_1);
fd.apply_payoff(N-1,f);
fd.rollback(N-1,0);
cout << "FD call: " << fd.result() << endl;
cout << "FD difference to closed form: "
<< CFCall - fd.result() << endl;
cout << "FD call delta: " << fd.delta();
cout << " FD call gamma: " << fd.gamma() << endl;
```

清单 5.1: 在 Black/Scholes 模型中使用显式有限差分法对欧洲看涨期权进行定价

```cpp
Payoff put(K,-1);
EarlyExercise amput(put);
boost::function<double (double,double)> g;
g = boost::bind(std::mem_fn(&EarlyExercise::operator()),
    amput,_1,_2);
fd.apply_payoff(N-1,f);
fd.rollback(N-1,0,g);
double fdamput = fd.result();
cout << "FD American put: " << fdamput << endl;
cout << "FD American put delta: " << fd.delta()
<< " \nFD American put gamma: " << fd.gamma() << endl;
```

清单 5.2: 在 Black/Scholes 模型中使用显式有限差分法对美式看跌期权进行定价 — 未明确给出的变量与清单 5.1 中相同。

因此，有限差分方案类提供了额外的成员函数 delta() 和 gamma() 以访问这些值。清单 5.1 和 5.2 给出了使用 FiniteDifference 类分别对欧洲期权和美式期权进行定价所需的代码。与实现二叉树格模型的类一样，成员函数 rollback() 是

重载以允许提前行权和类似路径条件。2 这导致路径条件以一种天真的方式被应用，即在有限差分网格的每个节点上，如下文 (5.3) 中定义的状态变量 x 被转换为相应的基础资产价值 S，并且路径条件（例如，如果立即行权的收益超过持续价值，即持有期权的价值，则提前行权）基于此 S 进行评估。有更复杂的方法将有限差分方案适应提前行权的自由边界问题，这里不予介绍。3

下面描述的三种有限差分方案在一个类层次结构中实现，最简单的方案（“显式”方案）构成基类 FiniteDifference，ImplicitFiniteDifference 和 CrankNicolson 从中派生。公共类声明给于清单 5.3、5.6 和 5.7 — 注意，方案的实现仅在类构造函数和成员函数 rollBack() 中有所不同。鉴于所有方案都在状态 j 的整个网格上计算 PDE 的解，因此很容易提取对冲敏感度 delta 和 gamma 的有限差分近似值。成员函数 delta() 和 gamma() 将报告当前时间片中中央（平价）状态的这些值。当前切片的时间取决于 rollBack() 的前一次调用，并且通常只有在我们之前通过网格“回滚”到时间零时，调用 delta() 或 gamma() 才有意义，在这种情况下，将报告初始时间的对冲敏感度。

## 5.2 显式有限差分方法

考虑方程 (4.9)，即 Black/Scholes 偏微分方程，

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - \partial_2 C(t, S(t)) S(t))
```

考虑恒定股息收益率 $\delta$，这变为

```
\partial_1 C(t, S(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t)) S(t)^2 \sigma^2 = r(C(t, S(t)) - (r - \delta) \partial_2 C(t, S(t)) S(t))
```

并将变量更改为 $x = \ln S$ 并定义 $\nu := r - \delta$ 得到具有常系数的 PDE，

```
-\partial_t C(t, x(t)) = \frac{1}{2} \sigma^2 \partial_{2,2} C(t, x(t)) + \nu \partial_2 C(t, x(t)) - r C(t, x(t)) \quad (5.3)
```

即，$x$ 和 $t$ 在 $C$ 及其偏导数之外没有依赖关系。用关于 $t$ 的前向差商近似偏导数，并用关于 $x$ 的中心差商

```
class FiniteDifference {
public:
    FiniteDifference(const BlackScholesAsset& xS, double xr,
                     double xt, int xN, int xM);
    //// Calculate the value of the underlying asset at a given
    //// grid point.
    inline double underlying(int i, ////< Time index
                             int j ////< State index
                             ) const;
    inline void underlying(int i, Array<double,1>& u) const;
    inline void apply_payoff(int i, boost::function<double (double)> f);
    virtual void rollback(int from, int to);
    //// Rollback with early exercise or similar condition.
    virtual void rollback(int from, int to,
                          boost::function<double (double,double)> f);
    inline double result() const { return gridSlice(Nj); };
    double delta() const;
    double gamma() const;
};
```

商，得到

\[ - \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - r C_{i+1,j} \quad (5.4) \]

其中 \( C_{i,j} = C(t_i, x_j) \)，对所有 \( i \) 和 \( j \) 有 \( t_{i+1} = t_i + \Delta t \) 和 \( x_{j+1} = x_j + \Delta x \)。遵循 Clewlow 和 Strickland (1998) 的表述，这可以写成

\[ \begin{aligned} C_{i,j} &= p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1} \quad (5.5) \\ p_u &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} + \frac{\nu}{2\Delta x} \right) \\ p_m &= 1 - \Delta t \frac{\sigma^2}{\Delta x^2} - r \Delta t \\ p_d &= \Delta t \left( \frac{\sigma^2}{2\Delta x^2} - \frac{\nu}{2\Delta x} \right) \end{aligned} \]

以这种方式从时间 \( t_{i+1} \) “回滚”到时间 \( t_i \) 在类 FiniteDifference 的成员函数 rollback() 中实现（参见清单 5.4）。在极限情况下，(5.5) 等同于在（三叉）树上计算贴现期望。同样，在任何离散化水平下，如果有人

4 另请参见网站上的 C++ 源文件 FiniteDifference.cpp。

```
void FiniteDifference::rollback(int from,int to)
{
    int i,j;
    for (i=from-1;i>=to;i--) {
        for (j=1;j<2*Nj-1;j++) {
            tmp(j) = pu * gridslice(j+1) + pm * gridslice(j)
                + pd * gridslice(j-1);
            gridslice = tmp;
        }
        // boundary conditions
        boundary_condition(gridslice); }
}
```

清单 5.4：通过显式有限差分网格“回滚”。

将 (5.3) 中的 \(rC(t,x(t))\) 近似为 \(rC_{i,j}\)，而不是像 (5.4) 中的 \(rC_{i+1,j}\)，即

\(-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 \frac{C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}}{\Delta x^2} + \nu \frac{C_{i+1,j+1} - C_{i+1,j-1}}{2\Delta x} - rC_{i,j}\) (5.6)

这产生

\(C_{i,j} = \frac{1}{1+r\Delta t}(p_u C_{i+1,j+1} + p_m C_{i+1,j} + p_d C_{i+1,j-1})\) (5.7)

\(p_u = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)\)

\(p_m = 1 - \Delta t \frac{\sigma^2}{\Delta x^2}\)

\(p_d = \frac{1}{2}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)\)

然而，类 `FiniteDifference` 中的实现使用表示式 (5.5)，其中 \(p_u\)、\(p_m\) 和 \(p_d$ 在构造函数中初始化。此外，构造函数设置了有限差分方案运行的 \((\Delta t, \Delta x)$ 网格。

这里必须小心以确保方案收敛。为了当前论证的目的，对于网格边界之外的任何 \(j$，将 \(C_{i,j}$ 设置为零。然后 (5.7) 可以写成矩阵形式为

\(C_{i,:} = A C_{i+1,:}.\) (5.8)

```
FiniteDifference::
FiniteDifference(const double r,double T,int N,int M)
{
    // precompute constants
    double sig = S.volatility(0.0,T);
    dt = T / N;
    nu = r - 0.5 * sig*sig;
    // Adjust nu for dividend yield - note that average dividend yield
    // over the life of the option is used. This is OK for European
    // options, but inaccurate for path-dependent (including American)
    // options when dividends actually are time-varying. */
    nu -= S.dividendYield(0.0,T);
    dx = sig * std::sqrt(3.0 * dt);
    edx = std::exp(dx);
    double sigx = sig/dx;
    sigxdx = sigx;
    pu = 0.5 * dt * (sigx + nu / dx);
    pm = 1.0 - dt * sigx - r * dt;
    pd = 0.5 * dt * (sigx - nu / dx);
}
```

清单 5.5：类 FiniteDifference 的构造函数。

其中

\( A = \begin{pmatrix} p_m & p_u & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & p_d & p_m \end{pmatrix} \)

因此我们有

\( C_{0,-} = A^k C_{k,-}. \tag{5.9} \)

用于将某个任意时间步 \( k$ 中的值回滚到时间零。不可避免地，\( C_{k,-}$ 将因某些数值误差 \( e_{k,-}$ 而偏离“真实”的理论值 \( C_k$。仅考虑时间 \( k$ 处的此误差，(5.9) 变为

\( C_{0,-} = A^k(C_{k,-} + e_{k,-}) \tag{5.10} \)

即，\( C_{0,-}$ 将受到误差 \( A^k e_{k,-}$ 的影响。因此问题是，乘以 \( A^k$ 是减弱还是加剧误差，并且只有在前一种情况下

方案才可被视为稳定。为了回答这个问题，Seydel (2006) 提供了线性代数中的两个有用引理。5

### 引理 5.1

定义 \(\rho(A)$ 为 \(M \times M$ 矩阵 \(A$ 的谱半径，

\(\rho(A) := \max_i |\lambda_i^A|\)

其中 \(\lambda_1^A, \dots, \lambda_M^A$ 是 \(A$ 的特征值。那么

\(\rho(A) < 1 \Leftrightarrow A^k z \to 0 \text{ for all } z \text{ and } k \to \infty \Leftrightarrow \lim_{k \to \infty} \{(A^k)_{ji}\} = 0\)

因此，如果 \(A$ 最大绝对特征值小于 1，则 (5.10) 中的误差会被减弱。为了推导确保这一点的 \(\Delta x$ 的充分条件，我们使用

### 引理 5.2

令 \(G = \begin{pmatrix} \alpha & \beta & 0 \\ \gamma & \ddots & \ddots & 0 \\ \vdots & \ddots & \ddots & \beta \\ 0 & & \gamma & \alpha \end{pmatrix}$ 为一个 \(M \times M$ 矩阵。

\(G$ 的特征值 \(\lambda_j^G$ 和特征向量 \(v^{(j)}$ 为

\(\lambda_j^G = \alpha + 2\beta \sqrt{\frac{\gamma}{\beta}} \cos \frac{j\pi}{M+1}, \quad j=1, \dots, M\)

\(v^{(j)} = \left( \sqrt{\frac{\gamma}{\beta}} \sin \frac{j\pi}{M+1}, \left( \sqrt{\frac{\gamma}{\beta}} \right)^2 \sin \frac{2j\pi}{M+1} \dots \left( \sqrt{\frac{\gamma}{\beta}} \right)^M \sin \frac{Mj\pi}{M+1} \right)\)

因此，如果误差被减弱，则

\(\left| p_m + 2p_u \sqrt{\frac{p_d}{p_u}} \cos \frac{j\pi}{M+1} \right| < 1 \quad \forall 1 \le k \le M \Leftrightarrow |p_m + 2\sqrt{p_d p_u}| < 1 \quad \forall 1 \le k \le M\)

代入 (5.7)，这变为

\(\left| 1 - \Delta t \frac{\sigma^2}{\Delta x^2} \pm \Delta t \left( \frac{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} }{\Delta x^2} \right) \right| < 1 \Leftrightarrow \begin{cases} \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < \frac{\sigma^2}{\Delta x^2} \\ \Delta t \sqrt{ \left( \frac{\sigma^2}{\Delta x^2} \right)^2 - \frac{\nu^2}{\Delta x^2} } < 2 - \Delta t \frac{\sigma^2}{\Delta x^2} \end{cases}\)




注意，除非利率 $r$ 极高，

$$
\frac{\sigma^2}{\Delta x^2} > \frac{\nu}{\Delta x}
$$

否则对于网格的任何有意义的细化，上述两个不等式中的第一个都将成立。对于第二个不等式，我们有

$$
\Delta t \sqrt{\left(\frac{\sigma^2}{\Delta x^2}\right)^2 - \frac{\nu^2}{\Delta x^2}} - 2 < \Delta t \frac{\sigma^2}{\Delta x^2} \Leftrightarrow \frac{\sigma^2}{\Delta x^2} \le \frac{1}{\Delta t} \Leftrightarrow \Delta x \ge \sigma \sqrt{\Delta t}
$$

因此，将状态空间网格的 $\Delta x$ 减半需要将时间轴细化四倍，这会大幅增加计算量。出于这个原因，人们可能更倾向于使用下文描述的无条件稳定方法，如隐式有限差分和 Crank/Nicolson 方案。`FiniteDifference` 的构造函数遵循 Clewlow 和 Strickland (1998) 并设置

$$
\Delta x = \sigma \sqrt{3 \Delta t}
$$

请参考清单 5.5。构造函数参数分别是底层资产 `BlackScholesAsset`、（恒定的）连续复利无风险利率 $r$、时间跨度 $T$、时间步数 $N$ 以及底层资产初始价格两侧各 $n$ 个 $\Delta x$ 空间步数。因此 $\Delta t = T/N$，且 $M$（每个时间点网格中的状态数）等于 $2n+1$。在回溯网格时，这些状态将保存在 `Array` gridslice 中。

`FiniteDifference` 的构造函数还将 `boundary_condition` 设置为线性外推。在回溯时，计算网格最外层状态的值需要边界条件，即 (5.7) 不用于计算这些最外层状态（参见清单 5.4 中的内部 `for` 循环），因为这将需要方程右侧超出网格边缘的 $C$ 值。相反，这些值是通过将 `boundary_condition` 应用于 `gridslice` 来计算的，即在当前线性外推的情况下，

$$
C_{i,0} = C_{i,1} + (C_{i,1} - C_{i,2}) \\ C_{i,2n} = C_{i,2n-1} + (C_{i,2n-1} - C_{i,2n-2})
$$

## 5.3 隐式有限差分方法

该方法将 (5.6) 中时间 $i+1$ 处相对于状态变量 $x$ 的有限差分替换为时间 $i$ 处的相应有限差分，即

$$
- \frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2} \sigma^2 \frac{C_{i,j+1} - 2C_{i,j} + C_{i,j-1}}{\Delta x^2} + \nu \frac{C_{i,j+1} - C_{i,j-1}}{2\Delta x} - r C_{i,j} \quad (5.11)
$$

```cpp
class ImplicitFiniteDifference : public FiniteDifference {
public:
ImplicitFiniteDifference(const BlackScholesAsset& xS,
double xr, double xT, int xN, int xNj);
virtual void rollback(int from, int to);
// Rollback with early exercise (or similar) condition.
virtual void rollback(int from, int to,
boost::function<double (double,double)> f);
};
```

清单 5.6: ImplicitFiniteDifference 类的公共接口

如前所述，合并同类项可得

$$
C_{i+1,j} = p_u C_{i,j+1} + p_m C_{i,j} + p_d C_{i,j-1} \quad (5.12)
$$

$$
p_u = -\frac{1}{2} \Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)
$$

$$
p_m = 1 + \Delta t \frac{\sigma^2}{\Delta x^2} + r \Delta t
$$

$$
p_d = -\frac{1}{2} \Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)
$$

其中系数 $p$ 不再可解释为概率。在网格中逆向推进时，每个方程 (5.12) 都有三个未知数（方程右侧的 $C_i$）。然而，如果同时查看网格中特定时间 $i$ 的所有状态，则在网格边缘设置

$$
C_{i,1} - C_{i,0} = C_{i+1,1} - C_{i+1,0}
$$

$$
C_{i,2n} - C_{i,2n-1} = C_{i+1,2n} - C_{i+1,2n-1} \quad (5.13)
$$

```cpp
class CrankNicolson : public FiniteDifference {
public:
    CrankNicolson(const BlackScholesAsset& xS,
                  double xr, double xT, int xN, int xM);
    virtual void rollback(int from, int to);
    // Rollback with early exercise (or similar) condition.
    virtual void rollback(int from, int to,
                          boost::function<double (double,double)> f);
};
```

清单 5.7: CrankNicolson 类的公共接口

然后得到三对角方程组

$$
\begin{pmatrix} -1 & 1 & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & -1 & 1 \end{pmatrix} \begin{pmatrix} C_{i,0} \\ C_{i,1} \\ \vdots \\ \vdots \\ C_{i,2n-1} \\ C_{i,2n} \end{pmatrix} = \begin{pmatrix} C_{i+1,1} - C_{i+1,0} \\ C_{i+1,1} \\ \vdots \\ \vdots \\ C_{i+1,2n-1} \\ C_{i+1,2n} - C_{i+1,2n-1} \end{pmatrix}
$$

该方程组必须在每个时间步求解。该方程组的系数矩阵在类 ImplicitFiniteDifference 的构造函数中设置，并通过调用

```
interface CLAPACK::SolveTridiagonal() (5.14)
```

（该调用封装了相应的 CLAPACK 库函数）从成员函数 rollback()^6 求解。

## 5.4 Crank/Nicolson 方案

Crank 和 Nicolson (1947) 得到一种有限差分方案，该方案与隐式方案一样无条件稳定，但在时间维度上实现了更好的收敛顺序（\(O(\Delta x^2)\) 而非 \(O(\Delta t)\)）。他们的基本思想是对前向和后向差分方法求平均，从而在 \((i + \frac{1}{4})\) 处近似空间和时间导数。再次遵循 Clewlow 和 Strickland (1998) 的记法，这得到

6 实现细节请参见网站上的 FiniteDifference.cpp。

$$
-\frac{C_{i+1,j} - C_{i,j}}{\Delta t} = \frac{1}{2}\sigma^2 (C_{i+1,j+1} - 2C_{i+1,j} + C_{i+1,j-1}) + (C_{i,j+1} - 2C_{i,j} + C_{i,j-1}) \frac{1}{2\Delta x^2} + \nu \frac{(C_{i+1,j+1} - C_{i+1,j-1}) + (C_{i,j+1} - C_{i,j-1})}{4\Delta x} - r \frac{C_{i+1,j} + C_{i,j}}{2} \quad (5.15)
$$

如前所述，合并同类项可得

$$
p_u C_{i,j+1} + p_m C_{i,j} + p_d C_{i,j-1} = -p_u C_{i+1,j+1} - (p_m - 2)C_{i+1,j} - p_d C_{i+1,j-1}
$$

$$
p_u = -\frac{1}{4}\Delta t \left( \frac{\sigma^2}{\Delta x^2} + \frac{\nu}{\Delta x} \right)
$$

$$
p_m = 1 + \Delta t \frac{\sigma^2}{2\Delta x^2} + \frac{r \Delta t}{2}
$$

$$
p_d = -\frac{1}{4}\Delta t \left( \frac{\sigma^2}{\Delta x^2} - \frac{\nu}{\Delta x} \right)
$$

使用与隐式方案相同的边界条件 (5.13)，这得到三对角方程组

$$
\left( \begin{array}{ccccccc} -1 & 1 & 0 & 0 & \cdots & 0 & 0 \\ p_d & p_m & p_u & 0 & \cdots & 0 & 0 \\ 0 & p_d & p_m & p_u & \cdots & 0 & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots & \vdots \\ 0 & 0 & \cdots & 0 & p_d & p_m & p_u \\ 0 & 0 & \cdots & 0 & 0 & -1 & 1 \end{array} \right) \left( \begin{array}{c} C_{i,0} \\ C_{i,1} \\ \vdots \\ \vdots \\ C_{i,2n-1} \\ C_{i,2n} \end{array} \right) = \left( \begin{array}{c} C_{i+1,1} - C_{i+1,0} \\ -p_u C_{i+1,2} - (p_m - 2)C_{i+1,1} - p_d C_{i+1,0} \\ \vdots \\ -p_u C_{i+1,2n} - (p_m - 2)C_{i+1,2n-1} - p_d C_{i+1,2n-2} \\ C_{i+1,2n} - C_{i+1,2n-1} \end{array} \right)
$$

与隐式方案一样，该方程组的系数矩阵在类 CrankNicolson 的构造函数中设置，并在其成员函数 rollback() 中对每个时间步求解。

此页故意留空

# 隐含波动率和波动率微笑

回顾欧洲看涨期权 Black 和 Scholes (1973) 公式的最简单形式，

$$
C(t) = X(t)N(h_1) - Ke^{-r(T-t)}N(h_2) \qquad (6.1)
$$

$$
h_{1,2} = \frac{\ln \frac{X(t)}{K} - r(T-t) \pm \frac{1}{2}\sigma_X^2(T-t)}{\sigma_X\sqrt{T-t}}
$$

对于不支付股息的资产 $X(t)$，具有恒定（标量）波动率 $\sigma_X$、行权价 $K$、到期时间 $T-t$ 和恒定连续复利无风险利率 $r$。$K$ 和 $T-t$ 在期权合同中指定，$X(t)$ 和 $r$ 可以假设在市场上可观察。只有波动率 $\sigma_X$ 不可直接观察。在没有任何其他市场信息的情况下，一种简单的方法是将其估计为底层资产过去对数收益率的年化标准差。然而，如果 $X$ 的期权在市场上活跃交易，期权价格 $C(t)$ 可以在市场上观察到，这使我们能够反转公式 (6.1) 以确定 *隐含波动率* $\sigma_X$。由于 $\sigma_X$ 以高度非线性的方式进入 (6.1)，这无法解析求解，但由于 (6.1) 在 $\sigma_X$ 中是单调的，求解 $\sigma_X$ 是一个行为良好的定点问题，具有唯一解（对于任何无套利期权价格 $C(t)$）。因此，可以使用 `RootSearch` 类模板计算它，如 `BlackScholesAsset` 的成员函数 `impliedVolatility()` 中实现（清单 6.1），它比 (6.1) 更通用，因为它允许利率期限结构和股息收益率期限结构。

使用由衍生金融工具流动价格隐含的模型参数通常称为 *模型校准*，这与基于底层资产价格过去时间序列的统计 *模型估计* 相对。在使用模型对市场上其他流动性较低的衍生品进行定价时，通常优先采用前者。首先，这是因为它确保（在模型假设范围内）定价是无套利的。其次，在流动价格反映市场参与者观点集合的程度上，

1 只要利率是确定性的，它们不必是常数——$r$ 可以解释为在到期时间 $T$ 的零息债券连续复利收益率意义上的“平均”利率。即使随机利率也可以在一定程度上容纳，见第 8 章。当然，在实践中，关于哪种利率应用于折现期权收益存在一些歧义，但该讨论超出了本文范围
2 在这种情况下，关于 Black/Scholes 期权定价，见第 4 章。





```cpp
// Calculate the implied volatility for a given price.
double BlackScholesAsset::
impliedVolatility(double price,double mat,double K,double r,
int sign) const
{
	/* Create function for Black/Scholes formula with only the
	volatility variable, all other inputs fixed. Volatility
	is represented as the integral over squared volatility
	over the life of the option. */
	boost::function<double> objective_function
	= boost::bind(&BlackScholesAsset::genericBlackScholes,
	this,(double)(zero+(+dividend)(mat))/(+dividend)(0.0)),
	(double)(K*exp(-mat*r)),_1,sign);
	// instantiate Roots class
	RootsBoost::function<double (double),double,double>
	rs(objective_function,price,0.3,0.2,1e-9);
	// Solve for volatility input
	double vol = rs.solve();
	// Return implied volatility as annualised volatility.
	return sqrt(vol/mat);
}
```

## 清单 6.1：计算 Black/Scholes 隐含波动率

关于未来的思考，模型校准是前瞻性的，而模型估计是回顾性的。

给定同一标的资产不同到期日的期权市场价格，通常会得到不同到期日的不同隐含波动率。通常，如果允许时间变化的确定性波动率，例如第 4 章定理 4.7 中所示，这仍可与 Black/Scholes 模型相协调。³ 这称为波动率期限结构。给定同一标的资产不同行权价的期权市场价格，通常也会得到不同的隐含波动率。由于虚值期权的隐含波动率通常高于平值期权，这称为波动率微笑。波动率微笑的期限结构构成了波动率曲面。然而，波动率微笑无法与 Black/Scholes 模型的假设相协调；微笑的存在是市场对模型错误的明确声明，⁴ 具体而言，是其假设标的资产遵循几何布朗运动，并且在每个时间跨度上服从对数正态分布。

大量研究致力于构建更好地反映市场上观察到的期权价格的模型，但至今尚未有任何模型达到能够与 Black/Scholes 相抗衡的主导地位和广泛接受度。在本章中，我们将考虑两种方法：隐含分布和随机波动率。

## 6.1 计算隐含分布

早期，Breeden 和 Litzenberger (1978) 指出，给定特定到期日连续行权价的期权价格，可以恢复到期时标的资产价值的风险中性概率分布：假设标的资产 X(T) 的风险中性概率密度为 f(x)，并考虑行权价为 K 的看跌期权的远期价格 P，

$P = E[(K - X(T))^+] = \int_{-\infty}^{K} (K - x)f(x)dx$ (6.2)

对 K 求导，可得

$\frac{\partial P}{\partial K} = (K - K)f(K) + \int_{-\infty}^{K} f(x)dx$ (6.3)

$\frac{\partial^2 P}{\partial K^2} = f(K)$ (6.4)

将模型拟合到隐含风险中性分布是确保与当前市场价格一致的最直接方法。在实践中，期权市场价格仅在少数行权价可得，因此有必要进行插值。这种插值可以在三个层面之一实现：期权价格、隐含波动率或隐含分布。乍看之下，在隐含波动率层面进行插值颇具吸引力，因为这抽象了进入期权价格的所有其他市场和合约变量，仅关注这些价格中包含的增量（即波动率）信息。然而，为了维持无套利而需要对隐含波动率的插值施加的条件并不直截了当。6 相比之下，任何插值的隐含概率密度，只要它是有效的密度，就天然是无套利的。

5 注意，考虑期权的远期价格消除了对预期收益进行贴现的需要。如果利率是确定性的，这意味着 f(x) 仍将对应于通常的即期风险中性概率度量。如果利率是随机的，f(x) 将对应于时间 T 的远期度量（参见第 9 章）。6 关于此问题的讨论，参见 Jackwerth (2004)。另外，欧洲看涨期权价格无套利插值的一种可能方法在下文 6.2 节中讨论。

表示拟合观察到的期权价格的隐含风险中性密度的一种特别易处理的方法是 Gram/Charlier Type A 级数展开。在适当假设下，一个模型，其中标的资产价值对数的风险中性密度由 Gram/Charlier Type A 级数展开给出，可以说与 Black/Scholes 模型一样易于处理：正如 Corrado (2007) 首次证明的那样，欧洲期权可以用完整的（未截断）级数展开解析定价；事实上，Skipper/Buchen 公式 (4.52) 用于在 Black/Scholes 环境下定价大类异型期权，也推广到多个资产在多个时间点的联合分布由 Gram/Charlier Type A 级数展开给出的情况。后一种情况超出了本文的范围，但有兴趣的读者可参阅 Schlögl (2013)。

在单一资产 X 和单一到期日 T 的情况下，令 x 为 X(T) 的标准化对数值，即：

```
x = \frac{\ln X(T) - E[\ln X(T)]}{\sqrt{\text{Var}[\ln X(T)]}} \quad (6.5)
```

并作如下假设

### 假设 6.1. 在固定时间 t 和固定到期日 T 下，资产价格 X(T) 的对数的标准化风险中性分布由 Gram/Charlier Type A 级数展开给出

```
f(x) = \sum_{j=0}^\infty c_j \text{He}_j(x) \phi(x) \quad (6.6)

c_r = \frac{1}{r!} \int_{-\infty}^\infty f(x) \text{He}_r(x) dx

\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}
```

即 \(\phi(x)\) 是标准正态密度函数。

Hermite 多项式 \(\text{He}_c(\cdot)\) 由以下恒等式定义

```
(-D)^c \phi(x) = \text{He}_c(x) \phi(x) \quad (6.7)
```

其中

```
D = \frac{d}{dx}
```

是微分算子。因此 \(\text{He}_0(x) = 1\) 且 \(\text{He}_1(x) = x\)，高阶多项式可通过递推关系生成

```
\text{He}_{n+1}(x) = x \text{He}_n(x) - n \text{He}_{n-1}(x) \quad (6.8)
```

无套利要求对 \(E[\ln X(T)]\) 施加 Corrado (2007) 所称的“显式鞅限制”，即：

### 命题 6.2. 在假设 6.1 下，资产价格 \(X(T)\) 的对数的风险中性期望值 \(\mu\) 必须满足

```
\mu = \ln \frac{X(t)}{B(t,T)} - \ln \sum_{j=0}^\infty c_j \sigma^j - \frac{1}{2} \sigma^2 \quad (6.9)
```

其中 \(X(t)\) 是当前资产价值，\(B(T,t)\) 是时间 t 下到期于 T 的零息债券的价值，\(\sigma\) 是 \(\ln X(T)\) 的标准差。

令 \(\sigma = \sqrt{\text{Var}[\ln X(T)]}\)，则可得⁸

### 命题 6.3. 在假设 6.1 下，时间 t 上资产 \(X(T)\) 到期日为 T 的看涨期权价格由以下给出

```
\(\begin{aligned} C &= B(T,t) \int_{-\infty}^{\infty} [e^{\sigma x + \mu} - K]^+ f(x) \, dx \\ &= X(t)N(d^*) - B(T,t)KN(d^* - \sigma) \\ &+ X(t) \left( \sum_{j=0}^{\infty} c_j \sigma^j \right)^{-1} \phi(d^*) \sum_{j=2}^{\infty} \sum_{i=1}^{j-1} c_i \sigma^i He_{j-1-i}(-d^* + \sigma) \end{aligned}\)
```

其中

```
\(d^* = \frac{\mu - \ln K + \sigma^2}{\sigma}\)
```

根据提议 6.3，可以使用固定到期日不同行权价的一组市场期权价格来校准标的资产价格的风险中性分布。使用 (6.10) 计算期权价格时，无穷级数在有限项后截断。众所周知，在这种情况下，由于 Gram/Charlier 级数 A 展开中的多项式项，需要对 (6.6) 中的展开系数 \(c_j\) 施加条件，以确保 \(f(x)\) 表示一个有效的概率密度且 \(f(x) \ge 0 \forall x\)。⁹ 对第四阶矩进行截断（这是文献中最常考虑的情况），Jondeau 和 Rockinger (2001) 描述了 \(c_3\) 和 \(c_4\) 的允许取值集合。基于他们的结果，可以在校准的优化中施加约束（通常涉及最小化市场价格与模型价格之间的某种平方距离），以始终产生有效密度。不幸的是，不清楚如何以实用的方式将他们的方法扩展到涉及更高阶矩的截断 Gram/Charlier 展开。然而，常见的无约束非线性优化算法可以调整，以确保校准的展开系数确实产生有效的概率密度。在此，我们通过将 Brent 的线搜索限制在 Powell 算法中的截断 Gram/Charlier 展开允许系数的凸集内来实现这一点。

始终有 \(c_0 = 1\)，并且我们将 \(f(x)\) 标准化为零期望和



通过设置 \(c_1 = 0\) 和 \(c_2 = 0\) 实现单位方差。我们通过设置 \(c_j = 0 \forall j > k\)（对某些 \(k \ge 4\) 的选择）来截断级数展开。记

```
\(\mathcal{C}_k = \{(c_3, c_4, \dots, c_k) \in \mathbb{R}^{k-2} | f(x) \ge 0 \forall x\} \quad (6.12)\)
```

当级数在 \(k\) 处截断时，允许系数的集合。注意，如果对于奇数 \(j\) 有 \(c_j \neq 0\)，则必须有 \(c_{j+1} \neq 0\)，才能得到有效的密度。这是因为，如果 \(f(x)\) 的多项式项中最高指数（设为 \(j\)）为奇数，则对于 \(c_j > 0\) 存在 \(\eta < 0\) 使得 \(f(x) < 0 \forall x > \eta\)，而对于 \(c_j < 0\) 存在 \(\eta > 0\) 使得 \(f(x) < 0 \forall x > \eta\)。因此，对于奇数 \(k\)，\(\mathcal{C}_k = \mathcal{C}_{k-1}\)，因此只需考虑偶数 \(k\) 即可。此外，我们有

## 引理 6.4 (6.12) 定义了一个凸集。

证明：如果系数向量 \(c^{(1)}\) 和 \(c^{(2)}\) 是 \(\mathcal{C}_k\) 的元素，即

```
\(\sum_{i=0}^k c_i^{(1)}\text{He}_i(x) \ge 0 \text{ and } \sum_{i=0}^k c_i^{(2)}\text{He}_i(x) \ge 0 \forall x\)
```

则立即可得，对于任意 \(0 \le \alpha \le 1\)

```
\(\sum_{i=0}^k (\alpha c_i^{(1)} + (1-\alpha)c_i^{(2)})\text{He}_i(x) \ge 0 \forall x\)
```

即 \(\alpha c^{(1)} + (1-\alpha)c^{(2)} \in \mathcal{C}_k\)。

令 \(x_1, \dots, x_k\) 表示多项式

```
\(\sum_{i=0}^k c_i \text{He}_i(x)\)
```

的 \(k\) 个（可能为复数）根。如果对于至少一个 \(1 \le i \le k\)，\(x_i \in \mathbb{R}\) 且 \(x_i = x_j\) 对于偶数个不同的 \(j \neq i\)，则 \(c \notin \mathcal{C}_k\)。\(\mathcal{C}_k\) 沿任何给定方向 \(d \in \mathbb{R}^{k-2}\) 的边界可以通过两次一维搜索来确定。假设当前位置为 \(c^{(0)} \in \mathcal{C}_k\)。沿方向 \(d\) 的移动可以表示为 \(c^{(1)} = c^{(0)} + \lambda d, \lambda \in \mathbb{R}\)，我们搜索最小的 \(\lambda_{\text{upper}} > 0\) 和最大的 \(\lambda_{\text{lower}} < 0\)，使得 \(c^{(1)} \notin \mathcal{C}_k\)，如上述标准所确定。12

12 多项式根可以很容易地使用拉格雷方法计算——参见例如 Press, Teukolsky, Vetterling 和 Flannery (2007)。

然后我们可以修改 Brent 的线搜索，找到一个 \(\lambda_{\text{min}}\)，使我们从 \(c^{(0)}\) 沿方向 \(d\) 移动到校准目标函数的最小值，同时确保 \(\lambda_{\text{lower}} < \lambda_{\text{min}} < \lambda_{\text{upper}}\)。一旦我们有了沿任意方向 \(d\) 的这一一维最小化算法，就可以使用 Powell 算法进行多维最小化。

A probability density \(f(x)\) given by a truncated Gram/Charlier Type A

```
// Constructor.
GramCharlierAsset(
GramCharlier& xgc, //<< Gram/Charlier expanded density for the
// standardised risk-neutral distribution.
double xsgm, //<< Volatility level.
double ini, //<< Initial ("time zero.") value of the
// underlying asset.
double xT //<< Maturity for which the risk-neutral
// distribution is valid.
) : gc(xgc),sgm(xsgm),xzero(ini),T(xT),prices_(3) {};
```

## 列表 6.2: GramCharlierAsset 的构造函数

级数展开，即

\(f(x) = \sum_{j=0}^m c_j \text{He}_j(x) \phi(x)\) (6.13)

由类 GramCharlier 表示。默认构造函数设置 \(m = 0\)，\(c_0 = 1\)，即 \(f(x)\) 此时为标准正态密度 \(\phi(x)\)。或者，构造函数

```
GramCharlier(const Array<double,1>& xcoeff); (6.14)
```

允许直接指定系数 \(c_j\)。此外，系数 \(c_j\) 和波动率缩放参数 \(\sigma\) 由成员函数

```
double fit::coefficients(
boost::function<double (double)> objective_function,
double sgm,int dim,double eps = 1e-12);
```

通过最小化外部提供的 objective_function 进行校准，其中 sgm 是 \(\sigma\) 的初始猜测值，dim 是 (6.13) 中的截断阈值 \(m\)，eps 决定 Powell 最小化何时被认为已收敛。

类 GramCharlier 由类 GramCharlierAsset 用于表示底层资产的风险中性分布；其构造函数在列表 6.2 中给出。注意，GramCharlier 的实例是通过引用传递给 GramCharlierAsset 的；因此，当 GramCharlierAsset 的风险中性分布校准到市场数据时，这会相应地更改原始 GramCharlier 实例中的系数。成员函数

```
double call (double K,
double domestic_discount,
double foreign_discount = 1.0) const; (6.15)
```

实现了看涨期权公式 (6.10) 的一个稍微更通用的版本，即

\(C = X(t)\tilde{B}(t,T)\mathcal{N}(d^+) - B(t,T)K\mathcal{N}(d^+ - \sigma)\) (6.16)
\+ X(t) \left( \sum_{j=0}^\infty c_j \sigma^j \right)^{-1} \phi(d') \sum_{j=2}^\infty \sum_{i=1}^{j-1} c_j \sigma^j \text{He}_{j-1-i}(-d' + \sigma)

/* Best fit calibration to a given set of Black/Scholes implied
volatilities. */
double GramCharlierAsset::calibrate(const Array<double,1>* xtrikes,
                                     const Array<double,1>* xvols,
                                     double domestic_discount,
                                     double foreign_discount,
                                     int highest_moment)
{
   int i;
   strikes = *xtrikes;
   int len = strikes->extent(firstDim);
   if (len) prices_.resize(len);
   // Forward price of underlying
   double fwd = xzero * foreign_discount/domestic_discount;
   // Convert implied volatilities to call option prices
   for (i=0;i<len;++i)
      prices_(i) = domestic_discount *
                   genericBlackScholes(fwd,(*strikes)(i),
                                       (*xvols)(i)*sqrt(i),(*i),T,1);
   domestic_ = domestic_discount;
   foreign_ = foreign_discount;
   // Pass objective function to Gram/Charlier calibration routine
   boost::function<double (double)> objective_function =
       boost::bind(std::mem_fun(
       &GramCharlierAsset::calibration_objective_function),this,_1);
   return gc.fit_coefficients(objective_function,
                              (*xvols)(0),highest_moment);
}

## 列表 6.3: 校准 GramCharlierAsset 的风险中性分布

with

\( d^* = \frac{\mu - \ln K + \sigma^2}{\sigma} \)
\( \mu = \ln \frac{X(t)\tilde{B}(t,T)}{B(T,T)} - \ln \sum_{j=0}^\infty c_j \sigma^j - \frac{1}{2}\sigma^2 \)

其中 \(\tilde{B}(T, T)\) 是“外币贴现因子”，也就是说，如果 \(X(t)\) 是以每单位外币对应的国内货币单位计价的汇率，则 (6.16) 是以国内货币计价行权的外币看涨期权的价格，而 \(\tilde{B}(t, T)\) 是外币贴现因子。或者，如果 \(X(t)\) 代表一个股票指数，其股息收益率为 \(y\)，则 \(\tilde{B}(t, T) = \exp\{-y(T - t)\}\) 可以解释为“股息贴现因子”。如果 \(X(t)\) 代表在期权存续期内不支付任何股息的资产，只需将 \(\tilde{B}(t, T) = 1\) 设置为默认值（`call()` 中的默认值）。

Calibration of the `GramCharlier` risk neutral distribution to market data is implemented in the member function `calibrate()` ( Listing 6.3). Market

/* Objective function for best fit calibration to a given set of
Black/Scholes implied volatilities. Note that this function
updates the volatility parameter sgm of GramCharlierAsset. */
double GramCharlierAsset::calibration_objective_function(double xsgm)
{
  int i;

  double result = 0.0;
  sgm = xsgm;

  for (i=0;i<strikes_->extent(firstDim);i++) {
    double redlf =
      (prices(i)-call((*strikes_)(i),domestic_, foreign_))
      / prices(i);

    result += redlf*redlf;
  }
  return result * 10000.0;
}

## 列表 6.4: 校准 GramCharlierAsset 风险中性分布时的目标函数

市场数据以给定行权价集合的 Black/Scholes 隐含波动率 xvols 的形式给出。highest_moment 决定截断阈值 m。在 calibrate() 中，Black/Scholes 隐含波动率被转换为期权价格。校准的目标是选择波动率缩放参数 \(\sigma\) 和 Gram/Charlier 系数 \(c_j\)，以最小化“市场”期权价格与成员函数 call() 给出的“模型”期权价格之间的平方相对差之和。这在成员函数 calibration_objective_function()（列表 6.4）中实现，由 calibrate() 传递给 GramCharlier::fit_coefficients()。

例如，考虑 2008 年 1 月 24 日 EUR/USD 期权（距离到期一个月）的市场数据（表 6.1）。期权值以“隐含波动率报价”的形式给出，适用于平值期权，以及 25% 和 10% 的“Delta”风险逆转（RR）和价差组合（BF）。风险逆转的“隐含波动率” \(\sigma_{RR}\) 由虚值看涨期权和看跌期权的 Black/Scholes 隐含波动率之差给出，而价差组合的“隐含波动率” \(\sigma_{BF}\) 由虚值看涨期权和看跌期权的 Black/Scholes 隐含波动率的平均值减去平值波动率 \(\sigma_{ATM}\) 得到。记 \(\sigma_C\) 和 \(\sigma_P\) 分别为虚值看涨期权和看跌期权的隐含波动率，在每个“Delta”水平上有

\(\sigma_C = \sigma_{BF} + \frac{1}{2}\sigma_{RR} + \sigma_{ATM}\) (6.17)

\(\sigma_P = \sigma_C - \sigma_{RR}\) (6.18)

“Delta”决定了虚值期权的行权价，其条件是期权 Delta 的绝对值等于规定的





| 期限 | ATM | 25D RR | 25D BF | 10D RR | 10D BF |
|---|---|---|---|---|---|
| 1W | 10.8750 | -0.7500 | 0.3253 | -1.2500 | 0.5000 |
| 2W | 10.3750 | -0.6250 | 0.3207 | -1.0000 | 0.5100 |
| 3W | 10.2500 | -0.5000 | 0.3058 | -0.8750 | 0.6300 |
| 1M | 9.5750 | -0.4500 | 0.2750 | -0.7500 | 1.1250 |
| 2M | 9.3250 | -0.4500 | 0.3000 | -0.7500 | 1.2250 |
| 3M | 9.2250 | -0.6000 | 0.3250 | -0.7500 | 1.3250 |
| 4M | 9.0505 | -0.4950 | 0.3535 | -0.8910 | 1.4191 |
| 6M | 8.9500 | -0.4750 | 0.3750 | -0.7500 | 1.4250 |
| 9M | 8.9500 | -0.5250 | 0.3990 | -0.7750 | 1.6234 |
| 1Y | 8.7500 | -0.5250 | 0.4000 | -0.8000 | 1.6125 |
| 18M | 8.6505 | -0.5445 | 0.4091 | -0.9801 | 1.6463 |
| 2Y | 8.6500 | -0.5250 | 0.4047 | -0.8000 | 1.7189 |
| 5Y | 7.6000 | -0.5500 | 0.3535 | -1.0692 | 1.7675 |

表 6.1 2011年1月24日USD/EUR平值（ATM）隐含波动率，25%-delta（25D）和10%-delta（10D）风险逆转（RR）及蝶差（BF）。来源：Numerix CrossAsset XL.

水平。13 例如，25%-delta看涨期权的行权价由

```
\frac{X(t)\tilde{B}(t,T)}{B(t,T)} \exp \left\{ -\sigma_C \sqrt{T-t} \mathcal{N}^{-1}(0.25) + \frac{1}{2} \sigma_C^2 (T-t) \right\} (6.19)
```

而对于25%-delta看跌期权，

```
\frac{X(t)\tilde{B}(t,T)}{B(t,T)} \exp \left\{ -\sigma_P \sqrt{T-t} \mathcal{N}^{-1}(0.75) + \frac{1}{2} \sigma_P^2 (T-t) \right\} (6.20)
```

将一个月期限的市场数据输入GramCharlier-Asset: calibrate()，14 我们得到m = 4时的合理拟合，m = 6时的更好拟合，以及m = 8时的完美拟合，如表6.2所示。图6.1比较了由此得到的归一化（即零均值和单位方差）风险中性密度与标准正态密度；请注意隐含分布的偏度和更肥的尾部。

13 通过期权Delta来表征行权价，比绝对行权价或相对“价内程度”更具信息性，因为它主要由（以非线性方式）标的资产分布中介于远期价格与行权价之间的标准差数量决定。绝对行权价无法说明期权是价内还是价外；如果相对行权价基于标的资产的当前现货价格和行权价（与波动率无关），则毫无意义。

14 参见本书网站上的GEMpirical.cpp。

| 行权价 | 隐含波动率 | Black/Scholes价格 | 拟合Gram/Charlier价格 m=4 | m=6 | m=8 |
|---|---|---|---|---|---|
| 1.44751 | 0.10075 | 0.0345393 | 0.0345391 | 0.0345243 | 0.0345393 |
| 1.47556 | 0.09575 | 0.0162668 | 0.0162429 | 0.0162719 | 0.0162668 |
| 1.50405 | 0.09625 | 0.0060296 | 0.0060350 | 0.0060288 | 0.0060296 |
| 1.41705 | 0.11075 | 0.0607606 | 0.0608989 | 0.0607624 | 0.0607606 |
| 1.53369 | 0.10325 | 0.0020562 | 0.0020558 | 0.0020563 | 0.0020562 |
| Sigma | | | 0.0296962 | 0.0295336 | 0.0295042 |
| Skewness | | | -0.221359 | -0.143105 | -0.101406 |
| Excess kurtosis | | | 1.65674 | 1.50254 | 1.45571 |
| c5 | | | N/A | 0.00475034 | 0.0106612 |
| c6 | | | N/A | 4.49E-05 | 0.000152405 |
| c7 | | | N/A | N/A | 0.000682596 |
| c8 | | | N/A | N/A | 0.000114547 |

表 6.2 对2011年1月24日一个月期限USD/EUR期权数据的拟合。

## 6.2 构建隐含波动率曲面

鉴于Breeden和Litzenberger（1978）关系（6.4），插值标准欧洲期权15价格无套利的充分条件是相对于行权价的二阶导数存在且为正。这里，让我们考虑Kahalé（2004）提出的方法，该方法满足此条件。假设对于固定期限，给定行权价 \(k_i, 0 < i \le n\) 的看涨期权市场价格。通过以下方式将这些期权价格作为行权价 \(k\) 在每个区间 \([k_i, k_{i+1}]\) 上的函数进行插值：

```
\(\psi_i(k) = f_+ N(d_+^{(i)}) - k N(d_-^{(i)}) + a_i k + b_i \quad (6.21)\)
\(d_+^{(i)} = \frac{\ln \frac{k}{k_i} + \frac{1}{2} \sigma_i^2}{\sigma_i} \quad d_-^{(i)} = d_+^{(i)} - \sigma_i\)
```

其中 \(\psi_i(k)\) 被视为期权的“远期”价格，即如果期权到期日为 \(T\) 且当前时间为 \(t\)，则期权价格 \(C(k)\) 由以下给出

```
\(C(k) = B(t, T) \psi_i(k) \quad \text{for } k \in [k_i, k_{i+1}] \quad (6.22)\)
```

与 \(B(t, T)\) 为时间 \(t\) 时到期于时间 \(T\) 的零息债券价格。允许对低于 \(k_1\) 和高于 \(k_n\) 的行权价进行外推，设置 \(k_0 = 0\) 和 \(k_{n+1} = \infty\)，尽管在这些行权价上我们只能考虑（6.21）的极限表达式，因此（6.22）变为

```
\(C(k) = B(t, T) \psi_i(k) \quad \text{for } k \in [k_i, k_{i+1}] - \{0, \infty\} \quad (6.23)\)
```

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_212_0.png)

图 6.1 对2011年1月24日一个月期限USD/EUR期权数据拟合的归一化隐含风险中性分布（实线），与标准正态分布（虚线）相比。

因此，需要对所有 \( 0 \le i \le n \) 确定（6.21）的系数 \( f_i, \sigma_i, a_i, b_i \)（\( 4n + 4 \) 个变量）。

首先，我们有四个极限条件（素号表示相对于行权价 \( k \) 的求导），

```
\lim_{k \to 0} C(k) = X(t) \Rightarrow f_0 + b_0 = \frac{X(t)}{B(t,T)} \quad (6.24)
\lim_{k \to 0} C'(k) = -B(t,T) \Rightarrow a_0 = 0 \quad (6.25)
\lim_{k \to \infty} C(k) = 0 \Rightarrow b_n = 0 \quad (6.26)
\lim_{k \to \infty} C'(k) = 0 \Rightarrow a_n = 0 \quad (6.27)
```

其次，系数必须选择以拟合行权价 \( k_i, 1 \le i \le n \) 处的观察到的期权价格 \(\overline{C}_i\)。这产生了 \( 2n \) 个方程

```
\psi_i(k_i) = \overline{C}_i \quad \forall 1 \le i \le n \quad (6.28)
\psi_i(k_{i+1}) = \overline{C}_{i+1} \quad \forall 0 \le i < n \quad (6.29)
```

第三，通过以下 \( 2n \) 个方程强制执行相对于行权价的连续一阶和二阶导数，

```
\psi'_i(k_{i+1}) - \psi'_{i+1}(k_{i+1}) = 0 \quad \forall 0 \le i < n \quad (6.30)
\psi''_i(k_{i+1}) - \psi''_{i+1}(k_{i+1}) = 0 \quad \forall 0 \le i < n \quad (6.31)
```

请注意，由于 \(\psi_i\) 相对于行权价的二阶导数与Black/Scholes公式相同，无套利的充分条件 \(C''(k) > 0\) 由构造满足。

使用极限条件（6.24）-（6.27）消除变量 \(a_0, b_0, a_n, b_n\) 后，我们得到一个 \(4n\) 维参数向量

\(\theta = (f_0, \sigma_0, f_1, \sigma_1, a_1, b_1, \dots, f_{n-1}, \sigma_{n-1}, a_{n-1}, b_{n-1}, f_n, \sigma_n)\)

这些参数的值可以通过求解方程组（6.28）-（6.31）来确定，例如使用第2.5.2节讨论的Newton/Raphson算法。为了实现这一点，请注意

\(\psi'_i(k) = \frac{\partial \psi_i}{\partial k} = -\mathcal{N}(d_2^{(i)}) + a_i \quad (6.32)\)

\(\psi''_i(k) = \frac{\partial^2 \psi_i}{\partial k^2} = \phi(d_2^{(i)}) \sigma_i^{-1} k^{-1} \quad (6.33)\)

此外，对于雅可比矩阵，我们需要 \(\psi_i, \psi'_i\) 和 \(\psi''_i\) 相对于系数 \(\sigma_i, a_i\) 和 \(b_i\) 的偏导数。对于 \(1 \le i \le n\)，有

\(\frac{\partial \psi_i}{\partial f_i} = \mathcal{N}(d_1^{(i)}) \quad \frac{\partial \psi'_i}{\partial f_i} = -\phi(d_1^{(i)}) \sigma_i^{-1} f_i^{-1}\)
\(\frac{\partial \psi''_i}{\partial f_i} = -\phi(d_1^{(i)}) \sigma_i^{-2} d_2^{(i)} f_i^{-1} k^{-1}\)

并且由于代换 \(b_0 = \frac{X(t)}{B(t, T)} - f_0\)，

\(\frac{\partial b_0}{\partial f_0} = \mathcal{N}(d_1^{(0)}) - 1\)

对于相对于 \(\sigma_i\) 的导数，对于 \(0 \le i \le n\)，有

\(\frac{\partial \psi_i}{\partial \sigma_i} = f_i \phi(d_1^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} + \frac{1}{2} \right) - k \phi(d_2^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} - \frac{1}{2} \right)\)
\(= f_i \phi(d_1^{(i)}) = k \phi(d_2^{(i)})\)
\(\frac{\partial \psi'_i}{\partial \sigma_i} = -\phi(d_2^{(i)}) \left( - \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} - \frac{1}{2} \right)\)
\(\frac{\partial \psi''_i}{\partial \sigma_i} = -\phi(d_2^{(i)}) \sigma_i^{-2} k^{-1} + \phi(d_2^{(i)}) d_2^{(i)} \left( \left( \ln \frac{f_i}{k} \right) \sigma_i^{-2} + \frac{1}{2} \right)\)

对于相对于 \(a_i\) 和 \(b_i\) 的导数，对于 \(1 \le i < n\)，有

\(\frac{\partial \psi_i}{\partial a_i} = k \quad \frac{\partial \psi'_i}{\partial a_i} = 1 \quad \frac{\partial \psi''_i}{\partial a_i} = 0\)
\(\frac{\partial \psi_i}{\partial b_i} = 1 \quad \frac{\partial \psi'_i}{\partial b_i} = 0 \quad \frac{\partial \psi''_i}{\partial b_i} = 0\)

## 6.3 随机波动率

构建反映市场中观察到的Black/Scholes隐含波动率经验特征（即隐含



波动率偏斜和微笑），目的是允许波动率随机演化。16 遵循Wilmott (2000)，可以指定基础资产$S(t)$的动态为

\[
dS(t) = \mu(t)S(t)dt + \sigma(t)S(t)dW(t) \quad (6.34)
\]

并假设波动率\(\sigma(t)\)遵循随机微分方程

\[
d\sigma(t) = p(S(t), \sigma(t), t)dt + q(S(t), \sigma(t), t)dW_2(t) \quad (6.35)
\]

与两个驱动布朗运动的平方变差由以下给出

\[
<dW_1, dW_2> = \rho dt
\]

给定额外资产V，其时刻t的价格取决于当前波动率\(\sigma(t)，可以类似于第4.2.1节中Black-Scholes PDE (4.9)的推导过程进行。对于某些衍生金融工具\(C(t, S(t), \sigma(t))，构建一个组合V，持有一单位C，做空\(\Delta\)单位S，并做空\(\Delta_1\)单位\(V_1\)。该组合价值的变化由以下给出

\[
\begin{aligned}
dV = \bigg(& \partial_1 C(t, S(t), \sigma(t)) + \frac{1}{2} \partial_{2,2} C(t, S(t), \sigma(t)) S(t)^2 \sigma^2 \\
& + \partial_{2,3} C(t, S(t), \sigma(t)) \rho \sigma(t) q(t) S(t) \\
& + \frac{1}{2} \partial_{3,3} C(t, S(t), \sigma(t)) q^2(S(t), \sigma(t), t) \bigg) dt \\
- \Delta_1 \bigg(& \partial_1 V_1(t, S(t), \sigma(t)) + \frac{1}{2} \partial_{2,2} V_1(t, S(t), \sigma(t)) S(t)^2 \sigma^2 \\
& + \partial_{2,3} V_1(t, S(t), \sigma(t)) \rho \sigma q(t) S(t) \\
& + \frac{1}{2} \partial_{3,3} V_1(t, S(t), \sigma(t)) q^2(S(t), \sigma(t), t) \bigg) dt \\
+ \bigg(& \partial_2 C(t, S(t), \sigma(t)) - \Delta_1 \partial_2 V_1(t, S(t), \sigma(t)) - \Delta \bigg) dS(t) \\
+ \bigg(& \partial_3 C(t, S(t), \sigma(t)) - \Delta_1 \partial_3 V_1(t, S(t), \sigma(t)) \bigg) d\sigma(t) \quad (6.36)
\end{aligned}
\]

选择\(\Delta\)和\(\Delta_1\)以求解

\[
\begin{aligned}
\partial_2 C(t, S(t), \sigma(t)) - \Delta_1 \partial_2 V_1(t, S(t), \sigma(t)) - \Delta &= 0 \\
\partial_3 C(t, S(t), \sigma(t)) - \Delta_1 \partial_3 V_1(t, S(t), \sigma(t)) &= 0
\end{aligned}
\]

16 另一种选择是假设基础股票价格遵循跳跃扩散过程。无论哪种情况，期权都不能仅通过在基础资产和无风险资产上的动态对冲策略来复制——为了完善市场，还需要进一步的可交易工具。关于这一点，出人意料地很少有文献，一个显著的例外是Carr and Schoutens (2007)的工作，他们将Heston (1993)的随机波动率模型扩展以允许跳跃，从而推导出涉及信用违约互换和方差互换作为对冲工具（除基础资产和无风险资产外）的期权的封闭形式定价公式。

eliminates all randomness in (6.36). In this case, the terms involving \(dS(t)\) and \(d\sigma(t)\) in (6.36) are zero, leaving only the terms involving \(dt\). Additionally assuming a constant risk-free interest rate \(r\), we must have

\[
dV = \dots dt = rVdt - rC(t, S(t), \sigma(t))dt - \Delta S(t) dt - \Delta_1 V_1(t, S(t), \sigma(t))dt \quad (6.37)
\]

Wilmott (2000) notes that one can collect all terms involving \(C\) on the left-hand side and all terms involving \(V_1\) on the right-hand side, i.e. (shortening notation by omitting function arguments)

\[
\frac{\partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma S \partial_{2,3} C + \frac{1}{4}q^2 \partial_{3,3} C + rS \partial_2 C - rC}{\partial_3 C} = \dots \quad (6.38)
\]

and therefore, since \(C\) and \(V_1\) will be derivative financial instruments with different contract specifications, both sides can only be functions of the independent variables \(S\), \(\sigma\) and \(t\). This can be expressed as

\[
\partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C + rS \partial_2 C - C = \Psi(S, \sigma, t) \partial_3 C \quad (6.39)
\]

This function \(\Psi\) can be expressed in terms of a market price of volatility risk (which could be calibrated to observed option prices). Again following Wilmott (2000), consider a position in \(C(t, S(t), \sigma(t))\) which is delta-hedged against changes in the value of underlying asset \(S\) only, i.e.

\[
V = C(t, S(t), \sigma(t)) - \Delta S(t).
\]

The change in this portfolio value is

\[
dV = \left( \partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma q S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C \right) dt + (\partial_2 C - \Delta) dS + \partial_3 C d\sigma \quad (6.40)
\]

with \(\Delta = \partial_2 C\). Comparing the change in \(V\) with what a risk-free investment of the same value would earn results in

\[
dV - rV dt = \left( \partial_1 C + \frac{1}{2}\sigma^2 S^2 \partial_{2,2} C + \rho \sigma q S \partial_{2,3} C + \frac{1}{2}q^2 \partial_{3,3} C - rS \partial_2 C - rC \right) dt + \partial_3 C d\sigma = \Psi(S, \sigma, t) \partial_3 C dt + (p dt + q dW_2(t)) \partial_3 C \quad (6.41)
\]

Defining a function \(\lambda\) by

\[
\lambda(S, \sigma, t) = \frac{\Psi(S, \sigma, t) + p(S, \sigma, t)}{q(S, \sigma, t)}
\]

we have

\[
dV - rV dt = (\lambda(S, \sigma, t) dt + q(S, \sigma, t) dW_2(t)) \partial_3 C(t, S, \sigma)
\]

Thus for every unit of volatility risk, represented by the diffusion term $dW_2(t)$, there are \(\lambda(S, \sigma, t)\) units of expected return above the risk-free rate. It is in this that \(\lambda(S, \sigma, t)\) can be interpreted as the market price of volatility risk, if the model dynamics (6.34)-(6.35) were specified under the objective (real-world) probability measure.

Within this general framework, due to its tractability, the model of Heston (1993) has found widespread application. As the model is typically calibrated to option prices observed in the market and used primarily to price more exotic instruments relative to the market, it is usually set up directly under the risk neutral measure, rather than under the objective measure. In this case, the dynamics of the underlying asset $S(t)$ are given by

\[
dS(t) = r(t)S(t)dt + \sqrt{V(t)}S(t)dW_1(t) \quad (6.42)
\]

where \(r(t)\) is the (deterministic) continuously compounded short rate of interest and \(V(t)\) follows a Cox, Ingersoll and Ross (1985)-type “square root” process

\[
dv(t) = k(\theta - v(t))dt + \eta\sqrt{v(t)}dW_2(t) \quad (6.43)
\]

\(k\) is the speed of mean reversion of \(v(t)\) to its long-run mean \(\theta\), and \(\eta\) is the “volatility of volatility” parameter.

In the original work of Heston (1993), a semi-analytical pricing formula for standard European options is derived using a Fourier transform technique. However, the characteristic function derived by Heston can be difficult to integrate numerically due to discontinuities. Also using Fourier transforms, Gatheral (2006) derives an equivalent semi-analytical pricing formula in which the characteristic function to be integrated numerically seems to be continuous over the full range of integration, though a rigorous mathematical proof — that it is indeed always continuous — remains outstanding.

Let us focus on the solution presented by Gatheral (2006). Define $x$ as the logarithmic forward moneyness of the option, i.e. at time $t$ with option maturity $T$ and strike $K$, we have

\[
x := \ln \left( \frac{F_{K,T}}{K} \right)
\]
\[
F_{t,T} = \frac{S(t)}{B(t,T)}
\]

where $B(t,T)$ is the time $t$ price of a zero bond maturing in T. The Heston model satisfies the requisite technical conditions for the existence of a spot risk neutral measure (associated with taking the continuously compounded savings account as the numeraire) as well as the equivalent martingale measure associated with taking the underlying $S(t)$ as the numeraire, and thus forward price of a European call option can be represented as

\[
\hat{C}(x, v, \tau) = K(e^x P_1(x, v, \tau) - P_0(x, v, \tau)) \quad \tau := T - t \quad (6.44)
\]

where $P_0$ is the probability of exercise under the spot risk neutral measure and $P_1$ is the probability of exercise under the equivalent martingale measure



与计价数目 $S(t)$ 相关。将风险中性动态（市场风险价格 \(\lambda(S, \sigma, t) = 0\)）(6.42)-(6.43) 代入 PDE (6.39)，变换变量 \(\tau := T - t$，并用期权的远期价格 \(\hat{C}\) 表示得到的 PDE，我们得到

$$
-\frac{\partial \hat{C}}{\partial \tau} + \frac{1}{2}v\partial_1\hat{C} + \frac{1}{2}\eta^2v\partial_{2,2}\hat{C} + \rho\eta v\partial_{1,2}\hat{C} + k(\theta - v)\partial_2\hat{C} = 0 \tag{6.45}
$$

将由 (6.44) 给出的 \(\hat{C}\) 代入 (6.45)，得到 \(P_0\) 和 \(P_1\) 的偏微分方程，即对于 \(j = 0, 1\)

$$
-\frac{\partial P_j}{\partial \tau} + \frac{1}{2}v\partial_{1,1}P_j - \left(\frac{1}{2} - j\right)v\partial_1P_j + \frac{1}{2}\eta^2v\partial_{2,2}P_j + \rho\eta v\partial_{1,2}P_j + (k\theta - b_jv)\partial_2P_j = 0 \tag{6.46}
$$

与 \(b_j = k - j\rho\eta\)，受末端条件约束

$$
\lim_{\tau \to 0} P_j(x, v, \tau) = \begin{cases} 1 & \text{如果 } x > 0 \\ 0 & \text{如果 } x \le 0 \end{cases} =: \xi(x)
$$

Gatheral (2006) 通过 \(P_j\) 的傅里叶变换求解 \(P_j\) 的 PDE，定义为

$$
\tilde{P}(u, v, \tau) = \int_{-\infty}^{\infty} e^{-iux} P(x, v, \tau) dx
$$

可得

$$
\tilde{P}(u, v, 0) = \int_{-\infty}^{\infty} e^{-iux} \xi(x) dx = \frac{1}{iu}
$$

代入逆变换

$$
P(x, v, \tau) = \int_{-\infty}^{\infty} \frac{1}{2\pi} e^{iux} \tilde{P}(u, v, \tau) du \tag{6.47}
$$

代入 (6.46) 得到

$$
-\frac{\partial \tilde{P}_j}{\partial \tau} - \frac{1}{2} v u^2 \tilde{P}_j - \left(\frac{1}{2} - j\right)iuv\tilde{P}_j + \frac{1}{2}\eta^2 v \partial_{2,2} \tilde{P}_j + \rho\eta iuv \partial_2 \tilde{P}_j + (k\theta - b_jv)\partial_2 \tilde{P}_j = 0 \tag{6.48}
$$

Gatheral (2006) 定义变量

$$
\alpha = -\frac{u^2}{2} - \frac{iu}{2} + iju
$$

$$
\beta = k - \rho\eta j - \rho\eta iu
$$

$$
\gamma = \frac{\eta^2}{2}
$$

因此 (6.48) 可写为

$$
v(\alpha \tilde{P}_j - \beta \partial_2 \tilde{P}_j + \gamma \partial_{2,2} \tilde{P}_j) + a \partial_2 \tilde{P}_j - \frac{\partial \tilde{P}_j}{\partial \tau} = 0 \quad (6.49)
$$

假设解的形式为

$$
\tilde{P}_j(u, v, \tau) = \exp\{C(u, \tau)\theta + D(u, \tau)v\} \tilde{P}_j(u, v, 0) = \frac{1}{iu} \exp\{C(u, \tau)\theta + D(u, \tau)v\}
$$

相关偏导数为

$$
\frac{\partial \tilde{P}_j}{\partial \tau} = (\theta \partial_2 C + v \partial_2 D) \tilde{P}_j
$$

$$
\partial_2 \tilde{P}_j = D \tilde{P}_j
$$

$$
\partial_{2,2} \tilde{P}_j = D^2 \tilde{P}_j
$$

因此，$\tilde{P}_j$ 的偏微分方程 (6.49) 当且仅当满足

$$
\frac{\partial C}{\partial \tau} = kD
$$

$$
\frac{\partial D}{\partial \tau} = \alpha - \beta D + \gamma D^2 = \gamma(D - r_+)(D - r_-)
$$

其中 Gatheral (2006) 定义

$$
r_{\pm} = \frac{\beta \pm \sqrt{\beta^2 - 4\alpha \gamma}}{2\gamma} =: \frac{\beta \pm d}{\eta^2}
$$

并指出，对 C 和 D 的微分方程进行积分，并结合末端条件 C(u, 0) = 0 和 D(u, 0) = 0，可得

$$
D(u, \tau) = r_- \frac{1 - e^{-d\tau}}{1 - g e^{-d\tau}}
$$

$$
C(u, \tau) = k(r_- \tau - \frac{2}{\eta^2} \ln(\frac{1 - g e^{-d\tau}}{1 - g}))
$$

与

$$
g := \frac{r_-}{r_+}
$$

然后可以将其代入逆变换方程 (6.47)，得到 $P_j$ 作为实值函数积分的表达式——即更稳定的 Gatheral (2006) 版本

$$
P_j(x, v, \tau) = \frac{1}{2} + \frac{1}{\pi} \int_0^{\infty} \Re \left[ \frac{\exp(C_j(u, \tau)\theta + D_j(u, \tau)v + iux)}{iu} \right] du
$$

# 蒙特卡洛模拟

## 7.1 背景

在前几章（例如第 3 章和第 4 章）中，我们已经看到期权价格可以表示为在某种“风险中性”概率度量下的预期贴现收益。蒙特卡洛模拟提供了一种数值计算此类期望值的方法，即随机变量的期望可以通过其分布样本的均值来近似。¹ 此外，蒙特卡洛模拟还可用于生成场景以评估特定交易头寸的风险。

脱离纯概率解释，蒙特卡洛模拟也可以被视为一种数值积分方法。假设我们希望计算

$$
I = \int_a^b f(x)dx \tag{7.1}
$$

给定一种在区间 $[a, b]$ 上生成均匀分布随机变量 \(u_i\) 的方法，该积分可近似为

$$
\hat{I}_N = (b - a) \frac{1}{N} \sum_{i=1}^N f(u_i) \tag{7.2}
$$

基于以下事实

$$
E[f(u)] = \frac{1}{b - a} \int_a^b f(x)dx \tag{7.3}
$$

对于在 $[a, b]$ 上均匀分布的随机变量 \(U\)。

蒙特卡洛估计量 (7.2) 对于 \(I\) 存在随机误差。这种误差可以用 *中央极限定理* 以概率方式量化，该定理指出，\(N\) 个独立同分布、具有有限均值 \(\mu\) 和有限方差 \(\sigma^2\) 的随机变量之和，当 \(N\) 很大时，近似服从均值为 \(N\mu\)、方差为 \(N\sigma^2\) 的正态分布。² 因此，\(\hat{I}_N\) 将近似服从均值为 \((b - a)E[f(U)] = I\) 的正态分布。蒙特卡洛估计量的方差通常无法以封闭形式

¹ 这源于大数定律，参见例如 Ash and Doléans-Dade (2000)，第 4.11.4 节和 6.2.5 节，或任何其他优秀的概率论教材。
² 参见例如 Ash and Doléans-Dade (2000)，第 7 章。中央极限定理也适用于大量独立随机向量的和——这样的和将近似服从多元正态分布。

形式，但可以通过蒙特卡洛样本估计

$$
\hat{\sigma}_N^2 = \frac{(b-a)^2}{N(N-1)} \sum_{i=1}^N (f(u_i) - \hat{I}_N)^2 \tag{7.4}
$$

对于给定的置信水平 $1 - \alpha$（例如 $1 - \alpha = 95\%$），可以围绕蒙特卡洛估计量 $\hat{I}_N$ 构造 $I$ 的置信区间

$$
[\hat{I}_N - \mathcal{N}^{-1}(1-\alpha)\hat{\sigma}_N, \hat{I}_N + \mathcal{N}^{-1}(1-\alpha)\hat{\sigma}_N] \tag{7.5}
$$

其中 $\mathcal{N}^{-1}(1-\alpha)$ 是标准正态分布的 $(1-\alpha)$ 分位数，即真实值 $I$ 以概率 $1-\alpha$ 落在 (7.5) 内。$\hat{\sigma}_N$ 也称为蒙特卡洛估计量的 *标准误*。这应始终与蒙特卡洛估计量一起引用，因为没有误差界限的蒙特卡洛估计量不太有信息量。

如果，如我们所假设的，$f(U)$ 具有有限方差 $\sigma^2$，

$$
\frac{(b-a)^2}{N-1} \sum_{i=1}^N (f(u_i) - \hat{I}_N)^2 \tag{7.6}
$$

将收敛到 $(b-a)^2\sigma^2$，因此随着 $N$ 增加，$\hat{\sigma}_N$ 将以 $\mathcal{O}(N^{-\frac{1}{2}})$ 的速率收敛到零。置信区间 (7.5) 的宽度将以相同的速率收敛到零，正是在这个意义上，可以说蒙特卡洛估计量以 $\mathcal{O}(N^{-\frac{1}{2}})$ 的速率收敛到真实值。这些结果推广到多维情况。通常将 $[a, b]$ 归一化到 $[0, 1]$ 很方便，因此在多维情况下，我们在单位超立方体上进行积分，(7.1) 变为

$$
I = \int_{[0,1]^d} f(x) dx, \quad f : [0,1]^d \to \mathbf{R} \tag{7.7}
$$

蒙特卡洛估计量 (7.2) 变为

$$
\hat{I}_N = \frac{1}{N} \sum_{i=1}^N f(u_i) \tag{7.8}
$$

其中 $u_i$ 是 $d$ 维向量，即每个 $u_i$ 的 $d$ 个分量是在单位区间上均匀分布的独立随机变量。$^4$ 确定性一维数值积分方案通常以 $\mathcal{O}(N^{-2})$ 收敛，因此对于一维积分的计算，它们明显优于蒙特卡洛模拟。然而，蒙特卡洛

- 1. 初始化变量 RunningSum = 0 RunningSumSquared = 0 i = 0
- 2. 生成与计算收益相关的每个日期 $T_k$ 上随机过程 X 的值。
- 3. 基于步骤 2 生成的值，计算收益。
- 4. 将收益加到 RunningSum，将收益的平方加到 RunningSumSquared。
- 5. 递增计数器 i。
- 6. 如果 i 小于最大迭代次数，转到步骤 2。
- 7. 通过用 RunningSum 除以迭代总数来计算模拟均值。
- 8. 通过用 RunningSumSquared 除以迭代总数并减去均值的平方来计算模拟方差。

### 算法 7.1：蒙特卡洛模拟的通用算法

模拟不受这些方案所困扰的“维度灾难”影响。d 维中的经典数值积分以 $\mathcal{O}(N^{-d/2})$ 收敛，而蒙特卡洛估计量以 $\mathcal{O}(N^{-1/2})$ 收敛，与维度无关。事实上，对于在第 4 章中某些异国期权的显式评估中遇到的高维多元正态积分，蒙特卡洛模拟可以说是最有效的方法。这一事实，加上其实现相对简单，使得蒙特卡洛模拟成为定价许多衍生金融工具的首选方法。

## 7.2 通用蒙特卡洛算法

在大多数定量金融应用中，人们关注的是遵循随机过程（例如 X(t)）的资产价格。当可以直接从 X(t) 在 X(s) 条件下的条件分布（t > s）中采样时，此类随机动态的蒙特卡洛模拟相对简单。当资产 X_i(t) 遵循 Black/Scholes 类型动态 (4.50) 时，从时间 s 到时间 t 的对数增量（或收益率）服从正态分布，其

$$
E \left[ \ln \frac{X_i(t)}{X_i(s)} \bigg| \mathcal{F}_s \right] = \ln \frac{X_i(s)}{B(s,t)} - (t-s)d_{X_i} - \frac{1}{2} \int_s^t \sigma_{X_i}^2(u)du \tag{7.9}
$$

$$
\text{Var} \left[ \ln \frac{X_i(t)}{X_i(s)} \bigg| \mathcal{F}_s \right] = \int_s^t \sigma_{X_i}^2(u)du \tag{7.10}





```
template <class T>
class MCGatherer {
private:
    T sum;
    T sum2;
    size_t c;
public:
    inline MCGatherer() : sum(0.0),sum2(0.0),c(0) {};
    /// Constructor for types T which require a size argument
    /// on construction.
    inline MCGatherer(size_t array_size)
    : sum(array_size),sum2(array_size) { reset(); };
    inline void reset() { sum = 0.0; sum2 = 0.0; c = 0; };
    inline void operator+=(T add)
    { sum += add; sum2 += add*add; c++; };
    inline void operator=(T f) { sum *= f; sum2 *= f*f; };
    inline T mean() const { return T(sum/double(c)) };
    inline T stdev() const
    { return T(sqrt((sum2/double(c)
    -mean()*mean()))/double(c-1)) };
    inline double max_stdev() const { // Must be specialised!
    inline size_t number_of_simulations() const { return c; };
};
```

## 清单 7.1: 用于“收集”蒙特卡洛模拟结果的类

并令 \(\xi_t\) 表示从标准正态分布中抽取的随机样本，则可通过以下方式模拟 \(X_t(t)\)：

\(\begin{aligned} X_t(t) = \frac{X_t(s)}{B(s,t)} \cdot \exp \left\{ (t-s)d_{X_t} - \frac{1}{2} \int_s^t \sigma_{X_t}^2(u)du + \xi_t \sqrt{\int_s^t \sigma_{X_t}^2(u)du} \right\} \end{aligned}\) (7.11)

请注意，在单资产情况下，\(X_t(t)\) 可以用一维随机变量 \(\xi_t\) 表示，无论 (4.50) 中驱动布朗运动的维度如何。在同时模拟多种资产时，通常需要先计算收益率联合多元正态分布的方差/协方差矩阵，然后从该分布中抽样。即使驱动布朗运动是一维的，这也是必要的：在 (4.33) 中，即使 \(\sigma_X(\cdot)\) 和 \(\sigma_Y(\cdot)\) 是标量值函数，在任何时间区间 \([t, T]\) 上产生的相关性通常也不为一，除非 \(\sigma_X(\cdot)\) 和 \(\sigma_Y(\cdot)\) 在 \([t, T]\) 上是常数。同样，收益率联合分布的方差/协方差矩阵通常将具有满秩（而非秩 \(d\)）。

对于大多数应用，只需假设矢量值

```
/* Template for generic Monte Carlo simulation.

The template parameter class random_number_generator_type
must implement a member function random(), which returns a
realisation of the random variable of the type given by
the template parameter class argtype.
*/
template <class argtype,class rettype,
         class random_number_generator_type>
class MCGeneric {
private:
  NormalDistribution
    N;
  /// Functor mapping random variable to Monte Carlo payoff.
  boost::function<rettype (argtype)>
    f;
  random_number_generator_type
    random_number_generator;
public:
  inline MCGeneric(boost::function<rettype (argtype)> func,
                   random_number_generator_type& rng)
    : f(func),random_number_generator(rng) {}
  void simulate(MCGatherer<rettype>& mcgatherer,
                unsigned long number_of_simulations);
  double simulate(MCGatherer<rettype>& mcgatherer,
                  unsigned long initial_number_of_simulations,
                  double required_accuracy,
                  double confidence_level = 0.95);
};
```

## 清单 7.2: 通用蒙特卡洛模拟的模板类声明

波动率函数 \(\sigma_{X_i}(\cdot)\) 分段常数。在此情况下，可以分量模拟驱动布朗运动，即对于每种资产 \(X_i\)，我们有

\(X_i(t) = \frac{X_i(s)}{B(s,t)} \cdot \exp \left\{ (t-s)dX_i - \frac{1}{2}\sigma_{X_i}^2(s)(t-s) + \sum_{j=1}^d \xi^{(j)}\sigma_{X_i}^{(j)}(s)\sqrt{t-s} \right\} \tag{7.12}\)

只要对于 \(u \in [s,t]\) 有 \(\sigma_{X_i}(u) \equiv \sigma_{X_i}(s)\)。\(\xi^{(j)}\) 表示由独立标准正态随机变量组成的 \(d\) 维向量 \(\xi\) 的第 \(j\) 个分量。

算法 7.1 给出了获得蒙特卡洛估计的一般过程。我们在类模板 MCGatherer（清单 7.1）和 MCGeneric（清单 7.2 和 7.3）中实现了该算法。

MCGatherer 对象用于收集蒙特卡洛模拟结果，即算法的步骤 4 和 5 由重载的 operator+=() 实现，而成员函数 mean() 和 stddev() 返回

```
template <class argtype,class rettype,
    class random_number_generator_type>
void MCGeneric<argtype,rettype,random_number_generator_type>::
    simulate(MCGatherer<rettype>& mcgatherer,
             unsigned long number_of_simulations)
{
    unsigned long i;
    for (i=0;i<number_of_simulations;i++)
        mcgatherer += f(random_number_generator.random());
}
```

## 清单 7.3: 通用蒙特卡洛模拟循环

蒙特卡洛估计及其估计标准差。5 MCGatherer 的模板参数决定了表示收益的变量的类型。对于单个收益，这通常是 double，但模板实现足够通用，例如也可以是 Array<double>,1，表示在同一次蒙特卡洛模拟中评估的多个收益。

通用蒙特卡洛算法本身由模板 MCGeneric 在其成员函数中实现

```
void simulate(MCGatherer<rettype>& mcgatherer,
unsigned long number_of_simulations); (7.13)
```

MCGeneric 有三个模板参数。第一个是类 argtype，即评估收益所需的随机变量类型——通常，在一元情况下这是 double，在多元情况下是 Array<double>,1。第二个是类 rettype，即表示收益的变量的类型。第三个是类 random_number_generator_type，它必须是一个具有成员函数的类

```
argtype random() (7.14)
```

它返回所需类型的随机变量的一个样本——在一元正态分布情况下，可以使用

```
ranlib::Normal<double> (7.15)
```

来自 Blitz++ 库。

每个 MCGeneric 对象在构造时都用所需类型的随机数生成器的引用以及函数 f 进行初始化，该函数将模拟中每次抽样的随机变量映射到（折现后的）收益，其中 f 由 Boost 库的函子表示

```
boost::function<double (argtype)> f; (7.16)
```

在清单 7.3 的主模拟例程中，算法 7.1 现在非常紧凑：

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_225_0.png)

## 图 7.1 通用蒙特卡洛算法中对象的交互

- 步骤 1 中的初始化由 MCGatherer 对象的构造函数完成。
- 函数调用 random_number_generator.random() 生成步骤 2 中的随机变量，
- 然后将函子 f 应用于该随机变量以计算步骤 3 中的收益。请注意，f 封装了从随机变量到折现收益的完整映射，因此蒙特卡洛算法的通用实现抽象化了随机模型（将基本随机变量映射到基础资产的动态）以及任何特定金融工具（将基础资产价格映射到折现收益）。
- 步骤 4 体现在 MCGatherer 对象的重载 operator+=() 中。
- 步骤 5 和 6 由 for 循环管理。
- 步骤 7 和 8 由 MCGatherer 的成员函数 mean() 和 stddev() 按需完成。

因此，步骤 2、3 和 4 由以下语句实现

```
mcgatherer += f(random_number_generator.random());
```

在 MCGeneric::simulate() 中，即通过随机数生成器、函子 f 和蒙特卡洛结果累加器 mcgatherer 之间的交互，如图 7.1 所示。

将模拟结果的收集封装在 MCGatherer 对象中，还使得在 MCGeneric 的成员函数中实现达到所需精度（而非固定模拟次数）的蒙特卡洛估计变得容易，

```
double simulate(MCGatherer<rettype>& mcgatherer,
unsigned long initial_number_of_simulations,
double required_accuracy,
double confidence_level);
```

如清单 7.4 所示。在执行一组初始模拟后，可通过以下方式计算达到的精度

\(\mathcal{N}^{-1}(1-\alpha)\hat{\sigma}_n\)

其中 \(1-\alpha\) 是所需的置信水平，\(\hat{\sigma}_n\) 是



```
template <class argtype,class rettype,
class random_number_generator_type>
double MCGenericer<argtype,rettype,random_number_generator_type>::
simulate(MCGatherer<rettype>& mcGatherer,
unsigned long initial_number_of_simulations,
double required_accuracy,
double confidence_level)
{
unsigned long n = initial_number_of_simulations;
simulate(mcGatherer,initial_number_of_simulations);
double d = N::inverse(confidence_level);
double current_accuracy = d * mcGatherer.max_stddev();
while (required_accuracy<current_accuracy) {
double q = current_accuracy/required_accuracy;
q *= q;
unsigned long additional_simulations = n * q - n;
if (!additional_simulations) break;
simulate(mcGatherer,additional_simulations);
n += additional_simulations;
current_accuracy = d * mcGatherer.max_stddev(); }
return current_accuracy;
}
```

### 清单 7.4: 生成达到所需精度的蒙特卡洛估计

蒙特卡洛估计器。随后将执行额外模拟，直到 (7.18) 降至所需水平。所需的额外模拟次数可以通过以下观察来预测：(7.18) 将大约与模拟次数的平方根成反比下降，因此我们将下一批模拟的大小设为

\(\left( \frac{\text{current accuracy}}{\text{required accuracy}} \right)^2 n - n\) (7.19)

作为使用 MCGenericer 和 MCGatherer 的一个简单示例，请考虑在 MCGenericTest.cpp 中实现的 Black/Scholes 模型，7 在该模型中，风险中性度量下时间 T 的股价由以下公式给出

\(S(T) = S(0) \exp \left\{ \left( r - \frac{1}{2}\sigma^2 \right) T + \sigma W(T) \right\}\) (7.20)

其中 W(T) 服从均值为 0、方差为 T 的正态分布。我们想要

6 为了适应在同一次蒙特卡洛模拟中评估多个收益（例如 rtype 为 Array<double,1>），σn 通过 MCGatherer::max_stddev() 访问。该模板成员函数的实现针对 rtype 的不同情况进行了特化：MCGatherer<double>::max_stddev() 直接返回 MCGatherer::stdev()，即按 (7.4) 定义的蒙特卡洛估计器的标准差，而 MCGatherer<Array<double,1> >::max_stddev() 返回该 MCGatherer 对象收集的多个蒙特卡洛估计器的均方根偏差。

7 可在本书的网站上找到。

| 路径数 | MC 值 | 95% 置信区间下界 | 95% 置信区间上界 | 标准误差差值 |
|---|---|---|---|---|
| 100 | 14.1060 | 9.8154 | 18.3966 | -1.4738 |
| 400 | 15.8688 | 13.5168 | 18.2209 | -1.4558 |
| 1600 | 16.6760 | 15.5070 | 17.8450 | -1.7933 |
| 6400 | 17.9812 | 17.3623 | 18.6002 | 0.0817 |
| 25600 | 18.0816 | 17.7796 | 18.3835 | 0.7139 |
| 102400 | 18.0850 | 17.9346 | 18.2354 | 1.4710 |
| 409600 | 17.9905 | 17.9156 | 18.0653 | 0.8784 |
| 1638400 | 17.9628 | 17.9255 | 18.0002 | 0.5435 |

表 7.1 欧洲式看涨期权价格的蒙特卡洛估计器收敛于封闭形式解。封闭形式价格为 17.9505。

使用蒙特卡洛模拟通过预期折现值来计算欧洲式看涨期权的价格

```
E[e^{-rT} \max(0, S(T) - K)] \tag{7.21}
```

我们可以将期望内部的折现收益写成标准正态随机变量 \(\xi\) 的函数 f：

```
f(\xi) = e^{-rT} \max\left(0, S(0) \exp\left\{\left(r - \frac{1}{2}\sigma^2\right)T + \sigma\sqrt{T}\xi\right\} - K\right) \tag{7.22}
```

该函数可以绑定到 boost::function<double (double)> 函数，并传递给 MCGeneric<double,ranlib::NormalUnit<double>> 对象，然后用该对象运行蒙特卡洛模拟。

表 7.1 给出了 MCGenericTest.cpp 对 100 到 1638400 次模拟的输出。8 可以清楚地看到蒙特卡洛估计收敛于封闭形式的 Black/Scholes 价格。根据 (7.5)，围绕蒙特卡洛估计的 95% 置信区间与模拟次数的平方根成正比收窄。最后一列给出了蒙特卡洛估计与封闭形式值之间的差异，以标准差数 \(\hat{\sigma}_n\) 表示，即

```
\frac{\text{MC value} - \text{closed form value}}{\hat{\sigma}_n} \tag{7.23}
```

在将蒙特卡洛模拟器与封闭形式解进行正确性测试时，这很有用。 (7.23) 的绝对值大于 2 的概率约为 5%。因此，绝对值大于 2 是“可疑的”，并表明模拟可能存在偏差。如果随后增加模拟次数，该值要么会回落到

8 初始股价为 100，波动率 30%，连续复利利率 5%。该价格适用于行权价为 100、1.5 年后到期的欧洲式看涨期权。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_228_0.png)

图 7.2 将随机数映射到资产价格，再映射到折现收益的两阶段映射

2 以下（如表 7.1 所示），要么会继续增加，达到越来越大且越来越不可能的值。后者有效地证明了模拟器中存在偏差。只要可能，蒙特卡洛模拟器的实现应先在具有已知封闭形式期望的收益上进行测试，然后再使用该模拟器计算没有封闭形式的期望。

## 7.3 模拟遵循几何布朗运动的资产价格过程

在许多情况下，人们希望评估的收益可能取决于多个资产在多个时间点的价值。因此，将算法 7.1 中的步骤 2 和 3 视为两阶段映射很方便，如图 7.2 所示：首先，基于随机模型，使用一组随机数生成所需时间点的所需资产价格；其次，将由此获得的资产价格映射到折现收益。

我们将这两个步骤封装在模板类 MCMapping 中，其公共接口在清单 7.5 中给出。随机数到资产价格的映射又委托给模板参数类 price_process，然后资产价格由从抽象基类 MCPayoff 派生的类映射到收益。

MCMapping 的逻辑最好通过示例来演示。考虑定理 4.7 中将一种资产交换为另一种资产的期权。有两个基础资产，其动态由 (4.50) 给出，即由两个由同一个（通常是多维的）维纳过程驱动的几何布朗运动。我们可以使用第 4 章介绍的 BlackScholesAsset 类来表示每个资产。假设驱动维纳过程的维数为

```
template <class price_process,class random_variable>
class MCMapping {
public:
	// Constructor.
	MCMapping(MCPayoff& xpayoff,
		price_process& xprocess,
		const TermStructure& xts,
		int xnumeraire_index = -1);
	/// Choose the numeraire asset for the equivalent martingale
	/// measure under which the simulation is carried out.
	bool set_numeraire_index(int xnumeraire_index);
	/// The function mapping a realisation of the (often
	/// multidimensional) random variable x to the discounted
	/// payoff.
	double mapping(random_variable x);
	/// The function mapping a realisation of the (often
	/// multidimensional) random variable x to multiple discounted
	/// payoffs.
	Array<double,1> mappingArray(random_variable x);
};
```

### 清单 7.5: 模板类 MCMapping 的公共接口

两$^9$，并为简单起见使用 ConstVol 类将波动率设为常数。$^{10}$ 因此，我们可以通过以下方式初始化两个资产：

```
Array<double,1> sgm1(2);
sgm1 = 0.3, 0.0;
ConstVol vol1(sgm1);
BlackScholesAsset asset1(vol1,100.0);
Array<double,1> sgm2(2);
sgm2 = 0.2, 0.1;
ConstVol vol2(sgm2);
BlackScholesAsset asset2(vol2,100.0);
```

为了表示具有 Black/Scholes 类型动态的资产的联合随机过程，并将表示几何布朗运动增量的随机变量映射到资产价格路径的实现，我们使用 GeometricBrownianMotion 类。该类有一个构造函数，其参数是一组基础资产，由 std::vector<const BlackScholesAsset*>& 表示；因此我们需要以下语句序列：$^{11}$

9 这绝非必要的假设。然而，维数为一会导致不必要的资产动态相关性较差，而当只有两个资产时，维数大于二是不必要的。 10 在实践中，我们只有两个资产。在存在波动率期限结构的情况下，可以改用 PiecewiseConstVol。 11 GeometricBrownianMotion 的实现将在下文讨论。





```cpp
class MCPayoff {
public:
    Array<double,1> timeline;    // Timeline collecting all event dates.
    Array<int,2>    index;       // A x M matrix of indices, where each
    // column contains the indices of an
    // (asset,time) combination affecting the payoff.
    inline MCPayoff(const Array<double,1>& xtimeline,
                    const Array<int,2>& xindex)
    : timeline(xtimeline), index(index) {}
    inline MCPayoff(const Array<int,1>& xtimeline, int number_of_indices)
    : timeline(xtimeline), index(2,number_of_indices) {}
    inline MCPayoff(int number_of_event_dates,int number_of_indices)
    : timeline(number_of_event_dates+1),index(2,number_of_indices) {};
    // Calculate discounted payoff.
    virtual double operator() (const Array<double,1>& underlying_values,
                               const Array<double,1>& numeraire_values) = 0;
    // Allow for multidimensional payoff (i.e. portfolio) with meaningful
    // default (one-dimensional) behaviour.
    virtual Array<double,1>
    payoffarray(const Array<double,1>& underlying_values,
                const Array<double,1>& numeraire_values);
};
```

## 清单 7.6: 类 MCPayoff 的公共接口

```cpp
std::vector<const BlackScholesAsset*> underlying;
underlying.push_back(&asset1);
underlying.push_back(&asset2);
GeometricBrownianMotion gbm(underlying);
```

为了将表示布朗运动增量的随机变量映射到蒙特卡洛收益，我们随后构造一个 MCMapping 的实例。除了表示价格过程的对象（例如 Geometric-BrownianMotion）之外，MCMapping 的构造函数还需要一个从 MCPayoff 派生的类实例的引用（清单 7.6）。MCPayoff 具有一个成员 operator () ()，它基于给定“事件日期”下的一组基础资产和计价资产的值来计算折现收益。在下面的障碍期权示例中，将详细讨论从 MCPayoff 派生的类的实现——在当前上下文中，只需注意第 4 章中介绍的 MBinaryPayoff 类以 MCPayoff 为父类。因此，类型 (4.51) 的收益可以以允许在同一收益对象上进行蒙特卡洛和封闭式 Black/Scholes 定价的方式指定，这在将 Black/Scholes 模型用作控制变量时很有帮助（见下文第 7.6.2 节）。获得用于交换一种资产与另一种资产的期权的 MCPayoff 的最简单方法是首先构造一个 exotics::Margrabe 的实例，它通过成员函数 get_payoff() 返回相应的 MCPayoff，例如：

```cpp
double maturity = 2.5;
double strike = 1.1;
FlatTermStructure ts(0.06,0.0,maturity);
exotics::Margrabe margrabe(asset1,asset2,
0.0,maturity,1.0,strike,ts);
boost::shared_ptr<MCPayoff> margrabe_payoff =
margrabe.get_payoff();
```

这使我们能够通过以下方式构造 MCMapping 的实例：

```cpp
MCMapping<GeometricBrownianMotion,Array<double,2>>
mc_mapping(*margrabe_payoff,gbm,ts,numeraires_index);
```

其中可选参数 numeraire_index 给出了在 GeometricBrownianMotion 对象的资产集中，将作为计价资产的资产的索引。默认值为计价资产索引 -1，即将无风险资产作为计价资产（即确定折现）——关于在不同计价资产选择下的蒙特卡洛模拟讨论，见第 8 章。12

在此例中，MCMapping 的第二个模板参数是 Array<double,2>：为了生成资产的模拟路径，需要 (驱动布朗运动的维度)×(时间步数) 个独立正态随机变量。MCMapping 随后提供将随机变量映射到蒙特卡洛收益的函数，例如：

```cpp
boost::function<double(Array<double,2>)>
func = boost::bind(&MCMapping<GeometricBrownianMotion,
Array<double,2> >::mapping,
&mc_mapping,1);
```

为了封装所需的正态随机变量数组，我们创建模板类 RandomArray，例如，如果驱动布朗运动的维度为 2 且有 N 个时间步，

```cpp
ranlib::NormalUnit<double> normalRNG;
RandomArray<ranlib::NormalUnit<double>,double>
random_container(normalRNG,2,N);
```

即 random_container.random() 将返回一个 2×N 的独立标准正态随机变量数组。然后我们可以通过以下方式构造 MCGeneric 对象：

```cpp
MCGeneric<Array<double,2>,
double,
RandomArray<ranlib::NormalUnit<double>,double>>
> mc(func,random_container);
```

它用于以与第 7.2 节中单资产、单时间范围情况完全相同的方式生成期权价格的蒙特卡洛估计。因此，核心蒙特卡洛算法不仅在概念上

12 值得注意的是，可以通过选择波动率等于风险市场价格的资产作为计价资产，以一种与在风险中性度量下的模拟和定价一致的方式，在“现实世界”或“物理”度量下进行蒙特卡洛模拟。关于与物理度量相关的计价资产的讨论，见 Bajeux-Besnainou 和 Portait (1997)。

```cpp
class down_and_out_call : public MCPayoff {
public:
	double strike,barrier;
	down_and_out_call(const Array<double,1>& T,
		int underlying_index,
		double strike,double xbarrier);
	// Calculate discounted payoff.
	virtual double
	operator()(const Array<double,1>& underlying_values,
		const Array<double,1>& numeraire_values);
};

down_and_out_call::
down_and_out_call(const Array<double,1>& T,
	int underlying_index,
	double xtrike,double xbarrier)
	: MCPayoff(T,T.extent(firstDim)-1),
	strike(xtrike),barrier(xbarrier)
{
	firstIndex idx;
	secondIndex jdx;
	index = idx * (jdx+1);
}

double down_and_out_call::
operator()(const Array<double,1>& underlying_values,
	const Array<double,1>& numeraire_values)
{
	int i;
	bool indicator = true;
	double result = 0.0;
	for (i=0;i<underlying_values.extent(firstDim);i++)
		if (underlying_values(i)<barrier) indicator = false;
	if (indicator) result = numeraire_values(0)/
	numeraire_values.extent(firstDim)-1 *
	std::max(0.0,underlying_values(
		underlying_values.extent(firstDim)-1)-strike);
	return result;
}
```

## 清单 7.7: 敲出看涨期权的 MCPayoff

只在概念上，而且也在实现上。13 所有改变的只是输入模拟的随机变量（前一示例中的 RandomArray 与直接的 ranlib::NormalUnit<double>）以及将随机变量映射到折现收益的函子。

13 本示例的代码在网站上的文件 MCMargrabe.cpp 中给出。

同样，我们可以通过将适当的从 MCPayoff 派生的类输入 MCMapping 来定价下行敲出障碍期权。14 同样，可以通过首先构造 exotics::DiscreteBarrier::DiscreteBarrierOut 的实例来获得所需的 MCPayoff

```cpp
down_and_out_call(asset1,maturity,strike,
 barrier, ts,-1,-1);
```

然后调用成员函数 get_payoff()。与之前一样，MCPayoff 随后允许我们构造一个 MCMapping，它提供要输入 MCGeneric 的函子。

但是，为了教学目的，让我们从头开始创建一个从 MCPayoff 派生的类，如清单 7.7 所示。设 N 为在当前（时间 0）和到期之间监视障碍的（不一定等距）时间步数。为简单起见，在本示例中我们选择等距时间步。我们通过以下方式创建此类 down_and_out_call 收益的实例：

```cpp
Array<double, 1> T(N+1);
firstIndex idx;
double dt = maturity/N;
T = idx*dt;
down_and_out_call DDownpayoff(T,0,strike,barrier);
```

down_and_out_call 收益的构造函数将“事件日期”的时间线 T 作为其第一个参数，这是一个从 0（当前）开始并以期权到期结束的递增时间点的 Array<double, 1>。障碍在每个事件日期进行监视，收益在到期时发生。第二个参数是基础资产的索引（以允许 MCMapping 中表示多个基础资产的 price_process），接着是期权行权价和下行敲出障碍。构造函数初始化数据成员 strike 和 barrier，并将时间线传递给父类 MCPayoff 的构造函数。它还初始化 MCPayoff 的数据成员 index，该成员表示需要模拟的（资产，时间）索引组合，即在此情况下，每个时间 T_i（0 < i <= N）的资产 0，因此

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_233_0.png)

成员 operator () 被定义为从每个日期的模拟基础资产和计价资产值计算折现收益，MCMapping 从 price_process 请求这些值并将其传递给从 MCPayoff 派生的此类 down_and_out_call 的实例。

down_and_out_call 类的实例 DDownpayoff 传递给 MCMapping 的构造函数，它创建用于 MCGeneric 的函子，蒙特卡洛模拟按之前的方式进行。

当希望为包含多个 MCPayoffs 的工具生成价格的蒙特卡洛估计，或对投资组合（无论是整体

14 本示例的代码在网站上的文件 MCDownandout.cpp 中给出。





```
class GeometricBrownianMotion {
public:
GeometricBrownianMotion(std::vector< const BlackScholesAsset*>&
xunderlying);
GeometricBrownianMotion();
//// Query the dimension of the process.
// int dimension() const;
//// Query the number of factors driving the process.
inline int const factors() const { return DW_extent(firstDim); };
//// Set process timeline.
bool set_timeline( const Array<double,1>& timeline);
//// Get process timeline.
inline Array<double,1>& get_timeline() const
{ return *timeline_; };
inline int number_of_steps() const
{ return T->extent(firstDim)-1; };
//// Generate a realisation of the process under the martingale
//// measure associated with deterministic bond prices.
void operator()(Array<double,2>& underlying_values,
const Array<double,2>& x,
const TermStructure& t);
//// Generate a realisation of the process under the martingale
//// measure associated with a given numeraire asset.
void operator()(Array<double,2>& underlying_values,
Array<double,1>& numeraires_values,
const Array<double,2>& x,
const TermStructure& t,
int numeraire_index);
};
```

清单 7.8: GeometricBrownianMotion 的公共接口。

或者在同一次蒙特卡洛模拟中对多个 MCPayoff 进行分量处理时，可以使用类 MCPayoffList。除了构造函数之外，除了父类 MCPayoff 声明的虚拟成员 `operator()()` 和函数 `payoffArray()`，MCPayoffList 还提供了成员函数

```
void push_back(boost::shared_ptr<MCPayoff> xpayoff,
double xcoeff = 1.0); (7.33)
```

用于向列表中添加一个 MCPayoff。它执行各种内务操作，以确保父类 MCPayoff 的数据成员 timeline 和 index 得到更新，从而使 MCMapping 从 price_process 请求所有必要的 (asset, time) 对，并将底层资产和 numeraire 值的正确 Arrays() 传递给列表中 MCPayoff 的成员 `operator()()` 和函数 `payoffArray()`。MCPayoffList 的成员 `operator()()` 和函数 `payoffArray()` 调用列表中每个 MCPayoff 的成员 `operator()()`，区别在于 `payoffArray()` 返回一个包含每个 MCPayoff 的 `operator()()` 结果的 `Array<double>`，

```
template <class price_process,class random_variable>
double MCMapping<price_process,random_variable>::
mapping(random_variable x)
{
    int i;
    /* Using the random draw x, generate the values of the price
       process at the dates in the required timeline,
       under the martingale measure associated with the chosen
       numeraire. */
    if (numeraire_index > 0)
        process(underlying_values,numeraire_values,
                x,ts,numeraire_index);
    else
        process(underlying_values,x,ts);
    // Map underlying values to the payoff.
    for (i=0;i<mapped_underlying_values.extent(firstDim);i++)
        mapped_underlying_values(i) =
            underlying_values(payoff.index(i,0),payoff.index(i,1));
    // Calculate the discounted payoff.
    return payoff(mapped_underlying_values,numeraire_values);
}
```

清单 7.9: MCMapping 的成员函数 `mapping()`。

而 MCPayoffList 的 `operator()()` 返回各个结果的总和。15 请注意，MCPayoff 通过继承和组合两种方式与 MCPayoffList 相关联，即 MCPayoffList 既是一个 MCPayoff，又包含多个 MCPayoff。

15 示例用法请参阅网站上的 McCallPut.cpp。

按照将每次蒙特卡洛模拟迭代视为将随机变量的一次抽取映射到贴现期权收益的观点，代表价格过程的对象的任务是将随机变量的抽取转换为底层资产价格路径的一个实现。对于几何布朗运动，基于精确（即对数正态）过渡密度生成价格路径非常直接，因此在任何离散化级别上模拟都没有偏差。这在类 GeometricBrownianMotion 中实现，其公共接口如清单 7.8 所示。

从 BlackScholesAssets 向量构造 GeometricBrownianMotion 实例后，可以使用成员函数 `set_timeline()` 设置需要观察底层资产实现值的日期时间线。当 GeometricBrownianMotion 与 MCMapping 连用时，MCMapping 会将 MCPayoff 中所需的观察日期时间线传递给 `GeometricBrownianMotion::set_timeline()`。

MCMapping 的成员函数 `mapping()`（参见清单 7.9）将随机变量的抽取映射到贴现收益；为了生成所需的底层资产价格路径，`mapping()` 调用价格过程类的重载 `operator()`，例如 `GeometricBrownianMotion`。取决于模拟是在确定性利率下的通常风险中性概率度量下进行，还是在将某个底层资产作为数目币相关的鞅度量下进行，`mapping()` 在通常度量下调用

```
void operator()(Array<double,2>& underlying_values,
 const Array<double,2>& x,
 const TermStructure& ts);
```

或（当某个底层资产作为数目币时）

```
void operator()(Array<double,2>& underlying_values,
 Array<double,1>& numeraire_values,
 const Array<double,2>& x,
 const TermStructure& ts,
 int numeraire_index);
```

其中 `numeraire_index` 指的是构造 `GeometricBrownianMotion` 所用的底层资产向量中数目币资产的索引。因此，可以通过用另一个价格过程类替换 `GeometricBrownianMotion`，将底层资产的几何布朗运动更改为替代随机动态，该类必须适当实现成员函数 `setTimeline()` 以及 `operator()` 的两个版本（7.34）和（7.35）。这在第 8 章中完成。

## 7.4 离散化随机微分方程

如果无法（或计算成本过高）直接从底层资产的分布中采样，则可以转而对描述资产动态的随机微分方程（SDE）进行离散化和模拟。

假设资产动态由一个向量值 Itô 过程给出

```
dX(t) = a(X(t), t)dt + b(X(t), t)dW(t)
```

即 X(t) 是资产价格的 N 维向量，W(t) 是 d 维标准布朗运动，a(., .) 是向量值函数（维度 N），b(., .) 是矩阵值函数（维度 N x d）。假设漂移函数 a 和波动率函数 b 满足 (7.36) 具有唯一强解的充分条件。16

离散化和模拟 (7.36) 最简单的方法是欧拉方案。考虑时间线 0 = t0 < t1 < ... < tM 的离散化。X 的随机动态可以近似为

```
X(t_{m+1}) = X(t_m) + a(X(t_m), t_m)(t_{m+1} - t_m)
+ b(X(t_m), t_m)\sqrt{t_{m+1} - t_m}\xi_m
```

其中每个 \xi_m 是一个由独立标准正态变量组成的 d 维向量。

离散化 (7.37) 只是近似的，通常会显示出离散化偏差。也就是说，基于通过 (7.37) 模拟的 \(X(t)\) 的蒙特卡洛估计量，随着模拟次数增加，将收敛于与所需期望 \(E[f(X(T))]\) 不同的值。这种偏差的大小取决于所选的时间线离散化。当 \(t_{m+1} - t_m\) 趋于零时，离散化动态 (7.37) 将收敛于真实动态 (7.36)。需要考虑两种收敛类型：强收敛和弱收敛。17

### 定义 7.1

- 令 \(X(T)\) 表示一个随机过程，\(\hat{X}_\delta(T_M)\)，\(T_M = T\)，表示其最大步长为 \(\delta = \max_m t_{m+1} - t_m\) 的离散近似

  则称 \(\hat{X}_\delta(T_M)\) 在时间 \(T\) 上强收敛于 \(X(T)\)，如果

  \(\lim_{\delta \to 0} E[||X(T) - \hat{X}_\delta(T_M)||] = 0\)

  此外，如果存在常数 \(C, \delta_0\)，使得对所有 \(\delta < \delta_0\) 都有

  \(E[||X(T) - \hat{X}_\delta(T_M)||] \le C \delta^\gamma \quad \forall \delta < \delta_0\)

  则称 \(\hat{X}_\delta\) 以阶 \(\gamma > 0\) 强收敛

- 令 \(\mathcal{C}\) 表示测试函数 \(g : \mathbb{R}^N \to \mathbb{R}\) 的一个类。如果

  \(\lim_{\delta \to 0} |E[g(X(T))] - E[g(\hat{X}_\delta(T_M))]| = 0 \quad \forall g \in \mathcal{C}\)

  则称 \(\hat{X}_\delta(T_M)\) 在时间 \(T\) 上弱收敛于 \(X(T)\)

  此外，如果存在常数 \(C, \delta_0\)，使得对所有 \(g \in \mathcal{C}\) 和 \(\delta < \delta_0\) 都有

  \(|E[g(X(T))] - E[g(\hat{X}_\delta(T_M))]| \le C \delta^\beta \quad \forall g \in \mathcal{C}, \delta < \delta_0\)

  则称 \(\hat{X}_\delta\) 以阶 \(\beta > 0\) 弱收敛

Kloeden 和 Platen (1992) 表明，欧拉方案通常（即在一些温和的额外技术条件下）以弱阶 \(\beta = 1\) 和强阶 \(\gamma = 0.5\) 收敛。因此，在选择实现特定离散化方案时，重要的是要考虑是需要良好的路径wise（强）近似，还是需要某个函数期望的良好（弱）收敛。显然，在定价衍生金融工具时，后者是优先事项，而前者例如在模拟对冲有效性时会发挥作用。

通过向 (7.37) 添加进一步（二阶）项，可以实现强阶 \(\gamma = 1\) 收敛。这就是 Milstein 方案。在一维情况下



其表达式为

$$
X(t_{m+1}) = X(t_m) + a(X(t_m), t_m)(t_{m+1} - t_m) + b(X(t_m), t_m)\sqrt{t_{m+1} - t_m}\xi_m + \frac{1}{2}b(X(t_m), t_m)\frac{\partial b(X(t_m), t_m)}{\partial X}(t_{m+1} - t_m)(\xi_m^2 - 1) \tag{7.39}
$$

因此无需超出 (7.37) 所需之外的额外随机变量抽取。

方案（欧拉、Milstein 或高阶方案）的选择以及为减少离散化偏差而对时间线离散化进行细化，可以封装在表示价格过程的类中，即为类模板 `MCMapping` 提供有效 `price_process` 模板参数所需功能的类。

## 7.5 预测-校正方法

与模拟对冲效果相比，对衍生金融工具进行定价的需求要普遍得多，因此我们专注于进一步提高弱收敛阶数的方法。18 预测-校正方法可以相对容易地实现以达到此目的。与上文一样，读者可参阅 Kloeden 和 Platen (1992) 以获取此处复现结果的严格证明。

欧拉方案中的离散化偏差源于这样一个事实：漂移系数 $a(X(t), t)$ 和扩散系数 $b(X(t), t)$ 被假设在离散化时间步长 $[t_m, t_{m+1}]$ 上保持不变，并等于时间步长开始时的值，即 $a(X(t_m), t_m)$ 和 $b(X(t_m), t_m)$，因此未考虑 $X(t)$ 的变化导致的 $a$ 和 $b$ 在 $[t_m, t_{m+1}]$ 上的变化。预测-校正方法旨在通过首先生成 $X(t_{m+1})$ 的 *预测值* $\bar{X}(t_{m+1})$（例如使用欧拉方案增量），然后基于时间步长开始时的 $X(t_m)$ 利用基于时间步长结束时的预测值 $\bar{X}(t_{m+1})$ 的项来 *校正* 初始漂移和扩散系数，从而对 $X(t)$ 的真实动态进行更好的近似。

(7.36) 的一阶弱收敛预测-校正方法由以下公式给出

$$
X(t_{m+1}) = X(t_m) + (\alpha\overline{\sigma}_q(\overline{X}(t_{m+1}), t_{m+1}) + (1-\alpha)\overline{\sigma}_q(X(t_m), t_m))(t_{m+1} - t_m) + \sum_{j=1}^d (\rho b_j(\overline{X}(t_{m+1}), t_{m+1}) + (1-\eta)b_j(X(t_m), t_m))\Delta W_j \tag{7.40}
$$

回顾，$j$ 是一个 $N$ 维向量，$\overline{\sigma}_q(\cdot, \cdot)$ 和 $b_j(\cdot, \cdot)$ 也是如此。(7.40) 表示一组参数化于 $\alpha, \eta \in [0, 1]$ 的方案；典型选择为 $\alpha = 0.5$ 和 $\eta = 0$。调整后的漂移系数 $\overline{\sigma}_\eta$ 由$^{19}$ 给出

$$
\overline{\sigma}_\eta = a - \eta \sum_{j=1}^d \sum_{k=1}^N b_{k,j} \frac{\partial b_j}{\partial x_k} \tag{7.41}
$$

预测值 $\overline{X}(t_{m+1})$ 由以下公式给出

$$
\overline{X}(t_{m+1}) = X(t_m) + a(X(t_m), t_m)(t_{m+1} - t_m) + \sum_{j=1}^d b_j(X(t_m), t_m) \Delta W_j \tag{7.42}
$$

$\Delta W_j$ 表示时间步长 $[t_m, t_{m+1}]$ 上的布朗运动增量，因此是均值为零、方差为 $\Delta = t_{m+1} - t_m$ 的高斯随机变量。但是，也可以（对于小时间步长可能更高效）将 $\Delta W_j$ 选择为两点分布随机变量，其分布为

$$
P(\Delta W_j = \sqrt{\Delta}) = P(\Delta W_j = -\sqrt{\Delta}) = \frac{1}{2} \tag{7.43}
$$

在一维情况下（即 $d = N = 1$），当 $\alpha = 0.5$ 且 $\eta = 0$ 时，(7.40) 变为

$$
X(t_{m+1}) = X(t_m) + \frac{1}{2}(a(\overline{X}(t_{m+1}), t_{m+1}) + a(X(t_m), t_m))(t_{m+1} - t_m) + b(X(t_m), t_m)\Delta W
$$

其预测值为

$$
\overline{X}(t_{m+1}) = X(t_m) + a(X(t_m), t_m)(t_{m+1} - t_m) + b(X(t_m), t_m)\Delta W \tag{7.44}
$$

根据特定 Itô 过程 (7.36) 的结构，(7.40) 实现的弱收敛阶数可能高于保证的阶数 1。也可以构造一种保证二阶弱收敛的预测-校正方法。在这种情况下，校正器由以下公式给出

$$
X(t_{m+1}) = X(t_m) + \frac{1}{2}(a(\overline{X}(t_{m+1}), t_{m+1}) + a(X(t_m), t_m))(t_{m+1} - t_m) + \Psi_m
$$

其中

$$
\Psi_m = \sum_{j=1}^d \left( b_j(X(t_m), t_m) + \frac{1}{2} L^0 b_j(X(t_m), t_m)(t_{m+1} - t_m) \right) \Delta W_j + \frac{1}{2} \sum_{j_1=1}^d \sum_{j_2=1}^d L^{j_1} b_{j_2}(X(t_m), t_m)(\Delta W_{j_1} \Delta W_{j_2} + V_{j_1,j_2})
$$

算子 $L^0$ 和 $L^j$ 定义为

$$
L^0 = a \frac{\partial}{\partial x} + \frac{1}{2} b^2 \frac{\partial^2}{\partial x^2} \quad L^j = \sum_{k=1}^N b_{k,j} \frac{\partial}{\partial x_k}
$$

预测值由以下公式给出

$$
\overline{X}(t_{m+1}) = X(t_m) + a(X(t_m), t_m)(t_{m+1} - t_m) + \Psi_m + \frac{1}{2} L^0 a(X(t_m), t_m)(t_{m+1} - t_m)^2 + \frac{1}{2} \sum_{j=1}^d L^j a(X(t_m), t_m) \Delta W_j(t_{m+1} - t_m)
$$

$\Delta W_j$ 可以选择为均值为零、方差为 $\Delta = t_{m+1} - t_m$ 的独立高斯随机变量，或者也可以选择为独立的三点分布随机变量，其分布为

$$
P(\Delta W = \sqrt{3}\Delta) = P(\Delta W = -\sqrt{3}\Delta) = \frac{1}{6}, \quad P(\Delta W = 0) = \frac{2}{3}
$$

$V_{j_1, j_2}$ 是满足以下条件的独立两点分布随机变量

$$
P(V_{j_1, j_2} = \Delta) = P(V_{j_1, j_2} = -\Delta) = \frac{1}{2}
$$

对于 $j_2 = 1, \dots, j_1 - 1$ 以及

$$
V_{j_1, j_1} = -\Delta, \quad V_{j_1, j_2} = -V_{j_2, j_1}
$$

对于 $j_2 = j_1 + 1, \dots, d$ 和 $j_1 = 1, \dots, d$。

与前一节中离散化方案的选择一样，预测-校正方法的实现可以封装在表示价格过程的类中。

## 7.6 方差缩减技术

我们已经看到，蒙特卡洛估计的精度——例如，以估计值周围 95% 置信区间的宽度来衡量——与模拟次数的平方根成正比。方差缩减方法旨在通过降低 $f(U)$ 的标准差 $\sigma$ 来减小 $\hat{\sigma}_N$（由 (7.4) 给出的蒙特卡洛估计量的标准差）——将 $\sigma$ 减半将使蒙特卡洛估计的精度提升幅度相当于将模拟次数增加四倍。

### 7.6.1 反变量采样

可以说最容易实现的方差缩减方法是基于反变量的。对于对称分布，反变量是通过关于均值镜像生成的，即如果 $u$ 是均匀分布在

```
template <class argtype, class rettype,
          class random_number_generator_type>::
void MCgenerator<argtype, rettype, random_number_generator_type>::
simulate(MCGatherer<rettype>& mcgatherer,
         unsigned long number_of_simulations)
{
    unsigned long i;
    if (!antithetic)
        for (i = 0; i < number_of_simulations; i++)
            mcgatherer += f(random_number_generator.random());
    else
    {
        for (i = 0; i < number_of_simulations; i++) {
            argtype rnd = random_number_generator.random();
            rettype res = f(rnd);
            res = 0.5 * (res + f(antithetic(rnd)));
            mcgatherer += res;
        }
    }
}
```

Listing 7.10: 带反变量采样的通用蒙特卡洛模拟循环

```
/// Antithetic variables mirrored around zero.
template <class T>
T normal_antithetic(T arg)
{
    return T(-arg);
}
/// Antithetic for uniform [0,1].
template <class T>
T uniform_antithetic(T arg)
{
    return T(1.0 - arg);
}
```

Listing 7.11: 典型反变量函子的模板

$[a, b]$ 上的随机变量，则其反变量由以下公式给出

$$
u' = a + b - u
$$

在典型情况下，$u$ 均匀分布于 $[0, 1]$，这简化为 $u' = 1 - u$。当需要标准正态随机变量 $z$ 时，可以设置 $z = N^{-1}(u)$ 和 $z' = N^{-1}(1 - u)$，或者等价地（且更高效地）设置 $z' = -z$。给定一个随机变量及其反变量，蒙特卡洛样本中的每个抽取值均按以下公式计算

$$
\bar{f}_{u_i} = \frac{1}{2}(f(u_i) + f(u'_i)) \quad (7.45)
$$

18 注意，为了计算对冲比率（而非模拟对冲效果），弱收敛再次是相关概念，因为对冲比率由价格对基础风险因素的敏感性决定。





```cpp
// ---------- create underlying asset ----------
Array<double,1> sgm1(1);
sgm1 = sgm;
ConstVol vol(sgm1);
BlackScholesAsset stock(&vol,S,0.03);
std::vector<BlackScholesAsset*> underlying;
underlying.push_back(&stock);
// ---------- closed form option price ----------
cout << "S: " << S << " uK: " << uK << " K: " << r << " r" << "\nN: " << mat << "\nvolatility: " << sgm << endl;
double CFcall = stock.option(mat,K,r);
cout << "Closed form call: " << CFcall << endl;
double CPcall = CFcall;
// flat term structure for discounting
FlatTermStructure ts(r,0.0,mat+10.0);
```

清单 7.12：在几何布朗运动（即 Black/Scholes）模型下对欧洲看涨期权进行定价——设置与封闭式价格。完整代码可在网站上的 AntitheticExample.cpp 中找到。

此时 (7.2) 中的蒙特卡洛估计量 \(\hat{I}_N\) 变为

```
\(\hat{I}_N = (b-a)\frac{1}{N} \sum_{i=1}^N \hat{f}(u_i)\)
```

及其方差

```
\(\hat{\sigma}_N = \frac{(b-a)^2}{N(N-1)} \sum_{i=1}^N (\hat{f}(u_i) - \hat{I}_N)^2\)
```

根据 (7.45)，这需要比普通蒙特卡洛多两倍的函数 \(f(\cdot)\) 计算次数，因此当

```
\(\text{Var}[\hat{f}(u)] < \frac{1}{2}\text{Var}[f(u)]\)
```

这等价于

```
\(\text{Cov}[f(u), f(u')] < 0\)
```

若 \(f(\cdot)\) 关于 \(u\) 单调，则满足该条件；但当 \(f(\cdot)\) 关于 \(u\) 的均值对称时，反差变量将不会带来任何方差减小。在金融中遇到的大多数模型和收益函数中，\(f(\cdot)\) 的单调性都会成立。\(^{20}\)

\(^{20}\) 一个显著的例外是 Beaglehole 和 Tenney (1991) 讨论的“二次高斯”模型等，它们涉及驱动状态变量的二次形式。

```cpp
unsigned long n = minpaths;
// instantiate random number generator
ranlib::NormalUnit<double> normalRNG;
RandomArray<ranlib::NormalUnit<double>,double>
    random_container(normalRNG,1,1); // 1 factor, 1 time step
// instantiate stochastic process
GeometricBrownianMotion gbm(underlying);
// 95% quantile for confidence interval
boost::math::normal normal;
double d = boost::math::quantile(normal,0.95);
// boost functor to convert random variates to their antithetics
// (instantiated from template)
boost::function<Array<double,2> (Array<double,2>)>
    antithetic = normal_antithetic<Array<double,2> >;
// instantiate MCGatherer objects to collect simulation results
MCGatherer<double> mcgatherer;
MCGatherer<double> mcgatherer_antithetic;
// instantiate MCPayoff object
MCEuropeanCall mc_call(0,mat,0,call_strike);
// instantiate MCMapping and bind to functor
MCMapping<GeometricBrownianMotion,Array<double,2> >
    mc_mapping(mc_call,gbm,ts,numeraire,index);
boost::function<double (Array<double,2>)> func2 = boost::bind(
    &MCMapping<GeometricBrownianMotion,Array<double,2> >::mapping,
    &mc_mapping,_1);
// instantiate generic Monte Carlo algorithm object
MCGeneric<Array<double,2>,double,
    RandomArray<ranlib::NormalUnit<double>,double> >
    mc2(func2,random_container);
MCGeneric<Array<double,2>,double,
    RandomArray<ranlib::NormalUnit<double>,double> >
    mc2_antithetic(func2,random_container,antithetic);
```

清单 7.13：在几何布朗运动（即 Black/Scholes）模型下，通过蒙特卡洛模拟对欧洲看涨期权进行定价（带有和不带有反差采样）——所需蒙特卡洛类的实例化。完整代码可在网站上的 `AntitheticExample.cpp` 中找到。

根据 (7.45) 的 \(\bar{f}(u)\)，因此 `MCGeneric` 是实现此功能的合适位置。我们添加了函子

```
boost::function<argtype (argtype)> antithetic;
```

作为 `MCGeneric` 的私有数据成员。该函子用于将类型为 `argtype` 的随机变量的一个实现转换为其反差值。若 `antithetic` 存在，则清单 7.13 变为清单 7.10，从而实现 (7.45)。

通过添加

```cpp
cout << "European call option\nPaths,Closed form value,MC value,
95% CI lower bound,95% CI upper bound,
Difference in standard errors,";
cout << "Antithetic MC Value,95% CI lower bound,
95% CI upper bound,Difference in standard errors,
CI width,Antithetic CI width\n";
// run Monte Carlo for different numbers of simulations
while (mcgatherer.number_of_simulations()<maxpaths) {
    mc2.simulate(mcgatherer,n);
    // half as many paths for antithetic
    mc2.antithetic_simulate(mcgatherer_antithetic,n/2);
    cout << mcgatherer.number_of_simulations() << " ," << CFprice
    << " ," << mcgatherer.mean() << " ," <<
    << mcgatherer.mean()-d-mcgatherer.stddev() << " ," <<
    << mcgatherer.mean()+d+mcgatherer.stddev() << " ," <<
    << (mcgatherer.mean()-CFprice)/mcgatherer.stddev() << " ,";
    cout << mcgatherer_antithetic.mean() << " ," <<
    << mcgatherer_antithetic.mean()
    << d-mcgatherer_antithetic.stddev() << " ," <<
    << mcgatherer_antithetic.mean()
    << d+mcgatherer_antithetic.stddev() << " ," <<
    << (mcgatherer_antithetic.mean()-CFprice)/
    mcgatherer_antithetic.stddev() << " ,";
    cout << 2.0+d*mcgatherer.stddev() << " ," <<
    << 2.0+d+mcgatherer_antithetic.stddev() << " ," << endl;
    n = mcgatherer.number_of_simulations();
}
```

清单 7.14：在几何布朗运动（即 Black/Scholes）模型下，通过蒙特卡洛模拟对欧洲看涨期权进行定价（带有和不带有反差采样）——针对不同模拟次数运行蒙特卡洛。完整代码可在网站上的 AntitheticExample.cpp 中找到。

```
void set_antithetic(boost::function<argtype (argtype)> antitfunc)
```

以及重载构造函数

```
MCGeneric(boost::function<rettype (argtype)> func,
random_number_generator_type& rng,
boost::function<argtype (argtype)> boostantfunc)
```

以启用反差采样（可通过向 set_antithetic() 传递一个空函子来再次关闭它）。

典型反差函子的模板在 QFRandom.hpp 中给出（参见清单 7.11）。因此，如果我们需要一个函子来将一组标准正态随机变量转换为其反差值，可以通过以下方式实例化：

```
boost::function<Array<double,2> (Array<double,2>)> antithetic = normal_antithetic<Array<double,2> >
```

清单 7.12 至 7.14 展示了如何通过蒙特卡洛方法对欧洲看涨期权进行定价

| 路径数 | MC 值 | 95% 置信区间 | MC 值 | 95% 置信区间 | 比率 |
|---|---|---|---|---|---|
| 500 | 12.8025 | 10.9738, 14.6312 | 16.3369 | 14.6648, 18.009 | 1.09 |
| 1000 | 13.1877 | 11.8794, 14.4959 | 15.4681 | 14.3071, 16.6290 | 1.13 |
| 2000 | 14.4451 | 13.4658, 15.4245 | 15.1199 | 14.3093, 15.9305 | 1.21 |
| 4000 | 14.9054 | 14.1933, 15.6175 | 15.0886 | 14.5199, 15.6573 | 1.25 |
| 8000 | 15.0729 | 14.5746, 15.5712 | 15.0503 | 14.6517, 15.4488 | 1.25 |
| 16000 | 15.1899 | 14.8420, 15.5378 | 15.2321 | 14.9503, 15.5138 | 1.23 |
| 32000 | 15.3473 | 15.1005, 15.5940 | 15.4917 | 15.2803, 15.6940 | 1.22 |
| 64000 | 15.3164 | 15.1429, 15.4899 | 15.3567 | 15.2145, 15.4989 | 1.22 |
| 128000 | 15.1874 | 15.0652, 15.3095 | 15.2779 | 15.1774, 15.3784 | 1.22 |
| 256000 | 15.2299 | 15.1435, 15.3163 | 15.2825 | 15.2115, 15.3536 | 1.22 |
| 512000 | 15.2225 | 15.1615, 15.2836 | 15.2181 | 15.1681, 15.2681 | 1.22 |
| 1024000 | 15.2235 | 15.1803, 15.2666 | 15.1735 | 15.1383, 15.2088 | 1.22 |
| 2048000 | 15.2049 | 15.1744, 15.2354 | 15.1742 | 15.1493, 15.1991 | 1.22 |
| 4096000 | 15.1979 | 15.1764, 15.2195 | 15.1680 | 15.1504, 15.1856 | 1.22 |
| 8192000 | 15.1997 | 15.1845, 15.2150 | 15.1840 | 15.1715, 15.1965 | 1.22 |

表 7.2 带有和不带有反差采样的欧洲看涨期权蒙特卡洛模拟。反差值使用的路径数为“普通”值的一半。初始股价 100，行权价 100，到期时间 1.5 年，利率 5%（连续复利），波动率 30%。Black/Scholes 价格 15.1867。最后一列显示带有和不带有反差采样的 95% 置信区间宽度之比。

在几何布朗运动（即 Black/Scholes）模型下，带有和不带有反差采样的模拟。清单 7.12 实例化表示底层资产的类并计算封闭式 Black/Scholes 价格。清单 7.13 组装执行蒙特卡洛模拟所需的类：随机数生成器、随机过程、收益函数、将随机数映射到底层资产价格实现和期权收益的 `MCMapping` 实例、反差函子、通用蒙特卡洛算法以及用于保存模拟结果的 `MCGatherer` 实例。

本示例程序用于生成表 7.2，该表比较了所得蒙特卡洛估计量的标准差。反差估计值基于“普通”估计值一半的模拟次数（因为每次模拟需要大约两倍的计算工作量）。在此示例中，反差采样使蒙特卡洛估计的准确性提高了约 22%。

### 7.6.2 控制变量

与之前一样，给定一个（可能是多维的）随机变量 $U$，我们希望通过蒙特卡洛模拟计算 $E[f(U)]$。假设对于另一个函数 $g$，$E[g(U)]$ 可以解析求值。如果 $f(U)$ 和 $g(U)$ 高度相关，则 $g(U)$ 代表一个有效的控制变量。天真地，如果 $f(U)$



```cpp
template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mapping(random_variable x)
{
    return target.mapping(x) - controlvariate.mapping(x)
           + controlvariate_values_sum;
}

template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mappingArray(random_variable x)
{
    return target.mappingArray(x) - controlvariate.mappingArray(x)
           + controlvariate_values;
}
```

清单 7.15：为模板类 MCControlVariateMapping 实现 mapping()（用于标量收益）和 mappingArray() 的代码

且 g(U) 方差相近，并令 a = 0, b = 1，我们可以用下式替代蒙特卡洛估计量 (7.2)

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - g(u_i)) \right) + E[g(U)]
\] (7.50)

以及两个高度相关随机变量 f(U) 和 g(U) 的差值方差远低于 f(U) 单独的方差：

\[
\text{Var}[f(U) - g(U)] = \text{Var}[f(U)] + \text{Var}[g(U)] - 2\rho\sqrt{\text{Var}[g(U)]\text{Var}[f(U)]}
\] (7.51)

其中 \(\rho\) 是 f(U) 和 g(U) 之间的相关系数。

这种控制变量方差减小方法在类模板 MCControlVariateMapping 中实现，它可以在“普通”蒙特卡洛实现中替代 MCMapping，因为它提供了公共成员函数 mapping() 和 mappingArray()，用于将随机变量映射为折现收益。如前所述，“普通”映射（因此也是 f(·)）封装了模型、折现和收益。第二个“普通”映射表示 g(·)，并封装控制变量模型、折现和收益。MCControlVariateMapping 将两个普通映射结合在一起，封装 f(·)、g(·) 和控制变量计算

(7.50)。因此控制变量 \( g() \) 可能在其“模型”（即输入随机变量如何映射为基础金融变量的实现）、折现或收益方面与目标 \( f()\) 不同；唯一要求是 \( E[g(U)] \) 精确已知，且 \( f(U) \) 和 \( g(U) \) 高度相关。

因此 MCControlVariateMapping 的构造函数为

```
MCControlVariateMapping(
    MCMapping<target_price_process,
    random_variable>& xtarget,
    MCMapping<controlvariate_price_process,random_variable>&
    xcontrolvariate,
    const Array<double,1>& xcontrolvariate_values)
```

其中 target_price_process 和 controlvariate_price_process 可以不同，但必须由相同的 random_variable 驱动。构造函数参数 xcontrolvariate_values 包含 E[g(U)] 的精确值，通常可能是一个向量。

实现 mapping()（用于标量收益）和 mappingArray()（用于向量值收益）的代码见清单 7.15，MCControlVariateMapping 的完整实现可在网站上的文件 MCEngine.hpp 中找到。

在金融蒙特卡洛模拟中使用控制变量的教科书示例是算术平均（或亚洲）期权的情况。该期权在 Black/Scholes 模型中没有封闭形式定价公式，因为对数正态随机变量的算术平均不是对数正态分布。然而，几何平均是对数正态分布且与算术平均高度相关，因此几何平均期权可以用封闭形式定价，并为算术平均期权提供有效的控制变量。

使用 MCControlVariateMapping 对基础股票价格算术平均的看涨期权进行定价的代码，即收益为

\[
\max \left( 0, \frac{1}{n} \sum_{j=1}^n S(t_j) - K \right)
\]

用于在离散日期 \( t_j \) 上观察到的基础股票价格 \( S(\cdot) \)，见网站上的文件 CVTest.cpp。几何平均的封闭式解使用第 4.3 节中的“Quintessential Option Pricing Formula”计算。基于模板的方法使得在“普通”版本（情况 1）、带反向采样（情况 2）、带控制变量（情况 3）以及同时带反向采样和控制变量（情况 4）下实现蒙特卡洛模拟变得容易。表 7.3 比较了所有四种情况。对于给定的模拟次数，反向采样和控制变量方差减小各使计算工作量增加约两倍，因此为了使结果可比，表格中每一行的情况 2 和 3 涉及的模拟次数是情况 1 的一半，情况 4 涉及的模拟次数是情况 1 的四分之一。使用控制变量

| 路径数 | MC 值 | 置信区间宽度 | MC 值 | 置信区间宽度 |
|---|---|---|---|---|
| 200 | 20.4445 | 9.8290 | 14.4162 | 5.0281 |
| 800 | 15.9943 | 3.6264 | 16.1170 | 2.7406 |
| 3200 | 16.4933 | 1.8148 | 16.0282 | 1.4640 |
| 12800 | 16.2209 | 0.8862 | 16.1802 | 0.7528 |
| 51200 | 16.1333 | 0.4409 | 16.0277 | 0.3741 |
| 204800 | 15.9870 | 0.2189 | 16.0116 | 0.1866 |
| 819200 | 16.0712 | 0.1103 | 16.0925 | 0.0939 |
| 3276800 | 16.0996 | 0.0553 | 16.0591 | 0.0467 |

| 路径数 | MC 值 | 置信区间宽度 | MC 值 | 置信区间宽度 |
|---|---|---|---|---|
| 200 | 16.6326 | 1.7580 | 15.9488 | 0.9979 |
| 800 | 16.2901 | 1.0580 | 16.0943 | 0.8569 |
| 3200 | 15.9721 | 0.4697 | 16.1298 | 0.4842 |
| 12800 | 16.0441 | 0.2420 | 16.1502 | 0.2278 |
| 51200 | 16.1128 | 0.1248 | 16.1698 | 0.1161 |
| 204800 | 16.0941 | 0.0605 | 16.1092 | 0.0558 |
| 819200 | 16.1015 | 0.0304 | 16.0819 | 0.0270 |
| 3276800 | 16.1004 | 0.0152 | 16.0899 | 0.0136 |

| 路径数 | Case 1/2 | Case 1/3 | Case 1/4 | Case 3/4 |
|---|---|---|---|---|
| 200 | 1.9548 | 5.5911 | 9.8500 | 1.7617 |
| 800 | 1.3232 | 3.4277 | 4.2320 | 1.2346 |
| 3200 | 1.2396 | 3.8637 | 3.7478 | 0.9700 |
| 12800 | 1.1773 | 3.6625 | 3.8903 | 1.0622 |
| 51200 | 1.1788 | 3.5320 | 3.7992 | 1.0757 |
| 204800 | 1.1730 | 3.6164 | 3.9217 | 1.0844 |
| 819200 | 1.1744 | 3.6240 | 4.0896 | 1.1285 |
| 3276800 | 1.1825 | 3.6289 | 4.0691 | 1.1213 |

表 7.3 对在 11 个等间距时间点上观察到的股票价格算术平均的行权价为 102、期限为 2.25 年的看涨期权进行定价。模型为 Black/Scholes，初始股票价格 100，波动率 63.64%，利率 5%。定价采用“普通”蒙特卡洛（情况 1）、带反向采样（情况 2）、带控制变量（情况 3）以及同时带反向采样和控制变量（情况 4）进行。“CI width”指围绕蒙特卡洛估计量的 95% 置信区间的宽度。

使用控制变量可使精度提高约 3.6 倍（不带反向采样）和 4 倍（带反向采样），这意味着在给定精度下，计算时间分别减少约 13 倍和 16 倍。

### 7.6.3 最优控制变量权重

可以注意到 (7.50) 可推广为

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - \beta g(u_i)) \right) + \beta E[g(U)]
\] (7.52)

\(\beta\) 的最优选择可最小化 \(\text{Var}[f(U) - \beta g(U)]\)，换句话说，\(\beta\) 是将 f(u) 对 g(u) 进行线性回归的斜率，因此由下式给出

\[
\beta = \frac{\text{Cov}[f(U), g(U)]}{\text{Var}[g(U)]}
\] (7.53)

以这种方式选择最优 \(\beta\) 来计算 (7.52)，原始蒙特卡洛估计量 (7.2) 的方差将按以下因子减小

\[
1 - (\text{Corr}[f(U), g(U)])^2
\] (7.54)

其中 \(\text{Corr}[f(U), g(U)]\) 是 f(U) 和 g(U) 之间的相关系数。换句话说，为了使用“普通”估计量 (7.2) 达到与 (7.52) 相同的精度，需要进行 \(1/(1 - (\text{Corr}[f(U), g(U)])^2)\) 倍的模拟次数。

通常，f(U) 和 g(U) 之间的协方差 \(\text{Cov}[f(U), g(U)]\) 无法解析得知，因此我们必须使用方差和协方差的样本估计来计算 \(\beta\)，令

\[
\bar{f} = \frac{1}{N} \sum_{i=1}^N f(u_i)
\]

\[
\bar{g} = \frac{1}{N} \sum_{i=1}^N g(u_i)
\]

\[
\hat{\beta}_N = \frac{\sum_{i=1}^N (f(u_i) - \bar{f})(g(u_i) - \bar{g})}{\sum_{i=1}^N (g(u_i) - \bar{g})^2}
\] (7.55)

如果 \(\hat{I}_N\) 和 \(\hat{\beta}_N\) 在同一组模拟中计算，使用 \(\hat{\beta}_N\) 代入 (7.52) 会引入一些偏差。如果 \(\hat{\beta}_N\) 在独立（可能更小）的模拟集上单独于 \(\hat{I}_N\) 计算，则可避免此偏差。

(7.52) 可进一步推广以允许多个控制变量，即

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N \left( f(u_i) - \sum_{j=1}^J \beta_j g_j(u_i) \right) \right) + \sum_{j=1}^J \beta_j E[g_j(U)]
\] (7.56)





```
double MCGatherer<Array<double,1>> ::CVestimate(int target,int CV,double CV_expectation) const
{
    double b = CVweight(target,CV);
    return mean(target) - b*(mean(CV) - CV_expectation);
}
double MCGatherer<Array<double,1>> ::CVweight(int target,int CV)
const
{
    double b = 0.0;
    if (CVon) {
    b = (covar(target,CV)/number_of_simulations() -
    mean(target)*mean(CV)) / (variance(CV)+number_of_simulations()); }
    return b;
}
```

### 清单 7.16: 使用一个控制变量进行蒙特卡洛估计的成员函数 CVestimate() 和 CVweight()

带有 J 个控制变量 g_j()。最优权重 \beta_j 可以通过多元线性回归估计：令 S_g 为 J×J 矩阵，其 jk 项为

\(\frac{1}{N-1} \left( \sum_{i=1}^N g_j(u_i)g_k(u_i) - N \bar{g}_j \bar{g}_k \right)\)

and by S_{fg} the J-dimensional vector with j-th entry

\(\frac{1}{N-1} \left( \sum_{i=1}^N g_j(u_i)f(u_i) - N \bar{g}_j \bar{f} \right)\)

Then \hat{\beta}_N is the J-dimensional vector which solves linear system of equations

S_g \hat{\beta}_N = S_{fg} (7.57)

应当注意，使用多个控制变量会加剧小样本问题（参见例如 Glasserman (2004) 第 4.1.3 节），但在现代计算机实现中，通常会选择 N 为几千，而 J 为一个小整数（通常小于十），因此可以预期这些问题的影响可以忽略不计。

实现带有最优权重的控制变量的适当位置是 MCGatherer 类模板的特化，即

```
template<> class MCGatherer<Array<double,1>> (7.58)
```

is used to collect simulation results for a set of payoffs, where some payoffs may be used as control variates for one “target” payoff. Use of control variates can be turned on or off with the member function

```
double MCGatherer<Array<double,1> > > ::
CVestimate(int target,
            const Array<int,1>& CV,
            const Array<double,1>& CV_expectation) const
{
  int i;
  int n = CV.extent(blitz::firstDim);
  Array<double,2> bCVWeight(target,CV);
  double result = mean(target);
  for (i=0;i<n;i++)
    result = b(i,0) * (mean(CV(i)) - CV_expectation(i));
  return result;
}

Array<double,2> MCGatherer<Array<double,1> > > ::
CVWeight(int target,const Array<int,1>& CV) const
{
  int i,j;
  int n = CV.extent(blitz::firstDim);
  Array<double,2> covCV(n,n),cov(n,1),b(n,1);
  b = 0.0;
  if (CVon) {
    for (i=0;i<n;i++) {
      double meani = mean(CV(i));
      for (j=0;j<i+1;j++) {
        covCV(i,j) = covCV(j,i) =
          covar(CV(i),CV(j))/number_of_simulations() -
          meani*mean(CV(j));
        covCV(i,i) = covar(CV(i),CV(i))/number_of_simulations() -
          meani*meani;
        cov(i,0) = covar(target,CV(i))/number_of_simulations() -
          mean(CV(i))*mean(target); }
      interfaceCLAPACK::SolveLinear(covCV,b,cov); }
  return b;
}
```

### 清单 7.17: 使用多个控制变量进行蒙特卡洛估计的成员函数 CVestimate() 和 CVweight()

```
void set_control_variate(bool cv) (7.59)
```

如果控制变量已打开，累积运算符，

```
void operator+=(const Array<double,1>& add) (7.60)
```

records the information necessary to calculate $S_g$ and $S_{fg}$.

请注意，即使打开了带控制变量的模拟，成员函数

```
Array<double,1> mean() const
Array<double,1> stdev() const
Array<double,1> variance() const (7.61)
```

| 路径数 | MC 值 | CI 宽度 | CV MC 值 | CV CI 宽度 | 加速比 |
|---|---|---|---|---|---|
| 100 | 0.098103 | 1.63E-02 | 0.101249 | 5.75E-04 | 28.29 |
| 400 | 0.100593 | 8.19E-03 | 0.101322 | 2.86E-04 | 28.62 |
| 1600 | 0.101214 | 4.30E-03 | 0.101166 | 1.81E-04 | 23.79 |
| 6400 | 0.101297 | 2.17E-03 | 0.101146 | 8.48E-05 | 25.63 |
| 25600 | 0.100603 | 1.09E-03 | 0.101104 | 4.90E-05 | 22.20 |
| 102400 | 0.101176 | 5.44E-04 | 0.101110 | 2.39E-05 | 22.77 |
| 409600 | 0.101147 | 2.71E-04 | 0.101109 | 1.18E-05 | 23.08 |
| 1638400 | 0.101118 | 1.36E-04 | 0.101103 | 5.91E-06 | 23.01 |

### 表 7.4 对收益 (7.66)、行权价 1.47876、幂 \(\alpha = 0.1\)、1.5 年后到期的期权进行定价。期权的封闭式解值为 0.101104。模型为 Black/Scholes，初始股价 100，波动率 42.43%，利率 5%。定价采用“普通”蒙特卡洛法，并以行权价为 97.5、50、62.5、75 和 125 的五个标准看涨期权作为控制变量。“CI width”指围绕蒙特卡洛估计值的 95% 置信区间的宽度。

return the vector of “plain” Monte Carlo estimates, Monte Carlo estimate standard deviations and variances, respectively. The template specialisation also provides the member functions

```
double mean(int i) const
double stddev(int i) const
double variance(int i) const
(7.62)
```

to access the mean, standard deviation and variance of the Monte Carlo estimate for a particular element in the vector of Monte Carlo estimates collected by MCGatherer<Array<double,1> >.

Monte Carlo estimates using control variate are accessed using the member function

```
double CVestimate(int target,int CV,
double CV_expectation) const
(7.63)
```

其中 target 是目标收益 f() 在蒙特卡洛估计向量中的索引，CV 是控制变量收益 g() 的索引，CV_expectation 是 E[g(U)] 的期望值。CVestimate() 调用成员函数 CVweight(target,CV) 使用 (7.55) 计算 \(\beta\)，然后使用 (7.52) 计算蒙特卡洛估计，参见清单 7.16。

The member function

```
double CVstdev(int target, int CV) const
(7.64)
```

uses (7.54) to calculate the standard deviation of the Monte Carlo estimate. The file CVtest.cpp on the website demonstrates this version of the control variate simulation for the case of an option on the arithmetic average, with an option on the geometric average as the control variate.

For multiple control variates, CVestimate() is overloaded to

```
double CVestimate(int target,
                 const Array<int,1>& CV,
                 const Array<double,1>& CV_expectation) const
```

其中 CV 现在是蒙特卡洛估计向量中控制变量收益 \(g_j(\cdot)\) 的索引数组，CV_expectation 是精确值 \(E[g_j(U)]\) 的向量。此版本的 CVestimate() 实现 (7.56)，其中可选控制变量权重通过求解 (7.57) 在 CVweight(target, CV) 的重载版本中计算，参见清单 7.17。

To get a reliable confidence interval indicating the accuracy of a Monte Carlo estimate with multiple control variates, it is recommended to run a number of simulations to estimate the optional control variate weights, and then hold those weights fixed in MCGatherer<Array<double,1> > by calling the member function

```
void fix_weights(int target,
                 const Array<int,1>& CV,
                 const Array<double,1>& CV_expectation)
```

This resets the variables collecting the simulation results to zero, discarding the simulations used to calculate the weights. This means that the Monte Carlo estimates using the fixed weights will be calculated based on a set of simulations that are independent of those used to determine the weights, thus removing this source of potential bias. Furthermore, fix_weights() sets a flag weights_fixed, which causes the accumulation operator+= to calculate each simulated value of the target payoff by

\(f(u_i) - \sum_{j=1}^J \beta_j (g_j(u_i) - E[g_j(U)])\)

which is now possible because the weights \(\beta_j\) are fixed.

Consequently, mean(target) will now return the Monte Carlo estimate for \(E[f(U)]\) using the control variates (as opposed to the "plain" Monte Carlo estimate when weights_fixed is not set) and stdev(target) will return the corresponding standard deviation.

The file CVTestPower.cpp on the website demonstrates this two-staged approach for variance control with multiple control variates in the case of a power option with payoff

\(\max(0, S(T)^\alpha - K)\)

where five standard options with different strikes are used as control variates. Table 7.4 illustrates the resulting variance reduction: By using five control variates, the accuracy of the Monte Carlo estimate is improved by a factor of about 23. Since this requires six times as many payoff evaluations as plain Monte Carlo, computational efficiency is improved by a factor of about 3.8. It is also worth noting that the regression (i.e. solving (7.57)) to determine the optimal weights is equivalent to approximating the power option payoff by a linear combination (i.e. portfolio) of the payoffs of the standard options used as



![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_254_0.png)

图 7.3 基于最优控制变量权重，幂期权收益由五个标准看涨期权组合的收益近似

控制变量：图 7.3 绘制了幂期权的收益和一组标准期权组合的收益，其中组合权重由（估计的）最优控制变量权重 \(\beta_N\) 给出。显然，只要目标收益能由控制变量收益的组合密切近似，该组合与目标就会密切相关，且该组合将是一个有效的控制变量。反之，如图 7.3 所示，回归 (7.57) 将对组合收益进行收敛，以最优（在概率加权最小二乘意义下）近似目标收益。

## 7.7 具有提前行权特征的工具定价

在期权允许提前行权的每个时间点，期权价值取提前行权价格和持续价值（即不提前行权而持有期权的价值）中的较大者。当使用二叉树模型（第 3 章）或有限差分方案（第 5 章）时，可以通过逆向归纳对期权进行定价，因此在需要评估提前行权决策时，持续价值是已知的。在模拟蒙特卡洛路径时，持续价值是未知的——这就是使用蒙特卡洛方法定价美式期权和百慕大期权的困难所在。然而，在高维问题中——无论是由于基础资产数量众多，还是由于随机模型的性质——蒙特卡洛模拟仍然是主要的数值方法。

另外，如下文所示，一旦我们能够确定（持续价值的近似值），我们就能以一种通用且易于实现的方式，对具有提前行权特征的路径依赖期权（包括障碍期权、亚洲期权和回顾期权）进行定价。

### 7.7.1 基于回归的算法

近似持续价值最常见的方法是，在蒙特卡洛路径上对状态变量的一组基函数进行回归来估计它。此类方法已由多位作者提出，包括 Carrière (1996)、Tsitsiklis 和 van Roy (1999) 以及 Longstaff 和 Schwartz (2001)。给定一条蒙特卡洛路径，对于每个允许提前行权的时间点，我们可以向前看，了解持有期权的价值将是多少——在到期前最后一次提前行权时间，这仅仅是该路径上到期时的折现收益。然而，在期权持有者必须决定是否提前行权的时点，只能获取到该时点之前路径的信息，这些信息由一组状态变量汇总。23 因此，我们需要一个基于状态变量实现来预测持续价值的函数。该函数通过选择状态变量的一组基函数，模拟一组蒙特卡洛路径（训练路径），并在这些路径上对潜在提前行权时点基函数的值进行线性回归，得到持有期权的已实现折现价值。一旦确定了该回归的系数，我们就得到了一个将潜在提前行权时点的状态变量值映射到（预测的）持续价值的函数，然后可以将该持续价值与提前行权收益进行比较，以决定是否行权。随后，该提前行权策略将应用于一组新的（即独立的）蒙特卡洛路径，以得到期权价值的估计。

由于提前行权策略仅使用在行权时点可获得的信息，因此它不可能优于基于可用信息的最佳（即最优）策略。换句话说，通过对状态变量进行回归来近似持续价值，会导致一种次优行权策略，而蒙特卡洛估计量——在没有其他偏差的情况下——将收敛到期权价值的下界。下界的质量取决于所选基函数集上的回归在多大程度上近似了不提前行权的折现价值的条件期望——因此，更好的基函数集会产生更高的期权价值。应当注意，Longstaff 和 Schwartz (2001) 使用同一组路径来进行回归和计算期权价值的蒙特卡洛估计量。在这种情况下，无法再对偏差的方向做出确定性陈述，尽管在实践中，该估计量通常仍然偏低。

当需要可靠的误差界时，最好确保这里描述的基于回归的方法收敛到下界：具有提前行权可能性的期权的正确值可以用风险中性度量下的期望来表示

```
sup_\tau E[h_\tau(X_\tau)] \tag{7.67}
```

其中 \(X_\tau\) 是时点 \(\tau\) 的状态变量集合，\(h_\tau(X_\tau)\) 是在时点 \(\tau\) 行权产生的折现收益，而 \(\tau\) 是一个停时。如果在时点 \(\tau\) 的行权决策基于在独立（即单独）训练路径集上通过回归估计的持续价值函数，则 \(\tau\) 是一个停时，且蒙特卡洛估计量收敛到 \(E[h_\tau(X_\tau)]\)，并满足

```
E[h_\tau(X_\tau)] \leq sup_\tau E[h_\tau(X_\tau)] \tag{7.68}
```

随后，可以利用定价问题的对偶表述（由 Haugh 和 Kogan (2004) 以及 Rogers (2002) 建立）来获得上界，其表达式为

```
sup_\tau E[h_\tau(X_\tau)] \leq inf_M E[max_{k=1,...,m} (h_{t_k}(X_{t_k}) - M_{t_k})] \tag{7.69}
```

其中下确界是在风险中性度量下取初始值为 0 的鞅 M 关于的，\(t_k\)，\(k = 1, \dots, m\)，是可能的行权时点。

对于 \(M_t \equiv 0\)（对所有 \(t\) 成立），(7.69) 右侧的期望对应于具有完美预见的提前行权，这显然是期权价值的上界。然而，这并不是一个很好的上界，上界的质量取决于鞅 M 的良好选择。Belomestny、Bender 和 Schoenmakers (2009) 提出了一种具有吸引力且计算可行的 M 选择。

许多实际应用仅限于使用基于回归的下界方法，我们在这里也将采用这种方法。考虑一组金融变量 \(X_i\)，\(i = 1, \dots, N\)，在时点 \(T_k\)，\(k = 0, \dots, K\) 观察到。此外，用 \(T_{k(j)}\)，\(0 \leq k(j) \leq K\) 表示期权的第 \(j\) 次潜在行权时点（即期权持有者不一定在所有 \(T_k\) 时点都拥有提前行权权利）。对于每个提前行权时点 \(T_{k(j)}\)，\(0 \leq k(j) < K\)，我们将用 \(n\) 个基函数的线性组合来近似持续价值，

```
\( V(T_{K(j)}) = \sum_{\ell=1}^n c_{\ell j} \psi_{\ell j} \quad (7.70) \)

\( \psi_{\ell j} := \psi_{\ell} \left( \begin{matrix} T_{K(j)} \\ \{X_i(T_k)\} \end{matrix} \right) \quad \ell = 1, \dots, n \)
```

也就是说，\(\psi_{\ell j}\) 通常可以是时间和直到时点 \(T_{K(j)}\) 的观察金融变量完整历史的函数。遵循 Longstaff 和 Schwartz (2001)，估计每个 \(T_{K(j)}\) 的 \(c_{\ell j}\) 的算法如下：

- **步骤 1：** 生成 **npaths** 条模拟蒙特卡洛路径，用于金融变量 \(X_k\) 在时点 \(T_k\) 的观察。（这些路径将用于估计 \(c_{\ell j}\)，随后被丢弃。）

- **步骤 2：** 用每条路径在时点 \(T_K\) 的期权收益（折现至最后一个潜在提前行权时点 \(T_{K(j)} < T_K\)）初始化长度为 **npaths** 的向量 \(y\)。将“当前”时间 \(t\) 设为 \(T_{K(j)}\)。索引 \(j\) 的初始值为 \(J\)（即我们将进行逆向归纳）。

- **步骤 3：** 计算长度为 **npaths** 的向量 \(e\)，包含如果在时点 \(t\) 行权，每条路径上的收益。

- **步骤 4：** 通过最小二乘拟合确定所有 \(\ell = 1, \dots, n\) 和当前 \(j\) 的 \(c_{\ell j}\)，即选择 \(c_{\ell j}\) 以最小化

```
\(\sum_{h=1}^{\text{npaths}} \left( y_h - V^{(h)}(T_{K(j)}) \right)^2 \quad (7.71)\)
```

其中 \(V^{(h)}(T_{K(j)})\) 由 (7.70) 给出，使用第 \(h\) 条路径上 \(X_i(T_k)\) 的实现值计算。

- **步骤 5：** 使用由此确定的 \(c_{\ell j}\)，将每个 \(y_h\) 设为 \(\max(e_h, V^{(h)}(T_{K(j)}))\)，折现至时点 \(T_{K(j-1)}\)。

- **步骤 6：** 如果 \(T_{K(j)}\) 是最早的潜在提前行权时点，则停止。否则，设置 \(j = j - 1\) 和 \(t = T_{K(j)}\)，并转到步骤 3。

Longstaff 和 Schwartz (2001) 建议，在目标函数 (7.71) 中，可以忽略那些在“当前”时间 \(t\) 时 \(e_h\) 为零的路径。

### 7.7.2 实现

如前一节所述，为了保证具有提前行权特征的期权的蒙特卡洛价格可以解释为真实价格的下界（而不是对偏差方向存在不确定性），建议将该过程分为两个独立步骤进行。首先，在一组模拟资产价格路径（称为 _训练路径_）上进行近似提前行权边界的多元回归。然后，蒙特卡洛价格通过应用



```cpp
Array<double,2> paths(8,4);
paths = 1.00, 1.09, 1.08, 1.34,
1.00, 1.16, 1.26, 1.54,
1.00, 1.22, 1.07, 1.03,
1.00, 0.93, 0.97, 0.92,
1.00, 1.11, 1.56, 1.52,
1.00, 0.76, 0.77, 0.90,
1.00, 0.92, 0.84, 1.01,
1.00, 0.88, 1.22, 1.34;
Array<double,1> T(4);
T = 0.0, 1.0, 2.0, 3.0;
double K = 1.10;
Payoff put(K,-1);
boost::function<double> f;
f = boost::bind(std::mem_fun(&Payoff::operator()),&put,_1);
FlatTermStructure ts(0.06,0.0,1.0,0);
LongstaffSchwartzExerciseBoundaryID ls(T,ts,paths,f,2);
MCGatherer<double> MCestimate;
Array<double,1> path(4);
for (i=0;i<8;i++) {
path = paths(i,Range::all());
MCestimate += ls.apply(path); }
std::cout << MCestimate.mean() << std::endl;
```

## 清单 7.18: 使用 LongstaffSchwartz-ExerciseBoundaryID 的 Longstaff/Schwartz 玩具示例

将（次优的，因为是近似的）提前行权策略应用于一组独立的路径。这种分离暗示了一种实现方法：第一步可以通过从训练路径构建表示行权边界的对象来实现，第二步涉及从该行权边界创建一个 MCPathing，然后可以将其馈入通用蒙特卡罗算法 MCGeneric。

首先考虑表示行权边界的 C++ 类。在上一节中，任意时刻 t 的延续价值可能取决于截至时间 t（含 t）之前若干时间点观测到的多个金融变量，行权边界的最通用实现需要反映这一点。25 类 RegressionExerciseBoundary 提供了此功能，但为了叙述清晰，先考虑更简单的情况：再次遵循 Longstaff 和 Schwartz (2001)，将延续价值近似为时间 \( T_{k(j)} \) 处单一基础金融变量值的多项式函数。在此情况下，(7.70) 对某个固定的 \( i\) 变为，

```
\( V(T_{k(j)}) = \sum_{l=1}^n e_{lj} (X_l(T_{k(j)}))^{l-1} \quad (7.72) \)
```

此功能在类 LongstaffSchwartzExerciseBoundaryID 中实现。26 用于估计系数 \( c_{lj} \) 的回归在构造函数中执行，该构造函数的参数为：潜在行权时间点的时间表、一个（路径数）×（时间点数）的“训练路径”数组、一个初始 TermStructure（用于贴现）、一个 boost::function<double(double)>（用于计算行权时的未贴现收益，作为基础金融变量的函数），以及 (7.72) 中多项式的次数（\( n-1 \)）。构造函数还有一个可选的布尔参数，如果设置为 true，则时间点 \( T_{k(j)} \) 处的回归仅应用于在 \( T_{k(j)} \) 处提前行权收益为正的路径（默认值为 true）。

一旦构建了提前行权边界，所得的提前行权策略（仅当提前行权收益大于由 (7.72) 给出的近似延续价值时才行权）可以应用于每条蒙特卡罗路径，以获得该路径上的贴现收益。此功能在 LongstaffSchwartzExerciseBoundaryID 的成员函数 apply() 中实现。27 使用 LongstaffSchwartzExerciseBoundaryID，现在可以通过清单 7.18 中的代码复现 Longstaff 和 Schwartz (2001) 的玩具示例：对八条路径、四个时间点的美式看跌期权进行估值。28

类 LongstaffSchwartzExerciseBoundary 将 LongstaffSchwartzExerciseBoundaryID 推广为允许多个状态变量（但仍仅在潜在提前行权时观测）以及回归 (7.70) 中任意基函数（而非多项式），并允许使用任意数位进行贴现（而非使用初始 TermStructure 的确定性贴现）。因此，构造函数的参数为

- 包含潜在行权时间点（时间表）的 Array<double,1>
- 包含训练路径的（路径数）×（时间点数）×（基础金融变量数）Array<double,3>
- 包含每条训练路径上数值实现的（路径数）×（时间点数）Array<double,2>
- 一个 boost::function<double(double,const Array<double,1>&)> 函数，用于计算行权时刻 t 的未贴现收益，作为 t 和时刻 t 的基础金融变量（包含在 Array finvars 中）的函数

```cpp
Array<double,2> paths(8,4);
paths = 1.00, 1.09, 1.08, 1.34,
    1.00, 1.16, 1.26, 1.54,
    1.00, 1.22, 1.07, 1.03,
    1.00, 0.93, 0.97, 0.92,
    1.00, 1.11, 1.56, 1.52,
    1.00, 0.76, 0.77, 0.90,
    1.00, 0.92, 0.84, 1.01,
    1.00, 0.88, 1.22, 1.34;
Array<double,1> T(4);
T = 0.0, 1.0, 2.0, 3.0;
double K = 1.10;
Payoff put(K,-1);
boost::function<double(double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()), &put, _1);
FlatTermStructure ts(0.06,0.0,10.0);
Array<double,3> genpaths(8,4,1);
genpaths(Range::all(),Range::all(),0) = paths;
Array<double,2> numerical_values(8,4);
for (i=0;i<4;i++) numerical_values(Range::all(),i) = 1.0/ts(T(i));
boost::function<double(double,const Array<double,1>&)> payoff = boost::bind(LSArrayAdapter<-1,2,f,0>);
vector<boost::function<double(double,const Array<double,1>&)> > basisfunctions;
int degree = 2;
for(int i=0;i<degree;i++) {
    p(0) = 1;
    add_polynomial_basis_function(basisfunctions,p); }
LongstaffSchwartzExerciseBoundary
    gens(T,genpaths,numerical_values,payoff,basisfunctions);
Array<double,2> genpath(4,1);
Array<double,1> num(4);
for (i=0;i<8;i++) {
    genpath = gens.paths(1,Range::all(),Range::all());
    num = numerical_values(i,Range::all());
    MCestimate += gens.apply(genpath,num); }
std::cout << MCestimate.mean() << std::endl;
```

## 清单 7.19: 使用 LongstaffSchwartz-ExerciseBoundary 的 Longstaff/Schwartz 玩具示例

- 一个 std::vector，包含

```
boost::function<double(double t,
const Array<double,1>& finvars)
```

表示回归 (7.70) 中基函数 \(\psi_\ell\) 的函子，在此情况下

\(\psi_{\ell j} := \psi_\ell(T_{K(j)}, \{X_i(T_{K(j)})\}_{i=1,...,n}), \ell = 1, ..., n\)

是仅依赖于时间和在潜在提前行权时间 \(T_{K(j)}\) 观测到的基础金融变量的函数。

- 与 LongstaffSchwartzExerciseBoundaryID 中相同的可选布尔标志

请注意，构造函数中回归算法的基本结构以及通过成员函数 apply() 将提前行权策略应用于蒙特卡罗路径的方式保持不变，此时 apply() 的参数为

- 表示蒙特卡罗路径的（时间点数）×（基础金融变量数）Array<double,2>
- 该路径上的（时间点数）Array<double,1> 数位值

清单 7.19 使用 LongstaffSchwartzExerciseBoundary 复现了 Longstaff 和 Schwartz (2001) 的玩具示例。

类 RegressionExerciseBoundary 以最通用的方式实现回归 (7.70)。与 LongstaffSchwartzExerciseBoundary 相比，构造函数中发生变化的唯一参数是

- 用于计算行权时刻 t 的未贴现收益的函子：现在为

```
boost::function<double(const Array<double,1>& t_history, const Array<double,2>& finvars)>,
```

其中 finvars 是给定路径上基础金融变量值的（金融变量数）×（截至 t 的观测时间点数）数组，观测时间点包含在（截至 t 的观测时间点数）数组 t_history 中

- 表示回归 (7.70) 中基函数 \(\psi_\ell(\cdot, \cdot)\) 的 std::vector 函子，现在为以下类型

```
boost::function<double(const Array<double,1>& t_history, const Array<double,2>& finvars)>,
```

与收益函子类似。

同样，成员函数 apply() 的参数不变。在网站上的 LS_Test.cpp 中，玩具示例也使用

29 参见网站上的 LongstaffSchwartz.cpp。

30 这是 LS_Test.cpp 的摘录，完整版可在网站上获取。实用函数 addPolynomialBasisFunctions() 用于创建表示多项式的适当函子，LSArrayRegressionFunctor() 用于将 boost::function<double(double)> 转换为相应的 boost::function<double(double,const Array<double,1>&)>，这两个函数均在 LongstaffSchwartz.cpp 中实现。




## RegressionExerciseBoundary<sup>31</sup>

应当注意，RegressionExerciseBoundary 假设：与收益评估以及近似继续价值的基函数相关的基础金融变量的历史观测值，仅限于潜在提前行权的时间点。当处理路径依赖收益的百慕大期权（提前行权机会不频繁）时，这一假设可能过于严格。

超越玩具示例之后，可以继续实现美式期权的实际蒙特卡洛模拟。唯一的变化是，玩具示例中的“路径”被替换为一组（通常大得多）随机生成的基础价格过程和计价单位的路径。为辅助实现这一点，我们实现了模板类 MCTrainingPaths<sup>32</sup>，它创建状态变量实现值的 paths × timepoints ×（状态变量数量）Array，以及对应的计价单位值的 paths × timepoints Array，这正是 LongstaffSchwartzExerciseBoundary 和 RegressionExerciseBoundary 的构造函数所需要的。

清单 7.20 说明了如何为美式看跌期权构造 LongstaffSchwartzExerciseBoundary。MCTrainingPaths 的模板参数是表示基础随机过程的类（本例中为 GeometricBrownianMotion）和用于生成随机数来驱动随机过程的类（本例中为伪随机

```cpp
RandomArray<ranlib::NormalUnit<double>, double>
```

——另一种选择是准随机 SobolArrayNormal）。表示随机过程的类必须实现

- 一个成员函数 `dimension()`，返回过程的状态变量数量（即维度），
- 一个成员函数 `set_timeline(const Array<double,1>& timeline)`，设置将为其生成状态变量（和计价单位）实现值的时间点，
- 一个

  ```cpp
  operator()(Array<double,2>& underlying_values,
             const random_variable& x,
             const TermStructure& ts)
  ```

  和一个

  ```cpp
  operator()(Array<double,2>& underlying_values,
             const random_variable& x,
             const TermStructure& ts,
             int numeraires_index)
  ```

  它们使用随机变量的一次抽样 x 在所需时间线上的日期生成随机过程的实现值（x 的类型必须与所选随机数生成类一致——通常，x 将是 Array<double,2>）。

operator() 的第一个版本在与以储蓄账户作为计价单位相关联的鞅测度下生成实现值（在本例中对应于确定性贴现），而第二个版本使用与选定计价单位相关联的鞅测度——对于 GeometricBrownianMotion，变量 numeraire_index 允许我们选择其中一个资产作为计价单位。

MCTrainingPaths 的构造函数随后接受以下参数：

- 表示基础随机过程的类的一个实例
- 要为其生成随机过程实现值的一组时间点
- 要生成的路径数量
- 随机变量生成器的一个实例
- 初始 TermStructure
- numeraire_index

如此构造的 MCTrainingPaths 实例随后用于通过以下代码实例化一个 LongstaffSchwartzExerciseBoundary：

```cpp
LongstaffSchwartzExerciseBoundary
boundary(T, training_paths.state_variables(),
         training_paths.numeraires(), payoff, basisfunctions);
```

**清单 7.20：** 为美式看跌期权构造 LongstaffSchwartzExerciseBoundary

```cpp
BlackScholesAsset stock(vol, S);
std::vector<const BlackScholesAsset*> underlying;
underlying.push_back(&stock);
FlatTermStructure ts(r, 0.0, mat + 10.0);
exotics::StandardOption Mput(stock, T(0), mat, K, ts, -1);
GeometricBrownianMotion gbm(underlying);
gbm.set_timeline(T);
ranlib::NormalUnit<double> normalRNG;
RandomArray<ranlib::NormalUnit<double>, double>
random_container(normalRNG, gbm.factors(), gbm.number_of_steps());
MCTrainingPaths<GeometricBrownianMotion,
    RandomArray<ranlib::NormalUnit<double>, double> >
training_paths(gbm, T, random_container, ts, numeraires, index);
Payoff put(K, -1);
boost::function<double (double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()), &put, _1);
boost::function<double (double, const Array<double,1>&)> payoff =
    boost::bind(LSArrayAdapter<_1, _2, f, 0>);
std::vector<boost::function<double (double, const Array<double,1>&)> >
basisfunctions;
Array<int, 1> p(1);
for (i = 0; i < degree; i++) {
    p(0) = i;
    add_polynomial_basis_function(basisfunctions, p);
}
boost::function<double (double, double)> put_option;
put_option =
    boost::bind(&exotics::StandardOption::price, &Mput, _1, _2);
boost::function<double (double, const Array<double,1>&)>
put_option_basis_function =
    boost::bind(LSArrayAdapter<_1, _1, 2, put_option, 0>);
if (include_put)
    basisfunctions.push_back(put_option_basis_function);
LongstaffSchwartzExerciseBoundary
boundary(T, training_paths.state_variables(),
         training_paths.numeraires(), payoff, basisfunctions);
```

**清单 7.21：** 使用 LongstaffSchwartzExerciseBoundary 和通用蒙特卡洛算法实现为美式看跌期权定价

```cpp
LSExerciseStrategy<LongstaffSchwartzExerciseBoundary>
exercise_strategy(boundary);
MCMapping<GeometricBrownianMotion, Array<double,2> >
mc_mapping(exercise_strategy, gbm, ts, numeraires_index);
boost::function<double (Array<double,2>)> func =
    boost::bind(&MCMapping<GeometricBrownianMotion, Array<double,2> >::mapping,
                &mc_mapping, _1);
MCGeneric<Array<double,2>, double,
    RandomArray<ranlib::NormalUnit<double>, double> >
mc(func, random_container);
MCGatherer<double> mcgatherer;
size_t n = minpaths;
boost::math::normal normal;
double d = boost::math::quantile(normal, 0.95);
cout << "Paths,MC value,95% CI lower bound,95% CI upper bound"
     << endl;
while (mcgatherer.number_of_simulations() < maxpaths) {
    mc.simulate(mcgatherer, n);
    cout << mcgatherer.number_of_simulations() << ','
         << mcgatherer.mean() << ','
         << mcgatherer.mean() - d * mcgatherer.stdev() << ','
         << mcgatherer.mean() + d * mcgatherer.stdev() << endl;
    n = mcgatherer.number_of_simulations();
}
```

**表 7.5** 使用 LongstaffSchwartzExerciseBoundary、最高三次多项式基函数（分别在不包含和包含到期日相同的欧式看跌期权作为基函数之一的情况下）对美式看跌期权价格进行蒙特卡洛估计。进一步输入：初始股票价格 100，行权价 100，连续复利利率 5%，到期时间 1.5 年，波动率 30%，无股息。时间线细化：10。用于估计行权边界的“训练路径”数量：100,000。

| 路径数 | 仅多项式：MC 价格 | 仅多项式：95% 置信边界 | 包含欧式看跌期权：MC 价格 | 包含欧式看跌期权：95% 置信边界 |
|---:|---:|---:|---:|---:|
| 10240 | 12.357 | 12.1589–12.5551 | 12.4288 | 12.2224–12.6352 |
| 20480 | 12.3821 | 12.2416–12.5225 | 12.4645 | 12.3181–12.6109 |
| 40960 | 12.472 | 12.3725–12.5715 | 12.538 | 12.4343–12.6417 |
| 81920 | 12.4689 | 12.3986–12.5392 | 12.5196 | 12.4464–12.5929 |
| 163840 | 12.4582 | 12.4086–12.5079 | 12.5054 | 12.4537–12.5571 |
| 327680 | 12.4808 | 12.4457–12.516 | 12.5312 | 12.4945–12.5678 |
| 655360 | 12.5039 | 12.4791–12.5288 | 12.5525 | 12.5266–12.5784 |
| 1310720 | 12.4976 | 12.4801–12.5152 | 12.5442 | 12.5259–12.5625 |

为了应用通用蒙特卡洛算法实现，我们需要创建一个派生自 MCPayoff 的类，该类使用行权边界的成员函数 apply() 计算每条路径上的收益。这实现为

```cpp
template<class exerciseBoundary>
class LSExerciseStrategy : public MCPayoff
```

实例化

```cpp
LSExerciseStrategy<LongstaffSchwartzExerciseBoundary>
exercise_strategy(boundary);
```

提供了 MCPayoff，使我们能够像之前一样先实例化一个 MCMapping，再实例化一个 MCGeneric 对象来执行蒙特卡洛模拟——参见清单 7.21。<sup>33</sup> 注意，如果清单 7.20 中的标志 include_put 求值为 true，则到期时间与美式看跌期权相同的欧式看跌期权的价格（在每个潜在提前行权时刻）会作为基函数之一包含在内。可以预期，这会改善行权边界的回归拟合，因为如果忽略后续中间行权的价值，欧式看跌期权的价格可以作为……的代理

<sup>33</sup> 包含清单 7.20 和 7.21 的完整可运行代码在网站的 LSMC.cpp 中给出。为进一步说明，网站上的 LSMCpath.cpp 用更通用的 RegressionExerciseBoundary 替换了 LongstaffSchwartzExerciseBoundary。




| 路径 | MC 价格 | 95% 置信区间 | | MC 价格 | 95% 置信区间 |
|---|---|---|---|---|---|
| 102400 | 23.7961 | 23.6361 | 23.9561 | 23.785 | 23.6273 | 23.9426 |
| 204800 | 23.8334 | 23.7203 | 23.9465 | 23.843 | 23.7314 | 23.9546 |
| 409600 | 23.8937 | 23.8135 | 23.9739 | 23.8906 | 23.8115 | 23.9697 |
| 819200 | 23.8621 | 23.8054 | 23.9189 | 23.8585 | 23.8025 | 23.9144 |
| 1638400 | 23.8456 | 23.8054 | 23.8857 | 23.8395 | 23.7999 | 23.8791 |
| 3276800 | 23.829 | 23.8006 | 23.8574 | 23.8295 | 23.8015 | 23.8575 |
| 6553600 | 23.8445 | 23.8244 | 23.8646 | 23.8404 | 23.8206 | 23.8602 |
| 13107200 | 23.859 | 23.8448 | 23.8732 | 23.8596 | 23.8456 | 23.8736 |

| 路径 | MC 价格 | 95% 置信区间 | | MC 价格 | 95% 置信区间 |
|---|---|---|---|---|---|
| 102400 | 17.8089 | 17.696 | 17.9218 | 17.9196 | 17.8091 | 18.0301 |
| 204800 | 17.818 | 17.7382 | 17.8977 | 17.9389 | 17.8607 | 18.017 |
| 409600 | 17.8567 | 17.8002 | 17.9132 | 17.9679 | 17.9125 | 18.0232 |
| 819200 | 17.8272 | 17.7872 | 17.8672 | 17.9509 | 17.9117 | 17.9901 |
| 1638400 | 17.8288 | 17.8005 | 17.8571 | 17.949 | 17.9213 | 17.9767 |
| 3276800 | 17.8182 | 17.7982 | 17.8382 | 17.9456 | 17.926 | 17.9652 |
| 6553600 | 17.8266 | 17.8125 | 17.8408 | 17.953 | 17.9392 | 17.9669 |
| 13107200 | 17.8348 | 17.8248 | 17.8448 | 17.9609 | 17.9511 | 17.9707 |

表 7.6 使用 RegressionExerciseBoundary、最高次数为 2 的多项式基函数，并包含或不包含具有相同到期日的欧洲 Margrabe 期权作为基函数之一，对美国 Margrabe 期权价格进行的蒙特卡洛估计。其他输入：初始股价 100 和 105，行权因子 1.02（即行权价 = 1.02 * 100/105），连续复利利率 5%，距到期时间 2.5 年，波动率 30% 和 45%，资产动态之间的瞬时相关性 0.5，连续复利股息收益率 7% 和 2%。时间线细化：10。用于估计行权边界的“训练路径”数量：100,000。

美国看跌期权的“持续价值”。数值实验证实了这一点：对于足够大的模拟次数，表 7.5 显示，当欧洲看跌期权作为基函数之一包含在内时，美国看跌期权的蒙特卡洛价格显著更高。

一般来说，将期权价格（在可获得解析解时）作为不提前行权的期权价格，包含在持续价值回归的基函数之一中是有意义的。网站上的 LSMCMargrabe.cpp 为此实现了交换一种（有风险）资产为另一种资产的期权——相对于普通美国看跌期权的情况，所有变化都在于收益规范和一组不同的基函数，其中包括欧洲 Margrabe 期权的解析解价格。表 7.6 显示了一些示例性数值结果。应当注意，在两种资产股息为零的情况下，适用类似于 Merton (1973b) 的结果，即提前行权期权从来不是最优的。在此情况下，使用蒙特卡洛获得的期权价格下界低于欧洲期权价格的事实，反映了使用行权边界回归估计所得行权策略的次优性。将行权时获得资产的连续复利股息收益率设为 7%，将行权时放弃资产的股息收益率设为 2%，会产生显著的提前行权溢价，并且当使用欧洲期权价格作为基函数之一时，蒙特卡洛价格会有显著改善，如表 7.6 所示。

## 7.8 准随机蒙特卡洛

回顾积分问题 (7.7) 的表述，蒙特卡洛方法通过以下方式对其进行近似：

```
\int_{[0,1]^d} f(x) dx \approx \frac{1}{N} \sum_{i=1}^N f(u_i), \quad u_i \in [0,1]^d \quad (7.76)
```

对于伪随机蒙特卡洛，^{34} u_i 表示从单位超立方体上的均匀分布中独立抽取的样本，我们已经看到伪随机蒙特卡洛估计的收敛速度为 O(N^{-1/2})。准随机蒙特卡洛试图通过一组确定性选择的 u_i 序列来改进这种收敛，该序列填充单位超立方体的方式比随机或伪随机序列“更均匀”（含义将在后面明确）。这可以使收敛速度加快到近乎 O(N^{-1})——这里正是与第 7.6 节中讨论的方差缩减技术的区别所在，后者仅影响 O(N^{-1/2}) 收敛中的隐式常数。

需要注意的是，准随机蒙特卡洛明确依赖于问题维度。在伪随机蒙特卡洛中，一个单变量随机数生成器足以生成 (7.76) 中的所有 u_i，无论维度 d 如何，因为随机向量 u_i 的所有分量都是独立随机变量，而伪随机生成器模拟独立随机抽取。另一方面，在准随机蒙特卡洛中，准随机序列中两个连续元素并不独立。因此，必须区分构成单个随机向量 u_i 的随机变量集（用于生成模拟 f(u_i) 的一个实现）和为了计算 (7.76) 中的蒙特卡洛估计而抽取 N 次的随机向量 u_i 的连续实现；维度 d 的

34 “伪随机”一词与“随机”相对，承认计算机上的随机数生成器仍然是确定性算法，但它们产生的数字序列在统计上与随机序列无法区分。

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_268_0.png)

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_268_1.png)

$u_i$ 是准随机序列所需的维度，而 $N$ 是序列的长度。

例如，假设需要生成在 100 个时间步长处观察到的 1,000 条几何布朗运动路径，因此 $N$ 为 1,000，$d$ 为 100。在伪随机蒙特卡洛中，可以生成 100,000（即 \(N \times d\)）个独立均匀随机变量，将其转换为独立的正态分布布朗运动增量，然后分组（每组 100 个）以生成 1,000 条路径。在准随机蒙特卡洛中，必须生成一个由 1,000 个维度为 100 的准随机变量组成的序列，即每条路径一个——使用 100,000 个维度为 1 的准随机变量会导致错误结果。由于准随机方法的收敛速度在高维下往往会恶化，建议尽可能保持维度 $d$ 较低，例如在必要且可能时使用预测/校正方法。

### 7.8.1 生成准随机序列

关于准随机序列（也称为低差异序列）有大量文献，其基本理论在此只能大致概述。如需更深入的探讨，Glasserman (2004) 是一个良好的起点，他引用 Niederreiter (1992) 作为严格的理论背景。

在仅一维的情况下，生成一个尽可能均匀地覆盖单位区间的序列似乎是平凡的——给定 $N$ 个点，只需创建间距为 $1/(N+1)$ 的点网格。即使在二维中，情况也不再那么简单。考虑图 7.4：九个点在单位正方形中均匀网格分布，但在每个轴上，点之间仍有长度为 1/4 的空白区域，并且从二维来看，存在大量不含任何点的大矩形，如图中所示。如果点按图 7.5 所示移位，这些空白区域将减少，无论是从二维矩形还是一维投影来看。

在更高维度中，点网格会变得更加成问题。此外，在网格中，总点数 $N$ 必须预先指定，而通过添加点来细化网格在计算上变得非常昂贵。假设我们在每个 $d$ 个维度中间距为 $1/2^{k+1}$ 的网格上有点，即一个包含 $2^{kd}$ 个点的网格。通过在每个维度的间隙中添加点来细化网格需要 $2^{(k+1)d} - 2^{kd}$ 个额外点——这在 $d$ 中是指数级的，并且在 $k$ 中增长非常快。另一方面，对于适当选择的准随机序列，在细化时保持均匀性所需的额外点要少得多。

准随机序列中偏离均匀性的程度由差异度量——因此也称为低差异序列。这些序列相对于 $[0, 1]^d$ 的（勒贝格可测）子集集合 $\mathcal{A}$ 进行定义，序列 $\{u_1, ..., u_N\}, u_i \in [0, 1]^d$ 的差异度量由

$$D(u_1, ..., u_N; \mathcal{A}) = \sup_{A \in \mathcal{A}} \left| \frac{\#\{u_i \in A\}}{N} - \text{vol}(A) \right| \tag{7.77}$$

给出，其中 $\#\{u_i \in A\}$ 表示包含在 $A \in \mathcal{A}$ 中的 $u_i$ 的数量，$\text{vol}(A)$ 是 $A$ 的体积（测度）。如 Glasserman (2004) 所指出，差异度量是使用点 $u_1, ..., u_N$ 对 $A$ 的指示函数进行积分时的误差上确界。当 $\mathcal{A}$ 是 $[0, 1]^d$ 中形式为

$$\prod_{j=1}^d [s_j, t_j), \quad 0 \le s_j < t_j \le 1 \tag{7.78}$$

的所有矩形的集合时，得到普通（也称为极端）差异度量。

当 $\mathcal{A}$ 是所有矩形

$$\prod_{j=1}^d [0, s_j), \quad 0 < s_j \le 1 \tag{7.79}$$

的集合时，人们谈论的是星差异度量 $D^*(u_1, ..., u_N; \mathcal{A})$，这是一个稍弱的概念。Glasserman (2004) 引用 Niederreiter (1992) 的话说，“普遍认为”在维度 $d \ge 2$ 中，星差异度量存在下界，即任何可能的序列 $u_1, ..., u_N$ 都将满足

$$D^*(u_1, ..., u_N) \ge c_d \frac{(\ln N)^{d-1}}{N} \tag{7.80}$$

并且任何序列 $u_1, u_2, ...$ 的前 $n$ 个元素都将满足

$$D^*(u_1, ..., u_n) \ge c'_d \frac{(\ln n)^d}{n} \tag{7.81}$$

其中 $c_d, c'_d$ 是仅依赖于维度 $d$ 的常数。由于存在已知



达到第二个下界的序列，只有这类序列通常被称为“低差异”。从差异是对指示函数积分误差的上确界这一意义上说，(7.81) 表示一个收敛阶。正如 Glasserman 指出的，对数项可以被吸收到 $n$ 的任何幂中，因此该阶变为 $O(1/n^c)$，对所有 $c > 0$ 成立。

存在多种这样的低差异序列的显式构造，但在金融应用中，主要关注 Sobol’ (1967) 序列。其原因在于 Niederreiter (1987) 定义的 $(t, m, d)$-网和 $(t, d)$-序列的背景，这是描述低差异序列性质的一种有用方式。考虑形式为

$$\prod_{i=1}^d \lceil \frac{a_i}{b^{j_i}}, \frac{a_i+1}{b^{j_i}} \rceil, \quad (7.82)$$

的 $[0, 1]^d$ 的子集，其中 $b \ge 2$ 为整数，$j_i \in \{0, 1, ..\}$，$a_i \in \{0, 1, ..., b^{j_i} - 1\}$。

这被称为 $b$ 进制盒，也称为以 $b$ 为底的 *初等区间*。对于整数 $0 \le t \le m$，以 $b$ 为底的 $(t, m, d)$-网定义为 $[0, 1)^d$ 中的 $b^m$ 个点的集合，使得每个体积为 $b^{t-m}$ 的 $b$ 进制盒中恰好有 $b^t$ 个点。因此，落在每个盒中的点的比例 $b^t/b^m$ 等于该盒的体积。以 $b$ 为底的 $(t, d)$-序列是 $[0, 1)^d$ 中点的序列 $u_1, u_2, ...$，使得对于所有 $m > t$，每个片段 $\{u_i : jb^m < i \le (j+1)b^m\}$，$j = 0, 1, ...$，都是以 $b$ 为底的 $(t, m, d)$-网。

参数 $t$ 描述了网/序列的均匀性，因为 $t$ 给出了组成 $[0, 1)^d$ 的 $b$ 进制盒的大小，这些盒中将恰好包含正确数量的点——对于这些盒内的均匀性没有任何说明。较小的 $t$ 意味着较小的盒子，因此，通俗地说，是在 $[0, 1)^d$ 的更细分区上的均匀性。注意，(7.82) 意味着构成分区的矩形可以是任何形状，从正方形到狭长的条带。此外，以 $b$ 为底的 $(t, m, d)$-网和 $(t, d)$-序列描述了 $b^m$ 个点集合的均匀性，因此较大的 $b$ 意味着为了使均匀性性质成立，需要更多的点。因此，在其他条件相同的情况下，人们会倾向于选择较小的底数 $b$。

综合考虑 $t$ 和 $b$ 以及构建低差异序列的计算效率，人们倾向于选择 Sobol’ (1967) 序列，而不是例如 Faure (1982) 的序列。Sobol’ 序列是对所有 $d$ 以 2 为底的 $(t, d)$-序列，其中 $t$ 取决于 $d$。虽然 Faure 序列改进了后者，即对所有 $d$ 都有 $t = 0$，但它们要求底数至少与 $d$ 一样大，这在金融应用中常需要的大维度下变得难以处理。此外，底数 2 具有计算优势，即 Sobol’ 序列可以使用快速的位级操作生成。

### 7.8.2 Sobol' 序列构造

记 \( u_i \in [0, 1)^d \) 为 $d$ 维 Sobol' 序列中的第 $i$ 个点。$d$ 维向量 $u_i$ 的第 $j$ 个分量 $u_{ij}$ 由

```
u_{ij} = i_1 v_{1,j} \oplus i_2 v_{2,j} \oplus \cdots \tag{7.83}
```

给出，其中 \(\oplus\) 是按位异或运算符，$i_k$ 是 $i$ 的第 $k$ 个二进制位，即

```
i = \sum_k i_k 2^{k-1}
```

是 $i$ 的二进制表示。The \( v_{kj} \) 称为方向数，由

```
v_{kj} := \frac{m_{kj}}{2^k} \tag{7.84}
```

```
m_{kj} := 2a_{1,j}m_{k-1,j} \oplus 2^2 a_{2,j}m_{k-2,j} \oplus \cdots \oplus 2^{s_j-1}a_{s_j-1,j}m_{k-s_j+1,j} \oplus 2^{s_j}m_{k-s_j,j} \oplus m_{k-s_j,j} \tag{7.85}
```

给出，其中 \( a_{hj} \) 为 0 或 1，并满足

```
x^{s_j} + a_{1,j} x^{s_j-1} + a_{2,j} x^{s_j-2} + \cdots + a_{s_j-1,j} x + 1 \tag{7.86}
```

是原始多项式，即不可约（不能分解）且多项式整除 $x^p + 1$ 的最小 $p$ 为 $p = 2^d - 1$。为了得到 Sobol' 序列，初始值 \( m_{1,j}, m_{2,j}, \dots, m_{s_j,j} \) 可以任意选择，前提是每个 \( m_{k,j}, 1 \le k \le s_j \)，都是奇数且小于 \( 2^k \)。

Sobol' 序列的质量在很大程度上取决于用于生成它的方向数的选择。Joe and Kuo (2008) 指出，Sobol' (1967) 给出的 Sobol' 序列误差界表明应按度数递增的顺序使用原始多项式，并且除了 Sobol' 点第一维的特殊情况（其中所有 \( m_{k,1} \) 都为 1）之外，Joe and Kuo (2008) 从第 2 维开始为每个维度分配一个原始多项式。因此，他们使用所有度数不超过 13 的原始多项式得到一个维度为 11111 的 Sobol' 序列，使用所有度数不超过 18 的原始多项式得到一个维度为 21201 的 Sobol' 序列。随后，他们寻求为初始化递归 (7.85) 所需的 \( m_{kj} \) 的前 \( s_j \) 个值获得“良好”值，特别是对于高维 Sobol' 序列。“良好”可能表现为 \((t, d)\)-序列的较小 \( t \)（表示更高的均匀性），但在高维中，Sobol' 序列的 \( t \) 无法实际确定。相反，Joe and Kuo (2008) 采用迭代方法，即给定维度 \( d-1 \) 的 Sobol' 序列的方向数后，他们选择维度 \( d \) 的数值，以最小化序列中前 \( 2^m \) 个点在维度 \( (j, d), 1 \le j \le d \) 上的二维投影的加权最大 \( t \) 值，其中较高维度 \( j \) 由任意因子 \( 0.9999^{j-1} \) 降低权重，$m$ 在 1 到 31 之间变化。对搜索准则做了进一步调整，以考虑到 \( b^{-m} \) 是 \((t, m, d)\)-网定义中 \( b \) 进制盒的体积，从而考虑了较小 \( t \)（每个盒所需的点更少）和较大 \( m-t \)（涉及较小盒子的更细分区）之间的权衡。由于可能的方向数集合数量随维度 \( d \) 指数增长，通过全搜索优化搜索准则很快变得不可行，Joe and Kuo (2008) 通过在维度高于 19 时仅考虑若干随机生成的方向数集合来处理这一问题（对于 \( d \le 19 \)，他们基于方向数集合的全枚举进行优化）。

因此，Joe and Kuo 在寻找“最优”方向数的过程中做出了许多妥协，最显著的是将搜索准则限制在二维投影的 \( t \) 值上。然而，这些方向数看起来是目前可用的最佳方向数。关于他们对二维投影的关注，他们指出：“在某些应用中，往往是低维投影很重要。”在定量金融的许多（可能是大多数）问题中，被积函数似乎主要取决于少数几个变量，或者可以很好地近似为一系列函数之和，每个函数每次只取决于少数几个变量。Joe and Kuo 的优化偏好初始维度（通过从维度 \( d-1 \) 迭代到 \( d \)，并在搜索准则中为较高维度 \( j \) 分配较低权重 \( 0.9999^{j-1} \)），但尽管如此，使用他们方向数生成的 Sobol' 序列的质量在高维下似乎并没有显著下降，这与以前广泛使用的 Sobol' 序列不同。因此，Jäckel (2002) 等作者倡导的方法，即使用主导维度来处理问题的“最重要”组件，例如通过布朗桥技术模拟扩散，不再能带来（高维）准随机蒙特卡洛价格收敛的如此显著改进——以至于改进可能不再值得计算工作。35

### 7.8.3 准随机蒙特卡洛的实现

The quasi-random sequence generator class Sobol in QFQuasiRandom.hpp 是实现 (7.83)-(7.85) 的 C++ 代码的封装器，该代码从 Joe and Kuo (2008) 在其网站上提供的代码修改并略作优化而来。36 构造函数

```
Sobol(int dimension, size_t maximum_number_of_points,
const char* direction_number_file)
```

以维度 $d$、序列所需的最大点数以及包含初始方向数的文本文件名作为参数。最后一个参数默认为“new-joe-kuo-6.21201.dat”，同样由 Joe and Kuo 提供，包含最多 21201 个维度的方向数。成员函数

```
Array<double,1>& random()
```



```cpp
/* set up timeline - N is the number of time steps,
   mat is the maturity of the option */
Array<double,1> T(N+1);
firstIndex idx;
double t = dt;
double dt = mat/N;
T = idx*dt;
// set up first asset - volatility level is sgm on both factors
Array<double,1> sgm1(2);
sgm1 = sgm;
ConstVol vol(sgm1);
BlackScholesAsset stock(vol,S,0.03);
// vector containing underlying assets
std::vector<const BlackScholesAsset*> underlying;
underlying.push_back(&stock);
// term structure of interest rates
FlatTermStructure ts(r,0.0,mat*10.0);
// set up second asset
Array<double,1> sgm2(2);
sgm2 = 0.1, 0.4;
ConstVol vol2(sgm2);
BlackScholesAsset stock2(vol2,S,0.04);
underlying.push_back(&stock2);
// closed form price via formula implemented as member function
// of BlackScholesAsset - K/S is strike factor */
double margrabe_price = stock.Margrabe(stock2,mat,K/S);
cout << "Closed form Margrabe option: " << margrabe_price;
```

清单 7.22：用于基准准随机蒙特卡洛模拟的 Margrabe 期权封闭式解

返回序列中的下一个点，而 `void reset()` 将序列生成器的状态重置到开头。

在定量金融的典型蒙特卡洛模拟中，每次抽取都涉及若干（例如 $n$）个独立的、可能是多维的（例如 $j$ 维）随机变量。因此所需 Sobol' 序列的维度为 $j \times n$，将 $(j \times n)$ 维的 Sobol 点重新排列为 $j \times n$ 二维 `Array<double,2>` 可能很方便。对于“原始” Sobol' 点，这是由类 SobolArray 完成的，其构造函数为

```cpp
SobolArray(int rows, int cols,
   size_t maximum_number_of_points,
   const char* direction_number_file)
```

其中成员函数 `Array<double,2>& random()` 返回序列中的下一个元素。类 `SobolArrayNormal` 的实例以相同的方式构造，区别在于 `random()` 返回一个对 `Array<double,2>` 的引用，其中所有数字都通过应用标准正态分布累积分布函数的逆函数进行了变换，因此在乘以时间步长的平方根 \(\sqrt{\Delta t}\) 之后，这个 $(j \times n)$ `Array` 可用于生成 $j$ 维布朗运动的 $n$ 个增量。

```cpp
// setup MBinaries
Array<int,2> xS(1,1);
xS = 1;
Array<int,2> mindex(2,2);
mindex = 0, 1,
     N, N;
Array<double,1> malpha(2);
malpha = 1.0, 0.0;
Array<double,2> mA(1,2);
mA = 1.0, -1.0;
Array<double,1> ma(1);
ma = K/S;
MBinaries M(underlying,ts,T,T,index,malpha,xS,mA,ma);
double MPrice = M.price();
Array<double,1> malpha2(2);
malpha2 = 0.0, 1.0;
MBinaries M2(underlying,ts,T,T,index,malpha2,xS,mA,ma);
cout << "MBinaries price of Margrabe option: "
     << MPrice-K/S+M2.price() << endl;
```

清单 7.23：为基准准随机蒙特卡洛模拟设置 Margrabe 期权的 M-二进制

清单 7.22–7.24 演示了如何在具有 $N$ 个时间步的两因子 Black/Scholes 模型中使用准随机蒙特卡洛方法对 Margrabe 期权（即交换一种资产为另一种资产的期权，参见定理 4.7）进行定价，并将结果与封闭式解进行比较。37 多个时间步仅用于演示目的，因为对于欧洲期权，单个时间步就足够了。请注意，准随机蒙特卡洛设置本质上与伪随机设置相同，38 唯一的区别在于一个

```cpp
RandomArray<ranlib::NormalUnit<double>, double>
```

被 SobolArrayNormal 的实例替换，并且在准随机模拟中，蒙特卡洛估计的标准差（由 `MCGatherer::stddev()` 提供）不能提供有意义的误差估计。

37 本示例的完整可运行代码在网站上的文件 QRMargrabeExampleReduced.cpp 中给出。
38 该期权的准随机和伪随机蒙特卡洛均在网站上的文件 QRMargrabeExample.cpp 中实现。

### 7.8.4 随机化准随机蒙特卡洛

仅通过准随机方法很难获得有意义的误差估计，但绕过此问题的一种特别简单的方法是

```cpp
//---- Margrabe option price by quasi-random Monte Carlo ----
// quasi-random number generator
SobolArrayNormal sobol(2,N,maxpaths);
// asset price process
GeometricBrownianMotion gbm(underlying);
// create MCpayoffList from MBinaries
boost::shared_ptr<MCBinaryPayoff> Mpayoff = M.get_payoff();
boost::shared_ptr<MCBinaryPayoff> M2payoff = M2.get_payoff();
MCPayoffList mcpayofflist;
mcpayofflist.push_back(Mpayoff);
mcpayofflist.push_back(M2payoff);
cout << "Strike coefficient: " << K/S << endl;
/* MCMapping to map random numbers to asset price realisations
to discounted payoffs */
MCMapping<GeometricBrownianMotion,Array<double,2> >
mc_mapping(mcpayofflist,gbm,ts,numeraire_index);
// mapping function
boost::function<double (Array<double,2>)> func =
boost::bind(&MCMapping<GeometricBrownianMotion,
Array<double,2> >::mapping,mc_mapping,_1);
// generic Monte Carlo algorithm object
MCGeneric<Array<double,2>,double,SobolArrayNormal>
mc_QR(func,sobol());
MCGather<double> mcgathererQR;
/* run quasi-random Monte Carlo simulation and compare to
closed form value */
unsigned long n = minpaths;
cout << "Minimum number of paths: " << minpaths
<< " \nMaximum number of paths: " << maxpaths << endl;
cout << "Margrabe option\nPaths,Closed form value,";
cout << "QR MC value\n";
double GFprice = margrabe.price();
while (n<maxpaths) {
cout << mcgathererQR.number_of_simulations() << ','
<< GFprice << ',';
// simulate
mc_QR.simulate(mcgathererQR,n);
// output Monte Carlo result
cout << mcgathererQR.mean() << ','
<< endl;
n = mcgathererQR.number_of_simulations(); }
```

清单 7.24：通过准随机蒙特卡洛模拟对 Margrabe 期权进行定价

```cpp
template <class price_process,
          class random_variable,
          class QR_generator>
class RandomSQRMCMapping {
private:
  MCMapping<price_process,random_variable> mc_mapping;
  QR_generator& QRgen;
public:
  //// Constructor.
  inline RandomSQRMCMapping(QR_generator& QRgen,
                            MCPayoff& xpayoff,
                            price_process& xprocess,
                            const TermStructure& xts,
                            int numeraire_index = -1)
    : mc_mapping(xpayoff,xprocess,xts,numeraire_index) { };
  /** Choose the numeraire asset for the equivalence martingale measure
   under which the simulation is carried out. */
  inline bool set_numeraire_index(int numeraire_index) {
    return mc_mapping.set_numeraire_index(numeraire_index); }
  /** The function maps a realisation of the shift to the index of
   the corresponding quasi-random variable x to a discounted payoff. */
  double mapping(random_variable& x) const;
  /** The function mapping a realisation of the shift to the (often
   multidimensional) quasi-random variable x to multiple discounted
   payoffs. */
  Array<double,1> mappingArray(random_variable& x);
};
```

清单 7.25：随机化准随机蒙特卡洛模拟的类模板

即对一组准随机模拟运行进行（伪随机意义上的）随机化$^{39}$。随机化准随机序列的一种简单方法是：用同一随机量 $v$ 移动序列中的每个点，$v$ 在 $[0, 1]^d$ 上均匀分布。大于 1 的坐标值通过模 1 运算“折叠”，即如果 $u_t^{(j)}$ 是原始序列中第 $i$ 个元素的第 $j$ 个坐标，则其随机化对应物 $\hat{u}_t^{(j)}$ 由以下公式给出

\(\hat{u}_t^{(j)} = (u_t^{(j)} + v^{(j)}) \mod 1\) (7.90)

其中 $v^{(j)}$ 是 $v$ 的第 $j$ 个坐标。因此，通过反复抽取 $v$，我们可以生成原始序列的任意多个随机化版本。

从实现角度来看，我们现在有准随机蒙特卡洛（使用序列 $\hat{u}$ 的模拟）嵌套在伪随机蒙特卡洛（反复抽取 $v$）之内，并且蒙特卡洛估计的有意义的标准差（现在是对每个 $\hat{u}$ 的不同准随机蒙特卡洛估计的平均值）可以在外层循环级别获得。





```cpp
template <class price_process,
          class random_variable>
double
RandomShiftQMCMapping<price_process, random_variable, QR_generator>::
mapping(random_variable x)
{
  size_t i;
  double result = 0.0;
  QRgen.reset();
  for (i = 0; i < QRgen.number_of_points(); i++)
    result += mc_mapping(mapping(QRgen.random(x));
  return result / QRgen.number_of_points();
}
```

### 列表 7.26：将给定随机偏移映射为准随机蒙特卡洛估计

实现外层循环不需要新代码——这只是一个通用的蒙特卡洛算法，可以通过以下方式实例化：

```cpp
MCGeneric<Array<double,2>, double, RandomArray<ranlib::Uniform<double>,double>> randomQMC(QRfunc, unigen); (7.91)
```

其中 unigen 是具有成员函数 random() 的 RandomArray<ranlib::Uniform<double>,double>，该函数返回适当大小的 Array<double,2>& —— 与之前的 SobolArray 一样，约定是当蒙特卡洛模拟的每次抽取需要 j 维的 n 个独立点时，使用 (j x n) Array，例如 j 维随机过程的 n 个时间步。运行

```cpp
randomQMC.simulate(mcgathererQRan, 32); (7.92)
```

在 MCGatherer mcgathererQRan 上运行，然后由 mcgathererQRan.stddev() 返回蒙特卡洛估计量 mcgathererQRan.mean() 的合理有意义的标准差。

内层准随机模拟循环包含在仿函数 boost::function<double (Array<double,2>)> QRfunc (7.93) 中。

```cpp
QRfunc =
boost::bind(&RandomShiftQMCMapping<GeometricBrownianMotion,
                                      Array<double,2>, SobolArrayNormal>::mapping,
                                      &QR_mapping, _1);
```

我们需要模板类 RandomShiftQMCMapping<GeometricBrownianMotion, Array<double,2>, SobolArrayNormal> 的一个实例 QR mapping (7.94)。

该类模板的公共接口镜像 MCMapping（参见列表 7.5），它将随机偏移 v 的一个实现映射为折现预期收益的准随机估计。RandomShiftQMCMapping 的构造函数

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_278_0.png)

### 图 7.6：蒙特卡洛 Margrabe 期权价格估计的置信区间收敛，对数/对数尺度，准随机情况添加了趋势线。

（在列表 7.25 中给出）从表示收益、标的资产的价格过程、利率期限结构以及与模拟所依据的鞅测度相关的计价资产指数的对象中创建适当的 MCMapping。成员函数 mapping()（在列表 7.26 中给出）以及类似地 mappingArray()（用于多个收益）通过重载成员函数 random()，例如 SobolArrayNormal，计算给定准随机序列生成器偏移的准随机估计，例如

```cpp
Array<double,2>& SobolArrayNormal::random(Array<double,2>& shift)
```

列表 7.27 给出了在双因子 Black/Scholes 模型中使用随机化准随机蒙特卡洛对 Margrabe 期权进行定价的示例——这是列表 7.24 的“随机化”版本。完整的可运行代码在网站上的 QRMargrabeExample.cpp 中给出。该示例程序将伪随机蒙特卡洛（带有和不带有反向采样）与随机化准随机蒙特卡洛进行比较。图 7.6 绘制了三种情况下置信区间的收敛情况——请注意，准随机采样提高了收敛速度，而反向采样降低了初始误差水平，但收敛速率与“普通”蒙特卡洛的相同 O(N^-2) 速率。

随机化允许我们将控制变量与准随机采样相结合——这在网站上的 QRCVTest.cpp 文件中实现，用于算术平均值看涨期权的情况。请注意，使用基于模板的通用蒙特卡洛算法实现

```cpp
// Margrabe option price by randomised quasi-random Monte Carlo
// asset price process
GeometricBrownianMotion gbm(underlying);
// create MCPayoffList from std::libraries
std::vector<MCPayoff*> payoffPtrs; MCPayoff * M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff1 = M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff2 = M2_get_payoff();
MCPayoffList mcpayofflist;
mcpayofflist.push_back(payoff1);
mcpayofflist.push_back(payoff2);
// For nested construction of randomised QMC using random shift
MCPayoffList mcpayofflist2(mcpayofflist);
// * generator for array of uniform random numbers to shift each coordinate
// of the Sobol points *//
RandomArray<ranlib::Uniform<double>,double> ugen(ugen,2,N);
uniform<0,1> uniform;
cout << "randomised QR MC value,95% CI lower bound," ;
cout << " 95% CI upper bound,Difference in standard errors,CI width\n";
boost::math::normal normal;
double d = math::quantile(normal,0.955);
double Fprice = math::quantile(normal);
// loop to demonstrate convergence
while (n<=maxpaths) {
// Nested construction of randomised QMC using random shift
SobolArray<ranlib::sobol<uint,N/2>> sobol;
// MC random array of uniform random numbers to a shifted quasi-random
// simulation estimate of discounted payoffs */
RandomShiftQMCMapping<GeometricBrownianMotion,Array<double,2>,
    SobolArray<Normal>>
QR_mapping(sobol,mcpayofflist,gbm,t,numeraires_index);
// mapping function
boost::function<double (Array<double,2>)> QRfuncn =
    boost::bind(RandomShiftQMCMapping<GeometricBrownianMotion,
    Array<double,2>,
    SobolArray<ranlib::sobol<uint,N/2>>>::mapping,
    &QR_mapping,_1);
// generic Monte Carlo algorithm object
MCGeneric<Array<double,2>,double,
    RandomArray<ranlib::Uniform<double>,double> >
    mcgeneric(QRfuncn,uniform,gen);
mcgeneric.simulate(gen, 64);
cout << mcgeneric.mean() << "," ;
cout << mcgeneric.mean()-d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()+d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()-0.5*Fprice/mcgeneric.stddev() << "," ;
n += 2; }
```

### 列表 7.27：通过随机化准随机蒙特卡洛模拟对 Margrabe 期权进行定价

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_280_0.png)

### 图 7.7：带有和不带有控制变量（CV）的蒙特卡洛 Margrabe 期权价格估计的置信区间收敛，对数/对数尺度，准随机（QR）情况添加了趋势线。

（即 MCGeneric 和 MCGatherer），将控制变量与准随机采样相结合不需要新代码。图 7.7 比较了使用控制变量、准随机采样以及两者结合所实现的方差减少。三种情况中的路径数均经过归一化，以保持每种情况下收益函数的评估次数相同。最初，带有控制变量的伪随机蒙特卡洛比准随机蒙特卡洛更准确，即使后者也使用了控制变量。这是因为控制变量仅在随机化层面有效，而不是在内层准随机循环层面有效，且随机化仅使用有限数量的抽取（此处为 64）。然而，随着准随机采样提供更好的收敛性，其准确性最终会超过带有控制变量的伪随机采样。当结合准随机采样和控制变量时，控制变量对方差减少的贡献会随着准随机点数的增加而减少。可能会达到适得其反的程度，因为控制变量需要额外评估收益函数，因此在我们的归一化比较中，不带控制变量的准随机点数是带控制变量情况的两倍。

# Heath/Jarrow/Morton 模型

在连续时间中对利率期限结构的随机演化进行建模，最初基于“经济均衡”方法，始于 Vasicek (1977) 的开创性论文。在该模型中，连续复利利率服从正态分布，因此可能以正概率变为负值。随后，Cox、Ingersoll 和 Ross (1985) 的模型保证了非负利率。然而，在这两种情况下，初始利率期限结构都是模型的输出而非输入，这使得难以将模型与市场上当前观察到的期限结构相匹配，从而严重限制了模型的实际用途。Hull 和 White (1990) 扩展了 Vasicek 模型，通过校准时间依赖的漂移项，允许对当前期限结构进行精确拟合。在这些论文中，直接建模的量是连续复利短期利率。¹ 通过对连续复利短期利率假设不同的动态，许多作者提出了各种其他所谓的 *短利率模型*，包括 Brennan 和 Schwartz (1977)、Black 和 Karasinski (1991) 以及 Chan、Karolyi、Longstaff 和 Sanders (1992)。

超越短利率建模，Heath、Jarrow 和 Morton (1992) 开发了一个 *模型框架*，用于整个期限结构的随机演化，以所有期限的即期远期利率形式指定。² 在温和的技术条件下，可以证明所有无套利扩散式期限结构模型都是通用 Heath/Jarrow/Morton (HJM) 框架的特例。³ Vasicek (1977) 和 Hull 和 White (1990) 的模型可以被视为单因子高斯/马尔可夫 HJM 模型——“高斯”是因为这些模型中的连续复利利率形成正态（高斯）分布，单因子“马尔可夫”是因为期限结构动态在单个“因子”上是马尔可夫的。Cox、Ingersoll 和 Ross (1985) 的模型也是一个单因子马尔可夫 HJM 模型，具有非中心卡方分布的短利率。Brennan 和 Schwartz (1977)、Black 和 Karasinski 的不太易处理的短利率模型

- 1. 参见第 2 章定义 2.4。
- 2. 即根据第 2 章定义 2.9 对利率期限结构的表示。
- 3. HJM 方法可以扩展到无违约利率的跳跃扩散动态（参见例如 Chiarella 和 Nikitopoulos (2003)），以及可违约利率期限结构的建模（参见例如 Schönbucher (2003) 和 Chiarella、Schlögl 和 Nikitopoulos (2007)）。



(1991) 和 Chan, Karolyi, Longstaff and Sanders (1992) 也必须遵守 HJM 框架的无套利条件——隐含地，因为这些模型中的远期利率动态没有闭式解。在本章中，在介绍一般 HJM 设置后，我们将考虑最易处理子集（即多因素 Gauss/Markov HJM 期限结构模型，其中 Vasicek (1977) 和 Hull and White (1990) 是单因素特例）中或有索赔的闭式和蒙特卡洛定价。

## 8.1 The model framework

Assumption 8.1 For every given \(T \le T^*\), the dynamics of the instantaneous forward rate \(f(t, T)\) are given by

```
\(f(t, T) = f(0, T) + \int_0^t \alpha(u, T) du + \int_0^t \sigma(u, T) dW(u) \quad \forall t \in [0, T]\) (8.1)
```

Assumption 8.2 For any maturity \(T\), \(\alpha(\cdot, T)\) and \(\sigma(\cdot, T)\) follow adapted processes, such that

```
\(\int_0^T |\alpha(u, T)| du + \int_0^T |\sigma(u, T)|^2 du < \infty \quad \mathbf{P}\text{-}a.s.\) (8.2)
```

Note that \(\sigma(u, T)\) and \(W\) are, in general, vector-valued and \(\sigma(u, T) dW(u)\) is to be interpreted as a sum product.

Since the zero coupon bond price \(B(t, T)\) can be written as

```
\(\begin{aligned} B(t, T) &= \exp \left\{ - \int_t^T f(t, u) du \right\} \\ &= \exp \left\{ - \int_t^T f(0, s) ds - \int_t^T \int_0^t \alpha(u, s) du ds \right. \\ &\quad \left. + \int_t^T \int_0^t \sigma(u, s) dW(u) ds \right\} \\ &= \frac{B(0, T)}{B(0, t)} \exp \left\{ - \int_t^T \int_0^t \alpha(u, s) du ds + \int_t^T \int_0^t \sigma(u, s) dW(u) ds \right\}, \end{aligned}\) (8.3)
```

the resulting bond price dynamics are

```
\(\begin{aligned} dB(t, T) = B(t, T) \bigg( &f(0, t) dt + \int_0^t \alpha(u, t) du dt - \int_0^t \sigma(u, t) dW(u) dt \\ &- \int_t^T \alpha(t, s) ds dt - \int_t^T \sigma(t, s) ds dW(t) + \frac{1}{2} \left( \int_t^T \sigma(t, s) ds \right)^2 dt \bigg) \end{aligned}\)
```

so we can write

```
\(dB(t, T) = B(t, T)(\mu(t, T) dt + b(t, T) dW(t))\) (8.4)
```

where \(\mu\) and \(b\) are given by the following formulae

\(\mu(t, T) = f(t, t) - \alpha^*(t, T) + \frac{1}{2}[\sigma^*(t, T)]^2, \quad b(t, T) = -\sigma^*(t, T) \quad (8.5)\)

and for any \(t \in [0, T]\) we have

\(\alpha^*(t, T) = \int_t^T \alpha(t, u) du \quad , \quad \sigma^*(t, T) = \int_t^T \sigma(t, u) du\)

To derive the forward rate dynamics under the spot martingale measure, i.e. the equivalent martingale measure \(\mathbf{P}_\beta\) associated with the numeraire

\(\beta(t) = \exp \left\{ \int_0^t r(s) ds \right\} \quad (8.6)\)

note that the bond price dynamics must be

\(dB(t, T) = B(t, T)(r(t) dt - \sigma^*(t, T) dW_\beta(t)) \quad (8.7)\)

where \(W_\beta\) is a standard Brownian motion under \(\mathbf{P}_\beta\), and so under this measure

\(\alpha^*(t, T) = \frac{1}{2}[\sigma^*(t, T)]^2 \quad (8.8)\)

Differentiating with respect to \(T\) on either side of (8.8) yields \(\alpha(t, T)\) in terms of \(\sigma(t, \cdot)\), and so the forward rate satisfies

\(df(t, T) = \sigma(t, T)\sigma^*(t, T) dt + \sigma(t, T) dW_\beta(t) \quad (8.9)\)

The continuously compounded short rate is given by

\(r(t) = f(0, t) + \int_0^t \sigma(u, t) \sigma^*(u, t) du + \int_0^t \sigma(u, t) dW_\beta(u) \quad (8.10)\)

## 8.2 Gauss/Markov HJM

The most tractable — in the sense of ease of derivation of closed-form pricing formulas for interest rate derivatives — of the models within the HJM framework is one in which the volatility function \(\sigma(t, T)\) is specified in such a way that \(\sigma(t, T)\) is a deterministic function of process time \(t\) and maturity \(T\), and the model is *Markovian*$^4$ with respect to a limited set of state variables, say just \(r(t)\) in the one-factor case. To achieve the desired properties, set

\(b_i(t, T) = \frac{\nu_i(t)}{a_i} (e^{-a_i(T-t)} - 1) \quad \forall t \le T \le T^* \quad (8.11)\)

$^4$ A stochastic process X has the Markov property (i.e. is *Markovian*) with respect to a probability measure Q if for all \(s \le t \le T^*\) \(E_Q[h(X(t))|\mathcal{F}_s] = E_Q[h(X(t))|X(s)]\) for any (bounded Borel-measurable) function \(h : \mathbf{R} \to \mathbf{R}\) Note that, in general, this is a measure-dependent property.

for each component \( b_i \) of the bond volatility vector \( b \), some constants \( a_i \) and deterministic functions \( \nu_i(t) \).

This results in

```
\sigma_i(t, T) = -\partial_T b_i(t, T)
= \nu_i(t) e^{-a_i(T-t)}
```

for each component of the forward rate volatility function \( \sigma(t, T) \).

In the one-factor case

```
f(t, T) = f(0, T) + \int_0^t \nu(u) e^{-a(T-u)} \frac{\nu(u)}{a} (1 - e^{-a(T-u)}) du
+ \int_0^t \nu(u) e^{-a(T-u)} dW_\beta(u)
```

```
r(t) = f(t, t) = f(0, t) + \int_0^t \nu(u) e^{-a(t-u)} \frac{\nu(u)}{a} (1 - e^{-a(t-u)}) du
+ \int_0^t \nu(u) e^{-a(t-u)} dW_\beta(u)
```

So we can represent the forward rates as functions of the short rate

```
f(t, T) = e^{-a(T-t)} (r(t) - f(0, t)) + f(0, T)
+ \int_0^t \frac{\nu(u)^2}{a} \left( e^{-a(T-u)} (e^{-a(t-u)} - e^{-a(T-u)}) \right) du
```

In the multifactor case, \( W_\beta \) is a vector Brownian motion with \( d \) independent components \( W_\beta^{(i)} \). Then

```
f(t, T) = f(0, T) + \sum_{i=1}^d \int_0^t \frac{\nu_i(u)^2}{a_i} e^{-a_i(T-u)} (1 - e^{-a_i(T-u)}) du
+ \sum_{i=1}^d \int_0^t \nu_i(u) e^{-a_i(T-u)} dW_\beta^{(i)}(u)
```

Thus we need \( d \) state variables, say \( f(0, T_i) \) for \( i = 1, \dots, d \) and for any \( t \le \min_i T_i \) and \( T \ge t \) we can write \( f(t, T) \) as a linear function of the \( f(t, T_i) \). Alternatively, we can write \( f(t, T) \) as a linear combination of \( d \) independent, normally distributed state variables \( z_i(t) \):

```
f(t, T) = f(0, T) + \sum_{i=1}^d \int_0^t \frac{\nu_i(u)^2}{a_i} e^{-a_i(T-u)} (1 - e^{-a_i(T-u)}) du
+ \sum_{i=1}^d e^{-a_i T} z_i(t)
```

where

```
z_i(t) = \int_0^t \nu_i(u) e^{a_i u} dW_\beta^{(i)}(u)
\Rightarrow z_i(t) \sim^{\mathbf{P}_*} \mathcal{N}\left(0, \int_0^t \nu_i(u)^2 e^{2 a_i u} du\right)
```

### 8.2.1 Zero coupon bond prices — one-factor case

By (8.15), we have in the one-factor case

```
f(t,u) = \mathcal{A}'(t,u) + \mathcal{B}'(t,u)r(t)
```

with

```
\mathcal{A}'(t,u) = f(0,u) - e^{-a(u-t)} f(0,t)
+ \int_t^u \frac{\nu(s)^2}{a} \left( e^{-a(u-s)}(e^{a(t-s)} - e^{-a(u-s)}) \right) ds
```

```
\mathcal{B}'(t,u) = e^{-a(u-t)}
```

By (8.3) and (8.19), the zero coupon bond price is thus an exponential-affine function of the short rate:

```
B(t,T) = \mathcal{A}(t,T)e^{-\mathcal{B}(t,T)r(t)}
```

with

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T \mathcal{A}'(t,u) du \right\}
```

```
\mathcal{B}(t,T) = \int_t^T \mathcal{B}'(t,u) du
```

### 8.2.2 Zero coupon bond prices — multifactor case

Analogously we can define for the multifactor case

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T f(0,u) du \right\}
\cdot \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
= \frac{B(0,T)}{B(0,t)} \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
```

```
\mathcal{B}_i(t,T) = \int_t^T e^{-a_i u} du = \frac{1}{a_i}(e^{-a_i t} - e^{-a_i T})
```

i.e. \(B(t,T)\) is a \(d\)-dimensional vector with components \(B_i(t,T)\) and \(\mathcal{A}(t,T)\) is a scalar. To make (8.24) more explicit, one would need to make assumptions about \(\nu_i(s)\), e.g. stepwise constant.

We now have

\(B(t, T) = \mathcal{A}(t, T)e^{-B(t, T) \cdot z(t)}\) (8.26)

where \(z(t)\) is a \(d\)-dimensional random vector with

\(z_i(t) \sim^{\mathbf{P}_*} \mathcal{N}\left(0, \int_0^t \nu_i(u)^2 e^{2 a_i u} du\right)\) (8.27)

## 8.3 Option pricing in the Gaussian HJM framework

Note that the only assumption made in this section (except where explicitly stated otherwise) is that the forward rate volatility function \(\sigma(t, T)\) is deterministic. In particular, the dynamics need not be Markovian in any particular set of factors.

### 8.3.1 Pricing a European call option on a zero coupon bond

The option payoff is

\(\max(0, B(T_0, T_1) - K)\) (8.28)

where \(T_0\) is option expiry and \(T_1\) is the maturity of the underlying bond. The option price at time 0 is given by

\(C = E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} B(T_0, T_1) \mathbb{I}_{[B(T_0, T_1) > K]} \right] - E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} K \mathbb{I}_{[B(T_0, T_1) > K]} \right]\) (8.29)

We evaluate each of the expectations using a measure change. For the second expectation,

\(E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} K \mathbb{I}_{[B(T_0, T_1) > K]} \right] = E_{T_0} \left[ \frac{1}{\beta(T_0)} K \mathbb{I}_{[B(T_0, T_1) > K]} \frac{\beta(T_0) B(0, T_0)}{\beta(0) B(T_0, T_0)} \right] = B(0, T_0) K \mathbf{P}_{T_0} \{ B(T_0, T_1) > K \}\) (8.30)





对于第一个期望，

```
E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} B(T_0, T_1) \mathbb{I}_{\{B(T_0, T_1) > K\}} \right]
= B(0, T_0) E_{T_0} \left[ B(T_0, T_1) \mathbb{I}_{\{B(T_0, T_1) > K\}} \right]
= B(0, T_0) E_{T_1} \left[ B(T_0, T_1) \mathbb{I}_{\{B(T_0, T_1) > K\}} \frac{B(0, T_1) B(T_0, T_0)}{B(T_0, T_1) B(0, T_0)} \right]
= B(0, T_1) \mathbf{P}_{T_1} \{ B(T_0, T_1) > K \}
```

因此，我们通常需要 \( B(t, T_1) \) 在 \( \mathbf{P}_{T_1} \) 下的动态，其中 \( \mathbf{P}_{T_j} \) 表示时刻 \( T_j \) 的远期测度，即以 \( B(T_j) \) 作为计价货币所关联的等价鞅测度。

关于从 \( \mathbf{P}_\beta \) 进行的测度变换，

```
\frac{d\mathbf{P}_{T_1}}{d\mathbf{P}_\beta} \bigg|_{\mathcal{F}_t} = \frac{B(t, T_1) \beta(0)}{B(0, T_1) \beta(t)} \mathbf{P}_\beta\text{-a.s.}
```

\frac{B(t, T_1)}{\beta(t)} \text{ is a martingale under } \mathbf{P}_\beta, \text{ so}

```
d \frac{B(t, T_1)}{\beta(t)} = \frac{B(t, T_1)}{\beta(t)} (-\sigma^*(t, T_1) dW_\beta(t))
```

```
\Longleftrightarrow \frac{B(t, T_1)}{\beta(t)} = \frac{B(0, T_1)}{\beta(0)} \exp \left\{ - \int_0^t \sigma^*(s, T_1) dW_\beta(s) - \frac{1}{2} \int_0^t |\sigma^*(s, T_1)|^2 ds \right\}
```

因此根据吉尔萨诺夫定理

```
dW_{T_1}(t) = dW_\beta(t) + \sigma^*(t, T_1) dt
```

这意味着

```
dW_{T_k}(t) = dW_\beta(t) + \sigma^*(t, T_k) dt
= dW_{T_1}(t) + (\sigma^*(t, T_k) - \sigma^*(t, T_1)) dt
```

请注意，\(\frac{B(t, T_1)}{B(t, T_0)}\) 在 \(\mathbf{P}_{T_0}\) 下必须是一个鞅。因此

```
\frac{B(T_0, T_1)}{B(T_0, T_0)} \equiv \frac{B(0, T_1)}{B(0, T_0)} \exp \left\{ - \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0)) dW_{T_0}(u) - \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du \right\}
```

在 \(\mathbf{P}_{T_1}\) 下我们有

\(\frac{B(T_0, T_1)}{B(T_0, T_0)} = \frac{B(0, T_1)}{B(0, T_0)} \exp \left\{ - \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0)) dW_{T_1}(u) \right.\)
\(\left. + \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du \right\} \tag{8.38}\)

因此

\(\ln B(T_0, T_1) \sim^{\mathbf{P}_{T_0}} \mathcal{N} \left( \ln \frac{B(0, T_1)}{B(0, T_0)} - \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du, \right.\)
\(\left. \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du \right) \tag{8.39}\)

\(\Rightarrow \mathbf{P}_{T_0} \{ B(T_0, T_1) > K \} = N \left( \frac{ \ln \frac{B(0, T_1)}{B(0, T_0)K} - \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du }{ \sqrt{ \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du } } \right)\)

同样地

\(\mathbf{P}_{T_1} \{ B(T_0, T_1) > K \} = N \left( \frac{ \ln \frac{B(0, T_1)}{B(0, T_0)K} + \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du }{ \sqrt{ \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du } } \right)\)

这得出了Black-Scholes类型公式

\(C = B(0, T_1) N(h_1) - B(0, T_0) K N(h_2) \tag{8.40}\)
\(h_{1,2} = \frac{ \ln \frac{B(0, T_1)}{B(0, T_0)K} \pm \frac{1}{2} \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du }{ \sqrt{ \int_0^{T_0} (\sigma^*(u, T_1) - \sigma^*(u, T_0))^2 du } }\)

### 8.3.2 附息债券期权

给定期限日期时间线 \(T = \{T_0, T_1, \dots, T_N\}\)，一张票面利率为 \(k\) 的附息债券在时刻 \(T_i, 1 \le i < N\) 支付 \(c_i = (T_i - T_{i-1})k\)，在 \(T_N\) 支付 \(c_N = 1 + (T_N - T_{N-1})k\)。其在时刻 \(T_0\) 的价值由下式给出

\(V(T_0, T, k) = \sum_{i=1}^N c_i B(T_0, T_i) \tag{8.41}\)

考虑附息债券上的看涨期权，即到期时的收益为

\(\max(0, V(T_0, T, k) - K) = \max \left( 0, \sum_{i=1}^N c_i B(T_0, T_i) - K \right) \tag{8.42}\)

在一般多因子情况下，这很难定价，因为 \(V(T_0, T, k)\) 的分布在任何测度下都不明确。然而，如果将我们限制在马尔可夫单因子情况下，我们可以遵循 Jamshidian (1989) 并求解

\(\sum_{i=1}^N c_i B(T_0, T_i) = K\) (8.43)

\(\Longleftrightarrow \sum_{i=1}^N c_i A(T_0, T_i) e^{-B(T_0, T_i) \cdot r(T_0)} = K\) (8.44)

求解 \(r(T_0)\)。记该解为 \(r^*(T_0)\) 并写出

\(B^*(T_0, T_i) = \mathcal{A}(T_0, T_i) e^{-B(T_0, T_i) \cdot r^*(T_0)}\) (8.45)

那么 \(\mathbb{I}_{\{V(T_0, T, k) > K\}} = \mathbb{I}_{\{r(T_0) < r^*(T_0)\}} = \mathbb{I}_{\{B(T_0, T_i) > B^*(T_0, T_i)\}}\) 且

\(B(0, T_0) E_{T_0} \left[ \left( \sum_{i=1}^N c_i B(T_0, T_i) - K \right) \mathbb{I}_{\{r(T_0) < r^*(T_0)\}} \right]\)
\(= B(0, T_0) E_{T_0} \left[ \left( \sum_{i=1}^N c_i B(T_0, T_i) - \left( \sum_{i=1}^N c_i B^*(T_0, T_i) \right) \right) \mathbb{I}_{\{r(T_0) < r^*(T_0)\}} \right]\)
\(= \sum_{i=1}^N c_i B(0, T_0) E_{T_0} \left[ \left( B(T_0, T_i) - B^*(T_0, T_i) \right) \mathbb{I}_{B(T_0, T_i) > B^*(T_0, T_i)} \right]\) (8.46)

因为零息债券价格关于短期利率单调。因此，我们可以将附息债券期权定价为零息债券期权的投资组合。

在双因子情况下，Brigo and Mercurio (2001) 展示了如何将问题归约为一个一维积分，该积分必须数值求解（例如通过高斯-赫米特求积）。看涨期权价格由下式给出

\(B(0, T_0) E_{T_0} \left[ \left( \sum_{i=1}^N c_i B(T_0, T_i) - K \right)^+ \right]\)
\(= B(0, T_0) E_{T_0} \left[ \left( \sum_{i=1}^N c_i \mathcal{A}(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2(T_0)} - K \right)^+ \right]\)
\(= B(0, T_0) E_{T_0} \left[ E_{T_0} \left[ \left( \sum_{i=1}^N c_i \mathcal{A}(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2(T_0)} - K \right) \mathbb{I}_{\{z_2(T_0) \le z_2^*(z_1(T_0))\}} \right| z_1(T_0) \right] \right]\) (8.47)

其中 \(z_2^*(z_1(T_0))\) 是求解下式的 \(z_2^*\)

\(\sum_{i=1}^N c_i \mathcal{A}(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2^*} = K\) (8.48)

(8.47) 的内部期望可以计算为

$$ E_{T_0} \left[ \sum_{i=1}^N c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2(T_0)} \mathbb{I}_{\{z_2(T_0) \le z_2^*(z_1(T_0))\}} \bigg| z_1(T_0) \right] - K P_{T_0} \{ z_2(T_0) \le z_2^*(z_1(T_0)) | z_1(T_0) \} \quad (8.49) $$

因此，我们通常需要 \(z_i(t)\) 在某些 \(P_T\) 下的分布。将 (8.35)、(8.11) 和 (8.5) 代入 (8.18)，我们有

$$ z_i(t) = \int_0^t \nu_i(u) e^{\alpha_i u} dW_i^{(i)}(u) + \int_0^t \frac{\nu_i^2(u)}{\alpha_i} e^{\alpha_i u} (e^{-\alpha_i(T_i-u)} - 1) du, \quad (8.50) $$

因此

$$ P_{T_0} \{ z_2(T_0) \le z_2^*(z_1(T_0)) | z_1(T_0) \} = \Phi \left( \frac{z_2^*(z_1(T_0)) - \int_0^{T_0} \frac{\nu_2^2(u)}{\alpha_2} e^{\alpha_2 u} (e^{-\alpha_2(T_0-u)} - 1) du}{\sqrt{\int_0^{T_0} \nu_2^2(u) e^{2\alpha_2 u} du}} \right) \quad (8.51) $$

将高斯平移定理（即第4章的方程 (4.123)）应用于 (8.49) 的第一部分，

$$ \begin{aligned} E_{T_0} \left[ c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2(T_0)} \mathbb{I}_{\{z_2(T_0) \le z_2^*(z_1(T_0))\}} \bigg| z_1(T_0) \right] \\ = \int_{-\infty}^{z_2^*(z_1(T_0))} c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0) - B_2(T_0, T_i) z_2(T_0)} \\ \frac{1}{\sqrt{2\pi \text{Var}_{T_0}[z_2(T_0)]}} \exp \left\{ - \frac{(z_2(T_0) - E_{T_0}[z_2(T_0)])^2}{2 \text{Var}_{T_0}[z_2(T_0)]} \right\} dz_2(T_0) \\ = c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0)} \\ \exp \left\{ - E_{T_0}[z_2(T_0)] B_2(T_0, T_i) + \frac{1}{2} B_2^2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)] \right\} \\ \cdot \Phi \left( \frac{z_2^*(z_1(T_0)) - E_{T_0}[z_2(T_0)] + B_2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)]}{\sqrt{\text{Var}_{T_0}[z_2(T_0)]}} \right) \quad (8.52) \end{aligned} $$

其中

$$ E_{T_0}[z_i(T_0)] = \int_0^{T_0} \frac{\nu_i^2(u)}{\alpha_i} e^{\alpha_i u} (e^{-\alpha_i(T_0-u)} - 1) du \quad (8.53) $$

$$ \text{Var}_{T_0}[z_i(T_0)] = \int_0^{T_0} \nu_i^2(u) e^{2\alpha_i u} du \quad (8.54) $$

结合 (8.47)、(8.51) 和 (8.52)，双因子附息债券期权公式变为

B(0, T_0) E_{T_0} \left[ \left[ \sum_{i=1}^N c_i B(T_0, T_i) - K \right]^+ \right]
= B(0, T_0) E_{T_0} \left[ \sum_{i=1}^N c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0)} \right.
\left. \exp \left\{ -E_{T_0}[z_2(T_0)] B_2(T_0, T_i) + \frac{1}{2} B_2^2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)] \right\} \right.
\left. \Phi \left( \frac{z_2^*(z_1(T_0)) - E_{T_0}[z_2(T_0)] + B_2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)]}{\sqrt{\text{Var}_{T_0}[z_2(T_0)]}} \right) \right.
\left. - K \Phi \left( \frac{z_2^*(z_1(T_0)) - E_{T_0}[z_2(T_0)]}{\sqrt{\text{Var}_{T_0}[z_2(T_0)]}} \right) \right]

该式可写成一维积分

= B(0, T_0) \int_{-\infty}^{+\infty} \left( \sum_{i=1}^N c_i A(T_0, T_i) e^{-B_1(T_0, T_i) z_1(T_0)} \right.
\left. \exp \left\{ -E_{T_0}[z_2(T_0)] B_2(T_0, T_i) + \frac{1}{2} B_2^2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)] \right\} \right.
\left. \Phi \left( \frac{z_2^*(z_1(T_0)) - E_{T_0}[z_2(T_0)] + B_2(T_0, T_i) \text{Var}_{T_0}[z_2(T_0)]}{\sqrt{\text{Var}_{T_0}[z_2(T_0)]}} \right) \right.
\left. - K \Phi \left( \frac{z_2^*(z_1(T_0)) - E_{T_0}[z_2(T_0)]}{\sqrt{\text{Var}_{T_0}[z_2(T_0)]}} \right) \right)
\frac{1}{\sqrt{2\pi \text{Var}_{T_0}[z_1(T_0)]}} \exp \left\{ - \frac{(z_1(T_0) - E_{T_0}[z_1(T_0)])^2}{2 \text{Var}_{T_0}[z_1(T_0)]} \right\} dz_1(T_0) (8.55)

### 8.3.3 上限、下限和互换期权

设名义本金为1。那么，具有支付日期 \(T_i, i \in \{2, ..., n\}\) 和上限水平 \(\kappa\) 的上限在每个 \(T_i\) 支付

\((T_i - T_{i-1}) \cdot \max(0, L(T_{i-1}, T_i) - \kappa)\) in each \(T_i\) (8.56)

相应的下限支付

\((T_i - T_{i-1}) \cdot \max(0, \kappa - L(T_{i-1}, T_i))\) (8.57)



其中 \( L(T_{i-1}, T_i) \) 是单利利率（例如 LIBOR），按零息债券价格给出为

```
L(t, T_i) = \frac{1}{T_i - T_{i-1}} \left( \frac{B(t, T_{i-1})}{B(t, T_i)} - 1 \right) \quad (8.58)
```

上限的组成部分期权（caplets）可以表示为零息债券看跌期权的投资组合。请注意，在 \( T_i \) 的收益在 \( T_{i-1} \) 时已知。其在 \( T_{i-1} \) 的价值为

```
B(T_{i-1}, T_i) \cdot (T_i - T_{i-1}) \cdot \max(0, L(T_{i-1}, T_i) - \kappa)
= \frac{1}{1 + (T_i - T_{i-1})L(T_{i-1}, T_i)}(T_i - T_{i-1}) \cdot \max(0, L(T_{i-1}, T_i) - \kappa)
= \max \left( 0, \frac{1 + (T_i - T_{i-1})L(T_{i-1}, T_i) - (1 + (T_i - T_{i-1})\kappa)}{1 + (T_i - T_{i-1})L(T_{i-1}, T_i)} \right)
= (1 + (T_i - T_{i-1})\kappa) \max \left( 0, \frac{1}{1 + (T_i - T_{i-1})\kappa} - B(T_{i-1}, T_i) \right) \quad (8.59)
```

因此，一个 caplet 等于 \( (1 + (T_i - T_{i-1})\kappa) \) 个（欧洲式）零息债券 \( B(T_{i-1}, T_i) \) 的看跌期权，行权价为 \( (1 + (T_i - T_{i-1})\kappa)^{-1} \)。期权在 \( T_{i-1} \) 到期。类似地，下限（floor）可以分解为零息债券看涨期权。

欧洲式互换期权（swaption）是在预定时间点和预定互换利率 \( \ell_k \) 下进入互换合约的期权。因此，接收方互换期权等价于看涨期权，付款方互换期权等价于行权价为 1 的看跌期权，标的为票面利率为 \( \ell_k \) 的附息债券。

## 8.4 加入外币

设 \( X(t) \) 表示时刻 \( t \) 的即期汇率，单位为每单位外币对应的本币数量，并假设 \( X(t) \) 具有确定性相对波动率 \( \sigma_X(t) \)，即 \( X(t) \) 的动态由以下给出

```
dX(t) = X(t) \left( \mu(t)dt + \sigma_X(t)dW(t) \right)
```

与之前一样，\( W(t) \) 是 \( d \) 维布朗运动，\( \sigma_X \) 是 \( d \) 维向量，且 \( \sigma_X(t)dW(t) \) 理解为求和乘积。

在本币即期风险中性度量下，外币储蓄账户 \( \bar{\beta} \)（通过乘以汇率\(^6\) 换算为本币，并由本币储蓄账户 \(\beta\) 贴现）必须是鞅。因此

```
\( d \left( \frac{X(t)\tilde{\beta}(t)}{\beta(t)} \right) = \frac{X(t)\tilde{\beta}(t)}{\beta(t)} \sigma_X(t) dW^{beta}_t(t) \quad (8.60) \)
\(\Rightarrow \quad \mu(t) = r(t) - \tilde{r}(t) \quad (8.61)\)
```

其中 \(\tilde{r}(t)\) 是外币连续复利短期利率。

对于每种货币，利率期限结构的动态假设由第 8.2 节介绍的那种高斯/马尔可夫 HJM 模型给出。

为了关联不同货币的利率动态，我们需要以下标准理论结果：

```
\( dW_{T_j}(t) = dW_{\tilde{B}}(t) + \sigma^*(t, T_j) dt \quad (8.62) \)
\( d\tilde{W}_{\tilde{B}}(t) = dW_{\tilde{B}}(t) - \sigma_X(t) dt \quad (8.63)\)
```

(8.62) 对应 (8.35)，(8.63) 由定理 4.6 得出，情况与第 4 章第 121 页讨论的确定性利率案例相同。

### 8.4.1 标准外汇期权

应用定理 4.7 立即可得欧洲式外汇看涨和看跌期权的公式。考虑对一单位外币的欧洲式期权，到期时间为 \(T_1\)，行权价为 \(K\)。时刻 0 的看涨期权价格由以下给出

```
\( C = X(0)\tilde{B}(0, T_1)N(h_1) - B(0, T_1)KN(h_2) \)
```

看跌期权价格由以下给出

```
\( P = B(0, T_1)KN(-h_2) - X(0)\tilde{B}(0, T_1)N(-h_1) \)
```

其中

```
\( h_{1,2} = \frac{\ln \frac{X(0)\tilde{B}(0, T_1)}{B(0, T_1)K} \pm \frac{1}{2} \int_0^{T_1} (\sigma_X(u) + \bar{\sigma}_B(u, T_1) - \sigma_B(u, T_1))^2 du}{\sqrt{\int_0^{T_1} (\sigma_X(u) + \bar{\sigma}_B(u, T_1) - \sigma_B(u, T_1))^2 du}} \)
```

\(\sigma_B(u, T_1) = -\sigma^*(u, T_1)\) 表示到期于 \(T_1\) 的零息债券的波动率。请注意

```
\(\sigma_X(u) + \bar{\sigma}_B(u, T_1) - \sigma_B(u, T_1)\)
```

是远期汇率的瞬时波动率

```
\(\frac{X(t)\tilde{B}(t, T_1)}{B(t, T_1)}\)
```

### 8.4.2 多币种高斯/马尔可夫 HJM 模型中的“精髓公式”

需要注意的是，在当前语境下，在任何与定价相关的概率度量之间（即即期和远期风险中性度量）进行转换时，漂移调整 (8.62) 和 (8.63) 都是确定性的，因此我们看到 \(X(t)\)、\(B(t,T)\) 和 \(\tilde{B}(t,T)\) 在所有此类度量下都服从对数正态分布。此外，\(X(t)\) 和 \(\tilde{B}(t,T)\) 还可以分别解释为汇率和外国零息债券，或者资产及其相应的“股息贴现因子”。在后一种情况下，\(X(t)\) 和 \(\tilde{B}(t,T)\) 分别对应第 4 章第 4.3 节中的 \(X(t)\) 和 \(D(t,T)\)。由于在所有远期度量下都保持对数正态性，可以将“精髓期权定价公式”调整为涵盖当前随机（对数正态）\(\tilde{B}(t,T)\) 和 \(D_i(t,T)\) 的情况。

具体而言，我们假设一组资产 \(X_i\)，其随机动态由具有确定性相对波动率的扩散过程给出，并支付连续股息收益率 \(d_{X_i}\)。不失一般性，我们将那些 \(d_{X_i}\) 具有确定性期限结构的 \(X_i\) 称为资产，将那些 \(d_{X_i}\) 具有随机性的 \(X_i\) 称为汇率。利率动态以及随机瞬时股息收益率 \(d_{X_i}\) 的动态，分别各自假设由高斯/马尔可夫 HJM 模型给出。

这些假设意味着市场是完备的，且在即期风险中性度量下，利率期限结构的动态由 (8.9) 给出，以及

```
dX_i(t) = X_i(t)((r(t) - d_{X_i}(t))dt + \sigma_i(t)dW_{\hat{\beta}}(t)) (8.64)
```

对于每种资产/汇率 \(X_i\)。当选择为随机时，“股息贴现因子” \(D_i(t,T)\)（即“外国零息债券”），现在用 \(d_{X_i}\) 定义为

```
D_i(t,T) = E_{\beta} \left[ \exp \left\{ - \int_t^T d_{X_i}(s) ds \right\} \bigg| \mathcal{F}_t \right] (8.65)
```

遵循高斯/马尔可夫 HJM 零息债券动态，即

```
dD_i(t,T) = D_i(t,T)(d_{X_i}(t)dt - \sigma_{D_i}^T(t,T)dW_{X_i}(t)) (8.66)
```

这里，\(W_{X_i}\) 是风险中性度量下的标准布朗运动

6 通过“重新解释” \(X(t)\) 和 \(\tilde{B}(t,T)\)，该模型可以（并且已经）应用于广泛的场景：将 \(X(t)\) 识别为消费者价格指数，将 \(\tilde{B}(t,T)\) 识别为与实际（而非名义）利率相关的贴现因子，则得到一个随机通胀模型（参见例如 Jarrow and Yildirim (2003)）；将 \(X(t)\) 识别为商品价格，将 \(\tilde{B}(t,T)\) 识别与便利收益相关的贴现因子，则允许一个随机便利收益模型（参见例如 Miltersen and Schwartz (1998)）。在与 numéraire 相关的动态模型中⁸

7 这是一种建模便利，使我们能够在同一模型中捕捉具有确定性股息收益率的资产和具有随机 \(d_{X_i}\) 的资产。

```
X_i(t) \exp \left\{ \int_0^t d_{X_i}(s)ds \right\} \tag{8.67}
```

在本币即期风险中性度量下表达 (8.66)，我们有

```
dD_i(t,T) = D_i(t,T)(d_{X_i}(t)dt - \sigma_{D_i}^*(t,T)(dW_{X_i}(t) - \sigma_{X_i}(t)dt)) \tag{8.68}
```

请注意，\(\sigma_{X_i}(t)\) 是 \(X_i\) 的波动率，而 \(-\sigma_{D_i}^*(t,T)\) 是 \(D_i(t,T)\) 的波动率，并通过⁹ 与瞬时前行股息收益率的波动率 \(\sigma_{D_i}(t,T)\) 相关

```
\sigma_{D_i}^*(t,T) = \int_t^T \sigma_{D_i}(t,u)du \tag{8.69}
```

在第 4 章第 4.3 节语境的这种修改中，考虑按 (4.51) 规定的 M-Binary 价格 \(V_{T_M}\) 的估值。在当前语境下，稍微修改 (4.51) 的记法会比较方便，即

```
V_{T_M} = \underbrace{\left( \prod_{j=1}^n (Y_{(j)}(T_{(k_j)}))^{n_j} \right)}_{\text{payoff amount}} \cdot \underbrace{\left[ \prod_{l=1}^m \left\{ S_{l,l} \left( \prod_{j=1}^n (Y_{(j)}(T_{(k_j)}))^{a_{l,j}} \right) > S_{l,l} a_l \right\} \right]}_{\text{payoff indicator}} \tag{8.70}
```

其中 \(Y_{(j)}\) 是基本的“构建块”金融变量，所有 M-Binary 都将以这些变量来指定。用 \(\mathbf{T}\) 表示模型的时间范围，这些构建块为

- 终端远期价格（货币 \(\tilde{c}(i)\)）\(\frac{X_i(t)D_{X_i}(t,\bar{T})}{B_{\tilde{c}(i)}(t,\bar{T})}\)
- 零息债券价格（货币 \(c\)）\(B_c(t,T_k)\)

我们可以写

```
V_i = B(t,T_M)E_{T_M}[V_{T_M}] \tag{8.71}
```

其中 \(E_{T_M}\) 表示在时刻 \(T_M\) 远期度量下的期望。由于 \(Y_i\) 在所有远期度量下仍保持对数正态性，\(V_i\) 仍可写成


形式为 (4.52)，即

```
V_t = \xi B \mathcal{N}_m(S \overline{H}; S \overline{C} S') \prod_{j=1}^n (Y_{i(j)}(t))^{\alpha_j} \quad (8.72)
```

带有修正系数

```
\xi = B(t, T) \exp \left\{ \alpha^\top \overline{\mu} + \frac{1}{2} \alpha^\top \overline{\Upsilon} \alpha \right\} \quad \text{scalar}
\overline{H} = \overline{D}^{-1} (\ell + A(\overline{\mu} + \overline{\Upsilon} \alpha)) \quad \text{vector}
\overline{C} = \overline{D}^{-1} (A \overline{\Gamma} A^\top) \overline{D}^{-1} \quad \text{matrix}
```

A 和 S 为矩阵，\alpha 为向量，依据 (4.51)，\ell 为 m 维向量，依据 (4.55) 保持不变，且 \overline{D} 为由以下给出的 m × m 对角矩阵

```
\overline{D}^2 = \text{diag}(A \overline{\Gamma} A^\top) \quad (8.73)
```

因此修正仅限于 \overline{\Gamma} 和 \overline{\mu}。它们分别是 n 个（资产，时间）组合的对数资产价格的 n × n 协方差矩阵，以及在时间 T_M 远期措施下进入对数资产价格期望的 n 维向量。为了为所选构建块推导 \overline{\Gamma} 和 \overline{\mu}，首先考虑 X_{i(j)}(\overline{T})。我们有

```
X_{i(j)}(\overline{T}) = X_{i(j)}(\overline{T}) D_{i(j)}(\overline{T}, \overline{T}) \quad (8.74)
```

除以计价数 B_{\pi(i(j))}(\cdot; \overline{T})，这在时间 \overline{T} 远期措施下成为指数鞅，即

```
\frac{X_{i(j)}(t) D_{i(j)}(t, \overline{T})}{B_{\pi(i(j))}(t, \overline{T})} = \frac{X_{i(j)}(0) D_{i(j)}(0, \overline{T})}{B_{\pi(i(j))}(0, \overline{T})}
\cdot \exp \left\{ \int_0^t \overline{\sigma}_{i(j)}(s) d\overline{W}_{\overline{T}}(s) - \frac{1}{2} \int_0^t \overline{\sigma}_{i(j)}^2(s) ds \right\} \quad (8.75)
```

这里 \overline{\sigma}_{i(j)} 是等式左侧商的波动率，即

```
\overline{\sigma}_i = \sigma_{X_i} - \sigma^*_{D_i}(s, \overline{T}) + \sigma^*(s, \overline{T}) \quad (8.76)
```

我们有

```
\overline{\mu}_j = E_{T_M} [\ln Y_{i(j)}(T_{k(j)})]
= \ln \frac{X_{i(j)}(0) D_{i(j)}(0, \overline{T})}{B(0, \overline{T})} - \frac{1}{2} \int_0^{T_{k(j)}} \overline{\sigma}_{i(j)}^2(s) ds
+ E_{T_M} \left[ \int_0^{T_{k(j)}} \overline{\sigma}_{i(j)}(s) d\overline{W}_{\overline{T}}(s) \right] \quad (8.77)
```

用于远期终端价格，而对于零息债券

```
\overline{P}_j = E_{T_M}[\ln Y_{i(j)}(T_{k(j)})]
= E_{T_M}[\ln B_{\pi(i(j))}(T_{k(j)}, T_{m(j)})]
= \ln \frac{B_{\pi(i(j))}(0, T_{m(j)})}{B_{\pi(i(j))}(0, T_{k(j)})}
- \frac{1}{2} \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))^2 ds
+ E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}(s) \right]
(8.78)
```

其中 $-\sigma^*_{\pi(\bar{i}(j))}(s, T)$ 是货币 $\bar{\tau}(\bar{i}(j))$ 中零息债券的波动率，$B_{\pi(\bar{i}(j))}(s, T)$，$W^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}$ 是在货币 $\bar{\tau}(\bar{i}(j))$ 下、时间 $T_{k(j)}$ 远期措施下的标准布朗运动。根据 (8.36)，我们有

```
E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}(s) \right]
= E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_M}(s) \right]
+ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))
(\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_M)) ds
(8.79)
```

如果 $\bar{\tau}(\bar{i}(j)) = 0$（即本币），则相对于 $W_{T_M}$ 的随机积分期望为零。否则，我们使用 (8.62) 和 (8.63) 再次变换措施：

```
E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_M}(s) \right]
= E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{(0)}_{T_M}(s) \right]
+ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))
(\sigma^*_{\pi(i(j))}(s, T_M) - \sigma_{X_{\pi(i(j))}}(s) - \sigma^0_i(s, T_M)) ds
(8.80)
```

其中 $\sigma_{X_{\pi(i(j))}}$ 是本币与货币 $\bar{\tau}(\bar{i}(j))$ 之间汇率的波动率。因此 $\bar{P}_j$ 由 (8.78) 中的初始远期零息债券价格的对数以及 (8.78)、(8.79) 和 (8.80) 中的波动率积分给出。对于矩阵 $\mathbf{T}$，我们有

```
$\mathbf{\Gamma}_{jt} = \text{Cov}[\ln Y_{i(j)}(T_{k(j)}), \ln Y_{i(j)}(T_{k(j)})]$
$= \min_{0} T_{k(j)}, T_{k(j)} \int \sigma_{Y_{i(j)}}(u) \sigma_{Y_{i(j)}}(u) du$ (8.81)
```

如果 $Y_i$ 是远期终端价格，$\sigma_{Y_i} = \mathbf{\tau}_i$，由 (8.76) 给出。请注意，当 $Y_i$ 是支付确定股息收益率的资产的远期终端价格时，(8.76) 中的 $\sigma_{D_i}^T$ 将为零。如果 $Y_i$ 是零息债券，即按上述记法

```
$Y_{i(j)}(T_{k(j)}) = B_{\mathbb{F}(t_j)}(T_{k(j)}, T_{m(j)}),$
```

那么 $\sigma_{Y_{i(j)}}$ 是 $T_{k(j)}$ 远期零息债券价格的波动率，即

```
$\sigma_{Y_{i(j)}}(s) = \sigma_{\mathbb{F}(j)}^T(s, T_{k(j)}) - \sigma_{\mathbb{F}(j)}^T(s, T_{m(j)})$
```

因此，在多币种高斯/马尔可夫 HJM 设置中，M-Binary 定价公式现已完备，我们可以通过仅将其铸造为使用远期终端资产、远期终端汇率和零息债券作为构建块的 M-Binary 形式，来对大类收益进行定价。这很直接，最好通过示例来说明。考虑一个包含两种货币（本币和外币）、一种本币股票资产和一种外币股票资产的模型。在此背景下，我们希望对以下每种期权进行定价：

- 1. 一种欧洲看涨期权，到期时间为 $T_1$，标的为本币股票资产
- 2. 一种外汇欧洲看涨期权，到期时间为 $T_1$
- 3. 一种欧洲看涨期权，到期时间为 $T_1$，标的为外币股票资产
- 4. 一种欧洲看涨期权，到期时间为 $T_1$，标的为在时间 $T_2$ 到期的本币零息债券
- 5. 一种欧洲看涨期权，到期时间为 $T_1$，标的为在时间 $T_2$ 到期的外币零息债券（行权价以外币支付）
- 6. 一种欧洲期权，收益取零与外币股票资产价格（按固定汇率 $X_0$ 换算为本币后减去行权价 $K$）之差的较大值（这被称为 *quanto 期权*）
- 7. 一种欧洲期权，支付（若为正）在给定未来计息期内外币单利利率与给定行权水平之间的差额。收益在计息期结束时发生，并按固定汇率 $X_0$ 换算为本币（这被称为 *quanto caplet*）。

首先，我们表示

- $X_1(t)$ 是以本币计价的每单位外币汇率，$\sigma_{X_1}(t)$ 是其波动率。因此 $Y_1(t)$ 是相应的远期终端汇率：

```
$Y_1(t) = \frac{X_1(t)\tilde{B}(t, \bar{T})}{B(t, \bar{T})}$
```

- $X_2(t)$ 是以本币计价的本币股票资产价格，$\sigma_{X_2}(t)$ 是其波动率。因此 $Y_2(t)$ 是相应的远期终端价格：

```
\( Y_2(t) = \frac{X_2(t)D_{X_3}(t, \overline{T})}{B(t, \overline{T})} \)
```

- $X_3(t)$ 是以外币计价的外币股票资产价格，$\sigma_{X_3}(t)$ 是其波动率。因此 $Y_3(t)$ 是相应的远期终端价格：

```
\( Y_3(t) = \frac{X_3(t)D_{X_3}(t, \overline{T})}{B(t, \overline{T})} \)
```

- $Y_4(t)$ 是在 $\overline{T}$ 到期的本币零息债券价格，即 $Y_4(t) = B(t, \overline{T})$

- $Y_5(t)$ 是在 $\overline{T}$ 到期的外币零息债券价格，即 $Y_5(t) = \overline{B}(t, \overline{T})$

- $Y_6(t)$ 是在 $T_2$ 到期的本币零息债券价格，即 $Y_6(t) = B(t, T_2)$

- $Y_7(t)$ 是在 $T_2$ 到期的外币零息债券价格，即 $Y_7(t) = \overline{B}(t, T_2)$

然后我们可以按如下方式用构建块表示收益。

对于本币股票资产的看涨期权，我们有（注意 $D_{X_3}$ 被假设为确定性）

\( [X_2(T_1) - K]^+ = \frac{1}{D_{X_3}(T_1)\overline{T}} \left[ \frac{X_2(T_1)D_{X_3}(T_1, \overline{T})}{B(T_1, \overline{T})} B(T_1, \overline{T}) - D_{X_3}(T_1, \overline{T}) K \right]^+ = \frac{1}{D_{X_3}(T_1, \overline{T})} [Y_2(T_1)Y_4(T_1) - D_{X_3}(T_1, \overline{T}) K ]^+ \) (8.82)

如果 $T_1 = \overline{T}$，这简化为

\( [X_2(T_1) - K]^+ = [Y_2(\overline{T}) - K]^+ \)

对于外汇期权，我们有

\( [X_1(T_1) - K]^+ = \left[ \frac{X_1(T_1)\overline{B}(T_1, \overline{T})}{B(T_1, T)} \frac{B(T_1, \overline{T})}{\overline{B}(T_1, T)} - K \right]^+ = [Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) - K]^+ \) (8.83)

如果 $T_1 = \overline{T}$，这简化为

\( [X_1(T_1) - K]^+ = [Y_1(\overline{T}) - K]^+ \)

对于外币股票资产的看涨期权，请注意 M-Binary 公式


设置为以本币返回价值，因此收益也必须以本币表示：

\( X_1(T_1)[X_3(T_1) - \bar{K}]^+ = \left[ \frac{X_1(T_1)\bar{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{X_3(T_1; \overline{T}) \overline{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{B(T_1, \overline{T})}{D_{X_3}(T_1, \overline{T})} \right. \left. - \frac{X_1(T_1)\bar{B}(T_1, \overline{T})}{B(T_1, \overline{T})} \frac{B(T_1, \overline{T})}{\bar{B}(T_1, \overline{T})} \bar{K} \right]^+ = \frac{[Y_1(T_1)Y_2(T_1)Y_4(T_1) - Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)D_{X_3}(T_1, \overline{\mathbf{T}})\bar{K}]^+}{D_{X_3}(T_1, \overline{\mathbf{T}})} \) (8.84)

如果 \( T_1 = \overline{T} \)，此式简化为

\( X_1(T_1)[X_3(T_1) - \bar{K}]^+ = [Y_1(\overline{T})Y_3(\overline{T}) - Y_1(\overline{T})\bar{K}]^+ \)

对于本币零息债券的看涨期权，有

\( [B(T_1, T_2) - K]^+ = [Y_6(T_1) - K]^+ \) (8.85)

而对于外币零息债券的看涨期权，

\( X_1(T_1)[\bar{B}(T_1, T_2) - K]^+ = [Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)Y_3(T_1) - Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1)\bar{K}]^+ \) (8.86)

如果 \( T_1 = \overline{T} \)，后者简化为

\( X_1(T_1)[\bar{B}(T_1, T_2) - K]^+ = [Y_1(\overline{T})Y_7(\overline{T}) - Y_1(\overline{T})\bar{K}]^+ \)

对于期权（quanto option），有

\( X_0[X_3(T_1) - \bar{K}]^+ = \frac{X_0}{D_{X_3}(T_1, \overline{\mathbf{T}})}[Y_3(T_1)Y_5(T_1) - D_{X_3}(T_1, \overline{\mathbf{T}})\bar{K}]^+ \) (8.87)

如果 \( T_1 = \overline{T} \)，此式简化为

\( X_0[X_3(T_1) - \bar{K}]^+ = X_0[Y_3(\overline{T}) - \bar{K}]^+ \)

对于期限期权（quanto caplet），考虑计息期间 \( [T_1, T_1 + \delta] \)。该期间内采用单利的外币利率由以下公式给出

\( \frac{1}{\delta} \left( \frac{1}{\bar{B}(T_1, T_1 + \delta)} - 1 \right) \)

在时间 \( T_1 + \delta \) 的收益，按固定汇率 \( X_0 \) 换算为本币后为

\( X_0 \delta \left[ \frac{1}{\delta} \left( \frac{1}{\bar{B}(T_1, T_1 + \delta)} - 1 \right) - \bar{\kappa} \right]^+ \)

```
class GaussMarkovWorld {
public:
  // Constructor
  GaussMarkovWorld(std::vector<boost::shared_ptr<GaussianEconomy> >&
    economies,
    std::vector<boost::shared_ptr<DeterministicAssetVol> >&
    volos,
    Array<double,1> xinitial_exchange_rates);
  // Construct from a CSV file specification
  GaussMarkovWorld(const std::string& path);
  // Destructor
  ~GaussMarkovWorld();
  // Determine which asset values should be reported back by operator()
  int set_reporting(int currency_index,
                   int asset_index,
                   bool save_history = -1.0);
  // Set drifts, etc. to simulate under a particular choice of numeraire.
  void set_numeraire(int num);
  // Query the number of random variables (per period) driving the process.
  int int_factor_count() const { return max_rank_; }
  // Set the timeline
  bool set_timeline(const Array<double,1>& time_line);
  // Get number of steps in process time discretisation.
  int number_of_steps() const;
  // Generate a realisation of the process under the martingale
  // numeraire associated with a given numeraire asset.
  void operator()(Array<double,2>& underlying_values,
                  Array<double,1>& numeraire_values,
                  const Array<double,2>& x,
                  const TimeStructure& ts,
                  int random_index);
};
```

清单 8.1: 类 GaussMarkovWorld 的选定公共成员函数。

该收益在时间 $T_1$ 时已知，其在时间 $T_1$ 的贴现值为

\(X_0 \delta \left[ \frac{B(T_1, T_1 + \delta)}{B(T_1, T_1 + \delta)} - B(T_1, T_1 + \delta)(1 + \delta \bar{\kappa}) \right]^+\)

定义构建块 $Y_S(t) = B(t, T_1 + \delta)$ 和 $Y_\delta(t) = \bar{B}(t, T_1 + \delta)$，则此式变为

\(X_0 [Y_S(T_1) Y_0^{-1}(T_1) - Y_\delta(T_1)(1 + \delta \bar{\kappa})]^+\) (8.88)

## 8.5 实现封闭形式解

为了实现前面各节讨论的封闭形式解（以及随后在同一模型背景下的蒙特卡洛模拟），多币种 Gauss/Markov HJM 模型由一组 C++ 类表示。

在顶层，整个多币种模型封装在类 GaussMarkovWorld 中（参见清单 8.1）。GaussMarkovWorld 的一个实例

```
/** Class representing assets quoted in a particular "currency."
 These assets include a term structure of zero coupon bond
 prices and assets with deterministic continuous dividend
 yield (which may be zero). */
class GaussianEconomy {
public:
  GaussianEconomy(std::vector<boost::shared_ptr<BlackScholesAsset> >&
                  underlying,
                  std::vector<boost::shared_ptr<DeterministicAssetVol> > rv,
                 boost::shared_ptr<TermStructure> initialTS,
                 const std::vector<double>& initialV);
  GaussianEconomy(const GaussianEconomy&);
  // Vector of pointers to underlying assets.
  std::vector<boost::shared_ptr<BlackScholesAsset> > underlying;
  // Pointer to deterministic volatility function object
  // (for Gaussian term structure dynamics).
  boost::shared_ptr<DeterministicAssetVol> v;
  // Vector of pointers to DeterministicAssetVol objects where all
  // components except one are zero - corresponds to volatilities of
  // the state variables z.
  std::vector<boost::shared_ptr<DeterministicAssetVol> > component_vol;
  // Vector of pointers to objects containing the initial term
  // structure of interest rates.
  boost::shared_ptr<TermStructure> initialTS;
  // For closed-form solutions.
  // boost::shared_ptr<GaussianHJM> hjm;
};
```

清单 8.2: 类 GaussianEconomy。

由其组成经济体（单币种经济体）以及汇率（每种外币以本币计价）构成，其特征由初始值和波动率表征。具体来说，GaussMarkovWorld 构造函数的参数包括：对 GaussianEconomy 实例的 std::vector 的 boost 共享指针的引用（表示每个组成经济体）、对 DeterministicAssetVol 实例的 std::vector 的 boost 共享指针的引用（表示每种汇率的波动率）以及汇率初始值的 Array<double,1>。

类 GaussianEconomy 的每个实例（参见清单 8.2）由该经济体中的股票资产、该经济体利率动态的 Gauss/Markov HJM 波动率及其初始利率期限结构构成。具体来说，GaussianEconomy 构造函数的参数包括：对 BlackScholesAsset 实例的 std::vector 的 boost 共享指针的引用（表示股票资产）、对 DeterministicAssetVol 实例的 boost 共享指针（表示 Gauss/Markov HJM 波动率）以及对从 TermStructure 派生的类实例的 boost 共享指针（表示该经济体的初始利率期限结构）。类 GaussianEconomy 用于收集构成经济体的数据成员，因此所有数据成员均公开为 public。

Gauss/Markov HJM 模型中的封闭形式计算封装在类 GaussianHJM 中，其一个实例由每个实例

```
class GaussianHJM {
public:
  // Constructor.
  GaussianHJM(const DeterministicAssetVol& rw, TermStructure& init);
  // Number of factors, i.e. dimension of the driving Brownian motion.
  // Passed to the deterministic volatility function object
  int factors() const;
  // Access the volatility function.
  const DeterministicAssetVol& volatilityFunction() const;
  // Calculate a caplet bond price given the state variables.
  // bond(const Array<double>&, double t, double tm) const;
  // Initial zero coupon bond price for a given maturity.
  double bond(const Array<double>& x, double t) const;
  // Calculate the ("time zero") value of a zero coupon bond option.
  double ZBOption(double T1, double T2, double K, int sign = 1) const;
  // Calculate the ("time zero") value of a coupon bond option.
  double CBOption(const Array<double>& lx, double tenor,
                  double strike, const Array<double>& weights,
                  double K, int sign = 1) const;
  // Calculate the ("time zero") value of swaption.
  double swaption(const Array<double>& lx, double tenor,
                  double K, int sign = 1) const;
  // Calculate the ("time zero") value of a caplet.
  double caplet(double mat, double delta, double K) const;
  // Calculate the ("time zero") value of an equity option.
  double option(const BlackScholes& S,
                double K, double T, int sign = 1) const;
  // Calculate the ("time zero") value of an FX option.
  double FXOption(double X0, double T1, double K, const GaussianHJM& fxmodel,
                  const DeterministicAssetVol& fvol, int sign = 1) const;
  // Swaps (reverse) the difference between the foreign and domestic floating
  double DiffSwap(const Array<double>& lx, double T, const GaussianHJM& fmodel,
                  const DeterministicAssetVol& fvol, int sign = 1) const;
  // Foreign caplet with payoff converted to domestic currency at a
  // guaranteed exchange rate X0.
  double QuantCaplet(const Array<double>& lx, double T, double delta, double lvl,
                     const GaussianHJM& fmodel,
                     const DeterministicAssetVol& fvol) const;
};
```

清单 8.3: 类 GaussianHJM 的选定公共成员函数。

GaussianEconomy 构造。此类模型的特定实例由即期远期利率的波动率函数和初始利率期限结构表征，它们分别作为从 DeterministicAssetVol 和 TermStructure 派生的类实例的指针传递给 GaussianEconomy 的构造函数。清单 8.3 显示了 GaussianHJM 实现一系列衍生品定价函数的成员函数。

成员函数 ZBOption() 实现了封闭形式解 (8.40)；参见清单 8.4。关键计算是对数的方差



```cpp
double GaussianHJM::ZCBOption(double T1, ///< Option expiry
double T2, ///< Maturity of the underlying bond
double K, ///< Exercise price
int sign ///< 1 if call (default), -1 if put
) const
{
    double vol = v->FwdBondVol(0.0,T1,T2);
    double B1 = initialTS()->operator()(T1);
    double B2 = initialTS()->operator()(T2);
    double h1 = (log(K/(K+B1)) * 0.5*vol * vol;
    return sign * ( (K+B1)*boost::math::cdf(N,sign*(h1-vol)));
}
```

### 清单 8.4: GaussianHJM::ZCBOption().

零息债券价格（如公式 8.39 所示），由远期债券波动率的积分给出。这由派生自抽象基类 DeterministicAssetVol（代表高斯/马尔可夫 HJM 波动率）的类在虚成员函数 FwdBondVol() 中实现。也就是说，派生自抽象基类 DeterministicAssetVol 的具体类（例如 ConstVol、ExponentialVol 或 PiecewiseConstVol）代表 HJM 瞬时远期利率波动率 \(\sigma(t, T)\)，并相应地实现 FwdBondVol() 以计算各自远期债券波动率的积分。通过将波动率积分的计算委托给波动率函数对象，高斯/马尔可夫 HJM 模型中的零息债券期权定价公式及所有其他封闭形式计算均独立于瞬时远期利率波动率的具体函数形式实现。第 4 章（特别是第 4.4.1 节）采用了类似的方法，现将其扩展以包含零息债券波动率 = \(\sigma^-(t, T)\)。

如第 8.3 节所述，高斯/马尔可夫 HJM 模型的一因子和两因子版本中的附息债券期权可以以（近似）封闭形式定价。这两种情况在成员函数 CBOption() 中实现，如果模型包含超过两个因子，则该函数会抛出 std::logic_error。假设债券面值为 $1，债券由期限结构 Array<double,1> tenor 定义（指定票息计息期），以及相关票息支付的 Array<double,1> coupon 定义（即计息期从 tenor(i) 到 tenor(i + 1)，票息 coupon(i) 在时间 tenor(i+1) 支付）。在一因子情况下，附息债券期权可表示为零息债券期权之和（如公式 8.46 所示），每个期权均通过调用 ZCBOption() 定价。在两因子情况下，CBOption() 实现了 Brigo 和 Mercurio (2001) 的方法，如公式 (8.47) 至 (8.55) 所示。如第 2 章所述，10 互换可用附息债券表示；因此，作为固定腿接收方（支付方）的固定对浮动利率互换期权（互换期权）可表示为

```cpp
double GaussianHJM::FXOption(double X0, /// Initial exchange rate.
 double T1, /// Option expiry.
 double K, /// Strike.
 const GaussianHJM model,
 const deterministicVolatility vol,
 int sign /// Call = 1, put = -1.
 )
{
 double B = initialTS->operator()(T1);
 double fB = model.initialTS->operator()(T1);
 double var = fvol.volProduct(0.0,T1,fvol);
 var += v->bondBondvolProduct(0.0,T1,T1,v->v);
 var += fmodel.v->bondBondvolProduct(0.0,T1,T1,v->fmodel.v);
 var += 2.0 * v->bondvolProduct(0.0,T1,T1,fvol);
 var -= 2.0 * fmodel.v->bondvolProduct(0.0,T1,T1,fvol);
 var += fmodel.v->volProduct(0.0,T1,T1,fmodel.fvol);
 double sd = sqrt(var);
 double h1 = (log(X0*B/K)+0.5*var) / sd;
 return sign * (X0*fB*boost::math::cdf(N,sign*h1)
 - K*B*boost::math::cdf(N,sign*(h1-sd)));
}
```

### 清单 8.5: GaussianHJM::FXOption().

作为按面值行权的附息债券看涨期权（看跌期权）。这在成员函数 `swaption()` 中实现，该函数调用 `CBOption()`。

一个 *caplet* 支付给定未来计息期 \([T, T+\delta]\) 内单利复利利率 \(r_a(T, T+\delta)\) 与给定行权水平 \(\kappa\) 之间的差额（若为正）。付款发生在时间 \(T+\delta\)，但金额在时间 \(T\) 已知。时间 \(T+\delta\) 的付款为

\(\delta \max(0, r_a(T, T+\delta) - \kappa)\)

通过第 2 章中的定义 2.3，这可以用零息债券价格表示为

\(\delta \max \left( 0, \frac{1}{\delta} \left( \frac{1}{B(T, T+\delta)} - 1 \right) - \kappa \right)\) (8.89)

贴现到时间 \(T\) 后，这变为

\(\max(0, 1 - B(T, T+\delta) - \delta \kappa B(T, T+\delta)) = (1+\delta\kappa) \max \left( 0, \frac{1}{1+\delta\kappa} - B(T, T+\delta) \right)\)

因此，caplet 相当于 \((1+\delta\kappa)\) 个对在 \(T+\delta\) 到期、行权价为 \(1/(1+\delta\kappa)\) 的零息债券的看跌期权，期权在时间 \(T\) 到期。成员函数 `caplet()` 通过调用成员函数 `ZCOption()` 实现此功能。

第 8.4.1 节的外汇期权公式在成员函数 `FXOption()` 中实现。调用此成员函数的 `GaussianHJM` 实例 `*this` 被假设代表国内经济。如清单 8.5 所示，`FXOption()` 的参数包括一个代表国外经济的 `GaussianHJM` 实例的引用、一个代表汇率波动率的（派生自）`DeterministicAssetVol` 类实例的引用，以及汇率的初始值 $X(0)$。`FXoption()` 中的大部分代码用于计算远期汇率波动率的积分（收集在变量 `var` 中）。为了能够抽象化第 8.4.1 节定价公式中涉及的三个波动率函数（$\sigma_X(u)$、$\tilde{\sigma}_B(u, T)$、$\sigma_B(u, T)$）的具体形式，这些波动率函数之间乘积的积分由 `DeterministicAssetVol` 的虚成员函数计算。这些成员函数为

```
DeterministicAssetVol::volproduct()
DeterministicAssetVol::bondvolproduct()
DeterministicAssetVol::bondbondvolproduct()
```

这些版本是必要的，因为 `DeterministicAssetVol` 的实例可以直接（例如 $\sigma_X(u)$）或通过零息债券波动率（其本身也是一个积分）间接进入波动率积分的计算，即

$$\sigma_B(u, T) = -\sigma^*(u, T) = \int_u^T \sigma(u, s) ds$$

其中 `DeterministicAssetVol` 的实例表示 $\sigma(u, s)$，即瞬时远期利率的 HJM 波动率。因此，在清单 8.5 中，语句

```
fxvol.volproduct(0.0,T1,fxvol);
```

计算

$$\int_0^{T_1} \sigma_X^2(u) du$$

`DeterministicAssetVol::volproduct()` 的一般调用约定是（如果 `DeterministicAssetVol vol1` 表示波动率函数 $\sigma^{(1)}(u)$，而 vol2 表示波动率函数 $\sigma^{(2)}(u)$）：

```
vol1.volproduct(t, \(\Delta t\), vol2);
```

计算

$$\int_t^{t+\Delta t} \sigma^{(1)}(u)\sigma^{(2)}(u)du$$

如果 vol1 表示瞬时远期利率的 HJM 波动率，则有

$$\sigma_B^{(1)}(u, T) = -\int_u^T \sigma^{(1)}(u, s)ds$$

以及语句

```
vol1.bondvolproduct(t, \Delta t, t, vol2);
```

计算

$$\int_t^{t+\Delta t} \sigma_B^{(1)}(u, T)\sigma^{(2)}(u)du$$

如果此外 vol2 表示国外瞬时远期利率的 HJM 波动率，则语句

```
vol1.bondbondvolproduct(t, \Delta T, T_1, T_2, vol2);
```

计算

$$\int_t^{t+\Delta T} \sigma_B^{(1)}(u, T_1) \sigma_B^{(2)}(u, T_2) du$$

与实现 (8.92) 类似，实现 (8.93) 和 (8.94) 是一项非平凡的任务，因为它不仅取决于 vol1 的具体规范（例如 ConstVol、ExponentialVol 或 PiecewiseVol），还取决于 vol2（且两者可以混合搭配）。第 4 章的第 4.4.1 节讨论了如何在 volproduct() 的实现中，通过类 DeterministicVolMediator 处理不同具体类型的波动率函数对象之间的交互。DeterministicVolMediator 还处理 bondvolproduct() 和 bondbondproduct() 的此类交互。因此，当向库中添加派生自 DeterministicAssetVol 的新具体类时，必须将计算波动率积分的相应功能添加到 DeterministicVolMediator 中。诚然，这很繁琐，但仍远不如在需要的地方修改波动率积分计算那么繁琐——后者通过将波动率积分计算封装在抽象基类 DeterministicAssetVol 的三个成员函数中来避免。

同样，为了在由高斯/马尔可夫 HJM 模型给出的随机利率下，对具有确定性波动率和确定性股息收益率期限结构的资产（即 BlackScholesAsset）定价欧洲期权，GaussianHJM::option() 使用 DeterministicAssetVol 的三个成员函数计算远期资产价格波动率的积分。(8.92)、(8.93) 和 (8.94)。

GaussianHJM 还提供了成员函数 QuantoCaplet()，用于以固定汇率 X_0 转换为国内货币的外国 caplet 的付款定价。为了通过在付款时间 T + \delta 下的国内远期计量下计算期望来对适当修改的 caplet 付款 (8.89) 定价，请考虑

$$B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{1}{\delta} \left( \frac{1}{\tilde{B}(T, T + \delta)} - 1 \right) - \bar{\kappa} \right]^+ \right]
= B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{\tilde{B}(0, T)}{\tilde{B}(0, T + \delta)} \right] \right.
\left. \exp \left\{ \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta)) d\tilde{W}_{T+\delta}(u) \right. \right.
\left. \left. - \frac{1}{2} \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta))^2 du \right\} - (1 + \delta \bar{\kappa}) \right]^+$$




## 定义 Quanto 修正项

$q(T) = \exp \left\{ \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)) \right.$
$\left. (-\bar{\sigma}_B(u,T+\delta) + \sigma_B(u,T+\delta) - \sigma_X(u)) du \right\}$
(8.96)

并通过适当的漂移修正将 \(\tilde{W}_{T+\delta}\) 转换为 \(W_{T+\delta}\)，(8.95) 变为

\(B(0,T+\delta)X_{0q}(T)\delta E_{T+\delta} \left[ \left[ \frac{\tilde{B}(0,T)}{\tilde{B}(0,T+\delta)} \right.\right.\)
\(\left.\left. \exp \left\{ \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)) dW_{T+\delta}(u) \right.\right.\right.\)
\(\left.\left.\left. - \frac{1}{2} \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du \right\} - \frac{1+\delta\tilde{\kappa}}{q(T)} \right]^+ \right]\)
\(= B(0,T+\delta)X_{0q}(T) \left( \frac{\tilde{B}(0,T)}{\tilde{B}(0,T+\delta)}\mathcal{N}(h_1) - \frac{1+\delta\tilde{\kappa}}{q(T)}\mathcal{N}(h_2) \right)\) (8.97)

其中

\(h_{1,2} = \frac{\ln \left( \frac{\tilde{B}(0,T+\delta)}{\tilde{B}(0,T+\delta)} \frac{q(T+\delta)}{q(T)} \right) \pm \frac{1}{2} \int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du}{\int_0^T (\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta))^2 du}\)

注意：(8.97) 中的期望可以化简为标准 Black/Scholes 看涨期权公式，针对初始值为 \(B(0,T)/B(0,T+\delta)\)、波动率为 \(\bar{\sigma}_B(u,T) - \bar{\sigma}_B(u,T+\delta)\) 且利率为“零”的“资产”——这就是 (8.97) 在函数 `QuantosCaplet()` 中的实现方式。11

此外，Gaussian HJM 在成员函数 `DiffSwap()` 中实现了对差额互换（differential swap 或 diff swap）的封闭形式估值，该互换以国内单位面值支付的外国和国内浮动利率之差为净额。该互换的特征是期限结构 T，包含计息期间 \([T_i, T_{i+1})\)，时间 \(T_{i+1}\) 的现金流为

\((T_{i+1} - T_i)(\bar{r}_a(T_i, T_{i+1}) - r_a(T_i, T_{i+1}))\)

该现金流在时间 \(T_0\) 的价值由以下公式给出

\(\sum_{i=0}^{n-1} B(T_0, T_{i+1})(T_{i+1} - T_i) E_{T_{i+1}}[\bar{r}_a(T_i, T_{i+1}) - r_a(T_i, T_{i+1})]\)

由于 $r_a(T_i, T_{i+1})$ 在时间 \(T_{i+1}\) 远期测度下是鞅，这等于

$$\sum_{i=0}^{n-1} B(T_0, T_{i+1})(T_{i+1} - T_i) \left( E_{T_{i+1}}[\tilde{r}_a(T_i, T_{i+1})] - f_a(T_0, T_i, T_{i+1}) \right)$$

因此，剩下的工作是在国内时间 \(T_{i+1}\) 远期测度下计算外国利率（单利）的期望：

$$E_{T_{i+1}}[\tilde{r}_a(T_i, T_{i+1})] = \frac{1}{T_{i+1} - T_i} \left( E_{T_{i+1}}[\tilde{B}(T_i, T_{i+1})^{-1}] - 1 \right)$$

并且我们有

$$\begin{aligned} E_{T_{i+1}}[\tilde{B}(T_i, T_{i+1})^{-1}] \\ = E_{T_{i+1}} \left[ \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) d\tilde{W}_{T_{i+1}}(u) \right. \right. \\ \left. \left. - \frac{1}{2} \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1}))^2 du \right\} \right] \\ = \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} E_{T_{i+1}} \left[ \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) d\tilde{W}_{T_{i+1}}(u) \right. \right. \\ \left. \left. - \frac{1}{2} \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1}))^2 du \right\} \right] \\ \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) \right. \\ \left. (-\tilde{\sigma}_B(u, T_{i+1}) + \sigma_B(u, T_{i+1}) - \sigma_X(u)) du \right\} \\ = \frac{\tilde{B}(T_0, T_i)}{\tilde{B}(T_0, T_{i+1})} \exp \left\{ \int_{T_0}^{T_i} (\tilde{\sigma}_B(u, T_i) - \tilde{\sigma}_B(u, T_{i+1})) \right. \\ \left. (-\tilde{\sigma}_B(u, T_{i+1}) + \sigma_B(u, T_{i+1}) - \sigma_X(u)) du \right\} \end{aligned}$$

这同样可以通过 DeterministicAssetVol 的虚拟成员函数 bondvol-product() 和 bondbondvolproduct() 来计算。

为了更通用的封闭形式解方法，第 8.4.2 节讨论的 M-Binary 定价公式也已实现。随着转向多币种 Gauss/Markov HJM 设置，M-Binary 定价公式中唯一的变化在于对数资产价格的协方差矩阵 $\Gamma$ 以及在国内时间 \(T_M\) 远期测度下对数资产价格期望的向量 $\vec{H}$。因此，所需的全部工作就是重载在第 4 章上下文中已实现的类 MBinary 的构造函数。构造函数

```
GaussMarkovWorld world("worldBSF.csv");
Array<double,1> T(2);
T = 0.0, mat;
world.set_timeline(T);
int IFXIndex = world.set_reporting(1,-2);
int I2CIndex = world.set_reporting(0,-1,mat);
int IFZCIndex = world.set_reporting(1,-1,mat);
// Price option using MBinary
boost::shared_ptr<MBinaryPayoff>
A_IFXPayoff = MBinaryPayoff()
MBinaryPayoff(world.get_economies()[0]->initialTS,2,3,1));
boost::shared_ptr<MBinaryPayoff>
B_IFXPayoff(new
MBinaryPayoff(world.get_economies()[0]->initialTS,2,3,1));
// Price is Time = 0 option expiry
A_IFXPayoff->timeline = 0.0, mat;
A_IFXPayoff->index = FXIdx, I2CZIndex, IFZCZIndex,
1, 1, 1;
A_IFXPayoff->alpha = 1.1, 1;
A_IFXPayoff->S = 1.0;
A_IFXPayoff->A = 1.0, 1.0, -1.0;
A_IFXPayoff->sigma = strikeIFX;
A_IFXPayoff->timeline = 0.0, mat;
B_IFXPayoff->index = FXIdx, I2CZIndex, IFZCZIndex,
1, 1, 1;
B_IFXPayoff->alpha = 1.1, 1;
B_IFXPayoff->S = 1.0;
B_IFXPayoff->A = 1.0, 1.0, -1.0;
B_IFXPayoff->sigma = strikeIFX;
MBinary IFXPayoff(world, A_IFXPayoff);
WorldModel worldB = world;
worldB.set_numeraire(B_IFXPayoff);
double AIFXValue = A_IFXPayoff->price();
double BIFXValue = B_IFXPayoff->price();
double MBFCallIFX = AIFXValue - strikeIFX*BIFXValue;
cout << "MBF call intermediate maturity option closed form value using MBinary: ";
cout << "MBFCallIFX <end>";
```

列表 8.6：使用 M-Binaries 定价外汇看涨期权。

```
MBinary(const GaussMarkovWorld& world,
MBinaryPayoff& xpayoff); (8.98)
```

根据 (8.76) 到 (8.80) 计算 P 和 T，使用 DeterministicAssetVol 的虚拟成员函数 volproduct()、bondvolproduct() 和 bondbondvolproduct()。

假设我们希望使用 M-Binaries 定价外汇看涨期权。首先，我们构建一个 GaussMarkovWorld 的实例。为简单起见，我们使用以 CSV 文件名作为参数的构造函数：12

```
GaussMarkovWorld world("worldBSF.csv"); (8.99)
```

本书网站上的这个特定输入文件构建了一个包含两种货币且每种货币中有一种股票资产的 GaussMarkovWorld 实例。

12 GaussMarkovWorld 及其相关类实现了这样的构造函数。有关 CSV（逗号分隔值）输入文件的示例，请参见本书网站上的文件夹 "CSV inputs"。

对于初始（“当前”）时间 0 和时间范围 mat，我们初始化 GaussMarkovWorld 的时间线：

```
Array<double,1>
T(2);
T = 0.0, mat;
world.setTimeline(T);
```

GaussMarkovWorld 的成员函数 set_reporting() 将我们世界中的资产添加到“可报告资产”列表中。set_reporting() 返回一个整数，即该资产在可报告资产列表中的唯一标识索引。根据收益规范 (8.83)，对于 M-Binary 表示，我们需要终端远期汇率，因此我们调用

```
int FXIdx = world.set_reporting(1,-2);
```

set_reporting() 的第一个参数是外国货币的整数索引，第二个参数是整数“资产索引”。定义如下：如果资产索引非负，则它是 set_reporting() 第一个参数所给货币中股票资产的整数索引；如果资产索引为 -2，则它指终端远期汇率。如果资产索引为 -1，则它指第一个参数所给货币中的零息债券，该零息债券的到期日由 set_reporting() 的第三个参数给出。在规范 (8.83) 中，我们需要到期时间为 mat = T 的国内和国外零息债券，因此我们调用

```
int IZCIndex = world.set_reporting(0,-1,mat);
int IFZCIndex = world.set_reporting(1,-1,mat);
```

(8.83) 的两部分，即

[Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) - K]^+ =
Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) \mathbb{I}_{\{\frac{Y_4(T_1)Y_5(T_1)}{Y_5(T_1)} > K\}} - K \mathbb{I}_{\{\frac{Y_4(T_1)Y_5(T_1)}{Y_5(T_1)} > K\}}

定义了两个 M-Binary，收益维度为 3，行权维度为 1，因此我们可以按照列表 8.6 的方式进行，初始化这些 M-Binary，并通过调用成员函数 price() 并组合结果来计算期权价值。

表 8.1 和 8.2 汇总了规范 (8.82) 到 (8.88) 的 M-Binary 输入。网站上的示例程序 MBinaryGaussianTest.cpp 使用 M-Binaries 以及（如果可用）GaussianHJM 的成员函数计算这些收益规范的期权价格。该程序还通过蒙特卡洛模拟对期权进行定价，这将在下一节中讨论。

## 8.6 HJM 框架中的蒙特卡洛模拟

在所选模型中（即用于利率期限结构的 Gauss/Markov HJM，结合对数正态汇率和股票价格），我们希望模拟的状态变量的分布可以以封闭形式获得。给定状态变量后，所有其他相关




| Equation | (8.82) | | (8.83) | | (8.84) | |
|---|---|---|---|---|---|---|---|
| 资产数量 N = | 2 | | 3 | | 4 | |
| 支付维度 n = | 2 | | 3 | | 4 | |
| 观察次数 M = | 1 | | 1 | | 1 | |
| 行权维度 m = | 1 | | 1 | | 1 | |
| 资产索引映射 i(i) = | (2 4) | | (1 4 5) | | (1 2 4 5) | |
| 时间索引映射 k(k) = | 1 | | 1 | | 1 | |
| | V(1) | V(2) | V(1) | V(2) | V(1) | V(2) |
| 支付幂 \alpha | (1 1) | (0 0) | (1 1 - 1) | (0 0 0) | (1 1 1 0) | (1 0 1 - 1) |
| 符号矩阵 S | 1 | 1 | 1 | 1 | 1 | 1 |
| 指示幂 A | (1 1) | (1 1) | (1 1 - 1) | (1 1 - 1) | (0 1 0 1) | (0 1 0 1) |
| 阈值 a | D_{X_s}(T_1, T)K | D_{X_s}(T_1, T_1)K | K | K | D_{X_s}(T_1, T)K | D_{X_s}(T_1, T_1)K |
| 价格 | (V(1) - D_{X_s}(T_1, T)K V(2)) / D_{X_s}(T_1, T) | | V(1) - K V(2) | | (V(1) - D_{X_s}(T_1, T)K V(2)) / D_{X_s}(T_1, T) |

表 8.1 用于计算规格 (8.82) 至 (8.84) 价格的 M-二元输入

| Equation | (8.85) | | (8.86) | | (8.87) | | (8.88) | |
|---|---|---|---|---|---|---|---|---|---|
| 资产数量 N = | 1 | | 4 | | 2 | | 2 | |
| 支付维度 n = | 1 | | 4 | | 2 | | 2 | |
| 观察次数 M = | 1 | | 1 | | 1 | | 1 | |
| 行权维度 m = | 1 | | 1 | | 1 | | 1 | |
| 资产索引映射 T(i) = | 6 | | (1 4 5 7) | | (3 5) | | (8 9) | |
| 时间索引映射 K(k) = | 1 | | 1 | | 1 | | 1 | |
| | V^(1) | V^(2) | V^(1) | V^(2) | V^(1) | V^(2) | V^(1) | V^(2) |
| 支付幂 \alpha | 1 | 0 | (1 1 - 1 1) | (1 1 - 1 0) | (1 1) | (0 0) | (1 - 1) | (1 0) |
| 符号矩阵 S | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 指示幂 A | 1 | 1 | (0 0 0 1) | (0 0 0 1) | (1 1) | (1 1) | (0 - 1) | (0 - 1) |
| 阈值 a | K | K | K | K | D_{X_i}(T_i, T) K | D_{X_i}(T_i, T) K | (1 + \delta) K | (1 + \delta) K |
| 价格 | V^(1) - K V^(2) | | V^(1) - \bar{K} V^(2) | | \frac{X_0(V^{(1)} - D_{X_i}(T_i, T) K V^{(2)})}{D_{X_i}(T_i, T)} | | X_0(V^{(1)} - (1 + \delta) K V^(2)) |

表 8.2 用于计算规格 (8.85) 至 (8.88) 价格的 M-二元输入

变量（例如债券、利率、汇率、股票价格）可以显式计算。然而，连续复利储蓄账户（其作为通常被视为风险中性度量的计价货币，模拟在此度量下进行）的分布在状态变量中不是马尔可夫的。因此，模拟改为在 *离散滚动即期度量* 下进行，其计价货币由一种策略组成：将投资滚动到模拟时间线上下一个日期到期的零息债券。$^{13}$ 在这种情况下，使用显式解消除了所有离散化偏差，即，无论模拟中是有一个 10 年的时间步长，还是 1000 个每个 0.01 年的时间步长，即今后 10 年某一时间的利率分布都是正确的。注意，随着时间步长趋于零，离散滚动即期度量趋近于连续滚动即期度量。

### 8.6.1 单币种利率动态模拟

记 $t_i, 0 \le i \le M$ 为时间线上我们希望模拟利率动态的点。模拟过程如下：对于每个时间步长，

- 1. 在离散滚动即期度量下生成状态变量增量。
- 2. 传播状态变量。
- 3. 传播计价货币过程。

### 步骤 1：状态变量增量

根据离散滚动即期度量的定义，在此度量下给定 $z_j(t_i)$ 时 $z_j(t_{i+1})$ 的条件分布对应于时间 $t_{i+1}$ 远期度量下的条件分布。根据 (8.50)，状态变量增量

```
$\Delta z_j(t_i) = z_j(t_{i+1}) - z_j(t_i)$ (8.103)
```

have the distribution

```
$\Delta z_j(t_i) \overset{P_{t_{i+1}}}{\sim} \mathcal{N} \left( \int_{t_i}^{t_{i+1}} \frac{\nu_j^2(u)}{a_j} e^{a_j u} du, \int_{t_i}^{t_{i+1}} \nu_j^2(u) e^{2a_j u} du \right)$ (8.104)
```

i.e. we can simulate the $\Delta z_j(t_i)$ as independent, normally distributed random variables with mean and variance as given in (8.104).

13 通过增加一个额外的状态变量，连续复利储蓄账户也可以显式模拟。然而，这会增加计算开销，但没有实际收益。

### 步骤 2：传播状态变量

Given \(\Delta z_j(t_i)\) and \(z_j(t_i)\), we can calculate \(z_j(t_{i+1})\) using (8.103).

### 步骤 3：传播计价货币过程

The value at time \(t_i\) of the discrete rollover account is given by

```
\(A(t_i) = \prod_{k=1}^i B(t_{k-1}, t_k)^{-1}\) (8.105)
```

Thus, to propagate the numeraire process from time \(t_i\) to \(t_{i+1}\), we have

```
\(A(t_{i+1}) = \frac{A(t_i)}{B(t_i, t_{i+1})} = \frac{A(t_i)}{\mathcal{A}(t_i, t_{i+1})} e^{\mathcal{B}(t_i, t_{i+1}) \cdot x(t_i)}\) (8.106)
```

with the deterministic functions \(\mathcal{A}\) and \(\mathcal{B}\) given by (8.24) and (8.25). Note that \(\mathcal{B}(t_i, t_{i+1}) z(t_i)\) is to be interpreted as the sum product between two vectors.

### 8.6.2 多币种联合模拟

In a joint simulation in several currencies, all dynamics must be simulated under one chosen probability measure. We choose this measure to be the domestic discrete rolling spot measure. Thus, in general, we need the dynamics of the foreign state variables \(\bar{z}_j(t)\) under domestic forward measures. Analogously to the domestic case, we have

```
\(d\bar{z}_j(t) = \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{P}^{(j)}(t)\) (8.107)
```

Applying (8.62) and (8.63), this becomes

```
\(\begin{aligned} d\bar{z}_j(t) &= \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{P}^{(j)}(t) - \bar{\nu}_j(t) e^{\bar{\alpha}_j t} \sigma_X^{(j)}(t) dt \\ &= \bar{\nu}_j(t) e^{\bar{\alpha}_j t} dW_\mathbb{T}^{(j)}(t) + \frac{\bar{\nu}_j(t) u_j}{a_j} e^{\bar{\alpha}_j t} \left( e^{-a_j(T_i - t)} - 1 \right) dt - \bar{\nu}_j(t) e^{\bar{\alpha}_j t} \sigma_X^{(j)}(t) dt \end{aligned}\) (8.108)
```

so for the foreign state variable increments we have the distribution

```
\(\Delta \bar{z}_j(t_i) \stackrel{\mathbf{P}_{t_{i+1}}}{\sim} \mathcal{N} \left( \int_{t_i}^{t_{i+1}} \bar{\nu}_j(u) e^{\bar{\alpha}_j u} \left( \frac{\nu_j(u)}{a_j} \left( e^{-a_j(t_{i+1}-u)} - 1 \right) - \sigma_X^{(j)}(u) \right) du, \int_{t_i}^{t_{i+1}} \bar{\nu}_j^2(u) e^{2\bar{\alpha}_j u} du \right)\) (8.109)
```

However, since the same \(j\)-th component of the driving Brownian motion determines the evolution of \(\Delta \bar{z}_j(t_i)\) and \(\Delta z_j(t_i)\), these two random variables are correlated. To determine the correlation coefficient, note first that

\(\text{Var}[\Delta z_j(t_i) + \Delta \bar{z}_j(t_i)] = \text{Var}[\Delta z_j(t_i)] + \text{Var}[\Delta \bar{z}_j(t_i)] + 2\text{Corr}[\Delta z_j(t_i), \Delta \bar{z}_j(t_i)] \sqrt{\text{Var}[\Delta z_j(t_i)]\text{Var}[\Delta \bar{z}_j(t_i)]}\) (8.110)

By Itô's Lemma and the properties of stochastic integrals, it further holds that

\(\text{Var}[\Delta z_j(t_i) + \Delta \bar{z}_j(t_i)] = \int_{t_i}^{t_{i+1}} (\nu_j(u)e^{\alpha \cdot u} + \bar{\nu}_j(u)e^{\bar{\alpha} \cdot u})^2 du\) (8.111)

allowing us to solve (8.110) for \(\text{Corr}[\Delta z_j(t_i), \Delta \bar{z}_j(t_i)]\).

The terminal forward exchange rate \(X(t)\bar{B}(t, \overline{T})/B(t, \overline{T})\) is a martingale under the terminal forward measure, i.e.

\(\frac{X(t)\bar{B}(t, \overline{T})}{B(t, \overline{T})} = \frac{X(0)\bar{B}(0, \overline{T})}{B(0, \overline{T})} \exp \left\{ \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du \right\}\) (8.112)

Define the state variable \(x\) for the terminal forward exchange rate as

\(x(t) := \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_0^t (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.113)

Then the state variable increment from time \(t_i\) to time \(t_{i+1}\) is

\(\Delta x(t_i) = \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) dW_{\mathbf{T}}(u) - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.114)

These increments are normally distributed with variance

\(\int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.115)

The expectation of \(\Delta x(t_i)\) under \(\mathbf{P}_{t_{i+1}}\) (i.e., the discrete rolling spot measure under which the Monte Carlo simulation is being conducted) is given by

\(\int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) (\sigma_B(u, T_{i+1}) - \sigma_B(u, \overline{T})) du - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T}))^2 du\) (8.116)





同样，考虑国内股票资产 \(X_j\) 的远期终值价格，

```
\(\frac{X_j(t)D_{X_j}(t, \overline{T})}{B(t, \overline{T})} = \frac{X_j(0)D_{X_j}(0, \overline{T})}{B(0, \overline{T})} \exp \left\{ \int_0^t (\sigma_{X_j}(u) - \sigma_B(u, \overline{T})) dW_{\overline{T}}(u) - \frac{1}{2} \int_0^t (\sigma_{X_j}(u) - \sigma_B(u, \overline{T}))^2 du \right\} \tag{8.117}\)
```

相应状态变量的增量为

```
\(\Delta x_j(t_i) = \int_{t_i}^{t_{i+1}} (\sigma_{X_j}(u) - \sigma_B(u, \overline{T})) dW_{\overline{T}}(u) - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_{X_j}(u) - \sigma_B(u, \overline{T}))^2 du \tag{8.118}\)
```

它们服从正态分布，方差为

```
\(\int_{t_i}^{t_{i+1}} (\sigma_{X_j}(u) - \sigma_B(u, \overline{T}))^2 du \tag{8.119}\)
```

在 \(\mathbf{P}_{t_{i+1}}\) 下，\(\Delta_{T_j}(t_i)\) 的期望由以下给出

```
\(\int_{t_i}^{t_{i+1}} (\sigma_{X_j}(u) - \sigma_B(u, \overline{T})) (\sigma_B(u, T_{i+1}) - \sigma_B(u, \overline{T})) du - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_{X_j}(u) - \sigma_B(u, \overline{T}))^2 du \tag{8.120}\)
```

对于外国股票资产 \(\tilde{X}_j\)，有

```
\(\frac{\tilde{X}_j(t)D_{\tilde{X}_j}(t, \overline{T})}{B(t, \overline{T})} = \frac{\tilde{X}_j(0)D_{\tilde{X}_j}(0, \overline{T})}{B(0, \overline{T})} \exp \left\{ \int_0^t (\sigma_{\tilde{X}_j}(u) - \bar{\sigma}_B(u, \overline{T})) dW_{\overline{T}}(u) - \frac{1}{2} \int_0^t (\sigma_{\tilde{X}_j}(u) - \bar{\sigma}_B(u, \overline{T}))^2 du \right\} \tag{8.121}\)
```

因此，相关状态变量增量 \(\Delta \tilde{x}_j(t_i)\) 的方差为

```
\(\int_{t_i}^{t_{i+1}} (\sigma_{\tilde{X}_j}(u) - \bar{\sigma}_B(u, \overline{T}))^2 du \tag{8.122}\)
```

且其在 \(\mathbf{P}_{t_{i+1}}\) 下的期望（在从外国到国内离散滚动即期测度的额外测度变更后）由以下给出（注意 \(\sigma_X(u)\) 是即期汇率波动率）

```
\(\int_{t_i}^{t_{i+1}} (\sigma_{\tilde{X}_j}(u) - \bar{\sigma}_B(u, \overline{T})) (\sigma_B(u, T_{i+1}) - \sigma_B(u, \overline{T} - \sigma_X(u))) du - \frac{1}{2} \int_{t_i}^{t_{i+1}} (\sigma_{\tilde{X}_j}(u) - \bar{\sigma}_B(u, \overline{T}))^2 du \tag{8.123}\)
```

最后，为了模拟联合正态分布状态变量 \(\tilde{z}_j, \tilde{z}_k, x_t, \bar{x}_{tm}\) 的系统，请注意相关协方差由波动率函数乘积的积分给出。因此，例如，

\(\text{Cov}[\Delta z_j(t_i), \Delta \tilde{z}_k(t_i)] = \int_{t_i}^{t_{i+1}} \nu_j(u)e^{z_j u} \tilde{\nu}_k(u)e^{\tilde{z}_k u} du \quad (8.124)\)
\(\text{Cov}[\Delta z_j(t_i), \Delta \pi(t_i)] = \int_{t_i}^{t_{i+1}} \nu_j(u)e^{z_j u} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) du \quad (8.125)\)
\(\text{Cov}[\Delta \pi(t_i), \Delta \bar{x}_{tm}(t_i)] = \int_{t_i}^{t_{i+1}} (\sigma_X(u) + \bar{\sigma}_B(u, \overline{T}) - \sigma_B(u, \overline{T})) (\sigma_{\bar{x}_m}(u) - \bar{\sigma}_B(u, \overline{T})) du \quad (8.126)\)

其余组合以类似方式构建。

多货币模拟因此按以下方式进行：对于每个时间步，

- 在离散滚动即期测度下生成（相关的）状态变量增量。
- 传播状态变量。
- 使用 (8.106) 传播本位币过程。

## 8.7 实现蒙特卡洛模拟

遵循面向对象编程范式，第7章中引入的用于蒙特卡洛模拟的类和模板保持不变，仅替换表示随机模型的类，即类 GeometricBrownianMotion（表示由几何布朗运动驱动的多资产 Black/Scholes 模型）被类 GaussMarkovWorld 替换。因此，将独立标准正态随机变量的 Array<double,2> x 映射到基础金融变量随机路径实现的模型特定映射，在 GaussMarkovWorld 的公共 operator() 中实现，即

```
void GaussMarkovWorld::
operator()(const Array<double,2>& underlying_values,
           Array<double,1>& numeraire_values,
           const Array<double,2>& x,
           const TermStructure& ts,
           int numeraireIndex);
(8.127)
```

这在给定本位币资产相关的鞅测度下生成所选基础金融变量路径的一个实现。14 operator numeraireIndex 决定在哪种测度下生成路径。`numeraire_index` 为零表示在国内离散滚动即期测度下模拟。负的 `numeraire_index` 表示在外国离散滚动即期测度下模拟，即 -i 对应第 i 种外币。在此情况下，（与所有其他情况一样），本位币的价值仍以国内货币表示。正的 `numeraire_index` 表示在以国内货币计价的第 i 种风险资产作为本位币相关的鞅测度下模拟。请注意，在连续滚动即期鞅测度 P 下的模拟未实现，因为连续复利储蓄账户的价值在为 Gauss/Markov HJM 模型选定的状态变量中不是马尔可夫的——将需要一个额外的状态变量，增加计算工作量却没有明显收益。

14 请注意，GeometricBrownianMotion 提供的另一个重载版本的 operator()，它在以确定性债券价格作为本位币相关的鞅测度下生成金融变量路径的实现，在随机利率的背景下不适用。

operator() 将金融变量的路径放置在（资产 × 时间点）数组 underlying_values 中，资产的顺序与使用公共成员函数将它们放置在可报告资产列表中的顺序相同。

```
int GaussMarkovWorld::
set_reporting(int currency_index,
int asset_index,
double maturity = -1.0);
```

该函数在上面第 8.5 节中介绍。15 函数返回的整数给出了 underlying_values 第一维中的索引，通过该索引可以访问生成的可报告资产路径。

operator() 将本位币资产在所有时间点上的价值路径放置在数组 numeraire_values 中。operator() 的参数 const TermStructure& ts 为兼容性目的（与 GeometricBrownianMotion）保留，对 operator 的行为没有影响，因为所有所需的初始期限结构都包含在构成 GaussMarkovWorld 的 GaussianEconomy 实例中。

最后，驱动随机变量的实现通过参数 const Array<double,2>& x 传递给 operator()，它引用一个（因子数 × 时间步数）的独立标准正态随机变量数组。如第7章所讨论，这些可以是“独立”的伪随机变量，或来自（因子数 × 时间步数）维准随机序列的单个实现。因子数是每个时间步状态变量增量的方差/协方差矩阵的最大秩，在 GaussMarkovWorld 的成员函数 set_timeline() 中设置，如下文所述。此数可通过成员函数 int factors() 访问。

假设现在我们希望通过蒙特卡洛模拟对收益 (8.83) 和 (8.88) 进行定价。假设进一步，(8.83) 的组成 M-Binaries A1FX 和 B1FX 已按清单 B.6 设置，(8.88) 的组成 M-Binaries AIquanto 和 BIquanto（带有 MBinaryPayoffs A1Qpayoff 和 B1Qpayoff）已以类似方式设置。如清单 8.7 所示，我们首先

```
MCPayoffList mclist;
boost::shared_ptr<MCPayoffList> calloptionIFX(new MCPayoffList);
calloptionIFX->push_back(A_IFXpayoff);
calloptionIFX->push_back(B_IFXpayoff,-strikeIFX);
mclist.push_back(calloptionIFX);
boost::shared_ptr<MCPayoffList> calloptionIQ(new MCPayoffList);
calloptionIQ->push_back(A_IQpayoff);
calloptionIQ->push_back(B_IQpayoff,-strikeIQ);
mclist.push_back(calloptionIQ,fxspot);
MCMapping<GaussMarkovWorld,Array<double,2> >
mc_mapping(mclist,world,*(world.get_economies()[0]->initialTS),
numeraire,index);
boost::function<Array<double,1> (Array<double,2>)> func =
boost::bind(&MCMapping<GaussMarkovWorld,Array<double,2> >::
mappingArray,
&mc_mapping,_1);
RandomArray<ranlib::NormalUnit<double>,double>
randomContainer(normalRNG,world.factors(),world.number_of_steps());
MCGeneric<Array<double,2>,
Array<double,1>,
Array<double,ranlib::NormalUnit<double>,double> >
mc(func,randomContainer);
MCGatherer<Array<double,1> > mcgathcer(number_of_options);
size_t n = minpaths;
while (mcgathcer.number_of_simulations()<maxpaths) {
mc.simulate(mcgathcer,n);
n = mcgathcer.number_of_simulations();
}
```

## 清单 8.7：在 Gauss/Markov HJM 模型中通过蒙特卡洛对 M-Binaries 进行定价。

将分别对应 (8.83) 和 (8.88) 的组成 MBinaryPayoffs 组合在单独的 MCPayoffList 中，然后将每个列表添加到用于创建 MCMapping 的 MCPayoffList mclist 中——MCPayoffList 和 MCMapping 是第7章中介绍的类和模板。然后我们如第7章一样构建 MCGeneric 的实例 mc，并通过调用 mc.simulate() 运行蒙特卡洛模拟。包含清单 8.7 中步骤的完整工作示例程序可在本书网站的 MBinaryGaussianTest.cpp 中找到。

### 8.7.1 传播状态变量并计算金融变量的实现

传播状态变量并计算金融变量实现的功能在 GaussMarkovWorld 的四个成员函数/算子中实现。如上文所述，operator() 生成通过 set_reporting() 选定的金融



```cpp
void GaussMarkovWorld::
propagate_state_variables(const Array<double,2>& x)
{
  int j;
  Array<double,1> current_x(number_of_state_variables);
  // propagate state variables, loop over time line
  for (j=1;j<state_variables.extent(second_dim);j++) {
    /* ordering: interest rate & asset state variables for each economy
       first, then exchange rate state variables term structure state
       variables are defined under the native currency spot measure all
       asset and exchange rate state variables are defined under the
       domestic terminal measure */
    current_x = x(Range(0,max_rank-1),j-1);
    mvn[j-1]->transform_random_variables(current_x);
    state_variables(Range::all(),j) =
     (*state_variables)(Range::all(),j-1)
     + (*state_variable_drifts)(Range::all(),j-1) + current_x; }
}
```

清单 8.8 在蒙特卡洛模拟中传播高斯/马尔可夫 HJM 模型的状态变量。

变量和本位币资产。这些金融变量要么是零息债券、终期远期汇率或权益资产的终期远期价格，分别通过 (8.26)、(8.112)-(8.113) 和 (8.117)-(8.118) 从状态变量计算得出。状态变量由私有成员函数生成

```
void propagate_state_variables(const Array<double,2>& x); (8.129)
```

属于 GaussMarkovWorld。该函数由 operator() 调用，后者将其传递驱动路径实现生成的随机变量数组 x。如清单 8.8 所示，状态变量通过沿路径添加状态变量增量来传播，例如

x(t_{i+1}) = x(t_i) + \Delta x(t_i), (8.130)

其中，状态变量在模拟度量下服从联合正态分布。状态变量增量的期望随所选模拟度量/本位币而变化，并包含在数组 `state_variable_drifts` 中（维数为状态变量数 × 过程时间步数），在使用成员函数 `set_numeraire()` 选择模拟度量/本位币时，该数组会填入相应的值。状态变量增量的方差/协方差矩阵不依赖于本位币；因此，它在成员函数 `set_timeline()` 中初始化。

### 8.7.2 初始化方差/协方差矩阵和状态变量漂移

GaussMarkovWorld 的公共成员函数，

```
bool set_timeline(const Array<double,1>& timeline); (8.131)
```

设置模拟时间轴，即将要模拟状态变量（进而模拟所选金融变量）的时间点。对于每个时间步，它创建 MultivariateNormal 类的一个实例，表示具有零均值和状态变量增量方差/协方差矩阵的联合正态分布，该矩阵填充了根据 (8.124)-(8.126) 等计算出的值。通过调用 MultivariateNormal 的相应成员函数，即

```
mvn[j-1]->transform_random_variables(current_x); (8.132)
```

在清单 8.8 中，输入的独立随机变量被转换为具有正确协方差的随机变量。16

此外，set_timeline() 适当调整数组 state_variables（用于存储状态变量实现）和 state_variable_drifts 的大小，初始化（时点零的）终期远期汇率和权益价格，并调用 set_numeraire(current_numeraire) 以刷新 state_variable_drifts 中包含的状态变量增量期望。如果模拟是在国内离散滚动即期鞅度量下进行的，则这些期望在 set_numeraire() 中根据方程 (8.104)、(8.109)、(8.116)、(8.120) 和 (8.123) 计算。如果选择了不同的本位币，则将相应的度量变化应用于 state_variable_drifts。请注意，状态变量增量期望和协方差的计算表达为对向量值波动函数求和乘积的积分，与第 8.4.2 节一样，因此——如同第 8.5 节一样——这些计算的实现也抽象化了波动函数的具体规范（例如 ConstVol、ExponentialVol 或 PiecewiseVol）17，方法是将波动积分计算封装在抽象基类 DeterministicAssetVol 的三个虚拟成员函数中。对于涉及状态变量 z_j 或 \tilde{z}_j 的计算，DeterministicAssetVol 的纯虚拟成员函数为，

```
boost::shared_ptr<DeterministicAssetVol> component_vol(int i) const; (8.133)
```

```
// world is an instance of GaussMarkovWorld
world.set_reporting(0,0);
world.set_reporting(0,1).world_time_horizon();
// random_container is an instance of the appropriate RandomArray
// class for generating paths for LS regression
MCTrainingPaths<GaussMarkovWorld::RandomArray<...> > >
training_paths(world,T, train_random_container,
*(domestic_economy.initialTS()), numeraire_index);
// create basis functions
std::vector<boost::function<double (const Array<double,1>&,
const Array<double,2>&)> >
basisfunctions;
array<int,1> p(2);
// basis functions as polynomials in terminal forward equity price
p[0] = 0;
for (int i(0); i<degree; i++) {
p[0] = i;
add_polynomial_basis_function(basisfunctions,p); }
// similarly, create basis functions as polynomials in terminal ZCB &
spot equity price /
...
/* Create payoff. BlackScholesAsset inputs are not used by Monte Carlo
payoff from Mopt */
exotics::ProductOption Mopt (*(domestic_economy.underlying()[0],
*(domestic_economy.underlying()[0]),
T(0), world.time_horizon()), strike,
*domestic_economy.initialTS());
boost::function<double (const Array<double,1>&, const Array<double,2>&)>
payoff = boost::bind(exotics::ProductOption::early_exercise_payoff,
& Mopt, _1, _2);
// Create exercise strategy & LS regression
RegressionExerciseStrategy<LS> regression;
RegressionExerciseBoundary boundary(T, training_paths.state_variables(),
training_paths.numeraire(),
payoff, basisfunctions);
LSExerciseStrategy<RegressionExerciseBoundary> exercise_strategy(boundary);
```

清单 8.9：在高斯/马尔可夫 HJM 模型中估计美国看跌期权的行权边界。

### 8.7.3 具有提前行权特征的期权

从概念上讲，第 7.7.1 节所述的用于定价具有提前行权特征的工具的回归算法，并不特定于第 7 章所聚焦的（多资产）Black/Scholes 模型上下文。因此，如果在第 7 章实现回归算法的 C++ 模板中正确应用了泛型编程原则，那么这些模板在当前上下文中也应无需修改即可工作。

16 有关 MultivariateNormal 类的讨论，参见第 57 页。
17 请注意，这些波动函数意味着模型在状态变量方面是马尔可夫的。如果选择不同的波动函数，必须确保保持这一属性。
18 选择成员函数 component_vol() 是因为这是向量值 HJM 波动函数的第 i 个分量，所有其他分量均设为零。

```
// instantiate objects for MC simulation
MCMapping<GaussMarkovWorld, Array<double, 2> >
mc_mapping(exercise_strategy,
    world, (mc.numeraires().initial_ITS()), numeraires_index);
boost::function<double(const Array<double, 2>&)>
func = boost::bind(&MCMapping<GaussMarkovWorld, Array<double, 2> >::mapping,
    &mc_mapping, _1);
MCGeneric<Array<double, 2>, double, RandomArray<...> > >
MC(func, random_container);
MCGatherer mc_gatherer;
size_t n = simulations;
cout << "" << "Simulations, MC value, 95% CI lower bound, 95% CI upper bound"
    << endl;
while (mc_gatherer.number_of_simulations() < maxpaths) {
    mc.simulate(exercise_strategy);
    cout << " " << mc_gatherer.number_of_simulations() << " '," << mc_gatherer.mean()
    << " '," << mc_gatherer.mean() - mc_gatherer.stdev() << " ',"
    << mc_gatherer.mean() + mc_gatherer.stdev() << endl;
    cout << endl;
    n = mc_gatherer.number_of_simulations();
    std::cerr << n << endl; }
```

清单 8.10：在高斯/马尔可夫 HJM 模型中通过蒙特卡洛方法定价美国看跌期权。

在高斯/马尔可夫 HJM 模型的蒙特卡洛模拟中。事实确实如此，如清单 8.9 和 8.10 所示。19 与第 7.7.2 节一样，模板 MCtrainingPaths 用于创建底层金融变量和本位币的“训练路径”，这是延续价值回归估计器 LongstaffSchwartzExerciseBoundary 或 RegressionExerciseBoundary 的构造函数所要求的（清单 8.9 使用的是后者）。与第 7.7.2 节中 MCTrainingPaths 的实例化不同，现在表示底层随机过程的类是 GaussMarkovWorld，而不是 GeometricBrownianMotion。由于本示例中要估值的期权是国内权益资产的美国看跌期权，因此由 GaussMarkovWorld“报告”的金融变量（通过调用成员函数 set_reporting()）被设置为底层权益资产的终期远期价格和相应的到期零息债券，以便在必要时恢复权益资产的即期价格。

接下来，需要指定一组用于延续价值回归的基函数。遵循 Longstaff 和 Schwartz (2001) 的文章，在本示例中，我们使用模拟金融变量（终期远期价格和到期零息债券）的多项式，允许对两个变量各自以及它们的乘积（即权益资产的即期价格）使用不同次数的多项式。如表 8.3 所示的结果，回归逼近最优行权边界的质量，对于给定的数量

19 用于生成表 8.3 中数字的完整可运行示例程序可在网站上的文件 LSMCMHJM.cpp 中找到。





| 远期 | 零息债券 | 即期 | 训练路径 | 蒙特卡洛值 | 远期 | 零息债券 | 即期 | 训练路径 | 蒙特卡洛值 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 1000 | 49.60 | 0 | 0 | 0 | 1000 | 52.02 |
| 0 | 0 | 2 | 10000 | 49.65 | 0 | 2 | 2 | 10000 | 52.04 |
| 0 | 0 | 2 | 200000 | 49.66 | 0 | 2 | 2 | 200000 | 52.08 |
| 0 | 2 | 0 | 1000 | 48.95 | 2 | 0 | 2 | 1000 | 50.56 |
| 0 | 2 | 0 | 10000 | 48.70 | 2 | 0 | 2 | 10000 | 50.33 |
| 0 | 2 | 0 | 200000 | 48.61 | 2 | 0 | 2 | 200000 | 50.62 |
| 2 | 0 | 0 | 1000 | 42.01 | 2 | 2 | 0 | 1000 | 47.76 |
| 2 | 0 | 0 | 10000 | 47.04 | 2 | 2 | 0 | 10000 | 50.91 |
| 2 | 0 | 0 | 200000 | 50.06 | 2 | 2 | 0 | 200000 | 51.35 |
| 2 | 2 | 2 | 1000 | 51.99 | 1 | 2 | 2 | 1000 | 52.04 |
| 2 | 2 | 2 | 10000 | 52.07 | 1 | 2 | 2 | 10000 | 52.07 |
| 2 | 2 | 2 | 200000 | 52.11 | 1 | 2 | 2 | 200000 | 52.11 |
| 3 | 3 | 3 | 1000 | 50.46 | 1 | 2 | 3 | 1000 | 51.34 |
| 3 | 3 | 3 | 10000 | 38.65 | 1 | 2 | 3 | 10000 | 49.70 |
| 3 | 3 | 3 | 200000 | 45.07 | 1 | 2 | 3 | 200000 | 50.78 |

表 8.3 基于 Longstaff/Schwartz 行权策略、不同多项式基函数和不同训练路径数量的美式看跌期权次优值。MC 值基于每条路径 60 个时间步的 3276000 条路径计算得出；给定值周围的 95% 置信区间为 ±0.107。对应欧式期权的价格为 46.66。

训练路径数，取决于对基函数进行恰当且精简的选择。20 如果选择数量较少但不太合适的基函数，则得到的美式期权蒙特卡洛估计值将收敛到较低值。如果选择数量庞大因而不够精简的基函数，则需要大量得多的训练路径才能获得延续价值的良好回归估计，因此如果训练路径数量过低，蒙特卡洛估计值将收敛到较低值。

给定由在 GaussMarkovWorld 上实例化的 McTrainingPaths 生成的股票资产终端远期价格路径和终端期限零息债券价格路径，针对即期股票价格的美式看跌期权是这些基础金融变量乘积上的期权，其提前行权收益在类 exotics::ProductOption 中实现。由于本示例中使用的是类 RegressionExerciseBoundary，因此成员函数

20 请回顾，由基于回归的算法产生的提前行权规则是次优的，因此得到的美式期权价值蒙特卡洛估计值收敛到“真”值的下界。因此，美式期权的较高估计值（置信界限除外）意味着更好的近似质量。

```
exotics::ProductOption::
early_exercise_payoff(const Array<double, 1>& T,
const Array<double, 2>& history)
const;
(8.134)
```

该函数将包含截至要评估提前行权的时间点的时间轴的数组 T，以及截至该点的（两个）基础金融变量路径的数组 history 作为参数，尽管只需要路径历史记录中的最后几个条目来评估提前行权收益。21

给定 RegressionExerciseBoundary 的一个实例，以与第 7.7.2 节相同的方式构建模板 LSExerciseStrategy 的一个实例，然后这使我们能够实例化 MCMapping，随后实例化 MCGeneric，并使用成员函数 simulate() 运行蒙特卡洛模拟，其结果收集在 MCGatherer 的一个实例中。

# C++ 与 Microsoft Excel 的接口

## A.1 XLW 项目

在为定量金融应用开发代码时，能够专注于核心功能而非图形用户界面、数据输入和输出是很有帮助的。本书始终采用这种方法。但是，为了在实践中使用此代码，必须提供一些相当方便的接口。一种方法是使用 Microsoft Excel 作为接口，并通过在 XLL 动态链接库中将其“封装”为 Excel 加载项函数，使用户能够访问使用 C++ 开发的功能。

直接使用 Excel C API（应用程序编程接口）并不简单，但幸运的是，有一个开源应用程序可以根据用户提供的满足一组简单约定的 C++ 函数自动生成该 API 代码。这就是 XLW 项目，当前发布版本为 5.0，可在 `xlw.sourceforge.net` 上获得。

就我们的目的而言，只需从 XLW 项目提供的最简单示例开始进行修改即可；安装 XLW 后，它位于 `xlw/examples/Start Here – Example` 下，子文件夹 `vc10` 包含一个 Visual Studio 解决方案文件，该文件适用于 Microsoft Visual C++ 2010 Express，<sup>1</sup> 名为 `FirstExample.sln`。此解决方案包含两个项目，`XLL` 和 `RunInterfaceGenerator`。项目 `XLL` 的输出是 `XLL` 动态链接库。其输入由两个 C++ 源文件组成，`Test.cpp` 和 `xlwTest.cpp`。前者包含实际的 C++ 函数，这些函数成为可以从 Excel 调用的动态链接库函数。这些函数在头文件 `Test.h` 中声明。`xlwTest.cpp` 由项目 `RunInterfaceGenerator` 从 `Test.h` 自动生成，该项目使用 `MAKE` 文件在 `Test.h` 上运行 XLW 实用程序 `InterfaceGenerator.exe`。因此，`xlwTest.cpp` 包含用于使用 Excel API 将 `Test.cpp` 中的 C++ 函数转换为可从 Excel 调用的动态链接库函数的自动生成的 C++ 代码。

`Test.cpp` 中的 C++ 函数是全局（即非成员）函数。用作函数参数的 C++ 内置数据类型是 `short`、`int`、

<sup>1</sup> 截至撰写本文时，Visual Studio Express 2012 尚未受到 XLW 支持。但是，如果对 Visual Studio 项目文件中的路径进行适当修改，本节讨论的示例可以使用 Visual Studio Express 2012 构建和运行。

```
short // echoes a short
EchoShort(short x // number to be echoed
{
    return x;
}
MyMatrix EchoMat(const MyMatrix& EchoEe)
{
    return EchoEe;
}
double // computes the circumference of a circle
Circ(double Diameter //the circle's diameter
{
    return Diameter* 3.14159;
}
```

清单 A.1: XLW 示例源文件 Test.cpp 的摘录

unsigned long 和 double。用作函数返回值的 C++ 内置数据类型是上述所有类型，以及 bool。此外，标准库字符串作为参数和返回值受支持，形式为 std::string 和 std::wstring。对于作为函数参数和返回值的数组，XLW（作为一个随时间发展的开源开发工作）提供了几种替代方案。Test.cpp 包含使用 MyArray、MyMatrix、NEMatrix 和 CellArray 的函数。MyArray 是 std::vector<double> 的同义词。2 MyMatrix 和 NEMatrix 是 XLW 类 NCMatrix 的同义词，后者是双精度矩阵。CellMatrix 是 CellValues 的矩阵，其中 CellValue 是定义接口（在 XLW 文件 CellValue.h 中指定）的抽象基类，用于封装任意类型 Excel 单元格内容的 C++ 类。它包括允许确定单元格内容类型的成员函数，

```
virtual bool IsANumber () const = 0;
virtual bool IsBoolean () const = 0;
virtual bool IsEmpty () const = 0;
virtual bool IsError () const = 0;
```

并重载类型转换运算符以访问单元格内容的值，

```
virtual operator std::string () const = 0;
virtual operator std::wstring () const = 0;
virtual operator bool () const = 0;
virtual operator double () const = 0;
virtual operator unsigned long () const = 0;
```

赋值运算符= 被重载，以允许将 CellValue 赋值为

```
short // echoes a short
EchoShort(short x // number to be echoed
);

MyMatrix // echoes a matrix
EchoMat(const MyMatrix& Echoe // argument to be echoed
);

double // computes the circumference of a circle
Circ(double Diameter //the circle's diameter
);
```

清单 A.2: XLW 示例源文件 Test.h 的摘录

CellValue、std::string、std::wstring、double、unsigned long、bool 或 int，以及 C 样式的空终止字符串。CellValue 当前由单个派生类 MJCellValue 实现。

清单 A.1 给出了 Test.cpp 中三个函数的示例。EchoShort() 只是将其参数（一个 short）的值回显到 Excel，Circ() 给定圆的直径计算圆周长，EchoMat() 将矩阵（由 Excel 中的一个区域给出）回显到 Excel。对于后者，请注意，由于 EchoMat() 是一个数组值函数，必须从 Excel 以此方式调用它，即选择适当大小的输出区域并按 <Ctrl><Shift><Enter> 而不是仅按 <Enter>。有关函数的信息（当通过函数向导调用函数时在 Excel 中出现）可以通过在 Test.h 的函数声明中适当位置的注释来指定，如清单 A.2 所示。返回类型声明后的注释用于描述函数，例如 "computes the circumference of a circle"。每个函数参数声明后的注释用于描述该函数参数，例如 "the circle's diameter."。

让我们现在继续构建一个包含一些从 Excel 访问本书中开发的代码的简单示例的 XLW。这是在 FirstExample.sln 的修改版本中完成的，称为 ESXLWProject.sln。此解决方案及所有相关文件可从此书的网站下载。清单 A.3 显示了一个计算 Black/Scholes 欧式期权价格的函数，通过调用第 4 章开发的库代码实现。同样，在 ESXLWProject.cpp 中实现的函数 ESExcoxRossRubinstein() 和 ESExcoxRossRubinsteinAmerican() 分别计算第 3 章中介绍的 Cox/Ross/Rubinstein 模型下的欧式和美式期权价格。

作为数组值函数的示例，请考虑清单 A.4。函数 ESLogLinear() 将提供的折现因子到期时间线、提供的折现因子以及希望获得插值折现因子的到期时间向量作为其参数。这些折现因子由第 2 章介绍的类 TSLoglinear 中实现的对数线性插值计算得出，并作为 MyArray 双精度向量返回。这



```
double // Black/Scholes European option price
ESBlackScholes(double S // current price of underlying asset
               ,double k // exercise price
               ,double sigma // volatility of underlying asset
               ,double r // risk-free interest rate (continuously compounded)
               ,double T // time to maturity (in years)
               ,int callput // 1 for call, -1 for put
               )
{
  quantfin::ConstVol vol(sigma);
  quantfin::BlackScholesAsset stock(vol,S);
  return stock.option(T,k,r,callput);
}
```

清单 A.3：计算 Black/Scholes 欧式期权价格的函数，通过调用第 4 章开发的库代码实现

ESXLWProject.cpp 中的函数 ESLoglinearMatrix() 提供了一种替代实现，其中提供的贴现因子及其相关到期期限作为 MyMatrix 表传递给该函数。请注意，如果抛出异常，无论是由函数本身作为原始 C 风格字符串抛出（如 ESLoglinear() 中所示），还是通过函数调用的库代码抛出的标准库异常，则相关错误消息将显示在 Excel 的调用单元格中。例如，由实现 TSLoglinear 的代码抛出的异常，如果请求插值贴现因子的到期期限大于最长的提供到期期限，则显示错误消息 "cannot extrapolate"。

## A.2 QuantLib ObjectHandler

虽然 XLW 使得将计算封装为可从 Excel 调用的函数变得容易，但其缺点在于，此类计算创建的对象（即 C++ 类的实例）无法在每次函数调用之外持久化。然而，如果希望在电子表格中组装一组对象，然后将这些对象传递给其他函数以进行进一步计算，则这种持久化是必要的。例如，有人可能希望构建一个多货币高斯/马尔可夫 HJM 模型（如第 8 章所述），方法是首先构建代表各货币初始利率期限结构的对象、代表所需波动性函数的对象、汇率及其波动性的对象、各货币的股票资产等等。开源项目 QuantLib 提供了一个 ObjectHandler，它也可以与本书中展示的代码配合使用，使 C++ 类的实例在 Excel 对 XLL 函数的调用之间持久化。

ObjectHandler 包包含用于 Microsoft Visual Studio 的多个示例项目文件。位于 ObjectHandler 文件夹 ObjectHandler/Examples/xl 中的项目 ExampleXLStatic.vc9 创建一个单客户端 XLL

```
MyArray // log-linear interpolation given set of discount factors
ESLogLinear(
const MyArray&
given_times // timeline for supplied discount factors
,const MyArray&
given_discount_factors // supplied discount factors
,const MyArray&
target // times for which discount factors are desired
)
{
int i;
int n = given_times.size();
if (n != given_discount_factors.size())
throw("Timeline and discount arrays must have same dimension");
blitz::Array<double,1> T(n),B(n);
MyArray result(target.size());
for (i=0;i<n;++i) {
T(i) = given_times[i];
B(i) = given_discount_factors[i]; }
quantfin::TSLogLinear ts(T,B);
for (i=0;i<target.size();++i) result[i] = ts(target[i]);
return result;
}
```

清单 A.4：执行贴现因子对数线性插值的函数，通过调用第 2 章开发的库代码实现

使用 Microsoft Visual C++ 2010 Express 封装核心 ObjectHandler、其 Excel 绑定和特定对象代码。我们现在将修改此示例，使通过 XLL 提供的特定对象成为本书中介绍的 C++ 类的实例。³ 请注意，原始 ObjectHandler 示例项目 ExampleXLLStatic.vc9 嵌入在 Visual C++ 解决方案 ObjectHandler.vc9 中，该解决方案还创建所需的静态链接库（即 *.lib 文件）。为了在独立解决方案中构建修改后的项目，我们必须将所需的 *.lib 文件包含在项目中，即 xlsdk-vc90-mt.lib、aprutil-v90-mt-1.0.0.lib 和 apr-vc90-mt-0_1_0.lib。对于本书中介绍的 C++ 类，我们添加 Quantlib.lib。该项目的主 C++ 源文件是 addinstatic.cpp，它是从 ObjectHandler 包提供的原始文件修改而来。该文件中包含定义可从 Excel 调用的 XLL 函数的代码，以及将这些函数注册到 XLL 的代码。这些函数用于在 XLL 的对象存储库中创建、查询、修改、删除以及以其他方式操作对象。

这些函数通过在

中调用 Excel() 函数来注册。

function xlAutoOpen() 还执行额外的清理工作，并在打开 XLL 时调用。

```
Excel(xlfRegister, 0, 7, &xlDll,
// function code name
TempStrNoSize("\x0EohESTestObject"),
// parameter codes: char* (char*, long*, double*)
TempStrNoSize("\x05CCN##"),
// function display name
TempStrNoSize("\x0EohESTestObject"),
// comma-delimited list of parameters
TempStrNoSize("\x17objectID,integer,double"),
// function type
// 0 = hidden function,
// 1 = worksheet function,
// 2 = command macro
TempStrNoSize("\x011"),
// function category
TempStrNoSize("\x07Example"));
```

清单 A.5：向 XLL 注册函数

function xlAutoOpen() 还执行额外的清理工作，并在打开 XLL 时调用。

清单 A.5 显示了调用 Excel() 来注册函数 ohESTestObject()。关于 ohESTestObject() 的所需信息必须作为 Excel() 的第五个到第十个参数给出，每个参数都封装为 TempStrNoSize()。TempStrNoSize() 中的十六进制代码指定字符串的长度（即参数中的字符数。因此，参数 "CCN##" 包含 5 个字符，所以以 \x05 开头。参数 "ohESTestObject" 包含 14 个字符，14 的十六进制是 0x0E。第五个参数是函数代码名，即要向 XLL 注册的函数在 C++ 源代码中的名称。第六个参数列出了要注册的函数的返回值和参数的参数代码（按此顺序），以井号（#）结尾。参数代码在表 A.1 中给出。请注意，要注册的函数的返回值和所有参数都必须是指针。Excel() 的第七个参数是函数显示名，即从 Excel 调用该函数时使用的名称。它可以与函数代码名相同，但不必相同。第八个参数包含逗号分隔的参数名称列表，如果通过 Excel 的函数向导调用该函数，则会显示这些名称。第九个参数是函数类型，"1" 表示它是工作表函数。第十个参数是函数在函数向导中列出的类别。

现在考虑清单 A.6 中给出的函数 ohESTestObject() 的 C++ 代码，其任务是在 ObjectHandler 存储库中实例化一个 ESTestObject。该函数接受三个参数，char* objectID 指向包含对象标识符的字符串。long* input_int 指向一个长整数，double* input_double 指向一个

| 代码 | 参数类型 |
| :--- | :--- |
| C | char* |
| N | long |
| E | double* |
| L | bool* |
| P | OPER* |

表 A.1 参数代码用于 XLL 函数注册

```
// function to instantiate ESTestObject in the repository
DLLEXPORT char *ohESTestObject(
    char *objectID,
    long *input_int,
    double *input_double)
{
    boost::shared_ptr<ObjectHandler::FunctionCall> functionCall;
    try {
        functionCall = boost::shared_ptr<ObjectHandler::FunctionCall>
            (new ObjectHandler::FunctionCall("ohESTestObject"));
        boost::shared_ptr<ObjectHandler::ValueObject> valueObject(
            new ESTestValueObject(objectID, input_int, input_double));
        boost::shared_ptr<ObjectHandler::Object> object(
            new ESTestObject(valueObject, *input_int, *input_double));
        std::string returnValue =
            ObjectHandler::RepositoryXL::instance().storeObject(objectID,
            object);
    static char ret[XL_MAX_STR_LEN];
    ObjectHandler::stringToChar(returnValue, ret);
    return ret;
    } catch (const std::exception& e) {
        ObjectHandler::RepositoryXL::instance().logError(e.what(),
            functionCall);
    }
    return 0;
}}
```

double。该函数返回一个 char*，它将指向存储库中对象的标识符。

首先，为该函数创建一个 ObjectHandler::FunctionCall 实例。然后，创建一个 ESTestObject 并将其存储在存储库中。这分两步完成：首先创建 ObjectHandler 包所称的“值对象”，用于保存对象属性的名称及其值，然后将“值对象”传递给最终对象本身的构造函数（在本例中为 ESTestObject）。

因此，类 ESTestValueObject 派生自类 ObjectHandler





```cpp
DLLEXPORT double *ohESTestObjectQueryDouble(char *objectID,
                                             OPER *trigger)
{
    boost::shared_ptr<ObjectHandler::FunctionCall> functionCall;
    try {
        functionCall = boost::shared_ptr<ObjectHandler::FunctionCall>
            (new ObjectHandler::FunctionCall(*ohESTestObjectQueryDouble()));
        OH_GET_OBJECT(testObject, // name of variable to hold shared_ptr
                      objectID,     // object ID
                      ESTestObject  // C++ class of object
                     )
        static double ret;
        ret = testObject->double_value();
        return &ret;
    } catch (const std::exception &e) {
        ObjectHandler::RepositoryXL::instance().logError(e.what(),
                                                         functionCall);
    }
    return 0;
}
```

### 列表 A.7：在 ObjectHandler 仓库中查询对象

ler : ValueObject，请参阅 TestObject.hpp 中的类声明，且 ESTestObject 派生自类 ObjectHandler::Library Object<ESTestVal>。类 ESTestVal 用于保存实际对象数据，在此例中为一个 double 和一个 long 整数。一旦 ESTestObject 被实例化，它便通过调用（在列表 A.6 中）的函数存储在 ObjectHandler 仓库中。

```cpp
ObjectHandler::RepositoryXL::
    instance().storeObject(objectID, object);                          (A.3)
```

此函数的返回值是仓库中存储对象的标识符，并将其传回 Excel。随后可使用该标识符在后续的 XLL 函数调用中访问该对象，例如通过列表 A.7 中的函数 ohESTestObjectQueryDouble()。⁴ 此函数（如同与 ESTestObject 关联的全部代码）仅作为简单（但可工作）的示例，因为对象属性可以使用 ObjectHandler 提供的通用函数进行列出和查询。⁵ 该函数将对象标识符作为其第一个参数——通常应通过引用包含创建对象的 XLL 函数调用的工作表单元格来提供，以便 Excel 能够正确维护工作表重新计算依赖关系。第二个参数是一个可选的虚拟参数，对函数的求值方式没有影响（即变量 `trigger` 在 `ohESTestObjectQueryDouble()` 内未被使用）；相反，它作为一种强制重新计算依赖关系的方式，而 Excel 否则可能无法识别这些依赖关系。在列表 A.7 中，首先为该函数创建一个 `ObjectHandler::FunctionCall` 的实例。然后，使用宏 `OH_GET_OBJECT()` 从仓库中检索对象指针。一旦获得指针，即可访问其类的任何公共成员函数。在此，我们访问 `ESTestObject` 的函数 `doubleValue()`。因此，在此示例中 `ohESTestObjectQueryDouble()` 充当可从 Excel 调用的 XLL 函数，封装了 `ESTestObject` 的一个成员函数——仅以这种方式封装的成员函数才能从 Excel 访问。

现在考虑一个稍微不那么平凡的示例：在仓库中创建一个表示利率期限结构的对象，然后查询该对象以获取（可能经过插值的）贴现因子。用于创建 `TSLogLinear` 实例（参见第 2 章）的 XLL 函数名为 `TSLogLinear`，位于 `addinstatic.cpp` 中。代码如列表 A.8 所示。该函数接受三个参数，第一个是对象标识符。其他两个参数是 `OPER` 的指针。`xT` 保存一个一维数组（作为调用 Excel 工作表中的一列单元格给出），包含到期日的时间线，而 `xB` 保存相应的贴现因子（同样作为工作表中的一列给出）。再次，首先创建一个 `ObjectHandler::FunctionCall` 的实例。然后，将 `xT` 和 `xB` 转换为一维 Blitz 数组，并从中构造一个 `TSLogLinear` 实例。随后实例化一个 `ESTSValueObject` 和一个 `ESTSObject`，并将 `ESTSObject` 的实例存储在 `ObjectHandler` 仓库中。请注意，为简单起见，`TSLogLinear` 的实例 `ts` 不作为 `ObjectHandler ValueObject` 属性存储；相反，指针 `ts` 作为 `ESTSObject` 的数据成员存储。因此，`ESTSValueObject` 仅出于与 `ObjectHandler` 通用函数兼容的目的而存在。要从现有的 `TSLogLinear` 对象中检索贴现因子（如有必要则进行插值），我们有列表 A.9 中的 XLL 函数 `TSLogLinearDF()`。其参数为对象标识符和时间点（即到期日）`*t`，即需要贴现因子的时间点。对象标识符允许从仓库中检索相应的 `ESTSObject` 实例 `ts.object`，并通过以下方式获取所需的贴现因子：

```cpp
ret = ts_object->discount_factor(*t);
```

这将 `*t` 传递给底层 `TSLogLinear` 实例的 `operator()`。

6 这不是名称冲突，因为 C++ 类 `TSLogLinear` 位于 `quantfin` 命名空间中（与本书创建的所有库代码一样）。
7 `ESTSValueObject` 和 `ESTSObject` 在 `TSObject.hpp` 中声明。
8 此函数也是 `addinstatic.cpp` 中代码的一部分。

```cpp
DLLEXPORT char *TSLogLinear(char *ObjectId,OPER *xT,OPER *xB) {
 int i;
 // declare a shared pointer to the Function Call object
 boost::shared_ptr<ObjectHandler::FunctionCall> functionCall;
 try {
 functionCall = boost::shared_ptr<ObjectHandler::FunctionCall>(
 new ObjectHandler::FunctionCall("TSLogLinear"));
 // convert input datatypes to C++ datatypes - second argument
 // is only relevant for outputting error msg if conversion fails
 std::vector<double> vecT =
 ObjectHandler::operToVector<double>(*xT,"timeline");
 std::vector<double> vecB =
 ObjectHandler::operToVector<double>(*xB,"discount factors");
 if (vecT.size() != vecB.size())
 throw std::logic_error("Timeline and discount factors must have the same number of entries");
 blitz::Array<double,1> T(vecT.size()),B(vecB.size());
 for (i=0;i<vecT.size();i++) T(i) = vecT[i];
 for (i=0;i<vecB.size();i++) B(i) = vecB[i];
 boost::shared_ptr<quantfin::TSLogLinear> ts(
 new quantfin::TSLogLinear(T,B));
 // Strip the Excel cell update counter suffix from Object IDs
 std::string ObjectIdStrip =
 ObjectHandler::CallingRange::getStub(ObjectId);
 boost::shared_ptr<ObjectHandler::ValueObject>
 valueObject(new ESTSValueObject(ObjectId));
 boost::shared_ptr<ObjectHandler::Object>
 object(new ESTSObject(valueObject,ts));
 // Store the Object in the Repository
 std::string returnValue = ObjectHandler::RepositoryXL::instance().storeObject(ObjectIdStrip,object);
 // Convert and return the return value
 static char ret[XL_MAX_STR_RETURN];
 ObjectHandler::stringToChar(returnValue, ret);
 return ret;
 } catch (const std::exception& e) {
 ObjectHandler::RepositoryXL::instance().logError(e.what(),
 functionCall);
 return 0;
 }
```

### 列表 A.8：在 ObjectHandler 仓库中创建 TSLogLinear 对象

从工作表中使用错误的对象标识符调用 TSLogLinearDF，例如使用 ESTestObject 的标识符而不是 ESTSObject 的标识符，会导致某个 ObjectHandler 函数抛出异常并记录错误

```cpp
DLLEXPORT double *TSLogLinearDF(char *objectID,double * t)
{
    boost::shared_ptr<ObjectHandler::FunctionCall> functionCall;
    try {
        functionCall = boost::shared_ptr<ObjectHandler::FunctionCall>
        (new ObjectHandler::FunctionCall("TSLogLinearDF"));
        OH_GET_OBJECT(tsObject, // name of variable to hold shared_ptr
                      objectID, // object ID
                      ESTSObject); // C++ class of object

        static double ret;
        ret = tsObject->discount_factor(*t);
        return &ret;
    } catch (const std::exception& e) {
        ObjectHandler::RepositoryXL::instance().logError(e.what(),
                                                          functionCall);
        return 0;
    }
}
```

### 列表 A.9：查询现有 TSLogLinear 对象中到期日 *t 的贴现因子的函数

> ERROR - [OHExampleWorkbook.xlsx]Sheet1!$H$10 - TSLogLinearDF
> - 无法检索 ID 为 'TestObject#0002' 的对象 -
> 无法将引用转换为类型 'class ESTSObject'，而是找到了 'class ESTestObject'

同样，从工作表中使用大于创建 ESTSObject 实例的最长到期日的到期日参数调用 TSLogLinearDF()，会导致 TSLogLinear 的 operator() 抛出异常并记录错误

> ERROR - [OHExampleWorkbook.xlsx]Sheet1!$H$10 - TSLogLinearDF
> - 无法外推





# 使用 Doxygen 自动生成文档

Doxygen 是一个免费可用、广泛使用的工具，用于从带注释的 C++ 源代码生成文档。它生成带超链接的输出，最常见的输出格式为 HTML（可转换为 Microsoft Windows 帮助浏览器使用的 CHM 格式）和 PDF。本附录简要回顾了 Doxygen 用于生成本书随附 C++ 代码文档的一些主要功能。

本书随附代码的所有 C++ 源文件都以一定程度使用 Doxygen 格式的 C++ 注释进行了注释。每个文件都以如下类型的 Doxygen 注释块开头：

```cpp
/*\ \file Hello.cpp
 \brief Hello world! program
 */
```

这是一个多行 C++ 注释，其中 /* 中的额外星号将其标记为 Doxygen 注释。Doxygen 关键字以反斜杠开头：\file 表示此注释块为源文件 Hello.cpp 提供文档；\brief 关键字表示 Doxygen 将把其后的所有内容视为简要（而非详细）描述，直到遇到空行或注释块结束。列表 B.15 中的初始注释块给出了类 GaussianHJM 的简要描述，随后是其详细描述。Doxygen 将此注释块识别为属于类 GaussianHJM，因为它紧随类声明之后。简要描述也可以使用三个正斜杠而不是通常的两个来指定为一行 C++ 注释，例如类 GaussianHJM 的成员函数 ZCBOption()。成员函数的文档可以放在声明类的头文件中，或者放在实现函数的 C++ 源文件中，在此例中为 GaussianHJM.cpp。GaussianHJM::ZCBOption() 的实现和注释性注释已在列表 B.2 中复制。以 /// 开头的一行注释为每个前置函数参数提供简要描述。函数的详细描述包括数学

1 可从 http://www.doxygen.org/download.html 获取
2 Doxygen 还支持多种其他编程语言，包括 C、Objective-C、C#、Java 和 Python。
3 生成的输出文档可在本书的网站上找到。
4 参见第 1 章中的示例 1.1。
5 位于 GaussianHJM.hpp 中。

### 列表 B.1: 类 GaussianHJM 的初始注释块

```cpp
/** Class for a Gauss/Markov Heath/Jarrow/Morton (HJM) model.
 *
 * A particular instance of such a model is characterised by
 * a volatility function for the instantaneous forward rates
 * and by an initial term structure of interest rates.
 */
class GaussianHJM {
```

公式，这些公式使用 LATEX 排版。Doxygen 关键字 \f[ 和 \f] 模仿 LATEX 中显示公式（即 $$）的分隔符，Doxygen 关键字 \f$ 模仿 LATEX 中用于行内公式的分隔符 $。6 最后，Doxygen 关键字 \sa 为详细描述添加“另请参阅”部分。请注意，Doxygen 会将详细描述和“另请参阅”部分中提到的 DeterministicAssetVol::FwdBondVol() 识别为指向已记录函数的引用，因此会自动生成指向该函数文档的超链接。

### 列表 B.2: 带注释的函数 GaussianHJM::ZCBOption()

```cpp
/** Calculate the ("time zero") value of a zero coupon bond option.

In the Gaussian HJM model, the "time zero" prices of a call and
a put option on a zero coupon bond are given by the
Black/Scholes-type formula
\f[ C=B(0,T,2)N(h_1)-B(0,T,1)KN(h_2) \f] and
\f[ P=B(0,T,1)KN(h_2-B(0,T,2)N(-h_1) \f] with
\f[ h_{\{1,2\}}=\frac{1}{\sigma\sqrt{\ln[B(0,T,2)/\{B(0,T,1)K\}]}} \\
pa\frac{1}{2}\sigma^2\int_0^T\sigma^2(u,T)du \\
\{sigma^*(u,T_2)-sigma^*(u,T_1)\}du\} / \{sqrt(\int_0^T\{T_1\} \\
(sigma^*(u,T_2)-sigma^*(u,T_1)\}du\} \f]
The value of the integral
\f[ \int_0^T\sigma^2(u,T)du \f] depends on the choice of \f$\sigma\f$ and is therefore
passed through to DeterministicVol::FwdBondVol().
*/
double GaussianHJM::ZCBOption(
double T1, ///// Option expiry
double T2, ///// Maturity of the underlying bond
double K, ///// Exercise price
int sign /// 1 if call option (default), -1 if put option
) const
{
double vol = v->FwdBondVol(0.0,T1,T2);
double B1 = initialTS->operator()( T1);
double B2 = initialTS->operator()( T2);
double h1 = (log(B2/(K*B1)) + 0.5*vol*vol) / vol;
return sign * (B2*boost::math::cdf(N,sign*h1)
-K*B1*boost::math::cdf(N,sign*(h1-vol)));
}
```

# 参考文献

- **阿布拉莫维茨, M. 和 斯蒂冈, I. A. (编) (1964), 《数学函数手册》, 国家标准局。**
- **亚当斯, K. J. 和 万德文特, D. R. (1994), 基于最大平滑度的收益率曲线和远期利率曲线拟合, 《固定收益期刊》** 4(1), 52-62.
- **阿罗, K. (1964), 证券在风险承担最优配置中的作用, 《经济学评论》** 31, 91-96.
- **阿什, R. B. 和 多莱昂-达德, C. A. (2000), 《概率与测度论》**, 第 2 版, Harcourt Academic Press.
- **巴赫拉, B. (1997), 从期权价格中推导的风险中性概率密度函数: 理论与应用**, 英国央行, 工作论文。
- **巴若-贝斯内努, I. 和 波尔泰, R. (1997), 计价资产组合: 金融理论的新视角, 《欧洲金融期刊》** 3(4), 291-309.
- **巴罗内-阿德西, G. 和 惠利, R. E. (1987), 美国期权价值的高效解析近似, 《金融期刊》** 42, 301-320.
- **比格尔霍尔, D. R. 和 特尼, M. S. (1991), 某些利率相关索赔定价方程的通用解, 《固定收益期刊》** 69-83.
- **贝洛梅斯尼, D., 本德, C. 和 申梅克斯, J. (2009), 通过非嵌套蒙特卡洛方法获得伯穆达产品的真实上界, 《数学金融》** 19(1), 53-71.
- **伯森, J., 埃斯佩利德, T. O. 和 根茨, A. C. (1991), 多重积分近似计算的自适应算法, 《ACM 数学软件事务》** 17(4), 437-451.
- **布莱克, F. (1976), 商品合约定价, 《金融经济学期刊》** 3, 167-179.
- **布莱克, F. 和 卡拉辛斯基, P. (1991), 短期利率服从对数正态分布时的债券和期权定价, 《金融分析师期刊》** pp. 52-59.
- **布莱克, F. 和 舒尔斯, M. (1973), 期权和公司负债定价, 《政治经济学期刊》** 81(3), 637-654.
- **布莱克, F., 德尔曼, E. 和 托伊, W. (1990), 单因子利率模型及其在国债期权中的应用, 《金融分析师期刊》** pp. 33-39.
- **布里登, D. T. 和 利岑伯格, R. H. (1978), 期权价格中隐含的状态相关索赔价格, 《商业期刊》** 51(4), 621-651.
- **布伦南, M. J. 和 施瓦茨, E. S. (1977), 储蓄债券、可赎回债券和可赎回债券, 《金融经济学期刊》** pp. 67-88.
- **布里戈, D. 和 梅库里奥, F. (2001), 《利率模型: 理论与实践》, Springer-Verlag.**
- **布朗, C. A. 和 罗宾逊, D. M. (2002), 期权价格隐含的偏度和峰度: 一项更正, 《金融研究期刊》** 25(2), 279-282.
- **布琴, P. (2001). 图像期权与障碍之路, 《风险》 pp. 127-130.**
- **布琴, P. (2012). 《 exotic 期权定价导论》, Chapman & Hall/CRC 金融数学系列, CRC Press.**
- **布琴, P. 和 康斯塔达托斯, O. (2005). 回顾期权定价的新方法, 《数学金融》 15(2), 245-259.**
- **卡, P. 和 舒滕斯, W. (2007). 带违约跳跃的 Heston 模型下的对冲, 库朗数学科学研究所, 工作论文。**
- **卡里埃, J. (1996). 使用模拟和非参数回归对期权早期行权价格进行估值. 《保险: 数学与经济学》 19, 19-30.**
- **陈, K., 卡罗利, G., 朗斯塔夫, F. 和 桑德斯, A. (1992). 短期利率替代模型的实证比较. 《金融期刊》 47, 1209-1227.**
- **基亚雷拉, C. 和 尼基托普洛斯, C. S. (2003). HJM 框架内具有状态依赖波动率的跳跃扩散债券定价模型类. 《亚太金融市场》 10(2-3), 57-127.**
- **基亚雷拉, C., 施勒格尔, E. 和 尼基托普洛斯, C. (2007). 具有状态依赖波动率的马尔可夫可违约期限结构模型. 《国际理论与应用金融期刊》 10(1), 155-202.**
- **克鲁洛, L. 和 斯特里克兰, C. (1998). 《衍生品模型实现》, John Wiley & Sons.**
- **康泽, A. 和 维斯瓦纳坦, R. (1991). 路径依赖期权: 回顾期权的情况. 《金融期刊》 46(5), 1893-1907.**
- **科拉多, C. (2007). Gram-Charlier 期权价格中的隐藏鞅限制. 《期货市场期刊》 27(6), 517-534.**
- **科拉多, C. 和 苏, T. (1996). 期权价格隐含的 S&P 500 指数收益中的偏度和峰度. 《金融研究期刊》 19(2), 175-02.**
- **考克斯, J. C., 英格索尔, J. E. 和 罗斯, S. A. (1985). 利率期限结构理论. 《计量经济学》 53(2), 385-407.**
- **考克斯, J. C., 罗斯, S. A. 和 鲁宾斯坦, M. (1979). 期权定价: 一种简化方法. 《金融经济学期刊》 7, 229-263.**
- **克兰克, J. 和 尼科尔森, P. (1947). 热传导型偏微分方程解数值评估的实用方法. 《剑桥哲学学会学报》 43, 50-67.**
- **德布勒, G. (1959). 《价值理论》, John Wiley & Sons.**
- **德尔曼, E. 和 卡尼, I. (1994). 乘着微笑而行. 《风险》 pp. 32-39.**
- **德尔曼, E. (1970). 有效资本市场: 理论与实证工作综述. 《金融期刊》 25(2), 383-417.**
- **福尔, H. (1982). 与计数系统相关的序列差异 (s 维). 《算术学报》 41, 337-351.**
- **福格勒, M. R. (2005). 隐含波动率曲面的无套利平滑. 柏林洪堡大学, SFB 649, 工作论文 2005-019.**
- **弗拉肖, A. (1994). 利率期限结构模型. 博士论文, 国立统计与经济管理学校 (ENSAE).**
- **弗雷, R. 和 索默, D. (1996). 带利率风险的国际衍生品定价与对冲的系统方法: 随机利率下的国际衍生品分析. 《应用数学金融》 3(4), 295-317.**




# 参考文献

- Gamma, E., Helm, R., Johnson, R. and Vlissides, J. (1995). 设计模式：可复用面向对象软件的基础, Addison-Wesley.

- Garman, M. B. and Kohlhagen, S. W. (1983). 外国货币期权价值, 国际货币与金融杂志 2, 231-237.

- Gatheral, J. (2006). 波动率曲面：从业者指南, John Wiley & Sons.

- Geman, H., El Karoui, N. and Rochet, J.-C. (1995). 数目币更换、概率测度更换与期权定价, 应用概率杂志 32(2), 443-458.

- Genz, A. (2004). 矩形双变量和三变量正态及t概率的数值计算, 统计与计算 14, 151-160.

- Genz, A. C. and Malik, A. A. (1980). N维矩形区域数值积分自适应算法, 计算与应用数学杂志 6(4), 295-302.

- Geske, R. (1979). 复合期权估值, 金融经济学杂志 pp. 1511-1524.

- Geske, R. and Johnson, H. E. (1984). 美式看跌期权解析估值, 金融杂志 39(5), 1511-1524.

- Glasserman, P. (2004). 金融工程中的蒙特卡洛方法, 《数学应用》第53卷, Springer Verlag.

- Harrison, J. M. and Pliska, S. R. (1981). 连续交易理论中的鞅与随机积分, 随机过程及其应用 11, 215-260.

- Harrison, J. M. and Pliska, S. R. (1983). 连续交易的随机微积分模型：完全市场, 随机过程及其应用 15, 313-316.

- Haugh, M. B. and Kogan, L. (2004). 美式期权定价：对偶方法, 运筹学 52(2), 258-270.

- Heath, D., Jarrow, R. and Morton, A. (1992). 债券定价与利率期限结构：或有索求估值的新方法, 计量经济学 60(1), 77-105.

- Heston, S. (1993). 随机波动率期权的闭式解及其在债券和货币期权中的应用, 金融研究评论 6, 327-343.

- Ho, T. S. and Lee, S.-B. (1986). 期限结构波动与利率或有索求定价, 金融杂志 XLI(5), 1011-1029.

- Hull, J. and White, A. (1990). 利率衍生证券定价, 金融研究评论 3(4), 573-592.

- 国际标准化组织 (2005). C++库扩展拟议技术报告草案, ISO/IEC PDTR 17686.

- Jackel, P. (2002). 金融中的蒙特卡洛方法, John Wiley & Sons.

- Jamshidian, F. (1989). 债券期权精确公式, 金融杂志 44, 205-209.

- Jamshidian, F. (1991). 前向推导与收益率曲线扩散模型构建, 固定收益杂志 1, 62-74.

- Jarrow, R. and Rudd, A. (1983). 期权定价, 道琼斯-欧文出版社, Homewood, Illinois.

- Jarrow, R. and Yildirim, Y. (2003). 使用HJM模型定价国库通胀保值证券及相关衍生品, 金融与定量分析杂志 38(2), 337-358.

- Joe, S. and Kuo, F. Y. (2008). 构造具有更好二维投影的Sobol’序列, SIAM科学计算杂志 30(5), 2635–2654.

- Johnson, H. (1987). 多资产最大值或最小值期权, 金融与定量分析杂志 22, 277–283.

- Jondeau, E. and Rockinger, M. (2001). Gram-Charlier密度, 经济动态与控制杂志 25, 1457–1483.

- Joshi, M. S. (2004). C++设计模式与衍生品定价, 剑桥大学出版社.

- Jurczenko, E., Maillet, B. and Negrea, B. (2002). 多矩近似期权定价模型：一般比较（第1部分）, CNRS — 巴黎第一大学潘索恩-索尔本大学, 工作论文.

- Kahalé, N. (2004). 无套利波动率插值, 风险 pp. 102–106.

- Karatzas, I. and Shreve, S. E. (1991). 布朗运动与随机微积分, 数学研究生教材第113卷, 第2版, Springer-Verlag.

- Kendall, M. G. and Stuart, A. (1969). 统计学高级教程, 第1卷, 第3版, Charles Griffin & Company, London.

- Kloeden, P. E. and Platen, E. (1992). 随机微分方程数值解, 数学应用丛书第23卷, Springer-Verlag, New York, New York.

- Konstandatos, O. (2004). 障碍期权和回顾期权定价的新框架, 博士论文, 悉尼大学数学与统计学院.

- Konstandatos, O. (2008). 路径相关期权定价：全面框架, 数学应用, VDM-Verlag.

- Kotz, S., Balakrishnan, N. and Johnson, N. L. (2000). 连续多变量分布：模型与应用, John Wiley and Sons, Inc.

- Leisen, D. P. J. and Reimer, M. (1996). 期权估值二叉树模型——收敛性检验与改进, 应用数学金融 3(4), 319–346.

- Lischner, R. (2003). C++速查手册, O’Reilly, Sebastopol, California.

- Longstaff, F. and Schwartz, E. (2001). 基于模拟的美式期权定价：一种简单的最小二乘法, 金融研究评论 14, 113–147.

- Margrabe, W. (1978). 交换一种资产为另一种资产期权的价值, 金融杂志 XXXIII(1), 177–186.

- McCulloch, J. H. (1971). 利率期限结构测度, 商业杂志 44, 19–31.

- McCulloch, J. H. (1975). 税后调整收益率曲线, 金融杂志 XXX(3), 811–830.

- Merton, R. C. (1973a). 代际资本资产定价模型, 计量经济学 4(5), 867–886.

- Merton, R. C. (1973b). 理性期权定价理论, 贝尔经济学与管理科学杂志 4, 141–183.

- Miltersen, K. and Schwartz, E. (1998). 具有随机便利收益率和利率期限结构的商品期货期权定价, 金融与定量分析杂志 33, 33–59.

- Musiela, M. and Rutkowski, M. (1997). 金融建模中的鞅方法, 数学应用丛书第36卷, Springer-Verlag, New York, New York, USA.

- **内德赖特，H.** (1987). 低差异点集与序列, Monatshefte für Mathematik 104, 273-337.

- **内德赖特，H.** (1992). 随机数生成与准蒙特卡洛方法, 工业与应用数学学会.

- **佩泽，D. B. 和普拉特，J. W.** (1968). 二项分布、F分布、Beta分布及其他常用相关尾概率的正态近似 I, 美国统计协会杂志 63, 1416-1456.

- **普雷斯，W. H., 图科尔斯基，S. A., 维特尔林，W. T. 和弗兰纳里，B. P.** (2007). 科学计算的艺术：数值算法, 第3版, 剑桥大学出版社.

- **普罗特，P.** (1990). 随机积分与微分方程：一种新方法, 数学应用丛书第21卷, Springer-Verlag.

- **拉迪，S.** (1997). 存在自然边界和二次扩散项时的期权定价, 金融与随机 1(4), 331-344.

- **赖纳，E. 和鲁宾斯坦，M.** (1991). 突破障碍, 风险 4(8), 28-35.

- **雷武兹，D. 和约尔，M.** (1994). 连续鞅与布朗运动, 数学综合研究丛书第293卷, 第2版, Springer-Verlag.

- **罗杰斯，L. C. G.** (2002). 美式期权蒙特卡洛估值, 数学金融 12, 271-286.

- **鲁宾斯坦，M.** (1991). 犹豫不决者的期权, 风险 4(4), 43.

- **桑德曼，K. 和施勒格尔，E.** (1996). 状态价格与利率变动风险建模（State Prices and the Modelling of Interest Rate Risk）, 企业管理杂志 66(7), 813-836.

- **桑德曼，K. 和松德曼，D.** (1989). 期限结构模型与利率期权定价, 莱茵-弗里德里希-威廉姆大学波恩分校, 工作论文 B-129.

- **桑德曼，K. 和松德曼，D.** (1991). 期限结构模型与利率衍生品定价, 莱茵-弗里德里希-威廉姆大学波恩分校, 工作论文 B-180.

- **桑德曼，K. 和松德曼，D.** (1997). 关于对数正态利率模型稳定性及欧元美元期货定价的简述, 数学金融 7(2), 119-122.

- **施勒格尔，E.** (2013). 基于任意阶Gram/Charlier密度的标的资产期权定价, 经济动态与控制杂志 37(3), 611-632.

- **申布赫尔，P. J.** (2003). 信用衍生品定价模型：模型、定价与实现, John Wiley & Sons.

- **塞德尔，R.** (2006). 计算金融工具, Universitext, 第3版, Springer-Verlag.

- **希亚，G. S.** (1984). 利率期限结构数据平滑中的陷阱：均衡模型与样条逼近, 金融与定量分析杂志 19(3), 253-269.

- **希亚，G. S.** (1985). 基于指数样条的利率期限结构估计：简述, 金融杂志 XL(1), 319-325.

- **施特恩，V.** (2000). Core C++：软件工程方法, Prentice Hall PTR, Upper Saddle River, NJ.




Skipper, M. and Buchen, P. (2003). 期权定价的精髓公式, 悉尼大学, 工作论文.

Sobol', I. M. (1967). 立方体中点的分布与积分近似计算, _苏联计算数学和数学物理学杂志_ **7**, 784–802. 英文译本.

Sommer, D. (1994). 基于远期计量的广义Ho–Lee框架下的连续时间极限, SFB 303, 波恩大学, 工作论文 B-276.

Stroustrup, B. (1997). _C++程序设计语言_, 第3版, Addison-Wesley, 马萨诸塞州Reading.

Tian, Y. (1993). 一种改进的格点期权定价方法, _期货市场杂志_ **13**, 563–577.

Tsitsiklis, J. and van Roy, B. (1999). 马可夫过程的最优停止: 希尔伯特空间理论、近似算法及其在高维金融衍生品定价中的应用, _IEEE自动控制交易汇刊_ **44**, 1840–1851.

van Perlo-ten Kleij, F. (2004). _多元分析及其在市场营销中的应用研究_, 博士论文, 格罗宁根大学.

Vasicek, O. (1977). 期限结构的均衡表征, _金融经济学杂志_ **5**, 177–188.

Vasicek, O. A. and Fong, H. G. (1982). 使用指数样条的期限结构建模, _金融杂志_ **XXXVII**(2), 339–348.

Veldhuizen, T. L. (1995). 表达式模板, _C++报告_ **7**(5), 26–31. 转载于 _C++宝石_, Stanley Lippman编.

Veldhuizen, T. L. (1998). Blitz++中的数组, _面向对象并行环境科学计算第二届国际研讨会(ISCOPE'98)论文集_, 计算机科学讲义, Springer-Verlag.

Veldhuizen, T. L. and Gannon, D. (1998). 活跃库: 重新思考编译器和库的角色, _SIAM面向互操作科学和工程计算的面向对象方法研讨会(OO'98)论文集_, SIAM出版社.

West, G. (2005). 累积正态函数的更好近似, _WILMOTT杂志_ 第70–76页.

Wilmott, P. (2000). _保罗·威尔米特论定量金融_, John Wiley & Sons.

Wilmott, P., Howison, S. and Dewynne, J. (1995). _金融衍生品数学: 学生导论_, 剑桥大学出版社.

Zhang, P. G. (1998). _Exotic Options: 第二代期权指南_, 第2版, 世界科学出版社.

# 量化金融

## C++ 中的面向对象方法

> "成功量化分析师的三项核心能力：扎实的理论基础、娴熟的数值方法以及软件设计与开发技能，在本书中同步教授，如同在现实世界中一样不可分离。本书为有志成为量化分析师的学生提供了极佳的资源，并树立了如何教授具有实际相关性的定量金融的标准。该领域的从业者也无疑会从中学到一两件关于如何将常见金融构造表示为逻辑且可复用的软件组件的知识。"
> —Vladimir V. Piterbarg, Barclays

> "定量分析的学生和从业者长期以来一直希望有一本详细阐述计算金融的著作，其中包含实现细节和高质量的C++代码。他们的愿望终于得以实现——本书对许多关键衍生品定价模型进行了清晰而严谨的讨论，并附带面向对象的C++代码。书中还大量讨论了所做的设计选择。我相信，这本书注定会成为每位金融工程师工具箱的一部分。"
> —Mark Joshi, University of Melbourne

**定量金融：C++中的面向对象方法** 为你提供定量金融关键方法和模型的基础。通过基于C++类和模板的方法，本文突出了各种方法和模型中共同的基本原则，而算法实现则指导你获得更深入、更实践的理解。本书还为风险管理和期权定价中一些最广泛的方法提供了配方和可扩展的代码构建块。C++代码和其他材料可在作者的网站上获得。

