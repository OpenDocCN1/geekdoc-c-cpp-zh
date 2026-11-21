

```csharp
using System;
public class MilesPerGallon3
{
    public static void Main()
    {
        int milesDriven;
        int gallonsOfGas;
        int mpg;
        try
        {
            Console.Write("Enter miles driven ");
            milesDriven = Convert.ToInt32(Console.ReadLine());
            Console.Write("Enter gallons of gas purchased ");
            gallonsOfGas = Convert.ToInt32(Console.ReadLine());
            mpg = milesDriven / gallonsOfGas;
        }
        catch (Exception e)
        {
            mpg = 0;
            Console.WriteLine(e.ToString());
        }
        Console.WriteLine("You got {0} miles per gallon", mpg);
    }
}
```

图 9-6 MilesPerGallon3 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_404_0.png)

图 9-7 MilesPerGallon3 程序的执行

异常类还包含名为 Message 的属性，该属性包含关于异常的有用信息。例如，图 9-8 中的程序与 MilesPerGallon3 程序仅有两处阴影更改：类名以及在 catch 块中显示错误消息的语句中使用 Message 属性。该程序产生图 9-9 所示的输出。e.Message 的值是一个字符串，与 ToString() 方法返回值的第二部分相同。你可以推测，MilesPerGallon3 中使用的 DivideByZeroException 类的 ToString() 方法从两部分构建其字符串：GetType() 方法的返回值（指示类名）和 Message 属性的返回值。

```csharp
using System;
public class MilesPerGallon4
{
   public static void Main()
   {
      int milesDriven;
      int gallonsOfGas;
      int mpg;
      try
      {
         Console.Write("Enter miles driven ");
         milesDriven = Convert.ToInt32(Console.ReadLine());
         Console.Write("Enter gallons of gas purchased ");
         gallonsOfGas = Convert.ToInt32(Console.ReadLine());
         mpg = milesDriven / gallonsOfGas;
      }
      catch (Exception e)
      {
         mpg = 0;
         Console.WriteLine(e.Message);
      }
      Console.WriteLine("You got {0} miles per gallon", mpg);
   }
}
```

图 9-8 MilesPerGallon4 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_405_0.png)

图 9-9 MilesPerGallon4 程序的执行

## 使用异常类的 ToString() 方法和 Message 属性：两个真相和一个谎言

- 程序中 try 块内生成的任何异常都会由具有异常类型参数的 catch 块捕获。
- 异常类重写了 Object 类的 Description() 方法，以提供描述性错误消息，因此用户可以收到关于抛出的任何异常性质的精确信息。
- 异常类包含名为 Message 的属性，该属性包含关于异常的有用信息。

## 捕获多个异常

你可以在 try 块中放置所需的任意多条语句，并且可以捕获所需的任意多个不同的异常。如果尝试多条语句，只有第一个生成错误的语句会抛出异常。一旦发生异常，逻辑就会转移到 catch 块，从而使 try 块中其余语句不执行。

当存在多个 catch 块时，它们会按顺序检查，直到找到与发生的异常匹配的块。匹配的 catch 块随后执行，其余每个 catch 块都被跳过。

例如，考虑图 9-10 中的程序。TwoErrors 类中的 Main() 方法可能抛出两种类型的异常——DivideByZeroException 和 IndexOutOfRangeException。（当数组下标不在允许范围内时会发生 IndexOutOfRangeException。在 TwoErrors 程序中，数组只有三个元素，但 13 被用作下标。）

TwoErrors 类声明三个整数和一个包含三个元素的整数数组。在 Main() 方法中，try 块执行，在 try 块中的第一条语句处，因为除法问题中的 denom 为零而发生异常。try 块被放弃，控制权转移到第一个 catch 块。除以零会导致 DivideByZeroException，并且因为第一个 catch 块接收该类型的异常，所以消息“In first catch block”会随异常的 Message 值一起出现。在此示例中，第二条 try 语句从未尝试，第二个 catch 块被跳过。图 9-11 显示输出。

如果你反转 TwoErrors 程序中 try 块内的两条语句，过程会发生变化。如果你使用以下 try 块，除以零不会发生，因为无效的数组访问会先抛出异常：

```csharp
try
{
   result = array[num]; // New first try
   result = num / denom; // Old first try
}
```

```csharp
using System;
public class TwoErrors
{
    public static void Main()
    {
        int num = 13, denom = 0, result;
        int[] array = {22, 33, 44};
        try
        {
            result = num / denom; // First try
            result = array[num]; // Second try
        }
        catch (DivideByZeroException error)
        {
            Console.WriteLine("In first catch block: ");
            Console.WriteLine(error.Message);
        }
        catch (IndexOutOfRangeException error)
        {
            Console.WriteLine("In second catch block: ");
            Console.WriteLine(error.Message);
        }
    }
}
```

图 9-10 带有两个 catch 块的 TwoErrors 程序

![](img/eb7f478c8faf5839c481ed4df6f56c8b_407_0.png)

图 9-11 TwoErrors 程序的输出

try 块中的新第一条语句尝试访问三元素数组的第 13 个元素，因此它会抛出 IndexOutOfRangeException。try 块被放弃，第一个 catch 块被检查并被发现不合适，因为异常是错误的类型——它不是 DivideByZeroException 对象。程序逻辑继续到第二个 catch 块，其 IndexOutOfRangeException 参数类型与抛出的异常匹配。因此，会显示消息“In second catch block”和异常的 Message 值。图 9-12 显示输出。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_408_0.png)

图 9-12 当 try 块中语句位置反转时 TwoErrors 程序的输出

有时，无论发生哪种类型的异常，你都希望执行相同的代码。例如，在图 9-10 的 TwoErrors 程序中，两个 catch 块各打印一条唯一消息。相反，你可能希望 DivideByZeroException catch 块和 IndexOutOfRangeException catch 块都只使用抛出异常的 Message 字段。因为 DivideByZeroExceptions 和 IndexOutOfRangeExceptions 都是异常的子类，你可以按图 9-13 所示重写 TwoErrors 类，并且只包含一个捕获任何类型异常的异常 catch 块。

```csharp
using System;
public class TwoErrors2
{
    public static void Main()
    {
        int num = 13, denom = 0, result;
        int[] array = {22, 33, 44};
        try
        {
            result = num / denom; // First try
            result = array[num]; // Second try
        }
        catch (Exception error)
        {
            Console.WriteLine(error.Message);
        }
    }
}
```

图 9-13 带有一个 catch 块的 TwoErrors2 类

作为使用单个 catch 块处理多个需要相同操作的异常类型的替代方案（如图 9-13 所示），你可以创建一个类，使其具有单独的 catch 块，每个 catch 块都调用包含该操作的相同方法。

图 9-13 中的 catch 块接受的异常类型比可能导致错误的 try 语句抛出的类型更通用，因此通用 catch 块可以充当“捕获全部”块。也就是说，当发生除法算术错误或数组错误时，抛出的错误在 catch 块中会被“提升”为异常错误。通过继承，DivideByZeroExceptions 和 IndexOutOfRangeExceptions 都是异常。

> NOTE 如前所述，Microsoft 建议 catch 块不应处理一般异常。他们说，如果你无法预测异常的所有可能原因，并确保恶意代码无法利用由此产生的应用程序状态，则应允许应用程序终止，而不是处理异常。

尽管一段代码可以抛出任意数量的异常类型，但许多开发者认为，一个块或方法抛出超过三四种类型是不良风格。如果确实如此，则以下条件之一可能为真：

- 也许代码块或方法试图完成过多不同的任务，应将其拆分为更小的块或方法。
- 也许抛出的异常类型过于具体，应将其概括，如图 9-13 中的 TwoErrors2 程序所示。另一个示例，DivideByZeroExceptions 和 OverflowExceptions（在某些算术结果过大时发生）都是 ArithmeticException 类（本身是异常类的子类）的子类。如果方法抛出这两个子类异常类型，并且你希望（例如）在任一情况下将结果设置为 0，那么捕获一个超类异常类型就足够了，而且更清晰。

在 try 块后列出多个 catch 块时，必须小心不要让某些 catch 块变得不可达。不可达块包含在任何情况下都永远不会执行的语句，因为程序逻辑“无法到达那里”。例如，如果连续的 catch 块分别捕获 DivideByZeroException 和“普通”异常，则 DivideByZeroException 错误会导致第一个 catch 执行，而其他异常会“落入”到更通用的异常 catch。但是，如果你反转 catch 块的顺序（使捕获更通用异常对象的 catch 块排在前面），则表示即使 DivideByZeroExceptions 也应由异常 catch 捕获。DivideByZeroException catch 块是不可达的，因为更通用的异常 catch 块挡在它前面，因此该类无法编译。图 9-14 显示第二个 catch 块不可达的程序，图 9-15 显示尝试编译此程序时生成的错误消息。

> NOTE 程序员也将不可达代码称为死代码。

