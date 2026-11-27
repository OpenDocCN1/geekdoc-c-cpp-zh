

注意：在 C++ 中，当将普通变量传递给函数且其名称前带有 & 时，这意味着函数接收的是存储变量的内存地址的引用。然而，数组名本身就是一个内存地址。也就是说，它不保存值，而是保存数组在内存中的起始地址。因此，不应与数组名一起使用 &。

## 一些有用的数组函数

第 8.5 节向您介绍了诸如对数组求和以及查找数组中最高值和最低值等算法。现在我们可以编写通用函数来执行这些操作。程序 8-18 是程序 8-10 的修改版，它使用了函数 maxArray、getLargest 和 getSmallest。

Program 8-18

getLargest-

```cpp
// This program gets a set of sales data from the user
// and displays the total, average, highest, and lowest amounts.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
double sumArray (double[], int);
double getHighest(double[], int);
double getLowest(double[], int);

int main()
{
    const int NUM_DAYS = 7; // Number of days
    double sales[NUM_DAYS]; // Holds the week's sales amounts
    double total; // Holds the week's total sales
    double average; // Holds the average daily sales
    double highest; // Holds the highest daily sales
    double lowest; // Holds the lowest daily sales

    // Get the sales data
    cout << "Enter the sales for this week.\n";
    for (int day = 0; day < NUM_DAYS; day++)
    { cout << "Day " << (day + 1) << ": ";
        cin >> sales[day];
    }

    // Get total sales and compute average sales
    total = sumArray(sales, NUM_DAYS);
    average = total / NUM_DAYS;

    // Get highest and lowest sales amounts
    highest = getHighest(sales, NUM_DAYS);
    lowest = getLowest(sales, NUM_DAYS);

    // Display results
    cout << fixed << showpoint << setprecision(2) << endl;
    cout << "The total sales are ";
    cout << setw(9) << total << endl;
    cout << "The average sales amount is $";
    cout << setw(9) << average << endl;
    cout << "The highest sales amount is $";
    cout << setw(9) << highest << endl;
    cout << "The lowest sales amount is $";
    cout << setw(9) << lowest << endl;
}

************************************************************
*
* This function computes and returns the sum of the *
* values in the array whose address is passed to it. *
************************************************************
double sumArray(double array[], int size)
{
    double total = 0; // Accumulator

    for (int count = 0; count < size; count++)
        total += array[count];

    return total;
}
//**************************************************************
// Definition of function getHighest *
// This function finds and returns the largest value *
// in the array whose address is passed to it. *
//**************************************************************
double getHighest(double array[], int size)
{
    double highest = array[0];
    for (int count = 1; count < size; count++)
        if (array[count] > highest)
            highest = array[count];
    return highest;
}
//**************************************************************
// Definition of function getLowest *
// This function finds and returns the smallest value *
// in the array whose address is passed to it. *
//**************************************************************
double getLowest(double array[], int size)
{
    double lowest = array[0];
    for (int count = 1; count < size; count++)
        if (array[count] < lowest)
            lowest = array[count];
    return lowest;
}
```

程序输出（示例输入以粗体显示）
```
Enter the sales for this week.
Day 1: 2698.72[Enter]
Day 2: 2757.20[Enter]
Day 3: 2149.06[Enter]
Day 4: 2496.65[Enter]
Day 5: 1489.87[Enter]
Day 6: 1931.55[Enter]
Day 7: 2492.70[Enter]
The total sales amount is $ 11854.20
The average sales amount is $ 2110.34
The highest sales amount is $ 2757.20
The lowest sales amount is $ 1489.87
```

## 检查点

### 8.15 编写一个 typedef 语句，使名称成为可容纳 10 个整数的数组的别名。

### 8.16 当将数组名传递给函数时，实际传递的是什么？

### 8.17 以下程序的输出是什么？（您可能需要查阅附录 A 中的 ASCII 表。）

```cpp
#include <iostream>
using namespace std;

// Function prototypes
void fillArray(int [], int);
void showArray(const int [], int);

int main()
{
    char goAgain;
    do
    {
        char grade[5] = {'F', 'D', 'C', 'B', 'A'};
        int testScore;
        // ...
    }
    // Definition of function fillArray
    void fillArray(int scores[], int size)
    {
        for (int k = 0; k < size; k++)
        {
            cout << "Enter a test score: ";
            cin >> scores[k];
        }
    }
    // Definition of function showArray
    void showArray(const int scores[], int size)
    {
        for (int k = 0; k < size; k++)
        {
            cout << scores[k] << " ";
        }
        cout << endl;
    }
}
```

### 8.18 完成后，以下程序骨架将提示用户输入 10 个整数并将其存储在数组中。您必须编写的函数 avgArray 应计算并返回输入数字的平均值。

```cpp
// This program calculates...
#include <iostream>
using namespace std;
// Write the avgArray function prototype here.
int main()
{
int sum[ROW][COL] = 0;
for (int row = 0; row < ROW; row++)
for (int col = 0; col < COL; col++)
sum += board[row][col];
average = (double) sum / (ROW * COL);
printf("Average: %f\n", average);
return 0;
// Write the display function here.
}
```

## 8.9 二维数组

概念：二维数组就像几个相同的数组组合在一起。它适用于存储多组数据。

![](img/c9f24889fd2f47832bbfd58a740f2229_861_0.png)

### 二维数组

数组对于存储和处理一组数据很有用。然而，有时需要处理多组数据。例如，在成绩平均程序中，教师可能会将某个学生的所有考试成绩记录在一个 double 数组中。如果教师有 30 名学生，那么需要 30 个 double 数组来记录在线班级的成绩。然而，与其定义 30 个单独的数组，不如定义一个二维数组。

您迄今学习的数组称为一维数组，因为它们只能容纳一组数据。然而，C++ 允许数组（也称为 2D 数组）容纳多组数据。最好将二维数组视为具有行和列元素的表，如图 8-14 所示。

此图显示了一个包含三行四列的考试成绩数组。

请注意，三行的编号为 0 到 2，四列的编号为 0 到 3。数组中总共有 12 个元素。

### 图 8-14

| | 列 0 | 列 1 | 列 2 | 列 3 |
|---|---|---|---|---|
| 行 0 | score[0][0] | score[0][1] | score[0][2] | score[0][3] |
| 行 1 | score[1][0] | score[1][1] | score[1][2] | score[1][3] |
| 行 2 | score[2][0] | score[2][1] | score[2][2] | score[2][3] |

要定义二维数组，需要两个大小说明符：第一个用于行数，第二个用于列数。以下是一个包含三行四列的二维数组定义示例：

```cpp
double score[3][4];
```

![](img/c9f24889fd2f47832bbfd58a740f2229_862_0.png)

请注意，每个数字都包含在自己的括号中。

处理二维数组中的信息时，每个元素都有两个下标：一个用于行，另一个用于列。在 score 数组中，第 0 行的元素引用如下

```cpp
score[0][0]
score[0][1]
score[0][2]
score[0][3]
```

第 1 行的元素是

