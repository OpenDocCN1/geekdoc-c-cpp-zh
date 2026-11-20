

## #ifdef 和 #else 指令

#ifdef 指令用于检查预处理器变量或宏是否已定义。如果预处理器变量或宏已定义，则它返回 true 并执行 #else 指令之前编写的语句或一组语句；否则，如果预处理器变量或宏未定义，则它返回 false 并执行 #else 指令之后编写的语句或一组语句。以下是 #ifdef 和 #else 指令的一般语法：

```
#ifdef <Macro_name>
{
Statement-1;
Statement-2;
Statement-n;
}
#else
{
Statement-1;
Statement-2;
Statement-3;
}
#endif
```

## #endif 指令

该指令用于终止程序中先前定义的所有条件指令（#if、#ifdef、#ifndef、#else 和 #elif）。

## #ifndef 指令

#ifndef 表示未定义。该指令与 #ifdef 指令的作用相反。它检查预处理器变量或宏。如果预处理器变量或宏未定义，则它返回 true，否则返回 false。有关详细信息，请参见以下程序：

## 程序 # 7

编写一个程序，使用 #ifdef 指令检查预处理器变量是否已定义。

### 程序

```
#include<iostream>
#include<conio.h>
#define X = 1
using namespace std;
int main()
{
#ifdef X
cout<<"You have defined X\n";
#else
cout<<"You have not defined X";
#endif
getch();
return 0;
}
```

上述程序打印第一条语句“你已定义 X”，因为变量 X 已通过 #define 指令定义。

## 程序 # 8

编写一个程序，使用 #ifdef 指令检查预处理器变量是否已定义。

### 程序

```
#include<iostream>
#include<conio.h>
#define X = 1
using namespace std;
int main()
{
#ifdef X
cout<<"You have not defined X\n";
#else
cout<<"You have defined X";
#endif
getch();
return 0;
}
```

上述程序打印第二条语句“你已定义 X”，因为变量 X 是使用 #define 指令定义的，但 #ifndef 指令与 #ifdef 指令的作用相反。

## #if 指令

该指令允许在编译时对预处理器（例如使用 #define 指令定义的预处理器）进行条件检查。它用于测试表达式是否计算为 true 值。如果表达式的结果为 true，则它执行 #else 指令之前编写的语句或语句组，否则执行 #else 指令之后编写的语句或语句组。以下是 #if 指令的一般语法：

```
#if Condition
{
Statement-1;
Statement-2;
Statement-n;
}
#else
{
Statement-1;
Statement-2;
Statement-n;
}
#endif
```

## 程序 # 9

编写一个程序，使用 #if 指令检查预处理器变量是否已定义。

### 程序

```
#include<iostream>
#include<conio.h>
#define X = 5
using namespace std;
int main()
{
#if defined X
cout<<"You have defined X\n";
#else
cout<<"You have not defined X";
#endif
getch();
return 0;
}
```

## 注释

注释是一条说明程序中某个特定点正在发生什么的消息。注释是关于程序源代码的额外信息，用于总结程序代码并解释程序员的想法或程序特定部分或代码的目的。注释是一种非常有用的方式，用于提醒我们自己或向其他程序员或用户解释特定代码块或行的作用，或特定部分程序代码的用途。例如，当我们设计一个包含某些逻辑、技术或困难任务的程序，并且希望解释这些逻辑或技术任务的解决过程或方法，以便将来以及其他程序员或用户更容易理解程序代码和特定逻辑或技术代码块的目的时，注释非常有用。编程语言的编译器和解释器始终会忽略注释行，因为它们不是可执行的行和语句。

C++ 编程语言提供两种类型的注释：单行注释和多行注释。单行注释以双正斜杠 // 开头，而多行注释放置在 /* 和 */ 语句的一对内。语句 /* 表示注释的起始点，语句 */ 表示注释的结束点。

## 程序 # 10

| 内容 |
| --- |
| 编写一个演示注释使用的 C++ 程序。 |
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| int main() |
| { |
| //This program represents the uses of comments |
| cout<<"welcome"; |
| /* How are You */ |
| cout<<"C++ is a best programming language"; |
| getch(); |
| return 0; |
| } |

在上述程序中有两行注释，一行注释是“This program represents the uses of comments”，第二行注释是“How are You”。这两行分别以 // 和 /* 开头。当编译器在程序中发现注释时，编译器会忽略注释行并开始执行程序的下一行。注释只是与程序关联的额外信息，或者注释是程序员为他人提供的用于理解程序技术要点的信息。

## 类型转换

类型转换是一种用于暂时将变量的类型从其声明类型更改为新类型的过程。当我们想要将表达式赋给变量，或将一种类型变量的值赋给另一种类型的变量时，通常会使用此过程。当将一种类型变量的值赋给另一种类型的变量时，我们使用类型转换操作更改源变量的类型，然后将其赋给目标变量。在类型转换操作中，我们只需将目标变量的数据类型放在源变量之前，并用小括号括起来。以下是类型转换的一般语法：

```
(Datatype_name) Expression;
Datatype_name Data;
```

在上述声明中，Datatype_name 指定目标变量的数据类型。在上述两种语法中，当我们想要将表达式的值转换为目标变量时使用第一种语法，而当我们想要将一个变量的值转换为另一个变量时使用第二种语法。如果目标变量是整数，则使用整数数据类型进行类型转换；同样，如果目标变量的类型是浮点数，则使用浮点数据类型进行类型转换操作，以此类推。

## 为什么使用类型转换？

当我们将两个整数值相互相除时，它始终返回整数结果。如果两个整数值的除法产生浮点数或实数值或结果，则它只返回结果的整数部分并忽略浮点数或实数部分。例如，请考虑以下示例：

```
int x = 5, y = 2;
float z;
z = x / y;
```

除法 x/y 产生 2.5，因为变量 x 的值为 5，变量 y 的值为 2，但上述表达式只将结果的整数部分（即 2）返回给变量 z，并忽略结果的浮点数或实数部分（即 0.5），因为变量 x 和 y 都是整数。在表达式中，如果分子的值小于分母的值，则结果始终为 0。例如，将上述表达式视为：

```
x = 2;
y = 3;
z = x / y;
```

现在，除法 x/y 产生 0.666，因为在这种情况下变量 x 的值为 2，变量 y 的值为 3，但上述表达式只将结果的整数部分（即 0）返回给变量 z，并忽略结果的实数部分（即 0.666）。因此，在表达式中，如果变量或分子和分母都是整数，则表达式始终返回整数结果。在这种情况下，我们无法获得准确结果。为了从上述表达式中返回准确结果，使用类型转换操作。要在上述表达式上使用类型转换操作，在表达式之前使用 float 数据类型，因为目标变量 z 是浮点变量。因此，上述表达式将为：

```
z = (float) x / y;
```

现在，上述表达式产生准确结果 0.666，并将完整结果返回给变量 z，即 z = 0.666。上述类型转换操作称为数据类型的自动类型转换。它是一种简单的类型转换，仅可应用于简单变量或表达式以进行临时转换。当自动类型转换在某些特殊情况下无法工作时，我们使用类型转换运算符。类型转换运算符将在第 # 3 章中详细介绍。

