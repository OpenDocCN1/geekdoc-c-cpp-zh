

## 做出决策

当语句执行时，`expression_1` 会被测试。如果 `expression_1` 为真，则紧随其后的语句块会被执行，结构的其余部分将被忽略。然而，如果 `expression_1` 为假，程序会跳到紧接着的 `else if` 子句并测试 `expression_2`。如果它为真，则紧随其后的语句块会被执行，然后结构的其余部分将被忽略。这个过程从结构的顶部一直持续到底，直到发现某个表达式为真。如果没有任何表达式为真，则最后的 `else` 子句接管，并执行紧随其后的语句块。

最后的 `else` 子句（其后没有跟随 `if` 语句）被称为 `trailing else`（尾随 else）。尾随 `else` 是可选的，但在大多数情况下你都会使用它。

注意：一般格式显示用大括号括起来每个条件执行的语句块。与其他形式的 `if` 语句一样，只有在多于一条语句被条件执行时才需要大括号。

程序 13 展示了 `if/else if` 语句的示例。这个程序是程序 12 的修改版，程序 12 出现在前面的 *In the Spotlight* 部分。

### 程序 13

```
// This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
#include <iostream>
using namespace std;

int main()
{
   // Constants for grade thresholds
   const int A_SCORE = 90,
               B_SCORE = 80,
               C_SCORE = 70,
               D_SCORE = 60;

   int testScore; // To hold a numeric test score

   // Get the numeric test score.
   cout << "Enter your numeric test score and I will\n"
        << "tell you the letter grade you earned: ";
   cin >> testScore;

   // Determine the letter grade.
   if (testScore >= A_SCORE)
      cout << "Your grade is A.\n";
   else if (testScore >= B_SCORE)
      cout << "Your grade is B.\n";
   else if (testScore >= C_SCORE)
      cout << "Your grade is C.\n";
   else if (testScore >= D_SCORE)
      cout << "Your grade is D.\n";
   else
      cout << "Your grade is F.\n";
}
```

### 程序 13（续）

```
32
33 return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入你的数字测试分数，我会告诉你
你获得的字母等级：78 [Enter]
你的等级是 C。

### 程序输出（不同示例输入以粗体显示）

输入你的数字测试分数，我会告诉你
你获得的字母等级：84 [Enter]
你的等级是 B。

让我们分析一下第 22 到 31 行的 if/else if 语句是如何工作的。首先，在第 22 行测试表达式 testScore >= A_SCORE：

```
-> if (testScore >= A_SCORE)
   cout << "Your grade is A.\n";
   else if (testScore >= B_SCORE)
   cout << "Your grade is B.\n";
   else if (testScore >= C_SCORE)
   cout << "Your grade is C.\n";
   else if (testScore >= D_SCORE)
   cout << "Your grade is D.\n";
   else
   cout << "Your grade is F.\n";
```

如果 testScore 大于或等于 90，则显示消息 "你的等级是 A.\n" 并跳过其余的 if/else if 语句。如果 testScore 不大于或等于 90，则第 24 行的 else 子句接管并导致下一个 if 语句被执行：

```
if (testScore >= A_SCORE)
   cout << "Your grade is A.\n";
-> else if (testScore >= B_SCORE)
   cout << "Your grade is B.\n";
   else if (testScore >= C_SCORE)
   cout << "Your grade is C.\n";
   else if (testScore >= D_SCORE)
   cout << "Your grade is D.\n";
   else
   cout << "Your grade is F.\n";
```

第一个 if 语句处理所有大于或等于 90 的等级。因此，当这个 if 语句执行时，testScore 的值将是 89 或更小。如果 testScore 大于或等于 80，则显示消息 "你的等级是 B.\n" 并跳过其余的 if/else if 语句。这一系列事件会持续下去，直到发现某个表达式为真，或者遇到语句末尾的最后一个 else 子句。

注意 if/else if 语句中使用的对齐和缩进：起始的 if 子句、else if 子句和尾随 else 子句都对齐，而条件执行的语句被缩进。

## 使用尾随 else 来捕获错误

出现在 if/else if 语句末尾的尾随 else 子句是可选的，但在许多情况下你会使用它来捕获错误。例如，程序 13 会为输入作为测试分数的任何数字分配等级，包括负数。然而，如果输入了负数测试分数，用户很可能犯了错误。我们可以像程序 14 所示修改代码，使尾随 else 子句捕获任何小于 0 的测试分数并显示错误消息。

### 程序 14

```
// This program uses an if/else if statement to assign a
// letter grade (A, B, C, D, or F) to a numeric test score.
// #include <iostream>
using namespace std;

int main()
{
   // Constants for grade thresholds
   const int A_SCORE = 90,
              B_SCORE = 80,
              C_SCORE = 70,
              D_SCORE = 60;

   int testScore; // To hold a numeric test score

   // Get the numeric test score.
   cout << "Enter your numeric test score and I will\n"
        << "tell you the letter grade you earned: ";
   cin >> testScore;

   // Determine the letter grade.
   if (testScore >= A_SCORE)
      cout << "Your grade is A.\n";
   else if (testScore >= B_SCORE)
      cout << "Your grade is B.\n";
   else if (testScore >= C_SCORE)
      cout << "Your grade is C.\n";
   else if (testScore >= D_SCORE)
      cout << "Your grade is D.\n";
   else if (testScore >= 0)
      cout << "Your grade is F.\n";
   else
      cout << "Invalid test score.\n";

   return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入你的数字测试分数，我会告诉你
你获得的字母等级：-1 [Enter]
无效的测试分数。

## 与嵌套决策结构相比的 if/else if 语句

你永远不必使用 if/else if 语句，因为其逻辑可以用嵌套 if/else 语句来编码。然而，在调试代码时，一长串嵌套 if/else 语句有两个特别的缺点：

- 代码可能变得复杂且难以理解。
- 由于缩进在嵌套语句中很重要，一长串嵌套 if/else 语句可能会太长，无法在计算机屏幕上显示而不需要水平滚动。此外，长语句在打印到纸上时往往会“换行”，使代码更难阅读。

if/else if 语句的逻辑通常比一长串嵌套 if/else 语句的逻辑更容易遵循。而且，由于 if/else if 语句中的所有子句都对齐，语句中的行长度往往较短。

## 检查点

16 以下代码会显示什么？

```
int funny = 7, serious = 15;
funny = serious % 2;
if (funny == 1)
{
    funny = 0;
    serious = 0;
}
else if (funny == 2)
{
    funny = 10;
    serious = 10;
}
else
{
    funny = 1;
    serious = 1;
}
cout << funny << " " << serious << endl;
```

17 以下代码用于书店程序，以确定客户能获得多少张折扣券。完成程序后出现的表格。

```
int numBooks, numCoupons;
cout << "How many books are being purchased? ";
cin >> numBooks;
if (numBooks < 1)
    numCoupons = 0;
else if (numBooks < 3)
    numCoupons = 1;
else if (numBooks < 5)
    numCoupons = 2;
else
numCoupons = 3;
cout << "The number of coupons to give is "
<< numCoupons << endl;
```

| 客户购买的书籍数量 | 给予的优惠券数量 |
| :--- | :--- |
| 1 | |
| 3 | |
| 4 | |
| 5 | |
| 10 | |

## 7 标志

**概念：** 标志是一个布尔或整数变量，用于指示某个条件是否存在。

标志通常是一个 bool 变量，用于指示程序中是否存在某个条件。当标志变量设置为 false 时，表示该条件不存在。当标志变量设置为 true 时，表示该条件存在。

例如，假设一个计算销售佣金的程序有一个 bool 变量，定义和初始化如下所示：

```
bool salesQuotaMet = false;
```

在程序中，salesQuotaMet 变量被用作标志，以指示销售人员是否达到了销售配额。当我们定义变量时，我们用 false 初始化它，因为我们还不知道销售人员是否达到了销售配额。假设一个名为 sales 的变量保存销售额，可能会使用类似下面的代码来设置 salesQuotaMet 变量的值：

```
if (sales >= QUOTA_AMOUNT)
    salesQuotaMet = true;
else
    salesQuotaMet = false;
```

由于这段代码，salesQuotaMet 变量可以用作标志，以指示是否达到了销售配额。程序稍后可能会以如下方式测试该标志：

```
if (salesQuotaMet)
    cout << "You have met your sales quota\n";
```

如果布尔变量 salesQuotaMet 为 true，这段代码会显示 "你已达到销售配额！"。请注意，我们不必使用 == 运算符将 salesQuotaMet 变量与值 true 进行显式比较。这段代码等同于以下内容：

```
if (salesQuotaMet == true)
    cout << "You have met your sales quota\n";
```

