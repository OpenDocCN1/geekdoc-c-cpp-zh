

## 将二维数组传递给函数

程序 7-19 演示了将二维数组传递给函数。当将二维数组传递给函数时，参数类型必须包含列数的大小说明符。以下是来自程序 7-19 的函数 showArray 的头部：

void showArray(int array[][COLS], int rows);

COLS 是一个全局命名常量，设置为 4。该函数可以接受任何二维整数数组，只要它包含四列。在程序中，函数显示两个独立数组的内容。

## 程序 7-19

```
// This program demonstrates accepting a 2D array argument.
#include <iostream>
#include <iomanip>
using namespace std;
// Global constants
const int COLS = 4; // Number of columns in each array
const int TBL1_ROWS = 3; // Number of rows in table1
const int TBL2_ROWS = 4; // Number of rows in table2
void showArray(int [][COLS], int); // Function prototype
int main()
{
   int table1[TBL1_ROWS][COLS] = {{1, 2, 3, 4},
                                   {5, 6, 7, 8},
                                   {9, 10, 11, 12}};
   int table2[TBL2_ROWS][COLS] = {{10, 20, 30, 40},
                                  {50, 60, 70, 80},
                                  {90, 100, 110, 120},
                                  {130, 140, 150, 160}};
   cout << "The contents of table1 are:\n";
   showArray(table1, TBL1_ROWS);
   cout << "The contents of table2 are:\n";
   showArray(table2, TBL2_ROWS);
   return 0;
}
/****************************
 * Function Definition for   *
 * showArray                 *
 * The first argument is a two-dimensional *
 * int array with COLS       *
 * columns. The second argument, rows,     *
 * specifies the number of *
 * rows in the array. The function displays the array's contents. *
 ****************************/
void showArray(int array[][COLS], int rows)
{
   for (int x = 0; x < rows; x++)
   {
      for (int y = 0; y < COLS; y++)
      {
          cout << setw(4) << array[x][y] << " ";
      }
      cout << endl;
   }
}
```

```
Program Output
The contents of table1 are:
1 2 3 4
5 6 7 8
9 10 11 12
The contents of table2 are:
10 20 30 40
50 60 70 80
90 100 110 120
130 140 150 160
```

C++ 要求在函数原型和头部中指定列数，这是由于二维数组在内存中的存储方式。一行紧跟另一行，如图 7-18 所示。

### 图 7-18

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_442_0.png)

当编译器为访问二维数组的元素生成代码时，它需要知道内存中行之间相隔多少字节。列数是此计算中的关键因素。

## 求二维数组中所有元素的和

要对二维数组中的所有元素求和，可以使用一对嵌套循环将每个元素的内容添加到累加器中。以下代码是一个示例。

```
const int NUM_ROWS = 5; // Number of rows
const int NUM_COLS = 5; // Number of columns
int total = 0; // Accumulator
int numbers[NUM_ROWS][NUM_COLS] = {{2, 7, 9, 6, 4},
    {6, 1, 8, 9, 4},
    {4, 3, 7, 2, 9},
    {9, 9, 0, 3, 1},
    {6, 2, 7, 4, 1}};

// Sum the array elements.
for (int row = 0; row < NUM_ROWS; row++)
{
   for (int col = 0; col < NUM_COLS; col++)
      total += numbers[row][col];
}
// Display the sum.
cout << "The total is " << total << endl;
```

## 求二维数组每行的和

有时您可能需要计算二维数组中每一行的和。例如，假设一个二维数组用于保存一组学生的一组考试成绩。数组中的每一行都是一个学生的一组考试成绩。要获得学生考试成绩的和（也许为了计算平均值），您使用一个循环来添加一行中的所有元素。以下代码显示了一个示例。

```
const int NUM_STUDENTS = 3;    // Number of students
const int NUM_SCORES = 5;      // Number of test scores
double total;                  // Accumulator is set in the loops
double average;                // To hold each student's average
double scores[NUM_STUDENTS][NUM_SCORES] = {{88, 97, 79, 86, 94},
                                           {86, 91, 78, 79, 84},
                                           {82, 73, 77, 82, 89}};
```

```
// Get each student's average score.
for (int row = 0; row < NUM_STUDENTS; row++)
{
    // Set the accumulator.
    total = 0;

    // Sum a row.
    for (int col = 0; col < NUM_SCORES; col++)
        total += scores[row][col];

    // Get the average.
    average = total / NUM_SCORES;

    // Display the average.
    cout << "Score average for student "
         << (row + 1) << " is " << average << endl;
}
```

请注意，用作累加器的 total 变量在内部循环执行前刚好被设置为零。这是因为内部循环对一行的元素求和并将和存储在 total 中。因此，total 变量必须在内部循环的每次迭代之前设置为零。

## 求二维数组每列的和

有时您可能需要计算二维数组中每一列的和。在前一个示例中，二维数组用于保存一组学生的一组考试成绩。假设您希望计算每个考试成绩的班级平均分。为此，您计算数组中每一列的平均值。这是通过一组嵌套循环完成的。外部循环控制列下标，内部循环控制行下标。内部循环计算一列的和，该和存储在累加器中。以下代码演示了这一点。

```
const int NUM_STUDENTS = 3; // Number of students
const int NUM_SCORES = 5; // Number of test scores
double total; // Accumulator is set in the loops
double average; // To hold each score's class average
double scores[NUM_STUDENTS][NUM_SCORES] = {{88, 97, 79, 86, 94},
                                           {86, 91, 78, 79, 84},
                                           {82, 73, 77, 82, 89}};

// Get the class average for each score.
for (int col = 0; col < NUM_SCORES; col++)
{
   // Reset the accumulator.
   total = 0;

   // Sum a column.
   for (int row = 0; row < NUM_STUDENTS; row++)
      total += scores[row][col];

   // Get the average.
   average = total / NUM_STUDENTS;

   // Display the class average.
   cout << "Class average for test " << (col + 1)
        << " is " << average << endl;
}
```

## 7.9 字符串数组

**概念：** 字符的二维数组可用作字符串数组。

因为字符串存储在一维字符数组中，所以字符串数组将是一个二维字符数组。图 7-19 描绘了这样的数组。

### 图 7-19

```
char scientists[4][9] = {"Galileo",
                         "Kepler",
                         "Newton",
                         "Einstein"};
```

| G | a | l | i | l | e | o | \0 |   |
|---|---|---|---|---|---|---|---|---|
| K | e | p | l | e | r | \0 |   |   |
| N | e | w | t | o | n | \0 |   |   |
| E | i | n | s | t | e | i | n | \0 |

上述数组中最长的字符串为九个字符（包括空终止符），因此数组必须有九列。字符串少于九个字符的行将有未使用的元素。

正如数组名代表数组的地址一样，仅带行下标的二维数组表示该行的地址。例如，在上面定义的数组中，scientists[0] 表示第 0 行的地址，scientists[1] 表示第 1 行的地址，依此类推。以下 cout 语句将在屏幕上显示字符串“Einstein”：

```
cout << scientists[0];
```

同样，以下循环将显示数组中的所有名称：

```
for (int count = 0; count < 4; count++)
   cout << scientists[count] << endl;
```

程序 7-20 使用二维字符数组保存月份名称，并使用一维整数数组保存每个月的天数。

## 程序 7-20

```
// This program displays the number of days in each month.
#include <iostream>
using namespace std;

int main()
{
   const int NUM_MONTHS = 12; // The number of months
   const int STRING_SIZE = 10; // Maximum size of each string

   // Array with the names of the months
   char months[NUM_MONTHS][STRING_SIZE] =
   { "January", "February", "March",
     "April", "May", "June",
     "July", "August", "September",
     "October", "November", "December" };

   // Array with the number of days in each month
   int days[NUM_MONTHS] = {31, 28, 31, 30,
                           31, 30, 31, 31,
                           30, 31, 30, 31};

   // Display the months and their numbers of days.
   for (int count = 0; count < NUM_MONTHS; count++)
   {
      cout << months[count] << " has ";
      cout << days[count] << " days.\n";
   }
   return 0;
}
```

