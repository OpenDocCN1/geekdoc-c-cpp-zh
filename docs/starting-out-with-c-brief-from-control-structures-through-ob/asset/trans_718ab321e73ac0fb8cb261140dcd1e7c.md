

| 如果客户购买这么多本书 | 将赠送这么多张优惠券。 |
|---|---|
| 1 | |
| 2 | |
| 3 | |
| 4 | |
| 5 | |
| 10 | |

4.19 编写嵌套 if 语句，执行以下测试：如果 amount1 大于 10 且 amount2 小于 100，则显示两者中较大的一个。

## 4.9 逻辑运算符

概念：逻辑运算符将两个或多个关系表达式连接为一个，或反转表达式的逻辑。

在上一节中，您了解了程序如何使用两个 if 语句测试两个条件。在本节中，您将了解如何使用逻辑运算符将两个或多个关系表达式组合为一个。表 4-6 列出了 C++ 的逻辑运算符。

表 4-6

| 运算符 | 含义 | 作用 |
|---|---|---|
| `&&` | AND | 将两个表达式连接为一个。整体表达式为真，要求两个表达式都为真。 |
| `||` | OR | 将两个表达式连接为一个。整体表达式为真，要求一个或两个表达式都为真。只需其中一个为真即可，与哪个为真无关。 |
| `!` | NOT | ! 运算符反转表达式的“真假”。它使真表达式变为假，使假表达式变为真。 |

### && 运算符

&& 运算符称为逻辑 AND 运算符。它以两个表达式作为操作数，仅当两个子表达式都为真时才创建一个为真的表达式。以下是使用 && 运算符的 if 语句示例：

```cpp
if (temperature < 20 && minutes > 12)
    cout << "The temperature is in the danger zone.";
```

在上述语句中，两个关系表达式被组合为一个单一表达式。仅当 temperature 小于 20 且 minutes 大于 12 时，cout 语句才会执行。如果任一关系测试为假，整个表达式为假，cout 语句不会执行。

> **提示：** 必须在 `&&` 运算符两侧提供完整的表达式。例如，以下写法不正确，因为 `&&` 运算符右侧的条件不是一个完整的表达式。
>
> `temperature > 0 && < 100`
>
> 该表达式必须重写为
>
> `temperature > 0 && temperature < 100`

表 4-7 显示了 `&&` 运算符的真值表。真值表列出了两个表达式可能具有的所有值组合，以及连接这两个表达式的 `&&` 运算符返回的结果值。

表 4-7

| 表达式 | 表达式的值 |
|---|---|
| true `&&` false | false (0) |
| false `&&` true | false (0) |
| false `&&` false | false (0) |
| true `&&` true | true (1) |

如表所示，`&&` 运算符要返回真值，两个子表达式都必须为真。

> **注意：** 如果 `&&` 运算符左侧的子表达式为假，则不会检查右侧的表达式。因为只要一个子表达式为假，整个表达式就为假，检查剩余表达式会浪费 CPU 时间。这称为 *短路求值*。

`&&` 运算符可用于简化原本需要使用嵌套 if 语句的程序。程序 4-16 执行的操作与程序 4-11 类似，用于判定银行客户是否符合特殊利率资格。该程序使用了逻辑运算符。

### 程序 4-16

```cpp
// This program demonstrates the && logical operator.
#include <iostream>
using namespace std;

int main()
{
   char employed, // Currently employed, Y or N
         recentGrad; // Recent graduate, Y or N

// Is the user employed and a recent graduate?
cout << "Answer the following questions\n";
cout << "with either Y or Yes or ";
cout << "N for No.\n";
cout << "Are you employed? ";
cin >> employed;
cout << "Have you graduated from college ";
cout << "in the past two years? ";
cin >> recentGrad;
// Determine the user's loan qualifications.
if (employed == 'Y' && recentGrad == 'Y')
{
    cout << "You qualify for the special ";
    cout << "interest rate.\n";
}
else
{
    cout << "You must be employed and have\n";
    cout << "graduated from college in the\n";
    cout << "past two years to qualify.\n";
}
return 0;
}
```

**程序输出（示例输入以粗体显示）**
回答以下问题
输入 Y 表示是，N 表示否。
您是否受雇？ **Y [Enter]**
您在过去两年内从大学毕业了吗？ **N [Enter]**
您必须受雇并且
在过去两年内从大学毕业
才符合资格。

**程序输出（示例输入以粗体显示）**
回答以下问题
输入 Y 表示是，N 表示否。
您是否受雇？ **N [Enter]**
您在过去两年内从大学毕业了吗？ **Y [Enter]**
您必须受雇并且
在过去两年内从大学毕业
才符合资格。

**程序输出（示例输入以粗体显示）**
回答以下问题
输入 Y 表示是，N 表示否。
您是否受雇？ **Y [Enter]**
您在过去两年内从大学毕业了吗？ **Y [Enter]**
您符合特殊利率资格。

仅当表达式 `employed == 'Y'` 和 `recentGrad == 'Y'` 都为真时，才会显示消息 "you qualify for the special interest rate"。如果其中任何一个为假，将打印消息 "You must be employed and have graduated from college in the past two years to qualify."。

> **注意：** 虽然相似，但程序 4-16 并不等同于程序 4-11 的逻辑。例如，程序 4-16 不会显示消息 “You must be employed to qualify.”

### || 运算符

|| 运算符称为逻辑 OR 运算符。它以两个表达式作为操作数，只要任一子表达式为真，就创建一个为真的表达式。以下是使用 || 运算符的 if 语句示例：

```cpp
if (temperature < 20 || temperature > 100)
    cout << "The temperature is in the danger zone.";
```

如果 temperature 小于 20 或 temperature 大于 100，则会执行 cout 语句。如果任一关系测试为真，整个表达式为真，并执行 cout 语句。

> **提示：** 必须在 || 运算符两侧提供完整的表达式。例如，以下写法不正确，因为 || 运算符右侧的条件不是一个完整的表达式。
> temperature < 0 || > 100
> 该表达式必须重写为
> temperature < 0 || temperature > 100

表 4-8 显示了 || 运算符的真值表。

| 表达式 | 表达式的值 |
| :--- | :--- |
| true || false | true (1) |
| false || true | true (1) |
| false || false | false (0) |
| true || true | true (1) |

OR 表达式只要有一个子表达式为真即可为真。另一个子表达式是真还是假都无关紧要。

> **注意：** || 运算符也执行短路求值。如果 || 运算符左侧的子表达式为真，则不会检查右侧的表达式。因为只需要一个子表达式为真，检查剩余表达式会浪费 CPU 时间。

程序 4-17 执行不同的测试以判定个人是否符合贷款资格。该程序用于确定客户的年收入是否至少为 35,000 美元，或是否受雇超过五年。

### 程序 4-17

```cpp
// This program asks the user for annual income and
// the number of years of employment at the current
// job. The || operator is used in an if statement that
// determines if the income is at least $35,000 or the time
// on the job is more than 5 years.
#include <iostream>
using namespace std;

int main()
{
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
   if (income >= 35000 || years > 5)
      cout << "You qualify.\n";
   else
   {
      cout << "You must earn at least $35,000 or have\n";
      cout << "been employed for more than 5 years.\n";
   }
   return 0;
}
```

**程序输出（示例输入以粗体显示）**
您的年收入是多少？ **40000 [Enter]**
您在当前工作中工作了多少年？ **2 [Enter]**
您符合资格。

**程序输出（示例输入以粗体显示）**
您的年收入是多少？ **20000 [Enter]**
您在当前工作中工作了多少年？ **7 [Enter]**
您符合资格。

**程序输出（示例输入以粗体显示）**
您的年收入是多少？ **30000 [Enter]**
您在当前工作中工作了多少年？ **3 [Enter]**
您必须年收入至少 35,000 美元或
受雇超过 5 年。

当表达式 income >= 35000 或 years > 5 中的任一或两者都为真时，将显示消息 "You qualify.\n"。如果两者都为假，将打印不合格消息。

