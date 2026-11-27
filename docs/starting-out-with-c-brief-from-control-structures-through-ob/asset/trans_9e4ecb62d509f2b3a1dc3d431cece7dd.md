

你可以在循环中使用流提取运算符的返回值来确定何时到达文件末尾。下面是一个示例：

```
while (inputFile >> number)
{
    cout << number << endl;
}
```

因为>>运算符返回的值控制着循环，所以它将从文件中读取项目，直到到达文件末尾。

程序5-15是程序5-14的修改版。然而，这个程序不再读取文件中的前五个项目，而是读取文件中的所有项目，无论有多少个。

## 程序 5-15

```
1 // This program displays all of the numbers in a file.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
6 int main()
7 {
8     ifstream inputFile; // File stream object
9     int number; // To hold a value from the file
10
11     inputFile.open("numbers.txt"); // Open the file.
12     if (inputFile) // Test for errors.
13     {
14         cout << "Error opening file.\n";
15     }
16     else
17     {
18         while (inputFile >> number) // Read a number
19         {
20             cout << number << endl; // Display the number.
21         }
22         inputFile.close(); // Close the file.
23     }
24     return 0;
25 }
```

## 检查点

- 5.12 编写一个for循环，重复七次，提示用户输入一个数字。循环还应计算输入数字的总和。

- 5.13 在以下程序段中，哪个变量是计数器变量，哪个变量是累加器变量？

```
int a, x, y = 0;
for (x = 0; x < 10; x++)
{
    cout << "Enter a number: ";
    cin >> a;
    y += a;
}
cout << "The sum of those numbers is " << y << endl;
```

- 5.14 选择哨兵值时为什么要小心？

- 5.15 你将如何修改程序5-13，使任何负值都成为哨兵值？

- 5.16 假设存在一个名为values.txt的文件，其中包含一系列数字，每行一个数字。还假设程序可以成功执行以下语句来打开文件：

```
ifstream inputFile;
inputFile.open("values.txt");
```

编写一个循环，从文件中读取每个数字并在屏幕上显示每个数字。

## 5.10 软件工程聚焦：决定使用哪种循环

### 概念：虽然大多数重复算法都可以用三种循环中的任何一种来编写，但每种循环在不同情况下效果最好。

三种C++循环各自适用于不同的情况。以下是每种循环应使用时机的简要总结。

- while循环。while循环是一个条件循环，这意味着只要特定条件存在，它就会重复。它也是一个预测试循环，因此在不希望循环在条件从一开始就为假时进行迭代的情况下非常理想。例如，验证已读取的输入以及读取由哨兵值终止的数据列表，都是while循环的良好应用。

- do-while循环。do-while循环也是一个条件循环。然而，与while循环不同，do-while是一个后测试循环。它在始终希望循环至少迭代一次的情况下非常理想。do-while循环是重复菜单的良好选择。

- for循环。for循环是一个预测试循环，具有用于初始化、测试和更新的内置表达式。这些表达式使得使用计数器变量来控制循环执行的迭代次数非常方便。初始化表达式可以将计数器变量初始化为起始值，测试表达式可以测试计数器变量以确定它是否保持最大值，更新表达式可以递增计数器变量。for循环在确切的迭代次数已知的情况下非常理想。

## 5.11 嵌套循环

### 概念：位于另一个循环内部的循环称为嵌套循环。

嵌套循环是出现在另一个循环内部的循环。时钟是一个像嵌套循环一样工作的良好示例。秒针、分针和时针都围绕时钟表盘旋转。然而，时针每旋转12圈，分针才旋转一圈。而且，秒针需要旋转60圈，分针才能旋转一圈。这意味着，每当时针完成一圈旋转时，秒针已经旋转了720次。

下面是一个带有for循环的程序段，它部分模拟了数字时钟。它显示0到59的秒数：

```cpp
cout << fixed << right;
cout.fill('0');
for (int seconds = 0; seconds < 60; seconds++)
    cout << setw(2) << seconds << endl;
```

> **注意**：cout的fill成员函数更改填充字符，默认情况下为空格。在上面的程序段中，fill函数会在所有个位数前打印一个零。

我们可以添加一个分钟变量，并将上面的循环嵌套在另一个循环内，该循环遍历60分钟：

```cpp
cout << fixed << right;
cout.fill('0');
for (int minutes = 0; minutes < 60; minutes++)
    for (int seconds = 0; seconds < 60; seconds++)
    {
        cout << setw(2) << minutes << ":";
        cout << setw(2) << seconds << endl;
    }
```

为了使模拟时钟完整，可以添加另一个变量和循环来计算小时：

```cpp
cout << fixed << right;
cout.fill('0');
for (int hours = 0; hours < 24; hours++)
{
    for (int minutes = 0; minutes < 60; minutes++)
    {
        for (int seconds = 0; seconds < 60; seconds++)
        {
            cout << setw(2) << hours << ":";
            cout << setw(2) << minutes << ":";
            cout << setw(2) << seconds << endl;
        }
    }
}
```

前一个程序段的输出如下：

```
00:00:00
00:00:01
00:00:02
.
.
.
(The program will count through each second of 24 hours.)
.
23:59:59
```

最内层循环将为中间循环的每次迭代迭代60次。中间循环将为最外层循环的每次迭代迭代60次。当最外层循环迭代24次时，中间循环将迭代1,440次，最内层循环将迭代86,400次！

模拟时钟示例涉及关于嵌套循环的几个要点：

- 内层循环将为外层循环的每次迭代完成其所有迭代。
- 内层循环完成其迭代的速度比外层循环快。
- 要获取嵌套循环的总迭代次数，请将所有循环的迭代次数相乘。

程序5-16是另一个测试平均分程序。它询问学生人数和每个学生的测试分数数量。行26到33中的嵌套内层循环为一个学生询问所有测试分数，每个测试分数迭代一次。行23到37中的外层循环为每个学生迭代一次。

```cpp
// This program averages test scores. It asks the user for the
// number of students and the number of test scores per student.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int numStudents, // Number of students
       numTests;    // Number of tests per student
   double total,    // Accumulator for total scores
          average;  // Average test score

   // Set up numeric output formatting.
   cout << fixed << showpoint << setprecision(1);

   // Get the number of students.
   cout << "This program averages test scores.\n";
   cout << "For how many students do you have scores? ";
   cin >> numStudents;

   // Get the number of test scores per student.
   cout << "How many test scores does each student have? ";
   cin >> numTests;

   // Determine each student's average score.
   for (int student = 1; student <= numStudents; student++)
   {
      total = 0;     // Initialize the accumulator.
      for (int test = 1; test <= numTests; test++)
      {
         double score;   // To hold a score
         cout << "Enter score " << test << " for ";
         cout << "student " << student << ": ";
      }
   }
```

