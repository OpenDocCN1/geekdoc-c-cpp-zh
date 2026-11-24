

## 快速检查

- 3.8.1 以下表达式的值是多少，已知字符串变量 `quickCheck` 包含字符串 "My Friend I shall be pedagogic"？（第 122 页）
- `quickCheck.substr(10, 20) + " + " + quickCheck.substr(0, 9) + "."`

- 3.8.2 如果 `myString` 包含 "Hello"，以下表达式的结果是什么？（第 123 页）
- `myString.at(2)`

- 3.8.3 如果 `myString` 包含 "Hello"，以下表达式的结果是什么？（第 120 页）
- `myString.find("H");`

- 3.8.4 可以使用哪个库函数将字符转换为小写？（第 124 页）

## 问题解决案例研究

### 抵押贷款支付计算器

**问题：** 你的父母正在考虑重新融资他们的抵押贷款，并请你帮助他们进行计算。既然你正在学习 C++，你意识到可以编写一个程序来自动进行计算，从而省去大量按计算器按钮的麻烦。

**讨论：** 在第 1 章的案例研究中，我们说过，几乎任何此类问题通常都有三个明显的步骤：

- 1. 获取数据。
- 2. 计算结果。
- 3. 输出结果。

在此案例中，我们需要的数据是借款金额、贷款年限和利率。从这三个值中，可以计算出每月还款额。虽然你可以用纸笔计算为父母解决这个问题，但不如直接编写程序来解决。你可以先将数据值设为常量；以后，当你学会如何输入数值时，可以重写程序。

与父母聊天后，你发现他们房子上还欠 50,000 美元，还有整整 7 年的还款期。他们信用合作社的最新报价利率为 5.24%，且无交易费用。

### 定义常量

```
Set LOAN_AMOUNT = 50000.00
Set NUMBER_OF_YEARS = 7
Set INTEREST_RATE = 0.0524
```

## 问题解决案例研究

你隐约记得见过使用复利确定还款额的公式，但记不起来了。你决定上网查一下。

```
Amount * (1 + Monthly Interest)^Number of Payments * Monthly Interest
/ ((1 + Monthly Interest)^Number of Payments - 1
```

嗯。在电脑上做这件事可能实际上比用计算器更容易。将两个值提升到还款次数的幂看起来令人望而生畏。幸运的是，之前学过的 C++ <cmath> 头文件包含多个数学函数，其中包括幂函数。在实际将数值代入公式之前，需要先计算两个中间值：月利率和还款次数。

### 计算数值

- 将 monthlyInterest 设置为 YEARLY_INTEREST 除以 12
- 将 numberOfPayments 设置为 NUMBER_OF_YEARS 乘以 12
- 将 payment 设置为 (LOAN_AMOUNT * pow(1+monthlyInterest, numberOfPayments) * monthlyInterest) / (pow(1+monthlyInterest, numberOfPayments) - 1)

现在只需以清晰、简洁的格式打印出答案即可。让我们对浮点数值使用精度为 2 的定点格式。

### 输出结果

- 打印："For a loan amount of " LOAN_AMOUNT " with an interest rate of " YEARLY_INTEREST " and a " NUMBER_OF_YEARS " year mortgage, "
- 打印："Your monthly payments are $ " payment "."

根据该算法，我们可以创建常量和变量表，以帮助我们编写程序的声明。

### 常量

| 名称 | 值 | 功能 |
|---|---|---|
| LOAN_AMOUNT | 50000.00 | 贷款金额 |
| YEARLY_INTEREST | 0.0524 | 年利率 |
| NUMBER_OF_YEARS | 7 | 年数 |

### 变量

| 名称 | 数据类型 | 描述 |
|---|---|---|
| monthlyInterest | float | 月利率 |
| numberOfPayments | int | 还款总次数 |
| payment | int | 每月还款额 |

## 问题解决案例研究

```
// Mortgage Payment Calculator program
// This program determines the monthly payments on a mortgage given
// the loan amount, the yearly interest, and the number of years.
/////////////////////////////////////////////////////////////////
#include <iostream>       // Access cout
#include <cmath>          // Access power function
#include <iomanip>        // Access manipulators
using namespace std;

const float LOAN_AMOUNT = 50000.00; // Amount of the loan
const float YEARLY_INTEREST = 0.0524; // Yearly interest rate
const int NUMBER_OF_YEARS = 7;      // Number of years

int main()
{
   // Local variables
   float monthlyInterest;            // Monthly interest rate
   int numberOfPayments;             // Total number of payments
   float payment;                    // Monthly payment

   // Calculate values
   monthlyInterest = YEARLY_INTEREST / 12;
   numberOfPayments = NUMBER_OF_YEARS * 12;
   payment = (LOAN_AMOUNT * pow(1 + monthlyInterest, numberOfPayments)
      * monthlyInterest) /
      (pow(1 + monthlyInterest, numberOfPayments) - 1 );

   // Output results
   cout << fixed << setprecision(2) << "For a loan amount of "
        << LOAN_AMOUNT << " with an interest rate of "
        << YEARLY_INTEREST << " and a " << NUMBER_OF_YEARS
        << " year mortgage, your monthly payments are $"
        << payment << endl;
   cout << endl;
   return 0;
}
```

输出：

```
For a loan amount of 50000.00 with an interest rate of 0.05 and a 7 year mortgage,
your monthly payments are $712.35.
```

输出结果中有点奇怪。利率应该是 0.0524，而不是 0.05。使用精度为 2 的决定对于美元和美分是正确的，但对于利率来说不合适，因为利率很少是整百分比。你需要在案例研究后续练习 1 中进行此更正。

## 测试与调试

- 1. 除了 0 之外的 int 常量不应以零开头。如果以零开头，则它是八进制（基数为 8）数。
- 2. 注意整数除法。表达式 47 / 100 的结果是 0，即整数商。这是 C++ 程序中错误输出的主要来源之一。
- 3. 使用 / 和 % 运算符时，请记住不允许除以零。
- 4. 根据优先级规则仔细检查每个表达式，以确保操作按所需顺序执行。
- 5. 避免在表达式中混合使用整数和浮点数值。如果必须混合使用，请考虑使用显式类型转换以减少出错的机会。
- 6. 对于每个赋值语句，检查表达式结果的数据类型是否与赋值运算符 (=) 左侧变量的数据类型相同。如果不是，请考虑使用显式类型转换以提高清晰度和安全性。另外，请记住将浮点数值存储到 int 变量中会截断小数部分。
- 7. 对于程序中使用的每个库函数，请务必 #include 相应的头文件。
- 8. 检查对每个库函数的调用，以确认参数数量正确且参数的数据类型正确。
- 9. 对于 string 类型，字符串中字符的位置从 0 开始编号，而不是从 1 开始。
- 10. 如果程序中错误的原因不明显，请离开计算机并研究打印的程序清单。只有在理解错误根源后才修改程序。

## 总结

C++ 提供多种内置数值数据类型，其中最常用的是 int 和 float。整型基于数学整数，但计算机限制了可表示的整数值范围。浮点型基于数学中的实数概念。与整数一样，计算机限制了可表示的浮点数范围。此外，它还限制了浮点数值的精度位数。我们可以用多种形式编写 float 类型的字面量，包括科学（E）计数法。

程序的大部分计算是在算术表达式中执行的。表达式可以包含多个运算符。操作执行的顺序由优先级规则决定。在算术表达式中，先执行乘法、除法和取模运算，然后执行加法和减法。同一优先级的多个二元（两个操作数）运算从左到右分组。你可以使用括号来覆盖优先级规则。

表达式可能包含函数调用。C++ 支持两种函数：值返回函数和 void 函数。值返回函数通过将其名称和参数列表作为表达式的一部分来调用。void 函数通过将其名称和参数列表作为完整的 C++ 语句来调用。

C++ 标准库是每个 C++ 系统不可或缺的一部分。它包含许多预先编写的数据类型、函数和其他任何程序员都可以使用的项目。这些项目通过使用 C++ 预处理器的 #include 指令来访问，预处理器随后将相应的头文件插入程序中。

