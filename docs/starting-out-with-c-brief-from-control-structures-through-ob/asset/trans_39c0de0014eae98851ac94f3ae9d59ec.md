

## Checkpoint

- 7.14 给定以下数组定义

```
double array1[4] = {1.2, 3.2, 4.2, 5.2};
double array2[4];
```

以下语句能否正常工作？如果不能，为什么？

```
array2 = array1;
```

- 7.15 当将数组名传递给函数时，实际传递的是什么？

- 7.16 当用作函数参数时，数组是按值传递的吗？

- 7.17 以下程序的输出是什么？（您可能需要查阅附录 A 中的 ASCII 表。）

```
#include <iostream>
using namespace std;

// Function prototypes
void fillArray(char [], int);
void showArray(char [], int);

int main ()
{
    const int SIZE = 8;
    char prodCode[SIZE] = {'0', '0', '0', '0', '0', '0', '0', '0'};

    fillArray(prodCode, SIZE);
    showArray(prodCode, SIZE);
    return 0;
}

// Definition of function fillArray.
// (Hint: 65 is the ASCII code for 'A')
void fillArray(char arr[], int size)
{
    char code = 65;
    for (int k = 0; k < size; code++, k++)
        arr[k] = code;
}

// Definition of function showArray.
void showArray(char codes[], int size)
{
    for (int k = 0; k < size; k++)
        cout << codes[k];
    cout << endl;
}
```

- 7.18 以下程序骨架完成后，将提示用户输入 10 个整数，并将其存储在数组中。您必须编写的函数 avgArray 用于计算并返回输入数字的平均值。

```
#include <iostream>
using namespace std;

// Write your function prototype here

int main()
{
    const int SIZE = 10;
    int userNums[SIZE];

    cout << "Enter 10 numbers: ";
    for (int count = 0; count < SIZE; count++)
    {
        cout << "Enter " << (count + 1) << ": ";
        cin >> userNums[count];
    }
    cout << "The average of those numbers is ";
    cout << avgArray(userNums, SIZE) << endl;

    return 0;
}

// Write the function avgArray here.
//
```

## 7.8 二维数组

概念：二维数组就像几个相同的数组组合在一起。它适用于存储多组数据。

数组适用于存储和处理一组数据。然而，有时需要处理多组数据。例如，在一个成绩平均程序中，老师可能会将一名学生的所有考试成绩记录在一个 double 数组中。如果老师有 30 名学生，这意味着她需要 30 个 double 数组来记录整个班级的成绩。然而，与其定义 30 个单独的数组，不如定义一个二维数组。

您迄今学习的数组都是一维数组。它们被称为一维数组，因为它们只能容纳一组数据。二维数组（有时称为 2D 数组）可以容纳多组数据。最好将二维数组视为具有行和列的元素，如图 7-16 所示。此图显示了一个考试成绩数组，包含三行四列。

### 图 7-16

| | 列 0 | 列 1 | 列 2 | 列 3 |
|---|---|---|---|---|
| 行 0 | scores[0][0] | scores[0][1] | scores[0][2] | scores[0][3] |
| 行 1 | scores[1][0] | scores[1][1] | scores[1][2] | scores[1][3] |
| 行 2 | scores[2][0] | scores[2][1] | scores[2][2] | scores[2][3] |

图 7-16 中描绘的数组有三行（编号 0 到 2）和四列（编号 0 到 3）。数组中总共有 12 个元素。

要定义二维数组，需要两个大小说明符。第一个用于行数，第二个用于列数。以下是定义具有三行四列的二维数组的示例：

```
double scores[3][4];
```

第一个大小说明符指定行数，第二个大小说明符指定列数。请注意，每个数字都包含在自己的方括号中。

处理二维数组中的数据时，每个元素都有两个下标：一个用于行，另一个用于列。在上面定义的 scores 数组中，第 0 行的元素引用如下：

```
scores[0][0]
scores[0][1]
scores[0][2]
scores[0][3]
```

第 1 行的元素为

```
scores[1][0]
scores[1][1]
scores[1][2]
scores[1][3]
```

第 2 行的元素为

```
scores[2][0]
scores[2][1]
scores[2][2]
scores[2][3]
```

带下标的引用在程序中使用方式与单维数组元素的引用相同，只不过现在使用两个下标。第一个下标表示行位置，第二个下标表示列位置。例如，以下语句将值 92.25 赋给 scores 数组中第 2 行第 1 列的元素：

```
scores[2][1] = 92.25;
```

以下语句显示第 0 行第 2 列的元素：

```
cout << scores[0][2];
```

遍历二维数组中每个元素的程序通常使用嵌套循环。程序 7-18 是一个示例。

### 程序 7-18

```
// This program demonstrates a two-dimensional array.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    const int NUM_DIVS = 3; // Number of divisions
    const int NUM_QTRS = 4; // Number of quarters
    double sales[NUM_DIVS][NUM_QTRS]; // Array with 3 rows and 4 columns.
    double totalSales = 0; // To hold the total sales.
    int div, qtr; // Loop counters.

    cout << "This program will calculate the total sales of\n";
    cout << "all the company's divisions.\n";
    cout << "Enter the following sales information:\n\n";
    // Nested loops to fill the array with quarterly
    // sales figures for each division.
    for (div = 0; div < NUM_DIVS; div++)
    {
        for (qtr = 0; qtr < NUM_QTRS; qtr++)
        {
            cout << "Division " << (div + 1);
            cout << ", Quarter " << (qtr + 1) << ": $";
            cin >> sales[div][qtr];
        }
        cout << endl; // Print blank line.
    }

    // Nested loops used to add all the elements.
    for (div = 0; div < NUM_DIVS; div++)
    {
        for (qtr = 0; qtr < NUM_QTRS; qtr++)
            totalSales += sales[div][qtr];
    }

    cout << fixed << showpoint << setprecision(2);
    cout << "The total sales for the company are: $";
    cout << totalSales << endl;
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

这个程序将计算公司所有分部的总销售额。
请输入以下销售数据：

分部 1，第 1 季度：$31569.45 [Enter]
分部 1，第 2 季度：$29654.23 [Enter]
分部 1，第 3 季度：$32982.54 [Enter]
分部 1，第 4 季度：$39651.21 [Enter]

分部 2，第 1 季度：$56321.02 [Enter]
分部 2，第 2 季度：$54128.63 [Enter]
分部 2，第 3 季度：$41235.85 [Enter]
分部 2，第 4 季度：$54652.33 [Enter]

分部 3，第 1 季度：$29654.35 [Enter]
分部 3，第 2 季度：$28963.32 [Enter]
分部 3，第 3 季度：$25353.55 [Enter]
分部 3，第 4 季度：$32615.88 [Enter]
公司的总销售额为：$456782.34

初始化二维数组时，将每行的初始化列表放在一组花括号中很有帮助。以下是示例：

```
int hours[3][2] = {{8, 5}, {7, 9}, {6, 3}};
```

相同的定义也可以写成：

```
int hours[3][2] = {{8, 5},
                       {7, 9},
                       {6, 3}};
```

无论哪种情况，值都按以下方式赋给 hours：

```
hours[0][0] is set to 8
hours[0][1] is set to 5
hours[1][0] is set to 7
hours[1][1] is set to 9
hours[2][0] is set to 6
hours[2][1] is set to 3
```

图 7-17 说明了初始化。

### 图 7-17

| | 列 0 | 列 1 |
|---|---|---|
| 行 0 | 8 | 5 |
| 行 1 | 7 | 9 |
| 行 2 | 6 | 3 |

用于括起每行初始化列表的额外花括号是可选的。以下两条语句执行相同的初始化：

```
int hours[3][2] = {{8, 5}, {7, 9}, {6, 3}};
```

```
int hours[3][2] = {8, 5, 7, 9, 6, 3};
```

然而，由于额外的花括号在视觉上分隔了每一行，因此使用它们是个好主意。此外，花括号使您能够在不省略后续行初始化符的情况下，省略某一行中的初始化符。例如，请看以下数组定义：

```
int table[3][2] = {{1}, {3, 4}, {5}};
```

table[0][0] 初始化为 1，table[1][0] 初始化为 3，table[1][1] 初始化为 4，table[2][0] 初始化为 5。table[0][1] 和 table[2][1] 未初始化。由于某些数组元素已初始化，这两个元素会自动设置为零。

