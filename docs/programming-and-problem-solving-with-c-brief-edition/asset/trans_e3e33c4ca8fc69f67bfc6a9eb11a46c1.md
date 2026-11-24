
除了 open 函数之外，close 函数也与 ifstream 和 ofstream 类型相关联。该函数没有参数，可按如下方式使用：

```
ifstream inFile;

inFile.open("mydata.dat"); // Open the file
:                          // Read and process the file data
inFile.close();            // Close the file
:
```

关闭文件会导致操作系统对其执行某些收尾活动，并断开流变量与文件之间的连接。

在读取或写入文件后，是否应该始终调用 close 函数？在某些编程语言中，记住这样做至关重要。然而，在 C++ 中，当程序控制离开声明流变量的块（复合语句）时，文件会自动关闭。（在我们学到第 8 章之前，这个块被假定为 main 函数的函数体。）当控制离开这个块时，与 ifstream 和 ofstream 各自关联的一个名为析构函数的特殊函数会被隐式执行；这个析构函数会为你关闭文件。因此，C++ 程序很少显式调用 close 函数。相反，许多程序员养成了显式调用 close 函数的常规习惯，你也可以这样做。

## 在输入/输出语句中指定文件流

使用文件还有一件事要做。如前所述，所有 istream 操作对 ifstream 类型也有效，所有 ostream 操作对 ofstream 类型也有效。因此，要从文件读取或向文件写入，我们在输入和输出语句中只需用适当的文件流变量替换 cin 或 cout。在我们的 Mortgage 程序中，我们会使用类似这样的语句：

```
inData >> loanAmount >> yearlyInterest >> numberOfYears;
```

以指示计算机从文件 inData 读取数据。同样，所有向文件 outData 写入的输出语句都会将 outData 而非 cout 指定为目标：

```
outData << fixed << setprecision(2) << "For a loan amount of "
        << loanAmount
        << " with an interest rate of " << setprecision(4)
        << yearlyInterest << " and a "
        << numberOfYears << " year mortgage, " << endl;
outData << fixed << setprecision(2)
        << "Your monthly payments are $" << payment
        << ", " << endl;
```

C++ 流 I/O 的好处在于，无论我们是使用键盘和屏幕、文件还是其他 I/O 设备，执行 I/O 操作都具有一致的语法。

## 软件维护案例研究：向程序添加文件输入/输出

我们已使用 Mortgage 程序作为示例来演示文件输入和输出。在这个维护案例研究中，我们重构了完整的程序以使用文件。

任何维护项目的第一步都包括检查原始程序、理解代码的工作原理，并创建原始代码的副本以供使用。以下是原始程序的清单，在我们检查代码时，注释穿插其中。

```cpp
#include <iostream>
#include <cmath>
#include <iomanip>
using namespace std;
```

前四行对于任何使用屏幕输入/输出、数学函数和格式化操作符的程序都保持不变。然而，现在我们将使用文件输入/输出。因此，第一行必须更改为包含 fstream 而不是 iostream。

```cpp
const float LOAN_AMOUNT = 50000.00; // Amount of the loan
const float YEARLY_INTEREST = 0.0524; // Yearly interest rate
const int NUMBER_OF_YEARS = 7; // Number of years
```

必须删除这些常量，并为 loanAmount、yearlyInterest 和 numberOfYears 插入变量声明。这些声明应与其他声明一起放在 main 函数内。

```cpp
int main()
{
    // local variables
    float monthlyInterest; // Monthly interest rate
    int numberOfPayments; // Total number of payments
    float payment; // Monthly payment
```

这些声明应保持不变，后跟之前为常量的值的声明。

```cpp
// calculate values
monthlyInterest = YEARLY_INTEREST / 12;
numberOfPayments = NUMBER_OF_YEARS * 12;
payment = (LOAN_AMOUNT * pow(1 + monthlyInterest,
    numberOfPayments) * monthlyInterest) /
    (pow(1 + monthlyInterest, numberOfPayments) - 1 );
```

这些赋值语句中的常量名称必须替换为相应的变量名。但在这样做之前，我们必须从文件中输入变量的值。

```cpp
// Output results
cout << fixed << setprecision(2) << "For a loan amount of "
    << LOAN_AMOUNT << " with an interest rate of "
    << YEARLY_INTEREST << " and a " << NUMBER_OF_YEARS
    << " year mortgage, " << endl;
cout << " your monthly payments are $" << payment
    << "." << endl;
```

## 软件维护案例研究：向程序添加文件输入/输出

在这些输出语句中，常量需要被变量名替换。在进行更改时，让我们将输出改为表格形式，而不是句子形式。

```
}
return 0;
}
```

让我们列出进行更改所需的任务。

- 删除常量并插入变量声明。
- 读取变量的值。
- 更改赋值以使用变量而不是常量。
- 将输出语句从常量更改为适当的变量。
- 将输出设为表格形式。

我们漏掉什么了吗？是的：我们必须声明文件变量，这反过来意味着我们必须包含 fstream，并打开文件。虽然这不是必需的，但我们也会关闭文件，以便你可以看到这样做的示例。

以下是修订后的程序清单，更改部分已高亮显示。

```cpp
//********************************************************************
// Mortgage Payment Calculator program
// This program determines the monthly payments on a mortgage
// given the loan amount, the yearly interest rate, and the
// number of years.
//********************************************************************
#include <fstream>
#include <cmath>
#include <iomanip>
using namespace std;
int main()
{
   // Input variables
   float loanAmount;
   float yearlyInterest;
   int numberOfYears;
   ofstream outData;
   ifstream inData;
   // Local variables
   float monthlyInterest;
   int numberOfPayments;
   float payment;
   // Open files
   inData.open("loan.in");
   outData.open("loan.out");
```

## 软件维护案例研究：向程序添加文件输入/输出

```cpp
// Read values
inData >> loanAmount >> yearlyInterest >> numberOfYears;

// Calculate values
monthlyInterest = yearlyInterest / 12;
numberOfPayments = numberOfYears * 12;
payment = (loanAmount * pow(1 + monthlyInterest, numberOfPayments)
* monthlyInterest) /
(pow(1 + monthlyInterest, numberOfPayments) - 1);

// Output results
outData << fixed << "Loan amount: " << setprecision(2)
<< loanAmount << endl << "Interest rate: "
<< setprecision(4) << yearlyInterest << endl
<< "Number of years: " << numberOfYears << endl;
outData << fixed
<< "Monthly payment: " << setprecision(2) << payment << endl;

// Close files
inData.close();
outData.close();

return 0;
}
```

在运行程序之前，你会使用编辑器创建并保存一个名为 loan.in 的文件作为输入。loan.in 和 loan.out 的内容如下所示：

## loan.in

![](img/2f70687b46b1c97cd2f65c31b526af4b_188_0.png)

## loan.out

![](img/2f70687b46b1c97cd2f65c31b526af4b_188_1.png)

在编写新的 Mortgage 程序时，如果在某个输出语句中错误地指定 cout 而不是 outData，会发生什么？并非灾难性——该语句的输出仅会发送到屏幕而不是输出文件。如果在输入语句中错误地指定 cin 而不是 inData 呢？后果就不那么愉快了：当你运行程序时，计算机
