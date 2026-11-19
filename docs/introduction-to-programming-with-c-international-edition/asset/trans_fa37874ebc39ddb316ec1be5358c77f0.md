

// A leap year is divisible by 4 but not by 100
isLeapYear = isLeapYear && (year % 100 != 0);
// A leap year is divisible by 4 but not by 100 or divisible by 400
isLeapYear = isLeapYear || (year % 400 == 0);

或者你可以将所有这些表达式合并为一个：

```
isLeapYear = (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
```

清单 3.6 提供了一个程序，允许用户输入年份并检查是否为闰年。

### 清单 3.6 LeapYear.cpp

```cpp
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6   cout << "Enter a year: ";
7   int year;
8   cin >> year;
9
10 // Check if the year is a leap year
11 bool isLeapYear =
12   (year % 4 == 0 && year % 100 != 0) || (year % 400 == 0);
13
14 // Display the result
15 if (isLeapYear)
16   cout << year << " is a leap year" << endl;
17 else
18   cout << year << " is not a leap year" << endl;
19
20 return 0;
21 }
```

请输入年份：2008
2008 是闰年

请输入年份：1900
1900 不是闰年

请输入年份：2002
2002 不是闰年

## 3.12 案例研究：彩票

彩票程序涉及生成随机数、比较数字和使用布尔运算符。

假设你要开发一个彩票程序。该程序随机生成一个两位数的彩票号码，提示用户输入一个两位数，并根据以下规则确定用户是否获胜：

- 1. 如果用户输入与彩票号码顺序完全匹配，奖金为 10,000 美元。
- 2. 如果用户输入中的所有数字都与彩票号码中的所有数字匹配，奖金为 3,000 美元。
- 3. 如果用户输入中的一个数字与彩票号码中的一个数字匹配，奖金为 1,000 美元。

请注意，两位数的数字可以是 0。如果一个数字小于 10，我们假设该数字前面加一个 0 以形成两位数。例如，在程序中，数字 8 被视为 08，数字 0 被视为 00。清单 3.7 给出了完整的程序。

### 清单 3.7 Lottery.cpp

生成彩票号码

```cpp
#include <iostream>
#include <ctime> // for time function
#include <cstdlib> // for rand and srand functions
using namespace std;

int main()
{
   // Generate a lottery
   srand(time(0));

   int lottery = rand() % 100;

   // Prompt the user to enter a guess
   cout << "Enter your lottery pick (two digits): ";
   int guess;
   cin >> guess;

   // Get digits from lottery
   int lotteryDigit1 = lottery / 10;
   int lotteryDigit2 = lottery % 10;

   // Get digits from guess
   int guessDigit1 = guess / 10;
   int guessDigit2 = guess % 10;

   cout << "The lottery number is " << lottery << endl;

   // Check the guess
   if (guess == lottery)
   {
      cout << "Exact match: you win $10,000" << endl;
   }
   else if (guessDigit2 == lotteryDigit1
      && guessDigit1 == lotteryDigit2)
   {
      cout << "Match all digits: you win $3,000" << endl;
   }
   else if (guessDigit1 == lotteryDigit1
      || guessDigit1 == lotteryDigit2
      || guessDigit2 == lotteryDigit1
      || guessDigit2 == lotteryDigit2)
   {
      cout << "Match one digit: you win $1,000" << endl;
   }
   else
   {
      cout << "Sorry, no match" << endl;
   }

   return 0;
}
```

输入猜测

完全匹配？

匹配所有数字？

匹配一个数字？

无匹配

请输入你的彩票号码（两位数）：00 [回车]
彩票号码是 0
完全匹配：你赢得了 10,000 美元

请输入你的彩票号码（两位数）：45 [回车]
彩票号码是 54
匹配所有数字：你赢得了 3,000 美元

请输入你的彩票号码（两位数）：23 [回车]
彩票号码是 34
匹配一个数字：你赢得了 1,000 美元

请输入你的彩票号码（两位数）：23 [回车]
彩票号码是 14
对不起，无匹配

| 变量 | 10 | 15 | 18 | 19 | 22 | 23 | 37 |
|---|---|---|---|---|---|---|---|
| lottery | 34 | | | | | | |
| guess | | 23 | | | | | |
| lotteryDigit1 | | | 3 | | | | |
| lotteryDigit2 | | | | 4 | | | |
| guessDigit1 | | | | | 2 | | |
| guessDigit2 | | | | | | 3 | |
| output | | | | | | | 匹配一个数字：你赢得了 1,000 美元 |

该程序使用 rand() 函数（第 10 行）生成彩票，并提示用户输入猜测（第 15 行）。请注意，guess % 10 获取 guess 的最后一位数字，guess / 10 获取 guess 的第一位数字，因为 guess 是一个两位数（第 22-23 行）。

该程序按以下顺序检查猜测与彩票号码：

- 1. 首先，检查猜测是否与彩票完全匹配（第 28 行）。
- 2. 如果不匹配，检查猜测的逆序是否与彩票匹配（第 30-31 行）。
- 3. 如果不匹配，检查是否有一个数字在彩票中（第 33-36 行）。
- 4. 如果不匹配，则无匹配项并显示“对不起，无匹配”（第 38-39 行）。

## 3.13 switch 语句

switch 语句根据变量或表达式的值执行语句。

清单 3.3 ComputeTax.cpp 中的 if 语句基于单个真或假条件进行选择。计算税款有四种情况，具体取决于 status 的值。为了充分考虑所有情况，使用了嵌套 if 语句。过度使用嵌套 if 语句会使程序难以阅读。C++ 提供了 switch 语句来简化多种情况的编码。你可以编写以下 switch 语句来替换清单 3.3 中的嵌套 if 语句：

```
switch (status)
{
    case 0: compute tax for single filers;
            break;
    case 1: compute tax for married jointly or qualifying widow(er);
            break;
    case 2: compute tax for married filing separately;
            break;
    case 3: compute tax for head of household;
            break;
    default: cout << "Error: invalid status" << endl;
}
```

前面 switch 语句的流程图如图 3.5 所示。

![](img/a3e51f581794c1a71fc8822a36605679_122_0.png)

图 3.5 switch 语句检查所有情况并执行匹配情况中的语句。

该语句检查 status 是否按顺序匹配值 0、1、2 或 3。如果匹配，则计算相应的状态税；否则，显示一条消息。以下是 switch 语句的完整语法：

```
switch (switch-expression)
{
    case value1: statement(s)1;
                 break;
    case value2: statement(s)2;
                 break;
    ...
    case valueN: statement(s)N;
                 break;
    default:     statement(s)-for-default;
}
```

switch 语句遵循以下规则：

- `switch-expression` 必须产生一个整数值，并且始终用括号括起来。
- `value1`、... 和 `valueN` 是整数常量表达式，这意味着它们不能包含变量，例如 `1 + x`。这些值是整数，不能是浮点值。
- 当 `case` 语句中的值与 `switch-expression` 的值匹配时，将从该 `case` 开始执行语句，直到遇到 `break` 语句或 `switch` 语句结束为止。
- `default` 情况是可选的，可用于在没有指定的情况与 `switch-expression` 匹配时执行操作。
- 关键字 `break` 是可选的。`break` 语句立即结束 `switch` 语句。

![](img/a3e51f581794c1a71fc8822a36605679_123_0.png)

> **注意**
> 必要时不要忘记使用 `break` 语句。一旦匹配某个 case，从匹配的 case 开始的语句将执行，直到遇到 `break` 语句或 `switch` 语句结束。这称为 *fall-through 行为*。例如，以下代码对天数 1 到 5 显示 **工作日**，对天数 0 和 6 显示 **周末**。

```cpp
switch (day)
{
   case 1: // Fall to through to the next case
   case 2: // Fall to through to the next case
   case 3: // Fall to through to the next case
   case 4: // Fall to through to the next case
   case 5: cout << "Weekday"; break;
   case 0:
   case 6: cout << "Weekend";
}
```

![](img/a3e51f581794c1a71fc8822a36605679_123_1.png)

> **提示**
> 为了避免编程错误并提高代码可维护性，如果故意省略 `break`，最好在 case 子句中添加注释。

现在让我们编写一个程序来确定给定年份的生肖。生肖基于十二年周期，每年由一种动物表示：鼠、牛、虎、兔、龙、蛇、马、羊、猴、鸡、狗和猪，按此循环，如图 3.6 所示（下一页）。
请注意，`year % 12` 决定生肖。1900 年是鼠年，因为 `1900 % 12` 等于 4。清单 3.8 提供了一个程序，提示用户输入年份并显示该年份的动物。

### 清单 3.8 ChineseZodiac.cpp

```cpp
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6    cout << "Enter a year: ";
```

