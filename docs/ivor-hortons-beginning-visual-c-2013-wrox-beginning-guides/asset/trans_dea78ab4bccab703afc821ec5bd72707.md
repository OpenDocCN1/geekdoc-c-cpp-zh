

showit();
showit(mymess);       // Display the default again
cout << endl;
return 0;
}

void showit(const char message[])
{
    cout << endl
    << message;
    return;
}

如果你执行这个示例，它会产生以下毁灭性的输出：

```
Something is wrong.
Something is terribly wrong!
Something is wrong.
The end of the world is nigh.
```

## 它是如何工作的

如你所见，当参数被省略时，你会得到函数原型中指定的默认消息；否则，函数表现正常。

如果你有一个带有多个参数的函数，你可以为其中任意多个参数提供初始值。如果你想省略不止一个参数以利用默认值，那么你省略的最左侧参数右侧的所有参数也必须被省略。例如，假设你有这个函数：

```
int do_it(long arg1 = 10, long arg2 = 20, long arg3 = 30, long arg4 = 40);
```

如果你想在调用它时省略一个参数，你只能省略最后一个，即arg4。如果你想省略arg3，你也必须省略arg4。如果你省略arg2，arg3和arg4也必须被省略，如果你想使用arg1的默认值，你必须省略所有参数。

由此你可以得出结论，你需要将函数原型中带有默认值的参数按顺序放在参数列表的末尾，最可能被省略的参数排在最后。

## 异常

如果你尝试过前几章末尾出现的练习，你很可能已经遇到过编译器错误和警告，以及程序运行时发生的错误。异常是标记程序中发生的错误或意外情况的一种方式，你已经知道，如果请求的内存无法分配，new运算符会抛出一个异常。

迄今为止，你通常通过使用`if`语句来测试某个表达式，然后执行特定代码来处理错误，从而处理错误条件。C++提供了另一种更通用的错误处理机制，它允许你将处理这些条件的代码与在不发生此类条件时执行的代码分开。重要的是要意识到，异常不打算用作程序中可能进行的常规数据检查和验证的替代方案。使用异常时生成的代码带有相当大的开销，因此异常确实旨在应用于可能发生但不预期在正常事件过程中发生的异常、近乎灾难性的条件的上下文中。读取磁盘时的错误可能是你使用异常的情况。输入的无效数据项不是使用异常的好候选者。

异常机制使用三个新关键字：

- **try**—标识可以发生异常的代码块。`try`块必须紧随至少一个`catch`块。
- **throw**—导致异常条件产生并抛出特定类型的异常。
- **catch**—标识处理异常的代码块。当在前面的`try`块中抛出的异常类型与`catch`关键字后括号中指定的类型相同时，将执行`catch`块。`try`块后面可以跟多个`catch`块，每个捕获不同类型的异常。

在以下“尝试一下”中，你可以看到它们在实践中的工作方式。

## 尝试一下 抛出和捕获异常

通过处理一个示例，你可以轻松了解异常处理是如何操作的。为此，让我们使用一个非常简单的上下文。假设你需要编写一个程序，计算在机器上制作一个零件所需的分钟数。记录每小时制作的零件数量，但你必须牢记机器经常故障，可能根本不会制作任何零件。

你可以使用异常处理来编写此代码，如下所示：

```cpp
// Ex6_04.cpp Using exception handling
#include <iostream>
using std::cout;
using std::endl;

int main()
{
   int counts[] { 34, 54, 0, 27, 0, 10, 0 };
   double time[60];              // One hour in minutes
   int hour {};                  // Current hour

   for(auto count : counts)
   {
      try
      {
         cout << endl << "Hour " << ++hour;
         if (0 == count)
             throw "Zero count - calculation not possible.";
         cout << " minutes per item: " << time/count;
      }
      catch(const char aMessage[])
      {
          cout << endl << aMessage << endl;
      }
   }
   return 0;
}
```

```
Hour 1 minutes per item: 1.76471
Hour 2 minutes per item: 1.11111
Hour 3
Zero count - calculation not possible.

Hour 4 minutes per item: 2.22222
Hour 5
Zero count - calculation not possible.

Hour 6 minutes per item: 6
Hour 7
Zero count - calculation not possible.
```

## 它是如何工作的

`try`块中的代码按正常顺序执行。`try`块用于定义可以引发异常的位置。你可以从输出中看到，当抛出异常时，执行序列将继续执行`catch`块。当抛出类型为`const char []`的异常时，将执行`catch`块。在`catch`块中的代码执行后，执行将继续进行下一次循环迭代。当然，当没有抛出异常时，`catch`块不会被执行。

除法在检查除数的`if`语句之后的输出语句中执行。当执行`throw`语句时，控制权会立即传递给`catch`块中的第一条语句，因此当抛出异常时，执行除法的语句会被跳过。在`catch`块中的语句执行后，如果有下一次迭代，循环将继续进行下一次迭代。

## 抛出异常

你可以使用`throw`语句在`try`块中的任何位置抛出异常，`throw`语句的操作数决定异常的类型。示例中抛出的异常是一个字符串字面量，因此类型为`const char []`。`throw`关键字后面的操作数可以是任何表达式，表达式结果的类型决定抛出的异常类型。必须有一个`catch`块来捕获可能抛出的类型的异常。

异常也可以在从try块中调用的函数中抛出，如果它们在函数内未被捕获，可以由try块后面的catch块捕获。你可以向前面的示例添加一个函数来演示这一点，定义如下：

```cpp
void testThrow()
{
    throw " Zero count - calculation not possible.";
}
```

你在前面的示例中用对这个函数的调用替换throw语句：

```cpp
if(0 == count)
    testThrow();    // Call a function that throws an exception
```

当数组元素为零时，异常由testThrow()函数抛出并由catch块捕获，因此输出与之前相同。如果你将testThrow()的定义添加到源代码末尾，请不要忘记函数原型。

## 捕获异常

我们示例中try块后面的catch块捕获任何类型为const char []的异常。这由关键字catch后括号中出现的参数规范决定。你必须为try块提供至少一个catch块，并且catch块必须紧随try块之后。catch块捕获紧随其前的try块中的代码任何位置发生的所有异常（指定类型），包括在try块中直接或间接调用的任何函数中抛出但未捕获的异常。

如果你想指定catch块处理try块中抛出的任何异常，你在括号内的异常声明之间放置省略号(...)：

```cpp
catch (...)
{
    // code to handle any exception
}
```

这个catch块捕获任何类型的异常。如果你为try块定义了其他catch块，它必须出现在最后。

try块后跟两个catch块的样子如下：

```cpp
try
{
    --
}
catch (const type1& ex)
{
    --
}
catch (type2 ex)
{
    --
}
```

