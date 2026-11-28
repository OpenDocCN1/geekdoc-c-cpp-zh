
## 6.15 exit() 函数

概念：exit() 函数会导致程序终止，无论正在执行的是哪个函数或控制机制。

当在 main 函数中遇到 return 语句时，C++ 程序将停止执行。然而，当其他函数结束时，程序并不会停止。程序控制权会返回到函数调用后紧随其后的位置。然而，有时罕见的情况会使得在 main 以外的函数中终止程序变得必要。为了实现这一点，使用了 exit 函数。

当调用 exit 函数时，它会导致程序停止，无论该调用位于哪个函数中。程序 6-29 演示了这一点。

### 程序 6-29

```cpp
// This program shows how the exit function causes a program
// to stop executing.
#include <iostream>
#include <cstdlib> // Needed to use the exit function
using namespace std;

// Function prototype
void someFunction();

int main()
{
   someFunction();
   return 0;
}

/*****************************************************************
 * This function demonstrates that exit() can be used to end    *
 * a program from a function other than main. This is not       *
 * considered good programming practice and should normally     *
 * be done only to signal that an error condition has occurred. *
 *****************************************************************/
void someFunction()
{
   cout << "This program terminates with the exit function.\n";
   cout << "Bye!\n";
   exit(0);
   cout << "This message will never be displayed\n";
   cout << "because the program has already terminated.\n";
}
```

### 程序输出

This program terminates with the exit function.
Bye!

要使用 exit 函数，必须包含 cstdlib 头文件。请注意，该函数接受一个整数参数。这个参数是你希望程序返回给计算机操作系统的退出代码。这个代码有时在程序之外用于指示程序是成功结束还是因失败而结束。在程序 6-29 中，传递的退出代码为零。这个代码也通常用于程序 main 函数末尾的 return 语句中，表示程序成功终止。另一种发出此信号的方法是使用 C++ 命名常量 EXIT_SUCCESS。这个常量定义在 cstdlib 中，与 exit 函数一起使用如下：

```
exit(EXIT_SUCCESS);
```

然而，由于在可能的情况下始终在 main 函数末尾终止程序被视为良好的编程实践，许多程序员仅在处理错误条件时使用 exit()。在这种情况下，错误代码应指示已发生问题。可以通过使用另一个 C++ 命名常量 EXIT_FAILURE 来完成。这个命名常量也定义在 cstdlib 中，定义为在当前操作系统下通常表示非正常退出的终止代码。以下是其使用示例：

```
exit(EXIT_FAILURE);
```

> 警告！exit() 函数会无条件地关闭你的程序。因为它绕过了程序的正常逻辑流程，你应谨慎使用。

## 检查点

- 6.24 重载函数是否要求具有不同的返回类型、不同的参数列表，或两者皆不同？

- 6.25 以下程序的输出是什么？

```cpp
#include <iostream>
#include <cstdlib>
using namespace std;

void showVals(double, double);

int main()
{
   double x = 1.2, y = 4.5;

   showVals(x, y);
   return 0;
}

void showVals(double p1, double p2)
{
   cout << p1 << endl;
   exit(0);
   cout << p2 << endl;
}
```

- 6.26 以下程序的输出是什么？

```cpp
#include <iostream>
using namespace std;
int manip(int);
int manip(int, int);
int manip(int, double);

int main()
{
   int x = 2, y = 4, z;
   double a = 3.1;

   z = manip(x) + manip(x, y) + manip(y, a);
   cout << z << endl;
   return 0;
}

int manip(int val)
{
   return val + val * 2;
}

int manip(int val1, int val2)
{
   return (val1 + val2) * 2;
}

int manip(int val1, double val2)
{
   return val1 * static_cast<int>(val2);
}
```

## 6.16 桩和驱动程序

桩和驱动程序是测试和调试使用函数的程序时非常有用的工具。它们允许你隔离调用函数的程序部分，单独测试程序中的各个函数。

桩是一个虚拟函数，它在被调用时代替它所代表的实际函数被调用。它通常会显示一条确认已被调用的测试消息，除此之外不做其他事情。例如，如果在程序 6-14（模块化健身俱乐部会员程序）的 showFees 函数中使用一个桩，它可能如下所示：

```cpp
// Stub for the showFees function
void showFees(string memberType, double rate, int months)
{
   cout << "The function showFees was called with arguments:\n"
        << "Member type: " << memberType << endl
        << "rate: " << rate << endl
        << "months: " << months << endl;
}
```

如果使用这个桩而不是实际的 showFees 函数来运行程序，示例输出如下。输入以粗体显示。

- 健身俱乐部会员菜单
- 1. 标准成人会员
- 2. 儿童会员
- 3. 老年公民会员
- 4. 退出程序

[1][Enter]
For how many months? 3[Enter]
The function showFees was called with arguments:
Member type: Adult
rate: 120.00
months: 3

- 健身俱乐部会员菜单
- 1. 标准成人会员
- 2. 儿童会员
- 3. 老年公民会员
- 4. 退出程序

4[Enter]

由此可见，通过用桩替换实际函数，你可以将测试精力集中在调用函数的程序部分上。主要地，桩允许你确定程序是否在预期时调用函数，并确认有效值正在传递给函数。如果桩代表一个返回值的函数，那么桩应返回一个测试值。这有助于你确认返回值正在被正确处理。当调用函数的程序部分经过调试令你满意后，你可以继续测试和调试实际函数本身。这时驱动程序就派上用场了。

驱动程序是一个通过简单调用函数来测试该函数的程序。如果函数接受任何参数，驱动程序会传递测试数据。如果函数返回一个值，驱动程序会在屏幕上显示返回值。这使你能够看到函数在与它最终将成为一部分的程序的其余部分隔离时的表现。程序 6-30 是用于测试健身俱乐部会员程序中 showFees 函数的驱动程序。

### 程序 6-30

```cpp
// This program is a driver for testing the showFees function.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
void showFees(string, double, int);
```

### 程序 6-30（续）

```cpp
int main()
{
    cout << "Calling the showFees function with arguments "
         << "Adult, 120.0, 3.\n";
    showFees("Adult", 120.0, 3);

    cout << "Calling the showFees function with arguments "
         << "Child, 60.0, 2.\n";
    showFees("Child", 60.0, 2);

    cout << "Calling the showFees function with arguments "
         << "Senior, 100.0, 4.\n";
    showFees("Senior", 100.0, 4);

    return 0;
}
/********************************************************************
 *                         showFees                                 *
 * This function uses the membership type, monthly                  *
 * rate and number of months passed to it as arguments              *
 * to compute and print a member's total charges.                   *
 ********************************************************************/
void showFees(string memberType, double rate, int months)
{
    cout << endl
         << "Membership Type : " << memberType << " "
         << "Monthly rate $" << rate << endl
         << "Number of months: " << months << endl
         << "Total charges   : $" << (rate * months)
         << endl;
}
```

### 程序输出

Calling the showFees function with arguments Adult, 120.0, 3.
Membership Type : Adult   Monthly rate $120
Number of months : 3
Total charges : $360

Calling the showFees function with arguments Child, 60.0, 2.
Membership Type : Child   Monthly rate $60
Number of months : 2
Total charges : $120

Calling the showFees function with arguments Senior, 100.0, 4.
Membership Type : Senior   Monthly rate $100
Number of months : 4
Total charges : $400
