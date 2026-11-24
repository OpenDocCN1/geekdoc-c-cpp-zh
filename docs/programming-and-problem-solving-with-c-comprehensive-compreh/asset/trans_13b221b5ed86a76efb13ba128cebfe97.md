

编译器可以检查调用的语法。编译器完成工作后，链接器会找到该函数的目标代码，并将其与主函数的目标代码链接。当我们调用库函数时，经常会做这种事情。C++ 系统只提供库函数（如 sqrt）的目标代码——而不是源代码。其实现的源代码在物理上被隐藏起来，不可见。

物理隐藏的一个优点是，它可以帮助程序员避免利用函数实现中任何不寻常特性的诱惑。例如，假设我们想要一个程序反复读取温度并输出活动。知道读取数据的 GetTemp 函数不对输入值进行范围检查，我们可能会诱惑去使用

```
int main()
{
    int temperature;
    GetTemp(temperature);
    while (temperature == -1000)
    {
        PrintActivity(temperature);
        GetTemp(temperature);
    }
    return 0;
}
```

-1000 as a sentinel for the loop reading temperatures:

这段代码目前工作正常，但后来另一位程序员决定改进 GetTemp，使其检查有效的温度范围（正如它应该做的那样）：void GetTemp(int& temp)

```
void GetTemp(int& temp)

// This function prompts for and reads a temperature
// and checks to be sure it is between -50 and 130
{
    cout << "Enter the outside temperature (-50 through 130): ";
    cin >> temp;
    while (temp < -50 || temp > 130)     // temp is invalid.
    {
        cout << "Temperature must be"
             << " -50 through 130." << endl;
        cout << "Enter the outside temperature: ";
        cin >> temp;
    }
}
```

不幸的是，此改进导致 main 陷入无限循环，因为 GetTemp 不允许我们输入值 -1000。如果 GetTemp 的原始实现已在物理上隐藏，我们就不会依赖于它不执行错误检查这一知识。

本书后面，你将学习如何编写多文件程序并以物理方式隐藏实现。在此期间，请认真避免编写依赖于函数内部工作方式的代码。

## 将断言作为函数文档编写

我们一直在非正式地讨论前置条件和后置条件。从现在起，我们将前置条件和后置条件作为注释包含在内，以记录函数接口。以下是一个示例：

```
void PrintAverage(float sum,
                  int count)
// Pre: sum has been assigned and count is greater than 0
// Post: The average has been output on one line
{
    cout << "Average is " << sum / float(count) << endl;
}
```

前置条件是一个断言，描述函数要求在调用者调用函数时为真的所有内容。后置条件描述函数执行完成时程序的状态。

你可以将前置条件和后置条件视为形成一个契约。契约规定，如果在函数入口时前置条件为真，那么在函数退出时后置条件必须为真。调用者负责确保前置条件，函数体必须确保后置条件。如果调用者未能履行其契约部分（前置条件），则契约失效；函数无法保证后置条件为真。

在前面的示例中，前置条件警告调用者确保 sum 已赋予有意义的值且 count 为正。如果此前置条件为真，函数保证将满足后置条件。如果在调用 PrintAverage 时 count 不是正数，则该模块的效果未定义。（例如，如果 count 等于 0，后置条件肯定不满足——任何实现此模块的代码都会崩溃！）有时调用者在调用函数前不需要满足任何前置条件。在这种情况下，前置条件可以写为值 true，或者直接省略。在以下示例中，不需要前置条件：

```
void Get2Ints(int int1, int int2)
// Post: User has been prompted to enter two integers
//         int1 is the first input value
//         int2 is the second input value
{
    cout << "Please enter two integers: " << endl;
    cin >> int1 >> int2;
}
```

## 风格问题

### 函数文档

![](img/bd41361c8cd4e736eeb035c1237fbe0f_512_0.png)

编写良好的前置条件和后置条件，能够对函数的行为提供简洁但准确的描述。阅读你函数的人应该能够一目了然地了解如何仅通过查看其接口（标题以及前置条件和后置条件）来使用该函数。读者绝不应该需要查看函数体来理解其目的或用法。

函数接口描述函数做什么，而不是描述其工作原理的细节。因此，后置条件应该按名称提及每个输出参数及其值，但不应提及任何局部变量。局部变量是实现细节；它们与模块的接口无关。

在本书中，我们以非正式方式编写前置/后置条件。但是，一些程序员使用非常正式的符号来表达它们。例如，函数 Get2Ints 可能会像下面这样记录：

```
// Postcondition:
// User has been prompted to enter two integers
// & int1 == first input value
// & int2 == second input value
```

一些程序员将注释放在参数旁边以解释每个参数的用法，并使用嵌入式注释来指示每个参数属于哪个数据流类别。

```
Print(/*In*/ float val, // Value to be printed
      /*In/out*/ int count) // Number of lines printed so far
```

要编写引用函数调用时存在的参数值的后置条件，可以将符号 @entry 附加到变量名末尾。以下是使用此符号的示例。Swap 函数交换（或互换）其两个参数的内容。

```
void Swap(/*In/out*/ int& firstInt,
          /*In/out*/ int& secondInt)
//Precondition:
// firstInt and secondInt are assigned
//Postcondition:
// firstInt == secondInt@entry
// & secondInt == firstInt@entry
{
  int temporaryInt;
  temporaryInt = firstInt;
  firstInt = secondInt;
  secondInt = temporaryInt;
}
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_513_0.png)

## 快速检查

- 8.4.1 C++ 为什么大多数情况下只允许将变量作为参数传递给引用参数？（第 371 页）
- 8.4.2 为什么程序员不仅要确保参数列表和形参列表在语法上匹配，还要在语义上匹配，这一点很重要？（第 372 页）
- 8.4.3 我们使用哪个字符来指示引用参数，它出现在参数声明的哪个位置？（第 361-365 页）
- 8.4.4 实参出现在哪里，形参出现在哪里？（第 361-366 页）
- 8.4.5 你正在编写一个函数，从包含全名的字符串中返回名。该函数有多少个参数，其中哪些是引用参数，哪些是值参数？（第 361-366 页）
- 8.4.6 对于来自实参的输入值，你会使用哪种参数？对于输出值呢？对于输入、被修改并返回到实参的值呢？（第 361-366 页）

## 问题解决案例研究

### 草坪护理公司账单

问题：一家草坪护理公司雇佣你编写一个程序，以帮助进行月度账单处理。该公司每月为每个客户工作多次。客户按每项工作花费的小时数计费。客户的月度记录由一张包含客户姓名、地址以及一系列小时和分钟时间的表格组成。你的程序将从文件中读取这些信息，为每个客户打印账单，并输出公司的时间和费用的月度总计和平均值。

输入：一个文件包含一系列客户记录。每个客户记录以客户的姓名和地址开头。下一行是一个数字，表示为该客户完成了多少项工作

