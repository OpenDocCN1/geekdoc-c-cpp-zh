

### 程序 4-10（续）

```cpp
int choice;       // Menu choice
int months;       // Number of months
double charges;   // Monthly charges

// Display the menu and get the user's choice
cout << "\tHealth Club Membership Menu\n\n";
cout << "1. Standard Adult Membership\n";
cout << "2. Child Membership\n";
cout << "3. Senior Citizen Membership\n";
cout << "4. Quit the Program\n\n";
cout << "Enter your choice: ";
cin >> choice;

// Set the numeric output formatting
cout << fixed << showpoint << setprecision(2);

// Use the menu selection to execute the correct set of actions
if (choice == 1)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * ADULT_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 2)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * CHILD_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice == 3)
{
    cout << "For how many months? ";
    cin >> months;
    charges = months * SENIOR_RATE;
    cout << "\nThe total charges are $" << charges << endl;
}
else if (choice != 4)
{
    cout << "\nThe valid choices are 1 through 4.\n"
        << "Run the program again and select one of those.\n";
}
return 0;
}
```

### 带有示例输入的程序输出（输入以粗体显示）

健身俱乐部会员菜单
1. 标准成人会员
2. 儿童会员
3. 老年公民会员
4. 退出程序
Enter your choice: 3[Enter]
For how many months? 4[Enter]
The total charges are $400.00

请注意，第 10 至 12 行定义了三个 double 常量 ADULT_RATE、CHILD_RATE 和 SENIOR_RATE。这些常量保存了成人、儿童和老年公民会员的月度会员费。另请注意，当用户做出无效菜单选择时，程序会提示用户。如果输入的数字不是 1、2、3 或 4，则会打印一条错误消息。这称为输入验证。

## 嵌套 if 语句

**概念：** 若要测试多个条件，可以将一个 if 语句嵌套在另一个 if 语句中。

可以将一个 if 语句或 if/else 语句放在另一个 if 语句中。这种结构称为嵌套 if，它允许你测试多个条件，以确定应执行哪个代码块。例如，考虑一个银行程序，用于确定银行客户是否有资格获得贷款的特殊低利率。要符合资格，必须同时满足两个条件：

- 1. 客户必须目前受雇。
- 2. 客户必须最近从大学毕业（过去两年内）。

### 图 4-7

![](img/b0fd593dc94af7459b788a558d2ae110_219_0.png)

如果我们按照此图中的执行流程来看，首先会测试表达式 employed == 'Y'。如果该表达式为假，则无需执行任何其他测试。我们知道客户不符合特殊利率资格。但是，如果该表达式为真，则需要测试第二个条件。这是通过一个嵌套决策结构来完成的，该结构测试表达式 recentGrad == 'Y'。如果这个表达式也为真，则客户符合特殊利率资格。如果第二个表达式为假，则客户不符合资格。程序 4-11 显示了与流程图逻辑对应的代码。它将一个 if/else 语句嵌套在另一个 if/else 语句中。

### 程序 4-11

```cpp
// This program determines whether a loan applicant qualifies for
// a special loan interest rate. It uses nested if/else statements.
#include <iostream>
using namespace std;

int main()
{
   char employed, // Currently employed? (Y or N)
      recentGrad; // Recent college graduate? (Y or N)

   // Is the applicant employed and a recent college graduate?
   cout << "Answer the following questions\n";
   cout << "with either Y for Yes or N for No.\n";

   cout << "Are you employed? ";
   cin >> employed;
   cout << "Have you graduated from college in the past two years? ";
   cin >> recentGrad;

   // Determine the applicant's loan qualifications
   if (employed == 'Y')
   {
      if (recentGrad == 'Y') // Employed and a recent grad
      {
         cout << "You qualify for the special interest rate.\n";
      }
      else // Employed but not a recent grad
      {
         cout << "You must have graduated from college in the past\n";
         cout << "two years to qualify for the special interest rate.\n";
      }
   }
```

### 程序 4-11（续）

```cpp
33 else // Not employed
34 {
35 cout << "You must be employed to qualify for the "
36 << "special interest rate. \n";
37 }
38 return 0;
39 }
```

### 带有示例输入的程序输出（输入以粗体显示）

回答以下问题
对于是或否，请分别输入 Y 或 N。
你是否受雇？ N[Enter]
你是否在过去两年内从大学毕业？ Y[Enter]
你必须受雇才能符合特殊利率资格。

### 带有其他示例输入的程序输出（输入以粗体显示）

回答以下问题
对于是或否，请分别输入 Y 或 N。
你是否受雇？ Y[Enter]
你是否在过去两年内从大学毕业？ N[Enter]
你必须在过去两年内从大学毕业
才能符合特殊利率资格。

### 带有其他示例输入的程序输出（输入以粗体显示）

回答以下问题
对于是或否，请分别输入 Y 或 N。
你是否受雇？ Y[Enter]
你是否在过去两年内从大学毕业？ Y[Enter]
你符合特殊利率资格。

让我们仔细看看这个程序。第 21 行开始的 if 语句测试表达式 employed == 'Y'。如果该表达式为真，则执行第 23 行开始的内部 if 语句。但是，如果外部表达式为假，程序将跳转到第 33 行，并执行外部 else 块中的语句。

在调试带有嵌套 if/else 语句的程序时，了解每个 else 对应哪个 if 语句非常重要。将每个 else 与正确的 if 匹配的规则是：else 与最近的前一个没有自己的 else 的 if 语句匹配。当语句缩进正确时，这更容易看出来。图 4-8 显示了与程序 4-11 中第 21 至 37 行类似的行。它说明了每个 else 应该如何与其所属的 if 对齐。这些视觉提示很重要，因为嵌套 if 语句可能非常长且复杂。

### 图 4-8

![](img/b0fd593dc94af7459b788a558d2ae110_222_0.png)

## 检查点

4.21 如果执行以下代码，当用户输入 5、15、30、-1 时，它会显示什么？

```cpp
cout << "Enter a number: ";
cin >> number;
if (number > 0)
{
    cout << "Zero ";
    if (number > 10)
    {
        cout << "Ten ";
        if (number > 20)
        {
            cout << "Twenty ";
        }
    }
}
```

4.22 如果执行以下代码，当用户输入 15 18、15 10、9 7 时，它会显示什么？

```cpp
cout << " Enter the number of team wins and number of team losses: ";
cin >> teamWins >> teamLosses;
if (teamWins > teamLosses)
{
    if(teamWins > 10)
        cout << "You are the champions. \n";
    else
        cout << "You have won more than 50% of your games. \n";
}
else
    cout << "Good luck in the rest of your games. ";
```

## 4.7 逻辑运算符

**概念：** 逻辑运算符将两个或多个关系表达式连接为一个，或反转表达式的逻辑。

在上一节中，你了解了程序如何使用两个 if 语句来测试两个条件。在本节中，你将了解如何使用逻辑运算符将两个或多个关系表达式组合为一个。表 4-6 列出了 C++ 的逻辑运算符。

| 运算符 | 含义 | 作用 |
|---|---|---|
| && | AND（与） | 将两个表达式连接为一个。两个表达式都必须为真，整体表达式才为真。 |
| \|\| | OR（或） | 将两个表达式连接为一个。一个或两个表达式必须为真，整体表达式才为真。只需其中一个为真即可，与哪个为真无关。 |
| ! | NOT（非） | 反转表达式的“真假”。它使真表达式变为假，使假表达式变为真。 |

### && 运算符

&& 运算符称为逻辑与运算符。它以两个表达式作为操作数，并创建一个仅在两个子表达式都为真时才为真的表达式。以下是使用 && 运算符的 if 语句示例：

```cpp
if ((temperature < 20) && (minutes > 12))
    cout << "The temperature is in the danger zone.";
```

请注意，被与在一起的两个表达式都是计算结果为真或假的完整表达式。首先计算 temperature < 20 以产生真或假的结果。然后计算 minutes > 12 以产生真或假的结果。最后，将这两个结果与在一起，以得出整个表达式的最终结果。只有当 temperature 小于 20 且 minutes 大于 12 时，cout 语句才会执行。如果任一关系测试为假，则整个表达式为假，cout 语句不会执行。

表 4-7 显示了 && 运算符的真值表。真值表列出了两个表达式可能具有的所有值组合，以及连接这两个表达式的 && 运算符返回的结果值。如表所示，两个子表达式都必须为真，&& 运算符才会返回真值。

