

```cpp
DeterminePayment(loanAmount, monthlyInterest,
    numberOfPayments, payment);
totalInterest = payment * numberOfPayments - loanAmount;
PrintResults(loanAmount, monthlyInterest, numberOfPayments,
    payment, totalInterest);
GetLoanAmt(loanAmount);
}

return 0;
}

//************************************************************

void GetLoanAmt(float& loanAmount)
{
    cout << "Input loan amount. "
        << "A negative loan amount ends the processing."
        << endl;
    cin >> loanAmount;
}

//************************************************************

void GetRest(float& monthlyInterest, int& numberOfYears)
{
    GetInterest(monthlyInterest);
    cout << "Enter the number of years of the loan." << endl;
    cin >> numberOfYears;
}

//************************************************************

void GetInterest(float& monthlyInterest)
{
    float yearlyInterest;    // Local variable
    cout << "Input interest rate. "
        << "An interest rate of less than 0.25 is assumed "
        << " to be a decimal rather than a percent." << endl;
    cin >> yearlyInterest;
    if (yearlyInterest >= 0.25)    // Assume percent entered
        yearlyInterest = yearlyInterest / 100.0;
    monthlyInterest = yearlyInterest / 12;
}

//************************************************************

void DeterminePayment(float loanAmount, float monthlyInterest,
    int numberOfPayments, float& payment)
{
    using namespace std;
    payment = (loanAmount + pow(1 + monthlyInterest, numberOfPayments)
        * monthlyInterest) /
        (pow(1 + monthlyInterest, numberOfPayments) - 1);
}
//**********************************************
void PrintResults(float loanAmount, float yearlyInterest,
    int numberOfPayments, float payment,
    float totalInterest)
{
    cout << fixed << "Loan amount: " << setprecision(2)
        << loanAmount << endl << "Interest rate: "
        << setprecision(4) << yearlyInterest * 100.0 << "%" << endl
        << "Number of payments: " << numberOfPayments << endl;
    cout << fixed << "Monthly payments: " << setprecision(2)
        << payment << endl;
    cout << fixed << "Total Interest: " << setprecision(2)
        << (payment * numberOfPayments - loanAmount) << endl;
}
```

示例输出：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_506_0.png)

## 理论基础

### 参数传递机制

向子程序传递参数及从子程序接收参数主要有两种方式。C++ 同时支持这两种机制。有些语言（例如 Java）仅支持其中一种。

C++ 引用参数采用一种称为按地址传递或按位置传递的机制，即将内存地址传递给函数。这种技术的另一个名称是按引用传递，之所以如此命名，是因为函数可以直接引用调用者在参数列表中指定的变量。

C++ 值参数是按值传递机制的一个示例。函数接收调用者实参值的副本。按值传递可能不如按地址传递高效，因为实参的值可能占用多个内存位置（如第 11 章所示），而地址通常只占用一个位置。对于简单数据类型 **int、char、bool 和 float**，两种机制的效率大致相同。Java 仅支持按值传递，尽管其许多数据类型由引用实际信息的地址表示，因此在实践中，它传递参数的效率与 C++ 相当。

传递参数的第三种方法称为按名传递。采用这种机制时，实参作为字符串传递给函数，必须由称为 thunk 的特殊运行时支持软件进行解释。按名传递的效率低于其他两种参数传递机制。它由较老的 ALGOL 和 LISP 编程语言支持，但 C++ 不支持。最近，一种名为 Haskell 的研究语言实现了按名传递的一种变体，称为按需传递，它会记住调用之间字符串的解释，以便后续调用可以更高效。

将实参与形参匹配有两种不同方式，尽管 C++ 仅支持其中一种。大多数编程语言（包括 C++）根据实参和形参列表中的相对位置来匹配实参和形参。这种技术称为位置匹配、相对匹配或隐式匹配。少数语言（例如 Ada）也支持显式或命名匹配。在显式匹配中，参数列表指定要与每个实参关联的形参名称。显式匹配允许在函数调用中以任何顺序编写实参。真正的优势在于，每次调用都精确记录了哪些值正在传递给哪些形参。

### 将表达式与参数一起使用

应仅将变量作为实参传递给引用参数，因为函数可以为实参赋予新值。5（相比之下，任意复杂的表达式都可以传递给值参数。）假设我们有一个具有以下函数头的函数：

```
void DoThis(float val, int& count) // Value parameter
// Reference parameter
```

那么以下函数调用均有效：

```
DoThis(someFloat, someInt);
DoThis(9.83, intCounter);
DoThis(4.9 * sqrt(y), myInt);
```

在 DoThis 函数中，第一个参数是值参数，因此任何表达式都可以作为实参。第二个参数是引用参数，因此实参 *必须* 是变量名。语句 DoThis(y, 3); 会生成编译时错误，因为第二个实参不是变量名。此前我们说过，参数列表的语法模板是

### 参数列表

![](img/bd41361c8cd4e736eeb035c1237fbe0f_508_0.png)

但是请记住，如果对应的参数是引用参数，表达式仅限于变量名。

下表总结了实参的适当形式。

| 参数 | 实参 |
|---|---|
| 值参数 | 变量、常量或任意表达式（可能会发生类型强制转换） |
| 引用参数 (&) | 仅限*变量*，且与参数的数据类型完全相同 |

### 关于实参和形参列表的最后一点提醒

程序员有责任确保实参列表和形参列表在语义和语法上都匹配。例如，假设我们对 **贷款计算器** 程序做了如下修改。你能发现错误吗？

```
int main()
{
.
.
.
GetRest(monthlyInterest, numberOfYears);
numberOfPayments = numberOfYears * 12;
DeterminePayment(monthlyInterest, loanAmount,
numberOfPayments, payment);
.
.
.
}
```

最后一个函数调用的实参列表与其对应的形参列表在参数数量和类型上匹配，因此不会生成语法错误消息。但是，输出将是错误的，因为前两个实参被互换了。如果函数有两个相同数据类型的形参，则必须注意实参出现的顺序正确。

## 软件工程提示

### 函数实现的概念隐藏与物理隐藏

![](img/bd41361c8cd4e736eeb035c1237fbe0f_509_0.png)

在许多编程语言中，实现的封装纯粹是概念上的。如果你想了解函数的实现方式，只需查看函数体即可。然而，C++ 允许将函数实现与 main 分开编写和存储。

较大的 C++ 程序通常拆分为单独的文件。一个文件可能只包含 main 的源代码；另一个文件包含 main 调用的两个函数的源代码；以此类推。这种组织称为多文件程序。要将源代码翻译为目标代码，编译器会针对每个文件调用一次。一个称为链接器的程序随后将所有生成的目标代码收集到单个可执行程序中。

当你编写一个调用位于另一文件中的函数的程序时，该函数的源代码无需可用。你只需包含一个函数原型，以便

