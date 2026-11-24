

## 软件维护案例研究：重构程序

**维护任务：** 在第3章的问题求解案例研究中，我们编写了一个抵押贷款付款计算器。在第4章的软件维护案例研究中，我们将其更改为使用文件I/O。在第5章，我们修改了输入，允许将利率以小数或百分比形式输入。在第6章，我们扩展了程序的功能，包括计算贷款期间支付的总利息以及允许在一次运行中输入多笔贷款的数据。不用说，到现在这个程序已经变得相当长且复杂。是时候重构它了。

当维护项目的目标是在不改变程序功能的前提下提高其可维护性时，该过程称为重构。由于这个程序被更改过很多次，它从问题描述开始。功能分解是基于问题的已知解决方案进行的。在许多情况下，该过程涉及将现有语句组织成封装的函数，以便代码更易于理解和修改。

> 重构 在不改变功能的前提下修改代码以提高其质量

## 问题描述：编写一个程序，计算贷款的月供，已知贷款金额、贷款期限（年）和利率（小数或百分比形式）。输入值、月供和支付的总利息应在标准输入设备上打印。

我们添加的循环基于贷款付款：负贷款付款结束处理。这里我们也这样做。主模块可以根据此问题描述编写，无需进一步讨论。

```
Main Level 0
Get loan amount
WHILE loan amount is greater than zero
   Get rest of input (interest and number of years)
   Set numberOfPayments to numberOfYears * 12
   Determine payment
   Set totalInterest to payment * numberOfPayments - loanAmount
   Print results
Get loan amount
```

### GetLoanAmt(输出: loanAmount) 第1级

在原始设计中，我们将所有提示一起打印，并在循环结束时再次全部打印。更好的设计是将贷款金额的提示与其他值的提示分开，并在即将读取相应值之前发出每种提示。

```
Print "Input loan amount. A negative loan amount ends the processing."
Read loanAmount
```

## 软件维护案例研究：重构程序

### GetRest(输出: monthlyInterest, numberOfYears)

```
Get monthlyInterest
Get Years
```

### GetInterest(输出: monthlyInterest)

请记住，年利率可以以百分比或小数值形式输入。GetInterest模块可以决定输入使用了哪种形式，并将相应的值返回给调用模块。

```
Print "Input interest rate. An interest rate of less than 0.25 is assumed to be "
" a decimal rather than a percentage."
Read yearlyInterest
IF (yearlyInterest greater than or equal to 0.25)
Set yearlyInterest to yearlyInterest / 100
Set monthlyInterest to yearlyInterest / 12
```

### GetYears(输出: numberOfYears)

```
Print "Enter number of years of the loan."
Read numberOfYears
```

### DeterminePayment(输出: payment;
输入: loanAmount, monthlyInterest, numberOfPayments)

```
Set payment to (loanAmount * pow(1 + monthlyInterest, numberOfPayments))
* monthlyInterest)/(pow(1 + monthlyInterest, numberOfPayments) - 1);
```

### PrintResults(输入: loanAmount, yearlyInterest, numberOfPayments,
payment, totalInterest)

在原始版本中，我们在输出语句中计算了总利息，因为该计算是一个附加功能。在这里，我们将其放在了主模块中应有的位置。但是，我们将利率转换为百分比作为输出的一部分。

```
Print "Loan amount: "loanAmount
Print "Interest rate: "interestRate * 100, "%"
Print "Number of payments: "numberOfPayments
Print "Monthly payments: "payment
Print "Total interest: "totalInterest
```

关于此分解有几点需要注意。首先，在需要时发出提示可以避免重复请求利率和贷款期限。第二，一个模块——GetLoanAmt——在设计中的两个不同位置被调用。第三，模块PrintResults没有格式信息。在设计阶段，我们可以指定输出应该是什么样子，但不能指定如何进行格式化，这特定于C++实现。如果有特定的格式要求，它们将出现在问题描述中。

## 模块结构图

![](img/072322c3be4443731901ac3fb2a79d1a_394_0.png)

对于这样一个简单的问题，这看起来是一个非常复杂的设计。我们真的需要将每个模块表示为C++函数吗？答案取决于你的编程风格。有些模块肯定应该是函数——例如，PrintResults。其他模块可能不应该是函数——例如，GetYears。是否将剩余模块实现为函数取决于程序员。如前所述，关键问题是使用函数是否使程序更易于理解。“更易于理解”因人而异。

在这里，我们选择将除GetYears之外的所有模块转换为函数。虽然GetLoanAmt只有两行长，但它从两个位置被调用，因此应该是一个函数。模块DeterminePayment只有一条语句长，但它是一个复杂的语句。将公式推送到较低级别是合适的。读者不需要知道付款金额是如何计算的。

第一步是创建函数原型，确保所有输出和输入/输出参数都在相应的数据类型上附加了&符号。请注意，我们在原型中包含参数名称，因为我们使用有意义的标识符有助于自动记录每个参数的作用。

```
void GetLoanAmt(float& loanAmount)
void GetRate(float& monthlyInterest, int& numberOfYears)
void GetInterest(float& monthlyInterest)
void DeterminePayment(float loanAmount, int yearlyInterest,
    int numberOfPayments, float& payment)
```

## 软件维护案例研究：重构程序

我们建议在每个参数旁边用描述性注释来记录模块，并标记数据流向。我们确实在每个模块参数上显示了数据流向，但只有在参数名称不自解释时才需要记录（注释）参数。

在C++中，类型上没有&符号表示其数据流向为输入。如果参数带有&符号，它是输出或输入/输出参数。输出更常见，因此我们不明确记录这种情况。当值既被使用又被更改时，添加注释将其标识为输入/输出会很有用。本问题中没有这样的示例。

```
// Loan Calculator program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, number of years,
// and total interest paid over the period of the loan.
// The process repeats until a negative loan amount is entered.
//*******************************************************************
#include <cmath>
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void GetLoanAmt(float& loanAmount);
void GetRest(float& monthlyInterest, int& numberOfYears);
void GetInterest(float& monthlyInterest);
void DeterminePayment(float loanAmount, float monthlyInterest,
                     int numberOfPayments, float monthlyInterest,
                     float& payment, float yearlyInterest,
                     int numberOfPayments, float payment);
void PrintResults(float loanAmount, float yearlyInterest,
                  int numberOfPayments, float payment,
                  float totalInterest);

int main()
{
   // Variable declarations
   float loanAmount;
   int numberOfYears;
   float monthlyInterest;
   int numberOfPayments;
   float payment;
   float totalInterest;

   // Calculate payments
   GetLoanAmt(loanAmount);
   while (loanAmount > 0)
   {
      GetRest(monthlyInterest, numberOfYears);
      numberOfPayments = numberOfYears * 12;
