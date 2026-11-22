

计算机程序从现实世界中收集数据片段，并以各种方式操纵它们。有许多不同类型的数据。例如，在数值信息领域，有整数和小数。有负数和正数。还有数字非常大，或者非常小，以至于它们甚至没有名称。然后是文本信息。例如，姓名和地址被存储为字符组。当你编写程序时，必须确定它可能会遇到哪些类型的信息。

如果你正在编写一个计算到遥远恒星的英里数的程序，你需要能够容纳非常大数字的变量。如果你正在设计记录微观尺寸的软件，你需要存储非常小且精确的数字。此外，如果你正在编写一个必须执行成千上万次密集计算的程序，你希望变量能够快速处理。变量的数据类型决定了所有这些因素。

虽然 C++ 提供了许多数据类型，但在最广泛的意义上，只有两种：数值型和字符型。数值数据类型进一步分为两个类别：整型和浮点型。整数是像 12、157、-34 和 2 这样的整数。浮点数带有小数点，例如 23.7、189.0231 和 0.987。此外，整型和浮点型数据类型被细分为更多的分类。在讨论字符数据类型之前，让我们仔细研究数值数据的变体。

选择数值数据类型时的主要考虑因素是

- 变量中可能存储的最大和最小数字
- 变量使用的内存大小
- 变量存储的是有符号数还是无符号数
- 变量具有的小数位精度数量

变量的大小是指它使用的内存字节数。通常，变量越大，它能容纳的范围就越大。

表 6 显示了 C++ 整型数据类型及其典型大小和范围。

注意：表 6 中显示的数据类型大小和范围在许多系统上是典型的。取决于你的操作系统，大小和范围可能会不同。

## 表 6 整型数据类型

| 数据类型 | 典型大小 | 典型范围 |
|---|---|---|
| short int | 2 字节 | -32,768 到 +32,767 |
| unsigned short int | 2 字节 | 0 到 +65,535 |
| int | 4 字节 | -2,147,483,648 到 +2,147,483,647 |
| unsigned int | 4 字节 | 0 到 4,294,967,295 |
| long int | 4 字节 | -2,147,483,648 到 +2,147,483,647 |
| unsigned long int | 4 字节 | 0 到 4,294,967,295 |
| long long int | 8 字节 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| unsigned long long int | 8 字节 | 0 到 18,446,744,073,709,551,615 |

以下是变量定义的一些示例：

```
int days;
unsigned int speed;
short int month;
unsigned short int amount;
long int deficit;
unsigned long long int insects;
```

表 6 中的每种数据类型（int 除外）都可以缩写如下：

- short int 可缩写为 short
- unsigned short int 可缩写为 unsigned short
- unsigned int 可缩写为 unsigned
- long int 可缩写为 long
- unsigned long int 可缩写为 unsigned long
- long long int 可缩写为 long long
- unsigned long long int 可缩写为 unsigned long long

因为它们简化了定义语句，程序员通常使用缩写的数据类型名称。以下是一些示例：

```
unsigned speed;
short month;
unsigned short amount;
long deficit;
unsigned long long insects;
long long grandTotal;
unsigned long long lightYearDistance;
```

无符号数据类型只能存储非负值。当你知道你的程序不会遇到负值时，可以使用它们。例如，存储年龄或重量的变量很少会存储小于 0 的数字。

请注意表 6 中，int 和 long 数据类型具有相同的大小和范围，unsigned int 数据类型的大小和范围与 unsigned long 数据类型相同。这并不总是成立，因为整数的大小取决于你使用的系统类型。以下是唯一的保证：

- 整数至少和短整数一样大。
- 长整数至少和整数一样大。
- 无符号短整数与短整数大小相同。
- 无符号整数与整数大小相同。
- 无符号长整数与长整数大小相同。
- long long int 和 unsigned long long int 数据类型保证大小至少为 8 字节（64 位）。

在本章后面，你将学习使用 sizeof 运算符来确定计算机上所有数据类型的大小。

注意：long long int 和 unsigned long long int 数据类型是在 C++11 中引入的。

如前所述，变量是通过先写出数据类型关键字，然后跟变量名来定义的。在程序 10 中，定义了一个整数、一个无符号整数和一个长整数。

## 程序 10

```
// This program has variables of several of the integer types.
#include <iostream>
using namespace std;

int main()
{
    int checking;
    unsigned int miles;
    long days;

    checking = -20;
    miles = 4276;
    days = 189000;

    cout << "We have made a long journey of " << miles;
    cout << " miles.\n";
    cout << "Our checking account balance is " << checking;
    cout << "\nAbout " << days << " days ago Columbus ";
    cout << "stood on this spot.\n";

    return 0;
}
```

### 程序输出

我们进行了一段长达 4276 英里的旅程。
我们的支票账户余额是 -20
大约在 189000 天前，哥伦布站在这个地方。

在大多数程序中，你需要多个相同数据类型的变量。如果程序使用两个整数，length 和 width，它们可以分别定义，如下所示：

```
int length;
int width;
```

然而，将两个变量定义合并在同一行上更容易：

```
int length, width;
```

你可以像这样定义多个相同类型的变量，只需用逗号分隔它们的名称。程序 11 说明了这一点。

## 程序 11

```
// This program shows three variables defined on the same line.
#include <iostream>
using namespace std;

int main()
{
    int floors, rooms, suites;

    floors = 15;
    rooms = 300;
    suites = 30;
    cout << "The Grande Hotel has " << floors << " floors\n";
    cout << "with " << rooms << " rooms and " << suites;
    cout << " suites.\n";
    return 0;
}
```

### 程序输出

大酒店有 15 层楼
有 300 个房间和 30 个套房。

## 整型和长整型字面量

在 C++ 中，如果数值字面量是整数（未写小数点）且在 int 的范围内（有关最小值和最大值，请参见表 6），则该数值字面量被视为 int。被视为 int 的数值字面量称为整型字面量。例如，请查看程序 11 中的第 9、10 和 11 行：

```
floors = 15;
rooms = 300;
suites = 30;
```

这些语句中的每一条都将一个整型字面量赋值给变量。

C++ 语言的一个令人愉悦的特性是，它允许你控制程序的几乎每个方面。如果你需要更改某物在内存中的存储方式，所需的工具已提供。例如，如果你处于这样一种情况：你有一个整型字面量，但需要将其作为长整数存储在内存中？（请放心，这种情况确实会发生。）C++ 允许你通过在数字末尾放置字母 L 来强制将整型字面量存储为长整数。以下是一个示例：

```
long amount;
amount = 32L;
```

第一条语句定义一个名为 amount 的长整型变量。第二条语句将字面量值 32 赋值给 amount 变量。在第二条语句中，字面量写作 32L，这使其成为长整型字面量。这意味着该字面量被视为 long。

如果你希望整型字面量被视为 long long int，可以在数字末尾追加 LL。以下是一个示例：

```
long long amount;
amount = 32LL;
```

第一条语句定义一个名为 amount 的 long long 变量。第二条语句将字面量值 32 赋值给 amount 变量。在第二条语句中，字面量写作 32LL，这使其成为 long long 整型字面量。这意味着该字面量被视为 long long int。

