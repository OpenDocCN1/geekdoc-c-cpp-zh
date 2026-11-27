

```
# validate the input
while (players < 0)
{
    cout << "*** please enter a positive number: ";
    players = int(input());
}
// Calculate the number of teams
numteams = players / teamsPerTeam;
// Calculate the number of leftover players
leftover = players % teamsPerTeam;
// Display the results
cout << "*** There will be " + str(numteams) + " teams with ";
cout << str(leftover) + " players left over.";
return 0;
```

带示例输入的程序输出以粗体显示

```
How many players do you want to play with?
Enter an integer between 10 and 150: **444**(Error)
Too many players! Max is 150 players.
Enter an integer between 10 and 150: **12**(Error)
Too many players! Max is 150 players.
Enter an integer between 10 and 150: **122**(Error)
Please enter a positive number: **442**(Error)
There will be 11 teams with 10 players left over.
```

## 检查点

5.2 在以下每个程序段中，“Sunday!”会打印多少次？

```
A)
int count = 1;
while (count <= 5)
{
    cout << "My favorite day is "
    cout << "Sunday!\n";
    count++;
}
```

```
B)
int count = 10;
while (count <= 5)
{
    cout << "My favorite day is "
    cout << "Sunday!\n";
    count++;
}
```

```
C)
int count = 1;
while (count <= 5)
{
    cout << "My favorite day is "
    cout << "Sunday!\n";
    count++;
}
```

```
D)
int count = 1;
while (count < 4)
    cout << "Programming is fun" << endl;
    count += 2;
cout << endl;
}
```

5.3 在检查点 5.2A 中，循环控制变量是什么？

5.4 编写输入验证循环，要求用户输入以下各项：

- A) 输入 1 到 4 之间的菜单选择。
- B) 输入 "Y"、"y"、"N" 或 "n"。

## 5.4 计数器

概念：计数器是一个变量，每次循环迭代时都会定期递增或递减。

有时，程序跟踪循环执行的迭代次数非常重要。例如，程序 5-5 显示一个包含 1 到 5 的数字及其平方的表，因此其循环必须迭代 5 次。

### 程序 5-5

```
// This program uses a while loop to display the numbers 1-10
// and their squares.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int MIN_VALUE = 1,    // Minimum value
             MAX_VALUE = 10;   // Maximum value

   int num = MIN_VALUE;        // Counter

   // Display the table headings.
   cout << "Number   Number Squared\n";
   cout << "-------------------------\n";

   while (num <= MAX_VALUE)
   {
      cout << num << "   " << (num * num) << endl;
      num++;   // Increment counter
   }
   return 0;
}
```

程序输出

| 数字 | 输出 |
| :--- | :--- |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |

在程序 5-4 中，循环控制变量 num 从 1 开始，每次循环递增一次。当 num 达到 4 时，条件 num <= 5 变为假，循环退出。变量 num 还充当计数器，记录迄今为止循环迭代了多少次。

> 注意：正确初始化 num 很重要。请记住，在函数内部定义的变量没有保证的初始值。

## 让用户控制循环

有时我们希望让用户决定循环迭代多少次。程序 5-5 是程序 5-4 的修订版，它就是这样做的。它提示用户输入要显示和平方的最大整数值。然后它有 sum。循环计数器 count 一直增加到该值。

### 程序 5-6

```
// This program displays integer numbers and their squares, beginning
// with 1 and ending with whatever number the user requests.
// Include iostream>
#include <iostream>
using namespace std;
// main function
int main()
{
    int num,    // Counter telling what number to square
        sum;    // The final integer value to be squared
// Get the last number in the table.
cout << "This program will show a table of numbers and their squares.\n"
    << "Enter any number from 1 to 20: ";
cin >> sum;
while ((sum < 1) || (sum > 20))
{
    cout << "Please enter an integer between 2 and 10: ";
    cin >> sum;
}
// Display the table
cout << "Number Squares";
cout << "------------------------\n";
```

```
num = 1;
// Set the counter to the starting value
while (num <= 10)
{
    cout << setw(4) << num << setw(6) << (num * num) << endl;
    num++; // Increment the counter
}
return 0;
```

带示例输入的程序输出以粗体显示
此程序将显示一个数字及其平方的表。
输入起始值。
最后一个数字应该是多少？5
输入起始值：1
数字 平方
1 1
2 4
3 9
4 16
5 25

## 5.5 do-while 循环

概念：do-while 循环是后测试循环，这意味着其表达式在每次迭代后进行测试。

除了 while 循环，C++ 还提供 do-while 循环。do-while 循环看起来像是一个颠倒过来的 while 循环。图 5-4 显示了其格式以及直观描述其工作原理的流程图。

### 图 5-4

```
do
{
    statement;
    statement;
    // Place as many statements
    // here as necessary.
} while (condition);
```

![](img/c9f24889fd2f47832bbfd58a740f2229_450_0.png)

与 while 循环一样，如果循环体中只有一个有条件执行的语句，可以省略花括号。

![](img/c9f24889fd2f47832bbfd58a740f2229_451_0.png)

注意：do-while 循环必须在测试表达式的右括号后加上分号来终止。

除了外观不同，do-while 循环和 while 循环的区别在于，while 是后测试循环。它在每次迭代完成后测试其表达式。这意味着 while 循环总是至少执行一次迭代，即使测试表达式在开始时为假。例如，考虑以下 while 循环：cout 语句根本不会执行：

```
int x = 1;
while (x < 0)
    cout << x << endl;
```

但以下 do-while 循环中的 cout 语句会执行一次，因为 do-while 循环直到迭代结束才计算表达式 x < 0：

```
int x = 1;
do
    cout << x << endl;
while (x < 0);
```

当你希望确保循环至少执行一次时，应该使用 do-while 循环。例如，程序 5-7 计算并显示一组考试成绩的平均值，然后询问用户是否要平均另一组成绩。与 while 循环一样，do-while 循环可以编写为迭代固定次数，或允许用户控制循环次数。程序 5-8 说明了另一种让用户控制循环的方法。只要用户输入 Y 或 y 表示是，它就会重复。

### 程序 5-7

```
// This program averages 3 test scores. It uses a do-while loop
// that allows the code to repeat as many times as the user wishes.
#include <iostream>
using namespace std;

int main()
{
    int score1,
        score2,
        score3;    // Three test scores
    double average;    // Average test score
    char choice;    // To hold Y or N

    do
    {
        // Get three test scores.
        cout << "Enter 3 test scores and I will average them: ";
        cin >> score1 >> score2 >> score3;

        // Calculate and display the average.
        average = (score1 + score2 + score3) / 3.0;
        cout << "The average is " << average << endl;

        // Does the user want to average another set?
        cout << "Do you want to average another set? (Y/N) ";
        cin >> choice;
    } while (choice == 'Y' || choice == 'y');

    return 0;
}
```

```
Program Output with Example Input Shown in Bold
Enter 3 scores and I will average them: 80 90 70[Enter]
The average is 80
Do you want to average another set? (Y/N) y[Enter]
Enter 3 scores and I will average them: 60 75 88[Enter]
The average is 74.3333
Do you want to average another set? (Y/N) n[Enter]
```

### 将 do-while 与菜单一起使用

do-while 循环是重复菜单选择的好选择。回顾程序 4-27，它显示健康数据包菜单。程序 5-8 是该程序的修改版，使用 do-while 循环重复程序，直到用户选择

