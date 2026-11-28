

在屏幕上显示返回值。这样你就可以看到函数与它最终将成为一部分的程序的其余部分隔离时的运行情况。程序 6-31 是健身俱乐部会员程序中 showFees 函数的驱动程序。

## 程序 6-31

```
1 // This program is a driver for testing the showFees function.
2 #include <iostream>
3 #include <string>
4 using namespace std;
5
6 // Function prototype
7 void showFees(string, double, int);
8
9 int main()
10 {
11 cout << "Calling the showFees function with arguments "
12 << "Adult, 120.0, 3.\n";
13 showFees("Adult", 120.0, 3);
14
15 cout << "Calling the showFees function with arguments "
16 << "Child, 60.0, 2.\n";
17 showFees("Child", 60.0, 2);
18
19 cout << "Calling the showFees function with arguments "
20 << "Senior, 100.0, 4.\n";
21 showFees("Senior", 100.0, 4);
22
23 return 0;
24 }
25
26 ******************************************************************
27 * showFees
28 * This function uses the membership type, monthly
29 * rate and number of months passed to it as arguments
30 * to compute and print a member's total charges.
31 ******************************************************************/
32 void showFees(string memberType, double rate, int months)
33 {
34 cout << endl
35 << "Membership Type : " << memberType << " "
36 << "Monthly rate $" << rate << endl
37 << "Number of months: " << months << endl
38 << "Total charges : $" << (rate * months)
39 << endl << endl;
40 }
```

## 程序输出

调用 showFees 函数，参数为 Adult, 120.0, 3。

会员类型：Adult 月费率 $120
月数：3
总费用：$360
（程序输出继续）

```
Calling the showFees function with arguments Child, 60.0, 2.
Membership Type : Child       Monthly rate $60
Number of months: 2
Total charges   : $120
Calling the showFees function with arguments Senior, 100.0, 4.
Membership Type : Senior      Monthly rate $100
Number of months: 4
Total charges   : $400
```

如程序 6-31 所示，驱动程序可用于彻底测试函数。它可以使用不同的测试值作为参数反复调用函数。当函数按预期运行时，可以将其放入将成为一部分的实际程序中。

## 6.17 小彩票案例研究

### 问题描述

杰斐逊初中数学部门希望开发一个程序，以有趣的方式向学生说明基本概率。具体来说，他们想要一个名为“小彩票”的程序来模拟彩票。在此程序中，学生可以指定选择集中的数字数量（1–12）以及顾客必须选择并与中奖号码匹配的数字数量（介于 1 和选择集大小之间）。所选数字的顺序无关紧要。

### 示例输出

此示例输出确切地说明了部门希望程序执行的操作。

```
This program will tell you your probability of winning "Little Lotto".
How many numbers (1-12) are there to pick from? 12
How many numbers must you pick to play? 5
Your chance of winning the lottery is 1 chance in 792.
This is a probability of 0.0013
```

### 程序设计

### 程序步骤

程序必须执行以下一般步骤：

- 1. 获取并验证可供选择的数字数量（n）。
- 2. 获取并验证必须从这些数字中选择的数量（k）。
- 3. 计算从 n 个项目的集合中选择 k 个项目的集合的方式数量。
- 4. 向玩家报告其中奖机会和中奖概率。

### 程序模块

程序将设计为一组模块，每个模块具有特定功能。表 6-1 描述了将使用的模块：

| 函数 | 描述 |
| :--- | :--- |
| main | 此函数解释“游戏”，组织对其他函数的调用，并报告结果。 |
| getLotteryInfo | 此函数获取并验证要从中选择的数字数量（n）以及必须选择的数量（k）。 |
| computeWays | 此函数计算从 n 个数字中可以选择的大小为 k 的不同集合的数量。 |
| factorial | 此函数计算阶乘。它由 computeWays 使用。 |

### 程序组织

在前面的章节中，层次图被用来说明程序必须执行的操作之间的关系。然而，它们更常用于说明按一组函数组织的程序中程序模块之间的关系。图 6-15 中的层次图说明了小彩票程序的组织。请注意，它澄清了哪些函数调用哪些其他函数。

### 图 6-15

![](img/b0fd593dc94af7459b788a558d2ae110_422_0.png)

### 将输入值的变量

```
int pickFrom // Number of numbers available to select from
int numPicks // Number of numbers that must be chosen
```

### 将输出值的变量和值

```
long int ways // Number of different possible selections
// Only 1 of these can “win”
1.0 / ways // Probability of winning
```

### 每个模块的详细伪代码

在模块化程序中，应为每个函数创建单独的伪代码例程来捕获其逻辑。以下是小彩票程序中每个函数的伪代码。

```
main
    Display information on what the program does
    Call getLotteryInfo     // Puts value in pickFrom and numPicks variables
    Call computeWays        // Returns number of ways numbers can be selected
    Store the returned result in the ways variable
    Display ways and 1 / ways
End main
```

```
getLotteryInfo        // Places inputs in reference variables
    Input pickFrom
    While pickFrom < 1 or pickFrom > 12
        Display an error message
        Input pickFrom
    End while
    Input numPicks
    While numPicks < 1 or numPicks > pickFrom
        Display an error message
        Input numPicks
    End while
End getLotteryInfo
```

```
computeWays        // Receives pickFrom as n and numPicks as k
    Call factorial 3 times to get information for its calculations
    Return
        factorial(n)
        ----------------
        factorial(k) * factorial (n-k)
End computeWays
```

```
factorial        // Receives number whose factorial is to be calculated
    factTotal = 1
    Loop for count = number down to 1
        factTotal = factTotal * count
    End Loop
    Return factTotal
End factorial
```

### 程序

在检查伪代码的逻辑错误后，下一步是将伪代码扩展为最终程序。这在程序 6-32 中所示。

## 程序 6-32

```
// This program finds the probability of winning a "mini" lottery when
// the user's set of numbers must exactly match the set drawn by the
// lottery organizers. In addition to main, it uses three functions.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void getLotteryInfo(int&, int&);
long int computeWays(int, int);
long int factorial(int);
```

## 程序 6-32（续）

```
13 int main()
14 {
15     int pickFrom,
16         numPicks;
17     long int ways;        // The number of numbers to pick from
18                         // The number of numbers to select
19                         // The number of different possible
20                         // ways to pick the set of numbers
21 
22     cout << "This program will tell you your probability of "
23         << "winning \"Little Lotto\".\n";
24     getLotteryInfo(pickFrom, numPicks);
25     ways = computeWays(pickFrom, numPicks);
26 
27     cout << fixed << showpoint << setprecision(4);
28     cout << "Your chance of winning the lottery is "
29         << "1 chance in " << ways << ".\n";
30     cout << "This is a probability of " << (1.0 / ways)
31         << "\n";
32     return 0;
33 }
34 
35 /********************************************************************
36  *                     getLotteryInfo                             *
37  * Gets and validates lottery info. from the user and places it in *
38  * reference parameters referencing variables in the main function.*
39  ********************************************************************/
40 void getLotteryInfo(int &pickFrom, int &numPicks)
41 {
42     cout << "\nHow many numbers (1-12) are there to pick from? ";
43     cin >> pickFrom;
44     while (pickFrom < 1 || pickFrom > 12)
45     {
46         cout << "There must be between 1 and 12 numbers.\n"
47             << "How many numbers (1-12) are there to pick from? ";
48         cin >> pickFrom;
49     }
50     cout << "How many numbers must you pick to play? ";
51     cin >> numPicks;
52     while (numPicks < 1 || numPicks > pickFrom)
53     {
54         if (numPicks < 1)
55             cout << "You must pick at least one number.\n"; // too few picks
56         else // too many picks
57             cout << "You must pick " << pickFrom << " or fewer numbers.\n";
58         cout << "How many numbers must you pick to play? ";
59         cin >> numPicks;
60     }
61 }
```

