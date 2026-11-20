

然后它执行一个 case，如果返回 false 则执行另一个 case。

C++ 编程语言提供了一个用于 switch 语句的关键字 switch，并提供了另一个用于 switch 语句的 case 或选择的关键字 case。C++ 编程语言中的 switch 语句称为 switch-case 语句。switch 语句的每个 case 或选择都以关键字 break 结束。break 是一个关键字，用于每个 case 或选择的末尾，以终止 switch case 或选择并将程序控制权返回给 switch 表达式。以下是 switch-case 语句的一般声明：

```
switch(Expression)
{
case "Value-1":
The block of Statements-1;
break;
case "Value-2":
The block of Statements-2;
break;
case "Value-3":
The block of Statements-3;
break;
...............
...............
...............
case "Value-n":
The block of Statements-n;
break;
default:
The default block of Statements;
break;
}
```

参数 **Expression** 是 switch 语句的一个表达式。
它可以是一个值、一个变量或一个关系比较。从 Value-1 到 Value-n 的 case 值取决于参数 Expression。Expression 一次执行一个 case 或选择，并且取决于用户输入的 case 值。如果 case 值是字符、特殊字符或字符串值，则必须用双引号括起来，而如果是数值则不需要用双引号括起来。在 C++ 编程语言中，每个 case 值后面使用冒号 (:)，默认 case 称为 default。以下是 switch-case 语句的编程示例：

### 程序 # 9

编写一个程序，检查一个整数是正数、负数还是零。

### 程序

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int n;
cout<<"Enter any integer number =";
cin>>n;
switch((n == 0) ? 0 : (n > 0) ? 1:2)
{
case 0:
cout<<"The number is zero";
break;
case 1:
cout<<"The number is positive";
break;
case 2:
cout<<"The number is negative";
}
getch();
return 0;
}
```

### 程序 # 10

编写一个程序，使用 switch 语句检查输入的字符是字母字符、数字字符还是任何其他特殊字符。

### 程序

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
char ch;
cout<<"Enter any character =";
cin>>ch;
switch((ch >= 65 && ch <= 90 || ch >= 97 && ch <= 122) ?
'CL' : (ch >= 48 && ch <= 57) ? 'NV' : 'SC')
{
case 'CL':
cout<<"You have entered English alphabet";
break;
case 'NV':
cout<<"You have entered numeric value";
break;
case 'SC':
cout<<"You have entered a special character";
}
getch();
return 0;
}
```

## 迭代语句

迭代语句是用于重复给定的一系列语句或命令，直到满足或实现某些条件的流程控制语句。迭代语句也称为循环。循环是一系列指令，在达到某个条件之前会不断重复。当我们在循环体中编写任何命令或语句时，循环会反复重复这些命令或语句，直到达到程序员或用户设定的某个条件。循环有以下三个部分：

- 起始表达式或起始位置
- 测试表达式或结束位置
- 计数器表达式。

### 起始表达式

起始表达式指示循环的初始或起始位置。它是一个赋值语句，例如 (x = 1)，但也可以是我们指定的任何合法表达式。这是循环的顶部部分。任何编程语言的编译器在第一次只查看循环的这一部分一次，并且永远不会再次对其求值。循环总是从这一部分开始，因为这是循环的起点。

### 测试表达式或结束位置

循环的这一部分是一个条件，用于求值循环的检查条件。它有两个值，即 true 或 false。如果条件为 true，则执行循环体；如果条件为 false，则终止循环体，并将控制权从循环体转移到程序的下一步或下一行。循环总是在此点终止，因为这是循环的最终位置。循环的这一部分通常使用关系运算符来检查条件，但在某些情况下不使用关系运算符，例如，一些无限循环不使用关系运算符来检查条件。

### 计数器表达式

循环的这一部分是循环的计数器部分，用于计算循环的迭代次数。它使用一个计数器，该计数器递增或递减循环的总迭代次数。如果 Start Expression 或循环的初始值小于 Test Expression 或循环条件或循环条件值，则 Counter Expression 递增计数器；而当 Start Expression 或循环的初始值大于 Test Expression 或循环条件值时，Counter Expression 递减计数器并计算循环的迭代次数。Counter Expression 在每次循环迭代后始终执行，通过递增或递减计数器变量来计算循环的执行次数或迭代次数，然后与 Test Expression 或循环条件进行匹配。如果计数器值在循环条件的范围内，则循环执行下一次迭代或循环体；否则，循环终止，并将控制权转移到程序的下一步或下一行。

## 循环的类型

循环通常分为以下两种类型：

- 计数循环
- 非计数循环

### 计数循环

当我们知道循环的起始位置和结束位置或 Start Expression 和 Test Expression 的值时，该循环称为计数循环。例如，如果我们想要重复单个语句或一组语句，并且我们知道起始位置（即我们想要从哪个位置开始）和结束位置（即我们想要重复循环到哪个位置）。假设，如果我们想要在屏幕上打印从 1 到 10 的 10 个值，那么在这种情况下，循环的起始位置或 Start Expression 是 1，循环的结束位置或 Test Expression 是 10。因此，在这种情况下使用计数循环。大多数编程语言提供一种称为 for 循环的循环。“for 循环”用作计数循环，是计数循环的示例。

### for 循环

此循环用于反复重复单个语句或语句块，直到达到指定条件。当我们知道循环的起始位置和结束位置时，始终使用 for 循环。此循环有三个部分或参数。这些部分是 Start Expression（即循环的初始位置或初始值）、Test Expression（即循环的结束位置或条件），第三部分是 Counter Expression（即循环的计数器）。Test Expression 部分固定了循环的结束位置或结束值，称为条件，并在每次循环迭代后检查该条件是 true 还是 false。如果条件为 true，则执行循环体；否则，终止循环体，并将控制权从循环体转移到程序的下一步或下一行。循环的第三部分 Counter Expression 是一个计数器，用于计算循环的迭代次数或执行次数。语句或代码块写在循环体内部。当我们在循环体内编写单个语句或语句块时，它会迭代或重复该语句或语句块，直到达到程序员或用户设定的指定条件。for 循环使用一个称为循环索引变量的数值变量。循环的 Start Expression 部分用任何指定值初始化循环索引变量，称为循环的初始值或起始位置。循环始终从索引变量的这个初始值开始迭代或执行。Test Expression 部分通过赋予指定值为循环索引变量固定一个最终值，称为循环条件或循环的最后一次迭代。循环的第三部分 Counter Expression 是一个计数器，在每次循环迭代期间递增或递减循环索引变量的初始值，当索引变量的值达到其最终值并与 Test Expression 部分固定的值匹配时，循环终止。C++ 编程语言提供了一个用于 for 循环的关键字 for。

### C++ 编程中的 for 循环

在 C++ 编程语言中，for 循环有三个参数或部分，它们被包含在一对小括号内，并通过逗号相互区分。这些部分是 Start_Expression、Test_Expression 和 Counter_Expression 部分。以下是 C++ 编程语言中 for 循环的一般语法：

