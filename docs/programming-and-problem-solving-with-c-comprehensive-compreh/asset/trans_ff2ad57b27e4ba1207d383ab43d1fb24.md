

计算机跳过 then 子句，直接执行 If 语句之后的语句——即将 result 设置为 0 的赋值语句。不幸的结果是，无论 result 的初始值是什么，它最终都会变成 0！

这里的教训是不要仅仅依赖缩进；你无法欺骗编译器。如果你想为 then 或 else 子句使用复合语句，必须包含左右花括号。

## 一个常见的错误

此前我们曾警告过不要混淆 = 运算符与 == 运算符。下面是一个例子，每个 C++ 程序员在其职业生涯中肯定至少会犯一次这样的错误：

```
cin >> n;
if (n = 3)
    cout << "n equals 3";    // Wrong
else
    cout << "n doesn't equal 3";
```

这段代码总是打印出

n 等于 3

无论输入的 n 是什么。

原因如下：我们在 If 测试中使用了错误的运算符。表达式 n = 3 不是逻辑表达式；它是赋值表达式。（如果赋值写成以分号结尾的独立语句，则它是赋值语句。）赋值表达式有一个值（这里是 3）和一个副作用（将 3 存储到 n 中）。在我们示例的 If 语句中，计算机发现被测试表达式的值为 3。因为 3 是非零值，因此被强制转换为 true，所以无论 n 的值是什么，then 子句都会被执行。更糟糕的是，赋值表达式的副作用是将 3 存储到 n 中，破坏了原先的内容。

我们的意图不是聚焦于赋值表达式；我们会在书中后面讨论它们的用法。现在重要的是，你要看到当你本想使用 == 时却使用 = 所产生的影响。程序可以正确编译，但运行结果不正确。在调试有故障的程序时，始终要检查你的 If 语句，看是否犯了这个特定的错误。

## 软件维护案例研究：输出不正确

### 维护任务

当你帮助父母办理抵押贷款时，你编写了一个程序，用于根据借款金额、利率和年数来确定每月还款额。你把同一个程序给了一位朋友，供她购车时使用。她说该程序给出了非常奇怪的结果。你要求她提供错误输出的示例。她说，对于借款 3000 美元、期限 2 年、利率 6.8% 的情况，程序给出了一个荒谬的高额还款额。

### 验证行为

每当用户报告错误时，你应该首先确保自己能够重现报告的行为。这为隔离问题和测试你的修改设置了必要条件。你使用朋友提供的数据运行程序，结果似乎合理。

贷款金额：3000.00

利率：0.0680

年数：2

每月还款额：134.05

因为你无法让程序出现该错误，所以你回去向朋友询问更多问题。（请记住，这是我们的问题解决策略之一，它们同样适用于调试和编写新应用程序。）“你得到的荒谬的高额付款是多少？”你问她。你的朋友说，她得到的付款金额是 1700.035647311262。显然，每月 1700.03 美元，为期 2 年，是不正确的。哪里出了问题？

就像修车工可能需要和车主一起试驾才能了解问题所在一样，有时你必须坐下来观察用户运行你的应用程序。你请朋友向你展示发生了什么。以下是她所做的：

贷款金额：3000.00

利率：6.8000

年数：2

每月还款额：1700.04

啊哈！你编写的代码是将利率读取为小数形式，而她却是按百分比输入的！解决这个问题有一个简单的方法。你可以告诉她以小数形式输入利率，这样你根本不需要修改代码。这种“修复”方法被称为变通方法。

她可以这样做，但她说：“在脑子里做数学运算很烦人。为什么你不能修改程序，让它以人们通常书写的方式接受百分比呢？”她说得很对。作为程序员，你以一种对自己更方便的方式编写了代码。但一个好的应用程序应该设计得让用户更容易使用，这就是我们所说的用户友好。如果其他人会使用你的应用程序，你就必须这样思考。

为了让你的朋友满意，你必须修改程序，先将输入的百分比除以 100。但随后你想起，你还把程序给了一位数学专业的朋友，她更喜欢以小数形式输入百分比。程序可以询问用户的偏好，但同样，这会增加用户的工作量。你该怎么办？如何以最少的麻烦来兼容这两类用户？

显然，应用程序中必须有一个分支，用于在“将百分比除以 100”和“按输入值使用”之间进行选择。贷款利率通常不超过约 25%，也不低于四分之一百分比。因此，我们可以简单地规定：任何大于或等于 0.25 的数都被视为百分比，而小于该数的则被视为小数形式。因此，必要的 If 语句应写为：if (yearlyInterest >= 0.25) // Assume percent entered yearlyInterest = yearlyInterest / 100.0;

仅此一处更改吗？要让程序进行正确计算，仅需这些。然而，你的朋友表示，最好有一个使用键盘输入和输出而不是文件的版本。让我们使这个版本使用键盘输入和输出，并在输入提示中包含我们的假设。

### 修改后的代码

你调出包含源代码的文件以便修改。你也重新熟悉一下复利公式：Amount x (1 + Monthly Interest)^Number of Payments x Monthly Interest / ((1 + Monthly Interest)^Number of Payments - 1)

然后你输入修订后的输入和输出以及 If 语句。下面的代码中突出显示了更改。

```
// Mortgage Payment Calculator program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, and the number of
// years.
//********************************************************************
#include <cmath>
#include <iomanip>
#include <iostream>
using namespace std;

int main()
{
   // Input variables
   float loanAmount;
   float yearlyInterest;
   int numberOfYears;

   // Local variables
   float monthlyInterest;
   int numberOfPayments;
   float payment;

   // Prompts
   cout << "Input loan amount, interest rate, and number of years."
        << endl
        << "An interest rate of less than 0.25 is assumed to be "
        << "a decimal rather than a percent." << endl;

   // Read values
   cin >> loanAmount >> yearlyInterest >> numberOfYears;

   // Calculate values
   if (yearlyInterest >= 0.25)      // Assume percent entered
      yearlyInterest = yearlyInterest / 100.0;
   monthlyInterest = yearlyInterest / 12;
   numberOfPayments = numberOfYears * 12;
   payment = (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
         * monthlyInterest)
         / (pow(1 + monthlyInterest, numberOfPayments) - 1 );

   // Output results
   cout << fixed << "Loan amount: " << setprecision(2)
        << loanAmount << endl << "Interest rate: "
        << setprecision(4) << yearlyInterest * 100.0 << "%" << endl
        << "Number of years: " << numberOfYears << endl;
   cout << fixed
        << "Monthly payment: " << setprecision(2) << payment << endl;

   return 0;
}
```

以下是该应用程序两次测试运行的输出，一次是以百分比输入数据，一次是以小数输入数据：

```
Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
3000 6.8 2
Loan amount: 3000.00
Interest rate: 6.80%
Number of years: 2
Monthly payment: 134.05
```

```
Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
3000 0.068 2
Loan amount: 3000.00
Interest rate: 6.80%
Number of years: 2
Monthly payment: 134.05
```

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_298_0.png)

- 5.3.1 编写一个 If-Then-Else 语句，使用问题 5.2.2 中的测试来输出 "Above freezing." 或 "Freezing or below."。（第 193–195 页）
- 5.3.2 为什么必须为 If 语句的两个操作都提供代码？（第 192 页）
- 5.3.3 If 语句括号中的表达式必须求值为什么数据类型？（第 193 页）

## 5.4 嵌套 If 语句

If 语句中的语句没有限制。因此，If 中嵌套 If 是可以的。事实上，If 中嵌套 If 中再嵌套 If 也是合法的。唯一的限制是，人们无法遵循过于复杂的结构，并且

