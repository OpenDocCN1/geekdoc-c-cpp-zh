

```csharp
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = '\x002A'; // or it can be written as '\u002A';
            Console.WriteLine(c01);
            Console.ReadKey();
        }
    }
}
```

- 12. 编写一个程序，从用户处请求一个单字符，然后打印出接收到的字符。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            ConsoleKeyInfo cki;
            Console.Write("Enter a char please: ");
            cki = Console.ReadKey();
            FirstChar = cki.KeyChar;
            Console.WriteLine("\nThe character you entered is {0}.", FirstChar);
            Console.ReadKey();
        }
    }
}
```

- 13. 编写一个程序，从用户处请求一个单字符。分析该字符并说明它是否为字母。
- 提示：使用 Char.IsLetter 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            bool bisLetter = false;
            Console.WriteLine("Enter a char please: ");
            FirstChar = Console.ReadKey().KeyChar;
            // This style of appending methods is called "method chaining"
            bisLetter = Char.IsLetter(FirstChar);
            if (bisLetter == true)
                Console.WriteLine("The character you entered is indeed an alphabetic character");
            else
                Console.WriteLine("The character you entered is not an alphabetic character");
        }
    }
}
```

- 14. 让用户输入一个字母字符。确定并打印出该字符的大小写，然后打印出与原输入相反大小写的字符。例如，如果输入的是大写字符，则打印出以下内容："It is uppercase. Its lowercase equivalent is <lower case equivalent>。"

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            Console.WriteLine("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            if (Char.IsLetter(char01))
            {
                Console.WriteLine("\nThe character you entered is not an alphabetic character");
                return;
            }
            Console.WriteLine("\nThe character you entered is indeed an alphabetic character");
            // Okay now check for case.
            if (Char.IsUpper(char01))
            {
                Console.WriteLine("It is uppercase. Its lowercase equivalent is {0}.",
                Char.ToLower(char01));
            }
            if (Char.IsLower(char01))
            {
                Console.WriteLine("It is lowercase. Its uppercase equivalent is {0}.",
                Char.ToUpper(char01));
            }
            Console.ReadKey();
        }
    }
}
```

- 15. 编写一个程序，从用户处请求一个字符。分析它并告知用户它是否为数字字符。
- 提示：使用 Char.IsDigit 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char FirstChar;
            bool bIsDigit = false;
            Console.WriteLine("Enter a char please: ");
            FirstChar = Console.ReadKey().KeyChar;
            bIsDigit = Char.IsDigit(FirstChar);
            if (bIsDigit == true)
            {
                Console.WriteLine("\nThe character you entered is indeed a digit");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not a digit");
            }
        }
    }
}
```

- 16. 编写一个程序，从用户处请求一个字符。分析该字符并告知用户它是否为字母数字字符。
- 提示：使用 Char.IsLetterOrDigit 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool BisAlphaNumeric = false;
            Console.WriteLine("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            BisAlphaNumeric = Char.IsLetterOrDigit(char01);
            if (BisAlphaNumeric == true)
            {
                Console.WriteLine("\nThe character you entered is indeed alphanumeric");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not alphanumeric");
            }
            Console.ReadKey();
        }
    }
}
```

- 17. 编写一个程序，从用户处请求一个字符。分析该字符并告知用户它是否为标点字符。
- 提示：使用 Char.IsPunctuation 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool BisPunctuation = false;
            Console.Write("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            BisPunctuation = Char.IsPunctuation(char01);
            if (BisPunctuation == true)
            {
                Console.WriteLine("\nThe character you entered is indeed a punctuation character");
            }
            else
            {
                Console.WriteLine("\nThe character you entered is not a punctuation character");
            }
            Console.ReadKey();
        }
    }
}
```

- 18. 编写一个程序，从用户处请求一个字符。分析该字符并告知用户它是否为空白字符。
- 提示：使用 Char.IsWhiteSpace 方法。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char char01;
            bool biswhiteSpace = false;
            Console.Write("Enter a char please: ");
            char01 = Console.ReadKey().KeyChar;
            biswhiteSpace = Char.IsWhiteSpace(char01);
            if (biswhiteSpace == true)
                Console.WriteLine("\nThe character you entered is indeed a whitespace character");
            else
                Console.WriteLine("\nThe character you entered is not a whitespace character");
            Console.ReadKey();
        }
    }
}
```

- 19. 我有两个 char 变量，c01 和 c02（出于测试目的，为它们硬编码值）。编写一个程序来确定它们是否包含相同的值，并打印出关于它们是否相等的结果。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = 'x';
            char c02 = 'x';
            if (c01 == c02)
                Console.WriteLine("They are equal!");
            else
                Console.WriteLine("They are not equal!");
        }
    }
}
```

注释：或者，要检查相等性，您也可以使用 <char>.Equals 方法并编写：if(c01.Equals(c02)) 而不是 if(c01==c02)

## String/Char 关系

- 20. char 类型与 string 类型之间是什么关系？

string 是一种数据类型，它*看起来*像是 char 的序列/数组，但实际关系并非如此。尽管如此，由于 char 与 string 之间有着清晰的自然关系，字符串的各个元素可以像连续序列中 char 类型的元素一样被访问。重申上述内容，我们要说的是：char[] 不等于 string。但是，存在用于在两种类型之间转换的方法。

- 21. 说明 "x" 和 'x' 之间的区别。

"x" 指的是一个 string 对象。'x' 指的是一个 char。

- 22. 编写一个程序，将 char 'x' 转换为 string，然后将其打印出来。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01 = 'x';
            string s01 = c01.ToString();
            Console.WriteLine(s01);
        }
    }
}
```

