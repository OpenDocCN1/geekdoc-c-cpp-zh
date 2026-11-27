

## 图 5-12 计算运行总计的逻辑

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_298_0.png)

当循环结束时，累加器将包含循环读取的数字的总和。请注意，流程图的第一步是将累加器变量设置为 0。这是一个关键步骤。每次循环读取一个数字时，它都会将其添加到累加器中。如果累加器初始值不是 0，那么当循环结束时，它将不会包含正确的总和。

让我们看看一个计算运行总计的程序。程序 5-12 通过获取每日销售数据作为输入，并在收集过程中计算运行总计，来计算公司一段时间内的总销售额。

## 程序 5-12

```
1 // This program takes daily sales figures over a period of time
2 // and calculates their total.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9    int days; // Number of days
10   double total = 0.0; // Accumulator, initialized with 0
11
12   // Get the number of days.
13   cout << "For how many days do you have sales figures? "; (program continues)
cin >> days;
// Get the sales for each day and accumulate a total.
for (int count = 1; count <= days; count++)
{
   double sales;
   cout << "Enter the sales for day " << count << ": ";
   cin >> sales;
   total += sales; // Accumulate the running total.
}
// Display the total sales.
cout << fixed << showpoint << setprecision(2);
cout << "The total sales are $" << total << endl;
return 0;
}
```

## 程序输出，示例输入以粗体显示

```
For how many days do you have sales figures? 5 [Enter]
Enter the sales for day 1: 489.32 [Enter]
Enter the sales for day 2: 421.65 [Enter]
Enter the sales for day 3: 497.89 [Enter]
Enter the sales for day 4: 532.37 [Enter]
Enter the sales for day 5: 506.92 [Enter]
The total sales are $2448.15
```

让我们更仔细地看看这个程序。第 9 行定义 days 变量，用于保存我们有销售数据的天数。第 10 行定义 total 变量，用于保存总销售额。因为 total 是累加器，所以它初始化为 0.0。

在第 14 行，用户输入他或她有销售数据的天数。该数字被赋值给 days 变量。接下来，第 17 到 23 行的 for 循环执行。在循环的初始化表达式中，即第 17 行，定义变量 count 并将其初始化为 1。测试表达式指定，只要 count 小于或等于 days，循环就会重复。更新表达式在每次循环迭代结束时将 count 加 1。

第 19 行定义一个名为 sales 的变量。因为该变量在循环体中定义，所以其作用域仅限于循环。在每次循环迭代期间，用户输入特定日期的销售金额，该金额被赋值给 sales 变量。这是在第 21 行完成的。然后，在第 22 行，sales 的值被添加到 total 变量的现有值中。（请注意，第 22 行不是将 sales 赋值给 total，而是将 sales 添加到 total。换句话说，这一行会按 sales 中的金额增加 total。）

因为 total 最初被赋值为 0.0，所以在循环的第一次迭代后，total 将被设置为与 sales 相同的值。在随后的每次迭代后，total 将按 sales 中的金额增加。循环结束后，total 将包含输入的所有每日销售数据的总和。现在应该清楚为什么在循环执行前将 0.0 赋值给 total 了。如果 total 从任何其他值开始，总和将是不正确的。

## 5.8 哨兵值

**概念：** 哨兵值是一个特殊值，用于标记一系列值的结束。

前一节中的程序 5-12 要求用户预先知道他或她希望输入销售数据的天数。有时，用户有一个非常长的列表，不知道其中有多少项。在其他情况下，用户可能正在输入多个列表，要求对每个列表中的每一项进行计数是不切实际的。

在这些情况下可以使用的一种技术是要求用户在列表末尾输入一个哨兵值。*哨兵值*是一个特殊值，不会被误认为是列表的成员，并表示没有更多值要输入。当用户输入哨兵值时，循环终止。

程序 5-13 计算足球队在一系列比赛中获得的总积分。它允许用户输入一系列比赛积分，然后输入 -1 来表示列表结束。

## 程序 5-13

```
// This program calculates the total number of points a
// soccer team has earned over a series of games. The user
// enters a series of point values, then -1 when finished.
#include <iostream>
using namespace std;

int main()
{
   int game = 1, // Game counter
      points, // To hold a number of points
      total = 0; // Accumulator

   cout << "Enter the number of points your team has earned\n";
   cout << "so far in the season, then enter -1 when finished.\n\n";
   cout << "Enter the points for game " << game << ": ";
   cin >> points;

   while (points != -1)
   {
      total += points;
      game++;
      cout << "Enter the points for game " << game << ": ";
      cin >> points;
   }

   cout << "\nThe total points are " << total << endl;
   return 0;
}
```

## 程序 5-13（续）

## 程序输出，示例输入以粗体显示

```
Enter the number of points your team has earned
so far in the season, then enter -1 when finished.

Enter the points for game 1: 7 [Enter]
Enter the points for game 2: 9 [Enter]
Enter the points for game 3: 4 [Enter]
Enter the points for game 4: 6 [Enter]
Enter the points for game 5: 8 [Enter]
Enter the points for game 6: -1 [Enter]

The total points are 34
```

值 -1 被选为本程序中的哨兵值，因为球队不可能得到负分。请注意，该程序在第 18 行执行预读以获取第一个值。这样，如果用户将 -1 作为第一个值输入，循环就可以立即终止。还要注意，哨兵值不包含在运行总计中。

## 5.9 使用循环从文件读取数据

> **概念：** 使用流提取运算符从文件读取值时，该运算符返回一个 true 或 false 值，指示是否成功读取了该值。可以使用此返回值来检测是否已到达文件末尾。

可以使用循环读取文件中存储的项目。例如，假设文件 numbers.txt 存在并包含以下内容。

- 8
- 7
- 3
- 9
- 12

如您所见，文件中存储了五个数字。程序 5-14 使用循环读取这五个数字并在屏幕上显示它们。

## 程序 5-14

```
// This program displays five numbers in a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile; // File stream object
int number; // To hold a value from the file
int count = 1; // Loop counter, initialized with 1
inputFile.open("numbers.txt"); // Open the file.
if (!inputFile) // Test for errors.
    cout << "Error opening file.\n";
else
{
    while (count <= 5)
    {
        inputFile >> number; // Read a number.
        cout << number << endl; // Display the number.
        count++; // Increment the counter.
    }
    inputFile.close(); // Close the file.
}
return 0;
}
```

然而，这个程序是有限的，因为它依赖于文件中存储了五个数字。如果文件包含少于五个数字，将发生错误，因为程序将尝试读取文件末尾之后的内容。如果文件中存储了多于五个数字，程序只会显示前五个。在许多情况下，文件中存储的项目的确切数量是未知的，程序必须有一种方法来检测文件末尾。幸运的是，您可以使用 >> 运算符来做到这一点。

流提取运算符 (>>) 不仅从文件读取数据，还返回一个值，指示数据是否成功读取。如果运算符返回 true，则成功读取了一个值。如果运算符返回 false，则表示没有从文件中读取任何值。例如，请看以下代码。

```
if (inputFile >> number)
{
    // Data was successfully read from the file.
    cout << "The data read from the file is " << number << endl;
}
else
    // No data was read from the file.
    cout << "Could not read an item from the file.\n";
```

请注意，从文件读取项目的语句也用作 if 语句中的条件表达式：

```
if (inputFile >> number)
```

此语句执行两项操作：

- 1. 它使用表达式 inputFile >> number 从文件读取一个项目，并将该项目存储在 number 变量中。如果成功读取了该项目，>> 运算符返回 true，否则返回 false。
- 2. 它测试流提取运算符返回的值。

