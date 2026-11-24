

在 C 中，可以通过将变量定义为 `static` 来实现这一点。

如下声明：

```
static int moveNumber = 0;
```

如果在任何函数之外进行此声明，则 `moveNumber` 的值可从定义所在文件中的任何后续位置访问，*但不能从其他文件中包含的函数访问。*

如果需要定义一个全局变量，而其值不需要从另一个文件访问，请将该变量声明为 `static`。这是一种更清晰的编程方法：`static` 声明更准确地反映了变量的用途，并且不会因两个模块无意中同时使用同名的不同外部全局变量而产生冲突。

如前所述，你可以直接调用在另一个文件中定义的函数。与变量不同，不需要特殊机制；也就是说，要调用另一个文件中包含的函数，你不需要为该函数声明 `extern`。

当函数被 *定义* 时，它可以被声明为 `extern` 或 `static`，前者为默认情况。静态函数只能从函数所在的同一文件中调用。因此，如果你有一个名为 `squareRoot` 的函数，在该函数的头部声明前放置关键字 `static`，则使其只能从定义它的文件中调用：

点击此处查看代码图像

```
static double squareRoot (double x)
{
    ...
}
```

`squareRoot` 函数的定义实际上变成了定义它的文件的局部定义。它不能从文件外部调用。

之前引用的使用静态变量的相同动机也适用于静态函数的情况。

图 14.1 总结了不同模块之间的通信。这里描绘了两个模块，`mod1.c` 和 `mod2.c`。

```
double x;
static double result;

static void doSquare (void)
{
    double square (void);
    x = 2.0;
    result = square ();
}

int main (void)
{
    doSquare ();
    printf ("%g\n", result);
    return 0;
}
```

```
extern double x;

double square(void)
{
    return x * x;
}
```

图 14.1 模块间的通信。

mod1.c 定义了两个函数：doSquare () 和 main ()。这里的设置方式是，main () 调用 doSquare ()，而 doSquare () 又调用 square ()。这个最后的函数在模块 mod2.c 中定义。

因为 doSquare () 被声明为 static，它只能从 mod1.c 内部调用，而不能由任何其他模块调用。

mod1.c 定义了两个全局变量：x 和 result，两者均为 double 类型。x 可以被任何与 mod1.c 链接在一起的模块访问。另一方面，result 定义前的关键字 static 意味着它只能被 mod1.c 内部定义的函数访问（即 main () 和 doSquare ()）。

当执行开始时，main () 例程调用 doSquare ()。该函数将值 2.0 赋给全局变量 x，然后调用函数 square ()。因为 square () 在另一个源文件（在 mod2.c 内）中定义，并且它不返回 int，所以 doSquare () 在函数开头适当地包含了一个适当的声明。

square () 函数返回全局变量 x 值的平方作为其值。因为 square 想要访问这个变量的值，该变量在另一个源文件（在 mod1.c 中）中定义，所以 mod2.c 中出现了一个适当的 extern 声明（在这种情况下，声明是否出现在 square () 函数内部或外部都无关紧要）。

square () 返回的值被赋给 doSquare () 内部的全局变量 result，然后返回到 main ()。在 main() 内部，显示全局变量 result 的值。运行此示例时，终端会产生结果 4.0（因为这显然是 2.0 的平方）。

研究此示例，直到你对它感到熟悉为止。这个虽小但不切实际的示例说明了关于模块间通信的非常重要的概念，你有必要理解这些概念才能有效地处理更大的程序。

## 有效使用头文件

在第 12 章“预处理器”中，你了解了包含文件的概念。如前所述，你可以将所有常用定义放在这样的文件中，然后只需在任何需要使用这些定义的程序中包含该文件。在开发已分为独立程序模块的程序时，#include 功能的用处无处不在。

如果不止一名程序员正在开发某个特定程序，包含文件提供了一种标准化手段：每个程序员都使用相同的定义，且这些定义具有相同的值。此外，每个程序员因此免去了将这些定义输入到每个必须使用它们的文件中这一耗时且容易出错的任务。当你开始将常见结构定义、外部变量声明、typedef 定义和函数原型声明放入包含文件时，上述两点会更加重要。大型编程系统的各个模块必然会处理共同的数据结构。通过将这些数据结构的定义集中到一个或多个包含文件中，你消除了因两个模块对同一数据结构使用不同定义而导致的错误。此外，如果必须更改特定数据结构的定义，只需在一个地方进行——即在包含文件内。

回顾你在第 8 章“使用结构体”中定义的日期结构；以下是一个包含文件，如果你需要在不同模块中处理大量日期，可能会设置类似的文件：这也是将你迄今所学的许多概念结合起来的一个很好的示例。

点击此处查看代码图像

```
// Header file for working with dates

#include <stdbool.h>

// Enumerated types
enum kMonth { January=1, February, March, April, May, June,
July, August, September, October, November, December
};

enum kDay { Sunday, Monday, Tuesday, Wednesday, Thursday,
Friday };

struct date
{
 enum kMonth month;
 enum kDay day;
 int
 year;
};

// Date type
typedef struct date Date;

// Functions that work with dates
Date dateUpdate (Date today);
int numberOfDays (Date d);
bool isLeapYear (Date d);

// Macro to set a date in a structure
#define setDate(s,mm,dd,yy) s = (Date) {mm, dd, yy}

// External variable reference
extern Date todaysDate;
```

该头文件定义了两个枚举数据类型 kMonth 和 kDay，以及日期结构体（并注意枚举数据类型的使用）；使用 typedef 创建一个名为 Date 的类型；声明使用该类型的函数、一个用于将日期设置为特定值的宏（使用复合字面量），以及一个名为 todaysDate 的外部变量，该变量预计将被设置为今天的日期（并在其中一个源文件中定义）。

作为使用此头文件的示例，以下是第 8 章中 dateUpdate 函数的重写版本。

点击此处查看代码图像

```
#include "date.h"

// Function to calculate tomorrow's date

Date dateUpdate (Date today)
{
 Date tomorrow;
 if ( today.day != numberOfDays (today) )
 setDate (tomorrow, today.month, today.day + 1,
 today.year);
 else if ( today.month == December ) // end of year
 setDate (tomorrow, January, 1, today.year + 1);
 else // end of month
 setDate (tomorrow, today.month + 1, 1, today.year);
 return tomorrow;
}
```

## 处理大型程序的其他实用工具

如前所述，IDE 可以是处理大型程序的强大工具。如果你仍希望从命令行工作，有一些工具你可能想学习如何使用。这些工具不是 C 语言的一部分。然而，它们可以帮助加快开发时间，这才是关键所在。

以下是处理大型程序时你可能想考虑的一系列工具。如果你运行 Unix，你会发现有大量命令可供使用，这些命令也可以帮助你进行开发工作。这只是冰山一角。学习如何用脚本语言（例如 Unix shell）编写程序，在处理大量文件时也可能很有用。

### make 实用工具

这个强大的实用工具（或其 GNU 版本 gnumake）允许你在一个名为 Makefile 的特殊文件中指定文件列表及其依赖关系。make 程序仅在必要时自动重新编译文件。这基于文件的修改时间。因此，如果 make 发现你的源文件（.c）比相应的目标文件（.o）更新，它会自动发出命令来重新编译源文件以创建新的目标文件。你甚至可以指定依赖于头文件的源文件。例如，你可以指定名为 datefuncs.o 的模块依赖于其源文件 datefunc.c 以及头文件 date.h。然后，如果你更改 date.h 头文件中的任何内容，make 实用工具会自动重新编译 datefuncs.c 文件。这基于一个简单的事实：头文件比源文件更新。

以下是一个简单的 Makefile，你可以用于本章的三模块示例。这里假设你已将此文件放在与源文件相同的目录中。

点击此处查看代码图像

```
$ cat Makefile
SRC = mod1.c mod2.c main.c
```

