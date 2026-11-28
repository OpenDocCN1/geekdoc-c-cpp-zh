

## 8.10 三个或更多维度的数组

**概念：** C++ 允许数组具有多个维度。

C++ 允许你创建几乎任何数量维度的数组。以下是一个三维（3D）数组定义的示例：

```
double seat[3][5][8];
```

这个数组可以看作是三组每组五行，每行有八个元素。例如，该数组可用于存储礼堂中座位的价格，该礼堂有三个座位区，每个区有五行，每行八个座位。

### 图 8-17

![](img/9245f44394d422ccff065269d9e9978e_579_0.png)

超过三个维度的数组难以可视化，但在某些编程问题中很有用。

编写接受多维数组作为参数的函数时，必须在参数列表中明确说明除第一个维度之外的所有维度。如果此处定义的 seat 数组被传递给 displaySeats 函数，其原型和函数头可能如下所示：

```
// Function prototype
void displaySeats(double [][5][8], int);
```

```
// Function header
void displaySeats(double array[][5][8], int numGroups);
```

与一维数组和二维数组一样，如果使用 typedef 语句为数组类型创建别名，则可以简化参数列表。程序 8-21 演示了这一点，它使用 seat 数组来存储剧院座位价格。用于填充数组的信息从文件中读取。区数、每个区的行数和每行的座位数的信息存储在全局常量中，而不是传递给函数。

### 程序 8-21

```
// This program stores and displays theater seat prices.
// It demonstrates how to pass a 3-dimensional array to a function.
// The data is read in from a file.
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

const int NUM_SECTIONS = 3,
ROWS_IN_SECTION = 5,
SEATS_IN_ROW = 8;

typedef double seatTable[][ROWS_IN_SECTION][SEATS_IN_ROW];

// Function prototypes
void fillArray(seatTable);
void showArray(const seatTable);

int main()
{
// Define 3-D array to hold seat prices
double seats[NUM_SECTIONS][ROWS_IN_SECTION][SEATS_IN_ROW];

fillArray(seats);
showArray(seats);
return 0;
}

/******************************************************************
* fillArray *
* This function receives the address of a 3-D array *
* and fills it with data read in from a file. *
*******************************************************************/
void fillArray(seatTable array)
{
ifstream dataIn;
dataIn.open("seats.dat");

if (!dataIn)
cout << "Error opening file.\n";
else
{ for (int section = 0; section < NUM_SECTIONS; section++)
for (int row = 0; row < ROWS_IN_SECTION; row++)
for (int seat = 0; seat < SEATS_IN_ROW; seat++)
dataIn >> array[section][row][seat];
dataIn.close();
}
}
```

### 程序 8-21（续）

```
51 /****************************************************************
52 *
53 * This function displays the contents of the 3-D *
54 * array of doubles whose address is passed to it. *
55 *****************************************************************/
56 void showArray(const double seatTable[])
57 {
58 cout << fixed << showpoint << setprecision(2);
59
60 for (int section = 0; section < NUM_SECTIONS; section++)
61 {
62 cout << "\n\nSection" << (section+1);
63 for (int row = 0; row < ROWS_IN_SECTION; row++)
64 {
65 cout << "\nRow " << (row+1) << ": ";
66 for (int seat = 0; seat < SEATS_IN_ROW; seat++)
67 cout << setw(7) << array[section][row][seat];
68 }
69 }
70 cout << endl;
71 }
```

### 程序输出

```
Section1
Row 1: 18.00 18.00 18.00 18.00 18.00 18.00 18.00 18.00
Row 2: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 3: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 4: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 5: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00

Section2
Row 1: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 2: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 3: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 4: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
Row 5: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00

Section3
Row 1: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 2: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 3: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 4: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 5: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
```

### 检查点

- 8.19 定义一个名为 grades 的 int 二维数组。它应有 30 行和 10 列。
- 8.20 以下数组中有多少个元素？
  - double sales[6][4];

- 8.21 编写一条语句，将值 56893.12 赋给问题 8.20 中定义的 sales 数组的第一行第一列。

- 8.22 编写一条语句，显示问题 8.20 中定义的 sales 数组的最后一行最后一列的内容。

- 8.23 定义一个名为 settings 的二维数组，足以容纳下表中的信息。用表中的值初始化数组。

| 12 | 24 | 32 | 21 | 42 |
|---|---|---|---|---|
| 14 | 67 | 87 | 65 | 90 |
| 19 | 1 | 24 | 12 | 8 |

- 8.24 填充下面的空表，使其显示以下数组的内容：

```
int table[3][4] = {{2, 3}, {7, 9, 2}, {1}};
```

| | | | | |
|---|---|---|---|---|
| | | | | |
| | | | | |

- 8.25 编写一个名为 displayArray7 的函数。该函数应接受一个二维数组作为参数并在屏幕上显示其内容。该函数应适用于以下任何数组：

```
int hours[5][7];
int stamps[8][7];
int autos[12][7];
```

- 8.26 一家 DVD 租赁店在 50 个架子上存放 DVD，每个架子有 10 层。每层可存放 25 张 DVD。定义一个 3D 数组来表示此存储系统。

## 8.11 向量

**概念：** 标准模板库包含一种名为 **向量** 的数据类型。它类似于一维数组，但与标准数组相比具有一些优势。

标准模板库（STL）是一组程序员定义的数据类型和算法，可用于你的 C++ 程序。这些数据类型和算法不是 C++ 语言的一部分，而是在内置数据类型之外创建的。如果你打算继续在计算机科学领域学习，你应该熟悉 STL。本节介绍 STL 数据类型之一，即 vector。

> **注意:** 要使用向量，你的程序头必须指示你正在使用 `namespace std`，因为向量包含在该命名空间中。许多旧编译器不允许使用命名空间或不支持 STL。

STL 中定义的数据类型通常称为 _容器_。它们被称为容器是因为它们存储和组织数据。STL 中有两种容器：序列容器和关联容器。_序列容器_以顺序方式组织数据，类似于数组。_关联容器_使用键来组织数据，这允许对容器中存储的元素进行快速随机访问。

vector 数据类型是一种序列容器，在以下方面类似于一维数组：

- 向量保存一系列值或元素。
- 向量将其元素存储在连续的内存位置中。
- 你可以使用数组下标运算符 [ ] 访问向量中的单个元素。

但是，向相对于数组具有多项优势。以下是其中几点：

- 你不必声明向量将拥有的元素数量。
- 如果你向已满的向量添加一个值，向量会自动增加其大小以容纳新值。
- 向量可以报告其包含的元素数量。

### 定义向量

要在程序中使用向量，必须使用以下语句包含向量头文件：

```
#include <vector>
```

要创建向量对象，必须使用一种语法，其语法与定义普通变量或数组时使用的语法略有不同。以下是一个示例：

```
vector<int> numbers;
```

此语句将 numbers 定义为 int 向量。请注意，数据类型被尖括号括起来，紧跟在 vector 单词之后。因为向量在添加值时会扩展大小，所以无需声明大小。但是，如果你愿意，可以声明一个起始大小。以下是一个示例：

```
vector<int> numbers(10);
```

此语句将 numbers 定义为 10 个 int 的向量，但这只是起始大小。如果向其中添加超过 10 个值，其大小将扩展。

**注意:** 请注意，如果为向量指定起始大小，则大小说明符用圆括号括起来，而不是方括号。

当你为向量指定起始大小时，还可以指定一个初始化值。初始化值将复制到每个元素。以下是一个示例：

```
vector<int> numbers(10, 2);
```

在此语句中，numbers 被定义为 10 个 int 的向量。numbers 中的每个元素都初始化为值 2。

