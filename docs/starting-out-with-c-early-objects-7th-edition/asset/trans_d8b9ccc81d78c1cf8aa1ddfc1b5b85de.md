

```cpp
// This program demonstrates the postfix and prefix
// modes of the increment and decrement operators.
#include <iostream>
using namespace std;

int main()
{
   int num = 4;

   // Illustrate postfix and prefix ++ operator
   cout << num << " ";        // displays 4
   cout << num++ << " ";      // displays 4, then adds 1 to num
   cout << ++num << " ";      // adds 1 to num, then displays 6
   cout << num << endl;       // displays 6

   // Illustrate postfix and prefix -- operator
   cout << num << " ";        // displays 6
   cout << num-- << " ";      // displays 6, then subtracts 1 from num
   cout << --num << " ";      // subtracts 1 from num, then displays 4
   cout << num << endl;       // displays 4

   return 0;
}
```

程序输出
4 4 5 6
6 4 5 6

让我们分析本程序中的语句。在第 8 行，num 被初始化为 4，因此第 11 行的 cout 语句显示 4。然后，第 12 行将 num 递增 1，使其值变为 5。因此，cout 语句以前缀模式使用，值 4 首先被发送到 cout，然后 1 被加到 num 上，使其值变为 5。

当第 13 行执行时，num 将保存值 5，因此显示 5。然后，第 14 行将表达式 ++num 发送到 cout。因为 ++ 运算符以前缀模式使用，1 首先被加到 num 上（使其变为 6），然后值 6 被发送到 cout。第 17 至 20 行发生同样的事件序列，只不过使用的是 -- 运算符。

举另一个例子，请看以下代码：
int x = 2;

```cpp
int x = 1;
int y = 2;    // Postfix increment
```

第一条语句定义变量 x（初始化为 1），第二条语句定义变量 y。第三条语句做了两件事：

- 它将 x 的值赋给变量 y。
- 变量 x 被递增。

存储在 y 中的值取决于递增发生的时间。因为 ++ 运算符以后缀模式使用，x 的旧值（即 1）在 x 递增之前被赋给 y。语句执行后，y 将包含 1，x 将包含 2。让我们看看代码，但这次使用前缀模式的 ++ 运算符。

```cpp
int x = 1;
int y;
y = ++x;    // Prefix increment
```

在第三条语句中，++ 运算符以前缀模式使用，导致变量 x 在赋值发生之前被递增。因此，此代码将在 y 中存储 2。代码执行后，x 和 y 都将包含 2。

## 在数学表达式中使用 ++ 和 --

递增和递减运算符也可用于数学表达式中的变量。请考虑以下程序段：

```cpp
a = 5;
b = 2;
c = a * b--;
```

在语句 c = a * b-- 中，c 被赋值为 a 乘以 b 的值，即 10。然后变量 b 被递增。cout 语句将显示 10。

如果语句更改为 c = a * b++；

变量 b 将在被 a 乘之后递增。在这种情况下，c 将被赋值为 2 乘以 6，因此 cout 语句将显示 12。

你可以使用递增和递减运算符将大量操作封装在单个语句中，但不要过于巧妙地使用它们。你可能会尝试类似以下的操作，以为 c 将被赋值为 11：

```cpp
a = 2; b = 6; c = a++ + b++; // Error!
```

但这条赋值语句根本无法工作，因为递增和递减运算符的操作数必须是左值。回顾第 2 章，左值标识内存中内容可被更改的位置。递增和递减运算符通常以变量作为操作数，但一般来说，任何可以放在运算符左侧的内容都是合法的。

## 在关系表达式中使用 ++ 和 --

++ 和 -- 运算符也可用于关系表达式。与数学表达式一样，后缀模式和前缀模式之间的差异至关重要。请考虑以下程序段：

```cpp
if (x++ > 10)
    cout << "x is greater than 10. \n";
```

这个 if 语句中发生了两个操作：1) 测试 x 中的值以确定它是否大于 10，2) x 被递增。因为递增运算符以后缀模式使用，比较首先发生。由于 10 不大于 10，cout 语句不会执行。但是，如果更改递增运算符的模式，if 语句将比较 11 和 10，cout 语句将执行：

```cpp
if (++x > 10)
    cout << "x is greater than 10. \n";
```

注意：有些教师希望你仅在唯一目的是递增或递减变量的语句中使用 ++ 和 -- 运算符。他们可能会要求你不要在赋值语句、数学表达式或关系表达式中使用它们。

## 检查点

5.1 以下程序段将显示什么？

- A)
  x = 4;
  cout << x++;
  cout << x << endl;

- B)
  x = 2;
  y = ++x;
  cout << x << " " << y;

- C)
  x = 2;
  y = x++;
  cout << x << " " << y;

- D)
  x = 2;
  y = 7 * x;
  cout << "x = " << x;
  cout << "y = " << y;

```cpp
x = 88;
if (x < 100)
    cout << "It is true!\n";
else
    cout << "It is false!\n";
```

```cpp
x = 0;
if (x < 0)
    cout << "It is true!\n";
else
    cout << "It is false!\n";
```

## 5.2 循环简介：while 循环

**概念：** 循环是程序中重复执行的部分。

第 4 章介绍了控制结构的概念，控制结构指导程序的流程。循环是一种控制结构，它使语句或一组语句重复执行。C++ 有三种循环控制结构：while 循环、do-while 循环和 for 循环。它们之间的区别在于控制重复的方式。

![](img/c9f24889fd2f47832bbfd58a740f2229_436_0.png)

### while 循环

while 循环有两个重要部分：(1) 一个测试真或假值的表达式，(2) 一个在表达式为真时重复执行的语句或语句块。图 5-1 显示了 while 循环的一般格式以及直观描述其工作原理的流程图。

### 图 5-1

```cpp
while (condition)
{
    statement;
    statement;
    // Place as many statements
    // here as necessary
}
```

![](img/c9f24889fd2f47832bbfd58a740f2229_437_0.png)

让我们来看看 while 循环的每个部分。第一行有时称为循环头，由关键字 while 后跟用括号括起来的要测试的条件组成。

条件由任何可求值为真或假的表达式表示。接下来是循环体。它包含一个或多个 C++ 语句。

循环的工作原理如下。测试条件表达式，如果为真，则执行循环体中的每条语句。然后，再次测试条件。如果它仍然为真，则再次执行每条语句。这个循环重复，直到条件为假。

请注意，与 if 语句一样，要有条件执行的循环体中的每条语句都以分号结尾，但括号中的条件表达式后没有分号。这是因为 while 循环不是语句，而是语句子句。同样，与 if 语句一样，当循环体包含两条或更多语句时，这些语句必须用大括号括起来。当循环体只包含一条语句时，可以省略大括号。本质上，while 循环的工作方式类似于可以反复执行的 if 语句。只要括号中的表达式为真，有条件执行的语句就会重复。

### 程序 5-3

程序 5-3 使用 while 循环打印五次 “Hello”。

### 程序 5-3

```cpp
// This program demonstrates a simple while loop.
#include <iostream>
using namespace std;

int main()
{
   int number = 0;

   while (number < 5)
   {
      cout << "Hello ";
      number++;
   }
   cout << "That's all!\n";
   return 0;
}
```

### 程序输出

```
Hello Hello Hello Hello Hello
That's all!
```

让我们更仔细地看看这个程序。在第 7 行，定义一个整型变量 number 并将其初始化为 1。在第 9 行，while 循环以以下语句开始：

```cpp
while (number < 5)
```

该语句测试变量 number 以确定其值是否小于或等于 5。因为它是，所以循环体中的语句（第 11 行和第 12 行）被执行：

