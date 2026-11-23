

现在你的 try 块如下所示：

```
try
{
    // code for normal execution

    if (Overflow == true)
    {
        throw new OverflowException();
    }

    // more processing

    if (OutOfBounds == true)
    {
        throw new IndexOutOfRangeException();
    }

    // otherwise continue normal execution
}
catch (OverflowException ex)
{
    // error handling for the overflow error condition
}
catch (IndexOutOfRangeException ex)
{
    // error handling for the index out of range error condition
}
finally
{
    // clean up
}
```

到目前为止，这可能看起来与你很久以前使用过的 Visual Basic 6 On Error GoTo 语句所能做的差别不大（也许不同之处在于代码的不同部分被分开了），但 C# 为错误处理提供了一种功能更强大、更灵活的机制。

这是因为你可以在 try 块内的多个方法调用中嵌套 throw 语句，但当执行流进入这些其他方法时，同一个 try 块仍然适用。如果计算机遇到 throw 语句，它会立即沿堆栈上的所有方法调用向上回溯，寻找包含的 try 块的结束和相应 catch 块的开始。在此过程中，中间方法调用中的所有局部变量都将正确超出作用域。这使得 try ... catch 架构非常适合本节开头描述的情况，即错误发生在嵌套于 15 或 20 个方法调用内的方法调用中，并且处理必须立即停止。

从这段讨论中你大概可以明白，try 块在控制代码执行流方面可以发挥非常重要的作用。但是，重要的是要理解，异常是用于处理异常情况的，因此才有这个名称。你不希望将它们用作控制何时退出 do...while 循环的方式。

## 实现多个 Catch 块

了解 try ... catch ... finally 块在实际中如何工作的最简单方法是通过几个示例。第一个示例名为 SimpleExceptions。它会反复要求用户输入一个数字，然后显示它。但是，为了本示例的目的，请想象该数字必须在 0 到 5 之间；否则，程序将无法正确处理该数字。因此，如果用户输入的内容超出此范围，你将抛出一个异常。

然后程序会继续要求输入更多数字进行处理，直到用户直接按下 Enter 键而不输入任何内容为止。

> 应当注意，这段代码并未提供使用异常处理的良好示例。如前所述，异常的理念是它们用于处理异常情况。用户总是在输入一些愚蠢的内容，因此这种情况实际上并不算异常。通常，你的程序会通过执行现实性检查来处理错误的用户输入，如果出现问题，会要求程序重新输入。但是，在一个你可以花几分钟读完的小示例中，要产生异常情况是很困难的！因此，我们暂时容忍这种不良做法来演示异常的工作原理。接下来的示例将展示更现实的情况。

SimpleExceptions 的代码如下所示：

```
using System;
namespace Wrox.ProCSharp.AdvancedCSharp
{
public class MainEntryPoint
{
public static void Main()
{
while (true)
{
try
{
string userInput;
Console.Write("Input a number between 0 and 5 " +
"(or just hit return to exit): ");
userInput = Console.ReadLine();
if (userInput == "")
{
break;
}
int index = Convert.ToInt32(userInput);
if (index < 0 || index > 5)
{
throw new IndexOutOfRangeException(
"You typed in " + userInput);
}
Console.WriteLine("Your number was " + index);
}
catch (IndexOutOfRangeException ex)
{
Console.WriteLine("Exception: " +
"Number should be between 0 and 5. (0)", ex.Message);
}
catch (Exception ex)
{
Console.WriteLine("An exception was thrown. Message was: {0}", ex.Message);
}
finally
{
Console.WriteLine("Thank you");
}
} } } }
```

代码片段 SimpleExceptions.cs

这段代码的核心是一个 while 循环，它会不断使用 Console.ReadLine() 来请求用户输入。ReadLine() 返回 string，因此你的第一个任务是使用 System.Convert.ToInt32() 将其转换为 int。System.Convert 类包含各种用于执行数据转换的有用方法，并提供了 int.Parse() 方法的替代方案。一般来说，System.Convert 包含用于执行各种类型转换的方法。请回顾，C# 编译器将 int 解析为 System.Int32 基类的实例。

> 还值得指出的是，传递给 catch 块的参数的作用域限定在该 catch 块内——这就是为什么你可以在前面的代码中连续的 catch 块中使用相同的参数名 ex。

在前面的示例中，你还会检查空字符串，因为这是退出 while 循环的条件。请注意，break 语句实际上会跳出包含的 try 块以及 while 循环，因为这是有效的行为。当然，当执行跳出 try 块时，finally 块中的 Console.WriteLine() 语句会被执行。虽然这里你只是显示一条问候语，但更常见的是，你会使用此方法执行关闭文件句柄和释放其他类型资源等任务。在 finally 块中存储计算值后，执行将继续进入 while 循环右花括号之后的下一条语句，而不是 finally 块。但是，在本示例中，你会循环回到 while 循环的开头，并再次进入 try 块（除非 finally 块是由于执行 while 循环中的 break 语句而进入的，在这种情况下，你只是退出 while 循环）。

接下来，你检查异常条件：

```
if (index < 0 || index > 5)
{
   throw new IndexOutOfRangeException("You typed in " + userInput);
}
```

抛出异常时，你需要选择要抛出哪种类型的异常。虽然 System.Exception 类可用，但它仅旨在作为基类。将此类的实例作为异常抛出被视为不良编程实践，因为它不传达有关错误条件性质的任何信息。相反，.NET Framework 包含许多其他从 System.Exception 派生的异常类。每个类都与特定类型的异常条件相匹配，你也可以自由定义自己的异常类。其理念是，通过抛出与特定错误条件相匹配的类的实例，尽可能提供有关特定异常条件的信息。在前面的示例中，System.IndexOutOfRangeException 是该情况下的最佳选择。IndexOutOfRangeException 有多个构造函数重载。示例中选择的那个接受一个字符串，用于描述错误条件。或者，你可以选择定义自己的自定义 Exception 对象，用于在应用程序的上下文中描述错误条件。

假设用户随后输入了一个不在 0 到 5 之间的数字。if 语句会捕获这一点，并实例化并抛出一个 IndexOutOfRangeException 对象。此时，计算机会立即退出 try 块，并查找处理 IndexOutOfRangeException 的 catch 块。它遇到的第一个 catch 块是：

```
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine("Exception: Number should be between 0 and 5. (0)", ex.Message);
}
```

因为这个 catch 块接受适当类的参数，所以异常实例会被传递给 catch 块并执行。在这种情况下，你会显示一条错误消息和 Exception.Message 属性（它对应于你传递给 IndexOutOfRangeException 构造函数的字符串）。执行这个 catch 块后，控制权会切换到 finally 块，就像没有发生异常一样。

请注意，在示例中，你还提供了另一个 catch 块：

```
catch (Exception ex)
{
    Console.WriteLine("An exception was thrown. Message was: {0}", ex.Message);
}
```

这个 catch 块也能够处理 IndexOutOfRangeException，但由于此类异常已经会被前面的 catch 块捕获，所以不会执行。对基类的引用也可以引用从它派生的任何类的实例，而所有异常都派生自 System.Exception。那么，为什么不执行这个 catch 块呢？答案是，编译器只执行它在可用 catch 块列表中找到的第一个合适的 catch 块。那么，这个第二个 catch 块为什么还存在呢？嗯，try 块覆盖的不仅仅是你的代码。在块内部，你实际上对 System 命名空间中的方法进行了三次单独的调用（Console.ReadLine()、Console.WriteLine() 和 Convert.ToInt32()），这些方法中的任何一个都可能抛出异常。

如果你输入的不是数字——比如说 a 或 hello——Convert.ToInt32() 方法会抛出 System.FormatException 类的异常，以指示传递给 ToInt32() 的字符串不在可以转换为 int 的格式中。当这种情况发生时，计算机会通过方法调用进行回溯，寻找可以处理此异常的处理程序。你的第一个 catch 块（接受 IndexOutOfRangeException 的那个）不行。计算机随后查看第二个 catch 块。这个可以，因为 FormatException 派生自 Exception，因此可以将 FormatException 实例作为参数传递到这里。

该示例的结构实际上非常典型，适用于有多个 catch 块的情况。你从设计用于捕获非常特定错误条件的 catch 块开始。然后，你以更通用的块结束，这些块将涵盖你未编写特定错误处理程序的任何错误。确实，catch 块的顺序很重要。如果你将前面两个块的顺序颠倒，代码将无法编译。因为第二个 catch 块无法到达（Exception catch 块处理所有内容），编译器会标记明显的 catch 块应采用最细粒度的可用选项，并以最通用的选项结束。

现在你已经分析了示例的代码，可以运行它了。以下输出说明了不同输入时发生的情况，并演示了 IndexOutOfRangeException 和 FormatException 都被抛出：

```
SimpleExceptions
Type your number
Input a number between 0 and 5 (or just hit return to exit)>4
Your number was 4
Thank you
Input a number between 0 and 5 (or just hit return to exit)>0
Your number was 0
Thank you
Input a number between 0 and 5 (or just hit return to exit)>10
```

