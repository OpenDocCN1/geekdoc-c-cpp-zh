

当你调试带有嵌套 if/else 语句的程序时，了解每个 else 对应哪个 if 语句非常重要。将每个 else 与正确的 if 匹配的规则是：else 与最近的前一个没有自己的 else 的 if 语句匹配。当语句缩进正确时，这更容易看出来。图 4-8 显示了与程序 4-11 中第 21 到 37 行类似的行。它说明了每个 else 应该如何与其所属的 if 对齐。这些视觉提示很重要，因为嵌套 if 语句可能非常长且复杂。

### 图 4-8

![](img/34e6087a6b084e502c9233c5b61bc3ee_212_0.png)

### 检查点

- 4.21 如果执行以下代码，当用户输入 5、15、30、-1 时，它会显示什么？

```cpp
int number;

cout << "Enter a number: ";
cin >> number;
if (number > 0)
{   cout << "Zero  ";
    if (number > 10)
    {   cout << "Ten  ";
        if (number > 20)
        {   cout << "Twenty  ";
        }
    }
}
```

- 4.22 如果执行以下代码，当用户输入 15 18、15 10、9 7 时，它会显示什么？

```cpp
int teamWins, teamLosses;

cout << " Enter the number of team wins and number of team losses: ";
cin >> teamWins >> teamLosses;
if (teamWins > teamLosses)
{
    if(teamWins > 10)
        cout << "You are the champions. \\n";
    else
        cout << "You have won more than 50% of your games. \\n";
}
else
    cout << "Good luck in the rest of your games. ";
```

## 4.7 逻辑运算符

**概念：** 逻辑运算符将两个或多个关系表达式连接为一个，或反转表达式的逻辑。

![](img/34e6087a6b084e502c9233c5b61bc3ee_213_0.png)

在上一节中，你了解了程序如何使用两个 if 语句测试两个条件。在本节中，你将了解如何使用逻辑运算符将两个或多个关系表达式组合为一个。表 4-6 列出了 C++ 的逻辑运算符。

### 表 4-6 逻辑运算符

| 运算符 | 含义 | 作用 |
| :--- | :--- | :--- |
| && | AND（与） | 将两个表达式连接为一个。两个表达式都必须为真，整体表达式才为真。 |
| || | OR（或） | 将两个表达式连接为一个。一个或两个表达式必须为真，整体表达式才为真。只需其中一个为真即可，无关哪个。 |
| ! | NOT（非） | 反转表达式的“真假”。它使真表达式变为假，使假表达式变为真。 |

### && 运算符

&& 运算符称为逻辑与运算符。它以两个表达式作为操作数，仅当两个子表达式都为真时才创建一个为真的表达式。以下是使用 && 运算符的 if 语句示例：

```cpp
if ((temperature < 20) && (minutes > 12))
    cout << "The temperature is in the danger zone.";
```

请注意，与在一起的两个表达式都是会计算为真或假的完整表达式。首先计算 temperature < 20 以产生真或假的结果。然后计算 minutes > 12 以产生真或假的结果。最后，将这两个结果与在一起，以得出整个表达式的最终结果。只有当 temperature 小于 20 且 minutes 大于 12 时，cout 语句才会执行。如果任一关系测试为假，整个表达式为假，cout 语句不会执行。

表 4-7 显示了 && 运算符的真值表。真值表列出了两个表达式可能具有的所有值组合以及连接这两个表达式的 && 运算符返回的结果值。如表所示，&& 运算符要返回真值，两个子表达式都必须为真。

| 表达式 | 表达式的值 |
|---|---|
| 假 && 假 | 假 (0) |
| 假 && 真 | 假 (0) |
| 真 && 假 | 假 (0) |
| 真 && 真 | 真 (1) |

**注意：** 如果 && 运算符左侧的子表达式为假，则不会检查右侧的表达式。因为只要有一个子表达式为假，整个表达式就为假，因此检查剩余表达式会浪费 CPU 时间。这称为 _短路求值_。

&& 运算符可用于简化原本会使用嵌套 if 语句的程序。程序 4-12 与程序 4-11 类似，用于确定银行客户是否符合特殊利率资格。但是，程序 4-12 使用逻辑 && 运算符，而不是嵌套 if 语句。

### 程序 4-12

```cpp
// This program determines whether a loan applicant qualifies for
// a special loan interest rate. It uses the && logical operator.
#include <iostream>
using namespace std;

int main()
{
   char employed,       // Currently employed? (Y or N)
          recentGrad;   // Recent college graduate? (Y or N)

   // Is the applicant employed and a recent college graduate?
   cout << "Answer the following questions\n";
   cout << "with either Y for Yes or N for No.\n";

   cout << "Are you employed? ";
   cin >> employed;
   cout << "Have you graduated from college in the past two years? ";
   cin >> recentGrad;
```

### 程序 4-12（续）

```cpp
// Determine the applicant's loan qualifications
if (employed == 'Y' && recentGrad == 'Y')    // Uses logical AND
    cout << "\nYou qualify for the special interest rate.\n";
else
{   cout << "\nYou must be employed and have graduated from college\n"
    << "in the past two years to qualify "
    << "for the special interest rate. \n";
}
return 0;
}
```

### 程序输出（示例输入以粗体显示）

回答以下问题
输入 Y 表示是，N 表示否。
你受雇吗？ Y[Enter]
你在过去两年内从大学毕业了吗？ N[Enter]

你必须受雇，并且在过去两年内从大学毕业，才能获得特殊利率。

请注意，虽然此程序与程序 4-11 相似，但它并不完全等价。在程序 4-12 中，每当申请人不符合特殊利率资格时，都会显示以下消息：“你必须受雇，并且在过去两年内从大学毕业，才能获得特殊利率。” 另一方面，程序 4-11 在贷款申请人不符合资格时，会根据未符合资格的原因显示不同的消息。

### || 运算符

|| 运算符称为逻辑或运算符。它以两个表达式作为操作数，当任一子表达式为真时创建一个为真的表达式。以下是使用 || 运算符的 if 语句示例：

```cpp
if ((temperature < 20) || (temperature > 100))
    cout << "The temperature is in the danger zone.";
```

如果 temperature 小于 20 或 temperature 大于 100，则会执行 cout 语句。如果任一关系测试为真，整个表达式为真，并执行 cout 语句。

**注意：** 或在一起的两个东西都应该是计算为真或假的逻辑表达式。像这样写 if 条件将是 *不正确* 的：

if (temperature < 20 || > 100)

**注意：** 计算机键盘上没有 || 键。使用两个 | 符号。此符号在反斜杠键上。按 Shift 和反斜杠即可输入它。

### 表 4-8 逻辑或

| 表达式 | 表达式的值 |
| :--- | :--- |
| 假 || 假 | 假 (0) |
| 假 || 真 | 真 (1) |
| 真 || 假 | 真 (1) |
| 真 || 真 | 真 (1) |

要使或表达式为真，只需其中一个子表达式为真即可。另一个子表达式是假还是真都无关紧要。

程序 4-13 执行不同的测试以确定一个人是否符合贷款资格。这个程序确定客户每年收入至少为 35,000 美元，或受雇超过五年。

### 程序 4-13

```cpp
// This program determines whether or not an applicant qualifies
// for a loan. It uses the logical || operator.
#include <iostream>
using namespace std;

int main()
{
    const double MIN_INCOME = 35000.0;
    const int MIN_YEARS = 5;

    double income;   // Annual income
    int years;       // Years at the current job

    // Get annual income and years on the job
    cout << "What is your annual income? ";
    cin >> income;
    cout << "How many years have you worked at your current job? ";
    cin >> years;

    // Determine if the applicant qualifies for a loan
    if (income >= MIN_INCOME || years > MIN_YEARS)   // Uses logical OR
        cout << "You qualify for a loan.\n";
    else
    {
        cout << "\nYou must earn at least $" << MIN_INCOME
             << " or have been employed \n"
             << "for more than " << MIN_YEARS << " years "
             << "to qualify for a loan. \n";
    }
    return 0;
}

