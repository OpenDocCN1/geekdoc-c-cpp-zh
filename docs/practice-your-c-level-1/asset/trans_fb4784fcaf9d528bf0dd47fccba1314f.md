

## 第 9 章。控制台处理 II：更多关于输入

有时，控制台应用程序需要用户交互，即通过键盘输入。这就要求我们正确理解如何请求和解释从键盘输入的数据。从键盘读取的数据始终由计算机作为字符字符串接收（无论数据是否为数字），因此有必要知道如何将非字符串输入（特别是数字）转换为其适当的类型以供使用。许多数值类中存在的 TryParse 方法以及 Parse 类中的方法提供了实现此转换的手段。基于第 2 章的练习，本章的练习涉及正确解释控制台输入的主题。

本章的练习还将利用并进一步提升您在条件处理、字符串和数字方面的技能。

注意：本章的练习使用 out 关键字，它允许被调用的方法（在此情况下为 TryParse）实际上设置调用方法中变量的值。out 关键字在第 28 章“按引用传递，按值传递”中进行了更全面的探讨。

- 1. 运行以下程序后，变量 status 和 int01 包含什么？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = "123";
            int int01;
            bool status = false;
            status = Int32.TryParse(s1, out int01);
        }
    }
}
```

结果：status = true, int01 = 123
Int32.TryParse 方法会检查传递给它的字符串，如果它是字符串形式的整数值，则将其转换为整数，并将值放入传递给它的整数变量中（注意使用 out 关键字；此关键字将在后面的章节中直接介绍。目前，只需理解它允许被调用的方法修改传递给它的变量的值即可）。

- 2. 要求用户输入两个整数，然后将它们相加并打印出和。如果输入的数据不是整数，则无法进行计算，因此在这种情况下，输出一条语句指示哪个数字/哪些数字有误，然后退出程序（提示：使用 Int32.TryParse 方法将控制台输入的数字转换为整数）。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sInt01; // To hold the string representation of the 1st entered integer
            string sInt02; // To hold the string representation of the 2nd entered integer
            int iInt01; // To hold the int value as converted from the string representation
            int iInt02; // To hold the int value as converted from the string representation
            int iTotal; // will be used to hold the sum of both integers
            bool bSuccessfulConversion01 = false;
            bool bSuccessfulConversion02 = false;

            Console.Write("Please enter the 1st integer: ");
            sInt01 = Console.ReadLine();
            Console.Write("Please enter the 2nd integer: ");
            sInt02 = Console.ReadLine();

            // Now see whether the strings entered were indeed integers or not

            bSuccessfulConversion01 = Int32.TryParse(sInt01, out iInt01);
            bSuccessfulConversion02 = Int32.TryParse(sInt02, out iInt02);
            // If indeed the entered strings were integers, using the out keyword the method
            // TryParse puts their integer equivalents into the variables iInt01 & iInt02 respectively.

            // Alright, let us see if we have to avoid doing the calculation
            if ((bSuccessfulConversion01 == false) || (bSuccessfulConversion02 == false))
            {
                if (bSuccessfulConversion01 == false)
                {
                    Console.WriteLine("The first entry is not an integer");
                }
                if (bSuccessfulConversion02 == false)
                {
                    Console.WriteLine("The second entry is not an integer");
                }
                Console.WriteLine("Cannot do the calculation for the reason(s) noted above");
            }
            else
            {
                iTotal = iInt01 + iInt02;
                Console.WriteLine("Both are integers. The sum is {0}", iTotal);
                Console.ReadKey();
            }
        }
    }
}
```

- 3. 按以下方式改进前一个练习的解决方案：
  出错时，让代码写出以下错误语句中适当的一条：
  1. “第一个输入不是整数，但第二个是。”
  2. “第二个输入不是整数，但第一个是。”
  3. “两个输入都不是整数。”
  如果两个输入都是整数，则说明这一点，将它们相加并打印出它们的和。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sInt01, sInt02; // As with exercise above.
            int iInt01, iInt02, iTotal; // As with exercise above.
            bool bSuccessfulConversion01 = false;
            bool bSuccessfulConversion02 = false;

            Console.Write("Please enter the 1st integer: ");
            sInt01 = Console.ReadLine();
            Console.Write("Please enter the 2nd integer: ");
            sInt02 = Console.ReadLine();

            // Now see whether the strings entered were indeed integers or not
            bSuccessfulConversion01 = Int32.TryParse(sInt01, out iInt01);
            bSuccessfulConversion02 = Int32.TryParse(sInt02, out iInt02);

            // Alright, let us see if we have to quit
            if ((bSuccessfulConversion01 == false) && (bSuccessfulConversion02 == false))
                Console.WriteLine("Both entries are not integers");
            else if ((bSuccessfulConversion01 == false) && (bSuccessfulConversion02 == true))
                Console.WriteLine("The first entry is not an integer but the second is");
            else if ((bSuccessfulConversion01 == true) && (bSuccessfulConversion02 == false))
                Console.WriteLine("The second number is not an integer but the first is");
            else
            {
                iTotal = iInt01 + iInt02;
                Console.WriteLine("Both are integers. The sum is {0}", iTotal);
                Console.ReadKey();
            }
        }
    }
}
```

- 4. 在上面的答案中，if 和 else if 语句之后，if 和 else if 条件之后应该运行的语句周围没有花括号，但 else 之后的两个语句周围有花括号。为什么？

当条件语句确定为真且只有一个单独的程序语句应运行时，它不需要花括号。但是，如果有多个语句（例如，参见上面答案中由 else 条件控制的代码部分），则必须在它们周围加上花括号。

- 5. 要求用户输入第一个字符串，然后输入第二个字符串。如果字符串相同，则输出语句“The strings are the same”，否则输出语句“The strings are different。”

提示：使用静态方法 `String.Equals`。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s01, s02;
            bool bComparisonValue;
            Console.Write("Please enter the first string: ");
            s01 = Console.ReadLine();
            Console.Write("Please enter the second string: ");
            s02 = Console.ReadLine();
            bComparisonValue = String.Equals(s01, s02);
            if (bComparisonValue == true)
                Console.Write("The strings are the same!");
            else
                Console.Write("The strings are different!");
        }
    }
}
```

- 6. 使用实例方法 `<string>.Equals` 重做前一个练习。

只需将上面代码中的行：
`bComparisonValue = String.Equals(s01, s02);`
替换为以下行：
`bComparisonValue = s01.Equals(s02);`

此解决方案与前一个练习中的解决方案的区别在于，使用 `String.Equals(s01, s02)` 时，我们在询问“这些字符串是否相等？”。使用 `s01.Equals(s02);` 时，我们在说“我是 s01，你 s02 等于我吗？”。

- 7. 让用户输入第一个字符串，然后输入第二个字符串。打印出哪个字符串在字母顺序中排在前面。如果两者都是同一个字符串，则告知用户这一事实。忽略字符串的大小写。

