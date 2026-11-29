# 你可以学习 C++：编程是如此简单





![](img/43527f34dae369c6f7fc53e36ac05700_0_0.png)

## C++ 语言教程

## C++ 语言教程

## 简介

## 使用说明

## 本教程面向谁？

本教程面向那些想要学习 C++ 编程且不一定具备其他编程语言先验知识的人。当然，具备其他编程语言知识或一般计算机技能有助于更好地理解本教程，尽管这并非必需。

本教程也适合那些需要了解该语言从最新标准中获得的新功能的更新的人。

如果您熟悉 C 语言，可以将本教程的前 3 部分作为概念复习，因为它们主要解释 C++ 中的 C 部分。某些 C 功能的 C++ 语法存在细微差异，因此我仍建议您阅读。

第 4 部分描述面向对象编程。

第 5 部分主要描述 ANSI-C++ 标准引入的新功能。

## 本教程结构

本教程分为 6 个部分，每个部分又分为不同的章节，每个章节涵盖一个主题。您可以直接从左侧边栏的章节索引访问任何章节，也可以从任意点开始教程，并遵循每个章节底部的链接。

许多章节包含示例，描述章节中新获得知识的用途。建议阅读这些示例，并在进入下一章之前能够理解构成示例的每一行代码。
获得编程语言经验的好方法是修改并为自己完全理解的示例程序添加新功能。不要害怕修改本教程提供的示例，这就是学习的方式！

## 兼容性

## 注意

ANSI-C++ 标准作为国际标准的接受程度相对较近。它最初于 1997 年 11 月发布，并在 2003 年修订。尽管如此，C++ 语言早在此之前（1980 年代）就已存在。
因此，有许多编译器不支持 ANSI-C++ 包含的所有新功能，尤其是标准发布之前发布的编译器。
本教程旨在与支持 -至少在一定程度上- ANSI-C++ 规范的现代编译器一起使用。如果您的编译器未适配，我建议您获取一个。有许多选择，包括商业和免费的。

## 编译器

本教程中包含的示例都是控制台程序。这意味着它们使用文本与用户通信并显示结果。所有 C++ 编译器都支持控制台程序的编译。有关如何编译它们的更多信息，请查看编译器的用户手册。

## C++ 语言教程

## C++ 基础

### 程序结构

可能学习编程语言的最佳方式是编写程序。因此，这是我们的第一个程序：

```
// my first program in C++ Hello World!
#include <iostream>

using namespace std;

int main ()
{
    cout << "Hello World!";
    return 0;
}
```

第一个面板显示我们第一个程序的源代码。第二个面板显示程序编译并执行后的结果。编辑和编译程序的方式取决于您使用的编译器。这取决于它是否具有开发界面及其版本。如果您对如何编译 C++ 控制台程序有疑问，请查阅编译器部分以及随编译器附带的手册或帮助。

之前的程序是程序员学徒第一次编写的典型程序，其结果是在屏幕上打印“Hello World！”句子。这是 C++ 中可以编写的最简单的程序之一，但它已经包含每个 C++ 程序都有的基本组件。我们将逐行查看刚刚编写的代码：

```
// my first program in C++
```

这是一行注释。所有以双斜杠（//）开头的行都被视为注释，对程序的行为没有任何影响。程序员可以使用它们在源代码本身中包含简短的解释或观察。在此例中，该行是对我们程序的简要描述。

```
#include <iostream>
```

以井号（#）开头的行是预处理器指令。它们不是带有表达式的常规代码行，而是给编译器预处理器的指示。在此例中，指令 #include <iostream> 告诉预处理器包含 iostream 标准文件。该特定文件（iostream）包含 C++ 基本标准输入输出库的声明，并且包含它是因为其功能将在程序后面使用。

```
using namespace std;
```

标准 C++ 库的所有元素都声明在所谓的命名空间中，即名为 std 的命名空间。因此，为了访问其功能，我们使用此表达式声明将使用这些实体。这一行在使用标准库的 C++ 程序中非常常见，事实上，它将包含在这些教程中包含的大多数源代码中。

```
int main ()
```

此行对应于 main 函数定义的开始。main 函数是所有 C++ 程序开始执行的起点，无论其在源代码中的位置如何。无论在其之前或之后定义了其他名称的函数 - 该函数定义中包含的指令始终是首先被执行的指令。





C++ 程序。出于同样的原因，所有 C++ 程序都必须包含 main 函数，这是必不可少的。

在代码中，单词 main 后面跟着一对圆括号 (())。这是因为它是一个函数声明：在 C++ 中，区分函数声明与其他类型表达式的就是紧跟在其名称后面的这些圆括号。这些圆括号可选地可以括起一个参数列表。

紧随这些圆括号之后，我们可以看到 main 函数体被大括号 ({}) 包围。这些大括号内包含的内容就是函数执行时所做的操作。

## C++ 语言教程

```
cout << "Hello World!";
```

这一行是一条 C++ 语句。语句是可以产生实际效果的简单或复合表达式。事实上，这条语句执行了我们第一个程序中产生可见效果的唯一操作。

cout 表示 C++ 中的标准输出流，整条语句的意思是将一系列字符（在此例中为 Hello World 字符序列）插入到标准输出流中（通常是屏幕）。

cout 在 iostream 标准文件的 std 命名空间中声明，因此我们需要在代码前面包含该特定文件，并声明将使用该特定命名空间。

请注意，语句以分号字符 (;) 结尾。这个字符用于标记语句的结束，并且事实上必须包含在所有 C++ 程序的所有表达式语句的末尾（最常见的语法错误之一确实就是忘记在语句后包含分号）。

```
return 0;
```

return 语句导致 main 函数结束。return 后面可以跟一个返回码（在我们的示例中，后面跟的是返回码 0）。main 函数的返回码为 0 通常被解释为程序按预期工作，执行过程中没有任何错误。这是结束 C++ 控制台程序最常用的方式。

你可能已经注意到，程序中并非所有行在代码执行时都会执行操作。有些行只包含注释（以 // 开头的行）。有些行包含编译器预处理器的指令（以 # 开头的行）。然后有些行开始函数的声明（在此例中为 main 函数），最后是包含语句的行（例如向 cout 插入），所有这些都包含在 main 函数的大括号 ({}) 界定的块中。

程序被结构化为不同的行，以便更易读，但在 C++ 中，我们没有关于如何将指令分隔到不同行的严格规则。例如，而不是

```
int main ()
{
cout << " Hello World!";
return 0;
}
```

我们可以写成：

```
int main () { cout << "Hello World!"; return 0; }
```

全部写在一行，这与之前的代码具有完全相同的含义。

在 C++ 中，语句之间的分隔是通过在每条语句末尾加上分号 (;) 来指定的，因此出于此目的，将代码分隔到不同的行完全无关紧要。我们可以在一行中写多条语句，或者写一条跨越多行的语句。将代码分成不同的行仅仅是为了使人类读者更易读、更有条理。

让我们向我们的第一个程序添加一条额外的指令：

## C++ 语言教程

```
// my second program in C++
#include <iostream>
using namespace std;
int main ()
{
cout << "Hello World! ";
cout << "I'm a C++ program";
return 0;
}
```

Hello World! I'm a C++ program

在此例中，我们在两条不同的语句中对 cout 执行了两次插入。再次强调，将代码分成不同的行只是为了给程序提供更好的可读性，因为 main 完全可以这样定义：

```
int main () { cout << " Hello World! "; cout << " I'm a C++ program "; return 0; }
```

如果我们认为更方便，也可以自由地将代码分成更多行：

```
int main ()
{
cout <<
"Hello World!";
cout
<< "I'm a C++ program";
return 0;
}
```

结果与之前的示例完全相同。

预处理器指令（以 # 开头的那些）不适用于这一一般规则，因为它们不是语句。它们是由预处理器读取和处理的行，本身不产生任何代码。预处理器指令必须单独占一行，并且不需要以分号 (;) 结尾。

### 注释

注释是源代码中被编译器忽略的部分。它们什么也不做。它们的目的仅仅是允许程序员在源代码中插入注释或描述。

C++ 支持两种插入注释的方式：

```
// line comment
/* block comment */
```

第一种称为行注释，它会丢弃从一对斜杠符号 (//) 出现处到该行末尾的所有内容。第二种称为块注释，它会丢弃 /* 字符与 */ 字符首次出现之间的所有内容，并有可能包含多行。

我们将向第二个程序添加注释：

## C++ 语言教程

```
/* my second program in C++
with more comments */
#include <iostream>
using namespace std;
int main ()
{
cout << "Hello World! "; // prints Hello World!
cout << "I'm a C++ program"; // prints I'm a C++ program
return 0;
}
```

Hello World! I'm a C++ program

如果你在程序源代码中包含注释，但不使用注释字符组合 //、/* 或 */，编译器会将它们视为 C++ 表达式，在编译时很可能导致一条或多条错误消息。

## C++ 语言教程

## 变量、数据类型

前一节中展示的“Hello World”程序的实用性相当值得怀疑。我们不得不写几行代码，编译它们，然后执行生成的程序，只是为了在屏幕上得到一个简单的句子作为结果。当然，我们直接输入输出句子会快得多。

然而，编程不仅仅局限于在屏幕上打印简单文本。为了能更进一步，并能够编写真正节省我们工作的有用任务程序，我们需要引入变量的概念。

假设我要求你在脑海中记住数字 5，然后我又要求你同时记住数字 2。你刚刚在内存中存储了两个不同的值。现在，如果我要求你在我说的第一个数字上加 1，你应该在内存中保留数字 6（即 5+1）和 2。我们现在可以例如将它们相减，得到 4 作为结果。

你刚刚用脑内存完成的整个过程，是计算机用两个变量所能做的事情的类比。同样的过程可以用以下 C++ 指令集表示：

```
a = 5;
b = 2;
a = a + 1;
result = a - b;
```

显然，这是一个非常简单的例子，因为我们只使用了两个小整数值，但请考虑你的计算机可以同时存储数百万个这样的数字，并对它们进行复杂的数学运算。

因此，我们可以将变量定义为用于存储特定值的一部分内存。

每个变量都需要一个标识符来将其与其他变量区分开来，例如，在之前的代码中，变量标识符是 a、b 和 result，但我们可以给变量起任何我们想要的名称，只要它们是有效的标识符即可。

### 标识符

有效的标识符是由一个或多个字母、数字或下划线字符 (_) 组成的序列。空格、标点符号或符号不能成为标识符的一部分。只有字母、数字和单个下划线字符是有效的。此外，变量标识符始终必须以字母开头。它们也可以以下划线字符 (_) 开头，但在某些情况下，这些可能被保留用于编译器特定的关键字或外部标识符，包含任何位置连续两个下划线字符的标识符也是如此。在任何情况下，它们都不能以数字开头。

在创建自己的标识符时，还必须考虑的另一条规则是，它们不能与 C++ 语言的任何关键字或编译器特定的关键字匹配，这些是保留关键字。标准保留关键字如下：

- asm, auto, bool, break, case, catch, char, class, const, const_cast, continue,
- default, delete,
- do, double, dynamic_cast, else, enum, explicit, export, extern, false, float, for,
- friend, goto,
- if, inline, int, long, mutable, namespace, new, operator, private, protected,
- public, register,
- reinterpret_cast, return, short, signed, sizeof, static, static_cast, struct, switch,
- template,
- this, throw, true, try, typedef, typeid, typename, union, unsigned, using, virtual,
- void,
- volatile, wchar_t, while





此外，某些运算符的替代表示形式不能用作标识符，因为它们在某些情况下是保留字：
- and
- and_eq
- bitand
- bitor
- compl
- not
- not_eq
- or
- or_eq
- xor
- xor_eq

您的编译器还可能包含一些其他特定的保留关键字。

非常重要：C++ 语言是一种“区分大小写”的语言。这意味着用大写字母编写的标识符与同名但用小写字母编写的标识符不等效。因此，例如，RESULT 变量与 result 变量或 Result 变量不相同。这些是三个不同的变量标识符。

## 基本数据类型

编程时，我们将变量存储在计算机内存中，但计算机需要知道我们想在其中存储什么类型的数据，因为存储一个简单的数字所占用的内存量与存储一个单个字母或一个大数字所占用的内存量不同，而且它们的解释方式也不同。

我们计算机中的内存按字节组织。字节是 C++ 中可以管理的最小内存量。一个字节可以存储相对少量的数据：一个单个字符或一个小整数（通常是 0 到 255 之间的整数）。此外，计算机可以操作由多个字节组合而成的更复杂的数据类型，例如长数字或非整数数字。

下面是 C++ 中基本数据类型的摘要，以及每种类型可以表示的值的范围：

| 名称 | 描述 | 大小* | 范围* |
|------|-------------|-------|--------|
| char | 字符或小整数。 | 1 字节 | signed: -128 到 127<br>unsigned: 0 到 255 |
| short int (short) | 短整数。 | 2 字节 | signed: -32768 到 32767<br>unsigned: 0 到 65535 |
| int | 整数。 | 4 字节 | signed: -2147483648 到 2147483647<br>unsigned: 0 到 4294967295 |
| long int (long) | 长整数。 | 4 字节 | signed: -2147483648 到 2147483647<br>unsigned: 0 到 4294967295 |
| bool | 布尔值。它可以取两个值之一：true 或 false。 | 1 字节 | true 或 false |
| float | 浮点数。 | 4 字节 | +/- 3.4e +/- 38（约 7 位数字） |
| double | 双精度浮点数。 | 8 字节 | +/- 1.7e +/- 308（约 15 位数字） |
| long double | 长双精度浮点数。 | 8 字节 | +/- 1.7e +/- 308（约 15 位数字） |
| wchar_t | 宽字符。 | 2 或 4 字节 | 1 个宽字符 |

* Size 和 Range 列的值取决于程序编译所针对的系统。上面显示的值是大多数 32 位系统上的值。但对于其他系统，一般规范是 int 具有系统架构建议的自然大小（一个“字”），并且四种整数类型 char、short、int 和 long 必须每一种都至少与前一个一样大，而 char 始终为 1 字节大小。

同样的规则也适用于浮点类型 float、double 和 long double，其中每种类型必须提供至少与前一种一样多的精度。

## 变量声明

要在 C++ 中使用变量，我们必须首先声明它，指定我们希望它是什么数据类型。声明新变量的语法是写出所需数据类型的说明符（如 int、bool、float...），后跟一个有效的变量标识符。例如：

```
int a;
```

```
float mynumber;
```

这是两个有效的变量声明。第一个声明一个标识符为 a 的 int 类型变量。第二个声明一个标识符为 mynumber 的 float 类型变量。声明后，变量 a 和 mynumber 可以在程序的其余作用域内使用。

如果要声明多个相同类型的变量，可以通过用逗号分隔它们的标识符，在单个语句中声明所有变量。例如：

```
int a, b, c;
```

这声明了三个变量（a、b 和 c），它们都是 int 类型，并且与以下内容具有完全相同的含义：

```
int a;
int b;
int c;
```

整数数据类型 char、short、long 和 int 可以是 signed 或 unsigned，具体取决于需要表示的数字范围。signed 类型可以表示正值和负值，而 unsigned 类型只能表示正值（和零）。可以通过在类型名称前使用说明符 signed 或 unsigned 来指定。例如：

```
unsigned short int NumberOfSisters;
```

```
signed int MyAccountBalance;
```

默认情况下，如果不指定 signed 或 unsigned，大多数编译器设置会假设类型为 signed，因此可以用以下内容代替上面的第二个声明：

```
int MyAccountBalance;
```

具有完全相同的含义（无论是否有关键字 signed）

这一一般规则的例外是 char 类型，它本身存在，并被视为与 signed char 和 unsigned char 不同的基本数据类型，用于存储字符。如果打算在 char 大小的变量中存储数值，应使用 signed 或 unsigned。

short 和 long 可以单独用作类型说明符。在这种情况下，它们分别指代各自的整数基本类型：short 等同于 short int，long 等同于 long int。以下两个变量声明是等价的：

```
short Year;
```

```
short int Year;
```

最后，signed 和 unsigned 也可以作为独立的类型说明符使用，分别等同于 signed int 和 unsigned int。以下两个声明是等价的：

```
unsigned NextYear;
```

```
unsigned int NextYear;
```

要了解变量声明在程序中的实际效果，我们将查看本节开头提出的关于您心理内存的示例的 C++ 代码：

```
// operating with variables
#include <iostream>
using namespace std;
int main ()
{
  // declaring variables:
  int a, b;
  int result;
  // process:
  a = 5;
  b = 2;
  a = a + 1;
  result = a - b;
  // print out the result:
  cout << result;
  // terminate the program:
  return 0;
}
```

如果除了变量声明本身之外的其他内容看起来有点奇怪，请不要担心。您将在即将到来的章节中详细了解其余内容。

## 变量作用域

我们打算在程序中使用的所有变量都必须在代码的较早位置声明其类型说明符，就像我们在前面的代码中在函数 main 的函数体开头处声明 a、b 和 result 为 int 类型时所做的那样。

变量可以是全局作用域或局部作用域。全局变量是在源代码主体中、在所有函数之外声明的变量，而局部变量是在函数体或块内声明的变量。

全局变量可以从代码中的任何位置引用，甚至在函数内部，只要是在其声明之后。

局部变量的作用域限于声明它们的带花括号（{}）的块中。例如，如果它们在函数体开头处声明（如在函数 main 中），则其作用域是从声明点到该函数结束。在上面的示例中，这意味着如果除了 main 之外还有另一个函数，则在 main 中声明的局部变量无法从其他函数访问，反之亦然。

## 变量初始化

声明常规局部变量时，其值默认是不确定的。但您可能希望变量在声明的同时存储一个具体值。为此，可以初始化变量。在 C++ 中有两种方法：

第一种方法，称为 C 风格，是通过追加等号后跟变量将被初始化的值来完成的：

```
type identifier = initial_value ;
```

例如，如果我们想声明一个名为 a 的 int 变量并在声明时将其初始化为 0，可以写：

```
int a = 0;
```

初始化变量的另一种方法，称为构造函数初始化，是通过将初始值放在括号（()）中来完成的：

```
type identifier (initial_value) ;
```

例如：

```
int a (0);
```

这两种初始化变量的方式都是有效的，并且



```
// initialization of variables
#include <iostream>
using namespace std;
int main ()
{
  int a = 5;
  int b(2);
  int result;
  a = a + 3;
  result = a - b;
  cout << result;
  return 0;
}
```

### 字符串简介

能够存储长度超过单个字符的非数值的变量称为字符串。

C++ 语言库通过标准 string 类为字符串提供支持。这不是基本类型，但在其最基本的用法中，其行为与基本类型类似。

## C++ 语言教程

与基本数据类型的第一个区别在于，要声明和使用此类型的对象（变量），我们需要在源代码中包含一个额外的头文件：<string>，并能够访问 std 命名空间（由于 using namespace 语句，我们在之前的所有程序中都已经拥有它）。

```
// my first string
#include <iostream>
#include <string>
using namespace std;
int main ()
{
  string mystring = "This is a string";
  cout << mystring;
  return 0;
}
```

如您在前面的示例中所见，字符串可以用任何有效的字符串字面量进行初始化，就像数值类型变量可以初始化为任何有效的数值字面量一样。字符串的两种初始化格式都是有效的：

```
string mystring = "This is a string";
string mystring ("This is a string");
```

字符串还可以执行基本数据类型可以执行的所有其他基本操作，例如在没有初始值的情况下声明，并在执行期间赋值：

```
// my first string
#include <iostream>
#include <string>
using namespace std;
int main ()
{
  string mystring;
  mystring = "This is the initial string content";
  cout << mystring << endl;
  mystring = "This is a different string content";
  cout << mystring << endl;
  return 0;
}
```

这是初始字符串内容
这是不同的字符串内容

有关 C++ 字符串的更多详细信息，可以参考 string 类参考。

## C++ 语言教程

## 常量

常量是具有固定值的表达式。

### 字面量

字面量用于在程序源代码中表达特定值。我们之前已经使用过它们来为变量赋予具体值，或表达我们希望程序打印的消息，例如，当我们写下：

```
a = 5;
```

这段代码中的 5 是一个字面量常量。

字面量常量可分为整数数字、浮点数字、字符、字符串和布尔值。

### 整数数字

```
1776
707
-273
```

它们是标识整数十进制值的数值常量。请注意，要表达数值常量，我们不需要写引号（""）或任何特殊字符。毫无疑问它是一个常量：每当我们在程序中写下 1776 时，我们都指的是值 1776。

除了十进制数字（我们都习惯每天使用的那些）之外，C++ 还允许将八进制数字（基数 8）和十六进制数字（基数 16）用作字面量常量。如果我们想表达一个八进制数字，必须在其前面加上 0（零字符）。要表达一个十六进制数字，必须在其前面加上字符 0x（零，x）。例如，以下字面量常量彼此都等价：

```
75
0113
0x4b
// decimal
// octal
// hexadecimal
```

这些都表示同一个数字：75（七十五），分别表示为基数 10 数字、八进制数字和十六进制数字。

字面量常量（如变量一样）被认为具有特定的数据类型。默认情况下，整数字面量的类型为 int。但是，我们可以通过附加字符 u 来强制它们为无符号，或通过附加 l 来强制它们为长整型：

```
75
75u
75l
75ul
// int
// unsigned int
// long
// unsigned long
```

在这两种情况下，后缀都可以使用大写或小写字母指定。

### 浮点数

它们表达带有小数和/或指数的数字。它们可以包含小数点、e 字符（表示“乘以十的 X 次方”，其中 X 是跟在 e 字符后面的整数值），或同时包含小数点和 e 字符：

© Ajay Kumar Tiwari 2015。版权所有

## C++ 语言教程

```
3.14159
6.02e23
1.6e-19
3.0
// PI
// 6.02 x 10^23
// 1.6 x 10^-19
// 3.0
```

这些是 C++ 中表达的四个带小数的有效数字。第一个数字是圆周率 PI，第二个是阿伏伽德罗常数，第三个是电子的电荷（一个极小的数字）——它们都是近似值——最后一个是表示为浮点数值字面量的数字三。

浮点数字面量的默认类型是 double。如果您想明确表达 float 或 long double 数值字面量，可以分别使用 f 或 l 后缀：

```
3.14159L
6.02e23f
// long double
// float
```

浮点数值常量中可以包含的任何字母（e、f、l）都可以使用小写或大写字母书写，其含义没有任何区别。

### 字符和字符串字面量

还存在非数值常量，例如：

- 'z'
- 'p'
- "Hello world"
- "How do you do?"

前两个表达式表示单字符常量，后两个表示由多个字符组成的字符串字面量。请注意，要表示单个字符，我们将其括在单引号（'）之间；要表示字符串（通常由多个字符组成），我们将其括在双引号（"”）之间。

在书写单字符和字符串字面量时，需要在其周围加上引号，以将其与可能的变量标识符或保留关键字区分开来。

请注意这两个表达式之间的区别：

- x
- 'x'

单独的 x 将引用标识符为 x 的变量，而 'x'（括在单引号中）将引用字符常量 'x'。

字符和字符串字面量有一些特殊之处，例如转义码。这些是程序源代码中难以或无法以其他方式表达的特殊字符，例如换行符（\n）或制表符（\t）。它们都以反斜杠（\）开头。以下是一些此类转义码的列表：

- \n 换行
- \r 回车
- \t 制表符
- \v 垂直制表符
- \b 退格
- \f 换页（进纸）
- \a 警报（蜂鸣）
- \' 单引号（'）
- \" 双引号（"）
- \? 问号（？）
- \\ 反斜杠（\）

例如：

- '\n'
- '\t'
- "Left \t Right"
- "one\ntwo\nthree"

此外，您可以通过编写反斜杠字符（\）后跟以八进制（基数 8）或十六进制（基数 16）数字表示的 ASCII 码，来按其数值 ASCII 码表达任何字符。在第一种情况（八进制）中，数字必须紧跟在反斜杠之后（例如 \23 或 \40）；在第二种情况（十六进制）中，必须在数字本身之前写入 x 字符（例如 \x20 或 \x4A）。

字符串字面量可以通过在每个未完成行的末尾放置反斜杠符号（\）来扩展到多行代码。

```
"string expressed in \
two lines"
```

您还可以通过一个或多个空格、制表符、换行符或任何其他有效空白字符分隔多个字符串常量来连接它们：

```
"this forms" "a single" "string" "of characters"
```

最后，如果我们希望字符串字面量明确由宽字符（wchar_t）而非窄字符（char）组成，可以在常量前加上 L 前缀：

```
L"This is a wide character string"
```

宽字符主要用于表示非英语或异国字符集。

### 布尔字面量

只有两个有效的布尔值：true 和 false。这些可以在 C++ 中使用布尔字面量 true 和 false 表达为 bool 类型的值。

### 定义的常量（#define）

您可以通过使用 #define 预处理器指令，为经常使用的常量定义自己的名称，而无需诉诸占用内存的变量。其格式是：


## C++ 语言教程

`#define identifier value`

例如：

```
#define PI 3.14159
#define NEWLINE '\n'
```

这定义了两个新常量：PI 和 NEWLINE。定义后，你可以在代码的其余部分像使用任何其他常规常量一样使用它们，例如：

```
// defined constants: calculate circumference
#include <iostream>
using namespace std;
#define PI 3.14159
#define NEWLINE '\n'
int main ()
{
  double r=5.0;
  double circle;
  circle = 2 * PI * r;
  cout << circle;
  cout << NEWLINE;
  return 0;
}
```

事实上，编译器预处理器在遇到 #define 指令时所做的唯一事情就是将其标识符（在前面的示例中，这些是 PI 和 NEWLINE）的任何出现替换为它们已定义的代码（分别是 3.14159 和 '\n'）。

#define 指令不是 C++ 语句，而是预处理器的指令；因此它将整行视为指令，并且不要求在末尾加上分号 (;)。如果在末尾追加分号字符 (;)，它也会被追加到预处理器替换的程序体中所有出现的位置。

```
31.4159
// radius
```

### 声明的常量 (const)

使用 const 前缀，你可以像声明变量一样声明具有特定类型的常量：

```
const int pathwidth = 100;
const char tabulator = '\t';
```

在这里，pathwidth 和 tabulator 是两个类型化的常量。它们像常规变量一样处理，只是它们的值在定义后不能被修改。

## C++ 语言教程

## 运算符

一旦我们知道变量和常量的存在，就可以开始对它们进行操作。为此，C++ 集成了运算符。与其他语言不同，其他语言的运算符主要是关键字，而 C++ 中的运算符大多由不属于字母表但所有键盘上都有的符号组成。这使得 C++ 代码更简洁、更具国际性，因为它较少依赖英语单词，但起初需要一点学习努力。

你不需要记住本页的所有内容。大部分细节仅作为以后需要时的参考提供。

### 赋值

`(=)`

赋值运算符将一个值赋给变量。

```
a = 5;
```

该语句将整数值 5 赋给变量 a。赋值运算符 (=) 左侧的部分称为 lvalue（左值），右侧的部分称为 rvalue（右值）。lvalue 必须是变量，而 rvalue 可以是常量、变量、操作结果或这些的任何组合。

赋值时最重要的规则是从右到左规则：赋值操作总是从右到左进行，绝不会反过来：

```
a = b;
```

该语句将变量 b（rvalue）中包含的值赋给变量 a（lvalue）。在此之前存储在 a 中的值在此操作中根本不被考虑，事实上该值会丢失。

还要注意，我们仅在赋值操作时将 b 的值赋给 a。因此，对 b 的后续更改不会影响 a 的新值。

例如，让我们看看以下代码 - 我在注释中包含了变量中存储内容的演变：

```
// assignment operator
#include <iostream>
using namespace std;
int main ()
{
  int a, b;
  a = 10;
  b = 4;
  a = b;
  b = 7;
  cout << "a:";
  cout << a;
  cout << " b:";
  cout << b;
  return 0;
}
```

这段代码的结果是 a 中包含的值为 4，b 中包含的值为 7。注意，b 的最终修改并未影响 a，尽管我们之前声明了 a = b（这是因为从右到左规则）。

```
a:4 b:7
// a:?,
// a:10,
// a:10,
// a:4,
// a:4,
// b:?,
// b:?,
// b:4,
// b:4,
// b:7
```

## C++ 语言教程

C++ 相对于其他编程语言的一个属性是，赋值操作可以作为另一个赋值操作的 rvalue（或 rvalue 的一部分）。例如：

```
a = 2 + (b = 5);
is equivalent to:
b = 5;
a = 2 + b;
```

这意味着：首先将 5 赋给变量 b，然后将 2 加上 b 之前赋值的结果（即 5）赋给 a，使 a 的最终值为 7。

以下表达式在 C++ 中也是有效的：

```
a = b = c = 5;
```

它将 5 赋给所有三个变量：a、b 和 c。

### 算术运算符 (+, -, *, /, %)

C++ 语言支持的五种算术运算是：

- + 加法
- - 减法
- * 乘法
- / 除法
- % 取模

加法、减法、乘法和除法操作分别与其各自的数学运算符完全对应。你可能不太习惯看到的唯一一个是取模；其运算符是百分号 (%)。取模是给出两个值相除余数的操作。例如，如果我们写：

```
a = 11 % 3;
```

变量 a 将包含值 2，因为 2 是 11 除以 3 的余数。

### 复合赋值 (+=, -=, *=, /=, %=, >>=, <<=, &=, ^=, |=)

当我们想要通过对变量中当前存储的值执行操作来修改该变量的值时，可以使用复合赋值运算符：

| 表达式 | 等价于 |
|------------|------------------|
| value += increase; | value = value + increase; |
| a -= 5; | a = a - 5; |
| a /= b; | a = a / b; |
| price *= units + 1; | price = price * (units + 1); |

其他所有运算符也相同。

例如：

22

## C++ 语言教程

```
// compound assignment operators
#include <iostream>
using namespace std;
int main ()
{
  int a, b=3;
  a = b;
  a+=2;
  cout << a;
  return 0;
}
```

5

// 等价于 a=a+2

### 增加和减少 (++, --)

进一步简化一些表达式，增加运算符 (++) 和减少运算符 (--) 将变量中存储的值增加或减少 1。它们分别等价于 +=1 和 -=1。因此：

```
c++;
c+=1;
c=c+1;
```

它们在功能上都等价：这三者都将 c 的值增加 1。

在早期的 C 编译器中，这三个表达式可能会根据使用的哪一个而生成不同的可执行代码。如今，这种代码优化通常由编译器自动完成，因此这三个表达式应该生成完全相同的可执行代码。

该运算符的一个特点是它可以同时用作前缀和后缀。这意味着它可以写在变量标识符之前 (++a) 或之后 (a++)。虽然在简单表达式（如 a++ 或 ++a）中两者含义完全相同，但在其他表达式中，如果增加或减少操作的结果作为外部表达式中的值进行求值，它们的含义可能有重要区别：如果增加运算符用作前缀 (++a)，则在表达式结果被求值之前增加值，因此增加后的值会被外部表达式考虑；如果用作后缀 (a++)，则在求值后增加存储在 a 中的值，因此增加操作之前存储的值会被外部表达式求值。请注意区别：

示例 1

```
B=3;
A=++B;
// A contains 4, B contains 4
```

示例 2

```
B=3;
A=B++;
// A contains 3, B contains 4
```

在示例 1 中，B 在其值被复制到 A 之前增加。而在示例 2 中，B 的值被复制到 A，然后 B 增加。

### 关系和相等运算符 (==, !=, >, <, >=, <=)

为了求值两个表达式之间的比较，我们可以使用关系和相等运算符。关系操作的结果是一个布尔值，只能是 true 或 false，具体取决于其布尔结果。

我们可能想要比较两个表达式，例如，了解它们是否相等或其中一个是否大于另一个。以下是 C++ 中可用的关系和相等运算符列表：




## C++ 语言教程

- == 等于
- != 不等于
- > 大于
- < 小于
- >= 大于或等于
- <= 小于或等于

以下是一些示例：

```
(7 == 5)
// evaluates to false.
(5 > 4)
// evaluates to true.
(3 != 2)
// evaluates to true.
(6 >= 6)
// evaluates to true.
(5 < 5)
// evaluates to false.
```

当然，除了使用数字常量外，我们还可以使用任何有效的表达式，包括变量。假设 a=2，b=3 和 c=6，

```
(a == 5)
// evaluates to false since a is not equal to 5.
(a*b >= c)
// evaluates to true since (2*3 >= 6) is true.
(b+4 > a*c)
// evaluates to false since (3+4 > 2*6) is false.
((b-2) == a)
// evaluates to true.
```

小心！赋值运算符 =（一个等号）与相等运算符 ==（两个等号）不同，前者是赋值运算符（将右侧的值赋给左侧的变量），而后者（==）是相等运算符，用于比较其两侧的两个表达式是否相等。因此，在最后一个表达式 ((b=2) == a) 中，我们首先将值 2 赋给 b，然后将其与 a 进行比较，a 也存储值 2，因此操作结果为 true。

### 逻辑运算符（!、&&、||）

运算符 ! 是 C++ 中用于执行布尔运算 NOT 的运算符，它只有一个操作数，位于其右侧，其唯一作用是反转该操作数的值，如果操作数为 true 则生成 false，如果操作数为 false 则生成 true。基本上，它返回对其操作数求值后的相反布尔值。例如：

```
!(5 == 5)
// evaluates to false because the expression at its right (5 == 5) is true.
!(6 < 4)
// evaluates to true because (6 < 4) would be false.
!true
// evaluates to false.
!false
// evaluates to true.
```

逻辑运算符 && 和 || 用于对两个表达式求值以获得单个关系结果。运算符 && 对应布尔逻辑运算 AND。如果两个操作数都为 true，则该操作结果为 true，否则为 false。下表显示了运算符 && 对表达式 a && b 求值的结果：

| a | b | a && b |
|---|---|--------|
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

运算符 || 对应布尔逻辑运算 OR。如果两个操作数中任意一个为 true，则该操作结果为 true，因此只有在两个操作数都为 false 时才为 false。以下是 a || b 的可能结果：

| a | b | a \| b |
|---|---|--------|
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

例如：

```
(( 5 == 5 ) && ( 3 > 6 ))
// evaluates to false ( true && false ).
(( 5 == 5 ) || ( 3 > 6 ))
// evaluates to true ( true || false ).
```

### 条件运算符（?）

条件运算符对表达式求值，如果表达式为 true 则返回一个值，如果表达式为 false 则返回另一个值。其格式为：

```
condition ? result1 : result2
```

如果 condition 为 true，则表达式返回 result1，否则返回 result2。

```
7==5 ? 4 : 3
// returns 3, since 7 is not equal to 5.
7>=5+2 ? 4 : 3
// returns 4, since 7 is equal to 5+2.
5>3 ? a : b
// returns the value of a, since 5 is greater than 3.
a>b ? a : b
// returns whichever is greater, a or b.
```

```
// conditional operator
#include <iostream>
using namespace std;
int main ()
{
int a,b,c;
a=2;
b=7;
c = (a>b) ? a : b;
cout << c;
return 0;
}
```

7

在此示例中，a 为 2，b 为 7，因此被求值的表达式 (a>b) 不为 true，于是问号后指定的第一个值被舍弃，而采用第二个值（冒号后的值），即 b，其值为 7。

### 逗号运算符（,）

逗号运算符 (,) 用于分隔两个或多个表达式，这些表达式出现在仅预期一个表达式的位置。当需要对一组表达式求值时，仅考虑最右侧的表达式。

例如，以下代码：

```
a = (b=3, b+2);
```

这将首先将值 3 赋给 b，然后将 b+2 赋给变量 a。因此，最终变量 a 将包含值 5，而变量 b 将包含值 3。

© Ajay Kumar Tiwari 2015. 保留所有权利

### 位运算符（&、|、^、~、<<、>>）

位运算符在修改变量时会考虑表示其存储值的位模式。

| 运算符 | 汇编 | 描述 |
|---|---|---|
| & | AND | 按位与 |
| \| | OR | 按位或（包含或） |
| ^ | XOR | 按位异或 |
| ~ | NOT | 一元补码（位反转） |
| << | SHL | 左移 |
| >> | SHR | 右移 |

### 显式类型转换运算符

类型转换运算符允许您将给定类型的数据转换为另一种类型。在 C++ 中有多种方法。最简单的一种（继承自 C 语言）是将要转换的表达式前加上用括号（()）括起来的新类型：

```
int i;
float f = 3.14;
i = (int) f;
```

前面的代码将浮点数 3.14 转换为整数值（3），小数部分被丢弃。在这里，类型转换运算符是 (int)。在 C++ 中执行相同操作的另一种方法是使用函数表示法：

```
i = int ( f );
```

C++ 中这两种类型转换方式都有效。

### sizeof()

该运算符接受一个参数，可以是类型或变量本身，并返回该类型或对象的字节大小：

```
a = sizeof ( char );
```

这将把值 1 赋给 a，因为 char 是一种占用一个字节的类型。

sizeof 返回的值是一个常量，因此始终在程序执行前确定。

### 其他运算符

在本教程的后续部分，我们将看到一些其他运算符，例如涉及指针的运算符或面向对象编程特有的运算符。每个运算符都在其各自的章节中介绍。

### 运算符优先级

编写包含多个操作数的复杂表达式时，我们可能会对哪个操作数先求值、哪个后求值产生疑问。例如，在这个表达式中：

```
a = 5 + 7 % 2
```

我们可能会怀疑它是否真正表示：

```
a = 5 + (7 % 2)
```

```
a = (5 + 7) % 2
```

```
// with a result of 6, or
```

```
// with a result of 0
```

正确答案是前两个表达式中的第一个，结果为 6。存在一个确定的顺序，规定了每个运算符的优先级，不仅适用于算术运算符（那些优先级来源于数学的运算符），也适用于 C++ 中可能出现的所有运算符。从最高到最低，优先级顺序如下：

| 级别 | 运算符 | 描述 | 结合方向 |
|------|--------|------|----------|
| 1 | :: | 作用域 | 从左到右 |
| 2 | () [] . -> ++ -- | 后缀 | 从左到右 |
| 2 | dynamic_cast | | 从左到右 |
| 2 | static_cast | | 从左到右 |
| 2 | reinterpret_cast const_cast typedef | | 从左到右 |
| 3 | ++ -- ~ ! sizeof new delete | 一元（前缀） | 从右到左 |
| 4 | * & | 间接和引用（指针） | 从右到左 |
| 5 | + - | 一元符号运算符 | 从左到右 |
| 6 | (type) | 类型转换 | 从左到右 |
| 6 | .* ->* | 指向成员的指针 | 从左到右 |
| 7 | * / % | 乘法 | 从左到右 |
| 8 | + - | 加法 | 从左到右 |
| 9 | << >> | 移位 | 从左到右 |
| 10 | < <= > >= | 关系 | 从左到右 |
| 11 | == != | 相等 | 从左到右 |
| 12 | & | 按位与 | 从左到右 |
| 13 | ^ | 按位异或 | 从左到右 |
| 14 | \| | 按位或 | 从左到右 |
| 15 | && | 逻辑与 | 从左到右 |
| 16 | \|\| | 逻辑或 | 从左到右 |
| 17 | ?: | 条件 | 从右到左 |
| 18 | = \*= /= %= += -= >>= <<= &= ^= |= | 赋值 | 从右到左 |
| 19 | , | 逗号 | 从左到右 |

结合方向定义了在表达式中存在多个同级运算符时，运算符求值的优先顺序。

可以通过使用括号（( 和 )）来消除可能的歧义，从而操纵或提高所有这些运算符优先级的可读性，如本示例所示：

```
a = 5 + 7 % 2;
```


可能被写成如下形式：

```
a = 5 + (7 % 2);
```

或

```
a = (5 + 7) % 2;
```

这取决于我们想要执行的操作。

所以如果你想要编写复杂的表达式，并且对优先级不完全确定，请始终包含括号。这也会使代码更易于阅读。

## 基本输入/输出

直到现在，前面各节中的示例程序与用户的交互非常少，甚至没有交互。

使用标准输入和输出库，我们将能够通过在屏幕上打印消息并从键盘获取用户输入来与用户交互。

C++ 使用一种称为流的便捷抽象，在顺序媒体（如屏幕或键盘）上执行输入和输出操作。流是一个对象，程序可以向其中插入或从中提取字符。我们不需要关心与流关联的物理媒体的许多规范——我们只需知道它会顺序地接受或提供字符。

标准 C++ 库包括头文件 iostream，其中声明了标准输入和输出流对象。

### 标准输出 (cout)

默认情况下，程序的标准输出是屏幕，用于访问它的 C++ 流对象是 cout。

cout 与插入运算符一起使用，该运算符写为 <<（两个"小于"符号）。

```
cout << "Output sentence"; // prints Output sentence on screen
cout << 120;// prints number 120 on screen
cout << x;// prints the content of x on screen
```

<< 运算符将其后的数据插入到其前面的流中。在上面的示例中，它将常量字符串 Output sentence、数值常量 120 和变量 x 插入到标准输出流 cout 中。

请注意，第一条指令中的句子被双引号 (") 括起来，因为它是一个常量字符串。每当我们想要使用常量字符串时，都必须将其括在双引号 (") 中，以便它们可以清楚地与变量名区分开来。例如，这两个句子有非常不同的结果：

```
cout << "Hello";
cout << Hello;
// prints Hello
// prints the content of Hello variable
```

插入运算符 (<<) 可以在单个语句中多次使用：

```
cout << "Hello, " << "I am " << "a C++ statement";
```

最后一个语句将在屏幕上打印消息 Hello, I am a C++ statement。重复插入运算符 (<<) 的实用性在我们想要打印变量和常量的组合或多个变量时得到体现：

```
cout << "Hello, I am " << age << " years old and my zipcode is " << zipcode;
```

如果我们假设 age 变量包含值 24，zipcode 变量包含 90064，则上述语句的输出将是：

```
Hello, I am 24 years old and my zipcode is 90064
```

重要的是要注意，cout 在其输出后不会添加换行符，除非我们明确指示，因此，以下语句：

```
cout << "This is a sentence.";
cout << "This is another
sentence.";
```

将在屏幕上一个接一个地显示，中间没有任何换行符：

This is a sentence.This is another sentence.

尽管我们已将它们写入 cout 的两个不同插入中。为了在输出中执行换行，我们必须显式地将换行字符插入到 cout 中。在 C++ 中，换行字符可以指定为 \n（反斜杠，n）：

```
cout << "First sentence.\n ";
cout << "Second sentence.\nThird sentence.";
```

这将产生以下输出：

First sentence.
Second sentence.
Third sentence.

此外，要添加换行符，您也可以使用 endl 操纵符。例如：

```
cout << "First sentence." << endl;
cout << "Second sentence." << endl;
```

将打印出：

First sentence.
Second sentence.

endl 操纵符产生一个换行字符，就像插入 '\n' 一样，但当它与缓冲流一起使用时，它还有一个额外的行为：缓冲区会被刷新。无论如何，在大多数情况下，cout 将是一个无缓冲流，因此您通常可以同时使用 \n 转义字符和 endl 操纵符来指定新行，而不会在其行为上有任何差异。

### 标准输入 (cin)

标准输入设备通常是键盘。在 C++ 中处理标准输入是通过对 cin 流应用重载的提取运算符 (>>) 来完成的。该运算符后面必须跟上将存储从流中提取的数据的变量。例如：

```
int age;
cin >> age;
```

第一条语句声明一个名为 age 的 int 类型变量，第二条语句等待来自 cin（键盘）的输入，以将其存储在此整数变量中。

cin 只能在按下回车键后才能处理来自键盘的输入。因此，即使您请求单个字符，从 cin 的提取也不会处理输入，直到用户在字符输入后按下回车键。

您必须始终考虑将与 cin 提取一起用作容器的变量的类型。如果您请求整数，您将得到整数；如果您请求字符，您将得到字符；如果您请求字符串，您将得到字符串。

```
// i/o example
#include <iostream>
using namespace std;
int main ()
{
  int i;
  cout << "Please enter an integer value: ";
  cin >> i;
  cout << "The value you entered is " << i;
  cout << " and its double is " << i*2 << ".\n";
  return 0;
}
```

请输入一个整数值：702
您输入的值是 702 及其
双倍是
1404。

程序的用户可能是导致即使是使用 cin 的最简单程序（如我们刚才看到的）也会出错的因素之一。因为如果您请求整数值，而用户输入了一个名称（通常是一串字符），结果可能导致您的程序运行不正常，因为这不是我们期望用户提供的内容。因此，当您使用 cin 提取提供的数据输入时，您将不得不信任您的程序的用户会合作，并且当请求整数值时，他/她不会输入他/她的姓名或类似内容。稍后，当我们看到 stringstream 类时，我们将看到解决此类用户输入可能引起的错误的一个可能方案。

您也可以使用 cin 请求用户输入多个数据：

```
cin >> a >> b;
```

等效于：

```
cin >> a;
```

```
cin >> b;
```

在这两种情况下，用户都必须提供两个数据，一个用于变量 a，另一个用于变量 b，它们可以由任何有效的空白分隔符分隔：空格、制表符或换行符。

### cin 和字符串

我们可以使用 cin 与提取运算符 (>>) 获取字符串，就像我们对待基本数据类型变量一样：

```
cin >> mystring;
```

但是，如前所述，cin 提取在遇到任何空白字符时立即停止读取，因此在这种情况下，我们每次提取只能得到一个单词。这种行为可能是我们想要的，也可能不是；例如，如果我们想要从用户那里获取一个句子，此提取操作就没有用处。

为了获取整行，我们可以使用 getline 函数，这是使用 cin 获取用户输入的更推荐方式：

```
// cin with strings
#include <iostream>
#include <string>
using namespace std;
int main ()
{
  string mystr;
  cout << "What's your name? ";
  getline (cin, mystr);
  cout << "Hello " << mystr << ".\n";
  cout << "What is your favorite team? ";
  getline (cin, mystr);
  cout << "I like " << mystr << " too!\n";
  return 0;
}
```

请问您的名字？Juan
SouliÃ© Ã‰Â½.
你好 Juan SouliÃ© Ã‰Â½.
您最喜欢的球队是什么？The
Isotopes
我也喜欢 The Isotopes ！

请注意，在对 getline 的两次调用中，我们都使用了相同的字符串标识符 (mystr)。程序在第二次调用中所做的只是用新输入的内容替换之前的内容。

### stringstream

标准头文件 <sstream> 定义了一个名为 stringstream 的类，它允许基于字符串的对象被

被视为流。这样我们就可以从/到字符串执行提取或插入操作，这对于将字符串转换为数值以及反之尤其有用。例如，如果我们想从字符串中提取一个整数，可以写：

```
string mystr ("1204");
int myint;
stringstream(mystr) >> myint;
```

这声明了一个值为“1204”的字符串对象和一个int对象。然后我们使用stringstream的构造函数从字符串对象构造此类型的对象。因为我们可以像使用流一样使用stringstream对象，所以我们可以像对cin使用提取运算符（>>）后跟一个int类型变量一样，从中提取一个整数。

这段代码执行后，变量myint将包含数值1204。

```
// stringstreams
#include <iostream>
#include <string>
#include <sstream>
using namespace std;

int main ()
{
  string mystr;
  float price=0;
  int quantity=0;
  cout << "Enter price: ";
  getline (cin,mystr);
  stringstream(mystr) >> price;
  cout << "Enter quantity: ";
  getline (cin,mystr);
  stringstream(mystr) >> quantity;
  cout << "Total price: " << price*quantity << endl;
  return 0;
}
```

在这个示例中，我们间接地从标准输入获取数值。我们不是直接从标准输入提取数值，而是将标准输入（cin）中的行读入一个字符串对象（mystr），然后从该字符串中提取整数值到一个int类型的变量（quantity）中。

```
Enter price: 22.25
Enter quantity: 7
Total price: 155.75
```

32

© Ajay Kumar Tiwari 2015. 版权所有

《C++ 语言教程》

使用这种方法，而不是直接提取整数值，我们可以更好地控制用户输入数值时发生的情况，因为我们将获取用户输入的过程（现在我们只需请求输入行）与对该输入的解释分离开来。因此，在所有对用户输入要求较高的程序中，通常更倾向于使用这种方法来获取用户的数值。

《C++ 语言教程》

## 控制结构

程序通常不仅限于指令的线性序列。在其运行过程中，可能会分支、重复代码或做出决策。为此，C++提供了控制结构，用于指定我们的程序要做什么、何时做以及在什么情况下做。

引入控制结构后，我们需要引入一个新概念：复合语句或块。块是一组语句，像所有C++语句一样由分号（;）分隔，但被组合在一起并用花括号括起来：{ }：

```
{ statement1; statement2;
statement3; }
```

本节中我们将看到的大多数控制结构在其语法中都需要一个通用语句。语句可以是简单语句（以分号结尾的简单指令）或复合语句（在块中分组的多条指令），如刚才所述。如果我们希望语句是简单语句，则不需要将其括在花括号（{}）中。但如果我们希望语句是复合语句，则必须将其括在花括号（{}）之间，形成一个块。

### 条件结构：if 和 else

if关键字仅在条件满足时才用于执行语句或块。其形式为：

```
if (condition) statement
```

其中condition是正在求值的表达式。如果该条件为真，则执行statement。如果为false，则忽略statement（不执行），程序继续在该条件结构之后执行。

例如，以下代码片段仅在变量x中存储的值确实为100时才打印"x is 100"：

```
if (x == 100)
cout << "x is 100";
```

如果我们希望在条件为真时执行多条语句，可以使用花括号{}指定一个块：

```
if (x == 100)
{
cout << "x is ";
cout << x;
}
```

我们还可以使用else关键字指定如果条件不满足时我们希望发生什么。其与if连用的形式为：

```
if (condition) statement1 else statement2
```

例如：

《C++ 语言教程》

```
if (x == 100)
cout << "x is 100";
else
cout << "x is not 100";
```

如果x的值确实为100，则在屏幕上打印"x is 100"，但如果没有——且仅当没有时——它会打印"x is not 100"。

if + else结构可以串联，目的是验证一系列值。以下示例展示了其用法，用于判断当前存储在x中的值是正数、负数还是都不是（即零）：

```
if (x > 0)
    cout << "x is positive";
else if (x < 0)
    cout << "x is negative";
else
    cout << "x is 0";
```

请记住，如果我们希望执行多条语句，必须将它们分组在一个块中，用花括号{}括起来。

### 迭代结构（循环）

循环的目的是重复执行一条语句一定次数，或在条件满足时重复执行。

### while循环

其格式为：

```
while (expression)
statement
```

其功能仅是在expression中设置的条件为真时重复执行statement。

例如，我们将使用while循环编写一个倒计时程序：

```
// custom countdown using while
#include <iostream>
using namespace std;
int main ()
{
 int n;
 cout << "Enter the starting number > ";
 cin >> n;
 while (n>0) {
 cout << n << ", ";
 --n;
 }
 cout << "FIRE!\n";
 return 0;
}
```

程序启动时，用户会被提示输入倒计时的起始数字。然后while循环开始，如果用户输入的值满足条件n>0（即n大于零），则条件后面的块将被执行，并在条件（n>0）保持为真时重复。

前一个程序的整个过程可以根据以下脚本进行解释（从main开始）：

Enter the starting number >

8

8, 7, 6, 5, 4, 3, 2, 1, FIRE!

35

© Ajay Kumar Tiwari 2015. 版权所有

《C++ 语言教程》

- 1. 用户为n赋值
- 2. 检查while条件（n>0）。此时有两种可能性：
  - 条件为真：执行statement（转到步骤3）
  - 条件为假：忽略statement并在其后继续（转到步骤5）
- 3. 执行statement：
  ```
  cout << n << ",";
  --n;
  ```
  （在屏幕上打印n的值，并将n减1）
- 4. 块结束。自动返回步骤2
- 5. 在块之后继续程序：打印FIRE!并结束程序。

在创建while循环时，我们必须始终考虑它必须在某个点结束，因此我们必须在块中提供某种方法，以便在某个点强制条件变为假，否则循环将无限循环下去。在此示例中，我们包含了--n；它将条件中正在求值的变量（n）的值减一——这将在一定数量的循环迭代后最终使条件（n>0）变为假：更具体地说，当n变为0时，我们的while循环和倒计时就结束了。

当然，对于我们的计算机来说，这是一个非常简单的操作，因此整个倒计时会立即完成，数字之间没有任何实际延迟。

### do-while循环

其格式为：

do statement while (condition);

其功能与while循环完全相同，只不过do-while循环中的条件是在statement执行后而不是之前求值的，即使条件从未满足，也能保证statement至少执行一次。例如，以下示例程序会回显您输入的任何数字，直到您输入0。

```
// number echoer
#include <iostream>
using namespace std;
int main ()
{
unsigned long n;
do {
cout << "Enter number (0 to end): ";
cin >> n;
cout << "You entered: " << n << "\n";
} while (n != 0);
return 0;
}
```

Enter number
You entered:
Enter number
You entered:



## C++ 语言教程

输入数字
你输入了：
(0 结束): 12345
12345
(0 结束): 160277
160277
(0 结束): 0
0

do-while 循环通常用于循环结束条件在循环语句内部确定的情况，就像前面的例子一样，其中块内的用户输入用于确定循环是否结束。事实上，如果在前面的例子中你从不输入值 0，你可能会被无限期地提示输入更多数字。

### for 循环

其格式是：
for (initialization; condition; increase)
statement;

## C++ 语言教程

它的主要功能是在条件保持为真时重复执行语句，类似于 while 循环。但除此之外，for 循环提供了特定位置来包含初始化语句和增量语句。因此，这个循环专门设计用于执行带有计数器的重复操作，该计数器在每次迭代中初始化和增加。

它的工作方式如下：

1. 执行 initialization。通常它是计数器变量的初始值设置。这只执行一次。
2. 检查 condition。如果为真，循环继续；否则循环结束并跳过 statement（不执行）。
3. 执行 statement。像往常一样，它可以是单个语句，也可以是用花括号 { } 包围的块。
4. 最后，执行 increase 字段中指定的内容，循环返回到步骤 2。

下面是使用 for 循环的倒计时示例：

```
// countdown using a for loop

#include <iostream>
using namespace std;
int main ()
{
for (int n=10; n>0; n--) {
cout << n << ", ";
}
cout << "FIRE!\n";
return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, 2, 1, FIRE!

初始化和增量字段是可选的。它们可以保持为空，但在所有情况下，它们之间的分号必须写出。例如，如果我们想指定无初始化和无增量，可以写：for (;n<10;)；或者如果我们想包含增量字段但无初始化（可能是因为变量之前已经初始化），可以写：for (;n<10;n++)。

可选地，使用逗号运算符 (,) 我们可以在 for 循环包含的任何字段中指定多个表达式，例如在初始化中。逗号运算符 (,) 是表达式分隔符，它用于在通常只期望一个表达式的地方分隔多个表达式。例如，假设我们想在循环中初始化多个变量：

```
for ( n=0, i=100 ; n!=i ; n++, i--
)
{
// whatever here...
}
```

如果 n 和 i 在循环内都未被修改，此循环将执行 50 次：n 从 0 开始，i 从 100 开始，条件是 n!=i（即 n 不等于 i）。因为 n 每次增加 1，i 每次减少 1，所以循环条件在第 50 次循环后变为假，此时 n 和 i 都将等于 50。

## C++ 语言教程

### 跳转语句

### break 语句

使用 break 我们可以退出循环，即使其结束条件未满足。它可以用于结束无限循环，或强制在自然结束前结束循环。例如，我们将在自然结束前停止倒计时（也许是因为发动机检查失败？）：

```
// break loop example
#include <iostream>
using namespace std;
int main ()
{
  int n;
  for (n=10; n>0; n--)
  {
    cout << n << ", ";
    if (n==3)
    {
      cout << "countdown aborted!";
      break;
    }
  }
  return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, countdown aborted!

### continue 语句

continue 语句会导致程序跳过当前迭代中循环的其余部分，仿佛已到达语句块的末尾，从而跳转到下一次迭代的开始。

例如，我们将在倒计时中跳过数字 5：

```
// continue loop example
#include <iostream>
using namespace std;
int main ()
{
for (int n=10; n>0; n--) {
if (n==5) continue;
cout << n << ", ";
}
cout << "FIRE!\n";
return 0;
}
```

10, 9, 8, 7, 6, 4, 3, 2, 1, FIRE!

### goto 语句

goto 允许对程序中的另一个点进行绝对跳转。应谨慎使用此功能，因为其执行会导致无条件跳转，忽略任何类型的嵌套限制。

目标点由标签标识，然后用作 goto 语句的参数。标签由有效标识符后跟冒号 (:) 组成。

一般来说，除了低级编程爱好者可能为其找到的用途外，此指令在结构化或面向对象编程中没有具体用途。例如，这是我们使用 goto 的倒计时循环：

## C++ 语言教程

```
// goto loop example
#include <iostream>
using namespace std;
int main ()
{
  int n=10;
  loop:
  cout << n << ", ";
  n--;
  if (n>0) goto loop;
  cout << "FIRE!\n";
  return 0;
}
```

10, 9, 8, 7, 6, 5, 4, 3, 2, 1, FIRE!

### exit 函数

exit 是在 cstdlib 库中定义的函数。

exit 的目的是使用特定退出代码终止当前程序。其原型是：

```
void exit (int exitcode);
```

exitcode 由某些操作系统使用，并可能被调用程序使用。按照惯例，退出代码 0 表示程序正常结束，任何其他值都表示发生了某些错误或意外结果。

### 选择结构：switch

switch 语句的语法有点特殊。其目的是检查表达式的几个可能常量值。这与本节开头使用多个 if 和 else if 指令的串联所做的类似。其形式如下：

```
switch (expression)
{
case constant1:
group of statements 1;
break;
case constant2:
group of statements 2;
break;
.
.
.
default:
default group of statements
}
```

它的工作方式如下：switch 计算 expression 并检查它是否等同于 constant1，如果是，它将执行语句组 1，直到找到 break 语句。当找到此 break 语句时，程序将跳转到 switch 选择结构的末尾。

如果 expression 不等于 constant1，则将其与 constant2 进行检查。如果等于此，它将执行语句组 2，直到找到 break 关键字，然后跳转到 switch 选择结构的末尾。

最后，如果 expression 的值与之前指定的任何常量都不匹配（你可以包含任意数量的 case 标签来检查值），程序将执行 default: 标签后包含的语句（如果存在，因为它是可选的）。

© Ajay Kumar Tiwari 2015. 版权所有

## C++ 语言教程

以下两个代码片段的行为相同：

- switch 示例
- if-else 等效

**switch 示例：**
```
switch (x) {
case 1:
cout << "x is 1";
break;
case 2:
cout << "x is 2";
break;
default:
cout << "value of x unknown";
}
```

**if-else 等效：**
```
if (x == 1) {
cout << "x is 1";
}
else if (x == 2) {
cout << "x is 2";
}
else {
cout << "value of x unknown";
}
```

switch 语句在 C++ 语言中有点特殊，因为它使用标签而不是块。这迫使我们在希望为特定条件执行的语句组后放置 break 语句。否则，其余语句（包括对应其他标签的语句）也将执行，直到到达 switch 选择块的末尾或遇到 break 语句。

例如，如果我们在 case one 的第一组后没有包含 break 语句，程序不会自动跳转到 switch 选择块的末尾，而是会继续执行其余语句，直到遇到 break 指令或 switch 选择块的末尾。这使得为每个 case 的语句周围包含花括号 { } 变得不必要，并且对于表达式被评估的不同可能值，也可以有用地执行相同的指令块。例如：

```
switch (x) {
case 1:
case 2:
case 3:
cout << "x is 1, 2 or 3";
break;
default:
cout << "x is not 1, 2 nor 3";
}
```

请注意，switch 只能用于将表达式与常量进行比较。因此，我们不能将变量作为标签（例如 case n:，其中 n 是变量）或范围（case 1...3:），因为它们不是有效的 C++ 常量。

如果需要检查范围或非常量值，请使用 if 和 else if 语句的串联。





## C++ 语言教程

## 函数（一）

使用函数，我们可以以更模块化的方式构建程序，充分发挥结构化编程在 C++ 中所能提供的所有潜力。

函数是一组语句，当从程序的某个点调用它时会被执行。其格式如下：

```
type name ( parameter1, parameter2, ...) {
statements }
```

其中：

type 是函数返回的数据的数据类型说明符。

name 是用于调用函数的标识符。

parameters（可根据需要定义任意多个）：每个参数由一个数据类型说明符后跟一个标识符组成，就像任何常规变量声明一样（例如：int x），并在函数内部作为常规局部变量起作用。它们允许在调用函数时向函数传递参数。不同的参数之间用逗号分隔。

statements 是函数体。它是由花括号 { } 包围的一组语句块。

下面是第一个函数示例：

```
// function example
```

```
#include <iostream>
using namespace std;
int addition (int a, int b)
{
 int r;
 r=a+b;
 return (r);
}

int main ()
{
 int z;
 z = addition (5,3);
 cout << "The result is " << z;
 return 0;
}
```

要研究这段代码，首先请记住本教程开头说过的一点：C++ 程序总是从 main 函数开始执行。因此我们将从 main 函数开始。

我们可以看到 main 函数首先声明了 int 类型的变量 z。紧接着，我们看到对名为 addition 的函数的调用。仔细观察，你会发现函数调用的结构与几行代码之前的函数声明本身之间存在相似之处：

结果是 8

参数和实参有着清晰的对应关系。在 main 函数中，我们调用 addition 并传递了两个值：5 和 3，它们分别对应函数 addition 中声明的 int a 和 int b 参数。

## C++ 语言教程

当从 main 中调用函数时，控制权由 main 移交给函数 addition。调用中传递的两个参数的值（5 和 3）被复制到函数内部的局部变量 int a 和 int b 中。

函数 addition 声明了另一个局部变量（int r），并通过表达式 r=a+b，将 a 加 b 的结果赋值给 r。由于传递给 a 和 b 的实际参数分别为 5 和 3，因此结果为 8。

下面这行代码：

```
return (r);
```

结束函数 addition，并将控制权返回给最初调用它的函数（在此例中为 main）。此时，程序从被 addition 调用中断的同一点继续其正常流程。此外，由于函数 addition 中的 return 语句指定了一个值：即变量 r 的内容（return (r);），在当时该值为 8。这个值就成为函数调用求值的结果。

因此，函数返回的值就是函数调用在求值时本身所得到的值，变量 z 将被设置为 addition (5, 3) 返回的值，即 8。换一种解释方式，你可以想象函数调用（addition (5,3)）被字面替换为它返回的值（8）。

main 中的下一行代码是：

```
cout << "The result is " << z;
```

正如你可能已经预料到的，这会在屏幕上打印出结果。

## C++ 语言教程

## 变量作用域

在函数或任何其他内部块中声明的变量，其作用域仅限于其自身的函数或自身的块，不能在它们之外使用。例如，在前一个示例中，不可能直接在函数 main 中使用变量 a、b 或 r，因为它们是函数 addition 的局部变量。同样，也不可能直接在函数 addition 中使用变量 z，因为它是函数 main 的局部变量。

因此，局部变量的作用域仅限于其声明所在的相同块级别。不过，我们也可以声明全局变量；这些变量在代码的任何位置（函数内部和外部）都可见。要声明全局变量，只需在任何函数或块之外声明该变量；也就是说，直接在程序主体中声明。

下面是关于函数的另一个示例：

## C++ 语言教程

```
// function example
#include <iostream>
using namespace std;
int subtraction (int a, int b)
{
  int r;
  r=a-b;
  return (r);
}
int main ()
{
  int x=5, y=3, z;
  z = subtraction (7,2);
  cout << "The first result is " << z << '\n';
  cout << "The second result is " << subtraction (7,2)
  << '\n';
  cout << "The third result is " << subtraction (x,y) <<
  '\n';
  z= 4 + subtraction (x,y);
  cout << "The fourth result is "<< z << '\n';
  return 0;
}
```

第一个结果是 5
第二个结果是 5
第三个结果是 2
第四个结果是 6

在这种情况下，我们创建了一个名为 subtraction 的函数。该函数所做的唯一事情就是减去传递的两个参数并返回结果。

不过，如果我们检查 main 函数，会发现我们对函数 subtraction 进行了多次调用。

我们使用了一些不同的调用方法，以便你了解函数可以被调用的其他方式或时机。

为了完全理解这些示例，你必须再次考虑：函数调用可以被该函数调用本身将要返回的值所替换。例如，第一种情况（你应该已经知道，因为这是我们在之前示例中使用过的相同模式）：

```
z = subtraction (7,2);
cout << "The first result is " << z;
```

如果我们用函数返回的值（即 5）替换函数调用，那么将会得到：

```
z = 5;
cout << "The first result is " << z;
```

同样地

```
cout << "The second result is " << subtraction (7,2);
```

与前一次调用具有相同的结果，但在此例中，我们将 subtraction 的调用直接作为 cout 的插入参数。只需考虑结果与我们写下以下内容相同：

```
cout << "The second result is " << 5;
```

因为 5 是 subtraction (7,2) 返回的值。

在以下情况下：

```
cout << "The third result is " << subtraction (x,y);
```

## C++ 语言教程

我们引入的唯一新内容是 subtraction 的参数是变量而不是常量。

这完全有效。在此例中，传递给函数 subtraction 的值是 x 和 y 的值，分别为 5 和 3，结果为 2。

第四种情况也是类似的。只需注意，与其写：

```
z = 4 + subtraction (x,y);
```

我们也可以写：

```
z = subtraction (x,y) + 4;
```

得到完全相同的结果。我互换了位置，以便你可以看到分号（;）放在整个语句的末尾。它不一定非要紧跟在函数调用之后。解释可能再次是：你可以想象函数可以被其返回值所替换：

```
z = 4 + 2;
```

```
z = 2 + 4;
```

## 无类型函数 void 的使用

如果你还记得函数声明的语法：

```
type name ( argument1, argument2 ...)
statement
```

你会发现声明以一个类型开头，即函数本身的类型（也就是说，函数将通过 return 语句返回的数据的类型）。但是，如果我们不想返回任何值呢？

想象一下，我们想要创建一个仅用于在屏幕上显示消息的函数。我们不需要它返回任何值。在这种情况下，我们应该为函数使用 void 类型说明符。这就是



一个特殊的说明符，用于表示没有类型。

```cpp
// void function example
#include <iostream>
using namespace std;
void printmessage ()
{
    cout << "I'm a function!";
}
int main ()
{
    printmessage ();
    return 0;
}
```

void 也可以用在函数的参数列表中，以显式指定我们希望函数在被调用时不接受任何实际参数。例如，函数 printmessage 本可以声明为：

```cpp
void printmessage (void)
{
    cout << "I'm a function!";
}
```

在参数列表中指定 void 是可选的。在 C++ 中，如果我们想要一个不带参数的函数，参数列表可以直接留空。

我是一个函数！

## C++ 语言教程

你必须始终记住，调用函数的格式包括指定其名称，并将其参数括在圆括号之间。参数不存在并不能免除我们编写圆括号的义务。因此，对 printmessage 的调用是：

```cpp
printmessage ();
```

圆括号清楚地表明这是对函数的调用，而不是变量名或其他 C++ 语句。以下调用是不正确的：

```cpp
printmessage;
```

## C++ 语言教程

### 函数 (II)

### 按值传递和按引用传递的参数

到目前为止，在我们看到的所有函数中，传递给函数的参数都是按值传递的。

这意味着，在调用带参数的函数时，我们传递给函数的是它们值的副本，而绝不是变量本身。例如，假设我们使用以下代码调用我们的第一个函数 addition：

```cpp
int x=5, y=3, z;
z = addition ( x , y );
```

在这种情况下，我们所做的是调用函数 addition 并传递 x 和 y 的值，即分别为 5 和 3，而不是变量 x 和 y 本身。

这样一来，当调用函数 addition 时，其局部变量 a 和 b 的值分别变为 5 和 3，但在函数 addition 内部对 a 或 b 的任何修改都不会影响其外部 x 和 y 的值，因为变量 x 和 y 本身并没有被传递给函数，而只是在调用函数时它们值的副本。

但可能存在一些情况，你需要从函数内部操作外部变量的值。为此，我们可以使用按引用传递的参数，如以下示例中的函数 duplicate 所示：

```cpp
// passing parameters by reference
#include <iostream>
using namespace std;
void duplicate (int& a, int& b, int& c)
{
  a*=2;
  b*=2;
  c*=2;
}
int main ()
{
  int x=1, y=3, z=7;
  duplicate (x, y, z);
  cout << "x=" << x << " , y=" << y << " , z=" << z;
  return 0;
}
```

首先应该引起你注意的是，在 duplicate 的声明中，每个参数的类型后面都跟着一个和号（&）。这个和号指定了相应的参数是按引用而非按值传递的。

当按引用传递变量时，我们传递的不是其值的副本，而是以某种方式将变量本身传递给函数，因此对局部变量所做的任何修改都会影响作为参数传递给函数调用的对应变量。

x=2, y=6, z=14

47

## C++ 语言教程

换一种方式解释，我们将 a、b 和 c 与函数调用中传递的参数（x、y 和 z）关联起来，对函数内部 a 所做的任何更改都会影响其外部 x 的值。对 b 所做的任何更改都会影响 y，c 和 z 也是如此。

这就是为什么我们程序的输出（显示调用 duplicate 后存储在 x、y 和 z 中的值）显示了 main 中所有三个变量的值都翻了一倍。

如果在声明以下函数时：

```cpp
void duplicate (int& a, int& b, int& c)
```

我们是这样声明它的：

```cpp
void duplicate (int a, int b, int c)
```

即，没有和号（&），我们将不会按引用传递变量，而是传递它们值的副本，因此，我们程序在屏幕上的输出将是 x、y 和 z 的值，且未被修改。

按引用传递也是允许函数返回多个值的有效方式。例如，这里有一个函数，它返回第一个参数的前一个数和后一个数。

```cpp
// more than one returning value
#include <iostream>
using namespace std;
void prevnext (int x, int& prev, int& next)
{
prev = x-1;
next = x+1;
}

int main ()
{
int x=100, y, z;
prevnext (x, y, z);
cout << "Previous=" << y << " , Next=" << z;
return 0;
}
```

Previous=99,
Next=101

### 参数中的默认值

在声明函数时，我们可以为每个最后的参数指定一个默认值。如果在调用函数时相应的参数留空，则将使用此值。为此，我们只需在函数声明中为参数使用赋值运算符和一个值。如果在调用函数时未传递该参数的值，则使用默认值，但如果指定了值，则忽略此默认值，改用传递的值。例如：

## C++ 语言教程

// default values in functions

```cpp
#include <iostream>
using namespace std;
int divide (int a, int b=2)
{
  int r;
  r=a/b;
  return (r);
}
int main ()
{
  cout << divide (12);
  cout << endl;
  cout << divide (20,4);
  return 0;
}
```

6
5

正如我们在程序主体中所见，函数 divide 有两次调用。第一次：divide (12)。我们只指定了一个参数，但函数 divide 最多允许两个。因此，函数 divide 假设第二个参数是 2，因为我们指定了如果未传递此参数则发生这种情况（注意函数声明，它以 int b=2 结尾，而不仅仅是 int b）。因此，此函数调用的结果是 6（12/2）。在第二次调用：divide (20,4) 中，有两个参数，因此 b 的默认值（int b=2）被忽略，b 采用作为参数传递的值，即 4，使得返回结果等于 5（20/4）。

### 重载函数

在 C++ 中，如果两个不同函数的参数类型或数量不同，它们可以具有相同的名称。这意味着，如果函数具有不同数量的参数或参数中不同的类型，你可以给多个函数相同的名称。例如：

```cpp
// overloaded function
#include <iostream>
using namespace std;
int operate (int a, int b)
{
  return (a*b);
}
float operate (float a, float b)
{
  return (a/b);
}
int main ()
{
  int x=5,y=2;
  float n=5.0,m=2.0;
  cout << operate (x,y);
  cout << "\n";
  cout << operate (n,m);
  cout << "\n";
  return 0;
}
```

在此示例中，我们定义了两个同名函数 operate，但其中一个接受两个 int 类型的参数，另一个接受两个 float 类型的参数。编译器通过检查调用函数时作为参数传递的类型，知道在每种情况下调用哪一个。如果用两个 int 作为参数调用，它将调用原型中有两个 int 参数的函数；如果用两个 float 调用，它将调用原型中有两个 float 参数的函数。

在第一次调用 operate 时，传递的两个参数是 int 类型，因此调用了第一个原型的函数；该函数返回两个参数相乘的结果。而第二次调用传递两个 float 类型的参数，因此调用了第二个原型的函数。该函数行为不同：它将一个参数除以另一个。因此，对 operate 的调用行为取决于传递的参数类型，因为该函数已被重载。

请注意，函数不能仅通过其返回类型来重载。至少一个参数必须具有不同的类型。

### 内联函数

inline 说明符指示编译器，对于特定函数，优先使用内联替换而非常规函数调用机制。这不会改变函数本身的行为，而是用于向编译器建议：由函数体生成的代码应插入到每个调用该函数的位置，而不是只插入一次并对其执行常规调用，后者通常涉及运行时的一些额外开销。

其声明格式为：

```cpp
inline type name ( arguments ... ) { instructions ... }
```


和对其他函数的调用一样。调用函数时不需要包含 inline 关键字，只需在其声明中包含。

大多数编译器在更方便时已经优化代码以生成内联函数。此说明符仅向编译器指示该函数优先使用内联。

### 递归性

递归性是函数可以由自身调用的属性。它对许多任务很有用，例如排序或计算数字的阶乘。例如，要获得一个数字的阶乘（n!），数学公式如下：

n! = n * (n-1) * (n-2) * (n-3) ... * 1

更具体地说，5!（5 的阶乘）将是：

5! = 5 * 4 * 3 * 2 * 1 = 120

以及一个在 C++ 中计算此值的递归函数可能是：

```
// factorial calculator
#include <iostream>
using namespace std;
long factorial (long a)
{
if (a > 1)
return (a * factorial (a-1));
else
return (1);
}
int main ()
{
long number;
cout << "Please type a number: ";
cin >> number;
cout << number << "! = " << factorial(number);
return 0;
}
```

请注意，在函数 factorial 中我们包含了对其自身的调用，但仅当传递的参数大于 1 时才调用，因为否则该函数将执行无限递归循环，一旦到达 0 就会继续乘以所有负数（可能在运行时引发栈溢出错误）。

该函数有一个限制，因为我们在其设计中使用的数据类型（long）为了更简单。给出的结果对于远大于 10! 或 15! 的值将不有效，具体取决于你编译它的系统。

```
Please type a number:
9
9! = 362880
```

### 声明函数

到目前为止，我们在源代码中对函数调用的第一次出现之前，都定义了所有函数。

这些调用通常位于函数 main 中，我们始终将其放在源代码的末尾。如果你尝试重复迄今描述的一些函数示例，但将函数 main 放在从其中调用的任何其他函数之前，你很可能会得到编译错误。原因是，要能够调用函数，它必须在代码的某个较早点被声明，就像我们在所有示例中所做的那样。

但是，有一种替代方法可以避免在函数可在 main 或其他函数中使用之前编写其完整代码。这可以通过在函数使用之前仅声明其原型，而不是完整定义来实现。此声明比完整定义更短，但足够重要，以便编译器确定其返回类型和参数类型。

其形式是：

```
type name ( argument_type1,
argument_type2, ...);
```

它与函数定义相同，只是不包括函数本身的主体（即，在正常定义中用大括号 { } 括起来的函数语句），相反，我们用强制分号 (;) 结束原型声明。

参数枚举不需要包含标识符，而只需要包含类型说明符。在原型声明中，为每个参数包含名称（如在函数定义中）是可选的。例如，我们可以声明一个名为 protofunction 的函数，带有两个 int 参数，使用以下任何一种声明：

```
int protofunction (int first, int second);
```

```
int protofunction (int, int);
```

无论如何，为每个变量包含名称会使原型更易读。

```
// declaring functions
prototypes
#include <iostream>
using namespace std;
void odd (int a);
void even (int a);
int main ()
{
int i;
do {
cout << "Type a number (0 to exit): ",
cin >> i;
odd (i);
} while (i!=0);
return 0;
}
```

```
void odd (int a)
{
if ((a%2)!=0) cout << "Number is odd.\n";
else even (a);
}
```

```
void even (int a)
{
if ((a%2)==0) cout << "Number is even.\n";
else odd (a);
}
```

```
Type a number (0 to exit): 9
Number is odd.
Type a number (0 to exit): 6
Number is even.
Type a number (0 to exit): 1030
Number is even.
Type a number (0 to exit): 0
```

这个示例确实不是效率的示例。我确信，到这一点你已经可以编写一个具有相同结果的程序，但只使用此示例中使用的一半代码行数。无论如何，这个示例说明了原型的工作原理。此外，在这个具体示例中，至少对两个函数中的一个进行原型声明是必要的，以便在没有错误的情况下编译代码。

我们首先看到的是函数 odd 和 even 的声明：

```
void odd (int a);
void even (int a);
```

这允许在定义这些函数之前使用它们，例如，在 main 中，main 现在位于一些人认为程序起始更合乎逻辑的地方：源代码的开头。

无论如何，该程序需要至少在定义之前声明一个函数的原因是，在 odd 中有一个对 even 的调用，在 even 中有一个对 odd 的调用。如果两个函数都没有事先声明，就会发生编译错误，因为 odd 将不可见于 even（因为它尚未声明），或者 even 将不可见于 odd（出于相同原因）。

有些程序员觉得将所有函数的原型放在源代码中的同一位置很实用，这可以通过在程序开头声明所有函数原型来轻松实现。

## 复合数据类型

### 数组

数组是一系列相同类型的元素，放置在连续的内存位置中，可以通过向唯一标识符添加索引来单独引用。

这意味着，例如，我们可以在数组中存储 5 个 int 类型的值，而无需声明 5 个不同的变量，每个变量都有不同的标识符。相反，使用数组，我们可以用唯一标识符存储 5 个相同类型的不同值，例如 int。

例如，一个名为 billy 的数组，用于包含 5 个 int 类型的整数值，可以这样表示：其中每个空白面板代表数组的一个元素，在本例中为 int 类型的整数值。这些元素从 0 编号到 4，因为在数组中，第一个索引始终是 0，与其长度无关。

像普通变量一样，数组在使用前必须声明。C++ 中数组的典型声明是：

```
type name [elements];
```

其中 type 是有效类型（如 int、float...），name 是有效标识符，elements 字段（始终用方括号 [] 括起来）指定数组需要包含多少个这些元素。

因此，要声明一个名为 billy 的数组，如上图所示，只需：

```
int billy [5];
```

注意：方括号 [] 内的 elements 字段表示数组将保存的元素数量，必须是常量值，因为数组是非动态内存块，其大小必须在执行前确定。要创建可变长度的数组，需要动态内存，这将在后续教程中解释。

### 初始化数组

在声明局部作用域的常规数组（例如在函数内）时，如果我们不另行指定，其元素默认不会初始化为任何值，因此在其中存储某个值之前，其内容将是不确定的。另一方面，全局数组和静态数组的元素会自动用其默认值初始化，对于所有基本类型，这意味着它们被填充为零。

在两种情况下，无论是局部还是全局，当我们声明数组时，都有可能通过将值括在大括号 { } 中来为其每个元素分配初始值。例如：

```
int billy [5] = { 16, 2, 77, 40, 12071 };
```

此声明将创建如下数组：




## C++ 语言教程

大括号 { } 中的值的数量不得大于我们在方括号 [ ] 中为数组声明的元素数量。例如，在数组 billy 的示例中，我们声明它有 5 个元素，而在大括号 { } 内的初始值列表中，我们指定了 5 个值，每个元素一个。

当为数组提供初始值时，C++ 允许将方括号留空 [ ]。在这种情况下，编译器将假设与大括号 { } 中包含的值数量匹配的数组大小：

```
int billy [] = { 16, 2, 77, 40, 12071 };
```

在此声明后，数组 billy 的长度为 5 个 int，因为我们提供了 5 个初始化值。

### 访问数组的值

在程序中数组可见的任何位置，我们都可以像访问普通变量一样单独访问其任何元素的值，从而既能读取也能修改其值。格式简单如下：

```
name[index]
```

按照之前 billy 有 5 个元素且每个元素类型为 int 的示例，我们可以用来引用每个元素的名称如下：

例如，要将值 75 存储在 billy 的第三个元素中，我们可以编写以下语句：

```
billy[2] = 75;
```

例如，要将 billy 第三个元素的值传递给名为 a 的变量，我们可以编写：

```
a = billy[2];
```

因此，表达式 billy[2] 在所有方面都像 int 类型的变量。

请注意，billy 的第三个元素指定为 billy[2]，因为第一个是 billy[0]，第二个是 billy[1]，因此第三个是 billy[2]。出于同样的原因，其最后一个元素是 billy[4]。因此，如果我们写 billy[5]，我们将访问 billy 的第六个元素，从而超出数组大小。

在 C++ 中，超出数组有效索引范围在语法上是正确的。这可能会造成问题，因为访问超出范围的元素不会导致编译错误，但可能导致运行时错误。之所以允许这样做，将在我们开始使用指针时进一步说明。

此时，清楚地区分与数组相关的方括号 [ ] 的两种用法非常重要。它们执行两个不同的任务：一个是在声明数组时指定数组的大小；另一个是为具体数组元素指定索引。不要将方括号 [ ] 与数组的这两种可能用法混淆。

## C++ 语言教程

```
int billy[5];
billy[2] = 75;
// declaration of a new array
// access to an element of the array.
```

如果你仔细阅读，会发现类型说明符总是出现在变量或数组声明之前，而从不出现在访问之前。

数组的一些其他有效操作：

```
billy[0] = a;
billy[a] = 75;
b = billy [a+2];
billy[billy[a]] = billy[2] + 5;
```

```
// arrays example
```

```
#include <iostream>
using namespace std;
int billy [] = {16, 2, 77, 40, 12071};
int n, result=0;
int main ()
{
for ( n=0 ; n<5 ; n++ )
{
result += billy[n];
}
cout << result;
return 0;
}
```

### 多维数组

多维数组可以描述为“数组的数组”。例如，二维数组可以想象成一个由元素组成的二维表，所有元素都是同一种统一数据类型。

jimmy 表示一个由 3 行 5 列 int 类型元素组成的二维数组。在 C++ 中声明此数组的方式如下：

```
int jimmy [3][5];
```

例如，在表达式中引用垂直方向的第二个元素和水平方向的第四个元素的方式如下：

```
jimmy[1][3]
```

（请记住，数组索引始终从零开始）。

多维数组不仅限于两个索引（即两个维度）。它们可以包含所需的任意数量的索引。但要小心！数组所需的内存量随每个维度迅速增加。例如：

```
char century [100][365][24][60][60];
```

声明一个数组，为世纪中的每一秒分配一个 char 元素，总共超过 30 亿个字符。因此，此声明将消耗超过 3 GB 的内存！

多维数组只是程序员的一种抽象，因为我们可以通过在索引之间放置一个因子，使用简单数组获得相同的结果：

```
int jimmy [3][5];
int jimmy [15];
// is equivalent to
// (3 * 5 = 15)
```

唯一的区别是，使用多维数组时，编译器会为我们记住每个虚拟维度的深度。以下两段代码结果完全相同。一个使用二维数组，另一个使用简单数组：

```
#define WIDTH 5
#define HEIGHT 3
int jimmy [HEIGHT * WIDTH];
int n,m;
// pseudo-multidimensional array
int main ()
{
for (n=0;n<HEIGHT;n++)
for (m=0;m<WIDTH;m++)
{
jimmy[n*WIDTH+m]=(n+1)*(m+1);
}
return 0;
}
```

```
#define WIDTH 5
#define HEIGHT 3
int jimmy [HEIGHT][WIDTH];
int n,m;
int main ()
{
for (n=0;n<HEIGHT;n++)
for (m=0;m<WIDTH;m++)
{
jimmy[n][m]=(n+1)*(m+1);
}
return 0;
}
```

上述两段源代码都不会在屏幕上产生任何输出，但都以以下方式向名为 jimmy 的内存块赋值：

## C++ 语言教程

我们使用了“定义常量”（#define）来简化程序未来可能的修改。例如，如果我们决定将数组高度从 3 改为 4，只需更改以下行：

```
#define HEIGHT 3
```

改为：

```
#define HEIGHT 4
```

而无需对程序进行任何其他修改。

### 数组作为参数

在某个时刻，我们可能需要将数组作为参数传递给函数。在 C++ 中，不可能将完整的内存块按值作为参数传递给函数，但我们可以传递其地址。在实践中，这几乎具有相同的效果，并且是一种更快、更高效的操作。

为了接受数组作为参数，在声明函数时，我们只需在其参数中指定数组的元素类型、标识符和一对空方括号 []。例如，以下函数：

```
void procedure (int arg[])
```

接受名为 arg 的“int 数组”类型参数。要向此函数传递声明为：

```
int myarray [40];
```

的数组，只需编写如下调用：

```
procedure (myarray);
```

以下是完整示例：

```
// arrays as parameters
#include <iostream>
using namespace std;
void printarray (int arg[], int length)
{
for (int n=0; n<length; n++)
cout << arg[n] << " ";
cout << "\n";
}
int main ()
{
int firstarray[] = {5, 10, 15};
int secondarray[] = {2, 4, 6, 8, 10};
printarray (firstarray,3);
printarray (secondarray,5);
return 0;
}
```

5 10 15
2 4 6 8 10

如您所见，第一个参数（int arg[]）接受任何元素类型为 int 的数组，无论其长度如何。因此，我们添加了第二个参数，用于告诉函数每个数组的长度，该数组作为其第一个参数传递给它。

## C++ 语言教程

这允许打印数组的 for 循环知道在传递的数组中迭代的范围，而不会超出范围。

在函数声明中，也可以包含多维数组。三维数组参数的格式为：

```
base_type[][depth][depth]
```

例如，带有多维数组作为参数的函数可以是：

```
void procedure (int myarray[][3][4])
```

请注意，第一组方括号 [] 留空，而后面的方括号不留空。这是因为编译器必须能够在函数内确定每个附加维度的深度。

无论是简单数组还是多维数组，作为函数参数传递都是初学者程序员相当常见的错误来源。我建议阅读关于指针的章节，以更好地理解数组的工作原理。





## C++ 语言教程

### 字符序列

如你可能已知，C++ 标准库实现了一个功能强大的字符串类，它非常有助于处理和操作字符字符串。然而，因为字符串实际上是字符序列，我们也可以将其表示为普通的 char 元素数组。

例如，下面的数组：

```cpp
char jenny [20];
```

是一个可以存储最多 20 个 char 类型元素的数组。它可以表示为：

因此，在这个数组中，理论上我们可以存储最多 20 个字符长的字符序列。但我们也可以存储更短的序列。例如，jenny 在程序的某个时刻可以存储序列 “Hello” 或序列 “Merry Christmas”，因为两者都短于 20 个字符。

因此，由于字符数组可以存储比其总长度更短的序列，一个特殊字符被用来标记有效序列的结束：空字符，其字面常量可以写为 ‘\0’（反斜杠，零）。

我们的 20 个 char 类型元素的数组，名为 jenny，可以表示为存储字符序列 “Hello”

和 “Merry Christmas” 为：

注意，在有效内容之后，已包含一个空字符 (‘\0’) 以指示序列的结束。灰色面板表示值未确定的 char 元素。

### 以空字符结尾的字符序列的初始化

由于字符数组是普通数组，它们遵循所有相同的规则。例如，如果我们想用一些预定义的字符序列初始化一个字符数组，我们可以像任何其他数组一样做：

```cpp
char myword[] = { 'H', 'e', 'l', 'l', 'o', '\0' };
```

在这种情况下，我们声明了一个由 6 个 char 类型元素组成的数组，用组成单词 "Hello" 的字符加上末尾的空字符 '\0' 进行初始化。

但是 char 元素数组有一个额外的方法来初始化它们的值：使用字符串字面量。

在我们在前面章节的一些示例中使用的表达式中，表示整个字符串的常数已经出现过几次。这些是通过将要成为字符串字面量的文本放在双引号 ("") 中来指定的。例如：

> "结果是： "

是一个我们可能已经使用过的常量字符串字面量。

带双引号的字符串 ("") 是字面常量，其类型实际上是以空字符结尾的字符数组。因此，用双引号 ("") 括起来的字符串字面量总是在末尾自动追加一个空字符 ('\0')。

因此，我们可以用以下两种方法之一，用以空字符结尾的字符序列初始化名为 myword 的 char 元素数组：

```cpp
char myword[] = { 'H', 'e', 'l', 'l', 'o', '\0' };
```

```cpp
char myword[] = "Hello";
```

在这两种情况下，字符数组 myword 都被声明为 6 个 char 类型元素的大小：组成单词 “Hello” 的 5 个字符加上一个最终的空字符 ('\0')，它指定序列的结束，而在第二种情况下，当使用双引号 ("") 时，它会自动追加。

请注意，我们谈论的是在声明数组的同时初始化字符数组，而不是在数组已经声明后为其赋值。事实上，由于这种以空字符结尾的字符数组是普通数组，我们与任何其他数组一样有相同的限制，因此我们无法使用赋值操作复制数据块。

假设 mytext 是一个 char[] 变量，源代码中的类似表达式：

```cpp
mytext = "Hello";
```

```cpp
mytext[] = "Hello";
```

将无效，就像：

```cpp
mytext = { 'H', 'e', 'l', 'l', 'o', '\0' };
```

也无效一样。

一旦你对指针有更多了解，这个原因可能会变得更容易理解，因为那时将会澄清，数组实际上是一个指向内存块的常量指针。

### 使用以空字符结尾的字符序列

以空字符结尾的字符序列是 C++ 中处理字符串的自然方式，因此它们可以在许多过程中像字符串一样使用。事实上，常规字符串字面量具有这种类型 (char[])，并且在大多数情况下也可以使用。

例如，cin 和 cout 支持以空字符结尾的序列作为字符序列的有效容器，因此可以直接用于从 cin 提取字符串或将其插入到 cout。例如：

```cpp
// null-terminated sequences of characters
#include <iostream>
using namespace std;
int main ()
{
char question[] = "Please, enter your first name: ";
char greeting[] = "Hello, ";
char yourname [80];
cout << question;
cin >> yourname;
cout << greeting << yourname << "!";
return 0;
}
```

请输入你的名字：
John
你好，John！

如你所见，我们声明了三个 char 元素数组。前两个用字符串字面量常量初始化，而第三个未初始化。无论如何，我们都必须指定数组的大小：在前两个（question 和 greeting）中，大小由它们初始化的字面量常量的长度隐式定义。而对于 yourname，我们明确指定它的大小为 80 个字符。

最后，存储在 char 数组中的字符序列可以通过简单地使用赋值运算符轻松转换为 string 对象：

```cpp
string mystring;
char myntcs[]="some text";
mystring = myntcs;
```

62

© Ajay Kumar Tiwari 2015. 版权所有

## 指针

我们已经看到，变量被视为可以使用其标识符访问的内存单元。这样，我们就不必关心数据在内存中的物理位置，每当我们想引用变量时，只需使用其标识符即可。

你计算机的内存可以被想象为一系列内存单元，每个单元的大小都是计算机管理的最小大小（一个字节）。这些单字节内存单元以连续的方式编号，因此，在任何内存块中，每个单元的编号都等于前一个单元加一。

这样，每个单元都可以在内存中轻松定位，因为它有一个唯一的地址，并且所有内存单元都遵循连续的模式。例如，如果我们正在查找单元 1776，我们知道它将正好位于单元 1775 和 1777 之间，正好在 776 之后一千个单元，正好在单元 2776 之前一千个单元。

### 引用运算符 (&)

一旦我们声明一个变量，所需的内存量就会在内存的特定位置（其内存地址）为其分配。我们通常不会主动决定变量在我们想象内存的单元面板中的确切位置——幸运的是，这是操作系统在运行时自动执行的任务。然而，在某些情况下，我们可能有兴趣知道变量在运行时存储的地址，以便相对于它操作相对位置。

定位变量在内存中的地址就是我们称之为该变量引用的内容。对变量的引用可以通过在变量标识符前加上一个与号（&）来获得，这被称为引用运算符，可以字面翻译为“地址”。例如：

```cpp
ted = &andy;
```

这将把变量 andy 的地址赋给 ted，因为当在变量名 andy 前加上引用运算符 (&) 时，我们不再谈论变量本身的内容，而是谈论它的引用（即，它在内存中的地址）。

从现在起，我们将假设 andy 在运行时位于内存地址 1776。这个数字（1776）只是我们现在编造的一个任意假设，以帮助澄清本教程中的一些概念，但在现实中，我们无法在运行前知道变量地址在内存中的真实值。

请考虑以下代码片段：

```cpp
andy = 25;
fred = andy;
ted = &andy;
```

执行此操作后，每个变量中包含的值显示在下图中：

首先，我们将值 25 赋给 andy（一个我们假设其内存地址为 1776 的变量）。





## C++ 语言教程

The second statement copied to fred the content of variable andy (which is 25). This is a standard assignment operation, as we have done so many times before.

Finally, the third statement copies to ted not the value contained in andy but a reference to it (i.e., its address, which we have assumed to be 1776). The reason is that in this third assignment operation we have preceded the identifier andy with the reference operator (&), so we were no longer referring to the value of andy but to its reference (its address in memory).

The variable that stores the reference to another variable (like ted in the previous example) is what we call a pointer. Pointers are a very powerful feature of the C++ language that has many uses in advanced programming.

Farther ahead, we will see how this type of variable is used and declared.

### 解引用运算符 (*)

We have just seen that a variable which stores a reference to another variable is called a pointer. Pointers are said to “point to” the variable whose reference they store.

Using a pointer we can directly access the value stored in the variable which it points to. To do this, we simply have to precede the pointer’s identifier with an asterisk (*), which acts as dereference operator and that can be literally translated to “value pointed by”.

Therefore, following with the values of the previous example, if we write: beth = *ted;

(that we could read as: “beth equal to value pointed by ted”) beth would take the value 25, since ted is 1776, and the value pointed by 1776 is 25.

You must clearly differentiate that the expression ted refers to the value 1776, while *ted (with an asterisk * preceding the identifier) refers to the value stored at address 1776, which in this case is 25. Notice the difference of including or not including the dereference operator (I have included an explanatory commentary of how each of these two expressions could be read):

```
beth = ted;
beth = *ted;
// beth equal to ted ( 1776 )
// beth equal to value pointed by ted ( 25 )
```

Notice the difference between the reference and dereference operators:

& is the reference operator and can be read as “address of”

* is the dereference operator and can be read as “value pointed by”

## C++ 语言教程

Thus, they have complementary (or opposite) meanings. A variable referenced with & can be dereferenced with *.

Earlier we performed the following two assignment operations:

```
andy = 25;
ted = &andy;
```

Right after these two statements, all of the following expressions would give true as result:

```
andy == 25
&andy == 1776
ted == 1776
*ted == 25
```

The first expression is quite clear considering that the assignment operation performed on andy was andy=25. The second one uses the reference operator (&), which returns the address of variable andy, which we assumed it to have a value of 1776. The third one is somewhat obvious since the second expression was true and the assignment operation performed on ted was ted=&andy. The fourth expression uses the dereference operator (*) that, as we have just seen, can be read as “value pointed by”, and the value pointed by ted is indeed 25.

So, after all that, you may also infer that for as long as the address pointed by ted remains unchanged the following expression will also be true:

```
*ted == andy
```

### 声明指针类型的变量

Due to the ability of a pointer to directly refer to the value that it points to, it becomes necessary to specify in its declaration which data type a pointer is going to point to. It is not the same thing to point to a char as to point to an int or a float.

The declaration of pointers follows this format:

type * name;

where type is the data type of the value that the pointer is intended to point to. This type is not the type of the pointer itself, but the type of the data the pointer points to. For example:

```
int * number;
char * character;
float * greatnumber;
```

These are three declarations of pointers. Each one is intended to point to a different data type, but in fact all of them are pointers and all of them will occupy the same amount of space in memory (the size in memory of a pointer depends on the platform where the code is going to run). Nevertheless, they do not occupy the same amount of space nor are of the same type: the first one points to an int, the second one to a char and the last one to a float. Therefore, although these three example variables are all of them pointers which occupy the same size in memory, they are said to have different types: int*, char* and float* respectively, depending on the type they point to.

I want to emphasize that the asterisk sign (*) that we use when declaring a pointer only means that it is a pointer (it is part of its type compound specifier), and should not be confused with the dereference operator that we have seen a bit earlier, but which is also written with an asterisk (*). They are simply two different things represented with the same sign.

## C++ 语言教程

Now have a look at this code:

```
// my first pointer
#include <iostream>
using namespace std;
int main ()
{
  int firstvalue, secondvalue;
  int * mypointer;
  mypointer = &firstvalue;
  *mypointer = 10;
  mypointer = &secondvalue;
  *mypointer = 20;
  cout << "firstvalue is " << firstvalue << endl;
  cout << "secondvalue is " << secondvalue << endl;
  return 0;
}
```

Notice that even though we have never directly set a value to either firstvalue or secondvalue, both end up with a value set indirectly through the use of mypointer. This is the procedure:

First, we have assigned as value of mypointer a reference to firstvalue using the reference operator (&). And then we have assigned the value 10 to the memory location pointed by mypointer, that because at this moment is pointing to the memory location of firstvalue, this in fact modifies the value of firstvalue.

In order to demonstrate that a pointer may take several different values during the same program I have repeated the process with secondvalue and that same pointer, mypointer.

Here is an example a little bit more elaborated:

```
// more pointers
#include <iostream>
using namespace std;
int main ()
{
  int firstvalue = 5, secondvalue = 15;
  int * p1, * p2;
  p1 = &firstvalue;
  p2 = &secondvalue;
  *p1 = 10;
  *p2 = *p1;
  p1 = p2;
  *p1 = 20;
  // p1 = address of firstvalue
  // p2 = address of secondvalue
  // value pointed by p1 = 10
  // value pointed by p2 = value pointed by
  firstvalue is 10
  secondvalue is 20
  firstvalue is 10
  secondvalue is 20
  // p1 = p2 (value of pointer is copied)
  // value pointed by p1 = 20
  cout << "firstvalue is " << firstvalue << endl;
  cout << "secondvalue is " << secondvalue << endl;
  return 0;
}
```

I have included as a comment on each line how the code can be read: ampersand (&) as “address of” and asterisk (*) as “value pointed by”.

Notice that there are expressions with pointers p1 and p2, both with and without dereference operator (*). The meaning of an expression using the dereference operator (*) is very different from one that does not: When this operator precedes the pointer name, the expression refers to the value being pointed, while when a pointer name appears without this operator, it refers to the value of the pointer itself (i.e. the address of what the pointer is pointing to).

## C++ 语言教程

Another thing that may call your attention is the line:

```
int * p1, * p2;
```

This declares the two pointers used in the previous example. But notice that there is an asterisk (*) for each pointer, in order for both to have type int* (pointer to int).

Otherwise, the type for the second variable declared in that line would have been int (and not int*) because of precedence relationships. If we had written:

```
int * p1, p2;
```

p1 would indeed have int* type, but p2 would have type int (spaces do not matter at all for this purpose). This is due to operator precedence rules. But anyway, simply remembering that you have to put one asterisk per pointer is enough for most pointer users.

### 指针和数组

The concept of array is very much bound to the one of pointer. In fact, the identifier of an array is equivalent to the address of its first element, as a pointer is equivalent to the address of the first element that it points to, so in fact they are the same concept. For example, supposing these two declarations:

```
int numbers [20];
int * p;
```

The following assignment operation would be valid:

```
p = numbers;
```

After that, p and numbers would be equivalent and would have the same properties. The only difference is that we could change the value of pointer p by another one, whereas numbers will


始终指向其定义时的 20 个 int 类型元素中的第一个。因此，与普通指针 p 不同，numbers 是一个数组，数组可以被视为常量指针。因此，以下赋值是无效的：

```
numbers = p;
```

因为 numbers 是数组，所以它作为常量指针运行，我们不能给常量赋值。

由于变量的特性，以下示例中包含指针的所有表达式都是完全有效的：

## C++ 语言教程

```
// more pointers
#include <iostream>
using namespace std;
int main ()
{
  int numbers[5];
  int * p;
  p = numbers; *p = 10;
  p++; *p = 20;
  p = &numbers[2]; *p = 30;
  p = numbers + 3; *p = 40;
  p = numbers; *(p+4) = 50;
  for (int n=0; n<5; n++)
    cout << numbers[n] << ", ";
  return 0;
}
```

10, 20, 30, 40, 50,

在关于数组的章节中，我们多次使用方括号 ([]) 来指定要引用的数组元素的索引。嗯，这些方括号运算符 [] 也是一种称为偏移运算符的解引用运算符。它们就像 * 一样解引用其后的变量，但还会将方括号中的数字加到被解引用的地址上。例如：

```
a[5] = 0;
*(a+5) = 0;
// a [offset of 5] = 0
// pointed by (a+5) = 0
```

这两个表达式是等价的，无论 a 是指针还是数组，它们都是有效的。

### 指针初始化

在声明指针时，我们可能希望明确指定希望它们指向哪个变量：

```
int number;
int *tommy = &number;
```

此代码的行为等效于：

```
int number;
int *tommy;
tommy = &number;
```

进行指针初始化时，我们始终是将引用值赋给指针所指向的位置（tommy），而不是被指向的值（*tommy）。必须考虑到，在声明指针时，星号（*）仅表示它是一个指针，而不是解引用运算符（尽管两者使用相同的符号：*）。请记住，这是一个符号的两种不同功能。因此，我们必须小心不要将前面的代码与以下代码混淆：

```
int number;
int *tommy;
*tommy = &number;
```

这是不正确的，而且无论如何，如果你仔细想想，在这种情况下这也没有多大意义。

与数组的情况一样，编译器允许一种特殊情况：在声明指针的同时，用常量初始化指针所指向的内容：

```
char * terry = "hello";
```

在这种情况下，会保留内存空间来容纳“hello”，然后将指向该内存块第一个字符的指针赋给 terry。如果我们假设“hello”存储在地址 1702 开始的内存位置中，可以将前面的声明表示为：

重要的是要指出，terry 包含的值是 1702，而不是 ‘h’ 或 “hello”，尽管 1702 确实是这两者的地址。

指针 terry 指向一个字符序列，可以像数组一样读取（请记住，数组就像常量指针）。例如，我们可以使用以下任一表达式访问数组的第五个元素：

```
*(terry+4)
terry[4]
```

这两个表达式的值都是 ‘o’（数组的第五个元素）。

### 指针算术

对指针进行算术运算与对常规整数数据类型进行算术运算略有不同。首先，只允许对它们进行加法和减法运算，其他运算在指针世界中没有意义。但是，加法和减法与指针的行为会根据它们所指向的数据类型的大小而有所不同。

当我们看到不同的基本数据类型时，我们看到有些在内存中占用的空间比其他类型多或少。例如，假设在针对特定机器的某个编译器中，char 占用 1 字节，short 占用 2 字节，long 占用 4 字节。

假设我们在这个编译器中定义了三个指针：

```
char *mychar;
short *myshort;
long *mylong;
```

并且我们知道它们分别指向内存位置 1000、2000 和 3000。

所以如果我们写：

```
mychar++;
myshort++;
mylong++;
```

mychar 如你所料，将包含值 1001。但不太明显的是，myshort 将包含值 2002，mylong 将包含 3004，尽管它们各自只增加了一次。原因是，当给指针加 1 时，我们使其指向与其定义时相同类型的下一个元素，因此所指向类型的字节大小会被加到指针上。

这既适用于给指针加上任何数字，也适用于减去任何数字。如果我们写以下内容，情况完全一样：

```
mychar = mychar + 1;
myshort = myshort + 1;
mylong = mylong + 1;
```

自增（++）和自减（--）运算符的优先级都高于解引用运算符（*），但当用作后缀时，两者都有特殊行为（表达式使用增加前的值进行求值）。因此，以下表达式可能会引起混淆：

*p++

因为 ++ 的优先级高于 *，所以该表达式等价于 *(p++)。因此，它的作用是增加 p 的值（使其现在指向下一个元素），但因为 ++ 用作后缀，整个表达式的求值结果是原始引用所指向的值（即指针增加前所指向的地址）。

请注意与以下内容的区别：

(*p)++

在这里，表达式将被求值为 p 所指向的值加一。p 的值（指针本身）不会被修改（被修改的是该指针所指向的内容）。

如果我们写：

*p++ = *q++;

因为 ++ 的优先级高于 *，所以 p 和 q 都会增加，但因为两个自增运算符（++）都用作后缀而非前缀，所以赋给 *p 的值是 p 和 q 增加之前的 *q。然后两者都会增加。这大致等价于：

```
*p = *q;
++p;
++q;
```

和往常一样，我建议你使用括号 () 以避免意外结果，并提高代码的可读性。

### 指向指针的指针

C++ 允许使用指向指针的指针，而这些指针又指向数据（甚至其他指针）。为此，我们只需在声明中为每个引用级别添加一个星号（*）：

```
char a;
char * b;
char ** c;
a = 'z';
b = &a;
c = &b;
```

假设每个变量的内存位置随机选择为 7230、8092 和 10502，可以表示为：

每个单元格内部写有每个变量的值；单元格下方是它们各自的内存地址。

本示例中的新内容是变量 c，它可以用于三种不同的间接层级，每个层级对应不同的值：

```
c has type char** and a value
of 8092
*c has type char* and a value
of 7230
**c has type char and a value
of 'z'
```

### void 指针

void 类型的指针是一种特殊的指针类型。在 C++ 中，void 表示没有类型，因此 void 指针是指向没有类型的值（因此也具有未确定的长度和未确定的解引用属性）的指针。

这使得 void 指针可以指向任何数据类型，从整数值或浮点数到字符串。但作为交换，它们有一个重大限制：它们指向的数据不能直接解引用（这是合乎逻辑的，因为我们没有类型可供解引用），因此我们总是需要在解引用之前，将 void 指针中的地址强制转换为指向具体数据类型的其他指针类型。

它的一个用途可能是将泛型参数传递给函数：


## C++ 语言教程

```
// increaser
#include <iostream>
using namespace std;
void increase (void* data, int psize)
{
  if ( psize == sizeof(char) )
  { char* pchar; pchar=(char*)data; ++(*pchar); }
  else if (psize == sizeof(int) )
  { int* pint; pint=(int*)data; ++(*pint); }
}
int main ()
{
  char a = 'x';
  int b = 1602;
  increase (&a,sizeof(a));
  increase (&b,sizeof(b));
  cout << a << ", " << b << endl;
  return 0;
}
```

y, 1603

sizeof 是 C++ 语言中集成的一个运算符，用于返回其参数的字节大小。对于非动态数据类型，此值是一个常量。因此，例如，sizeof(char) 是 1，因为 char 类型长度为一个字节。

### 空指针

空指针是任意指针类型的普通指针，它具有一个特殊值，表示该指针未指向任何有效引用或内存地址。该值是将整数值零强制转换为任意指针类型的结果。

```
int * p;
p = 0;// p has a null pointer value
```

不要将空指针与 void 指针混淆。空指针是任何指针可以采用的一个值，用于表示它指向“无处”，而 void 指针是一种特殊的指针类型，可以指向没有特定类型的某个位置。前者指的是指针本身存储的值，后者指的是它所指向的数据类型。

### 函数指针

C++ 允许对函数指针进行操作。这种用法的典型场景是将函数作为参数传递给另一个函数，因为函数不能以解引用的方式传递。要声明一个函数指针，我们需要像声明函数原型一样来声明它，只不过函数名需要用括号 () 括起来，并在名前插入一个星号 (*)：

## C++ 语言教程

```cpp
// pointer to functions
#include <iostream>
using namespace std;
int addition (int a, int b)
{ return (a+b); }
int subtraction (int a, int b)
{ return (a-b); }
int operation (int x, int y, int (*functocall)(int,int))
{
  int g;
  g = (*functocall)(x,y);
  return (g);
}
int main ()
{
  int m,n;
  int (*minus)(int,int) = subtraction;
  m = operation (7, 5, addition);
  n = operation (20, m, minus);
  cout <<n;
  return 0;
}
```

在示例中，minus 是一个指向具有两个 int 类型参数的函数的指针。它被立即赋值为指向函数 subtraction，全部在一行中完成：

```
int (* minus)(int,int) = subtraction;
```

73

© Ajay Kumar Tiwari 2015. 版权所有

## C++ 语言教程

## 动态内存

到目前为止，在我们的所有程序中，我们只能使用为变量声明的那么多内存，所有变量的大小都必须在程序执行前的源代码中确定。但是，如果我们需要一个只能在运行时确定的可变内存量怎么办？例如，当我们需要一些用户输入来确定所需的内存空间大小时。

答案是动态内存，C++ 为此集成了 new 和 delete 运算符。

### new 和 new[] 运算符

要请求动态内存，我们使用 new 运算符。new 后面跟一个数据类型说明符，以及（如果需要一组多个元素）方括号 [] 中的元素数量。它返回指向新分配内存块开头的指针。其形式为：

```
pointer = new type
pointer = new type [number_of_elements]
```

第一个表达式用于分配内存以容纳一个类型为 type 的单个元素。第二个表达式用于分配一个类型为 type 的元素块（数组），其中 number_of_elements 是一个表示元素数量的整数值。例如：

```
int * bobby;
bobby = new int [5];
```

在这种情况下，系统会动态分配五个 int 类型元素的空间，并返回指向序列中第一个元素的指针，该指针被赋值给 bobby。因此，现在，bobby 指向一个有效的内存块，其中有五个 int 类型元素的空间。

bobby 指向的第一个元素可以通过表达式 bobby[0] 或表达式 *bobby 来访问。

两者是等价的，如指针章节中所述。第二个元素可以通过 bobby[1] 或 *(bobby+1) 来访问，以此类推……

你可能会好奇，声明一个普通数组和向指针分配动态内存（如我们刚才所做）之间有什么区别。最重要的区别是，数组的大小必须是一个常量值，这限制了它的大小只能是我们在程序设计时（执行前）决定的，而动态内存分配允许我们在程序执行期间（运行时）使用任何变量或常量值作为大小来分配内存。

我们的程序请求的动态内存由系统从内存堆中分配。然而，计算机内存是有限的资源，可能会耗尽。因此，拥有某种机制来检查我们的内存分配请求是否成功非常重要。

C++ 提供了两种标准方法来检查分配是否成功：一种是通过处理异常。使用此方法时，当分配失败时会抛出类型为 bad_alloc 的异常。异常是 C++ 的一个强大特性，将在本教程后面部分详细说明。但目前你应该知道，如果抛出此异常且没有特定的处理程序来处理它，程序执行将终止。

## C++ 语言教程

这种异常方法是 new 使用的默认方法，也是在如下声明中使用的方法：

```
bobby = new int [5];
```

```
// if it fails an exception is thrown
```

另一种方法称为 nothrow，当使用它时，如果内存分配失败，new 返回的指针将是一个空指针，而不是抛出 bad_alloc 异常或终止程序，程序将继续执行。

可以通过使用一个名为 nothrow 的特殊对象（在头文件 <new> 中声明）作为 new 的参数来指定此方法：

```
bobby = new (nothrow) int [5];
```

在这种情况下，如果此内存块的分配失败，可以通过检查 bobby 是否采用了空指针值来检测失败：

```
int * bobby;
bobby = new (nothrow) int [5];
if (bobby == 0) {
// error assigning memory. Take measures.
};
```

这种 nothrow 方法比异常方法需要更多的工作，因为每次内存分配后都必须检查返回值，但由于其简单性，我将在我们的示例中使用它。无论如何，对于较大的项目，这种方法可能会变得繁琐，通常更倾向于使用异常方法。异常方法将在本教程后面部分详细说明。

### delete 和 delete[] 运算符

由于动态内存的需求通常仅限于程序中的特定时刻，一旦不再需要，就应该释放它，以便内存再次可用于其他动态内存请求。这就是 delete 运算符的目的，其格式为：

delete pointer;

delete [] pointer;

第一个表达式用于释放为单个元素分配的内存，第二个表达式用于释放为元素数组分配的内存。

传递给 delete 的参数必须是之前用 new 分配的内存块的指针，或者是一个空指针（在空指针的情况下，delete 不产生任何效果）。

## C++ 语言教程

```
// rememb-o-matic
#include <iostream>
#include <new>
using namespace std;
int main ()
{
int i,n;
int * p;
cout << "How many numbers would you like to type? ";
cin >> i;
p= new (nothrow) int[i];
if (p== 0)
cout << "Error: memory could not be allocated";
else
{
for (n=0; n<i; n++)
{
cout << "Enter number: ";
cin >> p[n];
}
cout << "You have entered: ";
for (n=0; n<i; n++)
cout << p[n] << ", ";
delete[] p;
}
return 0;
}





你想输入多少个数字？5 输入数字：75 输入数字：436 输入数字：1067 输入数字：8 输入数字：32 你已输入：75, 436, 1067, 8, 32,

注意，new 语句中方括号内的值是用户输入的变量值（i），而非常量值：

```
p = new (nothrow) int[i];
```

但是用户可能为 i 输入了一个非常大的值，导致我们的系统无法处理。例如，当我尝试将“10亿”作为“你想输入多少个数字？”问题的值时，我的系统无法为程序分配那么多内存，于是收到了我们为此情况准备的文本消息（错误：无法分配内存）。

请记住，如果我们在 new 表达式中尝试分配内存而不指定 nothrow 参数，则会抛出一个异常，如果未处理该异常，将终止程序。

始终检查动态内存块是否成功分配是一种良好的做法。因此，如果你使用 nothrow 方法，应始终检查返回的指针的值。否则，请使用异常方法，即使你不处理该异常。这样，程序将在该点终止，而不会导致继续执行假设某块内存已被分配（但实际上并未分配）的代码所产生的意外结果。

### ANSI-C 中的动态内存

运算符 new 和 delete 是 C++ 独有的。它们在 C 语言中不可用。但是，使用纯 C 语言及其库，也可以通过 malloc、calloc、realloc 和 free 函数使用动态内存，这些函数也可在 C++ 中使用（通过包含 <cstdlib> 头文件，有关更多信息请参见 cstdlib）。

这些函数分配的内存块不一定与 new 返回的内存块兼容，因此每个内存块都应使用其自己的函数或运算符集进行操作。

## C++ 语言教程

## 数据结构

我们已经学习过如何在 C++ 中使用一组顺序数据。但这在某种程度上是受限的，因为在许多情况下，我们想要存储的并非仅仅是所有元素数据类型相同的简单序列，而是具有不同数据类型的不同元素集合。

### 数据结构

数据结构是一组在同一个名称下分组在一起的数据元素。这些数据元素（称为成员）可以具有不同的类型和不同的长度。在 C++ 中，数据结构使用以下语法声明：

```
struct structure_name {
member_type1
member_name1;
member_type2
member_name2;
member_type3
member_name3;
.
.
} object_names;
```

其中，structure_name 是结构类型的名称，object_name 可以是具有该结构类型的对象的一组有效标识符。在花括号 { } 中，有一个数据成员列表，每个成员都指定了一个类型和一个有效标识符作为其名称。

首先需要知道的是，数据结构会创建一个新类型：一旦声明了数据结构，就创建了一个以 structure_name 指定的标识符的新类型，可以在程序的其余部分像使用任何其他类型一样使用它。例如：

```
struct product {
int weight;
float price;
};
product apple;
product banana,
melon;
```

我们首先声明了一个名为 product 的结构类型，包含两个成员：weight 和 price，它们分别属于不同的基本类型。然后，我们使用该结构类型的名称（product）声明了三个该类型的对象：apple、banana 和 melon，就像使用任何基本数据类型一样。

声明后，product 就变成了一个像 int、char 或 short 这样的基本类型一样的新有效类型名称，从那时起，我们就可以声明这种复合新类型的对象（变量），就像我们对 apple、banana 和 melon 所做的那样。

在 struct 声明的末尾、结束分号之前，我们可以使用可选字段 object_name 直接声明结构类型的对象。例如，我们也可以在定义数据结构类型的同时声明结构对象 apple、banana 和 melon，如下所示：

```
struct product {
int weight;
float price;
} apple, banana,
melon;
```

清楚地区分结构类型名称和具有该结构类型的对象（变量）非常重要。我们可以从单个结构类型（product）实例化许多对象（即变量，如 apple、banana 和 melon）。

© Ajay Kumar Tiwari 2015. 保留所有权利

## C++ 语言教程

一旦我们声明了确定结构类型的三个对象（apple、banana 和 melon），就可以直接操作它们的成员。为此，我们在对象名称和成员名称之间插入一个点（.）。例如，我们可以像操作各自类型的标准变量一样操作这些元素中的任何一个：

- apple.weight
- apple.price
- banana.weight
- banana.price
- melon.weight
- melon.price

这些元素中的每一个都具有其所引用成员对应的数据类型：apple.weight、banana.weight 和 melon.weight 为 int 类型，而 apple.price、banana.price 和 melon.price 为 float 类型。

让我们看一个实际示例，了解结构类型如何像基本类型一样使用：

```
// example about structures
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
struct movies_t {
  string title;
  int year;
} mine, yours;
```

```
void printmovie (movies_t movie);
int main ()
{
 string mystr;
 mine.title = "2001 A Space Odyssey";
 mine.year = 1968;
 cout << "Enter title: ";
 getline (cin, yours.title);
 cout << "Enter year: ";
 getline (cin, mystr);
 stringstream(mystr) >> yours.year;
 cout << "My favorite movie is:\n ";
 printmovie (mine);
 cout << "And yours is:\n ";
 printmovie (yours);
 return 0;
}
```

```
void printmovie (movies_t movie)
{
 cout << movie.title;
 cout << " (" << movie.year << ")\n";
}
```

该示例展示了如何将对象的成员作为普通变量使用。例如，成员 yours.year 是一个有效的 int 类型变量，而 mine.title 是一个有效的 string 类型变量。

对象 mine 和 yours 也可以作为 movies_t 类型的有效变量处理，例如，我们将它们传递给函数 printmovie，就像处理普通变量一样。因此，数据结构最重要的优势之一是，我们可以单独引用其成员，也可以仅用一个标识符将整个结构作为一个块来引用。

请输入标题：Alien

请输入年份：1979

我最喜欢的电影是：

2001 A Space Odyssey (1968)

你的是：

Alien (1979)

## C++ 语言教程

数据结构是一种可用于表示数据库的功能，特别是如果我们考虑构建它们的数组的可能性：

```
// array of structures
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
#define N_MOVIES 3
struct movies_t {
  string title;
  int year;
} films[N_MOVIES];
void printmovie (movies_t movie);
int main () {
  string mystr;
  int n;
  for (n=0; n<N_MOVIES; n++) {
    cout << "Enter title: ";
    getline (cin, films[n].title);
    cout << "Enter year: ";
    getline (cin, mystr);
    stringstream(mystr) >> films[n].year;
  }
}

cout << "\nYou have entered these movies:\n";
for (n=0; n<N_MOVIES; n++)
  printmovie (films[n]);
return 0;
}
void printmovie (movies_t movie)
{
  cout << movie.title;
  cout << " (" << movie.year << ")\n";
}
```

你已输入这些电影：
Blade Runner (1982)
Matrix (1999)
Taxi Driver (1976)
Enter
Enter
Enter
Enter
Enter
Enter
标题：Blade Runner
年份：1982
标题：Matrix
年份：1999
标题：Taxi Driver
年份：1976

### 结构指针

像任何其他类型一样，结构可以由其自身类型的指针指向：

```
struct movies_t {
string title;
int year;
};
movies_t amovie;
movies_t *pmovie;
```

在这里，amovie 是结构类型 movies_t 的一个对象，而 pmovie 是一个指向结构类型 movies_t 对象的指针。因此，以下代码也是有效的：

```
pmovie = &amovie;
```

指针 pmovie 的值将被赋为对对象 amovie 的引用（其内存地址）。





## C++ 语言教程

我们将通过另一个包含指针的示例，来介绍一个新运算符：箭头运算符 (->)：

```cpp
// pointers to structures
#include <iostream>
#include <string>
#include <sstream>
using namespace std;
struct movies_t {
  string title;
  int year;
};
int main ()
{
  string mystr;
  movies_t amovie;
  movies_t *pmovie;
  pmovie = &amovie;
  cout << "Enter title: ";
  getline (cin, pmovie->title);
  cout << "Enter year: ";
  getline (cin, mystr);
  (stringstream) mystr >> pmovie->year;
  cout << "\nYou have entered:\n";
  cout << pmovie->title;
  cout << " (" << pmovie->year << ")\n";
  return 0;
}
```

前面的代码包含一个重要的引入：箭头运算符 (->)。这是一个解引用运算符，专用于指向带有成员的对象的指针。该运算符用于访问我们持有引用的对象的成员。在示例中我们使用了：
pmovie->title
这在所有实际用途中都等价于：
(*pmovie).title
这两个表达式 pmovie->title 和 (*pmovie).title 都是有效的，并且都意味着我们正在求值由名为 pmovie 的指针所指向的数据结构的成员 title。必须明确将其与以下内容区分开：
*pmovie.title
这等价于：
*(pmovie.title)
这将访问结构体对象 pmovie 中名为 title 的假设指针成员所指向的值（在这种情况下，它不会是指针）。下面的面板总结了指针和结构体成员的可能组合：

Enter title: Invasion of the body snatchers
Enter year: 1978
You have entered:
Invasion of the body snatchers
(1978)

## C++ 语言教程

| 表达式 | 求值内容 | 等价 |
|---|---|---|
| a.b | 对象 a 的成员 b | |
| a->b | 指针 a 所指向对象的成员 b | (*a).b |
| *a.b | 对象 a 的成员 b 所指向的值 | (a.b) |

### 嵌套结构体

结构体也可以嵌套，使得结构体的一个有效元素本身也可以是另一个结构体。

```cpp
struct movies_t {
  string title;
  int year;
};

struct friends_t {
  string name;
  string email;
  movies_t favorite_movie;
} charlie, maria;
friends_t * friends = &charlie;
```

在前面的声明之后，我们可以使用以下任何表达式：

- charlie.name
- maria.favorite_movie.title
- charlie.favorite_movie.year
- friends->favorite_movie.year

（顺便说一句，最后两个表达式引用的是同一个成员）。

© Ajay Kumar Tiwari 2015. 版权所有

## C++ 语言教程

### 其他数据类型

### 定义的数据类型

### (typedef)

C++ 允许基于其他现有数据类型定义我们自己的类型。我们可以使用关键字 typedef 来实现，其格式为：

```cpp
typedef existing_type new_type_name ;
```

其中 existing_type 是 C++ 基本类型或复合类型，new_type_name 是我们要定义的新类型的名称。例如：

```cpp
typedef char C;
typedef unsigned int WORD;
typedef char * pChar;
typedef char field [50];
```

在此，我们定义了四种数据类型：C、WORD、pChar 和 field，分别对应 char、unsigned int、char* 和 char[50]，之后可以像任何其他有效类型一样在声明中完美使用：

```cpp
C mychar, anotherchar, *ptc1;
WORD myword;
pChar ptc2;
field name;
```

typedef 不会创建不同的类型。它只为现有类型创建别名。这意味着 myword 的类型可以被视为 WORD 或 unsigned int，因为两者实际上是同一种类型。

typedef 可用于为程序中频繁使用的类型定义别名。当我们可能需要在程序的后续版本中更改类型，或者想要使用的类型名称过长或令人困惑时，定义类型也很有用。

### 联合体

联合体允许同一块内存被访问为不同的数据类型，因为它们实际上都是内存中的同一位置。其声明和用法与结构体相似，但功能完全不同：

```cpp
union union_name {
  member_type1 member_name1;
  member_type2 member_name2;
  member_type3 member_name3;
  ...
} object_names;
```

联合体声明中的所有元素在内存中占据相同的物理空间。其大小为声明中最大元素的大小。例如：

```cpp
union mytypes_t {
  char c;
  int i;
  float f;
} mytypes;
```

定义了三个元素：mytypes.c、mytypes.i、mytypes.f，每个元素具有不同的数据类型。由于它们都引用内存中的同一位置，修改其中一个元素将影响所有元素的值。我们不能独立地在其中存储不同的值。

联合体的一种用途是将基本类型与较小元素的数组或结构体联合起来。

例如：

```cpp
union mix_t {
  long l;
  struct {
    short hi;
    short lo;
  } s;
  char c[4];
} mix;
```

定义了三个名称，允许我们访问同一组 4 个字节：mix.l、mix.s 和 mix.c，我们可以根据想要访问这些字节的方式来使用它们，分别视为单个 long 类型数据、两个 short 元素或 char 元素数组。我在联合体中混合了类型、数组和结构体，以便您可以看到访问数据的不同方式。对于小端系统（大多数 PC 平台），此联合体可以表示为：联合体成员在内存中的精确对齐和顺序取决于平台。因此，请注意使用此类方式时可能存在的可移植性问题。

### 匿名联合体

在 C++ 中，我们可以选择声明匿名联合体。如果声明一个没有名称的联合体，该联合体将是匿名的，我们可以直接通过其成员名称访问其成员。例如，请看这两个结构体声明之间的区别：

带有常规联合体的结构体：

```cpp
struct {
  char title[50];
  char author[50];
  union {
    float dollars;
    int yens;
  } price;
} book;
```

带有匿名联合体的结构体：

```cpp
struct {
  char title[50];
  char author[50];
  union {
    float dollars;
    int yens;
  };
} book;
```

这两段代码的唯一区别在于，在第一个中我们给联合体命名（price），而在第二个中没有。当访问此类型对象的成员 dollars 和 yens 时，区别就显现出来了。对于第一种类型的对象，将是：

```cpp
book.price.dollars
book.price.yens
```

而对于第二种类型的对象，将是：

```cpp
book.dollars
book.yens
```

我再次提醒您，因为它是联合体而不是结构体，成员 dollars 和 yens 在内存中占据相同的物理空间，因此不能同时用于存储两个不同的值。您可以将价格设置为美元或日元，但不能同时设置两者。

### 枚举 (enum)

枚举创建新数据类型来容纳不同的内容，不限于基本数据类型可能取的值。其形式如下：

```cpp
enum enumeration_name {
  value1,
  value2,
  value3,
  ...
} object_names;
```

例如，我们可以创建一个名为 color 的新变量类型来存储颜色，声明如下：

```cpp
enum colors_t {black, blue, green, cyan, red, purple, yellow, white};
```

请注意，声明中不包含任何基本数据类型。可以说，我们从零开始创建了一个全新的数据类型，而不基于任何其他现有类型。这种新类型 color_t 的变量可能取的值是花括号内包含的新常量值。例如，一旦声明了 colors_t 枚举，以下表达式将是有效的：

```cpp
colors_t mycolor;
mycolor = blue;
if (mycolor == green) mycolor = red;
```

枚举与数值变量类型兼容，因此其常量在内部始终被赋予整数数值。如果未指定，第一个可能值的等效整数值为 0，随后的值遵循 +1 递增。因此，在我们上面定义的数据类型 colors_t 中，black 等效于 0，blue 等效于 1，green 等效于 2，以此类推。




版权所有

## C++ 语言教程

## 面向对象编程 类（I）

类是数据结构的一个扩展概念：它不仅可以保存数据，还可以同时保存数据和函数。

对象是类的一个实例。就变量而言，类相当于类型，对象相当于变量。

类通常使用关键字 class 进行声明，格式如下：

```
class class_name {
access_specifier_1:
member1;
access_specifier_2:
member2;
...
} object_names;
```

其中 class_name 是类的有效标识符，object_names 是该类对象名称的可选列表。

声明体可以包含成员，这些成员可以是数据或函数声明，也可以是可选的访问说明符。

这与数据结构的声明非常相似，只不过现在我们可以同时包含函数和成员，还可以包含这种称为访问说明符的新内容。访问说明符是以下三个关键字之一：private、public 或 protected。这些说明符修改其后成员所获得的访问权限：

类的 private 成员只能从同一类的其他成员或其友元访问。

protected 成员可以从其同一类的成员及其友元访问，也可以从其派生类的成员访问。

最后，public 成员可以从对象可见的任何位置访问。

默认情况下，使用 class 关键字声明的类的所有成员均具有私有访问权限。

因此，在另一个类说明符之前声明的任何成员都会自动具有私有访问权限。例如：

```
class CRectangle {
int x, y;
public:
void set_values (int,int);
int area (void);
} rect;
```

这声明了一个名为 CRectangle 的类（即类型）和一个名为 rect 的该类对象（即变量）。该类包含四个成员：两个 int 类型的数据成员（成员 x 和成员 y）具有私有访问权限（因为 private 是默认访问级别）以及两个具有公共访问权限的成员函数：set_values() 和 area()，目前我们只包含了它们的声明，而没有包含定义。

请注意类名和对象名的区别：在前面的示例中，CRectangle 是类名（即类型），而 rect 是 CRectangle 类型的一个对象。这与以下声明中 int 和 a 的关系相同：

int a;
其中 int 是类型名（类），a 是变量名（对象）。

在前面声明 CRectangle 和 rect 之后，我们可以在程序体中通过对象名后跟一个点（.）再跟成员名，来引用对象 rect 的任何公共成员，就像引用普通函数或普通变量一样。这与我们之前使用普通数据结构的方式非常相似。例如：

```
rect.set_values (3,4);
myarea = rect.area();
```

rect 中我们无法从类外部的程序体访问的唯一成员是 x 和 y，因为它们具有私有访问权限，只能从同一类的其他成员中引用。

以下是类 CRectangle 的完整示例：

```
// classes example
#include <iostream>
using namespace std;
class CRectangle {
int x, y;
public:
void set_values (int,int);
int area () {return (x*y);}
};
void CRectangle::set_values (int a, int b) {
x = a;
y = b;
}

int main () {
CRectangle rect;
rect.set_values (3,4);
cout << "area: " << rect.area();
return 0;
}
```

这段代码中最重要的新内容是 set_values() 定义中包含的作用域运算符（::，两个冒号）。它用于从类定义外部定义类的成员。

你可能注意到，成员函数 area() 的定义已直接包含在 CRectangle 类的定义中，因为它非常简单，而 set_values() 仅在类中声明了其原型，但定义在类外部。在这个外部声明中，我们必须使用作用域运算符（::）来指定我们正在定义的是类 CRectangle 的成员函数，而不是普通的全局函数。

作用域运算符（::）指定被声明成员所属的类，赋予与该函数定义直接包含在类定义中完全相同的作用域属性。例如，在前面代码的函数 set_values() 中，我们能够使用变量 x 和 y，它们是类 CRectangle 的私有成员，这意味着它们只能从其类的其他成员访问。

在类内部完全定义类成员函数与仅包含原型然后再定义之间的唯一区别是：在第一种情况下，编译器会自动将函数视为内联成员函数，而在第二种情况下，它将是一个普通（非内联）类成员函数，但实际上这在行为上没有任何区别。

成员 x 和 y 具有私有访问权限（请记住，如果没有特别说明，使用关键字 class 定义的类的所有成员都具有私有访问权限）。通过将它们声明为私有，我们拒绝从类外部的任何位置访问它们。这是合理的，因为我们已经在对象中定义了一个成员函数来为这些成员设置值：成员函数 set_values()。因此，程序的其余部分不需要直接访问它们。也许在这个如此简单的示例中，很难看出保护这两个变量的实用性，但在更大的项目中，值不能以意外的方式（从对象的角度来看）被修改可能非常重要。

类的一个更大优势是，与任何其他类型一样，我们可以声明它的多个对象。例如，沿用前面的类 CRectangle 示例，我们除了对象 rect 之外，还可以声明对象 rectb：

```
// example: one class, two objects
#include <iostream>
using namespace std;
class CRectangle {
int x, y;
public:
void set_values (int,int);
int area () {return (x*y);}
};
void CRectangle::set_values (int a, int b) {
x = a;
y = b;
}
int main () {
CRectangle rect, rectb;
rect.set_values (3,4);
rectb.set_values (5,6);
cout << "rect area: " << rect.area() <<
endl;
cout << "rectb area: " << rectb.area() <<
endl;

return 0;
}
```

在这个具体案例中，我们所谈论的类（对象的类型）是 CRectangle，它有两个实例或对象：rect 和 rectb。每个对象都有自己的成员变量和成员函数。

请注意，对 rect.area() 的调用与对 rectb.area() 的调用结果不同。这是因为类 CRectangle 的每个对象都有自己的变量 x 和 y，同样，它们也有自己的成员函数 set_values() 和 area()，每个函数都使用其对象自己的变量来操作。

这就是面向对象编程的基本概念：数据和函数都是对象的成员。我们不再使用一组全局变量，将它们作为参数从一个函数传递到另一个函数，而是处理具有自己嵌入为成员的数据和函数的对象。

请注意，我们在对 rect.area 或 rectb.area 的任何调用中都不需要提供任何参数。这些成员函数直接使用其各自对象 rect 和 rectb 的数据成员。

rect area: 12
rectb area: 30

### 构造函数和析构函数

对象通常需要在其创建过程中初始化变量或分配动态内存，以便


保持运作，并避免在执行期间返回意外值。例如，如果在前面的示例中，我们在调用函数 set_values() 之前就调用了成员函数 area()，会发生什么情况？可能我们会得到一个不确定的结果，因为成员 x 和 y 从未被赋值。

为了避免这种情况，一个类可以包含一个名为构造函数的特殊函数，每当创建该类的新对象时，它都会被自动调用。这个构造函数必须与类同名，且不能有任何返回类型；甚至不能是 void。

我们将实现一个包含构造函数的 CRectangle：

## The C++ Language Tutorial

```
// example: class constructor
#include <iostream>
using namespace std;
class CRectangle {
int width, height;
public:
CRectangle (int,int);
int area () {return (width*height);}
};
CRectangle::CRectangle (int a, int b) {
width = a;
height = b;
}
int main () {
CRectangle rect (3,4);
CRectangle rectb (5,6);
cout << "rect area: " << rect.area() << endl;
cout << "rectb area: " << rectb.area() << endl;
return 0;
}
```

rect area: 12
rectb area: 30

如你所见，本示例的结果与前一个示例相同。但现在我们移除了成员函数 set_values()，取而代之的是包含一个构造函数，它执行类似的操作：使用传递给它的参数初始化 x 和 y 的值。

请注意，这些参数是在创建该类对象的那一刻传递给构造函数的：

CRectangle rect (3,4);
CRectangle rectb (5,6);

构造函数不能像普通成员函数那样显式调用。它们仅在创建该类的新对象时执行。

你还可以看到，构造函数的原型声明（在类中）和随后的构造函数定义都不包含返回值；甚至不是 void。

析构函数执行相反的功能。当对象被销毁时，它会被自动调用，无论是因为其生存周期结束（例如，如果它被定义为函数内的局部对象且函数结束），还是因为它是一个动态分配的对象，并使用运算符 delete 释放。

析构函数必须与类同名，但前面要加上波浪号（~），并且也不能返回任何值。

当对象在其生命周期内分配动态内存，并在销毁时希望释放对象所分配的内存时，使用析构函数尤其合适。

## The C++ Language Tutorial

```
// example on constructors and destructors
#include <iostream>
using namespace std;
class CRectangle {
    int *width, *height;
public:
    CRectangle (int,int);
    ~CRectangle ();
    int area () {return (*width * *height);}
};
CRectangle::CRectangle (int a, int b) {
    width = new int;
    height = new int;
    *width = a;
    *height = b;
}
CRectangle::~CRectangle () {
    delete width;
    delete height;
}
int main () {
    CRectangle rect (3,4), rectb (5,6);
    cout << "rect area: " << rect.area() << endl;
    cout << "rectb area: " << rectb.area() << endl;
    return 0;
}
```

rect area: 12
rectb area: 30

### 重载构造函数

与其他任何函数一样，构造函数也可以重载，即拥有多个同名但参数类型或数量不同的函数。请记住，对于重载函数，编译器会调用其参数与函数调用中使用的参数匹配的那个。在构造函数的情况下，构造函数在创建对象时会自动调用，执行的是与对象声明中传递的参数匹配的那个：

## The C++ Language Tutorial

```
// overloading class constructors
#include <iostream>
using namespace std;
class CRectangle {
int width, height;
public:
CRectangle ();
CRectangle (int,int);
int area (void) {return (width*height);}
};
CRectangle::CRectangle() {
width = 5;
height = 5;
}
CRectangle::CRectangle (int a, int b) {
width = a;
height = b;
}
int main () {
CRectangle rect (3,4);
CRectangle rectb;
cout << "rect area: " << rect.area() << endl;
cout << "rectb area: " << rectb.area() << endl;
return 0;
}
```

rect area: 12
rectb area: 25

在这种情况下，rectb 在声明时没有任何参数，因此它使用了无参数的构造函数进行初始化，该构造函数将 width 和 height 都初始化为 5。

重要：请注意，如果我们声明一个新对象并希望使用其默认构造函数（即无参数的那个），则不应包含括号 ()：

```
CRectangle rectb;// right
CRectangle rectb(); // wrong!
```

### 默认构造函数

如果在类定义中没有声明任何构造函数，编译器会假设该类有一个无参数的默认构造函数。因此，在声明如下类之后：

```
class CExample {
public:
int a,b,c;
void multiply (int n, int m) { a=n; b=m; c=a*b; };
};
```

编译器假设 CExample 有一个默认构造函数，因此你可以通过简单地不带任何参数声明来声明此类的对象：

```
CExample ex;
```

但是，一旦你为类声明了自己的构造函数，编译器就不再提供隐式默认构造函数。因此，你必须根据为类定义的构造函数原型来声明该类的所有对象：

## The C++ Language Tutorial

```
class CExample {
public:
int a,b,c;
CExample (int n, int m) {a=n; b=m;};
void multiply () {c=a*b; };
};
```

在这里，我们声明了一个接受两个 int 类型参数的构造函数。因此，以下对象声明是正确的：

```
CExample ex(2,3);
```

但是，

```
CExample ex;
```

将不正确，因为我们声明了类具有显式构造函数，从而替换了默认构造函数。

但是，如果你不指定自己的构造函数，编译器不仅会为你创建一个默认构造函数。它总共提供三个特殊成员函数，如果你不声明自己的，它们会被隐式声明。这些是拷贝构造函数、拷贝赋值运算符和默认析构函数。

拷贝构造函数和拷贝赋值运算符将另一个对象中包含的所有数据复制到当前对象的数据成员中。对于 CExample，编译器隐式声明的拷贝构造函数将类似于：

```
CExample::CExample (const CExample& rv) {
a=rv.a; b=rv.b; c=rv.c;
}
```

因此，以下两个对象声明是正确的：

```
CExample ex (2,3);
CExample ex2 (ex);
// copy constructor (data copied from ex)
```

### 类指针

创建指向类的指针是完全有效的。我们只需考虑，一旦声明，类就成为一种有效类型，因此可以使用类名作为指针的类型。例如：

```
CRectangle * prec;
```

这是一个指向 CRectangle 类对象的指针。

与数据结构的情况一样，为了直接引用指针所指对象的成员，我们可以使用间接箭头运算符 (->)。下面是一些可能组合的示例：

## The C++ Language Tutorial

```
// pointer to classes example
#include <iostream>
using namespace std;
class CRectangle {
int width, height;
public:
void set_values (int, int);
int area (void) {return (width * height);}
};
void CRectangle::set_values (int a, int b) {
width = a;
height = b;
}
int main () {
CRectangle a, *b, *c;
CRectangle * d = new CRectangle[2];
b = new CRectangle;
c = &a;
a.set_values (1,2);
b->set_values (3,4);
d->set_values (5,6);
d[1].set_values (7,8);
cout << "a area: " << a.area() << endl;
cout << "*b area: " << b->area() << endl;
cout << "*c area: " << c->area() << endl;
cout << "d[0] area: " << d[0].area() << endl;
cout << "d[1] area: " << d[1].area() << endl;
delete[] d;
delete b;
return 0;
}
```

a area: 2
*b area: 12
*c area: 2
d[0] area: 30
d[1] area: 56

接下来是一个摘要，说明如何读取前面示例中出现的一些指针和类运算符（*, &, ., ->, [], ）：

- expression 可读作
- *x 由 x 所指
- &x x 的地址
- x.y 对象 x 的成员 y
- x->y 由 x 所指对象的成员 y
- (*x).y 由 x 所指对象的成员 y（与前一个等价）
- x[0] 由 x 所指的第一个对象
- x[1] 由 x 所指的第二个对象
- x[n] 由 x 所指的第 (n+1) 个对象

在继续下一节之前，请务必理解所有这些表达式背后的逻辑。如果有疑问，请再次阅读本节和/或查阅前面关于指针和数据结构的章节。

### 使用 struct 和 union 定义的类

类不仅可以使用关键字 class 定义，还可以使用关键字 struct 和 union 定义。





类和数据结构的概念非常相似，以至于两个关键字（struct 和 class）都可以在 C++ 中用于声明类（即结构体在 C++ 中也可以有函数成员，而不仅仅是数据成员）。两者之间唯一的区别是，使用关键字 struct 声明的类的成员默认具有公共访问权限，而使用关键字 class 声明的类的成员默认具有私有访问权限。对于所有其他目的，这两个关键字是等价的。

## C++ 语言教程

联合体的概念与使用 struct 和 class 声明的类不同，因为联合体一次只存储一个数据成员，但尽管如此，它们也是类，因此也可以包含函数成员。联合体类的默认访问权限是公共的。

## 类（II）

### 运算符重载

C++ 提供了使用标准运算符对类进行操作的选项，而不仅仅是对基本类型进行操作。例如：

```
int a, b, c;
a = b + c;
```

这在 C++ 中显然是有效的代码，因为加法中的不同变量都是基本类型。

然而，执行类似于以下操作并不那么明显：

```
struct {
 string product;
 float price;
} a, b, c;
a = b + c;
```

事实上，这会导致编译错误，因为我们没有定义类在加法操作中应具有的行为。然而，得益于 C++ 的运算符重载特性，我们可以设计能够使用标准运算符进行操作的类。以下是所有可重载运算符的列表：

```
Overloadable operators
+ - * / % ^ & | ~ ! = < > += -= *= /= %= ^= &= |= <<= >>= == != <= >= && || ++ -- , ->* -> () [] new delete new[] delete[]
```

为了重载运算符以便与类一起使用，我们声明运算符函数，这些是常规函数，其名称是运算符关键字后跟我们要重载的运算符符号。格式是：

```
type operator sign (parameters) { /*... */ }
```

这里有一个重载加法运算符（+）的示例。我们将创建一个类来存储二维向量，然后将两个向量相加：a(3,1) 和 b(1,2)。两个二维向量的加法是一个简单的操作，即将两个 x 坐标相加以得到结果的 x 坐标，并将两个 y 坐标相加以得到结果的 y 坐标。在这种情况下，结果将是 (3+1,1+2) = (4,3)。

## C++ 语言教程

// 向量：运算符重载示例

```
#include <iostream>
using namespace std;
class CVector {
public:
int x,y;
CVector () {};
CVector (int,int);
CVector operator+ (CVector);
};
```

```
CVector::CVector (int a, int b)
{
x = a;
y = b;
}
```

```
CVector CVector::operator+ (CVector param)
{
CVector temp;
temp.x = x + param.x;
temp.y = y + param.y;
return (temp);
}
```

```
int main () {
CVector a (3,1);
CVector b (1,2);
CVector c;
c = a + b;
cout << c.x << "-" << c.y;
return 0;
}
```

4,3

多次看到 CVector 标识符可能会有点令人困惑。但是，请考虑其中一些指的是类名称（类型）CVector，而另一些是带有该名称的函数（构造函数必须与类同名）。请勿混淆它们：

```
CVector (int, int);
CVector operator+
(CVector);
// function name CVector
(constructor)
// function returns a CVector
```

类 CVector 的函数 operator+ 负责重载加法运算符（+）。该函数可以使用运算符隐式调用，也可以使用函数名显式调用：

```
c = a + b;
c = a.operator+ (b);
```

两个表达式是等价的。

还要注意，我们包含了空构造函数（无参数），并使用空块定义了它：

```
CVector () {};
```

这是必要的，因为我们已显式声明了另一个构造函数：

```
CVector (int, int);
```

当我们显式声明任何构造函数（无论参数数量多少）时，编译器可以自动声明的无参数默认构造函数不会被声明，因此我们需要自己声明它，以便能够不带参数构造此类型的对象。否则，声明：

## C++ 语言教程

CVector c;
包含在 main() 中将无效。

无论如何，我必须警告您，空块是构造函数的糟糕实现，因为它不满足通常从构造函数期望的最低功能，即初始化其类中的所有成员变量。在我们的情况下，此构造函数将变量 x 和 y 留为未定义。因此，更可取的定义将类似于这样：

```
CVector () { x=0; y=0; };
```

为了简化并仅展示代码要点，我未在示例中包含此内容。

与类即使未声明也包含默认构造函数和拷贝构造函数一样，它还包含赋值运算符（=）的默认定义，参数为类本身。默认定义的行为是将作为参数传递的对象（即等号右侧的对象）的数据成员全部内容复制到左侧：

```
CVector d (2,3);
```

```
CVector e;
```

```
e = d;// copy assignment operator
```

拷贝赋值运算符函数是默认实现的唯一运算符成员函数。当然，您可以将其重新定义为任何想要的其他功能，例如，仅复制某些类成员或执行其他初始化过程。

运算符重载并不强制其操作必须与运算符的数学或通常含义相关，尽管建议如此。例如，如果使用 operator + 来减去两个类或使用 operator== 将类填充为零，代码可能不太直观，尽管这样做是完全可能的。

虽然函数 operator+ 的原型看起来很明显，因为它将运算符右侧的内容作为左侧对象的运算符成员函数的参数，但其他运算符可能不那么明显。下面是一个表格，总结了不同运算符函数的声明方式（在每种情况下将 @ 替换为运算符）：

| 表达式 | 运算符 | 成员函数 | 全局函数 |
|------------|----------|-----------------|-----------------|
| @a | `+ - * & ! ~ ++ --` | `A::operator@()` | `operator@(A)` |
| a@++ | `--` | `A::operator@(int)` | `operator@(A,int)` |
| a@b | `+ - * / % ^ & \| < > == != <= >= << >> && || ,` | `A::operator@(B)` | `operator@(A,B)` |
| a@b= | `+= -= *= /= %= ^= &= |= <<= >>= []` | `A::operator@(B)` | - |
| a(b, c...) | `()` | `(A)::operator()(B, C...)` | - |
| a->x | `->` | `A::operator->()` | - |

其中 a 是类 A 的对象，b 是类 B 的对象，c 是类 C 的对象。

您可以在此面板中看到，有两种方法可以重载某些类运算符：作为成员函数和作为全局函数。其用法没有区别，但我提醒您，非类成员的函数不能访问该类的私有或受保护成员，除非该全局函数是其友元（友元将在后面解释）。

### 关键字 this

关键字 this 表示指向正在执行其成员函数的对象的指针。它是指向对象本身的指针。

## C++ 语言教程

它的一个用途是检查传递给成员函数的参数是否是对象本身。例如，

// this

```
#include <iostream>
using namespace std;
class CDummy {
public:
int isitme (CDummy& param);
};
int CDummy::isitme (CDummy& param)
{
if (&param == this) return true;
else return false;
}
int main () {
CDummy a;
CDummy* b = &a;
if ( b->isitme(a) )
cout << "yes, &a is b";
return 0;
}
```

它也经常用于按引用返回对象的 operator= 成员函数中（避免使用临时对象）。延续前面看到的向量示例，我们可以编写一个类似于此的 operator= 函数：

```
CVector& CVector::operator= (const



## C++ 语言教程

```
CVector& param)
{
x=param.x;
y=param.y;
return *this;
}
```

事实上，此函数与编译器为该类隐式生成的代码非常相似，前提是我们没有包含用于复制该类对象的 operator= 成员函数。

是的，&a 是 b

### 静态成员

类可以包含静态成员，可以是数据也可以是函数。

类的静态数据成员也被称为“类变量”，因为对于同一个类的所有对象，只有一个唯一的值。它们的内容在该类的不同对象之间没有不同。

例如，它可以用于类中的一个变量，该变量可以包含一个计数器，记录当前已分配的该类对象的数量，如下例所示：

## C++ 语言教程

```cpp
// static members in classes
#include <iostream>
using namespace std;
class CDummy {
public:
    static int n;
    CDummy () { n++; };
    ~CDummy () { n--; };
};
int CDummy::n = 0;
int main () {
    CDummy a;
    CDummy b[5];
    CDummy * c = new CDummy;
    cout << a.n << endl;
    delete c;
    cout << CDummy::n << endl;
    return 0;
}
```

事实上，静态成员具有与全局变量相同的属性，但它们享有类作用域。出于这个原因，并且为了避免它们被多次声明，我们只能在类声明中包含原型（其声明），而不能包含定义（其初始化）。为了初始化静态数据成员，我们必须在类外部的全局作用域中包含一个正式定义，如上例所示：

int CDummy::n = 0;

因为它是同一类所有对象的唯一变量值，因此可以作为该类任何对象的成员来引用，甚至可以直接通过类名引用（当然这仅对静态成员有效）：

cout << a.n;
cout << CDummy::n;

前例中包含的这两个调用引用的是同一个变量：类 CDummy 中由该类所有对象共享的静态变量 n。

再次提醒您，事实上它是一个全局变量。唯一的区别在于它的名称以及类外部可能的访问限制。

正如我们可以在类中包含静态数据一样，我们也可以包含静态函数。它们代表相同的含义：它们是全局函数，调用时就像给定类的对象成员一样。它们只能引用静态数据，绝不能引用类的非静态成员，同样不允许使用关键字 this，因为它引用对象指针，而这些函数实际上不是任何对象的成员，而是类的直接成员。

## C++ 语言教程

## 友元与继承

### 友元函数

原则上，类的私有和受保护成员不能从声明它们的同一类之外访问。但是，此规则不影响友元。

友元是被如此声明的函数或类。

如果我们想将外部函数声明为类的友元，从而允许该函数访问该类的私有和受保护成员，我们可以在类中声明该外部函数的原型，并在其前加上关键字 friend：

```cpp
// friend functions
#include <iostream>
using namespace std;
class CRectangle {
int width, height;
public:
void set_values (int, int);
int area () {return (width * height);}
friend CRectangle duplicate (CRectangle);
};
void CRectangle::set_values (int a, int b) {
width = a;
height = b;
}
CRectangle duplicate (CRectangle rectparam)
{
    CRectangle rectres;
    rectres.width = rectparam.width * 2;
    rectres.height = rectparam.height * 2;
    return (rectres);
}

int main () {
    CRectangle rect, rectb;
    rect.set_values (2, 3);
    rectb = duplicate (rect);
    cout << rectb.area();
    return 0;
}
```

duplicate 函数是 CRectangle 的友元。从该函数内部，我们能够访问 CRectangle 类型不同对象的 width 和 height 成员，它们是私有成员。请注意，无论是在 duplicate() 的声明中，还是在 main() 中随后的使用中，我们都没有将 duplicate 视为 CRectangle 类的成员。它不是！它只是在不成为成员的情况下，拥有访问其私有和受保护成员的权限。

友元函数可以，例如，用于在两个不同的类之间进行操作。一般来说，使用友元函数不符合面向对象编程方法论，因此只要可能，最好使用同一类的成员来与它们进行操作。如前例所示，将 duplicate() 集成到 CRectangle 类中会更简短。

版权所有

## C++ 语言教程

### 友元类

正如我们有可能定义友元函数一样，我们也可以将一个类定义为另一个类的友元，从而授予第一个类访问第二个类的受保护和私有成员的权限。

```cpp
// friend classes
#include <iostream>
using namespace std;
class CSquare;
class CRectangle {
int width, height;
public:
int area ()
{return (width * height);}
void convert (CSquare a);
};
class CSquare {
private:
int side;
public:
void set_side (int a)
{side = a;}
friend class CRectangle;
};
void CRectangle::convert
(CSquare a) {
width = a.side;
height = a.side;
}
int main () {
  CSquare sqr;
  CRectangle rect;
  sqr.set_side(4);
  rect.convert(sqr);
  cout << rect.area();
  return 0;
}
```

在此示例中，我们将 CRectangle 声明为 CSquare 的友元，以便 CRectangle 的成员函数可以访问 CSquare 的受保护和私有成员，更具体地说是 CSquare::side，它描述了正方形的边长。您还可能会在程序开头看到一些新内容：类 CSquare 的空声明。这是必要的，因为在 CRectangle 的声明中我们引用了 CSquare（作为 convert() 中的参数）。CSquare 的定义包含在后面，因此如果我们没有为 CSquare 包含先前的空声明，则该类将不可见于 CRectangle 的定义中。请考虑，如果我们没有明确指定，友谊不是双向的。在我们的示例中，CRectangle 被 CSquare 视为友元类，但 CRectangle 不认为 CSquare 是友元，因此 CRectangle 可以访问 CSquare 的受保护和私有成员，但反之则不行。当然，如果我们愿意，也可以将 CSquare 声明为 CRectangle 的友元。友谊的另一个属性是它们不具有传递性：朋友的朋友不被视为朋友，除非明确指定。

### 类之间的继承

C++ 类的一个关键特性是继承。继承允许创建从其他类派生的类，这样它们就自动包含一些其“父类”的成员，加上其自身的成员。例如，我们假设要声明一系列描述多边形的类，例如我们的 CRectangle 或 CTriangle。它们具有某些共同属性，例如两者都可以仅通过两条边来描述：高和底。

这可以在类的世界中用一个类 CPolygon 来表示，我们从中派生另外两个类：CRectangle 和 CTriangle。

类 CPolygon 将包含两种多边形共有的成员。在我们的例子中：width 和 height。而 CRectangle 和 CTriangle 将是它的派生类，具有不同多边形类型之间不同的特定特性。

从其他类派生的类继承基类的所有可访问成员。这意味着，如果基类包含成员 A，并且我们将其派生到另一个带有名为 B 的另一个成员的类中，则派生类将同时包含成员 A 和 B。

为了从另一个类派生一个类，我们在派生类的声明中使用冒号 (:)，采用以下格式：

class derived_class_name: public base_class_name
{ /*...*/ };

其中 derived_class_name 是派生类的名称，base_class_name 是其所基于的类的名称。public 访问说明符可以被其他访问说明符 protected 和 private 替换。此访问说明符描述了从基类继承的成员的最低访问级别。





## C++ 语言教程

```cpp
// derived classes
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
};
class CRectangle: public CPolygon {
public:
int area ()
{ return (width * height); }
};
class CTriangle: public CPolygon
{
public:
int area ()
{ return (width * height / 2); }
};
int main () {
CRectangle rect;
CTriangle trgl;
rect.set_values (4,5);
trgl.set_values (4,5);
cout << rect.area() << endl;
cout << trgl.area() << endl;
return 0;
}
```

20
10

类 CRectangle 和 CTriangle 的对象各自包含从 CPolygon 继承的成员。这些成员为：
width, height 和 set_values()。

protected 访问说明符与 private 类似。其唯一的区别实际上出现在继承中。当一个类继承自另一个类时，派生类的成员可以访问从基类继承的 protected 成员，但不能访问其 private 成员。

由于我们希望 width 和 height 可被派生类 CRectangle 和 CTriangle 的成员访问，而不仅仅是 CPolygon 的成员，因此我们使用了 protected 访问权限，而不是 private。

我们可以按照谁可以访问这些成员，以如下方式总结不同的访问类型：

| 访问权限 | public | protected | private |
|---|---|---|---|
| 同一类的成员 | 是 | 是 | 是 |
| 派生类的成员 | 是 | 是 | 否 |
| 非成员 | 是 | 否 | 否 |

其中，“非成员”表示来自类外部的任何访问，例如来自 main()、另一个类或一个函数。

在我们的示例中，CRectangle 和 CTriangle 继承的成员具有与其在基类 CPolygon 中相同的访问权限：

## C++ 语言教程

```cpp
CPolygon::width
CRectangle::width
CPolygon::set_values()
CRectangle::set_values()
// protected access
// protected access
// public access
// public access
```

这是因为我们使用了 public 关键字来定义每个派生类的继承关系：

```cpp
class CRectangle: public CPolygon {
... }
```

冒号 (:) 后的这个 public 关键字表示从其后跟随的类（在此例中为 CPolygon）继承的所有成员的最大访问级别。由于 public 是最易访问的级别，通过指定此关键字，派生类将继承所有成员，且它们的访问级别与在基类中相同。

如果我们指定更严格的访问级别，如 protected，则基类的所有 public 成员在派生类中都将被继承为 protected。而如果我们指定最严格的访问级别 private，则基类的所有成员都将被继承为 private。

例如，如果 daughter 是从 mother 派生的类，我们定义如下：

```cpp
class daughter: protected mother;
```

这将把 protected 设置为 daughter 从 mother 继承的成员的最大访问级别。也就是说，mother 中所有 public 成员在 daughter 中都将变为 protected。当然，这不会限制 daughter 声明其自己的 public 成员。该最大访问级别仅针对从 mother 继承的成员设置。

如果我们没有为继承显式指定任何访问级别，编译器假设使用 class 关键字声明的类为 private，使用 struct 声明的类为 public。

### 从基类继承了什么？

原则上，派生类继承基类的每个成员，除了：

- 其构造函数和析构函数
- 其 operator=() 成员
- 其友元

虽然基类的构造函数和析构函数本身不被继承，但当创建或销毁派生类的新对象时，其默认构造函数（即，其无参数的构造函数）和析构函数始终会被调用。

如果基类没有默认构造函数，或者您希望在创建新派生对象时调用重载构造函数，则可以在派生类的每个构造函数定义中指定它：

```cpp
derived_constructor_name (parameters) : base_constructor_name (parameters) {...}
```

例如：

## C++ 语言教程

```cpp
// constructors and derived classes

#include <iostream>

using namespace std;

class mother {
public:
mother ()
{ cout << "mother: no parameters\n";
}

mother (int a)
{ cout << "mother: int parameter\n"; }
};

class daughter : public mother {
public:
daughter (int a)
{ cout << "daughter: int parameter\n"; }
};

class son : public mother {
public:
son (int a) : mother (a)
{ cout << "son: int parameter\n"; }
};

int main () {
daughter cyntia (0);
son daniel(0);
return 0;
}
```

mother: no parameters

daughter: int parameter
mother: int parameter
son: int parameter

请注意，当创建新的 daughter 对象时调用的是 mother 的哪个构造函数，而当是 son 对象时调用的是哪个构造函数，两者有所不同。这种差异是因为 daughter 和 son 的构造函数声明：

```cpp
daughter (int a)
son (int a) : mother (a)
// nothing specified: call default
// constructor specified: call this
```

### 多重继承

在 C++ 中，一个类从多个类继承成员是完全可能的。只需在派生类声明中用逗号分隔不同的基类即可。例如，如果我们有一个名为 COutput 的特定类用于在屏幕上打印点，并且我们希望类 CRectangle 和 CTriangle 除了继承 CPolygon 的成员外，还能继承其成员，那么我们可以写：

```cpp
class CRectangle: public CPolygon, public COutput;
class CTriangle: public CPolygon, public COutput;
```

下面是完整示例：

## C++ 语言教程

```cpp
// multiple inheritance
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
};
class COutput {
public:
void output (int i);
};
void COutput::output (int i)
{
cout << i << endl;
}
class CRectangle: public CPolygon, public COutput {
public:
int area ()
{ return (width * height); }
};
class CTriangle: public CPolygon, public COutput {
public:
int area ()
{ return (width * height / 2); }
};
int main () {
CRectangle rect;
CTriangle trgl;
rect.set_values (4,5);
trgl.set_values (4,5);
rect.output (rect.area());
trgl.output (trgl.area());
return 0;
}
```

20
10

© Ajay Kumar Tiwari 2015. 保留所有权利

## C++ 语言教程

## 多态性

在进入本节之前，建议您对指针和类继承有充分的理解。如果以下任何语句对您来说显得陌生，您应该查阅指示的章节：

| 语句 | 解释位置 |
|---|---|
| int a::b(c) {}; | 类 |
| a->b | 数据结构 |
| class a: public b; | 友元和继承 |

### 指向基类的指针

派生类的关键特性之一是，指向派生类的指针与指向其基类的指针是类型兼容的。多态性是利用这一简单但强大且多功能特性的艺术，它将面向对象方法论发挥到最大潜力。

我们将从重写上一节中关于矩形和三角形的程序开始，考虑到这种指针兼容性属性：

```cpp
// pointers to base class
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
};
class CRectangle: public CPolygon {
public:
int area ()
{ return (width * height); };
};
class CTriangle: public CPolygon
{
public:
int area ()
{ return (width * height / 2); };
};
int main () {
CRectangle rect;
CTriangle trgl;
CPolygon * ppoly1 = &rect;
CPolygon * ppoly2 = &trgl;
ppoly1->set_values (4,5);
ppoly2->set_values (4,5);
cout << rect.area() << endl;
cout << trgl.area() << endl;
return 0;
}
```

在 main 函数中，我们创建两个指向 CPolygon 类对象的指针（ppoly1 和 ppoly2）。然后我们将 rect 和 trgl 的引用赋值给这些指针，并且因为两者都是从 CPolygon 派生的类的对象，所以这两个赋值操作都是有效的。

使用 *ppoly1 和 *ppoly2 而不是 rect 和 trgl 的唯一限制是，*ppoly1 和 *ppoly2 都是 CPolygon* 类型，因此我们只能使用这些指针来引用 CRectangle 和



© Ajay Kumar Tiwari 2015. 保留所有权利

CTriangle 继承自 CPolygon。正因为如此，当我们在程序末尾调用 area() 成员时，不得不直接使用对象 rect 和 trgl，而不是指针 *ppoly1 和 *ppoly2。

为了能够通过指向类 CPolygon 的指针使用 area()，该成员也应该在类 CPolygon 中声明，而不仅仅在其派生类中声明，但问题是 CRectangle 和 CTriangle 实现了不同版本的 area，因此我们无法在基类中实现它。这时虚拟成员就派上用场了：

### 虚拟成员

类中可以在其派生类中重新定义的成员称为虚拟成员。要将类的成员声明为虚拟成员，必须在其声明前加上关键字 virtual：

```cpp
// virtual members
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
virtual int area ()
{ return (0); }
};
class CRectangle: public CPolygon {
public:
int area ()
{ return (width * height); }
};
class CTriangle: public CPolygon
{
public:
int area ()
{ return (width * height / 2); }
};
int main () {
CRectangle rect;
CTriangle trgl;
CPolygon poly;
CPolygon * ppoly1 = &rect;
CPolygon * ppoly2 = &trgl;
CPolygon * ppoly3 = &poly;
ppoly1->set_values (4,5);
ppoly2->set_values (4,5);
ppoly3->set_values (4,5);
cout << ppoly1->area() << endl;
cout << ppoly2->area() << endl;
cout << ppoly3->area() << endl;
return 0;
}
```

现在，三个类（CPolygon、CRectangle 和 CTriangle）都有相同的成员：width、height、set_values() 和 area()。

成员函数 area() 在基类中被声明为虚拟函数，因为它在每个派生类中后来被重新定义。如果你愿意，可以验证一下：如果从 CPolygon 中 area() 的声明中删除这个 virtual 关键字，然后运行程序，三个多边形的结果都将是 0，而不是 20、10 和 0。

这是因为，程序没有为每个对象调用相应的 area() 函数（分别是 CRectangle::area()、CTriangle::area() 和 CPolygon::area()），而是在所有情况下都会调用 CPolygon::area()，因为这些调用是通过类型为 CPolygon* 的指针进行的。

### 抽象基类

因此，virtual 关键字的作用是允许从指针适当地调用派生类中与基类同名的成员，更准确地说，当指针的类型是指向基类的指针，但它指向派生类的对象时，就像上面的示例一样。

声明或继承虚拟函数的类称为多态类。

请注意，尽管具有虚拟性，我们仍然能够声明类型为 CPolygon 的对象并调用其自身的 area() 函数，该函数始终返回 0。

抽象基类与我们之前示例中的 CPolygon 类非常相似。唯一的区别是，在之前的示例中，我们为类为 CPolygon 的对象（如对象 poly）定义了一个具有最小功能的有效 area() 函数，而在抽象基类中，我们可以完全不为该 area() 成员函数提供实现。这是通过在函数声明后追加 =0（等于零）来完成的。

抽象基类 CPolygon 可能如下所示：

```cpp
// abstract class CPolygon
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
virtual int area () =0;
};
```

请注意，我们将 =0 追加到了 virtual int area() 上，而不是为该函数指定实现。

这种函数称为纯虚函数，所有包含至少一个纯虚函数的类都是抽象基类。

抽象基类与普通多态类的主要区别在于，由于抽象基类中至少有一个成员缺乏实现，因此我们无法创建其实例（对象）。

但一个无法实例化对象的类并非完全无用。我们可以创建指向它的指针，并充分利用其所有多态能力。因此，像这样的声明：

```cpp
CPolygon poly;
```

对于我们刚刚声明的抽象基类来说是无效的，因为它试图实例化一个对象。

尽管如此，以下指针：

```cpp
CPolygon * ppoly1;
CPolygon * ppoly2;
```

是完全有效的。

只要 CPolygon 包含一个纯虚函数，因此它是一个抽象基类，情况就是这样。

但是，指向此抽象基类的指针可以用于指向派生类的对象。

这里是完整示例：

```cpp
// abstract base class
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
virtual int area (void) =0;
};
class CRectangle: public CPolygon {
public:
int area (void)
{ return (width * height); }
};
class CTriangle: public CPolygon
{
public:
int area (void)
{ return (width * height / 2); }
};
int main () {
CRectangle rect;
CTriangle trgl;
CPolygon * ppoly1 = &rect;
CPolygon * ppoly2 = &trgl;
ppoly1->set_values (4,5);
ppoly2->set_values (4,5);
cout << ppoly1->area() << endl;
cout << ppoly2->area() << endl;
return 0;
}
```

20
10

如果你检查该程序，会发现我们使用唯一类型的指针（CPolygon*）来引用不同但相关类的对象。这非常有用。例如，现在我们可以为抽象基类 CPolygon 创建一个成员函数，它能够在屏幕上打印 area() 函数的结果，尽管 CPolygon 本身对此函数没有实现：

```cpp
// pure virtual members can be called
// from the abstract base class
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
virtual int area (void) =0;
void printarea (void)
{ cout << this->area() << endl; }
};
class CRectangle: public CPolygon {
public:
int area (void)
{ return (width * height); }
};
class CTriangle: public CPolygon
{
public:
int area (void)
{ return (width * height / 2); }
};
int main () {
CRectangle rect;
CTriangle trgl;
CPolygon * ppoly1 = &rect;
CPolygon * ppoly2 = &trgl;
ppoly1->set_values (4,5);
ppoly2->set_values (4,5);
ppoly1->printarea();
ppoly2->printarea();
return 0;
}
```

20
10

虚拟成员和抽象类赋予了 C++ 多态特性，使面向对象编程成为大型项目中如此有用的工具。当然，我们已经看到了这些特性的非常简单的用法，但这些特性可以应用于对象数组或动态分配的对象。

让我们再次以相同的示例结束，但这次使用动态分配的对象：

```cpp
// dynamic allocation and polymorphism
#include <iostream>
using namespace std;
class CPolygon {
protected:
int width, height;
public:
void set_values (int a, int b)
{ width=a; height=b; }
virtual int area (void) =0;
void printarea (void)
{ cout << this->area() << endl; }
};
class CRectangle: public CPolygon {
public:
int area (void)
{ return (width * height); }
};
class CTriangle: public CPolygon
{
public:
int area (void)
{ return (width * height / 2); }
};
int main () {
CPolygon * ppoly1 = new CRectangle;
CPolygon * ppoly2 = new CTriangle;

ppoly1->set_values (4,5);
ppoly2->set_values (4,5);
ppoly1->printarea();
ppoly2->printarea();
delete ppoly1;
delete ppoly2;
return 0;
}
```

20
10

请注意，ppoly 指针：

```cpp
CPolygon * ppoly1 = new CRectangle;
CPolygon * ppoly2 = new CTriangle;
```

被声明为指向 CPolygon 类型的指针，但动态分配的对象直接声明为派生类类型。





## C++ 语言教程

## 高级概念

### 模板

### 函数模板

函数模板是可以操作泛型类型的特殊函数。这使我们能够创建一个函数模板，其功能可以适应多种类型或类，而无需为每种类型重复整个代码。

在 C++ 中，可以通过使用模板参数来实现这一点。模板参数是一种特殊的参数，可用于将类型作为参数传递：就像常规函数参数可用于向函数传递值一样，模板参数允许向函数传递类型。这些函数模板可以将这些参数用作任何其他常规类型。

使用类型参数声明函数模板的格式为：

```
template <class identifier>
function_declaration;
template <typename identifier>
function_declaration;
```

两个原型之间的唯一区别在于使用关键字 class 或关键字 typename。两者的使用没有区别，因为这两种表达式具有完全相同的含义，并且行为完全相同。

例如，要创建一个返回两个对象中较大者的模板函数，可以使用：

```
template <class myType>
myType GetMax (myType a,
myType b) {
return (a>b?a:b);
}
```

在这里，我们创建了一个以 myType 作为其模板参数的模板函数。这个模板参数代表一种尚未指定的类型，但可以在模板函数中像常规类型一样使用。如你所见，函数模板 GetMax 返回这种尚未定义类型的两个参数中的较大者。

要使用此函数模板，函数调用使用以下格式：

```
function_name <type> (parameters);
```

例如，要调用 GetMax 来比较两个 int 类型的整数值，可以编写：

```
int x,y;
GetMax <int> (x,y);
```

当编译器遇到对模板函数的此类调用时，它会使用模板自动生成一个函数，将每个 myType 出现替换为作为实际模板参数传递的类型（本例中为 int），然后调用它。此过程由编译器自动执行，对程序员不可见。

以下是完整示例：

## C++ 语言教程

```cpp
// function template
#include <iostream>
using namespace std;
template <class T>
T GetMax (T a, T b) {
  T result;
  result = (a>b)? a : b;
  return (result);
}

int main () {
  int i=5, j=6, k;
  long l=10, m=5, n;
  k=GetMax<int>(i,j);
  n=GetMax<long>(l,m);
  cout << k << endl;
  cout << n << endl;
  return 0;
}
```

6
10

在这种情况下，我们使用 T 作为模板参数名称，而不是 myType，因为它更短，而且实际上是一个非常常见的模板参数名称。但你可以使用任何喜欢的标识符。

在上面的示例中，我们两次使用了函数模板 GetMax()。第一次使用 int 类型的参数，第二次使用 long 类型的参数。编译器每次都实例化并调用了相应的函数版本。

如你所见，类型 T 在 GetMax() 模板函数中甚至用于声明该类型的新对象：

```
T result;
```

因此，当函数模板用特定类型实例化时，result 将是与参数 a 和 b 相同类型的对象。

在这种情况下，当泛型类型 T 用作 GetMax 的参数时，编译器可以自动确定需要实例化的数据类型，而无需在尖括号中显式指定它（就像我们之前指定 <int> 和 <long> 所做的那样）。因此，我们本可以改为编写：

```
int i,j;
GetMax (i,j);
```

由于 i 和 j 均为 int 类型，编译器可以自动推断出模板参数只能是 int。这种隐式方法产生完全相同的结果：

## C++ 语言教程

```cpp
// function template II
#include <iostream>
using namespace std;
template <class T>
T GetMax (T a, T b)
{
  return (a>b?a:b);
}

int main () {
  int i=5, j=6, k;
  long l=10, m=5, n;
  k=GetMax(i,j);
  n=GetMax(l,m);
  cout << k << endl;
  cout << n << endl;
  return 0;
}
```

6
10

请注意，在这种情况下，我们调用函数模板 GetMax() 时没有在尖括号 <> 中显式指定类型。编译器会自动确定每次调用所需的类型。

由于我们的模板函数只包含一个模板参数（class T），而函数模板本身接受两个参数，且均为 T 类型，因此我们不能用两个不同类型的对象作为参数来调用我们的函数模板：

```
int i;
long l;
k = GetMax(i,l);
```

这不正确，因为我们的 GetMax 函数模板期望两个相同类型的参数，而在此次调用中我们使用了两个不同类型的对象。

我们还可以定义接受多个类型参数的函数模板，只需在尖括号之间指定更多模板参数即可。例如：

```
template <class T, class U>
T GetMin (T a, U b) {
  return (a<b?a:b);
}
```

在这种情况下，我们的函数模板 GetMin() 接受两个不同类型的参数，并返回与第一个传递参数（T）相同类型的对象。例如，在该声明之后，我们可以这样调用 GetMin()：

```
int i,j;
long l;
i = GetMin<int,long> (j,l);
```

或者简单地：

```
i = GetMin (j,l);
```

尽管 j 和 l 具有不同的类型，但编译器仍然可以确定适当的实例化。

## C++ 语言教程

### 类模板

我们也有可能编写类模板，以便类可以具有使用模板参数作为类型的成员。例如：

```cpp
template <class T>
class mypair {
  T values [2];
  public:
  mypair (T first, T second)
  {
    values[0]=first; values[1]=second;
  }
};
```

我们刚刚定义的类用于存储任何有效类型的两个元素。例如，如果我们想要声明此类的一个对象来存储两个 int 类型的整数值，值为 115 和 36，我们将编写：

```cpp
mypair<int> myobject (115, 36);
```

此同一类也可用于创建存储任何其他类型的对象：

```cpp
mypair<double> myfloats (3.0, 2.18);
```

前一个类模板中的唯一成员函数已在类声明本身中内联定义。

如果我们在类模板声明之外定义成员函数，则必须始终在该定义前加上 template <...> 前缀：

```cpp
// class templates
#include <iostream>
using namespace std;
template <class T>
class mypair {
T a, b;
public:
mypair (T first, T second)
{a=first; b=second;}
T getmax ();
};

template <class T>
T mypair<T>::getmax ()
{
T retval;
retval = a>b? a : b;
return retval;
}

int main () {
mypair <int> myobject (100, 75);
cout << myobject.getmax();
return 0;
}
```

请注意成员函数 getmax 定义的语法：

100
116

## C++ 语言教程

```cpp
template <class T>
T mypair<T>::getmax ()
```

被这么多 T 搞糊涂了吗？此声明中有三个 T：第一个是模板参数。第二个 T 指函数返回的类型。第三个 T（尖括号之间的那个）也是一个要求：它指定此函数的模板参数也是类模板参数。

### 模板特化

如果我们想要在将特定类型作为模板参数传递时为模板定义不同的实现，可以声明该模板的特化。

例如，假设我们有一个名为 mycontainer 的非常简单的类，它可以存储任何类型的一个元素，并且只有一个名为 increase 的成员函数，用于增加其值。但我们发现，当它存储 char 类型的元素时，拥有一个带有 uppercase 成员函数的完全不同的实现会更方便，因此我们决定为该类型声明一个类模板特化：

```cpp
// template specialization
#include <iostream>
using namespace std;
// class template:
template <class T>
class mycontainer {
T element;
public:
```



```cpp
mycontainer (T arg)
{element=arg;}
T increase () {return ++element;}
};
```

```cpp
// class template specialization:
template <>
class mycontainer <char> {
char element;
public:
mycontainer (char arg)
{element=arg;}
char uppercase ()
{
if ((element>='a')&&
(element<='z'))
element+='A'-'a';
return element;
}
};
```

```cpp
int main () {
mycontainer<int> myint (7);
mycontainer<char> mychar ('j');
cout << myint.increase() <<
endl;
cout << mychar.uppercase() <<
endl;
return 0;
}
```

这是类模板特化中使用的语法：

```
template <> class mycontainer <char> {
... };
```

首先，请注意，我们在类模板名称前加上一个空的 template<> 参数列表。这是为了显式地将其声明为模板特化。

但比这个前缀更重要的是，类模板名称后面的 <char> 特化参数。这个特化参数本身标识了我们要为其声明模板类特化的类型（char）。请注意泛型类模板和特化之间的区别：

```
template <class T> class mycontainer {
... };
template <> class mycontainer <char> {
... };
```

第一行是泛型模板，第二行是特化。

当我们为模板类声明特化时，还必须定义其所有成员，包括那些与泛型模板类完全相同的成员，因为从泛型模板到特化不存在成员“继承”。

### 模板的非类型参数

除了由 class 或 typename 关键字修饰、表示类型的模板参数外，模板还可以拥有常规类型的参数，类似于函数中的参数。例如，请看这个用于存储元素序列的类模板：

```cpp
// sequence template
#include <iostream>
using namespace std;
template <class T, int N>
class mysequence {
T memblock [N];
```

```cpp
public:
void setmember (int x, T value);
T getmember (int x);
};
```

```cpp
template <class T, int N>
void mysequence<T,N>::setmember (int x,
T value)
{
memblock[x]=value;
}
```

```cpp
template <class T, int N>
T mysequence<T,N>::getmember
(int x) {
return memblock[x];
}
```

```cpp
int main () {
mysequence <int,5> myints;
mysequence <double,5> myfloats;
myints.setmember (0,100);
myfloats.setmember (3,3.1416);
cout << myints.getmember(0) <<
'\n';
cout << myfloats.getmember(3) <<
'\n';
return 0;
}
```

也可以为类模板参数设置默认值或类型。例如，如果之前的类模板定义如下：

```cpp
template <class T=char, int N=10> class
mysequence {...};
```

我们可以通过声明来使用默认模板参数创建对象：

```cpp
mysequence<>
myseq;
```

这相当于：

```cpp
mysequence<char,10>
myseq;
```

### 模板与多文件项目

从编译器的角度来看，模板不是普通的函数或类。它们是按需编译的，这意味着模板函数的代码在需要使用特定模板参数进行实例化之前不会被编译。在那一刻，当需要实例化时，编译器会根据模板为这些参数生成一个专门的函数。

随着项目的增长，通常将程序的代码拆分到不同的源代码文件中。在这些情况下，接口和实现通常是分开的。以函数库为例，接口通常由所有可调用函数的原型声明组成。这些通常在带有 .h 扩展名的“头文件”中声明，而实现（这些函数的定义）则在包含 C++ 代码的独立文件中。

由于模板在需要时才编译，这对多文件项目强加了一项限制：模板类或函数的实现（定义）必须与其声明在同一文件中。这意味着我们不能将接口分离到单独的头文件中，并且必须在任何使用模板的文件中同时包含接口和实现。

由于在需要时实例化模板之前不会生成任何代码，编译器已准备好允许在项目中多次包含同一模板文件（其中包含声明和定义），而无需

## 命名空间

命名空间允许将类、对象和函数等实体按名称分组。这样，全局作用域可以被划分为“子作用域”，每个子作用域都有自己的名称。

命名空间的格式如下：

```
namespace identifier
{
entities
}
```

其中 identifier 是任何有效的标识符，entities 是包含在命名空间内的类、对象和函数的集合。例如：

```
namespace
myNamespace
{
int a, b;
}
```

在这种情况下，变量 a 和 b 是在名为 myNamespace 的命名空间内声明的普通变量。为了从 myNamespace 命名空间外部访问这些变量，我们必须使用作用域运算符 ::。例如，要从 myNamespace 外部访问前面的变量，可以写：

```
myNamespace::a
myNamespace::b
```

命名空间的功能在存在全局对象或函数可能与另一个使用相同标识符的情况（从而导致重定义错误）时尤其有用。例如：

```cpp
// namespaces
#include <iostream>
using namespace std;
namespace first
{
int var = 5;
}
namespace second
{
double var = 3.1416;
}
int main () {
cout << first::var << endl;
cout << second::var << endl;
return 0;
}
```

在这种情况下，有两个同名的全局变量：var。一个定义在命名空间 first 中，另一个在 second 中。得益于命名空间，不会发生重定义错误。

```
5
3.1416
```

### using

关键字 using 用于将命名空间中的名称引入当前声明区域。例如：

```cpp
// using
#include <iostream>
using namespace std;
namespace first
{
 int x = 5;
 int y = 10;
}
namespace second
{
 double x = 3.1416;
 double y = 2.7183;
}
int main () {
 using first::x;
 using second::y;
 cout << x << endl;
 cout << y << endl;
 cout << first::y << endl;
 cout << second::x << endl;
 return 0;
}
```

请注意，在这段代码中，x（没有任何名称限定符）指的是 first::x，而 y 指的是 second::y，这正是我们的 using 声明所指定的。我们仍然可以使用它们的完全限定名访问 first::y 和 second::x。

关键字 using 还可以作为指令用于引入整个命名空间：

```cpp
// using
#include <iostream>
using namespace std;
namespace first
{
int x = 5;
int y = 10;
}
namespace second
{
double x = 3.1416;
double y = 2.7183;
}
int main () {
using namespace first;
cout << x << endl;
cout << y << endl;
cout << second::x << endl;
cout << second::y << endl;
return 0;
}
```

在这种情况下，由于我们声明了使用命名空间 first，所有不带名称限定符的 x 和 y 的直接使用都指的是命名空间 first 中的声明。

```
10
3.1416
2.7183
```

using 和 using namespace 的有效性仅限于它们所在的块，或者如果直接在全局作用域中使用，则为整个代码。例如，如果我们打算先使用一个命名空间的对象，然后再使用另一个命名空间的对象，可以这样做：

```cpp
// using namespaces example
#include <iostream>
using namespace std;
namespace first
{
int x = 5;
}
namespace second
{
double x = 3.1416;
}
int main ()
{
using namespace first;
cout << x << endl;
{
using namespace second;
cout << x << endl;
}
return 0;
}
```



### 命名空间别名

我们可以按照以下格式为现有的命名空间声明替代名称：

```
namespace new_name = current_name;
```

### 命名空间 std

C++ 标准库中的所有文件都在 std 命名空间内声明其所有实体。这就是为什么在所有使用了 iostream 中定义的任何实体的程序中，我们通常都包含了 using namespace std; 语句。

## C++ 语言教程

## 异常

异常提供了一种在程序中响应特殊情况（例如运行时错误）的方法，方法是将控制权转移到称为处理程序的特殊函数。

要捕获异常，必须将一部分代码置于异常检查之下。这是通过将该部分代码包含在 try 块中来完成的。当该块中出现特殊情况时，会抛出一个异常，将控制权转移到异常处理程序。如果没有抛出异常，代码将正常继续，所有处理程序都被忽略。

异常通过在 try 块内部使用 throw 关键字来抛出。异常处理程序使用 catch 关键字声明，必须紧跟在 try 块之后：

```
// exceptions
#include <iostream>
using namespace std;
int main () {
  try
  {
    throw 20;
  }
  catch (int e)
  {
    cout << "An exception occurred. "
    cout << "Exception Nr. " << e << endl;
  }
  return 0;
}
}
```

异常处理下的代码被包含在 try 块中。在此示例中，这段代码只是抛出一个异常：
throw 20;

throw 表达式接受一个参数（在此例中为整数值 20），该参数作为参数传递给异常处理程序。

异常处理程序使用 catch 关键字声明。如您所见，它紧跟在 try 块的右花括号之后。catch 的格式类似于常规函数，该函数始终至少有一个参数。此参数的类型非常重要，因为 throw 表达式传递的参数类型会与其进行检查，只有在两者匹配时，才会捕获异常。

我们可以链接多个处理程序（catch 表达式），每个处理程序都有不同的参数类型。只有与 throw 语句中指定的参数类型匹配的处理程序才会执行。

如果将省略号 (...) 用作 catch 的参数，则该处理程序将捕获任何异常，无论抛出的异常类型是什么。如果将其指定在最后，这可以用作默认处理程序，捕获其他处理程序未捕获的所有异常：

发生了异常。异常编号 20

## C++ 语言教程

```
try {
// code here
}
catch (int param) { cout << "int exception"; }
catch (char param) { cout << "char exception"; }
catch (...) { cout << "default exception"; }
}
```

在此情况下，最后一个处理程序将捕获任何抛出的参数既不是 int 也不是 char 的异常。

异常处理后，程序执行将在 try-catch 块之后恢复，而不是在 throw 语句之后！。

也可以在更外部的 try 块中嵌套 try-catch 块。在这些情况下，内部 catch 块有可能将异常转发到其外部级别。这是通过不带参数的表达式 throw; 完成的。例如：

```
try {
try {
// code here
}
catch (int n) {
throw;
}
}
catch (...) {
cout << "Exception occurred"; }
}
```

### 异常规范

声明函数时，可以通过在函数声明后附加 throw 后缀来限制其可能直接或间接抛出的异常类型：

```
float myfunction (char param) throw (int);
```

这声明了一个名为 myfunction 的函数，它接受一个 char 类型的参数并返回一个 float 类型的元素。该函数可能抛出的唯一异常是 int 类型的异常。如果它抛出不同类型的异常，无论是直接还是间接，都无法被常规 int 类型处理程序捕获。

如果此 throw 说明符为空且没有类型，则表示该函数不允许抛出异常。

没有 throw 说明符的函数（常规函数）允许抛出任何类型的异常：

```
int myfunction (int param) throw(); // no exceptions allowed
```

```
int myfunction (int param); // all exceptions allowed
```

### 标准异常

C++ 标准库提供了一个专门设计的基类，用于声明要作为异常抛出的对象。

它被称为 exception，定义在 std 命名空间下的 <exception> 头文件中。这个类具有通常的默认构造函数和拷贝构造函数、运算符和析构函数，此外还有一个名为 what() 的额外虚拟成员函数，它返回一个以空字符结尾的字符序列（char *），并且可以在派生类中重写以包含某种异常描述。

版权所有

## C++ 语言教程

```
// standard exceptions
#include <iostream>
#include <exception>
using namespace std;
class myexception: public exception
{
  virtual const char* what() const throw()
  {
    return "My exception happened";
  }
} myex;
int main () {
  try
  {
    throw myex;
  }
  catch (exception& e)
  {
    cout << e.what() << endl;
  }
  return 0;
}
```

我的异常
发生了。

我们放置了一个按引用捕获异常对象的处理程序（注意类型后面的 & 符号），
因此这也捕获从 exception 派生的类，例如
我们的 myex 对象（myexception 类）。

C++ 标准库组件抛出的所有异常都抛出从这个 std::exception 类派生的异常。这些包括：

- exception
- bad_alloc 由 new 在分配失败时抛出
- bad_cast 由 dynamic_cast 在与引用类型失败时抛出
- bad_exception 当异常类型与任何 catch 不匹配时抛出
- bad_typeid 由 typeid 抛出
- ios_base::failure 由 iostream 库中的函数抛出

例如，如果我们使用 operator new 且无法分配内存，则会抛出 bad_alloc 类型的异常：

```
try
{
int * myarray= new int[1000];
}
catch (bad_alloc&)
{
cout << "Error allocating memory." << endl;
}
```

建议将所有动态内存分配都包含在捕获此类异常的 try 块中，以执行清理操作，而不是发生异常程序终止（当此类异常被抛出但未捕获时就会发生这种情况）。如果您想强制触发 bad_alloc 异常以查看其效果，可以尝试分配一个巨大的数组；在我的系统上，尝试分配 10 亿个 int 会抛出 bad_alloc 异常。

由于 bad_alloc 派生自标准基类 exception，我们可以通过捕获 exception 类的引用来处理同一个异常：

## C++ 语言教程

```
// bad_alloc standard exception
#include <iostream>
#include <exception>
using namespace std;
int main () {
try
{
int* myarray= new int[1000];
}
catch (exception& e)
{
cout << "Standard exception: " << e.what() << endl;
}
return 0;
}
```

## C++ 语言教程

## 类型转换

将给定类型的表达式转换为另一种类型称为类型转换。我们已经看到了一些类型转换的方法：

### 隐式转换

隐式转换不需要任何运算符。当值被复制到兼容类型时，它们会自动执行。例如：

```
short a=2000;
int b;
b=a;
```

在此处，a 的值已从 short 提升为 int，我们不需要指定任何类型转换运算符。这称为标准转换。标准转换影响基本数据类型，并允许数值类型之间的转换（short 到 int、int 到 float、double 到 int...）、与 bool 之间的转换以及某些指针转换。其中一些转换可能意味着精度损失，编译器可以通过警告来提示。这可以通过显式转换来避免。

隐式转换还包括构造函数或运算符转换，它们影响包含特定构造函数或运算符函数以执行转换的类。例如：

```
class A {};
class B { public: B (A a) {} };
A a;
```



B b=a;
这里，类 A 和类 B 的对象之间发生了隐式转换，因为 B 有一个构造函数，其参数为类 A 的对象。因此，允许从 A 到 B 的隐式转换。

### 显式转换

C++ 是一种强类型语言。许多转换，尤其是那些意味着对值进行不同解释的转换，都需要显式转换。我们已经见过两种显式类型转换的表示法：函数式和 C 风格的强制转换：

```
short a=2000;
int b;
b = (int) a;// c-like cast notation
b = int (a);// functional notation
```

这些显式转换运算符的功能足以满足基本数据类型的大部分需求。

但是，这些运算符可以无差别地应用于类和类指针，这可能导致代码在语法上正确但可能引发运行时错误。例如，以下代码在语法上是正确的：

```
// class type-casting
#include <iostream>
using namespace std;
class CDummy
{
  float i,j;
};
class CAddition {
  int x,y;
  public:
  CAddition (int a, int b) { x=a; y=b; }
  int result() { return x+y;}
};
int main () {
  CDummy d;
  CAddition * padd;
  padd = (CAddition*)
  &d;
  cout << padd->result();
  return 0;
}
```

该程序声明了一个指向 CAddition 的指针，但随后使用显式类型转换将其赋值为另一种不兼容类型对象的引用：

```
padd = (CAddition*)
&d;
```

传统的显式类型转换允许将任何指针转换为任何其他指针类型，而不考虑它们指向的类型。随后对成员 result 的调用将产生运行时错误或意外结果。

为了控制类之间的这类转换，我们有四个特定的强制转换运算符：

dynamic_cast、reinterpret_cast、static_cast 和 const_cast。它们的格式是：在尖括号（<>）中跟随新类型，紧随其后是在圆括号中跟随要转换的表达式。

```
dynamic_cast <new_type>
(expression)
reinterpret_cast <new_type>
(expression)
static_cast <new_type> (expression)
const_cast <new_type> (expression)
```

这些表达式的传统类型转换等价形式如下：

```
(new_type)
expression
new_type
(expression)
```

但每个都有其自身的特殊特性：

### dynamic_cast

dynamic_cast 只能用于对象的指针和引用。其目的是确保类型转换的结果是请求类的有效完整对象。

因此，当我们将一个类转换为其基类之一时，dynamic_cast 总是成功：

```
class CBase {};
class CDerived: public CBase
{};
CBase b; CBase* pb;
CDerived d; CDerived*
pd;
pb = dynamic_cast<CBase*>
(&d);
pd =
dynamic_cast<CDerived*>
(&b);
// ok: derived-to-base
// wrong; base-to-derived
```

这段代码中的第二个转换会产生编译错误，因为除非基类是多态的，否则 dynamic_cast 不允许从基类到派生类的转换。

当类是多态时，dynamic_cast 在运行时执行特殊检查，以确保表达式产生请求类的有效完整对象：

// dynamic_cast

```
#include <iostream>
#include <exception>
using namespace std;
class CBase { virtual void dummy() {} };
class CDerived: public CBase { int a; };
int main () {
try {
CBase * pba = new CDerived;
CBase * pbb = new CBase;
CDerived * pd;
pd = dynamic_cast<CDerived*>(pba);
if (pd==0) cout << "Null pointer on first type-cast" << endl;
pd = dynamic_cast<CDerived*>(pbb);
if (pd==0) cout << "Null pointer on second type-cast" << endl;
} catch (exception& e) {cout << "Exception: " << e.what();}
return 0;
}
```

兼容性说明：dynamic_cast 需要运行时类型信息（RTTI）来跟踪动态类型。某些编译器将此功能作为选项支持，默认情况下处于禁用状态。必须启用它，以便使用 dynamic_cast 进行运行时类型检查能够正常工作。

该代码尝试从类型为 CBase* 的指针对象（pba 和 pbb）执行两次向类型为 CDerived* 的指针对象的动态转换，但只有第一次成功。请注意它们各自的初始化：

```
CBase * pba = new CDerived;
CBase * pbb = new CBase;
```

尽管两者都是类型为 CBase* 的指针，但 pba 指向类型为 CDerived 的对象，而 pbb 指向类型为 CBase 的对象。因此，当使用 dynamic_cast 执行它们各自的类型转换时，pba 指向类 CDerived 的完整对象，而 pbb 指向类 CBase 的对象，这是类 CDerived 的不完整对象。

当 dynamic_cast 无法转换指针，因为它不是所需类的完整对象时（如上一示例中的第二个转换），它将返回空指针以指示失败。如果 dynamic_cast 用于转换为引用类型且转换不可能，则会抛出类型为 bad_cast 的异常。

dynamic_cast 还可以在无关类的指针之间转换空指针，还可以将任何类型的指针转换为 void 指针（void*）。

第二次类型转换时的空指针

### static_cast

static_cast 可以执行相关类指针之间的转换，不仅可以从派生类到其基类，也可以从基类到其派生类。这确保了如果转换的是适当对象，那么至少类是兼容的，但不会在运行时执行安全检查来验证被转换的对象是否确实是目标类型的完整对象。因此，由程序员来确保转换是安全的。另一方面，避免了 dynamic_cast 的类型安全检查开销。

```
class CBase {};
class CDerived: public CBase {};
CBase * a = new CBase;
CDerived * b = static_cast<CDerived*>(a);
```

这是有效的，尽管 b 将指向类的不完整对象，如果解引用可能会导致运行时错误。

static_cast 还可以用于执行任何其他非指针转换，这些转换也可以隐式执行，例如基本类型之间的标准转换：

```
double d=3.14159265;
int i = static_cast<int>(d);
```

或者任何在上面“隐式转换”中描述的带有显式构造函数或运算符函数的类之间的转换。

### reinterpret_cast

reinterpret_cast 将任何指针类型转换为任何其他指针类型，甚至是无关类的指针。操作结果是将一个指针的值简单地二进制复制到另一个指针。允许所有指针转换：既不检查所指向的内容，也不检查指针类型本身。

它还可以将指针转换为整数类型或从整数类型转换为指针。此整数值表示指针的格式是特定于平台的。唯一的保证是，将指针转换为足够大的整数类型以完全容纳它，则保证可以将其转换回有效指针。

reinterpret_cast 可以执行而 static_cast 不能执行的转换在 C++ 中没有特定用途，是低级操作，其解释产生的代码通常是特定于系统的，因此不可移植。例如：

```
class A {};
class B {};
A * a = new A;
B * b = reinterpret_cast<B*>(a);
```

这是有效的 C++ 代码，尽管它意义不大，因为现在我们有一个指向不兼容类对象的指针，因此解引用它是不安全的。

### const_cast

这种类型的强制转换操纵对象的 const 属性，要么设置它，要么移除它。例如，为了将 const 参数传递给期望非 const 参数的函数：

© Ajay Kumar Tiwari 2015. 版权所有

### const_cast

```
#include <iostream>
using namespace std;
void print (char * str)
{
  cout << str << endl;
}
int main () {
  const char * c = "sample text";
  print ( const_cast<char *> (c) );
  return 0;
}
```

示例文本

### typeid

typeid 允许检查表达式的类型：

typeid (expression)

```
// typeid
#include <iostream>
#include <typeinfo>
using namespace std;
int main () {
int * a,b;
```





```cpp
int main() {
  int *a = 0;
  int b = 0;
  if (typeid(a) != typeid(b)) {
    cout << "a and b are of different types:\n";
    cout << "a is: " << typeid(a).name() << '\n';
    cout << "b is: " << typeid(b).name() << '\n';
  }
  return 0;
}
```

```
a and b are of different types:
a is: int *
b is: int
```

当对类应用 typeid 时，typeid 使用 RTTI 来跟踪动态对象的类型。当对类型为多态类的表达式应用 typeid 时，结果是最派生完整对象的类型：

## C++ 语言教程

```cpp
// typedef, polymorphic class
#include <iostream>
#include <typeinfo>
#include <exception>
using namespace std;
class CBase { virtual void f(){} };
class CDerived : public CBase {};
int main () {
  try {
    CBase* a = new CBase;
    CBase* b = new CDerived;
    cout << "a is: " << typeid(a).name() << '\n';
    cout << "b is: " << typeid(b).name() << '\n';
    cout << "*a is: " << typeid(*a).name() << '\n';
    cout << "*b is: " << typeid(*b).name() << '\n';
  } catch (exception& e) { cout << "Exception: " << e.what() << endl; }
  return 0;
}
```

```
a is: class CBase *
b is: class CBase *
*a is: class CBase
*b is: class CDerived
```

请注意，typeid 对指针考虑的类型是指针类型本身（a 和 b 均为 class CBase * 类型）。但是，当对对象（如 *a 和 *b）应用 typeid 时，typeid 会产生它们的动态类型（即其最派生完整对象的类型）。

如果 typeid 求值的类型是由解引用运算符 (*) 修饰的指针，且该指针为空值，则 typeid 抛出 bad_typeid 异常。

## C++ 语言教程

## 预处理器指令

预处理器指令是包含在程序代码中的行，它们不是程序语句，而是预处理器的指令。这些行始终由井号 (#) 引导。预处理器在实际代码编译开始之前执行，因此预处理器会在任何语句生成代码之前消化所有这些指令。

这些预处理器指令仅跨越一行代码。一旦遇到换行符，预处理器指令即被视为结束。预处理器指令末尾不需要分号 (;)。

预处理器指令跨越多行的唯一方法是在行末的换行符之前加上反斜杠 (\)。

### 宏定义 (#define, #undef)

要定义预处理器宏，可以使用 #define。其格式为：

```cpp
#define identifier replacement
```

当预处理器遇到此指令时，它会用 replacement 替换代码其余部分中 identifier 的任何出现。此替换可以是表达式、语句、块或任何其他内容。预处理器不理解 C++，它只是用 replacement 替换 identifier 的任何出现。

```cpp
#define TABLE_SIZE 100
int table1[TABLE_SIZE];

int table2[TABLE_SIZE];
```

预处理器替换 TABLE_SIZE 后，代码变为等价于：

```cpp
int table1[100];

int table2[100];
```

作为常量定义器的 #define 用法我们在之前的教程中已经了解，但 #define 也可以带参数来定义函数宏：

```cpp
#define getmax(a,b) a>b? a:b
```

这将替换任何后跟两个参数的 getmax 出现，用替换表达式替换，同时也将每个参数替换为其标识符，这与你期望它是一个函数时完全一样：

```cpp
// function macro
#include <iostream>
using namespace std;
#define getmax(a,b) ((a)>(b)?(a):(b))

int main()
{
 int x=5, y;
 y = getmax(x,2);
 cout << y << endl;
 cout << getmax(7,x) << endl;
 return 0;
}
```

```
5

7
```

已定义的宏不受块结构影响。宏会一直存在，直到用 #undef 预处理器指令将其取消定义：

## C++ 语言教程

```cpp
#define TABLE_SIZE 100
int table1[TABLE_SIZE];
#undef TABLE_SIZE
#define TABLE_SIZE 200
int table2[TABLE_SIZE];
```

这将生成与以下代码相同的结果：

```cpp
int table1[100];
int table2[200];
```

函数宏定义在替换序列中接受两个特殊运算符 (# 和 ##)：

如果在替换序列中使用参数之前使用了运算符 #，则该参数将被替换为字符串字面量（仿佛被双引号括起来）：

```cpp
#define str(x) #x
cout << str(test);
```

这将被翻译为：
```cpp
cout << "test";
```

运算符 ## 连接两个参数，中间不留空格：

```cpp
#define glue(a,b) a ## b
glue(c,out) << "test";
```

这也将被翻译为：
```cpp
cout << "test";
```

由于预处理器替换在任何 C++ 语法检查之前发生，宏定义可能是一个棘手的特性，但请小心：严重依赖复杂宏的代码对其他程序员来说可能晦涩难懂，因为他们期望的语法在许多情况下与程序员在 C++ 中期望的常规表达式不同。

### 条件包含 (#ifdef, #ifndef, #if, #endif, #else 和 #elif)

这些指令允许在满足某个条件时包含或丢弃程序的部分代码。

#ifdef 仅当指定为参数的宏已被定义时（无论其值如何），才允许编译程序的某个部分。例如：

```cpp
#ifdef TABLE_SIZE
int table[TABLE_SIZE];
#endif
```

在这种情况下，代码行 int table[TABLE_SIZE]; 仅在 TABLE_SIZE 之前已用 #define 定义时才会被编译，与其值无关。如果未定义，该行将不会包含在程序编译中。

#ifndef 正好相反：#ifndef 和 #endif 指令之间的代码仅在指定标识符之前未被定义时才会被编译。例如：

## C++ 语言教程

```cpp
#ifndef TABLE_SIZE
#define TABLE_SIZE 100
#endif
int table[TABLE_SIZE];
```

在这种情况下，如果在到达这段代码时 TABLE_SIZE 宏尚未定义，则将其定义为值 100。如果它已经存在，则会保留其先前的值，因为 #define 指令不会被执行。

#if、#else 和 #elif（即“else if”）指令用于指定必须满足的条件，以便它们包围的代码部分被编译。#if 或 #elif 后面的条件只能求值常量表达式，包括宏表达式。例如：

```cpp
#if TABLE_SIZE>200
#undef TABLE_SIZE
#define TABLE_SIZE 200
#elif TABLE_SIZE<50
#undef TABLE_SIZE
#define TABLE_SIZE 50
#else
#undef TABLE_SIZE
#define TABLE_SIZE 100
#endif
int table[TABLE_SIZE];
```

请注意，#if、#elif 和 #else 链式指令的整个结构以 #endif 结束。

#ifdef 和 #ifndef 的行为也可以通过在任何 #if 或 #elif 指令中分别使用特殊运算符 defined 和 !defined 来实现：

```cpp
#if !defined TABLE_SIZE
#define TABLE_SIZE 100
#elif defined ARRAY_SIZE
#define TABLE_SIZE ARRAY_SIZE
int table[TABLE_SIZE];
```

### 行控制

### (#line)

当我们编译程序并在编译过程中发生错误时，编译器会显示一条错误消息，其中引用了发生错误的文件名和行号，从而更容易找到生成错误的代码。

#line 指令允许我们控制这两者：代码文件中的行号以及发生错误时希望显示的文件名。其格式为：

```cpp
#line number
"filename"
```

其中 number 是将分配给下一行代码的新行号。从此点开始，后续行的行号将逐一递增。

"filename" 是一个可选参数，允许重新定义将显示的文件名。例如：

135

## C++ 语言教程

```cpp
#line 20 "assigning variable"
int a?;
```

这段代码将生成一个错误，该错误将显示为文件“assigning variable”第 20 行的错误。

### 错误指令 (#error)

找到此指令时将中止编译过程，并生成一个可指定为其参数的编译错误：

```cpp
#ifndef __cplusplus
#error A C++ compiler is required!
#endif
```

如果未定义宏名 __cplusplus（该宏名在所有 C++ 编译器中默认定义），此示例将中止编译过程。

### 源文件包含 (#include)

此指令在本教程的其他部分也已大量使用。

当预处理器找到 #include 指令时，它会用指定文件的完整内容替换它。指定要包含的文件有两种方式：

- #include "file"
- #include <file>

两种表达式之间的唯一区别是编译器将查找文件的位置（目录）。在第一种情况下，即文件名位于双引号之间时，文件首先在同一



包含该指令的文件所在的目录。如果找不到，编译器会在配置为查找标准头文件的默认目录中搜索该文件。如果文件名用尖括号 <> 括起来，则文件会直接在编译器配置为查找标准头文件的位置中搜索。因此，标准头文件通常用尖括号包含，而其他特定头文件则使用引号包含。

### Pragma 指令 (#pragma)

此指令用于向编译器指定各种选项。这些选项特定于您使用的平台和编译器。有关可以使用 #pragma 定义的可能参数的更多信息，请查阅编译器的手册或参考文档。

如果编译器不支持 #pragma 的特定参数，则将其忽略 - 不会生成错误。

### 预定义宏名称

以下宏名称随时定义：

| 宏 | 说明 |
|-------|-------------|
| __LINE__ | 表示正在编译的源代码文件中当前行的整数值。 |
| __FILE__ | 包含正在编译的源文件推测名称的字符串字面量。 |
| __DATE__ | 形式为“Mmm dd yyyy”的字符串字面量，包含编译过程开始的日期。 |
| __TIME__ | 形式为“hh:mm:ss”的字符串字面量，包含编译过程开始的时间。 |
| __cplusplus | 整数值。所有 C++ 编译器都将此常量定义为某个值。如果编译器完全符合 C++ 标准，其值等于或大于 199711L，具体取决于其符合的标准版本。 |

例如：

## C++ 语言教程

```
// standard macro names
#include <iostream>
using namespace std;
int main()
{
    cout << "This is the line number " << __LINE__;
    cout << " of file " << __FILE__ << ".\n";
    cout << "Its compilation began " << __DATE__;
    cout << " at " << __TIME__ << ".\n";
    cout << "The compiler gives a __cplusplus value of ";
    cout << __cplusplus;
    return 0;
}
```

这是文件 /home/jay/stdmacronames.cpp 的第 7 行。
其编译开始于 2005 年 11 月 1 日
在
10:12:29。
编译器给出的 __cplusplus 值为 199711L

## C++ 语言教程

## C++ 标准库

### 文件输入/输出

C++ 提供了以下类以执行向/从文件的字符输出和输入：

- ofstream：用于写入文件的流类
- ifstream：用于从文件读取的流类
- fstream：用于同时读取和写入文件的流类。

这些类直接或间接派生自类 istream 和 ostream。我们已经使用过类型为这些类的对象：cin 是类 istream 的对象，cout 是类 ostream 的对象。

因此，我们已经在使用与文件流相关的类。事实上，我们可以像使用 cin 和 cout 一样使用文件流，唯一的区别是必须将这些流与物理文件关联。让我们看一个示例：

```
// basic file operations
#include <iostream>
#include <fstream>
using namespace std;
int main () {
    ofstream myfile;
    myfile.open ("example.txt");
    myfile << "Writing this to a file.\n";
    myfile.close();
    return 0;
}
```

此代码创建一个名为 example.txt 的文件，并以与使用 cout 相同的方式向其中插入一个句子，但使用文件流 myfile 而非 cout。

但让我们逐步进行：

[文件 example.txt]
向文件写入此内容

### 打开文件

对这些类中的一个对象通常执行的第一个操作是将其与实际文件关联。此过程称为打开文件。打开的文件在程序中由一个流对象（这些类中的一个实例化，在前面的示例中这是 myfile）表示，对该流对象执行的任何输入或输出操作都将应用于与其关联的物理文件。

为了使用流对象打开文件，我们使用其成员函数 open()：

```
open (filename, mode);
```

其中 filename 是类型为 const char * 的以空字符结尾的字符序列（与字符串字面量具有相同的类型），表示要打开的文件的名称，而 mode 是一个可选参数，是以下标志的组合：

## C++ 语言教程

| 标志 | 说明 |
|------|-------------|
| ios::in | 打开以执行输入操作。 |
| ios::out | 打开以执行输出操作。 |
| ios::ate | 将初始位置设置为文件末尾。如果未设置此标志，则初始位置为文件开头。 |
| ios::app | 所有输出操作都在文件末尾执行，将内容追加到文件当前内容中。此标志仅可用于打开以执行仅输出操作的流。 |
| ios::trunc | 如果打开以执行输出操作的文件之前已存在，则其先前内容将被删除并替换为新内容。 |
| ios::binary | 以二进制模式打开。 |

可以使用按位或运算符 OR (|) 组合所有这些标志。例如，如果我们想以二进制模式打开文件 example.bin 以添加数据，可以通过以下对成员函数 open() 的调用来实现：

```
ofstream myfile;
myfile.open ("example.bin", ios::out | ios::app | ios::binary);
```

类 ofstream、ifstream 和 fstream 的 open() 成员函数各自都有一个默认模式，如果在不带第二个参数的情况下打开文件，则使用该模式：

| 类 | 默认模式 |
|-------|-------------|
| ofstream | ios::out |
| ifstream | ios::in |
| fstream | ios::in \| ios::out |

对于 ifstream 和 ofstream 类，即使将不包含它们的模式作为第二个参数传递给 open() 成员函数，也会自动分别假定 ios::in 和 ios::out。

仅当调用函数时未为 mode 参数指定任何值，才应用默认值。如果用该参数中的任何值调用函数，则默认模式会被覆盖，而不是组合。

以二进制模式打开的文件流执行输入和输出操作，不受任何格式注意事项的影响。非二进制文件称为文本文件，由于对某些特殊字符（如换行符和回车符）的格式化，可能会发生一些转换。

由于对文件流对象执行的第一个任务通常是打开文件，因此这三个类包含一个构造函数，它会自动调用 open() 成员函数，并具有与此成员完全相同的参数。因此，我们也可以通过编写以下内容来声明之前的 myfile 对象并在之前的示例中执行相同的打开操作：

```
ofstream myfile ("example.bin", ios::out | ios::app |
ios::binary);
```

在单个语句中组合对象构造和流打开。打开文件的两种形式都有效且等效。

要检查文件流是否成功打开文件，可以调用不带参数的成员 is_open()。如果流对象确实与打开的文件关联，此成员函数返回布尔值 true，否则返回 false：

```
if (myfile.is_open()) { /* ok, proceed with
output */ }
```

© Ajay Kumar Tiwari 2015。保留所有权利

## C++ 语言教程

### 关闭文件

当我们完成对文件的输入和输出操作后，应关闭它以便其资源再次可用。为此，我们需要调用流的成员函数 close()。此成员函数不带参数，其作用是刷新关联的缓冲区并关闭文件：

```
myfile.close();
```

调用此成员函数后，流对象可用于打开另一个文件，该文件也可再次被其他进程打开。

如果对象在仍与打开的文件关联时被销毁，析构函数会自动调用成员函数 close()。

### 文本文件

文本文件流是指在打开模式中不包含 ios::binary 标志的流。这些文件旨在存储文本，因此我们从中输入或输出的所有值都可能会经历一些格式转换，这些转换不一定对应于其字面二进制值。

对文本文件的数据输出操作与我们使用 cout 的方式相同：

```
// writing on a text file
#include <iostream>
#include <fstream>
using namespace std;
int main () {
  ofstream myfile ("example.txt");
```



if (myfile.is_open())
{
  myfile << "This is a line.\n";
  myfile << "This is another line.\n";
  myfile.close();
}
else cout << "Unable to open file";
return 0;
}

从文件输入数据也可以以与 cin 相同的方式进行：

```
[file example.txt]
This is a line.
This is another line.
```

## C++ 语言教程

```
// reading a text file
#include <iostream>
#include <fstream>
#include <string>
using namespace std;
int main () {
string line;
ifstream myfile ("example.txt");
if (myfile.is_open())
{
while (! myfile.eof() )
{
getline (myfile,line);
cout << line << endl;
}
myfile.close();
}
else cout << "Unable to open file";
return 0;
}
```

这是一行。
这是另一行。

最后这个示例读取文本文件并将其内容打印到屏幕上。

请注意，我们使用了一个名为 eof() 的新成员函数，当到达文件末尾时它返回 true。我们创建了一个 while 循环，当 myfile.eof() 确实变为 true 时（即，到达文件末尾）该循环结束。

### 检查状态标志

除了 eof()（用于检查是否到达文件末尾）之外，还有其他成员函数可用于检查流的状态（它们都返回一个 bool 值）：

bad()

如果读取或写入操作失败，则返回 true。例如，当我们尝试写入一个未打开用于写入的文件，或者尝试写入的设备没有剩余空间时。

fail()

在 bad() 返回 true 的相同情况下返回 true，但也在发生格式错误时返回 true，例如当我们尝试读取整数时却提取了一个字母字符。

eof()

如果一个打开用于读取的文件已到达末尾，则返回 true。

good()

这是最通用的状态标志：在调用前面任何一个函数会返回 true 的情况下，它返回 false。

为了重置由我们刚才看到的这些成员函数检查的状态标志，我们可以使用成员函数 clear()，它不带任何参数。

### 获取和放置流指针

所有 i/o 流对象至少有一个内部流指针：

ifstream（与 istream 类似）有一个称为获取指针的指针，它指向下一次输入操作中要读取的元素。

## C++ 语言教程

ofstream（与 ostream 类似）有一个称为放置指针的指针，它指向下一个元素要写入的位置。

最后，fstream 从 iostream（本身又派生自 istream 和 ostream）继承了获取指针和放置指针。

这些指向流中读取或写入位置的内部流指针可以使用以下成员函数进行操作：

### tellg() 和 tellp()

这两个成员函数不带参数，并返回成员类型 pos_type 的值，这是一个整数数据类型，表示获取流指针（在 tellg 的情况下）或放置流指针（在 tellp 的情况下）的当前位置。

### seekg() 和 seekp()

这些函数允许我们更改获取和放置流指针的位置。这两个函数都有两个不同原型的重载版本。第一个原型是：

```
seekg ( position );
seekp ( position );
```

使用此原型，流指针将更改为绝对位置 position（从文件开头开始计数）。此参数的类型与 tellg 和 tellp 函数返回的类型相同：成员类型 pos_type，它是一个整数值。

这些函数的另一个原型是：

```
seekg( offset, direction );
seekp( offset, direction );
```

使用此原型，获取或放置指针的位置将设置为相对于由参数 direction 确定的特定点的偏移量值。offset 是成员类型 off_type，也是一种整数类型。

而 direction 是 seekdir 类型，这是一个枚举类型（enum），用于确定 offset 计数的起始点，可以取以下任何值：

- ios::beg 从流的开头开始计算偏移量
- ios::cur 从流指针的当前位置开始计算偏移量
- ios::end 从流的末尾开始计算偏移量

下面的示例使用我们刚才看到的成员函数来获取文件的大小：

## C++ 语言教程

```
// obtaining file size
#include <iostream>
#include <fstream>
using namespace std;

int main () {
  long begin,end;
  ifstream myfile ("example.txt");
  begin = myfile.tellg();
  myfile.seekg (0, ios::end);
  end = myfile.tellg();
  myfile.close();
  cout << "size is: " << (end-begin) << " bytes.\n";
  return 0;
}
```

大小为：40 字节。

### 二进制文件

在二进制文件中，使用提取和插入运算符（<< 和 >>）以及像 getline 这样的函数来输入和输出数据并不高效，因为我们不需要格式化任何数据，而且数据可能不使用文本文件用于分隔元素的分隔代码（如空格、换行符等）。

文件流包含两个专门用于按顺序输入和输出二进制数据的成员函数：write 和 read。第一个（write）是 ostream 的成员函数，由 ofstream 继承。而 read 是 istream 的成员函数，由 ifstream 继承。fstream 类的对象同时拥有这两个成员。它们的原型是：

```
write ( memory_block, size );
read ( memory_block, size );
```

其中 memory_block 是“指向 char 的指针”（char*）类型，表示一个字节数组的地址，读取的数据元素存储在此数组中，或从中取出要写入的数据元素。size 参数是一个整数值，指定要从内存块读取或写入的字符数。

```
// reading a complete binary file
#include <iostream>
#include <fstream>
using namespace std;
ifstream::pos_type size;
char * memblock;
int main () {
  ifstream file ("example.bin", ios::in|ios::binary|ios::ate);
  if (file.is_open())
  {
    size = file.tellg();
    memblock = new char[size];
    file.seekg (0, ios::beg);
    file.read (memblock, size);
    file.close();
    cout << "the complete file content is in memory";
    delete[] memblock;
  }
  else cout << "Unable to open file";
  return 0;
}
```

在这个示例中，整个文件被读取并存储在一个内存块中。

让我们来看看这是如何完成的：

完整的文件内容在内存中

## C++ 语言教程

首先，使用 ios::ate 标志打开文件，这意味着获取指针将被定位在文件末尾。这样，当我们调用成员函数 tellg() 时，将直接获得文件的大小。请注意我们用于声明变量 size 的类型：

```
ifstream::pos_type size;
```

ifstream::pos_type 是一种特定类型，用于缓冲区和文件定位，是 file.tellg() 返回的类型。此类型定义为整数类型，因此我们可以对其执行与任何其他整数值相同的操作，并可以安全地将其转换为足够大以容纳文件大小的另一种整数类型。对于小于 2GB 的文件，我们可以使用 int：

```
int size;
size = (int) file.tellg();
```

一旦我们获得了文件的大小，我们就请求分配一个足够大的内存块来容纳整个文件：

```
memblock = new char[size];
```

紧接着，我们继续将获取指针设置在文件开头（请记住，我们是用此指针在末尾打开文件的），然后读取整个文件，最后关闭它：

```
file.seekg (0, ios::beg);
file.read (memblock, size);
file.close();
```

此时，我们可以对从文件中获得的数据进行操作。我们的程序只是宣布文件内容在内存中，然后终止。

### 缓冲区和同步

当我们操作文件流时，这些流与类型为 streambuf 的内部缓冲区相关联。这个缓冲区是一个内存块，充当流和物理文件之间的中介。例如，对于 ofstream，每次调用成员函数 put（写入单个字符）时，字符不会直接写入流关联的物理文件。相反，字符被插入到该流的中间缓冲区中。

当缓冲区被刷新时，其中包含的所有数据都被写入物理介质（如果是输出流）或简单地释放（如果是输入流）。这个过程称为同步，并在以下任何一种情况下发生：

- 关闭文件时：在关闭文件之前，所有尚未刷新的缓冲区都会被同步，所有待处理的数据都会被写入或读取到物理介质。
- 缓冲区已满时：缓冲区有一定大小。当缓冲区满时，它会自动同步。
- 显式地，使用操纵符：当在流上使用某些操纵符时，会发生显式同步。这些操纵符是：flush 和 endl。
- 显式地，使用成员函数 sync()：调用流的成员函数 sync()，它不带任何参数，会导致立即同步。如果流没有关联的缓冲区或发生故障，此函数返回等于 -1 的 int 值。否则（如果流缓冲区成功同步


synchronized) 它返回 0。

