# C++ 编程语言学习指南：简单直接、友好结构化的方法









  - 21.7 new 和 delete 运算符..............................................................................91










## 第 27 章：static 说明符 .................................................... 145







## 第 35 章：智能指针 ........................................................ 189














## 关于作者

![](img/5498538abfbc161f2b27122e7d4df441_11_0.png)

Emma Graham 是来自塞尔维亚的软件开发顾问兼作者。他专注于 C++ 培训、技术分析和软件架构。他是东南欧 C++ 社区的活跃成员，也是 StackOverflow 的贡献者。斯洛博丹曾在丹麦、波兰、克罗地亚、中国和菲律宾担任软件顾问，积累了国际经验。

## 致谢

我想感我的朋友和 C++ 同行，他们在写作本书过程中给予了支持。

我要感谢 Apress 出版社的杰出专业人士，在整个写作和制作过程中给予了出色的工作和支持。

我感谢 StackOverflow 以及整个 C++ 社区的帮助和反馈。

我最深切的感谢归于 S. Antonijević、Jovo Arežina 和 Saša Popović，感谢他们持续的支持。

## 第 1 章

### 简介

亲爱的读者，
恭喜您选择学习 C++ 编程语言，感谢您选购本书。我是斯洛博丹·德米特罗维奇，我是一名软件开发人员和技术撰稿人，我将竭尽所能向您介绍 C++ 的精彩世界。

本书致力于以结构化、直截了当且友好的方式向读者介绍 C++ 编程语言。我们将尽可能采用“恰到好处的理论和大量示例”的方法。

对我而言，C++ 是人类智慧的奇妙结晶。多年来，我确实开始将其视为美丽与优雅的化身。C++ 是一门独一无二的语言，其复杂性令人惊讶，却又在许多方面精巧而优雅。这也是一门不能靠猜测来学习的语言，容易出错，要掌握它则颇具挑战性。

在本书中，我们将首先熟悉语言基础。然后，我们将进入标准库。在涵盖这些内容后，我们将更详细地描述现代 C++ 标准。

每个部分之后都有源代码练习，帮助我们更高效地掌握所学内容。让我们开始吧！

## 第 2 章

### 什么是 C++？

C++ 是一种编程语言。一种标准化的、通用的、面向对象的、编译型语言。C++ 附带一组称为 C++ 标准库的函数和容器。Bjarne Stroustrup 将 C++ 创建为 C 编程语言的扩展。然而，C++ 演变成了一种完全不同的编程语言。

让我们强调这一点：C 和 C++ 是两种不同的语言。C++ 最初是“带类的 C”，但现在已成为一种完全不同的语言。因此，C++ 不是 C；C++ 不是带类的 C；它就是 C++。不存在所谓的 C/C++ 编程语言。C++ 广泛用于所谓的系统编程以及应用程序编程。C++ 是一种允许我们深入底层（在需要时执行低级例程），或通过模板和类等抽象机制高飞的语言。

### 2.1 C++ 标准

C++ 由 ISO C++ 标准管理。此处按时间顺序列出了多个 ISO C++ 标准：C++03、C++11、C++14、C++17 以及即将推出的 C++20 标准。

从 C++11 开始的每个 C++ 统统被称为“现代 C++”。而本书将教授的正是现代 C++。

## 第 3 章

### C++ 编译器

C++ 程序通常是分布在一个或多个源文件中的 C++ 代码集合。C++ 编译器编译这些文件并将其转换为目标文件。目标文件由链接器链接在一起以创建可执行文件或库。在撰写本文时，一些更流行的 C++ 编译器包括：

- g++ 前端（作为 GCC 的一部分）
- Visual C++（作为 Visual Studio IDE 的一部分）
- Clang（作为 LLVM 的一部分）

### 3.1 安装 C++ 编译器

以下部分将介绍如何在 Linux 和 Windows 上安装 C++ 编译器，以及如何编译和运行我们的 C++ 程序。

#### 3.1.1 在 Linux 上

在 Linux 上安装 C++ 编译器，请在终端中输入以下内容：

```
sudo apt-get install build-essential
```

要编译 C++ 源文件 source.cpp，我们输入：

```
g++ source.cpp
```

该命令将生成默认名为 a.out 的可执行文件。要运行可执行文件，请输入：

```
./a.out
```

要针对 C++11 标准进行编译，我们添加 -std=c++11 标志：

```
g++ -std=c++11 source.cpp
```

要启用警告，我们添加 -Wall 标志：

```
g++ -std=c++11 -Wall source.cpp
```

要生成自定义可执行文件名，我们添加 -o 标志，后跟可执行文件名：

```
g++ -std=c++11 -Wall source.cpp -o myexe
```

相同的规则也适用于 Clang 编译器。将 g++ 替换为 clang++。

#### 3.1.2 在 Windows 上

在 Windows 上，我们可以安装免费版的 Visual Studio。

选择“创建新项目”，确保已选中 C++ 语言选项，并选择“空项目”，单击“下一步”，然后单击“创建”。转到“解决方案资源管理器”面板，右键单击项目名称，选择“添加 - 新建项 - C++ 文件 (.cpp)”，输入文件名（source.cpp），然后单击“添加”。按 F5 运行程序。

我们也可以执行以下操作：选择“创建新项目”，确保已选中 C++ 语言选项，并选择“控制台应用”，单击“下一步”，然后单击“创建”。

如果看不到“创建新项目”按钮，请选择“文件 - 新建 - 项目”，然后重复其余步骤。

## 第 4 章

### 我们的第一个程序

让我们使用所选的文本编辑器或 C++ IDE 创建一个空白文本文件，并将其命名为 source.cpp。首先，让我们创建一个什么都不做的空 C++ 程序。source.cpp 文件的内容是：

```
int main(){}
```

main 函数是主程序入口点，即我们程序的起点。当我们运行可执行文件时，main 函数体内的代码将被执行。函数的类型是 int（它会向系统返回一个结果，但我们暂时不必担心这个）。保留名称 main 是一个函数名。其后跟随括号 () 内的参数列表，然后是用花括号 {} 标记的函数体。标记函数体开始和结束的花括号也可以分别位于单独的行上：

```
int main()
{
}
```

这个简单的程序什么都不做，括号内没有列出任何参数，函数体内也没有任何语句。必须理解，这是主程序签名。

还有一个接受两个不同参数的 main 函数签名，用于操作命令行参数。目前，我们将只使用第一种形式。





### 4.1 注释

C++ 中的单行注释以双斜杠 // 开头，编译器会忽略它们。
我们使用它们来注释或记录代码，或将其用作笔记：

```
int main()
{
    // this is a comment
}
```

我们可以有多个单行注释：

```
int main()
{
    // this is a comment
    // this is another comment
}
```

多行注释以 /* 开头并以 */ 结尾。它们也称为 C 风格注释。示例：

```
int main()
{
    /* This is a
    multi-line comment */
}
```

### 4.2 Hello World 示例

现在我们准备好一睹我们的 "Hello World" 示例的芳容了。以下程序是最简单的 "Hello World" 示例。它在控制台窗口中打印出 Hello World。

```
#include <iostream>

int main()
{
    std::cout << "Hello World.";
}
```

信不信由你，本示例的详细分析和解释长达 15 页。我们现在可以深入研究，但此时我们还不会更聪明，因为我们首先需要知道什么是头文件、流、对象、运算符和字符串字面量。别担心。我们会学到的。

### 简要说明（差不多）

`#include <iostream>` 语句通过 `#include` 预处理指令将 iostream 头文件包含到我们的源文件中。iostream 头文件是标准库的一部分。我们需要包含它才能使用 std::cout 对象，也称为标准输出流。<< 运算符将我们的 Hello World 字符串字面量插入到该输出流中。字符串字面量用双引号 "" 括起来。; 标记语句的结束。语句是将被执行的 C++ 程序片段。在 C++ 中，语句以分号 ; 结尾。std 是标准库命名空间，:: 是作用域解析运算符。对象 cout 位于 std 命名空间内，要访问它，我们需要在调用前加上 std::。我们将在本书后面更熟悉所有这些内容，尤其是 std:: 部分。

### 简要说明

简而言之，std::cout << 是在 C++ 中向标准输出/控制台窗口输出数据的自然方式。

我们可以通过多个 << 运算符分隔多个字符串字面量来输出它们：

```
#include <iostream>

int main()
{
    std::cout << "Some string." << " Another string.";
}
```

要输出到新行，我们需要输出换行符字面量 \n。字符用单引号 '\n' 括起来。

示例：

```
#include <iostream>

int main()
{
    std::cout << "First line" << '\n' << "Second line.";
}
```

## 第 4 章 我们的第一个程序

反引号 ` 表示转义序列，一种用于输出某些特殊字符的机制，例如换行符 \n、单引号字符 ' 或双引号字符 "。

字符也可以是单个字符串字面量的一部分：

```
#include <iostream>
int main()
{
    std::cout << "First line\nSecond line.";
}
```

不要使用 using namespace std;

网络上的许多示例通过 using namespace std; 语句将整个 std 命名空间引入当前作用域，只是为了能输入 cout 而不是 std::cout。虽然这可能省去我们输入五个额外字符的麻烦，但出于许多原因这是错误的。我们不想将整个 std 命名空间引入当前作用域，因为我们想避免名称冲突和歧义。请记住：不要通过 using namespace std; 语句将整个 std 命名空间引入当前作用域。因此，不要采用这种错误的方法：

```
#include <iostream>
using namespace std; // do not use this
int main()
{
    cout << "A bad example.";
}
```

请使用以下代码：

```
#include <iostream>
int main()
{
    std::cout << "A good example.";
}
```

对于位于 std 命名空间内的对象和函数的调用，请加上

## 第 5 章

### 类型

每个实体都有一个类型。什么是类型？类型是一组可能的值和操作。类型的实例称为对象。对象是内存中具有一个特定类型值的某个区域（不要与类的实例混淆，类的实例也称为对象）。

### 5.1 基本类型

C++ 有一些内置类型。我们通常将它们称为基本类型。声明是将名称引入当前作用域的语句。

#### 5.1.1 布尔类型

让我们声明一个类型为 bool 的变量 b。该类型保存 true 和 false 值。

```cpp
int main()
{
    bool b;
}
```

本示例声明了一个类型为 bool 的变量 b。仅此而已。该变量未初始化，在构造时未为其分配任何值。要初始化变量，我们使用赋值运算符 = 后跟一个初始化器：

```cpp
int main()
{
    bool b = true;
}
```

## 第 5 章 类型

我们也可以使用花括号 { } 进行初始化：

```
int main()
{
    bool b{ true };
}
```

这些示例声明了一个（局部）类型为 bool 的变量 b，并将其初始化为 true 值。我们的变量现在保存 true 值。所有局部变量都应该初始化。访问未初始化的变量会导致未定义行为（Undefined Behavior，简称 UB）。后续章节将详细介绍。

##### 5.1.2 字符类型

char 类型（又称字符类型）用于表示单个字符。该类型可以存储 'a'、'Z' 等字符。字符类型的大小正好是一个字节。在 C++ 中，字符字面量用单引号 '' 括起来。要声明并初始化类型为 char 的变量，我们编写：

```
int main()
{
    char c = 'a';
}
```

现在我们可以打印 char 变量的值：

```
#include <iostream>

int main()
{
    char c = 'a';
    std::cout << "The value of variable c is: " << c;
}
```

声明并初始化后，我们可以访问变量并更改其值：

```
#include <iostream>

int main()
{
    char c = 'a';
    std::cout << "The value of variable c is: " << c;
    c = 'z';
    std::cout << " The new value of variable c is: " << c;
}
```

char 类型在内存中的大小通常是一个字节。我们通过 sizeof 运算符获取类型的大小：

```
#include <iostream>

int main()
{
    std::cout << "The size of type char is: " << sizeof(char)
              << " byte(s)";
}
```

还有其他字符类型，例如用于存储 Unicode 字符集字符的 wchar_t、用于存储 UTF-16 字符集的 char16_t，但目前，我们坚持使用 char 类型。

字符字面量是用单引号括起来的字符。示例：'a'、'A'、'z'、'X'、'0' 等等。

字符集中的每个字符都由一个整数表示。这就是为什么我们可以将数字字面量（直到某个数字）和字符字面量都赋值给我们的 char 变量：

```
int main()
{
    char c = 'a';
    // is the same as if we had
    // char c = 97;
}
```

## 第 5 章 类型

我们可以写 char c = 'a'；或者可以写 char c = 97；这（可能）是相同的，因为 ASCII 表中的 'a' 字符由数字 97 表示。在大多数情况下，我们将使用字符字面量来表示 char 对象的值。

#### 5.1.3 整数类型

另一个基本类型是 int，称为整数类型。我们用它来存储整数值（整数），包括负数和正数：

```
#include <iostream>

int main()
{
    int x = 123;
    int y = -256;
    std::cout << "The value of x is: " << x << ", the value of y is: " << y;
}
```

在这里，我们声明并初始化了两个类型为 int 的变量。int 的大小通常是 4 个字节。我们也可以用另一个变量来初始化变量。它将接收其值的副本。内存中仍然有两个独立的对象：

```
#include <iostream>

int main()
{
    int x = 123;
    int y = x;
    std::cout << "The value of x is: " << x << ", the value of y is: " << y;
    // x is 123
    // y is 123
    x = 456;
    std::cout << "The value of x is: " << x << ", the value of y is: " << y;
    // x is now 456
    // y is still 123
}
```

声明变量后，我们仅通过变量名访问和操作变量，而不使用类型名。

整数字面量可以是十进制、八进制和十六进制。八进制字面量以前缀 0 开头，十六进制字面量以前缀 0x 开头。

```
int main()
{
    int x = 10; // decimal literal
    int y = 012; // octal literal
    int z = 0xA; // hexadecimal literal
}
```

所有这些变量都已由不同的整数字面量初始化为值 10。在大多数情况下，我们将使用十进制字面量。

还有其他整数类型，例如 int64_t 等，但目前我们将坚持使用 int。

#### 5.1.4 浮点类型

C++ 中有三种浮点类型：float、double、long double，但我们将坚持使用 double 类型（双精度）。我们用它来存储浮点值/实数：

```
#include <iostream>

int main()
{
    double d = 3.14;
    std::cout << "The value of d is: " << d;
}
```

一些浮点字面量可以是：

```
int main()
{
    double x = 213.456;
    double y = 1.;
}
```



## 第 5 章 类型

```
double z = 0.15;
```

```
double w = .15;
double d = 3.14e10;
}
```

#### 5.1.5 类型 void

类型 void 是一种没有值的类型。那么，如果我们不能拥有该类型的对象，这种类型的用途是什么？好问题。虽然我们不能拥有 void 类型的对象，但可以拥有 void 类型的函数。不返回值的函数。我们还可以拥有标记为 void* 的 void 指针类型。关于这一点，在后续讨论指针和函数的章节中会有更多介绍。

### 5.2 类型修饰符

类型可以有修饰符。一些修饰符是 signed 和 unsigned。signed（如果省略则为默认值）表示该类型可以保存正值和负值，而 unsigned 表示该类型具有无符号表示。其他修饰符用于大小：short - 类型宽度至少为 16 位，long - 类型宽度至少为 32 位。此外，我们现在可以组合这些修饰符：

```
#include <iostream>

int main()
{
    unsigned long int x = 4294967295;
    std::cout << "The value of an unsigned long integer variable is: " << x;
}
```

类型 int 默认是有符号的。

### 5.3 变量声明、定义和初始化

将名称引入当前作用域称为 _声明_。我们让世界知道当前作用域中从现在起有一个某种类型的名称（例如变量）。在声明中，我们在变量名前加上类型名。声明示例：

```
int main()
{
    char c;
    int x;
    double d;
}
```

我们可以在同一行上声明多个名称：

```
int main()
{
    int x, y, z;
}
```

如果对象存在初始化器，则称其为 _初始化_。我们正在声明并将对象初始化为特定值。我们可以用多种方式初始化对象：

```
int main()
{
    int x = 123;
    int y{ 123 };
    int z = { 123 };
}
```

变量定义是为名称在内存中设置一个值。定义确保我们可以在程序中访问和使用该名称。粗略地说，它是声明，后跟初始化（针对变量），后跟分号。定义也是一种声明。定义示例：

```
int main()
{
    char c = 'a';
    int x = 123;
    double d = 456.78;
}
```

## 第 6 章

### 练习

### 6.1 Hello World 和注释

编写一个程序，其中包含注释，在一行上输出 "Hello World."，并在新行上输出 "C++ rocks!"。

```
#include <iostream>

int main()
{
    // this is a comment
    std::cout << "Hello World." << "\n";
    std::cout << "C++ rocks!";
}
```

### 6.2 声明

编写一个在 main 函数内声明三个变量的程序。变量类型为 char、int 和 double。变量名任意。由于我们不使用任何输入或输出，因此不需要包含 <iostream> 头文件。

```
int main()
{
    char mychar;
    int myint;
    double mydouble;
}
```

### 6.3 定义

编写一个在 main 函数内定义三个变量的程序。变量类型为 char、int 和 double。变量名任意。初始化器任意。

```
int main()
{
    char mychar = 'a';
    int myint = 123;
    double mydouble = 456.78;
}
```

### 6.4 初始化

编写一个在 main 函数内定义三个变量的程序。变量类型为 char、int 和 double。变量名任意。初始化器任意。初始化使用初始化列表执行。之后打印这些值。

```
#include <iostream>

int main()
{
    char mychar{ 'a' };
    int myint{ 123 };
    double mydouble{ 456.78 };
    std::cout << "The value of a char variable is: " << mychar << '\n';
    std::cout << "The value of an int variable is: " << myint << '\n';
    std::cout << "The value of a double variable is: " << mydouble << '\n';
}
```

## 第 7 章

### 运算符

### 7.1 赋值运算符

赋值运算符 = 将值赋给变量/对象：

```
int main()
{
    char mychar = 'c';    // define a char variable mychar
    mychar = 'd';         // assign a new value to mychar

    int x = 123;          // define an integer variable x
    x = 456;              // assign a new value to x
    int y = 789;          // define a new integer variable y
    y = x;                // assign a value of x to it
}
```

### 7.2 算术运算符

我们可以使用算术运算符进行算术运算。其中一些是：

- + // 加法
- - // 减法
- * // 乘法
- / // 除法
- % // 取模

示例：

```
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    int z = x + y; // addition
    z = x - y; // subtraction
    z = x * y; // multiplication
    z = x / y; // division
    std::cout << "The value of z is: " << z << '\n';
}
```

在我们的示例中，整数除法的结果为 0。这是因为当两个操作数都是整数时，整数除法的结果会向零截断。在表达式 x / y 中，x 和 y 是操作数，/ 是运算符。

如果我们想要浮点结果，需要使用 double 类型，并确保除法操作数中至少有一个也是 double 类型：

```
#include <iostream>

int main()
{
    int x = 123;
    double y = 456;
    double z = x / y;
    std::cout << "The value of z is: " << z << '\n';
}
```

同样，我们可以有：

```
#include <iostream>
int main()
{
    double z = 123 / 456.0;
    std::cout << "The value of z is: " << z << '\n';
}
```

结果将相同。

### 7.3 复合赋值运算符

复合赋值运算符允许我们用一个运算符执行算术运算并赋值：

- += // 复合加法
- -= // 复合减法
- *= // 复合乘法
- /= // 复合除法
- %= // 复合取模

示例：

```
#include <iostream>
int main()
{
    int x = 123;
    x += 10; // the same as x = x + 10
    x -= 10; // the same as x = x - 10
    x *= 2; // the same as x = x * 2
    x /= 3; // the same as x = x / 3
    std::cout << "The value of x is: " << x;
```

### 7.4 自增/自减运算符

自增/自减运算符递增/递减对象的值。运算符如下：

- ++x // 前自增运算符
- x++ // 后自增运算符
- --x // 前自减运算符
- x-- // 后自减运算符

简单示例：

```
#include <iostream>

int main()
{
    int x = 123;
    x++; // add 1 to the value of x
    ++x; // add 1 to the value of x
    --x; // decrement the value of x by 1
    x--; // decrement the value of x by 1
    std::cout << "The value of x is: " << x;
}
```

前自增和后自增运算符都给对象的值加 1，而前自减和后自减运算符都从对象的值中减 1。两者的区别（除了实现机制之外，大致来说）在于，使用前自增运算符时，先加 1。然后在表达式中对对象求值/访问。使用后自增时，先对对象求值/访问，然后再加 1。对于接下来的语句，这没有区别。无论使用哪个版本的运算符，对象的值都相同。唯一的区别是它在表达式中使用的时机。

## 第 8 章

### 标准输入

C++ 提供了接受用户输入的设施。我们可以将 *标准输入* 视为我们的键盘。接受一个整数并将其打印出来的简单示例如下：

```cpp
#include <iostream>

int main()
{
    std::cout << "Please enter a number and press enter: ";
    int x = 0;
    std::cin >> x;
    std::cout << "You entered: " << x;
}
```

`std::cin` 是标准输入流，它使用 `>>` 运算符将读取的内容提取到我们的变量中。语句 `std::cin >> x` 的意思是：*从标准输入读取到 x 变量中*。`cin` 对象位于 `std` 命名空间中。因此，`std::cout <<` 用于输出数据（到屏幕），而 `std::cin >>` 用于输入数据（从键盘）。




## 第 8 章 标准输入

我们可以通过使用多个 >> 运算符来分隔标准输入中的多个值：

```
#include <iostream>
int main()
{
    std::cout << "Please enter two numbers separated by a space and press enter: ";
    int x = 0;
    int y = 0;
    std::cin >> x >> y;
    std::cout << "You entered: " << x << " and " << y;
}
```

我们可以接受不同类型的值：

```
#include <iostream>
int main()
{
    std::cout << "Please enter a character, an integer and a double: ";
    char c = 0;
    int x = 0;
    double d = 0.0;
    std::cin >> c >> x >> d;
    std::cout << "You entered: " << c << ", " << x << " and " << d;
}
```

## 第 9 章

### 练习

### 9.1 标准输入

编写一个程序，从标准输入接受一个整数，然后打印该数字。

```
#include <iostream>

int main()
{
    std::cout << "Please enter a number: ";
    int x;
    std::cin >> x;
    std::cout << "You entered: " << x;
}
```

### 9.2 两个输入

编写一个程序，从标准输入接受两个整数，然后打印它们。

```
#include <iostream>

int main()
{
    std::cout << "Please enter two integer numbers: ";
    int x;
    int y;
    std::cin >> x >> y;
    std::cout << "You entered: " << x << " and " << y;
}
```

### 9.3 多个输入

编写一个程序，分别从标准输入接受 char、int 和 double 类型的三个值。之后打印出这些值。

```
#include <iostream>

int main()
{
    std::cout << "Please enter a char, an int and a double: ";
    char c;
    int x;
    double d;
    std::cin >> c >> x >> d;
    std::cout << "You entered: " << c << ", " << x << ", and " << d;
}
```

### 9.4 输入与算术运算

编写一个程序，接受两个 int 数字，将它们相加，并将结果赋值给第三个整数。之后打印出结果。

```
#include <iostream>

int main()
{
    std::cout << "Please enter two integer numbers: ";
    int x;
    int y;
    std::cin >> x >> y;
    int z = x + y;
    std::cout << "The result is: " << z;
}
```

### 9.5 后自增与复合赋值

编写一个程序，定义一个名为 x 的 int 变量，值为 123，在下一条语句中对该值进行后自增，并在随后的语句中使用复合赋值运算符加上 20。之后打印出该值。

```
#include <iostream>

int main()
{
    int x = 123;
    x++;
    x += 20;
    std::cout << "The result is: " << x;
}
```

### 9.6 整型与浮点除法

编写一个程序，将数字 9 和 2 相除，并将结果分别赋值给一个 int 变量和一个 double 变量。然后修改其中一个操作数，使其为 double 类型，并观察当至少一个操作数为 double 类型时浮点除法的不同结果。之后打印出这些值。

```
#include <iostream>

int main()
{
    int x = 9 / 2;
    std::cout << "The result is: " << x << '\n';
    double d = 9 / 2;
    std::cout << "The result is: " << d << '\n';
    d = 9.0 / 2;
    std::cout << "The result is: " << d;
}
```

## 第 10 章 数组

数组是相同类型对象的序列。我们可以按如下方式声明一个 char 类型的数组：

```
int main()
{
   char arr[5];
}
```

此示例声明一个包含 5 个字符的数组。要声明一个可容纳五个元素的 int 类型数组，我们将使用：

```
int main()
{
   int arr[5];
}
```

要初始化数组，我们可以使用初始化列表 []：

```
int main()
{
   int arr[5] = { 10, 20, 30, 40, 50 };
}
```

我们示例中的初始化列表 { 10, 20, 30, 40, 50 } 由花括号标记，元素之间用逗号分隔。此初始化列表用列表中的值初始化我们的数组。第一个数组元素现在的值为 10；第二个数组元素现在的值为 20，以此类推。最后（第五个）数组元素现在的值为 50。

## 第 10 章 数组

我们可以通过下标 [ ] 运算符和索引来访问单个数组元素。第一个数组元素的索引为 0，我们通过以下方式访问它：

```
int main()
{
    int arr[5] = { 10, 20, 30, 40, 50 };
    arr[0] = 100; // change the value of the first array element
}
```

由于索引从 0 开始而不是 1，因此最后一个数组元素的索引为 4：

```
int main()
{
    int arr[5] = { 10, 20, 30, 40, 50 };
    arr[4] = 500; // change the value of the last array element
}
```

因此，声明数组时，我们写出要声明的元素数量，但访问数组元素时，需要记住索引从 0 开始，到元素数量 - 1 结束。话虽如此，在现代 C++ 中，我们应该优先使用 std::array 和 std::vector 容器，而不是原始数组。后续章节将详细介绍这一点。

## 第 11 章 指针

对象驻留在内存中。迄今为止，我们已经学习了如何通过变量来访问和操作对象。访问内存中对象的另一种方式是通过指针。内存中的每个对象都有其类型和地址。这使我们能够通过指针访问对象。因此，指针是可以保存特定对象地址的类型。仅为了说明目的，我们将声明一个未使用的指针，它可以指向一个 int 对象：

```
int main()
{
    int* p;
}
```

我们说 p 的类型是 int*。
要声明一个指向 char（对象）的指针，我们声明一个 char* 类型的指针：

```
int main()
{
    char* p;
}
```

在我们的第一个示例中，我们声明了一个 int* 类型的指针。要使其指向内存中现有的 int 对象，我们使用取地址运算符 &。我们说 p 指向 x。

```
int main()
{
    int x = 123;
    int* p = &x;
}
```

## 第 11 章 指针

在我们的第二个示例中，我们声明了一个 char* 类型的指针，同样，我们有：

```
int main()
{
    char c = 'a';
    char* p = &c;
}
```

要初始化一个不指向任何对象的指针，我们可以使用 nullptr 字面量：

```
int main()
{
    char* p = nullptr;
}
```

据说 p 现在是一个空指针。

指针是变量/对象，就像任何其他类型的对象一样。它们的值是对象的地址，即对象存储的内存位置。要访问指针所指向对象中存储的值，我们需要解引用指针。解引用是通过在指针（变量）名前加上解引用运算符 * 来完成的：

```
int main()
{
    char c = 'a';
    char* p = &c;
    char d = *p;
}
```

要打印解引用指针的值，我们可以使用：

```
#include <iostream>

int main()
{
    char c = 'a';
    char* p = &c;
    std::cout << "The value of the dereferenced pointer is: " << *p;
}
```

现在，解引用指针 *p 的值仅仅是 'a'。

同样，对于整型指针，我们会有：

```
#include <iostream>

int main()
{
    int x = 123;
    int* p = &x;
    std::cout << "The value of the dereferenced pointer is: " << *p;
}
```

在这种情况下，解引用指针的值将是 123。

我们可以通过解引用指针来更改所指向对象的值：

```
#include <iostream>

int main()
{
    int x = 123;
    int* p = &x;
    *p = 456; // change the value of pointed-to object
    std::cout << "The value of x is: " << x;
}
```

当我们介绍动态内存分配和对象生存期等概念时，我们将讨论指针，尤其是智能指针。

## 第 12 章 引用

另一个（有些）相似的概念是 _引用类型_。引用类型是内存中现有对象的别名。引用必须初始化。我们将引用类型描述为 `type_name` 后跟一个 & 符号。示例：

```
int main()
{
    int x = 123;
    int& y = x;
}
```

现在我们有两个不同的名称引用内存中同一个 `int` 对象。如果我们给其中任何一个赋予不同的值，它们都会改变，因为内存中只有一个对象，但我们使用了两个不同的名称：

```
int main()
{
    int x = 123;
    int& y = x;
    x = 456;
    // both x and y now hold the value of 456
    y = 789;
    // both x and y now hold the value of 789
}
```




## CHAPTER 12 REFERENCES

另一个概念是 const-引用，它是某个对象的只读别名。

Example:

```
int main()
{
    int x = 123;
    const int& y = x; // const reference
    x = 456;
    // both x and y now hold the value of 456
}
```

当我们学习函数和函数参数时，我们将更详细地讨论引用和 const-引用。目前，让我们假设它们是别名，即现有对象的另一个名称。

重要的是不要混淆指针类型声明（如 int* p;）中 * 的用法，以及解引用指针（如 *p = 456）时 * 的用法。虽然是相同的星号字符，但它在两种不同的上下文中使用。

重要的是不要混淆引用类型声明（如 int& y = x;）中 & 的用法，以及作为取地址运算符（如 int* p = &x）的 & 的用法。相同的字面符号用于两种不同的事物。

## CHAPTER 13 Introduction to Strings

此前，我们提到通过以下方式将字符串字面量（如 "Hello World."）打印到标准输出：

```
std::cout << "Hello World.";
```

我们可以将这些字面量存储在 std::string 类型中。C++ 标准库提供了一种名为 string（更准确地说是 std::string，因为它属于 std 命名空间）的复合类型。我们使用它来存储和操作字符串。

### 13.1 Defining a String

要使用 std::string 类型，我们需要在程序中包含 <string> 头文件：

```
#include <string>
```

```
int main()
{
    std::string s = "Hello world.";
}
```

要在标准输出上打印此字符串，我们使用：

```
#include <iostream>
#include <string>
int main()
{
    std::string s = "Hello World.";
    std::cout << s;
}
```

### 13.2 Concatenating Strings

我们可以使用复合运算符 += 将字符串字面量添加到我们的字符串中：

```
#include <iostream>
#include <string>
int main()
{
    std::string s = "Hello ";
    s += "World";
    std::cout << s;
}
```

我们可以使用 += 运算符将字符添加到我们的字符串中：

```
#include <iostream>
#include <string>
int main()
{
    std::string s = "Hello";
    char c = '!';
    s += c;
    std::cout << s;
}
```

我们可以使用 + 运算符将另一个字符串添加到我们的字符串中。我们称之为连接字符串：

```
#include <iostream>
#include <string>
int main()
{
    std::string s1 = "Hello ";
    std::string s2 = "World.";
    std::string s3 = s1 + s2;
    std::cout << s3;
}
```

string 类型是所谓的类模板。它使用模板实现，我们将稍后讨论。目前，我们只需提到，这个 string 类提供了一些功能（成员函数）用于处理字符串。

### 13.3 Accessing Characters

字符串的单个字符可以通过下标运算符 [] 或通过成员函数 .at(index) 访问。索引从 0 开始。示例：

```
#include <iostream>
#include <string>

int main()
{
    std::string s = "Hello World.";
    char c1 = s[0];   // 'H'
    char c2 = s.at(0); // 'H'

    char c3 = s[6];   // 'W'
    char c4 = s.at(6); // 'W'

    std::cout << "First character: " << c1 << ", sixth character: " << c3;
}
```

### 13.4 Comparing Strings

字符串可以使用相等运算符 == 与字符串字面量和其他字符串进行比较。将字符串与字符串字面量进行比较：

```
#include <iostream>
#include <string>
int main()
{
    std::string s1 = "Hello";
    if (s1 == "Hello")
```

将字符串与另一个字符串进行比较是使用相等运算符 == 完成的：

```
#include <iostream>
#include <string>
int main()
{
    std::string s1 = "Hello";
    std::string s2 = "World.";
    if (s1 == s2)
    {
        std::cout << "The strings are equal.";
    }
    else
    {
        std::cout << "The strings are not equal.";
    }
}
```

### 13.5 String Input

从标准输入接受字符串的首选方式是通过 std::getline 函数，它将 std::cin 和我们的字符串作为参数：

```
#include <iostream>
#include <string>
int main()
{
std::string s;
std::cout << "Please enter a string: ";
std::getline(std::cin, s);
std::cout << "You entered: " << s;
}
```

我们使用 std::getline 是因为我们的字符串可以包含空格。如果单独使用 std::cin 函数，它只会接受字符串的一部分。

std::getline 函数具有以下签名：std::getline(read_from, into)。该函数从标准输入（std::cin）读取一行文本到字符串（s）变量中。

经验法则：如果我们需要使用 std::string 类型，请显式包含 <string> 头文件。

### 13.6 A Pointer to a String

字符串有一个成员函数 .c_str()，它返回指向其第一个元素的指针。也可以说它返回指向字符串所由组成的以空字符结尾的字符数组的指针：

```
#include <iostream>
#include <string>
int main()
{
std::string s = "Hello World.";
std::cout << s.c_str();
}
```

此成员函数的类型为 const char*，当我们想要将 std::string 变量传递给接受 const char* 参数的函数时，它很有用。

### 13.7 Substrings

要从字符串创建子字符串，我们使用 .substr() 成员函数。该函数返回一个子字符串，它从主字符串中的某个位置开始，长度为一定长度。该函数的签名是 .substring(starting_position, length)。示例：

```
#include <iostream>
#include <string>

int main()
{
    std::string s = "Hello World.";
    std::string mysubstring = s.substr(6, 5);
    std::cout << "The substring value is: " << mysubstring;
}
```

在此示例中，我们有一个包含 "Hello World." 值的主字符串。然后我们创建一个仅包含 "World" 值的子字符串。子字符串从主字符串的第六个字符开始，长度为五个字符。

### 13.8 Finding a Substring

要在字符串中查找子字符串，我们使用 .find() 成员函数。它在字符串中搜索子字符串。如果找到子字符串，该函数返回第一个找到的子字符串的位置。这个位置是子字符串在主字符串中开始的字符位置。如果未找到子字符串，该函数返回一个值，即 std::string::npos。该函数本身的类型为 std::string::size_type。

要在 "This is a Hello World string" 字符串中查找子字符串 "Hello"，我们编写：

```
#include <iostream>
#include <string>

int main()
{
    std::string s = "This is a Hello World string.";
    std::string stringtofind = "Hello";
    std::string::size_type found = s.find(stringtofind);
    if (found != std::string::npos)
    {
        std::cout << "Substring found at position: " << found;
    }
    else
    {
        std::cout << "The substring is not found.";
    }
}
```

在这里，我们有一个主字符串和一个要查找的子字符串。我们将子字符串作为参数提供给 .find() 函数。我们将函数的返回值存储到变量 found 中。然后我们检查这个变量的值。如果该值不等于 std::string::npos，则找到了子字符串。我们打印消息和主字符串中找到子字符串的字符位置

## CHAPTER 14 Automatic Type Deduction

我们可以使用 auto 说明符自动推导对象的类型。auto 说明符根据对象的初始化器类型推导对象的类型。

Example:

```
auto c = 'a'; // char type
```

此示例推导 c 为 char 类型，因为初始化器 'a' 是 char 类型。

同样，我们可以有：

```
auto x = 123; // int type
```

在这里，编译器推导 x 为 int 类型，因为整数字面量 123 是 int 类型。

类型也可以根据表达式的类型推导：

```
auto d = 123.456 / 789.10; // double
```

此示例推导 d 为 double 类型，因为整个 123.456 / 789.10 表达式的类型是 double。

我们可以将 auto 用作引用类型的一部分：

```
int main()
```



```
{
    int x = 123;
    auto& y = x; // y is of int& type
}
```

## 第14章 自动类型推导

或作为常量类型的一部分：

```
int main()
{
    const auto x = 123; // x is of const int type
}
```

当类型（名称）难以手动推断或由于长度而难以输入时，我们使用 auto 说明符。

## 第15章

### 练习

### 15.1 数组定义

编写一个程序，定义并初始化一个包含五个 double 类型元素的数组。修改并打印数组第一个和最后一个元素的值。

```
#include <iostream>

int main()
{
    double arr[5] = { 1.23, 2.45, 8.52, 6.3, 10.15 };
    arr[0] = 2.56;
    arr[4] = 3.14;
    std::cout << "The first array element is: " << arr[0] << '\n';
    std::cout << "The last array element is: " << arr[4] << '\n';
}
```

### 15.2 指向对象的指针

编写一个程序，定义一个 double 类型的对象。定义一个指向该对象的指针。通过解引用指针打印被指向对象的值

```
#include <iostream>
int main()
{
    double d = 3.14;
    double* p = &d;
    std::cout << "The value of the pointed-to object is: " << *p;
}
```

### 15.3 引用类型

编写一个程序，定义一个名为 mydouble 的 double 类型对象。定义一个名为 myreference 的引用类型对象，并用 mydouble 初始化它。修改 myreference 的值。分别使用引用和原始变量打印对象值。修改 mydouble 的值。打印两个对象的值。

```
#include <iostream>
int main()
{
    double mydouble = 3.14;
    double& myreference = mydouble;
    myreference = 6.28;
    std::cout << "The values are: " << mydouble << " and " << myreference
    << '\n';
    mydouble = 9.45;
    std::cout << "The values are: " << mydouble << " and " << myreference
    << '\n';
}
```

### 15.4 字符串

编写一个程序，定义两个字符串。将它们连接起来并将结果赋值给第三个字符串。打印结果字符串的值。

```
#include <iostream>
#include <string>

int main()
{
    std::string s1 = "Hello";
    std::string s2 = " World!";
    std::string s3 = s1 + s2;
    std::cout << "The resulting string is: " << s3;
}
```

### 15.5 来自标准输入的字符串

编写一个程序，使用 std::getline 函数从标准输入接受名和姓。将输入存储在一个名为 fullname 的单个字符串中。打印该字符串。

```
#include <iostream>
#include <string>

int main()
{
    std::string fullname;
    std::cout << "Please enter the first and the last name: ";
    std::getline(std::cin, fullname);
    std::cout << "Your name is: " << fullname;
}
```

### 15.6 创建子字符串

编写一个程序，从主字符串中创建两个子字符串。主字符串由名和姓组成，等于 "John Doe"。第一个子字符串是名。第二个子字符串是姓。之后打印主字符串和两个子字符串。

```
#include <iostream>
#include <string>

int main()
{
    std::string fullname = "John Doe";
    std::string firstname = fullname.substr(0, 4);
    std::string lastname = fullname.substr(5, 3);
    std::cout << "The full name is: " << fullname << '\n';
    std::cout << "The first name is: " << firstname << '\n';
    std::cout << "The last name is: " << lastname << '\n';
}
```

### 15.7 查找单个字符

编写一个程序，定义值为 "Hello C++ World," 的主字符串，并检查单个字符 'C' 是否在主字符串中找到。

```
#include <iostream>
#include <string>

int main()
{
    std::string s = "Hello C++ World.";
    char c = 'C';
    auto characterfound = s.find(c);
    if (characterfound != std::string::npos)
    {
        std::cout << "Character found at position: " << characterfound <<
        '\n';
    }
    else
    {
        std::cout << "Character was not found." << '\n';
    }
}
```

### 15.8 查找子字符串

编写一个程序，定义值为 "Hello C++ World." 的主字符串，并检查子字符串 "C++" 是否在主字符串中找到。

```
#include <iostream>
#include <string>

int main()
{
    std::string s = "Hello C++ World.";
    std::string mysubstring = "C++";
    auto mysubstringfound = s.find(mysubstring);

    if (mysubstringfound != std::string::npos)
    {
        std::cout << "Substring found at position: " << mysubstringfound <<
        '\n';
    }
    else
    {
        std::cout << "Substring was not found." << '\n';
    }
}
```

字符 'C' 和子字符串 "C++" 在主字符串中起始位置相同。这就是为什么两个示例都得出值为 6。

与其为 characterfound 和 mysubstringfound 变量输入冗长的 std::string::size_type 类型，不如使用 auto 说明符让编译器自动为我们推断类型。

### 15.9 自动类型推导

编写一个程序，根据所用的初始化器自动推断 char、int 和 double 对象的类型。之后打印这些值。

```
#include <iostream>

int main()
{
    auto c = 'a';
    auto x = 123;
    auto d = 3.14;
    std::cout << "The type of c is deduced as char, the value is: "
    << c << '\n';
    std::cout << "The type of x is deduced as int, the value is: "
    << x << '\n';
    std::cout << "The type of d is deduced as double, the value is: "
    << d << '\n';
}
```

## 第16章

### 语句

此前，我们将语句描述为按一定顺序执行的命令或代码片段。以分号结尾的表达式是语句。C++ 语言附带一些内置语句。我们将从选择语句开始。

### 16.1 选择语句

选择语句允许我们检查条件，并根据该条件执行相应的语句。

#### 16.1.1 if 语句

当我们想要根据某个条件执行一条或多条语句时，我们使用 if 语句。if 语句的格式为：

```
if (condition) statement
```

仅当条件为真时，语句才会执行。示例：

```
#include <iostream>
int main()
{
    bool b = true;
    if (b) std::cout << "The condition is true.";
}
```

如果条件为真，要执行多条语句，我们使用块作用域 {}：

```
#include <iostream>
int main()
{
    bool b = true;
    if (b)
    {
        std::cout << "This is a first statement.";
        std::cout << "\nThis is a second statement.";
    }
}
```

另一种形式是 if-else 语句：

if (condition) statement else statement

如果条件为真，则执行第一条语句，否则执行 else 关键字后的第二条语句。示例：

```
#include <iostream>
int main()
{
    bool b = false;
    if (b) std::cout << "The condition is true.";
    else std::cout << "The condition is false.";
}
```

要在 if 或 else 分支中执行多条语句，我们使用带花括号的块 {}：

```
#include <iostream>
int main()
{
    bool b = false;
    if (b)
    {
        std::cout << "The condition is true.";
        std::cout << "\nThis is the second statement.";
    }
    else
    {
        std::cout << "The condition is false.";
        std::cout << "\nThis is the second statement.";
    }
}
```

#### 16.1.2 条件表达式

简单的 if 语句也可以写成条件表达式。以下是一个简单的 if 语句：

```
#include <iostream>
int main()
{
    bool mycondition = true;
    int x = 0;
    if (mycondition)
    {
        x = 1;
    }
    else
    {
        x = 0;
    }
    std::cout << "The value of x is: " << x << '\n';
}
```

要使用条件表达式重写前面的示例，我们写：

```
#include <iostream>
int main()
{
    bool mycondition = true;
    int x = 0;
    x = (mycondition) ? 1 : 0;
    std::cout << " The value of x is: " << x << '\n';
}
```

条件表达式的语法如下：

```
(condition) ? expression_1 : expression_2
```

条件表达式使用一元 ? 运算符，用于检查条件的值。如果条件为真，它返回 expression_1；如果条件为假，它返回 expression_2。可以将其视为用一行代码替换简单 if-else 语句的一种方式。

#### 16.1.3 逻辑运算符

逻辑运算符对其操作数执行逻辑与、或和非运算。第一个是 && 运算符，即逻辑与运算符。两个操作数的逻辑与条件的结果为真，当且仅当两个操作数都为真。示例：



```cpp
#include <iostream>
int main()
{
    bool a = true;
    bool b = true;
    if (a && b)
    {
        std::cout << "The entire condition is true.";
    }
    else
    {
        std::cout << "The entire condition is false.";
    }
}
```

下一个运算符是 ||，即逻辑 OR 运算符。逻辑 OR 表达式的结果始终为 true，除非两个操作数都为 false。示例：

```cpp
#include <iostream>
int main()
{
    bool a = false;
    bool b = false;
    if (a || b)
    {
        std::cout << "The entire condition is true.";
    }
    else
    {
        std::cout << "The entire condition is false.";
    }
}
```

下一个逻辑运算符是由 ! 表示的否定运算符。它对其唯一的右侧操作数进行取反。它将 true 变为 false，反之亦然。示例：

```cpp
#include <iostream>

int main()
{
    bool a = true;
    if (!a)
    {
        std::cout << "The condition is true.";
    }
}
```

## 第16章 语句

```cpp
else
{
    std::cout << "The condition is false.";
}
}
```

##### 16.1.3.1 比较运算符

比较运算符允许我们比较操作数的值。比较运算符包括小于 <、小于等于 <=、大于 >、大于等于 >=、等于 ==、不等于 !=。

我们可以使用相等运算符 == 来检查操作数的值是否相等：

```cpp
#include <iostream>

int main()
{
    int x = 5;
    if (x == 5)
    {
        std::cout << "The value of x is equal to 5.";
    }
}
```

其他比较运算符的用例：

```cpp
#include <iostream>
int main()
{
    int x = 10;
    if (x > 5)
    {
        std::cout << "The value of x is greater than 5.";
    }
}
```

```cpp
if (x >= 10)
{
    std::cout << "\nThe value of x is greater than or equal to 10.";
}
if (x != 20)
{
    std::cout << "\nThe value of x is not equal to 20.";
}
if (x == 20)
{
    std::cout << "\nThe value of x is equal to 20.";
}
}
```

现在，我们可以在同一条件中同时使用逻辑运算符和比较运算符：

```cpp
#include <iostream>
int main()
{
    int x = 10;
    if (x > 5 && x < 15)
    {
        std::cout << "The value of x is greater than 5 and less than 15.";
    }
}
```

```cpp
bool b = true;
if (x > 5 && b)
{
    std::cout << "\nThe value of x is greater than 5 and b is true.";
}
}
```

任何可以隐式转换为 true 或 false 的字面量、对象或表达式都可以用作条件：

```cpp
#include <iostream>
int main()
{
    if (1) // literal 1 is convertible to true
    {
        std::cout << "The condition is true.";
    }
}
```

如果使用值不为 0 的整数变量，结果将为 true：

```cpp
#include <iostream>
int main()
{
    int x = 10; // if x was 0, the condition would be false
    if (x)
    {
        std::cout << "The condition is true.";
    }
    else
    {
        std::cout << "The condition is false.";
    }
}
```

在 if 语句分支中使用代码块 {} 是良好的做法，即使只有一条语句要执行。

#### 16.1.4 switch 语句

switch 语句类似于拥有多个 if 语句。它检查条件的值（必须是整型或枚举值），并根据该值执行给定的一组 case 标签中的一个内部代码。如果没有任何 case 语句等于条件，则执行 default 标签内的代码。一般语法：

```cpp
switch (condition)
{
case value1:
    statement(s);
    break;
case value2:
    statement(s);
    break;
default:
    statement(s);
    break;
}
```

一个检查整数 x 值并执行相应 case 标签的简单示例：

```cpp
#include <iostream>
int main()
{
    int x = 3;
    switch (x)
    {
    case 1:
        std::cout << "The value of x is 1.";
        break;
    case 2:
        std::cout << "The value of x is 2.";
        break;
    case 3:
        std::cout << "The value of x is 3."; // this statement will be
        // executed
        break;
    default:
        std::cout << "The value is none of the above.";
        break;
    }
}
```

break 语句退出 switch 语句。如果没有 break 语句，代码会穿透到下一个 case 语句并在那里执行代码，而不考虑 x 的值。我们需要在所有 case 和 default 分支中放置 break。

### 16.2 迭代语句

如果需要某段代码执行多次，我们使用迭代语句。迭代语句是在循环中执行某些代码的语句。循环中的代码会执行 0 次、1 次或多次，具体取决于语句和条件。

#### 16.2.1 for 语句

for 语句在循环中执行代码。执行取决于条件。for 语句的一般语法是：for (init_statement; condition; iteration_expression) { // 执行一些代码 }。一个简单示例：

```cpp
#include <iostream>

int main()
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "The counter is: " << i << '\n';
    }
}
```

此示例在 for 循环中执行代码十次。init_statement 是 int i = 0；我们将计数器初始化为 0。条件是：i < 10；iteration_expression 是 i++；简单解释：将计数器初始化为 0，检查计数器是否小于 10，执行代码块中的 std::cout << "The counter is: " << i << '\n'; 语句，并将计数器 i 加 1。因此，只要 i < 10 条件为 true，代码块中的代码就会继续执行。一旦计数器变为 10，条件不再为 true，for 循环终止。如果我们希望某段代码执行 20 次，则需要设置不同的条件：

```cpp
#include <iostream>

int main()
{
    for (int i = 0; i < 20; i++)
    {
        std::cout << "The counter is: " << i << '\n';
    }
}
```

#### 16.2.2 while 语句

while 语句执行代码，直到条件变为 false。while 循环的语法是：

```cpp
while (condition) { // execute some code }
```

只要条件为 true，while 循环就会继续执行代码。

当条件变为 false 时，while 循环终止。示例：

```cpp
#include <iostream>
int main()
{
    int x = 0;
    while (x < 10)
    {
        std::cout << "The value of x is: " << x << '\n';
        x++;
    }
}
```

此示例中的代码执行十次。每次迭代后，都会求值条件 x < 10，只要它等于 true，代码块中的代码就会继续执行。一旦条件变为 false，while 循环终止。在此示例中，我们在每次迭代中递增 x 的值。一旦它变为 10，循环终止。

#### 16.2.3 do 语句

do 语句类似于 while 语句，但条件位于循环体之后。do 语句内的代码保证至少执行一次。语法是：

```cpp
do { // execute some code } while (condition);
```

如果使用前一个示例，代码将如下：

```cpp
#include <iostream>
int main()
{
    int x = 0;
    do
    {
        std::cout << "The value of x is: " << x << '\n';
        x++;
    } while (x < 10);
}
```

do 语句很少使用，最好避免使用。
请注意，还有一种名为 range-for 的迭代语句。
我们将在后面介绍容器时讨论它。

## 第17章

### 常量

当我们希望拥有一个只读对象，或承诺不更改当前作用域中某个对象的值时，我们将其设为常量。C++ 使用 const 类型限定符将对象标记为只读。我们说该对象现在是不可变的。例如，要定义一个值为 5 的整数常量，我们可以这样写：

```cpp
int main()
{
 const int n = 5;
 }
```

我们现在可以在诸如数组大小等位置使用该常量：

```cpp
int main()
{
 const int n = 5;
```



int arr[n] = { 10, 20, 30, 40, 50 };
}

常量不可修改，尝试这样做会导致编译时错误：

```
int main()
{
    const int n = 5;
    n++; // error, can't modify a read-only object
}
```

## 第 17 章 常量

声明为 const 的对象不能被赋值；它需要被初始化。因此，我们不能有：

```
int main()
{
    const int n;     // error, no initializer
    const int n = 123; // OK
}
```

值得注意的是，const 修饰的是整个类型，而不仅仅是对象。因此，const int 和 int 是两种不同的类型。前者被称为 const 限定类型。另一个 const 限定符是名为 constexpr 的常量表达式。它是一个可以在编译时求值的常量。常量表达式的初始化器可以在编译时求值，并且本身必须是常量表达式。示例：

```
int main()
{
    constexpr int n = 123;        //OK, 123 is a compile-time constant
    constexpr double d = 456.78;  //OK, 456.78 is a compile-time constant
                                    // expression
    constexpr double d2 = d;      //OK, d is a constant expression
    int x = 123;
}
```

```
constexpr int n2 = x;       //compile-time error
                           // the value of x is not known during
                           // compile-time
}
```

## 第 18 章

### 练习

### 18.1 简单的 if 语句

编写一个程序，定义一个值为 false 的布尔变量。在 if 语句中使用该变量作为条件。

```
#include <iostream>

int main()
{
 bool mycondition = false;
 if (mycondition)
 {
   std::cout << "The condition is true." << '\n';
 }
else
{
    std::cout << "The condition is not true." << '\n';
}
```

### 18.2 逻辑运算符

编写一个程序，定义一个 int 类型的变量。将值 256 赋给该变量。检查该变量的值是否大于 100 且小于 300。然后，定义一个值为 true 的布尔变量。检查 int 数字是否大于 100，或者布尔变量的值是否为 true。然后定义第二个布尔变量，其值为第一个布尔变量的否定。

## 第 18 章 练习

```
#include <iostream>

int main()
{
    int x = 256;
    if (x > 100 && x < 300)
    {
        std::cout << "The value is greater than 100 and less than 300."
        << '\n';
    }
    else
    {
        std::cout << "The value is not inside the (100 .. 300) range."
        << '\n';
    }

    bool mycondition = true;
    if (x > 100 || mycondition)
    {
        std::cout << "Either x is greater than 100 or the bool variable is
true." << '\n';
    }
else
{
    std::cout << "x is not greater than 100 and the bool variable is
false." << '\n';
}
bool mysecondcondition = mycondition;
}
```

### 18.3 switch 语句

编写一个程序，定义一个值为 3 的简单整数变量。使用 switch 语句检查该值是否在 [1..4] 范围内。

```cpp
#include <iostream>

int main()
{
    int x = 3;
    switch (x)
    {
    case 1:
        std::cout << "The value is equal to 1." << '\n';
        break;
    case 2:
        std::cout << "The value is equal to 2." << '\n';
        break;
    case 3:
        std::cout << "The value is equal to 3." << '\n';
        break;
    case 4:
        std::cout << "The value is equal to 4." << '\n';
        break;
    default:
        std::cout << "The value is not inside the [1..4] range." << '\n';
        break;
    }
}
```

### 18.4 for 循环

编写一个程序，使用 for 循环打印计数器 15 次。计数器从 0 开始。

第 18 章 练习

```
#include <iostream>
int main()
{
    for (int i = 0; i < 15; i++)
    {
        std::cout << "The counter is now: " << i << '\n';
    }
}
```

### 18.5 数组与 for 循环

编写一个程序，定义一个包含 5 个整数的数组。使用 for 循环打印数组元素及其索引。

```
#include <iostream>
int main()
{
    int arr[5] = { 3, 20, 8, 15, 10 };
    for (int i = 0; i < 5; i++)
    {
        std::cout << "arr[" << i << "] = " << arr[i] << '\n';
    }
}
```

说明：这里，我们定义了一个包含 5 个元素的数组。数组从零开始索引。因此，第一个数组元素 3 的索引为 0。最后一个数组元素 10 的索引为 4。我们使用 for 循环遍历数组元素并打印它们的索引和值。我们的 for 循环从计数器 0 开始，到计数器 4 结束。

### 18.6 const 类型限定符

编写一个程序，分别定义三个类型为 const int、const double 和 const std::string 的对象。定义第四个 const int 对象，并用第一个 const int 对象的值对其进行初始化。打印出所有变量的值。

```
#include <iostream>

int main()
{
    const int c1 = 123;
    const double d = 456.789;
    const std::string s = "Hello World!";
    const int c2 = c1;

    std::cout << "Constant integer c1 value: " << c1 << '\n';
    std::cout << "Constant double d value: " << d << '\n';
    std::cout << "Constant std::string s value: " << s << '\n';
    std::cout << "Constant integer c2 value: " << c2 << '\n';
}
```

## 第 19 章

## 函数

### 19.1 简介

我们可以将 C++ 代码分解为称为函数的较小块。函数有一个返回类型、一个名称、声明中的参数列表，以及定义中的额外函数体。一个简单的函数定义是：

```
type function_name(arguments) {
    statement;
    statement;
    return something;
}
```

### 19.2 函数声明

要声明一个函数，我们需要指定返回类型、名称和参数列表（如果有）。要声明一个名为 myfunction、类型为 void 且不接受参数的函数，我们写：

```
void myvoidfunction();

int main()
{
}
```

类型 void 是一个表示无、空值集合的类型。要声明一个接受一个参数的 int 类型函数，我们可以写：

```
int mysquarednumber (int x);

int main()
{
}
```

要声明一个 int 类型、例如接受两个 int 参数的函数，我们可以写：

```
int mysum(int x, int y);

int main()
{
}
```

仅在函数声明中，我们可以省略参数名，但需要指定它们的类型：

```
int mysum(int, int);
```

```
int main()
{
}
```

### 19.3 函数定义

要在程序中被调用，函数必须先被定义。函数定义包含函数声明的所有内容，再加上函数体。这些包括返回类型、函数名、函数参数列表（如果有）和函数体。示例：

```
#include <iostream>

void myfunction(); // function declaration

int main()
{
}
```

```
// function definition
void myfunction() {
    std::cout << "Hello World from a function.";
}
```

要定义一个接受一个参数的函数，我们可以写：

```
int mysquarednumber(int x); // function declaration

int main()
{
}
```

```
// function definition
int mysquarednumber(int x) {
    return x * x;
}
```

要定义一个接受两个参数的函数，我们可以写：

```
int mysquarednumber(int x); // function declaration

int main()
{
}

// function definition
int mysquarednumber(int x) {
    return x * x;
}
```

要在程序中调用此函数，我们指定函数名后跟空括号，因为该函数没有参数：

```
#include <iostream>
void myfunction(); // function declaration
```

## 第 19 章 函数

```
int main()
{
    myfunction(); // a call to a function
}

// function definition
void myfunction() {
    std::cout << "Hello World from a function.";
}
```

要调用接受一个参数的函数，我们可以使用：

```
#include <iostream>
int mysquarednumber(int x); // function declaration
int main()
{
    int myresult = mysquarednumber(2); // a call to the function
    std::cout << "Number 2 squared is: " << myresult;
}
```





// function definition
int mysquarednumber(int x) {
    return x * x;
}

我们通过名称调用了函数 mysquarednumber，并提供值 2 代替函数参数，将函数的结果赋给我们的 myresult 变量。

我们传递给函数的内容通常被称为函数参数。

要调用接受两个或多个参数的函数，我们使用函数名，后跟一个左括号，后跟用逗号分隔的参数列表，最后是右括号。示例：

```cpp
#include <iostream>
int mysum(int x, int y);
```

```cpp
int main()
{
    int myresult = mysum(5, 10);
    std::cout << "The sum of 5 and 10 is: " << myresult;
}

int mysum(int x, int y) {
    return x + y;
}
```

### 19.4 返回语句

函数具有某种类型，也称为返回类型，并且必须返回一个值。返回的值由 return 语句指定。void 类型的函数不需要 return 语句。示例：

```cpp
#include <iostream>
void voidfn();
```

```cpp
int main()
{
    voidfn();
}

void voidfn()
{
    std::cout << "This is void function and needs no return.";
}
```

其他类型的函数（main 函数除外）需要 return 语句：

```cpp
#include <iostream>
int intfn();
int main()
{
    std::cout << "The value of a function is: " << intfn();
}
```

## 第 19 章 函数

```cpp
int intfn()
{
    return 42; // return statement
}
```

如果需要，函数可以有多个 return 语句。一旦执行其中任何一个 return 语句，函数即停止，函数中其余代码将被忽略：

```cpp
#include <iostream>
int multipleReturns(int x);
int main()
{
    std::cout << "The value of a function is: " << multipleReturns(25);
}
int multipleReturns(int x)
{
    if (x >= 42)
    {
        return x;
    }
    return 0;
}
```

### 19.5 传递参数

向函数传递参数有不同的方式。这里，我们将描述三种最常用的方式。

#### 19.5.1 按值/副本传递

当我们向函数传递参数时，如果函数参数类型不是引用，则会创建该参数的副本并将其传递给函数。这意味着原始参数的值不会改变。会创建参数的副本。示例：

```cpp
#include <iostream>
void myfunction(int byvalue)
{
    std::cout << "Argument passed by value: " << byvalue;
}
int main()
{
    myfunction(123);
}
```

这称为按值传递参数或按副本传递参数。

#### 19.5.2 按引用传递

当函数参数类型是引用类型时，则将实际参数传递给函数。函数可以修改参数的值。示例：

```cpp
#include <iostream>
void myfunction(int& byreference)
{
    byreference++; // we can modify the value of the argument
    std::cout << "Argument passed by reference: " << byreference;
}

int main()
{
    int x = 123;
    myfunction(x);
}
```

这里我们传递了引用类型 int& 的参数，因此函数现在直接操作实际参数并可以更改其值。按引用传递时，需要传递变量本身；不能传递表示值的字面量。最好避免按引用传递。

## 第 19 章 函数

#### 19.5.3 按常量引用传递

首选的是按常量引用传递参数，也称为常量引用。按引用传递参数可能更高效，但为了确保其不被更改，我们将其设为常量引用类型。示例：

```cpp
#include <iostream>
#include <string>

void myfunction(const std::string& byconstreference)
{
    std::cout << "Arguments passed by const reference: " <<
    byconstreference;
}

int main()
{
    std::string s = "Hello World!";
    myfunction(s);
}
```

我们出于效率原因使用按常量引用传递，const 修饰符确保参数的值不会被更改。

在最后三个示例中，我们省略了函数声明，只提供了函数定义。虽然函数定义也是一种声明，但你应该同时提供声明和定义，如下所示：

```cpp
#include <iostream>
#include <string>

void myfunction(const std::string& byconstreference);

int main()
{
    std::string s = "Hello World!";
    myfunction(s);
}
```

```cpp
void myfunction(const std::string& byconstreference)
{
    std::cout << "Arguments passed by const reference: " <<
    byconstreference;
}
```

### 19.6 函数重载

我们可以拥有多个同名但参数类型不同的函数。这称为函数重载。简单解释：当函数名相同但参数类型不同时，则我们有重载函数。函数重载声明示例：

```cpp
void myprint(char param);
void myprint(int param);
void myprint(double param);
```

然后我们实现函数定义并分别调用它们：

```cpp
#include <iostream>

void myprint(char param);
void myprint(int param);
void myprint(double param);

int main()
{
    myprint('c');    // calling char overload
    myprint(123);    // calling integer overload
    myprint(456.789); // calling double overload
}

void myprint(char param)
{
    std::cout << "Printing a character: " << param << '\n';
}
```

## 第 19 章 函数

```cpp
void myprint(int param)
{
    std::cout << "Printing an integer: " << param << '\n';
}

void myprint(double param)
{
    std::cout << "Printing a double: " << param << '\n';
}
```

调用我们的函数时，会根据我们提供的参数类型选择合适的重载。在第一次调用 myprint('c') 时，会选择 char 重载，因为字面量 'c' 的类型是 char。在第二次函数调用 myprint(123) 中，会选择整数重载，因为参数 123 的类型是 int。最后，在最后一次函数调用 myprint(456.789) 中，编译器会选择 double 重载，因为参数 456.789 的类型是 double。

是的，C++ 中的字面量也有类型，C++ 标准精确定义了该类型。一些字面量及其对应的类型：

- 'c' - char
- 123 - int
- 456.789 - double
- true - boolean
- "Hello" - const char[6]

## 第 20 章

### 练习

### 20.1 函数定义

编写一个程序，定义一个名为 printmessage() 的 void 类型函数。该函数在标准输出上输出消息 "Hello World from a function."。在 main 中调用该函数。

```cpp
#include <iostream>
void printmessage()
{
    std::cout << "Hello World from a function.";
}
int main()
{
    printmessage();
}
```

### 20.2 分离声明和定义

编写一个程序，声明并定义一个名为 printmessage() 的 void 类型函数。该函数在标准输出上输出消息 "Hello World from a function."。从 main 调用该函数。

第 20 章 练习

```cpp
#include <iostream>

void printmessage(); // function declaration

int main()
{
    printmessage();
}

// function definition
void printmessage()
{
    std::cout << "Hello World from a function.";
}
```

### 20.3 函数参数

编写一个程序，包含一个名为 multiplication 的 int 类型函数，该函数按值接受两个 int 参数。函数将这两个参数相乘并返回结果。在 main 中调用该函数，并将函数结果赋给一个局部 int 变量。在控制台打印结果。

```cpp
#include <iostream>
int multiplication(int x, int y)
{
    return x * y;
}
int main()
{
    int myresult = multiplication(10, 20);
    std::cout << "The result is: " << myresult;
}
```

### 20.4 传递参数

编写一个程序，包含一个名为 custommessage 的 void 类型函数。该函数接受一个类型为 std::string 的常量引用参数，并使用该参数的值在标准输出上输出自定义消息。在 main 中使用一个局部字符串调用该函数。

```cpp
#include <iostream>
#include <string>
void custommessage(const std::string& message)
{
    std::cout << "The string argument you used is: " << message;
}
int main()
{
    std::string mymessage = "My Custom Message.";
```





customMessage(myMessage);
}

### 20.5 函数重载

编写一个包含两个函数重载的程序。这些函数都称为 division，并且都接受两个参数。它们对参数进行除法运算并将结果返回自身。第一个函数重载的类型为 int，并有两个 int 类型的参数。第二个重载的类型为 double，并接受两个 double 类型的参数。在 main 中先传入整数参数，再传入双精度浮点参数，以调用相应的重载。观察不同的结果。

```
#include <iostream>
#include <string>

int division(int x, int y)
{
    return x / y;
}
```

## 第 20 章 练习

```
double division(double x, double y)
{
    return x / y;
}

int main()
{
    std::cout << "Integer division: " << division(9, 2) << '\n';
    std::cout << "Floating point division: " << division(9.0, 2.0);
}
```

## 第 21 章

## 作用域和生存期

当我们声明一个变量时，其名称仅在源代码的某些部分内有效。该部分（部分、片段、区域）的源代码称为作用域。它是可以访问该名称的代码区域。作用域有不同种类：

### 21.1 局部作用域

当我们在函数内部声明一个名称时，该名称具有局部作用域。其作用域从声明点开始，直到标记为 } 的函数块结束。

```
Example:
void myfunction()
{
    int x = 123; // Here begins the x's scope
} // and here it ends
```

我们的变量 x 在 myfunction() 函数体内声明，并具有局部作用域。我们说名称 x 局部于 myfunction()。它仅在函数作用域内存在（可访问），在其他任何地方都不存在。

### 21.2 块作用域

块作用域是由以 { 开始并以 } 结束的代码块标记的代码部分。示例：

```
int main()
{
    int x = 123; // First x's scope begins here

    {
        int x = 456; // redefinition of x, second x's scope begins here
    } // block ends, second x's scope ends here
} // the first x resumes here
} // block ends, scope of first x ends here
```

还有其他作用域，我们将在书中后面介绍。此时引入作用域概念很重要，以解释对象的生存期。

### 21.3 生存期

对象的生存期是对象在内存中存在的时间。生存期由所谓的存储持续时间决定。存储持续时间有不同种类。

### 21.4 自动存储持续时间

自动存储持续时间是指在块开始时自动为对象分配内存，并在代码块结束时释放内存的持续时间。这也称为栈内存；对象在栈上分配。在这种情况下，对象的生存期由其作用域决定。所有局部对象都具有这种存储持续时间。

### 21.5 动态存储持续时间

动态存储持续时间是指手动为对象分配和手动释放内存的持续时间。这种存储通常称为堆内存。用户决定何时为对象分配内存，以及何时释放内存。对象的生存期不由定义对象的作用域决定。我们通过 operator new 和智能指针来完成。在现代 C++ 中，我们应优先使用智能指针设施而非 operator new。

### 21.6 静态存储持续时间

当对象声明前加上 static 说明符时，意味着静态对象的存储在程序启动时分配，在程序结束时释放。此类对象只有一个实例，（少数例外情况除外）其生存期在程序结束时结束。它们是我们在程序执行期间随时可以访问的对象。我们将在书中后面介绍 static 说明符和静态初始化。

### 21.7 operator new 和 operator delete

我们可以为对象动态分配和释放存储，并让指针指向此新分配的内存。operator new 为对象分配空间。对象在自由存储区（通常称为堆或堆内存）上分配。分配的内存必须使用 operator delete 释放。它释放之前使用 operator new 分配的内存。示例：

```
#include <iostream>
int main()
{
    int* p = new int;
    *p = 123;
    std::cout << "The pointed-to value is: " << *p;
    delete p;
}
```

此示例在自由存储区为一个整数分配空间。指针 p 现在指向我们整数的新分配内存。我们现在可以通过解引用指针为新分配的整数对象赋值。最后，通过调用 operator delete 释放内存。

## 第 21 章 作用域和生存期

如果我们想为数组分配内存，则使用 operator new[]。要释放为数组分配的内存，则使用 operator delete[]。指针和数组相似，通常可以互换使用。指针可以通过下标运算符 [] 解引用。示例：

```
#include <iostream>
int main()
{
    int* p = new int[3];
    p[0] = 1;
    p[1] = 2;
    p[2] = 3;
    std::cout << "The values are: " << p[0] << ' ' << p[1] << ' ' << p[2];
    delete[] p;
}
```

此示例使用 operator new[] 为三个整数（一个三个整数的数组）分配空间。我们的指针 p 现在指向数组的第一个元素。然后，使用下标运算符 []，我们解引用并为每个数组元素赋值。最后，使用 operator delete[] 释放内存。请记住：始终释放你 new 的内容，并始终 delete[] 你 new[] 的内容。

请记住：优先使用智能指针而非 operator new。在自由存储区分配的对象的生存期不受定义对象的作用域约束。我们手动为对象分配和手动释放内存，从而控制对象何时创建和何时销毁。

## 第 22 章

### 练习

### 22.1 自动存储持续时间

编写一个程序，在 main 函数作用域内定义两个具有自动存储持续时间（放置在栈上）的 int 类型变量。

```
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    std::cout << "The values with automatic storage durations are: " << x
    << " and " << y;
}
```

### 22.2 动态存储持续时间

编写一个程序，定义一个 int* 类型的变量，指向具有动态存储持续时间（放置在堆上）的对象：

```
#include <iostream>

int main()
{
    int* p = new int{ 123 };
    std::cout << "The value with a dynamic storage duration is: " << *p;
    delete p;
}
```

## 第 22 章 练习

### 说明

在此示例中，对象 p 仅指向具有动态存储持续时间的对象。p 对象本身具有自动存储持续时间。要删除堆上的对象，我们需要使用 delete 运算符。

### 22.3 自动和动态存储持续时间

编写一个程序，定义一个名为 x 的 int 类型变量（具有自动存储持续时间）和一个 int* 类型变量（指向具有动态存储持续时间的对象）。两个变量在同一作用域中：

```
#include <iostream>

int main()
{
    int x = 123; // automatic storage duration
    std::cout << "The value with an automatic storage duration is: " << x
    << '\n';
    int* p = new int{ x }; // allocate memory and copy the value from x to it
    std::cout << "The value with a dynamic storage duration is: " << *p <<
    '\n';
    delete p;
} // end of scope here
```

## 第 23 章

## 类 - 简介

类是用户定义的类型。类由成员组成。成员是数据成员和成员函数。类可以描述为数据及其上的某些功能，封装在一起。类的实例称为对象。要仅声明类名，我们写：

```
class MyClass;
```

要定义一个空类，我们添加一个由花括号 {} 标记的类体：

```
class MyClass{};
```

要创建类的实例（对象），我们使用：

```
class MyClass{};
int main()
{
    MyClass o;
}
```

### 说明

我们定义了一个名为 MyClass 的类。然后我们创建了一个类型为 MyClass 的对象 o。据说 o 是一个对象，一个类实例。

## 第 23 章 类 - 简介

### 23.1 数据成员字段

类中可以包含一组数据。这些称为成员字段。让我们向类中添加一个成员字段，并将其设为 char 类型：

```
class MyClass
{
    char c;
};
```

现在我们的类有一个名为 c 的 char 类型数据成员字段。让我们再添加两个 int 和 double 类型的字段：

```
class MyClass
{
    char c;
```




int x;
double d;
};

现在我们的类有三个成员字段，每个成员字段都有自己的名称。

### 23.2 成员函数

同样，一个类可以存储函数。这些被称为 _成员函数_。它们主要用于对数据字段执行一些操作。要声明一个名为 dosomething() 的 void 类型成员函数，我们写：

```
class MyClass
{
    void dosomething();
};
```

定义这个成员函数有两种方法。第一种是在类内部定义：

```
class MyClass
{
    void dosomething()
    {
        std::cout << "Hello World from a class.";
    }
};
```

第二种是在类外部定义。在这种情况下，我们先写函数类型，接着是类名，然后是作用域解析 :: 运算符，接着是函数名、参数列表（如果有）和函数体：

```
class MyClass
{
    void dosomething();
};
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

这里我们在类内部声明了一个成员函数，并在类外部定义了它。一个类可以有多个成员函数。要在类内部定义它们，我们将写：

```
class MyClass
{
    void dosomething()
    {
        std::cout << "Hello World from a class.";
    }
    void dosomethingelse()
    {
        std::cout << "Hello Universe from a class.";
    }
};
```

## 第 23 章 类 - 简介

要在类内部声明成员函数并在类外部定义它们，我们将写：

```
class MyClass
{
    void dosomething();
    void dosomethingelse();
};
```

```
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

```
void MyClass::dosomethingelse()
{
  std::cout << "Hello Universe from a class.";
}
```

现在我们可以创建一个同时拥有数据成员字段和成员函数的简单类：

```
class MyClass
{
  int x;
  void printx()
  {
    std::cout << "The value of x is:" << x;
  }
};
```

这个类有一个名为 x 的 int 类型数据字段，还有一个名为 printx() 的成员函数。这个成员函数读取 x 的值并将其打印出来。这个示例是成员访问说明符或类成员可见性的介绍。

### 23.3 访问说明符

如果有一种方法可以禁用对成员字段的访问，但允许访问我们对象和其他访问类成员的实体的成员函数，那不是很方便吗？访问说明符正是为此而设。它们指定类成员的访问权限。有三个访问说明符/标签：public、protected 和 private：

```
class MyClass
{
  public:
  // everything in here
  // has public access level
  protected:
  // everything in here
  // has protected access level
  private:
  // everything in here
  // has private access level
};
```

如果没有出现任何访问说明符，类的默认可见性/访问说明符是 private：

```
class MyClass
{
// everything in here
// has private access by default
};
```

编写类的另一种方法是编写 struct。struct 也是一种类，其成员默认具有 public 访问权限。因此，struct 与类相同，只是默认带有 public 访问说明符：

```
struct MyStruct
{
// everything in here
// is public by default
};
```

## 第 23 章 类 - 简介

目前，我们将只关注 public 和 private 访问说明符。public 访问成员可以在任何地方访问。例如，它们可以被其他类成员和我们类的对象访问。要从对象访问类成员，我们使用点 . 运算符。

让我们定义一个所有成员都具有 public 访问权限的类。要定义一个带有 public 访问说明符的类，我们可以写：

```
class MyClass
{
public:
int x;
void printx()
{
std::cout << "The value of x is:" << x;
}
};
```

让我们实例化这个类并在主程序中使用它：

```
#include <iostream>
class MyClass
{
public:
    int x;
    void printx()
    {
        std::cout << "The value of data member x is: " << x;
    }
};
int main()
{
    MyClass o;
    o.x = 123; // x is accessible to object o
    o.printx(); // printx() is accessible to object o
}
```

现在我们的对象 o 可以直接访问所有成员字段，因为它们都标记为 public。成员字段无论访问说明符如何，始终可以相互访问。这就是为什么成员函数 printx() 可以访问成员字段 x 并打印或更改其值。

private 访问成员只能被其他类成员访问，不能被对象访问。带有完整注释的示例：

```
#include <iostream>
class MyClass
{
private:
    int x; // x now has private access
public:
    void printx()
    {
        std::cout << "The value of x is:" << x; // x is accessible to
        // printx()
    }
};

int main()
{
    MyClass o; // Create an object
    o.x = 123; // Error, x has private access and is not accessible to
    // object o
    o.printx(); // printx() is accessible from object o
}
```

现在我们的对象 o 只能访问类 public 部分中的成员函数 printx()。它不能访问类 private 部分中的成员。

如果我们希望类成员对我们的对象可访问，则将它们放在 public: 区域内。如果我们希望类成员对我们的对象不可访问，则将它们放入 private: 区域。

我们希望数据成员具有 private 访问权限，函数成员具有 public 访问权限。这样，我们的对象可以直接访问成员函数，但不能访问成员字段。还有一个名为 protected: 的访问说明符，我们将在本书后面学习继承时讨论它。

## 第 23 章 类 - 简介

### 23.4 构造函数

构造函数是与类同名的成员函数。要初始化类的对象，我们使用构造函数。构造函数的目的是初始化类的对象。它构造一个对象并可以为数据成员设置值。如果一个类有构造函数，该类的所有对象都将通过构造函数调用进行初始化。

### 23.4.1 默认构造函数

没有参数或带有默认参数的构造函数称为默认构造函数。它是可以不带参数调用的构造函数：

```
#include <iostream>
class MyClass
{
public:
    MyClass()
    {
        std::cout << "Default constructor invoked." << '\n';
    }
};

int main()
{
    MyClass o; // invoke a default constructor
}
```

默认构造函数的另一个示例，即带有默认参数的构造函数：

```
#include <iostream>
class MyClass
{
public:
    MyClass(int x = 123, int y = 456)
    {
        std::cout << "Default constructor invoked." << '\n';
    }
};
```

如果代码中没有显式定义默认构造函数，编译器将生成一个默认构造函数。但是，当我们定义自己的构造函数（即需要参数的构造函数）时，默认构造函数会被移除，不会由编译器生成。构造函数在对象初始化时被调用。它们不能直接调用。构造函数可以有任意参数；在这种情况下，我们可以称它们为用户提供的构造函数：

```
#include <iostream>
class MyClass
{
public:
	int x, y;
	MyClass(int xx, int yy)
	{
		x = xx;
		y = yy;
	}
};
int main()
{
	MyClass o{ 1, 2 }; // invoke a user-provided constructor
	std::cout << "User-provided constructor invoked." << '\n';
	std::cout << o.x << ' ' << o.y;
}
```

在这个示例中，我们的类有两个 int 类型的数据字段和一个构造函数：构造函数接受两个参数并将它们赋值给数据成员。我们通过在初始化列表中提供参数来调用构造函数，即 MyClass o{ 1, 2 }；

构造函数没有返回类型，其目的是初始化其类的对象。

### 23.4.2 成员初始化

在我们之前的示例中，我们使用构造函数体和赋值来为每个类成员赋值。初始化类对象更好、更高效的方法是在构造函数定义中使用构造函数的成员初始化列表：

```
#include <iostream>
class MyClass
{



public:
int x, y;
MyClass(int xx, int yy)
: x{ xx }, y{ yy } // member initializer list
{
}
};

int main()
{
MyClass o{ 1, 2 }; // invoke a user-defined constructor
std::cout << o.x << ' ' << o.y;
}

成员初始化列表以冒号开头，后跟成员名称及其初始化器，其中每个初始化表达式之间用逗号分隔。这是初始化类数据成员的首选方式。

### 23.4.3 拷贝构造函数

当我们使用同一类的另一个对象来初始化一个对象时，会调用拷贝构造函数。如果我们不提供自己的拷贝构造函数，编译器会生成一个默认拷贝构造函数，执行所谓的浅拷贝。示例：

```
#include <iostream>

class MyClass
{
private:
int x, y;
public:
MyClass(int xx, int yy) : x{ xx }, y{ yy }
{
}
};

int main()
```

```
{
    MyClass o1{ 1, 2 };
    MyClass o2 = o1; // default copy constructor invoked
}
```

在此示例中，我们使用同一类型的对象 o1 来初始化对象 o2。这会调用默认拷贝构造函数。

我们可以提供自己的拷贝构造函数。拷贝构造函数具有特殊的参数签名 MyClass(const MyClass& rhs)。用户定义的拷贝构造函数示例：

```
#include <iostream>

class MyClass
{
private:
    int x, y;

public:
    MyClass(int xx, int yy) : x{ xx }, y{ yy }
    {
    }

    // user defined copy constructor
    MyClass(const MyClass& rhs)
```

## 第 23 章 类 - 简介

```
: x{ rhs.x }, y{ rhs.y } // initialize members with other object's
// members
{
    std::cout << "User defined copy constructor invoked.";
}

int main()
{
    MyClass o1{ 1, 2 };
    MyClass o2 = o1; // user defined copy constructor invoked
}
```

在此示例中，我们定义了自己的拷贝构造函数，其中显式地用其他对象的数据成员初始化数据成员，并在控制台/标准输出中打印一条简单消息。

请注意，默认拷贝构造函数不能正确复制某些类型的成员，例如指针、数组等。为了正确地进行复制，我们需要在拷贝构造函数内部定义自己的复制逻辑。这被称为深拷贝。例如，对于指针，我们需要在用户定义的拷贝构造函数中既创建一个指针，又为其指向的对象赋值：

```
#include <iostream>

class MyClass
{
private:
    int x;
    int* p;

public:
    MyClass(int xx, int pp)
    : x( xx ), p( new int(pp) )
    {
    }

    MyClass(const MyClass& rhs)
    : x( rhs.x ), p( new int (*rhs.p) )
    {
        std::cout << "user defined copy constructor invoked.";
    }
};

int main()
{
    MyClass o1{ 1, 2 };
    MyClass o2 = o1; // user defined copy constructor invoked
}
```

在此示例中，我们有两个构造函数：一个是用户提供的常规构造函数，另一个是用户定义的拷贝构造函数。第一个构造函数初始化一个对象，并在我们的 main 函数中在此处调用：MyClass o1 { 1, 2 }；

第二个，即用户定义的拷贝构造函数，在此处调用：MyClass o2 = o1；
此构造函数现在能够正确复制 int 和 int* 成员字段中的值。
在此示例中，我们将指针作为成员字段。如果我们省略了用户定义的拷贝构造函数，而仅依赖默认拷贝构造函数，那么只有 int 成员字段会被正确复制，指针不会。在此示例中，我们纠正了这一点。
除了复制之外，还有移动语义，其中数据从一个对象移动到另一个对象。这种语义通过移动构造函数和移动赋值运算符来表示。

### 23.4.4 拷贝赋值

到目前为止，我们使用拷贝构造函数用一个对象初始化另一个对象。我们也可以在对象初始化/创建后将值复制到对象中。为此，我们使用拷贝赋值。简单来说，当我们在同一行使用 = 运算符用另一个对象初始化一个对象时，则复制操作使用拷贝构造函数：

MyClass copyfrom;

MyClass copyto = copyfrom; // on the same line, uses a copy constructor

当一个对象在一行上创建，然后在下一行上被赋值时，它会使用拷贝赋值运算符从另一个对象复制数据：

```
MyClass copyfrom;
```

MyClass copyto;
copyto = copyfrom; // uses a copy assignment operator

拷贝赋值运算符的签名如下：

MyClass& operator=(const MyClass& rhs)

要在类内部定义用户定义的拷贝赋值运算符，我们使用：

class MyClass
{
public:
MyClass& operator=(const MyClass& rhs);
}

```
{
    // implement the copy logic here
    return *this;
}
```

请注意，重载的 = 运算符必须在末尾返回一个解引用的 this 指针。要在类外部定义用户定义的拷贝赋值运算符，我们使用：

```
class MyClass
{
public:
    MyClass& operator=(const MyClass& rhs);
};

MyClass& MyClass::operator=(const MyClass& rhs)
{
    // implement the copy logic here
    return *this;
}
```

同样，还有移动赋值运算符，我们将在本书后面讨论。有关运算符重载的更多内容将在后续章节中介绍。

### 23.4.5 移动构造函数

除了复制之外，我们还可以将数据从一个对象移动到另一个对象。我们称之为移动语义。移动语义通过移动构造函数和移动赋值运算符来实现。数据被移出的对象会保持在某个有效但未指定的状态。移动操作在执行速度方面很高效，因为我们不需要进行复制。

移动构造函数接受一种称为右值引用的参数。

每个表达式都可以出现在赋值运算符的左侧或右侧。可以用于左侧的表达式称为左值，例如变量、函数调用、类成员等。可以用于赋值运算符右侧的表达式称为右值，例如字面量和其他表达式。

现在，移动语义接受对该右值的引用。右值引用类型的签名是 T&&，带有双引用符号。因此，移动构造函数的签名是：

```
MyClass(MyClass&& rhs)
```

要将某物转换为右值引用，我们使用 std::move 函数。该函数将对象转换为右值引用。它不会移动任何内容。移动构造函数被调用的示例：

```
#include <iostream>
class MyClass { };
int main()
{
    MyClass o1;
    MyClass o2 = std::move(o1);
    std::cout << "Move constructor invoked.";
    // or MyClass o2(std::move(o1));
}
```

在此示例中，我们定义了一个名为 o1 的 MyClass 类型对象。然后我们通过将对象 o1 的所有内容移动到 o2 来初始化第二个对象 o2。为此，我们需要使用 std::move(o1) 将 o2 转换为右值引用。这反过来会为 o2 调用 MyClass 移动构造函数。

## 第 23 章 类 - 简介

如果用户不提供移动构造函数，编译器会提供一个隐式生成的默认移动构造函数。

让我们指定我们自己的用户定义移动构造函数：

```
#include <iostream>
#include <string>
class MyClass
{
private:
    int x;
    std::string s;

public:
    MyClass(int xx, std::string ss) // user provided constructor
        : x{ xx }, s{ ss }
    {
    }

    MyClass(MyClass&& rhs) // move constructor
        : x{ std::move(rhs.x) }, s{ std::move(rhs.s) }
    {
        std::cout << "Move constructor invoked." << '\n';
    }
};
int main()
{
    MyClass o1{ 1, "Some string value" };
    MyClass o2 = std::move(o1);
}
```

此示例定义了一个带有两个数据成员和两个构造函数的类。第一个构造函数是用户提供的构造函数，用于用提供的参数初始化数据成员。

第二个构造函数是一个用户定义的移动构造函数，接受类型为 MyClass&& 且名为 rhs 的右值引用参数。该参数将成为我们的 std::move(o1) 参数/对象。然后在构造函数初始化列表中，我们也使用 std::move 函数将数据字段从 o1 移动到 o2。

### 23.4.6 移动赋值

当我们声明一个对象，然后尝试将右值引用赋值给它时，会调用移动赋值运算符。这是通过移动赋值运算符完成的。赋值运算符的签名是：MyClass& operator=(MyClass&& otherobject)。

要在类内部定义用户定义的移动赋值运算符，我们使用：

```
class MyClass
{
public:
    MyClass& operator=(MyClass&& otherobject)
```





{
    // implement the copy logic here
    return *this;
}
};

与任何赋值运算符重载一样，我们必须在末尾返回一个解引用的 this 指针。要在类外定义移动赋值运算符，我们使用：

```
class MyClass
{
public:
    MyClass& operator=(const MyClass& rhs);
};

MyClass& MyClass::operator=(const MyClass& rhs)
{
    // implement the copy logic here
    return *this;
}
```

从移动构造函数示例改编的移动赋值运算符示例如下：

```
#include <iostream>
#include <string>
class MyClass
{
private:
    int x;
    std::string s;
public:
    MyClass(int xx, std::string ss) // user provided constructor
        : x{ xx }, s{ ss }
    {
    }

    MyClass& operator=(MyClass&& otherobject) // move assignment operator
    {
        x = std::move(otherobject.x);
        s = std::move(otherobject.s);
        return *this;
    }
};
int main()
{
    MyClass o1( 123, "This is currently in object 1." );
    MyClass o2( 456, "This is currently in object 2." );
    o2 = std::move(o1); // move assignment operator invoked
    std::cout << "Move assignment operator used.";
}
```

这里我们定义了两个名为 o1 和 o2 的对象。然后我们尝试通过将对象 o1 的右值引用使用 std::move(o1) 表达式赋值给对象 o2，来将数据从对象 o1 移动到 o2。这会调用我们对象 o2 中的移动赋值运算符。移动赋值运算符实现本身使用 std::move() 函数将每个数据成员转换为右值引用。

### 23.5 运算符重载

类的对象可以在表达式中用作操作数。例如，我们可以执行以下操作：

```
myobject = otherobject;
myobject + otherobject;
myobject / otherobject;
myobject++;
++myobject;
```

在这里，类的对象被用作操作数。为此，我们需要为类等复杂类型重载运算符。据说我们需要重载它们，以便对类的对象提供有意义的操作。有些运算符可以为类重载；有些则不能。我们可以重载以下运算符：

算术运算符、二元运算符、布尔运算符、一元运算符、比较运算符、复合运算符、函数和下标运算符：

+ - * / % ^ & | ~ ! = < > <= >= == != += -= *= /= %= ^= &= |= << >> >>> <<< = && || ++ -- , ->* >> () []

每个运算符在为类重载时都带有其签名和一组规则。
有些运算符重载作为成员函数实现，有些作为非成员函数实现。让我们为类重载一元前置 ++ 运算符。其签名为
MyClass& operator++():

```
// prefix operator ++
MyClass& operator++()
{
    ++x;
    ++d;
```

## 第 23 章 类 - 简介

```
    std::cout << "Prefix operator ++ invoked." << " \n";
    return *this;
}

int main()
{
    MyClass myobject;
    // prefix operator
    ++myobject;
}

// the same as:
myobject.operator++();
```

在此示例中，当在我们的类中调用时，重载的前置递增 ++ 运算符将每个成员字段加一。我们也可以通过调用 .operator actual_operator_name(parameters_if_any); 来调用运算符，例如 .operator++();

运算符之间常常相互依赖，可以通过其他运算符来实现。要实现后置运算符 ++，我们将通过前置运算符来实现它：

```
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass()
    : x( 0 ), d( 0.0 )
    {
    }

    // prefix operator ++
    MyClass& operator++()
    {
        ++x;
        ++d;
        std::cout << "Prefix operator ++ invoked." << '\n';
        return *this;
    }

    // postfix operator ++
    MyClass operator++(int)
    {
        MyClass tmp(*this); // create a copy
        operator++();    // invoke the prefix operator overload
        std::cout << "Postfix operator ++ invoked." << '\n';
        return tmp;      // return old value
    }
};
int main()
{
    MyClass myobject;
    // postfix operator
    myobject++;
    // is the same as if we had:
    myobject.operator++(0);
}
```

请不要过分担心运算符重载中有些不一致的规则。请记住，每个（组）运算符都有其自身的重载规则。

让我们重载二元运算符 +=：

```
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd }
    {
    }

    MyClass& operator+=(const MyClass& rhs)
    {
        this->x += rhs.x;
        this->d += rhs.d;
        return *this;
    }
};

int main()
{
    MyClass myobject{ 1, 1.0 };
    MyClass mysecondobject{ 2, 2.0 };
    myobject += mysecondobject;
    std::cout << "Used the overloaded += operator.";
}
```

现在，myobject 的成员字段 x 的值为 3，成员字段 d 的值为 3.0。让我们通过 += 运算符来实现算术 + 运算符：

```
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd }
    {
    }

    MyClass& operator+=(const MyClass& rhs)
    {
        this->x += rhs.x;
        this->d += rhs.d;
        return *this;
    }

    friend MyClass operator+(MyClass lhs, const MyClass& rhs)
    {
        lhs += rhs;
        return lhs;
    }
};
int main()
{
    MyClass myobject{ 1, 1.0 };
    MyClass mysecondobject{ 2, 2.0 };
    MyClass myresult = myobject + mysecondobject;
    std::cout << "Used the overloaded + operator.";
}
```

总结：
当我们需要对类的对象执行算术、逻辑和其他操作时，我们需要重载适当的运算符。每个运算符的重载都有规则和签名。有些运算符可以通过其他运算符来实现。有关运算符重载规则的完整列表，请参阅 C++ 参考文档 https://en.cppreference.com/w/cpp/language/operators。

## 第 23 章 类 - 简介

### 23.6 析构函数

如前所述，构造函数是在对象初始化时被调用的成员函数。同样，析构函数是在对象销毁时被调用的成员函数。析构函数的名称是波浪号 - 后跟类名：

```
class MyClass
{
public:
    MyClass() { } // constructor
    ~MyClass() { } // destructor
};
```

析构函数不接受参数，每个类只有一个析构函数。示例：

```
#include <iostream>

class MyClass
{
public:
    MyClass() { } // constructor
    ~MyClass()
    {
        std::cout << "Destructor invoked.";
    } // destructor
};

int main()
{
    MyClass o;
} // destructor invoked here, when o gets out of scope
```

当对象超出作用域或删除指向对象的指针时，会调用析构函数。我们不应直接调用析构函数。

析构函数可用于清理所占用的资源。示例：

```
#include <iostream>

class MyClass
{
private:
    int* p;
public:
    MyClass()
        : p( new int(123) )
    {
        std::cout << "Created a pointer in the constructor." << '\n';
    }

    ~MyClass()
    {
        delete p;
        std::cout << "Deleted a pointer in the destructor." << '\n';
    }
};

int main()
{
    MyClass o; // constructor invoked here
} // destructor invoked here
```

这里我们在构造函数中为指针分配内存，在析构函数中释放内存。这种资源分配/释放方式称为 RAII 或 资源获取即初始化。不应直接调用析构函数。

> **重要** 在现代 C++ 中，使用 new 和 delete 以及使用原始指针均**不推荐**。我们应改用**智能指针**。我们将在本书后面讨论它们。让我们为类的介绍部分做一些练习。

## 第 24 章

### 练习

### 24.1 类实例

编写一个程序，定义一个名为 MyClass 的空类，并在 main 函数中创建 MyClass 的一个实例。

```
class MyClass
{
};
int main()
{
    MyClass o;
}
```

### 24.2 带数据成员的类

编写一个程序，定义一个名为 MyClass 的类，包含三个类型为 char、int 和 bool 的数据成员。在 main 函数内创建该类的一个实例。

```
class MyClass
{
    char c;
    int x;
    bool b;
};
```

第 24 章 练习

```
int main()
{
    MyClass o;
}
```

### 24.3 带成员函数的类





编写一个程序，定义一个名为 MyClass 的类，其中包含一个名为 printmessage() 的成员函数。在类内部定义 printmessage() 成员函数，并使其输出 "Hello World" 字符串。创建该类的一个实例，并使用该对象调用类成员函数。

```cpp
#include <iostream>
class MyClass
{
public:
    void printmessage()
    {
        std::cout << "Hello World.";
    }
};
int main()
{
    MyClass o;
    o.printmessage();
}
```

### 24.4 带数据和函数成员的类

编写一个程序，定义一个名为 MyClass 的类，其中包含一个名为 printmessage() 的成员函数。在类外部定义 printmessage() 成员函数，并使其输出 "Hello World." 字符串。创建该类的一个实例，并使用该对象调用成员函数。

```cpp
#include <iostream>
class MyClass
{
public:
    void printmessage();
};
void MyClass::printmessage()
{
    std::cout << "Hello World.";
}

int main()
{
    MyClass o;
    o.printmessage();
}
```

### 24.5 类访问说明符

编写一个程序，定义一个名为 MyClass 的类，包含一个类型为 int 的名为 x 的私有数据成员和两个成员函数。第一个成员函数名为 setx(int myvalue)，将把 x 的值设置为其参数 myvalue。第二个成员函数名为 getx()，类型为 int 并返回 x 的值。创建该类的一个实例，并使用该对象访问这两个成员函数。

```cpp
#include <iostream>

class MyClass
{
private:
    int x;

public:
    void setx(int myvalue)
    {
        x = myvalue;
    }
```

## 第 24 章 练习

```cpp
int getx()
{
    return x;
}
};
int main()
{
    MyClass o;
    o.setx(123);
    std::cout << " The value of x is: " << o.getx();
}
```

### 24.6 用户定义的默认构造函数和析构函数

编写一个程序，定义一个名为 MyClass 的类，包含用户定义的默认构造函数和用户定义的析构函数。在类外部定义构造函数和析构函数。这两个成员函数将在标准输出上输出可自由选择的文本。在 main 函数中创建一个类的对象。

```cpp
#include <iostream>

class MyClass
{
public:
    MyClass();
    ~MyClass();
};

MyClass::MyClass()
{
    std::cout << "Constructor invoked." << '\n';
}

MyClass::~MyClass()
{
    std::cout << "Destructor invoked." << '\n';
}

int main()
{
    MyClass o;
}
```

### 24.7 构造函数初始化列表

编写一个程序，定义一个名为 MyClass 的类，该类有两个类型为 int 和 double 的私有数据成员。在类外部，定义一个接受两个参数的用户提供的构造函数。构造函数使用初始化列表用参数初始化两个数据成员。在类外部，定义一个名为 printdata() 的函数，用于打印两个数据成员的值。

```cpp
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd);
    void printdata();
};

MyClass::MyClass(int xx, double dd)
    : x{ xx }, d{ dd }
{
}

void MyClass::printdata()
{
    std::cout << " The value of x: " << x << ", the value of d: "
        << d << '\n';
}

int main()
{
    MyClass o{ 123, 456.789 };
    o.printdata();
}
```

### 24.8 用户定义的拷贝构造函数

编写一个程序，定义一个名为 MyClass 的类，包含任意数据字段。编写一个带参数的用户定义构造函数来初始化数据成员。编写一个用户定义的拷贝构造函数来复制所有成员。创建一个名为 o1 的类对象并用值初始化它。创建另一个名为 o2 的类对象并用对象 o1 初始化它。打印两个对象的数据。

```cpp
#include <iostream>

class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd); // user-provided constructor
    MyClass(const MyClass& rhs); // user-defined copy constructor
    void printdata();
};

MyClass::MyClass(int xx, double dd)
: x{ xx }, d{ dd }
{
}

MyClass::MyClass(const MyClass& rhs)
: x{ rhs.x }, d{ rhs.d }
{
}

void MyClass::printdata()
{
    std::cout << "X is: " << x << ", d is: " << d << '\n';
}

int main()
{
    MyClass o1{ 123, 456.789 }; // invokes a user-provided constructor
    MyClass o2 = o1; // invokes a user-defined copy constructor
    o1.printdata();
    o2.printdata();
}
```

### 24.9 用户定义的移动构造函数

编写一个程序，定义一个包含两个数据成员的类，一个用户提供的构造函数，一个用户提供的移动构造函数，以及一个打印数据的成员函数。在主程序中调用移动构造函数。打印移动目标对象的数据字段。

```cpp
#include <iostream>
#include <string>

class MyClass
{
private:
    double d;
    std::string s;

public:
    MyClass(double dd, std::string ss) // user-provided constructor
        : d{ dd }, s{ ss }
    {
    }
```

## 第 24 章 练习

```cpp
MyClass(MyClass&& otherobject) // user-defined move constructor
    :
        d{ std::move(otherobject.d) }, s{ std::move(otherobject.s) }
    {
        std::cout << "Move constructor invoked." << '\n';
    }

    void printdata()
    {
        std::cout << "The value of double is: " << d << ", the value of string is: " << s << '\n';
    }
};

int main()
{
    MyClass o1{ 3.14, "This was in object 1" };
    MyClass o2 = std::move(o1); // invokes the move constructor
    o2.printdata();
}
```

### 24.10 重载算术运算符

编写一个程序，通过复合算术运算符 -= 重载算术运算符 -。打印结果对象成员字段的值。

```cpp
#include <iostream>
class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd }
    {
    }

    void printvalues()
    {
        std::cout << "The values of x is: " << x << ", the value of d is: "
            << d << '\n';
    }

    MyClass& operator-=(const MyClass& rhs)
    {
        this->x -= rhs.x;
        this->d -= rhs.d;
        return *this;
    }

    friend MyClass operator-(MyClass lhs, const MyClass& rhs)
    {
        lhs -= rhs;
        return lhs;
    }
};

int main()
{
    MyClass myobject{ 3, 3.0 };
    MyClass mysecondobject{ 1, 1.0 };
    MyClass myresult = myobject - mysecondobject;
    myresult.printvalues();
}
```

## 第 25 章

### 类 – 继承和多态

在本章中，我们将讨论面向对象编程的一些基本构建块，例如继承和多态。

### 25.1 继承

我们可以从现有类构建一个类。据说一个类可以从现有类派生。这被称为继承，是面向对象编程（OOP）的支柱之一。要从现有类派生一个类，我们编写：

```cpp
class MyDerivedClass : public MyBaseClass {};
```

一个简单的示例是：

```cpp
class MyBaseClass
{
};
class MyDerivedClass : public MyBaseClass
{
};
int main()
{
}
```

在此示例中，MyDerivedClass 继承 MyBaseClass。

让我们先理清术语。据说 MyDerivedClass 从 MyBaseClass 派生，或者 MyBaseClass 是 MyDerivedClass 的基类。还据说 MyDerivedClass 是 MyBaseClass。它们都意味着同一件事。

现在两个类之间存在某种关系。这种关系可以通过不同的命名约定来表达，但最重要的是继承。

继承。派生类和派生类的对象可以访问基类的公共成员：

```cpp
class MyBaseClass
{
public:
    char c;
    int x;
};
class MyDerivedClass : public MyBaseClass
{
// c and x also accessible here
};
int main()
{
    MyDerivedClass o;
    o.c = 'a';
    o.x = 123;
}
```

以下示例引入了名为 protected: 的新访问说明符。派生类本身可以访问基类的受保护成员。protected 访问说明符允许访问基类和派生类，但不允许访问对象：

```cpp
class MyBaseClass
{
protected:
    char c;
    int x;
};
```

```cpp
class MyDerivedClass : public MyBaseClass
{
// c and x also accessible here
};
int main()



{
    MyDerivedClass o;
    o.c = 'a'; // Error, not accessible to object
    o.x = 123; // error, not accessible to object
}

派生类不能访问基类的私有成员：

```cpp
class MyBaseClass
{
private:
    char c;
    int x;
};
```

```cpp
class MyDerivedClass : public MyBaseClass
{
    // c and x NOT accessible here
};
```

```cpp
int main()
{
    MyDerivedClass o;
    o.c = 'a'; // Error, not accessible to object
    o.x = 123; // error, not accessible to object
}
```

## 第25章 类 – 继承与多态

派生类继承基类的公有和保护成员，并可以引入其自己的成员。一个简单的示例：

```cpp
class MyBaseClass
{
public:
    char c;
    int x;
};
class MyDerivedClass : public MyBaseClass
{
public:
    double d;
};
int main()
{
    MyDerivedClass o;
    o.c = 'a';
    o.x = 123;
    o.d = 456.789;
}
```

在这里，我们从MyBaseClass类继承了一切，并在MyDerivedClass中引入了一个名为d的新成员字段。因此，通过MyDerivedClass，我们扩展了MyBaseClass的功能。字段d仅存在于MyDerivedClass中，并且对派生类及其对象可访问。它对MyBaseClass类不可访问，因为该类中不存在该字段。

请注意，继承类的方式还有其他，例如通过保护继承和私有继承，但公有继承（如class MyDerivedClass : public MyBaseClass）是最广泛使用的，我们目前将坚持使用该方式。

派生类本身也可以是一个基类。示例：

```cpp
class MyBaseClass
{
public:
    char c;
    int x;
};
```

```cpp
class MyDerivedClass : public MyBaseClass
{
public:
    double d;
};
```

```cpp
class MySecondDerivedClass : public MyDerivedClass
{
public:
    bool b;
};

int main()
{
    MySecondDerivedClass o;
    o.c = 'a';
    o.x = 123;
    o.d = 456.789;
    o.b = true;
}
```

现在我们的类拥有了MyDerivedClass的所有内容（其中包括MyBaseClass的所有内容），外加一个额外的bool字段。据说，继承产生了一种特定的类层次结构。

当我们想要扩展类的功能时，这种方法被广泛使用。

派生类与基类兼容。派生类指针与基类指针兼容。这使我们能够利用多态，我们将在下一章讨论。

### 25.2 多态

据说派生类就是基类。其类型与基类类型兼容。另外，派生类指针与基类指针兼容。这一点很重要，所以让我们重复一遍：派生类指针与基类指针兼容。结合继承，这被用来实现被称为多态的功能。多态意味着对象可以变形为不同的类型。C++中的多态是通过一种称为虚函数的接口实现的。虚函数是一种其行为可以在后续派生类中被重写的函数。而我们的指针/对象会变形为不同的类型以调用适当的

```cpp
function example:
#include <iostream>
class MyBaseClass
{
public:
    virtual void doWork()
    {
        std::cout << "Hello from a base class." << '\n';
    }
};
class MyDerivedClass : public MyBaseClass
{
public:
    void doWork()
    {
        std::cout << "Hello from a derived class." << '\n';
    }
};
int main()
{
    MyBaseClass* o = new MyDerivedClass;
    o->doWork();
    delete o;
}
```

在这个示例中，我们有一个简单的继承，其中MyDerivedClass派生自MyBaseClass。MyBaseClass类带有一个名为doWork()的函数，带有virtual说明符。虚意味着此函数可以在后续派生类中被重写/重新定义，并且适当的版本将通过多态对象被调用。派生类在派生类中具有一个同名且参数类型相同的函数（在我们的例子中没有参数）。在我们的主程序中，我们通过基类指针创建一个MyDerivedClass类的实例。使用箭头运算符->，我们调用函数的适当版本。在这里，o对象变形为不同的类型以调用适当的函数。在这里，它调用派生版本。这就是为什么这个概念被称为多态。

如果派生类中没有dowork()函数，它将调用基类版本：

```cpp
#include <iostream>
class MyBaseClass
{
public:
    virtual void dowork()
    {
        std::cout << "Hello from a base class." << '\n';
    }
};
class MyDerivedClass : public MyBaseClass
{
public:
};
int main()
{
    MyBaseClass* o = new MyDerivedClass;
    o->dowork();
    delete o;
}
```

函数可以通过在函数声明末尾指定= 0;来成为纯虚函数。纯虚函数没有定义，也称为接口。纯虚函数必须在派生类中重新定义。至少具有一个纯虚函数的类称为抽象类，不能被实例化。它们只能用作基类。示例：

```cpp
#include <iostream>
class MyAbstractClass
{
public:
    virtual void dowork() = 0;
};

class MyDerivedClass : public MyAbstractClass
{
public:
    void dowork()
    {
        std::cout << "Hello from a derived class." << '\n';
    }
};

int main()
{
    MyAbstractClass* o = new MyDerivedClass;
    o->dowork();
    delete o;
}
```

需要补充的重要一点是，如果基类将用于多态场景，则必须具有虚析构函数。这确保了通过继承链通过基类指针访问的对象能够被正确释放：

```cpp
class MyBaseClass
{
public:
    virtual void dowork() = 0;
    virtual ~MyBaseClass() {};
};
```

请记住，在现代C++中不鼓励使用operator new和原始指针。我们应该改用智能指针。关于这一点，本书稍后将详细介绍。因此，面向对象编程的三大支柱是：

- 封装
- 继承
- 多态

封装是将字段分组到不同的可见性区域，向用户隐藏实现，并暴露接口，例如。

继承是一种机制，我们可以通过从基类继承来创建类。继承在类之间创建了一定的层次结构和关系。

多态是对象在运行时变形为不同类型的能力，以确保调用适当的函数。这是通过继承、虚函数和重写函数以及基类和派生类指针实现的。

### 练习

### 26.1 继承

编写一个程序，定义一个名为Person的基类。该类具有以下成员：

- 一个名为name的std::string类型数据成员
- 一个单参数用户定义的构造函数，用于初始化name
- 一个名为getname()的std::string类型getter函数，返回name的值

然后，编写一个名为Student的类，它从Person类继承。Student类具有以下成员：

- 一个名为semester的整数数据成员
- 一个用户提供的构造函数，用于初始化name和semester字段
- 一个名为getsemester()的int类型getter函数，返回semester的值

简而言之，我们将有一个名为Person的基类，并在派生的Student类中扩展其功能：

```cpp
#include <iostream>
#include <string>

class Person
{
private:
    std::string name;

public:
    explicit Person(const std::string& aname)
        : name{ aname }
{
    std::string getname() const { return name; }
};

class Student : public Person
{
private:
    int semester;
public:
    Student(const std::string& aname, int asemester)
        : Person{ aname }, semester{ asemester }
    {
    }

    int getsemester() const { return semester; }
};

int main()
{
    Person person{ "John Doe." };
    std::cout << person.getname() << '\n';

    Student student{ "Jane Doe", 2 };
    std::cout << student.getname() << '\n';
    std::cout << "Semester is: " << student.getsemester() << '\n';
}
```

说明：我们有两个类，一个是基类（Person），另一个（Student）是派生类。单参数构造函数应标记为explicit，以防止编译器进行隐式转换。Person的用户提供的单参数构造函数就是这种情况：

```cpp
explicit Person(const std::string& aname)
    : name{ aname }
{
}
```





getname():
```cpp
std::string getname() const { return name; }
```
和 getsemester() 成员函数：
```cpp
int getsemester() const { return semester; }
```

Student 类继承自 Person 类，并添加了额外的数据字段 semester 和成员函数 getsemester()。Student 类拥有基类的所有内容，并且通过添加新字段扩展了基类的功能。Student 的用户提供的构造函数在其初始化列表中使用基类构造函数来初始化 name 字段：

```cpp
Student(const std::string& aname, int asemester)
    : Person{ aname }, semester{ asemester }
{}
```

在 main() 程序中，我们实例化这两个类：

```cpp
Person person{ "John Doe" };
```
和：
```cpp
Student student{ "Jane Doe", 2 };
```

并调用它们的成员函数：

```cpp
person.getname();
```
和：
```cpp
student.getname();
student.getsemester();
```

> **重要** 我们将在本书后面介绍智能指针时进行多态性练习。这是因为我们希望摆脱对 new 和 delete 以及原始指针的使用。

## static 说明符

static 说明符表示该对象将具有 *静态存储期*。静态对象的内存空间在程序启动时分配，在程序结束时释放。程序中只存在一个静态对象实例。如果将局部变量标记为 static，则在程序控制首次遇到其定义时为其分配空间，并在程序退出时释放。

要在函数内定义局部静态变量，我们使用：

```cpp
#include <iostream>

void myfunction()
{
    static int x = 0; // defined only the first time, skipped every other
    // time
    x++;
    std::cout << x << '\n';
}

int main()
{
    myfunction(); // x == 1
    myfunction(); // x == 2
    myfunction(); // x == 3
}
```

该变量在程序首次遇到此函数时初始化。该变量的值在函数调用之间保留。这是什么意思？我们对它所做的最后更改会保留下来。它不会在每次函数调用时都初始化为 0，只在第一次初始化。

这很方便，因为我们不必将值存储在某个全局变量 x 中。

我们可以定义静态类成员字段。静态类成员不是对象的一部分。它们独立于类的对象而存在。我们在类内声明静态数据成员，并在类外仅定义一次：

```cpp
#include <iostream>
class MyClass
{
public:
    static int x; // declare a static data member
};
int MyClass::x = 123; // define a static data member

int main()
{
    MyClass::x = 456; // access a static data member
    std::cout << "Static data member value is: " << MyClass::x;
}
```

这里我们在类内声明了一个静态数据成员。然后我们在类外定义了它。在类外定义静态成员时，不需要使用 static 说明符。然后，我们通过 MyClass::数据成员名 表示法来访问该数据成员。

要定义静态成员函数，我们在函数声明前加上 static 关键字。类外的函数定义不使用 static 关键字：

```cpp
#include <iostream>
class MyClass
{
public:
    static void myfunction(); // declare a static member function
};

// define a static member function
void MyClass::myfunction()
{
    std::cout << "Hello World from a static member function.";
}
int main()
{
    MyClass::myfunction(); // call a static member function
}
```

## 模板

模板是支持所谓泛型编程的机制。泛型广义上意味着我们可以定义一个函数或类，而无需担心它接受什么类型。

我们使用某种泛型类型来定义这些函数和类。在实例化它们时，我们使用具体类型。因此，当我们想要定义一个可以接受几乎任何类型的类或函数时，可以使用模板。

我们通过输入以下内容来定义模板：

```cpp
template <typename T>
// the rest of our function or class code
```

这与使用以下内容相同：

```cpp
template <class T>
// the rest of our function or class code
```

T 代表一个类型名。什么类型？嗯，任何类型。这里 T 表示，对于所有类型 T。让我们创建一个可以接受任何类型参数的函数：

```cpp
#include <iostream>
template <typename T>
void myfunction(T param)
{
    std::cout << "The value of a parameter is: " << param;
}

int main()
{
}
```

要实例化函数模板，我们通过提供尖括号括起来的特定类型名来调用函数：

```cpp
#include <iostream>
template <typename T>
void myfunction(T param)
{
    std::cout << "The value of a parameter is: " << param;
}

int main()
{
    myfunction<int>(123);
    myfunction<double>(123.456);
    myfunction<char>('A');
}
```

我们可以将 T 视为特定类型的占位符，即我们在实例化模板时提供的类型。因此，我们现在将具体类型放在 T 的位置。不错，是吧？这样，我们就可以为不同的类型使用相同的代码。

模板可以有多个参数。我们只需列出模板参数并用逗号分隔。接受两个模板参数的函数模板示例：

```cpp
#include <iostream>
template <typename T, typename U>
void myfunction(T t, U u)
{
    std::cout << "The first parameter is: " << t << '\n';
    std::cout << "The second parameter is: " << u << '\n';
}

int main()
{
    int x = 123;
    double d = 456.789;
    myfunction<int, double>(x, d);
}
```

要定义类模板，我们使用：

```cpp
#include <iostream>
template <typename T>
class MyClass {
private:
    T x;
public:
    MyClass(T xx)
    {
        x = xx;
    }
    T getvalue()
    {
        return x;
    }
};

int main()
{
    MyClass<int> o{ 123 };
    std::cout << "The value of x is: " << o.getvalue() << '\n';
    MyClass<double> oz( 456.789 );
    std::cout << "The value of x is: " << oz.getvalue() << '\n';
}
```

在这里，我们定义了一个简单的类模板。该类接受类型 T。我们在类中找到合适的地方使用这些类型。在 main 函数中，我们使用具体类型 int 和 double 实例化这些类。与其为两个或多个不同的类型编写相同的代码，不如直接使用模板。

要通过在成员函数定义前加上适当的模板声明来定义模板本身。在这样的定义中，类名必须带模板参数来调用。简单示例：

```cpp
#include <iostream>
template <typename T>
class MyClass {
private:
    T x;
public:
    MyClass(T xx);
};
template <typename T>
MyClass<T>::MyClass(T xx)
    : x(xx)
{
    std::cout << "Constructor invoked. The value of x is: " << x << '\n';
}
int main()
{
    MyClass<int> o1{ 123 };
    MyClass<double> o2{ 456.789 };
}
```

让我们简化一下。如果我们有一个只有一个 void 成员函数的类模板，我们会这样写：

```cpp
template <typename T>
class MyClass {
public:
    void somefunction();
};
template <typename T>
void MyClass<T>::somefunction()
{
    // the rest of the code
}
```

如果我们有一个只有一个类型为 T 的成员函数的类模板，我们会使用：

```cpp
template <typename T>
class MyClass {
public:
    T genericfunction();
};
```

```cpp
template <typename T>
T MyClass<T>::genericfunction()
{
    // the rest of the code
}
```

现在，如果我们将它们都放在一个类中，并且想在类作用域之外定义它们，我们会使用：

```cpp
template <typename T>
class MyClass {
public:
    void somefunction();
    T genericfunction();
};
```

```cpp
template <typename T>
void MyClass<T>::somefunction()
{
    // the rest of the code
}
```

```cpp
template <typename T>
T MyClass<T>::genericfunction()
{
    // the rest of the code
}
```

如果我们希望模板对特定类型表现不同，我们提供所谓的模板特化。如果参数是某种类型，我们有时希望使用不同的代码。为此，我们在函数或类前加上：

```cpp
template <>
// the rest of our code
```

要将我们的模板函数特化为 int 类型，我们编写：

```cpp
#include <iostream>

template <typename T>
void myfunction(T arg)
{
    std::cout << "The value of an argument is: " << arg << '\n';
}

template <>
void myfunction(int arg)
{
    std::cout << "This is a specialization int. The value is: " << arg << '\n';
}

int main()
{
    myfunction<char>('A');
    myfunction<double>(345.678);
    myfunction<int>(123); // invokes specialization
}





## 枚举

枚举，或简称 enum，是一种类型，其值为用户定义的名为枚举项的命名常量。

有两种枚举：无作用域枚举和作用域枚举。无作用域枚举类型可以这样定义：

```cpp
enum MyEnum
{
    myfirstvalue,
    mysecondvalue,
    mythirdvalue
};
```

要声明枚举类型 MyEnum 的变量，我们这样写：

```cpp
enum MyEnum
{
    myfirstvalue,
    mysecondvalue,
    mythirdvalue
};

int main()
{
    MyEnum myenum = myfirstvalue;
    myenum = mysecondvalue; // we can change the value of our enum object
}
```

每个枚举项都有一个底层类型的值。我们可以更改这些值：

```cpp
enum MyEnum
{
    myfirstvalue = 10,
    mysecondvalue,
    mythirdvalue
};
```

这些无作用域枚举会将其枚举项泄漏到外部作用域，即定义枚举类型本身的作用域。旧式枚举最好避免使用。应优先使用作用域枚举，而不是这些老式的无作用域枚举。作用域枚举不会将其枚举项泄漏到外部作用域，也不会隐式转换为其他类型。要定义作用域枚举，我们这样写：

```cpp
enum class MyEnum
{
    myfirstvalue,
    mysecondvalue,
    mythirdvalue
};
```

要声明 enum class（作用域枚举）类型的变量，我们这样写：

```cpp
enum class MyEnum
{
    myfirstvalue,
    mysecondvalue,
    mythirdvalue
};

int main()
{
    MyEnum myenum = MyEnum::myfirstvalue;
}
```

要访问枚举项的值，我们在枚举项前加上枚举名称和作用域解析运算符 ::，例如 MyEnum::myfirstvalue、MyEnum::mysecondvalue 等。

使用这些枚举时，枚举项名称仅在枚举内部作用域内定义，并隐式转换为底层类型。我们可以为作用域枚举指定底层类型：

```cpp
enum class MyCharEnum : char
{
    myfirstvalue,
    mysecondvalue,
    mythirdvalue
};
```

我们也可以通过指定值来更改枚举项的初始底层值：

```cpp
enum class MyEnum
{
    myfirstvalue = 15,
    mysecondvalue,
    mythirdvalue = 30
};
```

总结：优先使用 enum class 枚举（作用域枚举），而不是旧式的普通无作用域枚举。当我们的目标是从一组预定义的命名值中取一个值时，使用枚举。

### 练习

### 30.1 静态变量

编写一个程序，检查从主程序调用函数的次数。为此，我们将在函数内部使用一个静态变量，该变量在 main() 中每次调用函数时都会递增：

```cpp
#include <iostream>

void myfunction()
{
    static int counter = 0;
    counter++;
    std::cout << "The function is called " << counter << " time(s)." << '\n';
}

int main()
{
    myfunction();
    myfunction();
    for (int i = 0; i < 5; i++)
    {
        myfunction();
    }
}
```

### 30.2 静态数据成员

编写一个程序，定义一个带有一个 std::string 类型静态数据成员的类。将数据成员设为 public。在类外部定义静态数据成员。从 main() 函数中更改静态数据成员的值：

```cpp
#include <iostream>
#include <string>
class MyClass
{
public:
    static std::string name;
};

std::string MyClass::name = "John Doe";

int main()
{
    std::cout << "Static data member value: " << MyClass::name << '\n';
    MyClass::name = "Jane Doe";
    std::cout << "Static data member value: " << MyClass::name << '\n';
}
```

### 30.3 静态成员函数

编写一个程序，定义一个带有一个静态成员函数和一个普通成员函数的类。将函数设为 public。在类外部定义这两个成员函数。在 main() 中访问这两个函数：

```cpp
#include <iostream>
#include <string>
class MyClass
{
public:
    static void mystaticfunction();
    void myfunction();
};

void MyClass::mystaticfunction()
{
    std::cout << "Hello World from a static member function." << '\n';
}

void MyClass::myfunction()
{
    std::cout << "Hello World from a regular member function." << '\n';
}

int main()
{
    MyClass::mystaticfunction();
    MyClass myobject;
    myobject.myfunction();
}
```

### 30.4 函数模板

编写一个程序，定义一个求两个数之和的函数模板。数字为相同的泛型类型 T，并作为参数传递给函数。在 main() 中使用 int 和 double 类型实例化该函数：

```cpp
#include <iostream>

template <typename T>
T mysum(T x, T y)
{
    return x + y;
}

int main()
{
    int intrsult = mysum<int>(10, 20);
    std::cout << "The integer sum result is: " << intrsult << '\n';
    double doubleresult = mysum<double>(123.456, 789.101);
    std::cout << "The double sum result is: " << doubleresult << '\n';
}
```

### 30.5 类模板

编写一个程序，定义一个简单的类模板，该类模板具有一个泛型类型的数据成员、一个构造函数、一个泛型类型的 getter 函数和一个 setter 成员函数。在 main() 函数中为 int 和 double 类型实例化该类：

```cpp
#include <iostream>

template <typename T>
class MyClass
{
private:
    T x;
public:
    MyClass(T xx)
    : x( xx )
    {
    }

    T getx() const
    {
        return x;
    }

    void setx(T ax)
    {
        x = ax;
    }
};

int main()
{
    MyClass<int> o1(123);
    std::cout << " The value of the data member is: " << o1.getx() << "\n";
    o1.setx(456);
    std::cout << " The value of the data member is: " << o1.getx() << "\n";

    MyClass<double> o2{ 4.25 };
    std::cout << " The value of the data member is: " << o2.getx() << "\n";
    o2.setx(6.28);
    std::cout << "The value of the data member is: " << o2.getx() << "\n";
}
```

### 30.6 作用域枚举

编写一个程序，定义一个表示一周中天数的作用域枚举。创建该枚举的一个对象，为其赋值，检查值是否为 Monday，如果是，则将对象值更改为另一个枚举值：

```cpp
#include <iostream>

enum class Days
{
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday,
    Sunday
};

int main()
{
    Days myday = Days::Monday;
    std::cout << "The enum value is now Monday." << "\n";

    if (myday == Days::Monday)
    {
        myday = Days::Friday;
    }

    std::cout << "Nobody likes Mondays. The value is now Friday.";
}
```

### 30.7 switch 语句中的枚举

编写一个程序，定义一个枚举。创建该枚举的一个对象并在 switch 语句中使用它。使用 switch 语句打印对象的值：

```cpp
#include <iostream>
enum class Colors
{
    Red,
    Green,
    Blue
};
int main()
{
    Colors mycolors = Colors::Green;
    switch (mycolors)
    {
    case Colors::Red:
        std::cout << "The color is Red." << '\n';
        break;
    case Colors::Green:
        std::cout << "The color is Green." << '\n';
        break;
    case Colors::Blue:
        std::cout << "The color is Blue." << '\n';
        break;
    default:
        break;
    }
}
```

## 组织代码

我们可以将 C++ 代码拆分为多个文件。按照惯例，有两种文件可用于存储 C++ 源代码：头文件（headers）和源文件。

### 31.1 头文件和源文件

头文件是通常用于放置各种声明的源代码文件。头文件通常带有 .h（或 .hpp）扩展名。源文件是可以存储定义和主程序的文件。它们通常带有 .cpp（或 .cc）扩展名。

然后我们使用 #include 预处理器指令将头文件包含到源文件中。要包含标准库头文件，我们使用 #include 语句，后跟不带扩展名的头文件名称，并用尖括号 <headername> 括起来。示例：

```cpp
#include <iostream>
#include <string>
// etc
```

要包含用户定义的头文件，我们使用 #include 语句，后跟带有扩展名的完整头文件名称，并用双引号括起来。示例：

```cpp
#include "myheader.h"
#include "otherheader.h"
// etc
```

实际场景是，有时我们需要同时包含标准库头文件和用户定义的头文件：

```cpp
#include <iostream>
#include "myheader.h"
// etc
```



编译器将头文件和源文件中的代码拼接在一起，生成所谓的翻译单元。编译器随后使用此文件创建目标文件。然后链接器将目标文件链接在一起以创建程序。

我们应将声明和常量放入头文件，将定义和可执行代码放入源文件。

### 31.2 头文件保护

多个源文件可能包含同一个头文件。为了确保我们的头文件在编译过程中只被包含一次，我们使用一种称为头文件保护的机制。它确保头文件内容在编译过程中只被包含一次。我们使用以下宏将头文件中的代码包围起来：

```cpp
#ifndef MY_HEADER_H
#define MY_HEADER_H

// header file source code
// goes here

#endif
```

这种方法确保头文件中的代码在编译阶段只被包含一次。

### 31.3 命名空间

到目前为止，我们已经了解如何将 C++ 代码的部分内容分组到称为头文件和源文件的独立文件中。还有另一种方法可以在逻辑上对 C++ 代码进行分组，即通过命名空间。命名空间是一个带有名称的作用域。要声明命名空间，我们编写：

```cpp
namespace MyNameSpace
{
}
```

要在命名空间中声明对象，我们使用：

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}
```

要在命名空间外部引用这些对象，我们使用它们的完全限定名。这意味着我们使用 namespace_name::our_object 表示法。下面是一个在声明对象的命名空间之外定义对象的示例：

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}

int main()
{
    MyNameSpace::x = 123;
    MyNameSpace::d = 456.789;
}
```

要将整个命名空间引入当前作用域，我们可以使用 using 指令：

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}

using namespace MyNameSpace;

int main()
{
    x = 123;
    d = 456.789;
}
```

如果我们的代码中有几个同名的独立命名空间，这意味着我们正在扩展该命名空间。示例：

```cpp
namespace MyNameSpace
{
    int x;
    double d;
}
namespace MyNameSpace
{
    char c;
    bool b;
}
int main()
{
    MyNameSpace::x = 123;
    MyNameSpace::d = 456.789;
    MyNameSpace::c = 'a';
    MyNameSpace::b = true;
}
```

现在我们在 MyNameSpace 命名空间中拥有了 x、d、c 和 b。我们正在扩展 MyNameSpace，而不是重新定义它。

命名空间可以分布在多个文件中，包括头文件和源文件。我们经常会看到生产代码被包装到命名空间中。这是一种将代码逻辑分组到命名空间中的绝佳机制。

不同名称的两个命名空间可以拥有同名的对象。由于每个命名空间都是不同的作用域，它们现在声明了两个不同的、不相关的同名对象。这防止了名称冲突：

```cpp
#include <iostream>
namespace MyNameSpace
{
    int x;
}
namespace MySecondNameSpace
{
    int x;
}

int main()
{
    MyNameSpace::x = 123;
    MySecondNameSpace::x = 456;
    std::cout << "1st x: " << MyNameSpace::x << ", 2nd x: " <<
    MySecondNameSpace::x;
}
```

## 第 32 章

### 练习

### 32.1 头文件和源文件

编写一个程序，在头文件中声明一个任意函数。头文件名为 myheader.h。在名为 source.cpp 的主程序源文件中定义此函数。主函数也位于 source.cpp 文件中。将头文件包含到源文件中并调用该函数。

```
myheader.h:
void myfunction(); //function declaration
```

```
source.cpp:
#include "myheader.h" //include the header
#include <iostream>

int main()
{
	myfunction();
}

// function definition
void myfunction()
{
	std::cout << "Hello World from multiple files.";
}
```

### 32.2 多个源文件

编写一个程序，在头文件中声明一个任意函数。头文件名为 mylibrary.h。在名为 mylibrary.cpp 的源文件中定义一个函数。主函数位于名为 source.cpp 的第二个源文件中。在两个源文件中都包含该头文件并调用该函数。

```
mylibrary.h:
void myfunction(); //function declaration
```

```
mylibrary.cpp:
#include "mylibrary.h"
#include <iostream>
// function definition
void myfunction()
{
    std::cout << "Hello World from multiple files.";
}
```

```
source.cpp:
#include "mylibrary.h"

int main()
{
    myfunction();
}
```

### 说明：

该程序包含三个文件：

- 一个名为 mylibrary.h 的头文件，我们在其中放置函数声明。
- 一个名为 mylibrary.cpp 的源文件，我们在其中放置函数定义。我们将头文件 mylibrary.h 包含到 mylibrary.cpp 源文件中。
- 一个名为 source.cpp 的源文件，其中包含主程序。我们也将 mylibrary.h 头文件包含到这个源文件中。

由于我们的头文件被包含在多个源文件中，我们应该在其中放入头文件保护宏。mylibrary.h 文件现在如下所示：

```cpp
#ifndef MY_LIBRARY_H
#define MY_LIBRARY_H

void myfunction();

#endif // MY_LIBRARY_H
```

要编译包含多个源文件的程序，使用 g++ 我们使用：

```
g++ source.cpp mylibrary.cpp
```

Visual Studio IDE 自动处理多文件编译。

### 32.3 命名空间

编写一个程序，在命名空间内声明一个函数并在命名空间外定义该函数。在主程序中调用该函数。命名空间和函数名称均为任意。

```cpp
#include <iostream>

namespace MyNameSpace
{
    void myfunction();
}

void MyNameSpace::myfunction()
{
    std::cout << "Hello World from a function inside a namespace.";
}

int main()
{
    MyNameSpace::myfunction();
}
```

### 32.4 嵌套命名空间

编写一个程序，定义一个名为 A 的命名空间，以及另一个嵌套在命名空间 A 内部的名为 B 的命名空间。在命名空间 B 内声明一个函数，并在两个命名空间之外定义该函数。在主程序中调用该函数。然后，将整个命名空间 B 引入当前作用域并调用该函数。

```cpp
#include <iostream>

namespace A
{
    namespace B
    {
        void myfunction();
    }
}

void A::B::myfunction()
{
    std::cout << "Hello World from a function inside a nested namespace."
        << "\n";
}

int main()
{
    A::B::myfunction();
    using namespace A::B;
    myfunction();
}
```

## 转换

类型可以转换为其他类型。例如，内置类型可以转换为其他内置类型。这里我们将讨论隐式转换和显式转换。

### 33.1 隐式转换

某些值可以相互隐式转换。这适用于所有内置类型。我们可以将 char 转换为 int，将 int 转换为 double，等等。示例：

```cpp
int main()
{
    char mychar = 64;
    int myint = 123;
    double mydouble = 456.789;
    bool myboolean = true;

    myint = mychar;
    mydouble = myint;
    mychar = myboolean;
}
```

我们也可以隐式地将 double 转换为 int。但是，会丢失一些信息，编译器会对此发出警告。这称为缩窄转换：

```cpp
int main()
{
    int myint = 123;
    double mydouble = 456.789;

    myint = mydouble; // the decimal part is lost
}
```

当 char 或 short 等较小的整数类型用于算术运算时，它们会被提升/转换为整数。这称为整型提升。例如，如果在算术运算中使用两个 char，两者都会被转换为整数，整个表达式的类型为 int。这种转换仅发生在算术表达式内部：

```cpp
int main()
{
    char c1 = 10;
    char c2 = 20;

    auto result = c1 + c2; // result is of type int
}
```

任何内置类型都可以转换为布尔类型。对于这些类型的对象，任何非 0 的值都会转换为布尔值 true，而等于 0 的值会隐式转换为 false。示例：

```cpp
int main()
{
    char mychar = 64;
    int myint = 0;
    double mydouble = 3.14;
    bool myboolean = true;

    myboolean = mychar; // true
    myboolean = myint; // false
    myboolean = mydouble; // true
}
```

相反，布尔类型可以转换为 int。true 的值转换为整数值 1，false 的值转换为整数值 0。

任何类型的指针都可以转换为 void* 类型。下面是将指针转换为 void 指针的示例：

```cpp
int main()
{
    int x = 123;
    int* pint = &x;
    void* pvoid = pint;
}
```



虽然我们可以将任何数据指针转换为 void 指针，但不能解引用 void 指针。要访问 void 指针所指向的对象，我们需要先将 void 指针转换为其他指针类型。为此，我们可以使用下一章中描述的显式转换函数 static_cast：

```
#include <iostream>

int main()
{
    int x = 123;
    int* pint = &x;
    void* pvoid = pint; // convert from int pointer
    int* pint2 = static_cast<int*>(pvoid); // cast a void pointer to int
    // pointer
    std::cout << *pint2; // dereference a pointer
}
```

数组可以隐式转换为指针。当我们将数组名赋值给指针时，指针指向数组的第一个元素。示例：

```
#include <iostream>

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    int* p = arr; // pointer to the first array element
    std::cout << *p;
}
```

在这种情况下，我们有从类型 int[] 到类型 int* 的隐式转换。当用作函数参数时，数组会转换为指针。更准确地说，它会转换为指向数组第一个元素的指针。在这种情况下，数组会丢失其维度，并被认为退化为指针。示例：

```
#include <iostream>

void myfunction(int arg[])
{
    std::cout << arg;
}

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    myfunction(arr);
}
```

在这里，`arr` 参数会转换为指向数组第一个元素的指针。由于 `arg` 现在是一个指针，打印它会输出类似于 `012FF6D8` 的指针值。而不是它所指向的值。要输出它所指向的值，我们需要解引用指针：

```
#include <iostream>

void myfunction(int arg[])
{
    std::cout << *arg;
}

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };
    myfunction(arr);
}
```

话虽如此，重要的是要采用以下做法：优先使用 `std::vector` 和 `std::array` 容器，而不是原始数组和指针。

### 33.2 显式转换

我们可以显式地将一种类型的值转换为另一种类型。让我们从 `static_cast` 函数开始。该函数在可隐式转换的类型之间进行转换。该函数的签名是：

```
static_cast<type_to_convert_to>(value_to_convert_from)
```

如果我们想要从 double 转换为 int，我们可以这样写：

```
int main()
{
    auto myinteger = static_cast<int>(123.456);
}
```

优先使用这个详细的函数，而不是隐式转换，因为 static_cast 是在可转换类型之间进行转换的惯用方式。该函数执行编译时转换。

以下显式转换函数应谨慎且很少使用。它们是 dynamic_cast 和 reinterpret_cast。dynamic_cast 函数将基类指针转换为派生类指针，反之亦然，沿着继承链向上转换。示例：

```
#include <iostream>

class MyBaseClass {
public:
    virtual ~MyBaseClass() {}
};

class MyDerivedClass : public MyBaseClass {};

int main()
{
    MyBaseClass* base = new MyDerivedClass;
    MyDerivedClass* derived = new MyDerivedClass;

    // base to derived
    if (dynamic_cast<MyDerivedClass*>(base))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    // derived to base
    if (dynamic_cast<MyBaseClass*>(derived))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    delete base;
    delete derived;
}
```

如果转换成功，结果是指向基类或派生类的指针，具体取决于我们的用例。如果无法进行转换，结果是值为 nullptr 的指针。

要使用此函数，我们的类必须是多态的，这意味着我们的基类应至少有一个虚函数。要尝试将某个不相关的类转换为继承链中的某个类，我们将使用：

```
#include <iostream>

class MyBaseClass {
public:
    virtual ~MyBaseClass() {}
};

class MyDerivedClass : public MyBaseClass {};
class MyUnrelatedClass {};

int main()
{
    MyBaseClass* base = new MyDerivedClass;
    MyDerivedClass* derived = new MyDerivedClass;
    MyUnrelatedClass* unrelated = new MyUnrelatedClass;

    // base to derived
    if (dynamic_cast<MyUnrelatedClass*>(base))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }
    // derived to base
    if (dynamic_cast<MyUnrelatedClass*>(derived))
    {
        std::cout << "OK.\n";
    }
    else
    {
        std::cout << "Not convertible.\n";
    }

    delete base;
    delete derived;
    delete unrelated;
}
```

这将失败，因为 `dynamic_cast` 只能在继承链内的相关类之间进行转换。在现实中，我们几乎永远不需要在现实世界中使用 `dynamic_cast`。

第三种也是最危险的转换是 `reinterpret_cast`。最好避免使用它，因为它不提供任何保证。考虑到这一点，我们将跳过其描述并进入下一章。

重要：`static_cast` 函数可能是我们大多数时间都会使用的唯一转换。

## 第 34 章

### 异常

如果程序中发生错误，我们希望能够以某种方式处理它。一种方法是通过异常。异常是一种机制，我们在 try 块中尝试执行一些代码，如果发生错误，则会抛出异常。控制权随后转移到处理该异常的 catch 子句。try/catch 块的结构如下：

```
int main()
{
    try
    {
        // your code here
        // throw an exception if there is an error
    }
    catch (type_of_the_exception e)
    {
        // catch and handle the exception
    }
}
```

一个简单的 try/catch 示例如下：

```
#include <iostream>
int main()
{
    try
    {
        std::cout << "Let's assume some error occurred in our program." << '\n';
        std::cout << "We throw an exception of type int, for example." << '\n';
        std::cout << "This signals that something went wrong." << '\n';
        throw 123; // throw an exception if there is an error
    }
    catch (int e)
    {
        // catch and handle the exception
        std::cout << "Exception raised." << '\n';
        std::cout << "The exception has a value of " << e << '\n';
    }
}
```

解释：在这里，我们尝试执行 try 块内的代码。如果发生错误，我们会抛出一个表示出了问题的异常。在我们的例子中，异常的类型是 int，但它可以是任何类型。当异常被抛出时，控制权转移到处理异常的 catch 子句。在我们的例子中，它处理类型为 int 的异常。

我们可以抛出不同类型的异常，例如 std::string：

```
#include <iostream>
#include <string>

int main()
{
    try
    {
        std::cout << "Let's assume some error occurred in our program." << '\n';
        std::cout << "We throw an exception of type string, for example." << '\n';
        throw std::string("Some string error"); // throw an exception
        // if there is an error
    }
    catch (const std::string& e)
    {
        // catch and handle the exception
        std::cout << "String exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
}
```

我们可以抛出多个异常。它们可以是不同的类型。在这种情况下，我们有一个 try 和多个 catch 块。每个 catch 块处理一个不同的异常。

```
#include <iostream>
#include <string>

int main()
{
    try
    {
        throw 123;
        // the following will not execute as
        // the control has been transferred to a catch clause
        throw std::string("Some string error");
    }
    catch (int e)
    {
        std::cout << "Integer exception raised! The value is " << e << '\n';
    }
    catch (const std::string& e)
    {
        // catch and handle the exception
        std::cout << "String exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
}
```

在这里，我们在 try 块中抛出多个异常。第一个是 int 类型，第二个是 std::string 类型。一旦抛出第一个异常，程序的控制权就会转移到 catch 子句。这意味着 try 块内剩余的代码将不会被执行。





## 第 34 章 异常

A more realistic scenario would be:

```cpp
#include <iostream>
#include <string>
int main()
{
    try
    {
        bool someflag = true;
        bool anotherflag = true;
        std::cout << "We can have multiple throw exceptions." << '\n';
        if (someflag)
        {
            std::cout << "Throwing an int exception." << '\n';
            throw 123;
        }
        if(anotherflag)
        {
            std::cout << "Throwing a string exception." << '\n';
            throw std::string("Some string error");
        }
    }
    catch (int e)
    {
        // catch and handle the exception
        std::cout << "Integer exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
    catch (const std::string& e)
    {
        // catch and handle the exception
        std::cout << "String exception raised!" << '\n';
        std::cout << "The exception has a value of: " << e << '\n';
    }
}
```

Here we throw multiple exceptions inside the try block. They depend on some *if conditions* for illustrative purposes. When a first exception is encountered, the control is transferred to an appropriate catch clause.

## Smart Pointers

Smart pointers are pointers that own the object they point to and automatically destroy the object they point to and deallocate the memory once the pointers go out of scope. This way, we do not have to manually delete the object like it was the case with the new and delete operators.

Smart pointers are declared in the <memory> header. We will cover the following smart pointers – unique and shared.

### 35.1 Unique Pointer

A unique pointer called std::unique_ptr is a pointer that owns an object it points to. The pointer can not be copied. Unique pointer deletes the object and deallocates memory for it, once it goes out of scope. To declare a unique pointer to a simple int object, we write:

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::unique_ptr<int> p(new int{ 123 });
    std::cout << *p;
}
```

This example creates a pointer to an object of type int and assigns a value of 123 to the object. A unique pointer can be dereferenced in the same way as we a regular pointer using the *p notation. The object gets deleted once p goes out of scope, which in this case, is at the closing brace }. No explicit use of delete operator is required.

## CHAPTER 35 SMART POINTERS

A better way to initialize a unique pointer is through an std::make_unique<some_type>(some_value) function, where we specify the type for the object in angle brackets and the value for the object pointer points at in parentheses:

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::unique_ptr<int> p = std::make_unique<int>(123);
    std::cout << *p;
}
```

The std::make_unique function was introduced in the C++14 standard. Make sure to compile with the -std=c++14 flag to be able to use this function.

We can create a unique pointer that points to an object of a class and then use its -> operator to access object members:

```cpp
#include <iostream>
#include <memory>

class MyClass
{
public:
    void printmessage()
    {
        std::cout << "Hello from a class.";
    }
};

int main()
{
    std::unique_ptr<MyClass> p = std::make_unique<MyClass>();
    p->printmessage();
}
```

The object gets destroyed once p goes out of scope. So, prefer a unique pointer to raw pointer and their new-delete mechanism. Once p goes out of scope, the pointed-to object of a class gets destroyed.

We can utilize polymorphic classes using a unique pointer:

```cpp
#include <iostream>
#include <memory>

class MyBaseClass
{
public:
    virtual void printmessage()
    {
        std::cout << "Hello from a base class.";
    }
};

class MyderivedClass : public MyBaseClass
{
public:
    void printmessage()
    {
        std::cout << "Hello from a derived class.";
    }
};

int main()
{
    std::unique_ptr<MyBaseClass> p = std::make_unique<MyderivedClass>();
    p->printmessage();
}
```

Neat ha! No need to explicitly delete the allocated memory, the smart pointer does it for us. Hence the smart part.

### 35.2 Shared Pointer

We can have multiple pointers point to a single object. We can say that all of them own our pointed-to object, that is, our object has shared ownership. And only when last of those pointers get destroyed, our pointed to object gets deleted. This is what a shared pointer is for. Multiple pointers pointing to a single object, and when all of them get out of scope, the object gets destroyed.

Shared pointer is defined as `std::shared_ptr<some_type>`. It can be initialized using the `std::make_shared<some_type>(some_value)` function. Shared pointers can be copied. To have three shared pointers pointing at the same object we can write:

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::shared_ptr<int> p1 = std::make_shared<int>(123);
    std::shared_ptr<int> p2 = p1;
    std::shared_ptr<int> p3 = p1;
}
```

When all pointers get out of scope, the pointed-to object gets destroyed, and the memory for it gets deallocated.

The main differences between unique and shared pointers are:

- With unique pointers, we have one pointer pointing at and owning a single object, whereas with shared pointers we have multiple pointers pointing at and owning a single object.
- Unique pointers can not be copied, whereas shared pointers can.

If you wonder which one to use, let us say that 90% of the time, you will be using the *unique pointer*. Shared pointers can be used to represent data structures such as graphs.

Smart pointers are class templates themselves, meaning they have member functions. We will just briefly mention they can also accept custom deleters, a code that gets executed when they get out of scope.

Notice that with smart pointers, we do not need to specify the `some_type*`, we just need to specify the `some_type`.

> *Important!*

Prefer **smart pointers** to raw pointers. With smart pointers, we do not have to worry if we properly matched calls to `new` with calls to `delete` as we do not need them. We let the smart pointer do all the heavy lifting.

## CHAPTER 36

### Exercises

### 36.1 static_cast Conversion

Write a program that uses a static_cast function to convert between fundamental types.

```cpp
#include <iostream>

int main()
{
    int x = 123;
    double d = 456.789;
    bool b = true;

    double doubleresult = static_cast<double>(x);
    std::cout << "Int to double: " << doubleresult << '\n';

    int intresult = static_cast<int>(d); // double to int
    std::cout << "Double to int: " << intresult << '\n';

    bool boolresult = static_cast<bool>(x); // int to bool
    std::cout << "Int to bool: " << boolresult << '\n';
}
```

### 36.2 A Simple Unique Pointer:

Write a program that defines a unique pointer to an integer value. Use the std::make_unique function to create a pointer.

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::unique_ptr<int> p = std::make_unique<int>(123);
    std::cout << "The value of a pointed-to object is: " << *p << '\n';
}
```

### 36.3 Unique Pointer to an Object of a Class

Write a program that defines a class with two data members, a user-defined constructor, and one member function. Create a unique pointer to an object of a class. Use the smart pointer to access the member function.

```cpp
#include <iostream>
#include <memory>

class MyClass
{
private:
    int x;
    double d;

public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd }
    {
    }

    void printdata()
    {
        std::cout << "Data members values are: " << x << " and: " << d;
    }
};

int main()
{
    std::unique_ptr<MyClass> p = std::make_unique<MyClass>(123, 456.789);
    p->printdata();
}
```

### 36.4 Shared Pointers Exercise

Write a program that defines three shared pointers pointing at the same object of type int. Create the first pointer through an std::make_shared function. Create the remaining pointers by copying the first pointer. Access the pointed-to object through all the pointers.

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::shared_ptr<int> p1 = std::make_shared<int>(123);
    std::shared_ptr<int> p2 = p1;
    std::shared_ptr<int> p3 = p1;

    std::cout << "Value accessed through a first pointer: " << *p1 << '\n';
    std::cout << "Value accessed through a second pointer: " << *p2 << '\n';
    std::cout << "Value accessed through a third pointer: " << *p3 << '\n';
}
```

### 36.5 Simple Polymorphism

Write a program that defines a base class with a pure virtual member function. Create a derived class that overrides a virtual function in the base class. Create a polymorphic object of a derived class through a unique pointer to a base class. Invoke the overridden member function through a unique pointer.





```cpp
#include <iostream>
#include <memory>

class BaseClass
{
public:
    virtual void dowork() = 0;
    virtual ~BaseClass() {}
};

class DerivedClass : public BaseClass
{
public:
    void dowork() override
    {
        std::cout << "Do work from a DerivedClass." << '\n';
    }
};

int main()
{
    std::unique_ptr<BaseClass> p = std::make_unique<DerivedClass>();
    p->dowork();
} // p goes out of scope here
```

Here the `override` specifier explicitly states that the `dowork()` function in the derived class overrides the virtual function in the base class.

Here we used the unique pointer to create and automatically destroy the object and deallocate the memory once the pointer goes out of scope in the `main()` function.

### 36.6 多态 II

Write a program that defines a base class with a pure virtual member function. Derive two classes from the base class and override the virtual function behavior. Create two unique pointers of base class type to objects of these derived classes. Use the pointers to invoke the proper polymorphic behavior.

```cpp
#include <iostream>
#include <memory>
class BaseClass
{
public:
    virtual void dowork() = 0;
    virtual ~BaseClass() {}
};
class DerivedClass : public BaseClass
{
public:
    void dowork() override
    {
        std::cout << "Do work from a DerivedClass." << '\n';
    }
};
class SecondDerivedClass : public BaseClass
{
public:
    void dowork() override
    {
        std::cout << "Do work from a SecondDerivedClass." << '\n';
    }
};
int main()
{
    std::unique_ptr<BaseClass> p = std::make_unique<DerivedClass>();
    p->dowork();
    std::unique_ptr<BaseClass> p2 = std::make_unique<SecondDerivedClass>();
    p2->dowork();
} // p1 and p2 go out of scope here
```

### 36.7 异常处理

Write a program that throws and catches an integer exception. Handle the exception and print its value:

```cpp
#include <iostream>

int main()
{
    try
    {
        std::cout << "Throwing an integer exception with value of 123..."
        << '\n';
        int x = 123;
        throw x;
    }
    catch (int ex)
    {
        std::cout << "An integer exception of value: " << ex << " caught and handled." << '\n';
    }
}
```

### 36.8 多个异常

Write a program that can throw integer and double exceptions in the same try block. Implement the exception handling blocks for both exceptions.

```cpp
#include <iostream>

int main()
{
    try
    {
        std::cout << "Throwing an int exception..." << '\n';
        throw 123;
        std::cout << "Throwing a double exception... " << '\n';
        throw 456.789;
    }
    catch (int ex)
    {
        std::cout << "Integer exception: " << ex << " caught and handled."
        << '\n';
    }
    catch (double ex)
    {
        std::cout << "Double exception: " << ex << " caught and handled."
        << '\n';
    }
}
```

## 第 37 章

### 输入/输出流

We can convert our objects to streams of bytes. We can also convert streams of bytes back to objects. The I/O stream library provides such functionality.

Streams can be *输出流* 和 *输入流*.

Remember the std::cout and std::cin? Those are also streams. For example, the std::cout is an output stream. It takes whatever objects we supply to it and converts them to a byte stream, which then goes to our monitor. Conversely, std::cin is an input stream. It takes the input from the keyboard and converts that input to our objects.

There are different kinds of I/O streams, and here we will explain two kinds: *文件流* 和 *字符串流*.

### 37.1 文件流

We can read from a file, and we can write to a file. The standard-library offers such functionality via file streams. Those file streams are defined inside the `<fstream>` header, and they are:

- a. std::ifstream – 从文件读取
- b. std::ofstream – 写入文件
- c. std::fstream – 从文件读取和写入文件

The std::fstream can both read from and write to a file, so let us use that one. To create an std::fstream object we use:

```cpp
#include <fstream>

int main()
{
    std::fstream fs{ "myfile.txt" };
}
```

This example creates a file stream called fs and associates it with a file name myfile.txt on our disk. To read from such file, line-by-line, we use:

```cpp
#include <iostream>
#include <fstream>
#include <string>

int main()
{
    std::fstream fs( "myfile.txt" );
    std::string s;
    while ( fs )
    {
        std::getline( fs, s ); // read each line into a string
        std::cout << s << '\n';
    }
}
```

Once associated with a file name, we use our file stream to read each line of text from and print it out on a screen. To do that, we declare a string variable s which will hold our read line of text. Inside the while-loop, we read a line from a file to a string. This is why the std::getline function accepts a file stream and a string as arguments. Once read, we output the text line on a screen. The while loop terminates once we reach the end of the file.

To read from a file, one character at the time we can use file stream's >> operator:

```cpp
#include <iostream>
#include <fstream>

int main()
{
    std::fstream fs( "myfile.txt" );
    char c;
    while ( fs >> c )
    {
        std::cout << c;
    }
}
```

This example reads the file contents one character at the time into our char variable. By default, this skips the reading of white spaces. To rectify this, we add the std::noskipws manipulator to the above example:

```cpp
#include <iostream>
#include <fstream>

int main()
{
    std::fstream fs{ "myfile.txt" };
    char c;
    while (fs >> std::noskipws >> c)
    {
        std::cout << c;
    }
}
```

To write to a file, we use file stream << operator:

```cpp
#include <fstream>

int main()
{
    std::fstream fs{ "myoutputfile.txt", std::ios::out };
    fs << "First line of text." << "\n";
    fs << "Second line of text." << "\n";
    fs << "Third line of text." << "\n";
}
```

We associate an fs object with an output file name and provide an additional std::ios::out flag which opens a file for writing and overwrites any existing myoutputfile.txt file. Then we output our text to a file stream using the << operator.

To append text to an existing file, we include the std::ios::app flag inside the file stream constructor:

```cpp
#include <fstream>

int main()
{
    std::fstream fs{ "myoutputfile.txt", std::ios::app };
    fs << "This is appended text" << "\n";
    fs << "This is also an appended text." << "\n";
}
```

We can also output strings to our file using the file stream's << operator:

```cpp
#include <iostream>
#include <fstream>
#include <string>

int main()
{
    std::fstream fs{ "myoutputfile.txt", std::ios::out };
    std::string s1 = "The first string.\n";
    std::string s2 = "The second string.\n";
    fs << s1 << s2;
}
```

### 37.2 字符串流

Similarly, there is a stream that allows us to read from and write to a string. It is defined inside the `<sstream>` header, and there are three different string streams:

- a. std::istringstream - 用于从字符串读取的流
- b. std::ostringstream - 用于写入字符串的流
- c. std::stringstream - 用于从字符串读取和写入字符串的流

We will describe the std::stringstream class template as it can both read from and write to a string. To create a simple string stream, we use:

```cpp
#include <sstream>
int main()
{
    std::stringstream ss;
}
```

This example creates a simple string stream using a default constructor. To create a string stream and initialize it with a string literal, we use:

```cpp
#include <iostream>
#include <sstream>
int main()
{
    std::stringstream ss{ "Hello world." };
    std::cout << ss.str();
}
```

Here we created a string stream and initialized it with a string literal in a constructor. Then we used the string stream's .str() member function to print the content of the stream. The str() member function gets the string representation of the stream. To initialize a string stream with a string we use:

```cpp
#include <iostream>
#include <sstream>
int main()
{
    std::stringstream ss;
    ss << "Hello World.";
    std::cout << ss.str();
}
```





## 第 37 章 输入/输出流

我们使用字符串流的成员函数 .str() 将字符串流的内容赋值给字符串变量：

```cpp
#include <iostream>
#include <string>
#include <sstream>

int main()
{
    std::stringstream ss{ "Hello World from a string stream." };
    std::string s = ss.str();
    std::cout << s;
}
```

要将数据插入字符串流，我们使用格式化输出运算符 <<：

```cpp
#include <iostream>
#include <string>
#include <sstream>

int main()
{
    std::string s = "Hello World.";
    std::stringstream ss{ s };
    std::cout << ss.str();
}
```

我们也可以使用格式化输出运算符 << 将基本类型的值插入字符串流：

```cpp
#include <iostream>
#include <sstream>

int main()
{
    char c = 'A';
    int x = 123;
    double d = 456.78;
    std::stringstream ss;
    ss << c << x << d;
    std::cout << ss.str();
}
```

为了使输出更易读，我们可以在变量之间插入文本：

```cpp
#include <iostream>
#include <sstream>

int main()
{
    char c = 'A';
    int x = 123;
    double d = 456.78;
    std::stringstream ss;
    ss << "The char is: " << c << " , int is: " << x << " and double is: " << d;
    std::cout << ss.str();
}
```

要将流中的数据输出到对象，我们使用 >> 运算符：

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main()
{
    std::string s = "A 123 456.78";
    std::stringstream ss{ s };
    char c;
    int x;
    double d;
    ss >> c >> x >> d;
    std::cout << c << ' ' << x << ' ' << d << ' ';
}
```

此命令从 stringstream 读取/提取数据到变量中。读取此示例会将数据从字符串流读取/写入到我们的变量中，字符串流对于格式化输入/输出很有用，当我们想要在内置类型与字符串之间进行转换时也很有用。

## 第 38 章

### C++ 标准库及其相关库

C++ 语言附带一个名为 C++ 标准库的库。它是一组容器和有用函数，我们通过包含适当的头文件来访问它们。C++ 标准库中的容器和函数定义在 std 命名空间中。还记得前面提到的 std::string 类型吗？它也是标准库的一部分。标准库通过类模板实现。简而言之：对于日常任务，优先使用标准库而非用户提供的库。

本章解释的一些功能，例如基于范围的 for 循环和 lambda 表达式，属于语言本身，而非标准库。我们将它们放在这里的原因是，它们大多与标准库设施一起使用。

### 38.1 容器

容器是存储对象的地方。容器有不同的类别，这里提到两个：

- 序列容器
- 关联容器

序列容器在内存中按顺序存储对象，一个挨着一个。

### 38.1.1 std::vector

Vector 是在 <vector> 头文件中定义的容器。Vector 是一组连续的元素。你可能会问，是什么类型的？任何类型。Vector 和所有其他容器都作为类模板实现，允许存储（几乎）任何类型。要定义 vector，我们使用以下方式：std::vector<some_type>。初始化包含 5 个整数的 vector 的简单示例：

```cpp
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
}
```

这里，我们定义了一个名为 v 的 vector，包含 5 个整数元素，并使用花括号初始化初始化了 vector。当我们向 vector 插入和删除元素时，vector 可以自行增长和缩小。要在 vector 末尾插入元素，我们使用 vector 的 push_back() 成员函数。示例：

```cpp
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    v.push_back(10);
}
```

此示例在 vector 末尾插入值 10。现在我们有一个包含 6 个元素的容器：1 2 3 4 5 10。

Vector 元素是索引的，第一个元素的索引为 0。可以通过下标运算符 [element_index] 或成员函数 at(element_index) 访问单个元素：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    std::cout << "The third element is: " << v[2] << '\n';
    std::cout << "The fourth element is: " << v.at(3) << '\n';
}
```

Vector 的大小（元素数量）可以通过 .size() 成员函数获取：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    std::cout << "The vector's size is: " << v.size();
}
```

Vector 是一个序列容器。它按顺序存储元素。其他序列容器包括：

- a. std::list - 双向链表
- b. std::forward_list - 单向链表
- c. std::deque - 双端队列

那么，应该使用哪一个呢？当有疑问时，使用 std::vector。这些容器各有不同的插入和查找时间，每个都有不同的用途。尽管如此，就序列容器而言，std::vector 是我们大多数时候想要使用的容器。

### 38.1.2 std::array

std::array 是 C 风格数组的薄封装。当数组作为函数参数使用时，会转换为指针，我们应该优先使用 std::array 封装而不是旧的 C 风格数组。std::array 的签名如下：std::array<type_name, array_size>；简单示例：

```cpp
#include <iostream>
#include <array>

int main()
{
    std::array<int, 5> arr = { 1, 2, 3, 4, 5 };
    for (auto el : arr)
    {
        std::cout << el << '\n';
    }
}
```

此示例使用 std::array 容器创建一个包含 5 个元素的数组并将其打印出来。让我们再次强调这一点：优先使用 std::array 或 std::vector 而不是旧的/原始的 C 风格数组。

### 38.1.3 std::set

Set 是一个保存唯一、排序对象的容器。它是排序对象的二叉树。要使用 set，必须包含 <set> 头文件。要定义 set，我们使用 std::set<type> set_name 语法。要初始化包含 5 个整数的 set，可以写：

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { 1, 2, 3, 4, 5 };
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

要将元素插入 set，我们使用 set 的 .insert(value) 成员函数。
要插入两个新元素，我们使用：

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { 1, 2, 3, 4, 5 };
    myset.insert(10);
    myset.insert(42);
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

由于 set 保存唯一值，尝试插入重复值将不会成功。

### 38.1.4 std::map

Map 是一个保存键值对的关联容器。键是排序且唯一的。Map 也作为平衡二叉树/图实现。所以现在，每个元素不是一个值，而是两个。要使用 map，需要包含 <map> 头文件。要定义 map，我们使用 std::map<type1, type2> map_name 语法。这里 type1 表示键的类型，type2 表示值的类型。例如，要初始化一个 int char 对的 map，可以写：

```cpp
#include <map>

int main()
{
    std::map<int, char> mymap = { {1, 'a'}, {2, 'b'}, {3, 'z'} };
}
```

## 第 38 章 C++ 标准库及其相关库

在此示例中，整数是键，字符是值。每个 map 元素都是一个 pair。Pair 的第一个元素（键）通过 first() 成员变量访问，第二个元素（值）通过 second 成员函数变量访问。要打印我们的 map，可以使用：

```cpp
#include <iostream>
#include <map>

int main()
{
    std::map<int, char> mymap = { {1, 'a'}, {2, 'b'}, {3, 'z'} };
    for (auto el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

我们也可以通过其默认构造函数和键下标运算符 [] 的一些帮助来构造 map。如果通过下标运算符访问的键不存在，则整个键值对会被插入 map。示例：

```cpp
#include <iostream>
#include <map>

int main()
{
    std::map<int, char> mymap;
    mymap[1] = 'a';
    mymap[2] = 'b';
    mymap[3] = 'z';
    for (auto el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```



要向 map 中插入元素，可以使用 .insert() 成员函数：

```cpp
#include <iostream>
#include <map>

int main()
{
    std::map<int, char> mymap = { {1, 'a'}, {2, 'b'}, {3, 'z'} };
    mymap.insert({{20, 'c'}});

    for (auto el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

要在 map 中查找特定键，可以使用 map 的 .find(key_value) 成员函数，该函数返回一个迭代器。如果未找到键，该函数返回值为 .end() 的迭代器。如果找到了键，函数返回指向包含所查找键的 pair 的迭代器：

```cpp
#include <iostream>
#include <map>

int main()
{
    std::map<int, char> mymap = { {1, 'a'}, {2, 'b'}, {3, 'z'} };
    auto it = mymap.find(2);
    if (it != mymap.end())
    {
        std::cout << "Found: " << it->first << " " << it->second << '\n';
    }
    else
    {
        std::cout << "Not found.";
    }
}
```

## 第38章 C++ 标准库与友元

迭代器现在指向一个 map 元素。map 元素是 pair，由第一个元素（键）和第二个元素（值）组成。要使用迭代器访问这些元素，首先必须使用箭头运算符 -> 对迭代器进行解引用。然后调用 pair 的 first 成员变量获取键，调用 second 获取值。

### 38.1.5 std::pair

std::pair 类模板是一个包装器，可以表示一对值。要使用 std::pair，需要包含 <utility> 头文件。要访问 pair 中的第一个值，使用 first 成员变量。要访问 pair 中的第二个值，使用 .second 成员变量。示例：

```cpp
#include <iostream>
#include <utility>
int main()
{
std::pair<int, double> mypair = { 123, 3.14 };
std::cout << "The first element is: " << mypair.first << '\n';
std::cout << "The second element is: " << mypair.second << '\n';
}
```

创建 pair 的另一种方式是通过 std::make_pair 函数：

```cpp
#include <iostream>
#include <utility>
int main()
{
int x = 123;
double d = 3.14;
std::pair<int, double> mypair = std::make_pair(x, d);
std::cout << "The first element is: " << mypair.first << '\n';
std::cout << "The second element is: " << mypair.second << '\n';
}
```

### 38.1.6 其他容器

标准库中还有其他不常用的容器。我们将提及其中几个：

- a. std::forward_list - 单向链表
- b. std::list - 双向链表
- c. std::deque - 双端容器，允许在两端进行插入和删除

### 38.2 基于范围的 for 循环

现在是介绍基于范围的 for 循环的绝佳时机，它允许我们遍历容器/范围的内容。基于范围的 for 循环的语法如下：

```cpp
for (some_type element_name : container_name)
{
}
```

我们读作：对 container_name 中的每个 some_type 类型的 element_name（在代码块 [] 中执行某些操作）。要遍历 vector 的元素，可以使用：

```cpp
#include <iostream>
#include <vector>
int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    v.push_back(10);
    for (int el : v)
    {
      std::cout << el << '\n';
    }
}
```

## 第38章 C++ 标准库与友元

el 名称表示 vector 每个元素的副本。如果要对实际的 vector 元素进行操作，我们使用引用类型：

```cpp
#include <iostream>
#include <vector>

int main()
{
  std::vector<int> v = { 1, 2, 3, 4, 5 };
  v.push_back(10);
  for (int& el : v)
  {
    std::cout << el << '\n';
  }
}
```

现在，el 是实际的 vector 元素，因此对 el 所做的任何更改都会更改实际的 vector 元素。

我们也可以使用 auto 说明符，让编译器推断容器中元素的类型：

```cpp
#include <iostream>
#include <vector>

int main()
{
  std::vector<int> v = { 1, 2, 3, 4, 5 };
  v.push_back(10);
  for (auto el : v)
  {
    std::cout << el << '\n';
  }
}
```

要遍历字符串 vector，我们会使用 const auto& 说明符，因为出于性能原因，我们应该通过 const 引用传递字符串：

```cpp
#include <iostream>
#include <vector>
#include <string>

int main()
{
    std::vector<std::string> v = { "Hello", "World", "C++"};
    v.push_back("Is great!");
    for (const auto& el : v)
    {
        std::cout << el << '\n';
    }
}
```

### 38.3 迭代器

容器拥有迭代器。迭代器类似于指向容器元素的指针。指向 vector 第一个元素的迭代器通过 .begin() 成员函数表示。指向最后一个元素之后一个位置的迭代器通过 .end() 成员函数表示。迭代器可以递增或递减。让我们使用迭代器打印 vector 的内容：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    for (auto it = v.begin(); it!=v.end(); it++)
    {
        std::cout << *it << '\n';
    }
}
```

## 第38章 C++ 标准库与友元

只要 vector 的迭代器 it 不等于 v.end()，我们就继续遍历 vector。当当前迭代器 it 等于 v.end() 时，for 循环终止。v.end() 是一个信号，表示已到达容器的末尾（不是最后一个元素，而是最后一个元素之后的一个位置）。人们会学会欣赏基于范围的 for 循环的易用性，而不是在 for 循环中使用这种老派的迭代器用法。

既然我们了解了迭代器，就可以使用它们从 vector 中删除元素。假设我们想删除第三个元素。我们将迭代器定位到第三个元素，并使用 .erase(iterator_name) 成员函数：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = v.begin() + 3;
    v.erase(it);

    for (auto el : v)
    {
        std::cout << el << "\n";
    }
}
```

我们还提到了另一组称为关联容器的容器。这些容器实现为二叉树。它们允许快速查找时间，并且这些容器中的数据是排序的。这些关联容器是 std::set 和 std::map。set 存储唯一值。map 存储键值对元素。map 存储唯一键。请注意，还有一组允许重复值的关联容器。它们是 std::multiset 和 std::multimap。

### 38.4 算法与实用工具

C++ 标准库提供了一组位于 <algorithm> 头文件中的有用函数。这些函数允许我们对容器执行各种操作。

### 38.4.1 std::sort

例如，如果我们想对容器进行排序，可以使用 std::sort 函数。要按升序对 vector 进行排序，我们使用：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    std::sort(v.begin(), v.end());

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

std::sort 函数对一系列元素进行排序。它接受表示范围起始和结束的参数（准确地说是范围结束之后的一个位置）。这里我们传入了整个 vector 的范围，其中 v.begin() 表示起始，v.end() 表示范围结束之后的一个位置。

要按降序对容器进行排序，我们传入一个称为比较器的额外参数。有一个名为 std::greater 的内置比较器，它使用运算符 > 进行比较，并允许 std::sort 函数按升序对数据进行排序。示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    std::sort(v.begin(), v.end(), std::greater<int>());
}
```

## 第38章 C++ 标准库与友元

```cpp
for (auto el : v)
{
    std::cout << el << '\n';
}
}
```

比较器或比较函数是定义在 <functional> 头文件中的所谓函数对象。我们可以通过所谓的无名函数（称为 lambda 函数或 lambda）来定义自定义函数对象。本书后面将详细介绍。std::sort 函数的第三个参数通常称为谓词。谓词是返回 true 或 false 的函数或函数对象。标准库函数（如 std::sort）接受谓词作为其参数之一。是的，这里有很多文本和理论，但暂时不必担心。只需记住标准库中有内置函数，学习如何使用它们是关键。通过示例，一切都会变得清晰。

### 38.4.2 std::find

要按值查找某个元素并返回指向该元素的迭代器，我们使用 std::find 函数。要在 vector 中查找值为 5 的元素，我们使用：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    auto result = std::find(v.begin(), v.end(), 5);

    if (result != v.end())
```



{
    std::cout << "Element found: " << *result;
}
else
{
    std::cout << "Element not found.";
}
}

如果找到该元素，函数将返回指向容器中第一个匹配元素的迭代器。如果未找到该值，函数将返回 end() 迭代器。

除了使用容器的 begin() 和 end() 成员函数外，我们还可以使用独立的 std::begin(container_name) 和 std::end(container_name) 函数：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>
```

```cpp
int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    auto result = std::find(std::begin(v), std::end(v), 5);

    if (result == std::end(v))
    {
        std::cout << "Element found: " << *result;
    }
    else
    {
        std::cout << "Element not found.";
    }
}
```

还有一个接受谓词的条件式 std::find_if 函数。根据谓词的值，该函数会对谓词返回 true 的元素执行搜索。我们将在后续章节讨论 lambda 表达式时详细介绍这一点。

### 38.4.3 std::copy

std::copy 函数将元素从一个容器复制到另一个容器。它可以将标记为 [starting_position_iterator, ending_position_iterator) 的元素范围从起始容器复制到目标容器中标记为 (destination_position_iterator) 的特定位置。该函数在 <algorithm> 头文件中声明。在复制元素之前，我们需要通过向 vector 的构造函数提供大小来在目标向量中预留足够的空间。示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> copy_from_v = { 1, 2, 3, 4, 5 };
    std::vector<int> copy_to_v(5); // reserve the space for 5 elements
    std::copy(copy_from_v.begin(), copy_from_v.end(), copy_to_v.begin());

    for (auto el : copy_to_v)
    {
        std::cout << el << '\n';
    }
}
```

说明：我们定义一个名为 copy_from_v 的源向量，并用一些值对其进行初始化。然后我们定义一个 copy_to_v 目标向量，并通过向其构造函数提供数字 5 来为其预留足够的空间以容纳元素。接着，我们将源向量从开头到结尾的所有元素复制到目标向量的开头。若仅复制前 3 个元素，则使用由 copy_from_v.begin() 和 copy_from_v.begin() + 3 标记的适当范围。并且我们只需在目标向量中为 3 个元素预留空间：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> copy_from_v = { 1, 2, 3, 4, 5 };
    std::vector<int> copy_to_v(3);
    std::copy(copy_from_v.begin(), copy_from_v.begin() + 3, copy_to_v.begin());
    for (auto el : copy_to_v)
    {
        std::cout << el << '\n';
    }
}
```

### 38.4.4 最小和最大元素

要查找容器中的最大元素，我们使用在 <algorithm> 头文件中声明的 std::max_element 函数。该函数返回指向容器中最大元素的迭代器：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = std::max_element(std::begin(v), std::end(v));
    std::cout << "The max element in the vector is: " << *it;
}
```

同样，要查找容器中的最小元素，我们使用 `std::min_element` 函数，该函数返回指向容器中最小元素或范围的迭代器：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = std::min_element(std::begin(v), std::end(v));
    std::cout << "The min element in the vector is: " << *it;
}
```

## 第 38 章 C++ 标准库与友元

### 38.5 Lambda 表达式

Lambda 表达式，简称 lambda，就是所谓的匿名函数对象。函数对象（或仿函数）是可以像函数一样调用的类的对象。要能够像调用函数一样调用对象，我们必须为我们的类重载函数调用运算符 ()：

```cpp
#include <iostream>
class MyClass
{
public:
    void operator()()
    {
        std::cout << "Function object called." << '\n';
    }
};
int main()
{
    MyClass myobject;
    myobject(); // invoke the function object
}
```

函数对象可以具有一个或多个参数；在此示例中，有一个名为 x 的参数：

```cpp
#include <iostream>
class MyClass
{
public:
    void operator()(int x)
    {
        std::cout << "Function object with a parameter " << x << " called.";
    }
};

int main()
{
    MyClass myobject;
    myobject(123); // invoke the function object
}
```

函数对象也可以返回一个值。例如，以下函数对象用于检查参数是否为偶数：

```cpp
#include <iostream>
class MyClass
{
public:
    bool operator()(int x)
    {
        if (x % 2 == 0)
        {
            return true;
        }
        else
        {
            return false;
        }
    }
};

int main()
{
    MyClass myobject;
    bool isEven = myobject(123);
    if (isEven)
    {
        std::cout << "The number is even." << '\n';
    }
    else
    {
        std::cout << "The number is odd." << '\n';
    }
}
```

## 第 38 章 C++ 标准库与友元

据说函数对象会携带它们的值。由于它们是类的对象，可以拥有随身携带的数据成员。这使它们与普通函数有所不同。

如我们所见，如果我们只需要一个简单的函数对象，重载 operator () 并编写整个类可能有些麻烦。lambda 表达式正是为此而生。Lambda 表达式是匿名/无名函数对象。Lambda 表达式的签名为：

`[captures](parameters){lambda_body};`

要定义并调用一个简单的 lambda，我们使用：

```cpp
#include <iostream>
int main()
{
    auto mylambda = []() { std::cout << "Hello from a lambda"; };
    mylambda();
}
```

在这里，我们将 lambda 表达式 []() { std::cout << "Hello from a Lambda"; } 的结果赋值给变量 mylambda。然后我们通过使用函数调用运算符 () 来调用这个 lambda。由于 lambdas 是无名函数，这里我们给它起了名字 mylambda，以便能够调用 lambda 表达式本身的代码。

## 第 38 章 C++ 标准库与友元

要能够使用 lambda 定义所在作用域中的变量，我们需要先捕获它们。由 [] 标记的捕获部分可以按值捕获局部变量：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [x]() { std::cout << "The value of x is: " << x; };
    mylambda();
}
```

在这里，我们按值捕获了局部变量 x，并在 lambda 体内使用了它。捕获变量的另一种方式是按引用，我们使用 [&name] 表示法。示例：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [&x]() { std::cout << "The value of x is: " << ++x; };
    mylambda();
}
```

要捕获多个变量，我们在捕获列表中使用逗号运算符：[var1, var2]。例如，要按值捕获两个局部变量，我们使用：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    auto mylambda = [x, y]() { std::cout << "X is: " << x << ", y is: " << y; };
    mylambda();
}
```

## 第 38 章 C++ 标准库与友元

要按引用捕获两个局部变量，我们使用：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    auto mylambda = [&x, &y]() { std::cout << "X is: " << ++x << ", y is: " << ++y; };
    mylambda();
}
```

lambda 可以在括号中拥有可选参数：[](param1, param2) ()。示例：

```cpp
#include <iostream>

int main()
{
    auto mylambda = [](int x, int y)
    {
        std::cout << "The value of x is: " << x << ", y is: " << y;
    };
    mylambda(123, 456);
}
```

lambda 最常用作标准库算法函数中的谓词。例如，如果我们想计算容器中偶数元素的数量，我们会将一个 lambda 提供给 std::count_if 函数。示例：



```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30 };
    auto counteven = std::count_if(std::begin(v), std::end(v),
                                   [](int x){return x % 2 == 0; });
    std::cout << "The number of even vector elements is: " << counteven;
}
```

这里有一个 lambda 函数，用于检查参数是否为偶数，如果是则返回 true。这个 lambda 随后被用作 std::count_if 函数中的谓词。该函数仅计算谓词（我们的 lambda 表达式）返回 true 的数字。std::count_if 函数遍历所有向量元素，每个元素都成为 lambda 的参数。

我们可以在其他接受名为可调用对象的表达式的标准库算法函数中使用 lambda。可调用对象的例子包括 lambda 和函数对象。

使用 lambda，我们可以更清晰地表达自己，并且不必编写冗长的类函数对象。lambda 是在 C++11 标准中引入的。

## 第 39 章

### 练习

### 39.1 基础向量

编写一个程序，定义一个整型向量。向向量中插入两个元素。使用基于范围的循环打印向量内容。

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 5, 8, 4, 1, 2 };
    v.push_back(15); // insert the value 15
    v.push_back(30); // insert the value of 30

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

### 39.2 删除单个值

编写一个程序，定义一个整型向量。从向量中删除第二个元素。使用基于范围的循环打印向量内容。

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 5, 8, 4, 1, 2 };
    v.erase(v.begin() + 1); // erase the second element which is 5
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

### 39.3 删除一组元素

编写一个程序，定义一个整型向量。删除从向量开头开始的 3 个元素的范围。使用基于范围的循环打印向量内容。

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 5, 8, 4, 1, 2 };
    v.erase(v.begin(), v.begin() + 3); // erase the first 3 elements
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

在此示例中，erase() 函数重载接受两个参数。第一个参数是要删除的范围的开头。在我们的示例中，它由 v.begin() 标记。第二个参数是要删除的范围的结尾。在我们的示例中，它是 v.begin() + 3 迭代器。请注意，我们可以使用独立的 std::begin(v) 函数，而不是 begin() 成员函数。

### 39.4 在向量中查找元素

编写一个程序，使用 std::find() 算法函数搜索向量元素。如果找到该元素，则删除它。打印向量内容。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 10, 5, 8, 4, 1, 2 };
    int findnumber = 4;

    auto foundit = std::find(std::begin(v), std::end(v), findnumber);
    if (foundit != std::end(v))
    {
        std::cout << "Element found. Deleting the element." << '\n';
        v.erase(foundit);
        std::cout << "Element deleted." << '\n';
    }
    else
    {
        std::cout << "Element not found." << '\n';
    }

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

### 39.5 基础集合

编写一个程序，定义一个整型集合。打印集合内容并观察以下情况：数据已排序，无论我们如何定义集合。这是因为在内部，std::set 是一个存储唯一值的有序容器。

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { -10, 1, 3, 5, -20, 6, 9, 15 };
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

### 39.6 集合数据操作

编写一个程序，定义一个集合，并使用集合的 insert() 成员函数插入两个新值。然后，使用集合的 erase() 成员函数从集合中删除一个任意值。之后打印集合内容。

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { -10, 1, 3, 5, 6, 9, 15 };
    myset.insert(-5); // inserts a value of -5
    myset.insert(30); // inserts a value of 30

    myset.erase(6); // deletes a value of 6
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

### 39.7 集合成员函数

编写一个程序，定义一个整型集合，并利用集合的成员函数检查集合的大小、检查是否为空以及清除集合的内容。

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { -10, 1, 3, 5, 6, 9, 15 };
    std::cout << "The set's size is: " << myset.size() << '\n';
    std::cout << "Clearing the set..." << '\n';
    myset.clear(); // clear the set's content
    if (myset.empty())
    {
        std::cout << "The set is empty." << '\n';
    }
    else
    {
        std::cout << "The set is not empty." << '\n';
    }
}
```

### 39.8 在集合中搜索数据

编写一个程序，使用集合的 .find() 成员函数在集合中搜索特定值。如果找到该值，则删除它。打印集合内容。

```cpp
#include <iostream>
#include <set>

int main()
{
    std::set<int> myset = { -10, 1, 3, 5, 6, 9, 15 };
    int findvalue = 5;
    auto foundit = myset.find(findvalue);

    if (foundit != myset.end())
    {
        std::cout << "Value found. Deleting the value..." << '\n';
        myset.erase(foundit);
        std::cout << "Element deleted." << '\n';
    }
    else
    {
        std::cout << "Value not found." << '\n';
    }
    for (auto el : myset)
    {
        std::cout << el << '\n';
    }
}
```

### 39.9 基础映射

编写一个程序，定义一个映射，其中键的类型为 char，值的类型为 int。打印映射内容。

```cpp
#include <iostream>
#include <map>

int main()
{
    std::map<char, int> mymap = { {'a', 1}, {'b', 5}, {'e', 10}, {'f', 10} };
    for (auto el : mymap)
    {
        std::cout << el.first << " " << el.second << '\n';
    }
}
```

说明。映射元素是键值对。这些对由可以存储一对值的 std::pair 类模板表示。因此，映射元素的类型是 std::pair<char, int>。在映射容器中，键是唯一的，而值不必是唯一的。我们在初始化列表 [] 中使用键值对初始化映射。使用基于范围的 for 循环，我们遍历映射元素：要访问对中的键，我们使用对的 .first 成员函数，它表示对中的第一个元素，在我们的示例中即键。同样，我们使用对的 .second 成员函数访问第二个元素，它表示映射元素的值。

### 39.10 向映射中插入元素

编写一个程序，定义一个字符串和整型的映射。使用映射的 insert() 成员函数向映射中插入一个元素。然后使用映射的 operator [] 向映射中插入另一个键值元素。之后打印映射内容。

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<std::string, int> mymap = { {"red", 1}, {"green", 20},
                                         {"blue", 15} };
    mymap.insert({ "magenta", 4 });
    mymap["yellow"] = 5;

    for (const auto& el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

使用映射的 [] 运算符时，存在两种场景。[] 运算符中的键存在于映射中。这意味着我们可以使用它来更改元素的值。键不存在。在这种情况下，使用映射的 operator [] 时，键值会被插入到映射中。这正是我们的 mymap["yellow"] = 5; 语句的情况。

请记住，映射是图，映射的元素基于键进行排序。由于我们的键是字符串，因此顺序不一定是我们在初始化列表中提供的顺序。

例如，如果我们有一个 int 和 string 的映射，并在初始化列表中提供已排序的 int 键，那么打印元素时的顺序将相同：

```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> mymap = { {1, "First"}, {2, "Second"},
                                        {3, "Third"}, {4, "Fourth"} };

    for (const auto& el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

### 39.11 从映射中搜索和删除元素

编写一个程序，定义一个整型和字符串的映射。使用映射的 find() 成员函数按键搜索元素。如果找到该元素，则删除它。打印映射内容。





```cpp
#include <iostream>
#include <map>
#include <string>

int main()
{
    std::map<int, std::string> mymap = { {1, "First"}, {2, "Second"},
        {3, "Third"}, {4, "Fourth"} };
    int findbykey = 2;
    auto foundit = mymap.find(findbykey);

    if (foundit != mymap.end())
    {
        std::cout << "Key found." << '\n';
        std::cout << "Deleting the element..." << '\n';
        mymap.erase(foundit);
    }
    else
    {
        std::cout << "Key not found." << '\n';
    }

    for (const auto& el : mymap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

### 39.12 Lambda 表达式

编写一个程序，定义一个整数向量。使用 `std::sort` 函数和用户提供的 lambda 函数作为谓词，将向量按降序排列。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 15 };
    std::sort(std::begin(v), std::end(v), [](int x, int y) { return x > y; });
    for (const auto& el : v)
    {
        std::cout << el << '\n';
    }
}
```

## 第 39 章 练习

编写一个程序，定义一个整数向量。使用 `std::count_if` 函数和用户提供的 lambda 函数仅计算偶数。

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 5, 10, 4, 1, 3, 8 };
    int mycount = std::count_if(std::begin(v), std::end(v), [](int x)
    {return x % 2 == 0; });
    std::cout << "The number of even numbers is: " << mycount;
}
```

编写一个程序，定义一个可以捕获并修改 main() 函数内定义的变量的局部 lambda 表达式：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    std::cout << "The value of a local variable is: " << x << '\n';
    auto mylambda = [&x](){ x++; };
    mylambda();
    std::cout << "Lambda captured and changed the local variable to: "
    << x << '\n';
}
```

## 第 40 章

## C++ 标准

C++ 是一种 ISO 标准化的编程语言。存在不同的 C++ 标准：

- C++98
- C++03
- C++11
- C++14
- C++17
- C++20

凡是从 C++11 开始的标准都被称为“现代 C++”。这些标准以极大的技术细节定义了语言。它们也作为 C++ 编译器编写者的手册。这是一套令人眼花缭乱的规则和规范。C++ 标准可以购买，或者可以免费下载草稿版本。这些草稿与最终的 C++ 标准非常相似。当 C++ 代码可以成功地在不同平台（机器或编译器）上传输和编译，并且 C++ 实现紧密遵循标准时，我们说该代码是可移植的。这通常被称为可移植 C++。

用大括号括起来的标准代表所谓的“现代 C++”。每个标准都描述了语言并引入新的语言和库特性。它还可能对现有规则进行更改。我们将描述这些标准中的每一个中的显著特性。

### 40.1 C++11

C++11 是一个 ISO C++ 标准，发布于 2011 年。若要针对该标准进行编译，如果使用 g++ 或 clang，请在命令行编译字符串中添加 `-std=c++11` 标志。如果使用 Visual Studio，请选择 Project / Options / Configuration Properties / C/C++ / Language / C++ Language Standard 并选择 C++11。新版 Visual Studio 已原生支持此标准。我们在前面的章节中已经描述过 C++11 的显著特性，这里将再次简要回顾，并介绍一些新特性：

#### 40.1.1 自动类型推导

该标准引入了 auto 关键字，它根据变量的初始化器推导变量的类型：

```cpp
int main()
{
    auto mychar = 'A';
    auto myint = 123 + 456;
    auto mydouble = 456.789;
}
```

#### 40.1.2 基于范围的循环

基于范围的循环允许我们遍历范围，例如 C++ 标准库容器：

```cpp
#include <iostream>
#include <vector>

int main()
{
    std::vector<int> v = { 10, 20, 40, 5, -20, 75 };
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

基于范围的 for 循环采用以下形式：for ( type element : container )。读作：对容器中的每个元素（执行某些操作）。

#### 40.1.3 初始化列表

初始化列表由花括号 { } 表示，允许我们以统一的方式初始化对象。

我们可以初始化单个对象：

```cpp
int main()
{
    int x{ 123 };
    int y = { 456 };
    double d{ 3.14 };
}
```

以及容器：

```cpp
#include <vector>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
}
```

列表初始化还可防止缩窄转换。如果我们尝试在初始化列表中用 double 值初始化整数对象，编译将失败：

```cpp
int main()
{
    int x = { 123.45 }; // Error, does not allow narrowing
}
```

初始化对象时，应优先使用初始化列表 {} 而非旧式圆括号 ()。

#### 40.1.4 移动语义

C++11 标准为类引入了移动语义。我们可以通过从其他对象移动数据来初始化我们的对象。这是通过移动构造函数和移动赋值运算符实现的。两者都接受所谓的右值引用作为参数。左值是可以用于赋值操作左侧的表达式。右值是可以用于赋值操作右侧的表达式。右值引用的签名为 some_type&&。要将表达式转换为右值引用，我们使用 std::move 函数。简单的移动构造函数和移动赋值签名如下：

```cpp
class MyClass
{
public:
    MyClass(MyClass&& otherobject) // move constructor
    {
        //implement the move logic here
    }

    MyClass& operator=(MyClass&& otherobject) // move assignment operator
    {
        // implement the copy logic here
        return *this;
    }
};
```

#### 40.1.5 Lambda 表达式

Lambda 表达式是匿名函数对象。它们允许我们编写一小段代码片段，用作标准库函数的谓词。Lambda 具有捕获列表，由 [] 标记，我们可以在其中按引用或按值捕获局部变量；带有可选参数的参数列表，由 () 标记；以及 Lambda 体，由 {} 标记。一个空的 Lambda 看起来像 [] () {};。下面是一个使用 Lambda 作为谓词仅计算集合中偶数的简单示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto counteven = std::count_if(std::begin(v), std::end(v),
        [](int x) {return x % 2 == 0; }); // lambda expression
    std::cout << "The number of even vector elements is: " << counteven;
}
```

#### 40.1.6 constexpr 说明符

constexpr 说明符承诺变量或函数可以在编译时求值。如果表达式无法在编译时求值，编译器将发出错误：

```cpp
int main()
{
    constexpr int n = 123;        //OK, 123 is a compile-time constant
                                  // expression
    constexpr double d = 456.78;  //OK, 456.78 is a compile-time constant
                                  // expression
    constexpr double d2 = d;      //OK, d is a constant expression
    int x = 123;
    constexpr int n2 = x;         //compile-time error
    // the value of x is not known during
    // compile-time
}
```

#### 40.1.7 作用域枚举

C++11 标准引入了作用域枚举。与旧枚举不同，作用域枚举不会将其名称泄漏到周围作用域。作用域枚举具有以下签名：`enum class Enumerator_Name [value1, value2 etc]`。作用域枚举的简单示例如下：

```cpp
enum class MyEnum
{
    myFirstvalue,
    mysecondvalue,
    mythirdvalue
};
int main()
{
    MyEnum myenum = MyEnum::myfirstvalue;
}
```

#### 40.1.8 智能指针

智能指针指向对象，当指针超出作用域时，对象会被销毁。这使它们变得“智能”，意味着我们不必担心手动释放已分配的内存。智能指针为我们完成所有繁重工作。

智能指针有两种：带有 `std::unique_ptr<type>` 签名的唯一指针和带有 `std::shared_ptr<type>` 签名的共享指针。两者的区别在于，只能有一个唯一指针指向对象。相比之下，可以有多个共享指针指向对象。当唯一指针超出作用域时，对象会被销毁，内存将被


已释放。当指向我们对象的最后一个共享指针离开作用域时，对象会被销毁。内存会被释放。

唯一指针示例：

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::unique_ptr<int> p(new int{ 123 });
    std::cout << *p;
} // p goes out of scope here, the memory gets deallocated, the object gets
// destroyed
```

唯一指针不能被复制，只能被移动。要拥有多个指向同一对象的共享指针，我们可以这样写：

```cpp
#include <iostream>
#include <memory>

int main()
{
    std::shared_ptr<int> p1(new int{ 123 });
    std::shared_ptr<int> p2 = p1;
    std::shared_ptr<int> p3 = p1;
} // when the last shared pointer goes out of scope, the memory gets
// deallocated
```

共享指针可以被复制。据说它们共享对象的所有权。当最后一个共享指针离开作用域时，被指向的对象会被销毁，内存会被释放。

#### 40.1.9 std::unordered_set

std::unordered_set 是一个允许常数时间插入、搜索和删除元素的容器。该容器实现为链表桶的数组。每个元素的哈希值会被计算，对象会根据哈希值被放入适当的桶中。对象本身没有任何特定顺序。要定义一个无序集合，我们需要包含 <unordered_set> 头文件。示例：

```cpp
#include <iostream>
#include <unordered_set>

int main()
{
    std::unordered_set<int> myunorderedset = { 1, 2, 5, -4, 7, 10 };
    for (auto el : myunorderedset)
    {
        std::cout << el << '\n';
    }
}
```

## 第 40 章 C++ 标准

值未排序但唯一。要向无序集合中插入单个或多个值，我们使用 insert() 成员函数：

```cpp
#include <iostream>
#include <unordered_set>

int main()
{
    std::unordered_set<int> myunorderedset = { 1, 2, 5, -4, 7, 10 };
    myunorderedset.insert(6); // insert a single value
    myunorderedset.insert({ 8, 15, 15, 20 }); // insert multiple values
    for (auto el : myunorderedset)
    {
        std::cout << el << '\n';
    }
}
```

要从无序集合中删除一个值，我们使用 erase() 成员函数：

```cpp
#include <iostream>
#include <unordered_set>

int main()
{
    std::unordered_set<int> myunorderedset = { 1, 2, 5, -4, 7, 10 };
    myunorderedset.erase(-4); // erase a single value
    for (auto el : myunorderedset)
    {
        std::cout << el << '\n';
    }
}
```

#### 40.1.10 std::unordered_map

与 std::unordered_set 类似，还有 std::unordered_map，一个具有唯一键的键值对无序容器。该容器也允许快速插入、搜索和删除元素。该容器也实现为桶。哪个元素进入哪个桶取决于元素的键的哈希值。要定义一个无序映射，我们包含 <unordered_map> 头文件。示例：

```cpp
#include <iostream>
#include <unordered_map>

int main()
{
    std::unordered_map<char, int> myunorderedmap = { {'a', 1}, {'b', 2},
    {'c', 5} };
    for (auto el : myunorderedmap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

这里我们使用键值对初始化一个无序映射。在基于范围的 for 循环中，我们同时打印键和值。映射元素是对。对具有用于访问键的 first 成员函数和用于访问值的 second 成员函数。要向映射中插入元素，我们可以使用 insert() 成员函数：

```cpp
#include <iostream>
#include <unordered_map>

int main()
{
    std::unordered_map<char, int> myunorderedmap = { {'a', 1}, {'b', 2},
                                                     {'c', 5 } };
    myunorderedmap.insert( {'d', 10 });
    for (auto el : myunorderedmap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

## 第 40 章 C++ 标准

我们也可以使用映射的 operator [] 来插入元素。通常，此运算符用于通过键访问元素值。但是，如果键不存在，该运算符会向映射中插入一个新元素：

```cpp
#include <iostream>
#include <unordered_map>

int main()
{
    std::unordered_map<char, int> myunorderedmap = { {'a', 1}, {'b', 2},
                                                     {'c', 5 } };
    myunorderedmap['b'] = 4; // key exists, change the value
    myunorderedmap['d'] = 10; // key does not exist, insert the new element
    for (auto el : myunorderedmap)
    {
        std::cout << el.first << ' ' << el.second << '\n';
    }
}
```

#### 40.1.11 std::tuple

虽然 std::pair 只能容纳两个值，但 std::tuple 包装器可以容纳多于两个值。要使用元组，我们需要包含 <tuple> 头文件。要访问某个元组元素，我们使用 std::get<index>(tuple_name) 函数：

```cpp
#include <iostream>
#include <utility>
#include <tuple>

int main()
{
    std::tuple<char, int, double> mytuple = { 'a', 123, 3.14 };
    std::cout << "The first element is: " << std::get<0>(mytuple) << '\n';
    std::cout << "The second element is: " << std::get<1>(mytuple) << '\n';
    std::cout << "The third element is: " << std::get<2>(mytuple) << '\n';
}
```

我们可以使用 std::make_tuple 函数创建一个元组：

```cpp
#include <iostream>
#include <tuple>
#include <string>

int main()
{
    auto mytuple = std::make_tuple<int, double, std::string>(123, 3.14,
    "Hello World.");
    std::cout << "The first tuple element is: " << std::get<0>(mytuple)
    << '\n';
    std::cout << "The second tuple element is: " << std::get<1>(mytuple)
    << '\n';
    std::cout << "The third tuple element is: " << std::get<2>(mytuple)
    << '\n';
}
```

与其输入冗长的元组类型（即 std::tuple<int, double, std::string>），我们使用 auto 说明符来让编译器为我们推导类型名。

#### 40.1.12 static_assert

static_assert 指令在编译时检查静态（constexpr）条件。如果条件为假，该指令会导致编译失败并显示错误消息。示例：

```cpp
int main()
{
    constexpr int x = 123;
    static_assert(x == 456, "The constexpr value is not 456.");
}
```

在这里，static_assert 在编译时检查 x 的值是否等于 456。由于不相等，编译将失败并显示消息 "The constexpr value is not 456."。我们可以将 static_assert 视为在编译时测试代码的一种方式。这也是一种测试 constexpr 表达式的值是否符合我们预期的整洁方法。

## 第 40 章 C++ 标准

#### 40.1.13 并发简介

C++11 标准引入了用于处理线程的设施。要启用多线程，我们需要在使用 g++ 和 clang 命令行编译时添加 -pthreads 标志。示例：

```
g++ -std=c++11 -Wall -pthread source.cpp
```

使用 clang 时将是：

```
clang++ -std=c++11 -Wall -pthread source.cpp
```

当我们编译并链接源代码程序时，会生成一个可执行文件。当我们启动可执行文件时，程序会被加载到内存中并开始运行。这个运行中的程序称为进程。当我们启动多个可执行文件时，可以拥有多个进程。每个进程都有自己的内存和地址空间。在一个进程中，可以有多个线程。什么是线程？线程或执行线程是操作系统的一种机制，允许我们并发/同时执行多段代码。

例如，我们可以使用线程并发执行多个函数。在更广义的意义上，并发也可以表示并行。线程是进程的一部分。一个进程可以派生一个或多个线程。线程共享相同的内存，因此可以使用此共享内存相互通信。

要创建线程对象，我们使用 `<thread>` 头文件中的 `std::thread` 类模板。一旦定义，线程就开始执行。要创建一个在函数内执行代码的线程，我们将函数名作为参数提供给线程构造函数。示例：

```cpp
#include <iostream>
#include <thread>

void function1()
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "Executing function1." << '\n';
    }
}
```

```cpp
int main()
{
    std::thread t1{ function1 }; // create and start a thread
    t1.join(); // wait for the t1 thread to finish
}
```

在这里，我们定义了一个名为 t1 的线程，它执行函数 function1。我们将函数名作为第一个参数提供给 std::thread 构造函数。可以说，我们的程序现在有一个主线程，即 main() 函数本身，还有一个从主线程创建的 t1 线程。join() 成员函数说：“嘿，主线程，请在继续你的工作之前等待我完成我的工作”。如果我们省略 join() 函数，主线程会在 t1 线程完成其工作之前就执行完毕。我们通过将子线程与主线程连接来避免这种情况。

如果我们的函数接受参数，我们可以在构造 std::thread 对象时传递这些参数：

```cpp
#include <iostream>
#include <thread>
#include <string>

void function1(const std::string& param)
{
```




```cpp
for (int i = 0; i < 10; i++)
{
    std::cout << "Executing function1, " << param << '\n';
}

int main()
{
    std::thread t1( function1, "Hello World from a thread." );
    t1.join();
}
```

## 第 40 章 C++ 标准

我们可以通过构造多个 std::thread 对象在程序/进程中生成多个线程。下面是一个示例，其中两个线程并发/同时执行两个不同的函数：

```cpp
#include <iostream>
#include <thread>

void function1()
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "Executing function1." << '\n';
    }
}

void function2()
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "Executing function2." << '\n';
    }
}

int main()
{
    std::thread t1{ function1 };
    std::thread t2{ function2 };

    t1.join();
    t2.join();
}
```

此示例创建两个线程，并发执行两个不同的函数。function1 的代码在线程 t1 中执行，function2 的代码在名为 t2 的独立线程中执行。

我们也可以让多个线程并发执行来自同一函数的代码：

```cpp
#include <iostream>
#include <thread>
#include <string>

void myfunction(const std::string& param)
{
    for (int i = 0; i < 10; i++)
    {
        std::cout << "Executing function from a " << param << '\n';
    }
}

int main()
{
    std::thread t1{ myfunction, "Thread 1" };
    std::thread t2{ myfunction, "Thread 2" };
    t1.join();
    t2.join();
}
```

线程有时需要访问同一个对象。在我们的示例中，两个线程都在访问全局 std::cout 对象以输出数据。这可能会成为一个问题。同时从两个不同的线程访问 std::cout 对象会允许一个线程向其中写入一点内容，然后另一个线程插入并向其中写入一点内容，最终控制台窗口中可能会出现一些奇怪的文本：

ExecutingExecutingfunction1.Executingfunction2.

这意味着我们需要以某种方式同步对共享 std::cout 对象的访问。当一个线程正在向其写入时，我们需要确保其他线程不向其写入。

我们通过锁定和解锁互斥量来实现这一点。互斥量由 <mutex> 头文件中的 std::mutex 类模板表示。互斥量是一种在多个线程之间同步对共享对象访问的方式。一个线程在锁定互斥量后拥有该互斥量，然后执行对共享数据的访问，并在不再需要访问共享数据时解锁互斥量。这确保同一时间只有一个线程可以访问共享对象，在我们的例子中，该共享对象就是 std::cout。

## 第 40 章 C++ 标准

下面是一个示例，其中两个线程执行相同的函数，并通过锁定和解锁互斥量来保护对 std::cout 对象的访问：

```cpp
#include <iostream>
#include <thread>
#include <string>
#include <mutex>

std::mutex m; // will guard std::cout

void myfunction(const std::string& param)
{
    for (int i = 0; i < 10; i++)
    {
        m.lock();
        std::cout << "Executing function from a " << param << "\n";
        m.unlock();
    }
}

int main()
{
    std::thread t1{ myfunction, "Thread 1" };
    std::thread t2{ myfunction, "Thread 2" };
    t1.join();
    t2.join();
}
```

我们可能会忘记手动解锁互斥量。更好的方法是改用 `std::lock_guard` 函数。它会锁定互斥量，并且一旦超出作用域，就会自动解锁互斥量。示例：

```cpp
#include <iostream>
#include <thread>
#include <string>
#include <mutex>

std::mutex m; // will guard std::cout
void myfunction(const std::string& param)
{
    for (int i = 0; i < 10; i++)
    {
        std::lock_guard<std::mutex> lg(m);
        std::cout << "Executing function from a " << param << '\n';
    } // lock_guard goes out of scope here and unlocks the mutex
}
int main()
{
    std::thread t1{ myfunction, "Thread 1" };
    std::thread t2{ myfunction, "Thread 2" };
    t1.join();
    t2.join();
}
```

#### 40.1.17 默认和删除函数

如果我们不提供默认构造函数，编译器会为我们生成一个，这样我们就可以写：

```cpp
class MyClass
{
};
int main()
{
    MyClass o; // OK, there is an implicitly defined default constructor
}
```

## 第 40 章 C++ 标准

但是，在某些情况下，默认构造函数不会被隐式生成。例如，当我们为类定义拷贝构造函数时，默认构造函数会被隐式删除。示例：

```cpp
#include <iostream>

class MyClass
{
public:
    MyClass(const MyClass& other)
    {
        std::cout << "Copy constructor invoked.";
    }
};
int main()
{
    MyClass o; // Error, there is no default constructor
}
```

为了强制实例化默认的编译器生成的构造函数，我们在其声明中提供 =default 说明符。示例：

```cpp
#include <iostream>
class MyClass
{
public:
    MyClass() = default; // defaulted member function
    MyClass(const MyClass& other)
    {
        std::cout << "Copy constructor invoked.";
    }
};

int main()
{
    MyClass o; // Now OK, the defaulted default constructor is there
    MyClass o2 = o; // Invoking the copy constructor
}
```

当用于成员函数时，=default 说明符的意思是：无论语言规则如何，我都希望这个默认成员函数存在。我不希望它被隐式禁用。

同样，如果我们想禁用某个成员函数，我们使用 =delete 说明符。要禁用拷贝构造函数和拷贝赋值，我们会写：

```cpp
#include <iostream>
class MyClass
{
public:
    MyClass()
    {
        std::cout << "Default constructor invoked.";
    }

    MyClass(const MyClass& other) = delete; // delete the copy constructor
    MyClass& operator=(const MyClass& other) = delete; // delete the copy
    // assignment operator
};

int main()
{
    MyClass o0; // OK
    MyClass o2 = o0; // Error, a call to deleted copy constructor
    MyClass o3;
    o3 = o0; // Error, a call to deleted copy assignment operator
}
```

这些说明符主要用于我们希望：

- a. 当我们使用 =default; 表达式时，强制实例化隐式定义的成员函数，如构造函数和赋值运算符
- b. 使用 =delete; 表达式禁用隐式定义的成员函数的实例化

这些表达式也可以用于其他函数。

## 第 40 章 C++ 标准

#### 40.1.15 类型别名

类型别名是现有类型的用户提供名称。如果我们想为现有类型使用不同的名称，我们写：using my_type_name = existing_type_name;

示例：

```cpp
#include <iostream>
#include <string>
#include <vector>
using MyInt = int;
using MyString = std::string;
using MyVector = std::vector<int>;
int main()
{
    MyInt x = 123;
    MyString s = "Hello World";
    MyVector v = { 1, 2, 3, 4, 5 };
}
```

### 40.2 C++14

C++14 是 2014 年发布的 ISO C++ 标准。它为语言和标准库带来了一些新增内容，但主要是对 C++11 标准的补充和修正。当我们说要使用 C++11 标准时，我们实际想要的是 C++14 标准。以下是 C++14 的一些新特性。

要编译 C++14，如果使用 g++ 或 clang 编译器，请在命令行编译字符串中添加 -std=c++14 标志。在 Visual Studio 中，选择“项目 / 选项 / 配置属性 / C/C++ / 语言 / C++ 语言标准”，然后选择 C++14。

#### 40.2.1 二进制字面量

值由字面量表示。到目前为止，我们提到了三种不同的整数字面量：十进制、十六进制和八进制，如下面的示例所示：

```cpp
int main()
{
    int x = 10;
    int y = 0xA;
    int z = 012;
}
```

这三个变量的值均为 10，由不同的数字字面量表示。C++14 标准引入了第四种整数字面量，称为二进制字面量。使用二进制字面量，我们可以以二进制形式表示值。该字面量带有 0b 前缀，后跟一系列表示值的 0 和 1。要将数字 10 表示为二进制字面量，我们写：

```cpp
int main()
{
    int x = 0b101010
```



```
}
```

著名的数字 42 的二进制形式如下：

```
int main()
{
    int x = 0b1010;
}
```

> **请务必记住** 值即值；它们是内存中某些比特和字节的序列。可能不同的是值的表示形式。值有十进制、十六进制、八进制和二进制表示形式。同一事物的这些不同形式对我们人类来说可能很重要。对机器来说，一切都是比特和字节、晶体管和电流。

## 第 40 章 C++ 标准

#### 40.2.2 数字分隔符

在 C++14 中，我们可以使用单引号分隔数字，以使其更易读：

```
int main()
{
    int x = 100'000'000;
}
```

编译器会忽略这些引号。分隔符仅为了我们的便利而存在，例如，将大数字拆分为更易读的段落。

#### 40.2.3 函数的 auto

我们可以根据 return 语句的值来推断函数类型：

```
auto myintfn() // integer
{
    return 123;
}
```

```
auto mydoublefn() // double
{
    return 3.14;
}
int main()
{
    auto x = myintfn(); // int
    auto d = mydoublefn(); // double
}
```

#### 40.2.4 泛型 Lambda

现在我们可以在 Lambda 函数中使用 auto 参数。参数的类型将从提供给 Lambda 函数的值中推断出来。这也被称为泛型 Lambda：

```
#include <iostream>
int main()
{
    auto mylambda = [](auto p) {std::cout << "Lambda parameter: " << p << '\n'; };
    mylambda(123);
    mylambda(3.14);
}
```

#### 40.2.5 std::make_unique

C++14 引入了 std::make_unique 函数用于创建唯一指针。它在 <memory> 头文件中声明。创建唯一指针时，优先使用此函数而非原始 new 运算符：

```
#include <iostream>
#include <memory>

class MyClass
{
private:
    int x;
    double d;
public:
    MyClass(int xx, double dd)
        : x{ xx }, d{ dd } {}
    void printdata() { std::cout << "x: " << x << " , d: " << d; }
};
```

## 第 40 章 C++ 标准

```
int main()
{
    auto p = std::make_unique<MyClass>(123, 456.789);
    p->printdata();
}
```

### 40.3 C++17

C++17 标准引入了新的语言和库特性，并更改了一些语言规则。

#### 40.3.1 嵌套命名空间

还记得我们说过可以有嵌套命名空间吗？我们可以将一个命名空间放入另一个命名空间中。我们过去使用以下方式来嵌套命名空间：

```
namespace MyNameSpace1
{
    namespace MyNameSpace2
    {
        namespace MyNameSpace3
        {
            // some code
        }
    }
}
```

C++17 标准允许我们使用命名空间解析运算符来嵌套命名空间。上述示例现在可以重写为：

```
namespace MyNameSpace1::MyNameSpace2::MyNameSpace3
{
    // some code
}
```

#### 40.3.2 constexpr Lambda

Lambda 现在可以是常量表达式，这意味着它们可以在编译时求值：

```
int main()
{
    constexpr auto mylambda = [](int x, int y) { return x + y; };
    static_assert(mylambda(10, 20) == 30, "The lambda condition is not true.");
}
```

将 constexpr 说明符放在 Lambda 本身中的等效示例如下：

```
int main()
{
    auto mylambda = [](int x, int y) constexpr { return x + y; };
    static_assert(mylambda(10, 20) == 30, "The lambda condition is not true.");
}
```

在早期的 C++ 标准中并非如此。

#### 40.3.3 结构化绑定

结构化绑定将变量名绑定到编译时已知表达式的元素上，例如数组或映射。如果我们想让多个变量获取表达式元素的值，则使用结构化绑定。语法是：

```
auto [myvar1, myvar2, myvar3] = some_expression;
```

将三个变量绑定为三个数组元素别名的简单示例如下：

```
int main()
{
    int arr[] = { 1, 2, 3 };
    auto [myvar1, myvar2, myvar3] = arr;
}
```

现在我们定义了三个整型变量。这些变量分别拥有数组元素的值 1、2、3。这些变量是数组元素的副本。对变量的更改不会影响数组元素本身：

```
#include <iostream>

int main()
{
    int arr[] = { 1, 2, 3 };
    auto [myvar1, myvar2, myvar3] = arr;
    myvar1 = 10;
    myvar2 = 20;
    myvar3 = 30;

    for (auto el : arr)
    {
        std::cout << el << ' ';
    }
}
```

我们可以使用 auto& 语法创建引用类型的结构化绑定。这意味着变量现在是数组元素的引用，对变量的更改也会更改数组元素：

```
#include <iostream>

int main()
{
    int arr[] = { 1, 2, 3 };
    auto& [myvar1, myvar2, myvar3] = arr;
    myvar1 = 10;
    myvar2 = 20;
    myvar3 = 30;
    for (auto el : arr)
    {
        std::cout << el << ' ';
    }
}
```

这是将多个变量引入并绑定到某些容器类似表达式元素的绝佳方式。

#### 40.3.4 std::filesystem

std::filesystem 库允许我们处理系统上的文件、路径和文件夹。该库通过 <filesystem> 头文件声明。路径可以表示文件路径和文件夹路径。要检查给定文件夹是否存在，我们使用：

```
#include <iostream>
#include <filesystem>

int main()
{
    std::filesystem::path folderpath = "C:\\MyFolder\\";
    if (std::filesystem::exists(folderpath))
    {
        std::cout << "The path: " << folderpath << " exists.";
    }
    else
    {
        std::cout << "The path: " << folderpath << " does not exist.";
    }
}
```

同样，我们可以使用 std::filesystem::path 对象来检查文件是否存在：

## 第 40 章 C++ 标准

```
#include <iostream>
#include <filesystem>

int main()
{
    std::filesystem::path folderpath = "C:\\MyFolder\\myfile.txt";
    if (std::filesystem::exists(folderpath))
    {
        std::cout << "The file: " << folderpath << " exists.";
    }
    else
    {
        std::cout << "The file: " << folderpath << " does not exist.";
    }
}
```

要遍历文件夹元素，我们使用 std::filesystem::directory_iterator 迭代器：

```
#include <iostream>
#include <filesystem>

int main()
{
    auto myfolder = "C:\\MyFolder\\";
    for (auto el : std::filesystem::directory_iterator(myfolder))
    {
        std::cout << el.path() << '\n';
    }
}
```

在这里，我们遍历目录条目，并使用 .path() 成员函数打印每个元素的完整路径。

对于 Linux，我们需要调整路径并使用以下内容：

```
#include <iostream>
#include <filesystem>

int main()
{
    auto myfolder = "MyFolder/";
    for (auto el : std::filesystem::recursive_directory_iterator(myfolder))
    {
        std::cout << el.path() << '\n';
    }
}
```

要递归遍历文件夹元素，我们使用 std::filesystem::recursive_directory_iterator。这允许我们递归遍历文件夹中的所有子文件夹。在 Windows 上，我们将使用：

```
#include <iostream>
#include <filesystem>

int main()
{
    auto myfolder = "C:\\MyFolder\\";
    for (auto el : std::filesystem::recursive_directory_iterator(myfolder))
    {
        std::cout << el.path() << '\n';
    }
}
```

在 Linux 和类似操作系统上，我们将使用以下路径：

```
#include <iostream>
#include <filesystem>

int main()
{
    auto myfolder = "MyFolder/";
    for (auto el : std::filesystem::directory_iterator(myfolder))
    {
        std::cout << el.path() << '\n';
    }
}
```

以下是 std::filesystem 命名空间内的一些有用实用函数：

- std::filesystem::create_directory 用于创建目录
- std::filesystem::copy 用于复制文件和目录
- std::filesystem::remove 用于删除文件或空文件夹
- std::filesystem::remove_all 用于删除文件夹和子文件夹

#### 40.3.5 std::string_view

从 CPU 使用率来看，复制数据可能是一项代价高昂的操作。将子字符串作为函数参数传递需要复制子字符串。这是一项代价高昂的操作。string_view 类模板旨在纠正这一问题。

string_view 是字符串或子字符串的非拥有视图。它是对内存中已存在内容的引用。它被实现为指向某个字符序列的指针加上该序列的大小。使用这种结构，我们可以高效地解析字符串。

std::string_view 在 <string_view> 头文件中声明。要从现有字符串创建 string_view，我们编写：

```
#include <iostream>
#include <string>
#include <string_view>

int main()
{



std::string s = "Hello World.";
std::string_view sw(s);
std::cout << sw;
}

要为前五个字符的子字符串创建 string_view，我们使用不同的构造函数重载。这个 string_view 构造函数接受指向第一个字符串元素的指针和子字符串的长度：

```
#include <iostream>
#include <string>
#include <string_view>

int main()
{
    std::string s = "Hello World.";
    std::string_view sw(s.c_str(), 5);
    std::cout << sw;
}
```

创建 string_view 后，我们可以使用其成员函数。要从 string_view 创建子字符串，我们使用 .substr() 成员函数。要创建子字符串，我们提供起始位置索引和长度。要创建前五个字符的子字符串，我们使用：

```
#include <iostream>
#include <string>
#include <string_view>

int main()
{
    std::string s = "Hello World.";
    std::string_view sw(s);
    std::cout << sw.substr(0, 5);
}
```

string_view 允许我们解析（而非修改）内存中已有的数据，而无需复制数据。这些数据由另一个字符串或字符数组对象所有。

#### 40.3.6 std::any

std::any 容器可以保存任意类型的单个值。该容器在头文件中声明。示例：

```
#include <any>

int main()
{
    std::any a = 345.678;
    std::any b = true;
    std::any c = 123;
}
```

## CHAPTER 40 C++ STANDARDS

要以安全方式访问 std::any 对象的值，我们使用 std::any_cast 函数将其转换为我们选择的类型：

```
#include <iostream>
#include <any>

int main()
{
    std::any a = 123;
    std::cout << "Any accessed as an integer: " << std::any_cast<int>(a)
        << '\n';
    a = 456.789;
    std::cout << "Any accessed as a double: " << std::any_cast<double>(a)
        << '\n';
    a = true;
    std::cout << "Any accessed as a boolean: " << std::any_cast<bool>(a)
        << '\n';
}
```

重要，如果我们尝试将例如 123 转换为 double 类型，`std::any_cast` 会抛出异常。该函数仅执行类型安全的转换。另一个 `std::any` 成员函数是 `has_value()`，用于检查 `std::any` 对象是否包含一个值：

```
#include <iostream>
#include <any>
int main()
{
    std::any a = 123;
    if (a.has_value())
    {
        std::cout << "Object a contains a value." << '\n';
    }
}
```

```
std::any b{};
if (b.has_value())
{
    std::cout << "Object b contains a value." << '\n';
}
else
{
    std::cout << "Object b does not contain a value." << '\n';
}
}
```

#### 40.3.7 std::variant

C++ 中还有一种称为 union 的数据类型。union 是一种不同类型的数据成员占据相同内存的类型。同一时间只能访问一个数据成员。union 在内存中的大小等于其最大数据成员的大小。从某种意义上说，数据成员是重叠的。要在 C++ 中定义 union 类型，我们写：

```
union MyUnion
{
    char c;    // one byte
    int x;     // four bytes
    double d;  // eight bytes
};
```

这里我们声明了一个可以保存字符、整数或双精度浮点数的 union 类型。这个 union 的大小等于其最大数据成员 double 的大小，根据实现不同，可能是八个字节。虽然 union 声明了多个数据成员，但任何给定时间它只能保存一个成员的值。这是因为所有数据成员共享相同的内存位置。并且我们只能访问最后一次写入的成员。示例：

```
#include <iostream>
union MyUnion
{
```

## CHAPTER 40 C++ STANDARDS

```
char c;    // one byte
int x;     // four bytes
double d;  // eight bytes
};
int main()
{
    MyUnion o;
    o.c = 'A';
    std::cout << o.c << '\n';
    // accessing o.x or o.d is undefined behavior at this point
    o.x = 123;
    std::cout << o.c;
    // accessing o.c or o.d is undefined behavior at this point
    o.d = 456.789;
    std::cout << o.c;
```

```
// accessing o.c or o.x is undefined behavior at this point
}
```

C++17 引入了一种使用来自 <variant> 头文件的 std::variant 类模板来处理 union 的新方式。这个类模板提供了一种存储和访问 union 的类型安全方式。要使用 std::variant 声明一个 variant，我们会写：

```
#include <variant>
int main()
{
    std::variant<char, int, double> myvariant;
}
```

这个示例定义了一个可以保存三种类型的 variant。当我们向 variant 初始化或赋值时，会选择一个合适的类型。例如，如果我们用字符值初始化 variant，那么 variant 当前将保存一个 char 数据成员。此时访问其他成员会抛出异常。示例：

```
#include <iostream>
#include <variant>
int main()
{
    std::variant<char, int, double> myvariant{ 'a' }; // variant now holds
    // a char
    std::cout << std::get<0>(myvariant) << '\n'; // obtain a data member by
    // index
    std::cout << std::get<char>(myvariant) << '\n'; // obtain a data member
    // by type
    myvariant = 1024; // variant now holds an int
    std::cout << std::get<1>(myvariant) << '\n'; // by index
    std::cout << std::get<int>(myvariant) << '\n'; // by type
}
```

```
myvariant = 123.456; // variant now holds a double
}
```

我们可以使用 `std::get<index_number>(variant_name)` 函数按索引访问 variant 值。或者我们可以使用 `std::get<type_name>(variant_name)` 按类型名访问 variant 值。如果我们尝试访问错误的类型或错误的索引成员，将引发类型为 `const std::bad_variant_access` 的异常。示例：

```
#include <iostream>
#include <variant>

int main()
{
    std::variant<int, double> myvariant{ 123 }; // variant now holds an int
    std::cout << "Current variant: " << std::get<int>(myvariant) << '\n';

    try
    {
        std::cout << std::get<double>(myvariant) << '\n'; // exception is
        // raised
    }
```

## CHAPTER 40 C++ STANDARDS

```
catch (const std::bad_variant_access& ex)
{
    std::cout << "Exception raised. Description: " << ex.what();
}
}
```

我们定义了一个可以保存 int 或 double 的 variant。我们用类型为 int 的 123 字面量初始化 variant。因此现在我们的 variant 保存一个 int 数据成员。我们可以使用索引 0 或提供给 `std::get` 函数的类型名来访问该成员。然后我们尝试访问类型为 double 的错误数据成员。将引发异常。该异常的特定类型是 `std::bad_variant_access`。在 catch 块中，我们通过解析我们命名为 `ex` 的参数来处理异常。该参数的类型是 `std::bad_variant_access`，它具有一个 `.what()` 成员函数，用于提供异常的简短描述。

### 40.4 C++20

C++20 标准承诺为语言带来一些重大新增功能。据说它对现有标准的影响将与 C++11 对 C++98/C++03 标准的影响一样大。在撰写本文时，C++20 标准预计将在 2020 年 5 月左右获得批准。完整的实现和编译器支持应随之而来。以下一些内容乍一看可能令人生畏，尤其是对于 C++ 初学者。然而，请不要担心。在撰写本文时，没有编译器完全支持 C++20 标准，但这即将改变。一旦编译器完全支持 C++20 标准，尝试示例将容易得多。考虑到这一点，让我们来看看一些最令人兴奋的 C++20 特性。

#### 40.4.1 Modules

模块是 C++20 的新特性，旨在消除将代码分离为头文件和源文件的必要性。迄今为止，在传统 C++ 中，我们使用头文件和源文件来组织源代码。我们将声明/接口保存在头文件中。我们将定义/实现放在源文件中。例如，我们有一个带有函数声明的头文件：

```
mylibrary.h

#ifndef MYLIBRARY_H
#define MYLIBRARY_H

int myfunction();

#endif // !MYLIBRARY_H
```

这里我们声明一个名为 myfunction() 的函数。我们用头文件保护符包围代码，以确保头文件在编译期间不会被多次包含。并且我们有一个带有函数定义的源文件。这个源文件包含我们的头文件：

```
#include "mylibrary.h"

int myfunction()



{
return 123;
}

在我们的 main.cpp 文件中，我们还包含了上述头文件并调用了该函数：

```
#include "mylibrary.h"

int main()
{
	int x = myfunction();
}
```

我们多次包含同一个头文件。这会增加编译时间。

模块只被包含一次，我们不需要将代码分为接口和实现。一种方法是使用一个单一的模块文件，例如 mymodule.cpp，在其中提供此函数的完整实现和导出。

要创建一个实现并导出上述函数的简单模块文件，我们编写：

```
mymodule.cpp:

export module mymodule;

export int myfunction() { return 123; }
```

## 第40章 C++ 标准

说明：export module mymodule; 行表示该文件中有一个名为 mymodule 的模块。在第二行中，函数上的 export 说明符意味着一旦模块被导入主程序，该函数将可见。

我们在主程序中通过编写 import mymodule; 语句来包含该模块。

main.cpp:

```
import mymodule;

int main()
{
	int x = myfunction();
}
```

在我们的主程序中，我们导入模块并调用导出的 myfunction() 函数。

模块也可以提供实现，但不需要导出它。如果我们不希望函数对主程序可见，将在模块中省略 export 说明符。这使得实现对模块是私有的：

```
export module mymodule;
export int myfunction() { return 123; }
int myprivatefunction() { return 456; }
```

如果我们有一个带有命名空间的模块，并且该命名空间内的声明被导出，则整个命名空间都会被导出。在该命名空间内，只有导出的函数是可见的 示例：

```
mymodule2.cpp:
export module mymodule2;
namespace MyModule
{
    export int myfunction() { return 123; }
}
```

```
main2.cpp:
import mymodule2;
int main()
{
    int x = MyModule::myfunction();
}
```

#### 40.4.2 概念

还记得提供泛型类型 T 的类模板和函数模板吗？如果我们希望模板参数 T 满足某些要求，则使用概念。换句话说，我们希望 T 满足某些编译时标准。概念的签名如下：

```
template <typename T>
concept concept_name = requires (T var_name) { requirement_expression; };
```

第二行定义了一个概念名称，后跟保留字 requires，然后是可选的模板参数 T 和局部 var_name，最后是 requirement_expression，它是 bool 类型的 constexpr。

简而言之，概念谓词指定了模板参数必须满足的要求，以便在模板中使用。有些要求我们可以自己编写，有些是预先制作好的。

可以说，概念将类型限制为某些要求。它们也可以被视为一种针对模板类型的编译时断言。

例如，如果我们希望模板参数可以加一，则为其指定如下概念：

```
template <typename T>
concept MustBeIncrementable = requires (T x) { x += 1; };
```

## 第40章 C++ 标准

在模板中使用此概念，我们编写：

```
template<MustBeIncrementable T>
void myfunction(T x)
{
 // code goes in here
}
```

将概念包含到模板中的另一种方法是：

```
template<typename T> requires MustBeIncrementable <T>
void myfunction(T x)
{
 // code goes in here
}
```

一个完整的工作示例如下：

```
#include <iostream>
#include <concepts>

template <typename T>
concept MustBeIncrementable = requires (T x) { x++; };

template<MustBeIncrementable T>
void myFunction(T x)
{
    x += 1;
    std::cout << x << '\n';
}

int main()
{
    myFunction<char>(42); // OK
    myFunction<int>(123); // OK
    myFunction<double>(345.678); // OK
}
```

此概念确保我们的类型为 T 的参数 x 必须能够接受 ++ 运算符，并且该参数必须能够加一。此检查在编译时执行。对于 char、int 和 double 类型，该要求确实成立。如果我们使用了不满足该要求的类型，编译器将发出编译时错误。

我们可以组合多个概念。例如，让我们有一个要求 T 参数是偶数或奇数的概念。

```
template <typename T>
concept MustBeEvenOrOdd = requires (T x) { x % 2; };
```

现在我们的模板可以同时包含 MustBeIncrementable 和 MustBeEvenOrOdd 概念：

```
template <typename T> requires MustBeIncrementable<T> && MustBeEvenOrOdd<T>
void myfunction(T x)
{
    // code goes in here
}
```

关键字 requires 既用于概念中的表达式，也用于将概念包含到我们的模板类/函数中。

包含两个概念要求的完整程序如下：

```
#include <iostream>
#include <concepts>

template <typename T>
concept MustBeIncrementable = requires (T x) { x++; };

template <typename T>
concept MustBeEvenOrOdd = requires (T x) { x % 2; };

template<typename T> requires MustBeIncrementable<T> && MustBeEvenOrOdd<T>
void myfunction(T x)
{
    std::cout << "The value conforms to both conditions: " << x << '\n';
}
```

## 第40章 C++ 标准

```
int main()
{
    myfunction<char>(123); // OK
    myfunction<int>(124); // OK
    myfunction<double>(345); // Error, a floating point number is not even
    // not odd
}
```

在此示例中，如果两个概念要求在编译时都评估为 true，则将实例化模板。只有 myfunction<char>(123); 和 myfunction<int>(124); 函数可以被实例化并通过编译。char 和 int 类型的参数确实可以加一，并且可以是偶数或奇数。但是，语句 myfunction<double>(345); 不能通过编译。原因是第二个要求 MustBeEvenOrOdd 未满足，因为浮点数既不是奇数也不是偶数。

重要！两个概念都表示：对于类型 T 的每个 x，代码块 {} 内的语句编译通过，仅此而已。它只是编译。如果编译通过，则该类型的要求已满足。

如果我们希望类型 T 具有一个成员函数，例如 .empty()，并且希望该函数的结果可转换为 bool 类型，我们编写：

```
template <typename T>
concept HasMemberFunction requires (T x)
{
    { x.empty() } -> std::convertible_to<bool>;
};
```

C++20 标准中有多个预定义概念。它们检查类型是否满足某些要求。这些预定义概念位于 <concepts> 头文件中。其中一些是：

- a. std::integral - 指定类型应为整型
- b. std::boolean - 指定类型可用作布尔类型
- c. std::move_constructible - 指定特定类型的对象可以使用移动语义构造
- d. std::movable - 指定某类型 T 的对象可以被移动
- e. std::signed_integral - 表示类型既是整型又是有符号整型

#### 40.4.3 Lambda 模板

我们现在可以在 Lambda 函数中使用模板语法。示例：

```
auto mylambda = []<typename T>(T param)
{
    // code
};
```

例如，要使用带模板的 Lambda 表达式打印泛型类型名称，我们将编写：

```
#include <iostream>
#include <vector>
#include <typeinfo>

int main()
{
    auto mylambda = []<typename T>(T param)
    {
        std::cout << typeid(T).name() << '\n';
    };

    std::vector<int> v = { 1, 2, 3, 4, 5 };
    mylambda(v); // integer

    std::vector<double> v2 = { 3.14, 123.456, 7.13 };
    mylambda(v2); // double
}
```

## 第40章 C++ 标准

#### 40.4.4 [likely] 和 [unlikely] 属性

如果我们知道某些执行路径比其他路径更有可能被执行，可以通过放置属性来帮助编译器优化代码。我们在更有可能执行的语句前使用 [[likely]] 属性。我们也可以在不太可能执行的语句前放置 [[unlikely]] 属性。例如，这些属性可以用于 switch 语句内的 case 分支：

```
#include <iostream>

void mychoice(int i)
{
    switch (i)
    {
```





[[likely]] case 1:
    std::cout << "Likely to be executed.";
    break;
[[unlikely]] case 2:
    std::cout << "Unlikely to be executed.";
    break;
default:
    break;
}

int main()
{
    mychoice(1);
}

如果我们想在 if-else 分支上使用这些属性，我们这样写：

```cpp
#include <iostream>

int main()
{
    bool choice = true;
    if (choice) [[likely]]
    {
        std::cout << "This statement is likely to be executed.";
    }
    else [[unlikely]]
    {
        std::cout << "This statement is unlikely to be executed.";
    }
}
```

### 40.4.5 范围

一般来说，范围是指向一组元素的对象。新的 C++20 范围特性在 <ranges> 头文件中声明。范围本身通过 std::ranges 名称访问。对于经典容器（如 std::vector），如果我们想对数据进行排序，会使用：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    std::sort(v.begin(), v.end());

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

std::sort 函数接受 vector 的 .begin() 和 .end() 迭代器。使用范围时，它更简单，我们只需提供范围的名称，无需迭代器：

```cpp
#include <iostream>
#include <ranges>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 3, 5, 2, 1, 4 };
    std::ranges::sort(v);

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

范围具有一种称为适配器的功能。范围适配器之一是视图。视图适配器通过 std::ranges::views 访问。视图不拥有数据。它们不能更改值或底层元素。它们也被认为是惰性执行的。这意味着来自视图适配器的代码在我们遍历此类视图的结果之前不会执行。

让我们创建一个示例，使用范围视图过滤掉偶数，并仅打印向量中的奇数，方法是创建一个范围视图：

```cpp
#include <iostream>
#include <ranges>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };

    auto oddnumbersview = v | std::views::filter([](int x) { return x % 2 == 1; });

    for (auto el : oddnumbersview)
    {
        std::cout << el << '\n';
    }
}
```

解释：我们有一个包含一些元素的简单向量。然后在该向量上创建一个视图范围适配器，用于过滤范围中的数字。为此，我们使用管道运算符 |。仅包含谓词为 true 的数字。在我们的例子中，这意味着偶数被排除。然后我们遍历过滤后的视图并打印元素。

需要注意的是，底层向量的元素不受影响，因为我们是在视图上操作，而不是在向量上操作。

让我们创建一个示例，创建一个仅返回大于 2 的数字的视图：

```cpp
#include <iostream>
#include <ranges>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto greaterthan2view = v | std::views::filter([](int x) { return x > 2; });

    for (auto el : greaterthan2view)
    {
        std::cout << el << '\n';
    }
}
```

现在，让我们通过多个管道 | 运算符将两个视图组合成一个大视图：

```cpp
#include <iostream>
#include <ranges>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto oddandgreaterthan2 = v | std::views::filter([](int x) { return x % 2 == 1; })
    | std::views::filter([](int x) { return x > 2; });

    for (auto el : oddandgreaterthan2)
    {
        std::cout << el << '\n';
    }
}
```

此示例创建一个包含大于二的奇数的视图范围适配器。我们通过将两个不同的范围视图组合成一个来创建此视图。

另一种范围适配器是算法。其思想是为范围提供算法重载。要调用算法适配器，我们使用：std::ranges::algorithm_name(parameters)。使用 std::ranges::reverse() 算法的示例：

```cpp
#include <iostream>
#include <ranges>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    std::ranges::reverse(v);
    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

与视图不同，范围算法会修改实际的向量内容。

### 40.4.6 协程

协程是可以挂起和恢复的函数。如果普通函数在其函数体中使用以下任何运算符，则它是协程：

- co_await - 挂起协程的执行，直到执行其他计算，即直到协程本身恢复
- co_yield - 挂起协程并向调用者返回一个值
- co_return - 从协程返回并停止其执行

### 40.4.7 std::span

一些容器和类型将其元素存储在一个序列中，一个挨着一个。数组和向量就是这种情况。我们可以使用指向其第一个元素的指针加上容器的长度来表示此类容器。来自 <span> 头文件的 std::span 类模板正是如此。对连续容器元素的跨度的引用。使用 std::span 的一个原因是，它构建和复制的成本低。Span 不拥有它引用的向量或数组。但是，它可以更改元素的值。要从向量创建跨度，我们使用：

```cpp
#include <iostream>
#include <vector>
#include <span>

int main()
{
    std::vector<int> v = { 1, 2, 3 };
    std::span<int> myintspan = v;
    myintspan[2] = 256;

    for (auto el : v)
    {
        std::cout << el << '\n';
    }
}
```

这里，我们创建了一个引用向量元素的跨度。然后我们使用跨度更改了向量的第三个元素。使用跨度时，我们不必担心传递指针和长度，只需使用跨度包装器的下述语法。由于向量的大小可以改变，我们说我们的跨度具有动态范围。我们可以从固定大小的数组创建固定大小的跨度。我们说我们的跨度现在具有静态范围。

示例：

```cpp
#include <iostream>
#include <span>

int main()
{
    int arr[] = { 1, 2, 3, 4, 5 };
    std::span<int, 5> myintspan = arr;
    myintspan[4] = 10;

    for (auto el : arr)
    {
        std::cout << el << '\n';
    }
}
```

### 40.4.8 数学常量

C++20 标准引入了一种表示某些数学常量的方法。要使用它们，我们需要包含 <numbers> 头文件。常量本身位于 std::numbers 命名空间中。以下示例展示了如何使用数字 pi 和 e、对数函数的结果以及数字 2 和 3 的平方根：

```cpp
#include <iostream>
#include <numbers>

int main()
{
    std::cout << "Pi: " << std::numbers::pi << '\n';
    std::cout << "e: " << std::numbers::e << '\n';
    std::cout << "log2(e): " << std::numbers::log2e << '\n';
    std::cout << "log10(e): " << std::numbers::log10e << '\n';
    std::cout << "ln(2): " << std::numbers::ln2 << '\n';
    std::cout << "ln(10): " << std::numbers::ln10 << '\n';
    std::cout << "sqrt(2): " << std::numbers::sqrt2 << '\n';
    std::cout << "sqrt(3): " << std::numbers::sqrt3 << '\n';
}
```

## 总结与建议

亲爱的读者，恭喜你读完了这本书。希望到现在，你已经熟悉 C++ 语言、标准库以及各种 C++ 标准的基础知识和特性。学习 C++ 并非易事。但是，这是一项可以实现且富有回报的任务。我的目标是呈现一门语言和标准库的骨干，这是每个有志成为 C++ 开发者的人都应该知道的。

接下来去哪里？我将推荐一些我认为对每个 C++ 专业人士都必不可少的资源和书籍。

## 首选参考

C++ 语言和标准库的首选参考是 cppreference，网址为：
https://en.cppreference.com

在 C++ 和库方面，它是头号资源。它是一份编写得非常出色、由社区驱动、维基风格的 C++ 参考，包含大量理论和示例。甚至有人说 cppreference 是非官方的 C++ 文档。cppreference 应该是你的头号参考资源。

## StackOverflow

StackOverflow 是一个由社区驱动的编程问答网站。它拥有大量关于包括 C++ 在内的众多语言的最新信息：
https://stackoverflow.com/questions/tagged/c%2b%2b

## 其他在线资源

标准 C++ 基金会在以下网址设有一个 C++ 超级常见问题解答页面：
https://isocpp.org/faq

此资源有一些关于 C++11、C++14 以及语言本身的优秀文章。它还提供了一份不错的 C++ 博客列表。

## 其他 C++ 书籍

StackOverflow 维护了一份名为“C++ 书籍权威指南和”的 C++ 书籍列表


列表位于: https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list

从本合集中，我强烈推荐以下三本书：

- "C++程序设计语言" by Bjarne Stroustrup
- "高效C++" by Scott Meyers
- "现代C++高效编程" by Scott Meyers

我认为每位C++开发者都应该阅读这三本书。Scott的书最初就是让我对这门精彩语言产生兴趣的书籍。

## 建议

引用我一位好友兼C++开发者的话：“C++是不断学习的源泉。”因此，初期不要被语言的复杂性所吓倒。C++首先是一种工具。最初只需从中获取你所需的部分。你不必了解每一项语言特性或每一个语言怪癖，也能成为一名成功的开发者或工程师。找一份朝九晚五的C++工作。努力身处知识渊博的人群中。找一位导师，从现有的优雅C++框架中学习。如果可能，参加C++会议。并且享受其中。成为一名C++开发者是一个不错的职业选择。它能让你前途光明，薪资优厚，并在诸多方面带来回报。

## 索引

### A
- 访问说明符/标签，99-101，123-124
- 算法/实用工具

### B
- 块作用域，89
- std::copy函数，224-225
- std::find函数，222-223
- std::max_element函数，225-226
- std::min_element函数，225-226
- std::sort函数，221-222
- 匿名函数对象，参见Lambda表达式
- 算术运算，21-23
- 数组
  - 下标[]运算符，32
  - char，31
  - 容器，212
  - 声明，32
  - 定义，49
  - for循环，72
  - 隐式转换，177
  - 初始化(int)，31
- 赋值运算符(=)，21
- 关联容器，220
- 自动存储期，90，93-94
- 自动类型推导
  - C++11，244
  - 常量类型，48
  - 初始化，53
  - 引用/初始化器类型，47

### C
- C++11
  - 命令行编译，243
  - 并发，254-259
  - constexpr说明符，247
  - 默认/删除函数，259-261
  - g++/clang，254
  - Lambda表达式，246-247
  - 列表初始化，245
  - 移动语义，245-246
  - 进程，254
  - 基于范围的循环，244
  - 右值引用，246
  - 作用域枚举，247-248
  - 智能指针，248-279
  - static_assert，253
  - 线程，254
  - 元组元素，252-253
  - 类型别名/推导，244，262
  - 无序集合/映射，249-252
- C++14，262
  - 二进制字面量，263
  - 数字分隔符，264
  - 泛型Lambda，265
- C++14 (续)
  - make_unique函数，265-266
  - return语句值，264
- C++17
  - constexpr Lambda，267
  - 嵌套命名空间，266
  - std::any容器，273-275
  - std::filesystem库，269-271
  - std::string_view，272-273
  - std::variant，275-278
  - 结构化绑定，267-269
- std::span类模板，291-292
- switch语句，286
- C++编程语言
  - 方法，1
  - 书籍指南，296
  - 定义，3
- 字符类型，12-14
- 类
  - 访问说明符/标签，99-101，123-124
  - 构造函数（参见构造函数）
  - 定义，95
  - 析构函数，118-119
  - 继承，131-135
  - 实例，121
  - 成员字段，96
  - 成员函数，96-98，121-123
  - 多态，131-135
  - 用户定义（参见用户定义类型）
- 联合类型，275
- C++20
  - 概念
    - 偶数/奇数，283
    - 要求，283-284
    - 模板/签名，281
    - 工作过程，282
  - 协程，291
  - 动态/静态范围，292
  - 特性，278
  - Lambda函数，285
  - [likely/unlikely]属性，286-287
  - 数学常量，292
  - 模块
    - 头文件，278-279
    - 实现，280
    - 模块文件，279
    - 命名空间，280
  - std::ranges
    - 适配器，288
    - 管道(|)运算符，289
    - std::ranges::reverse()
      - 算法，290
    - std::ranges::views，288
  - std::sort函数，287
  - std::vector，287
- 代码组织
  - 头文件，165
  - 头文件保护，166
  - 命名空间，166-169
  - 缝合，166
- 比较字符串(==)，41-42
- 比较运算符，60-62
- 编译器
  - 文件/库，5
  - Linux，5-6
  - Windows，6
- 编译时转换，179
- 复合赋值运算符，23，29
- 连接，40
- 并发
  - 构造函数，255
  - cout对象，258
  - 多个线程对象，256-257
  - 共享内存，254
  - 线程，254
- 条件表达式，57-58
- 常量，67-68
- 构造函数
  - 复制（赋值运算符/构造函数），104-108
  - 深拷贝，106
  - 默认构造函数，102-104
  - 初始化，102
  - 内存初始化，104
  - 移动（赋值运算符/语义），109-112
  - 重载运算符，113-118
  - 用户定义类型，124

### E
- 封装，139
- 枚举
  - 定义，155
  - 作用域枚举，156-157，163
  - switch语句，164
  - 底层类型，156-157
  - 非作用域枚举类型，155-156
  - 变量声明，135-156
- 异常处理

### 容器
- 类别，209
- 迭代器，219-220
- std::array/指针，212
- std::deque，217
- std::forward_list，217
- std::list，217
- std::map，213-216
- std::pair，216-217
- std::set，212-213
- vector（参见std::vector）

### 转换。175
- 整数异常，198-199
- try/catch（参见try/catch块）

### 显式转换
- dynamic_cast函数，179-180
- 函数签名，178-179
- 继承链，180-181

### F

### 文件流
- char变量，203
- <fstream>头文件，201
- 运算符(>>/<)，202-203
- myfile.txt文件，202
- std::fstream对象，201
- while循环，202

### 浮点类型/除法，15，29
- for循环，71-72

### 函数
- 参数，78
- 声明，75-76，85-86
- 定义，75-77，85
- 空括号，77
- 重载，83-84，87
- 参数，78，85
- 传递参数，87
- const引用，82

### 函数（续）
- 引用，81
- 值/副本，80
- printmessage()，85
- return语句，79-80

### 基本类型
- 布尔类型，11-12
- 字符，12-14
- 浮点，15
- 整数，14-15
- void类型，16
- arr参数，178
- 数组元素，177
- 布尔值，176
- 内置类型，175
- 整型提升，176
- 窄化转换，175
- 指针，177
- 自增/自减运算符，24

### G
- 泛型编程/Lambda，149，265
- go-to引用，295

### H
- 异常处理，198
- 头文件/源文件，165-166，171
- 堆内存，参见动态存储期
- Hello World程序
  - 注释，19
  - 控制台窗口，8
  - 转义序列(\\)，10
  - 运算符(<<)，9
  - 输出，9
  - 标准库命名空间，9
  - 字符串，39
  - 错误方法，10

### I, J, K
- if语句（选择语句），55-57，69
- 隐式转换
  - 算术表达式，176
- 继承
  - 基类，133-134
  - 基类/派生类，141-142
  - 派生类/对象，132
  - 现有类，131
  - getname()/getsemester()，143
  - 层次结构，135
  - MyDerivedClass，132
  - 概要，141
  - 受保护成员，132
  - 公共/受保护成员，134
- 初始化，17，20
- 输入/输出流
  - 算术运算，28
  - 复合赋值运算符，29
  - 文件流，201-204
  - 浮点除法，29
  - 多个输入，28
  - 后自增，29
  - 标准，27
  - 字符串流，204-207
  - 两个整数，27
- 整数类型，14-15
- 类型（整数），238
- 整型提升，176
- 迭代语句
  - do语句，66
  - for语句，64
  - init语句，65
  - vector内容，219-220
  - while循环，65

### L
- Lambda表达式
  - C++11，246
  - C++20，285
  - 可调用函数，231
  - 逗号运算符，229
  - 定义/调用代码，228
  - 偶数，242
  - 函数对象，226
- 生命周期，参见存储期
- Linux，5-6
- 局部作用域函数，89
- 逻辑运算符
  - AND运算符，58
  - bool变量，69
  - 比较运算符，60-62
  - 否定(!)，59
  - OR运算符，59
  - switch语句，63-64
- main函数，242
- 可选参数，230
- 参数，226
- 返回值，227
- std::count_if函数，230
- std::vector，241
- 变量引用，230

### M
- 映射
  - C++11 unordered_map，250-252
  - first()成员变量，214
  - insert()成员函数，215，239
  - int char对，213
  - 键/值成员函数，214，215
  - 搜索/删除，240
- 成员函数
  - 数据成员字段，98
  - dosomething()，96-98
  - 类内/类外，97
  - printmessage()，122
  - print()，98
  - set的内容，237
- 现代C++，243
- 修饰符，16
- 移动构造函数/赋值运算符，109-112
- 多行注释，8
- 多重异常处理，198-199
- 多个源文件，172-173

### N
- 命名空间
  - 冲突，168
  - 声明，166
  - 指令，167
  - 函数名，173
  - 声明外的对象，167
- 窄化转换，175
- 嵌套命名空间，174，266
- 空指针，34

### O
- 在线资源，296
- 运算符
  - 赋值(=)，21
  - 算术运算，21-23
  - 复合赋值，23
  - 自增/自减，24
  - 函数重载，83，87

### 运算符重载
- 算术(+)运算符，116
- 二元运算符(+=)，115
- 类，112
- 操作数/运算符，113
- 后缀运算符，114-115
- 前缀运算符，114
- 一元前缀+运算符，113-114
- 重载算术运算符，128-129

- 谓词函数，222
- 程序执行
  - Hello World
    - 注释，19
    - 控制台窗口，8
    - 转义序列(\\)，10
    - 运算符(<<)，9
    - 输出，9
    - 标准库命名空间，9
    - 字符串，30




## P, Q

### Passing arguments
- const 引用, 82–83
- 引用, 81, 87
- 值/副本, 80–81

### Pointers
- 解引用运算符 (*), 34
- char (对象), 33
- 容器, 212
- 声明, 33–34
- 隐式转换, 177
- 整数指针, 35
- int 对象, 33
- nullptr 字面量, 34
- 对象, 49
- 智能指针 (参见智能指针)
- 字符串, 43

### Polymorphism
- 抽象类, 138
- 基类指针, 138
- doWork() 函数, 137
- 接口, 137
- 含义, 136
- 多态 II, 196
- 虚成员函数, 136, 195–196
- 可移植 C++, 243
- 后自增, 29

## R

### Range-based loop
- const auto& 说明符, 218–219
- 容器, 218
- delete (单个值), 233
- 范围 (3 个元素), 234
- 引用类型, 218
- 语法, 217
- std::vector, 217, 233

### References
- 和号 (&), 37
- const 引用, 38
- myreference/初始化, 50
- 只读别名, 38
- reinterpret_cast 函数, 181

## S

### Scope
- 块作用域, 89–90
- 生命周期 (参见生命周期)
- 局部函数, 89
- 作用域枚举, 247

### Selection statements
- 条件表达式, 57–58
- if 语句, 55–57
- 逻辑运算符, 58–62
- 顺序容器, 211

### Sets
- C++11 unordered_set, 249–250
- 容器, 212–213
- 数据操作, 236
- 整数集合, 236
- 成员函数, 237
- 查找, 237

### Static
- 局部函数, 145
- 成员函数, 160
- 变量, 159
- static_cast 函数/转换, 181, 193
- 静态存储期, 145

### Storage durations
- 自动存储期, 90
- 动态存储期, 90
- operator new/delete, 91

- 共享指针, 192, 195
- 单行注释, 8

### Smart pointers
- C++11, 248
- 指针, 35
- 共享指针, 191
- 唯一指针, 189-191

- 栈内存，参见自动存储期
- StackOverflow, 295

### Standard library
- 算法/实用工具, 220-226
- 容器 (参见容器)
- Lambda 表达式, 226-231
- 基于范围的循环, 217-219

### Standards
- C++11 (参见 C++11)
- C++14, 262-266
- C++17, 266-278
- C++20, 278-293
- 按时间顺序, 3
- 输入流, 25-26
- 整数, 27

### Static specifier
- 数据成员, 146, 160
- 函数定义, 146

- 静态对象, 91
- 流，参见输入/输出流

### Strings
- 访问字符, 41
- 类模板, 41
- 比较运算符, 41-42
- 复合运算符 (+=), 40
- 连接, 40
- 定义, 39
- 查找子串, 44-45
- Hello World, 39
- 指针, 43
- 结果字符串, 50
- 单个字符, 52
- 标准输入, 42-43, 51
- 子串, 43-44, 51-53

### String streams
- 构造函数, 205
- 格式化输出运算符 (<<), 206
- 运算符 (>>), 207
- 插入值, 206
- 成员函数, 206
- std::stringstream 类, 205
- 文本插入, 207
- 类型, 204

- std::copy 函数, 224-225
- std::cout <<, 9-10
- std::filesystem 库, 269-271
- std::find 函数, 45, 222-223

## INDEX

- std::numbers 命名空间, 292

### std::vector
- 花括号初始化, 210
- delete (单个值), 233
- 查找元素, 235
- 整数, 210
- push_back() 成员函数, 210
- 基于范围的循环, 233
- {3 个元素} 的范围, 234
- 顺序容器, 211
- .size() 成员函数, 211
- 下标运算符/成员函数, 210

### Try/catch block
- catch 块异常, 185
- 简单代码执行, 183
- 字符串类型, 184-185
- 结构, 183
- try 块异常, 185

- 元组元素, 252-253
- switch 语句, 63, 70-71

## T

### Templates
- 尖括号, 150
- 参数, 152
- 类, 162
- 构造函数, 152
- 函数创建, 149, 161
- 成员函数, 152
- 类作用域之外, 153
- 参数, 150
- 单个成员函数, 153
- 特化, 154
- 类型化, 149

- 翻译单元, 166

## U

### Unique pointer
- 访问对象成员, 190
- 声明, 189
- 整数值, 194
- 对象/类, 194
- 括号, 190
- 多态类, 191

### User-defined type
- 拷贝构造函数, 126
- 初始化列表, 125
- 移动构造函数, 127
- 对象创建, 124

## V

- 变量声明，参见声明
- 变量定义, 18

## W, X, Y, Z

- Windows, 6

## LEARN THE

## C++ PROGRAMMING LANGUAGE

以结构化、直截了当且友好的方式

![](img/5498538abfbc161f2b27122e7d4df441_299_0.png)

艾玛·格雷姆

## 叛逆者心灵的感知

## 大卫·艾克

## 叛逆者心灵的感知

## 大卫·艾克

![](img/5498538abfbc161f2b27122e7d4df441_301_0.png)

## 叛逆者心灵的感知

ickonic 出版社

首版于 2021 年 7 月。

## ickonic 出版社

New Enterprise House
St Helens Street
Derby
DE1 3GY
UK

email: gareth.icke@davidicke.com

版权所有 © 2021 大卫·艾克

未经出版商许可，本书任何部分不得以任何形式复制，但批评中引用简短段落除外

封面设计：加雷斯·艾克
书籍设计：尼尔·海格

## 大英图书馆编目数据

本书的编目记录可从大英图书馆获取

eISBN 978-18384153-1-0

## 叛逆者心灵的感知

大卫·艾克

## 献词：

致自由！

## ICKONIC 另类

## 新。不同。革命性

数百部前沿纪录片、长片、系列剧及播客。

立即在 ICKONIC.COM 注册

## 大卫·艾克的生平故事
叛逆者
长篇电影

![](img/5498538abfbc161f2b27122e7d4df441_307_0.png)

现已在 DAVIDICKE.COM 上架

## **叛逆者：**

*形容词*

> *'拒绝传统：不拘一格。'*

**《韦氏词典》**

## 对暴政的屈从是精神的死亡

你可能像我一样，今年 38 岁。总有一天，某个重大的机遇会摆在你面前，召唤你为某个伟大的原则、某个重大的问题、某个崇高的事业挺身而出。而你拒绝这么做，因为你害怕……你拒绝这么做，因为你想多活几年……你害怕会丢掉工作，或者害怕会受到批评或失去人气，或者害怕有人会捅你、向你开枪或炸掉你的房子；所以你拒绝挺身而出。

好吧，你或许可以活到 90 岁，但你在 38 岁时就已经和在 90 岁时一样死了。而生命中呼吸的停止，只不过是对精神早已死亡的迟来宣告。

马丁·路德·金

## 少数人如何控制多数人，并一直如此——多数人只听命行事

'前进，轻骑兵旅！'
有人惊慌失措吗？
虽然后兵知道
有人犯了错误。
他们无需回应，
无需质疑理由，
他们只需执行并死去。
驶入死亡之谷
六百人前赴后继。

右侧是炮，
左侧是炮，
前方是炮
齐射轰鸣；
弹雨弹片交织，
他们勇敢前行，
驶入死亡之口，
驶入地狱之喉
六百人前赴后继

阿尔弗雷德·丁尼生 (1809-1892)

雾气慢慢散去
我能看清前方的路
我已抛下那些空荡荡的街道
它们曾激励过我的生活
情感的力量
如同空中的雷鸣
因为我们彼此许下的诺言
纠缠我直到生命尽头

你美丽的秘密
以及你灵魂的奥秘
我在遇到的每个人身上寻找
以及我弄错的时候
无法言说
草地在生长
在我们脚下

我记得的话
从童年直到现在依然真实
没有人比那些
不愿看的人更盲目
对于那些缺乏勇气
并说尝试很危险的人
他们只是不知道
永恒的爱不会被否认

我知道你在某处
某处，某处
我知道你在某处



有些地方你能听到我的声音
我知道我会以某种方式找到你
以某种方式，以某种方式
我知道我会以某种方式找到你
并且以某种方式我会再次回到你身边

**穆迪蓝调乐队**

## 你是个懦夫——还是一个叛逆心智？

用笔在纸上立下的纪念碑，
让我变成一个懦夫，
而如果你容忍这一切，
那么你的孩子将是下一个。
重力让我低头，
或者是羞耻 ...

狂躁街头布道者

沉睡之后如狮子般崛起
以不可战胜的数量。
像露水一样将你们的锁链抖落到大地上
它们在睡眠中落在了你们身上。
你们众多——他们寥寥无几。

珀西·比希·雪莱

## 目录

- 第1章 “我在思考”——哦，但你真的在吗？
- 第2章 叛逆感知
- 第3章 反击者的诡计
- 第4章 “新冠”：精心策划的灾难
- 第5章 不存在“病毒”
- 第6章 欺骗的序列
- 第7章 对你心智的战争
- 第8章 “重新框架”的疯狂
- 第9章 我们必须拥有它？那它是什么？
- 第10章 人类2.0
- 第11章 谁控制着邪教？
- 第12章 逃离维提科

- 后记
- 附录 Cowan-Kaufman-Morell 关于病毒分离的声明
- 参考文献
- 索引

## 第一章

### “我在思考”——哦，但你真的在吗？

> 为自己思考，并让他人也享有这样做的特权
> 伏尔泰

出生于法国的哲学家、数学家和科学家勒内·笛卡尔因其17世纪用拉丁语发表的声明而闻名，该声明翻译成英语为：“我思故我在。”

乍看之下这是正确的。思想反映感知，而感知导致行为和自我认同。从这个意义上说，“我们”就是我们所思所想。但谁或什么在思考？思考是通往感知的唯一途径吗？显然，正如我们将看到的，“我们”并不总是“我们”感知的源泉，就全人类而言，这几乎从来都不是事实；思考远非感知的唯一手段。与我们所有人都有潜力接触和利用的其他意识表达相比，思想不过是村里的白痴。当我们本身就是那些本质上无限的其他意识表达时，这一点必然是真的。我们已经忘记了这一点，或者更确切地说，是被操纵着去忘记。

这些不仅仅是遐想。人类控制和压迫的整个基础就是控制感知。一旦感知被劫持，行为也就随之被劫持，因为行为由感知决定。集体感知变成集体行为，而集体行为就是我们所说的人类社会。感知就是一切，而人类控制背后的人知道这一点，这就是为什么感知是我所谓的全球邪教的精神病操纵者24/7的目标。他们知道，如果他们规定感知，他们就会规定行为，并集体规定人类社会的性质。他们还意识到，感知是由接收到的信息形成的，如果他们控制信息的流通，他们将在很大程度上引导人类行为。

近年来，对信息和观点的审查已变得全球性的纳粹式，自2019年从中国触发、2020年在全世界范围内的虚假“病毒大流行”以来，这从未如此公然。为什么数十亿人会屈服于居家监禁，并以他们从未认为可能的方式接受法西斯社会？那些控制着来自政府、主流媒体和硅谷（全部由同一全球邪教网络控制）的信息的人告诉他们，他们正面临“致命病毒”的危险，只有通过屈服于居家监禁并放弃他们最基本的自由，他们和他们的家人才能得到保护。这个巨大的、可证实的谎言成为了数十亿人的感知，因此也成了数十亿人的行为。在这几句话中，你就拥有了人类控制的整个结构和运作方式。恐惧是一种感知——虚假的情感显得真实——而恐惧是控制的货币。简而言之……掐住他们的蛋蛋（或让他们觉得你掐住了），他们的心和思想就会追随。没有什么比恐惧更全面地抓住软肋并冻结屁股了。

### 世界1号

在表面上看似一个“世界”的地方，存在着两个“世界”，它们之间的主要区别在于知识。首先，我们有人类社会的大众，人口通过控制信息和“教育”（灌输）系统被维持在冷酷计算的无知中。要将数十亿人奴役在一种感知妄想中，你真正需要控制的就是这些，在这种妄想中，被认为是他们的想法和观点的东西是系统通过“教育”、媒体、科学、医学、政治和学术界在他们一生中不断下载的反复重复的咒语，而这些系统的人员和倡导者本身也绝大程度上是同一重复的感知产物。教师和学者一般来说都像其他人一样被同一台编程机器处理，但与绝大多数人不同，他们从未离开“教育”程序。它作为学生抓住了他们，并继续作为后续学生一代又一代的程序员抓住着他们。被编程者变成了程序员——被编程的程序员。科学家、医生和政客也大体上可以说同样，这并非没有原因，因为美国作家厄普顿·辛克莱说：“当一个人的薪水取决于他不理解某事时，很难让他理解那件事。”如果你的职业和收入取决于按照系统要求的方式思考，那么你——除了少数思想自由的例外——就会把你的心智让渡给我所谓的邮票共识的感知主机。这是一种在学校和大学中“教授”（下载）的、极小范围的感知知识和可能性，由主流媒体大肆宣扬，所有政府政策都以此为基础。试着思考，尤其是在共识的“框架”之外说话和行动，看看这对你在主流一切中的职业生涯会带来什么，主流一切会欺凌、骚扰、恐吓和嘲笑人口以使其顺从。在这里，我们有一个简单的结构，它将大部分人类在整个一生中奴役在感知牢房中，我将很快更深入地探讨这一过程。人类被当作事实教授的大部分东西只不过是被编程的信念。美国科幻作家弗兰克·赫伯特说得对：“信念可以被操纵。只有知识是危险的。”在“新冠”时代，信念被推广，知识被审查。过去一直如此，但从未像今天这样极端。

### 世界2号

“2号”是“拉屎”的俚语，当这个其他“世界”每分每秒都在对人类这样做时，这个说法多么贴切。世界2号是一个全球秘密社团和半秘密团体的网络，通过各种政府、公司和权威机构指导社会的方向。我花了30多年时间揭露和曝光这个我称为全球邪教的网络，了解其议程正是我的书籍能如此准确地预测当前和过去事件的原因。秘密社团之所以保密是有原因的。他们想将囤积的知识留给自己和自己选定的入门者，并对人口隐瞒它，他们通过无知来控制和征服人口。世界1号和世界2号之间分裂的整个基础就是知识。1号知道的，2号绝不能知道。他们如此努力保守的秘密知识包括（a）将人类奴役在集中控制的全球独裁统治下的议程，以及（b）现实和生命本身的性质。后者（b）必须被压制，以便前者（a）得以占据主导，正如我将要解释的。邪教操纵和与人口互动的方式可以比作蜘蛛网。“蜘蛛”坐在阴影中的中心，通过网络施加其意志，每一根丝线在世界2号中由一个秘密社团、撒旦或半秘密团体代表，在世界1号——可见的世界——中由政府、政府机构、执法部门、公司、银行系统、媒体集团和硅谷代表（见下一页的图1）。蜘蛛和网络连接和协调所有这些组织以追求相同的全球结果，而人口将它们视为随机和独立运作的个别实体。在网络层面，政府就是银行系统就是公司就是媒体就是硅谷就是世界卫生组织，它们从各自的内核作为一个单位运作。看似毫无关联的国家、公司、机构、组织和人都在同一团队中追求相同的全球结果。蜘蛛周围网络中紧挨着的丝线是最保密和最排外的秘密社团，其成员资格明确限于邪教内圈，这些内圈通过特定血统代代相传，原因我将在后面说明。在核心的核心，你可以把他们都装进一个房间。这就是有多少人在指导人类社会及其转型的方向



通过‘Covid’骗局和其他手段。当网络从蜘蛛向外扩展时，我们会遇到许多人熟知的秘密社团——共济会、圣殿骑士团、马耳他骑士团、神谕会、耶稣会的内部圣殿等等。注意其中有多少与罗马教会相关，这有其原因。罗马教会被建立为巴比伦‘教会’迁移后的改头换面、重新包装，而今天实施全球暴政的邪教可以追溯到现在伊拉克的巴比伦和苏美尔。

![](img/5498538abfbc161f2b27122e7d4df441_319_0.png)

图 1：少数人通过其控制多数人的全球网络。（图片 Neil Hague。）

网络的内部层级在公众视线之外的不可见领域运作，然后我们有我所谓的“枢纽组织”，位于隐藏与显现交汇的点上。它们包括一系列受伦敦19世纪末成立的名为“圆桌会议”的秘密社团指导的卫星组织，其中包括英国国际事务研究所（英国，成立于1920年）；外交关系委员会（美国，1921年）；伯格伍德集团（全球，1954年）；三边委员会（美国/全球，1972年）；以及罗马俱乐部（全球，1968年），后者旨在利用环境问题来证明将全球权力集中起来“拯救地球”的合理性。罗马俱乐部与其他人一起煽动了人为气候变化骗局，这导致了所有要求这种控制集中的“绿色新协议”。枢纽组织（包括世界各地无数的“智囊团”）旨在协调政治和商业领袖、情报人员、媒体组织以及任何能在其自身运作领域影响政策方向的人之间的单一全球政策。主要参与者和常客会知道正在发生什么——或其中一些——而其他人来来去去，对大局被蒙在鼓里。我将这些枢纽集团称为半秘密组织，因为它们可以被公开识别，但内部核心发生的事情即使对大多数成员和参与者也被严格保密“内部消化”，通过严苛强制的分层隔离制度实现。只让他们知道为你的利益服务所需要知道的事情，不要多告知。

秘密社团的结构完美体现了这一原则。大多数共济会会员从未超过‘等级’（知识等级）的最底层三个等级，而苏格兰礼仪有33个官方等级。入会者只有在该层级的人选择允许时，才有资格进入下一个更高的‘隔层’或等级。

知识只会被仔细分配给被认为‘安全’的人。几年前，我去了当地共济会会所，当时他们正在举办‘开放日’以展示他们有多‘亲和’，当我与其中一些人聊天时，我惊讶地发现，连最基层的成员对他们使用的最普遍符号都知之甚少。‘蘑菇技巧’——让他们待在黑暗中，喂他们喂牛粪——适用于网络中的大多数人，也适用于整个人口。

网络的子分支在主题和结构上反映了跨国公司，这些公司在世界某处设有总部，向不同国家的所有子公司发号施令。子公司在其方法和品牌上遵循同一中央制定的计划和政策，以追求特定目标。邪教网络的运作方式相同。每个国家都有自己的网络，作为全球网络的子公司。它们由秘密社团、半秘密团体和血统家族的网络组成，其任务是在各自国家强加蜘蛛和全球网络的意志。子公司网络控制和操纵国家政治体系、金融、公司、媒体、医学等，以确保它们遵循全球制定的邪教议程。正是通过这些网络，‘Covid’骗局才得以实施，几乎每个国家都以同样的方式回应。

## “是，长官”金字塔

分层隔离是理解如何让极少数人在结合自上而下的强加与顺从序列时，能够支配数十亿人生活的关键。邪教的内核位于人类社会金字塔等级的顶峰（下页图2）。它将其意志——其对世界的议程——强加给紧随其下的层级，该层级顺从这种强加。接着，这一层级将邪教意志强加给其下的层级，该层级顺从并向下一层级强加。很快，我们就会遇到等级中甚至不知道有邪教存在的层级，但强加与顺从的序列以完全相同的方式继续向下延伸。‘我不知道我们为什么要这么做，但命令来自“上层”，所以我们最好还是照做。’阿尔弗雷德·勋宁·丁尼生在诗 *The Charge of the Light Brigade* 中这样描述炮灰层级：‘他们无需质疑为什么；他们只需执行和死去。’下一句说‘六百人骑进死亡之谷’，他们死于盲目服从他们所认为的‘上级’的命令，不加质疑。同样，人口也屈服于‘Covid’。整个等级金字塔就是这样运作的，以便极少数人能够指挥庞大的多数。最终，强加-顺从-强加-顺从的序列到达金字塔底部的大众。如果他们顺从那些强加于他们的等级层级（政府/执法/医生/媒体），那么人口与金字塔顶端邪教内核中那一小撮超级精神病患者之间就形成了一个回路。如果没有拒绝服从来打破这个回路，强加与顺从的序列就会让极少数人能够将其意志强加给全人类。我们看到的正是自2020年初以来使数十亿人沦为奴隶的那个序列。我们的自由并非被夺走。人类是自愿放弃的。法西斯主义者并不强加法西斯主义，因为他们人数不够。法西斯主义是由人口顺从法西斯主义而强加的。换句话说，是让他们的感知被编程到这样的程度，以至于人口通过放弃他们的感知——他们的头脑——而放弃自由。如果这个回路不被人类停止配合自身奴役所打破，那么什么都不会改变。要做到这一点，人们必须批判性思考，看穿谎言和表面功夫，然后鼓起勇气根据所见采取行动。邪教日夜致力于阻止这两者发生，其方法论是系统且高度详细的，但它是可以被克服的，而这正是本书所要讲述的。

![](img/5498538abfbc161f2b27122e7d4df441_322_0.png)

图 2：金字塔顶端少数人能够支配数十亿人生活的简单强加与顺从序列。

## 生命程序

好了，回到世界1，也就是‘大众’的世界。观察我们所谓的‘生命’过程，它是从摇篮到坟墓的感知下载。邪教创建了一个全球结构，其中感知可以被编程，并且程序不断被看似持续确认该程序确实是真实现实的内容所补充。这里的关键词是‘看似’。

这就是那个结构，那个苍蝇陷阱，那个“邮票共识”或“感知主机”，它代表了由‘教育’系统、主流媒体、科学和医学所传递的那种极其狭窄的感知可能性带。从最早的年龄开始，下载就从父母那里开始，而父母自己也屈服于孩子即将经历的那种编程。大多数父母并非出于恶意，大多数情况下恰恰相反。他们做他们认为对孩子最好的事，而程序告诉他们这就是最好的。三四年内，就会发生从父母编程到学校、学院和大学中全面国家（邪教）编程的重大转变，在那里，被感知编程的教师和学者将他们的编程传递给下一代。抵抗的教师很快会被边缘化，职业生涯终结，而抵抗的孩子则被称为问题儿童，可能需要开处方利他林。进入‘世界’几年后，孩子们就受到代表国家的权威人物的控制，被告知何时必须到场、何时可以离开、何时可以说话、吃饭，甚至上厕所。这是为终生服从各种形式的权威而精心策划的准备。对权威的条件反射式恐惧从一开始就由权威灌输。孩子们很快就会学到服从或反抗权威的胡萝卜加大棒的后果，这种后果在余生中每天都被强化。幸运的是，我白日度过了这些垃圾，从未仅仅因为权威命令我而服从。我对所谓‘上级’的这种态度一直持续到今天。在一个封闭思想从众的世界里追求开放思想的自由可能会有后果。因为不认真对待某些事情而被逐出教室后，我在学校走廊里度过了大量时间，而现在我因为被逐出Facebook、YouTube和Twitter而花费大量时间。但我可以告诉你，忠于自己、不妥协自尊远比为了权威而向权威屈服要令人兴奋得多。你不必成为牧羊人（权威）和牧羊犬（不服从权威的恐惧）眼中的绵羊。





知觉下载在学校、学院和大学的成长岁月中持续进行，而念稿的‘教师’、‘学者’、‘科学家’、‘医生’和‘记者’坚持认为，一代又一代人必须和他们一样被编程。接受这个程序，否则你就无法通过你的‘考试’，而考试证实了你的‘编程程度’。想到许多父母施压让子女在学校努力学习，下载这个程序并有资格进入学院和大学的下一阶段，这令人悲痛。已故的伟大美国喜剧演员乔治·卡林说：‘我想看到这样的保险杠贴纸：我们是自豪的父母，我们的孩子抵制了老师打击他精神、使他屈服于企业主意愿的企图。’ 好吧，乔治，祝你好运，去找到许多这样的孩子吧。然后是离开学术界正式编程岁月、进入‘成年人’工作世界的时刻。在那里，你会遇到你在所选或指定领域中的其他人，他们在你之前经历了同样的邮票共识程序。因此，几乎所有人都在邮票现实的基本基础上达成了压倒性的一致，并拒绝，甚至鄙视，那些有独立思想并准备使用它的少数人。这有两个主要影响。首先，共识向被编程者证实，他们的下载才是事物的真实样子。我的意思是说，每个人都知道这一点，对吧？其次，邮票信徒的傲慢和无知确保，任何质疑程序的人，因为寻求自己的真理，不从标有‘你必须毫不置疑地相信的东西，如果你不相信，你就是危险的疯狂阴谋论者和神经病’的书架上选取自己的感知，都将面临不愉快的后果。

每个政府、机构和公司都建立在同样的邮票监狱牢房上，你可以明白为什么那么多人相信同一件事，同时称之为他们自己的‘意见’。政府与公司为追求同一议程而融合，正是意大利独裁者贝尼托·墨索里尼对法西斯主义的定义。顺应终身下载的知觉规范的压力是不间断的，并渗透到社会的方方面面，一直到家庭群体，这些家庭群体会成为自己‘害群之马’的审查者和谴责者，讽刺的是，因为他们不肯做羊。我们在‘邪教’时代看到了这种现象的爆炸式增长。邪教拥有的全球媒体全天候不间断地发布宣传，支持邮票，并对任何不肯将思想屈服于暴政意愿的公众人物进行辱骂和嘲讽。对此的任何回应都被拒绝（我本人就是如此）。他们不想提供平台来揭露官方谎言。像脸书、谷歌、YouTube 和 Twitter 这样的邪教拥有并创建的互联网巨头，会因为你持有未经批准的意见而删除你。脸书夸耀说，其 AI 审查员在任何人举报之前就删除了 97% 的‘仇恨言论’。其中大部分‘仇恨言论’仅仅是脸书及其主人不希望人们看到的意见。这种知觉压迫广为人知，被称为法西斯主义。即使是脸书高管本尼·托马斯（一名‘首席执行官全球规划负责人’）在由调查新闻机构 Project Veritas 秘密录制的评论中表示，脸书‘权力过大’，应该被拆分：

> 我的意思是，历史上没有哪位国王统治过二十亿人，但马克·扎克伯格统治了……而且他才 36 岁。这对一个 36 岁的年轻人来说太多了……你不应该拥有对二十亿人的权力。我只是觉得这不对。

托马斯表示，脸书拥有的 Instagram、Oculus 和 WhatsApp 等平台需要成为独立公司。‘当它们全部合并在一起时，权力就太大了。’然而，邪教正是喜欢这种状态。我们有一个邪教组织的高管本尼·托马斯，他不知道有邪教存在，这正是分隔化的程度。托马斯说，脸书和谷歌‘不再是公司，它们是国家’。实际上，它们比国家更强大，因为如果你控制信息，你就控制知觉，也就控制了人类社会。

## 我爱我的压迫者

这种心理把戏的另一种表现是，那些意识到自己正被施压顺从的人，最终会说服自己相信官方叙事，以保护自尊，免于接受自己已经屈服于卑微和顺从的服从这一事实。这样的人成为体制最激烈的捍卫者之一。你随处可见他们对那些宁愿独立思考的人大喊辱骂，而这样做，恰恰提醒顺从者自己屈服于从众的事实。‘你在说危险的胡话，你这个 Covidiot!!’ 你是在说服我，还是在说服你自己？这是一种强大的斯德哥尔摩综合征，定义为：‘一种心理状况，当虐待受害者认同并依恋，或与施虐者建立积极联系时发生。’ 一个例子是人质与绑架者建立联系，甚至‘爱上’绑架者。这种综合征在家庭暴力、受虐儿童、集中营囚犯、战俘以及各种撒旦邪教中都有观察到。以下是 goodtherapy.org 列出的斯德哥尔摩综合征的一些特征：

- 对施虐者或劫持者持正面看法 [参见‘Covid’]。
- 在追究施虐者或绑架者责任方面，不配合警察和其他政府机构 [或者在‘Covid’的情况下，配合警察强制执行并捍卫劫持者的要求]。
- 几乎不或根本不尝试逃脱 [参见‘Covid’]。
- 相信施虐者或绑架者是善良的 [参见‘Covid’]。
- 安抚劫持者。这是一种维持自身安全的操纵策略。随着受害者得到奖励——也许是较少的虐待，甚至是生命本身——他们的安抚行为得到强化 [参见‘Covid’]。
- 习得性无助。这有点像‘打不过他们，就加入他们’。当受害者无法逃脱虐待或囚禁时，他们可能开始放弃，并很快意识到，如果将所有权力都交给劫持者，对每个人来说都更容易 [参见‘Covid’]。
- 对施虐者产生怜悯之情，相信他们本身也是受害者。基于此，受害者可能会发起十字军或使命，去‘拯救’[保护]他们的施虐者 [参见对挑战官方‘Covid’叙事的人所发出的恶毒攻击]。
- 不愿学会与施虐者分离并痊愈。本质上，受害者可能倾向于对施虐者的忠诚高于对自己的忠诚 [绝对要参见‘Covid’]。

思考这些特征，并将其与自 2020 年初以来，全球大量人口的行为进行比较，这些人捍卫政府和当局，而这些政府和当局每一分钟都在摧毁他们的生活和生计，以及他们的子女和孙辈的生活和生计，通过法西斯式的封锁、居家监禁和删除就业，以‘保护’他们免受一个‘致命病毒’的侵害，而这个病毒是由他们的施虐者在知觉上创造出来的，正是为了带来这个结果。这正是大规模斯德哥尔摩综合征。所有同意放弃自由的人都会相信这些感知源于他们自己独立的‘头脑’，但实际上，通过将现实让渡给斯德哥尔摩综合征，他们按定义已经让渡了任何头脑独立性。听听在这个‘Covid’时代顺从大众的‘意见’，涌现出来的只是对官方版本的一切的重复，未经处理、未经过滤、未经质疑。整个编程动态就是这样运作的。我必须是自由的，因为我被告知我是自由的，所以我认为我是自由的。

你可以通过章节主题‘我在思考——哦，但你是在思考吗？’来理解我的意思。绝大多数人并不在思考，更不用说独立思考了。他们只是在重复权威告诉他们要相信的东西，这使他们能够被控制。贯穿这种心态的是一种恐惧，即‘阴谋论者’是对的，这也解释了当我们敢于质疑任何官方叙事时，随之而来的往往是歇斯底里的辱骂。否认是隐藏自己不希望为真的事情的机制。告诉人们他们想听的话很容易，但告诉他们宁愿不发生的事情，则是一个无限更大的挑战。



一个就像是在推一扇敞开的门，而另一个则无论证据规模如何都会遭到激烈抵制。我不想让它成为事实，所以我会说服自己它不是。例子比比皆是：从尽管有迹象却否认伴侣出轨，到对“世界各国以完全相同方式行事的世界事件是中央协调的”这一想法的条件反射式拒绝。接受后者意味着接受一种不可言说的邪恶势力正在努力摧毁你和你孩子的生命，且不惜任何手段来达到目的。谁他妈的想要这成为事实呢？但如果我们不面对现实，结局照样会达成，后果将比今天以反抗暴政的勇气打破否认之墙要糟糕得多且持续不断。

## 连接各点——但怎么做？

感知编程的一个关键方面是描绘一个世界，其中一切都是随机的，几乎没有任何事物与其他事物相关联。随机性本质上无法协调，一旦你将事件视为随机，它们可能相关联的想法就会被当作“铝箔帽团体”的胡言乱语而一笑置之。你无法计划和协调随机性，你这个白痴！不，你不能，但你可以将冷酷计算和长期谋划的事情隐藏在随机性的幻象背后。叛逆心智的基础表现是扫描现实，寻找连接表面随机事物的模式，将像素和点转化为图画。这就是我的工作方式，已有30多年。你寻找人、作案手法和期望结果中的相似之处，然后慢慢地，越来越快，图画便形成了。例如：‘新冠疫情’骗局与人为全球变暖骗局似乎毫无关联，然而它们却是（恰如其分地）同一张面孔上的面具，追求着相同的结果。那些通过罗马俱乐部和其他邪教机构推动全球变暖神话的人，也在散布关于‘新冠’的谎言——比尔·盖茨是一个明显的例子，但这类人数不胜数。为什么同一批人会同时参与两者，而它们显然毫无关联？哦，但它们确实有关联。人员上的共同主题与共同目标相匹配。这两个‘问题’的‘解决方案’都是集中全球权力，以少数人的意志强加于多数人，以‘拯救’人类免受‘新冠’侵害，并拯救地球免受‘生存威胁’（我们需要‘零新冠’和‘零碳排放’）。这些，反过来，又与全球化这一‘点’相连，全球化一词用来描述通过不断的政治和企业扩张、贸易集团以及像欧盟这样的超国家，在生活各个领域集中全球权力。如果你是少数人并想控制多数人，你就必须集中权力和决策权。你集中权力越多，中心少数人对多数人的权力就越大；而权力越集中，中心的人就越有能力更快地集中权力。集中化的势头越来越快，这正是我们所目睹的过程。这样一来，被捏造的‘大流行病’和人为全球变暖的伪装，就服务于全球化的利益，以及邪教内圈掌控全球权力，而这个内圈正是‘新冠’、‘气候变化’和全球化的幕后黑手。至此，随机的‘点’便变成了一幅清晰明了的图画或模式。

Klaus Schwab，这位创立了由盖茨资助的世界经济论坛（邪教机构）的经典邦德反派，于2020年出版了一本书，《大重启》，书中他利用‘新冠’这一‘问题’来证明有必要彻底改造人类社会，以‘拯救’人类免受‘气候变化’的侵害。Schwab说：‘大流行病代表了一个罕见但狭窄的机会窗口，让我们反思、重新想象并重启我们的世界。’他没有提到的是，他所效忠的邪教正是这两个骗局的幕后黑手，正如我在我的书《答案》中所展示的那样。他和邪教不需要重新想象世界。他们确切地知道自己想要什么，这就是为什么他们用‘新冠’摧毁了人类社会，以便在他们宏大的蓝图中‘更好地重建’。他们的工作不是想象，而是让人类去想象并同意他们的计划，同时相信这一切都是随机的。‘大重启’长期以来一直是邪教全球推行法西斯主义的代号，并取代了邪教前线人物（如老乔治·布什）使用的‘新世界秩序’以及源于共济会和更古老秘密社团的‘新纪元’等先前代号，这必定纯属巧合。‘新纪元’出现在美国国玺背面，写作‘Novus ordo seclorum’，位于金字塔和全视之眼这一邪教符号之下（该符号自古以来一直被使用）（图3）。金字塔是人类控制的等级制度，由象征邪教背后力量的光明之眼领衔，我将在后续章节揭露这一力量。‘Annuit Coeptis’一词翻译为‘他眷顾我们的事业’。我们被告知这个‘他’是基督教的上帝，但‘他’并非如此，正如我将要解释的。

![](img/5498538abfbc161f2b27122e7d4df441_330_0.png)

图3：共济会设计的美国国玺和美元纸币上邪教‘神’的全视之眼。

## 愚弄你

与这一切相关的两大邪教感知操纵技巧，是我自20世纪90年代以来称之为“问题-反应-解决方案”（PRS）和“全权主义蚕食”（TT）的方法。探究者可以通过一个简单的问题揭示它们：谁受益？答案通常通过“从犯罪中获益最多的人最有可能是罪犯”这一概念，来识别特定行动或事件的肇事者。拉丁语“Cui bono？”——谁受益？——广泛归功于罗马演说家和政治家马库斯·图利乌斯·西塞罗。难怪这一概念源远流长，因为自有历史记载以来，它一直与人类行为相关。问题-反应-解决方案是每天用来操纵我们的技巧，即秘密制造一个问题（或其幻象），并提供问题的解决方案（或其幻象）。在第一阶段，你制造问题，并将责任归咎于他人或其他事物。这可能涉及金融崩溃、恐怖袭击、战争、全球变暖或大流行病，实际上任何能让你强加‘解决方案’、以当时你希望的方式改变社会的事情都可以。‘问题’不必是真实的。PRS是对感知的操纵，你只需要让民众相信问题是真实的。人为全球变暖和‘新冠大流行病’只需要被感知为真实，民众就会接受当局的‘解决方案’。我将这种技巧称为“无问题-反应-解决方案”。数十亿人在2020年初并非因为存在真正致命的‘新冠大流行病’而温顺地接受居家监禁，而是因为他们感知——相信——情况如此。问题-反应-解决方案的解药是询问谁从拟议的解决方案中受益。几乎总是那些想要通过削减自由和集中权力及决策权来证明更多控制合理性的人。

两次世界大战都是问题-反应-解决方案，它们改变并重新调整了全球社会。两次战争都是由邪教操纵而起的，正如我自20世纪90年代中期以来在书中详细所述的那样。它们极大地集中了全球权力，尤其是第二次世界大战，这导致了联合国和其他全球机构的成立，多亏了洛克菲勒家族和其他邪教血统（如罗斯柴尔德家族）的公开和秘密操纵。联合国是全面世界政府的幌子，我将稍后阐述。纽约联合国大厦所在的土地由洛克菲勒家族捐赠，同一个邪教家族也背后操纵着大制药的手术和药物‘医学’以及作为联合国一部分的世界卫生组织的创建。他们一直是优生运动的中坚力量，并资助了希特勒的种族纯洁专家恩斯特·吕丁。人为全球变暖骗局一直由罗马俱乐部通过联合国策划，而联合国是


通过其政府间气候变化专门委员会制造“问题”，并通过其21世纪议程和2030议程强加“解决方案”，后者要求完全集权全球权力，以“拯救世界”免受联合国自身在制造的气候骗局的侵害。可以看出，这个邪教世界多么狭小，尤其是在其内部圈子中。问题-反应-解决方案的同谋是全权专制渐进法，它在2020年变成了全权专制冲刺。这种技术旨在将精心协调的行动隐藏在看似随机事件的掩护之下。你从“A”开始序列，你知道你正朝着“Z”前进。你不想让人们知道这一点，旅程中的每一步都被呈现为随机发生的事件，而所有步骤串联在一起都朝着同一方向发展。速度在最近时期可能大大加快，但你仍然可以在“Covid”案例中看到渐进法的循序渐进方式，每一项新的强制措施都将我们带入更深的法西斯主义。告诉人们他们必须这样做或那样做才能回到“正常”，然后是这个、那个和这个。随着每一项新要求叠加在之前的要求之上，人民的自由被逐步删除直到消失。蜘蛛随着每一项新的命令更全面地将苍蝇包裹在其网中。当我谈到“Covid”骗局及其如何实施时，我会更详细地强调这一点。全权专制渐进法的另一个主要例子是，邪教创建的欧盟如何通过渐进法的权力逐步集权，从“自由贸易区”变成集权官僚独裁，直到国家成为布鲁塞尔邪教拥有的黑衣人仅仅的行政单位。

对抗无知的解药是知识，而邪教竭力剥夺我们知识，但尽管为此进行了系统性审查，叛逆心智仍可以通过不顾一切障碍大声寻求事实来克服这一点。还有一种思考和感知的方法——认知——甚至不需要姓名、日期、地点类型的事实来识别揭示故事的模式。我将在最后一章谈到这一点。关于人类社会操纵及其目的，你所需要知道的一切，在撰写时仍然以书籍、视频和网站的形式存在，供那些真正想要突破程序化感知墙的人。获取这些知识需要放弃主流媒体作为信息来源，意识到主流媒体由邪教拥有和控制，因此推广符合邪教的大众认知。主流媒体整天、每天都在撒谎。这就是它的功能和存在的理由。它偶尔说真话，只是因为真相和邪教议程非常偶然地一致。如果你向BBC、CNN以及几乎所有其他媒体寻求事实和洞察，你就是在要求被欺骗和感知编程。

## 知道结局，你就会看清旅程

当你不知道世界正被带向何方时，事件似乎是随机的。一旦你知道，随机就变成了精心策划。“知道结局，你就会看清旅程”是我长期使用的一句话，用来为看似无关的日常事件提供背景。一个问题或问题的幻象，是否会触发一个提议的“解决方案”，从而进一步将社会推向结局的方向？答案几乎总是肯定的，随机——抓啦啦——就变成了明显的协调。那么，这个解锁对日常事件进行大幅扩展理解之门的结局是什么？我将总结其主要方面——细节在我的其他书中——而初次接触这些信息的人将看到，他们以为自己生活的世界是一个截然不同的地方。邪教议程的基础是不断集权，所有此类集权最终都是为了追求全球层面的邪教控制。我长期以来一直将计划中的自上而下独裁的世界结构描述为“饥饿游戏社会”。这个术语显然来自电影系列，该系列描绘了一个世界：少数人生活在受军事保护的高科技奢华中，是统治者，而人口则被谴责在不允许互动的孤立“部门”中陷入极度贫困。“Covid”封锁和旅行禁令，谁不记得？“饥饿游戏”结构控制金字塔在顶层是邪教的内部圈子，底层几乎是全部人口，他们通过对邪教的生存依赖而处于其控制之下。整个结构计划由军事-警察国家保护和强制执行（图4）。

这就是假流行病全球封锁的原因：冷酷地摧毁独立收入和生计，使每个人都依赖于“国家”（控制“国家”的邪教）。我多年来一直在我的书中警告引入“保障收入”——勉强够生的微薄收入——的计划，旨在当就业被AI技术摧毁时强加依赖，而现在则由“Covid”骗局更全面地以极快速度实现。一旦流行病被上演，封锁后果开始删除独立收入，当局就如期开始谈论保障收入和“大重启”的必要性。保障收入将被呈现为仁慈的政府寻求帮助绝望的人民——这种绝望是同一政府行为的直接结果。事实是，这些付款是一个陷阱。只有当你完全按照当局的要求行事，包括大规模疫苗接种（基因操纵），你才能获得这些付款。我们在澳大利亚已经看到了这一主题，那里依赖政府福利的人，如果父母不同意按照政府规定的疯狂的破坏健康的时间表为孩子接种疫苗，他们的福利就会被削减。精心策划的经济崩溃既适用于政府也适用于人民。邪教希望通过创建世界国家来摆脱国家，将国家分割成由世界政府和欧盟等超级国家统治的地区。为此，国家也必须破产，这正通过数万亿的“救助计划”和休假津贴、数万亿的税收损失，以及对“Covid”不惜成本的支出（包括持续的全媒体广告（编程），这使媒体在很大程度上依赖政府收入）来实现。政府支出的清算日——按计划——即将到来，鉴于这是通过印钞而非生产/税收实现的，通货膨胀即将到来，有可能抹去货币价值。在这种情况下，邪教不需要偷你的钱。它根本就不值钱了（参见纳粹掌权前的德国魏玛共和国）。许多人可以接受封锁，同时从所谓的休假津贴中获得一部分收入而无需工作。然而，这些付款取决于人们至少在一家被视为非必要并被命令关闭的企业中有一份理论上的工作。随着这些企业因一次又一次的封锁而关闭而倒闭，休假津贴停止，最终对每个人都会停止。那么呢？这个“那么呢？”正是其目的。

![](img/5498538abfbc161f2b27122e7d4df441_335_0.png)

**图 4：** 我长期警告计划中的“饥饿游戏社会”结构，现在“Covid”骗局使其成为可能。这就是封锁的真正原因。

## 雇佣之手

在“饥饿游戏”邪教精英和依赖人口之间，计划建立一个残暴的军事-警察国家（两者融合为一支力量）。这一进程已经酝酿很长时间，警察看起来越来越像军队，并携带相匹配的武器。流行病骗局使这一进程加速得如此之快，以至于


封锁居家监禁由精心招募的法西斯头脑和愚蠢的体制仆从残酷执行。警察和军队计划合并为一个由世界政府领导的全球结构中的中央指挥世界军队，而这个世界政府甚至不会通过目前存在的选举操纵来选举产生。世界军队甚至不计划是人类，而是将使用由人工智能控制的机器人技术，主要针对人口进行战争。我几十年来一直在警告这一点，而现在世界各地的军队正被这项人工智能技术所改变。我描述的全球政权是一种被称为技术官僚制的特定法西斯形式，其中决策不是由无知且被收买的政客做出的，而是由非选举产生的技术官僚——科学家、工程师、技术专家和官僚做出的。邪教拥有和控制的硅谷巨头是技术官僚制的例子，它们已经拥有远比政府更大的力量来指导世界事件。它们正在通过审查来选择政府。我知道有些人将“大重启”称为马克思主义共产主义接管，但法西斯主义和马克思主义是同一暴政的不同标签。告诉那些生活在法西斯德国和斯大林主义俄罗斯的人，他们自由被剥夺和生活被控制的方式有什么区别。我可以称其为法西斯技术官僚制或马克思主义技术官僚制，两者都同样准确。带有世界政府结构的《饥饿游戏》式社会将监督一支世界军队、一家世界中央银行和一种单一世界无现金货币，对植入微芯片的人口强加其意志（图5）。扫描其不同元素，看看虚假的疫情正以多么快的速度将社会推向这个方向。23个国家的领导人和世界卫生组织（WHO）在2021年3月支持了关于在“卫生紧急状态”中进行“国际合作”的全球威胁的想法，各国应该“作为全球社区团结起来，进行超越这场危机的和平合作”。去掉奥威尔式的废话，这意味着迈向世界政府的又一步。该计划包括一个我最早在1993年就警告过的无现金数字货币系统。就在“新冠”刚开始时，深度腐败的谭德塞，这个腐败且仅仅是跑腿的世界卫生组织“头目”，说有可能通过接触现金感染“病毒”，最好使用无现金手段。这个说法是荒谬的胡说八道，和整个“新冠”心理把戏一样，与“健康”毫无关系，而与推动邪教议程的每个方面有关。由于谭德塞的谎言，现金的使用急剧下降。邪教的剧本涉及一种单一的世界数字货币，最终将在技术上嵌入人体。中国是邪教的一个巨大全球中心，如果你观察那里发生的事情，你就会知道为每个地方计划了什么。中国政府正在开发一种数字货币，这将允许通过AI对任何被摄像头拍到违反其荒谬法律列表的人立即扣除罚款，而且钱将是可编程的并带有到期日，以确保除了邪教及其代理人之外，没有人能积累财富。

![](img/5498538abfbc161f2b27122e7d4df441_337_0.png)

图5：邪教长期以来一直在努力构建的全球控制结构，而这一结构已被“新冠”虚假现象极大地推进。

## 农奴制如此“聪明”

邪教的计划比大多数阴谋论研究者所认识到的要广泛、极端和全面得多，我将在章节“谁控制邪教？”和“逃离维提科”中讲述欺骗和控制的真正深度。即使我们所知道的世界也已经足够疯狂。我们正在被越来越复杂和控制性的技术所淹没，其标题是“智能”。我们有智能电视、智能电表、智能卡、智能汽车、智能驾驶、智能道路、智能药丸、智能贴片、智能手表、智能皮肤、智能边境、智能人行道、智能街道、智能城市、智能社区、智能环境、智能增长、智能星球……我们周围智能的一切。智能技术和运作方法旨在相互连接，创建一个连接整个人类社会（包括人类思想）的全球智能网络，以创建一个中央指令的“蜂巢”思维。“智能城市”是人口稠密的超级城市的代码，通过AI实现全面监控和控制。像5G这样更具破坏性的频率通信系统已经在没有任何官方健康和心理影响测试（影响巨大）的情况下推出。5G/6G/7G系统是运行智能网络所需要的，每一个都对身体和思想更具破坏性。删除独立收入对于通过结束私有财产所有权（除了邪教精英）将人们迫使进入这些AI监管的监狱至关重要。邪教的“大重启”现在公开预见一个全球社会，其中没有人会拥有任何财产，一切都将被租用，而邪教将在政府和公司的名义下实际上拥有一切。目标一直是利用封锁大规模摧毁收入来源，当人们陷入贫困和无法偿还的巨额债务（问题）时，邪教的资产会提出以交出所有财产和财产为交换来减免债务（解决方案）。一切——字面意义上的一切，包括人——都将通过AI连接到互联网。多年前我就警告过即将到来的物联网（IoT），其中从你的汽车到冰箱的所有设备和技术都将接入互联网并由AI控制。现在我们已经到达那里，还有更多即将到来。下一个阶段是万物互联（IoE），计划将包括将AI连接到人类大脑和身体，用中央控制的AI思维取代人类思维。与其通过控制信息和审查来操纵感知，那些感知将直接通过AI来自邪教。你怎么想？你会认为AI决定你想要的任何东西。从人类的角度来看，将不再有个人“思考”。太不可思议？疯子的胡言乱语？根本不是。硅谷的邪教控制的疯子们多年来一直在告诉我们这个计划，而没有解释真正的动机和计算后果。这些人包括谷歌高管兼“未来学家”雷·库兹韦尔，他强调2030年是这一计划将开始实施的年份。他说：

> 我们的思维……将是生物思维与非生物思维的混合体……人类将能够扩展自身的局限性并在“云端思考”……我们将在大脑中植入通往云端的网关……我们将逐渐融合并增强自己……在我看来，这就是人类的本质——我们超越自身的局限性。

随着技术远远超越我们本身，那仍属人类的微小比例会变得越来越小，越来越小，直到完全可以忽略不计。

库兹韦尔和邪教控制的硅谷的推销话术是，这将使我们变成“超人”，而真正的目标是使我们成为后人类，不再是我们所熟知的意义上的“人类”。整个全球人口将连接到AI，成为由外部传递的感知组成的中央控制的“蜂巢思维”。正在安装以向世界强加邪教意志的智能网络正在建设中，以允许特定地点——甚至一个地点——控制整个全球系统。从这些主要控制中心，绝对包括中国和以色列，任何连接到互联网的东西都可以随意开启或关闭和操纵。能源系统可以被切断，通过互联网的通信可以被中断，计算机控制的无人驾驶自动驾驶汽车可以被驶离道路，医疗设备可以被关闭，潜力是无限的，考虑到AI和互联网连接现在在多大程度上运行着人类社会。如果我们允许这继续下去，我们还什么都没看到。自动驾驶汽车制造商正在与执法部门合作，生产设计为如果检测到最多100英尺外闪烁的警察或紧急车辆时自动靠边停车的汽车。在警察拦停时，汽车将被解锁，而



车窗会自动下降。车辆只会带你去计算机（国家）允许的地方。2022年起英国和欧盟所有新车取消燃油车并安装限速器，这是通向电子计算机化交通的步骤，而对此你最终毫无控制权。这幅图景甚至比“邪教”全球网络或网络还要庞大，等我讲到“蜘蛛”的本质时，这就会变得清晰。所有这些事件与DNA操纵性“疫苗”（它们并非“疫苗”）的推行之间存在联系，后者以“新冠”骗局为借口。这种联系是将人体从生物状态转变为合成生物状态的逐步展开的计划，这也是为什么合成生物学是主流科学中快速新兴的学科。“新冠疫苗”正在向细胞中注入自我复制的合成遗传物质，以累积方式将我们沿着“极权蚕食”从人类1.0推向合成生物人类2.0，后者将在物理和感知上连接到智能电网，以100%控制每一个思想、感知和行为。人类需要醒来，而且要快。

这是关于“结果”计划走向的最简要解释，但足以让你看到正在我们周围发生的旅程。初次接触这些信息的人将已经在全新的语境下看待“新冠”。随着我们继续深入，我会添加更多细节，但关于琐碎的证据，请参阅我的巨著《答案》、《触发点》以及《你需要知道却从未被告知的一切》。

现在——叛逆心智如何看待“世界”？

## 第二章

### 叛逆感知

> > 聪明与智慧是两回事
> > 乔治·R·R·马丁

对程序化心智与叛逆心智之间差异的简单定义是：前者只看到点，而后者将它们连接起来以看到图景。准确读取现实要求观察者（a）知道计划好的结果，（b）意识到一切，但一切，都是相互关联的。

无限现实的整体是相互关联的——这正是其本质——而人类社会作为无限现实的表达，同样适用这一原则。简单的因果关系就是一种联系。结果由原因触发，而结果又成为另一个结果的原因。没有任何事情是孤立发生的，因为它不可能如此。无论在何种现实中，生活都是简单的选择与后果。我们做出选择，这些选择导致后果。如果我们不喜欢后果，可以做出不同的选择，获得不同的后果，这些又通向其他选择和后果。选择与后果不仅相互关联，而且不可分割。如老歌所唱，没有另一个就无法拥有一个。少数人无法控制世界，除非被控制者允许这种情况发生——因果关系，选择与后果。控制——谁拥有它，谁没有——是一个双向过程，一种共生关系，涉及控制者和被控制者。“他们夺走了我的自由!!”好吧，是的，但你也把它交给了他们。人类受到大规模控制，是因为人类默许了这种控制。这一切都是因果关系，简直就是一种互惠交易。同样，各种世界事件都是相互关联的，而“邪教”不停地劜售随机和巧合的幻觉，以维持对他们至关重要的、将图景隐藏于点状感知之中的认知。叛逆心智知道这一点，并不断扫描世界以寻找连接模式。这对于理解世界发生的事情至关重要，没有这种视角，清晰是不可能的。首先，你知道计划好的结果，然后你识别旅程中的步骤——那些日复一日看似随机的事件，当与结果相关联时，不再表现为孤立事件，而如谚语所说，是一系列朝着同一方向发展的事件。我将举一些例子：

### 政治木偶戏

我们被告知要相信政治是“对抗性”的，即不同信仰的政党为权力进行无休止的角力。这在某种程度上——仅限于某种程度上——可能曾经有些道理，但如今“不同”政党之间的分歧是修辞性的，而非意识形态的。甚至连修辞也正在融为一体，因为各政党驱逐了任何剩余的自由思想者，而其他人则屈服于对持有“错误”观点之人日益加剧的恐吓。“邪教”并非新现象，正如我的书籍所记载，可以追溯到数千年前。其跨代入门者一直在操纵事件，随着全球权力越来越集中，其效果越来越显著。在古代，“邪教”通过君主制体系确立控制，其中“特殊”血线（稍后详述）仅凭出生权并击败其他声称同样出生权的人，就要求拥有作为国王和女王统治的权利。然而，当人们足够成熟，看清这种暴政的不公并要求对谁来治理他们有发言权时，时代就变了。请注意这个词——治理他们。不是服务他们——而是治理他们，因此政府被定义为“对社区、社会和国家的成员、公民或居民的行为所施加的政治方向和控制；对国家、社区等事务的方向”。政府行使控制而非服务，就像之前的君主制一样。奇怪的是，仍有像英国这样的国家，由君主和一个官方对君主负责的政府统治。英国及加拿大、澳大利亚和新西兰等英联邦国家的国家元首，是由一个家族中谁与谁发生了无保护性行为以及顺序来“选定”的。掐我一下，这不可能是真的。哎呀！该死，是真的。大多数国家君主制的终结提供了一个潜在的真空，某种形式的自由公正社会可能由此产生，而“邪教”对此早有准备。君主制曾服务于其利益，但面对如此广泛的反对，它无法继续下去，而且，用人们能看到的“王室”独裁，取代为躲在“民主”概念背后的“人民”独裁，提供了更大的操纵可能性，并能将协调的暴政隐藏在“自由”的幻象之下。

民主被相当错误地定义为由民众选举产生的政府。事实绝非如此。它是由部分民众（而且仅在理论上）选举产生的政府。这个“部分”甚至不必是多数，正如我们在多数决选举中屡次看到的，所谓的多数党获得的票数还少于“落败”政党的总和。民主可以让政府政党凭借少数票数获得全部权力。这是一种把暴政包装成自由的花招。七千四百万支持特朗普的美国人在2020年那场明显可疑的选举中没有投给乔·拜登的“民主党”，然而，拜登政府（受“邪教”控制）不仅没有承认美国社会那大部分人的意愿和感受，而是从第一天起就着手摧毁他们以及他们发言和发表意见的权力。这个空壳拜登及其“邪教”操盘手声称这样做是为了“保护民主”。政治已经堕落到这种疯狂和病态的程度。连接这些点，并将它们与期望的结果联系起来——一个由自封技术官僚运行的世界政府，不再是民选政客。在通过其在政府中的政治代理人运作的同时，“邪教”也在鼓励公众对政客的蔑视，将白痴和无能者置于理论上的权力之上，以便将其删除。其目的是灌输一种公众反应，即对技术官僚说：“好吧，他们做得也不会比那些可怜的政客更糟了。”这一切都是关于控制认知，叛逆心智能看穿这一点，而程序化心智则不能，当他们既不知道计划好的结果，也不知道为达到那个目的所采用的操纵技术时。然而，这种知识是可以学习的，而且很快，如果人们选择获取信息的话。

政治乍看之下似乎很难从中心点控制。我的意思是，看看那些“不同”的政党，你如何能监督它们全部及其组成部分？事实上，由于它们的结构，这非常简单。我们回到了强加与默许的金字塔。组织的结构与整个系统相同。政党并非自由表达的开放论坛。它们是等级制度。我曾是英国绿党的全国发言人，该党声称是一种不同的政治，其中影响力和权力是下放的；但我可以根据亲身经历告诉你——而且现在更糟了——绿党像所有其他政党一样以等级制度运作，无论它们多么试图隐瞒这一事实或自欺欺人地认为事实并非如此。所有政党顶层的极少数人正在指导政策和人事。他们决定你是否在党内晋升或担任政府部长，而要做到这一点，你必须是个唯命是从的人。看看所有那些从未登上权力之巅的异见政治思想家。如果你想在党内进步或达到“高位”，你需要排队并顺从。这种例外确实很少。如果你想竞选议会或国会，你必须说服政党的地方或州级层级选中你，而为此你需要按照等级制度规定的规则玩游戏。如果你当选并希望在更大的结构中进步，你需要继续顺从那些运行等级制度的人所能接受的事项


从金字塔顶端看去。政党是感知的古拉格，而党鞭被任命来“鞭策”政客按等级制度要求投票这一事实，暴露了政客当选是为了服务他们本应代表的人民这一荒谬想法。邪教操纵者和操控早已控制了所有有望组建政府的主要政党，以及至少大部分没有这个机会的政党。新政党一成立，邪教就着手渗透和主导。今天这种情况已达到这样的程度：你会看到各党派（无论是民主党、共和党、保守党、工党还是绿党）的“领导人”视频合集，他们机械重复着同一套邪教咒语“重建美好”和“大重启”，这些内容直接出自邪教歌谱，用来描述全球社会对邪教煽动的“新冠疫情”骗局和人为“气候变化”所做出的转变。看到卡罗琳·卢卡斯——我80年代在绿党时认识的绿党议员——公开支持由邪教操纵者克劳斯·施瓦布代表亿万富翁全球精英提出的计划，这真是令人摇头。

## 多党——一主

政党体系是另一种心智把戏，其发起目的在于用深色西装取代“王室”，来改变独裁的本质——人们曾相信（尽管现在越来越不相信）这些西装代表他们的利益。看穿这一把戏，就能意识到一种单一力量（邪教）控制着所有政党：对主要政党是直接控制，对其他政党则是通过操纵认知和意识形态来控制。你不需要操纵绿党，让他们以“气候变化”之名要求转变社会，因为他们痴迷于这样一个谎言，即这对“拯救地球”是必不可少的。你只需给他们一个平台，他们就会自动去为你的利益服务，同时还自以为在践行环保美德。美国的政治结构完美地说明了两党或多党制实际上是一党专政。共和党由一群由亿万富翁及其跑腿组成、被称为新保守派或Neocons的团体，在幕后一步之遥的阴影中控制。我在书中详细揭露过他们，他们是“小布什”总统愚蠢政策背后的推动力，这些政策包括9/11事件（参见*《触发器》*对官方说法的全面驳斥）、随后的“反恐战争”（恐怖战争）以及对阿富汗和伊拉克的入侵。后者是一个无问题-反应-解决方案，基于邪教操纵者（包括布什和英国首相托尼·布莱尔）关于萨达姆·侯赛因“大规模杀伤性武器”的声称，而这些武器并不存在，战争罪犯布什和布莱尔心知肚明。

![](img/5498538abfbc161f2b27122e7d4df441_346_0.png)

图6：不同的前台人物，不同的政党——相同的控制系统。

民主党在幕后也有自己的“新保守派”团体，我称之为“Democons”，而恍然大悟的一点是——新保守派和Democons听命于更深处阴影中的同一批主人（图6）。在邪教的那个层面，共和党和民主党都由同一批人控制，无论哪个党执政，邪教都在执政。几乎每个国家都是这样运作的，英国尤其如此：保守党、工党、自由民主党和绿党现在都步调一致，无论他们在徒劳地试图显得与众不同时说些什么漂亮话。布什时期，新保守派通过一个名为“新美国世纪计划”的智囊团运作，该智囊团于2000年9月发表了一份题为*《重建美国的防御：新世纪的战略、力量与资源》*的文件，要求美国将“多重、同步的主要战区战争”作为“核心使命”，以迫使包括伊拉克、利比亚和叙利亚在内的国家发生政权更迭。新保守派安排布什（“共和党”）和布莱尔（“工党”）出面入侵伊拉克，在他们离任后，民主党则通过贝拉克·奥巴马（“民主党”）和英国首相大卫·卡梅伦（“保守党”）策划了对利比亚和叙利亚的打击。我们有“不同”的政党和“不同”的人，但却是同一出正在上演的剧本。邪教对政党和人员的控制越紧，他们的政策就越透明地追求同一议程，以至于英国“军靴约翰逊”领导的保守党军政府实施的法西斯式“新冠”强制措施，竟被工党反对，理由是不够法西斯。工党被比作美国民主党，而保守党则类似于英国版的共和党，在大西洋两岸，他们都说着同一种语言，支持邪教要求的方向，尽管有些人更热情一些。国家接连国家，故事如出一辙，因为一切都由中央控制。哦，但特朗普呢？我稍后会谈到他。“政党”体系中的政治“选择”是这样的：你投票给A党，他们执政。你不喜欢他们所做的，所以下次你投票给B党，他们执政。你不喜欢他们所做的，而这与A党几乎如出一辙，为什么不会这样呢？既然两者都受同一力量控制？鉴于只有两个，有时三个，政党有机会组建政府，为了摆脱你不喜欢的B党，你必须再次投票给A党……而你也不喜欢A党。女士们先生们，这就是他们所谓的“民主”，而我们被错误地告知，“民主”是一个与“自由”可以互换的术语。

## 邪教中的邪教

此时，我需要介绍全球邪教的一个主要表现形式，即萨巴蒂亚-弗兰克主义。Sabbatian也拼作Sabbatean。我在此做一总结。我在其他作品中已发表过重大揭露和详细背景。萨巴蒂亚-弗兰克主义结合了两个冒充“犹太”男子的骗子的名字：萨巴泰·泽维（1626-1676），一位拉比、黑魔法师和神秘主义者，他自称是犹太弥赛亚；以及雅各布·弗兰克（1726-1791），一位波兰“犹太人”、黑魔法师和神秘主义者，他自称是“弥赛亚”泽维和圣经族长雅各的转世。他们跨越两个世纪，建立了萨巴蒂亚-弗兰克派邪教，该邪教在全球邪教操纵人类社会中扮演着重大，甚至核心的角色，而全球邪教的起源远比萨巴泰·泽维更早。在此我应强调两点，以回应那些将尖叫“反犹主义”的尖锐声音：（1）萨巴蒂亚-弗兰克派并非犹太人，他们只是冒充犹太人，以犹太表象掩盖自己的邪教；（2）我关于这个邪教的信息来自犹太来源，他们早已意识到自己的社会和社区已被闯入的萨巴蒂亚-弗兰克派渗透和接管。渗透自17世纪萨巴蒂亚-弗兰克主义正式起源以来，就是其基础技术。泽维的萨巴蒂亚派吸引了大量追随者，被描述为犹太历史上最大的弥赛亚运动，传播到非洲和亚洲，他承诺犹太人将回到以色列的“应许之地”。萨巴蒂亚主义不是犹太教，而是对主流犹太教所代表的一切的颠倒。以至于这个邪教在犹太教禁食日设立节日，凡犹太教禁止的事，萨巴蒂亚派都被鼓励甚至命令去做。这包括乱伦以及今天被称为撒旦教的行为。成员被禁止在教派外通婚，并且有一套系统，让他们的孩子在长大到足以被信任不会无意中向外人透露任何事情之前，都对自己所参与的内容一无所知。全球邪教至今仍在使用同样的系统，而萨巴蒂亚-弗兰克主义对其影响巨大，并现在很大程度上控制着它。

泽维及其萨巴蒂亚派遭遇挫折，原因是伊斯兰奥斯曼帝国苏丹在中东（即现在的土耳其共和国，泽维所在地）进行干预。该


苏丹给了他两个选择：证明他的‘神性’，改信伊斯兰教，或者面对酷刑和死亡。说来也罢，采维选择了改信，或者至少表面上如此。他的一些支持者幻想破灭，逐渐离去，但许多人没有，还有300个家庭也改信了——仅在理论上——伊斯兰教。他们继续在这个伊斯兰烟幕背后，遵循萨巴蒂安主义的目标、规则和仪式，并被称为‘隐秘犹太人’或‘唐梅’，意思是‘转向’。这颇具讽刺意味，因为他们并没有‘转向’，反而躲在一个虚假的伊斯兰人格背后。表面上是一种东西，实则是另一种东西的这种过程，将成为萨巴蒂安主义的标志，尤其是在采维去世后，18世纪撒旦教徒雅各布·弗兰克出现，这个邪教演变为萨巴蒂安-弗兰克主义，并探索出了更深层的堕落和渗透，其中包括——至今仍包括——人祭和与儿童发生性关系。萨巴蒂安人走到哪里，恋童癖和撒旦教就跟到哪里，好莱坞如此充斥着儿童虐待和撒旦教，这真的令人惊讶吗？好莱坞是由萨巴蒂安-弗兰克主义者建立的，并且至今仍由他们控制。好莱坞一直是全球感知编程和操纵的主要载体之一。有多少人相信电影中描绘的‘历史’版本，而那实际上是对真理的歪曲和颠倒（再次）？拉比马文·安特尔曼在他的书《消除鸦片》中将弗兰克主义描述为‘完全邪恶的运动’，而犹太教授格肖姆·绍勒姆在《犹太教中的弥赛亚观念》中谈到弗兰克说：‘在他的所有行为中，[他]是一个真正腐败堕落的个人……犹太历史上最可怕的现象之一。’弗兰克被传统拉比开除教籍，采维也是如此，但弗兰克毫不气馁，并得到了罗斯柴尔德家族的重要支持，这个臭名昭著的银行王朝的内核是萨巴蒂安-弗兰克主义者，而不是犹太人。对罗马教会和梵蒂冈的渗透是由弗兰克发起的，许多唐梅‘再次转向’改信罗马天主教，目的是劫持权力的缰绳。这是一套不断重复的作案手法，并延续至今。假扮成你想要控制的宗教、文化或国家的拥护者，然后操纵你的人进入权力和影响力的位置，主要是作为那些表面上掌权者的顾问、行政人员和‘操纵者’。他们对犹太教、基督教（基督教锡安主义是其中的一部分）、伊斯兰教以及其他宗教和国家都这么做了，直到萨巴蒂安-弗兰克主义像今天这样遍布全球。

## 萨巴蒂安沙特与恐怖网络

伊斯兰教内部的萨巴蒂安-弗兰克主义唐梅的一个表现，是沙特阿拉伯的统治家族——沙特王室，瓦哈比主义这种对伊斯兰教的邪恶歪曲便是通过他们而来。这是基地组织和ISIS或伊斯兰国等恐怖组织所遵循的暴力信条。瓦哈比主义是沙特阿拉伯的砍手砍头‘宗教’，用于让人民始终处于恐惧状态，以便这个闯入者沙特王室能够继续统治。基地组织和伊斯兰国得到了沙特王室的大量资助，同时由美国的萨巴蒂安-弗兰克主义网络创建和指导，该网络通过五角大楼、中央情报局以及无论哪个‘党派’的政府运作。18世纪中叶，建立瓦哈比主义的头目是一个名叫穆罕默德·伊本·阿卜杜勒·瓦哈布的萨巴蒂安-弗兰克主义‘隐秘犹太人’，他假扮成穆斯林。他的女儿将嫁给穆罕默德·本·沙特的儿子，后者在1765年去世前在大英帝国的支持下建立了第一个沙特国家。本·沙特的继任者于1932年与英国和美国结盟建立了现代沙特阿拉伯，这使他们能够夺取伊斯兰教在麦加和麦地那的主要圣地的控制权。他们自那以后就一直在决定逊尼派伊斯兰教的方向，而伊朗是什叶派版本的主要中心，这里至少是他们之间公开冲突的根源。萨巴蒂安网络利用其瓦哈比极分子，以‘基地组织’和‘伊斯兰国’的名义实施问题-反应-解决恐怖袭击，以证明一场毁灭性的‘反恐战争’的合理性，对人口进行日益增加的监控，并吓唬人们顺从。叛逆心智的另一个洞察是这种街头智慧：仅仅因为一个国家、地点或人民遭到攻击，并不意味着那些表面上代表该国家、地点或人民的人不是攻击者的幕后黑手。他们往往是袭击的策划者，因为可以以‘拯救人民免受恐怖分子’的名义来证明由此带来的社会变革是合理的。

我在 _触发器_ 中详细展示，萨巴蒂安-弗兰克主义者才是9/11的真正策划者，而不是被归咎于所发生之事的‘19名阿拉伯劫机者’。观察单以9/11之名所证明的一切，就中东入侵、大规模监控和控制而言，这些满足了由萨巴蒂安新保守派发表的《新美国世纪计划》文件所提出的要求。表面上看似敌人的人，实际上是同一支萨巴蒂安团队内部深处的参与者。以色列和阿拉伯‘王室’独裁统治都由萨巴蒂安人统治，以色列与沙特阿拉伯、阿拉伯联合酋长国（阿联酋）等最近的和平协议，只是将幕后一直存在的情况正式化。自1948年以色列被轰炸和恐吓建立以来，巴勒斯坦人一直遭受着怪诞的暴政，从来没有机会。萨巴蒂安-弗兰克主义者控制着以色列（所以萨巴蒂安人喜爱的暴力和战争始终是主题），他们也控制着巴勒斯坦人寻求真正支持却从未得到的阿拉伯国家。阿拉伯世界的‘王室’，如沙特阿拉伯、巴林、阿联酋等，全都是萨巴蒂安人，效忠于邪教的目标，而不是对其阿拉伯人口最有利的事情。他们通过虚假声称自己拥有统治的基因权利的‘王室王朝’，并雇佣残暴的军队强加自己的意志，从自己的人民手中偷走了石油和金融资源。

## 撒旦式的“启蒙”

撒旦教徒雅各布·弗兰克于1773年与另外两名萨巴蒂安人——罗斯柴尔德银行王朝的创始人梅耶·阿姆舍尔·罗斯柴尔德（1744-1812），以及耶稣会教育出身的骗子犹太人亚当·魏什普特——结成联盟，这导致了巴伐利亚光照会的成立，最初使用另一个名称，时间是1776年。光照会将是法国大革命（1789-1799）背后的操纵力量，也参与了美国独立战争（1775-1783），无论是在光照会正式成立之前还是之后。魏什普特后来（公开地）成为了一名新教基督徒，这是典型的萨巴蒂安风格。我读到，他的名字可以解码为亚当-魏斯-豪普特，即‘率先引领知情者的人’。他并非领导者，因为他是下属，但他确实领导着下属，开展了一场至今仍在继续的转变人类社会的十字军运动。这一主题早在1785年就得到了证实，当时一名叫兰茨的骑马信使据称被雷击中，他的马鞍包里发现了大量光照会文件。他们将其与魏什普特联系起来，并详细说明了世界接管计划。与‘新冠’法西斯主义相关的当前事件，早已在酝酿很长时间。雅各布·弗兰克于1760年被捕后，被天主教宗教裁判所监禁了13年，获释后他前往德国法兰克福，即罗斯柴尔德家族的家乡和总部，在那里与梅耶·阿姆舍尔·罗斯柴尔德和魏什普特达成了联盟。罗斯柴尔德安排让弗兰克获得男爵头衔，他成为了一位富有的贵族，在德国、奥匈帝国和其他欧洲国家拥有大量犹太追随者。其中大多数人会相信他站在他们一边。

‘光照会’这个名字来自《佐哈尔》，后者是犹太教神秘‘圣经’卡巴拉的一部作品集。‘佐哈尔’是萨巴蒂安-弗兰克主义信仰的基础，在希伯来语中，‘佐哈尔’意为‘辉煌’、‘光辉’、‘被照亮的’，因此我们有了‘光照会’。他们声称自己是‘启蒙者们’，因为他们的知识被系统性地隐瞒于人类人口之外，并通过全球秘密社团网络或邪教中经过精心挑选的入门者一代代传承。隐藏的知识包括对邪教对世界的议程以及我们集体现实本质的认识，我将在后面探讨。邪教‘启蒙’由自由女神像所持的火炬象征，这座雕像由巴黎的法国共济会成员赠予纽约，他们深知它所代表的意义。‘自由’象征着在……崇拜的女神



作为巴比伦的塞米拉米斯王后或伊什塔尔。其意义将变得清晰。再次注意无处不在的颠倒主题，即“自由”女神像实际上象征着大规模控制（图7）。一座镜像雕像矗立在巴黎塞纳河中的一个岛上，纽约自由女神像便起源于此（图8）。一座自由火焰的大型复制品矗立在巴黎阿尔玛隧道顶部，戴安娜王妃曾在 _最大的秘密_ 中描述的邪教仪式中于此丧生。路西法“带光者”与这一切有关（以及我们将看到的更多内容），“路西法”是萨巴提安-弗兰克主义及其相关撒旦教的核心人物。萨巴提安派拒绝犹太教妥拉，即摩西五经，也就是旧约中被称为创世记、出埃及记、利未记、民数记和申命记的“摩西五书”，犹太教和基督教声称这些是“上帝”在西奈山向摩西口授的。萨巴提安派说这些不适用于他们，他们试图用《佐哈尔》取代它们，以将犹太教及其信徒吸收进他们的颠倒中，而这是更大范围全球颠倒的表达。他们想要删除所有宗教，并强迫人类崇拜一种单一世界宗教——萨巴提安撒旦教，这也包括崇拜大地女神。撒旦主题正越来越多地被引入主流社会，而虽然基督教目前是首要摧毁目标，其他宗教也计划效仿。

![](img/5498538abfbc161f2b27122e7d4df441_353_0.png)

图7：伪装成自由女神像的巴比伦邪教女神，手持路西法“带光者”的火焰。

![](img/5498538abfbc161f2b27122e7d4df441_354_0.png)

图8：巴黎自由女神的镜像，纽约版本便起源于此。

## 马克思兄弟

拉比马文·安特尔曼在 *消除鸦片* 中将光照会与雅各宾派联系起来，雅各宾派是法国大革命的推动力量。他将两者都与正义者联盟（Bund der Gerechten，即正义同盟）联系起来，那是向世界强加共产主义/马克思主义的网络。安特尔曼写道：

> > 正义者联盟最初的内圈由天生的天主教徒、新教徒和犹太人[萨巴提安-弗兰克派渗透者]组成，各自分支的代表制定了最终摧毁其信仰的计划。异端天主教徒制定了他们认为需要一个世纪或更长时间才能最终摧毁教会的计划；背教犹太人则是为了最终摧毁犹太教。

萨巴提安派创建的共产主义与这一反宗教议程相连，因为共产主义不允许自由信仰宗教。萨巴提安派的“正义者联盟”成为了国际共产党和共产主义者联盟，1848年，“马克思主义”随着萨巴提安代理人卡尔·马克思和弗里德里希·恩格斯的《共产党宣言》而诞生。马克思主义——法西斯主义及其他集中控制的暴政的另一个名称——因“新冠”骗局而在全球范围内被强加，这绝非巧合；马克思主义/法西斯中国正是该骗局的发源地，也绝非巧合。原因将在“新冠：精心策划的灾难”这一章中变得非常清楚。所谓的“醒觉”心态劫持了政治左翼的传统信仰，并用极右翼的虚构“社会正义”取而代之，后者更广为人知的是马克思主义。然而，“醒觉”者将被其自身所感知的“革命”吞噬，而这实际上是亿万富翁和亿万富翁公司假装自己是“醒觉”者所策划的工作。马克思主义被“醒觉”者宣传为“资本主义”的替代品，而我们并没有“资本主义”。我们拥有的是卡特尔主义，市场被资助“醒觉”的邪教亿万富翁和公司所垄断。亿万富翁喜爱马克思主义，因为它让人民处于奴役地位，而他们则从顶端控制一切。终极天真的“醒觉”者认为自己在“改变世界”，但实际上是邪教在进行改变；当他们发挥了关键作用并变得多余时，他们也将成为目标。光照会-雅各宾派是法国大革命期间被称为“恐怖统治”（1793年和1794年）的幕后黑手，当时雅各宾派马克西米连·德·罗伯斯庇尔及其奥威尔式的“公共安全委员会”杀死了17,000名曾经是“革命的朋友”的“革命的敌人”。卡尔·马克思（1818-1883），其萨巴提安派的马克思主义信条已造成至少1亿人丧生，再次成为“醒觉”者的英雄，而这些人一直被其“教育”编程系统地蒙在鼓里，对真实历史一无所知。结果，他们现在推崇一种萨巴提安派的“马克思主义”畸形物，最终将吞噬他们。拉比安特尔曼花费数十年研究萨巴提安阴谋，关于正义者联盟和卡尔·马克思，他说：

与普遍观点相反，卡尔·马克思并未起草《共产党宣言》。他为正义者联盟提供服务而获得报酬，该联盟在其起源国德国被称为正义者联盟（Bund der Geaechteten）。

安特尔曼说，归于马克思的文本是其他人的作品，马克思“只是在重复别人已经说过的话”。马克思是“一个受雇的笔杆子——富有的光照主义者的走狗”。马克思曾著名地说宗教是“人民的鸦片”（这是萨巴提安派妖魔化宗教计划的一部分），安特尔曼将他的著作命名为 *消除鸦片*。马克思出生于犹太家庭，但他的家人改信了基督教（萨巴提安派的惯用手法），他攻击犹太人，尤其是在他的书《没有犹太人的世界》中。通过这样做，他支持了萨巴提安派摧毁传统犹太性和犹太教的计划，我们今天清楚地看到这一点，即以色列的萨巴提安派政府因“新冠”法律而报复性地针对正统派犹太人。我不信仰任何宗教，它几个世纪以来对世界造成了巨大伤害，并充当了感知上的束缚衣。然而，叛逆心智总是在问某事为什么被做。他们是否同意或不同意正在发生的事情并不重要——为什么会发生才是问题。关于宗教，“为什么”可以这样回答：宗教创造了信徒之间互动的社区，而邪教想要拆解所有话语、团结和互动（参见“新冠”封锁），其最终目标是删除所有宗教，建立一种崇拜其“神”的邪教撒旦教单一世界宗教（稍后将详述）。我们在枪支管控问题上也看到了同样的“为什么？”。我没有枪，也不想要，但为什么邪教在寻求解除民众武装，同时执法机构却武装到牙齿？历史上每个暴君在发动最终接管之前都寻求解除民众武装？他们包括希特勒、斯大林、波尔布特和毛泽东，他们在没收之后通过暴力夺取权力。你可以通过那些人在多起枪击事件后立即冲向麦克风利用死者来识别这是邪教议程。极端锡安主义邪教走狗参议员查克·舒默在2021年3月科罗拉多州博尔德市十人被杀后立即介入。简单规则……如果舒默想要，邪教就想要；他那位极端锡安主义的搭档、眼神狂野的参议员亚当·希夫也是如此。与此同时，他们呼吁解除美国人的武装，而许多美国人距离警察响应点很远，舒默、希夫和其余这些被宠坏的小丑却坐在国会山，身后是带刺铁丝网安全围栏，有数千名武装部队以及他们自己的武装保镖保护。住在孤立家庭中的普通人？他们只是潜在的大规模枪手。

## 锡安主框架

萨巴提安-弗兰克派，尤其是罗斯柴尔德家族，是创建“锡安主义”的幕后黑手，这是一个要求在以色列建立犹太家园的政治运动，正如萨巴泰·泽维所承诺的那样。以色列的象征本身源自罗斯柴尔德这个名字的德语含义。王朝创始人梅耶·阿姆舍尔·罗斯柴尔德将家族姓氏从鲍尔改为罗斯柴尔德，即德语中的“红盾”，以致敬法兰克福家族住宅上展示的六角“大卫之星”六芒星。该符号后来出现在以色列国旗上，因为罗斯柴尔德家族在其创建中居于核心地位。六芒星并非犹太教特有的符号，广泛用于神秘（“隐藏”）网络中，常作为土星的象征（原因见我的其他书籍）。锡安主义和犹太教也不能互换。锡安主义是一种政治运动和哲学，而不是“种族”或一个民族。许多犹太人反对锡安主义，许多非犹太人，包括美国总统乔·拜登，自称锡安主义者，以色列中心的唐纳德·特朗普也是如此。美国对以色列政府的支持几乎是唾手可得的，极端锡安主义亿万富翁和公司为两大政党提供了巨大而占主导地位的资金。前众议员辛西娅·麦金尼曾讲述过，她一参选就被人接近，要求“向以色列签署承诺”，并确认她将始终为该国的最大利益投票。所有美国政客都会以这种方式被接近。任何拒绝的人都将得不到包括超级游说团体AIPAC（美国以色列公共事务委员会）在内的庞大而强大的锡安主义游说团体的任何支持或资金。特朗普最大的资助人是极端锡安主义赌场和媒体亿万富翁谢尔登·阿德尔森，而民主党的主要资助人包括极端锡安主义者乔治·索罗斯和极端锡安主义金融及媒体大亨海姆·萨班。有人可能会对索罗斯是“以色列优先者”（受萨巴提安派控制的“以色列优先者”）这一说法感到震惊，但叛逆心智观察行动而非言语，索罗斯捐赠数十亿的地方，萨巴提安派议程都会获益。本着萨巴提安派颠倒的精神，索罗斯承诺捐赠10亿美元用于建立一个新的大学网络，以推广“自由价值观和打击不容忍”。他在年度演讲中宣布了这一消息


2020年1月，在瑞士达沃斯的邪教掌控下的世界经济论坛上，在他在全球范围内对“专制统治者”的“严厉批评”之后。你只能对这种厚颜无耻的谎言发笑。他不笑才是谜。从奥威尔式的“自由价值观和打击不容忍”翻译过来，意思是教导非白人仇恨白人，并让白人因为生来就是白人而厌恶自己。原因将变得清晰。

## “反犹主义”骗局

锡安主义者支持犹太人在巴勒斯坦土地上的家园，这长期以来一直是萨巴蒂安-罗斯柴尔德的目标，但并非为了犹太人的利益。

萨巴蒂安及其全球“反犹主义产业”扭曲了公众和政治舆论，将反对锡安主义的暴力极端行为等同于对所有犹太人的全面攻击和谴责。萨巴蒂安及其全球“反犹主义产业”扭曲了公众和政治舆论，将反对锡安主义的暴力极端行为等同于对所有犹太人的全面攻击和谴责。

这只不过是萨巴蒂安的保护费敲诈，旨在阻止对其议程和活动的合法调查和揭露。

“反犹主义”的官方定义最近已扩展到包括对锡安主义（一场政治运动）的批评，此举旨在进一步阻止揭露在19世纪创造了当今锡安主义的萨巴蒂安渗透者。

叛逆心智会在知道会带来什么麻烦时谈论这些话题。

人们必须决定是想知道真相，还是仅仅因为害怕别人说什么而蜷缩在角落里。

自20世纪90年代以来，萨巴蒂安一直试图将我贴上“反犹主义”的标签，因为我揭露了他们越来越多的背景和议程。

毫无用处、胆小如鼠、欺诈性的“记者”随后不加质疑地重复这些诽谤，在我撰写本节当天，一对名叫本·奎因和阿奇·布兰德的不加质疑的重复者（多么贴切），在建制派宣传单《伦敦卫报》中直截了当地称我为“反犹主义者”，没有任何证据支持。

萨巴蒂安“反犹主义产业”这么说了，他们有什么资格质疑？他们不敢。

讽刺的是，“闪米特”指的是中东几乎完全是阿拉伯语的一组语言。

“反犹主义”变成了“反阿拉伯”，如果这种误解的后果不那么严重，那将是滑稽的。

别费心告诉奎因和布兰德。我不想让他们困惑，上帝保佑他们。

我被称为“反犹主义者”的一个原因是，我在20世纪90年代写道，犹太特工（萨巴蒂安）深度参与了俄国革命，当时萨巴蒂安推翻了罗曼诺夫王朝。

这显然让我成了“反犹主义者”。哦，真的吗？

以下是《触发器》中的一段：

英国记者罗伯特·威尔顿在他的1920年著作《罗马王朝的最后日子》中，通过研究俄罗斯政府的官方文件来确认这些主题，以识别1917年至1919年间布尔什维克统治精英的成员。

中央委员会62名成员中有41名犹太人；人民委员会22名成员中有17名犹太人；1918年至1919年间，556个最重要的布尔什维克职位中有458个由犹太人占据。只有17人是俄罗斯人。

还有，在1917年成立的残忍的契卡苏维埃秘密警察36名成员中，有23名犹太人，他们很快就会遍布全国。

牛津大学20世纪俄罗斯历史专家罗伯特·塞尔维教授发现证据表明，[“犹太人”]列昂·托洛茨基试图确保犹太人入伍红军，并在苏维埃文官机构中占据不成比例的代表性，该机构包括契卡，契卡对“人民的敌人”进行大规模逮捕、监禁和处决。

美国国务院十进制档案（861.00/5339）日期为1918年11月13日，将[美国的罗斯柴尔德银行代理人]雅各布·希夫和一份超级锡安主义者名单列为俄国革命的资助者，从而导致关于“犹太人阴谋”的说法，但所有人都忽略的关键点是，他们不是“犹太人”——他们是萨巴蒂安-弗兰克主义者。

英国的温斯顿·丘吉尔无论是有意还是无意，都犯了同样的错误。他在1920年《插图星期日先驱报》的一期中写道，俄国革命背后的人是“为推翻文明并以停滞发展、嫉妒的恶意和不可能的平等为基础重建社会而进行的全球阴谋”的一部分（参见今天的“醒觉”，因为那是由同一网络创建的）。

丘吉尔说，无需夸大这些“国际性的、大部分是无神论的犹太人”[“无神论犹太人”=萨巴蒂安]在创建布尔什维主义和实际促成俄国革命中所扮演的角色。

丘吉尔说，这无疑是非常重大的，并且可能压倒所有其他因素：“除了列宁这一显著例外，大多数主要人物都是犹太人。”

他继续描述，无论是有意还是无意，萨巴蒂安的作案手法：让傀儡领导人名义上掌权，而他们在背后控制一切：

此外，主要的灵感和动力来自犹太领导人。因此，纯俄罗斯人奇切林被其名义下属利特维诺夫所掩盖，布哈林或卢纳查尔斯基等俄罗斯人的影响力无法与托洛茨基、齐诺维也夫（红色堡垒彼得格勒的独裁者）、克拉辛或拉德克的权力相比——他们都是犹太人。在苏维埃机构中，犹太人的主导地位更加惊人。而且，在反革命特别委员会实施的恐怖制度中，扮演突出（如果不是主要的话）角色的也是犹太人，在一些著名案例中是犹太女性。

我关于犹太“革命者”（萨巴蒂安）在俄国革命中严重不成比例地参与的说法是可证实的事实，但真相对抗萨巴蒂安“反犹主义产业”、其像奎因和布兰德这样的重复鹦鹉，以及如今令人瞠目的所谓“醒觉”“反仇恨”团体网络（这些团体领导层和资金相互交织，其作用是诋毁和沉默任何过于接近揭露萨巴蒂安的人）是没有用的。

我们在法律判决中看到了“真相不是辩护理由”得到证实，加拿大萨斯喀彻温省人权委员会裁定：“真实陈述可以以符合仇恨言论定义的方式呈现，并非所有真实陈述都必须免受限制。”

大多数“反仇恨”活动家本身就被仇恨所吞噬，他们太愚蠢、太无知，不知道自己是如何被利用的。他们沉溺于自己的道德信号表现中，太黑暗了，什么都看不见。

## “革命”游戏

“俄国”革命的背景和方法直接来自萨巴蒂安的剧本，在法国革命和世界各地无数其他革命中都能看到，这些革命看似是人民反对暴政的革命，最终却以公开或秘密的方式变成了更暴政的政权更迭。

战争、恐怖袭击和政权推翻在历史上追随着萨巴蒂安邪教，其代理人将它们制造为“问题-反应-解决方案”，以在通往世界统治的道路上清除反对派。

萨巴蒂安的线索将罗斯柴尔德与光照会、法国革命的雅各宾派、“团结”或正义者联盟、国际共产党、共产主义者联盟以及卡尔·马克思和弗里德里希·恩格斯的《共产党宣言》联系起来，这些导致了罗斯柴尔德资助的俄国革命。

这一序列属于“创造性破坏”的范畴，当你通过不断破坏现状来安装一个新现状，然后再破坏它，从而推进你的全球目标时。

两次世界大战便是例证。

每建立一个新现状，你就离预期结果更近一步。

战争和大屠杀对萨巴蒂安来说是一种集体血祭仪式。

他们之所以痴迷于死亡有很多原因，其中之一是死亡是生命的颠倒。

撒旦教徒和萨巴蒂安痴迷于死亡，经常将教堂和教堂墓地作为他们的仪式目标。

痴迷于颠倒的萨巴蒂安解释了使用颠倒象征主义，包括颠倒的五芒星和颠倒的十字架。

十字架的颠倒与针对基督教有关，但十字架在基督教出现很久以前就是宗教象征，其颠倒更多是关于萨巴蒂安的心态和目标，而非任何单一宗教。

在德国活动的萨巴蒂安是痴迷于神秘主义的纳粹崛起的幕后推手，也是二战后犹太人从德国和欧洲逃往巴勒斯坦和美国的幕后推手。

罗斯柴尔德王朝处于这一进程的最前沿，既作为政治操纵者，也通过资助该行动。

萨巴蒂安为什么要帮助策划纳粹和斯大林对犹太人施加的恐怖，而他们自己却组织了俄国革命？因为萨巴蒂安仇恨犹太人及其宗教，这就是原因。

他们伪装成犹太人，在犹太社会中确保控制地位，并打出“反犹主义”牌来保护自己免受揭露。



通过一个由萨巴蒂安创建和控制的、遍布全球的情报网络所管辖的全球组织网络，该网络涉及一个令人惊叹的军事-情报人员和行动网络，为一个仅有九百万人口的小国服务。其中包括一些犹太资产，他们并非萨巴蒂安，但已被萨巴蒂安说服，认为他们所做的事是为了以色列和犹太社区的利益，以保护他们免受他们自幼以来被编程相信的一个仇恨犹太人的敌对世界的侵害。犹太社区只是一个非常方便的掩护，用来隐藏萨巴蒂安的真实面目。任何接近揭露他们把戏的人，都会被萨巴蒂安安插的人和跑腿的指责为“反犹主义”，并声称所有犹太人都是世界统治阴谋的一部分。我并不是这个意思。我的意思是，萨巴蒂安——真正的仇恨犹太者——已经渗透到犹太社区，利用他们既作为掩护，也作为一种“反犹主义”辩护来对抗揭露。因此，反犹主义产业以这种方式针对研究人员，大多数犹太人认为这是合理且真实的。他们不知道，他们所谓的“犹太”领导人以及国家、情报和军事机构根本不受犹太人控制，而是受萨巴蒂安-弗兰克主义的邪教徒和走狗控制。我曾在网上将我的名字添加到一个亲犹太自由请愿书中，但下次我查看时，我的名字已经不见了，请愿书的简介中还添加了文字来攻击我是“反犹主义者”，这足以说明感知编程的规模。

## Moving on America

我在《触发点》和一章《大西洋横渡》中讲述了这个故事，特别是在以色列建国后，萨巴蒂安渗透到美国，最终掌控了政府行政、通过民主党和共和党的政治体系、像中情局（CIA）和国家安全局（NSA）这样的情报界、五角大楼和大众媒体。通过这个严格分隔的网络，萨巴蒂安及其在摩萨德、以色列国防军（IDF）和美国机构中的特工策划了9/11事件，并将其归咎于19名“基地组织劫机者”，这些人主要来自或与萨巴蒂安统治的沙特阿拉伯有关。这“19人”甚至根本没有上飞机，更不用说驾驶那些大型客机撞向大楼了，而他们驾驶单发轻型飞机也大多不称职。据说汉尼·汉朱尔驾驶美国航空77号航班撞向五角大楼，其转弯和机动动作大多数专业飞行员都说他们会难以完成，而就在六周前，马里兰州鲍伊市高速公路机场的教练就以他不称职为由禁止他租用小型飞机。世界犹太人口仅占0.2%，而其中几乎完全集中在以色列（75%犹太人）和美国（约2%）。这2%和全球的0.2%指的是犹太人，而不是萨巴蒂安闯入者，后者只是那一小部分中的一小部分。当你想到小小的以色列对世界事务有着惊人的影响力，以及“新美国世纪计划”（PNAC）在2000年9月制定了美国反恐战争和针对伊拉克、利比亚及叙利亚的政权更迭战争的蓝图，而该计划由被称为“新保守主义者”的萨巴蒂安创立和主导时，这是一个多么令人警醒的想法。该文件承认，如果没有美国本土遭受重大袭击以及“问题-反应-解决”借口向中东派遣军队作战，该计划在政治上或公众舆论中都不会得到支持。萨巴蒂安新保守主义者说：

> ... [转型]的过程 ... [战争和政权更迭] ... 很可能是一个漫长的过程，除非发生一些灾难性的催化事件——比如新的珍珠港事件。

四个月后，许多起草该文件的人与来自长期萨巴蒂安布什家族的白痴傀儡乔治·布什一起上台。其中包括萨巴蒂安迪克·切尼，他官方是副总统，但实际上在整个“布什”政府期间都是事实上的总统。“布什”就职九个月后，发生了布什当时称之为“21世纪的珍珠港事件”，并且典型的萨巴蒂安时间和象征意义在于，2001年是1941年日本空军对夏威夷珍珠港袭击的60周年，这使得富兰克林·德拉诺·罗斯福总统能够将美国卷入一场由萨巴蒂安煽动的第二次世界大战，而他在竞选活动中曾说绝不会这么做。证据确凿，罗斯福及其军事和情报网络知道袭击即将发生却未采取任何行动阻止，但他们确实确保美国最重要的海军舰艇当时不在夏威夷。珍珠港袭击中有三千美国人死亡，与9月11日一样。到2001年9/11那年，萨巴蒂安已广泛渗透美国政府、军队和情报行动，并利用其分隔的资产策划了“基地组织”袭击。如果你读《触发点》，你会看到在袭击发生前、中、后，在政治、安全、法律、执法、金融和商业权力的关键职位上集中了大量“犹太”特工（萨巴蒂安渗透者），以策划、实施袭击并掩盖痕迹，这简直令人震惊——当我想到世界人口中只有0.2%、美国人中只有2%是犹太人，而萨巴蒂安渗透者只是其中的一小部分时，我确实是说震惊。9/11阴谋的一个核心基础是通过以色列（萨巴蒂安）“网络安全”软件实现的“后门”访问，实时劫持政府、军队、空军和情报计算机系统。受萨巴蒂安控制的以色列正在与硅谷争夺对网络空间的主导权，并正在成为网络安全领域的主导力量，这使他们能够访问全球整个计算机系统及其密码。再加上，锡安主义领导的（名义上）硅谷巨头，如谷歌（拉里·佩奇和谢尔盖·布林）、谷歌拥有的YouTube（苏珊·沃西茨基）、Facebook（马克·扎克伯格和谢丽尔·桑德伯格）和苹果（主席亚瑟·D·列文森），以及极端锡安主义对冲基金亿万富翁保罗·辛格在Twitter中拥有10亿美元股份，而Twitter仅名义上由“CEO”大麻吸食者杰克·多西领导。有线新闻主持人塔克·卡尔森谈到多西时说：“医学界曾经争论过吸食一吨LSD是否有永久影响，我认为这场争论现在已经结束了。”卡尔森在多西在国会山听证会上（如果你去掉他的胡说八道）表示他相信言论自由，只要他能决定你能听到和看到什么之后发表了上述评论。硅谷这些“大名人”只是全球邪教的表面人物，尤其是萨巴蒂安，他们才是这些公司的真正控制者。难道还有人奇怪，为什么这些同样的人和公司一直在猛烈审查和封禁像我这样的人，因为我们揭露了邪教议程的任何方面，尤其是关于萨巴蒂安策划的“新冠”骗局的真相？

杰弗里·爱泼斯坦恋童癖集团是一个萨巴蒂安行动。他名义上是“犹太人”，但他是个萨巴蒂安，集团中受害的女性曾告诉我，涉案的“犹太”人数量非常多。爱泼斯坦恐怖事件到处都有萨巴蒂安的印记，与他们的作案手法和对性与仪式的痴迷完美吻合。爱泼斯坦经营着一个萨巴蒂安敲诈集团，为拥有政治及其他影响力的名人提供年轻女孩进行性交易，而一切都在他纽约住所、加勒比海岛屿及其他房产的隐藏摄像头和麦克风中被拍摄和录音。爱泼斯坦的幸存者向我描述了这个监控系统，有些人已经公开。一旦著名政客或其他知名人士知道自己被拍了视频，他们往往就会听从指令。又来了……一旦你掌握了他们的把柄，他们的心和头脑就会屈服。萨巴蒂安在全球广泛使用这种敲诈手段，诱捕政客和其他他们需要按要求行事的人。爱泼斯坦的私人飞机，臭名昭著的“洛丽塔特快号”，有许多知名乘客，包括比尔·克林顿，而比尔·盖茨也乘坐过爱泼斯坦的飞机，并在爱泼斯坦因恋童癖入狱四年后与他会面。据一位在场的目击者称，他们随后在爱泼斯坦纽约住所多次会面。爱泼斯坦臭名昭著的副手是吉斯莲·麦克斯韦，她是摩萨德特工、极端锡安主义的极其腐败的英国商人鲍勃·麦克斯韦的女儿，鲍勃·麦克斯韦曾拥有《每日镜报》报社。麦克斯韦于1991年在他的船上被受萨巴蒂安控制的摩萨德谋杀，当时他成为负担，与他的

商业帝国崩溃，如前摩萨德特工所证实（参见《触发点》）。

## 金钱，金钱，金钱，滑稽的金钱 ...

在谈到最后三位美国总统与萨巴蒂安派的联系之前，我将阐述控制银行和金融对萨巴蒂安派的至关重要性。萨巴蒂安派的梅耶·阿姆舍尔·罗斯柴尔德着手主导这一领域，作为其家族追求全球完全控制的一部分。什么是自由？实际上，就是选择。你拥有的选择越多，你就越自由；选择越少，你就越被奴役。在萨巴蒂安派几个世纪以来创建的全球结构中，对选择起最大决定和限制作用的是……金钱。在世界各地，如果你问人们他们想用生命做什么，以及为什么没有这样做，他们会回答“我没有钱”。这就是这个想法。一群全球多亿万富翁精英被描述为“贪婪”，在某一层面上这是真的；但对金钱的控制——谁拥有它，谁没有——主要不是关于贪婪。它是关于控制。萨巴蒂安派越来越多地掌控金融，并将世界的财富从人民手中吸走。毕竟，我们现在谈论的是“百分之一”，即便如此，最富有的人比这还要少得多。这一切之所以成为可能，是因为一个如此离谱且庞大的金钱骗局，可以理直气壮地被称为骗局中的骗局，其基础是凭空创造“金钱”，并以利息“贷款”给人民。凭空创造的钱被称为“信贷”。萨巴蒂安派几个世纪以来越来越完全地控制了政府和银行，并确保了金融法律，允许银行贷出远超其存款的资金，这种把戏被称为准备金贷款制度。想象一下，如果你能贷出不存在的钱，并向借款人收取利息。你会进监狱。相比之下，银行家们最终拥有豪宅、私人飞机、马里布和摩纳哥。

银行只需在金库中保留其存款和财富的一小部分，并且被允许贷出它们没有的“钱”，称为“信贷”。去银行申请贷款，如果成功，银行家不会将任何真实财富转入你的账户。他们会在你的账户中输入约定的“贷款”金额——比如说 100,000 英镑。这并不是真正存在的财富；它是不存在的、凭空的、凭空创造的“信贷”，从未存在、不存在，也永远不会存在，除了在理论上。信贷除了风什么都不靠，只有买购力，因为人们认为它有买购力，并愿意用它来交换房产、商品和服务。我将这种情况描述为就像你看到的那些卡通人物互相追逐，当他们跑过悬崖边缘时，他们继续在空气中向前奔跑，直到其中一人低头，意识到发生了什么，然后他们都坠入峡谷。萨巴蒂安金融体系的整个基础就是阻止人们低头，除了在他们想要崩溃系统的定期时刻（如 2008 年和正在进行的 2020 年），并从借款人为“凭空贷款”而签署的所有房产、企业和财富作为“抵押品”中获取回报。大多数人认为钱是以某种方式由政府创造的，而它从一开始就是通过银行“贷出”名为信贷的虚幻货币而产生的债务。是的，交易媒介本身从第一天起就是一笔债务，以带息贷款的形式发行。为什么政府不创造免息货币并免息贷给他们的人民？政府受萨巴蒂安派控制，金融系统也受萨巴蒂安派控制，对他们来说，免息货币将是噩梦成真。萨巴蒂安派通过其全球中央银行网络支撑其金融统治，包括私人拥有的美国联邦储备系统和英国英格兰银行，这由一家名为巴塞尔国际清算银行的私人拥有的中央银行协调机构统筹，由包括洛克菲勒和罗斯柴尔德在内的常见嫌疑人创建。中央银行首脑不对政府或人民负责。他们对巴塞尔国际清算银行负责，换句话说，对今天由萨巴蒂安派主导的全球邪教负责。

## 内置灾难

整体银行骗局中包含如此多的组成部分骗局。当你贷出一笔凭空信贷时，理论上只有该贷款金额被投入流通以增加流通中的金额；但你要偿还本金加利息。额外的利息没有被创造，这意味着每笔“贷款”都存在借入金额与必须偿还金额之间的流通资金缺口。流通中的钱永远远远不足以偿还所有未偿公共和私人债务（包括利息）。系统的结构中冷酷地编织着这样一个确定性：有些人会失去他们的房屋、企业和财产，落入银行“贷款人”之手。在“繁荣”时期这不那么明显，当时流通中的钱（和债务）因更多人想要并获得贷款而扩张。当衰退来临，货币供应收缩时，就痛苦地明显，没有足够的钱来偿还所有债务和利息。在“繁荣”时期这不那么明显，当时流通中的钱（和债务）因更多人想要并获得贷款而扩张。当衰退来临，货币供应收缩，并且就痛苦地明显——如 2008 年和当前一样——没有足够的钱来偿还所有债务和利息。萨巴蒂安银行黑帮一直在通过一系列精心策划的繁荣（更多债务产生）和萧条（债务无法偿还，银行以不存在的“信贷”换取债务人的有形财富）来引导人类人口。每次“萧条”，萨巴蒂安银行家都吸收了更多世界的有形财富，最终我们出现了“百分之一”。政府对同一系统负有破产级别的债务，因此被一个它们不控制的系统所拥有。美联储，“美国的中央银行”，是私人拥有的，美国总统仅名义上任命其主席或女主席，以维持它是政府机构的假象。它不是。“美联储”是一个私人银行卡特尔，在 2008 年崩溃后向其关联者和朋友发放了数十亿，并且自 1913 年通过罗斯柴尔德银行代理人雅各布·希夫和保罗·沃伯格以及萨巴蒂安派洛克菲勒家族的隐秘诡计被操纵成立以来，一直受萨巴蒂安派控制。不知怎么的，从占犹太人口百分之二、全球百分之零点二的人口中（记住萨巴蒂安闯入者要小得多），极端锡安主义者在 1987 年至 2018 年间领导了美联储 31 年，以艾伦·格林斯潘、伯纳德·伯南克和珍妮特·耶伦（现任拜登财政部长）的形式出现，耶伦的副主席是以色列-美国双重国籍的极端锡安主义者斯坦利·费舍尔，前以色列银行行长。极端锡安主义美联储主席跨越了罗纳德·里根（“共和党”）、老乔治·布什（“共和党”）、比尔·克林顿（“民主党”）、小乔治·布什（“共和党”）和贝拉克·奥巴马（“民主党”）的总统任期。我们真的应该加上格林斯潘之前的主席，保罗·阿道夫·沃尔克，由吉米·卡特（“民主党”）“任命”，他在格林斯潘接手之前，在卡特和里根政府期间于 1979 年至 1987 年间管理美联储。沃尔克是罗斯柴尔德家族的长期合伙人和商业伙伴。无论哪个“党派”正式执政，美国经济都由同一力量指导。以下是奥巴马、特朗普和拜登政府的成员，看看你能否找出共同主题。

## 贝拉克·奥巴马（“民主党”）

极端锡安主义者罗伯特·鲁宾、拉里·萨默斯和蒂莫西·盖特纳在克林顿政府期间管理美国财政部，其中两人随奥巴马重新出现。极端锡安主义美联储主席艾伦·格林斯潘通过放松管制操纵了 2008 年的崩溃，并在灾难发生前跳船，为极端锡安主义者伯纳德·伯南克让路，向萨巴蒂安派“太大而不能倒”的银行和企业发放了数万亿，包括无处不在的极端锡安主义者高盛，该公司与全球政府主要金融职位之间存在持续的人员旋转门运作。奥巴马于 2009 年 1 月上任时继承了崩溃的后果，幸运的是，他得到了他极端锡安主义的白宫幕僚长拉姆·伊曼纽尔的支持，后者是一名恐怖分子的儿子，该恐怖分子协助在 1948 年轰炸建立了以色列，以及他极端锡安主义的高级顾问大卫·克塞尔罗德，奥巴马两届竞选的首席策略师。




成功的总统竞选活动。埃马努埃尔，后来的芝加哥市长，以及比尔·克林顿的前高级筹款人和战略家，是以色列建国后萨巴蒂安政策的一个例子：将内部家族迁移到美国，以便他们的孩子能出生为美国公民。“奥巴马”在他整个执政期间都选择了这个金融团队，以应对由萨巴蒂安挑起的危机：

- 提摩西·盖特纳 (极端锡安主义者) 财政部长
- 雅各布·J·勒乌，财政部长
- 拉里·萨默斯 (极端锡安主义者)，白宫国家经济委员会主任
- 保罗·阿道夫·沃尔克 (罗斯柴尔德商业伙伴)，经济复苏咨询委员会主席
- 彼得·奥尔萨格 (极端锡安主义者)，管理和预算办公室主任，监督所有政府支出
- 佩妮·普利兹克 (极端锡安主义者)，商务部长
- 贾里德·伯恩斯坦 (极端锡安主义者)，副总统乔·拜登的首席经济学家和经济政策顾问
- 玛丽·沙皮罗 (极端锡安主义者)，证券交易委员会 (SEC) 主席
- 加里·根斯勒 (极端锡安主义者)，商品期货交易委员会 (CFTC) 主席
- 西拉·贝尔 (极端锡安主义者)，联邦存款保险公司 (FDIC) 主席
- 卡伦·米尔斯 (极端锡安主义者)，小企业管理局 (SBA) 局长
- 肯尼斯·费因伯格 (极端锡安主义者)，高管[救助]补偿特别主管

费因伯格将被任命监督对9·11受害者及其家属的赔偿（附带条件），这是一场阻止他们在法庭上质疑官方说法的运动。与此同时，极端锡安主义者伯南克担任美联储主席，这些只是奥巴马政府中效忠于萨巴蒂安控制的以色列的一些极端锡安主义者。奥巴马最大的企业捐助者是极端锡安主义者高盛公司，该公司在其政府中雇佣了许多人。

## 唐纳德·特朗普（“共和党”)

特朗普声称自己是局外人（他不是），来“清除沼泽”。他立即任命极端锡安主义者史蒂夫·姆钦（高盛公司17年员工）为财政部长，以实现这一目标。其他人包括极端锡安主义者加里·科恩（高盛首席运营官，他的首任国家经济委员会主任和首席经济顾问，后来被拉里·库德洛（极端锡安主义者）取代）。特朗普在白宫四年期间的高级顾问是他那险恶的女婿贾里德·库什纳，以色列总理本杰明·内塔尼亚胡的终生朋友。库什纳是一名有罪罪犯的儿子，该罪犯在特朗普任职最后几天被特朗普赦免。特朗普政府中的其他极端锡安主义者包括：

- 斯蒂芬·米勒，高级政策顾问
- 亚伯拉罕·伯科维茨，特朗普及其高级顾问贾里德·库什纳的副顾问
- 伊万卡·特朗普，总统顾问，与贾里德·库什纳结婚时改信犹太教
- 大卫·弗里德曼，特朗普的律师和驻以色列大使
- 杰森·格林布拉特，特朗普组织执行副总裁兼首席法律官，后被任命为国际谈判和巴以冲突特别代表
- 罗德·罗森斯坦，副司法部长
- 埃利·阿布拉姆斯，委内瑞拉，随后是伊朗特别代表
- 约翰·艾森伯格，国家安全委员会法律顾问兼总统国家安全事务副法律顾问
- 安·诺伊伯格，国家安全局副国家经理
- 埃兹拉·科恩-沃特尼克，国防部代理情报副部长
- 埃兰·卡，监测和打击反犹太主义特使
- 伦·霍尔科夫斯基，监测和打击反犹太主义副特使
- 里德·科迪什，总统助理，政府间及科技倡议

特朗普副总统迈克·彭斯和国务卿迈克·蓬佩奥，都是基督教锡安主义者，也是以色列及其目标和野心的强烈支持者。

唐纳德“言论自由信徒”特朗普赦免了许多金融和暴力罪犯，却忽视了要求赦免朱利安·阿桑奇和爱德华·斯诺登的呼声，他们的罪行是揭露了关于政府操纵和腐败以及美国“安全”机构对美国人民进行广泛非法监控的高度相关信息。知道特朗普站在自由和正义一边，而不是效忠于萨巴蒂安控制的以色列的超级罪犯一边，真是太好了。这些包括赦免以色列间谍乔纳森·波拉德，他于1987年根据《间谍法》被判终身监禁。招募波拉德的摩萨德特工亚维姆·塞拉也被特朗普赦免，而阿桑奇则坐在监狱里，斯诺登仍在俄罗斯流亡。塞拉于1987年“逃往”（被帮助逃往）以色列，尽管根据《间谍法》被指控，但从未被引渡。特朗普白宫的一份声明称，塞拉的宽恕得到了本杰明·内塔尼亚胡、罗恩·德默（以色列驻美国大使）、大卫·弗里德曼（美国驻以色列大使）和米里亚姆·阿德尔森（主要特朗普捐助者谢尔登·阿德尔森的妻子，不久前去世）的“支持”。贾里德·库什纳的其他朋友也被赦免，还有被认为正在服有史以来最长的白领刑期（超过800年）的沙洛姆·韦斯，他于2000年被判刑。庞氏骗子埃利亚胡·韦恩斯坦的刑期被减刑，他骗取了犹太人和其他人2亿美元。我提到过阿桑奇和斯诺登被忽视了，对吧？特朗普在军事和政治支持方面几乎满足了萨巴蒂安的所有要求，将美国大使馆从特拉维夫迁至耶路撒冷，这对巴勒斯坦国有着关键的象征性和字面意义，还有由贾里德·库什纳和大卫·弗里德曼设计的“世纪交易”，这给萨巴蒂安以色列政府绿灯，大幅扩大其在被占领的西岸土地上已有的广泛建造仅限犹太人定居点的计划。这通过夺取潜在巴勒斯坦家园的所有土地，使两国“方案”不可能实现，而这自1948年，随后是1967年，阿拉伯控制的加沙地带、西岸、西奈半岛和叙利亚戈兰高地被以色列占领以来一直是计划。所有关于谈判、路线图和拖延的讨论，都是在争取时间，直到西岸被以色列房地产实际占领。特朗普如果看不出自己正在帮助完成这个计划，那将是一个极其愚蠢的白痴。特朗普政府在很多方面就是库什纳政府，这意味着内塔尼亚胡政府，也就意味着萨巴蒂安政府。我理解为什么许多反对各种形式邪教法西斯主义的人倾向于特朗普，但他是萨巴蒂安计划中至关重要的一部分，我将在下一章讨论这个问题。

## 乔·拜登（“民主党”)

几乎丧失认知能力的乔·拜登于2021年1月接任总统，与他的同类空壳副总统卡玛拉·哈里斯一起，成为最新进入白宫的萨巴蒂安跑腿。门牌上的名字可能已经改变，但背后的“党派”——推动他们的力量——保持不变，锡安主义者被任命到与萨巴蒂安计划和政策相关的一系列关键领域。他们包括：

- 珍妮特·耶伦，财政部长，前美联储主席，在姆钦（特朗普）、勒和盖特纳（奥巴马）、萨默斯和鲁宾（克林顿）之后，又一个管理美国财政部的极端锡安主义者
- 安东尼·布林肯，国务卿
- 温迪·舍曼，副国务卿（这样“拜登”的萨巴蒂安外交政策就搞定了）
- 杰夫·齐恩茨，白宫冠状病毒协调员
- 萝谢尔·瓦伦斯基，疾病控制与预防中心负责人
- 蕾切尔·莱文，跨性别副卫生部长（这样“新冠”骗局政策就受控了）
- 梅里克·加兰，司法部长
- 阿莱杭德罗·马约尔卡斯，国土安全部长
- 卡斯·桑斯坦，国土安全部，负责新移民法
- 阿芮尔·海恩斯，国家情报总监
- 安·诺伊伯格，国家安全局网络安全主任（注意，网络安全）
- 大卫·科恩，中央情报局副局长
- 罗纳德·克莱因，拜登的幕僚长（参见拉姆·埃马努埃尔）
- 埃里克·兰德，“领先遗传学家”，科学技术政策办公室主任（参见智能电网、合成生物学议程）
- 杰西卡·罗森沃塞尔，联邦通信委员会（FCC）代理负责人，该委员会控制智能电网技术政策和包括5G在内的电磁通信系统

怎么可能美国人口的2%和世界人口的0.2%，无论谁是总统、是什么党派，政府接连不断地占据如此多的关键职位？这是巧合吗？当然不是，这就是为什么萨巴蒂安建立了他们庞大的全球互锁“反-”


hate’ 恨恨团体谴责任何提出这些触目惊心问题的人为‘反犹主义者’。犹太人在萨巴蒂安支持的纳粹德国中遭受的可怕虐待，为达到此目的被如此利用，这令人作呕且难以言表的恶心。

## 政治融合

萨巴蒂安的操纵已经颠倒了共和党和民主党的角色，在英国保守党和工党之间也发生了同样的情况。共和党和保守党一直被贴上‘右’的标签，而民主党和工党被贴上‘左’的标签，但看看现在的政策立场，民主党-工党‘左’在‘觉醒’的旗帜下，已经比共和党和保守党更向‘右’移动了，‘觉醒’是邪教制造的极右暴政。曾经民主党-工党‘左’捍卫言论自由和人权，而现在他们却试图删除这些权利。正如我之前所说，尽管英国‘军靴’约翰逊保守政府实行‘新冠’法西斯主义，但由领袖基尔·斯塔默领导的工党却要求采取更极端的措施。工党在对前领袖、软弱无能的杰里米·科尔宾发动政治和媒体猛攻之后，非常公开地被萨巴蒂安吸收，指控他和他的党‘反犹主义’都是捏造的。这个‘反犹主义者’宣传计划很明确，所需要的回应是科尔宾迅速而果断地说一声‘滚蛋’，并发表声明，揭露反犹产业（萨巴蒂安）试图沉默工党对以色列政府（萨巴蒂安）的批评，并清洗党内所有反对极端锡安主义（萨巴蒂安）的异议。相反，科尔宾和他的党跪下来安抚施虐者，而按定义这是不可能的。安抚一个要求只会导致新的要求需要被安抚，直到接管完成。就像我说的——‘滚蛋’本会是一个更有效的政策，多年来当萨巴蒂安找我麻烦时（大部分时间都是这样），我自己也用过这个办法并取得了很好的效果。顺便说一句，我把这视为一种巨大的赞美。工党投降的结果是，我们现在有一个由萨巴蒂安控制的保守党，由一个由萨巴蒂安控制的工党‘反对’，在一个单一的萨巴蒂安国家中，正朝着极端暴政的方向发展（萨巴蒂安邪教议程）。在美国情况也是一样。工党的基尔·斯塔默每天都跪着，伸出舌头指向特拉维夫，或者我猜现在是耶路撒冷，而鲍里斯·约翰逊则有一位‘反犹主义沙皇’，前工党议员约翰·曼，他陪伴斯塔默在祈祷垫上。

萨巴蒂安的影响可以在工党的犹太成员中看到，他们因批评以色列而被驱逐，其中包括那些在纳粹德国中遭受苦难的家庭成员。萨巴蒂安人鄙视真正的犹太人，并更严厉地针对他们，因为很难将他们贴上‘反犹主义的’标签，尽管在绝望中他们确实会尝试。

## 第三章

### 推回者诱捕

> 直到你意识到自己的思想是多么容易被操纵，你始终是他人游戏中的木偶
> 埃维塔·奥切尔

我将利用特朗普和拜登的总统任期，来展示一党专政国家的操纵如何在全球政治选择的幻象背后上演。从表面上看，没有两个总统任期会比这更不同，在方向和政策上也看起来更格格不入。

叛逆心智能看透表象，关注结果和后果，而非形象、言辞和废话。邪教发起了一场运动，将美国分为盲目支持其议程的人（即所谓的‘觉醒’心态）和那些反对邪教及其萨巴蒂安人想要去向的人。这为分而治之提供了无限可能，通过让民众互相开战，并允许一个感知上的妖魔化围栏包围推回者，这是1876年小大角战役的现代版本，当时由乔治·卡斯特中校率领的美国骑兵被引入陷阱，被捍卫其数千年土地免遭政府夺取的美洲原住民部落包围并杀死。在这个现代版本中，角色颠倒了，是那些自卫以抵御萨巴蒂安政府的人被包围，而试图摧毁他们的则是政府。这个陷阱多年前就设好了，要解释如何设下陷阱，我们必须回到2016年，回到唐纳德·特朗普作为美国总统候选人出现的时刻。他在共和党初选前后力图击败另外大约20名候选人，在早期阶段许多人认为他根本没有机会入住白宫。据说共和党对特朗普有很大保留，但他不知怎么还是赢得了提名。当你了解美国政治——政治一般——是如何运作时，除非控制共和党的萨巴蒂安操控的‘新保守派’希望如此，否则特朗普不可能成为该党的候选人。我们在维基解密公开的电子邮件和文件中看到了证据，民主党等级体系，即‘德莫康斯’，系统性地破坏了伯尼·桑德斯的竞选活动，以确保萨巴蒂安的跑腿希拉里·克林顿赢得提名成为他们的总统候选人。如果‘德莫康斯’能做到这一点，那么共和党中的‘新保守派’本可以用同样的方式阻挠特朗普。但他们没有，在那个阶段我开始得出结论，特朗普很可能就是被选中当总统的人。如果情况如此，‘为什么’就很清楚了——目标是将美国分为支持邪教议程的‘觉醒者’和转向特朗普的推回者，因为特朗普在告诉他们想听的话。他的支持群体几十年来一直被越来越忽视和失去发言权，尤其是在萨巴蒂安傀儡巴拉克·奥巴马执政的八年里。现在出现了一个说他们语言的人，谈论撤回对政治和经济权力不断全球化的抵制，谈论‘美国’（萨巴蒂安）公司将美国工作岗位输出到中国和其他地方，谈论言论自由的删除，以及大规模移民政策，这些政策进一步摧毁了所有种族的城市工人阶级和曾经的美国中西部腹地的就业机会。

### 谨防蛇舌

那些人如释重负地集体松了一口气，终于有一位政治领袖似乎站在他们一边，但叛逆心智的另一个特征是，你要对那些告诉你想听的话的人比对那些持不同意见的人更加审视。显然，正如我之前所说，人们希望他们想听的话是真实和真诚的，他们更有可能相信这个，而不是相信某人说他们不想听、也不希望成为真的话。销售人员被教导通过精心设计的提问，熟练地引出客户想听的话，并将其作为自己的观点重复给他们，以让目标对象喜欢和信任他们。邪教的资产也是销售人员，在销售感知的意义上也是如此。要读懂邪教的操纵，你必须玩长期和扩展的游戏，不要上政党政治的杂耍秀的当。两个美国政党都是邪教的载体，他们根据议程在当下所要求的不同方式加以利用。特朗普和共和党被用作分裂美国和孤立推回者的焦点，以便为拜登总统任期铺平道路，使其成为美国历史上最极端的任期，通过推进全面的‘觉醒’（邪教）议程，旨在摧毁和沉默现在被贴上纳粹特朗普支持者和白人至上主义者标签的推回者。

萨巴蒂安派希望特朗普入职，原因是极端锡安主义者索尔·阿林斯基（1909-1972）所描述的，他在很久以前就通过‘社区组织’推广‘觉醒’哲学，那时还没有人听说过它。在那个年代，它仍然沿用其传统名称马克思主义。被操纵的特朗普现象的原因在阿林斯基1971年的书《激进分子法则》中有所阐述，这是他推翻民主和其他政权，用萨巴蒂安马克思主义取而代之的蓝图。不出所料，他的待办事项清单在萨巴蒂安的法国和俄罗斯‘革命’以及中国的‘革命’中都很明显，这将在下一章关于‘新冠’骗局的内容中变得非常重要。阿林斯基的追随者中包括深度腐败的巴拉克·奥巴马、众议院议长南希·佩洛西和希拉里·克林顿，她们将他描述为‘英雄’。这三人都是萨巴蒂安的傀儡，佩洛西体现了那种广泛为邪教内核充当门面的傲慢腐败的愚蠢。可以预见，作为萨巴蒂安‘带光者’的倡导者，阿林斯基在他的书的献词页面上将路西法作为最初的激进分子，他获得了


他自己的王国（“地球”，如我们将看到）。阿林斯基的一条金科玉律是选定一个个人，将所有注意、仇恨和指责都集中在他身上，而不是针对无面孔的官僚机构和公司。《激进分子规则》实际上是一本萨巴蒂安手册，其内容几个世纪以来在全世界反复使用，萨巴蒂安凭什么不扶植他们精心设计的反派上台，作为承受所有注意、仇恨和指责的那个个人呢？他们正是这么做的，而我唯一的问题是特朗普知道多少，以及他被操纵了多少。我怀疑两者都有。这是一位1972年去世的人所使用的阿林斯基特朗普技巧。该技巧跨越了历史：

> 选定目标，冻结它，个人化它，两极化它。不要试图攻击抽象的公司或官僚机构。确定一个负责的个人。忽视转移或分散指责的企图。

从特朗普来到虚幻权力的那一刻起，一切都围绕着他。这不是关于共和党政策或舆论，而全是关于特朗普。他所做的一切都被萨巴蒂安主导的媒体以消极、贬损和辱骂的方式呈现，这些媒体由CNN、MSNBC、《纽约时报》和杰夫·贝索斯拥有的《华盛顿邮报》等邪教运作主导——“选定目标，冻结它，个人化它，两极化它。”特朗普被塑造成一个恶魔，被那些恨他的人诋毁，也被那些崇拜他的人视为半神。这样一来，他的支持者也被描绘得同样恶魔化，为后来拜登即将上台时的收尾铺路。到处都是特朗普，这里有个特朗普，那里有个特朗普，处处都是特朗普，特朗普。几乎每则新闻或事件都透过“特朗普”这个镜头来过滤。你爱他或恨他，而你选择哪一种据说定义了你是撒旦的后代还是美德的典范。即使只支持部分特朗普的政策或言论而不支持其他，就足以对你的人格发起攻击。不允许灰色地带。一切都是非黑即白（字面和比喻上）。我认识的一个加利福尼亚人，因对特朗普的仇恨而头脑完全混乱，却还告诉别人应该互相爱护。她完全被后来被称为“特朗普失调综合征”所吞噬，以至于这个显而易见的矛盾对她来说永远不会出现。按定义，任何批评特朗普或赞扬他的对手的人都是英雄，而这位女士将乔·拜登描述为“一位善良、诚实的绅士”，而拜登却是一个经证实的说谎者、大骗子，而且还是个恶毒的家伙。萨巴蒂安确实利用特朗普作为替罪羊分裂了美国，而一路上，对他的支持者的后果时钟一直在滴答作响。

## 受制于他的主人

特朗普在其四年任期内，通过以色列几乎满足了萨巴蒂安所想要的一切。“求，就得着”是他与本雅明·内塔尼亚胡之间的动态，由特朗普的极端锡安主义女婿贾里德·库什纳、他担任以色列大使的极端锡安主义者大卫·弗里德曼，以及极端锡安主义“以色列顾问”杰森·格林布拉特策划。后两人对运营和保护他的商业帝国特朗普集团免于崩溃至关重要，而巨大的商业失败使他永远受制于那些救助他的萨巴蒂安网络。到20世纪90年代初，特朗普欠银行40亿美元无法偿还，其中近10亿美元是他个人而非其公司的债务。这场特大灾难是由于在大西洋城建造两家新赌场并收购庞大的泰姬陵运营而导致的，这引致了沉重的债务偿付。他从72家与萨巴蒂安有重大联系的银行借了巨额款项，尽管债务规模本应让他沿着高速公路住在帐篷里，但银行从未强制执行。BT证券公司和罗斯柴尔德公司制定了一项计划，将特朗普从泥潭中拉出，案件由曾为罗斯柴尔德工作27年的威尔伯·罗斯处理。罗斯在特朗普当选后被任命为美国商务部长。拯救特朗普的另一关键人物是极端锡安主义“投资者”卡尔·伊坎，他收购了泰姬陵赌场。伊坎被任命为特朗普政府金融监管特别经济顾问。他没有待太久，但仍设法在特朗普对钢铁进口征收235%关税前三天出售受钢铁价格影响的持股，赚得据报道3130万美元。这些人运气真是好。特朗普与萨巴蒂安特工长期有着密切联系，他从20世纪70年代初到1986年的导师和法律顾问是黑暗且基因腐败的极端锡安主义者罗伊·科恩，后者曾是1950年代参议员约瑟夫·麦卡锡“共产主义”猎巫行动的首席律师。《Esquire》杂志发表了一篇关于科恩的文章，标题为“别惹罗伊·科恩”。他被描述为纽约最令人畏惧的律师，以及“一个冷酷无情的肮脏手段大师……[拥有]……不止一个黑帮教父在快速拨号中”。科恩的影响力、人脉、支持和保护使特朗普成为纽约萨巴蒂安的前台人物，后者与科恩众多犯罪雇主之一——俄罗斯萨巴蒂安黑手党——有联系。以色列为中心的媒体大亨鲁珀特·默多克由科恩介绍给特朗普，两人开始了长期友谊。科恩于1986年去世，就在纽约州最高法院上诉分部因不道德行为吊销其律师执照几周后。正义的车轮确实转得慢，考虑到科恩漫长的犯罪生涯。

## QAnon的荒诞

我们被要求相信，拥有与萨巴蒂安网络和特工根本联系的唐纳德·特朗普一直在领导反击，以阻止萨巴蒂安为法西斯控制美国和世界而制定的议程。当然他有。一个在白宫任期内被萨巴蒂安行动陷害、其最大金融捐助者是赌场亿万富翁谢尔登·阿德尔森（此人骨子里就是萨巴蒂安）的人？哦，别开玩笑了。特朗普被用来分裂美国，并将反对邪教议程的人归类为“特朗普支持者”、“煽乱分子”和“白人至上主义者”来孤立他们。被称为QAnon的美国情报部门/摩萨德心理战或心理行动，在特朗普时期出现，成为萨巴蒂安运动中将反对者引入那些想要摧毁他们之人设下的陷阱的核心支柱。从一开始我就知道QAnon是个骗局，因为在过去30年里，我以不同名称多次见过同样的情景，并在书中特别写过其中一个。当QAnon崭露头角时，我的反应是“又来了”。同样的剧本每隔几年就被拿出来，并在信纸上添加一个新名称。故事总是采取同样的形式：政府-情报-军事“深层政府”机构中的“内部人”或“好人”将发动对“坏人”的大规模逮捕，其中将包括洛克菲勒家族、罗斯柴尔德家族、巴拉克·奥巴马、希拉里·克林顿、乔治·索罗斯，等等，等等。会给出“好人”采取行动的日期，但日期过去了毫无事端，然后又给出新日期，新日期也过去了毫无事端。每种情况下传达给反对者的核心信息是，他们不必做任何事，因为有“一个计划”，一切都将由内部的“好人”来解决。“相信计划”是QAnon的口号，而唯一的计划就是将反对者误导，让他们信任一个他们认为是真实的心理行动。当心，当心，那些告诉你想听的话的人，并始终核实。直到拜登就职典礼，QAnon仍在声称“风暴”即将到来，特朗普将继续担任总统，而拜登及其爪牙将被逮捕入狱。这永远不会发生，当然也没有发生，但结果发生的事情为萨巴蒂安特朗普/QAnon心理行动提供了那个收尾。

2021年1月6日，大批特朗普支持者聚集在华盛顿特区国家广场，从国会大厦下方聚集，抗议他们认为的普遍腐败和选举舞弊，这些舞弊阻止了特朗普在2020年11月连任总统。我作为一个不支持特朗普或拜登的人说，证据清楚表明，大规模选举舞弊发生以有利于拜登，此人认知问题严重到往往在没有念提词器上为他写好的词时几乎无法连成句子。明显的选票差异包括关于电子投票机的严重问题，这些投票机使选举舞弊变得相对轻而易举，以及在已经进行的先进计票过程中突然出现的数十万张纸质选票，而几乎所有这些



为了拜登。特朗普在关键摇摆州的早期领先优势突然开始缩小并消失。疫情骗局被用作借口，发放几乎无限数量的邮寄选票，且不检查收件人是否仍在世或是否住在该地址。这些选票被发送给大量甚至未曾申请的人。私人组织被雇来收集这些选票，谁知道在它们出现在计票点之前对它们做了什么。美国选举系统数十年来一直被操纵，变成了一个漏洞比瑞士奶酪还多的病态笑话，其明确目的就是操控结果。然后还有由萨巴蒂安科技巨头（如Facebook、Twitter和谷歌拥有的YouTube）进行的犯罪式信息操纵，它们删除了支持特朗普、反对拜登的账户和帖子，而所有支持拜登的内容都被置之不理。萨巴蒂安想要拜登获胜，因为在分裂美国之后，是时候全面推行醒觉并释放邪教议程的每一个方面了。

## 猎人与采集者

极度的硅谷偏见包括《纽约邮报》曝光一场本应在竞选最后几周终结拜登总统竞选的拜登丑闻时封锁信息。据报道，亨特·拜登（他极度腐败的儿子）曾将一台笔记本电脑送到当地商店维修，但未回来取走。时间过去，直到因未付账单而使笔记本电脑成为商店的财产。当店主看到硬盘里的内容后，他将一份副本交给了FBI，但FBI什么都没做，尽管这证实了广泛的腐败：拜登家族利用其政治地位（尤其是在他担任奥巴马副总统期间），在世界各国（尤其是乌克兰和中国）赚取数百万美元。亨特·拜登的前商业伙伴托尼·博布林斯基在该新闻于《纽约邮报》曝光时公开发声，确认他所目睹的腐败，并证实乔·拜登不仅知道正在发生的事情，还从中获利。一家与中国共产党（主席习近平）有着密切联系的中国公司（如同中国所有主要企业一样）交出了数百万美元。乔·拜登甚至在邪教的世界经济论坛一次会议上吹嘘，作为副总统，他曾命令乌克兰政府解雇一名检察官。他没有提到的是，同一个人碰巧正在调查一家能源公司，而该公司正是亨特·拜登腐败组合的一部分。这家公司付给他大笔金钱，唯一原因是他父亲的影响力。鉴于拜登曾公开撒谎说不知道他儿子在做什么，他的总统竞选本应一夜之间结束。然而，几乎整个萨巴蒂安拥有的主流媒体和萨巴蒂安拥有的硅谷都压制了该新闻的传播。仅此一点就极大地助长了2020年大选的操纵。像Facebook的马克·扎克伯格这样的邪教资产也花费了数亿美元，用于支持拜登和选举“管理”。

邪教曾利用特朗普作为分裂美国的焦点，如今却急于引进愚蠢、易于摆布、腐败的拜登来完成这一双重打击。他们绝不会让民意之类的小事挡了他们的路。硅谷广泛审查称选举被操纵的说法，因为选举*确实*被操纵了。出于同样的原因，任何声称选举被操纵的人都被谴责为“白人至上主义者”，包括那些可悲地少数愿意这么说的共和党政客。在媒体上，凡是提到这一说法的地方，都被描述为“虚假说法”，尽管这些自称“记者”的家伙根本没有对该主题进行任何研究。特朗普获得的选票比任何在任总统都多了七百万，而不知怎地一个即将年满78岁、认知有障碍、在竞选期间大部分时间被藏起来不让公众见面的人，竟然获得了比历史上任何总统候选人都多的选票。这说不通。你只需要看看两位候选人的竞选集会，就能看到对特朗普的热情和对拜登的冷漠。成千上万的人会参加特朗普的活动，而拜登却在空荡荡的停车场讲话，通常只有电视摄制组在场，并且他们构图拍摄以掩盖现场无人到场的事实。看到拜登站在讲台上，只对电视摄制组和党内幕后操纵者发表演讲，同时在巨大的提词器屏幕上阅读为他写好的话语的视频曝光，真是可悲。所以，是的，1月6日那些抗议者关于选举操纵的说法有道理，但有些人即将走进邪教深层政府及其QAnon心理战在华盛顿为他们设下的陷阱。这就是国会山骚乱，被荒谬地称为“暴动”。

## 蜘蛛与苍蝇

叛逆心智知道政治中并不存在两个“边”，只有一个边，即邪教，它通过所有“边”运作。这是一场舞台表演，一场木偶戏，旨在引导民众的认知，让他们关注政党和候选人等转移注意力的事物，而忽略那些手握所有线索的木偶师。国会山“暴动”让我们回到了小大角河。在制造了两个截然对立的群体——醒觉者和反击者——之后，陷阱即将被触发。反击者本应被包围和孤立，方法是在公众心中将他们全部与特朗普联系起来，然后将特朗普贴上某种南方邦联领袖的标签。我立刻知道国会山骚乱是一场布局，原因有二。一是骚乱者进入大楼异常轻松，几乎没有可信的抵抗；二是我可以看到——就像2020年初西方的“新冠”骗局一样——邪教如何利用这一局势以极快的速度推进其议程。我30多年来对邪教技术和活动的经验表明，虽然他们确实会利用他们自己未曾制造的局势，但这在具有根本议程意义的事件中从不发生。每当重大事件为邪教徒提供迅速推进其计划的借口时，你会发现这些事件被操纵成那样，其特定目的就是提供那个借口——问题-反应-解决方案。在华盛顿庞大的抗议人群中，只有极少数人试图通过砸窗和撞门进入国会大厦。那无关紧要。整个群体和所有反击者，即使他们不支持特朗普，都将被归类为危险的暴动者和阴谋论者。后一个术语通过1960年代的一份CIA备忘录广泛使用，旨在诋毁那些质疑肯尼迪遇刺荒谬官方说法的人，随后被媒体广泛采用。至今仍被那些不了解其来源的无能“记者”使用，用来诋毁任何质疑权威声称属实之事的人。当你在策划阴谋时，你需要诋毁这个词本身，尽管词典中阴谋的定义仅仅是“与他人秘密策划做坏事或非法活动的行为”以及“为保密而就保持沉默达成的普遍协议”。基于此，几乎无论你往哪里看，都有阴谋。出于显而易见的原因，邪教及其狗腿子媒体必须声称不存在阴谋，尽管该词出现在州法律中，例如共谋诈骗、共谋谋杀和共谋败坏公共道德。

挑衅特工被邪教深层政府广泛使用，用来操纵真正的人，使其以符合预期结果的方式行事。这里所说的“真正的人”是指真正支持特朗普并声称选举被窃取的抗议者。然而，在他们之中，有国家特工穿着特朗普支持者和QAnon的伪装，为国会山骚乱铺路，一些天真的真正特朗普支持者上当了。我将这种情况描述为“蜘蛛对苍蝇说：进我的客厅来吧”。通过醒觉的准军事组织Antifa（反法西斯法西斯分子）散发了传单，号召支持者来华盛顿，装扮成特朗普支持者，尽管他们憎恨他。一些因闯入国会大厦而被捕的人被追溯到Antifa及其伙伴Black Lives Matter。这两个组织都由邪教亿万富翁和公司资助。据其律师称，一名因骚乱被指控的人是一名前FBI特工，持有最高机密安全许可达40年。律师托马斯·普洛坎关于他的当事人、66岁的托马斯·爱德华·考德威尔说道：

他自1979年以来一直持有最高机密安全许可，并为其许可经历了多次特殊背景调查。退役海军后，他



2009-2010年担任联邦调查局科长，职级为GS-12[中级雇员]。

他还创立并经营了一家咨询公司，为美国缉毒署、住房与城市发展部、美国海岸警卫队和美国陆军人事司等美国政府客户执行工作，这些工作通常涉密。

一位法官后来在缺乏阴谋证据或他试图强行进入大楼的证据的情况下，释放了卡德威尔，等待审判。《纽约邮报》援引一名“执法消息人士”的话报道称，在骚乱期间，摄像头拍到“至少两名已知的安提法成员”混在特朗普支持者中，而被捕的暴乱者之一是来自犹他州的约翰·厄尔·沙利文，他是一名极端的黑人命也是命特朗普憎恨者，此前因2020年7月一场BLM-安提法骚乱被捕并被指控，在那场骚乱中司机受到威胁且一人中枪。沙利文是犹他州本土组织“Insurgence USA”的创始人，该组织是由邪教创建和资助的黑人命也是命运动的附属机构。推特曾发布随后又删除的视频，显示特朗普支持者揭露安提法渗透者，还有一组人在骚乱前被拍到换上亲特朗普服装。大楼的安保糟糕透顶——一切尽在掌控。勒罗伊·弗莱彻·普蒂上校是一位长期参与秘密行动并与美国安保机构合作的人，他曾描述过识别谁参与暗杀的明显迹象。他说：

> 没有人需要指挥一场暗杀——它就会发生。主动角色是通过暗中允许它发生来扮演的。这是最关键的线索。谁有权力取消或削减通常的安保措施？

这一原则适用于许多其他情况，当然也适用于2021年1月6日的国会山骚乱。

## 诱捕

在已知有庞大且可能愤怒的人群聚集在国会山附近的情况下，安保机构本应部署大量警力守卫大楼，并让国民警卫队待命，考虑到来自全美各地、受QAnon心理战和特朗普言论鼓舞的人们情绪激动。然而，国会警察的“安保”却薄弱、脆弱，易被突破。部署的警员数量与平日相同，这是一个明显的危险信号。他们既没有配备人员，也没有装备应对可能的骚乱，而骚乱在当时情势下是一个显而易见的可能性。没有安放任何名副其实的防护性有效围栏，也没有应急计划。整件事基本上就是袖手旁观、挥手让人进去。一旦进入内部，警察大多退让，只有一名国会警察例外，他荒谬地在未发出警告的情况下，开枪打死了正爬过破碎窗户的手无寸铁的空军退伍军人抗议者阿什利·巴比特。在必须被视为谋杀的情况下，“调查”拒绝具名或指控该警官。他们只是掀起地毯，把灰尘扫了下去。关于五人在“武装叛乱”中死亡的故事被无休止地重复，尽管没有报道暴乱者使用武器。除了巴比特，其他四人死于心脏病发作、中风以及显然的药物过量。国会警察布莱恩·西克尼克据称是在骚乱结束后仍然活着，之后被灭火器击打头部而死，后来华盛顿医学检查官办公室称他死于中风。西克尼克没有外部伤口。谎言如连珠炮般被传播。没有通过不断重复谎言来构建叙事，直到谎言变成了人尽皆知的“公认真理”。纳粹宣传部长约瑟夫·戈培尔的“大谎言”技巧不断被这个邪教使用，这个邪教在纳粹背后，如今也在“新冠”和“气候变化”骗局背后。戈培尔说：

> 如果你撒一个足够大的谎并不断重复，人们最终会相信它。这个谎言只能在国家能够保护人民免受谎言的政治、经济和/或军事后果的期间维持下去。因此，国家动用一切权力镇压异议变得至关重要，因为真理是谎言的死敌，进而，真理也是国家最大的敌人。

大多数抗议者在国会大厦内畅行无阻。这使得暴乱者在大厦标志性区域（包括参议院议场）被拍摄照片，这些照片可被用作针对所有“反推者”的宣传图片。一位女国会议员将现场描述为“任何人所能想象到的最糟糕的无保安场景”。嗯，前半句是对的，但显然有人确实想象过，并确保它发生了。最广泛流传的照片中，有些人佩戴着QAnon标志，现在这场心理战将被用来给所有QAnon追随者贴上“白人至上主义者”和“叛乱者”这一随处可见的万能标签。2021年4月，当名叫诺亚·格林的穆斯林极端分子在国会大厦开车撞向两名警察并造成一人死亡时，并没有这样的政治和媒体歇斯底里。他们只是失望他不是白人。

## 猎巫行动

政府检察官迈克尔·舍温，一名凶狠、眼神阴郁、职业化的罗威纳犬般的人物领导了“调查”，说它过分了还要轻描淡写一千倍。数百人因持有错误政治观点这一“罪行”被追捕逮捕，有些人仅仅是走进大楼，未实施任何暴力或财产损害，拍了几张照片就离开，却被关进监狱。他们被贴上“共和国威胁”的标签，而拜登却坐在白宫里签署为他代拟的行政命令，这些命令正在拆解“共和国”。即使法官裁定一对母子不应入狱，政府仍将他们关押在那里。一些被捕者在华盛顿遭到狱警严重殴打，一名男子的律师称他头骨骨折且一只眼睛失明。与此同时，一名女子被一名国会警察无故开枪打死，我们不得知道他是谁，更不用说他遭遇了什么，不过那也不会是什么大事。邪教的QAnon/特朗普诱捕旨在识别和孤立“反推者”，然后将他们定为目标，一路将其粉碎和抹杀，这取得了巨大成功。看到政治和媒体的反应，你会以为俄罗斯人持枪入侵大楼，并让参议员排队等待行决队。

女国会议员亚历山德里亚·奥卡西奥-科尔特斯是一个长在女人身体里的孩子，一个“可怕的两岁”，我我我我，一个程度如此之大以至于言语无法形容的“醒来”自恋者。她说当“叛乱者”敲打她办公室门时，她以为自己会死。结果发现，骚乱发生时她根本不在国会大厦里，而“敲门声”是一名国会警察。她自称“幸存者”，这对所有真正遭受暴力和性侵害的幸存者来说是一种侮辱，而她却过着被宠坏的特权生活，靠说胡话为生。她的“醒来”同事、另一位超级自恋者拉希达·特莱布在描述暴乱者在场时她不在大楼里对她造成的毁灭性影响时也崩溃了。奥卡西奥-科尔特斯和特莱布是完全“醒来”的女国会议员团体“The Squad”的成员，还有伊尔汉·奥马尔和阿亚娜·普雷斯利。就我所见，“The Squad”可以通过其激烈的反白人种族主义、反白人男性议程，以及一如既往的这些案例中，大脑细胞停止运作来识别。

通常的嫌疑人立即以民主党极端锡安主义参议员和操盘手查克·舒默和亚当·希夫的形式介入骚乱案，要求因特朗普“在叛乱中的角色”而弹劾他。同一对蠢货曾领导过针对特朗普的失败弹劾，那是关于捏造的“俄罗斯通串”胡言乱语，声称俄罗斯帮助特朗普赢得了2016年大选。我没想到特拉维夫已搬到莫斯科附近。我必须找一张最新地图。俄罗斯骗局是一个萨巴蒂安行动，旨在让特朗普忙碌且无能，并阻止任何与俄罗斯的亲善，因为邪教希望将其保留为一个随时可拉出来的感知敌人。傀儡拜登上任后开始攻击俄罗斯，因为邪教寻求在全球制造更多动荡、分裂和战争。一场为期两年的“俄罗斯通串调查”闹剧，由不太聪明的前9/11联邦调查局局长罗伯特·穆勒领导，有19名律师、40名联邦调查局特工以及情报分析师、法务会计师和其他人员支持。





员工，吞噬了数千万美元，却未发现任何俄罗斯通串的证据，这点连十岁孩子第一天就能告诉他们。现在，同样愚蠢的舒默和希夫又想就国会“暴动”（insurrection）对特朗普发起第二次弹劾，而舒默那停滞不前的头脑称其为另一个“珍珠港”，还有人将其与9/11相提并论，9/11中有3000人死亡，而在CNN看来，还要与1990年代的卢旺达种族大屠杀相提并论，那次大屠杀估计有50万至60万人被杀害，25万至50万女性遭到强奸，整个城镇的人口被砍刀砍死。纯粹为了邪教政治目的而做这些比较，对那些受苦并失去生命的人来说简直是侮辱，这再次证实了我们所面对的冷酷非人性。舒默是个十足的白痴，希夫也是，但他们服务于邪教议程，听命行事，所以能得到照顾。说到白痴——另一个贯穿俄罗斯和国会弹劾企图的蠢人是参议员埃里克·斯威尔韦尔，他竟有胆量指责特朗普与俄罗斯通串，却同时与一名名叫克里斯汀·方（Christine Fang）或“方方”的中国间谍同床共枕，这简直就像一部007电影，毫无疑问由克劳斯·施瓦布扮演那个住在秘密岛屿、控制着指向世界各国首都的太空激光武器的家伙。方方扮演的是邦德的渗透女友角色，我相信她比起与脑残的斯威尔韦尔共枕、闭目想着中国，会更喜欢这个角色。FBI最终警告斯威尔韦尔注意方方，这给了她逃回中国独裁政权的时间。他们真体贴。特朗普的第二次弹劾也失败了，这不足为奇，因为弹劾本应罢免现任总统，而等到弹劾发生时，特朗普已不再是总统。这些人正在管理你们的国家，美国，好吧，官方上是这样。可怕，不是吗？

## Outcomes tell the story - always

这一切的结果——反叛心智关注的正是结果，而非言辞——是一场恶毒、歇斯底里且显然预谋已久的攻击针对推backers（Pushbackers）展开，旨在审查、沉默和诋毁他们，甚至剥夺他们谋生的权利。此后，他们被谴责为“国内恐怖分子”，需要像基地组织和伊斯兰国一样对待。“国内恐怖分子”是一个标签，邪教自1995年俄克拉荷马城爆炸案以来一直试图让其成立，那次爆炸被归咎于“极右翼国内恐怖分子”。如果你读过《触发点》，你会看到那次爆炸明显是深层政府在比尔·克林顿政府期间实施的问题-反应-解决方案，那个政府腐败到连词典对该术语的定义都远远不足以形容。近30,000名士兵从美国各地调往拜登就职典礼时空荡荡的华盛顿街道。其中一万人留下，借口是保护首都免受暴动分子侵害，但实际上更多是心理编程，旨在使军队用于国内执法正常化，以支持邪教的军警国家计划。拜登的法西斯政府开始在军队中清洗“错误思想者”，即任何不支持“觉醒”（Woke）的人。国会大厦周围架起了带有刺刺铁丝网的围栏，“自由之国”在象征和字面上进一步被拆解。拜登的就职和QAnon心理行动（Psyop）的利用，完成了这个圆圈。

自19世纪内战以来，美国从未如此分裂，推backers（Pushbackers）被孤立并被贴上恐怖分子的标签，而现在，正如早已注定的那样，邪教立即开始删除所剩无几的自由，并通过美国历史上最受控制的“总统”挥手之间，转变美国社会，他（至少在官方上）领导着自1776年7月4日该国宣布独立以来最极端的政权。拜登在就职初期几乎每小时都发布不经辩论、独裁式的行政命令，涵盖邪教愿望清单的整个范围，包括削弱与墨西哥边境的管控，允许成千上万移民非法进入美国，以改变美国的人口结构，并输入足以改变选举的被认为是民主党选民的人数。接着是拜登对已经非法居住者（估计高达2000万甚至3000万）的驱逐大赦。国会面前的一项法案授予任何能证明自己在过去两年内仅从事农业工作180天的人美国国籍，以便“大农业”长期确保其奴隶劳动力。还有计划将波多黎各等新州加入联邦，并将华盛顿特区设为州。这些都是确保邪教控制的“觉醒”民主党永久执政计划的一部分。

## Border – what border?

我在其他书中详细揭露过，大规模移民进入美国和欧洲是邪教网络的工作，由乔治·索罗斯及其全球开放社会（开放边境）基金会为此及其他目的花费的数十亿美元提供资金。仅在美国就能看到影响，人口在短短30多年里增加了1亿，主要是通过移民。我在《答案》中写道，计划是让如此多的人越过南部边境，使数量变得不可阻挡，而现在，在邪教控制的拜登之下，我们已经到了这一步。中美洲的萨尔瓦多将正在发生的事情的规模放在了语境中。现在三分之一的人口居住在美国，其中大部分是非法的，还有更多人正在路上。其方法是经济上摧毁中美洲和南美洲国家，并通过像MS-13这样的持刀精神病帮派传播暴力，该帮派总部位于萨尔瓦多，现在在许多美国城市运作。拜登强加的南部边境松散安保意味着边境实际上已经开放。他在“当选”之前说，如果他成为总统，他希望看到人们涌向边境，这给了人们在选举日后这样做的绿灯，从而为美国和移民造成了随后的人道灾难。当涌潮来临时，愚蠢的亚历山德里亚·奥卡西奥-科尔特斯说这不是“涌潮”，因为他们是“儿童，不是叛乱分子”，而“涌潮”一词（拜登使用）是“白人至上主义者”的说法。这个虚伪的女士也许有一天会进入最基本智力的领域，但不会是很快。

萨巴蒂安和邪教正在通过将暴力人员和帮派混入真正移民之中来恐吓美国城市，并通过压垮无法应对大量新来者的服务来摧毁美国。欧洲也在发生类似的事情，西方社会普遍成为人口和文化转变及动荡的目标。该计划要求暴力和犯罪，以制造恐吓、恐惧和分裂的环境，索罗斯一直在资助美国各地地方检察官的选举，这些检察官随后停止起诉许多罪行，减少暴力犯罪的刑期，并尽可能释放暴力罪犯。萨巴蒂安们正在制造混乱，以便秩序——他们的秩序——能以经典的问题-反应-解决方式做出回应。共济会格言说“Ordo Ab Chao”（秩序产生于混乱），这就是邪教不断制造混乱以强加新“秩序”的原因。这就是邪教不断制造混乱的原因。“新冠”骗局可以从那些乘飞机进入美国的人被迫进行“新冠”检测，而涌过南部边境处理设施的移民却不需要检测中看出。没有任何东西阻碍大规模移民，如果这意味着无视政府自己的“新冠”规则，那也随它去。反正他们知道这全是胡说八道。对此的任何反弹都会被“觉醒者”和萨巴蒂安的前组织，如由可怕的乔纳森·格林布拉特领导的极端锡安主义反诽谤联盟，谴责为“种族主义”，而该联盟同时认为以色列不应给予更多巴勒斯坦阿拉伯人公民身份和投票权，否则“犹太人口”（实际上是萨巴蒂安网络）将失去对该国的控制。

## Society-changing numbers

拜登的主人们宣布，像萨尔瓦多这样的国家非常危险，因此其人民必须出于人道主义理由被允许进入美国，而中美洲许多国家的大部分地区谋杀案件数量却少于美国像……



巴尔的摩。这并不是说中美洲不可能是个危险的地方，而受邪教控制的美国政府早就一直在制造这种局面，同时拆解经济，这是一个长期计划，旨在驱使人们北上进入美国。中美洲的部分地区非常危险，但在其他地区，故事被大大夸大，以证明放宽移民标准的合理性。移民们被提供美国的免费医疗和教育，作为另一项前往边境的诱因，而且在进入美国之前没有要求必须经济独立，以防止美国资源被耗尽。你不能责怪移民寻求他们认为会更好的生活，但他们正被邪教利用，为其黑暗而邪恶的目的服务。自拜登上任以来的数字巨大。2021年2月，已知有超过10万人试图通过南部边境非法进入美国（2020年同月为3.4万人），3月则达到17万人——比2020年3月增长了418%。这些数字只是已知的人数，而不是那些未被发现进入的人。一名国会议员估计，单月非法越境移民的真实数字为25万人，而拜登当前政策下这个数字只会上升。控制墨西哥一侧边境的杀人贩毒暴徒团伙要求钱财——数千美元——才允许移民渡过里奥格兰德河进入美国。与此同时，敌对的墨西哥贩毒帮派（如今在全球运营）每周在边境发生多次枪战，他们装备有先进的军用级武器、手榴弹和装甲车。当国会大厦被数千名军队“保护”免受不存在的“威胁”，而其他人当时仍在阿富汗的邪教新保守主义战争中部署时，美国南部边境被任其自生自灭。这不是无能，而是冷酷的算计。

到2021年3月，边境设施中关押着1.7万名无人陪伴儿童，其中许多人被人口贩子拐卖，用于恋童癖网络，并在北上美国的途中遭到强奸。这不是猜测——这是事实。许多被指定为儿童的人实际上是十几岁的男孩或更年长。与此同时，“醒者”们摆出自我纯洁的姿态，鼓励贫困和悲惨的人们来到美国，在旅途中和边境都要面对这场噩梦，而众议院议长南希·佩洛西这个伪装的人物则发表虚伪的演说，谈论关心移民。这个女人很邪恶。“醒者”们谴责特朗普在边境把孩子关在笼子里（奥巴马也干过，嘘），但现在他们却睡在地板上，无法使用淋浴，一个边境设施超员729%。拜登的疯狂甚至提议将移民从南部边境飞往与加拿大的北部边境进行“处理”。整个混乱局面由超级锡安主义者国土安全部长、愚蠢的骗子亚历杭德罗·马约尔卡斯监督，他禁止新闻摄像机在边境设施拍摄，以防止美国人看到发生了什么。马约尔卡斯说并没有禁止新闻团队；只是不允许他们拍摄。与他一同在国土安全部的，还有拜登任命的另一位超级锡安主义者卡斯·桑斯坦，负责监督新的移民法律。桑斯坦厌恶阴谋研究者，以至于他建议应该禁止或对持有此类观点的人征税。这个人并非疯狂或什么。他完全适应良好，但适应什么才是问题所在。批评正在发生的事情，你就是“白人至上主义者”，而早先的非白人移民也反对影响他们生活和机会的人数。贫困地区的黑人尤其受到不受控制的移民和与那些愿意以更低工资工作的人竞争的加剧的伤害。随着西班牙裔在原本黑人居住的地区变得更加占主导地位，他们也在失去投票权。对他们来说这是一个恶性循环，而背后的亿万富翁们却喋喋不休地谈论他们多么关心黑人和“种族主义”。这一切都不是出于对移民或黑人的同情——那只是空话。移民反而被无情地剥削来改造美国，而他们离开的国家正在失去未来，欧洲也是如此。大规模移民如今可能是“醒觉”民主党人的作为，但可以追溯到1986年《移民改革与控制法》（并非如此），该法案由共和党英雄总统罗纳德·里根签署成为法律，给数百万非法居住在美国的人提供了大赦，并为人们前往南部边境提供了其他诱因。这里我们又看到了一党专政在起作用。

## 救我综合征

我一直在揭露的邪教议程的几乎每一个方面，在“拜登”最初的几天就已展现出来，而压制反抗者则处于一切的最前沿。叛逆心智会以与支持者和拥护者截然不同的视角来看待特朗普时代和QAnon，因为点点滴滴都已连接起来。QAnon/特朗普心理战给了邪教它所寻求的一切。我们可能不知道特朗普意识到自己被利用的程度有多深或多浅，但那是个次要问题。这种钳形攻势产生了预期的结果：分裂美国，并孤立反抗者。要扭转局面，我们必须寻找新的赋权途径，这些途径不包括通过我所谓的“救我综合征”——“我希望别人来做，这样我就不用做了”——将我们的权力交给其他人和群体。在人类历史上我们一直看到这种现象在起作用，QAnon/特朗普心理战只是与其他所有现象并存的最新化身。宗教是这种现象的明显表达，当人们寻求“神”或牧师来拯救他们，或告诉他们如何得救时，然后还有像特朗普这样的“救我”政客。政治是一种转移注意力的手段，而不是“救世主”。它是阻止积极变革的手段，而不是使其成为可能。

“救我综合征”总是伴随着同一个反复出现的主题：将你的权力交给你相信会拯救你的对象或事物，而你真正的“救世主”却每天早上从镜子里回望着你。叛逆心智者在这方面始终保持警惕，并不断提出“我能做什么？”的问题，而不是“别人能为我做什么？”甘地说得对，当他说：“你必须成为你希望在世界上看到的改变。”我们确实就是一直在等待的人。我们不断面临大量理由，让我们将权力让渡给他人，并忘记真正的权力在哪里。人类有人数优势，而邪教没有。它必须利用转移注意力和分裂来针对来自团结的不可阻挡的力量。宗教、政府、政客、企业、媒体、QAnon，都是这种权力转移和稀释的不同表现形式。拒绝将权力交给政府，反而将其交给特朗普和QAnon，这并不是走向新方向，而只是在海报上换上新名字，循环利用旧方案。随着我们继续深入，我将探讨这一现象，以及如何打破那些让我们在重复认知的迷雾中重复历史的循环和重复。

目前，我们将转向整个人类历史中最有力的例子，即当你放弃权力时所带来的后果。我当然说的是“新冠”骗局。

## 第四章

### “新冠”：精心策划的灾难

事实对那些投身欺诈的人构成威胁

DaShanne Stokes

我们可以通过运用迄今所概述的叛逆心智方法论，轻松揭开“新冠疫情”骗局的真正原因。我们将从比较长期策划的邪教结果与“新冠疫情”结果开始。了解结果，你就会看清历程。

我多年来在书中一直强调的“饥饿游戏社会”计划，就是极少数人通过持续的依赖来控制绝大多数人。要制造这种依赖，必须摧毁独立的生计、企业和就业，使人口依赖国家（邪教）通过保证的微薄收入来维持生活的基本必需品。只要收入独立性仍然存在，邪教的野心就会受挫。有了这些知识，一旦开始谈论“封锁”并关闭除被认为“必要”的企业之外的所有企业，以“拯救”我们免受所谓“致命病毒”的侵害，就很容易看出“疫情”骗局正在走向何方。像亚马逊和沃尔玛这样的邪教公司自然被视为“必要”，而妈妈和爸爸的小店和商店却被法西斯法令关门歇业。结果，随着每一次新的封锁和新法规，更多不属于邪教的中小型甚至大型企业倒闭了，而邪教巨头及其代言人却每秒钟都在财务上变得更加肥硕。妈妈和爸爸的


被剥夺了收入和谋生权利，而杰夫·贝索斯（Amazon）、马克·扎克伯格（Facebook）以及谢尔盖·布林和拉里·佩奇（Google/Alphabet）等人的财富已达到创纪录水平。该邪教通过进一步剧烈的财富集中来增加自身权力，而竞争对手则被摧毁并陷入依赖状态。封锁正是为了实现这一目标而发起的，与健康毫无关系。我的兄弟保罗花了45年建立一家公交维修业务，但封锁意味着公交车连续数月只以正常水平的一小部分运行。全世界有数以亿计的类似故事。终生的努力被邪教的多亿富翁及其在政府和执法部门的走狗冷酷地摧毁，这些人继续通过向民众征税来维持生计，却剥夺了这些同一群人谋生的权利。如果制定和执行这些决策的人不得不面对他们所影响的人所面临的同样经济困难，情况会大不相同，但他们从不这样做。

## 地狱之门

在这一切背后，充分知道自己在做什么以及为什么的，是邪教特工比尔·盖茨这个精神变态的人物。他在世界卫生组织的傀儡特罗斯于2020年3月宣布“Covid”为大流行病。世卫组织在2009年宣布“猪流感大流行病”的前一个月就更改了“大流行病”的定义，而根据之前的定义，那并不算大流行病。“Covid”也是如此。原定义包括……“由传染性病原体引起的感染，在不同国家同时发生，相对于感染人口比例具有显著死亡率”。新定义取消了对“显著死亡率”的要求。即便从定义上看，这场“大流行病”也是一场欺诈，但盖茨却要求实施摧毁经济的封锁、学校关闭、社交距离、强制戴口罩，为地球上的每个男人、女人和儿童接种“疫苗”，并对拒绝者实施严厉后果和限制。谁给了他这种权力？是他所效忠的邪教，他就像一个穿着短裤的小男孩，听从他爸爸的指令。他和他那个精神变态的老婆在说即将到来的情况会更糟时甚至都在笑（他们知道那是计划好的）。盖茨以所有精神病患者都有的那种不以为然的方式，回应了关于他所做之事对世界经济影响的提问：

嗯，它不会归零，但会萎缩。全球GDP可能将遭受有史以来最大的打击[盖茨说这话时在笑]……在我有生之年，这将是最大的经济打击。但你没有选择。人们表现得好像你有选择似的。当人们可能会被感染时，他们不想去体育场……人们深受这些统计数据的影响，深知自己可能成为传播链的一部分，老年人、他们的父母和祖父母都可能受到影响，所以你不能说无视这里正在发生的事情。

如果未来几个月做得好，特别是在富裕国家，将有能力重新开放，但对于整个世界来说，只有在大部分人口接种疫苗后，正常状态才会恢复。

这个人没有同情心或共情能力。他怎么可能有，毕竟他就像所有邪教参与者一样是个精神病患者？我个人认为，除此之外，他还患有严重的精神疾病。看看他的眼睛，你就能看出这一点，还有他那疯狂挥舞的手臂。除非你精神有问题并且处于精神病态的最极端端，否则你不会对自2020年初以来的世界人口做他所做的事。尤其是当你知道——正如我们将看到的——“Covid”病例和死亡都是伪造的，是大规模数据美化的产物时，你尤其不会这么做。盖茨提到的“这些统计数据”基于一种“检测”，这种检测根本不是在检测“病毒”，而他一直都知道这一点。他在邪教的大力支持下，作为一个臭名昭著的冷酷软件推销员发了财，而现在他却在购买对“卫生”（死亡）政策的全球控制权，而他所影响的人口却没有任何发言权。这真是令人震惊的暴行。盖茨谈到人们深受对“Covid”的恐惧影响，而这恰恰是因为他和他的全球网络每分钟都在对他们撒谎，并得到一个他严重影响并投入数亿资金支持的撒谎媒体的支持。他向包括BBC、NBC、半岛电视台、Univision、PBS新闻小时、ProPublica、国家杂志、《卫报》、《金融时报》、《大西洋月刊》、德州论坛报、《今日美国》出版商Gannett、《华盛顿月刊》、《世界报》、调查记者中心、普利策危机报道中心、全国新闻基金会、国际记者中心、解决方案新闻网络、Poynter媒体研究所以及更多媒体机构提供了巨额资金。盖茨无处不在于这场“Covid”骗局，这个人必须终身入狱——或被送进精神机构——他的钱应分发给那些他从中获得巨大精神病态快感去摧毁的人。

## 暴力肌肉

《饥饿游戏》式的全球结构要求一个军警合一的国家——将两者融为一体——该力量残酷地将邪教的意志强加于民众，并保护邪教免受公众叛乱。在这方面，“Covid”骗局也持续不断地“馈赠”着。世界各地经常由那些被口罩遮住面孔、表现得像希特勒和墨索里纳的纳粹党卫队及法西斯黑衫军和棕衫军的白痴机器人和精神病患者来执行那些往往违法、荒谬且自相矛盾的“Covid”规则和法规。对政府精神病患者及其无知跑腿所颁布规则的最小偏离，都会被这些口罩法西斯们抓住不放。对公众抗议者的暴行很快变得司空见惯，甚至连女孩、妇女和老人都不例外，那些手持警棍的勇敢之徒——我称他们为“口罩党”——驱散和平抗议，并向那些连谋生都困难、更不用说支付数百英镑去行使曾经被视为人权的事情的人发放罚单，就像撒花糖碎片一样。英格兰东米德兰兹诺丁汉警察的机器人“口罩党”因一群人参加儿童生日派对而罚款11,000英镑。几十年来，我记录了执法部门的转变：真正正派的警官被精神病患者和脑死亡者取代，他们会高兴且残酷地做主人吩咐的任何事。现在他们被放出来对付公众，我要强调这一点：这一切都不是偶然发生的。警察与公众之间关系的逐步变化，是那些知道这一切将走向何方的人在幕后策划的，对各级权力和官方行政人员的认知重塑也是如此，通过诸如Common Purpose之类的组织的“培训课程”来实现，该组织成立于20世纪80年代末，在英国布莱尔时代获得巨大推动，直至成为全球现象。所谓的公共“仆人”开始将民众视为敌人，警察也是如此。这是行为操纵组织和网络爆炸的开始，它们正在为2020年伊始释放的对人类心理的全面战争做准备。我将在书中后面更详细地讲述这一点，因为这是正在发生的事情的核心部分。

警察亵渎风景名胜以阻止人们聚集，并因女性独自在乡村步行“离家太远”而逮捕她们。在我居住的怀特岛警察局，有傲慢无知的警长在Facebook上发帖，坚称民众必须这样做，否则后果自负。一个名叫Radford的警长看起来还年轻，我都想问他母亲是否知道他出来了，但他却在发布他期望人们做的事情，而另一位警长Wilkinson则吹嘘罚款那些在麦当劳停车场聚会的小伙子，他们去那里买封锁外带餐。Wilkinson还说，他甚至取消了他们的订单。这些人真是一对白痴，然而他们却越来越成为“靴子约翰逊”的黄衫军——曾经被称为英国警察——中的常态。这在全世界都是一个主题，在美国、荷兰以及澳大利亚法西斯州维多利亚州的封锁抗议中，警察的野蛮行为司空见惯，该州由其暴虐且同样愚蠢的州长丹尼尔·安德鲁斯领导。令人惊叹的是，暴虐和愚蠢往往结伴而行，同样的组合在美国也随处可见：傲慢、自恋的“觉醒”州长和市长，如加利福尼亚州的加文·纽森、纽约州的安德鲁·库莫、密歇根州的格雷琴·惠特默、芝加哥的洛丽·莱特福特和洛杉矶的埃里·加塞蒂，在穿制服的执行者顺从的残暴全力支持下，表演着他们的纳粹和斯大林模仿秀，当时他们正在逮捕违抗……的小企业主。




法西斯式封锁命令，并将他们戴着脚镣和手铐送进监狱。这发生在密歇根州格雷琴·惠特默的法西斯州，小酒馆老板马琳娜·帕夫洛斯-哈克尼在警察到场执行一名州法官下达的命令时遭遇了此事，理由是“使社区面临风险”，而此时得克萨斯州等其他州正在取消限制，移民正在涌过南部边境，根本不受任何“新冠”问题的干扰。我确信有许多警官对自己被命令做的事情感到震惊，但远远不够。如果他们真正感到震惊，他们就不会去做。随着时间的推移，每一个机会都被利用来让军队介入，使他们在街头的存在变得越来越熟悉和“正常”，以实现更长期的目标——警察与军队的融合。

饥饿游戏执法网络的另一个关键要素是鼓励公众举报邻居和其他人“违反封锁规则”。那个因孩子生日派对面临11,000英镑罚款的群体，可能会被一个脑子只有豌豆大小的邻居举报。这种技术最臭名昭著地被共产主义东德的斯塔西秘密警察使用，他们在人口中安插了公众线人。英国的一位警察局长说，他的部队不需要进行“新冠”巡逻，因为他们接到了公众举报他人去海滩的大量电话。多塞特郡警察局长詹姆斯·沃恩说，人们对举报同胞如此热衷，以至于他们现在作为警察的辅助部门运作：“我们每周仍然收到大约400份来自公众的举报，所以我们会回应举报……我们不需要进行热点巡逻，因为人们非常快就拿起电话告诉我们。”沃恩没有说，这是所有暴政（无论其面目如何）的支柱，也是大幅扩大执法范围的手段，同时在民众中传播不信任，让他们对可能被举报的任何事情望而却步。那些自恋的怀特岛警官拉德福德和威尔金森从不忘在他们的Facebook帖子中添加一个链接，公众可以通过该链接举报他们的同胞奴隶。他们俩都不够自省，意识到自己正在模仿斯塔西，而他们可能根本没听说过斯塔西。我稍后将揭露的政府心理学家制定了一项政策，以同样的方式使社区互相对立。

## 巧合？没错，我能编雾

从所谓大流行开始之初，我就知道这是一个邪教行动。它为迅速推进邪教议程和利用被操纵的恐惧，要求地球上的每个男人、女人和孩子都接种“疫苗”提供了无限潜力，这是一种从未在人类身上使用过的过程，会将自我复制的合成材料注入人体细胞。请记住将人体从生物状态转变为合成生物状态的计划。当我专注于基因议程时，我会处理“疫苗”（那实际上不是疫苗）的问题。这里只需说，以这个“新病毒”为理由的大规模全球“疫苗接种”在追踪这些人及其方法30年后敲响了警钟。“新冠”骗局正式始于中国，这也是一个巨大的红旗，原因我将解释。议程潜力如此巨大，以至于我可以否定任何“病毒”自然出现的想法。具有重大议程影响的重大事件从来不会在没有邪教参与使其发生的情况下发生。2020年初，当媒体开始引发全球恐惧和歇斯底里的运动时，我的问题是双重的：这个所谓的传染性病毒是故意由邪教释放的，还是根本不存在？然后我做了我在这些情况下总是做的事。我坐下来，观察并等待，看证据和信息会把我带向哪里。到3月和4月初，同步性强烈地——并且此后越来越强烈——指向我：没有“病毒”。我对此公开发言，甚至遭到大量替代媒体的嘲笑，这些媒体宣称中国政府与美国深层国家的元素合谋，从武汉的一家顶级生物实验室释放了“病毒”，据说“病毒”最初就在那里出现。我看到了这种可能性，但出于几个原因我不相信。“病毒”导致的死亡与“致命生物武器”导致的死亡完全不符，而且如果你出售传染性病毒的幻觉而不是拥有一个真实的病毒，效果要好得多，除非你能通过注射控制谁感染、谁不感染。否则你就会失去对事件的控制。一个编造的“病毒”给你一张白纸，你可以让它做任何你喜欢的事，并添加你选择的任何症状或突变“变体”，而真实的传染性病毒会将你限制在它实际做的事情上。一个幻影疾病允许你在“新冠”美元上进行无数荒谬的“研究”，通过发明越来越多的“高风险”群体来扩大感知影响，包括一项研究称走路慢的人死于“病毒”的可能性可能几乎高出四倍。人们因为更少的事情就被送进精神病院。

真正的“致命生物武器”可以清除层级中不是邪教成员但对其运作至关重要的人。显然他们不想要那样。释放真正的疾病意味着你立即失去对它的控制。释放一个虚幻的疾病意味着你不会。再次强调，人们在处理他们想听到的事情时必须格外小心。从中国实验室与美国深层国家合谋释放的生物武器可能符合阴谋叙事，但这是真的吗？用“病毒”的借口来证明真正的生物武器——“疫苗”的合理性，难道不是更有效吗？这样你的病原体就不需要传播，而是直接通过注射器到达。我在替代媒体上看到法国病毒学家吕克·蒙塔尼被引述说，他发现所谓的“新”严重急性呼吸综合征冠状病毒，即SARS-CoV-2，是人工制造的，并包含人类免疫缺陷“病毒”（HIV）和引起疟疾的寄生虫的元素。SARS-CoV-2被指控引发一种名为Covid-19的所谓疾病。我多年前在研究声称HIV“逆转录病毒”导致艾滋病时记得蒙塔尼的名字——这些说法被伯克利病毒学家彼得·杜斯伯格击破，他证明没有人曾证明HIV导致获得性免疫缺陷综合征或艾滋病。那些在没有任何证据的情况下被公众和医学界接受为事实的说法，是一个反复出现的故事，深刻地适用于“新冠”。尽管如此，尽管缺乏证据，蒙塔尼在巴黎巴斯德研究所的团队与美国研究人员罗伯特·加洛长期争论，究竟是谁发现并分离了HIV“病毒”，并且没有证据发现它会导致艾滋病。你将在后面看到，也没有证据表明任何“病毒”会导致任何疾病，或者甚至存在所谓的“病毒”，以其据说存在的方式。关于“分离”了HIV“病毒”的说法，将在我们讲述SARS-CoV-2的震惊故事——这是一个故事——时放在真实的背景下呈现，蒙塔尼声称他识别了完整的SARS-CoV-2基因组也将如此。

## 骗局正在酝酿中

我们可以从2010年追溯“新冠”故事，以及洛克菲勒基金会出版的一份名为《技术与国际发展未来情景》的文件。洛克菲勒家族的内圈自约翰·D·洛克菲勒（1839-1937）凭借标准石油公司发家以来，一直在为邪教效力。鲜为人知的是，同一位洛克菲勒——他那个时代的比尔·盖茨——负责建立了现在被称为“大药厂”的机构，即全球制药公司网络，它们通过推销手术刀和药物“医学”获取暴利，并痴迷于将越来越多的疫苗注入尽可能多的人类手臂和臀部。约翰·D·洛克菲勒是在美国及其他地方创建“教育”体系的推动力，该体系专门用于对此后几代人的认知进行编程。洛克菲勒家族在纽约为联合国大楼捐赠了极其宝贵的土地，并在1948年建立世界卫生组织方面居于核心地位，该组织作为联合国的一个机构，从一开始就被创建为世界政府的特洛伊木马和掩护。现在轮到比尔·盖茨登场了。他的家族与洛克菲勒家族长期关系极为密切，我见过一份家谱，声称如果追溯得足够远，两个家族会融入同一血统。盖茨说，比尔和梅琳达·盖茨基金会受到洛克菲勒基金会的启发，为什么不呢



当两者都在为同一个邪教效力时？主要的免税基金会压倒性地是犯罪企业，其中邪教资金以“慈善”之名资助邪教议程，同时在此过程中逃税。邪教特工可以通过作为内核中精神病者的前男人和前女人而变得极其富有，他们自己也必须是精神病者，才能明知故犯地服务于如此邪恶。交易的一部分是，代表邪教所获财富的很大一部分必须用于推进邪教的野心，因此你有洛克菲勒基金会、比尔和梅琳达·盖茨基金会（以及更多）以及像乔治·索罗斯这样的人，他通过其全球开放社会基金会花费数十亿追求全球邪教控制。盖茨是邪教的全球公众面孔，他干预世界事务，包括大科技影响；在“新冠”和“疫苗”骗局中扮演核心角色；推动气候变化封锁；操纵教育；天空的地球工程；以及他作为美国最大农地所有者的食品控制议程，他的转基因推广和其他手段。正如一位作家所说：“盖茨垄断或对科技行业、全球健康和疫苗、农业和食品政策（包括生物剽窃和假食）、天气改造和其他气候技术、监控、教育和媒体施加不成比例的影响。”通过微软和其他不允许失败的企业（包括疫苗）获得的几乎无限财富已被投入到一长串旨在奴役整个人类种族的邪教项目中。盖茨和洛克菲勒家族一直作为一个整体合作，由洛克菲勒建立的世界卫生组织主导全球“新冠”政策，由盖茨通过其代言人谭德塞控制。当特朗普宣布美国政府将停止捐款时，盖茨成为世卫组织最大的资助方，但拜登立即表示他将在2021年1月上任后恢复资金。盖茨基金会（即邪教）通过无限资金拥有全球卫生系统以及全球范围内“新冠”骗局中的主要参与者。

好了，有了这个背景，我们回到那份2010年洛克菲勒基金会文件，标题为“技术与国际发展未来情景”，以及其“虚构”的一种毒性强、致命的流感株流行病，该流感感染了全球20%的人口，并在七个月内造成八百万人死亡。洛克菲勒的情景是，流行病摧毁了经济，关闭了商店、办公室和其他企业，并导致政府实施严厉的规则和限制，包括强制佩戴口罩和进入火车站和超市等公共场所进行体温检查。该文件预测，即使在洛克菲勒设想的流行病高峰过后，威权统治仍将继续应对进一步的大流行、跨国恐怖主义、环境危机和日益严重的贫困。现在你可能会认为洛克菲勒家族是我们现代的先知，或者更有可能的是，他们早就知道几年后计划了什么。你看，必须实施法西斯主义，以“保护公民免受风险和暴露”。洛克菲勒情景文件说：

> 在流行病期间，世界各国领导人彰显其权威，实施了严密的规则和限制，从强制佩戴口罩到进入火车站和超市等公共场所的体温检查。即使在流行病消退后，这种对公民及其活动更加威权的控制和监督依然存在，甚至加剧。为了保护自己免受日益全球化的问题（从大流行和跨国恐怖主义到环境危机和日益严重的贫困）的蔓延，世界各国领导人更牢牢地掌握了权力。
>
> 起初，一个更受控制的世界的概念获得了广泛接受和认可。公民自愿放弃部分主权——以及隐私——以换取更大的安全和稳定，交给更加家长式的国家。公民更加宽容，甚至渴望自上而下的指导和监督，国家领导人有更大的空间以他们认为合适的方式施加秩序。
>
> 在发达国家，这种加强的监督采取了多种形式：例如，所有公民的生物识别身份证，以及对被认为对国家利益至关重要的关键行业实施更严格的监管。在许多发达国家，强制配合一系列新法规和协议缓慢但稳定地恢复了秩序，更重要的是，恢复了经济增长。

2010年，我们有了预言般的洛克菲勒家族，三年后，他们的论文出现在北京中国的全球健康峰会上，当时政府代表、私营部门、国际组织和团体聚集在一起讨论未来100年的“全球健康”。这份由洛克菲勒基金会资助的论文名为“梦想未来100年的健康”，更多预言随之而来，因为它描述了一个反乌托邦的未来：“数据的丰富，通过数字方式追踪和连接人们可能意味着‘隐私的死亡’，并可能用短暂的虚拟连接取代物理互动，产生孤立，并引发关于价值观如何在虚拟网络中形成的问题。”在“新冠”骗局准备序列中，接下来是2018年针对另一种名为“克莱德X”的“虚构”流行病的“桌面”模拟，据说该疾病将造成9亿人死亡。该演习由盖茨资助的美国约翰斯·霍普金斯大学健康安全中心组织，而这正是同一所大学，它一直在汇编令人作呕且系统性错误的“新冠”病例和死亡全球数据。类似的约翰斯·霍普金斯健康危机情景包括2001年的“黑暗冬季”演习和2005年的“大西洋风暴”。

## 诺斯特拉达穆斯201

就纯粹的预测天才而言，预言观察者们无需再找别处，只需看看比尔·盖茨资助的“201事件”，它仅在“冠状病毒大流行病”据称在中国爆发前六周举行，而“201事件”基于全球“冠状病毒大流行病”的情景。这位伟人的妻子梅琳达·盖茨告诉BBC，他“准备了多年”应对冠状病毒大流行病，这告诉了我们早已知道的事情。诺斯特拉达盖茨在2015年的TED演讲中预言，一场将造成大量人员死亡并摧毁世界经济的大流行病即将来临。我的天，这个人是一台机器——甚至可能是字面意义上的。现在，就在真实事件发生前几周，他正在资助这样一个模拟情景，并涉及他在约翰斯·霍普金斯、世界经济论坛（Klaus Schwab的邪教前台）、联合国、强生、主要银行以及中国和美国疾病控制中心的朋友和合作伙伴。多么巧合——约翰斯·霍普金斯后来汇编了欺诈性的“新冠”数据，世界经济论坛和施瓦布将推动“重启”以回应“新冠”，疾病控制中心将处于美国“新冠”政策的最前沿，强生将生产“新冠疫苗”，一切将在几周后正式在中国开始。毛骨悚然，是吧？他们甚至在创建“病毒”大流行病的模拟时很准确，因为“真实事件”也将是一次模拟。“201事件”不是为可能发生的事情进行的演习；它是对掌控者知道即将发生、而且很快就会发生的事情的排练。这次模拟的数小时被发布在互联网上，各种主题和反应反映了不久后将被强加以转变人类社会的内容。新闻故事被插入，它们所说的内容几周后将变得司空见惯，预言更加完美。大部分讨论集中在需要处理错误信息和“反疫苗运动”上，这正是当“病毒”到达——据说到达——西方时发生的事情。

邪教拥有的社交媒体禁止批评和揭露官方“病毒”叙事，当我在2020年4月初说没有“病毒”时，我被一个又一个平台封禁，包括YouTube、Facebook，后来还有Twitter。英国的主流广播媒体实际上被托尼·布莱尔创建的政府广播审查机构Ofcom禁止采访我，该机构由职业政府官僚梅兰妮·道斯领导，她是在“病毒”骗局即将在2020年1月上演时被任命的。与此同时，Ickonic媒体平台正在使用Vimeo，另一个极端犹太复国主义拥有的运营，而我们自己的播放器正在创建中，他们瞬间删除了数百个视频、纪录片、系列和节目，以证实他们难以置信的报复心。我们当然有副本，当我们的播放器准备好时，它们不得不一个一个地恢复。这些人没有品味。萨巴特派Facebook承诺为盖茨提供免费广告——



受控的世界卫生组织叙事，同时删除“虚假声明和阴谋论”，以阻止关于所谓冠状病毒的“错误信息”。所有这些反应在不久之前的“201事件”情景中就已出现。极端审查对邪教至关重要，因为官方说法如此荒谬且缺乏证据支持，以至于永远无法在公开辩论和信息与观点的自由流动中幸存。如果你无法赢得辩论，那就不要辩论，这是邪教一贯的历史做法。Facebook的小男孩前台人——前男孩——马克·扎克伯格将“可信和准确的信息”等同于官方来源，将揭露他们的谎言等同于“错误信息”。

## 封杀那些能看清真相的人

“201事件”的审查动态如今已成为常态，有一支由支持叙事的“事实核查”组织大军，它们存在的唯一理由就是告诉公众官方叙事是真实的，而揭露它们的人在撒谎。这些“事实核查”机构中最令人震惊的一个名为NewsGuard，由极端犹太裔美国人戈登·克罗维茨和史蒂文·布里尔创立。克罗维茨曾是《华尔街日报》的出版人，道琼斯公司的前执行副总裁，外交关系协会（CFR）成员，以及美国罗德学者协会的董事会成员。CFR和罗德奖学金，以罗斯柴尔德代理人塞西尔·罗兹命名，他为他的主人和邪教掠夺了南非的黄金和钻石，这些在我的书中广泛提及。NewsGuard似乎出于某种原因不喜欢我——我真的想不通为什么——他们竭尽全力让我被审查和诋毁，正如一位老英国政客所说，这就像被一只死羊撕咬。然而，他们和审查网络中的所有人一样，关系非常广泛，资金来自比尔·盖茨资助或与其有关联的组织。正如你所料，凡是与盖茨有关的事情，NewsGuard有一个名为HealthGuard的分支机构，它“打击在线医疗骗局”。真是太好心了。不知何故，NewsGuard欧洲总经理安娜-索菲·哈林，一位外表异常年轻、没有广播经验且在新闻业几乎没有实际工作的女性，不知何故获得了英国政府广播审查机构Ofcom“内容委员会”的席位。一个试图诋毁官方叙事异见者的组织高管，竟在为政府广播“监管机构”做内容决策？？另一个令人震惊的“事实核查”机构是Full Fact，由乔治·索罗斯和全球审查者谷歌和脸书资助。

令人惊讶的是，有多少“事实核查”、“反仇恨”领域的活动人士出现在政府相关职位上——比如英国工党活动人士伊姆兰·艾哈迈德，他领导的反数字仇恨中心由摩根·麦克斯威尼等人创立，而麦克斯威尼现在是工党那位无能且无用的“领袖”基尔·斯塔默的幕僚长。数字仇恨——这才是它的真面目——使用Center的美式拼写，暴露了它与一个跨大西洋网络中类似组织的联系，该网络在2020年从攻击人们“仇恨”转变为攻击人们质疑“新冠”骗局和“新冠疫苗”危险。这只是巧合，你明白。这是伊姆兰·艾哈迈德的一次歇斯底里的言论：“我会超越将反疫苗者称为阴谋论者，说他们是一个构成国家安全风险的极端组织。”没有人能指责这个白痴有理解力，他还把那些孩子因疫苗而终身受损或丧生的父母也包括在内。他真是个好人。艾哈迈德在觉醒媒体中四处活动，从没有骨气的“记者”那里得到软球问题，这些记者从不问他有什么权利为自己要求言论自由的同时，却发起运动摧毁他人的言论自由。Ofcom中似乎也有过多与崇拜叙事的BBC有关联的人。这个不可思议的全球叙事支持网络在“新冠”骗局上演时至关重要，因为那些必须用最基本的智慧所投射的聚光灯下捍卫的巨大谎言需要被辩护。

## 铺垫场景

邪教玩的是长线游戏，一步步推进，确保在重大牌面出牌前一切就绪，而没有什么比“新冠”骗局更大的牌面了。这些精神病患者无法应对结果不确定的事件，并尽可能——最好是——不留任何机会。那些愿意听从指示的政客、政府和医疗官员，无论是在国家舞台上还是像美国州长和市长这样的其他职位，都被邪教网络提前扶植到虚假的权力地位。几十年来，官僚、执法部门与公众之间的关系已从服务转变为控制和独裁。政府内部建立的行为操纵网络正等待着实施即将到来的“新冠”规则和法规，这些规则和法规专门设计用以在保护健康的幌子下，征服并重塑人们的心理。这些包括英国的行为洞察团队（部分由英国政府内阁办公室拥有）；流行病行为科学洞察小组（SPI-B）；以及一整套试图引导社交媒体对话并控制叙事的情报和军事网络。其中包括英国军队的网络战（针对人民）第77旅，它也通过内阁办公室协调，因为平民和军事领导层继续在他们所谓的“融合学说”中合并。第77旅是臭名昭著的以色列（萨巴蒂安）军事网络战和互联网操纵行动8200部队的英国对等单位，我在《触发点》一书中对此有详细揭露。还仔细就位的是政府的医疗和科学顾问——许多人过去或现在在比尔·盖茨的薪酬名单上——以及一整套非选举政府的替代结构，随时准备在当“新冠”牌被拍在桌上后，当选议会被实际关闭时接管控制权。我在这里描述的结构及更多内容，通过邪教网络在每个主要国家都已安装完毕。自上而下的控制层级如下：邪教——邪教拥有的盖茨——世界卫生组织和谭德塞——各国由盖茨资助或控制的首席医疗官和科学“顾问”（独裁者）——政治“领袖”——执法部门——人民。通过这个简单的全球通信和执法结构，只要民众默许法西斯主义，邪教的政策就可以强加给几乎整个人类人口。一切就绪后，是时候在2019年底/2020年初按下按钮了。

这些是邪教为了使其意志得逞必须确保的首要目标：

- 1) 锁定经济，关闭除指定“必需”企业外的所有企业（邪教拥有的公司是“必需”的），并将人口置于软禁状态，这是摧毁独立收入和就业、确保对邪教控制的国家在饥饿游戏社会中产生依赖的必要举措。封锁必须从一开始就被确立为应对“病毒”的全球蓝图，并被几乎整个世界所遵循。
- 2) 全球人口必须被吓到，相信一个实际上并不存在的致命“病毒”，以便他们毫不置疑地服从权威，相信权威一定知道如何最好地保护他们及其家人。软件推销员盖茨会突然变身为世界卫生专家，并由邪教拥有的媒体如此宣传。
- 3) 必须建立一种声称是在检测“病毒”但实际上并非如此的检测方法，以制造“病例”和随后“死亡”的假象，而这些病例和死亡的真实原因与将被潦草写在死亡证明上的“新冠-19”截然不同。
- 4) 因为不存在“病毒”，而绝大多数使用一种并非检测“病毒”的检测方法呈阳性反应的人根本没有任何症状，所以必须兜售一个谎言：没有症状（没有“病毒”）的人仍然可以将其传染给他人。这对于首次证明隔离——软禁——健康人是合理的至关重要。如果没有这一点，摧毁经济的全民封锁就无法被可信地兜售。
- 5) “救世主”必须被视为一种疫苗，而那些邪恶的制药公司正像慈悲的天使一样，不惜一切代价、尽快开发它，以拯救局面。公众绝对不能知道“疫苗”与“病毒”毫无关系，或者在“新冠”牌甚至还未从牌组中抽出之前，其内容早已准备就绪并带着完全不同的动机等待着。

我在2020年3月就说过，“疫苗”早在“新冠”骗局之前就已创建，而该骗局为其使用提供了理由；同年12月，《纽约智识者》杂志的一篇文章称，莫德纳“疫苗”已被“设计”由


2020年1月。这发生在“中国甚至还未承认该病可人传人、美国首例确诊冠状病毒病例出现前一周多”之前。文章称，到一个月后首例美国死亡病例宣布时，“疫苗已被制造并运送至美国国立卫生研究院，以开始其I期临床试验”。该“疫苗”实际上早在此之前就已“设计”，尽管即使考虑到这个时间表，你也会期望文章追问这究竟是如何如此之快完成的。但它却问为什么“疫苗”当时没有推出，而是要几个月后。主流新闻业确实已经死掉。我将在下一章详细说明为什么“病毒”从未存在过，以及如此规模的骗局是如何成为可能的，但首先是构建“新冠”大谎言的基础。

## 不检测的检测

欺诈性“检测”是整个“新冠”骗局的底线，也是让一个不存在的“病毒”看起来存在的手段。他们只能通过使用一种不检测“病毒”的检测来完成这个魔术。如果使用一种真正检测“病毒”的检测，那么鉴于不存在“病毒”，每次检测都会呈阴性。他们选择利用一种叫做RT-PCR检测的东西，由美国生物化学家Kary Mullis在20世纪80年代发明，他公开表示他的PCR检测……无法检测传染病。是的，全世界用来检测传染性“新冠”并由约翰斯·霍普金斯等机构汇编出所有虚假“病例”和“死亡”的“检测”，无法检测传染病。这一事实来自发明PCR并因此于1993年获得诺贝尔化学奖的人之口。令人遗憾的是，对于“教派”来说极其方便的是，Mullis于2019年8月去世，享年74岁，就在他的检测被欺诈性地用于向世界释放法西斯主义之前。据说他死于肺炎，这本身就是一种讽刺。几个月后，他的死亡证明上就会写上“新冠-19”。我说他去世的时间很方便，因为如果Mullis还活着，这位才华横溢、诚实正派的人，就会大声反对使用他的检测来检测“新冠”，而该检测从未设计或能够做到这一点。我知道这是真的，因为当他的检测被用来“检测”——实际上并未检测——HIV时，Mullis也提出了同样的观点。他曾严厉批评Gallo/Montagnier声称已分离出HIV“病毒”并证明其导致艾滋病的说法，Mullis表示对此没有证据。艾滋病实际上并非一种疾病，而是人们不断死于的一系列疾病。当他们在HIV“检测”呈阳性后死于那些相同的疾病时，艾滋病就会被写在他们的死亡证明上。我想我以前在哪里听说过这个。各国在“新冠”方面实施了一项政策：任何使用一种不检测“病毒”的检测呈阳性，并在28天甚至更长时间内死于任何其他原因的人，其死亡证明上都必须写上“新冠-19”。病例来自无法检测传染病的检测，而死亡则是那些在使用一种不检测“病毒”的检测呈阳性后死于任何原因的人。我稍后会有更多关于死亡证明丑闻的内容。

Mullis对如今的美国“新冠”明星Anthony Fauci极为轻蔑，他说Fauci是个说谎者，对任何事情一无所知——“我会当面对他说——什么都不懂。”他谈到Fauci时说：“那人以为自己可以取血样，放入电子显微镜，如果里面有病毒你就会知道——他不了解电子显微镜，也不了解医学，不应该担任他现在的职位。”可怕的是，这个职位使他代表“教派”成为了“新冠”法西斯主义政策的决定者，他自1984年以来担任美国国家过敏症和传染病研究所（NIAID）所长，而他一贯错误的记录可笑至极；但只要是“正确的错误”，犯错就是“教派”喜欢他的原因。他会说“教派”让他说的任何话。Fauci在Biden就任总统后立即被任命为总统首席医学顾问。Biden是通过“教派”操纵被安置进白宫的，他的首批决定之一就是提升Fauci，让他拥有更大的控制权。这是巧合吗？是的，而我自称是一名名叫Lola的弗拉明戈舞者。像Fauci这样无能的罪犯，怎么能自20世纪80年代以来一直留在美国健康领域的关键位置？当你为“教派”效力时，它会照顾你，直到你变得多余为止。Kary Mullis预言般地谈到Fauci及其同类：“那些人有自己的议程，这不是我们希望他们拥有的议程……他们制定自己的规则，想改就改，而Tony Fauci也不介意在电视上，面对支付他薪水的人们，直接对着镜头撒谎。”自“新冠”骗局开始以来，Fauci几乎每天都在这样做。撒谎在Fauci的DNA里。为了让关于PCR检测的情况一清二楚，以下是其发明者Kary Mullis的直接引文：

> 它[PCR检测]不会告诉你你生病了，也不会告诉你最终得到的东西真的会伤害你……

问问你自己，为什么世界各国政府和医疗系统一直在使用这个检测来决定谁被SARS-CoV-2“病毒”及其所谓引起的所谓疾病“新冠-19”所“感染”。这个问题的答案会告诉你到底发生了什么。顺便说一句，这里有一个小小的震撼弹——这个“新”型SARS-CoV-2“病毒”从一开始就是使用……不检测“病毒”的PCR检测被“鉴定”为这样的。如果你是新来的并且觉得这很震惊，那就继续看吧。我才刚刚开始。更糟糕的是，其他“检测”，比如“侧向流动装置”（LFD），被认为如此无用，以至于必须由PCR检测来确认！英国“卫生”大臣Matt Hancock的顾问Ben Dyson撰写的泄露电子邮件称它们“危险地不可靠”。Dyson是卫生部战略执行董事，他写道：“截至今天，在（比如说）伦敦获得阳性LFD结果的人，最多只有25%的可能是真阳性，但如果是自我报告的检测，可能低至10%（基于对特异性的乐观假设）或低至2%（基于更悲观的假设）。”这些就是鼓励学童和公众每周或更频繁进行、且一旦阳性就必须隔离的“检测”。每个假阳性无论多么荒谬地不准确，都会作为“病例”进入统计数据，而“病例”推动封锁、戴口罩和接种“疫苗”的压力。政府回应电子邮件泄露事件称这些“检测”是准确的，这再次证实了他们是多么令人震惊的撒谎者。正如我们将看到的，真正的假阳性率是100%。在“骗得不可思议”的谎言中，英国政府同意支付28亿英镑给加州的Innova Medical Group公司，以供应无关紧要的侧向流动检测。该公司的主要检测制造中心位于中国。Innova Medical Group成立于2020年3月，由Pasaca Capital Inc拥有，该公司由出生于武汉的华裔百万富翁Charles Huang担任主席。

## 它的工作原理——以及不工作的地方

RT-PCR检测，全称聚合酶链式反应，在全世界被用来制作数百万甚至数十亿份DNA/RNA遗传信息样本的副本。这个过程被称为“扩增”，意味着将微小的遗传物质样本放大以显露详细内容。我要强调，它并非在检测传染病。它只是在放大一份遗传物质样本。用Kary Mullis的话说：“PCR……只是一种用来从某种东西中制造出大量东西的过程。”为了强调这一点，全世界分发用于“检测”“新冠”的PCR检测公司在包装盒上警告称，它不能用于检测“新冠”或传染病，仅供研究用途。没关系，休息一分钟你就会好起来的。这就是产生那些被用来摧毁人类社会的“病例”和“死亡”的检测。所有那些要求这种破坏以“拯救我们”的全球和国家医学及科学“专家”都知道，该检测并非在检测“病毒”，他们声称是真实的病例和死亡是一场几乎无法想象的欺诈。他们每一个人，以及包括政治人物和像盖茨、谭德塞这样的精神病患者在内的许多人，都必须被带到纽伦堡式的审判面前，并终身监禁。遗传样本被PCR扩增得越多，该材料中的越多元素对检测就越敏感，我指的不是对“病毒”敏感，而是对遗传物质元素敏感，而这些遗传物质元素


本身就在体内，或与各种潜伏且不引起疾病的旧病残余有关。一旦PCR扩增达到一定水平，所有人都会检测呈阳性。如此多的物质已被制成对测试敏感，以至于每个人体内都会有部分物质。即使是像福奇这样的撒谎罪犯也说过，一旦PCR扩增超过35个循环，一切都将是无法信任的假阳性，原因我已述及。我说，像许多正规医生和科学家一样，100%的“阳性”都是假的，但让我们暂且听听福奇的说法。

他说，任何超过35个循环的扩增都会产生假阳性，然而美国疾病控制与预防中心（CDC）和食品药品管理局（FDA）却建议最多使用40个循环，而英国国民保健服务（NHS）在一份内部员工文件中承认，其使用了45个循环的扩增。一长串其他国家也在这样做，至少有一个“检测”实验室一直在使用50个循环。你有没有听过医生、医学“专家”或媒体询问，声称“阳性”所使用的扩增水平是多少。“测试”结果返回“阳性”，于是你就有了“病毒”，故事到此结束。现在我们可以看到，坦桑尼亚政府如何能以人名寄送山羊和木瓜的样本，两者都检测出“Covid-19”阳性。坦桑尼亚总统约翰·马古富利嘲笑“Covid”恐慌、PCR测试和口罩，并拒绝进口DNA操纵的“疫苗”。邪教恨他，一篇由比尔·盖茨基金会赞助的文章于2021年2月出现在伦敦《卫报》上，标题是“非洲是时候管管坦桑尼亚的反疫苗总统了”。嗯，他很快就被“管住”了。马古富利看起来身体健康，但随后，在2021年3月，他61岁时因“心力衰竭”去世。他由萨米娅·哈桑·苏卢胡接替，她与克劳斯·施瓦布的世界经济论坛有联系，她立即推翻了马古富利的“Covid”政策。德国一份可乐样本用PCR测试检测出“Covid”阳性，而美国女歌手兼创作歌手艾瑞卡·巴杜在一个鼻孔检测呈阳性，另一个鼻孔呈阴性。足球运动员罗纳尔多在三次检测呈阳性并被迫隔离、错过比赛（而他身体并无不适）后，称PCR测试为“胡说八道”。世界卫生组织的谭德塞和各国政府（同一回事）的口号一直是“检测、检测、再检测”。他们知道，他们能产生的测试越多，就有越多的假“病例”，这些病例会以我即将说明的方式变成“死亡”。英国政府计划了“月球行动”，每天在工作场所和学校检测数百万人，并为每个人提供免费测试，每周在家使用两次，这符合邪教从一开始就将检测融入生活的计划。一份政府针对“无症状检测沟通临时负责人”的广告称，该工作包括负责制定“沟通策略”（宣传），“以支持无症状检测的扩张，将检测‘正常化’为日常生活的一部分”。更多测试意味着更多假“病例”、“死亡”和法西斯主义。我听说过，也听过许多人说，他们预约了测试，却没能赴约，却仍通过邮件收到了他们从未进行过的测试的阳性结果。整件事很疯狂，但对邪教来说，疯狂中有方法。控制和操纵测试的扩增水平意味着当局可以随时控制表面“病例”和“死亡”的数量。如果他们想为更多法西斯封锁和生计破坏辩护，他们就保持高扩增。如果他们想营造封锁和“疫苗”正在起作用的假象，他们就降低扩增，那么“病例”和“死亡”看起来就会下降。2021年1月，邪教拥有的世界卫生组织突然警告实验室注意测试的过度扩增并降低阈值。突然之间，标题开始出现，例如：“为什么“Covid”病例骤降？”这正值疫苗推广期间，我几个月前就预测过，当“疫苗”到来时，他们会通过降低扩增水平使病例看起来下降。这些人太可预测了。

## 牛疫苗？

必须提出这样一个问题：用于在人群鼻腔深处直至脑底捅捅的检测拭子上到底有什么？一次鼻腔拭子刺穿了一名女性的大脑，导致脑脊液漏出。这些程序大多由缺乏培训或医学知识的人进行。洛丽娜·戴博士，前骨科创伤外科医生，旧金山综合医院骨科主任，称这些测试实际上是一种“疫苗”。牛长期以来一直是这样接种疫苗的。她指出，口罩必须覆盖鼻子和嘴巴，声称“病毒”存在于唾液中。那么，为什么他们不像做DNA测试那样从嘴里取唾液，而是把长拭子推向鼻子深处朝向大脑呢？筛骨将鼻腔与大脑分开，该骨内部是筛板。戴博士说，当拭子被推向该板并扭转时，该程序就是“把东西放到那里去”。她声称，这些“东西”当中包括可以进入大脑的纳米颗粒。研究人员指出，比尔·盖茨资助的约翰斯·霍普金斯大学的一个团队设计了微小的星形微型装置，可以附着在肠道黏膜上并将药物释放到体内。黏膜是覆盖鼻子和嘴巴等身体部位内表面的薄皮肤，并产生黏液来保护它们。约翰斯·霍普金斯的微型装置被称为“theragrippers”，并“灵感”来自一种寄生虫，它用尖牙钻入宿主的肠道。鼻腔拭子还涂有灭菌剂环氧乙烷。美国国家癌症研究所在其网站上发布了以下解释：

在室温下，环氧乙烷是一种易燃无色气体，带有甜味。它主要用于生产其他化学品，包括防冻剂。少量时，环氧乙烷用作杀虫剂和灭菌剂。环氧乙烷损害DNA的能力使其成为一种有效的灭菌剂，但也导致其致癌活性。

该研究所提到，淋巴瘤和白血病是与职业性接触环氧乙烷最常相关的癌症，此外还有胃癌和乳腺癌。任何人怎么会认为，对成人和儿童在家庭和学校中实施的持续检测制度会有什么好结果，而拭子上的任何东西都会在体内积累？

## 医生最懂

人们必须意识到，“英雄”医生只“知道”大制药主导的医疗当局告诉他们要“知道”的内容，如果他们拒绝“知道”被告知要“知道”的东西，他们就会被踢出局。他们大多不是医生或治疗者，而是官方叙事的重复者——否则后果自负。我在英国电视上看到过所谓的专业医生发表令人震惊的言论，我们本应认真对待。有一位自称“Dr”的阿米尔·汗，他实际上在告诉病人如何应对疾病，他说男性可以服用避孕药来“帮助减缓Covid-19的影响”。2021年3月，一位美国医生的另一项荒谬的“Covid研究”建议向男性注射女性性激素孕酮作为“Covid”治疗方法。英国医生尼哈特·阿里夫告诉BBC，口罩现在将成为持续正常的一部分。是的，疫苗能保护你，她说（证据）？……但处理社区中病毒的方法始终会归结为洗手、戴口罩和保持身体距离。在“疫苗”流行之前，我们并不是这么被告知的。阿里夫说，她无法想象再也不戴口罩乘坐地铁或电梯。我正庆幸她不是我的医生，当时她说——在2021年3月——如果“我们表现良好，做所有正确的事情”，她认为我们可以“在圣诞节和新年期间让最亲近的人待在家里……”。她那种居高临下的语气，就像往常的老师对六岁小孩说话，她重复了每个政府的谈话要点，并且可能全都相信。如果我们从“Covid”经历中学到了什么，那肯定是人类对医生的看法需要根本性重新思考。NHS“医生”萨拉·凯亚特告诉她的电视观众，“Covid疫苗”将“100%预防住院和死亡”。甚至大制药公司都没有声称这一点。我们必须停止不加质疑地接受“专家”的说法，当其中有这么多的人…



一无所知，并且只重复他们职业生涯所依赖的党派路线。这并不是说没有杰出的医生——有，自这一切开始以来我已经与其中许多人交谈过——但你不会在主流媒体上看到他们，也不会听到政府里那些精神病患者和唯唯诺诺的人引用他们。

## 记住这个名字——克里斯蒂安·德罗斯特

德国病毒学家克里斯蒂安·德罗斯特，柏林夏里特病毒研究所所长，在疫情骗局开始后成为全国明星。他在电视上受到盛赞，并就“Covid”政策向德国政府提供建议。对更广阔的世界来说，最重要的是，德罗斯特领导的一个小组为PCR测试制定了“Covid”检测方案。考虑到PCR无法检测传染病，这是一项何等了不起的成就；更不用说，当你想到德罗斯特说他的SARS-CoV-2检测方法是在“没有病毒材料可用”的情况下开发出来的时候。他为一种他既没有也从未见过的“病毒”开发了一种检测方法。当你审视他所做之事带来的全球破坏时，请让这一点深入人心。德罗斯特“检测”所引发的整场灾难，都基于中国科学家在互联网上公布的所谓基因序列。我们将在下一章看到，这个所谓的“基因序列”从未由中国或任何人产出，而且当*不存在*SARS-CoV-2时，也无法产出。然而，德罗斯特似乎并不在意这种小细节。他与同属夏里特医院的维克多·科曼共同撰写了题为《通过实时PCR检测2019年新型冠状病毒（2019-nCoV）》的论文，发表在一本名为*Eurosurveillance*的杂志上。这篇论文被称为科曼-德罗斯特论文。2020年11月，在人类社会因科曼-德罗斯特检测的荒谬之举而遭受重创之际，来自欧洲、美国和日本的22名国际科学家和独立研究人员公开挑战了该方案。其中包括资深分子遗传学家、生物化学家、免疫学家和微生物学家。他们撰写了一份题为《RT-PCR检测SARS-CoV-2的外部同行评审揭示分子和方法学层面的10大缺陷：对假阳性结果的后果》的文件。

科曼-德罗斯特检测的缺陷包括以下几点：

- 检测因设计错误而不具特异性
- 结果变化极大
- 检测无法区分完整的“病毒”和病毒片段
- 它没有阳性或阴性对照
- 检测缺乏标准操作规程
- 缺乏适当的同行评审支持

科学家们表示，PCR“Covid”检测方案并非建立在科学基础上，他们要求Eurosurveillance撤回科曼-德罗斯特论文。他们说，所有当前和以前的Covid死亡病例、病例和“感染率”都应接受大规模的追溯性调查。应审查并放宽封锁和旅行限制，通过PCR被诊断出患有“Covid-19”的人不应被强制隔离。凯文·科尔博特博士，一位在许多英国大学拥有长期学术生涯并产出大量同行评审出版物的健康研究员和护士教育者，对PCR检测丑闻提出了同样的观点。他对科学家们的结论表示：“这份论文彻底摧毁了开发该检测的每一个科学依据。这对Covid检测来说就像广岛/长崎一样。”他说，当德罗斯特开发检测时，中国并没有给他们提供一个分离的“病毒”。相反，他们是从基因库中的一个序列开发了检测。换句话说……他们是编造的！科学家们的这一观点得到了葡萄牙上诉法院的支持，该法院于2020年11月裁定，PCR检测不可靠，仅基于PCR检测就隔离人们是非法的。关于中国未提供分离病毒这一点必定是真的，因为直到今天“病毒”从未被分离过，其后果将变得清晰。德罗斯特和他的同伙在2020年1月正好按部就班地制作出了这个无用的“方案”，当时据说“病毒”正在向西传播，并且它不知怎么地在24小时内成功通过了同行评审。换句话说，对于一个将用于决定全球谁患有“Covid”、谁没有的检测，根本没有进行同行评审。由邪教创建、比尔·盖茨控制的世界卫生组织立即建议其近200个成员国全部使用德罗斯特PCR方案来检测“病例”和“死亡”。骗局已经开始，并持续至今。

那么，这个克里斯蒂安·德罗斯特是谁？他制造了为死亡、毁灭和经济灾难辩护的手段？他的教育背景，包括他的博士论文，似乎有些神秘莫测，他的履历也糟糕透顶，与“Covid”骗局中的另一个关键人物——由盖茨资助的伦敦帝国学院教授尼尔·弗格森——如出一辙，关于他我们稍后将详述。德罗斯特在2003年预测，所谓的原始SARS“病毒”（SARS-1）是一场可能对经济造成严重影响的流行病，有效疫苗的研发至少需要两年时间。你不会感到震惊的是，德罗斯特应对每个所谓“暴发”的答案就是疫苗。随后的结果是全球仅774例官方死亡病例，德国没有一例死亡，当时德国只有九例病例。即使你相信曾经存在过SARS“病毒”，而证据却是零，这一点也是如此，我将在下一章详细阐述这一点。

德罗斯特声称是“SARS-1”的共同发现者，并于2003年为其开发了一种检测方法。他在2009年对“猪流感”发出尖叫式警告，称这是一种广泛感染，其严重程度远超疫苗可能带来的任何危险，人们应该接种疫苗。如果德罗斯特干脆录制“病毒致命，你需要接种疫苗”这句话，每当最新编造的威胁出现时就可以分发副本，那对他的声带会有帮助。德罗斯特的猪流感疫情从未发生过，但大制药公司并不介意，各国政府花费数亿购买几乎没人使用的疫苗，而许多使用过的人都后悔了。一项2010年的研究揭示，死于猪流感（即H1N1）的风险并不高于每年的季节性流感，而至少大部分“它”实际上就是季节性流感，就像“Covid-19”的情况一样。

媒体对德罗斯特的调查问：以他如此不准确的记录，他怎么可能成为这些问题上的*那个*政府顾问呢？这个问题对德罗斯特、弗格森和福奇的答案是一样的——他们不断向当局提供他们想要听到的“结论”和“建议”。德罗斯特确实在2020年1月用他那PCR方案的垃圾内容为他们提供了货物，并为德国内科专家克劳斯·克内莱因博士（《病毒狂热》的合著者）所称的“检测大流行”奠定了基础。*Eurosurveillance*挑战中的22名科学家指出了德罗斯特“方案”小组内部的利益冲突，并且有充分的理由。奥尔费特·兰特，德罗斯特“研究”的常任合著者，拥有位于柏林的生物技术公司TIB Molbiol Syntheselabor GmbH，该公司制造并销售德罗斯特和他的伙伴们提出的检测。他们曾对SARS、肠毒素性大肠杆菌（ETEC）、MERS、寨卡“病毒”、黄热病，以及现在的“Covid”这样做过。兰特对*柏林报*报纸说：

> 检测、设计和开发来自夏里特[德罗斯特和科曼]。我们只是立即以试剂盒的形式实施了它。如果我们没有病毒，而该病毒最初只存在于武汉，我们可以制作合成基因来模拟病毒基因组。我们就是非常快速地做到了这一点。

这进一步证实，德罗斯特检测是在没有接触“病毒”的情况下设计的，仅基于合成模拟，而这正是SARS-CoV-2的真实面目——一种计算机生成的合成虚构。他们在这里搞了一个相当大的产业。德罗斯特团队决定某种检测应该是什么样子，而兰特的生物技术公司则将其推销给全世界的政府和医疗系统。自“Covid”骗局开始以来，他的公司一定赚了盆满钵满。莱纳·福尔米希博士，一位在德国和加利福尼亚的知名消费者保护诉讼律师，正在针对德罗斯特和世界卫生组织的谭德塞，以危害人类罪为由，在美国准备集体诉讼，并在德国采取其他法律行动。





## 为什么是中国？

用一个不存在的‘病毒’来骗取全世界，表面上看似乎不可能，但如果你掌控了那些制定政策决策的相对少数人以及绝大多数全球媒体，那就不一样了。记住，这不是关于改变‘真实’的现实，而是关于控制对现实的认知。你不需要让某件事真正发生，你只需要让人们相信它正在发生。叛逆心智理解这一点，因此更难被骗取。‘Covid-19’不是一个‘真实’的‘病毒’。它是一种心智病毒，就像计算机病毒一样，感染的不是数十亿人的身体，而是他们的心智。这一切至少在公开层面始于中国，而这一点本身就具有核心意义。邪教背后支持着由其代理人毛泽东（或称毛主席）领导的革命，该革命于1949年10月1日建立了中华人民共和国。它本应被称为“邪教的中国”，但名称必须反映那个反复出现的幻觉，即残暴的独裁统治是由人民并为人民进行的（参见所有由暴君控制的‘民主共和国’）。同样，我们也有‘拜登’的美国民主共和国，它正式由一个傀儡暴君（至少暂时）代表邪教暴君进行统治。毛泽东那无情的共产主义/法西斯独裁统治的建立，是邪教在第二次世界大战结束时的一阵狂热活动的一部分，就像第一次世界大战一样，它是通过其在德国、英国、法国、美国及其他地方的代理人煽动的。以色列成立于1948年；苏联于1955年通过华沙条约共产主义联盟扩大了其‘铁幕’控制、影响力和军事力量；联合国成立于1945年，作为邪教通向世界政府的前身；并且一长串世界机构将被建立，包括世界卫生组织（1948年）、世界贸易组织（1948年，在1995年前使用另一个名称）、国际货币基金组织（1945年）和世界银行（1944年）。人类社会在第二次世界大战这一全球“问题-反应-解决方案”中被重新描绘并高度集中化。所有这些变化都具有重要意义。以色列将成为萨巴蒂安人的总部，而中国的革命将为2019/2020年的事件准备基础和控制系统。

叛逆心智知道，除了供公众消费之外，没有边界。邪教是一个无缝的、无国界的全球实体，要理解这场游戏，我们需要放下边界、国家、国家、共产主义、法西斯主义和民主等标签。这些标签让民众相信，各国在其边界内由无论什么色调的政府统治，而这些政府仅仅是全球权力的代理机构。美国的民主幻觉和中国的共产主义/法西斯主义是同一议程的子公司——载体。我们可能会听到美国和中国之间的冲突和竞争，在较低层面上这确实是真的；但在邪教层面上，它们是同一家公司的分支，就像我之前举的麦当劳的例子一样。多年来，我在书中追踪过，两党美国政府都支持中国共产党通过允许出售土地（甚至军事设施）以及收购美国企业和大学影响力来渗透美国社会。这一切都以臭名昭著的窃取知识产权和技术诀窍为基础。邪教拥有的硅谷公司放弃其欺诈性的‘道德’来与没有人权的中国做生意；邪教控制的迪士尼已成为中国的公关部门；而中国实际上拥有‘美国’体育项目，如篮球，其大部分收入依赖于中国观众。因此，任何针对中国可怕人权记录发声的运动员、教练或官员，都会立即被崇拜中国的全国篮球协会谴责或解雇。中国控制的拜登的首批行为之一是发布行政命令，要求联邦机构停止按‘病毒起源地’来提及‘病毒’。长期国会议员杰里·纳德勒警告说，批评中国（美国最大的竞争对手）会导致美国境内针对亚裔的仇恨犯罪。所以闭上你的嘴，偏执狂。中国正迅速接近以色列，成为一个不得批评的国家，这很贴切，毕竟萨巴蒂安人控制着这两个国家。这两个国家已经发展出了密切的经济、军事、技术和战略联系，包括参与中国的‘丝绸之路’运输和经济倡议，以连接中国与欧洲。以色列是中东第一个承认毛泽东暴政建立的国家，该暴政成立于1950年，几个月后。

## 武汉项目——“新冠”心理战

我再次强调，邪教玩的是长期游戏，当今世界正在发生的一切，是数百年来精心操纵的结果，遵循一份剧本，逐步控制人类社会的方方面面。我稍后将讨论背后的共同力量，如果说实话，这种力量已经跨越了数百年和数千年。怀着对2020年‘大流行病’的构想，在1949年煽动中国的毛泽东革命，这不仅是他们的运作方式——71年的间隔，按照邪教操纵准备的标准来说，其实相当短。邪教进行中国革命的原因，是为了创造一个严格受控的环境，在其中孵化一种极端的人类控制结构，最终将其释放到全世界。自从‘大流行病’从中国出现以来，我们已经看到这种情况发生，基于人工智能技术和暴政式执法的中国控制结构席卷了西方。直到邪教在西方孤注一掷、将其法西斯主义公开展示的那一刻之前，西方政府不得不对自由和民主说些客套话，以免让太多人意识到正在形成的暴政。自由被更微妙地侵蚀，权力集中，秘密政府结构被建立起来，等待2020年的到来，届时可以摒弃那层‘自由’的烟幕。西方在2020年之前无法像中国那样快速地走向暴政，中国本身就是作为一个暴政被创建的，对构建邪教全球控制蓝图的速度没有限制。当实施该结构于世界的时机到来时，正是同一个邪教拥有的中国共产主义/法西斯主义政府提供了借口——即‘新冠大流行病’。对邪教计划来说，至关重要的是，中国对‘大流行病’的反应——对全体人口实施严苛的封锁——将成为西方国家效仿的蓝图，以摧毁其人民的生计和自由。这就是为什么邪教拥有的、盖茨拥有的、世卫组织总干事谭德塞早些时候说：

> 中国政府应因其采取的遏制疫情爆发的非凡措施而受到祝贺。中国实际上正在为疫情应对树立新标准，这绝非夸大其词。

《福布斯》杂志关于中国说：‘……这些措施保护了无数数百万人免于感染该疾病。’洛克菲勒基金会2010年的‘疫情情景’文件‘预言般’地说：

> 然而，少数国家表现更好——尤其是中国。中国政府对所有公民迅速实施并强制执行强制隔离，以及立即近乎严密地封锁所有边境，挽救了数百万人的生命，远早于其他国家阻止了病毒的传播，并使疫情后的复苏更加迅速。

又是一次——令人毛骨悚然。

第一个官方说法是『蝙蝠理论』，或者更确切地说是蝙蝠转移。我们被告知，‘病毒爆发’的源头是武汉的一个『湿市场』，在那里，蝙蝠和其他动物在极其不卫生的条件下被购买和食用。然后，另一个说法通过另类媒体出现，称『病毒』是故意或意外地从武汉一家距离湿市场不远的BSL-4（生物安全四级）实验室释放的。据报道，该实验室制造并处理致命混合物和生物武器。生物安全四级是世界卫生组织安全和控制体系中的最高级别。叛逆心智知道我所谓的‘设计师操纵’。对邪教来说，理想情况是人们接受其主要叙事，在『大流行病』的开篇炮火中，这个叙事就是湿市场故事。然而，它知道，现在存在一个相当庞大的全球另类媒体，由对政府所说的一切持怀疑态度的研究人员组成，他们常常被提供一种他们能够认为可信的事件版本，同时被误导远离真相。在这种情况下，让他们



认为所涉阴谋是从武汉实验室释放的‘生物武器病毒’，以此让他们远离真正的阴谋——根本不存在‘病毒’。撰写本文时，世卫组织（WHO）对疫情源头的立场似乎是：‘我们一点头绪都没有，老兄。’这是一个保持神秘和困惑的好立场。内圈人士会知道‘病毒’从哪里来——无中生有。底线是确保公众相信存在‘病毒’，而他们认为它是自然产生的还是从实验室泄漏的，并不太重要。相信存在‘致命病毒’这一想法，就是引发全球恐慌和恐惧所需的全部条件。民众被吓得将权力交给权威，并照做。他们不得不这样做，否则就会‘全都会死’。

2020年3月，来自真正的医生和科学家以及我自身额外研究的信息开始传到我耳中，让我的直觉尖叫道：‘没错，就是这样！根本没有病毒。’‘生物武器’并非‘病毒’，而是那个已经被讨论的‘疫苗’才是生物武器。武汉发生的事情进一步增强了我的结论。据说‘病毒’正在席卷该城市，新闻画面显示人们在街上倒下（在西方，人们用同样的‘病毒’从未这样做过）。中国政府正在十天内建造‘新医院’以‘应对需求’，如此之快是因为‘病毒’的毒性极强。然而，转眼之间，‘新医院’就关闭了——即使它们开过——中国宣布自己‘无病毒’。一切恢复如常。这是更多宣传，旨在将中国的专制封锁推广到西方，作为‘战胜病毒’的方式。问题是，随后我们经历了一次又一次的封锁，却从未恢复如常。当西方和世界上大部分地区的人们陷入封锁、社交距离、口罩、老人孤立、家庭被迫分离和生计毁灭的不断恶化的螺旋中时，武汉却是狂欢时光。照片显示成千上万的人正在享受泳池派对和音乐会。直到你意识到根本不存在‘病毒’，整件事只是一个邪教策划的骗局，旨在从其主要全球据点——中国——转变人类社会，这一切才说得通。

当根本不存在‘病毒’，更不用说致命病毒了，怎么可能欺骗几乎全世界的人相信存在一种致命病毒呢？这并不像你想象的那么困难，而且这显然是真的，因为它已经发生了。

**后记：** 请参见本书末尾的后记，了解更多关于‘武汉实验室病毒泄漏’故事的信息，当局和媒体在2021年夏天大力推广这一故事，以转移人们对‘新冠病毒’纯属虚构这一真相的注意。

## 第五章

### 不存在'病毒'

> > 你可以在所有时间里愚弄一些人，在一些时间里愚弄所有人，但你无法在所有时间里愚弄所有人
> 亚伯拉罕·林肯

最强大的精神控制形式是重复。你重复同样的所谓‘事实’口号越多，就越多人会接受它们为真。它变成了‘每个人都知道，老兄’。如果你还能审查任何其他版本或你所谓‘事实’的替代方案，那你就基本上稳操胜券了。

到2020年初，邪教几乎完全控制了全球主流媒体，以散布其‘新冠’宣传，并忽视或诋毁任何其他信息和观点。邪教拥有的硅谷社交媒体平台蓄势待发，准备发动一场残酷的审查运动，以消灭除官方叙事之外的一切。为了完成这个圈子，许多来自硅谷的审查要求由主流媒体牵头，‘记者’们成为邪教的全职执行者，既是宣传者也是审查者。其中一部分是刚从大学毕业的年轻人涌入，他们担任了重要职位的‘记者’。他们没有经验，脑子里装满了在学校和大学多年灌输的程序化认知，而当今的年轻人是已知人类历史上最受感知操控的一代，这是由于技术的恶劣影响。他们进入媒体时，在感知上已做好准备，准备好重复那个为他们编程以重复其叙事的系统的叙事。BBC有一个名叫玛丽安娜·斯普林的‘专家级虚假信息记者’，她真是可悲至极，完全符合这一描述。她对世界、世界如何运作以及真正发生的事情一无所知。她的角色是诋毁任何做真正记者会做的工作的人，而像斯普林这样的体制喽啰不敢做，甚至看不到这样做的必要。他们太忙于舔权威的屁股了，权威永远不会错；就BBC的宣传节目《全景》而言，他们联系PayPal等支付系统，要求撤下一个为制作质疑疫苗纪录片的电影公司设立的捐款页面。即使是BBC肥皂剧《伊斯特恩德斯》也包含一个耻辱地偏颇的场景：一个不善言辞的白人工人阶级女性因质疑‘疫苗’而显得愚蠢，而一位说话优雅的黑人男子和亚裔女性则推广政府叙事。这符合BBC的每一项要求，而黑人和少数族裔社区抵制‘疫苗’这一事实与该场景的写法毫无关系。BBC已经变成一个令人作呕的专制宣传和审查机构，应该停止资助并解散，由自由媒体取而代之，其任务是停止审查而不是要求审查。BBC与盖茨的一次‘采访’大概是这样的：‘盖茨先生，先生，如果我可以叫您先生，您能告诉我们的听众，您为何是如此伟大的人，一位了不起的人道主义慈善家，以及为何您作为一名软件推销员，绝对应该被允许为将近80亿人决定卫生政策吗？谢谢您，先生，求求您了，先生。’宣传节目不停歇、毫不留情，当你只听到媒体传来同一个故事，周围的人也只听到同一个故事并不断重复时，难怪大规模的人们会相信彻头彻尾的谎言垃圾是真的吗？你也即将看到，当官方‘新冠’叙事如此荒谬且缺乏证据支持时，这种程度的信息控制为何是必要的。

### 欺骗结构

‘新冠’骗局所依托的金字塔结构非常简单，且必须如此才能奏效。尽可能少的人要充分知道自己在做什么——以及为什么——否则真相就会泄露。金字塔顶端是邪教的内核，它控制着比尔·盖茨，而盖茨则通过其关键资金和其傀儡总干事代言人谭德塞控制着世界卫生组织。在被任命之前，谭德塞是盖茨创立的全球基金（旨在‘抗击艾滋病、结核病和疟疾’）的主席，是盖茨资助的‘疫苗联盟’GAVI的董事会成员，也是另一家盖茨资助组织的董事会成员。盖茨拥有他，并出于特定原因选中了他——谭德塞是个骗子，而且更糟。‘博士’谭德塞（他不是医学博士，是第一位非医学博士出身的世卫组织负责人）几十年来一直是埃及专制马克思主义政府的成员，伴随着所有的人权侵犯行为。他面临腐败和挪用资金的指控，并在担任埃及卫生部长期间三次被揭露掩盖霍乱疫情。谭德塞任命大规模屠杀、种族灭绝的津巴布韦独裁者罗伯特·穆加贝为世卫组织公共卫生亲善大使，这就像任命一个精神病患者来运行和平与爱运动一样荒谬。这一举动如此荒唐，以至于他不得不在广泛谴责面前放弃穆加贝。美国经济学家大卫·斯坦曼，一位诺贝尔和平奖提名人，向海牙国际刑法法院提出投诉，指控谭德塞在担任埃及外交部长期间犯有种族灭绝罪。斯坦曼说，谭德塞是‘关键决策者’，从2013年到2015年指挥埃及安全部队的行动，并且是当这些安全部队开始对埃塞俄比亚人进行‘杀戮’和‘酷刑’时负责的三名官员之一。你可以看出谭德塞来自何处，而且想到他一直是盖茨和邪教指导全球应对‘新冠’的载体，这令人不寒而栗。想想看。一个精神病态的邪教指挥精神病患者盖茨，盖茨指挥精神病态的谭德塞，谭德塞指挥世界各国如何应对一个从未被科学证明存在的‘新冠病毒’。同时，精神病态的邪教拥有的硅谷信息



像谷歌、YouTube、Facebook和Twitter这样的巨头非常早就宣布，他们将免费为邪教/盖茨/谭德塞/世卫组织版本的叙事做广告，并审查那些挑战其侮辱智力、谎言连篇的故事的人。

全球“医疗”结构中，在邪教、盖茨和谭德塞之下的下一层，是每个世卫组织成员国（几乎涵盖所有国家）的首席医疗官和科学“顾问”。这些医疗官和科学仲裁者（实际上并非如此）随后采纳世卫组织的政策和建议应对措施，强加于本国民众，而政治“领导人”则声称自己正在“遵循科学”并依据“专家”（即上述相同的医疗官和科学“顾问”，实际上是独裁者）的建议制定政策（显然并非如此）。如此一来，除极少数例外外，全世界都遵循了由精神变态的邪教、精神变态的盖茨和精神变态的谭德塞所规定的同一封锁、人员保持社交距离、戴口罩和“疫苗”政策——我们被要求相信，这些人关心着他们试图奴役的世界人口的健康。惊人的是，就关键决策而言，事情就这么简单。随后，各国医务人员如同绵羊般遵循国家医疗等级制度顶端牧羊人（即首席医疗官和科学“顾问”）的指令，而这些人本身又如同绵羊般遵循世界卫生组织和邪教的牧羊人。国家层面的牧羊人通常与盖茨及其比尔和梅琳达·盖茨基金会有重大资金和其他联系，该基金会如同婚礼上撒花瓣般小心翼翼地分发资金，以控制从世卫组织开始的整个全球医疗体系。

## 跟随资金

克里斯·惠蒂（Christopher Whitty），英国政府“病毒”政策核心的首席医疗顾问，政府紧急情况科学咨询小组（SAGE）的高级顾问，以及世界卫生组织执行委员会成员，获得比尔和梅琳达·盖茨基金会赠予的4000万美元资助，用于在非洲开展疟疾研究。BBC将未经选举产生的惠蒂描述为“现代任何单独政策制定者中可能对我们日常生活产生最大影响的官员”，事实也正是如此。盖茨和谭德塞所说的，惠蒂在全球各地的同行中也都做了。帕特里克·瓦兰斯（Patrick Vallance），SAGE联合主席兼政府首席科学顾问，是大药厂葛兰素史克（GlaxoSmithKline）的前高管，该公司与比尔·盖茨有着根本的财务和业务联系。2020年9月，有消息披露，瓦兰斯持有葛兰素史克价值60万英镑的递延股票奖金，而该公司正在“开发”一种“新冠疫苗”。请继续往前看——这里没什么可看的——那可能有什么问题呢？伦敦帝国学院（Imperial College），是英国及其他地区“新冠”政策的主要参与者，拥有“新冠-19”响应团队，由盖茨资助，并与中国有重大联系，而如今臭名昭著的尼尔·弗格森（Neil Ferguson）教授，帝国学院那个“无用的‘计算机建模师’”也由盖茨资助。弗格森为首次封锁提供了极不准确的借口（下一章将详细说明）。美国健康指标与评估研究所（IHME），是为封锁辩护而提供另一份极其虚假的“新冠”计算机模型的来源，由盖茨提供资金，而盖茨是封锁的狂热推动者。美国版的惠蒂和瓦兰斯，同样臭名昭著的安东尼·福奇（Anthony Fauci），与“新冠疫苗”制造商莫德纳（Moderna）有联系，比尔·盖茨通过比尔和梅琳达·盖茨基金会的资助也与其有联系。福奇是国家过敏和传染病研究所（NIAID）所长，该机构是盖茨资金的主要接受者，两人关系非常密切。2020年2月被任命为白宫新冠病毒响应协调员的黛博拉·伯克斯（Deborah Birx），也是另一位与盖茨有联系的人。无论你观察世界各地背后“新冠”骗局的协调和决策的不同要素，到处都是比尔·盖茨和他的资金。这些要素包括世界卫生组织；美国疾病控制与预防中心（CDC）；安东尼·福奇的国家卫生研究院（NIH）；帝国学院和尼尔·弗格森；克里斯·惠蒂曾工作的伦敦卫生与热带医学院；像英国药品和医疗保健产品管理局（MHRA）这样的监管机构，该机构批准了“新冠疫苗”的紧急使用；威康信托基金（Wellcome Trust）；GAVI疫苗联盟；流行病防范创新联盟（CEPI）；编纂虚假“新冠”数据的约翰斯·霍普金斯大学；以及世界经济论坛。Nationalfile.com的一篇文章说：

盖茨在医学界影响力巨大，他与福奇博士有着数百万美元的关系，福奇最初支持盖茨的立场，支持疫苗并对[羟氯喹药物]表示怀疑。新冠病毒响应团队成员黛博拉·伯克斯博士，由前总统奥巴马任命担任美国全球艾滋病协调员，也在一个从盖茨基金会获得数十亿美元资助的团体董事会任职，据报道，伯克斯为白宫的新冠病毒行动使用了一个有争议的比尔·盖茨资助的模型。盖茨是新冠病毒爆发人群封锁场景的大力倡导者。

莫德纳的另一资助方是国防高级研究计划署（DARPA），即五角大楼的技术研发部门，也是地球上最邪恶的组织之一。DARPA与中央情报局的隐秘技术资助行动In-Q-Tel在谷歌和社交媒体的发展中发挥了重大作用，而这些平台如今正处于全球审查的中心。福奇和盖茨关系极其密切，并公开承认经常就“新冠”政策进行交谈，但既然如此，为什么盖茨不会在每个国家的“新冠”谈判桌上占有一席之地呢？毕竟他的基金会已承诺向“抗击新冠-19”提供17.5亿美元。经过我们的“奥威尔式翻译单元”处理，这意味着他已在全球范围内买通并付费支持了由邪教驱动的“新冠”响应。调查你所在国家的主要“新冠”响应人员，你会一次又一次地发现相同的盖茨资助和其他联系。遵循世界卫生组织“政策”的医学和科学负责人，坐落于本国由管理人员、医生和护理人员组成的医疗等级制度顶端。这些“下属”被告知，他们必须按照从国家“健康”金字塔“顶端”传达的政策工作和行为，而该政策在很大程度上是由世卫组织传达的，也就是由盖茨和邪教传达的。整个“新冠”叙事已通过恐惧氛围强加于医务人员，尽管大量人员甚至不需要这种氛围就能服从。他们这样做是出于惊人的无知，其中包括那些终生只是重复大药厂及其等级主管告诉他们要说什么和相信什么的医生。难怪大药厂“医学”是地球上最大的杀手之一。

同样的自上而下的恐吓体系也适用于邪教大药厂卡特尔，它也通过国家和全球医疗体系以这种方式规定政策。邪教和大药厂的议程是相同的，因为前者控制并拥有后者。“健康”管理人员、医生和护理人员被告知要支持并鹦鹉学舌般重复被规定的政策，否则将面临后果，包括被解雇。看到医务人员毫无疑问地温顺地重复和强加邪教政策，而大多数能看穿欺骗的人只愿意匿名非正式地发言，这真是令人悲哀。他们知道一旦身份被曝光会发生什么。这使得少数勇敢的人来揭露关于“病毒”、口罩、并不堵塞的医院以及并非疫苗的“疫苗”的危险的谎言。当这些医疗专业人员和科学家（其中一些在其领域享有盛誉）上网揭露真相时，他们的文章、评论和视频已被邪教拥有的Facebook、Twitter和YouTube删除。看到YouTube上有世界领先科学家和高素质医学专家的视频，下方还附加了一个指向臭名昭著的邪教宣传网站维基百科的链接，以查找同一主题的“事实”，这真是令人摇头。

## HIV – “新冠”的预演

我将举一个例子，说明审查和对官方叙事的盲目相信所带来的健康和真相方面的后果。这个故事由PCR发明者凯利·穆利斯（Kary Mullis）在其著作《裸舞于心智之野》（Dancing Naked in the Mind Field）中讲述。他说，在1984年，他将其视为又一个科学事实，即法国巴斯德研究所的吕克·蒙塔尼（Luc Montagnier）和美国国家卫生研究院的罗伯特·加洛（Robert Gallo）独立发现了一种名为HIV（人类免疫缺陷病毒）的“逆转录病毒”导致了艾滋病。他们



毕竟，卡里·穆利斯写道，他们毕竟都是逆转录病毒专家。医学和科学金字塔就是这样运作的。某件事被宣布或假设，然后仅仅通过反复重复这个假设仿佛它是事实，就变成了“人尽皆知”的事情。毫无根据的废话在没有任何支持证据、仅靠反复重复废话的情况下，就变成了公认的真理。一个不存在的‘病毒’就这样变成了改变世界的‘病毒’。HIV-艾滋病童话故事变成了一个数十亿英镑的产业，媒体大肆宣传，吓唬世界说致命的 HIV‘病毒’会导致致命的艾滋病。到那时，穆利斯正在加利福尼亚州圣莫尼卡的一个实验室工作，使用他的 PCR 检测在红十字会收到的血液捐赠中检测逆转录病毒。在这样做时，他问一位病毒学家在哪里可以找到 HIV 是艾滋病病因的参考文献。“你不需要参考文献，”那位病毒学家说……“人尽皆知。”穆利斯说他想在正在撰写的报告中引用一份参考文献，他说当其他人似乎都知道时，他对不知道如此重要发现的来源感到有点不好意思。那位病毒学家建议他引用疾病控制与预防中心（CDC）关于发病率和死亡率的报告。穆利斯阅读了该报告，但报告只说已鉴定出一种病原体，却没有说明如何鉴定。报告没有指出原始科学工作。然而，医生们假设（关键反复主题）如果 CDC 确信 HIV 导致艾滋病，那么证明一定存在。穆利斯继续写道：

我进行了计算机检索。蒙塔尼埃、加洛或任何其他人都没有发表过描述导致 HIV 可能导致艾滋病结论的实验论文。我读了他们在《科学》杂志上发表的论文，正是这些论文让他们作为艾滋病医生而闻名，但他们在那里说的全部是，他们在一些艾滋病患者中发现了过去感染了某种可能是 HIV 的东西的证据。

他们发现了抗体。对病毒的抗体一直被视为过去疾病的证据，而非当前疾病的证据。抗体表明病毒已被击败。患者自己救了自己。这些论文中没有任何迹象表明这种病毒会导致疾病。他们没有证明所有带有抗体的人都患有该疾病。事实上，他们发现了一些带有抗体的健康人。

穆利斯问道，如果蒙塔尼埃和加洛并未真正找到这些证据，他们的工作为何会被发表？他们为何如此拼命地争夺发现的功劳？他说，在找到支持该观点的公开证据之前，他一直犹豫是否要写下“HIV 是艾滋病的可能病因”。“成千上万的科学家和研究人员每年花费数十亿美元基于这一想法进行研究，”穆利斯写道。“原因一定存在于某个地方；否则，这些人不会允许他们的研究沉溺于一条狭窄的调查渠道。”他说，他在众多会议上就 PCR 进行讲座，人们总是在谈论 HIV，他问他们怎么知道 HIV 是艾滋病的病因：

每个人都说些什么。每个人都在家里、办公室、某个抽屉里有答案。他们都声称知道，并且一回去就会把论文寄给我。但我从未收到任何论文。没有人曾经寄给我关于艾滋病是由 HIV 引起的消息。

最终，穆利斯在圣地亚哥加州大学艾滋病研究中心揭幕仪式上的讲座中，有机会直接向蒙塔尼埃询问参考证明。穆利斯说，这是他最后一次在不表现出愤怒的情况下提出这个问题。蒙塔尼埃说他应该引用 CDC 的报告。“我读过了，”穆利斯说，但它没有回答这个问题。“如果蒙塔尼埃不知道答案，那他妈的谁知道？”然后有一天晚上，穆利斯开车时，全国公共广播电台播出了与彼得·杜斯伯格的采访，杜斯伯格是伯克利的著名病毒学家，也是加州年度科学家。穆利斯说，他终于明白为什么找不到将 HIV 与艾滋病联系起来的参考文献——根本没有！没有人曾经证明 HIV 会导致艾滋病，尽管它催生了一个数十亿英镑的全球产业，媒体每天在文章和广播中将其作为事实重复，吓得人们对艾滋病魂不附体，并给人一种印象：HIV 检测呈阳性（参见‘Covid’）就是死刑。杜斯伯格对艾滋病“金饭车”及其支撑的议程构成了威胁。因此，他在向《美国国家科学院院刊》表示没有好证据表明这种新‘病毒’有罪后，遭到了辱骂和抨击。编辑拒绝了他的稿件，他的研究资金被取消。穆利斯指出，CDC 将艾滋病定义为 30 多种疾病之一，*如果伴随*检测 HIV 抗体呈阳性的结果；但当未检测到抗体时，这些相同的疾病不被定义为艾滋病病例：

例如，如果一名 HIV 阳性女性患子宫癌，她被认为患有艾滋病。如果她不是 HIV 阳性，她只是患有子宫癌。一名 HIV 阳性且患肺结核的男性患有艾滋病；如果他检测呈阴性，他只是患有肺结核。如果他生活在肯尼亚或哥伦比亚，那里的 HIV 抗体检测太昂贵，他就被简单地推定拥有抗体，因此患有艾滋病，因此他可以在世界卫生组织的诊所接受治疗。在一些地方，这是唯一可用的医疗援助。而且是免费的，因为支持世界卫生组织的国家担心艾滋病。

穆利斯指责 CDC 不断将新疾病（参见越来越多的‘Covid 症状’）加入宏大的艾滋病定义，并几乎在篡改账目，使其看起来仿佛疾病继续在传播。他引用了 1993 年 CDC 极大地扩大其艾滋病定义的情况，县卫生当局对此感到高兴，因为他们每报告一个艾滋病病例，就能从联邦政府每年获得 2500 美元。女士们先生们，我刚刚通过卡里·穆利斯描述了 2020 年及以后的‘Covid 大流行’。每个元素都相同，并且是由同一网络以同样的方式实施的。

## ‘Covid 病毒’存在吗？好吧——证明一下。呃……还在等

卡里·穆利斯关于‘HIV’所描述的情况，在‘Covid’身上重演了。有人声称发现了一种新的或‘新型’感染，世界各地的整个医疗系统都将其作为事实重复，就像他们对待 HIV 和艾滋病一样。主流媒体中没有人会问一些相当相关的问题，比如“你怎么知道？”和“你的证据在哪里？”SARS-Cov-2‘病毒’和‘Covid-19 疾病’一夜之间变成了“人尽皆知”的事情。起源可以被辩论和斟酌，但你不能暗示‘SARS-Cov-2’不存在。那将是荒谬的。“人尽皆知”“病毒”存在。好吧，我就不这么认为，还有美国正经医生安德鲁·考夫曼和汤姆·考恩，以及长期美国正经记者乔恩·拉波波特。我们敢于追求那个显而易见且简单的问题：“证据在哪里？”医学、新闻界和普通公众中的绝大多数人都没有想到要问这个。毕竟，每个人都知道有一种新的‘病毒’。每个人都这么说，我在 BBC 上也听到了。有些人最终会争辩说‘致命病毒’远不如声称的那么致命，但很少有人会涉足其存在本身的领域。如果他们这样做了，他们会发现该主张的证据已经失踪，就像 HIV 导致艾滋病一样。事实上，甚至不是这样。要让某事失踪，它首先必须存在，而对‘SARS-Cov-2’的科学证明可以归类为：无、无、绝无。

安德鲁·考夫曼博士是纽约州认证的法医精神科医生，医学博士，曾任纽约州立大学上州医科大学精神科助理教授兼精神科医疗主任，以及南卡罗来纳大学医学院血液学和肿瘤学医学讲师。他还在麻省理工学院（MIT）学习过生物学，并在杜克大学接受精神科训练。考夫曼已从西医退休，但仍然是自然疗法的顾问和教育者。我在‘Covid’骗局非常早期就看过他的一个视频，他在其中质疑关于‘病毒’的说法，缺乏任何支持证据，而大量证据则指向另一方。我竭尽所能传播他的工作，因为我觉得他在提出需要答案的关键问题。我可以推荐他与网站 The Last Vagabond 进行的一场出色的汇总访谈，标题为 Dr Andrew Kaufman: Virus Isolation, Terrain Theory and Covid-19，他的网站是 andrewkaufmanmd.com。考夫曼不仅是一名法医精神科医生，他在所做的一切中都具有法医精神。他总是阅读原始科学论文、实验和研究，而不是媒体中关于‘病毒’的二手三手四手报道，那些报道只是不断重复叙事。当他用原始中文‘病毒’论文这样做时，考夫曼



意识到没有‘SARS-CoV-2’的证据。他们从一开始就从未证明其存在，全世界每一次重复这一说法都基于一种被接受的、却无处可寻的证明——参见Kary Mullis和HIV。这里我们又来了。

## 让我们假设

Kaufman发现，中国当局立即得出结论，武汉约200名初始患者中爆发的疾病是由一种‘新病毒’引起的，而当时并没有得出该结论的依据。所谓的‘病毒’并未从其样本中的其他遗传物质中分离出来，然后通过被称为Koch’s postulates的体系被证明是该疾病的致病因。世界被告知，SARS-CoV-2‘病毒’导致了一种他们称为‘Covid-19’的疾病，该疾病具有‘类似流感’的症状，并可能导致呼吸问题和肺炎。如果这不是如此悲剧，几乎会让人发笑。‘类似流感’的症状？肺炎？呼吸道疾病？在中国，特别是在武汉，这是世界上最污染的城市之一，随之而来的是呼吸道疾病流行病？？每年有三十万人在中国患上肺炎，全球有近十亿例‘类似流感症状’的病例。这些病例有各种各样的原因——包括武汉的污染——但在2019年底，当世界被告知存在一种新的致命‘病毒’时，没有其他可能性被可信地考虑。肺炎和‘类似流感症状’的全球普遍性使Cult网络拥有无限潜力，将这些其他原因重新诊断为神话般的‘Covid-19’，而他们从一开始就是这样做的。Kaufman揭示了中国医学和科学当局（均为Cult拥有的共产党政府的下属）如何仅从最初几名患者的肺部提取了遗传物质。这些材料含有他们自身的细胞、细菌、真菌以及寄生在其体内的其他微生物。证明‘病毒’存在及其对所谓‘Covid-19’责任的唯一方法，是将病毒与所有其他材料分离出来——这一过程也被称为‘purification’——然后遵循19世纪末由德国医生和细菌学家Robert Koch开发的postulates序列，该序列成为将所谓致病因与疾病联系起来的‘gold standard’：

- 1. 微生物（细菌、真菌、病毒等）必须存在于每一例该疾病中，且所有患者必须有相同的症状。它还必须*不存在于健康个体中*。
- 2. 微生物必须从患病宿主中分离出来。如果微生物是细菌或真菌，必须在纯培养中生长。如果是病毒，必须从临床样本中纯化（即不含病毒颗粒以外的任何其他材料）。
- 3. 当传染因子（纯化的病毒或细菌或真菌的纯培养物）接种到健康、易感宿主时，必须再现具有所有特征的特定疾病。
- 4. 微生物必须能够从实验感染的宿主中回收，如步骤2所述。

在‘SARS-CoV-2’和‘Covid-19’的案例中，这些标准一条都没有满足。一条都没有。从来没有。Robert Koch指的是细菌，而不是病毒。所谓的‘病毒颗粒’极其微小（因此根据任何定义口罩都是无用的），只有在1930年代电子显微镜发明后才能看到，并且至今仍只能通过这种方式观察。美国细菌学家和病毒学家Thomas Milton Rivers，即所谓的‘现代病毒学之父’，他在1930年代曾担任洛克菲勒医学研究所所长，开发了Koch’s postulates的一个不那么严格的版本，用于识别‘病毒’致病性，称为‘Rivers criteria’。‘Covid’也没有通过该过程。有些人甚至怀疑在Koch方法中是否可以从含有遗传物质的其他颗粒中分离出任何‘病毒’。许多国家的信息自由请求，要求提供科学证明‘Covid病毒’已被纯化、分离并证明存在，所有请求都回复说‘我们没有这个’，当这种情况发生在向英国卫生部提出请求时，他们添加了以下评论：

然而，在[信息自由法案]的范围之外，并酌情处理，以下信息已被告知我们，可能感兴趣。大多数传染病是由病毒、细菌或真菌引起的。某些细菌或真菌有能力在隔离状态下自行生长，例如在培养皿中形成菌落。病毒不同之处在于，它们是我们所谓的‘专性病原体’——也就是说，它们不能在不感染宿主的情况下生存或繁殖……

……对于某些疾病，可以通过从患者中分离病原体、在纯培养中生长并将其重新引入健康有机体来建立微生物与疾病之间的因果关系。这些被称为'Koch's postulates'，并于1882年开发。然而，随着我们对疾病和不同致病因子理解的进步，这些不再是确定因果关系的方法[Andrew Kaufman问，既然如此，为什么有两篇发表的文章虚假声称满足Koch's postulates]。

早就知道，病毒性疾病无法以这种方式识别，因为病毒无法在'纯培养'中生长。当对患者进行病毒性疾病检测时，通常是通过分子生物学技术在宿主中寻找抗原或病毒遗传代码的存在来完成的[Kaufman问，如果没有纯培养作为比较，如何知道这些化学物质的来源]。

就记录而言，'antigens'的定义如下：

入侵微生物表面具有抗原，人体可以将其识别为外来物——即不属于自身。当身体识别到外来抗原时，淋巴细胞（白细胞）会产生抗体，抗体的形状与抗原互补。

尽管这与‘SARS-CoV-2’有关的问题存在争议，但‘抗体’的存在可能有多种原因，并且它们在完全健康的人身上也能找到。Kary Mullis说：‘Antibodies……一直被视为过去疾病的证据，而不是当前疾病的证据。’

## 'Covid'确实是一种计算机'病毒'

当英国卫生部的声明说，'病毒'现在是通过'宿主体内的病毒遗传代码与分子生物学技术'来'诊断'的，他们指的是……PCR测试，其发明者表示该测试不能检测传染病。他们没有可信的方法将'病毒'与疾病联系起来，我们将看到，没有科学证明任何'病毒'会引起任何疾病，或者存在被描述的那种'病毒'。顽强的加拿大研究员Christine Massey及其团队向不同国家的国家公共卫生机构提出了大约40份信息自由请求，要求证明SARS-CoV-2已被分离，但没有一家能提供该信息。Massey关于她在加拿大的请求说：‘信息自由揭示，加拿大公共卫生机构没有任何记录显示，任何人、任何地方、任何时候都进行过‘SARS-CoV-2’分离。’如果你接受英国卫生部的评论，那是因为他们无法分离‘病毒’。尽管如此，许多‘科学’论文声称已经分离了‘Covid病毒’，直到受到质疑并不得不承认他们没有。来自德国罗伯特·科赫研究所的回复很典型：‘我不知道有哪篇论文纯化分离了SARS-CoV-2。’那么，当中国版CDC的负责人从一开始就承认‘病毒’从未被分离/纯化时，Christian Drosten和他的团队到底在用什么来设计‘Covid’检测方案，该方案产生了所有虚假的Covid‘病例’和‘Covid’死亡？深呼吸：他们称之为‘Covid’的东西实际上是由一个计算机程序创建的，也就是说，他们编造了它——呃，就是这样。他们从一个被声称通过PCR检测感染了Covid-19的单个人那里提取了肺液，其中含有许多来源的遗传物质，他们声称（没有明确证据）该液体含有‘病毒’。他们使用多个计算机程序，从超过五千六百万个来源未知的小段RNA中，像拼凑一个没有已知解决方案的谜题一样，创建一个理论病毒基因组序列模型。计算机用基因库中的片段序列填补空白，使其看起来像蝙蝠SARS样冠状病毒！挥动魔法棒，砰的一声，一个in silico（计算机生成）基因组，一个科学幻想，被创造出来。英国健康研究员Kevin Corbett博士用这个类比表达了同样的观点：

……这就像给你几块骨头，然后说那是你的鱼。那可能是任何鱼。甚至不是骨架。这里有几块骨头碎片。那是你的鱼……这一切都来自基因库，而病毒序列中不存在的片段，他们编造了。

他们合成创建了这些片段来填补空白。这就是遗传学；它是一种代码。所以它是ABBBCCDDD，而你缺少一些你认为是EEE的东西，所以你把它放进去。这一切都是



synthetic. You just manufacture the bits that are missing. This is the end result of the genetization of virology. This is basically a computer virus.

Further confirmation came in an email exchange between British citizen journalist Frances Leader and the government's Medicines & Healthcare Products Regulatory Agency (the Gates-funded MHRA) which gave emergency permission for untested 'Covid vaccines' to be used. The agency admitted that the 'vaccine' is not based on an isolated 'virus', but comes from a computer-generated model. Frances Leader was naturally banned from Cult-owned fascist Twitter for making this exchange public. The process of creating computer-generated alleged 'viruses' is called 'in silico' or 'in silicon' – computer chips – and the term 'in silico' is believed to originate with biological experiments using only a computer in 1989. 'Vaccines' involved with 'Covid' are also produced 'in silico' or by computer not a natural process. If the original 'virus' is nothing more than a made-up computer model how can there be 'new variants' of something that never existed in the first place? They are not new 'variants'; they are new computer models only minutely different to the original program and designed to further terrify the population into having the 'vaccine' and submitting to fascism. You want a 'new variant'? Click, click, enter – there you go. Tell the medical profession that you have discovered a 'South African variant', 'UK variants' or a 'Brazilian variant' and in the usual HIV-causes-AIDS manner they will unquestioningly repeat it with no evidence whatsoever to support these claims. They will go on television and warn about the dangers of 'new variants' while doing nothing more than repeating what they have been told to be true and knowing that any deviation from that would be career suicide. Big-time insiders will know it's a hoax, but much of the medical community is clueless about the way they are being played and themselves play the public without even being aware they are doing so. What an interesting 'coincidence' that AstraZeneca and Oxford University were conducting 'Covid vaccine trials' in the three countries – the UK, South Africa and Brazil – where the first three 'variants' were claimed to have 'broken out'.

## Here's your 'virus' – it's a unicorn

Dr Andrew Kaufman presented a brilliant analysis describing how the ‘virus’ was imagined into fake existence when he dissected an article published by Nature and written by 19 authors detailing alleged ‘sequencing of a complete viral genome’ of the ‘new SARS-CoV-2 virus’. This computer-modelled in silico genome was used as a template for all subsequent genome sequencing experiments that resulted in the so-called variants which he said now number more than 6,000. The fake genome was constructed from more than 56 million individual short strands of RNA. Those little pieces were assembled into longer pieces by finding areas of overlapping sequences. The computer programs created over two million possible combinations from which the authors simply chose the longest one. They then compared this to a ‘bat virus’ and the computer ‘alignment’ rearranged the sequence and filled in the gaps! They called this computer-generated abomination the ‘complete genome’. Dr Tom Cowan, a fellow medical author and collaborator with Kaufman, said such computer-generation constitutes scientific fraud and he makes this superb analogy:

Here is an equivalency: A group of researchers claim to have found a unicorn because they found a piece of a hoof, a hair from a tail, and a snippet of a horn. They then add that information into a computer and program it to re-create the unicorn, and they then claim this computer re-creation is the real unicorn. Of course, they had never actually seen a unicorn so could not possibly have examined its genetic makeup to compare their samples with the actual unicorn’s hair, hooves and horn.

The researchers claim they decided which is the real genome of SARS-CoV-2 by ‘consensus’, sort of like a vote. Again, different computer programs will come up with different versions of the imaginary ‘unicorn’, so they come together as a group and decide which is the real imaginary unicorn.

This is how the ‘virus’ that has transformed the world was brought into fraudulent ‘existence’. Extraordinary, yes, but as the Nazis said the bigger the lie the more will believe it. Cowan, however, wasn’t finished and he went on to identify what he called the real blockbuster in the paper. He quotes this section from a paper written by virologists and published by the CDC and then explains what it means:

Therefore, we examined the capacity of SARS-CoV-2 to infect and replicate in several common primate and human cell lines, including human adenocarcinoma cells (A549), human liver cells (HUH 7.0), and human embryonic kidney cells (HEK-293T). In addition to Vero E6 and Vero CCL81 cells. ... Each cell line was inoculated at high multiplicity of infection and examined 24h post-infection.

No CPE was observed in any of the cell lines except in Vero cells, which grew to greater than 10 to the 7th power at 24 h post-infection. In contrast, HUH 7.0 and 293T showed only modest viral replication, and A549 cells were incompatible with SARS-CoV-2 infection.

Cowan explains that when virologists attempt to prove infection they have three possible ‘hosts’ or models on which they can test. The first was humans. Exposure to humans was generally done for ethical reasons and has never been done with SARS-CoV-2 or any coronavirus. The second possible host was animals. Cowan said that forgetting for a moment that they never actually use purified virus when exposing animals they do use solutions that they claim contain the virus. Exposure to animals has been done with SARS-CoV-2 in an experiment involving mice and this is what they found: None of the wild (normal) mice got sick. In a group of genetically-modified mice, a statistically insignificant number lost weight and had slightly bristled fur, but they experienced nothing like the illness called ‘Covid-19’. Cowan said the third method – the one they mostly rely on – is to inoculate solutions they say contain the virus onto a variety of tissue cultures. This process has never been shown to kill tissue unless the sample material was starved of nutrients and poisoned as part of the process. Yes, incredibly, in tissue experiments designed to show the ‘virus’ is responsible for killing the tissue they starve the tissue of nutrients and add toxic drugs including antibiotics and they do not do control studies to see if it’s the starvation and poisoning that is degrading the tissue rather than the ‘virus’ they allege to be in there somewhere. You want me to pinch you? Yep, I understand. Tom Cowan said this about the whole nonsensical farce as he explains what that quote from the CDC paper really means:

The shocking thing about the above quote is that using their own methods, the virologists found that solutions containing SARS-CoV-2 – even in high amounts – were NOT, I repeat NOT, infective to any of the three human tissue cultures they tested. In plain English, this means they proved, on their terms, that this 'new coronavirus' is not infectious to human beings. It is ONLY infective to monkey kidney cells, and only then when you add two potent drugs (gentamicin and amphotericin), known to be toxic to kidneys, to the mix.

My friends, read this again and again. These virologists, published by the CDC, performed a clear proof, on their terms, showing that the SARS-CoV-2 virus is harmless to human beings. That is the only possible conclusion, but, unfortunately, this result is not even mentioned in their conclusion. They simply say they can provide virus stocks cultured only on monkey Vero cells, thanks for coming.

Cowan concluded: 'If people really understood how this “science” was done, I would hope they would storm the gates and demand honesty, transparency and truth.' Dr Michael Yeadon, former Vice President and Chief Scientific Adviser at drug giant Pfizer has been a vocal critic of the ‘Covid vaccine’ and its potential for multiple harm. He said in an interview in April, 2021, that ‘not one [vaccine] has the virus. He was asked why vaccines normally using a ‘dead’ version of a disease to activate the immune system were not used for ‘Covid’ and instead had the synthetic methods of the ‘mRNA Covid vaccine’. Yeadon said that to do the former ‘you’d have to have some of [the virus] wouldn't you?’ He added: ‘No-one’s got any – seriously.’ Yeadon said that surely they couldn't have fooled the whole world for a year without having a virus, ‘but oddly enough ask around – no one's got it’. He didn't know why with all the ‘great labs’ around the world that the virus had not been isolated – ‘Maybe they’ve been too busy running bad PCR tests and vaccines that people don't need.’ What is today called ‘science’ is not ‘science’ at all. Science is no longer what is, but whatever people can be manipulated to believe that it is. Real science has been hijacked by the Cult to dispense and produce the ‘expert scientists’ and contentions that suit the agenda of the Cult. How big-time this has happened with the ‘Covid’ hoax which is entirely based on fake science delivered by fake ‘scientists’ and fake ‘doctors’. The human-caused climate change hoax is also entirely based on fake science delivered by fake ‘scientists’ and fake ‘climate experts’. In both cases real



科学家、气候专家和医生的观点受到邪教掌控的科学机构、媒体和硅谷的压制和删除。这就是政客们声称“遵循”的“科学”，而“新冠”和气候的共同点是邪教精神病患者比尔·盖茨和他的伙伴克劳斯·施瓦布，他们位于盖茨资助的世界经济论坛。但是，别担心，这全只是巧合，绝对无需担心。Zzzzzzzz.

## 什么是“真正的病毒”？

汤姆·考恩博士是众多质疑病毒本身是否存在、更不用说它们会导致疾病的人之一。当不存在导致疾病的“病毒”的科学证据时，这是可以理解的。德国病毒学家斯特凡·兰卡博士在2017年于德国最高法院赢得了一场具有里程碑意义的案件，主张麻疹病毒根本不存在。他曾悬赏大奖，奖给任何能证明存在麻疹病毒的人。当有人试图领取奖金时，兰卡赢得了诉讼。目前，Isolate Truth Fund 为任何能证明分离出SARS-CoV-2及其遗传物质的人提供超过225,000欧元的奖金。兰卡在一篇题为《被称为病毒的误解》的文章中写道，科学家认为“病毒”导致组织患病和退化，但实际上是他们使用的过程造成的——而不是“病毒”。兰卡在阐明这一点方面做了重要工作，就像考恩在分析CDC论文时所做的那样。兰卡说，关于病毒作为致病病原体的所有说法都是错误的，并基于“易于识别、可理解且可验证的误解”。科学家们曾认为他们在实验室里处理“病毒”，但实际上他们处理的是“特定垂死组织或细胞的典型颗粒……”。兰卡说，声称由“病毒”引起的组织腐败过程，即使没有所谓的“病毒”参与，仍然会发生。造成损害的是过程，而不是“病毒”。遗传样本被剥夺营养，通过从体内移除而失去能量供应，然后被浸泡在有毒抗生素中以清除任何细菌。他再次确认，建制派科学家不会（掐我一下）进行对照实验来看看是否如此，如果他们这样做，就会发现“病毒”造成损害的说法是荒谬的。他补充说，在麻疹“病毒”诉讼期间，他委托一家独立实验室进行了这样一项对照实验，结果是组织和细胞以与所谓“受感染”材料完全相同的方式死亡。这得到了越来越多的科学家、医生和研究人员的支持，他们拒绝所谓的“病菌理论”，即相信身体会被其他人散发的传染源感染。研究人员多恩·莱斯特和大卫·帕克在他们那本详尽且有据可查的书《真正让你生病的原因——你关于疾病所知道的一切都是错的》中持同样立场，这本书被多名真正寻求真理的医疗专业人员推荐给我。莱斯特和帕克表示，没有可证明的科学证据表明“病毒”可以在人与人、人与动物或动物与人之间传播：

该定义还声称病毒是许多疾病的原因，仿佛这已被最终证明。但事实并非如此；没有原始科学证据能最终证明任何病毒是任何疾病的原因。任何理论的举证责任在于提出该理论的人；但现有文件中没有一份提供“证明”来支持“病毒”是病原体的说法。

汤姆·考恩博士运用他一个巧妙的类比来描述这样一个过程：所谓“病毒”被指认为疾病的罪魁祸首，而实际上所谓的“病毒”只是细胞在排毒过程中释放出的物质，用于清除化学或辐射中毒的侵入。“智能”现代世界中技术产生的辐射浪潮加上所有有毒食物和饮料，使这种情况比以往任何时候都更频繁地发生。被迷惑的“科学家”将其误读为他们错误地标记为“病毒”的事物的累积影响。

## 纸张可以感染房屋

考恩在为davidicke.com撰写的一篇文章中说——他只是略带戏谑——他相信自己做了一项可能彻底改变科学的重大发现。他发现小纸片是活的，“挺活的”，可以“感染”房屋，然后在房屋内自我繁殖。结果是房屋内纸张的这种生长爆炸导致房屋爆炸，将其炸得粉碎。他对这一新理论的证据是，在过去几个月里，他仔细检查了社区中许多房屋，发现房屋草坪和周围几乎没有纸屑。偶尔有一两个散落的标签，但没有更多。然后他大约一周后回到这些同一批房屋，发现其中一些（并非全部，特别是那些又老又破的房屋）令他震惊和惊讶的是，到处都是散落的纸片。他当时就知道，纸张感染了这些房屋，自我复制，并炸毁了房屋。在其中一个地点，一个骑自行车的小男孩告诉他，他上周看到一支拆除队使用炸药炸毁了那栋房子，但考恩将其驳回为愚蠢男孩的无聊想法，因为“我发现了重大事情”。他发现的是“科学家”如何将排毒过程中的遗传物质误认为他们称之为“病毒”的东西。考恩对他的房子和纸张故事说道：

如果这听起来对你来说很疯狂，那是因为它应该如此。这个场景显然很疯狂。但请考虑一下这个当前的病毒理论，诚然是为了效果而夸张，但所有科学家、医学医生和病毒学家目前都相信。

他以“新型SARS-CoV-2”病毒为例来证明这一点。首先，他们找一个患有名为“新冠-19”的不明疾病的人，甚至不尝试在其痰液中寻找任何病毒。不管科学家们仍然描述这种他们尚未定位的“病毒”如何附着于细胞受体，将其遗传物质（在“新冠”的情况下是RNA）注入细胞。RNA一旦插入就会爆炸细胞以自我繁殖，并制造“成千上万，不，数百万份自身的副本……然后它胜利地出现，声称其下一个受害者”：如果你去科学文献中寻找证据，实际的科学证据，证明均一的SARS-CoV-2病毒已从病人的痰液中被正确分离出来，证明实际的刺突蛋白可以从病毒上看到突出（而这种病毒从未被看到或发现），你会发现这样的证据不存在。

如果你在已发表的科学文献中寻找实际图片、证据，证明这些刺突蛋白或任何病毒蛋白曾附着于嵌入任何细胞膜中的任何受体，你也会发现不存在这样的证据。如果你寻找视频或有据可查的证据，证明完整的病毒将其遗传物质注入细胞内部，自我繁殖，然后通过从细胞膜出芽而胜利出现，你会发现不存在这样的证据。

你能找到的最接近的东西是电子显微镜拍摄的细胞颗粒图片，可能附着于细胞碎片，两者都被重金属染色，这一过程完全扭曲了它们在活体生物体内的结构。这就像发现粘在炸碎的砖块上的纸片，从而证明纸张在出来时带走了砖块的碎片。

## 埃德斯的胡说

考恩将“新冠”故事描述为与他的纸张故事一样虚构，并将这种幻想追溯到一位名叫约翰·恩德斯（1897-1985）的诺贝尔奖得主，这位美国生物医学科学家被称为“现代疫苗之父”。据称恩德斯“发现”了病毒培养过程，该过程“证明”“病毒”导致麻疹。考恩解释说，恩德斯是这样做的“使用了自1954年以来每位病毒学家寻找和表征每种新病毒所遵循的完全相同的程序”。恩德斯从麻疹儿童那里取了咽拭子，并将其浸入2毫升牛奶中。加入了青霉素（100 u/ml）和抗生素链霉素（50 μg/ml），然后将整个混合物离心——以高速旋转，以分离大细胞碎片与小颗粒和分子，例如牛奶和奶油。考恩说，如果目标是在麻疹儿童的鼻涕中寻找小的遗传物质颗粒（“病毒”），那么你最后会做的事情似乎就是将鼻涕与其他材料——牛奶——混合，而牛奶也含有遗传物质。“你怎么能知道你发现的任何东西是来自鼻涕还是牛奶呢？”他指出，链霉素是一种“肾毒性”或对肾脏有毒的药物。你将看到这一点的相关性


不久。Cowan说，当Enders描述病毒‘生长’所用的培养基时，情况变得更糟，糟糕得多：‘培养基由牛羊水（90%）、牛胚胎提取物（5%）、马血清（5%）、抗生素和酚红（作为细胞代谢指示剂）组成。’Cowan难以置信地问道：‘他是说培养基还含有本身就是丰富遗传物质来源的体液和组织吗？’这种遗传鸡尾酒，或称‘培养基’，被接种到恒河猴肾组织的组织和细胞上。这就是链霉素的重要性所在，以及目前使用的对肾脏有毒且用于所有现代病毒培养的抗菌药物和其他药物（例如庆大霉素、链霉素和两性霉素B）。Cowan问道：‘你怎么可能从这女巫的汤里知道任何遗传物质来自哪里，因为我们现在混合物中有五种不同的丰富遗传物质来源？’记住，他说，所有遗传物质，无论来自猴肾组织、牛血清、牛奶等，都由完全相同的成分组成。同一个核心问题又回来了：‘你怎么可能知道是病毒杀死了肾组织，而不是你用来培养组织的有毒抗生素和挨饿的配给？’John Enders亲自回答了这个问题——你不能：

从未接种的猴肾细胞培养物中获得了第二种因子。它在未染色制剂中引起的细胞病变[细胞死亡]无法可靠地与从麻疹中分离出的病毒区分开来。

Cowan说，无论是否用麻疹鼻涕接种肾组织，细胞死亡（‘细胞病变’）都以完全相同的方式发生。‘这是证据，表明组织的破坏——病毒致病的直接证明——并非由鼻涕中的任何东西引起，因为即使不使用鼻涕，他们也观察到了同样的破坏效应……细胞病变，即杀死细胞的变化，并非来自培养过程本身，也非来自任何鼻涕中的任何病毒，就这样。’Enders在其1957年的论文中引用了一位名叫Ruckle的病毒学家的报告，称有类似发现‘并且还从猴肾组织中分离出一种迄今无法与人类麻疹病毒区分的因子’。换句话说，Cowan说，这些被称为‘麻疹病毒’的颗粒，简单明了地只是饥饿和中毒组织的分解产物。关于麻疹‘病毒’，参见所有‘病毒’，包括所谓的‘Covid病毒’。Enders，‘现代疫苗之父’，还说：

使用灵长类细胞培养物生产由减毒病毒组成的疫苗存在潜在风险，因为无法通过任何已知方法明确排除灵长类组织中可能存在其他潜伏因子。

Cowan还引用了2020年5月发表在《Viruses》期刊上的一篇论文，当时‘Covid大流行’在媒体上（如果不是在现实中）已经如火如荼。这里‘EVs’指的是来自我们自身组织的遗传碎片颗粒，例如外泌体，稍后会详细说明：‘EVs与病毒之间显著的相似性，在专注于分析病毒感染期间释放的EVs的研究中造成了不少问题。’该论文后来补充说，迄今为止，能够真正保证完全分离（EVs与病毒）的可靠方法并不存在。这篇论文发表于一个时期，当时一个童话般的‘病毒’被绝对确定地声称正在引起一种名为‘Covid-19’的童话般的‘病毒性疾病’——这个童话故事已经在朝着邪教长期努力实现的形象转变人类社会的道路上走得很远了。Cowan在文章中总结道：

总而言之，没有科学证据表明致病病毒存在。我们所认为的‘病毒’只不过是死亡和垂死组织及细胞的正常分解产物。当我们健康时，产生的这些颗粒较少；当我们挨饿、中毒、戴口罩导致窒息或感到害怕时，产生的就会更多。

没有流行的工程病毒让人们生病。世界各地实验室里的人们正在制造基因改造产品来让人们生病。这些被称为疫苗。不存在病毒组，也不存在病毒‘生态系统’，病毒并不是我们遗传物质的8%、50%或100%。这些都只是基于被称为病毒的误区的简单错误观念。

## 什么是‘Covid’？一派胡言

Cowan和Lanka在这里描述的背景，在我看到的Dr Andrew Kaufman的第一个视频演讲中得到了强调，他问‘Covid病毒’是否实际上是一种名为‘外泌体’的身体自然防御机制。当细胞处于毒性状态时会释放这些物质——请注意同一个主题一遍又一遍地出现。随着化学和辐射毒性的增加，它们被释放得越来越多，想想仅5G本身的潜在影响，因为其破坏性频率以越来越快的速度侵染人类能量信息场（5G于2019年在武汉上线，当时‘病毒’出现）。我稍后会有更多关于这个内容。外泌体向身体其他部分传递警告：‘休斯顿，我们有麻烦了。’Kaufman展示了外泌体的图像，并在电子显微镜下将其与‘Covid’进行了比较，相似性惊人。两者都附着在相同的细胞受体上（*声称*在‘Covid’的情况下），含有相同形式的遗传物质（RNA或核糖核酸），并且都存在于受损或垂死细胞的‘病毒细胞培养’中。James Hildreth MD，约翰霍普金斯大学Meharry医学院院长兼首席执行官说：‘病毒在各方面都完全是一个外泌体。’Kaufman的结论是不存在‘病毒’：‘这场大流行完全是一场人为制造的危机……没有证据表明有人死于[这种]疾病。’Dr Tom Cowan和Sally Fallon Morell，*传染病神话*的作者，与Dr Kaufman于2021年2月发表了一份声明，解释了为什么‘病毒’不存在，你可以在附录中阅读全文。

‘病毒’理论可以追溯到1858年德国医生Rudolf Virchow（1821-1920）的‘细胞理论’，他主张疾病源于被‘病毒’侵入的单个细胞。Dr Stefan Lanka表示，1858年已知的关于组织结构、功能及其在生命创造中的核心重要性的发现和见解，全面反驳了细胞理论。Virchow忽视了它们。我们已经看到John Enders在1950年代后来扮演的角色，Lanka指出，感染理论仅通过纳粹德国第三帝国的政策和优生学才被确立为全球教条（即背后是同一个萨巴蒂安邪教，制造了‘Covid’骗局）。Lanka说：‘1933年之前，科学家敢于反驳这一理论；1933年之后，这些批判性科学家被沉默了。’Dr Tom Cowan的观点是，健康不佳是由某物过多、某物过少，或化学品和辐射的毒化引起的——而不是传染。我们还必须指出，‘病毒’神学的一个主要来源是一个至今仍被称为‘现代病毒学之父’的人——Thomas Milton Rivers（1888-1962）。考虑到邪教的长期战略，‘现代病毒学之父’在1937年至1956年期间担任洛克菲勒医学研究所所长，并被认为使洛克菲勒研究所成为‘病毒研究’的领导者，这绝非巧合。邪教洛克菲勒人是创建大药厂‘医学’的力量，于1948年成立了世界卫生组织，并与盖茨家族长期密切合作，盖茨家族现在通过超级富有的邪教跑腿和精神病患者Bill Gates在大流行骗局期间运营着世卫组织。

只有叛逆心智才能通过提出需要回答的问题，不接受‘不’或敷衍作为答案，并且绝不因害怕说出真相而躲避真相，来看穿这一切胡说八道。叛逆心智一直在让世界变得更好，它们也将改变这个世界，无论它目前看起来多么黯淡。




## 第六章

### 欺骗序列

> 如果你说真话，你就不必记住任何事情
> 马克·吐温

在迄今为止我所铺设的背景下，从2019年底邪教控制的中国一个捏造的“病毒”到人类社会法西斯转变的这一序列，可以在一个全新的语境中被看见和理解。

我们被告知一种致命疾病在武汉爆发，世界媒体开始了一场运动（由行为心理学家协调，正如我们将看到的），将民众吓得盲目服从。我们看到中国人在街上倒下的图片，而在西方从未发生过所谓的同一种情况。在最初几天，当所谓的病例和死亡人数很少时，许多媒体的恐慌程度就已经歇斯底里，这后来扩展为全世界的共同媒体叙事。真实的故事却截然不同，但我们从未被告知这一点。中国政府，邪教最大的全球运营中心之一，声称他们在一个空气如此有毒以至于充斥着流感样症状、肺炎和呼吸道疾病的城市，发现了一种新疾病，症状类似流感和肺炎。中国科学家说这是一种新的“新型”冠状病毒，他们称之为SARS-CoV-2，并导致一种他们标记为“Covid-19”的疾病。对此没有证据，而且直到今天，“病毒”也从未被从中分离、纯化并确定其遗传密码。从一开始，它就是一种计算机生成的虚构。关于中国吹哨人说死亡人数被压制或“新疾病”与武汉生物实验室有关的故事，将主流和另类媒体引入死胡同，以掩盖真相——根本没有“病毒”。

中国科学家从仅几个人的肺液中提取了遗传物质，并声称发现了一种“新”疾病，而这种物质包含广泛的内容。关于“病毒”没有证据，原因正是前两章所解释的。“病毒”从未被证明（a）存在，（b）引起任何疾病。人们根据在武汉和污染严重的中国如此普遍的症状进行诊断，并使用一种无法检测传染病的PCR检测。基于这场闹剧，整个全球骗局被推销给世界其他地区，那些地区也仅根据症状或使用不检测“病毒”的PCR检测，就将呼吸道疾病诊断为“Covid-19”。流感在2020年和2021年神奇地在全球消失了，因为它被重新指定为“Covid-19”。这其实是同样的老流感，其“流感样”症状被归因于“流感样”“Covid-19”。与此同时，除极少数例外外，中国采取的严苛封锁和法西斯主义手段，被推荐为应对西方的选定武器，由邪教控制的特德罗斯在邪教控制的世界卫生组织（由邪教控制的盖茨运营）推荐。一切都按计划进行。中国科学家——中国的一切都由邪教控制的政府控制——将他们被污染的RNA肺液材料与其他RNA序列进行比较，并声称它似乎与2003年声称导致SARS（严重急性呼吸综合征）“爆发”的SARS-CoV-1“病毒”相似度略低于80%。他们因此裁定，“新病毒”必须相关，并将其命名为SARS-CoV-2。这一假设存在一些严重问题，而它仅仅是一个假设。大多数“事实”科学最终都被证明是被重复到人尽皆知的假设。低于80%的匹配是没有意义的。考夫曼博士指出，人类和黑猩猩之间有96%的基因相关性，但“没有人会说我们的遗传物质属于黑猩猩家族”。然而，中国当局却声称，一个低得多的百分比，不到80%，证明了一种新“冠状病毒”的存在。看在老天份上，人类DNA与香蕉有60%的相似度。

### 你正感到困倦

整个“Covid”骗局是一场全球Psyop，一项旨在将人类大脑编程为相信和恐惧一个完全幻想的心理行动。这其中一个关键方面是意大利似乎发生的事情。每天播出武汉所谓灾难的图片固然很好，但对西方人的思维来说，那仍然在世界另一端，处于截然不同的文化和环境中。“这可能发生在我和我家人身上”的反应，对心理医生们来说仍然远远不够强烈。邪教需要一个西方的例子来把人们推过那个边缘，它选择了意大利，这是其追溯到罗马帝国的主要全球地点之一。一场意大利“Covid”危机在一个名为伦巴第的地区被制造出来，该地区恰好以有毒空气和因此引发的呼吸道疾病而臭名昭著。武汉，中国，似曾相识。歇斯底里的媒体讲述了意大利人在车道上死于“Covid”的恐怖故事，以及伦巴第的医院如何被一波波急需治疗的重病患者淹没，这些人被“致命病毒”击倒。这就是邪教计划好的心理转折点。哇，如果这在意大利发生，西方人的思维得出结论，这确实可能发生在我和我家人身上。另一点是，意大利当局如此强烈地响应了邪教控制的世界卫生组织的建议。他们在全国范围内实施了法西斯式封锁，并借助监控无人机在街道上巡逻，寻找任何逃离大规模居家监禁的人，残酷地执行。生计被摧毁，心理崩溃，就像我们在所有封锁国家以来所目睹的那样。计划至关重要的是，意大利以这种方式回应，以在“西方自由民主”中暂停自由和实施法西斯主义树立先例。我在2020年夏天发布在davidicke.com上的一个动画视频解释中强调，邪教将中国封锁模式扩展到西方有多么重要。如果没有这一点，以及那个赤裸裸的谎言——无症状者仍可能传播他们并不患有的“疾病”——就不可能对整个人口（无论是否生病）实施封锁。在恰当的时机，且没有任何证据的情况下，邪教的操作人员和跑腿声称无症状者可以传播“疾病”。以保护“弱势群体”（如老年人，封锁将使数以万计的老年人死亡）的名义，我们第一次让健康的人也与病人一起被要求隔离。绝大多数检测呈阳性的人没有症状，因为他们身体并无异常。这只是一个由一种不检测“病毒”的测试所实现的把戏。

我的动画视频发布几个月后，盖茨资助的帝国学院教授尼尔·弗格森证实我是对的。他自然没有用那些措辞说出来，但他确实说了。弗格森将很快进入故事，因为他那荒谬疯狂的“计算机模型”导致英国、美国和许多其他国家效仿中国和现在意大利的应对方法。换句话说，就是遵循邪教剧本。弗格森说，SAGE（英国政府科学咨询小组，从一开始就控制着“Covid”政策）想要效仿中国的封锁模式（而他们都继续工作并领取薪水），但他们想知道是否可能，用弗格森的话说，“在欧洲逃脱惩罚”。“逃脱惩罚？”这些愚蠢傲慢的人以为他们是谁？这个可怕的人弗格森说，一旦意大利进入全国封锁，他们意识到他们也可以效仿中国：

“这是一个共产党一党专政国家，”我们说。“我们在欧洲做不到，”我们心想……然后意大利做到了。我们意识到我们可以。弗格森这番废话背后是一个简单的事实：从一开始，计划就是让每个国家都效仿中国，而弗格森的“模型”将在实现这一目标中发挥核心作用。当然，这只是个巧合，绝对不需要让你操心。





## 哎呀，抱歉，我们错了

一旦意大利的心理战部分完成了其设计任务，一个截然不同的故事就浮出水面。意大利当局透露，在意大利“死于Covid-19”的人中，99%患有一种、两种、三种或更多“共病”或可能致命的疾病和健康问题。美国疾病控制与预防中心（CDC）公布的数据显示，94%的美国人死于“Covid”时同时患有其他严重疾病——平均有两到三种（有些有五六种）其他潜在死亡原因。就死于未经证实的“病毒”而言，我认为是100%。意大利的另外1%和美国的另外6%大概是死于“Covid”的流感样症状，伴随着一系列其他可能的死因，配合一种不检测“病毒”的检测。福克斯新闻报道，在美国一个县，更令人震惊的发现浮出水面：422例归因于“Covid-19”的死亡中，有410例患有其他可能致命的健康状况。意大利国家卫生研究院后来表示，意大利被诊断为“Covid-19”而死亡的人的平均年龄约为81岁。90%的人超过70岁，10%的人超过90岁。就其他死亡原因而言，约80%的人患有两种或更多慢性疾病，一半的人患有三种或更多，包括心血管问题、糖尿病、呼吸系统问题和癌症。为什么这个幽灵般的“Covid-19”据说主要杀死老年人，而几乎不影响年轻人？老年人不断死于多种原因，尤其是呼吸系统疾病，而这些疾病可以被重新诊断为“Covid-19”，相比之下，年轻人死亡人数极少，且很少死于呼吸系统疾病。老年人“死于Covid”是因为他们死于其他可以被重新指定为“Covid”的事情，其实就这么简单。

## 流感已飞走

蓝图已经就绪。从一种不检测“病毒”的检测中获得你虚幻的“病例”，并将其他死亡原因重新指定为“Covid-19”。你就能从一场只不过是计算机生成的虚构之中，瞬间拥有一场“大流行”。每年有近十亿人出现“流感样”症状，潜力是无限的，我们可以看出流感之所以迅速且看似奇迹般地在全球消失，是因为被诊断为“Covid-19”。那个痛彻心扉的显而易见事实，被英国《独立报》这类幼稚的媒体用这样的标题搪塞过去：“今年英国公共卫生署未检测到单一流感病例，因Covid限制措施抑制了病毒”。我没在开玩笑。那些并未让“Covid病毒”消失的口罩、社交距离和居家监禁，却 somehow 让“流感病毒”消失了。更糟的是，一位名叫Samuel Lovett的家伙写的文章暗示，也许口罩、消毒和其他“Covid”措施应继续实施，以将流感挡在外面。以一种令人窒息的荒谬（那是“Covid-19”），这位Lovett写道：“在整个英国广泛实施社交距离和戴口罩措施的情况下，流感的常规传播途径已被阻断。”他完全没有证据支持这一说法，但看看他承认显而易见事实会带来什么后果吧。流感根本没有消失，只是被重新贴上“Covid-19”的标签，他将不得不承认“Covid”是一场难以想象规模的骗局。要敢于涉足那个领域，需要胆量和对真理的承诺，而Samuel Lovett显然并不具备这些。反正他也绝不可能让这篇文章通过编辑的审核。

仅在美国，每年冬天就有数以万计的人死于流感，其中许多人伴有肺炎并发症。CDC数据显示，2017-2018年有4500万美国人被诊断患流感，其中61,000人死亡，一些报告声称有80,000人。那时哪里有我们看到的“Covid-19”那样的恐慌？每年约有250,000名美国人因肺炎住院，约50,000例病例致死。每年约有6500万人患呼吸系统疾病，三百万死亡使其成为全球第三大死亡原因。你只需将这些人中的一部分重新指定为“Covid-19”，就能立刻拥有一场全球大流行，或其假象。医生为什么要这样做？他们被告知要这样做，除了少数人，其他人都不敢拒绝那些必须服从的人。医生们通常并不研究自己的知识，而是直接、不加质疑地从拥有他们及其职业生涯的当局那里获取知识。当局说他们现在必须将这些症状诊断为“Covid-19”，而不是流感或其他什么，他们就照做了。深色西装的人说，无论死因是什么，都在死亡证明上写上“Covid-19”，医生们就照做了。叛逆心灵不会上当，认为医生和医务人员都是高智商、高原则、追求医学真理的人。有些是，但大多数不是。他们是复读机、跑腿的、是是非非的人，是体系要求他们散布什么就散布什么的人。“Covid”骗局不仅仅局限于肺部疾病。指示医生，对于任何在阳性检测（该检测并不检测“病毒”）后28天（或更长时间）内死于*任何事情*的人，在死亡证明上写上“Covid-19”，这打开了闸门。创造“死于*与*‘Covid’而非*死于*‘Covid’”这一术语是为了掩盖真相。无论是*与*还是*死于*，它们都被计入由各国政府以及全球由盖茨资助的美国约翰斯·霍普金斯机构汇总的归因于“致命病毒”的死亡人数中，该机构深度参与了那些“大流行”模拟演练。欺诈性死亡被添加到不断增长的欺诈性“病例”清单中，这些病例来自错误检测产生的假阳性。难怪意大利卫生部科学顾问Walter Ricciardi教授在伦巴第大区的恐慌完成其任务后表示，“Covid”死亡率是因为意大利拥有世界第二老的人口，以及*医院记录死亡的方式*：

> 在我们国家对死亡进行编码的方式非常“慷慨”，其含义是，所有在医院中带有冠状病毒而死亡的人都被视为死于冠状病毒。经国家卫生研究院重新评估，只有12%的死亡证明显示冠状病毒有直接因果关系，而88%的死亡患者至少有一种先前的共病——许多人有两种或三种。

考虑到利用意大利吓唬世界的宣传运动，这已经足够不寻常了，但当“病毒”从未被证明存在，其“代码”是一个计算机程序，而诊断来自一种不检测它的检测时，他们怎么还能说有12%是真实的？如同在中国，很快全世界也将如此，意大利的“Covid-19”只是诊断的重新指定。谎言和腐败将成为真正的“大流行”，由一个可悲地顺从的医疗系统推动，该系统服从其国家等级制度顶端的极少数人，而这些人又听命于世界卫生组织，世卫组织又听命于盖茨和邪教。医生们被告知——被命令——将一组特定症状诊断为“Covid-19”，并将其写在死亡证明上，无论死因是什么，只要患者使用一种不检测病毒的检测呈阳性，或出现类似流感的“Covid”症状。美国甚至引入了巨额财务激励来操纵数据：医院为诊断普通肺炎患者从医保系统获得4600美元，如果从相同症状诊断为“Covid-19”肺炎则获得13000美元，如果将一名被诊断为“Covid”的患者接上呼吸机（这几乎肯定会杀死他们）则获得39000美元。少数——少得可怜、少得痛心——的医疗吹哨人透露（在邪教拥有的YouTube删除他们的视频之前），他们曾被指示“让患者猝死”并直接将他们接上呼吸机，而不是像大流行骗局开始和财务激励生效之前那样，经历一系列远不那么侵入和危险的方法。我们说的是冷血谋杀，因为呼吸机对呼吸系统的损害如此之大，它们通常是天堂在等待之前的最后一步。叛逆心灵从不会相信穿白大褂的人都是慈悲天使，不可能是彻头彻尾的精神病患者。我在《The Answer》中详细解释过，我在这里描述的事情是如何在全世界范围内上演的，由世界卫生组织通过几乎每个国家的医疗等级制度协调。

## 医学科学家发声

关于“病毒”不存在的信息于2020年3月下旬开始向我浮现，此后呈爆炸式增长。一位作家、研究人员和有机农业推广者朱利安·罗斯爵士，通过他在美国的一位医学科学家朋友，给我发了一封电子邮件。即使在3月那个早期阶段，这位科学家就能够解释



‘Covid’骗局是如何被操纵的。他说，针对特定‘Covid-19病毒’没有可靠的检测，也没有可靠的机构或媒体来报道实际‘Covid-19’病例数。在此后的长期时期里，我们看到他完全正确。‘对Covid-19的每一项行动和反应都基于完全有缺陷的数据，我们根本无法做出准确评估，’他说。大多数被诊断为‘Covid-19’的人表现出的不过是感冒和流感样症状，‘因为大多数冠状病毒株不过是感冒/流感样症状’。我们曾见过荒唐的情况，比如一名84岁的德国男子检测出‘Covid-19’阳性，他的疗院被命令隔离，结果却发现他只是患了普通感冒。那位科学家当时就描述了为什么PCR检测和他所谓的‘米老鼠检测盒’对于它们声称要识别的东西是无用的。‘这些盒子能隔离出像Covid-19这样的特定病毒的想法是胡说，’他说。重要的是，他指出‘如果你想要制造关于一场完全虚假大流行的完全虚假恐慌——就选一种冠状病毒’。这就是邪教拥有的盖茨、世界经济论坛和约翰斯·霍普金斯大学通过他们的Event 201‘模拟’随后进行的名为‘大流行’的现实生活模拟所做的事。那位科学家说，你所要做的就是在单一地点挑选患有呼吸道疾病的最病重的人——‘比如说武汉’——并对他们进行PCR检测。然后你可以声称，任何显示出与冠状病毒相似的‘病毒序列’‘这必然会有不少’的人都患有一种‘新’疾病：

既然你已经挑选了最重的流感病例，你样本中相当大比例的人最终会死亡。然后你可以说这种‘新’病毒的CFR[病例致死率]高于流感，并利用这一点来制造更多担忧并进行更多检测，这当然会产生更多‘病例’，从而扩大检测，进而产生更多‘病例’,如此循环。不久之后，你就有了自己的‘大流行’，而你所做的不过是使用一个简单的检测盒把戏，将最严重的流感和肺炎病例转化为一种实际上并不存在[我强调]的新东西。

他说你随后‘在其他国家也运行同样的骗局’，并确保保持恐惧信息居高不下‘以便人们会感到恐慌且较少能够进行批判性思考’。唯一需要克服的问题是，实际上并不存在新的致命病原体，只有普通的病人。这意味着来自‘新致命病原体’的死亡人数对于一场真正的新致命病毒大流行来说将远远太低，但他说可以通过以下方式克服这一点——所有这些后来都发生了：

- 1. 你可以声称这仅仅是个开端，更多死亡即将来临[你用幻想的‘电脑预测’来支撑这一点]。用此作为借口隔离所有人，然后声称隔离阻止了预期的数百万死亡。
- 2. 你可以说[那些]‘淡化’危险的人是不负责任的，并欺负他们不要谈论数字。
- 3. 你可以胡说八道关于编造的数字，希望用伪科学蒙蔽人们的眼睛。
- 4. 你可以开始对健康的人进行检测（他们当然也很可能体内含有冠状病毒[RNA]的痕迹），从而用‘无症状携带者’来虚增你的‘病例数’（你当然需要把这包装成听起来致命，尽管任何病毒学家都知道，你拥有的无症状病例越多，你的病原体就越不致命）。

那位科学家说，如果你采取这些简单步骤‘你可以在几周内让自己完全人为制造的大流行运转起来’。他在骗局初期做出的分析对后来实际发生的事情具有出色的预言性。将这些近期章节中的所有信息汇总，我们就有了如何让几乎整个人类人口相信一种不存在的‘病毒’的简单1、2、3步：

- ‘Covid病例’是指使用一种并非检测‘病毒’的检测呈阳性的人。
- ‘Covid死亡’是指在使用一种并非检测‘病毒’的检测呈阳性后28天内（或更长时间）死于任何原因的人。
- 无症状意味着你身体没有任何问题，但他们声称你可以传播你并不拥有的东西，以此来证明全面封锁（隔离）健康人士是合理的。

骗局的基础就这么简单。一项涉及武汉一千万人的研究于2020年11月发表，彻底粉碎了关于无症状者传播‘病毒’的整个谎言。他们发现了‘300例无症状病例’并追踪了他们的接触者，结果发现没有一个人检测出‘病毒’。‘无症状’患者及其接触者被隔离了不少于两周，但什么都没变。我知道这全是胡说，但如果你要声称无症状者可以传播‘病毒’，那么你必须为此提供证据，而他们从未提供过。即使是世界卫生组织官员玛丽亚·范·科克霍夫博士，新发疾病和人畜共患病部门负责人，早在2020年6月就表示她怀疑无症状传播的有效性。她说‘根据我们掌握的数据，无症状者实际上将病毒传播给第二个个体似乎仍然很罕见’，而她所说的‘罕见’是指她无法引用任何无症状传播的病例。

## 费格森因子

对于邪教来说，在2020年3月进入时，剧本中封锁即将开始，问题是尽管对病例和死亡数据进行了各种操纵，他们仍然没有足够多声称死于‘Covid’的人来证明大规模居家监禁是合理的。这通过科学家描述的方式得以克服：‘你可以声称这仅仅是个开端，更多死亡即将来临……用此作为借口隔离所有人，然后声称隔离阻止了预期的数百万死亡。’登场的是尼尔·弗格森教授，伦敦盖茨资助的帝国学院的盖茨资助‘流行病学家’。弗格森是英国的克里斯蒂安·德罗斯滕，因为他在预测健康结果方面有着糟糕的记录，但每当另一场‘危机’来临时，仍然会被要求就下一个健康结果向政府提供建议。这看起来可能是一件奇怪而荒谬的事。为什么你会不断向那些有着彻底错误记录的人寻求政策指导？啊，但从邪教的角度来看，这说得通。这些‘专家’不断产生符合邪教社会转型议程的预测，尼尔·弗格森也是如此，他揭示了他可怕的（而且显然疯狂的）计算机模型预测，这些预测使得封锁在英国、美国和许多其他国家得以实施。根据计算智能硕士德里克·温顿的说法，弗格森甚至没有生物学A-Level证书，并且似乎没有计算机建模、医学或流行病学方面的正式培训。他写了一篇文章，对弗格森的所作所为感到有些震惊，其中包括不考虑呼吸道疾病的‘季节性’，这意味着冬季月份要严重得多。谁会想到呼吸道疾病在冬季会更严重呢？嗯，当然不是弗格森。

与中国有着巨大联系的帝国学院及其古怪的教授，为长期酝酿的中国人类控制模型以闪电般的速度向西传播提供了借口。帝国学院在其网站上确认，它与中国研究院合作；每年与中国研究机构发表超过600篇研究论文；拥有225名中国员工；2,600名中国学生——最大的国际群体；7,000名居住在中国的前学生——这是英国境外最大的群体；并且在2015年中国国家主席习近平访问英国期间被选中进行参观。该学院从中国接受重大捐款，并自称是英国与中国研究机构合作的第一所大学。中国共产主义/法西斯政府似乎并未受到弗格森和帝国学院可怕预测的影响，在弗格森引发的封锁期间，该学院与中国科技巨头华为签署了一项为期五年的合作协议，该协议将把华为的室内5G网络设备安装在学院西伦敦科技园区，并附带一个‘AI云平台’。该协议包括中国对帝国学院Venture Catalyst创业竞赛的赞助。帝国学院是中国政府在英国和北美拥有巨大影响力的一个例子



大学和研究中心——以及更远的地方。多达200名来自十余所英国大学的学者正因涉嫌“无意中”帮助中国政府建造大规模杀伤性武器而接受调查，方式是“转让飞机、导弹设计和网络武器等先进军事技术的世界领先研究”。美国也爆发过类似丑闻，但这全都是巧合。帝国学院以许多其他方式服务于该议程，包括推广联合国21/2030议程（大重启）的各个方面，并制作计算机模型显示人为造成的“气候变化”正在发生，而现实世界中并非如此。帝国学院在推动气候议程的同时也在推动“新冠”议程（两者都是邪教骗局），而英国政府“新冠”首席科学顾问帕特里克·瓦兰斯被任命为由苏格兰格拉斯哥政府主办的联合国“气候变化”会议COP26的首席科学顾问。“新冠”和“气候”从根本上是相连的。

## 可悲的教授

尽管尼尔·弗格森此前屡犯错误，仍在向政府提供建议，他从帝国学院的怀抱中走来，早些时候宣布，他和其他关键人员（如英国首席医疗顾问克里斯·惠蒂）在宣传故事被兜售时感染了“病毒”。不知怎的，他们设法幸存下来，同期首相鲍里斯·约翰逊因据说是严重版本的“病毒”而住院。他回到唐宁街后，整个政策和举止都发生了变化。这些政府顾问的世界很小——尤其是他们与盖茨的共同联系——弗格森与惠蒂合著了一篇名为《传染病：减少埃博拉传播的艰难抉择》的论文，涉及另一个未发生的恐怖故事。弗格森的“模型”预测，多达15万人可能死于“疯牛病”（即BSE）及其在羊身上的版本，如果传播给人类的话。BSE并未传播，而是由用于治疗牛身上害虫的有机磷农药引发的。人类形式导致的死亡人数少于200人。弗格森及其同伙的模型导致2001年口蹄疫爆发时不必要地扑杀了数百万头猪、牛和羊，摧毁了农民及其家庭的生活和生计，这些人常常花费数十年建立他们的牛群和羊群。这些动物中大量并未患口蹄疫，也未与感染源接触。扑杀背后的另一位“专家”是罗伊·安德森教授，帝国学院的计算机建模专家，专攻人类而非动物的流行病学。安德森曾在比尔和梅琳达·盖茨全球健康重大挑战咨询委员会任职，并担任另一家盖茨资助组织的主席。盖茨无处不在。

作为“新冠”剧本的前奏，弗格森支持在2009年猪流感“大流行”期间“长期关闭学校”，并称如果病毒继续以他声称的速度传播，将影响三分之一的世界人口。帝国学院的他的伙伴们也说了类似的话，一份新闻报道说：“作者之一、流行病学家和疾病建模师尼尔·弗格森（他担任世界卫生组织该爆发紧急委员会委员）表示，该病毒具有‘全面大流行潜力’。” 当时的首席医疗官利亚姆·唐纳森教授（即当年的克里斯·惠蒂）表示，最坏的情况可能是30%的英国人感染猪流感，65,000人死亡。弗格森和唐纳森确实被证明是正确的，因为到年底时，归因于猪流感的死亡人数为392人。不幸的是，“专家”一词被相当宽松地使用，甚至用于完全的白痴。猪流感“预测”对葛兰素史克（GSK）非常有利，因为其Pandemrix流感疫苗带来了数百万收入，导致脑损伤，儿童受影响最严重。在GSK获得豁免权后，英国政府（纳税人）支付了超过6000万英镑的赔偿。又一个“新冠”似曾相识。猪流感本应在墨西哥爆发，但德国医生、前议员、“新冠”骗局批评者沃尔夫冈·沃达格博士当时观察到了墨西哥城“猪流感的传播”。他说：“我们在墨西哥城经历的是一种非常轻微的流感，死亡人数并不比平时多——甚至比平时少。炒作恐惧，不顾一切事实，并非‘新冠’所独有，此前已发生过多次。据报道，弗格森对禽流感（H5N1）预计死亡人数的高估达三百万倍，但禽流感疫苗制造商再次从恐慌中大赚一笔。这是尼尔·弗格森的一些背景，他在2020年初制作了精准时机的计算机模型，预测如果不实施严苛封锁，英国将有50万人死亡，美国将有220万人死亡。政客们恐慌了，人们恐慌了，据称期限短暂的封锁被启动，以“压平曲线”——这些病例来自一项并非针对“病毒”检测的测试。我当时就说，公众可以忘记“短期”这个说法。这是一个摧毁民众生计、通过依赖性迫使他们大规模受控的议程，其中绝不会有什么“短期”可言。美国研究员丹尼尔·霍罗威茨描述了由盖茨资助的弗格森和帝国学院喷出的“模型”所导致的后果：

> 让我们的政府和许多其他国家的政府陷入恐慌的是一项由英国帝国学院完成、由全球变暖活动家资助的研究，该研究预测如果不封锁国家，将有220万人死亡。此外，意大利报告的8-9%死亡率吓坏了我们，让我们以为他们感染的这种病毒存在其他变异，可能也传到了这里。
>
> 结合我们终于开始检测并有能力实际报告新病例这一事实，我们以为自己正走向死亡螺旋。但再说一次……如果不知道曲线何时开始，我们就无法“压平曲线”。
>
> 如果它从未开始过呢？

## 给他们想要的

德国新闻媒体《世界周日报》（Welt Am Sonntag）的一项调查揭示，2020年3月，德国政府召集了“几家研究机构和大学的顶尖科学家”，“共同，他们将制作一份[建模]论文，作为进一步采取严厉政治措施的合法性依据”。邪教议程由不基于证据或现实的计算机建模来证明；它被特意构建，以证明邪教在全球范围内要求封锁的诉求，目的是摧毁全球人口的独立生计。所有这些建模者以及所有对“新冠”骗局负责的人，都将面临类似于二战后纽伦堡审判的审判，届时纳粹将为其战争罪行承担后果。这些腐败信仰的“建模者”按照政府指示撰写了论文，称如果解除封锁措施，多达一百万德国人将死于“新冠-19”，并补充说有些人将“在家中痛苦地死去，喘不过气来”，医院无法应对而无法治疗。全是谎言。没关系——这给了邪教它想要的一切。长期政府“建模者”尼尔·弗格森怎么说？如果英国和美国不封锁，英国将有五十万人死亡，美国将有220万人。有人看出这里的主题吗？“建模者”是封锁战略中如此关键的一部分，以至于我们应该调查他们的背景并追查资金。研究员罗斯玛丽·弗里撰写了一篇题为《建模论文黑手党》的优秀文章。她重点介绍了一个名叫约翰·埃德蒙斯的人，一位英国流行病学家，伦敦卫生与热带医学院流行病学与人口健康学院的教授。他曾在帝国学院学习。埃德蒙斯是政府“新冠”咨询机构的成员，这些机构一直在制定政策，即新出现和新兴呼吸道病毒威胁咨询小组（NERVTAG）和紧急情况科学咨询小组（SAGE）。

弗格森，NERVTAG和SAGE的另一位成员，在最初的“病毒”阶段走在了前面，而埃德蒙斯则在“变异”阶段跟进，尤其是所谓的英国或肯特变异株，即“关注变异株”（VOC）B.1.1.7。他在为伦敦卫生与热带医学院传染病数学建模中心撰写的一份联合报告中（该中心“新冠-19”工作组提供意见）表示，存在“一个现实的


VOC B.1.1.7与非VOC病毒相比与死亡风险增加相关的可能性。恐惧，恐惧，恐惧，接种疫苗，恐惧，恐惧，恐惧，接种疫苗。Rosemary Frei揭露，该论文的几乎所有作者以及建模中心“Covid-19”工作组的成员都从比尔和梅琳达·盖茨基金会和/或相关的盖茨资助的Wellcome Trust获得资金。该论文由电子期刊medRxiv发表，该期刊只发表未经同行评审的论文，而该期刊由由Facebook的Mark Zuckerberg和他的老婆领导的组织成立。世界真小。Frei发现，Edmunds是流行病防范创新联盟（CEPI）科学咨询委员会成员，CEPI由比尔和梅琳达·盖茨基金会、Klaus Schwab的达沃斯世界经济论坛和大药厂巨头Wellcome成立。根据其网站，CEPI于2017年在达沃斯“启动，旨在开发疫苗以防止未来的流行病”。“我们的使命是加速针对新兴传染病的疫苗开发，并在疫情期间使人们能够公平地获得这些疫苗。”他们是多么好心的人啊。Rosemary Frei揭露，英国公共卫生署（PHE）主管Susan Hopkins是其机构关于“新变种”的未经同行评审报告的作者。Hopkins是伦敦帝国学院传染病学教授，该学院每年从比尔和梅琳达·盖茨基金会获得数千万美元的资助。由盖茨资助的建模灾难Neil Ferguson也合著英国公共卫生署报告，他曾在2020年12月谈到B.1.1.7“英国变种”的潜在危险，该变种由盖茨资助的建模师John Edmunds推广。当我谈到“Covid疫苗”时，“新变种”将暴露其本质——胡说八道。

## 联系，联系

所有这些人和建模师都痴迷于封锁，或者换句话说，他们要求邪教所要求的。Edmunds在2021年1月表示，过早解除封锁将是一场灾难，他们必须“给比老年人广泛得多、得多、得多的人接种疫苗”。Rosemary Frei指出，Edmunds的妻子是Jeanne Pimena，其LinkedIn个人资料将其描述为葛兰素史克（GSK）流行病学主管，并且她持有该公司股份。SAGE联合主席兼政府首席科学顾问Patrick Vallance是GSK的前高管，并在该公司持有价值60万英镑的递延股票奖金。GSK与比尔·盖茨有严重的业务联系，并正在与mRNA“疫苗”公司CureVac合作，为Edmunds谈论的新变种制造“疫苗”。GSK正在与药厂巨头赛诺菲（Sanofi）计划研发一种“Covid疫苗”。傀儡首相鲍里斯·约翰逊在2021年春天宣布，多达600万剂疫苗将在英格兰东北部巴纳德城堡的GSK设施生产。巴纳德城堡人口仅6000人，约翰逊助理多米尼克·卡明斯在2020年4月曾因违反封锁规定而臭名昭著地造访该地，他说他开车去那里“是为了测试他的视力”，然后才开回伦敦。卡明斯最好还是去测试一下他的诚信——反正也用不了多久。当时GSK设施与他的访问无关，虽然我相信Patrick Vallance很乐意安排介绍并奉上茶和饼干。冷酷的变态盖茨又通过与大药厂公司合作从疫苗中赚了一笔财富，并对疫苗带来的惊人利润赞不绝口——据他对一位采访者说，回报率超过20比1。盖茨还在2019年12月推文发文，似乎预知了即将发生的事情：“我们的基金会接下来做什么？我特别兴奋明年可能对全球健康最佳投资之一意味着什么：疫苗。”

建模师约翰·埃德蒙兹和所有这些人一样，是疫苗的大力推广者。他是伦敦卫生与热带医学院流行病学与人口健康学院院长，该学院主要由比尔和梅琳达·盖茨基金会以及由盖茨建立和资助的GAVI疫苗联盟资助，GAVI是盖茨为给全世界接种疫苗而设的工具。无国界医生组织曾将GAVI描述为“更多是为了支持制药行业推广新产品的愿望，而非寻找对抗贫困疾病最有效和可持续的手段”。但这正是变态盖茨创建它的原因。约翰·埃德蒙兹在一段视频中表示，伦敦卫生与热带医学院参与疫苗开发的方方面面，包括大规模临床试验。他声称数学建模可以证明疫苗能保护个人和社会。据我所知，这属于“垃圾进，垃圾出”。埃德蒙兹是英国疫苗网络成员，弗格森和政府最主要的“Covid”顾问、面色阴沉、眼神幽暗的克里斯·惠蒂也是成员。英国疫苗网络表示，其工作旨在“支持政府识别并筛选针对最具前景的疫苗和疫苗技术的定向投资机会，以帮助应对具有流行病潜力的传染病，并解决与英国更广泛疫苗基础设施相关的结构性问题”。弗格森是帝国学院疫苗影响建模联盟的代理主任，该联盟获得比尔和梅琳达·盖茨基金会以及由盖茨创建的GAVI“疫苗联盟”资助。有人奇怪为什么这些家伙把疫苗视为解决所有问题的答案吗？弗格森热切支持GAVI在贫穷国家大规模为儿童接种疫苗的运动。你会期望像盖茨这样不断谈论需要减少人口的人，会想要资助疫苗来让更多人活下来。我确信这就是他这么做的原因。约翰·埃德蒙兹伦敦卫生与热带医学院（LSHTM）设有一个疫苗制造创新中心，负责研发、测试和商业化疫苗。Rosemary Frei写道：

该疫苗中心还开展诸如应对“疫苗犹豫”等附属活动。后者包括疫苗信心项目。该项目的宗旨包括“为早期响应和公众参与提供分析和指导，以确保对疫苗和免疫的持续信心”。疫苗信心项目的主任是LSHTM教授海迪·拉森。十多年来，她一直在研究如何应对疫苗犹豫。

## 约翰·埃德蒙兹和尼尔·弗格森这类有着那些关系和财务纽带的家伙，他妈的怎么能为政府建模“病毒”病例和死亡预测，尤其是以一种正好给他们的金主如盖茨他们想要的东西的方式？这很疯狂，但这就是你在全世界能发现的情况。

## “Covid”并不危险，哎呀，等等，它是危险的

在弗格森的噩梦场景促使“军靴”约翰逊将英国纳入中国式封锁以拯救我们免受致命“病毒”侵害的几天前，英国政府网站gov.uk在关于“高后果传染病（HCID）”的官方政府指导页面上，报道的内容与弗格森截然不同。它关于“Covid-19”这样说：

截至2020年3月19日，COVID-19在英国不再被视为高后果传染病（HCID）[我加粗强调]。2020年1月，四国公共卫生HCID小组提出临时建议，将COVID-19列为HCID。这是基于对英国HCID标准的考虑，依据是疫情早期可获得的关于病毒和疾病的信息。

现在，随着对COVID-19了解得更多，英国公共卫生机构已根据英国HCID标准审查了关于COVID-19的最新信息。他们确定，若干特征现已发生变化；特别是，关于死亡率（总体较低）的更多信息现已可得，并且临床意识现已提高，且一种特异性和灵敏度均高的实验室检测可用，其可用性仍在持续增加。危险病原体咨询委员会（ACDP）也认为，COVID-19不应再被列为HCID。

政府因降低风险等级而暴露后不久，又将其升级，每个人都重新从同一本邪教赞美诗本上唱起了歌。弗格森和他的盖茨克隆们表示，封锁和限制必须持续，直到开发出由盖茨资助的疫苗。盖茨也说了同样的话，因为弗格森和他的同类正在重复盖茨的剧本，也就是邪教的剧本。“压平曲线”变成了一场持续的噩梦，即不间断的封锁，中间穿插着严格的限制，旨在摧毁独立收入，与保护健康毫无关系，而邪教对健康根本不屑一顾。既然弗格森受疫苗狂热分子盖茨掌控，而盖茨从疫苗中赚取了巨额财富，他为什么不推动疫苗“解决方案”呢？




当费格森（Ferguson）在伦敦帝国学院（Imperial College）领导由比尔及梅琳达·盖茨基金会（Gates Foundation）和GAVI资助的疫苗影响建模联盟（Vaccine Impact Modelling Consortium）时——GAVI是盖茨创建的‘疫苗联盟’，作为他个人的疫苗推广运作？为了加剧费格森的‘模型’所帮助制造的人道灾难，他后来被曝出在自己家中与已婚女友安东妮娅·施塔茨（Antonia Staats）发生性关系，违反了他自己的封锁规定，而她当时正与丈夫和孩子住在另一个地点。施塔茨是一名‘气候’活动家，也是由索罗斯（Soros）资助的阿瓦兹（Avaaz）组织的高级运动人士，我连她说草是绿色的都不会相信。费格森因这种虚伪行为于2020年5月不得不辞去政府顾问职务，但在一段安静时期后，他又回到了荒谬的媒体口中，谈论更多封锁和疫苗推广的必要性。伦敦帝国学院的其他政府顾问‘科学家’在他缺席期间守住了阵地，并表示封锁可能会无限期持续，直到找到疫苗。邪教的剧本正由受雇的唱诗班演唱。我说，当‘疫苗’到来时，没有打算回到‘正常’，因为‘疫苗’是一个非常不同的议程的一部分，我将在Human 2.0中讨论。邪教为什么要让世界回到正常状态，而永久摧毁那种正常状态才是所发生之事的全部要点呢？居家监禁、通过封锁关闭企业和学校、（非）社交距离和口罩，全都遵循了费格森的幻想模型。再次正如我所预言的（这些人太可预测了），当‘疫苗’到来时，我们被告知居家监禁、封锁、（非）社交距离和口罩仍将不得不继续。我将在下一章讨论口罩，因为它们至关重要。

## '大流行病'在哪里？

对数据进行任何稍微深入的评估都揭示了真正发生的事情。由邪教资助和控制的组织中仍然有真诚的人在工作，涉及的人数如此之多。热内维芙·布里安（Genevieve Briand）的情况也是如此，她是约翰斯·霍普金斯大学（Johns Hopkins University）应用经济学硕士课程的助理项目主任。她使用美国疾病控制与预防中心（CDC）的官方数据，分析了‘新冠’（Covid-19）对2020年2月初至9月初美国所有原因死亡的影响。她发现，所谓‘新冠’（Covid）相关死亡超过了心脏病死亡，她觉得这很奇怪，因为心脏病一直是死亡的最大原因。当她注意到2020年所有非‘新冠’（Covid）死亡突然下降时，她的研究变得更加重要：‘这一趋势与以往所有年份观察到的模式完全相反……其他原因导致的死亡总减少量几乎正好等于新冠死亡的增加量。’就所发生的事情而言，这简直是彻底定论，以至于约翰斯·霍普金斯大学以该文章‘被用于支持关于大流行影响的虚假和危险的不准确信息’为由将其删除。不——因为它根据官方CDC数据揭露了骗局，而当这些数据于2021年1月公布时，这得到了证实。在这里，我们可以看到人们死于心脏病发作、癌症、车祸和枪伤——任何事情——死亡证明上都写有‘新冠’（Covid-19），还有那些仅根据‘症状’被诊断的人，甚至没有使用一种根本不检测‘病毒’的检测呈阳性。顺便说一句，我对枪伤可不是在开玩笑。科罗拉多州大县（Grand County, Colorado）验尸官布伦达·博克（Brenda Bock）透露，两名枪击受害者在之前30天内检测出‘病毒’阳性，因此被归类为‘新冠死亡’。博克说：‘这两个人检测出新冠阳性，但那不是导致他们死亡的原因。枪伤才是导致他们死亡的原因。’她说，当州政府将枪击受害者列为死于‘病毒’时，她的调查甚至还没有完成。‘新冠’（Covid-19）的死亡和病例数据完全是个笑话，但媒体、政客和所谓的医学‘专家’却像鹦鹉一样重复它们。官方邪教叙事是本镇唯一的演出。

热内维芙·布里安发现，与往年相比，2020年所有原因的死亡并不异常，一本西班牙杂志也发表了关于西班牙的相同数据，西班牙曾一度是‘新冠’（Covid）宣传热点。《发现健康》（Discovery Salud）杂志是一本健康与医学杂志，引用政府数据显示，2020年西班牙死亡人数比2019年少了17,000人，比2018年少了26,000多人。在考虑年龄分布的情况下，英格兰和威尔士的年龄标准化死亡率在2020年显著低于1970年代、80年代和90年代，并且是自2000年以来仅第九高。‘大流行病’在哪里？

在‘新冠’（Covid）死亡中，尸检和解剖几乎消失了，理由是‘病毒感染’的体液对进行尸检的人构成风险。著名德国病理学家和法医医生克劳斯·普舍尔（Klaus Püschel）驳斥了这一观点，他说他和他的员工到那时已经对‘新冠’（Covid）患者进行了150例尸检，完全没有问题。他说，有必要进行尸检以了解为什么一些‘新冠’（Covid）患者会出现血栓，而不是严重的呼吸道感染。毕竟，这种‘病毒’被称为SARS或‘严重急性呼吸综合征’。我在2020年春天就强调了这一现象，并引用了纽约重症监护室医生卡梅伦·凯尔-西德尔（Cameron Kyle-Sidell）的话，他发布了一段很快被删除的YouTube视频，称他们被告知要准备治疗一种名为‘新冠’（Covid-19）的传染病，但他们面对的并非如此。相反，他将最严重患者的肺部状况比作飞机在30,000英尺高空客舱失压时的情况，或者有人被扔到珠穆朗玛峰顶部却没有氧气或适应性。我从未说过这不是发生在少数所谓‘新冠’（Covid）患者身上的事情——我要说的是，这不是由一个幻影‘传染性病毒’引起的。的确，凯尔-西德尔说，‘新冠’（Covid-19）并不是他们被告知即将到来的那种疾病。‘我们正在运行一个不真实的医学范式，’他说，并且他认为他们正在治疗错误的疾病：‘这些人正在缓慢地被剥夺氧气。’患者在恐惧和压力状态下摘下氧气面罩，而他们的脸色发青，濒临死亡。他们看起来不像死于肺炎的患者。当他们的病毒根本不存在，并且有些人身上存在他们不希望被揭露的另一种状况时，你就能明白他们为什么不想要尸检了。我在此补充一点，2020年毫米波5G系统正在全球迅速推广，而现在更是如此，因为他们从卫星向地球发射5G。在5G范围内的60吉赫兹频率会与氧分子相互作用，阻止人们吸入足够的氧气以进入血液。他们正在学校和医院安装5G。世界并没有疯狂或其他什么。正如我在The Answer中详细说明的那样，5G会对肺部和血液造成重大变化，这些后果被标记为‘新冠’（Covid-19），其所谓症状可能由5G和其他电磁频率引起，因为细胞对辐射中毒做出反应。

## '新冠死亡'骗局

明尼苏达州州参议员兼医生斯科特·詹森（Dr Scott Jensen）揭露了‘新冠’（Covid）医疗保险对医院的付款激励以及死亡证明操纵。他说，美国卫生部（US Department of Health）给他发送了一份七页的文件，‘指导’他如何填写死亡证明，这以前从未发生过。文件说，他不需要对‘新冠’（Covid-19）进行实验室检测就可以将其写在死亡证明上，这让他震惊，因为死亡证明本应是关于事实的。詹森描述说，医生们被‘鼓励’，如果不是‘施压’，要在他们认为可能或‘推定’的情况下做出‘新冠’（Covid-19）的诊断。不需要阳性检测——反正这也无关紧要。他说，医生们被告知根据症状诊断‘新冠’（Covid），而这些症状与感冒、过敏、其他呼吸道问题，当然还有在‘新冠’（Covid）时期‘消失’的流感相同。普通的鼻塞就足以得到可怕的判决。安大略省（Ontario）当局规定，养老院中一名居民出现长名单中的一种症状，就必须导致整个养老院隔离。像詹森这样的其他勇敢医生也提出了同样的观点，即关于死亡数据操纵，以及其他原因导致的死亡在下降，而‘新冠死亡’（Covid-19 deaths）却以相同的速度上升，原因是重新诊断。他们的视频在YouTube上很少能存活很久，这是由于首席执行官苏珊·沃伊西基（Susan Wojcicki）及其在Google的上司所提供的支持邪教的算法。数据篡改如此明显


无处不在，以至于连官员都在不经意间透露，或干脆直言不讳。英国首席科学顾问帕特里克·瓦兰斯（Patrick Vallance）曾有一次表示，死亡证明上的‘Covid’并不意味着‘Covid’是死亡原因（那它他妈的为什么要写在那里？）我们还难得看到一位BBC记者说出真话，她说：“有人可能在四月成功治愈Covid出院，然后六月被公交车撞死……这个人在英格兰仍会被计为Covid死亡。”然而BBC和世界其他媒体仍在重复病例和死亡数据，仿佛它们是真实的。伊利诺伊州公共卫生部主任恩戈齐·埃齐克（Ngozi Ezike）博士揭露了这一欺骗，而她的上司想必吓得屁股发紧：

如果你在临终关怀机构，医生说你只剩几周寿命，然后被发现感染了Covid，那会被计为Covid死亡。[可能有]明确的替代死因，但它仍被列为Covid死亡。所以所有被列为Covid死亡的人，并不意味着那是死亡原因，而只是他们在死亡时感染了Covid。

是的，一种从未被证明存在的‘Covid病毒’，却用一种根本不检测‘病毒’的测试来检测。在2020年春季这场大流行骗局的最初阶段，开始将几乎所有事情都指定为‘Covid’死亡，这一做法一直持续至今。有一天晚上，我在餐厅里听着隔壁桌一家人大声交谈，他们困惑地讨论，一位没有‘Covid’症状、死于长期健康问题的亲戚，怎么可能被诊断为死于‘病毒’。我能理解他们的困惑。如果他们读这本书，就会知道为什么这场医疗欺诈在全世界范围内被实施。

## 媒体真相震撼

媒体一直忽视死亡证明欺诈的证据，直到一位专栏作家亲眼目睹后终于站出来说话。贝尔·穆尼（Bel Mooney）是英国一位资深全国报纸记者，目前为《每日邮报》工作。她2021年2月19日的文章刊登了这样的标题：“我爸爸泰德通过了三次Covid检测，死于慢性疾病，却被官方列为英国12万名病毒受害者之一，而且远非孤例……那么还有多少人？”她讲述，她99岁的父亲在一家疗养院，患有长期的慢性阻塞性肺疾病和血管性痴呆。也许吧，但他仍然足够清醒，从一开始就告诉她没有‘病毒’，并出于这个原因拒绝了‘疫苗’。鉴于他长期的健康问题，他的死并不意外，穆尼说，她震惊地发现‘Covid-19’被宣布为他死亡证明上的死亡原因。她说，对于一个长期有健康问题、在疗养院两次检测‘病毒’呈阴性的人来说，这是一个‘离奇且不可接受的谎言’。这个故事也让我震惊，但并非因为她说了什么。我已经指出死亡证明操纵长达十个月。这证实了，一位专职全职记者只有在事情直接影响到她自己时才意识到这正在发生，而且她也不知道，她父亲检测呈阳性还是阴性都无关紧要，因为测试根本不检测‘病毒’。她之前在哪里？她说她不相信‘阴谋论’，而她肯定不知道，‘阴谋论’和‘阴谋论者’这些词是CIA在20世纪60年代广泛传播的，目的是诋毁那些不肯接受肯尼迪遇刺荒谬官方说法的人。一概说‘我不相信阴谋论’总是很离奇。仅凭这个词的字典定义，就意味着世界正在阴谋中淹没。她父亲刚刚受到‘Covid’阴谋的影响，她说的话就更加愚蠢了。她还以为‘Covid-19’为什么会出现在死于其他原因的人的死亡证明上呢？

公平地说，一旦她从亲身经历中看到了正在发生的事情，她就不再避讳措辞。2月9日早上，疗养院打电话给穆尼，告知她父亲在睡梦中去世。当她询问官方死亡原因时，得到的答复是‘Covid-19’。穆尼对此提出质疑，但被告知痴呆楼层曾有Covid死亡病例（由一种不检测‘病毒’的测试确认），所以他们认为‘合理推断’。“但是医生，”穆尼理直气壮地抗议道，“推断不是诊断。”她说她不责怪那位非常体面且富有同情心的医生——“他只是在做他的工作”。抱歉，但这是胡说八道。他根本没有在做他的工作。他在死亡证明上填写虚假死亡原因，这是一项刑事犯罪，他应该为此受到追究，全世界做过同样事的数百万医生也是如此。他们没有在做自己的工作，他们只是在服从命令，而在新的纽伦堡审判中，这种借口和第一次一样，都不能成立。穆尼的医生是奉命“推断”（假定），但“只是服从命令”并不能改变他的行为。医生的工作是服务于病人和真理，而不是服从命令，但他们在全世界都这么做了，并在使‘Covid’骗局成为可能方面发挥了核心作用，给人类带来了所有灾难性的后果。他们应该感到羞耻，并必须为自己的行为负责。穆尼说，当她通过电话登记父亲死亡时，登记员告诉她，有很多像她这样的案例，‘死者’并未检测出‘Covid’阳性，却仍被记录为死亡原因，这让她的不安更加严重。测试可能无关紧要，但参与其中的人在他们的层面上认为这很重要，这显示出对准确诊断的冷漠漠视。施加这种压力的来自国家‘健康’金字塔的顶端，而金字塔顶端又服从世界卫生组织，世界卫生组织又服从盖茨和邪教。穆尼说，登记员同意这必然会扭曲国家数据，并补充道：“最奇怪的是，每个冬天我们都会记录无数流感死亡病例，而这个冬天一个也没有。一个也没有！”她问登记员是否认为流感死亡被误诊并与‘Covid’死亡归为一类。回答是一个“困惑的肯定”。穆尼说，殡仪馆主管对与‘Covid’毫无关系的‘Covid’死亡也说了同样的话。他们已经数不清有多少家庭因此感到不安，不同国家的其他殡仪公司也有过同样的经历。穆尼写道：

电视新闻每晚强加给我们的挥舞尸布和痛苦的惊人特写，使民众困惑和恐惧，从而热切地遵守封锁令。我们被邀请去“拯救NHS”并为陌生人哀悼——那些震撼人心的死亡数字背后的现实中的亲人。公众怎么会想象我现在所担心的，即Covid-19死亡统计数据的编制方式可能会让数字看起来比实际更大呢？

哦，稍微一点——比如100%。

## 算算账

穆尼问，一个国家为什么会想通过错误地证明死亡来歪曲其死亡数据？到底发生了什么？好吧，如果你不相信阴谋，你永远找不到答案，而答案就是这是一个阴谋。然而，她将她所发现的描述为一场“国家丑闻”。实际上，这是一场全球丑闻，无处不在。这个阴谋的支柱都在按下按钮之前就已就位，使用Drosten PCR方案和高放大倍数来产生病例，并更改死亡证明以确保虚幻的‘Covid’死亡。穆尼指出，通常需要两名医生来证明死亡，其中一名必须了解患者，而规则在2020年春季被更改，允许一名医生完成此事。在同一时期，“Covid死亡”被规定为死亡证明上写有Covid-19的所有病例，即使没有阳性测试或任何症状。穆尼问道：“在30,851名（截至1月15日）疗养院居民死亡中，死亡证明上写有Covid-19（占迄今所有死亡的32.4%），有多少是基于推断，就像我父亲那样？这对我们的国民心理造成了什么影响？”全部是对第一个问题的回答，它在巨大的规模上摧毁并瓦解了国民心理，实际上是全球心理。在英国，病例和死亡数据由公共卫生英格兰（PHE）和国家统计局（ONS）等机构编制。穆尼强调了一项疯狂的政策：如果在阳性检测后28天内发生任何原因导致的死亡，就将其计为“Covid-19”（使用一种不检测“病毒”的测试），她还指出ONS统计数据反映的是“涉及Covid”或“死于Covid”的死亡，这在实践中意味着任何


死亡证明中提及‘Covid-19’的病例。她描述了这场欺诈的后果：

大多数人会接受他们被灌输的叙事，因此这里和欧洲的恐慌政府目睹了极权中国实施的严厉措施，便纷纷实施封锁。关于Covid死亡的头条新闻如同丧钟，预示着末日将降临到我们所有人身上。恐惧在空荡的街道上游荡。政客们机械重复着‘零Covid’这一坦率地说荒谬的目标，关闭了经济，而大多数英国人同意封锁是必要的，（作为一名爱国英国人，这让我惊讶不已）甚至想要更多限制。

为了什么？死亡证明上的谎言？别管生命被毁、自杀、学校关闭、不平等加剧、抑郁、医院治疗取消、癌症患者煎熬的等待、贫困、经济毁灭、孤独、家人被迫分离等等了。封锁直接导致了多少生命的丧失？

她说，我们可以加入全国性的震惊和恐怖合唱，对达到120,000死亡人数表示震惊，这个数字肯定从一开始就被严重扭曲了，但以这些‘死亡数据’为理由证明封锁的人力成本又如何呢？《英国医学杂志》曾报道，仅因虐待性头部受伤被送往大奥蒙德街医院的儿童病例增加了1,493%，还有封锁对家庭的影响：

一切中最令人震惊的或许是，家人被迫分离——并且出于政府的任意决定，服从了最不合理、不断变化的规则——因为他们相信了统计数据。他们屈服于恐惧，而他那一代人在为自由而战的战争中摒弃了恐惧。爸爸（愿他安息）会生气的。我也是。

另一个需要关注的主题是，在冬季所有原因导致的死亡增多时，他们关注‘Covid’死亡；而在夏季，当英国肺部基金会表示呼吸道疾病下降80%时，他们却大肆渲染‘病例’。无论如何，对人口实施法西斯主义始终是答案。

## 21世纪的纳粹优生学

养老院里的老人与家人隔离了一个又一个孤独的月份，无法与亲人和孙辈接触，后者被禁止探望他们。我们被告知，封锁法西斯主义是为了‘保护弱势群体’比如老年人。与此同时，不复苏（DNR）医嘱被放入他们的病历，因此如果他们需要复苏，就不予施行，‘Covid-19’会被写在他们的死亡证明上。老人并没有被‘保护’，他们正在被清剿——说白了就是被谋杀。DNR医嘱也被下达给残疾人和有学习困难或心理问题的年轻人。英国护理质量委员会（卫生和社会保健部下属的非部门公共机构）发现，34%的医疗和社会护理工作者被迫在不让患者或其家人参与决定的情况下，为患有残疾和学习困难的‘Covid’患者签署‘不尝试心肺复苏’医嘱。英国法官裁定，一名患有痴呆症的老年妇女应当接受DNA操纵的‘Covid疫苗’，违背其儿子的意愿；一名有严重学习困难的男子也应当接种疫苗，尽管其家人反对。别管很多人已经死了。在法西斯独裁国家，司法机关总是支持医生和政府。他们不敢做别的事。一段可怕的视频被发布，显示洛杉矶警察的法西斯警员强行给尖叫着说自己不想要的特殊需要女性注射‘Covid’疫苗。同样的法西斯分子被看到给一家养老院里睡觉的老妇人注射疫苗。这直接出自纳粹手册。希特勒的纳粹在德国及其占领地区对精神病患者和身体残疾人实施了大规模谋杀，该计划被称为Aktion T4，或简称T4。受萨巴蒂安控制的希特勒及其怪诞的疯子们出于杀死他们认为无用和不必要的人的目的而行动。帝国遗传和先天性疾病科学登记委员会登记了医生认定有‘缺陷’的婴儿的出生。仅到1941年，就有超过5,000名儿童被国家谋杀，据估计，Aktion T4中被杀害的无辜者总数在275,000到300,000之间。父母被告知他们的孩子被送去接受‘特殊治疗’后再也没有回来。看到当今关于新灭绝营计划的说法被驳斥，而80年前背后的同一势力恰恰就做了这件事，这真是相当可悲。玛格丽特·桑格是一个邪教特工，她利用‘节育’来美化她的优生学计划。她创立的组织如今成为了计划生育协会。桑格提出，‘整个劣生人口应当有隔离或绝育的选择’。这些人包括癫痫患者、‘弱智者’和妓女。桑格反对慈善，因为它延续了‘人类废物’。她揭示了邪教的心态，如果有人认为灭绝营是‘阴谋论’，他们的天真令人感动，但也愚蠢得惊人。

如果你不相信医生能对患者漠不关心，那么值得考虑的是，医生和医务人员同意在病历上加上政府下达的DNR医嘱，在需要复苏时却什么都不做。我不知道你在你家怎么称呼这样的人。在我家，他们就是约瑟夫·门格勒医学院的纳粹。全世界有惊人的数量老人死于封锁的影响、抑郁、缺乏治疗，‘疫苗’（后文详述）以及失去活下去的意志。在制造的大流行初期，常见的做法是将老人从病床上移走，转送到疗养院。这一决定导致这些疗养院里大量老人因缺乏治疗而被大规模清剿——并非‘Covid’。疗养院内部人士透露，一旦‘Covid’时代开始，医生就不再上门治疗病人，他们恳求抗生素等药物，但这些药物往往迟迟未到。最臭名昭著的例子是由纽约州长安德鲁·库莫下令的，他是一个愚蠢的CNN主持人的兄弟，令人惊讶的是，他因处理‘Covid危机’而获得了由那些荒谬的‘觉醒者’颁发的艾美奖。这有多荒谬，在2021年2月可见一斑，当时司法部和FBI开始调查，数千名纽约老人在被从医院出院以给‘Covid’患者腾出床位后，在疗养院死亡，以及库莫及其员工如何掩盖这些事实。这件事发生在一个再好不过的精神病患者身上，活该。即便如此，仍有一种‘Covid’的旋转。报道称，数千名在医院检测‘Covid’阳性的老人被转送到疗养院，既死于‘Covid’又将其传染给他人。不——他们住院是因为生病，而且他们使用的检测并非检测‘病毒’这一事实无关紧要。他们常常患有老年人生命终末期普遍存在的呼吸道疾病。他们被转出医院意味着治疗停止，许多人随后死亡。

## 他们老了。谁在乎？

我几十年来在书中揭露了邪教清剿世界老人的计划，甚至在某个时间点引入他们所谓的‘demise pill’，在某个年龄每个人都要服用并依法离开这里。2021年3月，西班牙在荷兰、比利时、卢森堡和加拿大之后，在通往‘demise pill’的道路上合法化了安乐死和协助自杀。在‘Covid’时代，许多‘养老院’对老人的待遇是一种耻辱。有很多很多有爱心的员工——我认识一些。然而，关于对老人及其家人冷酷对待的故事却多如牛毛。当家人来接走因隔离而被慢慢杀死的亲人时，警察被叫来了。他们变成了国家的囚犯。在疯狂、法西斯的加拿大安大略省，‘Covid’骗局开始后，疗养院居民不得离开自己的房间。英国员工甚至把老人从家人正在与他们交谈的窗边推走。来自英格兰西北部斯托克波特的奥丽安娜·克里苏洛为她80岁患有帕金森病和痴呆症的父亲送去了一些东西，她想透过一楼窗户向他挥手。她被告知这是‘非法的’。当她还是去了的时候，他们在大白天拉上了窗帘。奥丽安娜说：

这简直难以置信。我无法理解养老院员工——那些拿钱照顾人的人——怎么变得如此不近人情。他们的行为不人道且残忍。这简直令人难以置信。




她说得对，这也并非孤例。在如此缺乏关爱的境况中结束生命，何其悲哀。英国注册护士妮基·米伦（Nicky Millen），一位从事护理工作40年的老派护士，表示当她刚开始职业生涯时，护理是基于尊严、选择、同情和共情的。现在她说，‘对我重要的东西都已经付诸东流。’她对人们在没有亲人陪伴的情况下死去，并且通过iPad告别感到震惊。妮基描述了一位89岁的焦虑老妇人抚摸她的脸，并问她‘吃多少对乙酰氨基酚才能了结我’。在见不到家人的情况下，生活已不再值得活下去。妮基说，因为允许那位老妇人抚摸她的脸并拥抱她，她在病房工作人员和病人面前感到被羞辱。‘Covid’骗局所带来的非人化正是这样浮出水面的。妮基在疗养院工作，那里的病人告诉她他们被当作囚犯关押。一位对她说：‘我想活到我死去。’‘我曾有一位女士哭泣，因为她没见过她的曾孙。’妮基是富有同情心的老派护士，却遇上了变态的新常态。她还说自己曾在一个没有‘Covid’病人的‘Covid’病房工作。犹太作家沙伊·赫尔德（Shai Held）于2020年3月撰写了一篇文章，标题为‘对老年人惊人而冷酷的残忍’。他描述的事情从封锁的最初几天就开始发生。他说，‘老年人’被视为一个群体，而不是独特的个体（这是‘觉醒’派的做法）。沙伊·赫尔德说：

> 注意那种过于熟悉的非人化修辞是如何运作的：‘老年人’被聚集在一起成为一张张面目模糊的群体，所有人都被视为罪犯，从而实际上活该承受大流行病将施加于他们的痛苦。老年人是拥有独特面孔和声音的个体，每个人都有希望和梦想、记忆和遗憾、友谊和婚姻、失去的爱情和持续的爱情，这一事实已完全丧失。

‘老年人’已成为另一个被非人化的群体，对他们什么都可以做，对许多人来说，这导致了对他们的权利和生命的冷漠漠视。赫尔德所说的独特面孔，旨在被口罩抹去，直到每个人都成为面目模糊群体的一部分。

## 'War-zone' hospitals myth

'战区'医院的神话

医疗专业人员一次又一次地告诉我实际情况，以及媒体所说的‘像战区一样不堪重负’的医院实际上几乎是空的。医疗内部人士的口诀是：请不要使用我的名字，否则我的职业生涯就完了。世界各地的公民记者潜入医院拍摄证据，揭露‘战区’的谎言。这些医院确实大多是空的，病房和手术室都关闭了。2020年第一次封锁期间，我在怀特岛（Isle of Wight）家乡遇到一名医院工作人员，他说该岛唯一的医院从未如此安静。封锁是由变态者以防止医院不堪重负为由证明其合理性的。就在该岛医院几乎空无一人之际，军队来到这里提供额外病床。这一切都是宣传，旨在煽动恐惧，以确保人们服从法西斯主义，就像从未使用过的拥有数千张床位的临时医院（即‘南丁格尔’医院）和由犯罪的英国政府开设的从未使用过的简易停尸房一样。一名帮助安装那些归属于军队的额外岛屿病床的人说，这些病床从未被使用过，医院也是空的。医生和护士‘站在那里聊天或玩手机，走下来看我们在做什么’。没有口罩，也没有社交距离。他指责那家无用的地方岛屿报纸《郡报》（County Press）‘在煽动恐惧，仿佛我们的医院不堪重负，而我们只有一家医院，本该如此’。他描述救护车停在那里，车组人员在外面的躺椅上坐着。当他兄弟叫救护车时，他被告知有两小时的积压，他称之为‘胡说八道’。岛上一位老妇人摔倒了‘情况很糟糕’，但一位打电话叫救护车的人被告知情况不够紧急。救护车站在运转不足，而人们却能听到警笛大作的救护车穿过街道。住在车站附近的人一旦意识到发生了什么，就会跟踪救护车离开，警笛大作地在市区绕圈，然后不停车地返回。这一切都是为了增加恐惧程度，‘呼吸机短缺危机’也是如此，这场危机花费了数千万用于匆忙生产的从未使用过的呼吸机。

同意以这种方式被用于恐惧宣传的救护车车组人员，或许会在镜子中看到自己。我祝他们好运。医院空无一人，是取消非‘Covid’疾病的治疗和诊断，并将相关人员判处死刑的显而易见的后果。人们死于家中，因未被诊断和未得到治疗的癌症、心脏病和其他危及生命的疾病，只为让空荡荡的医院来应对一场并未发生的‘大流行病’。

## Death of the innocent

无辜者的死亡

‘战区’一直在裁减护理人员，甚至在可能的地方裁减医生。他们没有工作可做。封锁以拯救生命和保护弱势群体为由证明其合理性，但实际上他们正在通过DNR医嘱杀害这些弱势群体，并阻止空荡荡的医院‘不堪重负’。在英国，‘待在家里以拯救NHS’的口号无处不在，全世界都在推销同样的故事，而这一切都是谎言。2020年4月，加利福尼亚州贝克斯菲尔德加速紧急护理中心的两位医生丹·埃里克森（Dan Erickson）和阿汀·马西希（Artin Massihi）举行新闻发布会，称加利福尼亚州的重症监护室‘基本上是空的’，医院正在关闭楼层、不治疗病人并裁减医生。加利福尼亚州的医疗系统以最低容量运行，‘因为我们没有病人量，所以正在裁减医生’。他们说，患有心脏病和癌症等疾病的人因为害怕‘Covid-19’而不来医院。他们的视频在达到五百万次观看量后，被苏珊·沃伊西奇（Susan Wojcicki）的邪教所有的YouTube删除了。佛罗里达州州长罗恩·德桑蒂斯（Ron DeSantis）拒绝了其他州的严厉封锁，并因此成为攻击目标，他说在2020年3月，每位美国州长都得到了模型，声称他们将在几天内用完医院床位。那永远不会发生，‘模型制定者’也知道这一点。系统各个层面都存在欺骗。紧急儿童手术被取消，包括骨折修复和癌症活检。儿科顾问埃里克·尼科尔斯（Eric Nicholls）说，‘这显然令人担忧，我们需要尽快恢复正常运营并增加容量’。掌权的变态者则不太关心，因为他们就是变态者。紧急护理和诊断的取消在世界各地都在发生，由于这些冷酷无情的疯子在制定‘健康’政策，有多少儿童和其他人因此丧生？这个数字一定是天文数字。伦敦国王学院癌症与全球健康教授理查德·沙利文（Richard Sullivan）说，人们害怕‘Covid’胜过害怕癌症，恐惧宣传活动如此成功。‘失去的生命年份将非常剧烈’，沙利文说，将有‘大量可避免的死亡’。英国癌症研究组织政策执行主任莎拉·乌尔诺（Sarah Woolnough）说，全科医生对疑似癌症患者的紧急转诊下降了75%。沙利文说，‘许多服务不得不倒退——我们看到选择性癌症手术数量大幅下降’。全球封锁导致的死亡人数‘绝对惊人’，纽约邮报报道数据证实‘封锁结束的生命比拯救的更多’：

急诊室就诊人数急剧下降，致命心脏病发作增加，因为患者没有得到及时治疗。癌症筛查的人数大幅减少。社交隔离导致痴呆症和阿尔茨海默病的过度死亡。

研究人员预测，社会和经济动荡将导致数以万计的‘绝望死亡’，源于药物过量、酗酒和自杀。随着失业率飙升，心理健康和药物滥用治疗项目中断，报告的焦虑、抑郁和自杀念头水平急剧上升，酒精销售和致命药物过量也是如此。

护士和其他工作人员在‘战区’手头空闲，这时TikTok舞蹈视频开始在互联网上出现，医护人员在空荡荡的病房和走廊里跳舞，而人们在家中死于本应在医院得到治疗的原因。

## Mentions in dispatches

通报中提及

一位勇敢且坚守真相的内部人士是路易丝·汉普顿（Louise Hampton），她是英国NHS的一名呼叫处理员，制作了一段病毒式传播的互联网视频，称自己在‘大流行’期间‘什么都没干’。





这被称作‘一派胡言’。她说‘Covid-19’不过是重新包装的流感，当然她因此丢了工作。现在，在医学界和无数其他行业，说出真相就会遭遇这种下场。Louise在‘战区’般的急诊科内部拍摄，以证明那些科室是空的，我的意思是空无一人。主流媒体本可以做同样的事，揭露整个阴谋的真相。他们没有，这将是他们永恒的耻辱。并非大多数‘记者’似乎能够表现出羞耻感，他们像对待精神病患者一样，盲目重复那些不加质疑的内容。那些因严重健康问题而入院的少数人被独自撇下等死，不允许任何亲人探视，原因是‘Covid’规定，其中包括孩子们在没有父母陪伴安慰的情况下离世，而策划这一切的邪恶势力毫不在意。对他们来说，这全都是好玩的把戏。一名苏格兰NHS员工护士于2021年春天公开辞职，说道：‘我再也无法成为政府谎言和腐败的一部分。’她说医院‘不满员，病床不满员，病床已被关闭，病房已被关闭’。在‘Covid’期间，医院从未繁忙过。这位员工护士说，悲剧的是苏格兰政府领导人尼古拉·斯特金在电视上说要拯救医院和NHS——‘但病床是空的’和‘我们没见过流感，我们每年都会见到流感’。她写信给政府，并与她的工会Unison交谈（工会已被邪教渗透且无用，但没有任何改变。她许多同事害怕如果发声就会丢工作，尽管他们本想如此。她说护理人员因整天戴口罩而受到影响，‘每班次戴口罩都让我头痛欲裂’）。NHS是法西斯暴政的一部分，必须被拆解，以便我们能重新开始，由人类掌权。（具有讽刺意味的是，当2021年春/夏官方‘Covid’病例下降，且许多其他病症同时需要治疗时，据报道医院再次变得繁忙，这与假疫苗推广同期。）

我将在稍后详细介绍‘Covid疫苗’骗局，但这也是我在此强调的对人类生命令人作呕的漠视的又一指标。这些操纵DNA的混合物不符合‘疫苗’的定义，此前从未在人类身上使用过，仅因临床试验未完成而获得紧急批准，并继续将不知情的公众用作实验对象。结果是，一名负责‘疫苗’程序的NHS高级护士称之为‘种族灭绝’。她说‘疫苗’不是‘疫苗’。它们未被证明安全，药公司关于其有效性的说法是‘诗意的夸张’。她将正在发生的事情描述为‘一场可怕的人类毁灭行为’。护士说，管理层实施了一项政策，即在人们‘接种疫苗’前不提供患者信息传单(PIL)，尽管医疗专业人员据规程应当这样做。患者还应被告知他们正在参与一项正在进行的临床试验。她对正在发生的事情提出的质疑，导致她被排除在会议之外，并在其他会议中遭到嘲笑。她说有人告诉她‘小心行事……否则我就会变得多余’。这位出于对职业生涯的恐惧而匿名发言的护士说，她问她的NHS经理，为什么他/她乐于参与对接种‘疫苗’者的种族灭绝。回答是，每个人都必须尽自己的职责，并‘忍耐、闭嘴、把它做完’。政府‘对NHS管理层施加重压’，而管理层显然也在对员工施加重压。全球‘医学’等级制度的运作方式就是这样，它始于邪教及其世界卫生组织。

她讲述了一个医生的故事，这医生接种了辉瑞疫苗，但被问及时对里面的成分一无所知。这位医生从未阅读过相关文献。我们必须停止将医生视为智力巨人，因为其中许多人在道德和医学上都是矮子。这位医生甚至不知道‘疫苗’未获完全批准，或者其临床试验仍在进行。然而，他们正在询问患者是否介意参与研究目的的后续跟踪——是的，正在进行的临床试验。护士说，这位医生的无知并非罕见，她曾与一位医院顾问交谈，这位顾问接种了疫苗，却对背景或‘临床试验’未完成一无所知。护士和药剂师也表现出了同样的无知。

‘我的NHS同事们已经抛弃了他们的照护责任，违反了他们的行为准则——希波克拉底誓言——并通过宣传像大多数英国公众一样被洗脑……’她说她无法招募到一位NHS同事、医生、护士或药剂师与她一起站出来发声。她的工会拒绝提供帮助。她说，如果种族灭绝的真相大白，她将毫不犹豫在纽伦堡式审判中对那些本可以影响结果却未这样做的掌权者提供证词。

## 一切为了什么？

为了将这番荒唐话放在合适的位置来看，假设‘病毒’确实存在，并且我们完全疯狂地接受官方操纵的病例和死亡数据是准确的。即便如此，斯坦福大学流行病学家约翰·伊奥安尼迪斯博士在世界卫生组织网站上发表的一项研究得出的平均感染致死率为……0.23%！伊奥安尼迪斯说：‘如果能从全球所有地点均等抽样，中位感染致死率甚至可能远低于我分析中观察到的0.23%。’对于70岁以下的健康人群，这一数字为……0.05%！这与邪教控制的世界卫生组织在骗局初期声称的3.4%形成对比，当时需要制造最大恐惧。2021年4月的一项更新后的斯坦福研究将‘感染’致死率定为仅0.15%。另一支由梅根·奥德里斯科尔和亨里克·萨尔热领导的科学家团队研究了45个国家的数据，并在《自然》杂志网站上发表了他们的研究结果。对于儿童和年轻人，这一数字小到几乎可以忽略不计，尽管当局在为儿童引入操纵DNA的‘疫苗’时会炒作对年轻人的危险。奥德里斯科尔研究得出的平均感染致死率为：出生至4岁儿童0.003；5至14岁0.001；15至19岁0.003；64岁以下仍仅为0.456。声称儿童必须‘接种疫苗’以保护他们免受‘Covid’侵害是一个明显的谎言，因此必定还有另一个原因，而且确实如此。此外，‘Covid’死亡的平均年龄与人们普遍死亡的平均年龄相仿。英国的平均死亡年龄约为男性80岁，女性83岁。所谓‘Covid’死亡的平均年龄在82至83岁之间。加州医生丹·埃里克森和阿汀·马西希在4月份的媒体发布会上表示，数百万人死亡的预测模型‘严重不准确’。他们提供了详细数据，显示加州人死于‘Covid’的概率为0.03，这是基于检测呈阳性的人数（使用一种并非检测‘病毒’的测试）。埃里克森说，纽约州（不仅是纽约市）死于‘Covid’的概率为0.1%，西班牙为0.05%，西班牙曾是‘Covid-19’歇斯底里的中心之一。斯坦福研究以0.23%和0.15%的致死率估计支持了医生的数据。这些数字与我对零的估计有多接近？世界卫生组织在骗局初期声称的死亡率数字高出约15倍。加州医生表示，封锁及其造成的经济毁灭没有任何理由。他们所学到的关于隔离的一切都是：隔离病人，而不是健康人。他们从未见过这种情况，这在医学上毫无意义。

鉴于这一切，世界各国政府和医疗系统为何会说数十亿人必须居家监禁；失去生计；在许多情况下失去理智、健康和生命；强迫人们佩戴对健康和心理有害的口罩；将人际互动甚至家庭互动定为刑事犯罪；禁止旅行；关闭餐馆、酒吧、观看现场体育比赛、音乐会、剧院以及任何涉及人类团聚和交流的活动；并关闭学校，使儿童与朋友隔绝，导致许多人在绝望和失望中自杀？加州医生表示，封锁的后果包括儿童虐待、伴侣虐待、酗酒、抑郁以及他们每天目睹的其他影响。如果不是像比尔·盖茨这样近乎不可想象极端的精神病态的精神病患者，谁会对整个人类做出这样的事？我们必须面对我们正在应对的现实，并走出



denial. 法西斯主义和暴政之所以成为可能，仅仅是因为目标人口屈服于法西斯主义和暴政并默许它们。人类历史的全部都证明了这一点。大多数人天真地、毫不置疑地相信了关于“致命病毒”的说法，温顺而软弱地屈服于居家监禁。那些不相信的人——至少不完全相信——也仍然出于不这样做的后果而屈服。对于那些不屈服的人，则施加了苛刻的罚款，由变态为变态进行的残暴警察执法，以及那些软弱无能的人的谴责，他们代表着那个同样将他们置于枪口之下的力量谴责“反击者”。“可悲”这个词都不足以形容。英国头脑简单的“卫生大臣”马特·汉考克警告说，任何向边境官员撒谎称从“热点”国家名单返回的人都可能面临长达十年的监禁，这比种族加重攻击、乱伦以及试图与13岁以下儿童发生性关系的刑罚还要重。汉考克是个疯子，但他在一个由“邪教”主导的连锁反应中拥有国家机器的支持，英国“疫苗部长”纳迪姆·扎哈维也是如此，他是超级“邪教”秘密社团“勒塞尔”（Le Cercle）的知名成员，该社团曾出现在我早先的书中。“邪教”对政府和医疗体系强加其意志；政府和医疗体系对企业和警察强加其意志；企业对员工强加其意志，员工再对顾客强加；警察对民众强加“邪教”的意志，并在创造一个法西斯控制世界方面发挥着关键作用，他们的子孙后代将不得不终生生活在其中。这是一个强加与默许的等级金字塔，是的，确实，是一种临床上的疯狂。

Does anyone bright enough to read this book have to ask what the answer is? I think not, but I will reveal it anyway in the fewest of syllables: Tell the psychos and their moronic lackeys to fuck off and let’s get on with our lives. We are many – They are few.

## 第七章

### 对你思想的战争

> 人们相信某些事情，是因为他们被条件反射地训练去相信它们
> 阿道司·赫胥黎，《美丽新世界》

我将“新冠”骗局描述为“心理战行动”（Psyop），这在每一种意义上、每一个层面上都是正确的，符合该术语的定义，即心理战。将“新冠大流行”分解为基础主题，这就是对人类个体和集体心理的心理战。

整个人类信仰体系（涉及你所能想象的每个主题）也是如此。赫胥黎关于人们相信他们被条件反射地训练去相信的东西这一观点是正确的，而这源于他们一生中反复重复的同一谎言。这些谎言从政府、企业、媒体和无穷无尽的“专家”那里喷涌而出，告诉你“邪教”想让你相信什么，而且他们自己也常常相信（尽管远非总是如此）。“专家”们因获得“声望”显赫的工作和头衔而得到奖励，并作为感知编程的代理人，定期接触媒体。“邪教”必须控制叙事——控制信息——否则他们就会失去对至关重要、关键的、没有它他们就无法获胜的公众现实认知的控制。今天这种控制的基础是互联网，由国防高级研究计划署（DARPA）使其成为可能，DARPA是五角大楼极其阴险的技术部门。互联网是军事技术的产物。DARPA公开吹嘘建立了互联网，这是一个长期项目，旨在套住全球人口的思想。几十年来我一直说，计划是将信息控制到如此极端的程度，以最终没有人会看到或听到“邪教”不批准的任何东西。自“新冠”骗局开始以来，我们正以残酷的审查逼近那个终点，而就我而言，这始于20世纪90年代的书籍和演讲场合。我不得不在1995年创办自己的出版公司，正是因为即使在那时也没有其他人愿意出版我的书。我想他们至今还在运行。

### “邪教”互联网

为了完全控制信息，他们需要互联网，其中预编程的算法可以搜寻“不洁”内容进行删除，甚至在最初就阻止其发布。“邪教”必须拆解印刷和非互联网广播媒体，以确保信息转移到名为“网络”（Web）的适当名称——这是“邪教”网络的关键表达。我们已经看到传统媒体日益迅速的消亡，以及少数跨国公司对剩余媒体的控制。主流中的独立新闻业已经死亡，而自2020年转折以来，这一点从未如此明显。“邪教”希望所有通过互联网传播的信息都能在全球范围内受到审查，并随时可以拔掉插头。封锁和强制隔离意味着人与人之间的沟通已通过电子方式进行，不再通过面对面的谈话和讨论。出于这个原因，“邪教”变态者将酒吧、餐馆、体育、场所和一般聚会地点作为目标。这一切都非偶然，其目的是阻止人们以任何形式的隐私或人数聚集，同时能够追踪和监控所有互联网通信并在必要时加以屏蔽。即使是个人之间的私人消息也已被这些法西斯分子审查，他们控制着“邪教”前台，如Facebook、Twitter、Google和YouTube，这些平台表面上由萨巴蒂安“安插者”运营，背后则由更高层级的萨巴蒂安“安插者”操控。Facebook、Google、Amazon及其同类是通过DARPA和CIA技术部门In-Q-Tel直接或间接提供资金无忧的注入而种子资助并支持其存在的。“邪教”玩的是长线游戏，并为像“新冠”这样的重大行动做了非常周密的准备。Amazon是心理战的另一个前沿，几乎控制着全球图书销售市场，并且越来越多地控制着出版业。Amazon无限的资金已经删除了大量独立出版商，以夺取全球主导权，从而决定哪些书可以销售和流通，哪些不能。朝着这个方向的举措已经在发生。Amazon的领军人物杰夫·贝索斯是劳伦斯·普雷斯顿·吉斯的孙子，后者曾与DARPA的前身ARPA合作。Amazon与CIA和五角大楼有重大联系。我长期描述的计划是这样的：

- 1. 使用军事技术建立互联网。
- 2. 将互联网宣传为一个人们可以无审查地自由交流的地方，并允许这种情况发生，直到互联网成为人类社会中心且不可逆转的支柱。如果互联网从一开始就受到高度审查，许多人会拒绝它。
- 3. 资助和操纵大型公司的诞生，以控制你互联网上的信息流通，并利用关于车库里极客的掩护故事来解释它们是如何诞生的。给他们无限资金快速扩张，多年无需盈利，而需要收支平衡的非“邪教”公司无法竞争。你知道在这种情况下，你的Google、YouTube、Facebook和Amazon将通过粉碎或收购竞争对手来获得近乎垄断的地位。
- 4. 允许互联网和通信平台上的言论自由，以吸引人们加入，直到互联网成为人类社会中心且不可逆转的支柱，而你的通信公司已达到近乎垄断统治的阶段。
- 5. 然后基于“你还能去哪里？”的理由，释放你早已策划的审查狂潮，并继续扩大，直到不再有“邪教”不希望其人类目标看到的任何东西。

该过程的时机安排是为了配合“新冠”骗局，以确保尽可能大机会控制叙事，而他们知道必须不惜一切代价这样做。毕竟，他们即将释放一个并不真正存在的“致命病毒”。如果你在信息和观点自由流动的环境中这样做，你就会在……



在你还没来得及说出 Gates 是个精神病患者之前就泼了水。网络已经就绪，通过该网络，由邪教创建并拥有的世界卫生组织可以指令‘新冠’叙事和应对政策，并受邪教拥有的互联网通信巨头和主流媒体奴性支持，而那些讲述不同故事的人则被审查。Google、YouTube、Facebook 和 Twitter 公开宣布他们会这么做。我们还能对像 Facebook 这样的邪教运营机构期待什么？其前高管已证实，该平台旨在使其比香烟更具成瘾性，并冷酷地操纵其用户的情绪，在人与人、群体与群体之间制造分裂，搅乱年轻人的头脑？如果扎克伯格余生都不因危害人类罪（尤其是针对年轻人的罪行）而入狱，那将是对正义的公然践踏。不过没关系，因果报应最终会追上他，Sergey Brin 和 Larry Page 在 Google 也是如此，连同其 CEO Sundar Pichai，他们操纵 Google 搜索结果以推广邪教叙事并隐藏反对声音。把相同关键词输入 Google 和 DuckDuckGo 等其他搜索引擎，你就会看到结果有多么不同。Wikipedia 是另一个极度偏见的‘百科全书’，它将内容歪向邪教议程。YouTube 在视频页面上链接到 Wikipedia 关于‘新冠’和‘气候变化’的版本，而这些页面上的领域专家会提供不同意见（即使这在 Wojcicki 的审查下也越来越少见）。进入这个‘新冠’让他们闭嘴的网络中，还必须加上政府媒体审查者，抱歉，‘监管机构’，例如英国的 Ofcom，它对英国广播商施加了暴政式限制，其效果是禁止我永远出镜。仅仅为了就我关于‘新冠’的证据和观点与我辩论，就意味着要打破 Ofcom 及其 CEO 职业政府官僚 Melanie Dawes 的法西斯式强制。没胆量的英国广播商一想到法西斯的 Ofcom 就颤抖。

## ‘新冠’背后的精神病患者

‘新冠’灾难在各个方面和形式的原因，可以通过观察是谁在以如此协调的方式推动全球政策来看清。决策并非为了保护健康，而是为了针对心理学。指导和‘建议’政府政策的主导群体并非医疗专业人员。他们是心理学家和行为科学家。每个主要国家都有这种现象的自己的版本，我将以英国为例来展示其运作方式。在许多方面，英国版本以英国境内在其他国家运作的巨大行为操纵网络的形式影响着更广阔的世界。该网络涉及私营公司、政府、情报和军队。内阁办公室是政府‘新冠’心理战的中心，并与‘创新慈善机构’ Nesta 共同部分拥有行为洞察团队（BIT），该团队声称独立于政府，但显然并非如此。BIT 成立于 2010 年，其工作是操纵民众的心理，使其顺从政府要求，以及更多。它也被称为‘助推单位’，这个名称受到两位极端锡安主义者 Cass Sunstein 和 Richard Thaler 2009 年著作《助推：改善关于健康、财富和幸福的决定》的启发。这本书，如同行为洞察团队一样，寻求‘助推’行为（即操纵它），以使公众遵循适合当权者（邪教）的行动和感知模式。Sunstein 在这方面非常熟练，以至于他向世界卫生组织和英国行为洞察团队提供建议，并曾担任奥巴马政府白宫信息与监管事务办公室管理员。拜登任命他进入国土安全部——又一个加入其中的极端锡安主义者，负责监督新的移民法，这是邪教想要控制的另一项极端政策。Sunstein 急于沉默任何揭露阴谋论的人，并合著了一份 2008 年关于该主题的报告，报告中提出了禁止‘阴谋论’或对传播此类理论的人征收‘某种税收，无论是财务上的还是其他形式’的建议。我想，精神科医生的椅子是不在考虑范围内的？

Sunstein 的伙伴 Richard Thaler，是英国行为洞察团队的‘学术附属成员’，是‘行为经济学’的倡导者，该学科被定义为研究‘心理、认知、情感、文化和社会因素对个人和机构决策的影响’。研究这些影响，以便将其操纵成你想要的样子。行为经济学发展中的其他知名人物是极端锡安主义者 Daniel Kahneman 和 Robert J. Shiller，他们与 Thaler 一起，因在该领域的工作而获得了诺贝尔经济学奖。行为洞察团队在英国政府核心运作，并通过与包括哈佛大学、牛津大学、剑桥大学、伦敦大学学院（UCL）和宾夕法尼亚大学在内的几所大学的合作，在全球范围内扩张。他们声称已‘培训’（重新框架）了 20,000 名公务员，并在数十个国家开展了 750 多个项目，涉及 400 项随机对照试验，作为思想重塑者 Common Purpose 的另一个版本。BIT 从其纽约办公室出发，与美国和加拿大各地的城市及其机构以及其他合作伙伴合作——这是一家部分由英国政府内阁办公室拥有的公司。由总统邪教仆从奥巴马签署的一项行政命令于 2015 年成立了美国社会与行为科学团队。它们存在的原因都相同，那就是直接洗脑民众，并通过洗脑那些处于权威地位的人。

## ‘新冠’心理游戏

英国思想控制网络的另一个主要方面是‘独立’[笑话]行为流行病洞察小组（SPI-B），它‘提供行为科学建议，旨在预测并帮助人们遵守医学或流行病学专家推荐的干预措施’。这意味着操纵公众的认知和行为，去做政府告诉他们的任何事。这令人作呕，如果他们真的希望公众‘安全’，这帮人都应该被关起来。根据政府网站，SPI-B 由‘行为科学家、健康和社会心理学家、人类学家和历史学家’组成，并向由 Whitty-Vallance 领导的紧急情况科学咨询小组（SAGE）提供建议，SAGE 反过来就‘科学’（并非如此）和‘新冠’政策向政府提供建议。当政客们说他们受‘科学’指导时，他们谈论的正是每个国家中的这帮乌合之众，而这种‘科学’由行为操纵者主导，旨在通过公众顺从来强制执行政府法西斯主义。行为洞察团队由心理学家 David Solomon Halpern 领导，他是伦敦国王学院的客座教授，并与一个国家和全球范围内的其他民用和军事组织网络相连，因为邪教正朝着通过其‘融合学说’将它们在每个国家融合为一个法西斯整体的目标迈进。行为操纵网络涉及，但不限于，外交部；国家安全委员会；政府通信总部（GCHQ）；MI5；MI6；内阁办公室驻地的媒体监测单位；以及快速反应单位，该单位‘监测数字趋势以发现新出现的问题，包括错误信息和虚假信息，并确定最佳回应方式’。

还有英国军队的第77旅，它像臭名昭著的以色列军队8200部队一样，通过冒充公众成员来操纵互联网上的信息和讨论，以推广叙事并诋毁挑战者。在这里，我们看到军队试图操纵国内舆论，而政府中的纳粹对此毫不介意。保守党议员 Tobias Ellwood 是封锁和通过‘疫苗护照’进行控制的倡导者，他是第77旅的中校预备役军官，该旅与军事行动 jHub 相连，jHub 是国防部和战略司令部的‘创新中心’。jHub 还与民用国家医疗服务体系（NHS）合作，对民众进行‘症状追踪’。NHS 是这一思想控制网络的关键部分，并于 2020 年 12 月制作了一份文件，向员工解释如何对不同群体和年龄段的人使用心理操纵，以让他们接种操纵 DNA 的‘新冠疫苗’



旨在累积重写人类基因。该文件名为“优化疫苗推广——所有消息、文件和“通信”的广义意义上的注意事项与禁忌”，由英格兰国家医疗服务体系（NHS England）和英格兰国家医疗服务体系改进行为改变单位（NHS Improvement Behaviour Change Unit）与公共健康英格兰（Public Health England）和沃里克商学院（Warwick Business School）合作发布。我听到关于“拯救NHS”和“保护NHS”的口号，而我们需要的是废除NHS并重新开始。当前版本过于腐败，过于反人类，并且完全被邪教操作人员及其资产所妥协。英国政府广播媒体审查机构Ofcom将接入这个网络——BBC凭借其巨大的Ofcom影响力也将如此——以控制公众所见所闻并左右大众认知。纽伦堡审判必须包括所有这些组织的人员。

## 恐惧因子

“‘新冠’骗局导致了与英国内阁办公室相连的联合生物安全中心（JBC）的成立，该中心官方描述为提供‘关于大流行病的专家建议’，利用其独立[所有邪教行动都是‘独立的’]分析功能，对感染爆发提供实时分析，以识别和应对Covid-19的爆发。另一项职责是就政府应对感染激增提供建议——‘例如在感染水平上升的当地地区关闭学校或工作场所’。换句话说，就是推行邪教议程。联合生物安全中心模仿联合恐怖主义分析中心，后者分析情报以设定‘恐怖主义威胁级别’，这里你再次看到了民事与军事行动和情报的融合，这导致军事情报制作关于‘疫苗犹豫’及其如何应对的文件。国内民事事务和意见不应是军事的职责。联合生物安全中心由汤姆·赫德（Tom Hurd）领导，他是来自“根深蒂固”的赫德家族的安全与反恐办公室总干事。他的父亲是前外交大臣道格拉斯·赫德。汤姆·赫德与鲍里斯·约翰逊一同就读于精英伊顿公学和牛津大学，多么巧合。拥有荒谬计算机建模师尼尔·弗格森的帝国学院将与这个巨大的网络相连，而该网络本身又将与其他主要和不那么主要国家的类似设置互联。与这个邪教网络相比，无论是鲍里斯·约翰逊、唐纳德·特朗普还是乔·拜登等政客，都只是‘遵循科学’的配角。心理学家网络从一开始就参与‘新冠’事件，旨在制造对‘病毒’的最大恐惧，以确保人口服从。一个名为SPI-B的政府行为科学小组于2020年3月制作了一份文件，供主要政府科学咨询小组SAGE讨论。该文件标题为‘增加遵守社交距离措施的选项’，并在标题为‘说服’的部分中说了以下内容：

- 仍有相当数量的人感觉自身受到的威胁不够严重；这可能是因为他们所在人口群体的死亡率较低让他们感到安心，尽管担忧程度可能在上升。研究发现，对风险的良好理解与在香港采取COVID-19社交距离措施呈正相关。

- 需要在自满人群中提高其感知到的个人威胁水平，使用具有冲击力的评估来增加社交距离的情感信息选项。要有效，这还必须通过明确人们可以采取的行动来降低威胁，从而赋予人们权力。

- 对他人的责任：人们似乎对自身在将感染传播给他人中的作用缺乏足够的理解或责任感……关于行动的信息需要以保护自己和社区的积极方式来表述，并增强人们对其有效性的信心。

- 有些人会更倾向于听从遵守规则的劝说，有些人则基于对社区的责任感，还有些人则基于个人风险。

需要所有这些不同的方法。信息传递还需要考虑到不同人生活的现实。信息传递需要考虑到不同人的不同动机杠杆和情况。

SPI-B心理学家表示，这一切都可以通过使用媒体来增强个人威胁感来实现，其含义就是吓坏民众，包括儿童，让他们都做我们想要的事。难道没有发生吗？那些连屁都咬不出新闻来的“记者”（绝大多数）在为这个邪教-政府心理战服务、奴役他们自己的孩子和孙辈方面发挥了关键作用。他们如何能活得下去，我实在不明白。心理战几乎在每个电视和广播广告插播中，加上互联网和印刷媒体，不断进行政府“新冠”宣传，从而得以支撑，这些媒体不断灌输恐惧，而纳税人却为自己的洗脑买单。结果是人们被一个不存在的“病毒”或即使你相信存在的致死率极低的“病毒”吓坏了。人们戴着口罩（面部尿布）在街上和商店里走来走去，损害自己的健康和心理，而其他人则向警察举报那些不那么天真拒绝戴口罩的人，警察自己也戴着口罩出现。我曾有一位摄像师来我公寓，他对“新冠”如此恐惧，以至于戴着口罩进来，并拒绝与我握手，以免被感染。他患有——天真症——而想到他在主流媒体工作，既令人沮丧，也让他的行为完全可以解释。抓住如此多人思想并使他们冻结成服从的恐惧，是这些实际上是精神病患者的心理学家精心培养的。如果生活被毁，许多年轻人自杀，这表明我们的计划正在奏效。SPI-B随后转向对公众强制服从。“只要做好充分准备，就能实现快速改变”，它说。一些国家已经大规模引入强制性自我隔离，且没有重大公众骚乱的证据，英国大部分人口似乎支持更强制性的措施，64%的成年人表示他们会支持对伦敦实施封锁（注意那些旨在让人们相信公众舆论支持或反对手头任何主题的“民调”）。

SPI-B文件表示，为了使“积极防护措施”有效，应特别关注那些风险更高的人口群体。从奥威尔式语言翻译过来，这意味着让其余民众因为不保护“弱势群体”（如老年人）而感到内疚，而邪教及其机构正准备通过封锁、缺乏治疗和盖茨“疫苗”在工业规模上杀害这些老年人。精神病心理学家如此彻底地推销他们的内疚感，以至于洛杉矶县监督员希尔达·索利斯报告说，孩子们（保持距离）正在向父母和祖父母道歉，因为他们把“新冠”带回家并让他们生病。“……这些道歉只是亲人在独自死去时会听到的最后几句话之一，”她说。索利斯随后令人心碎地利用这场童年悲剧，告诉孩子们待在家里，“让你的亲人活下来”。想象一下，把这种可能终身的内疚感强加给一个与这件事毫无关系的孩子。这些人深受精神困扰，而幕后的心理学家则更甚。

## 不文明战争——分而治之

SPI-B的专业心智控制者希望媒体增强对他人的责任感（听话去做），并为这些行为推广“积极信息”，同时与之形成对比，引发不加质疑、服从的社区对任何有自己主见之人的“社会不赞同”。顺从的戈培尔式媒体再次照办。这是人类历史上世界各地专制政权使用的古老伎俩。你让目标人口来约束目标人口——按你的路线行事。SPI-B表示，这可以“在防止反社会行为或阻止不实施亲社会行为方面发挥重要作用”。在SPI-B的奥威尔式用语中，“反社会”指政府不赞同的任何行为。SPI-B建议称，“社会不赞同”应伴随清晰的信息传递和


推动强大的集体认同——因此政府和名人的口号是‘我们都在一起’。当然我们是。这些心灵医生对他们的目标如此轻蔑，以为某个一无所知的喜剧演员、演员或歌手告诉他们去做政府想要的事就足以赢得他们。我们已经看到英国喜剧演员莱尼·亨利、演员迈克尔·凯恩和歌手埃尔顿·约翰被拉出来为宣传人员服务，敦促人们接种DNA操纵的‘新冠’非‘疫苗’。亨利和其他黑人名人试图诱导不愿接种‘疫苗’的黑人社区服从政府意愿的角色，尤其令人作呕。一部操纵情绪的剧本和精心剪辑的视频，展示这些黑人‘名人’，这对黑人的智力是如此侮辱，那些出卖灵魂给法西斯政府议程的人还有自尊心吗？亨利说他听到了黑人‘合理的担忧和忧虑’，但人们必须‘相信事实’，而他们不接种‘疫苗’正是在这样做。他们必须包含对Black Lives Matter的例行提及，台词是……‘不要让新冠夺走更多黑人的生命——因为我们很重要’。我的天，这太可怜了。‘我知道疫苗是安全的，也知道它有什么作用。’怎么知道？‘我是个喜剧演员，我的剧本上这么写。’

SPI-B表示，社会不认同需要被仔细管理，以避免迫害、替罪羊和误导性批评，但他们知道他们的‘建议’将导致正好那样，媒体被特意用来煽动分而治之的敌意。那些像乖乖的小羊一样顺从的人受到赞扬，而那些看穿谎言海啸的人被称为‘新冠白痴’。清醒者因不顺从法西斯主义和强加的措施而被沉睡者辱骂，而清醒者知道这些措施旨在危害他们的健康、非人化他们，并撕裂人类社会的根基。我们已经看到那些爱窥探邻居的闲人和白痴举报邻居及其他人给戴口罩的警察，因为他们违反了‘新冠规则’，法西斯警察乐于发布链接和电话号码，以便这样做。该邪教如果没有顺从的警察和军队，或者顺从的、愿意扮演自己和子女奴隶角色的民众，就无法强加其意志。纳粹德国一位牧师的话今天如此贴切：

> 他们先是来抓社会主义者，我没有发声，因为我不是社会主义者。
> 然后他们来抓工会会员，我没有发声，因为我不是工会会员。
> 然后他们来抓犹太人，我没有发声，因为我不是犹太人。
> 然后他们来抓我，再也没有人能为我说话了。

那些不吸取历史教训的人注定要重蹈覆辙，而许多人正是这样。

## ‘新冠’规则：重塑心智

有了这个庞大的国家和全球心理操纵网络的背景，我们可以将‘新冠’规则置于一个清晰而险恶的视角中。忘记那些关于保护健康的说法吧。‘新冠’规则旨在拆解人类心智，摧毁人类精神，毁灭自尊，然后把汉普蒂·丹普蒂重新拼凑成一个卑躬屈膝、顺从的奴隶。通过封锁和保持社交距离造成的社会隔离对人类心理有毁灭性影响，心理变态者们很清楚这一点，这也是它们实施这些措施的真正原因。人类需要彼此接触、交流、亲密和触碰，否则他们最终会，而且是字面意义上，发疯。口罩，我将稍后详细论述，从根本上加剧了隔离的影响以及该邪教非人化和去个体化人口的议程。在明知——实际上是追求——这一结果的情况下这样做，正是邪恶的极致，参与其中的心理学家也是邪恶的极致。他们必须和所有其他邪教恶魔及其代理人一样，因规模难以想象的反人类罪受审。穿制服的变态者利用隔离来瓦解敌军和特工，使他们屈服和顺从，交出他们所知道的一切。这种技术被公认为一种酷刑，而酷刑无疑正是强加给人类人口的。

临床上精神失常的美国心理学家Harry Harlow因在20世纪50年代的隔离实验而闻名，他将小猴子与母亲分离，并将它们关在金属容器或‘绝望之坑’中数月之久。它们很快就开始出现精神痛苦和抑郁，这是任何白痴都能预料到的。Harlow将其他猴子关在钢舱里三个月、六个月或十二个月，剥夺它们与任何动物或人类接触。他说，六个月完全社会隔离的影响‘如此毁灭性和衰弱，以至于我们最初认为十二个月的隔离不会产生任何额外的递减’；但十二个月的隔离‘几乎在社会上摧毁了这些动物’。这就是该邪教及其变态者正在对你和你的孩子所做的事。即使是部分隔离的猴子，不允许与其他猴子建立关系，也会变得‘具有攻击性和敌意，不仅对别人，也对它们自己的身体’。我们在年轻人身上看到了封锁的后果。英国政府的变态者发起了一场公关活动，告诉人们即使在接种了‘新冠-19疫苗’后也不要互相拥抱，而我们被谎言告知这将允许回归‘正常生活’。一位政府消息人士告诉*《每日电讯报》*：‘大致意思是，你接种疫苗很棒，但如果你打算去探望家人并拥抱孙辈，你有可能会传染给你所爱的人。’该消息人士显然是在一家安全精神病院里说话。伯明翰大学炎症与老龄化研究所所长Janet Lord表示，父母和祖父母应该避免拥抱他们的孩子。嗯，Lord女士，我该怎么说呢？滚蛋。就这样。

### 毁掉孩子——父母在哪里？

观察封锁使人们被奴役和隔离后所发生的事情，自杀和自残在全球飙升，尤其是在被剥夺与朋友交往自由的年轻人中。一项针对英语国家49,000人的研究得出结论，近一半的年轻成年人面临精神健康障碍的临床风险。美国对1,000名目前在读高中和大学生的全国调查发现，5%的人报告在大流行期间尝试过自杀。美国CDC国家综合症监测计划从2020年1月1日至10月17日的数据显示，与2019年相比，12至17岁青少年的精神健康问题增加了31%。CDC报告称，美国总体上经历了自二战以来最大的预期寿命下降，2020年上半年下降了一年，原因是‘绝望死亡’——过量用药和自杀。封锁期间绝望死亡增加了20%以上，包括单年记录的最高致命过量用药人数——81,000人。网络成瘾是在家隔离的另一个后果，这降低了对体育活动的兴趣，因为孩子们陷入惰性，还有什么意义呢？儿童和年轻人正在失去希望，放弃生活，有时是字面意义上的。一名14岁男孩在马里兰州自杀，因为当他的学区没有重新开学时，他‘放弃了’；一名11岁男孩在Zoom课上开枪自杀；缅因州的一名青少年在经历了高中最后一年被打乱后，因‘大流行’的隔离而结束了生命。年仅九岁的儿童也结束了生命，所有这些故事在世界各地都在重演。职业生涯还未开始就被摧毁，这包括体育领域，有前途的年轻人无法参与。精神病心理学家的计划正在奏效。剑桥大学的研究人员发现，封锁对儿童的精神健康造成重大危害。他们的研究发表在《儿童疾病档案》上，跟踪了168名7至11岁的儿童。研究人员得出结论：

> 在英国封锁期间，儿童的抑郁症状相较于封锁前显著增加。这种影响的规模与继续实施封锁政策的不同要素（如完全或部分学校关闭）直接相关 ...


... 具体来说，我们观察到抑郁评分有统计学上显著的增加，效应量为中等至大。我们的研究结果强调，在规划应对全球大流行病的持续响应及其恢复过程中，需要将封锁对儿童心理健康的潜在影响纳入考虑。

当邪教的“精神心理学家”们得到他们想要的一切时，这绝无可能。英国皇家儿科与儿童健康学院已敦促家长留意儿童和年轻人中进食失调的迹象，此类病例增加了三到四倍。

专家称，‘大流行病’是上升的主要原因。你不说。学院表示，学校关闭期间与朋友隔离、考试取消、失去体育等课外活动、社交媒体使用增加，均是促成因素，此外还有对病毒的恐惧（又是那些“精神心理学家”）、家庭财务状况以及学生被迫隔离。医生表示，年轻人在被诊疗时病情已变得严重，‘Covid’规定减少了面对面咨询。受精神病者摧残的不仅是年轻人。像所有欺凌者和懦夫一样，邪教正在针对年轻人、老年人、体弱者和病弱者。一位名叫林·帕克的英国女士讲述了一个典型故事：2020年，她不被允许探望丈夫，而那是他生命最后十个半月（从3月20日到他12月19日去世），“正是他最需要我的时候”。这已经超出了犯罪范畴，进入了邪恶的领域。仅情绪对免疫系统的影响就巨大，全世界各年龄段因邪教要求、盖茨要求的封锁而死亡的人数也是如此。

## 隔离即酷刑

全球对数百万囚犯实行单独监禁的经验表明，很大比例的人会变得“活跃精神病和/或急性自杀倾向”。研究发现，社交隔离会引发“一种特定的精神综合征，其特征为幻觉；惊恐发作；明显的偏执；冲动控制减弱；对外部刺激过度敏感；以及思维、注意力和记忆力困难”。联合国特别报告员（调查员）胡安·门德斯表示，隔离是一种酷刑形式。研究表明，即使隔离结束后，囚犯也更难建立社交联系。我记得在一次封锁后与一名店员聊天，她告诉我，当她的小儿子再次见到另一个孩子时，他不知道该如何表现或该做什么。威斯康星州丹县Journey Mental Health Center紧急服务主任汉娜·弗拉纳根说：“我们今年才首次遇到Covid社交距离和隔离作为自杀促成因素的具体情况。”但对设计这些措施的人来说，这并不新鲜。他们正在得到想要的效果，因为人口正在被心理上拆解，以便以完全不同的方式重建。儿童和年轻人尤其被针对。当全面法西斯AI控制的技术官僚体系计划实施时，他们将成为成年人，并且正在被培养成顺从服从。与此同时，那些还记得生活过去是什么样子——以及新常态有多么法西斯——的老年人正在被“删除”。你将看到试图让年轻人反对老年人以支持这种老年种族灭绝的努力。汉娜·弗拉纳根说，她所在县自杀率的大幅上升证明社交隔离不仅有害，而且致命。研究表明，与他人隔离是自杀的主要风险因素之一，对女性更是如此。关于封锁可能为自杀创造“完美风暴”的警告被忽视了。毕竟，这就是封锁的原因之一。然而，自杀只是隔离后果中最极端的一种。还有许多其他后果。

威尔康奈尔医学院医疗政策助理教授Dr Dhruv Khullar在2016年《纽约时报》的一篇文章中（远在虚假的“大流行病”之前）表示：

一波新的研究表明，社交隔离对我们有害。社交联系较少的人睡眠模式紊乱、免疫系统改变、炎症增加且压力激素水平较高。一项最近的研究发现，隔离使心脏病风险增加29%，中风风险增加32%。另一项汇总了70项研究和340万人数据的分析发现，社交孤立的人在未来七年内死亡的风险高出30%，且这一影响在中年人群中最大。

孤独会加速老年人的认知功能下降，孤立的人过早死亡的可能性是社交互动更强的人的两倍。这些影响始于早年：社交孤立的儿童20年后的健康状况显著较差，即使在控制其他因素后也是如此。总而言之，孤独是早逝的重要风险因素，其重要性不亚于肥胖和吸烟。

仅凭那篇2016年的文章，就在2020年之前四年就证明了那些实施封锁、社交距离和隔离的人知道后果会是什么，而推动全球政策的专业心理学家更是如此。我们可以追溯得更早，到2000年和2003年，德国埃森大学医院的Dr Janine Gronewold和Professor Dirk M. Hermann开始了一项关于隔离对健康影响的重大研究。他们分析了4316名平均年龄为59岁的参与者的数据，这些人被招募进长期研究项目。他们发现，社交孤立的人发生心脏病发作、中风或其他重大心血管事件的可能性高出40%以上，死于任何原因的可能性高出近50%。考虑到封锁释放的金融末日，我们应该注意到，该研究发现心血管风险增加与缺乏财务支持之间存在关系。在排除其他因素后，社交孤立仍与心血管问题风险增加44%和死于任何原因的风险增加47%相关。缺乏财务支持与心血管健康事件风险增加30%相关。Gronewold博士表示，长期以来人们就知道感到孤独或缺乏与亲密朋友和家人的联系会影响身体健康，而该研究表明，拥有牢固的社交关系对心脏健康至关重要。Gronewold表示，他们尚不明白为什么社交孤立的人健康状况如此糟糕，但这显然是一个令人担忧的发现，尤其是在长期社交距离的这些时期。嗯，这可以从多个层面解释。你只需要找出人们感到孤独和思念分离之人的身体部位——就在胸部中央，他们在那里感到孤独的痛楚和思念之人的痛楚。“我的心为你而痛”……“我的心渴望有个伴。”

我将在《逃离湿基科》一章中更详细地解释这一点，但当你意识到身体就是心灵——它们是彼此的表达——时，心理状态决定身体状态的原因就变得清晰了。

美国心理学家Ranjit Powar早在2020年4月就开始强调封锁隔离的影响。她说，人类进化成了社会性动物，天生适合在互动群体中生活。与家人、朋友和同事隔离对大多数人来说可能是不稳定且创伤性的，并可能导致短期甚至长期的心理和身体健康问题。焦虑、攻击性、抑郁、健忘和幻觉水平升高是隔离可能产生的心理影响。“对于有潜在既往易感性的人来说，精神状况可能会被诱发，并在许多没有任何先决条件的人身上出现。”Powar表示，人际关系帮助我们应对压力，如果失去了这个宣泄压力的出口，结果可能是一个巨大的情感真空，对普通人来说很难处理。“仅仅几天的隔离就会导致焦虑和抑郁水平升高”——那么在撰写本文时，全球人口经历了18个月的这种情况，效果又会怎样呢？Powar说：“再加上媒体反复渲染可怕疾病的迫在眉睫的威胁，你就有了许多精神和身体痛苦的配方。”对于有房子和花园的人来说，很容易忘记数十亿人不得不在狭小拥挤的公寓里忍受封锁隔离，无处可去。这种心理和身体后果是不可想象的，而与疯狂和虐待人的伴侣和父母在一起，后果导致家庭暴力和儿童虐待以及酗酒大幅增加，因为人们试图关掉恐怖。Ranjit Powar说：

与家人一起待在狭小空间里对每个人来说都不是一片美好景象。对于挤在小单间房子里的大型低收入家庭来说，这可能极其压抑和令人幽闭恐惧。这里的孩子们并不幸运，没有足够多的桌游/电子游戏或书籍来让他们消磨时间。




再加上因食品和基本生活必需品资金耗尽而产生的深深不安。另一方面，有些人家庭关系失调，例如专横、虐待或酗酒的伴侣、兄弟姐妹或父母，这使得待在家成为一种煎熬。自杀和针对女性的身体虐待事件在全球范围内有所增加。焦虑和抑郁加剧也会影响人的免疫系统，使他们更容易生病。

想到Powar的文章发表于2020年4月11日。

## 六英尺幻想

社交（反社交）距离要求人们保持六英尺或两米的距离。英国政府顾问、来自新发和新兴呼吸道病毒威胁咨询组的Robert Dingwall在一次广播采访中表示，两米规则是“凭空捏造”的，并非基于科学。不，它不是基于医学科学，但也并非凭空而来。这个距离与心理学有关。六英尺/两米在许多国家被采用，我们被像罪犯Anthony Fauci及其同伙这样的人告知，它是基于科学的。许多学校无法重新开放，因为它们没有六英尺距离的空间。然后在2021年3月，在一年的六英尺“科学”之后，一项发表在《传染病杂志》上的研究涉及超过50万名学生和近10万名员工，为期16周，揭示了六英尺和三英尺之间“Covid”病例没有显著差异，Fauci改变了口风。现在三英尺是可以的。当没有“病毒”时，六英尺和三英寸没有区别，他们出于心理原因尽可能长时间地逃脱了六英尺的要求。我听到记者和其他人谈论封锁的“意外后果”。它们根本不是意外的；它们是为特定的人类控制结果而冷酷计算的，这就是为什么像盖茨这样的超级精神病态者如此强烈地呼吁它们。超级精神病态心理学家要求它们，精神病或无知、没骨气的政客们通过“遵循科学”跟随它们。但这根本不是科学。“科学”不是实际存在的东西；它只是人们被操纵去相信的东西。整个“Covid”灾难建立在思想控制之上。英国政府发布的三个词或三个陈述的咒语是一种众所周知的思想控制技术，因此我们有了“待在家里/保护NHS/拯救生命”、“保持警惕/控制病毒/拯救生命”和“手/脸/空间”。英国极端“Covid”规则最直言不讳的支持者之一是苏珊·米奇教授，她是英国共产党成员，不是医疗专业人员。米奇是伦敦大学学院行为改变中心的主任。她是一名行为心理学家，另一个肮脏富有的“马克思主义者”，赞扬中国的严苛封锁。她在牛津大学的同学中被称为“斯大林的保姆”，因为她的极端马克思主义。米奇是英国政府紧急情况科学咨询组（SAGE）和行为操纵团体的有影响力的成员，这些团体主导了“Covid”政策。她是世界卫生组织关于“Covid-19”和行为的顾问顾问。当封锁声称是关于健康时，她他妈的跟封锁有什么关系？一个来自负责改变公众行为的团体的行为心理学家，为什么想要封锁、人类隔离和强制戴口罩？这个问题真的需要答案吗？当人类再次夺回世界时，米奇绝对必须在纽伦堡法庭上为自己辩护，尤其是当你看到她要求强制戴口罩的后果时。这是米奇的经典：

> 让小学生戴口罩的好处是，无论这些年龄段发生多少程度的传播，这都有助于使这一做法正常化。年幼的孩子戴口罩可能更容易让他们的家人接受口罩。

仅凭这些话就应该判刑，当你思考其中对儿童的冷酷漠视，以及这对苏珊·米奇的心态和动机所传达的信息时。多么可爱的女士，她在那里所说的话概括了“Covid”恐怖背后精神病态者的心态。让我们将米奇所说的话与德国一项发表在researchsquare.com的全国性研究进行比较，该研究涉及25,000名学龄儿童和家长提交的17,854项健康投诉。研究人员发现，口罩在身体、心理和行为上都在伤害儿童，与戴口罩相关的24种健康问题。它们包括：气短（29.7%）；头晕（26.4%）；头痛增加（53%）；注意力难以集中（50%）；嗜睡或疲劳（37%）；以及不适（42%）。近三分之一的儿童比以前有更多睡眠问题，四分之一的儿童产生了新的恐惧。研究人员发现，68%的戴口罩儿童（平均每天遮住脸4.5小时）存在健康问题和其他损害。数百名参与者经历了呼吸加速、胸闷、虚弱和短期意识障碍。再次提醒大家米奇说过的话：

> 让小学生戴口罩的好处是，无论这些年龄段发生多少程度的传播，这都有助于使这一做法正常化。年幼的孩子戴口罩可能更容易让他们的家人接受口罩。

政府和心理学领域的精神病态者现在让儿童和年轻人——以及所有成年人——连续数小时戴口罩，而无知的老师则将精神病态者的意志强加于他们本应保护的年轻人身上。家长们在干什么？

## 培养皿里的实验鼠

一些学校已经在给学生佩戴带有微芯片的蜂鸣器，当他们和朋友“太近”时就会响起，就像对待实验鼠一样。多么贴切。对于邪教及其脑死亡的仆从来说，我们的孩子是实验鼠，正在被训练成终生不加质疑、被非人化的奴隶。儿童和年轻人正在被断奶并吓跑，远离最自然的人类本能，包括亲密和触碰。多年来，我在书中追踪到学校禁止学生拥抱问候，整个由邪教煽动的Me Too运动已经吓坏了男性和男孩，使他们不敢与女性朋友和同事轻松自然地互动，以至于许多男人尽量不与非伴侣的女性单独待在一个房间里。空头名人一如既往地通过其夸大其词，在促成这一切中扮演了他们的美德信号角色。每一个像哈维·韦恩斯坦这样的怪物，至少有几万个男人不会那样对待女性；但每个人都必须被贴上同样的标签，政策也必须为他们以及那个怪物而改变。我将在本章中多次使用“非人化”这个词，因为这是邪教所寻求的，而且正如我们将看到的，这非常深入。不要让他们骗你说社交距离计划有一天会结束。那不是本意。我们看到越来越多的政府和公司资助和生产可穿戴小工具来让人们保持距离，如果这只是短期的，他们不会这么做。一家由GCHQ（英国情报和军事监控总部）支持的科技初创公司，创造了一种社交距离腕传感器，当人们与他人太近时会发出警报。CIA也支持科技公司开发类似设备。可穿戴传感器由Tended开发，Tended是GCHQ支持的多家初创公司之一（参见CIA和DARPA）。该设备可以佩戴在手腕上或作为腰带上的标签，每当佩戴设备的人违反社交距离并接近自然人类接触时就会振动。该公司运气不错，它正在开发一种社交距离传感器，这时“Covid”骗局到来，立即提供了潜在的巨大市场。多么幸运。加拿大受邪教严重控制的安大略省政府正在投资250万美元用于可穿戴接触者追踪技术，该技术“将在用户可能在工作场所接触Covid-19时提醒用户，如果与他人在六英尺以内，将发出蜂鸣或振动”。背后的技术公司Facedrive Inc.成立于2016年，获得安大略省共同基金的资助，显然他们董事会里也有一位先知。这种人类监控和控制技术被称为TraceSCAN，将由人类赛博格在机场、工作场所、建筑工程、养老院和……学校等地佩戴。




我强调，学校里的儿童和年轻人是首要目标。如果你盯着学校，就会知道社会整体计划的是什么。学校一直是国家用来编程下一代奴隶，使其成为顺从的工蚁——或者当今的“Woker-ants”的地方；但在‘Covid’疯狂之中，学校已被转变为前所未有的规模的心智实验室。教师和校长与孩子们一样被编程——往往更甚。儿童通过步行车道、教室保持距离、错峰用餐、口罩以及蜂鸣器系统的推广，被隔绝于人际互动之外。学校现在在物理上被布置成给实验室大鼠准备的迷宫。阿拉斯加安克雷奇一所学校里的那些疯子，本应因虐待儿童而受到起诉，他们拿走了课桌，强迫孩子们戴着口罩，把椅子当作课桌，每天在垫子上跪五个小时（知道你的位置）。这如何影响‘病毒’，只有这些临床上疯狂的人才能告诉你，即便如此也是胡说八道。学校禁止了课间休息（互动）、美术课（创造力）和体育锻炼（让身心摆脱惯性运动）。所有幕后黑手都应该进监狱，或者更好，进精神病院。行为操纵者们都支持这种对学校的反乌托邦做法。苏珊·米奇教授，这位心灵医生兼英国共产党党员，说声称学校是安全的是错误的。必须通过‘保持距离’、口罩和通风（整天坐在寒冷中）来使其安全。我真想请这位女士来家里吃晚饭，选一个我知道自己会外出且数周不归的夜晚。反正她大概也来不了，因为她一定已经为自己预约了心理医生的所有时间段。

## 掩盖身份

我知道，像米奇这样的行为操纵者想要每个人都戴口罩，而口罩早已是美国臭名昭著的MKUltra等心智控制计划的特征，这对你来说一定很震惊，但事实就是这样。我们活着学着。从1996年一直到千禧年，我花了很多年时间，对大西洋两岸及其他地方的心智控制进行了详细研究。我遇到了大量心智控制幸存者，其中许多人曾在身心上被MKUltra囚禁。MK代表心智控制，但使用德语拼写，是为了向那些在二战末期通过“回形针行动”被美国当局（在梵蒂冈的帮助下）从德国转移到美国、继续其工作的纳粹致敬。其中许多人参与了NASA的创建，其中包括纳粹科学家兼党卫军军官维尔纳·冯·布劳恩，他从设计V-2火箭轰炸伦敦，转而设计为NASA登月计划的阿波罗飞船提供动力的土星五号火箭。我想我可能提到过，这个邪教没有国界。在“回形针行动”的逃亡者中，有纳粹集中营中的死亡天使约瑟夫·门格勒，他在那里对儿童进行心智和基因实验，常使用双胞胎，以一个作为对照双胞胎来衡量他的“工作”对另一个的影响。如果你想观察这个邪教心态在所有极端邪恶中的表现，那就去了解门格勒的生平。我遇到过许多在美国门格勒手下无情受苦的人，他在那里以“格林博士”的名字行医，并成为MKUltra编程和酷刑的中坚力量。他的地点之一是加利福尼亚州莫哈维沙漠地下的设施，称为中国湖海军武器站，几乎完全位于地表之下。我的《最大的秘密》、《矩阵的孩子》和《感知欺骗》详细介绍了MKUltra的背景。

最著名的MKUltra幸存者是美国人凯西·奥布赖恩。我于1996年在科罗拉多州的一次会议上第一次见到她和她已故的伴侣马克·菲利普斯。马克帮助她逃脱并解除编程，摆脱了数十年来在MKUltra的一个分支——被称为“帝王计划”的项目中的囚禁，该项目为富人和名人提供“性奴隶”，包括老乔治·布什、迪克·切尼和克林顿夫妇。阅读凯西和马克的书《美国的恍惚塑造》，如果你是初次接触这个话题，你会震惊到骨髓深处。我于1996年读了这本书，就在不久之前，伴随着我生活中惯有的同步性，我在会议上被分配到一个书桌，正好在她旁边。

MKUltra从未结束，尽管在1970年代曾被非常公开地曝光（仅曝光了一小部分），并以其他面目继续存在。我仍与凯西保持联系。她在2020年联系了我，当时许多国家已使口罩强制性，她想告诉我口罩是如何作为MKUltra编程的一部分被使用的。我已经观察“Covid规定”以及权威与公众之间的关系数月了。我看到那些我知道曾在MKUltra中用于个人的技术，正在被用于全球人口。我读过许多关于心智控制的书籍和手册，包括一本名为《安静战争的无声武器》的书，它在1980年代浮出水面，是一份关于如何大规模进行感知编程的指南。“无声武器”指的就是心智控制。我记得手册中的一句话，因为自‘Covid’骗局开始以来，政府、医疗当局和执法机构显然一直在对成年人口说话——或者更确切地说，是对着他们说话——仿佛他们是孩子。文档说：

> 如果一个人被电视广告商像对待十二岁孩子那样说话，那么，由于暗示性，他将以一定概率，以十二岁孩子那种不加批判的反应来回应或反应那个建议，并且当他在商店里经过该产品时，会冲动地掏出他的经济储备，把能量交出去购买该产品。

这就是为什么自这一切开始以来，权威一直像对待孩子一样对待成年人。

## 为什么迈克尔·杰克逊戴口罩？

‘Covid’叙事的每个方面都以心智控制为中心主题。凯西·奥布赖恩为davidicke.com撰写了一篇关于口罩与心智控制之间联系的文章。她的女儿凯利，我第一次在1990年代见到她，出生时凯西仍被囚禁在MKUltra中。凯利从两岁起就被迫作为编程的一部分戴口罩，目的是去人性化她，针对她的个性感，并减少她大脑和身体获得的氧气量。正中。这就是强制口罩的真正原因，也是它们被大规模强制执行的原因，以及它们试图增加要求你佩戴数量的原因。先是一个，然后是两个，还有一名名誉扫地的自称“医生”建议戴四个，这简直是死刑。口罩必须在何处以及多久佩戴一次，正在为大规模心智控制和损害呼吸健康的目的而扩大，而他们可以将其称为‘Covid-19’。加拿大政府由幼稚的贾斯汀·特鲁多领导，说两岁及以上的儿童戴口罩没问题。意大利一项涉及仅47名儿童的疯狂“研究”得出结论，认为四个月大的婴儿戴口罩也没问题。即使在人们“接种疫苗”后，那个罪犯安东尼·福奇仍然告诉他们要戴口罩。凯西写道，强制口罩让当局实际上能够控制我们呼吸的空气，这正是MKUltra中所做的。你可能记得歌手迈克尔·杰克逊戴口罩，这有其原因。他通过“帝王计划”遭受了MKUltra心智控制，他的精神被这些白痴搞乱了。凯西写道：

在MKUltra“帝王计划”心智控制中，迈克尔·杰克逊必须戴口罩来封住他的声音，这样他就无法呼救。还记得他不唱歌时是如何发展出那种耳语声的吗？口罩从外到内控制心智，就像重新定义词语所做的那样。通过控制我们能说和不能说什么，例如，出于害怕被贴上种族主义者标签或被殴打，它最终控制驱动我们言语并最终驱动行动（或不行动）的思想。

同样，口罩使我们的言语含糊不清，以至于别人听不见，从而控制声音……言语……心智。这就是心智控制。口罩是一种明显的心智控制装置，我对如此多的人在全球范围内服从感到不安。口罩去人性化，同时让人感觉自己没有声音。它是对他人的屏障。那些本来绝不会选择服从，但却被迫戴口罩以保住工作，最终养活家人的人，是被妥协的。他们常常感到羞耻，并被压制。人们已经停止互相交谈，而媒体控制着叙事。

“无声”主题常常变得字面化，火车乘客被告知不要互相交谈，以免传播“病毒”，出于同样的原因禁止歌唱，疯狂的加利福尼亚官员告诉乘坐过山车的人不能尖叫和喊叫。凯西说，她每天都听到痊愈的MKUltra幸存者的来电，他们戴口罩时就会闪回到各种方式



他们的呼吸受到了控制——“从口球和阴茎到水刑”。她表示，多年来每当她看到中国人戴着口罩“因为污染”的图片时，那其实是为了控制他们的氧气水平。“我知道这和罩袍一样，既是人口控制机制，也是非人化手段，”她说。口罩是另一种中国共产主义/法西斯主义的控制方法，自2020年以来，随着西方以闪电般的速度变成中国，这种方法已经席卷整个西方。

## 口罩-19

强制戴口罩的其他原因包括破坏呼吸健康并将其称为“Covid-19”，以及阻碍儿童和年轻人的大脑发育。Margaret Griesz-Brisson 医学博士、哲学博士是伦敦神经与疼痛诊所的咨询神经科医生、神经生理学家、创始人兼医疗总监。她的履历简直长得惊人。她显然是一个关心他人、不会机械重复宣传口号的人。Griesz-Brisson 拥有药理学博士学位，特别关注神经毒理学、环境医学、神经再生和神经可塑性（大脑在接收到信息后可以改变的方式）。她于2020年10月公开发表了一段关于口罩强制法影响的激烈警告：

重新吸入我们呼出的空气无疑会造成缺氧和二氧化碳潴留。我们知道人脑对缺氧非常敏感。例如，海马体中的神经细胞缺氧不能超过3分钟——它们无法存活。急性警示症状包括头痛、嗜睡、头晕、注意力不集中、反应时间变慢——这些都是认知系统的反应。

哦，我知道，让我们告诉公交车、卡车和出租车司机以及操作机器的人戴上口罩。那飞行员、医生和警察呢？Griesz-Brisson 提出了一个重要观点：虽然她提到的症状可能会随着身体重新适应而消失，但这并不改变人们继续在缺氧状态下运作、并面临一长串潜在后果的事实。她说，众所周知，神经退行性疾病需要数年甚至数十年才能发展。“如果你今天忘记了电话号码，那么你大脑的退化实际上早在20或30年前就已经开始了。”她说，随着戴口罩导致的缺氧持续，大脑中的退行性过程会被放大。在这种情况下，大脑中的神经细胞无法正常分裂，失去的神经细胞将不再再生。“失去的就失去了。”现在想想店员和小学生每天要戴几个小时口罩，他们会怎么样？明智之人会怎么看待这一切？“我不戴口罩，我需要大脑思考，”Griesz-Brisson 说，“我希望在处理病人时头脑清醒，而不是处于二氧化碳诱导的麻醉状态。”如果有人要求你在任何地方戴口罩，请向该组织、警察、商店或任何机构索取其关于强制戴口罩对身心危害和负面影响的风险评估。他们不会有，因为这从未做过，连政府都没有。随着后果的显现，他们都必须面临集体诉讼。他们不做口罩风险评估有一个显而易见的原因。他们知道结论会是什么，已经进行的独立科学研究讲述了后果的恐怖故事。

## '口罩是犯罪'

Griesz-Brisson 博士表示，对于儿童和青少年，口罩绝对不行。他们拥有极其活跃且适应性强的免疫系统，大脑也异常活跃，有太多东西要学习。“儿童的大脑，或者说青少年的大脑，正在渴望氧气。”器官的代谢越活跃，所需的氧气就越多；而在儿童和青少年中，每个器官都处于代谢活跃状态。Griesz-Brisson 表示，剥夺儿童或青少年的大脑氧气，或以任何方式限制氧气，不仅对其健康有害，而且绝对是犯罪。“缺氧会抑制大脑发育，由此造成的损伤是不可逆转的。”MKUltra 的思想操纵者给他们想要在神经上重新布线的两岁幼儿戴上口罩，你不难理解为什么。Griesz-Brisson 说，儿童需要大脑来学习，大脑需要氧气来运作。“这不需要临床研究。这是简单、无可争议的生理学。”有意识且故意诱导的缺氧是一种绝对的故意健康危害，也是绝对的医学禁忌症，这意味着“这种药物、这种疗法、这种方法或措施不应使用，也不得使用”。她说，要强迫整个人口使用一种绝对的医学禁忌症，必须有明确且严肃的理由，并且这些理由必须提交给合格的跨学科独立机构进行验证和授权。她对如果继续戴口罩即将到来的后果发出了这样的警告：

十年后，当痴呆症呈指数级增长，年轻一代无法实现其天赋潜能时，说“我们不需要口罩”也没用。我知道缺氧对大脑有多大伤害，心脏病专家知道它对心脏有多大伤害，肺科医生知道它对肺有多大伤害。缺氧会损害每一个器官。我们的卫生部门、健康保险、医学协会在哪里？他们本应坚决反对封锁，并从一开始就阻止它，这是他们的职责。

为什么医学委员会要对给予人们豁免的医生进行处罚？当事人或医生真的需要证明缺氧会伤害人吗？我们的医生和医学协会代表着什么样的医学？谁该为这场犯罪负责？是想要强制执行的人？是让它发生并随波逐流的人？还是不加以阻止的人？

她提到的所有组织和人要么直接听命于“教团”，要么服从上级层级的指令。两者的结果是一样的。“这与口罩无关，与病毒无关，当然也与你的健康无关，”Griesz-Brisson 说。“这关乎更多、更多的事情。我不参与。我不害怕。”他们正在夺走我们呼吸的空气，口罩没有无根据的医学豁免。缺氧对每一个大脑都很危险。每个人都应该自由决定是否要戴一种对防病毒完全无效的口罩。她最后正确地指出，这一切的责任在于谁：

当务之急是个人责任。我们要为自己的思想负责，而不是媒体。我们要为自己的行为负责，而不是上级。我们要为自己的健康负责，而不是世界卫生组织。我们要为本国发生的事情负责，而不是政府。

该死的哈利路亚。

## 但外科医生戴口罩，对吧？

关于口罩佩戴的独立研究产生了一长串报告，详细描述了精神、情感和身体方面的危险。看到警察强制公众戴口罩，这会累积性地损害他们的健康，而警察自己戴的口罩也会累积性地损害他们的健康，这堪称疯狂的定义。这完全是疯狂，公众和警察这样做是因为“政府这么说”——是的，一个像英国卫生大臣马特·汉考克这样的脑捐白痴组成的政府，在照着精神病、疯狂心理学家的“跟随科学”剧本念词。你从斯德哥尔摩综合征患者那里得到的回应，他们正在为摧毁他们及其家人的当局辩护，那就是“外科医生戴口罩”。这被视为最终定论，他们认为口罩必须有效且不会导致缺氧。嗯，实际上，科学研究表明会导致缺氧，手术室内会监测氧气水平以进行补偿。外科医生戴口罩是为了防止唾液等掉入开放性伤口——而不是为了阻止“病毒颗粒”，后者微小到只能通过电子显微镜才能看到。口罩上的孔洞比“病毒颗粒”大得多，如果你打喷嚏或咳嗽，它们会穿透口罩。我看了一个极其不诚实的“实验”，声称证明口罩能拦截来自口鼻的“病毒”物质。他们用慢动作摄像机拍摄，口罩确实挡住了大颗粒物质，这些物质留在口罩内部，并且



贴在脸上被吸入或导致面部感染，正如我们在许多儿童身上看到的那样。然而，“病毒颗粒”绝不会被相机拍到，因为它们穿过口罩时太小，看不见。因此，这个“实验”是不诚实且无用的。

研究得出结论，在手术室（以及其他地方）佩戴口罩对预防感染没有任何影响，而相反的情况是，口罩中积聚的有毒垃圾导致龋齿和牙龈疾病激增，牙医称之为“口罩口”。你可能看过那个愤怒的美国医生的网络视频，他在一名四岁患者前一天晚上被紧急送往医院并因肺部感染差点死亡后，敦促人们摘下口罩，医生将该感染归因于佩戴口罩。《癌症发现》杂志的一项研究发现，吸入有害微生物可能导致成人晚期肺癌，长期使用口罩有助于滋生危险病原体。微生物学家表示，频繁佩戴口罩会创造一个潮湿的环境，微生物可以在其中生长和繁殖，然后进入肺部。加拿大药物与健康技术署（CADTH，一个为医疗决策者提供研究和分析的加拿大国家组织）早在2013年在一份题为《手术室中使用外科口罩：临床有效性和指南综述》的报告中就这么说过。它说：

- 未发现证据支持使用外科口罩来减少手术部位感染的频率
- 未发现证据表明佩戴外科口罩能保护工作人员免受手术室中传染性材料的侵害。
- 指南建议手术室工作人员使用外科口罩以保护手术室工作人员和患者（尽管缺乏证据）。

我们被告知，随着“疫苗”的到来，世界可以回归“正常”。当它们到来时，尽管是欺诈性的，故事却变了，正如我所料。我们正处于转变“正常”的过程中，而不是回到过去。英国公共卫生署免疫主任玛丽·拉姆齐重复了美国罪犯安东尼·福奇的话，他说无论人们是否接种疫苗，口罩和其他规定都必须保留。这个福奇白痴在声称自己已经接种疫苗后，仍然继续戴两个口罩——颜色不同，以便两者都能清晰可见。参议员兰德·保罗在一次交谈中告诉福奇，他的双层口罩是“表演”，他说得对。这全是表演。玛丽·拉姆齐在疫苗-回归正常主题上反悔了，她说尽管打了疫苗，公众可能需要戴口罩并保持社交距离多年。“人们现在必须习惯那些较低级别的限制，并且[他们]可以与之共存”，她告诉我们，这向来就是这个想法。“即使你已经接种了疫苗，疫苗也不能给你豁免权，你必须继续遵循所有指南”，英国公共卫生署的一份声明说，这背弃了我们之前被告知的内容，即使按照官方说法，接种“疫苗”也与“正常”无关。西班牙的法西斯政府通过一项法律，强制要求在海滩上甚至在海里游泳时都要戴口罩，此举超越了所有人。这一举动将摧毁西班牙旅游业所剩无几的部分，给游泳者带来潜在的呼吸危险，并让北欧日光浴者额头晒黑、脸其余部分白得像纸一样四处走动。这一裁决如此疯狂，以至于在公众和旅游业的压力下不得不撤销，但它证实了邪教在口罩问题上想要走向何方，以及当局变得多么临床上疯狂。要使口罩永久化并掩盖对身心的严重危险，这种决心可以从比尔·盖茨资助的学术出版网站ResearchGate对科学家丹尼斯·朗库尔教授的审查中看出，他的论文揭露了口罩的危险和无用。朗库尔说：

> ResearchGate今天已永久锁定我的账户，我自2015年起就拥有该账户。他们的理由生动地展示了他们对民主的攻击性质以及对科学的腐败……凭借他们晦涩的非逻辑，一份关于报告口罩造成危害的科学文章的科学评论具有“潜在危害性”。对心理装置（口罩）的任何批评都不被容忍，如果上述批评显示有可能影响公共政策。

这就是法西斯世界中发生的事情。

## “绿党”人士在哪里（再次）？

经常佩戴口罩的其他危险与微小塑料纤维吸入肺部以及环境和海洋中大量废弃口罩有关。估计预测，每年将有超过15亿个一次性口罩进入世界海洋，以数吨塑料污染水体并危害海洋野生动物。研究预计，全球人类每月使用1290亿个口罩——大约每分钟三百万个。大多数是一次性的，由塑料制成，不可生物降解的微纤维会分解成更小的塑料颗粒，在生态系统中广泛分布。它们散落在城市，堵塞下水道，并出现在水体中。我在其他书中写过，来自无数来源的大量微塑料现在正被人体吸收。亚利桑那州立大学（ASU）生物设计环境健康工程中心主任罗尔夫·哈尔登是2020年一项研究的资深研究员，该研究分析了47份人类组织样本，并在所有样本中发现了微塑料。“我们在每一个我们研究过的器官中都检测到了这些塑料化学物质，”他说。我在《答案》中写过世界被微塑料淹没的问题。世界自然基金会（WWF）的一项研究发现，人们平均每周消耗约2000个微小塑料碎片，主要通过水，也通过海洋生物和空气。每年人类摄入的微塑料足以填满一盘满满的晚餐盘，而在79年的一生中，足以填满两个大垃圾桶。WWF国际总干事马可·兰贝蒂尼说：“塑料不仅污染我们的海洋和水道并杀死海洋生物——它存在于我们所有人之中，我们无法避免摄入塑料。”美国地质学家在科罗拉多州丹佛附近落基山国家公园偏远山坡收集的雨水样本中发现了微小塑料纤维、珠子和碎片。他们的报告标题为：“塑料在下雨。”卡迪夫都市大学生物医学科学高级讲师瑞秋·亚当斯表示，健康后果包括内部炎症和对“外来物体”的免疫反应。她进一步指出，微塑料成为汞、农药和二噁英（已知会导致癌症以及生殖和发育问题）等毒素的载体。这些毒素一旦通过微塑料进入体内，就会在脂肪组织中积聚。现在，人们把塑料贴在脸上然后扔掉，这大大加剧了这一问题。

接触被称为“絮绒”的聚丙烯塑料纤维的工人因吸入小块絮绒纤维而患上了“絮绒工人肺”，这会损害肺组织、降低呼吸能力并加重其他呼吸系统问题。现在……常用的外科口罩有三层由……聚丙烯制成的熔喷纺织品。我们有数十亿人以口罩的形式，日复一日、每次数小时地将这些微塑料贴在嘴、鼻和脸上。有人觉得这会有好结果吗？我是说——还能出什么问题？我们在davidicke.com上发布了若干关于此的科学研究，但当我写这本书时回去查看，托管这些研究的科学研究网站的链接都失效了。任何以任何方式挑战官方叙事的东西，要么被审查，要么被诋毁。官方叙事缺乏证据支持，只有删除真相才能保护它。中国科学家的一项研究仍然存活——带着通常的歪曲，我想这就是它仍然活跃的原因。是的，他们发现他们测试的几乎所有口罩都增加了微塑料纤维的日常摄入量，但人们仍然应该戴口罩，因为“病毒”的危险更糟，这是武汉水生生物研究所那个疯狂“团队”说的。科学家最初在一些死于肺癌的患者肺组织中发现了微塑料



20世纪90年代。后续研究证实，随着塑料缓慢降解并残留在肺中积聚，可能对健康造成潜在损害。武汉研究人员使用模拟人类呼吸的机器确定，口罩一个月可脱落多达近4000根微塑料纤维，且重复使用的口罩产生更多。科学家表示，一些口罩中含有有毒化学物质和多种因健康和环境原因而受到严格限制的化合物。其中包括钴（用于蓝色染料）和甲醛，已知会导致流泪、眼睛、鼻子和喉咙灼热感，以及咳嗽、喘息和恶心。不——那一定是‘Covid-19’。

## 口罩“虫”

口罩中还有另一种潜在的、更为阴险的内容。全球各地在显微镜下拍摄的大部分不同品牌的新口罩中，都发现了奇怪的黑色纤维或“虫”，它们似乎能自行移动或“爬行”，并对热和水产生反应。我见过最接近它们的是摩根氏病患者皮肤下拉出的自我复制纤维，摩根氏病与“化学尾迹”现象有关，我稍后会将其纳入叙述。摩根氏纤维在体外继续生长，并具有一种形式的人工智能。口罩中的黑色“虫”纤维给人那种感觉，还有一种名为“虫胶束”的纳米技术，可携带并释放药物或任何你想输送到体内的东西。毫无疑问，通过改变精神的药物来压制人类是邪教的重大议程，他们能找到的借口越多，就越有机会进入人体，无论是通过“疫苗”还是长时间压在口鼻上的口罩，都能实现这一目标。

那么让我们总结一下口罩的利与弊：

- 反对口罩：吸入自身二氧化碳；剥夺身体和大脑所需的足够氧气；口罩中毒素堆积可被吸入肺部，导致面部皮疹和“口罩口”；吸入微塑料纤维和有毒化学物质进入肺部；通过让人失去面孔而非人化并抹杀个性；通过面部表情破坏人类情感互动，并切断父母与婴儿的联系——婴儿通过父母的面部表情寻求指导。

- 赞成口罩：它们无法保护你免受一个不存在的“病毒”的侵害，即使存在，“病毒”颗粒也微小到比口罩上的孔还要小。

寻求强制佩戴口罩的政府、警察、超市、企业、运输公司以及所有其他机构，对其对健康和心理的后果未进行任何风险评估，而现在，当影响变得明显并伴随呼吸道及其他疾病的累积性流行时，他们面临集体诉讼。当局将试图利用这些影响，并通过将其称为“Covid-19”来掩盖真正原因。你能想象，在不进行任何风险评估的情况下，就着手强迫民众佩戴破坏健康的口罩吗？这是犯罪，也是邪恶，但那么多以这种方式被针对的人——看到自己的孩子被要求在学校整天佩戴口罩——又有多少人要求过风险评估？少数人无法强加于数十亿人，除非数十亿人允许。哦，是的，带着一丝讽刺，全球生产的85%口罩都来自*中国*。

## 用有毒垃圾洗手

‘Covid’规则包括使用有毒消毒剂，同样，不断将毒素涂抹在皮肤上吸收的健康后果，对任何程度的叛逆心智来说都是显而易见的。美国食品药品监督管理局（FDA）表示消毒剂是药品，并就75个危险品牌发出警告，这些品牌含有用于防冻液的甲醇，可导致死亡、肾脏损伤和失明。FDA甚至对其声称安全的品牌也发布了以下警告：

将手部消毒剂放在宠物和儿童接触不到的地方，儿童只能在成人监督下使用。不要饮用手部消毒剂。这对年幼儿童尤其重要，特别是幼儿，他们可能会被手部消毒剂宜人的气味或鲜艳的瓶子所吸引。

即使饮用少量手部消毒剂也会导致儿童酒精中毒。（但是，如果您的孩子在使用手部消毒剂后用手进食或舔手，则无需担心。）在这场冠状病毒大流行期间，毒物控制中心关于误食手部消毒剂的电话有所增加，因此成人监督年幼儿童的使用非常重要。

不要让宠物吞食手部消毒剂。如果您认为宠物吃了可能有危险的东西，请立即致电兽医或宠物毒物控制中心。手部消毒剂易燃，应远离热源和明火存放。使用手部消毒剂时，请揉搓双手直到完全干燥，再进行可能涉及热源、火花、静电或明火的活动。

那么，这就完全安全了，而且这还没提到通过皮肤吸收的毒素。来吧，孩子们——无论去哪里都给手消毒。这能拯救你免受“病毒”侵害。把所有这些“Covid”新常态的元素放在一起，看看为了“保护你的健康”，健康和心理受到了多大程度的累积性损害，甚至被摧毁。说得通，对吧？他们强加这些东西只是因为他们关心，对吧？对吧？

## 屈服于疯狂

对民众进行的心理重构非常深入，并以许多不那么明显的方式进行。我听到人们说“Covid”规则多么矛盾和疯狂，以及它们不断变化。这被解释为将相关人员视为白痴来搪塞过去。这是一个大错特错。如果邪教的冷酷计算被视为无能和愚蠢，而实际并非如此，邪教会感到高兴。哦，是的，系统内有白痴——很多白痴——但他们大多在不知情的情况下执行邪教议程。他们不是决定和指令它的。反抗暴政的壁垒是自尊，过去如此，现在如此，将来也将如此。正是自尊打破了历史上每一个暴政。自尊的本质就是不会向压迫及其肇事者屈服。自尊如此之少，以至于总是少数人推翻独裁者。许多人最终可能会跟随，但拥有铁脊梁（自尊）的少数人会拉开序幕并产生动力。邪教针对自尊，因为深知一旦自尊消失，只剩下屈服。疯狂、矛盾、不断变化的“Covid”规则由心理学家系统性地应用，以抹杀自尊。他们希望你看到这些规则毫无意义。当你基于证据和逻辑做出选择决定去做某事时，这是一回事，你仍然保留自尊。但当你看到被要求做的事情是疯狂的、荒谬的、毫无意义，却仍然去做时，这就完全是另一回事了。你的自尊被熄灭，而随着越来越明显愚蠢和荒谬的事情被要求，绝大多数人即使能看到这些事情愚蠢和荒谬，也仍然服从，这种情况一直在发生。

人们戴着口罩四处走行，明知这在损害健康且对“病毒”毫无作用。他们这样做是出于不这样做的恐惧。我知道这很愚蠢，但我还是会照做。当这种情况发生时，你内心会有东西死去，顺从性重构便已开始。接下来，你需要向自己隐瞒自己已经放弃了自尊，并说服自己并未真正屈服于恐惧和恐吓。你开始相信自己之所以配合疯狂，是因为这是正确的做法。当你最初让2+2 = 4的自尊让位于2+2 = 5时，你知道自己在妥协自己的自尊。渐渐地，为了避免面对这个事实，你开始相信2+2=5。你已经被重构，而我一直在目睹这一过程在人类心理中以工业规模发生。邪教正在努力打击你的精神，而在这场战争中，羞辱是其主要工具之一。我读到，前美国士兵布拉德利·曼宁（后来在变性后成为切尔西·曼宁）因向维基解密提供揭露巨大罪行的文件而入狱后，受到了怎样的对待。





政府和精英阶层的撒谎。曼宁被单独监禁了八个月，受到24小时监视，被迫在上床前交出衣物，并在每次点名时赤身裸体站立。这是系统性的羞辱。中国引入肛拭子“新冠”检测出于同样的原因，旨在剥夺自尊并诱导顺从的服从。在中国部分地区，入境乘客必须接受肛拭子检测，美国外交官表示，他们被迫经历这种屈辱，这将是由觊觎美国的邪教控制的中国政府精心策划的羞辱。

## 政府与民众：一段虐待关系

摧毁精神的心理技巧包括给予人们希望和摆脱暴政的表面喘息，然后再将其夺走。这在2020年圣诞节的英国发生过，当时心理学家及其政治走狗宣布假期放宽限制，却几乎立即基于又一个谎言重新实施限制。习惯于压迫与被给予解脱的希望却又被粉碎之间存在巨大的心理差异。心理学家知道这一点，我们也反复看到这种技巧被使用。然后，在引入更极端的要求遵守的法规之前，先让人们创伤。一个完美的例子是，英国阴险恶毒的惠蒂和瓦兰斯宣布“新数据”预测，如果不再次封锁，2020/2021年冬季每天可能有4000人死亡。我认为他们称之为撒谎，在用这个说法让人们创伤之后，第二天穿军靴的约翰逊就出台了对人类自由的新限制。心理学家知道，受惊吓和创伤的头脑会变得易于顺从和行为重构。这一切的基础是让人们彼此恐惧和怀疑，并将自己视为对他人的潜在危险。与剥夺自尊相结合，你就拥有了自我厌恶的完美心理配方。权威与公众之间的关系现在显然与对虐待伴侣的顺从相同。这些是心理学家莱斯利·贝克尔-菲尔普斯解释的虐待关系的迹象：

- **心理和情感虐待：** 通过言语攻击、辱骂和贬低来破坏伴侣的自我价值感。在公开场合羞辱伴侣，无端指责他们有婚外情，或盘问他们的每一个行为。通过说他们只是开玩笑或责怪伴侣“让”他们这样行事，让伴侣保持困惑或失去平衡……在公开场合假装关心，而在私下里却反对他们。这导致受害者经常感到困惑、无能、不配、绝望，并长期自我怀疑。[将这些技巧应用于自2020年新年以来政府对待民众的方式，相似之处显而易见。]

- **身体虐待：** 施虐者可能以多种方式身体上伤害伴侣，例如抓握、殴打、拳击或推搡他们。他们可能向伴侣扔东西或用武器伤害他们。[观察口罩、封锁等造成的身体伤害。]

- **威胁和恐吓：** 施虐者让伴侣屈服的一种方式是灌输恐惧。他们可能会口头威胁，或给予威胁的眼神或手势。施虐者通常会让人知道他们在追踪伴侣的每一个举动。他们可能会毁坏伴侣的财物，威胁伤害他们，或威胁伤害他们的家人。毫不奇怪，这种虐待的受害者常常感到焦虑、恐惧和恐慌。[无需多言。]

- **隔离：** 施虐者常常限制伴侣的活动，禁止他们与朋友或家人交谈或互动。他们可能会限制使用汽车，甚至关掉他们的手机。所有这些可能通过强迫他们违背意愿而实现，但通常是通过心理虐待和恐吓来完成的。一个人感到越孤立，他们就越少拥有帮助自己看清处境并逃离的资源。[无需多言。]

- **经济虐待：** 施虐者通常通过控制各种资金的获取，使伴侣在金钱上依赖于他们。他们可能会阻止伴侣找工作，或扣留他们从工作中赚取的钱。这会造成经济依赖，使离开这段关系变得非常困难。[参见生计的依赖性以及提议的微薄“保证收入”，只要你听话就能获得。]

- **利用子女：** 施虐者可能会贬低伴侣的育儿技能，向子女撒谎诋毁伴侣，威胁争夺子女监护权，或威胁伤害子女。这些策略会灌输恐惧，并常常诱导顺从。[参见被重构的社会服务黑手党，以及国家如何在“新冠”名义下无情地虐待儿童，而他们的父母却因恐惧而无所作为。]

虐待关系中另一个反复出现的特征是受虐者责怪自己遭受虐待，并为施虐者找借口。我们看到公众互相指责政府的封锁虐待，许多人为政府找借口，同时攻击那些挑战政府的人。我们多少次听到当局说，规则之所以被实施或重新实施，仅仅是因为人们拒绝“乖乖”遵守规则。我们不想这么做——是你的错。

叛逆心智是对抗所有这些事物的解药。无论在何种情况下，它们绝不会放弃自尊。即使在明显的羞辱被强加于它们时，它们也会对之一笑置之，并将羞辱反射回施虐者身上，那才是它应有的归宿。叛逆心智绝不会戴口罩，因为它们知道口罩只是为了羞辱、压制并在身体和心理上造成伤害而被强加的。后果自会处理，它们永远不会让精神被击垮，也不会让它们屈服于暴政。英国报纸专栏作家彼得·希钦斯是主流媒体中少数公开反对封锁和强制疫苗接种的人之一。随后他宣布自己已经接种了疫苗。他想见国外的家人，并相信疫苗护照是不可避免的，尽管它们尚未推出。希钦斯有着质疑和批判的头脑，但并非叛逆心智。如果他是叛逆心智，没有任何压力能让他屈服。希钦斯为自己的行为辩解，说战斗已经输了。叛逆心智在自由受到威胁时从不接受失败，即使他们是最后一个站立的人，不屈服于暴政的自尊也比任何结果或任何后果都重要。

这就是为什么叛逆心智是唯一改变过任何值得改变之事的心智。

## 第八章

### “重构”疯狂

> 疯狂是相对的。这取决于谁把谁关在什么笼子里
> 雷·布拉德伯里

重构一个心智，简单来说就是改变其感知和行为。这可以在潜意识中进行，以至于受试者根本不知道自己已被“重构”，而对任何观察者来说，行为和态度的变化都显而易见。

自2020年初以来，人类社会正在大规模地被重构，这里我们就有了为什么心理学家而非医生一直在主导局面的原因。问大多数屈服于“新冠”重构的人是否改变了，大多数人会说“没有”；但他们 _确实_ 改变了，而且是根本性的。邪教的长期计划早已为这些时刻做准备，而至关重要的是要在精神和情感上为民众和官僚做好准备。用心理控制的术语来说，他们必须用一种会屈服于法西斯主义的心态重构民众，并重构政府和执法部门中的人，以便他们实施法西斯主义，或者至少随波逐流。结果就是“觉醒”运动的事实缺失的愚蠢，以及官僚机构要么热情地、要么不加质疑地实施由重构的政客代表精神病和极其邪恶的邪教徒所要求的全球暴政。“认知重构”识别并挑战某人以情况、经历和情绪形式看待世界的方式，然后重组这些感知，以不同的方式看待同一组情况。这可能会有



如果态度具有个人毁灭性，则会有好处；而在另一方面，它具有个人和集体思想控制的潜力，而当事人甚至不知道这种控制已经发生。

认知疗法由 Aaron T. Beck 在 20 世纪 60 年代开发，他于 1921 年出生于罗得岛州，是乌克兰犹太移民的儿子。他对这些技术作为抑郁症治疗方法产生了兴趣。Beck 的女儿 Judith S. Beck 在同一领域也很突出，他们于 1994 年在费城共同创立了 Beck 认知行为疗法研究所。然而，认知重构开始被那些怀有非常黑暗议程的人在全世界范围内使用。该邪教重构政客，以改变他们的态度和行为，直到他们与曾经表面上所坚持的完全背道而驰。同样的事情也发生在各级政府行政人员、执法部门、军队和全体人类身上。邪教徒喜欢思想控制，主要有两个原因：它使他们能够控制人们的想法、行为和言论，以确保议程推进，并且从定义上说，它能平息他们传奇般的不安全感和对意外的恐惧。我自 1996 年游历美国以来一直在研究思想控制。那些年，就听众而言，我可能几乎没跟任何人说过话，但天哪，我确实收集了大量关于包括思想控制技术在内的许多事物的信息和知识。我在其他书中详细描述过这一点，可以追溯到 1998 年的《最大的秘密》。我遇到了大量正在从 MKUltra 及其分支和继任者中恢复的人，我开始看到这些相同的技术如何被用于一般人群。自“新冠”骗局开始以来，这再明显不过了。

## 重构执法者

在过去二十多年里，我观察到警察、官僚和公众之间动态关系发生了非常明显的转变。我在书中追踪了这一点，因为关系从服务公众的关系变异为将公众视为几乎是敌人，当然也是一个较低种姓。一直以来都有基于收入的阶级分化，也一直有一些精神病态、腐败和自命不凡的警察。但这次不同。集体动态中正在发生全面的变化；这与金钱关系较小，而与地位和感知到的权力关系更大。一种“我们与他们”的对立正在浮现。政府行政和执法部门鼻孔朝天，他们对本应服务的公众的态度变成了日益增长的轻蔑、优越感和控制欲。这种转变如此明显和普遍，以至于必然是经过计划的。集体态度和动态不会在如此大规模的情况下如此迅速地自然和有机地改变。随后，我在英国遇到了一个名为 Common Purpose 的组织，它由朱莉娅·米德尔顿在 20 世纪 80 年代末创立，她曾在战争罪犯托尼·布莱尔漫长而灾难性的执政期间担任副首相约翰·普雷斯科办公室的工作人员。布莱尔说话时，邪教就在说话，这个人早就应该进监狱了。Common Purpose 自称是世界上最大的“领导力发展”组织之一，同时作为一个慈善机构运作，享有由此带来的所有财务利益。它在世界各地举办“领导力发展”课程和项目，并声称已“汇集”了来自六大洲 100 多个国家的它所称的“领导者”。Common Purpose 的运作方式可以与英国政府的重构网络的工作相比较，该网络包括行为洞察团队“推手单位”和 SPI-B 的“新冠”重构专家。维基解密很久以前就将 Common Purpose 描述为“我们政府和学校中的隐藏病毒”，公众对此一无所知：“它招募和培训‘领导者’，使其忠于 Common Purpose 和欧盟的指令，而不是忠于自己的部门，然后他们破坏或颠覆这些部门，国民保健署[National Health Service]就是一个例子。”这是理解“新冠”骗局的关键点。国民保健署及其在世界各地的同类机构，在管理人员和大部分医务人员方面已被彻底重构，这种转变由招聘政策支撑。结果是国民保健署在“新冠”问题上的犯罪和精神病态行为，我们在其他每个主要国家都看到了同样的情况。维基解密说，Common Purpose 的受训者正在“学习不顾民主地统治”，并开创一个警察国家（当前事件解释）。Common Purpose 像“胶水”一样运作，其成员遍布国民保健署、BBC、警察、法律界、教会、英国众多 7,000 个准自治非政府组织、地方议会、公务员系统、政府部门和议会，并控制了许多 RDA（地区发展机构）。在这里，我们有了一个答案，解释了为什么英国机构及其他国家的类似机构与公众的关系变得如此消极。这也进一步解释了为什么那无可救药的重构后的 BBC 已成为“新冠”法西斯主义的宣传机构。它们都是追求同一目标的网络的一部分。

到 2019 年，Common Purpose 引用的数字是 85,000 名参加过其项目的“领导者”。这些各个年龄段的“学生”被称为 Common Purpose“毕业生”，他们由政府、州和地方政府官员及行政人员、警察局长和警官，以及在国家、地方和全球建制中运作的各种其他人员组成。伦敦 metropolitan 警察局长 Cressida Dick 是 Common Purpose 毕业生，她是“金色指挥官”，监督了 2005 年对巴西电工 Jean Charles de Menezes 的行为，这只能被描述为谋杀。他被误认为是恐怖分子，而他只是一个正在过日常生活的普通人，之后被精神病态的警察按住，由一个精神病疯子向头部开了七枪。Dick 授权警官追捕并监视 de Menezes，并命令阻止他进入地铁系统。精神病态的警察显然照她的话办了。她因这一暴行被“处分”的方式是晋升——最终升至“Met”警察的顶峰，在那里她一直是一场灾难。许多控制英国不同地区警察的首席警长是或曾是 Common Purpose 毕业生。我听说“毕业生”网络被描述为一种黑手党或秘密社团，在各级政府结构中运作，推行在 Common Purpose 培训活动中灌输的集体政策。创始人朱莉娅·米德尔顿本人曾说：

在本地和国际上，Common Purpose 毕业生将“点燃小火”，在他们的组织和社区中创造变革……Common Purpose 效应最好由许多关于领导者（他们自己已经改变）所带来的小变化的故事来说明。

## Common Purpose 使命声明如下：

Common Purpose 旨在通过扩大各类领导者的视野、决策能力和影响力来改善社会运作方式。该组织为不同年龄、背景和领域的领导者开展各种教育项目，以向他们提供改变世界所需的灵感、信息和机会。

是的，但变成什么？自 2020 年以来，答案已经变得清晰。

## NLP 和 Delphi 技术

Common Purpose 似乎是一个完美的名字，或者“共同编程”会更好？达成“共识”（群体思维）的基础方法之一是设定议程主题，然后“鼓励”、哄劝或施压所有人同意一个与 Common Purpose 推广的核心主题一致的“共识”。该方法涉及“德尔菲技术”或其变体，即在每个阶段由“促进者或变革推动者”总结表达的意见。参与者被“鼓励”根据他人所说的内容修改自己的观点。阶段之阶段，先前的个人意见被合并为群体共识，而这恰好就是 Common Purpose 希望他们相信的内容。其中一个关键部分是边缘化任何拒绝屈服于群体思维的人，并让群体反对他们以施加从众压力。我们正在看到这种技术被用于普通民众，使“新冠”群体思维者对那些看穿了胡说八道的人产生敌意。人们可以通过使用感知操纵方法（如神经语言程序学 (NLP)）来重构，在这种方法中，你通过使用



精心构建的语言。一个NLP网站这样描述该技术：

> ... 一种通过使用语言（短语中的“语言学”部分）和其他类型的沟通来影响大脑行为（短语中的“神经”部分）的方法，使个人能够“重新编码”大脑对刺激的反应方式（这就是“编程”），并展现出新的、更好的行为。神经语言程序学（Neuro-Linguistic Programming）常常融入催眠和自我催眠，以帮助实现想要的改变（或“编程”）。

英国另类媒体机构UKColumn长期以来对Common Purpose进行了非常详细的研究。我在2011年出版的《Remember Who You Are》一书中引用了联合创始人、前海军军官Brian Gerrish多年前说过的话：

有趣的是，许多被国家带走子女的母亲都说社会服务人员冷若冰霜、毫无感情，正如两位女士用略有不同的话所说，“……就像小机器人”。我们知道NLP是累积的，所以人们可以在这里的课程中、几个月后的另一门课程中、明年等等，接受少量不可察觉的NLP剂量。这样一来，他们的人格会发生重大变化，但日复一日的变化几乎难以察觉。

通过这些及其他方式，“毕业生”的感知被统一地重新框架，然后他们回到政府、执法、法律界、军队、“教育”、英国国民保健服务体系以及整个建制结构的各自岗位，去推进一个共同议程，为“后工业”、“后民主”社会做准备。我说“做准备”，但我们现在已经到了那里。“后工业”是“大重启”的代码，“后民主”就是“新冠”法西斯主义。UKColumn与参加过Common Purpose“培训”的人员的伴侣交谈过。他们描述说，到“毕业生”完成课程时，他们的个性和态度已经非常明显地变得更糟。他们被“重新框架”，并被告知自己是“领导者”——特别的人——比民众更懂得什么是好的。此外，精神病患者和自恋者被非常明显地招募到各级政府行政和执法部门。如果你想要精神病，就雇佣精神病患者，你就会得到简单的因果关系。如果你想要管理人员、警察和“领导者”将公众视为不重要的低等生物，那就雇佣自恋者。这些人格通过“心理测量”来识别，它识别知识、能力、态度和人格特质，主要通过精心设计的问卷和测试。随着这一政策跨越数十年，我们有权力狂和权力滥用者被任命到执法、安保和政府行政部门，为当前时代做准备，公众与执法/官僚之间的关系已经发生了转变。UKColumn的Brian Gerrish谈到自恋人格时说：

他们对自己和权力的热爱自动意味着他们会碾压挡路的人。当一位朋友指出几年前他们让公职人员重新申请自己的工作时，还要求他们进行心理测试，我得到了拼图中的一大块。这无疑是筛选过程的开始，目的是让“他们”那类人上岗。

自2020年以来，这有多么明显，尽管如果人们关注公众与建制之间变化的动态，很久以前就清楚发生了什么。

## 变革推动者

在“新冠”英国事件的中心是国民保健服务体系（NHS），它耻辱地奴性地追随邪教议程。NHS的管理结构中充斥着Common Purpose的“毕业生”或“变革推动者”，他们为共同目标而工作。Helen Bevan是NHS创新与改进研究所的服务转型主管，她合著了一份名为《迈向一百万变革推动者：社会运动文献综述：对NHS大规模变革的启示》的文件。该文件将项目管理方法与变革和社会运动的方法进行了比较，在社会运动中，“人们相互改变——点对点”。对“社会运动”给出了两个定义：

> 一群人有意识地试图建立一个根本性的新社会秩序；涉及广泛社会背景的人；并部署政治对抗性和社会破坏性的策略——Cyrus Zirakzadeh 1997

> 基于共同目标和社会团结，与精英、对手和当局持续互动的集体挑战——Sidney Tarrow 1994

Helen Bevan撰写了另一份NHS文件，在其中她将“框架”定义为“领导者以有力而引人注目的方式构建、阐述和传达其信息的过程，以赢得人们支持其事业并号召他们行动”。我想我可以提出另一个更准确的定义。英国国民保健服务体系以及英国和更广阔世界的机构已被重新框架的“变革推动者”接管，这包括从联合国到各国政府、地方议会和社会服务部门的一切，这些部门正以非同寻常且日益扩大的规模，从慈爱父母手中绑架儿童，走在彻底终止父母制的道路上。来自幸福家庭的儿童被国家偷走和绑架，通过议会住房、寄养父母和强制收养，被安置在地方当局的“照料”（颠倒）之下。与此同时，儿童在许多处于议会“照料”下的情况下遭受虐待却没有任何回应。UKColumn揭露了南约克郡警察与罗瑟勒姆议会官员之间在Common Purpose方面的联系，涉及该地区儿童性剥削丑闻，当局对此不仅是视而不见，而是双眼紧闭：

我们震惊地发现，首席执行官、儿童与青少年服务战略总监、地方战略合作伙伴经理、社区与凝聚力经理、内阁凝聚力委员、警察总监及其前任都参加了由伪慈善机构Common Purpose提供的领导力培训课程。

一旦“变革推动者”在任何组织中获得了任免职位，事情就会开始迅速发展。随后，人员的聘用与解雇取决于他们是否会为变革推动者所代表的议程而工作。如果他们这样做，即使能力不足，也会迅速晋升。那些更有资格、更有技能、属于Common Purpose之前“老派”的人，会看到自己的职业生涯停滞甚至消失。几十年来，这种情况一直发生在国家、警察、“医疗”和社会服务的每一个机构中，结果它们都在对待工作和公众的态度上发生了转变。医疗行业，包括护理，曾经是充满爱心的天职，如今却雇佣了许多冷漠、无情、根本不在乎的人格类型。UKColumn的调查得出结论：

通过模糊人与人、职业、公共和私营部门、责任与问责之间的界限，Common Purpose鼓励“毕业生”相信，作为新选出的领导者，他们可以在既定政治和社会结构之外合作，实现范式转移或CHANGE——所谓的“超越权限领导”。在这样做过程中，个人的忠诚变成了对CP同事及其NETWORK的“重新框架”。

## 重新框架“口水布”

这一过程在警察身上表现得最为明显，那里招募精神病患者和培养不加质疑的受控集体思维者，将执法转变为政治正确的“醒目”笑话，以及本应是公共服务的东西的一种可笑模仿。今天，他们像好听话的小跑腿一样戴着“口水布”，执行“新冠”规则，这不过是另一种名称的法西斯主义。除了专门招募的精神病患者，我们还有无法自由思考的“软件头脑”。Brian Gerrish再次说道：


一个例子是那位警察，因为没有完成骑行熟练课程，所以不愿为新闻照片骑自行车。普通人说这是政治正确走火入魔。事实恰恰相反。这位警察已经被“重构”，在他的现实中，不骑自行车“因为他没有完成骑行课程”完全是常识。

另一个例子是，警察在池塘中营救一个男孩之前，要先向上级寻求关于“风险评估”的建议。一个正常人会到达现场，也许考虑一下风险，然后跳下去。对现在“重构”的警察来说，他们遵循了“正常”程序。

有“重构”的救护车团队做同样事情的震惊案例。由Common Purpose毕业生Cressida Dick领导的伦敦“口罩强盗”那种毫不思考的愚蠢，在2021年3月为被谋杀女性Sarah Everard举行的守夜活动中的行为可见一斑。一名警察已被指控犯有该罪行。任何有头脑的人在这种情况下都会让守夜活动自生自灭。相反，他们“粗暴对待”女性，以阻止她们违反“新冠规则”，这背叛了典型的重构。受感知控制摆布的头脑没有能力根据情况本身来看待问题并相应行动。“规则就是规则”是他们唯一的思维定式。我父亲过去常说，规则和条例是用来指导聪明人和盲目服从白痴的。大多数聪明、体面的警察已经离开，只剩下另一种人和少数老派警察，对他们来说，这份工作一定是每天的噩梦。变态心理和规则手册式软件头脑的结合，在“新冠”时代已在公开场合清晰展示，穿着制服的机器人机械地向民众强加法西斯式的“新冠”规定，没有任何个人主动性或根据情况本身进行判断。世界各地有成千上万的例子，但我将以臭名昭著的英格兰中东部德比郡警察为例——他们认为往风景名胜区倒染料、使用无人机追踪在乡村远离他人行走的人，这叫做“警务”。对他们来说，有政府颁布的规则必须执行，在他们困惑的状态下，一群人在密闭空间聚集和一个人在乡村独自行走是同一件事。这已超出愚蠢的范畴，进入了临床疯狂的领域。

德比郡的警察说，他们发现15到20个“不负责任”的孩子在关闭的休闲中心踢足球，“违反新冠限制”，感到“震惊”——震惊。当孩子们看到警察时，他们跑掉了，丢下了自己的物品，而德比郡警察那些“重构”的男男女女正试图确认他们的身份，以便罚他们的父母。年轻人最自然的事——踢踢球——被变成了犯罪活动，并由德比郡警察那些白痴般的软件程序强制执行。你在每个国家都能发现同样的心态。这些几乎没有意识的“震惊”警察说，他们必须采取行动，因为“我们需要确保这些规则被遵守”以及“确保你的孩子遵守新冠-19的规则和条例至关重要”。他们中有谁花十秒钟研究过，这种对主人剧本的鹦鹉学舌是否有任何证据支持？没有。“重构”的人不思考——是别人替他们思考，这就是重构的整个理念。我看到一个又一个警察，不加质疑地逐字重复官方告诉他们的内容，就像我看到大量公众也在做同样的事。问任何一方“他们的”观点，就会喷出官方叙事告诉他们要想什么。警察和公众可能看起来属于不同群体，但他们的心态是一样的。大多数人出于恐惧不这样做，或者因为相信官方告诉他们的内容，而做任何被告知的事；几乎所有的警察出于同样的原因做任何被告知的事。最终，是全球邪教的微小内核在告诉两者该做什么。

所以德比郡警察“震惊”。哦，真的吗？他们为什么认为那些孩子在踢足球？是为了缓解封锁的心理后果，以及被剥夺与朋友的人际接触、互动、触摸和对话——这些对人类心理健康至关重要。月复一月地被剥夺这些，已经瓦解了许多儿童和年轻人的心理，抑郁和自杀率飙升。德比郡警察对此感到震惊吗？你在开玩笑吗？“重构”的人没有那些心理和情感过程，无法看到对年轻人心理健康的影响远比任何“病毒”都危险，即使你把那些撒谎的官方数据当真。“重构”的人被告知（被编程）如何行动，所以他们就那样做。在黑色染料和无人机胡闹的第一段封锁期间，德比郡警察局长是Peter Goodman。他是那个切断其部队与德比郡警察男声合唱团联系的人，当他决定允许女性加入不够包容时。一个男声合唱团发出男性声音特定声音这一事实，似乎让这个可怕地管理德比郡警务的人忽略了。他的部队因在极端封锁强加方面的行为被前最高法院大法官Jonathan Sumption谴责为可耻数周后，他退休了。Goodman由他的副手Rachel Swann接替，她的警官“震惊”时她负责。关于男孩犯下踢足球这种“绞刑罪”的警察声明中，包含了年轻人“在我们所有人都在经历的时代里不负责任”的说法，忽略了重点：我们所有人都在经历的“时代”的真正相关性，是由变态心理和“重构”头脑的警察强加的法西斯主义，而这些警察在建立法西斯暴政中起着至关重要的作用，他们的子女和孙辈将不得不终生生活在其中。作为疯狂的定义，这很难被超越，尽管强迫人们戴口罩（可能对健康产生严重影响）而自己整天戴着“口罩”可能也差不多。再次，公众和警察出于同样的原因这样做——当局告诉他们这么做，他们又怎么会有自尊说不呢？

## 制服中的“醒悟者”

你得有多“重构”，才会因为一个六岁孩子在等公交车时摘了一朵花就逮捕他并把他带上法庭？北卡罗来纳州的“脑死亡”警察和官方机构就这么做了，那里九岁以下儿童经常面临刑事诉讼。律师Julie Boyer在“花”听证会上给那个六岁孩子蜡笔和一本涂色书，而“成年人”决定他的命运。县首席地区法院法官Jay Corpening问道：“一个相信圣诞老人、复活节兔子和牙齿仙子的孩子，应该做改变一生的决定吗？”嗯，当然不应该，但当你有一个共同目标和一个“重构”的头脑时，常识就没有意义了。这样对待儿童，以及警察在美国学校运作，都是心理准备的一部分，让儿童将警察国家视为正常，贯穿他们整个成年生活。学校里所有摄像头和生物识别追踪技术也是如此。警察训练重点是将他们“重构”为娇生惯养的“醒悟者”，这在军队中也在发生。五角大楼高层表示，对于那些询问为什么如此关注国会大厦骚乱而黑人命也是命（BLM）骚乱被忽视的部队，需要举行“极端主义培训课程”。有些人显然且理所当然地问：它们之间有什么区别？

实际上，是有区别的。国会大厦骚乱中有五人死亡，只有一人死于暴力，那是一名警察开枪打死一名手无寸铁的抗议者。BLM骚乱至少造成25人死亡，造成数十亿美元损失。提出这个问题，促使管理五角大楼的变态心理和“重构”头脑说，需要更多的“教育”（编程）。部队训练完全基于心理编程，以使他们成为邪教的炮灰——正如前国务卿Henry Kissinger那句名言所说：“军人只是愚蠢、笨拙的动物，可被用作外交政策中的棋子”，而Kissinger是彻头彻尾的邪教分子。政府以类似的方式看待警察，是时候让那些能看清这一点的人站出来保护人民，停止成为将邪教议程强加于人民的执行者了。

美国军队，如同这个国家本身一样，正通过一长串“醒悟”强加的内容成为毁灭的目标。邪教拥有的糊涂“总统”Biden在就任时签署了一项行政命令，允许纳税人的钱为现役军人和退伍军人支付变性手术费用。你是男兵吗？不，我是LGBTQIA+，带有一点斯科里奥性恋和光谱性恋。哦，好人。用词不当，你这个偏执者。五角大楼在2021年3月宣布，任命第一位“多元与包容


美国特种部队官员。理查德·托雷斯-埃斯特拉达随“D&I战略计划”的发布而到来，该计划将指导整个组织范围内将D&I制度化和持续化的努力。如果你认为特种部队的“战略计划”应该与保卫美国有关，那你就没注意了。

保卫“Woke”现在是军队的新角色。托雷斯-埃斯特拉达发布了将唐纳德·特朗普与阿道夫·希特勒相提并论的图片，作为所谓非政治性五角大楼的代表，我们不能指望他没有偏见。有线新闻主持人塔克·卡尔森说：“五角大楼现在就是耶鲁大学教职员工休息室，只不过装有巡航导弹。”与此同时，国防部长劳埃德·奥斯汀——2020年10月拥有武器制造商雷神公司董事会席位及价值140万美元的股票和薪酬利益——表示他正在清除军队中的“内部敌人”——即任何不“Woke”且支持唐纳德·特朗普的人。奥斯汀将他的目标称为“种族主义极端分子”，而他本人却以真正的“Woke”作风本身就是一个种族主义极端分子。五角大楼文件承诺“根除、消除并征服一切形式的种族主义、性别歧视和恐同症”。这些定义由“多元与包容委员会”决定，委员会由那些在每种情况和观点中都看到种族主义、性别歧视和恐同症的人组成。

“Woke”（邪教）正在瓦解美国军队并清除睾酮，而中国正在扩充其军队并给其部队提供“男性气质训练”。当这一切都是邪教协调的，我们觉得这会以什么方式结束？美国军队，如同英国军队一样，受“Woke”和没骨干的高层军官控制，他们仅出于个人职业利益就随波逐流。

## “Woke”意味着沉睡

用于对个人实施思想控制和感知操纵以制造群体思维的技术，已经对全球民众普遍释放。结果，许多人无法看到他们周围正在安装的明显法西斯议程，或者“Covid”到底是什么。他们的大脑像计算机系统一样被防火墙隔离，不处理某些对邪教不利的概念、思想和领悟。年轻人是最受针对的对象，因为当整个法西斯全球国家计划完全实施时，他们将成为成年人。他们需要为完全顺从做好准备，以消除整整一代人的所有反抗。邪教一直在投入数十亿，通过其特工和公司（当然还有比尔·盖茨）从学校到大学完全控制“教育”。该计划一直是将“教育”机构转变为“Woke”心态的编程中心。1970年，密歇根大学心理学教授詹姆斯·麦康奈尔在《心理学今日》上写道：

> 这一天已经到来，我们可以结合感觉剥夺、药物、催眠以及对奖励和惩罚的精明操纵，来对个人的行为获得近乎绝对的控制。届时，应该可以实现一种非常迅速且高效的洗脑类型，使我们能够在一个人的行为和个性上做出戏剧性的改变……
>
> ……我们应该重塑社会，让我们所有人从出生起就被训练成想要做社会希望我们做的事。我们拥有这样做的技术……没有人拥有自己获得的个性，也没有理由相信你有权拒绝获得一个新个性，如果你的旧个性是反社会的。

这就是1970年大规模洗脑的潜力，那里展现出的心态体现了推动它前进的傲慢精神病态。我强调，并非所有年轻人都屈服于“Woke”编程，那些没有屈服的人是令人印象深刻的人，考虑到当今的年轻人并不是有史以来最受感知目标化的一代，现在涉及所有技术。然而，年轻一代的广大群体已经陷入了“Woke”的魔咒——这正是它的本质。“Woke”心态和感知程序建立在颠倒之上，你稍后会明白这为何如此重要。与“Woke”有关的一切都是颠倒的，与其声称的恰恰相反。“Woke”一词从1900年代起就用于非裔美国人文化，指对社会和种族正义的意识。这不是现代版本的含义，或者我称之为《答案》中“新Woke”的含义。哦，不，今天的“Woke”意味着非常不同的东西，无论“Wokers”多么试图隐瞒这一点并坚称旧Woke和新Woke是一样的。看看你在现代品种中能否找到任何“社会正义意识”：

- “Woke”要求“包容性”，同时排斥任何持不同意见的人，并呼吁大规模审查以沉默其他观点。
- “Woke”声称反对压迫，而施加压迫却是它所做一切的基础。它是政治正确的驱动力，而政治正确不过是邪教发明的一种操纵人口、使其自我沉默的手段。
- “Woke”自认为是“自由主义”的，同时追求一个只能被描述为法西斯的全球社会（参见“反法西斯”法西斯分子Antifa）。
- “Woke”呼吁“社会正义”，同时在它所反对的共同“敌人”所在之处传播不公正，而这个共同“敌人”很容易被认定为一种不同的观点。
- “Woke”本应是“清醒”的隐喻，但实际上却是十足的沉睡，深陷于符合“神游物外”标准的邪教诱导的昏迷之中。

我将这些观点陈述为显而易见的事实，只要人们愿意去看。我这样做并非出于谴责的态度。我们需要认识到，对年轻人的感知编程攻击一直是不间断且无情的。我可以理解为什么这么多人被重新定义，或者，考虑到他们的年轻，从一开始就被定义为按照邪教要求的方式看待世界。邪教在其“教育”系统中，在年轻人整个成长期日复一日地接触他们的思想。感知是由接收到的信息形成的，而邪教创建的系统是一生都在下载信息，旨在引发特定的感知，进而引发特定的行为。在过去几十年中，这种现象不断扩展到新的极端，而日益增加的审查删除了其他观点和信息，为什么这不会导致大规模的感知重新定义呢？我已经描述过从摇篮到坟墓的编程，而在最近时期，从出生到成年对年轻心灵的定向已经达到了顶峰。这表现为歪曲所“教授”的内容以符合邪教议程，以及无处不在的群体思维技术，以孤立不信者并施压使其顺从。跟从羊群的倾向一直存在，但就此而言，我们确实已经进入了一个新世界。我们有父母能够看穿“Covid”骗局，却被自己的孩子告诫不要阻止他们在学校戴口罩、接受“Covid”检测或接种“疫苗”，因为害怕与众不同所带来的同伴压力后果。如果“同伴压力”不是压力去顺从群体思维，那又是什么呢？叛逆心智从不群体思维，并始终保留一套独特于他们的感知。群体思维总是以不群体思维的后果为基础。目前针对那些拒绝DNA操纵“Covid疫苗”的人所施加的虐待，就是一个有力的例子。最大的顺从压力来自那个本身正在被操纵的群体。“我被编程成为蜂群心智的一部分，所以你也必须如此。”

“Woke”在“教育”中的控制结构现在适用于每个主流组织。“教育”层级顶端的人（邪教）决定政策。这通过邪教网络强加给政府；政府将其强加给学校、学院和大学；他们的领导将政策强加给教师和学者，而教师和学者又将其强加给儿童和学生。在任何出现抵抗的层级，也许来自教师或大学讲师，他们都会被当局针对，并且经常被解雇。学生本身经常要求解雇与学生被编程去相信的叙事相悖的学者（越来越少）。一个值得深思的想法是，被邪教针对的学生竟然被编程的群体思维所吞噬，以至于他们发起抗议，要求解雇那些试图反击针对学生的人。感知颠倒的规模就是这样。我们在“Covid”编程中也看到了这一点，邪教通过精神心理学家和政府强加规则，于



商店、运输公司和企业将其强加给员工，员工又将其强加给顾客，顾客施压让“反抗者”顺从“邪教”的意志，而“邪教”正在摧毁他们及其家人。扫描社会的方方面面，你每次都会看到同样的序列。

## 无事实的“觉醒”与劫持“左翼”

比“觉醒”更有力的例子再没有了，这是一种心态，只有在由“教育”系统删除事实证据、以制造一个越来越统一的社会的情况下才成为可能。当你一无所知时，为什么要费心去管事实呢？可信历史的删除，无论在数量还是类型上，都高度相关。奥威尔说：“谁控制了过去，谁就控制了未来；谁控制了现在，谁就控制了过去。”那些控制过去认知的人控制未来的认知，而那些控制现在的人通过书写和删除历史来控制对过去的认知。当你不知道马克思主义仅在20世纪就造成了至少1亿人丧生时，你为什么要以“觉醒主义”之名反对强加马克思主义呢？观看视频并阅读报告，其中“觉醒”一代人被问及基本历史问题——这令人震惊。一项对2000人的调查发现，6%的千禧一代（大约出生于20世纪80年代初至21世纪初）认为第二次世界大战（1939-1945）是以肯尼迪总统遇刺（1963年）为开端的，十分之一的人认为撒切尔夫人当时是英国首相。她执政于1979年至1990年。我们正处于后事实时代。可证明的事实对政治正确或硅谷审查的法西斯主义毫无防御作用。事实不再重要，正如我们目睹的“新冠”骗局所见。牺牲独特性以迎合“觉醒”集体思维宗教是你所需要做的全部，而这意味着独立思考是最大的“觉醒”大忌。所有宗教都是集体思维和审查的表达，“觉醒”只是另一种宗教，其正统由集体思维和审查捍卫。被火刑柱烧死变成了在推特上被“烧死”，最终又会回到火刑柱上，因为“觉醒”的人类正在倒退回过去的时代。

所有“觉醒”颠倒中最大的，就是它的创建者和资助者。我成长于20世纪50和60年代莱斯特市议会住宅区的一个传统中左翼政治家庭——你知道的，那种挑战囤积财富的精英势力以及对言论和观点自由威胁的左翼。在那个年代，学生们上街游行捍卫言论自由，而今天的“觉醒者”却游行要求删除言论自由。这究竟是怎么回事？我们在青年和早年生活中反对的那些精英（统称为“邪教”），已经资助建立起了那个旧左翼的对立面，劫持了“品牌”，并颠倒了它曾经所代表的一切。我们有一种自称“自由”和“进步”的心态，却表现得像法西斯分子。邪教亿万富翁及其公司已资助自己控制“教育”，以确保“觉醒”灌输在儿童和青少年成长岁月中不断进行，而非“觉醒者”被孤立（又是这个词），无论他们是学生、教师还是大学教授。“邪教”已资助建立起如今庞大的全球“觉醒”组织网络，这些组织孵化并推广了邪教愿望清单上所有用于全球转型的“事业”，并将“觉醒者”变成了这些事业的要求者。有人真的认为，邪教对人类的议程与“觉醒”所期望的社会转型是一模一样（抱歉）的复制品吗？这些只是其中一些：

- **政治正确：** 邪教用来删除所有公共辩论的手段，因为它知道如果信息和证据自由流动，它就赢不了这些辩论。

- **人为导致的‘气候变化’：** 邪教试图将社会转变为全球控制的独裁统治，强加其意志于每个人生活的方方面面，‘以拯救地球’，而地球实际上并不需要拯救。

- **跨性别痴迷：** 为集体认知做准备，以接受‘新人类’，这种人类不会有性别，因为它将通过技术而非生殖方式创造。我在《人类2.0》中会有更多相关内容。

- **种族痴迷：** 邪教用来分裂和统治人口的手段，通过制造社会比以往任何时候都更种族主义的认知来引发种族分裂，而事实恰恰相反。在这方面它完美吗？不。但将今天与1960年代民权运动终结的种族隔离和种族隔离制度相比较，就是对该运动及其马丁·路德·金等灵感人物的记忆的侮辱。为什么‘反种族主义’产业（确实如此）如此受特权白人主导？

- **白人至上主义：** 这是特权白人用来妖魔化反抗暴政的贫困和被剥夺权利的白人，以边缘化和摧毁他们的标签。白人作为西方社会中按人数计算的主导种族，正被特别针对，而邪教试图按其自身形象转型西方社会。如果我们想改变一个社会，就必须削弱和破坏其最大的群体，一旦你通过利用其他群体做到了这一点，你接下来就会转而对他们做同样的事……‘然后他们来抓犹太人，我不是犹太人，所以我什么都没做。’

- **大规模移民：** 中东、非洲和亚洲的人口大规模流入欧洲，南方人口流入美国，亚洲人口流入澳大利亚，都是邪教用来稀释白人对西方社会的种族、文化和政治影响的另一种方式。白人问为什么他们的政府似乎在与他们作对，同时在政治和文化上偏向入境文化。好吧，这就是你的答案。同样，性取向为‘异性恋’的男性和女性也会问，为什么当局偏向其他性取向而反对他们。答案是一样的——这就是邪教想要的方式，出于非常险恶的动机。

这些都是邪教议程的核心部分，也是“觉醒”议程的核心部分，“觉醒”是由邪教亿万富翁和公司创建并继续以巨额资助的。如果有人开始说“巧合”，这个词应该卡在他们的喉咙里。

## 亿万富翁“社会正义战士”

乔·拜登是邪教100%拥有的资产，是“觉醒者”在白宫的代理人，只要他还能记住自己的名字，并且在他迅速下降的认知功能能维持多久，他就是。即使不摔个屁股蹲就登上飞机台阶似乎也成了挑战。他并非空壳傀儡或什么东西。从拜登就职（或邪教就职）那一刻起，他就开始签署行政命令，推动“觉醒”愿望清单。你将看到“觉醒”议程被越来越严厉地强加，因为它实际上就是邪教议程。由邪教孵化的“觉醒”组织和活动家网络，只要推动邪教想要发生的事情，就会得到极端资助。“觉醒”由亿万富翁资助以推动“社会正义”，而这些亿万富翁正是通过摧毁社会正义成为亿万富翁的。“社会正义”口号只是拆解社会正义的掩护，并由对社会正义毫不在意的亿万富翁资助。当你看到这一点时，一切都说得通。“觉醒”的主要资助者之一是邪教亿万富翁金融家乔治·索罗斯，他说：“我基本上就是为了赚钱，我不能也不看我所做之事的社会后果。”这就是同一个乔治·索罗斯，他已向其开放社会基金会全球“觉醒”网络提供了超过320亿美元，并资助了“黑人的命也是命”、向欧洲和美国的大规模移民、跨性别活动、气候变化活动、政治正确以及针对“白人至上主义”的团体，这些团体以主导安提法的特权白人暴徒形式出现。这一切是多么的骗局，而当



你正面对的是“醒悟派”（Woke）那个不加质疑、不讲事实的禁区，骗他们易如反掌。要在这些组织中得逞，你只需要少数几个内行的“邪教”特工，以及一支天真、被洗脑、见识浅薄、自恋、一无所知的大军，他们深信自己的自以为是、自以为纯洁和美德。

索罗斯及其他亿万富翁和亿万富翁公司已向“黑人的命也是命”（Black Lives Matter）及相关团体投入数亿美元，并将其推向全球观众。这一切都不是出于对黑人的关心。这些亿万富翁正是控制并剥削一个体系的人，该体系使数百万黑人陷入极度贫困和匮乏，而他们对此完全无动于衷。资助BLM的同一“邪教”网络也曾是奴隶贸易的幕后推手！“黑人的命也是命”劫持了一个几乎无人会质疑的短语，并将这一值得称赞的概念变成了分裂社会的政治武器。当BLM声称“所有生命都重要”（All Lives Matter）——这是最具包容性的表述——是“种族主义”时，你就知道BLM是个骗局。BLM及其“邪教”主子并不想结束种族主义。对他们来说，这是控制全人类的手段，不论肤色、信仰、文化或背景。摧毁核心家庭与结束种族主义有什么关系？毫无关系——但这正是BLM的目标之一，也是“邪教”的目标，我已在书中揭露数十年。从慈爱的父母身边偷走孩子，并赋予学校越来越多的权力来凌驾于父母之上，都是同一议程的一部分。BLM是一个马克思主义组织，既然“邪教”创造了马克思主义和BLM，这又怎么可能不是这样呢？BLM联合创始人帕特里斯·卡洛斯（Patrisse Cullors）在2015年的一段视频中表示，她和她的其他组织者，包括联合创始人艾丽西亚·加尔扎（Alicia Garza），都是“受过训练的马克思主义者”。这位婚后被称为帕特里斯·汗-卡洛斯（Patrisse Khan-Cullors）的女士，2021年在加州最白人聚集的地区之一购买了一套价值140万美元的住宅，该地区黑人人口仅占1.6%，至今已购买四套高端住宅，总价320万美元。多么马克思主义啊。不过，当“邪教”公司和亿万富翁已经交出了近1亿美元时，BLM的金库里肯定还有一些盈余。许多黑人可以看出，“黑人的命也是命”并非在为他们工作，而是在与他们为敌，这又是进一步的证实。黑人记者杰森·惠特洛克（Jason Whitlock）因在推特上仅仅链接到关于“马克思主义者”购房狂潮的报道而被封号，他说BLM领导人正“从这些死去的黑人男性身上赚取数百万美元，而这些人即便着火活着，他们也不会吐口水在他们身上”。

## 黑人的谎言也重要

“邪教”的资产和机构联合起来，在职业罪犯乔治·弗洛伊德（George Floyd）死亡后推动BLM。弗洛伊德曾多次入狱，包括因与他人闯入一名黑人女子家中并将枪指向她腹部的袭击。2020年，弗洛伊德被拍到在明尼阿波利斯街头被一名警察用膝盖压住脖子，随后死亡。警察的行为令人发指，但同样的技巧也被警察用于封锁期间的和平抗议者，而“醒悟派”毫无反响。作为“邪教”议程的不加质疑的支持者，“醒悟派”支持封锁和所有“新冠”胡说八道，同时攻击任何敢于反抗其名义下施加的暴政的人。法庭文件后来将包括县医学检查官安德鲁·贝克（Dr Andrew Baker）医生对弗洛伊德尸检的细节，他得出结论称弗洛伊德服用了致死量的芬太尼。这些对事实自由、不加质疑的“醒悟派”来说都无关紧要。弗洛伊德之死引发了全球反对警察暴行的抗议，并伴随着削减警察经费的呼声。把婴儿和洗澡水一起倒掉是“醒悟派”的拿手好戏。在英国女性莎拉·埃弗拉德（Sarah Everard）被谋杀之后，绿党上议院议员穆尔斯库姆的琼斯女男爵（Baroness Jones of Moulescoomb，叫“白痴国”倒更好）呼吁对所有男性实施晚上6点宵禁。这将违反禁止集体惩罚的《日内瓦战争罪公约》，但这从未出现在琼斯“白痴”女男爵那种非黑即白的“醒悟派”脑海中，她太过确信自己的自以为是，根本无法计算这些细节。许多美国城市在弗洛伊德骚乱面前削减了警察经费，在华盛顿特区，在无用的“醒悟派”市长穆里尔·鲍泽（Muriel Bowser）手下，警察预算删减了1500万美元，仅汽车劫持就上升了300%，六个月内，美国首都记录了15年来的最高谋杀率。芝加哥和其他城市也发生了同样的情况，符合“邪教”/索罗斯计划，通过削减警察、释放暴力罪犯和不追究犯罪，在街道和社区制造恐惧。这就是我多年来在书中警告即将到来的暴民统治议程。弗洛伊德被捕的明尼阿波利斯地区枪击事件较去年增加了2500%。因乔治·弗洛伊德而削减警察经费导致死亡人数大幅增加，其中许多是黑人。做出这些决定的政客的警察保护保持不变或增加，正如你从职业伪善者身上所期望的那样。“邪教”实际上并不想废除警察。它想废除对警察的地方控制权，将其移交给联邦政府，因为这些精神病患者正在推进“饥饿游戏”社会。许多乔治·弗洛伊德抗议活动演变为暴力骚乱，由“黑人的命也是命”煽动，美国各地黑人商店和企业被纵火和洗劫一空。“醒悟派”不懂反讽。如果你想要公民权利，你必须洗劫酒类商店和超市，带着一台智能电视逃跑。这是唯一的办法。

## 这不是种族战争——这是阶级战争

黑人受到特权黑人和白人的同样怀疑，并被告知他们是白人至上主义的受害者。我发现，看着特权黑人支持奴隶贸易背后的同一体系和血统网络，并重复他们特权白人（往往是亿万富翁）同伙的同样为“邪教”服务的操纵性废话，这真是令人惊异。这确实不是种族战争，而是阶级战争，肤色只是一个转移注意力的手段。黑人参议员科里·布克（Cory Booker）和黑人众议员麦克辛·沃特斯（Maxine Waters），更多“白痴国”的居民，体现了这一点。一旦你告诉人们他们是他人的受害者，你就贬低了他们对自己困境的责任感，以及他们影响自己现实和经历的能力。相反，我们得到的是：“你之所以处于这种境地，全是因为白人——反抗他们，一切就会改变。”情况不会改变。除非我们自己改变，否则我们生活中什么都不会改变。关键在于，永远不要把自己看作受害者，而要始终把自己看作现实的创造者。生活是选择与后果的简单序列。做出不同的选择，你就会创造不同的后果。你必须做出这些选择——不是“黑人的命也是命”、“醒悟派黑手党”或任何其他试图支配你生活的人。这些“醒悟派”算老几，一场情感和心理上的交通事故，也敢告诉你该怎么做？个人赋权是“邪教”及其“黑人的命也是命”最不希望黑人或任何其他人拥有的东西。他们声称在捍卫弱势群体，同时却在制造和延续弱势群体。“邪教”最噩梦般的景象是人类团结，如果他们要让黑人、白人和每个其他种族都处于经济奴役和控制之下，那么焦点就必须从他们共有的东西转移到他们可以被操纵去相信分裂他们的东西上。黑人必须被告知，他们的贫困和困境是街头那个与他们经历同样的贫困和困境的白人家伙的错。区别在于，黑人们，你们的困境是由于他，一个住在街头的、拥有“白人特权”的白人至上主义者。不要作为一个人类大家庭团结起来对抗你们共同的压迫者和镇压者——去对抗那个和你一样经济匮乏的白脸压迫者。“邪教”知道，随着其“新冠”议程进入新的极端程度，人们将会做出反应，因此它一直在到处播撒分裂的种子，以阻止对针对我们所有人的邪恶做出统一的回应。

对“白人”的种族主义攻击变得越来越过分，尤其是通过美国民主党，该党在反黑人种族主义方面有着糟糕的历史。贝拉克·奥巴马、乔·拜登、希拉里·克林顿和南希·佩洛西都在2010年罗伯特·伯德（Robert Byrd）参议员的葬礼上颂扬了他，伯德在国会拥有近60年的职业生涯。伯德是一名残忍的三K党种族主义者，也是MKUltra计划中对凯西·奥布莱恩（Cathy O’Brien）的暴力施虐者。他说他绝不会在军队中“与一个黑鬼并肩作战”，并且“宁愿死一千次”，


眼看着老荣耀被践踏在尘土中，一去不返，也不愿看到我们心爱的土地被混血种族堕落，退化为荒野中最黑暗的样本。拜登称伯德是“非常亲密的朋友和导师”。这些“觉醒”的伪君子并非反种族主义，他们是反穷人和反非其所认为阶层的人。这里是我们如今沦落到的反白人种族主义规模的例证。严肃的“觉醒”且愚蠢的《纽约时报》撰稿人达蒙·杨将白人性描述为一种“病毒”，这种病毒“和其他病毒一样，除非不再有身体可供其感染，否则不会消亡”。他继续说道：“……阻止它的唯一方法是定位它、隔离它、提取它并杀死它。”杨作为一个黑人可以说这些而毫无后果，而一个白人反过来说同样的话将面临监禁。这就是种族主义。我们有超级“觉醒”的愚蠢参议员塔米·达克沃思和马齐·希龙说，如果拜登不提名更多亚裔美国人和太平洋岛民，她们将反对他未来的内阁任命。完全不顾候选人的能力。他们长什么样？达克沃思说：“我会投票给种族少数群体，我会投票给LGBTQ，但其他任何人我都不投票。”按种族任命人员是违法的，但这对这对荒谬的搭档来说不是问题。她们说对了话，在任何情况下这都是免死金牌。

## Critical race racism

白人孩子在学校被告知他们天生就有种族主义，因为他们被教授了具有分裂性的“批判种族理论”。该理论声称法律和法律机构本质上是种族主义的，种族是一种社会建构概念，白人利用这一概念以牺牲有色人种为代价来推进其经济和政治利益。正如我们所见，白人是一种“病毒”。种族不平等源于“白人在种族之间制造的社会、经济和法律差异，以维护白人利益，这导致少数族裔社区的贫困和犯罪”。我必须把这个告诉那个睡在街头的白人。纽约东区社区学校的校长给白人家长发了一份宣言，号召他们成为“白人叛徒”并倡导完全的“白人废除”。这些人正在教你的孩子，而他们自己急需精神科医生。这所“学校”包含一张图表，列出了“八种白人身份”，从“白人至上主义者”到“白人废除”，并定义了白人必须遵循的行为，以结束“白人统治”。“觉醒”的黑人及其特权白人同伙的行为，与过去的奴隶主和像罗伯特·伯德这样的三K党种族主义者一模一样。他们过于沉溺于自身的纯洁性而看不清这一点，但事实确实如此。种族主义不是一种体型；它是一种心态，可以通过任何肤色、信仰或文化表现出来。

另一种种族骗局是“公平”。不是待遇和机会的平等——而是公平。这是一个被包装成平等的术语，而其含义却截然不同。平等的真正含义是提升，而“公平”则是向底端竞赛。所有人都处于同等贫困水平，这就是“公平”。让所有人都沉沦——这就是公平。这个邪教不希望人类家庭中的任何人获得权力，而黑人命也是命领导人，就像所有这些“反种族主义”组织一样，通过延续种族主义猖獗的印象，继续着他们特权和被宠溺的生活。你上次听到哪个“反种族主义”或“反犹太主义”组织说种族和歧视行为有所下降是什么时候？这不符合他们筹款和影响力的利益，职业足球反种族主义行动“踢出去”也是如此。两件事证实了2020年夏季的黑人命也是命暴动是邪教的创作。其一是，在同一时期，反封锁抗议因“传播‘新冠’”而受到谴责，但当局却支持黑人命也是命支持者的大规模集会。我甚至看到自欺欺人、自称医生的人说这两种抗议不一样。不——不存在的“新冠”支持封锁并攻击抗议封锁的人，而“新冠”支持黑人命也是命，并远离其抗议活动。整件事是个笑话，当反封锁抗议者（常常是粗暴地）由穿制服的口罩警察逮捕时，我们看到警察向黑人命也是命单膝下跪的怪诞景象，黑人命也是命是一个由邪教资助的马克思主义组织，支持暴力骚乱，并希望摧毁核心家庭和白人。

## He's not white? Shucks!

2021年3月，在科罗拉多州博尔德市十人被枪杀时，“觉醒”对种族的痴迷再次展露无遗。像CNN这样的邪教拥有的“觉醒”电视频道称枪手看起来是个白人，“觉醒者”在推特上惯常口诛笔伐“暴力白人”。随后枪手姓名公布为艾哈迈德·阿尔·阿里维·阿利萨，一名反特朗普的阿拉伯裔美国人，失望的叹息能在五英里外听到。不管十人死亡及其对家庭意味着什么。对这些为邪教效力的病态人物（如巴拉克·奥巴马）来说，煽动种族对立才是他们关心的全部，他利用这些死亡事件在种族基础上进一步分裂美国，这就是他为邪教做的工作。这就是那个被“种族主义”的白人美国人选为美国第一位黑人总统，并又给了他第二个任期的人。不太聪明的奥巴马因此发了横财，如今似乎对拜登政府有很大影响。尽管如此，他仍是一个受压迫的黑人和白人至上主义的受害者。这个不真诚的骗子揭示了他对黑人的蔑视，每当他对他们说话，不，是对他们说教时，他都会装出深南部阿拉巴马口音。

另一个黑人命也是命的危险信号是，如今完全“觉醒”（完全邪教）且充满美德展示的职业足球当局，让他们的球队在每场比赛前单膝下跪，以支持马克思主义的黑人命也是命。足球当局和俱乐部在球员球衣上展示“黑人命也是命”，并在球场周围的电子广告牌上闪现该名称。任何谴责这是共济会单膝下跪仪式的球迷都会受到广泛谴责，正如你从职业体育的“觉醒”美德展示者和如今完全“觉醒”的媒体那里所料到的那样。我们有反向种族主义，即你被禁止批评任何种族或文化，除了白人——对白人随便说什么都没问题。这与种族和谐与平等有什么关系？我们曾有黑人命也是命的黑人至上主义者告诉白人跪在街道上，为他们的白人至上主义道歉。表现得像过去白人至上主义奴隶主的黑人至上主义者，无法突破他们自我痴迷、种族痴迷的自我纯洁感。乔·拜登任命了种族痴迷的黑人至上主义者克里斯汀·克拉克领导司法部民权司。克拉克声称，黑人比白人拥有“更强大的精神、身体和精神能力”。如果有人颠倒这一说法，他们将受到诋毁。克拉克说对了话，所以没问题。她从未见过黑白情况中黑人形象不是美德受害者的情形，而她领导着民权司，民权司应该一视同仁，否则就不是民权。叛逆心智的另一种认知：如果某事或某人是邪教议程的一部分，那么无论发生什么，“觉醒”政府和媒体都会支持他们。如果不是，他们就会受到谴责和审查。事情真的就这么简单，因此种族主义者克拉克依然兴盛，尽管（不，是因为）她的种族主义。

## The end of culture

拜登政府充满了这种种族、文化和经济偏见，因为邪教要求人类家庭分裂成互相敌对的派系。我们现在看到种族隔离的毕业典礼，而且一切，但一切，都通过被感知的“种族主义”视角来定义。我们有“种族主义”数学、“种族主义”食物，甚至“种族主义”植物。伦敦世界著名的邱园表示，它正在更改植物和花卉的标签，告诉其疫情前每年超过两百万的访客他们有多种族主义。邱园馆长理查德·德弗雷尔表示，这是在一位名叫阿杰·查布拉的演员（他了解甘蔗如何与奴隶制相关联）接近他们后，为“快速去殖民化馆藏”所做努力的一部分。它们是植物，你们这些白痴。“去殖民化”在“觉醒”手册中实际上意味着用其心态对社会进行殖民，并进而由邪教进行殖民。我们正在目睹一种新的中国式“文化大革命”，这对一切的成功至关重要。




马克思主义接管。我们的文化过去和传统必须被扫除，以便建设一个更好的新文化。觉醒派对西方文化长期支柱（包括历史纪念碑和取消历史人物）的攻击，正是中国毛泽东革命中发生的事情，该革命“清除了中国社会中资本主义和传统元素的残余”，并将毛泽东主义确立为主导意识形态。要了解中国，请看今天的西方世界；要了解“主导意识形态”，请看觉醒派。更好的是，看看马克思主义或毛泽东主义。“新冠”骗局专门旨在摧毁艺术和西方文化的所有元素，从人们在酒吧或餐馆聚会，到关闭剧院、音乐场馆、体育场馆、礼拜场所，甚至禁止*唱歌*。摧毁西方社会也是为什么除了基督教之外，任何宗教的批评都被禁止，而基督教再次是主导宗教，就像白人是数量上占主导地位的种族一样。基督教可能正在迅速消退，但其历史和传统贯穿西方社会的方方面面。删除支柱，其他结构将随之而来，直到整个东西崩溃。我说这话时并不是在为基督教辩护的基督徒。我没有宗教。这只是一个事实。为此，基督教本身已被变成觉醒派，以迎来自己的垮台，其行列中充斥着“变革推动者”——明知和不知情的——在各个层级，包括教皇方济各（*肯定知道*）和毫无头绪的坎特伯雷大主教贾斯汀·韦尔比（可能不知道，但谁能肯定呢？）。觉醒派试图通过“交叉性”协调对西方文化、传统和生活方式的攻击，交叉性被定义为“多种形式的歧视（如种族主义、性别歧视和阶级歧视）的影响以复杂、累积的方式结合、重叠或交叉，尤其是在边缘化个人或群体的经历中”。看穿奥威尔式的觉醒话语，这意味着协调不同群体为共同事业，推翻自由和自由主义价值观。

公共机构的整个结构已被觉醒派渗透——各级政府、政党、警察、军队、学校、大学、广告、媒体和工会。这种可憎之事通过邪教网络实现，即任命觉醒者担任权力职位，并通过恐吓、孤立和威胁工作来迫使非觉醒者就范。许多人在“社会正义”觉醒者缺乏同理心的恶毒敌意以及懦夫、没骨气的雇主渴望炫耀其觉醒程度的背景下被解雇。今天，公司充斥着觉醒者，尤其是硅谷的公司。讽刺的是，在顶层，他们根本不觉醒。他们只是在利用其邪教主人创造和资助的心态来审查和奴役，而觉醒者为他们欢呼，直到轮到他们。因此，觉醒的“自由派左翼”是传统自由派左翼的颠倒。基于权力和财富分配的正义运动已被身份政治运动取代。真正的传统左翼绝不会接受今天那些滥用公平和正义的亿万富翁的钱，而亿万富翁也不会想资助那个真正的左翼。这样做不符合他们的利益。过去，舆论分歧在于有产者和无产者。这一切都因邪教操纵和资助的身份政治而改变。今天，舆论分歧在于觉醒者和非觉醒者，而非收入阶层。邪教公司及其亿万富翁可能已将财富差距推向灾难性的不公正水平，但只要他们说觉醒派的语言，向觉醒网络分发金钱并审查敌人，他们就是“我们自己”。那些对不公正毫不在乎的亿万富翁正在嘲笑他们，笑得肚子疼。觉醒者甚至远远不够自我意识，看不到这一点。转变后的“左翼”动态意味着，那些喋喋不休谈论“社会正义”的觉醒者，是由那些在全球范围内摧毁社会正义的亿万富翁资助的。这就是他们成为亿万富翁的原因。

## 气候骗局

没有什么比人为造成的全球变暖骗局更全面地概括我所说的内容了。多年来，我在书中详细说明过，邪教特工和组织从气候骗局一开始就是启动推动者。为此专门打造的工具是罗马俱乐部，由邪教于1968年建立，洛克菲勒家族和罗斯柴尔德家族始终深度参与。他们的代理人莫里斯·斯特朗，一名加拿大石油百万富翁，于1992年在巴西里约热内卢主持了地球峰会，在那里，全球“绿色运动”在邪教的引导下真正开始扩张。地球峰会通过邪教创建和拥有的联合国建立了21号议程，利用人为造成气候变化的幻觉，为转型全球社会以拯救世界免受气候灾难提供理由。这是一个无问题-反应-解决方案，通过政府、媒体、学校和大学出售，整整几代人被吓得相信，世界将在他们有生之年终结，除非老年人强加给他们的东西通过彻底重组一切运作方式来停止。冷静点，孩子们，这全是个骗局。这种重组正是邪教议程所要求的（纯属巧合，当然）。今天，这被赋予了代号“大重启”，这只是21号议程及其关联的2030号议程的更新术语。后者也通过联合国管理，并于2015年由大会投票通过。21号和2030号都寻求对所有资源和食物的集中控制，直到落在你自己土地上的雨滴。以下是1992年建立的21号议程的一些要求。看看你是否认得出今天正在出现的这个社会：

- 终止国家主权
- 国家对所有土地资源、生态系统、沙漠、森林、山脉、海洋和淡水；农业；农村发展；生物技术；并确保“公平”的规划和管理
- 国家“定义”商业和金融资源的作用
- 废除私有财产
- “重组”家庭单位（参见BLM）
- 由国家抚养儿童
- 人们被告知他们的工作是什么
- 对行动的重大限制
- 创建“人类定居区”
- 大规模重新安置，因为人们被迫离开他们居住的土地
- 教育简化
- 为追求上述所有目标而进行的大规模全球人口减少

联合国被创建为世界政府的特洛伊木马。鉴于气候骗局对促成这一结果至关重要，你会预期联合国会参与。哦，它当然参与了。联合国正在以“气候变化”为由推动21号议程和2030号议程，同时通过其政府间气候变化专门委员会（IPCC）推动气候骗局，IPCC是世界上最腐败的组织之一。自IPCC开门营业的第一天起，它就一直在凶猛且不断地撒谎，而全球媒体则不加质疑地听信其每一句虚伪之词。绿色运动完全是觉醒派，自从被邪教收编以来，早已失去了其原有的环保关注。对“全球变暖”的执念删除了其价值观，搞乱了它的头脑。多年来，我每周享受几次美丽的乡村散步，在那里我经历了一个我所说的小例子。小路延伸到田野和森林中，你感觉与自然世界融为一体。然后，一个名为“汉普郡和怀特岛野生动物信托”的“绿色”组织接管了部分土地，并开始砍伐大量树木，包括成熟的树木，以安装一道可怕的、明亮的钢制“这是我们的，禁止进入”围栏，破坏了这个美丽地方的整个氛围。没有一个对自然有感觉的人会那样做。日复一日，我听着电锯声行走，一棵我非常欣赏的壮丽成熟垂柳在树干底部被砍倒。当我质问一个穿着绿色衬衫（当然）的觉醒年轻女孩关于这种破坏行为时，她回答说：“这是垂柳——它会长回来的。”这就是人们今天向汉普郡和怀特岛野生动物信托以及许多其他“绿色”组织捐款时所支付的东西。这不是我认识的环保运动，相反，它已成为一个支持系统——如同灭绝反抗——为一个非常黑暗的议程服务。





## 私人喷气机与气候正义

由邪教控制、比尔·盖茨资助的世界经济论坛及其创始人克劳斯·施瓦布，是格蕾塔·桑伯格崛起的幕后推手，旨在利用年轻人推动气候议程，她受邀在……联合国向世界发表讲话。

施瓦布于2020年出版了一本书《Covid-19：大重启》，他在书中利用“Covid”骗局和气候骗局，勾勒出一个源自《21世纪议程》和《2030年议程》的新社会。

比尔·盖茨于2021年初紧随其后，他从“毁灭世界”的忙碌中抽出时间，出版了一本以自己名义撰写的关于如何拯救世界的书。

盖茨乘坐私人喷气机环球飞行，并承认：“我可能是地球上温室气体足迹最高的人之一……仅我个人的飞行就巨大无比。”

他还竞标了地球上最大的私人喷气机运营商。

其他乘坐私人喷气机的气候变化“拯救者”还包括美国气候问题特别总统使者约翰·克里，以及演员莱昂纳多·迪卡普里奥，一位“专注气候变化的联合国和平使者”。

这些人胡说八道到足以垄断粪肥市场。

不过，我们不能持怀疑态度，因为盖茨的那本书《如何避免气候灾难：我们拥有的解决方案与所需的突破》，是一次真诚保护世界的尝试，而非一个超级精神病患者为出售其主宰者对人类的计划而明显抛出的粪堆。

盖茨的书和克劳斯·施瓦布的另一本粪堆之作，可能出自同一人之手，很可能确实如此。

两者都利用“气候变化”和“Covid”作为其新社会的借口，而巧合的是，邪教的世界经济论坛以及比尔和梅琳达·盖茨基金会推动气候骗局，并举办了“201事件”，以一次“模拟”抢先预演了几周后将在人类身上真实上演的“冠状病毒”骗局。

不出所料，英国“王室”正通过查尔斯王子和他那无能的儿子威廉王子推动“重启”，后者表示我们必须“重置与自然的关系以及作为物种的发展轨迹”，以避免气候灾难。

令人惊叹的是，有多少“Covid”和“气候变化”控制体系的推动者与盖茨和世界经济论坛有联系。

一项在2021年初发表的“研究”声称，为了拯救地球，未来十年内二氧化碳排放量必须大约每两年下降一次，降幅相当于一次全球封锁。

这项“研究”出现在同一时期，施瓦布一伙人在一段视频中声称，摧毁数十亿人生活的封锁是好事，因为它们让地球变得“更安静”，环境噪音更少。

面对公众对这种傲慢、缺乏共情的愚蠢行为的强烈反弹，他们删除了该视频。

不过，你可以看出他们要走向何方。

英国东安格利亚大学泰德尔气候变化研究中心教授科琳·勒克雷是这项气候封锁研究的首席作者，她还为……世界经济论坛撰稿。

盖茨在“他的”书中呼吁改变“经济的方方面面”（邪教长期的议程），并让人类食用合成“肉类”（我在我的书中有预测），同时淘汰牛和其他农场动物。

澳大利亚电视主持人兼评论员艾伦·琼斯描述了，如果按照要求到2030年减排35%、到2050年净零排放，仅澳大利亚的农场动物将面临什么：

好吧，我们来看看农业，农业的总排放量约为7500万吨二氧化碳当量。现在减少35%，就得降到5000万吨，我算过。所以，例如，如果有150万头牛，到2030年就得减少52.5万头，九年时间，也就是每年减少5.8万头牛。肉牛群有3000万头，减少35%，就是1050万头，这意味着从现在到2030年，每年得淘汰120万头牛。这简直是疯了！有7500万只羊。减少35%，就是2600万只羊，几乎每年300万只。所以根据《巴黎协定》，超过3000万头畜牲、奶牛、牛、猪和羊将被淘汰。未来十年，每分钟每小时都有超过8000头，这些人知道自己在说什么吗？

显然，在活动家、政客和行政人员层面，他们并不知道。邪教知道；那就是它想要的结果。我们面临的不仅仅是对人类的战争。动物和自然世界正在成为目标，自“Covid”骗局开始以来，我一直在说，该计划最终是要声称“致命病毒”能够从动物（包括农场动物和家养宠物）传播给人类。

就在本书即将投产之前，出现了这样一个新闻：“俄罗斯注册全球首款猫狗Covid-19疫苗，斯普特尼克V研发者警告宠物和农场动物可能传播病毒”。

报道称，“顶尖科学家警告说，这种致命病原体可能很快开始在家庭和农场传播”，“下一阶段是农场和家养动物的感染”。

了解结果，你就会看清过程。想想那对动物意味着什么，并留意一个术语：人畜共患病或人畜共患传染病，即在动物和人类之间传播的疾病。

邪教想要打破动物与人类之间的联系，就像它打破人与人之间的联系一样。农场动物符合邪教将食物从天然转变为合成的议程。

## 赋予生命的气体正在杀死我们

极少有比将二氧化碳谴责为危险污染物更大的邪教颠倒例子了，而二氧化碳正是赋予生命的气体。没有它，自然世界将死去，我们也都会死去。我们吸入氧气，呼出二氧化碳，而植物产生氧气并吸收二氧化碳。这是一种完美的共生关系，邪教出于我将在最后两章中阐述的原因，想要瓦解这种关系。盖茨、施瓦布、其他邪教操盘手和毫无头脑的重复者，希望世界在2050年之前至少实现“碳中和”，而且越早越好。“零碳”是那些呼吁“零Covid”的疯子们的呐喊，而我们已经实现了零Covid。这些碳排放目标将按照邪教的计划使世界去工业化——即后工业、后民主社会——而所谓的可再生能源，如太阳能和风能，远远无法满足人类的能源需求，停电和寒冷将不可避免。得克萨斯州居民在2021年冬天领教了这一点，当时一场暴风雪使风力涡轮机和太阳能板停止工作，灯光熄灭，供水系统依赖电力，水也断了。盖茨希望一切都由电力驱动，以确保他的主宰者随时拥有“杀人开关”，可以停止所有人类活动、移动、烹饪、供水和温暖。气候谎言颠倒得如此荒谬，以至于它声称我们必须紧急减少二氧化碳，而我们*并不拥有足够的二氧化碳*。

大气中的CO2浓度略高于400ppm，而植物生长的最佳浓度是2000ppm，当浓度降至接近150ppm时，自然世界就开始死亡，我们也将随之死亡。它在1880年夏威夷的一次测量中曾降至低至280ppm，随着工业化，到2019年上升至413ppm，这就是为什么地球在工业时期变得*更绿*了。那么，精神病患者盖茨不仅满足于阻止CO2上升，这有多疯狂？他正在资助技术，将其从大气中抽出。原因将不言而喻。工业时代并非通过CO2毁灭世界，而是扭转了潜在的灾难性CO2持续下降趋势。绿色和平组织的联合创始人、科学家帕特里克·摩尔于1986年离开绿色和平，并揭露了绿色运动的恐吓和谎言。他说，5亿年前大气中的CO2含量是今天的*17倍*，且数亿年来水平一直在下降。在过去1.5亿年里，地球大气中的CO2水平下降了*90%*。摩尔说，当人类开始从化石燃料中释放二氧化碳时，我们已处于“距离午夜38秒”，从这个意义上说：“人类是[地球的]救赎。”摩尔指出，化石燃料排放的CO2只有一半留在大气中，我们应该记住，所有从烟囱排出、被告知是二氧化碳的污染，实际上根本不是那种东西。那是污染。二氧化碳是一种无色气体。

普林斯顿大学物理学教授、长期担任政府气候顾问的威廉·哈珀，强调了为实现最大生长和粮食生产所需的CO2不足。温室种植者添加二氧化碳可不是为了好玩。他说，过去100年里的大部分升温，在地球从“小冰期”的极寒时期进入自然变暖周期后，到1940年就已经结束。哈珀说，1988年作为升温高峰年份，可以用“超级厄尔尼诺”来解释，这是太平洋的一种自然周期性变暖，与“气候



change'。他说，CO2 的影响可以比作用红色油漆粉刷墙壁，一旦涂了两三遍，无论你再多涂多少，墙壁都不会变红多少。他说，CO2 上升的几乎所有影响都已经发生，现在大气中的含量需要翻倍才能使温度升高一度。气候骗局制造者知道这一点，他们编造了最荒谬复杂的一系列“反馈”循环，试图克服这一相当毁灭性的事实。你听到傀儡格蕾塔对反馈循环侃侃而谈，一无所知，这就是原因。

## 太阳影响温度？不，你这个气候否认者

还有些荒谬之处值得思考：气候图表显示，温度上升并不跟随 CO2 上升，恰恰相反，两者之间有大约 800 年的滞后。如果我们从当前时间往回推 800 年，就会来到中世纪温暖期，那时气温比现在高，却没有任何工业化，随后是小冰期，气温骤降。世界在许多气候记录开始时，仍在从这些世纪的严寒中走出来，这使得一再重复的“自有记录以来最热的一年”这句话在没有可比性的情况下毫无意义。小冰期最冷的时期与太阳黑子活动最低期相吻合，当时太阳活动最不活跃。真正的科学家对此不会感到丝毫惊讶，因为这证实了一个显而易见的事实：地球温度受太阳活动规模及其随后释放的能量影响；但你上次听到气候骗局制造者谈论太阳作为地球温度来源是什么时候？？一切都必须聚焦于 CO2，而 CO2 仅占所谓温室气体的 0.117%，其中仅有一小部分是由人类活动产生的。其余都是自然的。那些温室气体中有 90% 以上是水蒸气和云（图 9）。我说，禁止水汽吧。你有没有注意到，气候骗局制造者不再使用北极熊作为他们的宣传形象了？那是因为，北极熊社群远非灭绝，反而是稳定或繁荣的。

美国气象学家、天气预报员和气候谎言的直言不讳的批评者乔·巴斯塔迪（Joe Bastardi）在他的书《气候编年史》（The Climate Chronicles）中记录了，被宣称为气候变化证据的天气模式和事件，在工业化之前很久就已经发生：“之前自然发生的事情正在再次发生，考虑到气候的周期性是由于行星的设计，这是可以预料的。”如果你读过我其他书中关于气候骗局的详细背景，你会摇头，想知道怎么有人会相信这些垃圾，这些垃圾催生了一个基于绝对废话的万亿美元产业（参见 HIV 导致艾滋病和 SARS-CoV-2 导致“Covid-19”）。气候和“Covid”有很多共同点，因为它们有相同的来源。它们都有矛盾的“万能因素”，即一切都通过引用它们来解释。天热——“是气候变化”。天冷——“是气候变化”。我流鼻涕了——“是 Covid”。我没流鼻涕——“是 Covid”。不流鼻涕必须是“Covid”的症状。一切皆是，而不流鼻涕尤其危险，如果你是个慢走者。为了展示极度的厚颜无耻，我举个剑桥大学的“研究”例子，它竟然把“Covid”与“气候变化”联系起来。这迟早要发生。他们得出结论，气候变化在“Covid-19”从动物传播给人类中发挥了作用，因为……等等……我没开玩笑……两个群体因为人口增长而被迫更接近。嗯，就是这样。整个论据的基础是“蝙蝠是 SARS-CoV-1 和 SARS-CoV-2 的可能人畜共患病起源”。嗯，它们不是。它们与这无关。除了蝙蝠不是起源，因此“气候变化”对蝙蝠的影响无关紧要之外，我对他们的学术洞察力感到敬畏。没有他们，我们会怎样？肯定不会是现在这个样子。

![](img/5498538abfbc161f2b27122e7d4df441_584_0.png)

图 9：认为生命之气正在灾难性地改变气候的想法，是对脑细胞活动的侮辱。

关于天气的另一点是，气候改造现在已经非常先进，并非每一次重大天气事件都是自然的——地震也一样。我在这本和其他书中详细介绍过这个主题。中国公开计划迅速扩大其天气改造计划，其中包括改变面积超过印度一倍半的地区的气候。中国在 2008 年北京奥运会期间使用天气操纵来确保天空晴朗。我引用过美国军事文件，详细说明如何将天气操纵作为战争武器，他们在 1960 年代和 70 年代的越南冲突中就这么做了，通过“教皇行动”（Operation Popeye）操纵季风雨水用于军事目的。如果天气改造不可能，为什么会有关于天气改造的国际条约？当然是可能的。天气是充满能量的信息，它是可以改变的。

## 气候骗局是如何实施的？看“Covid”

如果你能让数十亿人相信一个不存在的“病毒”，你就能让他们相信人为造成的气候变化也不存在。两者都被“邪教”用来按照其长期计划的方式转型全球社会。两个骗局的实施方式几乎完全相同。首先，你宣布谎言是事实。有一个你称之为 SARS-CoV-2 的“病毒”，或者人类通过他们的行为正在使地球变暖。接下来，通过邪教网络，这成为政府、学术界和科学政策与信念的基础。那些重复口号的人会得到大额资助，以产生证实叙述为真的研究，并不断添加更多“症状”，使“病毒”/“气候变化”听起来更可怕。挑战叙述的科学家和研究人员会被撤销资助，职业生涯被毁。媒体将谎言宣传为不容置疑的真理，并审查持有不同观点或证据的人。很大一部分人相信他们被告知的内容，因为谎言变成了“众所周知”的事情，而信奉的大众会攻击那些有独立思想的人。这种技术在人类历史上被无休止地使用。“Wokers”是气候谎言和“Covid”法西斯主义最大的推动者，因为他们的思想被邪教所拥有；他们的自我正义和自我纯洁感无边无际；他们生活在一个现实泡沫中，在那里事实无关紧要，只会妨碍“看而不见”。

贯穿这一切，如同蓝奶酪中的纹理，是对信息的控制，这意味着对认知的控制，这意味着对行为的控制，合起来意味着对人类社会的控制。邪教拥有全球媒体和硅谷法西斯分子，原因很简单：它必须如此。如果不控制信息，它就无法控制认知，进而无法控制人类社会。审视邪教议程的每一个方面，你会发现，任何支持其引入的东西都从不被审查，而任何反击的东西总是被审查。我再说一遍：那些明知自己在做什么的精神病患者必须接受纽伦堡审判，那些服从命令的人必须跟在他们后面，走进同一个被告席。“我只是服从命令”第一次没用，现在也不能用。必须在全世界各地，在公众陪审团面前，为政客、政府官员、警察、顺从的医生、科学家和病毒学家，以及所有邪教特工，如 Gates、Tedros、Fauci、Vallance、Whitty、Ferguson、Zuckerberg、Wojcicki、Brin、Page、Dorsey，整个该死的一群人——包括，不，尤其是那些精神病心理学家——举行纽伦堡审判。没有他们，以及那些重复他们谎言的脑残、没骨气的记者的借口，这一切都不可能发生。任何人都不能被允许逃脱对他们对人类种族造成的心理和经济末日审判。

至于那些顺从、不加质疑的广大人类，以及那些自我沉溺、自以为是的“无知的 Wokers”……别跟我提。愿上帝保佑他们的孩子。愿上帝保佑他们的孙辈。愿上帝保佑他们。





## 第九章

### 我们必须要有它？那它是什么？

> 好吧，我不会退缩。不，我不会退缩。你可以把我放在地狱之门。但我不会退缩  
> 汤米·佩蒂

我现在将专注于那些进行基因操纵的‘Covid疫苗’，它们不符合美国疾病控制与预防中心（CDC）对疫苗的官方定义：‘一种能刺激人体免疫系统产生针对特定疾病免疫力，从而保护人体免受该疾病侵害的产品。’基于此，‘Covid疫苗’并非疫苗，因为其制造商甚至声称它们不能阻止感染或传播。

相反，它们是一场多层阴谋的一部分，旨在改变人体的本质以及‘人类’的含义，并大幅削减人类人口。我将称之为Human 1.0的东西正处于变成Human 2.0的边缘，原因极其险恶。在详细介绍‘Covid疫苗’之前，先了解一些关于疫苗的一般背景。

政府监管机构不测试疫苗——制造商才测试——而且制造商控制哪些数据被披露，哪些不被披露。美国儿童在六岁前要接种50剂疫苗，到十九岁要接种69剂，而整个联合接种计划的效果从未经过测试。在大规模疫苗时代，自身免疫疾病（即免疫系统攻击自身身体）急剧增加，儿童和年轻人的总体疾病也随之上升。疫苗针对免疫系统，这怎么可能不是这种情况呢？美国政府在1986年《全国儿童疫苗伤害法案》（NCVIA）中赋予大制药公司疫苗死亡和伤害的起诉豁免权，从那以后，政府（纳税人）一直在为大制药疫苗的后果提供赔偿资金。这些犯罪和撒旦的药业巨头不会亏本，疫苗接种计划自1986年以来正是因此大幅增加。没有动力让疫苗变得安全，而引入越来越多疫苗赚钱却有巨大动力。即使面对证明疫苗责任极其苛刻的标准，并且政府控制着挑战赔偿的听证会，疫苗法庭迄今已赔付超过40亿美元。这些就是我们被告知是安全的疫苗，而像扎克伯格这样的精神病患者会审查说相反的话的帖子。该豁免法甚至以疫苗本质上是‘不可避免地不安全’的裁决为理由。

查看疫苗的成分，如果你是初次接触这些内容，你会震惊不已。他们把这些东西放进儿童的身体里？？什么？？试试铝，一种与痴呆症相关的脑毒素，堕胎胎儿组织，以及用于防腐尸体的甲醛。世界著名铝专家Christopher Exley关于疫苗中铝对健康影响的研究，在英国基尔大学开始接受比尔和梅琳达·盖茨基金会资助后被叫停。研究一下疫苗‘根除’的疾病何时开始下降，你会发现下降早在疫苗推出之前就开始了。有时下降甚至在疫苗推出后趋于平稳。像猩红热这样没有疫苗的疾病，也因环境和其他因素以同样的方式下降。一个完美的例子是脊髓灰质炎疫苗。脊髓灰质炎始于铅砷酸盐首次作为杀虫剂喷洒，残留物留在食品中。喷洒始于1892年，第一场美国脊髓灰质炎流行病于1894年在佛蒙特州出现。简单的答案是停止喷洒，但由洛克菲勒创建的大制药公司有个更好的主意。脊髓灰质炎被认定是由脊髓灰质炎病毒引起的，该病毒‘人与人之间传播，并可感染人的脊髓’。铅砷酸盐被致命的DDT取代，DDT通过损害大脑和中枢神经系统产生同样的导致瘫痪的效果。当DDT减少并随后被禁用时，脊髓灰质炎急剧下降，但疫苗却仍因它并未做到的事情而获得功劳。今天，脊髓灰质炎的最大原因远非别的，正是比尔·盖茨推广的疫苗。疫苗正义运动者Robert Kennedy Jr（被邪教暗杀的美国司法部长Robert Kennedy之子）写道：

2017年，世界卫生组织（WHO）不情愿地承认，全球脊髓灰质炎的激增主要是疫苗毒株。刚果、阿富汗和菲律宾最可怕的流行病都与疫苗有关。事实上，到2018年，全球70%的脊髓灰质炎病例都是疫苗毒株。

疫苗为邪教控制的盖茨和大制药公司带来巨额财富，同时破坏民众的健康和免疫系统。我们通过一家位于印度的国际英语电视台WION（世界即一体新闻）的报道，一窥大制药卡特尔背后的心态，该报道揭露了美国药企辉瑞在其‘Covid疫苗’方面的非凡行为。WION报道称，辉瑞对阿根廷、巴西等国提出了惊人的要求，以换取其‘疫苗’。这些要求包括免受起诉（即使是辉瑞的疏忽）、政府保险以保护辉瑞免受诉讼，以及将该国的主权资产（包括阿根廷的银行储备、军事基地和大使馆建筑）作为抵押品移交。辉瑞对巴西提出了同样的要求，形式是放弃其海外资产的主权；豁免辉瑞受巴西法律约束；并赋予辉瑞免受所有民事责任的豁免权。这是一款在政府资助下开发的‘疫苗’。大制药公司是邪教的产物，是化身的恶魔，所有人都应该被发往纽伦堡的门票。

### 幽灵‘疫苗’对抗幽灵‘疾病’

我将揭露‘Covid疫苗’的欺诈，然后阐述更广泛的背景，解释为什么邪教要为全球每个男人、女人和孩子接种一种所谓的‘新疾病’的疫苗，即使按照世界卫生组织和约翰斯·霍普金斯大学那令人作呕的操纵数据，该疾病的生存率也高达99.77%（或更高）。根据斯坦福流行病学家John Ioannidis博士的说法，‘感染’与‘死亡’的比例是0.23%到0.15%，尽管估计各异，但危险依然微乎其微。我说，如果说实话，虚假感染与虚假死亡的比例是零。不管我在这里和在《答案》中提出的所有证据（即不存在‘病毒’），让我们暂时关注一下那个0.23%的死亡率数字。该数字包括全球所有那些使用一种并非检测‘病毒’的检测呈阳性，然后在28天甚至更长时间内死于任何其他原因——任何其他原因的人。现在从0.23%中减去全球数据表上所有那些虚幻的‘Covid’死亡。你觉得还会剩下什么？零。对于所谓的冠状病毒，从未成功开发出疫苗。它们都在动物测试阶段失败了，因为它们会导致对声称要防范的事物产生过敏反应，并使疾病的影响远为严重。这次，邪教控制的疫苗公司通过跳过动物试验、直接对人进行试验，并将公众推广前的‘试验’时间缩短到尽可能短的方式，绕过了这个问题。通常开发疫苗需要五到十年或更长时间，而这些疫苗仍然会对许多人造成可证明的伤害，这还不包括从未被官方与疫苗联系起来的长期影响。‘Covid’非疫苗是从零开始在短短几个月内正式生产并获批的，部分原因是（a）它们在‘Covid’骗局开始之前就已开发，（b）它们基于计算机程序而非天然来源。官方非试验如此之短，以至于政府机构只给予紧急批准而非全面批准。‘试验’甚至尚未完成，直到试验完成之前无法获得全面批准。公众‘Covid疫苗接种’实际上是试验的延续。药企‘试验’预计要到2023年才结束，到那时很多人将会死去。政府机构给予紧急批准所依据的数据，是由大制药公司本身以辉瑞/BioNTech、阿斯利康、莫德纳、强生等形式提供的，and



同样，所有疫苗也是如此。紧急使用授权的本质意味着药企无需证明该‘疫苗’是‘安全有效’的。在临床试验远未完成的情况下，他们又如何能证明？政府监管机构只需相信它们可能是安全有效的。在没有名副其实的测试的情况下让产品流通，这是一种犯罪式的操纵。发放该授权的机构充斥着与大制药公司有关联的插班人员，他们为大制药公司（这个邪教）的利益行事，而非为公众，他们根本不在乎公众。

## More human lab rats

‘Covid vaccines’ produced in record time by Pfizer/BioNTech and Moderna employ a technique never approved before for use on humans. They are known as mRNA ‘vaccines’ and inject a synthetic version of ‘viral’ mRNA or ‘messenger RNA’. The key is in the term ‘messenger’. The body works, or doesn’t, on the basis of information messaging. Communications are constantly passing between and within the genetic system and the brain. Change those messages and you change the state of the body and even its very nature and you can change psychology and behaviour by the way the brain processes information. I think you are going to see significant changes in personality and perception of many people who have had the ‘Covid vaccine’ synthetic potions. Insider Aldous Huxley predicted the following in 1961 and mRNA ‘vaccines’ can be included in the term ‘pharmacological methods’:

> There will be, in the next generation or so, a pharmacological method of making people love their servitude, and producing dictatorship without tears, so to speak, producing a kind of painless concentration camp for entire societies, so that people will in fact have their own liberties taken away from them, but rather enjoy it, because they will be distracted from any desire to rebel by propaganda or brainwashing, or brainwashing enhanced by pharmacological methods. And this seems to be the final revolution.

Apologists claim that mRNA synthetic ‘vaccines’ don’t change the DNA genetic blueprint because RNA does not affect DNA only the other way round. This is so disingenuous. A process called ‘reverse transcription’ can convert RNA into DNA and be integrated into DNA in the cell nucleus. This was highlighted in December, 2020, by scientists at Harvard and Massachusetts Institute of Technology (MIT). Geneticists report that more than 40 percent of mammalian genomes results from reverse transcription. On the most basic level if messaging changes then that sequence must lead to changes in DNA which is receiving and transmitting those communications. How can introducing synthetic material into cells not change the cells where DNA is located? The process is known as transfection which is defined as ‘a technique to insert foreign nucleic acid (DNA or RNA) into a cell, typically with the intention of altering the properties of the cell’. Researchers at the Sloan Kettering Institute in New York found that changes in messenger RNA can deactivate tumour-suppressing proteins and thereby promote cancer. This is what happens when you mess with messaging. ‘Covid vaccine’ maker Moderna was founded in 2010 by Canadian stem cell biologist Derrick J. Rossi after his breakthrough discovery in the field of transforming and reprogramming stem cells. These are neutral cells that can be programmed to become any cell including sperm cells. Moderna was therefore founded on the principle of genetic manipulation and has never produced any vaccine or drug before its genetically-manipulating synthetic ‘Covid’ shite. Look at the name – Mode-RNA or Modify-RNA. Another important point is that the US Supreme Court has ruled that genetically-modified DNA, or complementary DNA (cDNA) synthesized in the laboratory from messenger RNA, can be patented and owned. These psychopaths are doing this to the human body.

Cells replicate synthetic mRNA in the ‘Covid vaccines’ and in theory the body is tricked into making antigens which trigger antibodies to target the ‘virus spike proteins’ which as Dr Tom Cowan said have never been seen. Cut the crap and these ‘vaccines’ deliver self-replicating synthetic material to the cells with the effect of changing human DNA. The more of them you have the more that process is compounded while synthetic material is all the time self-replicating. ‘Vaccine’-maker Moderna describes mRNA as ‘like software for the cell’ and so they are messing with the body's software. What happens when you change the software in a computer? Everything changes. For this reason the Cult is preparing a production line of mRNA 'Covid vaccines' and a long list of excuses to use them as with all the 'variants' of a 'virus' never shown to exist. The plan is further to transfer the mRNA technique to other vaccines mostly given to children and young people. The cumulative consequences will be a transformation of human DNA through a constant infusion of synthetic genetic material which will kill many and change the rest. Now consider that governments that have given emergency approval for a vaccine that's not a vaccine; never been approved for humans before; had no testing worth the name; and the makers have been given immunity from prosecution for any deaths or adverse effects suffered by the public. The UK government awarded permanent legal indemnity to itself and its employees for harm done when a patient is being treated for 'Covid-19' or 'suspected Covid-19'. That is quite a thought when these are possible 'side-effects' from the 'vaccine' (they are not 'side', they are effects) listed by the US Food and Drug Administration:

Guillain-Barre syndrome; acute disseminated encephalomyelitis; transverse myelitis; encephalitis; myelitis; encephalomyelitis; meningoencephalitis; meningitis; encephalopathy; convulsions; seizures; stroke; narcolepsy; cataplexy; anaphylaxis; acute myocardial infarction (heart attack); myocarditis; pericarditis; autoimmune disease; death; implications for pregnancy, and birth outcomes; other acute demyelinating diseases; non anaphylactic allergy reactions; thrombocytopenia; disseminated intravascular coagulation; venous thromboembolism; arthritis; arthralgia; joint pain; Kawasaki disease; multisystem inflammatory syndrome in children; vaccine enhanced disease. The latter is the way the 'vaccine' has the potential to make diseases far worse than they would otherwise be.

UK doctor and freedom campaigner Vernon Coleman described the conditions in this list as ‘all unpleasant, most of them very serious, and you can’t get more serious than death’. The thought that anyone at all has had the ‘vaccine’ in these circumstances is testament to the potential that humanity has for clueless, unquestioning, stupidity and for many that programmed stupidity has already been terminal.

## An insider speaks

Dr Michael Yeadon is a former Vice President, head of research and Chief Scientific Adviser at vaccine giant Pfizer. Yeadon worked on the inside of Big Pharma, but that did not stop him becoming a vocal critic of ‘Covid vaccines’ and their potential for multiple harms, including infertility in women. By the spring of 2021 he went much further and even used the no, no, term ‘conspiracy’. When you begin to see what is going on it is impossible not to do so. Yeadon spoke out in an interview with freedom campaigner James Delingpole and I mentioned earlier how he said that no one had samples of ‘the virus’. He explained that the mRNA technique originated in the anti-cancer field and ways to turn on and off certain genes which could be advantageous if you wanted to stop cancer growing out of control. ‘That’s the origin of them. They are a very unusual application, really.’ Yeadon said that treating a cancer patient with an aggressive procedure might be understandable if the alternative was dying, but it was quite another thing to use the same technique as a public health measure. Most people involved wouldn’t catch the infectious agent you were vaccinating against and if they did they probably wouldn’t die:

If you are really using it as a public health measure you really want to as close as you can get to zero side-effects ... I find it odd that they chose techniques that were really cutting their teeth in the field of oncology and I’m worried that in using gene-based vaccines that have to be injected in the body and spread around the body, get taken up into some cells, and the regulators haven’t quite told us which cells they get taken up into ... you are going to be generating a wide range of responses ... with multiple steps each of which could go well or badly.





我怀疑这个邪教并不打算让事情进展顺利。Yeadon 说，你可以通过‘疫苗’把任何你喜欢的基因放入体内。‘如果你愿意，当然可以给他们植入一个会对他们造成伤害的基因。’当他说到在癌症领域使用该技术可以开启和关闭基因时，我感到很感兴趣。我在 The Answer 中探讨了这一过程，而不同基因具有不同功能，如果你打开了错误的基因并关闭了正确的基因，你就能制造混乱——在身体和心理上都是如此。我读到华盛顿大学计算机科学与工程学院研究人员的一项实验报告，他们对 DNA 进行编码以感染计算机。身体本身就是一台生物计算机，如果人类 DNA 可以对计算机造成损害，为什么计算机通过合成材料就不能干扰人体呢？是可以的。华盛顿研究团队表示，可以将恶意软件插入‘物理 DNA 链’，并在基因测序机‘读取基因字母并将其存储为二进制数字 0 和 1’时损坏其计算机系统。他们得出结论，黑客有一天可能会使用血液或唾液样本访问计算机系统，从警察法医实验室获取敏感数据或感染基因组文件。正是在这个数字交互层面，才需要审视合成‘疫苗’以了解全貌，这一点后来会变得非常清楚。Michael Yeadon 说，给那些不面临‘病毒’危险的年轻人接种‘疫苗’毫无意义。有什么好处？这全是潜在的副作用：

我的政府在一个我认为文明、理性的国家，竟然把[‘疫苗’]倾泻在三四十岁的人身上，甚至我的二十多岁的孩子，他们收到了信件和电话，我知道这不对，任何给人们接种疫苗的医生也知道这不对。他们没有风险。他们不会因该疾病而面临风险，所以你们现在希望副作用足够罕见，以便你们能蒙混过关。你不会把……你不理解的新技术……给 100% 的人口。

AstraZeneca‘疫苗’的血栓问题一直在影响年轻人，以强调没有任何好处的下行风险。AstraZeneca 与 Oxford University 共同生产的版本不使用 mRNA，但仍将其有毒鸡尾酒带入细胞，靶向 DNA。Johnson & Johnson‘疫苗’使用类似技术，也产生了血栓效果，以至于美国曾一度暂停其使用。它们都是‘基因疗法’（细胞修改）程序，而不是‘疫苗’。事实是，一旦这些注射剂的内容进入细胞，我们就不知道效果会是什么。人们可以猜测，有些人可以给出非常专业的意见，这很好。但归根结底，只有制造商知道他们的药剂旨在做什么，即使他们也不会知道每一个后果。Michael Yeadon 对明知是错的事却去做的医生严厉批评。‘大家都缄默不语，’他说。NHS 的医生一定知道这不对，来上班给人们注射。‘我不知道他们怎么能安睡。我知道我做不到。我知道如果我处在那个位置，我就得辞职。’他说他对毒理学了解足够多，知道这不是一个良好的风险收益比。Yeadon 与七八位大学教授交谈过，除了两位之外，其他人都不愿公开发声。他们的大学有一项政策，不允许任何人说任何反对政府及其医学顾问的话。他们害怕失去政府拨款。这就是恐吓在系统各个层面被用来沉默真相的方式。我说沉默，但如果这些人做出选择，他们仍然可以发声。Yeadon 称他们为‘道德懦夫’——‘这关乎你们子孙后代的生命，而你们却一走了之，不管不顾了。’

## ‘变异株’的胡说八道

他最有力的一些评论涉及所谓的‘变异株’被用来制造更多恐惧、为更多封锁辩护并引入更多‘疫苗’。他说政府关于‘变异株’的说法是胡说八道。他检查了所谓的变异株‘代码’，它们与‘原始株’有 99.7% 的相同性。这相当于人类身份差异，就像戴上或摘下棒球帽，或者反戴帽子一样。0.3% 的差异会使该‘变异株’不可能逃脱对‘原始株’的免疫。这使得为'变异株'开发新‘疫苗’毫无意义。他说必须至少有 30% 的差异才能证明这一点合理，即便如此，他也相信免疫系统仍然会识别它是什么。Gates 资助的'变异株建模者'和'疫苗'推手 John Edmunds 或许应该发表评论。Yeadon 说，制药公司正在为'变异株'制作'疫苗'的新版本作为'加强剂'。更糟的是，他说，世界各地的'监管机构'，如英国的 MHRA，已经聚在一起并同意，因为针对'变异株'的'疫苗'与最初的'疫苗'非常相似，所以不需要进行安全性研究。这多么公然邪恶啊。Yeadon 就在这时说：'这里存在阴谋。'不需要为'变异株'开发另一种疫苗，但我们却被告知需要，并且国家因为它们关闭了边界。'它们正在进入数亿人的手臂，而不经过'起点'或任何监管机构。他们为什么要这样做？他们为什么选择这种制造疫苗的方法？'

原因一定比表面看起来更重大，而且'这不是为了防范病毒'。这是一个更大的项目，意味着政客和顾问愿意做某些事和不做某些事，明知会导致可避免的死亡——'当你想到封锁和一年医疗剥夺时，这已经发生了。'他谈到有些人准备做一些会导致同胞可避免死亡的事情，并且对此毫不在意。这是我过去 30 多年来一直努力让大家领悟的关键点——我们正面对的纯粹邪恶的程度。Yeadon 说他的朋友和同事无法相信会有那么多邪恶，但他提醒他们斯大林、波尔布特和希特勒，以及斯大林说过的话：'一个人死亡是一场悲剧。一百万人？只是一个统计数字。'他无法想出一个良性的解释，为什么你需要加强疫苗'我确信你不需要'，以及监管机构'只需放手不管，放它们通过'。当监管机构仍在与'母体'疫苗的危险作斗争时，他们为什么要这样做？自从'Covid'骗局开始以来，他所看到的一切显然让他震惊，现在他正在思考以前不可思议的事情：

'如果你想显著减少世界人口，并且想以一种不涉及用核武器破坏环境、用炭疽或类似东西毒害所有人的方式来做到这一点，同时你又想在多年传染病危机中拥有可合理否认的可能性，我实际上认为你想不出比眼前这个更好的工作计划。我不能说他们就是要这么做，但我想不出他们这么做的任何良性解释。'

他说他从未想过他们会消灭 99% 的人类，但现在他开始怀疑了。'如果你想那么做，这将是一种极好的方法——这将无法阻止，各位。'Yeadon 得出结论，那些服从于'疫苗'的人将被允许过上某种正常生活（但能持续多久？），同时会收紧螺丝，强迫和强制最后几个百分比的人。'我想他们会把剩下的人关进集中营。我希望我错了，但我不认为我错。'他提出的其他观点包括：

- 那时没有冠状病毒疫苗，然后它们突然同时全部出现
- 由于试验时间如此之短，我们对长期影响一无所知
- 强迫或胁迫人们接受医疗程序违反了纽伦堡准则，该准则是在纳粹做了那件事之后制定的
- 人们至少应该推迟接种'疫苗'
- 快速在互联网上搜索可以证实口罩不能减少呼吸道病毒传播，而且'政府知道这一点'
- 他们已经摧毁了公民社会，他们也知道这一点
- 两打经过同行评审的研究表明封锁与减少死亡之间没有联系
- 他从私人朋友那里知道，精英阶层在公众被封锁时仍在四处飞行和度假
- 精英阶层没有接种'疫苗'

他还被问到'疫苗'是否可以被制造来针对不同种族。他说他不知道，但新美国世纪项目在 2000 年 9 月的一份文件中说，开发'可以针对特定基因型的先进形式的生物战可能将生物战从恐怖领域转变为政治上有用的工具。'哦，他们确实是邪恶的。这一点我们可以绝对肯定。

## 对老年人的又一次清洗





根据 CDC 的定义，我们已经看到，mRNA‘新冠疫苗’并非疫苗，那些声称能降低某些人‘症状严重程度’但不能防止感染或传播的其他产品也不是。那关于人们‘接种疫苗’就能回归‘正常’的所有谎言又如何解释？如果它们不声称能阻止所谓‘病毒’的感染和传播，那有什么改变呢？这一切都是谎言，旨在操纵人们去打针，而现在我们看到，即使是‘接种过疫苗’的人，仍然需要戴口罩和保持社交距离。他们怎么会认为，健康脆弱、免疫反应弱的老年人，在被注入合成材料和其他有毒物质后不会受到影响呢？他们明知短期和长期来看这将是毁灭性的且致命的，因为从第一次封锁开始对老年人的清除，通过‘疫苗’得以延续。养老院的死亡率在居民开始‘接种疫苗’——即被注入合成材料后立即飙升。勇敢且坚定的举报护士冒着职业生涯受损的风险揭露了这一真相，而其余的人则低头闭嘴，把职业生涯置于他们本应照顾的人之上。一位长期担任美国认证护理助理、自称詹姆斯的人发布了一段视频，情绪激动地描述了疫苗接种开始时他所在养老院发生的事情。他说，2020 年期间，很少有居民因‘新冠’生病，全年无人死亡；但在辉瑞 mRNA 注射后不久，两周内就有 14 人死亡，许多其他人也奄奄一息。‘他们像苍蝇一样倒下，’他说。打针前还能自己走路的居民，之后再也走不动了，并且失去了进行智能对话的能力。养老院管理层称，这些猝死是由‘新冠-19’的‘超级传播者’引起的。那么，詹姆斯问道，拒绝接受注射的居民怎么就没有生病呢？这就是用 mRNA 合成药剂给老年人注射，然后将随后发生的疾病和死亡归咎于‘病毒’。詹姆斯将养老院中发生的事情描述为‘这个国家有史以来见过的最大种族灭绝罪行’。还记得之前那位 NHS 护士吗，她也用了同样的词‘种族灭绝’来描述‘疫苗’所造成的情况，并称这是‘人类毁灭行为’。一位英国养老院举报人向詹姆斯讲述了类似的故事，关于‘疫苗’在接种后导致死亡和被称为‘新冠’的疾病‘爆发’的影响。她讲述了她所在养老院的管理层和员工如何热衷于强制执行政府法规，没有人甚至被允许质疑官方叙事，更不用说反对它了。她说 NHS 更糟。我们再次看到了重新定义的结果。我住地附近一家养老院的一名员工说，那里近一年都没有出现过单一‘新冠’病例，但在居民‘接种疫苗’后，两周内就出现了 19 例阳性病例，其中 8 人死亡。

## 这不是‘疫苗’的问题——老实说

媒体和大多数公众都在忽视显而易见的因果关系。澳大利亚卫生部长格雷格·亨特（前世界经济论坛战略主管）在接种‘疫苗’后被送入医院。据报道，他患有名为‘蜂窝织炎’的皮肤感染，而且一定是严重病例，才需要住院数天。当局立即声称这与‘疫苗’无关，尽管某些疫苗的副作用之一就是‘类蜂窝织炎反应’。我们看到一些完全健康的老年人在接种‘疫苗’后死亡，他们的家属却说，要是早点打‘疫苗’他们还活着。这种愚蠢程度简直超出了量表。一位四个孩子的父亲，48 岁‘死于新冠’，他在接种‘疫苗’两天后病倒。此人是一名医疗管理人员，在疫情期间一直‘自我隔离’，‘几乎没出过门’，直到去接种‘疫苗’。接种‘疫苗’后生病死亡似乎并不被视为可能的因果关系，‘新冠-19’被写在了他的死亡证明上。他的家人说，他们完全不知道他是如何‘感染病毒’的。一位家属说：‘悲剧的是，去接种疫苗最终可能导致他感染了新冠……悲伤的真相是，他们永远不会知道病毒从哪里来。’家人警告人们要记住，病毒依然存在，而且‘非常真实’。他们的愚蠢也是如此。接种第一轮‘疫苗’的护士和医生们正在崩溃、死亡、卧床医院，而他们或他们悲痛的亲属却说，尽管发生了这一切，他们还是会再次接种‘疫苗’。我不是在开玩笑。你是说，如果你丈夫从死里复活，他会再次接种那杀死他的同一种‘疫苗’吗？？

弗吉尼亚州里士满 VCU 医疗中心的医生说，强生‘疫苗’应对一名男子皮肤剥落负责。患者理查德·特雷尔说：‘事情发生得太快了。我的皮肤剥落了。现在我的手上还在脱皮。’他说皮肤刺痛、灼热、瘙痒，当他弯曲手臂和腿时非常疼痛，‘皮肤肿胀并相互摩擦’。辉瑞/生物科技和莫德纳疫苗使用 mRNA 改变细胞，而强生版本则使用 DNA，过程类似于阿斯利康的技术。强生和阿斯利康的‘疫苗’都因引起严重血液问题而被许多国家暂停。特雷尔的医生 Fnu 努坦说，如果他没有得到医疗救助，本可能会丧命。这听起来很可怕，那么努坦和特雷尔现在对‘疫苗’怎么说呢？哦，他们仍然建议人们接种。一名护士在接种后 40 分钟卧床，因喉咙肿胀无法吞咽，一名医生告诉他，接种后手臂失去活动能力 36 小时。他对这位生病的护士说了什么？‘你接种疫苗做得好。’公众和医务人员都陷入了一种严重的认知失调疯狂之中。接种‘疫苗’并大肆宣扬此事，随后不久就遭遇不幸，两者之间存在显著相关性。波兰医生维托尔德·罗戈维奇制作了一段自己接种‘疫苗’的视频，嘲笑那些质疑其安全性和比尔·盖茨意图的人：‘给自己接种疫苗，以保护你自己、你的亲人、朋友以及病人。顺便说一句，我有反疫苗和反新冠人士的信息，如果你想联系比尔·盖茨，可以通过我。’他还进一步嘲笑 5G 的危险。几天后他死了，但自然而然地，‘心脏病发作’的裁决中没有提到疫苗接种。

## 谎言，谎言，还是谎言

太多人类已经陷入极端的疯狂状态，不幸的是，其中包括被重新定义的医生和护理人员。接种‘疫苗’后几分钟或几小时内死亡，不被视为有效关联；而使用一种并不检测‘病毒’的测试，在阳性测试后 28 天或更长时间内死于任何原因，‘新冠-19’就会被写在死亡证明上。除了蓄意欺骗，那‘疫苗’-死亡关联怎么可能不被确认呢？美国在初始推广期至 2020 年 2 月 12 日的数据显示，向 CDC 报告的‘新冠疫苗’死亡病例中，有三分之一发生在 48 小时内。英国有五名男子在接种阿斯利康‘疫苗’后患上‘极罕见’的血凝块问题，但比尔·盖茨资助的药品和医疗产品管理局（MHRA）表示未建立因果关系，该机构曾给予‘疫苗’紧急使用批准。前辉瑞高管迈克尔·叶登博士在他的采访中解释了这些程序如何导致血液凝固和血凝块。本不应有风险的人死于脑部血凝块，他说他从医生朋友那里听说，人们正遭受皮肤出血和剧烈头痛之苦。约 20 个国家因血凝块问题暂停了阿斯利康‘疫苗’的接种，但腐败的 MHRA、欧洲药品管理局（EMA）和世界卫生组织仍表示应继续接种，尽管 EMA 承认它‘仍无法最终排除’血凝块与‘疫苗’之间的关联。后来，EMA 疫苗策略负责人马尔科·卡瓦莱里表示，‘疫苗’与血栓之间确实存在明确关联，但他们不知道原因。至于那些声称‘疫苗’安全的临床试验，就此打住吧。血凝块正在影响年轻人，即使‘新冠’存在，他们也几乎不面临危险，这使得这一切更加愚蠢和险恶。




英国政府为回应公众恐慌，派出了六月·雷恩（June Raine）出面，她是英国MHRA药品“监管机构”的负责人，听起来像个可怕的软弱小学女校长。认为她会敢于对抗大药厂和政府压力的想法可笑至极，她告诉我们一切都没问题，就像她当初允许未经测试、从未在人类身上使用过、具有基因操纵性质的“疫苗”首次暴露给公众时所说的一样。大规模撒谎已成为“新冠”时代的新常态。MHRA后来表示，到那时已有30例罕见血栓病例与阿斯利康“疫苗”有关联（这在现实中意味着更多），同时强调该疫苗在预防“新冠-19”方面的益处大于任何风险。很难想象有比这更荒谬、更不真诚、对人类健康如此漠不关心的声明了。在虚假的“安全”声明之后，丹麦两名医院工作人员接种阿斯利康疫苗后出现血栓和脑出血，其中一人死亡。挪威顶级卫生官员帕尔·安德烈·霍尔姆（Pål Andre Holme）表示，“疫苗”是唯一的共同因素：“这些患者的病史中没有任何东西能引起如此强大的免疫反应……我确信我们发现的抗体是病因，我除了认为是疫苗触发了它之外，找不到其他解释。”中风、脑血栓或脑出血，显然都与“疫苗”有关，这来自口耳相传和举报者的报告。所有这些我们被告知非常安全的“疫苗”都随之带来了类似后果，随着数字与日俱增，很明显我们正在目睹人类的惨剧。

## 艰苦的教训

一名被英国之声（UKColumn）采访的女性讲述，她丈夫接种疫苗后出现剧烈健康影响，而他此前一生都身体健康。他从感觉有点不适，变成了双腿完全失去知觉，并经历“剧烈疼痛”。在急诊科（Accident and Emergency）被误诊两次（一次是“过敏”，一次是“坐骨神经痛”）后，他才被收入神经病科病房，医生说他严重的病症是由“疫苗”引起的。同病房里显然还有另外七名“已接种”患者正在接受类似症状的治疗。这位女士说，她丈夫接种“疫苗”是因为他们相信媒体声称它是安全的。“我没想到政府会发放一种会对某人造成这种后果的疫苗；我相信他们会推出一种安全的疫苗。”学到这个教训的方式真是悲惨。另一位女性发帖说，她丈夫几乎每个班次都在运送中风患者去医院，当他问这些人是否接种过“新冠”疫苗时，他们都回答“是”。其中一人在第二剂后的第二天就出现了“大量脑出血”。她说，她丈夫每次在急诊科向医生报告“刚接种过”的信息，但医生们却无视它，不做记录，并且似乎对被提及此事感到恼怒。这份特定报告无法核实，但它表达了一个共同主题，证实了“疫苗”后果的巨大程度未被报告。有趣的是，随着“疫苗”及其脑血栓/中风后果开始显现，英国国家医疗服务体系（NHS）开始了一场宣传活动，告诉公众中风时该怎么办。一名苏格兰NHS员工护士于2021年3月因厌恶而辞职，她说：

> 我看到过疫苗造成的创伤性伤害，它们没有被报告到黄卡[不良反应]计划，他们只在治疗症状，不问为什么，为什么会这样发生。他们只是在治疗症状，当你谈论此事时，你会被当成疯子一样被驳回，我不是疯子，我不是疯子，因为我交谈过的每一位同事都害怕发声，他们受够了。

互联网上出现了人们接种“疫苗”后无法控制地颤抖的视频，对肌肉、四肢甚至面部都无法控制。一位苏格兰母亲在接种阿斯利康“疫苗”后几乎立刻全身爆发严重皮疹。照片令人恐怖。来自拉纳克郡的41岁理发师利·金（Leigh King）说：“我这辈子从未为即将经历的事情做好准备……我的皮肤非常疼痛，一直发烫……我从未感受过这样的疼痛……”但别担心，“疫苗”完全安全。然后还有对医务人员的影响，他们被精神病态的“卫生”当局和政府施压接种“疫苗”。一位自称K. Polyakova的伦敦医院顾问向《英国医学杂志》（BMJ）写信道：

我目前正在为……未能报告我们当前疫苗接种计划在医疗系统和工作人员群体中造成的发病率现实而苦恼。接种后的疾病水平是前所未有的，工作人员病得很重，有些人出现神经系统症状，这对医疗系统的运作产生了巨大影响。即使是年轻健康的人也要休息几天，有些人休息几周，有些人还需要医疗救治。整个团队都被迫缺勤，因为他们一起去接种了疫苗。

在这种情况下，强制接种疫苗在保护我们的员工和公共健康方面是愚蠢的、不道德的和不负责任的。我们正处于疫苗接种的自愿阶段，却鼓励员工使用一种正在影响他们即时健康的未获许可产品……这些疫苗产品明确声明不提供免疫力或阻止传播。既然如此，我们为什么要这么做？

当然不是为了保护健康。政府出于议程原因赞扬医务人员，但他们对医务人员的关心，并不比对一般民众更多。美国各地学校面临同样的情况，因为大量教师和其他员工对辉瑞/生物科技、莫德纳和强生“新冠疫苗”出现不良反应而关闭，所有这些疫苗都与死亡和严重不良反应有关。《英国医学杂志》很快就删除了这位顾问的评论，理由是这些评论被用来传播“虚假信息”。他们揭露“疫苗”真相才是真正的原因。掩盖真相令人震惊。

## 掩盖证据

全球“疫苗”死亡掩盖真相的规模，可以通过将官方数据与公众个人经验进行对比来证实。我听说我社区中有许多人在接种疫苗后立即或不久死亡，这些死亡永远不会出现在媒体上，甚至不太可能出现在“疫苗”死亡和不良反应的官方总数中，因为据估计只有约10%会被报告，我还看到哈佛大学的一项研究估计低至1%。仅在英国，到2021年4月29日，辉瑞/生物科技、牛津/阿斯利康和莫德纳“疫苗”已正式报告约757,654例不良反应，与疫苗相关的死亡病例超过一千例，这意味着按10%的报告率估计，实际数字是这个数字的十倍。那就是七百万例不良反应和一万例潜在死亡，而如果报告率为1%，则是这些数字的十倍。1976年，美国政府在53例死亡后撤回了猪流感疫苗。英国数据中包括来自“新冠疫苗”的总计10,000例眼部疾病，其中750多人受到视力受损或失明的影响，同样要乘以估计的报告百分比。随着“新冠病例”官方下降，在“新冠危机”期间几乎空荡荡的医院开始在“疫苗”推广之后，因各种其他问题而重新人满为患。美国各地的数字也同样灾难性。与所有类型疫苗相关的死亡病例在2021年第一季度相比2020年增加了6000%。犹他州奥格登市一名39岁女性在接种第二剂莫德纳“新冠疫苗”后四天死亡，当时她的肝脏、心脏和肾脏全部衰竭，尽管她没有已知的医疗问题或病症。她的家人要求进行尸检，但犹他州首席医学检查官埃里克·克里斯滕森博士表示，将疫苗损伤证明为死亡原因几乎从未发生过。他只能想到一个案例，即尸检会将疫苗列为官方死亡原因，那就是过敏性休克，某人接种疫苗后几乎立即死亡。“除非那样，否则我们很难确切地说这是疫苗，”克里斯滕森说。如果这是真的，这必须加到疫苗死亡和严重反应估计的10%（或更低）报告率中，结论只能是：疫苗死亡和严重反应——包括这些“新冠”药剂——在官方数据中被极其低估。同样的故事随处可见。公众中死亡和严重反应的无尽报告，医务


而养老院工作人员，而官方数据甚至根本无法反映这一情况。

专业剧本朗读者大卫·威廉姆斯博士，加拿大安大略省一位“顶尖公共卫生官员”，声称在当时已接种的38万多剂疫苗中仅有四例严重不良反应且无人死亡，这简直是对我们智力的侮辱。这与人们在自己圈子里知道发生的事情完全不符，而迪尔克·休耶负责让安大略省数百万人接种疫苗，同时他还是该省的首席验尸官，负责调查死亡原因，包括可能的疫苗死亡。一位助手说他已退出死亡调查，但证据表明并非如此。罗斯玛丽·弗雷在转向调查新闻业之前，曾在加拿大卡尔加里大学医学院获得分子生物学硕士学位，她是那些能看出官方关于“疫苗”死亡和反应的数据毫无意义的人之一。她说，医生很少报告不良事件，当人们在接种疫苗后病重或死亡时，他们会将其归因于疫苗以外的任何事情。这种情况已经持续多年，任何公开质疑“新冠疫苗”或其他注射是否有害的人，都会立即被贴上“反疫苗”和“反科学”的标签。这对医疗专业人员来说是“职业生涯受威胁”的。然后还有巨大压力，要求支持尽快为数十亿人接种疫苗的推动。弗雷说：

这就是我们今天所处的境地。仅安大略省就已向人们接种了超过五十万剂疫苗。现在正急于在九月前为该省所有1500万人接种疫苗。主流媒体正在尖叫要求这进一步加速。这一切加起来，官员们告诉我们有多少人因疫苗而生病或死亡的可能性，微乎其微。

安大略省的情况，处处皆是。

## 他们明知——却仍然这么做

当局早已知道会出现多人死亡和不良反应。由比尔·盖茨资助、大制药公司主导的英国政府药品和医疗产品管理局（MHRA）雇佣了一家公司，利用人工智能汇总那些原本无法计数的“疫苗”预计反应。招标申请中说：“MHRA急需一种人工智能（AI）软件工具，以处理预期的大量Covid-19疫苗不良药物反应……”这来自由虚伪的琼·雷恩领导、批准了“疫苗”紧急使用的机构，而该公司在第一针疫苗接种之前就已被雇佣。“我们要杀死和致残你——可以吗？”“哦，可以，完全没问题——我非常感激，谢谢您，医生。”在MHRA犯罪性报告不足的“黄卡”系统中，“新冠疫苗”不良反应的范围绵延数页，包括对眼睛、耳朵、皮肤、消化、血液等方面的影响。雷恩的MHRA竟然声称“总体安全体验……到目前为止与临床试验预期一致”。死亡、严重不良反应、失聪和失明是预期内的？他们什么时候提到过这个？如果这些人类悲剧是预期内的，那么批准使用这些“疫苗”的人就必须对危害人类罪负责，包括谋杀——其定义之一是“出于恶意预谋或表现出对人类生命价值极度漠视的鲁莽而杀人。”在MHRA、美国CDC及其全球同类机构中涉及的人必须出庭接受纽伦堡审判，为其冷酷无情的非人行为负责。我们这里只讨论“疫苗”的即时影响。DNA合成操纵的长期影响，是他们如此歇斯底里地急于在最短时间内为全球人口接种疫苗的主要原因。

非洲和发展中国家是“疫苗”去人口化议程的主要关注点，得益于洛克菲勒等关心他人的人以及其他“邪教”资产，大规模疫苗推销活动正在进行中。洛克菲勒基金会在2010年发表的一份文件中“预测”了十年后发生的事情，从而抢先预见了“新冠疫情”，该基金会于2021年2月宣布了一笔初始3495万美元的补助金，旨在“确保非洲在与‘24个组织、企业和政府机构’合作中，更公平地获得Covid-19检测和疫苗”等方面的支持。泛非洲倡议将聚焦10个国家：布基纳法索、埃塞俄比亚、加纳、肯尼亚、尼日利亚、卢旺达、南非、坦桑尼亚、乌干达和赞比亚。洛克菲勒基金会主席、前CIA控制的USAID行政官拉吉夫·沙阿表示，如果非洲不进行大规模疫苗接种（以改变其人民的DNA），这将对全人类构成“威胁”，并且对非洲人不公平。当洛克菲勒基金会的人说他们想帮助贫困和匮乏的人们和国家时，是时候大笑一场了。他们这样做是出于他们“心地”的善良，因为“为全球人口接种疫苗”是“新冠”骗局所要实现的目标。“邪教”对非洲的官方“去殖民化”，仅仅是通向金融再殖民化的序幕，最终目标是回归实体殖民化。“疫苗”对此至关重要，而坦桑尼亚“新冠”怀疑论者总统的突然和便利之死，可以看清其真面目。许多非洲人意识到这是另一种形式的殖民和剥削，他们需要坚守立场。

## “疫苗有效”的骗局

对“邪教”来说，一个潜在问题是，“疫苗”旨在改变人类DNA和身体信息传递，而非保护任何人免受从未被证明存在的“病毒”的侵害。疫苗无法起作用，因为它根本不是设计来起作用的，那么他们如何才能让它看起来有效，以便更多人接种呢？他们通过降低PCR测试的扩增率来解决这个问题，从而产生更少的“病例”，因此也更少的“死亡”。自2020年3月以来，我们中有些人一直指出，该测试（并非检测“病毒”）的扩增率被人为提高，以产生阳性测试结果，他们可以将其称为“病例”来证明封锁的合理性。世界卫生组织建议使用荒谬的高达45个扩增周期，以确保“邪教”所需的高阳性率，然后在该问题上保持沉默，直到2021年1月20日——拜登就职日。那时“疫苗接种”正在全面进行，当天世卫组织在与美国CDC讨论后，建议实验室降低检测扩增率。认证泌尿科医生和健康作家大卫·萨马迪博士表示，世卫组织正在鼓励所有实验室降低PCR测试的周期数。他说，当前的周期数过高，并且“导致任何颗粒都被宣布为阳性病例”。我看到的一份主流新闻报道甚至说，这意味着“新冠”感染人数可能被“大幅夸大”了。哦，只是稍微一点点。美国CDC于2021年4月向实验室发布了新指导，要求使用28个周期，但仅限于“已接种疫苗”的人。CDC/WHO的干预时机是愤世嫉俗地设计的，目的是让“疫苗”看起来是病例和死亡人数下降的原因，而真正的原因可以从以下例子中看出。纽约州实验室华兹沃斯中心在2020年7月，基于40个周期的阈值，识别出872例阳性测试。当数值降至35个周期时，872例中有43%不再是“阳性”。在30个周期时，这一比例为63%。马萨诸塞州的一家实验室发现，在2020年7月，周期阈值为40时检测呈阳性的人中，有85%至90%在30个周期时会变为阴性。哈佛全球健康研究所主任Ashish Jha博士说：“我真的很震惊这个比例会这么高……天哪，这确实改变了我们思考检测的方式。”我震惊于自己在2020年春天，没有医学背景就能看出显而易见的事情，而大多数医疗专业人员至今仍未弄明白。不，这并不震惊——这令人恐惧。

世卫组织下令降低PCR周期三周后，伦敦《每日邮报》刊登了这样的标题：“为什么新冠病例在暴跌？过去三周美国新增感染下降了45%，全球下降了30%，但专家表示疫苗不是主要推动力，因为只有8%的美国人和13%的全球人口接种了第一剂疫苗。”他们承认下降不能归因于“疫苗”，但很快这在媒体中演变成“疫苗”导致病例和死亡人数下降，而实际上是PCR阈值。2020年12月，有



英吉利海峡港口一片混乱，卡车司机需要持有阴性‘Covid’检测结果才能登上回家过圣诞节的渡轮。政府想尽快清除积压，于是派军队进行‘检测’。在1,600名司机中，仅36人检测呈阳性，其余人获准穿越海峡。我猜当局认为，36人是他们能蒙混过关而不被盲目跟随者察觉的最低限度。大多数人在缺乏主流媒体信息的情况下所相信的放大伎俩，对那些拒绝‘疫苗’的人施加了更大压力，让他们在‘疫苗显然有效’的情况下屈服。真相恰恰相反，疗养院死亡人数随着‘疫苗’而飙升，在以色列，使用的术语是‘skyrocket’。由艾克斯-马赛伊大学医学新发传染病和热带病系的Hervé Seligmann博士领导的对以色列卫生部公布数据的重新分析发现，辉瑞的‘Covid疫苗’在五周疫苗接种期间杀死的‘老年人’大约是疾病本身会杀死的人数的40倍，年轻人死亡人数是即使根据被操纵的‘病毒’数据，死于‘病毒’的人数的260倍。Seligmann博士及其合著者Haim Yativ在审查以色列‘疫苗’死亡数据后宣称：‘这是一场新的大屠杀。’

然后，在2021年4月中旬，在全球大量人群已被‘疫苗接种’之后，故事在明确协调下发生了变化。英国政府开始为更多未来的封锁铺平道路，当时注定要面临纽伦堡审判的鲍里斯·约翰逊又撒了一个大谎。他说病例数下降是因为封锁，而不是‘疫苗’。当没有‘病毒’时，封锁是无关紧要的，检测和欺诈性死亡证明决定着‘病例’和‘死亡’人数。一项又一项的研究表明，封锁不起作用，反而杀害和摧毁人们的心理。与此同时，在美国，安东尼·福奇和CDC的极端犹太复国主义负责人罗谢尔·瓦伦斯基推销着同样的说辞。更多的封锁才是答案，而不是‘疫苗’，这一说辞被加拿大总理贾斯廷·特鲁多这个白痴按部就班地重复。如果封锁而不是‘疫苗’起了决定作用，为什么要如此歇斯底里地让每个人都‘接种疫苗’？表面上看，这一切都说不通。哦，但它说得通。这个邪教想要封锁和‘疫苗’，如果‘疫苗’被允许被视为完全的答案，那么当还有待摧毁的可能性时，封锁就不再合理了。‘变异株’和PCR扩增的再次向上操纵被计划用来煽动永无止境的封锁和更多‘疫苗’。

## 你必须接种——我们很绝望

以色列，犹太人和阿拉伯人由萨巴蒂安邪教统治，是强行将DNA操纵‘疫苗’强加给其人民的先行者，以至于犹太拒绝者开始将正在发生的事情比作纳粹德国早期。这似乎是一个离谱的说法。为什么一个犹太人政府会像纳粹那样行事？如果你意识到萨巴蒂安邪教是纳粹的幕后黑手，并且萨巴蒂安人仇恨犹太人，那么碎片开始拼合，关于为什么一个‘犹太’政府会如此冷酷无情地对待犹太人的生命和自由的问题也找到了答案。控制以色列政府的人不是犹太人——他们是萨巴蒂安人。以色列律师塔米尔·图加尔是其中之一，他在向德国律师赖纳·福尔米希（正在领导一项针对反人类罪精神病患者的集体诉讼）发表评论时做出了纳粹比较。图加尔描述了以色列政府如何基于“没有证据表明这很危险”的理由为儿童和孕妇接种疫苗，而他们也没有证据表明这不危险。他们只是没有证据。这是医学实验，图加尔说这违反了关于医学实验和要求知情同意和选择的纽伦堡法典。想想看。一个由于像约瑟夫·门格勒这样邪恶至极的人在集中营对犹太人和其他人进行纳粹实验而制定的纽伦堡法典，正被以色列政府违反；但当你知道这是一个萨巴蒂安政府，连同其情报和军事机构，如摩萨德、辛贝特和以色列国防军，并且萨巴蒂安人是纳粹的幕后力量时，万花筒就清晰了。当以色列犹太人起诉自己的政府，指控其违反纽伦堡法典，本质上让以色列人成为使用有争议‘疫苗’的医学实验对象时，我们沦落到了何种地步？考虑到纳粹德国发生的事情，不得不这样做真是令人震惊。Anshe Ha-Emet，即‘真理之民’，由以色列医生、律师、活动家和公众组成，已向国际刑法院提起诉讼。它说：

> 当以色列卫生部负责人以及总理在以色列推出疫苗并开始为以色列居民接种疫苗时，接种者未被告知，实际上他们正在参与一项医学实验，并且根据纽伦堡法典，这需要他们的同意。

讽刺之处难以置信，但用一个词就能轻易解释：萨巴蒂安人。以色列‘Covid’种族隔离的基础是‘绿色通行证’或‘绿色护照’，它允许接种过DNA操纵‘疫苗’的犹太人和阿拉伯人正常生活——工作、乘飞机、一般旅行、去购物中心、酒吧、餐馆、酒店、音乐会、健身房、游泳池、剧院和体育场馆，而未接种者则被禁止进入所有这些地方和活动。以色列人将‘绿色通行证’比作纳粹德国犹太人被迫佩戴的黄色大卫之星——这与英国超市连锁店莫里森的一家分店告诉免佩戴口罩者购物时必须出示的黄色贴纸一样。多么敏感啊。以色列制度是赤裸裸的南非式种族隔离，基于对法西斯主义的服从或不服从，而非肤色。萨巴蒂安以色列政府与前曼德拉时代的比勒陀利亚种族隔离政权如此亲近，多么合适。以色列的萨巴蒂安煽动的‘疫苗护照’计划在所有地方推行。萨巴蒂安人与辉瑞达成协议，使他们能够在全国人口中注射合成材料的比例上领先，结果是灾难性的。以色列自由活动家沙伊·丹农告诉我，海滩上出现了写着‘仅限接种者’的椅子。卫生部长尤利·埃德尔斯坦说，任何不愿或无法接种‘赋予免疫力’疫苗的人都将‘被甩在后面’。这个人是个骗子。甚至连制造商都不声称‘疫苗’能赋予免疫力。当你看到那些‘疫苗’死亡数据时，这些精神病患者说你必须冒‘疫苗’会杀死你或致你残疾的风险，同时知道它会改变你的DNA，否则你的封锁将是永久的。这就是法西斯主义。以色列议会通过了一项法律，允许将未接种者的个人信息与地方和国家当局共享三个月。其支持者声称这是‘鼓励’人们接种疫苗的方式。人权医生组织的哈达斯·齐夫将其描述为一项‘践踏医学伦理和患者权利的专制法律’。但这就是主意，萨巴蒂安人会这样回答。

## 请出示证件

萨巴蒂安以色列正在引领一直计划中的全球‘疫苗通行证’，称为‘绿色护照’，没有它你将永远处于封锁限制中，无法做任何事情。这就是邪教让每个人都‘接种疫苗’有多么迫切——绝望。‘绿色’这个术语和颜色并非偶然，而是与将绿色气候骗局与‘Covid’骗局的感知融合的心理学有关，以及两者的‘解决方案’都是同一个大重启。撒谎的政客、卫生官员和心理学家否认有任何强制接种疫苗或基于疫苗的限制计划，但他们知道这正是本意，所有国家的政府都在达成协议以强制实施全球政府。‘自由’的丹麦和‘自由’的瑞典推出了数字疫苗认证。塞浦路斯、捷克共和国、爱沙尼亚、希腊、匈牙利、冰岛、意大利、波兰、葡萄牙、斯洛伐克和西班牙都已承诺实施疫苗护照系统，其余包括整个欧盟都将跟进。撒旦的英国政府肯定会走这条路，尽管撒谎地否认，在撰写本文时，它正试图操纵公众接种‘疫苗’，以便他们可以出国度暑假。没有什么东西证明你体内注射了合成毒素，这怎么行呢？





文件显示，欧盟委员会在2018年和2019年就已朝着“疫苗证书”方向推进，远在“新冠”骗局开始之前。他们早已知道即将发生什么。阿拉卡达布拉——委员会德国籍主席乌尔苏拉·冯德莱恩于2021年3月宣布，欧盟将推出“数字绿色证书”——又是绿色——用于追踪公众的“新冠状态”。护照骗局遍及全球，远东地区也遵循了同样的模式，韩国裁定只有持有“疫苗”护照——再次是绿色通行证——的人才能“回归日常生活”。

比尔·盖茨多年来一直与其他邪教代理人筹备这项“护照”，除了纸质版本之外，还有一项由盖茨资助的“数字纹身”，用于识别谁接种了疫苗、谁没有接种。据报道，这种“纹身”包含一种外部可读的物质，用于确认谁接种了疫苗。这是一种生物发光酶（想想萤火虫），叫做……荧光素酶。没错，它以邪教“神”路西法命名，路西法是“光明带来者”，关于此事后文将有更多说明。盖茨表示，他资助这种可读纹身是为了确保发展中国家的儿童都能接种疫苗，不让任何人被遗漏。众所周知，他多么关心穷孩子。这只不过是个掩护故事，目的是为地球上每个人开发疫苗标记系统。盖茨一直在资助ID2020“联盟”，与微软、GAVI、洛克菲勒基金会、埃森哲和IDEO.org等其他可爱的人士合作，做成这件事。他在2020年3月的采访中表示——在任何“疫苗”公开存在之前——世界必须拥有一个全球化的数字证书，用于追踪“病毒”以及谁接种了疫苗。盖茨从一开始就知道mRNA疫苗即将到来、何时到来，并且计划是标记“已接种者”，以边缘化聪明人并阻止他们做任何事情，包括旅行。邪恶这个词都不足以形容。盖茨被曝出向尼日利亚众议院提供1000万美元贿赂，以强制所有尼日利亚人接种“新冠”疫苗。意大利议会议员萨拉·库尼阿尔将盖茨称为“疫苗罪犯”。她敦促意大利总统将其移交给国际刑事法院，以危害人类罪审判，并谴责他通过ID2020“给人类植入芯片”的计划。

当战争罪犯、邪教跑腿托尼·布莱尔也参与其中时，你就知道这是一个长期策划的议程。带着只有像布莱尔这样阴暗的人才能拿得出手的傲慢程度，他说：“归根结底，接种疫苗将是你通往自由的途径。”布莱尔是个令人作呕的家伙，他再次证实了这一点。媒体大量报道了一个名叫查理·穆林斯的人，他是伦敦最大的独立管道公司皮姆利科管道公司的创始人，他说他不会雇佣任何未接种疫苗的人，也不会让他们去任何有人未接种疫苗的家庭。他说，如果由他做主，任何未接种疫苗的人都不得在街上行走。当时盖茨在欢呼，而我则在提醒那些白大褂们。计划是，人们接种前两剂疫苗后就有资格获得“护照”，然后为了保留它，他们将不得不接种所有后续剂次以及为编造的“变异株”研发的新疫苗，直到人类基因被改变，许多无法适应变化的人死去。好莱坞名人——惯常的宣传噱头——正在推广一种叫做WELL健康安全评级的东西，用于验证一栋建筑或空间是否“采取了必要措施，将员工、访客和其他利益相关者的健康与安全放在首位”。这些人包括Lady Gaga、Jennifer Lopez、Michael B. Jordan、Robert DeNiro、Venus Williams、Wolfgang Puck、Deepak Chopra和第17任外科总监Richard Carmona。打哈欠。WELL健康安全与中国有重大联系。母公司Delos由前高盛合伙人Paul Scialla领导。这又是一个例子——我们还会看到更多——利用“健康”借口来支配民众的生活和活动。我想，建筑“安全”的一个证明就是只有“已接种者”才能进去，对吧？

## 电子集中营

几十年前我就写过限制旅行的计划，而如今，对于那些拒绝向暴政低头的人来说，我们就处在这一境地。如果航空业发布一项全面禁令，这可以通过航空旅行一次性实现。

“疫苗”和保证收入旨在成为中国社会信用体系全球版的一部分，该体系全天候追踪行为，并根据你的行为是否得到国家支持来奖励或扣除“积分”。我的意思是你的整个生活方式——你做什么、吃什么、说什么，一切。一旦你的信用评分低于某个水平，后果就会随之而来。在中国，数以千万计的人因此被禁止乘坐飞机和火车。“疫苗”护照拒绝进入的所有地点和活动，都将被纳入一项大规模禁令，禁止几乎所有不向政府低头的人做几乎任何事情。这已经超出了法西斯主义，需要一个新术语来描述其极端程度——我想“法西斯技术官僚制”将不得不凑合。中国技术——技术官僚——控制体系席卷西方的方式可以在洛杉矶学校系统中看到，并计划在全球范围内推广。每个孩子在进入教室前都必须每天扫描一个“新冠”追踪应用程序。所谓的Daily Pass追踪系统由盖茨的微软公司生产，我相信这会让你震惊不已。该通行证将使用条形码扫描（距离体内条形码只有一步之遥），信息将包括健康检查、“新冠”检测和疫苗接种。入场代码仅适用于特定建筑，只有当学生或教师拥有阴性检测结果（该检测并不检测“病毒”）、没有任何被指控与“新冠”相关的症状（来自一系列其他疾病的症状）以及体温低于100度时，才允许进入。没有条形码，不允许入场，计划在所有地方实施，而不仅仅是学校。

孩子们正在被心理上准备好，将此视为终生的“常态”，这就是为什么他们能在学校强加的东西对邪教及其跑腿们如此重要。美国长期自由运动倡导者、卢瑟福研究所的John Whitehead并非夸大其词，他说：“一点一点地，我们正在建造我们自己的电子集中营。”在其邪教跑腿总理贾斯汀·特鲁多领导下的加拿大，已朝着真正的集中营迈出重大一步：人们在加拿大机场抵达时，如果使用一种不检测“病毒”的检测呈阳性，就会被非自愿拘留。他们被关押在拘留酒店里，常常长时间没有食物或水，许多门无法锁上，已发生性侵事件。被拘留者有时被收取2000美元，以获得以这种方式被虐待的“特权”。特鲁多完全站在邪教一边，他说“新冠大流行”提供了一个全球“重启”的机会，以永久改变西方文明。他的二号人物、副总理Chrystia Freeland是世界经济论坛的受托人，也是罗德学者。特鲁多家族长期以来一直是邪教的仆人。要了解特鲁多父亲、另一位加拿大总理皮埃尔·特鲁多的可怕背景，请参阅《The Biggest Secret》和Cathy O’Brien的《Trance-Formation of America》。把你的法西斯主义藏在一副热情洋溢的自由派外表下。这是一套炉火纯青的邪教手法。

## “疫苗”到底能做什么？

我们面对的是一个从未被证明存在的“病毒”，以及“病毒”的“变异株”，它们也从未被证明存在，除非像“原始毒株”一样，作为计算机生成的虚构。即使你相信存在“病毒”，其“病例”到“死亡”率也在0.23%到0.15%左右，而这些“死亡”集中在非常年长的人群中，其平均年龄与人们本来就会去世的年龄差不多。面对这种不存在威胁（事实上根本没有威胁）的情况，精神病患者和白痴们，无论明知故犯还是浑然不觉地响应盖茨和邪教的号召，正试图给地球上的每个男人、女人和孩子“接种疫苗”。显然，“疫苗”与“新冠”无关——这一切从来都不是关于“新冠”的。那么，这到底是为了什么？为什么如此急切地通过mRNA欺诈性“疫苗”将基因操纵性合成物质注入每个人，并意图以“变异株”和其他“病毒”发明为借口一遍又一遍地这样做？美国骨科医生Sherri Tenpenny博士，作为一名反对疫苗使用的激进运动者，已使自己成为疫苗及其影响方面的专家。Tenpenny曾获得急诊医学委员会认证，担任二级创伤中心主任12年，并于1996年搬到克利夫兰，开始一家整合


一家诊疗机构，其患者遍及全美50个州以及大约17个其他国家。帮助人们戒除药物依赖是其专长。

她在2000年于华盛顿特区国家疫苗信息中心参加一次会议后，开始关注疫苗的后果。在会上，她“连续四天聆听医生、科学家、律师以及疫苗受损儿童家长的发言”，并问道：“这是怎么回事？”她从未接种过疫苗，也从未生病，而她的父亲因参军接种了一系列疫苗，却“终生病弱”。这次经历增加了她的疑问，她开始研究疾病控制中心（CDC）的疫苗文件。读完第一份文件——1998年版《疫苗接种一般建议》后，她想：“就这些？”这份文件写得很差，是糟糕的科学，于是天彭尼开始了持续至今的20年疫苗研究。她于2020年3月开始研究“Covid疫苗”，并将其描述为“致命的”。对许多人来说，正如我们所见，它们确实已经致命了。天彭尼表示，在美国“疫苗”推出的头30天内，疫苗不良事件数据库已收到超过40,000起不良事件报告。前一天，一份长达172页的文件被送到她手中。“我们有超过40,000起不良事件；超过3,100例[可能致命的]过敏性休克；超过5,000例神经系统反应。”影响从头痛到麻木、头晕和眩晕，再到手或脚失去知觉，以及异常感觉（即四肢“麻木”，人们感觉皮肤下有昆虫爬行）。所有这些都发生在头30天内，请记住，据估计，只有约10%（或更少）的不良反应和疫苗相关死亡会被正式报告。天彭尼说：

你能想到任何行业、任何行业中，自有产品诞生以来，哪一种产品在30天内就有40,000人抱怨副作用，却仍然留在市场上，而且……我们还有雇佣演员告诉人们接种疫苗有多好。我们给人们500美元只要他们接种疫苗，还有护士和医生说：“我接种了疫苗，我接种了疫苗”。

天彭尼表示，当人们开始遭受贝尔氏面瘫（面部瘫痪）、神经病变、心律失常以及通过血液疾病致死的自身免疫反应时，他们不会是“欢快跳舞的人”。“那时他们不会那么高兴，高兴了，但我们永远不会看到那些人的照片，”她说。天彭尼将“疫苗”描述为“一个设计精良的杀戮工具”。

## 没有关闭开关

尽管初始后果已经很糟糕，天彭尼表示，可能要过14个月我们才会开始看到“Covid疫苗接种者”将面临的“全面破坏”，而全面后果可能需要两年到20年才会显现。当你考虑到“Covid疫苗”的变体使用mRNA（信使RNA）理论上激活免疫系统产生保护性抗体，而无需使用实际的“病毒”时，你就能理解为什么。当它只是一个计算机程序，而且他们从未分离出他们声称的“真实东西”时，他们怎么能做到呢？相反，他们使用合成mRNA。他们将合成物质接种到体内，通过一种被称为特洛伊木马的技术被细胞吸收，以改变DNA的性质。人类DNA通过信使RNA的输入而改变，每接种一次此类新“疫苗”，DNA就会被进一步改变。这么说你就会被Cult互联网平台封杀。马克·扎克伯格对真相和人类健康的蔑视，可以从泄露给Project Veritas调查团队的一段内部Facebook视频中看出，他在视频中谈到“Covid疫苗”时说：“……我对此持谨慎态度，因为我们根本不知道基本上修改人们DNA和RNA的长期副作用。”与此同时，这个令人作呕的男人的Facebook正在审查和封杀任何说同样话的人。他必须接受纽伦堡审判，以危害人类罪受审，因为他知道自己正在审查合理的担忧，并代表拥有他的Cult剥夺人们的知情同意权。人们被他本人都曾质疑的“疫苗接种”技术杀害和伤害，而他们本可能没有接种“疫苗”，却无法获得他剥夺的信息。计划是至少每年进行一次“Covid疫苗接种”，增加其他疫苗来应对编造的“变体”，并将所有其他疫苗改为mRNA系统。辉瑞高管在2021年3月的虚拟巴克莱全球医疗保健大会上告诉股东，公众可能需要第三剂“Covid疫苗”，加上定期的年度加强针，该公司计划提高价格，以在“我们疫苗的重大机遇”中榨取利润。这些就是告诉你他们的“疫苗”安全的职业骗子、骗术高手和机会主义者。鉴于计划注入人体的mRNA数量以及其随后复制的能力，我们将看到人类遗传学从生物学向合成生物学的转变——正是Cult长期以来的计划，原因我们稍后会看到——许多人将死亡。雪莉·天彭尼就这种复制说道：

> 这就像有一个开启按钮，却没有关闭按钮，而整个机制……他们实际上给它起了个名字，称之为特洛伊木马机制，因为它允许那个[合成]病毒和那个[合成]病毒片段进入你的细胞，开始复制，甚至作为特洛伊木马插入到你DNA的其他部分。

询问绝大多数接种过“疫苗”的人，他们对成分和作用了解多少，他们会回答：“政府说这能防止我感染病毒。”政府故意制造这种错误印象，以提高接种率。你可以在雪莉·天彭尼的博客Vaxxter.com上阅读她关于健康后果的详细分析，但总结来说，以下是其中一些。她强调了比尔·盖茨的说法，即人类可以成为他们自己的“疫苗制造机器”。这个人疯了。[“疫苗”产生的]“抗体”将合成信使RNA带入细胞，损害便开始，天彭尼认为，她说肺部可能因不同程度的脓液和出血而受到不利影响，这显然会影响呼吸，并会被冠名为“Covid-19”。更为险恶的是“抗体”对巨噬细胞的影响，巨噬细胞是免疫系统的一种白细胞。它们分为1型和2型，功能截然不同。她说1型是“高度警觉”的白细胞，会“吞噬”细菌等。然而，这样做可能会引起炎症，在极端情况下可能致命。她说，这些影响会被2型巨噬细胞所缓解，2型巨噬细胞会启动以平静系统并防止其失控。它们清除1型“消防队”造成的死组织碎片并减少炎症。她说，1型杀死感染，2型修复损伤。这是她关于“Covid疫苗接种”的结论：她说，mRNA“抗体”通过附着在2型巨噬细胞上并使其失活来阻断它们。这意味着，当1型反应由感染触发时，就没有什么能通过平静一切来阻止其失控。她说，有一个开启开关，但没有关闭开关。接下来可能是“完了，见面再见”。

## 遗传自杀

天彭尼还强调了自身免疫疾病的潜在风险——身体攻击自身——这种情况自疫苗出现以来就与疫苗有关联。将合成外来物质注入细胞可能导致免疫系统陷入恐慌，认为身体正被入侵者压倒（事实正是如此），后果同样可能是致命。有一种被称为“细胞因子风暴”的自身免疫反应，我将其比作一个房主因入侵者而惊慌，拿起枪向四面八方随机射击，最后开枪打向自己。免疫系统针对威胁释放出一种称为细胞因子的炎症反应风暴，身体便自寻死路。教训是，你随意干涉身体的免疫反应必将自食其果，而这些“疫苗”严重地——根本上——干涉了免疫反应。天彭尼提到一种称为过敏性休克的后果，这是一种严重且高度危险的过敏反应，当免疫系统


会向体内大量注入化学物质。她举例说，被蜜蜂蜇一下会使免疫系统对这些化学物质产生敏感性。当人们多年后再次被蜇时，免疫反应可能非常剧烈，以至于导致过敏性休克。Tenpenny 将这种与“Covid 疫苗”相关的“休克”与一种叫做聚乙二醇或 PEG 的东西联系起来。数十年来，在包括食品、饮料、皮肤霜和“药品”在内的各种产品和工艺中使用 PEG，导致大量人群对其产生敏感性。研究声称，约 72% 的人因 PEG 而产生抗体，而 1960 年代这一比例仅为 2%，对其过敏性超敏反应正成为日益令人担忧的问题。Tenpenny 指出，“mRNA 疫苗”包裹在聚乙二醇的“气泡”中，有可能通过免疫敏感性引起过敏性休克。许多报道称，人们在接种“Covid 疫苗”后出现这种反应。当人类接种越来越多的这些“疫苗”时，我们认为会发生什么？

Tenpenny 说：“我们看到的所有这些照片，人们身上出现这些皮疹……这些渗液性皮疹，手臂上的大反应等等——这很可能是对聚乙二醇的急性过敏反应，而你之前已经对其产生了敏感和致敏。”

那些没有长期研究阴谋及其幕后黑手的人可能会认为，让人群对 PEG 敏感，然后将其放入这些“疫苗”中，只是巧合。并非如此。这反而是当前事件被精心且冷酷策划的证明，也是我们所面对的阴谋规模的体现。Tenpenny 进一步解释，“疫苗”mRNA 程序可以突破血脑屏障，而血脑屏障保护大脑免受毒素和其他会导致功能障碍的垃圾的侵害。在这种情况下，它们可以制造两种蛋白质来损害大脑功能，导致肌萎缩侧索硬化症（ALS），这是一种进行性神经系统疾病，会导致肌肉控制丧失，以及额叶退化——阿尔茨海默病和痴呆症。免疫学家 J. Bart Classon 发表了一篇论文，将 mRNA“疫苗”与朊病毒病联系起来，朊病毒病可能导致阿尔茨海默病和其他形式的神经退行性疾病，而其他人则指出，它可能以使女性不孕的方式影响胎盘。在下一章中，这将变得非常重要，届时我将讨论这种非疫苗的其他方面，这些方面与其纳米技术以及从注射者到未注射者的传播有关。

## 精通愚蠢

Tenpenny 描述说，研究已证实，这些由“疫苗”产生的抗体可以与人体一系列其他组织相互作用，并攻击包括肺在内的许多其他器官。“这意味着，如果你面前站着一百个人，他们都打了这针，他们可能会有上百种不同的症状。”有人真的认为像女王、托尼·布莱尔、克里斯·惠蒂、安东尼·福奇以及所有其他精神病患者这样的邪教走狗，在我们看到的照片中真的接种了这种“疫苗”吗？绝无可能。为什么医生不都告诉我们“Covid 疫苗”的所有这些危险和后果？相反，他们为什么鼓励和施压病人去打针？我们别以为医生和医护人员不会愚蠢、懒惰和精神病态，更何况还有给注射的经济诱因。Tenpenny 再次说道：

有些人会直接死于疫苗，但大量人群将在 42 天到一年左右开始变得极其生病，并患上各种自身免疫性疾病。那些说“恭喜你打了那支疫苗”的愚蠢医生，他们打算怎么办？他们会说什么？“哦，一定是变异了，我们需要再加一剂那支疫苗。”

因为现在，疫苗不再是一剂或两剂，而是需要三剂或四剂，因为那些愚蠢的医生不花时间去了解它。如果我能坐在客厅里读一篇 19 页的论文和其他几篇来学习这些，他们也能。我没什么特别的，我只是花时间去做而已。

还记得 NHS 和电视医生 Sara Kayat 怎么说的吗？她说“Covid 疫苗”能“100% 预防住院和死亡”。医生和其他职业一样可能是白痴，不应该被崇拜为无懈可击。他们并非如此，远非如此。许多医学和科学“专家”背后，是一个试图向你隐瞒自己的无知蠢货，尽管在“Covid”时代，许多人像英国重复叙事的“电视医生”希拉里·琼斯那样失败了。反对少数敢于反对“疫苗”的真正医生和科学家的，是邪教全球国家的整个大厦，以政府、医疗系统、公司、主流媒体、硅谷以及一支愿意为了金钱而说任何话、通过推行党路线来提升职业生涯的顺从医生、医护人员和科学家大军的形式存在。如果你这样做，你就是“专家”；如果你不这样做，你就是“反疫苗者”和“Covidiot”。接种“疫苗”的压力是不间断的。

我们甚至看到报道声称“疫苗”可以帮助治愈癌症和阿尔茨海默病，让瘸子行走。我正等着宣布它能早上给你端咖啡、晚上给你做茶。正如“Covid”的症状似乎每周都在增加，“疫苗”的奇迹也是如此。美国超市巨头 Kroger Co. 为 35 个州近 50 万名员工提供 100 美元奖励以接种“疫苗”，而甜甜圈连锁店 Krispy Kreme 承诺为“已接种”的顾客在 2021 年剩余时间里每天提供一个免费糖霜甜甜圈。改变你的 DNA，你就会得到一个甜甜圈，尽管我们可能不需要给你很久。这样的优惠和激励证实了绝望。

也许最糟糕的疫苗闹剧是英国“卫生大臣”马特·汉考克（Matt-the-prat Hancock）在直播电视上，在推广开始时看了一段有人接种“疫苗”的片段后。汉考克假哭假得如此糟糕，令人尴尬。自诩“英国大脑”的皮尔斯·摩根，这位支持封锁、支持“疫苗”、支持“疫苗护照”的电视主持人配合了汉考克——“你对此很激动”，他说，回应的是如此糟糕的表演，以至于在学校圣诞剧中都会被指出，而如今的圣诞剧大概会包括戴口罩的玛丽和耶稣、保持六英尺距离的三博士，以及被“帐篷软禁”的牧羊人。效忠体制的摩根发推说：“喜欢到处都要新冠疫苗护照的想法：航班、餐馆、夜店、足球、健身房、商店等。是时候让否认新冠、反疫苗的疯子们被戳穿他们的胡说八道虚张声势，并禁止他们去任何负责任的公民去的地方了。但愿我能像他那样有才华。想想看，摩根，一个专门大声压过任何与他意见不同的人的人，在失业后被誉为言论自由英雄，当时他像个把奶嘴扔出婴儿车的孩子一样冲出直播节目的片场。如果他是言论自由英雄，那我们就真有麻烦了。顺便说一句，我完全不知道‘bullsh*t’是什么意思，那个*完全让我困惑。

邪教急于将其合成DNA改变的药剂注入每个人，并一直在使用每一个谎言、伎俩和恐吓来做到这一点。关于“为什么？”的问题，我们现在将予以解答。

## 第十章

## 人类 2.0

> 我相信，到本世纪末，用词和普遍受教育的舆论将发生如此巨大的变化，以至于人们可以谈论机器思考而不期望受到反驳——艾伦·图灵（1912-1954），“人工智能之父”

我几十年来一直在揭露将人体从生物状态转变为合成生物状态的计划。我将称之为“人类 2.0”的新人类，计划连接到人工智能和全球人工智能“智能电网”，该电网将作为一个全球系统运行，人工智能将控制从你的冰箱到供暖系统再到你的汽车乃至你的思想的一切。人类将不再是“人类”，而是后人类和次人类，其思维和情感过程将被人工智能取代。

我说的话听起来疯狂且超出科幻范畴，我能理解这一点。对于任何平衡、理性的头脑来说，这都是疯狂的。然而，今天，那个世界正在成为现实，这将“Covid 疫苗”置于其真实语境中。雷·库兹韦尔是超级犹太复国主义“计算机科学家、发明家和未来学家”，也是奇点大学的联合创始人。奇点是指人类与机器的融合，即“超人类主义”。库兹韦尔曾表示，人类将在不断重复出现的 2030 年期间连接到网络“云端”：

我们的思维……将是生物思维与非生物思维的混合体……人类将能够扩展其局限性并在“云端”思考……我们将在通往……的入口处设置网关



我们大脑中的云端……我们将逐渐融合并增强自己……在我看来，这就是……作为人类的本质——我们超越自身的局限。当技术远远优于我们本身时，仍然属于人类的那一小部分会变得越来越小，直到完全可以忽略不计。

他们试图将这种我们所熟知的人类终结包装成下一阶段的“进化”，届时我们将变成超人类，成为“神一般的存在”。他们在对你撒谎。震惊了吗？民众，尤其是年轻人，已被操纵成对旨在终身奴役他们的技术上瘾。首先他们诱导人们对智能手机（手持设备）上瘾；接着转向贴身技术（可穿戴设备）；然后开始入侵人体（可植入设备）。我早就警告过植入芯片人类的计划，而现在我们正进入那个时代。我们不应被误导以为这仅指我们能看到的芯片。最重要的是被称为智能尘、神经尘和纳米机器人的纳米芯片，它们小到人眼无法看见。纳米技术无处不在，越来越多地出现在食品中，并由比尔·盖茨资助的天空工程释放到大气层中，目的是“遮蔽太阳”和“拯救地球免受全球变暖之害”。盖茨一直在资助一个项目，向瑞典上空平流层喷洒数百万吨白垩（碳酸钙），以“调暗太阳”并冷却地球。科学家警告说，这一举动可能以无人能预测的方式对天气系统造成灾难性后果，反对意见导致瑞典太空署宣布该“实验”不会按计划在2021年夏季进行；但这显示了邪教在调暗太阳影响方面的方向，并且还有一个相关计划来改变地球的大气层。谁给精神病患者盖茨权力来指挥整个人类种族并拆解行星系统？只要这个人还在外面，世界就不会安全。

全球变暖骗局让太阳，如同生命之气一样，变成了令人恐惧的东西，而两者对健康和人类生存都是必不可少的（更多颠倒）。身体通过涉及……胆固醇的过程将阳光转化为重要的维生素D。这就是我们也被告知要恐惧的胆固醇。我们被敦促服用大药厂的他汀类药物来降低胆固醇，这一切都是有系统的。降低胆固醇意味着减少维生素D的摄取，随之而来的是多种健康问题。至少如果你长期服用他汀类药物，就能省去政府为你支付养老金的麻烦。阻挡阳光的输送系统广泛被称为化学尾迹，尽管它们也有更深层的议程。它们起初看起来像是飞机在高空冷空气中拖出的凝结尾迹或凝结云。凝结尾迹消散得很快，而化学尾迹不会，它们会扩散到整个天空，最终其内容物落到地面。我多次目睹飞机在清澈的蓝天上交叉飞行，释放化学尾迹，直到天空看起来像阴天一样。化学尾迹包含许多对人类和自然世界有害的东西，包括有毒重金属、铝（见阿尔茨海默症）和纳米技术。雷·库兹韦尔在没有明说的情况下揭示了原因：“纳米机器人将把我们周围的所有物质都注入信息。岩石、树木，一切都将变成这些智能生物。”你如何传输这个？从天空中。自复制纳米机器人将把一切连接到智能电网。摩根隆病现象始于化学尾迹时代，这种相关性导致它被称为“化学尾迹病”。自复制纤维出现在体内，可以通过皮肤拉出。摩根隆纤维在体外继续生长，并具有一种人工智能。我在《幻影自我》中对此有更详细的论述。

## '疫苗'操作系统

带有自复制合成材料的“新冠疫苗”也旨在建立人类与库兹韦尔“云端”之间的连接。美国医生、真理的忠实倡导者、拥有20多年医疗经验的佐治亚州内科专家Carrie Madej，揭示了假“疫苗”的纳米技术方面。她解释说，至少莫德纳和辉瑞合成药剂中的一种成分是“脂质纳米颗粒”，它们“就像微小的计算机位元”——一种被称为纳米机器人和水凝胶的“科幻物质”，可以“随时被触发以释放其载荷”并充当“生物传感器”。这种合成物质具有“从你的身体中积累数据的能力，比如你的呼吸、你的呼吸、思想和情绪，各种各样的东西”，每支注射器可以携带一百万个纳米机器人：

这种物质因为就像你体内的小型计算机碎片，疯狂，但这是真的，它可以做到，[并且]显然具有通过Wi-Fi运作的能力。它可以接收和传输能量、信息、频率或冲动。这些公司从未解决过这个问题。这对人类意味着什么？

想象一下，这种物质进入你的体内，它可以对周围的一切做出反应，5G、你的智能设备、你的手机，那会发生什么？如果还有别的东西在触发它，比如冲动或频率，那又会怎样？我们在人体内有某种完全异质的东西。

Madej表示，她的研究揭示，手机和其他设备发出的电磁（EMF）频率在“疫苗”推广的同一时期大幅增加，她看到越来越多的人出现辐射问题，因为5G和其他电磁技术正在扩展并引入学校和医院。她说，她检查的设备发出的电磁辐射让她“震惊不已”。这一切都完全合理，并与我几十年的工作相吻合，当你想到莫德纳在文件中将其mRNA“疫苗”称为“操作系统”时：

认识到mRNA科学的广泛潜力，我们着手创建一个mRNA技术平台，其运作方式非常类似于计算机上的操作系统。它的设计目的是可以与不同的程序即插即用、互换。在我们的情况中，“程序”或“应用”是我们的mRNA药物——编码蛋白质的独特mRNA序列……

……我们的mRNA药物——“生命的‘软件’”：当我们有新mRNA药物的概念并开始研究时，基本组件已经到位。一般来说，从一种潜在的mRNA药物到另一种，唯一改变的是编码区域——指导核糖体制造蛋白质的实际遗传代码。利用这套指令集使我们的实验性mRNA药物具有类似软件的特性。我们还能够在单一的实验性mRNA药物中结合编码不同蛋白质的不同mRNA序列。

谁需要真正的“病毒”，当你可以创建一个计算机版本来证明将你的操作系统注入整个人类种族是合理的，从而让活生生的人变成赛博格？“疫苗”中被忽略的是合成材料与身体之间的数字连接，我之前用人类DNA入侵计算机的研究强调过这一点。在一个层面上，身体是数字化的，基于数学代码，我将在下一章详细说明。那些荒谬地声称mRNA“疫苗”不是为了改变人类遗传的人，应该解释2017年TED演讲中莫德纳首席医疗官Tal Zaks博士的话。他说，在过去30年里，“我们一直在经历这个惊人的数字科学革命，我今天来这里告诉你们，我们实际上正在入侵生命的软件，并且这正在改变我们对疾病预防和治疗的看法”：

> 如果你想想我们试图做什么。我们获取了信息以及我们对该信息的理解，以及该信息在细胞中如何传输，我们获取了对医学和如何制药的理解，并将两者融合。我们将其视为信息疗法。

我几十年来一直在写作，身体是一个与自身和更广阔世界沟通的信息场。这就是为什么



被视为信息的辐射可以通过5G等现象改变身心的信息场，并改变其性质和功能。“信息疗法”意味着改变身体的信息场并改变其运作方式。DNA是信息的接收器-发射器，可以通过mRNA合成信使等信息发生突变。实现这一目标的技术一直准备就绪，在地下基地和其他秘密项目中等待，以便在“Covid”骗局实施时推出。如此短暂且无关紧要的“试验”仅供公众消费。当他们说“疫苗”是“实验性的”时，这并不真实。对于不知道发生了什么的人来说，它可能看起来是“实验性的”，但试验早已完成，以确保邪教得到其想要的结果。Zaks说，测序人类基因组花费了数十年，于2003年完成，但现在他们可以在一周内完成。他所说的“他们”是指在公共领域运作的科学家。在秘密项目中，他们早在2003年之前很久就已经在一周内测序基因组了。

## mRNA洪流

莫德纳文件极具意义地指出，其指导前提是：如果将mRNA作为药物用于一种疾病有效，那么它也应该对许多疾病有效。他们正在利用其平台提供的灵活性以及mRNA在蛋白质合成中发挥的基本作用，来追求针对广泛疾病的mRNA药物。莫德纳正在证实我2020年所说的话：多种“疫苗”已为“Covid”（以及后来捏造的“变异株”）规划，且之前的疫苗将被转换为mRNA系统，向体内注入大量基因操纵性合成材料，以确保转变为合成生物状态。“疫苗”旨在作为长期暴露的邪教减人口议程的一部分，杀死惊人的数量的人，并转变其余的人。鉴于此是目标，你可以理解为什么对每个人都要为一种所谓的“疾病”进行“疫苗接种”存在如此歇斯底里的需求，该疾病的估计“感染”到“死亡”比率为0.23%-0.15%。在我写作时，儿童正在试验中接种“疫苗”（他们的父母是耻辱），越来越年轻的人正在为一种“病毒”接种疫苗，即使你相信它存在，它对他们造成伤害的几乎也是零。一名12岁女孩在“试验”中遭受的可怕影响由一名家属透露，包括严重的脑部和胃部问题，涉及肠梗阻以及无法吞咽液体或固体。她进食或饮水就会呕吐，背部、颈部和腹部剧痛，从腰部以下瘫痪，导致无法自主排尿。当女孩最初被送往医院时，医生说这全是她心理作用。她是由父母报名参加“试验”的，对于他们，任何言语都不足以形容。除非你看到“疫苗”真正是什么——一个改变身体的东西，否则这一切“Covid疫苗”的疯狂都毫无意义。合成生物学或“SynBio”是一门快速出现和扩展的科学学科，涵盖从基因和分子工程到电气和计算机工程的一切。合成生物学以以下方式定义：

- 一门多学科研究领域，旨在创造新的生物部件、设备和系统，或重新设计自然中已存在的系统。
- 使用物理工程和基因工程的混合物来创造新的（因此是合成的）生命形式。
- 一门新兴的研究领域，旨在结合生物学、工程学及相关学科的知识和方法，在设计化学合成DNA方面创造具有新颖或增强特性和性状的生物体（包括人类在内的合成生物体）。

目前正在开发合成血液、皮肤、器官和肢体，以及由3D打印机生产的合成身体部件。这些都是合成人类计划的所有要素，而奇异点大学联合创始人彼得·迪亚曼迪斯的这番评论，在“Covid”骗局和对拒绝接种“疫苗”者的制裁背景下，可以以全新的视角来看待：

任何试图抵制向前进步[走向超人主义]的人，都在抵制进化，从根本上说，他们将被淘汰。这不是好坏的问题。它将会发生。

“抵制进化”？纯粹是胡说八道。这些人的傲慢无有止境。他“它将会发生”的咒语，是另一种说法“抵抗是徒劳的”，旨在击退反击者的精神，我们绝不能上当。将这种基因转变的“疫苗”注入每个人，对邪教实现完全控制的计划至关重要，而达到这一目标的急切之情显而易见。疫苗护照是其中的主要因素，它们也是一种“抵抗是徒劳的”形式。绝不是。洛克菲勒基金会资助的2013年在中国举行的“健康会议”论文中说：

我们将与人工智能进行更多互动。利用机器人技术和生物工程来增强人类功能已经全面展开并将继续推进。通过基因工程或混合人类-机器人将人类重新设计为潜在的分离和不平等形式，引发了关于伦理和平等的辩论。

预计在2030年之后[又是那一年]，将出现一个新的人口结构，由技术（机器人技术、基因工程、纳米技术）生产出机器人、工程化生物体、“纳米机器人”和能够自我复制的人工智能（AI）。关于人类设计生命这一迫在眉睫的现实的影响，辩论将不断增长。

今天发生的一切是如此长期的计划。执行世界政府意志的世界军队本应是一支机器人军队，而非人类军队。当今的军队及其技术“增强”的部队、无人驾驶飞机和无人驾驶车辆，只是通往那个目标的垫脚石。人类士兵被用作邪教的炮灰，是时候他们意识到这一点，并为民众的自由而工作，而不是为他们自身和家庭的毁灭而工作——警察也是如此。加入我们，让我们解决这个问题。强迫我自身毁灭的现象在“Covid”时代广泛存在，演艺和娱乐行业中觉醒的“luvvies”支持“Covid”规则，这些规则已经摧毁了他们的职业，公众中那些在商店门口贴上“因Covid关门——保持安全”标志的人也是如此，而其中许多商店永远不会重新开业。这是一种自虐，而且绝对是疯狂。

## 跨性别 = 超人主义

当某事物凭空爆发并突然无处不在时，这总是邪教的议程，同样，在“跨性别主义”名义下渗透到社会方方面面的索赔和要求的浪潮也是如此。“trans”一词非常“时髦”，以下是词典定义：

一个前缀，意思是“横跨”、“通过”，出现……于源自拉丁语的借词中，特别用于表示从一个地方到另一个地方的移动或传递（transfer；transmit；transplant）或完全改变（transform；transmute），或构成形容词，表示“穿过”、“在……的另一边”或“超越”所命名的地方（transmontane；transnational；trans-Siberian）。

跨性别意味着超越性别，超人意味着超越人类。两者都是邪教计划的方面，旨在将人类身体转变为无性别的合成状态。人类2.0并非设计用于生殖，而是将通过技术生产，无需父母。新人类将意味着父母的终结，因此男性，以及越来越多的女性，正在成为剥夺其权利和地位的目标。父母权利正以越来越快的速度消失，原因相同。当没有生殖和性别时，新人类将不再需要男性或女性。也许，看似永远处于狂热状态的跨性别运动，现在可能会思考它是如何被利用的。这从来不是关于跨性别权利，后者只是混淆性别（尤其是年轻人）的临时借口，以走向融合性别。跨性别活动不是目的；它是达到目的的手段。我们再次看到创造性破坏的技巧，即你破坏现状，以你想要的形式“重建美好”。性别现状必须被



被说服相信你可以拥有100种或更多性别，从而被摧毁。由邪教拥有的BBC制作的一档面向9至12岁儿童的节目推广了100种性别的叙事。这个想法可能是最荒谬的胡说八道，但重要的是不是什么是真实的，而是你能让人们相信什么是真实的。一旦2+2=4的性别通过灌输、恐吓和2+2=5被瓦解，那么新的无性别常态就可以与Human 2.0一起取而代之。奥尔德斯·赫胥黎在1932年的预言性著作《美丽新世界》中揭示了这个计划：

自然生殖已被废除，儿童是在“孵化和调节中心”中被创造、脱瓶和抚养的。从出生起，人们就在基因上被设计以适应五个种姓之一，这些种姓进一步分为“加”和“减”成员，旨在在世界国家的社会和经济阶层中担任预定的职位。

赫胥黎怎么可能在1932年知道这些？原因与乔治·奥威尔在1948年了解大兄弟国家的原因相同，我引用的邪教内部人士在1969年就知道了，而我自20世纪90年代初就知道了。如果你与邪教有联系，或者你拼命工作来揭露这个计划，你就可以预测未来。这个过程很简单。如果有一个针对世界的计划，且没有任何东西干预阻止它，那么它就会发生。因此，如果你提前传达这个计划，人们会认为你预测了未来，但你并没有。你揭示了这个计划，如果没有干预，它将成为人类的未来。我所做的一切的全部原因，就是为了警告足够多的人以激发干预，也许现在那个时刻已经到来，因为邪教及其意图对任何头脑正常的人来说都显而易见了。

## 未来已到

赫胥黎描述的用于取代亲代生殖的技术子宫已经在开发中，而它们只是我们在公开领域知道的项目。以色列科学家于2021年3月告诉《以色列时报》，他们使用人工子宫将250细胞的胚胎培育成器官完全形成的小鼠胎儿，他们说这一发展可能为在子宫外孕育人类铺平道路。魏茨曼科学研究所的雅各布·汉纳教授说：

我们在发育第五天从母体中取出小鼠胚胎，当时它们只有250个细胞，并将它们放在孵化器中，从第五天到第十一天，到那时它们已经长出了所有器官。

到第十一天，它们会自己制造血液，并拥有跳动的心脏和完全发育的大脑。任何人看了它们都会说：“这显然是一个具有小鼠所有特征的小鼠胎儿。”它们已经从一团细胞变成了先进的胎儿。

一种特殊液体用于在实验室培养皿中滋养胚胎细胞，它们漂浮在液体上以复制胚胎发育的第一阶段。汉纳说，孵化器为其发育创造了所有合适的条件。这种液体为胚胎提供“它们所需的所有营养、激素和糖”，并配合一个定制的电子孵化器，控制气体浓度、压力和温度。然而，地下基地和其他秘密地点的尖端技术将比这先进光年，这一点在2017年由《伦敦卫报》报道过：

我们正在接近一项生物技术突破。外生殖，即完全外部子宫的发明，可能会彻底改变人类生殖的本质。今年4月，费城儿童医院的研究人员宣布开发出了一种人工子宫。

该文章的标题是“人工子宫可能很快成为现实。这对女性意味着什么？”对儿童意味着什么是一个更大的问题。没有母亲可以建立联系，只有一台机器，为在由机器统治的世界中进行毫无灵魂的互动和控制的生活做准备（参见《黑客帝国》电影）。现在观察“新冠”骗局的精心操纵，人类互动和温暖已因保持距离、隔离和恐惧而被削弱，人们通过机器沟通的规模前所未有。

这些都是同一幅图中的点，还有所有个人助手、小工具和儿童玩具，孩子们和成年人通过它们与AI沟通，仿佛它是人类。导航上的AI“声音”也应包括在内。所有这些都是为邪教的终局做心理准备。在你能与AI建立物理连接之前，你必须先建立心理连接，而人们正在通过这种日益增加的人类-AI互动被调节去做这件事。描述超人类、机器人反乌托邦的电影和电视节目与一种称为“预先编程”的现象有关，即计划中的世界在电影、电视和广告中到处被描绘。这在意识和潜意识中进行调节，使人们熟悉计划中的现实，以便在它真正发生时稀释抵抗。原本会令人震惊的变化变得不那么震惊了。我们有年幼的孩子被踏上跨性别转型手术之路，在青春期阻滞剂的作用下，在他们年纪尚小、绝对无法做出那些改变一生的决定时。

瑞秋·莱文是一名儿科和精神病学教授，她相信以这种方式治疗儿童，在被乔·拜登（邪教）提名并确认为美国卫生与公众服务部助理部长后，成为美国最高级别的公开跨性别官员。活动家和政府推动法律，剥夺父母在子女转型过程中的发言权，以便孩子们可以被孤立和操纵，同意不可逆的医疗程序。加拿大父亲罗伯特·胡格兰在2021年被温哥华最高法院拒绝保释，并继续入狱，因为他违反了一项法院命令，该命令要求他就其年轻的未成年女儿保持沉默，该女儿正在未经父母同意的情况下被提供改变一生的激素治疗。12岁时，该女孩的“学校辅导员”说她可能是跨性别者，将她转介给医生，并告诉学校把她当男孩对待。这是另一个例子，即服务于国家的学校对儿童生活施加越来越多的控制，而父母的控制却越来越少。

可鄙且极端的儿童虐待正在世界各地发生，因为邪教的性别融合行动正在进入超光速。

## 为什么要对男性开战——现在又是女性？

关于人工子宫对女性意味着什么的问题，理应被提出。答案可以体现在女性权利的删除中，涉及体育、更衣室、厕所和地位，以支持那些声称自己认同为女性的男性身体的人。我可以自认是登山者，但这并不意味着我能爬山，就像生物学上的男人不能成为生物学上的女人一样。如此相信是信念胜过事实现实的胜利，这正是一切“醒悟”文化的感知基础。女性体育正在被摧毁，允许那些拥有男性身体并声称自己认同为女性的人与女孩和女性“竞争”。拥有男性身体的“女性”凭借更大的肌肉量、骨密度、力量和速度主导“女性”比赛。有了这种劣势，女性体育失去了所有意义。为了说明这一点，近300名美国高中男生跑得比世界上最快的女性短跑选手还要快。女性正在看到她们之前受保护的空间被男性身体入侵，仅仅因为他们声称自己认同为女性。这就是他们需要做的全部，以便在拜登“平等法案”下进入所有女性空间和活动，该法案以通常的奥威尔式“醒悟”颠倒方式摧毁了女性的平等。男性性犯罪者已经在声称自己认同为女性以获得转移后，在女性监狱中犯下了强奸罪。这对“醒悟”的“平等”伪君子来说难道不重要吗？一点也不重要。对跨性别活动家背后的邪教操纵者和资助者来说，重要的是推动性别融合，朝着无性别“人类”迈进。当你试图强加像这样或“新冠”骗局这种显而易见的胡说八道时，胡说八道能够占上风的唯一方式就是通过审查和恐吓异议者、删除事实信息，以及对不加质疑、困惑和天真之人的编程。你不需要扫视世界太久就能看到所有这些事情都在发生。





许多妇女权利组织已经意识到，花费很长时间才获得的权利和地位正在被侵蚀，而且这是有系统的。全球妇女人权运动的Kara Dansky表示，拜登上任后立即发布的跨性别行政命令、随后的命令以及随后的《平等法案》立法“试图在法律中抹除妇女和女孩这一类别”。没错。我在很久以前开始的对男性的战争（许多女性在其中扮演关键角色）期间就说，这将演变成对她们的战争。这个邪教正在逐步淘汰男性和女性两种性别。为了逃脱惩罚，他们被挑起冲突，忙于互相争斗，而邪教则在没有统一回应的情况下完成任务。团结，人们，团结。我们需要到处团结。跨性别是目前唯一的主流，是迈向无性别人类的重大一步。这从来都不是关于跨性别者的权利，也从来不是。醒世政治正确正在出于同样的目的删除与性别相关的词汇。“醒世派”认为这是为了“包容”，但事实恰恰相反。他们正在删除描述性别的词汇，因为性别本身正在被Human 2.0删除。“男人”、“女人”、“母亲”和“父亲”等术语正在大学和其他机构中被删除，取而代之的是无性别的、非跨性别的“个体”和“监护人”。合乎伦理护理伙伴关系的妇女权利活动家Maria Keffler说：“孩子们从幼儿园起就被教导，有些男孩有阴道，有些女孩有阴茎，而且孩子们可以成为他们想要的任何性别。”我们真的相信，世界各国突然在同一时间有了让变装皇后进入学校或在当地图书馆给非常年幼的孩子读跨性别故事的想法吗？这是在通向性别融合的道路上对性别进行冷酷计算的混淆。来自南加州的心理学家Suzanne Vierling提出了另一个重要观点：

昨天忍受妇科医学实验的女奴，今天是在蓬勃发展的性别过渡领域被宰割的女童。卵巢被切除，将她推入绝经期和骨质疏松症，进入未知领域，父母的权利和权威被摧毁。

父母权利的侵蚀是一个普遍主题，符合邪教抹除“父母”这一概念本身的计划，而“卵巢被切除，将她推入绝经期”意味着什么？出生为女性的人失去了生育能力——这是终结我们所知人类的另一种方式。

## Eliminating Human 1.0 (before our very eyes)

为Human 2.0铺平道路，必须淘汰Human 1.0。这正在通过精子数量锐减，以及通过化学品、辐射（包括男性口袋里的智能手机）和mRNA“疫苗”的猛烈攻击使女性不育来实现的。常见的农业农药也对人类生育能力造成毁灭性影响。我长期以来一直在书籍中追踪精子数量的崩溃，2021年，生育科学家和生殖流行病学家Shanna Swan出版了一本书，名为Count Down: How Our Modern World Is Threatening Sperm Counts, Altering Male and Female Reproductive Development and Imperiling the Future of the Human Race。她报告称，全球生育率在1960年至2016年间下降了一半，而美国的出生率低于维持人口所需水平的16%。女性正在经历卵子质量下降、更多流产，更多夫妇遭受不孕不育之苦。其他发现包括勃起功能障碍增加、婴儿男孩出现更多生殖器官异常、男性受孕问题，以及男性激素睾酮水平急剧下降，这可以解释为什么许多男性失去了骨气和男子气概。在“新冠”骗局期间，这一点非常明显，女性在反抗者中非常突出，而那些高大强壮的大汉却低下了头，用尿布蒙住脸，安静地顺从了。精神控制专家Cathy O’Brien还指出，全球教育在体育和课堂中引入了“我们都是赢家”的概念：“竞争被化解了，进而化解了反击的意识。”这是“公平”学说的另一个版本，即拉低而不是提升。在受邪教控制、怀有全球野心的中国，政府在2021年1月发布计划，从幼儿园到高中为男孩“培养男子气概”，以应对“男子气概危机”，这形成了鲜明对比。一位政府顾问说，如果不采取行动，男孩很快就会变得“脆弱、胆小和娘娘腔”。不要指望在被针对的西方会有类似政策。一项2006年的研究表明，2002年的65岁男性睾酮水平比1987年的65岁男性低15%，而一项2020年的研究发现，年轻成人和青少年也存在类似情况。男性正在获得睾酮替代疗法的处方，这会导致精子数量进一步大幅下降，多达99%的人在治疗期间精子数量降至零。更多精子有缺陷且功能失常，有些有两个头，或者不追逐卵子。

一类被称为邻苯二甲酸盐的合成化学品正被归咎于这一下降。它们无处不在，存在于塑料、洗发水、化妆品、家具、阻燃剂、个人护理产品、农药、罐头食品甚至收据中。为什么是收据？每个人都会接触它们。不要让任何人自欺欺人，认为这一切不是有系统地推进长期以来的人体转型议程。邻苯二甲酸盐模拟激素并扰乱激素平衡，导致睾酮下降和男婴生殖器官先天缺陷。由于河流中的邻苯二甲酸盐和其他毒素，动物和鱼类也以同样的方式受到影响。当河流和溪流中的化学品导致鱼类变成同性恋或改变性别时，这指向了为什么同性恋者和性取向困惑者大幅增加的原因。我并不在乎人们选择什么性取向，但如果它受到化学污染和消费的影响，那么我们需要知道。有人真的认为这与跨性别议程、对男性的战争以及对男性“有毒男子气概”的谴责无关吗？你看，接下来会跟上“有毒女性气概”。这已经在发生了。当母乳喂养变成“胸部喂养”，孕妇变成“孕妇人”，伴随着所有其他醒世派的废话，你知道世界正在疯狂，一场邪教骗局正在进行。跨性别活动家正在推广邪教议程，而邪教亿万富翁们支持和资助这种疯狂，他们为人类的极度愚蠢而笑入梦乡，人类必将在遥远的星系中因其愚蠢而臭名昭著。

## 'Covid vaccines' and female infertility

我们现在可以看出为什么“疫苗”与女性潜在不孕有关联。辉瑞前副总裁兼首席科学顾问Michael Yeadon博士和德国的Wolfgang Wodarg博士于2020年12月向欧洲药品管理局提交请愿书，敦促他们在进一步研究完成之前，停止辉瑞/BioNTech疫苗和所有其他mRNA试验。他们特别担心对生育能力的可能影响，即“疫苗”产生的抗体攻击负责发育胎盘的蛋白质Syncytin-1。结果将是接种“疫苗”的女性出现“持续时间不确定”的不孕，胎盘无法形成。辉瑞/BioNTech试验方案第10.4.2节规定，孕妇或可能怀孕的女性不应接种mRNA疫苗。第10.4节警告接种mRNA疫苗的男性“禁欲，不进行异性性交”且不捐赠精子。英国政府表示，不知道mRNA程序是否会影响生育能力。不知道？这些人必须进监狱。英国政府的建议起初没有推荐孕妇接种疫苗，并表示她们在“接种”后至少两个月内应避免怀孕。后来，“建议”更新为，只有当利大于弊时，孕妇才应接种“疫苗”，以保护母亲和胎儿。那到底是什么意思？随后，“自然流产”开始在不良反应报告系统中出现并迅速增加，而该系统只包含一小部分不良反应。成千上万且不断增加的“已接种”女性描述了月经周期的变化，包括经血量增多、月经不规律以及绝经后再次月经——这些都与生殖影响有关。女性排出血块和子宫内膜，而男性报告勃起功能障碍和血液影响。大多数



所有未接种疫苗的女性中，有相当一部分在与“接种过疫苗”的人接触后开始报告类似的月经变化，男性和儿童也受到了影响，出现鼻出血、血栓和其他状况。“脱落”是指接种过疫苗的人可以释放疫苗内容物以影响未接种者，但情况不同。“接种过疫苗”的人不再像以前那样声称在“疫苗”中排放“活病毒”，因为假的“Covid疫苗”涉及合成材料和其他毒性。揭露正在发生情况的医生更倾向于使用“传播”而非“脱落”这一术语。不知何故，那些已经打过疫苗的人正在将影响传递给那些没有打过疫苗的人。Carrie Madej博士说，“疫苗”中的纳米内容物可以对周围其他人“充当天线”，这与我自己的结论完美吻合。这种“疫苗”传播现象在书籍进入制作阶段时开始为人所知，我将在后记中进一步阐述这一点。

疫苗对不育的影响是众所周知的。世界卫生组织在2014年被指控在肯尼亚对数百万女性实施绝育，相关疫苗的内容证实了这一证据。同一个在“Covid”骗局背后的WHO承认其参与疫苗计划已超过十年。其他国家也提出了类似指控。坦桑尼亚、尼加拉瓜、墨西哥和菲律宾都提出了指控。声称可以预防名为HPV的生殖器“病毒”的Gardasil疫苗也与不育有关联。大药厂和WHO（同一事物）是犯罪和撒旦实体。还有比尔及梅琳达·盖茨基金会，它通过资金和共同利益与20家制药巨头和实验室相连接。他被指控指导联合国儿童基金会（UNICEF）、疫苗联盟GAVI及其他组织的政策，以推进疫苗议程并以女性和儿童为代价压制反对派。与此同时，盖茨希望减少全球人口。巧合？

## 大重启 = 智能电网 = 新人类

我揭露了30年的邪教议程，如今正被盖茨和世界经济论坛的Klaus Schwab等邪教代理人公开推广，他们使用“大重启”、“重建更美好”以及“一个反思、重新想象并重置我们世界的罕见但狭窄的机会窗口”等代号术语。是什么提供了这个“罕见但狭窄的机会窗口”？“Covid”骗局提供了。是谁制造的？他们制造的。我不久前出版的书籍曾警告过计划中的“物联网”（IoT）及其对人类自由的影响。这是将所有技术连接到互联网和人工智能的计划，如今我们已经沿着这条路走得很远，估计有360亿台设备连接到万维网，且该数字预计将在2025年达到760亿。我进一步警告说，邪教计划超越这一点，进入“万物互联”时，人类大脑将通过AI连接到互联网和Kurzweil的“云端”。如今，我们有像Schwab这样的邪教特工，正以“身体互联网”的术语呼吁正是那个，即将物理、数字和生物融合为一个集中控制的智能电网系统，邪教称其为“第四次工业革命”。他们谈论“生物”，但他们真正指的是合成-生物，这是将人类身体和大脑完全整合到智能电网和计划取代人类思维的人工智能中所必需的。我们看到一切都在被合成操纵，包括通过GMO和智能尘埃操纵自然世界，我们吃的食物，以及人类本身，通过合成“疫苗”。我在《答案》中说过，我们会看到邪教推动合成肉来取代动物，而在2021年2月，那位如此可预测的精神病患者比尔·盖茨呼吁引入合成肉，以拯救我们所有人免受“气候变化”的影响。气候骗局就像“Covid”骗局一样，源源不断。纯素活动家对肉类的战争，是对跨性别活动家操纵的碳（哎呀，抱歉）复制品。他们毫不知情（除了他们的内核），自己正在被用来推广和强加邪教的议程，或者他们只是载体而非原因。这并不是说那些选择不吃肉的人不应该在该权利上受到尊重和支持，但掌权者另有所图。2019年12月的一篇Forbes文章，以“身体互联网是什么？它如何改变我们的世界？”为标题，突出了Schwab和邪教如此钟爱的计划。文章说，人体是最新的数据平台（记住“我们的疫苗是一个操作系统”）。Forbes非常准确地描述了这个计划，这些话几乎可以直接出自我早些时候的书籍：

身体互联网（IoB）是物联网的延伸，基本上通过被摄入、植入或以某种方式连接到身体的设备，将人体连接到网络。一旦连接，数据就可以交换，身体和设备可以被远程监控和控制。

他们实际上是在描述一个人类蜂巢思维，人类感知通过AI连接被集中指令，同时允许人们被“远程监控和控制”。从冰箱到人类思维的一切，都可能由这些疯狂的精神病患者从一个中心点进行指挥，而“Covid疫苗”对此至关重要。Forbes解释了我之前提到的可手持和可穿戴技术，随后是可植入技术的过程。文章说，身体互联网有三代，包括：

- 身体外部：这些是可穿戴设备，如Apple Watch或Fitbit，可以监测我们的健康。
- 身体内部：这些包括起搏器、人工耳蜗和数字药丸，它们进入我们体内以监测或控制健康的各个方面。
- 身体嵌入：身体互联网的第三代是嵌入式技术，其中技术与人体融合在一起，并与远程机器实时连接。

Forbes指出了脑机接口（BCI）的发展，它将大脑与外部设备合并，以实现实时监控和控制。“最终目标是通过使用大脑信号而非传统的神经肌肉通路，帮助残疾人恢复功能。”哦，滚开。脑接口技术的目标是在蜂巢思维中从中心点控制人类的思想和情感，以服务于其主人的意愿。许多人现在同意被植入芯片，以便无需钥匙即可开门。你可以认出他们，因为他们会戴着口罩、保持社交距离并排队等待“疫苗”。邪教计划在完成对全球经济的摧毁后，实施大重启货币体系，届时“货币”将通过与身体操作系统的通信进行交换。Rand Corporation，一个邪教拥有的智库，就身体互联网或IoB表示：

身体互联网技术属于更广泛的物联网范畴。但正如名称所暗示的，IoB设备在人类和小工具之间引入了更加亲密的互动。IoB设备监测人体，收集健康指标和其他个人信息，并通过互联网传输这些数据。许多设备，如健身追踪器，已经在使用……IoB设备……以及正在开发的设备可以追踪、记录和存储用户的行踪、身体功能，以及他们所见、所闻，甚至所想。

Schwab的世界经济论坛，这是一种冗长的说法，指“法西斯主义”或“邪教”，在“Covid”时代全力推进身体互联网。“我们正进入身体互联网时代”，它宣称，“通过一系列可以植入、吞服或佩戴的设备来收集我们的身体数据”。结果将是大量与健康相关的数据，可以改善世界各地的人类福祉，并在对抗“Covid-19大流行”中证明至关重要。有人认为这些小丑在意“人类福祉”吗？他们的大流行骗局故意造成了死亡和破坏。Schwab和他的同伙说，我们应该推进身体互联网，因为“跟踪症状可能帮助我们阻止感染传播，并快速发现新病例”。多么美好，但他们真正关心的只是跟踪



关于此。研究人员正在调查，通过追踪用户的心率和呼吸，从智能手表及类似设备收集的数据是否可以作为病毒感染预警。施瓦布在他的2018年著作《塑造第四次工业革命的未来》中说道：

> 技术与生命之间的界限正在变得模糊，而不仅仅是因为能够创造栩栩如生的机器人或合成生物。相反，这关乎新技术能够字面意义上成为我们一部分的能力。技术已经影响着我们如何理解自己、如何看待彼此，以及如何确定我们的现实。随着技术……让我们更深入地接触自身的部分，我们可能会开始将数字技术整合到我们的身体中。

你能看出这场游戏是什么。二十四小时控制，那些人——如果你能这么称呼他们——永远不会知道什么时候会有什么东西发出“ping”声并将他们从流通中移除。这是通向全球法西斯独裁和人类完全屈服的最明显之路，然而仍有许多人被他们邪教诱导的感知昏迷锁住，看不见这一点。

## 智能电网控制中心

人类身体正通过‘疫苗’和其他方式被转化为一种合成赛博格，能够连接到全球智能电网，该电网将从一个中心点和其他网格操纵的子地点进行控制。这些计划设在哪里？首先是中国，它是邪教最大的运营中心之一。技术控制体系和技术官僚统治在这里被孵化，以便在‘Covid’骗局于2020年从中国传出后向全球释放。另一个会让初次接触这些内容的人感到惊讶的智能电网地点是以色列。我在《触发器》中揭露过，萨巴蒂安技术官僚、情报和军事人员才是9/11恐怖事件的幕后黑手，而不是19名阿拉伯劫机者——他们 somehow 表现出能够驾驶大型客机的能力，而那些在简陋飞行学校的教练曾将其中一些人描述为笑话。9/11袭击之所以成为可能，是通过控制民用和军用航空计算机系统，以及白宫、五角大楼和相关机构的系统。看看《触发器》——它会让你大开眼界。控制和协调的力量是以色列和美国的萨巴蒂安网络，到那时它们已经渗透了整个美国政府、军队和情报系统。美国深层政府的真实名称是‘萨巴蒂安国家’。以色列是一个人口仅九百万的小国，但它是全球网络行动中心之一，在邪教眼中的重要性正迅速赶上硅谷。以色列被称为‘创业国家’，因为那里孵化了所有网络公司，拥有我之前提到过的萨巴蒂安‘网络安全’专长，这使得这些公司能够通过在下载安全软件时写入代码中的‘后门’，实时访问其客户的计算机系统。硅谷之外的萨巴蒂安网络行动中心是以色列军方网络情报部队，这是以色列历史上最大的基础设施项目，总部位于沙漠城市贝尔谢巴，涉及约20,000名‘网络士兵’。这里驻扎着一支真正的网络喷子大军，扫描社交媒体、论坛和评论列表，寻找任何挑战邪教议程的人。英国军方也有类似的机构，即其第77旅及相关行动。贝尔谢巴综合体包括为其他邪教运营的研发中心，例如英特尔、微软、IBM、谷歌、苹果、惠普、思科系统、脸书和摩托罗拉。TechCrunch.com 曾刊登一篇关于贝尔谢巴全球互联网技术中心的文章，标题为‘以色列沙漠城市贝尔谢巴正在变成网络科技绿洲’：

> 军方其精英技术部队的大规模迁移、跨国和本地公司的存在、与本-古里安大学的近距离以及慷慨的政府补贴，正在将贝尔谢巴打造为一个主要的全球网络科技中心。贝尔谢巴拥有一个充满活力的安全技术生态系统的所有要素，包括本-古里安大学及其网络安全研究生项目和网络安全研究中心，以及EMC、德国电信、PayPal、甲骨文、IBM和洛克希德·马丁等公司的存在。它也是INCB（以色列国家网络局）的未来所在地；为网络安全公司提供特殊的所得税优惠，并且是军队情报部队迁驻的地点。

萨巴蒂安通过以下过程接管了网络世界：他们在学校中筛选可能的网络人才，并在本-古里安大学以及他们在以色列国防军服役期间（驻扎在贝尔谢巴综合体）对其进行培养。当这些网络人才正式退役时，他们会获得资金，利用自己开发或由国家提供的技术创办网络公司。其中大部分是通过世界各地计算机系统的后门窃取的，美国名列前茅。其他人被派往硅谷创办公司或加入大公司，因此我们有许多重要职位由表面上‘犹太’但实际上是萨巴蒂安的特工占据。谷歌、YouTube和脸书都由‘犹太’首席执行官管理，而推特几乎由极端锡安主义对冲基金大鳄保罗·辛格掌控。萨巴蒂安全球网络之网的中心是以色列军方的8200部队，该部队专门从事入侵其他国家的计算机系统、植入病毒、收集信息、引发故障，甚至远程控制它们。一份长长的参与9/11、硅谷和以色列网络安全公司的萨巴蒂安名单都是8200部队的特工。这不是关于以色列。这是关于邪教。以色列计划与中国一样成为智能电网枢纽，而在贝尔谢巴发生的事情并非为了犹太人民的利益，他们被控制该国的萨巴蒂安精英厌恶地对待。看一眼纽伦堡准则就会告诉你这一点。

这个故事远比‘Covid’大得多，尽管这对我们被带向何方很重要。不过，现在是时候真正系好安全带了。还有更多……远比这更多……

## 第十一章

### 谁控制着邪教？

> 醒来吧，起来，否则将永远堕落
> 约翰·弥尔顿，《失乐园》

迄今为止，我已经揭露了邪教阴谋的层级，它在可见世界运作，并在全球秘密社团和撒旦网络中运作，后者在阴影中运行，距离可见世界仅一步之遥。然而，这个故事远比那更深。

‘Covid’骗局是邪教议程的重要组成部分，但只是部分。要把握最大图景，我们必须将注意力扩展到人类视野之外，进入我们无法看见的无限可能性之中。最终，正是从这里，人类正被操控进入一种完全控制的状态，由那个支配邪教行动的力量所操控。我们能看见多少现实？答案是几乎什么也看不见。我们可能看起来在眼睛所勘察和观察的‘空间’中看到了所有能看见的东西，但事实远非如此。人类‘世界’仅仅是身体视觉和感知系统能够解码为‘世界’感知的一个微小频段。根据主流科学，电磁谱仅占宇宙中存在事物的0.005%（图10）。我见过的最大估计是0.5%，无论如何都微不足道。我说，当你将我们所见的现实与我们所不见的现实的总和进行比较时，它甚至远小于0.005%。如果你是初次接触此类信息，请明白这一点：可见光，即我们能看见的唯一频段，仅占0.005%的一小部分（图11，见下页）。再进一步，意识到我们的宇宙是无数宇宙之一，而宇宙只是整体现实——无限现实的一小部分。然后将其与可见光或人类视觉的几乎无限微小的频段进行比较。你会发现，人类几乎和彻底失明没有什么区别，只不过还没有完全失明。艺术家兼电影制作人塞尔吉奥·托雷克说道：

![](img/5498538abfbc161f2b27122e7d4df441_652_0.png)

图10：人类能感知的视觉现实频段如此之小，简直可笑。

![](img/5498538abfbc161f2b27122e7d4df441_652_1.png)

图11：我们能看见0.005%电磁谱的一小部分，但我们却自以为全都知道。没错，很合理。

请考虑一下：你能看见的电磁谱不到1%，能听见的声学谱也不到1%。你身体里90%的细胞携带自己的微生物DNA，并非‘你’。你身体里的原子有99.99999999999999999999%是空的，而且没有一个是你出生时就有的……人类有46条染色体，比土豆少两条。





彩虹的存在取决于你眼睛中的锥体细胞；对于没有锥体细胞的动物来说，彩虹并不存在。所以你不是只是看着彩虹，你是在创造它。这非常神奇，尤其是考虑到你看到的所有美丽颜色代表了电磁波谱中不到1%的部分。

突然间，人类的“世界”看起来是一个截然不同的地方。还要考虑到，与这个单一宇宙的投影尺寸相比，地球相当于一个针尖的十亿分之一。想象一下与无限现实相比的比例。想到基督教曾坚称地球和人类是万物的中心。如果我们要欣赏“人类”的本质以及我们如何被看不见的力量操纵，这种背景至关重要。对于人类的视觉现实来说，几乎一切都是看不见的，然而机构和大部分公众的普遍看法是，如果我们看不见、触摸不到、听不到、尝不到、闻不到，那么它就不存在。这种认知被邪教及其代理人灌输和鼓励，因为它将信徒隔离在严格有限的、五感的白痴领域中，在那里认知可以被防火墙隔离，信息可以被控制。大多数延续“这就是一切”疯狂的人自己也被灌输相信同样的妄想。虽然主要参与者和影响者知道官方现实是可笑的，但科学、学术和医学界的大多数人真的相信他们散布和教给后代的胡说八道。那些挑战正统的人被斥为疯子和怪人，以保护制造的幻象不被揭露。观察“新冠”骗局的动态，你会看到它采取了同样的形式。内圈的精神病患者知道这是一个巨大的骗局，但几乎所有强加其法西斯规则的人都相信“新冠”就是他们被告知的那样。

## 被盗的身份

问别人他们是谁，他们会告诉你自己的姓名、出生地、位置、工作、家庭背景和人生故事。然而，那并不是他们是谁——那是他们正在经历的事情。区别至关重要。真正的“我”，永恒的、无限的“我”，是意识，一种觉知的状态。忘记“形式”。那是短暂体验的载体。意识并非来自大脑，而是通过大脑，而且即使如此，也更多是象征性的而非字面意义的。我们是觉知，纯粹的觉知，这就是在我们所谓的“死亡”时从身体中撤离，以在无限的无限性或圣经中“在我父的家里有许多住处”的其他现实领域中继续我们永恒的存在、是性。人类生命的标签，男人、女人、跨性别者、黑人、白人、棕色人种、国籍、境况和收入都不是我们是谁。它们是我们——觉知——正在经历的，与我们称之为“人类”的一个频段短暂连接。标签不是自我；它们是，借用我一本书的标题来说，一个幻影自我。我不是1952年4月29日出生于英国莱斯特的大卫·艾克。我是正在经历那个体验的意识。邪教及其非人类主人试图通过“教育”、科学、医学、媒体和政府机构说服我们，我们正在经历的就是我们是谁。将认知锁在五感的困惑幻象中、没有扩展雷达，如此轻易地控制和引导认知。相比之下，试着用一个意识到其真实自我及其有意识地创造现实和体验的真正力量的人类来做同样的事。这怎么可能做到？我们每天每时每刻都在这样做。如果你把自己视为“无力影响生活和世界的小我”，那么你的生活体验就会反映这一点。你会把你自认为没有的力量交给各种形式的权威，权威会利用它来控制你的体验。这反过来似乎会证实你对“小我”的认知，形成一个自我实现的反馈循环。但“小我”真正的样子就是如此——一种认知。我们都是“大我”，无限的我，而邪教必须让我们忘记这一点，如果它的意志要得逞。因此，我们被操纵和施压，去自我认同于人类标签，而不是正在经历这些人类标签的意识/觉知。

身份政治的现象是邪教煽动的一种操纵技术，旨在将先前的标签细分为更小的标签。一所美国大学使用这串字母来描述学生身份：LGBTTQQFAGPBDSM，即女同性恋、男同性恋、双性恋、跨性别者、变性者、酷儿、质疑者、性流动者、无性别者、性别颠覆者、多角恋、束缚/纪律、支配/服从和施虐/受虐。我相信现在其他列表更长，因为人们感到需要用种族和性取向的细微差别来自我认同“我”。被邪教编程了几代的Wokers认为这是关于“包容性”，而实际上是邪教将他们锁在越来越小的幻影自我版本中，同时用防火墙将他们与真实自我——无限、永恒的“我”——的影响隔离开来。你可能会注意到，我的哲学主张我们都是同一个无限整体或合一中独特的注意力/觉知点，这是终极的非种族主义。合一的感觉本身就使得根据体型、肤色或性取向评判人们变得极其荒谬，并证实种族主义对现实毫无理解（包括反白人种族主义）。然而，尽管我对生命的看法如此，邪教代理人和沉睡的Wokers却将我贴上种族主义者的标签以诋毁我的信息，而他们自己却极其种族主义和性别歧视。他们看到的只有种族和性取向，并根据种族和性取向将人们评判为好或坏、恶魔或不可接触者。他们看到的只有幻影自我，并以幻影自我的术语来感知自己。他们是邪教议程的棋子和傀儡，旨在将注意力和自我认同集中在五感上，并让这些身份相互对抗，以实现分而治之。哥伦比亚大学引入了隔离毕业典礼，这是另一种社交距离的版本，旨在驱散人们，并教导他们不同种族和文化群体之间没有任何共同点。邪教最不想要的是团结。再次，这方面的推动者将是明知自己在做什么的邪教特工，但其余的人只是幻影自我盲人领着幻影自我盲人。我们确实有共同点——我们都是同一个意识，拥有不同的暂时体验。

## 什么是“人类”？

是的，什么是“人类”？那应该是我们本该是的，对吧？我是说“人类”？没错，但“人类”是体验，而不是“我”。归根结底，“人类”是信息的处理方式。如果我们要体验和与我们称之为“世界”的这个频段进行交互，就必须有一个在该频段内运作的载体。我们原始形式的意识无法做到这一点；它远远超出了人类领域的频率。我的意识或觉知无法敲击这些按键并拿起我面前的杯子，就像广播电台A无法与广播电台B交互，当它们在不同频率上时。人类身体是我们进行这种交互的手段。我长期以来将身体描述为一种生物计算机，它以一种方式处理信息，使意识能够体验这个现实。身体是以一种我们称之为人类的特定方式接收、传输和处理信息的载体。我们在清醒状态下只在视觉上感知五感的世界——那是身体视觉解码系统的极限。事实上，它甚至不像我们体验“视觉现实”那样是视觉的，我稍后会谈到这一点。我们是“人类”，因为身体将人类的信息来源处理成我们感知为人类的现实和行为系统。为什么大象像大象一样行动，而不是像人类或鸭子？大象的生物计算机是一个不同的信息场，并根据该程序处理信息，形成我们称之为大象的视觉和行为类型。同样的道理适用于我们现实中的一切。这些身体信息场通过生殖得以延续（就像复制一个软件程序）。邪教想要打破这个循环，并从技术上干预，将人类信息场转变为一种会改变我们称之为人类的东西的场。如果它能改变人类信息场，它就会改变该场处理信息的方式，并从“生理”和心理上改变人类。因此，信使（信息）RNA“疫苗”以及更多东西，通过食物、饮料、辐射、毒性和其他手段改变身体的信息——传递——结构，来针对人类遗传学。





我们所体验的现实与现实的真实面目截然不同，这就像人们在虚拟现实游戏中体验到的现实并非他们真正生活的现实一样。游戏只是一种解码后的信息源，看起来像是现实。我们的世界也是一种信息构造——一种模拟（稍后详述）。从基本形式来看，我们的现实是一个信息波场，其主题与Wi-Fi非常相似。五种感官将波场信息解码为电信号，并将其传递给大脑，大脑再将其解码为全息（虚假的“物理”）信息。大脑的不同部分专门解码不同的感官，信息被融合成一种看似存在于我们之外，但实际上存在于大脑和整体遗传结构中的现实（参见后页的图12）。DNA是信息的接收器-发射器，是这一解码过程以及身体与其他现实连接的重要组成部分。改变DNA，你就改变了我们解码和与现实连接的方式——参见“新冠疫苗”。想想计算机解码Wi-Fi。你有一个辐射场中编码的信息，计算机将该信息解码为屏幕上非常不同的形式。在屏幕上显现其信息之前，你无法看到Wi-Fi，而屏幕上的信息位于计算机内部，而非外部。我刚刚描述了我们如何解码“人类世界”。所有五种感官都将波形“Wi-Fi”场解码为电信号，大脑（计算机）在大脑内部而非外部构建现实——“你不仅仅是看着彩虹，你是在创造它”。声音是一个简单的例子。在大脑解码之前，我们听不到声音。波形声波被听觉感官接收，并以电信号形式传递给大脑，以解码为我们听到的声音。我们听到的一切都在大脑内部，就像我们看到、感受、闻到和尝到的一切一样。言语和语言是由我们的声带产生的波形场，经过这一过程，直到被大脑解码为我们听到的单词。不同的语言是由声带产生的不同频率场或声波。已故英国哲学家艾伦·瓦茨说：

![](img/5498538abfbc161f2b27122e7d4df441_658_0.png)

图12：大脑接收来自五种感官的信息，并基于此构建我们所感知的现实。

> [没有大脑] 世界将缺乏光、热、重量、固性、运动、空间、时间或任何其他可想象的特征。所有这些现象都是振动与特定神经元排列之间的相互作用或交易。

这正是它们的样子，科学家罗伯特·兰扎在其著作《生物中心论》中描述了我们如何将电磁波和能量解码为视觉和“物理”体验。他以火焰发射光子、电磁能为例，每个光子都在电和磁上脉动：

……这些……不可见的电磁波撞击人类视网膜，如果（且仅当）这些波从波峰到波峰的长度恰好在400到700纳米之间，那么它们的能量就正好合适，能够向视网膜中的800万个锥形细胞传递刺激。

每个细胞依次向邻近神经元发送电脉冲，信号沿着这条线路传递，速度为每小时250英里，直到到达大脑后部枕叶……在那里，来自传入刺激的神经元级联复杂网络放电，我们主观地将这种体验感知为一种发生在我们被条件反射称为“外部世界”的地方的黄色亮度。

## 你听到的是你所解码的内容

如果一棵树倒下或一栋建筑物倒塌，除非有人在那里将由扰动产生的能量波解码为我们称之为声音的东西，否则它们不会发出噪音。倒下的树会发出噪音吗？只有当你听到它——解码它时才会。我们现实中的一切都是在一个名为The Field的总体“Wi-Fi”场内运行的频率信息场。在The Field中，由倒下的树或建筑物的场产生振动扰动。这些扰动波正是我们解码为其倒下声音的东西。如果没有人这样做，那么两者都不会发出任何噪音。现实由观察者——解码者——创造，观察者的感知影响解码过程。因此，不同的人——不同的感知——会以不同的方式感知同一现实或情况。一个人可能将其视为噩梦，而另一个人则会将其视为机会。关于邪教为何如此专注于控制人类感知的问题，现在不言自明。所有被体验的现实都是解码的行为，我们在计算机屏幕上解码Wi-Fi之前，都不会体验Wi-Fi。互联网视频的视觉和声音被编码在我们周围的Wi-Fi中，但在计算机解码该信息之前，我们看不到或听不到它。味觉、嗅觉和触觉都是大脑的现象，是同一过程的结果。除了在大脑中，我们什么也尝不出来、闻不到、感觉不到，并且存在旨在阻断不适部位到大脑信号的止痛技术，因为如果大脑不解码该信号，我们就感觉不到疼痛。疼痛在大脑中，由于它们之间的反馈回路，它只是看起来出现在撞击点。在来自视觉感官的电信息在大脑后部的一个区域被解码之前，我们什么也看不不到。如果该区域受损，即使我们的眼睛完全正常，也可能失明。那么，为什么我们损伤一只眼睛就会失明呢？我们损坏了波形视觉信息与大脑视觉解码区域之间的信息处理。如果信息以大脑可以解码的形式到达大脑，那么我们就无法看到它所代表的视觉现实。不仅如此，大脑只解码其接收到的信息的一小部分，其余部分被潜意识吸收。此解释来自科学杂志《Wonderpedia》：

> 每秒钟，1100万种感觉在这些[大脑]通道中噼里啪啦地传递……大脑面对着令人震惊的图像、声音和气味阵列，它严格地过滤这些信息，直到只剩下大约40个可管理的列表。因此，每秒40种感觉构成了我们所感知的现实。

“世界”并非人们被告知要相信的样子，邪教的内圈知道这一点。

## 虚假的“物理”现实

我们只能看到宇宙中0.005%的一点点，而宇宙只是无限现实中浩瀚宇宙阵列——“宅邸”——中的一个。即便如此，大脑也只从我们每秒接收到的潜在1100万个信息中解码40个信息（“感觉”）。这立即让你想到两点：坚信我们如此僵化地知道某事以至于无需再知，这纯粹是令人惊叹的愚蠢；以及这些过程可能被恶意势力操纵以控制人口现实的潜力。我可以肯定地说，毫无疑问的是，当你能感知到无限现实中几乎无法描述的微小部分时，总有更多东西需要了解，如同潮汐般涌来。古希腊哲学家苏格拉底说得太对了：智慧在于知道我们知之甚少。当你想到我们正在体验一个坚固的物理世界，而这个世界既不是物理的也不是坚固的，以及一个分离的世界，而实际上一切都是相连的时候，这有多么显然正确。受邪教控制的“科学”否定所谓的“超自然”以及所有与之相关的现象，而“超”自然是完全正常的，并解释了那些让科学思想家困惑的所谓“伟大谜团”。这样做是有原因的。就主流而言，“科学头脑”是一种物质头脑，一种被囚禁在“看见它、触摸它、听见它、闻到它、尝到它”中的五感头脑。无法以这种方式解释的现象和事件会让“科学头脑”感到困惑，而规则是，如果它们



无法解释某事为何发生，那么按定义它就不可能发生。我不同意。心灵感应是思想波穿过“场”（再想想波动干扰）传递，由能够与该波长（信息）建立连接的人来解码。例如：你可以在任何距离接收到朋友的思想波，至少会让你想起对方。几分钟后朋友给你打电话。你会说：“天哪，太不可思议了——我刚才还在想你。”啊，但他们在打电话前就在想你，而你解码的就是这个。未被五感现实所束缚的原住民做得非常好，因此被称为“丛林电报”。那些被称为灵媒和通灵者（真正的）的人也在做同样的事，只是跨越了现实的维度。“意念胜过物质”源于物质和意识是同一回事这一事实。一方的状态影响另一方的状态。事实上，二者都是幻觉。它们是同一场域的不同方面。超自然现象都可以解释，那么为什么它们仍被视为“谜团”或根本不存在？一旦你踏上这条理解之路，你就会开始扩展超越五感的意识，而这对“教团”来说是一场噩梦。

![](img/5498538abfbc161f2b27122e7d4df441_661_0.png)

图 13：全息图并非固体，但最好的全息图看起来像固体。

![](img/5498538abfbc161f2b27122e7d4df441_662_0.png)

图 14：通过捕获主体图像的波形版本来创建全息图。

## 全息“固体”

我们的现实并非固体，而是全息的。我们现在对全息图非常了解，全息图当今被广泛使用。二维信息被解码成三维现实，它并非固体，但看起来非常像固体（图 13）。全息图是用分成两部分的激光创建的。一部分直接照射到全息照相底片上（“参考光束”），另一部分拍摄主体的波形图像（“工作光束”），然后被导向底片，在那里它与激光的另一半“碰撞”（图 14）。这会产生一个波形干涉图案，其中包含被拍摄对象的波场信息（图 15，见下页）。这个过程可以比作在池塘里扔鹅卵石。每个鹅卵石产生的波浪在水面上扩散，彼此碰撞，形成石头落下的位置以及速度、重量和距离的波形表现。全息图的波形干涉图案类似于“场”中的波形信息，五感将其解码为电信号，再由大脑解码为全息幻象的“物理”现实。同样，当激光（想想人类注意力）被导向波形干涉图案时，主体的三维版本会被投射到看似“固体”的现实中（图 16）。全息图的一个惊人特性揭示了更多“超自然之谜”。全息图的整体信息以波形编码在干涉图案的每一部分，这是由其创建方式决定的。这意味着全息图的每个*部分*都是整体的缩小版。将干涉波形图案切成四份，你不会得到图像的四个部分。你会得到整个图像的四分之一尺寸版本。*整体*图像。身体是一个全息图，同样的原理也适用。这里就是针灸、反射疗法和其他治疗形式的基础，它们在身体的所有部分——手、脚、耳朵、到处——都能识别出整个身体的表象。熟练的手相读取者之所以能做他们所做的事，是因为整个身体的信息都编码在手中。“如上所是，如下所是”的概念源于此。

![](img/5498538abfbc161f2b27122e7d4df441_663_0.png)

图 15：一个包含转化为全息图信息的波形干涉图案。

![](img/5498538abfbc161f2b27122e7d4df441_663_1.png)

图 16：全息人像，包括全息插入的“猫王”以与席琳·狄翁合唱。

如果固体性是幻觉，为什么我们不能直接穿过墙壁和彼此，这个问题会被提出。阻力不是固体对抗固体，而是电磁场对抗电磁场，我们将其解码为固体对抗固体的体验。我们也不应低估信念对现实的塑造力量。你认为不可能的事情就会成为不可能。你的信念影响你的解码过程，它们不会解码你认为不可能的事情。我们相信什么就感知什么，我们感知什么就体验什么。“做不到”和“不可能”就像计算机系统中的防火墙，不会在屏幕上显示防火墙屏蔽的内容。这对于理解人类体验是如何被劫持的至关重要。我在《The Answer，Everything You Need To Know But Have Never Been Told》及其他书籍中解释了一长串“谜团”和“超自然”现象，一旦你意识到现实是什么以及它是如何运作的，这些现象就并不神秘，也完全正常。“鬼魂”可以被看到穿过“固体”墙壁，因为墙壁并非固体，而鬼魂是一个非肉体实体，其运作频率与墙壁截然不同，就像两个电台共享同一空间却互不干扰。我亲眼见过鬼魂这样做。人与物体之间的分离也是一种幻觉。万物都通过“场”相连，就像所有海洋生物通过海洋相连一样。只是在我们视觉现实的范围内，我们只“看到”全息信息，而看不到连接万物的信息场，全息世界正是从这个信息场中显现出来的。如果你只能看到全息“物体”而看不到连接它们的场，它们在你看来就会彼此不相连，就像我们看到电脑却看不到 Wi-Fi 一样。

## **你所不知道的可能会伤害你**

好吧，我们回到人类社会的那“两个世界”以及“教团”及其全球互联的秘密社团和撒旦团体网络，它们通过政府、企业、媒体、宗教等进行操纵。两者之间的根本区别在于知识。其意图一直是让人类对其完全奴役计划一无所知，而这种计划建立在对现实的关键无知之上——我们是谁，我们在哪里，以及我们如何与之互动。“人类”应该是我们扩展的永恒意识与五感身体体验之间的互动。我们本应在五感方面*身处*这个世界，但在与我们更高意识和视角的关系上不*属于*这个世界。在这种状态下，我们在超越五感的意识的大图景更广泛背景中，体验五感的小图景。换句话说，五感看到的是点，而扩展意识将它们连接成图像和模式，为看似随机和不相连的事物提供背景。没有扩展意识的背景，五感只看到分离和随机性，看似毫无意义。“教团”及其其他维度的控制者试图在频率领域进行干预，五感现实本应在那里与扩展现实连接，并使两者保持分离（关于这一点将在最后一章详述）。当这种情况发生时，五感的心理和情绪过程不再受扩展意识或真正的“我”的影响，而是由身体解码系统的孤立感知驱动。他们身处世界*并*属于世界。这就是人类的困境，也是为什么拥有无限意识潜力的人类如此容易被操纵，并堕入如此极端的愚蠢。

一旦“教团”将五感心智与扩展意识隔离，它就可以通过控制心智在成长期“教育”系统和整个生命周期的媒体感知轰炸与审查中接收到的信息，来用感知和信念对心智进行编程。通过限制和歪曲信息，同时审查和诋毁那些能让人们获得自由的信息，来限制知识，从而限制感知和可能性的感觉。正如我另一本书的标题所说……*真相将使你自由*。出于这个原因，“教团”最不希望流传的是关于任何事情的真相——尤其是永恒的“我”的现实——这就是为什么它拼命控制信息。“教团”知道信息会变成感知



这成为行为，集体地，成为人类社会。受邪教控制和资助的主流“科学”否认永恒的“我”的存在，并试图驳斥和抹黑所有相反的证据。受邪教控制的主流宗教有一个“上帝”的版本，这只不过是一种控制和独裁的体系，它利用来世的诅咒威胁，通过恐惧和内疚来控制当下的感知和行为。两者都不是真的，而邪教想要压制的正是这个“两者都不是”。这个“两者都不是”就是：一切都是一种表达，一种注意力点，存在于一种无限的意识状态之中，这就是“上帝”一词的真正含义。

对“肉体”和五感的感知执着，意味着“上帝”被拟人化为一个留着胡子、坐在云端的家伙，或者一个暴怒的恶霸，如果我们做“他”想要的事，他就爱我们，如果不做，就将我们定罪下地狱。这些不过是“精神”层面的童话，用来通过对这个“上帝”的恐惧来控制和支配事件和行为，而奇怪的是，在宗教圈子里，“敬畏上帝”竟然成为一种被期望的状态。我建议，恐惧任何事物都不应被鼓励和庆祝，而应被删除。你可以看到，当邪教及其宗教决定“上帝”想要什么、“上帝”要求什么（邪教要求）每个人都要做什么时，“敬畏上帝”对它们为何如此有益。正如伟大的美国喜剧演员比尔·希克斯讽刺一个基督教狂热者所说：“我想上帝本想说的是。”我们所接触的这种无限意识（“上帝”）有多少，取决于我们选择扩展我们的感知、自我认同和可能性感知的程度。自我认同的规模反映在我们能够连接并受其影响的意识规模中——我们拥有多少认知和洞察，而不是被编程的感知。当你相信你只是小小的我，邮差彼得，或者市场部的玛丽，除此之外别无他物时，你就无法将你的意识扩展到无限的可能性之中。我将在结尾章节中处理这个问题，因为这对于我们如何扭转当前事件至关重要。

## 邪教从何而来

当我在20世纪90年代初意识到全球事件背后有一个邪教网络时，我提出了一个显而易见的问题：它是什么时候开始的？我将其追溯到古罗马和埃及，再到美索不达米亚的巴比伦和苏美尔，即我们现在称之为伊拉克的“两河之地”。这两条河是底格里斯河和幼发拉底河，这个地区对邪教具有巨大的历史和其他重要性，距离仅550英里之遥的以色列之地也是如此。整个地区还有更多具有深层神秘意义的事情在发生。这不仅仅关乎“石油战争”。美索不达米亚的无价文物在2003年美国和英国入侵伊拉克后被盗窃或摧毁，入侵是由“小布什”和托尼·布莱尔（他们的邪教主子）关于不存在的“大规模杀伤性武器”的谎言所证明的。美索不达米亚是苏美尔（约公元前5400年至公元前1750年）和巴比伦（约公元前2350年至公元前539年）的所在地。萨巴特人在现代可能在邪教中变得极具影响力，但他们是一个追溯到历史迷雾中的网络的一部分。历史学家称苏美尔为“文明摇篮”。我不同意。我说，它是我们所谓的人类文明在灾难性事件（部分象征为“大洪水”）摧毁了此前存在的世界之后的重启。我自20世纪90年代初以来在书中详细描述的这些惊人的动荡，出现在世界各地古代文化的记述和传说中，并得到地质和生物证据的支持。在伊拉克发现的关于苏美尔时期的石板说，这些灾难是由非人类的“神”造成的，他们称之为安努纳奇。这些被描述为外星人来访，安努纳奇提供的知识据说是世界上最古老的书写系统之一以及在天文学、数学和建筑方面远超其时代的发展的源头。我在 The Biggest Secret 和 Children of the Matrix 中详细介绍了这个主题，同样的基本“安努纳奇”故事可以在南非的祖鲁人的记述中找到，已故的伟大祖鲁高级萨满克雷多·穆特瓦告诉我，苏美尔的安努纳奇被祖鲁人称为基塔乌里或“蛇之子”。请观看我与克雷多关于这个主题的六小时视频访谈，标题为 The Reptilian Agenda，录制于1999年他当时在约翰内斯堡附近的家中，你可以在 Ickonic 媒体平台上观看。

邪教起源于苏美尔、巴比伦和埃及（以及其他地方），并建立了罗马帝国，随后随着罗马人扩展到北欧，从那里，许多帝国以邪教控制的社会形式在全世界野蛮地被强加。大规模死亡和毁灭是他们的名片。邪教在欧洲建立了其行动中心，欧洲帝国是邪教帝国，这使其能够扩展为一种全球力量。西班牙和葡萄牙殖民者前往中美洲和南美洲，而英国和法国则瞄准北美。非洲被英国、法国、比利时、荷兰、葡萄牙、西班牙、意大利和德国殖民。有些像英国和法国这样的国家进入了中东。大英帝国远远是最大的，原因很简单。到那时，英国已成为邪教的总部，并从那里扩展形成了加拿大、美国、澳大利亚和新西兰。大英帝国的版图之广，日不落。伦敦与罗马和梵蒂冈一起，仍然是邪教的全球中心，尽管以色列和中国也出现了其他中心。‘病毒’据称来自中国，而意大利被选为吓唬西方民众顺从‘新冠’法西斯主义的手段，这并非巧合。以色列在‘新冠’法西斯主义和大规模‘疫苗接种’方面领先世界，这也并非巧合。

你可能会认为我在这里会提到美国，但虽然它一直是强加邪教意志的重要手段，它却不如表面上看起来那么重要，并且目前正处于将其所剩无几的权力删除的过程中。欧洲的邪教大多为美国装填子弹，让其开枪。美国从一开始就通过英国和欧洲的邪教行动受到欧洲的控制。美国革命是一种幻觉，让人看起来美国在自我治理，而非常不同的势力正以邪教家族（如通过洛克菲勒和其他下属的罗斯柴尔德家族）的形式操纵着一切。洛克菲勒家族与比尔·盖茨关系极为密切，并建立了手术和药物“医学”以及世界卫生组织。他们通过洛克菲勒基金会在疫苗的开发和流通中发挥着重要作用，比尔·盖茨说他的基金会就是以此为基础。当洛克菲勒和盖茨在同一团队时，这怎么可能不是这样呢？邪教对人类社会的渗透远远追溯到我们所谓的历史，并且一直在不断扩张和集中权力，目标是建立一个全球结构来支配一切。看看‘新冠’骗局如何使其取得了巨大的飞跃。

## 非人维度

我研究并观察了邪教特工在几个世纪甚至几千年来的来来去去，他们出生，在秘密社团和撒旦网络中工作以推动议程，然后死去，由他人取代。显然，必须有一种协调力量贯穿整个时期，而那些在有生之年看不到最终目标的特工则来来去去，在数千年中推进计划。我开始寻找这种协调力量，得到了我生命中非同寻常的同步性的通常支持，自1990年以来，这几乎是每天的经历。我在宗教文本和古代文化中看到了共同主题，关于一种非人类力量从隐秘中操纵人类社会。基督教称这种力量为撒旦、魔鬼和恶魔；伊斯兰教称其为精灵或 Djinn；祖鲁人有他们的基塔乌里（在非洲不同地区拼写不同）；而公元400年左右及之前的埃及诺斯替教徒将这种现象称为“阿肯特”，这是一个希腊语中意为“统治者”的词。中美洲文化称其为“掠食者”等其他名称，同样的主题无处不在。我将使用“阿肯特”作为它们的统称。当你看到它们的本质和行为是如何被描述时，所有这些不同的来源显然都在谈论同一种力量。诺斯替教徒用“光明之火”来描述阿肯特，而伊斯兰教将精灵与“无烟之火”联系起来。有些人提到偶尔能看到的有形存在，但最常见的共同主题是，它们从……运作



对人类视觉过程而言，这意味着几乎所有存在都属于未见领域。我曾断定，这确实是人类控制的基础，而邪教正代表这股隐藏力量在人类频段内运作——直到我接触到诺斯替派的著作，它们以最非凡的方式支持了我的结论。

1945年，在埃及卢克索以北约75-80英里、尼罗河畔纳格哈马迪镇附近，发现了一个密封的陶罐。罐内是约1600年前诺斯替派人士留下的手稿和文本宝库。其中包括13本皮革装订的纸莎草书抄本（手稿）以及50多篇用科普特语写成的文本，估计被隐藏在罐中始于公元400年，尽管信息源远比这更早。诺斯替派曾管理亚历山大图书馆（或称皇家图书馆），这是收藏详述先进知识及人类历史叙述的古代文本的绝妙宝库。该图书馆在漫长时期内分阶段被拆毁和摧毁，最终一击由邪教建立的罗马教会在公元415年左右发出。如前所述，罗马教会就是迁址的巴比伦教会。诺斯替派并非一个种族。他们是一种感知现实的方式。每当他们立足并传播信息时，罗马教会的恐怖分子就会将其列为毁灭目标。这在亚历山大图书馆身上发生过，也发生在诺斯替派卡特派身上——他们在1244年法国南蒙特塞居城堡围攻中，经历长期压迫后被那些精神病患者活活烧死。教会一直对诺斯替派信息感到恐惧，因为这类信息摧毁了官方基督教叙事，尽管如果你以另一种方式阅读，圣经中有许多内容支持诺斯替派观点。对于任何研究后来被称为纳格哈马迪图书馆文本的人来说，显而易见的是，大量基督教和圣经信仰起源于可追溯至苏美尔的诺斯替派源头。诺斯替派主题被扭曲，以操纵圣经信徒所感知的现实。圣经文本几个世纪以来公开存在，因此可能被篡改，而在纳格哈马迪发现的诺斯替派文件则被封存并保持原样1600年。你看到的就是他们写下的内容。

## 使用你的普奈玛，而非你的努斯

诺斯替主义和“诺斯替派”源自‘gnosis’，意为知识，或者更确切地说是秘密知识，即灵性觉知——关于现实和生命本身的知识。当邪教的罗马教会如此拼命地要摧毁诺斯替派时，就可以理解其原因了：他们传播的知识，正是邪教最不希望民众知道的东西。1600年后，同样的邪教正在为同一原因努力破坏并沉默我。知识与无知之间的动态是恒定的。‘时间’似乎在流逝，但本质主题始终如一。我们被告知要‘使用你的努斯’，这是一个诺斯替派词汇，指头脑/大脑/智力。然而，他们说，灵性觉醒或‘救赎’只能通过将意识扩展到他们所谓的努斯之外，进入普奈玛或无限自我来获得。显然，当我阅读这些文本时，其中与我自1990年以来所言的相似之处让我着迷。有一个贯穿人类历史的普遍真理，既然如此，为什么我们相隔16个世纪还在说同一种语言呢？当你摆脱五感的感知程序，探索扩展的意识领域时，你将连接到相同的信息，无论在人为制造的时间线中被感知的‘时代’是什么，这个时间线只是单一且狭窄的操纵频段。人类使用‘智能’技术或在洞穴中敲击石头，只是一个似乎在人类频段内运作的时间线。扩展的意识及其所持有的知识一直都在那里，无论时代是石器时代还是计算机时代。我们只有通过向其频率敞开自己才能获取那种知识，而五感牢房正是为了阻止我们这样做而设计的。盖茨、福奇、惠蒂、瓦兰斯、扎克伯格、布林、佩奇、沃伊西基、贝索斯以及所有‘新冠’骗局背后的其他人，显然还要等很久，他们的频段范围才能建立这种连接，因为正如我们将看到的，敞开的心灵至关重要。知识不是通过扩展意识直接获取，而是由邪教的秘密社团网络交给邪教操作人员，这些知识在数千年里在公众视野之外传递。扩展的意识领域是伟大艺术家、作曲家和作家寻找灵感的地方，也是真理等待任何足够开放以与之连接之人的地方。我们需要快速前往那里。

## 阿肯劫持

纳格哈马迪文本的五分之一描述了阿肯的存在及其操纵，由一位他们称为‘亚尔达巴奥特’或‘造物主’的‘首席阿肯’领导，这正是基督教的‘魔鬼’、‘撒旦’、‘路西法’及其恶魔。在圣经象征中，阿肯是‘堕落者’，也被称为堕落天使，根据犹太教、基督教和伊斯兰教的亚伯拉罕诸教，这些天使被逐出天堂。这些天使被认为不断诱惑人类‘犯罪’ ongoing，你将在本书余下部分看到这种象征有多么准确。‘原罪’主题与‘堕落’有关，当时亚当和夏娃被‘蛇所诱惑’，从与上帝的纯真和‘顺从’（连接）状态堕落到不顺从（断开连接）状态。据说堕落将罪恶带入世界，并腐蚀了包括人性在内的一切。亚尔达巴奥特，‘主阿肯’，被诺斯替派描述为‘伪造之灵’、‘盲者’、‘盲神’和‘愚者’。亚尔达巴奥特在塔木德著作中的犹太名字是Samael，翻译为‘上帝之毒’或‘上帝之盲’。你看到了相似之处。在伊斯兰信仰中，亚尔达巴奥特是穆斯林精灵恶魔，称为Shaytan——Shaytan就是撒旦，因为相同的主题遍布世界各地的每一种宗教和文化。旧约中的‘主上帝’就是诺斯替手稿中的‘主阿肯’，这就是他如此嗜血的混蛋的原因。基督徒称撒旦为‘恶魔之王’，而诺斯替派称亚尔达巴奥特为‘阿肯之王’。两者都被称为‘欺骗者’。我们肯定在谈论同一个‘家伙’，这些使用不同名称、情节和象征的共同主题讲述了一个关于人类困境的共同故事。

在纳格哈马迪文件中，阿肯被称为心灵寄生虫、颠倒者、守卫、守门人、拘禁者、审判者、无情者和欺骗者。仅‘新冠’骗局就是所有这些事物的一个明显例子。圣经中的‘上帝’在旧约和新约中如此不同，是因为它们描述的并非同一现象。旧约中那个报复心强、愤怒、充满仇恨的‘上帝’，即Yahweh，就是亚尔达巴奥特，在邪教主导的流行文化中被描绘为‘黑暗领主’、‘时间之主’、Lord (Darth) Vader和Dormammu，即漫威电影《奇异博士》中试图接管‘地球维度’的‘黑暗维度’邪恶统治者。亚尔达巴奥特既是旧约的‘神’，也是圣经中的‘撒旦’。诺斯替派将亚尔达巴奥特称为‘宇宙伟大建筑师’，而邪教控制的共济会网络称他们的神为‘宇宙伟大建筑师’（也称为至尊建筑师）。‘伟大建筑师’亚尔达巴奥特被邪教象征为美国国玺和美元钞票上金字塔顶端的全视之眼。Archon一词编码在arch-itect中，正如它在arch-angels和arch-bishops中一样。所有宗教都有关于善的力量与恶的力量在某种精神战争中的主题，这有其原因——该主题是真实的。邪教及其非人类主人对此流传相当满意。他们将自己呈现为与邪恶作战的善的力量，而实际上他们是恶的力量（缺乏爱）。邪教运作方式的整个基础就是颠倒。他们将自己宣传为善的力量，任何为和平、爱、公平、真理和正义挑战他们的人都会被谴责为撒旦式的恶的力量。这在历史上一直是游戏计划，无论是罗马教会对异教徒的宗教裁判所，还是当今的‘阴谋论者’和‘反疫苗者’。无论时间线时代如何，技巧都是一样的。

**亚尔达巴奥特令人作呕（属实）**





亚尔达鲍奥和执政者据说曾反抗上帝，亚尔达鲍奥自称是上帝——即万有。旧约中的“上帝”（亚尔达鲍奥）要求人们这样敬拜他：“我是耶和华，除我以外再没有别的神；除了我再没有神”（以赛亚书 45:5）。我在其他书中引述过一位人士，他自称是已故的法国木桐-罗斯柴尔德酒庄男爵菲利普·德·罗斯柴尔德的私生子，该男爵于 1988 年去世，此人向我讲述了罗斯柴尔家族“背离上帝”的事。他说自己被命名为菲利普·尤金·德·罗斯柴尔德，多年前他化另一姓生活时，我们曾长期通信。他称自己是通过“隐秘乱伦”受孕的，（在邪教内部）这种行为“正常且值得钦佩”。“菲利普”向我讲述了他参加富人和名人撒旦仪式的经历，他点出了这些人的名字，你可以在我的其他书中看到他们以及邪教撒旦主义的更广泛背景，起始于《最大的秘密》。邪教仪式是与执政者“神祇”的互动。“菲利普”将菲利普·德·罗斯柴尔德男爵描述为“撒旦教大师和仇恨上帝者”，并在描述萨巴特罗斯柴尔家族时使用了与亚尔达鲍奥/撒旦/路西法/魔鬼相关的同一术语“背离上帝”。“我在家族背离上帝中扮演了关键角色，”他说。那个角色是以典型的萨巴特风格渗透基督教会，但他最终逃脱了心智牢笼，过上了另一种生活。邪教一直在针对宗教，计划让对执政者的崇拜成为全球单一世界宗教。撒旦主义渗透到现代“文化”中，尤其是在年轻人中间，通过音乐视频、舞台表演和其他方式，这一切都是这个计划的一部分。

纳格·哈马迪文献将亚尔达鲍奥和执政者的原始形态描述为能量——意识——并说，如果它们选择，可以采取形态，就像意识以人类形式显现一样。亚尔达鲍奥被称为“无形”，代表一种深度颠倒、扭曲和混乱的意识状态，它寻求附着于人类并将人类转变为自身的相似体，以试图同化。要实现这一点，它必须操纵人类进入与其自身相匹配的低频精神和情绪状态。执政者当然可以出现在人类形态中，这就是精神病性人格的起源。诺斯替教徒称为亚尔达鲍奥的能量扭曲就是精神病。当精神病执政者采取人类形态时，那个人将是精神病患者，作为亚尔达鲍奥意识的表达。邪教精神病患者就是人类形态中的执政者。原理与 2009 年电影《阿凡达》中所描绘的相同：美国军队前往半人马座星系中一颗名为潘多拉的虚构类地卫星，通过藏身于看起来像纳美人的身体中，渗透蓝皮肤人类（即纳美人）的社会。伪装成人类的执政者拥有一种特殊的混合信息场，部分人类，部分执政者（古代的“半神”），其处理信息的方式会表现出与其精神病邪恶、缺乏同理心和同情心相匹配的行为，并阻止它们受到完全人类信息场所能表达的同理心、同情心和爱的影响。邪教血线通婚，无论是王室还是黑衣人，都出于这个原因，因此你们看到他们对乱伦的痴迷。与完全人类通婚会稀释执政者能量场，而这个能量场保证了其在人类领域代表中的精神病。

诺斯替文献说，执政者采取的主要非人类形态是蛇形（几十年来我称之为“爬行类人”，招致被执政者程式化的人无尽嘲笑）以及诺斯替教徒描述为“灰色皮肤、暗淡无神眼睛的未出生婴儿或胎儿”的形态。这是对 UFO 民间传说中外星“灰人”的绝佳表现，大量人声称见过并被它们绑架——其中包括祖鲁萨满克雷多·穆特瓦。我同意那些相信今天以及几千年前发生外星或星际访问的人。难怪凭借其先进的知识和技术能力，它们因表现出的技术和其他“奇迹”而被视为神灵并受到崇拜。想象一下，有人带着智能手机和电脑来到一个与现代世界隔绝的文化中。他们会被视为能够行“奇迹”的“神”。然而，叛逆心智想要知道一切的源头，而不仅仅是源头以人类或非人类形式显现的方式。就像叛逆心智寻找“新冠病毒”的原始来源材料，以查看所声称的是否属实一样。有形执政者的原始源头是意识——即诺斯替教徒所知的名为亚尔达鲍奥的扭曲意识状态。

## “背离上帝”是能量断连

我接下来要去的地方，将使关于“撒旦”、“路西法”和“神祇”的宗教文本和古老传说变得非常有意义。诺斯替教徒的描述与我多年来研究的主题完美契合，即它们描述一种寻求强加于人类意识的意识扭曲。我在之前的书中将无限意识的核心称为“在自身意识中的无限意识”。我的意思是，一种知道自己就是一切意识并觉察一切意识的觉知层次。由此而来的是爱在真正意义上的频率与平衡，这在一个层面上就是爱——所有力量融合为一个整体，称为合一与疯狂。我们越脱离许多人称为“上帝”的这种爱之状态，合一的组成部分就开始解体，并表现为一部分而非整体。它们被个体化为理智、心智、自私、仇恨、嫉妒、对他人权力的渴望等等。在更大的计划中这不是问题，因为“上帝”，即万有，可以通过其自身的不同表达（包括人类）来体验所有这些可能性。我们作为整体的表达所体验到的，万有都体验到。我们是万有在体验自身。当我们从合一状态中退却时，我们就与其影响力断连，事情可能变得非常不愉快和非常愚蠢。执政者意识处于这一极端。它已如此脱离合一的影响力，以至于成为统一与爱的颠倒，一切的颠倒，生命本身的颠倒。邪恶恰如其分地是 live 倒过来拼写。执政者意识痴迷于死亡，即生命的颠倒，因此其在撒旦主义中的表现也痴迷于死亡。它们在仪式中使用颠倒符号，例如颠倒的五芒星和十字架。作为执政者意识化身的萨巴特人颠倒犹太教以及他们渗透的每一种其他宗教和文化。他们寻求分裂和混乱，并害怕统一与和谐，就像吸血鬼害怕大蒜一样害怕爱。结果，邪教，即化身的执政者，行事如此邪恶、精神病和缺乏同理心与同情心，因为它们与爱的源头断连。比尔·盖茨和其余的执政者精神病患者如何能对人类社会在“新冠”时代所做的事（涉及所有死亡、痛苦和破坏）对他人影响毫无情感后果？现在你知道了。为什么扎克伯格、布林、佩奇、沃伊西基及其公司冷酷地审查警告“疫苗”危险的信息，而成千上万的人正在死亡并出现严重、有时会改变人生的反应？现在你知道了。为什么谭德塞、福奇、惠蒂、瓦兰斯及其全球同类一直在使用他们知道是欺诈性的病例和死亡数据，来为封锁以及由此带来的所有死亡和毁灭性生活辩护？现在你知道了。为什么克里斯蒂安·德罗斯特制作并推广一种他知道无法检测传染病的“检测”方案，从而导致全球人类灾难？现在你知道了。执政者心智根本不在乎（图 17）。我个人认为，盖茨和主要邪教内部人士是执政者希望人类成为的一种 AI 赛博格。





![](img/5498538abfbc161f2b27122e7d4df441_678_0.png)

图 17：艺术家尼尔·海格对“新冠”层级的演绎。

## 人类电池

然而，这种颠倒状态确实会带来后果。与万物之源的断联程度意味着你远离了那个能量滋养与创造力的源泉。这意味着你必须寻找自己的能量供应，而它——就是我们。当《黑客帝国》第一部电影中的墨菲斯角色举起一块电池时，他说出了一个深刻的真理：“黑客帝国是一个计算机生成的梦境世界，旨在让我们受控，以将人类变成其中之一。”这一说法在各方面都是正确的。我们确实生活在一个技术生成的虚拟现实模拟中（稍后详述），并且我们被操纵成了万物意识的能量来源。2001年迪士尼-皮克斯动画片《怪兽电力公司》象征了这种动态：怪兽世界中的怪兽没有能量来源，他们会进入人类世界，吓唬床上的孩子，捕捉孩子的尖叫、恐惧（低频率振动），并将那股能量带回为怪兽世界供电。你可能记得的主角是一只巨大的单眼，而邪教全视之眼的象征意义显而易见。每一个思想和情绪都会作为独特于该思想和情绪的频率广播出去。爱与喜悦、同情与怜悯的感觉是高频、快速的频率，而恐惧、抑郁、焦虑、痛苦和仇恨则是低频、缓慢、密集的频率。你认为万物意识能与哪种频率连接并吸收？在如此低频且密集的状态下，它无法与爱与喜悦的能量连接。万物只能以与其自身频率相兼容的能量为食，它们及其邪教代理人想要删除人类世界中的爱与喜悦，并通过低频的人类精神和情绪状态操纵低频振动的传播。我们是他们的能量来源。战争对万物来说是能量盛宴——世界大战更是如此——想想由像盖茨这样的化身万物策划的“新冠”骗局对人类造成的后果，产生了多少低频的精神和情绪能量。

向“神灵”献祭人类的古老做法，如今仍由邪教秘密延续，其原理相同。“神灵”是万物意识的不同形式，而祭品被诱导进入极度恐惧的状态，以产生万物频率能够吸收的能量。在仪式中，化身万物者饮用血液，其中含有他们渴望的肾上腺素——当人们被吓到时，肾上腺素会涌入血液。古今大多数祭品都是儿童，“向神灵献祭年轻处女”这一主题只是对儿童的代称。他们拥有一种特殊的青春期前能量，这是万物所渴望的，而年轻人总体的能量是他们的目标。加州教育部希望学生在课程中吟诵阿兹特克神祇（万物之神）的名字，这些神祇曾在人类献祭仪式中受到崇拜，该课程旨在鼓励他们“挑战种族主义、偏执、歧视、帝国主义/殖民主义信仰”，加入“为社会正义而斗争的社会运动”，并“为后种族主义、后系统性种族主义社会构建新的可能性”。这就是惯常的“醒悟派”废话，它颠倒种族主义并称之为反种族主义。在这里，与“原住民部落”的团结被用作借口，去吟诵那些曾被（并且至今仍在秘密中）献祭的“神灵”之名。这多么典型地体现了“醒悟派”无法超越非黑即白、我们与他们的局限。他们谴责欧洲人对这些部落文化的殖民（完全正确），但那些向他们的“神灵”献祭包括儿童在内的人，并像阿兹特克人那样大规模屠杀无数人的文化，却完全没问题。有一个吟诵是献给阿兹特克神特兹卡特利波卡的，他在阿兹特克历法的第五个月会有人被献祭给他。他的心脏被挖出，他被吃掉了。哦，那好吧。来吧，孩子们……数到三……其他供年轻人吟诵效忠的献祭“神灵”还包括 Quetzalcoatl、Huitzilopochtli 和 Xipe Totec。该课程称，“吟诵、肯定语和激励可以用来让全班团结一致，围绕民族研究的原则和价值观建立团结，并在情感上令人疲惫的课程之后，甚至在学生参与度似乎较低时，重振班级士气”。不过，那只是掩饰故事。吟诵和咒语是声带产生的特定频率的重复，而吟诵这些万物“神灵”的名字会让你调谐到它们的频率。当这允许能量同步、依附和感知影响时，那是你最不希望发生的事情。入门者在仪式中吟诵他们“神灵”的名字，正是出于这个原因。

## “醒悟派”的吸血鬼

恋童癖是万物吸收儿童能量的另一种方式。被万物意识附身的恋童癖者在性虐待中被用作通道，让无形的万物吸食他们如此渴望的年轻人的能量。每年有惊人的数量的儿童失踪，再也找不到，尽管媒体绝不会报道。想象一下，在“新冠”骗局期间，儿童产生了多少低频能量，其中许多人变得抑郁，心理被摧毁到自杀的地步。如今，国家从充满爱心的父母那里带走大量儿童，交给其他人。我可以根据自1996年以来对这一问题的长期研究告诉你，许多儿童最终会落入恋童癖者和通过腐败且受邪教控制的社会服务机构掌握的邪教资产手中，而在重构时代，这些机构雇佣了许多精神病患者和毫无感情的机器人来完成这项工作。儿童甚至会被按订单偷走，使用借口理由，由腐败且秘密（因为它们腐败）的“家庭法院”带走。我在其他书中详细写过，从1997年的《最大的秘密》开始，关于政治、企业、政府、情报和军事精英（邪教操盘手）与撒旦教和恋童癖之间普遍存在的联系。如果你深入挖掘，这两个网络都有交织的领导层。“醒悟派”心态是由邪教出于许多原因发展起来的：为了推广其议程的几乎每个方面；劫持传统政治左翼并将其法西斯化；分而治之；以及针对议程反对者。但还有其他原因与我在这里描述的内容有关。你见过多少快乐喜悦的“醒悟派”人士，尤其是极端分子？他们是一团精神和心理的混乱，被情绪压力所吞噬，并不断为下一次愤怒爆发而情绪紧绷，只因有人称女性为女性。他们就像墨菲斯可能会说的那样，是会走会说话的电池，发出的频率既将他们奴役在低频感知限制的泡沫中，又为万物提供能量。再加上声称“仇恨即爱；法西斯主义即‘反法西斯’；种族主义即‘反种族主义’；排斥即包容；以及充满辱骂的网络喷子。你拥有一个专门为万物建造的能量系统，看不到一台风力涡轮机，一切都建立在万物颠倒之上。现在，整整一代又一代人被操纵着，用他们的行动和能量为万物服务。除非他们从万物诱导的恍惚中清醒过来，否则他们将终生如此。邪教亿万富翁和公司投入那么多资金支持他们，这真的令人惊讶吗？喜悦和欢笑的能量在哪里，包括嘲笑自己，这本身就是你情绪安全的确认？马克·吐温说：“人类只有一种真正有效的武器，那就是欢笑。”我们必须时刻使用它。“醒悟派”摧毁了喜剧，因为它没有幽默感、没有喜悦、没有讽刺感，也没有自嘲。它的能量密集而强烈。唔，午餐到了，万物频率说道。鲁道夫·施泰纳（1861-1925）是奥地利哲学家和著名的神秘思想家，他创立了华德福教育或施泰纳学校，将儿童视为意识的独特表达，而非被权威决定的感知所编程的头脑。我写关于这种能量吸血的内容已有数十年，直到2016年有人寄给我一段施泰纳的引语。他一针见血：

在精神领域中，存在着一些生物，它们将人类散发的焦虑和恐惧视为受欢迎的食物。当人类没有焦虑和恐惧时，这些生物就会挨饿。如果恐惧和焦虑从人身上散发出来，他们陷入恐慌，那么这些生物就会找到受欢迎的营养，并变得越来越强大。这些生物对人类敌对。凡是以负面情绪为食的一切——焦虑、恐惧、迷信、绝望或怀疑——在现实中都是超感官世界中的敌对力量，对人类发动残酷攻击，同时它们正在吸食……这些正是当代文化和物质主义所特有的情感；因为它使人远离精神世界，特别适合在人们心中唤起绝望和对未知的恐惧，从而召唤上述敌对力量来攻击他们。

从这个角度暂停片刻，反思自2020年初以来世界上发生的事情。不仅会有小钱落地，还会有数十亿大钞落地。我们从墨西哥雅基印第安萨满、秘鲁出生的作家卡洛斯·卡斯塔涅达的信息来源唐·胡安·马图斯那里看到了同样的主题，他写了一系列



20世纪60年代至90年代的书籍。唐·胡安描述了操纵人类社会的力量，他对统治者的称呼是掠食者：

我们有一个来自宇宙深处的掠食者，它接管了我们生活的统治权。人类是它的囚犯。掠食者是我们的领主和主人。它使我们变得温顺、无助。如果我们想要抗议，它就镇压我们的抗议。如果我们想要独立行动，它要求我们不要这样做……的确，我们被囚禁着！

他们接管我们，是因为我们是他们的食物，他们无情地榨取我们，因为我们是他们的生计来源。就像我们在鸡舍里养鸡一样，掠食者在人类鸡舍（humaneros）里养我们。因此，他们的食物对他们来说始终可得。

不同的文化，不同的时代，同一个反复出现的主题。

## “恩诺亚”困境

纳格·哈马迪诺斯替手稿说，统治者意识没有“恩诺亚”。这直接翻译为“意向性”，但我将使用“创造性想象”这一术语。万有在自我意识中是所有创造力——所有可能性——的源泉，你与该源泉越脱节，随后就越被剥夺“创造性想象”。鉴于统治者意识几乎完全脱节，它严重缺乏创造力，不得不依赖更加机械的思维过程，并剥削那些拥有“恩诺亚”的人。你可以在整个人类社会中看到这种情况的案例。统治者意识几乎完全主导了全球银行体系，如果我们研究该系统的运作方式，你就会明白我的意思。银行通过发行“信用”额度凭空显现“货币”，而这种“货币”从未存在、不存在，也永远不会存在，除非在理论中。这是一种信任骗局。如果你认为屏幕上的“信用”数字“货币”有价值，你就会接受它作为付款。如果你不这么认为，那么整个系统就会因对该“货币”价值缺乏信心而崩溃。没有“恩诺亚”的统治者银行家正在“借出”不存在的“货币”给那些拥有创造力的人类——那些有灵感想法并创建企业和产品的人。统治者银行体系以人类创造力为食，并通过“货币”创造和债务来控制它。人类拥有创造力，而统治者利用它来谋取自身利益和控制，而自己却毫无创造力。像Facebook这样的统治者互联网平台声称对创意用户发布的所有内容拥有共同版权，而虽然像扎克伯格这样的统治者头脑可能正式领导该公司，但提供创意灵感的将是员工中的人类创意人士。当你拥有无限“货币”时，你就可以收购由创意人类建立的其他公司。看看Facebook、Google及其类似公司的收购记录。调查统治者控制的音乐产业，你会看到非创意的深色西装高管们从其艺术家的人类创造力中发财。案例数不胜数。研究比尔·盖茨和扎克伯格等人的历史，了解他们的帝国是如何建立在剥削他人创造力之上的。统治者头脑无法凭空创造，但他们擅长（因为不得不如此）诺斯替文本所称的“反模仿”。他们可以模仿，但不能创新。萨巴蒂安人通过他们在计算机系统中安装的后门（通过其网络安全系统）搜刮他人的创造力。受统治者控制的中国因窃取知识产权而臭名昭著，我记得香港（现为中国的一部分）曾因制作他人创造力的假冒复制品而臭名昭著——“反模仿”。如今无处不在、无所不见的监控系统能够渗透任何计算机，你可以体会到统治者吸食人类创造力的潜力。作者约翰·兰姆·拉什在其关于纳格·哈马迪文本的书《非他的形象》中写道：

> （尽管它们无法创造任何东西，因为缺乏神圣的恩诺亚（ennoia（intentionality））因素，但统治者可以恶劣地模仿。他们的专长是模拟（HAL，虚拟现实）。造物主[亚尔达巴奥斯]根据分形模式[原本的]打造了一个天堂世界……他的建造物是天堂式的庸俗艺术，就像黑帮老大的假意大利式别墅，配备好战天使守卫每一扇门户。）

这引出了我自千禧年以来一直在谈论的事情。我们的现实是一种模拟；一种我们认为是真实的虚拟现实。不，我不是在开玩笑。

## 人类现实？好吧，几乎是虚拟的

多年来，我一直在思考我们的现实是“真实”的还是某种构造。我记得，在1950年代末，小时候参观伦敦玛丽勒本路当时新开的天象馆时深受触动，该天象馆如今已关闭，并成为隔壁杜莎夫人蜡像馆的一部分。当时正值白天，但当灯光熄灭后，天象馆的穹顶天花板上投射出了夜空，它看起来如此真实。这次经历始终没有离开我，直到千禧年左右我才明白为什么，那时我确信我们的“夜空”和整个现实是一种投影，一种虚拟现实，类似于《黑客帝国》电影中描绘的幻象世界。在此期间的一天，我看向天空，它在我看来就像天象馆的穹顶屋顶。1999年第一部《黑客帝国》电影的上映，也为我长期以来的思考提供了同步且完美的视觉表现。那时我还没有接触到诺斯替的纳格·哈马迪文本。多年后当我接触到时，这种对应关系再次令人惊叹。当我阅读1600多年前的诺斯替记载时，很明显他们在描述同一种模拟现象。他们讲述了亚尔达巴奥斯“造物主”和统治者如何创造了原始现实的“劣质复制品”来统治所有被其幻象俘获的人，而身体则是囚禁意识在“劣质复制品”虚假现实中的牢笼。阅读诺斯替者如何描述“劣质复制品”，并将其更新到当今时代，他们指的就是我们今天所称的虚拟现实模拟。

作者约翰·兰姆·拉什说，造物主通过在“HAL”或虚拟现实模拟方面的专长，根据原始的分形模式打造了一个天堂世界。分形模式是我们现实的能量信息构造的一部分，一种蓝图。如果在计算机术语中复制这些模式，它确实会给你一个“自然”现实的副本，以非自然的频率和数字形式存在。原理与复制网站相同。原始网站仍然存在，但现在你可以修改副本版本，使其成为你喜欢的任何样子，并且它可能与原始网站大不相同。统治者对我们的现实也做了同样的事情，这是一种原始现实的合成副本，原始现实仍然存在于模拟的频率墙之外。然而，人类意识和其他原始现实的表达形式一直被困在这个合成黑客帝国的幻象之中，这就是为什么统治者通过邪教试图使人类身体合成，并赋予我们合成的人工智能头脑，以完成将整个现实（包括我们所感知的自然世界）变为合成的工作。引用库兹韦尔的话：“纳米机器人将把我们周围的所有物质都注入信息。岩石、树木，一切都将变成这些智能生物。”是的，合成“生物”，就像“新冠”和其他基因操纵“疫苗”旨在使人类身体合成一样。从这个角度来看，很明显为什么统治者及其邪教如此拼命地通过他们的“新冠”骗局，将合成材料注入每个人体内。

## 让[电磁]光存在

亚尔达巴奥斯，创造了模拟或黑客帝国的力量，这使得诺斯替对“伟大建筑师”的引用以及邪教共济会将其用作其神祇的名称变得合乎逻辑。电影中黑客帝国的设计者被称为“建筑师”，而该三部曲充满了与这些主题相关的象征意义。多年来，我一直主张，愤怒的旧约上帝（亚尔达巴奥斯）是《创世记》开头中象征性地“引用”的“上帝”，即“创造世界”的上帝。这不是原始现实的创造——而是模拟的创造。《创世记》的“上帝”说：“要有光：就有了光。”但这个“光”是什么？几十年来，我一直说光速（每秒186,000英里）并非主流科学所声称的最快速度，实际上它是黑客帝国的频率墙或外部极限。当一切皆有可能时，你不可能在所有可能性中拥有最快或最慢的任何东西。人类身体被编码为在光速或模拟范围内运行，因此我们只能看到可见光的微小频率带。在临时“死亡”期间感知身体外现实的濒死体验者描述了一种非常不同的



光的形式，这一点得到纳格哈马迪文本的支持。

模拟之外的首要现实（诺斯替教徒称之为“上界天”）被描述为一个不可思议的美丽、喜悦、爱与和谐的领域——一个“水之光”的领域，其力量强大到“没有阴影”。

我们由阿肯特控制的虚假现实（诺斯替教徒称之为“下界天”）被描绘为一种不同“光”的领域，并用混乱、“地狱”、“深渊”和“外在黑暗”来描述，在那里被困的灵魂受到恶魔的折磨和操纵（仅将此与“新冠”骗局联系起来）。

水之光主题可以在濒死体验叙述中找到，它与*模拟*“光”不同，后者是光速范围内的电磁或辐射光——即“下界天”。模拟“光”是诺斯替教徒与阿肯特联系起来的“光辉之火”。

圣经将亚尔达巴奥特称为“那古蛇，叫做魔鬼，又叫撒但，是迷惑普天下的”（启示录12:9）。

我认为，制作首要现实的模拟副本（“反拟态”）并对其进行剧烈改变，同时一直操纵人类相信它是真实的，这很可能符合迷惑普天下的标准。

然后我们来谈谈邪教之神路西法——带光者。

路西法是亚尔达巴奥特的象征，是带来辐射光、在光速范围内形成劣质副本模拟者。“他”由自由女神像手持的燃烧火炬以及“照明者”这一名称所象征。

萨巴蒂安-弗兰克主义宣称路西法是真神，也是共济会真正尊为其“宇宙伟大或至高建筑师”的神（模拟）。

我也要强调，自从我1950年代是个孩子以来，阿肯特技术产生的辐射光辉之火就已淹没了我们的环境，并改变了我们不断与之互动的“场”的本质。

通过这种互动，技术辐射正在改变我们。

智能电网旨在以巨大的通信功率运行，5G正在全球扩展，6G、7G正在开发中。

辐射就是模拟，也是阿肯特的操纵系统。

阿肯特邪教为什么不想向我们释放越来越极端的辐射来形成柯兹韦尔的“云”？合成人类计划与应对我们迄今所见过的任何辐射水平的需求有关。生物人类无法在其剧本中设定的辐射规模下生存。智能电网是技术模拟中的一个技术子现实，旨在进一步将五感感知与扩展意识切断。它是心灵的技术监狱。

## 注入“黑暗之灵”

宗教和本土文化中一个反复出现的主题是，非人力量操纵人类遗传学，最著名地记录为圣经中的“神之子”（原文中神为复数），他们与人的女儿通婚。

纳格哈马迪《约翰秘启示录》以这种方式讲述了同一个故事：

> 他[亚尔达巴奥特]派遣他的天使[阿肯特/恶魔]到人的女儿那里，让她们中有些人归他们自己，并为他们的享受生养后代。起初他们并未成功。当他们未能成功时，他们再次聚集在一起并共同制定了一个计划……天使们改变自己的形象，使之与配偶的形象相似，用他们为她们调配的黑暗之灵和邪恶充满她们……他们娶了女子，按照他们灵的形象，从黑暗中生养子女。

附身，即一个非肉体实体接管人类身体，是一个古老的主题并延续至今。它非常真实，我亲眼目睹过。

萨坦主义和秘密社团仪式可以创造一种能量环境，使实体能够附身于入会者，我听过许多关于人们即使在共济会较低层级入会后也改变了性格的故事。

我曾进入过三座共济会神庙，一次是在公众开放日，另外两次是直接走进去，当时周围没有人阻止我。

它们分别位于我居住的赖德镇、我与一个团体在一起时的英格兰伯明翰，以及马萨诸塞州波士顿。

从能量上讲，它们感觉都一样——黑暗、密集、低频且阴险。

恶魔附身可能发生在入会者毫不知情发生了什么的时候。

对他们来说，这只是一个进入共济会并做些好生意的仪式。而在萨坦主义更极端的仪式中，人类附身更为强大，这些仪式旨在使附身成为可能。

邪教的等级制度由附身阿肯特的力量和感知到的地位所决定。

这样一来，阿肯特等级制度就变成了邪教等级制度。

一旦实体附身，它就能影响感知和行为；如果附身程度极端，那么其大量能量（信息）会注入身体信息场，以至于全息图开始反映附身实体的本质。

这就是《驱魔人》电影类型的附身，面部特征会改变，这被称为变形。

伊斯兰教的精灵被认为是无形的诡计家，能够变形、“低语”、制造混乱并采取人类形态。

这些都是阿肯特及其他同一现象变体的特征。

极端附身确实可能在性行为中将“黑暗之灵”注入伴侣，正如纳格哈马迪文本似乎所描述的那样。

这种注入可以改变遗传学，而遗传学也是能量信息。

人类遗传学是信息，“黑暗之灵”也是信息。

将两者混合，变化必然发生。

伊斯兰教有“精灵婴儿”的概念，即通过母亲被附身以及精灵采取人类形式而产生。

改变人类遗传学有很多种方式，请记住，阿肯特一直都知道这种先进技术。

当今人类社会正在发生的事情——以及更多——在“堕落者”时代及其在宗教和文化中描述的其他版本中，阿肯特早已知晓。

正如我们今天所见，阿肯特及其人类世界中的邪教对遗传学痴迷，他们知道这决定了信息在人类生命中如何被处理为感知现实。

他们需要制造一种能够解码模拟的人类形态，这在象征上被称为“亚当和夏娃”，他们离开了“花园”（首要现实）并“堕入”了基因矩阵现实。

模拟不是一个“物理”构造（不存在“物理”）；它是信息的来源。

再想想Wi-Fi。

模拟是一个编码了信息的能量场，身体-大脑系统旨在解码以波或频率形式编码的信息，这些信息作为电信号传输到大脑。

这些信息由大脑解码，以构建我们的现实感——一个只存在于大脑或心灵中的虚幻“物理”世界。

虚拟现实游戏使用相同的感官解码系统来模仿这一过程。

信息被输入感官，以解码一个看起来如此真实但实际上并非真实的虚拟现实（图18和19）。

一些科学家相信——我同意他们的观点——我们所感知的“物理”现实只有在我们观看或观察时才存在。

感知或聚焦行为触发解码系统，将波形信息转化为全息现实。

当我们不观察某事物时，我们的现实会从全息状态恢复为波形状态。

这与同一原理相关：一棵倒下的树，除非有人在那里听到或解码它，否则不会发出声音。

从模拟角度来看，这个概念是合理的。

计算机并非始终在解码Wi-Fi场中的所有信息，而只是解码或在屏幕上将其正在解码——即正在聚焦——的那部分Wi-Fi带入现实。

![](img/5498538abfbc161f2b27122e7d4df441_690_0.png)

图18：虚拟现实技术“入侵”身体的五感解码系统。

![](img/5498538abfbc161f2b27122e7d4df441_690_1.png)

图19：结果可以被体验为非常“真实”。





有趣的是，加州大学欧文分校认知科学系的唐纳德·霍夫曼教授说，我们所经历的现实就像一个计算机界面，只向我们展示与之交互的层面，而隐藏了其之外存在的一切：‘进化塑造了我们，用一个隐藏真相的用户界面。我们所看到的一切都不是真相——空间、时间和物体的语言本身就是描述现实的错误语言。’他在很多层面上说得都对。空间和时间并非普遍现实。它们是解码模拟现象的一部分，是奴役我们现实感过程中的一部分。濒死体验者一再报告，一旦脱离身体——身体解码系统——空间和时间就不再像我们所感知的那样存在。你可以从中理解，为何执政者及其邪教如此拼命地将人类注意力困在五感之中，因为我们身处矩阵，且属于矩阵。敞开心扉，进入扩展的意识状态，会带你超越模拟的信息局限，让你意识到此前被剥夺的知识和洞见。这就是我们所谓的‘觉醒’——从矩阵中觉醒——在最后一章中，我将把这与当前事件联系起来。

## ‘外星人’在哪里？

模拟现实可以解释所谓的‘费米悖论’，该悖论以意大利物理学家恩里科·费米（1901-1954）命名，他创造了第一座核反应堆。他思考过这样一个问题：在看似广阔的宇宙中有如此多的恒星和行星，为什么缺乏外星活动？但是，如果我们看到的、或以为看到的夜空，正如我所说，是一个模拟投影呢？如果你控制着模拟，且目标是将人类牢牢禁锢在根本的无知之中，你会希望其他生命形式（包括高级生命）来来去去，与人类分享信息吗？或者，你会希望他们相信自己是孤立的、显然孤独的吗？人类孤立和疏离的主题很常见，无论是对无生命宇宙的感知，还是‘新冠’时代的法西斯隔离法律。具有讽刺意味的是，模拟的存在本身就意味着我们并不孤单，因为某些力量必须构建了它。我的观点是，几个世纪以来，世界各地人们报告的与爬行类人和灰色人实体的经历，正如纳格·哈马迪文献所描述的，是执政者现象；而仁慈的‘外星人’互动，则是非人类群体，它们通过克服执政者将它们挡在外面的企图，进出模拟。还应强调的是，爬行类人和灰色人痴迷于遗传学和技术，正如文化记载和声称被它们绑架的人所描述的那样。技术是它们克服其创造潜力某些局限性的方式，而我们当今这个技术驱动和控制的人类社会，正是典型的执政者-爬行类人-灰色人作案手法。技术官僚制实际上就是执政者统治。有了模拟，宇宙不必像看起来那样巨大。没有空间或距离，只有被解码成全息现实的信息。我们称之为‘空间’的东西，只是全息‘物体’的缺失，而那个‘空间’是连接万物的能量信息场。同样的道理也适用于模拟中人工生成的信息场。作为物理现实，宇宙既不大也不小。它只是解码后的信息，仅此而已，其感知大小由模拟的编码方式决定，以使其看起来如此。我们所感知的整个夜空只存在于我们的大脑中，那么那些‘数百万光年’又在哪里呢？天象馆天花板上的‘星星’看起来非常遥远。

关于‘外星人’还有另一点需要提及。自20世纪90年代以来，我一直在强调一个计划：策划一场假的‘外星人入侵’，以证明全球权力集中和建立世界军队的合理性。纳粹科学家沃纳·冯·布劳恩，二战后通过“回形针行动”被带到美国以帮助创建NASA，他在1977年知道自己快要死的时候，向他的美国助手卡萝尔·罗森博士透露了邪教的议程。罗森说，他告诉她一个序列，该序列将导致单一世界政府对人类的完全控制。这包括来自恐怖主义、流氓国家、陨石和小行星的威胁，最后是一场‘外星人入侵’。冯·布劳恩说，所有这些事情都是虚假的，我将其称为“无问题-反应-解决方案”。当‘外星人来了’成为新口号时，请记住这一点。外星人并没有到来——他们已经在这里，并且伪装成人类渗透到了人类社会。法裔加拿大调查记者塞尔日·莫纳斯特在1994年说，他揭露了一项名为“蓝光计划”的NASA/军事行动，这与沃纳·冯·布劳恩的预测相符。莫纳斯特在1996年因‘心脏病发作’去世，死于被捕并在监狱过了一夜的第二天。他当时51岁。他说，蓝光计划是一项策划外星人入侵的计划，其中包括将宗教人物全息投射到天空中，作为全球操纵的一部分，以迎来一个崇拜我所说的邪教‘神’亚尔达巴奥特的‘新纪元’单一世界宗教。假的全息小行星也被认为是计划的一部分，这再次与冯·布劳恩的观点一致。除非小行星是全息插入物，否则你如何能策划一场来自小行星的虚假威胁？考虑到公共领域之外的先进技术，以及我们的‘物理’现实本身就是全息的这一事实，这非常简单直接。信息场将被投射，我们会将其解码为‘物理’小行星的幻觉。如果他们能用一个不存在的‘病毒’兜售一场全球‘大流行’，那么如果政府和媒体告诉人们，人类还会不相信什么呢？

所有这些在撰写本文时尤其相关，因为五角大楼计划在2021年6月发布关于‘UFO目击’的信息。我自20世纪90年代初就一直在关注UFO事件，贯穿始终的共同主题是政府和军方的否认和掩盖。然而，最近，五角大楼突然变得更加健谈，并公开发布了空军飞行员的雷达图像，显示不明飞行物以远超人类技术所能企及的速度移动和改变方向。然后，在2021年3月，前国家情报总监约翰·克利夫说，五角大楼几个月后的6月报告将揭露大量公众不知情的UFO目击信息。他说该报告将产生‘巨大影响’。下令这样做的指令，奇怪地被包含在特朗普政府2020年底通过的一项2.3万亿美元的‘冠状病毒’救济和政府资助法案中。我在此要加上一些严肃的谨慎提示。自20世纪90年代以来，我一直指出，美国军队和情报网络早已拥有飞行器——‘飞碟’或反重力飞行器——任何观察者都会认为它们来自外星。将这些知识对公众隐瞒，使得由人类驾驶的飞行器被视为外星人来访。我并不是说‘外星人’不存在。我会是最后一个这么说的人，但我们必须保持警惕。罗纳德·里根总统在1987年联合国大会上说：‘我偶尔会想，如果我们面临来自外星世界的外星威胁，我们全球的分歧会多么迅速地消失。’这就是主意。在你的‘救世主力量’（邪教）背后，以共同目标团结起来对抗共同的‘敌人’，因为这种古老的大众操纵技术正在走向全球。

## 科学正朝这个方向发展 ...

当我得出模拟假说是真实的结论时，我只能找到另一位公开讨论该假说的人。此人是尼克·博斯特罗姆，一位出生于瑞典的牛津大学哲学家，多年来一直在探索人类现实是计算机模拟的可能性，尽管他的版本和我的版本并不相同。今天，模拟和全息现实假说越来越多地进入科学主流。嗯，是更开明的主流，也就是说。以下是越来越多的例子中的几个。美国核物理学家西拉斯·比恩领导德国波恩大学的一支物理学家团队，探讨我们是否生活在模拟中。他们得出结论，我们很可能生活在模拟中，并且它很可能基于立方体晶格。他们发现宇宙射线与该特定模式一致。该团队强调了格赖森-扎采平-库兹明（GZK）极限，该极限是指宇宙射线粒子与宇宙背景辐射的相互作用，为宇宙射线粒子创造了一个明显的边界。他们在一篇题为《作为数值模拟的宇宙的约束》的论文中表示，这种‘约束模式’正是你


会通过计算机模拟发现。他们还指出，模拟将创造其自身的‘物理定律’，从而限制可能性。几十年来，我一直在提出同样的观点，即感知到的物理定律仅与这一现实相关，或者说我后来称之为模拟的东西。当设计师编写代码来创建计算机和虚拟现实游戏时，它们就相当于该游戏的物理定律。玩家在编码所设定的限制范围内进行互动。同样，编写模拟代码的人决定了适用的物理定律。这些定律可以被扩展的意识状态所超越，但不能被那些仅沉溺于五感意识、被模拟代码所支配的人所超越。超越代码就是人们所说的‘奇迹’。它们不是。它们是在绕过模拟的编码限制。陷入模拟感知的人口不会意识到这就是他们的困境。正如波恩论文所说：‘就像一个在漆黑牢房里的囚徒，我们无法看到我们监狱的“墙壁”。’如果人们仍然被五感所迷惑，这是真的。敞开心扉接受扩展的意识，那些墙壁就会变得非常清晰。主要的一道是光速。

美国理论物理学家詹姆斯·盖茨是另一位探索模拟问题并发现大量证据支持这一观点的人。盖茨曾是马里兰大学物理学教授、弦与粒子理论中心主任，以及贝拉克·奥巴马科学技术顾问委员会成员。他和他的团队在我们现实的结构中发现了嵌入的计算机数字数据代码。它们与计算机使用的二进制系统中的1和0的开关电荷相关。‘我们不知道它们在那里做什么’，盖茨说。他们在能量结构中发现了被称为纠错码或块码的数学序列，当某些东西使其不同步时，这些代码会将数据‘重启’到其原始状态或‘默认设置’。当被问及他是否在我们现实中发现了一组与驱动搜索引擎和浏览器的代码无法区分的嵌入式方程时，他说：‘没错。’美国宇航局喷气推进实验室进化计算与自动化设计中心主任里奇·特里尔公开表示，他认为宇宙是一个必须由某种智能创造的数字全息图。我完全同意这一点。波形信息通过感官以电形式传递到大脑，大脑构建了我们称之为‘世界’的*数字*全息现实。这种数字层面的现实可以通过神秘的数字学艺术来读取。数字全息图当今全息技术的前沿。我们无处不在的数字技术旨在访问和操纵我们感知现实的数字层面。‘新冠疫苗’中的合成mRNA具有一个数字组件，用于操纵身体的数字‘操作系统’。

## 现实是数字

有多少人知道，我们的现实可以分解为与计算机游戏相同的数字和代码？麻省理工学院（MIT）的物理学家马克斯·泰格马克是《我们的数学宇宙》的作者，他在书中阐述了现实如何可以完全由数字和数学来描述，就像视频游戏被编码了计算机游戏的‘物理’一样。我们的世界和计算机虚拟现实本质上是相同的。泰格马克设想，在一个先进的计算机游戏中，当图形效果如此之好以至于角色不知道自己身处游戏时，他们的感知会是什么样。他们认为自己可以撞上真实的物体（我们现实中的电磁阻力），坠入爱河，并感受到兴奋等情绪。当他们开始研究视频游戏中表面上的‘物理世界’时，他们会意识到一切都是由像素组成的（在我们的能量现实中也发现了像素，因为从某个层面来说，我们的世界是数字的）。泰格马克说，计算机游戏角色所认为的物理‘东西’，实际上可以分解为数字：

而我们在我们的世界中也正处于这种情况。我们环顾四周，看起来一点也不像数学，但我们看到的一切都由夸克和电子等基本粒子组成。电子有什么属性呢？它有气味、颜色或质感吗？没有！……我们物理学家为电子属性起了些极客化的名字，比如电荷、自旋或轻子数，但电子不在乎我们怎么称呼它，这些属性只是数字。

这就是诺斯替主义者所描述的虚幻现实。这就是模拟。DNA的A、C、G和T代码具有二进制值——A和C=0，而G和T=1。当模拟是数字的，身体也必须是数字的才能与之交互时，情况就必须如此。重复的数学序列在现实和身体中到处都有编码。它们包括斐波那契数列，即前两个数字相加得到下一个数字，如……1、1、2、3、5、8、13、21、34、55等等。该序列被编码在人类面部和身体、动物比例、DNA、种子头、松果、树木、贝壳、螺旋星系、飓风以及花朵的花瓣数量中。列表还在继续。还有分形模式——一种‘永无止境的模式，在全息图的如上如下原则中，在所有尺度上都无限复杂且自相似’。这些以及其他著名的重复几何和数学序列，如黄金分割比（Phi）、圆周率（Pi）、黄金平均数、黄金比例和黄金分割，都是模拟的计算机代码。当我完成这本书并进入制作阶段的那天，我不得不大笑并摇摇头。有人寄给我一篇发表于2021年4月的《科学美国人》文章，标题为‘确认！我们生活在模拟中’。在我首次说我们的现实是模拟且光速是其外限两十年后，我15岁就辍学了，一生中从未通过过一场重要考试，而作者却资历深厚。正如我在最后一章将要解释的，知晓远比思考好，它们来自截然不同的来源。这篇文章正确地将光速与‘基础’的处理速度联系起来，并说出了我书中一直在说的内容……‘如果我们身处模拟中，看起来确实如此，那么空间就是用代码编写的抽象属性。它不是真的。’不，它不是真的，如果我们生活在模拟中，那么某物创造了它，而那不是我们。‘那个说我们被外星人操纵的戴维·艾克’——他疯了。

## 哇……

人类认为如此真实的现实是一种幻觉。政治家、政府、科学家、医生、学者、执法部门、媒体、学校和大学课程，等等，全都建立在一个*并不存在*的世界之上，除了作为模拟牢房之外。当我们整个‘物理’现实都不存在时，接受‘新冠’不存在难道是如此牵强吗？这里揭示的知识，一直被邪教网络的分级保密所隐瞒，目的是通过诱导人口相信一个不真实的现实来控制人类的现实感。如果不是其体验后果如此悲惨，整件事会滑稽可笑。对叛逆心智来说，这都不是什么新鲜事。古希腊哲学家柏拉图（约公元前428年至约公元前347年）对诺斯替主义信仰产生了重大影响，他数千年前通过洞穴寓言描述了人类的困境。他讲述了一个象征性的故事：囚犯生活在洞穴中，从未外出过。他们被锁链锁住，只能看到洞穴的一面墙，而他们身后有一堆他们看不见的火。人影走过火堆，在囚犯的墙上投下阴影，这些移动的阴影成为了他们的现实感。一些囚犯开始研究这些阴影，并被视为这方面的专家（当今的学者和科学家），但他们研究的只是一种幻觉（当今的学者和科学家）。一名囚犯逃出洞穴，看到了现实的真相。当他返回报告这一启示时，他们不相信他，说他疯了，并威胁说如果他试图让他们获得自由就杀了他。柏拉图的故事不仅是对人类困境和我们虚幻现实的精妙比喻。它也描述了‘新冠’骗局的动态。我在这里只是浅尝辄止地涉及了这些主题。本书的目的是简洁地连接所有关键点，将当今发生的事情置于其真实语境中。本章中所有学科领域及其联系，都在《你需要知道的一切，却从未被告知》和《答案》中以大量证据详细介绍。

人们常说，困惑的人‘看不到森林，只看到树木’。然而，人类却看不到森林，只看到*树枝*。五感


只看到树枝，而叛逆心智能看见森林，答案就在森林中，连接揭示了真相。

摆脱感知编程，从而看见森林，是扭转这一切的方式。不摆脱，人类才陷入这场混乱。局势可能看似绝望，但我向你保证并非如此。只要我们知晓，我们距离天堂仅一次感知的心跳之遥。

## 第十二章

### 逃离湿基科

> > 生命只是从无限中度假的假期
> Dean Cavanagh

叛逆心智编织生命与事件的网络，在表面随机中看到共同主题。只要你去寻找，它们总是存在，而当你的心智敞开，而非被自己以为所见的东西迷惑时，这种追求会得到惊人同步性的助力。

无限觉知即无限可能，我们接触的无限可能越多，无限可能就越多。这或许是在陈述表面显而易见的事情，但这是一个能让我们获得自由的毁灭性强大事实。我们是无限意识中的一个注意点。问题是，我们选择接触那无限的多少？我们想要连接并探索多少知识、洞察、觉知、智慧？如果你的焦点仅在于五感，你将只受无限觉知的一小部分影响。我的意思是，一个如此微小的范围，以至于赋予了“无穷小”新的含义。自我认同的局限和对可能性的感觉，相应地限制了你的意识范围。我们就是我们认为自己是什么。生命就是我们认为它是什么。梦境是做梦者，做梦者就是梦境。佛教哲学是这样表述的：“事物如何被看待，就如何显现。”大多数人生活在触觉、味觉、视觉、听觉和嗅觉的领域中，这就是他们对可能性和自我感觉的极限。许多人会追随一种宗教，谈论天堂里的上帝，但他们的生活在感知和行动上仍然被五感所主导。五感成为一切的仲裁者。当这种情况发生时，除了纯粹的无限之外，一切都被五感人类或幻影自我所形成的僵化、不屈不挠的现实气泡所隔绝，不受影响。阿肯特邪教的方法论是将意识孤立在五感现实——模拟中，然后通过一生信息的洪流，用自我和世界的感觉来编程该意识，旨在灌输允许全球控制的期望感知。随着身份政治的兴起，这种努力大幅增加，身份气泡被挤压到五感细节的琐碎之中，这使人们与无限的“我”断开连接得更加深刻。

五感焦点和自我认同就像防火墙，限制进入无限领域。你只感知一个广播或电视台，没有其他。我们暂时按字面意思来看。想象一个庞大的电台阵列，提供关于现实的不同信息和角度，但你只收听其中一个。这里便是人类的困境：人口绝大多数被限制在CultFM。这仅涉及CultFM的频率范围，将感知和洞察限制在那个频段——将可能性限制在那个频段。这意味着你正在与无限场中几乎不可察觉的微小可能性和创造潜力范围相连接。这是一个一切似乎彼此分离、同步性罕见的世界。词典将同步性定义为“两个或多个相关或相似事件在同一时间偶然发生”。使用“偶然”完全误解了现实。同步性并非“偶然”。当人们敞开心智，或者说“觉醒”时，他们会注意到生活中越来越多的巧合，一些“运气”，看似奇迹般的事件，让他们在正确的时间、正确的地点、与正确的人相遇。日子变得到处是“在这里遇到你真巧”和“这有什么可能？”我的整个生活都是这样度过的，尤其是自1990年和91年我自己的巨大觉醒以来，那改变了我的现实感。同步性并非“偶然”；而是通过进入扩展的可能性领域，从而允许扩展的显化潜力。从相同开放心智广播相同振动的人，借助我称之为频率磁力的东西，倾向于“偶然”地被彼此吸引，而且不仅仅是人。在过去30多年里，惊人的同步性也引导我穿越邪教迷宫，找到各种形式的信息和关键的个人经历。这些“巧合”让我能够在大量主题和情境中拼凑出拼图碎片。那些突破了五感现实气泡的人会确切知道我的意思，这种从感知牢房中逃脱的途径对每个人都开放，只要他们做出那个选择。与“human”的局限相比，这可能看起来超人，但这其实是我们的自然状态。目前所经历的“human”是意识处于与整体无限的诱导分离的非自然状态。我将在更详细描述那种通过拒绝这种进入无限自我的途径而使人类沦为奴役的力量之后，谈谈这种向统一转变如何实现。

### 湿基科因子

我谈论和撰写数十年来一直在讲述五感心智如何被系统性地阻隔于扩展觉知之外。我使用过电脑（五感心智）和键盘前的人（扩展觉知）的类比。电脑与操作者之间的互动象征着五感心智与扩展觉知之间的互动。电脑直接体验互联网，操作者通过电脑体验互联网，本应如此——两者合而为一。阿肯特试图控制操作者与电脑连接的那个点，以阻止这种互动（图20）。现在，操作者正在敲击键盘、点击鼠标，但电脑没有反应，这种情况发生在电脑被一个名副其实的电脑“病毒”接管——附身——时。操作者已经失去了对电脑的所有影响，电脑自行其是，在“病毒”的控制下做出决定。我刚刚描述了诺斯替主义者称为亚尔达巴奥特和阿肯特的力量，如何使五感心智与扩展觉知断开连接，将人类囚禁在感知奴役中。

![](img/5498538abfbc161f2b27122e7d4df441_703_0.png)

图20：我撰写数十年的心智“病毒”试图将五感心智（电脑）与真正的“我”隔离开来。（图片由Neil Hague提供）。

大约一年前，我遇到一个美洲原住民的湿基科概念，它精确地描述了同一现象。Wetiko是克里人使用的拼写，还有其他部落群体使用的wintiko和windigo等版本。他们用小写拼写这个名字，但我将Wetiko视为像阿肯特一样的专有名词，并偏好大写。我最初看到作家兼研究员保罗·利维关于湿基科的一篇文章，它与我之前关于电脑/操作者断开连接以及后来阿肯特的写作高度契合。接着我读了他的书，引人入胜的《驱散湿基科，打破邪恶的咒语》。我早先得出的结论与美洲原住民的湿基科概念之间的平行关系如此清晰明显，几乎令人发笑。说到湿基科，当然可以参见诺斯替主义的阿肯特、精灵、掠食者，以及所有其他用于邪恶、颠倒和混乱力量的名称。湿基科是美洲原住民对分离电脑与操作者的力量的称呼（图21）。原住民作者杰克·D·福布斯，1960年代美洲原住民运动的创始人之一，还写了一本关于湿基科的书，名为《哥伦布及其他食人族——湿基科剥削、帝国主义和恐怖主义之疾》，我也读过了。福布斯说，湿基科指的是一个邪恶的人或灵魂，“通过可怕的行为（包括食人）恐吓其他生物”。祖鲁萨满克雷多·穆特瓦告诉我，非洲的记载称，食人是由奇陶阿里“神祇”带入世界的——湿基科的另一种表现形式。“邪恶的人或灵魂”之间的区别，与阿肯特/湿基科附身于人类或作为纯粹意识行动有关。湿基科据说是灵魂或精神的疾病，是一种索取却不回报的存在状态——邪教及其运作者被完美地描述了。黑鹰，一位保卫土地免遭没收的美洲原住民战争领袖，说欧洲入侵者有“中毒的心”——湿基科之心——并且这将传播到原住民社会。提及心脏非常重要，正如我们很快将看到的。福布斯写道：“悲哀的是，过去2000年世界历史在很大程度上是湿基科疾病流行病学的故事。”是的，而且更久远。福布斯说得对，他说：“湿基科摧毁了埃及、巴比伦、雅典、罗马和特诺奇蒂特兰[阿兹特克帝国的首都]，也许现在他们将摧毁整个地球。”他说，邪恶是湿基科文化的头号出口——看看它与“新冠”的全球化。持续的战争、大规模谋杀、各种苦难、儿童虐待、撒旦教、酷刑和人祭都是湿基科及被湿基科附身者的表现。世界是湿基科的显现，但不必如此。即使现在，也有出路。





![](img/5498538abfbc161f2b27122e7d4df441_705_0.png)

图 21：心灵“病毒”在美洲原住民中被称为“维提科”。（图片由尼尔·海格提供）。

## 维提科邪教

维提科是亚尔达巴奥特的频率扭曲，试图附着于人类意识并将其吸收进自身。一旦建立这种连接，维提科就能驱动目标的感知，而目标认为这些感知来自自己的头脑。从历史和当今的所有恐怖事件——从大规模杀人犯到撒旦教徒，再到像杰弗里·爱泼斯坦这样的恋童癖者和其他精神病患者——都是维提科的化身，以其所有丑陋的面目表达其存在状态。邪教即是维提科的化身，亚尔达巴奥特的化身，它试图通过操纵人口进入与自身相匹配的低频状态，从而促进维提科将全人类完全同化进其扭曲之中。保罗·利维写道：“全息式地强加于每个人类心灵之中的维提科病毒弥漫并支配着整个意识场，因此，如果我们不保持警觉，它可能随时通过我们中的任何一人显现出来。”‘新冠’骗局在许多人身上实现了这一点，但其他人并未陷入维提科的频率陷阱。在‘新冠’人类灾难中扮演角色的人，包括盖茨、施瓦布、谭德塞、福奇、惠蒂、瓦兰斯、约翰逊、汉考克、弗格森、德罗斯特以及所有其他人，包括精神病心理学家，都是维提科的表达。这就是为什么他们对自己所做的事没有同情心或共情能力，也没有任何情感后果会让他们停止这样做。观察所有那些支持权威中的精神病患者反对“反击者”的人，尽管精神病患者对他们自己的生活和家人的生活造成了有害影响。你再次看到的是维提科附身，这使他们无法看穿谎言，看清正在进行的明显骗局。为什么他们看不出来？维提科不让他们看出来。如今已成为鸿沟的感知分歧，在于被维提科控制者与未被维提科控制者之间。

保罗·利维描述维提科的方式，与我长期描述的阿肯特力量相同。它们是同一种扭曲意识，在现实的各个维度中运作：“……维提科的微妙身体并不位于空间时间的第三维度，字面上存在于另一个维度……它能够通过神秘地渗透进我们的三维世界来影响普通人的生活。”维提科通过其在邪教中的化身代表，以及将自身编织进“场”中来做到这一点，在我们的现实层面上，“场”是模拟或矩阵的电磁信息场。不仅如此，模拟即是维提科/亚尔达巴奥特。哥伦比亚大学天体生物学主任卡莱布·沙夫曾推测，“外星生命”可能已经先进到将自身转录进量子领域，成为我们称之为物理学的东西。他说，与宇宙结构无法区分的智能将解决其许多最大的奥秘：

也许超先进生命不仅仅是外在的。也许它已经无处不在。它嵌入在我们所感知的物理学本身之中，从粒子和场的根本行为到复杂性和涌现的现象……换句话说，生命可能不仅仅存在于方程之中。它本身就是方程[我强调]。

沙夫说，有可能“我们无法识别先进生命，因为它构成了我们所认为的自然世界中一个组成部分且不起疑心的部分。”我同意。维提科/亚尔达巴奥特即是模拟。我们字面上处于野兽的身体之中。但这并不意味着它必须控制我们。我们所有人都有能力克服维提科的影响，而邪教知道这一点。我怀疑它睡得不太安稳，因为它知道这一点。

## 哪个场？

我建议，这就是一切的运作方式。有两个场。一个是光速范围内矩阵的强烈电磁光；另一个是矩阵围墙之外“场”的“水之光”，它与伟大的无限相连。五感心智和身体的解码系统将我们连接到矩阵光场。它们必须如此，否则我们无法体验这个现实。五感心智只看到矩阵信息场，而我们的扩展意识则是无限场的一部分。当我们向无限场敞开我们的心灵，最重要的是我们的心扉时，我们就拥有了一个任务控制中心，它给我们提供一个扩展的视角、一张路线图，以理解五感世界的本质。如果我们只孤立在五感心智中，就没有任务控制中心。我们只能独自尝试理解一个不断向我们输入信息以确保我们不理解的世界。处于这种状态的人可能会感到“迷失”和困惑，没有方向或雷达。你可以越来越清楚地看到那些受大无限场或小五感心智场影响的人，只需看他们关于‘新冠’骗局的观点和行为。在人类已知历史中，这种分裂一直存在：大多数人在一边，另一边是那些能够看穿并直觉超越模拟围墙的个人——柏拉图笔下那个走出洞穴、看清实相的囚犯。这样的人始终受到被维提科/阿肯特附身的权力针对，被烧死在火刑柱上，或被妖魔化为疯狂、邪恶和危险。今天的邪教及其全球性的“反仇恨”、“反法西斯”沃克团体，都是维提科攻击那些揭露阴谋论、‘新冠’谎言和‘疫苗’议程之人的表达。沃克作为一个整体即是维提科，这解释了其非黑即白的思维方式，以及它与被维提科附身的邪教何其一致。保罗·利维说：“处于这种范式中，仍处于一种二值逻辑的控制之下——事物要么为真要么为假——这是一种被维提科化的心智。”维提科意识处于永恒的愤怒之中，因此沃克也是如此，接着是沃克的颠倒和矛盾。‘反法西斯分子’表现得像法西斯分子，因为法西斯分子和‘反法西斯分子’都是维提科在起作用。政党表现得一样，却声称自己不同，原因也是如此。秘密社团和撒旦仪式将入门者附着于维提科，而那种冷酷、无情、精神病态的心智——它在全世界确立权力地位——即是维提科。重新框架的“培训计划”具有相同的累积效应，将人们附着于维提科，我们看到他们的毕业生被描述为自动机器人，带着冷酷、精神病态、不关心的态度。它们都是维提科附身的特征，看看在本书和其他地方关于‘新冠’幕后人员（包括警察和医疗界）描述了多少次这些特征。在维提科社会中，任何职业爬上油腻的杆子都需要维提科的特质才能到达那里，这在政治中尤其真实，政治不是关于公平竞争和思想的卓越。它建立在你能捅多少刀在别人背上、能舔多少屁股之上。这在全球‘新冠’协调中达到了顶峰，被维提科附身的人在不同国家实施了这一切，对其对人类的影响毫无同情和怜悯。我们的视觉感官只能看到全息形式，而看不到连接全息形式的场。因此，我们感知到中间有‘空间’的‘物理’物体。事实上，那个‘空间’是在多种频率上运作的能量/意识。其中之一是维提科，它连接着邪教精神病患者、那些屈服于精神病患者的人，以及那些在世界媒体运作中为精神病患者服务的人。维提科就是盖茨。维提科就是戴口罩的顺从者。维提科就是假记者和‘事实核查者’。维提科场正在协调整件事。精神病患者、跑腿、媒体操作员、“反仇恨”仇恨团体、“事实核查者”和顺从的人们作为一个单元运作，即使没有人类协调，因为他们附着于同一个正在组织一切的场（图 22）。保罗·利维在这里描述了被维提科附身的人如何被吸引在一起，并拒绝让任何信息突破他们僵硬的


感知。他在‘Covid’出现很久以前就写了这些，但我想你会稍微认出‘Covid’宗教的追随者：

那些在传导湿基科振动频率的人，通过心灵共鸣相互契合，以强化他们未言明的共同共识，从而维持他们那种错乱的现实观。一旦无意识的内容控制了某些个体，它就会不可抗拒地通过相互吸引将他们聚集在一起，并将他们编织成由共同疯狂联结的群体，这种群体很容易发展成一场疯狂的雪崩。

心灵流行病是一个封闭系统，也就是说，它是孤立的，不接受来自外部世界的任何新信息或影响，这些信息或影响会与其固定、有限且局限的视角相矛盾。

这就是“醒觉”心态和‘Covid’心态。相容的共鸣也将觉醒者聚集在一起，这今天正在明显发生。

![](img/5498538abfbc161f2b27122e7d4df441_709_0.png)

**图 22：** 湿基科场，邪教金字塔及其人员由此显现。（图片由 Neil Hague 提供）。

## 精神奴役

湿基科不在乎人类。它不是人类；它只是为了自己的目的而附身人类，其影响（取决于附身的规模）可以从极端的精神变态到无条件服从不等。

湿基科最噩梦的场景是人类意识超越模拟扩展。

一切都集中在通过控制信息，进而控制感知，进而控制频率，来阻止这种情况的发生。

‘教育系统’、媒体、科学、医学、学术界，无不致力于将人类维持在五感奴役状态，不断刺激低频的精神和情绪状态也是如此（参见‘Covid’）。

湿基科试图主导五感感知与扩展意识之间的那些潜意识空间，即计算机与操作者交汇之处。

从这些潜意识的藏身之处，湿基科对我们说话，触发我们误认为是自身的冲动和欲望，并操纵我们进入从低频到精神变态的各种状态。

回想一下伊斯兰教如何描述精灵作为无形的骗子，它们‘低语’并造成混淆。

湿基科是你在世界各地文化中发现的‘骗子之神’主题的起源。

精灵，如同众神一样，都是湿基科，湿基科极度恐惧人类觉醒并重新连接真实自我，因为那样它的能量来源就消失了。

如此一来，湿基科与人类感知之间的反馈回路就断开了，而这个反馈回路提供了其作为邪恶力量存在所依赖的能量动力。

人类既是它的目标，也是它生存的来源，但前提是我们处于恐惧、仇恨、抑郁以及大多数人所承受的背景焦虑等低频状态中。

我们是湿基科的目标，因为我们是它生存的关键。

它需要我们，而不是我们需要它。

保罗·利维写道：

吸血鬼本身没有内在的、独立的、实质性的存在；它只有相对于我们才存在。那种被称为湿基科的致病性、吸血鬼式的心灵寄生虫，本身什么都不是——无法自立存在——但它却拥有一种‘虚拟现实’，以至于可能毁灭我们的物种……

……吸血鬼在镜子中没有倒影，这也可能意味着我们需要看到的是，除了我们自己之外，没有什么可看，没有任何东西可看。湿基科是我们内心某物的表达，这意味着湿基科的治愈之道也在我们自身。关键在于在我们内心找到这种治愈之道，并将其付诸实践。

邪恶滋生邪恶，因为如果邪恶不断扩张并寻找新的能量来源，那么它的邪恶、它的扭曲，就会在同化为平衡与和谐中消亡。

爱是湿基科这只吸血鬼的大蒜。

邪恶，即爱的缺失，不能在爱的存在中存续。

我想我看到一条出路了。

几十年来我反复强调，众神/湿基科及其邪教并非全能。

它们不是。

我不在乎现在看起来如何，它们都不是。

我称他们为穿短裤的小男孩，并非为了效果。

我说这话是因为这是事实。

湿基科对权力的无法满足的渴望，并非其全能的标志，而是其不安全感的体现。

保罗·利维写道：“由于最终驱动它并迫使它去培养的原始恐惧，湿基科的政治体在内在上和持续地需要集中权力和控制，以便为自己创造想象中的安全。”

是的！完全正确！

湿基科为什么想让人类持续处于恐惧状态？

湿基科本身就是恐惧，它极度恐惧爱。

正如邪恶是爱的缺失，爱也是恐惧的缺失。

爱能征服一切，尤其是征服湿基科——这种恐惧。

湿基科将恐惧带入了这个世界，而此前世界上并没有恐惧。

恐惧就是‘堕落’，堕入低频的无知与幻象——恐惧是虚假情感显现为真实。

模拟由恐惧驱动并提供能量，因为湿基科/亚尔达巴奥特（恐惧）就是模拟本身。

恐惧是爱的缺失，湿基科也是爱的缺失。

## 当今的湿基科

我们现在可以从这个层面的视角来审视当前事件。

‘Covid’骗局产生了巨量的持续恐惧、焦虑、抑郁和绝望，这些增强了湿基科的力量。

难怪像盖茨这样的人一直是煽动者，因为他们是湿基科的化身，并极端地表现出湿基科的每一种特征。

看看这些人——比如盖茨及其爪牙——是多么冷漠无情，他们的眼神是多么死寂。

这就是湿基科。

萨巴蒂安人就是湿基科，他们控制的一切——包括世界卫生组织、大制药公司和‘疫苗’制造商、国家‘卫生’层级、企业媒体、硅谷、银行体系，以及正计划转型为世界政府的联合国——无不如此。

所有这些都受湿基科扭曲的控制和附身，以其自身形象扭曲人类社会。

有了这些知识，我们正站在理解世界的门槛上。

种族、文化、信条和性别的分裂，都是用来掩盖真实分裂的幌子：即那些被湿基科附身和影响的人，与那些没有被附身和影响的人之间的分裂。

‘Covid’骗局已将两者清晰地展现在眼前。

人类行为与种族无关。

暴君和独裁政权有各种肤色和信条。

什么将轰炸无辜者的美国总统和在卢旺达对另一个部落实施种族灭绝的非洲部落联系在一起？

是什么将他们联系在一起？

湿基科。

所有战争都是湿基科，所有种族灭绝都是湿基科，在物资丰富的世界里几个世纪以来的所有饥饿都是湿基科。

包括西方在内的儿童空腹入睡，是湿基科。

邪教制造的关注身体的“醒觉”种族分裂，旨在掩盖这样一个现实：行为上的分裂是心灵的表现，而非身体的表现。

对身体认同和群体评判的执着，是一种将注意力从行为的真正来源——心灵和感知——转移开的手段。

“醒觉”者在自身内部以及与其目标群体之间播下的冲突，都是湿基科通过更多分裂、混乱和恐惧的代理人为自己提供“午餐”，而它正是以这些为食。

邪教正试图通过操纵人们陷入恐惧和绝望状态，将全人类以及所有儿童和年轻人同化为湿基科频率。

请看自2020年春季以来的所有自杀和心理崩溃。

湿基科精神变态者想要强加一种对权威的无条件服从状态，这只不过是湿基科强制其意志并将人类同化为自身的一个渠道。

它需要我们相信抵抗是徒劳的，而它本身却害怕抵抗，更害怕那种改变游戏规则的不合作，即对其强加之事的不配合。

它可以利用暴力抵抗来谋取自身利益。

暴力强加和暴力抵抗都是湿基科。

爱的力量及其“不”的力量将把湿基科从我们的世界中扫除。

湿基科及其邪教知道这一点。

它们只是不想让我们知道。




## AI Wetiko

这让我想到了AI或人工智能，以及Wetikos不希望我们知道的其他事情。AI究竟是什么？我知道计算机代码算法和从数据输入中学习的AI。然而，这些更多是一种转移注意力的手段，是先遣部队，为他们想要连接到人类大脑的真正AI服务，这种真正AI由硅谷的Wetikos（如库兹韦尔）所推广。这是什么AI？它是Wetiko的频率，是Archons的频率。AI与人类大脑的连接，就是Wetiko频率的连接，旨在创建Wetiko蜂巢思维并完成同化工作。这个蜂巢思维计划由以色列和中国控制，这两个国家都100%由Wetiko Sabbatians所有。同化过程在“智能”时代与“新冠”时期融合的过程中，一分一秒地持续进行着。我们被告知，社交媒体正在搅乱年轻人的思想并改变他们的个性。这是真的，但什么是社交媒体？更深入地看看它是如何运作的，如何制造分裂和冲突，敌意和残酷，如何针对人们直到将他们摧毁。这就是Wetiko。社交媒体被操纵，利用Facebook等平台及其Wetiko代言人扎克伯格所使用的所有情感剥削伎俩，将人们调谐到Wetiko频率。Facebook的Instagram宣布了一个新的儿童平台，以绕过禁止他们使用主网站的法律障碍。这更是对儿童的Wetiko剥削和操纵。大赦国际将该计划比作狐狸主动提出看守鸡舍，并表示这与人权不相容。Wetiko或扎克伯格（我再说一遍）从什么时候开始在乎这个了？如果谷歌的布林和佩奇、YouTube的沃伊西基、亚马逊的贝佐斯以及那个他妈的运营Twitter的人不是在传导Wetiko，他们会像现在这样行事吗？那些开发技术唯一目的就是为了人类控制的人呢？那些设计和销售用于杀人的技术的人，以及明知自己的药物和“疫苗”会终结或毁掉生命的大制药公司生产商呢？这些人值得考虑的一个想法是：如果你在人世间是Wetiko，那么在“另一边”你也是Wetiko，除非你的频率改变，而这只能通过感知的改变来实现，感知的改变又会变成行为的改变。盖茨所走的道路不容任何其他观点（“除了我别无他神”），精神病患者般缺乏同情心和共情能力，以及对权威叙事和意志的卑躬屈膝的服从。Wetiko就是精神病患者*和*对精神病患者的服从。Wetiko邪教是



如此反人类，因为它*并非*人类。它开启了一项摧毁人类的使命，针对一切构成人类意义以及作为人类生存的事物。‘Covid’并非终点，只是达到目的的手段。带着其Wetiko意识的邪教正试图改变地球系统，包括大气层，以适应它们，而非人类。仅来自地面和太空的5G集群轰炸正在戏剧性地改变五感所交互的“场”。如果我们袖手旁观，希望这一切会自行消失，那么还有更多事情即将到来。它本意并非消失。它本意是变得越来越极端，我们需要在还来得及时直面这一点——仅此而已。

二氧化碳是生命之气。没有它，人类就完了。完蛋，消失，成为历史。没有自然世界，就没有人类。邪教编造了一个关于二氧化碳和气候变化的荒诞故事，以此为其削减二氧化碳找借口，削减到盖茨和无知的拜登“气候主管”约翰·克里想要将其从大气层中抽走的地步。克里想这么做是因为他的主人盖茨这么做。Wetiko们将生命之气妖魔化，一如既往地得到灭绝反抗组织及其类似组织的“觉醒者”以及那个被克劳斯·施瓦布和世界经济论坛推上世界舞台的困惑傀儡孩子格蕾塔·桑伯格的支持。灭绝反抗这个名称既具有讽刺意味，又如往常一样是Wetiko式的颠倒。我们赖以生存的这种气体必须被削减，以拯救我们免于灭绝。人类最基本的需求是氧气，而现在有数十亿人戴着口罩四处走动，剥夺了身体和大脑对人类生存这一基本要求的获取。不仅如此，60吉赫兹的5G与氧分子相互作用，减少了身体能吸收到血液中的氧气量。这对呼吸和认知问题以及生命本身的明显连锁后果无需进一步解释。像马斯克这样的精神病患者正在组建一个全球卫星系统，将这种疯狂倾泻到人类大气层中。这个人应该进监狱。在这里，我们有两种最基本的人类需求，氧气和二氧化碳，正在被拆解。

另外两种，水和食物，正在受到类似对待，联合国21号议程和2030号议程——大重启——计划集中控制所有水和食物供应。人们甚至不会拥有落在自己土地上的雨水。食物在最基本层面上因二氧化碳减少而受到影响。我们有转基因或GMO大规模渗透食物链，杀虫剂和除草剂污染空气并破坏土壤。据保护主义者称，为6000万人提供生计并养活全球数亿人的淡水鱼正被“推向边缘”，而气候变化是唯一关注的焦点。现在，盖茨和施瓦布想要完全取代当前的食物来源，用合成版本取而代之，Wetiko邪教将控制其生产以及谁吃谁不吃。我们已经在这个通往极权主义的踮脚尖之路上走了60多年，食物变得越来越加工和充满化学垃圾，以至于今天它根本不是天然食物。正如汤姆·考恩博士所说：“如果它有标签，就不要吃。”比尔·盖茨现在是美国最大的农场土地所有者，他所做的每件事都涉及邪教的不可告人的动机。克劳斯·施瓦布写道：“为了在未来50年养活世界，我们需要生产出相当于过去10000年生产量的粮食……然而，只有当对转基因食品的法规进行调整，以反映基因编辑是改良作物的一种精确、高效且安全的方法这一现实时，粮食安全才能实现。”撒谎者。人们和世界正在通过疫苗、化学尾迹、食物、饮料罐以及无数其他来源被铝所针对，而铝已被与许多健康问题联系在一起，包括痴呆症，且痴呆症年年增加。对食物链至关重要的昆虫、蜜蜂和野生动物正在被杀虫剂、除草剂和辐射所删除，而5G正在戏剧性地增加这种辐射，6G和7G即将到来。授粉蜜蜂种群正在被毁灭，而包括鸟类、海豚和鲸鱼在内的野生动物的自然雷达正在被日益增加的辐射影响所阻塞。夏天时，挡风玻璃曾布满昆虫，数量之多。现在不再发生了。它们去哪里了？

## 合成的一切

邪教正在引入转基因版本的树木、植物和昆虫，包括一个由盖茨资助的项目，计划释放数亿只转基因、实验室改造且拥有专利的雄性蚊子，与野生蚊子交配并诱发导致其灭绝的基因缺陷。由盖茨资助的临床精神错乱的日本研究人员开发出了传播疫苗的蚊子，被称为“飞行疫苗接种者”。盖茨正在资助天气模式的改变，部分目的是兜售这是由二氧化碳引起的神话，并且他正在资助天空的地球工程以改变大气层。其中一些情况随着盖茨支持的计划曝光，该计划旨在向大气层释放数吨白垩，以“偏转太阳并冷却星球”。有趣的是，他们这样做，而太阳的加热效应却未被纳入专注于二氧化碳的气候预测中。原因是他们想要减少二氧化碳（所以不要提太阳），但与此同时，他们确实想要减少太阳的影响，而太阳对人类生命和健康至关重要。我已经提到了太阳-胆固醇-维生素D的联系，因为他们用皮肤癌警告妖魔化太阳（皮肤癌是由他们让你涂抹的防晒霜中的化学物质引起的）。他们从过程的另一端使用他汀类药物来降低胆固醇，而胆固醇将阳光转化为维生素D。维生素D缺乏会导致一长串健康影响，而人们在“Covid”期间被困在家中，维生素D水平必然下降。盖茨正在资助其他形式的地球工程，最重要的是化学尾迹，它们正在将重金属、铝和自复制纳米技术落到地球上，这正在杀死自然世界。有关详细背景，请参阅《你需要知道的一切，但从未被告知》。

每一个人类系统都正在被一种非人类的力量针对删除。正如我所解释的，Wetiko邪教已经着手将人类身体从生物性转变为合成生物性的过程。生物性正在被人造和合成物取代——这是整个人类社会中阿肯特式的“反向拟态”。最终计划是完全摒弃人类身体，将人类意识——到那时那也不会真正是意识——吸收进赛博空间（即Wetiko/Yaldabaoth的模拟）。如果人们愿意去看，为此的准备已经在进行。另类媒体有理由警告全球主义——“全球主义者”，但这远比那更大，代表了我们所知的人类种族的终结。诺斯替教徒描述的原初现实的“劣质复制品”本身就是和谐、奇迹与美的劣质复制品，在Wetiko/Yaldabaoth着手将模拟的“复制品”变成截然不同的东西之前就是这样。这个过程开始时很缓慢。模拟时间线中被困的人类在技术上没有意识，他们必须在精神上被压制的同时被提升到智力水平，以至于他们能够建造自己的监狱，却毫无意识自己在这样做。我们现在已经达到了那个阶段，技术智力有潜力毁灭我们，这就是为什么事件发展如此之快。中美洲萨满唐·胡安·马图斯说：

思考片刻，告诉我你将如何解释工程师般的人类智慧与其信仰体系的愚蠢之间的矛盾，或者其自相矛盾行为的愚蠢。巫师相信，捕食者赋予了我们信仰体系、善恶观念以及社会习俗。是他们设定了我们成功或失败的梦想。他们赋予了我们贪婪、贪欲和懦弱。正是捕食者使我们变得自满、机械且自我膨胀。

为了让我们顺从、温顺和软弱，捕食者实施了一项惊人的行动——当然，从战斗策略家的角度来看是惊人的；从遭受其苦的人的角度来看是可怕的行动。他们把他们的心智给了我们。捕食者的心智是繁琐的、自相矛盾的、阴郁的，充满了随时被发现的恐惧。

关于“捕食者”，请参见Wetiko、阿肯特、亚尔达巴奥、精灵，以及世界各地文化和宗教中同一现象的所有其他版本。主题始终相同，因为它是真实的，而且是真实存在的。我们已经到了必须面对它的地步。问题是——如何？

## 不要战斗——走开





我本想用一个有争议的副标题来推动我们对全球法西斯主义的回应。你所说的“不要战斗”是什么意思？你所说的“走开”是什么意思？我们必须战斗。我们不能走开。嗯，这取决于我们如何定义战斗和走开。如果战斗意味着肉体搏斗，我们就是在玩Wetiko的游戏并中了它的圈套。它想让我们愤怒、好斗，并将仇恨和敌意指向我们认为必须战斗的敌人。每一场战争、每一场战役、每一场冲突，都是在Wetiko操控双方的情况下进行的。这就是它所做的。Wetiko想要战斗，随时随地。打我吧，儿子，这样我就能还手。Wetiko打Wetiko，Wetiko又回击Wetiko。正如你所见，我在揭露邪教中的Wetiko时非常直率，但我不恨他们。我拒绝恨他们。这就是他们想要的。你恨什么，你就会变成什么。你战斗什么，你就会变成什么。Wokers、“反仇恨者”和“反法西斯主义者”每次伸手拿起键盘或戴上巴拉克拉瓦头罩时都在证明这一点。所谓走开，我的意思是脱离Wetiko，包括停止配合它的暴政。Paul Levy对Wetiko说道：

> 要“击败”邪恶的方式不是试图摧毁它（因为那样的话，在玩邪恶的游戏中，我们已经输了），而是要在我们内心找到一个邪恶无法征服的不受伤害之地——这才是真正“赢得”我们与邪恶的战斗。

Wetiko无处不在，在人类社会中，自从“Covid”骗局以来，它更是猖獗。每一次关于戴口罩的争吵，都有Wetiko戴着口罩和Wetiko不戴口罩。这是一个推与抗、推与抗的电路，Wetiko在推和抗。每个极性都是Wetiko增强自身。字典中“resist”的定义包括“反对、拒绝接受或遵守”，我们要关注的词是“反对”。这表现为哪种形式——纵火烧警车，还是“拒绝接受或遵守”？前者是Wetiko反对Wetiko，而后者指明了前进的方向。这就是那些侵略性地要求必须服从政府法西斯主义的人与绝大多数Pushbackers之间的区别。我们清楚地看到，数千名Pushbackers在伦敦举行反封锁游行，几天后布里斯托尔发生了一场被Woker劫持的抗议活动，警车被纵火。伦敦几乎没有口罩，而布里斯托尔口罩普遍。Wetiko希望社会各级实施封锁，并通过其不知情的走狗注入侵略性来执行封锁。反封锁抗议者是那些面带微笑、拥抱的人。两种截然明显的存在状态——与日俱增地变得明显——是Wokers及其同类越来越受模拟场Wetiko影响，而Pushbackers越来越受模拟之外更高振动场The Field影响的结果。Wetiko无法入侵心脏，而大多数反封锁者正是从心脏出发。正是心脏让他们能够以我将要强调的方式看穿谎言，看到真理。

Renegade Minds知道，平静是智慧的源泉。你不会在歇斯底里中找到智慧，而我们现在大量需要智慧。平静并非软弱——你不必声嘶力竭才能坚强。平静确实是力量的标志。“不”意味着我不做。NOOOO!!!并不意味着你更不做。音量并不能推进“不——我不做”。你就是不做。被Wetiko附身和影响的人不知道如何应对这一点。Wetiko想要战斗，我们不应该给它战斗。它最需要的是我们的合作，而我们也不应该给予。大规模集会和游行固然好，因为它们是情感的视觉表现，但如果仅止于此，它们就无关紧要。你要求Wetikos表现不同？嗯，他们不会的，对吧？他们就是Wetikos。我们不需要浪费时间要求某事不发生，因为那不会有任何改变。我们需要删除使其发生的手段。这，必然地，就是我们的合作。你可以要求孩子停止用弹弓射狗，或者你可以拒绝购买弹弓。如果你提供手段，你就是在配合狗被豌豆打在鼻子上。如果一个国家有数百万人拒绝，当局如何强制执行戴口罩？如果2020年投票给特朗普的7400万Pushbackers拒绝戴口罩、关闭企业或待在家里会怎样？那将无法强制执行。少数人通过多数人的顺从来控制多数人，无论是“Covid”法规还是罗马帝国，这始终是动态。我知道有些人发现对权威说不或在人群中作为唯一露出面孔的人而突出感到害怕；但必须这样做，否则就完了。我希望我在本书中已经清楚地说明，未来的发展将比现在站起来说“不”——我不会配合我自己和我孩子的奴役——更加令人生畏。起初有些人可能会面临后果，但如果足够多人这样做，就不会。必须解决的问题是：如果我们不这样做，会发生什么？是时候变得坚强，毫不妥协地坚强。不就是不。不是偶尔，而是无时无刻、处处皆是。我拒绝戴口罩并服从所有其他胡说八道。我不会服从暴政。我重申：法西斯主义不是由法西斯主义者强加的——他们永远不够多。法西斯主义是由民众对法西斯主义的默许强加的。我不会这样做。我宁愿先死，或者我的身体会。在法西斯主义下卑微地活着本身就是一种死亡，是马丁·路德·金所描述的精神之死。

## 让事情发生

我们绝不能绝望。这还没有结束，直到结束，而且离结束还很远。“胖女士”必须拒绝唱歌。“Covid”骗局拖得越久，影响越多人的生活，我们就看到世界各地有惊人的数量的人觉醒，意识到他们终生所相信的并非世界的真实面貌。由服务于体制的布里斯托尔大学和伦敦国王学院在2021年2月发表的研究得出结论：“英国每11人中就有1人表示信任大卫·伊克关于冠状病毒大流行的观点。”到现在人数会更多，我们有越来越多的人可以在此基础上建立。我们必须紧急从看清骗局进展到停止配合它。著名德国律师赖纳·福尔米希，也获准在美国执业，正在通过法律途径将精神病变者绳之以法，通过第二次纽伦堡审判针对危害人类罪。福尔米希在法庭上击败精英的记录令人印象深刻，他成立了德国冠状病毒调查委员会，以追究主要肇事者的民事责任，并旨在触发刑事指控。最重要的是，他掌握了骗局的基础——PCR检测并不检测“病毒”——因此克里斯蒂安·德罗斯特出现在他的起诉书上，还有世界卫生组织中盖茨的代理人谭德塞。主要参与者不应被允许将他们的恐怖施加于人类而不受制裁。比尔·盖茨和其他人必须终身监禁。一组研究人员还起诉了挪威政府危害人类罪，副本已发送给警察和国际刑事法院。该诉讼引用了参与国际策划的虚假大流行、违反国际法和人权、欧洲委员会通过强制性规则定义的人权、纽伦堡和海牙关于基本人权的规则以及挪威宪法。从现在起，我们必须主动出击，而不仅仅是抱怨、抗议和反应。

支持至关重要的大规模不合作有实际方法。以数量组织是其中之一。2021年春季伦敦的封锁游行是当局无法阻止的大规模不合作。人太多了。数十万人沿着伦敦市中心的道路一英里又一英里地行走，而“口罩脸”们只能旁观。他们坚定但平静，只是做了，没有夸张，满面笑容。警察无能为力。其他人正在组织不戴口罩的团体购物以相互支持，想象一下如果到处都是这样。要执法将是不可能的。如果商店在这种情况下拒绝服务人们，他们将面临一长串装满货物的手推车独自站着，所有东西都必须放回货架。如果这种情况不断发生，他们如何应对？我在这里说的是从抱怨转向主动出击；从旁观事情发生转向让事情发生。我在此包括我们与警察的关系。许多“口罩脸”的行为



这已是可耻之举，任何认为在“开明”的现代绝不会再发现集中营看守的人，其迷思已被彻底粉碎。时代和场景可能会改变——Wetikos 永远不会。我观看了伦敦游行的录像，其中一名警察暴徒恶狠狠地踢倒了一名毫无作为的抗议者。他的同伙“口罩党”围成一圈保护他。他所做的构成刑事攻击，在人群远超警察人数的情况下，这已不再容许不加挑战地发生。我理解人们在这种情况下高喊“耻辱”，但那已不再足够。那些做这种事的人*根本*没有羞耻心。人群需要开始对犯下刑事罪行、残忍攻击无辜者和无助妇女的警察进行公民逮捕。根据1984年英国《警察与刑事证据（PACE）法案》第24A条可以进行公民逮捕，其他国家也有类似规定。我更倾向于称其为普通法逮捕而非公民逮捕，原因我稍后会说明。任何人都可以逮捕正在犯可公诉罪的人，或如果有合理理由怀疑其正在犯可公诉罪。从这两方面来看，该警察暴徒的攻击行为都属于此类。公民逮捕可以用来阻止某人：

- 对自己或任何其他人造成身体伤害
- 自身遭受身体伤害
- 造成财产损失或损坏
- 在警员能够对他承担责任之前逃跑

公民逮捕也可根据普通法用于防止治安受到破坏，如果他们认为治安将被破坏，或其在场时可能发生或已经发生任何与伤害相关的事情。我认为这是正确的做法——普通法版本。如果警察知道人群和公众成员不再站在一旁看着他们实施暴行和犯罪，他们会三思而后行，不再像棕衫军和黑衫军那样行事。

## 普通法 – 常识

提及普通法非常重要。大多数人认为法律就是法律，即只有一部法律。事实并非如此。存在两大法律体系：普通法和成文法，它们并不相同。普通法建立在“不伤害”这一简单前提之上。它不承认无受害者犯罪（即未造成伤害的行为），而成文法却承认。几乎对所有事物都有成文法禁止。那么什么是成文法？令人惊讶的是，这是“邪教”带到岸上的海事法，用以取代陆地法（即普通法）。他们无权这样做，但一如既往，他们还是照做了。他们不得不这么做。他们无法通过普通法向民众强加自己的意志，因为普通法仅适用于“不伤害”原则。怎么能用这个来细微地控制人们的生活呢？相反，他们采用了海事法，即海军法，并将其应用于民众。成文法指政府及其机构颁布的所有法律，包括所有与“Covid”相关的法西斯法律和法规。关键点是：成文法是合同法。它仅适用于签订合同的公司之间。大多数警察甚至不知道这一点。他们也必须被蒙在鼓里。很久以前，当商人及其帆船开始与不同国家进行贸易时，发展出了一种称为海军法（以及其他名称）的合同法。同样，它仅适用于公司实体之间达成的合同。如果没有达成合同，海事法就没有管辖权，这一点仍然适用于其新别名成文法。当海事法被带到岸上时，邪教面临一个显而易见的问题：人们不是公司，政府实体也不是。为了解决后者，他们将政府及所有相关组织变成了公司。所有机构都是私人公司，我指的是政府及其机构、地方议会、警察、法院、军队、美国各州，全部如此。请访问Dun and Bradstreet公司名录网站确认它们都是公司。你被一个名为警察的私人公司逮捕，逮捕你的人实际上是一名私人保安，他们把你带到另一个私人公司——法院。除非你同意并与他们签订合同，否则两者都对你没有管辖权。这就是为什么你会听到关于“执法需经民众同意”的口号。事实上，民众的“同意”仅在理论上存在，是通过巨大的欺骗实现的。

好吧，邪教通过将政府和机构变成公司实体来解决公司法问题；但人们呢？他们不是公司，对吧？啊……在某种意义上，是的，仅限于这种意义上。并非真正的人——而是人的幻象。邪教在每个人出生证明签发时，以其名义创建一个公司。请注意birth/ berth证书，当你在陆地上根据海事法出庭时，你站在被告席。这些都是起源的遗迹。我的普通法名字是David Vaughan Icke。政府在我出生时创建的公司名称为Mr David Vaughan Icke，通常大写写作MR DAVID VAUGHAN ICKE。那不是我，这个活生生、有呼吸的人。它是一个虚构的公司实体。诡计在于让你认为David Vaughan Icke和MR DAVID VAUGHAN ICKE是同一回事。它们不是。当警察指控你并将你带到法庭时，他们起诉的是公司实体，而不是活生生的男人或女人。他们必须诱使你将自己视为公司实体并与他们签订合同。否则他们没有管辖权。他们通过一种称为法律英语（legalese）的语言来做到这一点。Lawful和legal也不相同。Lawful与普通法相关，legal与成文法相关。法律英语是成文法的语言，它使用的术语对公众来说是一个意思，在法律英语中则是另一个意思。请注意，当警察告诉某人被指控的原因时，他或她会在最后说：“你明白吗？”对公众来说，这意味着“你理解吗？”在法律英语中，这意味着“你是否臣服于我？”你是否臣服于我的权威？如果你对这个问题回答yes，你就在不知不觉中同意让他们在两个公司实体之间的合同中对你拥有管辖权。

这在各方面都是一种骗局。合同必须在知情各方之间达成，如果你不知道David Vaughan Icke正在同意成为公司实体MR DAVID VAUGHAN ICKE，你就无法知情地同意签订合同。他们在欺骗你，他们做到这一点的另一种方式是要求提供身份证明。你通常会出示驾驶执照或其他上面写有你公司姓名的文件。这样做，你就接受了自己是那个公司实体，而实际上你不是。

将自己称为“person”或“citizen”也是在认同你的公司虚构实体，这就是为什么我关于公民逮捕的普通法观点。如果警察接近你，你应立即自称是活生生的男人或女人，并说“我不同意，我与你不签订合同，我不明白”或不臣服于他们的权威。作为活生生的人，我拥有一份普通法出生证明，这些证明可从commonlawcourt.com免费获得。在成文法体系下注册的企业意味着其法律适用。然而，有办法在普通法下经营企业。请记住，所有“Covid”法律和法规都是成文法——合同法，你不必签订合同。这并不意味着你可以杀人而不受惩罚。普通法说不伤害，这适用于身体伤害、财务伤害等。警察是私人公司的雇员，需要建立一个在成文法体系之外运作的非公司普通法警员系统。如果你访问davidicke.com并在搜索引擎中输入Common Law，你会找到更详细解释普通法的视频。这绝对是一条我们应该走的路。

## 衷心地

我听过有人说我们正处于一场精神战争中。我不喜欢“war”这个词，因为它带有Wetikos的动态，但我知道他们的意思。抛开所有身体形式，我们正处于一种两种意识状态在寻求截然不同现实的局面。





Wetiko渴望动荡、混乱、恐惧、痛苦、冲突和控制。另一方渴望爱、和平、和谐、公平和自由。我们就处于此境。我们不应上当，认为Wetiko无所不能，我们无能为力。Wetiko并非无所不能。它只是个笑话，可悲。它本不必如此，但目前它做出了那样的选择。多年来，当我感受到它频率的存在时，有几次我允许它短暂附体，以便我能有意识地观察其本质。那种体验并不愉快，能量沉重而黑暗，但你能轻易将它踢出门外这一事实表明，它真正的力量在于说服我们它拥有力量。这全是个骗局。Wetiko是个骗局。它是个骗子，而非如果我们释放自身力量就能控制我们的力量。这个骗局的基础是操纵人类将其力量交给Wetiko，Wetiko再将其回收，制造出它拥有力量的幻象，而实际上那力量是我们交出去的我们自己的力量。这发生在能量层面，并在可见世界中表现为人类将其力量交给Wetiko权威，后者利用该力量控制人口，而那力量只不过是人口交出去的力量。数十亿人怎么可能被相对少数人控制，还能有别的方式吗？我曾与被Wetiko附身的人打过交道，同样，如果你敞开心扉，你可以踢它的屁股。哦，是的——那颗能够转变被感知的“物质”世界的心脏。

我们是信息的接收-发射器和处理器，但是什么信息，来自何处？信息在三个主要区域被处理成感知——大脑、心脏和腹部。这些分别对应思考、知晓和情绪。Wetiko希望我们成为头脑和腹部之人，这意味着我们在Matrix模拟的局限内思考，而低频情绪反应会打乱平衡和感知。在社交媒体上待上几分钟，你就会看到情绪是主导力量。Woke全是情绪，因此是无思考、无事实的。我们的心脏与众不同。它知晓，而头脑在思考，并且不得不努力去推断，因为它并不知晓。人类能量场有七个主要涡轮，将我们与更广阔的现实相连（Fig 23）。Chakra在古印度梵语中意为“光之轮”。主要的有：
- 头顶的脑轮
- 额头中央的眉间轮（或“第三眼”）
- 喉轮
- 胸部中央的心轮
- 胸骨下方的太阳神经丛轮
- 脐下方的骶轮
- 脊柱底部的根轮

每个脉轮都有特定的功能或功能。我们在腹部（骶轮所在位置）感到焦虑和紧张，这会处理情绪，进而影响结肠，让人在紧张时拉肚子（“the shits”）或吓得屁滚尿流（“shit scared”）。所有脉轮都起着重要作用，但Mr and Mrs Big是心轮，它位于七个脉轮的中心，位于连接我们与“物质”世界的脉轮之上，位于连接更高领域的脉轮之下（或至少应当如此）。在心轮中，我们感受到爱、同理心和同情——“我的心与你同在”。心灵封闭的人在态度和行为上变得名副其实的“心肠冷酷”（“heart-less”）（参见比尔·盖茨）。美洲原住民将Wetiko描绘为Paul Levy所说的“冰冷寒心、毫无怜悯之心”（参见比尔·盖茨）。

![](img/5498538abfbc161f2b27122e7d4df441_730_0.png)

图 23：相互渗透人类能量场的脉轮系统。心轮是总管——或者应当如此。

Wetiko一想到它无法渗透的心脏能量就发抖。频率太高了。它反而试图做的是关闭心轮涡轮，以阻断其感知和能量影响。精神病患者有“石头心”，情感受损者有“心痛”和“心碎”。惊人的心脏病发病率与心轮紊乱有关，而心轮与“物理”心脏有根本联系。Tom Cowan博士撰写了一本杰出的书，挑战心脏是泵的信念，并建立了“物理”心脏与精神心脏之间的联系。超前于时代的 Rudolf Steiner 对心脏是泵这一谬误也说了同样的话。什么？心脏不是泵？这太疯狂了，对吧？人人都知道。读读 Cowan 的 Human Heart, Cosmic Heart，你就会明白，当你看到证据时，心脏是泵这一想法本身就很荒谬。离心脏如此之远的脚上的血液，怎么可能被心脏水平地向上泵到全身呢？？Cowan 在书中解释了血液运动的真正原因。我们的“物理”心脏被用来象征爱，而源头其实是心轮涡轮或精神心脏，这是我们与“外部”扩展意识最强大的能量连接。这就是为什么我们在胸部中央感到知晓——直觉知晓。知晓不是来自导向结论的思考过程。它是瞬间、整体地存在。我们的心脏知晓，是因为它与那些知晓的意识层级相连。这就是直觉——直觉知晓的含义和源头。

在过去30多年揭露全球游戏和现实本质的过程中，我的心脏一直是我追求真理和准确性的恒定天线。一位美国情报内部人士曾说，我在一本书中引用了一位散布虚假信息的人，但我只引用了真实的部分。他问：“你是怎么做到的？”答案是：使用我的心脏天线，任何人都可以做到。以心为中心才是我们应有的状态。当心轮封闭时，我们会退缩到封闭的头脑和五感现实的泡沫中。如果你花点时间将注意力集中在胸部中央，想象一个旋转的光之轮，并看到它打开和扩张。你也会感觉到它正在发生，以及心脏的感知，如喜悦和爱，当心脏影响心智并与之互动时。脉轮越开放，你就会越多地感受到心意识的表达，随着这一过程的继续并成为你的一部分，洞察和知晓将随之而来。敞开的心连接着那个知道万物一体的意识层级。你将从其视角看到，分裂我们的断层线只是用来控制我们的幻象。敞开的心不会处理种族、信条和性取向的幻象，除非将其视为一个整体意识的短暂体验。我们的心看不到分裂，只看到统一（图 24 和 25）。还有另一件事。我们的心喜欢大笑。马克·吐温的那句名言“人类只有一种真正有效的武器，那就是笑声”，实际上是指心脏，心脏喜欢因知晓无限现实的真实本质以及人类社会的所有疯狂都是心灵的幻象而欢笑。吐温还说：“面对笑声的攻击，没有什么能够抵挡。”这对 Wetiko 和邪教来说尤其真实。他们的不安全感要求他们被认真对待，他们的权力和权威被承认和恐惧。我们绝不应该这样做。我们不应该变得好斗或恐惧，而这正是他们的不安全感所渴望的。我们应该当面嘲笑他们。即使在他们没有面孔的时候，当警察戴着口罩走过来并期望被认真对待时。他们自己穿成那样都不认真对待自己，那我们为什么要？当面嘲笑恐吓。当面嘲笑暴政。你会从它的反应中看到，你已经按下了它的所有按钮。Wetiko 面对笑声时不知所措，或者当它的目标拒绝将快乐让给恐惧时。在“Covid”骗局期间，我们看到了许多例子，人们表达了他们的能量力量，而 Wetiko 的傀儡则夹着尾巴逃跑。大笑吧——毕竟世界疯狂透顶，如果在大笑和眼泪之间做选择，我知道我会走向哪一边。

![](img/5498538abfbc161f2b27122e7d4df441_732_0.png)




图 24：没有心的头脑意识看到分裂，以及万物与万物的分离。

![](img/5498538abfbc161f2b27122e7d4df441_733_0.png)

图 25：心意识将万物视为一体。

## “疫苗”与灵魂

Wetiko/Archon对人类控制的基础，是将化身的五感心智与无限的“我”分离，并关闭真正的“我”在人类生命中所在的心轮。其目标在两种情况下都要实现完全分离。因此，我有兴趣读到一位法国能量治疗师的叙述，她讲述了自己与一名接种了“新冠”疫苗的患者的经历。真正的能量治疗师可以感知不同存在层次的信息和意识场，这些被称为“微妙身体”。她描述了治疗那位患者的情形，该患者后来再次回来，在治疗师不知情的情况下，已经接种了两剂“新冠疫苗”。治疗师说：

我立刻注意到了变化，来自[the] 微妙身体的非常沉重的能量。最可怕的是，当我在处理心轮时，我与她的灵魂连接：它与肉体分离，没有任何联系，仿佛处于完全混乱的漂浮状态：意识与肉体（即我们的生物机器）失去联系的损伤，它们之间不再有任何沟通。

我继续治疗，向心轮和此人的灵魂发送光，但似乎灵魂已无法再接收任何光、频率或能量。对我来说，这是一次非常强烈的体验。随后我明白，这种物质确实被用来分离意识，使得这种意识无法再通过它在生前所拥有的身体进行互动，在那里不再有任何联系、频率、光、能量平衡或心智。

这将创造一个失去方向、在极端情况下近乎僵尸般、以碎片化意识状态运作、任凭Wetiko摆布的人类。我特别好奇治疗师所说的话，结合一百多年前博学的鲁道夫·施泰纳的预言。他说：

未来，我们将用药物消除灵魂。以“健康观点”为借口，将会有一种疫苗，人类身体将在出生后尽快直接接受这种疫苗，以便人类无法产生关于灵魂和精神存在的思想。将把清除人类灵魂的任务交给唯物主义医生。

如今人们针对这种或那种疾病接种疫苗，未来，儿童将接种一种可以精确以这种方式生产的物质，借助这种疫苗，人们将对精神生活的“疯狂”免疫。他会非常聪明，但不会发展出良心，这才是某些唯物主义圈子的真正目标。

施泰纳说，疫苗将使肉体与以太体（微妙身体）分离，并且“一旦以太体分离，宇宙与以太体之间的关系将变得极不稳定，人将变成一个自动机器”。他说：“人类的肉体必须在地球上通过精神意志来打磨——因此疫苗成为一种阿里曼式（Wetiko）力量”以及“人类将无法摆脱给定的唯物主义感觉”。他说，人类随后将变成“体质唯物主义，且无法再上升到精神层面”。

我多年来一直在写关于DNA作为连接我们与其他现实层次的信息接收器-发射器，而这些“疫苗”改变DNA可以比作更换天线及其可发送和接收的内容。这种断开连接显然会导致人格和感知的变化。

施泰纳进一步预言了AI的到来。大制药“新冠疫苗”制造商，Wetiko的体现，在我写作时正在儿童身上测试他们操纵DNA的邪恶，目的是将“疫苗”给婴儿。如果它是灵魂-身体断开器——我确实这么说，或者它可能是——那么每个孩子在出生时都会与“灵魂”断开连接，“疫苗”将创造一个封闭系统，更高自我的精神指导将不再发挥作用。这一直是Wetiko的野心。

一段2005年五角大楼的视频被泄露，视频是一场关于开发疫苗以通过对大脑的影响改变行为的演示。那些相信“新冠”基因改造程序伪装成“疫苗”而这并未发生的人，应该赶紧与“天真匿名者”预约。

克劳斯·施瓦布在2018年写道：

神经技术使我们能够更好地影响意识和思想，并理解大脑的许多活动。它们包括通过新化学品和干预手段解码我们思考的细微层面，这些手段可以影响我们的大脑以纠正错误或增强功能。

计划很明确，只有心才能阻止它。每一颗敞开的心，每一个觉醒的心智，都会削弱Wetiko。心与爱远比头脑与仇恨强大，因此不需要像大多数人那样才能扭转局面。

## 超越幻影

我们的心是Wetiko的主要目标，因此它必须是应对Wetiko的答案。我们就是我们的心，它是唯一心灵、无限心灵的一部分。我们的心是真正的自我在人类生命中居住的地方，身后是五感幻象的防火墙，当一个冒充者取代它时——幻影自我；但我们的心耐心等待，随时准备在我们选择超越幻影、超越Wetiko时获得解放。

被Wetiko侵染的幻影自我可以造成大规模死亡和毁灭，而永恒之爱却被锁在它的心中。现在是时候释放它的力量，让它扫除Wetiko所代表的恐惧和绝望。

心意识不为其信仰或宗教、其行动主义和欲望寻求被操纵、被审查的优势。作为一体的表达，它将所有人视为一体，享有相同的自由和观点权利。我们的心对自己要求的公平，并不比对别人更多。

从这种心灵的统一中，我们可以相互支持地聚集在一起，将这个被Wetiko侵染的世界转变为现实本应成为的样子——一个充满爱、喜悦、幸福、公平、正义和自由的地方。

Wetiko有另一个议程，这就是世界现状的原因，但别再胡说八道了。Wetiko无法在心灵敞开的地方停留，它极力想让心灵保持关闭。恐惧是它的货币和食物来源，而真正意义上的爱没有恐惧。

当爱知道自己就是一切存在、曾经存在、以及永远可能存在的一切，并在对所有可能性的永恒探索中时，为什么会有恐惧呢？这种真正意义上的爱并非以爱之名行的生理吸引。这可以是它的表达，是的，但无限之爱、无条件之爱，深入到所有存在的核心。它就是所有存在的核心。

无限现实诞生于模拟幻象之外的爱。无限表达的爱是知道一切皆一体，而转瞬即逝的分离体验只是暂时的幻觉。

你无法与一体性断开连接；你只能感知自己已经断开，并从其影响中退出。这是Wetiko这个心智寄生虫所有感知欺骗中最重要的，也是其所有操纵潜力的基础。

如果我们敞开心扉，打开心智的闸门，并重新定义自我认同，奇妙的事情就会开始发生。意识会随着自我认同而扩展或收缩。当真正的自我被认知为无限意识，而标签自我——幻影自我——被视为仅仅是一系列短暂体验时，生命就发生了转变。

意识随自我认同的扩展而扩展，一切都会改变。你看到的是统一，而非分裂，是整体，而非像素。从此我们可以玩长远的游戏。

经验不再是其本身，而是永恒中的转瞬即逝的瞬间。突然之间，穿制服和深色西装的人不再令人生畏。做你心中知道正确的事不再令人生畏，这些行为的后果也具有短暂体验的本质，在无限之眼的眨眼间消逝。

恐吓全在心中。超越心智，便没有恐吓。

敞开的心不会为其知道正确的事情而考虑后果。若如此做，就等于在考虑不去做它知道正确的事，而对于处于力量中的心来说，这从来不是一个选项。叛逆心智实则是叛逆之心。考虑后果总会为心智提供一辆逃跑车，而


心不想要一个。面对当今我们所面临的一切，正确的做法是停止以任何形式与Wetiko合作，并且不带恐惧或妥协地去做。你不能与暴政妥协，因为暴政总是索取更多，直到拥有一切。生命是你的感知，你就是你的命运。改变你的感知，你就改变了你的生命。改变集体感知，我们就改变了世界。

*来吧，人们……一个人类家庭，一颗心，一个目标……*

*自由！*

我们绝不能将就于此。

## 后记

本书付印时的大恐怖故事是所谓的“印度”变种，世界正被关于印度“新冠灾难”的宣传所欺骗，其谎言和歪曲与2020年第一次封锁前意大利发生的情况如出一辙。

《纽约邮报》在2021年4月刊登了一张有人在印度“因新冠在街上倒下”的照片，该照片实际上拍摄于2020年5月的一起燃气泄漏事件中。老一套，老一套。2月中旬的媒体文章还在问为什么印度似乎未受“新冠”影响，随后随着疫苗接种进程加快，所谓的“病例”开始迅速增加。印度“新冠疫苗”制造商巴拉特生物技术公司（Bharat Biotech）是由比尔和梅琳达·盖茨基金会资助创立的（这对夫妇于2021年5月宣布离婚，真是可惜，因为他们彼此配得上）。印度“新冠危机”被媒体渲染，以吓唬世界并让人们屈服于更多限制。第一次奏效的骗局正在重演，只是这次有更多人看穿了欺骗。Davidicke.com和Ickonic.com通过与经历印度噩梦的人交谈，力求讲述真相，而这与“新冠”无关。我们发布了一封来自浦那“阿莉莎”的信，她讲述了一个与政府和媒体谎言截然不同的故事。她说，垂死的人和不堪重负的医院的场景旨在掩盖真正发生的事情——种族灭绝和饥饿。阿莉莎说，在持续的封锁期间，数百万人已经死于饥饿，而政府和媒体在撒谎，让一切看起来像是“病毒”造成的：

餐馆、商店、健身房、剧院，基本上一切都关门了。城市变成了鬼城。即使所谓的“必需”商家也只在上午11点前营业。你基本上只有不到一小时买食物，时间就到了。

州际甚至州内旅行都被禁止。警察在所有主要路口等候，盘问你为何在户外出行，或因你未戴口罩而罚款。

当地医学界也参与了种族灭绝，谎称医院已满，拒绝那些需要立即治疗的真正患者。他们甚至制造了氧气瓶短缺。

这是邪教在每个国家上演的经典作案手法。阿莉莎说，那些拒绝接受不检测“病毒”的PCR检测的人被拒绝医院治疗。她说受打击最严重的是移民工人和农村地区的人们。大多数企业雇佣移民工人，而一切关闭后，就没有工作、没有收入、也没有食物。结果，数百万人死于饥饿或营养不良。这一切都发生在纳伦德拉·莫迪总理的领导下，他是邪教100%的代理人，这再次强调了我们正在应对的纯粹反人类邪恶的规模。澳大利亚禁止其公民从印度返回家园，试图这样做将面临最高五年监禁和37,000英镑罚款的处罚。在印度制造的“新冠”危机正在被准备，以证明西方进一步法西斯主义的合理性。印度“疫苗”计划与“病例”增加之间存在明显联系，这成为一个普遍主题。世界上人均“新冠疫苗接种”率最高的塞舌尔，在“病例激增”后重新进入封锁状态。

很久以前，真正邪恶的孟山都农业生物技术公司（与比尔·盖茨有重大联系）利用转基因作物摧毁了印度农业。人权活动家古尔查兰·辛格强调，印度政府正试图通过“新冠”封锁切断数亿人的食物供应来完成这项工作。他说，在令人作呕的种姓制度底层（无论他们说什么，该制度依然存在）的4.15亿人生活在贫困线以下，每年都挣扎着填饱肚子。现在政府正在收获时实施封锁。这一蓄意政策正在导致大规模饥饿。人们可能会对政府会这样做的说法感到震惊，但受Wetiko控制的“领导人”能做出任何程度的邪恶。事实上，在印度描述的事情正在全球范围内被煽动。食物链和食物供应正在各个层面被针对，以造成世界饥饿，从而实现控制。比尔·盖茨不是美国最大的农田所有者，这并非没有原因；摧毁粮食获取途径既有助于人口削减议程，也有助于盖茨已资助创建的合成“食物”计划。再加上因应对“新冠”而自杀式制造假“货币”导致的即将到来的恶性通货膨胀，以及集装箱运输系统的崩溃，你手中握着一杯只能导向一个方向的鸡尾酒，且正是如此。邪教的计划是崩溃整个系统，以“大重启”的名义“重建美好家园”。

## '疫苗'传播

来自世界各地的报告不断涌现，称女性在接种假“疫苗”后出现月经和生育问题，而未接种者在与接种者互动后也出现类似问题。这类情况太多，以至于“巧合”已不可信。我们看到绝经女性来月经，其他人月经停止或持续数周不止，排出血块，有时是子宫内膜，出现乳腺不规则情况和流产（在美国部分地区增加了400%）。未接种的男性和儿童在与接种者互动后也出现血栓和鼻出血。婴儿因接种母亲的母乳而死亡。清醒的医生——少数人——推测未接种者出现与接种者相同影响的原因。是合成物质中的纳米技术在传输频率，还是一种直接的化学生物武器在人与人之间传播？我不是说某种化学传播不是可能的答案之一，但邪教所做一切的基础是频率，这为理解传播如何发生提供了肥沃的土壤。美国医生Carrie Madej，内科医生和整脊医生，执业20年来一直在教医学生，并参加过不同会议，讨论人类议程。Madej在乔治亚州执业，她没有否认其他可能的传播形式，但专注于频率以寻找传播的解释。她说，Moderna和辉瑞“疫苗”含有纳米脂质颗粒作为关键成分。这是一种从未用于人类的全新技术。“他们使用的是一种纳米技术，基本上就是小小的计算机碎片……纳米机器人或水凝胶”。“疫苗”内部是“这种科幻般的物质”，它抑制免疫检查点以进入细胞。我之前称之为“特洛伊木马”技术，它诱骗细胞为自我复制的合成材料打开一道网关，而在免疫系统被人为抑制的同时，身体毫无防备。Madej说，这种物质有多种用途，包括按需“投递载荷”的能力，以及将纳米“计算机碎片”用作体内生物传感器。“它实际上有能力从你的身体积累数据，比如你的呼吸、你的气息、思想、情绪，各种各样的事情。”

她说，该技术显然有能力通过Wi-Fi运行，并传输和接收能量、信息、频率或冲动。“想象一下，你体内有了这种新物质，它可以对周围的一切做出反应，5G、你的智能设备、你的手机。”人体内有某种完全外来的东西，从未大规模推出，而此时我们正看到5G进入学校和医院（加上马斯克卫星），她认为“疫苗”传播与此有关：“……如果这些人体内有这种东西……它可以像天线一样，实际上也向外传输。”合成物质产生自己的电压，因此可能产生这种效应。这与我自己的观点相符，即纳米接收器-发射器旨在将人们连接到



智能电网并切断接收器-发射器与扩展意识的连接。这可以解释法国能量治疗师的经历，即身体与“灵魂”在接种过“疫苗”的人中断开连接。体内自我复制的纳米机器人也会传输合成频率，未接种“疫苗”的人可通过密切接触接收到。Madej推测，也许是5G和其他辐射水平升高直接导致了症状，尽管有趣的是，她说未接种“疫苗”的患者在远离他们接触过的接种“疫苗”的人后出现了改善。必须记住，你可以用思想控制频率和能量，并可以有意识地用思想创建能量屏障或气泡，以防止有害频率渗透你的场域。美国儿科医生Larry Palevsky博士说，“疫苗”不是“疫苗”，也从未设计用于防范“病毒”感染。他称其为“大规模、精明的种族灭绝宣传”，因为他们不需要给每个人注射就能得到想要的结果。他说，注射剂的内容物能够将任何物质注入大脑、心脏、肺部、肾脏、肝脏、精子和女性生殖系统。“这是种族灭绝；这是大规模杀伤性武器。”与此同时，美国大学禁止未接种这种改变人生且可能致命的“疫苗”的学生入学。当这种大学法西斯主义的后果浮出水面时，集体诉讼必须随之而来。在书即将付印时，有报道称“疫苗”接种男性的精子受到生育影响，这与我一直所说的完全吻合，医院继续充斥着“疫苗”反应。另一个问题是，通过输血传播呢？英国国家医疗服务体系（NHS）已将献血限制从“新冠疫苗接种”后七天延长至即使只是手臂酸痛反应后的28天。

我在2020年春天就说，当时被大肆宣传的“新冠疫苗”将像流感疫苗一样每年持续接种。一年后，辉瑞首席执行官、令人发指的Albert Bourla说，人们在“完全接种”后12个月内“可能”需要“疫苗”的“加强剂量”，然后每年注射一次。“变异株将发挥关键作用”，他这样说以证实这一点。强生首席执行官Alex Gorsky也从他的“疫苗”灾难中抽出时间说，人们可能需要每年接种“新冠-19”疫苗。英国卫生大臣、变态的Matt Hancock说，额外的“加强剂”将在2021年秋季提供。这就是“疫苗护照”的陷阱。公众将不得不接受他们推出的每一种“疫苗”，包括针对假“变异株”的疫苗，否则护照将失效。在某些情况下，唯一的其他方式就是持续检测，而这种检测并不检测“病毒”，而且每次不断向你鼻腔深处推向大脑的拭子上有什么呢？

## “疫苗”改变行为

我在书中提到过，我相信我们会看到接种“疫苗”的人出现越来越多的行为变化，我已经从未接种“疫苗”的人那里听到此类评论，描述朋友、亲人和工作同事的行为变化。随着体内和脑内自我复制的合成材料和纳米颗粒扩散，这种情况只会增加。2016年《卫报》的一篇文章详细介绍了弗吉尼亚大学夏洛茨维尔分校的研究，该研究开发了一种控制与复杂动物行为相关的脑回路的新方法。该方法被称为“磁遗传学”，涉及对一种名为铁蛋白的蛋白质进行基因改造，这种蛋白质储存和释放铁，以创造一种磁化物质——“磁人”——它可以远距离激活特定的神经元群。这被宣称是对光遗传学和化学遗传学等其他大脑活动操纵方法的进步（邪教长期以来一直在开发大脑控制方法）。据说铁蛋白技术是非侵入性的，并且能够“快速且可逆地”激活神经元。换句话说，人类的思想和感知。文章说，早期的研究揭示了神经元蛋白质“可以通过热和机械压力激活，并可进行基因改造，使其对无线电波和磁场敏感，方法是将它们附着到一种名为铁蛋白的储铁蛋白，或无机顺磁性颗粒上”。对无线电波和磁场敏感？你是说像5G、6G和7G吗？我们说的是人类-AI智能电网蜂群思维。《卫报》文章说：

> ... 研究人员将磁人注射到自由活动小鼠的纹状体中，这是一个深层脑结构，包含参与奖励和动机的产生多巴胺的神经元，然后将动物放入一个分为磁化和非磁化区域的装置中。

表达磁人的小鼠在磁化区域停留的时间远比不表达磁人的小鼠长，因为蛋白质的激活导致表达该蛋白质的纹状体神经元释放多巴胺，因此小鼠发现待在那些区域很有奖励。这表明磁人可以远程控制大脑深处神经元的放电，并控制复杂行为。

不要犯错，这种基本方法将成为“新冠疫苗”鸡尾酒的一部分，并通过电磁场频率激活利用磁学来改变大脑功能。五角大楼正在使用铁蛋白开发一种“新冠疫苗”。磁学可以解释行为变化，以及我写作时互联网上出现的视频，展示磁铁如何粘附在“疫苗”注射部位的皮肤上。一旦人们接种这些“疫苗”，在大脑功能和疾病方面任何事情都成为可能，这些疾病将被归咎于“新冠-19”和“变异株”。磁场操纵还可以进一步解释，为什么未接种“疫苗”的人报告出现与他们接触的接种“疫苗”的人相同的症状，以及为什么当不与他们在一起时，这些症状据报会减少。有趣的是，“磁人”，一个“变种人”，是漫威漫画X-Men故事中的角色，拥有操纵磁场的能力，他相信变种人应该不惜一切代价反抗人类压迫者。该角色出生于德国一个犹太家庭，名叫Erik Lehnsherr。

## 邪教控制的法院

欧洲人权法院在捷克共和国关于儿童免疫的争议中裁定，法律强制接种疫苗可能在“民主社会中是必要的”，从而为整个大陆强制接种“新冠-19疫苗”打开了大门。17名法官决定，强制接种疫苗不违反人权法。乍一看，该判决如此颠倒，令人窒息。如果将疫苗注入体内不是一项人权，那什么才是人权？啊，但他们说的是人权法，这部法律专门为了应国家（邪教）的要求而删除所有人权。欧洲人权公约第8条涉及私人生活权。这里的关键词是“除外”：

> 公共机构不得干涉行使这项权利，除非该干涉符合法律，并且在民主社会中为维护国家安全、公共安全或国家经济福祉、预防混乱或犯罪、保护健康或道德，或保护他人的权利和自由所必需 [我加重语气]。

除非符合法律，否则不得干涉，这意味着除了欧盟政府应其要求决定你可以拥有的权利之外，没有“人权”。“在民主社会中必要”解释了判决中的这一表述，而“为维护国家安全、公共安全或国家经济福祉、预防混乱或犯罪、保护健康或道德，或保护他人的权利和自由”给了欧盟一个大开方便之门，可以践踏“人权”并将其向四面八方抛撒。司法部门不是对政府极端主义的制衡；它是强制执行极端主义的工具。当邪教最不希望看到的就是反对强制接种疫苗的决定时，这个判决几乎可笑地可预见。法官一次又一次地做出有利于他们所属体系的裁决。提交给他们的疫苗争议，一贯都会有利于代表国家观点的医生和当局，而国家拥有司法部门。哦，是的，甚至还有呼声要求在“阳性检测”后28天内停止在死亡证明上注明“新冠-19”，因为据说这种做法会让“疫苗”看起来不起作用。他们在嘲笑你。





疯狂、非人道以及即将发生之事的规模，在加勒比海岛屿圣文森特发生大规模火山爆发期间，那些未接种“Covid”疫苗的人被拒绝撤离时被凸显出来。载着居民前往另一岛屿避难的游轮只允许“已接种者”登船，其余的人被抛弃自生自灭。即使在这样的生死关头，我们也看到“Covid”剥夺了人们最基本的人性本能，而当你想到那些假“疫苗”制造商甚至声称他们的身体操控药剂无法阻止一种不存在的“病毒”的“感染”和“传播”时，这种疯狂就更加极端了。圣文森特总理拉尔夫·贡萨尔维斯说：“首席医疗官将识别出已经接种疫苗的人，以便我们能让他们上船。”再次注意首席医疗官的权力，他像英国的惠蒂一样，将向世界卫生组织负责。这就是邪教网络结构，它已经凌驾于“遵循科学”的政客之上，这意味着要听从世卫组织控制的“医疗官员”和“科学顾问”告诉他们的做法。贡萨尔维斯甚至说，那些在下令后才接种疫苗以便能登船的居民，仍会因可能的副作用（如“头晕脑胀”）而被拒绝入境。好消息是，如果他们头晕得足够厉害，就有资格当圣文森特总理了。

## 微芯片化的自由

欧洲的判决将在某个时间点被用来证明强制实施“Covid”DNA操纵程序的举措。全球区块链商业委员会首席执行官桑德拉·罗在世界经济论坛的一个活动上表示，她希望“疫苗护照”能帮助“推动全球数字身份方案的强制同意和标准化”：“我希望，出于对某种疫苗护照的渴望和全球需求——以便人们能够重新旅行和工作——[它]将推动强制同意、标准化，坦率地说，全世界的合作。”这位女士要么不太聪明，要么彻底撒谎，才会使用“强制同意”这个词。如果你是被迫的，你就不是“同意”——你是屈服。她描述的正是这个计划从一开始就一直在做的事：强制给每个人植入数字身份，没有它他们就无法正常生活。“疫苗护照”正在敞开大门，还远未达到最终目标。数字身份将允许在你在网络空间所做的一切中对你进行追踪，这正是邪教控制的中国用来强制执行其全面控制的社会信用系统所使用的相同技术。最终的“护照”计划是一个微芯片，我的书籍近30年来一直在警告这一点。那些为邪教控制的国防高级研究计划署（DARPA）工作的五角大楼好心人声称，在2021年4月，他们开发出了一种植入皮肤下的微芯片，可在爆发之前检测“无症状Covid-19感染”，以及一种“革命性过滤器”，当连接到透析机时可以从血液中清除“病毒”。唯一的问题是，“病毒”并不存在，而无症状者传播“病毒”是令人脑麻木的胡说八道。当然，这不是为了让人们出于非常不同的原因而被植入微芯片的诡计。DARPA还表示，它正在研发一种针对“病毒”及其所有“变种”的一站式“疫苗”。地球上最邪恶的组织之一正在做这件事？那就接受它吧。这些人疯了，因为附身于他们的湿基科（Wetiko）是疯的。

## 世界经济法西斯主义（WEF）

世界经济论坛通过其众多活动上的声明向你透露了计划。邪教控制的法西斯YouTube首席执行官苏珊·沃伊西基在2021年WEF全球技术治理峰会（看看这个名字）上发言，40个政府和150家公司与会，以确保“负责任地设计和部署新兴技术”。奥威尔式的翻译：“确保长期计划的技术的设计和部署将推进邪教的控制和审查议程。”自由的破坏者、即将受到纽伦堡审判的沃伊西基表示支持像她这样的科技平台审查那些“技术上合法但可能有害”的内容。谁来决定什么是“有害”？她说了算，他们也说了算。“有害”将是邪教不希望人们看到的任何东西，而英国政府提出的一项法案将基于“危害”审查内容，无论信息是否公正、合法且可证明为真。尤其是当它公正、合法且可证明为真时。沃伊西基呼吁成立一个全球联盟，通过自动化审查来强制执行内容审核标准。这是一个如此自我欺骗的女人和超级审查者，以至于她厚颜无耻地接受了一个“言论自由”奖——沃伊西基——在由她自己的YouTube赞助的活动上。他们毫无羞耻感，也没有自我意识。

当YouTube纯粹基于医学和科学观点是否支持或反对邪教“Covid”叙事来审查它们时，你就知道“Covid”是个骗局，而沃伊西基是邪教的特工。佛罗里达州州长罗恩·德桑蒂斯召集了一个专家小组，包括哈佛大学、牛津大学和斯坦福大学的四位医学教授，他们反对强迫儿童和已接种疫苗的人戴口罩。他们还表示，没有证据表明封锁减少了“Covid-19”的传播或死亡率。邪教控制的沃伊西基和她的YouTube删除了该小组视频，“因为其中包含与地方和全球卫生当局关于口罩防止Covid-19传播的有效性的共识相矛盾的内容”。这个“共识”指的是邪教告诉世界卫生组织要说什么，而世卫组织告诉“地方卫生当局”要做什么。沃伊西基当然知道这一点。小组成员指出，对科学辩论的审查导致了许多原因造成的死亡，但沃伊西基毫不在乎。她不敢违抗被告知的事情，而且作为人类的耻辱，她也不想这样做。英国政府正试图通过一项法西斯的“在线安全法案”，专门针对未经审查的视频和社交媒体平台，通过巨额罚款和其他手段迫使它们审查“合法但有害”的内容，就像邪教控制的Facebook、Twitter、Google和YouTube一样。什么是“合法但有害”将由法西斯的布莱尔创建的Ofcom来决定。

世界经济论坛的另一执念是对金融系统的网络攻击，这显然是邪教计划要拿下每个人的银行账户——除了他们自己的。那些认为自己有足够的钱让邪教议程与自己无关的人，如果继续无视摆在他们面前的事情，将会迎来一个大教训。由盖茨资助、由克劳斯·施瓦布领衔的世界经济论坛宣布，它将与俄罗斯政府和全球银行进行一次名为“网络多边2021”的此类攻击“模拟”。他们模拟的事情——就像“Covid”事件201一样——他们计划煽动。世界经济论坛与邪教控制的卡内基国际和平基金会合作开展名为“WEF-卡内基网络政策倡议”的项目，旨在将华尔街银行、“监管机构”（我喜欢这个说法）和情报机构合并，以“防止”（安排并允许）一次会使全球金融系统崩溃的网络攻击，这正是控制世界经济论坛和卡内基运作的人们长期计划的。卡内基国际和平基金会向第一世界发出了一项指示



警告美国总统伍德罗·威尔逊，不要让战争在社会发生不可逆转的转变之前结束。

## 武汉实验室转移视线

当我接近尾声时，邪教控制的当局和卖媒体正在系统性地推广“病毒是从武汉实验室泄漏的”叙事。有两个版本——是意外泄漏，也是故意泄漏。两者都是胡说。从未被证明存在的“病毒”的感知存在，对于兜售实际上存在一种需要应对的传染性病原体的印象至关重要，并允许无限潜力地用不存在的“病毒”的“变异体”来恐吓民众。写作时的当局支持“意外”说法，而另类媒体则在推广“故意”说法。有线电视新闻主持人塔克·卡尔森，他曾质疑封锁和“疫苗”强制接种的某些方面，已经相信了武汉实验室的故事。“现在每个人都同意”他说。嗯，我不同意，许多其他人也不同意，问题是为什么系统及其媒体突然“同意”了？当媒体作为一个整体与一个叙事一致行动时，那总是谎言——目睹“新冠”时代小时不断的谎言。这个邪教拥有的组合，曾像机关枪一样喷射谎言，怎么会突然“同意”说出真话？？

大量另类媒体正在购买这个谎言，因为它符合阴谋叙事，但这是错误的阴谋。真正的阴谋是不存在病毒，而这是邪教拼命想要隐瞒的。认为“病毒”是意外泄漏的想法是荒谬的，因为整个“新冠”骗局显然早有计划，并按照洛克菲勒文件和“201事件”如此迅速地上演。所以他们花几十年时间详细准备了一切，然后坐在那里绞尽脑汁等待生物实验室的“意外”泄漏？什么？？这太疯狂了。然后还有“故意”的说法。你想传播一种“致命病毒”并隐瞒你所做的事实，然后你把它释放在中国最高等级生物实验室附近的街道上？我再说一遍——什么？？

你会把它远离那个实验室释放，以防止任何关联被建立。但是，不，我们会在一个肯定会建立关联的地方释放它。如果你有真正的“病毒”，为什么还需要骗取“病例”和“死亡”并付钱给医院来诊断“新冠-19”？另类媒体的某些部分在相信这个垃圾什么意思？当最初的宣传后恢复正常生活的速度如此之快时，武汉所有由“致命病原体”造成的大规模死亡在哪里？为什么“致命病原体”现在没有在整个中国传播，街道上遍地尸体？再次，我们有告诉他们想听的话，他们很可能就会相信它的技巧。另类媒体有它的“阴谋”，而与卡尔森一起，这符合他多年来“中国是危险”的叙事。中国作为全球邪教运营中心是一种危险，但不是出于这个原因。武汉实验室的故事也有可能引发与中国的冲突，而计划在某个阶段是与西方引发问题-反应-解决对抗。质疑一切——一切——尤其是当媒体同意一个共同的党派路线时。

## 第三波……第四波……第五波……

当本书进入制作阶段时，世界正在为更多封锁和一个由捏造的“变异体”支持的“第三波”做准备，这些变异体在公开声明和计算机程序中不断增加，但在现实中并非如此。印度在“新冠”宣传运动中成为了新的意大利，我们没有被告知要害怕新的“印度毒株”。不知何故，我无法让自己这样做。一份为英国政府制作的题为《进一步模型化解除限制的摘要——路线图第二步》的文件宣称第三波是不可避免的（当然，当它在剧本中时），并且这将是儿童和那些拒绝接种健康破坏性假“新冠疫苗”的人的错。涉及的计算机模型之一来自邪教拥有的帝国学院，另一个来自沃里克大学，我连在日历工厂里告诉日期都不会信任它。文件指出，两种模型都假设“新冠疫苗”的极高接种率，并且不考虑“变异体”。文件指出：“反弹是由于一些人（主要是儿童）不符合接种资格；其他人选择不接种疫苗；还有其他人接种了疫苗但没有得到完美保护。”这种虚伪令人震惊。好吧，责怪那些有头脑不愿接种DNA改造疫苗的人，并对儿童施加更大压力让他们接种，因为“试验”正在涉及年龄小至六个月的儿童，而他们的父母给疯狂抹黑了名声。对年轻人施加巨大压力让他们接种假“疫苗”，儿童年龄同意限制在全球范围内被系统性地降低，以防止父母介入。关于该文件最非凡之处在于其声称“第三波”将由“住院和死亡的反弹……由接种两剂疫苗的人主导，分别占波峰的60-70%”所驱动。“第三波”的预测高峰暗示每天300人死亡，其中250人是完全接种“疫苗”的人。顺从者还需要被告知多少谎言才能看到显而易见的事情？那些为了“保护自己”而接种疫苗的人预计将是大多数生病和死亡的人？那么“疫苗”里有什么？文件继续说道：

夏季低流行率之后，接下来的秋冬季可能会出现发病率的大幅增加。夏末的低流行率不应被视为SARS-CoV-2已经退缩或人口具有足够高水平的免疫力以防止另一波的迹象。

他们在告诉你剧本，而许多英国人相信“新冠”限制将在2021年夏季结束，政府却在准备让它们持续下去。当局正在为“新冠治安官”颁发合同来执行限制，合同从2021年7月开始，持续到2022年1月31日，政府还在招标“媒体采购服务”以确保价值高达3.2亿英镑的“新冠-19活动”媒体宣传时段，合同直到2022年3月才结束。据报道，接收者——通过一系列其他壳公司——是美国媒体营销巨头奥姆尼康集团公司。对于“新冠”来说金钱不是问题，而英国所有其他治疗（包括危及生命的疾病）的等待名单已超过450万人。与此同时，邪教正在寻求控制所有官方“调查”，以阻止揭露实际发生了什么以及为什么。绝不能允许——我们需要在每个国家举办纽伦堡陪审团审判。掩盖真相再明显不过了，即任命极端犹太复国主义教授菲利普·泽利科来监督二十多名美国病毒学家、公共卫生官员、临床医生、前政府官员和四个美国“慈善基金会”以“吸取教训”来自“新冠”灾难。人员将是那些创造并延续“新冠”谎言的人，而泽利科是9/11委员会的前执行主任，他确保那些袭击的真相永远不会公布，并撰写了一份报告，这份报告必定是有史以来最虚伪和操纵性的文件之一——参见《触发器》以详细揭露几乎难以想象的9/11故事，其中萨巴蒂安人可以在每个层级找到。

## 不再被动

人们越来越多地挑战当局，有惊人的数量的人走上伦敦街头，远远超出了“口罩党”阻止他们的能力。相反，“口罩党”选择远离大群人群的场景来针对、恐吓，并试图营造“暴力抗议者”的印象。这样的一个事件发生在伦敦海德公园。数十万人走上街头抗议“新冠”法西斯主义，被邪教拥有的BBC和大部分其他主流媒体忽视，但他们乐于报道警察在与“抗议者冲突”中受伤。事实是，一群人在一次游行结束时聚集在海德公园，当时大多数人已经回家，他们正和平地听着音乐和聊天度过美好时光。那些无法应对完整游行人群的“口罩党”随后拿着警棍冲了进去，却得到了他们意料之外的结果。人群没有只是忍受这种犯罪暴行，而是利用人数优势将“口罩党”推出了



公园。最终，尿布们转身跑了。不幸的是，人群中有两三个白痴扔饮料罐击中了两名警官，这给了媒体和政府他们想要的形象，以诋毁那 99.9999% 的和平人士。白痴们径直走进了陷阱，我们必须时刻警惕当局用来诋毁其目标的潜在挑衅者。

人群的这种反应——扔罐子的人除外——必须是一个转折点，当公众不再袖手旁观，目睹无辜者被面部尿布逮捕和残酷攻击时。这并不意味着要暴力，那是我们最不需要的。我们将把暴力留给面部尿布和政府。但这确实意味着，当面部尿布对和平人士使用暴力时，应运用人数优势阻止他们，并进行公民逮捕或因扰乱治安而进行的普通法逮捕。面对法西斯主义被动的时代已经结束。

我们是多数，他们是少数，我们需要让这一点发挥作用，在不再剩下任何自由，我们的子孙后代面临持续的法西斯噩梦之前。

来吧，人们——是时候了。

## 最后一个想法 ...

> 爱的力量
> 来自上方的力量
> 清洁我的灵魂
> 火焰燃烧欲望
> 爱如火舌
> 净化灵魂
> 让爱成为你的目标

我会保护你免受兜帽之爪的伤害
让吸血鬼远离你的门
当形势危急时我会在身边
带着我不灭的、不顾死亡的
对你的爱

嫉妒会自食其果
让自己变得美丽
闪耀的爱，鲜花
还有珍珠和漂亮女孩
爱就像一种能量
在我内部涌动涌动

这次我们升华
恋人交缠，神圣，神圣，
爱是危险，爱是快乐
爱是纯粹——唯一的珍宝

我深深爱上你
净化灵魂
让爱成为你的目标

爱的力量
来自上方的力量
清洁我的灵魂
爱的力量
来自上方的力量
一只直冲云霄的鸽子

> 火焰燃烧欲望
> 爱如火舌
> 净化灵魂
> 让爱成为你的目标

## 好莱坞弗兰基

## 附录

### 关于病毒分离的 Cowan-Kaufman-Morell 声明 [SOVI]

*隔离：隔离的动作；被隔离或单独存在的事实或状况；与其他事物或人分离；孤独*
《牛津英语词典》

关于 SARS-CoV-2 病毒是否曾被分离或纯化的争论仍在继续。然而，使用上述定义、常识、逻辑定律和科学要求，任何不偏不倚的人都必须得出结论：SARS-CoV-2 病毒从未被分离或纯化。因此，无法找到病毒存在的任何确认。这一事实的逻辑、常识和科学后果是：

- 无法了解未被证明存在的事物的结构和组成，包括任何假设的刺突蛋白或其他蛋白质的存在、结构和功能；
- 无法了解从未被发现的事物的遗传序列；
- 无法了解未被证明存在的事物的“变异株”；
- 无法证明 SARS-CoV-2 会引起一种称为 Covid-19 的疾病。

尽可能简洁地说，以下是分离、表征和证明新病毒的正确方法。首先，从许多人（例如 500 人）那里采集样本（血液、痰液、分泌物），这些人的症状足够独特和特异，足以表征一种疾病。在不将这些样本与任何也含有遗传物质的组织或产品混合的情况下，病毒学家将标本浸渍、过滤和超速离心，即纯化标本。这种常见的病毒学技术，在每个病毒学实验室中已进行数十年，用于分离噬菌体¹和所谓的巨型病毒，然后允许病毒学家通过电子显微镜展示数千个大小和形状相同的颗粒。这些颗粒就是分离和纯化的病毒。

然后，通过物理和/或显微技术检查这些相同颗粒的均匀性。一旦确定纯度，颗粒可以进一步表征。这将包括检查颗粒的结构、形态和化学成分。接下来，通过直接从纯化颗粒中提取遗传物质，并使用已存在数十年的遗传测序技术（如桑格测序）来表征其遗传组成。然后进行分析，以确认这些均匀颗粒是外源性（外部）起源，正如病毒所概念化的那样，而不是死亡和垂死组织的正常分解产物。²（截至 2020 年 5 月，我们知道病毒学家无法确定他们看到的颗粒是病毒，还是死亡和垂死组织的正常分解产物。）³

1 来自肯尼亚卤碱湖 Elmenteita 的噬菌体分离、表征与分析 / Julia Khayeli Akhwale 等人，PLOS One，发表于 2019 年 4 月 25 日。https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0215734 – 访问日期 2/15/21

2 “源自凋亡细胞的胞外囊泡：死亡与再生之间的基本联系”，Maojiao Li 等人，细胞与发育生物学前沿，2020 年 10 月 2 日。https://www.frontiersin.org/articles/10.3389/fcell.2020.573511/full – 访问日期 2/15/21

如果我们走到这一步，那么我们就已经完全分离、表征并对外源性病毒颗粒进行了遗传测序。然而，我们仍需证明它与疾病存在因果关系。这是通过让一组健康受试者（通常使用动物）以被认为是疾病传播方式的方式接触这种分离纯化的病毒来完成的。如果动物患上相同的疾病，经临床和尸检结果确认，那么现在已经证明病毒确实会引起疾病。这证明了传染性因子的感染性和传播性。

SARS-CoV-2 病毒从未尝试过这些步骤中的任何一步，也没有对任何所谓的致病病毒成功完成过所有这些步骤。我们的研究表明，医学文献中不存在展示这些步骤的单一研究。

相反，自 1954 年以来，病毒学家一直从相对较少的人（通常少于十人）那里采集未纯化的样本，这些人患有类似疾病。然后他们对该样本进行最小程度的处理，并将这种未纯化的样本接种到通常含有四到六种其他材料的组织培养物中——所有这些材料都含有与所谓“病毒”相同的遗传物质。组织培养物被饿死和中毒，自然分解成许多类型的颗粒，其中一些含有遗传物质。违背一切常识、逻辑、英语用法和科学诚信，这一过程被称为“病毒分离”。这种含有许多来源的遗传物质片段的混合物随后被进行遗传分析，然后在计算机模拟过程中创建所谓病毒的所谓序列，即所谓的计算机模拟基因组。在任何时候，都没有通过电子显微镜确认实际病毒。在任何时候，都没有从实际病毒中提取和测序基因组。这是科学欺诈。

观察到未纯化的标本——与有毒抗生素、牛胎组织、羊水和其他组织一起接种到组织培养物中——会破坏其接种的肾组织，被作为病毒存在和致病性的证据。这是科学欺诈。

从今往后，当任何人给你一份暗示 SARS-CoV-2 病毒已被分离的论文时，请检查方法部分。如果研究人员使用了 Vero 细胞或任何其他培养方法，你就知道他们的过程不是分离。你将听到以下借口，解释为什么没有进行实际分离：

- 1. 患者样本中发现的病毒颗粒不足以进行分析。
- 2. 病毒是细胞内寄生虫；无法以这种方式在细胞外找到它们。

如果第 1 点正确，我们无法在病人的痰中找到病毒，那么我们凭什么证据认为病毒危险甚至致命？如果第 2 点正确，那么病毒如何在人与人之间传播？我们被告知它从细胞中出来感染他人。那么为什么无法找到它？

最后，质疑这些病毒学技术和结论并非某种分散注意力或引起分歧的问题。揭示这一真相对于阻止人类正在面临的这场可怕欺诈至关重要。因为，正如我们现在所知，如果病毒从未被分离、测序或证明会引起疾病，如果病毒是虚构的，那么我们为什么要戴口罩、保持社交距离，并把整个世界关进监狱？

最后，如果致病病毒不存在，那么那些被错误地称为“疫苗”的注射装置中注入的是什么，它们的目的是什么？这个科学问题是我们这个时代最紧迫、最相关的问题。





我们是正确的。SARS-CoV-2 病毒不存在。

- 萨莉·法隆·莫雷尔，MA
- 托马斯·考恩博士，MD
- 安德鲁·考夫曼博士，MD

## 参考书目

阿林斯基，索尔：《激进分子法则》（Vintage，1989）

安特尔曼，马文拉比：《消除鸦片》（Zahavia，1974）

巴斯塔迪，乔：《气候编年史》（Relentless Thunder Press，2018）

考恩，汤姆：《人类之心，宇宙之心》（Selena Green Publishing，2016）

考恩，汤姆，和法隆·莫雷尔，萨莉：《传染病神话》（Skyhorse Publishing，2020）

福布斯，杰克·D：《哥伦布与其他食人族——剥削、帝国主义和恐怖主义的湿基科之症》（Seven Stories Press，2008 年 – 初版于 1979 年）

盖茨，比尔：《如何避免气候灾难：我们拥有的解决方案和需要的突破》（Allen Lane，2021）

哈胥黎，奥尔德斯：《美丽新世界》（Chatto & Windus，1932）

克奈因，克劳斯博士，和恩格尔布雷希特，托尔斯滕：《病毒狂热》（emu-Verlag，拉恩施泰因，2020）

萨扎，罗伯特，和伯曼，鲍勃：《生物中心论》（BenBella Books，2010）

拉什，约翰·兰姆：《不以他的形象》（Chase Green Publishing，2006）

莱斯特，多恩，和帕克，大卫：《真正让你生病的原因——你关于疾病的所有认知都是错的》（Independently Published，2019）

莱维，保罗：《驱散湿基科，打破邪恶的咒语》（North Atlantic Books，2013）

马克思，卡尔：《没有犹太人的世界》（Philosophical Library，初版，1959）

穆利斯，凯瑞：《在雷区裸舞》（Bloomsbury，1999）

奥布莱恩，凯西：《美国的催眠塑造》（Reality Marketing，1995）

舒勒姆，格肖恩：《犹太教中的弥赛亚观念》（Schocken Books，1994）

施瓦布，克劳斯，和戴维斯，尼古拉斯：《塑造第四次工业革命的未来：构建更美好世界的指南》（Penguin Books，2018）

施瓦布，克劳斯：《大重置》（Agentsur Schweiz，2020）

桑斯坦，卡斯，和塞勒，理查德：《助推：关于健康、财富和幸福的决策改进》（Penguin，2009）

斯旺，香娜：《倒计时：我们的现代世界如何威胁精子数量、改变男女生殖发育并危及人类未来》（Scribner，2021）

特格马克，马克斯：《我们的数学宇宙：我对终极实在本质的探索》（Penguin，2015）

维利科夫斯基，伊曼纽尔：《世界相撞》（Paradigma，2009）

威尔顿，罗伯特：《罗马诺夫王朝的最后日子》（Blurb，2018 年，初版于 1920 年）

## 索引

### A

- **虐待关系**
  - 自我责备，被视为受虐者 ref1
  - 儿童 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
  - 阴谋论 ref1
  - 家庭暴力 ref1, ref2
  - 经济虐待和依赖 ref1
  - 隔离 ref1
  - 肉体虐待 ref1
  - 心理虐待 ref1
  - 虐待迹象 ref1

- **成瘾**
  - 酗酒 ref1
  - 频率 ref1
  - 药物滥用 ref1, ref2
  - 技术 ref1, ref2, ref3

- **阿德尔森，谢尔顿 ref1, ref2, ref3**

- **21号议程/2030年议程（联合国）ref1, ref2, ref3, ref4**

- **艾滋病/艾滋病病毒 ref1**
  - 艾滋病病毒与艾滋病之间的因果关系 ref1, ref2
  - 逆转录病毒 ref1
  - 检测 ref1, ref2
  - 作为 Covid-19 的试运行 ref1, ref2

- **外星人/地外生物 ref1, ref2**

- **铝 ref1**

- **亚马逊 ref1, ref2, ref3**

- **扩增循环 ref1, ref2**

- **过敏性休克 ref1, ref2, ref3, ref4**

- **动物 ref1, ref2, ref3**

- **抗体 ref1, ref2, ref3, ref4, ref5**

- **安提法 ref1, ref2, ref3, ref4**

- **抗原 ref1, ref2**

- **反犹主义 ref1, ref2, ref3**

- **众神 ref1, ref2**
  - 意识 ref1, ref2, ref3
  - 能量 ref1, ref2, ref3
  - 恩诺厄 ref1
  - 基因操纵 ref1, ref2
  - 颠倒 ref1, ref2, ref3
  - 封锁 ref1
  - 金钱 ref1
  - 辐射 ref1
  - 宗教 ref1, ref2
  - 技术 ref1, ref2, ref3
  - 湿基科因子 ref1, ref2, ref3, ref4

- **人工智能（AI）ref1**

- **由机器人组成的军队 ref1, ref2**
  - 人类 2.0 ref1, ref2
  - 互联网 ref1
  - MHRA ref1
  - 莫根隆纤维 ref1, ref2
  - 智能电网 ref1
  - 湿基科因子 ref1

- **无症状，作为 Covid-19 ref1, ref2, ref3**

- **航空业 ref1**

### 银行业、金融和货币 ref1, ref2, ref3

- 2008 年危机 ref1, ref2
- 繁荣与萧条 ref1
- 无现金数字货币系统 ref1
- 中央银行 ref1
- 信贷 ref1
- 数字货币 ref1
- 部分准备金贷款 ref1
- 大重置 ref1
- 保障收入 ref1, ref2, ref3
- 人类 2.0 ref1
- 收入，毁灭性打击 ref1, ref2
- 利息 ref1
- 百分之一 ref1, ref2
- 诈骗 ref1

### 英国广播公司（BBC）ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8

### 贝克尔-菲尔普斯，莱斯利 ref1

### 行为洞察团队（BIT）（助推小组）ref1, ref2, ref3

### 行为科学家和心理学家的建议 ref1, ref2

### 贝佐斯，杰夫 ref1, ref2, ref3, ref4

### 拜登，亨特 ref1

### 拜登，乔 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12, ref13, ref14, ref15, ref16, ref17

### 大制药业

- 胆固醇 ref1
- 卫生专业人员 ref1, ref2
- 在美国免受起诉 ref1
- 疫苗 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- 湿基科因子 ref1, ref2
- 世界卫生组织（WHO）ref1, ref2, ref3

### 比尔和梅琳达·盖茨基金会 ref1, ref2, ref3, ref4, ref5, ref6, ref7

- 亿万富翁 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11
- 禽流感（H5N1）ref1
- 黑人的命也是命（BLM）ref1, ref2, ref3, ref4, ref5
- 布莱尔，托尼 ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 布林，谢尔盖 ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 大英帝国 ref1
- 布什，乔治·H·W. ref1, ref2
- 布什，乔治·W. ref1, ref2, ref3, ref4
- 伯德，罗伯特 ref1

### C

- 加拿大
- 全球邪教 ref1
- 仇恨言论 ref1
- 拘禁 ref1
- 口罩 ref1
- 老年人 ref1
- SARS-COV-2 ref1
- 卫星 ref1
- 疫苗 ref1
- 可穿戴技术 ref1
- 国会山骚乱 ref1, ref2
- 挑衅者 ref1
- 安提法 ref1
- 黑人的命也是命（BLM）ref1, ref2
- QAnon ref1
- 安全措施，缺乏 ref1, ref2, ref3
- 二氧化碳 ref1, ref2
- 养老院，死亡病例 ref1, ref2
- 无现金数字货币系统 ref1
- 审查 ref1, ref2, ref3, ref4, ref5
- 事实核查者 ref1
- 口罩 ref1
- 媒体 ref1, ref2
- 私人消息 ref1
- 社交媒体 ref1, ref2, ref3, ref4, ref5, ref6
- 跨性别者 ref1
- 疫苗 ref1, ref2, ref3
- 醒世政治正确 ref1
- 疾病控制与预防中心（CDC）（美国）ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12, ref13
- 集中化 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- 脉轮 ref1
- 变革推动者 ref1, ref2, ref3
- 化学尾迹 ref1, ref2, ref3
- 首席医疗官和科学顾问 ref1, ref2, ref3, ref4, ref5, ref6
- 儿童 另见年轻人
  - 虐待 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
  - 被收容 ref1, ref2, ref3
  - 教育 ref1, ref2, ref3, ref4
  - 能量 ref1
  - 家庭法院 ref1
  - 洗手液 ref1
  - 人祭 ref1
  - 封锁 ref1, ref2, ref3
  - 口罩 ref1, ref2, ref3, ref4, ref5
  - 心理健康 ref1
  - 老年人 ref1
  - 父母，替代 ref1, ref2
  - Psyop（心理行动），作为 Covid-19 ref1, ref2
  - 重新框架 ref1
  - 智能手机成瘾 ref1
  - 社交距离和隔离 ref1
  - 社交媒体 ref1
  - 跨性别者 ref1, ref2
  - 美国 ref1
  - 疫苗 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
  - 湿基科因子 ref1

### 中国 ref1, ref2, ref3, ref4

- 肛拭子检测 ref1

### 中国革命 ref1, ref2, ref3

- 数字货币 ref1
- 全球邪教 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- 保障收入 ref1
- 伦敦帝国学院 ref1
- 以色列 ref1
- 封锁 ref1, ref2
- 男性危机 ref1
- 口罩 ref1
- 媒体 ref1
- 病毒在中国的起源 ref1, ref2, ref3, ref4, ref5
- 引起呼吸道疾病的污染 ref1
- 萨巴泰派 ref1, ref2
- 智能电网 ref1, ref2
- 社会信用体系 ref1
- 检测 ref1, ref2
- 美国 ref1, ref2
- 疫苗 ref1, ref2
- 湿基科因子 ref1
- 湿市场阴谋论 ref1
- 武汉 ref1, ref2, ref3, ref4, ref5, ref6, ref7

### 胆固醇 ref1, ref2

### 基督教 ref1, ref2, ref3, ref4, ref5

- 批评 ref1
- 十字架，颠倒的 ref1





- 纳格哈马迪文献 ref1, ref2, ref3
- 罗马天主教会 ref1, ref2
- 萨巴蒂安派 ref1, ref2
- 撒旦 ref1, ref2, ref3, ref4
- 觉醒主义 ref1
- **阶级** ref1, ref2
- **气候变化骗局** ref1, ref2, ref3, ref4, ref5
  - 21号议程/2030号议程 ref1, ref2, ref3
  - 二氧化碳 ref1, ref2
  - 罗马俱乐部 ref1, ref2, ref3, ref4, ref5
  - 恐惧 ref1
  - 资金 ref1
  - 全球邪教 ref1
  - 绿色新政 ref1
  - 绿党 ref1
  - 倒置 ref1
  - 感知，控制 ref1
  - PICC ref1
  - 重新框架 ref1
  - 温度，升高 ref1
  - 联合国 ref1, ref2
  - 维基百科 ref1
  - 觉醒主义 ref1, ref2
- **比尔·克林顿** ref1, ref2, ref3, ref4, ref5, ref6
- **希拉里·克林顿** ref1, ref2, ref3
- **云端** ref1, ref2, ref3, ref4, ref5, ref6, ref7
- **罗马俱乐部和气候变化骗局** ref1, ref2, ref3, ref4, ref5
- **认知疗法** ref1
- **罗伊·科恩** ref1
- **普通法** ref1
  - 海事法 ref1
  - 逮捕 ref1, ref2
  - 合同法，成文法视为 ref1
  - 公司实体，人视为 ref1
  - 法律术语 ref1
  - 海洋法 ref1
  - 成文法 ref1
- **共同目标领导力计划** ref1, ref2
- 共产主义 ref1, ref2
- 共病 ref1
- **计算机生成病毒，**
  - Covid-19 视为 ref1, ref2, ref3
- **计算机模型** ref1, ref2, ref3, ref4, ref5
- **连接** ref1, ref2, ref3, ref4
- **意识** ref1, ref2, ref3, ref4
  - 众主 ref1, ref2, ref3
  - 扩展 ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 经验 ref1
  - 心脏 ref1
  - 无限 ref1, ref2
  - 宗教 ref1, ref2
  - 自我认同 ref1
  - 模拟论 ref1
  - 疫苗 ref1
  - 湿基科因子 ref1, ref2
- **阴谋论者** ref1, ref2, ref3, ref4, ref5
- **矛盾规则** ref1
- 凝结迹 ref1
- **Corman-Drosten 测试** ref1, ref2, ref3, ref4
- **反模仿** ref1, ref2, ref3
- **Covid-19 疫苗** *参见* 疫苗
- **新冠白痴** ref1, ref2
- **汤姆·科恩** ref1, ref2, ref3, ref4
- **反人类罪** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- 网络行动 ref1
- 网络战 ref1

## D

- DARPA（国防高级研究计划署）ref1
- 死亡
  - 疗养院 ref1
  - 证明 ref1, ref2, ref3, ref4
  - 死亡率 ref1
  - 尸检/解剖 ref1
  - 记录 ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 疫苗 ref1, ref2, ref3, ref4, ref5
- 欺骗
  - 欺骗金字塔 ref1, ref2
  - 欺骗序列 ref1
- 解码 ref1, ref2, ref3
- 去人性化 ref1, ref2, ref3
- 德尔菲技术 ref1
- 民主 ref1
- 依赖 ref1, ref2, ref3, ref4, ref5
- 笛卡尔，勒内 ref1
- DNA
  - 数字 ref1
  - 疫苗 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
- DNR（不复苏）
  - 指令 ref1
- 家庭暴力 ref1, ref2
- Covid-19 降级 ref1
- 克里斯蒂安·德罗斯特 ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 彼得·杜斯伯格 ref1, ref2

## **E**

- 经济虐待 ref1
- 约翰·埃德蒙兹 ref1, ref2
- 教育 ref1, ref2, ref3, ref4
- 电磁频谱 ref1, ref2
- 约翰·恩德斯 ref1
- 能量
  - 众主 ref1, ref2, ref3
  - 儿童和年轻人 ref1
  - 意识 ref1
  - 解码 ref1
  - 频率 ref1, ref2, ref3, ref4
  - 心脏 ref1
  - 人体能量场 ref1
  - 来源，人类作为一种能量 ref1, ref2
  - 疫苗 ref1
  - 病毒 ref1
- 恩诺伊亚 ref1
- 杰弗里·爱泼斯坦 ref1, ref2
- 永恒的 'T' ref1, ref2
- 环氧乙烷 ref1
- 欧盟 ref1, ref2, ref3, ref4
- 事件 ref1 和 比尔·盖茨 ref2
- 外泌体，Covid-19 作为被称为自然防御机制 ref1
- 经验 ref1, ref2
- 灭绝反抗 ref1, ref2

## **F**

- Facebook
  - 上瘾 ref1, 448–50
  - 众主 ref1
  - 审查 ref1, ref2, ref3
  - 仇恨言论 ref1
  - 垄断，作为 ref1
  - 私人消息，审查 ref1
  - 萨巴蒂安派 ref1
  - 美国选举舞弊 ref1
  - 疫苗 ref1
  - 湿基科因子 ref1
- **事实核查者** ref1
- **安东尼·福奇** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12
- **恐惧** ref1, ref2, ref3, ref4
  - 气候变化 ref1
  - 计算机模型 ref1
  - 阴谋论 ref1
  - 空医院 ref1
  - 意大利 ref1, ref2, ref3
  - 封锁 ref1, ref2, ref3, ref4
  - 口罩 ref1, ref2
  - 媒体 ref1, ref2
  - 医护人员 ref1
  - 心理战（心理行动），Covid 作为一种 ref1
  - 湿基科因子 ref1, ref2
- **女性不孕** ref1
- **费米悖论** ref1
- **尼尔·弗格森** ref1, ref2, ref3, ref4, ref5, ref6, ref7
- **生育率，下降** ref1
- **场** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- **金融 参见 银行业，金融和货币**
- **五感** ref1, ref2
  - 众主 ref1, ref2, ref3
  - 审查 ref1
  - 意识，扩展 ref1, ref2, ref3, ref4, ref5, ref6
  - 解码 ref1
  - 教育 ref1, ref2
  - 场 ref1, ref2
  - 上帝，拟人化 ref1
  - 无限 ref1, ref2
  - 媒体 ref1
  - 超自然 ref1
  - 感知编程 ref1, ref2
  - 幻影自我 ref1
  - 肺炎不是 诺斯，使用 ref1
  - 轮回 ref1
  - 自我认同 ref1
  - 湿基科因子 ref1, ref2, ref3, ref4, ref5, ref6
- 5G ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- 乔治·弗洛伊德和抗议，杀害 ref1
- 流感，重新标记 ref1, ref2, ref3
- 食物和水，控制 ref1, ref2
- 共济会 ref1, ref2, ref3, ref4, ref5, ref6
- 罗斯玛丽·弗赖 ref1

### 频率

- 上瘾 ref1
- 众主 ref1, ref2, ref3
- 意识 ref1
- 唱诵和咒语 ref1
- 意识 ref1
- 解码 ref1, ref2
- 教育 ref1
- 电磁（EMF）频率 ref1
- 能量 ref1, ref2, ref3, ref4
- 恐惧 ref1
- 场 ref1, ref2 5G ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
- 五感 ref1, ref2
- 鬼魂 ref1
- 诺斯替派 ref1
- 蜂群思维 ref1
- 人类，含义 ref1
- 光 ref1, ref2
- 爱 ref1, ref2
- 磁力 ref1
- 感知 ref1
- 现实 ref1, ref2, ref3
- 模拟 ref1
- 恐怖 ref1
- 疫苗 ref1
- 湿基科 ref1, ref2, ref3
- 莱纳·福尔米希 ref1, ref2, ref3
- 休假/救助付款 ref1

## G

- 罗伯特·加洛 ref1, ref2, ref3
- 比尔·盖茨
  - 众主 ref1, ref2, ref3
  - 气候变化 ref1, ref2, ref3, ref4
  - Daily Pass 追踪系统 ref1
  - 爱泼斯坦 ref1
  - 法西斯主义 ref1
  - 五感 ref1
  - GAVI ref1
  - 大重置 ref1
  - GSK ref1
  - 伦敦帝国学院 ref1, ref2
  - 约翰斯·霍普金斯大学 ref1, ref2, ref3
  - 封锁 ref1, ref2
  - 口罩 ref1
  - 纽伦堡审判，提议 ref1, ref2
  - 洛克菲勒家族 ref1, ref2
  - 社交距离和隔离 ref1
  - 太阳，调暗 ref1
  - 合成肉 ref1, ref2
  - 疫苗 ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 威康信托 ref1
  - 湿基科因子 ref1, ref2, ref3
  - 世卫组织 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
  - 觉醒主义 ref1
  - 世界经济论坛 ref1, ref2, ref3, ref4
- **梅琳达·盖茨** ref1, ref2, ref3
- **GAVI 疫苗联盟** ref1
- **遗传学，操纵** ref1, ref2, ref3
- **德国** ref1, ref2, ref3, ref4, ref5, ref6 *另参见* **纳粹德国**
- **全球邪教** ref1, ref2, ref3, ref4, ref5
  - 反人类，全球邪教为何是 ref1
  - 黑人命也是命 (BLM) ref1, ref2, ref3, ref4
  - 中国 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
  - 气候变化骗局 ref1
  - 矛盾规则 ref1
  - Covid-19 ref1, ref2, ref3
  - 法西斯主义 ref1
  - 地理起源 ref1
  - 移民 ref1
  - 互联网 ref1
  - 主流媒体 ref1, ref2
  - 口罩 ref1, ref2
  - 君主制 ref1
  - 非人维度 ref1
  - 感知 ref1
  - 政党 ref1, ref2
  - 金字塔等级 ref1, ref2, ref3
  - 重新框架 ref1
  - 萨巴泰-弗兰克主义 ref1, ref2
  - 科学，操纵 ref1
  - 蜘蛛和网 ref1
  - 跨性别者 ref1
  - 疫苗 ref1
  - 谁控制邪教 ref1
  - 觉醒主义 ref1, ref2, ref3, ref4
- **全球化** ref1, ref2
- **诺斯替派** ref1, ref2, ref3, ref4, ref5
- **Google** ref1, ref2, ref3, ref4
- **政府**
  - 行为科学家和心理学家，来自...的建议 ref1, ref2
  - 定义 ref1
  - 联合生物安全中心 (JBC) ref1
  - 人们，与...的虐待关系 ref1
- **大重置** ref1, ref2, ref3, ref4, ref5, ref6
  - 法西斯主义 ref1, ref2, ref3
  - 金融系统 ref1
  - 人类 2.0 ref1
  - 水和食物，控制 ref1
- **绿党** ref1
- **玛格丽特·格赖兹-布里松** ref1
- **保证收入** ref1, ref2, ref3

## **H**

- **马特·汉考克** ref1, ref2, ref3, ref4, ref5
- 洗手液 ref1
- 心脏 ref1, ref2





+ 蜂巢思维/群体思维 ref1, ref2, ref3
+ 全息图 ref1, ref2, ref3
+ 医院，空的 ref1
+ 人类，意义的 ref1
+ 人类 2.0 ref1
  + 对技术的成瘾 ref1
  + 人工智能 (AI) ref1, ref2
  + 消除人类 1.0 ref1
  + 生育率，下降 ref1
  + 大重置 ref1
  + 可植入设备 ref1
  + 金钱 ref1
  + mRNA ref1
  + 纳米技术 ref1
  + 父母，取代 ref1, ref2
  + 智能电网，连接 ref1, ref2
  + 合成生物学 ref1, ref2, ref3, ref4
  + 睾酮水平，下降 ref1
  + 变性 = 超人类主义 ref1, ref2, ref3
  + 疫苗 ref1, ref2, ref3, ref4
+ 人祭 ref1, ref2, ref3
+ 饥饿游戏社会 ref1, ref2, ref3, ref4, ref5, ref6, ref7
+ 奥尔德斯·赫胥黎 ref1, ref2, ref3

+ 身份政治 ref1, ref2, ref3
+ 光照会 ref1, ref2
+ 虚幻的物理现实 ref1
+ 移民 ref1, ref2, ref3, ref4
+ 帝国学院 ref1, ref2, ref3, ref4, ref5, ref6
+ 可植入设备 ref1, ref2

+ 收入，毁灭 ref1, ref2

### **无限意识** ref1, ref2, ref3, ref4

+ **互联网** ref1, ref2 另见社交媒体
  + 人工智能 (AI) ref1
  + 独立新闻，缺乏 ref1
  + 身体互联网 (IoB) ref1

### **万物互联 (IoE)** ref1, ref2

### **物联网 (IoT)** ref1, ref2

+ **封锁** ref1
+ 心理战 (心理行动)，新冠作为 ref1
+ 网络喷子 ref1

### **交叉性** ref1

+ **颠倒**
  + 执政者 ref1, ref2, ref3
  + 气候变化骗局 ref1
  + 能源 ref1
  + 犹太教 ref1, ref2, ref3
  + 象征主义 ref1
  + 湿基科因子 ref1
  + 醒世政治 ref1, ref2, ref3

+ **伊斯兰教**
  + 执政者 ref1
  + 隐秘犹太人 ref1
  + 伊斯兰国 ref1, ref2
  + 精灵和 Djinn ref1, ref2, ref3
  + 奥斯曼帝国 ref1
  + 瓦哈比主义 ref1

### **隔离** 参见社交距离和隔离

+ **以色列**
  + 中国 ref1
  + 网络情报单位别是巴综合体 ref1
  + 非法定居点扩张 ref1
  + 形成 ref1
  + 全球邪教 ref1
  + 犹太教 ref1, ref2, ref3, ref4, ref5
  + 医学实验，同意 ref1
  + 摩萨德 ref1, ref2, ref3, ref4
  + 巴以冲突 ref1, ref2, ref3
  + 父母，取代 ref1
  + 萨巴泰派 ref1, ref2, ref3, ref4, ref5
  + 2001 年 9 月 11 日对美国的恐怖袭击 ref1
  + 硅谷 ref1
  + 智能电网 ref1, ref2
  + 美国 ref1, ref2
  + 疫苗 ref1
  + 湿基科因子 ref1

+ **意大利**
  + 恐惧 ref1, ref2, ref3
  + 伦巴第 ref1, ref2, ref3
  + 疫苗 ref1

## J

+ **约翰斯·霍普金斯大学** ref1, ref2, ref3, ref4, ref5, ref6, ref7
+ **博里斯·约翰逊** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
+ **联合生物安全中心 (JBC)** ref1
+ **犹太教**
  + 反犹太主义 ref1, ref2, ref3
  + 执政者 ref1, ref2
  + 隐秘犹太人 ref1
  + 颠倒 ref1, ref2, ref3
  + 以色列 ref1, ref2, ref3, ref4, ref5
  + 工党 ref1
  + 纳粹德国 ref1, ref2, ref3, ref4
  + 萨巴泰派 ref1, ref2, ref3, ref4, ref5
  + 硅谷 ref1
  + 妥拉 ref1
  + 美国 ref1, ref2
  + 锡安主义者 ref1, ref2, ref3

## K

+ **安德鲁·考夫曼** ref1, ref2, ref3, ref4
+ **知识** ref1, ref2, ref3, ref4, ref5, ref6
+ **科赫氏法则** ref1
+ **雷·库兹韦尔** ref1, ref2, ref3, ref4, ref5, ref6, ref7
+ **贾里德·库什纳** ref1, ref2

## L

+ **工党** ref1, ref2
+ **斯特凡·兰卡** ref1, ref2
+ **横向流动装置 (LFD)** ref1
+ **保罗·利维** ref1, ref2, ref3
+ **生命计划** ref1
+ **封锁** ref1, ref2, ref3
  + 扩增篡改 ref1
  + 执政者 ref1
  + 行为洞察团队 ref1
  + 黑人命也是命 (BLM) ref1
  + 疗养院，死亡 ref1
  + 儿童
    + 虐待 ref1, ref2
    + 心理健康 ref1
      + 中国 ref1, ref2
      + 计算机模型 ref1
      + 后果 ref1, ref2
      + 依赖 ref1, ref2, ref3
  + 家庭暴力 ref1
  + 病例下降 ref1
  + 恐惧 ref1, ref2, ref3, ref4
  + 保证收入 ref1
  + 饥饿游戏社会 ref1, ref2, ref3
  + 互动，破坏 ref1
  + 互联网 ref1, ref2
  + 过量用药 ref1
  + 感知 ref1
  + 警军国家 ref1, ref2
  + 抗议 ref1, ref2, ref3, ref4, ref5
  + 反社会人格 ref1, ref2, ref3
  + 举报/告密，鼓励 ref1, ref2
  + 检测 ref1
  + 疫苗 ref1
  + 湿基科因子 ref1
  + 世卫组织 ref1
+ 爱 ref1, ref2, ref3
+ 卢西弗 ref1, ref2, ref3

## M

+ 卡丽·梅杰 ref1, ref2
+ 约翰·马古富利 ref1, ref2
+ 主流媒体 ref1
  + BBC ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
  + 审查 ref1, ref2
  + 中国 ref1
  + 气候变化骗局 ref1
  + 恐惧 ref1, ref2
  + 全球邪教 ref1, ref2
  + 独立新闻，缺乏 ref1
  + Ofcom ref1, ref2, ref3
  + 感知 ref1, ref2
  + 心理战 (心理行动)，新冠作为 ref1
  + 安息日派 ref1, ref2
  + 社会不赞成 ref1
  + 社交距离和隔离 ref1
  + 美国 ref1, ref2
  + 疫苗 ref1, ref2, ref3, ref4, ref5
+ **毛泽东** ref1, ref2, ref3
+ **马克思和马克思主义** ref1, ref2, ref3, ref4, ref5, ref6
+ **男性气质** ref1
+ **口罩/面部遮盖物** ref1, ref2, ref3
  + 审查 ref1
  + 儿童，ref1, ref2, ref3, ref4, ref5
  + 中国，制造 ref1
  + 去人性化 ref1, ref2, ref3
  + 恐惧 ref1, ref2
  + 流感 ref1
  + 卫生专业人员 ref1, ref2, ref3, ref4
  + 隔离 ref1
  + 笑声 ref1
  + 大规模不合作 ref1
  + 微塑料，风险 ref1
  + 思想控制 ref1
  + 多层口罩 ref1
  + 氧气不足 ref1, ref2, ref3
  + 警察 ref1, ref2, ref3, ref4, ref5
  + 污染，作为塑料的原因 ref1
  + 心理战 (心理行动)，新冠作为 ref1
  + 重新构架 ref1, ref2
  + 风险评估，缺乏 ref1, ref2
  + 自尊 ref1
  + 外科医生 ref1
+ 美国 ref1
+ 疫苗 ref1, ref2, ref3, ref4, ref5
+ 湿基科因子 ref1
+ ‘虫子’ ref1
+ 《黑客帝国》电影 ref1, ref2, ref3
+ 麻疹 ref1, ref2
+ 媒体 参见主流媒体
+ 药品和医疗产品管理局 (MHRA) ref1, ref2, ref3, ref4
+ 美索不达米亚 ref1
+ 消息传递 ref1
+ 军警国家 ref1, ref2, ref3
+ 思想控制 ref1, ref2, ref3, ref4, ref5, ref6 另见 MKUltra
+ MKUltra ref1, ref2, ref3
+ 君主制 ref1
+ 金钱 参见银行，金融和货币
+ 吕克·蒙塔尼埃 ref1, ref2, ref3
+ 贝尔·莫尼 ref1
+ 莫根隆病 ref1, ref2
+ 死亡率 ref1
+ 卡利·穆利斯 ref1, ref2, ref3
+ 埃隆·马斯克 ref1

## N

+ 纳格·哈马迪文献 ref1, ref2, ref3
+ 纳米技术 ref1, ref2, ref3
+ 自恋 ref1
+ 纳粹德国 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
+ 临死体验 ref1, ref2
+ 新保守主义者 ref1, ref2, ref3
+ 神经语言程序学 (NLP) 和 德尔菲技术 ref1
+ 国民保健服务 (NHS)
  + 扩增循环 ref1
  + 共同目标 ref1, ref2
  + 思想控制 ref1
  + 英国国民保健服务 ref1
  + 拯救 NHS ref1, ref2
  + 疫苗 ref1, ref2, ref3, ref4, ref5
  + 吹哨人 ref1, ref2, ref3
+ 无问题-反应-解决方案 ref1, ref2, ref3, ref4
+ 全球邪教的非人维度 ref1
+ 诺斯 ref1
+ 数字，现实作为 ref1
+ 纽伦堡法典 ref1, ref2, ref3
+ 类似纽伦堡法庭的提议 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12

## O

+ 巴拉克·奥巴马 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
+ 卡西·奥布莱恩 ref1, ref2, ref3, ref4
+ 埃维塔·奥切尔 ref1
+ Ofcom ref1, ref2, ref3
+ 老年人 ref1, ref2, ref3, ref4, ref5
+ 合一 ref1, ref2, ref3
+ 开放社会基金会 (索罗斯) ref1, ref2, ref3
+ 氧气 406, 528–34

## P

+ 恋童癖 ref1, ref2
+ 拉里·佩奇 ref1, ref2, ref3, ref4, ref5, ref6, ref7
+ 巴以冲突 ref1, ref2, ref3
+ 大流行病，定义 ref1
+ 大流行病和健康危机场景/模拟 ref1, ref2, ref3, ref4
+ 超自然 ref1
+ PCR 测试 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
+ 珍珠港袭击，事先知情 ref1
+ 南希·佩洛西 ref1, ref2, ref3
+ 感知 ref1, ref2, ref3, ref4
  + 气候变化骗局 ref1
  + 控制 ref1, ref2, ref3
  + 解码 ref1, ref2
  + 奴役 ref1
  + 外部传递的感知 ref1
  + 五种感官 ref1
  + 人类标签 ref1
  + 媒体 ref1, ref2
  + 政党 ref1, ref2
  + 心理战 (心理行动)，新冠作为 ref1
  + 感知的销售 ref1
  + 自我认同 ref1, ref2
  + 醒世政治 ref1
+ 幻影自我 ref1, ref2, ref3
+ 药品 ref1, ref2，参见大药厂
+ 邻苯二甲酸酯 ref1
+ 柏拉图的洞穴寓言 ref1, ref2
+ 气息 ref1
+ 警察
  + 黑人命也是命 (BLM) ref1
  + 暴行 ref1
  + 公民逮捕 ref1, ref2
  + 普通法逮捕 ref1, ref2





- 共同目标 ref1
- 削减资金 ref1
- 封锁 ref1, ref2
- 口罩 ref1, ref2, ref3, ref4
- 警军国家 ref1, ref2, ref3
- 精神病态人格 ref1, ref2, ref3, ref4
- 重构 ref1
- 美国 ref1, ref2, ref3, ref4
- 觉醒主义 ref1

- **脊髓灰质炎** ref1
- **政治正确** ref1, ref2, ref3, ref4
- **政党** ref1, ref2, ref3, ref4
- **政治傀儡** ref1
- **污染** ref1, ref2, ref3
- **尸检/解剖** ref1
- **邮票共识** ref1, ref2
- **预先编程** ref1
- **问题-反应-解决方案** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- **新美国世纪项目** ref1, ref2, ref3, ref4
- **精神病态人格** ref1
- 阿肯特 ref1
- 心脏能量 ref1
- 封锁 ref1, ref2, ref3
- 警察 ref1, ref2, ref3, ref4
- 招募 ref1, ref2
- 疫苗 ref1
- 财富 ref1
- 维提科 ref1, ref2

- **Psyop（心理行动），新冠作为** ref1, ref2, ref3, ref4, ref5
- **反推者** ref1, ref2, ref3, ref4
- **金字塔结构** ref1, ref2, ref3, ref4

## Q

- QAnon Psyop ref1, ref2, ref3

## R

- **种族主义** _另见_ **黑人的命也是命 (BLM)**
  - 反种族主义产业 ref1
  - 阶级 ref1
  - 批判种族理论 ref1
  - 文化 ref1
  - 交叉性 ref1
  - 反向种族主义 ref1
  - 白人特权 ref1, ref2
  - 白人至上主义 ref1, ref2, ref3, ref4, ref5
  - 觉醒主义 ref1, ref2, ref3

- **辐射** ref1, ref2

- **随机性**，幻觉 ref1, ref2, ref3

- **现实** ref1, ref2, ref3

- **重构** ref1, ref2
  - 变革推动者 ref1, ref2
  - 儿童 ref1
  - 气候变化 ref1
  - 共同目标领导力计划 ref1, ref2
  - 矛盾规则 ref1
  - 执行者 ref1
  - 口罩 ref1, ref2
  - NLP 和 德尔菲技术 ref1
  - 警察 ref1
  - 维提科因素 ref1
  - 觉醒主义 ref1, ref2

- _宗教_ _另见_ 特定宗教
  - 外星人入侵 ref1
  - 阿肯特 ref1, ref2
  - 意识 ref1, ref2
  - 控制，系统的 ref1, ref2, ref3
  - 批评，禁止 ref1
  - 五感 ref1
  - 善与恶，战争之间 ref1
  - 隐藏的非人力量 ref1, ref2
  - 萨巴蒂安 ref1
  - 救救我综合征 ref1
  - 维提科 ref1
  - 觉醒主义 ref1

- **重复和精神控制** ref1, ref2, ref3
- 举报/告密，鼓励 ref1, ref2
- **爬行人/灰色实体** ref1
- **重塑心智** ref1
- **托马斯·米尔顿·里弗斯** ref1, ref2
- **洛克菲勒家族** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- **洛克菲勒基金会文件** ref1, ref2, ref3, ref4
- **罗马帝国** ref1
- **罗斯柴尔德家族** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- **RT-PCR 检测** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- **俄罗斯**
  - 美国串通调查 ref1
- **俄国革命** ref1, ref2
  - 萨巴蒂安 ref1

## S

- **萨巴蒂安-弗兰克主义** ref1, ref2
  - 反犹主义 ref1, ref2
  - 银行与金融 ref1, ref2, ref3
  - 中国 ref1, ref2
  - 以色列 ref1, ref2, ref3, ref4, ref5
  - 犹太教 ref1, ref2, ref3, ref4, ref5
  - 路西法 ref1
  - 媒体 ref1, ref2
  - 纳粹 ref1, ref2
  - QAnon ref1
  - 罗斯柴尔德 ref1, ref2, ref3, ref4, ref5, ref6
  - 俄罗斯 ref1
  - 沙特阿拉伯 ref1
  - 硅谷 ref1
  - 苏美尔 ref1
  - 美国 ref1, ref2, ref3
  - 维提科因素 ref1
  - 觉醒主义 ref1, ref2, ref3

- SAGE（紧急情况科学咨询组）ref1, ref2, ref3, ref4
- SARS-1 ref1
- SARS-CoV-2 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
- 撒旦/撒旦教 ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 低轨道卫星 ref1
- 沙特阿拉伯 ref1
- 救救我综合征 ref1
- 替罪羊作祟 ref1
- **克劳斯·施瓦布** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12
- 科学，操纵 ref1
- 自我认同 ref1, ref2, ref3, ref4
- 自我尊重，攻击 ref1
- 2001年9月11日对美国的恐怖袭击 ref1, ref2, ref3, ref4
- 英国军队第77旅 ref1, ref2, ref3
- 硅谷/科技巨头 ref1, ref2, ref3, ref4, ref5, ref6 另见 Facebook
  - 以色列 ref1
  - 萨巴蒂安派 ref1
  - 技术官僚制 ref1
  - 维提科因素 ref1
  - 觉醒主义 ref1

- **模拟假说** ref1, ref2, ref3, ref4, ref5
  - **智能电网** ref1, ref2, ref3
  - 人工智能 (AI) ref1
  - 中国 ref1, ref2
  - 控制中心 ref1
  - 场 ref1
  - 大重置 ref1
  - 人类 2.0 ref1, ref2
  - 以色列 ref1, ref2
  - 疫苗 ref1
  - 维提科因素 ref1

- **社会不赞同** ref1
  - **社交距离和隔离** ref1, ref2, ref3
  - 虐待关系 ref1, ref2
  - 儿童 ref1
  - 公寓 ref1
  - 心脏问题 ref1
  - 拥抱 ref1
  - 互联网 ref1
  - 口罩 ref1
  - 媒体 ref1
  - 老年人 ref1, ref2
  - 一米（三英尺）规则 ref1
  - 重塑心智 ref1

- **模拟，宇宙作为** ref1
  - **SPI-B** ref1
  - 药物滥用 ref1

- 自杀和自残 ref1, ref2, ref3, ref4, ref5
- 技术 ref1
- 酷刑，作为 ref1, ref2
- 两米（六英尺）规则 ref1
- 女性 ref1

- **社会正义** ref1, ref2, ref3, ref4

- **社交媒体** 另见 Facebook 禁止替代观点 ref1
  - 审查 ref1, ref2, ref3, ref4, ref5, ref6
  - 儿童 ref1
  - 情绪 ref1
  - 感知 ref1
  - 私信 ref1
  - Twitter ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 维提科因素 ref1
  - YouTube ref1, ref2, ref3, ref4, ref5

- **乔治·索罗斯** ref1, ref2, ref3, ref4, ref5, ref6

- **西班牙** ref1

- **SPI-B（流行病行为洞察科学小组）** ref1, ref2, ref3, ref4

- **蜘蛛和网** ref1, ref2, ref3, ref4

- **基尔·斯塔默** ref1

- **成文法** ref1

- **鲁道夫·施泰纳** ref1, ref2, ref3

- **斯德哥尔摩综合征** ref1

- **链霉素** ref1

- **自杀和自残** ref1, ref2, ref3, ref4, ref5

- **苏美尔** ref1, ref2

- **卡斯·桑斯坦** ref1, ref2, ref3

- **猪流感 (H1N1)** ref1, ref2, ref3

- **同步性** ref1

- **合成生物学** ref1, ref2, ref3, ref4

- **合成肉** ref1, ref2

## T

- **技术** _另见_ **人工智能 (AI)**; **互联网**; 社交媒体成瘾 ref1, ref2, ref3, ref4
  - 阿肯特 ref1, ref2
  - 云 ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 网络行动 ref1
  - 网络战 ref1
  - 辐射 ref1, ref2
  - 社交距离和隔离 ref1
  - 技术官僚制 ref1

- **谭德塞** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12, ref13

- **心灵感应** ref1

- **谢丽·滕彭尼** ref1

- **尼古拉·特斯拉** ref1

- **睾酮水平，下降** ref1

- **新冠检测** ref1, ref2
  - 肛拭子检测 ref1
  - 癌症 ref1
  - 中国 ref1, ref2, ref3
  - Corman-Drosten 检测 ref1, ref2, ref3, ref4
  - 死亡证明 ref1, ref2
  - 欺诈性检测 ref1
  - 遗传物质，扩增 ref1
  - 横向流动装置 (LFD) ref1
  - PCR 检测 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8
  - 疫苗 ref1, ref2, ref3

- **格蕾塔·桑伯格** ref1, ref2, ref3

- **极权主义踮脚** ref1, ref2, ref3, ref4

- **跨性别者**
  - 行动主义 ref1
  - 人工子宫 ref1
  - 审查 ref1
  - 儿童虐待 ref1, ref2
  - 人类 2.0 ref1, ref2, ref3
  - 觉醒主义 ref1, ref2, ref3, ref4, ref5
  - 女性，权利和地位的剥夺 ref1, ref2
  - 年轻人 ref1
  - 旅行限制 ref1

- **贾斯廷·特鲁多** ref1, ref2, ref3
- **唐纳德·特朗普** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11
- **Twitter** ref1, ref2, ref3, ref4, ref5, ref6, ref7

## U

- **UKColumn** ref1, ref2
- **联合国 (UN)** ref1, ref2, ref3, ref4, ref5 另见 **21年议程/2030年议程 (UN)**

- **美国** ref1, ref2
  - 美国独立战争 ref1
  - 边界 ref1, ref2
  - 国会山骚乱 ref1, ref2
  - 儿童 ref1
  - 中国 ref1, ref2
  - 中央情报局 ref1, ref2
  - Daily Pass 追踪系统 ref1
  - 移民人口结构，变化 ref1
  - 民主党 ref1, ref2, ref3, ref4, ref5, ref6, ref7
  - 选举舞弊 ref1
  - 极右翼国内恐怖分子，反推者作为 ref1
  - 美联储 ref1
  - 流感/呼吸道疾病统计 ref1
  - 全球邪教 ref1, ref2
  - 洗手液，FDA 警告 ref1
  - 移民，非法影响 ref1
  - 弹劾 ref1
  - 以色列 ref1, ref2
  - 犹太教 ref1, ref2, ref3
  - 封锁 ref1
  - 口罩 ref1
  - 大众媒体 ref1, ref2
  - 疗养院 ref1
  - 五角大楼 ref1, ref2, ref3, ref4
  - 警察 ref1, ref2, ref3, ref4
  - 反推者 ref1
  - 共和党 ref1, ref2
  - 边界 ref1, ref2
  - 民主党 ref1, ref2, ref3, ref4, ref5
  - 俄罗斯，串通调查 ref1
  - 萨巴蒂安派 ref1, ref2, ref3
  - 2001年9月11日恐怖袭击 ref1, ref2, ref3, ref4
  - UFO 目击事件，信息发布 ref1
  - 疫苗 ref1
  - 白人至上主义 ref1, ref2, ref3, ref4
  - 醒世民主党 ref1, ref2

## V

- 疫苗 ref1, ref2, ref3
  - 不良反应 ref1, ref2, ref3, ref4, ref5
  - 非洲 ref1
  - 过敏性休克 ref1, ref2, ref3, ref4
  - 动物 ref1, ref2
  - 反疫苗运动 ref1, ref2, ref3, ref4, ref5
  - 阿斯利康/牛津 ref1, ref2, ref3, ref4
  - 自身免疫疾病，上升 ref1, ref2
  - 大制药 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8





- 生物武器，真实的 ref1, ref2
- 黑人和少数族裔社区 ref1
- 血栓 ref1, ref2
- 脑机接口 (BCI) ref1
- 养老院，其中的死亡 ref1
- 审查 ref1, ref2, ref3
- 首席医疗官和科学顾问，其财务利益 ref1, ref2
- 儿童 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
- 中国 ref1, ref2
- 临床试验 ref1, ref2, ref3, ref4, ref5, ref6
- 赔偿 ref1
- 强制疫苗接种 ref1, ref2, ref3
- 计算机程序 ref1
- 意识 ref1
- 掩盖 ref1
- Covid之前的创造 ref1
- 细胞因子风暴 ref1
- 疫苗导致的死亡和疾病 ref1, ref2, ref3, ref4, ref5
- 定义 ref1
- 发展中国家 ref1
- 数字纹身 ref1
- DNA操纵 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
- 紧急批准 ref1, ref2, ref3, ref4, ref5
- 女性不孕 ref1
- 资金 ref1
- 遗传自杀 ref1
- 全球邪教 ref1
- 心轮 ref1
- 犹豫 ref1
- 人类2.0 ref1, ref2, ref3, ref4
- 免受起诉的豁免权 ref1, ref2, ref3

- 可植入技术 ref1
- 以色列 ref1
- 强生 ref1, ref2, ref3, ref4
- 封锁 ref1
- 长期影响 ref1
- 主流媒体 ref1, ref2, ref3, ref4, ref5
- 口罩 ref1, ref2, ref3, ref4, ref5
- 药品和医疗产品管理局 (MHRA) ref1, ref2
- 信息传递 ref1
- Moderna ref1, ref2, ref3, ref4, ref5, ref6
- mRNA疫苗 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- 纳米技术 ref1, ref2
- NHS ref1, ref2, ref3, ref4, ref5
- 老年人 ref1, ref2
- 操作系统 ref1
- 护照 ref1, ref2, ref3, ref4
- 辉瑞/BioNTech ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 聚乙二醇 ref1
- 孕妇 ref1
- 反社会人格 ref1
- 种族，针对不同的 ref1
- 逆转录 ref1
- 智能电网 ref1
- 社交距离 ref1
- 社交媒体 ref1
- 不育 ref1
- 合成材料的引入 ref1
- 测试 ref1, ref2, ref3
- 旅行限制 ref1
- 变体 ref1, ref2
- 病毒的存在 ref1
- 吹哨 ref1

- 世卫组织 ref1, ref2, ref3, ref4
- 觉醒主义 ref1
- 工作，疫苗作为 ref1
- 年轻人 ref1

## 帕特里克·瓦兰斯 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9

- 变体 ref1, ref2, ref3
- 素食者 ref1
- 呼吸机 ref1, ref2
- 病毒学 ref1, ref2
- 虚拟现实 ref1, ref2, ref3
- 病毒的存在 ref1
- 视觉现实 ref1, ref2
- 维生素D ref1, ref2
- 韦纳·冯·布劳恩 ref1, ref2

## W

- 战区医院神话 ref1
- 波形 ref1, ref2
- 财富 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11
- 湿市场阴谋论 ref1

### 维提科因素 ref1

- 酗酒和药物成瘾 ref1
- 反人类，全球邪教为何如此 ref1
- 阿肯特 ref1, ref2, ref3, ref4
- 人工智能 (AI) ref1
- 大药厂 ref1, ref2
- 儿童 ref1
- 中国 ref1
- 意识 ref1, ref2
- 教育 ref1
- Facebook ref1

- 恐惧 ref1, ref2
- 频率 ref1, ref2
- 盖茨 ref1, ref2
- 全球邪教 ref1, ref2
- 心脏 ref1, ref2
- 封锁 ref1
- 口罩 ref1
- 美洲原住民概念 ref1
- 反社会人格 ref1, ref2
- 重新框架/再培训计划 ref1
- 宗教 ref1
- 硅谷 ref1
- 智能电网 ref1
- 智能手机成瘾 ref1, ref2
- 社交媒体 ref1
- 战争 ref1, ref2
- 世卫组织 ref1
- 觉醒主义 ref1, ref2, ref3
- 亚尔达巴奥特 ref1, ref2, ref3, ref4

- 吹哨 ref1, ref2, ref3, ref4, ref5, ref6, ref7
- 白人特权 ref1, ref2
- 白人至上主义 ref1, ref2, ref3, ref4, ref5
- 克里斯·惠蒂 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10
- “谁受益” ref1
- Wi-Fi ref1, ref2, ref3, ref4
- 维基百科 ref1, ref2
- 苏珊·沃伊西基 ref1, ref2, ref3, ref4, ref5, ref6, ref7

### 觉醒主义

- 安提法 ref1, ref2, ref3, ref4
- 反犹太主义 ref1
- 亿万富翁社会正义战士 ref1, ref2, ref3

- 国会山骚乱 ref1, ref2
- 审查 ref1
- 基督教 ref1
- 气候变化骗局 ref1, ref2
- 文化 ref1
- 教育，对其控制 ref1
- 情绪 ref1
- 事实 ref1
- 法西斯主义 ref1, ref2, ref3
- 全球邪教 ref1, ref2, ref3, ref4
- 群体思维 ref1
- 移民 ref1
- 土著人民，与其团结 ref1
- 颠倒 ref1, ref2, ref3
- 左翼，其被劫持 ref1, ref2
- 马克思主义 ref1, ref2, ref3
- 思想控制 ref1
- 新觉醒 ref1
- 旧觉醒 ref1
- 合一 ref1
- 感知编程 ref1
- 幻影自我 ref1
- 警察 ref1
- 对其撤资 ref1
- 重新框架 ref1
- 公共机构 ref1
- 反击者 ref1, ref2, ref3
- 种族主义 ref1, ref2, ref3
- 重新框架 ref1, ref2
- 宗教，作为 ref1
- 萨巴泰派 ref1, ref2, ref3
- 硅谷 ref1
- 社会正义 ref1, ref2, ref3, ref4

- 跨性别者 ref1, ref2, ref3, ref4, ref5
- 美国 ref1, ref2
- 疫苗 ref1
- 维提科因素 ref1, ref2, ref3
- 年轻人 ref1, ref2, ref3
- **妇女，剥夺其权利和地位** ref1, ref2
- **世界经济论坛 (WEF)** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- **世界卫生组织 (WHO)** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9
- 艾滋病/艾滋病病毒 ref1
- 扩增循环 ref1
- 大药厂 ref1, ref2, ref3
- 卫生紧急事件中的合作 ref1
- 创造 ref1, ref2
- 致死率 ref1
- 资金 ref1, ref2, ref3
- 盖茨 ref1
- 互联网 ref1
- 封锁 ref1
- 疫苗 ref1, ref2, ref3, ref4
- **维提科因素** ref1
- **世界第一（大众）** ref1, ref2
- **世界第二** ref1
- **武汉** ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8

## Y

- **亚尔达巴奥特** ref1, ref2, ref3, ref4, ref5, ref6
- **迈克尔·耶顿** ref1, ref2, ref3, ref4
- **年轻人** _另见_ **儿童** 对技术的成瘾 ref1
- 人类2.0 ref1
- 疫苗 ref1, ref2

- 觉醒主义 ref1, ref2, ref3
- YouTube ref1, ref2, ref3, ref4, ref5
- 世卫组织 548

## Z

- 塔尔·扎克斯 ref1
- 锡安主义 ref1, ref2, ref3
- 马克·扎克伯格 ref1, ref2, ref3, ref4, ref5, ref6, ref7, ref8, ref9, ref10, ref11, ref12
- 祖鲁人 ref1

## ICKONIC 替代媒体

ICKONIC 是我过去5年来的一个梦想，在替代信息环境中长大，我一直对世界上发生的事情以及我能做些什么来让事情变得更好有着天然的兴趣。在主要由那些不致力于让事情变得更好的人所占据的各种主题和影响力职位中，我始终发现媒体是最令人沮丧和着迷的。主要是因为如果媒体能够正确地履行他们的职责，那么世界上发生的许多负面事情根本就不会发生，因为它们会在转瞬之间被曝光。自由新闻界和互联网本可以提供的机会将意味着媒体能够以前所未有的方式曝光事情，并让人们为自己的行为负责。如我们所知，有“不可触碰者”行走在我们中间，媒体根本不会触碰、曝光或调查这些人，这导致了遍布全球建制体系的黑暗地下世界。好吧，我说够了，是时候有所不同了，一种不同的媒体，没有人可以免于被曝光和调查。在ICKONIC，我们关心的只是关于世界上真正发生的事情的真相，无论我们报道什么主题。我们希望你喜欢我们所创建的东西，并从平台上获得一些东西，我们旨在提供既有信息量，最重要的是能够自我赋能的信息，你不是一个渺小的人，你是比那更大的事物的一部分，是时候我们作为一个集体种族开始理解这一点，并将未来视为我们可以去争取的了。

是时候了...

Jaymie Icke - ICKONIC替代媒体创始人。

## 立即在 ICKONIC.COM 注册





## 大卫·艾克

### 答案

![](img/5498538abfbc161f2b27122e7d4df441_805_0.png)

我们生活在非凡的时代，数十亿人感到困惑，并为正在发生的事情寻求答案。大卫·艾克，这个一再被证明是正确的人，花费了30年时间揭示世界事务背后的真相，并在一系列之前的书籍中预测了当前事件。

《答案》将改变你对生活和世界的每一种认知，并使你摆脱控制人类社会的幻觉。对于我们的集体自由来说，没有比人类意识到本书内容更重要的事了。

现已在 davidicke.com 上架。

## 触发点

### 改变世界的谎言——谁真正这么做以及为什么

大卫·艾克

![](img/5498538abfbc161f2b27122e7d4df441_806_0.png)

## 你需要知道却从未被告知的一切

### 大卫·艾克

![](img/5498538abfbc161f2b27122e7d4df441_807_0.png)

## DAVIDICKE.COM

![](img/5498538abfbc161f2b27122e7d4df441_808_0.png)

- 大卫·艾克商店
- 最新新闻文章
- 大卫·艾克视频
- 每周“连接点”播客
- 现场活动
- WWW.DAVIDICKE.COM

## 大卫·艾克的人生故事

### 叛逆者

### 长篇电影

/ˈrenɪɡeɪd/
名词
一个以反叛非传统方式行事的人。

![](img/5498538abfbc161f2b27122e7d4df441_809_0.png)

现已在 DAVIDICKE.COM 上架

## 尼尔·海格的2本新书

## 猎户之门

意识符号与控制蓝图——猎户对人类影响的故事

前沿先锋艺术与独特插图书籍

## 新冠宇宙

图书、印刷品及T恤
访问：
NEILHAGUEBOOKS.COM
或 NEILHAGUE.COM

![](img/5498538abfbc161f2b27122e7d4df441_810_0.png)

![](img/5498538abfbc161f2b27122e7d4df441_810_1.png)

## 离开之前...

如需了解《叛逆心灵的感知》中涉及主题的更多细节、背景和证据——以及更多内容——请参阅我的其他书籍，包括《真相将使你自由》《最大的秘密》《矩阵之子》《大卫·艾克全球阴谋指南》《时间循环的故事》《感知欺骗》《记住你是谁》《人类，站起来》《幻影自我》《你需要知道却从未被告知的一切》《触发点》和《答案》。

你可以订阅精彩的新艾克尼克媒体平台，那里有数百小时的视频、纪录片和系列节目中的前沿信息，涵盖广泛主题，每周都在更新。

其中包括我每周五的90分钟每周新闻解析，解释事件发生的原因及其目的。

