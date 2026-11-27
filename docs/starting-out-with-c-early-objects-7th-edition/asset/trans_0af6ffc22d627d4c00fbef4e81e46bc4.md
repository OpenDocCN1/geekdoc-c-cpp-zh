

有时你需要计算二维数组中每一行的总和。例如，假设一个二维数组用于保存一组学生的考试成绩。数组中的每一行都是一个学生的一组成绩。要计算每个学生的总分，你需要使用嵌套循环。内层循环用于累加一个学生的成绩。外层循环对每个学生执行一次。以下代码显示了一个示例。

```python
count = int(input("Number of students: "))
number_of_tests = int(input("Number of tests: "))
scores = [[0] * number_of_tests for i in range(count)]
# Accumulate a given student's total score
total = 0
for row in range(len(scores)):
    total = sum(scores[row][:number_of_tests])
    average = total / number_of_tests
    print("Average score is", average)
# Compute and display the average for each student
for row in range(len(scores)):
    # Accumulate a given student's total score
    total = 0
    for column in range(len(scores[row])):
        total += scores[row][column]
    average = total / len(scores[row])
    print("Average score for student", row, "is", average)
```

## 对二维数组的列求和

有时你可能需要计算二维数组中每一列的总和。使用前一个示例中的考试成绩数组，假设你希望计算每次测试的班级平均分。为此，你必须计算数组中每一列的平均分。与前一个示例一样，这是通过一组嵌套循环来完成的。然而，现在两个循环的顺序是相反的。内层循环用于累加一列中的所有成绩，即一次测试的所有成绩。外层循环对每次测试执行一次。以下代码说明了这一点。

```cpp
cout << setw(NUM_STUDENTS + 3)
     << "Number of students\n";
double total;        // Accumulator for total scores
int    test;         // Holds average score on
                     // each test
double average;      // Holds average score on
double scoreSum[NUM_STUDENTS] = { 88, 97, 79,
                                  86, 84,
                                  94, 62,
                                  99, 77, 76,
                                  70 };
// Display headings and display the class
// average for each test.
for (int test = 0; test < NUM_TESTS; test++)
{
    // Set the accumulator to 0 for this test's
    // total.
    total = 0;

    // Use a column
    for (int row = 0; row < NUM_STUDENTS; row++)
        total += scoreSum[row];   // Accumulate row

    // Compute and display the class average for this
    // test.
    average = total / NUM_STUDENTS;
    cout << "Average score for test "
         << (test + 1) << ": " << average << endl;
}
```

## 8.10 三个或更多维度的数组

概念：C++允许数组具有多个维度。

C++允许你创建具有几乎任意数量维度的数组。以下是一个三维（3D）数组定义示例：

```
double seats[10][20][30];
```

这个数组可以看作是三组五行，每行包含八个元素。例如，该数组可用于存储礼堂中座位的价格，该礼堂有三个座位区，每个区有五行，每行八个座位。

## 图 8-17 说明了将三维数组视为二维数组“页面”的概念。

![](img/c9f24889fd2f47832bbfd58a740f2229_873_0.png)

超过三个维度的数组难以可视化，但在某些编程问题中可能很有用。

在编写接受多维数组作为参数的函数时，必须在参数列表中明确说明除第一个维度之外的所有维度。如果此处定义的座位数组被传递给C++函数，其原型和函数头可能如下所示：

```
// Function prototype
void displaySeats(int [][5][8], int, int);

// Function header
void displaySeats(int [][5][8], int, int);
```

与一维数组和二维数组一样，如果使用typedef语句为数组类型创建别名，则可以简化参数列表。程序8-21演示了这一点，该程序使用座位数组存储剧院座位价格。用于填充数组的信息从文件中读取。区数、每个区的行数和每行的座位数等信息存储在全局常量中，而不是传递给函数。

## 程序 8-21

```cpp
// This program stores and displays theater seat prices.
// It demonstrates how to pass a 3-dimensional array to a function.
// The data is read in from a file.
// *****************************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

const int ROW_SECTIONS = 3,
ROWS_PER_SECTION = 5,
SEATS_IN_ROW = 6;

typedef double seatPrices[ROW_SECTIONS][ROWS_PER_SECTION][SEATS_IN_ROW];

// Function prototypes
void fillArray(seatPrices);
void showArray(seatPrices);

int main()
{
// Define 3-D array to hold seat prices
double seatPrices[ROW_SECTIONS][ROWS_PER_SECTION][SEATS_IN_ROW];

fillArray(seatPrices);
showArray(seatPrices);
return 0;
}

//****************************************************************
// fillArray
// * This function receives the address of a 3-D array *
// * and fills it with data read in from a file. *
// ****************************************************************/
void fillArray(seatPrices array)
{
ifstream dataIn;
dataIn.open("seats.dat");

if (!dataIn)
    cout << "Error opening file.\n";

else
{
    for (int section = 0; section < ROW_SECTIONS; section++)
        for (int row = 0; row < ROWS_PER_SECTION; row++)
            for (int seat = 0; seat < SEATS_IN_ROW; seat++)
                dataIn >> array[section][row][seat];

    dataIn.close();
}
}

/****************************** showArray ******************************/
/**
 * This function displays the contents of the 3-D
 * array of doubles whose address is passed to it.
 * ------------------------------------------------------------------*/
void showArray(seatPrices array)
{
    cout << fixed << showpoint << setprecision(2);

    for (int section = 0; section < ROW_SECTIONS; section++)
    {
        cout << "\n\nSection " << (section + 1);
        for (int row = 0; row < ROWS_PER_SECTION; row++)
        {
            for (int seat = 0; seat < SEATS_IN_ROW; seat++)
                cout << setw(4) << array[section][row][seat];
        }
        cout << endl;
    }
}
```

## 程序输出

| 第1区： | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|
| 第1行 | 18.00 | 18.00 | 18.00 | 25.00 | 18.00 | 18.00 | 18.00 | 18.00 | 18.00 | |
| 第2行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第3行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第4行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第5行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第6行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第7行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第8行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第9行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |
| 第10行 | 15.00 | 15.00 | 15.00 | 25.00 | 15.00 | 15.00 | 15.00 | 15.00 | 15.00 | |

| 第2区： | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|
| 第1行 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | |
| 第2行 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | |
| 第3行 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | |
| 第4行 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | |
| 第5行 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | 12.00 | |
| 第6行 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | |
| 第7行 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | |
| 第8行 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | |
| 第9行 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | |
| 第10行 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | |

| 第3区： | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|
| 第1行 | 8.00 | 8.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 8.00 | 8.00 | |
| 第2行 | 8.00 | 8.00 | 10.00 | 10.00 | 10.00 | 10.00 | 10.00 | 8.00 | 8.00 | |
| 第3行 | 5.00 | 5.00 | 8.00 | 8.00 | 8.00 | 8.00 | 8.00 | 5.00 | 5.00 | |
| 第4行 | 5.00 | 5.00 | 8.00 | 8.00 | 8.00 | 8.00 | 8.00 | 5.00 | 5.00 | |
| 第5行 | 5.00 | 5.00 | 8.00 | 8.00 | 8.00 | 8.00 | 8.00 | 5.00 | 5.00 | |
| 第6行 | 5.00 | 5.00 | 8.00 | 8.00 | 8.00 | 8.00 | 8.00 | 5.00 | 5.00 | |

## 检查点

8.19 定义一个名为grades的int二维数组。它应有30行和10列。

8.20 以下数组中有多少个元素？

```
double sales[4][4];
```

8.21 编写一条语句，将值56839.12赋给问题8.20中定义的sales数组的第一行第一列。

8.22 编写一条语句，显示问题8.20中定义的sales数组的最后一行最后一列的内容。

8.23 定义一个名为的二维数组

