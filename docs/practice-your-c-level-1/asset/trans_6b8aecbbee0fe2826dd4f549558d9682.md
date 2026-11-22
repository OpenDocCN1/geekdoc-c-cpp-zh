
catch(DivideByZeroException e)
{
    Console.WriteLine(e.Message);
    Console.ReadKey();
}

20. 预测并解释下面程序的输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        public static void A()
        {
            int a = 10, b = 0;
            int result;
            try
            {
                result = a / b;
            }
            catch (DivideByZeroException)
            {
                Console.WriteLine("A divide by zero situation has occurred. Rethrowing this exception!");
                throw;
            }
        }
        static void Main(string[] args)
        {
            try
            {
                A();
            }
            catch (DivideByZeroException e)
            {
                Console.WriteLine("In main...exception caught.");
                Console.ReadKey();
            }
        }
    }
}
```

### 输出

发生了除以零的情况。正在重新抛出此异常！
在 main...已捕获异常。

### 观察/解释

方法 A() 从 Main() 调用，Main 中围绕它有一个 try 块。当 A() 捕获异常并使用关键字 throw 重新抛出它时，Main 中的 try 块会重新捕获同一异常。
从本练习中可以观察到以下几点：

- 捕获重新抛出异常（实际上也包括非重新抛出异常，见下一练习）的 try 块不必局限于发生重新抛出的方法中。
- 设计程序时，可以在 Main 方法中设置一个 try 块，作为程序中其他地方未捕获的任何异常的兜底捕获。

21. 预测并解释下面程序的输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        public static void A()
        {
            int a = 10, b = 0;
            int result;
            result = a / b;
        }

        static void Main(string[] args)
        {
            try
            {
                A();
            }
            catch (DivideByZeroException e)
            {
                Console.WriteLine("In Main...exception caught.");
                Console.ReadKey();
            }
        }
    }
}
```

### 输出

在 Main...已捕获异常。

### 观察/解释

在方法 A() 中触发了异常条件，但在另一个方法 Main() 中被捕获，该方法从 try 块内调用了 A()。
此场景进一步强调了前一练习中显示的事实：调用方法实际上可以捕获其调用的方法中未捕获的异常。

### 22. 用户定义的异常

编写一个程序，将给定的浮点数除以另一个浮点数（为测试硬编码值）。创建一个名为 DivideBy2Exception 的自定义异常，当除数能被 2 整除时应抛出该异常。
让异常的 catch 块打印以下内容：

- 1. 异常的 message 字段
- 2. 短语："Divisor divisible by 2 exception"

```csharp
using System;

namespace PracticeYourCSharp
{
    class DivideBy2Exception : Exception
    {
        //This simple class to define our new exception suffices for our exercise.
    }

    class Program
    {
        static void Main(string[] args)
        {
            float a = 10, b = 2;
            float c;
            try
            {
                if ((b % 2) == 0)
                    throw new DivideBy2Exception(); //Here we throwing the exception.
                c = a / b;
                Console.WriteLine(c);
            }
            catch (DivideBy2Exception e)
            {
                Console.WriteLine(e.Message);
                Console.WriteLine("Divisor divisible by 2 exception");
            }
            Console.ReadKey();
        }
    }
}
```

23. 重新抛出异常
预测下面程序的输出，然后运行它并解释输出的原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            try
            {
                int a = 10, b = 0;
                int result;
                try
                {
                    result = a / b;
                }
                catch (DivideByZeroException)
                {
                    Console.Write("Divide by zero situation has occurred. ");
                    Console.WriteLine("Rethrowing this exception.");
                    throw;
                }
            } // end of outer try block
            catch (DivideByZeroException e)
            {
                Console.WriteLine("Outer try block...exception caught.");
                Console.ReadKey();
            }
        }
    }
}
```

### 输出

发生了除以零的情况。正在重新抛出此异常！
外部 try 块...已捕获异常。

### 解释

此代码展示了“重新抛出”异常的概念，以及它如何与嵌套 try 块配合使用。本代码中注意以下几点：

- 内部 try 块有一个相应的 catch 块，它仅通过使用关键字 throw 来重新抛出捕获的异常。
- 外部 try 块，它捕获重新抛出的异常。

24. 修改上述练习中外部 try 块的 catch，以捕获 Exception 类的异常。
运行修改后的代码并解释结果。
输出与前一个解决方案相同。
原因在于 Exception（也称为 System.Exception）是父异常类，因此其处理程序可以作为未捕获内容的兜底捕获。

- 25. 举一个你可能希望实现异常重新抛出和捕获的场景。
这种情况可能出现的场景是：你在本地对异常进行处理，但在更高层级上，你对该异常在代码中出现的任何位置都有更通用的处理。

- 26. 举一个嵌套 try 块对你的代码有价值的原因/场景。
例如，我们可能会有内部 try 块来捕获所有异常场景，但也许并非所有异常场景都已预见。一个捕获父异常 Exception 的外部 try 块将帮助你的应用程序优雅地处理任何此类故障。

- 27. (6.0) 使用异常筛选器，重写问题 19 中的代码，创建两个不同的 DivideBy2Exception catch 块，第一个处理除数 >=10 的情况，另一个处理除数 < 10 的情况。

```csharp
using System;
class DivideBy2Exception : Exception
{
    //This simple class to define our new exception suffices for our exercise.
}
class Program
{
    static void Main(string[] args)
    {
        float a = 10, b = 2; float c;
        try
        {
            if ((b % 2) == 0)
            {
                throw new DivideBy2Exception(); //Here we throwing the exception.
            }
            c = a / b;
            Console.WriteLine(c);
        }
        catch (DivideBy2Exception e) when (b >= 10)
        {
            Console.WriteLine(e.Message);
            Console.WriteLine("Divisor divisible by 2 exception handling when divisor >= 10");
        }
        catch (DivideBy2Exception e) when (b < 10)
        {
            Console.WriteLine(e.Message);
            Console.WriteLine("Divisor divisible by 2 exception handling when divisor < 10");
        }
        Console.ReadKey();
    }
}
```

## 第 33 章 字符编码

本章旨在确保你熟悉字符编码的概念。字符编码的概念很重要，因为它涉及理解数据可以通过不同的编码方案表示并输出以供存储的事实。本章介绍了关于 Unicode 及其相关编码方案概念的练习。本章还介绍了关于 ASCII 字符编码方案及其与 UTF-8 关系的练习。我们还将探讨不同编码中字符串的表示以及与字符串相关的字节序概念。

本章使用的类包括 StringInfo、Char、UnicodeEncoding、UTF8Encoding、UTF32Encoding 和 BitConverter。

| # | 问题 | 答案 |
|---|---|---|
| 1. | 什么是 Unicode？ | Unicode 是表示和编码世界上大多数已知字母表的标准。每个字符在 Unicode 中由十六进制值表示。 |
| 2. | 在 Unicode 中，什么是“代码点”？ | 就一般目的而言，“代码点”是分配给每个 Unicode 字符的数值的名称。 |
| 3. | Unicode 支持的代码点数值范围是多少？ | 0000 到 10FFFF（十六进制），相当于 0 到 1114111（十进制）。这涵盖了 1,114,112 个字符。 |
| 4. | 描述一个 Unicode 平面。 | Unicode 代码平面是 Unicode 代码点范围内特定指定的代码点范围。每个平面有 65536 个代码点的空间。定义了 17 个代码平面（十进制编号 0 到 16）。如前所述，每个代码平面有 2^16 个字符的空间。Unicode 代码点范围（如前所述的 0000 到 10FFFF）在 17 个代码平面上均匀且连续地划分。并非所有平面中的所有代码点都已填充，原因各不相同，包括：1. 它们尚未被分配字符。2. 某些代码点留空，用作私有字体的“私有代码点”。3. 它们用作其他代码平面的映射空间（稍后将看到）。 |
| 5. | Unicode 中有多少个代码平面？ | 17 个平面，编号 0 到 10（十六进制）。 |
| 6. | 在 Unicode 中，“BMP”指什么？ | BMP = 基本多文种平面。这是第 1 个平面（代码平面 0）。大多数现代语言的字符都位于此处。 |
| 7. | 除了 BMP 之外的平面称为什么？ | 它们称为补充平面。目前其中并非所有代码点都已分配。 |
| 8. | 每个 Unicode 代码平面有多少个代码点的空间？ | 2^16 = 65536 个可能的代码点；它们将以十六进制从 0 到 FFFF 编号。 |
| 9. | 呈现 Unicode 字符的命名法是什么？ | U+<分配的代码点，十六进制><br>例如，字符 'A' 称为 U+0041<br>字符 '$' 称为 U+0024<br>字符 '€' 称为 U+20AC |
| 10. | Unicode 可能表示的字符总数是多少？ | 该值由（代码平面数）x（每个平面的代码点数）给出<br>= 17 x 65536 = 1,114,112<br>在十六进制中，这些由代码点 0 到 10FFFF 表示 |

