

联合体的声明方式与结构体类似，只是使用关键字 union 而不是 struct。示例如下：

```
union Employee {
    short hours;
    float salary;
};
```

然后可以像这样定义所示数据类型的联合体变量：

```
Employee employed;
```

此处定义的 Employee 联合体变量有两个成员：hours（short 类型）和 salary（float 类型）。整个变量只占用与最大成员（在此例中为 float）相同大小的内存。该变量在典型计算机上的存储方式如图 7-9 所示。

## 图 7-9

![](img/c9f24889fd2f47832bbfd58a740f2229_739_0.png)

如图 7-9 所示，此联合体在典型计算机上占用四个字节。它可以存储 short 或 float，具体取决于使用哪个成员。当向 hours 成员存储值时，需要全部四个字节来保存数据。当向 salary 成员存储值时，只有前两个字节保存有效数据。其他成员不能同时保存值。此联合体在程序 7-17 中演示。

## 程序 7-17

```
// This program demonstrates a union.
#include <iostream>
#include <iomanip>
using namespace std;

union PaySource // Declare a union
{
    short hours; // Holds total variables share
    float salary; // the same memory space
};

int main()
{
    PaySource employee; // employee is a PaySource union
    char hourly; // This employee can have hours
    // of sales, but not both at once

    char hourlyType; // 'y' if hourly, 'n' if on commission
    float payrate, grosspay;

    cout << fixed << showpoint << setprecision(2);
    cout << "Is this employee hourly or commission?\n";
    cout << "Enter h for hourly or c for commission: ";
    cin >> hourlyType;
    cout << "Is this an hourly employee (y or n)? ";
    cin >> hourly;

    if (hourlyType == 'y') // This is an hourly employee
    {
        cout << "What is the hourly pay rate? ";
        cin >> payrate;
        cout << "How many hours were worked? ";
```

程序输出（示例输入以粗体显示）
本程序计算时薪或销售佣金。
时薪员工的时薪是多少？8.75 [Enter]
工作了多少小时？20 [Enter]
总工资：175.00
总工资：$800.00

程序输出（其他示例输入以粗体显示）
本程序计算时薪或销售佣金。
这是时薪员工吗（y 或 n）？n [Enter]
该员工的总销售额是多少？3000 [Enter]
总工资：$500.00

您已了解的关于结构体的其他所有内容也适用于联合体。

## 7.14 家庭软件公司 OOP 案例研究

您是家庭软件公司的一名程序员，被指派开发一个模拟银行账户基本运作的类。

- 保存账户余额。
- 保存对账户执行的事务数量。
- 允许向账户存款。
- 允许从账户取款。
- 计算期间利息。
- 随时报告当前账户余额。
- 随时报告当前事务数量。

### 私有成员变量

表 7-2 列出了类所需的私有成员变量。

表 7-2 Account 类的私有成员变量

| 变量 | 描述 |
| :--- | :--- |
| balance | 保存当前账户余额的 double 类型 |
| interestRate | 保存期间利率的 double 类型 |
| interestEarned | 保存当前期间赚取利息的 double 类型 |
| transactionCount | 保存当前事务数量的整数类型 |

### 公共成员函数

表 7-3 列出了类中的公共成员函数。

表 7-3 Account 类的公共成员函数

| 函数 | 描述 |
| :--- | :--- |
| constructor | 接受参数，用于最初存储在 balance 和 interest 成员中。balance 的默认值为零，interest rate 的默认值为 0.045。 |
| makeDeposit | 接受一个 double 参数，即存款金额。该参数应添加到 balance 成员中。 |
| withdraw | 接受一个 double 参数，即取款金额。除非取款金额大于余额，否则该值从余额中减去。如果发生这种情况，函数会报告错误。 |
| calculateInterest | 不接受参数。该函数计算当前期间的利息金额，将此值添加到 interest 成员，然后将其添加到 balance 成员。 |
| getBalance | 返回当前余额（存储在 balance 成员中）。 |
| getInterest | 返回当前期间赚取的利息（存储在 interest 成员中）。 |
| getNumTransactions | 返回当前期间的事务数量（存储在 transactions 成员中）。 |

### 类声明

以下清单显示了类声明。

```
// File Account.h
// Account class specification file
#ifndef ACCOUNT_H
#define ACCOUNT_H

class Account
{
private:
   double balance;
   double interestRate;
   double interest;
   int transactions;

public:
   Account(double intRate = 0.05, double bal = 0.0)
   { balance = bal; interestRate = intRate;
     interest = 0; transactions = 0;
   }

   void makeWithdrawal(double amount)
   { balance -= amount; transactions++; }

   void makeDeposit(double amount); // Defined in Account.cpp

   void calcInterest()
   { interest = balance * interestRate; balance += interest; }

   double getBalance()
   { return balance; }

   double getInterest()
   { return interest; }

   int getTransactions()
   { return transactions; }
}; // End of class Account specification
#endif
```

### withdraw 成员函数

类声明中未内联定义的唯一成员函数是 withdraw。该函数的目的是从 balance 成员中减去取款金额。但是，如果要取款的金额大于当前余额，则不进行取款。如果取款成功，函数返回 true；如果账户余额不足，则返回 false。

### Account.cpp 的内容

```
// File Account.cpp -- Account class function
// implementations.
#include "Account.h"

Account::Account(double initialBalance)
{
   if (initialBalance >= 0.0)
      balance = initialBalance;
   else
      balance = 0.0; // Not enough in the
   // account
}

void Account::credit( double amount )
{
   balance += amount; // add amount
   transactions++;
} // end function credit

bool Account::debit( double amount )
{
   if ( amount > balance )
      return false; // debit amount exceeded
   else
   {
      balance -= amount;
      transactions++;
      return true;
   } // end else
} // end function debit
```

### 类接口

balance、intRate、interest 和 transactions 成员变量均为私有，因此对类外部世界隐藏。这是因为直接访问这些成员的程序员可能会不知不觉地犯下以下任何错误：

- 可能在未初始化 transactions 成员的情况下进行存款或取款。
- 可能会取出超过账户余额的金额。这会导致 balance 成员出现负值。
- 可能会计算利率并调整 balance 成员，但利息金额可能不会记录在 intRate 成员中。
- 可能会使用错误的利率。

由于存在这些潜在错误，该类包含公共成员函数，以确保在操作账户时采取正确的步骤。

### 实现类

程序 7-18 显示了 Account 类的一个实现。它提供了一个菜单，用于显示储蓄账户的余额、事务数量和赚取的利息。它还允许用户向账户存款、从账户取款以及计算当前月份赚取的利息。（注：本章前面介绍的 Account 类也在该程序中使用。）

程序 7-18

