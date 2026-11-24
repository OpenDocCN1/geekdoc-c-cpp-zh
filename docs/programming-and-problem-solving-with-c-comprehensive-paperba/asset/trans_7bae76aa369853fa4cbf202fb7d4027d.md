

![](img/072322c3be4443731901ac3fb2a79d1a_585_0.png)

## 初始化数组

与一维数组一样，我们可以在声明时初始化二维数组，也可以使用赋值语句进行初始化。如果数组较小，在声明时初始化是最简单的。要初始化一个两行三列的数组，使其如下所示：

```
14  3  -5
 0  46   7
```

可以使用以下声明：

```
int table[2][3] =
{
    {14, 3, -5},
    {0, 46, 7}
};
```

在此声明中，初始化列表包含两个项目，每个项目本身也是一个初始化列表。第一个内部初始化列表将 14、3 和 -5 存储到数组的第 0 行；第二个将 0、46 和 7 存储到第 1 行。如果将二维数组的每一行视为包含三个 int 值的一维数组，那么使用两个初始化列表是合理的。第一个初始化列表初始化第一个数组（第一行），第二个列表初始化第二个数组（第二行）。本章后面我们将再次探讨将二维数组视为数组的数组这一概念。

如果数组很大，在声明时初始化数组是不切实际的。对于一个 100 行 100 列的数组，你不想列出 10,000 个值。如果所有值都不同，应该将它们存储到文件中并在运行时输入到数组中。如果所有值都相同，通常的方法是使用嵌套 `for` 循环和赋值语句。以下是一个将类型 `TwoDArray` 的数组清零的函数：

```
void ZeroArray(TwoDArray structure)
// This function assigns zero to every element of the
// array member of structure
{
   for (int row = 0; row < structure.rowsFilled; row++)
      for (int col = 0; col < structure.colsFilled; col++)
         structure.table[row][col] = 0;
}
```

在此示例中，我们一次初始化一行，但也同样可以遍历每一列。只要访问每个元素，顺序无关紧要。

## 打印数组

如果希望每行打印一行数组，那么这就是另一种行处理情况：

```
#include <iomanip> // For setw()
void PrintArray(TwoDArray structure)
// This function prints the values stored in the table by row
{
   for (int row = 0; row < structure.rowsFilled; row++)
   {
      for (int col = 0; col < structure.colsFilled; col++)
         cout << setw(5) << structure.table[row][col];
      cout << endl;
   }
}
```

这段代码片段将数组值打印在宽度为 15 个字符的列中。作为良好的编程风格，此片段前应先有打印列标题的代码，以标识列的内容。

没有规定必须每行打印一行。如果愿意，可以通过交换两个 `for` 循环，将数组横过来打印，使每一列占一行。打印二维数组时，必须考虑哪种展示顺序最合理，以及数组如何适应页面。例如，一个有 6 列 100 行的数组，最好打印为 6 列、100 行长。

几乎所有存储在二维数组中的数据处理都涉及按行处理或按列处理。在我们的大多数示例中，索引类型为 `int`；但是，无论索引是什么类型，循环的操作模式都是相同的。

行处理和列处理的循环模式非常有用，因此我们将它们如下总结。为了使其更通用，我们使用 `minRow` 表示第一行号，使用 `minCol` 表示第一列号。请记住，行处理将行索引放在外层循环中，列处理将列索引放在外层循环中。

### 行处理

```
for (row = minRow; row < rowsFilled; row++)
    for (col = minCol; col < colsFilled; col++)
        :
        // Whatever processing is required
```

### 列处理

```
for (col = minCol; col < colsFilled; col++)
    for (row = minRow; row < rowsFilled; row++)
        :
        // Whatever processing is required
```

以下原型和 main 函数使用这些函数将值读入数组，打印它们，打印行之和，并打印列之和。

```
// This program reads in and manipulates data in a two-dimensional
// array bound into a record along with the number of actual values
// stored in the array
//****************************************************************************
//include <iostream>
#include <iomanip> // For setw()
using namespace std;

const int NUM_ROWS = 6;
const int NUM_COLS = 5;

typedef int ArrayType[NUM_ROWS][NUM_COLS];

struct TwoArray
{
    int rowsFilled; // Number of rows with actual data
    int colsFilled; // Number of columns with actual data
    ArrayType table; // Two-dimensional array
};

void PrintRowSums(TwoArray structure);
// This function prints the sum of the rows in the structure
int SumRows(TwoArray structure, int numRow);
// This function calculates the sum of one row
int SumCols(TwoArray structure, int numCol);
// This function calculates the sum of one column
void PrintArray(TwoArray structure);
// This function prints the values stored in the table by row
void PrintColumnSums(TwoArray structure);
// This function prints the sum of the columns in the structure
int SumCols(TwoArray structure, int colNum);
// This function returns the sum of
// structure.table[0..rowsFilled][colNum]

int main ()
{
    TwoArray structure;

    // Number of rows and columns is prompted for and read
    cout << "Enter the number of rows and the number of columns"
    cin >> structure.rowsFilled >> structure.colsFilled;
// Values are read in by row
cout << "Enter the data one row per line" << endl;
for (int rows = 0; rows < structure.rowsFilled; rows++)
    for (int cols = 0; cols < structure.colsFilled; cols++)
        cin >> structure.table[rows][cols];
PrintArray(structure);
PrintRowsSums(structure);
PrintColumnSums(structure);
return 0;
}
```

输出：

```
Enter the number of rows and the number of columns
4 5
Enter the data one row per line
1 2 3 4 5
5 4 3 2 1
6 7 8 9 0
0 9 8 7 6
    1   2   3   4   5
1   5   4   3   2   1
5   7   3   8   2   1
6   4   7   9   0   0
Sums  9   8   7   6
Row 0: 15
Row 1: 15
Row 2: 30
Row 3: 30
Column Sums
Column 0: 12
Column 1: 22
Column 2: 22
Column 3: 22
Column 4: 12
```

- 11.6.1 编写一个嵌套 for 循环，输出练习 11.4.2 中声明的 `allTemps` 数组的内容，每行输出一天的 24 个温度，共 366 行天数。（第 559–560 页）
- 11.6.2 按索引访问二维数组的过程称为什么？（第 554 页）
- 11.6.3 访问二维数组的四种模式是什么？（第 554 页）
- 11.6.4 编写一个嵌套 for 循环，输出练习 11.4.2 中声明的 `allTemps` 数组在 366 天内的平均每小时温度，每行输出一个平均每小时温度，共 24 行小时。（第 559–560 页）
- 11.6.5 为井字棋棋盘编写一个二维数组声明，其中空方格表示为 O，带 X 的方格表示为 1，带 O 的方格表示为 2，且不使用赋值语句进行初始化，棋盘状态如下：（第 560–561 页）

| X | O | O |
|---|---|---|
| 空 | X | 空 |
| X | 空 | O |

## 11.7 定义二维数组的另一种方式

我们之前暗示过，二维数组可以视为数组的数组。C++ 支持这种观点，因为一维数组的组件不必是原子的。组件本身可以是结构化的——结构体、类对象（我们将在第 12 章介绍），甚至是数组。例如，我们的 hiTemp 数组可以声明如下：

```
typedef int WeekType[7]; // Array type for 7 temperature readings
WeekType hiTemp[52]; // Array of 52 WeekType arrays
```

使用此声明后，hiTemp 数组的 52 个组件是类型为 WeekType 的一维数组。换句话说，hiTemp 有两个维度。我们可以将每一行作为一个实体来引用：例如，hiTemp[2] 指的是第 2 周的温度数组。我们也可以通过指定两个索引来访问 hiTemp 的每个单独组件：例如，hiTemp[2][0] 访问第 2 周第一天的温度。

我们以哪种方式声明二维数组重要吗？对 C++ 来说不重要。选择应基于可读性和可理解性。有时，如果在单个声明中指定两个索引，数据的特征会显示得更清晰。在其他时候，如果先将一个维度定义为一维数组类型，代码会更清晰。

以下示例展示了将二维数组定义为数组的数组有利的情况。如果行首先被定义为一维数组类型，那么每一行都可以传递给一个参数为相同类型的一维数组的函数。例如，以下函数计算并返回类型为 WeekType 的数组中的最大值。

```
int Maximum(const WeekType data )
// Post: Function return value is the maximum value in data[0..6]
{
    int max; // Temporary max value
    int index; // Loop control and index variable

    max = data[0];
    for (index = 1; index < 7; index++)
        if (data[index] > max)
            max = data[index];
    return max;
}
```

我们对 hiTemp 的两部分声明允许我们使用 hiTemp 的一个组件来调用 Maximum，如下所示：

```
highest = Maximum(hiTemp[20]);
```

hiTemp 的第 20 行被传递给 Maximum，它将其视为任何其他类型为 WeekType 的一维数组（参见图 11.15）。将行作为参数传递是有意义的，因为行和函数参数都是同一命名类型 WeekType。

将 hiTemp 声明为数组的数组后，我们可以使用以下代码输出一年中每周的最高温度：

```
cout << " Week Maximum" << endl
     << "Number Temperature" << endl;
```

