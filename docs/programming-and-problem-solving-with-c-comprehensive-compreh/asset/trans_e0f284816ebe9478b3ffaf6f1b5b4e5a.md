

在程序中，你声明流变量的方式与声明任何变量相同——先指定数据类型，然后指定变量名：

```cpp
int       someInt;
float     someFloat;
ifstream inFile;
ofstream outFile;
```

(你无需声明流变量 cin 和 cout。头文件 iostream 已经为你完成了此操作。) 对于我们的 Mortgage 程序，让我们将输入和输出文件流命名为 inData 和 outData。我们这样声明它们：

```cpp
ifstream inData;   // Holds loan amount, interest, and length
ofstream outData;  // Holds input values and monthly payments
```

请注意，ifstream 类型仅用于输入文件，ofstream 类型仅用于输出文件。使用这些数据类型，你无法同时从同一文件读取和写入。

## 打开文件

我们必须做的第三件事是为每个文件准备读取或写入，这一操作称为打开文件。打开文件会导致计算机的操作系统执行某些操作，从而允许我们继续进行文件 I/O。

在我们的示例中，我们希望从文件流 inData 读取并写入文件流 outData。我们通过使用以下语句打开相关文件：

```cpp
inData.open("loan.in");
outData.open("loan.out");
```

这两条语句都是函数调用（注意那些显而易见的参数——函数的标志）。在每个函数调用中，参数都是用引号括起来的字符串字面量。第一条语句是对名为 open 的函数的调用，该函数与 ifstream 数据类型相关联。第二条语句是对另一个函数（同样名为 open）的调用，该函数与 ofstream 数据类型相关联。如前所述，我们使用点表示法（如 inData.open）来调用与数据类型紧密关联的某些库函数。

open 函数究竟做什么？首先，它将程序中使用的流变量与磁盘上的物理文件关联起来。我们的第一个函数调用在流变量 inData 与名为 loan.in 的实际磁盘文件之间建立连接。（文件流的名称必须是标识符；它们是你程序中的变量。但某些计算机系统不使用此语法来表示磁盘上的文件名。例如，许多系统允许甚至要求文件名中包含一个点。）同样，第二个函数调用将流变量 outData 与磁盘文件 loan.out 关联起来。将程序对文件的名称（outData）与文件的实际名称（`loan.out`）关联起来，很大程度上就像将程序对标准输出设备的名称（`cout`）与实际设备（屏幕）关联起来一样。¹

**打开** 函数接下来所做的事情取决于文件是输入文件还是输出文件。对于输入文件，**打开** 函数将文件的读取标记设置为文件中的第一个数据。（每个输入文件都有自己的读取标记。）对于输出文件，**打开** 函数检查文件是否已存在。如果文件不存在，**打开** 会为你创建一个新的空文件。如果文件已存在，**打开** 会擦除文件的旧内容。然后将写入标记设置在空文件的开头（参见 **图 4.2**）。随着输出的进行，每个后续输出操作都会推进写入标记，以在文件末尾添加数据。

由于打开文件的原因是为了 *准备* 文件以进行读取或写入，因此你必须在使用任何引用文件的输入或输出语句之前打开文件。在程序中，最好立即打开文件，以确保在程序尝试任何文件 I/O 之前文件已准备就绪。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_235_0.png)

```cpp
int main()
{
 // Declarations
 //
 // Open the files

 inData.open("loan.in");
 outData.open("loan.out");
 
 }
```

除了 **打开** 函数之外，close 函数也与 **ifstream** 和 ofstream 类型相关联。该函数没有参数，可按如下方式使用：

```cpp
ifstream inFile;
inFile.open("mydata.dat"); // Open the file
... // Read and process the file data
inFile.close(); // Close the file
```

关闭文件会导致操作系统对其执行某些收尾活动，并断开流变量与文件之间的连接。

当你读取或写入文件完毕后，是否应该始终调用 close 函数？在某些编程语言中，记住这样做至关重要。然而在 C++ 中，当程序控制离开声明流变量的块（复合语句）时，文件会自动关闭。（在我们学习第 8 章之前，此块被假定为 main 函数的函数体。）当控制离开此块时，与 ifstream 和 ofstream 各自关联的一个名为析构函数的特殊函数会被隐式执行；该析构函数会为你关闭文件。因此，C++ 程序很少显式调用 close 函数。相反，许多程序员养成显式调用 close 函数的常规习惯，你也可以这样做。

## 在输入/输出语句中指定文件流

使用文件我们还需要做最后一件事。如前所述，所有 istream 操作对 ifstream 类型也有效，所有 ostream 操作对 ofstream 类型也有效。因此，在输入和输出语句中，要从文件读取或向文件写入，我们只需用适当的文件流变量替换 cin 或 cout。在我们的 Mortgage 程序中，我们会使用类似 inData >> loanAmount >> yearlyInterest >> numberOfYears; 的语句来指示计算机从文件 inData 读取数据。同样，所有向文件 outData 写入的输出语句都会将 outData 而非 cout 指定为目标：

```cpp
outData << fixed << setprecision(2) << "For a loan amount of "
<< loanAmount
<< " with an interest rate of " << setprecision(4)
<< yearlyInterest << " and a "
<< numberOfYears << " year mortgage, " << endl;
outData << fixed << setprecision(2)
<< "Your monthly payments are $ " << payment
<< "." << endl;
```

C++ 流 I/O 的好处在于，无论我们是使用键盘和屏幕、文件还是其他 I/O 设备，都有一种统一的语法来执行 I/O 操作。

## 软件维护案例研究：向程序添加文件输入/输出

我们已使用 Mortgage 程序作为示例来演示文件输入和输出。在此维护案例研究中，我们重构了完整程序以使用文件。

任何维护项目的第一步都包括检查原始程序、理解代码的工作原理，并创建一份用于工作的原始代码副本。以下是在检查代码时夹带注释的原始程序清单。

```cpp
#include <iostream>      // Access cout
#include <cmath>         // Access power function
#include <iomanip>       // Access manipulators
using namespace std;
```

对于任何使用屏幕输入/输出、数学函数和格式化操作符的程序，前四行都保持不变。然而现在，我们将使用文件输入/输出。因此，第一行必须更改为包含 fstream 而非 iostream。

```cpp
const float LOAN_AMOUNT = 50000.00;   // Amount of the loan
const float YEARLY_INTEREST = 0.0524; // Yearly interest rate
const int NUMBER_OF_YEARS = 7;        // Number of years
```

必须删除这些常量，并为 loanAmount、yearlyInterest 和 numberOfYears 插入变量声明。这些声明应与其他声明一起放在 main 函数内。

```cpp
int main()
{
   // Local variables
   float monthlyInterest;             // Monthly interest rate
   int numberOfPayments;              // Total number of payments
   float payment;                     // Monthly payment
```

这些声明应保持不变，后跟之前为常量的值的声明。

```cpp
// Calculate values
monthlyInterest = YEARLY_INTEREST / 12;
numberOfPayments = NUMBER_OF_YEARS * 12;
payment = (LOAN_AMOUNT * pow(1 + monthlyInterest,
                             numberOfPayments) * monthlyInterest) /
           (pow(1 + monthlyInterest, numberOfPayments) - 1 );
```

这些赋值语句必须将常量名称替换为相应的变量名称。但在这样做之前，我们必须从文件中输入变量的值。

