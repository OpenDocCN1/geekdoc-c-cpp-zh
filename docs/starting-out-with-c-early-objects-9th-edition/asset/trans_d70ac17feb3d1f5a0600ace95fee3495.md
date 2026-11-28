

## 整数数据类型

**概念：** 有多种不同类型的数据。变量根据其数据类型进行分类，数据类型决定了可以在其中存储什么样的信息。整数变量只能存储整数。

计算机程序从现实世界中收集数据片段，并以各种方式操作它们。存在多种不同类型的数据。例如，在数值信息领域，既有整数也有小数。既有负数也有正数。还有文本信息。例如，姓名和地址存储为字符串，字符串由字符组成。编写程序时，必须确定程序可能会遇到什么类型的信息。

如果编写一个计算到遥远恒星的英里数的程序，需要能够存储非常大数字的变量。如果设计用于记录微观尺寸的软件，需要存储非常小且精确的数字。此外，如果编写的程序必须执行成千上万次密集计算，则希望数据存储在可以快速处理的变量中。变量的数据类型决定所有这些因素。

虽然 C++ 提供了许多数据类型，但从最广泛的意义上说，只有两种：数值型和字符型。数值数据类型再细分为两个类别：整型和浮点型，如图 2-3 所示。

### 图 2-3 C++ 基本数据类型

![](img/b0fd593dc94af7459b788a558d2ae110_77_0.png)

整数是类似于 –2、19 和 24 的整数。浮点数带有小数点，如 –2.35、19.0 和 0.024。此外，整型和浮点型数据类型被细分为更多的分类。

为数值变量选择最佳数据类型时的主要考虑因素如下：

- 变量是否需要存储整数或浮点值，
- 变量需要能够存储的最大数字和最小数字，
- 变量是否需要存储带符号的（正数和负数）或仅无符号的（仅零和正数）数字，以及
- 变量中存储的值所需的小数位精度。

让我们先来看看整型数据类型。C++ 有八种不同的数据类型用于存储整数。它们在用于存储数据的内存字节数以及可以存储的值的范围方面有所不同。数据类型可以容纳的字节数称为其大小。通常，数据类型的大小越大，它可以容纳的值的范围就越大。

### 表 2-6 整型数据类型

| 数据类型 | 典型大小 | 典型范围 |
| :--- | :--- | :--- |
| short int | 2 字节 | −32,768 到 +32,767 |
| unsigned short int | 2 字节 | 0 到 +65,535 |
| int | 4 字节 | −2,147,483,648 到 +2,147,483,647 |
| unsigned int | 4 字节 | 0 到 4,294,967,295 |
| long int | 4 字节 | −2,147,483,648 到 +2,147,483,647 |
| unsigned long int | 4 字节 | 0 到 4,294,967,295 |
| long long int | 8 字节 | −9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| unsigned long long int | 8 字节 | 0 到 +18,446,744,073,709,551,615 |

> 注意：long long int 和 unsigned long long int 数据类型是在 C++ 11 中引入的。

回顾第 1 章，字节由 8 位组成。因此，在两个字节的内存中存储数据的数据类型可以容纳 16 位信息。这意味着它可以存储 2^16 个位模式，即 65,535 种不同的零和一的组合。使用 4 字节内存的数据类型具有 32 位，因此可以容纳 2^32 个不同的位模式，即 4,294,967,296 种不同的组合。这些不同的组合用于什么取决于数据类型。例如，unsigned short 数据类型用于存储非负整数（如年龄或体重），它使用 16 位来表示 0 到 +65,535 的值。相比之下，short 数据类型同时存储正数和负数，因此它使用 16 位来表示 −32,768 到 +32,767 的值。

请注意，在表 2-6 中，int 和 long 数据类型具有相同的大小和范围，unsigned int 数据类型的大小和范围与 unsigned long 数据类型相同。这并不总是成立，因为整数的大小取决于所使用的系统类型。以下是唯一的保证：

- 整数至少和短整数一样大。
- 长整数至少和整数一样大。
- 无符号短整数与短整数大小相同。
- 无符号整数与整数大小相同。
- 无符号长整数与长整数大小相同。
- long long int 和 unsigned long long int 数据类型的大小保证至少为 8 字节（64 位）。

本章后面将学习如何使用 sizeof 运算符来确定计算机上所有数据类型的大小。

表 2-6 中的每种数据类型（int 除外）都可以通过省略 int 单词以缩写形式编写。表 2-7 对比了使用完整数据类型名称和使用缩写形式的整数变量定义。由于它们简化了定义语句，程序员通常使用缩写的数据类型名称。

### 表 2-7 示例整数变量定义

| 使用完整数据类型名称的定义 | 使用缩写数据类型名称的定义 |
|---|---|
| short int month; | short month; |
| unsigned short int amount; | unsigned short amount; |
| int days; | int days; // This has no short form |
| unsigned int speed; | unsigned speed; |
| long int deficit; | long deficit; |
| unsigned long int insects; | unsigned long insects; |
| long long int grandTotal; | long long grandTotal; |
| unsigned long long int population; | unsigned long long population; |

程序 2-9 使用整型、无符号整型和长整型变量。

### 程序 2-9

```
1 // This program has variables of several of the integer types.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 int checking;
8 unsigned int miles;
9 long days;
10
11 checking = -20;
12 miles = 4276;
13 days = 192000;
14
15 cout << "We have made a long journey of " << miles << " miles.";
16 cout << "\nOur checking account balance is " << checking;
17 cout << "\nAbout " << days << " days ago Columbus ";
18 cout << "stood on this spot.\n";
19 return 0;
20 }
```

### 程序输出

> 我们已经走过了 4276 英里的长途旅程。
> 我们的支票账户余额是 -20
> 大约在 192000 天前，哥伦布站在这个地方。

请注意，在程序 2-9 中，变量 days 被赋值为 192000 而不是 192,000，因为 C++ 不允许数字字面量中包含逗号。

在大多数程序中，需要许多变量。如果程序使用多个相同数据类型的变量，例如两个整数 length 和 width，可以分别定义它们，如下所示：

```
int length;
int width;
```

或者，也可以将两个变量定义放在一条语句中，如下所示：

```
int length, width;
```

不过，许多教师更喜欢在同一语句中定义多个变量时，将每个变量放在单独一行上，如下所示：

```
int length,
width;
```

无论是将多个变量放在同一行上，还是将每个变量放在单独一行上，当在单条语句中定义多个相同类型的变量时，只需用逗号分隔它们的名称。分号用于整个定义的末尾，如程序 2-10 所示。该程序还展示了如何在定义变量时为其赋予初始值。

### 程序 2-10

```
1 // This program defines three variables in the same statement.
2 // They are given initial values at the time they are defined.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int floors = 15,
9 rooms = 300,
10 suites = 30;
11
12 cout << "The Grande Hotel has " << floors << " floors\n";
13 cout << "with " << rooms << " rooms and " << suites;
14 cout << " suites.\n";
15 return 0;
16 }
```

### 程序输出

Grande 酒店有 15 层
设有 300 个房间和 30 套套房。

### 整数和长整数字面量

查看程序 2-10 中的以下语句：

```
int floors = 15,
rooms = 300,
suites = 30;
```

该语句包含三个整数字面量。在 C++ 中，整数字面量通常像 int 一样存储在内存中。

