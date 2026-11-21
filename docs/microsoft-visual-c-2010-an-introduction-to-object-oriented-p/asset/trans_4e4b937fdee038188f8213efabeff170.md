

无限循环实际上并不会无限执行。所有程序都在计算机内存和硬件的帮助下运行，而两者的容量都是有限的。

编写无限循环总是个坏主意，尽管即使是经验丰富的程序员也会不小心写出它们。如果你在控制台应用程序中发现自己陷入了无限循环，可以按住 Ctrl 键并按 C 键或 Break (Pause) 键来中断它。在 GUI 程序中，你可以直接关闭承载该应用程序的 Frame。

在这个循环中，表达式 number > 0 的值为 true，并显示“Hello”。表达式 number > 0 再次为 true，并再次显示“Hello”。因为没有任何东西会改变 number 的值，所以循环会永远运行下去，反复计算同一个布尔表达式并重复显示“Hello”（只要计算机内存和硬件允许）。

要使 while 循环正确结束，应发生三个独立的操作：

- 一个变量，即循环控制变量，被初始化（在进入循环之前）。
- 循环控制变量在 while 表达式中被测试。
- while 语句的主体必须采取一些操作来改变循环控制变量的值（以便 while 表达式最终计算结果为 false）。

例如，图 5-2 显示了一个显示“Hello”四次的循环的逻辑。变量 number 被初始化为 1，常量 LIMIT 被初始化为 5。该变量小于 LIMIT，因此循环体执行。图 5-2 中显示的循环体包含两条语句。第一条显示“Hello”，第二条给 number 加 1。下次计算 number 时，其值为 2，仍小于 LIMIT，因此循环体再次执行。“Hello”显示第三次，number 变为 4，然后“Hello”显示第四次，number 变为 5。现在当表达式 number < LIMIT 计算结果为 false 时，循环结束。如果 while 循环的右花括号后面有任何后续语句，它们将在循环完成后执行。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_219_0.png)

### 图 5-2 循环体执行四次的 while 循环逻辑流程图

图 5-3 显示了一个 C# 程序，它使用与图 5-2 中图示相同的逻辑。在声明之后，带阴影的 while 表达式将 number 与 LIMIT 进行比较。每次布尔表达式为 true 时执行的两条语句使用一对花括号括起来。图 5-4 显示了输出。

```
using System;
public class FourHellos
{
    public static void Main()
    {
        int number = 1;
        const int LIMIT = 5;
        while(number < LIMIT)
        {
            Console.WriteLine("Hello");
            number = number + 1;
        }
    }
}
```

### 图 5-3 包含一个循环体执行四次的 while 循环的程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_220_0.png)

### 图 5-4 FourHellos 程序的输出

回顾第 2 章，你也可以使用快捷运算符将变量的值增加 1。而不是写 number = number + 1，你可以通过编写 number++、++number 或 number += 1 来达到相同的最终结果。因为计数是循环中如此常见的功能，你可能想回顾前缀和后缀递增运算符之间的区别。第 2 章包含一个名为使用快捷算术运算符的视频。

图 5-3 中 while 循环主体周围的花括号很重要。如果省略它们，while 循环将在“Hello”语句结束处结束。给 number 加 1 将不再是循环体的一部分，因此会创建一个无限循环。即使语句 number = number + 1; 在 while 语句下方缩进，如果没有周围的花括号，它也不会成为循环的一部分。图 5-5 显示了省略花括号会导致的错误逻辑。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_221_0.png)

### 图 5-5 FourHellos 程序中循环省略花括号时的错误逻辑

另外，如果分号错误地放在不完整语句的末尾，如图 5-6 所示，那么循环也是无限的。这个循环有一个**空主体**，即没有任何语句的主体。在这种情况下，number 被初始化为 1，布尔表达式 number < LIMIT 计算结果为 true，因此进入循环体。因为循环体为空，在分号处结束，没有任何操作发生，布尔表达式再次计算。它仍然为 true（没有任何变化），因此空主体再次被进入，无限循环继续。程序永远无法继续执行显示“Hello”的语句或增加 number 值的语句。这两条语句使用花括号括起来这一事实由于错误放置的分号而无效。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_222_0.png)

### 图 5-6 FourHellos 程序中循环错误添加不需要的分号时的错误逻辑

在正常工作的循环体内，你可以通过多种方式更改循环控制变量的值。许多循环控制变量的值通过递增（即对其加数）来更改，如图 5-2 和 5-3 所示。其他循环通过减少（即递减）变量并测试其值是否仍大于某个基准值来控制。迭代次数预先确定的循环称为确定循环或计数循环。通常，循环控制变量的值不是通过算术更改的，而是通过用户输入更改的。也许你希望在用户表示希望继续时继续执行某项任务。在这种情况下，你在编写程序时不知道循环会执行两次、200 次还是一次也不执行。这种类型的循环是不定循环。

考虑一个显示银行余额并询问用户是否想查看一年利息累积后余额的程序。每次用户表示希望继续时，都会出现增加后的余额。当用户最终表示已足够时，程序结束。该程序显示在图 5-7 中，典型执行显示在图 5-8 中。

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
        while(response == 'Y')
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

### 图 5-7 LoopingBankBal 程序

图 5-7 所示的程序在响应为 Y 时继续显示银行余额。它也可以编写为在响应不是 N 时显示，例如 while (response != 'N')... 用户必须提供以停止循环的值（如 'Y' 或 'N'）称为哨兵值。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_223_0.png)

### 图 5-8 LoopingBankBal 程序的典型执行

在图 5-7 所示的程序中，循环控制变量是 response。它由第一个输入初始化，并使用 while(response == 'Y') 进行测试。如果用户输入的任何响应不是 Y，则循环体永远不会执行；相反，接下来要执行的语句显示 "Have a nice day!"。但是，如果用户输入 Y，则循环体内的所有五条语句都会执行。当前余额会显示，程序按利息增加余额

