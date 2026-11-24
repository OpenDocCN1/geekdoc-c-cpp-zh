

仅在发生某个事件时。前一个示例中的计数器是迭代计数器；它初始化为 1，并在循环的每次迭代中递增。

> 事件计数器 每次发生特定事件时递增的变量。

在离开此示例之前，我们需要指出代码中使用的一个快捷方式。请看以下两条语句：

```cpp
int count = 0; // Initialize event counter
int sum = 0; // Initialize sum
```

我们在同一条语句中声明了这两个变量并对其进行了初始化。这种做法完全合法。事实上，我们在之前的一个程序中曾使用过一次这种快捷方式。你注意到了吗？在第 9 章中，我们将更仔细地研究这种结构。

### 跟踪先前的值

有时我们想记住变量的先前值。假设我们想编写一个程序，统计包含 C++ 程序的文件中不等运算符（!=）的数量。我们可以通过简单地统计输入中感叹号（!）后跟等号（=）出现的次数来实现这一点。完成此任务的一种方法是一次读取输入文件的一个字符，跟踪两个最近的字符——即当前值和先前值。在循环的每次迭代中，读取一个新的当前值，旧的当前值变为先前值。当到达 EOF 时，循环结束。下面是以这种方式统计不等运算符的程序：

```cpp
// ***************************************************************
// This program counts the occurrences of "!=" in a data file
// ***************************************************************
#include <iostream>
#include <fstream>      // For file I/O
using namespace std;

int main()
{
    int count;          // Number of != operators
    char prevChar;      // Last character read
    char currChar;      // Character read in this iteration
    ifstream inFile;    // Data file

    inFile.open("myfile.dat");  // Attempt to open file
    if ( !inFile )
    {   // If file wouldn't open, print message, terminate program
        cout << "Can't open input file " << endl;
        return 1;
    }

    count = 0;          // Initialize counter
    inFile.get(prevChar); // Initialize previous value
    inFile.get(currChar); // Initialize current value

    while (inFile)      // While input succeeds . . .
    {
        if (currChar == '=' &&
            prevChar == '!')
        count++;        // Increment counter
        prevChar = currChar; // Update previous value to current
        inFile.get(currChar); // Get next value
    }
    cout << count << " != operators were found." << endl;
    return 0;
}
```

### 文件 myfile.dat:

```
<= !!! === != ! = !=
```

### 输出:

```
2 != operators were found.
```

仔细研究这个循环，因为它将很有用。有许多问题，除了当前值外，你还必须跟踪读取的最后一个值。

## 软件维护案例研究：使程序通用

维护任务：在第 5 章中，我们更新了抵押贷款程序 Mortgage，使其从键盘读取，并将利率作为小数或百分比输入。目前有几位朋友正在使用该程序，其中一位询问是否可以修改它，以显示贷款期限内支付的利息总额。既然你了解循环，就可以将程序包含在循环中。负贷款金额没有任何意义，因此让我们使用负值来结束程序。

你意识到，最初为了帮助父母而编写的程序已经变成了一个通用程序，用于处理多种贷款。与其修改程序 Mortgage，不如基于程序 Mortgage 创建一个名为 LoanPayments 的新程序。原有功能将保留，将显示贷款期间的利息总额，并且用户可以继续输入值。

更改：由于你最近刚刚处理过该程序，无需研究清单。将需要以下更改：

- 更改程序名称并更新其文档。
- 更新提示，说明负贷款金额将结束程序。
- 计算利息总额。
- 打印利息总额。
- 将整个程序包含在循环中。

你回头检查程序，看是否需要更改任何输出，发现所有标签都是中性的；也就是说，它们不涉及抵押贷款付款。你完成更改，运行程序，它进入了无限循环。你隔离循环并检查程序

```cpp
cin >> loanAmount >> yearlyInterest >> numberOfPayments;
numberOfPayments = numberOfYears * 12;

while (loanAmount > 0)
{
    // Calculate values
    if (yearlyInterest >= 0.25)
        yearlyInterest = yearlyInterest / 100.0; // Assume percent entered
    monthlyInterest = yearlyInterest / 12;
    payment = (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
        * monthlyInterest) /
        (pow(1 + monthlyInterest, numberOfPayments) - 1 );

    // Output results
}
...
```

解决方案一目了然：没有读取变量的新值。必须在循环末尾重复输入语句。还有别的吗？当然！必须重复提示。你做出这些更改并再次尝试。现在，当你输入负贷款金额时，程序不会退出；它只是坐在那里等待某样东西。这种新行为将你的注意力引向输入语句。

```cpp
cin >> loanAmount >> yearlyInterest >> numberOfPayments;
numberOfPayments = numberOfYears * 12;
while (loanAmount > 0)
{
    ...
    cin >> loanAmount >> yearlyInterest >> numberOfPayments;
}
```

程序正在等待某样东西——它正在等待其余数据。因为我们不需要它，所以只输入了一个负贷款金额然后停止。我们可以告诉用户始终输入三个值，但存在更好的解决方案：我们可以在循环外读取贷款金额，并在循环中完成读取数据。然后最后一条语句可以只读取贷款金额。numberOfPayments 的计算也必须移到循环内部。

以下是新程序的清单，新行或更改行已突出显示：

```cpp
// LoanPayment program
// This program determines the monthly payments on a loan given
// the loan amount, the yearly interest rate, and the number of
// months (payments).
// The process repeats until a negative loan amount is entered.
//******************************************************************
#include <cmath>
#include <iostream>
#include <iomanip>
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
    cout << "An interest rate of less than 0.25 is assumed to be "
    << endl;
    cout << "a decimal rather than a percent." << endl;
    cout << "A negative loan amount ends the program." << endl;
    cin >> loanAmount;
    return 0;
}
```

这个程序看起来又长又复杂，但实际上并非如此。在第 8 章中，我们将介绍一种使代码看起来更整洁、更简单的方法。以下是程序的示例输出：

```
Input loan amount, interest rate, and number of years.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
A negative loan amount ends the program.
3000 6.8 24
Loan amount: 3000.00
Interest rate: 6.8000%
Number of payments: 288
Monthly payments: 21.16
Total Interest: 3092.92
Input loan amount, interest rate, and number of months.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
A negative loan amount ends the program.
25000 5.4 60
Loan amount: 25000.00
Interest rate: 5.4000%
Number of payments: 720
Monthly payments: 117.12
Total Interest: 59326.53
Input loan amount, interest rate, and number of months.
An interest rate of less than 0.25 is assumed to be
a decimal rather than a percent.
A negative loan amount ends the program.
-2
```

利息金额看起来如此之高，以至于你手动计算以确保无误。然而，它是正确的。

## 快速检查

![](img/bd41361c8cd4e736eeb035c1237fbe0f_374_0.png)

- 6.3.1 解决问题时会遇到哪两种主要类型的循环？（第 246 页）
- 6.3.2 举出解决问题时两种主要类型循环的现实生活示例。（第 246 页）
- 6.3.3 标志控制循环与哨兵控制循环有何相似之处，这两种循环又有何不同？（第 249–255 页）
- 6.3.4 对循环输入的一组值求平均值是涉及求和、计数还是两者兼而有之？（第 255–259 页）

