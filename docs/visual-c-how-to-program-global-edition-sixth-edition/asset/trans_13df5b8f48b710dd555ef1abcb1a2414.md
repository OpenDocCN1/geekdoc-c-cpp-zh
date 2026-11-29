

按方法逐一查看异常。堆栈跟踪可帮助您调试程序。错误消息的第一行指明发生了 DivideByZeroException。当程序将整数除以 0 时，CLR 会抛出 DivideByZeroException（命名空间 System）。异常后的文本“Attempted to divide by zero”是一条错误消息，指明发生此异常的原因。整数运算中不允许除以零。2

```
DivideByZeroNoExceptionHandling.Main
```

包含代码的文件的位置和名称

```
C:\Users\PaulDeitel\Documents\examples\ch13\Fig13_01\
DivideByZeroNoExceptionHandling\
DivideByZeroNoExceptionHandling\
DivideByZeroNoExceptionHandling.cs
```

以及行号

```
: line 18
```

异常发生的位置。（类 DivideByZeroNoExceptionHandling 未在命名空间中声明，因此此示例的堆栈跟踪中在类名之前不显示命名空间。）

在此示例中，堆栈跟踪指示 DivideByZeroException 发生在程序执行 Main 方法的第 18 行时。堆栈跟踪中的第一个“at”行指示异常的抛出点（即异常最初发生的位置，也就是 Main 中的第 18 行）。这些信息使您可以轻松查看是哪个方法调用导致了异常。堆栈跟踪中后续的“at”行指示为了到达程序中的抛出点，进行了哪些方法调用。

### 13.2.2 输入非数字分母

在第三个示例执行中，用户将字符串“hello”作为分母输入。这会导致 FormatException，并显示另一个堆栈跟踪。我们之前从用户处读取数值的示例假设用户会输入整数值，但也可能输入非整数值。例如，当 int.Parse 接收到不表示有效整数的字符串时，会发生 FormatException（命名空间 System）。从堆栈跟踪中的最后一个“at”行开始，我们可以看到异常在 Main 方法的第 15 行被检测到。堆栈跟踪还显示导致抛出异常的其他方法：

- Main 调用了 Int32.Parse——请记住，int 只是 Int32 的别名，
- Int32.Parse 调用了方法 Number.ParseInt32，且
- Number.ParseInt32 调用了 Number.StringToNumber。

- 2. 对浮点值进行除以零操作是允许的，其结果为无穷大值——由常量 Double.PositiveInfinity 或常量 Double.NegativeInfinity 表示，具体取决于分子是正还是负。这些值显示为 Infinity 或 -Infinity。如果分子和分母均为零，则计算结果为常量 Double.NaN（“不是数字”），当计算结果未定义时返回此值。

抛出点发生在 Number.StringToNumber 中，如堆栈跟踪中的第一个“at”行所示。请注意，堆栈跟踪的实际文本取决于您的区域设置。

### 13.2.3 未处理的异常将终止应用

在图 13.1 的示例执行中，当发生未处理的异常并显示堆栈跟踪时，程序将终止。但并非总是如此——有时即使发生了异常并显示了堆栈跟踪，程序也可能继续执行。在这种情况下，应用可能会产生错误的结果。下一节演示了如何处理异常，以使程序能够运行至完成。

## 13.3 示例：处理 DivideByZeroExceptions 和 FormatExceptions

现在，让我们考虑一个异常处理的简单示例。图 13.2 中的应用使用异常处理来处理可能出现的某些 DivideByZeroExceptions 和 FormatExceptions。该应用从用户处读取两个整数（第 18–21 行）。假设用户提供整数作为输入，并且未将 0 指定为除法的分母，则第 25 行执行除法。第 28–29 行显示结果。但是，如果用户输入非整数值或将 0 作为分母提供，则会发生异常。此程序演示了如何捕获和处理此类异常——在此示例中，显示错误消息并允许用户输入另一组值。

```
// Fig. 13.2: DivideByZeroExceptionHandling.cs
// FormatException and DivideByZeroException handlers.
using System;

class DivideByZeroExceptionHandling
{
   static void Main(string[] args)
   {
      var continueLoop = true; // determines whether to keep looping

      do
      {
         // retrieve user input and calculate quotient
         try
         {
            // int.Parse generates FormatException
            // if argument cannot be converted to an integer
            Console.Write("Enter an integer numerator: ");
            var numerator = int.Parse(Console.ReadLine());
            Console.Write("Enter an integer denominator: ");
            var denominator = int.Parse(Console.ReadLine());

            // division generates DivideByZeroException
            // if denominator is 0
            var result = numerator / denominator;

// display result
Console.WriteLine(
    $"\nResult: {numerator} / {denominator} = {result}");
continueLoop = false;
}
catch (FormatException formatException)
{
    Console.WriteLine($"\n{formatException.Message}");
    Console.WriteLine(
        "You must enter two integers. Please try again.\n");
}
catch (DivideByZeroException divideByZeroException)
{
    Console.WriteLine($"\n{divideByZeroException.Message}");
    Console.WriteLine(
        "Zero is an invalid denominator. Please try again.\n");
}
} while (continueLoop);
}
}
```

```
Please enter an integer numerator: 100
Please enter an integer denominator: 7
Result: 100 / 7 = 14
```

```
Enter an integer numerator: 100
Enter an integer denominator: 0
Attempted to divide by zero.
Zero is an invalid denominator. Please try again.
Enter an integer numerator: 100
Enter an integer denominator: 7
Result: 100 / 7 = 14
```

```
Enter an integer numerator: 100
Enter an integer denominator: hello
Input string was not in a correct format.
You must enter two integers. Please try again.
Enter an integer numerator: 100
Enter an integer denominator: 7
Result: 100 / 7 = 14
```

### 图 13.2 FormatException 和 DivideByZeroException 处理程序。（第 2 部分，共 2 部分。）

### 示例输出

在讨论程序细节之前，让我们先考虑图 13.2 中的示例输出。第一个示例输出显示一次成功的计算，用户输入分子 100 和分母 7。结果（14）是 int，因为整数除法始终产生 int 结果。第二个示例输出演示了尝试除以零的结果。在整数运算中，CLR 会测试除以零，如果分母为零，则生成 DivideByZeroException。程序检测到异常并显示一条错误消息，指明尝试除以零。最后一个示例输出描绘了输入非 int 值的结果——在此示例中，用户将字符串 "hello" 作为分母输入。程序尝试使用方法 int.Parse（第 19 和 21 行）将输入字符串转换为 int。如果参数无法转换为 int，则该方法会抛出 FormatException。程序捕获异常并显示一条错误消息，指明用户必须输入两个 int。

### 将字符串转换为整数的另一种方法

验证输入的另一种方法是使用 int.TryParse 方法，如果可能，该方法将字符串转换为 int 值。与 int.Parse 类似，每个数值简单类型都有一个 TryParse 方法。TryParse 需要两个参数——一个是要分析的字符串，另一个是存储转换后值的变量。该方法返回一个 bool 值，仅当字符串成功转换为 int 时才为 true。否则，TryParse 将值 0 分配给第二个参数——该参数按引用传递，以便 TryParse 可以修改其值。

> 错误预防提示 13.1
> 方法 TryParse 可用于在代码中验证输入，而不是允许代码抛出异常——通常更倾向于使用此技术。

### 13.3.1 将代码包含在 try 块中

现在我们来考虑产生示例输出窗口中所示结果的用户交互和控制流。第 14–31 行定义了一个 try 块，用于包含可能抛出异常的代码，以及在发生异常时将被跳过的一些代码。例如，除非第 25 行中的计算成功完成，否则程序不应显示新结果（第 28–29 行）。

用户输入表示分子和分母的值。读取 int 的两条语句（第 19 和 21 行）调用方法 int.Parse 将字符串转换为 int 值。如果此方法无法将其字符串参数转换为 int，则会抛出 FormatException。如果第 19 和 21 行正确转换了值（即未发生异常），则第 25 行将分子除以分母，并将结果赋给变量 result。如果分母为 0，则第 25 行会导致 CLR 抛出 DivideByZeroException。如果第 25 行未导致抛出异常，则第 28–29 行显示除法的结果。

### 13.3.2 捕获异常

异常处理代码出现在 catch 块中。通常，当 try 块中发生异常时，相应的 catch 块会捕获并处理该异常。此示例中的 try 块后面跟有两个 catch 块——一个处理 FormatException（第 32–37 行），另一个处理 DivideByZeroException（第 38–43 行）。catch 块指定一个异常参数，表示 catch 块可以处理的异常。catch 块可以使用该参数的标识符（您选择用于与捕获的异常对象交互的标识符）。如果在 catch 块中不需要使用异常对象，则可以省略异常参数标识符。catch 的参数类型是 catch 块处理的异常类型。可选，

