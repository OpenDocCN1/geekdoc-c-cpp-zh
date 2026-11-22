
int zz = 10;
switch(zz)
{
    case 5:
    Console.WriteLine("zz is equal to 5");
    break; // means end of this particular block. You exit the case (& thus the switch block)
    // at break statements.
    case 6:
    case 7:
    Console.WriteLine("zz is equal to 6 or 7");
    // See that we can combine multiple cases in one block.
    break;
    case 8: case 9: case 10:
    Console.WriteLine("zz is equal to 8, 9 or 10");
    break;
    default:
    Console.WriteLine("Default covers anything not covered by a case!");
    break;
}

13. 让用户输入月份的前三个字母，然后向用户打印出该月份有多少天。使用 switch 语句实现。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter the month for which you want to know the number of days: ");
            string month = Console.ReadLine();
            if (month.Length < 3)
            {
                Console.WriteLine("The length of the month should be at least 3 characters");
                Console.WriteLine("exiting....");
                return;
            }
            month = month.ToLower(); // For uniform processing
            month = month.Substring(0, 3); // 3-leftmost characters
            switch (month)
            {
                case "jan": case "mar": case "may": case "jul": case "aug": case "oct": case "dec":
                Console.WriteLine("This month has 31 days");
                break;
                case "apr": case "jun": case "sep": case "nov":
                Console.WriteLine("This month has 30 days");
                break;
                case "feb":
                Console.WriteLine("This month has 28 days");
                break;
                default:
                Console.WriteLine("Invalid month. Enter at least the first 3 letters of a month");
                break;
            }
            Console.ReadKey();
        }
    }
}
```

14. 在我们的酒店，我们为常客提供奖励卡。共有三种卡级别，即金卡、银卡和铜卡，其中铜卡为最低级别。各级别的权益如下：

- 所有级别均可获得客房
- 铜卡 = 增加免费停车 + 报纸
- 银卡 = 铜卡级别功能 + 早餐
- 金卡 = 银卡级别功能 + 一份晚餐

编写一个程序，输入一个字符串以指示客户所在的级别，然后使用 switch 和 goto 命令，详细打印出每个级别的所有权益。确保不重复代码。

提示：在 switch 块中，可以使用 goto 语句从一个 case 跳转到另一个 case。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("What is the customer reward level: ");
            string customerLevel = Console.ReadLine();
            customerLevel = customerLevel.ToLower(); // for uniformity in processing
            if((customerLevel.Equals("bronze")==false)&
            (customerLevel.Equals("silver")==false)&
            (customerLevel.Equals("gold")==false))
            {
                Console.WriteLine("Guest level must be one of Bronze, Silver or Gold. Exiting");
                return;
            }
            Console.WriteLine("Your benefits are:");
            switch (customerLevel)
            {
                case "bronze":
                    Console.WriteLine("\t room");
                    Console.WriteLine("\t free parking");
                    Console.WriteLine("\t included newspaper");
                    break;
                case "silver":
                    Console.WriteLine("\t included breakfast");
                    goto case "bronze";
                    // see the use of goto within a switch statement
                    // also notice that we do not have to add a break statement at the end of
                    // a case statement where a goto is the last statement therein.
                case "gold":
                    Console.WriteLine("\t included dinner for 1");
                    goto case "silver";
            }
            Console.ReadKey();
        }
    }
}
```

注解：建议使用调试器逐步执行解决方案，以跟踪 goto 语句在各个 case 之间移动的方式，特别是在 case "gold" 中，它会跳转到 case "silver"，而 case "silver" 本身又会跳转到 case "bronze"。
还要注意，使用 switch 块并不是解决这个特定问题的最佳方法，因为 goto 语句带来的“跳来跳去”并不能呈现出最优雅的解决方案。在代码中通常不鼓励使用 goto 语句；本示例中使用它是为了向你展示如何在 switch 块中使用 goto 语句。

## 第 7 章. 数组

数组是任何计算机语言中方便且必不可少的部分，因为它们可以将数据项组合在一起作为单个索引单元。在本章中，你将有机会练习并提升在 C# 中使用数组的技能。本章中介绍的练习包括数组声明、创建、初始化、赋值、访问、复制、秩确定、反转、子集操作、排序和元素搜索。还介绍了多维数组的练习。

本章使用的关键类是 Array 类。

| 1. | 在 C# 中，什么是数组？ | 数组是带有索引列表项的数据元素。此索引是整数索引。 |
| --- | --- | --- |
| 2. | 所有数组继承的基类是什么？ | 抽象类 Array。所有数组都具有该类的行为（方法、属性等）。请查看此类的定义，以便很好地了解 C# 中数组支持的功能。 |
| 3. | 我有一个按如下方式定义的整数数组：int[] intArray = new int[3]; 用文字解释此声明语句中每个部分的含义。 1. int[] 是我们要定义的类型，在此例中为整数数组。在变量声明中，名称后面的 [] 表示它是当前类型（此例中为 int）的数组。 2. intArray 是我们为这个整数数组选择的变量名。 3. new int[3] 表示我们要求系统为 3 个整数的数组分配空间。 4. = 这表示新分配的整数数组将由等号左侧的变量名 intArray 来标识。 | |
| 4. | 数组的第 1 个索引是什么？ | 0。C# 中的数组始终从索引 0 开始。 |
| 5. | 编写一行代码，实例化一个名为 intArray 且可容纳 20 个整数的数组。 | int[] intArray = new int[20]; |
| 6. | 将值 2 赋给上面定义的数组的第 1 个索引。 | intArray[0] = 2; // 请记住，第 1 个索引是 0 |
| 7. | 将值 800 赋给上面数组的第 1 个索引。 | intArray[0] = 800; 注意：这只是覆盖了之前设置的内容。 |
| 8. | 将值 17 赋给前面定义的数组 intArray 的第 3 个索引。 | intArray[2] = 17; |
| 9. | 编写一个程序，实例化一个名为 intArray01 且可容纳 50 个整数的整数数组。使用 Array 类的 Length 属性打印出数组的长度。 | |

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[50];
            int ArrayLength = intArray01.Length; // The length of the array
            Console.WriteLine("The length of the array is {0}", ArrayLength);
            Console.ReadKey();
        }
    }
}
```

10. 下面两种数组初始化方法有什么区别？

```csharp
int[] intArray01 = new int[5];
intArray01[0] = 10;
intArray01[1] = 11;
intArray01[2] = 12;
intArray01[3] = 13;
intArray01[4] = 14;
```

与之对比：

```csharp
int[] intArray01 = new int[] { 10, 11, 12, 13, 14 };
```

在此示例中，两者完全没有区别。当你将数组硬编码到程序中，并且希望数组长度与用于初始化的元素数量匹配时，第二种方法非常方便。在这种情况下（第二种情况），编译器通过计算大括号中逗号分隔的项目数量来推断数组所需的元素数量。

然而，第一种初始化方法的好处是，我们可以声明一个大小大于计划初始化的元素数量的数组，而第二种方法则相反，编译器仅分配与实例化时指定的元素数量相同的数组空间。

尽管如此，无论选择哪种方法，C# 都提供了修改已存在数组中已分配空间数量的能力。

11. 我们有一个名为 intArray01 的 int 数组，包含 5 个元素，如下所示：
[0] - 10
[1] - 11
[2] - 12
[3] - 13
[4] - 14

编写一个程序来反转数组的内容。现在，数组内容应变为：
[0] - 14
[1] - 13
[2] - 12
[3] - 11
[4] - 10

打印反转后的数组。
提示：方法 Array.Reverse

```csharp
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int[] intArray01 = new int[5];
 intArray01[0] = 10;
 intArray01[1] = 11;
 intArray01[2] = 12;
 intArray01[3] = 13;
 intArray01[4] = 14;

 Array.Reverse(intArray01);
 Console.WriteLine("intArray01's contents are now {0},{1},{2},{3},{4}",
 intArray01[0], intArray01[1], intArray01[2],
 intArray01[3], intArray01[4]);
 Console.ReadKey();
 }
 }
```

12. 反转数组的子集
我们有一个名为 intArray01 的整数数组，包含 5 个元素，如下所示：
[0] - 10
[1] - 11
[2] - 12
[3] - 13
[4] - 14

```csharp
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int[] intArray01 = new int[] {10,11,12,13,14};
 int startIndex = 1;
 int numElements = 3;
```
