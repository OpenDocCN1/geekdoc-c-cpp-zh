

## 8.11 三个或更多维度的数组

### 概念：C++允许数组具有多个维度。

C++允许你创建几乎任何数量维度的数组。以下是三维（3D）数组定义的示例：

```
double seat[3][5][8];
```

这个数组可以看作是三组五行，每行有八个元素。例如，该数组可用于存储礼堂中座位的价格，该礼堂有三个座位区，每个区有五行，每行八个座位。

### 图 8-17

![](img/b0fd593dc94af7459b788a558d2ae110_594_0.png)

维度超过三个的数组难以可视化，但在某些编程问题中很有用。

编写接受多维数组作为参数的函数时，必须在参数列表中明确说明除第一个维度以外的所有维度。如果将此处定义的 seat 数组传递给 displaySeats 函数，其原型和函数头可能如下所示：

```
// Function prototype
void displaySeats(double [][5][8], int);
```

```
// Function header
void displaySeats(double array[][5][8], int numGroups);
```

与一维和二维数组一样，如果使用 typedef 语句为数组类型创建别名，则可以简化参数列表。程序 8-23 演示了这一点，该程序使用 seat 数组存储剧院座位价格。用于填充数组的信息从文件中读取。区数、每个区的行数和每行座位数的信息存储在全局常量中，而不是传递给函数。

### 程序 8-23

```
1 // This program stores and displays theater seat prices.
2 // It demonstrates how to pass a 3-dimensional array to
3 // a function. The data is read in from a file.
4 #include <iostream>
5 #include <fstream>
6 #include <iomanip>
7 using namespace std;
8
9 const int NUM_SECTIONS = 3,
10 ROWS_IN_SECTION = 5,
11 SEATS_IN_ROW = 8;
12
13 typedef double seatTable[][ROWS_IN_SECTION][SEATS_IN_ROW];
14
15 // Function prototypes
16 void fillArray(seatTable);
17 void showArray(const seatTable);
18
19 int main()
20 {
21 // Define 3-D array to hold seat prices
22 double seats[NUM_SECTIONS][ROWS_IN_SECTION][SEATS_IN_ROW];
23
24 fillArray(seats);
25 showArray(seats);
26 return 0;
27 }
28
29 /********************************************************************
30 * fillArray
31 * This function receives the address of a 3-D array *
32 * and fills it with data read in from a file. *
33 ********************************************************************/
34 void fillArray(seatTable array)
35 {
36 ifstream dataIn;
37 dataIn.open("seats.dat");
38
39 if (!dataIn)
40 cout << "Error opening file.\n";
41 else
42 { for (int section = 0; section < NUM_SECTIONS; section++)
43 for (int row = 0; row < ROWS_IN_SECTION; row++)
44 for (int seat = 0; seat < SEATS_IN_ROW; seat++)
45 dataIn >> array[section][row][seat];
46
47 dataIn.close();
48 }
```

### 程序 8-23（续）

```
/********************************************************************
*
* showArray
*
* This function displays the contents of the 3-D
* array of doubles whose address is passed to it.
********************************************************************/
void showArray(const seatTable array)
{
    cout << fixed << showpoint << setprecision(2);

    for (int section = 0; section < NUM_SECTIONS; section++)
    {
        cout << "\nInSection" << (section+1);
        for (int row = 0; row < ROWS_IN_SECTION; row++)
        {
            cout << "\nRow " << (row+1) << ": ";
            for (int seat = 0; seat < SEATS_IN_ROW; seat++)
                cout << setw(7) << array[section][row][seat];
        }
    }
    cout << endl;
}
```

### 程序输出

InSection1
Row 1: 18.00 18.00 18.00 18.00 18.00 18.00 18.00 18.00
Row 2: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 3: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 4: 15.00 15.00 15.00 15.00 15.00 15.00 15.00 15.00
Row 5: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
InSection2
Row 1: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 2: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 3: 12.00 12.00 12.00 12.00 12.00 12.00 12.00 12.00
Row 4: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
Row 5: 10.00 10.00 10.00 10.00 10.00 10.00 10.00 10.00
InSection3
Row 1: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 2: 8.00 8.00 10.00 10.00 10.00 10.00 8.00 8.00
Row 3: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 4: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00
Row 5: 5.00 5.00 8.00 8.00 8.00 8.00 5.00 5.00

### 检查点

- 8.19 定义一个名为 grades 的二维 int 数组。它应有 30 行和 10 列。

- 8.20 以下数组中有多少个元素？
- double sales[6][4];

- 8.21 编写一条语句，将值 56893.12 赋给问题 8.20 中定义的 sales 数组的第一行第一列。

- 8.22 编写一条语句，显示问题 8.20 中定义的 sales 数组的最后一行最后一列的内容。

- 8.23 定义一个名为 settings 的二维数组，其大小足以容纳下表中的信息。使用表中的值初始化数组。

| 12 | 24 | 32 | 21 | 42 |
|---|---|---|---|---|
| 14 | 67 | 87 | 65 | 90 |
| 19 | 1 | 24 | 12 | 8 |

- 8.24 填写下面的空表，使其显示以下数组的内容：

```
int table[3][4] = {{2, 3}, {7, 9, 2}, {1}};
```

| | | | |
|---|---|---|---|
| | | | |
| | | | |

- 8.25 编写一个名为 displayArray7 的函数。该函数应接受一个二维数组作为参数并在屏幕上显示其内容。该函数应适用于以下任何数组：

```
int hours[5][7];
int stamps[8][7];
int autos[12][7];
```

- 8.26 一家 DVD 租赁商店在 50 个架子上存放 DVD，每个架子有 10 层。每层可存放 25 张 DVD。定义一个 3D 数组来表示此存储系统。

## 8.12 向量

### 概念：标准模板库包含一种名为 vector 的数据类型。它类似于一维数组，但与标准数组相比具有一些优势。

标准模板库（STL）是一组程序员定义的数据类型和算法的集合，可用于你的 C++ 程序。这些数据类型和算法不是 C++ 语言的一部分，而是在内置数据类型之外创建的。如果你打算继续在计算机科学领域学习，则应熟悉 STL。本节介绍 STL 数据类型之一：向量。

> 注意：要使用向量，程序头必须指示你正在使用 namespace std，因为向量包含在该命名空间中。许多旧编译器不允许使用命名空间或不支持 STL。

STL 中定义的数据类型通常称为容器。之所以称它们为容器，是因为它们存储和组织数据。STL 中有两种容器：序列容器和关联容器。序列容器以顺序方式组织数据，类似于数组。关联容器使用键来组织数据，从而允许对容器中存储的元素进行快速、随机访问。

向量数据类型是一种序列容器，在以下方面类似于一维数组：

- 向量保存一系列值或元素。
- 向量将其元素存储在连续的内存位置中。
- 可以使用数组下标运算符 [] 访问向量中的单个元素。

然而，与数组相比，向量提供了若干优势。以下是其中几点：

- 无需声明向量将拥有的元素数量。
- 如果向量已满且你向其中添加一个值，向量会自动增大其大小以容纳新值。
- 向量可以报告其包含的元素数量。

### 定义和初始化向量

要在程序中使用向量，必须使用以下语句包含 vector 头文件：

```
#include <vector>
```

创建向量对象时使用的语句语法与定义普通变量或数组的语法略有不同。以下是一个示例：

```
vector<int> numbers;
```

此语句将 numbers 定义为 int 向量。请注意，数据类型用尖括号括起来，紧跟在 vector 单词之后。由于向量在添加值时会自动扩大，因此无需声明大小。不过，如果你愿意，可以声明一个起始大小。以下是一个示例：

```
vector<int> numbers(10);
```

此语句将 numbers 定义为包含 10 个 int 的向量，但这只是起始大小。如果向其中添加超过 10 个值，其大小将会扩展。

> 注意：请注意，如果为向量指定起始大小，则大小说明符用圆括号括起来，而不是方括号。

为向量指定起始大小时，还可以指定一个初始化值。该初始化值会被复制到每个元素中。以下是一个示例：

```
vector<int> numbers(10, 2);
```

在此语句中，numbers 被定义为包含 10 个 int 的向量。numbers 中的每个元素都初始化为值 2。

