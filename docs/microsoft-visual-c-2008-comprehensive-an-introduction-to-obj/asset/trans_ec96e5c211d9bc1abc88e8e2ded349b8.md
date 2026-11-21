

```csharp
using System;
public class UseCalcPay
{
    public static void Main()
    {
        double myHours = 37.5;
        double myRate = 12.75;
        double grossPay;
        grossPay = CalcPay(myHours, myRate);
        Console.WriteLine("I worked {0} hours at {1} per hour",
        myHours, myRate);
        Console.WriteLine("My gross pay is {0}",
        grossPay.ToString("C"));
    }
    public static double CalcPay(double hours, double rate)
    {
        double gross;
        gross = hours * rate;
        return gross;
    }
}
```

图 6-14 使用 CalcPay() 方法的程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_241_0.png)

图 6-15 UseCalcPay 程序的输出

作为另一个示例，假设你有一个名为 GetPrice() 的方法，其方法头如下：

```
double GetPrice(int itemNumber)
```

该方法接受一个整数项号并返回其价格。进一步假设，你希望提示用户从键盘输入一个项号，以便将其传递给 GetPrice() 方法。你可以从用户处获取值，将其存储在字符串中，将字符串转换为整数，将整数传递给 GetPrice() 方法，并将返回值存储在名为 price 的变量中，使用四五条独立语句，或者你可以编写以下内容：

```
price = GetPrice(Convert.ToInt32(Console.ReadLine()));
```

该语句包含对 `ReadLine()` 的方法调用，该调用位于对 `Convert.ToInt32()` 的方法调用之内，而后者又位于对 `GetPrice()` 的方法调用之内。当方法调用放置在其他方法调用内部时，这些调用是**嵌套方法调用**。当你编写包含三个嵌套方法调用的语句（如上一条语句）时，最内层的方法首先执行。其返回值随后用作中间方法的参数，而其返回值又用作外部方法的参数。嵌套方法调用的“嵌套深度”没有限制。

> **提示** 现在你已经了解如何编写接受参数的方法，你可能会猜到 `Console.ReadLine()` 方法的方法头是 `public static string ReadLine()`。你知道该方法返回一个字符串，并且你知道它不接受任何参数。

## 两个真相和一个谎言：编写返回值的方法

- 1. 方法最多只能向调用它的方法返回一个值。
- 2. 方法 `return` 语句中使用的数据类型必须与方法头中声明的返回类型相同。
- 3. 如果方法返回一个值并且你调用该方法，则必须将该值存储在与方法参数具有相同数据类型的变量中。

## 将数组传递给方法

在第 5 章中，你了解到可以声明数组来创建元素列表，并且可以以与使用同类型的任何单个变量相同的方式使用任何单个数组元素。也就是说，假设你按如下方式声明一个整数数组：

```
int[] someNums = new int[12];
```

随后你可以打印 `someNums[0]` 或给 `someNums[1]` 加一，就像对待任何整数一样。同样，你可以将单个数组元素传递给方法，方式与传递变量完全相同。

```csharp
using System;
public class PassArrayElement
{
    public static void Main()
    {
        int[] someNums = {10, 12, 22, 35};
        int x;
        Console.Write("\nAt beginning of Main() method.....");
        for(x = 0; x < someNums.Length; ++x)
            Console.Write("{0, 6}", someNums[x]);
        Console.WriteLine();
        MethodGetsOneInt(someNums[x]);
        Console.Write("At end of Main() method.........");
        for(x = 0; x < someNums.Length; ++x)
            Console.Write("{0, 6}", someNums[x]);
    }
    public static void MethodGetsOneInt(int oneVal)
    {
        Console.Write("In MethodGetsOneInt() {0}", oneVal);
        oneVal = 999;
        Console.WriteLine("   After change {0}", oneVal);
    }
}
```

图 6-16 PassArrayElement 程序

考虑图 6-16 中所示的程序。该程序创建一个包含四个整数的数组并打印它们。接下来，程序四次调用名为 MethodGetsOneInt() 的方法，依次传递每个数组元素。该方法打印传递的值，将数字更改为 999，然后再次打印该数字。最后，回到 Main() 方法，再次打印这四个数字。图 6-17 显示输出。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_243_0.png)

图 6-17 PassArrayElement 程序的输出

如图 6-17 所示，程序显示四个原始值，然后将每个值传递给 MethodGetsOneInt() 方法，在其中显示并将其更改为 999。在方法执行四次后，Main() 方法再次显示这四个值，表明它们未受 MethodGetsOneInt() 内赋值的影响。oneVal 变量是 MethodGetsOneInt() 方法的局部变量；因此，传递到方法中的变量所做的任何更改都不是永久的，也不会反映在 Main() 程序中声明的数组上。MethodGetsOneInt() 方法中的每个 oneVal 变量仅保存传递到方法中的数组元素的副本，而保存分配值 999 的 oneVal 变量仅在 MethodGetsOneInt() 方法执行期间存在。

与将单个数组元素传递给方法不同，你可以将整个数组作为参数传递。你通过在方法参数列表的数据类型后放置方括号来指示方法参数必须是数组。当你将数组传递给方法时，你在方法内对数组元素所做的更改是永久的；也就是说，它们会反映在发送到方法的原始数组中。数组（像所有对象一样，但与内置类型不同）是按引用传递的；也就是说，方法接收数组的实际内存地址并可以访问数组元素中的实际值。

> 提示
> 你可以在单个步骤中创建并将未命名数组传递给方法。例如，你可以编写以下内容：
> MethodThatAcceptsArray(new int[] { 45, 67, 89 });

图 6-18 中所示的程序创建一个包含四个整数的数组。打印整数后，整个数组在阴影语句中传递给名为 MethodGetsArray() 的方法。在方法头中，参数通过在参数类型后使用方括号声明为数组。在方法中，打印数字，这表明它们在进入方法时保留来自 Main() 的值，但随后将值 888 分配给每个数字。尽管 MethodGetsArray() 是一个 void 方法（意味着没有任何内容返回到 Main() 方法），但当程序在 Main() 方法中第二次打印数组时，所有值都已更改为 888，如图 6-19 所示。因为数组是按引用传递的，所以 MethodGetsArray() 方法“知道” Main() 中声明的数组的地址，并直接对在 Main() 方法中声明的原始数组进行更改。

你可以通过在方法头的数据类型后指示适当的维数来将多维数组传递给方法。例如，以下方法头分别接受二维 int 和 double 数组：

```
public static void displayScores(int[] scoresArray)
public static bool areAllPricesHigh(double[] prices)
```

对于交错数组，你可以在方法头的数据类型后插入适当数量的方括号。例如，以下方法头分别接受 int 和 double 的交错数组：

```
public static void displayIDs(int[][] idArray)
public static double computeTotal(double[][] prices)
```

> OTS
> 你可能已经看到，方法可以在数组传递给它们后更改它们。当你使用 Sort() 和 BinarySearch() 方法时，这些方法会更改数组内容。

> HOT
> 回想一下，在第 5 章中，你了解到二维数组是如何在计算机内存中存储的

