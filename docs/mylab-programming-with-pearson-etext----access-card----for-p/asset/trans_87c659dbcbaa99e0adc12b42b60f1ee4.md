

catch (bad_alloc)
{
    cout << "Ran out of memory!";
}

当然，除了仅仅给出警告消息之外，你还可以做其他事情，但你具体做什么将取决于你的特定编程任务。

## 重新抛出异常

在 catch 块中抛出异常是合法的。在极少数情况下，你可能希望先捕获异常，然后根据具体情况决定抛出相同的或不同的异常，以便在更上层的异常处理块链中进行处理。

## 自测练习

- 10. 如果异常从未被捕获，会发生什么？

- 11. 你能在另一个 try 块内嵌套一个 try 块吗？

## 章节摘要

- 异常处理允许你将程序的正常情况与处理异常情况的代码分开设计和编写。

- 异常可以在 try 块中抛出。或者，异常可以在不包含 try 块（或不包含用于捕获该类型异常的 catch 块）的函数定义中抛出。在这种情况下，可以将函数的调用放在 try 块中。

- 异常在 catch 块中被捕获。

- 一个 try 块后面可以跟多个 catch 块。在这种情况下，始终将针对更具体异常类的 catch 块列在针对更一般异常类的 catch 块之前。

- 不要过度使用异常。

## 自测练习答案

- 1. 已进入 try 块。
  抛出异常，wait_time 等于 46
  已执行 catch 块之后。

- 2. 已进入 try 块。
  正在离开 try 块。
  已执行 catch 块之后。

- 3. throw wait_time;

请注意，以下是一个 if 语句，而不是 throw 语句，尽管它包含一个 throw 语句：

```cpp
if (wait_time > 30)
    throw wait_time;
```

- 4. 当执行 throw 语句时，封闭的 try 块即告结束。try 块中的其他语句都不会执行，控制权传递给随后的 catch 块。当我们说控制权传递给随后的 catch 块时，我们的意思是抛出的值被代入 catch 块的参数（如果有的话），并执行 catch 块中的代码。

```cpp
try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```cpp
catch(int throw_value)
{
    cout << "Exception thrown with\n"
    << "Wait_time equal to " << throw_value << endl;
}
```

- 7. throw_value 是 catch 块的参数。

- 8. 正在尝试。
  正在启动 sample_function。
  正在捕获。
  程序结束。

- 9. 正在尝试。
  正在启动 sample_function。
  调用后正在尝试。
  程序结束。

- 10. 如果在任何地方都未捕获异常，那么你的程序将结束。

- 11. 是的，你可以在另一个更大的 try 块内部包含 try 块和相应的 catch 块。但是，最好还是将内部的 try 和 catch 块放在函数定义中，并将函数的调用放在较大的 try 块中。

## 实践程序

实践程序通常可以通过一个直接应用本章所介绍编程原理的短程序来解决。

- 1. 返回特殊错误代码的函数，通常通过抛出异常来实现会更好。这样，错误代码就不会被忽略或误认为是有效数据。以下类维护一个账户余额。

```cpp
class Account
{
private:
    double balance;
public:
    Account()
    {
        balance = 0;
    }
    Account(double initialDeposit)
    {
        balance = initialDeposit;
    }
    double getBalance()
    {
        return balance;
    }
    // returns new balance or -1 if error
    double deposit(double amount)
    {
        if (amount > 0)
            balance += amount;
        else
            return -1; // Code indicating error
    }
    // returns new balance or -1 if invalid amount
    double withdraw(double amount)
    {
        if ((amount > balance) || (amount < 0))
            return -1;
        else
            balance -= amount;
        return balance;
    }
};
```

请重写该类，使其抛出适当的异常，而不是将 -1 作为错误代码返回。编写测试代码，尝试提取和存入无效金额，并捕获抛出的异常。

- 2. 标准模板库包含一个名为 exception 的类，它是任何 STL 函数抛出的异常的父类。因此，任何异常都可以由该类捕获。以下代码为 STL 异常设置了 try-catch 块：

```cpp
#include <iostream>
#include <string>
#include <exception>
using namespace std;

int main()
{
    string s = "hello";
    try
    {
        cout << "No exception thrown." << endl;
    }
    catch (exception& e)
    {
        cout << "Exception caught: " <<
            e.what() << endl;
    }

    return 0;
}
```

修改代码，使在 try 块中抛出一个异常。你可以尝试使用字符串的 at 成员函数访问无效索引。

## 编程项目

编程项目比实践程序需要更多的问题解决能力，通常可以用多种不同的方式解决。访问 www.myprogramminglab.com 在线完成许多这些编程项目并获得即时反馈。

- 1. 编写一个程序，将 24 小时制时间转换为 12 小时制时间。以下是示例对话：

```
Enter time in 24-hour notation:
13:07
That is the same as
1:07 PM
Again?(y/n)
y
Enter time in 24-hour notation:
10:15
That is the same as
10:15 AM
Again?(y/n)
y
Enter time in 24-hour notation:
10:65
There is no such time as 10:65
Try again:
Enter time in 24-hour notation:
16:05
That is the same as
4:05 PM
Again?(Y/N)
n
End of program
```

你将定义一个名为 TimeFormatMistake 的异常类。如果用户输入非法时间，例如 10:65 甚至像 88*68 这样的乱码，那么你的程序将抛出并捕获一个 TimeFormatMistake。

- 2. 编写一个程序，将数字月/日格式的日期转换为字母月/日格式（例如，1/31 或 01/31 转换为 January 31）。对话应与编程项目 1 中的类似。你将定义两个异常类，一个名为 MonthError，另一个名为 DayError。如果用户输入的不是合法的月份号（1 到 12 之间的整数），那么你的程序将抛出并捕获一个 MonthError。同样，如果用户输入的不是有效的日期号（根据月份不同，为 1 到 29、30 或 31 之间的整数），那么你的程序将抛出并捕获一个 DayError。为简单起见，二月始终允许 29 天。

- 3. 编写一个程序，输入 1 到 10 之间的数值，并使用 * 来统计每个值出现的次数，输出这些值的文本直方图。程序应首先询问用户要输入多少个数字。如果用户输入的值不全由数字组成，或是一个不在 1 到 10 范围内的数字，则应捕获异常。（提示：将每个数字作为字符串输入，然后扫描字符串以查看是否全为数字。如果不是，抛出异常。要将字符串 str 转换为整数，请使用以下代码：atoi(str.c_str())；

atoi 函数在第 8 章中有描述。）以下是示例对话：

```
How many numbers to enter?
5
Enter number 1:
one
Please enter your number using digits only. Try again.
Enter number 1:
9
Enter number 2:
3
Enter number 3:
3
Enter number 4:
33
The number must be between 1-10. Try again.
Enter number 4:
3
Enter number 5:
7
Here is the histogram of values:
1 :
2 :
3 : ***
4 :
5 :
6 :
7 : *
8 :
9 : *
10 :
```

- 4. 定义一个名为 CheckedArray 的类。该类的对象类似于常规数组，但具有范围检查。如果 a 是 CheckedArray 类的对象，i 是非法索引，那么使用 a[i] 会导致你的程序抛出 ArrayOutOfRangeError 类的一个异常（对象）。定义 ArrayOutOfRangeError 类是本项目的一部分。请注意，除其他要求外，你的 CheckedArray 类必须对 [] 运算符进行合适的重载，如附录 6 中所述。

- 5. 栈在第 13 章和第 14 章中介绍过。定义一个栈类，用于存储 char 类型元素的栈。栈对象应为固定大小；大小是创建栈对象的构造函数的一个参数。在程序中使用时，栈类的对象将在以下情况下抛出异常：

  - 如果应用程序尝试将数据压入已满的栈，则抛出 StackOverflowException
  - 如果应用程序尝试从空栈中弹出数据，则抛出 StackEmptyException

定义 StackOverflowException 和 StackEmptyException 类是本项目的一部分。编写一个合适的测试程序。

- 6. （基于 Stroustrup 的《C++ 程序设计语言》第 3 版中的一个问题）编写一个由相互调用的函数组成的程序，调用深度为 10。为每个函数提供一个指定层级的参数

