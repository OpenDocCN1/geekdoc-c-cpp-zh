

## 练习程序

练习程序通常可以通过一个直接应用本章所介绍编程原理的简短程序来解决。

- 1. 返回特殊错误代码的函数，通常通过抛出异常来实现更好。这样，错误代码就不会被忽略或误认为是有效数据。以下类维护一个账户余额。

![](img/c90b04008604404dac5baf37159858ca_951_0.png)

```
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
        return balance;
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

重写该类，使其抛出适当的异常，而不是返回 -1 作为错误代码。编写测试代码，尝试提取和存入无效金额，并捕获抛出的异常。

- 2. STL 包含一个名为 exception 的类，它是任何由 STL 函数抛出的异常的父类。修改显示 16.2 中的以下代码片段，以使用此异常类抛出和处理异常。

```
#include <iostream>
#include <exception>// including the STL exception class
using namespace std;

int main()
{
    int donuts, milk;
    double dpg;

    try
    {
        cout << "Enter amount of donuts then milk:\n";
        cin >> donuts;
        cin >> milk;

        if (milk == 0)
            throw(donuts);

        dpg = donuts/static_cast<double>(milk);
        cout << "You have " << dpg << " donuts for each glass"
        of milk.\n";
    }
    catch(exception & e)
    {
        cout << "Exception caught: " <<e.what() << endl;
        cout << " No Milk!\n"<<endl;
    }
    return 0;
}
```

## 编程项目

编程项目比练习程序需要更多的问题解决能力，并且通常可以用多种不同的方式来解决。

- 1. 编写一个将 24 小时制时间转换为 12 小时制时间的程序。以下是示例对话：

  请以 24 小时制输入时间：
  13:07
  这等同于
  1:07 PM
  再来一次？(y/n)
  y

```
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
Again?(y/n)
n
End of program
```

你将定义一个名为 TimeFormatMistake 的异常类。如果用户输入非法时间，例如 10:65 甚至像 &&&68 这样的乱码，那么你的程序将抛出并捕获一个 TimeFormatMistake。

- 2. 编写一个接收销售员姓名和身份的程序。程序应定义两个异常类，一个名为 IdError，另一个名为 NameError。如果用户输入的不是销售员 ID 的字母数字字符，则你的程序将抛出并捕获 IdError 并打印导致错误的非法字符。同样，如果用户输入的不是销售员姓名的字母字符，则程序将抛出并捕获 NameError 并打印导致错误的非法字符。显示错误消息后，程序还应显示给定输入的有效数据类型。

- 3. 编写一个程序，输入 1 到 10 之间的数值，并使用 *s 输出值的文本直方图以统计每个值出现的次数。程序应先询问用户要输入多少个数字。如果用户输入的值不全由数字组成，或是 1 到 10 范围之外的数字，则应捕获异常。（提示：将每个数字作为字符串输入，然后扫描字符串以查看是否全为数字。如果不是，抛出异常。要将字符串 str 转换为整数，请使用以下代码：

```
atoi(str.c_str());
```

atoi 函数在第 8 章中有描述。）以下是示例对话：

How many numbers to enter?
5
Enter number 1:
one

```
Please enter your number using digits only. Try again.
Enter number 1:
9
Enter number 2:
3
Enter number 3:
3
Enter number 4:
33
Enter number 4:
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

- 4. 定义一个名为 StudentRecord 的类。该类应在数组中存储学生的姓名及其两门科目的考试成绩。你的类应包括适当的构造函数、访问器和操纵器。类的 get_score 方法应有一个整数参数，指示需要访问的元素位置。如果指定位置超出数组边界，则类应抛出 ArrayOutOfBoundError 类的异常（对象）。定义 ArrayOutOfBoundError 类是本项目的一部分。

- 5. 栈在第 13 章和第 14 章中介绍过。定义一个用于存储 char 类型元素栈的栈类。栈对象应为固定大小；大小是创建栈对象的构造函数的一个参数。在程序中使用时，栈类的对象将在以下情况下抛出异常：

  - * 如果应用程序尝试将数据压入已满的栈，则抛出 StackOverflowException
  - * 如果应用程序尝试从空栈中弹出数据，则抛出 StackEmptyException

定义 StackOverflowException 和 StackEmptyException 类是本项目的一部分。编写一个合适的测试程序。

- 6. （基于 Stroustrup 的《C++ 程序设计语言》第 3 版中的一个问题）编写一个由相互调用的函数组成的程序，调用深度为 10。为每个函数提供一个参数，指定其应抛出异常的层级。main 函数提示并接收输入，指定将抛出异常的调用深度（层级）。main 函数随后调用第一个函数。main 函数捕获异常并显示抛出异常的层级。不要忘记深度为 0 的情况，此时 main 必须既抛出又捕获异常。

（提示：你可以使用 10 个不同的函数或 10 个相互调用的同一函数的副本，但不要这样做。相反，为了代码简洁，使用一个 main 函数，它调用另一个函数，该函数自身递归调用。假设你这样做；对调用深度的限制是必要的吗？这可以在不向函数添加任何额外参数的情况下完成，但如果你无法以这种方式完成，请尝试向函数添加一个额外参数。）

- 7. 第 9 章中的编程项目 7 描述了一种在一维数组周围使用包装函数来模拟二维数组的技术。如果二维数组中所需条目的索引无效（例如，超出范围），则之前要求你打印错误消息并退出程序。修改此程序（或第一次完成它），以便在行或列索引无效时改为抛出 ArrayOutOfRangeError 异常。你的程序应定义 ArrayOutOfRangeError 异常类。

## 17.1 算法抽象的模板 956

- 函数模板 957
- 陷阱：编译器复杂性 961
- 编程示例：一个通用排序函数 963
- 编程提示：如何定义模板 967
- 陷阱：使用不适当类型的模板 968

## 17.2 数据抽象的模板 969

- 类模板语法 969
- 编程示例：一个数组类 972

