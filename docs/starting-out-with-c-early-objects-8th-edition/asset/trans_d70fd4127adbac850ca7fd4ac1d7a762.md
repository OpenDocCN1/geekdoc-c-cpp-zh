

尝试使用表 5-2 中显示的四个测试用例运行程序。程序包含五个逻辑错误。但是，如果仅使用这四个测试用例运行，则不会揭示任何错误。测试数据设计得不够仔细，无法捕获它们。测试 1、2 和 3 实际上只是同一测试的三个版本。它们都只是检查程序能否为单个学生计算出正确的平均值，且结果没有小数位数。最后一个测试检查程序能否捕获一个太小或太大的单个无效值，但不检查如果为同一输入输入第二个无效值会发生什么。表 5-3 包含一组更好的测试，并说明了测试程序时应该检查的一些事项。这些测试将揭示程序的所有五个错误。

## Table 5-3 Modified Test Plans for Program 5-24

| Test | Name | Score 1 | Score 2 | Purpose | Expected Outcome |
|---|---|---|---|---|---|
| 1 | Mary | 80 | 80 | 程序能正确处理整数结果和带小数的结果。程序可以循环以处理多个学生。当名字输入 Q 时程序结束。 | 80.0 |
| | Bill | 70 | 80 | | 75.0 |
| | Tom | 80 | 91 | | 85.5 |
| | Q | | | | 程序结束 |
| 2 | Sam | -1 then 1 | 101 then 99 | 程序能正确处理无效分数，即使连续输入多个错误分数。程序会立即捕获超出有效范围的错误输入（例如，-1 和 101）。当名字输入 q 时程序结束。 | 50.0 |
| | Ted | -1 then -2 then 1 | 200 then 500 then 99 | | 50.0 |
| | q | | | | 程序结束 |
| 3 | Bob | 0 | 100 | 程序允许有效范围两端的值。 | 50.0 |
| | q | | | | 程序结束 |

使用表 5-3 中的测试用例重新运行程序 5-24，并检查错误输出以识别错误。然后看看你能否修复它们。不要重写程序。只需做出纠正错误所需的最小更改。现在使用表 5-3 中的测试用例再次测试程序。继续修改并重新测试，直到程序成功通过所有这三个测试用例。正确的解决方案可以在第 5 章程序文件夹的 pr5-24B.cpp 文件中找到，位于本书的配套网站上。

## 5.14 Central Mountain Credit Union Case Study

中央山地信用合作社的经理要求你编写一个贷款摊销程序，他的贷款官员可以在笔记本电脑上运行。程序应具备以下功能。

### Problem Statement

给定贷款金额、年利率和贷款年限后，程序必须确定并显示每月还款额。然后，它必须创建并显示一个摊销表，列出贷款每个月的以下信息：

- payment number
- amount of that month’s payment that was applied to interest
- amount of that month’s payment that was applied to principal
- balance after that payment.

以下报告可作为模型。它显示了 2000 美元贷款、年利率 7.5%、期限 0.5 年（即 6 个月）的所有所需信息。

```
Monthly payment: $340.66
```

| Month | Interest | Principal | Balance |
|---|---|---|---|
| 1 | 12.50 | 328.16 | 1671.84 |
| 2 | 10.45 | 330.21 | 1341.62 |
| 3 | 8.39 | 332.28 | 1009.34 |
| 4 | 6.31 | 334.35 | 674.99 |
| 5 | 4.22 | 336.44 | 338.55 |
| 6 | 2.12 | 338.55 | 0.00 |

### Calculations

信用合作社使用以下公式计算贷款的每月还款额：

```
Payment = \frac{Loan * Rate/12 * Term}{Term - 1}
```

where:

- Loan = the amount of the loan
- Rate = the annual interest rate
- Term = (1+ Rate/12)^Years*12

### Variables

表 5-4 列出了程序所需的变量。

| Variable | Description |
| :--- | :--- |
| loan | 双精度浮点型。保存贷款金额。 |
| rate | 双精度浮点型。保存年利率。 |
| moInterestRate | 双精度浮点型。保存月利率。 |
| years | 双精度浮点型。保存贷款年限。 |
| balance | 双精度浮点型。保存待支付的剩余余额。 |
| term | 双精度浮点型。用于每月还款额计算。 |
| payment | 双精度浮点型。保存每月还款额。 |
| numPayments | 整型。保存付款总次数。 |
| month | 整型。循环控制变量，保存当前付款编号。 |
| moInterest | 双精度浮点型。保存每月利息金额。 |
| principal | 双精度浮点型。保存每月付款中用于偿还贷款的金额。 |

### Program Design

图 5-19 显示了程序的层次结构图。

### Figure 5-19

![](img/34e6087a6b084e502c9233c5b61bc3ee_332_0.png)

### Detailed Pseudocode (including actual variable names and needed calculations)

```
Input loan, rate, years
numPayments = years * 12.0
moInterestRate = rate / 12.0
term = (1 + moInterestRate)numPayments
payment = (loan * moInterestRate * term) / (term - 1.0)
Display payment
Display a report header with column headings
balance = loan    // Remaining balance starts out as full loan amount
For each month of the loan
    moInterest = moInterestRate * balance // Calculate interest first
    If it's not the final month
        principal = payment - moInterest // Rest of pmt goes to principal
    Else
        principal = balance // It's the last month so
        payment = balance + moInterest // pay off exact final balance
    End If
    balance = balance - principal // Only principal reduces the balance
    Display month, moInterest, principal, balance
End of loop
```

### The Program

在检查伪代码的逻辑错误后，下一步是将伪代码扩展为最终程序。如程序 5-25 所示。

### Program 5-25

```
// This program produces a loan amortization table
// for the Central Mountain Credit Union.
#include <iostream>
#include <iomanip>
#include <cmath> // Needed for the pow function
using namespace std;

int main()
{
   double loan,       // Loan amount
          rate,       // Annual interest rate
          moInterestRate, // Monthly interest rate
          years,      // Years of loan
          balance,    // Monthly balance
          term,       // Used to calculate payment
          payment;    // Monthly payment
   int   numPayments; // Number of payments

   // Get loan information
   cout << "Loan amount: $";
   cin >> loan;
   cout << "Annual interest rate (entered as a decimal): ";
   cin >> rate;
   cout << "Years of loan: ";
   cin >> years;

   // Calculate monthly payment
   numPayments = static_cast<int>(12 * years);
   moInterestRate = rate / 12.0;
   term = pow((1 + moInterestRate), numPayments);
   payment = (loan * moInterestRate * term) / (term - 1.0);

   // Display monthly payment
   cout << fixed << showpoint << setprecision(2);
   cout << "Monthly payment: $" << payment << endl;
```

### Program 5-25 (continued)

```
// Display report header
cout << endl;
cout << setw(5) << "Month" << setw(10) << "Interest";
cout << setw(10) << "Principal" << setw(9) << "Balance" << endl;
cout << "-------------------------------------\n";
balance = loan; // Remaining balance starts out as full loan amount
// Produce a listing for each month
for (int month = 1; month <= numPayments; month++)
{
    double moInterest, // Amount of pmt that pays interest
           principal; // Amount of pmt that lowers the balance
    // Calculate amount paid for this month's interest and principal
    moInterest = moInterestRate * balance; // Calculate interest first
    if (month != numPayments) // If not the final month
        principal = payment - moInterest; // rest of pmt goes
        // to principal
    else
    { principal = balance; // It's the last month so
        payment = balance + moInterest; // pay exact final balance
    }
    // Calculate new loan balance // Only principal reduces the
    balance -= principal; // balance, not the whole pmt
    // Display this month's payment figures
    cout << setw(4) << month << setw(10) << moInterest;
    cout << setw(10) << principal << setw(10) << balance << endl;
}
return 0;
}
```

### Program Output with Example Input Shown in Bold

```
Loan amount: $1200[Enter]
Annual interest rate (entered as a decimal): .08[Enter]
Years of loan: 1[Enter]
Monthly payment: $104.39
Month   Interest Principal Balance
-------------------------------------
1       8.00     96.39     1103.61
2       7.36     97.03     1006.59
3       6.71     97.68     908.91
4       6.06     98.33     810.58
5       5.40     98.98     711.60
6       4.74     99.64     611.96
7       4.08     100.31    511.65
8       3.41     100.98    410.68
9       2.74     101.65    309.03
10      2.06     102.33    206.70
11      1.38     103.01    103.69
12      0.69     103.69    0.00
```

