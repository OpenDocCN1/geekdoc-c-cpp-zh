

```cpp
catch (bad_alloc)
{
    cout << "Ran out of memory!";
}
```

当然，除了仅仅给出警告消息之外，你还可以做其他事情，但你具体要做什么将取决于你的特定编程任务。

## 再次抛出异常

在 catch 块中抛出异常是合法的。在极少数情况下，你可能希望捕获一个异常，然后根据具体情况，决定抛出相同的或不同的异常，以便在更上层的异常处理块链中进行处理。

## 自测练习

- 10. 如果异常从未被捕获，会发生什么？

- 11. 你能将一个 try 块嵌套在另一个 try 块内吗？

## 章节摘要

- 异常处理允许你将程序的正常情况与处理异常情况的代码分开设计和编写。

- 异常可以在 try 块中抛出。或者，异常可以在不包含 try 块（或不包含用于捕获该类型异常的 catch 块）的函数定义中抛出。在这种情况下，可以将函数的调用放在 try 块中。

- 异常在 catch 块中被捕获。

- 一个 try 块后面可以跟多个 catch 块。在这种情况下，始终将更具体异常类的 catch 块列在更通用异常类的 catch 块之前。

- 不要过度使用异常。

## 自测练习答案

- 1. 进入 try 块。抛出异常，wait_time 等于 46。catch 块之后。

- 2. 进入 try 块。
  离开 try 块。
  catch 块之后。

- 3. throw_wait_time;

请注意，以下是一个 `if` 语句，而不是 `throw` 语句，尽管它包含一个 `throw` 语句：

`if (wait_time > 30)`
`    throw wait_time;

4. 当执行 `throw` 语句时，包围的 `try` 块即告结束。`try` 块中的其他语句都不会执行，控制权传递给随后的 `catch` 块。当我们说控制权传递给随后的 `catch` 块时，我们的意思是抛出的值被代入 `catch` 参数（如果有的话），并执行 `catch` 块中的代码。

```
5. try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```
6. catch(int thrown_value)
{
    cout << "Exception thrown with\n"
        << "wait_time equal to " << thrown_value << endl;
}
```

7. thrown_value 是 catch 块的参数。

- 8. 正在尝试。
  启动 sample_function。
  正在捕获。
  程序结束。

- 9. 正在尝试。
  启动 sample_function。
  调用后正在尝试。
  程序结束。

- 10. 如果异常在任何地方都未被捕获，那么你的程序将结束。

- 11. 是的，你可以在另一个更大的 `try` 块内部拥有 `try` 块和相应的 `catch` 块。但是，将内部的 `try` 和 `catch` 块放在函数定义中，并将函数的调用放在较大的 `try` 块中，可能会更好。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多这些编程项目并获得即时反馈。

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
Again?(y/n)
n
End of program
```

你将定义一个名为 TimeFormatMistake 的异常类。如果用户输入非法时间，例如 10:65 甚至像 88*68 这样的乱码，那么你的程序将抛出并捕获一个 TimeFormatMistake。

- 2. 编写一个程序，将数字月/日格式的日期转换为字母月/日格式（例如，1/31 或 01/31 对应 1 月 31 日）。对话应与编程项目 1 中的类似。你将定义两个异常类，一个名为 MonthError，另一个名为 DayError。如果用户输入的不是合法的月份号码（1 到 12 的整数），那么你的程序将抛出并捕获一个 MonthError。同样，如果用户输入的不是有效的日期号码（根据月份不同，为 1 到 29、30 或 31 的整数），那么你的程序将抛出并捕获一个 DayError。为简单起见，始终允许 2 月有 29 天。

- 3. 编写一个程序，输入 1 到 10 之间的数值，并使用 *'s 输出值的文本直方图，以统计每个值出现的次数。程序应首先询问用户要输入多少个数字。如果用户输入的值不全由数字组成，或是 1 到 10 范围之外的数字，则应捕获异常。（提示：将每个数字作为字符串输入，然后扫描字符串以查看是否全为数字。如果不是，则抛出异常。要将字符串 str 转换为整数，请使用以下代码：
atoi(str.c_str()));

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

- 4. 定义一个名为 CheckedArray 的类。该类的对象类似于常规数组，但具有范围检查。如果 a 是 CheckedArray 类的对象，i 是非法索引，那么使用 a[i] 会导致你的程序抛出 ArrayOutOfRangeError 类的异常（一个对象）。定义 ArrayOutOfRangeError 类是本项目的一部分。请注意，除其他外，你的 CheckedArray 类必须对 [] 运算符进行合适的重载，如附录 6 中所述。

- 5. 栈在第 13 章和第 14 章中介绍过。定义一个栈类，用于存储 char 类型元素的栈。栈对象应为固定大小；大小是创建栈对象的构造函数的参数。在程序中使用时，栈类的对象将在以下情况抛出异常：
    - 如果应用程序尝试将数据压入已满的栈，则抛出 StackOverflowException
    - 如果应用程序尝试从空栈弹出数据，则抛出 StackEmptyException

   定义 StackOverflowException 和 StackEmptyException 类是本项目的一部分。编写一个合适的测试程序。

- 6. （基于 Stroustrup, The C++ Programming Language, 第 3 版中的一个问题）编写一个由相互调用的函数组成的程序，调用深度为 10。为每个函数提供一个参数，指定其抛出异常的层级。main 函数提示并接收输入，指定将抛出异常的调用深度（层级）。main 函数随后调用第一个函数。main 函数捕获异常并显示抛出异常的层级。不要忘记深度为 0 的情况，此时 main 必须既抛出又捕获异常。

   （提示：你可以使用 10 个不同的函数或 10 个相互调用的相同函数副本，但不要这样做。相反，为了代码简洁，使用一个 main 函数，它调用另一个函数，而该函数自身递归调用。假设你这样做：对调用深度的限制是否必要？这可以在不给函数添加任何额外参数的情况下完成，但如果你无法那样做，请尝试向函数添加一个额外参数。）

- 7. 第 9 章的编程项目 7 描述了一种技术，即在一维数组周围使用包装函数来模拟二维数组。如果二维数组中所需条目的索引无效（例如，超出范围），则要求你打印错误消息并退出程序。修改此程序（或第一次完成它），以便在行索引或列索引无效时，改为抛出 ArrayOutOfRangeError 异常。你的程序应定义 ArrayOutOfRangeError 异常类。

- 8. 返回特殊错误代码的函数，通常通过抛出异常来实现会更好。这样，错误代码就不会被忽略或误认为是有效数据。以下类维护账户余额。

