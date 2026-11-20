

![](img/aa84ba351d82a9d82a66bc1df372151c_1047_0.png)

## 异常处理

本章你将学习：

- 1. 了解什么是异常
- 2. 了解如何在程序中处理异常
- 3. 了解如何使用 try/catch 块来处理异常
- 4. 了解如何抛出异常
- 5. 熟悉 C++ 异常类及其在程序中的使用方法
- 6. 了解如何创建自己的异常类
- 7. 了解如何抛出和重新抛出异常
- 8. 探索异常处理技术
- 9. 探索栈展开

异常是程序执行期间可检测到的不良情况的发生。例如，除以零是一个异常。同样，尝试打开一个不存在的输入文件也是一个异常，数组索引越界也是如此。

到目前为止，我们通过使用 `if` 语句或 `assert` 函数来处理某些异常。例如，在示例 5-3 和 5-4 中，在将 `sum` 除以 `counter` 或 `count` 之前，我们检查了 `counter` 或 `count` 是否非零。同样，在编程示例 `newString`（第 13 章）中，我们使用 `assert` 函数来确定数组索引是否在范围内。

另一方面，有些地方我们只是简单地忽略了异常。例如，在确定字符串中的子字符串时（第 7 章），我们从未检查过子字符串的起始位置是否在范围内。此外，我们也没有处理数组索引越界异常。然而，在所有这些情况下，如果程序执行期间发生异常，我们要么包含代码来终止程序，要么程序会随附适当的错误消息而终止。例如，如果我们在函数 `main` 中打开一个输入文件且该输入文件不存在，我们终止函数 `main`，因此程序被终止。

有些情况下，异常发生时，你不希望程序简单地忽略异常并终止。例如，监控股票表现的程序不应在账户余额低于某个水平时自动卖出。它应该通知股东并请求采取适当行动。同样，监控患者心跳的程序在血压非常高时不能终止。监控太空中卫星的程序在卫星某个部分出现临时电源故障时不能终止。

处理异常的代码取决于你开发的应用程序类型。提供异常处理代码的一种常见方法是在可能发生错误的位置添加异常处理代码。这种技术使阅读代码的程序员能够将异常处理代码与实际代码一起看到，并确定错误检查代码是否正确实现。这种方法的缺点是程序可能会被异常处理代码弄得杂乱无章，这会使理解和维护程序变得困难。这可能会分散程序员确保程序正确运行的精力。

### 在程序中处理异常

在第 3 章中，我们指出，如果你尝试将无效数据输入到变量中，输入流将进入失败状态，因此会发生异常。例如，如果你尝试将一个字母输入到 `int` 变量中，就会发生这种情况。第 3 章还展示了如何清除和恢复输入流。第 4 章介绍了 `assert` 函数，并解释了如何使用它来避免某些不可预见的错误，例如除以零。尽管 `assert` 函数可以检查表达式是否满足所需条件，但如果条件不满足，它会终止程序。如前一节所示，存在这样的情况：如果出错，程序不应简单地终止。

本节讨论如何处理异常。不过，首先我们提供一些示例，展示如果不处理异常会发生什么。我们还回顾了一些处理异常的方法。

示例 14-1 中的程序展示了当发生除以零且问题未得到解决时会发生什么。

### 示例 14-1

```cpp
// Division by zero.
#include <iostream>
using namespace std;
int main()
{
   int dividend, divisor, quotient;       //Line 1
   cout << "Line 2: Enter the dividend: "; //Line 2
   cin >> dividend;                        //Line 3
   cout << endl;                           //Line 4
   cout << "Line 5: Enter the divisor: ";  //Line 5
   cin >> divisor;                         //Line 6
   cout << endl;                           //Line 7
   quotient = dividend / divisor;          //Line 8
   cout << "Line 9: Quotient = " << quotient
       << endl;                            //Line 9
   return 0;                               //Line 10
}
```

示例运行 1：

Line 2: 请输入被除数: 12
Line 5: 请输入除数: 5
Line 9: 商 = 2

示例运行 2：

Line 2: 请输入被除数: 24
Line 5: 请输入除数: 0
CPP_Proj1.exe 遇到问题需要关闭。我们为给您带来的不便表示歉意。

在示例运行 1 中，divisor 的值非零，因此未发生异常。程序计算并输出商，然后正常终止。

在示例运行 2 中，输入的 divisor 值为 0。第 8 行的语句将 dividend 除以 divisor。然而，程序在将 dividend 除以 divisor 之前并未检查 divisor 是否为 0。因此程序崩溃，并显示所示消息。请注意，该错误消息与平台无关，即取决于 IDE。某些 IDE 可能不会显示此错误消息，而可能只是假死。

接下来，考虑示例 14-2。这与示例 14-1 中的程序相同，只不过在第 8 行，程序检查 divisor 是否为零。

### 示例 14-2

```cpp
// Checking division by zero.

#include <iostream>
using namespace std;

int main()
{
   int dividend, divisor, quotient;   //Line 1

   cout << "Line 2: Enter the dividend: ";   //Line 2
   cin >> dividend;   //Line 3
   cout << endl;   //Line 4

   cout << "Line 5: Enter the divisor: ";   //Line 5
   cin >> divisor;   //Line 6
   cout << endl;   //Line 7

   if (divisor != 0)   //Line 8
   {
      quotient = dividend / divisor;   //Line 9
      cout << "Line 10: Quotient = " << quotient   //Line 10
           << endl;
   }   //Line 11
   else
      cout << "Line 12: Cannot divide by zero."   //Line 12
           << endl;

   return 0;   //Line 13
}
```

示例运行 1：

Line 2: 请输入被除数: 12
Line 5: 请输入除数: 5
Line 10: 商 = 2

示例运行 2：

Line 2: 请输入被除数: 24
Line 5: 请输入除数: 0
Line 12: 不能除以零。

在示例运行 1 中，divisor 的值非零，因此未发生异常。程序计算并输出商，然后正常终止。

在示例运行 2 中，输入的 divisor 值为 0。在第 8 行，程序检查 divisor 是否为 0。因为 divisor 为 0，if 语句中的表达式失败，因此执行 else 部分，输出示例运行中的第三行。

示例 14-3 中的程序使用 assert 函数来确定 divisor 是否为零。如果 divisor 为零，assert 函数会随附错误消息终止程序。

### 示例 14-3

```cpp
// Division by zero and the assert function.
#include <iostream>
#include <cassert>
using namespace std;
int main()
{
   int dividend, divisor, quotient;       //Line 1
   cout << "Line 2: Enter the dividend: "; //Line 2
   cin >> dividend;                        //Line 3
   cout << endl;                           //Line 4
   cout << "Line 5: Enter the divisor: ";  //Line 5
   cin >> divisor;                         //Line 6
   cout << endl;                           //Line 7
   assert(divisor != 0);                   //Line 8
   quotient = dividend / divisor;          //Line 9
   cout << "Line 10: Quotient = " << quotient
         << endl;                          //Line 10
   return 0;                               //Line 11
}
```

示例运行 1：

Line 2: 请输入被除数: 26
Line 5: 请输入除数: 7
Line 10: 商 = 3

