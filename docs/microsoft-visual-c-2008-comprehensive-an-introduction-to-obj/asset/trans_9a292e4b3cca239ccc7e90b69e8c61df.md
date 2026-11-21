

![](img/eb7f478c8faf5839c481ed4df6f56c8b_163_0.png)

> 由于此代码包含不需要的分号，循环具有空循环体。

```
int number = 1;
const int LIMIT = 5;
while (number < LIMIT);
{
   Console.WriteLine("Hello");
   number = number + 1;
}
```

图 4-6 FourHellos 程序中循环错误添加不需要的分号时的错误逻辑

考虑一个显示银行余额并询问用户是否想查看一年利息累积后余额的程序。每次用户表示想继续时，都会出现增加后的余额。当用户最终表示已足够时，程序结束。该程序显示在图 4-7 中，典型执行显示在图 4-8 中。

> 注意 图 4-7 所示的程序在响应为 Y 时继续显示银行余额。也可以编写为在响应不是 N 时显示，例如 while (response != 'N')... 用户必须提供以停止循环的值（如 'Y' 或 'N'）称为哨兵值。

图 4-7 所示的程序包含循环过程中涉及的两个变量和一个常量：银行余额、利率和响应。响应是循环控制变量。当程序询问用户“Do you want to see your balance?”并读取响应时，它被初始化。循环控制变量使用 while (response == 'Y') 进行测试。如果用户输入的任何响应不是 Y，则循环体永远不会执行；相反，接下来要执行的语句是显示“Have a nice day.”。但是，如果用户输入 Y，则循环体内的所有五条语句都会执行。当前余额会显示，程序按利率值增加余额；除非用户请求另一次循环重复，否则该值不会显示。在循环内，程序提示用户并读取 response 的新值。这是可能更改循环控制变量的语句。循环以右花括号结束，程序控制返回到循环顶部，while 循环中的布尔表达式会再次进行测试。如果用户在上次提示时输入了 Y，则进入循环，并在上一个循环周期中计算出的增加后的 bankBal 值最终显示。

```
using System;
public class LoopingBankBal
{
    public static void Main()
    {
        double bankBal = 1000;
        const double INT_RATE = 0.04;
        string inputString;
        char response;
        Console.Write("Do you want to see your balance? Y or N ...");
        inputString = Console.ReadLine();
        response = Convert.ToChar(inputString);
        while (response == 'Y')
        {
            Console.WriteLine("Bank balance is {0}", bankBal.ToString("C"));
            bankBal = bankBal + bankBal * INT_RATE;
            Console.Write("Do you want to see next year's balance? Y or N ...");
            inputString = Console.ReadLine();
            response = Convert.ToChar(inputString);
        }
        Console.WriteLine("Have a nice day!");
    }
}
```

图 4-7 LoopingBankBal 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_164_0.png)

图 4-8 LoopingBankBal 程序的典型执行

> 注意 在 C# 中，字符数据区分大小写。如果程序测试 response == 'Y'，用户响应 y 将导致 false 评估。要警惕编写类似 while(response != 'Y' || response != 'y')... 的循环的陷阱，以同时测试响应的大写和小写版本。每个字符都不是 'Y' 或不是 'y'，即使是 'Y' 和 'y' 也是如此。正确的循环以 while(response != 'Y' || response != 'y')... 开头。

## 两真一假：使用 while 循环
- 1. 要使 while 循环正确执行，循环控制变量在进入循环前初始化。
- 2. 要使 while 循环正确执行，循环控制变量在 while 表达式中进行测试。
- 3. 要使 while 循环正确执行，while 语句的循环体绝不能更改循环控制变量的值。

## 使用 for 循环

图 4-7 中的 LoopingBankBal 程序每次执行时，用户可能继续循环的次数不同，因此它是一个不定循环。可以使用 while 循环来处理定循环或不定循环。编写任一类型的 while 循环时，需初始化循环控制变量，只要其测试表达式为 true，就继续执行 while 循环体。为避免无限循环，while 循环体必须包含一条更改循环控制变量的语句。

由于在编写程序时需要频繁定义循环，C# 提供了一种创建此类循环的简写方式。这种简写结构称为 **for 循环**。使用 for 循环，可以在一个方便的位置指示循环控制变量的起始值、控制循环入口的测试条件以及更改循环控制变量的表达式。

for 语句以关键字 for 开头，后跟一组括号。括号内由恰好两个分号分隔的三个部分组成。这三个部分通常用于：

- 初始化循环控制变量
- 测试循环控制变量
- 更新循环控制变量

for 语句的循环体位于括号之后。与 if 或 while 语句一样，可以使用单条语句作为 for 循环的循环体，也可以使用用花括号括起来的语句块。图 4-9 所示的 while 和 for 语句产生相同的输出——整数 1 到 10。

在图 4-9 所示的 for 语句括号内，第一个分号之前的初始化部分将名为 x 的变量设置为 1。无论 for 循环体最终执行多少次，程序都只会执行此语句一次。

> 注意 循环控制变量在每次循环中增加或减少的量称为步长值。在 BASIC 编程语言的伪代码中，for 循环中实际使用了关键字 STEP。

```csharp
// Declare loop control variable and limit
int x;
const int LIMIT = 10;

// Using a while loop to display 1 through 10
x = 1;
while(x <= LIMIT)
{
    Console.WriteLine(x);
    ++x;
}

// Using a for loop to display 1 through 10
for(x = 1; x <= LIMIT; ++x)
    Console.WriteLine(x);
```

图 4-9 使用 while 和 for 循环打印整数 1 到 10

初始化表达式执行后，程序控制传递到 `for` 语句的中间（即测试）部分。如果那里的布尔表达式求值为 `true`，则进入 `for` 循环体。在图 4-9 所示的程序段中，`x` 被初始化为 1，因此在测试 `x <= LIMIT` 时，它求值为 `true`，循环体打印 `x` 的值。

循环体执行后，`for` 表达式的最后三分之一（即更新部分）执行，`x` 增加到 2。第三部分之后，程序控制返回到第二部分（测试部分），在那里 `x` 第二次与 `LIMIT` 进行比较。因为 `x` 的值为 2，它仍然小于或等于 `LIMIT`，所以 `for` 循环体执行。显示 `x` 的值。然后 `for` 语句的第三部分（更改部分）再次执行。变量 `x` 增加到 3，`for` 循环继续。

最终，当 `x` 不小于或等于 `LIMIT` 时（在打印 1 到 10 之后），`for` 循环结束，程序继续执行 `for` 循环之后的任何语句。

虽然 `for` 循环的三个部分最常用于初始化、测试和递增，但也可以执行其他任务：

- 可以通过在独立语句之间放置逗号来初始化多个变量，如下所示：
  `for(g = 0, h = 1; g < 6; ++g)`
- 可以声明一个新变量，如下所示：
  `for(int k = 0; k < 5; ++k)`
- 在此示例中，`k` 被声明为 `int` 并初始化为 0。当变量仅用于控制循环而无其他用途时，经常使用此技术。当在循环内声明变量时（如本示例中的 `k`），它只能在循环体持续期间引用；之后它处于 `out of scope` 状态，这意味着它已不再存在，因此无法使用。

