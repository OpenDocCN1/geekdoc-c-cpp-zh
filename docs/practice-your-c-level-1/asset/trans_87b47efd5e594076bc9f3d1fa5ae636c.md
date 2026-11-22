
## 第 2 章。控制台处理 I：基本输出与输入

大量非图形化程序从命令行接收用户输入。本章提供了一系列练习，读者可以通过这些练习练习并提高基本控制台输入和输出的技能，特别是使用 Console.WriteLine、Console.ReadLine 和 Console.ReadKey 方法。本章还涵盖了字符串变量和字符串输出的基本用法，包括某些特殊字符的使用。基本复合格式化也在本章中介绍。

本章使用的关键类是 Console 和 String。

(请注意，第 9 章有关于此主题的进一步练习；但是，掌握中间章节的主题是第 9 章练习的先决条件。)

| 1. | Console.Write 语句和 Console.WriteLine 语句的输出有什么区别？ | Console.Write 将传递给它的数据输出到标准输出流（默认为控制台），之后不输出行终止符，而 Console.WriteLine 既输出传递给它的数据，也输出当前的行终止符。 |
| 2. | 导致程序在字符串输出中换行的字符序列是什么？ | \n |
| 3. | 导致程序在字符串输出中插入制表符的字符序列是什么？ | \t |
| 4. | 方法 Console.ReadKey 的功能是什么？ | Console.ReadKey 暂停正在运行的程序的执行，以等待用户的单个按键（按键必须是字符键或功能键）。收到按键后，程序执行继续。<br><br>更准确地说，如果你正在运行多线程程序（不在本书范围内），Console.ReadKey 会暂停调用它的程序线程的执行，以接收按键。<br><br>如果要实际捕获单个按键以供使用，Console.ReadKey 可以将按键复制到类型为 ConsoleKeyInfo 的对象实例中，其中输入的键存储在变量 ConsoleKeyInfo.KeyChar 中。<br><br>注意：在本书的所有程序中，请确保将语句 Console.ReadKey(); 添加到程序末尾，以便你可以在控制台窗口中观察输出并在选择时关闭它，否则，当程序运行完成后，它会自动关闭控制台窗口，而不会给你足够的时间来观察其内容。 |
| 5. | 编写一个程序，向控制台输出文本 "Hello World"，后跟一个换行字符。在程序末尾添加代码行 Console.ReadKey();，以确保程序在关闭控制台窗口前等待按键。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            Console.WriteLine("Hello World");<br>            Console.ReadKey();<br>        }<br>    }<br>}<br><br>-or-<br><br>using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            Console.Write("Hello World\n");<br>            Console.ReadKey();<br>        }<br>    }<br>} |

注意：你可以看到 Console.WriteLine 会自动在输出中添加行终止符。如果你选择使用 Console.Write，那么你自己必须在要输出的数据中添加换行字符 ‘\n’，才能得到与 Console.WriteLine 相同的输出。

6. 编写一个程序，将文本 “Hello World”（包含双引号）输出到控制台。提示：使用 \" 转义序列。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("\"Hello World\"");
            Console.ReadKey();
        }
    }
}
```

7. 编写一个程序，输出确切短语 “Hello World\n”（包含双引号和 \n）。提示：使用 @ 转义字符。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(@"Hello World\n");
            Console.ReadKey();
        }
    }
}
```

### 从变量输出

8. 我有两个硬编码的字符串变量定义如下：string firstName = "John"; string lastName = "Doe"; 编写一个程序，将这两个字符串变量输出到控制台的同一行，中间用一个空格分隔。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            Console.WriteLine(firstName + " " + lastName);
            Console.ReadKey();
        }
    }
}
```

9. 重做上面的练习，使用复合格式化来实现相同的输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            Console.WriteLine("{0} {1}", firstName, lastName);
            Console.ReadKey();
        }
    }
}
```

10. **(6.0)** 重做上面的练习，使用 *字符串插值* 来实现相同的输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            Console.WriteLine($"{firstName} {lastName}");
            Console.ReadKey();
        }
    }
}
```

11. 我有两个定义如下的字符串变量：
`string firstName = "John";`
`string lastName = "Doe";`
连接这些字符串，中间用空格分隔，将生成的连接结果放入名为 `fullName` 的单个字符串变量中，并将连接后的字符串输出到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string lastName = "Doe";
            string fullName = firstName + " " + lastName;
            Console.WriteLine(fullName);
            Console.ReadKey();
        }
    }
}
```

### 控制台输入

12. 方法 `Console.ReadLine` 的功能是什么？
它等待用户的键盘输入。当用户按下回车键（从而表示输入结束）时，用户迄今输入的所有内容都会返回给程序以供使用。
例如，如果我们在程序中有代码行 `string s1 = Console.ReadLine();`，那么用户输入的任何字符串都会放入字符串变量 `s1` 中。这与方法 `Console.ReadKey` 形成对比，后者只获取单个按键，不需要按回车键，并将接收到的数据存储在不同类型的对象中。

13. 询问用户的名，然后将以下字符串输出到控制台：
Your first name is `<entered string>`

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Declare a string variable that will receive the value
            // that is entered from the console
            string firstName = "";
            Console.Write("What is your first name? ");
            firstName = Console.ReadLine();
            Console.WriteLine("Your first name is " + firstName);
            //alternate output lines using composite formatting and
            //string interpolation are shown commented out below.
            //Console.WriteLine("Your first name is {0}", firstName);
            //Console.WriteLine($"Your first name is {firstName}");
            Console.ReadKey();
        }
    }
}
```

| 14. | 询问用户的名，然后询问姓。使用这些输入，将以下语句输出到控制台：Your full name is <first name> <last name>。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            // Declare string variables that will receive the values<br>            string firstName = "";<br>            string lastName = "";<br>            Console.Write("What is your first name please? ");<br>            firstName = Console.ReadLine();<br>            Console.Write("What is your last name please? ");<br>            lastName = Console.ReadLine();<br>            Console.WriteLine("Your full name is {0} {1}.",<br>                firstName, lastName);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 15. | 列出 C# 当前版本（6.0）中形成输出字符串的三种不同方法。为每种方法展示一个示例。<br><br>这三种不同的方法分别是：<br>1. 字符串连接<br>2. 复合格式化<br>3. 字符串插值（C# 6.0 中新引入）<br><br>可以通过以下示例看到：如果我们想要输出以下语句 "Your name is <firstName> <lastName>"，其中 firstName 和 lastName 是字符串变量，那么对于每种输出机制方法，我们分别得到以下代码行：<br>Console.WriteLine("Your name is " + firstName + " " + lastName);<br>Console.WriteLine("Your name is {0} {1}.", firstName, lastName);<br>Console.WriteLine($"Your name is {firstName} {lastName}"); | |
