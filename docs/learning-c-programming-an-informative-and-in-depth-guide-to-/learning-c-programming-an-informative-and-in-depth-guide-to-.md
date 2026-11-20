# C 编程入门指南：C 编程深入指南（不同语言编程）







## 引言

C 是一门简单且基础的编程语言，易于学习。本书涵盖了 C 语言的基础知识，以及 C 基础库和当前的 C 标准。无需任何先前的编程经验。

C 是一门流行了数十年的编程语言。C 有广泛的应用。它可以用于对微处理器进行编程，或从零开始创建操作系统。本书旨在提供 C 语言的简单易懂的入门介绍。

本书旨在成为渴望成为程序员的人的终极指南，以有条理的章节、直截了当的沟通方式，提供信息丰富的视角和深入的关注点。

《C 语言编程入门》将带你了解编程基础，并演示如何在 C 语言中将其付诸实践。在阅读本书的过程中，你将创建并运行使用各种 C 相关概念的程序，例如带有函数（包括数据类型）的程序结构和条件表达式。你将学习如何使用循环和迭代，以及数组、指针和字符串等内容。涵盖的主题将包括

代码规范、测试和验证技术、基本输入/输出，以及随着课程深入如何在 C 语言中构建完整的程序。

如果你是一名仅具备基本计算机操作知识的完全新手，本书将帮助你学习成为一名优秀的 C 程序员所需掌握的基本理念和技术。

如果你是一位资深程序员，C 语言的全貌以及典型的 C 语言惯用法都将向你开放。你可以快速浏览解释，主要集中精力在提供的源代码上。

本书涵盖了关于 C 语言编程所需了解的一切，包括数据类型及其与运算符和语句的交互方式。所有内容都在本书中涵盖，无需你花费大量时间学习计算机科学理论。如果你是 C 语言新手，这本书是一个很好的起点。

# 第 1 章：C 语言基础

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_8_0.png)

## 1.1：什么是 C？

C 是一种用于计算机编程的高级编程语言。这意味着你可以使用 C 生成计算机可以遵循和执行的指令列表。目前有成千上万种计算机语言在使用，C 只是其中之一。C 已存在数十年，并获得了广泛认可，因为它为程序员提供了最大程度的控制和效率。C 是一门易于学习的简单编程语言。与其他语言相比，这种语言的方法略显神秘，但一旦克服这一点，它就变得相当简单。

C 是一种总体上非常流行的编程语言，因为它既易于学习和使用，又简单直接。C 是一种独立的编译型语言，常用于开发许多操作系统、软件应用以及众多其他抽象程序，例如 Oracle 数据库、Python 解释器、Git 仓库等。

有说法称计算机语言 'C' 是由众神创造的。C 有时被称为编程的“基础语言”。如果你熟悉编程语言 'C'，你会发现掌握其他使用 'C' 概念的计算机语言的概念相对容易。

使用 C 语言时，必须对计算机存储系统有扎实的理解，因为这是一个需要考虑的重要因素。

C 被称为一种编译型编程语言。这意味着在编写 C 程序后，必须通过 C 编译器将其转换为计算机可以启动的 exe 文件。C 程序是真实形式，而编译器生成的可执行文件既是程序的机器可读形式，也是实际形式。这意味着要开发和执行 C 程序，

你需要在计算机上安装 C 编译器。UNIX 机器可免费使用，如果你使用 UNIX 机器，C 编译器可供下载（例如，如果你在主机的 UNIX 机器上用 C 创建 CGI 程序，或者你是实验室 UNIX 系统上的学生）。它被称为 "cc" 或 "gcc"，并通过命令行界面访问。如果你是学生，你的学校几乎肯定会提供一个编译器；找出你学校使用的编译器并熟悉它。如果你在家里使用 Windows 电脑工作，你需要获取一个免费的 C 编译器或商业编译器来完成你的项目。Microsoft 的 Visual 环境（可生成 C 和 C++ 应用程序）是一个广泛使用的编译器（可编译 C 和 C++ 程序）。

它与 C++ 使用许多相同的原则，包括运算符、控制语句、数据类型等。字母 'C' 可以在各种应用中看到。它是一种直截了当的表达式，允许更快的执行。





在当今的商业环境中，'C' 开发者有多种机会进一步发展自己的职业生涯。

计算机语言 'C' 是一种编译型语言，其中程序被分离为多个模块。每个组件可以独立编写，当它们组合在一起时，构成一个单一的 'C' 程序。有了这个框架，进程可以更轻松地进行测试、维护和调试。

"C" 拥有 32 个关键字、多种数据类型以及一系列复杂的内置函数，这些功能有助于程序员提高生产力。

'C' 编程的另一个优势是它支持自扩展。'C' 程序包含一些函数，这些函数都属于函数库的一部分。我们有能力将自己的功能和特性添加到库中。在你的应用程序中，你可以随时访问和使用这些函数。在处理此类编程时，这一特性使事情变得简单得多。

市面上有多种可用的编译器，可用于执行用这种编程语言编写的程序。

由于它是一种可移植语言，用 'C' 编程语言开发的应用程序可以在多种不同的计算机上执行。如果我们打算在与编写代码的机器不同的机器上使用或执行代码，则需要这种能力。

编译器是一种复杂的工具，它将程序组合并转换为计算机处理器可读取的所谓目标文件。编码阶段完成后，链接器会将多个目标文件合并为一个可执行程序，用于执行该程序。下方的流程图展示了 'C' 程序的执行过程。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_11_0.png)

## 1.2: C 的用途

学习 C（被认为是核心编程语言之一）为那些努力精通它的人带来诸多回报。以下是学习 C 的最重要好处之一：

- 它将帮助你理解计算机的运作方式。

通过学习 C，你将能够理解和可视化计算机网络（例如分配和存储管理）的内部工作原理、其设计以及驱动编程的总体原则。

由于作为一种计算机语言的多功能性，C 将使你能够创建更复杂、更完整的程序。

- 它可以与大多数编程语言进行交互。

例如，JavaScript、Python 和 Java 都是高级编程语言，可以以多种方式与基于 C 的系统进行交互。可以考虑 Cython，这是一个著名的 Python C 扩展，允许你执行用 C 编写的方法，并在变量和类属性上声明 C 类型等。此外，由于其通用性，C 在尝试表达编程概念和想法时可能非常有效，这将极其有益。

- 你将有机会为开源项目做出贡献。

尽管许多应用程序除了 C 之外还使用多种编程语言，但其中相当多的语言都从 C 中汲取了灵感。为了帮助全球数百万程序员，学习 C 将使你能够参与大型开源项目，例如为 Python 源代码做出贡献，这将受益于你对该语言的了解。

- 未来学习不同的编程语言将不那么困难。

由于 C 是许多其他编程语言的基础或与之错综复杂地相连，你对 C 的理解将使学习语言的体验变得容易得多。这些语言的语法、运算符、监控措施、数据类型和其他特性通常是相同的。

- 结构使测试和调试更加容易。

这意味着在 C 编程语言中（一种强类型语言），数据对象和变量必须预先定义。因此，翻译器能够强制适当使用这些定义的类型，并在编译过程中检测出许多问题。

其他特性包括结构的概念，结构是客户端数据类型，可用于在启用的企业中组织数据和代码。它们可以分别开发，然后集成以构建更复杂、更大的软件……由于这种分段结构，分析问题、删除问题并保持软件更新变得非常简单，从而提高了测试效率。

- 它是一种高效率的编程语言。

C 只有 32 个关键字，还带有内置过程和数据类型，是一种非常小巧的语言。C 程序还包含函数功能，这些函数可以被其他程序调用，并在程序执行的任何时间提供对所有功能需求的不同接口。

所有这些特性的结合使 C 既快速又易于使用，这在设计复杂应用程序时特别有用。此外，C 是一种非常高效的编程语言，因此生成的二进制文件运行速度快且开销小。

### 还用于：

- 数据库系统和其他应用程序是该术语的进一步示例。
- 图形软件包
- 带有文字处理器的个人计算机
- 电子表格用于各种目的。
- 操作系统开发
- 编译和汇编的计算机程序
- 网络驱动程序
- 解释器

## 1.3: 编译器与安装

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_14_0.png)

让我们看一个示例，以更好地理解编译器的概念。考虑以下场景：你去了一个你说的方言彼此完全不同的国家，现在正在经历旅行困难，想要与同伴使用同一种语言交谈。怎么做？你是否需要翻译的服务，对吧？你选择找一个懂你语言的人为你翻译，让对方理解你想要传达的内容。同样，我们会将你的 C 代码写成一种高级形式，使人类读者容易理解。软件理解我们要求它做什么的可能性有多大？编译器就是在这个时候登场的。编译器是一种将高级编程语言转换和翻译为机器可理解的编程语言的程序。编译过程执行基本的翻译机制以及错误检测和纠正。除了词法和语法分析，前端编译器还提供语义分析。而编译负责后端的编程和增强。

集成开发环境（IDE）是程序员用来进行编程的应用程序或软件。它为程序员提供创建程序或软件所需的所有工具和资源。由于它具有代码补全、调试、编译和语法高亮等内置功能，因此使你的编码工作更加轻松。程序员会使用集成开发环境（IDE）吗？答案很简单。集成开发环境（IDE）可以提高程序员的效率，因为它拥有各种有用的工具并且设置简单。如果程序员不使用 IDE，他或她花费的时间可能会显著增加。

集成开发环境（IDE）由三个组件组成：编译器、源代码编辑器和调试器。什么是编程编辑器，它是如何工作的？这是一种程序员可以开发程序（或代码）的情况。编译器用于汇编代码，而调试器用于调试程序，以识别和纠正编译过程中可能出现的任何问题。集成开发环境（IDE）包含许多有用的额外功能，例如对象建模、数据建模、单元测试、源代码库等。

### VS Code

在本书中，你将学习如何使用 VS Code 来实现 C 编程。





![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_16_0.png)

访问 Visual Studio Code 网站，根据系统要求下载文件。

Microsoft 的 VS Code 是一款高效的软件工具，包含强大的源代码编辑器，可在 Windows 操作系统上运行。这是一款由 Microsoft 创建的免费计算机代码编辑器，适用于 Windows、Mac OS 和 Linux。可从 Microsoft 网站下载。该软件编辑器支持多种编程语言，如 C++、C（包括 Java）、Python（包括 PHP 和 Go），以及 .NET 和 Unity 等动态语言扩展（仅举几例）。编辑、语法高亮、构建、代码片段、代码重构和调试等均为简单任务。Visual Studio Code 允许我们自定义应用的背景主题、键盘快捷键和额外功能。我们还可以安装扩展并添加新功能。

在计算机上安装 C/C++ 扩展。这是 Microsoft 提供的扩展，可为 Visual Studio Code 提供支持。Visual Studio 编程代码可从使用 IntelliSense 以及调试和代码查看功能中受益。

在计算机上安装 C/C++ 编译器。一些最知名的编译器如下：

- Linux 上的 GCC 是一个跨平台编译器。
- 在 Windows 上，GCC 通过 Mingw-w64 运行。
- Windows 上的 Microsoft C++ 语言编译器
- 用于在 MacOS 上与 Xcode 配合使用的 Clang 编译器

在此系统上，您必须已拥有用于开发的 VS Code 环境。以下是 Visual Studio Code 用户界面的外观：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_17_0.png)

### 下载并安装 C/C++ 扩展

单击扩展按钮将提供一个侧边栏，允许我们在 Visual Studio Code 环境中下载和安装 C/C++ 插件。在侧边栏中输入即可找到 C 扩展。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_17_1.png)

### 1. 单击第一个并安装

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_18_0.png)

### 2. 应出现以下内容

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_18_1.png)

### 要使用编译器扩展，必须下载并安装

编译和执行代码可以使用 MinGW，这是一款开发的 GCC 编译器软件。它是一款仅适用于 Windows 的软件。

- 1. 首先，访问 Mingw 网站 https://sourceforge.net 并进入下一页面。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_19_0.png)

- 2. 接下来，安装插件，如下图所示，MinGW GCC 编译器的下载将开始。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_19_1.png)

- 3. MinGW 包已成功下载。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_20_0.png)

- 4. 双击 MinGW 安装程序将开始编译器安装过程。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_20_1.png)

- 5. 开始安装，单击屏幕截图中显示的 Launch 按钮。

- 6. 按 Install 按钮。

### MinGW 安装管理器设置工具

mingw-get 版本 0.6.2-beta-20131004-1

由 Keith Marshall 编写
版权所有 © 2009-2013，MinGW.org 项目
http://mingw.org

这是免费软件；有关复制和重新分发条件，请参阅产品文档或源代码。不提供任何担保；甚至不提供适销性或适用于特定目的的暗示担保。

此工具将指导您在计算机上首次设置 MinGW 安装管理器软件 (mingw-get)；此外，它还将为您提供安装 MinGW 软件分发版中其他一些常见组件的机会。

首次设置完成后，您应根据偏好直接调用 MinGW 安装管理器（CLI mingw-get.exe 变体或其 GUI 对应版本），以管理安装组件或升级 MinGW 软件安装。

查看许可 安装 取消

- 7. 如果选择，可更改设置的存储位置。然后用户需单击。

### MinGW 安装管理器设置工具

mingw-get 版本 0.6.2-beta-20131004-1

### 步骤 1：指定安装偏好

安装目录 C:\MinGW 更改

如果选择更改此项，建议避免选择路径名绝对表示中包含空格的目录。

用户界面选项

命令行界面和图形用户界面均可用。命令行界面是主界面，仅在您选择以下选项时才作为备选 ...

... 还安装对图形用户界面的支持。

启动图形用户界面的程序快捷方式应安装 ... 仅为我（当前用户），或 ... ... 为所有用户 ... 在“开始”菜单中，和/或 ... ... 在桌面上。

- 选择此选项需要管理员权限。

查看许可 继续 取消

- 8. 按继续按钮后，将出现 MinGW 安装管理器的步骤 2。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_22_0.png)

- 9. 单击 Continue 将显示下图。在 MinGW 安装管理器中，您需要选择 Mingw32-base 包和 Mingw32-gcc-g++ 包，以便在 Visual Studio Code 编辑器中执行和构建 C/C++ 程序。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_22_1.png)

- 10. 选中复选框后，选择“安装”选项卡

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_23_0.png)

- 11. 要配置包的 MinGW 安装，请在此处点击“应用更改”。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_23_1.png)

- 12. 按“应用”按钮后，将出现以下图片。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_23_2.png)

- 13. 下载包后，您将看到如下图所示的安装过程。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_24_0.png)

### 设置 MinGW 安装环境路径。

MinGW 编译器现已下载并安装，环境路径已修改为包含 C/C++ 编译器目录。

- 1. 转到步骤 1 中安装 MinGW 安装程序的目录。如下图所示，我们将安装程序放在了 C 盘。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_24_1.png)

- 2. 双击 MinGW 文件夹在新窗口中打开它。它显示如下图片。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_25_0.png)

- 3. 接下来，进入 bin 文件夹并复制目录路径，如下图所示。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_25_1.png)

- 4. MinGW 文件夹的路径如下：C:\MinGW\bin

- 5. 转到“此电脑”，然后右键单击“此电脑”。最后，复制目录路径后，选择/单击“属性”。它显示如下图片。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_25_2.png)

- 6. 单击“高级系统设置”以打开“系统属性”窗口，如下图所示。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_26_0.png)

- 7. 可通过从上下文菜单中选择“环境变量”来设置目录路径。

- 8. 选择“系统变量 Path”后，必须单击“编辑”按钮，如本图所示。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_27_0.png)

- 9. “编辑”按钮将打开一个弹出窗口，我们可以在其中选择新路径。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_27_1.png)

- 10. 我们先单击“新建”按钮，然后输入 C:\MinGW\bin 路径；接下来，按“确定”按钮完成。

- 11. 在“环境变量”和“系统属性”窗口中，单击“确定”以确认选择并继续。

- 12. 要查看 MinGW 是否安装成功，请在命令提示符或 cmd 中键入 gcc --version 并按 Enter。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_28_0.png)

### 使用 Visual Studio Code 编辑器开始编码。

- 1. 为了跟踪所有程序代码，我们在此位置建立了一个 C Programs 文件夹。在任何目录中，文件夹可以命名为任何名称。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_28_1.png)

- 2. 打开 VS Code 时，选择“添加文件夹”选项。





# 第 2 章：第一个程序

## 2.1：输入/输出

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_31_0.png)

C 输出：
printf() 函数是 C 编程中最常用的输出函数之一。调用此函数时，格式化输出将显示在屏幕上。例如，

```
Example 1: C Output
#include <stdio.h>
int main()
{
// Displays the string inside the quotation marks
printf("C Programming");
return 0;
}
```

输出：
C Programming

实现此程序的步骤是什么？

- 每个合法的 C 程序都必须包含 main() 函数。代码的执行从 main() 函数开始。
- printf() 是一个标准库函数，用于为屏幕生成格式化文本。该函数返回引号内的字符串。
- 必须在应用程序中包含 <stdio.h> 头文件，才能在程序中使用 printf()。
- main() 方法中包含的 return 0; 表达式表示程序的“退出状态”。它完全是可选的。

### 示例 2：整数输出

```
#include <stdio.h>
int main()
{
int cInteger = 8;
printf("Number = %d", cInteger);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_32_0.png)

打印 int 类型时，请使用 %d 格式说明符。在此示例中，cInteger 的值将替换引号内的 %d。

### 示例 3：float 和 double 输出

```
#include <stdio.h>
int main()
{
float num1 = 14.5;
double num2 = 10.4;
printf("num1 = %f\n", num1);
printf("num2 = %lf", num2);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_33_0.png)

%f 格式说明符用于打印 float 值。同样，double 数字可以通过使用 %lf 来显示。

### 示例 4：打印字符

```
#include <stdio.h>
int main()
{
char chr1 = 'b';
printf("character = %c", chr1);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_33_1.png)

%c 格式说明符用于打印 char。

### C 输入：

scanf() 是 C 编程中最广泛使用的函数之一，用于从用户获取输入。使用 scanf() 方法，您可以从键盘等常规输入设备读取格式化数据。

### 示例 5：整数输入/输出

```
#include <stdio.h>
int main()
{
    int cInteger;
    printf("Please enter an integer: ");
    scanf_s("%d", &cInteger);
    printf("Number = %d", cInteger);
    return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_34_0.png)

使用 %d 格式说明符可以通过上述所示的 scanf() 方法接受 int 用户输入。当用户输入整数时，该值将保存在程序的 cInteger 变量中。此外，&cInteger 在 scanf() 中被使用，因为 &cInteger 获取 cInteger 的地址，以及用户给出的值，该值保存在该地址中。

### 示例 6：浮点数和双精度输入/输出

```
#include <stdio.h>
int main()
{
float number1;
double number2;
printf("Please enter a number: ");
scanf_s("%f", &number1);
printf("Please enter another number: ");
scanf_s("%lf", &number2);
printf("number1 = %f\n", number1);
printf("number2 = %lf", number2);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_34_1.png)

对于 float 和 double，分别使用 %f 和 %lf 格式说明符。

### 示例 7：C 字符输入/输出

```
#include <stdio.h>
int main()
{
char chr1;
printf("Please enter a character: ");
scanf_s("%c", &chr1);
printf("You have entered %c.", chr1);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_35_0.png)

当用户将字符输入到前面的应用程序时，不会保存该字符。相反，会保存一个整数（ASCII 值）。当使用 %c 文本格式来表示该数字时，将显示输入的字符。%d 用于显示字符，并显示字符的 ASCII 值。

### 示例 8：ASCII 值

```
#include <stdio.h>
int main()
{
char chr1;
printf("Please enter a character: ");
scanf_s("%c", &chr1);
// %c is used to display a character
printf("You have entered %c.\n", chr1);
// %d is used to display the ASCII value
printf("ASCII value is %d.", chr1);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_36_0.png)

### I/O 多个值：

以下是接受多个用户输入并显示它们的方法。

示例：

```
#include <stdio.h>
int main()
{
int x;
float y;
printf("Please first enter an integer and then a float: ");
// Taking multiple inputs
scanf_s("%d%f", &x, &y);
printf("You have entered %d and %f", x, y);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_36_1.png)

## 2.2：变量

变量是编程中数据的容器（存储空间）。每个变量都必须赋予一个独特的名称来表示存储区域（标识符）。变量名只不过是内存位置的一个符号。

| 类型 | 定义 | 控制字符 | 限制 |
| :--- | :--- | :--- | :--- |
| int | 整数 | | -2147483648 到 2147483647 |
| short | 短整数 | | -32768 到 32767 |
| long | 长整数 | l 或 L | -2147483648 到 2147483647 |
| float | 浮点小数 | f 或 F | 1.1754e-038 到 3.40282e+038 |
| double | 双精度小数 | | 2.22507e-308 到 1.79769e+308 |
| long double | 长小数 | | 2.22507e-308 到 1.79769e+308 |
| char | 字符 | | -128 到 127 |
| unsigned int | 无符号整数 | | 0 到 4294967295 |
| unsigned short | 无符号短整数 | | 0 到 65535 |
| unsigned long | 无符号长整数 | | 0 到 4294967295 |
| unsigned char | 无符号字符 | | 0 到 255 |
| bool | 真或假 | | 真 = 1 且 假 = 0 |

### 示例 1：

```
#include <stdio.h>
int main()
{
    int playerPoints = 95;
}
```

在此示例中，playerPoints 是一个 int 类型的变量。此处将变量赋予整数值 95。

变量的值可以更改，这就是为什么它被称为变量。

### 示例 2：

```
#include <stdio.h>
int main()
{
    char chr = 'a';
    // some code
    chr = 'l';
}
```

### 变量命名指南：

- 1. 变量名不能包含字母（包括大写和小写）、数字或下划线以外的字符。
- 2. 变量的首字母应为下划线或字母。
- 3. 变量名（标识符）的长度没有限制。但是，如果变量名超过 31 个字符，某些编译器可能会出现问题。
- 4. 您应始终尝试为变量赋予有意义的名称。例如，firstName 比 fn 更合适的变量名。

C 是一种静态类型编程语言。这意味着一旦定义了变量，就无法修改其类型。

### 示例 3：

```
#include <stdio.h>
int main()
{
    int num = 5;     // integer variable
    num = 5.5;       // error
    double num;      // error
}
```

在此示例中，num 变量的类型是 int。该变量不能赋予浮点（小数）值 5.5。此外，您不能将变量的数据类型更改为 double。顺便说一句，为了在 C 中保存小数值，必须将其类型指定为 double 或 float。

### C 中的变量类型：

在 C 中，有几种类型的变量：

- 1. 局部变量

在块或函数内部定义的变量称为局部变量。它必须在块的开头声明。

### 示例 4：

```
#include <stdio.h>
int main()
{
    void cfunction();
    {
        int x = 10;//local variable
    }
}
```

在使用局部变量之前，必须对其进行初始化。

### 2. 全局变量

全局变量是在函数或块之外定义的变量。任何函数都可以修改全局变量的值。它可通过所有功能访问。它必须在块的开头声明。

### 示例 5：

```
#include <stdio.h>
int x = 20;//global variable
void cfunction1()
{
    printf("%d\n", x);
}
void cfunction2()
{
    printf("%d\n", x);
}
```






```c
int main() {
    cfunction1();
    cfunction2();
    return 0;
}
```

输出：

### 3. 静态变量

使用 static 关键字定义的变量称为静态变量。它在整个函数调用过程中保留其值。

### 示例 6:

```c
#include <stdio.h>
void cfunction() {
    int x = 10;//local variable
    static int y = 20;//static variable
    x = x + 10;
    y = y + 10;
    printf("\n%d,%d\n", x, y);
}
int main() {
    cfunction();
    cfunction();
    cfunction();
    return 0;
}
```

输出：

```c
20, 30
20, 40
20, 50
```

在上述示例中，局部变量在每次调用函数时都会显示相同的值，但静态变量会输出每次函数调用后递增的值。

### 4. 自动变量

默认情况下，C 中在块内定义的所有变量都是自动变量。使用 auto 关键字，可以显式指定自动变量。

### 示例 7:

```c
#include <stdio.h>
int main()
{
    int x = 10;//local variable (also automatic)
    auto y = 20;//automatic variable
}
```

### 5. 外部变量

可以通过使用外部变量在许多 C 源文件之间共享变量。必须使用 extern 关键字来定义外部变量

### 示例 8:

```c
cfile.h
extern int x= 10;//external variable (also global)
program.c
#include "cfile.h"
#include <stdio.h>
void printVal()
{
    printf("Global variable: %d", global_variable);
}
```

## 2.3：注释

注释是程序员可能在代码中包含的指示，以使代码更易于阅读和理解。

### 示例 1:

```c
#include <stdio.h>

int main()
{
    // print Hello World to the screen
    printf("Hello World");
    return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_42_0.png)

// print Hello World on the screen is a C programming comment in this case. C compilers entirely disregard comments.

### 注释类型：

- 1. 单行 C 注释

C 中的单行注释以 // 开头。它在同一行开始和结束。

### 示例 2:

```c
#include <stdio.h>
int main()
{
    // create an integer variable
    int age = 25;
// print the age variable
printf("Age: %d\n", age);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_43_0.png)

// construct integer variable and // display the age variable is 2 single comments in the preceding example.

此外，您可以将单行注释与代码一起使用。

### 示例 3:

```c
#include <stdio.h>
int main()
{
int age = 25; // create integer variable
}
```

编译器执行 // 之前的代码并忽略 // 之后的代码。

### 2. 多行 C 注释

C 编程中还有另一种注释，它使我们能够同时注释多行；这些称为多行注释。您可以使用 /*...*/ 符号来创建多行注释。

### 示例 4:

```c
/* This program takes age as input from the user
It stores it in the age variable
And prints the value using printf() */
#include <stdio.h>
int main()
{
    int age;
    printf("Enter the age: ");
    scanf_s("%d", &age);
    printf("Age = %d", age);
    return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_44_0.png)

在这种形式的注释中，C 编译器会忽略 /* 和 */ 之间的任何内容。

### C 中注释的用途：

- 1. 使代码更易于理解

通过在代码中添加注释，可以使其在将来更易于理解。否则，您将花费大量时间调试并试图理解自己的代码。在团队合作中，注释变得更加关键。它简化了其他开发人员理解和使用您的代码的过程。

- 2. 利用注释帮助调试

调试时，可能存在不想运行某个代码段的情况。例如，假设您不需要程序中的身高数据。因此，您可以将与身高相关的代码更改为注释，而不是删除与身高相关的代码。

### 示例 5:

```c
// Program to take age and height as input
#include <stdio.h>
int main()
{
    int age;
// double height;
printf("Enter the age: ");
scanf_s("%d", &age);
// printf("Enter the height: ");
// scanf("%f", &height);
printf("Age = %d", age);
// printf("\nHeight = %.1lf", height);
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_45_0.png)

如果您想要更多身高，只需删除正斜杠即可。此外，它们将变成断言而不是注释。

## 2.4：Hello World

### C "Hello, World!" 程序：

在下面的示例中，您将学习创建一个 C 系统以在屏幕上显示消息 "Hello, World!"。

输出 "Hello, World!" 的程序：

```c
#include <stdio.h>
int main()
{
    // printf() displays the string inside the quotation
    printf("Hello, World!\n");
    return 0;
}
```

输出：

```c
Hello, World!
```

### "Hello, World!" 程序如何工作？

- 预处理器指令 #include 指示编译器将 stdio.h（标准输入和输出）文件的内容合并到程序的源代码中。

- 该文件提供了 scanf() 和 printf() 等方法，允许您输入数据并在屏幕上显示。

- 假设您在不包含 stdio.h 头文件的情况下使用 printf() 例程，应用程序将无法正确编译。

- main() 函数是 C 程序执行开始的地方。

- 可以使用 printf() 函数（一个库函数）向桌面提供格式化输出。此程序的 printf() 函数在屏幕上显示单词 "Hello, World!"。

- return 0; 语句表示程序已达到其“退出状态”。通俗地说，这句话表示程序的结束。

# 第 3 章：数据类型

| 数据类型 | 格式 | 含义 |
| :--- | :--- | :--- |
| int | %d | 表示十进制整数值。 |
| | %u | 表示无符号整数值。 |
| | %o | 表示无符号八进制值。 |
| | %x | 表示无符号十六进制值。 |
| float | %f | 表示浮点值。 |
| | %e | 表示十进制或指数形式的浮点值。 |
| char | %c | 表示单个字符值。 |
| | %s | 表示字符串值。 |

## 3.1：初始化

### 在 C 中初始化变量的众多方法：

变量是分配给计算机内存中内存区域的随机名称。这些内存位置是计算机中内存区域的地址。假设您希望在脑海中跟踪我们的成绩。现在，这些成绩将记录在计算机内存的特定位置。现在，每当这些成绩更改时，它们将保存在与之前不同的存储位置。为了使检索这些内存位置更加方便，使用了变量。变量是分配给各种内存区域的名称。此变量引用与我们相关的特定值的内存区域。为了给这些变量赋值，必须先定义它们。变量初始化是指给尚未赋值的变量赋值。

变量初始化有两种形式：

### 静态与动态绑定

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_48_0.png)

- 静态初始化

在这种情况下，变量预先赋予一个值。因此，此变量充当常量。

- 动态初始化：

在这种情况下，变量在运行时赋予一个值。每次执行程序时，此类变量的值都可能更改。

以下是在 C 中初始化变量的各种方法：

### 方法 1（先声明变量，然后初始化）：

### 示例 1:

```c
#include <stdio.h>
int main()
{
    int a;
    a = 5;
}
```

### 方法 2（同时声明和初始化变量）：

### 示例 2:

```c
#include <stdio.h>
int main()
{
    int a = 5;
}
```

### 方法 3（同时声明多个变量，然后分别初始化）：

### 示例 3:

```c
#include <stdio.h>
int main()
{
    int a, b;
    a = 5;
    b = 10;
}
```

### 方法 4（同时声明和初始化多个变量）：

### 示例 4:

```c
#include <stdio.h>
int main()
{
    int a, b;
    a = b = 10;
}
```

### 示例 5:

```c
#include <stdio.h>
int main()
{
```




int a, b = 10, c = 20;
}

### 方法 6（动态初始化：值在运行时分配给变量。）:

### 示例 6:

```c
#include <stdio.h>
int main()
{
int a;
printf("Enter the value of a: ");
scanf_s("%d", &a);
printf("The entered value of a is: %d\n", a);
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_50_0.png)

## 3.2: 字符

此处旨在教你了解 C 字符类型，以及如何在 C 中定义、使用和显示字符变量。char 类型由 C 用于保存字符和字母。尽管如此，char 类型是整数类型，因为 C 保存的是整数而非下面的字符。计算机必须使用数值代码来指示字符，以将每个整数转换为相应的字符。ASCII（即美国信息交换标准代码）是最常用的数值代码。

ASCII 代码如下表所示：

| * | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | NUL | SOH | STX | ETX | EOT | ENQ | ACK | BEL | BS | TAB | LF | VT | FF | CR | SO | SI |
| 1 | DLE | DC1 | DC2 | DC3 | DC4 | NAK | SYN | ETB | CAN | EM | SUB | ESC | FS | GS | RS | US |
| 2 |   | ! | " | # | $ | % | & | ' | ( | ) | * | + | , | - | . | / |
| 3 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; | < | = | > | ? |
| 4 | @ | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| 5 | P | Q | R | S | T | U | V | W | X | Y | Z | [ | \\ | ] | ^ | _ |
| 6 | ` | a | b | c | d | e | f | g | h | i | j | k | l | m | n | o |
| 7 | p | q | r | s | t | u | v | w | x | y | z | { | \| | } | ~ | |

例如，整数 65 代表大写字母 A。

C 中的 char 类型具有一个 1 字节的内存单元，足以存储 ASCII 代码。除了 ASCII 代码外，还可使用不同的数值代码，例如扩展 ASCII 代码。遗憾的是，许多字符集包含超过 127 个甚至 255 个字符。因此，Unicode 被设计用于表示众多可用的字符集。目前，Unicode 包含约 40,000 个字符。

### 使用 C char 类型：

要定义字符类型的变量，请在变量名前加上 char 关键字。以下示例中声明了三个 char 变量。

### 示例 1:

```c
#include <stdio.h>
int main()
{
    char ch;
    char key, flag;
}
```

在此示例中，你可以使用字符常量来初始化字符变量。单个字符常量包含在单引号（'）中。

以下示例使用字符常量 'A' 定义并初始化 key 字符变量：

### 示例 2:

```c
#include <stdio.h>
int main()
{
    char key = 'A';
}
```

由于 char 类型是整数，你可以将整数初始化或赋值给 char 变量。不过，不鼓励这样做，因为代码可能不可移植。

### 示例 3:

```c
#include <stdio.h>
int main()
{
    ch = 66;
}
```

### 显示 C 字符类型：

在 C 中，你使用带有占位符 %c 的 printf() 方法来打印字符。如果使用 %d，则会返回整数而非字符。以下示例展示了如何在 C 中显示字符。

### 示例 4:

```c
#include <stdio.h>
int main()
{
    char ch = 'A';
    printf("ch = %c\n", ch);
    printf("ch = %d, hence an integer\n", ch);
    return 0;
}
```

### 输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_52_0.png)

## 3.3: 整型 Int：

整数是可能包含零、正值或负值但不包含小数值的完整整数。例如，0、-5 和 10。你可以使用 int 声明整数变量。

### 示例 1:

```c
#include <stdio.h>
int main()
{
    int id;
}
```

在此示例中，id 是整数类型变量。

在 C 编程中，可以同时声明多个变量。

### 示例 2:

```c
#include <stdio.h>
int main()
{
    int id, age;
}
```

整数通常长度为 4 字节（32 位）。此外，它在 -2147483648 到 2147483647 之间可能存在 2^32 种唯一状态。

### 整数类型：

整数是包含零、负值和正值的所有整数，例如 0、-1、1、2、... 2020。整数中没有小数点。例如，3.14 不是整数，因为它包含小数点。C 通过 int 关键字表示整数类型。以下定义了一个整数类型变量：

### 示例 3:

```c
#include <stdio.h>
int main()
{
    int age = 1;
}
```

在内部，C 使用固定数量的位（1 和 0 的序列）来存储整数。此外，位数因机器而异。例如，大多数 UNIX 工作站使用 32 位（4 字节）对整数进行编码。因此，int 数字的范围是 -2^31（-2,147,483,648）到 2^31-1（2,147,483,647）。然而，一些过时的计算机使用 16 位表示整数。因此，整数的范围是 -32,768 到 32,767。

limits.h 文件提供整数的最大值和最小值两个值。在你的 PC 上，以下程序显示整数范围：

### 示例 4:

```c
#include <stdio.h>
#include <limits.h>
int main()
{
    printf("%d, %d\n", INT_MIN, INT_MAX);
    return 0;
}
```

输出：

```
(-2147483648, 2147483647)
```

### short / long 限定符：

C 有两个限定符，short 和 long，用于修改整数的大小。short 通常长度为 16 位，而 long 最多为 32 位。原则是 short 不能超过 int，int 不能超过 long。然而，这取决于编译器是否遵循规范。

### 有符号 / 无符号整数：

有符号和无符号是 C 提供的两个整数限定符，可应用于任何整数。无符号整数始终为零或正值。

### 示例 5:

```c
#include <stdio.h>
int main()
{
    unsigned int quantity = 20;
    signed int profit = 0;
}
```

以下表格显示了整数类型及其同义词：

| 整数类型 | 同义词 |
|---|---|
| int | signed, signed int |
| short | short int, signed short, signed short int |
| long | long int, signed long, signed long int |
| long long | long long int, signed long long, signed long long int |

C 编程语言提供与每个有符号整数具有相同内存占用的可比无符号整数数据类型。以下表格显示了可用的不同无符号整数类型：

| 有符号整数类型 | 无符号整数类型 |
|---|---|
| int | unsigned int |
| short | unsigned short |
| long | unsigned long |
| long long | unsigned long long |

### 整数范围：

C 规定了每个整数类型所需的精确最小存储大小；例如，short 类型至少需要 2 字节的存储空间，long 类型至少需要 4 字节的存储空间。下表列出了 C 中最常见的整数类型大小：

| 类型 | 存储大小 | 最小值 | 最大值 |
| :--- | :--- | :--- | :--- |
| char | 1 字节 | -128 | 127 |
| unsigned char | 1 字节 | 0 | 255 |
| signed char | 1 字节 | -128 | 127 |
| int | 2 字节或 4 字节 | -32,768 或 -2,147,483,648 | 32,767 或 2,147,483,647 |
| unsigned int | 2 字节或 4 字节 | 0 | 65,535 或 2,147,483,647 |
| short | 2 字节 | -32,768 | 32,767 |
| unsigned short | 2 字节 | 0 | 65,535 |
| long | 4 字节 | -2,147,483,648 | 2,147,483,647 |
| unsigned long | 4 字节 | 0 | 4,294,967,295 |
| long long(C99) | 8 字节 | -9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| unsigned long long | 8 字节 | 0 | 18,446,744,073,709,551,615 |

### 获取整数类型的大小：

要了解整数数据类型的大小，可以使用 sizeof() 运算符，它以字节为单位返回类的大小，如以下示例所示。此类程序的示例包括以下程序，该程序使用 sizeof() 方法来确定不同整数类型的大小：

```c
#include <stdio.h>
int main()
{
    printf("sizeof(short) = %d bytes\n", sizeof(short));
}
```




## 3.4: 浮点类型：Float、double 和 long double

### Float 和 Double：

实数存储在 float 和 double 类型的变量中。

### 示例 1：

```c
#include <stdio.h>
int main()
{
    float salary;
    double price;
}
```

在 C 中，浮点数也可以使用指数表示法来表示。

### 示例 2：

```c
#include <stdio.h>
int main()
{
    float normalizationFactor = 22.442e2;
}
```

### float 和 double 术语有什么区别？

Float（单精度浮点类型数据）占用四个字节。而 double（双精度浮点类型数据）具有 8 字节的容量。

### 浮点数的数据类型：

### 基本浮点数 - float：

float 存储至少需要 32 位，但在 1.2E-38 到 3.4E+38 之间提供六位小数。

### 双精度 - double：

double 的内存容量是 float 的两倍（因此至少为 64 位）。作为交换，double 可在 2.3E-308 到 1.7E+308 之间提供 15 位小数的范围。

### 扩展 double 范围 - long double：

long double 至少需要 80 位。因此，在 3.4E-4932 到 1.1E+4932 之间可用 19 位小数。

以下示例使用 float 和 double 关键字定义浮点数变量：

### 示例 3：

```c
#include <stdio.h>
int main()
{
    float x = 0.1,
    y = 0.1,
    z = 0.1;
    float total = x + y + z;
    printf("The sum is %.20f\n", total);
    return 0;
}
```

输出：

```
The sum is 0.30000001192092896508
```

### 它是如何工作的？

- 首先，定义三个浮点变量 x、y 和 z。
- 其次，将三个整数自乘并显示结果。

0.1、0.1 和 0.1 的总和等于 0.30000001192092896000，而不是 0.3。这是因为浮点数具有高度的准确性。

### 什么是精度？

考虑分数 5/3。该值可以表示为小数形式 1.66666666...，包含无限多的数字。由于计算机使用有限数量的位，它们无法存储无限多的数字。相反，计算机会精确存储这些数字。精度以有效数字表示。准确度定义为数字在不牺牲数据的情况下可以表示的最大位数。

例如，float 类型（具有四个字节 = 四乘以八位 = 32 位）用于单精度值。这意味着 float 具有一个符号位、八个指数位和二十三个有效位。double 类型表示双精度数字，包括一个符号位、11 个指数位和 52 个有效位。（8 字节 x 8 位 = 64 位，等于 1 位加 52 位加 11 位）。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_59_0.png)

### Short 和 Long 限定符：

与整数一样，可以使用 long 和 short 限定符来指定浮点类的大小。下表总结了 C 中可用的多种浮点类型。

| 类型 | 大小 | 范围 | 最小正值 | 精度 |
| :--- | :--- | :--- | :--- | :--- |
| float | 4 字节 | ±3.4E+38 | 1.2E-38 | 6 位 |
| double | 8 字节 | ±1.7E+308 | 2.3E-308 | 15 位 |
| long double | 10 字节 | ±1.1E+4932 | 3.4E-4932 | 19 位 |

关键的是要记住，这仅仅是 C 规定的最低存储大小要求。

### float 的范围和精度：

可以使用 float.h 头文件来确定浮点数的值范围。该头文件提供 FLT_MIN、FLT_MAX 和 FLT_DIG 等宏，用于保存 float 类型的精度和范围。此外，float.h 还包含带有 DBL_ 和 LDBL_ 前缀的宏，用于 double 和 long double。以下应用程序显示系统的浮点存储量和精度。

### 示例 4：

```c
#include <stdio.h>
#include <stdlib.h>
#include <limits.h>
#include <float.h>
int main(int argc, char** argv)
{
    printf("Storage size for float : %d \n", sizeof(float));
    printf("FLT_MAX     : %g\n", (float)FLT_MAX);
    printf("FLT_MIN     : %g\n", (float)FLT_MIN);
    printf("-FLT_MAX    : %g\n", (float)-FLT_MAX);
    printf("-FLT_MIN : %g\n", (float)-FLT_MIN);
    printf("DBL_MAX : %g\n", (double)DBL_MAX);
    printf("DBL_MIN : %g\n", (double)DBL_MIN);
    printf("-DBL_MAX : %g\n", (double)-DBL_MAX);
    printf("Precision value: %d\n", FLT_DIG);
    return 0;
}
```

输出：

```
Storage size for float : 4
FLT_MAX : 3.40282e+38
FLT_MIN : 1.17549e-38
-FLT_MAX : -3.40282e+38
DBL_MAX : 1.79769e+308
DBL_MIN : 2.22507e-308
-DBL_MAX : -1.79769e+308
Precision value: 6
```

## 3.5: 字符串

在 C 编程中，字符串是以空字符 \0 结尾的字符序列。

### 示例 1：

```c
#include <stdio.h>
int main()
{
    char c[] = "c string";
}
```

当编译器遇到用双引号括起来的一系列字符时，默认会在末尾追加空字符 0。

| c | | s | t | r | i | n | g | \0 |
|---|---|---|---|---|---|---|---|---|

### 定义字符串的关键方法是什么？

以下示例说明如何定义字符串：

### 示例 2：

```c
#include <stdio.h>
int main()
{
    char s[5];
}
```

| s[0] | s[1] | s[2] | s[3] | s[4] |
|---|---|---|---|---|
| | | | | |

这里，定义了一个五字符字符串。

### 字符串应如何初始化？

字符串可以以多种方式初始化。

### 示例 3：

```c
#include <stdio.h>
int main()
{
    char c1[] = "abcd";
    char c2[50] = "abcd";
    char c3[] = { 'a', 'b', 'c', 'd', '\0' };
    char c4[5] = { 'a', 'b', 'c', 'd', '\0' };
}
```

| c[0] | c[1] | c[2] | c[3] | c[4] |
|---|---|---|---|---|
| a | b | c | d | \0 |

### 示例 4：

```c
#include <stdio.h>
int main()
{
    char c[5] = "abcde";
```

这里，有人试图将六个字符（最后一个字符是 ‘\0’）分配给一个五字符的 char 数组。这是不可接受的，你绝对不能这样做。

### 为字符串赋值：

在 C 中，字符串和数组是二等公民；定义后不支持赋值运算符。

### 示例 5：

```c
#include <stdio.h>
int main()
{
 char c[100];
 c = "C programming"; // Error! an array type is not assignable.
}
```

### 从用户读取字符串：

可以使用 scanf() 方法从用户读取字符串。scanf() 方法会扫描字符序列，直到遇到空白字符（换行符、空格、制表符等）。

### 示例 1：使用 scanf() 读取字符串

```c
#include <stdio.h>
int main()
{
 char name[40];
 printf("Please enter your name: ");
 scanf_s("%s", name);
 printf("Your name is %s.", name);
 return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_63_0.png)

尽管在前面的应用程序中输入了 John Fritz，但 name 字符串仅包含 "John"。这是因为 John 后面有一个空格。此外，请注意，代码中使用的是 name 而不是 &name 与 scanf() 一起。

scanf_s("%s", name);

这是因为 name 是一个 char 数组，在 C 中数组名会退化为指针。因此，scanf() 中的名称已经指向字符串第一个元素的位置，从而消除了对 & 的需求。

### 遍历字符串：

遍历字符串是每种编程语言的关键组成部分。您可能需要管理异常长的文本，这可以通过文本遍历来完成。遍历字符串与读取整数数组略有不同。要遍历数值数组，必须知道其长度；但是，对于字符串，可以利用空字符来识别字符串的结束并完成循环。

因此，遍历字符串有两种不同的方法：

- 1. 使用字符串的长度

请参考以下示例，用于统计短语中的元音字母。

### 示例 2：

```c
#include<stdio.h>
void main()
{
char s[13] = "cprogramming";
int i = 0;
int count = 0;
while (i < 13)
{
```



```c
if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i' || s[i] == 'u' || s[i]
== 'o')
{
    count++;
}
i++;
}
printf("The number of vowels is: %d\n", count);
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_65_0.png)

### 2. 利用空字符

考虑使用空字符统计元音的相同情况。

### 示例 3:

```c
#include<stdio.h>
void main()
{
    char s[13] = "cprogramming";
    int i = 0;
    int count = 0;
    while (s[i] != NULL)
    {
        if (s[i] == 'a' || s[i] == 'e' || s[i] == 'i' || s[i] == 'u' || s[i]
        == 'o')
        {
            count++;
        }
        i++;
    }
    printf("The number of vowels is: %d\n", count);
}
```

输出：

元音的数量是：3

### 如何读取字符串？

可以使用 fgets() 方法读取任意行文本。此外，可以使用 puts() 显示字符串。

### 示例 4: fgets() 和 puts()

```c
#include <stdio.h>
int main()
{
    char name[30];
    printf("Enter name: ");
    fgets(name, sizeof(name), stdin); // read string
    printf("Name: ");
    puts(name); // display string
    return 0;
}
```

输出：

Enter name: Olivia Rodrigo
Name: Olivia Rodrigo

在本示例中，fgets() 方法已用于从用户处检索短语。

```c
fgets(name, sizeof(name), stdin); // read string
```

sizeof(name) 的结果是 30。因此，您最多可以接受 30 个字符作为输入，这是 name 字符串的长度。puts(name) 用于输出文本。

此外，可以使用 gets() 方法来接受用户输入。但是，它已从 C 标准中删除。这是因为 gets() 接受任意长度的字符串。因此可能会发生缓冲区溢出。

### 将字符串传递给函数：

字符串（像数组一样）可以传递给函数。

### 示例 5: 将字符串传递给函数

```c
#include <stdio.h>
void displayString(char str[]);
int main()
{
    char str[50];
    printf("Enter string: ");
    fgets(str, sizeof(str), stdin);
    displayString(str); // Passing string to a function.
    return 0;
}
void displayString(char str[])
{
    printf("String Output: ");
    puts(str);
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_67_0.png)

C 提供了一套全面的函数来操作以空字符结尾的字符串：

| 序号 | 函数及用途 |
| :--- | :--- |
| 1 | strcpy(s1, s2); 将字符串 s2 复制到字符串 s1 中。 |
| 2 | strcat(s1, s2); 将字符串 s2 追加到字符串 s1 的末尾。 |
| 3 | strlen(s1); 返回字符串 s1 的长度。 |
| 4 | strcmp(s1, s2); 如果 s1 和 s2 相等，则输出 0；如果 s1 小于 s2，则小于 0；如果 s1 大于 s2，则大于 0。 |
| 5 | strchr(s1, ch); 该函数返回字符串 s1 中字符 ch 第一次出现的引用。 |
| 6 | strstr(s1, s2); 该函数返回字符串 s1 中字符串 s2 第一次出现的引用。 |

下面的示例使用了之前提到的一些函数：

### 示例 6:

```c
#include <stdio.h>
#include <string.h>
int main()
{
    char str1[12] = "Hello";
    char str2[12] = "World";
    char str3[12];
    int len;
    /* copy str1 into str3 */
    strcpy_s(str3, str1);
    printf("strcpy( str3, str1) : %s\n", str3);
    /* concatenates str1 and str2 */
    strcat_s(str1, str2);
    printf("strcat( str1, str2): %s\n", str1);
    /* total length of str1 after concatenation */
    len = strlen(str1);
    printf("strlen(str1) : %d\n", len);
    return 0;
}
```

编译并运行上述代码会产生以下结果：

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_69_0.png)

### 字符串和指针：

字符串标识符会像数组名一样“退化”为指针。因此，可以通过使用指针来操作字符串的组成部分。

### 示例 7: 字符串和指针

```c
#include <stdio.h>
int main(void)
{
   char name[] = "Harry Potter";
   printf("%c", *name);      // Output: H
   printf("%c", *(name + 1)); // Output: a
   printf("%c", *(name + 7)); // Output: o
   char* namePtr;
   namePtr = name;
   printf("%c", *namePtr);      // Output: H
   printf("%c", *(namePtr + 1)); // Output: a
   printf("%c\n", *(namePtr + 7)); // Output: o
}
```

## 3.6：数组

数组是一种可用于保存固定大小的相同项目顺序集合的数据结构。虽然数组用于保存数据，但通常将其视为同一种类型的变量组更为实用。与其定义 number0... 和 number98 这样的变量，不如声明一个名为 number 的单个数组变量，并使用 numbers[0]、numbers[1] 和 numbers[98] 来指示单个变量。使用索引来定位数组中的特定元素。所有数组都由相邻的内存区域组成。第一个元素由最低地址表示，而最后一个元素由最高地址表示。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_70_1.png)

能够保存多个值的变量称为数组。例如，如果您想保存 100 个整数，可以通过创建数组来实现。

### 示例 1:

```c
#include <stdio.h>
int main()
{
    int data[100];
}
```

### 定义数组的适当方式是什么？

`dataType arrayName[arraySize];`

### 示例 2:

```c
#include <stdio.h>
int main()
{
  float mark[5];
}
```

这里定义了一个名为 mark 的浮点数组。它的长度为 5。也就是说，它最多可以存储五个浮点数。请务必记住，一旦数组被定义，其大小和类型就无法修改。

### 访问数组元素：

使用索引来访问数组中的元素。假设您已按上述方式定义了一个名为 mark 的数组。第 1 个元素用 mark[0] 表示，第 2 个元素用 mark[1] 表示，以此类推。

| mark[0] | mark[1] | mark[2] | mark[3] | mark[4] |
|---|---|---|---|---|
| | | | | |

几点要点：

- 数组从零开始，而不是从一开始。在此示例中，mark[0] 是第一个元素。
- 如果数组长度为 n，则使用 n-1 位置来访问最后一个成员。mark[4] 是此的一个很好的示例。
- 假设 mark[0] 的起始地址为 2120d。那么 mark[1] 的地址将是 2124d。同样，mark[2] 将是 2128d，以此类推。

这是因为 float 的大小为 4 字节。

### 初始化数组的正确方式是什么？

数组可以作为声明过程的一部分进行初始化。

### 示例 3:

```c
#include <stdio.h>
int main()
{
  int mark[5] = { 18, 11, 9, 16, 8 };
}
```

下面的示例说明了设置数组的另一种方法。

### 示例 4:

```c
#include <stdio.h>
int main()
{
  int mark[] = { 18, 11, 9, 16, 8 };
}
```

在这种情况下，未给出维度。另一方面，编译器知道其容量为 5，因为您正在向其中放入 5 个项目。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_72_0.png)

这里，
mark[0] 等于 18
mark[1] 等于 11
mark[2] 等于 9
mark[3] 等于 16
mark[4] 等于 8

### 修改数组元素的值：

### 示例 5:

```c
#include <stdio.h>
int main()
{
    int mark[5] = { 18, 11, 9, 16, 8 };
    // set the third element's value to -1
    mark[2] = -1;
    // Set the fifth element's value to 0
    mark[4] = 0;
}
```

### 数组元素的输入与输出：

此示例展示了如何接受用户输入并将其保存在数组元素中。

### 示例 6:

```c
// collect data and save it in the fourth element
scanf_s("%d", &mark[3]);
// collect and store the data in the ith array element
scanf_s("%d", &mark[i - 1]);
```

以下是如何打印数组中单个元素的方法。

### 示例:

```c
// print the first element of the array
printf("%d", mark[0]);
// print the third element of the array
printf("%d", mark[2]);
// print ith element of the array
printf("%d", mark[i - 1]);
```

### 示例 7: 数组输入/输出

// 一个接受 5 个用户提供的值并将其存储在数组中的程序

// 打印数组的元素

```c
#include <stdio.h>
```





```
int main() {
int values[5];
printf("Enter 5 integers: ");
// accumulating and saving data in an array
for (int i = 0; i < 5; ++i) {
scanf_s("%d", &values[i]);
}
printf("Displaying integers: ");
// printing elements of an array
for (int i = 0; i < 5; ++i) {
printf("%d\n", values[i]);
}
return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_74_0.png)

这里使用了一个 for 循环来收集五个用户输入并将其保存在数组中。然后使用另一个循环在屏幕上显示这些项目。

### 示例 8：计算平均值

```
//program to determine the average of n integers using arrays
#include <stdio.h>
int main() {
int marks[10], i, n, sum = 0, average;
printf("Enter number of elements: ");
scanf_s("%d", &n);
for (i = 0; i < n; ++i) {
    printf("Enter number%d: ", i + 1);
    scanf_s("%d", &marks[i]);
    // adding user-supplied numbers to the sum variable
    sum += marks[i];
}
average = sum / n;
printf("Average = %d", average);
return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_75_0.png)

这里计算了用户提供的 n 个数字的平均值。

### 访问超出其边界的项目！

假设你已定义一个十个元素的数组。

假设：

```
#include<stdio.h>
int main()
{
    int testArray[10];
}
```

你可以访问从 testArray[0] 到 testArray[9] 的数组元素。

现在考虑如果你尝试访问 testArray[12] 的情况。该项目当前不可访问。这可能导致不可预测的输出（未定义行为）。偶尔，你可能会收到错误，但其他时候，你的软件可能会完美运行。因此，你绝不能访问数组边界之外的项目。

数组对 C 语言至关重要，应得到更多关注。C 程序员应理解以下关键的数组概念：

| 序号 | 概念与描述 |
|---|---|
| 1 | 多维数组。C 允许创建多维数组。二维数组是最简单的多维数组类型。 |
| 2 | 将数组传递给函数。你可以通过提供数组名（无需引用）将指向数组的指针发送给方法。 |
| 3 | 从函数返回数组。C 为过程输出数组提供了能力。 |
| 4 | 指向数组的指针。你可以仅通过提供数组名来生成指向数组第一个条目的指针，无需任何索引。 |

# 第 4 章：条件语句

## 4.1：关于条件语句

人类创建计算机系统是为了让自己的生活更加便捷。计算机以数不胜数的方式简化了我们的生活。例如，计算机被用于进行复杂的 ANOVA 计算，也被用于运行软件应用程序。

由于计算机无法自行推理，且人类希望将执行复杂甚至基本任务的工作交给计算机，因此必须开发软件来在计算机网络上运行并为其提供具体指令，以便其能够区分并理解在任何给定时刻为其所有者执行的操作。这些目标通过使用编程语言来实现。

条件语句、条件或表达式是编程语言元素，用于在满足特定条件时指示计算机执行特定操作。它们也称为条件逻辑。

条件语句在开发和软件工程领域至关重要，因为它们允许程序员模拟个人做出决策并基于这些决策采取行动的能力。开发人员和软件技术人员使用条件语句，使设备能够模拟效应的行为，以便做出决策并基于这些决策采取行动。

条件表达式是编程语言的一个功能，为程序员提供可修改的工具和功能，以便将机器投入生产性使用。

为了清晰起见，请允许我解释不同类型的条件语句。请记住，所有条件都返回一个 bool 值，这意味着它们要么为真，要么为假。

条件表达式用于各种编程语言，以向计算机建议在一组情况下应做出哪种选择。根据开发人员心中预期的功能，只有当后置条件全部为真或全部为假时，才会做出这些选择，此时即做出决策。

所有编程语言都包含条件表达式语法。

## 4.2：If-Else 条件

使用 C 语言的 if-else 语句，你可以根据预定义条件执行指定操作。如果提供的条件满足，则执行 if 块中所述的操作。

if-else 语句允许你根据指定的情况做出选择。如果提供的条件满足，则执行逻辑 'if' 主体中的语句，而逻辑 'otherwise' 主体中的语句不执行。同样，如果条件满足，则忽略 if 语句主体中的语句，并执行 'otherwise' 语句中的语句。

请参考以下 abc 表达式示例，以更好地理解该原理：

- 如果‘abc 表达式’为真，则执行以下语句：执行‘if’主体中的语句，忽略 otherwise 主体中的语句
- 如果‘abc 表达式’为假，则执行以下语句：忽略‘if’主体中的语句，执行 else 主体中的语句

if-else 语句在其最基本形式中调节程序流程，因此被称为控制流语句。

### 优点：

- if-else 语句帮助我们在编程中做出决策并执行适当的计算机代码。
- 它还有助于软件调试。

### 缺点：

- if-else 语句的缺点是增加了必须检查的代码路径数量。
- 当 if 语句数量较多时，代码可能变得难以阅读和复杂；在这种情况下，会使用 Switch case 语句。

### 以下是 C 语言 if 语句列表

- If 语句
- If-else 语句
- If else-if 链
- 嵌套 if

### If

可以使用 if 语句根据条件的有效性采取某些操作。它在需要针对各种情况采取各种操作时最有用。if 语句的语法在以下示例中显示。

### 示例 1：检查输入的数字是否为偶数

```
#include<stdio.h>
int main(){
int number=0;
printf("Enter a number:");
scanf("%d",&number);
if(number%2==0){
printf("%d is even number",number);
}
return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_80_0.png)

### 示例 2：查找三个变量中的最大值。

```
#include <stdio.h>
int main()
{
int a, b, c;
printf("Enter three numbers");
scanf("%d %d %d",&a,&b,&c);
if(a>b && a>c) // if a>b and a>c
{
    printf("%d is largest",a);
}
if(b>a && b > c) //if b>a and b>c
{
    printf("%d is largest",b);
}
if(c>a && c>b) //if c>a and c>b
{
    printf("%d is largest",c);
}
if(a == b && a == c) // if all are equal
{
    printf("All are equal");
}
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_81_0.png)

### If-Else

可以使用 if-else 表达式针对一个条件执行两个操作。作为 if-else 语句的扩展，if-else 语句可分别用于给定条件的正确性和错误性。在这种情况下，if 和 else 块不能同时运行。由于每个 if 条件都会触发一种 otherwise 场景，因此使用 if-else 语句几乎总是更可取。





if-else 语句的语法如下示例所示。

```
if(expression){
//code to be executed if the condition is true
}else{
//code to be executed if the condition is false
}
```

### 示例 3:

```
#include<stdio.h>
int main(){
int number=0;
printf("enter a number:");
scanf("%d",&number);
if(number%2==0){
printf("%d is even number",number);
}
else{
printf("%d is odd number",number);
}
return 0;
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_82_0.png)

### 示例 4: 检查是否可以缴税

```
#include <stdio.h>
int main()
{
 int age;
printf("Enter age: ");
scanf("%d",&age);
if(age>=18)
{
    printf("You are able and must pay.");
}
else
{
    printf("Sorry, you can't pay any taxes.");
}
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_83_0.png)

### 阶梯，If-Else-If

此语句是前一个 if-else 语句的扩展，称为 if-else-if 阶梯语句。它用于在各种不同设置下必须处理大量实例的情况。if-else-if 阶梯语句用于测试给定条件是否为真。如果其中一个条件为真，将执行 if 框架中定义的声明。如果另一个条件为真，将执行 else 方块中描述的注释。如果没有条件为真，将执行 else 块中定义的观察。可以使用多种 else-if 块。类似于 switch case 语句，default 会运行而不是 else 块，因为没有任何 case 匹配 default 条件。

```
if(condition1){
//code to be executed if condition1 is true
}else if(condition2){
//code to be executed if condition2 is true
}
else if(condition3){
//code to be executed if condition3 is true
}
...
else{
//code to be executed if all the conditions are false
}
```

### 示例 5:

```
#include<stdio.h>
int main(){
int number=0;
printf("enter a number:");
scanf("%d",&number);
if(number==10){
printf("number is equals to 10");
}
else if(number==50){
printf("number is equal to 50");
}
else if(number==100){
printf("number is equal to 100");
}
else{
printf("number is not equal to 10, 50 or 100");
}
return 0;
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_85_0.png)

### 示例 6: 成绩分配器

```
#include <stdio.h>
int main()
{
    int marks;
    printf("Enter your marks?");
    scanf("%d",&marks);
    if(marks > 85 && marks <= 100)
    {
        printf("Congrats ! you scored grade A ...");
    }
    else if (marks > 60 && marks <= 85)
    {
        printf("You scored grade B + ...");
    }
    else if (marks > 40 && marks <= 60)
    {
        printf("You scored grade B ...");
    }
    else if (marks > 30 && marks <= 40)
    {
        printf("You scored grade C ...");
    }
    else
    {
        printf("Sorry you failed ...");
    }
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_86_0.png)

## 4.3: switch 条件

在 C 语言中使用条件语句时，我们可以针对名为 switch 变量的单个值的每个不同组合执行多个操作。switch 语句是 if-else-if 阶梯语句的替代方案，它允许我们针对名为 switch 变量的单个值的每个不同组合执行多个操作。对于单个变量，在本节中，我们可以针对同一变量的各种值再次构建多个 case 语句。

### 优点:

- 1. 与可比的 if-else 语句相比，更易于理解。
- 2. 执行速度更快的可能性。
- 3. 更易于调试。
- 4. 更易于维护。
- 5. 一系列 "if-else" 语句会导致深层嵌套，使得编译更难以完成，尤其是在自然给定的代码中。
- 6. 目标可以通过在数据库中搜索来计算，这比可比的 if-else 表达式更高效。
- 7. 此外，由于它通常通过使用索引分支表来实现，优化后的版本在执行时间方面可能远快于 if-else 表达式。

### 缺点:

- 1. 不适用于浮点数、字符串或其他类型的数据。
- 2. 当情况多样时不适用。
- 3. 与范围不兼容（除非显式枚举）
- 4. 实际上，当以 collapse 作为默认路径构建时，switch/case 行甚至是计算机工程师中常见的问题根源。这是因为 "break" 几乎总是预期的路径，但只是 switch/case 语句的默认行为。

以下是 C 编程语言中 switch 语句的语法：

```
switch(expression){
case value1:
//code to be executed;
break; //optional
case value2:
//code to be executed;
break; //optional
......
default:
code to be executed if all cases are not matched;
}
```

以下是 C 编程语言中使用 switch 语句的规则:

- 1. switch 表达式将以字符或整数形式出现。
- 2. 在 switch 情况中，break 语句不是必需的。如果在实例中未检测到断点，则匹配 case 之后存在的所有 case 都将执行。C switch 语句的状态转换称为 fall-through 状态转换。
- 3. 在 switch 语句中，case 值只能在 switch 子句中使用。
- 4. 首先必须使用整数或字符常量作为 case 值。

请使用以下示例来帮助您更好地理解我的意思。我们假设存在以下变量:

```
int x,y,z;
char a,b;
float f;
```

| 有效 switch | 无效 switch | 有效 case | 无效 case |
|---|---|---|---|
| switch(x) | switch(f) | case 3; | case 2.5; |
| switch(func(x, y)) | - | case 'x'>'y'; | case 1,2,3; |
| switch(x>y) | switch(x+2.5) | case 'a'; | case x; |
| switch(a+b-2) | - | case 1+2; | case x+2; |

### switch case 的操作

首先，有必要对 switch 语句中提供的整数表达式求值。该值将逐一与每个 case 中提供的固定值进行比较。如果发现匹配，则将执行该 case 中声明的所有语句，以及随后的所有 case 和 default 声明。不能有两个 case 具有相同的值。如果所选 case 包含调试工具，则将忽略其后的所有 case，控制权将通过 switch 传递到下一个 case。如果不是这种情况，则将执行匹配 case 之后的所有 case。

以下是 C 编程语言中 switch 语句的基本示例:

```
#include<stdio.h>
int main(){
int number=0;
printf("enter a number:");
scanf("%d",&number);
switch(number){
case 10:
printf("number is equals to 10");
break;
case 50:
printf("number is equal to 50");
break;
case 100:
printf("number is equal to 100");
break;
default:
printf("number is not equal to 10, 50 or 100");
}
return 0;
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_89_0.png)

### 示例 1: 打印 Hi

```
#include <stdio.h>
int main()
{
    int x = 10, y = 5;
    switch(x>y && x+y>0)
    {
        case 1:
        printf("hi");
        break;
        case 0:
        printf("bye");
        break;
        default:
        printf(" Hello bye ");
    }
}
```

输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_90_0.png)

### C switch 条件语句是 fall-through

C 编程语言中的 switch 声明是 fall-through 的，这意味着如果在 switch case 中不使用 break 语句，则匹配 case 之后的所有实例都将执行。

### 示例 2: 使用 10,50,100 代码

```
#include<stdio.h>
int main(){
```





```c
int number = 0;

printf("enter a number:");
scanf("%d", &number);
switch(number) {
case 10:
printf("number is equal to 10\n");
case 50:
printf("number is equal to 50\n");
case 100:
printf("number is equal to 100\n");
default:
printf("number is not equal to 10, 50 or 100");
}

return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_91_0.png)

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_91_1.png)

### 嵌套的 switch case 语句

在 switch 语句中，你可以根据需要包含任意数量的 switch 语句来实现目标。嵌套 switch-case 语句就是以这种方式使用的一种语句。

示例 3：嵌套 Switch

```c
#include <stdio.h>
```

```c
int main() {
int i = 10;
int j = 20;
switch(i) {
case 10:
printf("the value of i evaluated in outer switch: %d\n", i);
case 20:
switch(j) {
case 20:
printf("The value of j evaluated in nested switch: %d\n", j);
}
}
printf("Exact value of i is : %d\n", i);
printf("Exact value of j is : %d\n", j);
return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_92_0.png)

## 4.4：If-Else 与 Switch 条件的比较

**if-else 与 switch 之间存在相似之处**

因为 if-else 和 switch 语句都充当程序中的决策语句。“决策语句”一词指的是，短语的结果将决定执行哪些声明。

### if-else 与 switch 语句的区别

下面是 if-else 语句与 switch 语句之间的区别：

### 1. 求值

### If-else

if-else 语句可以评估几乎任何形式的数据，包括整数、浮点数、字符、指针和布尔值等。

### Switch

switch 语句可用于评估整数或字符串。

### 2. 编辑

### If-else

修改 'if-else' 语句比较困难，因为删除 'else' 语句会导致其余代码混乱。

### Switch

与 'if-else' 语句相比，编辑 switch 语句不那么困难。从 switch 中删除的任何 case 都不会干扰 switch 中其余实例的执行。因此，我们可以说复合语句易于编辑和维护。

### 3. 表达式

### If-else

表达式可以是单个短语，也可以是用于多个选择的短语集合。使用此方法时，将根据一组值或条件找到一个值。它以同样的方式测试相等性和逻辑表达式。

### Switch

此块中包含一个表达式，该表达式可以是单个整数项或字符串对象。它仅测试表达式中的相等性。

### 4. 事件发生的顺序

### If-else

在 'if-else' 语句中，根据情况，将执行 'if' 框架或 'else' 部分，而不是两者都执行。

### Switch

同样，使用 'switch' 语句时，每个 case 将逐个处理，直到找不到 break 关键字或运行默认项为止。

### 5. 默认执行方法

### If-else

如果 'if' 语句中包含的条件不满足，则默认执行 else 块中的行，而不是 else 语句。

### Switch

如果 switch 语句中提供的短语与任何 case 都不匹配，则执行默认语句。如果未定义默认语句，则将执行默认语句。

### 6. 值

### If-else

值取决于 'if' 子句中提供的条件确定。根据该值，将调用并执行 'if' 或 'otherwise' 块。

### Switch

在这种情况下，由用户负责确定值。将根据用户的选择执行该操作。

### 7. 速度

### If-else

当有多个选项时，'if-else' 语句的执行速度较慢。

### Switch

由于 switch 表达式中的 case 值，编译时会创建一个跳转表。该跳转表根据表达式的结果确定执行路径。如果在两个选项之间进行选择，switch 语句的执行速度将比等效的 'if-else' 表达式逻辑快得多。

### 8. 用途

### If-else

它根据求值结果确定条件是真还是假。

### Switch

复合语句将变量的值与许多其他变量的值进行对比。如果值与某个 case 匹配，则将运行与该 case 关联的语句。否则，值将不匹配。

## 4.5：循环

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_96_0.png)

当一段代码需要执行多次时，可能会出现这种必要的情况。通常，指令按顺序执行：代码中的第一行首先执行，接着是下一行，依此类推。但是也有例外。

编程语言提供了各种控制结构，以便实现更复杂的执行路径。

借助循环语句，我们可以多次重复执行一条语句或一组语句。大多数编程语言中循环结构的典型形式如下表所示。

无限循环没有有效的退出机制。因此，循环将无限期运行，直到操作系统检测到它并以错误结束程序，或者直到发生其他事件，例如程序在一定时间后自动终止。

循环语句只需输入一次，循环就会运行十次，如下例所示。

在计算机编程中，循环是一组在满足预定条件之前重复执行的指令。

- 完成某项操作（例如检索和修改数据）后，会验证一个条件，例如确定数字是否已达到所需数字。
- 假设计数器未达到预期数字，则系列中的下一条指令会返回到链中的第一条命令并重复执行。如果计数器未达到最佳数字，则系列中的下一条命令会返回到系列中的第一个操作并重复执行。

如果满足条件，则下一条指令会“落入”下一个连续操作或分支到循环之外，循环终止。

循环有两种基本类型：

- 1. 入口控制循环：在此类循环中，在访问循环体之前会检查测试条件。测试条件通过后，会测试循环体。入口控制循环包括 For 循环和 While 循环。
- 2. 出口控制循环：在此形式的循环中，测试表达式在循环体末尾进行求值或评估，这称为出口控制循环。因此，无论条件语句中的表达式为真还是假，循环内容都将至少执行一次。出口控制循环由 do-while 循环表示。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_98_0.png)

### 1. For 循环

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_98_1.png)

fig: 循环流程图

可以构建一个 for 循环，这是一种控制流语句结构，将运行特定次数。该循环允许我们通过将一系列步骤分组在一行中来执行 n 个步骤。

for 循环由循环变量控制，定义如下：然后验证此循环参数的值是低于还是高于计数器变量的值。如果语句正确，则执行循环体，并自动修改循环变量。步骤会重复，直到达到退出条件。

初始化表达式：在此声明中，必须将循环计数初始化为某个数字。例如：int i = 1;





测试语句：在此表达式中，我们必须将条件置于审查之下。循环体将被执行，如果给定条件为真，则继续执行更新表达式；否则，我们将退出for循环并返回。举例：我等于10；

更新表达式：循环体执行后，此表达式按指定量增加或减少循环变量的值。举例：i++;

#### 语法：

```
for (initialization expr; test expr; update expr)
{
    // body of the loop
    // statements we want to execute
}
```

#### 示例 1：打印 Hello World

```
// C program to illustrate for loop
#include <stdio.h>

int main()
{
    int i=0;

    for (i = 1; i <= 10; i++)
    {
        printf("Hello World\n");
    }

    return 0;
}
```

#### 输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_100_0.png)

#### 嵌套for循环

当你在另一个循环中包含一个for循环时，这称为嵌套for循环。每当外层循环执行时，内层循环会完全运行。

#### 示例 2：2到100之间的质数

```
#include <stdio.h>
int main () {
/* local variable definition */
int i, j;
for(i = 2; i<100; i++)
{
for(j = 2; j <= (i/j); j++)
if(!(i%j)) break; // if factor found, not prime
if(j > (i/j)) printf("%d is prime\n", i);
}
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_101_0.png)

### 2. while循环

预测试循环是while循环的另一个名称。使用while循环时，一段代码可以根据某个布尔条件为真或假而多次执行。可以将其视为递归if语句。当循环次数事先未知时，通常会使用while循环。

### while循环有什么讲究？

- while循环会对括号内的testExpression进行求值。
- 如果testExpression变量为真，while循环的主体将执行任何为真的语句。第二次，testExpression会再次接受测试。
- 一旦testExpression被判定为假，过程会重复，直到如此。
- 如果testExpression返回假（结束），则停止。

#### 语法：

```
while (testExpression) {
// the body of the loop
}
```

#### 示例 3：

```
// Print numbers from 1 to 5
#include <stdio.h>
int main() {
int i = 1;
while (i <= 5) {
printf("%d\n", i);
++i;
}
return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_102_0.png)

### 3. do-while循环

do..while循环与while循环类似，有一个显著例外。do...while循环的主体至少执行一次迭代。测试表达式只能在之后求值。

### 关于do..while循环？

- 循环主体先执行一次。只有之后才会测试testExpression。
- 如果testExpression为真，会对testExpression进行第二次求值，然后循环主体再次运行。
- 这个循环会持续，直到testExpression被判定为假。
- 如果testExpression返回假，循环结束。

#### 语法：

```
{
// the body of the loop
}
while (testExpression);
```

#### 示例 4：

```
// Program to add numbers until the user enters zero
#include <stdio.h>
int main() {
double number, sum = 0;

// the body of the loop is executed at least once
do {
printf("Enter a number: ");
scanf("%lf", &number);
sum += number;
}
while(number != 0.0);
printf("Sum = %.2lf",sum);

return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_103_0.png)

### 4. 无限循环

当一段代码没有正常的退出机制时，称为无限循环（死循环）。当谓词始终返回真时会发生这种情况。这通常是一个错误。

#### 示例 5：

```
// C program to demonstrate infinite loops
// using for and while
// Uncomment the sections to see the output

#include <stdio.h>

int main ()
{
    int i;

    // This is an infinite for loop as the condition
    // expression is blank
    for ( ; ; )
    {
        printf("This loop will run forever.\n");
    }

    // This is an infinite for loop as the condition
    // given in while loop will keep repeating infinitely
    /*
    while (i != 0)
    {
        i-- ;
        printf( "This loop will run forever.\n");
    }
}

/*
// This is an infinite for loop as the condition
// given in while loop is "true"
/*
while (true)
{
    printf( "This loop will run forever.\n");
}
/*
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_105_0.png)

### break关键字

当遇到break语句时，循环会立即中断。语法如下：

```
break;
```

#### 示例 6：

```
while (testExpression) {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
}

do {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
} while (testExpression);

for (init; testExpression; update) {
  // codes
  // if (condition to break) {
  //   break;
  // }
  // codes
}
```

### continue关键字

使用continue语句时，会跳过循环的当前迭代，转而执行下一次迭代。语法如下：

```
while (testExpression) {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
}

do {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
} while (testExpression);

for (init; testExpression; update) {
  // codes
  if (testExpression) {
    continue;
  }
  // codes
}
```

# 第 5 章：指针

在C语言中，指针是可变的，并包含另一个变量的地址。该变量可以是整数、字符、数组、过程或任何其他类型的指针。指针的大小由架构决定。但是，在32位架构中，指针的大小为两字节。

请参考以下示例，了解如何定义存储整数地址的指针。

## 示例 1：

```
#include <stdio.h>

int main()
{
    int n = 10;
    int* p = &n; // Variable p of type pointer is pointing to the
    address of the variable n of type integer.
}
```

## 5.1：声明指针

在C语言中，可以使用*运算符（星号符号）来指定指针。此外，它还被称为间接指针，用于解引用指针。

### 示例 2：

```
#include <stdio.h>

int main()
{
    int* a;//pointer to int
    char* c;//pointer to char
}
```

### 指针示例 3：

以下是使用指针显示地址和值的示例。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_108_0.png)

如上所示，指针变量保存了number变量的地址，即0x123。number变量的值为100。但是，指针变量ptr的地址是0x155。你可以使用*（间接运算符）打印指针变量ptr的值。

请参考前面插图中所述的指针示例。

### 示例 4：

```
#include<stdio.h>
int main()
{
    int Var1 = 100;
    int* ptr;
    ptr = &Var1;//stores the address of number variable
    printf("Address of p variable is %x \n", ptr); // p contains the address of the number; therefore printing p gives the address of the number.
    printf("Value of p variable is %d \n", *ptr); // As you know
that * is used to dereference a pointer; therefore, if you print
*p, you will get the value stored at the address contained by
p.
    return 0;
}
```

输出：

Address of p variable is 780ff604
Value of p variable is 100

## 5.2：指向数组的指针

### 示例 5：

```
#include <stdio.h>
int main() {
int x[4];
int i;

for (i = 0; i < 4; ++i) {
    printf("&x[%d] = %p\n", i, &x[i]);
}

printf("Address of array x: %p\n", x);

return 0;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_109_0.png)

## 5.3：指向函数的指针

### 示例 6：

```
#include <stdio.h>
void swap(int* n1, int* n2);

int main()
{
    int num1 = 5, num2 = 10;
    // address of num1 and num2 is passed
    swap(&num1, &num2);
    printf("num1 = %d\n", num1);
    printf("num2 = %d\n", num2);
    return 0;
}

void swap(int* n1, int* n2)
{
    int temp;
    temp = *n1;
    *n1 = *n2;
    *n2 = temp;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_110_0.png)

## 5.4：指向结构体的指针

### 示例 7：

```
#include <stdio.h>
struct person
{
    int age;
    float weight;
};
```



int main()
{
    struct person* personPtr, person1;
    personPtr = &person1;
    printf("Enter age: ");
    scanf_s("%d", &personPtr->age);
    printf("Enter weight: ");
    scanf_s("%f", &personPtr->weight);
    printf("Displaying:\n");
    printf("Age: %d\n", personPtr->age);
    printf("weight: %f", personPtr->weight);
    return 0;
}

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_111_0.png)

## 5.5: 指针的优势

- 指针简化了代码并提高了效率；它用于检索字符串、树和其他数据类型，并与结构体、数组和函数兼容。
- 使用指针，您可以从函数中返回多个值。
- 它使您能够检索计算机上的任何内存地址。

## 5.6: 指针的用法

在 C 编程语言中，指针有多种用途。

- 1) 动态内存分配

在 C 编程语言中，您可以通过利用 malloc() 和 calloc() 方法动态分配内存，这两种方法都使用引用。

- 2) 函数、数组和结构体

指针在 C 编程语言的函数、数组和结构体中被广泛使用。它简化了代码并提高了性能。

### 地址运算符 (&):

运算符 '&' 返回的地址是变量的地址。但是，您必须使用 %u 来显示变量的地址。

```
Example 8:
#include<stdio.h>
int main()
{
    int Var1 = 100;
    printf("value of number is %d, address of number is %u\n", Var1, &Var1);
    return 0;
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_112_0.png)

### 空指针:

空指针是一个除了 NULL 之外未分配任何值的指针。如果在声明指针时没有地址可提供，您可以使用 NULL。它将创建更有效的策略。

### 示例 9:

```
#include<stdio.h>
int main()
{
int* p = NULL;
}
```

在大多数库中，指针的值为 0。（零）

### 示例 10: 一个指针程序用于在不使用第三个变量的情况下交换两个值。

```
#include<stdio.h>
int main()
{
int a = 10, b = 20, * p1 = &a, * p2 = &b;
printf("Before swap: *p1=%d *p2=%d", *p1, *p2);
*p1 = *p1 + *p2;
*p2 = *p1 - *p2;
*p1 = *p1 - *p2;
printf("\nAfter swap: *p1=%d *p2=%d", *p1, *p2);
return 0;
}
```

### 输出:

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_113_0.png)

## 5.7: 读取复杂指针

在 C 中读取复杂指针时，必须考虑众多因素。让我们检查用于操作指针的运算符的结合性和优先级。

| 运算符 | 优先级 | 结合性 |
| :--- | :--- | :--- |
| (), [] | 1 | 从左到右 |
| *, 标识符 | 2 | 从右到左 |
| 数据类型 | 3 | - |

您必须牢记，在这种情况下。

- * (): 这是用于声明和定义函数的括号运算符。
- * []: 此操作是数组的下标运算符。
- * *: 这是一个基于指针的运算符。
- * Identifier: 这是指针的名称。这将始终被赋予优先级。
- * Data type: 指定了指针所指向的变量的数据类型。此外，它还包含 signed int、long 等修饰符。

### 如何解释指针: int (*p)[10]:

要解释指针，有必要理解 () & [] 具有相同的优先级。因此，应考虑它们的结合性。因为结合性是从左到右，所以优先级给 ()。

在括号 () 内，指针运算符 * 和指针名称（标识符）p 是等价的。由于它们的结合性是从右到左，因此优先级给 p，第二优先级给 *。将 [] 分配第三优先级，因为数据类型优先。因此，指针将如下所示。

- char -> 4
- * -> 2
- p -> 1
- [10] -> 3

该指针将被解释为 p 是指向十维数字数组的指针。

### 示例 11:

应如何读取以下指针？

```
int (*p)(int (*)[2], int (*)(void))
```

### 解释:

此指针将被视为 p 是指向函数的指针，该函数将第一个参数视为大小为二的二维数字数组的指针，将第二个参数视为带有 void 参数和整数返回类型的函数的指针。

# 第 6 章: 函数

## 6.1: 关于函数

在 C 中，您可以将大型程序分解为其基本构建块，称为函数。函数由表示为的编程语句集合组成。多次，可以调用函数以确保 C 程序的可重用性和模块化。换句话说，程序是由一组函数创建的。在其他编程语言中，函数被称为过程或子程序。

## 6.2: C 中函数的优点

以下是 C 函数的一些优点。

- 您可以通过使用函数来避免在软件中反复重新创建相同的逻辑/代码。
- 您可以在程序中以及程序内的任何位置多次调用 C 函数。
- 当大型 C 程序被分解为多个函数时，您可以简单地跟踪它。
- C 函数的主要目标是可重用性。
- 但是，在 C 程序中，函数调用始终是开销。

## 6.3: 函数的特性

C 函数有三个不同的特性。

- 函数声明

函数的定义 要向编译器通知给定函数参数和返回类型的函数，函数必须在 C 程序中全局定义后才能使用。

```
Syntax:
return_type function_name (argument list);
```

- 函数调用

程序中的任何位置都可以调用函数。调用和声明函数时，参数列表必须相同。您必须提供函数定义指定的相同函数集。调用函数 可以在程序中几乎任何位置调用函数。调用函数和声明函数时，参数列表不能互不相同。我们必须传递与函数定义中定义的函数数量相同的函数集。

```
Syntax:
function_name (argument_list)
```

- 函数定义

此部分包括将要执行的实际语句。这是函数在被调用时拥有控制权的最关键组件。此时值得注意的是，函数只能返回一个值。函数的定义 它由程序将要执行的实际语句组成。每当调用函数时，控制权将转移到函数的最关键组件。必须注意的是，此时任务只能返回一个单一值。

```
Syntax:
return_type function_name (argument list)
{function body;}
```

### 函数语法:

```
#include <stdio.h>

int main()
{
    return_type function_name(data_type parameter...)
    {
        //code to be executed
    }
}
```

## 6.4: 函数类型

在 C 编程中，有两种不同类型的函数：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_118_0.png)

- 库函数:

术语“库函数”指的是在 C 头文件中定义的函数，如 printf()、scanf()、puts()、gets()、ceil() 和 floor()。

- 用户定义函数:

用户定义函数是 C 程序员创建以便多次重用的函数。它简化并优化了大型程序的代码。

### 返回值:

C 函数可能并不总是产生任何值。如果函数不需要返回任何值，请使用 void 作为返回类型。考虑一个不返回任何值的基本 C 函数。

### 无返回值示例:

```
#include <stdio.h>

int main()
{
    void hello();
    {
        printf("hello c\n");
    }
}
```

输出:
hello c

要从方法中输出任何值，必须使用任何数据类型，包括 int、long 和 char（以及其他）。函数的返回类型由将从中返回的值决定。让我们看看一个返回整数值作为函数结果的基本 C 函数。

### 带返回值示例:

```
#include <stdio.h>

int main()
{
    int get();
    {
        return 10;
    }
}
```





```
}
```

由于您需要将前面示例中的结果作为数字返回，因此返回数据类型为 int。如果您希望返回浮点值（例如 10.2、3.1、54.5 等），则必须将 float 指定为相关函数的返回数据类型。

### 示例 1：

```
#include <stdio.h>

int main()
{
    float get();
    {
        return 10.2;
    }
}
```

您现在必须调用该函数，以获取函数返回的值。

## 6.5：函数调用的众多方面

根据函数的不同，它可能并不总是接受任何参数。它也可能不会产生任何有用的信息。根据这些事实，可得出以下四种不同的函数调用特征：

- 无返回值且无参数的函数
- 有返回值且有参数的函数
- 有返回值且无参数的函数
- 无返回值且有参数的函数

### 无返回值且无参数的函数示例：

### 示例 1：

```
#include <stdio.h>

void printName();
void main()
{
    printf("Hello ");
    printName();
}

void printName()
{
    printf("C Programmers\n");
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_121_0.png)

### 示例 2：

```
#include<stdio.h>
void sum();
void main()
{
    printf("\nCalculating the sum of two numbers:");
    sum();
}

void sum()
{
    int x, y;
    printf("\nPlease enter two numbers\n");
    scanf_s("%d %d", &x, &y);
    printf("The sum is %d\n", x + y);
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_122_0.png)

### 有返回值且无参数的函数示例：

### 示例 3：

```
#include<stdio.h>
int sum();
void main()
{
    int result;
    printf("\nCalculating the sum of two numbers:\n");
    result = sum();
    printf("%d\n", result);
}

int sum()
{
    int x, y;
    printf("\nEnter two numbers\n");
    scanf_s("%d %d", &x, &y);
    return x + y;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_123_0.png)

### 示例 4：计算正方形面积的程序：

```
#include<stdio.h>
int square();
int main()
{
    printf("Calculating the area of the square\n");
    float sq_area = square();
    printf("The area of the square is: %f\n", sq_area);
}
int square()
{
    float sq_side;
    printf("Enter the square's side length in meters: ");
    scanf_s("%f", &sq_side);
    return sq_side * sq_side;
}
```

### 输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_123_1.png)

### 无返回值且有参数的函数示例：

### 示例 5：

```
#include<stdio.h>
void sum(int, int);
void main()
{
    int x, y, result;
    printf("\nCalculating the sum of two numbers:");
    printf("\nPlease enter two numbers:");
    scanf_s("%d %d", &x, &y);
    sum(x, y);
}
void sum(int x, int y)
{
    printf("The sum is %d\n", x + y);
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_124_0.png)

### 示例 6：计算五个数平均值的程序。

```
#include<stdio.h>
void average(int, int, int, int, int);
void main()
{
    int a1, a2, a3, a4, a5;
    printf("\nCalculating the average of five numbers:");
    printf("\nEnter five numbers:");
    scanf_s("%d %d %d %d %d", &a1, &a2, &a3, &a4, &a5);
    average(a1, a2, a3, a4, a5);
}
void average(int a1, int a2, int a3, int a4, int a5)
{
    float avg;
    avg = (a1 + a2 + a3 + a4 + a5) / 5;
    printf("The average of the five given numbers are: %f\n", avg);
}
```

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_125_0.png)

### 有返回值且有参数的函数示例：

### 示例 7：

```
#include<stdio.h>
int sum(int, int);
void main()
{
    int x, y, result;
    printf("\nCalculating the sum of two numbers:");
    printf("\nPlease enter two numbers:");
    scanf_s("%d %d", &x, &y);
    result = sum(x, y);
    printf("The sum is : %d\n", result);
}

int sum(int x, int y)
{
    return x + y;
}
```

输出：

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_125_1.png)

### 示例 8：验证数字是奇数还是偶数的程序

```
#include<stdio.h>
int even_odd(int);
void main()
{
    int n, flag = 0;
    printf("\nChecking whether a number is even or odd");
    printf("\nPlease enter a number: ");
    scanf_s("%d", &n);
    flag = even_odd(n);
    if (flag == 0)
    {
    printf("The number is odd\n");
    }
    else
    {
    printf("The number is even\n");
    }
}
int even_odd(int n)
{
    if (n % 2 == 0)
    {
    return 1;
    }
    else
    {
    return 0;
    }
}
```

### 输出：

检查数字是奇数还是偶数
请输入一个数字：9
该数字是奇数

## C 库函数：

那些在 C 中被收集并存储在称为库的中心位置的内置函数被称为库函数。此类函数用于执行各种专用过程。在此示例中，printf 库函数用于在控制台上打印内容。编译器设计者构建编译器使用的库函数。C 标准库中几乎所有函数都在各种头文件中指定，这些头文件以 .h 为扩展名存储。为了使我们的应用程序能够使用这些头文件中指定的库函数，您应将这些头文件纳入其中。请考虑以下示例：为了使用 printf/scanf 等库函数，您应在程序中包含头文件 stdio.h。头文件 Stdio.h 包含与标准输入/输出相关的所有库函数。
以下是最常见的头文件列表。

- stdio.h：此文件是程序的基本输入/输出头文件。它包含与标准输入和输出相关的所有库函数。
- setjmp.h：此文件中包含所有跳转例程。
- conio.h：此文件包含控制台输入和输出的头信息。
- stdlib.h：此头文件包含所有通用库函数，例如
- string.h：Gets()、puts() 及其他与字符串相关的库方法均包含在此包中。
- malloc()、calloc()、exit() 等等。它位于 lib 目录中。
- time.h：此头文件包含与时间相关的所有函数。
- ctype.h：此头文件提供处理字符的所有函数。
- math.h：sqrt()、pow() 及其他与算术运算相关的函数均包含在此头文件中。
- assert.h：此文件包含用于执行诊断的例程。
- stdarg.h：此头文件包含可变参数函数的定义。
- locale.h：此文件包含特定于某个区域设置的函数。
- errno.h：此文件包含用于处理错误的例程。
- signal.h：此头文件包含所有信号处理例程的定义。

# 第 7 章：预处理器

## 7.1：关于预处理器

C 处理器是 C 编译器用于在编译前修改程序的微处理器。C 编译器会自动调用它。这个程序是一个短语处理器，因为它使您能够为较长的结构创建宏和简短的缩写。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_129_0.png)

C 预处理器提供四种您可按需使用的不同功能。这些功能如下：

- 包含头文件：包含可根据需要导入到应用程序中的声明的文件。
- 宏级展开：可定义宏（即任意 C 代码片段的缩写），随后 C 预处理器会在整个程序中用宏的定义替换宏。
- 条件编译：一种满足一个或多个条件的编译方式。您可以使用特定的预处理指令，根据各种情况包含或省略程序部分。
- 行控制：一种命令。使用行命令告诉编译器每个其他源行所在的位置





如果您使用软件将编译后的代码合并或重新排列到稍后将生成的初始文件中，则会产生此情况。

C 预处理器的某些方面彼此不同。本文档包含关于 GNU C 预处理器（即 C 兼容编译预处理器）的信息。GNU C 预处理是 ANSI 标准 C 预处理器提供的功能集合。

预处理是一种处理器，可让您为冗长的结构设计缩写，这些结构可在程序中用于替代许多行代码，从而减少代码行数并节省时间。在 C 语言中，预处理器不是编译器的组成部分；相反，它是一个在构建前用于修改代码的独立程序。这也被称为宏处理器，因为它可帮助您使用短名称（称为宏）来定义代码。C 语言中的预处理器提供一些以字符 #（井号）开头的指令。这些预处理指令由一组语句组成，合并为一个在事件开始时使用的宏，以便在整个程序中可多次使用。

## 7.2: 预处理器指令

大多数预处理器功能只有在您通过预处理指令显式请求使用时才可用。

您可以通过在程序中包含以 '#' 开头的行来在程序中加入预处理指令。'#' 字符后跟一个标识符，即指令名称。例如，指令 '#define' 负责定义宏。此外，'#' 前后允许有空白字符。

允许的指令名称列表数量有限。程序无法定义新的预处理指令。

某些指令名称需要包含参数；这些参数构成指令行的其余部分，并必须与指令名称由空白字符隔开。对于 '#define'，需要提供宏的名称和所需的宏扩展。有关详细信息，请参阅简单宏部分。

在正常情况下，预处理指令不允许超过一行。可以使用反斜杠-换行（Backslash-Newline）在美观上将其分隔，但这不影响字符的含义。包含换行的注释也可能将指令拆分为多行，但在解析和实现指令之前，参数会被转换为空格。预处理指令中可能出现有意义换行的只有一个地方：字符串常量或字符常量内部。请注意，几乎所有可部署到预处理输出的 C 编译器都不接受作为字词参数包含换行的字词或字符常量。

- #define
- #define AGE 50
- #ifdef
- #ifdef SOLARIS

```
#ifndef
#ifndef WINDOWS
#warning
#warning Non-critical error found
#error
#error Windows is an unsupported platform
```

'#' 和指令名称不能源自宏展开。例如，如果将单词 'foo' 指定为展开为单词 'define' 的宏，这并不意味着预处理指令 '#foo' 是合法的。

开发者编写 C 程序，程序在继续之前会检查是否可访问任何预处理器指令。如果可用，将执行预处理器的操作；否则，编译器将生成目标代码。链接器随后将执行代码中的指令。如果未提供预处理器命令，程序将传递给编译器。编译器将生成目标代码，随后链接器将执行该代码。

## 7.3: 头文件

头文件是一个包含在各源文件之间共享的 C 指令和宏定义的文件。当您在程序中使用 C 预处理器指令 '#include' 时，您请求将头文件包含在您的程序中。包含是指将一个主程序包含在另一个头文件中（或反之亦然）。

头文件是 C 程序的辅助文件，包含不同函数及其相关变量的定义，必须借助预处理器 #include 命令将其导出到 C 程序中，以便 C 程序正常运行。所有头文件都带有扩展名 '.h'，其中包含 C 函数声明和宏定义。可以使用预处理器命令 #include 请求头文件，换句话说，也可以请求头文件。标准头文件是 C 编译器提供的常规头文件。引入头文件意味着头文件的内容将在 C 或 C++ 应用程序的源程序中使用。一种基本方法是将所有宏、环境变量、常量和其他代码理念保存在头文件中，而不是保存在基本代码本身中。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_133_0.png)

## 7.4: 头文件的用途

头文件有两种用途。

- 系统头文件中描述了操作系统各个部分的接口。您随程序附带它们，以提供定义并声明您将需要调用系统函数和库。
- 在程序的头文件中，您将看到连接各个源文件的接口声明。当您有一组在许多源文件中所需的相关宏定义时，为每个文件创建一个头文件是个好主意。

在 C 编译过程中，包含头文件所达到的效果与将内容复制到每个需要它的源代码中相同。另一方面，这种复制既耗时又容易出错。使用头文件时，所有相关声明都包含在单个文件中。如果需要，可以在单个位置进行修改，包含头文件的应用程序在下次重新编译时将使用新版本。头文件消除了查找和修改所有副本的耗时任务，而危险在于，未能找到某个副本会导致整个程序出现错误。

标准做法是在头文件名末尾使用 '.h' 后缀。尽量避免在头文件名中使用奇怪的字符，因为这会影响可移植性。

| 类别 | 头文件 |
| --- | --- |
| 输入/输出函数 | stdio.h |
| 控制台输入/输出函数 | conio.h |
| 通用实用函数 | stdlib.h |
| 数学函数 | math.h |
| 字符串函数 | string.h |
| 字符处理函数 | ctype.h |
| 日期和时间函数 | time.h |
| 浮点类型限制 | float.h |

### 预先存在的文件

这些文件是 C 编译器中已存在的文件；我们只需在希望使用它们时随时导入即可。例如，#include <Filename.h>

### 用户定义的文件

当用户希望指定自己的头文件时，使用 "#include"，可以使用 "#include" 命令轻松导入。例如，#include "Filename.h" 将是合适的。

总之，这些是我们在应用程序中包含头文件的 2 种技术。例如，预处理器指令 "#include" 仅负责通知翻译器，头文件必须在主编译之前进行评估，并且必须包含程序运行所需的所有基本功能。在当前工作目录中搜索文档并找到它后，预处理器会从应用程序内部包含该文件。

```
int main()
{
int num1 = 25;
int num2 = 3;
int t=0, m=0;
t = sqrt(num1);
m = pow(t, num2);
printf("t = %d\n ", t);
printf("m = %d ", m);
return 0;
}
}
Output:
t = 5
m = 125
```

使用 pow() 例程，我们可以计算 25 的平方根，然后将其乘以 3 以得到 5 的 3 次方。在前一个程序中，我们使用了两个头文件，#include <stdio.h> 和 #include <math.h>，来执行不同的数学运算。

## 7.5: 宏预处理器

宏是一种您可以创建一次并反复使用的缩写。C 预处理器中宏有几个复杂方面，这里均有说明。简单宏始终以相同方式展开，无论上下文如何。接受参数并将参数替换到宏操作中的宏称为参数宏。预定义宏是那些已预定义且似乎可访问的宏。字符串化是将宏参数转换为字符串常量的过程。连接是从宏参数中取出的片段创建标记的过程。取消定义宏是将其从定义中删除的操作。更改宏的定义称为重新定义。宏的陷阱：对于初学者来说，宏可能会令人困惑。

| 宏 | 描述 |
| --- | --- |
| __DATE__ | 表示当前日期，格式为 "MMM DD YYYY"。 |
| __TIME__ | 表示当前时间，格式为 "HH:MM: SS"。 |
| __FILE__ | 表示当前文件名。 |
| __LINE__ | 表示当前行号。 |
| __STDC__ | 值 1 表示编译器符合 ANSI 规范。 |





如前所述，宏是一种包含一组断言的代码，这些断言执行特定任务或希望在整个程序中多次使用的逻辑。当需要此逻辑时，我们可以在程序中简单地声明指定的宏，并在整个程序中需要执行该逻辑时随时调用它。如果编译器在程序中检测到此前缀名称，编译器会将宏术语替换为在程序开头声明的一段代码。#define 指令用于声明宏的名称。

```c
#include <stdio.h>
#define MAX 8
int main()
{
    printf("To print the digits using the macro definition");
    for (int i = 0; i < MAX; i++)
    {
        printf("%d ", i);
    }
}
```

请注意，我们创建了一个名为 "MAX" 且值为 8 的宏。如上述程序所示。这意味着软件使用宏术语来打印直到程序代码开头指定的宏值的数字。

C 语言中有两种宏：全局宏和局部宏。宏的行为与对象和函数类似。对象类宏使用符号常量来指定标识符，并用符号表示它们。

根据附带的图表，宏的结构如下：本节包含三个组件：

- PI - 宏名称
- 3.14 - 宏值
- #define - 预处理器指令

```c
#include<stdio.h>
// This is the macro definition
#define PI 3.14
void main()
{
    // declaration and initialization of radius
    int radius = 5;
    // declaration and calculating the area
    int area = PI * (radius*radius);
    // Printing the area of the circle
    printf("Area of circle is %d", area);
}
```

输出：
圆的面积是 78.500000

## 7.6：C 中的预定义宏

有几个简单的宏是预定义的。您可以自由使用它们，而无需为每个宏提供定义。存在两种类型的宏：标准短语和系统特定宏。

- 标准预设：这些是标准预定义宏。
- 非标准预定义宏是已预定义的非标准宏。

ANSI C 编程语言（与程序代码配合使用）包含可在应用程序中使用的预定义宏。预定义宏的以下列表包括以下项目：

- __FILE__：此宏将显示当前文件名。
- __DATE__：此宏定义程序的当前日期，并将以 "MMM DD YY" 格式显示。
- __TIME__：当当前时间以 "HH:MM:SS" 格式呈现时，此宏也定义当前时间，如宏 "TIME" 所指定。
- __LINE__：在此情况下，__LINE__ 是一个宏，用于指定程序中当前使用的行号。

当编译器生成此 ANSI 标准时，__STDC__ 宏具有一个值为 1 的 ANSI 标准值，表明其符合标准。

```c
#include<stdio.h>
int main()
{
    printf("Below are a few of preset macros that are often used\nin C");
    printf("This will print the current File name: %s", __FILE__);
    printf("This will print the current Time: %s", __TIME__);
    printf("This will print the current File name: %s", __FILE__);
    printf("This will print the current Time: %s", __TIME__);
    return 0;
}
```

说明指出，当编译器生成符合 ANSI 标准的代码时，宏 __STDC__ 被设置为值 1，表明代码遵循该标准。示例中提供的程序演示了 C 中一些预定义宏的用法。例如，DATE 宏用于打印当前日期，TIME 宏用于打印当前时间。该程序还尝试打印一个名为 "TIME" 的宏，该宏不是预定义宏，并将导致编译错误。总体而言，该程序作为宏的概念及其在 C 编程中如何使用的介绍。

## 7.7：条件编译

条件指令允许在宏预处理器中的某些条件下在编译期间忽略程序的一部分。条件可验证算术短语或名称是否在 C 预处理器中声明为宏并满足条件。

尽管 C 预处理器中的预条件在某些方面与 C 中的 'if' 语句相似，但理解它们之间的差异至关重要。'if' 语句中的条件在程序执行期间求值。其目的是根据给定的操作数据，使程序在每次运行时表现不同。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_140_0.png)

条件预处理指令中的条件在编译程序时进行测试。其目的是根据编译时的情况，允许将不同的代码包含在程序中。

- 用途：条件编译用于什么？
- 语法：如何编写条件编译。
- 删除：将代码变成注释。
- 宏：为什么条件编译与宏一起使用。
- 断言：如何以及为什么使用断言。
- 错误：检测不一致的编译参数。

条件编译总结如下：

- 在程序中做出选择有三种方法。第一种方法是使用 if-else 语句，第二种方法是使用条件运算符，第三种方法是使用 switch 语句。
- if 子句的标准范围仅是下一句，这是最具限制性的。因此，要执行多行代码，必须将它们放在一对花括号中。
- if 块不一定总是与另一个子句配对。
- 另一方面，else 块始终与 if 表达式相连。
- 一旦确定 if-else 链的输出只能是两种可能结果之一，则应将该链替换为 else-if 子句或使用逻辑运算符。
- 使用二元运算符 && 和 ||，而使用一元运算符 !。
- 测试表达式使用零和非零值对每个测试表达式进行求值。值为零的整数被视为假，而值大于零的整数被视为真。
- 与条件运算符一起使用的赋值语句必须包含在一对括号内。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_142_0.png)

## 7.8：总结

第 7 章讨论了 C 编程中的预处理器。预处理器是一个允许程序员创建宏以及为程序中更长结构创建缩写的程序。预处理器提供包含头文件、展开宏、条件编译和行控制的功能。预处理指令以井号开头，程序员可以使用这些指令请求预处理器执行各种任务。头文件包含在各种源文件之间共享的 C 指令和宏定义，程序员可以使用预处理器指令 #include 将头文件包含在他们的程序中。本章讨论了头文件的用途，包括定义操作系统各个部分的接口，以及将宏和其他代码思路保存在单独的文件中而不是主代码中。

# 第 8 章：内存操作

## 8.1：关于内存操作

一般来说，内存分配运行计算机程序和服务以在计算机上预留部分或全部物理或虚拟内存；此过程称为内存分配。本质上，这是一个物理功能，通过操作系统和软件程序来管理内存。内存分配有两种类型：静态和动态。在 C 语言中，我们看到内存分配，即在编写 C 程序时分配内存的方法，这意味着内存在编译时分配；以及动态内存分配，即在运行时分配内存的过程。

内存分配可定义为“在程序执行环境中为程序分配内存区域。这样做是为了释放内存以分别保存变量或类和结构的对象。例如，每当声明变量时，操作系统会为它们生成块，然后可以通过在操作系统中定义相应的对象来访问这些块。

C 以三种方式与内存交互：自动、静态或动态。它使用 realloc() 和 malloc() 等方法来维护内存。C++ 中的动态内存分配使用这些方法；然而，new 和 delete 运算符提供相同的功能，使过程更加容易。

在这些运算符无法正常工作的情况下，需要使用 malloc。另一方面，C 程序员必须依赖自动、静态或动态分配。在三种选项中，动态内存分配通常是最灵活且最高效的选项。





## 8.2: 内存类型

### 静态内存:

如前所述，静态内存分配是在计算机程序首次启动时为数据变量分配内存的过程。这种分配形式的例外包括默认值、文件作用域变量以及已定义为静态变量的变量。这种分配形式在分配内存时存在一个缺点。我们必须确切知道正在分配多少内存，因为这种技术分配的是固定内存，一旦分配后无法更改。

- 静态内存分配具有多种独特特性。这种分配形式永久性地分配变量，这意味着这种分配中使用的内存确实可以被重用，因此这种分配形式效率更低。这种分配利用栈来执行分配操作。

```
void play x;
}
the first paragraph ()
```

```
{
int y; int y; int y
c[10] is an integer;
return 1;
}
```

前面程序中的变量 x、y 和 z 是静态分配的，这意味着变量数据的内存在编译时被严格分配。需要注意的是，当值不再使用时需要进行内存擦除，因为会发生内存泄漏。在静态内存分配中，保留的内存会在变量作用域过期后不可避免地释放，这意味着一旦静态内存分配中变量的作用域过期，内存就会被释放。

- 变量可以在内部或外部定义为静态，这意味着其值将在程序结束前保持不变，这可以通过在局部变量前使用 static 关键字来实现。函数可能具有内部和外部静态变量，这些变量可以定义在函数内部或外部。

```
void stat(void); int main()
{
for(i=1; i<3; i++) for(i=1; i<3; i++)
stat();
return 1;
}
```

```
static void stat(void)
{
int n = 0;
n = n+1; n = n+1;
printf("n = %d\n", n); printf("n = %d\n", n);
}
```

### 动态内存:

C语言中动态内存分配的基本概念是手动内存管理，这是通过使用C标准库中可用的四种方法来实现的。为此，C语言中的动态内存分配可以描述为在使用过程中修改数据元素（例如数组）大小的过程。

这允许内存分配在运行时而非编译期间发生，这与编译时C中的静态内存空间不同。静态数据在整个程序期间都会保留，无论是否需要。使用动态内存分配为程序员提供了更大的自由度来控制已分配的内存。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_146_0.png)

即使在自动分配的数据中，它也无法在同时被多个函数使用时保持功能。只有动态内存分配可以用于众多场景，因为它从堆或空闲内存中分配内存，这是专门为这些操作组织的一部分内存，可以在各种情况下使用。

要从堆中手动分配内存块，可以使用库函数（来自 stdlib.h 头文件），例如 malloc()，应用程序通过 malloc() 返回的指针访问这些块。当内存不再需要或使用时，只需将其释放，以便将来可用于其他目的。

由于C是编译型语言，在内存管理方面有特定的限制和约束。例如，更改数组大小的指令。要完全理解动态内存分配，我们必须先了解数组。

数组可以描述为存放在连续内存位置中的对象集合。考虑以下场景：一个数组长度为6个元素；但是，只有其中3个元素需要插入数组。基本上，在这种情况下，剩余的列会滥用RAM。

虽然数组均匀分布，但集合的一半被浪费，这在编译过程中生成内存时经常发生。此外，当需要输入的索引多于项目时，也可能出现这种困难。

例如，假设一个数组有5个元素，还需要插入6个组件，需要使用11个索引才能完成任务。在这些类型的场景中，当需要更改数组大小时，会使用动态内存分配来完成任务。

如前所述，动态内存分配是在运行时或程序执行期间分配内存。C编程语言使用动态内存分配来执行各种操作。

这种手动内存管理由C编程语言中的四个库函数实现。以下是这四个函数的示例：

- malloc()
- free()
- calloc()
- realloc()

## 8.3: 动态内存分配

C语言中动态内存分配的基本概念是手动内存管理，这是通过使用C标准库中可用的四种方法来实现的。为此，C语言中的动态内存分配可以描述为在使用过程中修改数据结构（例如数组）大小的过程。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_148_0.png)

这允许内存分配在运行时而非编译期间发生，这与C中的静态系统内存情况相同。静态数据在整个应用程序期间都会存储，无论是否需要。使用动态内存分配为程序员在控制已分配内存方面提供了很大的自由度。

即使在自动分配的数据中，当对同一对象进行多个函数调用时，也无法正常工作。由于只能从堆或空闲内存分配空间（这是专门为这些操作组织的一部分内存），因此只有内存管理分配可以用于许多场景，只有内存访问分配可以用于众多情况。

要从堆中手动分配内存块，可以使用库过程（来自 stdlib.h 头文件），例如 malloc()，应用程序通过 malloc() 返回的指针访问这些块。当内存不再需要或使用时，将其释放，以便将来可用于其他目的。

C是一种高级编程语言，在内存管理方面有特定的边界和规则。例如，修改数组大小的规则。要完全理解分配，我们必须先了解数组的最基本形式是什么。

数组是存储在连续内存区域中的事物集合，可以看作是对象集合。考虑以下场景：一个数组长度为6个元素。但是，只有其中3个元素需要插入数组。基本上，在这种情况下，剩余的索引是RAM的浪费。

## 8.4: 静态内存分配

当使用静态内存分配时，分配的内存是固定的，分配后无法更改。必须在内存分配之前确定内存需求，以实现更好的内存管理。

例如，数组声明是静态计算机内存的一个实例，因为集合的大小必须在程序使用之前已知。一旦内存被分配，就无法调整数组的长度。

```
#include <stdio.h>
```

```
void main()



{
int x[35], i;
for(i=0;i<35;i++){
cin>>x[i];
}
for(i=0;i<35;i++){
cout<<x[i];
}
}

数组的声明是稳定的，存储在构建本身的那一刻分配。因为数组的大小是固定的，如 int x[35] 的值所示，这说明了静态内存分配。在程序执行的任何时刻，您都无法调整数组的形状。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_150_0.png)

## 8.5: 内存分配前缀

### MALLOC:

在 C 中，基本内存分配由前缀 malloc 表示，其关联的 malloc () 函数负责动态创建给定大小的单个大内存块。该方法返回 void 类型的指针，这意味着它没有效果。

现在可以对它们进行操作，并转换为任何数量或形式的引用，由于转换，这些块最初都用默认垃圾值初始化。如果存储空间不足，分配操作将失败，并返回 NULL 指针。

由于它包含垃圾值，并且如果无法分配所需内存，该方法在调用时会返回空指针。该算法在执行期间分配内存，但不会在执行期间初始化内存分配。

### 语法:

```
ptr = (castType*) malloc(size);
```

### 代码:

```
ptr = (float*) malloc(100 * sizeof(float));
```

### CALLOC:

术语 "cell" 指的是 "连续分配"，malloc () 方法用于按参数指定的顺序动态创建多个内存块。使用 calloc () 与使用 malloc () 类似，区别在于 malloc() 将每个块初始化为默认值零，而 calloc () 将每个块初始化为默认值 void。calloc () 方法最多可接受两个输入，在 Python 编程语言中称为参数。

```
(CastType*) calloc(n, size)
```

### FREE:

free () 方法用于释放使用 malloc () 和 calloc () 函数动态分配的内存。仅使用 free () 不足以进行释放，因此库还包含以下额外方法。该函数基本上用于释放内存，从而减少使用效率低下的空间量。

如果内存空间未被使用，应将其清除或释放。如上所述，malloc () 和 calloc () 函数仅创建内存，它们无法自行清除内存；因此，必须直接使用 free () 方法来释放当前未使用的内存，以防止内存泄漏。

### 语法:

```
free(ptr_variable);
```

Malloc () 和 Free () 共同使用如下：

```
#include <stdio.h>
#include <stdlib.h>

int main() {
 int n, i, *ptr, sum = 0;

 printf("Enter the number of elements: ");
 scanf("%d", &n);

 ptr = (int*) malloc(n * sizeof(int));

 // if memory cannot be allocated
 if(ptr == NULL) {
 printf("Error! memory can not be allocated.");
 exit(0);
 }
 printf("Enter elements: ");
 for(i = 0; i < n; ++i) {
     scanf("%d", ptr + i);
     sum += *(ptr + i);
 }
 printf("Sum = %d", sum);
 // deallocating the memory
 free(ptr);
}
```

输出：
Enter the number of elements: 3
Enter elements: 100
20
36
Sum = 156

### REALLOC:

例如，假设用户希望分配更多内存，即超过程序启动或所需的内存。在这种情况下，我们可以使用 realloc () 方法来更改已分配的内存量。正如其名称所示，realloc () 允许内存保留先前指定的值，同时允许用垃圾值分配新的内存区域。同样，如果内存空间不足，分配过程将失败并生成 NULL 指针。

### 语法:

```
ptr = realloc(ptr, x);
```

### 代码:

```
#include <stdio.h>
#include <stdlib.h>

int main() {
int *ptr, i , n1, n2;
printf("Enter size of Memory: ");
scanf("%d", &n1);

ptr = (int*) malloc(n1 * sizeof(int));
printf("Addresses of previous memory:\n");
for(i = 0; i < n1; ++i)
printf("%p\n", ptr + i);
printf("\nEnter the new size: ");
scanf("%d", &n2);

// reallocating the memory
ptr = realloc(ptr, n2 * sizeof(int));
printf("Addresses of new memory:\n");
for(i = 0; i < n2; ++i)
printf("%p\n", ptr + i);
free(ptr);
}
```

输出：
Enter size: 2
Addresses of previous memory:
26855472
26855476
Enter the new size: 4
Addresses of new memory:

## 8.6: 总结

内存分配很简单。它有两种内存分配类型：静态内存分配，它在编译期间或换句话说在程序执行之前分配内存；以及动态内存分配，它在程序执行期间分配内存或在程序执行期间分发内存，并且它使用四个不同的函数：malloc ()、calloc ()、free () 和 realloc ()。这两种方法各有优缺点，彼此不同。

# 第 9 章：在 C 中定义关键字

## 9.1: 定义作用域

如果您住在公寓楼里，只有一把钥匙是可能的。这把钥匙将让您进入您的公寓。此外，单元投资者可能有一个密钥代码，允许进入大楼内的所有公寓。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_156_0.png)

在 C 中，变量的处理方式与其他编程语言中的变量类似。在某个程序或函数内访问变量被称为其变量作用域。在 C 编程中，变量可能仅在某个函数内可访问（例如，您的家门钥匙），也可能对整个程序开放（例如，您的公寓钥匙）（共享访问密钥）。主函数声明和主函数声明。在 C 程序中，变量可以在三个位置之一声明

- 在所有函数之外，没有任何内容（包括 main）。此类变量称为全局变量。
- 在函数作用域内或在代码节内，局部变量用于描述此类变量。
- 在函数定义中，这由术语 formal parameter 表示。这类似于在函数体作用域内定义的指针。

程序中可以引用程序的区域是 C 编程语言中变量的范围。

示例：当我们在一个单元中创建一个局部对象时，它只有在该块中声明后才能被引用，并且不能在该块内嵌套的任何其他块中引用。块范围和文件作用域是两种标识符作用域。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_157_0.png)

在计算机编程中，上下文被定义为在程序中传递一个术语。换句话说，作用域是脚本中常量可供使用的区域。

有四种不同的作用域：

- 文件的作用域
- 块作用域
- 函数的作用域
- 原型的作用域

由于它们仅在该特定公寓中功能，我们可以将公寓代码比作编程语言中的操作数。函数的变量（键）仅对该函数唯一。术语 "全局变量" 指的是可在整个程序（公寓楼）中访问的因素（键）。

作用域是任何编程语言中变量可访问的区域。全局钥匙在公寓楼外无法使用，房间 237 的钥匙仅在公寓楼的范围内有效。让我们看看这是如何在 C 编程语言中实现的。

```
#include <stdio.h>
int global = 5;
void display()
{
    printf("%d\n", global);
}
int main()
{
    printf("Before changing within main: ");
    display();

    printf("After changing within main: ");
    global = 10;
    display();
}
```

输出：
在 main 中更改前：5
在 main 中更改后：10

## 9.2: 定义可见性

统计量的可访问性被描述为变量在某个代码片段或整个程序中是否可用。
系统中变量的可访问性决定了变量是否可见。常量在其上下文中可见，在其作用域之外隐藏。变量的显著性决定了整个程序中有多少部分可以访问它。视情况而定，您可以将常量的可访问性限制为



代码的某个特定部分、特定功能、特定源文件或C程序中的任何其他位置。

| 存储类 | 关键字 | 生命周期 | 可见性 | 初始值 |
|---|---|---|---|---|
| 自动 | auto | 函数块 | 局部 | 垃圾值 |
| 外部 | extern | 整个程序 | 全局 | 零 |
| 静态 | static | 整个程序 | 局部 | 零 |
| 寄存器 | register | 函数块 | 局部 | 垃圾值 |
| 可变 | mutable | 类 | 局部 | 垃圾值 |

变量的“可见性”和“作用域”这两个术语非常相似；然而，在C程序中，每个可能的变量（在作用域内）并不总是可见（可访问）。在这种情况下，让我们考虑两个同名变量，它们都在两个不同的作用域中声明：一个在作用域较大的框架中可用，但不可用，因为在较小作用域中声明的变量在获取代码各个内部块中断言的变量时具有更高优先级，另一个是不可用的程序，用以说明即使在代码块中声明了属性，它也不可见。

```c
#include <stdio.h> // has a header file
int main() // is a function that returns a value of type int.
{
    int scope = 10; // variable in the outer scope
    // This is the code contained inside the inner block of code.
    {
        float scope = 2.98; // and the inner scope
        printf("Inner block scope: %f\n", scope);
    }
    printf("Outer block scope: %d\n", scope);
    return 0;
}
```

## 9.3: 定义生存期

对象或函数的生存期以分配内存以存储它所需的时间和释放已分配内存所需的时间来衡量。Extent和作用域的规则影响函数和数据操作的方法，在基于C的应用程序设计中至关重要。

作用域的规则影响对象和数据的通信方式，在设计基于C的应用程序时很重要。本章探讨了负责控制这些属性的不同存储类型。重点在于作用域和Extent控制如何使编写模块化程序变得更容易，具体来说，如何使构建多文件应用程序变得更容易。

带有参数int a和int b的函数称为函数(int a, int b)。{int val2 = 5; int val3 = 5;}语句。在这种情况下，val2被视为超出作用域。语句。

> *变量a、b和Val在此不再相关*

## 9.4: 定义链接

C语言中使用“标识符”一词，但使用“名称”术语（这两者都是C++采用的用于形式化链接的内容）。一种称为链接的过程可用于使在多个上下文中甚至在同一作用域中多次声明的标识符，对应于几乎相同的产品或函数。

名称与其作用域之间的关系与其作用域相关联，但又是分开的。名称可见的翻译单元区域称为名称的作用域。如果名称具有广泛范围（在C中与文件相同，在C++中与全局命名空间作用域相同），则它在整个文件中可见。无论该名称是否被授予外部或内部链接，其作用域都将在翻译单元后结束。

![](img/04a7e7e9a7cd3773d5e1f6e6c4f42b93_161_0.png)

如果名称具有外部链接，则名称的实体可以从另一个翻译单元使用该名称的不同声明引用，也可以从同一翻译单元中的多个作用域使用单独的声明引用。如果名称被赋予内部链接，则这样的声明将代表一个独立实体，尽管它使用相同的名称，但如果名称被赋予内部链接，其实体可能由同一翻译单元内的不同声明引用。使用与任何其他内容都没有链接的名称意味着它不能从不同作用域的语句中引用，甚至不能从同一翻译单元内的声明中引用。过程的参数和局部变量是此类名称的两个示例。C（其中仅对象和函数，而非类型，被链接）与C++以及此简化摘要之间的具体细节存在差异。

在链接语言时，必须格外小心，因为各种语言以不同方式修饰其外部符号。在链接C++和C代码时，一种常见方法是使用extern "C"关键字。

## 9.5: 定义变量的块作用域

在计算机编程中，块是由左侧和右侧守卫分别包围的语句集合。C块是一个可能包含其他块的框架，块可以在此处嵌套。如果在块中定义变量，则它在块内及该组件的任何内部部分中可用，但在块本身之外不可用。

```c
#include <stdio.h> // is a header file
int main()
{
    int a = 10, b = 20;
    printf("a = %d, b = %d\n", a, b);
    {
        int b = 30;
        printf("a = %d, b = %d\n", a, b);
    }
}
```

变量a和b在第5行分别定义并初始化为值10和20。随后，形成一个嵌套块来打印变量的值。由于这是一个内部块，元素a和b可用。变量b在第9行开头定义并初始化为数量30。结果，外部变量'a'将增加一，使a=10+1=11。但是，下一行b++将内部变量b增加一，使b=30+1=31。printf函数用于显示这些数据。在程序后面，常量内部b在内部块完成后也将从内存分配中释放。结果，外部元素a和b的值在最后的printf命令中打印。

```c
#include <stdio.h>
int main()
{
    int my_num = 7;
    {
        // add 10 to my_num
        my_num = my_num + 10;
        // or my_num += 10 - more succinctly
        printf("my_num is %d\n", my_num);
    }
    return 0;
}
```

在C中，代码的一部分由花括号分隔。块开始和结束处的花括号分别表示代码中块的开始和完成。在整个外部块中，整数变量my_num初始化为值7。该变量由main()函数使用。有一个内部块试图将变量my_num的值增加10。

```c
int main()
{
    int my_num = 7;
    {
        int new_num = 10;
    }
    printf("new_num is %d\n", new_num); // this is line 9
    return 0;
}
```

该程序的main()函数有一个名为my_num的变量，位于外部块中。内部块还包含另一个变量new_num的初始化。这意味着外部块嵌套在更大的块内。

在外部块中，我们试图访问并输出来自内部块的new_num变量的值。变量的范围决定了程序中其他部分可以访问变量的部分。定义变量的情况决定了变量的作用域。

# 第 10 章：使用文件

在与文件交互时，必须指定文件类型的连接来完成工作。此声明是文件和应用程序相互通信所必需的。

## 10.1 打开和读取文本文件

我们使用之前讨论过的fopen()函数来创建或打开文件。不言而喻，第一步是最重要的。文件处理的第一步是创建或打开文件。创建文件后，在其整个生命周期内可以访问、更新或删除它。

打开文件的基本语法如下：

函数FILE *fopen(const char *filename, const char *mode)返回对文件的引用。对文件的此引用在文件和应用程序之间创建链接；它被称为文件指针变量。filename是文件的名称。mode是打开文档所使用的方法。

文件可以打开的几种方式如下：

- **Rb**: 用于以读取模式打开二进制文件。
- **Wb**: 用于以写入模式打开或创建二进制文件。
- **Ab**: 用于以追加模式访问二进制文件。
- **rb+**: 打开二进制文件时，可以同时以读取和写入模式进行操作。
- **wb+**: 打开二进制文件时，可以同时以读取和写入模式进行操作。
- **ab+**: 打开二进制文件时，可以同时以读取和写入模式进行操作。





考虑这样一种情形：文件 newprogram.txt 不存在于目录 E:\programs 中。第一个函数生成一个名为 newprogram.txt 的新文件，并以名为 'w' 的模式打开它进行编辑。第二个函数建立一个名为 newprogram.txt 的不同文档，并以 'w' 模式打开它进行写入。

写入模式使你能够在编辑模式下创建和更改（覆盖）文件的文本。我们将假设第二个代码文件 oldprogram.txt 例如已存在于目录 E:\programs 中。第二个代码以字节模式 'rb' 打开可执行程序以供读取，而第一个函数则正好相反。读取模式使你能够简单地从文件读取；它不允许你写入文件。

### 在 C 语言中向文本文件写入如下

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int num;
    FILE *fptr;
    fptr = fopen("C:\\program.txt", "w");
    if (fptr == NULL)
    {
        printf("Error!");
        exit(1);
    }
    printf("Enter num: ");
    scanf("%d", &num);
    fprintf(fptr, "%d", num);
    fclose(fptr);
    return 0;
}
```

### 在 C 语言中读取文本文件如下：

```c
#include <stdio.h>
#include <stdlib.h>
int main()
{
    int num;
    FILE *fptr;

    if ((fptr = fopen("C:\\program.txt", "r")) == NULL) {
        printf("Error! opening file");
        exit(1);
    }

    fscanf(fptr, "%d", &num);

    printf("Value of n=%d", num);
    fclose(fptr);
}
```

## 10.2 使用 for 循环读取文本文件：

要打开的应用程序所创建的文件必须与可执行文件位于同一目录中。首先，我们必须以任何可用模式打开文件。例如，如果你仅想读取文件，则应以 "r" 模式打开它。我们只能根据文件打开时选择的模式对文件执行特定操作。例如，如果你以 "r" 模式打开文件，则无法向文件写入，因为 "r" 模式是一种只读方法，仅允许读取文件。在读取操作期间，文件位置指示符所指向的结构会被读取并写入磁盘。读取结构后，指针会移动以指向序列中的下一个结构。在从文档读取时，我遇到了问题，然而，循环外的第一个打印输出已成功完成。但是，在 for 循环运行期间，从文件中没有读取任何内容。

- 在步骤 1 中创建变量和文件指针。
- 使用文件，进入步骤 2。
- 如果无法打开文件，则在步骤 3 中打印指示问题的通知。
- 使用循环，在步骤 4 中打印先前创建的文本文件的内容。
- 步骤 5 是保存并关闭文件。

## 10.3 写入文本文件

在讨论如何打开和关闭文件后，以下是文件中可能存在的三种流（字节序列）的列表：

- 输入
- 输出
- 输入/输出 (I/O)

使用文件中的输入/输出过程，你可以读取和写入文件中的数据。对文件中的字符进行操作的最简单方法是 getc() 和 putc()，它们用于读取和写入文件中的字符。文件中的数据集合使用 fscanf() 和 fprintf() 表达式进行读取和写入。

```c
#include <stdio.h>
#include <stdlib.h>
{
    int num;
    FILE *fptr;
    if (fptr == NULL)
    {
        printf("Error!");
        exit(1);
    }
    printf("Enter the following number: ");
    scanf("%d", &num);
    fprintf(fptr, "%d", num);
    fclose(fptr);
    return 0;
}
```

Program.txt 是一个包含用户选择的随机数结果的文本文件。

## 10.4 按缓冲区大小打开和读取文本文件

在 Program 代码中编程时，你可以从文件行读取二进制信息并将其放入整数或其他内存块中。主程序函数 read() 可用于完成此任务。该函数在大多数提供对控制系统文件系统访问的 C 实现中均可用，包括 C 编程语言。Read() 可以从具有与文件系统关联的设备驱动程序的 GNU/Linux 或 Windows 上的硬件设备（尤其是基于字符的设备）读取。

你必须先打开文件才能从中读取。此外，在处理文件夹后，你应该将其关闭以允许其他应用访问数据。你将使用的两个函数是 open() 和 close()。虽然本讲座的重点是 fread() 而不是基本文件处理过程，但快速概述这些例程可能有所帮助。Open() 访问文件以进行读取和写入，并返回来自打开文件的数据流引用。指定要创建的文件有两种情况：主参数（可能包含路径，也可能不包含）以及下一个是访问模式，可能是七种模式之一。此示例代码以读取方式打开文件，使用访问模式 "r" 来实现此目的。使用此参数时，文件必须已存在。

Close() 关闭文件并删除其持有的任何锁。此函数仅接受一个参数：由对 open() 的有效调用提供的指针。

```c
int main(int argc, const char* argv[])
{
    FILE *rm;
    char buf[201];
    printf("\r\nUdemy.com - Reading from Files in C\r\n");
    rm = fopen("ReadMe.txt", "r");
    if (rm != NULL) {
        fread(buf, 1, 200, rm);
        buf[(sizeof buf) - 1] = 0;
        printf("%s", buf);
        fclose(rm);
    }
    else
        printf("File Not Found.\r\n");
}
```

```c
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);
```

## 10.5 打开、读取和写入二进制文件

读取和写入二进制文件的数据使用 read() 和 write() 函数完成。与处理文本文件相比，二进制文件稍微难以处理，因为语法需要使用额外参数。read() 和 write() 函数需要四个参数才能正常工作。

以下是在 C 中访问二进制文件的基本语法：

fread() 函数从指定地址、大小、数据项数量和文件指针读取数据。

以下是在 C 中写入二进制文件的基本语法：

文件写入使用函数 write(数据地址, 数据大小, 数据项数量, 文件指针) 完成。有必要使用 write() 方法向二进制文件写入。函数需要以下两个参数：

- 将写入磁盘的数据的地址
- 将写入磁盘的数据量

## 10.6 删除和重命名文件

remove() 方法负责从存储中删除文件。例如，函数 remove("myfile.dat") 从内存中删除文件 myfile.dat。remove() 函数接受任意长度的 C 风格字符串作为参数。字符串类型变量不能用作参数；相反，你必须使用 .c_str() 函数将其转换为常规 C++ 字符串变量类型。

```c
#include <stdio.h> // for the remove() and rename() functions
```

```cpp
#include "apstring.cpp" // as a dependency.

int main(void)
{
    apstring fileToDelete;
    cout << "Enter the name of the file to be deleted:";
    getline(cin, fileToDelete);
    if (remove(fileToDelete.c_str()) != 0)
        cout << "Remove operation failed." << endl;
    else
        cout << fileToDelete << " has been deleted from the program." << endl;
    return 0;
}
```

rename() 方法接受文件夹名称和文件的新标题，第二个参数是文件的新标题。在以下示例中，函数 renames("myfile.dat," "newfile.dat") 将文件 myfile.dat 重命名为 newfile.dat。此外，rename() 方法以 C 方式接受字符串参数。

如果 newname 指示的文件已存在，则它会被销毁。如果新名称和旧名称不在同一目录中，则等同于转移文件。

### 重命名目录：

如果旧名称和新名称都是文件夹，则重命名目录。如果 newname 提供的目录存在且为空，则首先擦除新名称。调用进程必须对新名称和旧名称目录具有写入权限。重命名文件时，新名称不能以旧名称为其路径开头。例如，你不能将 /use 更改为 /use/foo/test 目录，因为旧



name (/use/foo) 是新名称的路径前缀，无法删除。

## 结论

C 是一种强大的通用编程语言，可用于各种任务。它可用于创建数据库、操作系统、编译器及其他类似应用程序等软件。C 编程是初学者学习编程的理想语言，因为它简单直接。

由于被誉为“所有编程语言之母”，C 编程语言已获得广泛流行。由于其灵活性，这种语言中的内存管理非常灵活多样。C 是系统级编程最合适的编程语言。

本书涵盖广泛的主题，从最基本的问题（如“什么是 C？”）开始，经过复杂的 C 工具（如指针、函数和文件处理）的使用，一直到最先进的主题（如面向对象编程）。因此，初学者和高级读者都将从中受益。

此外，通过复习书中每章和每部分提供的示例，人们可以评估自己对某个主题的理解。本书包含函数、数据类型和问题解决方法的摘要，以便更轻松地学习材料。

除此之外，本书分为两个部分：第一部分将教你 C 编程的基础知识，包括变量初始化、数据类型、条件语句、函数和指针；第二部分将教你高级 C 编程概念，如预处理器、内存操作、作用域定义和文件操作；最后一部分将教你如何编写在多台计算机上运行的 C 程序。文件处理在单独的模块中详细介绍，该模块教授如何使用 C 程序创建和更新存储在本地文件系统中的文件，以及如何从文件系统读取和删除文件。

第二部分将介绍文件管理的基础知识，例如创建、读取、删除和更新文件。内存操作的概念也将在第二部分中解释。它还包含一个单独的内存操作模块，讨论内存的重要性以及如何在 C 程序中使用和控制它。

这本关于 C 编程原理的书只是通往程序员才能发展之旅的开始。你能够解决所有提供的示例这一事实表明，你在与 C 编程语言结合使用的核心编程理念方面已经获得了大量的知识和能力。假设你正在学习更多关于编程的内容。在这种情况下，你即将开始对该主题进行深入研究，在其中你将提升软件开发能力并获得关于 C 编程语言的技术知识。

