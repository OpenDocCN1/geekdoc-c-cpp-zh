

## 第 3 章。数字处理

本章全面介绍了 C# 中数字处理的主题。本章中呈现的大量练习将锻炼并提升您对 C# 数值类型及其运算的知识。

本章练习涵盖的关键主题包括各种内置数值类型的知识、数值类型的适当选择，以及使用内置数值运算符和 Math 类的数值方法进行计算练习。

除上述主题外，还包括关于常量用法、数值类 BigInteger 和 Complex、溢出条件、checked 关键字、无穷处理、十六进制数、数字基数转换、逻辑和按位运算、递增、递减及简写数值运算符的练习。还呈现了一组关于数值输出格式化的健全练习。

| | | |
|---|---|---|
| 1. | 列出 C# 中可用的不同整数类型。 | 不同的整数类型包括 byte、sbyte、short、ushort、int、uint、long、ulong 和 BigInteger。 |
| | **整型** | |
| 2. | C# int 类型支持的最小值是多少？ | -2,147,483,648 |
| 3. | C# int 类型支持的最大值是多少？ | 2,147,483,647 |
| 4. | 在 C# 中表示一个 int 使用多少个字节？ | 4 字节 |
| 5. | 编写一行代码，显示名为 firstInteger 的 int 变量的声明和初始化，值为 5。 | `int firstInteger = 5;` |
| 6. | 使用 default 运算符，编写一个程序，将名为 integerDefault 的 int 变量初始化为整数的默认值，并将该变量的值打印到控制台。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            int integerDefault = default(int); // Note the use of the operator default<br>            Console.WriteLine("The default value of an int is {0}.", integerDefault);<br>            // In C# 6.0 you can write the above line as follows (using string interpolation)<br>            // Console.WriteLine($"The default value of an int is {integerDefault}.");<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| | **无符号整数** | |
| 7. | 说明无符号整数 (uint) 类型支持的值范围。 | 最小值 = 0<br>最大值 = 2^32 - 1 = 4,294,967,295<br>请注意，它仅表示非负整数。 |
| 8. | 表示一个 uint 使用多少个字节？ | 4 字节<br>请注意，这与 int 的字节数相同，只是用于表示不同范围的值。 |
| 9. | 编写一行代码，显示名为 firstUInt 的 uint 变量的声明和初始化，值为 5001。 | `uint firstUInt = 5001;` |

10. 可用于确定 C# 将值类型设置为默认值的运算符名称是什么？default（此运算符之前已使用过）。

11. 编写一个程序，将名为 uintDefault 的 uint 变量初始化为无符号整数的默认值。将该变量的值打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            uint uintDefault = default(uint); // Note again the use of the operator default
            Console.WriteLine("The default value of a uint is {0}.", uintDefault);
            // In C# 6.0 you can write the above line as follows (using string interpolation)
            // Console.WriteLine($"The default value of a uint is {uintDefault}.");
            Console.ReadKey();
        }
    }
}
```

### 字节

12. 描述 C# byte 类型。特别是，描述包含一个 byte 所需的字节数以及 byte 支持的值范围。

C# 中的 byte 类型由一个字节（即八位）表示。八位可以表示 2^8 = 256 个数字的范围。C# 中 byte 类型表示的值范围是 0 到 255。

13. 编写一个程序，声明并初始化一个名为 firstByte 的 byte 变量，值为 122，然后将 firstByte 的值打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            byte firstByte = 122;
            Console.WriteLine("The value of firstByte is {0}.", firstByte);
            // In C# 6.0 you can write the above line as follows (using string interpolation)
            // Console.WriteLine($"The value of firstByte is {firstByte}.");
            Console.ReadKey();
        }
    }
}
```

14. 编写一个程序，将名为 byteDefault 的 byte 变量初始化为 byte 的默认值，并将其值打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            byte byteDefault = default(byte);
            Console.WriteLine("The default value of a byte is {0}.", byteDefault);
            // In C# 6.0 you can write the above line as follows (using string interpolation)
            // Console.WriteLine($"The default value of a byte is {byteDefault}.");
            Console.ReadKey();
        }
    }
}
```

### 有符号字节

15. 描述有符号字节 (sbyte) 类型。特别是，描述包含一个 sbyte 所需的字节数，以及 sbyte 在 C# 中可以表示的值范围。

C# 中的有符号字节 (sbyte) 是一种整数类型，占用与 byte 相同的空间（8 位），因此可以表示 2^8 = 256 个数字的范围；但是它表示的值范围是 -128 到 127。记住有符号字节是什么的一个简单方法是将其视为可以支持符号（即 + 或 -）的 byte。

16. 编写一个程序，声明并初始化一个名为 firstSignedByte 的有符号字节变量，值为 -115，然后将该变量打印到控制台。

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            sbyte firstSignedByte = -115;
            Console.WriteLine("The value of firstSignedByte is {0}.", firstSignedByte);
            Console.ReadKey();
        }
    }
}
```

17. 编写一个程序，将名为 sbyteDefault 的有符号字节变量初始化为有符号字节的默认值，并将该变量的值打印到控制台。

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            sbyte sbyteDefault = default(sbyte);
            Console.WriteLine("The default value of a signed byte is {0}.", sbyteDefault);
            Console.ReadKey();
        }
    }
}
```

### 短整数

| | |
|---|---|
| 18. 说明 short 类型支持的值范围。 | -32,768 到 32,767（这是 -2^15 到 2^15 - 1 的范围） |
| 19. 表示一个 short 使用多少个字节？ | 2 字节 |

20. 编写一个程序，将名为 firstShort 的 short 变量初始化为 10,000，然后将 firstShort 打印到控制台。

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            short firstShort = 10000;
            Console.WriteLine("The value of the variable firstShort={0}.", firstShort);
            Console.ReadKey();
        }
    }
}
```

21. 编写一个程序，将名为 shortDefault 的 short 变量初始化为 short 的默认值，并将该变量打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 short shortDefault = default(short);
 Console.WriteLine("The default value of a short = {0}.", shortDefault);
 Console.ReadKey();
 }
 }
}
```

### 无符号短整数

22. 无符号短整数 (ushort) 支持的数字范围是多少？0 到 65,535，即 0 到 2^16 - 1 的范围。

23. 表示一个无符号短整数 (ushort) 使用多少个字节？2 字节，与 short 相同，但是这 2 字节表示的数字范围与 short 表示的不同。

24. 编写一个程序，将名为 firstUShort 的 ushort 变量初始化为 64,000，然后将该变量打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 ushort firstUShort = 64000;
 Console.WriteLine("The value of firstUShort={0}.", firstUShort);
 Console.ReadKey();
 }
 }
}
```

25. 编写一个程序，将名为 ushortDefault 的 ushort 变量初始化为无符号短整数的默认值，然后将该变量打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 ushort ushortDefault = default(ushort);
 Console.WriteLine("The default of a ushort={0}.", ushortDefault);
 Console.ReadKey();
 }
 }
}
```

### 长整数

26. 说明 long 类型支持的值范围。

-9,223,372,036,854,775,808 到 9,223,372,036,854,775,807

