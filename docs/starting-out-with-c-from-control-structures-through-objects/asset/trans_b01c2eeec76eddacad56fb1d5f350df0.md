

如前所述，我们可以用以下语句定义 salesQuotaMet 变量：

```cpp
int salesQuotaMet = 0; // 0 means false.
```

与之前一样，我们用 0 初始化该变量，因为我们尚不清楚销售配额是否已达成。计算完销售额后，可以使用类似以下的代码来设置 salesQuotaMet 变量的值：

```cpp
if (sales >= QUOTA_AMOUNT)
    salesQuotaMet = 1;
else
    salesQuotaMet = 0;
```

程序稍后可能会以如下方式测试该标志：

```cpp
if (salesQuotaMet)
    cout << "You have met your sales quota\n";
```

## 4.8 逻辑运算符

> 概念：逻辑运算符将两个或多个关系表达式连接为一个，或反转表达式的逻辑。

在上一节中，你了解到程序如何使用两个 if 语句来测试两个条件。在本节中，你将看到如何使用逻辑运算符将两个或多个关系表达式合并为一个。表 4-6 列出了 C++ 的逻辑运算符。

### 表 4-6

| 运算符 | 含义 | 作用 |
|---|---|---|
| && | AND（与） | 将两个表达式连接为一个。只有当两个表达式都为真时，整体表达式才为真。 |
| \|\| | OR（或） | 将两个表达式连接为一个。只要有一个或两个表达式为真，整体表达式就为真。只需其中一个为真即可，无需在意是哪一个。 |
| ! | NOT（非） | ! 运算符反转表达式的“真假”。它会将真表达式变为假，将假表达式变为真。 |

### && 运算符

&& 运算符称为逻辑与运算符。它以两个表达式作为操作数，仅当两个子表达式都为真时才创建一个为真的表达式。以下是使用 && 运算符的 if 语句示例：

```cpp
if (temperature < 20 && minutes > 12)
    cout << "The temperature is in the danger zone.";
```

在上述语句中，两个关系表达式被合并为一个表达式。仅当 temperature 小于 20 且 minutes 大于 12 时，cout 语句才会被执行。如果任一关系测试为假，整个表达式为假，cout 语句不会被执行。

> **提示：** 必须在 && 运算符的两边提供完整的表达式。例如，以下写法不正确，因为 && 运算符右侧的条件不是一个完整的表达式。
> 
> temperature > 0 && < 100
> 
> 该表达式必须重写为
> 
> temperature > 0 && temperature < 100

### 表 4-7

| 表达式 | 表达式的值 |
|---|---|
| true && false | false (0) |
| false && true | false (0) |
| false && false | false (0) |
| true && true | true (1) |

如表所示，&& 运算符要返回真值，两个子表达式都必须为真。

> **注意：** 如果 && 运算符左侧的子表达式为假，则不会检查右侧的表达式。由于只要有一个子表达式为假，整个表达式就为假，因此检查其余表达式会浪费 CPU 时间。这称为短路求值。

&& 运算符可用于简化原本需要使用嵌套 if 语句的程序。程序 4-15 执行的操作与程序 4-11 类似，用于判定银行客户是否符合特殊利率资格。该程序使用了逻辑运算符。

### 程序 4-15

```cpp
1 // This program demonstrates the && logical operator.
2
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 char employed, // Currently employed, Y or N
9 recentGrad; // Recent graduate, Y or N
10
11 // Is the user employed and a recent graduate?
12 cout << "Answer the following questions\n";
13 cout << "with either Y for Yes or N for No.\n";
```

### 程序 4-15（续）

```cpp
14     cout << "Are you employed? ";
15     cin >> employed;
16
17     cout << "Have you graduated from college "
18     << "in the past two years? ";
19     cin >> recentGrad;
20
21     // Determine the user's loan qualifications.
22     if (employed == 'Y' && recentGrad == 'Y')
23     {
24         cout << "You qualify for the special "
25         << "interest rate.\n";
26     }
27     else
28     {
29         cout << "You must be employed and have\n"
30         << "graduated from college in the\n"
31         << "past two years to qualify.\n";
32     }
33
34     return 0;
```

### 程序输出（示例输入以粗体显示）

回答以下问题
输入 Y 表示是，N 表示否。
你是否受雇？ **Y** [Enter]
你在过去两年内从大学毕业了吗？ **N** [Enter]
你必须受雇，并且
在过去两年内从大学毕业，
才符合资格。

### 程序输出（示例输入以粗体显示）

回答以下问题
输入 Y 表示是，N 表示否。
你是否受雇？ **N** [Enter]
你在过去两年内从大学毕业了吗？ **Y** [Enter]
你必须受雇，并且
在过去两年内从大学毕业，
才符合资格。

### 程序输出（示例输入以粗体显示）

回答以下问题
输入 Y 表示是，N 表示否。
你是否受雇？ **Y** [Enter]
你在过去两年内从大学毕业了吗？ **Y** [Enter]
你符合特殊利率资格。

仅当 employed == 'Y' 和 recentGrad == 'Y' 两个表达式都为真时，才会显示消息“你符合特殊利率资格”。如果其中任何一个为假，将打印消息“你必须受雇，并且在过去两年内从大学毕业，才符合资格。”

> **注意：** 尽管相似，程序 4-15 并不等同于程序 4-11 的逻辑。例如，程序 4-15 不会显示消息“你必须受雇才符合资格。”

### || 运算符

|| 运算符称为逻辑或运算符。它以两个表达式作为操作数，只要其中一个子表达式为真，就创建一个为真的表达式。以下是使用 || 运算符的 if 语句示例：

```cpp
if ( temperature < 20 || temperature > 100)
cout << "The temperature is in the danger zone.";
```

如果 temperature 小于 20 或 temperature 大于 100，则会执行 cout 语句。如果任一关系测试为真，整个表达式为真，cout 语句将被执行。

> **提示：** 必须在 || 运算符的两边提供完整的表达式。例如，以下写法不正确，因为 || 运算符右侧的条件不是一个完整的表达式。
> 
> temperature < 0 || > 100
> 
> 该表达式必须重写为
> 
> temperature < 0 || temperature > 100

表 4-8 显示了 || 运算符的真值表。

| 表达式 | 表达式的值 |
|---|---|
| true \|\| false | true (1) |
| false \|\| true | true (1) |
| false \|\| false | false (0) |
| true \|\| true | true (1) |

对于 OR 表达式，只要其中一个子表达式为真，整个表达式就为真。另一个子表达式是真还是假都无关紧要。

> **注意：** || 运算符也执行短路求值。如果 || 运算符左侧的子表达式为真，则不会检查右侧的表达式。由于只需要一个子表达式为真，因此检查其余表达式会浪费 CPU 时间。

程序 4-16 执行不同的测试以判定一个人是否符合贷款资格。该程序判定客户的年收入是否至少为 35,000 美元，或是否受雇超过五年。

### 程序 4-16

```cpp
// This program demonstrates the logical || operator.
#include <iostream>
using namespace std;
int main()
{
   // Constants for minimum income and years
   const double MIN_INCOME = 35000.0;
   const int MIN_YEARS = 5;
   double income; // Annual income
   int years; // Years at the current job
   // Get the annual income
   cout << "What is your annual income? ";
   cin >> income;
   // Get the number of years at the current job.
   cout << "How many years have you worked at "
        << "your current job? ";
   cin >> years;
   // Determine the user's loan qualifications.
   if (income >= MIN_INCOME || years > MIN_YEARS)
      cout << "You qualify.\n";
   else
   {
      cout << "You must earn at least $"
           << MIN_INCOME << " or have been "
           << "employed more than " << MIN_YEARS
           << " years.\n";
   }
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

你的年收入是多少？ **40000**[Enter]
你在当前工作了多少年？ **2**[Enter]
你符合资格。

### 程序输出（示例输入以粗体显示）

你的年收入是多少？ **20000**[Enter]
你在当前工作了多少年？ **7**[Enter]
你符合资格。

### 程序输出（示例输入以粗体显示）

你的年收入是多少？ **30000**[Enter]
你在当前工作了多少年？ **3**[Enter]
你必须年收入至少 35000 美元，或受雇超过 5 年。

当 income >= 35000 或 years > 5 这两个表达式中有一个或两个为真时，将显示消息“你符合资格”。如果两者都为假，将打印不合格消息。

