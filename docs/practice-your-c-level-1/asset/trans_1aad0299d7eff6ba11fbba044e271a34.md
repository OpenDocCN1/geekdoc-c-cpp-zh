

```csharp
class Program
{
    static void Main(string[] args)
    {
        double tangent = .8660254037;
        double degrees, radians;
        radians = Math.Atan(tangent);
        degrees = (radians * 180) / Math.PI;
        Console.WriteLine("{0} is the tangent of {1} degrees (or {2} radians)",
            tangent, degrees, radians);
    }
}
```

### 95. 计算 7 的以 10 为底的对数和 22 的以 10 为底的对数。将结果相加，把和存入变量 x。然后计算并打印出 10^x 的值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double d01 = 7;
            double d02 = 22;
            double logOfd01 = Math.Log10(d01);
            double logOfd02 = Math.Log10(d02);
            double x = logOfd01 + logOfd02;
            double result = Math.Pow(10, x); // This is 10^x
            Console.WriteLine("The result is {0}", result);
            Console.ReadKey();
        }
    }
}
```

### 96. 计算 7 的以 e 为底的对数和 22 的以 e 为底的对数。将结果相加，把和存入变量 x。然后计算并打印出 e^x 的值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double d01 = 7;
            double d02 = 22;
            double logOfd01 = Math.Log(d01);
            double logOfd02 = Math.Log(d02);
            double x = logOfd01 + logOfd02;
            double result = Math.Exp(x); // This is e^x
            Console.WriteLine("The result is {0}", result);
        }
    }
}
```

### 97. 计算 7 的以 12 为底的对数和 22 的以 12 为底的对数。将结果相加，把和存入变量 x。然后计算并打印出 12^x 的值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double d01 = 7;
            double d02 = 22;
            double logOfd01 = Math.Log(d01, 12);
            double logOfd02 = Math.Log(d02, 12);
            double d03 = logOfd01 + logOfd02;
            double result = Math.Pow(12, d03); // This is 12^x
            Console.WriteLine("The result is {0}", result);
            Console.ReadKey();
        }
    }
}
```

### 98. 勾股定理指出，对于给定的直角三角形，其边为 a、b 和 c，其中 c 为斜边，如果已知 a 和 b 的值，则 c 的值可按以下方式确定：c = √(a² + b²)。因此，对于一个 a=4 且 b=5 的三角形，编写程序计算 c 并将其打印出来。提示：Math.Pow, Math.Sqrt

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 3;
            float b = 4;
            double c; // this will be the hypotenuse
            c = Math.Pow(a, 2) + Math.Pow(b, 2); // = a² + b²
            c = Math.Sqrt(c); // This is sqrt(a² + b²)
            Console.WriteLine("hypotenuse length = {0}", c);
            Console.ReadKey();
        }
    }
}
```

### 99. 给定两个数 55 和 70，编写程序确定并打印出两者中较大的一个。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int bigger = Math.Max(55, 70);
            Console.WriteLine("The larger is {0}.", bigger);
        }
    }
}
```

### 100. 给定两个 double 类型的数 320 和 -2.95，编写程序确定并打印出两个数中较小的一个。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Double smaller = Math.Min((Double)(-2.95), (Double)320);
            Console.WriteLine("The smaller is {0}.", smaller);
        }
    }
}
```

注意：使用 Math.Min 或 Math.Max 进行比较时，被比较的数字必须是同一类型。

### 101. 给定十进制数 12777.899，编写程序确定并打印出该数的整数部分。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Decimal x = 12777.899m;
            Decimal whole = Math.Truncate(x);
            Console.WriteLine("The whole number portion is {0}.", whole);
            Console.ReadKey();
        }
    }
}
```

### 102. 给定十进制数 12777.899，编写程序确定并打印出该数的小数部分。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Decimal x = 12777.899m;
            Decimal remainder = x - Math.Truncate(x);
            Console.WriteLine("The remainder is {0}.", remainder);
        }
    }
}
```

### 103. 将十进制数 12777.899 四舍五入到最接近的整数并打印结果。提示：Math.Round

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Decimal x = 12777.899m;
            Decimal integerPart = (Decimal)Math.Round(x);
            Console.WriteLine("The rounded number is {0}.", integerPart);
        }
    }
}
```

### 104. 编写程序分别打印 5.799 和 583.6 的向下取整值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double x = 5.799;
            double y = 583.6;
            double floor_x = Math.Floor(x);
            double floor_y = Math.Floor(y);
            Console.WriteLine("The floor values are {0}, {1}", floor_x, floor_y);
            Console.ReadKey();
        }
    }
}
```

### 105. 编写程序分别打印 5.799 和 583.6 的向上取整值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double x = 5.799;
            double y = 583.6;
            double ceil_x = Math.Ceiling(x);
            double ceil_y = Math.Ceiling(y);
            Console.WriteLine("The ceiling values respectively are: {0}, {1}.", ceil_x, ceil_y);
            Console.ReadKey();
        }
    }
}
```

### 106. 编写程序对以下数字进行四舍五入：576.3345812283，打印结果。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double x = 576.3345812283;
            double round_x = Math.Round(x, 4);
            Console.WriteLine("Result = {0}.", round_x);
            Console.ReadKey();
        }
    }
}
```

### 107. 我有以下变量：
int x1 = 5;
double x2 = 12777.899M
string s1, s2;
编写一个程序，分别将 x1 和 x2 存储在字符串变量 s1 和 s2 中。
提示：ToString 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int x1 = 5; double x2 = 12777.899;
            string s1 = x1.ToString();
            string s2 = x2.ToString();
            Console.ReadKey();
        }
    }
}
```

注意：当我们使用 Console.Writeline 方法输出数值时，这种转换为字符串的操作一直在隐式进行。还要注意，此程序不产生可见输出。不过，你可以在 Locals 调试窗口中看到结果。

### 108. 打印除法计算 a/b 的结果，其中 a 和 b 都是整数，值分别为 1 和 4。将结果存入 float 类型。解释此尝试。

最初尝试编写代码可能会产生以下结果：

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 1, b = 4;
            float result = a/b;
            Console.WriteLine("{0}/{1}={2}", a, b, result);
            Console.ReadKey();
        }
    }
}
```

解释：这段代码的结果是 0！问题在于，当看到整数值（本例中为 1 和 4）时，C# 会自动执行整数计算（无论目标输出变量的类型如何）。如果要获得正确结果，请确保适当地转换输入变量。在此情况下，我们会为 result 编写以下计算：
`float result = (float)a/(float)b;`

### 109. 描述整数溢出的概念。

整数溢出的概念可以描述如下。

以 int 类型为例，想象其所有值都表示在一个轮子上，从最小整数到最大整数。

现在，假设我们有 int x=Int32.MaxValue（最大整数）。如果给 x 加上 1，即 x=x+1，那么有趣的是，x 只是被移动到轮子上的下一个点，即 Int32.MinValue！如果给 x 的值加 2，那么 x 将被移动到 Int32.MinValue + 1 的位置。

这就是 C# 中整数溢出的发生方式。

任何整数计算都应被视为存在整数溢出的风险。

注意：尽管我们以 int 类型为例，但此概念适用于任何整数类型。

### 110. 描述整数下溢的概念。

当整数计算的结果小于（即更接近 -∞）所涉整数类型所能包含的最小值时，就会发生整数下溢。延续之前关于 int 值在轮子上的类比，假设我们有 x=Int32.MinValue。如果从 x 减去 1，即 x=x-1，我们是在轮子上向后移动，结果是 x=Int32.MaxValue，这显然是不正确的！

### 111. 如何防范整数溢出/下溢问题？

对当前的整数计算应用 checked 运算符。

### 112. 我有两个整数 a 和 b，它们的加法存在溢出风险，我想捕获此溢出。编写示例程序展示如何实现。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = int.MaxValue; //just a value for the purposes of this program
            int b = int.MaxValue; //as above
            int total;

            checked
            {
                total = a + b;

                Console.ReadKey();
            }
        }
    }
}
```

- 注意：
- 1. 运行此代码，针对文中选择的数字，会导致溢出，从而抛出 System.OverflowException 异常。异常将在后续章节中讨论。
- 2. 注意，如果没有使用 checked 关键字，结果仍然会溢出，但不会通知你。
- 3. 整数下溢条件下也会发生相同的异常。

