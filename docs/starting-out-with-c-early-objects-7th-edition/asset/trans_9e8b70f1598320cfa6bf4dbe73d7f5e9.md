
确定银行客户是否符合特殊利率资格。程序 4-12 使用逻辑运算符。

## 程序 4-12

```
// This program determines whether a loan applicant
// qualifies for a special loan interest rate. It uses the && logical
// operator, including short-circuit
// evaluation.
#include <iostream>
using namespace std;

int main()
{
   char employed,      // Currently employed? Y or N
        recentGrad;    // Recent college graduate? Y or N

   // Is the applicant employed and a recent college graduate?
   cout << "Answer the following questions\n";
   cout << "with either Y for Yes or N for No.\n";
   cout << "Are you employed? ";
   cin >> employed;
   cout << "Have you graduated from college in the past two years? ";
   cin >> recentGrad;

   // Determine the applicant's loan qualifications
   if (employed == 'Y' && recentGrad == 'Y')
   {
      cout << "You qualify for the special interest rate.\n";
   }
   else
   {
      cout << "You must be employed and have graduated\n";
      cout << "from college in the past two years to qualify\n";
      cout << "for the special interest rate.\n";
   }
   return 0;
}
```

程序输出，示例输入以粗体显示
回答以下问题
输入 Y 表示是，N 表示否。
你是否受雇？Y[Enter]
你在过去两年内从大学毕业了吗？N[Enter]
你必须受雇并且在过去两年内从大学毕业
才能符合资格
获得特殊利率。

请注意，虽然此程序与程序 4-12 相似，但并非逻辑上完全等价。在程序 4-12 中，当表达式 employed == 'Y' 和 credit_rating == 'Y' 都为真时，会显示消息 "你符合特殊利率资格"。如果其中任何一个为假，则会显示以下消息："你必须受雇并且在特殊利率方面从大学毕业。" 当贷款申请人不符合资格时，程序 4-11 会显示不同的消息。

## || 运算符

|| 运算符称为逻辑 OR 运算符。它以两个表达式作为操作数，并创建一个表达式，当其中任何一个子表达式为真时，该表达式为真。以下是使用 || 运算符的 if 语句示例：

```
if (temperature < 20 || temperature > 100):
    print("The temperature is in the danger zone.")
```

如果 temperature 小于 20 或 temperature 大于 100，则会执行 count 语句。如果任何关系测试为真，则整个表达式为真，并执行 count 语句。

注意：被 OR 的两个东西都应该是评估为真或假的逻辑表达式。以如下方式编写 if 条件是不正确的：

```
if (temperature < 20 || > 100):
```

注意：计算机键盘上没有 || 键。使用两个 | 符号。此符号位于反斜杠键上。按 Shift 和反斜杠即可输入它。

## 表 4-8 逻辑 OR

| 表达式 | 表达式的值 |
| :--- | :--- |
| 真 || 假 | 真 (T) |
| 假 || 真 | 真 (T) |
| 假 || 假 | 假 (F) |
| 真 || 真 | 真 (T) |

OR 表达式为真只需要其中一个子表达式为真。另一个子表达式是假还是真都无关紧要。

![](img/c9f24889fd2f47832bbfd58a740f2229_348_0.png)

注意：|| 运算符也执行短路求值。如果 || 运算符左侧的子表达式为真，则不会检查右侧的子表达式。因为只需要一个子表达式为真，整个表达式才能评估为真，因此检查剩余表达式会浪费 CPU 时间。

程序 4-13 执行不同的测试以确定一个人是否符合贷款资格。这个程序确定客户每年收入至少为 35,000 美元，或受雇超过五年。

```
// This program determines whether or not an applicant
// qualifies for a loan. To qualify they must make at least $35,000 a year
// and have been on their current job for more than 5 years.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    double income;    // Annual income
    int years;        // Years at the current job

    // Get the annual income and years on the job.
    cout << "What is your annual income? ";
    cin >> income;
    cout << "How many years have you worked at your current job? ";
    cin >> years;

    // Determine if the applicant qualifies for a loan.
    if (income >= 35000 || years > 5) // When logical OR
        cout << "You qualify\n";      // for a loan.
    else
    {
        cout << "You must earn at least $35,000 or have been employed";
        cout << "for more than 5 years to qualify for a loan.\n";
    }
    return 0;
}
```

程序输出，示例输入以粗体显示
你的年收入是多少？40000[Enter]
你在当前工作中工作了多少年？2[Enter]
你符合资格

程序输出，其他示例输入以粗体显示
你的年收入是多少？30000[Enter]
你在当前工作中工作了多少年？7[Enter]
你符合资格

程序输出，其他示例输入以粗体显示
你的年收入是多少？30000[Enter]
你在当前工作中工作了多少年？3[Enter]
你必须每年收入至少 35,000 美元或受雇超过 5 年
才能符合贷款资格。

当表达式 income >= 35000 或 years >= 5 中的一个或两个为真时，会显示消息 "你符合贷款资格"。如果两者都为假，则打印不符合资格的消息。

## ! 运算符

! 运算符执行逻辑 NOT 操作。它接受一个操作数并反转其真假性。换句话说，如果表达式为真，则运算符返回假；如果表达式为假，则运算符返回真。以下是使用 ! 运算符的 if 语句：

```
if ( temperature > 100 )
    cout << "You are below the maximum temperature.\n";
```

首先，对表达式 (temperature > 100) 进行真假测试。然后将 ! 运算符应用于该值。如果表达式 (temperature > 100) 为真，则 ! 运算符返回假。如果为假，则 ! 运算符返回真。在示例中，它在询问 "温度不大于 100 吗？"

表 4-9 显示了 ! 运算符的真值表。

| 表达式 | 表达式的值 |
| :--- | :--- |
| 真 | 假 (0) |
| 假 | 真 (1) |

程序 4-14 执行与程序 4-13 相同的任务。但是，if 语句使用 ! 运算符来确定用户是否每年收入不足 35,000 美元，或在当前工作中未超过五年。

```
// This program determines whether or not an applicant qualifies
// for a loan. To qualify they must make at least $35,000 a year
// and/or have been at their current job for more than 5 years. It uses
// the logical && operator to reverse the logic of the if statement.
// (This is not recommended.)
#include <iostream>
using namespace std;

int main()
{
    double income;      // Annual income
    int years;          // Years at the current job

    // Get the annual income and years on the job
    cout << "What is your annual income? ";
    cin >> income;
    cout << "How many years have you worked at your current job? ";
    cin >> years;

    // Determine if the applicant qualifies for a loan.
    if ((income >= 35000 || years > 5))
        cout << "You qualify.\n";
    else
        cout << "You do not qualify.\n";

    return 0;
}
```

程序输出 4-14 与程序 4-13 的输出相同。

## 布尔变量和 ! 运算符

布尔变量的一个有趣特性是，只需通过命名它就可以测试其值。假设 `isMarried` 是一个布尔变量。那么测试

```
if (isMarried == true)
```

可以简单地写为

```
if (isMarried)
```

以及测试

```
if (isMarried == false)
```

可以简单地写为

事实上，这种测试布尔变量值的第二种方式更可取。这是因为 C++ 常量 true 始终具有值 1，但评估为真的条件可能评估为任何非零值。例如，C++ 有一个名为 isalpha() 的函数，用于测试字符是否为字母字符。如你所料，测试 isalpha('?') 评估为假，测试 isalpha('a') 评估为真。但是，对于某些字母字符，此函数返回除 1 以外的值来表示真。程序 4-16 说明了这一点。

## 程序 4-15
