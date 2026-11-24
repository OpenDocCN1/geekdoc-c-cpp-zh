

## 打开文件

我们必须做的第三件事是为每个文件做好读取或写入的准备，这一行为称为*打开文件*。打开文件会导致计算机的操作系统执行某些操作，从而允许我们继续进行文件I/O。

在我们的示例中，我们想要从文件流`inData`读取并写入文件流`outData`。我们通过使用以下语句打开相关文件：

```
inData.open("loan.in");
outData.open("loan.out");
```

这两条语句都是函数调用（注意那些明显的参数——函数的标志）。在每个函数调用中，参数都是用引号括起来的字符串字面量。第一条语句是对名为`open`的函数的调用，该函数与`ifstream`数据类型相关联。第二条语句是对另一个函数（同样名为`open`）的调用，该函数与`ofstream`数据类型相关联。如前所述，我们使用点表示法（如`inData.open`）来调用某些与数据类型紧密相关的库函数。

`open`函数究竟做什么？首先，它将程序中使用的流变量与磁盘上的物理文件关联起来。我们的第一个函数调用在流变量`inData`和实际磁盘文件（名为`loan.in`）之间建立连接。（文件流的名称必须是标识符；它们是你程序中的变量。但有些计算机系统不使用这种语法来表示磁盘上的文件名。例如，许多系统允许甚至要求文件名中包含一个点。）同样，第二个函数调用将流变量`outData`与磁盘文件`loan.out`关联起来。将程序对文件的名称（`outData`）与文件的实际名称（`loan.out`）关联起来，很大程度上类似于将程序对标准输出设备的名称（`cout`）与实际设备（屏幕）关联起来。1

`open`函数接下来做的事情取决于文件是输入文件还是输出文件。对于输入文件，`open`函数将文件的读取标记设置为文件中的第一个数据。（每个输入文件都有自己的读取标记。）

对于输出文件，`open`函数检查文件是否已存在。如果文件不存在，`open`会为你创建一个新的空文件。如果文件已存在，`open`会擦除文件的旧内容。然后将写入标记设置在空文件的开头（参见图4.2）。随着输出的进行，每个连续的输出操作都会推进写入标记，将数据添加到文件末尾。

由于打开文件的原因是为读取或写入做好文件准备，因此在使用任何引用文件的输入或输出语句之前，必须先打开文件。在程序中，最好立即打开文件，以确保在程序尝试任何I/O之前文件已准备好。

- C++提供了一种在单条语句中声明文件变量并将文件名与其关联的第二种方法。你可以改为写
`ifstream inData("loan.in");`
`ofstream outData("loan.out");`
这些语句是C++所谓的参数化构造函数的示例。这个术语与C++的面向对象方面相关，我们将在第12章中探讨。在此之前，我们继续在单独的语句中声明和打开文件。

![](img/072322c3be4443731901ac3fb2a79d1a_182_0.png)

```
int main()
{
    // Declarations
    ::
    // Open the files

    inData.open("loan.in");
    outData.open("loan.out");
    :
}
```

除了`open`函数之外，`ifstream`和`ofstream`类型还关联着一个`close`函数。该函数没有参数，可以按以下方式使用：

```
ifstream inFile;

inFile.open("mydata.dat"); // Open the file
: // Read and process the file data
inFile.close(); // Close the file
:
```

关闭文件会导致操作系统对其执行某些收尾活动，并断开流变量与文件之间的连接。

当你读取或写入完文件后，是否应该始终调用`close`函数？在某些编程语言中，记住这样做非常重要。然而，在C++中，当程序控制离开声明流变量的块（复合语句）时，文件会自动关闭。（在我们学到第8章之前，这个块被假定为main函数的函数体。）当控制离开这个块时，与`ifstream`和`ofstream`各自关联的称为析构函数的特殊函数会被隐式执行；这个析构函数会为你关闭文件。因此，C++程序很少显式调用`close`函数。相反，许多程序员养成了显式调用`close`函数的常规习惯，你也可以这样做。

## 在输入/输出语句中指定文件流

要使用文件，我们还要做最后一件事。如前所述，所有istream操作对ifstream类型也有效，所有ostream操作对ofstream类型也有效。因此，要从文件读取或向文件写入，我们只需要在输入和输出语句中用适当的文件流变量替换cin或cout即可。在我们的抵押贷款程序中，我们会使用类似这样的语句

```
inData >> loanAmount >> yearlyInterest >> numberOfYears;
```

来指示计算机从文件inData读取数据。同样，所有写入文件outData的输出语句都会将outData而非cout指定为目标：

```
outData << fixed << setprecision(2) << "For a loan amount of "
        << loanAmount
        << " with an interest rate of " << setprecision(4)
        << yearlyInterest << " and a "
        << numberOfYears << " year mortgage, " << endl;
outData << fixed << setprecision(2)
        << "Your monthly payments are $ " << payment
        << ". " << endl;
```

C++流I/O的好处在于，无论我们是使用键盘和屏幕、文件还是其他I/O设备，都有一种统一的语法来执行I/O操作。

## 软件维护案例研究：向程序添加文件输入/输出

我们已将抵押贷款程序作为示例来演示文件输入和输出。在这个维护案例研究中，我们重新编写完整程序以使用文件。

任何维护项目的第一步都包括检查原始程序、理解代码的工作原理，以及创建原始代码的副本以供使用。以下是原始程序的清单，在检查代码时穿插了注释。

```
#include <iostream>       // Access cout
#include <cmath>          // Access power function
#include <iomanip>        // Access manipulators
using namespace std;
```

前四行对于任何使用屏幕输入/输出、数学函数和格式化操作符的程序都保持不变。然而，现在我们将使用文件输入/输出。因此，第一行必须更改为包含fstream而不是iostream。

```
const float LOAN_AMOUNT = 50000.00; // Amount of the loan
const float YEARLY_INTEREST = 0.0524; // Yearly interest rate
const int NUMBER_OF_YEARS = 7;      // Number of years
```

必须删除这些常量，并为loanAmount、yearlyInterest和numberOfYears插入变量声明。这些声明应与其他声明一起放在main函数中。

```
int main()
{
   // Local variables
   float monthlyInterest; // Monthly interest rate
   int numberOfPayments; // Total number of payments
   float payment; // Monthly payment
```

这些声明应保持不变，后面跟着之前为常量的值的声明。

```
// Calculate values
monthlyInterest = YEARLY_INTEREST / 12;
numberOfPayments = NUMBER_OF_YEARS * 12;
payment = ( LOAN_AMOUNT * pow( 1 + monthlyInterest,
   numberOfPayments ) * monthlyInterest) /
   ( pow( 1 + monthlyInterest, numberOfPayments ) - 1 );
```

这些赋值语句必须将常量名称替换为相应的变量名。但在这样做之前，我们必须从文件中输入变量的值。

```
// Output results
cout << fixed << setprecision( 2 ) << "For a loan amount of "
   << LOAN_AMOUNT << " with an interest rate of "
   << YEARLY_INTEREST << " and a " << NUMBER_OF_YEARS
   << " year mortgage, " << endl;
cout << "Your monthly payments are $" << payment
   << "." << endl;
```

在这些输出语句中，常量需要被变量名替换。在进行更改的同时，让我们将输出改为表格形式而不是句子形式。

```
return 0;
}

