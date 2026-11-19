

## 3.8 案例研究：计算税款

您可以使用嵌套 if 语句来编写计算税款的程序。

美国联邦个人所得税根据申报状态和应纳税所得额计算。有四种申报状态：单身申报者、共同申报的已婚人士或合格的鳏夫/寡妇、分别申报的已婚人士、户主。税率每年都会变化。表 3.2 显示了 2009 年的税率。例如，如果您是单身申报者，应纳税所得额为 10,000 美元，则前 8,350 美元按 10% 征税，其余 1,650 美元按 15% 征税，因此您的总税额为 1,082.50 美元。

表 3.2 2009 年美国联邦个人税率表

| 边际税率 | 单身 | 共同申报的已婚人士或合格的鳏夫/寡妇 | 分别申报的已婚人士 | 户主 |
|---|---|---|---|---|
| 10% | $0 – $8,350 | $0 – $16,700 | $0 – $8,350 | $0 – $11,950 |
| 15% | $8,351 – $33,950 | $16,701 – $67,900 | $8,351 – $33,950 | $11,951 – $45,500 |
| 25% | $33,951 – $82,250 | $67,901 – $137,050 | $33,951 – $68,525 | $45,501 – $117,450 |
| 28% | $82,251 – $171,550 | $137,051 – $208,850 | $68,526 – $104,425 | $117,451 – $190,200 |
| 33% | $171,551 – $372,950 | $208,851 – $372,950 | $104,426 – $186,475 | $190,201 – $372,950 |
| 35% | $372,951+ | $372,951+ | $186,476+ | $372,951+ |

您需要编写一个程序来计算个人所得税。您的程序应提示用户输入申报状态和应纳税所得额并计算税额。输入 0 表示单身申报者，1 表示共同申报的已婚人士或合格的鳏夫/寡妇，2 表示分别申报的已婚人士，3 表示户主。

您的程序根据申报状态计算应纳税所得额的税额。可以使用如下概述的 if 语句来确定申报状态：

```
if (status == 0)
{
// Compute tax for single filers
}
else if (status == 1)
{
// Compute tax for married filing jointly or qualifying widow(er)
}
else if (status == 2)
{
// Compute tax for married separately
}
else if (status == 3)
{
// Compute tax for head of household
}
else
{
// Display wrong status
}
```

每种申报状态都有六种税率。每种税率适用于一定数额的应纳税所得额。例如，对于单身申报者的 400,000 美元应纳税所得额，8,350 美元按 10% 征税，（33,950 – 8,350）按 15% 征税，（82,250 – 33,950）按 25% 征税，（171,550 – 82,250）按 28% 征税，（372,950 – 171,550）按 33% 征税，（400,000 – 372,950）按 35% 征税。

### 清单 3.3 ComputeTax.cpp

```
#include <iostream>
#include <string>

int main()
{
    // Prompt the user to enter filing status
    cout << "(0-single filer, 1-married jointly, "
        << " or qualifying widow(er), " << endl
        << " 2-married separately, 3-head of household)" << endl
        << "Enter the filing status: ";

    int status;
    cin >> status;

    // Prompt the user to enter taxable income
    cout << "Enter the taxable income: ";
    double income;
    cin >> income;

    // Compute tax
    double tax = 0;

    if (status == 0) // Compute tax for single filers
    {
        if (income <= 8350)
            tax = income * 0.10;
        else if (income <= 33950)
            tax = 8350 * 0.10 + (income - 8350) * 0.15;
        else if (income < 82250)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (income - 33950) * 0.25;
        else if (income < 171550)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (income - 82250) * 0.28;
        else if (income < 372950)
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (171550 - 82250) * 0.28 +
                (income - 171550) * 0.33;
        else
            tax = 8350 * 0.10 + (33950 - 8350) * 0.15 +
                (82250 - 33950) * 0.25 + (171550 - 82250) * 0.28 +
                (372950 - 171550) * 0.33 + (income - 372950) * 0.35;
    }

    else if (status == 1) // Compute tax for married file jointly
    {
        // Left as an exercise
    }

    else if (status == 2) // Compute tax for married separately
    {
52     else if (status == 3) // Compute tax for head of household
53     {
54         // Left as an exercise
55     }
56     else
57     {
58         cout << "Error: invalid status";
59         return 0;
60     }
61
62     // Display the result
63     cout << "Tax is " << static_cast<int>(tax * 100) / 100.0 << endl;
64
65     return 0;
66 }
```

> (0-单身申报者，1-共同申报的已婚人士或合格的鳏夫/寡妇，
> 2-分别申报的已婚人士，3-户主)
> 输入申报状态：0
> 输入应纳税所得额：400000
> 税额为 117684

| 行号 | 状态 | 收入 | 税额 | 输出 |
| :--- | :--- | :--- | :--- | :--- |
| 13 | 0 | | | |
| 18 | | 400000 | | |
| 21 | | | 0 | |
| 40 | | | 130599 | |
| 63 | | | | 税额为 130599 |

程序接收申报状态和应纳税所得额。多路 if-else 语句（第 23、44、48、52、56 行）检查申报状态并据此计算税额。
要测试程序，应提供覆盖所有情况的输入。对于本程序，您的输入应涵盖所有状态（0、1、2、3）。对于每种状态，应测试六个税率区间中的每一个。因此，总共有 24 个用例。

> 对于所有程序，您都应该先编写少量代码并进行测试，然后再添加更多代码。这称为增量开发和测试。这种方法使错误更容易被识别，因为错误很可能就出在您刚刚添加的新代码中。

## 3.17 以下语句是否等效？

```
if (income <= 10000)
    tax = income * 0.1;
else if (income <= 20000)
    tax = 1000 +
        (income - 10000) * 0.15;
```

```
if (income <= 10000)
    tax = income * 0.1;
else if (income > 10000 &&
    income <= 20000)
    tax = 1000 +
        (income - 10000) * 0.15;
```

## 3.9 生成随机数

您可以使用 rand() 函数获取随机整数。

假设您想为一年级学生开发一个练习减法的程序。程序随机生成两个个位整数 number1 和 number2，且 number1 >= number2，并向学生显示诸如“9 - 2 等于多少？”之类的问题。学生输入答案后，程序显示一条消息，指示答案是否正确。

要生成随机数，请使用 cstdlib 头文件中的 rand() 函数。该函数返回 0 到 RAND_MAX 之间的随机整数。RAND_MAX 是平台相关的常量。在 Visual C++ 中，RAND_MAX 为 32767。

rand() 生成的数字是伪随机数。也就是说，在同一系统上每次执行时，rand() 都会生成相同的数字序列。例如，在作者的机器上，执行以下三条语句将始终生成数字 130、10982 和 1090。

```
cout << rand() << endl << rand() << endl << rand() << endl;
```

为什么？rand() 函数的算法使用一个称为种子的值来控制数字的生成方式。默认情况下，种子值为 1。如果将种子更改为不同的值，随机数序列将不同。要更改种子，请使用 cstdlib 头文件中的 srand(seed) 函数。为了确保每次运行程序时种子值都不同，请使用 time(0)。如第 2.10 节“案例研究：显示当前时间”中所述，调用 time(0) 返回自 1970 年 1 月 1 日 00:00:00 GMT 以来经过的秒数。因此，以下代码将使用随机种子显示一个随机整数。

```
srand(time(0));
cout << rand() << endl;
```

要获取 0 到 9 之间的随机整数，请使用

```
rand() % 10
```

程序可以按以下方式设置运行：

- 1. 将两个个位整数生成到 number1 和 number2 中。
- 2. 如果 number1 < number2，则交换 number1 和 number2。
- 3. 提示学生回答“number1 - number2 等于多少？”
- 4. 检查学生的答案并显示是否正确。

完整程序如清单 3.4 所示。

### 清单 3.4 SubtractionQuiz.cpp

```
1 #include <iostream>
2 #include <ctime> // for time function
3 #include <cstdlib> // for rand and srand functions
4 using namespace std;
5
6 int main()
7 {
8 // 1. Generate two random single-digit integers
9 srand(time(0));
10 int number1 = rand() % 10;
11 int number2 = rand() % 10;
12
13 // 2. If number1 < number2, swap number1 with number2
14 if (number1 < number2)
```

- 关键点
- 视频注释
- 减法测验
- rand() 函数
- 伪随机
- srand(seed) 函数

