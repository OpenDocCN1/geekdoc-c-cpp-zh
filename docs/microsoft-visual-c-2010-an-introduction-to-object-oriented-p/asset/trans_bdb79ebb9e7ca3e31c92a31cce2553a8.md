

通过循环，总额被计算为其当前金额加上新购买金额。用户输入循环终止值 0 后，可以显示累计总额。图 5-17 显示了典型的程序执行情况。

```
using System;
public class TotalPurchase
{
    public static void Main()
    {
        double purchase;
        double total = 0;
        string inputString;
        const double QUIT = 0;
        Console.WriteLine("Enter purchase amount ");
        inputString = Console.ReadLine();
        purchase = Convert.ToDouble(inputString);
        while(purchase != QUIT)
        {
            total += purchase;
            Console.WriteLine("Enter next purchase amount, or " +
            QUIT + " to quit ");
            inputString = Console.ReadLine();
            purchase = Convert.ToDouble(inputString);
        }
        Console.WriteLine("Your total is {0}", total.ToString("C"));
    }
}
```

图 5-16 累加用户输入的总购买额的应用程序

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_234_0.png)

图 5-17 TotalPurchase 程序的典型执行

回顾第 2 章，表达式 total += purchase 使用简写的加且赋值运算符，且等同于 total = total + purchase。加且赋值运算符在保持运行总额时最常被使用。

在图 5-16 的应用程序中，用于累加的 total 变量在循环开始前设置为 0 非常重要。如果不这样做，程序将无法编译。当 total 未初始化时，它可能持有任何值。该值可能碰巧为 0，但也可能是恰好位于 total 内存地址的任何其他值。（例如，碰巧它可能持有 1000，那么你的总额就会高出 1000 美元。）未知值称为垃圾值。C# 编译器通过要求你提供起始值来防止你看到错误的总额；C# 不会使用存储在未初始化内存位置的碰巧存在的垃圾值。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_235_0.png)

> 在图 5-16 的应用程序中，total 变量必须初始化为 0，但 purchase 变量未初始化。许多程序员会说，初始化这个变量没有意义，因为无论你提供什么起始值，该值都可能在变量被使用之前被第一个输入语句更改。从风格上讲，如果初始化值从未被使用，本书将不会初始化变量；这样做可能会误导你认为起始值有某种用途。

## 累加总额

- 1. 累加总额时，会向表示总额的变量中加 1。
- 2. 用于保存总额的变量必须在用于累加总额之前设置为 0。
- 3. C# 编译器不允许在未初始化的变量中累加总额。

## 提高循环性能

无论你决定在应用程序中使用 while、for 还是 do...while 循环，都可以通过确保循环不包含不必要的操作或语句来提高循环性能。例如，假设一个循环应在 x 小于两个整数 a 和 b 的和时执行。该循环可以写成：

```
while(x < a + b)
    // Loop body
```

如果此循环执行 1000 次，则表达式 a + b 会被计算 1000 次。相反，如果你使用以下代码，结果相同，但算术运算只执行一次：

```
int sum = a + b;
while(x < sum)
    // loop body
```

当然，如果 a 或 b 在循环体中被更改，则每次循环迭代都必须重新计算和。然而，如果 a 和 b 的和在循环开始前是固定的，那么以第二种方式编写代码效率要高得多。

另一个示例，假设你需要在循环中使用一个临时变量来进行某些计算。循环可以写成如下形式：

```
while(x < LIMIT)
{
    int tempTotal = a + b;
    // more statements here
}
```

当你在循环中声明类似 tempTotal 的变量时，它仅在循环期间存在；也就是说，它仅存在直到循环的右花括号。每次循环执行时，该变量都会被重新创建。更高效的解决方案是在循环外声明该变量，如下所示：

```
int tempTotal;
while(x < LIMIT)
{
    tempTotal = a + b;
    // more statements here
}
```

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_236_0.png)

随着你继续学习编程，你会发现许多可以使程序更高效的情况。你应始终留意改进程序性能的方法。

一些程序员使用 break 和 continue 语句来退出循环。break 语句退出最近的封闭 switch、while、do、for 或 foreach 语句。continue 语句开始最近的封闭 while、do、for 或 foreach 语句所包含循环的新迭代。集体而言，break 和 continue 是跳转语句，因为它们导致程序逻辑“跳出”逻辑结构中的正常控制流。使用跳转语句（switch 结构除外）几乎总是会使你的程序更加混乱，因此不推荐使用。然而，你可能会在他人编写的程序中看到跳转语句。

## 提高循环性能

- 1. 你可以通过确保循环不包含不必要的操作或语句来提高循环性能。
- 2. 你可以通过在循环外声明临时变量而不是不断重新声明它们来提高循环性能。
- 3. 你可以通过省略循环控制变量的初始化来提高循环性能。

错误的语句是 #3。每个循环都必须初始化循环控制变量。

## GUI 程序中的循环问题

在 GUI 应用程序的方法中使用循环与在控制台应用程序中使用循环无区别；你可以在两种类型的程序中以相同的方式使用 while、for 和 do...while 语句。例如，图 5-18 显示了一个 GUI 窗体，它提示用户输入一个数字，然后显示相应次数的“Hello”。左侧图像显示程序启动时的窗体，右侧图像显示用户输入值并单击按钮后的输出。图 5-19 显示了 greetingsButton_Click() 方法中的代码。当用户单击 greetingsButton 时，从窗体上的 TextBox 中提取一个整数。然后，for 循环将“Hello”和换行符追加到 outputLabel 的 Text 属性中，次数正确。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_238_0.png)

图 5-18 Greetings 窗体在启动时以及用户输入数字并单击按钮后的状态

```
private void greetingsButton_Click(object sender, EventArgs e)
{
    int numGreetings = Convert.ToInt32(greetingsTextBox.Text);
    int count;
    for (count = 0; count < numGreetings; ++count)
        outputLabel.Text += "Hello\n";
}
```

图 5-19 ManyHellosGUI 应用程序中的 greetingsButton_Click() 方法

事件驱动程序有时比其对应的控制台应用程序需要更少的编码循环，因为在事件驱动程序中，某些事件是由程序运行时用户的操作决定的，而不是由程序员预先编码决定的。你可以编写一个事件驱动程序，使操作在用户继续做出适当选择时持续进行。取决于应用程序，这种隐式循环的哨兵值可能在用户单击指示“退出”的按钮或单击承载应用程序的窗体上的关闭按钮时出现。

例如，图 5-20 显示了一个控制银行余额应用程序的窗体，该应用程序类似于本章前面图 5-7 中所示的应用程序。图的左侧显示窗体在

