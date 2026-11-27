

## 不使用 using namespace std;

较新风格与较旧风格之间的另一个区别是，较旧风格的程序通常不使用 using namespace std; 语句。事实上，一些较旧的编译器根本不支持命名空间，如果程序中包含该语句，将会产生错误消息。

## 旧风格程序

为了说明这些差异，请查看以下程序。它是用旧风格编写的 Program 2-1 的修改版。

```cpp
// A simple C++ program
#include <iostream.h>
void main()
{
    cout << "Programming is great fun!";
}
```

一些标准 C++ 编译器不支持用旧风格编写的程序，而预标准编译器通常不支持用新风格编写的程序。

## 2.5 变量、常量和赋值语句

概念：变量代表计算机内存中的存储位置。常量是程序运行期间值不可更改的数据项。

由于变量在不同形式的编程中被使用，因此大多数人都熟悉变量的概念。在数学和编程中，正如您在第 1 章中所学，变量是用于存储数据的命名存储位置。变量允许您在计算机内存中存储和处理数据。它们提供了对 RAM 的“接口”。编程工作的一部分是确定程序需要多少个变量以及每个变量将保存什么类型的信息。程序 2-7 是一个带有变量的 C++ 程序示例。

### 程序 2-7

```cpp
// This program has a variable.
#include <iostream>
using namespace std;

int main()
{
   int number;   // Declaration statement

   cout << "Enter a value greater than 0: ";
   cin >> number;
   cout << "The value of number is " << number << endl;
   cout << "Now I will double the value of number.\n";
   number = number * 2;
   cout << "The value of number is " << number << endl;
   return 0;
}
```

```
Program Output
The value of number is 5
The value of number is 10
```

让我们更仔细地查看此程序。首先看第 7 行。

```cpp
int number;
```

这称为变量定义。它告诉编译器变量的名称以及它将保存的数据类型。请注意，先写数据类型，后跟变量名。此变量的名称为 number。单词 int 代表 integer，因此 number 只能用于保存整数。本章后面您将学习 C++ 允许的所有数据类型。

注意：程序中使用的每个变量都必须有定义。在 C++ 中，变量定义可以出现在程序中的任何位置，只要它出现在变量使用之前即可。您将在第 2 章中了解更多有关变量定义的内容，并且在整本书中，您将学习定义变量的最佳位置。请注意，变量定义以分号结尾。

现在看第 9 行。

```cpp
number = 5;
```

这称为赋值语句，= 符号称为赋值运算符。该运算符将其右侧的值（5）复制到其左侧命名的变量（number）中。此行不会在计算机屏幕上输出任何内容。它只更改内存中存储的内容，起始位置为 RAM。执行此行后，number 将被设置为 5。

5.

![](img/c9f24889fd2f47832bbfd58a740f2229_113_0.png)

注意：赋值语句左侧的项必须是变量。说 5 = number; 是不正确的。

现在看第 10 行和第 11 行。请注意，在第 10 行中，单词 number 两边有双引号，而在第 11 行中，没有。

```cpp
cout << "The value of number is " << number << endl;
cout << "The value of number is " << number << endl;
```

现在将这两行与它们产生的输出进行比较。在第一个 cout 语句中，字符串常量 "number" 被插入到输出流中，因此产生的输出是

```
The value of number is 5
```

在第二个 cout 语句中，因为周围没有引号，所以插入输出流的是变量名 number，从而打印其值。

The value of number is 5

回顾第 1 章，变量之所以称为变量，是因为它们的值可以更改。第 13 行的赋值语句将 number 中存储的先前值替换为 7。

```cpp
number = 7;
```

因此，第 14 行的最后一个 cout 语句

```cpp
cout << "Now the value of number is " << number << endl;
```

会产生以下输出。

The value of number is 7

### 有时数字不是数字

如程序 2-7 所示，在变量名周围加上引号会使其成为字符串常量，即字符串文本。当字符串文本发送到 cout 时，它们会按引号内的样子原样打印。您可能已经注意到，cout 流操作符编写时周围没有引号。如果我们在程序中放入以下行，它将打印出 cout << endl;，而不是导致后续输出从新行开始。

```cpp
cout << "endl";
```

事实上，将双引号放在任何不打算作为字符串文本的内容周围都会产生某种类型的错误。例如，在程序 2-7 中，数字 5 被赋值给变量 number。以这种方式编写赋值语句是不正确的：在这一行中，5 不再是整数，而是字符串文本。因为 number 被定义为整数变量，所以只能在其中存储整数。整数 5 和字符串文本 "5" 不是同一回事。

数字可以表示为字符串这一事实经常让初学者感到困惑。只需记住，字符串是打印在纸上或从文件中读取的。它们用于在计算机屏幕或纸上打印。然而，数字主要用于数学运算。您无法对字符串进行数学运算，也无法在不先将数字转换为字符串的情况下在屏幕上显示数字。（幸运的是，当您将数字发送到它时，会自动在字符串表示之间进行转换）

### 常量

与变量不同，常量是程序执行期间值不可更改的数据项。程序 2-8 包含整数常量、字符串常量（即字符串文本）和一个变量。

### 程序 2-8

```cpp
// This program has constants and a variable.
#include <iostream>
using namespace std;
int main()
{
    const int apples = 20;
    // ...
    cout << "On Sunday we sold " << apples << " bushels of apples. " << endl;
    cout << "On Monday we sold " << apples << " bushels of apples. " << endl;
    return 0;
}
```

```
Program Output
On Sunday we sold 20 bushels of apples.
On Monday we sold 20 bushels of apples.
```

当然，变量是 apples。表 2-3 列出了程序中的常量。

| 整数常量 | 字符串文本 |
| :--- | :--- |
| 20 | "On Sunday we sold " |
| 15 | "On Monday we sold " |
| 0 | " bushels of apples. " |

常量用于什么？如您从程序 2-8 中所见，它们通常用于在变量中存储已知值以及在屏幕上显示消息。

### 检查点

2.6 以下哪些是合法的 C++ 赋值语句？

- a. a = 7;
- b. 7 = a;
- c. 7 = 7;

2.7 列出以下出现的所有变量和常量。

```cpp
int main()
{
    int little;
    int big;
    int huge;
    const int BIG = 5000;
    cout << "The little number is " << little << endl;
    cout << "The big number is " << big << endl;
    return 0;
}
```

### 2.8 以下程序将在屏幕上显示什么？

### 2.9 以下程序将在屏幕上显示什么？

```cpp
#include <iostream>
using namespace std;
int main()
{
    int number;
    number = 72;
    cout << "The value is " << number << endl;
    return 0;
}
```

## 2.6 标识符

概念：变量名应指示变量的用途。

标识符是程序员定义的名称，表示程序中的某个元素。变量是标识符的示例。您可以为标识符选择任何想要的名称，只要不使用任何 C++ 关键字即可。关键字构成了语言的“核心”，并具有特定用途。表 2.4 列出了 C++ 关键字的完整列表。请注意，它们都是小写。

