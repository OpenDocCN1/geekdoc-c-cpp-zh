

## 两项额外的编程技能

在本章的最后两个主题中，你将学习两项用于处理旧版 C 和原生 C++ 代码的额外技能。首先，你将学习如何使用代码片段来测试代码块。其次，你将学习如何通过将选定函数编译为非托管代码来提高代码的效率。

### 如何使用代码片段测试代码

如果你想在将代码块集成到应用程序之前对其进行测试，可以使用代码片段来实现。要使用代码片段，请将代码放在花括号内，并将其放置在应用程序的主方法中，如图 19-12 所示。在这里，主方法包含两个代码片段，可以称为代码片段套件。

这些片段中的大部分代码取自第 8 章图 8-4 中的示例。两个片段之间的唯一区别是，第一个在控制台中显示输出，第二个在对话框中显示输出。请注意，由于每个片段都位于其自己的花括号集中，因此没有命名冲突，所以可以在每个片段中使用相同的变量。如果你想复制一个代码块，然后以某种方式修改每个副本，并检查各种性能和输出差异，这将很有用。

### 包含两个代码片段的源文件

```
// CodeSnippets.cpp

#using <system.dll>
#using <system.windows.forms.dll>

using namespace System;
using namespace System::Windows::Forms;

void main()
{
    {
    array<double>^ totals = {14.95, 12.95, 11.95, 9.95};
    double sum = 0.0;
    for (int i = 0; i < totals->Length; i++)
        sum += totals[i];
    double average = sum/totals->Length;
    String^ totalsString = "";
    for each (double total in totals)
        totalsString += total + "\n";
    Console::WriteLine("The totals are:\n" + totalsString + "\n" +
        "Sum: " + sum + "\n" + "Average: " + average,
        "Totals Test");
    }

    {
    array<double>^ totals = {14.95, 12.95, 11.95, 9.95};
    double sum = 0.0;
    for (int i = 0; i < totals->Length; i++)
        sum += totals[i];
    double average = sum/totals->Length;
    String^ totalsString = "";
    for each (double total in totals)
        totalsString += total + "\n";
    MessageBox::Show("The totals are:\n" + totalsString + "\n" +
        "Sum: " + sum + "\n" + "Average: " + average,
        "Totals Test");
    }
}
```

### 描述

- 在旧版 C、原生 C++ 和 C++ 2008 中，_代码片段_是放置在主方法中的一段代码。代码片段使测试新代码或你希望在 .NET 下运行的旧版 C 或原生 C++ 代码变得容易。
- 你可以通过将每个片段放在花括号内，在主方法中编写一个或多个代码片段。两个或多个片段可以称为_代码片段套件_。

## 如何提高旧版 C 和原生 C++ 代码的效率

C++ 2008 是唯一允许你在同一应用程序中，甚至在同一源文件中混合托管代码和非托管代码的 .NET 语言。这可以帮助你提高旧版 C 和原生 C++ 代码的性能，这些代码可以编译为本机代码，而不是 MSIL 代码。图 19-13 说明了此过程的工作原理。

此图中的代码由一个主方法和随后的两个函数组成。主方法首先获取 Environment 类的 TickCount 属性。该属性表示系统启动以来经过的毫秒数。接下来，主方法调用 managedLoop 函数。该函数包含一个 for 循环，执行一百万次算术运算，然后将结果返回给主方法。然后，该方法获取结束的计时数，并以秒为单位显示结束计时数与开始计时数之间的差值。

接下来，主方法重复此处理，但这次它调用 unmanagedLoop 函数。该函数前面有一个 #pragma unmanaged 指令，以指示它应作为非托管代码编译。此代码的结果显示在图的底部。如你所见，托管函数的运行时间是非托管函数的两倍。

如果源文件包含许多方法，那么每当你想要在托管代码和非托管代码之间切换时，都需要使用 #pragma 指令。要从非托管代码切换到托管代码，只需编写 #pragma managed 指令。然后，该指令将保持有效，直到编译器遇到另一个 #pragma unmanaged 指令。

### 比较托管循环和非托管循环效率的代码

```
// ManagedVersusUnmanagedCode.cpp

#include <math.h>
#using <system.dll>
using namespace System;

double managedLoop();
double unmanagedLoop();

void main()
{
    double start;
    double end;
    double result;

    start = Environment::TickCount;
    result = managedLoop();
    end = Environment::TickCount;
    Console::WriteLine("managedLoop(): {0} seconds, result = {1:f6}",
        (end-start)/1000.0, result);

    start = Environment::TickCount;
    result = unmanagedLoop();
    end = Environment::TickCount;
    Console::WriteLine("unmanagedLoop(): {0} seconds, result = {1:f6}",
        (end-start)/1000.0, result);
}

double managedLoop()
{
    double total = 0;
    for (long long loop = 0; loop < 1000000; loop++)
    {
        total = total + sqrt(1e-12);
    }
    return total;
}

#pragma unmanaged
double unmanagedLoop()
{
    double total = 0;
    for (long long loop = 0; loop < 1000000; loop++)
    {
        total = total + sqrt(1e-12);
    }
    return total;
}
```

### 输出

managedLoop():  0.062 seconds, result = 1.000000
unmanagedLoop():  0.031 seconds, result = 1.000000

### 描述

- 你可以使用 #pragma unmanaged 指令，使函数中的代码编译为本机代码，其执行速度比 MSIL 代码更快。

## 展望

在本章中，你学习了如何使用 Visual Studio 处理旧版 C 和原生 C++ 代码，并学习了如何将旧版 C 和原生 C++ 代码与你开发的 C++ 2008 代码集成。尽管本章中的示例很简单，但你现在应该开始看到使用 C++ 2008 的全部潜力。特别是，你现在应该意识到，你可以获取用旧版 C 和原生 C++ 编写的应用程序，并以很少或不做更改的方式在 C++ 2008 应用程序中使用其代码。这非常强大！

### 术语

- 旧版 C (legacy C)
- 原生 C++ (native C++)
- 命令提示符 (command prompt)
- DOSKey
- DOS 提示符 (DOS prompt)
- DOS 窗口 (DOS window)
- 代码片段 (code snippet)
- 代码片段套件 (code snippet suite)

## 练习 19-1 使用 HelloWorlds 应用程序

本练习将指导你完成编译和运行原生 C++ 应用程序的过程，然后对其进行修改，使其使用 C++ 2008 代码。

- 1. 打开 Visual Studio 2008 命令提示符，并切换到 C:\C++ 2008\Chapter19\HelloWorlds 目录。
- 2. 输入 CL 命令来编译和链接此目录中的 HelloWorlds.cpp 文件，使其作为非托管代码运行。然后，运行应用程序并查看输出。
- 3. 再次编译和链接 HelloWorlds.cpp 文件，但这次使其作为托管代码运行。然后，运行应用程序以确保它仍然可以工作。
- 4. 从命令提示符中，在 Visual Studio 代码编辑器中打开 HelloWorlds.cpp 文件。然后，使用 Console 类的 WriteLine 方法在控制台中显示一行额外的“Hello, Jupiter”。为了使其工作，你还需要为 system.dll 程序集引用添加 #using 指令，并为 System 命名空间添加 using 语句。
- 5. 再次编译和链接 HelloWorlds.cpp 文件，使其作为托管代码运行。然后，运行应用程序以确保它可以工作。当它正常工作后，关闭命令提示符。

# 附录 A

## 如何安装和使用本书的软件和文件

要开发本书中介绍的应用程序，你的系统上需要安装 Visual Studio 2008 或 Visual C++ 2008 Express Edition。本附录描述了如何安装这些产品。但首先，它描述了可从我们的网站下载的本书文件，并向你展示如何下载、安装和使用它们。

| 章节 | 页码 |
|------|------|
| 如何使用可下载的文件 | 552 |
| 如何安装 Visual Studio 2008 | 554 |

