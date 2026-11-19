

步骤 1. 提示用户输入年利率、贷款金额和年数。（利率通常表示为一年期本金的百分比。这称为年利率。）

步骤 2. 年利率的输入是百分比格式的数字，例如 4.5%。程序需要通过除以 100 将其转换为小数。要从年利率获得月利率，需除以 12，因为一年有 12 个月。要以小数格式获得月利率，必须将百分比形式的年利率除以 1200。例如，如果年利率为 4.5%，则月利率为 4.5/1200 = 0.00375。

步骤 3. 使用前面的公式计算月付款额。

步骤 4. 计算总付款额，即月付款额乘以 12 再乘以年数。

步骤 5. 显示月付款额和总付款额。

### 阶段 4：实现

实现也称为编码（编写代码）。在公式中，你需要计算 (1 + monthlyInterestRate)^(numberOfYears * 12)，可以使用 pow(1 + monthlyInterestRate, numberOfYears * 12) 获得。清单 2.11 给出了完整的程序。

### 清单 2.11 ComputeLoan.cpp

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
  // Enter yearly interest rate
  cout << "Enter yearly interest rate, for example 8.25: ";
  double annualInterestRate;
  cin >> annualInterestRate;

  // Obtain monthly interest rate
  double monthlyInterestRate = annualInterestRate / 1200;

  // Enter number of years
  cout << "Enter number of years as an integer, for example 5: ";
  int numberOfYears;
  cin >> numberOfYears;

  // Enter loan amount
  cout << "Enter loan amount, for example 120000.95: ";
  double loanAmount;
  cin >> loanAmount;

  // Calculate payment
  double monthlyPayment = loanAmount * monthlyInterestRate /
    (1 - 1 / pow(1 + monthlyInterestRate, numberOfYears * 12));
  double totalPayment = monthlyPayment * numberOfYears * 12;

  monthlyPayment = static_cast<int>(monthlyPayment * 100) / 100.0;
  totalPayment = static_cast<int>(totalPayment * 100) / 100.0;

  // Display results
  cout << "The monthly payment is " << monthlyPayment << endl <<
  "The total payment is " << totalPayment << endl;

  return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_82_0.png)

| 变量 | 10 | 13 | 18 | 23 | 26 | 28 | 30 | 31 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| annualInterestRate | 3 | | | | | | | |
| monthlyInterestRate | | 0.0025 | | | | | | |
| numberOfYears | | | 5 | | | | | |
| loanAmount | | | | 1000 | | | | |
| monthlyPayment | | | | | 17.9687 | | | |
| totalPayment | | | | | | 1078.12 | | |
| monthlyPayment | | | | | | | 17.96 | |
| totalPayment | | | | | | | | 1078.12 |

要使用 pow(a, b) 函数，必须在程序中包含 cmath 库（第 2 行），就像包含 iostream 库（第 1 行）一样。

程序在第 7-23 行提示用户输入 annualInterestRate、numberOfYears 和 loanAmount。如果输入的不是数值，将发生运行时错误。

为变量选择最合适的数据类型。例如，numberOfYears 最好声明为 int（第 17 行），尽管也可以声明为 long、float 或 double。请注意，unsigned short 可能对 numberOfYears 最为合适。不过，为求简单，本书中的示例将对整数使用 int，对浮点数使用 double。

计算月付款额的公式在第 26-27 行被转换为 C++ 代码。第 28 行获得总付款额。

第 30-31 行使用强制类型转换来获得带有两位小数的新 monthlyPayment 和 totalPayment。

### 阶段 5：测试

程序实现后，使用一些示例输入数据进行测试，并验证输出是否正确。某些问题可能涉及许多情况，如您在后续章节中将看到的那样。对于这类问题，您需要设计覆盖所有情况的测试数据。

提示 本示例的系统设计阶段识别了几个步骤。以逐个添加的方式逐步编码和测试这些步骤是一种很好的方法。这种方法使定位问题和调试程序变得容易得多。

## 2.30 您会如何编写以下算术表达式？

![](img/a3e51f581794c1a71fc8822a36605679_83_0.png)

## 2.15 案例研究：计算货币单位

本节介绍一个将大额金额分解为较小单位的程序。

假设您想开发一个程序，将给定金额转换为较小的货币单位。该程序允许用户输入一个 double 值表示的美元和美分总额，并输出一份报告，按美元、25 美分硬币、10 美分硬币、5 美分硬币和 1 美分硬币的顺序列出等值金额，使用最大数量的硬币以达到最少硬币数，如示例运行所示。

开发该程序的步骤如下：

- 1. 提示用户输入一个小数形式的金额，例如 11.56。
- 2. 将金额（例如 11.56）转换为美分（1156）。
- 3. 用美分除以 100 得到美元的数量。使用美分对 100 取余得到剩余美分。
- 4. 用剩余美分除以 25 得到 25 美分硬币的数量。使用剩余美分对 25 取余得到剩余美分。
- 5. 用剩余美分除以 10 得到 10 美分硬币的数量。使用剩余美分对 10 取余得到剩余美分。
- 6. 用剩余美分除以 5 得到 5 美分硬币的数量。使用剩余美分对 5 取余得到剩余美分。
- 7. 剩余的美分即为 1 美分硬币。
- 8. 显示结果。

完整程序见清单 2.12。

### 清单 2.12 ComputeChange.cpp

```cpp
#include <iostream>

using namespace std;

int main()
{
  // Receive the amount
  cout << "Enter an amount in double, for example 11.56: ";
  double amount;
  cin >> amount;
  int remainingAmount = static_cast<int>(amount * 100);

  // Find the number of one dollars
  int numberOfOneDollars = remainingAmount / 100;
  remainingAmount = remainingAmount % 100;

  // Find the number of quarters in the remaining amount
  int numberOfQuarters = remainingAmount / 25;
  remainingAmount = remainingAmount % 25;

  // Find the number of dimes in the remaining amount
  int numberOfDimes = remainingAmount / 10;
  remainingAmount = remainingAmount % 10;

  // Find the number of nickels in the remaining amount
  int numberOfNickels = remainingAmount / 5;
  remainingAmount = remainingAmount % 5;

  // Find the number of pennies in the remaining amount
  int numberOfPennies = remainingAmount;

  // Display results
  cout << "Your amount " << amount << " consists of " << endl <<
  " " << numberOfOneDollars << " dollars" << endl <<
  " " << numberOfQuarters << " quarters" << endl <<
  " " << numberOfDimes << " dimes" << endl <<
  " " << numberOfNickels << " nickels" << endl <<
  " " << numberOfPennies << " pennies" << endl;

  return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_84_0.png)

| 变量 | 行号 | 9 | 11 | 14 | 15 | 18 | 19 | 22 | 23 | 26 | 27 | 30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| amount | | 11.56 | | | | | | | | | | |
| remainingAmount | | | 1156 | | 56 | | 6 | | 6 | | 1 | |
| numberOfOneDollars | | | | 11 | | | | | | | | |
| numberOfQuarters | | | | | | 2 | | | | | | |
| numberOfDimes | | | | | | | | 0 | | | | |
| numberOfNickels | | | | | | | | | | 1 | | |
| numberOfPennies | | | | | | | | | | | | 1 |

变量 `amount` 存储从键盘输入的金额（第 7-9 行）。不应更改此变量，因为金额需要在程序末尾用于显示结果。程序引入变量 `remainingAmount`（第 11 行）来存储不断变化的 `remainingAmount`。

