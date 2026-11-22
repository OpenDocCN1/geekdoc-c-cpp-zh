# C# Level 1 实践指南





## 简介

欢迎阅读《练习你的 C# 第 1 级》！本书旨在通过练习，提高读者在 C# 编程方面的知识、技能和信心。本书呈现了 900 多个精心设计的练习及其解答，以帮助实现这一目标。

本书旨在帮助你实现四个重要目标。我们希望帮助你快速实现以下目标：

- (1) 牢固掌握该语言的基础知识
- (2) 对本书所呈现的知识具有高保留率，
- 从而提高你在该级别上使用 C# 编程以及继续深入学习该语言的 (3) 技能和 (4) 信心。

本书帮助实现这些目标的两个主要手段是：首先是正确排序章节及其内容，其次是我们独特的问题结构。我们将在下文解释。

### 通过正确的章节和问题顺序实现理解、保留、技能和信心

关于驾驶飞机，我有如下说法：“尽管驾驶舱里有大量按钮，但如果你按正确顺序学习，驾驶飞机就很容易。”当按正确顺序学习和理解时，你会轻松记住每个按钮的位置及其功能。学习 C# 也是同样的道理。因此，在本书中，该语言的子主题按适合学习该特定语言的适当顺序呈现，从而帮助记忆。随着读者逐章深入，其 C# 知识和技能会以有条不紊的方式建立起来。

### 通过最佳问题结构实现理解、保留、技能和信心

如前所述，本卷的目标之一是帮助辅助理解，并帮助辅助所学内容的保留。在互联网普及之前，开发人员必须在脑中保留高度的知识（不仅仅是事实），仅在必要时参考文本。但是，现在，由于对手头语言的学习和练习不当，开发人员可能会花大量时间在网上寻找问题的“点解决方案”，而不是花时间好好学习语言的基础知识。

那么，本卷如何辅助理解？如何辅助保留？如何帮助加快学习速度？它通过以下练习结构辅助理解、保留和学习速度：

### 每个练习通常向读者呈现一个概念/方法

就像我们学习字母表时，是一个字母一个字母地学的。因此，在本卷中，适当数量的编程练习要求仅使用单个 C# 方法作为练习解决方案的关键。这使读者能够专注于这个单一方法，从而帮助理解和记忆。

当然，也会呈现包含多个概念的问题。

### 编程问题通常会直接向读者提供提示

这是本书练习的一个非常重要的特性。我们来解释原因。

你看，如果对读者不熟悉或只略知一二的主题提出一个练习，读者会搜索（很可能在互联网上）可能的解决方案。这需要时间。这浪费时间。事实上，对于更复杂的主题，读者可能会花大量时间阅读潜在解决方案，以至于当他最终找到一个解决方案时，他实际上已经忘记了自己是如何找到的，并且太疲惫而无法真正记住解决方案！更好的做法是，如本卷所做的那样，提供“提示”，指定问题解决方案中所包含的精确 C# 方法，以便读者可以有益地花时间研究与解决手头问题和实现解决方案相关的精确方法/语言特性。这种专注也有助于记忆。

### 逆向问题结构

有些主题有些深奥。与其要求读者针对这些主题提出问题的解决方案，不如将完成的代码作为问题呈现，并要求读者分析所呈现的解决方案。此类练习的意图显然是教导读者所涉及的主题。同样，这节省了时间，让用户专注于学习材料，而不是花大量时间搜索解决方案。

读者会发现这种问题结构非常有帮助。

敏锐的读者实际上会观察到，尽管这确实被称为练习册，但许多解决方案的结构就像是在实际教授所呈现的 C# 主题一样。

### 鼓励

鼓励读者不要将本书中的练习数量视为压倒性的，而应将其视为开始掌握该语言的机会。多年前我读过一本编程书，其前言通过声明“这并不难”让我放心。所以我要对你说：“请放松！这其实没什么！”给你一个提示；如果你卡住了，就直接去读答案；这就是它存在的目的。此外，如前所述，大量练习都有提示，可帮助你快速确定解决方案，并帮助你保留材料。

### 目标受众

预计本书将满足初级到早期中级 C# 开发人员以及寻求对本文所呈现主题进行实践复习的人员的需求。本书预见的以下使用场景：

- 对于没有 C# 经验的个人，本书旨在作为 C# 编程书籍的配套文本，帮助读者通过练习巩固其在 C# 方面的理解、知识和技能。
- 对于这个级别的回归 C# 程序员，考虑到练习及其解答的深度和广度，完成本书中的练习即可作为教材。
- 喜欢通过练习学习的程序员会发现这是一本合适的书籍。
- 课堂教师会很高兴地发现，本书是确保学生精通 C# 编程并拥有坚实基础的强大工具。

### 编程水平

本卷内容面向 C# 初学者到早期中级 C# 程序员。





## 关于 C# 6.0

C# 的最新版本 C# 6.0 已于 2015 年 7 月向公众发布。本书包含一组适当的练习，涉及此版本 C# 的新功能。鉴于此版本的新颖性，本书中的 C# 6.0 练习被明确标注为 6.0 版本，符号“(6.0)”将出现在这些特定练习之前。此外，索引包含一个单独的部分，指出所涉及的 C# 6.0 主题/功能。

## 本书是什么，本书不是什么

本书是一本面向初学者到早期中级 C# 程序员的已解答 C# 练习书。本书的总体目标是确保读者能够熟练使用 C# 作为编程语言。
本书中的所有编码练习均为 C# 控制台应用程序。特别是，本书 _不_ 涵盖图形用户界面开发，读者当然理解，对语言本身的恰当掌握是实现完整解决方案的必要基础。

## 内容结构

本书按章节结构组织，每章涵盖一个主要主题（或其部分）。主题之间的重叠内容在相应的章节中进行处理。

## 章节图例/结构

练习按顺序编号。问题编号列统一位于页面左侧。每个练习的解答出现在练习旁边或紧随其下方。

问题列中出现 **_M_** 表示必须手动执行的操作；例如，将 USB 闪存盘/驱动器插入计算机的指令。

问题列中出现 **_E_** 后跟数字表示这是给读者解决的额外未解答练习。这些练习出现在章节末尾。

## 如何使用本书

初学者建议按顺序阅读各章。
课堂讲师或仅仅是复习 C# 知识的个人可以按最适合其需求的顺序阅读各章。

## 使用本书所需内容

要实现本书中的练习，您需要安装 Microsoft Visual Studio® Express 2012（或更高版本），并确保安装 C# 组件。实现 C# 6.0 练习需要 Visual Studio 2015。这些产品可在 Microsoft 网站上免费获取。

用户还需要访问免费提供的 Microsoft MSDN .NET 在线文档。

本书的代码可从出版社网站下载。

## 关于作者

Ayodele “Ayo” Agboola 拥有加拿大滑铁卢大学电气工程学位。他有幸编程超过 30 年，最初是个人编程，随后转为专业编程。作为专业人士，他曾在全球担任多种角色，包括开发、项目管理和培训，为电信服务提供商实施各种规模的软件解决方案。

## 致谢

Oluwa lọṣẹ ẹyì; ò sì jé ohun iyanu lójú wa！

并感谢所有共享知识为此做出贡献的人。

## 第 1 章. 初学者入门

在本概要章节中，介绍了一组简短的练习，涉及 C# 控制台应用程序的基本结构，以及大量基本 C# 编程主题，以确保读者熟悉 C# 控制台应用程序的基本结构，并复习读者所学主题的知识。

在 Visual C# 中启动新控制台应用程序项目时（我们将项目命名为 PracticeYourCSharp），代码窗口中将出现以下内容：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

| 1. | 关于上面显示的代码块，语句 `using System;`、`using System.Collections.Generic;`、`using System.Linq;` 等是什么意思？ |
| --- | --- |
| | 这些语句中的每一条都引用一个 **命名空间**。命名空间是类以及其他 C# 类型的分组（这些其他 C# 类型包括枚举、接口等，将在后续章节中介绍）。由命名空间的开发者决定将哪些 C# 类型分组到给定的命名空间中。 |
| | 命名空间可以包含 **嵌套命名空间**；嵌套命名空间是开发者认为逻辑上应在另一个命名空间内一起分组的 C# 类型集合。这就是为什么你会看到类似 `using System.Linq;` 的语句，其中 `System.Linq` 是命名空间 `System` 内的嵌套命名空间。 |
| | 那么，为什么你需要告知编译器你正在程序中 `using` 特定的命名空间呢？原因是为了让编译器知道在哪里找到你想在程序中使用的 C# 类型，并将包含这些类型的命名空间与你的程序一起编译。你正在使用其内容的命名空间实际上已成为你程序的一部分。 |
| | 编译器无法将所有现有命名空间与你的程序一起编译，因为 (1) 内置命名空间太多，因此你的编译后程序会臃肿，且 (2) 编译器不知道你想使用的所有命名空间的名称，因为你可能自己创建了一些，并需要将它们的名称告知编译器。 |
| | 你也可以创建自己的命名空间。事实上，可以看出编译器期望我们打算创建一个命名空间，默认情况下会给我们一个与项目同名的命名空间，即 `PracticeYourCSharp`。我们在本书的练习中使用这个命名空间 `PracticeYourCSharp`。 |
| | `using` 语句的另一个好处是，它允许我们避免编写方法的完全限定名称。例如，我们可以编写 `Console.WriteLine("Hello");`，而不是 `System.Console.WriteLine("Hello");`，后者是其完全限定名称（`Console` 是命名空间 `System` 中的一个类）。 |





这种好处之所以存在，是因为我们声明了正在使用 System；C# 编译器知道要在所有包含的命名空间中查找 Console.WriteLine，以解析方法本身的全名。

总之：命名空间是一组 C# 类型。你必须在程序中声明，你正在使用应用程序中所用到的任何命名空间。你可以通过声明你正在使用 <namespace name> 来做到这一点。

当你在 Visual C# 中启动新项目时，代码窗口中默认存在的命名空间是最常用的那些。

- 2. 在本章开头呈现的代码块中，我们看到以下语句：
namespace PracticeYourCSharp
这意味着什么？

这意味着我们正在创建一个名为 PracticeYourCSharp 的自己的命名空间。
有关命名空间的定义，请参见前一道练习的答案。

- 3. 单个代码文件中可以有多少个命名空间？

没有限制。

- 4. 在本章开头呈现的代码块中，我们看到语句 class Program。这意味着什么？

这表明我们正在创建一个名为 Program 的类。所有 C# 代码都必须在一个类中。
这是打开编辑器时呈现的默认类名。
（有关类的定义，请参见第 24 章。）
我们最终将在本书中创建和使用许多不同的类。

- 5. 运行程序时，编译器查找以调用/执行的方法的名称是什么？

Main
你想要运行的每个程序都必须始终有一个名为 Main 的方法（方法名区分大小写）。

- 6. 写出方法 Main 可能的不同方法声明。

Main 只能是以下之一：

- 1. static void Main()
- 2. static void Main(string[] args)
- 3. static int Main()
- 4. static int Main(string[] args)

注释：
- Main 只能返回 int 类型的值或根本不返回任何值（由类型 void 指示）。
- Main 始终是静态方法。

- 7. 除了方法修饰符 static 之外，还可以对方法 Main 使用什么其他方法修饰符？

没有其他。Main 始终是静态方法。
诸如 static 之类的方法修饰符在关于类的第 24 章中介绍。

- 8. 下面的代码示例不同，但完全等价。解释为什么会这样。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello");
            Console.ReadKey();
        }
    }
}
```

```csharp
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            System.Console.WriteLine("Hello");
            System.Console.ReadKey();
        }
    }
}
```

在左侧的代码示例中，因为我们声明了正在使用 System 命名空间，所以不必给出该命名空间中方法的完全限定名，因此可以编写 Console.WriteLine 和 Console.ReadKey。在右侧的示例中，我们没有写出我们正在使用包含类 Console 的命名空间，而方法 WriteLine 和 ReadKey 出现在该类中，因此必须给出该命名空间中类中方法的完全限定名；完全限定名要求命名空间的名称作为完全限定方法名称的第一部分。

- 9. (6.0) 下面的程序与前一问题中的任一程序等价。解释为什么。

```
using System;
using static System.Console;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            WriteLine("Hello");
            ReadKey();
        }
    }
}
```

此程序使用 using static 编译器指令，它有助于调用已发出 using static 指令的类中的静态方法，而无需在相关静态方法名称前加上类名。在上面的示例代码中，方法 WriteLine 和 ReadKey 是类 Console 中的静态方法，而该类本身位于命名空间 System 中。在引入此功能之前，相同的程序必须以与前一问题中的第一个示例相同的方式编写。using static 功能的作用是帮助减少静态方法类名的输入量。

- 10. 在下面的代码片段中，我们有关键字 return。这个关键字做什么？

```
static void Main(string[] args)
{
    return;
}
```

return 关键字在执行时，会导致其运行所在的方法立即终止，并将控制权返回给调用方法。对于由操作系统调用的方法 Main，Main 中的 return 语句会退出程序并将控制权返回给操作系统。总之，我们可以说 return 的意思是“退出当前正在运行的方法，并将控制权返回给调用此方法的任何人”。

- 11. 解释下面这行代码（当放在方法中时）的作用：return (55);

上述代码执行以下两项操作：
1. 它将值 55 传回调用包含 return (55); 语句的方法的任何方法。
2. return 语句会导致立即退出其出现所在的方法（从而终止其出现所在方法的执行），并将控制权返回给调用它的方法。

### 注释

- 12. 字符序列 // 在程序的一行中出现时是什么意思？

这个双正斜杠表示同一行中其后的任何文本都是注释，因此编译器应忽略它。

- 13. 下面的代码片段的输出是什么？

```
/*
Console.WriteLine("Hello");
Console.ReadKey();
*/
```

不会输出任何内容。
原因是片段中的整个代码块都被注释了，如起始注释定界符 /* 和结束注释定界符 */ 所示。

问题中的定界代码是多行注释的示例。

## 实例成员与静态成员简要介绍

以下问题的目的是让读者回顾类中实例成员和静态成员之间的区别。这是必要的，因为在我们实际进入详细讨论类的章节之前，会遇到许多这样的成员。

- 14. 我们有以下类定义：

```csharp
class Man
{
    public static string gender = "male";
    public string FirstName;
    public string LastName;
}
```

指出哪些是类的静态成员，哪些是实例成员。

这个类的唯一静态成员是字符串 gender。这可以通过其定义中的方法修饰符 static 来识别。

字符串字段 FirstName 和 LastName 是类的实例成员。

- 15. 在方法 Main 中显示名为 man01 的类 man 的对象的实例化（创建）。之后，将 man01 的 FirstName 字段设置为“Adam”，然后打印字段 man01.FirstName。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Man
    {
        // Our earlier created class Man. We put it in the same namespace as the class Program
        public static string gender = "male";
        public string FirstName;
        public string LastName;
    }

    class Program
    {
        static void Main(string[] args)
        {
            Man man01 = new Man(); // We have now created an object named man01 of the class Man.
            man01.FirstName = "Adam"; // FirstName is a “public” field so we can set it in any method
            Console.WriteLine("{0}", man01.FirstName);
            Console.ReadKey();
        }
    }
}
```

- 16. 静态类成员和实例成员之间有什么区别？

静态类成员是“属于”类的成员，而实例成员“属于”类的各个实例。

静态类成员相对于类调用，而实例成员相对于实例化对象调用。我们可以通过下面使用先前定义的类 Man 的 4 行代码示例片段来看到这一点：

| 代码 | 注释 |
|---|---|
| `Man man01 = new Man();` | 类 Man 中名为 man01 的对象的实例化 |
| `man01.FirstName = "John";` | 观察实例字段 FirstName 是相对于对象实例调用的 |
| `man01.LastName = "Doe";` | 上述观察同样适用于此实例字段 |
| `Console.Write(Man.gender);` | 观察如何访问静态字符串 gender；在此情况下，它是相对于类名 Man 访问的，而不是相对于对象名 man01.gender（你可以尝试以查看结果），它始终是相对于类访问的。类中静态成员的内容适用于类的所有实例。 |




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



| | 长整型（long）支持。 | 这是 -2^63 到 2^63 - 1 的范围。 |
|---|---|---|
| 27. | 表示一个 long 需要多少个字节？ | 8 字节 |

**28.** 编写一个程序，将名为 `firstlong` 的 long 变量初始化为 7,000,000,000，然后将该变量打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            long firstlong = 7000000000;
            Console.WriteLine("The value of firstlong={0}.", firstlong);
            Console.ReadKey();
        }
    }
}
```

**29.** 编写一个程序，将名为 `longDefault` 的 long 变量初始化为 long 整型的默认值，然后将 `longDefault` 打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            long longDefault = default(long);
            Console.WriteLine("The default value of a long ={0}.", longDefault);
            Console.ReadKey();
        }
    }
}
```

### 无符号长整型

| 30. | 说明无符号长整型（ulong）支持的值的范围。 | 0 到 18,446,744,073,709,551,615，即 0 到 2^64 - 1 的范围。 |
|---|---|---|
| 31. | 表示一个无符号长整型（ulong）需要多少个字节？ | 8 字节 |

**32.** 编写一个程序，将 ulong 变量 `firstULong` 初始化为 11,446,744,073,709,551,113，并将 `firstULong` 打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ulong firstULong = 11446744073709551113;
            Console.WriteLine("firstULong={0}.", firstULong);
            Console.ReadKey();
        }
    }
}
```

**33.** 编写一个程序，将 ulong 变量 `ulongDefault` 初始化为 ulong 的默认值，然后将 `ulongDefault` 打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ulong ulongDefault = default(ulong);
            Console.WriteLine("Default value of ulong={0}.", ulongDefault);
            Console.ReadKey();
        }
    }
}
```

### 浮点数（float, double, decimal）

| 34. | float 类型允许的值的范围是多少？ | -3.402823 x 10^38 到 3.402823 x 10^38 |
|---|---|---|
| 35. | 表示一个 float 需要多少个字节？ | 4 字节 |
| 36. | float 的精度是多少？ | 7 位有效数字。 |
| 37. | 为什么 float 也被称为 single？ | float 实际上指的是所谓的“单精度浮点数”，这是一种设计为仅占用 4 字节的浮点数格式。 |

**38.** 编写一个程序，初始化一个名为 firstFloat 的单精度浮点变量，值为 7.919876542，并将其值打印到控制台。注意并解释初始化值与打印出的值之间的差异。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float firstFloat = 7.919876542f; // Note the F at the end
            Console.WriteLine("firstFloat={0}.", firstFloat);
            Console.ReadKey();
        }
    }
}
```

观察/解释：输出是 7.919877，而不是输入的数字 7.919876542！原因是 float 类型仅支持 7 位有效数字。还要注意，编译器对输入的值进行了向上舍入（而不是截断）。

**39.** 为什么要给赋给 float 的值加上后缀/后置 F？
原因是 C# 默认任何输入的浮点数都是 double 类型（double 表示“双精度浮点数”），除非该数通过后置 F 明确指示为单精度数。作为实验，你可以修改上面的代码，从数字中删除 F，然后尝试重新编译程序。

**40.** 编写一个程序，打印 float 类型的最小值、最大值和默认值。提示：float.MinValue、float.MaxValue 和 default 运算符。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float floatMin = float.MinValue;
            float floatMax = float.MaxValue;
            float floatDefault = default(float);
            Console.WriteLine("Minimum value of a float={0}.", floatMin);
            Console.WriteLine("Maximum value of a float={0}.", floatMax);
            Console.WriteLine("Default value of a float={0}.", floatDefault);
            Console.ReadKey();
        }
    }
}
```

- **41.** 编写一个程序，打印 C# 支持的最小正 float。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float floatSmallest = Single.Epsilon; //recall that a float is also called a single
            Console.WriteLine("smallest possible positive float ={0}.", floatSmallest);
            Console.ReadKey();
        }
    }
}
```

### double

| 42. | double 类型支持的数值范围是多少？ | -1.79769313486232 x 10^308 到 1.79769313486232 x 10^308 |
|---|---|---|
| 43. | 哪个常量表示 double 类型的最小值？ | Double.MinValue |
| 44. | 哪个常量表示 double 类型的最大值？ | Double.MaxValue |
| 45. | 表示一个 double 需要多少个字节？ | 8 字节 |
| 46. | double 的精度是多少？ | 15 位有效数字。（这与 float/single 的精度形成对比。） |
| 47. | 写一行代码，展示名为 firstDouble 的双精度浮点变量的声明和初始化，值为 5.4857990943 x 10^-4。 | double firstDouble = 5.4857990943E-4; |
| 48. | 编写一个程序，打印 double 的最小值、最大值和默认值。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            double doubleMin = Double.MinValue;<br>            double doubleMax = Double.MaxValue;<br>            double doubleDefault = default(double);<br>            Console.WriteLine("Minimum value of a double={0}.", doubleMin);<br>            Console.WriteLine("Maximum value of a double={0}.", doubleMax);<br>            Console.WriteLine("Default value of a double={0}.", doubleDefault);<br>            Console.ReadKey();<br>        }<br>    }<br>} |

### decimal

| No. | 问题/任务 | 答案/代码 |
|---|---|---|
| 49. | decimal 类型的范围是什么？ | -79,228,162,514,264,337,593,543,950,335 到 79,228,162,514,264,337,593,543,950,335，即大约 -7.9x10^28 到 7.9x10^28 |
| 50. | 哪个常量表示 decimal 类型支持的最小值？ | Decimal.MinValue |
| 51. | 哪个常量表示 decimal 类型支持的最大值？ | Decimal.MaxValue |
| 52. | 表示一个 decimal 需要多少个字节？ | 16 字节（128 位） |
| 53. | decimal 类型的精度是多少？ | 28 位有效数字 |
| 54. | 编写一个程序，初始化一个名为 firstDecimal 的 decimal 变量，值为 10973731.568527333，并将该变量打印到控制台。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            decimal firstDecimal = 10973731.568527333m;<br>            Console.WriteLine("firstDecimal={0}.", firstDecimal);<br>            Console.ReadKey();<br>        }<br>    }<br>}<br>注意：注意赋给 decimal 变量的值上应用的后缀 m。在给 decimal 变量赋值时这是必要的。（提示：将 m 视为“money”，因为由于该类型的高精度及其在数基 10 中的内部表示，它更适合表示货币值。） |
| 55. | 编写一个程序，打印 decimal 类型的最小值、最大值和默认值。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            decimal decimalMin = Decimal.MinValue;<br>            decimal decimalMax = Decimal.MaxValue;<br>            decimal decimalDefault = default(Decimal);<br>            Console.WriteLine("Minimum value of a decimal-{0}.", decimalMin);<br>            Console.WriteLine("Maximum value of a decimal-{0}.", decimalMax);<br>            Console.WriteLine("Default value of a decimal-{0}.", decimalDefault);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 56. | 为什么建议将 decimal 类型用于财务计算？ | 至少有以下两个原因：<br>1. 它比其他数字类型具有更多的有效数字。<br>2. 它在内部以数基 10 表示（非常重要），因此不会出现当计算机先将数字转换为数基 2 进行计算，然后再转换回数基 10 供最终用户使用时可能发生的舍入错误（这与其他数基类型不同）。 |
| 57. | 为什么计算机处理 decimal 数字比处理等效整数慢？ | 计算机处理 decimal 类型的数字比处理等效整数慢，因为计算机的自然数基是数基 2，而整数类型在内部以该基表示，而 |



类型为 decimal 的数字以不同的基数（本例中为基数 10）存储和处理，这对计算机来说并不自然。

58. 按大小顺序（从小到大）列出不同的有符号数值整数类型。
sbyte, short, int, long

### 数值后缀

59. 应用于数值以指示其类型的后缀是什么？特别是列出 uint、long、ulong、float、double 和 decimal 各自的后缀。

- uint: U
- long: L
- ulong: UL
- float (also known as single): F
- double: D
- decimal: M

注意：这些后缀不区分大小写。

### 决定哪种数字类型最能代表问题中指示的数字类型

60. 哪种类型最适合表示个人的薪水？
类型 decimal。理由如下：
货币值始终最适合由 decimal 类型的变量表示，因为 decimal 在内部以数字基数 10 表示，而不是大多数其他数字类型的数字基数 2，因此不会因将输入数字的自然基数 10 转换为基数 2 进行计算，再转换回基数 10 以向用户呈现而产生错误。此外，decimal 是一种高精度类型（28 位有效数字），适用于涉及货币值的计算。

61. 哪种类型最适合表示一家拥有 50,000 名员工的公司 20 年的薪资总和？
类型 decimal 最合适，因为我们表示的是货币值，而且它具有高精度（28 位有效数字）。

62. 哪种类型足以处理人的年龄？
类型 byte 足够（除非你也关心年份的小数部分）。理由如下：
- 人的年龄永远不会低于 0。
- 无符号字节的最大值为 255；这是当今寿命的合理上限。
请注意，虽然在本例中无符号字节确实足够，但在实际使用中，int 类型通常用于任何小于 long 的整数值。

63. 世界人口目前约为 72 亿人。应该使用哪种类型来表示？
类型 ulong 是此情况下的合适类型。理由如下：
- 人类是整数单位。
- 人类的计数始终是非负的。
- 这是最接近的、能够容纳至少那么多人数的类型。

64. 一个国家的面积最好由哪种类型表示？
类型 decimal。decimal 类型提供的基数 10 精度适合国家面积这样重要的事项，而且 decimal 类型的范围可以支持所讨论的值。

65. 要计算你有多少个兄弟姐妹，哪种类型最可能是候选者？
byte 就足够了。理由如下：
- 人类是整数单位。
- 几乎没有人会有多达 255 个兄弟姐妹！

66. 哪种类型最适合表示普朗克常数（6.626 086 963 x 10^-34）？
类型 double，因为该数字有 11 位有效数字，而 double 支持最多 15 位有效数字。

67. 光速精确定义为 299 792 458 m/s。哪种类型足以表示它？
uint，甚至 int，因为该数字是一个约 3 亿的整数，小于 int 支持的约 21 亿。

68. 里德伯常数的值为 1.0973731568539 x 10^7。建议使用哪种类型来最好地表示它？
double，因为该数字有 14 位有效数字，而 double 支持最多 15 位有效数字。

69. 电子磁矩与玻尔磁子之比的值为 -1.001 159 652 1859。哪种类型最能表示它？
double 足够，因为该数字有 14 位有效数字，而 double 支持最多 15 位有效数字。

70. 电子 g 因子为 -2.002 319 304 3718。哪种类型最能表示它？
double 足够，因为该数字有 14 位有效数字，而 double 支持最多 15 位有效数字。

71. 电子 g 因子不确定度为 0.000 000 000 0075。哪种类型最能表示它？
double 足够，因为该数字有 15 位有效数字，而 double 支持最多 15 位有效数字。

72. 库仑常数的值为 8.9875517873681764 x 10^9。哪种类型最能表示它？
decimal。该数字有 17 位有效数字，只有 decimal 拥有足够的有效数字（28 位）来支持这样的值。

### 强制类型转换

73. 解释强制类型转换的概念。
强制类型转换是一种语言特性，允许你强制编译器获取变量内容的副本，并将副本转换为另一种类型的格式。
例如，我可以执行以下操作：
int a = 50;
short b = (short)a;
这意味着，给我一个 'a' 的副本，该副本已转换为 short 的内部格式和空间（注意 'a' 本身未更改）。
我们进一步使用 short 和 int 来说明；short 占用 2 字节，int 占用 4 字节。可以说，任何小于或等于 short 宽度的 int 值（即实际值在 -32,768 到 32,767 之间的 int）都可以合法地放入 short 中。但是，我们必须明确告知编译器，我们确实想要将相关 int 的内容复制到 short 中。
请注意，你实际上仍然可以将内容宽度大于较低宽度类型宽度的较高宽度类型强制转换为较低宽度类型；例如，你可以将值大于 32,767 的 int 强制转换为 short；虽然相关值无法放入 short 的空间中，编译器仍会转换该值，但该值会被扭曲，即错误，因为你无法将实际宽度更高的东西正确地放入更小的空间中。
强制类型转换也适用于对象；你可以将给定类的对象强制转换为其任何祖先类的变量。这种能力由多态性概念促进。我们将在类章节中看到这方面的示例。
装箱和拆箱的概念可以被视为一种特殊的强制类型转换。我们将在后续章节中讨论装箱和拆箱主题。

74. 为什么要对变量进行强制类型转换？
当你希望将强制转换后的变量内容放入另一种类型的变量时，就会想要对变量进行强制类型转换。
例如，如果我有一个整数 a=10，鉴于它的值很小，我想将其放入 byte 类型的变量中（支持 0 到 255 的值），我会这样强制转换它：
byte c = (byte)a;
这一行的意思是，获取 int a 内容的副本，并尽可能将其填充到 byte 的格式中。
例如，如果我要将一个 int 和一个 long 相加，并希望结果值放入一个 int 中，由于输出变量的宽度小于至少一个输入变量的宽度，比输出变量大的输入变量必须强制转换为输出变量的宽度。请参见以下示例：

long a=10; int b=50;
int result = (int)a + b;

有些强制转换更为显著。例如，char 类型（表示字符）可以强制转换为整数表示。例如：

char letter = 'A';
int IntegerEquivalent = (int)letter;

通过此强制转换，你现在可以方便地对字符进行排序，因为它们具有明确的数值表示，这有助于按大小排序。

你也可以强制转换对象。例如，如果我有名为 Road 的类的以下对象：
Road x = new Road();

如果需要，我可以例如将其强制转换为终极对象祖先类 object 的对象，如下所示：
object y = (object)x;

（将对象强制转换为其任何祖先类的可行性由多态性概念实现）

我可以将 y 强制转换回 Road 类的对象，如下所示：
Road z = (Road)y;

请注意，如果尝试强制转换一个包含比目标变量类型所能支持的值更高的变量，则会在强制转换中丢失数据。例如，如果我们有以下场景：

int var01 = 75000;
short var02 = (short)var01;

因为变量 var01 的值超过了 short 的最大值，var02 肯定不会包含 75,000，而是一个扭曲的值。

75. 什么是隐式强制类型转换？
隐式强制类型转换是一种场景，即针对当前操作，编译器认为可以将给定类型变量的内容静默地强制转换为更合适的类型，且将该类型强制转换为该类型是安全的。

例如，如果我想将一个 int 加到一个 long 中，并将结果放入一个 long，代码将如下所示：

long a=10; int b = 50;
long result = a + b;

为了执行此计算，编译器必须使 a 和 b 的内容具有相同的类型；在这种情况下，编译器会简单地静默地将 b 强制转换为更宽的类型 long（注意它不会更改 b 本身，只是获取 b 的强制转换值），并将其加到 a 以获得 result。

不会有任何不良影响，因为 int 的范围小于目标输出变量（在此例中为 long）。

现在，如果我有以下场景，其中 result 是 int：

long a=10; int b=50;
int result = a + b;

编译器不会隐式地将变量 a 强制转换为 int。为什么不？因为将给定类型（在此例中为 long）强制转换为较小的类型可能会导致数据丢失。因此，在这种情况下，编译器会坚持要求你自己对变量 a 进行强制转换（如果你确实想要的话），要求你显式地编写以下内容：

int result = (int)a + b;

76. 这个程序有什么问题？

using System;
namespace PracticeYourCSharp
{
class Program
{

它无法编译。无法编译的原因是，在添加 short 或 int 值时，C# 将被添加的值转换为 int，从而产生 int 结果。C# 进行此转换是必要的，因为 C# 未为任何小于 int 的数值类型定义数学运算符。





| Code | Explanation |
| :--- | :--- |
| `static void Main(string[] args) {\n    short a = 5;\n    short b = 2;\n    short result;\n    result = a + b;\n    Console.WriteLine("Result = {0}.", result);\n    Console.ReadKey();\n}` | 要使此代码编译通过，你必须执行以下操作之一：\n(1) result 应声明为 int\n或\n(2) result = (short)(a+b); 也就是说，你必须将计算结果转换为所需的类型（在此例中为 short）。 |

77. 编写一个程序，将以下两个 ushort 值相乘（i=250; j=3）。将结果放入 ushort 中并将结果打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ushort i = 20; ushort j = 3;
            ushort z; // We will use this variable for output
            z = (ushort)(i * j); // Cast for the same reason as the preceding question
            Console.WriteLine("The value is: {0}.", z);
        }
    }
}
```

78. 编写一个程序，将以下两个 ushort 值相乘（i=258; j=300），将结果放入 ushort 并将结果打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ushort i = 250; ushort j = 300;
            ushort result = (ushort)(i * j);
            Console.WriteLine("The value is: {0}", result);
            Console.ReadKey();
        }
    }
}
```

**注意：** 这将打印出 9464 而不是 75000！原因是因为结果值大于 ushort.Max（等于 65535），因此将 4 字节整数值 75000 转换为 ushort（宽度为 2 字节）的结果会产生 9464，这完全不是我们想要的。我们有两种方法来避免此类行为。这些是：

- 1. 始终为计算使用适当大小的类型。
- 2. 使用 checked 关键字，以确保当计算超出范围时触发异常。

79. 编写一个程序，将以下两个 ushort 变量相乘（i=250; j=300）。将结果放入 int 中并将结果打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            ushort i = 250; ushort j = 300;
            int z = i * j;
            Console.WriteLine("The value is: {0}", z);
            Console.ReadKey();
        }
    }
}
```

注意：此处的结果可以成功存储在另一种类型（在此例中为 int）中而不会产生任何负面影响，因为结果的目标类型是 int，如前所述，在 C# 中，针对 short 或 int 进行的计算会产生 int。

### 常量

80. C# 中的常量（const）是什么？

常量是一个具有硬编码且不可更改值的变量。例如，在类 Math 中，有常量 PI 和 E。

你在各自的类中按如下方式定义常量：

```
class <class name>
{
    <access level> const <field type> <field name> = <value>;
}
```

例如，在类 Math 中，常量 PI 和 E 的声明如下：

```
class Math
{
    public const double PI = 3.14159265358979323846; // See the use of the keyword const
    public const double E = 2.71828182845904523534;
}
```

注意：请注意，常量是相对于给定类的。因此，你在代码中访问类 Math 中的 PI 方式为 Math.PI。

81. 编写一个程序，打印内置数学常量 PI 的值。提示：Math.PI

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Math.PI);
            Console.ReadKey();
        }
    }
}
```

82. 编写一个程序，打印内置数学常量 e 的值。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Math.E);
            Console.ReadKey();
        }
    }
}
```

83. 分别编写一行代码，以展示库仑常数和里德伯常数作为公共常量的实现。

```csharp
public const decimal coulombs = 8.9875517873681764e9m;
public const double rydberg = 1.09737315685397;
```

### 内置数学方法、整数溢出、BigMul

84. 编写一个程序，将以下两个整数相加（i=5; j=9；）并将结果打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int i = 5; int j = 9;
            int result = i + j;
            Console.WriteLine("The sum is: {0}.", result);
        }
    }
}
```

85. 给定两个整数 i=5; j=9；编写一个程序，用前者减去后者并将结果打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int i = 5; int j = 9;
            int result = i - j;
            Console.WriteLine("Result = {0}.", result);
        }
    }
}
```

86. 编写一个程序，计算并打印 55 除以 22 的余数。
提示：使用 % 运算符

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int rem = 55 % 22;
            Console.WriteLine("The remainder is {0}.", rem);
        }
    }
}
```

87. 编写一个程序，计算并打印 81.39 的平方根。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float x = 81.39f;
            double result;
            result = Math.Sqrt(x);
            Console.WriteLine("The square root of {0} = {1}.", x, result);
        }
    }
}
```

88. 编写一个程序，计算并打印 180° 的余弦。
提示：使用内置常量 Math.PI 和方法 Math.Cos。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double degrees = 180;
            //convert to radians as the C# trigonometric methods work on radians, not on degrees.
            double radians = (degrees * (Math.PI)) / 180;
            double result;
            result = Math.Cos(radians) ;
            Console.WriteLine("The cosine of {0} degrees is {1}", degrees, result);
        }
    }
}
```

89. 编写一个程序，计算并打印 30° 的正切。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double degrees = 30;
            //1° convert to radians as the C# trigonometric methods work on radians, not on degrees.
            double degreesInRadians = (degrees * (Math.PI)) / 180;
            double result;
            result = Math.Tan(degreesInRadians);
            Console.WriteLine("The tangent of {0} degrees is {1}", degrees, result);
        }
    }
}
```

90. 编写一个程序，计算并打印 60° 的正切。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double degrees = 60;
            double degreesInRadians = (degrees * (Math.PI)) / 180;
            double result;
            result = Math.Tan(degreesInRadians);
            Console.WriteLine("The tangent of {0} degrees is {1}", degrees, result);
        }
    }
}
```

91. 编写一个程序，计算并打印 75° 的正弦。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double degrees = 75;
            double degreesInRadians = (degrees * (Math.PI)) / 180;
            double result = Math.Sin(degreesInRadians);
            Console.WriteLine("The tangent of {0} degrees is {1}", degrees, result);
        }
    }
}
```

92. 给定角度的正弦为 .8660254037。编写一个程序，计算并打印该值对应的角度（以度和弧度表示）。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double sine = .8660254037;
            double degrees, radians;
            radians = Math.Asin(sine);
            degrees = (radians * 180) / Math.PI;
            Console.WriteLine("{0} is the sine of {1} degrees (or {2} radians).", sine, degrees, radians);
        }
    }
}
```

93. 给定角度的余弦为 .8660254037。编写一个程序，计算并打印该值对应的角度（以度和弧度表示）。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double cosine = .8660254037;
            double degrees, radians;
            radians = Math.Acos(cosine);
            degrees = (radians * 180) / Math.PI;
            Console.WriteLine("{0} is the cosine of {1} degrees (or {2} radians)", cosine, degrees, radians);
        }
    }
}
```

94. 给定角度的正切为 .8660254037。编写一个程序，计算并打印该值对应的角度（以度和弧度表示）。

```csharp
using System;
namespace PracticeYourCSharp
{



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





113. 解释 unchecked 关键字的用法。
unchecked 关键字用于确保编译器不对当前的整数计算执行溢出检查。

114. 什么情况下会使用 unchecked 关键字？
当你已打开确保所有整数计算默认均被检查的编译器开关，且希望对应用 unchecked 关键字的计算不执行该检查时，就会使用 unchecked 关键字。

115. 解释 Math.BigMul 方法的功能。
鉴于涉及大整数的计算存在明显的溢出风险，在 C# 中提供的 Math.BigMul 方法用于对整数值进行乘法运算，并返回 long 类型的结果。

116. 我有两个 int 类型的变量：a=Int32.MaxValue 和 b=2，我想将它们相乘。使用 Math.BigMul 进行乘法运算，然后再不使用 Math.BigMul 进行乘法运算。打印出每种情况的结果。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = Int32.MaxValue;
            int b = 2;
            long result = Math.BigMul(a, b);
            Console.WriteLine("result with BigMul = {0}", result);
            Console.WriteLine("result without BigMul = {0}", a * b);
            Console.ReadKey();
        }
    }
}
```

117. 这段代码片段的预期输出是什么？
```csharp
int a = 5;
int b = 0;
Console.WriteLine("{0}/{1}={2}",a,b,(a/b));
Console.ReadKey();
```

程序将停止运行并抛出异常 'System.DivideByZeroException'。
第 32 章“异常”展示了如何处理因异常生成导致的程序停止情况。

118. 编写一个程序，根据给定的变量值确定并打印出以下计算的结果：
float a=0, b=0, c=-1, d=1;
- 1. a/b
- 2. c/a
- 3. d/a

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 0, b = 0, c = -1, d = 1;
            Console.WriteLine("{0}/{1}={2}", a, b, a / b);
            Console.WriteLine("{0}/{1}={2}", c, a, c / a);
            Console.WriteLine("{0}/{1}={2}", d, a, d / a);
        }
    }
}
```

结果
- 1. 0/0 = NaN（即 Not a Number，非数字）
- 2. -1/0 = -Infinity（负无穷大）
- 3. 1/0 = Infinity（正无穷大）

119. 编写一个程序，确定并打印出以下每个计算的结果：
- 1. -∞ + ∞
- 2. ∞ / ∞
- 3. -∞ / -∞
- 4. ∞ / 0
- 5. -∞ / 0

提示：常量 float.PositiveInfinity, float.NegativeInfinity

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
    static void Main(string[] args)
    {
        float a = float.PositiveInfinity;
        float b = float.NegativeInfinity;
        Console.WriteLine("({0}+{1})={2}", b, a, b + a);
        Console.WriteLine("({0}/({1})={2}", b, a, b / a);
        Console.WriteLine("({0}/({1})={2}", a, b, a / b);
        Console.WriteLine("({0})/({1})={2}", a, 0, a / 0);
        Console.WriteLine("({0})/({1})={2}", b, 0, b / 0);
        Console.ReadKey();
    }
}
}
```

结果
- 1. -Infinity + Infinity = NaN
- 2. -Infinity / Infinity = NaN
- 3. Infinity / -Infinity = NaN
- 4. Infinity / 0 = Infinity
- 5. -Infinity / 0 = -Infinity

### 复数

120. 我有以下复数：
a = 10 + 5i
b = 24 + 8i
编写一个程序，完成以下任务：
- 1. 将上述复数分别赋值给变量 a 和 b。
- 2. 分别打印 a 和 b。
- 3. 打印 a 的相位和模。
- 4. 打印 a 和 b 的和。
- 5. 打印 a/b 的结果。
提示：class Complex

注意：为了完成此练习，你可能需要确保程序集引用 System.Numerics 已包含在项目的程序集引用列表中。在 Microsoft Visual Studio 2015 和 2013 中，均可通过菜单选项：PROJECT -> Add Reference 实现。

```csharp
using System;
using System.Numerics; //class Complex is in here
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Complex a, b, c, d;
            a = new Complex(10, 5);
            b = new Complex(24, 8);
            Console.WriteLine("a={0}", a);
            Console.WriteLine("b={0}", b);
            Console.WriteLine("The phase of a={0} radians", a.Phase);
            Console.WriteLine("The magnitude of a={0}", a.Magnitude);
            c = new Complex();
            // Now add them as per the question
            c = a + b; // Overloaded operator + (we discuss operator overloading in a later chapter)
            d = a / b;
            Console.WriteLine("a + b = {0}", c);
            Console.WriteLine("a / b = {0}", d);
            Console.ReadKey();
        }
    }
}
```

### 递增、递减和简写运算符

121. 给定以下已初始化的变量：3
int i=2;
说明语句 i++; 执行后其值是多少。
递增运算符(++) 仅表示相关变量的值应加 1。

122. 给定以下变量：9.46
double i=8.46;
说明语句 i++; 执行后其值是多少。
递增运算符也适用于浮点数，将相关变量的值加 1。

| 问题 | 答案 |
| --- | --- |
| 123. 给定以下变量：int i=26; 说明语句 i--; 执行后其值是多少。 | 25 递减运算符(--) 仅表示相关变量的值应减 1。 |
| 124. 给定以下变量：int i=23; 说明以下语句执行后 j 和 i 的值：int j=++i; | 此语句表示 j = i 递增后的值。因此，在将 i 递增后的值赋给 j 之前，i 先被递增。因此结果为：j=24 i=24 |
| 125. 给定以下变量：int i=23; 说明以下语句执行后 j 和 i 的值：int j=i++; | j=23 i=24 语句 j=i++; 的含义如下：将 i 赋给 j，随后递增 i。因此 j 被赋予 i 的当前值（即 23），随后 i 递增至 24。 |
| 126. 给定以下代码片段：int i=5; j=27; result = i++ + --j; 1. i 的预期值是多少？ 2. j 的预期值是多少？ 3. result 的预期值是多少？ | 1. i = 6 2. j = 26 3. result = 5+26 = 31 换句话说，这行代码的含义如下：result = (i，然后递增 i)，加上 (j 递减后的值) |
| 127. 给定以下代码片段：int i=5; j=27; result = --i - --j; 1. i 的预期值是多少？ 2. j 的预期值是多少？ 3. result 的预期值是多少？ | 1. i=4 2. j = 26 3. result= 4-26 = -22 换句话说：result = (递减 i 减去 递减 j) |
| 简写运算符 | |
| 128. 给定以下变量：int i=26，说明语句 i/=2; 执行后 i 的值。 | i=13 给定语句是 i = i/2 的简写方式（即将 i 除以 2）。 |
| 129. 给定以下变量：int j=9，说明语句 j*=6; 执行后 j 的值。 | j=54 给定语句是 j = j*6 的简写方式（即将 j 乘以 6）。 |
| 130. 给定以下变量：float x=5.2f，说明以下语句执行后 x 的值：x-=2; | 3.2 给定语句是 x = x-2 的简写方式（即将 x 减 2）。 |
| 131. 以下两条语句有什么区别？i+=1; i++; | 没有区别；两者含义相同，即将 i 加 1。 |
| 132. 给定两个数值变量 g 和 y，以下语句是什么意思？g+=y; | 这意味着将 g 增加 y，简言之，g = g+y; |
| 133. 给定两个数值变量 g 和 y，以下语句是什么意思？g*=y; | 这意味着将 g 乘以 y，简言之，这与 g = g*y; 完全相同； |
| 134. 给定两个数值变量 g 和 y，以下语句是什么意思？g/=y; | 这意味着将 g 除以 y，简言之，g = g/y; |
| 135. 给定两个数值变量 g 和 y，以下语句是什么意思？ | 这意味着将 g 减少 y，简言之，g = g-y; |





### BigInteger

136. 如果你有超出 ulong 类型所能处理范围的整数，你会使用哪个数字类来表示它们，为什么？
你将使用 System.Numerics 命名空间中的 BigInteger 类。
此类可以处理任意长度的整数。

137. 将以下两个数字相加并打印出结果：
40,000,000,000,000,000,000,001
19,446,744,073,709,551,611
提示：BigInteger.Parse。
注意：确保将程序集引用 System.Numerics 包含在你的程序集引用列表中，以便实现此练习的解决方案。在 Microsoft Visual Studio 2015 和 2013 中，均可通过菜单选项：PROJECT → Add Reference 实现此操作。

```
using System;
using System.Numerics;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = "4000000000000000000001";
            string s2 = "19446744073709551611";
            BigInteger a = BigInteger.Parse(s1);
            BigInteger b = BigInteger.Parse(s2);
            BigInteger c = a + b;
            Console.WriteLine("{0}+{1} = {2}", a, b, c);
        }
    }
}
```

注意：在此示例中，我们将输入数字从字符串对象转换为 BigInteger 类的对象。

138. 将前一练习中的两个数字相乘并输出结果。
向上述程序中添加以下代码行：
BigInteger d = a * b;
Console.WriteLine("{0} * {1} = {2}", a, b, d);

139. 用前一练习中的第一个数字除以第二个数字并输出结果。
向上述程序中添加以下代码行：
BigInteger e = a/b;
Console.WriteLine("{0} / {1} = {2}", a, b, e);
注意：你将观察到 e = 2，而不是正确的浮点结果。这是因为 BigInteger 仅对整数进行操作。

140. 打印以下数字的最大公约数（GCD）：
50000000000000000001000 和 18446744073709551615

```
using System;
using System.Numerics;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = "50000000000000000001000";
            string s2 = "18446744073709551615";
            BigInteger a = BigInteger.Parse(s1);
            BigInteger b = BigInteger.Parse(s2);
            BigInteger gcd = BigInteger.GreatestCommonDivisor(a, b);
            Console.WriteLine("GCD of {0} & {1} = {2}", a, b, gcd);
            Console.ReadKey();
        }
    }
}
```

### 十六进制数

141. 编写一个程序，将十六进制值 FFF0 赋给名为 i01 的 int 变量。打印出等效的十进制数。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int i01 = 0xFFF0;
 Console.WriteLine(i01);
 }
 }
}
```

142. 编写一个程序，将十六进制值 1EC05 和 F238C 相加。打印出结果的十进制数。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int i01 = 0x1EC05;
 int i02 = 0xF238C;
 int result = i01 + i02;
 Console.WriteLine(result);
 Console.ReadKey();
 }
 }
}
```

注意：稍后我们将看到如何以十六进制打印结果。

### 数值输出格式化

在迄今为止使用的复合格式化输出中，你已在输出字符串中使用每个元素的索引（{index}）结合传递给 Console.WriteLine() 的参数。我们现在进入使用复合格式化进行更精细输出的练习。

143. 解释以下复合格式化字段格式模板的组成部分：
`{index>.<fieldWidth>[:formatString]}`

index 是格式化字符串参数列表中参数的位置。

[-]<fieldWidth> 是一个可选参数，通过减号指示参数是左对齐（-）还是右对齐（无需符号）。fieldWidth 指示输出值所在的字段宽度。

:formatString 是一个可选参数，指示你希望应用于此参数的字段类型特定格式。例如，格式字符串可导致数字显示为货币、十六进制或带有特定小数位数。还可以在此处指定日期不同组件的不同格式选项。请注意，C# 中的每个数据类型都有其自己的格式字符串。

请注意，格式模板中的大括号（[ 和 ]）不是格式字符串的一部分，它们仅用于在此说明中划分复合格式化字符串的不同组件。

### 格式化：对齐

144. 将数字 15、155 和 1555 分别打印在单独的行上，左对齐，字段宽度为 10 个字符。这个 10 个字符宽度的字段应在左侧和右侧由字符 '|' 界定。

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int a = 15, b = 155, c = 1555;
 Console.WriteLine("|{0,-10}|", a);
 Console.WriteLine("|{0,-10}|", b);
 Console.WriteLine("|{0,-10}|", c);
 Console.ReadKey();
 }
 }
}
```

145. 然而，重新打印上述相同的数字，右对齐。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 15, b = 155, c = 1555;
            Console.WriteLine("|{0,10}|", a);
            Console.WriteLine("|{0,10}|", b);
            Console.WriteLine("|{0,10}|", c);
            Console.ReadKey();
        }
    }
}
```

146. **(6.0)** 重新做前一道练习，这次使用字符串插值来输出结果。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 15, b = 155, c = 1555;
            Console.WriteLine($"|{a,10}|");
            Console.WriteLine($"|{b,10}|");
            Console.WriteLine($"|{c,10}|");
            Console.ReadKey();
        }
    }
}
```

147. 将数字 15.01、155.1 和 1555 分别打印在单独的行上，右对齐，字段宽度为 10 个字符。这个 10 个字符宽度的字段应在左侧和右侧由字符 '|' 界定。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 15.01, b = 155.1, c = 1555;
            Console.WriteLine("|{0,10}|", a);
            Console.WriteLine("|{0,10}|", b);
            Console.WriteLine("|{0,10}|", c);
            Console.ReadKey();
        }
    }
}
```

注释：输出如下：
15.01
| 155.1|
| 1555|

148. 注意前一道练习的输出。现在修改上述练习中的代码，以以下格式输出相同的数据：
| 15.01 |
| 155.10 |
| 1555.00 |
提示：确保所有数字都有 2 位小数。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 15.01, b = 155.1, c = 1555;
            Console.WriteLine("{0,10:0.00}", a);
            Console.WriteLine("{0,10:0.00}", b);
            Console.WriteLine("{0,10:0.00}", c);
            Console.ReadKey();
        }
    }
}
```

### 格式化：精度

149. 编写一个程序，以两位小数的精度打印数字 477.8763 和 25.3。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 477.8763, b = 25.3;
            Console.WriteLine("{0:0.00}", a);
            Console.WriteLine("{0:0.00}", b);
            Console.ReadKey();
        }
    }
}
```

输出
477.88 这表明数字在输出时被四舍五入。
25.30 请注意，格式化导致 25.3 具有两位小数。

150. 编写一个程序，打印以下数字，最多保留两位小数：477.8763 和 25.3。
将结果与前一道练习获得的结果进行对比。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 477.8763, b = 25.3;
            Console.WriteLine("{0:0.##}", a);
            Console.WriteLine("{0:0.##}", b);
            Console.ReadKey();
        }
    }
}
```

输出
477.88
25.3

151. 编写一个程序，按需打印以下数字，最少保留 1 位小数，最多保留两位小数：
477.8763、25.3 和 int 43。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 477.8763, b = 25.3; int c = 43;
            Console.WriteLine("{0:0.0#}", a);
            Console.WriteLine("{0:0.0#}", b);
            Console.WriteLine("{0:0.0#}", c);
            Console.ReadKey();
        }
    }
}



} }
输出
477.88、25.3 和 43.0，分别为。

### 格式化：货币、整数格式说明符、科学计数法

### 152. 编写程序，将值 553.89 和 -553.891 格式化为货币输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            decimal a = 553.89m, b = -553.891m;
            Console.WriteLine("{0:C}", a);
            Console.WriteLine("{0:C}", b);
            Console.ReadKey();
        }
    }
}
```

输出
$553.89
($553.89)
（应理解，输出样式取决于应用于输出的“区域性”（否则将应用默认区域性）。区域性主题未在本书中讨论。）

### 153. 编写程序，使用整数格式说明符“D”输出整数值 553 和 -686。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 553, b = -686;
            Console.WriteLine("{0:D}", a);
            Console.WriteLine("{0:D}", b);
            Console.ReadKey();
        }
    }
}
```

输出
553（在区域性为 en-US 的国家/地区中）
-686（在区域性为 en-US 的国家/地区中）

### 154. 以科学计数法输出以下数字：1.03、17.89、200.779、299792458。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 1.03f, b = 17.89f, c = 200.779f, d = 299792458f;
            Console.WriteLine("{0:E}", a);
            Console.WriteLine("{0:E}", b);
            Console.WriteLine("{0:E}", c);
            Console.WriteLine("{0:E}", d);
            Console.ReadKey();
        }
    }
}
```

输出：1.0300000E+000 1.7890000E+001 1.0077950E+002 2.9979254E+008 请注意，输出的确切样式取决于区域性。

### 155. 修改上一题答案中的代码，使输出具有4位小数的精度。

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            float a = 1.03f, b = 17.89f, c = 200.779f, d = 299792458f;
            Console.WriteLine("{0:E4}", a);
            Console.WriteLine("{0:E4}", b);
            Console.WriteLine("{0:E4}", c);
            Console.WriteLine("{0:E4}", d);
            Console.ReadKey();
        }
    }
}
```

### 156. 修改上一题答案中的代码，使输出具有4位小数的精度，并且E后面没有多余的零。

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458;
            Console.WriteLine("{0:#.0000E+0}", a);
            Console.WriteLine("{0:#.0000E+0}", b);
            Console.WriteLine("{0:#.0000E+0}", c);
            Console.WriteLine("{0:#.0000E+0}", d);
            Console.ReadKey();
        }
    }
}
```

输出：1.0300e+0、1.7890e+1、2.0078e+2 和 2.9979e+8，分别为。

### 157. 修改前一题的答案，以确保以下输出：1. 指数由大写“E”而非小写“e”表示；2. 指数中没有加号。

```csharp
using System;
namespace PracticeYourCsharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458;
            Console.WriteLine("{0:#.0000E0}", a);
            Console.WriteLine("{0:#.0000E0}", b);
            Console.WriteLine("{0:#.0000E0}", c);
            Console.WriteLine("{0:#.0000E0}", d);
        }
    }
}
```

### 158. 修改前一题的答案，以确保输出中的指数由小写“e”表示。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779,
                d = 299792458;
            Console.WriteLine("{0:e4}", a);
            Console.WriteLine("{0:e4}", b);
            Console.WriteLine("{0:e4}", c);
            Console.WriteLine("{0:e4}", d);
        }
    }
}
```

### 159. 打印出以下值，使用定点表示法或科学计数法中更紧凑的一种：1.03、17.89、200.779、299792458、2.99792458e8 和 3.3e15。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779,
                d = 299792458, e = 2.99792458e8, f = 3.3e15;
            Console.WriteLine("{0:G}", a);
            Console.WriteLine("{0:G}", b);
            Console.WriteLine("{0:G}", c);
            Console.WriteLine("{0:G}", d);
            Console.WriteLine("{0:G}", e);
            Console.WriteLine("{0:G}", f);
        }
    }
}
```

输出：1.03、17.89、200.779、299792458、299792458 和 3.3E+15，分别为。

### 160. 重新打印前一题中的数字，这次使用数字格式“N”。分析并评论此输出与使用数字格式“G”时的输出之间的区别。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 1.03, b = 17.89, c = 200.779, d = 299792458, e = 2.99792458e8, f = 3.3e15;
            Console.WriteLine("{0:N}", a);
            Console.WriteLine("{0:N}", b);
            Console.WriteLine("{0:N}", c);
            Console.WriteLine("{0:N}", d);
            Console.WriteLine("{0:N}", e);
            Console.WriteLine("{0:N}", f);
        }
    }
}
```

输出：1.03 17.89 200.779 299,792,458.00 299,792,458.00 和 3,300,000,000,000,000.00，分别为。

G 格式和 N 格式的主要区别在于，G 格式会向数字添加特定于区域性的分隔符，并且 G 格式默认确保每个数字都有两位小数（尝试对整数使用 G 格式，也可以观察到这一点）。

### 161. 解释数字格式“P”的用途及其工作原理。

P 数字格式用于表示百分比。它获取给定的值，将其乘以 100，并在结果数字后附加百分号进行打印。例如，如果我想输出字符串 83.5%，则需要使用 P 标识符打印值 .835。

### 162. 使用“P”数字格式，打印出值 200.43%、77.89% 和 1.5%

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 2.0043, b = .7789, c = 0.015;
            Console.WriteLine("{0:P}", a);
            Console.WriteLine("{0:P}", b);
            Console.WriteLine("{0:P}", c);
        }
    }
}
```

### 163. 使用前一题中的相同数字，将相同的百分比打印到仅一位小数的精度。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 2.0043, b = .7789, c = 0.015;
            Console.WriteLine("{0:P1}", a);
            Console.WriteLine("{0:P1}", b);
            Console.WriteLine("{0:P1}", c);
            Console.ReadKey();
        }
    }
}
```

### 格式化：十六进制输出

### 164. 以十六进制打印以下整数：2000、350 和 65536。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2000, b = 350, c = 65536;
            Console.WriteLine("{0:X}", a);
            Console.WriteLine("{0:X}", b);
            Console.WriteLine("{0:X}", c);
        }
    }
}
```

### 165. 重新打印前一题中的数字，以十六进制形式，这次确保它们在8个字符宽度的字段中右对齐输出。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2000, b = 350, c = 65536;
            Console.WriteLine("{0,8:X}", a);
```





```csharp
Console.WriteLine("{0:8X}", b);
Console.WriteLine("{0:8X}", c);
Console.ReadKey();
}
}
```

- 166. 重新打印上一题中的数字，以十六进制形式输出，确保输出宽度*至少*为 8 个字符；对于宽度小于 8 个字符的数字，确保在前面补 0。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2000, b = 350, c = 65536;
            Console.WriteLine("{0:8X}", a);
            Console.WriteLine("{0:8X}", b);
            Console.WriteLine("{0:8X}", c);
            Console.ReadKey();
        }
    }
}
```

- 167. 尝试将双精度浮点数 65.4 输出为十六进制。解释程序运行时为何会抛出异常。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double a = 65.4;
            Console.WriteLine("{0:X}", a);
            Console.ReadKey();
        }
    }
}
```

输出：虽然程序确实可以编译，但当你尝试运行它时 _它将抛出异常 System.FormatException: '原因是 X 格式仅适用于整数类型。_

- 168. 编写一个程序，将十六进制数 1EC05 和 F238C 相加，并以十六进制形式打印结果。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int result = 0x1EC05 + 0xF238C;
            Console.WriteLine("{0:X}", result);
            Console.ReadKey();
        }
    }
}
```

- 169. **数字基数转换**
编写一个程序，将值 64 转换为进制 2、8、16。打印转换后的数字。
提示：Convert.ToString(number, base);

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 64; // The Number to convert
            int baseA = 2, baseB = 8, baseC = 16;
            string result;
            baseA = 2;
            result = Convert.ToString(x, baseA);
            Console.WriteLine("{0} in numberBase {1} = {2}", x, baseA, result);
            baseB = 8;
            result = Convert.ToString(x, baseB);
            Console.WriteLine("{0} in numberBase {1} = {2}", x, baseB, result);
            baseC = 16;
            result = Convert.ToString(x, baseC);
            Console.WriteLine("{0} in numberBase {1} = {2}", x, baseC, result);
            Console.ReadKey();
        }
    }
}
```

### 逻辑与按位运算符

| 练习 | 代码 |
|------|------|
| 170. 编写一个程序，输出值 5 和 2 的逻辑 AND。 | `using System; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { uint a = 5; uint b = 2; uint result; result = a & b; Console.WriteLine("Logical AND of {0},{1} = {2}", a, b, result); Console.ReadKey(); } } }` |
| 171. 编写一个程序，输出值 5 和 3 的逻辑 OR。 | `using System; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { uint a = 5; uint b = 3; uint result; result = a \| b; Console.WriteLine("Logical OR of {0},{1} = {2}", a, b, result); Console.ReadKey(); } } }` |
| 172. 编写一个程序，输出值 5 和 3 的逻辑 XOR。 | `using System; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { uint a = 5; uint b = 2; uint result; result = a ^ b; Console.WriteLine("Logical XOR of {0},{1} = {2}", a, b, result); Console.ReadKey(); } } }` |

- 173. 编写一个程序，输出 26 的一的补数。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            uint a = 26; uint result;
            result = ~a;
            Console.WriteLine("One's Complement of {0} = {1}", a, result);
            Console.ReadKey();
        }
    }
}
```

- 174. 编写一个程序，将值 38 左移四位。将结果打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 38; int b = 4; int result;
            result = a << b;
            Console.WriteLine("Left-shifting of {0} by {1} places = {2}", a, b, result);
            Console.ReadKey();
        }
    }
}
```

- 175. int a=38; result = a*2*2*2; 和 int a=38; result = a << 4; 有什么区别？结果为什么是这样？

结果没有区别。等价的原因是计算机以二进制表示数据，因此左移相当于乘以 2；所以左移 4 位相当于乘以 2^4。可以这样想：通常我们以十进制操作。十进制下的左移意味着乘以 10。十进制下左移 4 次意味着将数字乘以 10^4。

- 176. 编写一个程序，将值 38 右移两位。解释结果。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 38; int b = 2; int result;
            result = a >> b;
            Console.WriteLine("Logical right-shifting of {0} by {1} places = {2}", a, b, result);
            Console.ReadKey();
        }
    }
}
```

### 解释

右移相当于执行整数除以 2 并返回结果的商。因此右移 2 次意味着，除以 2（整数除法，忽略余数），然后将结果（之前计算的商）除以 2，得出以下计算和结果：

```
38 >> 1 = 19
19 >> 1 = 9
```

- E1 (6.0) 使用 using static 编译器指令和字符串插值特性，重做本章中的所有编程问题。

## 第 4 章。布尔值

本章介绍了若干练习，帮助你练习 boolean（bool）类型及其相关运算符的知识。还介绍了复合布尔表达式的练习。

| 1. | 描述 C# boolean（bool）类型。 | boolean 是表示逻辑真或逻辑假的类型。 |
| 2. | C# 类型 bool 支持的值范围是什么？ | 以下两个不同值之一：true 或 false（区分大小写）。 |
| 3. | 编写一行代码，声明名为 b01 的布尔变量并将其赋值为 true。 | bool b01 = true; 或 Boolean b01 = true; |

### 布尔测试

- 4. 我有一个值为 5 的 int 变量 x 和一个值为 7 的 int 变量 y。编写一个程序，测试 x 是否等于 y，并将测试结果放入名为 result 的 bool 变量中。将你的发现打印到控制台，字符串内容如下："5 是否等于 7 的结果是 <result>"

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5;
            int y = 7;
            result = x == y;
            Console.WriteLine("The result of whether {0} is equal to {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

注释
可以这样思考语句 result = x==y;：
result = (x 是否等于 y，真或假？)
另请注意，result = x==y; 也可以写成 result = (x==y); 即加上括号，如果这样能让语句更易于理解。

- 5. 我有一个值为 5 的 int 变量 x 和一个值为 7 的 int 变量 y。编写一个程序，测试 x 是否大于 y，并将测试结果放入名为 result 的 bool 变量中。将你的发现打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5; int y = 7;
            result = x > y;
            Console.WriteLine("The result of whether {0} > {1} is {2}", x, y, result);
        }
    }
}
```





### 6. 我有一个值为 5 的 int x 和一个值为 7 的 int y。编写一个程序，测试 x 是否小于或等于 y，并将此测试的结果放入名为 result 的 bool 变量中。将你的发现打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5; int y = 7;
            result = x <= y;
            Console.WriteLine("The result of whether {0} <= {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

### 7. 我有一个值为 5 的 int x 和一个值为 7 的 int y。编写一个程序，测试 x 是否大于或等于 y，并将此测试的结果放入名为 result 的 bool 变量中。将你的发现打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5; int y = 7;
            result = x >= y;
            Console.WriteLine("The result of whether {0} >= {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

### 8. 我有一个值为 5 的 int x 和一个值为 7 的 int y。编写一个程序，测试 x 是否小于 y，并将此测试的布尔结果放入名为 result 的 bool 变量中。将你的发现打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5; int y = 7;
            result = x < y;
            Console.WriteLine("The result of whether {0} < {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

### 9. 我有一个值为 5 的 int x 和一个值为 7 的 int y。编写一个程序，测试 x 是否不等于 y。将此测试的布尔结果放入名为 result 的 bool 变量中，并将你的发现打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5; int y = 7;
            result = (x != y);
            Console.WriteLine("The result of whether {0} is not equal to {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

### 10. 我有一个值为 5 的 int x 和一个值为 7 的 int y。编写一个程序，测试 x 是否不大于 y。将此测试的布尔结果放入名为 result 的 bool 变量中，并将你的发现打印到控制台。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x = 5, y = 7;
            result = !(x > y);
            Console.WriteLine("The result of whether {0} is not > {1} is {2}", x, y, result);
            Console.ReadKey();
        }
    }
}
```

注意：没有“不大于”运算符。因此，将非符号（!）放在使用 > 的括号外面，即可达到不大于的效果。

### 11. 编写一个程序，测试 x 是否大于 5 且 y 是否大于 7。分别使用以下 x 和 y 的组合测试程序，并在每次测试后打印结果：(1,1)、(6,7) 和 (15,15)。

### Solution #1

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x,y;
            x = 1; y = 1; result = ((x > 5) && (y > 7)); Console.WriteLine(result);
            x = 6; y = 7; result = ((x > 5) && (y > 7)); Console.WriteLine(result);
            x = 15; y = 15; result = ((x > 5) && (y > 7)); Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

### Solution #2

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x,y;
            x = 1; y = 1; result = ((x > 5) & (y > 7)); Console.WriteLine(result);
            x = 6; y = 7; result = ((x > 5) & (y > 7)); Console.WriteLine(result);
            x = 15; y = 15; result = ((x > 5) & (y > 7)); Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

### 12. 前一道练习中提出的两个解决方案有什么区别？

第一个解决方案使用了“短路”逻辑运算符编写，而第二个则没有。

### 13. 短路逻辑运算符和常规逻辑运算符有什么区别？

短路逻辑运算符一旦确定被评估测试中的子测试失败会导致整个测试失败，就会立即停止测试；因此继续/完成评估就没有意义了。以上面第11题练习解决方案中的第一个测试为例，当你已经知道 x 小于 5，并且测试的两部分都必须为真时，没有必要再检查 y > 7。然而，常规逻辑运算符会评估整个条件语句，而不是在子测试失败时停止。这种差异的结果是，短路逻辑运算符可能比常规逻辑运算符执行得更快。

### 14. 编写一个程序，测试 x 是否大于 5 且 y 是否小于 7。（注意：本章及后续练习中 x、y 和任何其他变量均为 int 类型；不过如果你愿意，可以使用任何其他数值类型。

分别使用以下 x 和 y 的组合测试程序，并在每次测试后打印结果：(1,1)、(6,5) 和 (4,5)。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x, y;
            x = 1; y = 1; result = ((x > 5) && (y < 7)); Console.WriteLine(result);
            x = 6; y = 5; result = ((x > 5) && (y < 7)); Console.WriteLine(result);
            x = 4; y = 5; result = ((x > 5) && (y < 7)); Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

### 15. 编写一个程序，测试 x 是否大于 5 或 y 是否小于 7。
分别使用以下 x 和 y 的组合测试程序，并在每次测试后打印结果：
(1,1)、(6,5) 和 (4,5)。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x, y;
            x = 1; y = 1; result = ((x > 5) || (y < 7)); Console.WriteLine(result);
            x = 6; y = 5; result = ((x > 5) || (y < 7)); Console.WriteLine(result);
            x = 4; y = 15; result = ((x > 5) || (y < 7)); Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

### 16. 编写一个程序，测试 x 是否大于或等于 5 且 y 是否等于 0。
分别使用以下 x 和 y 的组合测试程序，并在每次测试后打印结果：
(6,0)、(5,0) 和 (4,1)。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool result;
            int x, y;
            x = 6; y = 0; result = ((x >= 5) && (y == 0)); Console.WriteLine(result);
            x = 5; y = 0; result = ((x >= 5) && (y == 0)); Console.WriteLine(result);
            x = 4; y = 1; result = ((x >= 5) && (y == 0)); Console.WriteLine(result);
            Console.ReadKey();
        }
    }
}
```

### 17. 编写一个程序，测试 x 是否大于或等于 5 且 y *不* 等于 0。
分别使用以下 x 和 y 的组合测试程序，并在每次测试后打印结果：
(6,0)、(5,0)、(4,1) 和 (7,2)。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
```





```csharp
static void Main(string[] args)
{
    bool result;
    int x, y;
    x = 6; y = 0; result = ((x > 5) && (y != 0)); Console.WriteLine(result);
    x = 5; y = 0; result = ((x > 5) && (y != 0)); Console.WriteLine(result);
    x = 4; y = 1; result = ((x > 5) && (y != 0)); Console.WriteLine(result);
    x = 7; y = 2; result = ((x > 5) && (y != 0)); Console.WriteLine(result);
    Console.ReadKey();
}
```

- 18. 编写一个程序，测试 x 或 y 中 *只有一个* 是否大于 5。
  分别使用以下 x、y 组合测试程序，并在每次测试后打印结果：
  (5,5), (6,6), (3,3), (1,10) 和 (10,1).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y;
              x = 5; y = 5; result = ((x > 5) ^ (y > 5)); Console.WriteLine(result);
              x = 6; y = 6; result = ((x > 5) ^ (y > 5)); Console.WriteLine(result);
              x = 3; y = 3; result = ((x > 5) ^ (y > 5)); Console.WriteLine(result);
              x = 1; y = 10; result = ((x > 5) ^ (y > 5)); Console.WriteLine(result);
              x = 10; y = 1; result = ((x > 5) ^ (y > 5)); Console.WriteLine(result);
              Console.ReadKey();
          }
      }
  }
  ```

- 19. 编写一个程序，测试 x 是否大于 5，或 y 是否大于 15，或 z 是否小于或等于 25。
  分别使用以下 x、y 和 z 组合测试程序，并在每次测试后打印结果：
  (5, 16, 25), (5, 15, 24) 和 (4, 5, 30).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y, z;
              x = 5; y = 16; z = 25; result = ((x > 5) || (y > 15) || (z <= 25)); Console.WriteLine(result);
              x = 5; y = 16; z = 24; result = ((x > 5) || (y > 15) || (z <= 25)); Console.WriteLine(result);
              x = 5; y = 15; z = 24; result = ((x > 5) || (y > 15) || (z <= 25)); Console.WriteLine(result);
              x = 4; y = 5; z = 30; result = ((x > 5) || (y > 15) || (z <= 25)); Console.WriteLine(result);
              Console.ReadKey();
          }
      }
  }
  ```

- 20. 编写一个程序，测试 x 是否大于或等于 5，且 y 或 z 中是否有一个小于 15。
  分别使用以下 x、y 和 z 组合测试程序，并在每次测试后打印结果：
  (5,14,20), (5,15,13), (5,10,10) 和 (4,5,30).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y, z;
              x = 5; y = 14; z = 20; result = ((x >= 5) && ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 5; y = 15; z = 13; result = ((x >= 5) && ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 5; y = 10; z = 10; result = ((x >= 5) && ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 4; y = 5; z = 30; result = ((x >= 5) && ((y < 15) || (z < 15))); Console.WriteLine(result);
              Console.ReadKey();
          }
      }
  }
  ```

如果需要，可以将各个子条件分解如下：

```csharp
bool subResult01 = x > 5;
bool subResult02 = (y < 15) || (z < 15);
bool result = (subResult01 && subResult02);
```

- 21. 编写一个程序，测试 x 是否大于或等于 5 或等于 5，或 y 或 z 中是否有一个小于 15。分别使用以下 x、y 和 z 组合测试程序，并在每次测试后打印结果：(5,14,20), (5,15,13), (5,10,10), (4,5,30), (1,20,7) 和 (1,20,20).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y, z;
              x = 5; y = 14; z = 20; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 5; y = 15; z = 13; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 5; y = 10; z = 10; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 4; y = 5; z = 30; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 1; y = 20; z = 7; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              x = 1; y = 20; z = 20; result = ((x > 5) || ((y < 15) || (z < 15))); Console.WriteLine(result);
              Console.ReadKey();
          }
      }
  }
  ```

- 22. 编写一个程序，测试 x 是否大于或等于 5，或 y 或 z 中 *只有一个* 小于 15。分别使用以下 x、y 和 z 组合测试程序，并在每次测试后打印结果：(5,14,14), (5,20,13), (6,5,30) 和 (6,20,20).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y, z;
              x = 5; y = 14; z = 14; result = ((x > 5) || ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              x = 5; y = 20; z = 13; result = ((x > 5) || ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              x = 6; y = 5; z = 30; result = ((x > 5) || ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              x = 6; y = 20; z = 20; result = ((x > 5) || ((y < 15) ^ (z < 15))); Console.WriteLine(result);
          }
      }
  }
  ```

- 23. 编写一个程序，测试 x 是否大于或等于 5，且 y 或 z 中 *只有一个* 小于 15。分别使用以下 x、y 和 z 组合测试程序，并在每次测试后打印结果：(5,14,14), (5,15,13) 和 (5,10,10).

  ```csharp
  using System;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool result;
              int x, y, z;
              x = 5; y = 14; z = 14; result = ((x >= 5) && ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              x = 5; y = 15; z = 13; result = ((x >= 5) && ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              x = 5; y = 10; z = 10; result = ((x >= 5) && ((y < 15) ^ (z < 15))); Console.WriteLine(result);
              Console.ReadKey();
          }
      }
  }
  ```

- 24. 给定以下值和布尔语句，说明在哪一点 result 的值被确定，处理将转到下一命令。

  - 1. x = 7; y = 14; z = 14; result = ((x >= 5) || ((y < 15) ^ (z < 15)));
  - 2. x = 5; y = 20; z = 13; result = ((x >= 5) | ((y < 15) ^ (z < 15)));
  - 3. x = 6; y = 0; result = (x >= 5) && (y == 0);
  - 4. x = 4; y = 0; result = ((x >= 5) && (y == 0));
  - 5. x = 4; y = 0; result = ((x >= 5) & (y == 0));

1. 一旦确定 x >= 5 为真，处理即可停止。原因是待评估的语句有两部分；由于它们由 OR 语句绑定，只要整个语句的一部分为真，整个语句就为真。因此，由于存在短路 OR 运算符，评估可以尽早停止。

2. 处理将一直评估到语句结束。原因是我们使用常规 OR 运算符，而不是短路运算符。

3. 语句必须完全评估，因为尽管它使用短路布尔运算符，但作为 AND 运算符，所有部分都必须为真，因此必须评估所有部分，直到（1）正在评估的子部分被确定为假，或 2）语句结束。

4. 一旦确定 x 小于 5，评估即完成，因为我们使用短路运算符。

5. 整个语句都会被评估，即使在确定第一部分失败（因此整个语句失败）之后也是如此，因为我们没有使用短路运算符。

在条件处理一章中，我们将使用布尔操作的返回值来决定运行代码的哪些部分（分支）。

## 第 5 章。字符串：基本处理

本章的目标是确保你精通 C# 中的字符串，鉴于字符串操作是任何编程语言的关键特性。本章中呈现的字符串练习包括字符串变量声明、连接、大小写修改、相等性测试、子字符串操作以及输出字符串格式化。你对字符串对象不可变性的理解也将得到锻炼。

本章中练习所依据的关键类是 String 类。

注意：由于字符串处理主题与尚未讨论的其他主题交织在一起，我们将在本章中尽可能地处理字符串，并在 StringBuffer、Char 类型和数组的章节中以及在其他适当章节中以不同程度再次讨论字符串的其他方面。

| | | |
|---|---|---|
| 1. | 在 C# 中，类型 `String` 和类型 `string` 有什么区别？ | 没有区别。`string` 是 `System.String` 的内置别名。不过，一般用法约定是：声明字符串对象时使用 `string`，引用字符串方法时使用 `String.<method name>`。 |
| 2. | 编写一个程序，声明一个名为 `firstName` 的字符串变量，并将其值设置为单词 "John"。 | `using System;`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string firstName = "John";`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |
| 3. | （字符串连接）我有字符串变量 s1 和 s2，值分别如下：s1 = "John"; s2 = "Leavings"；使用重载的加法（+）运算符，将这两个字符串的连接结果放入第三个字符串变量 s3 中，确保在两者之间加一个空格。将 s3 打印到控制台。 | `using System;`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s1 = "John";`<br>`            string s2 = "Leavings";`<br>`            string s3 = s1 + " " + s2;`<br>`            Console.WriteLine(s3);`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |
| 4. | 重复上一个练习，使用 String 类的 Concat 方法。 | `using System;`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s1 = "John";`<br>`            string s2 = "Leavings";` |



string s3 = String.Concat(s1, " ", s2);
Console.WriteLine(s3);
Console.ReadKey();
}
}

5. 确定并打印上述练习2中字符串变量firstName所包含字符串的长度。提示：使用String类的Length属性。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            int stringLength = 0; // We will use this variable for the length.
            stringLength = firstName.Length;
            Console.WriteLine("The length of the first name is {0}", stringLength);
            Console.ReadKey();
        }
    }
}
```

注意：我们可以在不声明变量stringLength的情况下，直接在Console.WriteLine语句中打印字符串的长度，如下所示：
Console.WriteLine("The length of the first name is {0}", firstName.Length);

6. 以大写形式打印前一练习中变量firstName的值。提示：使用String方法ToUpper()。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            Console.WriteLine("firstName as all uppercase is {0}", firstName.ToUpper());
            Console.ReadKey();
        }
    }
}
```

7. 以小写形式打印前一练习中变量firstName的值。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            string firstNameLowerCase = firstName.ToLower();
            Console.WriteLine("first name as all lowercase is {0}", firstNameLowerCase);
            Console.ReadKey();
        }
    }
}
```

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = "John";
            Console.WriteLine("first name as all lowercase is {0}", firstName.ToLower());
            Console.ReadKey();
        }
    }
}
```

注意：这里我们只是在代码块中执行了所需的方法。

提示用户输入其名，然后输入其姓，并用一条语句进行响应，声明“你的全名是<姓（大写）>, <名（大写）>”。

例如，如果用户输入的名为“Jay”，姓为“Doe”，则打印“你的全名是 DOE, JAY”。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string firstName = ""; // declare a string that will receive the value
            string lastName = ""; // declare a string that will receive the value
            Console.Write("What is your first name please? ");
            firstName = Console.ReadLine();
            Console.Write("What is your last name please? ");
            lastName = Console.ReadLine();
            Console.WriteLine("Your full name is {0}, {1}", lastName.ToUpper(), firstName.ToUpper());
            Console.ReadKey();
        }
    }
}
```

### 9. 语句“字符串是不可变的”是什么意思？

这意味着，一旦给字符串赋值，C#就不允许更改字符串中包含的值。然而，这需要解释，因为从某种意义上说，我们可以更改字符串的内容，如下所示。

```
string s1 = "Hello.";
s1 = s1 + " How are you?";
```

当我们将字符串“How are you?”添加到s1时，实际发生的情况是：第一个s1字符串引用被销毁，并在后台创建并分配给变量s1一个全新的字符串（即内容）和字符串引用！（字符串是引用类型；引用类型的概念将在本书后面介绍。）

了解字符串类对象不可变性的知识为什么重要？了解这一点很重要，原因有多种，包括（1）修改字符串（我们现在知道这会导致字符串引用被销毁并重新创建）在时间上相对昂贵。因此，对于需要频繁操作字符串的情况，最好使用可变的StringBuilder类而不是String类，以及（2）如果给定字符串变量所关联的特定内存引用对你很重要，那么你应该知道，当你修改给定字符串变量的内容时，它会发生变化。

- 实际上，字符串可以被称为不可变引用类型。其独特的行为，特别是以下几点：

- 1. （前述）一旦创建，字符串就不能更改。如果你修改字符串（追加、修剪等），原始字符串引用会在后台被丢弃，并创建一个新引用并呈现给更改它的程序，*使用相同的变量名*，让你觉得手头字符串变量的内容已更改（如前所述，从某种意义上说，C#通过创建一个新字符串并使变量s1指向新字符串的内存位置来更改它）。对于许多程序，这一事实对程序的构建没有负面影响，因为这种丢弃和重新创建对请求修改的程序员是隐藏的。

- 2. 尽管它们是引用类型，但由于其不可变性，如果你将字符串传递给另一个方法，该方法随后尝试修改其内容，与其他引用类型不同，调用方法中原始字符串的内容不会被修改。

- 3. 字符串相等性功能被视为值类型的相等性，而不是引用类型的相等性。

其中一些要点将在第28章“按引用传递，按值传递”的练习中观察到。

**注意：** 尽管有上述详尽的解释，但就一般目的而言，请考虑你*可以*更改字符串的内容。

10. 我有一个字符串对象引用s1，初始化如下：`string s1 = null;`

对值`null`的这种初始化是什么意思？

对值`null`的初始化实际上是在说“此字符串对象引用s1未指向任何对象”。

值`null`不仅适用于字符串变量；它可以用于任何对象引用变量。当任何对象引用的值为null时，它表示该对象引用未指向任何对象。

值`null`是引用类型变量的默认值。

### 字符串相等性

11. _（尽管string是引用类型，但使用==运算符比较字符串类型）_
我有以下两个已初始化的`string`变量：
`string s1 = "Hello";`
`string s2 = "Hello";`
说明以下内容的结果：`bool x = (s1==s2);`

**结果：** True
**解释：** 是的，虽然`string`类型是引用类型，但相等运算符对它们的工作方式与值类型相同。这是因为相等运算符已被类`String`“重载”。
我们将在本书后面进行关于引用类型和运算符重载的练习。

12. 给定两个字符串s1和s2，使用`<string>.Equals`实例方法，编写一行代码来测试s1和s2是否相等，并将结果放入布尔变量x中。
`bool x = s1.Equals(s2);`
`OR`
`bool x = s2.Equals(s1);`

13. 给定两个字符串s1和s2，使用静态类方法`String.Equals`，编写一行代码来测试s1和s2是否相等，并将结果放入布尔变量x中。
`bool x = String.Equals(s1,s2);`
**注意：** 将此答案与上一练习中的代码进行比较。

### 子字符串

14. C#中字符串第一个字符的索引是多少？

C#字符串中第一个字符的索引是0。

因此，例如，如果字符串中有10个字符，则从第1个到第10个字符的各个字符索引将按顺序从0到9。

15. 给定字符串“Mary had a little lamb”，手动确定字符‘h’在字符串中的位置。

该字符位于位置5。

这是因为C#中字符串的字符位置枚举从0开始。因此，此字符串中的位置将为；

| 字符 | 索引 |
|------|------|
| M | 0 |
| a | 1 |
| r | 2 |
| y | 3 |
|   | 4 |
| h | 5 |
| a | 6 |
| d | 7 |

16. 给定字符串“Mary had a little lamb”，编写一个程序来确定此字符串中字母“i”的位置。将此位置打印到控制台，声明：`The position of letter ‘i’ is : <position>`。

提示：`String`方法`<string>.IndexOf`



```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeline = "Mary had a little lamb";
            int letterPosition = rhymeline.IndexOf('i'); // note single quotes for the single letter
            Console.WriteLine("The position of the letter 'i' is: {0}.", letterPosition);
            Console.ReadKey();
        }
    }
}
```

注意：单个字符文字使用单引号引用，而不是双引号；如本示例所示，当我们使用 IndexOf 方法查找 'i' 的索引时。

#### Solution #2

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeline = "Mary had a little lamb";
            Console.WriteLine("The position of the letter 'i' is {0}", rhymeline.IndexOf('i'));
            Console.ReadKey();
        }
    }
}
```

注意：在此答案变体中，我们直接在 Console.WriteLine 方法的参数部分调用 IndexOf 方法。

#### Solution #3

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int letterPosition = "Mary had a little lamb".IndexOf('i');
            Console.WriteLine("The position of the letter 'i' is {0}", letterPosition);
            Console.ReadKey();
        }
    }
}
```

注意：请仔细注意，在此解决方案中，我们展示了如何直接将字符串方法应用于字符串文本，而无需声明变量来保存字符串本身。

#### Solution #4

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The position of the letter 'a' is {0}",
"Mary had a little lamb".IndexOf('i'));
            Console.ReadKey();
        }
    }
}
```

注意：在此答案变体中，请注意根本没有声明任何变量；我们只是将 IndexOf 方法直接应用于 Console.WriteLine 方法参数部分中的字符串。

### 17. 给定字符串“Mary had a little lamb”，该字符串中第 2 个字母“a”的位置是什么？
提示：重载的 String.IndexOf()。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhyme = "Mary had a little lamb";
            int positionOfFirstOccurrence = rhyme.IndexOf('a');
            // Now, that we have the position of the 1st letter 'a' we start looking for
            // the very next letter 'a' after that.
            int positionOfSecondOccurrence = rhyme.IndexOf('a', (positionOfFirstOccurrence + 1));
            Console.WriteLine("The position of the 2nd letter 'a' is {0}", positionOfSecondOccurrence);
            Console.ReadKey();
        }
    }
}
```

### 18. 给定字符串“Mary had a little lamb, little lamb, little lamb, Mary had a little lamb that was as white as snow”，编写一个程序，确定并输出字符串中单词“little”第 2 次出现的位置到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhyme = "Mary had a little lamb, little lamb, little lamb, Mary had a little lamb that was as white as snow";
            // So what we have to do is first look for the 1st occurrence of the word "little",
            // and then start searching after that 1st occurrence.
            int iFirstAppearancePosition = rhyme.IndexOf("little");
            int iSearchStartPosition = iFirstAppearancePosition + "little".Length;
            // See that we start searching at the end of the 1st instance of the word "little"
            int iSecondAppearancePosition = rhyme.IndexOf("little", iSearchStartPosition);
            Console.WriteLine("The 2nd occurrence of \"little\" is at position: {0}", iSecondAppearancePosition);
            Console.ReadKey();
        }
    }
}
```

### 19. 给定字符串“Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”，编写一个程序，确定并打印出字符串中单词“little”最后一次出现的位置。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            String rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            int wordPosition = rhymeLine.LastIndexOf("little");
            Console.WriteLine("The position of the word \"little\" is {0}", wordPosition);
            Console.ReadKey();
        }
    }
}
```

### 20. 给定字符串“Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”，编写一个程序，确定并打印出字符串中字母‘w’最后一次出现的位置。提示：字符串方法 LastIndexOf(char)

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            int letterPosition = rhymeLine.LastIndexOf('w');
            Console.WriteLine("The last position of the letter 'w' is {0}", letterPosition);
            Console.ReadKey();
        }
    }
}
```

### 21. 我有以下字符串，“Basketball”。打印出其长度，且不声明任何变量。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The length is {0}", "Basketball!".Length);
        }
    }
}
```

### 22. 给定一个包含儿歌“Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow”的 C# 字符串，编写代码，将单词“little”替换为短语“big big”（为了保持押韵 😊），在“little”出现的所有位置进行替换。提示：字符串方法 Replace

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow";
            String newRhymeLine = rhymeLine.Replace("little", "big big");
            Console.WriteLine("The new rhyme is:\n{0}", newRhymeLine);
            Console.ReadKey();
        }
    }
}
```

### 23. 给定儿歌 "Mary had a little lamb,\n little lamb,\n little lamb,\n Mary had a little lamb that was as white as snow"，编写一个程序，删除儿歌中出现的所有单词 "little"。打印出结果字符串。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\nlittle lamb,\nlittle lamb,\nMary had a little lamb that was as white as snow";
            string newRhymeLine = rhymeLine.Replace("little", "");
            // "little" is replaced with a blank string. The double-quotes with nothing
            // in-between is a blank string.
            Console.WriteLine("The new rhyme is:\n{0}", newRhymeLine);
            Console.ReadKey();
        }
    }
}
```

### 24. 我们有一个给定为字符串 111-222-3333 的电话号码，其中前 3 位数字是区号。提取并打印出区号。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int startPosition = 0; // We are starting at the beginning of the string
            int numberOfCharacters = 3;
            string areaCode = phoneNumber.Substring(startPosition, numberOfCharacters);
            Console.Write("The area code is :{0}.", areaCode);
            Console.ReadKey();
        }
    }
}
```

### 25. 我们有一个给定为字符串 111-222-3333 的电话号码，其中最后 7 位数字是用户号码。提取用户号码，即子字符串 222-3333。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int startPosition = 4;
            // We are starting after the first dash. Remember start counting at 0.
            string SubscriberNum = phoneNumber.Substring(startPosition);
            // Extracts to the end of the string
            Console.Write("The subscriber number is :{0} ", SubscriberNum);
        }
    }
}





```csharp
Console.ReadKey();
}
}
```

- **26.** 我们有一个电话号码 111-222-3333，其中前 3 个字符是区号。接下来的 3 个数字是“中央办公室号码”。提取该号码并将其打印到控制台。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int startPosition = 4; // We are starting after the first dash
            int NumberOfCharsToExtract = 3;
            string CONumberStr = phoneNumber.Substring(4, NumberOfCharsToExtract);
            // Extracts to the end of the string
            // Console.WriteLine("The Central Office number is : {0}", CONumberStr);
            Console.ReadKey();
        }
    }
}
```

- **27.** 我们有一个以字符串 111-222-3333 给出的电话号码，其中前 3 个字符是区号。查找并打印区号中数字 1 的最后位置。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string phoneNumber = "111-222-3333";
            int lastSearchPosition = 2;
            int foundPosition = phoneNumber.LastIndexOf('1', lastSearchPosition);
            Console.Write("Last position of the number 1 in the area code is : {0}", foundPosition);
            Console.ReadKey();
        }
    }
}
```

- **28.** 我有以下字符串：" how are you? " 编写一个程序，删除前导和尾随空格并打印结果。通过在修剪后的字符串后面直接打印字母 'X' 来确认您已删除尾随空格。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = " how are you? ";
            string ending = "X";
            string s2 = s1.Trim();
            Console.WriteLine("{0}{1}", s2, ending);
            Console.ReadKey();
        }
    }
}
```

- **29.** 继续使用上一题中的字符串，编写一个程序仅修剪尾随空格，但不修剪前导空格。打印修剪后的语句。通过在修剪后的字符串后面直接打印字母 'X' 来确认您已删除尾随空格。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = " how are you? ";
            string ending = "X";
            string s2 = s1.TrimEnd();
            Console.WriteLine("{0}{1}", s2, ending);
            Console.ReadKey();
        }
    }
}
```

- **30.** 继续使用上一题中的字符串，编写代码仅修剪前导空格，但不修剪尾随空格。打印修剪后的语句。通过在修剪后的字符串后面直接打印字母 'X' 来确认您仅删除了前导空格。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s1 = " how are you? ";
            string ending = "X";
            string s2 = s1.TrimStart();
            Console.WriteLine("{0}{1}", s2, ending);
            Console.ReadKey();
        }
    }
}
```

- **31.** 字符串 "Mary had a little lamb,\nlittle lamb,\nlittle lamb,\nMary had a little lamb that was as white as snow" 打印出的内容为：
Mary had a little lamb,
little lamb,
little lamb,
Mary had a little lamb that was as white as snow
编写一个程序，确定童谣第 2 行中单词 "lamb" 相对于行首的位置。
提示：字符串方法 IndexOf(startpos, endpos)
代码逻辑
我们需要找到第 2 行的起始位置；它是童谣中第一个换行符后的第 1 个位置。然后我们需要找到第 2 行的结束位置；它是先前找到的第一个换行符后出现的第 1 个换行符。然后我们查找单词 "lamb"。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string rhymeLine = "Mary had a little lamb,\nlittle lamb,\nlittle lamb,\nMary had a little lamb that was as white as snow";
            int startPos = rhymeLine.IndexOf('\n') + 1;
            // 1st position after the newline gets us to line 2
            int endPos = rhymeLine.IndexOf('\n', startPos);
            int wordPos = rhymeLine.IndexOf("lamb", startPos, endPos);
            // Now we have the starting and ending positions
            Console.WriteLine("The last position of the word \"lamb\" in line 2 : {0}",
            (wordPos - startPos));
            Console.ReadKey();
        }
    }
}
```

### 格式化字符串输出

- **32.** 我有以下字符串对象：s1="Hello" 和 s2="Jonathan"，其中较短的字符串始终在 s1 中。编写一个程序，将这样一对字符串分别打印在连续的行上，s1 优先，右对齐，如下所示：Hello Jonathan 提示：String.PadLeft

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string s1 = "Hello", s2 = "Jonathan";
s1 = s1.PadLeft(s1.Length + (s2.Length - s1.Length));// Now s1 is as long as s2
Console.WriteLine(s1);
Console.WriteLine(s2);
Console.ReadKey();
}
}
}
```

注意：这里您看到了 <string>.PadLeft 方法的用法，它在左侧对相关字符串进行填充，使其达到所需长度。

- **33.** 修改上一题的答案，使用字符 'o' 而不是空格对较短的字符串进行前置填充。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string s1 = "Hello", s2 = "Jonathan";
s1 = s1.PadLeft(s1.Length + (s2.Length - s1.Length), 'o');
Console.WriteLine(s1);
Console.WriteLine(s2);
Console.ReadKey();
}
}
}
```

- **34.** 我有以下字符串对象：s1="Hello" 和 s2="Jonathan"，其中较短的字符串始终在 s1 中。编写一个程序，将这样一对字符串分别打印在连续的行上，左对齐，但是用足够多的句点（句号）填充较短的行，使其长度与较长的字符串相同。本练习的结果应为：Hello... Jonathan

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
    static void Main(string[] args)
    {
        string s1 = "Hello", s2 = "Jonathan";
        s1 = s1.PadRight(s1.Length + (s2.Length - s1.Length), '.');
        Console.WriteLine(s1);
        Console.WriteLine(s2);
        Console.ReadKey();
    }
}
}
```

- **35.** 我有以下字符串变量：s1="Mary"、s2="had"、s3="a"、s4="little" 和 s5="lamb"。在宽度为 10 个字符的字段中分别打印它们。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
    static void Main(string[] args)
    {
        string s1 = "Mary", s2 = "had", s3 = "a", s4 = "little", s5 = "lamb";
        Console.WriteLine("{0,10}", s1);
        Console.WriteLine("{0,10}", s2);
        Console.WriteLine("{0,10}", s3);
        Console.WriteLine("{0,10}", s4);
        Console.WriteLine("{0,10}", s5);
        Console.ReadKey();
    }
}
}
```

- **36.** 重复上一题，但是输出左对齐。另外，在每个单独的对齐字符串的左右两侧用字符 '|' 进行界定。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
    static void Main(string[] args)
    {
        string s1 = "Mary", s2 = "had", s3 = "a", s4 = "little", s5 = "lamb";
        Console.WriteLine("{0,-10}|", s1);
        Console.WriteLine("{0,-10}|", s2);
        Console.WriteLine("{0,-10}|", s3);
        Console.WriteLine("{0,-10}|", s4);
        Console.WriteLine("{0,-10}|", s5);
        Console.ReadKey();
    }
}
}
```

- **37.** 以下代码的输出是什么？

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
    static void Main(string[] args)
    {
        int x = 10;
        string s1 = "hello";
        string formatString01 = "{0, " + x + "}";
        Console.WriteLine(formatString01, s1);
        Console.ReadKey();
    }
}
}
```

该代码的输出是在 10 个字符字段中右对齐的字符串 s1。

本练习的目的是确保您熟悉这样一个事实：Console.Write/WriteLine 复合格式语句的格式部分本身只是一个字符串（在本示例中表达为变量 formatString01），因此可以单独准备，而不需要硬编码在 Console.Write/WriteLine 语句中。因此，如果您需要以编程方式修改格式语句中的字段宽度和其他内容，您可以这样做。

在本示例中，如果我们硬编码了格式字符串，则必须编写以下代码：Console.WriteLine("{0,10}", s1)；

{0,10} 正是我们在代码中创建并放入变量 formatString01 的字符串。

| 38. | String.Format 方法的用途是什么？ |
| --- | --- |
| | String.Format 方法的行为本质上类似于 Console.Write/WriteLine 方法，但其输出被放入一个字符串，而不是写入控制台。当您在代码的某些点生成中间输出，并希望将中间输出追加到一个字符串中，以便在后续处理的某个时间点输出最终字符串时，此方法非常有用。 |





## 第 6 章。条件处理

任何计算机语言的关键部分之一，就是能够根据布尔条件的结果来控制（或不控制）特定代码段/块的执行。本章将锻炼你使用条件处理语句（如 if、if/else、else 以及 switch 和 goto 语句）来控制特定代码块执行的技能。

| 条件运算符：if 和 if/else |
| --- |
| 1. 我有两个整数变量 x 和 y，值分别为 5 和 7。比较这两个值，并在比较时打印一条说明哪个更大的语句。仅使用 if 条件进行比较。 |
| using System; |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| bool b01; |
| bool b02; |
| int x = 5; |
| int y = 7; |
| b01 = x > y; |
| b02 = x < y; |
| if (b01 == true) |
| { |
| Console.WriteLine("{0} is greater than {1}", x, y); |
| } |
| if (b02 == true) |
| { |
| Console.WriteLine("{0} is greater than {1}", y, x); |
| } |
| Console.ReadKey(); |
| } |
| } |
| 或 |
| using System; |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| int x = 5; |
| int y = 7; |
| if (x > y) |
| { |
| Console.WriteLine("{0} is greater than {1}", x, y); |
| } |
| if (y > x) |
| { |
| Console.WriteLine("{0} is greater than {1}", y, x); |
| } |
| Console.ReadKey(); |
| } |
| } |
| 注释：比较两个解决方案时，应注意布尔变量 b01 和 b02 并非必需，因为语句 (x > y) 或语句 (y > x) 是一个自包含的语句，返回 true 或 false 的布尔结果。语句 if(<whatever>) 实际上的意思是“如果（括号内的内容为真），则运行 if 后面花括号中的命令”。 |
| 2. 我有两个浮点数变量 x 和 y，值分别为 5.77 和 7.83。比较这两个值，如果相等则说明相等，否则说明不相等。使用 if/else 结构。 |
| using System; |
| namespace PracticeYourCSharp |
| { |
| class Program |
| { |
| static void Main(string[] args) |
| { |
| float x = 5.77f; |
| float y = 7.83f; |
| if (x == y) |
| { |
| Console.WriteLine("The numbers are equal"); |
| } |
| else |
| { |
| Console.WriteLine("The numbers are not equal"); |
| } |
| Console.ReadKey(); |
| } |
| } |

说明：else 条件可以描述如下：if 条件中为假的任何内容都由 else 条件处理。回顾前面的示例，if(<whatever>) 的意思是 if（括号内的内容为真）。然后 else 处理 if 问题失败的任何内容。

- 3. 我有两个整数变量 x 和 y。编写一个程序来比较它们，并在比较时打印哪个更大，否则如果它们相等，则程序应说明它们相等。为 x 和 y 硬编码值 5 和 7 以测试你的程序。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 5;
            int y = 7;
            if (x > y)
            {
                Console.WriteLine("{0} is > {1}", x, y);
            }
            if (y > x)
            {
                Console.WriteLine("{0} is > {1}", y, x);
            }
            if (x == y)
            {
                Console.WriteLine("{0} is eq. {1}", x, y);
            }
            Console.ReadKey();
        }
    }
}
```

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int x = 5;
            int y = 7;
            if (x > y)
            {
                Console.WriteLine("{0} is > {1}", x, y);
            }
            else if (y > x)
            {
                Console.WriteLine("{0} is > {1}", y, x);
            }
            else if (x == y)
            {
                Console.WriteLine("{0} is eq. {1}", x, y);
            }
            Console.ReadKey();
        }
    }
}
```

- 4. 前面练习中展示的两个解决方案有什么区别？第 1 个解决方案会遍历并评估各自 if(<condition>) 语句中的每个条件。但是，如果前一个条件已被评估为真，则没有必要测试后续相关条件（例如，在这个特定练习中，既然我们已经知道 x > y，那么检查 y > x 或 x==y 就没有意义）。因此，第 2 个解决方案使用 else if 条件，如果前一个条件为真则不评估这些条件，因此更高效。

- 5. 编写一个程序，根据给定的温度值输出以下内容：
1. 如果温度 < 60，则输出 “Cold enough to wear a coat”
2. 如果温度 > 60 但 < 68，则输出 “Cold enough to wear a jacket”
3. 否则只需输出 “No outerwear required！”

将温度值硬编码到程序中。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int temperature = 0;
            // Set it to an initial value for our code. We can change it and recompile
            // in order to test the code for different temperatures.
            if (temperature < 60)
            {
                Console.WriteLine("Cold enough to wear a coat");
            }
            else if (temperature < 68)
            {
                //We've already handled whatever is less than 60
                Console.WriteLine("Cold enough to wear a jacket");
            }
            else
            {
                Console.WriteLine("No outerwear required!");
            }
            Console.ReadKey();
        }
    }
}
```

| | | |
|---|---|---|
| **组合多个条件** | | |
| 6. 给定两个数值变量 x 和 y，解释以下代码的含义：<br>if ((x > 5) && (y > 20))<br>{<br>    // Perform action...<br>} | 该代码的意思是，如果 x 大于 5 **且** y 大于 20，则执行花括号中的操作。 | |
| 7. 给定两个数值变量 x 和 y，解释以下代码的含义：<br>if ((x > 5) || (y < 20))<br>{<br>    // Perform action...<br>} | 该代码的意思是，如果 x 大于 5 **或** y 小于 20，则执行花括号中的操作。 | |
| 8. 给定三个数值变量 x、y 和 z，解释以下代码的含义：<br>if ((x > 5) || (y > 20) || (z == 0))<br>{<br>    // Perform action...<br>} | 该代码的意思是，如果 x 大于 5 **或** y 大于 20 **或** z 等于 0，则执行花括号中的操作。 | |
| 9. 给定三个整数 x、y 和 z，解释以下代码的含义（请密切关注花括号的位置）：<br>if ((x > 5) && ((y > 20) && (z == 0)))<br>{<br>    // Perform action...<br>} | 该代码首先分别评估两组不同的条件，即：<br>(x > 5)<br>**且**<br>((y > 20) && (z == 0))<br>&& 条件表示“如果两个单独的条件都为真”，则执行花括号中的操作。 | |

- 10. 使用三元运算符重写此代码片段：

```csharp
int x = 50, y = 0;
if (x > 10)
    y = 5;
else
    y = 27;
Console.WriteLine(y);
```

```csharp
int x = 50, y = 0;
y = x > 10 ? 5 : 27;
Console.WriteLine(y);
```

注意：你可以这样考虑三元运算符：value = question（结果为 true 或 false）? value if true : value if false；

- 11. 要求用户以 xxx-yyy-zzzz 格式输入电话号码。然后在控制台打印订户号码（yyy-zzzz 部分）中数字 1 的最后位置。如果数字 1 未出现在订户号码中，则打印该事实。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Please enter a phone number in the format xxx-yyy-zzzz");
            string phoneNumber = Console.ReadLine();

            int iStartIndex = phoneNumber.IndexOf("-") + 1; // Starting after the 1st dash

            int foundPosition = phoneNumber.LastIndexOf("1", phoneNumber.Length - 1, iStartIndex);
            // This returns the position relative to the beginning of the string
            // foundPosition = foundPosition - iStartIndex;
            // Position relative to the subscriber num.

            if (foundPosition >= 0)
            {
                Console.WriteLine("Last position of the number 1 in the subscriber number is {0}: ", foundPosition);
            }
            else
            {
                Console.WriteLine("The number 1 does not appear in the subscriber number\n");
            }
            Console.ReadKey();
        }
    }
}
```

### switch 语句

- 12. 解释你对 switch 语句工作原理的理解。给出一个使用 switch 语句的示例。

switch 语句是一种条件处理结构，它根据正在评估的变量的值，执行称为 case 的特定代码块。switch 结构使用 switch、case、break 和 default 关键字来确定、界定和退出 switch 结构中我们希望处理的特定代码块。每个 case 由 case 和 break 关键字界定（当在 case 块末尾使用 goto 语句时，不需要 break）。对于我们没有 case/break 块的任何条件，可以在 switch 块末尾使用 default 语句来处理。

例如，请参见以下代码块：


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



编写一个程序，反转数组中元素 [1] 到 [3]，使数组内容如下：

| 索引 | 值 |
|-------|-------|
| [0] | 10 |
| [1] | 13 |
| [2] | 12 |
| [3] | 11 |
| [4] | 14 |

```csharp
Array.Reverse(intArray01, startIndex, numElements);
Console.WriteLine("intArray01's contents are now {0},{1},{2},{3},{4}",
intArray01[0], intArray01[1],
intArray01[2], intArray01[3],
intArray01[4]);
}
}
```

13. 将数组的一部分复制到另一个数组
我们有一个名为 intArray01 的整数数组，包含 5 个元素，内容如下：

| 索引 | 值 |
|-------|-------|
| [0] | 55 |
| [1] | 747 |
| [2] | 15080 |
| [3] | 89 |
| [4] | 2333 |

将 intArray01 的前 3 个元素复制到 intArray02 数组中（intArray02 是一个包含 5 个元素的整数数组）。打印输出数组 intArray02。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] {500,747,15000,89,2333};
            int[] intArray02 = new int[5];
            Console.WriteLine("intArray02's contents are currently {0},{1},{2},{3},{4}", intArray02[0],
            intArray02[1], intArray02[2],
            intArray02[3], intArray02[4]);
            // Now the 1st 3 elements of intArray01 to intArray02
            Array.Copy(intArray01, intArray02, 3);
            Console.WriteLine("intArray02's contents are {0},{1},{2},{3},{4} ", intArray02[0],
            intArray02[1], intArray02[2],
            intArray02[3], intArray02[4]);
            Console.ReadKey();
        }
    }
}
```

14. 我们有一个名为 intArray01 的整数数组，包含 5 个元素，内容如下：

| 索引 | 值 |
|-------|-------|
| [0] | 55 |
| [1] | 747 |
| [2] | 15080 |
| [3] | 89 |
| [4] | 2333 |

将 intArray01 的第 2 个到第 4 个元素复制到 intArray02 的第 3 个到第 5 个位置（intArray02 也是一个包含 5 个元素的 int 数组）。在复制操作前后打印输出 intArray02 的内容。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] {55,747,15000,89,2333};
            int[] intArray02 = new int[5];
            Console.WriteLine("intArray02's contents are {0},{1},{2},{3},{4}", intArray02[0],
            intArray02[1], intArray02[2],
            intArray02[3], intArray02[4]);
            Array.Copy(intArray01, 1, intArray02, 2, 3);
            // The 2nd element in intArray01 is position [1].
            // the 3rd element in intArray02 is position [2].
            // and we are copying 3 elements.
            Console.WriteLine("intArray02's contents are now {0},{1},{2},{3},{4}", intArray02[0],
            intArray02[1], intArray02[2],
            intArray02[3], intArray02[4]);
            Console.ReadKey();
        }
    }
}
```

15. 编写一个程序，确定并打印输出以下数组的秩（列的总数）：
int[] intArray01 = new int[50];

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[50];
            int iArrayRank = intArray01.Rank;
            Console.WriteLine("The rank of the array is {0}.", iArrayRank);
            Console.ReadKey();
        }
    }
}
```

16. 我们有一个名为 intArray01 的 int 数组，包含 5 个元素，即 {10,11,12,13,14}。
编写一个程序，确定哪个数组元素包含值 13。
提示：使用方法 Array.IndexOf

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 10, 11, 12, 13, 14 };
            int soughtValueIndex = -1;
            int soughtValue = 13;
            soughtValueIndex = Array.IndexOf(intArray01, soughtValue);
            Console.WriteLine("The array index of the value 13 is {0}", soughtValueIndex);
            Console.ReadKey();
        }
    }
}
```

17. 我们有一个名为 intArray01 的整数数组，包含 6 个元素，内容如下：

| 索引 | 值 |
|-------|-------|
| [0] | 44 |
| [1] | 2 |
| [2] | 43 |
| [3] | 44 |
| [4] | 3 |
| [5] | 44 |
| [6] | 7 |

确定并打印输出包含数字 44 的最后一个数组索引。
提示：使用方法 Array.LastIndexOf

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 44, 2, 43, 44, 3, 44, 7 };
            int index = -1;
            int soughtValue = 44;
            index = Array.LastIndexOf(intArray01, soughtValue);
            Console.WriteLine("The last index of the value 44 is {0}", index);
            Console.ReadKey();
        }
    }
}
```

我们有一个名为 intArray01 的整数数组，包含 6 个元素，内容如下：

| 索引 | 值 |
|-------|-------|
| [0] | 109 |
| [1] | 44 |
| [2] | 43 |
| [3] | 44 |
| [4] | 44 |
| [5] | 17 |

查找仅在元素 1 到 3 的范围内，包含数字 44 的最后一个数组索引。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 109, 44, 43, 44, 44, 17 };
            int index = -1;
            index = Array.LastIndexOf(intArray01, 44, 3, 3);
            // Starting at element [3] and looking backwards, 3
            // elements, that is, [3],[2],[1]
            Console.WriteLine("Looking strictly at array elements 1 to 3, the last index of the value 44 is {0}", index);
            Console.ReadKey();
        }
    }
}
```

注意：Array.LastIndexOf 的此重载执行向后搜索。

我们有一个名为 intArray01 的数组，包含 8 个元素，即 1.4x10^0、1.39x10^0、42、43.8、8、23.64、18 和 200。对数组进行排序并打印其内容。

提示：Array.Sort。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double[] Array01 = new double[] { 1.4E9, 1.39E9, 42, 43.8, 8, 23.64, 18, 200 };
            Array.Sort(Array01);
            Console.WriteLine("Array01's contents are now {0},{1},{2},{3},{4},{5},{6},{7}",
            Array01[0], Array01[1], Array01[2], Array01[3], Array01[4],
            Array01[5], Array01[6], Array01[7]);
            Console.ReadKey();
        }
    }
}
```

我们有一个名为 intArray01 的整数数组，初始化为以下 5 个元素：{17,42,43,8,23}。编写一个程序，将两个额外元素（即值 57 和 84）追加到数组末尾。

提示：使用 Array.Resize 方法使数组变大，然后将这些新值添加到数组中。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 17, 42, 43, 8, 23 };
            Array.Resize<int>(ref intArray01, 7);
            // The components of this line are explained as follows:
            // 1. int[] that it is going to resize an integer array
            // 2. ref : This keyword this will be looked at closer in a later chapter.
            //      It is a keyword that indicates that allows Array.Resize to modify
            //      the variable intArray01 that appears in our method Main.
            // 3. intArray01 is the name of the array that is to be resized
            // 4. 7 is the target new size of the array being resized
            intArray01[5] = 57;
            intArray01[6] = 84;
            Console.WriteLine("intArray01[5]={0} & intArray01[6]={1}",intArray01[5],intArray01[6]);
            Console.ReadKey();
        }
    }
}
```

### 数组与字符串

- 21. 编写一行代码，声明一个名为 sArray01 的字符串数组。

```csharp
string[] sArray01;
```

- 22. 编写一行代码，初始化上一题中的字符串数组，使其容量为 10 个元素。

```csharp
string[] sArray01 = new string[10];
```

- 23. 用以下单词依次初始化上一题中字符串数组的内容，分别对应数组的后续索引："Mary"、"had"、"a"、"little"、"lamb"。

```csharp
string[] sArray01 = new string[10];
sArray01[0] = "Mary";
sArray01[1] = "had";
sArray01[2] = "a";
sArray01[3] = "little";
sArray01[4] = "lamb";
```

- 24. 编写一个程序，打印输出上一题中数组的长度。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sArray01 = new string[10];
            sArray01[0] = "Mary"; sArray01[1] = "had"; sArray01[2] = "a";
            sArray01[3] = "little"; sArray01[4] = "lamb";
            Console.WriteLine("Array length = {0}", sArray01.Length);
        }
    }
}
```

注意：如上述答案所示，数组的 Length 是数组中分配的空间数量，而不是已占用空间的数量。

- 25. 编写一个程序，将上一题中数组中的单词连接成一个字符串，每个单词之间用空格分隔。打印输出结果字符串。

提示：方法 String.Join

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sArray01 = new string[10];
            sArray01[0] = "Mary"; sArray01[1] = "had"; sArray01[2] = "a";
            sArray01[3] = "little"; sArray01[4] = "lamb";
            string rhyme = String.Join(" ", sArray01);
            Console.WriteLine(rhyme);
        }
    }
}
```





26. 矩阵/多维数组

编写一行代码，声明一个名为 matrixA 的二维整数数组/矩阵。

`int[,] matrixA;`

[,] 是告诉编译器我们正在定义二维数组/矩阵的内容。

27. 编写一行代码，实例化一个名为 matrixA、维度为 2 x 3 的二维整数矩阵。

`int[,] matrixA = new int[2,3];`

28. 编写适当的一行代码，声明一个名为 matrixB 的五维整数数组/矩阵变量。

`int[,,,,] matrixB;`

29. 编写一行代码，展示实例化一个名为 matrixB、维度为 10 x 4 x 3 x 5 x 12 的五维整数矩阵。

`int[,,,,] matrixB = new int[10,4,3,5,12];`

30. 实例化两个 2 x 3 的整数矩阵，变量名分别为 matrix1 和 matrix2，并按如下方式初始化：
matrix1
1 2 3
4 5 6

matrix2
5 5 8
3 1 3

using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int[,] matrix2 = new int[,] { { 5, 5, 8 }, { 3, 1, 3 } };
            Console.ReadKey();
        }
    }
}

31. 关于先前定义的 matrix1，说明以下代码将返回什么：
matrix1.Length;

6
原因：Length 返回矩阵所有维度的乘积，在此例中 = 2 x 3 = 6。

32. 关于上面的 matrix1，编写一行代码，打印出 matrix1 有多少个维度。

相关代码行如下：
`Console.WriteLine(matrix1.Rank);`

33. 特别关注先前定义的 matrix1，编写代码打印出 (1) 其维度数量和 (2) 每个维度的长度。

using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            Console.WriteLine("# of dimensions = {0}", matrix1.Rank);
            Console.WriteLine("Length of the 1st dimension is {0}", matrix1.GetLength(0));
            Console.WriteLine("Length of the 2nd dimension is {0}", matrix1.GetLength(1));
            Console.ReadKey();
        }
    }
}

## 第 8 章。迭代/循环

编程语言中轻松遍历一组项目（例如数组的各个元素）并对每个元素执行常见操作的能力，是实现紧凑代码的关键推动因素。本章包含关于 C# 中不同循环机制的练习，例如 while、do/while、for 和 foreach 循环。还介绍了需要使用循环跳转关键字 continue、break 和 goto 的练习，以及关于嵌套循环和无限循环的练习。

| while 循环 | |
| --- | --- |
| 1. 我们有一个整数数组<br>intArray01，包含 5 个元素<br>数组中指定位置的内容如下：<br>[0] - 18<br>[1] - 42<br>[2] - 26<br>[3] - 44<br>[4] - 55<br><br>使用 while 循环，按以下格式打印此数组中包含的值：<br>intArray01[<index>] = <value> | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };<br>            int loopCounter = 0; // We are starting at element 0<br>            int arrayLength = intArray01.Length; // upper limit<br>            while (loopCounter < arrayLength)<br>            {<br>                Console.WriteLine("intArray01[{0}] = {1}", loopCounter,<br>                intArray01[loopCounter]);<br>                loopCounter = loopCounter + 1;<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 2. 使用 while 循环，以相同的输出格式逆序打印前一练习中数组的内容。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };<br>            int loopCounter = intArray01.Length - 1; // We are starting at the last element<br>            while (loopCounter >= 0)<br>            {<br>                Console.WriteLine("intArray01[{0}] = {1}", loopCounter, intArray01[loopCounter]);<br>                loopCounter = loopCounter - 1;<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |

### for 循环

3. 使用以下示例代码解释 for 循环的组成部分和工作原理：

```
int loopCounter;
for(loopCounter=3; loopCounter < 10; loopCounter++)
{
 // do action
}
```

for 循环的控制部分包含以下元素：

- 1. 关键字 **for**，它括住循环的其他控制元素。
- 2. 括号内用分号分隔的其他控制元素。

在括号中，按顺序有以下内容：

- 1. 一条语句，指示 **for** 循环的控制变量名称，并指定其初始值。在上面的示例中，我们说明名为 **loopCounter** 的循环计数变量的初始值为 3。请注意，控制变量的初始化不必在 **for** 循环的控制部分内完成；在这种情况下，**for** 循环的初始化部分将留空。
- 2. 一条条件语句，说明在条件 **为 true 时** 允许 **for** 循环继续运行。在我们的示例中，我们的意思是“只要变量 **loopCounter** 的值小于 10，就继续执行此循环”。
- 3. 最后，一条增量语句，指示在执行由 **for** 循环控制的语句中应执行的操作的每次迭代后，要添加到循环计数器的增量值。在我们的示例中，我们指示循环计数器 **loopCounter** 应该递增 1。

本示例中 for 循环的主体显示为：

```
{
 // do action
}
```

紧随 **for** 循环之后的这些大括号包围了在 for 循环的每次迭代中要运行的代码。

从某种意义上说，**for** 循环是 C# 中 **while** 循环的重新包装版本。之所以可以说这样，是因为其条件语句的意思是“_当此条件为 true 时_ 继续循环”。

请注意，如果您只有一行代码希望在 **for** 循环的每次迭代中执行，则无需为要运行的单行代码添加大括号。例如，我们会写：

```
int loopCounter;
for(loopCounter=3; loopCounter < 10; loopCounter++)
single line of action.
```

另一个需要注意的是，循环控制组件中的任何（或全部）组件都可以缺失！控制语句中的两个分号是强制性的。

4. 我们有以下数组定义：int[] intArray01 = new int[]{18,42,26,44,55};
使用 for 循环，按以下格式打印此数组中包含的值：
intArray01[index] = <value>

```
using System;
namespace PracticeYourCSharp
{
 class Program
 {
 static void Main(string[] args)
 {
 int[] intArray01 = new int[]{ 18, 42, 26, 44, 55 };
 int loopCounter;
 for (loopCounter = 0; loopCounter < intArray01.Length; loopCounter = loopCounter + 1)
 {
```

### C# 中 for 循环的注释/说明

实际上，在 C# 中，for 循环可以被视为以下结构的 while 循环（以上面的答案为例）：

```
loopCounter=0; // initial condition
while (loopCounter < intArray01.Length) // the termination condition
{
    Console.WriteLine("intArray01[{0}] = {1}", loopCounter, intArray01[loopCounter]);
    loopCounter=loopCounter+1; // the increment of the counter as specified
}
```

如果您在构建 for 循环时遇到困难，可以先构建其 while 循环对应项。

- 5. 使用 for 循环，以相同的输出格式逆序写出前一练习中的相同数组。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            int loopCounter;
            for (loopCounter = intArray01.Length - 1; loopCounter >= 0; loopCounter-=1)
            Console.WriteLine("intArray01[{0}] = {1}", loopCounter, intArray01[loopCounter]);
        }
    }
}
```

- 6. 以下两个 for 循环代码示例有什么区别？

```
int i;
for (i=0; i<10; i++)
{
    Console.WriteLine(i);
}

vs.

for (int i=0; i<10; i++)
{
    Console.WriteLine(i);
}
```

两个循环之间的区别在于，在第二个代码片段中，循环控制变量是在 for 循环的控制结构中定义的。除此之外，两个循环完全相似。还要注意，在第二个代码示例中，循环变量的生命周期在 for 循环结束时过期，因为它是在循环的控制结构中定义的。

- 7. 预测并解释以下代码片段的输出：

```
int i;
for (i=0; i < 3; i++)
    Console.WriteLine(i);
Console.WriteLine("hello");
```

输出为：
0
1
2
hello

解释
如果 for 循环后面的代码行周围没有大括号，则仅将紧随 for 循环之后的第一行代码视为循环体。





### foreach 循环

8. 我们有一个名为 intArray01 的整数数组，包含 5 个元素，在指定位置的内容如下：[0] - 18 [1] - 42 [2] - 26 [3] - 44 [4] - 55。使用 foreach 循环，打印出数组的内容（本示例中不要打印索引，只打印值）。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
foreach (int item in intArray01)
{
Console.WriteLine("{0}", item);
}
Console.ReadKey();
}
}
}
```

注意：当需要对所考虑数组中的每个元素执行操作时，foreach 循环更有用。与 for 和 while 循环不同，foreach 循环没有索引。

9. 使用与上一练习相同的循环，使用 foreach 循环以如下方式打印此数组中包含的值：intArray01[<index>] = <value>

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
int index = 0;
foreach (int item in intArray01)
{
Console.WriteLine("intArray01[{0}] ={1}", index, item);
index = index + 1;
}
Console.ReadKey();
}
}
}
```

注释/说明：foreach 循环没有索引；相反，在每次迭代中，它将正在评估的序列/数组中的下一项放入其声明语句中存在的变量（在本练习中，例如，它将数组 intArray01 中的内容逐个元素地放入变量 item 中）。因此，如果我们想打印索引，就必须自己创建一个索引。

10. 使用 foreach 循环，以与上述相同的输出格式，按逆序打印上一练习中数组的值。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
int index = 0;
Array.Reverse(intArray01);
foreach (int arrayValue in intArray01)
{
    Console.WriteLine("intArray01[{0}] ={1}", index, arrayValue);
    index = index + 1;
}
    Console.ReadKey();
}
}
}
```

注释/说明：foreach 循环没有“反向”等价物。也就是说，你必须反转目标数组，然后将 foreach 应用于反转后的数组（实际上，你应该将数组复制到新变量并反转副本，而不是反转原始数组）。

11. 针对上一练习中的数组，使用 foreach 循环以如下格式打印此数组中每隔一个值：
`intArray01[index] = <value>`
（这将仅打印数组元素 0、2、4 的信息）

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            int index = 0;
            foreach (int arrayItem in intArray01)
            {
                if (index % 2 == 0) // if index is an even number (that’s how we get every 2nd one)
                {
                    Console.WriteLine("intArray01[{0}] ={1}", index, arrayItem);
                }
                index = index + 1;
            }
            Console.ReadKey();
        }
    }
}
```

说明：同样，由于 foreach 语句的性质，它不像使用其他任何循环结构那样适合此场景。

12. 重复上一练习，这次使用 for 循环。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            for (int j = 0; j < intArray01.Length; j+=2)
            {
                Console.WriteLine("intArray01[{0}] ={1}", j, intArray01[j]);
                Console.ReadKey();
            }
        }
    }
}
```

注意：注意循环索引如何每次递增 2，以实现每隔一个条目打印一次的指定输出效果。

### 13. 使用 while 循环重复上一练习。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[] intArray01 = new int[] { 18, 42, 26, 44, 55 };
            int counter = 0; // We will be starting at the 0th index.
            int arrayLength = intArray01.Length;
            while (counter < intArray01.Length)
            {
                Console.WriteLine("intArray01[{0}]={1} ", counter, intArray01[counter]);
                counter = counter + 2;
            }
            Console.ReadKey();
        }
    }
}
```

### 14. 在什么情况下 do/while 循环是一个不错的选择？

当你有必须在检查循环条件之前至少运行一次的内容时。可以将此循环视为：*你必须先执行，然后再检查条件以进行潜在的后续操作*。

### 15. 使用 do/while 循环，计算并打印 10 的阶乘。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            double iNumToCalculateFactorial = 10;
            long result = 1;
            int index = 1;
            do
            {
                result = result * index;
                index++;
            } while (index <= iNumToCalculateFactorial);
            Console.WriteLine("{0}! = {1}", iNumToCalculateFactorial, result);
            Console.ReadKey();
        }
    }
}
```

### 16. 使用无限 while 循环，无限期地打印以下字符串：
"Hello!"

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            while (true)
            {
                Console.WriteLine("Hello!");
            }
        }
    }
}
```

### 17. 使用无限 for 循环重复上一练习。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            for ( ; ; )
            {
                Console.WriteLine("Hello!");
            }
        }
    }
}
```

18. 以下代码的输出是什么？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;
            for (j = 1; j < 5; j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ", j, k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

输出：
(1,1) (1,2) (1,3) (1,4)
(2,1) (2,2) (2,3) (2,4)
(3,1) (3,2) (3,3) (3,4)
(4,1) (4,2) (4,3) (4,4)

注意：本练习的目的是展示嵌套 for 循环在输出矩阵中的应用。

19. 编写一个程序，输出以下模式：
(A,1) (A,2) (A,3) (A,4)
(B,1) (B,2) (B,3) (B,4)
(C,1) (C,2) (C,3) (C,4)
(D,1) (D,2) (D,3) (D,4)
(E,1) (E,2) (E,3) (E,4)

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;

            String[] letters =
                new String[] { "A", "B", "C", "D", "E"};

            for (j = 0; j < letters.Length; j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ",
                        letters[j], k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

或

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int j, k;
            int start = (int)'A';

            for (j = start; j < (start + 5); j++)
            {
                for (k = 1; k < 5; k++)
                {
                    Console.Write("({0},{1}) ",
                        (char)j, k);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

注意：在本练习中，char[]（我们尚未学习 char 类型）代替 String[] 也可以正常工作。

注意：虽然我们确实尚未正式学习 char 类型及其与无符号整数类型的关系，但我们也提供此解决方案。

### continue、break、goto 和 label 关键字

| 问题 | 答案 |
| :--- | :--- |
| **20.** 编写一个 for 循环，按顺序打印 1 到 1000 的值；但是，使用 break 语句在循环计数器的值为 10 时停止循环的运行。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            for (int i = 1; i <= 1000; i++)<br>            {<br>                if (i == 10) break;<br>                Console.WriteLine(i);<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| **21.** continue 运算符有什么作用？ | continue 运算符是一个运算符，当存在于循环中时，会导致代码立即返回到循环的开头。 |
| **22.** 编写一个 for 循环，从 1 循环到 50 并打印每个值；但是，使用 continue 语句，跳过每个能被 5 整除的值。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            for (int i = 0; i < 50; i++)<br>            {<br>                if (i % 5 == 0) continue;<br>                Console.WriteLine(i);<br>            }<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| **23.** C# 中的标签是什么，如何使用？ | |





标签是代码片段中一个*命名点*，**goto**语句可以跳转到该点。
goto 意为“去某个地方”，而那个地方就是标签。因此，当你使用 **goto** 时，**goto** 语句的用法是：
`goto <label>;`
标签总是以冒号结尾。
标签的命名规范就是任何有效的标识符（即任何作为变量名有效的名称）。
请注意，即使没有 **goto** 跳转到该标签，你也可以在代码中放置标签。

### 24. 描述 goto 语句的工作原理。

goto 语句是一种允许你将控制权从代码中的给定点转移到代码中其他*带标签的点*的语句。goto 语句的用法如下：
`goto <label>;`
goto 语句的好处是，如果需要，它允许你以非顺序的方式在代码中移动。goto 语句甚至赋予你跳出循环的能力。
不过请注意，良好的编程实践会尽可能避免使用 **goto** 语句。
还要注意，goto 语句不仅用于循环，也可以用于任何其他代码。
下面的示例可以运行，以观察 **goto** 语句的工作原理。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("1");
            goto POINT_A;
            Console.WriteLine("2");
            POINT_A: Console.WriteLine("3");
            Console.ReadKey();
        }
    }
}
```

运行此代码时，可以看到输出如下：
1
3
也就是说，goto 语句跳转到了代码中标记为 **POINT_A** 的点，从而跳过了本应打印字符串“2”的那一行。

### 25. 我想输出以下模式：

A1 A2 A3 A4 A5 A6 A7 A8 A9 A10
B1 B2 B3 B4 B5 B6 B7 B8 B9 B10
C1 C2 C3 C4

编写一个程序，使用嵌套 for 循环和一个 goto 来跳出循环到名为 my_breakout_point 的标签。在 my_breakout_point 处，打印出 “\nJust saw a C#”。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] cArray01 = { 'A', 'B', 'C' };
            for (int i = 0; i < cArray01.Length; i++)
            {
                for (int j = 1; j < 10; j++)
                {
                    string sf01 = String.Format("{0}{1}", cArray01[i], j);
                    if (sf01.Equals("C5") == true) goto my_breakout_point;
                    Console.Write(sf01); Console.Write(" ");
                }
                Console.WriteLine();
            }
            my_breakout_point: Console.WriteLine("\nJust saw a C5");
            Console.ReadKey();
        }
    }
}
```

### 26. 描述循环上下文中 break 语句的目的。

在循环上下文中，break 语句会导致循环立即停止处理，并将控制权转移到循环后紧随其后的语句。

### 27. 我想输出以下模式：

A1 A2 A3 A4 A5 A6 A7 A8 A9 A10
B1 B2 B3 B4 B5 B6 B7 B8 B9 B10
C1 C2 C3 C4
D1 D2 D3 D4 D5 D6 D7 D8 D9 D10
E1 E2 E3 E4 E5 E6 E7 E8 E9 E10

使用嵌套 for 循环来实现这一点。
提示：在内层循环中遇到 C5 时使用 break 语句。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] CArray01 = { 'A', 'B', 'C', 'D', 'E' };
            for (int i = 0; i < CArray01.Length; i++)
            {
                for (int j = 1; j < 10; j++)
                {
                    string sf01 = String.Format("{0}{1}", CArray01[i], j);
                    if (sf01.Equals("C5") == true) break;
                    Console.Write(sf01); Console.Write(" ");
                }
                Console.WriteLine(); // that break statement jumps to this line
                Console.ReadKey();
            }
        }
    }
}
```

### 28. 给定一个维数未知的矩阵 M，编写一个代码片段来确定并打印出其每个维度的长度。

注意：矩阵只是一个多维数组。

```csharp
Console.WriteLine("# of dimensions = {0}", M.Rank);
for(int j=0; j < M.Rank; j++)
{
    Console.WriteLine("The length of dimension {0} = {1} ", j, M.GetLength(j));
}
```

### 29. 增强/修改上述代码，针对名为 matrix1 的以下 2 x 3 整数矩阵进行测试：

matrix1
1 2 3
4 5 6

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int rank = matrix1.Rank;
            for (int k = 0; k < rank; k++)
            {
                int length = matrix1.GetLength(k);
                Console.WriteLine("Length of dimension {0}={1}", k, matrix1.GetLength(k));
            }
            Console.ReadKey();
        }
    }
}
```

### 30. 编写一个程序，以问题中出现的表格形式打印出上一题中的 matrix1。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int a, b; // These will be our loop counters
            // Now we are going to print these out row by row
            // for (a = 0; a < matrix1.GetLength(0); a++)
            for (b = 0; b < matrix1.GetLength(1); b++)
            {
                Console.Write( " {0} ", matrix1[a, b]);
            }
            Console.WriteLine();
            // We are writing row by row. This line moves us to the next line.
            Console.ReadKey();
        }
    }
}
```

### 31. 编写一个程序，将以下两个 2 x 3 矩阵相加，并以相同的 2 x 3 格式打印出结果矩阵。

```
1   2   3
4   5   6
+
5   5   8
3   1   3
```

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int[,] matrix1 = new int[,] { { 1, 2, 3 }, { 4, 5, 6 } };
            int[,] matrix2 = new int[,] { { 5, 5, 8 }, { 3, 1, 3 } };
            int[,] resultMatrix = new int[2, 3];
            for (int a = 0; a < matrix1.GetLength(0); a++)
            {
                for (int b = 0; b < matrix1.GetLength(1); b++)
                {
                    resultMatrix[a, b] = matrix1[a, b] + matrix2[a, b];
                    Console.Write("{0} ", resultMatrix[a, b]);
                }
                Console.WriteLine();
            }
            Console.ReadKey();
        }
    }
}
```

### 32. 使用包含以下元素的字符串数组：绘制以下模式：

o
oo
ooo
oooo
ooooo
oooooo
ooooooo
oooooooo
ooooooooo

o       o
oo     oo
ooo   ooo
oooo oooo
ooooooooo
ooooooooo
ooooooooooooooooo
ooooooooooooooooo
oooo   oooo
ooo   ooo
oo     oo
o       o
o       o

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string[] patternArray = new string[] { "o", "oo", "ooo", "oooo", "ooooo", "oooooo", "ooooooooo", "oooooooooo",
"ooooooooo", "oooooooooo" };
int maxlength = 0;
foreach (string s in patternArray)
{
if (s.Length > maxlength) maxlength = s.Length;
}
int fieldWidth = maxlength;
for (int i = 0; i < patternArray.Length; i++)
{
string formatStr = "{0,-" + fieldWidth + "}" + "{0," + fieldWidth + "}";
string outputStr = String.Format(formatStr, patternArray[i]);
Console.WriteLine(outputStr);
}
// Now the lower part of the pattern
for (int i = (patternArray.Length - 2); i >= 0; i--)
{
string formatStr = "{0,-" + fieldWidth + "}" + "{0," + fieldWidth + "}";
string outputStr = String.Format(formatStr, patternArray[i]);
Console.WriteLine(outputStr);
}
Console.ReadKey();
}
}
}
```

| 练习 | 任务 |
| :--- | :--- |
| E1 | 使用与前一练习相同的源模式，编写代码以输出以下模式：<br><br>o             o<br>oo           oo<br>ooo         ooo<br>oooo       oooo<br>ooooo     ooooo<br>oooooo   oooooo<br>ooooooo ooooooo<br>oooooooo oooooooo<br>oooooooooooooooo<br>oooooooo oooooooo<br>ooooooo ooooooo<br>oooooo   oooooo<br>ooooo     ooooo<br>oooo       oooo<br>ooo         ooo<br>oo           oo<br>o             o |
| E2 | 使用与上述相同的源模式，编写代码以输出以下模式：<br><br>oooooooooooooooo<br>oooooooo oooooooo<br>ooooooo ooooooo<br>oooooo   oooooo<br>ooooo     ooooo<br>oooo       oooo<br>ooo         ooo<br>oo           oo<br>o             o<br>oo           oo<br>ooo         ooo<br>oooo       oooo<br>ooooo     ooooo<br>oooooo   oooooo<br>ooooooo ooooooo<br>oooooooo oooooooo<br>oooooooooooooooo |
| E3 | 编写一个程序，将两个维数相同的三维矩阵相加。 |
| E4 | 编写一个程序，将两个维数相同的 n x m 矩阵相加。 |
| E5 | 我有一个字符串数组，其中每个字符串的长度不确定。<br>输出该字符串数组，每个字符串宽度相同，并用 '\|' 字符在左右两侧界定字符串。<br>提示：确定最长字符串的长度。那将是你的字段宽度。然后使用 FormatString 以适当的方式输出每一行。 |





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





```
Hint: use the static method String.Compare
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string s01, s02;
            int result;
            bool ignorecase = true;
            Console.Write("Please enter the first string: ");
            s01 = Console.ReadLine();
            Console.Write("Please enter the second string: ");
            s02 = Console.ReadLine();
            result = String.Compare(s01, s02, ignorecase);
            if (result < 0)
            Console.Write("{0} comes before {1} alphabetically", s01, s02);
            else if (result > 0)
            Console.Write("{0} comes before {1} alphabetically", s02, s01);
            else
            Console.Write("{0} and {1} are the same string", s02, s01);
            Console.ReadKey();
        }
    }
}
```

8. 我们希望将用户输入的温度从摄氏度转换为华氏度，或反之。要求用户以 <温度><F|C> 的格式输入温度，然后将输入值转换为另一种温度标尺并打印出来。例如，如果用户输入 20C，检测到它是摄氏度并将其转换为等效的华氏度，并显示“等效温度 = 68F”。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("enter temperature: ");
            string sInput = Console.ReadLine();
            string tempScale;
            sInput = sInput.ToLower(); //make the input one uniform case
            if (sInput.Contains("f"))
            tempScale = "f";
            else if (sInput.Contains("c"))
            tempScale = "c";
            else
            {
            Console.WriteLine("You have to specify C or F");
            Console.ReadKey();
            return;
            }
            sInput = sInput.Replace("f", "");
            sInput = sInput.Replace("c", "");
            // Now we should only have a number in sInput. Parse it out as a double
            double d01;
            if ((Double.TryParse(sInput, out d01)))
            {
            Console.WriteLine("what you entered was not a valid number");
            Console.ReadKey();
            return;
            }
            // Okay, now do the conversion
            if (tempScale.Equals("F"))
            {
            Console.WriteLine("Equivalent temp = {0}C", (d01 - 32) * ((float)5 / (float)9));
            }
            else
            {
            Console.WriteLine("Equivalent temp = {0}F", (d01 * (float)9 / (float)5) + 32);
            Console.ReadKey();
            }
        }
    }
}
```

9. 使用无限循环，反复要求用户输入以下任意数据类型：布尔型、短整型、整型、长整型、浮点型、双精度型、十进制型、大整型或字符串。确定数据的类型并打印类型。当用户输入“quit”时，退出程序。提示：使用 <类名>.TryParse 方法。

```
using System;
using System.Numerics;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool inputBool;
            short inputInt16;
            int inputInt32;
            long inputInt64;
            float inputFloat; // This is also known as single
            double inputDouble;
            decimal inputDecimal;
            BigInteger inputBigInt;

            while (true)
            {
                Console.Write("Enter any integer, float, double, BigInt,
                boolean or string item: ");
                string sInput = Console.ReadLine();

                if (sInput.Equals("quit")) break;
                if (Boolean.TryParse(sInput, out inputBool))
                    Console.WriteLine("You entered a boolean");
                else if (Int16.TryParse(sInput, out inputInt16))
                    Console.WriteLine("You entered a short integer ");
                else if (Int32.TryParse(sInput, out inputInt32))
                    Console.WriteLine("You entered an integer (4 bytes)");
                else if (Int64.TryParse(sInput, out inputInt64))
                    Console.WriteLine("You entered a long integer ");
                else if (BigInteger.TryParse(sInput, out inputBigInt))
                    Console.WriteLine("You entered a BigInteger");
                else if (float.TryParse(sInput, out inputFloat))
                    Console.WriteLine("You entered a float");
                else if (double.TryParse(sInput, out inputDouble))
                    Console.WriteLine("You entered a double");
                else if (Decimal.TryParse(sInput, out inputDecimal))
                    Console.WriteLine("You entered a decimal ");
                else
                    Console.WriteLine("the type you entered is a string");
            }
            Console.ReadKey();
        }
    }
}
```

请注意，代码中的数值比较是按照特定顺序编写的；从最小到最大。原因是，例如，如果我们在 float.TryParse 之前使用 double.TryParse 检查浮点数，它会对真正只是浮点数的值返回 true！此逻辑也适用于字符串/类字符串类型；我们必须先检查输入的数据是否为布尔值，再检查是否为字符串，因为输入的字符串“true”或“false”看起来像字符串。

## 第 10 章。控制台处理 III：命令行输入

存在大量程序直接从命令行运行，或由其他程序调用而无需直接用户输入。其中许多程序在调用时需要通过命令行（或由其调用程序）传递参数。本章介绍的练习旨在确保理解程序如何接收和处理在调用时传递给它的命令行输入。

鉴于我们是在 Visual Studio 环境中而非实际命令行运行程序，我们将使用 Visual Studio 提供的功能，为在其中运行的程序提供命令行参数。

### 如何从 Visual Studio 内向程序传递命令行参数

（以下说明适用于 Visual Studio 2015 和 2013）：

- 1. 在 **解决方案资源管理器**（如果工作区中未显示解决方案资源管理器，请从“视图”菜单选项中选择它）中，右键单击 **属性** 选项并选择 **打开**。
- 2. 查看左侧的选项列表并注意 **调试** 选项。选择它。
- 3. 窗口右侧应出现一个标题为 **命令行参数** 的文本框。这是你输入命令行参数的地方。

我们现在进行练习。

| | |
|---|---|
| 1. | 以下方法声明中括号内的信息是什么意思？`static void Main(string[] args)` |
| | 这意味着该方法期望接收一个字符串数组。由于该方法是 `Main`，实际上由操作系统调用，这意味着该方法期望操作系统（或直接调用此程序的任何程序）将其传递一个类型为 `string` 的数组。可以向其传递空数组，在这种情况下，字符串数组 `args` 的 `Length` 属性将为 0。 |
| 2. | 命令行输入被解释为何种类型？ |
| | 命令行输入始终被解释为 **string**。这意味着，如果我们期望数值输入，则必须使用 `TryParse` 方法将相关字符串转换为数字。 |
| 3. | 编写并测试一个程序，该程序可以接受任意数量的命令行参数，然后打印出接收到的命令行参数数量，并按以下格式打印每个参数值：`argument[<x>] = <argument value>` |
| | ```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Number of args={0}", args.Length);
            for (int i = 0; i < args.Length; i++)
            {
                Console.WriteLine("argument[{0}] = {1}", i, args[i]);
            }
        }
        Console.ReadKey();
    }
}
``` |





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

## 第 11 章. Char 类型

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

### String/Char 关系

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

#### 解决方案 #1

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

#### 解决方案 #2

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

## 第 12 章. 日期/时间处理与测量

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




```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            int dayOfYear = DateTime.Now.DayOfYear;
            Console.WriteLine("Today is day {0} of the year.", dayOfYear);
            Console.ReadKey();
        }
    }
}
```

- 6. 现在的日期和时间一个月后将会是怎样？提示：<DateTime>.AddMonths

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime oneMonthFromNow = currentDateTime.AddMonths(1);
            Console.WriteLine("The date and time one month from now is {0}", oneMonthFromNow);
            Console.ReadKey();
        }
    }
}
```

- 7. 2个月前的日期和时间是什么？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime twoMonthsAgo = currentDateTime.AddMonths(-2);
            Console.WriteLine("The date and time two months ago was: {0}", twoMonthsAgo);
            Console.ReadKey();
        }
    }
}
```

- 8. 1年后的日期和时间将会是怎样？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime oneYearFromNow = currentDateTime.AddYears(1);
            Console.WriteLine("One year from now is {0}", oneYearFromNow);
            Console.ReadKey();
        }
    }
}
```

- 9. 2小时后的时间（不含日期）将会是怎样？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime twoHoursFromNow = currentDateTime.AddHours(2);
            Console.WriteLine("In 2 hours the time will be {0} hrs {1} mins {2} seconds",
                twoHoursFromNow.Hour, twoHoursFromNow.Minute, twoHoursFromNow.Second);
            Console.ReadKey();
        }
    }
}
```

- 10. 25分钟后的时间（不含日期）将会是怎样？

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime currentDateTime = DateTime.Now;
            DateTime timeFromNow = currentDateTime.AddMinutes(25);
            Console.WriteLine("In 25 minutes the time will be {0} hrs {1} mins {2} seconds",
                timeFromNow.Hour, timeFromNow.Minute, timeFromNow.Second);
            Console.ReadKey();
        }
    }
}
```

- 11. 将 DateTime 对象初始化为你的生日。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // For one born on 1st Jan. 1970
            Console.ReadKey();
        }
    }
}
```

- 12. 用天数表示你的年龄。
提示：使用 TimeSpan 对象。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // For one born on 1st Jan. 1970
            DateTime currentDateTime = DateTime.Now;
            TimeSpan age = currentDateTime.Subtract(birthday);
            double ageInDays = age.TotalDays;
            Console.WriteLine("My age is {0} days", ageInDays);
            Console.ReadKey();
        }
    }
}
```

- 13. 用小时数表示你的年龄。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // For one born on 1st Jan. 1970
            DateTime currentDateTime = DateTime.Now;
            TimeSpan age = currentDateTime.Subtract(birthday);
            double ageInHours = age.TotalHours;
            Console.WriteLine("My age is {0} hours", ageInHours);
            Console.ReadKey();
        }
    }
}
```

- 14. 计算距离下一个生日还有多少天。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1); // E.g one born on 1st Jan. 1970
            DateTime nextBirthday = new DateTime(DateTime.Today.Year, birthday.Month, birthday.Day);
            // This is my birthday this year. Let us see whether it has passed or not
            TimeSpan timeToNextBirthday = nextBirthday.Subtract(DateTime.Today);
            int numberOfDays = timeToNextBirthday.Days;
            if (numberOfDays < 0)
            {
                nextBirthday = nextBirthday.AddYears(1);
                timeToNextBirthday = nextBirthday.Subtract(DateTime.Today);
                numberOfDays = timeToNextBirthday.Days;
            }
            Console.WriteLine("Number of days to next birthday is {0}", numberOfDays);
            Console.ReadKey();
        }
    }
}
```

- 15. 编写一个程序，判断你的出生日期是在 1985 年 3 月 15 日之前、之后还是当天。
提示：DateTime.Compare

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime birthday = new DateTime(1970, 1, 1, 0, 0, 0); // birthday = 1st Jan. 1970
            DateTime otherDate = new DateTime(1985, 3, 15, 0, 0, 0); // March 15th 1985
            int earlier = DateTime.Compare(birthday, otherDate);
            if (earlier == -1) Console.WriteLine("My birthday is earlier than March 15, 1985");
            else if (earlier == 1) Console.WriteLine("My birthday is later than March 15, 1985");
            else Console.WriteLine("My birthday is actually March 15, 1985");
            Console.ReadKey();
        }
    }
}
```

- 16. 2008 年 2 月有多少天？
提示：静态方法 DateTime.DaysInMonth

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int daysInFeb2008 = DateTime.DaysInMonth(2008, 2);
            Console.WriteLine("The number of days in Feb 2008 = {0} days", daysInFeb2008);
            Console.ReadKey();
        }
    }
}
```

- 17. 编写一个程序，判断 2032 年是否是闰年。如果是，则说明是；否则说明不是闰年。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            bool is2032LeapYear = DateTime.IsLeapYear(2032);
            if (is2032LeapYear == true)
                Console.WriteLine("2032 is indeed a leap year");
            else
                Console.WriteLine("2032 is not a leap year");
            Console.ReadKey();
        }
    }
}
```

- 18. 打印 C# 中可表示的最晚日期。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime maxDateTime = DateTime.MaxValue;
            Console.WriteLine("The maximum date supported is: {0}", maxDateTime);
            Console.ReadKey();
        }
    }
}
```

- 19. 打印 C# 中可表示的最早日期。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime minDateTime = DateTime.MinValue;
            Console.WriteLine("The minimum date supported is: {0}", minDateTime);
            Console.ReadKey();
        }
    }
}
```

- 20. 打印你当前的时区。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            TimeZone myTimeZone = TimeZone.CurrentTimeZone;
            string timeZoneName = myTimeZone.StandardName;
            Console.WriteLine("My current timezone is: {0}", myTimeZone.StandardName);
            Console.ReadKey();
        }
    }
}
```

- 21. 判断你当前是否处于夏令时。
- 解决方案 #1

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime now = DateTime.Now;
            bool inDST = now.IsDaylightSavingTime();
            if (inDST == true) Console.WriteLine("Yes we are currently in DST");
            else Console.WriteLine("We are not in DST");
        }
    }
}
```

- 解决方案 #2

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
```




class Program
{
    static void Main(string[] args)
    {
        TimeZone tz = TimeZone.CurrentTimeZone;
        bool indST = tz.IsDaylightSavingTime(DateTime.Now);
        if (indST == true) Console.WriteLine("Yes we are currently in DST");
        else Console.WriteLine("We are not in DST");
    }
}

22. 你当前所在时区的日光节约时间时区名称是什么？如果你的时区不支持日光节约时间的概念，请打印此事实。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            TimeZone myTimeZone = TimeZone.CurrentTimeZone;
            string DSTName = myTimeZone.DaylightName;
            if (DSTName.Equals("") == false)
                Console.WriteLine("The DST Name of my current timezone = {0}", DSTName);
            else Console.WriteLine("This timezone doesn't have daylight savings time");
            Console.ReadKey();
        }
    }
}
```

### 日期/时间格式化

23. 在迄今为止的练习中使用复合格式化时，你已使用 {<index>} 来打印所需数据。请解释以下复合格式化模板的组成部分。{<index>[,<:-/><fieldwidth>][:formatString]}

{<index>[,<:-/><fieldwidth>][:formatString]}
index 是格式化字符串参数列表中参数的位置。
,<:-/>\<fieldwidth> 是一个可选参数，通过 +/- 指示参数是左对齐(-)还是右对齐（无需符号）。fieldwidth 表示存放该值的字段宽度。
:formatString 是一个可选参数，指示你想要应用于该参数的字段类型特定格式。例如，数字可以显示为货币、十六进制或特定小数位数。另一组示例是日期不同组件可能的不同格式选项。
请注意，格式化模板中的大括号（{ 和 }）不是格式化字符串的一部分，仅用于在此说明中划分复合格式化字符串的不同组件。

24. 我有以下 DateTime 对象：DateTime dt01 = new DateTime(2015, 2, 1, 17, 6, 4, 512)；编写一个程序，输出使用自定义 DateTime 格式说明符可以以所有不同方式写出该对象每个组件的结果。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime dt01 = new DateTime(2015, 2, 1, 17, 6, 4, 512);
            Console.WriteLine("{0:y} {0:yy}", dt01); //year one or 2 digit formats
            Console.WriteLine("{0:yyyyy} {0:yyyyyy}", dt01); //year 4 or 5 digit format
            Console.WriteLine("{0:M} {0:MM}", dt01); //month formats, numerical
            Console.WriteLine("{0:MMM} {0:MMMM}", dt01); //month formats (text)
            Console.WriteLine("{0:d} {0:dd}", dt01); //Day of month
            Console.WriteLine("{0:ddd} {0:dddd}", dt01); //Day of week
            Console.WriteLine("{0:g} {0:gg}", dt01); //period A.D, B.C.
            Console.WriteLine("{0:h} {0:hh}", dt01); //hour in 12 hour formats
            Console.WriteLine("{0:H} {0:HH}", dt01); //hour in 24 hour formats
            Console.WriteLine("{0:m} {0:mm}", dt01); //a.m. p.m formats
            Console.WriteLine("{0:s} {0:ss}", dt01); //minute
            Console.WriteLine("{0:t} {0:tt}", dt01); //seconds
            Console.WriteLine("{0:f} {0:ff} {0:fff} {0:ffff} {0:fffff} {0:ffffff} {0:fffffff}", dt01); //fractions of seconds
            //10ths, 100ths, 1000ths, 10000ths, 100000ths, milliseconds
            Console.WriteLine("{0:z} {0:zz}", dt01); //hours offset from UTC
            Console.WriteLine("{0:zzz}", dt01); //hours & minutes offset from UTC
            Console.ReadKey();
        }
    }
}
```

25. 编写一个程序，以以下格式打印日期 2019年3月1日 凌晨2:15:07。
- 2019/3/1 02:15:07
- 20190301 02:15:07

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
DateTime dt01 = new DateTime(2019, 3, 1, 2, 15, 7);
Console.WriteLine("{0:yyyy/M/d hh:mm:ss}", dt01);
Console.WriteLine("{0:yyyyMMdd hh:mm:ss}", dt01);
Console.ReadKey();
}
}
}
```

26. 我有一个日期：2015年2月1日，时间组件为12小时、30分钟、23.5秒。请使用 C# 提供的所有标准日期/时间格式，输出此完整日期、其日期组件及其时间组件。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
DateTime dt01 = new DateTime(2015, 2, 1, 15, 6, 4, 509);
Console.WriteLine("{0:d}", dt01); // "2/1/2015" ShortDate (locale specific)
Console.WriteLine("{0:D}", dt01); // "Sunday, February 01, 2015" LongDate
Console.WriteLine("{0:f}", dt01); // "Sunday, February 01, 2015 3:06 PM" LongDate+ShortTime
Console.WriteLine("{0:F}", dt01); // "Sunday, February 01, 2015 3:06:04 PM" FullDateTime
Console.WriteLine("{0:g}", dt01); // "2/1/2015 4:06 PM" ShortDate+ShortTime
Console.WriteLine("{0:G}", dt01); // "2/1/2015 4:06:04 PM" ShortDate+LongTime
Console.WriteLine("{0:m}", dt01); // "February 1" MonthDay
Console.WriteLine("{0:y}", dt01); // "February 2015" YearMonth
Console.WriteLine("{0:r}", dt01); // "Sun, 01 Feb 2015 15:06:04 GMT" RFC1123 date/time
Console.WriteLine("{0:s}", dt01); // "2015-02-01T15:06:04" SortableDateTime
Console.WriteLine("{0:u}", dt01); // "2015-02-01 15:06:04Z" UniversalSortableDateTime
Console.WriteLine("{0:t}", dt01); // "3:06 PM" ShortTime
Console.WriteLine("{0:T}", dt01); // "3:06:04 PM" LongTime
}
}
}
```

**27.** 编写通用代码，以以下格式打印日期：`<date><suffix> <month>; <year>`
例如，将 2019年3月1日 21:50:07 显示为：
星期五 2019年3月1日
提示：没有内置方法可提供日期后缀，因此你必须编写自己的代码来实现。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DateTime dt01 = new DateTime(2019, 3, 1, 2, 15, 7);
            int iDay = dt01.Day;
            string suffix;
            switch (iDay)
            {
                case 1:
                case 21:
                case 31:
                    suffix = "st";
                    break;
                case 2:
                case 22:
                    suffix = "nd";
                    break;
                case 3:
                case 23:
                    suffix = "rd";
                    break;
                default:
                    suffix = "th";
                    break;
            }
            Console.WriteLine("{0:dddd} {1}{2} {0:MMMM}, {0:yyyy}",
                dt01, dt01.Day, suffix);
            Console.ReadKey();
        }
    }
}
```

**28.** 以以下格式写出上一题的日期：2019年3月1日凌晨2:15。
以下是相关代码片段：
`DateTime dt01 = new DateTime(2019, 3, 1, 2, 15, 0);`
`string sAMOrPM = String.Format("{0:tt}", dt01);`
`sAMOrPM = sAMOrPM.ToLower();`
`// Add suffix code from preceding solution here`
`// WriteLine("{0:hh}:{0:mm}{1} on the {2}{3} of {0:MMMM}, {0:yyyy}", dt01, sAMOrPM,`
`    dt01.Day, suffix);`

**注意：** 内置直接日期格式输出数据的方式取决于你正在使用的“区域性”。如果你想显示特定区域性的日期，可以更改程序正在使用的区域性，或者在打印日期时指定所需的区域性。

29. 编写一个程序，执行以下操作：
- 获取当前时间
- 休眠10秒
- 记录时间
- 打印第一次时间读数与第二次时间读数之间的差值

提示：DateTime, Thread.Sleep

```csharp
using System;
using System.Threading;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Testing waiting in a program");
            Console.WriteLine("Will sleep for 10secs (10000msecs)");
            DateTime dtA = DateTime.Now;
            Thread.Sleep(10000);
            DateTime dtB = DateTime.Now;
            Console.WriteLine("Done. Elapsed Time={0}",
                dtB.Subtract(dtA));
            Console.ReadKey();
        }
    }
}
```

30. 使用 Stopwatch 类而不是 DateTime 类重写上一题的解决方案。

```csharp
using System;
using System.Threading; // For Thread.Sleep
using System.Diagnostics; // For Stopwatch

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Stopwatch swatch01 = new Stopwatch();
            swatch01.Reset();
            Console.WriteLine("Sleeping for 10secs (10000 milliseconds)");
            swatch01.Start();
            Thread.Sleep(10000);
            swatch01.Stop();
            Console.WriteLine("Done. Elapsed Time={0}", swatch01.Elapsed);
            Console.ReadKey();
        }
    }
}
```

E1 编写一个程序，计算并打印你的年龄（以年、月、日为单位）（例如，“35岁11个月3天”）。





## 第 13 章. 集合（简介）

集合是内置类，用于表示列表、栈、队列和字典等众所周知的数据结构。

本章的练习主要涉及 List、Dictionary 和 SortedDictionary 类。

| | | |
|---|---|---|
| 1. | 在以下场景中，(1) 栈、(2) 队列或 (3) 列表哪个最合适：a) 你把 5 本书叠放在一个盒子里 b) 人们在单一结账柜台排队付杂货费 c) 书架上的书 | a) 栈。原因是栈是后进先出结构，显然，你最后放入盒子的书是第一个拿出来的。<br>b) 队列。队列通常是先进先出结构，队列中的第一个人通常是下一个被服务的人。<br>c) 列表。书架上没有特定的取书或放书顺序。 |
| 2. | 判断题：List 是一种内置数据结构，可用于不同类型的数据。 | 正确<br>List 类是 collection 类的子类，具有泛型支持，也就是说，它可以处理你希望放入列表中的任何类型的元素（字符串、数字、用户定义的对象和结构）。 |
| 3. | C# 中泛型的概念是什么？<br>C# 中泛型的概念是在 C# 中创建可应用于任何类型的类的手段。例如，C# 中的 List 类可以是 int 的 List、string 的 List 或我们想要的任何类型的 List。<br>在谈论 List 类时，因为它可以处理任何数据类型，所以它被说成/写成 List<T>，占位符 T 被当前 List 实例所处理的任何特定类型替换。占位符 T 被称为“泛型类型参数”。 | |
| 4. | 解释以下声明的含义：List<int> firstlist = new List<int>(); | 我们告诉编译器，我们想要实例化一个将包含 int 类型对象的 List 对象。<br>如前一题答案所述，List 类是一个支持使用泛型类型参数的类，该参数允许用户指定每个给定 List 实例应包含什么类型。 |
| 5. | 实例化一个名为 stringlist01 的 List<string> 变量。 | List<string> stringlist01 = new List<string>(); |
| 6. | 实例化一个名为 charlist01 的 List<char> 变量。 | List<char> charlist01 = new List<char>(); |
| 7. | 实例化一个名为 objlist01 的 List<object> 变量。 | List<object> objlist01 = new List<object>(); |
| 8. | 编写一个程序来实例化一个 List<int> 变量。使用 List<T>.Add 方法将值 10、20、30 和 40 放入其中。 | using System;<br>using System.Collections.Generic;<br>namespace PracticeYourCSharp<br>{<br>class Program<br>{<br>static void Main(string[] args)<br>{<br>List<int> intList01 = new List<int>();<br>intList01.Add(10);<br>intList01.Add(20);<br>intList01.Add(30);<br>intList01.Add(40);<br>Console.ReadKey();<br>}<br>}<br>} |

### 9. 重写前一题的解决方案，这次同时实例化和初始化 List<int>。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<int> intList01 = new List<int>(){10, 20, 30, 40};
            Console.ReadKey();
        }
    }
}
```

### 10. 编写一个程序来实例化一个 List<string> 并将以下单词列表放入其中：
Mary
had
a
little
lamb
lamb
little
lamb
lamb
little
lamb

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            stringList01.Add("Mary"); stringList01.Add("had");
            stringList01.Add("a"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("lamb");
            stringList01.Add("little"); stringList01.Add("lamb");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb");
            Console.ReadKey();
        }
    }
}
```

### 11. 扩展前一题的解决方案，以确定并打印出 List<string> 中有多少个元素。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            stringList01.Add("Mary"); stringList01.Add("had");
            stringList01.Add("a"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("lamb");
            stringList01.Add("little"); stringList01.Add("lamb");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb");
            stringList01.Add("lamb");
            int listLength = stringList01.Count;
            Console.WriteLine("There are {0} items in the list",
            listLength);
            Console.ReadKey();
        }
    }
}
```

### 12. 打印前一题解决方案中 List<string> 的第 4 个元素。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            stringList01.Add("Mary"); stringList01.Add("had");
            stringList01.Add("a"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb"); stringList01.Add("little");
            stringList01.Add("lamb");
            Console.WriteLine("The 4th item is: {0}", stringList01[3]);
            Console.ReadKey();
        }
    }
}
```

### 13. 前一题中 List<string> 的当前容量是多少？将其打印到控制台。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            stringList01.Add("Mary "); stringList01.Add("had ");
            stringList01.Add("a "); stringList01.Add("little ");
            stringList01.Add("lamb "); stringList01.Add("little ");
            stringList01.Add("lamb "); stringList01.Add("little ");
            stringList01.Add("lamb ");
            int listCapacity = stringList01.Capacity; //Capacity is a property of a List<T>
            Console.WriteLine("The list capacity is {0}", listCapacity);
            Console.ReadKey();
        }
    }
}
```

注意：从本题我们可以观察到，List<T> 被分配了一个默认容量。当你添加足够多的项目以超过列表的容量时，列表的容量将自动增加。

### 14. 打印上一题中 List<string> 的元素。

将以下代码添加到上一题中：
`for (int i = 0; i < stringList01.Count; i++)`

### 15. 将第 10 题中 List<string> 的内容复制到名为 stringArray01 的字符串数组中，并打印数组，格式为“Array item <=> = <value>”
提示：使用 .List.CopyTo 方法

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            int listlength;
            stringList01.Add("Mary"); stringList01.Add("a"); stringList01.Add("Mary");
            stringList01.Add("little"); stringList01.Add("lamb"); stringList01.Add("little ");
            stringList01.Add("lamb"); stringList01.Add("little"); stringList01.Add("lamb");
            listlength = stringList01.Count;
            // Now create the string array
            string[] stringArray01 = new string[listlength];
            // See the length given to the string array; we've matched the lengths
            // of the list & the array;
            // Now copy the list over to the array
            stringList01.CopyTo(stringArray01);
            for (int i = 0; i < stringArray01.Length; i++)
            Console.WriteLine("Array item {0} = {1}", i, stringList01[i]);
            Console.ReadKey();
        }
    }
}
```

### 16. 准备一个 List<string>，其各个条目为短语 "Mary had a little lamb" 中的各个单词。
现在使用 List<T> 方法，修改此 List<string> 以执行以下操作：
1. 将单词 didn't 放在单词 Mary 之后
2. 将单词 had 改为单词 have
最终结果应为：Mary didn't have a little lamb.
打印出列表。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>(){ "Mary","had","a","little","lamb"};
            // Now put the word didn't after Mary
            stringList01.Insert(1, "didn't");
            // Pushes everything below it down
            stringList01.RemoveAt(2); // We've removed the "had" now
            stringList01.Insert(2, "have");
            // Now print out its value to the console the list
            foreach (string item in stringList01)
            Console.WriteLine("{0} ", item);
            Console.ReadKey();
        }
    }
}
```

### 17. 准备一个 List<string>，其

```csharp
using System;




各个条目是短语 'Mary had a little lamb' 中的单个单词。使用 List 类的 Sort 方法对 List<string> 进行排序，并按顺序打印排序列表中的每个元素。

```
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            List<string> stringList01 = new List<string>();
            stringList01.Add("Mary"); stringList01.Add("had");
            stringList01.Add("a"); stringList01.Add("little");
            stringList01.Add("lamb");
            stringList01.Sort();
            // Now print out the list
            foreach (string item in stringList01)
                Console.WriteLine("{0} ", item);
            Console.ReadKey();
        }
    }
}
```

- 18. 如前所述，List<T> 可用于支持任何类型的数据。那么 List 类如何知道如何对其可能分配的不同类型的数据进行排序呢？因为排序是 List 中项的类型（int、string、用户定义类型等）的函数。List<T> 类能够对其支持的不同类型进行排序（这涉及了解其包含的项的相对顺序），是因为相关类型已“实现”接口 IComparable。接口概念的介绍将在本书后面部分进行。

### 19. Dictionary

大洲列表及其面积（以平方千米为单位，采用指数形式表示）如下：(欧洲, 1.018x10^6)、(北美洲, 2.449 x10^6)、(非洲, 3.037 x10^6)、(亚洲, 4.382 x10^6)、(澳大利亚, 9.0085 x10^6)、(南美洲, 1.7840 x10^6) 和 (南极洲, 1.372 x10^6)。编写一个程序，首先创建一个名为 continents 的 Dictionary 类对象，然后将每对数据（以大洲名称为键）放入该对象中。插入这些数据后，使用 foreach 循环打印出 Dictionary 对象中每个大洲的名称及其大小。

```
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Dictionary<string, double> continents = new Dictionary<string, double>();
            continents["Europe"] = 1.018E6;
            continents["North America"] = 2.449E8;
            continents["Africa"] = 3.037E6;
            continents["Asia"] = 4.382E8;
            continents["Australia"] = 9.0085E7;
            continents["South America"] = 1.7840E8;
            continents["Antarctica"] = 1.372E6;
            foreach (KeyValuePair<string, double> x in continents)
                Console.WriteLine("{0}: {1} million square km.", x.Key, x.Value);
        }
    }
}
```

- 20. [6.0] 重写上一题的解决方案，但这次在实例化时初始化 Dictionary 对象。此外，在 foreach 循环中重写输出行以使用字符串插值。还要使用 using static 以避免在代码中编写 Console.WriteLine。

```
using System;
using static System.Console;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Dictionary<string, double> continents = new Dictionary<string, double>()
            {
                {"Europe", 1.018E8 },
                {"North America", 2.449E8 },
                {"Africa", 3.037E8 },
                {"Antarctica", 1.372E8 },
                {"Asia", 4.382E8 },
                {"Australia", 9.008E7 },
                {"South America", 1.78408E8 }
            };
            foreach (KeyValuePair<string, double> x in continents)
            {
                WriteLine($"{x.Key}: {x.Value} million square km.");
            }
        }
    }
}
```

- 21. 通过添加一个名为 scotlands 的 SortedDictionary 对象来扩展上述第 19 题的解决方案，该对象应使用先前定义的 Dictionary 对象直接初始化。打印 SortedDictionary 对象的内容，以确认输出确实已按其键排序。

将以下代码添加到问题中的解决方案：

```
SortedDictionary<string, double> scotlands = new SortedDictionary<string, double>(continents);
foreach (KeyValuePair<string, double> x in scotlands)
{
    Console.WriteLine("{0}: {1} million square km.", x.Key, x.Value);
}
```

- 22. 编写一个程序，使用 SortedDictionary 按大小升序打印大洲。（提示：使用大洲的大小作为键。）

```
using System;
using static System.Console;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            SortedDictionary<double, string> continentsBySize = new SortedDictionary<double, string>();
            continentsBySize[1.018E8] = "Europe";
            continentsBySize[2.449E8] = "North America";
            continentsBySize[3.037E8] = "Africa";
            continentsBySize[4.382E8] = "Asia";
            continentsBySize[9.008E7] = "Australia";
            continentsBySize[1.78408E8] = "South America";
            continentsBySize[1.372E8] = "Antarctica";
            foreach (KeyValuePair<double, string> x in continentsBySize)
            {
                Console.WriteLine("{0,-14}: {1,12} million square km.", x.Value, x.Key);
            }
        }
    }
}
```

- 23. 给定以下行：“Mary had a little lamb little lamb little lamb Mary had a little lamb that was as white as snow”，使用 Dictionary 类的对象执行以下操作：
  - 1. 统计每个单词出现的次数。
  - 2. 给出 Dictionary 对象中单词的总数。
  - 3. 打印出每个单独单词出现的次数。
提示：使用 String.Split 方法拆分字符串，然后使用 Dictionary<string, int> 进行计数。您需要 KeyValuePair<string,int> 从 Dictionary 中提取值以进行计数。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sRhyme = "Mary had a little lamb little lamb little lamb Mary had a little lamb that was as white as snow";
            string[] rhymeArray = sRhyme.Split(' '); // Splits at the spaces
            Dictionary<string, int> rhymeDictionary = new Dictionary<string, int>();

            bool isFound = false;
            int iWordCount;

            for (int count = 0; count < rhymeArray.Length; count++)
            {
                isFound = rhymeDictionary.ContainsKey(rhymeArray[count]);
                if (isFound == true)
                {
                    // Means its already in there, so just increment its count
                    iWordCount = rhymeDictionary[rhymeArray[count]];
                    iWordCount++; // increment it, then we will put it back
                    rhymeDictionary[rhymeArray[count]] = iWordCount;
                }
                else
                {
                    // It is a new word. Put it in the dictionary and assign it a count of 1.
                    rhymeDictionary.Add(rhymeArray[count], 1);
                }
            }

            // Alright, now lets print out the words, along with their frequency
            Console.WriteLine("The number of elements in the dictionary = {0}", rhymeDictionary.Count);
            for (int count = 0; count < rhymeDictionary.Count; count++)
            {
                KeyValuePair<string, int> item = rhymeDictionary.ElementAt(count);
                Console.WriteLine("word={0}, frequency={1}", item.Key, item.Value);
            }
            Console.ReadKey();
        }
    }
}
```

| E1 | 编写一个程序，从用户处请求一个字符串。然后，程序应使用字典确定字符串中每个唯一字符的频率。应按字母顺序打印出唯一字符及其各自的频率。将此代码放入一个无限循环中，该循环向用户请求连续的字符串（如上所述对其进行评估），直到用户键入 CTRL-C 序列以结束程序。 |
|---|---|
| E2 | 修改第 22 题中的程序，按大小降序打印大洲。 |
| E3 | 鼓励读者研究如何打印 C# 类 DataTable，以观察内置多列数据结构的功能。 |



## 第 14 章. 计算机环境与计算机信息

本章提供了一系列练习，帮助你练习并提升使用内置 C# 方法获取计算机信息的知识。本章包含的练习主题包括确定桌面目录位置、处理器数量、驱动器信息、操作系统版本、计算机名称、系统运行时间及其他相关主题。

本章使用的关键类包括 Environment 和 DriveInfo。

| 1. | 编写一个程序，获取并打印桌面目录的位置。提示：Environment.GetFolderPath(Environment.SpecialFolder.Desktop) using System; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { string myDesktop = Environment.GetFolderPath(Environment.SpecialFolder.Desktop); Console.WriteLine(myDesktop); Console.ReadKey(); } } } |
|---|---|
| 2. | 编写一个程序，确定并打印以下内容：1. 此计算机中的驱动器总数 2. 此计算机中所有驱动器的列表 提示：DriveInfo.GetDrives using System; using System.IO; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { DriveInfo[] drivelist = DriveInfo.GetDrives(); int numberOfDrives = drivelist.Length; int index = numberOfDrives; Console.WriteLine("The number of drives in this computer = {0}", numberOfDrives); while (index > 0) { index--; // We are using this variable as the array index to go through the list. Console.WriteLine("Drive name: {0}", drivelist[index].Name); Console.ReadKey(); } } } |
| 3. | 编写一个程序，打印此计算机上驱动器的以下信息：1. 驱动器名称 |

- 2. 卷标
- 3. 总驱动器大小
- 4. 可用空闲空间
- 5. 驱动器格式
- 6. 驱动器类型
- 7. 驱动器的根目录

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            DriveInfo[] drivelist = DriveInfo.GetDrives();
            int numberOfDrives = drivelist.Length;
            int index = numberOfDrives;
            Console.WriteLine("The number of drives in this computer is={0}\n", numberOfDrives);
            if (index > 0)
            {
                while (index > 0)
                {
                    index--;
                    Console.WriteLine("Drive name : {0}", drivelist[index].Name);
                    if (drivelist[index].IsReady)
                    {
                        Console.WriteLine("\tVolume Label : {0}", drivelist[index].VolumeLabel);
                        Console.WriteLine("\tTotal Drive Size (bytes) : {0}", drivelist[index].TotalSize);
                        Console.WriteLine("\tTotal Free Space (bytes) : {0}", drivelist[index].TotalFreeSpace);
                        Console.WriteLine("\tAvail. Free Space to current user: {0}", drivelist[index].AvailableFreeSpace);
                        Console.WriteLine("\tDrive Format : {0}", drivelist[index].DriveFormat);
                        Console.WriteLine("\tDrive Type : {0}", drivelist[index].DriveType);
                        Console.WriteLine("\tRoot Directory : {0}", drivelist[index].RootDirectory);
                    }
                    else
                        Console.WriteLine("The drive is not ready for reading of its data");
                }
            }
            else
                Console.WriteLine("There are no drives in this computer");
            Console.ReadKey();
        }
    }
}
```

| 4. 将 USB 闪存盘（拇指驱动器）插入计算机，并再次运行上一题的解决方案。USB 闪存盘显示的驱动器类型是什么？ | Removable |
|---|---|

### Environment 类

| 5. 打印当前运行的 .NET CLR 的主版本号、次版本号、生成号和修订号的字符串。 using System; | |
|---|---|

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string version = Environment.Version.ToString();
            Console.WriteLine("The .NET version is {0}", version);
            Console.ReadKey();
        }
    }
}
```

6. 编写一个程序，打印当前运行程序的命令行。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string commandLine = Environment.CommandLine;
            Console.WriteLine("The command line is\n: {0}", commandLine);
            Console.ReadKey();
        }
    }
}
```

7. 编写一个程序，打印当前运行程序的命令行参数。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] commandlineArgs = Environment.GetCommandLineArgs();
            if (commandlineArgs.Length > 0)
            {
                foreach (string s in commandlineArgs)
                {
                    Console.Write("{0} ", s);
                }
                Console.WriteLine("\n");
            }
            else
            {
                Console.WriteLine("There are no command line arguments for this process");
            }
            Console.ReadKey();
        }
    }
}
```

8. 编写一个程序，确定并打印此计算机上运行的操作系统版本。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("The OS version is {0}", Environment.OSVersion);
        }
    }
}
```

| 9. 确定并打印是否在 64 位 Windows 上运行。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            if (Environment.Is64BitOperatingSystem)<br>                Console.WriteLine("The OS version is 64-bit");<br>            else<br>                Console.WriteLine("The OS version is not 64-bit");<br>            Console.ReadKey();<br>        }<br>    }<br>} |
|---|---|
| 10. 确定并打印你正在使用的计算机名称。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string computerName = Environment.MachineName;<br>            Console.WriteLine("The computer name is: {0}", computerName);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 11. 获取并以秒为单位打印系统运行时间。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            long uptime = Environment.TickCount; // This is in milliseconds<br>            Console.WriteLine("Uptime (in seconds): {0}", uptime / 1000);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 12. 编写一个程序，打印你登录计算机时使用的用户名。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string userName = Environment.UserName;<br>            Console.WriteLine("The user name is: {0}", userName); |

13. 编写一个程序，确定并打印此计算机有多少个处理器。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int iProcessorCount = Environment.ProcessorCount;
            Console.WriteLine("# Processors ={0}", iProcessorCount);
            Console.ReadKey();
        }
    }
}
```

14. 识别并打印此计算机上所有逻辑驱动器的列表。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] logicalDrivelist = Environment.GetLogicalDrives();
            Console.WriteLine("The number of logical drives on this computer={0}", logicalDrivelist.Length);
            if (logicalDrivelist.Length > 0)
            {
                Console.WriteLine("And their names are:");
                for (int j = 0; j < logicalDrivelist.Length; j++)
                Console.WriteLine("logical drive[{0}] = {1}", j, logicalDrivelist[j]);
            }
            Console.ReadKey();
        }
    }
}
```

- E1 编写一个程序，以天、小时、分钟和秒确定系统运行时间。





## 第 15 章。文件系统 I：路径与目录处理

能够访问和操作文件及其关联目录是任何计算机语言中的关键技能。本章是众多章节中的第一个，旨在确保你熟练掌握计算机文件系统。本章中的练习包括目录路径处理，以及目录的创建和操作（移动、重命名、删除等）。

建议读者在本章及后续章节中仔细编写解决方案，因为编写不当的文件处理代码可能导致发生异常。我们将在本书后面介绍异常的概念。

本章使用的关键类是 Directory 类和 Environment 类。

| Content |
|---|
| 1. 编写一个程序，获取并打印当前工作目录的路径。<br>你可以使用以下两种方式之一来检索包含当前工作目录位置的字符串：<br>Directory.GetCurrentDirectory()<br>或<br>Environment.CurrentDirectory;<br>请参见下面解决方案中两者的用法。<br>using System;<br>using System.IO;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string dir01 = Directory.GetCurrentDirectory();<br>            string dir02 = Environment.CurrentDirectory;<br>            Console.WriteLine(dir01);<br>            Console.WriteLine(dir02);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 2. 编写一个程序，将桌面的目录路径打印到控制台。<br>using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string myDesktop = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);<br>            Console.WriteLine(myDesktop);<br>            Console.ReadKey();<br>        }<br>    }<br>} |

- 3. 将当前工作目录的路径设置为桌面。之后，打印当前工作目录的路径以确认它确实已被修改。

  提示：Environment.CurrentDirectory

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

              // Now print out its value to the console just to confirm...
              string dir02 = Environment.CurrentDirectory;
              Console.WriteLine("the current directory is {0}", dir02);
          }
      }
  }
  ```

- 4. 编写一个程序，判断桌面上是否存在名为 Dir_A 的目录，并将结果告知用户。

  提示：Directory.Exists()

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_A";
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist)
                  Console.WriteLine("Yes, the directory exists on the desktop!");
              else
                  Console.WriteLine("No, the directory does not exist on the desktop");
              Console.ReadKey();
          }
      }
  }
  ```

- 5. 在桌面上创建以下每个目录：Dir_A、Dir_B、Dir_C、Dir_D 和 Dir_E，首先确认它们不存在。

  提示：Directory.CreateDirectory()

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string[] sDirNames = new string[] { "Dir_A", "Dir_B", "Dir_C", "Dir_D", "Dir_E" };
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

              foreach (string s in sDirNames)
              {
                  DoesExist = Directory.Exists(s);
                  if (DoesExist == false)
                  {
                      Directory.CreateDirectory(s);
                      Console.WriteLine("Directory {0} has been created in {1}", s,
                          Environment.CurrentDirectory);
                  }
                  else
                      Console.WriteLine("The directory {0} already exists in {1}", s,
                          Environment.CurrentDirectory);
                  Console.ReadKey();
              }
          }
      }
  }
  ```

- 6. 编写一个程序，在先前创建的 Dir_A 中创建子目录 Dir_A_1、Dir_A_2、Dir_A_3、Dir_A_4 和 Dir_A_5。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string[] sDirNames = new string[] {"Dir_A_1", "Dir_A_2", "Dir_A_3", "Dir_A_4", "Dir_A_5"};
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              Directory.SetCurrentDirectory("Dir_A"); // So we move to the proper directory.
   
              //Now create the sub-directories therein
              foreach (string s in sDirNames)
              {
                  DoesExist = Directory.Exists(s);
                  if (DoesExist == false)
                  {
                      Directory.CreateDirectory(s);
                      Console.WriteLine("Directory {0} has been created", s);
                  }
                  else
                      Console.WriteLine("The directory {0} already exists", s);
                  Console.ReadKey();
              }
          }
      }
  }
  ```

- 7. 删除刚创建的空子目录 Dir_A_4。

  提示：Directory.Delete()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_A_4";
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              Directory.SetCurrentDirectory("Dir_A"); // So we move to the proper directory.
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist == true)
              {
                  Directory.Delete(sDirName);
                  Console.WriteLine("Directory {0} has been deleted", sDirName);
              }
              else
                  Console.WriteLine("The directory {0} was not existent", sDirName);
              Console.ReadKey();
          }
      }
  }
  ```

  注意：使用 Windows 资源管理器查看目录 Dir_A，确认相关子目录确实已被删除。

- 8. 编写一个程序，删除在桌面上创建的目录 Dir_E。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_E";
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist == true)
              {
                  Directory.Delete(sDirName);
                  Console.WriteLine("Directory {0} has been deleted", sDirName);
              }
              else
                  Console.WriteLine("The directory {0} was not existent", sDirName);
              Console.ReadKey();
          }
      }
  }
  ```

- 9. 打印桌面上所有目录的名称。

  提示：Directory.GetDirectories()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              string[] sDirNames;
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              sDirNames = Directory.GetDirectories(Environment.CurrentDirectory);
              if (sDirNames.Length == 0)
              {
                  Console.WriteLine("There are no directories on the desktop");
              }
              else
              {
                  Console.WriteLine("Here is the list of directories:");
                  foreach (string s in sDirNames)
                  {
                      Console.WriteLine("\t{0}", s);
                  }
              }
              Console.ReadKey();
          }
      }
  }
  ```

- 10. 打印桌面上所有文件的名称。

  提示：Directory.GetFiles()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              string[] sDirNames;
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              sDirNames = Directory.GetFiles(Environment.CurrentDirectory);
              if (sDirNames.Length == 0)
                  Console.WriteLine("There are no files on the desktop");
              else
              {
                  Console.WriteLine("Here is the list of files:");
                  foreach (string s in sDirNames)
                  {
                      Console.WriteLine("\t{0}", s);
                  }
              }
              Console.ReadKey();
          }
      }
  }
  ```

- 11. 列出桌面上所有扩展名为 .doc 的文件名。

  注意：这段代码运行可能需要一段时间，因为其运行时间取决于桌面上的子目录数量。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {



```csharp
static void Main(string[] args)
{
    string[] sDirNames;
    Environment.CurrentDirectory =
    Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
    sDirNames = Directory.GetFiles(Environment.CurrentDirectory, "*.doc");
    if (sDirNames.Length == 0)
    Console.WriteLine("There are no files on the desktop");
    else
    {
    Console.WriteLine("Here is the list of files:");
    foreach (string s in sDirNames)
    {
    Console.WriteLine("\t{0}", s);
    }
    }
    Console.ReadKey();
}
}
```

### 12. 打印桌面及其子文件夹中（所有子文件夹，即递归地）所有扩展名为 .doc 的文件的名称。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sDirNames;
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            sDirNames = Directory.GetFiles(Environment.CurrentDirectory, "*.doc",
            SearchOption.AllDirectories);
            if (sDirNames.Length == 0)
            Console.WriteLine("There are no files on the desktop");
            else
            {
            Console.WriteLine("Here is the list of files:");
            foreach (string s in sDirNames)
            {
            Console.WriteLine("\t{0}", s);
            }
            }
            Console.ReadKey();
        }
    }
}
```

### 13. 分别以本地时间和 UTC 打印较早创建的目录 Dir_A 的创建时间。提示：Directory.GetCreationTime()

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sDirName = "Dir_A";
            DateTime creationDateTime;
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            creationDateTime = Directory.GetCreationTime(sDirName);
            Console.WriteLine("The directory {0} was created on {1}",
            sDirName, creationDateTime.ToString("MMMM dd d HH:mm yyyy"));
        }
    }
}
```

### 14. 编写一个程序，将目录 Dir_A 的创建时间修改为 2000 年 1 月 1 日 00:00:00。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sDirName = "Dir_A";
            DateTime newCreationDateTime = new DateTime(2000, 1, 1, 0, 0, 0);
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            Directory.SetCreationTime(sDirName, newCreationDateTime);
        }
    }
}
```

注意：您可以通过在 Windows 资源管理器中手动检查文件的属性来确认此日期更改。

### 15. 分别以本地时间和 UTC 打印目录 Dir_A 上次被访问的时间。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string sDirName = "Dir_A";
            DateTime creationDateTime, lastAccessDateTime, lastAccessDateTimeUTC;
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            lastAccessDateTime = Directory.GetLastAccessTime(sDirName);
            lastAccessDateTimeUTC = Directory.GetLastAccessTimeUtc(sDirName);
            Console.WriteLine("The directory {0} was last accessed at\n{t}\nand\n{t1} UTC",
            lastAccessDateTime.ToString("MMMM dd d HH:mm yyyy"),
            lastAccessDateTimeUTC.ToString("MMMM dd d HH:mm yyyy"));
        }
    }
}
```

### 16. 编写一个程序，将先前创建的子目录 Dir_A_5 移动到桌面。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dir = "Dir_A_5";
            string parentDir = "Dir_A";
            string fullOrigin, fullTarget;
            string separator = Path.DirectorySeparatorChar.ToString(); // Note this.
            fullOrigin = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
            + separator + parentDir + separator + dir;
            fullTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
            + separator + dir;
            Directory.Move(fullOrigin, fullTarget);
        }
    }
}
```

### 17. 编写一个程序，将桌面上的 Dir_A_5 重命名为 Dir_E。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Environment.CurrentDirectory =
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            if (Directory.Exists("Dir_E"))
            Console.WriteLine("The directory already exists");
            else
            {
            Directory.Move("Dir_A_5", "Dir_E");
            Console.WriteLine("The directory name has now been changed");
            }
        }
    }
}
```

## 第 16 章 文件系统 II：文件处理

如前一章引言所述，文件处理的概念是任何编程语言的核心概念。文件处理是指创建、定位、重命名、删除、复制/复制、读取、写入、压缩、解压缩文件及相关活动的概念。

本章介绍了涵盖这些概念的练习。

本章主要使用的类是 File、FileInfo 和 ZipFile 类。

注意：涵盖较低级别和更精确的文件读写的练习在第 33 至 35 章中介绍。

使用记事本在桌面上创建一个文本文件，并输入您选择的任何文本。将文件命名为 sample01（它将被分配实际名称 sample01.txt）。请记下创建时间。

### 1. 编写一个程序，确定名为 sample01.txt 的文件是否存在于桌面上。如果存在，确定它是否为只读文件。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            // First get the full path/filename of the file in question
            // fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            if (File.Exists(fullFileName) == false)
            {
                Console.WriteLine("File {0} does not exist on the Desktop. Exiting...\n", fileName);
                Console.ReadKey();
                return;
            }
            Console.WriteLine("File {0} exists on the Desktop", fileName);
            FileInfo fio1 = new FileInfo(fullFileName);
            if (fio1.IsReadOnly)
                Console.WriteLine("It {0} is read-only", fileName);
            else
                Console.WriteLine("It {0} is NOT read-only", fileName);
            Console.ReadKey();
        }
    }
}
```

注意：要进一步测试此代码，您可以通过 Windows 界面将文件 sample01.txt 的权限设置为只读，然后重新运行代码。

### 2. 确定并打印文件 sample01.txt 的扩展名。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            Console.WriteLine(fullFileName);
            if (File.Exists(fullFileName) == false)
            {
                Console.WriteLine("The file does not exist. Exiting...\n");
                Console.ReadKey();
                return;
            }
            FileInfo fio1 = new FileInfo(fullFileName);
            Console.WriteLine("The extension of the file is: {0}", fio1.Extension);
            Console.ReadKey();
        }
    }
}
```

### 3. 确定并打印文件 sample01.txt 的创建时间。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            DateTime creationDateTime;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            creationDateTime = File.GetCreationTime(fullFileName);
            Console.WriteLine("The file {0} was created on {1:ddd MMM dd HH:mm yyyy}", fileName,
            creationDateTime);
            Console.ReadKey();
        }
    }
}
```

### 4. 确定并打印文件 sample01.txt 上次被访问的时间。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            DateTime accessDateTime;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            accessDateTime = File.GetLastAccessTime(fullFileName);
        }
    }
}
```


Console.WriteLine("The file {0} was last accessed on {1:ddd MMM dd HH:mm yyyy}",
fileName, accessDateTime);
Console.ReadKey();
}
}
}

注意：方法 File.GetLastAccessTime 有时会返回不准确的时间。

### 5. 将文件 sample01.txt 的创建时间设置为 2000 年 1 月 1 日。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            FileInfo fi01 = new FileInfo(fullFileName);
            DateTime newCreationDateTime = new DateTime(2000, 1, 0, 0, 0, 0);
            fi01.CreationTime = newCreationDateTime;
            Console.ReadKey();
        }
    }
}
```

注意：要确认创建时间的修改，请使用 Windows 资源管理器检查文件的属性。

### 6. 打印 sample01.txt 的完整名称（路径和文件名）。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            Console.WriteLine("The full file name is {0}", fullFileName);
            Console.ReadKey();
        }
    }
}
```

### 7. 确定并打印文件 sample01.txt 的大小。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string fullFileName;
            fullFileName = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            FileInfo fi01 = new FileInfo(fullFileName);
            double fileSize = fi01.Length;
            Console.WriteLine("The size of {0} = {1} bytes", fullFileName, fileSize);
            Console.ReadKey();
        }
    }
}
```

- 8. 编写一个程序，将文本文件 `sample01.txt` 复制到 `Desktop` 上名为 `sample02.txt` 的新文件，在尝试复制之前确保目标文件不存在。如果已存在，则退出程序。
- 提示：`File.Exists`, `File.Copy`

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName01 = "sample01.txt";
            string fileName02 = "sample02.txt";
            string sTarget, sNewTarget;
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName01;
            sNewTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName02;
            if (File.Exists(sNewTarget))
            {
                Console.WriteLine("{0} already exists...quitting", fileName02);
                Console.ReadKey();
                return;
            }
            File.Copy(sTarget, sNewTarget);
            Console.WriteLine("file copied");
            Console.ReadKey();
        }
    }
}
```

- 9. 将以下文本追加到已存在的文件 `sample01.txt` 的内容中：“Mary did have a little lamb!”。
- 将其放在文件的新行中。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample01.txt";
            string sAddition = "\r\nMary did have a little lamb!";
            string sTarget;
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName;
            if (File.Exists(sTarget) == false)
            {
                Console.WriteLine("The target file {0} does not exist on the desktop...exiting", fileName);
                return;
            }
            File.AppendAllText(sTarget, sAddition);
            Console.WriteLine("Appending done. Have a look at the file");
            Console.ReadKey();
        }
    }
}
```

注意：打开文件 sample01.txt 并确认额外文本确实已追加到文件中。

- 10. 强制将 sample01.txt 复制到已存在的文件 sample02.txt

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName01 = "sample01.txt";
            string fileName02 = "sample02.txt";
            string sTarget, sNewTarget;
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName01;
            sNewTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName02;
            File.Copy(sTarget, sNewTarget, true); // Force the copy by the parameter "true"
            Console.WriteLine("file copied");
            Console.ReadKey();
        }
    }
}
```

- M 在桌面上手动创建名为 X_1 的目录。

- 11. 编写一个程序，将文件 sample01.txt 移动到新创建的目录 X_1 中。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName01 = "sample01.txt";
            string sSource, sTarget;
            string sTargetDirectory = "X_1";
            sSource = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName01;
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + sTargetDirectory +
            Path.DirectorySeparatorChar + fileName01;
            File.Move(sSource, sTarget);
            Console.WriteLine("file moved");
            Console.ReadKey();
        }
    }
}
```

### 12. 编写一个程序，删除桌面上的文件 sample02.txt。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName01 = "sample02.txt";
            string sTarget;
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + fileName01;
            File.Delete(sTarget);
            Console.WriteLine("file {0} has been deleted", sTarget);
            Console.ReadKey();
        }
    }
}
```

### M. 在桌面上手动创建一个名为 ToZip 的目录，并将几个你选择的文件放入其中。

### 13. 编写一个程序，将上述目录压缩为名为 zip01.zip 的 .zip 文件

注意：你可能需要确保程序集引用 System.IO.Compression.FileSystem 已包含在你的程序集引用列表中（通过“视图”->“解决方案资源管理器”->“引用”访问）

```csharp
using System;
using System.IO;
using System.IO.Compression;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName = "ToZip";
            string zipName = "zip01.zip";
            string fullDirPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + dirName;
            string fullZipPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
            Path.DirectorySeparatorChar + zipName;
            ZipFile.CreateFromDirectory(fullDirPath, fullZipPath);
            Console.WriteLine("Zip done");
            Console.ReadKey();
        }
    }
}
```

### 14. 编写一个程序，解压之前创建的 zip 文件 zip01.zip，并将解压内容放入桌面上名为 Unzipped 的目录中。

```csharp
using System;
using System.IO;
using System.IO.Compression;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName = "Unzipped";
            string zipName = "zip01.zip";
        }
    }
}
```




```
string fullTargetPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
Path.DirectorySeparatorChar + dirName;
string fullZipPath = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
Path.DirectorySeparatorChar + zipName;
ZipFile.ExtractToDirectory(fullZipPath, fullTargetPath);
Console.WriteLine("The archive is unzipped");
Console.ReadKey();
}
}
```

手动将文件 sample01.txt 从目录 X_1 移回桌面。

- 15. 读取文件 sample01.txt 的内容并将其打印出来。如果文件为空，请说明此事实。提示：File.ReadAllLines

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string fileName = "sample01.txt";
string sTarget;
sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)+
Path.DirectorySeparatorChar+fileName;
// Check for file existence. Always do this.
if (File.Exists(sTarget) == false)
{
Console.WriteLine("The target file does exist on the desktop...exiting");
Console.ReadKey();
return;
}
}
string[] contents = File.ReadAllLines(sTarget);
// the above line reads the file contents into a string array.
if(contents.Length > 0)
{
Console.WriteLine("Here are the file contents:");
foreach(string s in contents)
Console.WriteLine(s);
}
else
{
Console.WriteLine("The file {0} is empty!",fileName);
Console.ReadKey();
}
}
}
```

- 16. 在单个操作中，在桌面上创建一个名为 sample03.txt 的文件，并将行 "Did Mary have a little lamb or not?" 写入其中。

注意：您应该检查文件的先前存在性，以免尝试重新创建已存在的文件。使用方法 File.WriteAllText 尝试重新创建已存在的文件会导致异常。我们将在后续章节中处理异常。

- 17. 将儿歌 “Mary had a little lamb...” 的整个第一节逐行放入字符串数组中。然后在单个操作中在桌面上创建一个新文本文件 sample04.txt 并将字符串数组写入文件。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string fileName = "sample04.txt";
            string[] fileData = new String[5];
            string sTarget;
            fileData[0] = "Mary had a little lamb";
            fileData[1] = "little lamb";
            fileData[2] = "little lamb";
            fileData[3] = "Mary had a little lamb";
            fileData[4] = "That was as white as snow";
            sTarget = Environment.GetFolderPath(Environment.SpecialFolder.Desktop)+
            Path.DirectorySeparatorChar+fileName;
            File.WriteAllLines(sTarget,fileData);
            Console.ReadKey();
        }
    }
}
```

- E1 编写一个程序，以递归方式打印计算机中的目录，格式如下所示的缩进格式。
```
<parent>
<child dir>
<grand child dir>
<etc.>
```

- E2 编写一个程序，确定计算机上的最大文件。

- E3 编写一个程序，在您选择的目录中创建 50 个空文件，命名方案为 JPG0001 到 JPG0050。

- E4 我从相机下载了一些照片到桌面上的某个目录。相机将文件命名为 JPG00001...JPG0050。然后我删除了其中一个文件，从而在我的编号方案中制造了一个空缺。编写一个程序，将我删除的文件之后的文件名称各向上移动一位，使编号方案中不再有空缺（因此我们现在将有文件 JPG0001 到 JPG0049）。

## 第 17 章。随机数

生成随机数的能力在诸如为统计目的生成随机数据、为计算机游戏增加随机性以及特别是密码学应用等场景中是一项重要功能。本章介绍的练习将确保您在 C# 中使用随机数生成的基本能力。

本章介绍练习的关键类是 Random 类。

| 1. | 随机数生成器的初始化
随机数生成器的以下两种初始化方法有什么区别？
1. 使用用户提供的种子值
2. 使用生成器的内置基于时间的种子
在第一种情况下，您使用用户提供的种子值。但是，如果再次使用相同的种子值，随机数生成器将简单地生成相同的随机值。
在第二种情况下，您将随机性交给内置种子生成器，它确实使用系统时钟作为生成种子的输入之一，这是经典的方法。 |
| --- | --- |
| 2. | 使用随机数生成器的内置基于时间的种子，对生成器进行种子设置，并打印生成器返回的前 10 个数字。
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Random random01 = new Random();
            for (int count = 0; count < 10; count++)
            {
                int value = random01.Next(); // This is how to get the next random number
                Console.WriteLine("The next random number is {0}", value);
            }
            Console.ReadKey();
        }
    }
}
``` |
| 3. | 使用您选择的一个整数，用它对随机数生成器进行种子设置，然后打印随机生成器返回的前 10 个随机数。记录这些数字。
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int seed = 250;
            Random random01 = new Random(seed);
            for (int count = 0; count < 10; count++)
            {
                int value = random01.Next(); // This is how to get the next random number
                Console.WriteLine("The next random number is {0}", value);
            }
            Console.ReadKey();
        }
    }
}
``` |

- 4. 使用相同的种子再次运行前面的练习，并将输出与先前练习中的输出进行比较。

结果：输出相同，因为种子相同。

- 5. 通过对生成器进行种子设置，然后从随机数生成器请求两个 1 到 6 之间的整数值（依次请求每个值），来模拟掷一对骰子。打印返回的值。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Random random01 = new Random();

            int die01 = random01.Next(1, 6); // min & max values given for the output range
            int die02 = random01.Next(1, 6);

            Console.WriteLine("The value of the 1st die is {0}", die01);
            Console.WriteLine("The value of the 2nd die is {0}", die02);
            Console.ReadKey();
        }
    }
}
```

- E1 研究随机数生成类 RNGCryptoServiceProvider，它是密码学目的中更合适的生成器。

## 第 18 章。可空类型

我们已经讨论过数字类型。但是，C# 有名为可空类型的这些类型的变体。本章介绍的练习将确保您掌握这一重要主题以及相关的 null 合并运算符。之后，将介绍关于新 C# 6.0 运算符“null 条件运算符”的练习。

| 1. 尝试编译以下程序时会出现什么结果，给出该响应的原因是什么？
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int int01 = null;
        }
    }
}
``` | 它无法编译。
原因是因为不能将 null 值赋给非可空的内置值类型。 |
| --- | --- |
| 2. 尝试编译以下程序时会出现什么结果，给出该响应的原因是什么？
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int? int01 = null;
            Console.ReadKey();
        }
    }
}
``` | 它可以毫无问题地编译。
原因：C# 具有可空的内置值类型 int?（它是一个结构），这些类型可以合法地被赋予 null 值。 |
| --- | --- |
| 3. 描述以下类型之间的区别：int 和 int?。 | int 是常规值类型。int? 是可空类型，意味着它是一个可以被赋予 null 值的 int。 |
| --- | --- |
| 4. 可空类型有什么用？ | 当您希望变量有一个值来指示该变量是“未赋值”时，可空类型很有用。 |
| --- | --- |
| 5. 编写一个程序，检查名为 int? int01 的给定可空整数是否已赋值。
如果已赋值，则将该值打印到控制台。
提示：方法 HasValue
```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int? int01 = null;
``` | |



```csharp
if (int01.HasValue)
{
    Console.WriteLine("int01 has a value of {0}", int01);
    // See alternate line to this line above at the bottom of the page
    else
    {
        Console.WriteLine("int01 is currently unassigned");
    }
    Console.ReadKey();
}
}
```

### 替代行

```csharp
Console.WriteLine("int01 has a value of {0}", int01.Value);
```

### 6. 鉴于以下初始化：
`int? int01 = null;`

说明尝试使用以下每行代码打印 int01 的值时会出现什么结果：
- `Console.WriteLine(int01);`
- `Console.WriteLine(int01.Value);`

在第 1 种情况下，程序没有任何内容可打印，因此不会打印任何内容。
在第 2 种情况下，程序将抛出异常。

在处理可空类型的输出时，这是一个需要注意的重要区别。建议在使用可空类型变量的 Value 字段之前，先使用其 HasValue 方法验证是否已赋值。

### 7. 将可空整数 int01nullable 的值赋给常规整数 int01regular。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int? int01nullable = null;
            int int01regular;

            if (int01nullable.HasValue)
            {
                int01regular = (int)int01nullable; // The cast is mandatory using this logic.
                // An alternate line to the above is: int01regular = int01nullable.Value;
            }
            Console.ReadKey();
        }
    }
}
```

### 8. 将常规整数 int01 的值赋给可空整数 int01nullable。

```csharp
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int? int01nullable = null;
            int int01 = 5;

            int01nullable = int01;
            //Two things to note:
            // 1. No casting is required.
            // 2. An alternate line to the above is: int01nullable = (int?)int01;
        }
    }
}
```

### 9. 创建一个可容纳 7 个整数的数组，并在指定索引处填入以下值：
[0] = 27
[2] = 33
[4] = 55
[6] = 11

使用 for 循环打印整个数组。观察并注释打印出的值。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int[] intArray = new int[7];
intArray[0] = 27; intArray[2] = 33;
intArray[4] = 55; intArray[6] = 11;
for (int i = 0; i < intArray.Length; i++)
Console.WriteLine("intArray[{0}] = {1}", i, intArray[i]);
Console.ReadKey();
}
}
}
```

输出
```
intArray[0] = 27
intArray[1] = 0
intArray[2] = 33
intArray[3] = 0
intArray[4] = 55
intArray[5] = 0
intArray[6] = 11
```

注释/说明：请注意，未分配任何值的数组条目被报告为具有值 0，而我们从未为它们分配过该值！显然，未分配的条目会自动分配其类型的默认值。请将此答案与下面练习的解决方案进行对比，该练习使用 int? 数组而非刚才使用的 int 数组。

### 10. 创建一个可容纳 7 个可空整数的数组，并在指定索引处填入以下值：
[0] = 27
[2] = 33
[4] = 55
[6] = 11

（与前一练习中的 int[] 数组内容相同）
使用 for 循环打印整个数组，观察并注释其中的值，并将其与上一练习的输出进行比较和对比。

```csharp
using System;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
int?[] intArray = new int?[7];
intArray[0] = 27; intArray[2] = 33;
intArray[4] = 55; intArray[6] = 11;
for (int i = 0; i < intArray.Length; i++)
Console.WriteLine("intArray[{0}] = {1}", i, intArray[i]);
Console.ReadKey();
}
}
}
```

输出
```
intArray[0] = 27
intArray[1] =
intArray[2] = 33
intArray[3] =
intArray[4] = 55
intArray[5] =
intArray[6] = 11
```

注释/说明：在这里，对于可空整数数组，我们未自行初始化的值未分配任何值（或者具体来说，分配的值是 `null`）。

### 11. 编写一行代码，展示初始化一个名为 `intList01` 的可空整数 `List<>` 变量。

`List<int> intList01 = new List<int>();`

### 空合并运算符

### 12. 空合并运算符 (??) 的含义/作用是什么？

它提供了一种安全的方式，将可空类型（或引用类型）的值赋给非空类型变量。如果相关可空类型（或引用类型）变量的值为 null，则使用空合并运算符指定的给定默认值将被赋给该变量。

例如，如果我们有一个 `int` 变量 x 和一个 `int?` 变量 y，并希望将 y 的值赋给 x，我们知道如果 y 的值为 `null`（可空类型可以具有 null 值），则 y 的值无法赋给 x。空合并运算符允许我们在 y 为 `null` 时指定一个默认值赋给 x。

### 13. 我有一个长度为 7 的稀疏填充 `int?` 数组，填充如下：
[0] = 27
[2] = 33
[4] = 55
[6] = 11

我希望将这些值复制到一个整数数组中，对于可空整数数组中的 null 条目，我希望将整数数组中对应位置的值设置为 -1。使用空合并运算符实现此默认赋值。

打印出结果整数数组的值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int?[] intArrayA = new int?[7];
            int[] intArrayB = new int[7];
            intArrayA[0] = 27; intArrayA[2] = 33;
            intArrayA[4] = 55; intArrayA[6] = 11;
            for (int i = 0; i < intArrayA.Length; i++)
            {
                intArrayB[i] = intArrayA[i] ?? -1;
                Console.WriteLine("intArrayB[{0}] = {1}", i, intArrayB[i]);
            }
            Console.ReadKey();
        }
    }
}
```

输出
```
intArrayB[0] = 27
intArrayB[1] = -1
intArrayB[2] = 33
intArrayB[3] = -1
intArrayB[4] = 55
intArrayB[5] = -1
intArrayB[6] = 11
```

### (6.0) 空传播运算符

### 14. 空传播运算符的功能是什么？

空传播运算符的存在是为了允许程序员尝试将可能为 null 的对象引用的值赋给另一个变量，如果对象引用确实为 null，则产生 null 值，而不是生成异常情况。

### 15. 运行以下程序的结果是什么？

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s1 = null;
        string s2 = s1.Substring(5, 3);
        Console.WriteLine(s2);
        Console.ReadKey();
    }
}
```

程序停止运行，因为它引发了 System.NullReferenceException 异常，原因是试图访问 null 对象的字段。

### 16. 修改上述程序，在尝试获取 s1 的子字符串时使用空传播运算符。报告程序的输出。

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s1 = null;
        string s2 = s1?.Substring(5, 3);
        Console.WriteLine(s2);
        Console.ReadKey();
    }
}
```

输出：无。

输出符合预期，因为 s1 为 null。空传播运算符的好处在于它帮助避免了异常，并且无需使用 try/catch 块（将在异常章节中介绍）。

### 17. 运行以下程序的结果是什么？

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int? int01 = s.Length;
        Console.WriteLine("Length={0}.", int01);
    }
}
```

程序停止运行，因为它引发了 System.NullReferenceException 异常，原因是试图访问 null 对象的字段。

### 18. 使用空传播运算符，将前一练习中字符串的长度赋给 int? 变量 int01。现在程序的输出是什么？

```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int? int01 = s?.Length;
        Console.WriteLine("Length={0}.", int01);
        Console.ReadKey();
    }
}
```

输出：Length=.

这表明 int? 已被空传播运算符赋值为 null。

### 19. 该程序的输出是什么？请解释原因。





using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int int02 = s?.Length ?? 0;
        Console.WriteLine("Length={0} .", int02);
        Console.ReadKey();
    }
}

输出：Length=0.

在为 int02 赋值时，我们一起使用了 null 传播运算符和 null 合并运算符，在此情况下的结果是将值 0 赋给 int 类型的 int02。

## 第 19 章。StringBuilder 类

本章介绍了与 `StringBuilder` 类相关的练习，该类是 `String` 类的可变对照。同时还介绍了比较 `String` 类与 `StringBuilder` 类的练习。

本章介绍的关键类是 `StringBuilder` 类。

| 1. | 描述 `StringBuilder` 类及其与 `String` 类的关系和区别。 |
|---|---|
| | `StringBuilder` 类是一个支持与 `String` 类相同内容的类，但是 `StringBuilder` 类的对象是可变的，而 `String` 类的对象是不可变的（字符串对象的不可变性已在 _第 5 章。字符串：基本处理_ 中讨论过）。由于这种可变性，`StringBuilder` 类操作字符串数据的速度比 `String` 类快。 |
| 2. | **字符串转 StringBuilder** |
| | 将以下字符串对象转换为 `StringBuilder` 对象，并将生成的 `StringBuilder` 的内容打印到控制台。<br>`string s01 = "Mary had a little lamb";`<br>`using System;`<br>`using System.Text; //StringBuilder is in here`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s01 = "Mary had a little lamb";`<br>`            StringBuilder sb01 = new StringBuilder();`<br>`            sb01 = sb01.Append(s01);`<br>`            Console.WriteLine(sb01);`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |
| | **注释：** 或者你可以使用另一个直接将 `string` 作为参数的 `StringBuilder` 构造函数，如下所示： |
| | `StringBuilder sb01 = new StringBuilder(s01);` |
| 3. | 编写一个程序，将行 "_那片雪白如雪_" 前后加上换行符，追加到上一练习中的 `StringBuilder` 实例。 |
| | `using System;`<br>`using System.Text;`<br>`namespace PracticeYourCSharp`<br>`{`<br>`    class Program`<br>`    {`<br>`        static void Main(string[] args)`<br>`        {`<br>`            string s01 = "Mary had a little lamb";`<br>`            StringBuilder sb01 = new StringBuilder();`<br>`            sb01.AppendLine(s01);`<br>`            sb01.AppendLine("\nThat was as white as snow\n");`<br>`            Console.WriteLine(sb01);`<br>`            Console.ReadKey();`<br>`        }`<br>`    }`<br>`}` |

### 4. StringBuilder 转字符串

将以下 StringBuilder 对象转换为字符串，然后打印该字符串：`StringBuilder sb01 = new StringBuilder("Doe a deer, a female deer");`

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Doe a deer, a female deer");
            string s01 = sb01.ToString();
            Console.WriteLine(s01);
            Console.ReadKey();
        }
    }
}
```

### 5. 我有一个包含值“ACD”的 StringBuilder 对象。在 A 之后插入字母 B。打印修改后的 StringBuilder。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("ACD");
            sb01.Insert(1, "B");
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 6. 我有一个包含短语“Mary a little lamb”的 StringBuilder 对象 sb01。在 sb01 中单词“Mary”之后插入字符串“had”，然后将 sb01 打印到控制台。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary a little lamb");
            sb01.Insert(4, " had");
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 7. 给定一个值为“Mary had a little lamb”的 StringBuilder 对象 sb01，清空 sb01 的内容。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had little lamb");
            sb01.Clear();
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 8. 给定一个值为“Mary had a little lamb”的 StringBuilder 对象 sb01。从中删除子字符串“had”。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            sb01.Remove(4, 4); // Starting at position 5
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 9. 以通用方式重写前面代码的解决方案。

解决方案：StringBuilder 类没有相当于 <string>.IndexOf 方法的方法。因此，为了确定目标字符串中所查找字符串的索引，我们必须先将 StringBuilder 转换为字符串，以便使用 String 类的 IndexOf 方法。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            String substring = "had";
            int substringIndex = sb01.ToString().IndexOf(substring);
            if (substringIndex >= 0)
                sb01.Remove(4, substring.Length);
            Console.WriteLine(sb01);
            Console.ReadKey();
        }
    }
}
```

### 10. StringBuilder 转字符数组

给定一个值为“Mary had a little lamb”的 StringBuilder 对象 sb01，将其中前 4 个字母复制到名为 c1 的 char[] 的前 4 个元素中。打印 c1。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            StringBuilder sb01 = new StringBuilder("Mary had a little lamb");
            char[] c1 = new char[4];
            sb01.CopyTo(0, c1, 0, 4);
            Console.WriteLine(c1);
            Console.ReadKey();
        }
    }
}
```

### 11. String 与 StringBuilder 性能对比

我们想要评估 String 与 StringBuilder 的性能。
为此，编写一个执行以下操作的程序：

- 1. 创建 StringBuilder 类的对象 sbTest。使用 for 循环，程序将字符串 "A" 追加到其中 25,000 次。
- 2. 使用 DateTime 对象，测量代码运行所需时间，并将此时间打印到控制台。
- 3. 创建一个字符串 sTest，并使用 for 循环将字符串 "A" 追加到其中 25,000 次。
- 4. 如同 StringBuilder 代码一样测量运行时间，并将时间打印到控制台。

注意时间差。
接下来：将循环计数器增加到 100,000，并再次注意时间差。

```csharp
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testing StringBuilder concatenation time
            Console.WriteLine("\nStart: Testing StringBuilder concatenation time");
            StringBuilder sbTest = new StringBuilder("A");
            DateTime dt01 = DateTime.Now;

            for (int i = 0; i < 50000; i++)
                sbTest.Append("A");

            DateTime dt02 = DateTime.Now;
            Console.WriteLine("End : Testing StringBuilder concatenation time");
            Console.WriteLine("Time taken = {0}", (dt02 - dt01));
            Console.WriteLine("Stringbuilder length = {0}", sbTest.Length);

            // to check what was done.
            Console.WriteLine("Press any key to test string concatenation time");
            Console.ReadKey();

            // Testing string concatenation time
            Console.WriteLine("\nStart: Testing string concatenation time");
            string sTest = "A";
            DateTime dt03 = DateTime.Now;
            for (int i = 0; i < 50000; i++)
                sTest += "A";

            DateTime dt04 = DateTime.Now;
            Console.WriteLine("End : Testing string concatenation time");
            Console.WriteLine("Time taken = {0}", (dt04 - dt03));
        }
    }
}
```





```csharp
Console.WriteLine("string length = {0}", sTest.Length); // To check what was done.
Console.ReadKey();
}
}
```

注释：可以清楚地看到，StringBuilder 的连接速度远快于 string。在仅进行少量字符串操作的场景中，string 是一种可接受的变量选择。（不过有一点；如果你存储字符串数据的对象引用对你很重要，并且希望它在整个程序中保持不变，那么请使用 StringBuilder 对象。）

- 12. 重写前一道练习中的 StringBuilder/String 性能测试程序，不过这次，请使用 Stopwatch 对象来测量经过的时间，而不是使用 DateTime 对象。

```csharp
using System;
using System.Text;
using System.Diagnostics; // The class Stopwatch is in here.
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Stopwatch swatch01 = new Stopwatch();
            // Testing StringBuilder concatenation time
            Console.WriteLine("\nStart: Testing StringBuilder concatenation time");
            StringBuilder sbTest = new StringBuilder("A");
            swatch01.Reset();
            swatch01.Start();
            for (int i = 0; i < 50000; i++)
                sbTest.Append("A");
            swatch01.Stop();
            Console.WriteLine("End : Testing StringBuilder concatenation time");
            Console.WriteLine("Time taken = {0}", swatch01.Elapsed);
            Console.WriteLine("StringBuilder length = {0}", sbTest.Length);
            // To check what was done.
            Console.WriteLine("Press any key to test string concatenation time");
            Console.ReadKey();
            // Testing string concatenation time
            Console.WriteLine("\nStart: Testing string concatenation time");
            string sTest = "A";
            swatch01.Reset(); // We are going to reuse this stopwatch, so reset it.
            swatch01.Start();
            for (int i = 0; i < 50000; i++)
                sTest += "A";
            swatch01.Stop();
            Console.WriteLine("End : Testing string concatenation time");
            Console.WriteLine("Time taken = {0}", swatch01.Elapsed);
            Console.WriteLine("string length = {0}", sTest.Length); // To check what was done.
            Console.ReadKey();
        }
    }
}
```

## 第 20 章。var 类型：隐式类型变量

本章有助于确保你掌握 var 类型，在不确定应使用哪种变量类型时，它非常有用。

| 1. 当变量声明为 var 类型时是什么意思？ | 当变量定义为 var 类型时，意味着编译器应根据赋给它的值推断出变量的实际类型。简而言之，变量类型由编译器从赋给它的值中推断出来。例如，如果我写：var x=12；编译器会推断出 x 是 int 并将其视为 int，并将其编译为 int。 |
|---|---|

| 2. 以下代码片段的输出是什么？ | |
|---|---|
| `var x=10; var y=55; var z=x+y; Console.WriteLine(z);` | 输出为：65（参见上文 var 的说明）。 |

| 3. 以下代码片段的输出是什么？ | |
|---|---|
| `var x = "Hello "; var y = 10; var z = x + y; Console.WriteLine(z);` | 输出为：Hello 10 编译器的处理方式如下：string x="Hello"; int y=10; string z="Hello " + 10.ToString(); |

| 4. 我有一个包含以下内容的 List<int>：1、27 和 89。在 foreach 循环中使用 var 变量，打印出这些项目中的每一个。 | |
|---|---|
| using System; using System.Collections.Generic; namespace PracticeYourCSharp { class Program { static void Main(string[] args) { List<int> list01 = new List<int>(); list01.Add(1); list01.Add(27); list01.Add(89); foreach (var x in list01) Console.WriteLine(x); Console.ReadKey(); } } } | |

## 第 21 章。方法（简介）

迄今为止，本书中编写的所有代码都位于 Main() 方法内，尽管我们一直在调用内置方法。本章将介绍要求读者创建方法的练习。本章的练习涵盖与方法相关的多种不同概念；这些概念包括方法的定义、ref 和 out 参数、参数数组、命名参数以及可选参数/默认值。

到目前为止，我们一直在 .NET 框架首次创建控制台应用程序时提供的默认 Program 类范围内进行编程。本章将要创建的方法仍将位于此提供的类中（见下文）。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        < our methods here >

        static void Main(string[] args)
        {
            ...
        }
    }
}
```

另外，本章创建的所有方法都将是静态方法，就像 Main 一样，即不绑定到特定对象而是绑定到类的方法（非静态方法将在我们直接处理类时稍后介绍）。

**注意：** 由于方法与类之间的相互关系，方法的概念将在第 24 章（涵盖类）中得到进一步增强和细化。

| # | 内容 |
|---|---|

| 1. | **在 C# 中，“方法签名”是什么意思？**<br>C# 中的方法签名是指：方法名称及其输入参数的类型（按顺序）。例如，对于名为 addIntegers 的公共方法，它将两个传入的整数相加并返回 long 类型，则方法签名为：`addIntegers(int, int);`<br>**注意：** 在处理委托时，返回类型被视为签名的一部分。 |

| 2. | **“方法声明”是什么意思？**<br>方法声明是指：方法名称、其访问范围（例如 `public`、`private` 等）、按发送到方法的顺序排列的输入类型和参数名以及方法的输出类型。<br>例如，对于名为 addIntegers 的公共方法，它将两个传入的整数 x 和 y 相加并返回 long 类型，则方法声明为：`public long addIntegers(int x, int y);` |

| 3. | **方法可以返回哪种类型？**<br>方法可以返回任何类型，无论是用户定义的类型还是内置类型。 |

| 4. | **什么是方法重载？**<br>这意味着对于给定的方法名，可以有不同输入类型的不同版本，由 C# 编译器决定调用哪一个（编译器通过查看传递给它的参数类型来确定调用哪一个）。<br>例如，如果我有以下同名但输入参数不同的方法：<br>addIntegers(int, int);<br>addIntegers(int, int, int);<br>那么如果另一个方法调用 addIntegers 并传递三个整数值，编译器知道我是指调用上面的第 2 个 addIntegers 版本；如果我调用 addIntegers 只传递两个整数，编译器知道调用上面显示的第 1 个 addIntegers 版本。<br>不过请注意，方法不能仅根据返回类型重载，例如以下两个方法不能同时出现在同一个类中：<br>long addIntegers(int , int);<br>decimal addIntegers(int , int);<br>编译器将不知道调用哪个方法，因为两者具有相同的输入参数。 |

5. 创建一个名为 helloMethod 的静态方法，不返回任何内容，也不接受任何参数。它只需打印语句“Hello, how are you?”然后返回给调用者。从 Main() 调用此方法。

```csharp
using System;
namespace PracticeYourCSharp
{
	class Program
	{
		static void helloMethod()
		{
			Console.WriteLine("Hello, how are you?");
		}
		static void Main(string[] args)
		{
			helloMethod(); // OR invoke it as Program.helloMethod();
			Console.ReadKey();
		}
	}
}
```

注意：我们直接从 Main() 调用了 helloMethod() 方法，而没有在其前加上类名 Program。之所以可行，是因为调用者（在此例中为 Main）与被调用的静态方法位于同一个类中。如果调用者位于不同的类，则需要使用 <className>.<method name> 来调用相关静态方法（例如 Math.Cos）。不过请注意，从同一类中的其他方法调用给定类的静态方法时，也可以使用 <class>.<method name>，而不仅仅是 <method name>。

6. (6.0) 使用 System.Console 的 using static 指令重写前一题的解决方案，并为 helloMethod() 编写表达式主体方法。

```csharp
using System;
using static System.Console;
namespace PracticeYourCSharp
{
	class Program
	{
		static void helloMethod() => WriteLine("Hello, how are you?");
		static void Main(string[] args)
		{
			helloMethod(); // OR invoke it as Program.helloMethod();
			ReadKey();
		}
	}
}



| No. | Question | Answer |
|---|---|---|
| 7. | 可以通过哪些不同的方式将变量传递给方法？ | 您可以通过以下两种方式之一将变量传递给方法：<br>1. 按值传递<br>2. 按引用传递 |
| 8. | “按值传递”一词是什么意思？ | 这意味着仅将当前变量的值传递给被调用的方法。<br>例如，如果我有一个值为 27 的变量 x，并且按值将变量传递给一个方法，这意味着我只是将值 27 传递给了该方法。我正在将值传递给的方法不知道 x 本身的任何信息，只知道 x 包含的值。 |
| 9. | “按引用传递”一词是什么意思？ | 这意味着将实际变量传递给被调用的方法。继续上面 x=27 的示例，如果按引用传递变量 x，这意味着我实际上将 x 本身传递给了被调用的方法，而不是仅将值 27 传递给该方法。<br>按引用传递的主要特点是，当我按引用传递时，被调用的方法可以修改我传递给它的变量中的值；而在按值调用时，从某种意义上说，我没有向它传递任何变量，我只传递了一个值，因此实际上没有变量可修改。 |
| 10. | 方法有哪三种方式可以直接将值返回给其调用者？ | 1. 通过方法声明中指示的返回类型<br>2. 通过使用 ref 参数，这是一种按引用传递的类型<br>3. 通过使用 out 参数，这也是一种按引用传递的方式 |
| 11. | ref 参数和 out 参数有什么区别？ | ref 要求调用方法在传递之前初始化相关变量。被调用的方法可以自由更改传递给它的 ref 参数。<br>out 规定变量必须由被调用的方法在发送回之前赋值。 |
| 12. | 为什么您会更倾向于使用按引用调用，而不是通过方法声明接收返回值？ | 这种偏好的一个原因是，按引用调用确保按引用传递的变量被直接修改，而不是被调用的方法返回一个值，然后调用方法必须将其赋值给一个变量。<br>按引用传递的另一个原因是，只能通过方法的返回参数直接返回一个值（除非返回的变量是某种数据结构，必须显式定义（要么是类、结构或元组），而当您按引用将变量传递给方法时，方法声明中可以被被调用方法修改的变量数量没有限制。 |
| 13. | 编写一个名为 addIntegers 的静态方法，返回类型为 void，用于添加两个整数，并通过 ref 参数将结果整数值放在第三个整数参数中返回给调用方法。<br>要测试该方法，请从 Main 传递两个任意整数值给 addIntegers，并让 Main 打印出结果。 | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void addIntegers(int a, int b, ref int c)<br>        {<br>            c = a + b;<br>        }<br>        static void Main(string[] args)<br>        {<br>            int total = 0; // Because we are passing using ref,<br>            // we have to initialize this first<br>            addIntegers(5, 2, ref total);<br>            Console.WriteLine(total);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 14. | 重写前面的练习，通过 out 参数返回结果整数。 | 按如下方式修改上述代码：<br>static void addIntegers(int a, int b, out int c)<br>{<br>    c = a + b;<br>}<br>static void Main(string[] args)<br>{<br>    int total;<br>    addIntegers(5, 2, out total);<br>    Console.WriteLine(total);<br>    Console.ReadKey();<br>} |

- 15. 编写一个名为 subs 的静态方法，它返回给定字符串的第 2 个和第 4 个子字符串。从 Main 中测试它，使用字符串 "Mary had a little lamb, little lamb"。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void subs(string inputStr, out string a, out string b)
        {
            a = String.Empty; // initialize this out parameter
            b = String.Empty; // as above
            string[] inputArray = inputStr.Split(' ');
            if(inputStr.Length<=1) a = inputArray[1];
            if(inputStr.Length>3) b = inputArray[3];
        }
        static void Main(string[] args)
        {
            string str1 = "Mary had a little lamb, little lamb";
            string str2, str3;
            subs(str1, out str2, out str3);
            Console.WriteLine("2nd str={0}",str2);
            Console.WriteLine("4th str={0}",str3);
            Console.ReadKey();
        }
    }
}
```

### Parameter arrays

- 16. 什么是参数数组？
参数数组是一种机制，可用于将给定类型的可变数量参数传递给方法。例如，一个用于计算并返回传递给它的可变数量整数之和的方法，可以将相关的整数集合作为参数数组接收。因此，调用此方法的任何方法都可以在发送到该方法的参数列表中放入任意数量的整数。被调用的方法只需记录参数数组中的项目数量，并使用循环将它们相加。参数数组必须是方法声明中的最后一个参数。此外，方法声明中只能有一个参数数组。

- 17. 编写一个静态方法，它可以将传递给它的任意数量整数在参数数组中相加，并将此 long 作为结果返回。从 Main 中调用此方法，使用以下数据集进行测试：
1. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
2. 55, 76, 88, 13
3. 3, 7
4. 包含值 1, 5, 15, 19 的整数数组

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static long addIntegers(params int[] intArray)
        {
            if (intArray.Length == 0) return (0);
            long total = 0;
            for (int i = 0; i < intArray.Length; i++)
                total += intArray[i];
            return (total);
        }
    }
}
```

```csharp
static void Main(string[] args)
{
    long result1 = 0, result2 = 0, result3 = 0, result4 = 0;
    result1 = addIntegers(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
    result2 = addIntegers(55, 76, 88, 13);
    result3 = addIntegers(3, 7);
    int[] intArray01 = { 1, 5, 15, 19 };
    result4 = addIntegers(intArray01);
    Console.ReadKey();
}
```

- 18. 使用接受参数列表的 String.Concat 方法，连接以下数组的元素：

```csharp
string[] sArray01 = new string[]{"A", "B", "C", "D", "E", "F"};
```

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sArray01 = new string[] { "A", "B", "C", "D", "E", "F" };
            string s1 = String.Concat(sArray01);
            Console.WriteLine(s1);
            Console.ReadKey();
        }
    }
}
```

### Named Arguments

- 19. 牛顿运动定律的第 1 条定律指出：velocityFinal=velocityInitial + acceleration x time；编写一个静态方法来计算此值。该方法的声明如下所示。

```csharp
public static float velocityF(float velocityI, float time, float acceleration)
```

从 Main 中调用它，使用值 velocityI=100, time=25, acceleration=10，以以下方式：
1. 简单地将参数传递给方法
2. 命名参数并将它们传递给方法
3. 反转命名参数的顺序并再次调用方法

验证三种情况下的结果是否相同。

```csharp
using System;
```

```csharp
namespace PracticeYourCSharp
{
    class Program
    {
        public static float velocityF(float velocityI, float time, float acceleration)
        {
            return (velocityI + (acceleration * time));
        }

        static void Main(string[] args)
        {
            float velocity;
            velocity = velocityF(100, 10, 25);
            Console.WriteLine("The velocity={0}", velocity);
            velocity = velocityF(velocityI: 100, acceleration: 25, time: 10);
            Console.WriteLine("The velocity={0}", velocity);
            velocity = velocityF(time: 10, acceleration: 25, velocityI: 100);
            Console.WriteLine("The velocity={0}", velocity);
        }
    }
}
```



```
Console.ReadKey();
}
}
```

- 20. 以上述练习为指南，为牛顿第二运动定律编写一个静态方法并测试该方法，通过命名参数来调用它，如上一练习所示。
牛顿第二运动定律：distance = velocityInitial*t + 0.5*acceleration*t^2，其中 t=时间。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        public static float distance(float velocityI, float time, float acceleration)
        {
            return((float)(velocityI*time + 0.5*acceleration*time*time));
        }
        static void Main(string[] args)
        {
            float dist;
            dist = distance(100, 10, 25);
            Console.WriteLine("The distance={0}", dist);
            dist = distance(velocityI: 100, acceleration: 25, time: 10);
            Console.WriteLine("The distance={0}", dist);
            dist = distance(time: 10, acceleration: 25, velocityI: 100);
            Console.WriteLine("The distance={0}", dist);
            Console.ReadKey();
        }
    }
}
```

- 21. 使用命名参数的明显好处是什么？
使用命名参数的一个明显好处是，调用方法不必记住向被调用方法传递参数的顺序。如前面的练习所示，调用顺序不应该重要（因为对于知道参数名称的人来说，顺序无关紧要），只要你传入所有必需的参数即可。

- 22. (6.0) 将练习 19 和 20 中的方法 velocityF 和 distance 分别重写为表达式主体方法。

```
public static float velocityF(float velocityI, float time, float acceleration) => (float)(velocityI + acceleration * time);
public static float distance(float velocityI, float time, float acceleration) => (float)(velocityI * time + 0.5 * acceleration * time * time);
```

- 23. (6.0) 鉴于以下静态类，将其方法重写为表达式主体方法。

```
static class DistanceConvert
{
    public static double Km2Miles(float x) { return (x / 1.6);}
    public static double Miles2Km(float x) { return (x * 1.6);}
}
static class DistanceConvert
{
    public static double Km2Miles(float x) => (x / 1.6);
    public static double Miles2Km(float x) => (x * 1.6);
}
```

### 可选参数/默认值

- 24. 重写牛顿第二运动定律的方法，以支持加速度的默认值，将其设置为地球重力常数的值（如果使用公制单位则为 9.81，如果使用英制单位则为 32.174）。以以下方式调用该方法，仅传递时间和速度的值：1. 使用命名参数 2. 仅使用位置参数（标准方式）使用以下值：time = 10，velocity = 24。打印结果。

```
using System;

namespace PracticeYourCSharp
{
    class Program
    {
        public static float distance(float velocityI, float time, float acceleration = 32.174f)
        {
            return((float)(velocityI*time + 0.5*acceleration*time*time));
        }

        static void Main(string[] args)
        {
            float dist;
            dist = distance(time:10, velocityI:100);
            Console.WriteLine("The distance={0}", dist);
            dist = distance(100, 10);
            Console.WriteLine("The distance={0}", dist);
        }
    }
}
```

## 第 22 章. 枚举

本章介绍了关于 C# 中枚举概念的练习。

- 1. 什么是枚举（enum），它为什么有用？

枚举（enum，_枚举_ 的缩写）是一种类型，具有一组字符串常量（_一组字符串常量_），每个常量都被分配了一个唯一的整数值。你可以选择为字符串常量分配自己选择的值，也可以让编译器为你分配，编译器会这样做，从值 0 开始，按顺序递增 1，从枚举中列出的第一个字符串常量到最后一个。

枚举为什么有用？它允许程序员在代码中为相关项目使用有意义的名称，其中数字顺序被认为是可取的。此外，通过这种数字顺序，编写比较代码变得更简单。例如，如果我有一组从一月到十二月的月份，并且我必须编写代码来进行月份顺序比较，我可以编写一个广泛的 if/else 块来比较月份名称的字符串值，或者我可以创建一个枚举，将这些月份按顺序表示为 1 到 12 的整数，与直接比较字符串相比，整数比较显然是进行月份顺序比较的更简单方法。

- 2. 表示枚举值所使用的默认底层数据类型是什么？

有符号整数（int）。

- 3. 也可以指定用于表示枚举的底层类型吗？

可以。

- 4. 哪些其他类型可以用作表示枚举的底层类型？

任何整数类型都可以。

- 5. 创建一个名为 Gender 的枚举，表示男性和女性，顺序为男性，然后是女性。

enum Gender { male, female };

- 6. 编写一个程序，打印上面创建的枚举 Gender 的默认值。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        enum Gender { male, female };
        static void Main(string[] args)
        {
            Console.WriteLine("{0}", (Gender)0);
        }
    }
}
```

注意：它打印出的是 male，即被赋值为 0 的 Gender 值。

- 7. 编写一个程序，初始化一个名为 gender 的 Gender 类型变量，并将其赋值为 male。

```
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        enum Gender { male, female };
        static void Main(string[] args)
        {
            Gender gender = Gender.male;
        }
    }
}
```

- 8. 就先前定义的枚举 Gender 而言，Gender.male 和 Gender.female 分别对应的等效整数值是多少？male = 0，female = 1。这是因为编译器会按顺序为枚举的内容赋值，为第一个条目赋值 0，为下一个赋值 1，依此类推。

- 9. 就枚举 Gender 而言，以下代码片段的输出是什么？Gender g1; Console.WriteLine(g1); 输出是 male，即枚举中对应值 0 的项。为什么是对应值 0？因为枚举变量（在此例中为 g1）作为值类型，默认由 C# 赋值为 0。

- 10. 修改 Gender，为 male 分配等效值 1，为 female 分配等效值 2。enum Gender {male=1, female=2};

- 11. 预测以下代码的输出。using System; namespace PracticeYourCSharp { class Program { enum Gender { male = 1, female = 2 }; static void Main(string[] args) { Console.WriteLine("{0}", (Gender)0); } } 观察/评论：它输出值 '0'。其原因是，如果在尝试转换的枚举中没有等效字符串，C# 将简单地返回尝试转换的相同值。例如，如果你在上述输出行中写入 (Gender)10，C# 将简单地输出值 10，因为枚举中未定义该值。结论：你只应查找枚举中实际分配给枚举条目的值。

- 12. 就修改后的枚举 Gender 而言，以下代码片段的输出是什么？Gender g1; Console.WriteLine(g1); 输出是 0，尽管 Gender 中未定义任何这样的值！其原因是，枚举作为值类型，默认被赋值为 0。尽管 0 对于此枚举不是有效值，但 C# 实际上可以将枚举设置为任何值，即使它不是枚举的有效值。注意：建议始终确保 0 是枚举的有效条目。

- 13. 就前一练习的发现而言，对于没有 0 作为其条目之一的枚举，默认设置为 0 有什么影响？其影响是，在创建此类枚举变量时，开发人员应尽快将其设置为有效值，否则如前所述，其内容默认无效。

- 14. 我有正式员工和承包商。创建一个名为 EmploymentType 的枚举，表示员工类型 permanent 和 contractor。为此枚举使用 ushort 作为底层类型。将此新枚举添加到练习 7 的解决方案中。using System; namespace PracticeYourCSharp { class Program { enum Gender { male = 1, female = 2 }; enum EmploymentType : ushort { permanent, contractor };




```csharp
static void Main(string[] args)
{
    Gender gender = Gender.male;
}
}
```

- 15. 将前一题的解决方案扩展为包含名为 employmentTerm 的变量，其类型为 EmploymentType。将其赋值为 permanent。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        enum Gender { male = 1, female = 2 };
        enum EmploymentType : ushort { permanent, contractor };
        static void Main(string[] args)
        {
            Gender gender = Gender.male;
            EmploymentType employmentTerm = EmploymentType.permanent;
            Console.ReadKey();
        }
    }
}
```

- 16. 公司中有不同的职位（见下文）。将列出的职位及其对应的枚举值放入一个名为 Position 的枚举中：CEO=20, VP=16, Director=10, SeniorManager=9, Manager=7, StaffA=7, StaffB=5, StaffC=3, StaffD=1。将此枚举添加到第 15 题的解决方案中。

```csharp
enum Position
{
    CEO = 20, VP = 16, Director = 10, SeniorManager = 9,
    Manager = 7, StaffA = 7, StaffB = 5, StaffC = 3, StaffD = 1
};
```

- 17. 扩展第 16 题的解决方案，添加一个名为 position 的 Position 类型变量。将其赋值为 CEO。向先前编写的代码中添加以下行：`Position position = Position.CEO;`

- 18. 编写一个程序，打印枚举 Position 中所有元素的字符串值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        enum Position
        {
            CEO = 20, VP = 16, Director = 10, SeniorManager = 9,
            Manager = 7, StaffA = 7, StaffB = 5, StaffC = 3, StaffD = 1
        };
        static void Main(string[] args)
        {
            foreach (string name in Enum.GetNames(typeof(Position)))
                Console.WriteLine(name);
            Console.ReadKey();
        }
    }
}
```

- 19. 编写一个程序，打印先前定义的枚举 Position 中所有元素的数值。

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        enum Position
        {
            CEO = 20, VP = 16, Director = 10, SeniorManager = 9,
            Manager = 7, StaffA = 7, StaffB = 5, StaffC = 3, StaffD = 1
        };
        static void Main(string[] args)
        {
            foreach (int position_value in Enum.GetValues(typeof(Position)))
            Console.WriteLine(position_value.ToString());
            Console.ReadKey();
        }
    }
}
```

- 20. 关于上述定义的枚举 Position，以下计算的值是多少：
`int result = 2 * (int)Position.CEO;`
40
这段代码之所以可行，是因为枚举的底层等效值可以强制转换为整数值。

- 21. 创建一个名为 SalaryType 的枚举，包含 salaried 和 hourly 两个条目，其对应的整数值分别为 0 和 1。

```csharp
enum SalaryType { salaried = 0, hourly = 1 };
```

- 22. 创建一个名为 monthsOfTheYear 的枚举，从值 1 开始，表示一年中的月份（从一月到十二月），仅使用月份的前 3 个字母作为枚举条目。

```csharp
enum monthsOfTheYear { jan = 1, feb, mar, apr, may, jun, jul, aug, sep, oct, nov, dec };
```

- 23. 创建一个名为 VehicleTypes 的公共枚举，支持以下车辆类型：bicycle、motorbike、car、truck、boat、train、trailer、airplane。从值 20 开始，以 10 为增量枚举其内容。

```csharp
public enum VehicleTypes
{
    bicycle = 20, motorbike = 30,
    car = 40, truck = 50, boat = 60,
    train = 70, trailer = 80,
    airplane = 90
};
```

- 24. 为枚举中的项选择等效值的一个明显好处是什么？
一个关键好处是，你不需要保持枚举中项的顺序。例如，对于内容为 {male=1, female=2} 的枚举 Gender，如果我将其更改为 {female=2, male=1}，则对我的代码没有不良影响。但是，如果我有枚举 {male, female}，而有人将其更改为 {female, male}，那么分配给字段的值（这些值基于枚举中的位置确定）将会改变，所有使用枚举条目的代码都必须进行修改。

## 第 23 章。类型、装箱与拆箱

装箱和拆箱的概念简单但重要，是 C# 中的主题。装箱和拆箱利用 C# 提供的统一类型系统，使得可以使用诸如值类型和引用类型混合列表等功能。具体来说，本章介绍了涉及类型定义（值类型、引用类型）、内置祖先类 object 以及装箱和拆箱概念的练习。

| # | Question | Answer |
|---|---|---|
| 1 | 什么是类型？ | 类型是针对特定数据的一种具体“模板”。例如，int 类型适用于整数值，float 类型适用于浮点数，string 类型适用于字符串值。<br><br>这些“模板”对于编译器确定手头数据的许多方面是必要的，例如存储数据所需的内存量以及对所涉数据有效的数据操作/处理。<br><br>存在内置类型，也存在基于内置类型的用户定义类型。 |
| 2 | 什么是变量？ | 变量是类型的一个实例。例如，如果我们在代码中有以下声明：<br>int x01;<br>int x02;<br>int x03;<br>int x03;<br><br>我们告诉编译器，我们有三个名为 x01、x02 和 x03 的变量，它们的类型为 int。 |
| 3 | 什么是值类型？ | 值类型是变量直接包含其数据的类型。<br><br>(与引用类型相对) |
| 4 | 默认值<br>说明以下类型变量的默认值：<br>1. 引用类型<br>2. 数值类型<br>3. char 类型<br>4. 布尔类型 | 1. null<br>2. 0<br>3. '\0'<br>4. False |
| 5 | 值类型有哪些不同的类别？ | 值类型包括所有数值类型(int、uint、long、ulong、float、decimal 等)及其可空等效类型、char、bool、enum 和结构。 |
| 6 | 请解释什么是引用类型。 | 引用类型变量是指其值是对存储其所引用数据的内存位置的引用的变量；对于引用类型，所指向的数据始终是一个对象。<br><br>重述上述内容，我们可以说，引用类型变量并不是引用类型数据的实际容器，而是包含其所代表数据在内存中存储地址的变量。<br><br>简单来说，我们可以说“引用类型变量包含所引用数据的地址”。<br><br>下面是一个有助于进一步解释该概念的类比。假设我有 10 美元。如果我是值类型，我会把 10 美元放在口袋里。如果我是引用类型，我口袋里不会放 10 美元，而是一张纸条，上面写着 10 美元所在的地址；你需要实际去口袋里纸条上的地址取钱。<br><br>不过，就基本访问问题而言，当我使用变量名时，无论是值类型还是引用类型，C# 运行时都会为我完成获取 10 美元的工作，因此在引用类型的情况下，我不需要额外操作；编译器会为我完成。（可以将其视为编译器在内部执行两个步骤来为我获取引用类型的实际值：先取出包含所需值地址的变量，然后再从该地址获取值。）我们所处理的类型（引用类型或值类型）的性质在处理相等性问题时至关重要。例如，对于任何给定值类型的变量 a=2 和 b=4，对于问题 a==b（即 a 的值是否等于 b 的值），== 运算符会直接比较值 2 和 4 并给出相应结果（在此例中为 false）。在引用类型的情况下，如果我们有引用类型变量 x 和 y，并按如下方式赋值：x=object1 和 y=object1，那么问题 x==y 将返回 False！之所以会这样，是因为，延续引用类型变量是一张写有其所引用内容地址的纸条的类比，显然 x 和 y 是不同的纸条（即使上面写的内容相同）。现在，虽然有时我们确实想要“检查你是否在谈论同一张纸”，但更多时候，你真正想要比较的是纸上写的内容，即比较 x 和 y 所引用内容的值。因此，你必须使用所涉引用类型的特定比较器方法来比较引用类型所引用的值。关于字符串的特别说明：尽管字符串是引用类型，但它们对相等运算符的响应与值类型相同，因此对于给定的字符串 p=”Hello” 和 q=”Hello”，p==q 将返回 true。对 class String 对象使用相等运算符是因为 class String 重载了相等运算符。 |
| 7 | 列出不同的引用类型。 | 类、数组类型、接口、委托类型、字符串。 |
| 8 | “字符串是不可变的”这句话是什么意思？ | 这意味着字符串一旦创建就不会更改。如果你尝试修改字符串，实际发生的是创建了一个新字符串（即，旧字符串未被修改，而是由系统在适当的时候丢弃）。作为程序员的你，并未看到字符串在后台重新创建的过程，因为你是通过变量名引用字符串，而不是通过其已更改的内存位置。有关此主题的更多详细信息，请参见第 5 章。 |
| 9 | 什么是对象？ | 对象是给定类的一个实例。 |
| 10 | 获取类实例的过程称为什么？ | 对象实例化。 |
| 11 | 当说 C# 具有统一类型系统时是什么意思？ | 这意味着 C# 中的每种数据类型（无论是引用类型还是值类型）都有相同的最终祖先；更准确地说，是类 object（或 System.Object）。由于这种统一的祖先关系和多态性概念，C# 中的每种类型（包括值类型）都可以表示为类 System.Object（别名为 object）的对象。 |
| 12 | 装箱的概念是什么？ | 装箱的概念是 C# 将值类型作为类 object 的对象来表示的手段，而 class object 是 C# 中所有类型的最终祖先。 |
| 13 | 拆箱的概念是什么？ | 拆箱是指通过强制转换显式地将装箱类型转换回值类型的手段。 |
| 14 | 类 object 的方法 GetType() 有什么作用？ | 此方法用于识别已被强制转换为类 object 对象的对象的实际/真实类型。在拆箱对象时很有用，以便可以将对象转换回其原始类型。 |
| 15 | 预测以下代码作为程序一部分编译时的输出：float f1 = 79.55f; object o1 = f1; | 这是完全有效的代码；能够将 float 赋值给 object 类型的变量演示了装箱。装箱是隐式完成的。 |
| 16 | 编写一行代码，显示上一题中装箱的 float 的拆箱过程。这一行代码对 float 进行了拆箱： | |


```
float f2 = (float)01;
```

### 17. 我有以下变量：int a=2, float b=59.77F; string c="Hello!"。将它们全部放入一个 List<object> 实例中。

```csharp
using System;
using System.Collections.Generic;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2; float b = 59.77F; string c = "Hello!";
            List<object> everything = new List<object>();
            everything.Add(a);
            everything.Add(b);
            everything.Add(c);
        }
    }
}
```

注意：我们注意到，整数、浮点数和字符串（实际上任何其他对象类型）都可以毫无问题地放入类型为 object 的 List 中。但是，为了做到这一点，List<object> 必须对值类型进行装箱才能存储它们（隐式完成），因为 List<object> 是对象列表，而不是值类型列表。

### 18. 分别创建一个 List<int>、List<float> 和 List<string>。然后使用 foreach 循环，遍历上一题解决方案中的 List<object>，并将其中的每个项放入与其类型对应的 List<T> 列表中。

提示：使用 object 类的 GetType 方法来确定 List<object> 中每个对象的类。

```csharp
using System;
using System.Collections.Generic; // List<T> is defined in here
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2; float b = 59.77F; string c = "Hello!";
            List<object> everything = new List<object>();
            everything.Add(a);
            everything.Add(b);
            everything.Add(c);

            // now create the individual lists in this question
            List<int> intList = new List<int>();
            List<float> floatList = new List<float>();
            List<string> stringList = new List<string>();

            foreach (object x in everything)
            {
                string objectClass = x.GetType().Name;
                if (objectClass == "String") stringList.Add((string)x); // note the casting.
                if (objectClass == "Int32") intList.Add((int)x);
                if (objectClass == "Single") floatList.Add((float)x);
            }
            Console.ReadKey();
        }
    }
}
```

### 19. 简要描述类 ArrayList。

ArrayList 是比 List 更老的类，支持多种对象；在实践中，ArrayList 实际上就像 List<object>。

### 20. 使用 ArrayList 而不是 List<object> 重写上述练习 18 解决方案中的代码。

```csharp
using System;
using System.Collections; // ArrayList is defined in here
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            int a = 2; Single b = 59.77F; string c = "Hello";
            ArrayList everything = new ArrayList();
            everything.Add(a); everything.Add(b); everything.Add(c);

            List<int> intlist = new List<int>();
            List<float> floatlist = new List<float>();
            List<string> stringlist = new List<string>();

            foreach (object x in everything)
            {
                string objectClass = x.GetType().Name;
                if (objectClass == "String") stringlist.Add((string)x);
                if (objectClass == "Int32") intlist.Add((int)x);
                if (objectClass == "Single") floatlist.Add((float)x);
            }
            Console.ReadKey();
        }
    }
}
```

## 第 24 章. 类

C# 是一门面向对象的语言，因此类的概念是其基础。本章非常重要，因为它涵盖了类及其类型、类实例（对象）、类/对象成员可访问性、继承、多态及其他关键相关主题的练习。本章还探讨了 as 和 is 运算符以及 dynamic 类型。

请注意，本章的练习特别是应该按顺序完成，因为本章中后续练习通常建立在前面练习的基础上。

| 1. | 在 C# 中，什么是类？ |
|---|---|
| | 类是一种数据结构，可以将字段、方法、属性、常量、事件、结构、运算符、索引器、接口、枚举、委托以及其他类定义组合在一个单元中。类是动态创建的类实例的“模板”；这些实例称为对象。类支持继承的概念，这是一种机制，派生类通过该机制获得其父类的功能，并可根据需要增强继承的功能。 |

| 2. | 列出并定义类的潜在成员。 |
|---|---|
| | 1. 常量 – 与类关联的常量值（例如 Math.PI）<br>2. 字段 – 类或其实例的变量<br>3. 方法 – 类或其实例可以执行的独立代码块<br>4. 构造函数 – 在实例化类的实例或在引用类的任何实例或成员之前调用的方法<br>5. 析构函数 – 在类对象生命周期结束时自动运行的方法<br>6. 属性 – 具有类似字段语法的专用方法，用于读取/写入类或其实例的私有字段（例如 DateTime.Now）<br>7. 索引器 – 支持以类似数组的方式对类实例进行索引的代码<br>8. 事件 – 类或其实例可以生成的通知<br>9. 运算符 – 为所涉类重写内置运算符（如 +、-、*、/ 等）功能的方法<br>10. 类型 – 其他类、结构、接口、枚举或委托 |

注意：给定类不需要一次性包含所有这些成员。

| 3. | 在 C# 中，类可以定义在另一个类内部吗？ |
|---|---|
| | 可以。（在上面练习 2 的解答中已说明，类可以在其内部定义其他类。） |

| 4. | 解释“顶级”类的概念。 |
|---|---|
| | 顶级类只是指未在另一个类内部定义的类。（在上面练习 2 的解答中已说明，类可以在其内部定义其他类。）<br><br>本章中定义的所有类都是顶级类。 |

| 5. | 顶级类访问修饰符 |
|---|---|
| | 解释以下各顶级类访问修饰符的含义：1. public 2. internal<br><br>1. public – 所涉类可以被任何其他类访问<br>2. internal – 只能在定义它的程序集内以及由友元程序集访问（与 public 形成对比）（程序集的讨论超出了本书范围） |

| 6. | 创建名为 Vehicle 的 public 类的大纲。 |
|---|---|
| | |

```csharp
using System;

namespace PracticeYourCSharp
{
    public class Vehicle
    {
        // This is the new class. It is empty for now.
    }
    class Program
    {
        // This is the previously existing class Program...the new class and this
        // are happily co-existing in the same namespace.
        static void Main(string[] args)
        {
        }
    }
}
```

注意：观察新类在此示例中与其他类（类 `Program`）在同一命名空间内愉快共存。

### 7. 类成员可访问性修饰符

类的成员（即使所涉成员本身是类）有不同的可访问性修饰符可供选择。请解释以下可访问性修饰符的含义：

1. public
2. protected
3. private

1. public – 表示应用该修饰符的成员可以被任何位置的调用者访问，无论是来自类本身、其子类，甚至是不相关的类
2. protected – 该成员只能由其类的成员及其派生类直接访问
3. private – 表示应用该修饰符的项目只能由其类的成员直接访问（连派生类也不能）

注意：其他可访问性级别包括 internal 和 protected internal。这些超出了本书范围。

### 8. 向先前创建的 Vehicle 类添加以下字段：

1. 一个名为 license 的 protected 字符串
2. 一个名为 chassisNumber 的 protected 字符串
3. 一个名为 VehicleType 的 protected 枚举，类型为 VehicleTypes。该枚举定义如下：

```csharp
public enum VehicleTypes
{
    bicycle = 20, motorbike = 30,
    car = 40, truck = 50, boat = 60,
    train = 70, trailer = 80,
    airplane = 90
};
```

4. 一个名为 color 的 protected 字符串
5. 一个名为 numberOfWheels 的 protected ushort 字段

```csharp
public class Vehicle
{
    protected string license;
    protected string chassisNumber; // Vehicle identification number
    protected VehicleTypes VehicleType;
    protected string color;
    protected ushort numberOfWheels;
}
```

### 9. 当任何类中存在该特殊方法时，在创建类实例时会自动调用它，该方法的名称是什么？





它被称为构造函数。

### 10. 构造函数方法的作用是什么？

构造函数用于对新实例化的对象执行初始化操作。初始化参数可以在对象实例化时传递给构造函数。
除了初始化新实例化的对象外，如果需要，构造函数还可以在对象实例化时对程序的任何其他方面执行任何所需的操作；其功能不仅限于初始化对象。

### 11. 构造函数在对象生命周期的哪个时点被调用？

它在对象实例化时自动调用。

### 12. 在 C# 中，一个类最少可以有多少个构造函数？

一个类最少可以有 1 个构造函数，因为每个类必须至少有一个构造函数。如果你（程序员）没有为类定义任何构造函数，编译器会自动创建一个；编译器创建的构造函数称为默认无参构造函数，因为它是默认创建的，且不接受任何参数。

### 13. 构造函数可以重载吗？

可以，构造函数可以像任何其他方法一样重载。

### 14. 对于先前定义的类 Vehicle，其任何构造函数方法的名称是什么？

名为 Vehicle 的类的构造函数名称为 Vehicle。构造函数方法始终与类本身具有相同的名称。构造函数是唯一与其所在类具有相同名称的方法。

### 15. 构造函数的返回类型是什么？

构造函数根本没有返回类型（甚至不包括 void）。

### 16. 什么是无参构造函数？

无参构造函数是不接受任何参数的构造函数。当对象在不传递任何参数的情况下实例化时，它会被调用。例如，我们可以有如下内容：

```csharp
Vehicle v01 = new Vehicle(); // Example of instantiation using a parameterless constructor;
// No parameters passed in the braces.
```

程序员可以创建无参构造函数，也可以将其留给编译器隐式处理（对于我们的类 Vehicle，编译器创建了构造函数），但编译器仅在程序员未为该类定义任何构造函数时才会这样做。

### 17. 定义并描述什么是隐式/默认无参构造函数。

这是一个构造函数，仅当类没有任何程序员定义的构造函数时，才由编译器自动创建。以我们先前创建的类 Vehicle 为例，我们没有为它定义任何构造函数，由于没有定义，编译器隐式地为该类创建了一个，因此我们能够实例化类 Vehicle 的对象。默认无参构造函数的特征/行为如下：

- 它不接受任何参数。
- 它的可访问性级别为 public。
- 此构造函数将类中的不同类型设置为其默认值
- 它会在自身函数体运行前调用其父类的无参构造函数；如果父类没有该构造函数，代码将无法编译。

应当理解，在 C# 中，对象的创建会触发其构造函数在自身函数体运行前调用其父类的无参构造函数（除非子类的构造函数指定了调用父类的另一个构造函数）。父类的构造函数又会调用其自身父类中的指定构造函数（无参构造函数是默认值），如果其自身父类中有指定构造函数，以此类推，直到继承层次结构的顶部。

请注意，一旦你为给定类定义了构造函数，编译器就期望为该类创建的任何对象都需要调用程序员定义的构造函数之一。例如，如果你只为类 Vehicle 定义了以下构造函数：

```csharp
public Vehicle(string vehicleColor)
{
  color = vehicleColor;
}
```

那么你 *不能* 执行以下对象实例化：

```csharp
Vehicle vehicle01 = new Vehicle();
```

你无法这样做的原因是，一旦你为类定义了至少一个构造函数，编译器就不会为你创建默认构造函数（默认无参构造函数）。但是，你可以自由创建自己的无参构造函数。

### 18. 就先前创建的类 Vehicle 而言，如果你没有为该类定义构造函数，新实例化的 Vehicle 实例的对象字段 numberOfWheels 和 color 将具有什么值？

numberOfWheels 将具有值 0
color 初始化为 null。

这些值的原因是 C# 默认将对象中的字段初始化为其各自给定类型的默认值，数值类型的默认值为 0，字符串的默认值为 null。

### 19. 为类 Vehicle 编写一个公共无参构造函数的代码。此代码不需要执行任何操作。

```csharp
public Vehicle()
{
}
```

### 20. 关键字 this 是什么意思，如何使用？

关键字 this 意为“我们当前正在处理的这个对象”。它在方法内用于引用对象本身。以下是使用 this 的几个场景：

**场景 1：字段/参数消歧**

例如，如果我有一个类 Car，其中定义了字段 color，如下所示：

```csharp
class Car
{
    protected string color;
}
```

如果该类有一个方法 SetColor(string color){...}，其功能是设置 Car 对象的字段 color，则会出现问题，因为方法声明中的参数名与类本身中的字段名匹配。你看，我们不能说：

```csharp
SetColor(string color)
{
    color = color;

    // Our intent is that the 1st color here is the object field color and the 2nd color
    // the parameter passed to the method. The compiler however can't tell which is which.
}
```

这样的语句会让编译器感到困惑，因为它不确定等式两边引用的是哪个字段或变量 color，因为它必须提出问题“我正在处理哪一个，是对象中的字段还是方法声明中的参数”？

因此，我们使用 this 来进行消歧，并将方法重写如下：

```csharp
SetColor(string color)
{
    this.color = color; //says object field color (on the left) = value of passed parameter color
}
```

**场景 2：从其自身类的方法传递对象**

有时，实例方法需要将其所属的对象实例本身传递给另一个方法。请记住，当前对象将自身称为 this。对象传递的方式可以在下面的示例代码片段中看到：

```csharp
sendMeElsewhere()
{
    sendOff(this);
}
```

**场景 3：调用重载构造函数**
存在需要从同一类的另一个构造函数内部访问类的构造函数的场景。在这种情况下，this 就会发挥作用。我们将在本章后面的练习中看到这个概念。

### 21. 解释重载构造函数的用途。

这就像重载任何方法一样；你希望有一个重载构造函数，以便容纳你在实例化时选择用于初始化对象的不同输入值和输入值类型。例如，如果我有一个类 Person，其中包含名为 lastName、firstName 和 age 的字段，我可以例如有以下构造函数：

```csharp
public Person(string lastName, string firstname);
public Person(string lastName, int age);
public Person(string lastName, string firstname, int age);
```

第一个构造函数将在实例化 Person 类对象的代码在对象创建时仅持有字段 lastName 和 firstName 的值时使用。在第二种情况下，也许只有字段 lastName 和 age 的值可用。在第三种情况下，对象创建时持有所有三个字段的值。

请注意，这些理由并非详尽无遗。

### 22. 创建一个构造函数来输入并设置先前定义的类 Vehicle 的所有字段。

```csharp
public Vehicle(string license, string chassisNumber, VehicleTypes VehicleType, string color, ushort numOfWheels)
{
    this.license = license; //note the use of the keyword this (explained earlier)
    this.chassisNumber = chassisNumber;
    this.VehicleType = VehicleType;
    this.color = color;
    numberOfWheels = numOfWheels;
}
```

### 23. 向类 Vehicle 添加一个名为 SetLicense 的公共方法。该方法应设置字段 license。该方法的返回类型应为 void。

```csharp
public void SetLicense(string license)
{
    this.license = license;
}
```

### 24. 向类 Vehicle 添加一个名为 SetChassisNumber 的公共方法。该方法应设置字段 chassisNumber。该方法的返回类型应为 void。

```csharp
public void SetChassisNumber(string chassisNumber)
{
    this.chassisNumber = chassisNumber;
}
```

### 25. 在 Vehicle 类的无参构造函数中，添加一行打印 “I am a Vehicle！”。

```csharp
public Vehicle()
{
    Console.WriteLine("I am a Vehicle!");
}
```

### 26. 在 Main 中，创建类 Vehicle 的一个实例，将其命名为 v01。使用无参构造函数进行实例化。控制台的输出是什么？

（此处仅显示方法 Main）

```csharp
static void Main(string[] args)
{


Vehicle v01 = new Vehicle();
Console.ReadKey();
}
输出为："I am a Vehicle!"，这是无参数构造函数所编码执行的操作。

### 27. 如果类中存在一种特殊方法，它会在该类对象生命周期结束时被调用，该方法的名称是什么？它被称为析构函数。

### 28. 对于名为 Vehicle 的类，析构函数的方法声明是什么？~Vehicle()

### 29. 析构函数是如何被调用的？它不会被你的代码直接调用，而是由垃圾回收器在对象生命周期结束时调用。注意：在本书中，我们不会进一步探讨析构函数，因为该主题超出了本书的范围，此外，系统会自然处理对象的销毁；只有在对象销毁前需要执行特定操作时（例如，我们可能希望将该对象生命周期的结束记录到文件中），才会定义析构函数。

### 30. 在 C# 中，继承的概念是什么？继承是 C# 的一项特性，通过该特性可以将一个类指定为另一个类（称为“父类”）的后代。凭借这一特性，子类“继承”了其父类的所有组件。子类通常可以自由修改或覆盖不希望保留的继承内容，并添加额外功能。

### 31. 多重继承的概念是什么？多重继承是某些计算机语言中的一项特性，通过该特性，一个给定的类可以拥有多个父类，从而继承所有父类的组件。

### 32. C# 中如何实现多重继承？C# **不支持** 多重继承。它仅支持单继承，即一个类只能有一个父类。然而，接口的概念似乎可以产生与多重继承类似的效果。我们将在后续章节中探讨接口的概念。

### 33. （子类创建）创建一个名为 Car 的公共类的大纲，该类是先前创建的类 Vehicle 的子类。public class Car : Vehicle { }

### 34. 编写一个程序，实例化先前定义的 Car 类的一个名为 car01 的对象。观察并解释代码的输出。

### 35. 在什么情况下使用关键字 base？
关键字 **base** 在以下情况下使用：

- 1. 子类中的构造函数可以使用它来调用其父类中所选的构造函数。
- 2. 子类中的方法可以使用它来调用其父类中同名的方法，该方法已被子类使用关键字 **new** 隐藏或使用关键字 **override** 重写。
- 3. 关于这些的练习将在后面看到。

### 36. 以下代码有什么问题？
```
using System;
namespace PracticeYourCSharp
{
public class A
{
public A(int x)
{
return;
// Here we have defined a constructor which is not parameterless for this class.
}
}
public class B:A
{
}
class Program
{
static void Main(string[] args)
{
B obj1 = new B();
}
}
}
```
（首先请注意，类 A 具有一个带参数的构造函数，而类 B 只有默认的无参数构造函数）

简而言之，问题在于父类 A 中没有可供其子类 B 的构造函数调用的构造函数（B 拥有编译器创建的默认无参数构造函数）。问题的详细解释如下。

如前所述，一旦程序员为类定义了构造函数，编译器就不再负责为该类提供无参数构造函数。因此，本示例中的类 A 没有无参数构造函数。这本身并没错，但在此示例中，它是问题的一部分。我们还知道，当创建给定类的对象时，该对象的构造函数默认会尝试调用其父类的无参数构造函数。在上面给出的代码示例中，问题在于当实例化类 B 的对象时，类 A 中没有可供调用的无参数构造函数。

### 37. 解决前一题中代码无法编译的问题的方法是什么？
最直接的解决方案是在父类中创建一个无参数构造函数。

### 38. 找出以下代码的问题并提出修复方法。
```
using System;
namespace PracticeYourCSharp
{
public class A
{
public A(int x)
{
return;
}
}
public class B:A
{
    public B(string y)
    {
        return;
    }
}
class Program
{
    static void Main(string[] args)
    {
        B obj1 = new B("ABCD");
    }
}
}
```
问题与前一道练习相同；为类 B 创建的构造函数正在尝试调用其父类的无参数构造函数，但父类并没有一个！（在上一题中，是类 B 的默认无参数构造函数在其父类中没有可调用的构造函数；在本题中，是程序员定义的构造函数在其父类中没有可调用的构造函数；如所述，问题与前一道练习相同）。

潜在的解决方案包括以下内容：

在父类中创建一个无参数构造函数

或

让子类中的构造函数使用关键字 base 显式调用其父类中的一个构造函数（本示例中父类只有一个构造函数），如下所示：

```
public B(string y):base(77) //specifying which particular constructor to call in the parent...
{
    return; //by using the keyword base
}
```

请注意，在本示例中，父类的构造函数期望一个整数（在此例中我们知道它并未使用），因此我们只是传递了任意数字，在此例中为 77。

### 39. 了解 protected 的工作原理
将以下两行代码添加到类 Program 的方法 Main 中。尝试编译并运行程序，并对你的观察进行评论。
```
Console.WriteLine("Vehicle type:{0}", car1.VehicleType);
Console.WriteLine("numberOfWheels:{0}", car1.numberOfWheels);
```
代码将**无法**编译。原因是类成员 VehicleType 和 numberOfWheels 在其原始类中声明为 protected，因此只能直接从其原始类的方法或其原始类的派生类中访问；这里的问题是，我们试图从一个类（Program）的方法（Main）中访问它们，而该类既不是类 Vehicle 也不是其派生类！

解决方案是在类 Vehicle 或类 Car 中创建公共方法或属性（将在后续章节中介绍），以返回我们感兴趣的值。另一个解决方案是将相关字段设为公共；然而，这不是首选方案，因为最佳编程实践倾向于字段可见性应尽可能窄。

### 40. 为类 Vehicle 编写单独的公共方法，以返回以下每个字段：

- 1. license
- 2. chassisNumber
- 3. VehicleType
- 4. color
- 5. numberOfWheels

将这些方法添加到类 Vehicle 中。

```
public string GetLicense() {return(license);}
public string GetChassisNumber() {return(chassisNumber);}
public VehicleType GetVehicleType() {return (VehicleType);}
public string getColor() {return (color);}
public ushort getNumberOfWheels(){return (numberOfWheels);}
```




### 41. 对于先前声明的对象 car01，在 Main 中编写代码，使用前一练习中定义的方法打印其字段 VehicleType、numberOfWheels 和 color。
解释程序的输出。
向 Main 中添加以下代码行：

```
Console.WriteLine("Vehicle type={0}", car01.GetVehicleType());
Console.WriteLine("number Of Wheels={0}", car01.GetNumberOfWheels());
Console.WriteLine("color={0}", car01.GetColor());
```

#### 输出

I am a Vehicle!
Vehicle type=0
numberOfWheels=0
color=

#### 解释

输出的原因如下：
第 1 行：这是因为调用了父类的无参构造函数（这在练习 34 的解答中已解释）。
第 2 行：当没有显式初始化字段时，C# 会将字段初始化为其默认值。VehicleType 是枚举，它被初始化为值为 0 的枚举元素；如果没有定义值为 0 的元素，则枚举变量被初始化为值 0（参见枚举章节）。
第 3 行：如果没有显式初始化，数值将初始化为其默认值：0。
第 4 行：同样，如果没有显式初始化，字符串字段将初始化为 null，因此不会打印任何值。
注：请注意，由于继承，类 Car 的对象已继承其父类的方法，并将其作为自己的方法使用。

### 42. 为类 Car 创建一个无参构造函数。使其将枚举字段 VehicleType 设置为值 car，并将字段 numberOfWheels 设置为 4。然后创建类 Car 的实例 car01，并打印与练习 41 中相同的字段。
解释程序的输出。

```
public class Car : Vehicle
{
    //... other parts of the class here ...

    public Car() // Constructor
    {
        VehicleType = VehicleTypes.car;
        numberOfWheels = 4;
    }
}
```

Main 与前一练习相同。

#### 输出

I am a Vehicle!
Vehicle type=car
numberOfWheels=4
color=

#### 解释

输出的原因如下：我们在本练习中刚刚定义的类 Car 的无参构造函数（在前一练习中，由于我们没有为 Car 显式创建构造函数，编译器为我们创建了一个）被调用了。
输出的逐行分析如下：
第 1 行：现在确实正在调用该类的无参构造函数。但是，它在自身运行之前先调用了其父类的无参构造函数。父类的构造函数打印出字符串 "I am a Vehicle!"。
第 2 行：我们在类 Car 的构造函数中将 VehicleType 初始化为 VehicleTypes.car。
第 3 行：我们在构造函数中将 numberOfWheels 初始化为 4。
第 4 行：字符串字段 color 初始化为 null，因此没有可打印的内容。
请在 IDE 中单步执行此代码以观察代码运行的顺序；通过这样做，您将看到当类 Car 对象的构造函数被调用时，构造函数会先调用其父类的无参构造函数。

### 43. 重载构造函数

为类 Car 创建一个构造函数，该构造函数接受以下字段的值作为参数：chassisNumber、license 和 color。之后，使用此新构造函数创建类 Car 的实例 car02，给出您选择的输入值，然后使用练习 40 中定义的方法打印对象 car02 的所有字段。
解释程序的输出。

```csharp
public class Car : Vehicle
{
    // other code...

    public Car(string chassisNumber, string license, string color)
    {
        // This is the new constructor
        this.chassisNumber = chassisNumber;
        this.license = license;
        this.color = color;
    }
}
```

在 Main 中，我们有以下代码：

```csharp
Car car02 = new Car("VIN11111232","DRV0123A3432","blue");
Console.WriteLine("Vehicle type={0}", car02.GetVehicleType());
Console.WriteLine("Number Of Wheels={0}", car02.GetNumberOfWheels());
Console.WriteLine("color={0}", car02.GetColor());
Console.WriteLine("license={0}", car02.GetLicense());
Console.WriteLine("chassisNumber={0}", car02.GetChassisNumber());
```

#### 输出

I am a Vehicle!
VehicleType=0 <- 我们刚刚使用的构造函数从未初始化此项
number Of Wheels=0 <- 与上述原因相同
color=blue
license=DRV0123A3432
chassisNumber=VIN11111232

### 44. 如何在实例化对象时阻止调用父类的构造函数？

无法阻止调用父类的构造函数。但是，以下是一些可以减轻此运行/调用影响的潜在方法：

- 1. 确保父类没有功能性的无参构造函数，可以通过给父类的无参构造函数一个空函数体来实现。

- 2. 调用父类的另一个具有空函数体的构造函数。当你这样做时，编译器会说：“好吧，你已经调用了一个父类构造函数，所以我不必再调用默认构造函数了”。

所选的构造函数通过在子类构造函数中添加 :base(parameters) 来调用。
此调用在子类构造函数的标题行中完成，例如，
public Car():base() // Constructor
{
    // This particular example explicitly calls the parameterless constructor of the parent
    // class; the keyword base in this context refers to the constructor of the parent class
}

- 3. 在自己的构造函数中覆盖所有祖先类构造函数的功能。

### 45. 从同一类的另一个构造函数中调用重载构造函数

修改练习 43 中类 Car 的构造函数，以将字段 VehicleType 和 color 设置为先前创建的无参构造函数中的值（参见练习 42）。通过从正在修改的构造函数中调用类 Car 的无参构造函数来实现此目的，因为我们知道无参构造函数已经设置了这些特定字段。使用此新构造函数创建类 Car 的实例 car02，并打印 car02 的所有字段。解释程序的输出。提示：this()

```
public class Car : Vehicle
{
    < other previously written code...>
    public Car(string chassisNumber, string license, string color):this()
    {
        this.chassisNumber = chassisNumber;
        this.license = license;
        this.color = color;
    }
}
```

在 Main 中，我们有：

```
Car car02 = new Car("VIN111111232", "DRV0123A3432", "blue");
Console.WriteLine("Vehicle type={0}", car02.GetVehicleType());
Console.WriteLine("number Of Wheels={0}", car02.GetNumberOfWheels());
Console.WriteLine("chassisNumber={0}", car02.GetChassisNumber());
```

输出
I am a Vehicle!
VehicleType=car
number Of Wheels=4
color=blue
license=DRV0123A3432
chassisNumber=V111111232

输出符合预期。

#### 解释

与其将代码行：
VehicleType = VehicleTypes.car;
numberOfWheels = 4;
（这些代码已存在于无参构造函数中）复制到此构造函数，不如直接通过使用 :this(<constructor parameters>) 增强构造函数，从另一个构造函数中调用已有此代码的无参构造函数。

请在 IDE 中单步执行代码，以更好地了解代码运行的顺序。您将看到，当调用此构造函数时，在运行其自身主体之前，它首先会调用我们通过 :this(<constructor parameters>) 请求的另一个构造函数。无论我们调用哪个构造函数，都可以观察到它在自身运行之前首先会调用父类的无参构造函数。

### 46. 创建一个名为 Motorcycle 的类，作为类 Vehicle 的子类。
为其提供一个无参构造函数，将字段 VehicleType 设置为值 motorbike。构造函数还应将字段 numberOfWheels 设置为值 2。

```
public class Motorcycle : Vehicle
{
    public Motorcycle() // Constructor
    {
        VehicleType = VehicleTypes.motorbike;
```



numberOfWheels = 2;
} }

47. 创建一个名为 Train 的类，作为 Vehicle 类的子类。为其创建一个构造函数，将字段 VehicleType 设置为值 Train。

```
public class Train : Vehicle
{
    public Train()
    {
        VehicleType = VehicleTypes.train;
    }
}
```

### 48. 类修饰符

解释以下每个类修饰符的含义：

- 1. abstract
- 2. sealed
- 3. static
- 4. partial

- 1. abstract – 一个我们希望不可实例化的类。其成员可能完全定义，也可能未完全定义，但是，即使是已定义的成员也不能被调用。只有抽象类的非抽象子类才能被直接实例化
- 2. sealed – 不能从该类派生出任何其他类。（即它不能有子类）
- 3. static – 该类不能被实例化；它的任何成员都作为类成员被调用
- 4. partial – 表示该类的部分定义在其他文件中
- 读者应注意，类修饰符和类访问修饰符（参见练习 5 和 7）是配合使用的。

### 静态类

49. 类的实例成员和静态成员有什么区别？

类的实例成员只能在类的实例（已实例化的对象）上调用；而静态成员则是相对于类本身调用的；也就是说，静态成员在不引用任何对象的情况下操作。让我们以同时具有实例方法和静态方法的类 Int32 为例。静态方法 Int32.Parse(String) 是相对于类调用的，例如 int int01 = Int32.Parse("5080"); 如您所见，该方法是相对于类名 Int32 调用的。另一方面，同一个类的实例方法 ToString 必须针对给定的对象实例调用，形式为 <instance>.ToString()；也就是说，这个特定的方法必须相对于类 Int32 的一个实例 <instance> 来调用。例如，要为上面的对象实例 int01 调用它，我们必须以 int01.ToString() 的形式调用；

50. 如果我不希望一个类可被实例化，但希望其成员可用，我应该给该类添加什么类修饰符？

使用类修饰符 static。以内置静态类 Math 的定义为例，了解静态类。

51. 创建一个名为 Volume 的静态类，包含以下静态方法，用于计算各自同名几何对象的体积：

- Sphere，以球体半径为参数。
- Cube，以正方体边长为参数。
- Cone，以圆锥体半径和高度为参数。
- Cylinder，以圆柱体半径和高度为参数。

这些方法都应返回 double 类型的值。

```
public static class Volume
{
    static public double Sphere(float radius)
    {
        return ((4.0 / 3.0) * Math.PI * Math.Pow(radius, 3));
    }
    static public double Cube(float x)
    {
        return(Math.Pow(x,3));
    }
    static public double Cone(float r, float h)
    {
        return (((float)1/(float)3) * (Math.PI) * r*r*h));
    }
    static public double Cylinder(float r, float h)
    {
        return (Math.PI * r * r * h);
    }
}
```

52. 测试上面创建的静态类 Volume，针对以下对象：
- 1. 半径为 40,000 的球体
- 2. 边长为 2.5 的正方体
- 3. 半径为 50 且高度为 50 的圆锥体
- 4. 半径为 50 且高度为 25 的圆柱体
打印结果。
（将代码放入 Main 方法中。）

```
// We show only Main below.
static void Main(string[] args)
{
    double sphereVolume = Volume.Sphere(40000);
    double cubeVolume = Volume.Cube(2.5F);
    double coneVolume = Volume.Cone(50, 50);
    double cylinderVolume = Volume.Cylinder(50, 25);
    Console.WriteLine("{0}\n{1}\n{2}\n{3}\n", sphereVolume, cubeVolume,
    cylinderVolume);
    Console.ReadKey();
}
```

53. 创建一个名为 Circle 的静态类，定义名为 Area、Diameter 和 Circumference 的静态方法，用于计算给定半径的各自同名值（面积、直径、周长）。这些方法都应返回 double 类型的值。

```
public static class Circle
{
    public static double Area(double radius) { return (Math.PI * radius * radius); }
    public static double Diameter(double radius) { return (2 * radius); }
    public static double Circumference(double radius) { return (2 * Math.PI * radius); }
}
```

54. 使用上面创建的静态类，打印半径为 2 和 12 的圆的面积、周长和直径，保留两位小数。

```
using System;
// put the static class defined above here
class Program
{
    static void Main(string[] args)
    {
        double r=2; // The radius
        Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
        {1:0.00},{2:0.00},{3:0.00} respectively", r, Circle.Area(r),
        Circle.Diameter(r), Circle.Circumference(r));
        r=12; // The second radius
        Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
        {1:0.00},{2:0.00},{3:0.00} respectively", r, Circle.Area(r),
```

(6.0) 使用表达式体方法重写上面练习 51 和 52 中的类方法代码，并在 Main 中使用字符串插值进行输出。另外，为 System.Console 使用 using static 语句。

```
public static class Volume
{
    static public double Sphere(float radius) => (4.0/3.0) * Math.PI * Math.Pow(radius, 3);
    static public double Cube(float x) => Math.Pow(x,3);
    static public double Cone(float r, float h) => ((float)1/(float)3) * (Math.PI) * r*r*h;
    static public double Cylinder(float r, float h) => Math.PI * r * r * h;
}
```

确保将以下行添加到 using 指令列表中：
using static System.Console;

Main 如下所示。

```
static void Main(string[] args)
{
    double sphereVolume = Volume.Sphere(40000);
    double cubeVolume = Volume.Cube(2.5f);
    double coneVolume = Volume.Cone(50, 50);
    double cylinderVolume = Volume.Cylinder(50, 25);
    WriteLine($"{sphereVolume}\n{cubeVolume}\n{coneVolume}\n{cylinderVolume}\n");
    Console.ReadKey();
}
```

(6.0) 使用表达式体方法重写上面练习 53 和 54 中的类方法代码，并在 Main 中使用字符串插值进行输出。为 System.Console 使用 using static 语句。

```
using System;
using static System.Console;
```

```
public static class Circle
{
    public static double Area(double radius) => Math.PI * radius * radius;
    public static double Diameter(double radius) => 2 * radius;
    public static double Circumference(double radius) => 2 * Math.PI * radius;
}
```

```
class Program
{
    static void Main(string[] args)
    {
        double r=2; // The radius
        WriteLine($"The area,circumference,diameter of a circle of radius {r} is {Circle.Area(r):0.00},{Circle.Diameter(r):0.00},{Circle.Circumference(r):0.00} respectively");
        r=12; // The second radius
        WriteLine($"The area,circumference,diameter of a circle of radius {r} is {Circle.Area(r):0.00},{Circle.Diameter(r):0.00},{Circle.Circumference(r):0.00} respectively");
        Console.ReadKey();
    }
}
```

修改 Circle 类，使其不再是静态类。
它还应有以下修改：

- 1. 一个构造函数，将传入的半径值保存到名为 radius 的私有 double 类型字段中。
- 2. 它应有一个名为 getRadius 的方法，返回 radius 的值。
- 3. 它应有一个名为 setRadius 的方法，设置 radius 的值。
- 4. 修改该类的现有方法，使其从私有字段 radius 获取半径，而不

```
public class Circle
{
private double radius;
public double Area()
{return (Math.PI * radius * radius);}
public double Diameter()
{return (2 * radius);}
public double Circumference()
{return (2 * Math.PI * radius);}
public void setRadius(double r)
{radius = r;}
public double getRadius()
{return (radius);}
public Circle(double r)
{radius = r;}
}
```

58. 使用修改后的 Circle 类实例化一个半径为 2 的对象和另一个半径为 4 的对象。打印这些对象的面积、周长和直径，保留两位小数。

```
using System;
// /*put the class definition here*/
class Program
{
static void Main(string[] args)
{
Circle circle01 = new Circle(2);
Circle circle02 = new Circle(4);
Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
\n{1:0.00}\n{2:0.00}\n{3:0.00} respectively.", circle01.getRadius(),
circle01.Area(), circle01.Circumference(), circle01.Diameter());
Console.WriteLine("The area,circumference,diameter of a circle of radius {0} is
\n{1:0.00}\n{2:0.00}\n{3:0.00} respectively.", circle02.getRadius(),
circle02.Area(), circle02.Diameter(), circle02.Circumference());
Console.ReadKey();
}
}
```

### 59. 多态性

如前所述，类 Car 是类 Vehicle 的子类。如果我们有一个 Car 类的对象 car01，请解释为什么编写以下代码是有效的：

```
Vehicle v01 = car01;
```

该代码之所以有效，是因为它是多态性的一个特性。多态性是面向对象编程的一个特征。多态性的一个特征是，子类的对象可以赋值给与其任何祖先类相同类型的变量。

### 60. 成员修饰符

以下每个成员修饰符关键字是什么意思？

- 1. virtual
- 2. abstract
- 3. override
- 4. new
- 5. sealed
- 6. static

- 1. virtual – 虚拟成员是指可以在子类中被重写的成员（可以将此关键字理解为“如果你愿意，你有权在子类中重写此成员”）。被重写的成员版本现在是属于重写类及其子类的版本。
- 2. abstract – 抽象成员是指未实现的成员（例如抽象方法在方法体中只有分号），并且它 *必须* 在每个非抽象子类中被重写。
- 3. override – 这是一个用于重写继承的 *virtual*、*abstract* 或 *override* 成员的关键字（即，你可以重



override 一个已被重写的成员，沿着类层次结构向下) 成员。

- new – 允许派生类“隐藏”出现在基类中的成员。解释修饰符 new 作用的另一种方式是，它有助于在派生类中重用成员（对于方法，可以说它有助于重用方法签名）。你看，就基类而言，如果它没有将成员标记为 virtual，则并不打算让其被重写；new 帮助绕过基类设定的这一限制。但是，如果我们使用基类的变量来访问相关的派生类对象（通过多态性实现，参见练习 59），那么应用于派生类对象的将是基类的原始成员。这与使用 override 关键字重写的虚拟成员的处理方式不同，因为对于重写的成员，无论如何访问相关对象，在派生类对象上执行的将是派生类中使用 override 关键字创建的成员。

- sealed – 表示相关成员不能在派生类中被重写。此关键字只能应用于继承的虚拟成员的重写（意味着 sealed 和 override 两个关键字会同时出现在同一个成员上）。不过请注意，密封成员仍可使用 new 关键字进行隐藏。

- static – 表示相关成员属于类型本身，而不属于实例。例如 String.Equals(string, string) 相对于类 String 存在，而不是相对于类实例中的副本。

注意：并非所有这些修饰符都适用于每种潜在的成员类型。不过，它们都适用于方法。

61. 当说关键字 new 应用于与基类中方法具有相同签名的方法时仅“隐藏”了基类中的方法，这是什么意思？

关键字 new 只是在通知编译器，我们正在派生类中创建一个与基类中方法具有相同签名的方法，并且就此派生类及其自身的后代类的对象而言，适用于它们的方法版本是使用关键字 new 创建的那个版本。

但是，基类从未打算让该方法被重写，否则它会将方法标记为 virtual。使用关键字 new 进行这种“重写”的含义是，当使用关键字 new 隐藏了基类方法的派生类的对象，由声明为基类类型的变量访问时（这是通过多态性实现的，参见练习 59），C# 实际上会使用适用于基类的方法版本，而不是派生类中使用关键字 new 创建的方法。另一方面，在对象由基类变量访问的相同访问场景下，对于虚拟方法，C# 会确保检查该方法是否已为派生类重写；它将运行这个被重写的方法版本。

此处描述的现象将在后续练习中观察到。

62. 鉴于上述解释，既然很明显 new 并不绝对重写父类中的方法，为什么还想使用关键字 new 呢？

使用 new 的一个原因仅仅是：在设计父类时，父类中的方法未被定义为虚拟方法，而你确实需要使用该方法签名来实现更适合派生类的功能，且出于各种原因，无法将基类中的方法更改为带有 virtual 修饰符。

### 抽象类

63. 什么是抽象类？

抽象类是以下之一：
- 一个类，其中某些预期的实现（方法等）未被实现，因此该类本身及这些不完整的组件已被明确标记为 abstract。此类抽象组件仅是占位符，旨在在派生类中完成。或
- 一个类，希望它本身根本不被实例化，而只有从它派生的类可以被实例化（请注意，类的所有组件可能都已完全实现，但我们选择将类标记为 abstract）。

一旦类中的任何组件被标记为 abstract，则该类本身必须标记为 abstract。

64. 实例化抽象类对象的步骤是什么？
抽象类不能直接实例化。
只有抽象类的非抽象派生类（按定义不会有任何抽象组件）才能被实例化。

65. 抽象类有什么用？
抽象类是一个类，它要求在子类可用之前，必须在其子类中定义某个强制性的组件集。通过这样做，抽象类为其派生类强制要求一定的最小实现。
例如，如果我们有一个名为 Shape 的类，并希望从中派生表示正方形、圆形、三角形、五边形和六边形的类，并希望确保程序员为派生子类提供计算周长和面积的方法，那么在类 Shape 中定义用于计算周长和面积的抽象方法这一行为，将迫使任何从 Shape 派生的非抽象类实现计算周长和面积的方法。

66. 写一行代码，定义一个名为 square 的抽象方法，它接受 float 作为输入并返回 float。

```csharp
public abstract float square(float x);
```

请注意，抽象方法不像其他方法那样有方法体，方法声明后只写一个分号即可。

67. 定义一个名为 Shape 的公共抽象类。我们将把它用作表示等边多边形的子类的父类。确保该类具有以下特性：
- 一个名为 length 的受保护字段，类型为 double，用于存储形状的长度/半径。
- 一个名为 GetSideLength 的公共方法，可以返回存储的 length 字段的值。
- 一个构造函数，仅将长度/半径存储到字段 length 中。
- 一个名为 Area 的公共抽象方法，用于支持面积计算。
- 一个名为 Perimeter 的公共抽象方法，用于支持周长/圆周长计算。

```csharp
public abstract class Shape
{
    protected double length;
    protected abstract double Area();
    public abstract double Perimeter();
    public double GetSideLength(){return(length);}

    public Shape(double length)
    { // constructor
        this.length = length;
    }
}
```

68. 定义先前创建的类 Shape 的以下非抽象子类（为方便起见，给出了每个类的面积和周长公式）：
- 圆形 Circle：(面积 = πr²；周长 = 2 πr)
- 三角形 Triangle：(等边三角形面积 = √3/4 * length²；周长 = length * 3)
- 正方形 Square：(面积 = length²；周长 = length * 4)
- 五边形 Pentagon：(面积 = 1.720477401 * length²；周长 = length * 5)
- 六边形 Hexagon：(面积 = 2.598076211 * length²；周长 = length * 6)

各类的构造函数应简单地调用其父类的构造函数。
提示：使用关键字 override 重写父类的 Area 和 Perimeter 方法。

```csharp
public class Circle : Shape
{
    public override double Area()
    {
        return (Math.PI *
        Math.Pow(length, 2));
    }
    public override double Perimeter()
    {
        return(this.Circumference());
    }
    public double Circumference()
    {
        return (2 * Math.PI * length);
    }
    public Circle(double x): base(x){
    }
}
```

```csharp
public class Triangle : Shape
{
    public override double Area()
    {
        return((Math.Sqrt(3)/(float)4) * length*length);
    }
    public override double Perimeter()
    {
        return (length * 3);
    }
    public Triangle(double x): base(x){
    }
}
```

```csharp
public class Square : Shape
{
    public override double Area()
    {
        return (length * length);
    }
    public override double Perimeter()
    {
        return (length * 4);
    }
    public Square(double x): base(x){
    }
}
```

```csharp
public class Pentagon : Shape
{
    public override double Area()
    {
        return(1.720477401 *
        Math.Pow(length,2));
    }
    public override double Perimeter()
    {
        return (length * 5);
    }
    public Pentagon(double x): base(x){
    }
}
```

```csharp
public class Hexagon : Shape
{
    public override double Area()
    {
        return(2.598076211 * Math.Pow(length, 2));
    }
    public override double Perimeter()
    {
        return (length * 6);
    }
    public Hexagon(double x): base(x){
    }
}
```

69. (6.0) 在适当的地方，使用表达式体方法重写前一个练习中定义的类中的方法。

```csharp
public class Circle : Shape
{
    public override double Area() => Math.PI * Math.Pow(length, 2);
    public override double Perimeter() => this.Circumference();
    public double Circumference() => 2 * Math.PI * length;
    public Circle(double x): base(x){
    }
}
```

```csharp
public class Triangle : Shape
{
    public override double Area() => (Math.Sqrt(3)/(float)4) * length*length;
    public override double Perimeter() => length * 3;
    public Triangle(double x): base(x){
    }
}
```

```csharp
public class Square : Shape
{
    public override double Area() => length * length;
    public override double Perimeter() => length * 4;
    public Square(double x): base(x){
    }
}
```

```csharp
public class Pentagon : Shape
```





```
{
    public override double Area() => 1.720477401 * Math.Pow(length,2);
    public override double Perimeter() => length * 5;
    public Pentagon(double x) : base(x){}
}
public class Hexagon : Shape
{
    public override double Area() => 2.598076211 * Math.Pow(length, 2);
    public override double Perimeter() => length * 6;
    public Hexagon(double x) : base(x){}
}
```

- 70. 为 Circle、Triangle、Square、Pentagon、Hexagon 各个类实例化一个对象，每个对象的边长/半径均为 6.2。将它们各自放入名为 shapelist 的 List<Shape> 对象中。

```
using System;
using System.Collections.Generic; // for the List<T> class

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            Circle circle01 = new Circle(6.2);
            Triangle triangle01 = new Triangle(6.2);
            Square square01 = new Square(6.2);
            Pentagon pentagon01 = new Pentagon(6.2);
            Hexagon hexagon01 = new Hexagon(6.2);

            List<Shape> shapelist = new List<Shape>();
            shapelist.Add(circle01); shapelist.Add(triangle01); shapelist.Add(square01);
            shapelist.Add(pentagon01); shapelist.Add(hexagon01);
            Console.ReadKey();
        }
    }
}
```

注意：本练习中使用 List<Shape> 是为了向你展示，你可以将派生类的对象放入与其祖先类具有相同类型的集合中，而无需对放入的对象进行强制转换。

- 71. 在上述答案的基础上，使用 foreach 循环遍历创建的列表，并打印出列表中每个项目的以下数据：1. 项目的类（使用实例方法 object.GetType()）2. 其面积（保留两位小数）3. 其周长（保留两位小数）将以下代码添加到 Main 中：

```
foreach (Shape z in shapelist)
{
    Console.WriteLine();
    Console.WriteLine("Object class = {0:0.00}", z.GetType().Name);
    Console.WriteLine("Its area = {0:0.00}", z.Area());
    Console.WriteLine("Its perimeter = {0:0.00}", z.Perimeter());
}
```

在 C# 6.0 中，此解决方案可以写成如下形式：（确保你的 using 声明中包含 using static System.Console；）：

```
foreach (Shape z in shapelist)
{
    WriteLine();
    WriteLine($"{z.GetType().Name:0.00}");
    WriteLine($"Its area = {z.Area():0.00}");
    WriteLine($"Its perimeter = {z.Perimeter():0.00}");
}
```

注意：输出显示，调用的是每个对象的重写抽象方法，尽管它们位于一个祖先类（本例中的类 Shape）的 List<T> 中。
这是多态在起作用的一个示例。
本章后面还有更多关于多态的练习。

### 密封类和方法

- 72. 密封先前定义的 Hexagon 类。
- 将类定义的第 1 行从：
- public class Hexagon : Shape
- 改为
- public sealed class Hexagon : Shape
- 注意：为了练习，你可以尝试从此密封类派生一个类，以观察编译器的反应。

- 73. 尝试编译以下代码会有什么结果，为什么？
```
using System;
namespace PracticeYourCSharp
{
public sealed class A
{
public virtual void Hello()
{
Console.WriteLine("1");
}
}
public class B:A
{
public override void Hello()
{
Console.WriteLine("2");
}
}
class Program
{
static void Main(string[] args)
{
}
}
}
```
它将无法编译，因为不可能从密封类派生，就像尝试用类 B 做的那样。

- 74. 尝试编译以下代码会有什么结果，为什么？
```
using System;
namespace PracticeYourCSharp
{
public class A
{
public virtual void Hello()
{
Console.WriteLine("1");
}
}
public class B:A
{
    public sealed override void Hello()
    {
        Console.WriteLine("2");
    }
}
public class C : B
{
    public override void Hello()
    {
        Console.WriteLine("3");
    }
}
class Program
{
    static void Main(string[] args)
    {
    }
}
```

该代码 *不会* 编译，因为方法 Hello 在类 B 中已被密封，因此无法在任何进一步的派生类中重写，就像在类 C 中尝试的那样。

- 75. 尝试编译以下代码会有什么结果，为什么？

```
using System;
namespace PracticeYourCSharp
{
    public class A
    {
        public virtual void Hello()
        {
            Console.WriteLine("Class A");
        }
    }
    public class B:A
    {
        public sealed override void Hello()
        {
            Console.WriteLine("Class B");
        }
    }
    public class C : B
    {
        public new void Hello()
        {
            Console.WriteLine("Class C");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
        }
    }
}
```

该代码 *将* 编译。使用关键字 new 隐藏密封方法是合法的。

### 理解虚方法与非虚方法

本重要子主题上有大量练习；这些练习大量关注关键字 new、virtual 和 override 的用法以及其他相关主题。

### 使用关键字 new 进行方法隐藏

- 76. 预测并解释下面程序的输出。

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public new void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
bObject01.MyName();
Console.ReadKey();
}
}
}
```

输出：My Name is class B.

解释：类 B 中的方法 MyName 隐藏了继承自类 A 的方法 MyName，这是因为在类 B 中为 MyName 使用了关键字 new。

- 77. 找出下面程序与前一个练习中程序的区别。预测该程序的输出并解释原因。同时指出并解释编译程序时出现的编译问题。

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
bObject01.MyName();
Console.ReadKey();
}
}
}
```

区别：两个程序之间的区别在于，在本题的程序中，类 B 的方法 MyName 的声明中未使用关键字 new，该方法与父类中的方法具有相同的签名。
输出：My Name is class B.
解释：类 B 中的方法 MyName 隐藏了继承自类 A 的方法 MyName，这与前一个练习中使用关键字 new 的方式完全相同！
编译问题：该程序可以编译和运行，但编译器会发出警告 CS0108，其内容为：
'PracticeYourCSharp.B.MyName()' hides inherited member 'PracticeYourCSharp.A.MyName()'. Use the new keyword if hiding was intended.

- 78. 解释前一个练习中程序所涉及的编译器警告及其对程序的影响。
- 编译器建议，当有意隐藏继承方法时，开发者应使用关键字 new。尽管如此，即使没有出现关键字 new，也 *不* 被视为错误，编译器会表现得好像你使用了关键字 new 一样。

- 79. （非常重要）
确定该程序的输出并解释原因。

```
using System;

namespace PracticeYourCSharp
{
    class A
    {
        public void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B:A
    {
        public new void MyName() { Console.WriteLine("My Name is class B."); }
    }

    class Program
    {
        static void Main(string[] args)
        {
            A object01 = new B(); // We are using a variable of type class A
            // to access an object of type class B
            object01.MyName();
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class A.

解释：非常重要的是要注意，我们确实创建了类 B 的对象，但将其赋给了一个祖先类（类 A）类型的变量（这种赋值之所以可能，是多态的结果）。
我们在输出中观察到，运行的方法 MyName 版本来自类 A，而非类 B。
产生此输出的原因是，父类中原始方法 MyName *未* 被定义为虚方法。发生的情况是，C# 查看了变量 object01，查看了它的类（类 A），然后查看了其中哪些方法被定义为虚方法或非虚方法。如果方法被定义为虚方法，C# 知道它可能已被重写，因此会识别由类 A 类型变量访问的对象的实际类型，并确定该方法是否确实为该派生类重写；如果是，则将重写方法应用于该对象。但是，如果方法未被定义为虚方法，可以说从某种意义上说它不被期望被重写，因此 C# 只是使用在被考虑的类（本例中为类 A）中定义的方法。

### 总结

- 1. 对于非虚方法，C# 查看被考虑的 **变量** 的类，然后使用该类中的非虚方法。
- 2. 对于虚方法，C# 查看被考虑的 **对象** 的类，并运行与该对象类相关的重写方法（如果有）。

- 80. 确定该程序的输出并解释原因。





```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B : A
    {
        public new void MyName() { Console.WriteLine("My Name is class B."); }
    }
    class Program
    {
        static void Main(string[] args)
        {
            A object01 = new B();
            ((B)object01).MyName(); //note the cast
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class B.

解释：我们将变量 object01 强制转换为类 B 类型，因此就 C# 而言，在这一行程序中它访问的是类 B 的变量，因而将访问类 B 的方法。

### 使用关键字 virtual 和 override 进行方法重写

- 81. 预测该程序的输出并解释原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public virtual void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B:A
    {
        public override void MyName() { Console.WriteLine("My Name is class B."); }
    }
    class Program
    {
        static void Main(string[] args)
        {
            B object01 = new B();
            object01.MyName();
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class B.

解释：类 B 中的方法 MyName 通过关键字 override 重写了从类 A 继承的虚方法 MyName。
请仔细观察下一道练习的结果。

- 82. 预测该程序的输出并解释原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public virtual void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B : A
    {
        public override void MyName() { Console.WriteLine("My Name is class B."); }
    }
    class Program
    {
        static void Main(string[] args)
        {
            A object01 = new B(); // We are using a variable of type class A
            // to access an object of type class B
            object01.MyName();
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class B.
（这与练习 79 的结果形成对比。）

解释：如前所述，每当通过对象引用变量（本例中 object01 为该变量）调用指定为虚方法的方法时，编译器会查看被引用的实际对象的类型（本例中为类 B 的对象），并在相关类的继承层次结构中查找该方法的最后一个重写版本，直到确定的那个对象类（本例中为 B），并将其应用到当前对象。

短语“相关类继承层次结构中该方法的最后一个重写版本”所指的内容，可通过以下示例说明：我们有继承顺序递减的类 W、X、Y 和 Z。类 X 然后是类 Y 重写了最初出现在 W 中的虚方法。与 Z 相关的方法版本是最后一个重写版本，即其祖先 Y 中的那个。

- 83. 运行下面的程序并解释其输出。

```csharp
using System;

namespace PracticeYourCSharp
{
    class A
    {
        public virtual void MyName() { Console.WriteLine("vMethod:My name is class A."); }
        public void ClassNumber() { Console.WriteLine("1"); } //non-virtual method
    }
    class B : A
    {
        public override void MyName() { Console.WriteLine("vMethod:My name is class B...
        I am overriding the method in A"); }
        public new void ClassNumber() { Console.WriteLine("2"); }
    }
    class C : B
    {
        public new void MyName() { Console.WriteLine("vMethod:My name is class C...
        I am hiding the method in B"); }
        public new void ClassNumber() { Console.WriteLine("3"); }
    }
    class Program
    {
        static void Main(string[] args)
        {
            A obj01 = new C();
            obj01.MyName();
            obj01.ClassNumber();
            Console.ReadKey();
        }
    }
}
```

#### 输出

vMethod:My name is class B...I am overriding the method in A
1

#### 解释

请注意，我们使用其祖先类（非直接祖先类）A 的变量访问了类 C 的对象。

第 1 行输出的原因如下：虚方法 MyName 在类 B 中被重写，但在类 C 中仅通过关键字 new 被隐藏。如前所述，每当调用虚方法时（它在类 A 中定义为虚方法，类 A 是用于访问该对象的变量的类），编译器会查看当前对象的实际类型（即类 C 的对象），并在相关方法的继承层次结构中查找最后一个重写（被重写，而非被 new 隐藏）版本（重写该方法的最后一个祖先是其祖先类 B），并将其应用到当前对象。

第 2 行输出的原因如下：我们访问了一个非虚方法。如前所述，访问非虚方法时，C# 仅查看相关变量的类型（因此会查看变量 obj01 的类型为类 A）来确定哪个方法是合适的方法；这就是类 A 的方法 ClassNumber。

- 84. 按如下所示修改前一练习中的 Main，并预测并解释其输出。

```csharp
static void Main(string[] args)
{
    B obj1 = new C();

    obj1.MyName();
    obj1.ClassNumber();
    Console.ReadKey();
}
```

#### 输出

vMethod:My name is class B...I am overriding the method in A
2

#### 解释

请注意，在此例中，我们使用其祖先类 B 的变量访问了类 C 的对象。

第 1 行输出的原因与前一练习解答中第 1 行输出的原因相同。

第 2 行输出的原因如下：我们访问了一个非虚方法。如前所述，访问非虚方法时，C# 仅查看用于访问该方法的变量的类型（因此会查看 obj1 的类型为类 B）来确定哪个是合适的方法；这对应于类 B 中的方法 ClassNumber。

- 85. 该程序的输出是什么？解释原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public virtual void MyName() { Console.WriteLine("My Name is class A."); }
    }
    class B : A
    {
        public void MyName() { Console.WriteLine("My Name is class B."); }
        //Note, that we didn't use the keyword override
    }
    class Program
    {
        static void Main(string[] args)
        {
            A object01 = new B(); // We are using a variable of type class A to
            // access an object of type class B
            object01.MyName();
            Console.ReadKey();
        }
    }
}
```

输出：My Name is class A.

解释：虽然类 A 中的方法 MyName 确实是一个虚方法（意味着它是“可重写的”），但我们在类 B 中并未实际重写它，只是隐藏了它；请记住，即使没有显式使用关键字 new，编译器也默认我们意图隐藏该方法。因此，练习 79 的解释适用。

从本练习可以看出，即使对定义为虚的方法也不显式重写，当在派生类中重用该方法名时，该方法被视为隐藏。

- 86. 创建一个名为 Road 的类来表示道路。为其创建以下方法：

  1. 一个名为 TollPayRequest 的虚公共方法，返回类型为 void，输出行 “That will be 1 token please!”
  2. 一个名为 PrintRoadType 的公共方法，返回类型为 void，打印 “I am a Road”
  3. 一个名为 WhichClass 的公共方法，返回类型为 void，使用 GetType() 方法打印出这是什么类型的类。

```csharp
public class Road
{
    public virtual void TollPayRequest()
    {
        Console.WriteLine("That will be 1 token please!");
    }
    public void PrintRoadType()
    {
        Console.WriteLine("I am a Road");
    }
    public void WhichClass()
    {
        Console.WriteLine("My class using GetType = {0} ", this.GetType().Name);
    }
}
```

- 87. 在上述答案基础上，扩展创建 Road 类的新子类 TollRoad。重写 TollPayRequest() 方法以输出 “That will be 3 tokens please!” 隐藏继承的 PrintRoadType() 方法（使用关键字 new），并让新版本打印 “I am a TollRoad!”

```csharp
public class TollRoad : Road
{
    public override void TollPayRequest()
    {
        Console.WriteLine("That will be 3 tokens please!");
    }
    new public void PrintRoadType()
    {
        Console.WriteLine("I am a TollRoad!");
    }
}
```

- 88. 创建 Road 类的另一个子类 Highway。重写 TollPayRequest() 方法以输出 “That will be 5 tokens please!” 隐藏继承的 PrintRoadType() 方法，并

```csharp
public class Highway : Road
{
    public override void TollPayRequest()
    {
        Console.WriteLine("That will be 5 tokens please!");
    }
    new public void PrintRoadType()
```





让新版本打印 "I am a Highway"

```csharp
{
    Console.WriteLine("I am a Highway!");
}
}
```

### 89. 创建类 Highway 的子类并将子类命名为 SuperHighway。重写 TollPayRequest() 方法以输出 "That will be 10 tokens please!"。隐藏 PrintRoadType() 方法，并让新版本打印 "I am a Super Highway!"。

```csharp
public class SuperHighway : Highway
{
    public override void TollPayRequest()
    {
        Console.WriteLine("That will be 10 tokens please!");
    }
    new public void PrintRoadType()
    {
        Console.WriteLine("I am a Super Highway!");
    }
}
```

### 90. 编写一个程序，分别实例化类 Road、TollRoad、Highway 和 SuperHighway 的以下对象：road1、road2、road3 和 road4，然后对每个对象调用方法 WhichClass、PrintRoadType 和 TollPayRequest。研究输出，特别注意父类中的虚方法是如何在子类中被重写的。部分程序如下所示。

```csharp
using System;
using System.Collections;
using System.Collections.Generic;
namespace PracticeYourSharp
{
<The Classes Road etc. go here>
class Program
{
    static void Main(string[] args)
    {
        Road road1 = new Road();
        TollRoad road2 = new TollRoad();
        Highway road3 = new Highway();
        SuperHighway road4 = new SuperHighway();
        road1.WhichClass(); road1.PrintRoadType(); road1.TollPayRequest(); Console.WriteLine("");
        road2.WhichClass(); road2.PrintRoadType(); road2.TollPayRequest(); Console.WriteLine("");
        road3.WhichClass(); road3.PrintRoadType(); road3.TollPayRequest(); Console.WriteLine("");
        road4.WhichClass(); road4.PrintRoadType(); road4.TollPayRequest();
        Console.ReadKey();
    }
}
```

输出
My class using GetType = Road
I am a Road!
That will be 1 token please!
My class using GetType = TollRoad
I am a TollRoad!
That will be 3 tokens please!
My class using GetType = Highway
I am a Highway!
That will be 5 tokens please!
My class using GetType = SuperHighway
I am a Super Highway!
That will be 10 tokens please!

这清楚地展示了父类中的虚方法 TollPayRequest 是如何在每个子类中被重写的。即使对于两级下的类 SuperHighway，我们也可以看到它重写了最初在其最高祖先类中声明为虚的方法。

### 91. 预测以下代码的输出。请注意并解释本程序与前一个练习输出之间的差异。

```csharp
using System;
using System.Collections.Generic;
using System.Collections.Generic;
namespace PracticeYourCsharp
{
	<The classes Road etc. go here>

	class Program
	{
		static void Main(string[] args)
		{
			Road road1 = new Road();
			TollRoad road2 = new TollRoad();
			Highway road3 = new Highway();
			SuperHighway road4 = new SuperHighway();

			List<Road> roadlistA = new List<Road>();
			// Now add each of the objects to the list.
			roadlistA.Add(road1);
			roadlistA.Add(road2);
			roadlistA.Add(road3);
			roadlistA.Add(road4);

			foreach (Road x in roadlistA)
			{
				x.TollPayRequest();
				x.PrintRoadType();
				x.WhichClass();
				Console.WriteLine("");
			}
		}
	}
}
```

输出
That will be 1 token please!
I am a Road!
My class using GetType = Road

That will be 3 tokens please!
I am a Road!
My class using GetType = TollRoad

That will be 5 tokens please!
I am a Road!
My class using GetType = Highway

That will be 10 tokens please!
I am a Road!
My class using GetType = SuperHighway

差异
它们每一个都打印出语句 I am a Road!。也就是说，每个对象都在运行类 Road 中的方法 PrintRoadType()，而不是运行其自身类的方法 PrintRoadType()。
（注：本练习与练习 83 和 84 类似。）

#### 解释

这是非虚方法处理方式的结果，如在练习 61、79、83 和 84 中所讨论的。

### 92. 修改上述练习 91 的答案，仍使用 List<Road>，首先通过方法 object.GetType().Name 确定手头的对象是什么，在确定对象类型后，在 foreach 循环中将每个对象强制转换为其正确的类，以运行与该对象类相关的实际方法。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Road road1 = new Road();
        TollRoad road2 = new TollRoad();
        Highway road3 = new Highway();
        SuperHighway road4 = new SuperHighway();
        List<Road> roadListA = new List<Road>();
        // Now add each of the objects to the list.
        roadListA.Add(road1); roadListA.Add(road2);
        roadListA.Add(road3); roadListA.Add(road4);
        foreach (object item in roadListA)
        {
            string className = item.GetType().Name;
            switch (className)
            {
                case "Road":
                    ((Road)item).WhichClass(); ((Road)item).PrintRoadType();
                    ((Road)item).TollPayRequest(); Console.WriteLine("");
                    break;
                case "TollRoad":
                    ((TollRoad)item).WhichClass(); ((TollRoad)item).PrintRoadType();
                    ((TollRoad)item).TollPayRequest(); Console.WriteLine("");
                    break;
                case "Highway":
                    ((Highway)item).WhichClass(); ((Highway)item).PrintRoadType();
                    ((Highway)item).TollPayRequest(); Console.WriteLine("");
                    break;
                case "SuperHighway":
                    ((SuperHighway)item).WhichClass(); ((SuperHighway)item).PrintRoadType();
                    ((SuperHighway)item).TollPayRequest(); Console.WriteLine("");
                    break;
            }
        }
        Console.ReadKey();
    }
}
```

注：不妨使用 List<object> 代替 List<Road>

### 93. （为练习 ArrayList 类）修改紧随其后的练习的答案，使用 ArrayList 对象代替 List<T>。

```csharp
class Program
{
    static void Main(string[] args)
    {
        Road road1 = new Road();
        TollRoad road2 = new TollRoad();
        Highway road3 = new Highway();
        SuperHighway road4 = new SuperHighway();
        ArrayList arrayListA = new ArrayList();
        arrayListA.Add(road1); arrayListA.Add(road2);
        arrayListA.Add(road3); arrayListA.Add(road4);
        for (int i = 0; i < arrayListA.Count; i++)
        {
            string className = arrayListA[i].GetType().Name;
            switch (className)
            {
                case "Road":
                    ((Road)arrayListA[i]).WhichClass();
                    ((Road)arrayListA[i]).PrintRoadType();
                    ((Road)arrayListA[i]).TollPayRequest();
                    Console.WriteLine("");
                    break;
                case "TollRoad":
                    ((TollRoad)arrayListA[i]).WhichClass();
                    ((TollRoad)arrayListA[i]).PrintRoadType();
                    ((TollRoad)arrayListA[i]).TollPayRequest();
                    Console.WriteLine("");
                    break;
                case "Highway":
                    ((Highway)arrayListA[i]).WhichClass();
                    ((Highway)arrayListA[i]).PrintRoadType();
                    ((Highway)arrayListA[i]).TollPayRequest();
                    Console.WriteLine("");
                    break;
                case "SuperHighway":
                    ((SuperHighway)arrayListA[i]).WhichClass();
                    ((SuperHighway)arrayListA[i]).PrintRoadType();
                    ((SuperHighway)arrayListA[i]).TollPayRequest();
                    Console.WriteLine("");
                    break;
            }
        }
        Console.ReadKey();
    }
}
```

注：观察到正确结果：每个对象类型均通过 GetType().Name() 正确识别。

### 94. 使用 is 运算符而非 GetType.Name() 来测试类，重新实现上述解决方案。编写三个解决方案，如下所示：

- 使用 List<Road>
- 使用 List<object>
- 使用 ArrayList

#### 使用 List<Road> 的解决方案

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

static void Main(string[] args)
{
    Road road1 = new Road();
    TollRoad road2 = new TollRoad();
    Highway road3 = new Highway();
    SuperHighway road4 = new SuperHighway();

    List<Road> roadlistA = new List<Road>();
    roadlistA.Add(road1); roadlistA.Add(road2);
    roadlistA.Add(road3); roadlistA.Add(road4);

    for (int i = 0; i < roadlistA.Count; i++)
    {
        if (roadlistA[i] is TollRoad)
        {
            ((TollRoad)roadlistA[i]).WhichClass();
            ((TollRoad)roadlistA[i]).PrintRoadType();
            ((TollRoad)roadlistA[i]).TollPayRequest();
        }
    }
}
```

#### 使用 ArrayList 的解决方案

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

static void Main(string[] args)
{
    Road road1 = new Road();
    TollRoad road2 = new TollRoad();
    Highway road3 = new Highway();
    SuperHighway road4 = new SuperHighway();

    ArrayList arrayListA = new ArrayList();
    arrayListA.Add(road1); arrayListA.Add(road2);
    arrayListA.Add(road3); arrayListA.Add(road4);

    for (int i = 0; i < arrayListA.Count; i++)
    {
        if (arrayListA[i] is TollRoad)
        {
            ((TollRoad)arrayListA[i]).WhichClass();
            ((TollRoad)arrayListA[i]).PrintRoadType();
            ((TollRoad)arrayListA[i]).TollPayRequest();
        }
    }
}
```





```csharp
Console.WriteLine("");
}
else if (roadListA[i] is SuperHighway)
{
    ((SuperHighway)roadListA[i]).WhichClass();
    ((SuperHighway)roadListA[i]).PrintRoadType();
    ((SuperHighway)roadListA[i]).TollPayRequest();
    Console.WriteLine("");
}
else if (roadListA[i] is Highway)
{
    ((Highway)roadListA[i]).WhichClass();
    ((Highway)roadListA[i]).PrintRoadType();
    ((Highway)roadListA[i]).TollPayRequest();
    Console.WriteLine("");
}
else if (roadListA[i] is Road)
{
    ((Road)roadListA[i]).WhichClass();
    ((Road)roadListA[i]).PrintRoadType();
    ((Road)roadListA[i]).TollPayRequest();
    Console.WriteLine("");
}
}
Console.ReadKey();
}
```

```csharp
Console.WriteLine("");
}
else if (arrayListA[i] is SuperHighway)
{
    ((SuperHighway)arrayListA[i]).WhichClass();
    ((SuperHighway)arrayListA[i]).PrintRoadType();
    ((SuperHighway)arrayListA[i]).TollPayRequest();
    Console.WriteLine("");
}
else if (arrayListA[i] is Highway)
{
    ((Highway)arrayListA[i]).WhichClass();
    ((Highway)arrayListA[i]).PrintRoadType();
    ((Highway)arrayListA[i]).TollPayRequest();
    Console.WriteLine("");
}
else if (arrayListA[i] is Road)
{
    ((Road)arrayListA[i]).WhichClass();
    ((Road)arrayListA[i]).PrintRoadType();
    ((Road)arrayListA[i]).TollPayRequest();
    Console.WriteLine("");
}
}
Console.ReadKey();
}
```

使用 List<object> 的解决方案
与 List<Road> 的代码相同，只需更改这一行：
List<Road> roadListA = new List<Road>();
改为
List<object> roadListA = new List<object>;

95. 使用 ArrayList 或 List<object> 之一，使用 as 运算符重写前一个练习的解决方案，以确定适当的类。

```csharp
static void Main(string[] args)
{
    Road road1      = new Road();
    TollRoad road2  = new TollRoad();
    Highway road3   = new Highway();
    SuperHighway road4 = new SuperHighway();
    ArrayList arrayListA = new ArrayList();
    arrayListA.Add(road1); arrayListA.Add(road2);
    arrayListA.Add(road3); arrayListA.Add(road4);
    for (int i = 0; i < arrayListA.Count; i++)
    {
        Road objAsRoad          = arrayListA[i] as Road;
        TollRoad objAsTollRoad  = arrayListA[i] as TollRoad;
        Highway objAsHighway    = arrayListA[i] as Highway;
        SuperHighway objAsSuperHighway = arrayListA[i] as SuperHighway;
        if (objAsTollRoad != null)
        {
            objAsTollRoad.WhichClass(); objAsTollRoad.PrintRoadType();
            objAsTollRoad.TollPayRequest();
            Console.WriteLine("");
        }
        else if (objAsSuperHighway != null)
        {
            objAsSuperHighway.WhichClass(); objAsSuperHighway.PrintRoadType();
            objAsSuperHighway.TollPayRequest();Console.WriteLine("");
        }
```

```csharp
} else if (objAsHighway != null)
{
    objAsHighway.WhichClass(); objAsHighway.PrintRoadType();
    objAsHighway.TollPayRequest(); Console.WriteLine("");
}
else if (objAsRoad != null)
{
    objAsRoad.WhichClass(); objAsRoad.PrintRoadType();
    objAsRoad.TollPayRequest(); Console.WriteLine("");
}
Console.ReadKey();
}
```

在我们学习动态解析主题后，将重新讨论此练习。

- **96. 描述动态解析的概念。**
- 动态解析是一项功能，在运行时而 **不是** 在编译时，根据分配给它的对象/值来确定相关动态变量的类型。再次注意，此确定是在运行时完成的，而不是在编译时。
- 当你在编译时不知道运行时将处理的确切类型时，此功能非常有用。例如，如果我有一个传递给我的 `List<object>` 对象列表，并且我知道它们都支持某个给定方法（例如 `ToString()`），我可以使用动态变量执行以下操作：
```csharp
List<object> listA = new List<object>();
foreach (dynamic item in listA)
{
    item.ToString();
}
```
- 变量 `item` 的类型将在 `List<T>` 中的每个对象上动态更改，以匹配正在访问的对象的类型。
- 这种代码无法使用 `var` 变量编写；它将无法编译。如果必须使用 `var` 变量，则我们需要 _1)_ 预先知道 `List` 中表示的不同对象类型，然后 _2)_ 将上述示例中类似 `item.ToString()` 的语句强制转换为 `(objectType)item.ToString`；这种强制转换需要为 `List` 中的每个不同项类型硬编码（如前面的练习中所示）。

- **97. 使用 var 类型变量时，变量的实际类型在什么时候确定？**
- 在编译时。

- **98. 使用 dynamic 类型变量时，变量的实际类型在什么时候确定？**
- 在 _运行时_。因此，当编译器看到 `dynamic` 变量时，它不会确定返回给动态变量的内容的类型；而是将其留给运行时来确定。

| ArrayList solution | List<Road> solution |
| :--- | :--- |
| `static void Main(string[] args)`<br>`{`<br>`//ArrayList variant`<br>`Road road1 = new Road();`<br>`TollRoad road2 = new TollRoad();`<br>`Highway road3 = new Highway();`<br>`SuperHighway road4 = new SuperHighway();`<br>`ArrayList listA = new ArrayList();`<br>`listA.Add(road1);`<br>`listA.Add(road2);`<br>`listA.Add(road3);`<br>`listA.Add(road4);`<br>`for (int i = 0; i < listA.Count; i++)`<br>`{` | **99. 使用动态运行时解析重写练习 95 的解决方案以实现相同的结果。使用 ArrayList 或 List<object> 之一。**<br><br>对于代码的 `List<Road>` 变体，将相应行修改为以下内容：<br>`List<Road> roadlistA = new List<Road>();`<br>`// Now add each of the objects to the list.`<br>`roadlistA.Add(road1); roadlistA.Add(road2);`<br>`roadlistA.Add(road3); roadlistA.Add(road4);`<br>`OR`<br>`foreach (dynamic x in roadlistA)`<br>`{`<br>`x.TollPayRequest();`<br>`x.PrintRoadType();`<br>`x.WhichClass();`<br>`Console.WriteLine();` |

```csharp
dynamic x = listA[i];
x.WhichClass();
x.PrintRoadType();
x.TollPayRequest();
Console.WriteLine("");
Console.ReadKey();
}
```

注意：可以看出，通过使用 dynamic 变量类型进行动态运行时解析，得出的解决方案大小相比非动态解析大幅减小。应理解，循环中每次迭代分配给动态变量的类型是列表/数组中对象的实际类型/类，因此访问的方法是该类的方法，无论是虚方法还是非虚方法（从而消除了早期解决方案中进行的强制转换的需要）。

### 100. 使用关键字 base 访问父类中的方法

此程序的输出是什么？解释原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public void Greeting() { Console.WriteLine("Hello how are you?"); }
    }
    class B : A
    {
        public void Greeting()
        {
            base.Greeting();
            Console.WriteLine("I'll be returning now...");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            B object01 = new B();
            object01.Greeting();
            Console.ReadKey();
        }
    }
}
```

输出：Hello how are you? I'll be returning now...

此练习的目的是 (1) 展示父类中“隐藏”的方法 Greeting 仍可通过子类对象使用关键字 base 来调用，以及 (2) 确保你知道如何使用关键字 base 访问父类中的方法。

### 101. 使用关键字 base 访问父类中被重写的方法

此程序的输出是什么？解释原因。

```csharp
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public virtual void Greeting() { Console.WriteLine("Hello how are you?"); }
    }
```

```csharp
class B : A
{
    public override void Greeting()
    {
        base.Greeting();
        Console.WriteLine("I'll be returning now...");
    }
}

class Program
{
    static void Main(string[] args)
    {
        B object01 = new B();
        object01.Greeting();
        Console.ReadKey();
    }
}
```

输出：Hello how are you?
I'll be returning now...

此练习的目的是展示，即使父类中的虚方法 Greeting 在子类中已被重写，仍可通过子类使用关键字 base 来调用它。

| 102 | 什么是 readonly 变量？ |
| --- | --- |
| | readonly 变量是一个可以在编译时或构造函数内设置的常量，之后便无法再修改。 |
| 103 | const 和 readonly 变量有什么区别？ |
| | const 必须在编译时设置，之后不可更改，而 readonly 变量可以在编译时设置，也可以在构造函数中在运行时设置一次。 |
| 104 | 创建一个名为 ObjectUnderGravity 的类。该类将支持计算重力下落下的高度。该类应具有以下特性：1. 该类的构造函数将接受字符串“metric”或“imperial”，以便我们知道用户将使用什么单位。2. 默认单位为公制，即 g（重力常数）= 9.81 m/s²。在类中，g 应设为 readonly 字段，默认值为 9.81 m/s²。如果用户想使用英制单位，则该类的构造函数应将字段 g 设置为 ft/s²，即 32.174 ft/s²。构造函数在接收到“imperial”作为输入时，将适当设置字段 g。此外，应有一个名为 units 的 readonly 字符串字段，默认值为“metres”，但如果用户偏好英制单位，则构造函数应将其设置为“feet”。5. 创建一个名为 Height 的方法，使用公式 Height = Vinitial * t + 0.5 * g * t² 计算并返回落下的高度值。6. 还要创建一个名为 GetUnits 的方法，返回字段 units。创建类后，在 Main 中实例化该类的两个对象，第一个名为 obj1，使用英制单位，初始速度为 30 英尺/秒，持续 5 秒；第二个名为 obj2，使用公制单位，初始速度为 10 米/秒，持续 5 秒。输出每个对象行进的高度，并说明：The object has travelled <<>> 英尺。 |
| | using System; namespace PracticeYourCSharp { public class ObjectUnderGravity { protected readonly string units = "metres"; |



protected readonly float g = 9.81f; // Default value
public ObjectUnderGravity(string metricOrImperialSystem)
{
    if (metricOrImperialSystem == "imperial")
    {
        this.units = "feet";
        this.g = 32.174f;
    }
}
public double Height(double vInitial, double time )
{
    return(vInitial*time + 0.5*g*time*time);
}
public string GetUnits()
{
    return (units);
}
}
class Program
{
    static void Main(string[] args)
    {
        ObjectUnderGravity obj1 = new ObjectUnderGravity("imperial");
        Console.WriteLine("The object has travelled {0} {1}", obj1.Height(30,5), obj1.GetUnits());
        ObjectUnderGravity obj2 = new ObjectUnderGravity("metric");
        Console.WriteLine("The object has travelled {0} {1}", obj2.Height(10,5), obj2.GetUnits());
        Console.ReadKey();
    }
}

| No. | Content |
|---|---|
| 105. | 我们已了解只读变量。什么是静态只读变量？静态只读变量是类变量，而只读变量属于给定类的实例。 |

## 第 25 章。接口（简介）

接口的概念在 C# 中很重要，因为它允许对实现该接口的类强制执行某些行为。本章介绍的练习是对该主题的入门。

| Question | Answer |
|---|---|
| 1. 什么是接口？ | 接口是一个“契约”（在实践中看起来像一个类），它定义了未实现的方法，任何“实现”该接口的类或结构都必须实现这些方法。接口可以由类或结构实现；事实上，任何给定的类或结构都可以实现多个接口。实现接口的要求是，实现该接口的任何类或结构都必须实现该接口的所有方法。形式上，接口被认为是实现类签订的“契约”，要求实现类的开发者在实现类中定义接口中指定的所有方法。接口不指定如何实现其方法，它只为这些方法指定一个接口。为什么使用接口？接口有助于确保实现该接口的类实现特定功能，因此这些类的任何用户都可以确信接口指定的功能存在于相关类中。例如，如果一个类实现了 IComparable 接口（该接口指定一个用于建立同类对象之间顺序的单一方法），那么任何需要对给定类的元素列表进行排序的程序都可以确信该类本身已提供对该类对象进行排序的方式。说一个类实现了一个接口。 |
| 2. 哪种类最像接口？ | 接口最像抽象类，因为接口中的方法未实现，并且在实现接口时必须实现其所有方法。 |
| 3. 给定的类/结构可以实现多少个接口？ | 没有限制。 |
| 4. 接口相对于抽象类有什么好处？ | 主要好处是给定的类可以实现多个接口，但一次只能继承自一个类，无论该类是抽象类还是其他类。 |
| 5. 接口成员的默认可访问性级别是什么？ | public |
| 6. 接口的命名约定是什么？ | 名称必须以大写 'I' 开头。 |
| 7. 编写一个类继承自另一个类并实现某些接口的基本语法声明模板。 | `<accessibility> <class name>:<parent class>,<interface>,...,<interface>` 父类名称必须位于接口名称之前。 |
| 8. | 此时，邀请读者查看本书中已使用的内置类（例如 String、List、StringBuffer 等）的官方类定义，查看与之关联的接口，并对相关接口的定义进行网络搜索。 |

### 9. 实现接口

我们定义一个名为 Alphabet 的类，如下所示：

```
public class Alphabet
{
    public char character;
    public Alphabet(char singleCharacter)
    {
        character = singleCharacter;
    }
}
```

为这个类创建一个名为 AlphabetComparer 的类，实现 IComparer 接口。

（IComparer 是一个相当简单的接口，只有一个方法。）

```
public class AlphabetComparer: IComparer
{
    int IComparer.Compare(object obj1, object obj2)
    {
        Alphabet x = (Alphabet)obj1;
        Alphabet y = (Alphabet)obj2;
        if (x.character < y.character)
            return (-1);
        if (x.character > y.character)
            return (1);
        // implied else condition next...
        return (0); // They are equal
    }
}
```

- 10. 创建若干个 Alphabet 类的实例并将其放入 ArrayList 中。使用 ArrayList 的 Sort(IComparer) 方法和实现 IComparer 接口的 AlphabetComparer 类，对 ArrayList 的内容进行排序并打印出来。（此 Sort 方法接受一个实现 IComparer 的类的实例；在我们的例子中是 AlphabetComparer 类的实例。）

```
static void Main(string[] args)
{
    Alphabet x01 = new Alphabet('X');
    Alphabet x02 = new Alphabet('A');
    Alphabet x03 = new Alphabet('P');
    ArrayList list01 = new ArrayList();
    list01.Add(x01); list01.Add(x02); list01.Add(x03);
    AlphabetComparer ac01 = new AlphabetComparer();
    list01.Sort(ac01);
    Console.WriteLine(" The list is now sorted using the comparer");
    foreach (object x in list01)
    {
        Alphabet z = (Alphabet)x;
        Console.WriteLine("{0}", z.character);
    }
    Console.ReadKey();
}
```

### 11. 接口可以实现另一个接口吗？

可以。例如，可以查看实现 IEnumerable 接口的 ICollection 接口的定义。

### 12. 编写实现另一个接口的接口声明的基本语法模板。

```
public interface <interface name>: <name of implemented interface>
```

例如 ICollection 实现 IEnumerable。ICollection 的声明如下：

```
public interface ICollection : IEnumerable
```

## 第 26 章。结构体

本章介绍了 C# 结构体的练习，结构体在某些方面与类相似，但存在显著差异。

| No. | Question | Answer |
|---|---|---|
| 1. | 什么是结构体(struct)？ | 结构体在内容上与类相似，但：
1. 它是值类型。
2. 不能从结构体继承，结构体也不能从另一个类型继承。
3. 虽然结构体可以有构造函数，但不能有析构函数。 |
| 2. | 解释在什么情况下你可能决定使用结构体而不是类。 | 结构体在以下场景中很有用：
1. 当你只需要一个数据元素，想要将相关数据项保持在一个单一包中时。例如，以下结构体可能对会议参与者有用：
struct attendee
{
public string firstName;
public string lastName;
public string registrationNumber;
}
2. 当所考虑的新类型没有发生继承的可能性时，结构体可能是一个足够使用的结构。 |
| 3. | 定义一个名为 Vehicle 的结构体，包含以下公共成员：
• make (string)
• regID (string)
• VehicleYear (ushort)
在 Main 方法中，创建该结构体的一个实例 v01 并打印其字段的值。 | using System;
namespace practiceYourCSharp
{
struct Vehicle
{
public string make;
public string regID;// RegistrationID#
public ushort VehicleYear;
}
class Program
{
static void Main(string[] args)
{
Vehicle v01 = new Vehicle();
Console.WriteLine("The Vehicle info is: make={0} regID={1}
year={2}", v01.make, v01.regID, v01.VehicleYear);
Console.ReadKey();
}
}
}
注意：输出应指示 make = null，regID = null 且 VehicleYear = 0。原因是，当你实例化结构体时，其值类型值将初始化为默认值（除非在构造函数中另行设置）。 |
| 4. | 增强前一个练习的解决方案，声明 Vehicle 结构体的一个实例 v02，不使用 new 运算符。解释为什么这是可能的。 | 在上面的 Main 方法中添加以下内容：
Vehicle v02;
之所以可能，是因为结构体是值类型。 |




5. 修改上面第 4 练习的解决方案，以打印 v02 的字段，就像对 v01 所做的那样。

代码无法编译。

对于对象 v01，其字段已自动初始化为默认值，因为你使用 new 运算符创建了结构体。然而，对于 v02，因为你没有这样做，因此没有进行如使用 new 时所做的初始化，因此你必须在使用 v02 的字段之前自行初始化它们。

请注意，即使不使用 new，v02 也存在，因为它是值类型，你实际上不需要使用 new 来实例化值类型变量。

6. 修改 Vehicle 结构体并设置以下默认值：
public ushort VehicleYear=2000; 然后重新编译并运行上面的练习。

它无法编译。原因是你不能直接在结构体内初始化实例字段。

7. 将以下构造函数添加到结构体的代码中。报告你尝试编译代码的结果。
```csharp
public Vehicle()
{
    VehicleYear = 2000;
}
```

代码无法编译，因为结构体不能有无参数构造函数。

8. 向 Vehicle 结构体添加一个名为 purchaseDate 的公共字段，类型为 DateTime。将其值与 v01 对象的其他字段一起打印出来。

```csharp
using System;

namespace practiceYourCSharp
{
    struct Vehicle
    {
        public string make;
        public string regID;
        public ushort VehicleYear;
        public DateTime purchaseDate;
    }

    class Program
    {
        static void Main(string[] args)
        {
            Vehicle v01 = new Vehicle();
            Console.WriteLine("The Vehicle info is: make={0} regID={1} year={2},purchaseDate={3}",
                v01.make, v01.regID, v01.VehicleYear, v01.purchaseDate);
            Console.ReadKey();
        }
    }
}
```

输出
purchaseDate 字段的输出将为 1/0001 12:00:00 AM。这是因为 DateTime 是一个结构体，因此字段 purchaseDate 是一个结构体，因而将打印出其默认值。

9. 为结构体 Vehicle 编写一个构造函数。该构造函数应接受结构体中每个字段的值。
结构体的构造函数如下：
```csharp
public Vehicle(string make, string regID, ushort VehicleYear, DateTime purchaseDate)
{
    this.make = make;
    this.regID = regID;
    this.VehicleYear = VehicleYear;
    this.purchaseDate = purchaseDate;
}
```

| | |
|---|---|
| 10. 给定以下两个结构体：<br>struct Vehicle<br>{<br>    public string make;<br>    public string regID;<br>    public ushort VehicleYear;<br>}<br>和<br>struct Car<br>{<br>    public string make;<br>    public string regID;<br>    public ushort VehicleYear;<br>}<br>将上面的代码重写，使结构体 Car 继承自结构体 Vehicle。 | 结构体不能继承自结构体。因此所请求的操作不可能。 |
| 11. 这段代码有什么问题？<br>struct Car<br>{<br>    protected string make;<br>    public string regID;<br>    public ushort VehicleYear;<br>} | 结构体的成员不能声明为 protected，原因是结构体不能被继承，因此 protected 的概念在结构体上下文中是没有意义的，因为 protected 意味着给定的结构体成员可以被后代访问，而结构体不能有后代。 |
| 12. 这段代码有什么问题？<br>struct Car<br>{<br>    public string make;<br>    public string regID;<br>    public ushort VehicleYear=2000;<br>} | 结构体中的字段不能被初始化，除非该字段声明为 const 或 static。 |
| 13. 结构体可以实现接口吗？ | 可以。 |
| 14. 如何定义静态结构体？ | 结构体不能定义为静态。 |

## 第 27 章。元组

C# 元组是类，主要用于将一组数据从一个方法返回到另一个方法。本章介绍了关于 C# 元组概念的练习。

本章介绍的关键类是 Tuple 类。

- 1. 什么是元组，它有什么用？

  元组是一个内置类，可以支持多个字段。元组类还提供对泛型的支持。它很有用，可以在单个变量中整洁地从一个方法返回多个数据片段，而无需定义自己的结构体或类，也无需为每个返回字段使用 out/ref 参数。元组中的字段具有通用名称，有时这已经足够且方便。

  但是请注意，一旦创建元组，就无法修改其字段，因此，其成员必须在实例化时初始化。

- 2. 创建一个名为 exponentials 的静态方法，对于任何给定的 n 值，以 double 类型的 3 元组返回 n^2、n^3 和 n^4。通过从 Main 调用该方法来测试它，计算 n=5 的值。在 Main 中打印接收到的结果。

```csharp
using System;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        public static Tuple<double, double, double> exponentials(double n)
        {
            double n_2 = Math.Pow(n, 2);
            double n_3 = Math.Pow(n, 3);
            double n_4 = Math.Pow(n, 4);

            Tuple<double, double, double> tuResults = new Tuple<double, double, double>(n_2, n_3, n_4);
            return (tuResults);
        }

        static void Main(string[] args)
        {
            Tuple<double, double, double> tu01 = exponentials(5);
            Console.WriteLine("The returned values are {0},{1} and {2}", tu01.Item1, tu01.Item2, tu01.Item3);
            Console.ReadKey();
        }
    }
}
```

- 3. 创建一个名为 stats 的静态方法，它以可空 double 类型的 2 元组返回传递给它的 double 数字参数数组的总和和平均值。如果传递给它一个空数组，则应为总和和平均值返回 null 值。通过从 Main 调用该方法来测试它。让 Main 打印以下输入的结果：(1) 未传递任何内容，(2) 值 25、30 和 35。

```csharp
using System;
using System.Collections.Generic;

namespace PracticeYourCSharp
{
    class Program
    {
        public static Tuple<double?, double?> stats(params float[] inputData)
        {
            if (inputData.Length <= 0)
            {
                Tuple<double?, double?> tu01 = new Tuple<double?, double?>(null, null);
                return (tu01);
            }
            double sum = 0;
            double average = 0;
            for (int count = 0; count < inputData.Length; count++)
            {
                sum += inputData[count];
            }
            average = sum / inputData.Length;
            Tuple<double?, double?> tuResults = new Tuple<double?, double?>(sum, average);
            return (tuResults);
        }
        static void Main(string[] args)
        {
            Tuple<double?, double?> tu01 = stats();
            Console.WriteLine("Sum={0},Average={1}.", tu01.Item1, tu01.Item2);

            Tuple<double?, double?> tu02 = stats(25.0f, 30.0f, 35.0f);
            Console.WriteLine("Sum={0},Average={1}.", tu02.Item1, tu02.Item2);
            Console.ReadKey();
        }
    }
}
```

| E1 | 编写一个方法，接收 double 类型的数组，并以 double? 类型的 5 元组返回传递给它的数字的最大值、最小值、总和、平均值和众数。如果传递给它的数组为空，则应将元组中的所有值设置为 null。 |
|----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| E2 | 进一步学习：研究如何处理需要返回超过 8 个字段的元组。 |

## 第 28 章。按引用传递，按值传递

在 C# 中，正确理解按引用传递和按值传递的概念是必要的。虽然以前的章节（尤其是第 21 章 方法）已经在一定程度上介绍了这些主题的练习，但仍需要针对该主题进行专项练习。本章介绍了用于磨练你对这些概念理解的练习。

| | |
|---|---|
| 1. | 描述从 method_a 到 method_b 按值传递每种以下类型变量的区别（包括 method_b 尝试更改传递给它的变量的影响）：<br>• 值类型<br>• 引用类型<br><br>当你从 method_a 向 method_b 按值传递一个值类型时，你实际上只是将值类型变量中的数据副本从 method_a 传递到 method_b。该副本与原始变量无关！<br><br>但是，当你将引用类型“按值”传递给方法时，鉴于引用类型实际上是它所引用数据的地址，你实际上传递的是地址的副本（与传递值类型不同，你传递的是数据副本；在这里，你传递的是数据所在的地址的副本）。这样想：我把某人的地址写在纸上，然后我把那个地址写在另一张纸上给你。<br><br>method_b 尝试更改传递给它的变量的结果是：<br>1. 对于值类型：如果 method_b 更改传递给它的参数的值，这不会影响 method_a 中变量的值，因为你从未真正将 method_a 中的变量传递给它，你只是告诉 method_b 一个值；method_b 对于包含该值的原始变量一无所知。<br>2. 对于引用类型：如果 method_b 更改传递给它的参数中的值，这肯定会影响 method_a 中变量的值，因为，使用地址类比，method_b 已经被告知数据所在的位置（地址被传递给了 method_b），因此 method_a 可以修改该地址的内容（有关引用类型在幕后如何访问数据的复习，请参阅第 23 章 类型、装箱和取消装箱 中第 6 练习的解决方案）。<br><br>请注意，这不适用于字符串，我们已经看到字符串是不可变的引用类型。 |
| 2. | 从 method_a 到 method_b 按引用传递每种以下内容有什么区别：<br>• 值类型<br>• 引用类型<br><br>对于从 method_a 到 method_b 按引用传递的值类型，如果 method_b 修改了值，那么 method_a 中的值也会更改，因为按引用传递值类型意味着，继续使用写地址在纸上的类比，你已经将值类型内容存储的位置传递给了被调用方法，因此被调用方法可以自由更改该地址上的内容。因此当你回到 method_a 时，该变量就是 method_b 修改后的样子。<br><br>当你从 method_a 到 method_b 按引用传递引用类型时，引用类型指向的值可以被 method_b 修改，因此当你回到 method_a 时，该变量就是 method_b 修改后的样子。到目前为止，这听起来与按值传递引用类型完全一样，但有一个特别的区别；延续前一个解决方案中给出的纸上写地址的类比，在这种情况下，method_b 将带有变量地址的那张纸本身交给了 method_b，而不仅仅是将地址写在另一张纸上给 method_b。如果 method_b 撕掉那张纸，method_a 将无法访问数据，因为它已经将写有地址的纸交给了 method_b，而 method_b 撕掉了它（这里撕掉它相当于在被调用方法中将参数设置为 null）。 |
| 3. | 使用哪些关键字来实现按引用传递？<br><br>关键字 ref 和 out 是用于实现按引用传递的关键字。 |




- 4. ref 和 out 在行为上有什么区别？

ref 要求调用方在传递前初始化相关变量。被调用方法可以更改（或不更改）ref 变量的值。out 要求变量在被调用方法返回前由该方法赋值。注意：这些关键字之前已在第 21 章“方法（简介）”中解释过。

- 5. 在下面的程序中，我们尝试在名为 Modify 的被调用方法中修改某些变量。请预测程序针对 int、使用关键字 ref 按引用传递的 int、int[]、string、string[] 和 StringBuilder 各自尝试修改时的输出。

```
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        public static void Modify(int z1, ref int z2, int[] a, string str01, string[] sa01,
                                  StringBuilder sb01)
        {
            z1++; z2++;
            str01 = str01 + "Modified!"; // Try to modify the integers
            sb01.Append("Modified!"); // Try to modify the string
            sa01[0] += " Modified!"; // Try to modify the StringBuilder
            if (a.Length < 1) return; // Try to modify the string in the array
            for (int count = 0; count < a.Length; count++)
                a[count]++;
        }

        static void Main(string[] args)
        {
            int z1 = 500; int z2=221;
            int[] a = new int[] { 1, 2, 3, 4, 5 };
            string str01 = "Hello. ";
            string[] sArray01 = new String[] { "String element 0 " };
            StringBuilder sb01 = new StringBuilder("Hello. ");

            Modify(z1, ref z2, a, str01, sArray01, sb01);

            Console.WriteLine("1. Integer : z1={0}, z2={1}", z1, z2);
            Console.WriteLine("2. Int Array : The int array contents are : ");
            for (int count = 0; count < a.Length; count++)
                Console.WriteLine("{0}", a[count]);
            Console.WriteLine("3. String : {0}", str01);
            Console.WriteLine("4. String Array : sArray01[0]={0}", sArray01[0]);
            Console.WriteLine("5. StringBuilder: {0}", sb01);
            Console.ReadKey();
        }
    }
}
```

| Results | Explanation |
|---|---|
| 1. Integer : z1=500, z2=222; | 1. 传递的 int z1 不会被修改，因为整数是值类型。要修改值类型，必须按引用传递（使用 ref 或 out），就像对 z2 所做的那样。可以看出 z2 已成功修改。 |
| 2. Int Array : The int array contents are: 2 3 4 5 6 | 2. 数组是引用类型！因此，当我们将数组传递给方法时，传递的是数组的地址，从而隐式传递了其每个元素的地址。因此，尽管该数组是整数（值类型）的数组， |
| 3. String : Hello. | 3. 字符串未被修改。如前所述，字符串是不可变的引用类型，可以看作是以值类型的方式传递给其他方法。 |
| 4. String Array : sArray[0]=String element 0: Modified!! | 4. 数组是引用类型！因此其内容可以被被调用方法更改。 |
| 5. StringBuilder: Hello. Modified!! | 5. StringBuilder 是引用类型，因此其内容可以被修改。 |
| 6. 解释为什么前面示例中的字符串 str01 不可修改，但数组 sArray[0] 中的字符串在传递给另一个方法时是可修改的。 | 6. 当字符串变量 str01 传递给方法 Modify 时未被更改，因为如前所述，字符串是不可变的引用类型，并且以值类型的方式传递给其他方法。（字符串的不可变性在字符串章节中已讨论过）。那么，数组中的字符串为什么是可更改的呢？原因实际上是，字符串数组像任何其他数组一样是引用类型，因此在传递时，其地址（从而隐式地其内容的地址）也被传递，因此当目标方法修改数组中索引所指向的字符串时，由于它确实拥有目标字符串的地址，就能够更改该地址处的内容。 |

### 7. 传递对象

这段代码的预期输出是什么？

```
using System;
namespace PracticeYourCSharp
{
    public class Person
    {
        public string firstName;
        public string lastName;
    }
    class Program
    {
        public static void Modify(Person y)
        {
            y.firstName = "Me";
            y.lastName = "Myself";
        }
        static void Main(string[] args)
        {
            Person p = new Person(); //see class Person defined above
            Modify(p);
            Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
            Console.ReadKey();
        }
    }
}
```

输出：The person is: Me Myself

这里所展示的是：对象作为引用类型，传递的是其地址，因此其值可以被被调用方法修改。

具体发生的情况是：当对象被传递时，编译器本质上将方法 Modify 的声明中参数 y 设置为 Main 中 person p 的内存地址。现在我们有两个变量（Modify 中的 y 和 Main 中的 p）指向同一个对象。

请用这个类比来思考：我有一张写着某人地址的纸条，我想把地址给你。我可以把我的纸条给你，也可以把地址抄到另一张纸上并保留我的原纸条。在这种情况下，我把地址抄到了另一张纸上并给了你。

- 8. 如果 person p 按如下修改（以粗体显示）使用 ref 选项传递，与前一个练习的代码相比有什么不同？

```
public static void Modify(ref Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(ref p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

输出没有区别（如预期），但是，在这种情况下，我们实际上是将 Main 中的 p 传递给了方法 Modify！使用前一个练习中的类比，Main 实际上是把 Main 写有 p 地址的那张纸条给了 Modify。如果 Modify 丢失了纸条（通过在方法 Modify 中将 y 设置为 null），那么 Main 和 Modify 都将不再拥有该地址（即我们对该对象的任何引用都将丢失，实际上该对象本身也将在内存中丢失！）。实际上，一旦垃圾回收器看到没有对该对象的引用，它就会销毁该对象。

- 9. 预测这段代码的输出，其中我们在前面所示的方法 Modify 中将 y 设置为 null。

```
public static void Modify(ref Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
    y = null;
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(ref p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

当我们在 Main 中尝试打印 p.firstName 和 p.lastName 的值时，将发生 System.NullReferenceException 异常。这是因为，使用我们之前的类比：将写有地址的纸条传递给另一个方法，该方法随后“碎纸”了纸张（通过将 y 设置为 null），Main 不再知道在哪里找到 p 了！它（Main）将自己写有 p 地址的纸条给了 Modify，Modify 碎纸了这张纸，因此 Main 不再知道 p 在哪里！

- 10. 预测这段代码的输出。（在这段代码中，我们不再按引用传递 p，但在方法 Modify 中将 y 设置为 null）。

```
public static void Modify(Person y)
{
    y.firstName = "Me";
    y.lastName = "Myself";
    y = null;
}
```

```
static void Main(string[] args)
{
    Person p = new Person();
    Modify(p);
    Console.WriteLine("The person is: {0} {1}", p.firstName, p.lastName);
    Console.ReadKey();
}
```

输出：The person is Me Myself





将 y=null 设置在此代码中在 Main 中没有产生负面影响，因为当我们按值传递 p 时，我们所做的，借用“纸上地址”的比喻，就是将 p 的地址复制到另一张纸上并交给方法 Modify。Modify 撕掉了它自己的纸张副本（通过设置 y=null！），但 Main 仍然在其原始纸张 p 上保留着地址。

- 11. 预测此代码的输出。

```csharp
using System;
using System.Text;

namespace PracticeYourCSharp
{
    struct Product
    {
        public string productName;
        public decimal price;
        public string[] ingredients;

        public Product(string name, decimal price)
        {
            this.productName = name;
            this.price = price;
            ingredients = new String[3];
        }
    }

    class Program
    {
        public static void Modify(Product prod01)
        {
            prod01.productName = "Rice Mix";
            prod01.price = 25.00m;
            prod01.ingredients[0] = "rice";
            prod01.ingredients[1] = "salt";
            prod01.ingredients[2] = "starch";
        }

        static void Main(string[] args)
        {
            Product product01 = new Product("Peas Mix", 1.0m);
            Modify(product01);
            Console.WriteLine("Product Name = {0}", product01.productName);
            Console.WriteLine("Price = {0}", product01.price);
            Console.WriteLine("Ingredients are: {0} {1} {2}", product01.ingredients[0],
                product01.ingredients[1], product01.ingredients[2]);
            Console.ReadKey();
        }
    }
}
```

输出
Product Name = Peas Mix
Price = 1.00
Ingredients are: rice salt starch

方法 Modify 尝试将产品名称从 Peas Mix 改为 Rice Mix，将价格从 1.00 改为 25.00，但因为结构体是值类型，当结构体按值传递时，其值类型字段和不可变的引用类型子字段无法被更改。然而，其引用类型子字段可以被更改，这就是为什么成分列表（即数组）是可修改的。

- 12. 如果从 Main 向 Modify 按引用传递 product01，输出是什么？将结果与前一练习中按值传递结构体的结果进行对比。

输出
Structures: Product Name = Rice Mix

| 内容 |
| --- |
| 价格 = 25.00 成分为：rice salt starch |
| 注释：当结构体实例 prod01 按引用传递时，被调用方法现在可以修改值类型的产品名称和价格。 |

- E1 (6.0) 对于练习 9，重写 Main 中的输出行，以防止在尝试打印对象字段时甚至发生异常。

提示：null-条件运算符。

## 第 29 章. 运算符重载

运算符重载是一个有趣的概念，它允许为你的目的重新定义标准运算符。本章提供练习，帮助你磨练此主题的技能。

| 1. | 术语 *运算符重载* 是什么意思？

*运算符重载* 是指在 C# 中为各种运算符（如 +、-、<、> 等）编写等效方法的功能的名称。

例如，如果我们有两个想要相加的矩阵，通常会使用我们创建并以如下方式调用的方法来表达加法：`matrix3=addMatrices(matrix1, matrix2)`。但是，使用运算符重载，我们可以编写一个方法来重载加号(+)运算符，并能够以更自然的方式表达相同的计算：
`matrix3 = matrix1 + matrix2.` |

| 2. | 使用第 24 章“类”中定义的 Square 类，我希望能够将两个 Square 类对象相加以生成另一个 Square 对象，使得新 Square 的边长等于一个正方形的边长，该正方形的面积等于相加的两个 Square 对象的面积之和。

具体来说，请为 Square 类编写代码以重载加号(+)运算符以支持此类功能。此重载运算符返回边长为计算所得边长的 Square 对象。

通过将边长分别为 5 和 9 的两个 Square 类对象相加来测试你的代码。打印生成的 Square 的 Length 字段。

```csharp
add this method to class Square
public static Square operator +(Square sq1, Square sq2)
{
    double area = sq1.Area() + sq2.Area();
    double length = Math.Sqrt(area);
    return new Square(length);
}

usage
static void Main(string[] args)
{
    Square sq01 = new Square(5);
    Square sq02 = new Square(9);
    Square square03 = sq01 + sq02; //the plus is "overloaded"
    Console.WriteLine("square03 has a side length of {0}", square03.GetSideLength());
    Console.ReadKey();
}
``` |

| 3. | 使用重载的 + 运算符，将长度分别为 5、10 和 15 的三个 Square 类对象相加。打印生成的 Square 的长度字段。

```csharp
usage
static void Main(string[] args)
{
    Square sq01 = new Square(5);
    Square sq02 = new Square(10);
    Square sq03 = new Square(15);
    Square square04 = sq01 + sq02 + sq03;
    Console.WriteLine("square04 has a side length of {0}", square04.GetSideLength());
    Console.ReadKey();
}
``` |

| 4. | 为 Square 类重载 > 和 < 运算符。这些方法应接收两个 Square 对象。对于重载 > 运算符的方法，如果第 1 个对象在长度/面积上大于第 2 个对象，则返回 True，否则返回 False。对于接收相同参数的重载 < 运算符方法，返回相反的结果。

通过从 Main 调用 > 运算符的方法来测试它，使用边长分别为 5 和 9 的两个 Square 对象。如果第 1 个 Square 对象的大小小于第 2 个，则打印此事实。如果它大于第 2 个，则打印此事实。

（将以下两个方法添加到 Square 类）|

```csharp
public static Boolean operator >(Square sq1, Square sq2)
{
    if (sq1.length > sq2.length)
        return (true);
    else
        return (false);
}
public static Boolean operator <(Square sq1, Square sq2)
{
    if (sq1.length < sq2.length)
        return (true);
    else
        return (false);
}
Usage
static void Main(string[] args)
{
    Square sq01 = new Square(5);
    Square sq02 = new Square(9);
    if (sq01 > sq02)
        Console.WriteLine("sq01 is bigger then sq02");
    else
        Console.WriteLine("sq01 is smaller then sq02");
    Console.ReadKey();
}
```

使用第 24 章练习 57 中定义的 Circle 类，我希望能够将两个 Circle 对象的面积相加以生成另一个 Circle 对象，使得新 Circle 的半径等于一个圆的半径，该圆的面积等于相加的两个 Circle 对象的面积之和。具体来说，请为 Circle 类编写代码以重载加号(+)运算符以支持此类功能。此重载运算符返回半径为计算所得半径的 Circle 对象。通过将半径分别为 12 和 8 的两个 Circle 对象相加来测试它。打印生成的 Circle 的半径。

```csharp
add this method to class Circle
public static Circle operator +(Circle c1, Circle c2)
{
    double area = c1.Area() + c2.Area();
    double radius = Math.Sqrt(area / Math.PI);
    return new Circle(radius);
}
Usage
static void Main(string[] args)
{
    Circle c01 = new Circle(12);
    Circle c02 = new Circle(8);
    Circle c03 = c01 + c02; //the plus is "overloaded"
    Console.WriteLine("circle03 has a radius of {0}", c03.getRadius());
    Console.ReadKey();
}
```

- E1 为 Circle 类重载相等运算符 (==) 以比较传递给它的两个 Circle 对象的半径，如果半径相等则返回 true，如果半径不同则返回 false。

- E2 为 Circle 类重载减法运算符，以返回一个 Circle 对象，其半径等于一个圆的半径，该圆的面积由圆对象 A 的面积减去圆对象 B 的面积确定。

- E3 为 Circle 类重载乘法运算符，以返回一个 Circle 对象，其半径等于一个圆的半径，该圆的面积由圆对象 A 的面积乘以圆对象 B 的面积确定。





## 第 30 章. 属性

属性是 C# 中的一项功能，用于访问对象字段与给定类相关的计算，而无需直接访问字段（即不将其设为公共），或使用显式方法，同时呈现类似字段的语法。本章提供练习，帮助你练习使用属性的技能。

- 1. 什么是属性？
属性是一种称为访问器的特殊方法，用于访问对象的私有字段或从对象字段派生的计算值，或与类或类实例相关的计算，而无需向调用方法呈现方法，也无需将相关字段设为公共。由于其外观，属性让属性的使用者感觉字段正在被直接访问。

- 2. 列出使用属性的一些原因。
  - 1. 属性可用于以类似字段的语法呈公共接口，用于设置/获取私有字段。
  - 2. 属性可以通过暴露属性而非暴露其背后的支持字段的详细信息来隐藏实现细节，从而允许修改属性背后的详细信息，而无需强制非类成员访问相关类数据的方式发生变化。
  - 3. 在对象中获取和设置单个字段（或基于字段值的计算）是许多程序中的常见功能。如果没有属性，你将不得不为每个感兴趣的计算/私有字段显式编写公共 get 方法和公共 set 方法。属性允许访问同一字段中的数据，而无需调用方法，而是采用类似字段的语法。从这个意义上说，属性可以说是“语法糖”。

- 3. 在属性的上下文中，什么是 getter 访问器？
getter 访问器是返回给定属性所代表的字段/计算值的属性方法。
getter 方法始终名为 get。

- 4. 在属性的上下文中，什么是 setter 访问器？
setter 访问器是设置给定属性所代表的字段的属性方法。
setter 方法始终名为 set。

- 5. 解释与属性相关的关键字 value 的含义。
关键字 value 用于属性的 setter 方法中。它用于表示正在传递给 setter 的值。

- 6. 如何实现只读属性？
只读属性通过属性仅具有 getter 方法而没有 setter 方法来实现。

- 7. 举例说明你在本书中遇到的只读属性。
<string>.Length、DateTime.Now 和 List<T>.Count。
DateTime.Now 是静态属性的一个示例。此外，其内部不源自类本身的任何值，而是表示通过调用较低级别函数从系统时钟按需确定当前时间。这是一个属性示例，该属性不返回其类/对象的字段，而是执行与其所在类相关的计算，因为显然，确定当前日期和时间适合 DateTime 类。

- 8. 如何实现只写属性？
C# 不允许只写属性。

- 9. 如何实现读写属性？
读写属性通过为属性同时提供 setter 和 getter 访问器来实现。

- 10. 什么是静态属性？
静态属性是与类相关联而非与类实例相关联的属性。属性 DateTime.Now 是静态属性的一个示例。

- 11. 关于属性，“后备存储”的概念是什么？
当你有一个属性时，属性写入/读取的实际字段称为后备存储。这通常是相关对象中的一个私有字段。

- 12. 什么是自动/自动实现属性？
自动实现属性是指程序员在访问器（getter 和 setter 方法）中不执行任何逻辑，因此满足让编译器为属性实现一个私有后备存储（其名称你不知道也不关心）的属性。

- 13. 使用属性重写以下代码，分别针对字段 age、firstName 和 lastName：

```csharp
using System;

class Person
{
    private string firstName;
    private string lastName;
    private int age;

    public string getFirstName()
    {
        return (firstName);
    }
    public void setFirstName(string firstName)
    {
        this.firstName = firstName;
    }
    public string getLastName()
    {
        return (lastName);
    }
    public void setLastName(string lastName)
    {
        this.lastName = lastName;
    }
    public int getAge()
    {
        return (age);
    }
    public void setAge(int age)
    {
        if ((age >= 0) && (age < 250))
        {
            this.age = age;
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person p01 = new Person();
        p01.setFirstName("John");
        p01.setLastName("Doe");
        p01.setAge(50);
        Console.WriteLine("My name is {0} {1} and I am {2} year(s) old.", p01.getFirstName(),
            p01.getLastName(), p01.getAge());
        Console.ReadKey();
    }
}
```

```csharp
using System;

class Person
{
    private string firstName;
    private string lastName;
    private int age;

    public string FirstName
    {
        get { return (firstName); }
        set { firstName = value; }
    }
    public string LastName
    {
        get { return (lastName); }
        set { lastName = value; }
    }
    public int Age
    {
        get
        {
            return (age);
        }
        set
        {
            if ((value >= 0) && (value <= 250))
            {
                this.age = value;
            }
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person p01 = new Person();
        p01.FirstName = "John";
        p01.LastName = "Doe";
        p01.Age = 50;
        Console.WriteLine(p01.Age);
        Console.WriteLine("My name is {0} {1} and I am {2} year(s) old.", p01.FirstName,
            p01.LastName, p01.Age);
        Console.ReadKey();
    }
}
```

- 14. 重写上面的 Person 类，尽可能使用自动属性。

```csharp
using System;
class Person
{
    private int age;
    public string FirstName { set; get; }
    public string LastName { set; get; }
    public int Age
    {
        get
        {
            return (age);
        }
        set
        {
            if ((value >= 0) && (value <= 250))
            {
                this.age = value;
            }
        }
    }
}
```

- 15. (6.0) 查看练习 13 中的 Main 方法，使用属性初始化器重写 Person 类对象 p01 的实例化和属性初始化。

```csharp
Person p01 = new Person() { FirstName = "John", LastName = "Doe", Age = 50 };
```

- 16. 属性可以像方法一样声明为虚拟吗？
可以，因此它们可以在派生类中被重写。

- 17. 我有以下类定义：

```csharp
class Human
{
    public virtual string Gender
    {
        get
        {
            return ("unspecified");
        }
    }
}
```

从中派生一个名为 Male 的类，并重写属性 gender 以返回值“male”。

```csharp
class Male:Human
{
    public override string Gender
```

本练习的目的是展示属性可以是虚拟的，并且可以在派生类中被重写。

- 18. (6.0) 使用自动属性初始化器重写前一个练习及其解决方案。

```csharp
class Human
{
    public virtual string Gender { get; } = "unspecified";
}
class Male:Human
{
    public override string Gender { get; } = "male";
}
```

- 19. (6.0) 使用表达式体属性重写前一个练习的解决方案。

```csharp
class Human
{
    public virtual string Gender => "unspecified";
}
class Male:Human
{
    public override string Gender => "male";
}
```

- 20. 使用属性而不是方法重写以下代码。

```csharp
class Temperature
{
    // In this class we store the temperature in Fahrenheit, but we give the user the option
    // to set or retrieve it in Fahrenheit or Celsius.
    // Retrieving it in Celsius results in the code doing a conversion from Fahrenheit to Celsius.
    private float tempF;
    public Temperature(float temp) { tempF = temp; } // Input as fahrenheit to constructor
    public float getTempInf() { return(tempF); }
    public void setTempInf(float t) { tempF = t; }
    public float getTempInc() { return ((tempF - 32) * ((float)5 / (float)9)); }
    public void setTempInc(float tempC) { tempF = tempC * ((float)9 / (float)5) - 32; }
}
```

```csharp
class Temperature
{
    private float tempF;
    public Temperature(float temp) { tempF = temp; } //constructor
    public float TempInf
    {
        get { return (tempF); }
        set { tempF = value; }
    }
    public float TempInc
    {
        get { return (tempF - 32) * ((float)5 / (float)9); }
        set { tempF = value * ((float)9 / (float)5) - 32; }
    }
}
```

- 21. 属性可以按值传递吗？如果可以，为什么？如果不可以，为什么？

可以按值传递属性。原因是当按值传递字段/变量时，传递的是所传递字段/变量所包含的值，而不是变量本身；属性也是如此。





| | | 属性。 |
|---|---|---|
| 22. | 为什么属性不能像对象字段一样按引用传递给方法？ | 只有变量引用可以按引用传递；属性实际上是方法，因此不能按引用传递。 |
| 23. | 什么时候会选择使用方法来访问字段数据，而不是使用 getter/setter 方法？ | 当属性的访问时间不确定时，你会使用方法。例如，如果被访问的数据涉及访问远程数据库，这种访问显然比访问内存中的变量具有更高的延迟，那么使用方法会更好，因为属性从外观上被假定为其数据直接访问的字段。 |
| 24. | 什么是抽象属性？ | 抽象属性是不实现属性访问器，而将其留给子类实现的属性。抽象属性仅出现在抽象类中。 |
| E1 | 重写类章节中的类 Shape，为 Area 使用抽象属性，并在子类中重写它。 | |

## 第 31 章. 委托

委托的概念在 C# 中很重要，因为它便于将方法作为参数传递给其他方法，这一功能可以提高代码效率。委托还便于方法链。

本章的练习确保你对该主题有清晰的理解。

- 1. 什么是委托？举例帮助理解委托是什么以及它如何工作。

用最简单的话来说，它可以用这一行解释：委托是封装方法的对象。

委托对象是基于内置 System.Delegate 类的程序员定义类型（称为委托类型）的实例。委托类型的定义方式与方法声明类似。委托类型的实例是对象（委托对象），它们封装方法，从而使你能够像参数一样传递和使用方法。

委托对象还支持方法链，即单个委托可以配置为封装多个方法（这是通过 System.Delegate 类实际上重载了加法和减法运算符实现的），从而让你只需调用委托即可按顺序触发多个方法。

我们通过下面的示例来说明。

我们有两个方法，printFactorial 和 printCubed，其方法声明如下：

```
public void printFactorial(int x);
public void printCubed(int x);
```

请注意，它们都有相同的输入参数（一个 int），并且都有相同的返回类型（在此情况下为 void）。我们将很快将这些方法应用于委托。

### 步骤 1：声明委托类型
我们按如下方式声明委托类型：

```
public delegate void delegateNumberFunctions(int);
```

这只是“委托类型”定义。我们将这个特定的委托类型命名为 delegateNumberFunctions。从定义可以看出，该委托类型可以代替接受一个 int 并返回 void 的方法。

### 步骤 2：实例化委托对象/实例
现在我们有了委托类型，按如下方式“实例化”一个委托：

```
delegateNumberFunctions del01;
```

我们现在有一个委托对象 del01，它是委托类型 delegateNumberFunctions 的实例。

### 步骤 3：将方法分配给委托
我们现在将方法分配给这个委托对象。

```
del01 = printFactorial; // we assign the method printFactorial to the delegate object
del01+= printCubed; // we assigned another method to del01, so it will run the methods
                   // printFactorial and printCubed in the order in which they were
                   // assigned to the delegate. Adding more than one method to a delegate
                   // instance is called delegate chaining; the delegate object is then called a
                   // multi-cast delegate.
```

### 步骤 4：使用/运行委托对象
例如，如果我们运行以下代码行：

```
del01(3);
```

发生的情况是，分配给委托对象的方法 printFactorial(3) 和 printCubed(3) 按其分配给 del01 的顺序被调用。

### 委托的修改：移除方法

如果我们运行以下代码行：del01 = del01 - printCubed；它将从 del01 中移除原本会运行的方法 printCubed。如果我们随后运行以下代码行：del01(3)；则只会调用方法 printFactorial(3)，因为我们刚刚从 del01 可以运行的方法列表中移除了 printCubed。

注意：在我们之前的示例中，我们指出我们的委托类型可以代替接受一个 int 并返回 void 的方法。然而，通过协变特性，委托可以代替声明返回类型的子类作为返回类型。通过逆变特性，委托可以代替定义参数的父类作为参数类型。协变和逆变超出了本书的范围。

- 2. 解释委托链概念的含义。

委托链是指委托对象可以被分配多个方法的功能。当调用委托对象时，方法会按照它们被分配给委托对象的顺序运行。

实现这种链接的方式只是使用加法运算符（+）（参见前一个练习中的示例）。

如果希望从链中移除任何方法，则只需在委托对象上使用减法运算符（-）来移除该方法（参见前一个练习答案中的示例）。

当我们为委托链接方法时，该委托称为多播委托。

- 3. 当我们有一个带有一组链式方法的委托，每个方法都返回一个值时，运行委托时返回的值是什么？

链中最后一个运行的方法的返回值即为委托返回的值。

- 4. 创建一个声明为 float Add2Ints(int a, int b); 的方法，它返回一个 float，即传递给它的两个整数相加的结果。该方法还应打印语句 "The sum is <result>"。

从 Main 中为值 9 和 10 调用此方法，通过委托调用该方法。打印委托的返回值。

```
using System;

namespace practiceYourCSharp
{
    class Program
    {
        public static float Add2Ints(int a, int b)
        {
            Console.WriteLine("The sum is {0}", (a + b));
            return(a + b);
        }

        public delegate float delNumberOperations(int x, int y); // delegate type definition

        static void Main(string[] args)
        {
            delNumberOperations del01; // Declare the delegate object
            del01 = Program.Add2Ints; // Assign the method to the delegate

            // Now test it
            Console.WriteLine(del01(9, 10));
            Console.ReadKey();
        }
    }
}
```

- 5. 扩展前一个练习的解决方案以支持以下两个新方法：
  1. float Mult2Ints(int, int); 它将传递给它的数字相乘，然后打印语句 "The multiplication is <result>"，并以 float 形式返回结果。
  2. float div2Ints(int, int); 它将传递给它的第一个数字除以第二个数字（浮点除法），打印语句 "The division is <result>"，并以 float 形式返回计算结果。

使用单个委托对象，从 Main 方法为数字对 7 和 9 依次调用这三个方法。让 Main 打印被调用委托实例返回的值。

```
using System;

namespace practiceYourCSharp
{
    class Program
    {
        public static float Add2Ints(int a, int b)
        {
            Console.WriteLine("The sum is {0}", (a + b));
            return (a + b);
        }
        public static float Mult2Ints(int a, int b)
        {
            Console.WriteLine("The multiplication is {0}", (a * b));
            return (a * b);
        }
        public static float Div2Ints(int a, int b)
        {
            Console.WriteLine("The division is {0}", ((float)a / (float)b));
            return (a / b);
        }
        public delegate float delNumberOperations(int x, int y);
        static void Main(string[] args)
        {
            delNumberOperations del01; // Declare the delegate object
            del01 = Program.Add2Ints; // chain the methods
            del01 += Program.Mult2Ints;
            del01 += Program.Div2Ints;
            // now test it out.
            Console.WriteLine(del01(7, 9));
            Console.ReadKey();
        }
    }
}
```

注意：观察委托本身的返回值是它调用的最后一个方法 Div2Ints 的返回值。

- 6. 我们有以下类：

```
public class Person
{
    public string Name;
    public Person(string Name) { this.Name=Name;}
    public static void Hotwater() { Console.WriteLine(" hot water");}
    public static void Teabag() { Console.WriteLine(" tea bag"); }
    public static void Sugar() { Console.WriteLine(" sugar");}
    public static void Milk() { Console.WriteLine(" milk");}
    public delegate void del01(); // This is the delegate type declaration
    public del01 teaMakingOrder; // This is an instance of the delegate type in question
}





}
```

请注意，委托类型定义和委托类型实例是类的成员。
还要注意，这些方法涉及制作一杯茶的原料。

编写一个程序，使用上面的 Person 类，在无限循环中执行以下操作：

- 1. 询问一个人的姓名（不区分大小写）。为 List<Person> 中的每个 Person 对象创建一个对象。
- 2. 如果 List<Person> 中没有已表示的用户（应使用 Person 的 Name 字段作为搜索键），则向用户显示一个菜单，要求他使用原料（Hotwater、Teabag、Sugar 和 Milk）的首字母，指示他将原料放入杯中制作茶的顺序。
- 3. 按顺序将与茶制作原料相关的各个方法分配给委托对象 teaMakingOrder（即按用户将原料放入茶杯的顺序在对象中链接方法）。
- 4. 如果 List<Person> 中已有此类用户，则输出语句“<user> is already in here and their tea making order is:”并使用委托打印出他们的茶制作顺序。
- 5. 当用户在被问及姓名时输入 Q 或 Quit（不区分大小写）时，跳出无限循环。

```csharp
using System;
using System.Collections.Generic;
namespace practiceYourCSharp
{
public class Person
{
public string Name;
public Person(string Name) { this.Name = Name; }
public static void Hotwater() { Console.WriteLine(" hot water"); }
public static void Teabag() { Console.WriteLine(" tea bag"); }
public static void Sugar() { Console.WriteLine(" sugar"); }
public static void Milk() { Console.WriteLine(" milk"); }
public delegate void del01(); // This is the delegate type declaration
public del01 teaMakingOrder; // This is an instance of the delegate type in question
}
class Program
{
static void checkCustomerExists(List<Person> list01, string name,
ref bool exists, ref Person p)
{
int count = 0;
exists = false;
if (list01.Count < 1) return;
do
{
if (list01[count].Name.Equals(name))
{
exists = true;
p = list01[count];
break;
}
count++;
}while (count < list01.Count);
}
static void Main(string[] args)
{
List<Person> personList = new List<Person>();
```

```csharp
bool exitProgram = false;
while (exitProgram != true)
{
    Console.Write("\nWhat is your name please? ");
    string name = Console.ReadLine();
    name = name.ToLower();
    if ((name.Equals("q")) || (name.Equals("quit")))
    {
        return; // Exit the program
    }
    bool customerExists = false;
    Person currentPerson = null;
    checkCustomerExists(personList, name, ref customerExists, ref currentPerson);
    if (customerExists == true)
    {
        Console.WriteLine("You are already registered {0}. Here is your order of ingredients in making your tea: ", name);
        currentPerson.teaMakingOrder();
    }
    else
    {
        Console.Write("What order do you make your tea? (Indicate in order by the first character of each ingredient): ");
        Console.Write("Hot Water(H)\nTea(T)\nSugar(S)\nMilk(M):");
        string teaOrder = Console.ReadLine();
        Person p1 = new Person(name);
        teaOrder = teaOrder.ToUpper();
        // Note, no great error checking here. Note the way the addition operator is
        // overloaded for delegates to support chaining the running of methods
        for (int k = 0; k < teaOrder.Length; k++)
        {
            if (teaOrder[k] == 'H') p1.teaMakingOrder += Person.Hotwater;
            if (teaOrder[k] == 'T') p1.teaMakingOrder += Person.Teabag;
            if (teaOrder[k] == 'M') p1.teaMakingOrder += Person.Milk;
            if (teaOrder[k] == 'S') p1.teaMakingOrder += Person.Sugar;
            personList.Add(p1);
        }
    }
}
}
}
```

| 7. 委托是引用类型还是值类型？ | 委托是引用类型。请记住，它是一个封装方法的对象。 |

## 第 32 章。异常

异常的概念在 C# 中非常重要，因为它提供了一种在程序执行期间可能发生的异常情况时优雅处理的方法。本章介绍了一些练习，有助于理解异常的概念，并有助于澄清在 C# 程序中异常处理的适当和必要位置。

| 1. | **什么是异常？**<br>异常是由 C# 运行时引擎、第三方库，甚至你自己的应用程序代码，由于 C# 运行时引擎、第三方库、你的应用程序甚至计算机本身中出现不可接受的情况/条件而引发的警报通知。不可接受条件的示例包括但不限于：尝试除以 0、尝试访问超出数组边界、尝试访问不存在的文件/目录，以及内存不足错误。<br>异常的设计目的是确保你作为程序员能够优雅地处理异常情况。<br>当出现此类条件时，除非你作为程序员编写了代码来 "捕获" 异常，否则程序的运行实际上会被中止。<br>为了 "捕获" 异常，可能 "抛出" 异常的代码必须包含在 try 块中，因为只有在你实际尝试捕获时，异常才会被捕获。 |
| 2. | **为什么你应该确保捕获可能抛出的每个异常？**<br>1. 捕获每个异常的一个关键原因是，当抛出异常但未显式捕获时，程序会停止运行！异常程序终止对最终用户是不可接受的。<br>2. 捕获异常可确保应用程序有机会从错误中优雅恢复，确保最终用户最多只因异常情况而遭受最小损失。 |
| 3. | **运行下面的程序并观察它将抛出的异常。**<br>```csharp<br>using System;<br>class Program<br>{<br>    static void Main(string[] args)<br>    {<br>        int a = 5;<br>        int b = 0;<br>        Console.WriteLine(a / b);<br>        Console.WriteLine("After the calculation\n");<br>        Console.ReadKey();<br>    }<br>}<br>```<br>这将抛出 System.DivideByZeroException 异常。<br>程序甚至不会执行到输出字符串 "After the calculation" 的那一行。 |
| 4. | **修改前一个练习中的程序以捕获抛出的异常。你的异常捕获块应打印出语句 "I caught the exception!"**<br>```csharp<br>using System;<br>class Program<br>{<br>    static void Main(string[] args)<br>    {<br>        int a = 5;<br>        int b = 0;<br>        try<br>        {<br>            Console.WriteLine("{0}/{1}={2}", a, b, (a/b));<br>        }<br>        catch (System.DivideByZeroException)<br>        {<br>            Console.WriteLine("I caught the exception!");<br>        }<br>        Console.WriteLine("After the calculation\n");<br>        Console.ReadKey();<br>    }<br>}<br>``` |

5. 尝试访问未初始化对象引用的这段代码会产生什么异常？

```
```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int length = s.Length;
        Console.ReadKey();
    }
}
```
```

抛出的异常是 System.NullReferenceException 异常。

6. 修改前一个练习中的程序以捕获抛出的异常，并打印出异常的消息。

```
```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        try
        {
            int length = s.Length;
        }
        catch (System.NullReferenceException x)
        {
            Console.WriteLine("Exception caught.");
            Console.WriteLine("{0}", x.Message);
        }
        Console.ReadKey();
    }
}
```
```

7. 说明下面代码抛出哪个异常。

```
```csharp
using System;
class Program
{
    static void Main(string[] args)
    {
        int x1 = int.MaxValue;
        int x2 = int.MaxValue - 1000;
        int x3;
        checked
        {
            x3 = x1 + x2;
        }
    }
}
```
```

抛出的异常是 System.OverflowException 异常。

8. 修改前一个练习中的程序以捕获抛出的异常，并打印出文本 “I caught the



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

#### 输出

发生了除以零的情况。正在重新抛出此异常！
在 main...已捕获异常。

#### 观察/解释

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

#### 输出

在 Main...已捕获异常。

#### 观察/解释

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

#### 输出

发生了除以零的情况。正在重新抛出此异常！
外部 try 块...已捕获异常。

#### 解释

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

## 第 33 章. 字符编码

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




### 11. 什么是 Unicode 编码方案？

Unicode 编码方案（简称 Unicode 转换格式，即 UTF）是一种标准方案，用于表示 Unicode 空间中的字符。存在多种不同的方案，每种方案的侧重点不同；例如，UTF-8 是一种最适合用于已知有大量符合 ASCII 规范的数据的场景的方案，因为 UTF-8 能高效地将这些数据编码为一个字节。不过，UTF-8 是一种可变字节方案，可能不适合用于文件查找目的。UTF-16 是一种固定 2 或 4 字节的方案，如果你的应用程序使用所有 BMP 字符，那么每个字符都统一用 2 字节表示。UTF-32 是一种固定 4 字节的方案，每个字符使用 4 字节，不过如果你不使用高于 BMP 的平面中的字符，这可能被视为空间浪费。

### 12. 列出当前最常见的 Unicode 编码方案的名称。

UTF-8, UTF-16, UTF-32

### 13. BMP 中实际有多少个已分配的代码点？

BMP 中实际预定义的代码点范围仅为以下两个：0000 - D7FF 和 E000 - FFFF。两个范围之间的间隙不得用于表示由 2 字节表示的字符。另请注意，在上述第 2 个范围内，E000 到 F8FF 未预定义；这些是 BMP 中的“私有使用区”。

### 14. 为什么 BMP 代码点范围中存在间隙？

这样做是为了让 UTF-16 能够支持高于 BMP 的代码平面。BMP 代码点编号方案中的间隙对应于范围 D800 - DFFF。该范围内的值用于指示并表示数据流中即将出现来自高于 BMP 的代码平面的字符。请回顾，UTF-16 使用 2 字节或 4 字节来表示每个字符。在给定的 UTF-16 数据流中，如果所有 65536 个字符都用于表示字符，我们如何知道何时应该查看 2 字节或 4 字节？因此，我们需要在 0 - FFFF 空间内一个数字范围，用作指示器，让任何解释数据流的内容知道它应该评估 4 字节以解释为字符，而不仅仅是 2 字节。

### 15. 4 字节 UTF-16 编码字符的前 2 字节被称为什么？

前导代用项（以前称为高代用项）。

### 16. 4 字节 UTF-16 编码字符的第 1 对字节的数字范围是什么？

0xD800 - 0xDBFF

### 17. 4 字节 UTF-16 编码字符的第 2 对字节被称为什么？

后继代用项（以前称为低代用项）。

### 18. 4 字节 UTF-16 编码字符的第 2 对字节的十六进制数字范围是什么？

0xDC00 - 0xDFFF

### 19. 描述 ASCII 编码方案。

ASCII 是一种早于 Unicode 的字符编码方案。它是一种 7 位方案，因此仅支持 0-127 = 128 个字符。

### 20. 什么是 UTF-8，UTF-8 编码一个字符使用多少字节？

UTF-8 是一种可变字节编码方案，使用有效的 1 到 4 字节来编码字符。

### 21. UTF-8 与 ASCII 之间有什么关系？

UTF-8 设计为与 ASCII 向后兼容，因此 ASCII 是 UTF-8 的子集。ASCII 字符集中的字符是 UTF-8 在其值 0-127 中编码的字符。

### 22. 一个 UTF-16 字符占用多少字节？

2 或 4。UTF-16 表示的基本字符以 16 位（2 字节）表示（这涵盖了 BMP 中的字符）。大多数语言的字符都在 BMP 范围内；但是，如果使用 BMP 外的字符，则有必要用 4 字节来表示该字符。不过请注意，我们遇到的大多数字符都在 BMP 范围内，因此只需要 2 字节。与 UTF-8 形成对比，UTF-8 是一种可变字节编码方案。

### 23. UTF-32 占用多少字节？

每个字符固定 4 字节。

### 24. C# 中 char 类型使用的字符编码是什么？

UTF-16。也就是说，如果字符在 BMP 中（大多数使用的字符都在其中），则每个字符将由 2 字节表示。但是，如果你有超出 BMP 的字符，C# 将使用 2 个字符（4 字节）来表示相关字符。请注意，在 C# 中，单词“Unicode”用于表示 UTF-16。

### 25. 在 C# 中，表示一个 char 使用多少字节？

char 定义为占用 2 字节。你可以通过执行以下代码来验证这一点：Console.WriteLine(sizeof(char)); char 类型的数字范围与 ushort 相同，范围为 0000 到 FFFF（十六进制），因此可以完全表示 BMP 中的每个代码点。

### 26. 在 C# 中，超出 BMP 的字符如何表示？

C# 将使用必要的尽可能多的字符来表示相关字符，因此对于 BMP 以上的任何内容，它将使用 2 个字符（即 4 字节）来表示该字符，一个字符用于前导代用项，一个字符用于后继代用项。请注意，如果你将非 BMP 平面字符的值赋给 char，那么你作为程序员，必须将前导代用项赋给一个 char，并将后继代用项赋给紧随其后的 char（暗示使用 char 数组）。

### 27. 给出以下字符在 ASCII、UTF-8、UTF-16、UTF-32 中的十六进制编码：'A', '€', '7', '8', 'é'

提示：在网上查找转换器，或查看 www.unicode.org

| 字符 | ASCII | UTF-8 | UTF-16 | UTF-32 |
| :--- | :--- | :--- | :--- | :--- |
| A | 41 | 41 | 00 41 | 00 00 00 41 |
| € | 不在标准英文 ASCII 范围内 | E2 82 AC | 20 AC | 00 00 20 AC |
| 7 | 37 | 37 | 00 37 | 00 00 00 37 |
| 8 | 38 | 38 | 00 38 | 00 00 00 38 |
| é | E9 | C3 A9 | 00 E9 | 00 00 00 E9 |

### 28. 查看 ASCII 表，十进制值 36 指的是什么字符？

美元符号 ($)

### 29. 字符 '$' 的 UTF-16 表示是什么？

U+0024 0024 (Hex) = 36 Decimal

### 30. 编写一个代码片段，将十进制值 40 赋给 char c1 并打印出该字符。

char c1 = (char)40;
Console.WriteLine(c1);

打印出的字符是左括号字符。 (

### 31. 将非 BMP 数字映射到 BMP 平面

我们有代码点 U+20213。手动确定该代码点转换为的前导代用项和后继代用项。另外，编写一个代码片段，展示如何打印出与该代码点对应的字符（由于该值大于 FFFF，显然这将需要由 4 字节（即 2 个字符）表示）。

首先，你注意到值 20213 大于 FFFF，因此该数字不在 BMP 中。结果，你必须将其分解为前导代用项和后继代用项值（这意味着该字符占用 4 字节 = 2 个字符）。你可以使用转换公式手动计算，或查找可为你执行转换的转换器/计算器。

手动转换如下：

首先，确定前导代用项...

20213 - 10000 = 10213

接下来转换为二进制：0001000000010000010011（必须为 20 位长度）

识别高 10 位：0001000000

将这些加到 D800：= D840。这是前导代用项。

现在，计算后继代用项...

识别先前二进制数的低 10 位：1000010011

将这些加到 DC00：= DF13。这是后继代用项。

你看到这两个数字（代用项）是如何映射到 BMP 中留空的 16 位范围内以指示代用项对的。

现在来看代码片段：

char[] cArray01 = new char[2];
cArray01[0] = '\xD840'; // The leading surrogate
cArray01[1] = '\xDF13'; // The trailing surrogate
string s1 = new String(cArray01);

注意：控制台最多只能直接支持扩展 ASCII 字符，因此，它不会打印出可识别的字符，而是会使用“替换字符”来代替它无法打印的字符。因此，虽然这超出了本书的范围，但如果你熟悉 Windows Presentation Foundation 编程，请将此字符串放入 TextBox 中，它将向你显示实际的字符。

### 32. 对前一个练习中的字符串 s1 应用以下代码的结果是什么？

Console.WriteLine(s1.Length);

它返回一个不正确的值 2。

返回的值不正确，是因为字符串中只有一个字符，但是的，它由 2 个字符表示。

结论：对于非 BMP 范围字符，使用所讨论的 String 类的 Length 属性不会（至少在当前版本的 C# 中）产生正确的结果。

### 33. 使用 StringInfo 类，编写返回上述字符串正确长度的代码行。

代码片段如下（确保包含 `using System.Globalization`）：

StringInfo s101 = new StringInfo(s1);
Console.WriteLine(s101.LengthInTextElements);

这将返回正确的长度，即 1。

因此，为了正确计算字符串中“字符数”（即人类会计数的方式），StringInfo 是应使用的正确类。

### 34. 手动确定代码点 U+112201 的前导代用项和后继代用项。

前导代用项 = D884

后继代用项 = DE01




35. 我有一个char数组，包含以下UTF-16值：0023、D800、DE03、FFF0和0439。编写一个程序，遍历该数组并打印出每个元素以及它是前导代理、后继代理还是BMP字符。提示：Char.IsHighSurrogate、Char.IsLowSurrogate

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            char[] charArray01 = new char[]{'\x0023','\xD809','\xDE03','\xFFE0','\x0439'};
            for(int i=0; i<charArray01.Length;i++)
            {
                if(Char.IsHighSurrogate(charArray01[i])==true)
                Console.WriteLine("({0:X} hex is a high surrogate", (int)charArray01[i]);
                else if(Char.IsLowSurrogate(charArray01[i])==true)
                Console.WriteLine("({0:X} hex is a low surrogate", (int)charArray01[i]);
                else
                Console.WriteLine("({0:X} hex is in BMP", (int)charArray01[i]);
            }
            Console.ReadKey();
        }
    }
}
```

36. StreamWriter类将文件写入磁盘时使用的默认编码方案是什么？

它使用UTF-8编码。以下代码片段展示了如何确认这一点：StreamWriter sw = new StreamWriter{<give name of a new file>}; Console.WriteLine(sw.Encoding); Console.ReadKey;

### 字符串编码类型之间的转换

37. 字节序 什么是字节序？同时描述什么是小端序和大端序。

字节序是指在内存中存储字节时，用于解释构成一个字（2字节）的字节顺序所选用的约定。我们将以字CDF1为例。该值在内存中将占用两个字节。在此示例中，我们将使用内存位置[0]和[1]。小端系统会将低字节存储在较低编号的内存位置，将高字节存储在较高编号的内存位置，因此在此示例中，内存位置的值将为：[0] = F1 [1] = CD。大端系统会将最高有效字节存储在较低地址（类似于从左到右书写拉丁文字）。这会导致字CDF1存储为：[0] = CD [1] = F1。

38. 手动写出字符'h'的UTF-8、UTF-16和UTF-32编码（十进制）。

UTF-8 : 72 UTF-16: 0 72 UTF-32: 0 0 0 72

39. 手动写出字符串'He'的UTF-8、UTF-16和UTF-32编码（十进制）。

UTF-8 : 72 101 UTF-16: 0 72 0 101 UTF-32: 0 0 0 72 0 0 0 101

40. 使用UnicodeEncoding对象和字符串变量s01="He"、s02="He"和s03="e"，编写一个程序，打印出以下内容：
1. 表示每个字符串所使用的字节数
和
2. 表示该字符串的实际十六进制字节。
注意：在C#中，当提到"Unicode"一词时，特指UTF-16。

```csharp
using System;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        public static void PrintBytes(byte[] x)
        {
            if (x.Length == 0) return;
            for (int i = 0; i < x.Length; i++)
            {
                Console.Write("{0:X} ", x[i]);
            }
            Console.WriteLine();
        }

        static void Main(string[] args)
        {
            UnicodeEncoding enc01 = new UnicodeEncoding();
            string s01 = "Hi";
            int byteCount = enc01.GetByteCount(s01);
            Console.WriteLine("Byte count={0}", byteCount);
            byte[] ba01 = enc01.GetBytes(s01);
            PrintBytes(ba01);
            Console.WriteLine();

            string s02 = "He";
            byteCount = enc01.GetByteCount(s02);
            Console.WriteLine("Byte count={0}", byteCount);
            byte[] ba02 = enc01.GetBytes(s02);
            PrintBytes(ba02);
            Console.WriteLine();

            string s03 = "é";
            byteCount = enc01.GetByteCount(s03);
            Console.WriteLine("Byte count={0}", byteCount);
            byte[] ba03 = enc01.GetBytes(s03);
            PrintBytes(ba03);
            Console.ReadKey();
        }
    }
}

输出：
字节数=2
48 00
字节数=4
48 00 65 00
字节数=2
AC 20
```

41. 解释为什么在上面的答案中，以变量string01为例，字节被打印为48 00，这与它们应有的顺序相反。

代码输出48 00（即单词中的字节按反序打印）的原因是，C#和代码运行所在的x86处理器都采用了小端序方案。

在评估每个字符时，其字节按小端序放入字节数组，因此较低序值被放入[x]，较高序值被放入[x+1]。

解决方法是在访问/打印此类数据时注意字节序。

42. 重新做练习40的解答，确保输入字符串的字节按正确顺序输出（即考虑字节序）。

```csharp
public static void PrintBytes(byte[] x)
{
    if (x.Length == 0) return;
    if(x.Length % 2==1)
    {
        int newlength = x.Length + 1;
        // Then extend the array and pad it with one byte
        // so that it has an even number of bytes
        // You see, since we are assessing the bytes in pairs
        // and UTF-8 might not give an even number of bytes
        Array.Resize(ref x,newLength);
        x[(newLength-1)] = 0;
    }
    string outStr = "";
    for (int i = 0; i < x.Length; i += 2)
    {
        short short01 = BitConverter.ToInt16(x, i);
        outStr += short01.ToString("X") + " ";
    }
    Console.WriteLine(outStr);
}
```

注释：这里我们看到BitConverter.ToInt16考虑了数据的字节序，访问数据的低字节和高字节，并按高字节然后低字节的正确顺序呈现。

43. 对于给定字符串s1="Hello"，针对以下每种编码（UTF-16，在C#中称为"Unicode"，UTF-8和UTF-32），打印出以下信息：
* 正在应用的编码名称
* 该编码被视为位于其上的Windows代码页
* 在给定编码方案中用于编码该字符串的字节数
* 该字符串被编码为的实际字节

```csharp
static void Main(string[] args)
{
    UnicodeEncoding enc01 = new UnicodeEncoding();
    Console.WriteLine(enc01.BodyName);
    Console.WriteLine(enc01.CodePage);
    string s01 = "Hello";
    int byteCount = enc01.GetByteCount(s01);
    Console.WriteLine("byte count={0}",byteCount);
    byte[] ba01 = enc01.GetBytes(s01);
    PrintBytes(ba01);
    Console.WriteLine();
    UTF8Encoding enc02 = new UTF8Encoding();
    Console.WriteLine(enc02.BodyName);
    Console.WriteLine(enc02.CodePage);
    byteCount = enc02.GetByteCount(s01);
    Console.WriteLine("byte count={0}",byteCount);
    ba01 = enc02.GetBytes(s01);
    PrintBytes(ba01);
    Console.WriteLine();
    UTF32Encoding enc03 = new UTF32Encoding();
    Console.WriteLine(enc03.BodyName);
    Console.WriteLine(enc03.CodePage);
    byteCount = enc03.GetByteCount(s01);
    Console.WriteLine("byte count={0}",byteCount);
    ba01 = enc03.GetBytes(s01);
    PrintBytes(ba01);
    Console.ReadKey();
}
```

E1 编写一个转换器，将BMP值转换为其前导代理和后继代理值。

## 第 34 章. 文件流 I

C#的文件流功能有助于对文件输入和输出进行精细控制。文件流支持文件的特定读/写模式、特定文件访问模式、特定文件共享权限，以及对写入文件所用编码方案的控制。

本章将锻炼您对上述细节以及各种文件操作（如读取、写入、追加、查找和修改文件内容）的技能。这些练习涉及使用`FileStream`、`BinaryReader/Writer`和`StreamReader/Writer`对象。

本章中的练习和答案将有助于巩固您对C#中文件流的理解。

在前一章中，您已经使用位于文件流之上的类层完成了一些从磁盘写入和读取文件的工作；然而，使用文件流可以让您对从磁盘读取和写入的内容及方式拥有更大的控制权。

注意：虽然C#中的流不仅涉及磁盘系统，但本书的重点将放在从磁盘读取和写入磁盘上。

| M | 在`Desktop`上手动创建名为`fstests`的文件夹。我们将把此文件夹作为本章编码练习的主文件夹。 | |
|---|---|---|
| 1. | 如果为不存在的文件使用`Append`模式初始化`FileStream`，结果是什么？ | 该文件将被创建。 |
| 2. | 如果对已存在的文件使用`Create`模式初始化`FileStream`，结果是什么？ | 文件将被覆盖。 |
| 3. | 如果对已存在的文件使用`CreateNew`模式初始化`FileStream`，结果是什么？ | 将抛出异常。 |
| 4. | 如果对不存在的文件使用`Open`模式初始化`FileStream`，结果是什么？ | 将抛出异常`System.IO.FileNotFoundException`。 |
| 5. | 如果对文件使用`Truncate`模式初始化`FileStream`，结果是什么？ | 文件将被截断，即内容被擦除，因此文件大小变为0。 |
| 6. | 在先前创建的目录`fstests`中，对名为`test_file_01.txt`的文件使用`Create`模式初始化`FileStream`。捕获任何潜在的异常。在创建后立即关闭流。<br>using System;<br>using System.IO;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string dirName01 = "fstests";<br>            string fileName01 = "test_file_01.txt";<br>            try<br>            {<br>                Environment.CurrentDirectory = |



```csharp
Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
+ Path.DirectorySeparatorChar + dirName01;

// In effect, change directory to the directory fstests

FileStream fs01 = new FileStream(fileName01, FileMode.Create);
Console.WriteLine("File {0} created\n", fileName01);
fs01.Close();

}
catch (Exception e)
{   Console.WriteLine(e.Message); }
Console.ReadKey();

}
}
}
```

注释：注意此代码中 try 块的起始位置。

### 预期结果
如果未抛出任何异常，请查看文件夹 fstests 内部；文件 test_file_01.txt 将已被创建，大小为 0。

手动打开刚创建的文件 test_file_01.txt。在其中输入你的姓名，然后保存并关闭它。注意文件的大小。

7. 重新运行上面练习 6 中的代码，并解释其对文件 test_file_01.txt 的影响。

### 预期结果
文件内容被清除（即文件已被截断为大小为 0），因为文件模式 Create 会覆盖已存在的文件。

8. 尝试使用模式 CreateNew 在上面的文件 test_file_01.txt 上创建 FileStream。

代码：修改练习 6 的解决方案以使用 FileMode.CreateNew。
### 预期结果
将抛出一个异常 System.IO.IOException（并由此代码捕获），指示文件已存在，因为 CreateNew 确实只会在文件不存在时尝试创建新文件。

9. 解释以下 FileAccess 成员的含义：
- Read
- Write
- ReadWrite

1. Read - 表示用于访问该文件的 FileStream 仅用于读取文件，而不用于写入。如果尝试使用它进行写入，将导致异常。
2. Write - 表示用于访问该文件的 FileStream 仅用于写入文件，而不用于读取。如果尝试使用它进行读取，将导致异常。
3. ReadWrite - 表示用于访问该文件的 FileStream 可同时用于读取和写入文件。

10. 以下内容有什么区别：
`FileAccess.Read|FileAccess.Write`
和
`FileAccess.ReadWrite`

没有区别。FileAccess 是位枚举，因此在第 1 个语句中，我们正在“打开读取标志并同时打开写入标志”。第 2 个语句只是第 1 个语句的简写。

通过右键单击文件并在显示的窗口中适当设置权限，手动将文件 test_file_01.txt 的权限修改为只读。

11. 编写一个程序，尝试以追加模式和 FileAccess 写入模式打开先前创建的测试文件 test_file_01.txt。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

### 预期结果
将发生异常，因为我们正在尝试获取对已指定为只读的文件的写入访问权限。

12. 解释文件共享权限的概念。
在此上下文中，文件共享权限是指你希望其他流能够以何种模式访问你当前已打开流的文件。例如，在打开用于写入的流时，你可能认为允许其他应用程序打开同一文件的流进行读取是可以接受的，但在你向流写入时不允许写入。在其他情况下，你可能甚至不希望任何其他应用程序打开该文件的流进行读取或写入，而在另一些情况下，你可能满足于其他 FileStream 在你同时写入和读取文件时也进行写入和读取。

13. 解释以下每个文件共享枚举选项：
- None
- Read
- ReadWrite
- Write

- None – 使用此选项打开 FileStream 后，没有其他 FileStream 能够并发出于任何目的访问该文件。
- Read – 使用此选项打开 FileStream 时，其他 FileStream 能够同时访问该文件进行读取。
- ReadWrite – 使用此选项打开 FileStream 时，其他 FileStream 可以同时读取和写入打开的文件。
- Write – 使用此选项打开 FileStream 时，其他 FileStream 可以同时写入文件，但不允许读取文件。

注意：即使你设置了这些选项中的任何一个，访问文件的其他应用程序的特定行为也可能阻止它们利用你的应用程序设置的文件共享选项；例如，其他应用程序可能希望独占访问文件。

手动修改文件 test_file_01.txt 的权限，以移除之前设置的只读权限。
另外，再次在文件中输入你的姓名并保存。

14. 按以下方式修改练习 11 的解决方案：
- 添加属性 FileShare.None。
- 在关闭 FileStream 的行之前添加语句 Console.ReadKey();。
运行代码；它将在 Console.ReadKey() 行处暂停。在暂停期间，手动尝试使用记事本打开先前创建的文件 test_file_01.txt 并报告结果。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append,
                FileAccess.Write,
                FileShare.None);
                Console.ReadKey(); // Hold it here while you open the file manually.
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

### 预期结果
尝试在记事本中手动打开文件时，由于文件上设置了 FileShare.None 选项，记事本无法打开。记事本会给出类似以下的消息：“进程无法访问该文件，因为它正由另一进程使用”。

| 15. 将前一练习解决方案中的 FileShare 模式更改为 FileShare.Read。重新运行上述实验，这次在程序暂停时手动向文件添加文本，然后尝试保存。描述所见结果。 | 预期结果<br>尝试在记事本中手动打开文件时，记事本将打开该文件。记事本确实允许向文件输入数据，但在尝试保存数据时，记事本指出：“进程无法访问该文件，因为它正由另一进程使用”，因此不允许我们保存修改。 |
| 16. 如何确定现有文件当前是否正被另一应用程序访问？ | 解决方案是尝试使用 FileMode.Open、FileAccess.Read 和 FileShare.None 打开该文件。如果返回异常，则你知道另一应用程序正在访问该文件。 |
| 17. 执行以下操作：<br>1. 编写一个程序，使用上述解决方案中所述的选项打开文件 test_file_01.txt，在步骤 3 之前不要运行此程序。<br>2. 使用 Microsoft Word 打开该文件。<br>3. 运行步骤 #1 中编写的程序。<br>说明你的观察结果。 | using System;<br>using System.IO;<br>namespace PracticeYourCSharp<br>{<br>class Program<br>{<br>static void Main(string[] args) |



```csharp
{
    string dirName01 = "fstests";
    string fileName01 = "test_file_01.txt";
    try
    {
        Environment.CurrentDirectory =
        Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
        Path.DirectorySeparatorChar + dirName01;
        // In effect, change directory to the directory fstests
        FileStream fs01 = new FileStream(fileName01, FileMode.Open,
        FileAccess.Read,
        FileShare.None);
        fs01.Close();
    }
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadKey();
}
```

### 观察

代码将抛出异常，因为另一个程序已经打开了该文件。我们的代码是为了检查另一个应用程序是否已经打开了此文件；我们通过尝试获取其独占锁来实现此检查。

异常的文本将类似于“进程无法访问文件 <文件名>，因为它正由另一个进程使用。”

### 注意

由于记事本处理其打开的文件的方式，我们不得不为此实验使用 Microsoft Word；记事本似乎不会在其打开的文件上保持打开的 FileStream，而是选择在需要写入磁盘时稍后重新获取 FileStream。

- 18. 在 C# 中，char 占用多少字节，为什么？

char 占用两个字节。

char 用于表示 Unicode UTF-16 编码的字符，这些字符要么占用 2 字节（对于 BMP 中的每个字符），要么每个占用 4 字节。如果需要支持需要 4 字节的字符，则在这种情况下将使用 2 个 char（总共占用 4 字节）。

- 19. 在文件 test_file_01.txt 上打开一个 FileStream 并打印出文件的大小。
（如果文件中没有任何数据，请使用记事本将您的名字输入其中，并计算您输入的字符数（包括空格）。）

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            long length = 0;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open);
                length = fs01.Length;
                fs01.Close();
                Console.WriteLine("The length is {0}", length);
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

### 预期结果

报告的此文本文件长度应等于您输入的字符数（如果您输入的字符在您的代码页的 ASCII 范围内）。

- 20. 鉴于如前所述 C# 中的 char 由两个字节表示，为什么流的长度正好是文件中的字符数，而不是两倍？

原因很明显，因为此文件由记事本以 ASCII 或 UTF-8 编码保存；对于输入的字符，它们都适合 ASCII 字符集（或 UTF-8 的前 127 个字符范围），每个字符仅需要一个字节来表示。

- 21. ASCII 字符集的优点和缺点是什么？

**优势：** ASCII 字符集占用空间较小。它每个字符只需要一个字节。
**劣势：** 它无法支持超过有限多样性的字符，因此不适合多语言数据集。

关于字符集和字节编码的这些编码练习的相关性将在本章后面变得明显。您需要熟悉 ASCII 字符、char 类型、Unicode 字符以及 `char` `String` 编码的大小和关系概念，才能享受本章中的练习。

- 22. FileStream 写入和读取的数据类型是什么？

字节。

这意味着 FileStream 本地将传递给它的数据视为字节流，而不是 char 流或任何其他类型。

- 23. 将一个 FileStream 的内容复制到另一个 FileStream

使用相应的 FileStream 方法，将文件 `test_file_01.txt` 复制到同一目录下名为 `test_file_02.txt` 的新文件中。

通过目视验证新文件及其内容的创建。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string fileName02 = "test_file_02.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.Read);
                FileStream fs02 = new FileStream(fileName02, FileMode.Create, FileAccess.Write);
                fs01.CopyTo(fs02);
                Console.WriteLine("Copying done");
                fs01.Close();
                fs02.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

使用 FileStream.Write 方法将文本 "\nMary had a little lamb.\n" 添加到文件 test_file_01.txt。将这些内容作为 ASCII 字符流写出，而不是 C# 使用的默认 UTF-16。使用记事本查看生成的文件。

提示：Encoding.ASCII.GetBytes(string01)

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string newline = Environment.NewLine;
            string string01 = newline + "Mary had a little lamb" + newline;

            // Convert the string to a byte Array with an encoding type of ASCII.
            // byte[] byteArray01 = Encoding.ASCII.GetBytes(string01);

            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;

                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
                fs01.Write(byteArray01, 0, byteArray01.Length);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

读取文件 test_file_01.txt 的所有内容，将其转换为字符串并打印出来。

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[fs01.Length];
                fs01.Read(byteArray01, 0, (int)fs01.Length);
                //We wrote it out in ASCII so we now convert it from ASCII to a string
                string01 = Encoding.ASCII.GetString(byteArray01);
                Console.WriteLine("The file contents are:\n{0}", string01);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

注意：关于解决方案中第一个高亮行，这是因为我们知道正在读取的这个特定文件占用的空间小于 int（FileStream.Read 将其作为参数），而且是一个相当小的文件，因此我们能够将文件长度强制转换为 int 并指示一次性完成读取。通常，您应该在循环中分块读取文件，直到读取完所有内容。分块读取的原因是存在磁盘可能不会一次性将整个文件返回给您的风险，因此您必须通过 Read 向磁盘请求所需内容，检查已获得的内容，如果不匹配，则继续请求，直到获得所有请求的内容。

- 26. 重写上述练习的解决方案，但这次请安全地分块读取文件。假设文件大小适合整数。

提示：<FileStream>.Read(byte[] array, int offset, int count)

```csharp
using System;
using System.IO;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[(int)fs01.Length];
```





```csharp
int bytesReadSoFar=0;
int numBytesToRead=(int)fs01.Length;
int bytesReadThisTime;
while(numBytesToRead > 0)
{
    bytesReadThisTime = fs01.Read(byteArray01, bytesReadSoFar, numBytesToRead);
    bytesReadSoFar += bytesReadThisTime;
    numBytesToRead = numBytesToRead - bytesReadSoFar;
}
//We wrote it out in ASCII so we now convert it from ASCII to a string
string01 = Encoding.ASCII.GetString(byteArray01);
Console.WriteLine("The file contents are:\n{0}", string01);
fs01.Close();
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}
```

### 27. 编写一个程序，使用 FileStream.Write 方法将文本 "Mary had a little lamb" 写入目录 fstests 中的新文件 test_file_03.txt，编码格式为 UTF-16。
另外，打印以下内容：(1) 字符串的长度和 (2) 生成的文件的长度。解释这两个长度之间的任何差异。
提示：Encoding.Unicode.GetBytes(<string>)

```csharp
using System;
using System.IO;
using System.Text;
namespace PracticeYourCSharp
{
class Program
{
static void Main(string[] args)
{
string dirName01 = "fstests";
string fileName01 = "test_file_03.txt";
string newline = Environment.NewLine;
string string01 = "Mary had a little lamb";
//Print out the string length
Console.WriteLine("The length of the input string = {0}", string01.Length);
//Now translate the string to a string of bytes for the FileStream to write
//We are however writing a UTF-16 string.
//Don't forget that C# calls UTF-16 Unicode!
byte[] byteArray01 = Encoding.Unicode.GetBytes(string01);
try
{
//Change directory to the directory fstests
Environment.CurrentDirectory =
Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
Path.DirectorySeparatorChar + dirName01;
FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
fs01.Write(byteArray01, 0, byteArray01.Length);
//Print out the file size
Console.WriteLine("File size = {0}", fs01.Length);
fs01.Close();
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}
```

### 观察/解释

输入字符串长度为 22 个字符，这产生了 44 个字符的文件大小。原因是 UTF-16 每个字符占用 2 个字节。

### 28. 方法 FileStream.Seek 的作用是什么？

当流打开时，有一个“光标”，FileStream 使用它来跟踪文件中的当前位置。关于文件的任何操作都相对于光标的位置。可以通过使用方法 FileStream.Seek 显式地将此光标前后移动。这种前后移动非常有用，因为我们并不总是按顺序访问文件内容，因此在不需要时，能够在文件中从一个位置跳转到另一个位置，比逐字节遍历文件更高效。使用此方法的一个例子是，当我们拥有已知固定大小的数据集时，可以将光标以相关数据集的固定大小的倍数移动，以定位所需的数据集，而不是遍历文件中的每个字节。

### 29. 解释以下三个常量的含义：

- 1. System.IO.SeekOrigin.Begin
- 2. System.IO.SeekOrigin.Current
- 3. System.IO.SeekOrigin.End

- 1. Begin – 此常量用于相对于文件开头执行查找操作。例如，<FileStream>.Seek(10,System.IO.SeekOrigin.Begin); 表示从文件开头查找 10。
- 2. Current – 此常量用于相对于光标当前位置执行查找操作。
- 3. End – 此常量用于相对于文件末尾执行查找操作；由于相对数可以是负数，因此可以用于向后遍历文件。

- M 手动将文件 test_file_01.txt 的内容修改为 "Mary had a little lamb"。

### 30. 编写一个程序，将文件 test_file_01.txt 中的单词 "Mary" 更改为 "John"。回顾该文件为 ASCII 格式。之后，读取文件内容并将其打印到控制台。

在记事本中打开文件以确认运行程序后的内容。

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01 = "John";
            string fileContents;
            byte[] byteArray01 = Encoding.ASCII.GetBytes(string01); //convert "john" to ASCII
            byte[] byteArray02; // We will use this to read the contents back
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
                + Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.ReadWrite);
                // The 'cursor' starts at the beginning of the file when using this
                // particular file mode.

                // Write the first 4 bytes in byteArray01 to the current cursor
                // position of the file.
                fs01.Write(byteArray01, 0, 4);

                byteArray02 = new byte[fs01.Length]; // we are going to use this
                // to read the file contents
                // Now move the 'file cursor' to a position 0 bytes away from the
                // beginning, i.e., to the start of the file.
                fs01.Seek(0, System.IO.SeekOrigin.Begin);

                fs01.Read(byteArray02, 0, (int)fs01.Length);

                fileContents = Encoding.ASCII.GetString(byteArray02);
                // Conversion of the ASCII byte array to a string.
                Console.WriteLine("The file contents are now: {0}", fileContents);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

注释
请注意解决方案中的注释。
可尝试的一个实验：你可以注释掉包含 fs01.Seek 的行，并观察结果输出。
（首先将文件重置为其原始内容）。

### BinaryWriter、BinaryReader、StreamWriter、StreamReader

FileStream 类提供了对文件内容按字节进行精细控制的功能。在迄今为止使用 FileStream 写入数据的练习中，我们先将数据转换为字节数组。然而，有时我们只想将 C# 字符串（为 Unicode）、整数、浮点数等写入磁盘，而无需直接关心字节级别的情况。我们现在转到更高层，以便于读写；即 BinaryWriter/BinaryReader 和 StreamWriter/StreamReader。

### 31. 解释为什么会选择 BinaryWriter/Reader 而不是 StreamWriter/Reader。

如果您的数据包含二进制数据，例如 mpeg 文件、jpeg 文件，则应选择 BinaryWriter/Reader。但是，如果您的数据仅包含“文本”数据，例如字符串和数字，则应选择 StreamWriter/Reader，因为它主要用于文本数据的表示。

请注意，BinaryWriter/Reader 是 StreamWriter/Reader 能够处理的事物的有效 Writer/Reader。

### 32. 使用 BinaryWriter，将以下值存储到先前使用的目录 fstests 中的文件 file_01.bin 中；55, 22, 44, 870.1, "hello"。

（因此我们正在写入 int32、int32、int32、float 然后是字符串类型的数据）。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_01.bin";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.OpenOrCreate,
                FileAccess.ReadWrite);
                BinaryWriter bw01 = new BinaryWriter(fs01);
                bw01.Write(55); bw01.Write(22); bw01.Write(44); bw01.Write(870.1);
                bw01.Write("Hello");
                bw01.Close(); // Also closes the underlying stream
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

### 33. 使用 BinaryReader，读回前一个练习中写出的数据并将其打印到控制台。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_01.bin";

            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.Read);

                BinaryReader br01 = new BinaryReader(fs01);

                // Since we know what we wrote, let's read & print
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadInt32());
                Console.WriteLine(br01.ReadDouble());
                Console.WriteLine(br01.ReadString());

                br01.Close(); // This also closes the underlying stream.
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

注意：BinaryReader 要求您知道写入文件的数据类型及其顺序。例如，如果文件中包含单一类型的数据，则编写循环从文件读取数据非常简单。如果向文件写入混合数据，则您的程序需要知道数据的类型和顺序。

### 34. 使用 BinaryWriter，将 1000 到 1115 的整数写入文件，然后使用 BinaryReader 将它们读回并打印出来。





```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_02.bin";

            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.OpenOrCreate,
                    FileAccess.ReadWrite);

                BinaryWriter bw01 = new BinaryWriter(fs01);
                for (int i = 1000; i < 1115; i++)
                    bw01.Write(i);

                // Alright, now read them back using a loop.
                Console.WriteLine("At the reader");
                BinaryReader br01 = new BinaryReader(fs01);
                br01.BaseStream.Position = 0;

                // Says "set the underlying stream to the start"
                // We could also have written fs01.Seek(0, SeekOrigin.Begin);

                long length = fs01.Length;
                int iInput;

                for (long count = 0; count < fs01.Length; count += sizeof(Int32))
                {
                    iInput = br01.ReadInt32();
                    Console.WriteLine(iInput);
                }

                bw01.Close(); // Also closes the underlying stream
                br01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

| # | Question | Answer |
|---|---|---|
| 35 | BinaryWriter如何存储数字？ | BinaryWriter以数字在内存中存储的相同格式存储数字。例如，int在内存中占用4字节；BinaryWriter将仅使用4字节以int变量在内存中表示的相同格式将其存储在文件中。 |
| 36 | BinaryWriter在存储字符串前预置什么数据，为什么？ | BinaryWriter在写出任何字符串前都会预置该字符串的长度。之所以这样做，是为了让BinaryReader在被指示从文件读取字符串时，知道应该读取多少字节。 |
| 37 | 对于FileStream，如果我们想定位到某个位置，我们使用Seek方法。BinaryReader/Writer的等效Seek方法是什么？ | <BinaryReader/Writer>.BaseStream.Position = <int position> 可以将BaseStream理解为“底层流”。 |

### StreamWriter 与 StreamReader

- 38. 使用StreamWriter，将以下三行打诗写入目录fstests中名为rhyme.txt的文件：Mary had a little lamb little lamb Mary had a little lamb that was as white as snow。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "rhyme.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.OpenOrCreate,
                FileAccess.ReadWrite);

                StreamWriter sw01 = new StreamWriter(fs01);
                sw01.WriteLine("Mary had a little lamb");
                sw01.WriteLine("little lamb");
                sw01.WriteLine("Mary had a little lamb that was as white as snow");
                sw01.Close(); // Mary closes the underlying stream
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.WriteLine(e.ToString());
            }
            Console.ReadKey();
        }
    }
}
```

- 39. 使用StreamReader，从先前创建的文件rhyme.txt中读取数据并将数据输出到控制台。

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "rhyme.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.ReadWrite);
                StreamReader sr01 = new StreamReader(fs01);
                while (sr01.Peek() != -1)
                {
                    string s = sr01.ReadLine();
                    Console.Write("({0})\n", s);
                    //Note that we have to add \n to the end of our output so that its prints out properly
                }
                sr01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.WriteLine(e.ToString());
            }
            Console.ReadKey();
        }
    }
}
```

- 40. 使用StreamWriter，将数字17写入名为number.txt的文件，然后打印出文件长度。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "number.txt";

            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;

                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.ReadWrite);
                StreamWriter sw01 = new StreamWriter(fs01);
                sw01.Write(17);
                Console.WriteLine("The file length = " + fs01.Length);
                sw01.Close(); // Also closes the underlying stream
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.WriteLine(e.ToString());
            }
            Console.ReadKey();
        }
    }
}
```

Note: 请将此文件大小与使用BinaryWriter写出此类整数值时的文件大小进行对比。

- 41. 使用StreamReader，读回先前练习中写入文件的数据，并将其转换回整数。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "number.txt";
            int i01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.ReadWrite);
                StreamReader sr01 = new StreamReader(fs01);
                while (sr01.Peek() != -1)
                {
                    string s = sr01.ReadLine();
                    if (Int32.TryParse(s, out i01))
                        Console.WriteLine("The recovered integer = {0}", i01);
                    Console.WriteLine("{0}", s);
                }
                sr01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.WriteLine(e.ToString());
                Console.ReadKey();
            }
        }
    }
}
```

| E1 | 编写一个程序，可以读取长度大于int.MaxValue的文件的内容。 |
|---|---|
| E2 | 对比本章中展示的文件处理方法与第16章中使用File类的文件处理方法。 |

## 第 35 章. 文件流II：深入探讨文件I/O

本章旨在确保读者对将文件写入磁盘时到底写入了什么有更深入的理解，并考虑编码因素。本章建立在紧接其前一章的基础上。

为了理解和欣赏本章，读者需要学习过第33章 字符编码以及第34章 文件流I。

本章使用的关键类包括FileStream、BinaryReader、BinaryWriter、StreamReader、StreamWriter和Encoding。

- 1. 编写一个程序，使用StreamWriter及其默认编码（UTF-8）将整数值37保存到文件中，并使用FileMode.Create。使用BinaryReader将内容读回到字节数组中，并解释其内容。

(之所以使用BinaryReader，是因为我们想查看写入磁盘的精确字节，而BinaryReader是此类操作的正确类)。

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            // directory for output on the desktop. Must already exist.
            string fileName01 = "file_03.bin";
            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
                    + Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Create,
                    FileAccess.ReadWrite);
                StreamWriter sw01 = new StreamWriter(fs01);
                sw01.Write(37);
                sw01.Flush(); // Make sure it writes it to disk before we go read it.
                BinaryReader br01 = new BinaryReader(fs01);
                br01.BaseStream.Seek(0, SeekOrigin.Begin); // back to the start of the stream
                // Now read it in as a string of bytes
                byte[] byteArray = br01.ReadBytes((int)fs01.Length);
                // We cast to int only because we know it is a short file
                Console.WriteLine("The number of bytes read = {0}", byteArray.Length);
                Console.WriteLine("The bytes are:"); // Now write the bytes out
                for (int x = 0; x < byteArray.Length; x++)
                    Console.Write(byteArray[x]);
                Console.WriteLine(" ");
                br01.Close(); // This also closes the underlying stream.
            }
        }
    }
}
```



catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
}

输出：51 55（它表示文件中只有2个字节，以下是它们的值）

解释/分析：（如你所知，StreamWriter的默认编码方案是UTF-8，对于ASCII范围内的字符是相同的，因此对于该数字范围内的项目，你可以查看UTF-8表或ASCII表）。我们注意到输出是51 55。我们可以查看UTF-8转换表或ASCII表来转换这些值。我们发现51和55分别对应字符3和7……我们写了什么？37！这意味着StreamWriter写入的是给定内容的字符串表示。

2. 使用StreamWriter编写一个程序，将数字289.57存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。（只需修改前一题的解决方案代码）。

输出：50 56 56 46 53 55（它表示文件中有6个字节，以下是它们的值）

解释/分析：查看ASCII表或UTF-8表，我们将这些字节转换如下：[2][8][9][.][5][7]……简而言之，即289.57的字符串表示。可以清楚地看到，我们给出的值已转换为UTF-8字符串并写入文件，与前一题相同。

3. 使用StreamWriter编写一个程序，将字符'€'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。（只需修改前一题的代码）。

输出：226 130 172（文件中有3个字节，以下是它们的值）。

这转换为E2 82 AC（十六进制）。

解释/分析：必须查阅UTF-8表来翻译这组字符（这超出了ASCII字符范围）；UTF-8表将确认这3个字节是字符'€'的UTF-8表示。本练习只是确认StreamWriter的默认输出编码是UTF-8。

4. 编写一个使用BinaryWriter将数字37写入文件的程序。使用BinaryReader将内容读回到字节数组并解释内容。

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_03.bin";
            try
            {
                Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Create, FileAccess.ReadWrite);
                BinaryWriter bw01 = new BinaryWriter(fs01);
                bw01.Write(37);
                bw01.Flush(); // Make sure it writes it.
                BinaryReader br01 = new BinaryReader(fs01);
                br01.BaseStream.Seek(0, SeekOrigin.Begin); // Back to the start of the stream
                // Now read it in as a string of bytes
                byte[] byteArray = br01.ReadBytes((int)fs01.Length);
                Console.WriteLine("The number of bytes read = {0}", byteArray.Length);
                // Now write the bytes out
                for (int x = 0; x < byteArray.Length; x++)
                {
                    Console.Write(byteArray[x]);
                    Console.Write(" ");
                }
                br01.Close(); // This also closes the underlying stream.
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
        }
    }
}
```

输出：37 0 0 0（它表示文件中只有4个字节，以下是它们的值）。
解释/分析：BinaryWriter以数字在内存中存储的形式写出数字。数字37是一个int（在内存中占用4字节），这就是为什么文件中返回了四个字节。数据以反向字节顺序写入文件。正确/自然的字节顺序是0 0 0 37。将其转换回十进制表示，我们得到37。
这意味着BinaryWriter写入的是数值类型的实际内存表示。

- 5. 使用值950重复相同的实验。
- 输出：读回的内容是：182 3 0 0
- （它是反向字节顺序，因此我们将字节设置为正确顺序：0 0 3 182）。
- 将其转换回十进制表示，我们得到原始值 3*2^8 + 182 = 950

- 6. 使用值65801重复相同的实验。
- 发现：打印的内容是9 1 1 0，因此我们手动将其转换为正确/自然的字节顺序，即0 1 1 9。我们将其转换为十进制如下：0*2^24 + 1*2^16 + 1*2^8 + 9 = 65801

- 7. 你观察到BinaryWriter写入数据的方式与StreamWriter写出数据的方式之间有哪些主要区别？
- StreamWriter将要写出的内容转换为字符串，然后以UTF-8编码并写出。另一方面，BinaryWriter获取数据的内部表示并以这种方式写入目标文件（如果需要，会带有一些前置字段）。

- 8. 使用BinaryWriter，将单精度浮点数289.57写入文件。使用BinaryReader将内容读回到字节数组并解释内容。
- 考虑字节顺序后，得到的字节为以下4个字节：67 144 200 246
- 这对应于存储单精度浮点值的IEEE格式。
- 将此与StreamWriter存储相同数据的方式进行对比。

- 9. 使用StreamWriter，将字符'A'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。
- 输出：65
- 这是字符A的UTF-8表示。
- 因此，对于单个字符（非数字），BinaryWriter只是写出相关字符的UTF-8表示。

- 10. 使用BinaryWriter，将字符'€'存储到文件中。使用BinaryReader将内容读回到字节数组并解释内容。
- 输出：226 130 172（十进制）
- 这是字符€的UTF-8表示。
- 因此，对于单个非数字字符，BinaryWriter只是写出相关字符的UTF-8表示。在此情况下，这与StreamWriter相同。

- 11. 使用StreamWriter，将字符串"Hello"存储到文件中。使用BinaryReader读取内容并解释内容。
- 输出：72 101 108 108 111
- 查看UTF-8表（对于这些字符，ASCII表足够了），这对应于：
- [H] [e] [l] [l] [o]

12. 使用BinaryWriter，将字符串"Hello"存储到文件中。使用BinaryReader读取内容并解释内容。

5 72 101 108 108 111

我们看到前缀5，表示后面跟着一个5字符的字符串。但是，字符串的其余部分与StreamWriter的情况完全相同。

总结/结论：StreamWriters始终将数据（无论是字符串、char还是数字）转换为字符串，默认将其编码为UTF-8，然后写出。然而，BinaryWriters对于数字，使用数字的内部表示作为写出数字的格式。BinaryWriter以UTF-8表示写出char和字符串数据；对于字符串，数据前面会加上一个指示字符串长度的前缀。

## 第 36 章. 将对象保存到磁盘：序列化与反序列化（简介）

有时需要将对象保存到磁盘以便稍后检索。在本书迄今为止的工作中，我们没有保留对象状态信息。在本章中，我们将介绍涉及将对象转换为可存储形式（序列化）、将其保存到磁盘，然后从磁盘读回序列化对象并将其还原为对象形式（反序列化）的练习。

本章使用的关键类包括`Stream`和`BinaryFormatter`。

| No. | Question | Answer |
|---|---|---|
| 1. | 解释序列化和反序列化的概念。 | 序列化是将对象转换为所选形式（二进制、XML、SOAP）并将其存储到或传输到所选位置的手段，该位置可以是平面文件、数据库、内存或网络。反序列化是获取序列化数据并将其转换回原始对象形式的过程。 |
| 2. | 为什么要序列化对象？ | 序列化在以下场景中很有用（不限于这些）：当你希望在程序会话之间保留对象状态（例如游戏中的角色状态）以及当你希望以目标系统可用于重建对象的形式将对象传输到另一个系统时。 |
| 3. | C#中存在哪些类型的序列化？请简要描述。 | 1. 二进制序列化 – 这将对象转换为并存储为字节流。2. XML序列化 – 这将相关对象的字段按用户指定的架构形式放入XML流中。3. SOAP序列化 – 这实际上是XML序列化的一种变体，它将对象序列化为符合SOAP规范的XML流。 |
| 4. | 二进制序列化和XML序列化之间有哪些关键区别？ | 二进制序列化可以序列化被序列化类型的所有字段，而XML序列化仅序列化公共属性和字段；简而言之，XML序列化不保留被序列化类型的完整保真度。 |
| 5. | 如何使类可序列化？ | 在要序列化的类定义上方添加以下特性（包括括号）：`[Serializable]` |
| 6. | 结构体可序列化吗？ | 可以。与类的方式相同。 |
| 7. | 如果给定类可序列化，其子类是否自动可序列化？ | 不可以。`[Serializable]`特性必须放在每个打算可序列化的类上方；子类不会从其父类继承`[Serializable]`特性。 |
| 8. | 反序列化对象时会调用对象的构造函数吗？ | 不会。如果构造函数不仅仅初始化字段值（字段值在序列化中被保留），则应注意这一点。 |
| 9. | 鉴于下面的程序，编写代码以实现对象circle01的二进制序列化和反序列化。 | 要验证代码的正确运行，请序列化对象circle01，然后将类Circle的序列化对象恢复到新对象circle02，并打印其面积、周长和直径，以证明circle02的值确实对应于circle01的值。 |

```csharp
[Serializable]
public class Circle
{
    private float radius;
```





```csharp
public Circle(float radius)
{
    this.radius = radius;
}
public double area
{
    get { return (Math.PI * radius * radius); }
}
public double circumference
{
    get { return (Math.PI * 2 * radius); }
}
public double diameter
{
    get { return (2 * radius); }
}
public float GetRadius()
{
    return (radius);
}
}
```

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.IO;
using System.Runtime.Serialization; // For serialization
using System.Runtime.Serialization.Formatters.Binary; // For serialization

namespace PracticeYourCSharp
{
    // Add the statement [Serializable] to the top of the circle class
    [Serializable]
    public class Circle
    {
        //Class Circle definition placed here
    }

    class Program
    {
        public static void SerializeCircle(Circle x, string serFile)
        {
            // -- Serialization method --
            BinaryFormatter formatter = new BinaryFormatter();
            Stream stream = new FileStream(serFile, FileMode.Create, FileAccess.Write, FileShare.None);

            formatter.Serialize(stream, x);
            stream.Close();
        }

        public static Circle DeSerializeCircle(string serFile)
        {
            // -- Deserialization method --
            BinaryFormatter formatter = new BinaryFormatter();
            Stream stream = new FileStream(serFile, FileMode.Open, FileAccess.Read, FileShare.Read);
            Circle x = (Circle)formatter.Deserialize(stream);
            stream.Close();
            return (x);
        }

        static void Main(string[] args)
        {
            Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
            string serFile = "ser01.bin";
            // The file into which we will store the data on the desktop.
            Circle circle01 = new Circle(12.53F);
            Console.WriteLine("this type is {0}", circle01.GetType().Name);
            Console.WriteLine("radius = {0}", circle01.GetRadius());
            Console.WriteLine("Area = {0}", circle01.area);
            Console.WriteLine("Diameter = {0}", circle01.diameter);
            Console.WriteLine("Circumference = {0}", circle01.circumference);
            Console.WriteLine("Now going to serialize");
            SerializeCircle(circle01, serFile);

            Console.WriteLine("Now going to deserialize");
            Circle circle02 = DeSerializeCircle(serFile);
            // We've deserialized circle01 into circle02. Let's look at the values of circle01 to
            // indeed prove that we deserialized properly.
            Console.WriteLine("this type is {0}", circle02.GetType().Name);
            Console.WriteLine("radius = {0}", circle02.GetRadius());
            Console.WriteLine("Area = {0}", circle02.area);
            Console.WriteLine("Diameter = {0}", circle02.diameter);
            Console.WriteLine("Circumference = {0}", circle02.circumference);
            Console.ReadKey();
        }
    }
}
```

10. 我们有以下 Circle 对象，已放入 List<Circle> 中，如下所示：
Circle circle_01 = new Circle(2.5F); Circle circle_02 = new Circle(3.5F);
Circle circle_03 = new Circle(12F); Circle circle_04 = new Circle(25F);
List<Circle> circleList01 = new List<Circle>();
circleList01.Add(circle_01); circleList01.Add(circle_02); circleList01.Add(circle_03);
circleList01.Add(circle_04);
编写一个程序，对该 List<Circle> 进行序列化然后反序列化，并打印反序列化列表中每个 Circle 对象的半径。
向前面的练习中添加以下方法：

```csharp
public static void SerializeCircleList(List<Circle> x, string serList)
{
    // -- Serialization method --
    BinaryFormatter formatter = new BinaryFormatter();
    Stream stream = new FileStream(serList, FileMode.Create, FileAccess.Write, FileShare.None);
    formatter.Serialize(stream, x);
    stream.Close();
}

public static List<Circle> DeSerializeCircleList(string serList)
{
    // -- Deserialization method --
    BinaryFormatter formatter = new BinaryFormatter();
    Stream stream = new FileStream(serList, FileMode.Open, FileAccess.Read, FileShare.Read);
    List<Circle> x = (List<Circle>)formatter.Deserialize(stream);
    stream.Close();
    return (x);
}
```

```csharp
static void Main(string[] args)
{
    Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
    string serfile = "ser01.bin"; // The file into which we will store the data on the desktop.
    Console.WriteLine("Going to serialize this circle list of circles of radius 2.5,
    3.5,12.25");
    Circle circle_01 = new Circle(2.5F); Circle circle_02 = new Circle(3.5F);
    Circle circle_03 = new Circle(12F); Circle circle_04 = new Circle(25F);
    List<Circle> circlelist01 = new List<Circle>();
    circlelist01.Add(circle_01); circlelist01.Add(circle_02); circlelist01.Add(circle_03);
    circlelist01.Add(circle_04);
    SerializeCircleList(circlelist01, serfile);
    Console.WriteLine("Serialization of circle list done. Now going to deserialize it");
    List<Circle> circlelist02 = DeSerializeCircleList(serfile);
    Console.WriteLine("The circle list has been deserialized");
    foreach (Circle cc in circlelist02)
    {
        Console.WriteLine("The radius is {0}", cc.GetRadius());
    }
}
```

E1 除了之前定义的 Circle 类之外，我还有一个如下定义的 Square 类：

```csharp
public class Square
{
    private float length;
    public Square(float length)
    {
        this.length = length;
    }
    public double area
    {
        get { return (length * length); }
    }
    public double perimeter
    {
        get { return (length * 4); }
    }
    public float Getlength()
    {
        return (length);
    }
}
```

我们有以下对象：一个半径为 25 的 Circle 类对象和一个边长为 15 的 Square 类对象。编写代码，将这些对象进行二进制序列化和反序列化，并保存到/从单个文件中读取。

提示：要反序列化对象，请将每个反序列化的对象读入 List<object>，然后使用 object.GetType() 方法确定反序列化对象的正确类，并将其赋给相应类的对象。

E2 对上面给出的同一示例执行 XML 序列化和反序列化。

## 索引

- **6.0 功能**
  - 自动属性初始化器, 244
  - 异常过滤器, 263
  - 表达式主体方法, 178, 201
  - 表达式主体属性, 244
  - 索引初始化器, 132
  - null 传播运算符, 162, 238
  - 属性初始化器, 243
  - 字符串插值, 7
  - using static, 3

- **A**
  - 访问器
    - 属性, 241
  - 数组, 73
    - 多维数组, 79
    - Length, 79
    - Rank, 79
  - 特性
    - [Serializable], 293

- **B**
  - 布尔值, 45
    - 值
    - False, 45
    - True, 45
  - 装箱/拆箱, 18, 186

- **C**
  - 强制转换, 18
    - 隐式, 19
    - 对象, 18
  - 类
    - 继承, 194
    - 继承(多重), 194
    - 成员可访问性
      - internal, 190
      - private, 190
      - protected, 190, 196
      - protected internal, 190
      - public, 190
    - 成员修饰符
      - abstract, 203
      - new, 203
      - override, 203
      - sealed, 203
      - static, 203
    - 成员修饰符
      - virtual, 203
    - 方法
      - abstract, 205
      - 表达式主体方法, 178
      - 隐藏(new), 203, 210
      - 方法声明, 173
      - 方法签名, 173
      - 重载, 173
      - 按引用传递, 175
      - 按值传递, 175
      - sealed, 208
      - static, 173
      - virtual, 210
    - static, 201
    - 类型, 189
      - abstract, 189, 204
      - internal, 189
      - partial, 189
      - public, 189, 190
      - sealed, 189, 208
      - static, 189, 200
    - 类(定义), 189
    - 类(成员), 189
    - 类清单
  - 集合
    - 字典, 131
    - 列表, 127
    - 排序字典, 132
  - 编码
    - UnicodeEncoding, 271
    - UTF32Encoding, 271
    - UTF8Encoding, 271
  - 输入/输出/文件系统
    - BinaryReader, 283
    - BinaryWriter, 283
    - Directory, 141
    - DriveInfo, 135
    - File, 149
    - FileInfo, 149
    - StreamReader, 283
    - StreamWriter, 283
  - 杂项
    - ArrayList, 187
    - BinaryFormatter, 294
    - BitConverter, 270
    - Char, 108
    - 控制台, 5
    - 环境, 135
    - KeyValuePair, 133

  - 字符串
    - StringBuilder, 165
    - StringInfo, 268
    - System.Object (对象), 186
    - 元组, 231
  - 数值
    - BigInteger, 33
    - Complex, 31
    - Int32, 29
    - Math, 23
  - 时间
    - DateTime, 115
    - Stopwatch, 125, 168
    - TimeSpan, 119
  - 集合, 127
    - 字典, 131
    - 列表, 127
    - 队列, 127
    - 排序字典, 132
    - 栈, 127
  - 注释
    - /*...*/, 3
    - //, 3
  - 条件运算符, 67
    - else, 67
    - if, 67
    - if/else, 67
    - 多个条件, 69
    - switch 语句, 70
    - break, 70
    - case, 70
    - default, 70
  - 常量, 21, 22
    - DateTime.MaxValue/MinValue, 120
    - Double.MaxValue, 15
    - Double.MinValue, 15
    - Float.MinValue, 14
    - Infinity(), 30
    - Math.E, 22
    - Math.PI, 21
    - NaN, 30
    - 负无穷(-∞), 30
    - Single.Epsilon, 15
  - 构造函数, 191
    - 调用父类的, 191, 195
    - 默认参数, 191
    - 从其他构造函数调用, 199
    - 重载, 193, 198
    - 参数, 191
  - 控制字符
    - 新行 '\n', 5





- 制表符 "\t", 5

### D

- 委托类型, 247
- 委托, 247
  - 链式/多播, 248
- 反序列化, 293
- 析构函数, 194
- 指令
  - using, 1
  - using static, 3
- 动态解析, 221

### E

- 编码方案
  - ASCII, 266
  - Unicode
    - UTF-16, 266
    - UTF-32, 266
    - UTF-8, 266
- 枚举, 269
  - 大端序, 269
  - 小端序, 269
- enum, 181
  - 默认值, 181
- 转义字符
  - "\n", 6
  - 字符串
    - @, 6
- 异常, 253
  - 示例
    - System.DivideByZeroException, 30, 253
    - System.Exception, 257
    - System.FileNotFoundException, 255
    - System.IndexOutOfRangeException, 256
    - System.NullReferenceException, 254
    - System.OverflowException, 29, 255
  - 筛选器, 263
  - finally, 258
  - 再次抛出, 262
  - 抛出, 259
  - 用户定义, 261
- 表达式主体方法, 201

### F

- FileStream
  - FileAccess 模式, 274
  - FileMode, 273
  - FileShare 模式, 275
- 格式化
  - 样式
    - 复合格式化, 8
    - 串联, 8
    - 字符串插值, 8
  - 格式化(输出)
    - DateTime, 122
    - 方法 String.Format, 65
  - 数值
    - 货币, 37
    - 指数格式 E, 39
    - 格式 D, 37
    - 格式 G, 39
    - 格式 P, 40
    - 十六进制, 41
    - 十六进制格式(对齐), 41
    - 对齐, 35
    - 输出精度, 36, 37, 38
    - 科学计数法, 38
  - 字符串, 63
    - 左对齐, 64
    - 右对齐, 64

### G

- 泛型, 127
- getter (另见属性), 241

### I

- 实例, 186
- 接口, 225
- IComparer, 226
- 迭代
  - do while 循环, 86
  - for 循环, 82
  - foreach, 83, 84
  - 无限循环, 86
  - 关键字
    - break, 90
    - continue, 88
    - goto, 88, 89
    - label, 88
  - 嵌套循环, 87
  - while 循环, 81

### K

- 关键字
  - abstract, 189
  - abstract (成员修饰符), 203
  - as, 220
  - base, 195, 198, 222, 223
  - bool, 45
  - byte, 10
  - catch, 253
  - checked, 29
  - class, 189
  - const, 21
  - decimal, 16
  - default, 9
  - delegate, 247
  - do, 86
  - double, 15
  - dynamic, 221
  - else, 67
  - enum, 181
  - false, 45
  - finally, 258
  - float, 14
  - for, 82
  - foreach, 83
  - if, 67
  - in, 83
  - int, 9
  - interface, 226
  - internal, 189
  - is, 219
  - long, 13
  - namespace, 1
  - new, 73
  - new (成员修饰符), 203
  - null, 56
  - object, 186
  - operator, 239
  - out, 175, 234
  - override (成员修饰符), 203
  - params, 176
  - partial, 189
  - private, 190
  - protected, 190
  - public, 189, 190
  - readonly, 223
  - ref, 175, 234, 236
  - return, 3, 203
  - sbyte, 11
  - sealed, 189
  - sealed (成员修饰符), 203
  - short, 11
  - sizeof, 267
  - static, 189
  - static (成员修饰符), 203
  - static readonly, 224
  - switch, 70
  - this, 192, 199
  - throw, 259
  - true, 45
  - try, 253
  - typeof, 183
  - uint, 9
  - ulong, 13
  - unchecked, 30
  - ushort, 12
  - using, 1
  - value, 241
  - var, 171
  - virtual (成员修饰符), 203
  - void, 2
  - while, 81

### L

- label, 88

### M

- Math
  - 关键字
    - checked, 29
    - 溢出, 20
  - Math 运算
    - 整数溢出, 29
    - 整数/整型溢出, 29
- 矩阵, 79
- 方法 (另见类, 方法), 173

### N

- 命名参数, 177
- 命名空间 (定义), 1
- 可空类型, 159
- null 合并运算符, 162
- 数值类型
  - BigInteger, 33
  - byte(byte), 10
  - 复数, 31
  - decimal, 16
  - decimal(decimal), 16
  - double(double), 15
  - float(float), 14
  - 十六进制数, 34
  - 整数(int), 9
  - 长整数(long), 13
  - 短整数(short), 11
  - 有符号字节(sbyte), 11
  - 后缀, 17
  - 无符号整数(uint), 9
  - 无符号长整数(ulong), 13
  - 无符号短整数(ushort), 12

### O

- 对象 (定义), 186
- 对象实例化, 186
- 运算符重载, 239
- 运算符
  - as, 220
  - 位运算
    - AND (&), 42
    - 按位取反 (~), 43
    - OR(|), 43
    - XOR (^), 43
  - 布尔运算
    - <=, 47
    - &, 48
    - ^, 50
    - |, 52
    - <, 46
    - <=, 46
    - ==, 45
    - =>, 45
    - >=, 46
    - >, 46
    - 短路求值, 48
    - &&, 48
    - ||, 49
  - default, 9
  - is, 219
  - lambda (=>), 178
  - 数学运算
    - 加法(+), 22
    - 自减(-), 32
    - 除法(/), 29
    - 自增(++), 32
    - 左移 (<<), 43
    - 乘法(*), 20
    - 取余(%), 22
    - 右移 (>>), 44
    - 简写, 32
    - *=, 32, 33
    - /=, 32, 33
    - +=, 33
    - -=, 33
    - 减法(-), 22
  - null 合并运算符, 162
  - null 条件运算符 ?, 162
  - 三元运算符 ?:, 70
  - 可选参数 / 默认参数值, 178

### P

- 参数
  - 按引用传递, 175
  - 按值传递, 175
  - 参数数组, 176
  - 按引用传递, 233
  - 按值传递, 233
- 多态, 18, 203
- 属性, 241
  - abstract, 245
  - 自动| 自动实现, 242
  - 自动属性初始化器, 244
  - 后备字段, 242
  - 表达式主体, 244
  - getter, 241
  - 初始化器, 243
  - 读写, 241
  - 只读, 241
  - setter, 241
  - static, 241
  - virtual, 243, 244
  - 只写, 241

### S

- 序列化, 293
  - 二进制, 293
  - SOAP, 293
  - XML, 293
- setter (另见属性), 241
- 字符串
  - 不可变性, 55
  - 字符串/字符关系, 110
- 结构体 (struct), 227

### T

- 元组, 231
- 类型, 185
  - char, 105
  - 默认值, 185
  - 引用类型, 185
  - 引用类型, 传递, 233
  - 值类型, 185
- var, 171

### U

- Unicode, 105, 265
  - 基本多文种平面(BMP), 265
  - 代码页, 265
  - 码点, 265
  - 编码方案, 266
  - UTF-16, 266
  - UTF-32, 266
  - UTF-8, 266
  - 映射到 BMP, 268
  - 补充平面, 265
  - 代理项
    - 前导/高代理项, 266
    - 后继/低代理项, 266
  - 统一类型系统, 186

### V

- 变量, 185

