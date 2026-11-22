

overflow exception""in the exception handler.

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        static int x1 = int.MaxValue; int x2 = int.MaxValue - 1000;
        int x3;
        try
        {
            checked
            {
                x3 = x1 + x2;
            }
        }
        catch (System.OverflowException)
        {
            Console.WriteLine("I caught the overflow exception");
        }
        Console.ReadKey();
    }
}
```

### 9. 以下代码尝试访问桌面上不存在的文件时会抛出什么异常？

```csharp
using System;
using System.IO;
class Program
{
    static void Main(string[] args)
    {
        string fileName = @"ThisFileDoeSntEXiST.txt";
        string sTarget;
        sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
        + Path.DirectorySeparatorChar + fileName;
        FileInfo finfo = new FileInfo(sTarget);
        finfo.CopyTo(Environment.GetFolderPath(Environment.SpecialFolder.Desktop));
    }
}
```

抛出的异常是 System.IO.FileNotFoundException 异常。

### 10. 修改上一题中的程序以捕获抛出的异常。捕获后，打印出以下语句："The file <filename> was not found."

```csharp
using System;
using System.IO;
class Program
{
    static void Main(string[] args)
    {
        string fileName = @"ThisFileDoeSntEXiST.txt";
        string sTarget;
        sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
        + Path.DirectorySeparatorChar + fileName;
        FileInfo finfo = new FileInfo(sTarget);
        try
        {
            finfo.CopyTo(Environment.GetFolderPath(Environment.SpecialFolder.Desktop));
        }
        catch (System.IO.FileNotFoundException)
        {
            Console.WriteLine("The file {0} was not found.", sTarget);
            Console.ReadKey();
        }
    }
}
```

### 11. 以下代码尝试访问越界数组索引时会抛出什么异常？

```csharp
using System;
using System.IO;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        iArray[arrayIndex] = 1500;
        Console.WriteLine("After the array index access\n");
        Console.ReadKey();
    }
}
```

这将抛出一个 `System.IndexOutOfRangeException` 异常。

### 12. 修改上一题中的程序以捕获抛出的异常，并在异常处理程序中打印出文本 "I caught the exception."。

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        try
        {
            iArray[arrayIndex] = 1500;
        }
        catch (System.IndexOutOfRangeException)
        {
            Console.WriteLine("I caught the exception!");
        }
        Console.WriteLine("After the array index access attempt\n");
        Console.ReadKey();
    }
}
```

### 13. 修改上一题解决方案中的异常处理程序，以从异常对象中打印出关于异常的以下信息：
- 异常名称
- 异常描述
- 程序名称
- 异常发生点的堆栈跟踪
- 异常发生所在的方法。

```csharp
using System;
using System.IO;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iarray = new int[5];
        try
        {
            iarray[arrayIndex] = 1500;
        }
        catch (System.IndexOutOfRangeException e)
        {
            Console.WriteLine("{0}", e.GetBaseException());
            // Exception name, exception description, fully resolved method name
            // <namespace>.<class>.<method>, source file name, line number
            Console.WriteLine("{0}", e.Message); // Exception description
            Console.WriteLine("{0}", e.Source); // Program name
            Console.WriteLine("{0}", e.StackTrace); // Exception location: fully resolved method, file location, line #
            Console.WriteLine("{0}", e.TargetSite); // The method in which the exception occurred
            Console.WriteLine("After the array index access attempt\n");
            Console.ReadKey();
        }
    }
}
```

### 14. 修改上一题的解决方案，使用顶级异常 System.Exception 而不是 System.IndexOutOfRange 异常。

```csharp
using System;
using System.IO;

class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iarray = new int[5];
        try
        {
            iarray[arrayIndex] = 1500;
        }
        catch (System.Exception e)
        {
            Console.WriteLine("{0}", e.GetBaseException());
            Console.WriteLine("{0}", e.Message);
            Console.WriteLine("{0}", e.Source);
            Console.WriteLine("{0}", e.StackTrace);
            Console.WriteLine("{0}", e.TargetSite);
        }
        Console.WriteLine("After the array index access\n");
        Console.ReadKey();
    }
}
```

注意：System.Exception（在代码中有 using System; 时也称为 Exception）是异常的祖先类，这就是为什么通过多态性，它能够捕获所有其他异常。建议读者在处理 System.Exception 时要小心，因为它是最高级别的异常处理类。

### 15. 解释以下代码导致的编译错误：

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        try
        {
            iArray[arrayIndex] = 1500;
        }
        catch (System.Exception e)
        {
        }
        catch (System.IndexOutOfRangeException e)
        {
            Console.WriteLine("After the array access\n");
            Console.ReadKey();
        }
    }
}
```

编译器会提示您，第2个异常处理程序无法到达，因为有一个前面的 catch 能够处理第2个异常处理程序所能捕获的内容，从而使第2个异常捕获器成为“不可达代码”。这是因为 System.Exception 是 System.IndexOutOfRangeException 的父异常。

### 16. 交换上述异常处理程序的位置并解释编译结果。

该代码可以编译并运行，没有任何问题。这样做的原因是，处理 System.IndexOutOfRangeException 异常的异常处理程序不再是不可达代码。那么，这是否意味着处理 System.Exception 异常的异常处理程序是不可达代码呢？不是，因为在编译时，编译器不知道 try{} 块可能会导致什么异常，因此也不知道捕获 System.IndexOutOfRangeException 的 catch 块是否会捕获可能发生的每个异常。而且，由于捕获 System.IndexOutOfRangeException 的 catch 块不会导致捕获 System.Exception 的代码块成为不可达代码，编译器无话可说。此外，从这个例子可以看出，可以将多个针对不同可能异常的异常捕获器应用于单个 try 块。

### 17. 说明 finally{} 代码块在异常处理方面的作用。

finally{} 块是在一系列 try/catch 块之后运行的代码块，无论 try/catch 块的内容是否抛出异常都会运行。finally 块是放置资源清理代码的好地方，例如释放文件句柄的代码、释放网络连接的代码等等。

### 18. 修改以下代码，添加一个 finally 块以打印代码运行的日期/时间。

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        try
        {
            iArray[arrayIndex] = 1500;
        }
        catch (System.IndexOutOfRangeException)
        {
            Console.WriteLine("I caught the exception!");
        }
        Console.WriteLine("After the array index access violation\n");
        Console.ReadKey();
    }
}
```

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int arrayIndex = 10;
        int[] iArray = new int[5];
        try
        {
            iArray[arrayIndex] = 1500;
        }
        catch (System.IndexOutOfRangeException)
        {
            Console.WriteLine("I caught the exception!");
        }
        finally
        {
            Console.WriteLine("Finally block:Code ran at {0} ", DateTime.Now);
            Console.WriteLine("After the array index access violation\n");
            Console.ReadKey();
        }
    }
}
```

注意：您可以修改数组索引使其在范围内，然后重新运行代码以确认，无论是否调用了 try/catch 块，finally 块确实都会运行。

### 19. 故意抛出异常

编写一个程序，将给定的浮点数除以另一个浮点数（为测试硬编码值）。当除数能被2整除时，抛出 ApplicationException 异常。还要确保捕获内置的 DivideByZeroException 异常。

ApplicationException 的 catch 块应打印出消息“Divisor divisible by 2 exception.”

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 10, b = 2;
            float c;
            try
            {
                if ((b % 2) == 0)
                {
                    throw new ApplicationException("Divisor divisible by 2 exception");
                }
                c = a / b;
                Console.WriteLine(c);
            }
            catch (ApplicationException e)
            {
                Console.WriteLine(e.Message);
            }
        }
    }
}

