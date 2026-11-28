

- if 语句认为值为 0 的表达式为假。这包括布尔值 false，它等价于 0。

- if 语句认为任何非 0 值的表达式为真。这包括布尔值 true，它等价于 1。

if 语句将任何非零值视为真，这一事实打开了许多可能性。关系表达式并非唯一可被测试的条件。例如，如果变量 value 是整数，则以下是 C++ 中合法的 if 语句：

```
if (value)
    cout << "It is True!";
```

如果 value 包含除 0 以外的任何数字，if 条件将求值为真，并显示消息 “It is True!”。但是，如果 value 设置为 0，if 条件将求值为假，cout 语句将被跳过。以下是另一个示例：

```
if (x + y)
    cout << "It is True!";
```

在这条语句中，x 和 y 的和将被测试。如果和为 0，则该表达式被视为假；否则被视为真。你也可以使用函数调用的返回值作为条件表达式。以下是使用 pow 函数的示例：

```
if (pow(a, b))
    cout << "It is True!";
```

这个 if 语句使用 pow 函数将 a 的 b 次方。如果结果是除 0 以外的任何值，cout 语句将被执行。

## 标志

标志是一个变量，用于指示程序中当前是否存在某个条件。由于 bool 变量保存 true 和 false 值，它们是用作标志的完美变量类型。当标志变量设置为 true 时，表示条件确实存在。当标志变量设置为 false 时，表示条件不存在，至少目前不存在。

例如，假设一个计算销售佣金的程序有一个布尔变量，定义和初始化如下所示：

```
bool salesQuotaMet = false;
```

在程序中，salesQuotaMet 变量用作标志，以指示销售人员是否已达到销售配额。当我们定义变量时，我们用 false 初始化它，因为我们还不知道销售人员是否已达到配额。假设名为 sales 的变量保存销售金额，程序中可能出现类似以下的代码。

```
if (sales > QUOTA_AMOUNT)
    salesQuotaMet = true;
```

如果测试条件为真（即 sales 大于或等于 QUOTA_AMOUNT），标志 salesQuotaMet 将被设置为 true。否则，它保持 false。

程序稍后可能会以以下方式测试标志：

```
if (salesQuotaMet)
cout << "You have met your sales quota\n";
```

如果布尔变量 salesQuotaMet 为 true，此代码将显示 “You have met your sales quota”。否则，它不显示任何内容。请注意，我们不必使用 == 运算符显式地将 salesQuotaMet 变量与值 true 进行比较。上述代码等效于以下内容：

```
if (salesQuotaMet == true)
cout << "You have met your sales quota\n";
```

## 整数标志

整数变量也可用作标志。这是因为在 C++ 中，值 0 被视为假，任何非零值都被视为真。在先前描述的销售佣金程序中，我们可以用以下语句定义 salesQuotaMet 变量：

```
int salesQuotaMet = 0; // 0 means false
```

与之前一样，我们用 0（表示 false）初始化变量，因为我们还不知道是否已达到销售配额。计算完销售额后，我们可以使用类似以下的代码：

```
if (sales >= QUOTA_AMOUNT)
salesQuotaMet = 1; // 1 means true
```

程序稍后可以这样测试标志：

```
if (salesQuotaMet) // Any value other than 0 evaluates to true
cout << "You have met your sales quota\n";
```

这等效于以下内容：

```
if (salesQuotaMet != 0)
cout << "You have met your sales quota\n";
```

![](img/9245f44394d422ccff065269d9e9978e_194_0.png)

## 检查点

- 4.5 编写一个 if 语句，执行以下逻辑：如果变量 price 的值大于 500，则将 0.2 赋给变量 discountRate。

- 4.6 编写一个 if 语句，如果 hours 大于 40，则将 payRate 乘以 1.5。

- 4.7 编写一个 if 语句，执行以下逻辑：如果变量 sales 大于 50,000，则将 0.25 赋给 commissionRate 变量，并将 250 赋给 bonus 变量。

- 4.8 判断正误：以下两个 if 语句执行相同的操作。

```
if (calls == 20)
rate *= 0.5;
```

```
if (calls == 20)
rate *= 0.5;
```

- 4.9 编写一个 if 语句，执行以下逻辑：如果名为 ticketsSold 的变量等于 200，则将布尔标志变量 soldout 设置为 true。

- 4.10 编写一个 if 语句，如果布尔标志变量 soldout 设置为 true，则打印 “The performance is sold out”。

- 4.11 虽然以下代码片段在语法上是正确的，但每个都包含一个错误。找出错误并说明问题所在。

- A)

```
hours = 12;
 if (hours > 40);
 cout << " hours qualifies for over-time.\n";
```

- B)

```
interestRate = .05;
 if (interestRate = .07)
 cout << "This account is earning the maximum rate.\n";
```

- C)

```
interestRate = .05;
 if (interestRate > .07)
 cout << "This account earns a $10 bonus.\n";
 balance += 10.0;
```

## 4.3 if/else 语句

概念：if/else 语句在 if 条件为真时执行一组语句，在条件为假时执行另一组语句。

if/else 语句是 if 语句的扩展。图 4-4 显示了该语句的一般格式以及直观描述其工作原理的流程图。

### 图 4-4

```
if ( condition )
 {
 statement set 1;
 }
 else
 {
 statement set 2;
 }
```

![](img/9245f44394d422ccff065269d9e9978e_195_0.png)

与 if 语句一样，会测试一个条件。如果条件为真，将执行包含一个或多个语句的块。但是，如果条件为假，将执行不同的一组语句。程序 4-3 使用 if/else 语句和取模运算符来确定一个数字是奇数还是偶数。

程序 4-3

```cpp
// This program uses the modulus operator to determine
// if a number is odd or even. If the number is evenly divisible
// by 2, it is an even number. A remainder indicates it is odd.
#include <iostream>
using namespace std;

int main()
{
   int number;

   cout << "Enter an integer and I will tell you if it\n";
   cout << "is odd or even. ";
   cin >> number;
   if (number % 2 == 0)
       cout << number << " is even.\n";
   else
       cout << number << " is odd.\n";
   return 0;
}
```

程序输出，示例输入以粗体显示

```
Enter an integer and I will tell you if it
is odd or even. 17[Enter]
17 is odd.
```

if 语句末尾的 else 部分指定在条件为假时要执行的一条或多条语句。当 number % 2 不等于 0 时，将打印一条消息指示该数字是奇数。请注意，程序只会在 if/else 语句中选择两条路径之一。如果将计算机程序中的语句视为沿路走下去的步骤，可以将 if/else 语句视为路口。它导致程序执行遵循两条互斥路径之一。

请注意构建 if/else 语句所使用的编程风格。单词 else 与 if 处于相同的缩进级别。由 if 和 else 控制执行的语句都缩进一级。这使得任何阅读代码的人都能直观地看到两条可能的执行路径。

## 何时使用 if 以及何时使用 if/else

当存在两个可能条件时，初学者有时不确定是使用两个独立的 if 语句还是一个 if/else 语句。以下是基本规则：如果两个条件都可能为真或都可能为假，请使用两个独立的 if 语句。以下是一个示例：

```cpp
if (score >= 60)
    cout << "You passed. \n";    // Use 2 if statements here
if (score >= 80)
    cout << "Good job. \n";
```

