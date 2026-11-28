

此命令将编译四个源代码文件，并将它们链接为名为 `bankprog` 的可执行文件。请注意，`-o` 后列出的文件是可执行文件将被放置的文件名。以下 `.cpp` 文件是源代码文件，其中第一个列出的文件包含 `main` 函数。请注意，不需要列出 `.h` 头文件，因为当每个头文件被相应的 `.cpp` 文件 `#include` 时，其内容会自动添加到程序中。

## 多文件程序中的全局变量

通常，全局变量只能在定义它们的文件中访问。因此，它们被认为具有 *文件作用域*。但是，通过在第二个文件中放置变量的 `extern` 声明，可以将一个文件中定义的全局变量的作用域扩展到另一个文件中的函数可访问，如下所示。

```
extern int accountNum;
```

`extern` 声明不定义另一个变量；它只是允许访问在其他某个文件中定义的变量。

只有真正的变量，而非常量变量，才应声明为 `extern`。

```
const int maxCustomers = 35;    // Don't declare this as extern.
```

这是因为某些编译器会将某些类型的常量变量直接编译到代码中，并在内存中不为它们分配空间，从而使得无法从另一个文件访问该常量变量。那么，如何允许一个文件中的函数使用另一个文件中定义的变量的值，同时确保它们不会修改其值呢？解决方案是将 `const` 关键字与 `extern` 声明结合使用。因此，变量在原始文件中定义，如下所示：

```
string nameOfBank = "First Federal Savings Bank";
```

在将被允许访问该变量的其他文件中，`const` 关键字放置在 `extern` 声明上，如下所示：

```
extern const string nameOfBank;
```

如果要保护全局变量免受定义它的文件之外的任何使用，可以将变量声明为 `static`。这将其作用域限制在定义它的文件中，并对其他文件隐藏其名称：

```
static double balance;
```

图 G-2 显示了示例银行程序中的一些全局变量声明。变量 `customer` 和 `accountNum` 定义在 `bank.cpp` 中。由于它们未声明为 `static` 变量，因此它们的作用域扩展到 `loans.cpp`、`savings.cpp` 和 `checking.cpp`，即包含这些变量 `extern` 声明的三个文件。尽管这些变量在 `bank.cpp` 中定义，但它们可以被其他三个文件中的任何函数访问。

### 图 G-2

```
bank.cpp
#include "bank.h"
#include "loans.h"
#include "savings.h"
#include "checking.h"
...
(other #include
directives)

char customer[35];
int accountNum;

int main()
{
...
}
function1()
{
...
}
function2()
{
...
}
```

```
loans.cpp
#include "loans.h"
...
(other #include
directives)

extern char customer[];
extern int accountNum;
static double loanAmount;
static int months;
static double interest;
static double payment;

function3()
{
...
}
function4()
{
...
}
```

```
checking.cpp
#include "checking.h"
...
(other #include
directives)

extern char customer[];
extern int accountNum;
static double balance;
static double checkAmnt;
static double deposit;

function5()
{
...
}
function6()
{
...
}
```

```
savings.cpp
#include "savings.h"
...
(other #include
directives)

extern char customer[];
extern int accountNum;
static double balance;
static int interest;
static double deposit;
static double withdrawal;

function7()
{
...
}
function8()
{
...
}
```

图 G-2 包含静态全局变量的示例。这些变量不能在定义它们的文件之外访问。例如，变量 interest 在 loans.cpp 和 savings.cpp 中都定义为静态全局变量。这意味着这两个文件各自都有一个名为 interest 的变量，该变量不可在定义它的文件之外访问。变量 balance 和 deposit（分别定义在 savings.cpp 和 checking.cpp 中）也是如此。

在我们的示例中，变量 customer 被定义为字符数组。它本可以定义为 string 对象，但改为使用 C 字符串，以说明 extern 声明如何处理数组。请注意，在 bank.cpp 中，该数组带有大小说明符定义：

```
char customer[35];
```

但在其他文件中的 extern 声明中，它被引用为

```
extern char customer[];
```

在一维数组中，数组的大小通常从 extern 声明中省略。在多维数组中，通常省略第一维的大小。例如，在一个文件中定义的二维数组如下

```
int myArray[20][30];
```

可以通过在其他文件中放置以下声明来使其可被其他文件访问。

```
extern int myArray[][30];
```

## 面向对象的多文件程序

在创建定义类并创建这些类对象的面向对象程序时，通常将类声明和成员函数定义存储在单独的文件中。通常，程序组件以以下方式存储。

- 类声明—类声明存储在其自己的头文件中，该文件称为类规格文件。规格文件的名称通常与类相同，带有 .h 扩展名。
- 成员函数定义—类的成员函数定义存储在单独的 .cpp 文件中，该文件称为类实现文件。此文件必须 #include 类规格文件，通常与类同名，带有 .cpp 扩展名。
- 使用类的客户端函数—任何包含创建和使用类对象的函数的文件也应 #include 类规格文件。然后必须将其与编译后的类实现文件链接。

以下示例说明了这些组件，该示例创建并使用 Address 类。请注意，单个程序是如何拆分为单独文件的。构成程序的 .cpp 文件可以分别编译，然后链接以创建可执行程序。

```
//********************************************************************************
// contents of address.h
// This is the specification file that contains the class declaration.
//********************************************************************************
#include <string>
using namespace std;

class Address
{
private:
    string name;
    string street;
    string city;

public:
    Address(string name, string street, string city);
    Address( );
    void print();
};
```

```
//********************************************************************************
// contents of address.cpp
// This is the implementation file that contains the function definitions
// for the class member functions.
//********************************************************************************
#include "address.h"
#include <iostream>

Address::Address(string name_in, string street_in, string city_in)
{
    name = name_in;
    street = street_in;
    city = city_in;
}

Address::Address( )
{
    name = street = city = "";
}

void Address::print()
{
    cout << name << endl
        << street << endl
        << city << endl;
}
```

```
//**************************************************
// contents of userfile.cpp
// This file contains the client code that uses the Address class.
//**************************************************
#include "address.h"
```

```
int main( )
{
    // Create an address and print it.
    Address adr("John Doe", "123 Main Street", "Hometown, USA");
    adr.print();

    // Other code could go here.
    return 0;
}
```

有关使用 Microsoft Visual C++ 和 wxDev-C++ 创建多文件程序的更多信息，请参见附录 L 和 M。

