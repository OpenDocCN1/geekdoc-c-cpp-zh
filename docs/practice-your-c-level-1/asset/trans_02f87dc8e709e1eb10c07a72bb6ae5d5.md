
Note: 单个字符，例如 x，在代码中称为 'x'，而由同一单个字符 x 组成的字符串在代码中称为 "x"。

- 23. 编写一个程序，将字符串 "Xavier" 转换为 char 类型的数组。遍历生成的 char 数组，依次输出每个字符。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] Carray01;
            string s01 = "Xavier";
            carray01 = s01.ToCharArray();
            for (int j = 0; j < carray01.Length; j++)
            Console.Write(carray01[j]);
            Console.ReadKey();
        }
    }
}
```

- 24. 我有以下字符串：s1="Xavier"。将 s1 中的第 2 个字符复制到 char 变量 c01，并将 c01 打印到控制台。
（此练习展示如何将字符串视为 char 数组来访问）

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char c01;
            string s01 = "Xavier";
            c01 = s01[1]; // The 2nd character.
            // Accessing a string as if it is an array of char.
            Console.WriteLine(c01);
            Console.ReadKey();
        }
    }
}
```

- 25. 我有一个字符串变量，包含以下内容："Hello how are you?" 编写一个程序，反转此字符串并打印结果。
提示：实现此功能的一种方法是先将字符串转换为 char 数组。然后逆向遍历 char 数组，将每个字符添加到表示反转字符串的新字符串中（向字符串添加 char 的方法是先使用 char 的 ToString 方法将 char 转换为字符串）。另一种方法是使用 Array.Reverse 方法。

### 解决方案 #1

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string original = "Hello how are you?";
            string reversed = null;
            char[] cArray01 = original.ToCharArray();
            for (int index = cArray01.Length - 1; index >= 0; index--)
            {
                reversed += cArray01[index].ToString();
                Console.WriteLine(reversed);
                Console.ReadKey();
            }
        }
    }
}
```
// 上述解决方案可以写得更高效，但这已经足够了。

### 解决方案 #2

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string original = "Hello how are you?";
            string reversed = null;
            char[] cArray01 = original.ToCharArray();
            Array.Reverse(cArray01);
            reversed = new string(cArray01);
            Console.WriteLine(reversed);
            Console.ReadKey();
        }
    }
}
```

- 26. 编写一个程序，完成以下操作：让用户输入一个字符串，然后遍历该字符串，指出其中每个字符的类型，是数字、字母、标点、空格还是分隔符。对于任何其他类型的字符，只需指示它是未指定字符。输出格式如下：<索引号（从 1 开始)>.<字符><字符类型>

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter the string you want analyzed: ");
            string s01 = Console.ReadLine();
            if (s01.Length < 1)
            {
                Console.WriteLine("Nothing entered. Bye bye.");
                Console.ReadKey();
                return;
            }
            for (int index = 0; index < s01.Length; index++)
            {
                if (Char.IsLetter(s01, index))
                    Console.WriteLine("{0}. {1} is a letter", index + 1, s01[index]);
                else if (Char.IsNumber(s01, index))
                    Console.WriteLine("{0}. {1} is a number", index + 1, s01[index]);
                else if (Char.IsPunctuation(s01, index))
                    Console.WriteLine("{0}. {1} is punctuation", index + 1, s01[index]);
                else if (Char.IsWhiteSpace(s01, index))
                    Console.WriteLine("{0}. {1} is white space", index + 1, s01[index]);
                else if (Char.IsSeparator(s01, index))
                    Console.WriteLine("{0}. {1} is a separator", index + 1, s01[index]);
                else
                    Console.WriteLine("{0}. {1} is unspecified", index + 1, s01[index]);
                Console.ReadKey();
            }
        }
    }
}
```

- 27. 我们有以下字符串：>>>>>How are you<<<<<< 使用 String 类的 Trim 方法，删除围绕短语 "How are you" 的多余字符。打印修剪后的字符串。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = ">>>>>how are you<<<<<<";
            char[] chaff = { '>', '<' };
            string s2 = s1.Trim(chaff);
            Console.WriteLine(s2);
            Console.ReadKey();
        }
    }
}
```

建议读者学习第 33 章 字符编码，以便更深入地理解字符及其与 C# 中 char 类型的交互。

## 第 12 章 日期/时间处理与测量

任何计算机语言的重要部分都是能够确定和测量时间，包括确定当前日期和时间（及其子元素，如年、月、日、时、分、秒）、过去或未来的日期和时间、时区、日期和时间差的测量，以及日期/时间输出的格式化。

本章针对上述每个主题提供了练习。此外，还提供了关于测量代码段运行时间的入门练习。

本章使用的关键类包括：DateTime、TimeSpan、TimeZone 和 Stopwatch。

- 1. 编写一个程序，以默认格式打印当前日期和时间。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            Console.WriteLine("The current date & time is {0}", currentDateTime);
            Console.ReadKey();
        }
    }
}
```

- 2. 编写一个程序，以默认格式打印当前 UTC 日期和时间。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTimeUTC = DateTime.UtcNow;
            Console.WriteLine("The current date & time in UTC is {0}", currentDateTimeUTC);
            Console.ReadKey();
        }
    }
}
```

- 3. 编写一个程序：
1. 确定并打印当前时区与 UTC 之间的小时和分钟差。
2. 说明当前时区是 UTC、落后于 UTC 还是早于 UTC。
提示：使用返回 TimeSpan 对象的 DateTime.Subtract 方法。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime currentDateTimeUTC = DateTime.UtcNow;
            // Now we've gotten those 2 values, now find the difference
            TimeSpan timeDiff = currentDateTime.Subtract(currentDateTimeUTC);
            Console.WriteLine("The difference in time is {0} hrs {1} mins", timeDiff.Hours,
                timeDiff.Minutes);
            // Alright we want to state whether we are behind or ahead of UTC
            // this can be easily determined by noting the sign of the returned TimeSpan
            if ((Math.Sign(timeDiff.Hours) == -1) || (Math.Sign(timeDiff.Minutes) == -1))
            {
                Console.WriteLine("My current timezone is behind UTC");
            }
            else if (((timeDiff.Hours) == 0) && (timeDiff.Minutes == 0))
            {
                Console.WriteLine("My current timezone is UTC");
            }
            else
            {
                Console.WriteLine("My current timezone is ahead of UTC");
            }
            Console.ReadKey();
        }
    }
}
```

- 4. 打印 DateTime 对象的组件

确定当前日期和时间，然后打印以下组件：年、月、日、星期、小时、分钟、秒、毫秒。

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;

            int currentYear = currentDateTime.Year;
            int currentMonth = currentDateTime.Month;
            int currentDay = currentDateTime.Day;
            string currentDayOfWeek = currentDateTime.DayOfWeek.ToString();
            int currentHour = currentDateTime.Hour;
            int currentMinute = currentDateTime.Minute;
            int currentSec = currentDateTime.Second;
            int currentMilliseconds = currentDateTime.Millisecond;

            Console.WriteLine("The year is {0}", currentYear);
            Console.WriteLine("The month is {0}", currentMonth);
            Console.WriteLine("The day is {0}", currentDay);
            Console.WriteLine("The day of the week is {0}", currentDayOfWeek);
            Console.WriteLine("The hour is {0}", currentHour);
            Console.WriteLine("The minutes are {0}", currentMinute);
            Console.WriteLine("The seconds are {0}", currentSec);
            Console.WriteLine("The milliseconds are {0}", currentMilliseconds);
            Console.ReadKey();
        }
    }
}
```

- 5. 确定当前日期，并打印它是当年的第几天。

