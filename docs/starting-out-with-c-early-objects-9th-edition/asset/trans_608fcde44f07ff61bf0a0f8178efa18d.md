

5.31 如果 dataFile 是与名为 payRates.dat 的磁盘文件关联的 ofstream 对象，以下哪条语句会将 hourlyPay 变量的值写入文件？
A) ifStream << hourlyPay;
B) ifStream >> hourlyPay;
C) dataFile << hourlyPay;
D) dataFile >> hourlyPay;

5.32 如果 dataFile 是与名为 payRates.dat 的磁盘文件关联的 ifstream 对象，以下哪条语句会从文件读取一个值并将其放入 hourlyPay 变量中？
A) ifStream << hourlyPay;
B) ifStream >> hourlyPay;
C) dataFile << hourlyPay;
D) dataFile >> hourlyPay;

5.33 假设你有一个名为 numbers.txt 的已打开输出文件，并与名为 outfile 的 ofstream 对象关联。编写一个程序片段，使用 for 循环将 1 到 10 的数字写入文件。

## 5.13 侧重于测试与调试：创建良好的测试数据

### CONCEPT: 彻底测试程序需要良好的测试数据。

一旦程序已设计、用编程语言编写，并发现可以无错误地编译和链接，就必须对其进行彻底测试，以发现任何逻辑错误，并确保它按照原始问题规范正确运行。在创建测试数据时，质量比数量更重要。也就是说，一小组良好的测试用例能提供关于程序工作原理的信息，比两倍数量的未经仔细考虑的用例更多。每个测试用例都应设计为测试程序的不同方面，并且你应始终知道你使用的每个测试集正在检查什么。作为示例，请查看程序 5-22。它使用哨兵控制循环来计算班上每个学生两次测试分数的平均值，所有测试分数都在 0 到 100 之间。程序可以编译、链接和运行。但它包含几个逻辑错误。

### 程序 5-22

```
// This program attempts to average 2 test scores for each
// student in a class. However, it contains logic errors.
#include <iostream>
#include <string>
#include <iomanip>
using namespace std;

int main()
{
string name; // Student first name

int count = 1, // Student counter
score, // An individual score read in
totalScore = 0; // Total of a student's 2 scores
double average; // Average of a student's 2 scores

cout << fixed << showpoint << setprecision(1);
cout << "Enter the first name of student " << count
<< " (or Q to quit): ";
cin >> name;

while (name != "Q" && name != "q")
{
    // Get and validate the first score
    cout << "Enter score 1: ";
    cin >> score;
    if (score <= 0 || score >= 100)
    {
        cout << "Score must be between 0 and 100. Please reenter: ";
        cin >> score;
    }
    totalScore += score; // Add the first score onto the total

    // Get and validate the second score
    cout << "Enter score 2: ";
    cin >> score;
    if (score <= 0 || score >= 100)
    {
        cout << "Score must be between 0 and 100. Please reenter: ";
        cin >> score;
    }
    totalScore += score; // Add the second score onto the total

    // Calculate and print average
    average = totalScore / 2;
    cout << name << setw(6) << average << endl;

    // Get the next student name
    cout << "Enter the first name of student " << count++
    << " (or Q to quit): ";
    cin >> name;
}
return 0;
}
```

Table 5-2 程序 5-22 的初步测试计划

| | 姓名 | 分数 1 | 分数 2 | 预期结果 |
|---|---|---|---|---|
| 测试 1: | Mary Q | 80 | 80 | 80.0 程序退出 |
| 测试 2: | Bill Q | 70 | 80 | 75.0 程序退出 |
| 测试 3: | Tom q | 80 | 90 | 85.0 程序退出 |
| 测试 4: | Sam q | -1 然后 1 | 999 然后 99 | 50.0 程序退出 |

尝试使用表 5-2 中显示的四个测试用例运行程序。程序包含五个逻辑错误。但是，如果仅使用这四个测试用例运行，则不会揭示任何错误。测试数据设计得不够仔细，无法捕获它们。测试 1、2 和 3 实际上只是同一测试的三个版本。它们都只是检查程序是否可以为单个学生计算正确的平均值，且结果没有小数位数。最后一个测试检查程序是否可以捕获太小或太大的单个无效值，但不检查如果为同一输入输入第二个无效值会发生什么。表 5-3 包含一组更好的测试，并说明了测试程序时应检查的一些事项。这些测试将揭示程序的所有五个错误。

Table 5-3 程序 5-22 的修改后测试计划

| 测试 | 姓名 | 分数 1 | 分数 2 | 目的 | 预期结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Mary | 80 | 80 | 程序正确处理偶数结果和带小数值的结果。 | 80.0 |
| | Bill | 70 | 80 | | 75.0 |
| | Tom | 80 | 91 | | 85.5 |
| | Q | | | 程序可以循环处理多个学生。当名称为 Q 时程序结束。 | 程序结束 |
| 2 | Sam | -1 然后 1 | 101 然后 99 | 程序正确处理无效分数，即使连续输入多个错误分数。 | 50.0 |
| | Ted | -1 然后 -2 然后 1 | 200 然后 500 然后 99 | | 50.0 |
| | q | | | 程序立即捕获有效范围外的错误输入（例如，-1 & 101）。当名称为 q 时程序结束。 | 程序结束 |
| 3 | Bob | 0 | 100 | 程序允许有效范围两端的极端值。 | 50.0 |
| | q | | | | 程序结束 |

使用表 5-3 中的测试用例重新运行程序 5-22，并检查错误输出以识别错误。然后看看你是否可以修复它们。不要重写程序。只需进行必要的最小更改来纠正错误。现在使用表 5-3 中的测试用例再次测试程序。继续进行更改和重新测试，直到程序成功通过所有三个测试用例。正确解决方案可以在书籍配套网站的第 5 章程序文件夹中的 pr5-22B.cpp 文件中找到。

## Central Mountain Credit Union 案例研究

Central Mountain Credit Union 的经理要求你编写一个贷款摊销程序，他的贷款官员可以在笔记本电脑上运行。它应该做什么。

### 问题陈述

给定贷款金额、年利率和贷款年数后，程序必须确定并显示每月还款金额。然后它必须创建并显示一个摊销表，列出贷款每个月的以下信息：

- 付款编号
- 当月付款中用于利息的金额
- 当月付款中用于本金的金额
- 该次付款后的余额。

以下报告可用作模型。它显示了 2,000 美元贷款、年利率 7.5%、期限 0.5 年（即 6 个月）的所有所需信息。

每月还款：$340.66

| 月份 | 利息 | 本金 | 余额 |
|---|---|---|---|
| 1 | 12.50 | 328.16 | 1671.84 |
| 2 | 10.45 | 330.21 | 1341.62 |
| 3 | 8.39 | 332.28 | 1009.34 |
| 4 | 6.31 | 334.35 | 674.99 |
| 5 | 4.22 | 336.44 | 338.55 |
| 6 | 2.12 | 338.55 | 0.00 |

### 计算

信用合作社使用以下公式计算贷款的每月还款额：

```
Payment = \frac{Loan * Rate/12 * Term}{Term - 1}

where:
Loan = Amount of the loan
Rate = Annual interest rate
Term = (1 + Rate/12)^{Years*12}
```

### 变量

表 5-4 列出了程序所需的变量。

| 变量 | 描述 |
|---|---|
| loan | 双精度浮点数。保存贷款金额。 |
| rate | 双精度浮点数。保存年利率。 |
| moInterestRate | 双精度浮点数。保存月利率。 |
| years | 双精度浮点数。保存贷款年数。 |
| balance | 双精度浮点数。保存待支付的剩余余额。 |
| term | 双精度浮点数。用于每月还款计算。 |
| payment | 双精度浮点数。保存每月还款金额。 |
| numPayments | 整数。保存总付款次数。 |
| month | 整数。循环控制变量，保存当前付款编号。 |
| moInterest | 双精度浮点数。保存每月利息金额。 |
| principal | 双精度浮点数。保存每月还款中用于偿还贷款的金额。 |

### 程序设计

图 5-18 显示了程序的层次结构图。

图 5-18

![](img/b0fd593dc94af7459b788a558d2ae110_339_0.png)

### 详细伪代码（包括实际变量名和所需计算）

```
Input loan, rate, years
numPayments = years * 12.0
moInterestRate = rate / 12.0
term = (1 + moInterestRate)^numPayments
payment = (loan * moInterestRate * term) / (term - 1.0)
Display payment
Display a report header with column headings
balance = loan   // Remaining balance starts out as full loan amount
```

