

### 4. 编写一个程序，从命令行接收一个人的姓和名。以 <姓>, <名> 的格式将这些内容打印到控制台。如果输入的内容不是两个参数，则输出语句“请传入恰好 2 个参数。”，然后退出程序。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            if (args.Length != 2)
            {
                Console.WriteLine("Please pass exactly 2 arguments.");
                Console.ReadKey();
                return;
            }
            Console.WriteLine("{0}, {1}", args[1], args[0]);
            Console.ReadKey();
        }
    }
}
```

### 5. 编写一个程序，从命令行获取不限数量的整数，并执行以下操作：1. 将它们相加并打印命令行上呈现的整数的总和。2. 打印通过命令行传递的整数个数。3. 打印命令行上呈现的参数个数。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            long sum = 0;
            int numOfIntegers = 0;
            if (args.Length < 1)
            {
                Console.WriteLine("No arguments passed. Exiting");
                return;
            }
            for (int i = 0; i < args.Length; i++)
            {
                long potentialInteger;
                if (long.TryParse(args[i], out potentialInteger) == true)
                {
                    // We have to use TryParse to check whether the input data is a valid integer.
                    // any non-integer is ignored since it won't pass the if condition.
                    sum = sum + potentialInteger;
                    numOfIntegers++; // we are keeping a running total of the number of integers.
                }
            }
            Console.WriteLine("Total = {0}", sum);
            Console.WriteLine("Number of integers={0}", numOfIntegers);
            Console.WriteLine("Number of args={0}", args.Length);
            Console.ReadKey();
        }
    }
}
```

修改前一个解决方案中的代码，以处理任何整数或浮点数，最高可达 double。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double sum = 0;
            int numberCount = 0;

            if (args.Length < 1)
            {
                Console.WriteLine("No arguments put in. Exiting");
                return;
            }

            for (int i = 0; i < args.Length; i++)
            {
                double potentialNum;
                if (double.TryParse(args[i], out potentialNum) == true)
                {
                    sum = sum + potentialNum;
                    numberCount++; // running count of the number of numbers used.
                }
            }

            Console.WriteLine("Total = {0}", sum);
            Console.WriteLine("Number of numbers={0}", numberCount);
            Console.WriteLine("Number of args={0}", args.Length);
            Console.ReadKey();
        }
    }
}
```

## 第 11 章 Char 类型

C# 语言提供了操作单个字符的功能，无论它们是 char 类型，还是字符串中的单个字符。本章介绍了与 char 类型各个方面相关的练习。还介绍了关于 char 类型与整数以及字符串单个元素之间关系的练习。

本章主要使用的类是 Char 类和 ConsoleKeyInfo 类。

| # | Question | Answer |
|---|---|---|
| 1. | 什么是 Unicode？ | Unicode 是一种约定，用于为各种语言中的字符分配特定的正数值。Unicode 字符范围超过一百万，不过，当前使用的大多数字符都在 0000(hex) 到 FFFF(hex)（十进制 0 到 65535）范围内，该范围可用 2 个字节表示。 |
| 2. | 什么是 char 类型？ | char 类型是一种 C# 类型，用于表示 Unicode 字符。 |
| 3. | C# 中用于字符的默认 Unicode 编码是什么？ | 即称为 UTF-16 的特定 Unicode 编码。它使用 2 或 4 个字节来表示字符。（Unicode 编码字符的方式有多种，包括 UTF-8、UTF-16 和 UTF-32）。 |
| 4. | 在 C# 中表示一个 char 使用多少字节？ | 2 个字节，表示 65536 个数的范围。鉴于 char 类型由正整数值表示，这 2 个字节表示的数字范围是 0 到 65535，对应无符号短整型的范围。不过请注意，某些 Unicode 字符需要 4 个字节来表示；这些字符在 C# 中由 2 个 char 表示。 |
| 5. | 哪种数值类型最直接对应 char 能容纳的数值范围？ | 无符号短整型，其范围为 0 到 65535。 |
| 6. | 编写一行代码，将 char 变量 FirstChar 初始化为值 'x'。 | char FirstChar = 'x'; 或 Char FirstChar = 'x'; 注意：第一种声明方式是初始化 char 的常用方式。 |
| 7. | 运行以下程序并解释其输出。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            char char01 = (char)100;<br>            Console.WriteLine(char01);<br>            Console.ReadKey();<br>        }<br>    }<br>}<br>输出：程序将输出以下内容：d<br>之所以可以将整数强制转换为 char，是因为每个字符在 Unicode 及其各种编码方案中都已映射到数值等价项。在此示例中，我们看到值 100 映射到字符 d。<br>建议读者复查前 127 个字符的 Unicode UTF-16 字符编码，并将这些值与 ASCII 表的 127 个值进行比较。 |
| 8. | 运行以下程序并解释其输出。 | |

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01 = 'A';
            uint num = char01; //built-in implicit conversion from char to integer
            Console.WriteLine(num);
            Console.ReadKey();
        }
    }
}
```

输出：代码将输出以下值：65

之所以如此，是因为字符 'A' 的 Unicode UTF-16 映射为数值 65。本练习和前一个练习旨在展示 char 类型与整数值之间的关系，并使用所需的强制转换在两者之间进行转换。

### 9. 使用 for 循环，打印数字范围 65 到 150 的等效字符。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            for (int j = 65; j <= 150; j++)
                Console.WriteLine("{0} is equivalent to {1}", j, (char)j);
            Console.ReadKey();
        }
    }
}
```

注意：您会发现，在超过某个整数值后，控制台窗口会为每个字符显示问号。这并不意味着这些值必然代表问号，而是由于控制台显示项目的方式，控制台无法显示这些字符（它们可以在 GUI 中正确显示）。如果希望更深入了解此主题，读者应研究 Windows 代码页的概念。

### 10. 给定以下 char 数组（见下文），打印数组中每个 char 的数值。

`char charArray01[] = { '?', '1', '2', '3', '4', '5', '6', '7', '8', '9', '0', 'A', 'a' };`

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] charArray01 = new char[] { '?', '1', '2', '3', '4', '5', '6', '7', '8',
                '9', '0', 'A', 'a' };
            for (int j = 0; j < charArray01.Length; j++)
                Console.WriteLine("{0} is equivalent to {1}", charArray01[j], (int)charArray01[j]);
        }
    }
}
```

### 11. Char 与十六进制

编写一个程序，将十六进制值 2A 赋给一个 char 变量。打印该变量。

```csharp
using System;
```

