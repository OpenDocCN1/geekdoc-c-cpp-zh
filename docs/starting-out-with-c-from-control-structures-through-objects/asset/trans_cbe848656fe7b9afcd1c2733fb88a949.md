

当循环体包含多条语句时，do-while 循环的格式如下：

```cpp
do
{
    statement;
    statement;
    // Place as many statements here
    // as necessary.
} while (expression);
```

> 注意：do-while 循环必须用分号结束。

do-while 循环是一种后测试循环。这意味着它在完成一次迭代之前不会测试其表达式。因此，do-while 循环始终至少执行一次迭代，即使表达式一开始就是假的。这与 while 循环的行为不同，而 while 循环你会回忆是一种预测试循环。例如，在下面的 while 循环中，cout 语句根本不会执行：

```cpp
int x = 1;
while (x < 0)
    cout << x << endl;
```

但是，下面 do-while 循环中的 cout 语句会执行一次，因为 do-while 循环不会在迭代结束之前计算表达式 x < 0。

```cpp
int x = 1;
do
    cout << x << endl;
while (x < 0);
```

图 5-5 说明了 do-while 循环的逻辑。

## 图 5-5

![](img/cb50af9c16179642c9b2f83307a76847_270_0.png)

当你希望确保循环至少执行一次时，应该使用 do-while 循环。例如，程序 5-7 为学生计算一系列三个测试分数的平均值。显示平均值后，它会询问用户是否想要计算另一组测试分数。只要用户输入 Y 表示是，程序就会重复。

## 程序 5-7

```cpp
// This program averages 3 test scores. It repeats as
// many times as the user wishes.
#include <iostream>
using namespace std;

int main()
{
   int score1, score2, score3; // Three scores
   double average;             // Average score
   char again;                 // To hold Y or N input

   do
   {
      // Get three scores.
      cout << "Enter 3 scores and I will average them ";
      cin >> score1 >> score2 >> score3;

      // Calculate and display the average.
      average = (score1 + score2 + score3) / 3.0;
      cout << "The average is " << average << ".\n";

      // Does the user want to average another set?
      cout << "Do you want to average another set? (Y/N) ";
      cin >> again;
   } while (again == 'Y' || again == 'y');

   return 0;
}
```

## 程序输出（示例输入以粗体显示）

输入 3 个分数，我将为您计算平均值：**80 90 70 [Enter]**
平均值是 80。
您是否要计算另一组？(Y/N) **y [Enter]**
输入 3 个分数，我将为您计算平均值：**60 75 88 [Enter]**
平均值是 74.3333。
您是否要计算另一组？(Y/N) **n [Enter]**

编写此程序时，程序员无法知道循环会迭代多少次。这是因为循环会询问用户是否要重复该过程。这种类型的循环称为用户控制循环，因为它允许用户决定迭代次数。

## 将 do-while 与菜单一起使用

do-while 循环是重复菜单的不错选择。回顾程序 4-27，它显示了一个健身俱乐部套餐菜单。程序 5-8 是该程序的修改版，它使用 do-while 循环重复程序，直到用户从菜单中选择第 4 项。

## 程序 5-8

```cpp
// This program displays a menu and asks the user to make a
// selection. A do-while loop repeats the program until the
// user selects item 4 from the menu.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
// Constants for menu choices
const int ADULT_CHOICE = 1,
CHILD_CHOICE = 2,
SENIOR_CHOICE = 3,
QUIT_CHOICE = 4;

// Constants for membership rates
const double ADULT = 40.0,
CHILD = 20.0,
SENIOR = 30.0;

// Variables
int choice; // Menu choice
int months; // Number of months
double charges; // Monthly charges

// Set up numeric output formatting.
cout << fixed << showpoint << setprecision(2);

do
{
// Display the menu.
cout << "\n\t\tHealth Club Membership Menu\n\n"
<< "1. Standard Adult Membership\n"
<< "2. Child Membership\n"
<< "3. Senior Citizen Membership\n"
<< "4. Quit the Program\n\n"
<< "Enter your choice: ";
cin >> choice;

// Validate the menu selection.
while (choice < ADULT_CHOICE || choice > QUIT_CHOICE)
{
cout << "Please enter a valid menu choice: ";
cin >> choice;
}

// Process the user's choice.
if (choice != QUIT_CHOICE)
{
// Get the number of months.
cout << "For how many months? ";
cin >> months;
```

## 程序 5-8（续）

```cpp
// Respond to the user's menu selection.
switch (choice)
{
    case ADULT_CHOICE:
        charges = months * ADULT;
        break;
    case CHILD_CHOICE:
        charges = months * CHILD;
        break;
    case SENIOR_CHOICE:
        charges = months * SENIOR;
}
// Display the monthly charges.
cout << "The total charges are $"
     << charges << endl;
} while (choice != QUIT_CHOICE);
return 0;
}
```

## 程序输出（示例输入以粗体显示）

健身俱乐部会员菜单

1. 标准成人会员
2. 儿童会员
3. 老年公民会员
4. 退出程序
输入您的选择：1 [Enter]
多少个月？12 [Enter]
总费用为 $480.00

健身俱乐部会员菜单

1. 标准成人会员
2. 儿童会员
3. 老年公民会员
4. 退出程序

输入您的选择：4 [Enter]
程序结束。

![](img/cb50af9c16179642c9b2f83307a76847_273_0.png)

## 检查点

myprogramminglab www.myprogramminglab.com

### 5.5 以下程序段会显示什么？

```cpp
A) int count = 10;
do {
    cout << "Hello World\n";
    count++;
} while (count < 1);
```

```cpp
B) int v = 10;
do
    cout << v << endl;
while ( v < 5 );
```

```cpp
C) int count = 0, number = 0, limit = 4;
do
{
    number += 2;
    count++;
} while ( count < limit);
cout << number << " " << count << endl;
```

## 5.6 for 循环

**概念：** for 循环非常适合执行已知次数的迭代。

一般来说，循环分为两类：条件循环和计数控制循环。*条件循环* 只要特定条件存在就会执行。例如，输入验证循环会在输入值无效时一直执行。当你编写条件循环时，无法知道它会迭代多少次。

有时你知道循环必须执行的确切次数。重复特定次数的循环称为*计数控制循环*。例如，如果一个循环要求用户输入一年中每个月的销售额，它将迭代十二次。本质上，循环会计数到十二，并在每次计数时要求用户输入销售额。计数控制循环必须具备三个要素：

- 它必须将计数器变量初始化为起始值。
- 它必须通过将计数器变量与最大值进行比较来测试计数器变量。当计数器变量达到最大值时，循环终止。
- 它必须在每次迭代期间更新计数器变量。这通常通过递增变量来完成。

计数控制循环非常常见，以至于 C++ 提供了一种专门用于它们的循环类型。它被称为 **for 循环**。**for 循环** 专门用于初始化、测试和更新计数器变量。以下是 **for** 循环用于重复单条语句时的格式：

```cpp
for (initialization; test; update)
    statement;
```

**for** 循环用于重复代码块时的格式是

```cpp
for (initialization; test; update)
{
    statement;
    statement;
    // Place as many statements here
    // as necessary.
}
```

![](img/cb50af9c16179642c9b2f83307a76847_274_0.png)

`for` 循环的第一行是循环头。在关键字 `for` 之后，括号内有三个表达式，用分号分隔。（请注意第三个表达式后没有分号。）第一个表达式是*初始化表达式*。它通常用于将计数器变量初始化为起始值。这是循环执行的第一个操作，并且只执行一次。第二个表达式是*测试表达式*。这是控制循环执行的表达式。只要该表达式为真，`for` 循环的循环体就会重复。`for` 循环是一种预测试循环，因此它在每次迭代之前都会计算测试表达式。第三个表达式是*更新表达式*。它在每次迭代结束时执行。通常，这是一条递增循环计数器变量的语句。

以下是一个简单的 `for` 循环示例，它打印“Hello”五次：

```cpp
for ( count = 0; count < 5; count++ )
cout << "Hello" << endl;
```

在这个循环中，初始化表达式是 count = 0，测试表达式是 count < 5，更新表达式是 count++。循环体只有一条语句，即 cout 语句。图 5-6 说明了循环执行期间发生的事件序列。请注意，只要测试表达式为真，步骤 2 到 4 就会重复。

## 图 5-6

![](img/cb50af9c16179642c9b2f83307a76847_275_0.png)

图 5-7 以流程图的形式展示了循环的逻辑。

## 图 5-7

![](img/cb50af9c16179642c9b2f83307a76847_275_1.png)

