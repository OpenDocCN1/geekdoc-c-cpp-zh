

事实上，你不必使用 endl，而是可以在每个字符串中使用换行符的转义序列 \n，因此可以将前面的语句改写如下：

```
cout << "\nThis is output.";
cout << "\n\tThis is output after a tab.";
```

以下是一些可能特别有用的转义序列：

| 转义序列 | 作用 |
|---|---|
| \a | 发出蜂鸣声 |
| \n | 换行 |
| \' | 单引号 |
| \\ | 反斜杠 |
| \b | 退格 |
| \t | 制表符 |
| \" | 双引号 |
| \? | 问号 |

显然，如果你想在字符串中包含反斜杠或双引号字符，就必须使用适当的转义序列来表示它们。否则，反斜杠会被解释为另一个转义序列的开始，而双引号会表示字符串的结束。

你也可以在 char 类型变量的初始化中使用由转义序列指定的字符。例如：

```
char Tab = '\t';       // Initialize with tab character
```

由于字符常量由单引号字符界定，你必须使用转义序列来指定一个单引号字符，因此是 '\''。

### 试一试：使用转义序列

下面是一个程序，它使用了上一节表格中的一些转义序列：

```
// Ex2_04.cpp
// Using escape sequences
#include <iostream>
#include <iomanip>
using std::cout;

int main()
{
    char newline = '\n';    // Newline escape sequence
    cout << newline;         // Start on a new line
    cout << "\"We'll make our escapes in sequence\", he said.";
    cout << "\nThe program's over, it's time to make a beep beep.\a\a";
    cout << newline;         // Start on a new line
    return 0;                // Exit program
}
```

代码片段 Ex2_04.cpp

如果你编译并运行此示例，将产生以下输出：

> "我们会按顺序进行转义", 他说。
> 程序结束了，是时候发出嘟嘟声了。

### 工作原理

main() 中的第一行定义了变量 newline，并用换行转义序列定义的字符对其进行初始化。然后你可以使用 newline 来代替标准库中的 endl。

向 cout 写入 newline 后，你输出一个字符串，该字符串使用双引号 (\") 和单引号 (') 的转义序列。这里不必使用单引号的转义序列，因为字符串由双引号界定，编译器会将单引号字符识别为单引号本身，而非界定符。不过，字符串中的双引号必须使用转义序列。该字符串以换行转义序列开头，后跟制表符转义序列，因此输出行会缩进一个制表符的距离。字符串还以两个蜂鸣转义序列结尾，因此你应该从 PC 的扬声器中听到双重蜂鸣声。

## 在 C++ 中进行计算

这是你真正开始处理输入数据的地方。你已经知道如何进行简单的输入和输出；现在，你要开始学习中间部分，即 C++ 程序中的“处理”部分。C++ 的几乎所有计算方面都相当直观，因此你应该能像热刀切黄油一样轻松地掌握它。

### 赋值语句

你已经见过赋值语句的示例。典型的赋值语句如下所示：

```
whole = part1 + part2 + part3;
```

赋值语句使你能够计算等号右侧表达式的值（在此例中为 part1、part2 和 part3 的和），并将结果存储在左侧指定的变量中（在此例中为名为 whole 的变量）。在这个语句中，整体正好等于其各部分之和，并无其他。

> **注意** 请注意，与往常一样，该语句以分号结尾。

你还可以编写重复赋值，例如：

```
a = b = 2;
```

这相当于先将值 2 赋给 b，再将 b 的值赋给 a，因此两个变量最终都将存储值 2。

### 算术运算

你可用的基本算术运算符包括加法、减法、乘法和除法，分别由符号 +、-、* 和 / 表示。通常，这些运算符的工作方式与你预期的一致，除法除外，除法在处理整型变量或常量时会有些许特殊之处，如你将看到。你可以编写如下语句：

```
netpay = hours * rate - deductions;
```

在此，将计算 hours 和 rate 的乘积，然后从所得值中减去 deductions。乘法和除法运算符会在加法和减法之前执行，这与你预期的一致。本章后面我将更详细地讨论表达式中各种运算符的执行顺序。计算表达式 hours*rate-deductions 的最终结果将存储在变量 netpay 中。

上一条语句中使用的减号有两个操作数——它用左操作数的值减去右操作数的值。由于涉及两个值，这称为二元运算。减号也可以与一个操作数一起使用，以改变其作用值的符号，在这种情况下，它称为一元减号。你可以这样写：

```
int a = 0;
int b = -5;
a = -b;     // Changes the sign of the operand
```

在此，a 将被赋值为 +5，因为一元减号改变了操作数 b 的值的符号。

请注意，赋值并不等同于你在高中代数中见过的方程。它指定要执行的操作，而非陈述事实。赋值运算符右侧的表达式会被求值，结果将存储在左侧指定的位置。

> **注意** 通常，赋值左侧的表达式是一个单个变量名，但不一定非得如此。它可以是某种表达式，但如果是表达式，则其求值结果必须是一个 **左值**。如你将在后面看到，左值是内存中的一个持久位置，赋值运算符右侧表达式的结果可以存储在此位置。

请看这个语句：

```
number = number + 1;
```

这意味着“将 1 加到 number 中当前存储的值，然后将结果存回 number。”作为普通代数语句，这说不通，但作为编程操作，它显然是有意义的。

### 试一试：练习基本算术运算

你可以通过计算贴墙纸房间需要多少卷标准墙纸来在 C++ 中练习基本算术运算。下面的示例就是这样做的：

```
// Ex2_05.cpp
// Calculating how many rolls of wallpaper are required for a room
#include <iostream>
using std::cout;
using std::cin;
using std::endl;

int main()
{
   double height = 0.0, width = 0.0, length = 0.0; // Room dimensions
   double perimeter = 0.0; // Room perimeter

   const double rollWidth = 21.0; // Standard roll width
   const double rollLength = 12.0*33.0; // Standard roll length(33ft.)

   int strips_per_roll = 0; // Number of strips in a roll
   int strips_reqd = 0; // Number of strips needed
   int nrolls = 0; // Total number of rolls

   cout << endl // Start a new line
      << "Enter the height of the room in inches: ";
   cin >> height;

   cout << endl // Start a new line
      << "Now enter the length and width in inches: ";
   cin >> length >> width;

   strips_per_roll = rollLength / height; // Get number of strips per roll
   perimeter = 2.0*(length + width); // Calculate room perimeter
   strips_reqd = perimeter / rollWidth; // Get total strips required
   nrolls = strips_reqd / strips_per_roll; // Calculate number of rolls

   cout << endl
   << "For your room you need " << nrolls << " rolls of wallpaper."
   << endl;
   return 0;
}
```

代码片段 Ex2_05.cpp

除非你打字比我更在行，否则第一次编译此代码时很可能会出现一些错误。修正拼写错误后，它就能正常编译和运行。你会收到编译器的一两条警告消息。不用担心——编译器只是在确保你理解正在发生的事情。我稍后会解释警告消息的原因。

### 工作原理

首先需要说明一点——我对你因使用此程序而墙纸用完不承担任何责任！如你将看到，所需卷数估算中的所有错误都源于 C++ 的工作方式，以及你自己贴墙纸时不可避免的浪费——通常要多出 30% 以上！

我将按顺序逐一讲解本示例中的语句，挑选出有趣、新颖甚至激动人心的特性。到目前为止，一直到 main() 函数体开始之前的语句都是你已熟悉的内容，因此我将默认你已经了解。

关于程序布局有几点一般性说明值得注意。首先，main() 函数体中的语句会缩进，以便更容易看出函数体的范围；其次，不同的语句组之间用空行分隔，以表明它们是功能组。缩进语句是 C++ 中编写程序代码的基本技术。你会发现，这种做法被普遍采用，以提供视觉提示，帮助你识别程序中的各种逻辑块。

### const 修饰符

在 main() 函数体开头处，你有一组用于程序中变量的声明。这些语句也相当熟悉，但其中两条包含一些新特性：

```
const double rollWidth = 21.0; // Standard roll width
const double rollLength = 12.0*33.0; // Standard roll length(33ft.)
```

它们都以一个新关键字 const 开头。这是一个类型修饰符，表示这些变量不仅是 double 类型，还是常量。由于我实际上告诉编译器这些是常量，编译器将检查是否有任何语句试图更改这些变量的值，如果发现任何此类语句，它将生成一条错误消息。你可以通过在 rollWidth 声明之后的任何位置添加如下语句来验证这一点：

```
rollWidth = 0;
```

