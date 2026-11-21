

- 4. C# 首先在 MethodC() 中查找 catch 块。

- 5. 如果不存在，则 C# 在 MethodB() 中查找相同内容。

- 6. 如果 MethodB() 没有针对该 Exception 的 catch 块，则 C# 查看 MethodA()。

- 7. 如果 MethodA() 未捕获该 Exception，则程序终止，操作系统显示错误消息。

通过调用方法链传递 Exception 的系统称为 **传播异常**。它具有很大优势，因为它允许你的方法更恰当地处理 Exceptions。但是，使用多个类的程序会使程序员难以定位 Exception 的原始来源。

你已经使用了 Message 属性来获取关于 Exception 的信息。另一个有用的 Exception 属性是 StackTrace 属性。当你捕获 Exception 时，可以显示 StackTrace 的值，以提供调用堆栈中的方法列表，从而确定 Exception 的位置。

StackTrace 属性可以是一个有用的调试工具。当程序突然停止时，发现发生 Exception 的方法很有帮助。通常，你不希望在完成的程序中显示 StackTrace 属性；典型用户对出现的晦涩消息没有兴趣。但是，在开发程序时，使用 StackTrace 可以帮助你诊断程序问题。

## 使用 StackTrace 的案例研究

作为 StackTrace 何时有用的示例，请考虑图 11-22 中的 Tax 类。假设你的公司已创建或购买此类，以便轻松计算所售产品的税率。为简单起见，假设仅适用两种税率——销售额 $20 或以下为 6%，销售额超过 $20 为 7%。Tax 类对任何编写涉及产品销售程序的人都很有用，但有一个缺陷：在阴影语句中，较高税率的下标错误地设置为 2 而不是 1。如果此类与下一语句中的 taxRate 数组一起使用，则会越界。

```csharp
class Tax
{
    private static double[] taxRate = {0.06, 0.07};
    private static double CUTOFF = 20.00;
    public static double DetermineTaxRate(double price)
    {
        int subscript;
        double rate;
        if(price <= CUTOFF)
            subscript = 0;
        else
            subscript = 2;
        rate = taxRate[subscript];
        return rate;
    }
}
```

图 11-22 Tax 类

假设你的公司还创建了一个修订的 PriceList 类，如图 11-23 所示。此类与图 11-17 中的类类似，但包含税务计算，并在阴影语句中调用 DetermineTaxRate() 方法。

```csharp
class PriceList
{
    private static double[] price = {15.99, 27.88, 34.56, 45.89};
    public static void DisplayPrice(int item)
    {
        double tax;
        double total;
        double pr;
        pr = price[item];
        tax = pr * Tax.DetermineTaxRate(pr);
        total = pr + tax;
        Console.WriteLine("The total price is " +
            total.ToString("C"));
    }
}
```

图 11-23 包含对 Tax 类方法 DetermineTaxRate() 调用的 PriceList 类

假设你编写图 11-24 所示的应用程序。你的应用程序类似于本章前面的价目表应用程序，包括对 PriceList.DisplayPrice() 的调用。与 PriceListApplication1 和 PriceListApplication2 一样，你的新程序尝试数据输入和显示语句，然后捕获异常。当你使用已知良好的项目编号运行程序时，如图 11-25 所示，你会惊讶地看到 catch 块中编码的阴影“Error！”消息。在之前使用 PriceList.DisplayPrice() 的示例中，使用项目编号 1 将导致程序成功执行。

当你编译图 11-24 中的程序时，会收到警告：变量 e 已声明但从未使用。如果从 catch 块中省略名称 e，应用程序将完全相同地执行。

```csharp
using System;
public class PriceListApplication3
{
   public static void Main()
   {
      int item;
      try
      {
         Console.Write("Enter an item number >> ");
         item = Convert.ToInt32(Console.ReadLine());
         PriceList.DisplayPrice(item);
      }
      catch(Exception e)
      {
         Console.WriteLine("Error!");
      }
   }
}
```

图 11-24 PriceListApplication3 类

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_539_0.png)

图 11-25 用户输入 1 作为项目编号时 PriceListApplication3 程序的执行

为尝试发现导致“Error！”消息的原因，可以按如下方式替换写入该消息的语句：
Console.WriteLine(e.Message);
但是，使用此修改执行程序时，你会收到图 11-26 所示的输出，指示索引超出数组范围。你感到困惑，因为你知道 1 是 price 数组的有效项目编号，不应被视为越界。

当将显示 e.Message 的语句添加到价目表程序中时，编译程序时不再出现 e 未使用的警告。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_540_0.png)

图 11-26 在 catch 块中显示 e.Message 的修改后价目表应用程序的执行

最后，你决定将 catch 块语句中的 WriteLine() 参数替换为 StackTrace 调用，如下所示：

```csharp
Console.WriteLine(e.StackTrace);
```

输出如图 11-27 所示。你可以从方法列表中看到，你的应用程序中的错误来自 PriceList.DisplayPrice()，而它又来自 Tax.DetermineTaxRate()。你可能甚至没有考虑到 Tax 类可能是问题的根源。如果你在小型组织工作，可以自行查看代码并修复它。如果你在大型组织工作，或从外部供应商处购买了该类，可以联系创建该类的程序员寻求帮助。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_540_1.png)

图 11-27 在 catch 块中显示 e.StackTrace 的修改后价目表应用程序的执行

本示例中的类较小，以帮助你轻松跟进讨论。但是，功能完备的应用程序可能包含更多类，而这些类又包含更多方法，因此使用 StackTrace 将越来越有益。

你可能会发现，在测试程序时在程序中战略性地定位 StackTrace 调用很有用，然后在程序完成时将其删除或注释掉。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_540_2.png)

## 调用堆栈中的异常跟踪

- 1. 计算机存储系统在一系列方法调用后必须返回的位置列表的内存位置称为堆栈跟踪。
- 2. 如果方法抛出 Exception 且未捕获，则 Exception 会抛给调用出错方法的方法。
- 3. 当你捕获 Exception 时，可以打印 StackTrace 的值以显示调用堆栈中的方法列表，从而确定 Exception 的位置。

## 创建自己的 Exception 类

C# 提供了 100 多个可在程序中抛出的 Exception 类别。但是，C# 的创建者无法预测你编写的程序中可能成为 Exception 的每种条件。例如，当银行余额为负数或外部方尝试访问你的电子邮件帐户时，你可能想要声明一个 Exception。大多数组织对特殊数据都有特定规则，例如“员工编号不得超过三位数”或“时薪不得低于法定最低工资”。当然，你可以使用 if 语句处理这些潜在错误情况，但你也可以创建自己的 Exceptions。

> C# 文档建议将所有 Exception 消息创建为语法正确、以句号结尾的完整句子。

要创建可抛出的自己的 Exception，可以扩展 ApplicationException 类（它是 Exception 的子类），也可以扩展 Exception。如前面章节中所见，Microsoft 对此事的建议随着时间的推移而有所变化。尽管你可能会在其他人编写的类中看到对 ApplicationException 的扩展，但当前建议是简单地从 Exception 派生自己的类。无论哪种方法都会产生可运行的程序。

图 11-28 显示了扩展 Exception 的 NegativeBalanceException 类。此类将适当的字符串消息传递给其父类的构造函数。如果你创建一个 Exception 并显示其

