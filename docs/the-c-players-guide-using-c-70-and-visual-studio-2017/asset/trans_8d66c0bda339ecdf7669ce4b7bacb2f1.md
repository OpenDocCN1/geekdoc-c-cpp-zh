

## User Input

### 简而言之

- 你可以使用**Console.ReadLine()**从用户那里获取输入；
- 使用**Convert**类中的各种方法将其转换为你需要的类型。例如，**Convert.ToInt32**转换为**int**类型，**Convert.ToDouble**转换为**double**类型，等等。

在这一简短的章节中，我们将看看另外两段代码，它们是我们创建一个具有实际价值的简单程序所需要的。

我们将首先学习如何通过控制台窗口从用户那里获取输入，然后学习如何在第6章中学过的数据类型之间进行转换，这样你就可以把基于字符串的用户输入改成其他任何类型。

### 来自控制台的用户输入

我们可以使用类似下面的语句来获取用户的输入：

```csharp
string whatTheUserTyped = Console.ReadLine();
```

这看起来很像我们到目前为止一直在使用的**Console.WriteLine**。**ReadLine**和**WriteLine**都是方法。方法是一小块可重复使用的代码。我们稍后会详细讨论方法（第15章）。现在，我们只需要知道可以用它们来让事情发生——在这个特定的情况下，就是读取和写入文本行。**Console.ReadLine()**会从用户那里抓取一整行文本（直到按下<Enter>键为止），并将其放入*whatTheUserTyped*变量中。

### 转换类型

但是，仅仅抓取用户的输入并把它塞进一个*string*变量，往往无法让输入变成我们需要的正确数据类型。例如，如果我们需要用户输入一个数字怎么办？当我们把它放进*string*时，就无法对它进行数学运算。我们需要先把它转换为正确的数据类型。为了转换为正确的数据类型，我们将使用另一个方法，它可以把任何内置数据类型转换为另一种。例如，要把这个字符串转换为整数，我们这样做：

```csharp
int aNumber = Convert.ToInt32(whatTheUserTyped);
```

其他每种数据类型都有类似的方法。例如，ToInt16用于short类型，ToBoolean用于bool类型，ToDouble用于double类型，等等。float类型对应的那个有点棘手：ToSingle。与double类型相比，float类型被称为具有“单”精度。

这些Convert.ToWhatever方法转换的不仅仅是字符串。任何内置类型都可以转换为其他任何内置类型。例如，你可以使用下面的代码把一个double改为float，或者把一个bool改为int：

```csharp
bool b = false;
int i = Convert.ToInt32(b);
double d = 3.4;
float f = Convert.ToSingle(d);
```

## 一个完整的示例程序

现在我们知道的已经足够做一个真正做点事情的程序了：从用户那里获取信息，对它做一些基本处理，并打印结果。我们的下一步就是真正做一个实际的程序。即使你一直在跳过“动手试试！”部分，也请花几分钟做一下下面的这个。虽然大多数“动手试试！”部分都有在线示例代码，正如我在引言中所述，我实际上也把这个特定问题的示例代码放在了本书中。

花点时间，真正把下面的程序写出来。当你完成之后，或者如果你被卡住了，就去把你写的东西和下面我的代码对比一下。（你的代码与下面的代码不同，并不意味着它就是错的。做事情总是有不止一种方法。）

### 动手试试！

圆柱：一个完整的程序。我们将创建一个简单的程序，向用户提供关于圆柱的有趣信息。圆柱通常由高（h）和底面半径（r）来定义。创建一个程序，允许用户输入这两个值。我们将用这些值做一些数学运算，求出该圆柱的体积以及表面积。（不用担心公式；我会提供给你。）然后程序会把结果输出给用户。

圆柱体积的公式是这样的：

```
V = πr²h
```

圆柱表面积的公式是这样的：

```
SA = 2πr(r + h)
```

在这两个公式中，r是圆柱的半径，h是圆柱的高，当然，π = 3.1415926。

在你尝试编写上面的程序之后，看看下面我完成这个任务的代码：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CylinderCalculator
{
    class Program
    {
        static void Main(string[] args)
        {
            // Print a greeting message. After all, why not?
            Console.WriteLine("Welcome to Cylinder Calculator 1.0!");

            // Read in the cylinder's radius from the user
            Console.Write("Enter the cylinder's radius: ");
            string radiusAsString = Console.ReadLine();
            double radius = Convert.ToDouble(radiusAsString);

            // Read in the cylinder's height from the user
            Console.Write("Enter the cylinder's height: ");
            string heightAsString = Console.ReadLine();
            double height = Convert.ToDouble(heightAsString);

            double pi = 3.141592654; // We'll learn a better way to do PI in the next chapter.

            // These are two standard formulas for volume and surface area of a cylinder.
            // You can find them on Wikipedia: http://en.wikipedia.org/wiki/Cylinder_(geometry)
            double volume = pi * radius * radius * height;
            double surfaceArea = 2 * pi * radius * (radius + height);

            // Now we output the results
            Console.WriteLine("The cylinder's volume is: " + volume + " cubic units.");
            Console.WriteLine("The cylinder's surface area is: " + surfaceArea + " square units.");

            // Wait for the user to respond before closing...
            Console.ReadKey();
        }
    }
}
```

我们一点一点地来看。第一部分，带有**using**指令的部分，都是我们在第3章中讨论过的模板代码。

我们添加的第一件事是给用户的一条简单的欢迎消息。

```csharp
// Print a greeting message. After all, why not?
Console.WriteLine("Welcome to Cylinder Calculator 1.0!");
```

这基本上就是我们之前做的Hello World程序。这里没有什么意外。

接下来，我们提示用户输入圆柱的半径和高，并使用本章学到的知识把它们转换为正确的数据类型：

```csharp
// Read in the cylinder's radius from the user
Console.Write("Enter the cylinder's radius: ");
string radiusAsString = Console.ReadLine();
double radius = Convert.ToDouble(radiusAsString);

// Read in the cylinder's height from the user
Console.Write("Enter the cylinder's height: ");
string heightAsString = Console.ReadLine();
double height = Convert.ToDouble(heightAsString);
```

第一行只是简单的输出。然后我们读取用户的文本，并将其存储在一个**string**中。第三行使用了更多本章学到的内容，把它转换为正确的数据类型。我使用了**double**类型，但**float**或**decimal**也能完成同样的任务，没有实质性的区别。（你只需改用`Convert.ToSingle`或`Convert.ToDecimal`即可。）我们对圆柱的高重复这个过程。

然后我们定义PI的值，并使用上一章的数学运算来计算圆柱的体积和表面积。

```csharp
double pi = 3.141592654; // We'll learn a better way to do PI in the next chapter...
```

```csharp
// These are two standard formulas for volume and surface area of a cylinder.
// You can find them on Wikipedia: http://en.wikipedia.org/wiki/Cylinder_(geometry)
```

```csharp
double volume = pi * radius * radius * height;
double surfaceArea = 2 * pi * radius * (radius + height);
```

最后，我们把结果输出给用户，再次使用了我们第一个Hello World程序中的内容：

```csharp
// Now we output the results
Console.WriteLine("The cylinder's volume is: " + volume + " cubic units.");
Console.WriteLine("The cylinder's surface area is: " + surfaceArea + " square units.");
```

最后，我们通过等待用户按下任意键来结束程序：

```csharp
// Wait for the user to respond before closing...
Console.ReadKey();
```

就是这样！我们的第一个有用的C#程序！

## 转义字符

在处理字符串时，我们经常遇到所谓的转义序列。转义字符（或转义序列）是特殊的字符序列，其含义与字面意思不同。设计这些转义字符是为了便于表示那些通常不会出现在键盘上的东西，或者编译器否则会将其解释为语言本身一部分的东西。

例如，你会如何打印出一个真正的引号字符？Console.WriteLine("""); 是行不通的。第一个引号表示字符串的开始，编译器会把中间那个解释为字符串的结束。这样就剩下第三个引号，编译器无法理解它。

为了处理这种情况，我们可以利用转义字符。在C#中，你用反斜杠字符（\）开始一个转义序列。在字符串字面量中，你可以使用一个反斜杠，后跟一个引号，让它被识别为属于字符串内部的引号，而不是表示字符串结束的引号：

```csharp
Console.WriteLine("\"");
```

值得指出的是，尽管\"在视觉上是两个字符，但它只被当作一个字符处理。

C#有许多不同的转义字符，你会发现它们很有用。例如，\t是制表符字符，\n是换行符字符。你可以在下面的例子中看到它是如何工作的：

```csharp
Console.WriteLine("Text\non\nmore\nthan\none\nline.");
```

这将打印出：

```
Text
on
more
than
one
line.
```

如果你想打印出一个真正的反斜杠字符会怎样？默认情况下，计算机会尝试把\与下一个字母组合起来表示一个转义字符，因为它标志着转义序列的开始。要打印出反斜杠字符，你需要使用两个反斜杠：

