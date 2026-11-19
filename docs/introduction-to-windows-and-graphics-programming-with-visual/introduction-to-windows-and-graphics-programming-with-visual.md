# Visual C++ Windows 和图形编程 入门指南 配套媒体包






## 前言

本书是第二版，最初源自一组用于向学习计算机图形学的工程专业学生介绍Microsoft Visual C++的编程示例。本书也被证明对希望在Windows环境下编写独立个人计算机程序的工程师和科学家很有用。书中采用的循序渐进的示例序列和教程式呈现方式，在教授Visual C++编程和计算机图形学基本理念方面已被证明特别有效。第二版延续了原始示例程序的精神，同时涵盖了Visual C++和Microsoft Foundation Classes（MFC）的许多特性。书中所有示例均已更新至撰写时的Visual C++当前版本（2013版）。我们还新增了两章，以介绍触摸屏编程。该书的呈现方式只需要中等水平的数学和编程基础，对于任何对Visual C++和MFC应用程序有浓厚兴趣的人来说，都应能提供有益的学习体验。

我们仅假设读者具备C/C++编程的基本知识。传统的“Hello World”程序作为起点。示例程序的序列从相对简单的编程开始，逐步过渡到数组和指针，再到面向对象概念，然后才进入“Windows世界”。每个示例程序都会被完整讨论，在早期章节中，每一行程序代码都会列出并编号，以便于讨论。如果你只接触过有限的C/C++，应该能够跟上内容，但随身备一本入门编程书籍以复习语法和语言细节会很有帮助。

本书的重点是使用Visual C++进行编程，以开发包含Windows图形界面、图形组件和触摸屏的计算机程序。我们力求以适当的细节程度涵盖这些主题。我们强调通过概念和程序代码的呈现来完成编程任务。我们还试图避免计算机编程教材中通常存在的计算机语言详细讨论。通过这种平衡，我们能够快速从字母数字世界进入Windows环境，再过渡到触摸屏编程。Microsoft Foundation Classes以及MFC包含的编程工具是呈现内容的重要组成部分。这为Windows编程和触摸屏操作提供了一种应易于理解的方法。并且随着你的编程技能提高，该方法可以扩展到包括平板电脑在内的广泛应用。

第1–3章通过介绍Visual C++组织结构并回顾C++编程（包括数组、指针、数据结构和类）来开启这段旅程。这些后续主题构成了C++和Windows编程核心的面向对象概念基础。第4–7章将重点转移到使用MFC应用程序进行Windows编程。我们探讨了文档/视图架构、鼠标绘图、文件存储和图纸打印。采用循序渐进的方式来描述用户界面编程，包括菜单项、工具栏按钮、对话框窗口、滚动等。第8和9章发展面向对象编程，以在MFC应用程序中介绍二维对象和图表的自定义类。介绍了包括机器人仿真在内的动画示例。还描述和演示了彩色等值线绘图策略。第10和11章是关于触摸屏界面的新章节，介绍了MFC中可用的基本手势和触摸输入功能。包含了绘图、动画、图表和平板电脑友好型示例。

当你完成对本书及其示例程序集的学习后，你应该已具备充分条件，继续自行探索Visual C++的广泛功能。示例程序的选择旨在涵盖Windows编程中许多常见任务，你应该会发现它们对各种应用都很有用。随书附带的程序文件可作为模板供你根据自己的目的进行调整，而处理二维对象、图表和触摸屏编程的各种类和函数可以直接用于你自己的程序中。

编写关于现代计算环境的书籍很像射击移动目标，因为趋势变化迅速。然而，考虑到这些动态，Visual C++和MFC编程环境已表现出显著的稳定性。我们的入门级程序在许多版本的Visual C++中均可运行，随着新版本的推出，只需进行适度修改。可以肯定的是，Visual C++和MFC应用程序的基本编程概念现已确立，并随着Visual C++的发展而延续。第二版为Visual C++ 2013版提供了完全更新的项目。基于十多年的经验，我们预计这次完整更新在未来几年内仍将有用。新增的触摸屏章节对于包含这一如今熟悉界面的程序来说，应该尤其重要。

书中所有项目均包含在其“随书媒体包”中，可在世界科学网站上获取。访问媒体包和下载项目的说明在附录中有描述。我们预计媒体包中提供的示例程序将具有向上兼容性，读者能够轻松适应环境中的适度变化。如果新版本的Visual C++确实需要对示例项目进行调整，我们打算提供该信息，并在必要时提供访问更新版本项目的途径。有关更新的信息可在世界科学网站上找到，或通过电子邮件联系作者mayne@buffalo.edu获取。

## 致谢

我要感谢布法罗的学生们在教材开发期间使用我的教学材料所表现出的耐心和宝贵意见。机械与航空航天系同事提供的融洽氛围和支持


工程领域也受到了高度赞赏。本书的初稿是在意大利热那亚大学（University of Genoa）的机械工程系（Dipartimento di Ingegneria Meccanica）访问期间开始撰写的。我要感谢雷纳尔多·米歇利尼教授（Professor Rinaldo Michelini）在那里的热情款待。我也要感谢柴建中教授（Professor Jianzhong Cha）和加里·申教授（Professor Gary Shen）在北京交通大学、华中科技大学以及根特大学（KU Leuven）的 Group T 组织关于此材料的短期课程方面提供的帮助。这些经验对本新版的开发非常有帮助。最后，我很高兴感谢我的妻子罗斯玛丽（Rosemary），她在整个项目中给予的耐心与陪伴。

罗杰·梅恩
纽约州布法罗
2015年1月





## 第 1 章

### 基本概念

微软的 Visual Studio 在一个综合开发环境中为 Windows 和 Web 编程提供了一整套工具。Visual C++ 是 Visual Studio 的组件语言之一，连同 Visual Basic、Visual C# 和 Visual F#。它是 Visual Studio 语言中最标准的一种，与 ISO/ANSI C++ 标准基本兼容，但不完全兼容。Visual C++ 中包含的 C++ 语言能够生成快速高效的程序，这些程序常用于科学、工程和计算机图形学应用。这些应用通常涉及重复计算、迭代计算、大量数据排序和图形操作，C++ 都能很好地处理。目前以及在可预见的未来，C++ 都是科学和工程应用中最通用最有用的编程语言，涵盖从交互式图形和自动化设计到数值模拟的各个领域。

本书专注于使用 Visual C++ 和 Microsoft Foundation Classes 开发 Windows 程序——即，运行在使用 Windows 操作系统的个人计算机上的程序。本书以许多技术背景的人都能理解的水平介绍 Windows 编程。通过本书的十一章和一系列扩展示例，你可以学会如何编写自己的程序，结合 Windows 的便利性和图形功能以及 C++ 编程的实用性。你应该能够充分准备，为工程或科学应用开发程序，或进入计算机图形学编程的更高级主题。

随书附带的媒体包可从出版社的网页获取，具体操作请参见附录中的说明。媒体包包含书中所有示例项目的完整项目文件，以及一系列选定的可执行文件，用以说明本书内容的范围。项目文件在每一章中都会用到，并提供编译和构建项目所需的所有编程代码。每个项目的代码在文本中都有详细讨论。示例项目为掌握 Visual C++ 以及编写包含图形和触摸屏功能的有意义的程序奠定了基础。媒体包中提供的选定可执行文件按章节组织，可以直接运行，无论你的计算机上是否安装了 Visual C++。它们展示了随着章节推进而逐步进行的进展。

在更详细地讨论媒体包中的示例项目之前，下面的各节将介绍 Visual C++，并对在 Visual C++ 环境中进行编程做初步介绍。有兴趣快速入门的读者可以翻到第 1.7 节，其中对媒体包有更详尽的描述。

### 1.1 背景

在 Microsoft Visual Studio 中，Visual C++ 模块使 Windows 编程的管理成为一项便捷的任务。它在一个包中提供了组织结构，以及编辑、编译、链接和调试功能。当然，库函数、Microsoft Foundation Classes (MFC) 和广泛的资源也是包的一部分。这些使得应用程序员能够在不完全掌握 Windows 操作系统背后计算机科学的情况下，开发出具有完整 Windows 功能的大型程序。Visual C++ 提供的组织功能和可用编程工具，使其成为众多工程应用程序（例如计算机辅助设计软件包）的首选环境。

与过去几年计算机世界的动态变化相比，Visual C++ 和 MFC 应用程序提供的编程环境表现出了显著的稳定性。此处包含的许多示例程序最初是使用 Visual C++ 5.0 版本开发的。无需更改，它们即可在 Visual C++ 6.0 中编译和执行，并且在较新版本的 Visual C++ 中只需进行微小调整即可继续运行。Visual C++ 和 MFC 应用程序的基本编程概念已经确立，并且随着 Visual C++ 多年来的演进而延续至今。考虑到这一历史和演进过程，在此介绍的基本概念和编程策略将继续具有价值，因为 Visual C++ 将在未来继续发展。

本章介绍性材料的目的是让你初步熟悉 Visual C++ 环境，并开始用于简单的编程任务。我们假设读者之前有一些 C/C++ 编程经验——无论是通过编程课程还是自学。在本介绍和全书中，你会发现我们的重点是介绍完成编程任务的概念和策略。这里的意图不是提供大多数计算机编程书籍中存在的完整语言细节。虽然我们偶尔会涉及编程语言和语法的讨论，但我们的重点是使用 Visual C++ 开发包含基本图形和 Windows 功能的计算机程序。我们希望以适当的细节程度朝那个方向前进。也就是说，有足够的细节来学习和理解手头的编程任务，但不会有太多细节让我们陷入编程琐事中。如果你只有中等水平的 C/C++ 背景，在跟随我们的示例进行时，随手备一本标准的 C/C++ 教材可能会有所帮助。Visual C++ 中易于获取的出色“帮助”工具也将协助你处理此处未包含的任何细节。

本章介绍 Visual C++ 的基础知识，同时对 C/C++ 编程进行回顾。本章分为一组小节，从最简单的“Hello World”程序开始，让你熟悉 Visual C++ 编程环境。然后，我们介绍一系列程序，使用：“while”循环和“for”循环用于程序控制，函数用于重复操作，以及键盘输入用于用户交互。本章的最后一节包含几个简单计算的编程示例，特别是说明控制计算过程所需的基本用户交互。完成本章后，你应该准备好进入第 2 章和第 3 章，其中将讨论数组、指针和面向对象编程。我们最初使用简单的控制台格式及其字母数字模式进行编程。然后，从第 4 章开始，我们将转向使用 MFC 应用程序进行 Windows 编程和图形处理。

### 1.2 开始使用 Visual C++

本书中使用的程序和示例文件（包含在随附的媒体包中）是使用 Visual Studio（版本 2013）专业版的完整安装在 Windows 8.1 上开发的。Visual C++ 在 Visual Studio 环境中运行，但不是唯一可用的语言。使用 Visual C++ 进行程序开发在 Microsoft 的集成开发环境 (IDE) 中进行，它包含许多本书范围之外的选项和可能性（事实上，远远超出本书的范围）。我们将专注于那组可能性，使我们能够快速开始使用 Visual C++ 和 MFC 应用程序来编写 Windows 程序并在个人计算机中使用计算机图形。

我们先来看图 1.1，它显示了从 PC 桌面单击 Visual Studio 图标运行时看到的典型屏幕。当然，我们这里假设你已成功安装 Visual Studio（包含 Visual C++），并在桌面上创建了快捷方式。在开始任何程序开发之前，将出现这个基本的 Visual Studio 屏幕。一旦你通过单击其“X”关闭 Visual Studio“开始页”，屏幕就会呈现这种形式。“开始页”是一个非常有用的组织工具，随着你积累一些 Visual C++ 经验，你会轻松掌握它。如图 1.1 所示，Visual Studio 包含日常程序常见的菜单栏和工具栏结构，这些程序每天运行于


![](img/38091df2d0fa8b61e4b8117934be7c84_19_0.png)

图 1.1 Visual Studio 的开屏界面

在您的 PC 上。如果您的屏幕最初与图 1.1 所示不完全一致，单击文件选项卡、图钉和“X”几次即可将其设置为这种形式。如果在排列窗口时迷失了方向，单击菜单项 Window，然后在下拉菜单列表中单击 Reset Window Layout (Window > Reset Window Layout)，即可返回默认布局。

Visual Studio 的基本屏幕布局包含三个用于编写和编译程序的窗口。右上角最大的窗口是编辑窗口，用于显示您可能正在编写和编辑代码的活动文本文件（如果有多个文件处于活动状态，则会出现选项卡，以便在文件之间方便地切换）。图 1.1 左侧的窗口是工作区域，允许您显示和控制当前活动编程项目的整体布局。在不同时间，该空间可能被解决方案资源管理器、类视图窗口、属性窗口等占用。此空间根据需要分为两个或多个窗口，其内容可由其下方的选项卡、菜单栏 View 项下的条目、工具栏上的按钮，以及各个窗口中找到的图钉和“X”进行控制。工作区域可通过将鼠标光标移到窗口右侧边缘来按需调整大小。当调整大小图标替换鼠标光标时，单击并拖动窗口边缘以调整其大小。

在图 1.1 中，屏幕底部的窗口是“输出”窗口，Visual Studio 通过该窗口与您通信。编译和链接的结果将显示在那里——当然，包括编译错误和警告。如有需要，可通过在“输出自”文本框中输入内容来显示其他输出信息。如图 1.2 所示，各个窗口都可以从屏幕左侧和底部边缘的位置“取消停靠”。只需单击并拖动窗口上边缘的标题栏即可。如有需要，窗口也可以重新停靠到显示器的其他边缘。另外，如果您想查看另一个窗口，工具箱窗口可以显示在屏幕右侧。只需单击菜单项 View

![](img/38091df2d0fa8b61e4b8117934be7c84_20_0.png)

图 1.2 工作区和输出窗口的取消停靠窗口

然后在下拉菜单列表中选择 Toolbox (View > Toolbox)，或单击相应的工具栏按钮（可能需要将其添加到工具栏中——请查找右侧的“添加”箭头）。最后，通过单击 View > Full Screen 可以以全屏模式查看编辑窗口。全屏显示在编辑复杂程序或多个文件时特别有帮助。完成全屏编辑后，再次单击 View > Full Screen 作为“切换”开关，即可返回常规窗口布局。

由此可见，安排和管理开发环境有很多可能性。当您开始编写和编辑 Visual C++ 程序时，会找到最适合您的布局。当然，请记住，如果需要，菜单栏项“Window”下的命令“Reset Window Layout”将使您返回默认配置。

### 1.3 第一个程序

编写“Hello World”程序作为使用新编程环境的第一步，已成为既定传统。此类程序的目的是介绍该环境，并让您生成第一个可执行程序。当然，我们将遵循这一传统，用 Visual C++ 对编程“世界”进行自己的介绍。此程序是最直接的，只需要以下几行代码：

```
/*Hello World Example
Writes "Hello World" to the screen*/
#include <stdio.h>
void main (void)
{
printf ("Hello World");
}
```

上述语句使用非常直白的 C/C++ 语言。程序以两行解释性的“注释”行开始，从注释标识 /* 开始，以 */ 结束。程序本身基于 C 编程中常用的标准屏幕输出函数“printf”。printf 函数位于标准输入/输出库中，该库通过第三行的语句 #include <stdio.h> 添加到此程序中。典型 C 或 C++ 程序中预期的函数“main”被声明为没有输入参数（由右侧的“(void)”指示），也没有返回值（由左侧的“void”指示）。在随后的行中，花括号包含 main( ) 的代码，其中有一条调用 printf 函数的语句。在 printf 参数中，初始控制命令 \n 会换行，在打印“Hello World!”之前产生一个空行。另外两个 \n 命令在打印文本后换行，然后当光标推进到第二个新行时产生一个空行。

如果您更熟悉使用 C++ iostream 进行输入和输出，下面的代码会附加相应的 C++ 函数和命名空间。该代码在使用 Visual C++ 编译和链接后，也会生成一个可执行的“Hello World”程序。

```
/* Hello World Example - Uses the "iostream" operators
Writes "Hello World" to the screen*/
#include <iostream>
using namespace std;
void main(void)
{
cout << "\nHello World !\n\n";
}
```

我们将使用上面显示的程序代码，利用 Visual C++ 和开发环境创建一个可运行的“Hello World”程序。我们首先执行 Visual Studio。Visual Studio 启动并关闭其“开始”页面后，您应该会看到图 1.1 的屏幕。从初始屏幕开始，我们需要创建一个项目来包含程序及其关联文件。然后在项目中创建程序文件。我们将通过单击 File 来启动此过程，以生成图 1.3 所示的下拉菜单列表。然后单击 New，再单击 Project (File > New > Project) 以弹出图 1.4 的“新建项目”窗口（单击左侧的工具栏按钮可提供打开“新建项目”窗口的快捷方式）。

![](img/38091df2d0fa8b61e4b8117934be7c84_23_0.png)

图 1.3 在“文件”下选择“新建”以开始新项目

![](img/38091df2d0fa8b61e4b8117934be7c84_24_0.png)

图 1.4 在“新建项目”窗口中，选择空 C++ 项目

在 Visual Studio 的标准安装中，除了 Visual C++ 之外，您还可以在“项目类型”下看到其他可用选项。无论如何，单击并高亮显示 Visual C++ Projects 选项。然后浏览窗口右侧的可用项目模板。我们需要一个空模板，因此应选择如图 1.4 所示的 C++ Empty Project 图标。此时，单击“新建项目”窗口中的 OK 按钮，将使您返回带有 HelloProject 的开发环境。顺便说一句，“新建项目”窗口显示一些其他选项，包括一个用于创建单独“解决方案目录”的复选框。对于我们使用 Visual C++ 的入门程序，您希望保持此复选框未选中，因为我们的单项目程序不需要这个额外的目录级别。

由于已选择空项目，现在必须创建一个文件来包含程序代码。单击 Project > Add New Item 以显示图 1.5 所示的“添加新项”窗口。在此窗口中，在“模板”窗口中选择 C++ File 图标，并在下方的 Name 框中输入文件名（我们已输入“Hello”）。文件将自动放置在 Location 框中指示的文件夹中，通常您希望该文件夹为项目文件夹。在此示例中，图 1.5 中可以看到文件夹 HelloProject。现在，单击“添加新项”窗口底部的 Add 按钮将创建文件，并返回如图 1.6 所示的 HelloProject 开发环境。




![](img/38091df2d0fa8b61e4b8117934be7c84_25_0.png)

图 1.5 HelloProject 的“添加新项”窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_25_1.png)

图 1.6 在 Hello.cpp 中输入代码后的 HelloProject

此时，Hello.cpp 文件出现在“编辑”窗口中，准备输入代码。左侧的“解决方案资源管理器”窗口现在显示 Hello.cpp 作为 HelloProject 中的源文件存在。为继续本示例，我们已将“Hello World”代码输入到“编辑”窗口中。您可以输入上面所示的任一程序形式（我们使用的是 printf 形式）。请注意，开发环境会对输入的文本进行颜色编码以便轻松识别，指示注释文本（绿色）、编译器要识别的保留字（蓝色）和其他编程条目（黑色）。

将程序输入到 HelloProject 的 Hello.cpp 文件后，是时候“生成”项目了。单击菜单栏上的“生成”。下拉菜单中的第一个条目是“生成解决方案”。单击“生成” > “生成解决方案”将编译自上次生成以来更改的所有项目文件，然后执行编译文件和相应库的所有链接，以便构建可执行文件并准备执行。此“生成” > “生成解决方案”命令提供了程序开发期间通常要执行的典型编译/链接操作。功能键 F7 可快速访问此命令。

“生成”菜单栏项目下拉菜单列表中的下一个选项是“重新生成解决方案”。单击“生成” > “重新生成解决方案”将删除项目文件夹中的先前中间文件和输出文件，重新编译所有源文件（无论是否有更改），然后链接生成的文件。如果您在计算机之间移动了项目，或者希望完全更新目标文件和链接，可能需要遵循此重新生成过程。单击“生成” > “清理解决方案”将删除先前生成的中间文件和输出文件。在准备在计算机之间移动或与他人共享的项目文件时，这可能很有帮助。

在下拉菜单中的“生成解决方案”选项之后，将出现使用当前项目名称（在此例中为“HelloProject”）的“生成项目”选项。对于仅包含一个项目的解决方案（我们将考虑的情况），“生成解决方案”选项和“生成项目”选项是等效的。在下拉菜单的下一项中，“批量生成...”条目允许进行多个生成（现在您无需担心此事）。下拉菜单中的“配置管理器”项允许在生成项目时从“调试”模式切换到“发布”模式。发布模式旨在生成完成且可移植的可执行文件（稍后部分将详细介绍）。下拉菜单列表底部的“编译”条目允许在不进行完整生成的情况下执行文件编译。此操作会编译一个文件，揭示任何编码或输入错误，但不会与库或其他编译文件进行链接。编译选项提供了一种快速检查语法错误的方法，例如。

在我们为 HelloProject 选择“生成” > “生成解决方案”进行测试后，从开发环境中得到了图 1.7 所示的结果。“输出”窗口显示一个编译错误（在此例中，打印函数输入了“Printf”而不是“printf”）。通过双击“输出”窗口（或“任务列表”）中的错误列表，实际错误行将在“编辑”窗口中指示，如图 1.7 所示。将“Printf”更改为“printf”后，HelloProject 生成成功并创建可执行文件。该

![](img/38091df2d0fa8b61e4b8117934be7c84_27_0.png)

图 1.7 HelloProject 中编译器错误的显示

可执行文件可以通过单击工具栏上“本地调试器”框左侧的小箭头从开发环境中运行（可以在图 1.7 中看到）。如果您在 HelloProject 执行时非常仔细地观察，您将看到图 1.8 所示的显示。将出现一个窗口，其标题栏包含 HelloProject.exe，并显示行“Hello World!”，其前有一个空行，后有一个空行。但是，您确实需要仔细观察，因为我们尚未提供停止窗口并使其保持在屏幕上的方法。显示窗口并显示“Hello World!”后，程序通过关闭窗口并返回开发环境来简单结束。我们将在第 1.5 节中学习如何使窗口保持在屏幕上。此时，您可以通过关闭右上角的 X 来退出开发环境的窗口。您最新编程工作的文件会自动保存，如果有任何疑问，系统会询问您是否保存更新的项目文件。

![](img/38091df2d0fa8b61e4b8117934be7c84_28_0.png)

图 1.8 仔细观察以查看 HelloProject 的此结果

当然，您已经注意到 HelloProject 以旧式“DOS”格式在简化窗口中运行。此窗口是“控制台应用程序”的标准格式，也是我们开始创建 HelloProject 时所选项目结构的默认外观。在我们探索 Visual C++ 编程世界的过程中，在第 1、2 和 3 章的介绍性讨论中，我们将使用此控制台窗口格式。我们将在此格式中讨论编程概念和面向对象编程。当我们在第 4 章开始图形编程时，您将看到通常期望的在个人计算机上运行的程序的传统 Windows 格式。

### 1.4 探索项目文件夹

此时，如果您已成功遵循上述步骤，则已创建带有可执行文件 HelloProject.exe 的 HelloProject。您的所有工作都位于硬盘上的文件夹 C:\HelloProject 中。关闭 Visual C++ 开发环境，并通过“文件资源管理器”查看 C:\HelloProject 的内容。图 1.9 的顶部显示 C:\HelloProject，通过单击“查看” > “内容”选择了“内容”选项。您通过输入自己的文本直接创建的唯一文件是 Hello.cpp。此文件夹中的所有其他文件均由 Visual C++ 自动创建。此外，在编译和链接过程中，Visual C++ 还创建了名为“Debug”的文件夹及其包含的文件。文件 HelloProject.sln 是“解决方案文件”，它存储了关于您最近在 HelloProject 上工作的所有信息，供开发环境使用。在“文件资源管理器”中单击 HelloProject.sln 将启动开发环境并加载 HelloProject，以便您可以继续处理它。此外，如果您正在开发环境中工作并单击“文件” > “打开解决方案”，您可以通过它们的 .sln 文件访问以前工作的文件夹。最近使用 Visual C++ 编辑过的项目也可以通过 Visual C++ 开始页或在开发环境中单击“文件” > “最近的项目”来访问。

![](img/38091df2d0fa8b61e4b8117934be7c84_30_0.png)

![](img/38091df2d0fa8b61e4b8117934be7c84_30_1.png)

图 1.9 HelloProject 和 Debug 文件夹

在图 1.9 底部显示的文件夹 C:\HelloProject\Debug 中，HelloProject.exe 文件是 HelloProject 的可执行文件。它是编译和链接后您编程工作的最终结果。如果您在“文件资源管理器”中双击它，它将执行。但是，再次，请仔细观察。我们仍然没有提供任何代码来在程序执行后保持程序窗口在屏幕上。它将在屏幕上闪烁一下，然后在写入“Hello World!”后立即消失，因为它已完成执行。

对于 Visual C++ 项目，Debug 文件夹是可丢弃的。如果您完全删除项目的 Debug 文件夹，整个项目仍在项目文件夹的其余文件中描述。在这种情况下，HelloProject 文件夹本身包含完整的项目信息。当您通过单击 HelloProject.sln 文件将项目打开到开发环境中，然后单击“生成” > “生成解决方案”或“生成” > “重新生成解决方案”时，Visual C++ 将执行编译和链接，并将重新创建 Debug 文件夹以及可执行文件 HelloProject.exe。Debug 文件夹可能变得非常大。在 Visual C++ 编程会话期间，使其可用很有用，因为它包含的文件加快了编译和链接。但是，就工作的存储空间和可移植性（例如，用于存储在闪存盘上）而言，排除 Debug 文件夹来处理项目文件夹要容易得多。当您再次需要它或在将项目转移到不同计算机后，Visual C++ 将重新生成它。

除了 Visual C++ 创建的 .sln 和 .exe 文件外，还会创建几种其他文件类型。幸运的是，您可以编写许多非常有趣的程序，而永远不需要了解这些其他文件的详细信息。但是，仅举几种文件类型的例子，.vcxproj 文件包含特定于项目的信息，例如项目源文件的位置以及如何生成项目。这些文件现在采用 XML 格式。在早期版本的 Visual C++ 中，使用了扩展名 .vcproj。.suo 文件描述了解决方案所使用的开发环境的配置，例如窗口布局。当您重新进入项目的开发环境时，它将基本上与您上次离开项目时相同。.sdf 文件通常是“隐藏”文件，只有在显示隐藏文件时才会出现在项目文件夹中。.sdf 文件


包含程序详细信息，包括 Class View 使用的信息。如图 1.9 所示，该文件可能非常大，并可能使文件传输变得不便。需要注意的是，如果有必要，可以删除 .sdf 文件。Visual C++ 将在需要时自动重新生成它。.idl 文件专门保留链接信息。.vcxproj.filters 文件包含解决方案及添加到解决方案中的文件的文件管理信息。

除了 .exe 文件外，Debug 文件夹中的其他文件还包括编译过程生成的 .obj 文件和用于链接信息的 .ilk 文件。日志文件记录了编译和链接过程，而 .pdb 文件包含程序调试工具使用的信息。

### 1.5 修改 HelloProject

现在让我们回到 HelloProject 并对其进行修复，以便其显示在执行后仍保留在屏幕上。通过在 C:\HelloProject 文件夹中找到文件 HelloProject.sln 然后双击它来返回 HelloProject。Visual C++ 启动后，您应该看到与离开时一模一样的 HelloProject。工作区是您可以一目了然地查看项目结构的区域。通过单击工作区底部的“解决方案资源管理器”选项卡，或从菜单栏单击 视图 > 解决方案资源管理器 来显示解决方案资源管理器。解决方案资源管理器窗口显示已创建的各种文件，您可能希望查看或编辑这些文件（参见图 1.10）。在这个简单的项目中，只能看到我们作为源文件创建的 Hello.cpp 文件。如果双击文件名，它将在编辑窗口中显示，光标将出现在文件中，准备好进行文本编辑。如果您现在单击“类视图”选项卡或从菜单栏单击 视图 > 类视图，则可以显示类视图窗口并查看与项目关联的类、函数和变量（图 1.10 右侧）。在这个简单的项目中，当您单击 HelloProject 的展开图标 (>) 时，“全局函数和变量”将出现。单击“全局函数和变量”后，函数“main”将显示在分割栏下方。双击分割栏下方的“main”

![](img/38091df2d0fa8b61e4b8117934be7c84_33_0.png)

图 1.10 解决方案资源管理器和类视图的工作区窗口

分割栏，光标将移动到文件 Hello.cpp 中的 main() 并显示代码。随着项目和程序变得更加复杂并包含许多函数和类，此功能非常有用。

现在让我们修复 HelloProject，使其可以作为独立可执行文件轻松运行。我们将通过安排“Hello World!”保留在屏幕上，直到您准备好终止程序来实现这一点。以下代码行（printf 形式）将提供该功能：

```
/* Hello World Example - Writes "Hello World" to the screen
And waits for a keystroke to terminate*/
#include <stdio.h>
#include <conio.h>
void main (void)
{
printf ("\n\nHello World!\n\n");
printf ("\n\n\nFinished reading? Strike any key...\n");
_getch();
}
```

与第 1.3 节中的原始程序相比，只做了三处更改。添加了一行以包含 conio.h 头文件，该头文件提供了许多控制台输入/输出函数，包括 _getch()。还添加了一行，该行使用 printf 函数跳过几行，然后输出文本“Finished reading? Strike any key...”。最后添加的新行仅包含 Visual C++ 函数“_getch()”。这个“获取字符”函数等待单个按键输入。如这里所用，包含 _getch() 函数的行是程序中的最后一条指令，程序在接收到按键后将简单终止。使用编辑窗口将代码修改为这种形式并生成修改后的项目。

如果您一直在使用 C++ iostream 形式，以下代码包括“Finished reading, strike any key”提示以及使用 _getch() 等待按键：

```
/* Hello World Example - Uses the "iostream" operators
Writes "Hello World" to the screen
And waits for a keystroke to terminate*/
#include <iostream>
using namespace std;
#include <conio.h>
void main(void)
{
cout << "\nHello World ! \n\n";
cout << "\n\n\nFinished reading? Strike any key...\n";
_getch();
}
```

在 Visual C++ 开发环境中执行修改后的 HelloProject 时，您应该看到显示“Hello World！”以及按任意键的语句。按键将终止修改后的 HelloProject。图 1.11 显示修改后的 HelloProject 在开发环境中运行并等待最终按键。

![](img/38091df2d0fa8b61e4b8117934be7c84_35_0.png)

图 1.11 Visual C++ 中运行的修改后的 HelloProject

当您对程序满意时，退出 Visual C++，我们现在来看看如何独立运行可执行文件。使用文件资源管理器打开 C:\HelloProject\Debug 文件夹。双击 HelloProject.exe 以执行程序。程序执行将打开一个“HelloProject”窗口，写入“Hello World!”，并显示读取完成提示。然后它等待按键。按下按键后，HelloProject 可执行文件将终止，窗口将关闭。除了从其自身文件夹执行外，HelloProject.exe 文件还可以像 Windows 中的任何其他可执行程序一样使用。例如，如果您右键单击该文件，将出现一个提供多个选项的弹出窗口。如果单击“创建快捷方式”菜单项，则 Debug 文件夹中将出现 HelloProject.exe 的快捷方式。现在，您可以从文件夹中单击并拖动此快捷方式到桌面并将其放置在那里，它将带有默认图标出现。然后可以通过单击名称本身将其高亮显示，然后再次单击来编辑标题名称。您可以随意编辑它，也许只需将其命名为“HelloWorld!”。图标也可以通过右键单击它，然后在出现的弹出窗口中单击 **属性** 来编辑。查找“更改图标”。完成后，双击桌面图标将执行该程序。

图 1.12 显示了桌面左下角，其中包含我们为“Hello World!”选择的桌面图标（由地球仪和屏幕组成，位于文件资源管理器图标旁边）。还显示了正在执行的 HelloProject 窗口，正在等待其最终按键。请注意，以这种方式执行程序会产生简单的窗口标题“Hello World!”（图标标签或快捷方式的编辑名称），图 1.11 中窗口标题显示的详细文件夹信息不再出现。在 Windows 8.1 中，返回文件资源管理器中的 Debug 文件夹并右键单击 HelloProject.exe 还允许选择“固定到开始”选项。单击“固定到开始”后，可执行文件的快捷方式将放置在 Windows 8.1 开始屏幕上，在那里它成为一个磁贴，并可以像任何 Windows“应用”一样直接执行。

![](img/38091df2d0fa8b61e4b8117934be7c84_36_0.png)

图 1.12 带有“Hello World!”图标和等待最终按键的 HelloWorld! 窗口的桌面部分

### 1.6 创建“发布”版本

如前面创建和讨论的 HelloProject 可执行文件，是由 Visual C++ 在“调试”配置下编译和链接的，这是“配置管理器”的默认设置。这意味着，构建项目时生成的可执行程序已准备好与 Visual C++ 包含的调试支持一起运行。此调试支持在查找程序执行过程中的错误方面非常有帮助（Visual C++“帮助”提供了有关开发环境调试功能的大量信息，请查找“在 Visual Studio 中调试”和“MFC 调试技术”）。Visual C++ 会自动选择调试配置以使这些工具可用。但是，在调试配置下构建创建的可执行文件有一个缺点，即它通常比必要的大，并且对于您的 PC 来说加载和执行起来有些笨拙且低效。取决于您的程序的复杂程度，调试可执行文件可能无法在不包含 Visual C++ 安装中所有库文件的 PC 上执行。

您程序的发布版本将更加紧凑，并且可以在未安装 Visual C++ 的 PC 上更可靠地运行。要设置“发布”配置，请单击 生成 > 配置管理器，然后使用生成的窗口（图 1.13）为解决方案和项目都选择“发布”配置而不是“调试”配置（请记住，一般来说，一个解决方案可以包含多个项目）。在“发布”配置下，构建或重新生成 HelloProject 将创建一个“发布”文件夹，其中包含发布形式的“HelloProject.exe”文件。当然，此版本的 HelloProject.exe 可以直接从文件夹 C:\HelloProject\Release 执行。它还可以像以前一样放置在桌面上，并可以更轻松地传输到其他 PC（为了获得最佳可移植性，请查找项目属性下的静态库的使用）。发布文件夹就像调试文件夹一样是可删除的。您可以删除发布文件夹（连同 HelloProject.exe）。当在“发布”配置下执行 HelloProject 的构建或重新生成时，Visual C++ 将自动重新构建发布文件夹，包括可执行文件。




![](img/38091df2d0fa8b61e4b8117934be7c84_38_0.png)

图 1.13 将活动项目配置设置为“Release”

### 1.7 探索“媒体包”和示例程序

前面各节中描述的 HelloProject 旨在引导你初步体验使用 Visual C++ 进行编程，并帮助你熟悉开发环境。在接下来的一系列简单项目中，我们扩展“Hello World”思路，回顾几种基本的 C/C++ 编程概念。在接下来的章节中，我们将考虑简单示例来说明：(1) 使用 while 循环执行重复操作，(2) 在程序中定义和使用函数，以及 (3) 处理键盘输入。然而，我们没有要求你在每个步骤都编写自己的代码，而是在本书的配套媒体包中提供了一整套示例文件供你使用，该媒体包可从 World Scientific 网站下载。配套媒体包的下载说明在附录中有详细介绍。

贯穿本书，在讨论的每个阶段，我们都将使用媒体包中包含的一系列示例程序，朝着我们的编程目标不断推进。提供示例文件可让你无需为研究示例而逐个敲击每个按键。当然，我们将解释理解示例所需的所有细节，并将在必要时逐行讨论代码。

下载配套媒体包并复习附录中的讨论后，我们建议在学习和讲解教程章节时，随时准备好示例项目的“工作副本”。这应与你更永久的示例项目副本分开，后者应视为“主副本”，以便在需要时随时用于恢复。通常，下载和解压后的示例项目文件将以“只读”形式存在。在使用项目文件夹之前，你需要移除只读属性。例如，要移除第 1 章示例项目的只读属性，请在 Microsoft 文件资源管理器中右键单击 Chap1 文件夹以显示选项菜单，然后单击“属性”。在弹出的对话框中，取消只读属性的勾选，并将更改应用到“文件夹、子文件夹和文件”。

图 1.14 现在聚焦于第 1 章的项目，我们的示例项目子文件夹均位于名为“ExamplePrograms”的工作文件夹中。该图提供了本书示例项目的文件结构视图。图 1.14 左侧的文件资源管理器视图显示 Chap1 文件夹已打开至名为 Printf 的子文件夹。在 Printf 中，第 1 章的每个示例项目均显示在其自己的项目文件夹中。第 1 章共有九个示例项目，每个项目文件夹都在原始项目名称前稍微重命名以添加一个数字。这些数字使项目保持正确的顺序。例如，1_Hello 是第一个示例项目，最初开发时名为“Hello”。这是我们之前讨论过的“HelloProject”，即第一个入门示例项目。第二个项目名为 2_HelloPlus，是第 1.5 节中讨论的原始 HelloProject 的修改版。此修改添加了对 _getch() 函数的调用，以便在屏幕上保持显示“Hello World!”。

![](img/38091df2d0fa8b61e4b8117934be7c84_40_0.png)

图 1.14 第 1 章示例文件的文件夹

我们现在将继续讨论标记为 Chap1 的文件夹中的第一组示例。图 1.14 左侧的窗口显示，有两个子文件夹 Printf 和 Stream，分别包含第 1 章示例的两组项目。Printf 文件夹包含使用 printf 函数进行输出的第 1 章示例程序。Stream 文件夹包含使用 C++ iostream 的完全相同的第 1 章程序。iostream 项目在此处第 1 章中提供供你参考。在接下来的章节中，我们将专注于仅使用 printf 形式的项目，因为 Windows 编程（从第 4 章开始）中的文本输出格式遵循大致相同的模式。

图 1.14 右侧窗口中按名称显示了打印形式的一系列示例项目。_Hello 文件夹包含第 1.1 节中描述的简单 Hello World 程序的项目文件。你可以通过双击图 1.14 右侧显示的 Hello.sln 文件，在 Visual Studio 开发环境中查看和编辑它。HelloProject 所需的所有必要文件均包含在 1_Hello 文件夹中，尽管自动可替换的 .sdf 文件已被排除。我们还删除了 Debug 文件夹。单击 .sln 文件进入 Visual C++ 后，.sdf 文件会自动重新生成，然后如果你使用 Visual C++ 生成或重新生成项目，Debug 文件夹（或 Release 文件夹——取决于所选的活动配置）将与可执行文件 Hello.exe 一起创建。

项目文件夹 2_HelloPlus 正是上面第 1.5 节中描述的 HelloProject 的第二种形式。它使用 _getch() 函数和完成读取提示来获取按键，然后再结束程序并关闭其窗口。如果你在创建和执行 HelloProject 的任一形式时遇到困难，在继续之前应仔细复习 1_Hello 和 2_HelloPlus。此时，请根据你的偏好从 Printf 或 Stream 文件夹中选择。然而，当我们向 Windows 图形编程迈进时，你会发现 printf 输出格式很有用。如果你以前没有使用过它，在接下来的几个部分中你将有更多机会熟悉它。

#### 1.7.1 Hello10 程序

3_Hello10 文件夹中的项目是 Hello World 程序的扩展。它已被修改为使用“while”循环十次写出“Hello World”。程序代码如表 1.1 所示，并添加了行号供参考。请注意，如前所述，我们使用的是 printf 输出格式。从我们的一组示例项目中，你可以在文件夹 Chap1/Printf/3_Hello10 中访问此代码。双击文件夹中的 Hello10.sln 将把项目加载到 Visual C++ 中。Visual C++ 启动后，你可以通过在解决方案资源管理器窗口中单击 Hello10.cpp，将表 1.1 中显示的源代码加载到编辑窗口中。

该程序使用整数变量 inc（在第 06 行声明并初始化为零）来控制 while 循环。执行开始时，第 07 行的 _getch() 函数会保持空白屏幕，直到接收到按键。接收到按键后，第 08 行的 printf 函数使用控制命令“\a”来激活“警报”（你可能需要调大音量，通常是一声小“哔”）。然后 while 循环（第 09–13 行）执行十次（直到 inc = 10）。每次循环时，它使用第 11 行的 printf 函数显示 Hello World，并在第 12 行递增 inc。循环完成后，第 14 行的第二个 _getch() 用于保持 Hello World 输出行在屏幕上，直到接收到最后一个按键。试一下——生成并执行 Hello10，并将其操作与代码进行比较。多次编辑并重新生成程序，将警报移动到不同位置或将其复制到多个位置，打印 Hello World 5 次（或 25 次）而不是 10 次。

#### 1.7.2 添加清屏函数

在 4_CIHello 文件夹中，我们展示了一个定义并使用“函数”来执行清屏操作的程序。当然，函数是 C/C++ 的重要组成部分。它们允许访问标准库资源，是开发你可能希望在程序的多个位置或多个不同程序中使用的代码段的自然方式。这个简单演示函数的目的是在进入下一组对话之前清除控制台窗口中的先前交互。该项目的代码位于文件夹 Chap1/Printf/4_CIHello 中的一组示例文件中。你可以双击



使用 CLHello.sln 将项目加载到 Visual C++ 中，在文件 CLHello.cpp 中你将看到表 1.2 中的代码。

“clear”函数不需要任何输入，因此其输入参数列表在第 04 行显示为“(void)”。它也不生成返回值，因此其整体声明为“void clear (void)”。此声明位于第 05 行开始的“main”函数描述之前，以便 main() 中的 clear() 语句可以被识别。为方便起见，我们将函数 clear 的定义放在 main() 的末尾。函数 clear 在表 1.2 的第 22 行重新声明，其原型或定义展示了第 23–29 行的函数语句。首先，整数 i 在第 24 行声明并初始化为零，用作第 25–28 行“for”循环的计数器。第 27 行的 printf 语句使用“\n”命令，在每次执行 for 循环时产生一个新行。在 25 个新行之后，控制台窗口被视为已清除，函数结束。

现在，浏览表 1.2 中的 main()，第 07–14 行将接受一个按键，发出警报声，并使用 while 循环打印十次 Hello World，就像 Hello10 程序一样。之后，第 15 行显示“Strike any key to clear...”提示。按键后，发出警报声，在第 18 行调用 clear 函数以清除屏幕，随后显示“Strike any key to end...”提示。最后，第 20 行等待结束按键。

#### 表 1.2 CLHello.cpp 清单

```
01 /*A Hello World example with a screen clearing function*/
02 #include <stdio.h>
03 #include <conio.h>
04 void clear (void);
05 void main (void)
06 {
07     int inc = 0;
08     _getch();
09     printf ("\n");
10     while (inc < 10)
11     {
12         printf ("\n Hello World ! \n");
13         inc++;
14     }
15     printf ("\n\nStrike any key to clear...\n");
16     _getch();
17     printf ("\n");
18     clear();
19     printf ("Strike any key to end...\n");
20     _getch();
21 }
22 void clear (void)
23 {
24     int i = 0;
25     for (i; i < 25; i++)
26     {
27         printf ("\n");
28     }
29 }
```

#### 1.7.3 向 Hello 示例中输入内容

“Hello”程序系列中的最后一个示例位于文件夹 ChapN\\PrintfS\\ioHello 中。表 1.3 中的程序 ioHello.cpp 开始时写入十行 Hello World，但随后利用键盘输入来更改 Hello 消息。前一节中的 clear 函数用于删除旧对话。该程序的前几行（直到第 14 行）与前一节中的 CLHello 程序大致相同。但是，第 08 行声明了一个名为 cstring 的字符变量数组（即“字符串”），它用于

```
Table 1.3 Listing of ioHello.cpp
01 /*A Hello World example with keyboard input*/
02 #include <stdio.h>
03 #include <conio.h>
04 void clear(void);
05
06 void main (void)
07 {
08 int inc = 0;
09 char cstring[7];
10 _getch();
11 while (inc < 10)
12 {
12		printf ("\nHELLO WORLD ! \n");
13		inc++;
14		}
15		printf ("\nWould you Care to say \"HELLO\" to someone else ? ");
16		printf (" Strike any key...");
17		_getch();
18		clear();
19		printf ("\nEnter a name (6 characters max)\n");
20		scanf_s (" %6s", cstring,7);
21		clear();
22		printf ("\n");
23		for (inc = 0; inc < 10; inc++)
24		{
25			printf ("\nHELLO %6s ! \n", cstring);
26		}
27		printf ("\n\nStrike any key to end...\n");
28		_getch();
29		}
30	void clear (void)
31	{
32		int i = 0;
33		for (i; i < 25; i++)
34		{
35			printf ("\n");
36		}
37	}
```

在程序中用于处理来自键盘的输入。在第 15 行，更改 Hello 消息的提示被打印到屏幕上，在第 17 行我们正在等待按键。按键后，第 18 行清除屏幕，然后显示新名称的提示。在第 20 行，"scanf_s()" 函数用于获取我们称为 cstring 的字符串。它为字符数组使用由 %6s 定义的字符串格式，最大输入宽度为七。在新名称从键盘输入到 cstring 之后，屏幕被清除（第 21 行），发出警报声，并使用 for 循环（该循环首先将变量 "inc" 重置为零）将新的 hello 语句打印十次。在此，第 25 行的 printf 函数使用 %6s 格式来输出 cstring 数组。最后，第 27 行提示按键以关闭程序。ioHello 的典型最终显示如图 1.15 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_46_0.png)

图 1.15 ioHello 向 BillG 问好

### 1.8 执行简单计算

在前几节中，我们介绍了 Visual C++ 环境，并开始编写一系列“Hello World”示例的控制台应用程序。在本节中，下一步是提供一组简单计算的示例程序，以说明数值输入和输出以及用于计算目的的屏幕对话。尽管在所选示例中我们仅使用非常简单的算术运算，但将这些想法扩展到更复杂的计算很容易。与我们的其他入门示例一起，这组简单计算示例位于文件夹 Chap1 中，该文件夹现在应位于您的硬盘上。显示文件夹 Chap1/Print6_Add 的内容。然后，通过双击 Add.sln，Visual C++ 将启动并加载 Add 项目。

#### 1.8.1 简单相加

Chap1\Printf6_Add 中的示例程序通过控制台输入获取两个数字并将它们相加。然后它将结果输出到屏幕上。Add.cpp 程序文件如表 1.4 所示。程序操作从 main() 的第 07 行开始，声明浮点变量 a 和 b（要相加的数字），然后是将作为求和结果的变量 c。第 09 行提示用户输入第一个变量，第 10 行使用 scanf_s 函数获取键盘输入。格式由 %f 定义，以指示输入将是浮点变量，而 scanf_s 函数的参数 &a 实际上定义了变量“a”所在的内存地址。运算符“&”可读作“地址”。有了这些信息，scanf_s 直接将键盘输入的结果放入“a”的内容中。顺便说一句，“a”的输入在按下“enter”键时结束。如果包含了小数点，它将在“a”中正确定位。如果没有包含小数点，当按下 enter 键时，它将默认定位在输入数字的末尾。第 11 行和第 12 行同样从键盘获取 b 的输入。第 13–15 行执行求加法运算，然后输出 c。c 使用的输出格式定义为 %8.2f，为输出提供总共八个空格，小数点后有 2 位数字。第 17 行的 _getch() 等待结束按键。图 1.16 显示了程序 Add 的典型输出。

#### 表 1.4 Add.cpp 清单

| 01 | /*Calculation Example - Requests the input of two numbers |
| 02 | Adds them and outputs the sum*/ |
| 03 | #include <stdio.h> |
| 04 | #include <conio.h> |
| 05 | void main(void) |
| 06 | { |
| 07 | float a,b; |
| 08 | float c; |
| 09 | printf ("\nEnter first number. "); |
| 10 | scanf_s ("%f",&a); |
| 11 | printf ("\nEnter second number. "); |
| 12 | scanf_s ("%f",&b); |
| 13 | c=a+b; |
| 14 | printf ("\nThe sum is. "); |
| 15 | printf (" %8.2f",c); |
| 16 | printf ("\n\nStrike any key to end...\n"); |
| 17 | _getch(); |
| 18 | } |

![](img/38091df2d0fa8b61e4b8117934be7c84_48_0.png)

图 1.16 Add 程序的结果

#### 1.8.2 包含 Add 子程序

对于像加法这样简单的计算，将计算代码直接放在 main() 中很方便。但是，对于更复杂的计算，这通常不合适，需要一个单独的函数来执行计算。此过程允许将计算放置在程序的多个位置，而无需重复代码。文件夹 Chap1\Printf7_AddSub 中的程序（如表 1.5 所示）提供了使用函数进行计算并返回结果的示例。

在此程序中，函数 Sum 在第 04 行声明，其中指定了两个浮点变量作为输入参数，并还指定了一个浮点结果。函数 Sum 在第 19–24 行定义。第 19 行的重新声明将 Num1 和 Num2 标识为在函数内用于两个浮点输入的变量名。





#### 表 1.5 AddSub.cpp 清单

```cpp
/*Calculation Example - With a function to carry out the summation*/
#include <stdio.h>
#include <conio.h>
float Sum(float, float);
void main(void)
{
    float a,b;
    float c;
    printf("\nEnter first number : ");
    scanf("%f",&a);
    printf("\nEnter second number : ");
    scanf("%f",&b);
    c = Sum (a,b);
    printf("\nThe sum is : ");
    printf(" %f",&c);
    printf("\n\nStrike any key to end...\n");
    getch();
}
float Sum (float Num1, float Num2)
{
    float Num3;
    Num3 = Num1 + Num2;
    return (Num3);
}
```

Num3 在第 21 行声明，在第 22 行通过将 Num1 和 Num2 相加计算得出。它在第 23 行被指定为 Sum 的返回变量。此处的 main() 函数与 Add 示例中的 main() 非常相似。它在第 09–12 行获取两个输入。然后在第 13 行使用 Sum 函数，其中 c 被设置为调用 Sum 函数所返回的值。同样，当然，函数可用于比简单加法复杂得多的计算。

### 1.8.3 运行重复加法

前一节中描述的 AddSub 项目仅执行单次计算。位于文件夹 Chap\Printf8_AddMore 中的项目包含附加代码，以允许根据用户需求执行多次加法。如表 1.6 所示，针对文件

#### 表 1.6 AddMore.cpp 清单

```cpp
01 /*Calculation Example - Allows repeated summations*/
02 #include <stdio.h>
03 #include <conio.h>
04 void Addition (void);
05 void main (void)
06 {
07    char KeyStroke = 'y';
08    while (KeyStroke == 'y')
09    {
10       Addition();
11       printf ("\n\nAnother sum? (y or n) ");
12       KeyStroke = _getche();
13    }
14 }
15 void Addition (void)
16 {
17    float a,b,c;
18    printf ("\n\nEnter first number: ");
19    scanf ("%f",&a);
20    printf ("\nEnter second number: ");
21    scanf ("%f",&b);
22    c=a+b;
23    printf ("\nThe sum is: %8.2f", c);
24 }
```

对于 AddMore.cpp，用于求和的函数已升级，现在称为 Addition 函数。该函数提示并接受键盘输入，执行求和，然后显示结果。根据需要调用此函数，即可在需要时执行进一步的加法。

Addition 函数在第 04 行声明，没有任何输入参数，也没有返回值。在 15–24 行的重新声明和原型中，可以看出该函数是自包含的。第 17 行声明变量 a、b 和 c。第 18–21 行包含输入提示，并使用 scanf 从键盘获取 a 和 b 的值。然后对 a 和 b 进行加法运算，将和确定为 c，并在第 23 行以适当的标签打印到屏幕上。main() 函数管理 Addition 函数的使用。在 main() 中，字符变量 KeyStroke 被声明并初始化为 "y"

![](img/38091df2d0fa8b61e4b8117934be7c84_51_0.png)

图 1.17 AddMore 程序的执行

（当然，表示“是”）在第 07 行。然后，第 08–13 行的 while 循环会一直执行，只要 KeyStroke 等于 "y"。第 10 行调用 Addition 函数以执行完整的求和。第 11 行的提示询问用户是否需要再次加法。然后，第 12 行通过使用 conio.h 中可用的“获取字符”函数的一个版本来设置 KeyStroke 的值，从而获取响应。函数 _getche 等待按键，然后返回该键的“值”。它还通过在屏幕上显示字符来“回显”该字符。如果 KeyStroke 的新值仍为 "y"，则 while 循环将再次执行并执行另一次求和。如果更新后的 KeyStroke 不再为 "y"，则 while 循环不执行，程序终止。图 1.17 显示了使用 AddMore 执行的两个示例计算。

### 1.8.4 复利计算

本节中的前面示例涉及一个简单的加法程序，以回顾编程和与用户交互的一些基本原理。最后这个示例旨在展示稍微更实用的复利计算，同时演示另一种用户交互模式。该示例位于文件夹 Chap\PrintF9_Compound/ 中。双击文件 Compound.sln 将把项目加载到 Visual C++ 环境中。程序如下表 1.7 所示。

此示例程序中执行的计算采用双精度，因此，变量 Principal、NewPrincipal 和 Rate 在第 07 行声明为“double”。在第 10–13 行，我们将 Principal 和 Rate 分别定义为 $1000 和 7%，并将 EndYear 设置为 1，将字符变量 KeyStroke 设置为“0”。在程序窗口顶部，第 14 行打印一条开场消息，提示按下

#### 表 1.7 Compound.cpp 清单

```cpp
01 /*Calculation Example - Based on a given principal and interest rate
02 Calculates new principals, entering "s" ends the program?/
03 #include <stdio.h>
04 #include <conio.h>
05 void main(void)
06 {
07 double Principal, NewPrincipal, Rate;
08 int EndYear;
09 char KeyStroke;
10 Principal = 1000.0;
11 Rate = 0.07;
12 EndYear = 1;
13 KeyStroke = '0';
14 printf("Strike any key for one more year. Strike"s" to stop...\n\n\n");
15 printf(" Year Starting Principal Ending Principal\n\n");
16 while (KeyStroke == 's')
17 {
18 NewPrincipal = (1.0 + Rate)*Principal;
19 printf(" %4d %8.2f %8.2f\n",EndYear, Principal,
20 NewPrincipal);
21 Principal = NewPrincipal;
22 EndYear++;
23 KeyStroke = _getch();
24 }
```

任意键以继续，并按“s”停止...”。下一行打印程序输出的列标题。然后，第 16–24 行的 while 循环执行。它计算 NewPrincipal，并按照第 19 和 20 行中精心安排的格式语句将其与 EndYear 和 Principal 的当前值一起打印出来，该格式语句适当地对齐数字和列。第 22 行递增 EndYear，第 23 行等待按键。这次，语句 KeyStroke = _getch() 用于记录实际接收到的按键（不回显），变量 KeyStroke 采用该值。在 while 循环顶部，测试 KeyStroke。如果 KeyStroke = s，则 while 循环不会执行，程序将终止。当然，按下任何其他键都将允许 while 循环再次执行，以重新计算 NewPrincipal 和其他变量，并显示另一行输出。图 1.18 显示了在 Compound 窗口中经过几行计算后的程序输出。

![](img/38091df2d0fa8b61e4b8117934be7c84_53_0.png)

图 1.18 几次按键后 Compound 程序的输出

### 1.9 练习

- 1. “HELLO” 程序系列使用屏幕清除函数 clear()，该函数在“循环”中执行 25 次 printf("\n")。编写一个类似的函数（也许命名为“Print10”）来执行打印“Hello World”十次。将新函数安装到 Hello10、C1Hello 和 ioHello 中。在每种情况下，用对该函数的调用替换 main() 中的原始代码行。

- 2. 将第 1.8.3 节的 AddMore 程序修改为 DivideMore 程序。要求用户输入一个数字及其除数。然后显示商。询问用户是否想执行另一次除法，并根据需要重复或终止。

- 3. 根据计算匀加速直线运动物体速度的简单物理问题编写一个小程序。你需要的方程是：

```
v = v_o + at
```

  - 其中
  - a = 恒定加速度
  - t = 感兴趣的时间
  - v_o = 初速度
  - v = 时刻 t 的速度

  使用“Addition”程序的模型，提示用户输入初速度、恒定加速度值和感兴趣的时间。通过显示格式良好的语句来输出结果，该语句指示输入的加速度、时间和初速度值，以及时刻 t 的计算速度。确保使用一组一致的单位。例如，速度使用米/秒，加速度使用米/秒^2。

- 4. 修改上述练习 3 中的程序，以计算从静止开始以恒定加速度运动的物体的位置。新方程是：



$p = p_0 + \frac{1}{2}at^2$

其中
$p_0 = \text{初始位置}$
$p = \text{当前位置}$

提示用户输入初始位置、恒定加速度值和感兴趣的时间。通过显示格式良好的语句来输出结果，该语句指示输入值和计算出的位置。此处一致的单位可以是位置的米和加速度的米/秒$^2$。

- 5. 第1.8.4节中的程序 Compound 在程序内指定了初始账户余额和百分比利率。

- (a) 修改 Compound，以便用户在逐年计算开始前输入初始余额和利率。这样，就可以探索不同初始余额和不同利率下的复利计算。

- (b) 值得考虑的进一步修改是调整程序，以便用户在每年年度计算完成并显示之前更改利率。请注意，格式“%lf”可用于输入 double 类型的变量。

## 数组、指针和结构

使用 Visual C++ 进行 Windows 编程的世界完全植根于 C++ 编程语言的面向对象能力。在本章中，我们将继续使用 Visual C++ 的控制台应用程序格式，深入 PC 编程，尤其是为第 3 章中介绍的 C++ 类和对象的讨论做准备。在此过程中，我们将自然而然地遇到 Visual C++ 环境的其他功能，并根据需要对其进行讨论。

我们的讨论从处理数据的重要概念“数组”开始。我们将从作为一维数组的向量开始，然后是作为二维数组的矩阵。接着讨论指针的使用，它允许在函数之间传输数组形式的数据时访问数组。“结构”被引入作为方便地为存储和操作打包数据的实用工具。我们指出可以使用指针来操作结构，然后展示如何将结构本身作为数组来操作。这非常自然地引出了 C++ 的面向对象能力，这是第 3 章的主题。

与第 1 章一样，我们的讨论重点在于 C/C++ 编程的概念，而非详细的语言问题。我们通过一系列编程示例介绍基本概念，使您的技能能够循序渐进地提升。在示例中，我们展示带有行号的重要代码行，并通过讨论单个代码行来解释每个示例程序的细节。本章继续采用控制台应用程序格式。当我们进入第 4 章时，您将开始看到作为 PC 用户所熟悉的 Windows 环境中的编程。

### 2.1 使用一维数组

在处理大量数据时，经常需要使用数组将数据分组为易于管理的形式。这些数组允许以顺序方式轻松处理数据簇，一次一步地遍历包含数据的数组。本章的第一个示例位于示例文件夹 Chap2N1_VectorG 中（目前仅考虑打印格式）。在 VectorG 项目中，单击 VectorG.sln 将把项目导入 Visual Studio 环境。文件 VectorG.cpp 包含表 2.1 中显示的代码。它定义并操作一个包含五个值的一维数组。如下文所述，该数组是全局定义的，作为“全局数组”，它可直接供程序文件中的任何函数使用。

表 2.1 代码中的第 04 行是语句“float Vector [5]”。这声明了名为 Vector 的浮点数组，并在内存中为五个值保留空间。在 main() 函数声明之前声明数组，使名为 Vector 的数组成为“全局数组”。对于表 2.1 的清单，这意味着数组 Vector 可直接在 main() 中使用，也可在名为 VecFunction 的函数中使用，该函数在第 05 行声明，并在第 23–32 行以原型形式描述。

在 main() 中，程序首先为数组 Vector 中的每个条目赋值。此赋值在第 10–14 行的 for 循环中完成。循环执行时，整数循环计数器 i 从零递增到四。在循环中，示例的第 12 行只是将数组中的每个条目设置为 i 的当前值，因此 Vector[0] = 0、Vector[1] = 1、Vector[2] = 2，依此类推。在 C/C++ 术语中，请注意数组的第一个条目是条目编号零，而不是条目编号一。还要注意，第 12 行使用“float”运算符将 i 的整数值适当转换为浮点数（如果忽略此操作，请注意编译器“警告”）。第 09 行在 for 循环之前打印一个标题，指示将显示数组 Vector 的初始值。然后，第 13 行在 for 循环中，每次循环执行时都会打印出数组 Vector 的各个条目。

### 表 2.1 VectorG.cpp 清单

```
01 /*One-Dimensional Array Example*/
02 #include <stdio.h>
03 #include <conio.h>
04 float Vector [5];
05 void VecFunction (void);
06
07 void main (void)
08 {
09   int i;
10   printf("\nThese are the initial values of the array Vector");
11   for (i = 0; i < 5; i++)
12   {
13     Vector[i] = float(i);
14     printf("\n %8.2f ", Vector[i] );
15   }
16   _getch();
17   VecFunction();
18   _getch();
19   printf ("\n\nIn main - here are final values for Vector");
20   for (i = 0; i < 5; i++) { Vector[i] += 2; printf( " \n %8.2f ", Vector[i]); }
21   printf("\n");
22   _getch();
23 }
24 void VecFunction(void)
25 {
26   int i;
27   printf ("\nNow in VecFunction - here are new values for Vector ");
28   for (i = 0; i < 5; i++)
29   {
30     Vector[i] = Vector[i] + 2;
31     printf( " \n %8.2f ", Vector[i] );
32   }
    }
```

此时，请确保已将第 2 章的示例程序文件夹（名为 Chap2）复制到硬盘上的便捷位置。通过移动到 Chap2\n_VectorG 并双击 VectorG.sln，将 VectorG 项目加载到 Visual C++ 中。使用 Build > Rebuild Solution 创建可执行文件，然后运行它。您应该会在程序窗口中看到数组 Vector 的初始值显示，如图 2.1 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_60_0.png)

### 图 2.1 VectorG 程序的输出

表 2.1 第 15 行中的 _getch() 函数会在屏幕上保留初始 Vector，等待按键。收到按键后，第 16 行会调用函数 VecFunction，它会操作数组 Vector。VecFunction 可以访问 Vector，因为它是全局数组。在第 27–31 行的 for 循环中，Vector 中的每个条目都会递增 2，新值在第 30 行打印。VecFunction 执行后，第 17 行对 _getch() 函数的调用会等待按键。收到按键后，第 18 行会为 Vector 的最终输出打印标题，而压缩在第 19 行中的 for 循环会在打印前将 Vector 中的每个条目递增 2。图 2.1 显示了 VectorG 程序的完整输出。

### 2.2 使用指针处理一维数组

在上一节的 VectorG 示例中，我们使用了一个名为 Vector 的简单一维数组。通过将 Vector 定义为全局数组，它可供 main() 以及上述项目中名为 VecFunction 的函数使用。在 C 和 C++ 中，使用指针在函数之间传递变量和数组地址非常常见，而不是进行全局声明。使用指针避免了全局声明的需要，并且不需要为变量或数组使用额外内存。使用“地址”允许直接访问原始内存位置。与全局变量方法相比，指针还使变量或数组的内容可供函数使用，而无需在函数内部特别按名称引用该数组或变量，并且可以方便地使用本地名称。

#### 2.2.1 指针的基本概念

当在程序语句中声明变量时，计算机内存中会为其保留一个空间。变量名称本身指代存储在该内存位置中的值。变量的地址由变量名前加一个与符号 (&) 表示。例如，声明语句“int i”在内存中为“i”保留 32 位（0 和 1），其在内存中的位置地址可表示为“&i”。提供了名为“指针”的变量类型，以便直接按名称引用内存地址。指针通过使用适当的变量类型名称后跟一个星号来声明。例如，int* PointerName1 为整型变量声明一个名为 PointerName1 的指针，float* PointerName2 为浮点型变量声明一个指针，double* PointerName3 为双精度变量声明一个指针，依此类推。指针声明并关联其变量名称后，该指针名称可用于直接引用内存中的地址。但是请注意，这些声明中的“*”可以紧跟在变量类型后面（如我们所做），也可以放在指针名称前面。例如，语句 int *PointerName 与 int* PointerName 完全等效。让我们考虑以下三条语句：



```c
int i;
int* intPointer;
intPointer = &i;
```

这些语句中的第一个声明了名为 i 的整型变量，第二个声明了名为 intPointer 的整型指针，最后一条语句将 intPointer 的值设置为 i 在内存中所处的地址。编写程序代码时，i 的值当然始终可以用“i”来表示。但是，在上面的语句序列之后，i 的值也可以用“*intPointer”来表示，其中位于 intPointer 之前的星号应读作“内容”。这样一来，intPointer 就指向计算机中 i 的内存位置。而 *intPointer 则直接访问 intPointer 的内容，也就是 i 本身的值。

示例项目 Chap22_SimpPointer 说明了这些思想。你可以在表 2.2 的清单中看到它，并可以通过在其项目文件夹中双击 SimpPointer.sln 来访问它。在表 2.2 的代码中，第 06 行和第 07 行声明了 i 和 intPointer，第 08 行将 intPointer 设置为 i 的地址，第 09 行将 i 设置为 15（本示例中仅为任意值）。然后，第 10 行显示 i 的值，第 11 行显示 intPointer 的内容，使用十进制整数格式 %d 并将内容称为 *intPointer。当然，这些结果是相同的。第 12 行显示 i 的地址，第 13 行显示 intPointer，它当然也包含 i 的地址（注意使用指针格式 %p 以十六进制格式显示内存位置）。SimpPointer 的结果如图 2.2 所示。对于程序的任何给定执行，i 的特定内存地址通常不会与这里显示的相同。

#### 表 2.2 文件 SimpPointer.cpp 的清单

```c
/*Basic Pointer Example*/
#include <stdio.h>
#include <conio.h>
void main(void)
{
 int i;
 int* intPointer;
 intPointer = &i;
 i = 15;
 printf ("\n\nIn this the value of i: %d\n\n", i);
 printf ("This is the value of *intPointer: %d \n\n", *intPointer);
 printf ("This is the address of i: %p \n\n", &i);
 printf ("This is the value of intPointer: %p \n\n", intPointer);
 printf ("\n\nStrike any key to end...\n");
 _getch();
}
```

#### 2.2.2 一维数组的指针概念

在 2.1 节中，我们使用了一个简单的一维数组，在 2.2.1 节中，我们讨论了“指针”概念。在本节中，我们将把这两个想法结合起来，并使用指针允许函数直接访问数组。请考虑以下语句：

```c
float Vector[5];
float* PTVector;
PTVector = Vector;
```

![](img/38091df2d0fa8b61e4b8117934be7c84_63_0.png)

#### 图 2.2 SimpPointer 的整数和指针值显示

这些语句中的第一个声明了浮点数组 Vector[5]。第二个声明了浮点指针 PTVector，第三条语句将 PTVector 设置为表示数组的起始地址。使用没有下标的一维数组名称表示数组中第一个条目的地址，因此“Vector”等同于“&Vector[0]”。图 2.3 显示了数组 Vector[5] 在内存中驻留时的表示形式。图中为数组从 Vector[0] 到 Vector[4] 的每个浮点条目显示了一个单元。该图显示指针 PTVector 标识 Vector[0] 的位置（其中 PTVector 的值是 Vector[0] 的地址）。将 PTVector 递增到 PTVector +1 会自动移动到数组中下一个条目的地址，即 Vector[1]。如图 2.3 所示，PTVector 的递增指向数组中的下一个条目，直到 PTVector + 4 对应 &Vector[4]。

![](img/38091df2d0fa8b61e4b8117934be7c84_64_0.png)

#### 图 2.3 “指向”数组 Vector[5] 条目的内存位置

used for its mantissa. 使用指针指定内存地址的一个特殊特性是，递增指针会自动在内存中从数组中的一个变量移动到下一个变量。无需担心逐字节的细节。无论变量类型（整型、浮点型、双精度型等）以及即将讨论的结构和对象，此规则均适用。这也是为什么指针总是与特定的变量类型、结构或对象相关联进行声明的原因。

#### 2.2.3 将指针与一维数组一起使用

在 2.1 节中，我们使用了一个简单的一维数组，在 2.2.2 节中，我们讨论了用于寻址数组条目的“指针”概念。在本节中，我们将把这两个想法结合到一个简单的程序中，并使用指针允许函数直接访问数组。下面的程序来自示例项目 VecPointer，你可以在文件夹 Chap3_XVecPointer 中找到它。双击 VecPointer.sln 将使文件 VecPointer.cpp 可供你使用。该文件的清单如表 2.3 所示。VecPointer 示例执行与 2.1 节中 VectorG 示例相同的操作。但是，在此情况下，数组 Vector 不是全局声明的。相反，它在 main() 中局部声明，并通过指向数组的指针传递给现在称为 PTVecFunction 的函数。

通过查看表 2.3 中 VecPointer.cpp 的清单，我们看到浮点数组 Vector[5] 仅在 main() 的第 08 行局部声明。第 09 行声明了浮点指针 PTVector。在第 10 行，指针 PTVector 被设置为数组中第一个条目的地址。总之，在第 08–10 行之后，指针 PTVector 包含数组条目 Vector[0] 的地址。

函数 PTVecFunction 最初在第 04 行声明，并在第 25–35 行以原型形式显示。它已准备好通过指针访问一维数组来操作该数组。第 04 行中为 PTVecFunction 显示的输入参数“float*”意味着 PTVecFunction 的输入预期是一个浮点指针。在第 25 行中对 PTVecFunction 的重新声明中，指针被赋予变量名 Ptr 以在函数内使用。然后，第 30–34 行的 for 循环使用 Ptr 在第 32 行操作数组 Vector[5] 的内容。它使用表达式 *(Ptr + i) 寻址每个条目，并向其内容添加两。在此表达式中，根据 2.2.1 节的讨论，“*”应读作“内容”。

#### 表 2.3 文件 VecPointer.cpp 的清单

```c
01 /*Pointer Example for a One-Dimensional Array*/
02 #include <stdio.h>
03 #include <conio.h>
04 void PTVecFunction(float*);
05 void main(void)
06 {
07     int i;
08     float Vector[5];
09     float* PTVector;
10     PTVector = Vector;
11     printf("\nThese are the initial values in the array Vector");
12     for (i=0;i<=4;i++)
13     {
14         Vector[i] = float(i);
15         printf("\n%8.2f",Vector[i]);
16     }
17     _getch();
18     PTVecFunction(PTVector);
19     _getch();
20     printf("\n\nBack in main now - here are final values for Vector");
21     for (i=0;i<=4;i++) printf("\n%8.2f",Vector[i]);
22     printf("\n");
23     _getch();
24 }
25 void PTVecFunction(float* Ptr)
26 {
27     int i;
28     printf("\n\nNow in PTVecFunction - Vector accessed by pointer.");
29     printf("\nThese are incremented values for Vector");
30     for (i=0;i<=4;i++)
31     {
32         *(Ptr+i) = *(Ptr+i) + 2;
33         printf("\n%8.2f",*(Ptr+i));
34     }
35 }
```

表达式 "Ptr + i" 用于在 for 循环递增 i 时从数组中的一个条目移动到下一个条目。for 循环中的下一行（第 33 行）在每个数组条目递增后将其打印出来。

回到 main()，第 11 行为初始向量值的输出提供了标题行。第 12–16 行的 for 循环初始化数组 Vector[5]，其初始值在第 15 行打印。按键后（第 17 行），在第 18 行调用函数 PTVecFunction，其参数将指针 PTVector 传递给它。当然，PTVecFunction 然后将数组条目递增两并显示值。在第 19 行再次按键后，Vector[5] 中的每个条目再次递增两，并由第 20–22 行最后一次显示 Vector[5]。

总体结果与 2.1 节的 VectorG 示例等效，执行后的程序窗口与图 2.1 非常相似。VecPointer 示例与 2.1 节的 VectorG 示例之间的重要变化在于，数组现在是局部声明而不是全局声明。在此格式中，随后使用指针将数组地址传递给 PTVecFunction。

#### 2.2.4 带指针的向量求和函数

作为使用指针处理一维数组的第二个示例，请考虑位于 Chap2/4_VectorSum 中的 VectorSum 项目。文件 VectorSum.cpp 如表 2.4 所示。该程序通过将指针值传递给实际执行向量求和的函数，来添加两个向量（一维数组）的内容。函数 VectorSum 在代码第 04 行声明，其输入参数列表由三个指向“float”变量的双精度指针组成。这些旨在提供对三个向量的访问。前两个向量将相加，第三个是结果向量。main() 的第 07–09 行包含 Vector1[5]、Vector2[5] 和 SumVector[5] 的局部声明和初始化。第 07 行利用 C/C++ 在声明期间初始化数组的功能，并将 Vector1 的五个条目分别设置为 0、1、2、3 和 4。然后，第 08 行和第 09 行使用 C/C++ 语法将 Vector2 和 SumVector 数组的全部内容初始化为零。





#### 表 2.4 VectorSum.cpp 代码清单

```cpp
/*An Example Passing Pointers to a Vector Summing Function*/
#include <stdio.h>
#include <conio.h>
void VectorSum(double*, double*, double*);
void main(void)
{
    double Vector1[5] = {0, 1, 2, 3, 4};
    double Vector2[5] = {0};
    double SumVector[5] = {0};
    int i;
    printf("\nThese are the initial values of Vector1 and Vector2");
    for (i=0;i<=5;i++)
    {
        Vector2[i] = 2. * double(i);
        printf("\n%8.2f %8.2f",Vector1[i], Vector2[i]);
    }
    VectorSum(Vector1, Vector2, SumVector);
    _getch();
    printf("\n\nBack from the VectorSum function - this is the sum\n");
    for (i=0;i<=5;i++)
    {
        printf("%8.2f\n", SumVector[i]);
    }
    _getch();
}
void VectorSum(double* Ptr1, double* Ptr2, double* Ptr3)
{
    int i;
    for (i=0;i<=5;i++)
    {
        *(Ptr3+i) = *(Ptr2+i) + *(Ptr1+i);
    }
}
```

向量按上述方式初始化通常是良好实践，因为如果不初始化数组值，数组内容将以完全任意的值开始。Vector2 中的条目在第 12–16 行的 for 循环中设置为新值，Vector1 和 Vector2 的值由第 15 行显示。第 17 行调用函数 VectorSum 执行加法，数组名 Vector1、Vector2 和 SumVector 是传递给函数的参数。这些数组名充当各数组中第一个条目的指针。函数 VectorSum 在表 2.4 的第 26–33 行中定义。函数的重新声明将 Ptr1、Ptr2 和 Ptr3 标识为在函数内用于三个向量指针的名称（在此情况下，分别对应原始 Vector1、Vector2 和 SumVector）。第 29–32 行的 for 循环对每个五个向量条目执行向量加法。第 31 行使用指针表示法从 Ptr1、Ptr2 和 Ptr3 开始遍历向量，当 i 从 0 递增到 4 时，执行每个求和。在每种情况下，使用指针 Ptr3 允许用求和结果替换 SumVector 的初始值。最后，在第 18 行所需的按键后，main() 中第 20–23 行的 for 循环显示求和结果。这将输出 SumVector 中的每个条目，以便程序 VectorSum 的最终显示如图 2.4 所示。

#### 图 2.4 VectorSum 的最终显示

![](img/38091df2d0fa8b61e4b8117934be7c84_69_0.png)

### 2.3 使用二维数组

二维数组的处理比一维数组稍微复杂一些。我们将首先考虑一个全局声明的二维数组，以回顾矩阵操作。此示例程序位于文件夹 Chap25\MatrixG 中，MatrixG.cpp 文件的清单出现在表 2.5 中。与到目前为止的大多数示例程序一样，此示例并非旨在服务于特别有用的目的，而是旨在说明一个有用的编程概念。在此情况下，我们初始化一个二维数组，使用专门定义的函数将数组中每个条目乘以二，然后在 main() 中进一步操作和显示数组。

表 2.5 中代码的第 04 行声明函数 MatrixFunc。第 05 行声明浮点二维数组 aMatrix[3][2]。这是一个全局声明，因为它发生在 main() 声明之前。MatrixFunc 旨在直接访问全局数组，因此其输入参数和输出均为“void”。在 main() 中，第 10–17 行包含一对嵌套的 for 循环，用于设置数组条目的初始值。具体来说，第 13 行将每个条目的值设置为其行号和列号之和，然后第 14 行显示该值。内层 for 循环之后，第 16 行在每行末尾提供一个新行。在第 18 行按键后，第 19 行调用函数 MatrixFunc。它在第 32–44 行中描述。MatrixFunc 在第 36–43 行的嵌套 for 循环中对 aMatrix 进行操作，第 39 行显式将全局数组中每个条目加倍。第 40 行然后输出条目的值。返回 main() 并按键后，第 22–29 行重复加倍过程并显示生成的 aMatrix。图 2.5 显示了 MatrixG 执行后的窗口。

### 表 2.5 MatrixG.cpp 代码清单

```cpp
01 /*An Example with a Global Matrix*/
02 #include <stdio.h>
03 #include <conio.h>
04 void MatrixFunc(void);
05 float aMatrix[3][2];
06 void main(void)
07 {
08     int i,j;
09     printf("\nThe initial set of values in aMatrix - (i+j)\n");
10     for(i=0;i<3;++i)
11         for(j=0;j<2;j++)
12         {
13         aMatrix[i][j] = float(i) + float(j);
14         printf("%8.2f ",aMatrix[i][j]);
15         }
16     printf("\n");
17     _getch();
18     MatrixFunc();
19     _getch();
20     printf("\n\nReturning to 'main', aMatrix is doubled again.\n");
21     for(i=0;i<3;++i)
22         for(j=0;j<2;j++)
23         {
24         aMatrix[i][j] = 2 * aMatrix[i][j];
25         printf("%8.2f ",aMatrix[i][j]);
26         }
27     printf("\n");
28     _getch();
29     }
30 void MatrixFunc(void)
31 {
32     int i,j;
33     printf("\n\nFrom MatrixFunc with aMatrix doubled.\n");
34     for(i=0;i<3;++i)
35         for(j=0;j<2;j++)
36         {
37         aMatrix[i][j] = 2 * aMatrix[i][j];
38         printf("%8.2f ",aMatrix[i][j]);
39         }
40     printf("\n");
41     _getch();
42     }
```

![](img/38091df2d0fa8b61e4b8117934be7c84_72_0.png)

### 图 2.5 MatrixG 的输出窗口

### 2.4 指向二维数组

使用指针传递和操作二维数组的第一步是将二维数组可视化为按行展开的一维数组，就像它在内存中出现的方式一样。图 2.6 显示了这一点，其中数组 aMatrix[3][2] 在左侧显示，类似于它在计算机内存中存储的方式。在此情况下，前两个条目是数组的第一行，接下来两个条目是第二行，最后两个条目是第三行。指向此数组的指针将定义数组中第一个条目的地址，从该指针值递增将遍历数组，实际上在移动到下一行之前遍历二维数组的每一行。在图 2.6 中，我们使用 MatrixPtr 指向数组。将其设置为等于 aMatrix[0] 将指针定义为矩阵第一行第一个条目的地址。这也可以通过将 MatrixPtr 设置为 &aMatrix[0][0] 等价地指定。图 2.6 右侧是 aMatrix 中每个条目的指针。请注意，地址可以方便地定义为：

```
&aMatrix[i][j] = MatrixPtr + NumCols*i + j
```

此处 NumCols 是列数，图 2.6 中 NumCols = 2。

#### 2.4.1 矩阵指针程序

位于 Chap26_MatPointer 的示例使用指针寻址二维数组。它执行与第 2.3 节的 MatrixG 项目相同的矩阵操作，但遵循与图 2.6 对应的指针方法。MatPointer.cpp 文件如下在表 2.6 中列出。请注意，函数 MatPointerFunc 在第 04 行声明，带有浮点指针作为其参数，并且二维数组 aMatrix[3][2] 现在在 main() 的第 08 行声明为局部数组。在第 09 行，声明浮点指针 MatrixPtr。在第 10 行，它被分配给数组 aMatrix 中第一个条目的地址。第 12–19 行的嵌套 for 循环然后定义并显示 aMatrix 条目的初始值，作为行和列位置之和。

第 21 行调用函数 MatPointerFunc，提供 MatrixPtr 作为其参数，以便它可以访问 aMatrix。函数 MatPointerFunc 在第 34–46 行中重新声明并原型化。如第 34 行所示，指针在函数内称为 Ptr。第 38–45 行的嵌套 for 循环将数组条目的值加倍并打印出新值。第 41 行经过精心安排，以利用指针格式，并使行指示符 i 和列指示符 j 引用正确的数组条目。“*” 应该仍然是

#### 表 2.6 MatPointer.cpp 代码清单

```cpp
01 /*Pointer Example for a Two-Dimensional Array*/
02 #include <stdio.h>
03 #include <conio.h>
04 void MatPointerFunc (float*);
05 void main(void)
06 {
07   int i,j;
08   float aMatrix[3][2];
09   float* MatrixPtr;
10   MatrixPtr = aMatrix[0];
11   printf("\nThe initial set of values in aMatrix - (+i)\n");
12   for (i=0;i<3;++i)
13   for (j=0;j<2;++j)
14   {
15   aMatrix[i][j]=float(i) + float(j);
16   printf("%8.2f ", aMatrix[i][j]);
17   }
18   printf("\n");
19   }
20   _getch();
21   MatPointerFunc(MatrixPtr);
```




表 2.6（续）

```
22      _getch();
23      printf("\n\nReturning to 'main', aMatrix is doubled again.\n");
24      for(i=0;i<3;i++) {
25          for(j=0;j<2;j++)
26          {
27              aMatrix[i][j]=2;
28              printf("%8.2f ",aMatrix[i][j]);
29          }
30          printf("\n");
31      }
32      _getch();
33  }

34
35  void MatPointerFunc(float * Ptr)
36  {
37      int i,j;
38      printf("\n\nFrom MatrixFunc with aMatrix doubled.\n");
39      for(i=0;i<3;i++) {
40          for(j=0;j<2;j++)
41          {
42              *(Ptr + 2*i + j) = *(Ptr + 2*i + j) * 2;
43              printf("%8.2f ",*(Ptr + 2*i + j));
44          }
45          printf("\n");
46      }
}
```

此处读作“内容”，但在第 41 行中它也用于执行乘以二的操作。函数执行后，main() 中的第 24–31 行再次将数组中的条目加倍并打印出来。当然，由于 MatPointerFunc 通过指针直接操作 aMatrix 数组，因此其更改后的值在返回到 main() 时仍然存在，第 27 行中的新加倍反映了这些值。当你编译并运行 MatPointer 项目时，你会发现 MatPointer 的显示窗口与 MatrixG 程序的图 2.5 基本相同。

#### 2.4.2 使用指针进行矩阵乘法

我们针对数组和指针的最后一个示例使用指针执行矩阵乘以向量的操作。这种数学运算常用于计算机图形程序中。如果我们将向量视为具有 m 行的一维数组，则它可以乘以一个具有 n 行和 m 列的矩阵。得到的积向量将是一个具有 n 行的向量。将 n×m 矩阵 aMatrix 乘以具有 m 行的向量 aVector，得到一个称为 bVector 的积向量，其 n 个条目中的每一个定义为：

\( bVector[i] = \sum_{j=1}^{m} aMatrix[i][j] \times aVector[j] \)

在我们的 Chap27_Multiply 示例中，一个 4×4 矩阵乘以一个 4×1 向量。单击 Multiply.sln，即可将其导入 Visual C++。构建并执行它以查看其运行情况。它执行的矩阵-向量乘法常用于三维图形操作，包括对象的旋转和平移。

文件 Multiply.cpp 如表 2.7 所示。矩阵乘法函数 MatrixMult 在第 04 行声明，带有三个双精度浮点指针作为参数。在 main() 中，从第 08–10 行，

```
Table 2.7 Listing of Multiply.cpp

01 /*A Matrix Multiplication Example Using Pointers*/
02 #include <stdio.h>
03 #include <conio.h>
04 void MatrixMult(double*, double*, double*);
05 void main(void)
06 {
07   int i,j;
08   double aMatrix[4][4];
09   double aVector[4];
10   double bVector[4];
11   printf("\nThe initial set of values in aMatrix \n");
12   for (i=0;i<4;i++)
13   for(j=0;j<4;j++)
14   {
15   aMatrix[i][j]=1. + double(i);
16   printf("%8.2f ",aMatrix[i][j]);
17   }
18   printf("\n");
19 }
20 printf("\nThese are the values for aVector");
for (i=0;i<4;i++)
{
    aVector[i] = 1. + double(i);
    printf("\n%8.2f",aVector[i]);
}
printf("\n");
MatrixMult (aMatrix[0], aVector, bVector);
_getch();
printf("\nThese are the multiplication results in bVector");
for (i=0;i<4;i++)
{
    printf("\n%8.2f",bVector[i]);
}
printf("\n");
_getch();
}
void MatrixMult(double* MPtr, double* aVecPtr, double* bVecPtr)
{
    int i,j;
    double RunSum;
    for (i=0;i<4;i++) {
        RunSum = 0;
        for(j=0;j<4;j++)
        {
            RunSum = RunSum + *((MPtr + 4*i + j))*(*(aVecPtr + j));
        }
        *(bVecPtr+i) = RunSum;
    }
}
```

aMatrix[4][4]、aVector[4] 和 bVector[4] 均声明为双精度局部变量。我们想要使用上面的方程将 aVector 乘以 aMatrix 以获得称为 bVector 的积。

第 12–19 行包含嵌套 for 循环，用于将 aMatrix 的条目设置为行号加一的初始值。第 16 行的输出语句显示每个 aMatrix 值，第 18 行为每个矩阵行创建新行。第 21–25 行同样为 aVector 设置初始值并显示它们。第 27 行调用 MatrixMult 函数，并将 aMatrix[0] 作为矩阵指针以及 aVector 和 bVector 的名称（作为两个向量的指针）提供给它。乘法结果在计算过程中由 MatrixMult 加载到 bVector 中。这可以在第 37–49 行所示的 MatrixMult 原型中看到。在第 37 行，MPtr 被声明为矩阵指针，aVecPtr 和 bVecPtr 被声明为函数中使用的向量指针。双精度变量 RunSum 在第 42 行设置为零，并作为运行求和变量，而第 41–48 行的嵌套 for 循环执行乘法。第 45 行至关重要，它使用指向矩阵和向量条目的指针为每一行创建运行和。第 47 行然后使用指向 bVector 的指针存储来自 RunSum 的每个结果值。在进行另一次运行求和之前，RunSum 在第 42 行重置为零。MatrixMult 执行并接收到按键后，main() 使用第 30–33 行的 for 循环输出 bVector 中的结果积。矩阵乘法后的最终显示窗口如图 2.7 所示。

```
The initial set of values in aMatrix
1.00 1.00 1.00 1.00
2.00 2.00 2.00 2.00
3.00 3.00 3.00 3.00
4.00 4.00 4.00 4.00
These are the values for aVector
1.00
2.00
3.00
4.00
These are the multiplication results in bVector
10.00
20.00
30.00
40.00
```

图 2.7 Multiply 的输出窗口

### 2.5 结构体

在编程应用中，数据以自然组合的形式出现以描述计算感兴趣的项目，这是非常常见的。这适用于从银行账户（其中姓名、余额和利率可能构成自然数据组合）到像素颜色（其中红、绿、蓝比例是自然数据），再到原始图形（其中尺寸、材料密度和体积是典型数据）的最广泛应用范围。为了能够处理数据簇，C/C++ 语言提供了形成和操作数据结构的能力。可以通过定义构成结构的变量或“结构成员”（包括变量名和数据类型）在程序中声明数据结构。任何有效的 C++ 数据类型都可以用作结构成员，包括数组和其他结构。对于上面提到的银行账户示例，结构类型 BankAccount 的声明可能如下所示：

```
struct BankAccount
{
    char PersonName[20];
    int AccountNumber;
    double Balance;
    double InterestRate;
}
```

在此例中，结构类型为 BankAccount，结构成员分别是用于姓名的字符串、用于账号的整型变量，以及用于余额和利率的双精度变量。

声明数据结构的功能最初包含在 C 语言中，并仅做少量修改后继续在 C++ 中使用。“对象”和面向对象编程这一非常重要的概念是数据结构概念的直接产物。我们将在熟悉使用结构概念形成和操作数据包的想法后，在第 3 章中更详细地讨论对象。下面的各节将介绍一系列“struct”示例，从简单的加法开始，然后继续处理结构指针和结构数组。

#### 2.5.1 数据结构的第一个示例

我们从 Chap28_StructOne 所示的编程示例开始研究数据结构。在此示例中，我们处理一组需要相加的数字，并使用简单的数据结构在结构类型 AddData 中对其进行描述。然后，结构类型 AddData 用于一个准备加算其包含的数字的函数中。下面表 2.8 中的清单来自 StructOne 项目中的文件 StructOne.cpp。第 04–07 行声明了包含三个名为 Add1、Add2 和 Add3 的双精度变量的结构类型 AddData。请注意，struct 声明的语法包括结构名称，后跟包含结构成员变量声明的花括号。

```
Table 2.8 Listing of StructOne.cpp

01 /*Use of the structure AddData*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06 double Add1, Add2, Add3;
07 };
08 double Sum(struct AddData);
09 void main(void)
10 {
11 double Total;
12 struct AddData Set1;
13 Set1.Add1 = 1.;
14 Set1.Add2 = 2.;
15 Set1.Add3 = 3.;
16 printf ("These are the numbers initialized in "main" :");
17 printf ("%8.2f %8.2f %8.2f", Set1.Add1, Set1.Add2, Set1.Add3);
18 _getch();
```




#### 表 2.8（续）

```c
19 Total = Sum (Set1);
20 _getch();
21 printf ("\n\nThis is the result of the summation.");
22 printf ("\n%8.2f\n", Total);
23 _getch();
24 }
25 double Sum(struct AddData Numbers)
26 {
27 double Result;
28 printf ("\n\nThese are the numbers added in the function \"Sum():");
29 printf ("\n%8.2f %8.2f %8.2f ", Numbers.Add1, Numbers.Add2,
30 Numbers.Add3);
31 Result = Numbers.Add1 + Numbers.Add2 + Numbers.Add3;
32 return (Result);
33 }
```

第 08 行声明了函数 Sum，其设计用于将三个变量相加。Sum 的输入参数显示为结构类型 AddData，Sum 在执行求和后返回的变量类型为 double。我们稍后将讨论 Sum。第 12 行将 Set1 声明为类型 AddData 的结构名称。另请注意，第 13–15 行为 Set1 的三个结构成员变量中的每一个设置了初始值。用于访问结构中某个变量的语法是使用结构名称，后跟一个点或句号（称为“成员访问运算符”），然后是结构成员的名称。例如，第 14 行将 Set1 中的 Add2 变量设置为 2。上述程序的第 17 行显示 Set1 变量的初始化值。在第 17 行的 printf 语句中，每个变量均通过结构名称后跟一个点，然后是结构成员名称来引用。第 19 行将 Set1 传递给函数 Sum，返回值成为 Total，最后在第 22 行显示。

现在来看 Sum 的函数原型，我们在第 25 行看到传递给 Sum 的 AddData 结构被赋予局部名称 Numbers。第 29 和 30 行再次使用语法：结构名称、点、变量名来显示 Add1、Add2 和 Add3。求和在第 31 行执行，Result 当然在第 32 行返回。图 2.8 显示执行后 StructOne 窗口的显示。

![](img/38091df2d0fa8b61e4b8117934be7c84_82_0.png)

图 2.8 StructOne 显示窗口

#### 2.5.2 进一步探索结构 AddData

上一节中的 StructOne 示例介绍了数据结构概念，并使用名为 AddData 的简单结构执行求和操作。本节延续该主题，使用文件夹 Chap29_StructTwo 中可用的 StructTwo 项目。StructTwo.cpp 文件如表 2.9 所示。它再次在第 04–07 行声明类型为 AddData 的结构。在第 08 行，我们看到了函数 Sum 的新声明。在这里，我们利用 C++ 的功能，在结构声明后引用数据结构而无需使用“struct”前缀。

第 08 行中 Sum 的输入参数现在仅显示为“AddData”。另外，在 main() 的第 12 行，Set1 和 Set2 被声明为类型 AddData 的结构。与第 08 行一样，我们再次能够在此语句中省略 struct 前缀。第 13–21 行初始化 Set1，执行求和并显示结果。第 23 行利用将同一类型的两个数据结构相等的功能。在此情况下，第 23 行将 Set2 的各个变量全部设置为与其对应的 Set1 值相等。之后，Set2 的值仍然可以单独寻址和操作，如第 24–26 行所示，其中每个值都乘以 2。Set2 变量在第 28 行显示。

#### 表 2.9（续）

```c
01 /*A Second Example with the Structure AddData*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06     double Add1, Add2, Add3;
07 };
08 double Sum(AddData);
09 void main(void)
10 {
11     double Total;
12     AddData Set1, Set2;
13     Set1.Add1 = 1.;
14     Set1.Add2 = 2.;
15     Set1.Add3 = 3.;
16     printf("This is the first set of numbers initialized in \"main\"):");
17	printf ("\n%8.2f %8.2f %8.2f", Set1.Add1, Set1.Add2, Set1.Add3);
18	_getch();
19	Total = Sum (Set1);
20	printf ("\n\nThis is the result of the first summation:");
21	printf ("\n%8.2f\n", Total);
22	_getch();
23	Set2 = Set1;
24	Set2.Add1 *= 2;
25	Set2.Add2 *= 2;
26	Set2.Add3 *= 2;
27	printf ("\n\nThese are the Set2 numbers from \'main\'");
28	printf ("\n%8.2f %8.2f %8.2f", Set2.Add1, Set2.Add2, Set2.Add3);
29	_getch();
30	Total = Sum (Set2);
31	printf ("\n\nThis is the result of the Set2 summation:");
32	printf ("\n%8.2f\n", Total);
33	_getch();
34	}
35	double Sum(AddData Numbers)
36	{
37	double Result;
38	Result = Numbers.Add1 + Numbers.Add2 + Numbers.Add3;
39	return(Result);
40	}
```

通过在第 30 行将 Set2 传递给函数 Sum 来执行求和，然后在第 32 行显示 Total。最终显示结果如图 2.9 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_84_0.png)

图 2.9 StructTwo 的最终显示

#### 2.5.3 指向结构

指针可以用于表示结构的内存位置，其用法与用于变量和数组的方式大致相同。一旦为特定结构定义了指针，每个作为结构成员的变量都可以通过将指针名称与变量名结合使用来寻址。这在文件夹 Chap2N10_StructPointer 中的表 2.10 所列的 StructPointer.cpp 清单中得到说明。此清单中首次使用指针的迹象出现在第 08 行，即函数 Sum 使用参数 AddData* 进行声明。这意味着，在修订后的形式中，Sum 期望接收一个指针输入，提供其应操作的特定 AddData 结构的地址。在 main() 的第 12 行，声明了 AddData 结构 Set1，AddData 指针 PtrSet1 在第 13 行声明。第 14 行将 PtrSet1 分配为表示 Set1 的内存位置（表示为 &Set1）。

第 15–19 行为 Set1 的变量赋值并显示它们。第 21 行将指针 PtrSet1 传递给函数 Sum 以访问 Set1（顺便说一句，调用 Sum 时可以直接使用表示法 &Set1，因为 &Set1 也可以作为指针）。现在来看第 27–35 行中的 Sum 原型，我们可以在第 27 行的重新声明中看到，函数接收的指针参数被赋予名称 aPointer，以便在函数内使用。数据结构中的每个变量都可以通过使用带有指针名称和“箭头”（由减号和大于号组成）的表达式，后跟感兴趣的变量名称来寻址。例如，aPointer->Add1 引用结构的第一个变量。此表示法直接用于第 31 和 32 行（其中显示变量值）以及第 33 行（其中进行求和）。还应提到，形式 *aPointer.Add1 是指针格式的等效用法，但比箭头格式少见。从 Sum 函数返回后，程序通过在第 24 行显示求和结果来结束。StructPointer 显示的输出如图 2.10 所示。

#### 表 2.10 StructPointer.cpp 清单

```c
01 /*Using a Pointer to Refer to a Structure*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06 double Add1, Add2, Add3;
07 };
08 double Sum(AddData*);
09 void main(void)
10 {
11 double Total;
12 AddData Set1;
13 AddData *PtrSet1;
14 PtrSet1 = &Set1;
15 Set1.Add1 = 2.;
16 Set1.Add2 = 4.;
17 Set1.Add3 = 6.;
18 printf ("These are the numbers initialized in \"main\":");
19 printf ("%8.2f %8.2f %8.2f", Set1.Add1, Set1.Add2, Set1.Add3);
20 getch();
21 Total = Sum (PtrSet1);
22 getch();
23 printf ("\n\nThis is the result of the summation.");
24 printf ("%8.2f\n", Total);
25 getch();
26 }
27 double Sum(AddData* aPointer)
28 {
29 double Result;
30 printf ("\n\nThese are accessed by pointer in the function \"Sum\":");
31 printf ("%8.2f %8.2f %8.2f ", aPointer->Add1, aPointer->Add2,
32 aPointer->Add3);
33 Result = aPointer->Add1 + aPointer->Add2 + aPointer->Add3;
34 return(Result);
35 }
```

![](img/38091df2d0fa8b61e4b8117934be7c84_86_0.png)

图 2.10 StructPointer 结果

#### 2.5.4 结构数组

数据结构概念的使用可以扩展以开发数据结构数组。这意味着一旦建立了结构类型（如前几节中的“AddData”），就可以声明与特定结构类型对应的数组。示例 StructArray 位于文件夹 Chap211_StructArray 中。





本示例说明了开发和使用数据结构数组的过程。表 2.11 包含文件 StructArray.cpp。它通过首先将 "Total" 合并到 AddData，然后展示 AddData 结构的数组如何捕获一系列求和数据和结果，来扩展我们对数据结构类型 AddData 的讨论。第 04–08 行声明了修改后的结构 AddData，包括要相加的三个数字以及生成的 Total。第 09 行接着声明了没有返回值且以 AddData 指针作为输入参数的 Sum 函数。main() 中的第 12 行将 Set[4] 声明为 AddData 类型的结构数组。然后，第 14–17 行为 Set[0] 中的每个变量赋值，包括 Total 的初始值为零。

第 18–31 行中的 for 循环操作整个 Set 数组。for 循环内的第 22–25 行根据 Set[0] 使用的初始值为 Set[1]、Set[2] 和 Set[3] 赋值（注意每组值都依次翻倍）。for 循环的其余部分然后计算每个数据集的求和并显示结果。第 27 行调用

#### 表 2.11 StructArray.cpp 清单

```
01 /*Forming an Array of the AddData Structures*/
02 #include <stdio.h>
03 #include <conio.h>
04 struct AddData
05 {
06 double Add1, Add2, Add3;
07 double Total;
08 };
09 void Sum (AddData*);
10 void main(void)
11 {
12 AddData Set[4];
13 int i;
14 Set[0].Add1 = 1.0;
15 Set[0].Add2 = 2.0;
16 Set[0].Add3 = 3.0;
17 Set[0].Total = 0.0;
18 for (i = 0; i < 4; i++)
19 if (i>0)
20 {
21 {
```

```
22 Set[i] = Set[i-1];
23 Set[i].Add1 = Set[i].Add1 * 2;
24 Set[i].Add2 = Set[i].Add2 * 2;
25 Set[i].Add3 = Set[i].Add3 * 2;
26 }
27 Sum (&Set[i]);
28 printf ("\nFor Data Set %d", i);
29 printf (" the resulting sum is %8.2f\n", Set[i].Total);
30 _getch();
31 }
32 }
33 void Sum(AddData* aPointer)
34 {
35 printf ("\nThese are the numbers added in the function \\Sum\");
36 printf ("%8.2f %8.2f %8.2f ", aPointer->Add1, aPointer->Add2,
37 aPointer->Add3);
38 aPointer->Total=aPointer->Add1+aPointer->Add2+aPointer->Add3;
39 }
```

Sum 函数，并将 AddData 结构的指针传递给它，以便可以对该结构进行求和并确定 Total 的值。查看第 33–39 行中 Sum 函数的原型，请注意函数内 AddData 指针的局部名称为 aPointer（如第 33 行所示）。

第 36 和 37 行使用 "箭头" 表示法显示 Add1、Add2 和 Add3 变量的值。然后在第 38 行再次使用箭头表示法进行求和以获得 Total。函数中不需要 return 语句，因为求和结果保留在 Total 中，Total 现在已作为结构 AddData 的成员包含在内。回到 for 循环中的第 28 和 29 行（在调用 Sum 之后），显示适用于 Set[i] 的标签，并使用 Set[i].Total 表示法显示求和结果。第 30 行要求在 for 循环的每个周期中输入按键，以便浏览数据集。图 2.11 显示了 StructArray 程序的最终显示。

![](img/38091df2d0fa8b61e4b8117934be7c84_89_0.png)

图 2.11 StructArray 的完整输出窗口

### 2.6 练习

- 1. 编写一个程序，使用函数将常数乘以包含五个值的一维数组。向量数组中的初始条目应等于其数组位置 i 值的两倍。程序应允许用户从键盘输入常数的值。你的函数应接受两个参数：常数的值和指向数组的指针。在函数中，每个数组值应替换为乘法后的新值。作为 main() 的输出，显示乘法前的数组、输入的常数值以及乘法后的结果数组。

- 2. 在本程序中，应允许用户从键盘输入五个值，这些值将读入一维数组 Value[5]。创建一个函数，对该数组中的值进行排序，使 Value[0] 包含最大值，Value[4] 包含最小值。该函数应接受一个参数——指向一维数组的指针。函数结束时，应使用排序后的值替换原始数组值。显示用户输入后数组中的值。函数排序后再次显示数组。

- 3. 编写一个程序，使用函数计算两个 4x1 向量的标量或 "点积"。函数参数应为指向每个向量数组的指针。函数应返回标量积。按 main() 中声明的方式初始化向量值。显示两个向量，并以整齐标记的形式显示计算结果。向量 V1 和 V2 的标量积 S 由以下公式给出：

S = \sum_{i=0}^{3} V1[i] \times V2[i]

- 4. 编写一个程序，创建一个 4x4 矩阵并允许输入一个 4x1 向量。你的程序应使用函数将矩阵乘以向量，并将结果返回给 main() 函数。打印输入向量、矩阵和输出向量。在函数之间传递矩阵和向量时仅使用 "指针"。

- 5. 编写一个程序，将行向量乘以矩阵。矩阵应为 4x4，其条目等于行 i 和列 j 值乘积的两倍。你应能从键盘输入 1x4 行向量的条目。你的程序应使用函数将行向量乘以矩阵，并将结果返回给 main()。计算后，显示输入行向量、矩阵和结果输出行向量。在函数之间传递矩阵和行向量时仅使用 "指针"。

## 第 3 章

## 介绍类和对象

C 与 C++ 之间最显著的区别在于将类和对象作为语言的一部分。由于这种面向对象功能是相对于原始 "C" 编程语言的能力 "增量"，因此名称 "C++" 是一个自然的名称（至少在程序员心中是如此），用以指示新语言是 C 的 "增量"。

类的使用是对第 2.5 节中介绍的数据结构概念的直接扩展。然而，除了以结构声明允许的同样方式提供便捷的数据组织之外，类还提供了创建称为 "成员函数" 或 "方法" 的专用函数来处理数据的可能性。虽然这看起来可能是一个相对温和的扩展，但实际上它在计算机编程的本质上造成了哲学转变。在面向对象哲学下，编程的重点从开发编程逻辑的复杂性上退了一步。相反，重点转向理解应用程序数据的本质，以及开发组织和操作数据的功能工具。通过这种面向对象的方法，你会发现，在完成的 C++ 程序中，main() 函数几乎包含了一种为手头应用程序开发的专用语言。

### 3.1 C++ 类的第一个示例

作为类的第一个示例，让我们考虑文件夹 Chap31_Rectangles 中项目的 Rectangles.cpp 文件。这个 "Rectangles" 项目最初作为 "空" 项目创建，Rectangles.cpp 文件作为 "新项" 添加到其中。然后将表 3.1 中显示的代码插入到 Rectangles.cpp 文件中。这完全遵循了我们在第 1 章第 1.3 节中最初用于创建 Hello 项目的过程。

在表 3.1 中，第 04–19 行说明了类声明的一般结构，我们在其中定义了名为 "CRectangles" 的类。该类的目的是处理描述简单矩形形状的数据。代码中的第 07 行声明了变量 m_length 和 m_width，它们可以称为 "数据成员"、"实例变量"，也可以称为 "成员变量"。术语 "成员变量" 在 Windows 编程中非常常用，我们将在此处使用它。一般来说，成员变量旨在定义类可以描述的对象的本质。在本矩形类中，成员变量 m_length 和 m_width 为我们的示例程序提供了足够的描述。它们当然代表矩形的长度和宽度。将类名以 "C" 开头，并使用 "m_" 作为成员变量前缀的约定是一种常见做法，它可以立即在程序代码中识别类名和成员变量。在处理大型程序时，此约定可能很有帮助。我们将在本章以及本书的大部分内容中遵循此约定。

第 09–18 行声明了 CRectangles 类的 "成员函数"，分别为 CRectangles、ShowSpecs 和 ShowArea。这些也被称为 "方法"，但主要是在其他面向对象语言中。我们将在本书的讨论中使用 "函数" 这一术语。表 3.1 中还包含了每个成员函数的原型。这些成员函数专门为该类设计。第一个成员函数，即第 09–11 行中的 CRectangles，被称为 "构造函数"。每个类都必须有一个与类名相同的函数。名义上，此函数用于构造对象，即定义对象成员的值


根据接收到的参数值设置变量。当然，第 10 行和第 11 行定义的是矩形成员变量。然而，构造函数不需要实际指定任何成员变量的值，实际上可能根本没有任何输入参数。在这种情况下，它被称为“空”构造函数。CRectangles 类的其他成员函数在第 12–18 行声明和定义。这些函数旨在执行与类相关的特定操作，通常使用成员变量。例如，ShowSpecs 函数仅显示矩形的长度和宽度。ShowArea 函数使用成员变量进行计算，并显示矩形面积。

第 06 行的术语“private”和第 08 行的术语“public”指的是成员变量和/或成员函数的可访问性。公有成员变量或成员函数可以从程序的任何位置访问。私有变量或函数不能从类外部访问。还可以声明“protected”状态，它不允许一般访问，但允许从派生类访问（关于这一点在第 3.5 节中会稍作介绍）。私有状态是默认状态，如果未进行状态声明，则自动生效。

在构造函数 CRectangles（第 09–11 行）中，两个双精度输入变量在参数列表中被赋予局部名称“l”和“w”。然后，在 Table 3.1 的第 10 行和第 11 行中，这些变量直接用于设置正在定义的矩形对象的两个成员变量 m_length 和 m_width 的值。ShowSpecs 和 ShowArea 是专为 CRectangles 类的对象设计的成员函数，并使用成员变量值对 CRectangles 类的对象进行计算和操作。在第 12–14 行中定义的 ShowSpecs 函数可以访问 CRectangles 成员变量，因为它是该类的成员函数。它仅带有适当标签显示 m_length 和 m_width 变量的值。第 15–18 行的 ShowArea 函数使用成员变量 m_length 和 m_width 计算并显示矩形面积。请注意，每个函数都在其自己的括号集内定义，而整个 CRectangles 类在括号内声明（在第 05 行和第 19 行），后跟一个分号（第 19 行）。

矩形程序的 main() 函数显示在 Table 3.1 的第 20–32 行。它在第 22 行和第 23 行分别声明并设置长度和宽度变量的特定值，分别为 300 和 150。第 24 行和第 25 行使用 C++ 语法，通过使用对象名称和所需参数值调用 CRectangles 构造函数来声明两个不同的矩形对象。第 24 行定义对象 Rectangle1 的尺寸为 300 乘 150。第 25 行定义对象 Rectangle2 的尺寸为 150 乘 75。第 26 行和第 27 行使用对象名称、“成员访问运算符”（即句点）然后是函数名称来激活 Rectangle1 对象的成员函数。在第 26 行中，调用函数 ShowSpecs 并使用 Rectangle1 的成员变量显示其规格。同样，第 27 行调用函数 ShowArea 来计算并显示 Rectangle1 的面积。按下一个键后（第 28 行），第 29 行和第 30 行将相同的成员函数应用于 Rectangle2。矩形程序完全执行后的显示结果如 Figure 3.1 所示。

### 3.2 矩形程序的变体

文件夹 Chap32_RectanglesEC 中的项目包含矩形程序的一个版本，其中有几个显著的变体。在查看 Table 3.2 中显示的文件 RectanglesEC.cpp 时，首先应该注意到，类声明在第 04 至 13 行进行，而没有立即包含类原型。这是定义类的常见方式，特别是对于更复杂的程序。在这种形式下，类的性质及其各种函数可以在类声明中紧凑地看到。然后，在类声明之后，呈现函数原型。在此情况下，原型在第 14–28 行。请注意，这种格式在每个原型的开头重新声明函数时同时使用类名和函数名。类名与函数名之间使用双冒号，如 Table 3.2 的第 14、15、18、21 和 25 行所示。

该程序还引入了空构造函数的概念。使用第 14 行所示的空构造函数时，不需要输入参数，构造函数本身不包含任何操作，并且类的成员变量未初始化。在此程序中，构造函数在第 08 行声明且没有参数，并在第 14 行进行原型声明，通常用于包含函数语句的两个花括号之间什么也没有（显然它是“空”的）。空构造函数很方便，因为它允许以简单的一行代码声明对象，并且没有参数，就像声明普通变量一样。可以以“重载”形式使用多个构造函数。使用这种方法，相同的函数名可以与不同的参数列表一起使用。进行函数调用时，将根据函数调用中使用的参数列表选择适当的函数形式。为了清晰起见，我们将在示例程序中不使用重载函数。

Table 3.2 展示了使用函数 DefineRectangle 来充当非正式构造函数，并在程序其余部分需要时定义矩形对象。DefineRectangle 函数在第 09 行声明，并在第 15–17 行进行原型声明，它只是将成员变量 m_length 和 m_width 设置为输入参数的值，就像前一个示例中的原始构造函数一样。

程序 RectanglesEC 的操作可以在 Table 3.2 的第 29–45 行的 main() 中看到。Rectangle1 和 Rectangle2 的声明

### Table 3.1 Rectangles.cpp 清单

```cpp
/* This is the file Rectangles.cpp */
#include <stdio.h>
#include <conio.h>
class CRectangles
{
private:
double m_length, m_width;
public:
CRectangles (double l, double w) {
m_length = l;
m_width = w;
}
void ShowSpecs(void) {
printf("\n\nThis Rectangle has length = %8.2f", m_length);
printf("\n and width = %8.2f", m_width);
}
void ShowArea(void) {
double area;
area = m_length*m_width;
printf("\n Rectangle Area = %8.2f\n",area);
};
void main (void)
{
double length = 300;
double width = 150;
CRectangles Rectangle1 (length, width);
CRectangles Rectangle2 (length/2, width/2);
Rectangle1.ShowSpecs();
Rectangle1.ShowArea();
_getch();
Rectangle2.ShowSpecs();
Rectangle2.ShowArea();
_getch();
}
```

### Table 3.2 Rectangles.cpp 清单

```cpp
01 /* This is the file RectanglesEC.cpp */
02 #include <stdafx.h>
03 #include <conio.h>
04 class CRectangles
05 {
06     double m_length, m_width;
07     public:
08     CRectangles(void);
09     void DefineRectangle(double,double);
10     void ShowSpecs(void);
11     void ShowArea(void);
12     void ShowPerim(void);
13 };
14 CRectangles::CRectangles() { }
15 void CRectangles::DefineRectangle(double l, double w) {
16     m_length = l;
17     m_width = w;
18     void CRectangles::ShowSpecs() {
19     printf("\n\n This Rectangle has length = %8.2f", m_length);
20     printf("\n and width = %8.2f", m_width); }
21     void CRectangles::ShowArea() {
22     double area;
23     area = m_length*m_width;
24     printf("\n Rectangle Area = %8.2f",area); }
25     void CRectangles::ShowPerim() {
26     double perim;
```

### Table 3.2（续）

| 27 | perim = 2*m_length+2*m_width; |
| 28 | printf("Rectangle Perimeter = %8.2f\n",perim); } |
| 29 | void main (void) |
| 30 | { |
| 31 | CRectangles Rectangle1; |
| 32 | CRectangles Rectangle2; |
| 33 | double length = 300; |
| 34 | double width = 150; |
| 35 | Rectangle1.DefineRectangle (length, width); |
| 36 | Rectangle2.DefineRectangle (length/2, width/2); |
| 37 | Rectangle1.ShowSpecs(); |
| 38 | Rectangle1.ShowArea(); |
| 39 | Rectangle1.ShowPerim(); |
| 40 | _getch(); |
| 41 | Rectangle2.ShowSpecs(); |
| 42 | Rectangle2.ShowArea(); |
| 43 | Rectangle2.ShowPerim(); |
| 44 | _getch(); |
| 45 | } |




现在看起来就像第 31 行和第 32 行的变量声明。在第 35 行和第 36 行，这些对象通过使用 DefineRectangle 函数被具体定义。程序的其余部分显示每个矩形的规格、面积以及周长。名为 ShowPerim 的新函数已在第 12 行声明。它在第 25–28 行中有原型声明，并计算和显示矩形周长。它在 main() 的第 39 行和第 43 行中应用。请注意，第 06 行中成员变量的声明利用了数据成员的默认私有状态，并未具体定义其状态。最后，请注意所有成员函数都已声明为公有。由于我们计划从 main() 访问每个函数，只有当它们是公有时才能做到这一点。

当你进入文件夹 Chap32_RectanglesEC 并生成并执行此项目时，你应预期结果将非常类似于图 3.1 所示，只是增加了周长信息。

### 3.3 使用独立文件

在开发较大程序时，通常使用独立文件来对程序代码进行模块化组织。使用 C++ 类实现此目的的一种方法是将类声明和成员函数原型移至单独的文件。为了说明这一点，我们采用当前的矩形示例程序并对其进行重新排列，使其拥有独立文件。这种新安排现在包含在文件夹 Chap33_RectanglesSF 中，其中头文件 RectanglesSF.h 已用于类 CRectangles。此类头文件可以在 Visual C++ 项目中通过单击“文件” > “添加新项”来创建。当“添加新项”窗口出现（类似于图 1.5）时，窗口左侧应高亮显示“Visual C++”，右侧应为“头文件 (.h)”。然后可以输入所需的文件名（在此例中为 RectanglesSF），无需扩展名（因为默认为“.h”），接着单击“添加”按钮。“添加新项”窗口随后关闭，新文件的空间将出现在 Visual Studio 的“编辑”窗口中，以便可以将文本键入文件（或剪切并粘贴）。

表 3.3 RectanglesSF.h 清单

```
01 /* This is the header file RectanglesSF.h */
02 #include <stdio.h>
03 #include "conio.h"
04 class CRectangles
05 {
06 double m_length, m_width;
07 public:
08 CRectangles() {}
09 DefineRectangle(double l, double w) {
10 m_length = l;
11 m_width = w;
12 }
13 ShowSpecs() {
14 printf("\n\n\n This Rectangle has length = %8.2f", m_length);
15 printf("\n and width = %8.2f\n", m_width);
16 }
17 ShowArea() {
18 double area;
19 area = m_length*m_width;
20 printf("\n Rectangle Area = %8.2f \n",area);
21 }
22 ShowPerim() {
23 double perim;
24 perim = 2*m_length+2*m_width;
25 printf("\n Rectangle Perimeter = %8.2f \n",perim);
26 }
27 };
```

我们的 RectanglesSF.h 文件如表 3.3 所示。请注意，它以第 02 行和第 03 行中针对 stdio.h 和 conio.h 的“包含”语句开头。然后在第 04–23 行中完成包含函数原型的完整类声明。类声明的最后一个右括号和结束分号位于第 23 行。

程序文件 RectanglesSF.cpp 如表 3.4 所示，现在仅包含最重要的程序代码，主要使用 Rectangles 类的成员函数。请注意，它以第 02 行中的“包含”语句开头，以将头文件与程序文件关联。然后函数 main() 包含在第 03–17 行中，与上面第 3.2 节中的 main() 非常相似。

我们将使用此 RectanglesSF 项目来探讨 Visual C++ 开发环境的几个功能，用于探索和操作项目代码。通过双击文件 RectanglesSF.sln 将 Chap33_RectanglesSF 中包含的项目加载到 Visual C++ 中。加载后，单击“解决方案资源管理器”选项卡或“视图” > “解决方案资源管理器”，将解决方案资源管理器放置在工作区域中。你应该会看到一个带有标签 "RectanglesSF" 的文件夹符号，前面有一个 ">" 符号。单击 ">" 可让你查看可用文件，包括源文件、头文件和资源文件。你还应该看到文件夹上的 ">" 符号。单击每个 ">" 符号将显示“源”下的 RectanglesSF.cpp 文件标签和“头文件”下的 RectanglesSF.h 标签。此程序在“资源”下不会找到任何文件。“外部依赖项”下的文件已由开发环境自动包含。对于显示的每个文件，双击特定文件标签将把单个文件带入“编辑”窗口，准备好进行查看和编辑。解决方案资源管理器窗口以未锁定形式显示在图 3.2 的左侧。

如果你现在单击“类视图”选项卡或“视图” > “类视图”，你将在工作区域中找到类视图窗口。你应该会看到一个“RectanglesSF”标签，以及“全局函数和变量”的标准标签——单击该标签以查看出现的内容。现在，如果你单击 CRectangles 的标签，你应该会看到所有类成员（包括成员变量和成员函数）出现在类视图窗口的下半部分，如图 3.2 右侧所示。请注意，“锁定符号”出现在私有成员变量上以指示其状态。还要注意，双击任何成员函数或变量都会将“编辑”窗口中的光标移动到显示你单击的数据成员声明或成员函数定义的代码行。如果需要，还会在“编辑”窗口中更改文件以显示相应的程序行。在类视图窗口中单击成员函数和变量，为在更复杂的项目中查看和编辑代码提供了非常方便的工具。

当你生成并执行 RectanglesSF 时，生成的显示窗口应如图 3.3 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_101_0.png)

图 3.2 RectanglesSF 的解决方案资源管理器和类视图窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_102_0.png)

图 3.3 执行后的 RectanglesSF 显示

#### 3.3.1 独立文件的另一种安排

上面讨论的 RectanglesSF 项目展示了使用头文件来帮助组织面向对象程序的方法，即将类定义和成员函数与包含程序 main() 函数的文件分开。包含在 Chap34_RectanglesSF2 中的项目将这一想法更进一步。它不使用两个文件，而是使用三个文件。文件 RectanglesSF2.h 包含类 Rectangles 的声明，但不包含成员函数原型。函数原型在 Functions.cpp 中描述，而只有函数 main() 出现在文件 RectanglesSF2.cpp 中。

图 3.4 显示了 RectanglesSF2 项目中包含的文件。请注意，文件 RectanglesSF2.h、Functions.cpp 和 RectanglesSF2.cpp 现在出现在项目文件夹中。还要注意，.sdf 显然是最大的文件，并且请记住，如果文件空间是问题，可以将其删除。当项目再次由 Visual Studio 打开时，它将被重新创建。当然，要自行探索各个项目文件，请单击 RectanglesSF2.sln 文件将项目带入 Visual Studio 环境。使用解决方案资源管理器窗口查看各个文件。使用类视图窗口浏览类成员——包括成员函数和变量。请注意，在类视图中右键单击成员函数可让你移动到函数声明或函数定义。编译并执行此程序后，你会发现它的运行方式与上面描述的 RectanglesSF 程序非常相似，并且其输出窗口与图 3.3 几乎相同。

| 名称 | 大小 | 类型 |
| :--- | :--- | :--- |
| Functions.cpp | 1 KB | CPP 文件 |
| RectanglesSF2.cpp | 1 KB | CPP 文件 |
| RectanglesSF2.h | 1 KB | H 文件 |
| RectanglesSF2.sdf | 1,920 KB | SQL Server Compact ... |
| RectanglesSF2.sln | 1 KB | Microsoft Visual Studi... |
| RectanglesSF2.v12.suo | 25 KB | Visual Studio 解决方案... |
| RectanglesSF2.vcxproj | 4 KB | VCXPROJ 文件 |
| RectanglesSF2.vcxproj.filters | 2 KB | VC++ 项目筛选器 F... |

图 3.4 项目 RectanglesSF2 中的文件





### 3.4 多个类

开发包含大量类的程序非常自然，尤其是在 Windows 应用程序中。接下来的示例是理解多类项目的第一步。你可以在文件夹 Chap35_TwoDobjs 中找到它，并通过单击解决方案文件 TwoDobjs.sln 将其导入 Visual Studio。它包含项目 TwoDobjs，该项目拥有两个独立的类，分别用于两种不同类型的几何对象。这里的类是独立定义并独立使用的。表 3.5 中的清单对应头文件 TwoDobjs.h，其中包含两个类的声明——我们原来的矩形类 CRectangles 和一个用于圆的额外类 CCircles。CRectangles 在第 04–12 行声明。新的 CCircles 类在第 13–21 行声明。它只有一个数据成员 m_diameter，默认为私有。它还具有成员

### 表 3.5 TwoDobjs.h 清单

| 01 | /* This is the file TwoDobjs.h */ |
| 02 | #include <stdio.h> |
| 03 | #include <conio.h> |
| 04 | class CRectangles |
| 05 | { |
| 06 | double m_length, m_width; |
| 07 | public: |
| 08 | CRectangles(double l, double w); |
| 09 | void ShowSpecs(); |
| 10 | void ShowArea(); |
| 11 | void ShowPerim(); |
| 12 | }; |
| 13 | class CCircles |
| 14 | { |
| 15 | double m_diameter; |
| 16 | public: |
| 17 | CCircles(double d); |
| 18 | void ShowSpecs(); |
| 19 | void ShowArea(); |
| 20 | void ShowPerim(); |
| 21 | }; |

用于显示对象规格（第 18 行）、计算并显示面积（第 19 行）和周长（第 20 行）的成员函数。虽然这些成员函数可能与 CRectangles 的函数同名，但它们显然是不同的函数。你可以轻松地在文件 Functions.cpp（表 3.6）中看到 CRectangles 和 CCircles 的函数原型。

### 表 3.6 Functions.cpp 清单

```cpp
/* This is the file Functions.cpp */
#include "TwoDobjs.h"
CRectangles::CRectangles (double l, double w) {
    m_length = l;
    m_width = w;
}
void CRectangles::ShowSpecs() {
    printf("\nThis Rectangle has length = %8.2f", m_length);
    printf("\n and width = %8.2f\n", m_width);
}
void CRectangles::ShowArea() {
    double area;
    area = m_length*m_width;
    printf("\n Rectangle Area = %8.2f\n",area);
}
void CRectangles::ShowPerim() {
    double perim;
    perim = 2*m_length+2*m_width;
    printf("\n Rectangle Perimeter = %8.2f\n",perim);
}
CCircles::CCircles (double d) {
    m_diameter = d;
}
void CCircles::ShowSpecs() {
    printf("\n\nThis Circle has diameter = %8.2f\n",m_diameter);
}
void CCircles::ShowArea() {
    double area;
    area = 3.14158*(m_diameter*m_diameter)/4.;
    printf("\n Circle Area = %8.2f\n",area);
}
void CCircles::ShowPerim() {
    double perim;
    perim = 3.14158*m_diameter;
    printf("\n Circle Circumference = %8.2f\n",perim);
}
```

TwoDobjs 项目的 Functions.cpp 文件包含 CRectangles 构造函数（第 03–05 行），我们之前在第 3.1 节中见过它。CRectangles 的其他成员函数在第 06–16 行，形式与之前见过的相同。包含 main() 的文件 TwoDobjs.cpp 位于 TwoDobjs 项目文件夹中，如表 3.7 所示。

### 表 3.7 TwoDobjs.cpp 清单

```cpp
/* This is the file TwoDobjs.cpp */
#include "TwoDobjs.h"
void main (void)
{
   double l = 300;
   double w = 150;
   double d = 200;
   CRectangles Rectangle1 (l,w);
   Rectangle1.ShowSpecs();
   Rectangle1.ShowArea();
   Rectangle1.ShowPerim();
   CCircles Circ1 (d);
   Circ1.ShowSpecs();
   Circ1.ShowArea();
   Circ1.ShowPerim();
   _getch();
}
```

CCircles 成员函数旨在处理圆几何。第 17 和 18 行中的 CCircles 构造函数只是将 m_diameter 值设置为输入参数 d。第 19 和 20 行中的 CCircles::ShowSpecs 函数输出圆的直径。第 21–24 行的 ShowArea 函数计算面积并显示它。第 25–28 行的 ShowPerim 函数计算周长并显示它。请注意，表 3.6 文件中的函数原型都在重新声明函数时使用类名，以便每个函数都被唯一标识。

头文件的包含语句出现在第 02 行。文件的其余部分包含函数 main()，主要由对 CRectangles 和 CCircles 成员函数的调用组成。在第 08 行，Rectangle1 被声明为 CRectangles 类的对象，并赋予长度和宽度。在第 12 行，Circ1 被声明为 CCircles 类的对象，并赋予直径。在第 09–11 行，显示 Rectangle1 的规格、面积和周长。在第 13–15 行，为 Circ1 显示相同的信息。

![](img/38091df2d0fa8b61e4b8117934be7c84_107_0.png)

图 3.5 TwoDobjs 显示

当然，同名函数的行为不同，因为它们作用于两个不同类的对象。CRectangles 类的对象调用 CRectangles 成员函数，CCircles 类的对象调用其成员函数。图 3.5 显示了程序执行后的 TwoDobjs 窗口。

### 3.5 派生类示例

相互关联的类在组织计算机程序方面提供了很大的灵活性和优势，并允许类之间共享和协调成员变量和成员函数。当我们在第 4 章开始开发 Windows 程序时，你将看到许多这些思想的示例。目前，让我们考虑一个使用基类和派生类的初始示例，并说明“虚函数”的概念。在此情况下，我们回到矩形和圆，认识到它们是两个不同的二维几何对象。这个示例演示了一种程序组织方式，允许将它们作为矩形对象和圆对象独立处理，或以统一的方式作为“TwoDobjs”处理。

该项目包含在文件夹 Chap36_TwoObjectsVIRT 中，头文件 TwoDobjectsVIRT.h 定义了如表 3.8 所示的类结构。文件以第 04–10 行中名为 CTwoDobjects 的基类的类声明开头。类 CRectangles 和 CCircles 被视为从 CTwoDobjects 类派生的类。在此情况下，CTwoDobjects 类本身没有成员变量。但它具有在第 07–09 行声明为“虚函数”并定义为“空”的成员函数。CRectangles 类的声明在第 11–19 行。第 11 行的语法表明 CRectangles 类是从 CTwoDobjects 类派生的，而

### 表 3.8 TwoDobjectsVIRT.h 清单

```cpp
01 /* This is the file TwoDobjectsVIRT.h */
02 #include <stdio.h>
03 #include <conio.h>
04 class CTwoDobjects
05 {
06 public:
07 virtual void ShowSpecs(void) = 0;
08 virtual void ShowArea(void) = 0;
09 virtual void ShowPerim(void) = 0;
10 };
11 class CRectangles:public CTwoDobjects
12 {
13 double m_length, m_width;
14 public:
15 CRectangles(double l, double w);
16 virtual void ShowSpecs();
17 virtual void ShowArea();
18 virtual void ShowPerim();
19 };
20 class CCircles:public CTwoDobjects
21 {
22 double m_diameter;
23 public:
24 CCircles(double d);
25 virtual void ShowSpecs();
26 virtual void ShowArea();
27 virtual void ShowPerim();
28 };
```

第 11 行的术语“public”表明类之间的关系允许相互访问成员函数和成员变量。矩形的成员变量在第 13 行。CCircles 类的声明在第 20–28 行中非常相似。第 20 行表明 CCircles 是从 CTwoDobjects 派生的。第 22 行声明其成员变量。

CRectangles 和 CCircles 的成员函数分别在第 15–18 行和第 24–27 行声明。它们使用与类 CTwoDobjects 的成员函数相同的名称，并且函数再次声明为“虚函数”。使用虚函数允许特殊

### 表 3.9 TwoDobjsVIRTCpp 清单

| 行 | 代码 |
|------|------|
| 01 | /* This is the file TwoDobjsVIRTCpp */ |
| 02 | #include "TwoDobjsVIRT.h" |
| 03 | |
| 04 | void main (void) |
| 05 | { |
| 06 | double l = 300; |
| 07 | double w = 150; |
| 08 | double d = 200; |
| 09 | CRectangles Rectangle1 (l,w); |
| 10 | CCircles Circ1 (d); |
| 11 | Rectangle1.ShowSpecs(); |
| 12 | Rectangle1.ShowArea(); |
| 13 | Rectangle1.ShowPerim(); |
| 14 | Circ1.ShowSpecs(); |
| 15 | Circ1.ShowArea(); |
| 16 | Circ1.ShowPerim(); |
| 17 | _getch(); |
| 18 | CTwoDobjects* PObj1; |
| 19 | CTwoDobjects* PObj2; |
| 20 | PObj1 = &Rectangle1; |
| 21 | PObj2 = &Circ1; |
| 22 | PObj1->ShowSpecs(); |
| 23 | PObj1->ShowArea(); |
| 24 | PObj1->ShowPerim(); |
| 25 | PObj2->ShowSpecs(); |
| 26 | PObj2->ShowArea(); |
| 27 | PObj2->ShowPerim(); |
| 28 | _getch(); |





派生类对象的处理。在这种情况下，当处理从 CTwoDobjs 基类派生的对象时，它可以根据对象是矩形还是圆形自动定向到适当的成员函数。这种行为被称为“多态”，是派生类的一个关键特性。

本 TwoDobjsVIRT 项目的 Functions.cpp 文件与上一节表 3.6 中所示的 TwoDobjects 项目的函数文件相同。包含本项目 main() 的文件是 TwoDobjectsVIRT.cpp。如表 3.9 所示，从第 02 行的头文件包含语句开始。第 05–07 行设置尺寸值。与前面的示例一样，第 08 行和第 09 行使用普通构造函数及其尺寸来描述对象 Rectangle1 和 Circ1。第 10–15 行随后显示 Rectangle1 和 Circ1 对象及其特性，表明派生类成员函数可以以正常方式直接使用。

![](img/38091df2d0fa8b61e4b8117934be7c84_110_0.png)

图 3.6 TwoDobjsVIRT 完全执行后的窗口

虚函数提供的附加功能由表 3.9 中第 17–26 行的代码指示。在第 16 行的 _getch() 之后，第 17 行和第 18 行声明指针 PtrObj1 和 PtrObj2，用于 CTwoDobjs 类的对象。在下一行（第 19 行和第 20 行），这些指针分别被设置为 Rectangle1 和 Circle1 的地址。第 21–23 行随后使用指针 PtrObj1 为第一个对象（Rectangle1）调用 ShowSpecs、ShowArea 和 ShowPerim 函数。虚函数允许调用这些函数的适当版本。在这种情况下，Rectangle1 的特性被正确显示，如图 3.6 所示。第 24–26 行使用指针 PtrObj2 为其对象调用 ShowSpecs、ShowArea 和 ShowPerim。这次，CCircle 类的成员函数被自动应用，并显示 Circle1 的值（同样，参见图 3.6）。

#### 3.5.1 将指针数组与派生类一起使用

上文第 3.5 节说明了如何对一组相关对象进行处理，并针对每种对象类型给予特殊处理。使用指针数组有助于自动化此过程，文件夹 Chap37_TwoDobjsPTR 中的项目提供了为此目的使用指针的示例。单击 TwoDobjsPTR.sln 文件并探索该项目。你应该会注意到

#### 表 3.10 TwoDobjsPTR.cpp 清单

| 行号 | 代码 |
|------|------|
| 01 | /* This is the file TwoDobjsPTR.cpp */ |
| 02 | #include "TwoDobjsPTR.h" |
| 03 | |
| 04 | void main( void ) |
| 05 | { |
| 06 | double l = 300; |
| 07 | double w = 150; |
| 08 | double d = 200; |
| 09 | CTwoDobjs* ObjPointer[4]; |
| 10 | CRectangles Rectangle1( 1,w); |
| 11 | CRectangles Rectangle2( l/2,w/2); |
| 12 | CCircles Circle1( d); |
| 13 | CCircles SmCirc(d/3); |
| 14 | ObjPointer[0] = &Rectangle1; |
| 15 | ObjPointer[1] = &Circle1; |
| 16 | ObjPointer[2] = &Rectangle2; |
| 17 | ObjPointer[3] = &SmCirc; |
| 18 | for (int i = 0; i < 4; i++) { |
| 19 | ObjPointer[i]->ShowSpecs(); |
| 20 | ObjPointer[i]->ShowArea(); |
| 21 | ObjPointer[i]->ShowPerim(); |
| 22 | } |
| 23 | _getch(); |
| 24 | } |

头文件 TwoDobjsPTR.h 与第 3.5 节刚刚讨论的项目 TwoDobjsVIRT 的头文件相同。同样，Functions.cpp 文件也等同于第 3.4 节和第 3.5 节的函数文件，只是有微小的标签更改。

TwoDobjsPTR.cpp 文件与前面的示例相比有了相当大的变化，如表 3.10 所示。在 main() 函数中，初始化尺寸变量后，第 08 行将 ObjPointer 声明为 CTwoDobjs 类的指针数组。第 09–12 行创建对象 Rectangle1、Rectangle2、Circle1 和 SmCirc。然后，第 13–16 行将 ObjPointer 条目设置为各个对象的地址。最后，第 17–21 行的 for 循环遍历四个对象，显示规格、面积和周长。相应的矩形或圆形函数应用于每个 2D 对象。执行后，显示窗口如图 3.7 所示。

虚函数概念在许多高级编程应用中非常有用。在使用 MFC 应用程序进行 Windows 编程时，你可能会经常看到编程过程中自动生成虚函数。你可能不需要自己编写此类函数，但应该熟悉该概念。当我们考虑触摸屏编程和手势函数时，虚函数在第 10 章和第 11 章中尤其会发挥作用。

![](img/38091df2d0fa8b61e4b8117934be7c84_113_0.png)

图 3.7 TwoDobjsPTR 的显示

### 3.6 模拟文档/视图架构

在第 4 章中，我们将开始使用 Visual C++ 进行 Windows 应用程序编程。Windows 编程涉及大量细节。这些细节中的大部分涉及使用内置于 Visual Studio 开发环境中的函数和组织，并通常由“应用程序向导”在 Microsoft Foundation Classes 中进行管理和编程。程序创建所需的编程技能取决于对环境及其工作原理的理解。

在 MFC 应用程序中为 Windows 进行编程是开发复杂 Windows 程序并利用 Visual C++ 提供的广泛功能的最现实方式。当我们在下一章开始使用 MFC 应用程序时，你会发现大部分程序

会自动为你编写，你的编程工作是将代码插入到正确的位置，以创建满足你需求的程序。此过程最基本的部分是理解 MFC 应用程序中提供的基本组织，即文档/视图架构。此组织的一个关键特性是，数据被视为“文档”的一部分，而文档内数据的存储和操作被视为与文档的显示分开。提供了一个“文档”类用于存储和操作文档中的数据。同时，提供了一个“视图”类用于显示文档并在程序运行时处理与用户的交互。你的大部分 Windows 编程工作都将在这两个类中进行。

本节其余部分包含一系列简单的模拟，以说明文档/视图架构的基本思想。我们将使用与前面部分相同的 C++ 编程技术和 Visual C++ 的控制台应用程序格式。但我们现在将使用它们来介绍文档/视图概念，然后再进入使用 MFC 应用程序进行 Windows 编程。

#### 3.6.1 DocView 项目

“DocView”是我们的第一个模拟项目，位于文件夹 Chap38_DocView 中。其头文件 DocView.h 如表 3.11 所示，声明了每个类。此处的文档类是 CDocStore，旨在处理包含程序数据的“文档”对象。该类在第 04–12 行中声明，专为简单的物理问题而设计：物体以恒定加速度在一定总时间内加速。恒定加速度和总时间变量的值是本问题中的“给定”项。我们还考虑对某些结果感兴趣——即时间段结束时物体的最终速度和最终位置。

在表 3.11 中，给定的加速度水平和给定的总时间表示为在 CDocStore 中创建的成员变量，作为本文档的“输入”。计算结果也表示为 CDocStore 中对应最终速度和最终位置的成员变量。在此形式中，每个声明为对象的文档都将获得输入成员变量，结果成员变量将被计算。请注意，所有成员变量均已声明为公有。在此情况下，这种安排很有用，因为显示操作将由单独的查看类中的函数执行，该函数需要访问 CDocStore 成员变量。

#### 表 3.11 DocView.h 清单

| 行号 | 代码 |
|------|------|
| 01 | /* This is the file DocView.h */ |
| 02 | #include <stdio.h> |
| 03 | #include <conio.h> |
| 04 | class CDocStore |
| 05 | { |
| 06 | public: |
| 07 | double m_Acceleration, m_TotalTime; |
| 08 | double m_FinalVelocity, m_FinalPosition; |
| 09 | private: |
| 10 | CDocStore (); |
| 11 | void UpDateDoc(double, double); |
| 12 | }; |
| 13 | class CDocView |
| 14 | { |
| 15 | public: |
| 16 | CDocView (); |
| 17 | void DisplayDoc(CDocStore); |
| 18 | }; |

CDocStore 类的构造函数在表 3.11 的第 10 行中声明，不带输入参数。此外，第 11 行还声明了一个名为 UpDateDoc 的成员函数。正如你将看到的，UpDateDoc 函数充当构造函数，其中给定的问题变量被定义并存储为成员变量。然后使用它们来计算结果的成员变量以完成文档。本项目中的查看类在第 13–18 行中声明，名为 CDocView。它不需要任何成员变量，因为它在本项目中的目的是显示而不是存储。其成员函数 DisplayDoc（在第 17 行声明）将向用户显示文档中的数据。请注意，DisplayDoc 期望



#### 表 3.12 Functions.cpp 清单

```
/* This is the file Functions.cpp */
#include "DocView.h"
CDocStore::CDocStore() {
    m_Acceleration = 0.;
    m_TotalTime = 0.;
    m_FinalVelocity = 0.;
    m_FinalPosition = 0.;
}
void CDocStore::UpdateDoc(double a, double t) {
    m_Acceleration = a;
    m_TotalTime = t;
    m_FinalVelocity = m_Acceleration*m_TotalTime;
    m_FinalPosition=m_Acceleration*m_TotalTime*m_TotalTime/2.;
}
CDocView::CDocView( );
void CDocView::DisplayDoc(CDocStore DocName) {
    double Out1 = DocName.m_Acceleration;
    double Out2 = DocName.m_TotalTime;
    double Out3 = DocName.m_FinalVelocity;
    double Out4 = DocName.m_FinalPosition;
    printf("Starting with zero initial velocity and position");
    printf("Constant acceleration level = %6.2f m",Out1);
    printf("Total acceleration time = %6.2f s",Out2);
    printf("Final velocity = %6.2f",Out3);
    printf("Final position = %6.2f m",Out4);
}
```

接收一个 CDocStore 类的对象作为参数——这样它就知道要显示的数据所在的文档名称，并能够访问这些数据。

让我们来看看包含在文件 Functions.cpp 中并如表 3.12 所示的 DocView 项目的函数原型。文档构造函数显示在第 03–07 行。如第 03 行所示，它具有一个空的输入参数列表。但是，它确实将所有成员变量初始化为零。这样做可能是可取的，以便这些变量的存储空间不会被任意值填充。UpdateDoc 成员函数在第 08–12 行中重新声明并原型化。如您所见，此函数接收给定的加速度级别和总时间。它将加速度和总时间的成员变量设置为等于函数输入值。然后，它还根据第 11 和 12 行所示的著名物理方程计算最终速度和最终位置成员变量。

现在考虑 CDocView 查看类。首先，在第 13 行，请注意其构造函数为空，且没有要设置的成员变量。函数 DisplayDoc 在第 14–23 行中重新声明并原型化。这是实际“显示” CDocStore 成员变量的函数。在此函数中，第 15–18 行通过寻址文档来获取四个输出变量的值。这些输出变量中的每一个都代表存储在 CDocStore 类文档对象中的一个成员变量。如第 14 行的重新声明所示，DocName 用于引用 DisplayDoc 函数中的文档对象。您可以在第 15–18 行中看到这一点，其中每个成员变量都被寻址。输出连同一些简单的标签，由 DisplayDoc 函数第 19–23 行中的 printf 语句显示。

在表 3.11 和 3.12 中，我们分别描述了名为 CDocStore 和 CDocView 的模拟文档和视图类。基于这些类的项目依赖于文件夹 Chap38_DocView 中的文件 DocView.cpp。该文件包含项目的 main() 函数，如表 3.13 所示。它使用 CDocStore 和 CDocView 类来执行程序操作。在第 07 行的简单声明语句中，“aDocument”被声明为 CDocStore 类的一个对象。之所以可以进行此简单声明，是因为 CDocStore 构造函数不需要任何输入参数。同样，名为“aDisplay”的 CDocView 类对象在第 08 行声明。在第 09 行，UpdateDoc 函数使用特定的加速度和总时间输入值来设置 aDocument 成员变量的值。当然，UpdateDoc 计算得到的最终速度和位置，以设置 aDocument 剩余成员变量的值。文档完成后，第 10 行显示 aDocument 的内容。按键后（第 11 行），第 12 行调用 UpdateDoc 函数来重新定义 aDocument 的内容。第 13 行随后显示文档的更新版本。图 3.8 显示了 DocView 项目执行完成后的显示窗口。

在上述讨论中，我们大大简化了文档和视图的概念。但是，当您开始使用 MFC

#### 表 3.13 DocView.cpp 清单

```
/* This is the file DocView.cpp #*/
#include "DocView.h"
void main (void)
{
    double acc = 10;
    double time = 10;
    CDocStore aDocument;
    CDocView aDisplay;
    aDocument.UpdateDoc(acc,time);
    aDisplay.DisplayDoc(aDocument);
    _getch();
    aDocument.UpdateDoc(acc/2,2*time);
    aDisplay.DisplayDoc(aDocument);
    _getch();
}
```

![](img/38091df2d0fa8b61e4b8117934be7c84_118_0.png)

#### 图 3.8 DocView 显示

应用程序格式，您将看到我们描述的基本组织思想构成了文档/视图架构的内核。程序的数据被视为构成一个“文档”，并且有一个特殊的文档类可用于存储和操作文档中的数据。第二个特殊类是为“查看”文档而开发的。它还处理与用户的一般交互，以允许操作显示。MFC 应用程序向导将自动命名、声明并开始原型化您需要的许多类和函数。您的编程将根据操作需要“填空”。应用程序向导还消除了 main() 函数——您可以将其视为“main”隐藏在 Windows 操作系统的某个地方。您必须为程序在执行期间初始化或计算文档成员变量提供安排，并且还必须在用户交互使其必要时提供成员变量的更新。每当窗口大小调整、恢复或最大化时，都会自动启动显示操作。只要您提供了正确的代码，显示过程就会在屏幕上的窗口中保持文档的视图，甚至将其放置在打印机上。

#### 3.6.2 文档指针

还有几个项目需要处理，以帮助您完善文档和视图概念的图景。本节涉及文件夹 Chap39_DocViewPTR 中的 DocViewPTR 项目。该项目与第 3.6.1 节的 DocView 项目相同。但是，它不是使用文档名称作为查看函数的参数，而是使用指向文档的指针。这是 MFC 应用程序中最常见的方法，与上面第 3.6.1 节的 DocView 项目相比，只需要对编程进行最小更改。最重要的修改是对 Functions.cpp 文件的修改。DocViewPTR 项目的新函数文件如表 3.14 所示。修订后的 DisplayDoc 函数在第 14–23 行中重新声明并原型化，其中 DisplayDoc 函数的参数现在变成了 DocPtr——指向 CDocStore 类对象的指针。请注意，第 15–18 行现在通过使用指针来访问文档的成员变量来设置 DisplayDoc 输出。

#### 表 3.14 Functions.cpp 清单（适用于 DocViewPTR）

```
01 /* This is the file Functions.cpp */
02
03 #include "DocViewPTR.h"
04
05 CDocStore::CDocStore() {
06     m_Acceleration = 0;
07     m_TotalTime = 0;
08     m_FinalVelocity = 0;
09     m_FinalPosition = 0;
10 }
11 void CDocStore::UpdateDoc(double a, double t) {
12     m_Acceleration = a;
13     m_TotalTime = t;
14     m_FinalVelocity = m_Acceleration * m_TotalTime;
15     m_FinalPosition=m_Acceleration*m_TotalTime*m_TotalTime/2.;
16 }
17 CDocView::CDocView() {};
18 void CDocView::DisplayDoc(CDocStore* DocPtr) {
19     double Out1 = DocPtr->m_Acceleration;
20     double Out2 = DocPtr->m_TotalTime;
21     double Out3 = DocPtr->m_FinalVelocity;
22     double Out4 = DocPtr->m_FinalPosition;
23     printf("\nStarting with zero initial velocity and position");
24     printf("\nConstant acceleration level = %6.2f \n",Out1);
25     printf("\nTotal acceleration time = %6.2f\n",Out2);
26     printf("\nFinal velocity = %6.2f\n",Out3);
27     printf("\nFinal position = %6.2f\n\n\n",Out4); }

```

DocViewPTR.h 和 DocViewPTR.cpp 文件与前一节的原始 DocView 项目几乎未更改，因此此处不再展示其全文。所做的两个非常简单的更改是：(1) 在 DocViewPTR.h 中使用指针参数的形式声明 DisplayDoc 函数：

```
void DisplayDoc(CDocStore*)
```

和 (2) 在 DocViewPTR.cpp 中通过传递文档地址而不是文档名称来调用 DisplayDoc 函数，如下所示：

```
aDisplay.DisplayDoc(&aDocument)
```





如果在文件夹 Chap39_DocViewPTR 中构建并执行 DocViewPTR 项目，你应该会发现显示与前一节所示的图 3.8 相同。

#### 3.6.3 使用“Get”函数

在前两个示例中，我们演示了 MFC 应用程序使用视图类进行显示和使用文档类进行存储的过程。在两个示例中，我们都将文档成员变量（即类 CDocStore 的成员变量）声明为 public，以便它们可以被类 CDocView 的显示函数直接访问。在文档类（CDocStore）中使用公有成员变量的一种替代方法是，允许成员变量为 private，然后提供公有函数，以便在需要时获取它们的值。这些函数在被调用时仅返回特定成员变量的值。通过使用此类“Get”函数，成员变量的值可以公开访问，而私有变量本身则不能从其类外部更改。

示例项目 DocViewGET（位于文件夹 Chap310_DocViewGET 中）说明了这种方法。头文件 DocViewGET.h 如表 3.15 所示。你可以在行 06–08 中看到，CDocStore 类的所有成员变量现在都是 private。CDocStore 类的新增成员函数已在行 12–15 中声明。这些是“Get”函数，每个函数都已准备好返回 double 精度成员变量。行 17–22 中 CDocView 类的声明保持不变。

#### 表 3.15 DocViewGET.h 清单

```
01 /* This is the file DocViewGET.h */
02 #include <stdio.h>
03 #include <conio.h>
04 class CDocStore
05 {
06 private:
07 double m_Acceleration, m_TotalTime;
08 double m_FinalVelocity, m_FinalPosition;
09 public:
10 CDocStore ();
11 void UpDateDoc(double, double);
12 double GetAcc();
13 double GetTime();
14 double GetVel();
15 double GetPos();
16 };
17 class CDocView
18 {
19 public:
20 CDocView ();
21 void DisplayDoc(CDocStore*);
22 };
```

CDocViewGET 项目的 Functions.cpp 文件清单如表 3.16 所示。Get 函数在行 13–16 中重新声明并原型化，其中每个函数都是一个单行函数，用于返回相应成员变量的值。通过这种安排，有必要更改 DisplayDoc 成员函数，以便能够通过新函数获取 CDocStore 成员变量。这可以在行 19–22 中看到，输出变量值是通过使用文档指针 DocPtr 访问相应的 Get 函数来设置的。文件 DocViewGET.cpp 中的 main() 函数与前一个示例保持不变。如果你编译并执行该项目，将获得与前两节相同的结果，显示如图 3.8 所示。

#### 表 3.16 Functions.cpp (CDocViewGET) 清单

```
01 /* This is the file Functions.cpp */
02 #include "DocViewGET.h"
03
04 CDocStore::CDocStore() {
05   m_Acceleration = 0.;
06   m_TotalTime = 0;
07   m_FinalVelocity = 0.;
08   m_FinalPosition = 0.;
09   void CDocStore::UpdateDoc(double a, double t) {
10   m_Acceleration = a;
11   m_TotalTime = t;
12   m_FinalVelocity = m_Acceleration * m_TotalTime;
13   m_FinalPosition=m_Acceleration*m_TotalTime*m_TotalTime/2.; }
14   double CDocStore::GetAcc() {return (m_Acceleration);}
15   double CDocStore::GetTime() {return (m_TotalTime);}
16   double CDocStore::GetVel() {return (m_FinalVelocity);}
```

| 行 | 代码 |
|------|------|
| 17 | CDocView::CDocView(){}; |
| 18 | void CDocView::DisplayDoc(CDocStore* DocPtr) { |
| 19 | double Out1 = DocPtr->GetAcc(); |
| 20 | double Out2 = DocPtr->GetTime(); |
| 21 | double Out3 = DocPtr->GetVel(); |
| 22 | double Out4 = DocPtr->GetPos(); |
| 23 | printf("\nStarting with zero initial velocity and position"); |
| 24 | printf("\nConstant acceleration level = %6.2f\n",Out1); |
| 25 | printf("Total acceleration time = %6.2f\n",Out2); |
| 26 | printf("\nFinal velocity = %6.2f\n",Out3); |
| 27 | printf("\nFinal position = %6.2f\n\n",Out4); } |

#### 3.6.4 在文档中使用对象作为成员变量

这是我们用于模拟 MFC 应用程序的最后一个项目。它延续了前一节第 3.6 节项目的文档存储和查看概念。但是，在此示例中，我们介绍了在文档存储类中使用对象作为成员变量。我们使用的对象来自我们在第 3.1 节中描述的 CRectangles 类。项目名为 DocViewOBJ，位于文件夹 Chap311_DocViewOBJ 中。文件 DocViewOBJ.h 如表 3.17 所示，包含类声明和函数原型。

CRectangles 类的声明和原型显示在行 04–21 中。与第 3.5 节一样，成员变量表示长度和宽度，我们有成员函数 ShowSpecs 和 ShowArea。通过在 CDocStore 类之前声明 CRectangles 类，CRectangles 对象可以被识别为类 CDocStore 中的成员变量。CDocStore 的声明和原型显示在行 22–30。请注意，行 24 声明了两个 CRectangles 类的对象作为 CDocStore 的公有成员变量。这种简单的声明得益于 CRectangles 类的空构造函数。行 26 显示了 CDocStore 的空构造函数。函数 UpDateDoc 在行 27–29 中声明并原型化。请注意，UpDateDoc 的输入参数是两个 CRectangles 类的对象，如行 28 和 29 所示，它们直接成为 CDocStore 文档对象的成员变量。

#### 表 3.17 DocViewOBJ.h 清单

```
01 /* This is the file DocViewOBJ.h */
02 #include <stdlib.h>
03 #include <conio.h>
04 class CRectangles
05 {
06     double m_length, m_width;
07     public:
08     CRectangles () {
09     m_length = 0;
10     m_width = 0;
11     }
12     void DefineRectangle (double l, double w) {
13     m_length = l;
14     m_width = w;
15     }
16     void ShowSpecs () {
17     printf("\nThis Rectangle has length = %8.2f", m_length);
18     printf(" and width = %8.2f", m_width);
19     }
20     void ShowArea () {
21     double area;
22     area = m_length*m_width;
23     printf(" Rectangle Area = %8.2f", area);
24     }
25 };
26 class CDocStore {
27     public:
28     CRectangles m_Rect1, m_Rect2;
29     public:
30     CDocStore (){}
31     void UpDateDoc (CRectangles Rect1, CRectangles Rect2) {
32     m_Rect1 = Rect1;
33     m_Rect2 = Rect2;
34     }
35 };
36 class CDocView {
37     public:
38     CDocView (){}
39     void DisplayDoc (CDocStore* DocPtr) {
40     DocPtr->m_Rect1.ShowSpecs(); DocPtr->m_Rect1.ShowArea();
41     DocPtr->m_Rect2.ShowSpecs(); DocPtr->m_Rect2.ShowArea();
42     }
43 };
```

CDocView 类在行 31–37 中声明，与之前一样，CDocView 用于显示来自 CDocStore 类的“文档”。在此示例中，文档将包含两个 CRectangles 对象。成员函数 DisplayDoc 在行 34–36 中声明并原型化。DisplayDoc 接收指向 CDocStore 对象（文档）的指针。然后，行 35 和 36 调用 ShowSpecs 和 ShowArea 函数以显示文档中的信息。

main() 函数控制文档的定义和显示。它位于文件 DocViewOBJ.cpp 中，如表 3.18 所示。两个矩形对象 aRect 和 bRect 在行 07 中声明，并在行 10 和 11 中具体定义。Document1 在行 08 中声明，aRect

#### 表 3.18 DocViewOBJ.cpp 清单

```
01 /* This is the file DocViewOBJ.cpp */
02 #include "DocViewOBJ.h"
03 void main (void)
04 {
05 double rL = 250;
06 double rW = 125;
07 CRectangles aRect, bRect;
08 CDocStore Document1, Document2;
09 CDocView Screen;
10 aRect.DefineRectangle (rL, rW);
11 bRect.DefineRectangle (2*rL, 2*rW);
12 Document1.UpDateDoc(aRect, bRect);
13 Screen.DisplayDoc(&Document1);
14 _getch();
15 rL = 25;
16 rW = 12.5;
17 aRect.DefineRectangle (rL, rW);
18 bRect.DefineRectangle (2*rL, 2*rW);
19 Document2.UpDateDoc(aRect, bRect);
20 Screen.DisplayDoc(&Document2);
21 _getch();
22 }
```




![](img/38091df2d0fa8b61e4b8117934be7c84_126_0.png)

图 3.9 执行后 DocViewOBJ 的显示窗口

and bRect 用于在第 12 行定义其成员变量。第 09 行声明了一个名为“Screen”的 CDocView 对象。在第 13 行，为 Screen 对象调用 DisplayDoc 并向其传递 Document1 的指针，以便它可以显示 Document1 的信息。

函数 main() 还包含一个第二个文档，在第 08 行声明为 Document2。在第 13 行显示 Document1 后，程序将暂停，直到接收到按键（第 14 行）。然后在第 15–18 行定义第二组矩形，并通过第 19 行的 UpDateDoc 函数用于定义 Document2。通过在第 20 行调用 DisplayDoc 函数显示此第二个文档的信息。

您可以进入文件夹 Chap3\11_DocViewOBJ 并单击文件 DocViewOBJ.sln 将其加载到 Visual Studio 环境中。生成并执行后，您应该能看到图 3.9 的显示结果。

在开发环境中打开项目期间，单击工作区域中的 ClassView 选项卡，探索项目的类结构。

我们模拟 MFC 应用程序结构的目的是引入计算机程序中分离存储和显示操作的理念。“文档”概念为存储应用程序信息提供了基础。“查看”概念依赖于专门用于呈现应用程序信息的函数，这些函数通过直接访问各个文档来获取该信息。在我们的每个模拟中，CDocStore 类用于存储文档对象，CDocView 类用于容纳查看文档的编程。最后这个文档/视图示例（DocViewOBJ）表明，文档可以包含对象以及简单变量，并且给定程序可以操作多个文档。在下一节中，我们将开始使用 Visual C++ 的 MFC 应用程序格式及其应用程序向导。随着我们深入，您会发现 main() 不再使用，大部分编程将通过管理和创建 MFC 应用程序格式提供的文档类和视图类模板中的代码来完成。

### 3.7 练习

- 1. 修改项目 RectanglesEC（Chap3\2_RectanglesEC），向 CRectangles 类添加一个函数。函数名应为 ShowBigD，它应识别矩形尺寸中较大的一个并以整齐格式打印出来。输出应与函数 ShowArea 和 ShowPerim 的输出类似。通过将新函数插入 main() 来测试您的新函数，以便将其应用于 Rectangle1 和 Rectangle2。

- 2. 对于 TwoDObjects 项目（Chap3\5_TwoDObjects），为直角三角形对象提供一个额外的类，并将其命名为 CRTTriangles。这个新类应使用成员变量“m_Base”和“m_Height”来描述直角三角形，并且还应包含适当的 ShowSpecs、ShowArea 和 ShowPerim 函数。修改 main 函数以包括创建一个名为 Triang1 的 CRTriangles 对象，其尺寸与其他对象相当。在输出 Rectangle1 和 Circ1 对象的详细信息后，使用您的 CRTriangles 成员函数输出 Triang1 对象的规格、面积和周长。

- 3. 对于 TwoDobjsPTR 项目，添加一个 CRTriangles 类（类似于练习 2）作为从 CTwoDobjs 派生的另一个类。使用位于 Chap3\7_TwoDobjsPTR 的项目，并使用如 CRectangles 和 CCircles 类中所示的虚函数。在 main() 函数中，定义您的 CRTriangles 类的两个对象（也许将它们命名为 BigTri 和 LittleTri）。还要将 ObjPointer 的数组大小增加到“6”。让 ObjPointer[4] 表示 BigTri，ObjPointer[5] 表示 LittleTri。最后，修改输出 TwoDobjs 信息的“for”循环，以便“for”循环在矩形和圆之后描述 LittleTri 对象。

## 开始 Windows 编程

在本章中，我们将开始使用 Visual C++ 进行 Windows 应用程序编程。Visual C++ 包提供了跨越最广泛兴趣范围的编程功能，从编写游戏程序到管理应用程序。工程和技术编程介于两者之间——可能涉及复杂计算、数据操作、图形和动画。Visual C++ 与许多 Microsoft 产品一样，提供了大量用于处理编程任务的工具。事实上，工具如此之多，以至于您往往很难找到可能最感兴趣的内容。在接下来的几章中，我们将介绍这些工具。我们将重点放在图形编程上，因为图形通常是技术应用的固有部分，而且基本图形所需的技能处于适合介绍 Windows 概念的水平。我们的目标是熟悉 Windows 操作，并使用可用的 Visual C++ 工具来存储、操作和以图形方式显示程序执行期间生成的数据。我们尝试采用直接的方法，不考虑许多可能分散注意力的细节、选项或功能。

Visual C++ MFC 应用程序格式是 Windows 编程的一个非常方便的环境。使用 MFC 应用程序的组织方式是开发访问 Visual C++ 和个人计算机 Windows 环境所提供的广泛功能的编程技能的一种非常现实的方法。在开始讨论 Windows 编程时，有时可能会觉得我们陷入了细节中。只需记住，还有更多细节存在。我们通过使用 MFC 应用程序及其“应用程序向导”的组织方式来避免其中的许多细节，它们提供编程结构和模板。我们使用 MFC 应用程序的工作将采用文档/视图架构。这是我们在第 3 章末尾开始讨论的存储和显示数据的便捷方法。如果您希望快速入门 Windows 编程但尚未阅读第 3.6 节，则应在继续之前浏览一下。面向对象编程是 MFC 应用程序和 Windows 的一个重要方面。如果您有 C 编程经验但对 C++ 的类和对象接触不多，则应从第 3 章开头开始。

### 4.1 空白项目

从许多方面来看，Windows 编程更像是编写他人程序的一部分，而不是完全编写您自己的程序。例如，您的 C++ Windows 程序将不会有 main() 函数。在最直接的 Windows 编程形式中，使用 WinMain 函数代替，并带有与操作系统直接交互的结构和函数。此处使用的 MFC 应用程序形式的 Windows 编程提供了组织良好的程序结构。在 MFC 应用程序中，提供了大量预写代码，其中包括内置的 WinMain 函数。使用 MFC 应用程序进行编程则变成了在恰当的位置插入适量额外程序代码的问题。我们将通过创建一个非常简单的程序来开始这篇 Windows 编程入门，该程序是“空白”的，即它不包含添加的代码，只有 MFC 应用程序的标准代码。然而，您会看到，它生成一个可执行程序，该程序打开一个完全正常（但为空）的活动窗口，显示标准的 Windows 功能和功能。

要开始这个初始练习，请从桌面启动 Visual Studio。从启动屏幕，单击“文件 > 新建 > 项目”（或左侧的“新建项目”工具栏按钮），以获取图 4.1 所示的新建项目窗口。在那里，您应该单击已安装的 Visual C++ 模板并选择“MFC Application”。在图 4.1 中，我们已将“位置”空间编辑为仅显示“C:\”。标题“BlankProject”已输入到“名称”空间中。与


与前几章的控制台应用程序一样，创建的项目将位于同名文件夹中。我们也选择不创建“解决方案”目录，因为我们一次只处理一个项目。在这种情况下，BlankProject 的文件夹将直接创建在 C:\ 驱动器上。

单击“确定”后，将出现 MFC 应用程序向导窗口，如图 4.2 所示。此窗口描述了默认项目格式，只需单击“完成”即可接受。但是，向导窗口左侧列出了允许更改项目结构的入口点。我们将把此项目更改为“单文档界面”。为此，请单击窗口左侧的“应用程序类型”项，以查看图 4.3 中的基本应用程序向导选项。在此窗口中，单击如图所示的“单文档”单选按钮，以替换默认的“多文档”。当我们开始 Windows 编程时，单文档足以让我们忙得不可开交。同样在图 4.3 中，保留文档/视图体系结构的默认支持，并选择项目样式“MFC

![](img/38091df2d0fa8b61e4b8117934be7c84_131_0.png)
Figure 4.1 创建新的 MFC 应用程序项目

![](img/38091df2d0fa8b61e4b8117934be7c84_132_0.png)
Figure 4.2 第一个 MFC 应用程序窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_132_1.png)
Figure 4.3 选择应用程序选项

Standard”。还要将“可视化样式...”设置为“Windows 本机/默认”，以使您的程序具有标准的 Windows 外观。窗口右侧的“使用 MFC”项控制编译和链接过程中生成的可执行文件的结构。选择默认的“在共享 DLL 中使用 MFC”会生成体积较小的可执行文件，但运行时需要一组“.dll”库文件。如果计算机上安装了 Visual C++，这些文件会自动存在。选择“在静态库中使用 MFC”会生成较大的可执行文件。在“发布配置”下创建的这种可执行文件旨在在未安装 Visual C++ 且未单独提供 .dll 文件的其他计算机上运行。目前，我们将接受默认的“在共享 DLL 中使用 MFC”。但是，对于任何项目，都可以在创建时通过选择进行更改，或稍后通过调整项目的“属性”来更改。

通常，我们将接受编程项目的应用程序向导默认设置（单文档界面除外），如果您此时赶时间，可以直接单击“完成”来结束设置过程。但是，您应该花几分钟时间单击应用程序向导窗口左侧的一些其他项，以探索其他可能的选项。单击“文档模板字符串”条目，以查看根据项目名称（在此情况下为“BlankProject”）为您预填的各种标记选项。如果需要，可以编辑这些选项，包括“主框架标题”（即程序运行时出现在程序窗口中的标题）。如果程序预期会创建输出文件，可以在“文件扩展名”框中创建自定义文件扩展名。请注意，如果指定了文件扩展名，还会建议一个默认的筛选器名称来识别您的程序文件。建议的名称随后可按需编辑。

窗口左侧的“数据库支持”项提供与多种数据库包链接的功能。“用户界面功能”项允许您调整程序的窗口外观和功能。我们使用默认设置，这会产生经典的 Windows 外观。“高级功能”项允许添加或删除多个功能。例如，“Windows 套接字”对于网络通信很重要。请注意，打印和打印预览支持已作为默认项包含在内。我们将为项目保留此功能，因为在后面的几个示例中将进行一些打印操作。

“生成的类”项指示应用程序向导将自动创建的各种类。例如，视图类的名称是通过在项目名称“BlankProject”前加上“C”，然后添加“View”来创建的，以生成“CBlankProjectView”作为视图类的名称。通过单击“类名”框中的此名称，您有机会对其进行编辑。其他默认类名也是类似创建的，包括文档类名 CBlankProjectDoc。如果需要，可以编辑每个名称。您还可以编辑与每个类关联的文件名。

在“生成的类”下，一个更重要的选项是更改视图类基类的可能性。在应用程序向导提供的结构中，类 CBlankProjectView 实际上是从基类派生的，选择特定的基类会提供不同的功能。我们将使用名为 CView 的默认基类，它在图形和文本功能之间进行了折中。另一个选项是基类 CEditView，它专为文本处理而设计，具有方便的滚动和编辑功能。此时，单击“完成”将结束设置过程，并返回开发环境，BlankProject 已完全加载到 Visual Studio 环境中并准备好进行编辑。

#### 4.1.1 探索 BlankProject

我们不会编辑或向 BlankProject 添加代码，但我们确实希望仔细查看它，以了解选择 Visual C++ MFC 应用程序为我们做了什么。在 BlankProject 的 Visual Studio 环境中，请注意，生成选项与前几章的控制台应用程序项目相同。单击“生成” > “重新生成解决方案”可确保对文件进行完全编译和链接。单击“生成” > “生成解决方案”仅根据自上次生成以来的更改按需进行编译和链接。输出窗口将

![](img/38091df2d0fa8b61e4b8117934be7c84_135_0.png)
Figure 4.4 BlankProject 的窗口

让您了解编译/链接过程。BlankProject 成功编译和链接后，您将看到“生成：1 成功，0 失败，0 最新，0 跳过”或“重新生成全部：1 成功，0 失败，0 跳过”，具体取决于您选择生成解决方案还是重新生成解决方案。随后可以通过单击工具栏上调试按钮旁边的箭头来运行 BlankProject 的生成可执行文件。这应该会显示图 4.4 的窗口。虽然 BlankProject 未编码为执行任何操作，但其显示窗口具有标准的 Windows 功能。您可以最大化它、最小化它、单击并拖动其标题栏以移动它，或单击并拖动其边缘以调整其大小。您还可以单击菜单栏项（即使它们不功能）。最后，单击右上角的“X”以关闭 BlankProject。这将终止其执行并返回到 Visual Studio 开发环境。在那里，我们可以查看应用程序向导提供的所有代码和组织。

图 4.5 显示了 BlankProject 的类视图窗口的两个视图。左侧较小的窗口显示了应用程序向导自动生成的五个类。显示的第一个类是 CAboutDlg，它服务于通过单击 BlankProject 菜单栏上的“帮助” > “关于”激活的对话框窗口。显示的第三个和第四个类是 CBlankProjectDoc 和 CBlankProjectView，它们是文档类和视图类。在 4.2 节及后续章节中使用 MFC 应用程序格式进行编程时，这两个类将得到我们的大部分关注。

要大致了解应用程序向导格式下 Windows 程序的执行情况，请考虑图 4.5 右侧的类视图窗口，其中 CBlankProjectApp 已展开以在类视图窗口的下部显示其成员函数。当 BlankProject 开始执行时，它会触发内置于 MFC 应用程序中的函数 WinMain。WinMain 随后调用类 CBlankProjectApp 中的成员函数 InitInstance。它激活 BlankProject 的文档、视图和窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_136_0.png)
Figure 4.5 BlankProject 的类结构




program. 你可以通过将其作为类 CBlankProjectApp 的成员函数来查看 InitInstance，只需单击它即可。函数 WinMain 还会调用类 CWinApp 的成员函数 Run。CWinApp 类是 CBlankProjectApp 的基类，可以通过单击“->”展开 CBlankProjectApp，然后单击“-”查看基类来查看。函数 Run 在活动窗口中启动 BlankProject 的显示，使其准备好由操作系统服务。当接收到 BlankProject 的鼠标单击或键盘输入时，函数 Run 会将这些“Windows 消息”传递到程序中，由相应的函数进行处理。当然，BlankProject 本身是“空白”的，并不执行任何操作。最后，当 BlankProject 窗口关闭时，程序终止，Run 停止运行。

整体执行过程的开始是声明一个名为“theApp”的 CBlankProjectApp 类对象。可以在“类视图”窗口中通过单击“全局函数和变量”查看对象 theApp。你也可以通过在“类视图”窗口中单击 theApp 来查看其声明代码。此操作会将文件 BlankProjectView.cpp 放置在编辑窗口中，以便你查看 theApp 作为对象的声明。

总的来说，整个执行过程相当复杂。但幸运的是，无需掌握所有细节也能很好地进行管理。MFC 应用程序编程的诀窍主要在于在文档和视图类的适当位置创建函数并输入代码。在第 4.2 节中，我们将开始这个编程过程。

#### 4.1.2 BlankProject 文件

我们的 BlankProject 程序的创建只是使用了 MFC 应用程序向导提供的默认编程，我们没有准备任何额外的 C++ 代码。应用程序向导在其设置过程中自动创建了许多文件。这些文件如图 4.6 所示。文件夹 BlankProject 包含十九个文件和三个子文件夹。正如我们在前三章的项目中所见，
![](img/38091df2d0fa8b61e4b8117934be7c84_138_0.png)

图 4.6 项目“BlankProject”的文件

文件 BlankProject.sln 是“解决方案文件”，它存储了开发系统中当前项目工作的最新信息。单击它会将项目加载到 Visual C++ 环境中，准备进行编辑。文件夹 BlankProject 中还显示了文件 ReadMe.txt。我们不会在此复制它，但它包含应用程序向导创建的文件的简要描述，你应该通读一遍。

图 4.6 中文件夹 BlankProject\res 的文件也是由应用程序向导创建的，它们包含支持菜单栏、工具栏等（这些是项目窗口的一部分）所需的基本资源信息。你可以通过在 Visual C++ 开发环境中返回 BlankProject 来了解它们的内容。在开发环境中，从菜单栏单击工作区底部的“资源视图”选项卡。从菜单栏单击“视图 > 资源视图”也会显示资源视图窗口。显示资源视图窗口后，单击 BlankProject 旁边的展开符号“>”以显示 BlankProject 资源文件夹。单击下一个展开符号将显示各个资源文件夹。例如，单击“菜单”项旁边的“>”符号，然后单击 IDR_MAINFRAME。菜单栏内容将出现在编辑窗口中，准备进行编辑。我们稍后将考虑菜单栏编辑，现在只需关闭 Visual C++。

文件夹 BlankProject\Debug 也出现在图 4.6 中。它包含十四个文件和一个包含生成日志的文件夹。这些文件由 Visual C++ 在编译和链接期间创建。BlankProject.exe 文件位于 Debug 文件夹中，是项目的可执行文件。当然，你可以通过 Windows 资源管理器单击它来执行它。你还可以为其创建快捷方式，将其放在桌面上等，如前面所述。如第 1.5 节所述，在“生成 > 配置管理器”下将活动配置设置为“Release”将生成一个类似于 Debug 文件夹的 Release 文件夹，但其中包含以 Release 形式的可执行文件，可以更容易地在其他 PC 上运行。与控制台应用程序项目一样，应用程序向导的 Debug 和 Release 文件夹包含项目中体积最大的文件。特别是预编译头文件（.pch）在程序开发期间加速重复生成操作很有用，但体积非常大。这也适用于包含其他预编译信息的 ipch 文件夹。

为了使项目文件更紧凑以便传输或节省计算机硬盘空间，你可以删除项目中的 Debug（或 Release）文件夹，如前面在第 1.3 节和第 1.5 节中所述。.sdf 文件同样可以删除，如果需要，ipch 文件夹也可以删除。然后，项目的其余部分可以轻松传输，占用极少的文件空间。当项目加载到 Visual C++ 时，将根据需要创建新的 .sdf 文件和 ipch 文件夹。然后，当你执行生成或重新生成操作时，Debug（或 Release）文件夹也会重新生成。

### 4.2 第一个 Windows 项目

我们插入了自己“自制”C++ 代码的第一个示例 Windows 项目称为 FirstWin。它位于文件夹 Chap4_FirstWin 中。与第 1–3 章的控制台应用程序示例程序一样，我们将示例的项目文件夹归并在章节文件夹下。在此例中，我们的第一组 Windows 项目位于文件夹 Chap4 中。我们还尝试通过在原始项目名称前添加数字，为各个示例文件夹提供有序的名称。在此例中，我们的初始项目 FirstWin 位于名为 I_FirstWin 的文件夹中。

现在，让我们来看这个示例。转到文件夹 Chap4_FirstWin，通过双击文件 FirstWin.sln 打开 FirstWin 项目。你可以在 Visual C++ 环境中查看解决方案资源管理器、类视图和资源视图窗口，然后单击成员函数、成员变量、资源、文件名等来探索项目。你应该会发现该项目与我们在第 4.1 节中讨论的空白项目非常相似。但是，此项目中添加了一小段代码，因此它实际上能做一些事情。单击“生成 > 重新生成解决方案”来编译和链接项目并创建可执行文件。然后运行程序。你应该会看到图 4.7 所示的窗口。

我们通过在 CFirstWinView 类中编写几行代码获得了这个显示，CFirstWinView 是我们 FirstWin 项目的视图类。特别是，代码仅插入在 CFirstWinView 的 OnDraw 成员函数中。该函数由 MFC 应用程序向导自动创建。当 FirstWin
![](img/38091df2d0fa8b61e4b8117934be7c84_141_0.png)

图 4.7 项目 FirstWin 的显示

程序开始执行且项目窗口首次初始化时，会调用此函数。每当窗口在最大化或移动后需要重新绘制时，也会自动调用它。

你可以通过进入 Visual Studio 开发环境的类视图窗口来找到插入的代码。在类视图窗口中，展开 FirstWin 项目以显示其类，然后单击 CFirstWinView 类。然后，你将在类视图窗口的下半部分看到其成员函数。这些函数由应用程序向导自动生成。其中一些用于打印。其他一些与初始化项目窗口有关。例如，GetDocument 将给定窗口与包含程序数据的文档关联。现在，只需双击 OnDraw 函数。该函数的代码将出现在你的编辑窗口中，你可以浏览它。OnDraw 清单也显示在表 4.1 中。

我们插入的代码遵循应用程序向导的“TODO”注释行，该行出现在表 4.1 的第 06 行。应用程序向导本身编写了其他所有内容，还编写了“TODO”注释，指示“本机数据的绘制代码”

应插入。如您所见，我们添加的代码大量使用了微软基础类库（Microsoft Foundation Classes，MFC）中的类和函数。这些工具专为Windows编程而开发，使得无需编程所有细节即可执行广泛的编程任务。它们构成了一个复杂的类和函数网络——但在开始编写程序之前完全理解它们根本不现实。我们在这里的方法是仅在必要时总结MFC功能，并在程序中使用特定函数时讨论它们。Visual C++ Help包含关于这些类和函数的非常完整的信息且易于使用。您可以通过Microsoft开发者网络（Microsoft Development Network，MSDN）或下载到计算机上的方式访问帮助。您应根据需要在那里查找详细信息。

让我们通过考虑表4.1中第02行（函数重新声明位于原型顶部）来开始讨论FirstWin的OnDraw函数。OnDraw成员函数的原始声明位于CFirstWinView类的定义中。可以通过在类视图窗口中右键单击OnDraw，然后在弹出的选项菜单中单击“转到声明”（Go To Declaration）来找到它。在表4.1中，OnDraw的第02行显示了函数的输入参数（CDC* pDC）。CDC指的是由微软基础类库提供的设备上下文对象类CDC。

如前所述，CDC中的第一个“C”是类名的标准指示符。“DC”表示“设备上下文”。对我们而言，设备上下文 simply 指计算机屏幕上的窗口，但也可能表示其他设备，例如打印机。当调用OnDraw函数时，它接收指针pDC，以便可以向正确的设备（通常是程序的窗口）写入或绘图。请注意，指针名称pDC是在OnDraw的默认代码中建议的，通过在第02行原始准备的代码中将函数参数显示为（CDC* /*pDC*/）来体现。我们通过删除注释指示符接受了建议的指针名称pDC。

表4.1中的第04行由应用程序向导提供，通过调用

### 表4.1 FirstWinView.cpp中OnDraw函数的清单

```
01 /* This is the OnDraw function for FirstWin */
02 void CFirstWinView::OnDraw(CDC* pDC)
03 {
04    CFirstWinDoc* pDoc = GetDocument();
05    ASSERT_VALID(pDoc);    // if (!pDoc) return;
06    // TODO: add draw code for native data here
07    int CenterX, CenterY, BoxW, BoxH;
08    CenterX = 400;
09    CenterY = 100;
10    BoxW = 150;
11    BoxH = 150;
12    pDC->MoveTo(CenterX - BoxW/2, CenterY - BoxH/2);
13    pDC->LineTo(CenterX + BoxW/2, CenterY - BoxH/2);
14    pDC->LineTo(CenterX + BoxW/2, CenterY + BoxH/2);
15    pDC->LineTo(CenterX - BoxW/2, CenterY + BoxH/2);
16    pDC->LineTo(CenterX - BoxW/2, CenterY - BoxH/2);
17    pDC->SetPixel(CenterX, CenterY, 0);
18    int StartTextX, StartTextY;
19    StartTextX = 50;
20    StartTextY = 50;
21    CString Buffer;
22    Buffer.Format(_T("Hello Windows World!"));
23    pDC->TextOut(StartTextX, StartTextY, Buffer);
24    Buffer.Format(_T("This is a Box and a Dot!"));
25    pDC->TextOut(StartTextX, StartTextY + 50, Buffer);
26    Buffer.Format(_T("The Dot is at %d, %d", CenterX, CenterY));
27    pDC->TextOut(StartTextX, StartTextY + 100, Buffer);
28 }
```

GetDocument函数，OnDraw随后可以通过使用文档指针访问其操作所需的数据。在本示例中，我们尚未使用文档进行数据存储，因此第04行并非必需，尽管它是自动提供的。第05行中的语句旨在确认文档已适当地与窗口关联。

OnDraw中用于绘制图像并将文本写入程序窗口的自定义代码，首先在第07–11行中声明并初始化了几个整数变量。这些变量表示要绘制到窗口中的框的中心位置以及高度和宽度。使用的坐标系是默认的Windows图形坐标系，其中值以像素为单位，x-y坐标系的原点位于窗口的左上角。x坐标向右为正，y坐标向下为正。我们的框中心位于x = 400和y = 100，宽度BoxW和高度BoxH均为150像素。

第12–16行实际绘制了框。第12行调用一个名为MoveTo的函数，它是CDC类的成员函数，用于操作CDC类的对象（在开发环境中使用“帮助”时，您可以找到函数CDC::MoveTo的完整描述）。程序窗口是一个CDC对象。指针pDC是一个标识程序窗口的指针，当系统调用OnDraw时，它会被传入OnDraw。可以将第12行中的MoveTo视为在窗口中移动铅笔（但不绘制）到要绘制的框的左上角的像素位置。第13行随后调用CDC类的LineTo成员函数（CDC::LineTo）。同样，指针pDC用于指示当前窗口。此LineTo函数调用从框的左上角绘制一条线到右上角。同样，第14–16行沿右侧向下、底部横向以及左侧向上绘制框。第17行随后使用CDC函数SetPixel在框中心激活一个像素。SetPixel参数CenterX和CenterY定位像素位置。其参数列表中的最后一项控制颜色，当设置为零时生成黑色像素。

现在，让我们看看表4.1中用于在窗口中显示文本的代码。第18–20行声明并初始化了用于文本定位的变量。第21行声明了一个名为Buffer的CString类对象。您可以使用Visual C++帮助探索CString的详细信息。它具有许多旨在促进字符串操作的成员函数。我们在第22行使用Format成员函数。Format函数接受一个输入参数，相当于我们在控制台应用程序中使用的熟悉的printf函数的参数。请注意，一个“L”（表示 literal）被添加到打印格式中，以调整MFC应用程序所需的Unicode字符。第22行之后，Buffer对象包含可以在我们的窗口中显示的格式化文本字符串。第23行使用指针pDC和CDC函数TextOut在我们的窗口中显示Buffer的内容（“Hello World!”）。第24和25行使用相同的方法重新加载Buffer并将下一行文本写入窗口。最后，第26行使用十进制整数格式（%）将框中心坐标值放入Buffer，第27行显示它们。在每次使用TextOut时，前两个参数是文本开始书写的x-y坐标（以像素为单位），最后一项是要显示的CString对象。通过查看第23、25和27行，您可以看到三行文本都从相同的x坐标值开始，而每行的y坐标相隔50像素，以舒适地分隔各行。

在离开本节之前，您应该能够查看表4.1的代码，并理解图4.7中程序窗口显示每个项目的方式。

### 4.3 接收键盘输入

包括计算或动画在内的Windows程序通常通过用户单击菜单项和工具栏按钮以及在打开的对话框中输入数字来接收输入。我们当然会在后续章节中讨论这些主题，但是，来自键盘的基本输入也可以是与运行中的程序交互的一种便捷方式。键盘输入也相对简单，适合作为理解与Windows程序交互的第一步。

我们将使用Windows消息系统中提供的基本键盘输入。为此目的的示例项目名为KeyStrike，位于文件夹Chap42_KeyStrike中。您应将其加载到Visual C++中并生成和执行它。系统会提示您“按下一个键”（Strike a key），按键后，显示应类似于图4.8。程序将写入按键的字符符号及其对应的ASCII代码（稍后将作更多说明）。随着您不断按键，显示将更新。如果您按下“A”或“C”，将显示一条特殊消息。

现在我们来看看这个程序的代码。KeyStrike的初始提示由视图类CKeyStrikeView的OnDraw函数显示，您应该能够在Visual Studio中通过


![](img/38091df2d0fa8b61e4b8117934be7c84_146_0.png)

### 图 4.8 击键 M 后的 KeyStrike 显示

在类视图窗口中展开类 CKeyStrikeView。单击 OnDraw 函数后，它将出现在编辑窗口中。OnDraw 的清单如表 4.2 所示。可以看到，它在表 4.2 的第 07 行声明了 CString 对象 Buffer，并在第 08 行使用成员函数 Format 将提示消息填充到 Buffer 中。在第 09 行，指针 pDC 用于指示当前窗口，成员函数 TextOut 从窗口左侧 50 像素、顶部向下 60 像素处开始写入提示内容。

为此项目编写的其他自定义代码仅位于类 CKeyStrikeView 的函数 OnKeyDown 中。该函数是为 KeyStrike 程序创建的消息处理函数。每当窗口“获得焦点”（这意味着窗口是计算机桌面上当前活动的窗口）时接收到击键，就会调用该函数。此类函数被称为“Windows 消息处理函数”，因为击键实际上是由 Windows 操作系统接收的，关于击键的信息随后会发送到 KeyStrike

```
01 /* Listing of the OnDraw function */
02 void CKeyStrikeView::OnDraw(CDC* pDC)
03
04 {
05     CKeyStrikeDoc* pDoc = GetDocument();
06     ASSERT_VALID(pDoc); // if(pDoc) return;
07     // TODO: add draw code for native data here
08     CString Buffer;
09     Buffer.Format("Strike a key...");
10     pDC->TextOut(50,60,Buffer);
```

程序以“Windows 消息”的形式接收。OnKeyDown 函数旨在“处理”该消息。您可以在类视图窗口中单击 OnKeyDown 来查看其代码。我们将在下面的 4.3.2 节中详细讨论它。但在讨论 OnKeyDown 的代码之前，让我们先考虑创建可供编码的 OnKeyDown 函数所使用的过程。

#### 4.3.1 创建 OnKeyDown 消息处理函数

查看下面的过程时，创建类似 OnKeyDown 消息处理函数的函数可能看起来很繁琐，但应用程序向导实际上会为您完成大部分工作。当您熟悉该过程后，只需进行几次“点击”即可建立该函数。

我们将通过启动一个新的 Visual C++ 项目来查看 OnKeyDown 消息处理函数的创建过程。通过单击“文件” > “关闭解决方案”（或直接关闭开发环境并重新启动它）来关闭 KeyStrike。要开始新建项目，请单击“文件” > “新建” > “项目”。当“新建项目”窗口出现时，单击“Visual C++ 项目”并突出显示“MFC 应用程序”。使用项目名称 DemoKeyStrike 并单击“确定”。当“MFC 应用程序向导”窗口出现时，单击“应用程序类型”。然后选择单文档应用程序和 MFC 标准样式。单击“完成”。您现在应该已就位新项目 DemoKeyStrike，其中仅包含其应用程序向导代码。

![](img/38091df2d0fa8b61e4b8117934be7c84_148_0.png)

#### 图 4.9 为视图类选择“属性”

我们创建此项目是为了演示处理 Windows 消息的函数的准备工作。在此示例中，我们希望处理函数是类 CDemoKeyStrikeView 中的 OnKeyDown 函数。要开始创建该函数，请单击工作区上的“类视图”选项卡以显示类视图窗口。然后单击 CDemoKeyStrike 的“>”符号，以查看图 4.9 类视图窗口中的项目类。右键单击类 CDemoKeyStrikeView 将弹出图 4.9 右侧的选项窗口。然后，单击“属性”将显示属性窗口，其形式类似于图 4.10 所示。

使用鼠标光标浏览属性窗口工具栏，找到“消息”按钮（通常位于闪电图标的右侧）。单击它。这将显示 Windows 消息（“WM_”）列表，如图 4.10 所示。浏览消息以找到 WM_KEYDOWN，即按下键时发出的消息。单击

![](img/38091df2d0fa8b61e4b8117934be7c84_149_0.png)

#### 图 4.10 视图类的属性窗口

WM_KEYDOWN 以将其突出显示并激活其相邻的下拉项。单击下拉箭头将显示“<添加> OnKeyDown”，单击此项将把函数 OnKeyDown 添加到类 CDemoKeyStrikeView。然后可以关闭属性窗口。

现在，如果在类视图窗口中单击 CDemoKeyStrikeView，将显示类 CDemoKeyStrikeView 的成员列表。列表中的函数 OnKeyDown 是新添加的成员函数。单击 OnKeyDown 将在编辑窗口中显示空的 OnKeyDown 函数，准备让您添加代码，如图 4.11 所示。此时，函数 OnKeyDown 已准备好进行编辑。如果您在 OnKeyDown 中提供正确的代码，并且还在 OnDraw 函数中输入适当的 OnDraw 代码，则程序 DemoKeyStrike 可以被编译和执行。它将像我们的 KeyStrike 示例程序一样运行。

![](img/38091df2d0fa8b61e4b8117934be7c84_150_0.png)

#### 图 4.11 作为视图类成员函数的 OnKeyDown

#### 4.3.2 OnKeyDown 函数的代码

在上一节中，我们展示了使用视图类属性窗口为 Windows 消息处理创建成员函数的过程。我们现在将通过返回位于文件夹 ChapA2_KeyStrike 中的原始 KeyStrike 程序来继续讨论。通过单击 KeyStrike.sln 将此程序带回 Visual Studio 开发环境，以便我们可以继续讨论程序代码。请记住，我们只在两个函数中编写了代码。第一个是 OnDraw 函数（如表 4.2 所示）。该函数在程序启动时执行，并显示“Strike a key”提示。我们输入代码的第二个位置是在 OnKeyDown 函数中，它是消息处理函数，将在下面讨论。

您可以轻松地从类视图窗口中找到 OnKeyDown 函数，方法是单击类 CKeyStrikeView 旁边的展开符号，然后单击 OnKeyDown 成员函数。这将直接带您到函数定义。请注意，如果右键单击 OnKeyDown，您可以选择转到函数定义或声明，或其他几个选项。正如我们刚才在 4.3.1 节中讨论的那样，OnKeyDown 函数已设置为视图类 CKeyStrikeView 的成员函数。当程序接收到“键按下”Windows 消息时，它会被激活，并将执行其代码，如表 4.3 中完整所示。第 02 行是 OnKeyDown 函数的重新声明（向导将 OnKeyDown 的原始声明放在了类 CKeyStrikeView 的文件 KeyStrikeView.h 中）。

表中第 02 行显示了提供的标准 OnKeyDown 参数，包括 nChar（表示已按下的键）、变量 nRepCnt（如果按住键，则计算重复次数）以及 nFlags（对多个击键信息进行编码，可使用帮助进一步探索详细信息）。在此简单程序中，我们将仅处理击键变量 nChar。顺便说一句，此处讨论的击键是“非系统击键”，即此处接收到的击键未按下 Alt 或 Ctrl 键。第 04 行包含向导的“TODO”语句，第 05 行是我们实际编写的第一行代码。第 05 行只是声明一个名为 KeyStrike 的描述性字符变量，并将其设置为 Windows 消息中接收到的 nChar 输入。

第 06 行更为复杂。有一个 MFC 类可用于直接向打开的窗口输出，而无需使用 OnDraw 函数。该类名为 CClientDC，表示“客户端设备上下文”，第 06 行声明了 CClientDC 类的对象 aDC。第 06 行中的参数“this”指当前窗口，因此 aDC 由第 06 行定义为 CClientDC 类的对象。它表示当前窗口。第 07 行将 Buffer 和 BufferSpaces 声明为两个 CString 对象，第 08 行使用 Buffer 函数用空格填充 BufferSpaces。然后，第 09–11 行使用 TextOut 函数放置三



#### 表 4.3 KeyStrikeView.cpp 中的 OnKeyDown 清单

```cpp
01 /* Listing of the OnKeyDown function */
02 void CKeyStrikeView::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
03 {
04   // TODO: Add your message handler code here and/or call default
05   char KeyStrike = nChar;
06   CClientDC aDC(this);
07   CString Buffer, BufferSpaces;
08   BufferSpaces.Format(L"   ");
09   aDC.TextOut(100,100,BufferSpaces);
10   aDC.TextOut(100,140,BufferSpaces);
11   aDC.TextOut(100,180,BufferSpaces);
12   Buffer.Format(L"The character is: %c",KeyStrike);
13   aDC.TextOut(100,100,Buffer);
14   Buffer.Format(L"The ASCII code is: %d",KeyStrike);
15   aDC.TextOut(100,140,Buffer);
16   if (KeyStrike == 'A') {
17     Buffer.Format(L"HEY! - you've entered an \\"A\\");
18     aDC.TextOut(100,180,Buffer);
19   }
20   if (KeyStrike == 67) {
21     Buffer.Format(L"GEE! - you've entered a \\"C\\");
22     AfxMessageBox(Buffer, MB_OK);
23   }
24   CView::OnKeyDown(nChar, nRepCnt, nFlags);
25 }
```

将空格行写入当前窗口（由对象 aDC 表示）。当接收到新的按键时，这些空格行会擦除行上之前写过的任何内容。这样一来，通过重复按键，表 4.3 中第 13、15 和 18 行要写入的文本将出现在空白背景上，且不会包含之前输出的任何文本片段。

第 12 行使用适当的标签和字符 KeyStrike 填充 CString 对象 Buffer。然后由第 13 行打印 Buffer。第 14 行再次使用 KeyStrike 和一个标签填充 Buffer，但这次使用 %d 格式来写入表示字符的十进制整数。这就是用于表示键盘字符的著名 ASCII 代码（American Society for Computer and Information Interchange）。第 15 行显示所击键字符的 ASCII 代码。在运行程序时击键字符，你可以看到它们对应的 ASCII 码被显示出来。请注意，此处使用的字符集相当有限。例如，只考虑大写字母。

第 16–19 行在击键字符 A 时提供一行特殊输出，第 20–23 行则为击键字符 C 提供特殊输出。C 的输出信息出现在标准 Windows 消息框中，第 22 行指示创建此类输出的标准格式。请注意，第 20 行的 if 语句使用 ASCII 表示“67”来测试 C。我们展示这些针对“A”和“C”的特殊输出，只是为了表明，只要在 OnKeyDown 函数中编写正确的代码，按键输入就可以轻松触发特定操作。函数在第 24 行的最后一行是应用程序向导提供的默认代码，它通过调用基类（CView）的 OnKeyDown 版本来结束函数。

### 4.4 KeyStrike 程序的修订

你可能已经注意到，上一节的 KeyStrike 程序并不能完全作为一个 Windows 程序正常工作。本节将详细讨论此版本 KeyStrike 存在的一个问题。要了解该问题，请运行 KeyStrike 程序并按下一个键。你应该能看到相应的字符和 ASCII 码被整齐显示。现在尝试最大化程序窗口。有什么缺失吗？当窗口重绘时，你仍然可以看到“按下一个键”提示。但是，输入字符及其 ASCII 码的显示已消失。其原因是，在用户对程序窗口执行最大化、调整大小或还原操作后，Windows 操作系统只会自动调用视图类的 OnDraw 函数。在 KeyStrike 程序中，“按下一个键”提示是由 OnDraw 函数编写的。但是，字符和 ASCII 输出仅由 OnKeyDown 函数编写，该函数仅在按下键时执行。最大化 KeyStrike 窗口后，按下一个键，你会注意到新的按键仍然被正确处理。

修复 KeyStrike 显示问题有几种方法。但基本问题是，当需要重新显示时，OnDraw 是 Windows 自动调用的唯一函数。为了保持一致的显示，OnDraw 必须能够访问最新的按键信息，并包含完整重新显示该信息的代码。这意味着首先，最后一次按键的 KeyStrike 变量不能仅作为 OnKeyDown 函数内的局部变量，还必须在 OnDraw 中可用。其次，OnDraw 函数必须执行类似于 KeyStrike 中 OnKeyDown 函数的显示操作，以便在需要时提供显示的完全刷新。

我们已在名为 KeyStrikeMv 的新项目中对 KeyStrike 进行了必要的更改（“Mv”表示已引入视图类的成员变量，且对程序运行至关重要）。项目 KeyStrikeMv 位于文件夹 ChapA3_KeyStrikeMv 中。你应将此项目导入 Visual C++ 开发环境并生成和运行它。请注意，该程序具有完整的 Windows 功能——在窗口调整大小、最大化等操作后重绘显示。我们将在下面的清单中展示这些更改所需的代码。但是，在开发环境中还需要执行一些新操作。具体来说，将向视图类添加一个新成员变量（我们将其命名为 m_KeyStrike）以及一个新成员函数（WriteToScreen）。你可以通过探索当前 KeyStrikeMv 项目的类视图窗口来查看这些内容。

我们现在将考虑一个演示示例项目，以展示如何添加这些成员。首先，执行 Visual Studio 并创建一个带有 MFC 标准样式的新 Visual C++ 单文档项目。我们将其命名为 DemoKeyStrikeMv（你可以参考第 4.1 节来查看创建详细信息）。项目准备就绪后，打开类视图窗口并展开类，关注如图 4.12 左侧所示的视图类 CDemoKeyStrikeMvView。右键单击此类以弹出如图 4.12 中间所示的选项窗口。然后单击 Add，查看如图 4.12 右侧所示的添加变量或函数的选项。此时，单击 Add Variable 以揭示如图 4.13 所示的添加成员变量向导。只需在少数几个框中填写条目，即可将名为 m_KeyStrike 的“char”变量设为视图类的成员，如所示。表单完成后单击 Finish。

![](img/38091df2d0fa8b61e4b8117934be7c84_155_0.png)

图 4.12 向视图类添加成员变量

接下来，再次右键单击 CDemoKeyStrikeMvView 并再次单击 Add。这次，在图 4.12 中单击 Add Function，你将看到如图 4.14 所示的添加成员函数向导。在 Return type 中放置“void”，并为用于显示文本输出的函数输入名称 WriteToScreen。由于我们将使用成员变量 m_KeyStrike 来处理按键数据，因此 WriteToScreen 不需要输入参数。Parameter name 无需填写，其余框也可以留空。单击 Finish 完成。除了 m_KeyStrike 和 WriteToScreen 之外，DemoKeyStrikeMv 还需要一个 OnKeyDown 消息处理函数。你可以按照第 4.3.1 节中对 DemoKeyStrike 的描述来添加此函数。

完成向类 CDemoKeyStrikeMvView 添加新成员后，使用类视图窗口查看视图类的成员。成员变量 m_KeyStrike、成员函数 WriteToScreen 和成员函数 OnKeyDown 应该都存在。作为视图类的成员变量，m_KeyStrike 可供其所有成员函数使用，就我们的目的而言，包括 OnDraw、OnKeyDown 和 WriteToScreen。

![](img/38091df2d0fa8b61e4b8117934be7c84_156_0.png)

图 4.13 添加成员变量向导

![](img/38091df2d0fa8b61e4b8117934be7c84_156_1.png)

图 4.14 添加成员函数对话框





在本项目中，OnKeyDown 函数用于在按下键时更新 m_KeyStruck。所需时，WriteToScreen 会显示 m_KeyStruck 的最新值。使此示例项目正常工作所需的代码可在 Chap43_KeyStrikeMv 的 KeyStrikeMv 示例中查看。下文将详细描述该代码。

#### 4.4.1 KeyStrikeMv 的代码编写

将 KeyStrikeMv 项目从文件夹 Chap43_KeyStrikeMv 加载到 Visual C++ 中，以便我们可以探索利用视图类成员变量 m_KeyStruck 所需的代码。第一步是考虑程序开始执行时 m_KeyStruck 的初始化。此初始化在位于文件 KeyStrikeMvView.cpp 的视图类构造函数 CKeyStrikeMvView 中执行。您可以通过在类视图窗口中单击构造函数 CKeyStrikeMvView 来轻松找到它。下表 4.4 显示了清单。第 03 行是在将成员变量 m_KeyStruck 添加到视图类时，由添加成员变量向导自动插入的初始化语句。向导提供的默认初始值 "0" 可见于第 03 行。如需覆盖此初始化，只需在表 4.4 第 05 行的 "TODO:..." 指令后立即添加代码即可。在此情况下，初始值 "0" ASCII 不会被覆盖，因为它对应于空（即空）字符，且对我们的应用而言已足够。

接下来需要考虑的代码位于表 4.5 的 OnDraw 函数中。对于本项目，仅向应用程序向导添加了第 07 行。

#### 表 4.4 来自 KeyStrikeMvView.cpp 的 CKeyStrikeMvView 清单

```
01 /* This is the CKeyStrikeMvView function */
02 CKeyStrikeMvView::CKeyStrikeMvView()
03 : m_KeyStruck(0)
04 {
05 // TODO: add construction code here
06 }
```

#### 表 4.5 来自 KeyStrikeMvView.cpp 的 OnDraw 清单

```
01 /* This is the OnDraw function */
02 void CKeyStrikeMvView::OnDraw(CDC* pDC)
03 {
04 CKeyStrikeMvDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if (!pDoc) return;
06 // TODO: add draw code for native data here
07 WriteToScreen();
08 }
```

模板。它调用 WriteToScreen 函数，该函数将处理所有显示输出。完整的 OnKeyDown 函数如表 4.6 所示。它现在仅在第 05 行和第 06 行包含两行插入的代码。在第 05 行，m_KeyStruck 被设置为新按键的值。在第 06 行，调用 WriteToScreen 函数。现在预期 WriteToScreen 函数将完成程序中的所有繁重工作，因为它同时从 OnDraw 和 OnKeyDown 被调用。

表 4.7 给出了 WriteToScreen 清单，您可以看到其代码与原始 KeyStrike 项目的 OnKeyDown 函数相似。第 04 行标识当前窗口的客户端设备上下文。第 05–07 行设置文本显示的缓冲区并写入 "Strike a key"。当窗口首次打开时，第 08 行的 if 语句不满足，因为 m_KeyStruck 已初始化为 "0"（空字符）。但是，随着按键的按下，m_KeyStruck 不再为空，if 语句得到满足。然后，每次按键时，第 10–24 行以字符和 ASCII 形式输出 m_KeyStruck，包括输入 "A" 或 "C" 的特殊信息。

#### 表 4.6 来自 KeyStrikeMvView.cpp 的 OnKeyDown 清单

```
01 /* This is the OnKeyDown function */
02 void CKeyStrikeMvView::OnKeyDown(UINT nChar,UINT nRepCnt,UINT nFlags)
03 {
04 // TODO: Add your message handler code here and/or call default
05 m_KeyStruck = nChar;
06 WriteToScreen();
07 CView::OnKeyDown(nChar, nRepCnt, nFlags);
08 }
```

#### 表 4.7 来自 KeyStrikeMvView.cpp 的 WriteToScreen 清单

```
01 /* This is the WriteToScreen function */
02 void CKeyStrikeMvView::WriteToScreen()
03 {
04     CClientDC dC(this);
05     CString Buffer, BufferSpaces;
06     Buffer.Format(L"Strike a key...");
07     dC.TextOut(50,60,Buffer);
08     if (m_KeyStruck != 0)
09     {
10         BufferSpaces.Format(L" ");
11         dC.TextOut(100,100,BufferSpaces);
12         dC.TextOut(100,140,BufferSpaces);
13         dC.TextOut(100,180,BufferSpaces);
14         Buffer.Format(L"The character is: %c", m_KeyStruck);
15         dC.TextOut(100,100,Buffer);
16         Buffer.Format(L"The ASCII code is: %d", m_KeyStruck);
17         dC.TextOut(100,140,Buffer);
18         if (m_KeyStruck == 'A') {
19             Buffer.Format (L"HEY! - you've entered an \\A\");
20             dC.TextOut(100,180,Buffer);
21         }
22         if (m_KeyStruck == 67) {
23             Buffer.Format (L"GEE! - you've entered a \\C\");
24             AfxMessageBox(Buffer, MB_OK);
25         }
26     }
27 }
```

### 4.5 使用文档类存储“键”

在第 4.3 节中，我们使用示例程序 KeyStrike 来读取按键并输出其字符和 ASCII 表示。在第 4.4 节中，我们讨论了 KeyStrike 的窗口显示问题，该问题要求更好地存储我们的 KeyStrike 变量。随后，我们介绍了示例程序 KeyStrikeMv，并将 m_KeyStruck 设为视图类的成员变量。此更改使 m_KeyStruck 可以在视图类的任何位置被更新或使用，并为窗口显示问题提供了解决方案。m_KeyStruck 变量只是我们一直仅用于用户交互和显示的单个数据片段。将其设为视图类成员变量，并且仅在视图类内部用于显示目的，这是完全合理的。然而，计算机程序使用的大多数实际数据量要大得多，并且必须通过多种不同类型的计算方法进行操作。在 MFC 应用程序的文档/视图组织中，将数据与查看操作分开的适当方法是将其存储在文档类的成员变量中。

为说明此文档存储过程，我们将把 KeyStrike 项目提升到下一个级别，将按键变量存储在文档类中。示例 KeyStrikeDMv 位于文件夹 Chap44_KeyStrikeDMv 中。将其加载到 Visual C Studio 中并编译和执行。您应该会看到它的行为与 KeyStrikeMv 程序完全一致，具有正确的窗口操作和每次按键时每个键的正确显示。然而，KeyStrikeDMv 的组织与 KeyStrikeMv 有很大不同。使用类视图窗口查看类结构。请注意，文档类 CKeyStrikeDMvDoc 现在包含 m_Savekey 作为成员变量，用于保存最后输入的按键。视图类不再包含 m_KeyStruck 作为成员变量。

文档类成员变量 m_Savekey 是通过添加新变量向导添加的（右键单击 CKeyStrikeDMvDoc，单击添加，单击变量）。其声明由向导在文件 KeyStrikeDMvDoc.h 中的类 CKeyStrikeDMvDoc 声明内创建。它在构造函数 CKeyStrikeDMvDoc（如表 4.8 所示）中默认初始化，并在第 03 行设置为 "0" ASCII。如有需要，可以通过在表 4.8 第 05 行后添加代码来覆盖此设置。文档类中的函数 OnNewDocument 也可用于覆盖初始化。OnNewDocument 函数在程序执行开始时和 OnDraw 函数被调用之前自动调用。当从菜单栏单击文件 > 新建或单击“新建”工具栏项时，也会调用它。我们将在第 5 章更彻底地查看 OnNewDocument 函数。然而，由于按键现在通过文档类中的 m_Savekey 存储，因此视图类函数需要进行一些更改，以便按需访问 m_Savekey。

### 表 4.8 来自 KeyStrikeDMvDoc.cpp 的 CKeyStrikeDMvDoc 清单

```
01 /*Listing of the CKeyStrikeDMvDoc function*/
02 CKeyStrikeDMvDoc::CKeyStrikeDMvDoc()
03 : m_SaveKey (0)
04 {
05 // TODO: add one-time construction code here
06 }
```

当然，您可以通过在类视图窗口中单击它来详细查看 KeyStrikeDMv 的 WriteToScreen 函数。然而，它与表 4.7 中的先前 KeyStrikeMv 版本几乎未变。主要更改可以直接在其重新声明中注意到：

```
void CKeyStrikeDMvView::WriteToScreen(char KeyStruck)
```

此重新声明由添加成员函数向导自动生成，响应对视图类的右键单击并选择添加成员函数选项。我们完成了添加

### 表 4.9 来自 KeyStrikeDMvView.cpp 的 OnDraw 清单

```
01 /* Listing of the OnDraw Function */
02 void CKeyStrikeDMvView::OnDraw(CDC* pDC)
03 {
04 CKeyStrikeDMvDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); // if(pDoc) return;
06 // TODO: add draw code for native data here
07 WriteToScreen (pDoc->m_SaveKey);
08 }
```





![](img/38091df2d0fa8b61e4b8117934be7c84_162_0.png)

图 4.15 添加带有 KeyStroke 参数的 WriteToScreen

如图 4.15 所示的成员函数窗口。请注意，添加到参数列表中的字符变量已被赋予局部名称 KeyStroke。根据这些信息和表 4.9，您可以看到 WriteToScreen 函数现在从新建立的文档类成员变量获取其按键信息。这是因为 pDoc->m_Savekey 变量作为参数传递给 WriteToScreen。除此之外，WriteToScreen 执行与之前相同的显示操作。

适应文档类存储使用所需的最后一部分程序修改可以在表 4.10 所示的 OnKeyDown 函数列表中看到。添加到该函数的自制代码首先在第 05 行识别活动文档。第 06 行然后使用文档指针将文档变量 m_Savekey 设置为所按键的值。第 07 行使用 MFC CDocument 类

表 4.10 KeyStrokeDMView.cpp 中的 OnKeyDown 列表

| 行 | 内容 |
|------|---------|
| 01 | /* 这是 OnKeyDown 函数的列表 */ |
| 02 | void CKeyStrokeDMView::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags) |
| 03 | { |
| 04 | // TODO: 在此处添加消息处理程序代码和/或调用默认 |
| 05 | CKeyStrokeDMView::pDoc = GetDocument(); |
| 06 | pDoc->m_Savekey = nChar; |
| 07 | pDoc->UpdateAllViews(NULL); |
| 08 | CView::OnKeyDown(nChar, nRepCnt, nFlags); |
| 09 | } |

名为 UpdateAllViews 的函数，用于更新窗口文档的视图。您可以在 Visual C++ 帮助中找到 UpdateAllViews 的函数详细信息。但是，当使用 NULL 参数执行时，它会导致执行 OnDraw 函数以使用当前文档数据重新绘制显示（在此情况下，按键为 m_Savekey 设置新值并表示文档发生更改）。

在此程序中，使用文档存储来保存 m_Savekey 只是一个示例。对于此简单应用程序，这并非严格必要。但是，此处用于 m_Savekey 的文档存储策略与包含更多数据的更复杂程序中的策略相同。通常，您希望应用程序向导程序使用视图类来处理显示和与用户的交互。文档类应包含用于存储应用程序数据的成员变量，并应具有操作数据所需的成员函数。在下一章中，我们将开始使用更多数据和各种操作执行图形操作。文档/视图组织的实用性将变得非常明显。

### 4.6 练习

- 1. 以第 4.2 节的 FirstWin 项目为例，创建一个绘制边长为 150 像素的等边三角形的程序。将三角形中心定位于 x = 100 和 y = 400。为此新绘图适当更改输出文本，并将其放置在方便的位置。

- 2. 修改第 4.2 节的 FirstWin 项目，使程序在开始执行时显示一个空窗口。当用户在键盘上敲击“R”时，程序应显示矩形及其关联文本。当用户敲击任何其他键时，窗口应刷新并显示一个空窗口。

- 3. 结合练习 1 和 2，开发一个在启动时显示空窗口的程序。敲击“R”应刷新窗口并显示矩形及其文本。敲击“T”应刷新窗口并显示三角形及其文本。敲击任何其他键应显示空窗口。

## 第 5 章

## 基本图形

本章继续讨论在 Windows 环境中进行编程。我们将超越第 4 章中介绍的简单图形操作，并且还扩展了最初在第 4 章中用于存储单个按键的文档存储理念。本章描述了一系列新的图形概念。这些概念均在示例程序中介绍，各个函数都有详细说明。重要代码的带行号列表应能让您逐步跟踪逻辑，并了解代码段如何融入 MFC 应用程序模板。

本章从在第 5.1 节中介绍使用鼠标输入进行线条绘制操作开始。在第 5.2 节中，文档/视图结构用于存储鼠标绘图数据，并在进行简单绘图时提供完整的 Windows 功能。第 5.3 节描述了线条绘制操作期间的“橡皮筋”效应，随后在第 5.4 节中我们继续探讨基本动画过程。在第 5.5 节中，将圆形绘制添加到我们的编程技能中。第 5.6 节描述了网格绘制，说明了使用吸附到网格操作来提供绘图指南并允许精确绘图。同样在第 5.6 节中，我们演示了一种基于 MFC 应用程序向导提供的 serialize 函数将绘图保存到文件并恢复它们的策略。最后，在第 5.7 节中，讨论了图形显示的打印机输出。

### 5.1 使用鼠标绘图

使用鼠标单击和鼠标移动进行计算机绘图操作是许多计算机程序的常见部分。应用程序向导中 readily available 的功能可促进此类绘图操作，我们将在接下来的几个节中探讨它们。最基本的鼠标函数显示在名为 MouseDraw 的项目中，该项目位于 Chap5\MouseDraw。在该文件夹中，单击 MouseDraw.sln 将项目加载到 Visual C++ 中，以便您可以检查它。MouseDraw 是作为使用 MFC 标准样式且使用所有设置默认值的单文档项目创建的。当您生成并执行程序时，请注意每次鼠标左键单击都会将一条线绘制到光标位置，而每次鼠标右键单击都会在光标位置开始一条新线。如果您的第一次单击是鼠标左键单击，则第一条线从窗口的左上角开始。

在 MouseDraw 中，只有视图类 CMouseDrawView 包含自制代码，且该代码仅限于三个函数：类构造函数 CMouseDrawView 和两个消息处理函数 OnLButtonDown 和 OnRButtonDown。变量 m_CurrentPoint 用于标识每条线的起始位置，并且已被设为视图类 CMouseDrawView 的成员变量。您应该注意，m_CurrentPoint 是 MFC 类 CPoint 的对象。CPoint 类包含两个成员变量（整数 x 和 y），可以方便地定义显示屏上以像素为单位的点的坐标。

成员变量 m_CurrentPoint 已通过在 ClassView 窗口中右键单击类名 CMouseDrawView 并使用第 4.4 节中遵循的过程（用于在 KeyStrikeMv 项目中将 m_KeyStroke 设为视图类成员变量）添加到视图类 CMouseDrawView。图 5.1 显示将 CPoint 类的对象 m_CurrentPoint 添加为视图类的成员变量。如果您现在在 MouseDraw 项目的类视图窗口中展开类 CMouseDrawView，m_CurrentPoint 显示为其唯一的成员变量。m_CurrentPoint 的初始坐标值在视图类构造函数 CMouseDrawView 中设置，如表 5.1 的列表所示。函数 CMouseDrawView 在程序启动时生效，是初始化视图类成员变量的适当位置。在表 5.1 中，第 03 行包含由成员变量向导编写的 m_CurrentPoint 默认初始化。

![](img/38091df2d0fa8b61e4b8117934be7c84_167_0.png)

图 5.1 将 m_CurrentPoint 添加为成员变量

表 5.1 MouseDrawView.cpp 中的 CMouseDrawView 列表

```
01 /* This is the listing of CMouseDrawView */
02 CMouseDrawView::CMouseDrawView()
03 { // m_CurrentPoint(0)
04 }
05 // TODO: add construction code here
06 m_CurrentPoint.x = 0;
07 m_CurrentPoint.y = 0;
08 }
```

我们已通过将第 03 行转换为注释行来禁用它，以便我们可以使用插入的第 06 行和第 07 行亲自控制初始化过程。

成员变量 m_CurrentPoint 是 CPoint 类的对象，并具有用于点的 x 和 y 坐标值的两个数据成员。所示代码的第 06 行将 m_CurrentPoint 的 x 坐标初始值设置为零，第 07 行将其 y 坐标设置为零。当然，插入第 06 行和第 07 行允许坐标



可以初始化为任何所需的特定值。请注意，第 06 行和第 07 行遵循“TODO”指令，是我们插入的唯一行。表 5.1 中其余的函数代码是由应用程序向导创建的。

在 MouseDraw 程序运行期间，m_CurrentPoint 在每次鼠标单击时都会持续更新，其指示的位置作为每条绘制线条的起点。使用鼠标左键单击绘制一条线。右键单击会重置 m_CurrentPoint 中的坐标值而不绘制线条，以便下一次左键单击将开始一条新线。启动时，如果接收到的第一次单击是左键单击，则绘制的第一条线将从点 (0,0) 开始，该点对应前面讨论过的 m_CurrentPoint 的初始化。

现在让我们来看看函数 OnRButtonDown，它处理每当右键单击时发送到 MouseDraw 程序的 Windows 消息（生成 Windows 消息 WM_RBUTTONDOWN）。此消息处理程序函数是通过使用视图类的 Properties 窗口引入到项目中的，如我们在第 4.3 节中讨论的（在那里，OnKeyDown 函数被插入到了 KeyStrike 项目中）。函数清单如表 5.2 所示。当发生右键单击时，MFC 应用程序提供的参数为 nFlags 和“point”，它们如第 02 行所示作为参数被函数接收。

无符号整数 nFlags 可以被解码以确定各种虚拟键的状态，包括控制键和 Shift 键以及鼠标按钮（有关详细信息，请参阅帮助）。对于本程序，我们将只使用名为“point”的 CPoint 对象，它包含单击按钮时鼠标光标位置的 x 和 y 坐标（以像素为单位）。如前所述，对于像素坐标，x 是水平轴，y 是垂直轴（正向向下）。原点位于窗口的左上角。第 05 行是表 5.2 中编写的唯一插入代码行。它只是将 m_CurrentPoint 设置为当前鼠标位置，以便定义即将绘制的下一条线的起点。应用程序向导提供了第 06 行的函数调用。

在 MouseDraw 运行时发生鼠标单击时，左键按下的 Windows 消息由 OnLButtonDown 处理

Table 5.2 Listing of OnRButtonDown from MouseDrawView.cpp

```
01 /* This is the listing of OnRButtonDown */
02 void CMouseDrawView::OnRButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 m_CurrentPoint = point;
06 CView::OnRButtonDown(nFlags, point);
07 }
```

函数（通过右键单击视图类、选择 Properties 等方式添加到项目中）。该函数列于表 5.3。此函数实际上会在屏幕上放置与左键单击对应的线条。但是，在绘制线条之前，必须指定用于绘制的“笔”。表 5.3 中的第 05 行声明了名为 BluePen 的 CPen 类对象。CPen 是一个 MFC 类，旨在保存描述用于向窗口绘制线条的笔所需的信息。BluePen 的属性在第 06 行通过调用 CPen 的 CreatePen 成员函数来定义（完整详情可在 Visual C++ 帮助中找到）。在第 06 行的参数列表中，条目 PS_SOLID 表示将绘制一条实线。然后指定两像素的笔宽，最后指定颜色为蓝色。MFC 函数 RGB 用于在第

Table 5.3 Listing of OnLButtonDown from MouseDrawView.cpp

```
01 /* This is the listing of OnLButtonDown */
02 void CMouseDrawView::OnLButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CPen BluePen;
06 BluePen.CreatePen(PS_SOLID,2,RGB(0,0,255));
07 CClientDC aDC(this);
08 aDC.SelectObject(&BluePen);
09 aDC.MoveTo(m_CurrentPoint);
10 aDC.LineTo(point);
11 m_CurrentPoint = point;
12 CView::OnLButtonDown(nFlags, point);
13 }
```

06 行的参数列表。它定义了笔的红、绿、蓝颜色分量。每个 RGB 分量的范围可以是 0 到 255。在第 06 行中，红色为 0、绿色为 0、蓝色为 255 的值对应于亮蓝色笔。如果您对这种颜色系统不熟悉，可以轻松地进行探索，例如在 Microsoft Paint 中（通过单击主页 > 编辑颜色），您可以研究各种 RGB 选择的效果。

在表 5.3 中定义笔之后，OnLButtonDown 的第 07 行将当前窗口标识为客户端设备上下文 aDC。第 08 行随后使用 SelectObject 成员函数将 BluePen 分配为 aDC 的绘图对象。最后，第 09 行的 MoveTo 将笔移动到 m_CurrentPoint 指示的线条起点，第 10 行的 LineTo 绘制一条线到第 02 行参数列表中接收的“point”所给出的当前光标位置。绘制线条后，第 11 行将 m_CurrentPoint 更新为此次鼠标单击指定的点，以便下一次左键单击将从此点开始绘制一条线。第 12 行由应用程序向导提供。

在使用 MouseDraw 程序时，请注意，如果您的第一次鼠标单击使用的是左键，则绘制的第一条线起始于

![](img/38091df2d0fa8b61e4b8117934be7c84_170_0.png)

图 5.2 使用 MouseDraw 绘制的图形

点 (0,0)，即窗口的左上角。这对应于 CMouseDrawView 中 m_CurrentPoint 的初始设置。但是，如果第一次单击使用的是右键，则线条起始位置会被更新，随后的左键单击将绘制一条从更新后的起始位置开始的线。

MouseDraw 程序用于创建图 5.2 中所示的图像。在使用此程序时，请注意，如果在窗口中有绘图的情况下调整大小、最小化或最大化窗口，绘图将消失。在下一节中，我们将安排存储绘图数据，以便在需要进行窗口操作时可以重新绘制。

### 5.2 保存绘制的图像

如前一章第 4.4 节和第 4.5 节所演示的，数据的存储和重新显示是实现运行程序的窗口完整 Windows 功能（包括调整大小、恢复和最大化）的关键。在程序运行期间存储和重复使用数据的最通用策略是将该数据存储在文档类的成员变量中。我们在第 4.5 节的 KeyStrokeDMv 项目中以非常简单的方式介绍了该方法，在那里我们存储了按键信息。在本节的项目（名为 SimpleDraw）中，我们扩展了存储绘图数据的策略，以便在需要调整大小、恢复等时，可以由 OnDraw 函数轻松重新显示。

SimpleDraw 是一个使用应用程序向导默认设置配置的 MFC 标准风格单文档项目。它位于文件夹 Chap52_SimpleDraw 中，当然，您可以通过单击文件 SimpleDraw.sln 将其加载到 Visual C++ 中。构建并执行程序后，您会发现它允许使用鼠标按钮单击进行绘图，就像上一节的 MouseDraw 一样。但是，当您现在通过移动、恢复、最大化等方式进行窗口调整时，窗口中的绘图将正常重新显示并保持您的绘图状态。在此程序中，您还可能会注意到，如果启动时的第一次单击是左键单击，则第一条线将开始于窗口中心附近，而不是像在 MouseDraw 中那样开始于窗口的左上角。

![](img/38091df2d0fa8b61e4b8117934be7c84_172_0.png)

图 5.3 在向导窗口中添加 FPoint

#### 5.2.1 为 SimpleDraw 创建成员变量

SimpleDraw 具有存储绘制的线条图像并在需要时为正常 Windows 功能重新显示它的能力。我们将讨论可用于提供该功能的过程。第一步是向文档类 CSimpleDrawDoc 添加必要的成员变量。这些成员变量通过右键单击 CSimpleDrawDoc，然后单击“添加 > 添加变量”来显示“添加成员变量向导”来添加。图 5.3 的向导窗口显示了输入的数组名 FPoint 及其变量类型 CPoint。LPoint 同样被输入为文档类成员变量，NumLines 作为整数变量也被输入。

将这些变量添加到 CSimpleDrawDoc 后，可以在类视图窗口中展开类 CSimpleDrawDoc 以查看 NumLines、FPoint 和 LPoint 全部作为成员变量。在类视图窗口中双击其中一个变量名（例如 FPoint），将把编辑窗口移动到声明该变量的代码行



如图 5.4 所示。请注意，类 CSimpleDrawDoc 的声明中，所有三个变量声明都出现在一起。向导已自动将它们插入到位于头文件 SimpleDrawDoc.h 中的 CSimpleDrawDoc 声明中。此时，名称 FPoint 和 LPoint 的声明已就位。就我们的目的而言，必须通过向向导创建的两个 CPtr 声明添加 [100] 将这些数据成员转换为数组。因此，新的代码行变为 CPoint FPoint[100] 和 CPoint LPoint[100]。当然，整数 NumLines 的默认声明不需要任何调整。顺便说一句，在方便时，可以绕过“添加成员变量”向导，通过在适当位置编写变量声明代码，直接将成员变量插入到类声明中（无论是文档类还是视图类）。

![](img/38091df2d0fa8b61e4b8117934be7c84_173_0.png)

#### 图 5.4 显示 FPoint、LPoint、NumLines 的声明

表 5.4 显示了文档类 CSimpleDrawDoc 的构造函数清单。向导在函数的第 03–05 行插入了变量的默认初始化。我们已在第 03–05 行插入注释符号，用于禁用默认初始化（无论如何，请注意默认的 FPoint 和 LPoint 初始化对数组无效）。为了控制初始化，我们已将第 08–10 行添加到构造函数中。第 09 行和第 10 行定义了第一条线第一个点的 x 和 y 坐标。使用表 5.4 中所示的值，如果在不右键单击的情况下以初始左键单击启动 SimpleDraw，将生成一条从 (400,200) 开始的线，位于 SimpleDraw 窗口中心附近。

除了 FPoint 数组中的第一个条目外，其余数组条目仍未定义。如果有必要对它们进行初始化，我们可以轻松地在表 5.4 中添加一个循环，将所有条目设置为零或其他特定值。文档类中初始化的第二个选项是使用 OnNewDocument 函数。这有一些优势，我们将在 5.4 节的简单动画中探讨。

#### 表 5.4 来自 SimpleDrawDoc.cpp 的 CSimpleDrawDoc 清单

```
[01] /* This is the listing of CSimpleDrawDoc */
[02] CSimpleDrawDoc::CSimpleDrawDoc()
[03] // NumLines(0)
[04] // FPoint(0)
[05] // LPoint(0)
[06]
[07] { // TODO: add one-time construction code here
[08] NumLines = 0;
[09] FPoint[0].x = 400;
[10] FPoint[0].y = 200;
[11] }
```

#### 5.2.2 添加笔和绘图

SimpleDraw 中的下一个编程步骤是认识到，我们需要在多个视图类函数中使用此项目的蓝色笔。OnDraw 和 OnLButtonDown 都执行绘图操作。在这种情况下，最好将 CPen 对象设为视图类 CSimpleDrawView 的成员变量。可以通过在“类视图”窗口中右键单击 CSimpleDrawView，激活“添加成员变量”向导，并声明 CPen 对象 m_BluePen 来实现此操作。可以通过在“类视图”窗口中展开视图类并看到 m_BluePen 列为成员变量，来确认此操作已完成。“添加成员变量”向导不会为 CPen 对象创建初始化语句。我们通过直接将第 05 行添加到函数中，在表 5.5 所示的视图类构造函数 CSimpleDrawView 中初始化 m_BluePen。与之前的项目一样，CPen 成员函数 CreatePen 用于设置一个宽度为两像素的实心蓝色笔。将 m_BluePen 声明并初始化为成员变量后，它可供视图类中的任何函数使用，无需再次定义。

CSimpleDrawView 的 OnDraw 函数出现在表 5.6 中，是程序窗口首次打开以及每次调整大小后需要重绘窗口时执行的代码。第 07 行的第一行新增代码使用参数列表中的设备上下文指针 pDC 来选择 m_BluePen 进行绘图。请注意，如果此时有其他笔可用，本可以选择它们。第 08–11 行的 for 循环在屏幕上绘制任何存储的线条。它使用文档指针 pDoc 从文档中访问 NumLines，对于每条线，第 09 行的语句移动到线上的第一个点，第 10 行的语句绘制一条线到线上的第二个点。请注意，程序首次执行时，NumLines 将为零，for 循环不会执行，也不会绘制任何内容。下面将看到，随着通过鼠标单击绘制线条，鼠标函数

#### 表 5.5 来自 SimpleDrawView.cpp 的 CSimpleDrawView 清单

| 01 | /* 这是 CSimpleDrawView 的清单 */ |
| 02 | CSimpleDrawView::CSimpleDrawView() |
| 03 | { |
| 04 | // TODO: 在此处添加构造代码 |
| 05 | m_BluePen.CreatePen(PS_SOLID,2,RGB(0,0,255)); |
| 06 | } |

#### 表 5.6 来自 SimpleDrawView.cpp 的 OnDraw 清单

```
01 /* This is the listing of OnDraw */
02 void CSimpleDrawView::OnDraw(CDC* pDC)
03 {
04   CSimpleDrawDoc* pDoc = GetDocument();
05   ASSERT_VALID(pDoc);
06   if (!pDoc) return;
07   // TODO: add draw code for native data here
08   pDC->SelectObject(&m_BluePen);
09   for (int i = 0; i < pDoc->NumLines; i++) {
10   pDC->MoveTo(pDoc->FPoint[i]);
11   pDC->LineTo(pDoc->LPoint[i]);
12   }
```

已编码以递增 NumLines 并向 FPoint 和 LPoint 数组添加点。每当窗口被调整并需要重绘时，OnDraw 将执行并重新绘制由 NumLines 和数组 FPoint 和 LPoint 存储在文档中的图像。

鼠标单击的消息处理函数 OnRButtonDown 和 OnLButtonDown 是通过使用 CSimpleDrawView 类的“属性”窗口添加到视图类 CSimpleDrawView 中的。右键函数列于表 5.7 中，仅用于开始一条新线。但是，它必须能够访问文档，第 05 行为此目的获取文档指针 pDoc。第 06 行是唯一的其他自定义代码行。它使用文档指针直接将当前线第一个点的坐标设置为“point”，即在第 02 行的参数列表中接收到的当前光标位置。请注意，此处未递增 NumLines。还要注意，如果程序启动时用户的第一个输入是右键单击，FPoint[0] 将被设置为光标坐标，线条绘制将从该点开始。重复的右键单击只是重置线条的第一个点，直到接收到左键单击时才会递增 NumLines。

#### 表 5.7 来自 SimpleDrawView.cpp 的 OnRButtonDown 清单

```
01 /* This is the listing of OnRButtonDown */
02 void CSimpleDrawView::OnRButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleDrawDoc* pDoc = GetDocument();
06 pDoc->FPoint[pDoc->NumLines] = point;
07 CView::OnRButtonDown(nFlags, point);
08 }
```

左键按下函数如下表 5.8 所示，是 SimpleDraw 中我们函数中工作量最大的一个。每次左键单击都会完成一次线条绘制操作。NumLines 会递增，当前 LPoint 和下一个 FPoint 的坐标会设置为当前光标位置。OnLButtonDown 的第 05 行获取指针 pDoc 以允许访问文档。第 06 行获取客户端设备上下文 aDC 以表示当前窗口，第 07 行选择 m_BluePen 进行绘制（它可用，因为它是视图类成员变量）。第 08 行从文档中获取当前 NumLines 值，第 09 行移动到当前线第一个点的坐标。第 10 行实际上将蓝色线绘制到鼠标光标位置，第 11 行将光标位置保存为线上的最后一个点。第 12 行随后将下一条线的第一个点保存为此光标位置——预期绘制

#### 表 5.8 来自 SimpleDrawView.cpp 的 OnLButtonDown 清单

```
01 /* This is the listing of OnLButtonDown */
02 void CSimpleDrawView::OnLButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleDrawDoc* pDoc = GetDocument();
06 CClientDC aDC(this);
07 aDC.SelectObject(&m_BluePen);
08 int i = pDoc->NumLines;
09 aDC.MoveTo(pDoc->FPoint[i]);
10 aDC.LineTo(point);
11 pDoc->LPoint[i] = point;
12 pDoc->FPoint[i+1] = point;
13 pDoc->NumLines++;
14 CView::OnLButtonDown(nFlags, point);
15 }



连续行。最后，第 13 行递增文档中的 NumLines。请记住，如果希望开始新行，右键单击将覆盖 FPoint 坐标。第 14 行由应用程序向导提供。

SimpleDraw 项目的最终结果是一个程序，它将鼠标单击创建的图像存储在文档类成员变量中。这些成员变量可用于在需要刷新窗口时进行重绘操作。CSimpleDrawView 的 OnDraw 函数获取文档变量的访问权限，并在 Windows 操作系统响应用户最大化、还原、调整大小等命令调用它时重绘图像。您可能已经注意到，文档成员变量 NumLines、FPoint 和 LPoint 不符合我们的成员变量命名约定。这些变量专门定义用于在文档类和视图类之间共享信息，并且显然是文档类的成员变量。为简化此情况，我们省略了成员变量名称的标准“m_”前缀。

但是，我们将继续使用前缀来标识仅在同一类的函数之间传递的成员变量——无论是在视图类内部还是在文档类内部。而且，当认为有助于清晰度时，我们肯定会插入“m_”前缀。

### 5.3 带橡皮筋效果的绘制

我们继续讨论基本鼠标绘图操作的编程方法，通过在绘图过程中添加橡皮筋效果来增强我们的简单绘图程序。橡皮筋效果是熟悉的策略：按住鼠标按钮绘制一条线，并观察线条随鼠标光标移动而延伸或收回。我们的橡皮筋项目是 SimpleDrawRBnd。它是一个带有 MFC 标准样式和默认设置的单文档项目。它位于 Chap53_SimpleDrawRBnd 中。如果您构建并执行此程序，您会发现它的行为与 SimpleDraw 非常相似，但带有橡皮筋功能。右键单击将开始一条新行。单击并按住左键将允许您在移动鼠标时看到线条。松开左键会将线条留在屏幕上。

文档成员变量 NumLines、FPoint 和 LPoint 与之前一样再次在此使用，OnDraw 函数的结构将在必要时重绘窗口内容。

在 SimpleDrawRBnd 项目中，文档类与 SimpleDraw 不变。视图类的函数 OnDraw 和 OnRightButtonDown 也与之前的 SimpleDraw 项目完全相同（表 5.6 和 5.7），此处不再赘述。CPen 类的变量 m_BluePen、CPoint 类的 m_OldPoint 以及 CString 变量 m_LeftDown 均已设为视图类 CSimpleDrawRBndView 的成员变量。这些变量在表 5.9 的视图类构造函数中初始化。我们已注释掉第 03 行和第 04 行中的默认初始化，并用第 07–10 行中的我们自己的初始化替换了它们。成员变量 m_OldPoint 用于橡皮筋操作，我们已在第 07 行和第 08 行将其坐标初始设置为 (0,0)。第 09 行将 m_LeftDown 初始化为 "No"。此变量用于跟踪左键状态。当然，第 10 行定义蓝色笔。

表 5.10 的函数 OnLButtonDown 是 Windows 消息 WM_LBUTTONDOWN 的处理程序。与之前一样，它是使用属性窗口添加到视图类中的。表 5.10 所示的代码已输入到 Visual C++ 编辑窗口中。当接收到左键单击时，OnLButtonDown 的第 05 行调用 GetDocument 函数以标识与窗口关联的文档。第 06 行

### 表 5.9 SimpleDrawRBndView.cpp 中的 CSimpleDrawRBndView 清单

| 行 | 代码 |
| :--- | :--- |
| 01 | /* This is the listing of CSimpleDrawRBndView */ |
| 02 | CSimpleDrawRBndView::CSimpleDrawRBndView() |
| 03 | // m_OldPoint(0) |
| 04 | // m_LeftDown(T("")) |
| 05 | { |
| 06 | // TODO: add construction code here |
| 07 | m_OldPoint.x=0; |
| 08 | m_OldPoint.y=0; |
| 09 | m_LeftDown = "No"; |
| 10 | m_BluePen.CreatePen(PS_SOLID,2,RGB(0,0,255)); |
| 11 | } |

### 表 5.10 SimpleDrawRBndView.cpp 中的 OnLButtonDown 清单

```
/* This is the listing of OnLButtonDown */
void CSimpleDrawRBndView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleDrawRBndDoc* pDoc = GetDocument();
    m_LeftDown = "Yes";
    CClientDC aDC(this);
    aDC.SelectObject(&m_BluePen);
    int i = pDoc->NumLines();
    aDC.MoveTo(pDoc->FPoint[i]);
    aDC.LineTo(point);
    m_OldPoint = point;
    CView::OnLButtonDown(nFlags, point);
}
```

通过将成员变量 m_LeftDown 设置为 "Yes" 来记录左键已按下。第 07 行和第 08 行标识表示窗口的对象 aDC，并为在其中绘图选择 m_BluePen。在第 09 行，使用文档指针检索 NumLines 的当前值，第 10 行移动到此行上的第一个点，准备绘图。第 11 行绘制到当前光标位置的初始线。但是请注意，此当前点在第 12 行立即变为 m_OldPoint，以预料可能的橡皮筋操作。

当程序窗口中注意到鼠标移动时，将调用函数 OnMouseMove（通过属性窗口添加到视图类）来处理 Windows 消息 WM_MOUSEMOVE。此函数出现在表 5.11 的清单中。在第 05–07 行，标识文档指针并准备好 m_BluePen 以进行绘图。执行橡皮筋操作的基本策略是绘制一条背景色线以擦除先前鼠标光标位置的线，然后使用正确的颜色在新光标位置绘制一条新线。这可以通过定义两个笔并在操作之间交换它们来完成（在这种情况下，带有 RGB (255,255,255) 的 WhitePen 将有助于擦除）。但是，交换笔的替代方法是利用 CDC 成员函数

### 表 5.11 SimpleDrawRBndView.cpp 中的 OnMouseMove 清单

| 01 | /* This is the listing of OnMouseMove */ |
| 02 | void CSimpleDrawRBndView::OnMouseMove(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | CSimpleDrawRBndDoc* pDoc = GetDocument(); |
| 06 | CClientDC aDC(this); |
| 07 | aDC.SelectObject(&m_BluePen); |
| 08 | aDC.SetROP2(R2_NOTXORPEN); |
| 09 | if (m_LeftDown == "Yes") { |
| 10 | aDC.MoveTo(pDoc->FindPoint(pDoc->NumLines())); |
| 11 | aDC.LineTo(m_OldPoint); |
| 12 | aDC.MoveTo(pDoc->FindPoint(pDoc->NumLines())); |
| 13 | aDC.LineTo(pDoc->FindPoint(pDoc->NumLines())); |
| 14 | aDC.LineTo(point); |
| 15 | m_OldPoint = point; |
| 16 | } |
| 17 | CView::OnMouseMove(nFlags, point); |

旨在便于此类操作。SetROP2 函数控制“光栅操作”，即绘制到屏幕。您可以在 Visual C++ 帮助中查看其所有详细信息。默认情况下，绘图操作以光栅操作模式 R2_COPYPEN 执行。这意味着，当为绘图选择了笔颜色时，它将直接用于绘图操作。我们使用第 08 行来覆盖默认值以满足我们的橡皮筋需求，并将 R2_NOTXORPEN 指定为操作模式。这意味着每当在像素处进行绘图时，将执行“异或”逻辑操作。对于我们选择的蓝色笔，这意味着如果像素是白色，它将被着色为蓝色。如果像素已经是蓝色，它将被着色为白色以擦除它。以这种方式，现有线条会自动擦除，新线条会自动绘制。

第 10–13 行的绘图操作受第 09 行 if 语句的保护，仅在鼠标移动期间左键按下时才会执行。在第 10 行，笔移动到当前行上的第一个点。第 11 行然后绘制到 m_OldPoint 的线，并且因为



### 表 5.12 SimpleDrawRBndView.cpp 中 OnLButtonUp 的清单

```
01 /* This is the listing of OnLButtonUp */
02 void CSimpleDrawRBndView::OnLButtonUp(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleDrawRBndDoc* pDoc = GetDocument();
06 m_LeftDown = "No";
07 pDoc->LPoint[pDoc->NumLines] = point;
08 pDoc->NumLines++;
09 pDoc->FPoint[pDoc->NumLines] = point;
10 CView::OnLButtonUp(nFlags, point);
11 }
```

由于“异或”操作，这会擦除任何现有线条。第 12 行将笔移回线条的起点。第 13 行然后绘制一条新的蓝色线条到当前光标位置“point”，该位置作为函数参数接收。第 14 行重置 m_OldPoint，为下一次擦除操作做准备。在移动鼠标期间，新线条会被多次绘制、擦除和重绘。对于使用橡皮筋线条创建图纸的用户来说，这个过程看起来非常连续。

当左鼠标按钮释放时，橡皮筋过程停止。这会生成一条 Windows 消息，由表 5.12 所示的视图类函数 OnLButtonUp 处理（当然，这是通过属性窗口创建的）。再次，该函数在第 05 行获取文档指针。第 06 行将 m_LeftDown 设置为“No”，使鼠标移动函数停止运行，并保留最后一条橡皮筋线条在屏幕上显示。第 07 行记录当前线条上的最后一点，将当前 LPoint 设置为当前鼠标位置。第 08 行递增 NumLines，为下一条线条做准备。第 09 行将下一条线条的第一点设置为当前鼠标位置。最后，OnRButtonDown 保持与表 5.7 一致，以便单击右鼠标按钮会在 OnRButtonDown 中重置 FPoint 以开始一条新线。

### 5.4 移动图像 — 简单的动画形式

在第 5.2 节中，我们介绍了一种存储线条图的策略。在该节中，我们定义了文档类成员变量来存储由鼠标单击生成的图纸。我们在 OnDraw 函数中使用了该文档信息，作为提供 Windows 功能的一部分。这种存储和检索图纸的策略有广泛的应用，在本节中，我们将演示几种使用图纸存储进行简单动画的方法。

我们组装的示例项目名为 SimpleAnimate，你可以在文件夹 Chap54_SimpleAnimate 中找到它。构建并运行 SimpleAnimate 后，你应该能看到图 5.5 所示的图纸。但这个程序有趣的部分需要用户提供一些输入，例如，尝试在程序窗口中单击左鼠标按钮并移动鼠标。在讨论生成的图像运动如何发生之前，让我们先看看表 5.13 所示的 SimpleAnimate 项目的 OnNewDocument 函数。该函数是文档类的标准部分，由 Windows 在程序初始执行时以及请求“新”文档时调用（在程序运行期间单击文件 > 新建或相应的工具栏按钮）。

![](img/38091df2d0fa8b61e4b8117934be7c84_183_0.png)

图 5.5 SimpleAnimate 的启动图纸

我们插入到 OnNewDocument 中的代码根据我们的需求初始化文档。我们使用它为文档成员变量 NumLines、FPoint 和 LPoint 提供初始值，如表 5.13 所示。因此，构造函数 CSimpleAnimateDoc 中不执行成员变量初始化。一个名为 NoseTip 的 CPoint 对象已作为文档类的成员变量创建，用于定位我们的简单面部。它还在 OnNewDocument 的第 08 行和第 09 行中初始化，其中其 x 和 y 坐标设置为 (100,100)。第 10 行设置 NumLines = 12，对应构成面部图像的十二条线条。每条线条的 FPoint 和 LPoint 坐标显示在第 11–22 行。如果你愿意，可以用铅笔和纸研究这些点坐标（它们就是这么生成的）。这些线条基于一个坐标系描述了我们在图 5.5 中看到的简单面部，在该坐标系中“鼻尖”位于 (0, 0)。第 23 行是应用程序向导提供的默认编程的一部分。

### 表 5.13 SimpleAnimateDoc.cpp 中 OnNewDocument 的清单

```
01 /* This is the listing of OnNewDocument */
02 BOOL CSimpleAnimateDoc::OnNewDocument()
03 {
04     if (!CDocument::OnNewDocument())
05         return FALSE;
06     // TODO: add reinitialization code here
07     // (SDI documents will reuse this document)
08     NoseTip.x = 100;
09     NoseTip.y = 100;
10     NumLines = 12;
11     FPoint[0].x = 0; FPoint[0].y = 0; LPoint[0].x = -20; LPoint[0].y = -10;
12     FPoint[1].x = 0; FPoint[1].y = 0; LPoint[1].x = -20; LPoint[1].y = -50;
13     FPoint[2].x = -50; FPoint[2].y = -40; LPoint[2].x = -40; LPoint[2].y = -60;
14     FPoint[3].x = -40; FPoint[3].y = -60; LPoint[3].x = -60; LPoint[3].y = -60;
15     FPoint[4].x = -60; FPoint[4].y = -60; LPoint[4].x = -50; LPoint[4].y = -40;
16     FPoint[5].x = 10; FPoint[5].y = -40; LPoint[5].x = 20; LPoint[5].y = -60;
17     FPoint[6].x = 20; FPoint[6].y = -60; LPoint[6].x = 0; LPoint[6].y = -60;
18     FPoint[7].x = 0; FPoint[7].y = -60; LPoint[7].x = 10; LPoint[7].y = -40;
19     FPoint[8].x = -60; FPoint[8].y = -70; LPoint[8].x = -40; LPoint[8].y = -70;
20     FPoint[9].x = 0; FPoint[9].y = -70; LPoint[9].x = 20; LPoint[9].y = -70;
21     FPoint[10].x = -30; FPoint[10].y = 10; LPoint[10].x = -10; LPoint[10].y = 20;
22     FPoint[11].x = -10; FPoint[11].y = 20; LPoint[11].x = 10; LPoint[11].y = 10;
23     return TRUE;
24 }
```

SimpleAnimate 项目的 OnDraw 函数清单如表 5.14 所示。该函数仅对第 5.2 节和第 5.3 节中使用的形式进行了轻微修改。第 08–14 行的 for 循环显示存储在文档类 FPoint 和 LPoint 数组中的图纸。这个新版本 OnDraw 的关键区别在于将 NoseTip 坐标添加到 FPoint 和 LPoint 中包含的每个存储绘图点。第 09–12 行包含一个求和，它转换 FPoint 和 LPoint 数组中的存储点，使它们相对于 NoseTip 坐标显示。第 13 行和第 14 行的 MoveTo 和 LineTo 操作然后绘制图像中的每条线条。在我们简单面部的初始绘图中，鼻尖位于 OnNewDocument 中指定并显示在图 5.5 中的 (100,100) 位置。可以通过更改 NoseTip 的坐标值来创建图像的移动，以更改 OnDraw 函数绘制的图像位置。在此 SimpleAnimate 程序中，NoseTip 可以通过各种鼠标或键盘交互更改，我们将在以下部分讨论。

### 表 5.14 SimpleAnimateView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw */
02 void CSimpleAnimateView::OnDraw(CDC* pDC)
03 {
04     CSimpleAnimateDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if (!pDoc)return;
06     // TODO: add draw code for native data here
07     pDC->SelectObject(&m_BluePen);
08     for (int i=0; i < pDoc->NumLines; i++) {
09         int Fx = pDoc->FPoint[i].x + pDoc->NoseTip.x;
10         int Fy = pDoc->FPoint[i].y + pDoc->NoseTip.y;
11         int Lx = pDoc->LPoint[i].x + pDoc->NoseTip.x;
12         int Ly = pDoc->LPoint[i].y + pDoc->NoseTip.y;
13         pDC->MoveTo(Fx,Fy);
14         pDC->LineTo(Lx,Ly);
15     }
16 }
```

#### 5.4.1 通过鼠标输入移动

当用户在 SimpleAnimate 程序中单击左鼠标按钮时，表 5.15 中列出的 OnLButtonDown 函数将被激活。该函数将 NoseTip 坐标设置为鼠标光标位置，并立即将图纸移动到该位置。具体来说，第 05 行获取活动文档的指针，第 06 行使用该指针更改 NoseTip 的坐标值。第 07 行将视图类成员变量 m_LeftDown 设置为“Yes”，以记录左键正在按下并为可能的鼠标移动做准备。在第 08 行，为文档调用函数 UpdateAllViews。此 MFC 函数（之前在第 4.5 节中提到）在文档基类 CDocument 中提供。带有参数 NULL 时，它更新所有携带文档视图的设备上下文。在我们的情况中，这意味着打开的窗口被擦除，并且调用 OnDraw 函数使用新的 NoseTip 坐标重绘我们的面部。请注意，m_LeftDown 的初始值在构造函数 CSimpleAnimateView 中设置为“No”。当左键再次释放时，OnLButtonUp 函数（此处未列出）仅将 m_LeftDown 设置回“No”。

#### 表 5.15 SimpleAnimateView.cpp 中 OnLButtonDown 的清单

| 行号 | 内容 |
|------|---------|
| 01 | /* This is the listing of OnLButtonDown */ |
| 02 | void CSimpleAnimateView::OnLButtonDown(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | CSimpleAnimateDoc* pDoc = GetDocument(); |
| 06 | pDoc->NoseTip = point; |
| 07 | m_LeftDown = "Yes"; |
| 08 | pDoc->UpdateAllViews(NULL); |
| 09 | CView::OnLButtonDown(nFlags, point); |
| 10 | } |





#### 表 5.16 SimpleAnimateView.cpp 中的 OnMouseMove 清单

```
01 /* This is the listing of OnMouseMove */
02 void CSimpleAnimateView::OnMouseMove(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CSimpleAnimateDoc* pDoc = GetDocument();
06     if (m_LeftDown == "Yes") {
07         pDoc->SetNoseTip = point;
08         pDoc->UpdateAllViews(NULL);
09     }
10     CView::OnMouseMove(nFlags, point);
11 }
```

下一个鼠标交互功能通过表 5.16 中列出的 OnMouseMove 函数提供。此函数被引入 SimpleAnimate 项目以处理“鼠标移动”Windows 消息。该函数第 05 行标识当前文档，第 06 行检查左键是否按下。如果是，第 07 行将 NoseTip 坐标设置为当前鼠标位置，由第 02 行参数列表中接收的“point”表示。然后，第 08 行为文档调用 UpdateAllViews 函数。这会导致窗口被清除，OnDraw 函数在新的 NoseTip 位置重绘面部。在按下左键的情况下，鼠标移动会导致我们的简单面部移动，鼻尖跟随光标。您可以执行程序并使用鼠标在屏幕上移动图像。请注意，窗口大小调整、最大化等操作会导致 OnDraw 重绘图像，以便图像保持在窗口中的适当位置。

#### 5.4.2 通过键盘输入进行移动

本程序还使用熟悉的 OnKeyDown 函数的功能，将 NoseTip 坐标的调整与键盘输入关联起来。对于 SimpleAnimate 项目，OnKeyDown 清单如表 5.17 所示。如预期，第 05 行的初始语句获取活动文档的指针。第 06 行将 KeyStruck 设置为

#### 表 5.17 SimpleAnimateView.cpp 中的 OnKeyDown 清单

```
01 /* This is the listing of OnKeyDown */
02 void CSimpleAnimateView::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleAnimateDoc* pDoc = GetDocument();
06 char KeyStruck = nChar;
07 if (KeyStruck == 37) { pDoc->NoseTip.x-=20; }
08 if (KeyStruck == 38) { pDoc->NoseTip.y-=20; }
09 if (KeyStruck == 39) { pDoc->NoseTip.x+=20; }
10 if (KeyStruck == 40) { pDoc->NoseTip.y+=20; }
11 if (KeyStruck == 'T' ) {SetTimer(1, 500, NULL);}
12 if (KeyStruck == 'S' )
13 KillTimer(1);
14 pDoc->NoseTip.x = 100;
15 pDoc->NoseTip.y = 100;
16 pDoc->UpdateAllViews(NULL);
17 CView::OnKeyDown(nChar, nRepCnt, nFlags);
18 }
```

为第 02 行中作为参数接收的键盘输入 nChar。然后，KeyStruck 由第 07–16 行的一系列 if 语句处理。向上、向下、向右和向左箭头键由 ASCII 码 37–40 表示。如果按下箭头键，第 07–10 行会将 NoseTip 坐标在相应方向上更改 20 像素。第 17 行对 UpdateAllViews 的调用会在新位置重绘图像。

OnKeyDown 函数的第 11 行提供了移动图像的另一种选项。如果接收到的击键是“T”，则通过调用 MFC SetTimer 函数来初始化 Windows 计时器。第 11 行中 SetTimer 的参数将计时器编号“1”设置为每 500 毫秒发送一次计时器消息。SetTimer 函数的最后一个 NULL 参数激活标准默认计时器选项。有关更多详细信息，请参阅 Visual C++ Help。对于击键输入“S”，第 12 行的 if 语句调用 MFC 函数 KillTimer（参数为“1”）来关闭计时器编号一。然后，第 14 和 15 行将 NoseTip 重置为其原始 (100,100) 坐标值。按下 S 键后，第 17 行的 UpdateAllViews 将在原始位置重新显示我们的简单面部。

#### 表 5.18 SimpleAnimateView.cpp 中的 OnTimer 清单

```
/* This is the listing of OnTimer */
void CSimpleAnimateView::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleAnimateDoc* pDoc = GetDocument();
    pDoc->NoseTip.x+=20;
    pDoc->NoseTip.y+=10;
    pDoc->UpdateAllViews(NULL);
    CView::OnTimer(nIDEvent);
}
```

表 5.18 中列出的 OnTimer 函数在计时器滴答时更改 NoseTip 坐标值。OnTimer 函数在每个滴答时响应 Windows 计时器消息 (WM_TIMER)。它是通过使用“属性”窗口将消息处理程序函数添加到视图类而创建的。每当接收到计时器消息时，计时器编号会作为第 02 行所示的唯一 OnTimer 参数接收。此处我们只有一个活动计时器，因此无需测试事件（即计时器）编号。对于多个定时操作，检查计时器编号将是必要的。惯例上，第 05 行标识感兴趣的文档，然后第 06 和 07 行通过分别将 NoseTip 的 x 和 y 坐标递增 20 像素和 10 像素来创建动画移动。第 08 行调用 UpdateAllViews 函数，以在每个计时器滴答时重绘新定位的图像。

使用上述键盘控制，按下箭头键可以根据需要将面部在屏幕上前后和上下移动。如果按下 T，计时器激活会导致绘图以半秒间隔的增量在屏幕上横向和纵向移动。按定时间隔移动图像的原理是动画的基础，高质量动画围绕以足够快的速度生成良好图像以显得逼真这一原理展开。正如按下 T 会启动我们的简单动画一样，按下 S 会停止计时器并将绘图返回到其原始位置。顺便说一句，请注意，在启用键盘控制的同时，鼠标移动选项仍然保持活动状态，事实上，您会发现可以独立使用任一控制模式。

### 5.5 包含圆形

到目前为止，本章的示例一直专注于使用 MFC 函数 MoveTo 和 LineTo 绘制简单直线。当然，更通用的绘图操作在计算机图形程序中是常规执行的，本节的目的是提供对更复杂的绘图过程及能够处理不同形状的程序组织的一些了解。

我们的示例项目是 SimpleDrawCirc。要开发它，我们回到了第 5.2 节的原始 SimpleDraw 程序，然后添加了圆形绘制功能。您可以在文件夹 Chap55_SimpleDrawCirc 中找到此示例。它是使用应用程序向导以 MFC 标准样式创建的单文档项目。如果构建并执行该程序，您将能够像在原始 SimpleDraw 程序中一样绘制线条（左键单击绘制一条线，右键单击开始一条新线）。但是，现在按键盘上的 C 键会进入“圆形模式”，系统会提示您使用右键单击定义圆心，并使用左键单击指定半径并执行圆形绘制。一个简单的错误测试会拒绝在右键单击定位圆心之前进行的任何左键单击。您可以通过按键盘上的 L 键返回“线条模式”。线条和圆形都存储在文档类中，以便 OnDraw 根据需要刷新程序窗口。

#### 5.5.1 绘制和存储圆形

本程序的基础是一个名为 DrawCirc 的自制圆形绘制函数。它使用中心位置和半径作为输入参数来绘制圆形。DrawCirc 是通过在“类视图”窗口中右键单击 CSimpleDrawCircView，然后使用“添加成员函数”向导，作为视图类的成员函数创建的。

![](img/38091df2d0fa8b61e4b8117934be7c84_191_0.png)

图 5.6 绘制圆形的一段

DrawCirc 可以从视图类中的任何位置直接调用以执行圆形绘制操作。顺便说一句，MFC 绘图函数 Ellipse 和 Arc 在 CDC 类中提供，可随时用于绘制圆形。我们在本示例中使用了自己的 DrawCirc 函数，以展示基于小段单独直线绘制曲线形状的过程细节。圆形绘制操作的几何如图 5.6 所示，该函数的清单如表 5.19 所示。所使用的绘图方法被称为“参数绘制”，因为我们使用圆角 Phi 作为参数来生成圆上点的坐标。对于 Phi 的每个值，我们确定 xp 和 yp 的相应像素坐标值，圆是通过将 Phi 从 0 递增到 2π 弧度（0 到 360 度）的一系列小直线绘制而成的。

在表 5.19 中，第 02 行的参数列表显示圆心位置为 CPoint 对象 Center，以及圆形半径 Radius。第 04 行获取设备上下文 aDC，第 05 行选择蓝色笔。Phi is



#### 表 5.19 SimpleDrawCircView.cpp 中 DrawCirc 的清单

```
01 /* This is the listing of DrawCirc */
02 void CSimpleDrawCircView::DrawCirc(CPoint Center, double Radius)
03 {
04 CClientDC aDC(this);
05 aDC.SelectObject(&m_BluePen);
06 double Phi = 0;
07 int nseg = 50;
08 double DPhi=2.*3.14159/nseg;
09 aDC.MoveTo((int)(Center.x + Radius), (int)Center.y);
10 for (int i = 1; i<=nseg; i++) {
11 Phi+=DPhi;
12 int xp = int(Center.x + Radius * cos(Phi));
13 int yp = int(Center.y + Radius * sin(Phi));
14 aDC.LineTo(xp, yp);
15 }
16 }
```

在行 06 中初始化为零，圆中使用的直线段数量在行 07 中设置为五十。角增量 DPhi 在行 08 中根据分段数量（2π/nseg）设置。

行 09 将移动到圆上 Phi = 0 的位置。然后，行 10–15 的 for 循环围绕圆周移动，使用小直线段进行绘制。行 11 在每个步骤中递增 Phi。行 12 和 13 根据图 5.6 中的三角函数方程设置像素坐标 xp 和 yp，而行 14 使用 LineTo 函数绘制各个线段。请注意，图 5.6 采用传统格式呈现，y 轴垂直向上。当然，Windows 的 y 轴是向下的，因此 DrawCirc 函数在显示窗口中实际绘制圆的方向是顺时针，而不是图 5.6 中的逆时针方向。

表 5.20 中所示 OnDraw 函数的清单清楚地体现了我们直线和圆的数据存储组织方式。在本项目的文档类 CSimpleDrawCircDoc 中，我们添加了成员变量 NumCircs、CircCenter 和 CircRadius，用于存储圆的数量以及每个圆的中心和半径。这些项目是我们之前使用的直线数据成员变量之外的补充。我们将所有必需成员变量的初始化移至 OnNewDocument，以便在运行程序中单击“文件”>“新建”可清除屏幕并开始新绘图。OnDraw 函数在表 5.20 代码的行 08–11 中绘制直线。它在行 08 从文档中获取 NumLines，然后在行 09 和 10 中使用 MoveTo 和 LineTo 函数绘制每条直线。行 12–14 的 for 循环以类似方式处理圆。NumCircs 在行 12 从文档中获取以控制 for 循环。圆心和半径从文档中检索，并在行 13 中放入 DrawCirc 参数列表。每个圆由行 13 中的 DrawCirc 函数绘制，使用上述过程并如表 5.19 所示。

#### 5.5.2 控制绘图模式

现在让我们来看看绘图模式之间的切换以及绘图过程中存储圆和直线数据的过程。目前，我们使用按键来切换绘图模式。表 5.21 的 OnKeyDown 函数包含关键代码。视图类成员变量 m_DrawMode 标识当前绘图

#### 表 5.21 SimpleDrawCircView.cpp 中 OnKeyDown 的清单

```
01 /* This is the listing of OnKeyDown */
02 void CSimpleDrawCircView::OnKeyDown(UINT nChar,
03 UINT nRepCnt, UINT nFlags)
04 {
05 // TODO: Add your message handler code here and/or call default
06 CSimpleDrawCircDoc* pDoc = GetDocument();
07 CClientDC aDC(this);
08 char KeyChar = nChar;
09 if (KeyChar == 'C') {
10 m_Mode = "Circles";
11 aDC.TextOut(10, 5, "Circles");
12 aDC.TextOut(10, 25, "right click for circle center.");
13 aDC.TextOut(10, 45, "left click for radius.");
14 }
15 if (KeyChar == 'L') {
16 m_Mode = "Lines";
17 pDoc->UpdateAllViews(NULL);
18 }
19 CView::OnKeyDown(nChar, nRepCnt, nFlags);
20 }
```

模式。它在构造函数 CSimpleDrawCircView 中初始化为“Lines”，以便程序开始执行时准备好绘制直线。当按下 C 键时，表 5.21 中行 08 的 if 语句条件成立，并执行行 09–13 的代码。在行 09 中，绘图模式设置为“Circles”，然后行 10–12 在显示区域左上角放置圆形绘制提示的三行文本。请注意，我们在这里没有使用第 4 章中使用的 Format 函数。如果显示的是不带格式的简单文本行，可以直接在 TextOut 函数中将其定义为字符串。当键盘上按下 L 键时，行 14 的 if 语句条件成立，绘图模式由行 15 设置为“Lines”，然后在行 16 调用 UpdateAllViews 函数。这将导致执行 OnDraw 函数，该函数清除窗口并重新绘制当前图形。在重新绘制过程中，圆形绘制提示消失。行 18 由应用程序向导提供。

#### 表 5.22 SimpleDrawCircView.cpp 中 OnRButtonDown 的清单

```
/* This is the listing of OnRButtonDown */
void CSimpleDrawCircView::OnRButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleDrawCircDoc* pDoc = GetDocument();
    if (m_DrawMode == "Lines") { pDoc->FPoint[pDoc->NumLines] = point; }
    if (m_DrawMode == "Circles") {
        pDoc->CircCenter[pDoc->NumCircs] = point;
        m_CenterSet = "Yes";
    }
    CView::OnRButtonDown(nFlags, point);
}
```

使用 m_DrawMode 给定的绘图模式，右键和左键单击可分别绘制单独的直线或圆，并存储描述它们的数据。函数 OnRButtonDown 列于表 5.22 中。如果绘图模式为“Lines”，则执行行 06 的语句，将新直线的起点 FPoint 设置为当前鼠标位置。如果绘图模式为“Circles”，则行 08 将 CircCenter 中的坐标设置为鼠标位置。然后行 09 将变量 m_CenterSet 设置为“Yes”，表示该圆的中心坐标已设置。如果在直线模式下接收到连续的右键单击，则行 06 的语句只是将下一条要绘制的直线的起点重置为新右键单击处的鼠标位置。直到接收到左键单击才会绘制直线。同样，在圆形模式下，行 08 允许连续的右键单击反复将下一个圆的中心重置为新的鼠标位置。直到接收到左键单击才会绘制圆。

OnLButtonDown 函数处理左键单击，如表 5.23 的清单所示。当绘图模式设置为“Lines”时，适用行 09–14。行 09 从文档中恢复 NumLines，行 10 和 11 将直线从起点绘制到接收到左键单击时的鼠标位置。然后，行 12–14 将 LPoint、下一个 FPoint 和递增后的 NumLines 存储在文档类成员变量中。如果绘图模式为“Circles”且圆心已通过右键单击设置，则行 17–22 计算并存储圆数据并绘制圆。行 17 从文档中获取 NumCircs。行 18 获取鼠标单击点相对于圆心 x 坐标的 x 位置，行 19 获取鼠标单击点相对于圆心 y 坐标的 y 坐标。然后，行 20 和 21 计算圆半径并将其存储在文档中。行 22 调用 DrawCirc 函数，使用指定的中心坐标和半径绘制圆。最后，行 23 递增 NumCircs 以准备新圆，行 24 将 m_CenterSet 重置为“No”，以便在接收到右键单击之前

#### 表 5.23 SimpleDrawCircView.cpp 中 OnLButtonDown 的清单

```
/* This is the listing of OnLButtonDown */
void CSimpleDrawCircView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CSimpleDrawCircDoc* pDoc = GetDocument();
    CClientDC aDC(this);
    aDC.SelectObject(&m_BluePen);
    if (m_DrawMode == "Lines") {
        int i = pDoc->NumLines;
        aDC.MoveTo(pDoc->FPoint[i]);
        aDC.LineTo(point);
        pDoc->LPoint[i] = point;
        pDoc->FPoint[i+1] = point;
        pDoc->NumLines++;
    }
    if ((m_DrawMode == "Circles") && (m_CenterSet == "Yes")) {
        int j = pDoc->NumCircs;
        int dx = point.x - pDoc->CircCenter[j].x;
        int dy = point.y - pDoc->CircCenter[j].y;
        double RadSq = dx*dx+dy*dy;
        pDoc->CircRadius[j] = sqrt(RadSq);
        DrawCirc(pDoc->CircCenter[j], pDoc->CircRadius[j]);
        pDoc->NumCircs++;
        m_CenterSet = "No";
    }
    CView::OnLButtonDown(nFlags, point);
}





![](img/38091df2d0fa8b61e4b8117934be7c84_197_0.png)

图 5.7 SimpleDrawCirc 中的圆形模式绘图

另一次左键单击将在圆形模式下处理。图 5.7 显示了 SimpleDrawCirc 在圆形模式下的窗口，并包含示例线条和圆形绘图。从图形外观来看，很明显这里有一个吸附到网格选项会很有用，以便进行精确绘图。我们将在下一节讨论吸附到网格。

### 5.6 吸附到网格和将数据保存到文件

在本章的第 5.1 节和第 5.2 节中，我们介绍了在 Windows 环境中进行线条绘图的最基本思路。第 5.1 节展示了如何使用鼠标单击进行绘图，第 5.2 节展示了如何使用文档类成员变量来存储绘图，并使其可供 OnDraw 根据需要为 Windows 更新重新绘制。我们现在回到第 5.2 节的原始 SimpleDraw 程序，并对其进行扩展，以说明交互式编程中另外两个重要功能的编程概念：使用吸附到网格进行精确绘图以及将绘图保存到文件。

下一个示例项目名为 SimpleDrawSnap，位于文件夹 Chap56_SimpleDrawSnap 中。它是一个带有 MFC 标准样式和所有设置默认值的单文档项目。与之前一样，单击 Chap56_SimpleDrawSnap 中的 SimpleDrawSnap.sln 文件将项目加载到 Visual C++ 中，你可以构建并执行它。请注意，像素网格是显示的一部分。另请注意，如果你使用左键和右键单击绘制线条（这里不包含橡皮筋效果），你会看到线条开始和结束于像素网格上的位置。你也可以使用文件 > 另存为、文件 > 打开等来存储和检索绘图。我们将在下面更详细地讨论所有这些内容。

让我们通过查看其 OnDraw 函数（如表 5.24 所示）来开始研究 SimpleDrawSnap。其形式与第 5.2 节中原始 SimpleDraw 项目的 OnDraw 函数几乎相同，但现在包含了像素网格。网格由第 07–09 行的嵌套 for 循环绘制到窗口中。第 07 行开始的第一个 for 循环将像素坐标 xp 从 0 移动到 1000，增量为 10。第 08 行的下一个 for 循环将像素坐标 yp 从 0 移动到 800，增量为 10。然后，第 08 行的 SetPixel 语句逐列在屏幕上放置像素，直到屏幕被以 10 单位间隔排列的像素网格填满。网格密度和像素值范围可以

### 表 5.24 SimpleDrawSnapView.cpp 中的 OnDraw 清单

```
01 /* This is the listing of OnDraw */
02 void CSimpleDrawView::OnDraw(CDC* pDC)
03 {
04     CSimpleDrawSnapDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if (!pDoc)return;
06     // TODO: add draw code for native data here
07     for (int xp=0;xp<1000;xp+=10) {
08         for (int yp=0;yp<800;yp+=10) {pDC->SetPixel(xp,yp,0); }
09     }
10     pDC->SelectObject(&m_BluePen);
11     for (int i=0; i < pDC->NumLines(); i++) {
12         pDC->MoveTo(pDC->FPoint[i]);
13         pDC->LineTo(pDC->LPoint[i]);
14     }
15 }
```

可根据需要调整以填充窗口或屏幕。OnDraw 的其余部分使用现在熟悉的文档成员变量 NumLines、FPoint 和 LPoint 来重新生成线条绘图。第 04 行获取文档指针，第 10 行选择 m_BluePen（视图类成员变量）用于绘图，以便第 11–14 行的 for 循环可以绘制存储的线条。

编程 SimpleDrawSnap 的下一步需要一种策略，在发生鼠标单击时确定鼠标光标位置最近的网格点。有了这样的策略，绘图过程中的每次鼠标单击都可以重定向到最近的网格点，从而可以在精确放置的点上进行绘图。事实上，除了调用最近网格点函数外，SimpleDrawSnap 的鼠标按钮消息函数 OnRButtonDown 和 OnLButtonDown 与 SimpleDraw 的原始函数几乎相同。最近网格点函数执行“吸附到网格”。这可以从我们在表 5.25 中显示的 OnRButtonDown 清单中看出。OnRButtonDown 的第 06 行通过调用准备好的函数 NearestGridPoint 执行向最近网格点的转移。该函数接收指向光标对象“point”的指针（CPoint*），并评估鼠标位置相对于像素网格点的位置。然后，它将“point”的坐标替换为鼠标光标最近的网格点。类似的语句已插入到消息处理函数 OnLButtonDown 中。

NearestGridPoint 函数是通过在 ClassView 窗口中右键单击类名 CSimpleDrawSnapView，然后使用“添加成员函数向导”添加 NearestGridPoint 创建的。该

### 表 5.25 SimpleDrawSnapView.cpp 中的 OnRButtonDown 清单

```
01 /* This is the listing of OnRButtonDown */
02 void CSimpleDrawSnapView::OnRButtonDown(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CSimpleDrawSnapDoc* pDoc = GetDocument();
06 NearestGridPoint(&point);
07 pDoc->FPoint[pDoc->NumLines] = point;
08 CView::OnRButtonDown(nFlags, point);
09 }
```

该过程最初在第 4.4 节中针对 WriteToScreen 函数进行了讨论。但是，在此情况下，CPoint* 作为参数类型输入，PtClickedPoint（单击点的指针）作为 NearestGridPoint 函数的参数名称输入，单击“添加”按钮将其作为参数包含。

向导为 NearestGridPoint 创建的函数当然只是一个准备编码的空白模板。编程后，它如表 5.26 所示。输入参数（CPoint* PtClickedPoint）在第 02 行显示，并提供对鼠标光标位置的访问。在第 06 和 07 行，PointX 和 PointY 被设置为光标位置的坐标值。然后，第 08–21 行的嵌套 for 循环遍历像素以找到最接近光标的像素。该策略是一个简单的排序过程，第 12 行的 if 语句确保只有最接近的像素才会经过仔细测试。对于这些最接近的像素，第 13 行计算从光标位置到像素的距离平方。第 14–18 行的 if 语句块检查最小距离平方，以便当 for 循环遍历所有像素时，变量 SavX 和 SavY 保留最接近像素的坐标。最后，指针 PtClickedPoint 在第 22 和 23 行用于将单击鼠标点的坐标替换为其最近网格点的坐标。当然，此排序过程的效率可以大大提高，但我们将其作为感兴趣读者的练习留待解决。

### 表 5.26 SimpleDrawSnapView.cpp 中的 NearestGridPoint 清单

```
/* This is the listing of NearestGridPoint */
void CSimpleDrawSnapView::NearestGridPoint(CPoint* PtClickedPoint)
{
    double SavSqDis= 1.0E+06;
    int SavX, SavY, dx, dy;
    int PointX = PtClickedPoint->x;
    int PointY = PtClickedPoint->y;
    for (int xp=0;xp<1000;xp=xp+10) {
    for(int yp=0;yp<800;yp=yp+10) {
    dx = abs(xp - PointX);
    dy = abs(yp - PointY);
    if(dx<10 && dy<10) {
    double SqDis = dx*dx + dy*dy;
    if (SqDis < SavSqDis) {
    SavSqDis = SqDis;
    SavX = xp;
    SavY = yp;
    }
    }
    }
    }
    PtClickedPoint->x = SavX;
    PtClickedPoint->y = SavY;
}
```

#### 5.6.1 将绘图数据保存到文件

如果你已构建并执行了 SimpleDrawSnap 程序，你会发现吸附到网格功能使得创建带有平行线和垂直线的精确绘图相对容易。管理绘图过程的下一步是能够保存生成的绘图。MFC 函数“Serialize”作为文档类的标准函数包含在 MFC 应用程序中，为保存文件中的数据提供了一个非常方便的工具。大部分所需工作已经完成，即提供 OnDraw 函数用于窗口更新所需的文档类成员变量。对于我们的简单线条绘图，将绘图保存到磁盘只是将文档成员变量发送到文件的问题。我们已修改模板 Serialize 函数，以同时将数据写入文件和从文件读取数据，如表 5.27 所示。

在表 5.27 中第 02 行的函数重新声明中，Serialize 接收参数“ar”，该参数引用 MFC 提供的 CArchive 类的一个对象。此存档对象连接到 Windows 文件系统，以便可以使用插入（<<）或提取（>>）运算符配合存档对象将数据写入文件或从文件读取。此过程与 Windows 文件系统完全集成，并在执行程序中单击文件 > 保存或文件 > 另存为时激活。使用此过程存储的文件使用你期望的 Windows 程序的存储对话框。存储后，当你单击文件时，你的文件将列为“最近文件”。你甚至可以在退出程序前收到保存文件的提醒。





#### 表 5.27 SimpleDrawSnapDoc.cpp 中 Serialize 的清单

```
01 /* This is the listing of Serialize */
02 void CSimpleDrawSnapDoc::Serialize(CArchive& ar)
03 {
04 if (ar.IsStoring()) {
05 // TODO: add storing code here
06 ar<<NumLines;
07 for (int i = 0; i < NumLines; i++) {
08 ar<<FPoint[i]<<LPoint[i];
09 }
10 }
11 else {
12 // TODO: add loading code here
13 ar>>NumLines;
14 for (int i = 0; i <= NumLines; i++) {
15 ar>>FPoint[i]>>LPoint[i];
16 }
17 }
18 }
```

表 5.27 中第 05 行 TODO 指令下的第 06–09 行是向文件写入的代码。第 06 行将 NumLines 变量发送到存档，以指示文件中将出现多少个条目。然后，第 07–09 行的 for 循环将每行的 FPoint 和 LPoint 数组条目写入存档。请注意，归档过程支持 CPoint 类，因此在每个阶段只需写入点对象，而无需写入单独的坐标值。在第 12 行的 TODO 指令之后，第 13–16 行描述了从文件读取的过程。首先写入文件的项目是 NumLines，因此第 13 行首先将其读回。然后，此 NumLines 值在第 14–16 行的 for 循环中用于读回每行的 FPoint 和 LPoint 坐标。Serialize 函数执行后，文档视图会自动重新绘制。

现在你应该运行此程序，绘制几幅图，将它们保存为文件并放置在不同的目录中。检索文件，在图中添加更多内容并再次保存。在图 5.8 中，你可以看到一个使用 SimpleDrawSnap 制作的“Widgets”示例图。请注意，程序的窗口标题现在会自动包含文件名。

顺便说一句，如果你希望在退出 SimpleDrawSnap 时看到“保存提醒”消息，请输入以下单行代码：

```
pDoc->SetModifiedFlag();
```

将其放在你的 OnLButtonDown 函数中的某个位置。添加此代码后，每当你在程序中单击鼠标左键时，SetModifiedFlag 就会提醒已进行修改，如果你尝试在不保存的情况下退出程序，将出现保存文件的提醒。

### 5.7 打印全尺寸图纸

到目前为止，我们一直不关心打印文档，并且在所有图形操作中都使用“像素”单位。这些是 Windows 编程中的默认图形单位，并指

![](img/38091df2d0fa8b61e4b8117934be7c84_203_0.png)

图 5.8 SimpleDrawSnap 显示的 Widgets 文件

直接指向执行显示操作的绘图或绘图设备的分辨率。这通常是计算机显示器或打印机。如果你尝试打印我们的某个图形程序，或者只是尝试对我们的某个程序执行“文件 > 打印预览”，你会在图形屏幕上看到一个非常小的图像。这是因为打印机的像素间距是高分辨率的，与标准计算机显示器相比，绘制了许多“每英寸像素”。当然，你始终可以使用典型键盘上的 Alt+PrintScreen 将窗口图像复制到剪贴板，然后将图像粘贴到文档中，从而制作标准窗口显示的有用打印输出。这些“打印屏幕”图像非常通用，打印效果相当不错，并提供了一种简单实用的方式来捕获你的图形成果（本书中的大多数图形都是以这种方式插入的）。

然而，直接从图形程序制作准确且全尺寸打印输出的关键是利用 Windows 中可用的替代“映射模式”。我们一直使用的默认映射模式是 MM_TEXT，替代模式包括 MM_LOENGLISH、MM_HIENGLISH、MM_LOMETRIC 和 MM_HIMETRIC。这些映射模式中使用的单位称为“逻辑单位”。在我们一直使用的 MM_TEXT 模式中，逻辑单位的大小为一个像素。同样，例如，MM_LOENGLISH 中的逻辑单位大小为 0.01 英寸，MM_LOMETRIC 中的逻辑单位大小为 0.10 毫米。“设备单位”始终以像素为单位。

本节的示例程序是 SimpleDrawPrint，它位于文件夹 Chap57_SimpleDrawPrint 中。在开始遵循本节的编程策略之前，你可能需要构建并运行 SimpleDrawPrint。请注意，该程序带有滚动条和粗像素网格。如果你使用“文件 > 打印设置”为程序选择“横向”方向，你会注意到滚动布局合理地覆盖了显示的网格范围。使用鼠标右键和左键在该图中绘制的线条将吸附到网格，而“文件 > 打印预览”或“文件 > 打印”将生成全页尺寸的图像。

现在让我们看看如何实现这一点。首先，SimpleDrawPrint 程序几乎是第 5.6 节中描述的 SimpleDrawSnap 程序的副本

### 表 5.28 SimpleDrawPrintView.cpp 中 OnInitialUpdate 的清单

```
/* This is the listing of OnInitialUpdate*/
void CSimpleDrawPrintView::OnInitialUpdate()
{
    CScrollView::OnInitialUpdate();
    // TODO: calculate the total size of this view
    CSize TotalSize;
    TotalSize.cx = 1100;
    TotalSize.cy = 850;
    int XBorder = 0;   int YBorder = 25;
    int Reduction = 100;
    m_UpperLeft.x = XBorder;
    m_UpperLeft.y = YBorder;
    m_LowerRight.x = XBorder + TotalSize.cx - Reduction;
    m_LowerRight.y = YBorder + (TotalSize.cy - Reduction);
    SetScrollSizes(MM_LOENGLISH, TotalSize);
}
```

但它是为了利用滚动和 MM_LOENGLISH 映射模式而创建的。当 SimpleDrawPrint 作为新项目创建时，它被设置为带有 MFC 标准样式和所有默认设置的单文档应用程序，但“生成的类”下有一个调整。在这里，生成的类 CSimpleDrawPrintView 的基类被设置为 CScrollView，而不是默认的 CView。此更改激活了程序窗口中的滚动功能。它还会自动插入一个名为 OnInitialUpdate 的视图类函数。当视图首次激活时，会调用此函数。在我们的情况中，它用于设置视图的滚动参数，我们还将其用作设置吸附到网格显示的像素范围的便捷位置。

SimpleDrawPrint 的 OnInitialUpdate 函数清单如表 5.28 所示。此函数中的关键语句在第 15 行，其中 CScrollView 类的 SetScrollSizes 函数用于设置程序窗口的滚动条件。第 15 行的第一个输入参数设置映射模式，第二个输入 TotalSize 设置滚动视图的大小。TotalSize 在第 06 行声明为 MFC 提供的 CSize 类的对象。CSize 类与 CPoint 类非常相似，但其成员变量 cx 和 cy 用于定义二维大小。TotalSize 的 cx 和 cy 值在第 07 行和第 08 行分别设置为 1100（对应 11 英寸）和 850（对应 8.5 英寸）。这样，当在第 15 行使用时，TotalSize 表示一个（美国）标准尺寸页面，定位为横向方向。两个视图类成员变量 m_UpperLeft 和 m_LowerRight 是 CPoint 对象，定义在第 11–14 行（注意 y 约定现在为正“向上”）。它们定位并调整程序吸附到网格操作的范围，以便它可以适当地覆盖页面。整数变量 XBorder、YBorder 和 Reduction（在第 09 行和第 10 行设置）用于控制范围调整，以便从点 m_UpperLeft 到点 m_LowerRight 的像素网格可以合理地适应页面。

#### 5.7.1 执行坐标更改

随着映射模式从 MM_TEXT 更改为 MM_LOENGLISH，坐标约定已更改。MM_TEXT 的原始坐标约定（原点在窗口左上角，x 轴正向向右，y 轴正向向下）移动到

#### 表 5.29 SimpleDrawPrintView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw */
02 void CSimpleDrawPrintView::OnDraw(CDC* pDC)
03 {
04 CSimpleDrawPrintDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if (!pDoc) return;
06 // TODO: add draw code for native data here
07 for (int xp = m_UpperLeft.x; xp <= m_LowerRight.x; xp += 50) {
08 for (int yp = m_UpperLeft.y; yp >= m_LowerRight.y; yp -= 50) {
09 pDC->SetPixel(xp, yp, 0);
10 }
11 }
12 pDC->SelectObject(&m_BluePen);
13 for (int i = 0; i < pDoc->NumLines; i++) {
14 pDC->MoveTo(pDoc->FPoint[i]);
15 pDC->LineTo(pDoc->LPoint[i]);
16 }
17 }
```





MM_LOENGLISH 约定（原点在窗口左上角，x 轴正向向右，y 轴正向向上）。此更改最明显的结果是窗口中所有点的 y 坐标值均为负数。

SimpleDrawPrint 的 OnDraw 文件如表 5.29 所示。代码与我们在第 5.6 节的原始 SimpleDrawSnap 项目中使用的代码非常相似。但是，第 07–11 行的网格绘制语句已进行调整，以显示从 m_UpperLeft 开始并延伸至 m_LowerRight 的坐标值范围上的像素网格（这些是在 OnInitialUpdate 中设置的视图类成员变量）。请注意，网格大小已更改为 50，且第 08 行通过在 y 方向上采取负步长来遍历网格，直到到达 LowerRight.y。

OnDraw 函数的第 12–16 行的最后部分通过访问文档类中的数组 FPoint 和 LPoint 来绘制图形的现有线条。这些语句是 SimpleDrawSnap 中熟悉的语句。但是，为了正常工作，FPoint 和 LPoint 数组中的坐标值必须以 MM_LOENGLISH 单位表示（例如，y 坐标值必须为负数）。

FPoint 和 LPoint 数组的值来自鼠标单击，通常由视图类函数 OnLButtonDown 和 OnRButtonDown 处理。鼠标单击过程中的复杂因素在于，通过 CPoint 对象“point”传递到 OnLButtonDown 和 OnRButtonDown 的坐标值是以像素单位（回想一下，这些被称为设备单位）表示的，即计算机屏幕的单位。但是，幸运的是，有一组方便的函数可以将屏幕的设备单位转换为 MM_LOENGLISH 的逻辑单位。OnRButtonDown 函数的清单如表 5.30 所示。此代码中的第 06 行将当前设备上下文标识为 CClientDC 对象 aDC。第 07 行然后调用 MFC 函数 OnPrepareDC，作为设备上下文与滚动视图之间的接口，特别是调整当前滚动位置的原点。第 08 行调用坐标转换函数 DPtoLP，它将“设备点”（鼠标单击的像素坐标）转换为“逻辑点”（当前 MM_LOENGLISH 映射模式）。由于对象 "point" 的地址被传递给函数 DPtoLP，转换直接将 "point" 更改为 MM_LOENGLISH 坐标值。第 09 行然后将坐标修正后的 "point" 传递给我们的函数 NearestGridPoint。

表 5.30 SimpleDrawPrintView.cpp 中的 OnRButtonDown 清单

```
01 /* This is the listing of OnButtonDown */
02 void CSimpleDrawPrintView::OnRButtonDown(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CSimpleDrawPrintDoc* pDoc = GetDocument();
06     CClientDC aDC(this);
07     OnPrepareDC(&aDC);
08     aDC.DPtoLP(&point);
09     NearestGridPoint(&point);
10     pDoc->FPoint[pDoc->NumLines] = point;
11     CScrollView::OnRButtonDown(nFlags, point);
12 }
```

在本项目中，函数 NearestGridPoint 的修改方式与表 5.29 中 OnDraw 的修改方式大致相同，均基于其在第 5.6 节中的描述（表 5.26）。现在网格搜索在从 m_UpperLeft 到 m_LowerRight 的范围内执行，且网格大小已更改为 50。表 5.30 中第 09 行执行完成后，"point" 包含以 MM_LOENGLISH 单位表示的最近像素的坐标，第 10 行随后将坐标存储在文档类数组 FPoint 中。在函数 OnLButtonDown 中为处理左键鼠标单击所做的代码调整与表 5.30 所示的几乎完全相同。这些更改的总体结果是，鼠标光标位置被转换为具有正确原点的适当坐标，并且 FPoint 和 LPoint 数组反映这些坐标值。现在，当执行表 5.29 的 OnDraw 函数时，它将绘制正确的线条。选择“文件” > “打印”或“文件” > “打印预览”将生成适当的整页图像。图 5.9 所示的打印预览为横向模式，并在普通 8.5 x 11 英寸页面上显示一个测试图纸。打印副本将包含所示图形，绘制为准确尺寸。

![](img/38091df2d0fa8b61e4b8117934be7c84_209_0.png)

图 5.9 SimpleDrawPrint 的打印预览显示

使用 SetScrollSizes 对于缩放和全尺寸打印功能非常方便。但是，对于特定应用，也可以考虑许多其他函数和策略。例如，映射模式 MM_ANISOTROPIC 允许 x 轴和 y 轴上有不同的比例。MM_ISOTROPIC 强制两个轴具有相同的比例。CDC 类函数 SetWindowOrg、SetWindowExt、SetViewPortOrg 和 SetViewPortExt 允许调整文档大小和原点位置，并且还允许自定义缩放。SetMapMode 允许对映射模式进行更多控制，而无需进入滚动模式。

### 5.8 练习

- 1. 从 Chap5\SimpleDraw 中的项目 SimpleDraw 开始，使用表 5.5 所示的 CreatePen 函数尝试笔定义。将笔更改为红色、品红色等。将其宽度增加到几个像素。使用虚线笔。最初，在不更改笔名称的情况下进行实验（保持为 m_BluePen）。当你找到喜欢的笔时，在所有必要的地方适当更改笔名称——编译并链接你的程序并绘制一幅有趣的图像。

- 2. 表 5.11 显示了文件夹 Chap5\SimpleDrawRBnd 中项目 SimpleDrawRBnd 的 OnMouseMove 消息处理程序。修改该项目，使此消息处理程序通过使用白色笔（m_WhitePen）进行擦除和使用蓝色笔（m_BluePen）进行绘制来创建橡皮筋效果。使用此策略替换 OnMouseMove 中函数 SetROP2 的使用。

- 3. 考虑 Chap5\SimpleAnimate 中的 SimpleAnimate 项目。修改它，使按键盘上的“C”键的响应在窗口中绘制一个大圆。它还应启动一个定时器，使微笑面孔沿着圆周路径移动，鼻尖接触圆。当然，你可以使用表 5.19 中的 DrawCirc 函数，并根据需要进行修改。

- 4. 修改 SimpleDrawCirc 项目，使圆和线都通过橡皮筋方式绘制。SimpleDrawCirc 项目位于文件夹 Chap5\SimpleDrawCirc 中。

- 5. 修改文件夹 Chap5\SimpleDrawCirc 中的 SimpleDrawCirc 项目，以包含矩形绘制。当用户按下“R”时，应显示带有矩形绘制说明的提示。第一次鼠标单击应定义矩形的左上角，第二次鼠标单击应定义右下角。创建类似于 DrawCirc 的矩形绘制函数，或使用 MFC 函数“Rectangle”。

- 6. 考虑位于 Chap5\SimpleDrawSnap 中的项目 SimpleDrawSnap。修改此项目以包含绘制线条、圆和矩形。遵循上述练习 5 建议的模式，但为每个绘制操作包含吸附到网格功能。此外，还应提供保存包含线条、圆和矩形的图纸到文件的功能，并能够通过读取其文件来恢复图纸。

## 第 6 章

## 介绍 Windows 工具

我们一直在稳步朝着开发具有你在 PC 桌面上熟悉的 Windows 软件外观和感觉的程序方向努力。第 4 章介绍了我们的第一个 Windows 程序并介绍了文档/视图组织。第 5 章介绍了使用鼠标进行绘图操作和创建简单图形图像。它还强调了文档类中的数据存储。本章和下一章使用 Microsoft Foundation Classes 中提供的基本 Windows 工具，以便于创建菜单栏项、下拉菜单、对话框、工具栏等。当你完成这些章节时，你应该对 Windows 编程感到相当自如，并准备好进行一些包含动画、图表绘制和代表性技术计算的应用程序。

本章的示例基于重新审视第 5 章中的一个项目——第 5.2 节的 SimpleDraw 项目。我们首先将项目重命名为 MenuDraw，以强调我们在本章中对使用菜单的兴趣。然后，我们继续“清理”项目的菜单项和工具栏，以仅显示程序中可用的选项。在此过程中，我们编辑“关于”框，使其显示适当的版本号以及当前版本的一些有用信息。然后开发了其他功能，包括修改下拉“编辑”菜单以对线条图执行简单的删除操作。在本章中，我们将创建自己的菜单栏项、下拉菜单、工具栏项、对话框等，并将仔细描述逐点单击创建它们的过程。





### 6.1 资源编辑初探

示例项目 MenuDraw 版本 0.0 位于文件夹 Chap60_MenuDraw 中。该项目本质上与第 5.2 节的 SimpleDraw 项目相同，但项目及其文件已重命名为 MenuDraw。在我们首次使用 Windows 资源时，将采用 MenuDraw 0.0 并对其进行修订，使其采用新版本 MenuDraw 1.0 的形式。您可以在文件夹 Chap61_MenuDraw 中找到新版本的完成形式。在开始遵循下面的修订过程之前，您可能希望构建并执行 MenuDraw 的 0.0 和 1.0 两个版本，以注意到项目窗口外观的差异。您还应观察下拉菜单，以查看它们在版本之间如何变化。请注意，如果您使用 MenuDraw 1.0 绘制几条线，可以单击 编辑 > 删除线 以删除最后绘制的线。

#### 6.1.1 清理下拉菜单

我们将现在开始修订过程，以演示从 MenuDraw 0.0 开始开发 MenuDraw 1.0。首先，在您的练习文件夹中制作文件夹 Chap60_MenuDraw 的练习副本。然后，通过双击练习文件夹中的 MenuDraw.sln 将项目 MenuDraw 0.0 加载到 Visual Studio 开发环境中。在开发环境中，在工作区域显示资源视图窗口。您可以从菜单栏单击 视图 > 资源视图，或查看工作区域底部的资源选项卡。当您在工作区中显示资源视图窗口后，您应该看到带有 ">" 符号的项 MenuDraw。单击 ">" 以显示 MenuDraw.rc，如图 6.1 左侧所示。单击 MenuDraw.rc 的 ">" 符号，以查看 MenuDraw 项目的完整资源项列表，以 "Accelerator" 开头。接下来，通过单击其 ">" 来展开 Menu 资源，您应该会看到 IDR_MAINFRAME（表示主菜单栏的资源 ID），如图 6.1 右侧所示。现在双击 IDR_MAINFRAME 应该将主菜单栏带入开发环境的编辑窗口，如图 6.2 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_213_0.png)

图 6.1 探索资源视图窗口

我们将开始清理过程，认识到我们的简单 MenuDraw 程序不打算将文件保存到磁盘或打印输出。由于我们不会使用这些项目，我们希望从程序窗口的 "文件" 菜单栏项中删除它们。如果您单击编辑窗口中显示的菜单栏上的 File，下拉 File 菜单将如图 6.2 所示出现，您可以非常轻松地对其进行编辑。我们希望保留下拉菜单中的 "新建" 项和 "退出" 项，但删除其他所有内容。单击 "打开" 项将其高亮显示，然后按 Delete 键。您将看到 "打开" 消失，"保存" 项变为高亮显示。反复按 Delete 键，直到只剩下 "新建" 和 "退出"。"键入此处" 条目也会继续显示。如果您此时构建并执行项目，您会在项目窗口中发现，当您单击菜单栏上的 File 时，下拉菜单将只包含 "新建" 和 "退出"。当然，单击 Exit 将终止程序并关闭窗口。单击 New 将丢弃当前文档并通过执行 OnNewDocument 函数开始另一个文档。如果您绘制几条线，您会发现单击 New 会擦除它们，以便您可以重新开始。您应该注意，"新建" 的菜单项指示 "Ctrl+N" 为 "新建" 提供加速键。这意味着在按住控制键的同时按下 "N" 与单击 "新建" 的效果相同。

![](img/38091df2d0fa8b61e4b8117934be7c84_214_0.png)

图 6.2 在编辑窗口中显示菜单栏

MenuDraw 0.0 的下拉“编辑”菜单包含比我们需要的更多项目。我们希望保留“撤销”项，但所有其他项都应删除。为此，我们返回资源编辑窗口中的菜单栏（图 6.2）并单击“编辑”以查看其下拉列表。这次，我们单击“撤销”下方的小分隔线将其高亮显示。按 Delete 键将删除它并将高亮移动到“剪切”。删除“剪切”及其下方的所有项目。如果您现在构建并执行程序，单击 Edit 将只显示“撤销”项，由于我们尚未为 Undo 命令提供功能，它将显示为灰色。在此过程中，如果您发现“生成”操作导致与资源文件相关的编译器或链接器错误，请切换到“重新生成”以执行完全重新编译和重新链接。

返回资源编辑窗口中的菜单栏，“视图”和“帮助”项仍然存在。下拉“视图”菜单包含“工具栏”和“状态栏”项。这两项都有助于控制窗口中工具栏和状态栏的显示，我们可以将它们保留在“视图”菜单中。“帮助”菜单仅包含“关于”项。单击“关于”将弹出一个对话框窗口，其中包含程序版本号以及可能包含的任何其他用于描述程序特性的信息。我们将使用这个“关于”对话框，因此我们希望保留“帮助”菜单项。顺便说一句，如果您确实想要从菜单栏中删除“帮助”项，可以单击它将其高亮显示，然后按 Delete 键将其删除。

#### 6.1.2 清理工具栏

现在让我们将注意力转向程序窗口中的工具栏。资源编辑器可用于编辑工具栏。返回工作区中的资源视图窗口，单击工具栏“>”符号以显示 IDR_MAINFRAME。双击此项，编辑窗口将填充工具栏编辑器。您的开发环境现在应该类似于图 6.3。此图显示了编辑窗口中的工具栏，其中 文件 > 打开 按钮已准备好进行编辑。它还可以帮助您为各个按钮创建自定义图标，但我们暂时不会这样做。

目前，我们希望在工具栏上保留 文件 > 新建 按钮（第一个）和信息按钮（最后一个），但对于我们的简单程序，我们希望删除所有其他按钮。这是通过单击并将每个按钮从工具栏上拖下来完成的。例如，图 6.3 中显示的文件打开按钮应单击并拖动到编辑窗口的空白区域。不要使用 Delete 键，您会发现它会删除图标图形，以便可以在其中绘制新图形，但按钮本身不会被删除。完成按钮删除后，构建并执行 MenuDraw，以便您可以看到图 6.4 中所示的带有整洁工具栏的窗口。如果您想要删除“新建”按钮和“关于”按钮之间的分隔线（如图 6.4 所示），请返回编辑窗口中的工具栏，单击并将“关于”按钮拖动到“新建”按钮上方。再次构建并执行后，按钮之间不应显示分隔线。

![](img/38091df2d0fa8b61e4b8117934be7c84_216_0.png)

图 6.3 编辑工具栏

![](img/38091df2d0fa8b61e4b8117934be7c84_216_1.png)

图 6.4 带有缩减工具栏的 MenuDraw 窗口

#### 6.1.3 编辑“关于”对话框

在运行的 Windows 程序中，当单击菜单栏上的 帮助 > 关于 或单击工具栏上的“？”按钮时，屏幕上会打开一个对话框窗口，其中显示有关您正在使用的程序的一些详细信息，包括版本号和版权日期。我们现在将研究编辑该对话框窗口并向其中插入适当信息的过程。

假设您正在跟随我们对 MenuDraw 版本 0.0 的修订过程来创建 MenuDraw 版本 1.0，您应该在工作区域中显示资源视图窗口。然后单击 Dialog 旁边的“>>”。如果随后双击 IDD_ABOUTBOX，开发环境应类似于图 6.5。“关于”对话框已准备好进行编辑。框中的所有项目（包括对话框标题本身）都可以编辑和调整。右键单击对话框窗口的标题栏将弹出一个选项菜单。如果在选项菜单中左键单击 属性，将出现 属性 窗口，如图 6.6 所示。

![](img/38091df2d0fa8b61e4b8117934be7c84_217_0.png)

图 6.5 编辑“关于”对话框





![](img/38091df2d0fa8b61e4b8117934be7c84_218_0.png)

图 6.6 “关于”对话框的属性窗口

这个窗口允许对“关于”对话框进行多种更改——从对话框边框宽度，到对话框出现时的鼠标位置。向下滚动属性列表甚至会显示 xPos 和 yPos，即 About 方框出现时的位置坐标（顺便说一句，坐标 (0,0) 会将方框居中于程序窗口，但任何其他值都相对于窗口的左上角）。请注意，如图 6.6 所示，可以在属性窗口底部看到每个属性的简要描述。在属性窗口中，我们只需单击属性窗口中的 Caption 条目，然后单击相邻的文本框，即可更改窗口标题。标题“About MenuDraw 1.0”现在将作为“关于”对话框的标题，而属性窗口中的所有其他条目均保持默认状态。

关闭属性窗口以返回图 6.5 编辑窗口中显示的“关于”对话框视图，左上角出现的 MFC 图标是一个“图片”，右上角的 OK 按钮是一个“推送按钮”。版本信息和版权日期位于“静态文本”框中。如您在以下部分中将看到的，这些是可以添加到任何对话框窗口的项目，但“关于”对话框窗口会自动包含一组特定的项目，并且每个框中都有一组默认条目。单击并拖动各个项目可按需在“关于”对话框窗口中重新定位它们。Format 菜单栏项提供一些居中和间距工具，您应该尝试一下。单击以高亮显示文本框，然后单击并拉动框的边缘或角可调整大小（图标除外）。单击以高亮显示，然后按 Delete 键将删除该项目。单击以高亮显示，然后右键单击会弹出一个选项菜单，然后单击 **属性** 会为该项目弹出相应的属性窗口。如果您想将程序图标从默认的 MFC 图标更改，可以通过返回资源视图窗口并单击图标旁边的 "->" 来编辑图标本身。单击 IDR_MAINFRAME 将打开 MFC 图标以允许直接编辑图标图像。编辑图标的另一种方法是直接用您选择的 .ico 文件替换项目资源（“res”）文件夹中包含的项目 .ico 文件。

目前，我们将只专注于编辑包含“关于”对话框版本说明的文本框。返回图 6.5 编辑窗口中显示的“关于”对话框视图。单击版本说明中间以将其高亮显示，右键单击以弹出选项菜单，然后单击 **属性** 以打开图 6.7 所示的属性窗口。此窗口包含许多您可以探索的选项。我们使用了所有默认设置，除了将“对齐文本”更改为“居中”。图 6.7 中的 Caption 条目包含文本框中显示的文本。可以通过单击 Caption 框，然后编辑或粘贴所需文本，将其编辑为显示适当的 Version 1.0 消息。请注意,"\n"会产生一个新行，就像 printf 格式一样。图 6.8 显示了我们最终的 MenuDraw 1.0“关于”对话框。

![](img/38091df2d0fa8b61e4b8117934be7c84_220_0.png)

图 6.7 文本框的属性窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_220_1.png)

图 6.8 MenuDraw 1.0 的关于对话框

#### 6.1.4 将删除行作为编辑命令安装

除了拥有更整洁的菜单栏和更整洁的工具栏之外，MenuDraw 1.0 版本还包含一个扩展原始 SimpleDraw 程序的附加功能特性。我们提供了使用菜单栏命令“编辑” > “删除行”来删除绘图操作中最后一行的功能。为了演示编辑菜单项并将其链接到程序代码的过程，让我们返回工作区中的资源视图窗口，并单击 IDR_MAINFRAME 以将菜单栏插入编辑窗口。单击菜单栏上的“编辑”项，然后单击“撤销”项将其高亮显示，如图 6.9 所示。右键单击“撤销”将弹出选项菜单，单击属性将打开图 6.10 所示的属性窗口。当然，属性窗口中提供了几个选项。例如，Popup 项如果设置为 True，将弹出另一个菜单列表。

我们在属性窗口中大多接受了默认设置。这包括保持 ID 文本框不变，以允许名称“ID_EDIT_UNDO”作为我们正在创建的“删除行”菜单项的事件处理器 ID。

![](img/38091df2d0fa8b61e4b8117934be7c84_221_0.png)

图 6.9 正在编辑“撤销”命令

![](img/38091df2d0fa8b61e4b8117934be7c84_222_0.png)

图 6.10 菜单项属性窗口

但是，我们修改了“撤销”项的 Caption 文本框，使其适合程序删除最后绘制行的操作。我们还调整了 Prompt 文本框，该文本框包含在状态栏上为该菜单项显示的信息。属性窗口中的 Caption 框包含作为下拉菜单项编写的文本。此窗口中的当前默认文本是 "&Undo\tCtrl+Z"。由于我们正在调整此命令以便删除该行，Caption 框已更改为更直接地反映此特定操作，并将默认文本替换为 "&Delete Line\tCtrl+R"。D 前面的 & 将其标识为命令的快捷键，并在菜单中显示时在 D 下方创建下划线。在显示下拉“删除行”菜单项时，按下替代字符键（Alt+D）的同时敲击 D，即可在不单击鼠标的情况下执行该命令（Alt+E 也可以做到这一点）。通过我们对 Caption 文本的编辑，下拉菜单项现在将读取为“删除行”，并且“Ctrl+R”将显示在同一行上。“Ctrl+R”表示 R 将用作此命令的加速键。它将随时执行删除行命令（不仅在显示下拉项时），只需在按下控制键的同时敲击 R（Ctrl+R）。

图 6.10 所示属性窗口底部的“提示”文本框包含为该菜单项在状态栏上显示的信息。删除 Prompt 框中的默认文本，并输入类似于“删除最后绘制的行”的短语。现在可以关闭菜单项属性窗口，并以当前形式构建和执行您的程序。如果您这样做，当您单击“编辑”并将鼠标光标移动到“删除行”项时，您应该会看到非常类似于图 6.11 的显示。一个预期的区别是，您的“删除行”项仍然会被置灰（表示不可用），因为尚未提供执行删除行命令的代码。

![](img/38091df2d0fa8b61e4b8117934be7c84_223_0.png)

图 6.11 MenuDraw 窗口中的“删除行”菜单项

![](img/38091df2d0fa8b61e4b8117934be7c84_224_0.png)

图 6.12 使用事件处理器向导

命令的代码是通过创建与“删除行”项关联的函数来开发的。每当用户单击“删除行”命令（或输入快捷键或加速键按键）时，该函数将执行。我们使用事件处理器向导创建该函数。要激活它，请在编辑窗口（图 6.9）中显示菜单栏资源，并单击“编辑”菜单项。然后单击“删除行”将其高亮显示，并右键单击“删除行”以弹出选项菜单。单击“添加事件处理器”应会显示图 6.12 的事件处理器向导窗口，其中命令名称为 ID_EDIT_UNDO。在“消息类型”框中，高亮显示“命令”，并在“类”列表框中高亮显示 CMenuDrawView，如图 6.12 所示。这将在视图类中创建一个消息处理器函数



在单击“删除行”菜单项时调用。在图 6.12 中，我们选择了 CMenuDrawView 以将此用户交互函数保留在视图类中（将其放在文档类中是另一种选择）。函数处理程序名称框显示默认名称 OnEditUndo，如果需要可以更改。我们将通过单击“添加并编辑”按钮接受默认名称和其他设置。这将关闭“事件处理程序向导”窗口并直接移动到新的 OnEditUndo 函数，该函数已成为类 CMenuDrawView 的成员函数。如果返回到类视图窗口，可以看到 OnEditUndo 确实已添加到类 CMenuDrawView 中。

在类视图中单击 OnEditUndo 成员函数将返回到“编辑”窗口，您可以在其中查看向导提供的函数简单模板，并准备插入您的代码。如表 6.1 所示，仅向 OnEditUndo 添加了三行。第 05 行获取当前文档指针。第 06 行递减 NumLines 变量（从而删除绘图中的最后一行）。第 07 行调用 UpdateAllViews，以便在不包含最后一行的情况下重绘图像。请注意，反复使用命令 编辑 > 删除行 将一次删除绘图中的一行，并且第 06 行中的 if 语句可防止 NumLines 低于零。

表 6.1 MenuDrawView.cpp (Ver. 1.0) 中的 OnEditUndo 清单

```
01 /* This is the listing of OnEditUndo */
02 void CMenuDrawView::OnEditUndo()
03 {
04     // TODO: Add your command handler code here
05     CMenuDrawDoc* pDoc = GetDocument();
06     if (pDoc->NumLines!=0) { pDoc->NumLines--; }
07     pDoc->UpdateAllViews(NULL);
08 }
```

#### 6.1.5 包含加速键

您可以构建并执行 MenuDraw 程序，包括上文第 6.1.4 节中的修订和表 6.1 的代码。执行程序时，您会发现它允许您使用鼠标左键和右键绘制线条，并且当您想要删除最近的一条线时，单击 **编辑 > 删除行** 将删除它。如果使用快捷键 Alt+E+D，您也可以在不单击鼠标的情况下删除一行。但是，下拉菜单项“删除行”中宣传的 Ctrl+R 命令尚未生效，因为我们仍需插入它。

要插入此加速键，请返回到资源视图窗口。单击加速器“+”号以展开它，然后双击 IDR_MAINFRAME 以查看加速键的显示。如图 6.13 所示，各种命令的对象 ID 将出现在“编辑”窗口中，以及默认提供的加速键。请注意，熟悉的用于剪切的 Ctrl+X 和用于粘贴的 Ctrl+V 都在其中。还请注意，ID_EDIT_UNDO 以 Ctrl+Z 作为默认加速键出现。您可以单击此行将其高亮显示，并双击“Z”条目以弹出一个小编辑框（如图 6.13 所示），在其中可以将 Z 更改为 R。这里有几个选项，例如，使用 Alt 键而不是 Ctrl 键。但是，只需将 Z 更改为 R 即可提供我们所需的加速键 Ctrl+R（“R”表示“Remove”）。

![](img/38091df2d0fa8b61e4b8117934be7c84_226_0.png)

图 6.13 的“编辑”窗口中的加速键表还包括另一个 ID_EDIT_UNDO 条目，显示未宣传的加速键 Alt+Backspace。可以通过单击各个行和条目并对“修饰键”或“键”进行所需更改，轻松编辑任何加速键行。为了说明这一点并提供另一个方便的“删除行”加速键，我们将编辑 ID_EDIT_UNDO 的第二个条目。单击加速器表行 ID_EDIT_UNDO（指示 Alt+Backspace）。在该行上，单击 Alt，并在出现的框中，通过单击空行将 Alt 替换掉。现在单击 VK_Back，在其框中向下滚动到 VK_Left 并单击它。此第二个 ID_EDIT_UNDO 行现在应显示“none”和“VK_Left”（这是左箭头键）作为条目。

此时，构建并执行 MenuDraw 应该生成一个带有整齐菜单栏和工具栏的完整程序。操作程序时，您应该能够像以前一样使用鼠标右键和左键绘制线条。您还应该能够通过单击 编辑 > 删除行、使用快捷键 Alt+E+D、使用菜单中指示的加速键 Ctrl+R，或使用未宣传的左箭头键（也充当加速键）来删除线条。文件夹 Chap6\MenuDraw 中的 MenuDraw Version 1.0 项目包含我们在第 6.1 节中所做的所有更改。请注意，实际 C++ 编程中的唯一更改是将表 6.1 的 OnEditUndo 函数添加到视图类并仅提供三行额外代码。资源编辑过程非常强大。它在使用 Visual C++ 编程以及实现 Windows 程序的外观和感觉方面起着重要作用。

表 6.2 MenuDrawView.cpp (Ver. 2.0) 中的 CMenuDrawView 清单

```
01 /* This is the listing of CMenuDrawView */
02 CMenuDrawView::CMenuDrawView()
03 //: m_LineStyle(T(""))
04 {
05 // TODO: add construction code here
06 m_LineStyle = "Solid";
07 m_SolidPen.CreatePen (PS_SOLID, 2, RGB(0,0,255));
08 m_DashedPen.CreatePen (PS_DASH, 1, RGB(0,0,255));
09 }
```

MenuDraw Version 2.0 项目包含此更改，您可以在文件夹 Chap6\2_MenuDraw 中找到它。您可以构建并执行它以熟悉 Version 2。绘制几条线，然后单击“线条样式”查看其效果。在本节的其余部分，我们将从之前的程序 MenuDraw Version 1.0 开始，并将其修订为 MenuDraw 2.0。

修订版本 1 的第一步是在视图类中提供虚线笔和实线笔。为此，我们将 CPen 对象 m_DashedPen 和 m_SolidPen 创建为 CMenuDrawView 的成员变量。我们通过在类视图窗口中右键单击 CMenuDrawView 并选择“添加 > 添加变量”来完成此操作。在两种情况下，类名 CPen 都用作变量类型。由于我们不再需要 m_BluePen，因此可以将其删除。为此，请在工作区窗口中双击 m_BluePen。这将带您进入类 CMenuDrawView 的声明中 m_BluePen 声明为成员变量的行。您可以简单地删除此行，或使用 "/*" 将其注释掉。完成后，请注意 m_BluePen 不再作为成员变量出现在视图类中。您还需要从构造函数 CMenuDrawView 中删除初始化 m_BluePen 的语句。除了添加新的笔对象外，我们还需要向视图类添加一个更多的成员变量。这将定义我们处于虚线模式还是实线模式。让我们将新变量命名为 m_LineStyle，并将其声明为 CString 变量类型。

我们在视图类构造函数 CMenuDrawView 中初始化 m_LineStyle、m_SolidPen 和 m_DashedPen，如表 6.2 所示。在这里，您可以看到在第 03 行我们已注释掉 m_LineStyle 的默认初始化，而第 06 行将初始线条样式定义为“Solid”。第 07 行创建一个宽度为两像素的实线蓝色笔，第 08 行创建一个用于虚线的蓝色笔。顺便说一句，虚线笔样式只允许宽度为一个像素。

表 6.3 MenuDrawView.cpp (Ver. 2.0) 中的 OnDraw 清单

```
/* This is the listing of OnDraw */
void CMenuDrawView::OnDraw(CDC* pDC)
{
    CMenuDrawDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); if (!pDoc) return;
    // TODO: add draw code for native data here
    if (m_LineStyle == "Solid") pDC->SelectObject(&m_SolidPen);
    if (m_LineStyle == "Dashed") pDC->SelectObject(&m_DashedPen);
    for (int i=0; i < pDoc->NumLines; i++) {
        pDC->MoveTo(pDoc->PPoint[i][0]);
        pDC->LineTo(pDoc->PPoint[i][1]);
    }
}
```

在定义实线笔和虚线笔后，我们需要根据 m_LineStyle 的状态为绘图操作选择正确的笔。表 6.3 显示了修订后的 OnDraw 函数清单，其中第 07 行和第 08 行根据 m_LineStyle 选择 m_SolidPen 或 m_DashedPen 进行绘制。然后，第 09–12 行的 for 循环以正常方式绘制存储的线条图。同样，绘图也发生在鼠标绘图函数 OnLButtonDown 中，并且必须在那里根据 m_LineStyle 选择实线笔或虚线笔。两行与 OnDraw（表 6.3）的第 07 行和第 08 行等效的行已插入 OnLButtonDown 以执行选择。这些可以在表 6.4 的 OnLButtonDown 中看到，同样在第 07 行和第 08 行。

如果您一直在跟随本修订过程来创建 MenuDraw Version 2.0，那么您现在有一个可以构建和执行的程序。但是，它只会绘制实线，因为我们尚未通过更改 m_LineStyle 的值来更改线条样式的机制。我们现在引入一个用于切换 m_LineStyle 的函数，该函数由菜单栏项“线条样式”激活。首先，我们通过


#### 表 6.4 MenuDrawView.cpp (Ver. 2.0) 中 OnLButtonDown 的清单

```cpp
/* This is the listing of OnLButtonDown */
void CMenuDrawView::OnLButtonDown(UINT nFlags, CPoint point)
{
  // TODO: Add your message handler code here and/or call default
  CMenuDrawDoc* pDoc = GetDocument();
  CClientDC aDC(this);
  if (m_LineStyle == "Solid") { aDC.SelectObject(&m_SolidPen); }
  if (m_LineStyle == "Dashed") { aDC.SelectObject(&m_DashedPen); }
  int i = pDoc->NumLines;
  aDC.MoveTo(pDoc->FPoint[i]);
  aDC.LineTo(pDoc->FPoint[i]);
  pDoc->LPoint[i] = point;
  pDoc->FPoint[i+1] = point;
  pDoc->NumLines++;
  CView::OnLButtonDown(nFlags, point);
}
```

移动到工作区的 Resource View 窗口，展开 Menu 项以找到 IDR_MAINFRAME。双击它以将菜单栏放置在 Edit 窗口中。现在单击并高亮 Edit 窗口菜单栏中 Help 旁边的小矩形“Type Here”。输入“&Line Style”以提供 Alt+L 作为快捷键。然后右键单击此新按钮以弹出选项窗口并选择 Properties。Properties 窗口现在应以图 6.14 的形式显示。由于我们不希望 Line Style 菜单栏生成其弹出菜单，我们查找 Popup 行并将 True 条目更改为 False。请注意，Caption 行包含我们输入的菜单栏项文本。还要注意，Prompt 行包含程序运行期间将出现在状态栏上的文本。我们为提示输入了短语“Toggles between solid and dashed lines”。现在可以关闭 Properties 窗口了。

Line Style 菜单栏项的事件处理函数是通过在 Edit 窗口所示的菜单栏上右键单击 Line Style 项创建的。随后在生成的选项菜单中单击 Add Event Handler。Event Handler Wizard 窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_231_0.png)

#### 图 6.14 “Line Style” Properties 窗口

与先前所示的图 6.12 类似。我们应看到命令名 ID_LINE_STYLE，并希望消息类型为“Command”，且在类列表中高亮 CMenuDrawView。然后通过单击 Add and Edit 按钮接受默认事件处理程序名 OnLinestyle。成员函数 OnLinestyle 现已添加到 CMenuDrawView 并可供编辑。

在工作区的 Class View 窗口中，展开视图类 CMenuDrawView 以找到作为新成员函数的 OnLineStyle。单击它，它将出现在 Edit 窗口中，供你向函数添加代码。如表 6.5 所示，编码相对简单，仅向默认函数添加了四行。第 06 行和第 07 行通过切换到新模式来更改 m_LineStyle，第 08 行随后更新视图（为文档使用 UpdateAllViews），以便用更改后的线条样式重绘窗口。为使菜单栏最终排序正确，返回 Workspace 窗口中的 Resource View 并将主菜单栏带入 Edit 窗口。单击并拖动“Help”项

#### 表 6.5 MenuDrawView.cpp (Ver. 2.0) 中 OnLineStyle 的清单

```cpp
/* This is the listing of OnLineStyle */
void CMenuDrawView::OnLinestyle()
{
    // TODO: Add your command handler code here
    CMenuDrawDoc* pDoc = GetDocument();
    if (m_LineStyle == "Solid") { m_LineStyle = "Dashed"; }
    else { m_LineStyle = "Solid"; }
    pDoc->UpdateAllViews(NULL);
}
```

移至 Line Style 项右侧。当你释放左键时，菜单栏项将被重新排序，“Help”将移动到菜单栏列表末尾的正常位置。

现在可以构建并执行修订后的程序，或直接转到项目 Chap62_MenuDraw 以研究其操作。我们的新函数 OnLineStyle 提供更改成员变量 m_LineStyle 的功能，以便我们可以单击 Line Style 菜单项在实线显示和虚线显示之间切换。请注意，由于此菜单项不生成下拉菜单，快捷键 Alt+L 会直接更改线条样式。另外，请注意，单击 Line Style 菜单项后，提示会立即出现在状态栏中。

### 6.3 用于颜色选择的下拉菜单（版本 3.0）

在我们的 Windows 工具之旅中，下一步是在菜单栏上添加 Line Color 项以用于颜色选择。此新菜单项将生成一个下拉菜单，用户可在其中选择所需颜色以显示绘制的线条图像。项目 MenuDraw 3.0 包含添加菜单功能所需的已完成代码和资源添加。它位于文件夹 Chap63_MenuDraw 中，你可以构建并执行程序进行试用。例如，单击 Line Color > Green 将把显示中线条的颜色更改为绿色。在下面的讨论中，我们将从 MenuDraw 版本 2.0 开始

![](img/38091df2d0fa8b61e4b8117934be7c84_233_0.png)

### 图 6.15 向视图类添加 COLORREF 变量

并描述修订过程，以包含 Line Color 菜单栏项和 MenuDraw 版本 3.0 的下拉菜单。

修订过程的第一步是考虑视图类成员变量中所需的更改，以便能够存储笔颜色信息。为此，应将变量 m_Color 添加到类 CMenuDrawView，其类型为 COLORREF，如图 6.15 所示。COLORREF 是一种 32 位格式的 MFC 数据类型，包含红、绿、蓝颜色信息。MFC 函数 RGB 可用于方便地指定颜色，执行 RGB 时，它将返回 COLORREF 类型的结果。为了初始化 m_Color，我们使用构造函数 CMenuDrawView。CMenuDrawView 的修订清单如表 6.6 所示。第 06 行将初始线条样式设置为实线（注意第 03 行禁用默认初始化）。第 07 行使用函数 RGB 将 m_Color 初始化为蓝色，然后第 08 行和第 09 行使用 m_Color 作为 CreatePen 函数中的颜色参数来初始化虚线笔和实线笔。

与前一版本一样，此程序使用 m_LineStyle 变量在实线和虚线之间切换。单击 Line

### 表 6.6 MenuDrawView.cpp (Ver. 3.0) 中 CMenuDrawView 的清单

```cpp
/* This is the listing of CMenuDrawView */
CMenuDrawView::CMenuDrawView()
{
    // TODO: add construction code here

    m_LineStyle = "Solid";
    m_Color = RGB(0,0,255);
    m_SolidPen.CreatePen (PS_SOLID, 2, m_Color);
    m_DashedPen.CreatePen (PS_DASH, 1, m_Color);
}
```

Style 菜单项将激活函数 OnLineStyle，该函数重置 m_LineStyle。我们将在下拉颜色选择菜单中提供类似函数，以重置 m_Color 并根据需要定义笔以更改绘图颜色。我们首先在工作区显示 Resource View（你始终可以通过单击 Visual Studio 菜单栏上的 View > Resource View 找到它）。然后，展开 Menu 并双击 IDR_MAINFRAME 以将项目菜单栏放置在 Edit 窗口中。现在单击菜单栏右端的小“Type Here”矩形以将其高亮，并如图 6.16 所示输入 Line &Color。在此情况下，在 C 之前输入了 & 符号，以便 Alt+C 提供快捷键（L 快捷键已用于 Line Style）。

此时，我们将创建第一个下拉菜单项。在图 6.16 中，下拉菜单的开头由 Edit 窗口中 Line Color 菜单项下方的小“Type Here”矩形指示。单击小矩形将其高亮，然后输入 &Red，以便 Alt+C+R 提供快捷键序列。现在让我们看看 Properties 窗口。通过右键单击 Line Color 并在选项菜单中选择 Properties，或直接双击 Line Color 框来打开 Line Color Properties 窗口。在 Properties 窗口中，请注意 Line &Color 的 Caption 条目，如有需要可对其进行编辑。还要注意，由于此菜单栏项生成下拉菜单列表，因此命令 ID 不可访问。在此情况下，命令 IDs



![](img/38091df2d0fa8b61e4b8117934be7c84_235_0.png)

图 6.16 添加线条颜色菜单项

这些项与下拉菜单项相关联。关闭此“属性”窗口，然后单击“Red”菜单项以显示其“属性”窗口。请注意，默认命令 ID 为 ID_LINECOLOR_RED，以反映两个菜单项条目。我们将保留此 ID，但确实希望输入一个提示（用于状态栏）以反映单击“Red”所对应的操作。我们已输入“Change line color to red”。

现在可以为其他颜色输入更多下拉菜单项。我们已使用 &Green、&Blue 和 Black。输入所有这些项后，返回每个项的“属性”窗口以确认命令 ID，并为“提示”提供合适的条目。完成下拉菜单项后，构建并执行程序即可看到下拉菜单列表实际上已就位（虽然呈灰色），并准备好附加函数和代码。

#### 6.3.1 为菜单项提供功能连接

我们现在已完成向 MenuDraw 3.0 版本添加菜单栏项“Line Color”及其下拉菜单项的工作。但是，我们尚未在这些项与程序之间建立任何功能连接。下一步是为每个菜单项添加事件处理程序函数。对于 Line Color > Red 序列，可以通过右键单击“Red”以打开选项窗口并选择“添加事件处理程序”来提供事件处理程序。事件处理程序的窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_236_0.png)

图 6.17 创建事件处理程序函数

向导随后将出现。它包含默认命令名称：ID_LINECOLOR_RED 和高亮显示的消息类型：Command，以及默认函数处理程序名称：OnLinecolorRed（可编辑）。由于我们希望此处理程序函数位于视图类中，因此应在类列表中高亮显示 CMenuDrawView 类。按这些设置，如图 6.17 所示，在向导窗口中单击“添加和编辑”按钮将在视图类中创建 OnLinecolorRed 函数。对绿色、蓝色和黑色菜单项重复此过程以创建各自的处理程序函数。完成后，浏览 CMenuDrawView 成员函数以确保所有事件处理程序均已就位。另外，在继续添加函数代码之前，应将“帮助”菜单项单击并拖动到菜单栏项的最右端，以便菜单栏以标准形式出现。

现在可以开始编辑颜色函数，从下拉菜单项“Red”开始。在工作区的“类视图”窗口中，在 CMenuDrawView 类下，单击新成员函数 OnLinecolorRed 将其打开到“编辑”窗口。这是每次在下拉菜单中单击“Red”时将执行的函数。每次发生这种情况时，我们需要重置 m_Color 并重新定义实线和虚线画笔。表 6.7 所示的代码将完成此操作。第 06 行将 m_Color 定义为对应所选颜色红色。第 07 行调用一个用于重置实线和虚线画笔颜色的函数，该函数将在下面立即说明。最后，第 08 行通过调用 UpdateAllViews 重绘窗口以反映线条颜色的变化。

表 6.7 MenuDrawView.cpp (Ver. 3.0) 中的 OnLinecolorRed 清单

```cpp
/* This is the listing of OnLineColorRed */
void CMenuDrawView::OnLinecolorRed()
{
    // TODO: Add your command handler code here
    CMenuDrawDoc* pDoc = GetDocument();
    m_Color = RGB(255,0,0);
    ResetPens();
    pDoc->UpdateAllViews(NULL);
}
```

ResetPens 函数如表 6.8 所示。它已作为 CMenuDrawView 的成员函数添加，并根据需要使用成员变量 m_Color 来重置画笔颜色。第 04 行删除当前实线画笔，第 05 行根据当前 m_Color 值重新创建画笔。第 06 行和第 07 行同样更新虚线画笔。现在可以按照表 6.7 的相同格式完成 OnLinecolorGreen、OnLinecolorBlue 和 OnLinecolorBlack 函数，但需针对

表 6.8 MenuDrawView.cpp (Ver. 3.0) 中的 ResetPens 清单

```cpp
/* This is the listing of ResetPens */
void CMenuDrawView::ResetPens(void)
{
    m_SolidPen.DeleteObject();
    m_SolidPen.CreatePen(PS_SOLID, 2, m_Color);
    m_DashedPen.DeleteObject();
    m_DashedPen.CreatePen(PS_DASH, 1, m_Color);
}
```

所选颜色适用的 RGB 函数参数（黑色当然对应 0,0,0）。ResetPens 函数也将用于各函数中的画笔更新。创建并编码这些函数后，可以进行初始构建，然后执行修订版以查看其工作方式。Version 3.0 程序中尚未包含的唯一内容是 Line Color 下拉菜单中的复选标记功能。

#### 6.3.2 提供复选标记

在各种菜单项被选中或设置的下拉菜单中，会在当前处于活动状态的菜单项旁放置一个“复选标记”。放置复选标记是通过更新命令用户界面来执行的。使用形式为 UPDATE_COMMAND_UI 的消息，可使用事件处理程序向导为其生成相应的函数。对于下拉菜单，此类消息在菜单显示前进行处理，并可以在满足其复选标记条件的任何项旁设置复选标记。复选标记条件的测试（以颜色“Red”为例）在默认名为 OnUpdateLineColorRed 的函数中进行，方式与 Line Color > Red 菜单项的命令由默认名为 OnLineColorRed 的函数处理的方式大致相同。事件处理程序向导建立 OnUpdateLineColorRed 函数，并提供到相应资源的所有内部链接。在函数中添加少量代码即可使其工作。

让我们看看为 Line Color > Red 菜单项设置复选标记的过程。从“资源视图”窗口中，将菜单栏放置到“编辑”窗口。然后单击“Line Color”项以查看下拉菜单。右键单击“Red”以获取选项菜单，然后单击“添加事件处理程序”。事件处理程序向导窗口（如图 6.18 所示）将随即打开，显示命令名称：ID_LINECOLOR_RED。在类列表框中选择希望消息处理程序作为其成员函数的类——在我们的情况中，这是视图类 CMenuDrawView。然后，选择消息类型：

![](img/38091df2d0fa8b61e4b8117934be7c84_239_0.png)

图 6.18 为“Red”添加更新命令函数

UPDATE_COMMAND_UI 以指示我们现在想要创建的是更新函数（当然，我们已创建了命令函数）。还要注意，默认函数处理程序名称：OnUpdateLinecolorRed 完全可以接受。对设置满意后，单击“添加和编辑”按钮，将成员函数 OnUpdateLinecolorRed 添加到类 CMenuDrawView。此过程也应对 Green、Blue 和 Black 重复。

添加完所有更新函数后，使用工作区窗口中的“类视图”查看 CMenuDrawView 类的完整成员函数（和成员变量）列表。特别要检查，确保已拥有四个新的 OnUpdateLinecolor... 成员函数，以及已创建的四个 OnLinecolor... 成员函数。图 6.19 显示了 CMenuDrawView 的成员函数和变量列表。此时，我们将向函数 OnUpdateLinecolorRed 添加代码。在“类视图”中单击函数名以在“编辑”窗口中显示它。只需向 OnUpdateLinecolorRed 添加一行代码，即可调用

![](img/38091df2d0fa8b61e4b8117934be7c84_240_0.png)

图 6.19 类 CMenuDrawView 的新成员函数

表 6.9 MenuDrawView.cpp (Ver. 3.0) 中的 OnUpdateLinecolorRed 清单

```cpp
01 /* This is the listing of OnUpdateLinecolorRed */
02 void CMenuDrawView::OnUpdateLinecolorRed(CCmdUI* pCmdUI)
03 {
04     // TODO: Add your command update UI handler code here
05     pCmdUI->SetCheck(m_Color==RGB(255,0,0));
06 }
```

SetCheck 函数。表 6.9 显示了完成的函数。第 05 行使用作为 OnUpdateLinecolorRed 参数列表中传递并在第 02 行中指示的命令界面指针。此指针在第 05 行中引用“Red”菜单项，SetCheck 函数将放置



如果 m_Color 满足条件，则在“Red”旁边显示勾选标记。在此例中，m_Color 的类型为 COLORREF，它正与第 05 行 RGB 函数中指定的纯红色进行比较。当然，如果颜色是红色，菜单项将显示为“选中”。

最后的修订任务是将类似于第 05 行（但使用适当的 RGB）的一行插入到更新函数 OnUpdateLinecolorGreen、OnUpdateLinecolorBlue 和 OnUpdateLinecolorBlack 中，这些函数已作为视图类的成员函数创建。当此关键语句添加到每个函数后，修订将在功能上等同于我们的项目 MenuDraw 3.0。当然，“About”对话框也需要修订，才能与 MenuDraw 3.0 完全等效。花几分钟时间试用 3.0 版本。请务必注意，下拉菜单中的勾选标记确实记录了您最近的颜色选择。还要注意窗口底部状态栏中出现的菜单操作描述，它们分别对应每个菜单项的 Prompt 条目。

### 6.4 添加工具栏按钮（4.0 版本）

在我们学习 Windows 工具的下一个演示中，将开发一组工具栏按钮，以便于选择线条颜色，并且只需单击鼠标即可更改颜色。我们的示例项目 MenuDraw 4.0 包含工具栏修改，您可以在文件夹 Chap04_MenuDraw 中找到它。当然，如果您构建并运行它，可以研究其操作，并且应注意，各种颜色的工具栏按钮直接对应于线条颜色的下拉菜单项。

在本节中，我们将从文件夹 Chap03_MenuDraw 中找到的 3.0 版本项目开始。然后，我们将逐步介绍添加颜色工具栏按钮的过程，使其等同于 4.0 版本。将 MenuDraw 3.0 导入 Visual C++ 环境，并使用资源视图窗口开始修订过程。展开 MenuDraw 资源和工具栏项，以便双击 IDR_MAINFRAME。这将把项目工具栏放置在编辑窗口中，以便您设计自己的工具栏按钮。如果单击“？”按钮右侧的空白工具栏按钮，此新按钮将如图 6.20 所示放大并准备好进行编辑。当项目工具栏进入编辑窗口时，一组编辑工具会自动在环境中可用。这允许为按钮设计过程选择各种绘图工具。

您还需要查看颜色窗口，为按钮设计选择颜色。您可以在编辑窗口中右键单击以打开选项窗口，然后单击“显示颜色窗口”。

图 6.21 显示了“Red”按钮的编辑过程。请注意颜色窗口和用于编辑工具的单独窗口。我们首先选择白色，并使用“填充”工具（油漆桶）使按钮完全变白，然后开始绘图。接着选择红色和“线条”工具以开始绘制线条。

当然，如果需要，可以通过单击菜单栏上的“视图 > 全屏”将编辑窗口移至全屏（此命令用作切换开关，因此再次单击它将退出全屏模式）。

图 6.21 设计红色工具栏按钮

完成按钮设计后，您需要将按钮与相应的命令 ID 关联。为此，您需要工具栏按钮的属性窗口。在编辑窗口中右键单击，然后在弹出的选项菜单中单击 **属性**（或直接在编辑窗口中双击）以显示属性窗口。我们在图 6.22 中显示了它，您也可以在那里看到我们完成的红色按钮。最初，ID 行将包含一个默认的编号 ID。单击默认 ID 以打开包含完整命令 ID 集合的框。向下滚动，直到找到 ID_LINECOLOR_RED 并单击它。生成的 ID 应如图 6.22 所示。Prompt 行现在应填充提示“Change line color to red”，这是我们之前在 3.0 版本中为此命令设置的。图 6.22 显示了对原始命令提示的小幅添加。我们添加了“\n”和一些文本。“\n”后面出现的文本用作工具提示，当您在运行程序中让光标悬停在工具栏按钮上时，该工具提示将出现。在此例中，我们编写了“Red lines”作为工具提示。如果您现在关闭属性窗口，则已完成红色线条工具栏按钮的添加。您已绘制它，将其与命令关联，并为状态栏和工具提示提供了合适的文本。

此时，您可能希望构建并运行程序，以查看红色线条工具栏按钮是否确实正常工作。但是，您还需要为绿色、蓝色和黑色添加其他工具栏按钮。只需按照与红色按钮相同的过程操作。您还希望以标准格式排列按钮。这可以通过单击并拖动单个按钮，将其移动到工具栏上的所需位置来完成。按钮之间的分隔对于对其进行分组很有用。您可以通过在编辑窗口中单击一个按钮，然后沿工具栏滑动大约半个按钮宽度来提供分隔。我们已将颜色按钮组合在一起，并将其与“新建”按钮和“？”分开。图 6.23 显示了最终布局。

这就完成了彩色线条工具栏按钮的添加。工具栏创建非常强大，而且出乎意料地容易。在运行 MenuDraw 4.0 时，您现在可以通过单击新按钮来更改颜色。花点时间观察状态栏和弹出提示，当鼠标光标沿工具栏从一个按钮移动到另一个按钮时。

图 6.23 MenuDraw 4.0 的最终工具栏

### 6.5 创建和使用对话框窗口（5.0 版本）

弹出式对话框窗口是许多 PC 程序的标准功能，在对话框窗口中使用编辑框是向运行程序输入信息和数字最常见的方式。为了说明使用 Visual C++ 创建和编程对话框窗口的过程，我们将 MenuDraw 程序系列扩展到了 5.0 版本。此版本包含一个带有下拉菜单的“线条对话框”菜单项，允许更改绘图线条宽度。您可以在文件夹 Chap6\5_MenuDraw 中找到 MenuDraw 5.0。当然，您可以构建并运行它以熟悉其操作。单击“线条对话框 > 线条宽度”将显示一个对话框窗口，并允许您以像素为单位输入所需的线条宽度。

#### 6.5.1 为线条宽度调整做准备

与本章前面的示例一样，我们将通过修订之前的版本来执行创建 MenuDraw 5.0 所需的修订。我们将从文件夹 Chap6\4_MenuDraw 中的 MenuDraw 4.0 开始，并根据需要对其进行修改以开发对话框。由于我们将调整实线笔宽，我们首先通过向视图类添加线条宽度成员变量来开始修订。

在工作区域中显示类视图窗口，然后右键单击 CMenuDrawView。接着单击“添加 > 添加变量”，并指定名为 m_Width 的整型变量。您应该会在 CMenuDrawView 的成员变量列表中看到它。然后，我们在修订后的构造函数 CMenuDrawView 中设置初始线条宽度（表 6.10 包含新的代码清单）。表 6.10 的第 07 行显示 m_Width 被设置为我们一直用于实线的初始两像素笔宽。第 10 行中的 CreatePen 函数调用使用成员变量 m_Width 作为参数来设置实线宽度。在

表 6.10 MenuDrawView.cpp 中的 CMenuDrawView 清单（5.0 版本）

| 行 | 代码 |
|------|------|
| 01 | /* This is the listing of CMenuDrawView */ |
| 02 | CMenuDrawView::CMenuDrawView() |
| 03 | //: m_LineStyle(T("")) |
| 04 | //: m_Width(0) |
| 05 | { |
| 06 | // TODO: add construction code here |
| 07 | m_Width = 2; |
| 08 | m_LineStyle = "Solid"; |
| 09 | m_Color = RGB(0,0,255); |
| 10 | m_SolidPen.CreatePen (PS_SOLID, m_Width, m_Color); |
| 11 | m_DashedPen.CreatePen (PS_DASH, 1, m_Color); |
| 12 | } |





同样，表 6.8 中列出的 ResetPens 函数必须修改为使用 CreatePen 语句来创建第 10 行形式的实心笔。通过将成员变量 m_Width 引入 ResetPens 函数，单击“线条颜色”菜单项或工具栏按钮引起的任何颜色变化，都允许 ResetPens 在颜色变化时保持适当的线条宽度。

#### 6.5.2 为对话框窗口创建菜单项

创建对话框窗口的第一步是创建一个菜单项和一个相应的函数，当单击菜单项时，该函数会显示对话框窗口。然后该函数激活对话框窗口。之后，当单击对话框窗口的“确定”按钮时，该函数会处理在对话框中输入的信息。我们将在修订过程的下一步中，通过向菜单栏添加“线条 & 对话框”项来开始此步骤。你应该在工作区域显示“资源视图”窗口并将其展开，以显示 MenuDraw 资源。然后单击“菜单”并双击 IDR_MAINFRAME，将菜单栏带入“编辑”窗口。转到“帮助”右侧的“在此键入”区域，输入“线条 & 对话框”以给该项指定标题和快捷键。

我们现在将为线条宽度对话框设置下拉菜单项。单击菜单栏上的“线条对话框”项，并在其下方出现的“在此键入”区域中操作。输入诸如“线条 & 宽度”的标题，以提供名称和快捷键。可以通过右键单击“线条宽度”并在弹出的选项菜单中选择“属性”来查看“线条宽度”项的“属性”窗口。“编辑”窗口将如图 6.24 所示出现，其中包含“线条宽度”菜单项的“属性”窗口。请注意“标题”条目和默认 ID 条目 ID_LINEDIALOG_LINEWIDTH（我们将接受该 ID）。我们还输入了提示语“更改线条宽度”。我们现在需要添加一个由“线条宽度”项激活的函数。为此，关闭“属性”窗口。再次右键单击“线条宽度”，现在选择“添加事件处理程序”。然后将出现“事件处理程序向导”。在类列表中单击 CMenuDrawView，并在“命令”中单击

![](img/38091df2d0fa8b61e4b8117934be7c84_248_0.png)

#### 图 6.24 线条宽度属性窗口

消息类型。还接受默认的函数处理程序名称 OnLinedialogLinewidth。通过选择“添加并编辑”按钮关闭向导。

此时，“线条宽度”项已在“线条对话框”菜单栏项的下拉菜单中创建，并且我们已添加函数 OnLinedialogLinewidth，该函数将在单击时被激活。我们现在准备开发由函数 OnLinedialogLinewidth 显示的对话框窗口，该窗口将用于从用户处获取线条宽度输入。我们意识到整个过程可能看起来有点复杂，但当你做几次后，它就会变得非常自然。

#### 6.5.3 开发线条宽度对话框窗口

对话框过程的下一步是利用资源编辑来创建对话框窗口。在创建窗口时，它会与一个对话框类关联。对话框类中可用的一个函数用于在程序执行期间显示对话框窗口，并允许对话框窗口与程序本身之间交换数据。

让我们继续修订并朝着版本 5 迈进，返回到“资源视图”窗口。这次我们右键单击“对话框”文件夹以弹出选项窗口，然后单击“插入对话框”。如图 6.25 所示，一个准备编辑的对话框窗口现在出现，并且对话框列表扩展以包含默认对话框标识符 IDD_DIALOG1 作为资源视图中的附加对话框项。最初，新对话框窗口仅包含“确定”和“取消”按钮以及默认名称“对话框”。你可以通过右键单击对话框窗口本身，然后选择“属性”来开始编辑对话框。

![](img/38091df2d0fa8b61e4b8117934be7c84_249_0.png)

#### 图 6.25 创建对话框窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_250_0.png)

#### 图 6.26 编辑线条宽度对话框窗口

关闭“属性”窗口，你应该看到带有新标题的对话框窗口，如图 6.26 所示。要向对话框窗口添加一些其他功能并对其进行排列，你需要使“工具栏”和“对话框编辑器”可用。通过单击“视图” > “工具箱”，可以在开发环境的右侧显示“工具箱”窗口。当对话框窗口位于“编辑”窗口中时，对话框编辑工具会自动可用。图 6.26 显示了准备编辑的布局。“工具箱”窗口位于右侧，包含各种对话框组件。对话框编辑工具包含各种对齐辅助功能。我们需要在窗口中放置一个标签框和一个编辑控件。要添加标签框，请单击并拖动“工具箱”中的静态文本图标（标记为“Aa”）到你的“线条宽度对话框”窗口，并将其放置在方便的位置。单击并拖动“工具箱”中的编辑控件图标（标记为“ab|”），并将其放置在方便的位置以提供编辑框。通过右键单击文本框以弹出选项窗口并选择“属性”，在文本框内放置一个标签。

当“属性”窗口出现时，你可以更改所有属性，但我们只需编辑标题。因此，移动到“标题”行，输入一个合适的标签，作为对编辑框内容的有用描述。我们使用了“以像素为单位输入线条宽度”（参见图 6.27）。

关闭文本“属性”窗口，然后右键单击“编辑控件”框以弹出菜单并选择“属性”。将出现编辑控件“属性”窗口，如果你向下滚动以找到 ID 行，你会发现一个默认条目，例如 IDC_EDIT1。我们发现自定义默认控件 ID 很有用，为了说明此过程，我们已将此 ID 更改为 IDC_LineWidth。你可以在图 6.27 中看到这一点，以及我们的“线条宽度对话框”窗口的最终形式。在编辑“线条宽度对话框”窗口时，你可以根据需要重新定位、调整大小和重新对齐框和按钮。尝试使用对话框编辑的对齐工具。可以切换网格的开关以指导你，可以使用 Shift 键来突出显示和对齐多个项目，等等。

完成我们已创建的“线条宽度对话框”窗口开发的下一步是将其与一个类关联。要获得图 6.28 所示的窗口，请右键单击“线条宽度对话框”窗口并选择“添加类”。MFC 类向导窗口将打开。在图 6.28 中，我们已输入类名 CLineWidthDialog

![](img/38091df2d0fa8b61e4b8117934be7c84_251_0.png)

![](img/38091df2d0fa8b61e4b8117934be7c84_252_0.png)

#### 图 6.28 输入类 CLineWidthDialog

基类应设置为 CDialog。默认对话框 ID IDD_Dialog1 很合适。包含该类的头文件和源文件也会被赋予默认名称，我们将接受这些名称。单击“完成”按钮将关闭向导窗口并创建类。如果你现在检查“类视图”窗口，你会看到 CLineWidthDialog 作为 MenuDraw 项目中的一个新类。

要继续，我们将创建一个对话框类成员变量，它将直接连接到对话框窗口中的编辑控件。我们通过右键单击新类 CLineWidthDialog 并选择“添加” > “添加变量”来弹出“添加成员变量向导”，如图 6.29 所示的完成形式。与窗口中编辑控件的关联是通过选中“控件变量”框，然后在“控件 ID”框中滚动以找到 IDC_LineWidth（即编辑控件 ID）来完成的。接下来，滚动“类别”框以选择“值”，并移动到“变量类型”以选择“int”。最后输入成员变量名称。我们选择了 m_DialogWidth。然后，单击“完成”按钮关闭窗口。此时，你应该在类 CLineWidthDialog 中找到 m_DialogWidth 作为新成员变量。右键单击



![](img/38091df2d0fa8b61e4b8117934be7c84_253_0.png)

图 6.29 向 CLineWidthDialog 添加成员变量

m_DialogWidth 将允许你选择其属性窗口，你应该能够注意到编辑控件 IDC_LineWidth 与变量 m_DialogWidth 关联。

#### 6.5.4 函数 OnLinedialogLinewidth 的代码

至此，我们已创建了一个名为“线宽对话框”的对话框窗口。它是一个弹出式对话框窗口，当用户从菜单栏单击 LineDialog > LineWidth 时将出现。线宽对话框窗口包含一个编辑控件，用于接受我们要应用于当前图中实线的线宽调整。我们添加到类 CMenuDrawView 的成员变量 m_Width 预计将把此信息传递给视图类中的函数。CLineDialog 类中使用的成员变量 m_DialogWidth 表示用于对话框目的的线宽信息，并提供到线宽对话框窗口中编辑控件框的链接。

通过正确编写视图类的 OnLinedialogLinewidth 函数（我们已创建该函数），当单击 LineDialog > LineWidth 时，线宽对话框窗口将弹出。然后，当单击确定按钮时，用户在编辑框中插入的数字将更新绘图线宽。OnLinedialogLinewidth 所需的代码如表 6.11 所示。表 6.11 的第 06 行创建了一个 CLineWidthDialog 类的对象，我们简单地将其命名为 DialogWindow。第 07 行将其 m_DialogWidth 成员变量的值设置为 m_Width 的当前值（回想一下，最初 m_Width = 2）。第 08 行通过为 DialogWindow 对象调用 MFC 函数 DoModal 来实际触发线宽对话框窗口的显示。这会生成一个“模态”对话框窗口，即典型的对话框窗口——它需要你立即关注，操作程序将不会继续，直到你单击确定按钮以执行其操作或单击取消按钮以取消对话框。第 07 行设置的 m_DialogWidth 值最初被放置在窗口的编辑控件框中。在用户修改编辑框的内容以定义所需宽度并单击确定按钮后，窗口关闭。并且 if 语句的第 10 行将新的 m_Width 值设置为编辑框中 m_DialogWidth 的值。使用这个新线宽，第 12 行和第 13 行使用新宽度重新创建实线笔，第 14 行更新绘图。

#### 表 6.11 MenuDrawView.cpp (Ver. 5.0) 中 OnLinedialogLinewidth 的清单

```
01 /* This is the Listing of OnLinedialogLinewidth */
02 void CMenuDrawView::OnLinedialogLinewidth()
03 {
04 // TODO: Add your command handler code here
05 CMenuDrawDoc* pDoc = GetDocument();
06 CLineWidthDialog DialogWindow;
07 DialogWindow.m_DialogWidth = m_Width;
08 if (DialogWindow.DoModal()==IDOK)
09 {
10 m_Width = DialogWindow.m_DialogWidth;
11 }
12 m_SolidPen.DeleteObject();
13 m_SolidPen.CreatePen(PS_SOLID, m_Width, m_Color);
14 pDoc->UpdateAllViews(NULL);
15 }
```

在构建和执行之前，还有一件最后的事情要做。应用程序向导已为类 CLineWidthDialog 创建了一个特殊的头文件。它位于 LineWidthDialog.h 中，并且必须可供函数 OnLinedialogLinewidth 使用。通过添加语句可以保证这一点：

```
#include "LineWidthDialog.h"
```

放在文件 MenuDrawView.cpp 顶部附近，并在其他 include 语句之后。如果在此调整后构建和执行，执行的程序将允许你通过单击 LineDialog > LineWidth 并输入所需的线宽值来更改线宽。如果你在修改过程中遇到任何困难，已完成的 MenuDraw 版本 5.0 可在 Chap06_5_MenuDraw 中找到。图 6.30 显示了我们上述修改过程后的 MenuDraw 程序。线宽对话框窗口与使用近似线宽绘制的简单线条图一起显示。作为修改过程的最后一步，你可能希望将帮助项目移动到菜单栏末尾，以获得标准外观。

![](img/38091df2d0fa8b61e4b8117934be7c84_255_0.png)

图 6.30 线宽为 10 像素的 MenuDraw 窗口

### 6.6 练习

- 1. 文件夹 Chap06_1_MenuDraw 中的项目 MenuDraw 版本 1.0 包含一个下拉菜单项（编辑 > 删除线条），用于删除最后绘制的线条。在编辑菜单栏项下的下拉菜单中添加一个新项。这个新的下拉项应标记为“撤销删除线条”，并应具有加速键 Ctrl+U。未经建议的右箭头键也应充当加速键。当然，还应提供描述性的状态栏提示。添加一个带有代码的适当事件处理程序，该代码将恢复用户可能之前删除的线条并自动更新绘图。你应该包括一些基本的错误保护。例如，你不希望恢复从未创建过的线条。

- 2. 文件夹 Chap06_3_MenuDraw 包含项目 MenuDraw 版本 3.0。该项目包含一个用于选择线条颜色的下拉菜单。将品红色作为下拉菜单项添加进去，以便可以选择。这对应于 RGB (255, 0, 255)。当然，应提供一个事件处理程序和一个信息性的状态栏提示。在适当的时候，下拉菜单中应激活一个复选标记。

- 3. 文件夹 Chap06_4_MenuDraw 中的项目 MenuDraw 版本 4.0 包含用于颜色选择的工具栏按钮。基于上述练习 2 中的下拉菜单添加，添加一个品红色工具栏按钮，该按钮链接到品红色下拉菜单项，并且当鼠标光标位于工具栏按钮上时还会显示合适的工具提示。

- 4. 上述练习 1 中讨论的对 MenuDraw 版本 1.0 的修改会生成一个包含删除和撤销删除项的下拉菜单。创建两个工具栏按钮来激活这两个命令。为按钮设计可以使用的简单图标。

- 5. 文件夹 Chap06_5_MenuDraw 中的项目 MenuDraw 版本 5.0 包含一个用于线条对话框的菜单栏项。其下拉菜单显示线宽并生成一个对话框窗口，允许调整实线宽度。向这个下拉菜单添加一个线条颜色项，以便单击 线条对话框 > 线条颜色 时生成一个带有三个标签清晰的编辑框的对话框窗口，允许单独指定线条颜色的 RGB 值。单击此对话框中的确定按钮后，应使用新线条颜色更新窗口。

- 6. 修改项目 MenuDraw 5.0，使“线条颜色”成为每条线条的属性，并且每条线条始终使用首次绘制时激活的线条颜色来绘制。当然，该项目应具有完整的 Windows 功能，以便在窗口最大化、最小化等时，绘制的线条图像能够适当地重新绘制。

- 7. 修改项目 MenuDraw 5.0，使其除了绘制线条外还能绘制圆形和矩形。创建一个带有下拉菜单的菜单栏项，以允许选择绘图模式。对于每个下拉菜单项，在状态栏提示中提供线条、圆形或矩形的基本绘图说明。创建工具栏按钮，以单击一次即可激活所需的绘图模式。还应该可以使用编辑菜单栏项下的删除操作删除最后绘制的线条、圆形或矩形。

## 与 Windows 工具的更多探险

在第 6 章中，我们开始创建具有我们作为 PC 用户所熟悉的 Windows 程序外观和感觉的程序。本章继续探索 Microsoft Foundation Classes 中的 Windows 工具，这些工具可用于开发功能齐全的 Windows 程序。

我们首先回到第 5 章中的一个早期项目，即第 5.6 节的 SimpleDrawSnap 项目。我们现在将把项目名称更改为 SnapDraw，以表明在本章对其进行修改的过程中，它将不再显得那么“简单”。新的 SnapDraw 项目已作为多文档项目创建，以便它可以处理多个窗口，通常每个打开的文档对应一个窗口。总体而言，本章的一般格式遵循第 6 章的模式。我们将把 SnapDraw 项目从其 0.0 版本形式经过一系列修订。对于每次修订，我们将详细描述所做的更改，包括你自行从一个版本转到另一个版本所需的所有指针和单击操作。在推进过程中，将考虑为 SnapDraw 程序增加几项新功能。这些包括：自定义图标以表示 SnapDraw 及其文件、创建和使用包含多个编辑框的对话框窗口、捕获当前对话框窗口大小及其在图形编程中的应用、使用单选按钮控制程序功能、开发文本文件格式作为替代输出格式，以及在多文档格式中执行绘图操作。




### 7.1 SnapDraw (Version 0.0)

SnapDraw 版本 0.0 位于文件夹 Chap70_SnapDraw 中。此 SnapDraw 项目是作为 Visual C++ MFC 应用程序创建的，使用默认的“多文档界面”并选择 MFC 标准样式。但是，SnapDraw 中的程序代码、成员变量等与第 5.6 节 SimpleDraw Snap 项目的原始程序代码重复。SnapDraw 是使用 MFC 应用程序向导的标准设置创建的，除了“文档模板属性”除外，我们在文件扩展名框中输入了“snp”，在文档类型名框中输入了“Drawing”，如图 7.1 所示。此图还显示了多文档环境中常用的窗口标题、默认文件名等各种选项。除了我们的“Drawing”条目外，我们只是接受了应用程序向导建议的默认设置。对于某些应用程序，仔细选择和编辑名称可能很有用。

![](img/38091df2d0fa8b61e4b8117934be7c84_260_0.png)

图 7.1 设置文件扩展名

当你生成并运行 SnapDraw 版本 0.0 时，你会发现它包含 SimpleDrawSnap 的吸附网格功能及其文件保存功能。但是，你也会注意到多文档格式，即为每个当前文档打开一个窗口。这里提供了所有熟悉的 Windows 管理工具。当你通过单击文件 > 新建（或单击工具栏上的新建文档图标）打开一个新文档时，一个新窗口将自动出现在主程序窗口中，包含其所代表的文档名称。每个单独窗口最初默认使用文档名称“Drawing”加上适当的数字作为标题。主标题栏包含主框架标题以及活动窗口的文档名称。图 7.2 显示了程序 SnapDraw，其中包含两个窗口，默认标题分别为 Drawing1 和 Drawing2。我们在每个窗口中绘制了一个简单的图形，且文档 Drawing2 处于活动状态。相应地，主标题栏包含标题 SnapDraw – Drawing2。你可以通过最小化、最大化或调整窗口大小来轻松操作这些窗口。单击窗口 > 层叠或窗口 > 平铺将自动排列当前打开文档的窗口。你也可以尝试单击窗口 > 新建窗口以弹出文档的备选“视图”，但要使此功能有用，需要专门的编程，这超出了我们的兴趣范围。在进入版本 1.0 时，当我们整理菜单栏和工具栏时，将删除窗口 > 新建窗口命令。

#### 7.1.1 自定义 SnapDraw 图标

在 Windows 环境中，我们熟悉“图标”或用于表示程序和文件的小图形。乍一看，这些图标立即提供关于我们在桌面或文件夹中可能看到的程序或文件性质的信息。使用应用程序向导开发的程序为程序本身及其写入的文件使用一组默认图标。到目前为止，我们所有示例程序使用的图标都是以积木形式呈现的熟悉“MFC”。

![](img/38091df2d0fa8b61e4b8117934be7c84_262_0.png)

修改 MFC 图标以及应用程序向导程序的默认文件图标实际上非常简单。该过程始于在开发环境的工作区域中显示资源视图窗口。展开 SnapDraw 资源，然后展开“图标”，将显示 SnapDraw 程序的两个图标项，其资源 ID 分别为 IDR_DRAWINGTYPE 和 IDR_MAINFRAME。如果未进行任何图标修改，单击 IDR_MAINFRAME 会将熟悉的 MFC 默认程序图标放入编辑窗口中，准备进行编辑。同样，在任何修改之前单击 IDR_DRAWINGTYPE 项会将默认文件图标放入编辑窗口。图 7.3 中显示的图标是应用程序向导提供的默认程序图标。它以可编辑的放大网格形式显示，而左侧的较小形式则指示正常的图标大小和外观。在编辑窗口中右键单击将弹出一个选项菜单，如图 7.3 所示。该菜单包括一个显示颜色窗口的项，单击它将显示用于编辑图标的颜色选择。当前图像类型项（如图 7.3 所示）显示可用的不同图标格式。例如，在此情况下，有一个 32x32 像素图标大小（此处显示）和一个 48x48 像素图标大小，两者都有 4 位颜色选择（即 16 种颜色）。如果你正在自定义图标，你会希望为所需的不同显示创建不同大小的图标。但是，有许多图标图像类型可用，你可能会发现移除一些以获得一组简单的图标很方便。选项菜单项“删除图像类型”对此很有用。对于此示例，我们使用了一小组十六色（即 4 位）图标以简化图标创建。

图 7.3 准备编辑程序图标

![](img/38091df2d0fa8b61e4b8117934be7c84_263_0.png)

图 7.4 编辑 24x24 程序图标

![](img/38091df2d0fa8b61e4b8117934be7c84_264_0.png)

图 7.4 中显示用于编辑的图标是带有 16 种颜色的 24x24 像素图标。程序窗口内、桌面上或“文件资源管理器”中的各种显示都需要不同大小的图标。例如，当你在文件资源管理器中单击“查看”时所提到的“小图标”是 16x16 像素图标。在图 7.4 中，可以通过选择 16x16 像素、4 位颜色条目来编辑这个较小的图标以在编辑窗口中显示。图标 IDR_MAINFRAME 出现在运行中的 SnapDraw 程序的标题栏中，并且每当显示程序的可执行文件 SnapDraw.exe 时（例如在文件资源管理器中），它也代表该程序。我们以 16 种颜色编辑了该图标的 48x48、32x32、24x24 和 16x16 像素版本，以创建蓝色棋盘格程序图标。我们删除了提供的各种其他图标选项。

SnapDraw 版本 0.0 的 Serialize 函数包含用于保存和读取文件的程序代码（与第 5.6 节的原始 SimpleDrawSnap 程序一样）。但是，由于在项目创建期间指定了 .snp 扩展名，与 SnapDraw 程序开发和关联的文件现在包括 .snp 扩展名。在使用 SnapDraw 时，可以通过单击文件 > 保存或文件 > 另存为（在适当的时候）轻松保存包含图纸的文档。当窗口包含存储的文档时，窗口名称将采用文件名。这可以在图 7.5 中看到，其中 SnapDraw 的主窗口包含两个打开的窗口，保存的文件名为 1Square.snp 和 3Square.snp（当然，1Square.snp 中绘制了一个正方形，3Square.snp 中绘制了三个正方形）。图 7.5 还显示了单击菜单栏上的文件 > 打开后显示的“打开”窗口。打开窗口中显示了三个文件，文件 2Square.snp 准备打开和显示。

图 7.5 包含为 SnapDraw 开发的图标。主窗口的标题栏显示了替换了 MFC 积木的 SnapDraw 棋盘格图标。1Square.snp 和 3Square.snp 的文档窗口各自在窗口左上角包含文件图标（IDR_DRAWINGTYPE）。最后，打开窗口中列出的文件名在每个文件名左侧也包含文件图标。程序图标和文件图标（大和小）均以像素形式存储在项目文件夹的子文件夹“res”中的图标文件里。

![](img/38091df2d0fa8b61e4b8117934be7c84_265_0.png)

图 7.5 带有自定义图标的 SnapDraw 窗口



### 7.2 SnapDraw 的首次修订（1.0 版）

如上所述，SnapDraw 0.0 的程序代码复制了在第 5.6 节中讨论的 SimpleDraw Snap 的编程。在开发 SnapDraw 0.0 程序时所做的初始更改已在第 7.1 节中描述，包括添加多文档功能、.snp 文件扩展名以及自定义程序图标。我们将现在描述从 0.0 版到 SnapDraw 1.0 的修订，你可以在文件夹 Chap7_SnapDraw 中找到它。如果你构建并执行 SnapDraw 1.0，你会发现它继续以多文档形式存在，并且自定义图标仍在使用。你还会发现菜单栏和工具栏已被清理，不再使用的选项已被移除。此外，已添加“编辑 > 删除线”命令以移除最后绘制的线条，工具栏上的“剪刀”或“剪切”按钮已连接到删除线命令。

我们将简要描述对 SnapDraw 0.0 的修订，以获得 1.0 版形式。在此过程中，我们将遵循与第 6.1 节中描述的类似过程。首先，我们将 SnapDraw 0.0 导入开发环境并显示资源视图窗口。然后，我们展开 SnapDraw 资源，同时也展开菜单。在这里，我们看到主框架窗口菜单栏标识为 IDR_MAINFRAME。我们还看到当有活动文档窗口时出现的菜单栏标识为 IDR_DRAWINGTYPE。双击 IDR_MAINFRAME 将主框架菜单栏带入编辑窗口。检查文件、视图和帮助下的每个下拉项，在我们完成使用 SnapDraw 之前，所有这些项可能对我们都有用，因此不需要修订。现在，双击 IDR_DRAWINGTYPE 将带出在有活动窗口时生效的菜单栏。此菜单栏的下拉菜单包含一些额外项。但是，文件下的下拉菜单没问题，因为程序中已经包含文件保存功能，并且在我们完成 SnapDraw 修订之前，我们还将使用打印选项。在编辑下，我们将把撤销项转换为删除线，但其他项应被移除。首先，单击撤销项下方的“分隔线”以使该行高亮。然后按 Delete 键移除该行，并继续按 Delete 键，直到编辑下拉菜单中所有剩余项都被移除且仅剩撤销项。

我们继续沿菜单栏向下移动到视图。此下拉菜单仅包含我们希望保留的工具栏和状态栏项。在窗口下，新建窗口项需要专门的编程才能有效使用。由于我们不打算探索此功能，我们通过单击新建窗口项使其高亮并按 Delete 键将其删除。这使得窗口下拉菜单下仅剩级联、平铺和排列图标。所有这些在排列窗口时都很有用，因此将保留原位。菜单栏上的帮助项无需修订。

我们将稍后返回菜单栏，在编辑中添加删除线项。但现在，让我们继续处理工具栏。在资源视图窗口中，我们展开工具栏项，并在其下单击 IDR_MAINFRAME 将工具栏带入编辑窗口。我们希望保留新建、打开、保存、剪切、打印和关于（问号）按钮。只有复制和粘贴按钮应从工具栏中移除。这是通过单击每个按钮并将其拖到空白区域来完成的。在移除复制和粘贴按钮后，工具栏被重新组织，将文件操作按钮（即新建、打开和保存）放在一起。然后，在一个分隔线之后，出现打印按钮，接着是另一个分隔线，然后是剪切按钮。关于按钮出现在最后一个分隔线之后。这些重新排列都可以通过在编辑窗口中单击和拖动按钮来完成。小心不要将按钮放入空白区域，否则它可能会消失。如果发生这种情况，你可能会发现 Visual Studio 环境的“编辑 > 撤销”命令非常有用。按钮之间的分隔可以在编辑窗口中通过单击按钮并沿工具栏拖动大约半个按钮宽度来完成。

图 7.6 显示了编辑窗口中我们最终的工具栏配置。此时，你可以构建并执行 SnapDraw 程序（如果需要，单击“生成 > 重新生成解决方案”）。它将正常执行（包含多个窗口等），但工具栏上的剪切按钮（剪刀）将显示为灰色，因为它尚未可用。如果你单击菜单栏上的编辑，你还会发现其下拉菜单项也被置灰。

![](img/38091df2d0fa8b61e4b8117934be7c84_268_0.png)

图 7.6 带有编辑工具的工具栏窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_268_1.png)

图 7.7 “删除线”属性窗口

在这两种情况下，这是因为命令尚未提供编程代码。我们现在使用与第 6.1.4 节相同的过程，在编辑菜单项下创建删除线命令。在资源视图窗口中展开菜单并单击 IDR_DRAWINGTYPE 将菜单栏带入编辑窗口。在编辑窗口中，单击编辑以查找其下拉菜单。然后右键单击撤销以打开选项菜单并选择属性。在属性窗口（图 7.7）中，应编辑标题以反映删除线操作和 Ctrl+R 加速键。我们还在提示框中放置了一条合适的提示行。图 7.7 显示了完成的属性窗口。在关闭属性窗口之前，请注意 ID_EDIT_UNDO 被保留为删除线命令的 ID。

当然，删除线操作需要一个事件处理程序函数。要创建它，我们在编辑窗口中单击删除线以使其高亮，右键单击以打开选项菜单，然后选择添加事件处理程序。事件处理程序窗口出现，ID_EDIT_UNDO 作为命令处理程序名称（如第 6.1.4 节所示），我们确保在类列表框中高亮显示视图类。我们还在消息框中选择命令，并注意 OnEditUndo 是默认的函数处理程序名称。单击添加和编辑按钮将新的 OnEditUndo 函数带入编辑窗口。此函数需要与表 6.1 中看到的相同的代码，但第 02 行中的类名除外。添加代码后，你应该能够构建并执行 SnapDraw。此时，你应该能够绘制几条线，并通过单击菜单栏上的“编辑 > 删除线”或按 Alt+E+D 使用快捷键逐一删除它们。

1.0 版要完成的最后几项是将工具栏“剪刀”按钮连接到删除线，并实现 Ctrl+R 和左箭头键作为加速键。加速键在资源视图窗口中通过展开加速键并单击 IDR_MAINFRAME 进行调整。然后按照第 6.1.5 节之前描述的过程调整 ID_EDIT_UNDO 命令的加速键。最后，在资源视图窗口中展开工具栏项，并在工具栏下单击 IDR_MAINFRAME。这将把工具栏带入编辑窗口。单击“剪刀”以高亮显示剪切按钮，然后右键单击以查看选项菜单并选择属性。

剪切按钮的属性窗口将如图 7.8 所示出现。在 ID 框中滚动命令并选择 ID_EDIT_UNDO，如图 7.8 所示。这将删除线命令与剪切按钮关联。剪切按钮属性窗口中也显示了提示框，“\n”之后出现的文本将在鼠标光标停留在剪切按钮上时显示。我们只是输入了“删除线”来描述按钮操作。现在你可以关闭属性窗口并构建和执行 SnapDraw 程序。你会发现它具有 SnapDraw 1.0 的所有功能。在使用程序时，请注意你可以在程序主窗口中的任何活动窗口内绘图。还要注意，删除线操作可通过剪切按钮在活动窗口中工作，并且你可以通过单击工具栏上的保存按钮为活动窗口执行保存操作。当然，你可以尝试“文件 > 打印预览”或甚至“文件 > 打印”，但此时不要期望非常满意的结果。在第 7.5 节之后，打印将更加有用。

![](img/38091df2d0fa8b61e4b8117934be7c84_270_0.png)

图 7.8 “剪刀”工具栏按钮属性




### 7.3 网格大小调整与 OnSize（版本 2.0）

修订 SnapDraw 程序的下一步是添加可调节的网格大小，并改进将像素网格绘制到窗口中的过程。这些功能已添加到 SnapDraw 的 2.0 版本中，你可以在文件夹 Chap7_2_SnapDraw 中找到它。在下面的讨论中，我们将遵循修订 SnapDraw 以将其更新到 2.0 版本的过程。但首先，你需要通过构建和执行 SnapDraw 2.0 来查看新功能。你会很快注意到，菜单栏现在包含一个用于网格大小对话框的新项目。如果你在菜单栏上单击 Grid Size，将出现一个标记为 Set Grid Size 的对话框窗口。这个对话框窗口允许选择垂直和水平方向的网格大小（以像素为单位）。如果你尝试几次，你会发现它允许更改活动窗口的像素网格。如果你同时打开了多个窗口，可以通过将特定窗口设为活动窗口来控制该窗口的网格大小。执行几个绘图操作以查看吸附到网格的过程，并注意它在不同网格大小下的工作方式。

#### 7.3.1 创建菜单项 Grid Size 及其功能

要开始修订 SnapDraw 1.0，我们将其导入开发环境并切换到资源视图窗口。我们展开菜单项，然后双击 IDR_DrawingTYPE 将活动菜单栏带入编辑窗口。我们需要创建一个 GridSize 菜单项，它将激活 OnGridSize 函数。然后我们将安排 OnGridSize 显示对话框窗口，该窗口允许选择垂直和水平网格大小。要遵循的过程与第 6.5 节中用于创建早期线宽对话框窗口的过程非常相关。但是，在此情况下，我们将处理对话框窗口中的两个独立输入以及同时调整两个变量。一旦你将此过程完成到底，你将能够创建和使用带有多个编辑框的对话框窗口。

![](img/38091df2d0fa8b61e4b8117934be7c84_272_0.png)

图 7.9 “Grid Size”的属性窗口

从资源视图窗口，将菜单栏放置在编辑窗口（IDR_DrawingTYPE）中，并在菜单栏右侧的“Type Here”框中输入 &Grid Size。双击此条目以弹出其属性窗口，并将属性窗口中的 Pop-up 行更改为“False”（我们希望在此处直接转到对话框窗口，而没有下拉菜单）。还要注意 ID 行上的条目。如果它是空白的，关闭属性窗口，然后再次双击新的 Grid Size 菜单项。属性窗口应在 ID 行上显示命令标识 ID_GRIDSIZE。图 7.9 显示了此时的属性窗口，我们还在 Prompt 行中输入了合适的文本。再次关闭属性窗口。

我们现在使用常规过程创建一个由 GridSize 命令激活的函数。右键单击 GridSize 项会弹出一个选项菜单，我们单击 Add Event Handler。当事件处理程序向导窗口出现时，请注意 ID_GRIDSIZE 在命令名称框中，且“COMMAND”在消息类型框中被高亮显示。事件处理程序函数的建议名称为 OnGridSize。我们希望将此函数放置在视图类中，因此单击类列表框中的 CSnapDrawView。最后，单击 Add and Edit 按钮以关闭窗口并创建 OnGridSize 函数。你现在应该能够找到 OnGridSize 作为类 CSnapDrawView 的成员函数。你可能还想在此阶段构建和执行程序，以确保没有错误。当程序执行时，你应该看到 Grid Size 菜单项，但如果你单击它，它将不起作用。

我们稍后将回到 OnGridSize 函数，但首先我们需要创建它将使用的对话框窗口。

#### 7.3.2 创建对话框窗口 Set Grid Size

要创建图 7.10 中的 Set Grid Size 对话框窗口，我们将按照第 6.5 节中已详细描述的一般策略进行操作。这始于资源视图窗口，我们在其中右键单击 Dialog，然后从弹出的选项窗口中选择 Insert Dialog。然后，一个常规对话框将出现在编辑窗口中，准备进行编辑。对话框窗口标题是通过右键单击初始 Dialog 标题并从弹出菜单中选择 Properties 来插入的。在生成的属性窗口中，在标题行上输入 Set Grid Size，然后关闭属性窗口。我们将使用默认的对话框标识 IDD_DIALOG1。从工具箱窗口，单击并拖动两个静态文本框（标记为 Aa）到你的对话框窗口中。同时，单击并拖动两个组合框（带有小滚动图标）到对话框窗口中。逐个右键单击静态文本框并选择 Properties 以访问它们的属性窗口。在每个的标题行上，输入将用于标识组合框的合适标签。我们使用了 "Vertical grid in pixels" 和 "Horizontal grid in pixels"。

逐个右键单击组合框并选择 Properties 以查看框的属性窗口。我们已将组合框 ID 更改为 IDC_VertGrid 和 IDC_HorizGrid，分别对应垂直框和水平框。组合框将允许选择水平和垂直方向的网格间距。

此选择将通过单击下拉列表中提供的几个选项之一，或通过键盘直接输入来完成。列表中的条目使用分号在组合框的属性窗口的 Data 行上输入。我们已输入 2:5;10:20;25:50。为了允许按原样显示此列表，你必须在属性窗口的 Sort 行上选择“False”。在完成两个组合框的此过程后，你可以调整对话框窗口的外观，按喜好重新排列框和按钮。调整大小可能有助于此排列过程。调整组合框的大小将影响下拉列表的外观。请注意，你也可以通过单击开发环境菜单栏上的 Format > Test Dialog 来测试对话框窗口的操作。我们的最终布局如图 7.10 所示，并显示了水平网格的下拉列表。

![](img/38091df2d0fa8b61e4b8117934be7c84_274_0.png)

图 7.10 测试 Set Grid Size 对话框窗口

与第 6.5 节一样，我们必须为 Set Grid Size 对话框窗口关联一个类。该类通过在编辑窗口中右键单击 Set Grid Size 对话框，并在生成的选项菜单中选择 Add Class 来定义。然后将出现类向导窗口。请注意，IDD_DIALOG1 是对话框窗口的标识符。将基类设置为 CDialog，并为要与对话框窗口关联的类输入一个名称。我们使用了 CGridSizeDialog，这导致类程序代码的文件名为 GridSizeDialog.h 和 GridSizeDialog.cpp。单击 Finish 按钮将关闭类向导并创建新类（检查类视图窗口）。

现在必须在对话框类中为 Set Grid Size 对话框窗口中的每个组合框创建成员变量。这可以从类视图窗口完成，方法是右键单击类 CGridSizeDialog 并选择 Add > Add Variable 以显示添加成员变量向导。然后在向导窗口中检查“控件变量”框，并在控件 ID 框中选择 IDC_VertGrid（以引用对话框窗口中最左侧的组合框）。还在类别框中选择 Value，并在变量类型框中保留 CString。最后，输入你希望与此组合框关联的成员变量名称。我们使用了 m_DialogVGrid。你现在应该对我们之前标识为 IDC_HorizGrid 的另一个组合框重复此过程。图 7.11 显示了在声明 m_DialogHGrid 后的添加成员变量窗口。完成后，在类视图窗口中展开 CGridSizeDialog 类以确保你已成功。你现在应该看到 m_DialogVGrid 和 m_DialogHGrid 作为成员变量。请记住，这些是 CString 类的对象。

#### 7.3.3 编程函数 OnGridSize

事件处理程序函数 OnGridSize 通过单击菜单栏项 Grid Size 来激活。我们希望使用 OnGridSize 来显示 Set Grid Size 对话框窗口，初始化对话框窗口中的组合框变量，并在单击对话框窗口的 OK 按钮时接收新更改的变量。我们已创建两个视图类成员变量来处理网格大小选择。这些变量通过在类视图窗口中右键单击类名 CSnapDrawView 并选择 Add > Add Variable 来声明。我们已将 m_VGrid 和 m_HGrid 插入为整数成员变量。在构造函数 CSnapDrawView 中，我们已重写默认初始化，并将 m_VGrid 和 m_HGrid 设置为初始值十。这对应



![](img/38091df2d0fa8b61e4b8117934be7c84_276_0.png)

图 7.11 将 m_DialogHGrid 添加到 CGridSizeDialog 类

用于 SnapDraw 1.0 版中我们一直用于吸附到网格操作的网格间距。

在声明并初始化成员变量 m_HGrid 和 m_VGrid 后，我们可以查看表 7.1 列表中所示的 OnGridSize 函数的程序代码。在此代码中，第 05 行将 DialogWindow 声明为我们 CGridSizeDialog 类的一个对象。第 06 行和第 07 行创建 CString 对象“buffer”，并将其加载为与当前网格大小值 m_VGrid 对应的字符串。第 08 行随后将对话框 CString 变量 m_DialogVGrid 的值设置为与当前 m_VGrid 对应的值。同样，第 09 行和第 10 行将对话框中的 CString 对象 m_DialogHGrid 设置为与整数视图类变量 m_HGrid 对应的值。这样一来，Set Grid Size 对话框窗口中的两个组合框在打开对话框窗口时即被初始化。第 11 行的 if 语句为 DialogWindow 调用 DoModal 函数。当单击 OK 按钮时

#### 表 7.1 SnapDrawView.cpp (Ver. 2.0) 中 OnGridSize 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the listing of OnGridSize */ |
| 02 | void CSnapDrawView::OnGridSize() |
| 03 | { |
| 04 | // // TODO: Add your command handler code here |
| 05 | CGridSizeDialog DialogWindow; |
| 06 | CString buffer; |
| 07 | buffer.Format(L"%d", m_VGrid); |
| 08 | DialogWindow.m_DialogVGrid = buffer; |
| 09 | buffer.Format(L"%d", m_HGrid); |
| 10 | DialogWindow.m_DialogHGrid = buffer; |
| 11 | if (DialogWindow.DoModal()==IDOK) |
| 12 | { |
| 13 | m_VGrid = _wtoi(DialogWindow.m_DialogVGrid); |
| 14 | m_HGrid = _wtoi(DialogWindow.m_DialogHGrid); |
| 15 | } |
| 16 | CSnapDrawDoc* pDoc = GetDocument(); |
| 17 | pDoc->UpdateAllViews(NULL); |
| 18 | } |

用户输入后，第 13 行和第 14 行将 m_VGrid 和 m_HGrid 重置为组合框中剩余的值。函数 _wtoi() 用于将 CString 对象转换为其整数值（宽字符字符串转整数）。最后，第 16 行和第 17 行更新文档的窗口。为了使 CGridSizeDialog 类可供 OnGridSize 函数使用，请确保已在 SnapDrawView.cpp 文件顶部附近添加了 #include "GridSizeDialog.h"。它应紧跟在其他 include 语句之后。

这是检查编程工作的好地方。你应该能够构建并执行你的修订版。这样做后，Grid Size 菜单栏项应已就位，如果你单击它，Set Grid Size 对话框窗口应出现，组合框条目的初始值为十。如果你输入不同的数字并单击 OK，你的网格大小暂时不会改变（我们尚未添加代码）。但是，如果你再次单击 Grid Size 菜单栏项，Set Grid Size 对话框窗口应重新出现，并包含组合框中更新后的值。

#### 7.3.4 使用 m_VGrid 和 m_HGrid

我们现在已具备进行最终编程的所有条件，该编程将显示网格大小变化，并允许在可调网格大小下执行吸附到网格操作。像素网格当然是在 CSnapDrawView 类的 OnDraw 函数中显示的，如表 7.2 所示。此程序代码与之前在表 5.24 中显示的代码非常相似。第 07 行到第 11 行有一组嵌套的 for 循环用于显示像素。所需的唯一修改是通过引入 m_VGrid 和 m_HGrid 变量，将这些循环中的增量从固定值十更改。

除了为可调网格大小正确显示像素外，程序还必须“吸附”到新的像素位置。这需要更改 NearestGridPoint 成员函数，如表 7.3 所示。其形式与之前在表 5.26 中显示的相似。在此情况下，第 08 行到第 23 行又有一组嵌套的 for 循环，必须分别在第 08 行和第 10 行由 m_HGrid 和 m_VGrid 递增。此外，在

#### 表 7.2 SnapDrawView.cpp (Ver. 2.0) 中 OnDraw 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the Listing of OnDraw */ |
| 02 | void CSnapDrawView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 | CSnapDrawDoc* pDoc = GetDocument(); |
| 05 | ASSERT_VALID(pDoc); //(pDoc)return; |
| 06 | // TODO: add draw code for native data here |
| 07 | for (int xp=0;xp<1000; xp += m_HGrid) { |
| 08 | for (int yp=0;yp<800;yp += m_VGrid) { |
| 09 | pDC->SetPixel(xp,yp,0); |
| 10 | } |
| 11 | } |
| 12 | pDC->SelectObject(&m_BluePen); |
| 13 | for (int i=0; i < pDoc->NumLines; i++) { |
| 14 | pDC->MoveTo(pDoc->PPoint[i]); |
| 15 | pDC->LineTo(pDoc->LPoint[i]); |
| 16 | } |
| 17 | } |

#### 表 7.3 SnapDrawView.cpp (Ver. 2.0) 中 NearestGridPoint 的列表

| 行号 | 代码 |
|------|------|
| 01 | /* This is the listing of NearestGridPoint */ |
| 02 | void CSnapDrawView::NearestGridPoint(CPoint *PtClickedPoint) |
| 03 | { |
| 04 | double SavSqDis = 1.0E06; |
| 05 | int SavX, SavY, dx, dy; |
| 06 | int PointX = PtClickedPoint->x; |
| 07 | int PointY = PtClickedPoint->y; |
| 08 | for (int xp=0;xp<1000;xp=xp+m_HGrid) |
| 09 | { |
| 10 | for(int yp=0;yp<800;yp=yp+m_VGrid) |
| 11 | { |
| 12 | dx = abs(xp - PointX); |
| 13 | dy = abs(yp - PointY); |
| 14 | if(dx < m_HGrid && dy < m_VGrid) { |
| 15 | double SqDis = dx*dx + dy*dy; |
| 16 | if(SqDis < SavSqDis) { |
| 17 | SavSqDis = SqDis; |
| 18 | SavX = xp; |
| 19 | SavY = yp; |
| 20 | } |
| 21 | } |
| 22 | } |
| 23 | } |
| 24 | PtClickedPoint->x = SavX; |
| 25 | PtClickedPoint->y = SavY; |
| 26 | } |

第 14 行的距离测试也需要按所示插入可调网格变量 m_HGrid 和 m_VGrid。对 OnDraw 和 NearestGridPoint 进行编程更改后，SnapDraw 的可调网格部分即可正常工作。但是，在构建和执行之前，你应再次访问资源视图窗口。在编辑窗口中显示菜单栏，并单击并拖动 Grid Size 菜单项，直到它位于 Window 和 Help 项内部。Window 和 Help 出现在菜单栏末尾是相当标准的。有了此更改，你即可构建并执行，以检查像素间距显示的调整，并检查带有可调间距的吸附到网格操作。图 7.12 显示了运行两个不同网格间距窗口的 SnapDraw 修订版。

![](img/38091df2d0fa8b61e4b8117934be7c84_280_0.png)

图 7.12 SnapDraw 中的网格大小调整

#### 7.3.5 OnSize 函数

Microsoft Foundation 类库中内置的众多函数和消息为 Windows 环境中的绘图和成像提供了帮助。Windows 消息 WM_SIZE 是一个简单示例，可以很好地用于我们的 SnapDraw 程序。每当显示窗口时，此消息都会在程序中提供窗口尺寸。

在我们的 SnapDraw 程序的 OnDraw 函数（表 7.2）中，你可能已经注意到，像素网格始终在固定范围内绘制（x 最高 1000，y 最高 800）。同样，当 NearestGridPoint 函数（表 7.3）搜索最近网格点时，它也在相同的固定 x 和 y 值范围内运行。这些操作对小窗口和大窗口都一致，并且固定范围需要设置得足够大，以覆盖预期的最大窗口。在这种情况下，当实际显示小窗口时，会发生许多额外操作。可以通过识别窗口大小并仅考虑窗口内的像素范围来避免这些问题。此功能已包含在 SnapDraw 2.0 中。

在此 SnapDraw 修订版中使用可调像素范围的第一步是将 OnSize 函数设为 CSnapDrawView 类的成员。这是通过使用 CSnapDrawView 类的属性窗口和 WM_SIZE 消息来完成的，方式与我们在第 4 章和第 5 章中使用 WM_KEYDOWN、WM_LBUTTONDOWN、WM_MOUSEMOVE 等消息相同。在开发环境中打开当前的 SnapDraw 程序后，显示类视图窗口，右键单击属性。然后在属性窗口中单击消息，并在消息框中向下滚动到 WM_SIZE 以将其选中。单击其右侧，将 OnSize 消息处理程序函数添加到 CSnapDrawView 的成员列表中。

要使用 OnSize 函数，我们需要有表示窗口 x 和 y 尺寸的视图类成员变量。向 CSnapDrawView 类添加整数成员变量 m_XLimit 和 m_YLimit。然后，这些变量可以如表 7.4 所示在 OnSize 函数中使用。每当窗口即将显示时，OnSize 会执行，参数列表第 02 行中的变量 cx 和 cy 将接收以像素为单位的窗口 x 和 y 尺寸。然后，在 OnSize 的第 06 行和第 07 行中，视图类成员变量 m_XLimit 和 m_YLimit 将被设置为 cx 和 cy 的值。为了仅绘制足够填充当前窗口的像素，我们对表 7.2 的 OnDraw 函数进行了一些小更改。在 OnDraw 函数的第 07 行中，我们将 for 循环的 x 限制更改为 m_XLimit（之前为 1000），在第 08 行中，我们将 y 限制更改为 m_YLimit（之前为 800）。这样一来，像素网格的大小会改变以匹配当前窗口。同样，为了使最近网格点搜索保持在窗口范围内，我们更改表 7.3 的 NearestGridPoint 函数，在第 08 行和第 10 行使用 m_XLimit 和 m_YLimit 作为搜索的限制。做出这些更改后，表 7.2 和表 7.3 的列表即处于完成的 Version 2.0 形式。

在使用 SnapDraw 2.0 时，你可能会注意到在大窗口或小窗口中绘制像素网格的差异。由于大窗口中需要放置更多像素，你可能会注意到延迟



#### 表 7.4 SnapDrawView.cpp (Ver. 2.0) 中的 OnSize 列表

```
01 /* This is the listing of OnSize */
02 void CSnapDrawView::OnSize(UINT nType, int cx, int cy)
03 {
04   CView::OnSize(nType, cx, cy);
05   // TODO: Add your message handler code here
06   m_XLimit = cx;
07   m_YLimit = cy;
08 }
```

尤其是在网格尺寸较小的情况下，像素绘制过程。如果您难以分辨差异，并怀疑 OnSize 函数是否正常工作，请尝试将 OnSize 中的限制设置为小于窗口大小的值（例如，尝试 XLimit = cx – 100）。构建并执行，并对窗口大小进行几次调整后，您应该能够看到，限制实际上是有效的。

### 7.4 使用单选控制按钮 (版本 3.0)

SnapDraw 3.0 包含用于打开和关闭吸附到网格功能以及控制像素网格外观的单选控制按钮。您可以在文件夹 Chap73_SnapDraw 中找到 SnapDraw 3.0。构建并执行程序后，您会看到菜单栏中添加了一个标记为“Snap and Grid”的项目。单击此项目后，将出现一个包含两组单选按钮的对话框窗口。一组控制吸附到网格过程，另一组将像素显示切换为浅灰色或完全关闭像素。这些按钮被称为单选控制按钮，因为它们模拟了带有机械按钮的旧式收音机（特别是汽车收音机）的行为。同一时间只能按下一个按钮。按下第二个按钮会导致第一个按钮“弹出”。请运行程序。请注意，初始默认设置是吸附“开启”且像素网格为黑色。另请注意，吸附到网格和像素网格控件是分开的，因此，例如，您可以关闭像素但仍保持吸附到网格功能。

#### 7.4.1 编程更改

我们将从版本 2.0 开始，描述进行修订以创建 SnapDraw 3.0 的过程。第一步是向 CSnapDrawView 类添加两个成员变量。变量应为整数，我们使用的名称是 m_SnapGrid 和 m_PixGrid。我们预期，当 m_SnapGrid = 1 时，吸附过程将处于活动状态，而当 m_SnapGrid = 0 时，该过程将被关闭。同样，m_PixGrid = 2 对应黑色像素，m_PixGrid = 1 对应灰色像素，而当 m_PixGrid = 0 时，不会绘制任何像素。这些变量在构造函数 CSnapDrawView 中初始化，位置是在网格尺寸和蓝色笔初始化处。m_SnapGrid = 1 和 m_PixGrid = 2 的值为初始值。

我们还需要提供代码，根据 m_SnapGrid 和 m_PixGrid 的值来执行吸附和像素绘制过程的更改。对于吸附到网格过程，有两个位置需要调整。在视图类的 OnLButtonDown 和 OnRButtonDown 函数中，语句：

```
NearestGridPoint(&point);
```

应替换为：

```
if (m_SnapGrid == 1) {NearestGridPoint(&point);}
```

做出此更改后，仅在打开吸附到网格时才会调用 NearestGridPoint 函数。像素绘制过程在 CSnapDrawView 的 OnDraw 函数中进行。这里的简单语句：

```
pDC->SetPixel(xp,yp,0);
```

应替换为以下两条语句：

```
if (m_PixGrid == 2){pDC->SetPixel(xp,yp,RGB(0,0,0));}
if (m_PixGrid == 1){pDC->SetPixel(xp,yp,RGB(150,150,150));}
```

在这些新语句中，对 SetPixel 函数的调用使用 RGB 函数来设置像素颜色。RGB 值 0,0,0 对应黑色像素，RGB 值 150,150,150 对应灰色像素。请注意，有了这些 if 语句，如果 m_PixGrid = 0，则不会显示像素。

#### 7.4.2 创建单选按钮对话框

必须添加一个菜单项来激活显示单选按钮对话框的函数。我们在资源视图窗口的“菜单”下，双击 IDR_DrawingTYPE 将菜单栏带入编辑窗口。通过在编辑窗口的菜单栏“此处键入”框中输入文本来创建菜单项“Snap and Grid”。右键单击新的“Snap and Grid”项将显示弹出选项菜单，其中应选择“属性”。在生成的“属性”窗口中，可以进一步编辑标题，在“提示”行上输入适当文本，并将“弹出”行设置为 False，以免激活弹出菜单。另请注意，此菜单栏项的默认 ID 为 ID_SNAPANDGRID（如果 ID 尚未设置，请关闭“属性”窗口并重新打开）。离开“属性”窗口后，它应如图 7.13 所示。在菜单栏上，单击并拖动“Snap and Grid”菜单栏项到“窗口”项的左侧。您还需要一个与“Snap and Grid”关联的函数。右键单击它以显示选项菜单并选择“添加事件处理程序”。当“事件处理程序向导”出现时，请注意命令名称 ID_SNAPANDGRID 和默认函数处理程序名称 OnSnapandgrid。选择消息类型 COMMAND，并从类列表中选择 CSnapDrawView。单击“添加和编辑”按钮将在视图类中创建新的处理程序函数。我们将使用 OnSnapandgrid 函数来显示和管理单选按钮对话框窗口。

单选按钮对话框窗口是通过在资源视图窗口中右键单击“对话框”并从选项中选择“插入对话框”来开发的。新对话框出现在编辑窗口中，准备进行编辑。首先显示对话框的“属性”窗口，并

![](img/38091df2d0fa8b61e4b8117934be7c84_285_0.png)

图 7.13 “Snap and Grid”菜单项属性

将其标题行设置为“Set Snap and Grid”。关闭“属性”窗口，然后抓住“Set Snap and Grid”对话框窗口的一个角将其放大。将“确定”和“取消”按钮放置在底部角附近。单击工具箱窗口中的一个单选按钮，并将其拖放到对话框左侧。将另一个单选按钮拖放到同一区域，并将其放在第一个下方。现在单击工具箱窗口中的“组框”项，然后将鼠标移回对话框窗口，您可以单击并拖动框围住您的两个按钮。

“Set Snap and Grid”窗口现在应类似于图 7.14。这些将是“吸附按钮”。此时，右键单击组框并显示其“属性”窗口。在标题行上输入“Set Snap”，并将“组”行设置为 True。右键单击第一个单选按钮并打开其“属性”窗口。其标题行应设置为

![](img/38091df2d0fa8b61e4b8117934be7c84_286_0.png)

图 7.14 单选按钮的初始分组

为“Snap”。其 ID 框应设置为 IDC_SnapOn，以便在开发对话框时更容易识别此控件。关闭第一个按钮的“属性”窗口。然后，右键单击第二个单选按钮并获取其“属性”窗口。将其标题设置为“Snap Off”，ID 设置为 IDC_SnapOff。这完成了第一组按钮。您可以通过单击开发环境菜单栏上的“格式” > “测试对话框”来测试它。在测试窗口中单击“Snap On”和“Snap Off”按钮时，当一个打开时，另一个应该关闭。单击“确定”关闭测试窗口。

让我们继续处理第二组按钮。从工具箱窗口中单击并拖动三个单选按钮（当然一次一个）到您不断扩展的“Set Snap and Grid”对话框窗口。单击工具箱窗口中的组框图标，然后单击并绘制一个框围住您的三个新按钮。右键单击新组框以显示其“属性”窗口，并在其标题行上输入“Set Grid”，并务必将“组”行设置为 True。此时，单击“格式” > “测试对话框”并检查两组按钮。每组应相互独立，当单击一个按钮“开启”时，先前“开启”的按钮应变为“关闭”。如果在此点遇到困难，您可以单击以突出显示单选按钮或组框，然后按删除键将其移除。然后您可以重复上述过程，尽可能严格遵循说明。当您的按钮运行令人满意时，右


![](img/38091df2d0fa8b61e4b8117934be7c84_287_0.png)

#### 图 7.15 已完成的单选按钮对话框

单击每个新的单选按钮，打开其属性窗口以更改标题和 ID。顶部按钮的标题应为“黑色像素网格”，ID 为 IDC_BPGrid。第二个应标记为“灰色像素网格”，ID 为 IDC_GPGrid，第三个应为“网格关闭”，ID 为 IDC_GridOff。按喜好定位、排列按钮和组。最终布局如图 7.15 所示。

排列好所有内容后，右键单击整个“设置捕捉和网格”对话框，从选项窗口中选择“添加类”。您应该会看到类向导窗口，准备为您的对话框资源创建新类。我们在类名框中输入了 CSnapGridDialog，并在基类框中选择了 CDialog。请注意该类的默认对话框 ID 和文件名 SnapGridDialog.h 及 SnapGridDialog.cpp。单击“完成”按钮创建类。检查类视图窗口应可确认其存在。此时，必须为每个单选按钮添加一个函数。将“设置捕捉和网格”对话框窗口带回编辑窗口。右键单击第一个单选按钮（Snap On），从其属性窗口中选择“添加事件处理程序”。在事件处理程序向导中，在消息类型框中选择 BN_CLICKED，并接受默认函数名 OnBnClickedSnapOn，确保在类列表中选择了 CSnapGridDialog。单击“添加并编辑”按钮创建函数。继续为 IDC_SnapOff、IDC_BPGrid、IDC_GPGrid 和 IDC_GridOff 添加函数的过程。Grid Off 的事件处理程序窗口如图 7.16 所示作为示例。

![](img/38091df2d0fa8b61e4b8117934be7c84_288_0.png)

#### 图 7.16 为 Grid Off 按钮添加处理函数

我们还需要一个函数来初始化“设置捕捉和网格”对话框中的单选按钮。可以通过在类视图窗口中右键单击类 CSnapGridDialog 并选择“属性”来实现。在属性窗口中，单击工具栏上的“重写”按钮（位于右侧），然后向下滚动到 OnInitDialog。在 OnInitDialog 的右侧，单击并选择“添加”以创建一个 OnInitDialog 函数，该函数将在每次显示“设置捕捉和网格”对话框时执行。此函数将在显示对话框时用于适当地初始化单选按钮。此时，使用类视图检查 CSnapGridDialog 类。您应该能看到五个按钮的“BnClicked”成员函数和成员函数 OnInitDialog。我们还需要两个成员变量用于对话框操作。可以通过右键单击 CSnapGridDialog 并从选项窗口中选择“添加 > 添加变量”来添加它们。应添加整型变量 m_DialogPixGrid 和 m_DialogSnap，以作为视图类变量 m_PixGrid 和 m_SnapGrid 的对应项。

#### 7.4.3 为对话框准备代码

所有函数和变量均已就绪，我们可以开始添加程序代码。首先考虑函数 OnSnapandgrid，它将创建对话框对象、显示它，然后实现对话框的结果。表 7.5 显示了函数清单。第 05 行声明了类 CSnapGridDialog 的对象 DialogWindow。第 06 行和第 07 行随后初始化 m_DialogSnap 和 m_DialogPixGrid，以用于显示单选按钮。第 08 行调用 DoModal 函数，显示“设置捕捉和网格”的对话框窗口。单击“确定”按钮关闭对话框后，第 10 行和第 11 行设置 m_SnapGrid 和 m_PixGrid 的结束值。第 13 行和第 14 行随后更新文档窗口。

当在表 7.5 的第 08 行中调用 DoModal 函数时，类 CSnapGridDialog 的 OnInitDialog 函数会自动执行以初始化对话框窗口。我们用于 OnInitDialog 的函数如表 7.6 所示，其中添加的代码由第 06–10 行的五个 if 语句组成。在这里，您可以看到变量 m_DialogSnap 和 m_DialogPixGrid 正在用于设置单选按钮。在每种情况下，函数 CheckDlgButton

| 行号 | 代码 |
|---|---|
| 01 | /* This is the Listing of OnSnapandgrid */ |
| 02 | void CSnapDrawView::OnSnapandgrid() |
| 03 | { |
| 04 | // TODO: Add your command handler code here |
| 05 | CSnapGridDialog DialogWindow; |
| 06 | DialogWindow.m_DialogSnap = m_SnapGrid; |
| 07 | DialogWindow.m_DialogPixGrid = m_PixGrid; |
| 08 | if (DialogWindow.DoModal() == IDOK) |
| 09 | { |
| 10 | m_SnapGrid = DialogWindow.m_DialogSnap; |
| 11 | m_PixGrid = DialogWindow.m_DialogPixGrid; |
| 12 | } |
| 13 | CSnapDrawDoc* pDoc = GetDocument(); |
| 14 | pDoc->UpdateAllViews(NULL); |
| 15 | } |

#### 表 7.6 SnapGridDialog.cpp (Ver. 3.0) 中的 OnInitDialog 清单

```
01 /* This is the listing of OnInitDialog */
02 BOOL CSnapGridDialog::OnInitDialog()
03 {
04 CDialog::OnInitDialog();
05 // TODO: Add extra initialization here
06 if (m_DialogSnap == 1) {CheckDlgButton (IDC_SnapOn,1);}
07 if (m_DialogSnap == 0) {CheckDlgButton (IDC_SnapOff,1);}
08 if (m_DialogPixGrid == 2) {CheckDlgButton (IDC_BPGrid,1);}
09 if (m_DialogPixGrid == 1) {CheckDlgButton (IDC_BPGrid,1);}
10 if (m_DialogPixGrid == 0) {CheckDlgButton (IDC_GridOff,1);}
11 return TRUE; // return TRUE unless you set the focus to a control
12 // EXCEPTION: OCX Property Pages should return FALSE
13 }
```

当 if 语句满足时执行。按钮 ID 定义特定的按钮，参数“1”表示按钮应为“开”。请记住，我们已初始化 m_SnapGrid = 1 和 m_PixGrid = 2，因此第一次执行时，第 06 行和第 08 行将设置对话框中的相应单选按钮。第一次通过后，根据表 7.5 的第 06 行和第 07 行，上次使用该框的值将传回 OnInitDialog。然后对话框将使用重置的按钮重新激活。

编程过程的最后一步是定义单击每个单选控件按钮时发生的操作。这些是我们在 CSnapGridDialog 类中建立的 BN_CLICKED 消息函数。代码非常简单，每个函数将其中一个变量更改为与单击的按钮相适应的值。OnBnClickedSnapOff 函数如表 7.7 所示作为示例。此处添加的唯一代码行是第 05 行，显示 m_DialogSnap = 0。同样，OnBnClickedSnapOn 函数设置 m_DialogSnap = 1，而 OnBnClickedBPGrid 函数导致 m_DialogPixGrid = 2，等等。

编译前，请务必在 SnapDrawView.cpp 文件中插入针对文件 SnapGridDialog.h 的包含语句。这是使对话框类和函数对视图类可用所必需的。

#### 表 7.7 SnapGridDialog.cpp (Ver. 3.0) 中的 OnBnClickedSnapOff 清单

```
/* This is the listing of OnBnClickedSnapOff */
void CSnapGridDialog::OnBnClickedSnapOff()
{
// TODO: Add your control notification handler code here
m_DialogSnap = 0;
}
```

图 7.17 显示了 SnapDraw 程序，其中四个打开的文档以平铺排列（通过选择“窗口 > 平铺”获得）。活动窗口 Drawing1 具有粗像素网格，并显示了一个关闭吸附到网格的简单图形。1Square.snp 文档的网格设置为黑色像素。文档 2Square.snp 显示灰色像素，而文档 3Square.snp 显示像素网格已关闭。

![](img/38091df2d0fa8b61e4b8117934be7c84_291_0.png)

#### 图 7.17 具有各异捕捉和网格设置的平铺窗口

### 7.5 多文档滚动 (版本 4.0)

我们现在继续开发 SnapDraw 4.0 版本，该版本包括在程序窗口中滚动每个文档窗口的功能，以及以横向方向全尺寸打印标准页面的功能。新修订版位于文件夹 Chap74_SnapDraw 中。在生成和执行它时，请注意每个窗口中的滚动条，它们允许您滚动文档的像素网格。此外，当您选择横向方向并打印文档时，您将看到其适当大小。单击“文件 > 打印预览”，您将看到完整的横向页面。此版本的 SnapDraw 基于我们在第 5.7 节中讨论的程序 SimpleDrawPrint 之前引入的 MM_LOENGLISH 映射模式。

将 SnapDraw 3.0 修订为 SnapDraw 4.0 需要进行一些代码更改，以将 CSnapDrawView 的基类从原始默认的 CView 更改为滚动类 CScrollView。在第 5.7 节中，在设置 SimpleDrawPrint 程序时，我们在 MFC 应用程序项目的初始设置中更改了基类为 CScrollView。在那里，我们使用生成的类窗口选择 CScrollView 作为基类。此时，我们正在处理一个已建立的程序，希望在不重建整个项目的情况下更改基类。为了以最小的努力完成此操作，我们从头文件 SnapDrawView.h 顶部附近开始，该声明将类 CSnapDrawView 声明为从 CView 派生。声明的此初始语句应从：

```
class CSnapDrawView : public CView
```

更改为：

```
class CSnapDrawView : public CScrollView
```

此外，文件 SnapDrawView.cpp 顶部（“include”语句之后）的两行也需要更改以反映新的基类。这两行应编辑为：

```
IMPLEMENT_DYNCREATE(CSnapDrawView, CScrollView)
BEGIN_MESSAGE_MAP(CSnapDrawView, CScrollView)
```




![](img/38091df2d0fa8b61e4b8117934be7c84_293_0.png)

图 7.18 添加 OnInitialUpdate 函数

现在，为了提供初始化滚动的代码，视图类中需要一个 OnInitialUpdate 函数。此函数在第 5.7 节中已为我们自动提供，但在这里我们必须将其专门添加为“重写”。为此，进入类视图窗口，右键单击 CSnapDrawView，然后选择属性。在属性窗口中，如图 7.18 所示，单击工具栏（右侧）上的重写按钮，然后向下滚动重写可能性列表，直到找到 OnInitialUpdate。此时，单击其右侧并选择 <Add> OnInitialUpdate 以添加该函数。关闭窗口，注意 OnInitialUpdate 现在显示为 CSnapDrawView 的成员函数。

有了 OnInitialUpdate 函数后，此修订的最终步骤如下（遵循第 5.7 节中为 SimpleDrawPrint 描述的模式）：

- 1. 代码按表 5.28 所示添加到 OnInitialUpdate 中，以准备横向页面上的像素范围。我们还调用 SetScrollSizes 来选择 MM_LOENGLISH 映射模式并指定所需的滚动大小。
- 2. CPoint 对象 m_UpperLeft 和 m_LowerRight 被添加为类 CSnapDrawView 的成员变量。但是，它们在 CSnapDrawView 构造函数中的默认初始化可以删除（只需将其注释掉），因为它们在 OnInitialUpdate 函数中被设置。
- 3. OnDraw 函数已修改以对应第 5.7 节中的表 5.29。但是，必须包含可变网格大小以替代固定网格。NearestGridPoint 函数必须同样修改，以调整吸附到网格过程中网格的范围。
- 4. 如表 5.30 所示，OnLButtonDown 和 OnRButtonDown 鼠标处理程序函数需要编辑。必须插入函数 OnPrepareDC(&aDC) 和 aDC.DPtoLP(&xpoint)，以便从像素（设备单位）中的光标位置转换为 MM_LOENGLISH（逻辑单位）。
- 5. 最后，m_XLimit 和 m_YLimit 成员变量不再在 OnDraw 中使用。为了保持代码整洁，可以从文件 SnapDrawView.h 中的 CSnapDrawView 声明中删除它们，并从 OnSize 函数中删除它们。

### 7.6 以文本格式写入输出文件（版本 5.0）

本节将结束我们对 SnapDraw 程序的开发。我们将包含的最后一个功能提供了一种更改 SnapDraw 输出文件格式的便捷方法。对于文件输出，我们继续使用文档类的 Serialize 函数（如第 5.6 节中介绍的）及其存档运算符。这些设施非常方便地允许直接访问 Windows 文件系统。您将在文件夹 Chap7_SnapDraw 中找到 SnapDraw 版本 5.0，当然，您可以轻松地构建和执行它。您将看到，版本 5.0 在菜单栏上有一个新的“文件格式”条目。在其下拉菜单中，您可以从默认、文本或展开文本格式中进行选择。

“默认”格式是存档过程提供的普通二进制文件格式。它已在第 5.6 节的原始 SimpleDrawSnap 和本章之前的 SnapDraw 程序中使用。“文本”格式使用存档过程以非常简单的文本格式存储程序数据，在文件的每一行上输入一个数字。然后可以直接使用 Microsoft 的记事本或 Excel 程序查看此文本文件。“展开文本”格式通过在文件的每一行上输入四个数字来记录绘图数据。首先输入绘制线条上第一个点（FPoint）的 x 和 y 坐标，然后输入绘制线条上最后一个点（LPoint）的 x 和 y 坐标。之间使用“Tab”分隔。当 Notepad 或 Excel 读取展开文本文件时，点坐标会方便地分布在一行文本中。在 Excel 中，每个条目占据自己的单元格。

#### 7.6.1 在菜单栏上安装“文件格式”项目

从 SnapDraw 版本 4 开始，创建文本文件功能的第一步是在文档类中插入一个成员变量以标识当前文件格式。我们使用了整型变量 m_FileForm。它是通过在类视图窗口中右键单击类 CSnapDrawDoc，然后选择添加 > 添加变量来添加的。我们还在 CSnapDrawDoc 的 OnNewDocument 函数中提供了 m_FileForm = 0 的初始化。我们将让 m_FileForm 的这个零值对应于默认文件结构。

我们现在转到资源视图窗口，并单击“菜单”下的 IDR_DrawingTYPE 以将菜单栏带入编辑窗口。我们在“在此键入”位置输入了 File For&mat 以创建“m”快捷键。然后，在下拉“在此键入”中，我们输入了 &Default，后跟 &Text 和 &Spread Text。我们还将“文件格式”项目拖到菜单栏下方，将其安装在“文件”旁边。此时，我们通过右键单击菜单项然后选择 **添加事件处理程序** 为每个下拉菜单项添加函数处理程序。在此，我们要求事件处理程序向导将函数放置在文档类中（这很方便，因为 Serialize 位于此处）。请确保在类列表框中突出显示 CSnapDrawDoc，并且还突出显示消息类型 COMMAND。要添加的第一个函数处理程序是 OnFileformatDefault。返回到编辑窗口，我们对消息类型 UPDATE_COMMAND_UI 重复此过程，这会添加另一个处理程序函数 OnUpdateFileformatDefault。此过程应继续，直到 OnFileformatText、OnUpdateFileformatText、OnFileformatSpreadtext 和 OnUpdateFileformatSpreadtext 全部作为成员函数添加到文档类 CSnapDrawDoc 中。

#### 7.6.2 添加代码

所有处理程序函数都已就位，需要一些代码来适当设置 m_FileForm 并保持下拉菜单项上的复选标记有序。例如，表 7.8 显示了 OnFileformatText 的处理程序函数，其中包含设置 m_FileForm = 1 值的单行添加代码。表 7.9 显示了更新命令 OnUpdateFileformatText 的处理程序函数。如果 m_FileForm = 1，这将打开下拉菜单项文本上的复选标记。

在创建版本 5.0 时添加的关键代码包含实际将输出写入文件的程序行，以及同样重要的、从先前写入的文件读取数据回来的代码行。所有这些代码都出现在 Serialize 函数中，该函数分为两部分。第一部分处理写入文件，第二部分处理从文件读取。原则上，总体方法如第 5.6 节中所述。FPoint 和 LPoint 数据被写入文件以保存文档，当文件被读回时，文档数据会被恢复。在我们的多格式安排中，写入文件时，它会用当前的 m_FileForm 值进行标记。读回文件时，m_FileForm 是首先读取的内容。这标识了文件格式并

#### 表 7.8 SnapDrawDoc.cpp (Ver. 5.0) 中 OnFormatText 的清单

```
01 /* This is the listing of OnFormatText */
02 void CSnapDrawDoc::OnFormatText()
03 {
04 // TODO: Add your command handler code here
05 m_FileForm = 1;
06 }
```

#### 表 7.9 SnapDrawDoc.cpp (Ver. 5.0) 中 OnUpdateFileFormatText 的清单

```
01 /* This is the listing of OnUpdateFileFormatText */
02 void CSnapDrawDoc::OnUpdateFileFormatText(CCmdUI *pCmdUI)
03 {
04 // TODO: Add your command update UI handler code here
05 pCmdUI->SetCheck(m_FileForm == 1);
06 }
```

这允许应用相应的读取策略。写入 m_FileForm 的代码位于 Serialize 函数的“存储”部分顶部，如下所示：

```
CString buffer;
buffer.Format(L"%10d\r\n",m_FileForm);
ar.WriteString(buffer);
```

这将 CString 对象 buffer 格式化为 m_FileForm 的十进制整数，后跟生成新行的“\r\n”控制序列。上述最后一语句中的存档函数 WriteString 将 buffer 插入文件。同样，在 Serialize 的“读取”部分顶部，使用以下代码读取 m_FileForm 的值：

```
CString buffer;
ar.ReadString(buffer);
m_FileForm = _wtoi(buffer);
```





这里，归档函数 ReadString 将文件中的第一个项读取为 CString 缓冲区，函数 _wtoi（“宽”转整数）将 m_FileForm 的值设置为缓冲区中文本指定的值。

当 m_FileForm = 0 时，Serialize 中的默认文件操作如第 5.6 节所示。当 m_FileForm = 1 时，输出使用上述格式与 WriteString 归档函数以单列形式输出。存储和读取代码中最复杂的是 m_FileForm = 2 的情况，如表 7.10 和 7.11 所示。表 7.10 中的存储代码片段在第 02 行所示的 if 语句条件满足时执行。这里，NumLines 由第 06 行的 WriteString 函数写入，后跟缓冲区中提供的新行。然后，第 07–15 行的 for 循环为每条绘制的线创建输出。每条线上第一个点和最后一个点的坐标在第 09–12 行明确标识为四个输出。第 13 行将它们格式化为缓冲区中的整数，每个整数后使用“制表符”字符，并跟随“\r\n”以换行。第 14 行随后使用 WriteString 将缓冲区写入文件。

#### 表 7.10 SnapDrawDoc.cpp (Ver. 5.0) 中 Serialize 函数的一部分

```
01 /* An excerpt from the "storing" portion of Serialize in CSnapDrawDoc.cpp*/
02 if (m_FileForm == 2)
03 {
04 int Out1, Out2, Out3, Out4;
05 buffer.Format("L%10d\t",NumLines);
06 ar.WriteString(buffer);
07 for (int i = 0; i<NumLines; i++)
08 {
09 Out1=FPoint[i].x;
10 Out2=FPoint[i].y;
11 Out3=LPoint[i].x;
12 Out4=LPoint[i].y;
13 buffer.Format("L%10d\t%10d\t%10d\t%10d\t\r\n",Out1,Out2,Out3,Out4);
14 ar.WriteString(buffer);
15 }
16 }
```

表 7.11 显示了 Serialize 函数中处理 m_FileForm = 2 情况下读取文件的部分。读取文件的第一行并识别出 m_FileForm = 2 后，代码继续于

#### 表 7.11 SnapDrawDoc.cpp (Ver. 5.0) 中 Serialize 函数的附加代码

```
/* An excerpt from the "reading" portion of Serialize in CSnapDrawDoc.cpp*/
if (m_FileForm == 2)
{
    ar.ReadString(buffer);
    NumLines = _wtoi(buffer);
    for (int i = 0; i<NumLines; i++)
    {
    ar.ReadString(buffer);
    int spot = buffer.Find('\t');
    FPoint[i].x = _wtoi(buffer.Left(spot));
    buffer.Delete(0,spot+1);
    spot = buffer.Find('\t');
    FPoint[i].y = _wtoi(buffer.Left(spot));
    buffer.Delete(0,spot+1);
    spot = buffer.Find('\t');
    LPoint[i].x = _wtoi(buffer.Left(spot));
    buffer.Delete(0,spot+1);
    LPoint[i].y = _wtoi(buffer);
    }
    FPoint[NumLines]=LPoint[NumLines-1];
}
```

第 04 行和第 05 行通过使用 ReadString 函数读取文件中的下一行，并使用 _wtoi 获取整数值 NumLines。然后，第 06–19 行的 for 循环执行以读取每条绘制线的数据。每次在第 08 行使用 ReadString 函数后，必须对文件中的行进行解析。这是通过在第 09 行使用 CString“Find”函数来定位制表符分隔符来完成的。在第 10 行，CString Left 函数与 _wtoi 一起用于获取第一个点的 x 坐标。在此过程中，Find 函数识别制表符的位置，Left 函数恢复文件行中直到该位置的文本。之后，第 11 行删除从位置 0 开始直到包括制表符字符的所有内容。现在，第 12 行和第 13 行可以恢复第一个点的 y 坐标，第 14 行的 Delete 继续在文件数据中向前移动。最后，在第 18 行，缓冲区中的所有内容都已被修剪，只剩下最后一个点的 y 坐标，可以再次使用 _wtoi 函数将其转换。图中每条绘制的线都通过从第 06 行开始的 for 循环重复读入文档。之后，第 20 行用于为更新显示后可能绘制的下一行上的第一个点设置初始值。

![](img/38091df2d0fa8b61e4b8117934be7c84_300_0.png)

图 7.19 使用 Excel 查看“Spread Text”格式

在测试 SnapDraw 5.0 程序时，请务必绘制一个图形，然后以每种文件格式保存它。使用 Notepad 或 Excel 检查生成的文件。在图 7.19 中，我们使用 Excel 显示了 SnapDraw 5.0 在窗口左上角附近绘制的简单矩形的输出数据。请注意，文件第一行中的标识符 2 表示 Spread Text 格式。下一行显示 4，因为正方形有四条线。其余行显示正方形各线的 FPoint 和 LPoint 值。请注意，出现的所有 y 坐标数字均为负数，因为在 MM_LOENGLISH 映射模式下，任何正 y 值都会超出屏幕范围。

### 7.7 练习

- 1. 项目 SnapDraw Version 0.0 位于文件夹 Chap7\SnapDraw 中，是在第 5.5 节中最初介绍的项目 SimpleDrawSnap 的重构。在 Visual C++ 中启动一个新项目，创建您自己的 SimpleDrawSnap 多文档版本。为这个新项目指定一个自定义名称，指定您自己的文件扩展名，并定义您自己的自定义图标来表示程序及其文档文件。在开发这个新项目时，您需要创建视图类和文档类的成员变量和函数，包括消息和事件处理程序。但是，您可以根据需要从原始 SimpleDrawSnap 程序（位于 Chap5\SimpleDrawSnap）中剪切和粘贴代码。

- 2. 在 SnapDraw Version 2.0 (Chap7\SnapDraw) 中，OnSize 函数在第 7.3.5 节中被介绍和讨论。修改 SnapDraw 2.0 以利用 OnSize 函数信息和 OnDraw 函数，在程序窗口内部维护一个红色边框。该边框应由四条直线组成，使用红色笔在窗口内部绘制，每条线距离窗口边缘十像素。每当窗口被刷新或调整大小时，红色边框应重新绘制——同样距离窗口边缘十像素。

- 3. 修改 SnapDraw Version 3.0 (Chap7\SnapDraw)，以使用对话框窗口添加颜色选择功能。当单击菜单栏上名为“线条颜色”的菜单项时，应显示该对话框窗口，该菜单项应位于菜单栏的“视图”和“网格大小”之间。对话框窗口应包含六个单选按钮，并为用户提供六种线条颜色选择（红色、绿色、蓝色、黄色、青色和品红）。用户选择线条颜色并关闭对话框后，应更新图形，以新颜色显示所有线条。

- 4. 修改 SnapDraw Version 3.0 (Chap7\SnapDraw)，以添加弧绘制功能。使用一个标记为“绘图模式”的下拉菜单栏项，其中包含“线条”或“弧线”作为绘图模式选项。您可以使用自己模仿第 5.5 节中介绍的 DrawCirc 的弧绘制函数，或使用适当的 MFC 函数。绘制弧的一种便捷方法是：右键单击定义弧中心，然后左键单击定义弧的半径和起始点，最后再次左键单击定义弧的角度扫描。当然，您的弧应具有完整的窗口功能，以便窗口大小调整（最小化或最大化）时仍能重新显示您的弧和线条。您还应能够将包含弧和线条的图形存储在文件中，并在需要时检索它。此外，您应能够从任何象限开始绘制弧（数学函数“atan2”对此很有用）。在开发此弧绘制过程中，您可能希望禁用吸附到网格操作。但完成后重新启用它。

- 5. 我们现在已经介绍了创建业余 CAD 软件包所需的许多概念。使用 SnapDraw 的 Version 3.0（像素坐标）或 Version 5.0（LoEnglish 坐标）形式，创建一个可以绘制线条、圆、矩形和弧的二维绘图程序。用户应能够更改颜色、保存文件等。每种绘图模式中的橡皮筋效果将是一项可选挑战。还考虑以所需颜色绘制单个线条、弧等，并维护和保存这些颜色以供重新显示。





## 类、对象与动画

在前面的章节中，我们已描述了编写 Windows 程序的基本策略，包括作为 Windows 编程一部分的众多 MFC 工具。当然，类和对象在此过程中起着主要作用，我们已将文档/视图类和其他标准 MFC 类作为程序不可或缺的一部分。此时，是时候考虑在 Windows 环境中创建和使用我们自己的类，并制定将类集成到有用程序中的策略了。

我们将首先开发自己的“点”类，用于非常基本的图形操作。然后，我们将该类添加到 MFC 应用程序中，并用于简单计算和图形显示。基于这个初始类，我们将方法扩展到二维形状类，以便方便地创建、移动和显示 2D 形状。然后，进一步发展“形状”类的概念，为圆形和矩形形状创建特定类。我们在动画程序中应用这些想法来演示其用法。一个行星模拟显示行星围绕太阳运行，月球围绕地球运行。一个机器人动画包括一个在运动周期中似乎张开和闭合的下颚。到本章结束时，你应该很好地理解在 Windows 环境中创建和使用自己的类的过程。你还将拥有一个用于显示和动画化二维对象的有用类和函数的小型库。

### 8.1 向 MFC 应用程序添加类

我们使用自定义类的第一个示例程序介绍了一个名为 C2DPoints 的二维点类。类声明如表 8.1 所示。类结构非常简单，成员变量 m_x 和 m_y 在第 04 行声明为双精度变量，第 06 行显示一个空构造函数。m_x 和 m_y 变量被设为双精度，因为 C2DPoints 类旨在用于后续图形操作，其中该精度水平很重要。空构造函数将有助于将类 C2DPoints 的点对象用作其他类的成员变量。在第 07 行，定义了成员函数 Adjust2DPoint 以设置 m_x 和 m_y 的值。第 08 行的函数 Show2DPoint 用作显示函数，用于显示 C2DPoints 对象对应于坐标 m_x 和 m_y 的像素。请注意，设备上下文指针被传递给 Show2DPoint，并用于 SetPixel 以访问适当的显示。

我们现在希望将 C2DPoints 类引入 MFC 应用程序。为了描述该过程，我们首先创建一个名为 TwoDPoints 的新单文档 MFC 应用程序项目。该应用程序具有 MFC 标准样式和本机 Windows 视觉样式，以及默认项目设置。创建项目后，可以通过单击 Project > Add New Item 创建一个包含类 C2DPoints 的文件。该文件应为 Visual C++ 头文件，使用建议的文件名 TwoDPointsClass.h。将文件添加到项目后，可以将表 8.1 中的代码键入其中，或通过复制粘贴操作添加。无论哪种情况，只要代码在文件中，你就可以查看类视图窗口，类 C2DPoints 应该与更熟悉的视图类、文档类等一起出现。图 8.1 显示了此时的类视图窗口，其中类 C2DPoints 已展开，以便显示其成员函数和变量。

表 8.1 二维点类的清单

```
01 /* Listing of the file TwoDPointsClass.h */
02 class C2DPoints
03 {
04     double m_x, m_y;
05     public:
06     C2DPoints( ) { }
07     void Adjust2DPoint(double x, double y) { m_x = x; m_y = y; }
08     void Show2DPoint(CDC* pDC) { pDC->SetPixel(int(m_x),int(m_y),0); }
09 };
```

图 8.1 类视图中看到的类 C2DPoints

有了这个新类，添加代码来创建文件夹 Chap81_TwoDPoints 中包含的示例项目 TwoDPoints 就相对容易了。将 C2DPoints 类的对象添加到项目中的一个重要步骤是，确保类头文件 TwoDPointsClass.h 出现在文档头文件 TwoDPointsDoc.h 的“include”语句中。如果你在类视图中右键单击文档类，并从选项菜单中选择 Add > Add Variable 来向文档类添加成员变量，则会自动完成此操作。然后，当将类 C2DPoints 作为新成员变量的“变量类型”输入时，添加成员变量向导会将 TwoDPointsClass.h 文件的 include 语句插入到文件 TwoDPointsDoc.h 中。它还将声明对象的代码插入到同一文件中类 CTwoDPointsDoc 的声明中。但是请注意，手动添加（即不使用添加成员变量向导）所有 C2DPoints 对象作为 CTwoDPointsDoc 的成员变量，也需要手动插入 include 语句。由于 C2DPoints 类中包含空构造函数，C2DPoints 对象可以直接作为文档类的成员变量使用简单的声明来声明。

MFC 添加成员变量向导通常会在文档类构造函数的顶部插入成员变量的默认初始化——在此例中，是插入到文件 TwoDPointsDoc.cpp 的函数 CTwoDPointsDoc 中。在本章的示例中，我们将覆盖文档类中的任何默认初始化，并直接在 OnNewDocument 函数中执行适当的初始化。然后，当程序通过 File > New 命令生成新文档时，这些初始化将应用。

此时，让我们打开文件夹 Chap8\1_TwoDPoints 并将准备好的示例 TwoPoints 带入开发环境。使用类视图，你可以看到 C2DPoints 类的文档类成员变量 Point1。C2DPoints 类的数组 PointArray[500] 是另一个文档类成员变量（请记住，数组大小是手动插入到声明中的）。整数变量 NumRandPoints 也已声明。总体而言，程序 TwoPoints 并不复杂。类文件 TwoDPointsClass.h 已添加到项目中。但是，除此之外，代码仅插入到文档类的 OnNewDocument 函数和视图类的 OnDraw 函数中。视图类没有成员变量。表 8.2 显示了 OnNewDocument 函数。在表 8.2 中，第 07 行在坐标 (100,100) 处初始化 Point1。然后，第 08–14 行随机生成 500 个点，x 值范围为 200 到 300，y 值范围为 50 到 150。第 11 行和第 12 行使用 rand() 函数，每行“+”号后面的符号产生 0 到 100 之间均匀分布的随机数。

当此程序运行时，OnNewDocument 函数执行以设置所有点坐标，然后 OnDraw 函数显示它们。OnDraw 函数如表 8.3 所示。

表 8.2 来自 TwoDPointsDoc.cpp 的 OnNewDocument 清单

```
01 /* This is the listing of OnNewDocument */
02 BOOL CTwoDPointsDoc::OnNewDocument()
03 {
04   if (!CDocument::OnNewDocument()) return FALSE;
05   // TODO: add reinitialization code here
06   // (SDI documents will reuse this document)
07   Point1.Adjust2DPoint(100,100);
08   NumRandPts = 500;
09   for (int i = 0; i < NumRandPts; i++)
10   {
11     int RandX = 200 + rand()%100;
12     int RandY = 50 + rand()%100;
13     PointArray[i].Adjust2DPoint(RandX,RandY);
14   }
15   return TRUE;
16 }
```

表 8.3 来自 TwoDPointsView.cpp 的 OnDraw 清单

```
01 /* This is the listing of OnDraw */
02 void CTwoDPointsView::OnDraw(CDC* pDC)
03 {
04   CTwoDPointsDoc* pDoc = GetDocument();
05   ASSERT_VALID(pDoc); if(!pDoc)return;
06   // TODO: add draw code for native data here
07   pDoc->Point1.Show2DPoint(pDC);
08   for (int i = 0; i < pDoc->NumRandPts; i++)
09   {
10   pDoc->PointArray[i].Show2DPoint(pDC);
11   }
12 }
```





OnDraw 中的第 07 行使用文档指针访问 Point1，然后使用 Show2DPoint 在 (100,100) 处显示它。然后，第 08–11 行的 for 循环遍历 PointArray 中所有随机生成的点，并使用 Show2DPoint 显示每个点。执行后 TwoDPoints 的窗口如图 8.2 所示，其中 (100,100) 处 Point1 的单个像素清晰可见，PointArray 中的 500 个点似乎形成一个正方形。该程序不包含用户交互功能，但单击工具栏上的“新建文档”按钮将重新执行 OnNewDocument 然后执行 OnDraw，以生成并显示另外 500 个随机点（仍在同一个正方形内）。

### 8.2 二维图形类

在本节中，我们将继续开发用于二维图形演示和基本动画的类。此处开发的类将用于显示和操作二维图形。该类名为 C2DShapes，它使用上面第 8.1 节中描述的 C2DPoints 类的对象。我们将通过考虑 C2DShapes 类的成员变量来开始讨论该类：

```
int m_NumPnts
C2DPoints m_PointArray[25]
double m_xBP, m_yBP
```

在此类成员变量列表中，整型变量 m_NumPnts 定义二维图形对象所包含的点数。m_PointArray 中指定的点数组旨在相对于局部坐标系描述二维图形。我们特别使用第 8.1 节中的 C2DPoints 类来为点提供双精度坐标值和一个简单的显示函数。成员变量 m_xBP 和 m_yBP 通过指定用于描述图形的局部坐标系原点的全局坐标，来定义图形在全局坐标系中的位置。图 8.3 说明了这种情况。它显示了屏幕的全局坐标系 (x_G, y_G) 以及定义二维图形顶点的点所在的局部坐标系 (x_L, y_L)。

![](img/38091df2d0fa8b61e4b8117934be7c84_308_0.png)

图 8.2 TwoDPoints 的执行

![](img/38091df2d0fa8b61e4b8117934be7c84_309_0.png)

图 8.3 图形定义的坐标系

### C2DShapes 类的成员函数如下：

- C2DShapes()
- Adjust2DShape (int numpts, CPoint* PtPointArray)
- Show2DShapes(CDC* pDC)
- Show2DShape(CDC* pDC)
- Fill2DShape(CDC* pDC)
- Move (double Mvx, double Mvy)
- DMove (double DMvx, double DMvy)
- LRotate(double Theta)
- GRotate(double Theta, double xRotate, double yRotate)

如成员函数列表所示，该类包含一个空构造函数以及用于定义类成员变量的 Adjust2DShape 函数。还包含允许 C2DShapes 类对象显示、移动和旋转的其他函数。我们将讨论表 8.4 中所示的几个函数，并附带详细代码。所有函数的代码详情可以在示例程序文件夹 Chap82_TwoDShapes 中找到，其中文件 TwoDShapesClass.h 包含完整的类声明和函数定义。此文件的添加方式与在第 8.1 节中将 TwoDPoints.Class.h 添加到 TwoDPoints 项目的方式相同。将类声明和函数定义都放在头文件中的优势是，只需将单个文件添加到项目中即可使类可用。请注意，我们还在同一头文件中包含了 C2DPoints 类，与 C2DShapes 类一起。

表 8.4 中所示的 Adjust2DShape 函数用于定义 C2DShapes 类的成员变量。它接收图形中的点数以及描述图形的点数组指针作为参数。函数的第 03 行设置 m_NumPnts 成员变量，第 04 行和第 05 行将图形基点的初始位置设置为全局坐标系的原点。然后，第 06–10 行的 for 循环为 m_PointArray 中的成员变量赋值（请回顾，这些是具有双精度坐标值的 C2DPoints 对象）。请注意，第 08 行和第 09 行使用作为输入参数接收的指针来寻址输入图形的坐标。

表 8.4 中还显示了 Move 函数，用于定位二维图形对象。该函数非常简单。它在第 01 行接收两个坐标值作为输入参数。在第 03 行和第 04 行中，它使用这些值来设置对象的基点成员变量，从而移动其在图 8.3 所示全局坐标系中的位置。可以通过这些基点移动来实现二维对象的动画运动，就像我们在第 5.4 节的 SimpleAnimate 项目中使用“NoseTip”信息一样。DMove 函数未在表 8.4 中显示，但其操作类似，用于对基点坐标进行增量更改。

C2DShapes 类中提供了三个用于显示其二维图形对象的函数。函数 Show2DPoints 显示构成对象的各个点，函数 Show2DShape 通过使用线条连接点来绘制图形，并

### 表 8.4 C2DShapes 类中选取的函数

| 行号 | 代码 |
|------|------|
| 01 | void C2DShapes::Adjust2DShape (int numpts, CPoint* PtPointArray) |
| 02 | { |
| 03 |     m_NumPnts = numpts; |
| 04 |     m_xBP = 0; |
| 05 |     m_yBP = 0; |
| 06 |     for (int i=0; i<m_NumPnts; i++) |
| 07 |     { |
| 08 |         m_PointArray[i].m_x = (PtPointArray+i)->x; |
| 09 |         m_PointArray[i].m_y = (PtPointArray+i)->y; |
| 10 |     } |
| 11 | } |
| 01 | void C2DShapes::Move (double Mvx, double Mvy) |
| 02 | { |
| 03 |     m_xBP = Mvx; |
| 04 |     m_yBP = Mvy; |
| 05 | } |
| 01 | void C2DShapes::Show2DShape(CDC* pDC) |
| 02 | { |
| 03 |     pDC->MoveTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP + |
| 04 |         m_PointArray[0].m_y)); |
| 05 |     for (int i = 1; i < m_NumPnts; i++) |
| 06 |     { |
| 07 |         pDC->LineTo(int(m_xBP + m_PointArray[i].m_x), int(m_yBP + |
| 08 |             m_PointArray[i].m_y)); |
| 09 |     } |
| 10 |     pDC->LineTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP + |
| 11 |         m_PointArray[0].m_y)); |
| 12 | } |
| 01 | void C2DShapes::LRotate(double Theta) |
| 02 | { |
| 03 |     Theta=Theta/57.296; |
| 04 |     double SinTheta = sin(Theta);     double CosTheta = cos(Theta); |
| 05 |     for (int i=0; i<m_NumPnts; i++) |
| 06 |     { |
| 07 |         double savx = m_PointArray[i].m_x; |
| 08 |         double savy = m_PointArray[i].m_y; |
| 09 |         m_PointArray[i].m_x = savx * CosTheta - savy * SinTheta; |
| 10 |         m_PointArray[i].m_y = savx * SinTheta + savy * CosTheta; |
| 11 |     } |
| 12 | } |

函数 Fill2DShape 绘制对象并填充其内部。Show2DShape 在表 8.4 中作为示例出现。在那里，你可以在第 01 行看到，其唯一的输入参数是一个设备上下文指针，用于告诉 Show2DShape 在哪里绘制。然后，它通过使用 m_PointArray 来定义图形，并使用其基点成员变量来定位对象，从而绘制指定的二维对象。具体来说，第 03 行和第 04 行执行 MoveTo 操作以到达对象的第一个点。请注意，在此过程中，基点坐标 m_xBP 和 m_yBP 与 m_PointArray 中的坐标相加。然后，第 05–09 行的 for 循环为图形绘制线条，第 10 行和第 11 行绘制最后一条线，将其连接回第一个点以关闭多边形。

旋转所需的三角运算包含在 LRotate 和 GRotate 函数中。表 8.4 中显示了 LRotate 的代码，它执行二维对象围绕其坐标原点（即基点）的局部旋转，其中输入参数 Theta 是所需的旋转角度（以度为单位）。GRotate 函数也旋转二维对象，但它是在全局坐标系中围绕指定点执行全局旋转。图 8.4 显示了对象上特定感兴趣点的局部旋转和全局旋转之间的区别。显示为 ThetaL 的角度指的是感兴趣点在其局部坐标系内的局部旋转。显示为 ThetaG 的角度指的是感兴趣点的全局旋转，而坐标位置 xRotate, yRotate 定义了全局旋转的旋转点。

现在让我们来看看表 8.4 中所示 LRotate 函数的三角运算基础。图 8.5 在一组传统的 (X,Y) 坐标（Y 轴向上为正）中描述了这种情况。图 8.5a 显示位于 (x,y) 的点通过角度 θ 旋转到其新的坐标位置 (x',y')。我们可以通过分别考虑原点的 x 和 y 分量来找到 x' 和 y' 坐标值的表达式。图 8.5b 显示 x 分量通过 θ 旋转并得到位于 (x cos θ, x sin θ) 的点。同样，图 8.5c 显示原点的 y 分量通过角度 θ 旋转，得到位于 (-y sin θ, y cos θ) 的点。由于原点的旋转涉及两个分量

![](img/38091df2d0fa8b61e4b8117934be7c84_313_0.png)

图 8.4 局部旋转和全局旋转





![](img/38091df2d0fa8b61e4b8117934be7c84_314_0.png)

x 和 y，总的旋转结果是分量结果之和，因此

x' = x cos θ - y sin θ
y' = x sin θ + y cos θ

有了这个结果，我们可以更仔细地查看表 8.4 中 LRotate 函数的代码。在第 01 行，可以看到函数的输入参数是旋转角度，在第 03 行，角度被转换为弧度，以便三角函数使用。第 04 行的语句获取正弦和余弦，并将它们保存为 SinTheta 和 CosTheta。使用第 04 行，每个三角函数仅为形状旋转调用一次。然后，第 05–11 行的 for 循环将 2D 形状中的所有点旋转到所需角度，其中第 09 和 10 行实际实现了上述方程。请注意，旋转是围绕局部坐标的原点进行的，我们将其称为基点。另请注意，当 y 轴向下指向（默认的 Windows 坐标方向）时，正旋转会产生顺时针旋转，如图 8.4 所示。如果坐标 y 轴向上，正旋转将是逆时针方向，如图 8.5 所示。这两个结果都与熟悉的符号惯例一致，即“右手定则”。

我们没有显示函数 GRotate 的代码（可以在文件夹 Chap82_TwoDShapes 中查看）。GRotate 的操作与 LRotate 函数非常相似，首先对 m_PointArray 中的点进行局部旋转。但它还围绕指定的旋转点 xRotate, yRotate 对基点进行全局旋转，如图 8.4 所示。这导致 2D 形状围绕 xRotate, yRotate 进行有效的全局旋转，并且还保留了旋转后的形状相对于基点的 m_PointArray 中的局部坐标。

#### 8.2.1 类 C2DShapes 的示例用法

类 C2DShapes 的开发为操作二维形状提供了一些非常基本的图形工具。在本节中，我们将回顾文件夹 Chap82_TwoDShapes 中程序的结构和操作。此示例展示了 C2DShapes 及其函数的用法。为了熟悉程序的功能，您应该构建并运行它。尝试“显示选项”和“旋转”菜单栏项目，并使用箭头键平移形状。

表 8.5 TwoDShapesDoc.cpp 中 OnNewDocument 的清单

| 行 | 代码 |
|------|------|
| 01 | /* This is the listing of OnNewDocument*/ |
| 02 | BOOL CTwoDShapesDoc::OnNewDocument() |
| 03 | { |
| 04 | if (!CDocument::OnNewDocument()) |
| 05 | return FALSE; |
| 06 | // TODO: add reinitialization code here |
| 07 | // (SDI documents will reuse this document) |
| 08 | CPoint PointArray[8]; |
| 09 | int NumPoints = 8; |
| 10 | PointArray[0].SetPoint( 20, 0); PointArray[1].SetPoint(20,100); |
| 11 | PointArray[2].SetPoint(10,110); PointArray[3].SetPoint(-10,110); |
| 12 | PointArray[4].SetPoint(-20,100); PointArray[5].SetPoint(-20, 0); |
| 13 | PointArray[6].SetPoint(-10,-10); PointArray[7].SetPoint( 10,-10); |
| 14 | Shape1.Adjust2DShape (NumPoints, PointArray); |
| 15 | Shape1.Move (500,150); |
| 16 | return TRUE; |
| 17 | } |

在类视图窗口中检查文档类时，您会发现 Shape1 是其唯一的成员变量，其中 Shape1 是类 C2DShapes 的一个对象。表 8.5 所示的 OnNewDocument 函数定义了 Shape1，并最初将其定位在窗口坐标 (500,150)。这始于第 08 行，其中声明了名为 PointArray 的 CPoint 对象向量。然后，第 10–13 行使用 CPoint 类的 SetPoint 成员函数设置八个 PointArray 条目的坐标值。Shape1 已声明为文档类的成员变量。第 14 行为 Shape1 调用 Adjust2DShape 函数。它用于定义 Shape1，指定形状中的点数并提供 PointArray 名称作为点向量的指针。最后，第 15 行使用 Move 函数将 Shape1 定位在其初始位置坐标。

当然，执行 OnNewDocument 后，Shape1 尚未显示。它仅作为新文档中的数据存在。当程序启动时，OnDraw 函数在 OnNewDocument 完成后执行。它按照表 8.6 中的代码显示 Shape1，其中第 04 行获取文档指针。然后为显示选择一个画刷（用于填充多边形）和一个画笔。这些是视图类成员变量，并在视图类构造函数中初始化。第 09–11 行使用视图类成员变量 m_ShapeMode（一个 CString 对象）的值来选择适当的函数，以在屏幕上显示填充的形状、形状轮廓或形状点。

表 8.6 TwoDShapesView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw*/
02 void CTwoDShapesView::OnDraw(CDC* pDC)
03 {
04     CTwoDShapesDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if(pDoc)return;
06     // TODO: add draw code for native data here
07     pDC->SelectObject(&m_RedBrush);
08     pDC->SelectObject(&m_BlackPen);
09     if (m_ShapeMode == "Filled")pDoc->Shape1.Fill2DShape(pDC);
10     if (m_ShapeMode == "Lines")pDoc->Shape1.Show2DShape(pDC);
11     if (m_ShapeMode == "Points")pDoc->Shape1.Show2DPoints(pDC);
12 }
```

程序启动时，m_ShapeMode 初始化为 "Filled"。Shape1 初次显示后，单击“显示选项”菜单栏项目并从生成的下拉菜单条目中选择，将激活将 m_ShapeMode 设置为 "Filled"、"Lines" 或 "Points" 的函数。函数 OnShowPoints 是这些函数的典型示例。它只是将 m_ShapeMode 设置为 "Points" 并调用函数 UpdateAllViews 以执行 OnDraw 并以新形式重新显示 Shape1。图 8.6 显示了 TwoDShapes 程序的一个变体。它专门为图 8.6 进行了修改，以使用三个显示函数在三个不同位置显示 Shape1。Fill2DShape 在左侧，Show2DShape 在中心，Show2DPoints 在右侧。在 TwoDShapes 程序的正常操作中，只会出现一个 Shape1 图像，菜单栏项目控制其运动。“局部旋转”项目执行函数 OnLocalRotate，该函数调用 Shape1.LRotate（进行 -30° 旋转），然后调用 UpdateAllViews 以重新显示围绕其基点旋转的形状。请注意，负旋转对应逆时针方向。类似地，单击“全局旋转”

![](img/38091df2d0fa8b61e4b8117934be7c84_317_0.png)

图 8.6 三种不同方式显示的 Shape1

菜单栏项目执行函数 OnGlobalRotate，该函数使用函数调用 Shape1.GRotate (-30,350,200) 围绕窗口中坐标为 (350,200) 的中心点对 Shape1 进行全局旋转。单击“平移”菜单栏项目提供使用箭头键进行平移的指令。OnKeyDown 函数设置为调用 Shape1.DMove 并传入适当参数，以便通过箭头键的敲击逐步将 Shape1 上下左右移动。

### 8.3 形成其他形状类

基于前一节中描述的类 C2DShapes，使用 C2DShapes 提供的工具，为二维形状形成额外且更具体的类非常容易。文件夹 Chap83_TwoDShapes+ 包含文件 TwoDShapes+Classes.h，其中包含用于显示和操作矩形和圆形的附加类 CRectangles 和 CCircles。这些类均派生自 C2DShapes 类，因此新类所需的额外编码非常少。事实上，新类不需要成员变量，因为 C2DShapes 的成员变量工作完美。主要的编程工作在于 AdjustRectangle 和 AdjustCircle 函数，它们定义形状的成员变量。对于这两个特定函数，只需要形状的几何信息作为输入，即矩形的高度和宽度以及圆的直径。AdjustRectangle 和 AdjustCircle 函数是根据这些信息编写的，用于定义每个对象的成员变量。

表 8.7 显示了 CRectangles 类的完整类声明，包括函数定义。在第 02 行，可以清楚地看出 CRectangles 派生自 C2DShapes。第 05 行显示其空构造函数。AdjustRectangle 函数在第 06–15 行定义，在这里可以看到每个成员变量的定义。在第 08 行，矩形当然有四个点，在第 09 和 10 行，默认基点位置设置为 (0,0)。然后，第 11–14 行使用矩形中心作为原点来定义 m_PointArray 中的条目。





### 表 8.7 来自 TwoDShapes+Classes.h 的 CRectangles 类清单

```
01 /* This is the listing of the CRectangles Class */
02 class CRectangles : public C2DShapes
03 {
04 public:
05 CRectangles (){}
06 void CRectangles::AdjustRectangle (double ht, double wd)
07 {
08 m_NumPnts = 4;
09 m_xBP = 0;
10 m_yBP = 0;
11 m_PointArray[0].m_x = wd/2.; m_PointArray[0].m_y = -ht/2.;
12 m_PointArray[1].m_x = -wd/2.; m_PointArray[1].m_y = ht/2.;
13 m_PointArray[2].m_x = wd/2.; m_PointArray[2].m_y = ht/2.;
14 m_PointArray[3].m_x = wd/2.; m_PointArray[3].m_y = -ht/2.;
15 }
16 void CRectangles::Move (double Mvx, double Mvy)
17 {C2DShapes::Move(Mvx, Mvy);}
18 void CRectangles::DMove (double DMvx, double DMvy)
19 {C2DShapes::DMove(DMvx, DMvy);}
20 void CRectangles::ShowRect(CDC* pDC)
21 {C2DShapes::Show2Dshape (pDC);}
22 void CRectangles::FillRect(CDC* pDC)
23 {C2DShapes::Fill2Dshape(pDC);}
24 void CRectangles::ShowRectPoints(CDC* pDC)
25 {C2DShapes::Show2DPoints(pDC);}
26 void CRectangles::LRotate(double Theta)
27 {C2DShapes::LRotate(Theta);}
28 void CRectangles::GRotate(double Theta, double xRotate, double yRotate)
29 {C2DShapes::GRotate(Theta, xRotate, yRotate);}
30 };
```

使用局部坐标系，并利用给定的高度和宽度设置坐标值。表 8.7 中第 16–29 行的其余函数定义为 CRectangles 类创建了移动、旋转和显示函数。这些函数只是调用先前为相同目的开发的 C2DShapes 函数，并能够直接使用描述 CRectangles 对象的成员变量。此处未显示 CCircles 类，但它的结构与 CRectangles 类相同，并且也派生自 C2DShapes。其 AdjustCircle 函数使用在第 5.5 节中讨论的 DrawCirc 方法来生成形成圆形的点数组。局部原点位于圆心。您可以通过查看项目 TwoDShapes+ 中的 CCircles 类来查看所有详细信息。

基于新的 CCircles 和 CRectangles 类以及原始的 C2DShapes 类，文件夹 Chap83_TwoDShapes+ 中的项目创建了多个 2D 图形，并说明了用于操作它们的各种函数的用法。您当然应该构建并执行 TwoDShapes+。要测试其操作，请单击菜单栏项目执行几次全局和局部旋转，并使用箭头键。要探索此项目的代码，请首先通过类视图窗口查看文档类，并注意六个 2D 图形被声明为文档类的成员变量。Shape1 和 Shape2 是 C2DShapes 类的对象，Rect1 和 Rect2 是 CRectangles 对象，Circle1 和 Circle2 是 CCircles 对象。这些图形在 OnNewDocument 函数中定义，如表 8.8 所示。第 08–13 行与前面的示例一样，使用 CPoint 类的数组定义 Shape1。第 14 行将 Shape1 移动到屏幕上的所需位置。然后，第 15 行将 Shape2 定义为与 Shape1 相同且位于完全相同的位置。第 16 和 17 行定义并定位 Rect1，第 18 行将 Rect2 定义为其副本。同样，第 19 和 20 行定义并定位 Circle1，第 21 行将其副本定义为 Circle2。

对象定义并定位后，由 OnDraw 显示，如表 8.9 所示。表 8.9 的第 07 和 08 行选择红色画笔和黑色画笔。然后第 09–14 行显示六个图形。Shape1、Rect1 和 Circle1 均显示为填充图形，并使用红色画笔着色。Shape2 和 Rect2 仅通过线条绘制，Circle2 仅通过绘制其点来显示。当然，由于 Shape1、Rect1 和 Circle1 最初位于其他图形之上，以填充图形显示它们会隐藏 Shape2、Rect2 和 Circle2 的较简单显示。菜单栏项目和箭头键允许对第一组图形进行旋转。

### 表 8.8 来自 TwoDShapes+Doc.cpp 的 OnNewDocument 清单

```
01 /* This is the listing of the OnNewDocument function*/
02 BOOL CTwoDShapesDoc::OnNewDocument()
03 {
04     if (!CDocument::OnNewDocument())
05         return FALSE;
06     // TODO: add reinitialization code here
07     // (SDI documents will reuse this document
08     CPoint PointArray[8];
09     PointArray[0].SetPoint( 20, 0); PointArray[1].SetPoint( 20,100);
10     PointArray[2].SetPoint( 10,110); PointArray[3].SetPoint(-10,110);
11     PointArray[4].SetPoint(-20,100); PointArray[5].SetPoint(-20, 0);
12     PointArray[6].SetPoint(-10,-10); PointArray[7].SetPoint( 10,-10);
13     Shape1.Adjust2DShape( 8, PointArray);
14     Shape1.Move( 200,200);
15     Shape2 = Shape1;
16     Rect1.AdjustRectangle(40, 100);
17     Rect1.Move( 400,50);
18     Rect2 = Rect1;
19     Circle1.AdjustCircle(100);
20     Circle1.Move( 600,250);
21     Circle2 = Circle1;
22     return TRUE;
23 }
```

### 表 8.9 来自 TwoDShapes+View.cpp 的 OnDraw 清单

```
01 /* This is the listing of the OnDraw function*/
02 void CTwoDShapesView::OnDraw(CDC* pDC)
03 {
04     CTwoDShapesDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if (!pDoc)return;
06     // TODO: add draw code for native data here
07     pDC->SelectObject(&m_RedBrush);
08     pDC->SelectObject(&m_BlackPen);
09     pDoc->Shape1.Fill2DShape(pDC);
10     pDoc->Shape2.Show2DShape(pDC);
11     pDoc->Rect1.FillRect(pDC);
12     pDoc->Rect2.ShowRect(pDC);
13     pDoc->Circle1.FillCirc(pDC);
14     pDoc->Circle2.ShowCircPoints(pDC);
15 }
```

GRotatePlus 和 GRotateMinus 菜单栏项目对 Shape1、Rect1 和 Circle1 执行十度全局旋转（使用 GRotate 函数）。同样，菜单栏上的 LRotatePlus 和 LRotateMinus 会导致十度局部旋转（使用 LRotate 函数）。箭头键也会激活这些旋转。作为旋转按钮函数的示例，我们在表 8.10 中包含了视图类中的 OnGrotateminus 函数。该函数与 GRotateMinus 菜单栏项目相关联。

该函数的第 05 行获取 pDoc 指针，该指针在第 06–08 行用于为 Shape1、Rect1 和 Circle1 对象调用 GRotate 函数。然后在第 09 行，调用 UpdateAllViews 函数会导致执行 OnDraw 以在新位置重新绘制对象。-10 度的负旋转围绕窗口中心附近的点 (400,250) 进行。图 8.7 显示了单击 GRotateMinus 菜单栏项目几次的结果。请注意，在填充图形移动后，Shape2 和 Rect2 的轮廓图以及 Circle2 的点显示变得可见。当然，Shape2、Rect2 和 Circle2 未通过 OnGrotateminus 函数中的代码进行旋转，并保持在其原始位置。-10 度的全局旋转也已编码到 OnKeyDown 函数中，以在按下“向上箭头”键后发生。其他箭头键同样用于其他旋转。

### 表 8.10 来自 TwoDShapes+View.cpp 的 OnGrotateminus 清单

```
/* This is the listing of the OnGrotateminus function*/
void CTwoDShapesView::OnGrotateminus()
{
    // TODO: Add your command handler code here
    CTwoDShapesDoc* pDoc = GetDocument();
    pDoc->Shape1.GRotate(-10,400,250);
    pDoc->Rect1.GRotate(-10, 400,250);
    pDoc->Circle1.GRotate(-10, 400,250);
    pDoc->UpdateAllViews(NULL);
}
```

![](img/38091df2d0fa8b61e4b8117934be7c84_323_0.png)

图 8.7 全局旋转后的六个对象显示

### 8.4 行星模拟

本章前面的章节介绍了将类用作图形显示基本工具的方法。迄今为止的示例旨在演示，特别是为了说明多个图形对象的控制和显示。本示例将我们的图形对象用于缩小的太阳系的简单动画。Planets 项目位于文件夹 Chap84_Planets 中。如果您构建并执行该项目，可以使用开始和停止菜单栏项目进行操作，并看到行星和月球围绕太阳运行。

Planets 项目包括前面各节中描述的文件 TwoDShapes+Classes.h，该文件包含图形类的类信息。CCircles 类在此用于定义太阳系动画所需的二维行星表示。检查文档类的类视图窗口会揭示文档成员变量以及所需的各种对象，用于



动画。您将看到 CCircles 对象 Sun、Earth、Moon、Venus 和 Mercury（抱歉我们不会去火星或更远的地方）。还显示为文档类成员的圆形对象有 oSun、oEarth、oMoon、oVenus 和 oMercury。这第二组对象（名称以 "o" 开头）描述了一组行星的初始参考位置，在动画中反复使用。双精度变量 PhiEarth 也作为成员变量包含在内。这表示地球在其圆形轨道上的位置角，是动画的驱动参数。如您将看到的，PhiEarth 在动画过程中递增，其他行星位置角（以及月球）均以 PhiEarth 为基准定义。

当程序开始执行时，我们的“太阳系”在 OnNewDocument 函数中配置。表 8.11 显示了代码。OnNewDocument 的第 07 行声明了动画中用于太阳、月球和每个行星的直径变量，第 08 行设置了每千公里 2 像素的 DiameterScale。相应地，第 09–12 行设置了动画中使用的行星和月球直径。第 13 和 14 行设置太阳直径（DiamS），包括一个“调整因子”，以防止太阳在显示中过大。基于适当的直径值，第 15–19 行使用 CCircles 类的 AdjustCircle 函数定义一组圆形对象，这些对象将在动画中代表行星、月球和太阳。请注意，此时所有对象都简单地定位于全局坐标的原点。

在下一块代码中，第 20 行声明了每个旋转天体的轨道距离变量（半径），然后第 21 行将显示的 DistanceScale 设置为每百万公里 2 像素。请注意，DiameterScale（第 08 行）和 DistanceScale（第 21 行）使用的比例值不同。当然，相等的值会产生更准确的动画，但不幸的是，月球和行星将不超过一个像素（与天体大小相比，太阳系中的距离非常遥远）。相应地，第 22–24 行然后设置行星轨道距离。第 25 和 26 行用于使用另一个“调整因子”设置月球的轨道距离，以使月球在远离地球缩放直径的轨道上运行。此时，the

### 表 8.11 PlanetsDoc.cpp 中 OnNewDocument 的列表

```
01 /* This is the listing of the OnNewDocument function*/
02 BOOL CPlanetsDoc::OnNewDocument()
03 {
04   if (!CDocument::OnNewDocument()) return FALSE;
05   #if TODO: add reinitialization code here
06   // (SDI documents will reuse this document)
07   double DiamMercy, DiamV, DiamE, DiamMn, DiamS;
08   double DiameterScale = 2.; // 2 pixels/thousand km
09   DiamE = DiameterScale * 13.; //EarthDiameter = 13 thousand km
10  DiamV = DiameterScale * 12.; //VenusDiameter = 12
11  DiamMn = DiameterScale * 5.; //MercuryDiameter = 5
12  DiamMn = DiameterScale * 3.5; //MoonDiameter = 3.5
13  double SunFudge = 1.40;
14  DiamS = SunFudge * DiameterScale * 1390.; //SunDiameter = 1390;
15  oEarth.AdjustCircle (DiamE);
16  oVenus.AdjustCircle (DiamV);
17  oMercury.AdjustCircle (DiamMncy);
18  oMoon.AdjustCircle (DiamMn);
19  oSun.AdjustCircle (DiamS);
20  double RadMercy, RadV, RadE, RadMn;
21  double DistanceScale = 2.; // 2 pixels/million km
22  RadE = DistanceScale * 150.; //EarthDistance = 150 million km
23  RadV = DistanceScale * 108.; //VenusDistance = 108
24  RadMercy = DistanceScale * 58.; //MercuryDistance = 58
25  double MoonFudge = 40.;
26  RadMn = MoonFudge * DistanceScale * 0.39; // MoonDistance = 0.39
27  oEarth.Move(RadE, 0);
28  oVenus.Move(RadV, 0);
29  oMercury.Move(RadMercy, 0);
30  oMoon.Move(RadE+RadMn, 0);
31  PhiEarth = 0;
32  return TRUE;
33 }
```

轨道距离在第 27–30 行用于调用 CCircles Move 函数，以将行星和月球相对于太阳定位。最后，第 31 行将 PhiEarth 的值初始化为零。请注意，在离开 OnNewDocument 函数时，我们初始化的太阳系的太阳位于全局原点（基于其默认基点位置），行星和月球沿 x 轴排成一条直线。

OnNewDocument 执行后，OnDraw 函数开始并为 Planets 程序创建初始显示窗口。OnDraw 函数如表 8.12 所示。OnDraw 函数中第一行添加的代码出现在第 07 行，其中调用文档类函数 PositionBodies 来定位太阳系天体并为显示做准备。这是 OnDraw 函数中的关键代码行，PositionBodies 函数的操作将在下方详细说明。不过，首先请注意，表 8.12 中 OnDraw 函数的其余行完全用于将太阳、行星和月球绘制到窗口中。第 08 和 09 行选择黑色笔和红色画笔。第 10 行然后将红色太阳绘制为带有黑色轮廓的填充圆。第 11 行提供蓝色画笔，第 12 行绘制“蓝色行星”。最后，第 13–16 行以黑色绘制其余行星和月球。

### 表 8.12 PlanetsView.cpp 中 OnDraw 的列表

```
01 /* This is the listing of the OnDraw function*/
02 void CPlanetsView::OnDraw(CDC* pDC)
03 {
04    CPlanetsDoc* pDoc = GetDocument();
05    ASSERT_VALID(pDoc); if(!pDoc)return;
06    // TODO: add draw code for native data here
07    pDoc->PositionBodies(m_CenterX, m_CenterY);
08    pDC->SelectObject(&m_BlackPen);
09    pDC->SelectObject(&m_RedBrush);
10   pDoc->Sun.FillCircle(pDC);
11   pDC->SelectObject(&m_BlueBrush);
12   pDoc->Earth.FillCircle(pDC);
13   pDC->SelectObject(&m_BlackBrush);
14   pDoc->Venus.FillCircle(pDC);
15   pDoc->Mercury.FillCircle(pDC);
16   pDoc->Moon.FillCircle(pDC);
17 }
```

现在让我们考虑 CPlanetsDoc 类中 PositionBodies 函数的操作。当太阳系首次绘制到窗口中时会调用此函数，并且在动画的每个步骤中也会调用它。在每个动画步骤中，文档类成员变量 PhiEarth 由视图类 OnTimer 函数递增到一个新值，该函数还会调用 UpdateAllViews。这将执行 OnDraw 函数，使 PositionBodies 再次运行，作为动画的基石，使用递增后的 PhiEarth。表 8.13 显示了 PositionBodies 函数的代码。

PositionBodies 的参数列表显示，在调用函数时它接收整数变量 CenterX 和 CenterY。在 OnDraw 中，传递给 PositionBodies 的参数是视图类的成员变量（m_CenterX 和 m_CenterY）。它们由 OnSize 函数设置，以表示当前窗口的中心坐标。PositionBodies 函数最终使用 CenterX 和 CenterY 将动画太阳系（即太阳）的中心定位在窗口中心。但是，该函数以第 04–08 行的代码开始，检索行星、太阳和月球（oEarth、oVenus 等）的初始化表示。如前所述，地球的轨道位置角是关键动画参数，第 09–12 行使用轨道周期进行角度调整，以 PhiEarth 为基准计算其他天体的位置角。例如，以这种方式，金星（第 10 行）的角位置增加速度比地球的角位置快 62%。

计算每个天体的轨道位置角后，第 13–15 行然后围绕太阳全局旋转（即公转）每个行星，此时太阳仍位于窗口坐标的原点。第 16–18 行同样将月球定位在其绕地球的轨道上。最后，在所有行星和月球都相对于太阳正确定位于其轨道上后，第 19–23 行在每个对象的 DMove 函数中使用 CenterX 和 CenterY。这将整个组件移动，使太阳位于窗口中心，行星和月球正确地围绕其定位。在 PositionBodies 函数结束时，CCircles 对象 Sun、Earth、Venus、Mercury 和 Moon 都已更新为适合当前 PhiEarth 值的位置。然后 OnDraw 函数继续将太阳系绘制到窗口中。当程序开始时，



### 表 8.13 PlanetsDoc.cpp 中 PositionBodies 的列表

```cpp
/* This is the listing of the PositionBodies function*/
void CPlanetsDoc::PositionBodies(int CenterX, int CenterY)
{
    Earth = oEarth;
    Venus = oVenus;
    Mercury = oMercury;
    Sun = oSun;
    Moon = oMoon;
    double PhiMcy, PhiV, PhiMn;
    PhiV = PhiEarth * 365.225.; //VenusYear = 225 days
    PhiMcy = PhiEarth * 365.88.; //MercuryYear = 88 days
    PhiMn = PhiEarth * 365.27.; //LunarMonth = 27 days
    Earth.GRotate(PhiEarth, 0, 0);
    Venus.GRotate(PhiV, 0, 0);
    Mercury.GRotate(PhiMcy, 0, 0);
    double RadM = oMoon.m_xBP - oEarth.m_xBP;
    Moon.Move(Earth.m_xBP + RadM, Earth.m_yBP);
    Moon.GRotate(PhiMn, Earth.m_xBP, Earth.m_yBP);
    Earth.DMove(CenterX, CenterY);
    Venus.DMove(CenterX,CenterY);
    Mercury.DMove(CenterX,CenterY);
    Sun.DMove(CenterX,CenterY);
    Moon.DMove(CenterX,CenterY);
}
```

地球角度初始化为 PhiEarth = 0，行星和月球显示在太阳右侧的一条直线上，太阳位于窗口中心。单击菜单栏上的“启动动画”项将执行 SetTimer 函数以启动计时器。在 OnTimer 函数中，每个时钟滴答会将 PhiEarth 增加 -2.5 度。使用负值是为了实现逆时针旋转。图 8.8 显示了单击“启动”后大约“六个月”的太阳系动画。随时单击菜单栏上的“停止并重置”项将关闭计时器，并通过将 PhiEarth 设置为 0 将太阳系重新定位到其初始直线位置。

![](img/38091df2d0fa8b61e4b8117934be7c84_329_0.png)

### 图 8.8 启动后约“六个月”的行星模拟

### 8.5 简单的机器人动画

第 8.4 节中的太阳系动画介绍了动画过程。它还展示了使用 C++ 类和对象来方便地组织动画操作的优势。在本节中，我们将扩展这些概念来描述二维中简单机器人的动画。该项目位于文件夹 Chap8S_MiniRobot 中，当然，你应该构建并运行它以熟悉其操作。单击菜单栏上的“开始”按钮将启动一个动画序列，机器人会拾取一个球并将其放入一个洞中。图 8.9 显示了动画中机器人在几个时间点的状态。动画过程是连续的，循环直到单击菜单栏上的“停止”按钮。

![](img/38091df2d0fa8b61e4b8117934be7c84_330_0.png)

### 图 8.9 机器人动画的一系列图像

单击菜单栏上的“停止”按钮。菜单栏上的“单步”按钮允许执行动画的单步操作。还要注意，箭头键允许在窗口中移动整个图像。我们现在将相当仔细地描述程序操作，但为了充分理解所有细节，您需要仔细探索 Chap8S_MiniRobot 中的项目文件。

#### 8.5.1 机器人模型

MiniRobot 的 OnNewDocument 函数如表 8.14 所示。它从第 07 行和第 08 行开始，初始定义文档成员变量 BaseXo 和 BaseYo，用于在窗口中定位整个图像。然后，第 09–19 行用于在窗口坐标中定义一对二维多边形，旨在营造一个带有洞的三维地板的印象。您可以在图 8.9 中看到地板和洞的表示。表 8.14 中的第 20 行调用 InitializeRobot 函数，该函数创建并初始化机器人，为动画做准备。第 21 行将变量 MotionParam 初始化为零。MotionParam 用作控制整体动画的参数。随着 MotionParam 从零到五的范围内逐步递增，机器人动画循环发生。通过在 MotionParam 大于五时将其重置为零，动画变成一个重复过程。在此安排中，MotionParam 的实际值范围是任意的。我们选择零到五的范围来定义动画循环，并且，如您将看到的，我们已针对该值范围调整了机器人运动。

InitializeRobot 函数在 OnNewDocument 的第 20 行被调用。InitializeRobot 的最后部分如表 8.15 所示，包含其更重要的代码行。表 8.15 中的第 02–10 行定义了

#### 表 8.14 MiniRobotDoc.cpp 中 OnNewDocument 的列表

| 行 | 代码 |
|---|---|
| 01 | /* This is the listing of the OnNewDocument function*/ |
| 02 | BOOL CMiniRobotDoc::OnNewDocument() |
| 03 | { |
| 04 | if (!CDocument::OnNewDocument()) return FALSE; |
| 05 | // TODO: add reinitialization code here |
| 06 | // (SDI documents will reuse this document) |
| 07 | |
| 08 | BaseXo = 600; |
| 09 | BaseYo = 450; |
| 10 | CPoint FloorArray[4]; |
| 11 | FloorArray[0].SetPoint(-700,700); |
| 12 | FloorArray[1].SetPoint(700,700); |
| 13 | FloorArray[2].SetPoint(300,-300); |
| 14 | FloorArray[3].SetPoint(-300,-300); |
| 15 | Floor.Adjust2DShape(4,FloorArray); |
| 16 | FloorArray[0].SetPoint(-65,75); |
| 17 | FloorArray[1].SetPoint(25,75); |
| 18 | FloorArray[2].SetPoint(60,-35); |
| 19 | FloorArray[3].SetPoint(-25,-35); |
| 20 | FloorHole.Adjust2DShape(4,FloorArray); |
| 21 | InitializeRobot(); |
| 22 | MotionParam = 0; |
| 23 | return TRUE; |

描述机器人最后一个链接（作为张开的颚）的点坐标。该链接标识为 JawOpenArray。SetPoint 用于在第 03–10 行定义 JawOpenArray 的点坐标，创建图 8.10 所示的形状。使用的坐标系是 Windows 坐标系形式（y 轴正向向下），构成张开颚形状的十五个点在图 8.10 中标记为点 0–14。请注意，其他链接几何（包括闭合的颚）已在 InitializeRobot 中较早创建。已假设垂直方向，并以局部坐标定义了形状。张开颚的实际全局位置由其基点坐标指定，可以通过 Move 和 DMove 函数调整。任何使用 LRotate 或 GRotate 函数的操作都会改变其方向。

#### 表 8.15 MiniRobotDoc.cpp 中 InitializeRobot 的一部分

```
01 /* Last portion of the listing of the InitializeRobot function*/
.
02 CPoint JawOpenArray[15];
03 JawOpenArray[0].SetPoint ( 15,0); JawOpenArray[11].SetPoint ( 7,10);
04 JawOpenArray[2].SetPoint ( -7,10); JawOpenArray[3].SetPoint (-15,0);
05 JawOpenArray[4].SetPoint (-12,-55); JawOpenArray[5].SetPoint (-32,-70);
06 JawOpenArray[6].SetPoint (-35,-110); JawOpenArray[7].SetPoint (-20,-110);
07 JawOpenArray[8].SetPoint (-17,-80); JawOpenArray[9].SetPoint (0,-70);
08 JawOpenArray[10].SetPoint (17,-80); JawOpenArray[11].SetPoint (20,-110);
09 JawOpenArray[12].SetPoint (35,-110); JawOpenArray[13].SetPoint (32,-70);
10 JawOpenArray[14].SetPoint (12,-55);
11 oLink1.Adjust2DShape(8,Link1Array);
12 oLink2.Adjust2DShape(8,Link2Array);
13 oLink3.Adjust2DShape(8,Link3Array);
14 oJawClosed.Adjust2DShape(15,JawClosedArray);
15 oJawOpen.Adjust2DShape(15,JawOpenArray);
16 Base.AdjustRectangle(50,100);
17 Ball.AdjustCircle(30);
18 WheelL.AdjustCircle(20);
19 WheelR.AdjustCircle(20);
20 Bearing1.AdjustCircle(10);
21 Bearing2.AdjustCircle(10);
22 Bearing3.AdjustCircle(10);
23 Bearing4.AdjustCircle(10);
24 Bearing5.AdjustCircle(8);
25 }
```

![](img/38091df2d0fa8b61e4b8117934be7c84_333_0.png)

#### 图 8.10 机器人动画中张开颚的布局

在表 8.15 的 InitializeRobot 函数中，第 02 行之前的代码（未显示）定义了数组 Link1Array、Link2Array、Link3Array 和 JawClosedArray，以按需描述其他机器人部件的几何形状。然后，表 8.15 中的第 11–15 行使用这些数组和 JawOpenArray 来定义对象 oLink1、oLink2、oLink3、oJawClosed 和 oJawOpen，这些对象将用于表示这些机器人部件并保留其最初指定的垂直方向。表 8.15 中的第 16 行定义了机器人的矩形基座。最后，第 17–24 行使用 CCircles 对象定义机器人要处理的球、基座的轮子以及用于机器人关节的轴承。由于这些圆形物体的角度方向对外观不重要，我们不需要像对待链接和颚那样安排保留其初始方向。

#### 8.5.2 显示机器人

表 8.16 是 MiniRobot 的 OnDraw 函数列表。然而，在绘制机器人场景的任何部分之前，此代码的第 07 行调用文档类函数 PositionParts。该函数根据动画的当前状态定位和定向每个机器人部件，并起到与 Planets 项目中的 PositionBodies 函数相同的作用。我们将稍后讨论 PositionParts 函数。但一旦



#### 表 8.16 MiniRobotView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of the OnDraw function*/
02 void CMiniRobotView::OnDraw(CDC* pDC)
03 {
04 CMiniRobotDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if(!pDoc)return;
06 // TODO: add draw code for native data here
07 pDC->PositionParts();
08 pDC->SelectObject(&m_BlackPen);
09 pDC->SelectObject(&m_BlackBrush);
10 pDC->Floor.Show2DShape(pDC);
11 pDC->FloorHole.Fill2DShape(pDC);
12 pDC->SelectObject(&m_GrayBrush);
13 pDC->Base.FillRect(pDC);
14 pDC->Link1.Fill2DShape(pDC);
15 pDC->Link2.Fill2DShape(pDC);
16 pDC->Jaw.Fill2DShape(pDC);
17 pDC->Link3.Fill2DShape(pDC);
18 pDC->SelectObject(&m_RedBrush);
19 pDC->Ball.FillCirc(pDC);
20 pDC->SelectObject(&m_BlackBrush);
21 pDC->Bearing1.FillCirc(pDC);
22 pDC->Bearing2.FillCirc(pDC);
23 pDC->Bearing3.FillCirc(pDC);
24 pDC->Bearing4.FillCirc(pDC);
25 pDC->Bearing5.FillCirc(pDC);
26 pDC->WheelL.FillCirc(pDC);
27 pDC->WheelR.FillCirc(pDC);
28 }
```

在对零部件进行定位调用后，OnDraw 函数继续显示过程。第 08–11 行选择黑色画笔和画刷，然后绘制场景的地板以及地板上的洞。机器人连杆在第 12–17 行使用灰色画刷绘制，其中连杆的绘制顺序已调整，以营造某些连杆位于其他连杆后面的印象。例如，由于在 Base 之后绘制，Link1 出现在 Base 的观察者一侧。而 Link2 绘制较早，因此它出现在 Link1 和 Link3 之后。第 18 和 19 行绘制机器人的红色球，然后第 20–27 行使用黑色画刷绘制所有机器人轴承和底座的轮子。

#### 8.5.3 定位和定向机器人零部件

PositionParts 函数的完整内容可在文件夹 Chap85_MiniRobot 中查看。我们在表 8.17 中展示了一些选定的代码，其中可以看到第 06–13 行根据 MotionParam 的当前值设置每个机器人连杆的角度位置。例如，Link1 的角度 PhiLink1 随 MotionParam 从零变化到二，从 30 度变化到负 30 度。同样，下颌角度 PhiJaw 在 MotionParam 的相同范围内从 165° 变化到 -165°。第 07–13 行适用于由第 06 行的 if 语句控制的动画的第一部分。在动画期间，OnTimer 函数以 0.1 的步长递增 MotionParam，范围从零到五。在单步执行时，单步按钮的每次点击也会使 MotionParam 增加 0.1。在第 06–13 行中，随着 MotionParam 增加到二，机器人正在前进。第 14–22 行在下一个运动阶段接管，固定机器人连杆及其底座的位置，同时将球从右侧移回场景中。随着 MotionParam 从三增加到五的下一阶段机器人运动（此内容未包含在表 8.17 中），机器人将移回右侧，以便在动画循环再次开始时准备拾取球。

PositionParts 函数的第一部分以 MotionParam 为参数定义连杆和下颌角度。下一阶段是在 MotionParam 的每个增量处定义连杆的确切位置。第 25–34 行包含定义每个连杆 x 和 y 基点坐标的语句。这些坐标值表示连杆的位置，并用于 Move 函数在每个步骤中定位连杆。第 25 行将变量 LinkL 设置为 100，因为我们 MiniRobot 中的每个连杆（包括下颌）都定义了从机器人关节中心到中心长度为 100。DpRad 用于将角度转换为弧度。

#### 表 8.17 MiniRobotDoc.cpp 中 PositionParts 的选定代码

```
01 /* These are segments of code from the PositionParts function*/
02 void CMiniRobotDoc::PositionParts(void)
03 {
04 .
05 .
06 if (MotionParam < 2.05)
07 {
08 PhiLink1 = 30 - MotionParam * 30;
09 PhiLink2 = 60 - MotionParam * 60;
10 PhiLink3 = 115 - MotionParam * 115;
11 PhiJaw = 165 - MotionParam * 165;
12 BaseX = BaseXo - MotionParam * 100;
13 }
14 if ((MotionParam > 2.05) && (MotionParam < 3.05))
15 {
16 PhiLink1 = -30;
17 PhiLink2 = -60;
18 PhiLink3 = -115;
19 PhiJaw = -165;
20 BaseX = BaseXo - 200;
21 BallX = BaseXo + 950 - (MotionParam - 2) * 700;
22 }
23 .
24 .
25 double LinkL = 100; double DpRad = 180/3.14159;
26 Link1X = BaseX; Link1Y = BaseY;
27 Link2X = Link1X+LinkL*sin(PhiLink1/DpRad);
28 Link2Y = Link1Y+LinkL*cos(PhiLink1/DpRad);
29 Link3X = Link2X+LinkL*sin(PhiLink2/DpRad);
30 Link3Y = Link2Y+LinkL*cos(PhiLink2/DpRad);
31 JawX = Link3X+LinkL*sin(PhiLink3/DpRad);
32 JawY = Link3Y+LinkL*cos(PhiLink3/DpRad);
33 BallJawX = JawX+LinkL*sin(PhiJaw/DpRad);
34 BallJawY = JawY+LinkL*cos(PhiJaw/DpRad);
35 .
36 Link2 = oLink2;
37 Link2.Move(Link2X, Link2Y);
38 Link2.LRotate(PhiLink2);
39 .
40 Jaw = oJawOpen;
41 if ((MotionParam > .05) && (MotionParam < 1.85)) Jaw = oJawClosed;
42 Jaw.Move(JawX, JawY);
43 Jaw.LRotate(PhiJaw);
44 .
```

在第 26 行，Link1 的坐标被设置为 Base 的坐标。第 27 和 28 行使用三角函数将 Link1 按角度 PhiLink1 摆动以找到其端点坐标，并设置 Link2X 和 Link2Y 的值作为 Link2 的基点位置。同样，第 29 和 30 行使用 Link2 的端点坐标并确定 Link3X 和 Link3Y 以定位 Link3 的基点。第 31 和 32 行随后将下颌定位在 Link3 的末端。第 33 和 34 行提供了球应定位的位置，使其位于下颌内。

PositionParts 函数中的第 36-38 行是用于定位每个连杆的典型代码。第 36 行将 Link2 设置为等于 oLink2，以恢复连杆的初始垂直方向。第 37 行移动 Link2 将其定位在计算出的末端位置。然后第 38 行调用 LRotate 执行 Link2 围绕其基点的局部旋转，使其达到适当的方向。第 40-43 行以类似方式处理下颌的定位。在此情况下，第 40 和 41 行根据 MotionParam 的值恢复 oJawOpen 或 oJawClosed 配置（两者均为垂直方向）。第 42 行将下颌移动到其计算出的末端位置，第 43 行执行局部旋转以完成方向。图 8.11 对此过程提供了一些洞察。

图 8.11a 显示了如果移除第 38 行的 LRotate 后的机器人外观，图 8.11b 显示了如果排除第 43 行的 LRotate 后的外观。

上述编程处理机器人定义和动画操作。项目提供的基本用户交互包括 Start、Stop 和 Single Step。这些均由简单的函数实现。当菜单栏上的“Start”按钮被点击时，其函数仅启动计时器。OnTimer 函数在每次滴答时将 MotionParam 增加 0.1，如果 MotionParam 超过五，则将其重置为零。之后，OnTimer 通过调用 UpdateAllViews 结束，执行 OnDraw 以重新定位并重新显示机器人。如果用户点击“Stop”，计时器将停止。如果用户在菜单栏上点击“Single Step”，MotionParam 在每次点击时增加 0.1 并调用 UpdateAllViews。

除了控制机器人动画外，还可以使用键盘上的方向键调整窗口中整个图像的位置。
![](img/38091df2d0fa8b61e4b8117934be7c84_338_0.png)
此功能通过使用文档类成员变量 BaseXo 和 BaseYo 实现，这两个变量最初在 OnNewDocument 中定义。所有地板和机器人图像均相对于这些坐标显示（例如，参见表 8.17 的第 12 和 20 行）。这样一来，OnKeyDown 函数响应方向键输入，通过递增 BaseXo（左箭头或右箭头）或递增 BaseYo（上箭头或下箭头）来响应。在方向键按键之后，调用 UpdateAllViews 会在新位置重新绘制整个图像。

### 8.6 练习

- 1. 修改文件夹 Chap8\TwoDPoints 中的 TwoDPoints 项目，使类 C2DPoints 的 Show2DPoint 成员函数可以使用指定颜色显示点。向 Show2DPoint 函数添加一个参数（参见表 8.1），使用变量类型 COLORREF 和新的着色方式，以 COLORREF 变量指定的颜色显示点。适当使用新的 Show2DPoint 函数修改 OnDraw 函数，以实现以下显示：(a) 所有点均为蓝色，(b) 一半点为蓝色，一半点为红色，(c) 使用 rand() 函数和 RGB 函数使所有点呈随机颜色。





2. 修改位于文件夹 Chap8/2_TwoDShapes 中的 TwoDShapes 项目中的形状。将其制作成一个简单的 "L" 形，具有六个顶点点，等长腿长为 100 像素，腿宽为 25 像素。局部原点应位于 "L" 的外角。

3. 开发一个名为 CLShape 的新形状类。与其他形状类类似，它应具有空构造函数、AdjustLShape 函数以及旋转和平移功能。AdjustLShape 函数应接受腿长和腿宽参数。通过以下方式练习你的新类：(a) 在一个允许局部旋转、全局旋转和平移的程序中使用它，类似于 Chap8/2_TwoDShapes 的 TwoDShapes 项目。以及 (b) 创建一个程序，在窗口中放置三个不同的 LShape（一个填充形状，一个线条绘制形状，一个仅用点绘制）。允许通过键盘或菜单栏项旋转和平移形状。

4. 创建并动画化车辆在简单赛道上移动的“顶视图”。使用 CCircle 对象的线条绘制来创建赛道。使用 CRectangle 对象作为车辆车身的顶视图，并使用四个 CRectangle 对象作为轮胎。当然，轮胎应相对于车辆车身正确定位，然后将车辆组件适当地定位在赛道上。当按下向上箭头键时，计时器应开始移动车辆绕赛道行驶。当按下向下箭头键时，车辆应停止并返回其初始位置。

5. 作为考虑 Chap8/5_MiniRobot 中 MiniRobot 项目细节的练习，修改项目以使机器人的操作反转。调整项目中的代码，使机器人从屏幕左侧的黑洞中取回球，并将其放置在屏幕右侧地板上的位置，球会继续向右滚出屏幕。然后机器人应移回左侧，从洞中取回另一个球，以此类推。

## 第 9 章

## 图表、绘图和计算类

在第 8 章中，我们探讨了为 Visual C++/MFC 编程创建自己的类，并演示了将这些类集成到动画程序中的策略。第 8 章的重点是开发用于显示和操作二维几何形状的类。在本章中，我们将类和对象的使用扩展到图表和曲线的表示，并展示如何通过将这些工具集成到示例技术计算中来有效地使用它们。

本章首先通过开发描述图表的类结构（包括轻松将数据绘制到图表上的过程）来开始。必须考虑图表的定位、缩放和绘制问题。使用图表类，可以轻松生成多个图表对象，我们还包含一个处理图表数组的示例。接下来，添加一个文本标签类，使放置和操作文本变得方便，这些文本可用于标记图表以及标记显示上的其他项目。我们回到第 8 章的行星动画，在其中添加一对带标签的图表并在动画过程中连续显示它们。本章最后探讨颜色等高线绘图问题，并开发有助于颜色等高线绘图的类和函数。最后的示例应用我们的等高线绘图工具来表示梁中的典型应力分布。

### 9.1 开发图表和曲线类

绘制图表的能力是计算、分析和执行技术计算的重要组成部分。位于 Chap9/1_Grapher 的项目提供了在面向对象的 Windows 环境中绘制图表的示例。构建并执行 Grapher 程序应生成图 9.1 所示的图表。可以通过单击鼠标左键重新定位图表的左下角，从而轻松地在窗口中定位图表。缩放图表也很容易执行，使用鼠标右键移动图表的右上角，而左下角保持不变。同样，左箭头和右箭头键将图表向左和向右移动，而上箭头和下箭头键重新缩放图表。我们现在将讨论此示例背后的编程。

Grapher 程序依赖于包含在文件 GraphClasses.h 中的一组类，该文件已包含在 Chap9/1_Grapher 项目文件夹中。这种面向对象的绘图方法所采用的策略是将图表及其坐标轴的结构与

![](img/38091df2d0fa8b61e4b8117934be7c84_342_0.png)

图 9.1 调整位置和缩放后的 Grapher 窗口

要绘制到图表上的数据分开。我们同时创建一个用于图表的类（称为 CGraphs）和一个用于可绘制在图表上的曲线的类（称为 CCurves）。这些类共同提供了一组方便的绘图工具。经过适当修改，该方法可用于各种绘图需求。让我们从考虑 CGraphs 类开始讨论类安排，其中声明了以下成员变量：

```
int m_xBP, m_yBP;
int m_xDisplayLength, m_yDisplayLength;
double m_xVarMin, m_xVarMax;
double m_yVarMin, m_yVarMax;
```

成员变量 m_xBP 和 m_yBP 通过指定窗口中将绘制的图表左下角的 x 和 y 窗口坐标来定义图表对象的基位置。这些是通常的窗口坐标（以像素为单位），原点位于窗口的左上角。下一组变量定义要绘制到窗口中的图表大小。x 轴的像素范围由 m_xDisplayLength 给出，y 轴的范围由 m_yDisplayLength 定义。图表的缩放基于下一组成员变量，这些变量定义要在图表上绘制的 x 和 y 范围。x 变量的范围从 m_xVarMin 到 m_xVarMax，y 变量的范围从 m_yVarMin 到 m_yVarMax。请注意，这些是双精度变量。描述用于绘制图表和曲线的画笔的其他变量在需要时在相应的成员函数中定义。

除了上述成员变量外，还提供了以下成员函数来操作 CGraphs 类的对象：

- CGraphs
- AdjustGraph
- ShowGraph
- PlotPoints
- PlotLines
- MoveGraph
- DMoveGraph
- NewUpRightCorner
- StretchGraph

成员函数 CGraphs 是一个空构造函数，而 AdjustGraph 函数实际上用于定义 CGraphs 类的图表对象。ShowGraph 用于在显示上绘制图表坐标轴和标签，PlotPoints 将数据点放置到图表上。同样，PlotLines 用直线连接图表上的数据点。MoveGraph 和 DMoveGraph 通过重置 m_xBP 和 m_yBP 提供在显示上重新定位图表的功能。函数 NewUpRightCorner 和 StretchGraph 允许通过调整成员变量 m_xDisplayLength 和 m_yDisplayLength 来重新缩放图表。在下面的讨论中，我们无法详细描述所有这些函数，但将讨论较重要的函数。当然，你随时可以探索项目文件夹 Chap9/1_Grapher 以查看所有 CGraphs 代码。图表类、函数等均位于文件 GraphClasses.h 中。

CGraphs 成员函数 AdjustGraph 如表 9.1 所示。这是初始化图表对象成员变量的函数。在表 9.1 中，AdjustGraph 的第 05 行和第 06 行从 CPoint 输入参数 DisplayOrigin 设置图表的基位置坐标 m_xBP 和 m_yBP。同样，第 07 行和第 08 行根据 CSize 输入参数 DisplaySize 定义 x 和 y 显示长度。然后，第 09–12 行直接从相应的输入参数设置绘图的 x 和 y 变量范围。

#### 9.1.1 显示图表

由 AdjustGraph 函数定义的 CGraphs 成员变量足以描述图表的基本特征。有了这些信息，就可以在屏幕上显示图表，准备好



#### 表 9.1 GraphClasses.h 中的 AdjustGraph 列表

```cpp
/* This is the Listing of AdjustGraph */
void CGraphs::AdjustGraph (CPoint DisplayOrigin, CSize DisplaySize,
 double xvarmin, double yvarmin, double xvarmax, double yvarmax)
{
 m_xBP = DisplayOrigin.x;
 m_yBP = DisplayOrigin.y;
 m_xDisplayLength = DisplaySize.cx;
 m_yDisplayLength = DisplaySize.cy;
 m_xVarMin = xvarmin;
 m_yVarMin = yvarmin;
 m_xVarMax = xvarmax;
 m_yVarMax = yvarmax;
}
```

可以在其上绘制曲线。基本图形绘制操作由 CGraphs 类的 ShowGraph 函数提供。表 9.2 包含 ShowGraph 函数中图形绘制过程的更重要代码行。在表 9.2 中，设备上下文指针 pDC 作为输入参数在第 02 行由 ShowGraph 接收。第 04–08 行声明多个变量并创建一像素和两像素画笔。然后，使用 pDC，第 09 行选择一像素笔宽，第 10 行将笔移动到图形区域的左下角。第 11–14 行然后使用基位置坐标和 x、y 显示长度的成员变量在图形区域周围绘制一个框。

在第 15 行的 if 语句中，考虑 y 值的范围。如果 y = 0 线位于图形内且需要绘制，第 16 行建立 y 轴的比例尺，第 17 行确定图形中 y = 0 的缩放位置。第 18 和 19 行的语句开始通过在适当位置显示“0”标签，将 y = 0 线放入图形的过程。第 20–23 行然后定义要绘制的线段的起始和结束像素坐标。第 24 行选择较宽的画笔进行绘制，第 25 和 26 行将 y = 0 线绘制到图形中，作为比第 11–14 行的框更粗的线条。类似地，第 28 行的 if 语句检查 x 值的范围，如果需要绘制 x = 0 线，第 29–38 行将绘制并标记它。

#### 表 9.2 GraphClasses.h 中 Show Graph 的部分列表

```cpp
01 /* Partial Listing of Show Graph */
02 void CGraphs::ShowGraph(CDC* pDC)
03 {
04   double xLineStart, yLineStart, xLineEnd; int ex, wye;
05   CPen m_Pen1, m_Pen2; CString buffer;
06   m_Pen1.DeleteObject(); m_Pen2.DeleteObject();
07   m_Pen1.CreatePen(PS_SOLID, 1, RGB(0, 0, 0));
08   m_Pen2.CreatePen(PS_SOLID, 2, RGB(0, 0, 0));
09   pDC->SelectObject(&m_Pen1);
10   pDC->MoveTo(m_xBP, m_yBP);
11   pDC->LineTo(m_xBP + m_xDisplayLength, m_yBP);
12   pDC->LineTo(m_xBP + m_xDisplayLength, m_yBP - m_yDisplayLength);
13   pDC->LineTo(m_xBP, m_yBP - m_yDisplayLength);
14   pDC->LineTo(m_xBP, m_yBP);
15   if ((m_yVarMax > 0) && (m_yVarMin < 0)) {
16   double yScale = m_yDisplayLength / (m_yVarMax - m_yVarMin);
17   double yScaledOrigin = m_yBP - yScale * (0.0 - m_yVarMin);
18   ex = int(m_xBP - 20); wye = int(yScaledOrigin - 10);
19   if (m_yVarMin < 0) pDC->TextOut(ex, wye, L"0");
20   xLineStart = double(m_xBP);
21   yLineStart = yScaledOrigin;
22   xLineEnd = m_xBP + m_xDisplayLength;
23   yLineEnd = yScaledOrigin;
24   pDC->SelectObject(&m_Pen2);
25   pDC->MoveTo(int(xLineStart), int(yLineStart));
26   pDC->LineTo(int(xLineEnd), int(yLineEnd));
27   }
28   if ((m_xVarMax > 0) && (m_xVarMin < 0)) {
29   double xScale = m_xDisplayLength / (m_xVarMax - m_xVarMin);
30   double xScaledOrigin = m_xBP + xScale * (0.0 - m_xVarMin);
31   ex = int(xScaledOrigin - 5); wye = int(m_yBP + 15);
32   if (m_xVarMin < 0) pDC->TextOut(ex, wye, L"0");
33   xLineStart = xScaledOrigin; yLineStart = m_yBP;
34   xLineEnd = xScaledOrigin; yLineEnd = m_yBP - m_yDisplayLength;
35   pDC->SelectObject(&m_Pen2);
36   pDC->MoveTo(int(xLineStart), int(yLineStart));
37   pDC->LineTo(int(xLineEnd), int(yLineEnd));
38   }
39   ex = m_xBP - 20; wye = m_yBP + 15;
40   buffer.Format(L"%6.2f", m_xVarMin);
41   pDC->TextOut(ex, wye, buffer);
42   .
43   .
44   .
```

ShowGraph 函数的最后一部分通过在 x 轴和 y 轴上放置标签来完成图形的显示（尚未绘制任何数据）。作为标记的示例，第 39–41 行使用 m_xVarMin 的值作为 x 轴下限的标签。随后，x 的上限也与 y 轴限制一起显示，最后插入标称标签“x”和“y”以标识坐标轴。图 9.1 的示例图形包含勾勒图形范围的框、x 轴和 y 轴以及基本标签集。

#### 9.1.2 CCurves 类

在前面的章节中，我们描述了 CGraphs 类，并讨论了其成员函数 ShowGraph 作为绘制图形区域和图形坐标轴以及简单标签的一种手段。在本节中，我们将查看一个用于方便处理要绘制到图形上的数据的类。这就是 CCurves 类，其声明如表 9.3 所示。第 04–06 行中的成员变量 m_NumCrvPnts、m_XPlot 和 m_YPlot 存储曲线上的数据点数量，并提供数组来存储每个数据点的 x 和 y 坐标。

#### 表 9.3 GraphClasses.h 中 CCurves 类的列表

```cpp
01 /* This is the class CCurves */
02 class CCurves {
03 public:
04 int m_NumCrvPnts;
05 double m_XPlot[500];
06 double m_YPlot[500];
07 public:
08 CCurves () { }
09 void AdjustCurve (int numpts, double* PtxPlot, double* PtyPlot)
10 {
11 m_NumCrvPnts = numpts;
12 for (int i = 0; i < m_NumCrvPnts; i++) {
13 m_XPlot[i] = *(PtxPlot + i);
14 m_YPlot[i] = *(PtyPlot + i);
15 }
16 }
17 };
```

第 08 行显示空构造函数。表 9.3 中从第 09 行开始的 AdjustCurve 函数用于定义单个曲线对象的成员变量。第 09 行的输入参数包括指向包含 x 和 y 数据点坐标的数组的指针。数据点数量的成员变量 m_NumCrvPnts 在第 11 行根据输入参数设置，第 12–15 行的 for 循环为提供的 x 和 y 坐标设置数组 m_XPlot 和 m_YPlot 的值。

#### 9.1.3 CGraphics 类中的绘图

CGraphics 类包含一个 PlotPoints 函数，用于将数据点直接绘制到图形上。数据点包含在 CCurves 对象中，并绘制到 CGraphics 对象中。CGraphics 的 PlotPoints 函数如表 9.4 所示。第 02 行显示输入参数为指向设备上下文的指针和指向 CCurves 对象的指针。第 04 和 05 行根据当前图形的成员变量值建立 x 轴和 y 轴的比例尺。第 06–15 行的 for 循环然后处理曲线上的每个点。第 07 和 08 行获取每个数据点的 x 和 y 坐标值。然后，第

#### 表 9.4 GraphClasses.h 中 CGraphics::PlotPoints 的列表

```cpp
01 /* This is the Listing of CGraphics::PlotPoints */
02 void CGraphics::PlotPoints(CDC* pDC, CCurves* pCurve)
03 {
04 double xScale = m_XDisplayLength / (m_xVarMax - m_xVarMin);
05 double yScale = m_YDisplayLength / (m_yVarMax - m_yVarMin);
06 for (int i = 0; i < pCurve->m_NumCrvPnts; i++) {
07 double TempX = pCurve->m_XPlot[i];
08 double TempY = pCurve->m_YPlot[i];
09 if ((TempX < m_xVarMax) && (TempX > m_xVarMin) &&
10 TempY < m_yVarMax && (TempY > m_yVarMin)) {
11 int xScaledPoint = int(m_xBP + xScale * (TempX - m_xVarMin));
12 int yScaledPoint = int(m_yBP - yScale * (TempY - m_yVarMin));
13 pDC->SetPixel(xScaledPoint, yScaledPoint, 0);
14 }
15 }
16 }
```

第 09 和 10 行检查点是否位于图形区域内。如果是，第 11 和 12 行相应地对其进行缩放，并相对于图形基位置对其定位。第 13 行然后在适当的数据点位置放置一个像素。for 循环为所有数据点（m_NumCrvPnts）完成执行后，曲线的绘制已完成，且图形区域外的点已被排除。图 9.1 中显示的正弦曲线是由 PlotPoints 函数绘制的。图 9.1 中用实线绘制的三次曲线是使用成员函数 PlotLines 绘制的，该函数也包含在文件 GraphClasses.h 中。这里不予讨论，但其操作与 PlotPoints 函数非常相似。

### 9.2 Grapher 程序的操作

如第 9.1 节中所述，绘制图形的基本工具已在 CGraphs 类和 CCurves 类中提供。文件夹 Chap9J_Grapher 中的 Grapher 程序使用这些类来展示图 9.1 中所示的基本图形作为示例。我们现在将探索 Grapher 中的代码，以了解这些类是如何被使用的。您希望将 Grapher 项目加载到 Visual Studio 开发环境中，以便跟踪下面的讨论。

在类视图窗口中，展开 CGrapherDoc 显示文档类成员变量 Curve1 和 Curve2，它们是 CCurves 类的对象。CGraphs 类的 GraphA 也作为成员变量出现。OnNewDocument 函数如表 9.5 所示，用于定义 Curve1 和 Curve2，以便曲线准备好进行绘图。它还定义图形对象 GraphA，以便它准备好显示曲线。表 9.5 中的第 07 行声明两个数组来保存数据点值，第 08 行设置 Npoints = 100。第 09–12 行的 for 循环然后定义 100 个数据点的 x 和 y 坐标值。第 10 行生成从 x = -250 开始的 100 个 x 值，第 11 行生成作为 x 的正弦函数的 100 个 y 值。在这些数据点


### 表 9.5 GrapherDoc.cpp 中 OnNewDocument 的列表

```
 /* This is the Listing of OnNewDocument */
BOOL CGrapherDoc::OnNewDocument()
{
    if (!CDocument::OnNewDocument()) return FALSE;
    // TODO: add reinitialization code here
    // (SDI documents will reuse this document)
    double xPlot[100], yPlot[100];
    int Npoints = 100;
    for (int i = 0; i < Npoints; i++) {
        xPlot[i] = -250 + 5 * i;
        yPlot[i] = 10. * sin (0.05 * xPlot[i]);
    }
    Curve1.AdjustCurve(Npoints,xPlot,yPlot);
    Npoints = 50;
    for (i = 0; i < Npoints; i++) {
        xPlot[i] = -250 + 10 * i;
        yPlot[i] = pow(xPlot[i], 3) * 1.0e-06;
    }
    Curve2.AdjustCurve(Npoints,xPlot,yPlot);
    double xMin = -400;   double xMax = 400;
    double yMin = -20;    double yMax = 20;
    CPoint Origin(200,300); CSize GraphSize (300,200);
    GraphA.AdjustGraph(Origin, GraphSize, xMin, yMin, xMax, yMax);
    return TRUE;
}
```

已全部生成，第 13 行使用 AdjustCurve 定义 Curve1 的成员变量，使其包含 for 循环生成的数据点。

定义 Curve1 后，第 14 行将 NPoints 重置为 50，第 15–18 行的 for 循环准备另一组数据。第 16 行设置 x 值，同样从 x = -250 开始。第 17 行随后将 y 值设置为 x 的三次函数。执行完 for 循环后，我们得到 50 个表示三次函数的数据点。第 19 行使用 AdjustCurve，使曲线对象 Curve2 包含这些数据。你可能会注意到，Curve1 和 Curve2 已经过缩放，使得每个曲线的 x 和 y 坐标值范围大致相同。OnNewDocument 的其余语句现在用于定义 GraphA，以便适合显示 Curve1 和 Curve2。第 20 行和第 21 行的语句定义了适合包含数据的 x 和 y 范围。第 22 行指定图形的位置和大小。图形的原点将位于通常像素坐标的 (200,300) 处，并且如 GraphSize 所指定，图形区域在 x 方向上将延伸 300 像素，在 y 方向上将延伸 200 像素。Table 9.5 的第 23 行使用 AdjustGraph 以及第 20–22 行的信息来相应地定义 GraphA。

利用可用的 CGraphs 和 CCurves 类，并结合在 OnNewDocument 中对 Curve1、Curve2 和 GraphA 的定义，我们现在可以查看 Table 9.6 中的 OnDraw 代码。这将在显示窗口中启动图形和曲线的绘制。OnDraw 仅包含三行添加的代码。第 07 行使用文档指针 pDoc 为 GraphA 调用 ShowGraph 函数。这将显示图形区域和带标签的坐标轴。第 08 行以 Curve1 的指针作为参数，为 GraphA 调用 PlotPoints 函数。这将 Curve1 数据作为点绘制在 GraphA 上。最后，第 09 行调用 PlotLines 函数，在 GraphA 上绘制 Curve2，其数据点通过直线连接。这组语句在程序启动时将初始图形放置在窗口中。随后，可通过鼠标单击或按方向键来调整图形的大小和位置。

Table 9.7 中的 OnLButtonDown 函数指示如何操作图形。所示代码执行图形的重新定位。第 06 行是此处的关键语句，它为 GraphA 调用 MoveGraph 函数，将其基位置移动到左键单击时接收到的鼠标光标坐标。MoveGraph 函数调整 GraphA 的基位置成员变量。当第 07 行

### 表 9.6 GrapherView.cpp 中 OnDraw 的列表

| 01 | /* This is the Listing of OnDraw */ |
| 02 | void CGrapherView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 |   CGrapherDoc* pDoc = GetDocument(); |
| 05 |   ASSERT_VALID(pDoc); if (!pDoc) return; |
| 06 |   // TODO: add draw code for native data here |
| 07 |   pDoc->GraphA.ShowGraph(pDC); |
| 08 |   pDoc->GraphA.PlotPoints(pDC,&(pDoc->Curve1)); |
| 09 |   pDoc->GraphA.PlotLines(pDC,&(pDoc->Curve2)); |
| 10 | } |

### 表 9.7 GrapherView.cpp 中 OnLButtonDown 的列表

```
/* This is the Listing of OnLButtonDown */
void CGrapherView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CGrapherDoc* pDoc = GetDocument();
    pDoc->GraphA.MoveGraph(point.x,point.y);
    pDoc->UpdateAllViews(NULL);
    CView::OnLButtonDown(nFlags, point);
}
```

执行 UpdateAllViews 函数，OnDraw 函数将被重新执行，并在新位置重新绘制图形。OnRButtonDown 函数的操作方式大致相同，但会调用 NewUpRightCorner 函数来重新缩放图形，同时保持基位置不变。OnKeyDown 函数也以类似方式响应方向键的按键。通过按左或右方向键调用 DMoveGraph 函数来执行水平重新定位。通过响应上或下方向键调用 StretchGraph 函数来执行重新缩放。所有这些函数都在文件 GraphClasses.h 中，可以通过 Grapher 项目的 Class View 进行查看。

### 9.3 使用图形数组

在 9.1 节中介绍并在 9.2 节中应用的 CGraphs 和 CCurves 类，是操作图形或曲线对象系列的便捷工具。文件夹 Chap92_Grapher+ 提供了使用这些工具处理多个图形的示例。如果你构建并执行程序 Grapher+，应该会看到类似于图 9.2 的显示。图 9.2 中的六个图形以不同的 x 和 y 轴比例显示了前一节中的 Curve1 和 Curve2。可以通过程序的下拉菜单栏项来操作这些图形。单击“Display Graphs”允许在显示中单独打开或关闭各个图形。单击“Position Graphs”将生成一个

![](img/38091df2d0fa8b61e4b8117934be7c84_353_0.png)

### 图 9.2 使用 Grapher+ 选择要定位的图形

如图 9.2 所示的下拉菜单，允许选择一个图形进行定位。左键单击会移动所选图形的基位置，右键单击会更改图形的比例和大小。

在 9.1 节中描述的 GraphClasses.h 文件是 Grapher+ 项目的一部分，因此 CGraphs 和 CCurves 类可用。如果你在 Visual C++ 环境中拥有 Grapher+ 并探索其 Class View 窗口，这可以轻松看到。在那里，你可以看到 CGraphs 和 CCurves 类是项目结构的一部分。在下面的讨论中，我们将描述如何使用这些类，为 Grapher+ 程序提供图 9.2 中明显的绘图功能。

让我们先考虑文档类中的成员变量。仔细查看 CGrapher+Doc 的 Class View 窗口，会显示成员变量 Curve1 和 Curve2 为 CCurves 类的对象。名为 Graph 的 CGraphs 类对象数组也已作为成员变量包含在内。Graph 数组维度为 10，因此项目中最多可以处理十个图形。

### 表 9.8 Grapher+Doc.cpp 中 OnNewDocument 的部分列表

```
01 /* This is a Partial Listing of OnNewDocument */
02 BOOL CGrapherDoc::OnNewDocument()
03 {
04 if (!CDocument::OnNewDocument()) return FALSE;
05 // TODO: add reinitialization code here
06 // (SDI documents will reuse this document)
07 .
08 .
09 .
10 CPoint Origin(100,150); CSize GraphSize (150,100);
11 Graph[0].AdjustGraph (Origin, GraphSize, -400, -20, 400, 20);
12 Origin.SetPoint(375, 150);
13 Graph[1].AdjustGraph (Origin, GraphSize, 0, -20, 400, 20);
14 Origin.SetPoint(650, 150);
15 Graph[2].AdjustGraph (Origin, GraphSize, 50, -10, 250, 10);
16 Origin.SetPoint(100, 425); GraphSize.SetSize(150,200);
17 Graph[3].AdjustGraph (Origin, GraphSize, 0, 200, 0, 15);
18 Origin.SetPoint(375, 425);
19 Graph[4].AdjustGraph (Origin, GraphSize, -250, -20, -50, 20);
20 Origin.SetPoint(650, 425);
21 Graph[5].AdjustGraph (Origin, GraphSize, -200, -12, -100, -4);
22 return TRUE;
23 }
```

Table 9.8 显示了 Grapher+ 的 OnNewDocument 函数的大部分内容。它用于为项目定义曲线和图形，就像原始 Grapher 项目一样。Table 9.8 中第 07–09 行显示的三个“点”表示 Curve1（正弦曲线）和 Curve2（三次曲线）的定义，与之前在 Table 9.5 中展示的完全相同。在 Table 9.8 的其余部分，第 10–21 行定义了图 9.2 中看到的六个图形。第 10 行和第 11 行定义 Graph[0]，准备将其放置在窗口的左上角。同样，第 12–15 行定义 Graph[1] 和 Graph[2] 以填充顶部图形行。然后，第 16–21 行创建将放置在底部行的三个图形。

所有图形均由视图类中的 OnDraw 绘制，代码如 Table 9.9 所示。这里第 07–13 行的 for 循环遍历每个图形。第 09 行绘制图形区域、坐标轴和标签




表 9.9 Grapher+View.cpp 中 OnDraw 的清单

```cpp
/* This is the Listing of OnDraw #*/
void CGrapherView::OnDraw(CDC* pDC)
{
    CGrapherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); if(pDoc)return;
    // TODO: add draw code for native data here
    for (int i = 0; i < 6; i++)
    if (m_DisplayGraph[i]=="Yes") {
    pDoc->Graph[i].ShowGraph(pDC);
    pDoc->Graph[i].PlotPoints(pDC,&(pDoc->Curve1));
    pDoc->Graph[i].PlotLines(pDC,&(pDoc->Curve2));
    }
}
}
}
```

到窗口中。第 10 行和第 11 行随后分别绘制 Curve1 和 Curve2。for 循环完成后，所有六个图表都会显示。当然，任何单个图表的显示都取决于第 08 行的 if 语句是否满足。数组 m_DisplayGraph 是视图类的成员变量，其每个条目在构造函数 CGrapherView 中最初都设置为“是”，以便程序启动时显示所有图表。

可以通过单击菜单栏项“显示图表”，然后在弹出的下拉菜单中单击要移除的图表编号来关闭单个图表。这些操作会将相应的 m_DisplayGraph 条目设置为“否”并重新执行 OnDraw。函数 OnDisplayGraph1 在表 9.10 中作为示例显示。在这里，你可以看到第 06–08 行只是在切换 m_DisplayGraph[0] 的“是”和“否”值。第 08 行执行 UpdateAllViews 以重绘窗口。这样一来，反复单击“显示图表 > 图表 1”就会在显示中打开和关闭第一个图表。切换其他图表显示的程序代码非常相似。

Grapher+ 中单个图表的重新定位通过视图类成员变量 m_PositioningGraph 来控制。该变量在构造函数 CGrapherView 中初始化为零，以允许定位图 9.2 中的第一个图表。可以通过单击菜单项 **定位图表** 然后单击下拉菜单条目来更改它。相应图表的事件处理函数只是将 m_PositioningGraph 设置为要定位的图表的值。然后，通过左键单击，鼠标函数 OnLButtonDown 中的代码应用 MoveGraph 来重新定位图表。同样，通过右键单击，OnRButtonDown 使用 NewUpRightCorner 来重新缩放图表。

### 9.4 向行星模拟添加图表和文本

本节将第 9.1 节和第 9.3 节中描述的图表功能与第 8 章的行星动画相结合。我们还开发了类 CTextBoxes，作为操作和显示文本标签的便捷方法。本节的示例程序位于文件夹 _Chap9_3_GTPlanets_ 中。该程序与第 8.4 节的 Planets 项目非常相似，只是在左上角和右上角添加了一对图表以及几个文本标签。图 9.3 显示了 GTPlanets 模拟的程序窗口，此时地球绕太阳运行了两个模拟公转周期（720 度）。第一个图表绘制了两个公转周期期间金星与地球之间的距离，第二个图表绘制了水星与地球之间的距离。动画周期已调整为在地球运行两个公转周期后结束并重置行星。

![](img/38091df2d0fa8b61e4b8117934be7c84_357_0.png)

图 9.3 动画周期后的 GTPlanets 窗口

#### 9.4.1 类 CTextBoxes

类 CTextBoxes 已被开发为在程序执行期间放置和移动文本标签的简单方法。在图 9.3 中，文本框对象被用作补充图表标签、动画标签以及用于标识距离单位。类 CTextBoxes 已添加到包含 CCurves 和 CGraphs 类的文件中，并在 GTPlanets 项目中将该文件重命名为 GraphTxtClasses.h。可以在 GTPlanets 的类视图窗口中看到类 CTextBoxes。其包含函数的声明如表 9.11 所示。表 9.11 第 03 行和第 04 行中的成员变量包括用于保存文本字符串的 CString 变量 m_Text 以及用于定位文本的整型变量 m_TextX 和 m_TextY。第 06 行有一个空构造函数。第 07–11 行的 AdjustTextBox 函数用于定义文本框对象的字符串 m_Text 及其初始位置 m_TextX 和 m_TextY。随后，可以通过其 Move 函数（如第 12–15 行所示）或函数 DMove（第 16–19 行）移动文本框。第 20–22 行的 ShowTextBox 函数通过调用第 21 行中的标准 TextOut 函数来显示文本。CTextBoxes 是一个非常简单的类，但它为定义、定位和显示文本标签以及文本标签数组提供了一种便捷的方法。

表 9.11 来自 GraphTxtClasses.h 的 CTextBoxes 声明

```cpp
/* This is the Declaration of CTextBoxes */
class CTextBoxes {
CString m_Text;
int m_TextX, m_TextY;
public:
CTextBoxes::CTextBoxes(){};
void CTextBoxes::AdjustTextBox (int textx, int texty, CString textin) {
m_TextX = textx;
m_TextY= texty;
m_Text = textin;
}
void CTextBoxes::Move (int Mvx, int Mvy) {
m_TextX = Mvx;
m_TextY = Mvy;
}
void CTextBoxes::DMove (int DMvx, int DMvy) {
m_TextX += DMvx;
m_TextY += DMvy;
}
void CTextBoxes::ShowTextBox(CDC* pDC) {
pDC->TextOut(m_TextX, m_TextY, m_Text);
}
};
```

#### 9.4.2 修改行星模拟

将文件 GraphTxtClasses.h 添加到行星模拟中，使得类 CCurves、CGraphs 和 CTextBoxes 在项目中均可用。在 GTPlanets 项目文件夹 Chap93_GTPlanets 中，通过浏览其类视图窗口可以轻易看出这一点。添加的类的所有成员变量和函数均可通过类视图查看。现在让我们看看如何使用这些新工具来结合动画、图表绘制和标注。

第一步是考虑文档类中使用的额外成员变量。可以通过在类视图窗口中展开 CGTPlanetsDoc 来查看这些变量。我们为两个图表添加了成员变量 GraphA 和 GraphB，为要绘制的曲线添加了 Curve1 和 Curve2。你会发现 Curve1 承载地球到金星的距离数据，Curve2 承载地球到水星的数据。对于标注，我们使用一个名为 Label 的文本框数组，活动文本框的数量为 NumLabels。新成员变量 m_DistanceScale 使行星的距离比例尺可在任何文档类函数中使用。

所有新成员变量均在 GTPlanets 的 OnNewDocument 函数中初始化，如表 9.12 所示。在此函数中，第 07–09 行的“省略号”代表了原始太阳系成员变量的准备工作，如前面在表 8.11 的 OnNewDocument 函数中为基本行星模拟所示。请记住，显示是以窗口为中心的，并使用 OnSize 函数将太阳和行星放置在中心。从表 9.12 的第 10 行开始，初始化图表和文本变量。第 10–13 行定义 GraphA，而 GraphB 在第 14 和第 15 行中定义。GraphA 的位置靠近窗口左上角，其像素坐标在第 12 行相对于窗口原点给出。

表 9.12 来自 GTPlanetsDoc.cpp 的 OnNewDocument 清单

```cpp
/* This is a Partial Listing of OnNewDocument */
BOOL CGTPlanetsDoc::OnNewDocument()
{
if (!CDocument::OnNewDocument()) return FALSE;
// TODO: add reinitialization code here
// (SDI documents will reuse this document)
..
..
..
double xMin=0; double xMax=720;
double yMin=0; double yMax=400;
CPoint OriginA(100,100); CPoint SizeA(100,75);
GraphA.AdjustGraph (OriginA, SizeA, xMin, yMin, xMax, yMax);
CPoint OriginB (0,0); CPoint SizeB (100,75);
```




#### 表 9.12（续）

| 15 | GraphB.AdjustGraph(OriginB, SizeB, xMin, yMin, xMax, yMax); |
| 16 | double InitialXs[500] = {0}; double InitialYs[500] = {0}; |
| 17 | Curve1.AdjustCurve(InitialXs, InitialYs); |
| 18 | Curve2.AdjustCurve(0, InitialXs, InitialYs); |
| 19 | NumLabels = 10; |
| 20 | Label[0].AdjustTextBox(110,137, L"Earth Position, deg"); |
| 21 | Label[1].AdjustTextBox(15.45, L"Distance"); |
| 22 | Label[2].AdjustTextBox(25.60, L"To Venus"); |
| 23 | Label[3].AdjustTextBox(0.0, L"Sun"); |
| 24 | Label[4].AdjustTextBox(0.0, L"Earth Position, deg"); |
| 25 | Label[5].AdjustTextBox(0.0, L"Distance"); |
| 26 | Label[6].AdjustTextBox(0.0, L"to Mercury"); |
| 27 | Label[7].AdjustTextBox(0.0, L"Earth and Moon"); |
| 28 | Label[8].AdjustTextBox(0.0, L"Distances in"); |
| 29 | Label[9].AdjustTextBox(0,0, L"millions of kilometers"); |
| 30 | return TRUE; |
| 31 | } |

但是，GraphB 旨在出现在窗口的右上角。其坐标取决于窗口大小，并在绘制图表之前专门在函数 PositionBodiesEtc 中设置。在第 14 行和第 15 行，其位置暂时设置为 (0,0)。第 16–18 行初始化 Curve1 和 Curve2。在第 19 行，NumLabels 被设置为 10，用于程序中使用的十个文本标签。第 20–29 行随后初始化标签。Label[0]–Label[2] 在第 20–22 行中初始化，并用于标记 GraphA，这些标签直接以像素坐标定位。所有其他标签的位置取决于窗口大小（就像 GraphB 位置和太阳系一样）。它们在显示之前在函数 PositionBodiesEtc 中设置。目前，OnNewDocument 的第 23–29 行将这些初始标签位置设置为 (0,0)。

在程序启动期间，OnNewDocument 完成后，GTPlanets 的 OnDraw 函数会执行，以在程序窗口中放置初始显示，并且在窗口调整发生时也会执行。此外，与原始行星模拟一样，OnDraw 函数在动画的每个阶段都会执行，每当动画时钟的一个滴答激活 OnTimer 时。OnDraw 的第一个操作（如您将在表 9.14 中看到）是调用文档类函数 PositionBodiesEtc，其中计算新的天体位置，并确定图表和标签位置。表 9.13 显示了函数 PositionBodiesEtc。该函数首先定位太阳系天体，与表 8.13 中的原始 PositionBodies 函数完全相同，这由表 9.13 中 PositionBodiesEtc 的第 04–06 行所示的省略号表示。

#### 表 9.13 来自 GTPlanetsDoc.cpp 的 PositionBodiesEtc 列表

```
01 /* This is a Partial Listing of PositionBodiesEtc */
02 void CGTPlanetsDoc::PositionBodiesEtc(int CenterX, int CenterY)
03 {
04 .
05 .
06 .
07 double Distance=(Earth.m_xBP-Venus.m_xBP)*(Earth.m_xBP-Venus.m_xBP)
08 + (Earth.m_yBP-Venus.m_yBP)*(Earth.m_yBP-Venus.m_yBP);
09 Distance = sqrt(Distance)/m_DistanceScale;
10 Curve1.m_YPlot(Curve1.m_NumCrvPts) = Distance;
11 Curve1.m_XPlot(Curve1.m_NumCrvPts) = PhiEarth;
12 Curve1.m_NumCrvPts++;
13 Distance=(Earth.m_xBP-Mercury.m_xBP)*(Earth.m_xBP-Mercury.m_xBP)
14 + (Earth.m_yBP-Mercury.m_yBP)*(Earth.m_yBP-Mercury.m_yBP);
15 Distance = sqrt(Distance)/m_DistanceScale;
16 Curve2.m_XPlot(Curve2.m_NumCrvPts) = PhiEarth;
17 Curve2.m_YPlot(Curve2.m_NumCrvPts) = Distance;
18 Curve2.m_NumCrvPts++;
19 GraphB.MoveGraph (2*CenterX - 150, 100);
20 Label[3].Move(int(Sun.m_xBP - 50), int(Sun.m_yBP + 30));
21 Label[4].Move(2*CenterX - 140, 137);
22 Label[5].Move(2*CenterX - 250, 45);
23 Label[6].Move(2*CenterX - 240, 60);
24 Label[7].Move(int(Earth.m_xBP - 25), int(Earth.m_yBP + 45));
25 if(Earth.m_yBP > CenterY)
26 Label[7].Move(int(Earth.m_xBP-25), int(Earth.m_yBP-60));
27 Label[8].Move(30, 2*CenterY - 45);
28 Label[9].Move(50, 2*CenterY - 30);
29 }
```

第 07–18 行在动画的每个步骤中更新 Curve1 和 Curve2。第 07–09 行计算金星和地球之间的距离，第 10 行和第 11 行在当前地球位置设置 Curve1 的 x 和 y 值（请记住，行星的逆时针旋转要求 PhiEarth 取负值）。有了新点后，第 12 行递增 Curve1 中的点数。第 13–18 行以同样的方式计算水星到地球的距离并更新 Curve2 数据。函数 PositionBodiesEtc 的其余部分处理图表和标签定位。当前窗口中心的像素坐标（CenterX 和 CenterY）作为参数传递给 PositionBodiesEtc，如表 9.13 的第 02 行所示。在第 19 行，MoveGraph 函数应用于 GraphB 以使用 CenterX 变量更改其坐标。该语句将 GraphB 的原点定位在距窗口右侧 150 像素、距顶部向下 100 像素处。第 20 行将 Label[3]（“太阳”标签）定位在太阳的左下方。第 21–23 行控制 GraphB 标签的定位，并使用文本的 Move 函数将它们相对于 GraphB 适当定位。第 24–26 行定位跟随地球和月球运动的标签。最后，第 27 行和第 28 行在窗口左下角放置关于单位的信息注释。

GTPlanets 的 OnDraw 函数相对简单。如表 9.14 所示，它用于显示当前文档数据反映的行星模拟。如前所述，其在第 07 行的第一个操作是调用上面的 PositionBodiesEtc 函数，以更新模拟状态以及对象、标签等的位置。第 08 行和第 09 行显示 GraphA 并在其上放置 Curve1。第 10 行和第 11 行将 Curve2 数据绘制到 GraphB 上。然后，第 12–15 行的 for 循环将 Label 数组放置在显示上。OnDraw 中的最后几行代码在表 9.14 中由第 16–18 行的省略号表示。这段代码将太阳、行星和

#### 表 9.14 来自 GTPlanetsView.cpp 的 OnDraw 列表

```
01 /* This is a Partial Listing of OnDraw */
02 void CGTPlanetsView::OnDraw(CDC* pDC)
03 {
04 CGTPlanetsDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if(!pDoc)return;
06 // TODO: add draw code for native data here
07 pDoc->PositionBodiesEtc(m_CenterX, m_CenterY);
08 pDoc->GraphA.ShowGraph(pDC);
09 pDoc->GraphA.PlotPoints(pDC, &pDoc->Curve1);
10 pDoc->GraphB.ShowGraph(pDC);
```

#### 表 9.14（续）

```
11 pDoc->GraphB.PlotPoints(pDC, &(pDoc->Curve2));
12 for(int i = 0; i<pDoc->NumLabels ; i++)
13 {
14 pDoc->Label[i].ShowTextBox(pDC);
15 }
16 .
17 .
18 .
19 }
```

月球放入窗口中，这与表 8.12 中的原始 OnDraw 函数所示完全相同。请注意，我们在新的 OnDraw 函数中特意先绘制了图表和标签。这样一来，动画行星会在图表之后绘制到显示中，这样标签已经就位且不会遮挡行星。

### 9.5 颜色等值线绘制

计算机图形学为许多不同的应用提供了方便地可视化数据和信息的能力。颜色等值线图是赋予数值数据生命力的最流行方法之一

![](img/38091df2d0fa8b61e4b8117934be7c84_363_0.png)

图 9.4 颜色等值线图示例

并且是有效使用彩色计算机图形学的重要示例。在本节中，我们将通过扩展在第 8 章和第 9 章中开发的面向对象方法，介绍开发颜色等值线图的策略。我们的颜色绘制示例程序如图 9.4 所示，可在文件夹 Chap94_ColorPlot 中找到。您可以构建并运行程序 ColorPlot 以查看图 9.4 的显示结果。两个图中显示的图表适用于简单的代数函数

```
F(x, y) = |x| + |y|
```

在这些图中，F 的值已从其最小值缩放到最大值，并且颜色已从图中出现的最小 F 值的深蓝色分配到最大 F 值的深红色。绘制图表时，图中每个 x 和 y 位置都会显示相应的颜色。如您将在本节后面看到，左侧图表在显示图表范围内 F 的值范围时使用了一百种不同的颜色，而右侧图表仅使用八种不同的颜色来表示相同 x 和 y 范围内的 F。

我们对颜色绘制过程的讨论将从下面开始，描述一种使用名为 CArrays 的新类来存储要在图表上绘制的值的数据的方法，该类包含在第 9.4 节中介绍的文件 GraphTxtClasses.h 中。我们还向在第 9.1 节中首次介绍和应用的类 CGraphs 添加了两个新函数。这些新函数中的第一个称为 ColorInterp，它提供了一种颜色插值方法，用于按参数值的比例指定 RGB 颜色值。第二个新函数称为 ColorPlot。它使用颜色插值函数和存储的数组数据来创建颜色等值线图。

#### 9.5.1 存储数组数据

在第 9.1 节中，我们介绍了 CCurves 类，以提供一种面向对象的方法来存储和处理要在图表上绘制的曲线。在本节中，我们描述了类 CArrays，它允许

用于颜色轮廓图绘制的数据应易于获取。表 9.15 显示了 CArrays 类的声明，其中我们提供成员变量来存储显示颜色轮廓图所需的各种值，包括一个二维数据数组。表 9.15 中的第 04 行声明了浮点数组 m_PlotMatrix，以提供由颜色图表示的二维值数组（请注意此处提供的最大尺寸为 100x100）。由于此绘图的精度要求有限，可以使用 float 类型代替 double。第 05 行声明 m_NumRows 和 m_NumCols 以描述用于绘图的数组 m_PlotMatrix 的大小。在第 06 行中，数组覆盖的 x 和 y 范围通过成员变量 m_xMin、m_xMax、m_yMin 和 m_yMax 来描述。第 07 行声明 m_MatrixMin 和 m_MatrixMax 作为成员变量，分别表示 m_PlotMatrix 中包含的所有数据的最小值和最大值。这些最小值和最大值用于将数组中的条目缩放到颜色图中将使用的颜色范围。

第 08 行为 CArrays 类提供一个空构造函数。第 09–24 行中显示的成员函数 AdjustArray 用于使用第 09 和 10 行中的参数列表来定义 CArrays 类对象的成员变量。在参数列表中，指针 PArray 将数组地址传递给函数，以便可以为当前数据定义 m_PlotMatrix。成员变量的定义从第 12–14 行开始，其中为数组设置大小和范围变量。第 15 行显示将 m_MatrixMin 和 m_MatrixMax 初始化为任意极值。然后，第 16–24 行中的嵌套 for 循环使用通过指针 PArray 可访问的数组输入数据。在 for 循环执行时，第 18 行填充 m_PlotMatrix[i][j] 的值。在每个步骤中，第 20 和 21 行将矩阵中的条目与 m_MatrixMin 和 m_MatrixMax 的当前值进行比较，以便在循环执行完成时，这些成员变量将包含数组的极值。

#### 9.5.2 定量使用颜色

开发颜色轮廓图的关键步骤是对要绘制的参数进行“着色”。该图通过在特定图形位置对应的 x,y 坐标处显示适当颜色的像素来建立。CArrays 类的 m_PlotMatrix 中提供了函数值 F(x,y)，成员变量 m_MatrixMin 和 m_MatrixMax 指示数组中 F(x,y) 的完整范围。提供覆盖值范围的参数的一种便捷方法是缩放数组中的条目，使参数值为零对应 m_MatrixMin，参数值为一对应 m_MatrixMax。然后，每个 F(x,y) 值都会缩放到零到一之间的参数值。现在，让我们来看看为每个参数值定义适当颜色的策略。

如前几章多次所述，可以通过在 RGB 格式中提供红、绿、蓝分量的值来指定颜色。参数的着色可以通过在每个参数值处定义红、绿、蓝分量来实现。当然，这可以有多种方法。图 9.5 所示的方法颇具代表性。在此图中，红、绿、蓝分量由一系列点描述，并在点之间执行线性插值。图 9.5 中的第一个图显示，对于较小的参数值，红色 RGB 分量为零，从 0.5 开始红色分量增长。当参数趋近于 1 时，红色分量再次减少以接近深红色。第二个图显示绿色 RGB 分量，其峰值

![](img/38091df2d0fa8b61e4b8117934be7c84_367_0.png)

![](img/38091df2d0fa8b61e4b8117934be7c84_367_1.png)

![](img/38091df2d0fa8b61e4b8117934be7c84_367_2.png)

#### 图 9.5 RGB 分量与参数值

参数值在 0.5 范围内，并关于该点对称。最后，图 9.5 底部的图显示蓝色 RGB 分量，对于参数值为零时起始为深蓝色，增加到亮蓝色，然后在 0.5 处降至零。蓝色值是红色值的镜像。

在任何参数值下，RGB 颜色结果都是三个图的组合。总体效果近似于在零到一的参数范围内从蓝色到绿色再到黄色、橙色和红色的颜色谱扫描。图 9.5 的 RGB 模式由 CGraphics 类的成员函数 ColorInterp 执行，如表 9.16 所示。表 9.16 中第 02 行的此函数参数列表接受参数值 Param 和颜色数量 NColors。然后它返回一个 COLORREF 变量，其中包含参数的着色表示。ColorInterp 函数的第 06–08 行定义控制线性颜色插值的向量。

#### 表 9.16 GraphTextClasses.h 中的 CGraphics::ColorInterp 列表

```
01 /* This is a listing of the function CGraphics::ColorInterp */
02 COLORREF CGraphics::ColorInterp(double Param, int NColors)
03 {
04     double RedValue, GreenValue, BlueValue;
05     COLORREF Color;
06     double Red[7] = { 0, 0, 0, 0, 225, 255, 125};
07     double Green[7] = { 0, 0, 255, 255, 255, 0, 0};
08     double Blue [7] = {125, 255, 225, 0, 0, 0, 0};
09     double Break[7] = { 0, 0.20, 0.40, 0.50, 0.60, 0.80, 1.0};
10     if (Param >=1.0) Param = 0.999;
11     Param = int(NColors*Param/double(NColors) + 5/double(NColors));
12     for (int i = 0; i < 6; i++)
13     if (Param >= Break[i] && Param <= Break[i+1] )
14     double BrkLth = Break[i+1]-Break[i];
15     RedValue = Red[i] + (Red[i+1]-Red[i]) * (Param-Break[i]) / BrkLth;
16     GreenValue = Green[i] + (Green[i+1]-Green[i]) * (Param-Break[i]) / BrkLth;
17     BlueValue = Blue[i] + (Blue[i+1] - Blue[i]) * (Param - Break[i]) / BrkLth;
18     }
19     }
20     Color = RGB (RedValue, GreenValue, BlueValue);
21     return (Color);
22 }
```

插值。该插值对应于图 9.5 中数据点显示的 RGB 值。但是，当然，这种插值是一种灵活的安排，可以调整以实现任何特定效果。第 09 行定义插值的参数“断点”，再次对应于图 9.5 的图表。在 ColorInterp 中，已为着色过程使用离散数量的颜色（由 NColors 指示）做了规定。第 11 行是通过相应调整 Param 的值来提供此功能的关键。第 11 行方程中的第一项标识特定颜色带开头处的参数值。第 11 行中的第二项随后将 Param 的值调整到颜色带的中心。如果 NColors 的值较大，颜色分布将看起来基本连续，如图 9.4 左侧所示（NColors = 100）。

如果 NColors 的值较小，颜色将以带状出现，如图 9.4 右侧所示（NColors = 8）。ColorInterp 中第 12–19 行的 for 循环实际上对调整后的 Param 值执行颜色插值。在此循环中，第 13 行的 if 语句标识每个 Param 值的活动插值区域，插值后的红、绿、蓝分量在第 15–17 行中适当设置。COLORREF 变量 Color 在第 05 行中声明。for 循环末尾第 20 行中的 RGB 函数基于插值的颜色分量设置 Color 的值。第 21 行随后将 Color 作为 ColorInterp 函数的输出返回。

#### 9.5.3 颜色绘图函数

在第 9.5.1 节和第 9.5.2 节中，我们介绍了 CArrays 类和函数 ColorInterp。我们现在将讨论 CGgraphs 类的函数 ColorPlot，它利用 CArrays 和 ColorInterp 将颜色轮廓图实际放置在显示上。ColorPlot 是 CGgraphs 类的成员，当它作用于 CGgraphs 对象时，可使用图形对象的成员变量来适当缩放和定位图。表 9.17 提供了 ColorPlot 函数的列表。第 02 行中的参数列表显示，它将接收一个指向显示上下文的指针以告知其在哪里绘图，一个指向对象的指针


#### 表 9.17 来自 GraphTextClasses.h 的 CGraphics::ColorPlot 列表

```
01 /* This is a listing of the function CGraphics::ColorPlot */
02 void CGraphics::ColorPlot(CDC *pDC, CArrays *pArray, int NumColors)
03 {
04     double xScale=m_XDisplayLength/(m_xVarMax-m_xVarMin);
05     double yScale=m_YDisplayLength/(m_yVarMax-m_yVarMin);
06     double xInc = (pArray->m_xMax - pArray->m_xMin)/(pArray->m_NumCols-1);
07     double yInc = (pArray->m_yMax - pArray->m_yMin)/(pArray->m_NumRows-1);
08     double xLL = pArray->m_xMin;
09     double yLL = pArray->m_yMin;
10     double xUR = xLL + xInc;
11     double yUR = yLL + yInc;
12     int i, j;
13     double AverageFunc, NormAverageFunc;
14     double FuncMin = pArray->m_MatrixMin;
15     double FuncRange = pArray->m_MatrixMax - pArray->m_MatrixMin;
16     COLORREF SaveBkColor = pDC->GetBkColor();
17     for(i=0;i<pArray->m_NumRows-1;i++) {
18         for (j=0;j<pArray->m_NumCols-1;j++) {
19             int ScaledLL = m_xBP + int(xScale*(xLL - m_xVarMin));
20             int ScaledLR = m_xBP + int(xScale*(xUR - m_xVarMin));
21             int ScaledUR = m_xBP + int(xScale*(xUR - m_xVarMin));
22             int ScaledUR = m_xBP + int(xScale*(xUR - m_xVarMin));
23             AverageFunc = (pArray->m_Matrix[i][j] + pArray->m_Matrix[i][j+1]
24             + pArray->m_Matrix[i+1][j] + pArray->m_Matrix[i+1][j+1])/4.;
25             NormAverageFunc = (AverageFunc - FuncMin)/FuncRange;
26             COLORREF BoxColor = ColorInterp(NormAverageFunc, NumColors);
27             if ((xLL+xInc/2.>=m_xVarMin)&&(xUR - xInc/2.<m_xVarMax)&&)
28             (yLL+yInc/2.>=m_yVarMin)&&(yUR - yInc/2.<m_yVarMax)) {
29             pDC->FillSolidRect(CRect (ScaledLL,ScaledUR, ScaledLR, ScaledUR,
30             ScaledLL),BoxColor);
31             }
32             xLL+=xInc;
33             xUR+=xInc;
34             }
35             xLL = pArray->m_xMin;
36             xUR = xLL + xInc;
37             yLL += yInc;
38             yUR += yInc;
39             }
40             pDC->SetBkColor(SaveBkColor);
41             }
```

CArrays 类用于告知其绘制什么内容，NumColors 输入用于指示在图中使用多少种颜色。函数从第 04 行和第 05 行开始，其中根据显示长度以及 x 和 y 范围的成员变量，为 x 轴和 y 轴设置缩放变量。

彩色等值线图由许多小矩形组成，每个小矩形均根据数组中 x 和 y 值的范围以及所包含的列数和行数，从 CArrays 成员变量单独计算得出。第 6 行和第 7 行定义将放置在图上的小矩形的大小。第 08–11 行定义第一个矩形，其中 xLL 和 yLL 指示矩形的左下角。右上角对应 xUR 和 yUR。第 14 行和第 15 行从参数列表开发的 CArrays 对象的成员变量中提取最小函数值和函数范围。第 16 行保存显示的当前背景颜色，以便在函数结束时恢复。这是必要的，因为用于矩形绘制的 MFC FillSolidRect 函数会更改背景颜色。

第 17–39 行的嵌套 for 循环遍历数组的所有行和列，在每个步骤放置一个彩色矩形。第 19–22 行缩放矩形的左下角和右上角坐标，并加上图的基点坐标，使得 ScaledxLL 和 ScaledyLL 成为矩形左下角的像素坐标。同样，ScaledxUR 和 ScaledyUR 是右上角的像素坐标。第 23 行和第 24 行对矩形角处的函数值求平均，第 25 行将函数值相对于最小函数值和数组中函数范围进行归一化。请注意，NormAverageFunc 将介于零和一之间。这正是我们想要着色的参数。

着色操作在第 26 行执行，其中调用 ColorInterp 函数，BoxColor 成为插值的 RGB 颜色。第 27 行和第 28 行的 if 语句检查缩放后的矩形是否位于图内。如果是，则使用 MFC 函数 FillSolidRect 以适当颜色填充矩形，该函数在第 29 行和第 30 行调用。第 32 行和第 33 行在内部 for 循环遍历数组时递增 xLL 和 xUR。在内部循环结束时，第 35 行和第 36 行将 xLL 和 xUR 重置回第一列，第 37 行和第 38 行递增 yLL 和 yUR 以移动到下一行。两个循环执行完毕后，彩色等值线图已绘制完成。第 40 行随后重置显示的原始背景颜色。

#### 9.5.4 使用绘图工具

创建彩色等值线图所需的工具现已就绪。本节应用 CArrays 类和 CGraphics 类的新增内容来创建我们在图 9.4 中展示的图表。我们在 OnNewDocument 函数中使用这些工具，其中成员变量 m_Array1、m_GraphA 和 m_GraphB 是文档类的一部分。这些将在绘图过程中使用，其中 m_Array1 是 CArrays 类的对象，将在 m_GraphA 和 m_GraphB（均为 CGraphics 类的对象）上绘制。OnNewDocument 的列表如表 9.18 所示。OnNewDocument 中的第 07 行语句使用整数常量 NumYs（行数）和 NumXs（列数）声明数组大小。第 08 行随后使用这些常量声明二维数组 Matrix（float 类型），该数组将用于创建 m_Array1。数组中 x 和 y 变量的上下限在第 09 行和第 10 行指定。

第 11 行在数组的最小坐标处初始化 Ax 和 Ay。这些构成了生成要插入数组的函数值的基础。然后，第 12 行和第 13 行计算 AxInc 和 AyInc 的值，以便在填充数组时递增 Ax 和 Ay。第 14–21 行的嵌套 for 循环遍历每一行和每一列，计算并将函数值插入数组。第 15 行在每个新行开始时将 Ax 重置为其最小值。从第 16 行开始的内部 for 循环遍历各行。第 17 行通过对 x 和 y 求绝对值之和来设置 Matrix 中条目的值。请回顾，这是我们在图 9.4 中使用的 F(x,y) 方程。当然，此处也可以出现更复杂的计算或对函数的调用。

#### 表 9.18 来自 ColorPlotDoc.cpp 的 OnNewDocument 列表

```
01 /* This is a listing of the function OnNewDocument */
02 BOOL CColorPlotDoc::OnNewDocument()
03 {
04   if (!CDocument::OnNewDocument()) return FALSE;
05   // TODO: add reinitialization code here
06   // (SDI documents will reuse this document)
07   const int NumYs = 100;   const int NumXs = 100;
08   float Matrix[NumYs][NumXs];
09   double AxMin=-200;   double AxMax=200;
10   double AyMin=-200;   double AyMax=200;
11   double Ax = AxMin;   double Ay = AyMin;
12   double AxInc = (AxMax-AxMin)/(NumXs-1);
13   double AyInc = (AyMax-AyMin)/(NumYs-1);
14   for (int i=0;i<NumYs;i++) {
15     Ax = AxMin;
16     for (int j=0;j<NumXs;j++) {
17       Matrix[i][j] = float(fabs(Ax)+fabs(Ay));
18       Ax = Ax + AxInc;
19     }
20     Ay = Ay + AyInc;
21   }
22   m_Array1.AdjustArray(NumYs,NumXs,AxMin,AyMin,
23     AxMax,AyMax,Matrix[0]);
24   CPoint Origin(100,275);
25   CSize GraphSize(225,225);
26   m_GraphA.AdjustArray(Origin, GraphSize, AxMin,
27     AyMin, AxMax, AyMax);
28   m_GraphB.AdjustArray(Origin, GraphSize, AxMin,
29     AyMin, AxMax, AyMax);
30   m_GraphB.MoveGraph(450,275);
31   return TRUE;
32 }
```

第 18 行递增 Ax 以遍历行，第 20 行在外部循环结束时递增 Ay 以移动到下一行。在第 21 行循环结束后，Matrix 已填充并准备传递给 m_Array1。这是在第 22 行和第 23 行中完成的，其中调用 AdjustArray 函数。它定义 x 和 y 方向的大小和范围，并传递 Matrix[0]，即矩阵的指针。





#### 表 9.19 ColorPlotView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw */
02 void CColorPlotView::OnDraw(CDC* pDC)
03 {
04     CColorPlotDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); if(!pDoc)return;
06     //TODO: add draw code for native data here
07     pDoc->FillWindow(pDC);
08 }
```

程序要绘制的图形描述显示在第 24 行至第 29 行。第 24 行声明一个 CPoint 对象作为图形原点，并将图形定位到窗口左侧。第 25 行声明一个 CSize 对象以定义图形大小为 225x225 像素。第 26 行和第 27 行的 AdjustGraph 函数用于定义 m_GraphA，其坐标范围与 m_Array1 使用的范围相对应。第 28 行和第 29 行以同样的方式定义 m_GraphB，然后第 30 行将 m_GraphB 移动到窗口右侧。

至此，我们已执行一些简单计算并创建了一个数组来承载结果数据。我们还定义了两个适合对数组进行颜色轮廓绘图的图形。我们的下一步是安排在程序启动时在窗口中显示这些图形。表 9.19 显示了该程序的 OnDraw 函数。这是一个非常简单的函数，唯一添加的代码行在第 07 行，调用文档类函数 FillWindow。这是执行显示操作的一种不同于我们之前使用的方法。这是一种可以方便地避免反复将文档类信息传递给视图类的方法。采用这种策略，我们在 FillWindow 函数中执行绘图操作，由于该函数位于文档类中，所有文档类成员变量均可随时使用。当然，请注意，显示上下文指针被传递到 FillWindow 函数，因此它知道在哪里绘制。

此处为文档类准备的 FillWindow 函数列于表 9.20 中。第 04 行的第一条语句声明 NumColors

#### 表 9.20 ColorPlotDoc.cpp 中 FillWindow 的清单

```
01 /* This is the listing of CColorPlotDoc::FillWindow */
02 void CColorPlotDoc::FillWindow(CDC* pDC)
03 {
04     int NumColors = 100;
05     m_GraphA.ColorPlot(pDC, &m_Array1, NumColors);
06     m_GraphA.ShowGraph(pDC);
07     NumColors = 8;
08     m_GraphB.ColorPlot(pDC, &m_Array1, NumColors);
09     m_GraphB.ShowGraph(pDC);
10 }
```

并将其设置为 100。然后第 05 行使用 m_Array1 的数据为 m_GraphA 调用 ColorPlot 函数。第 06 行为 m_GraphA 调用 ShowGraph，在颜色轮廓图上绘制其坐标轴和标签。第 07 行现在切换到 NumColors = 8。第 08 行为 m_GraphB 调用 ColorPlot 函数，仅使用八种颜色为 m_Array1 创建一个新的颜色轮廓图。最后，在第 09 行，对 m_GraphB 调用 ShowGraph 函数将其坐标轴和标签放置在轮廓图上。

图 9.4 是执行此程序的结果。示例文件夹 Chap94_ColorPlot 包含前面各节中描述的完整程序结构、类和函数。CArrays 类和新的 CGraphs 函数均可在升级后的文件 GraphTxtClasses.h 中找到。图 9.4 所述的轮廓图针对的是一个非常简单的绝对值函数。但更复杂的函数也可以以同样的方式处理。第 9.6 节是此图形绘制讨论的结论，并以相当完整的格式介绍了一个图形程序。

### 9.6 最后一个图形绘制示例

我们以工程力学基本计算的一个最终示例来结束本章关于图形绘制的内容。该程序位于文件夹 Chap95_StressPlots 中。构建并执行该程序将显示图 9.6 中的窗口。图中显示的图形、图表和文本直接使用了我们刚刚描述的编程策略和类。此最后一节提供了一个示例，说明如何将 Visual C++ 与基本类和函数结合使用，以创建自定义输出显示来支持交互式计算。

在图 9.6 的顶部，您可以看到一张悬臂梁的示意图。梁的左端完全固定，右端可以自由挠度。一个十磅的载荷作用于自由端，该载荷在整个梁中产生应力（这些应力与材料无关）。梁长 25 英寸。其高度为 1 英寸，深度为 0.5 英寸。根据这些信息，相对标准的

![](img/38091df2d0fa8b61e4b8117934be7c84_376_0.png)

### 图 9.6 基于应力计算的图表

工程方程（在第 9.6.2 节中介绍）可用于计算梁中的应力。图 9.6 中间的图表显示了梁顶表面计算出的拉应力。它表明，应力水平在梁的自由端为零，并在固定端达到最大拉应力值 3000 psi（磅/平方英寸）。尽管计算出的应力水平与材料无关，但如果材料不足以承受应力，将会导致失效。

窗口底部的图表是梁中应力的颜色轮廓图。在此图中，应力从最小值 -3000 psi 缩放到最大值 +3000 psi。颜色缩放按第 9.5 节所述进行，结果是蓝色代表负应力，红色代表最大正应力。接近零的应力在图中显示为绿色。轮廓图清楚地显示，最大应力（拉应力）出现在梁的固定上角，最小应力（压应力）出现在梁的固定下角。

#### 9.6.1 程序组织

当您将 StressPlots 程序导入 Visual C++ 环境并探索文档类和视图类时，其整体结构将变得清晰。由于该程序未构建有显著的用户交互，视图类 CStressPlotsView 相对空白，没有添加成员变量或函数。此处的大部分工作由文档类 CStressPlotsDoc 执行。OnDraw 函数直接将绘图操作传递给文档类函数 FillWindow（就像第 9.5 节中的 ColorPlot 示例一样）。这样一来，文档类的成员变量即可轻松用于显示操作。

第 8.3 节介绍的头文件 TwoDShapes+Classes.h 和文件 GraphTxtClasses.h（第 9.4 节）也已包含在 StressPlots 项目中。如果您使用类视图检查项目，可以看到各种可用于几何和图形绘制的类。同样在类视图中，您可以展开文档类 CStressPlotsDoc 以查看其完整的成员变量和成员函数集合。已提供成员变量来处理数组、曲线、文本标签、图表以及当然的梁特性。

StressPlots 程序的 OnNewDocument 函数如表 9.21 所示。由于我们创建并使用了几个附加函数来执行计算和准备图表，因此该函数的语句相对较少。第 07 行至第 11 行定义梁特性和计算用的载荷力，并将其放入文档类成员变量中。函数调用序列从第 12 行开始，在那里定义图表顶部的示意图。显示中心简单图表中绘制的应力在第 13 行的函数调用中计算。文档成员变量 m_Array1 在第 14 行填充，准备用于颜色轮廓绘图。第 15 行定义显示的标签。

#### 表 9.21 StressPlotsDoc.cpp 中 OnNewDocument 的清单

```
01 /* This is a listing of the function OnNewDocument */
02 BOOL CStressPlotsDoc::OnNewDocument()
03 {
04     if (!CDocument::OnNewDocument()) return FALSE;
05     // TODO: add reinitialization code here
06     // (SDI documents will reuse this document)
07     m_BeamLength = 25.;
08     m_BeamHeight = 1.;
09     m_BeamWidth = 0.5;
10     m_Load = 10;
11     m_BeamMomInertia = m_BeamWidth*pow(m_BeamHeight , 3.) / 12.;
12     CreateSchematicData();
13     CreateCurvePlotData();
14     CreateContourPlotData();
15     CreateLabelData();
16     return TRUE;
17 }
```





#### 9.6.2 Preparing the data

#### 9.6.2 准备数据

The OnNewDocument function in Table 9.21 uses several functions to provide a simplified organization for the required calculations. Each of these is a member function of the document class and has direct access to the document member variables to obtain geometric information for the beam or any other required data that may be needed. While they are executing, the functions can readily deposit their results in the member variables provided. In the Visual C++ environment, you can easily explore the member variables and member functions of the document class. We will discuss two of the functions below as examples.

表 9.21 中的 OnNewDocument 函数使用多个函数来为所需计算提供简化的组织。这些函数均为文档类的成员函数，可直接访问文档类成员变量，以获取梁的几何信息或可能需要的任何其他所需数据。在执行期间，这些函数可以轻松地将结果存入提供的成员变量中。在 Visual C++ 环境中，您可以轻松浏览文档类的成员变量和成员函数。下面将以两个函数为例进行讨论。

The first of the functions, CreateSchematicData, is called in line 12 of OnNewDocument (Table 9.21). Its purpose is to develop data for the schematic drawing by filling the arrays m_FPoint and m_LPoint and the variables m_NumLines, m_Rectangle1 and m_Rectangle2. These are all document class member variables. CreateSchematicData is shown in Table 9.22. The code in lines 04–12 defines the arrow at the end of the beam. Line 13 defines m_Rectangle1, which represents the beam itself, while line 14 positions it. Similarly, the vertical colored rectangle supporting the beam is m_Rectangle2 which is defined and positioned by lines 15 and 16.

首先介绍的函数是 CreateSchematicData，它在 OnNewDocument（表 9.21）的第 12 行被调用。其目的是通过填充数组 m_FPoint 和 m_LPoint 以及变量 m_NumLines、m_Rectangle1 和 m_Rectangle2 来开发示意图绘制所需的数据。这些均为文档类成员变量。CreateSchematicData 如表 9.22 所示。第 04–12 行的代码定义了梁末端的箭头。第 13 行定义 m_Rectangle1，它代表梁本身，而第 14 行对其进行定位。同样，支撑梁的垂直彩色矩形是 m_Rectangle2，由第 15 行和第 16 行定义并定位。

Table 9.22 Listing of CreateSchematicData from StressPlotsDoc.cpp

表 9.22 StressPlotsDoc.cpp 中的 CreateSchematicData 清单

```
01 /* This is the listing of CStressPlotsDoc:: CreateSchematicData */
02 void CStressPlotsDoc::CreateSchematicData(void)
03 {
04     m_NumLines = 4;
05     m_FPoint[0].x=600;   m_FPoint[0].y= 80;
06     m_LPoint[0].x=610;   m_LPoint[0].y= 70;
07     m_FPoint[1].x=610;   m_FPoint[1].y= 70;
08     m_LPoint[1].x=590;   m_LPoint[1].y= 70;
09     m_FPoint[2].x=590;   m_FPoint[2].y= 70;
10     m_LPoint[2].x=600;   m_LPoint[2].y= 80;
11     m_FPoint[3].x=600;   m_FPoint[3].y= 20;
12     m_LPoint[3].x=600;   m_LPoint[3].y= 70;
13     m_Rectangle1.AdjustRectangle(30,400);
14     m_Rectangle1.Move(400,95);
15     m_Rectangle2.AdjustRectangle(100,10);
16     m_Rectangle2.Move(195,95);
17 }
```

The function CreateContourPlotData called in line 14 of the OnNewDocument function will be described in conjunction with Table 9.23. It has the job of filling m_Array1 by performing stress calculations for the cantilever beam. These stress calculations use a few algebraic equations based on the theory of solid mechanics (typically part of a second year course for many engineering students).

OnNewDocument 函数中第 14 行调用的函数 CreateContourPlotData 将与表 9.23 结合进行描述。它的任务是通过对悬臂梁进行应力计算来填充 m_Array1。这些应力计算使用基于固体力学理论的几个代数方程式（通常是许多工科学生二年级课程的一部分）。

The bending stress within the beam can be represented as:

Stress = Load * (BeamLength - x) * y / BeamMomInertia

where the Load is the force applied at the end of the beam and the BeamLength represents the total length of the beam. The distance to the stress calculation point as measured from the fixed end of the beam is given by x and the distance from the center of the beam to the stress calculation point is given by y. In this way, the bottom of the beam at the free end corresponds to x = BeamLength while y = -BeamHeight / 2 and the top of the beam at the fixed end is at x = 0 with y = +BeamHeight / 2.

梁内的弯曲应力可表示为：

Stress = Load * (BeamLength - x) * y / BeamMomInertia

其中，Load 是作用于梁末端的力，BeamLength 表示梁的总长度。从梁的固定端测量到应力计算点的距离由 x 给出，从梁中心到应力计算点的距离由 y 给出。这样，自由端的梁底部对应 x = BeamLength，而 y = -BeamHeight / 2；固定端的梁顶部位于 x = 0，y = +BeamHeight / 2。

The dimensions of the cross section of the beam determine the moment of inertia of the beam. This is an important beam characteristic and is calculated relatively simply for a rectangular beam cross section as

BeamMomInertia = (1/12) BeamWidth * (BeamHeight) 3

梁截面的尺寸决定了梁的惯性矩。这是梁的重要特性，对于矩形梁截面，其计算相对简单，如下所示：

BeamMomInertia = (1/12) BeamWidth * (BeamHeight) 3

This expression appears directly in line 11 of the OnNewDocument function to calculate the member variable m_BeamMomInertia. As the function CreateContourPlotData begins execution, all of the beam dimensions and the moment of inertia have been defined. It then uses the stress equation above to calculate the stresses throughout the beam.

该表达式直接出现在 OnNewDocument 函数的第 11 行，用于计算成员变量 m_BeamMomInertia。当函数 CreateContourPlotData 开始执行时，所有梁尺寸和惯性矩均已定义。然后，它使用上述应力方程计算整个梁的应力。

The function CreateContourPlotData is shown in Table 9.23. Line 04 of CreateContourPlotData contains the statements defining the number of x and y entries in the matrix and corresponds to the stress calculation points used across the beam. Line 05 declares a matrix which will hold the beam stress data as it is generated and uses the values of NumYs and NumXs from line 04 to define the dimensions of Matrx. Lines 06–08 define the range of coordinates (called Ax and Ay) of interest across the beam. Here, you can see, for example, that the Ax values will extend from zero to m_BeamLength. Lines 09 and 10 determine the increments in Ax and Ay to be used between calculation points. Line 11 initializes the calculation position at the lower left corner of the beam. The pair of for loops from lines 12–20 move across and up the beam. At the top of the first for loop, line 13 sets the current Ax value to its minimum to prepare for each swing across the beam from left to right. Line 15 calculates the stress at each point. Line 16 places the calculated stress into the current matrix entry. Line 17 then increments Ax to move towards the end of the beam. Line 19 is executed when the inner loop completes and increments Ay to move toward the top of the beam. After the conclusion of the for loops, lines 21 and 22 define m_Array1 using the AdjustArray function. Lines 23–26 define the graph object m_GraphB which is sized to present a color plot of the stress data now loaded into m_Array1.

函数 CreateContourPlotData 如表 9.23 所示。CreateContourPlotData 的第 04 行包含定义矩阵中 x 和 y 条目数量的语句，对应于横跨梁所用的应力计算点。第 05 行声明一个矩阵，用于在生成时保存梁应力数据，并使用第 04 行中的 NumYs 和 NumXs 值来定义 Matrx 的维度。第 06–08 行定义横跨梁的感兴趣坐标范围（称为 Ax 和 Ay）。例如，您可以看到，Ax 值将从零延伸到 m_BeamLength。第 09 行和第 10 行确定计算点之间将使用的 Ax 和 Ay 增量。第 11 行将计算位置初始化为梁的左下角。第 12–20 行的一对 for 循环横跨并向上移动梁。在第一个 for 循环的顶部，第 13 行将当前 Ax 值设置为最小值，以便为从左到右横跨梁的每次扫描做准备。第 15 行计算每个点的应力。第 16 行将计算出的应力放入当前矩阵条目中。第 17 行随后递增 Ax 以向梁的末端移动。当内层循环完成时执行第 19 行，并递增 Ay 以向梁顶部移动。for 循环结束后，第 21 行和第 22 行使用 AdjustArray 函数定义 m_Array1。第 23–26 行定义图形对象 m_GraphB，其大小调整为呈现现已加载到 m_Array1 中的应力数据的彩色图。

Table 9.23 Listing of CreateContourPlotData from StressPlotsDoc.cpp

表 9.23 StressPlotsDoc.cpp 中的 CreateContourPlotData 清单

```
/* This is the listing of CStressPlotsDoc::CreateContourPlotData */
void CStressPlotsDoc::CreateContourPlotData(void)
{
    const int NumYs = 50;     const int NumXs = 50;
    float Matrx[NumYs][NumXs];
    double AxMin=0;    double AxMax = m_BeamLength;
    double AyMin = -m_BeamHeight / 2.;
    double AyMax = m_BeamHeight / 2.;
    double AxInc = (AxMax-AxMin)/(NumXs-1);
    double AyInc = (AyMax-AyMin)/(NumYs-1);
    double Ax = AxMin;    double Ay = AyMin;
    for (int i=0;i<NumYs; i++) {
        Ax = AxMin;
        for (int j=0;j<NumXs;j++) {
            double Stress = m_Load * ( m_BeamLength - Ax ) * Ay / m_BeamMomInertia;
            Matrx[i][j] = (float) Stress;
            Ax = Ax + AxInc;
        }
        Ay = Ay + AyInc;
    }
    m_Array1.AdjustArray(NumYs,NumXs,AxMin,AyMin,
        AxMax,AyMax,Matrx[0]);
    CPoint OriginB(200,385);
    CPoint GraphSizeB(400,75);
    m_GraphB.AdjustGraph(OriginB,GraphSizeB,AxMin,
        AyMin,AxMax,AyMax);
}
```

#### 9.6.3 Generating the display

#### 9.6.3 生成显示

As described in Section 9.6.2, the OnNewDocument function prepares the data necessary for our plotting purposes by using the functions CreateSchematicData, CreateCurvePlotData, CreateContourPlotData, and CreateLabelData. At the conclusion of OnNewDocument, the OnDraw function of the view class executes and calls the FillWindow function of Table 9.24. This is the same strategy used in Section 9.5 for the previous graphing program. As shown in Table 9.24, the FillWindow function of the document class makes use of the display context pointer pDC to directly draw into the window.

如第 9.6.2 节所述，OnNewDocument 函数通过使用函数 CreateSchematicData、CreateCurvePlotData、CreateContourPlotData 和 CreateLabelData 来准备绘图所需的数据。OnNewDocument 结束时，视图类的 OnDraw 函数执行并调用表 9.24 中的 FillWindow 函数。这是第 9.5 节中用于前一个绘图程序的相同策略。如表 9.24 所示，文档类的 FillWindow 函数使用显示上下文指针 pDC 直接在窗口中绘图。

The first steps in FillWindow draw the blue beam schematic using lines 04–11. Lines 04 and 05 select a blue pen and blue brush. These objects are document class member variables and were initialized in the constructor function. The for loop of lines 06–09 then draws the “load arrow” into the display. Line 10 displays the “beam” and line 11 displays the “support rectangle”. The graph in the center of the display is drawn by lines 12 and 13 using the graph and data developed in the function CreateCurvePlotData. Lines 14–16 display the color contour plot for beam stresses and the for loop of lines 17–19 places the text boxes (from CreateLabelData) into the window.

FillWindow 的第一步使用第 04–11 行绘制蓝色梁示意图。第 04 行和第 05 行选择蓝色笔和蓝色画刷。这些对象是文档类成员变量，并在构造函数中初始化。然后，第 06–09 行的 for 循环将“负载箭头”绘制到显示中。第 10 行显示“梁”，第 11 行显示“支撑矩形”。显示中心的图形由第 12 行和第 13 行绘制，使用在函数 CreateCurvePlotData 中开发的图形和数据。第 14–16 行显示梁应力的彩色等值线图，第 17–19 行的 for 循环将文本框（来自 CreateLabelData）放入窗口中。

Table 9.24 Listing of FillWindow from StressPlotsDoc.cpp

表 9.24 StressPlotsDoc.cpp 中的 FillWindow 清单

```
01 /* This is the listing of CStressPlotsDoc::FillWindow */
02 void CStressPlotsDoc::FillWindow(CDC* pDC)
03 {
04 pDC->SelectObject(&m_BluePen);
05 pDC->SelectObject(&m_BlueBrush);
06 for (int i=0; i < m_NumLines; i++) {
07 pDC->MoveTo(m_FPoint[i]);
08 pDC->LineTo(m_LPoint[i]);
09 }
10 m_Rectangle1.ShowRect(pDC);
11 m_Rectangle2.FillRect(pDC);
12 m_GraphA.ShowGraph(pDC);
13 m_GraphA.PlotLines(pDC, &m_Curve1);
14 int NumColors = 100;
15 m_GraphB.ColorPlot(pDC, &m_Array1, NumColors);
16 m_GraphB.ShowGraph(pDC);
17 for (int i=0; i < m_NumTextBoxes; i++) {
18 m_Label[i].ShowTextBox(pDC);
19 }
20 }
```

### 9.7 Exercises

### 9.7 练习

- 1. Using the project Grapher (Chap9J_Grapher) as a model, write a program to plot calculations based on the simple physics problem of a body moving with a constant acceleration. The equation you will need for velocity calculations is:

- 1. 以项目 Grapher（Chap9J_Grapher）为模型，编写一个程序，根据匀加速运动的简单物理问题绘制计算图。您需要用于速度计算的方程是：

  $v = v_o + at$

  where

  其中

  - a = constant acceleration level
  - t = time of interest
  - v<sub>o</sub> = initial velocity
  - v = velocity at time t

  - a = 恒定加速度水平
  - t = 感兴趣的时间
  - v<sub>o</sub> = 初速度
  - v = 时刻 t 的速度

From an initial velocity of zero, select a suitable set of parameters and suitable scaling for a graph. Plot a graph of velocity vs. time using the CGraphis and CCurves classes. Now consider twice your chosen acceleration and three times your chosen acceleration. Develop CCurves objects for these cases and plot three velocity vs.

从初速度为零开始，为图表选择一组合适的参数和合适的缩放。使用 CGraphis 和 CCurves 类绘制速度与时间的图。现在考虑两倍于您选择的加速度和三倍于您选择的加速度。为这些情况开发 CCurves 对象，并绘制三个速度与...



你的图表上的时间曲线——每个加速度值一条。调整图表比例，使曲线在图表上显示得当。

- 2. 扩展上面练习1中的绘图程序。考虑一个物体从静止开始以恒定加速度运动的位置方程，使得：

```
p = p_o + \frac{1}{2}at^2
where
p_o = initial position
p = current position
```

修改你的程序，为你选择的参数集和从初始位置和速度为零的三个加速度水平绘制两个图表。将练习1中的速度对时间图放在左侧，新的位置对时间图放在右侧。

- 3. 在第9.4.1节中，我们介绍了使用CTextBoxes类向图表和图形添加文本的简单过程。利用这一基本文本功能，为你在上面练习1和2中创建的图表和曲线添加标签。

- 4. 扩展上面练习3中的程序以允许用户交互。提供一个菜单栏项，显示一个对话框窗口，允许用户输入加速度水平和感兴趣的上限时间（假设下限时间为零）。根据通过此对话框窗口的用户输入，让你的程序适当地重新计算曲线数据，自动选择图表比例，修改文本标签，当然，重新显示图表。

- 5. 考虑文件夹Chap93_GTPlanets中的项目GTPlanets。该程序在屏幕左上角显示金星到地球的距离图，在右上角显示水星到地球的距离图。添加一个标注清晰的图表来绘制金星到水星的距离。（a）让你的初始程序将这个新图表放在窗口左侧，紧挨着金星到地球图的下方。（b）然后，修改你的程序重新定位该图表，使金星到水星的距离图位于窗口右下角。

- 6. 图9.4由位于Chap94_ColorPlot的项目ColorPlot生成。它包含的绝对值函数创建了图中所示的直线图案。修改程序以绘制简单函数

$F(x, y) = x^2 + y^2$

在这种形式下，你应该期望看到一组以原点为中心的圆。修改方程并修订你的程序，以生成一组中心点偏离原点的圆。

- 7. 项目StressPlots（Chap95_StressPlots）展示了一个带端载荷悬臂梁的示意图、折线图和颜色等值线图。修改此程序以考虑如下所示在其中心点加载的简支梁：

![](img/38091df2d0fa8b61e4b8117934be7c84_385_0.png)

使用与StressPlots中相似的尺寸，让你的程序绘制一个表示梁及其载荷的示意图。展示沿梁位置的最大梁拉应力图。还包括一个颜色等值线图，显示梁内部应力水平作为位置的函数。这些图表都应标注清晰。

注意，简支梁中的应力可以按以下方式计算：

Stress = BendMoment * y / BeamMomInertia

其中y是从梁中心线测量的梁内垂直位置（向上为正）。沿梁从其中点测量的位置x的弯矩为：

BendMoment = – (1 – 2x/L) FL/4, for 0 ≤ x ≤ L/2

和

BendMoment = – (1 + 2x/L) FL/4, for – L/2 ≤ x ≤ 0

## 第10章

## 触摸屏编程简介

本书前九章介绍了Visual C++ Windows编程和Microsoft Foundation Class应用程序。第二版使用撰写时最新版本的Visual C++（版本2013）更新了这些章节中第一版的材料。第1-9章的材料展示了从控制台环境中非常基本的编程技能，到Windows编程的介绍，最后到使用类、对象和动画开发更复杂图形编程的进展。

自第一版撰写以来，触摸屏功能已成为现代计算环境中越来越重要的一部分。Microsoft的Visual C++和MFC编程工具通过提供适当的资源来适应这一环境，以允许用户与触摸屏进行交互。本章的目的是介绍MFC中为触摸屏环境提供的编程功能。

我们将先对触摸屏编程进行讨论，对自第一版以来计算环境的演变发表几点一般性评论。然后将提供一个手势编程示例，以介绍使用手势函数的基本策略。接着将更详细地了解MFC应用程序中提供的各种手势函数的操作。最后，我们将考虑使用注册触摸输入函数，作为一种非常直接的方式来管理触摸屏界面，而无需“手势”上下文。这提供了一种在没有手势工具的情况下管理触摸屏操作可能产生的灵活性（和细节）的风味。第11章将进一步发展触摸屏编程，强调手势函数及其在我们早期章节的绘图和其他图形操作环境中的使用。

### 10.1 关于触摸屏编程的评论

自本版第一版编制以来的十年里，小型计算机的计算能力和功能有了巨大的提高。尤其是，在计算能力成本方面有了重大改进。在许多其他发展中，也许最值得注意的是触摸屏作为计算机与用户之间通信界面的不断扩展。

当然，智能手机是触摸屏成功的光辉示例。结合微观尺度上增加的计算能力以及将触摸屏作为唯一界面的能力，智能手机已成为用于互联网访问、游戏、导航、摄影、简单文字处理等的便捷计算设备。与此同时，随着智能手机的增长，平板电脑也在世界上占据了非常重要的地位。在许多方面，它已成为智能手机的更大版本。但是，随着其显示屏尺寸的增大，平板电脑非常自然地更多地用于计算机类活动（互联网访问、游戏、导航、简单文字处理...），而较少用于语音通信。

很明显，计算和触摸屏功能的进步使智能手机和平板电脑的普及和实用性成为可能。同样明显的是，这些设备并未成为传统个人计算机的实际替代品。相反，它们主要用于查看内容和消费信息的设备——通常用于娱乐。与此同时，个人计算机仍然是生成内容、创建信息和实际“完成工作”的主要工具。在技术/工程环境中，个人计算机仍然是主导选择，而且往往是唯一选择。举个例子，个人计算机是智能手机和平板电脑工程设计中使用的重要工具，但反过来，当然不可能成立。

撰写时，手机和平板电脑世界的竞争已变得非常激烈，Google的Android操作系统和Apple的iOS操作系统领先。Microsoft提供了Windows Phone操作系统和Windows RT作为平板电脑环境。然而，Microsoft和许多制造商在智能设备新世界中的最新发展是，随着Windows 8.1的发布，朝着更集成的个人计算机/平板电脑环境发展。Windows操作系统这一修订版的发布促使主要制造商创建Windows设备，这些设备提供用于查看或消费内容的平板电脑操作，但也能在桌面模式下方便地运行。它们提供触摸屏，并配备键盘和鼠标，以允许传统个人计算机应用程序，包括内容创建和实际“完成工作”的可能性。新设备正被营销为“工作娱乐两用”的一台设备，使用诸如“all in one”或“two in one”之类的短语。

此时，智能设备和个人计算机发展的顶点是，本书第1-9章关注的传统桌面应用程序现在可以在越来越多的平台上使用，范围从7英寸Windows 8.1平板电脑到大型桌面计算机。Visual C++编程工具和Microsoft Foundation Class应用程序的最新版本已通过提供扩展的编程功能来适应现代触摸屏环境。这些功能允许轻松创建桌面程序，在有利时提供触摸屏功能。

### 10.2 使用缩放手势的示例程序

我们的第一个手势编程示例显示在项目Chap10N_FirstGesture中。这个示例采用了第5章SimpleAnimate项目的简单面，并使用该函数对其进行了开发


![](img/38091df2d0fa8b61e4b8117934be7c84_390_0.png)

图 10.1 FirstGesture 程序的启动视图

OnGestureZoom 使得面部可以通过我们都熟悉的手机/平板环境中的双指手势进行“缩放”或“捏合”。当然，这种缩放或捏合会增大或减小图像大小。

如果将 FirstGesture 项目导入 Visual C++ 并生成和执行它，则初始屏幕将如图 10.1 所示。在这里，您可以看到 SimpleAnimate 中的简单面部位于窗口中间，左上角显示一条启动语句，指示可以进行触摸屏操作（假设您有触摸屏）。此时，在触摸屏显示器上执行正常的缩放/捏合手势将放大或缩小简单面部图像。手势发生后，启动信息将被移除，因此仅显示调整大小后的面部，且仍位于窗口中间附近。图 10.2 显示了 FirstGesture 程序在发生缩放手势后的结果窗口。在使用此程序时，请注意，对捏合和缩放的极限已设置限制。

![](img/38091df2d0fa8b61e4b8117934be7c84_391_0.png)

图 10.2 缩放后的 FirstGesture 视图

#### 10.2.1 手势的基本编程概念

此时，我们可以考虑创建缩放手势行为所需的编程细节。在 Visual C++ 的最近版本中，MFC 应用程序格式将手势的虚拟函数作为 CWnd 类的一部分提供。项目的视图类派生自 CWnd 类，并且可以访问手势函数，以作为每个受支持手势的处理程序，前提是相应的虚拟函数也已添加到项目的视图类中。

在本 FirstGesture 示例项目中，探索类视图窗口（如图 10.3 所示）会显示类 CFirstGestureView 的基类。可以看出 CFirstGestureView 派生自 CView，而 CView 的基类是 CWnd。在类视图窗口中单击 CWnd，将在类视图窗口的底部显示 CWnd 类的函数列表。浏览这些函数将显示各种“OnGesture...”函数，这些函数已提供用于处理手势事件。这里我们考虑 OnGestureZoom 函数。在该函数上右键单击

![](img/38091df2d0fa8b61e4b8117934be7c84_392_0.png)

图 10.3 FirstGesture 项目的类视图

函数（在 CWnd 中），然后在弹出的选项菜单中左键单击“转到声明”。这将显示处理程序函数“OnGestureZoom”（来自文件 afxwin.h）的声明。声明和注释采用标准格式，为每种手势行为提供。这种格式显示一系列注释语句，描述手势函数及其参数的性质。如下所示，这些语句后面跟着声明虚拟手势函数本身的单行代码：

```
/// The method is called upon a gesture zoom event</summary>
/// <returns>
/// TRUE if application processes this event; otherwise FALSE.
/// <param name="ptCenter">Zoom center point. In client coordinates.
/// <param name="IDelta">The distance from the center point. In pixels.
virtual BOOL OnGestureZoom(CPoint ptCenter, long IDelta);
```

除了 CWnd 类中的默认声明外，OnGestureZoom 函数还必须作为虚拟函数适当添加到类 CFirstGestureView 中，以便在 FirstGesture 项目中可访问并特定定义。这可以通过将声明语句的副本放入文件 FirstGestureView.h，然后在 FirstGestureView.cpp 中放入重新声明语句来完成，以便定义 OnGestureZoom 作为处理程序函数的代码。但是，将 OnGestureZoom 函数添加到 FirstGestureView 类中更方便的方法是使用下面描述的添加成员函数向导。

对于 FirstGesture 项目，OnGestureZoom 函数已通过在类视图窗口中单击 CFirstGestureView 类并选择“添加函数”来添加。如预期，这将打开添加成员函数向导。然后，OnGestureZoom 函数被仔细添加到 CFirstGestureView 类中作为虚拟函数，以与 CWnd 类中提供的 OnGestureZoom 的初始声明兼容。图 10.4 显示了准备就绪并可单击“完成”按钮的添加成员函数向导。请注意，“虚拟”复选框已被选中，返回变量为 BOOL，并且 CPoint ptCenter 和 long IDelta 已显示为函数参数。

![](img/38091df2d0fa8b61e4b8117934be7c84_393_0.png)

图 10.4 将 OnGestureZoom 添加到类 CFirstGestureView

单击“完成”后，OnGestureZoom 已添加到 CFirstGestureView.cpp 文件中，准备插入代码。OnGestureZoom 的声明也已添加到文件 FirstGestureView.h。现在函数已就位，我们可以讨论项目的整体编程，以创建程序操作的缩放/捏合行为。

#### 10.2.2 FirstGesture 中缩放和捏合的程序结构

要查看 FirstGesture 项目的结构，我们将首先查看 OnNewDocument 函数。每次执行程序或单击工具栏上的“新建”图标时，该函数都会初始化项目的数据。OnNewDocument 函数的代码在表 10.1 中。该函数创建并存储简单面部，与第 5.4 节中最初显示的 SimpleAnimate 非常相似。我们添加了一个名为 JustStarting 的文档成员变量（第 08 行），以标识程序刚刚开始运行的事实，我们将在程序窗口首次出现时使用此变量来显示触摸屏状态。在第 09 行和第 10 行中，NoseTip 被清零，随后定义了十二行面部。我们在第 14 行和第 15 行中使用点来表示面部定义数据的其余部分，这些数据可以在表 5.13 中首次描述的位置完整查看。

表 10.1 FirstGestureDoc.cpp 中 OnNewDocument 的部分清单

```
01 /* This is the partial listing of OnNewDocument */
02 BOOL CFirstGestureDoc::OnNewDocument()
03 {
04     if (!CDocument::OnNewDocument())
05         return FALSE;
06     // TODO: add reinitialization code here
07     // (SDI documents will reuse this document
08     JustStarting = TRUE;
09     NoseTip.x = 0;
10     NoseTip.y = 0;
11     NoseLines = 12;
12     FPoint[0].x = 0; FPoint[0].y = 0; LPoint[0].x = -20; LPoint[0].y = -1
13     FPoint[1].x = 0; FPoint[1].y = 0; LPoint[1].x = -20; LPoint[1].y = -50;
14     .
15     .
```

表 10.2 FirstGestureView.cpp 中 OnDraw 的清单

```
01 /* This is the listing of OnDraw */
02 void CFirstGestureView::OnDraw(CDC* pDC)
03 {
04 CFirstGestureDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc);
06 if (!pDoc) return;
07 // TODO: add draw code for native data here
08 if (pDoc->JustStarting == TRUE) StartUpDisplay();
09 pDoc->JustStarting = FALSE;
10 pDC->SelectObject(&m_BluePen);
11 pDoc->NoseTip.x = m_CenterX;
12 pDoc->NoseTip.y = m_CenterY;
13 for (int i = 0; i < pDoc->NumLines; i++)
14 int Fx = int(m_ZoomMult*pDoc->FPoint[i].x + pDoc->NoseTip.x);
15 int Fy = int(m_ZoomMult*pDoc->FPoint[i].y + pDoc->NoseTip.y);
16 int Lx = int(m_ZoomMult*pDoc->LPoint[i].x + pDoc->NoseTip.x);
17 int Ly = int(m_ZoomMult*pDoc->LPoint[i].y + pDoc->NoseTip.y);
18 pDC->MoveTo(Fx, Fy);
19 pDC->LineTo(Lx, Ly);
20 }
```

现在我们将考虑 FirstGesture 的 OnDraw 函数。它可以在表 10.2 中看到。OnDraw 第 07 行中的第一段添加代码检查文档变量 JustStarting，以查看程序是否刚刚开始运行。如果是，它会调用视图类函数 StartUpDisplay 来检查触摸屏操作的可用性并显示状态（我们将稍后仔细查看 StartUpDisplay）。第 08 行随后将 JustStarting 设置为 False，以便启动信息不会重新出现。当然，第 09 行准备好蓝色笔。然后，第 10 行和第 11 行设置 NoseTip 点的值，以便面部保持在窗口中心。视图类变量 m_CenterX 和 m_CenterY 在消息处理程序 OnSize 中设置为屏幕宽度和高度的一半（读者可以通过检查 OnSize 函数来验证这一点）。

接下来，第 12–19 行的 for 循环在屏幕上绘制面部，鼻尖位于窗口中心。第 13–16 行适当调整每行第一个点和最后一个点的坐标。在这些语句中，请注意，视图类变量 m_ZoomMult 通过乘坐标值来控制面部图像的大小。最后

for 循环的语句然后使用 MoveTo 和 LineTo 将每个缩放的线条放置在屏幕上。变量 m_ZoomMult 在视图类构造函数中最初设置为 m_ZoomMult = 1，以便面部的首次绘制按 OnNewDocument 函数中定义的正常大小显示。在使用触摸屏时，OnGestureZoom 将对 m_ZoomMult 进行调整。

OnDraw 中第 07 行显示的 StartUpDisplay 函数在执行触摸屏功能检查后输出启动信息的初始显示。表 10.3 显示了 StartUpDisplay 函数的代码，该函数仅作为成员函数添加到视图类中。在表 10.3 中，第 04 行标识正在准备写入启动信息的当前窗口。第 07 行使用 Windows API 函数 GetSystemMetrics。此函数在 MFC 中可用于

#### 表 10.3 StartUpDisplay 的列表

| 行 | 代码 |
|------|------|
| 01 | /* Listing of StartUpDisplay */ |
| 02 | void CFirstGestureView::StartUpDisplay() |
| 03 | { |
| 04 | CClientDC aDC(this); |
| 05 | CString Buffer; |
| 06 | int nInputs = 0; |
| 07 | nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES); |
| 08 | if (nInputs == 0) { |
| 09 | Buffer.Format(L"Start up info:"); |
| 10 | aDC.TextOut(25, 20, Buffer); |
| 11 | Buffer.Format(L"Touch input not available."); |
| 12 | aDC.TextOut(25, 40, Buffer); |
| 13 | } |
| 14 | if (nInputs > 0) { |
| 15 | Buffer.Format(L"Start up info:"); |
| 16 | aDC.TextOut(25, 20, Buffer); |
| 17 | Buffer.Format(L"Touch input available..."); |
| 18 | aDC.TextOut(25, 40, Buffer); |
| 19 | Buffer.Format(L"The screen will accept up to %d touch points.", nInputs); |
| 20 | aDC.TextOut(25, 60, Buffer); |
| 21 | } |
| 22 | m_ZoomMult = 1.; |
| 23 | } |

识别程序运行所在系统的特征。在此示例中，我们希望查找系统的触摸功能。使用索引参数 SM_MAXIMUMTOUCHES 调用函数 GetSystemMetrics 将返回屏幕可以处理的手指触摸次数。如果该数字为零，则不支持触摸屏，nInputs = 0 并且第 08–13 行输出触摸屏不可用的信息。如果支持触摸屏，nInputs 反映可能触摸的次数并由第 14–21 行输出。最后，第 22 行将 m_ZoomMult 设置为 1，以支持在运行中的程序中单击新建文档选项的情况。

至此，我们已开发出 FirstGesture 项目可用于演示缩放/捏合操作编程的环境。我们首先通过展示虚函数 OnGestureZoom 的声明位于 CWnd 类中的位置（图 10.3）来开始讨论。然后，我们指示了使用添加函数向导（图 10.4）形成 OnGestureZoom 函数可访问版本的过程。我们还创建了简单图像的数据（表 10.1），并展示了在 OnDraw 中将图像放置在屏幕上的代码（表 10.2）。当然，绘制我们简单面部的 for 循环包含缩放变量 m_ZoomMult 以缩放图像。正如刚才讨论的，OnDraw 还调用一个启动函数（表 10.3），该函数检查触摸屏支持的可用性并在初始程序窗口中显示该信息。

我们现在准备好探索我们的 OnGestureZoom 函数，以查看使用缩放和捏合手势调整图像大小时对变量 m_ZoomMult 的操作。该函数显示在表 10.4 中。在第 02 行显示的参数中，ptCenter 捕捉进行缩放手势的手指位置的中心，而参数 IDelta 标识进行手势的手指所做的移动。在下面的 10.3 节中，我们将更仔细地查看各种 OnGesture 函数中的参数值。现在，对于 FirstGesture 项目，我们只考虑 IDelta 参数。在此示例中，鼻尖位置固定在窗口中心，IDelta 用于在缩放进行时调整图像大小。这首先在第 04 行中出现，我们在那里使用变量

#### 表 10.4 FirstGestureView.cpp 中的 OnGestureZoom 列表

```
01 /* This is the listing of OnGestureZoom */
02 BOOL CFirstGestureView::OnGestureZoom(CPoint ptCenter, long IDelta)
03 {
04     double ZoomInc = IDelta;
05     double ZoomIncLim = 5.; double ZoomScale = 0.025;
06     if (ZoomInc > ZoomIncLim) ZoomInc = ZoomIncLim;
07     if (ZoomInc < -ZoomIncLim) ZoomInc = -ZoomIncLim;
08     m_ZoomMult += ZoomScale * ZoomInc;
09     if (m_ZoomMult > 5) m_ZoomMult = 5;
10     if (m_ZoomMult < 1/5.) m_ZoomMult = 1/5.;
11     RedrawWindow();
12     return TRUE;
13 }
```

ZoomInc 以捕获 IDelta 的值。第 05 行为缩放增量设置限制值，并设置用于递增缩放因子的缩放变量。第 06 和 07 行将 ZoomInc 与增量的正负限制进行测试，第 08 行相应地递增（或递减）成员变量 m_ZoomMult。第 09 和 10 行控制缩放变量的限制，以便图像不会变得不合理地大或小。

在缩放手势进行时，函数 OnGestureZoom 会持续被调用，因此第 08 行的缩放增量会相当快速地更改图像大小。通过更改 ZoomScale 和/或 ZoomIncLim，可以轻松改变缩放速度的感觉。表 10.4 形式的缩放函数会产生平滑的缩放操作，用户的手势可以轻松控制。请注意，OnDraw 函数通过第 11 行对 RedrawWindow 的调用来执行，以生成新缩放的图像。RedrawWindow 函数重新绘制当前窗口，在此上下文中，它等同于我们在早期章节中频繁使用的 UpdateAllViews 函数。

### 10.3 手势函数详细介绍

Microsoft 基础类库中可用的手势处理程序函数包括：

- OnGesturePan
- OnGestureTwoFingerTap
- OnGesturePressAndTap
- OnGestureRotate

以及我们在 10.2 节中详细讨论和演示的 OnGestureZoom 函数。这些函数中的每一个都有自己的参数列表，反映其解释的手势性质。每个函数还有一个布尔返回变量，在函数中设置为 true 以指示正在处理手势。这些详细信息在文件 afxwin.h 中的 CWnd 类声明首次出现手势处理程序函数的位置以注释形式描述。为了帮助理解这些函数非常具体的性质，我们准备了 Chap102_GestureDetails 中的示例项目。如果您单击该目录中的 .sln 文件，将看到我们 GestureDetails 项目的结构。构建和执行该项目将显示有关触摸屏功能的启动信息，类似于打开 FirstGesture 项目（第 10.2 节）的图 10.1 中的文本。但是，在此程序中触摸窗口现在将触发各种手势函数。触摸后，启动信息会消失，触发手势的参数值将在手势期间显示。

图 10.5 显示了处理程序函数 OnGestureRotate 的显示。您可以看到其显示的参数，包括旋转手势中心点的像素坐标以及自手势开始以来的旋转角度（弧度）。如果在窗口中应用旋转手势，参数值将持续更新并显示。同样，如果您在窗口中进行其他手势，将显示检测到的手势类型及其参数值。尝试双指轻击手势，或尝试 10.2 节中使用的缩放手势，您将看到手势函数的参数值作为对手势的响应显示。

此处必须提到，鼠标单击当然是任何运行 Windows 程序的一种图形交互形式。在触摸屏上运行的 MFC 程序中，单指触摸通常被解释为左键鼠标单击，触摸的像素是


![](img/38091df2d0fa8b61e4b8117934be7c84_400_0.png)

图 10.5 GestureDetails 的示例输出

记录为光标位置。GestureDetails 项目会响应鼠标单击和手指触摸，显示鼠标按钮信息和鼠标光标位置。如果你进行几次鼠标单击，结果将在 GestureDetails 显示中表示出来。在此程序中，单指触摸也会产生鼠标响应，但也可能激活平移手势。我们将在下文讨论更多这些细节。但首先，我们将考虑 GestureDetails 项目的结构。

#### 10.3.1 GestureDetails 的编程

本项目的重点是显示 Microsoft Foundation Classes 中手势函数所提供的触摸屏输入详细信息。我们通过在每个手势函数中放置“消息”来显示这些详细信息，然后 OnDraw 函数在程序窗口中显示这些消息，以说明当前活动手势关联的参数值。表 10.5 显示了 GestureDetails 项目的 OnDraw 函数。首先添加的代码位于第 07 行，其中测试文档类中的 JustStarting 变量，以便执行 StartUpDisplay 函数（将在下文讨论）。这提供启动信息，类似于之前的 FirstGesture 项目，并执行一些所需的初始化。然后 OnDraw 的第 09–14 行输出消息（以 CString 成员变量的形式），这些消息来自手势处理程序函数以及左键按下和左键弹起的消息处理程序。第 15 和 16 行的最终代码会清除一些仅在需要时才应出现的消息。

#### 表 10.5 GestureDetailsView.cpp 中的 OnDraw 清单

| 01 | /* This is a listing of OnDraw */ |
| 02 | void CGestureDetailsView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 | CGestureDetailsDoc* pDoc = GetDocument(); ASSERT_VALID(pDoc); |
| 05 | if (!pDoc) return; |
| 06 | // TODO: add draw code for native data here |
| 07 | if (pDoc->JustStarting == TRUE) StartUpDisplay(); |
| 08 | pDoc->JustStarting = FALSE; |
| 09 | pDC->TextOut(25, 75, m_Message1); |
| 10 | pDC->TextOut(100, 125, m_Message2); |
| 11 | pDC->TextOut(100, 150, m_Message3); |
| 12 | pDC->TextOutW(25, 200, m_MessageUp1); |
| 13 | pDC->TextOut(100, 250, m_MessageUp2); |
| 14 | pDC->TextOut(100, 275, m_MessageUp3); |
| 15 | m_MessageUp1.Format("m_MessageUp1 = %s", m_MessageUp1); |
| 16 | m_MessageUp2 = m_MessageUp1; m_MessageUp3 = m_MessageUp1; |
| 17 | } |

StartUpDisplay 函数如表 10.6 所示。该函数的核心是在第 08 行使用 GetSystemMetrics 函数来测试触摸输入的可用性，第 09–18 行显示触摸输入测试的结果。然而，StartUpDisplay 另一项非常重要的任务是启用旋转手势的操作。旋转手势是唯一需要启用操作的手势。其他手势默认已启用并处于活动状态（只要视图类中已准备好相应的手势处理函数）。

#### 表 10.6 GestureDetailsView.cpp 中的 StartUpDisplay 清单

| 01 | /* This is a listing of StartUpDisplay */ |
| 02 | void CGestureDetailsView::StartUpDisplay() |
| 03 | { |
| 04 | CGestureConfig FixRotate; |
| 05 | FixRotate.EnableRotate(); |
| 06 | SetGestureConfig(&FixRotate); |
| 07 | CClientDC aDC(this); CString Buffer; |
| 08 | int nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES); |
| 09 | if (nInputs == 0) { |
| 10 | Buffer.Format(L"Start up info."); aDC.TextOut(25, 20, Buffer); |
| 11 | Buffer.Format(L"Touch input not available."); aDC.TextOut(25, 40, Buffer); |
| 12 | } |
| 13 | if (nInputs > 0) { |
| 14 | Buffer.Format(L"Start up info."); aDC.TextOut(25, 20, Buffer); |
| 15 | Buffer.Format(L"Touch input available..."); aDC.TextOut(25, 40, Buffer); |
| 16 | Buffer.Format(L"The screen will accept up to %d touch points.", nInputs); |
| 17 | aDC.TextOut(25, 60, Buffer); |
| 18 | } |
| 19 | m_Message1.Format(L""); |
| 20 | m_Message2 = m_Message1; m_Message3 = m_Message1; |
| 21 | } |

表 10.6 中的第 04–06 行激活旋转手势。第 04 行声明一个名为 FixRotate 的 CGestureConfig 类对象。第 05 行随后使用 EnableRotate 函数适当设置 FixRotate，然后在第 06 行调用 SetGestureConfig 函数以实际启用旋转手势。必须完成此启用序列，OnGestureRotate 处理程序函数才能运行。该序列可以放在任何合适的位置，包括 OnDraw，但仅在程序开始运行时执行一次即可。表 10.6 中 StartUpDisplay 的最后几行确保在显示启动触摸屏消息时，不会出现不必要的信息。

或许手势函数中最简单的是双指轻触。它由 OnGestureTwoFingerTap 函数实现，当然是由两根手指轻触屏幕触发的。传递给该函数的参数仅仅是两根手指之间中点的坐标。该函数在接收到轻触时仅执行一次，如预期，轻触的结果由放置在 OnGestureTwoFingerTap 函数中的代码控制。表 10.7 显示了 GestureDetails 示例中该函数的代码。在此示例中，该函数创建三条由 OnDraw 写入的消息。第 04–06 行填充 CString 成员变量。变量 m_Message 指示已接收到轻触。然后 m_Message2 为包含在 m_Message3 中的 ptCenter（像素）轻触坐标提供标签。第 07 行重绘窗口，第 08 行在执行后返回 true。当然，在实际程序中，此函数会执行某些有用的操作，通常是应用 ptCenter 坐标的值。

#### 表 10.7 GestureDetailsView.cpp 中的 OnGestureTwoFingerTap 清单

| 01 | /* This is the listing of OnGestureTwoFingerTap */ |
| 02 | BOOL CGestureDetailsView::OnGestureTwoFingerTap(CPoint ptCenter) |
| 03 | { |
| 04 | m_Message1.Format(L"Two Finger Tap, here are the argument values:"); |
| 05 | m_Message2.Format(L"ptCenter.x ptCenter.y:"); |
| 06 | m_Message3.Format(L"%d %d", ptCenter.x, ptCenter.y); |
| 07 | RedrawWindow(); |
| 08 | return TRUE; |
| 09 | } |

OnGestureTwoFingerTap 函数是一个手势函数，仅在轻触事件发生时执行一次。接收到轻触时，它被触发并执行其代码。OnGesturePressAndTap 函数的过程也是如此，该函数在一根手指按住屏幕且第二根手指执行轻触时执行。该函数仅为该事件执行一次，并使按下点的坐标（ptPress）以及从按下点的距离可用。在此示例中，我们只是创建消息来显示该信息，但通常数据将可用于程序功能。

其他手势函数 OnGestureZoom、OnGestureRotate 和 OnGesturePan 都源于不是单一事件但具有一定连续性的触摸行为。这些函数不仅执行一次，而是只要手势行为持续就会继续执行。我们在第 10.1 节的 FirstGesture 示例中演示了 OnGestureZoom 函数的操作。你可以在运行的 GestureDetails 程序中通过执行缩放或捏合行为并观察显示的字母数值来查看其参数的行为。请注意，在手势生效期间，数据会持续变化。

表 10.8 显示了持续变化手势的代码示例。只要已启用旋转手势，每当检测到旋转，OnGestureRotate 函数就会在动作持续期间反复执行。在应用程序中，手势位置和旋转角度可用于旋转图像或场景。在此示例中，我们仅显示手势定义的参数——旋转中心点和弧度制的旋转角度。在表 10.8 中，第 04 行生成“rotate”处于活动状态的消息，第 05 行的消息标记要写入的参数值。第 06 行随后输出中心点的坐标和当前旋转角度。在执行程序并执行旋转时，请注意随手指旋转而显示的旋转角度的行为。手势开始时，旋转角度从零开始。在移动过程中，它会增加或减少，并跟踪相对于最初检测到手势的位置的旋转。

#### 表 10.8 GestureDetailsView.cpp 中的 OnGestureRotate 清单

| 01 | /* This is a listing of OnGestureRotate */ |
| 02 | BOOL CGestureDetailsView::OnGestureRotate(CPoint ptCenter, double dblAngle) |
| 03 | { |
| 04 | m_Message1.Format(L"Now in Rotate Mode, here are the argument values:"); |
| 05 | m_Message2.Format(L"ptCenter.x ptCenter.y dblAngle:"); |
| 06 | m_Message3.Format(L"%8d %8d %8.2lf", ptCenter.x, ptCenter.y, dblAngle); |
| 07 | RedrawWindow(); |
| 08 | |
| 09 | return TRUE; |





#### 10.3.2 考虑鼠标单击

屏幕触摸已激活左键按下功能，光标位置如下：

point.x point.y
549 146

屏幕触摸已激活左键弹起功能，光标位置如下：

point.x point.y
549 146

图 10.6 由鼠标单击处理程序处理的单指触摸

在触摸屏出现之前，图形交互的公认方法是鼠标和鼠标单击。在我们的 MFC 程序中，我们如此习惯使用的左键单击会激活 OnLButtonDown 消息处理程序函数。它还将单击时的光标坐标传递给消息处理程序，以便程序进行适当管理。在触摸屏环境中，MFC 程序中的简单屏幕点击通常被视为左键鼠标单击。在为手势交互做好准备的程序中，用户的手势可以直接识别，手指点击可以作为默认鼠标单击处理，也可以根据需要重写。

我们的 GestureDetails 演示程序包含了左键按下和左键弹起消息处理程序，以说明鼠标单击情况。运行 GestureDetails 程序时，执行一些左键鼠标单击并进行一些简单的屏幕点击。单指屏幕点击通常会产生如图 10.6 所示的输出。在该图中，显示指示屏幕触摸已同时激活左键按下和左键弹起消息处理程序，并显示光标坐标。在此情况下，按下和弹起的光标坐标相同。当然，如果你执行鼠标左键单击，你将看到类似于图 10.6 的显示，只不过激活将被描述为由鼠标按钮单击引起，而不是屏幕触摸。

表 10.9 显示了 GestureDetails 的左键按下函数。在这里你可以看到（在第 6 行和第 7 行，以及第 09 行和第 10 行）针对屏幕触摸和“真”鼠标单击的两条不同消息。第 08 行的 if 语句根据 m_Info 的值在两种可能性之间做出决定。MFC 函数 GetMessageExtraInfo 在第 05 行用于设置 m_Info 的值。如第 08 行所示，m_Info = 0 的值对应于真正的鼠标单击。否则，m_Info 取非零值。第 12 行和第 13 行准备消息以指示鼠标单击的光标位置，第 14 行重绘窗口。如果你查看 GestureDetails 中的 OnLButtonUp 函数，你将看到与上述相同的代码结构，但在 OnLButtonDown 中获得的 m_Info 值是

```
01 /* This is a listing of OnLButtonDown */
02 void CGestureDetailsView::OnLButtonDown(UINT nFlags,CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 m_Info = GetMessageExtraInfo();
06 m_Message1.Format(L"A screen TOUCH has activated the left button
07 DOWN function, here is the cursor position:");
08 if (m_Info == 0) {
09 m_Message1.Format(L"A mouse CLICK has activated the left button
10 DOWN function, here is the cursor position:");
11 }
12 m_Message2.Format(L" point.x point.y");
13 m_Message3.Format(L"%%8d %%8d", point.x, point.y);
14 RedrawWindow();
15 CView::OnLButtonDown(nFlags, point);
16 }
```

用于决策过程（m_Info 是视图类的成员变量）。

引入带有事件处理程序 OnGesturePan 的平移手势，当手指触摸产生“鼠标”移动时，可能会与 OnMouseMove 手势产生混淆。执行 GestureDetails 程序时，你可以探索两者之间的区别。在手指在屏幕上移动时，观察显示的消息。通常，大致垂直的手指移动会产生来自 OnGesturePan 的消息，而水平滑动会产生来自 OnMouseMove 的消息。你还应该注意，两指移动相当可靠地被检测为平移手势。当然，简单的手指点击将对应于图 10.6 中显示的直接鼠标单击信息。牢记这些指南有助于避免在为单指触摸编程时产生混淆。在项目文件夹 2_GestureDetails 中，你会发现探索 OnGesturePan 和 OnMouseMove 函数很有用，以查看它们的消息显示是如何编程的。

目前没有与右键鼠标单击直接等效的触摸手势。当然，通过提供 OnRButtonDown 函数，可以识别和处理真正的右键鼠标单击。但是，在触摸屏环境中，当需要右键按下等效项时，应识别特定手势并提供适当的编码，以便执行所需的程序操作。按压并点击手势可以作为右键单击等效项，使用其函数 OnGesturePressAndTap。两指点击也可作为右键单击的替代方案。

至此，我们已相当彻底地讨论了 GestureDetails 程序。每个手势处理程序函数都已包含在项目中，并带有消息显示，以在检测手势时显示手势参数。我们已介绍了 OnGestureRotate 和 OnGestureTwoFingerTap 以及 OnLButtonDown 函数的详细信息。其余函数的审查留给读者作为任务。你会发现消息创建非常相似。但是，我们确实注意到 OnGesturePan 的显示消息中包含了两个额外变量。计算变量“dx”和“dy”表示创建平移手势的手指移动动态。

### 10.4 在 SimpleAnimate 示例中使用手势

我们在第 10.1 节中使用 SimpleAnimate 面孔开始讨论手势。我们现在将继续回顾 SimpleAnimate 项目，开发我们在第 5.4 节中最初介绍的程序的手势版本。

考虑示例项目 Chap10_3_TouchSimpleAnimate。要开始讨论该程序，请单击 .sln 文件并将其加载到 Visual C++ 开发环境中。如果你生成并执行该项目，你应该会在启动显示中看到触摸屏公告，以及类似于图 10.7 的一些手势说明。如提示中所述，简单面孔将响应鼠标输入和触摸手势。当然，鼠标单击也将继续在菜单和工具栏上正常工作。当你开始做手势时，文本将不再显示，但简单图像将保留，你可以使用手势对其进行操作。通过几个手势，你应该能够创建图 10.8 所示的显示。如果需要，触摸（或单击）新建文档工具栏项将清除显示，初始化简单面孔并重复提示。

![](img/38091df2d0fa8b61e4b8117934be7c84_408_0.png)

图 10.7 TouchSimpleAnimate 的开机屏幕

我们现在将查看支持显示并允许各种手势生效的代码。当然，OnNewDocument 函数是程序的起点。此处未显示清单，但你可以在开发环境中通过几次单击找到它。对于 TouchSimpleAnimate，函数 OnNewDocument 与之前为 FirstGesture 项目（基于表 5.13 中的原始 SimpleAnimate）在表 10.1 中展示的形式非常相似。JustStarting 变量再次在 OnNewDocument 中初始化，并用于管理启动显示，如本项目的 OnDraw 函数（如表 10.10 所示）中所见。在 OnDraw 的第 07 行，测试 JustStarting 变量，如果为真，则调用 StartUpDisplay 函数。然后该函数启用

![](img/38091df2d0fa8b61e4b8117934be7c84_409_0.png)

图 10.8 几个手势后的简单面孔

### 表 10.10 TouchSimpleAnimateView.cpp 中的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CTouchSimpleAnimateView::OnDraw(CDC* pDC)
03 {
04     CTouchSimpleAnimateDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); // if (pDoc) return;
06     // TODO: add draw code for native data here
07     if (pDoc->JustStarting == TRUE) StartUpDisplay();
08     pDoc->JustStarting = FALSE;
09     pDC->SelectObject(&m_BluePen);
10     pDC->TextOut(25, 25, m_Message);
11     m_Message = "";
12     CPoint RFPoint[100]; CPoint RLPoint[100];
13     RotateFunc(pDoc->Point, pDoc->LPoint, RFPoint, RLPoint,
14     pDoc->NumLines, m_RotAngle);
15     for (int i = 0; i < pDoc->NumLines; i++) {
16     int Fx = (int)(m_ZoomMult*RFPoint[i].x + pDoc->NoseTip.x);
17     int Fy = (int)(m_ZoomMult*RFPoint[i].y + pDoc->NoseTip.y);
18     int Lx = (int)(m_ZoomMult*RLPoint[i].x + pDoc->NoseTip.x);
19     int Ly = (int)(m_ZoomMult*RLPoint[i].y + pDoc->NoseTip.y);
20     pDC->MoveTo(Fx, Fy);
21     pDC->LineTo(Lx, Ly);
22 }
23 }
```

OnGestureRotate 函数并按照 GestureDetails 项目中表 10.6 的模式测试触摸屏输入的可用性。它生成初始提示以识别触摸屏可能性。然后，StartUpDisplay 函数中的附加代码将文本输出发送到屏幕，以在图 10.7 所示的 TouchSimpleAnimate 初始窗口中提供手势说明。

在表 10.10 中，执行 StartUpDisplay 后，第 08 行将 JustStarting 设置为 false，然后准备一支蓝色笔用于绘图。第 10 行和第 11 行管理在 OnMouseMove 或 OnGesturePan 中设置的消息变量，这将在第 10.4.3 节中讨论。第 12 行声明一组新的起始点和终止点，当 OnGestureRotate 函数变为活动状态时，这些点用于存储旋转后的图像。数组 RFPoint 将存储定义我们简单图像的线条的旋转后起始点。数组 RLPoint 将存储图像线条的旋转后终止点。然后，旋转函数 RotateFunc（参见表 10.11）被


第 13 行和第 14 行用于获取原始图像点并通过旋转角度 m_RotAngle 对其进行旋转。RotateFunc 的参数列表包括图像的 FPoint 和 LPoint 数组，以及将保存旋转后图像线条的 RFPoint 和 RLPoint。当然，最后一个参数 m_RotAngle 是图像所需的旋转角度。最后，第 15–22 行的 for 循环在屏幕上绘制旋转后的图像。请注意，第 16–19 行包含缩放乘数因子 m_ZoomMult，并且缩放后的图像继续相对于鼻尖的 x 和 y 坐标定位。

#### 10.4.1 实现图像旋转

如表 10.11 所示的旋转函数在识别到旋转手势时实际执行图像旋转。当前旋转角度的内存由视图类成员变量 m_RotAngle 保存。它作为 Angle 在表 10.11 中 RotateFunc 的参数列表（第 02 行和第 03 行）中接收。还显示为参数的是指向线条起点数组（SPoint）、线条终点数组（EPoint）、旋转后起点数组（RSPoint）和旋转后终点数组（REPoint）的指针。请注意，SPoints 和 EPoints 对应存储的图像，而 RSPoints 和 REPoints 用于显示目的。旋转角度的正弦和余弦在第 05 行获取，并在第 07–14 行的 for 循环中应用。熟悉的旋转方程（第 8.2 节）在第 10–13 行中应用，以获取旋转后起点和终点的数组。

TouchSimpleAnimate 旋转过程中的另一个步骤是从手势函数 OnGestureRotate 控制视图类成员变量 m_RotAngle。第 10.3 节的 GestureDetails 项目允许在手势操作期间检查每个手势中的参数。对第 10.3 节中旋转手势的仔细观察表明，旋转角度（以弧度为单位）在每个旋转手势开始时为零，并测量手势旋转角度直到手势结束。在本示例中，我们对旋转手势采用了增量方法，以便在手势进行时图像旋转看起来平滑。此外，旋转结果由图像方向保留，新的图像旋转从上一次结束的地方开始（而不返回到零位置）。

表 10.12 列出了用于旋转我们简单人脸的 OnGestureRotate。这里我们只关注旋转角度，而不关心旋转中心。我们的旋转将围绕鼻尖进行，由 RotateFunc 和 OnDraw 的显示循环控制。表 10.12 的第 05 行在旋转手势开始时初始化变量 m_SavdblAngle。第 06 行随后计算自手势函数上一个周期以来的角度变化“DeltaAngle”。请记住，只要识别到旋转手势，OnGestureRotate 函数就会继续循环。在每个周期中，第 11 行递增 m_RotAngle 变量，第 12 行导致重新绘制图像，以便人脸旋转倾向于跟随手势旋转。第 07–09 行通过限制 DeltaAngle 来限制虚假旋转。第 10 行捕获当前旋转角度的值，以供第 06 行在 OnGestureRotate 的下一个周期中使用。请注意，当旋转手势结束并开始新的旋转手势时，变量 m_SavdblAngle 将重置为零。变量 m_RotAngle 将保持不变（固定人脸位置），直到新手势进行并再次开始循环手势函数。

#### 10.4.2 考虑其他手势函数

上述旋转手势策略是本项目中最复杂的手势实现，该项目为我们的简单动画示例带来了触摸屏控制。基于函数 OnGestureZoom 的捏合/缩放操作遵循第 10.2.2 节中 FirstGesture 项目的模式。此处使用的 OnGestureZoom 函数与前面在表 10.4 中展示的相同，表 10.10 中 OnDraw 函数的第 16–19 行代码也遵循第 10.2 节 FirstGesture 项目的模式。

本项目中其余手势函数有两个，分别是 OnGestureTwoFingerTap 和 OnGesturePressAndTap。我们使用按压和轻触手势来启动简单动画。两指轻触用于将图像重置为窗口左上角的起始点，并停止动画（如果正在运行）。

OnGesturePressAndTap 的代码如表 10.13 所示。它仅包含几条用于启动动画的重要语句。第 06 行将鼻尖位置设置为发生“按压”触摸的位置。第 07 行将计时器 1 设置为 500 毫秒，第 08 行更新窗口，导致人脸移动到按压点。随着计时器“滴答”作响，将调用 OnTimer 消息处理程序，并实际从新位置开始执行动画。此处使用的 OnTimer 函数与第 5.4 节中首次讨论 SimpleAnimate 项目时的相同（表 5.18）。

表 10.13 TouchSimpleAnimateView.cpp 中的 OnGesturePressAndTap 列表

```
01 /* This is a listing of OnGesturePressAndTap */
02 BOOL CTouchSimpleAnimateView::OnGesturePressAndTap(CPoint ptPress,
03 long lDelta)
04 {
05 CTouchSimpleAnimateDoc* pDoc = GetDocument();
06 pDoc->NoseTip = ptPress;
07 SetTimer(1, 500, NULL);
08 pDoc->UpdateAllViews(NULL);
09 return TRUE;
10 }
```

表 10.14 展示了 OnGestureTwoFingerTap 的代码。此函数的目的是将图像重置到起始点，并从图像中移除缩放和旋转。探索该函数，我们看到第 05 行通过终止计时器停止动画，第 06 行和第 07 行将缩放因子恢复为 1，同时将旋转角度设置为零。在标识文档后，第 09 行和第 10 行将图像返回到左上角，最后，第 11 行更新视图。

表 10.14 TouchSimpleAnimateView.cpp 中的 OnGestureTwoFingerTap 列表

| 行 | 代码 |
|------|------|
| 01 | /* This is a listing of OnGestureTwoFingerTap */ |
| 02 | BOOL CTouchSimpleAnimateView::OnGestureTwoFingerTap |
| 03 | (CPoint pCenter) |
| 04 | { |
| 05 | KillTimer(1); |
| 06 | m_ZoomMult = 1; |
| 07 | m_RotAngle = 0; |
| 08 | CTouchSimpleAnimateDoc* pDoc = GetDocument(); |
| 09 | pDoc->m_NoseTip.x = 100; |
| 10 | pDoc->m_NoseTip.y = 100; |
| 11 | pDoc->UpdateAllViews(NULL); |
| 12 | return TRUE; |
| 13 | } |

#### 10.4.3 管理鼠标操作

如前所述，此 TouchSimpleAnimate 项目已开发为使用手势和鼠标移动来移动人脸图像。传统鼠标按钮的单击由 OnLButtonDown 和 OnLButtonUp 处理，它们与第 5 章中保持不变（例如，参见表 5.15）。快速单指轻触也会触发这些函数，图像将跟随轻触。按住左键移动鼠标将触发 OnMouseMove（表 10.15），图像将跟随鼠标，如同早先的 SimpleAnimate 项目一样。第 07 行在鼠标移动时设置鼻尖位置，第 09 行在鼠标移动时重新绘制窗口。我们还在第 08 行插入了一条“消息”，以便 OnDraw 可以在程序窗口中显示“Now in MouseMove”（表 10.10 的第 10 行）。插入此消息是因为单指水平滑动通常会触发 OnMouseMove 函数，用户可以通过单指手势控制人脸位置。此消息旨在标识 OnMouseMove 何时处于活动状态。

表 10.15 TouchSimpleAnimateView.cpp 中的 OnMouseMove 列表

```
01 /* This is a listing of OnMouseMove */
02 void CTouchSimpleAnimateView::OnMouseMove(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CTouchSimpleAnimateDoc* pDoc = GetDocument();
06     if (m_LeftDown == "Yes")
07     {
08         pDoc->NoseTip = p;
09         m_Message.Format(L"Now in MouseMove");
10         pDoc->UpdateAllViews(NULL);
11         CView::OnMouseMove(nFlags, point);
12     }
```




另一方面，在大致垂直方向上的单指移动通常会触发我们在表 10.16 中展示的 OnGesturePan 函数。当识别到双指平移手势时，也会触发该函数。我们在本项目中同时包含了 OnMouseMove 和 OnGesturePan，以便手指触摸能可靠地导致简单面部的移动。我们在两个函数中都包含了显示消息，以便此示例项目能够演示两个函数激活的差异。

现在请参考表 10.16 中的 OnGesturePan 函数，我们可以在第 02 行看到，当手势被识别时，CPoint 对象 ptFrom 和 ptTo 被传入函数。只要手势持续，它们就会被更新。第 05 行使用 CPoint 对象 Delta 获取平移位置的变化，第 06 行和第 07 行在每次函数循环中对鼻尖位置进行增量更改。当第 09 行更新窗口时，图像似乎与平移动作成比例地移动。当然，第 08 行生成的消息表明 OnGesturePan 处于活动状态。

我们使用 OnGesturePan 中 ptFrom 和 ptTo 的差值来控制面部的移动。结果，面部随平移手势成比例移动，但鼻尖并不完全跟随手指位置。在平移期间，可以使用 ptFrom 或 ptTo 来定位鼻尖，以便面部位置可由平移手指控制。我们采用了 "Delta" 策略，因为在缩放或旋转过程中的偶然或意外手指触摸可能会触发平移手势并导致面部位置的意外更改。使用 Delta 策略时，意外触发平移手势的影响要小得多。如果需要，也可以对 Delta 应用限制。

#### 表 10.16 TouchSimpleAnimateView.cpp 中的 OnGesturePan 清单

```
01 //* This is a listing of OnGesturePan #/
02 BOOL CTouchSimpleAnimateView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04    CTouchSimpleAnimateDoc* pDoc = GetDocument();
05    CPoint Delta = ptTo - ptFrom;
06    pDoc->NoseTip.x += Delta.x;
07    pDoc->NoseTip.y += Delta.y;
08    m_Message.Format(_T("Now Panning"));
09    pDoc->UpdateAllViews(NULL);
10   return TRUE;
11 }
```

### 10.5 与“RegisterTouchWindow”的触摸交互

在 10.2–10.4 节中讨论的手势函数为管理用户交互的触摸屏输入提供了一种非常便捷的方法。然而，还有一条可选路径，它依赖于直接检测并响应显示屏上的每次触摸。用于实现这种直接方法的函数是 OnTouchInputs 和 OnTouchInput。在 MFC 项目中，通过在程序开始执行时调用函数 RegisterTouchWindow 来使这些函数可用。与手势函数相比，这些函数为管理触摸屏输入提供了一种非常灵活（但可能不那么便捷）的方法。然而，应当注意的是，通过调用 RegisterTouchWindow 激活此选项目前排除了同时使用手势函数方法的可能性。

在下面的子节中，我们将考虑 OnTouchInputs 和 OnTouchInput 这两个函数。我们将通过在触摸屏交互期间显示其参数值来演示这些函数的特征行为。最后，我们将重点关注 OnTouchInput 函数提供的方法，并将在 10.6 节中通过两个示例进一步考虑该函数。

#### 10.5.1 探索 OnTouchInputs 函数

示例程序 TouchArray 已准备就绪，以展示从 OnTouchInputs 函数可用的触摸详细信息。该项目位于 Chap104_TouchArray 中。当然，单击解决方案文件将允许您在开发环境中探索它。构建并执行它将显示其操作及其提供的非常详细信息的示例。图 10.9 显示了程序的示例文本输出，包括每个接触手指的屏幕坐标。我们

![](img/38091df2d0fa8b61e4b8117934be7c84_418_0.png)

图 10.9 带有五个触摸点的 TouchArray 显示

将很快仔细查看编程。但是，简要地说，显示显示程序窗口本身的屏幕坐标，并且还指示当前触摸点的数量（在此情况下为五个）。然后显示每个活动接触的触摸编号，以及每个触摸点的坐标（两种形式）。当您运行此程序并亲自触摸屏幕时，当您移动手指时，您将看到所有值都适当变化。

开发此项目的关键是创建虚函数 OnTouchInputs。遵循以前项目中 OnGesture 函数的模式（例如 10.2 节），OnTouchInputs 的初始声明位于基类 CWnd 中。可以通过在 CWnd 的函数列表中找到它并右键单击以定位其声明来查看。我们的 OnTouchInputs 实现是通过向视图类添加虚函数创建的，使用与以前用于 OnGesture 函数相同的方法（图 10.4）。表 10.17 显示了 TouchArray 项目中 OnTouchInputs 函数的详细信息。参数列表包含一个整数变量，用于当前正在接收的触摸输入数量 (nInputsCount)，以及一个指向输入数据数组 (pInputs) 的指针 (PTOUCHINPUT)。

#### 表 10.17 TouchArrayView.cpp 中的 OnTouchInputs 清单

```
01 /* This is a listing of OnTouchInputs #*/
02 BOOL CTouchArrayView::OnTouchInputs(UINT nInputsCount,
03 PTOUCHINPUT pInputs)
04 {
05 m_NumTouches = nInputsCount;
06 for (int i=0; i < m_NumTouches; i++) {
07 m_TouchArray[i].x = pInputs[i].x;
08 m_TouchArray[i].y = pInputs[i].y;
09 }
10 RedrawWindow();
11 return true;
12 }
```

pInputs 数组中的条目采用结构格式，包含关于每个当前屏幕触摸点的多个详细信息。结构中的前两项是触摸坐标，也是我们主要关注的。其余项超出了本工作的范围，但对于更高级的编程策略很重要。数组条目 pInputs[i].x 和 pInputs[i].y 表示每个触摸点在显示屏幕坐标中的位置，其中整个屏幕（而不仅仅是窗口）的左上角位于 0,0。坐标单位是像素的百分之一。表 10.17 中我们的 for 循环（第 06–09 行）将触摸点坐标存储在 CPoint 对象数组 m_TouchArray 中，以使其可作为视图类的成员变量使用。成员变量 m_NumTouches 包含活动触摸的数量（第 05 行）。OnTouchInputs 函数会持续循环，只要至少有一个触摸点发生。第 10 行在每个循环中执行对 RedrawWindow 的调用。在此示例中，我们只是使用 OnTouchInputs 将函数参数作为视图类成员变量捕获，以便由 OnDraw 显示。但是，当然，还有许多其他可能性。

TouchArray 的 OnDraw 函数现在显示在表 10.18 中。第 07 行的添加代码的第一行调用函数 RegisterTouchWindow。此函数调用是激活 OnTouchInputs 函数及其合作函数 OnTouchInput 所必需的，该函数

#### 表 10.18 TouchArrayView.cpp 中的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CTouchArrayView::OnDraw(CDC* pDC) {
03 CTouchArrayDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 RegisterTouchWindow();
08 CRect WinRect; int nIntpts;
09 GetWindowRect(WinRect);
10 nIntpts = GetSystemMetrics(SM_MAXIMUMTOUCHES);
11 CString Buffer;
12 Buffer.Format(L"Touch input available with %d touch points,", nIntpts);
13 pDC->TextOut(10, 15, Buffer);
14 Buffer.Format(L"Coordinates of the window on the display screen (in pixels)");
15 pDC->TextOut(125, 50, Buffer);
16 Buffer.Format(L" LeftX TopY RightX BottomY ");
17 pDC->TextOut(150, 75, Buffer);
18 Buffer.Format(L" %d %d %d %d", WinRect.left,
19 WinRect.top, WinRect.right, WinRect.bottom);
20 pDC->TextOut(150, 100, Buffer);
21 Buffer.Format(L" %d touch input(s) currently detected. ", m_NumTouches);
22 pDC->TextOut(10, 135, Buffer);
23 Buffer.Format(L" Display Screen Window ");
24 pDC->TextOut(130, 170, Buffer);
25 Buffer.Format(L"Touch Number XYCoordinates XYCoordinates ");
26 pDC->TextOut(75, 190, Buffer);
27 for (int i = 0; i < m_NumTouches; i++) {
28 Buffer.Format(L" %d, %d, ", m_TouchArray[i].x, m_TouchArray[i].y);
29 pDC->TextOut(100, 215 + 25 * i, Buffer);
30 }
31 for (int i = 0; i < m_NumTouches; i++) {
32 int TouchedX = m_TouchArray[i].x / 100 - WinRect.left;
33 int TouchedY = m_TouchArray[i].y / 100 - WinRect.top;
34 Buffer.Format(L"%d, %d", TouchedX, TouchedY);
35 pDC->TextOut(415, 215 + 25 * i, Buffer);
36 }
37 SetTimer(1, 250, NULL);
38 }
```

我们将在下一节中讨论。应当注意的是，调用 RegisterTouchWindow 会禁用我们一直在考虑的 OnGesture 函数，这些函数将在以后更广泛地讨论。





第11章。第08–10行收集当前窗口矩形的屏幕位置以及可用触点数量的信息。第12–20行随后以带标签的格式输出这些信息。我们关心窗口位置是因为来自 pInputs 的原始坐标值是屏幕（而非窗口）坐标。第21–36行显示并标记从 OnTouchInputs 函数获得的成员变量数据。第21行和第22行输出当前活动触点数 m_NumTouches。第27–30行的 for 循环直接从 OnTouchInputs 显示触点编号和原始坐标值。这些显示的值明显以百分之一为单位，并参考屏幕。第31–36行通过除以 100 并将参考坐标从屏幕左上角移到当前窗口左上角来处理 m_TouchArray。

表10.18中 OnDraw 第37行的最后一行代码设置了一个定时器。相应的 OnTimer 函数只是将 m_NumTouches 设置为零并重绘窗口。在发生屏幕触摸时，OnDraw 由 OnTouchInputs 的循环反复执行。这会反复更新窗口图像。当屏幕触摸移除时，OnTouchInputs 不会执行，最后的触摸信息将保留在窗口中，除非将其清除。当 SetTimer(1,250, NULL) 在 OnDraw 结束时生效，OnTimer 函数将在最后一次触摸后 250 毫秒执行。这将刷新显示，并将 m_NumTouches 设置为零。当然，当 OnTouchInputs 在存在屏幕触摸的情况下循环时，OnDraw 会被反复调用，第37行只是在每个周期继续重置定时器，直到最后一次触摸被移除。在程序运行期间仔细观察项目窗口（图10.9），将显示在屏幕触摸结束时清除输出的短暂延迟。

#### 10.5.2 考虑 OnTouchInput 函数

上一节介绍了使用直接触摸函数进行触摸屏交互的可能性。我们特别详细讨论了 OnTouchInputs 函数。通过调用 RegisterTouchWindow 提供的替代函数是 OnTouchInput。该函数的操作方式与第10.5.1节的 OnTouchInputs 函数非常相似。然而，它一次只关注一个触点，并且管理起来相对容易一些。我们准备了 Chap105_TouchPoint 示例项目来演示其操作。构建并执行此项目并进行几次屏幕触摸后，将得到类似于图10.10的窗口。在此情况下，显示指示正在接收四个手指触摸。还会显示将最近触摸指定为编号“3”，以及其以像素为单位的窗口坐标（当然，编号“0”将是第一个触摸）。在最后接收到的触点处绘制一个带有像素的小方块。

![](img/38091df2d0fa8b61e4b8117934be7c84_422_0.png)

图10.10 带有四个触点的 TouchPoint 显示

我们现在可以从包含虚函数 OnTouchInput 清单的表10.19开始，考虑 TouchPoint 项目的编程。它以与添加 OnGesture 函数（例如第10.2节）相同的方式，使用“添加函数”添加到视图类中。表10.19的函数声明（第2行和第3行）显示 pt 中的当前点坐标、最新点的输入编号 nInputNumber、当前输入数 nInputsCount 以及最新点 pInput 的 PTOUCHPOINT 数据结构。pt 中的坐标是相对于窗口原点的像素。pInput 中的坐标是以像素百分之一为单位，并相对于

表10.19 TouchPointView.cpp 中的 OnTouchInput 清单

```
/* This is a listing of OnTouchInput */
BOOL CTouchPointView::OnTouchInput(CPoint pt, int nInputNumber,
int nNumsCount, PTOUCHINPUT pInput)
{
    m_InNum = nInputNumber;
    m_InCount = nNumsCount;
    m_TouchPoint = pt;
    RedrawWindow();
    return true;
}
```

display screen origin. 我们添加到此函数的代码（第05–07行）只是在接收触摸期间的 OnTouchInput 循环中，使用成员变量 m_InNum、m_InCount 和 m_TouchPoint 来捕获相应的函数参数。当然，第08行会在检测到触摸时持续重绘窗口。

表10.20显示了 OnDraw 函数，它维护触摸屏结果的显示。OnDraw 的第07行激活 RegisterTouchWindow。然后第08–12行获取并显示触摸屏功能。在第13–15行，显示当前输入数，同时提醒 OnTouchInput 中的参数名。只要当前触摸输入正在循环 OnTouchInput 函数，第16行的 if 语句就会执行。这样，第17–24行将显示最后接收到的触点的编号和坐标值。第25–28行在最后触点处显示一个像素，并在其周围显示一个小方块。第29行的 SetTimer 函数允许 OnDraw 函数在手指触摸移除后重置。OnTimer 函数只是将 m_InCount 设置为零并重绘窗口，以便清除触摸屏文本。我们保留了像素和方块，以便可以看到最后释放的手指触摸。

Table 10.20 Listing of OnDraw from TouchPointView.cpp

```
01 void CTouchPointView::OnDraw(CDC* pDC)
02 {
03 CTouchPointDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 RegisterTouchWindow();
08 int nInputs;
09 nInputs = GetSystemMetrics(SM_MAXIMUMTOUCHES);
10 CString Buffer;
11 Buffer.Format(L"Touch input available with %d touch points. ", nInputs);
12 pDC->TextOut(10, 25, Buffer);
13 Buffer.Format(L"Receiving %d touch input(s) " nInputsCount),
14 m_InCount);
15 pDC->TextOut(100, 75, Buffer);
16 if (m_InCount > 0) {
17 Buffer.Format(L"Last touch received designated as \' %d\"
18 (nInputNumber", m_InNum);
19 pDC->TextOut(100, 125, Buffer);
20 Buffer.Format(L"Pixel Coordinates of last touch point in window (pt)");
21 pDC->TextOut(100, 150, Buffer);
22 Buffer.Format(L"%d, %d", m_TouchPoint.x, m_TouchPoint.y);
23 pDC->TextOut(100, 175, Buffer);
24 }
25 CPoint RectPoint = m_TouchPoint;
26 pDC->Rectangle(RectPoint.x - 5, RectPoint.y - 5, RectPoint.x + 5,
27 RectPoint.y + 5);
28 pDC->SetPixel(RectPoint, 0);
29 SetTimer(1, 250, NULL);
30 }
```

### 10.6 使用 OnTouchInput 的绘图示例

我们预计本书的大多数读者会发现 OnGesture 函数方法是管理触摸屏输入最便捷的方式。出于这个原因，我们将手势函数作为第11章的重点。然而，RegisterTouchWindow 策略对某些应用可能具有吸引力，因此我们在此包含两个使用 OnTouchInput 函数的绘图程序示例。第一个示例应该让人想起第5章中介绍的绘图项目。相比之下，第二个示例采用旨在方便平板应用的格式。它允许绘制连续曲线以及草书形状。

#### 10.6.1 使用触摸屏进行线条绘制

Chap106_TouchLines 中包含的示例项目是一个触摸屏绘图项目（图10.11）。它基于使用 OnTouchInput 函数来检测和响应屏幕触摸。在此情况下，我们未提供鼠标单击交互，并且在显示窗口内，程序只响应屏幕触摸。然而，菜单栏和工具栏仍将对鼠标输入做出反应。图10.11 显示了带有示例绘图的 TouchLines 窗口。程序提供启动信息以指示触摸屏操作的可用性，并提供一些说明——特别是指示手指触摸将绘制一条线，而按压并轻触将开始一条新线。这类似于我们在第5–7章的原始绘图程序中使用的左键单击/右键单击方法。TouchLines 程序还包括以50单位间隔排列的像素数组和一个吸附到网格的操作，以便

![](img/38091df2d0fa8b61e4b8117934be7c84_425_0.png)

图10.11 TouchLines 项目窗口




直线易于绘制。还包含了删除线操作。它遵循第 6.1.4 节的模式，并使用事件处理程序 OnEditUndo，方式与表 6.1 中所示大致相同。在 TutorialLines 项目中，请注意工具栏按钮已通过资源视图放大，以便于触摸屏交互。“剪切”按钮激活删除线。在图 10.11 的右侧框中可能会看到一个小矩形。此标记用于指示下一次手指触摸时要绘制的线条的起点。

我们现在将通过关注其 OnDraw 函数和 OnTouchInput 来查看 TouchLines 的编程。在表 10.21 中，OnDraw 函数的第 08 行正在检查在 OnNewDocument 中初始化的 JustStarting 变量。沿用早先表 10.6 的思路，函数 StartUpDisplay 提供对触摸屏功能的检查以及一些简短提示。此外，它还调用 RegisterTouchWindow 函数以激活 OnTouchInput。OnDraw 中的第 10–12 行在窗口中放置了一组参考像素网格。网格的大小由在 OnSize 函数中设置的 m_SizeX 和 m_SizeY 确定。然后，像素网格用于吸附到网格过程

#### 表 10.21 TouchLinesView.cpp 中的 OnDraw 清单

```
/* This is a listing of OnDraw */
void CTouchLinesView::OnDraw(CDC* pDC)
{
    CTouchLinesDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    if (!pDoc) return;
    // TODO: add draw code for native data here
    if (pDoc->JustStarting) StartUpDisplay();
    pDoc->JustStarting = false;
    for (int xp = 0; xp < m_SizeX; xp += 50) {
        for (int yp = 0; yp < m_SizeY; yp += 50) {
            pDC->SetPixel(xp, yp, 0);
        }
    }
    CPoint RectDraw = pDoc->FPtoDoc[pDoc->NumLines];
    pDC->Rectangle(RectDraw.x - 5, RectDraw.y - 5, RectDraw.x + 5,
                   RectDraw.y + 5);
    pDC->SelectObject(&m_BluePen);
    for (int i = 0; i < pDoc->NumLines; i++) {
        pDC->MoveTo(pDoc->FPoint[i]);
        pDC->LineTo(pDoc->LPoint[i]);
    }
}
```

由视图类函数 NearestGridPoint 支持。我们最初在第 5.6 节中这样做过，其中 NearestGridPoint 在表 5.26 中有描述。第 13–15 行绘制小矩形，用于表示下一次手指触摸时要绘制的线条的第一个点。

最后，第 16–19 行使用蓝色笔绘制存储的图像。

表 10.22 给出了 OnTouchInput 函数的清单。请注意，第 07 行立即将触摸输入更改为最近的网格点。第 08–12 行的 if 语句检查自上次触摸以来点是否已更改。如果是，则更新成员变量 m_TouchPoint 并将 Change 设置为“是”。如果这是第二次手指触摸（用于按压和轻触），则 nInputsCount = 2 且第 11 行将 New 设置为“是”以指示新线的开始。如果 Change 为“是”且 New 为“否”，

#### 表 10.22 TouchLinesView.cpp 中的 OnTouchInput 清单

```
/* This is a listing of OnTouchInput */
BOOL CTouchLinesView::OnTouchInput(CPoint pt, int nInputNumber,
        int nInputsCount, PTOUCHINPUT pInput)
{
    CString Change, New;
    Change = "no"; New = "no";
    NearestGridPoint(&pt);
    if (pt == m_TouchPoint) {
        m_TouchPoint = pt;
        Change = "yes";
        if ((nInputsCount > 1) New = "yes";
    }
    CTouchLinesDoc* pDoc = GetDocument();
    if ((Change == "yes") && (New == "no")) {
        pDoc->FPoint[pDoc->NumLines] = m_TouchPoint;
        pDoc->LPoint[pDoc->NumLines] = m_TouchPoint;
        pDoc->NumLines++;
        pDoc->SaveNumLines = pDoc->NumLines;
    }
    pDoc->SaveNumLines = pDoc->NumLines;
    if ((Change == "yes") && (New == "yes")) {
        pDoc->NumLines = pDoc->SaveNumLines - 1;
        pDoc->LPoint[pDoc->NumLines] = pDoc->FPoint[pDoc->NumLines];
    }
    RedrawWindow();
    return true;
}
```

第 14 行的 if 语句允许将一行添加到文档中的线数据库，并递增行数。if 语句末尾的第 18 行保存绘图中的当前行数。第 20–23 行通过删除最后绘制的行并为新行更新 FPline 来启动新行（当 New = “是”时）。请注意，这种方法允许一条额外的线在显示上短暂出现，直到接收到第二次手指触摸（即“轻触”）。还应指出，检查是否发生点更改（第 08 行）和引入 SaveNumLines 变量（第 18 行）的步骤是必要的，因为每当手指触摸存在时，OnTouchInput 函数都会快速循环。OnTouchInput 不像事件处理程序那样只循环一次，而是在触摸发生期间一直执行。最后，当然，第 24 行的 RedrawWindow 保持对绘制图像的持续更新。

#### 10.6.2 使用 Scribble 绘制连续曲线

Chap10_Scribble 项目说明了使用 OnTouchInput 函数绘制连续线条的过程。构建并执行该项目将允许您简单地在其窗口中绘制或书写。图 10.12 中显示了其在平板格式中的示例。可通过使用 W+ 或 W– 工具栏按钮调整笔宽。“剪切”按钮将逐行执行删除。

与本书中的大多数项目一样，Scribble 是作为单文档 MFC 项目创建的。不过，它经过了修改，通过考虑 MFC 应用程序向导的“用户界面功能”，使其具有更友好的平板外观。在“用户界面功能”页面上，我们删除了“主框架样式”下的大多数复选标记，仅保留“最大化”和“系统菜单”为选中状态。在该页面右侧，我们保留了默认的经典菜单和经典工具栏项目。我们所做的额外调整是增大工具栏按钮的大小。经过这些调整，程序以最大化形式启动。其窗口填满屏幕，更突出的工具栏按钮使其更易于触摸。

![](img/38091df2d0fa8b61e4b8117934be7c84_429_0.png)

图 10.12 在平板环境中运行的 Scribble 项目

探索 Scribble 项目的第一步是考虑表 10.23 中的 OnDraw 函数。第 07 行测试文档类的 JustStarting 变量，并在适当时运行 StartUpDisplay 函数。启动函数测试触摸功能并运行 RegisterTouchWindow 函数以及其他初始化。它还为程序显示一些操作说明。第 08 行更新 JustStarting 变量。第 09–11 行在下一条要绘制的线条的第一个点处绘制一个小的简单矩形，以向用户提供一些指导。最后，第 12–15 行在 OnDraw 函数每次执行时绘制文档中存储的线条图像。应指出，数组 FPoint 和 LPoint 的大小已从早期的绘制示例中大幅增加，以容纳构成单个曲线和草书或印刷字母的短线条。

#### 表 10.23 ScribbleView.cpp 中的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CScribbleView::OnDraw(CDC* pDC) {
03 CScribbleDoc* pDoc = GetDocument();
04 ASSERT_VALID(pDoc);
05 if (!pDoc) return;
06 // TODO: add draw code for native data here
07 if (pDoc->JustStarting) StartUpDisplay();
08 pDoc->JustStarting = false;
09 CPoint RectDraw = pDoc->FPtoDoc[pDoc->NumLines];
10 pDC->Rectangle(RectDraw.x - 5, RectDraw.y - 5, RectDraw.x + 5,
11 RectDraw.y + 5);
12 pDC->SelectObject(&m_BluePen);
13 for (int i = 0; i < pDoc->NumLines; i++) {
14 pDC->MoveTo(pDoc->FPoint[i]); pDC->LineTo(pDoc->LPoint[i]);
15 }
16 }
```

此 Scribble 项目中的关键函数是表 10.24 中所示的 OnTouchInput 函数。该函数有多种用途。它接收单个触摸输入，并确定该触摸是否表示

新行的开始或前一行的延续。如果适当，它还会绘制一条连续线，并继续开始一条新行，在需要时刷新完整的绘制线条图像。在表 10.24 中，在处理触摸输入时，第 05–07 行通过获取文档指针来准备存储数据，并通过获取客户端设备上下文并选择蓝色笔来准备绘制线条。然后，第 08–11 行初始化一些用于决定对触摸输入做出适当响应的变量。如果触摸（或触摸的移动）表示屏幕上的新点，则第 12–20 行生效。第 12 行专门将当前触摸点与上次触摸点进行比较。如果正在处理更改的点，则第 14–18 行会考虑更改是否表示 BigChange。第 19 行随后更新成员变量 m_LastPoint。

OnTouchInput 函数的下一部分通过绘制到新点的线条来处理不是重大更改的情况。如果更改是重大更改，则会重绘当前图像并确定下一行的第一个点。第 22–27 行处理小更改情况。第 23 和 24 行将 LPoint 和下一个 FPoint 的坐标更新为触摸点的值。第 25 行绘制一条线到当前


#### 表 10.24 ScribbleView.cpp 中 OnTouchInput 的清单

```
01 /* This is a listing of OnTouchInput */
02 BOOL CScribbleView::OnTouchInput(CPoint pt, int nInputNumber,
03 int nInputsCount, PTOUCHINPUT pInput)
04 {
05 CScribbleDoc* pDoc = GetDocument();
06 CClientDC aDC(this);
07 aDC.SelectObject(&m_BluePen);
08 double DistSq, Dist;
09 double BigDist = 20;
10 CString Change, BigChange;
11 Change = "no"; BigChange = "no";
12 if (pt != m_LastPoint) {
13 Change = "yes";
14 int dx = pt.x - m_LastPoint.x;
15 int dy = pt.y - m_LastPoint.y;
16 DistSq = dx*dx + dy*dy;
17 Dist = sqrt(DistSq);
18 if (Dist > BigDist) BigChange = "yes";
19 m_LastPoint = pt;
20 }
21 int i = pDoc->NumLines;
22 if ((Change == "yes") && (BigChange == "no")) {
23 pDoc->LPoint[i] = m_LastPoint;
24 pDoc->PPoint[i + 1] = m_LastPoint;
25 aDC.MoveTo(pDoc->PPoint[i]); aDC.LineTo(pDoc->LPoint[i]);
26 pDoc->NumLines++;
27 }
28 if ((BigChange == "yes") || (Change == "no")) {
29 pDoc->FPPoint[i] = m_LastPoint;
30 RedrawWindow();
31 }
32 return TRUE;
33 }
```

触摸点（未使用 OnDraw）。第 26 行递增 NumLines。如果发生了重大变化，第 29 行通过更新 FPoint 开始一条新线，第 30 行重绘窗口并执行 OnDraw。用户应感受到的是：手指移动会绘制出一条连续的线条，而抬起手指再次触摸则允许开始一条新线。我们使用第 25 行中的绘图函数来绘制新线，不产生延迟，因为在绘制每条线段时使用 OnDraw 刷新整个图像会破坏连续性的感觉。在绘制曲线时，每条线段必然很短，出于此原因，文档类变量 FPoint 和 LPoint 的数组大小已大幅增加。

此程序的另一个功能是能够使用事件处理程序 OnEditUndo 删除最后绘制的线条。这遵循了我们之前几个绘图程序的模式（例如第 6.1.4 节）。我们还使用了工具栏上的剪切按钮来激活删除线条。此项目中提供的另一项功能是线宽调整，如同之前的项目中所用（例如第 6.5 节）。但在此情况下，我们通过工具栏 W+ 和 W- 按钮激活 OnLineWidthIncrease 和 OnLineWidthDecrease，将线宽增减 ±2 像素。

### 10.7 练习

- 1. FirstGesture 项目对窗口中心的简单面部进行缩放操作。通过添加 OnGestureRotate 函数来修改此项目，以便也围绕该中心点旋转面部。然后，添加一个双指轻点功能，该功能将移动面部的位置并将其保持在轻点位置。

- 2. 修改 GestureDetails 项目以添加简单的线条绘制。使用 OnGesturePressAndTap 移动到线条的起点，并使用 OnGestureTwoFingerTap 绘制线条。如果接收到左键单击但未响应单指触摸屏幕，则清除并刷新屏幕。

- 3. TouchSimpleAnimate 项目使用 OnMouseMove 使简单面部的鼻尖跟随触摸的指尖。按当前编码，平移手势（OnGesturePan）仅按手指移动的比例移动面部。将 OnGesturePan 更改为直接使用 pFrom 或 pTo，以便在平移时鼻尖跟踪指尖。考虑此更改对缩放和旋转手势的影响。你是否现在会看到在缩放或旋转手势开始时因偶然触摸而导致面部自发移动？

- 4. 向 OnTouchInputs 项目添加简单的线条绘制操作。当接收到四个触摸输入时，在第一个触摸点和第四个触摸点之间绘制一条线。当触摸移除时，线条绘制应清除。

- 5. 修改 Touchlines 项目以允许可调整的网格大小。网格应响应工具栏按钮上的鼠标单击（或手指轻触）而增大或减小。

- 6. 向 Scribble 项目添加线条绘制功能。按住并轻触应开始一条新线，单指轻触应绘制一条直线。当然，Scribble 仍应可用于绘制任意曲线。

## 手势和触摸屏编程的其他主题

第 10 章介绍了 Windows 触摸屏编程的基本思想。在本章中，我们将进一步探讨在各种图形应用程序中使用触摸屏的策略。你会发现，我们专注于使用 OnGesture 函数进行编程，因为这可能是通用应用程序编程最方便的方法。此处介绍的示例描述了将手势和触摸屏概念集成到我们在第 8 章和第 9 章中介绍的面向对象编程中的技术。特别是，你会看到我们已将为几何和图形应用程序开发的那些自定义类用于多个利用触摸屏环境的示例中。

本章中的第一个示例重新审视了第 6 章的绘图程序，使用触摸屏在绘图操作期间允许缩放和平移。然后，我们转而使用最初在第 8 章中开发的类来操作和动画化二维对象。图表是第 9 章的重点，我们通过介绍将图表类引入触摸屏环境的示例来结束本章。

本章和前一章中的示例通常遵循本书前几章的模式。我们在项目创建过程中使用了单文档界面和默认 MFC 格式。这样，生成的运行程序具有传统 Windows 程序典型的外观和感觉。第 10.6 节的 Scribble 项目是一个例外，我们在其中最大化了程序窗口并减少了创建标准 Windows 外观的功能。因此，可以为旨在以平板模式运行的程序创建更加平板友好的外观。图 10.12 中的照片说明了这一点。读者应牢记，在项目创建过程中格式具有灵活性。如果你想创建一个使用 MFC 应用程序且具有非标准外观或类似平板感觉的程序，请尝试项目创建过程中可用的格式。

本章以第 11.4 节中的项目 TouchGrapher+ 作为另一个面向平板的程序示例来结束。你会看到，我们再次移除了大部分 Windows 外观，并强调了触摸屏操作。添加了滑动模式，以提供我们都已在触摸屏设备上熟悉的行为。然而，在转向平板友好格式的同时，我们仍保留了鼠标功能，因此该程序在没有触摸屏的情况下也能很好地运行。

### 11.1 绘图项目中的缩放和平移

本结束章中的第一个项目进一步探讨了触摸屏编程策略。它重新审视了最初在第 5 章中介绍的绘图项目，但现在添加了缩放和平移作为便于绘图过程的工具。你会发现 Chap11_ZoomDraw 示例项目让人联想到第 5.2 节的 SimpleDraw 项目。当你将 ZoomDraw 项目导入开发环境并构建和执行它时，你将能够像最初的 Windows 程序中一样绘制线条。右键单击使程序准备好绘制一条新线。左键单击绘制一条线，连续左键单击绘制一系列连接的线条。在“编辑”菜单栏下还提供了“删除最后绘制的线条”命令，可以通过单击（或触摸）工具栏按钮上的“剪刀”图标或按左箭头键来激活。当然，现在还添加了额外功能以利用触摸屏。平移可用于在程序窗口中移动图像。缩放操作可以



用于在窗口中缩放或捏合目标区域，而两指轻触将把绘制的图像重置到其原始显示位置并移除缩放。

图 11.1 显示了使用 ZoomDraw 创建的一个简单图像。该图像以默认大小显示，难以欣赏图像中的细节。这个简单的线条画是通过创建

![](img/38091df2d0fa8b61e4b8117934be7c84_437_0.png)

图 11.1 默认大小下的 ZoomDraw 示例图像视图

![](img/38091df2d0fa8b61e4b8117934be7c84_437_1.png)

图 11.2 带缩放的 ZoomDraw 示例视图

表 11.1 ZoomDrawView.cpp 中 OnDraw 的清单

```
01 /* This is a listing of OnDraw */
02 void CZoomDrawView::OnDraw(CDC* pDC)
03 {
04 CZoomDrawDoc* pDoc = GetDocument();
05 ASSERT_VALID(pDoc); if (!pDoc) return;
06 //TODO: add draw code for native data here
07 if (pDoc->JustStarting == true) StartUpDisplay();
08 pDoc->JustStarting = false;
09 double NFPointX[100], NFPointY[100], NLPointX[100], NLPointY[100];
10 for (int i = 0; i < pDoc->NumLines; i++) {
11 NFPointX[i] = m_ZoomMult*pDoc->FPoint[i].x + m_ZShiftX + m_ShiftX;
12 NFPointY[i] = m_ZoomMult*pDoc->FPoint[i].y + m_ZShiftY + m_ShiftY;
13 NLPointX[i] = m_ZoomMult*pDoc->LPoint[i].x + m_ZShiftX + m_ShiftX;
14 NLPointY[i] = m_ZoomMult*pDoc->LPoint[i].y + m_ZShiftY + m_ShiftY;
15 }
16 pDC->SelectObject(&m_BluePen);
17 for (int i = 0; i < pDoc->NumLines; i++) {
18 pDC->MoveTo(int(NFPointX[i]), int(NFPointY[i]));
19 pDC->LineTo(int(NLPointX[i]), int(NLPointY[i]));
20 }
21 }
```

使用此默认大小的外部三角形。然后通过紧缩缩放效果完成了内部细节。在使用缩放和平移功能进行几次手势操作后，图 11.1 三角形图像的完整细节在图 11.2 中变得清晰。

我们现在将探讨 ZoomDraw 项目背后的编程。遵循我们惯常的模式，我们将讨论代码中最关键方面的细节，并邀请读者在 Visual Studio 开发环境中进一步探索项目代码的完整细节。OnNewDocument 函数在 ZoomDraw 中内容很少。它只是将 JustStarting 变量设置为 true，并将其他文档变量 NumLines、FPoint[0].x 和 FPoint[0].y 初始化为零。随着项目继续执行，OnDraw 函数首先生效，然后在程序运行过程中响应触摸屏手势频繁执行 OnDraw。OnDraw 如表 11.1 所示。第 07 行执行 StartUpDisplay 函数，该函数测试触摸屏功能并显示一些提示作为手势交互的参考。第 08 行将 JustStarting 设置为 false。第 09 行声明一组新的点坐标。这些坐标用于在修改和显示存储的线条图像的同时，结合缩放和平移操作的效果。第 10–15 行通过包含与平移手势相关的基本图像偏移（m_ShiftX, m_ShiftY）以及为缩放校正所做的额外偏移（m_ZShiftX, m_ZShiftY）来修改所有存储的线条。这旨在缩放进行时保持适当的屏幕位置。当然，请注意，变量 m_ZoomMult 通过在第 11–14 行中的乘法不断调整图像大小（缩放或捏合）。最后，OnDraw 中第 17–20 行的 for 循环将每条线条放置在显示上。

#### 11.1.1 实现缩放和平移操作

在 ZoomDraw 项目中，我们将绘图操作限制为普通鼠标单击。我们保留手势用于控制绘制线条图像的显示。缩放在 OnGestureZoom 函数中进行，其中 m_ZoomMult 被调整，同时尽可能保持显示区域内缩放区域的位置。表 11.2 显示了该项目中 OnGestureZoom 的详细信息。第 04 行使用变量 ZPixX 和 ZPixY 在显示器上以像素坐标捕获缩放手势的位置。然后，第 05 行和第 06 行计算点 (ZPixX, ZPixY) 所表示的存储图像内的坐标 (ZCoordX, ZCoordY)。会对当前缩放因子和偏移变量值进行调整。第 07 行为 ZoomInc 设置一个临时值。第 08 行的 if 语句测试是否正在进行显著的缩放手势。如果是，第 09–14 行将建立缩放因子的值，包括保持平滑缩放的限制以及缩放因子的最大值和最小值限制。第 15 行和第 16 行计算 m_ZShiftX 和 m_ZShiftY 偏移量，以便在 OnDraw 执行时保持缩放区域在屏幕上的位置。第 17 行为下面讨论的可能平移做准备。

在本项目中，我们使用 OnGestureZoom 函数不仅实现第 08–16 行定义的缩放，还提供平移功能。

表 11.2 ZoomDrawView.cpp 中 OnGestureZoom 的清单

```
01 /* This is a listing of OnGestureZoom */
02 BOOL CZoomDrawView::OnGestureZoom(CPoint ptCenter, long lDelta)
03 {
04     int ZPixX = ptCenter.x, ZPixY = ptCenter.y;
05     m_ZCoordX = (ZPixX - m_ZShiftX - m_ShiftX) / m_ZoomMult;
06     m_ZCoordY = (ZPixY - m_ZShiftY - m_ShiftY) / m_ZoomMult;
07     double ZoomInc = lDelta;
08     if (abs(ZoomInc) >= 1) {
09         double ZoomIncLim = 5.; double ZoomScale = 0.025;
10         if (ZoomInc > ZoomIncLim) ZoomInc = ZoomIncLim;
11         if (ZoomInc < -ZoomIncLim) ZoomInc = -ZoomIncLim;
12         m_ZoomMult += ZoomScale*ZoomInc;
13         if (m_ZoomMult > 5) m_ZoomMult = 5;
14         if (m_ZoomMult < 1 / 5.) m_ZoomMult = 1 / 5.;
15         m_ZShiftX = ZPixX - (int(5 + m_ZoomMult*m_ZCoordX)) - m_ShiftX;
16         m_ZShiftY = ZPixY - (int(5 + m_ZoomMult*m_ZCoordY)) - m_ShiftY;
17         m_SaveX = ZPixX; m_SaveY = ZPixY;
18     }
19     if (abs(ZoomInc) < 1) {
20         int dx = ZPixX - m_SaveX;
21         int dy = ZPixY - m_SaveY;
22         m_ShiftX = m_ShiftX + dx;
23         m_ShiftY = m_ShiftY + dy;
24     }
25     m_SaveX = ZPixX;
26     m_SaveY = ZPixY;
27     RedrawWindow();
28     return TRUE;
29 }
```

缩放内的平移由表 11.2 中的第 19–24 行实现。第 19 行的 if 语句识别出有限缩放操作的情况，尽管仍在检测缩放操作且缩放函数仍在循环。第 20 行和第 21 行计算自上次循环以来的运动增量，第 22 行和第 23 行计算图像中的相应偏移量 (m_ShiftX, m_ShiftY)。这些值将在 OnDraw 再次执行时适当移动图像。第 25 行和第 26 行保存当前像素位置，然后第 27 行刷新显示的图像。

缩放操作期间旨在为用户提供的感觉是图像缩放和平移应显得连续。OnGestureZoom 和 OnDraw 的持续循环交互倾向于提供这种感觉。OnDraw（在表 11.1 中）第 11–14 行的方程更新显示坐标，第 17–19 行在缩放/重绘循环进行时绘制显示。

#### 11.1.2 使用 OnGesturePan 进行平移

除了在缩放操作期间可能进行平移之外，用户很可能只是触摸屏幕，意图移动显示的图像。对于这种情况，我们已激活 OnGesturePan 函数，如表 11.3 所示。函数参数 ptFrom 和 ptTo 在函数执行时非常方便地捕获平移手势所暗示的移动。第 04 行和第 05 行传递 OnGesturePan 此次循环期间 x 和 y 坐标的变化（请记住，只要检测到平移手势，函数就会继续循环）。然后，第 06 行和第 07 行相应地递增偏移成员变量 (m_ShiftX, m_ShiftY)，并由第 08 行刷新窗口。在这种情况下，OnDraw 和 OnGesturePan 之间的循环提供了显示的图像随平移手势成比例移动的感觉。

表 11.3 ZoomDrawView.cpp 中 OnGesturePan 的清单

```
01 /* This is a listing of OnGesturePan */
02 BOOL CZoomDrawView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04     int dx = ptTo.x - ptFrom.x;
05     int dy = ptTo.y - ptFrom.y;
06     m_ShiftX = m_ShiftX + dx;
07     m_ShiftY = m_ShiftY + dy;
08     RedrawWindow();
09     return true;
10 }
```





#### 11.1.3 使用鼠标函数进行绘制和平移

在 ZoomDraw 项目中，我们已使用常规鼠标交互进行绘图操作。当然，这遵循了第 5 章初始绘图项目的模式。此外，我们还针对触摸屏操作添加了一些特殊考虑。首先，GetMessageExtraInfo 函数已被用于防止因意外触摸屏幕而进行绘制（请回顾，屏幕触摸可视为左键单击）。其次，我们包含了缩放和平移的修正，以便在接收到鼠标单击时，可从光标位置确定预期的图像点。第三，我们使得在 OnMouseMove 处于活动状态时，可以通过屏幕触摸进行平移。

表 11.4 显示了 OnLButtonDown 的消息处理程序。在这里，您可以在第 06 行看到，我们关注获取按钮单击详细信息。如前所述，Info 变量对于“真实”鼠标单击为零。因此，第 07 行的 if 语句允许常规鼠标绘制继续，我们使用第 09–12 行的公式来恢复预期的图像点，同时修正当前图像偏移和缩放状态。第 13 行和第 14 行保存下一行的第一个点并更新 NumLines。然后，第 15 行刷新显示，包括新线。

#### 表 11.4 ZoomDrawView.cpp 中的 OnLButtonDown 列表

```
01 /* This is a listing of OnLButtonDown */
02 void CZoomDrawView::OnLButtonDown(UINT nFlags, CPoint point)
03 {
04     // TODO: Add your message handler code here and/or call default
05     CZoomDrawDoc* pDoc = GetDocument();
06     long Info = GetMessageExtraInfo();
07     if (Info == 0) {
08         int i = pDoc->NumLines;
09         pDoc->Point[i].x = int(.5 + ((point.x - m_ZShiftX - m_ShiftX) /
10         m_ZoomMult);
11         pDoc->Point[i].y = int(.5 + ((point.y - m_ZShiftY - m_ShiftY) /
12         m_ZoomMult);
13         pDoc->Point[i+1] = pDoc->Point[i];
14         pDoc->NumLines++;
15         pDoc->UpdateAllViews(NULL);
16     }
17     if (Info == 0) {
18         m_LDown = true;
19         m_SaveX = point.x;
20         m_SaveY = point.y;
21     }
22     CView::OnLButtonDown(nFlags, point);
23 }
```

在 OnLButtonDown 由屏幕触摸而非鼠标单击激活的情况下，表 11.4 中的第 17–21 行排除了绘制线条的可能性，而是为通过 OnMouseMove 进行可能的平移操作做准备。第 18 行记录左键已按下，第 19 行和第 20 行保存光标位置（在此情况下为触摸点）。

我们将稍后回到 OnMouseMove 和可能平移的讨论。但为了完善鼠标绘图选项，我们确实需要表 11.5 中所示的 OnRButtonDown 函数。此函数与之前的右键绘图函数非常相似，并更新 FPoint 坐标以开始新线。然而，在此情况下，第 07–10 行中包含的 x 和 y 坐标调整是必需的，以修正显示中包含的缩放和图像偏移。这是表 11.4 中第 09–12 行对 OnLButtonDown 函数应用的相同修正。

#### 表 11.5 ZoomDrawView.cpp 中的 OnRButtonDown 列表

| 行 | 代码 |
|------|------|
| 01 | /* This is a listing of OnRButtonDown */ |
| 02 | void CZoomDrawView::OnRButtonDown(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | CZoomDrawDoc* pDoc = GetDocument(); |
| 06 | i = pDoc->NumLines; |
| 07 | pDoc->FPt[i].x = int(.5 + (point.x - m_ZShiftX - m_ShiftX) / |
| 08 | m_ZoomMult); |
| 09 | pDoc->FPt[i].y = int(.5 + (point.y - m_ZShiftY - m_ShiftY) / |
| 10 | m_ZoomMult); |
| 11 | pDoc->UpdateAllViews(NULL); |
| 12 | CView::OnRButtonDown(nFlags, point); |
| 13 | } |

现在让我们回到使用 OnMouseMove 函数进行平移可能性的讨论。我们考虑这一点是因为存在潜在困难，难以将平移手势与通过屏幕触摸的鼠标单击明确区分开来。通常，单指屏幕触摸被检测为鼠标单击，而双指平移运动被检测为 OnGesturePan 的激活器。由于这两个触摸事件相似，我们在此项目中通过手势函数 onGesturePan 以及由屏幕触摸激活的 OnMouseMove 函数实现了“平移”。这种组合加上在 OnGestureZoom 中包含平移，在 ZoomDraw 的操作中提供了对平移手势非常可靠的解释。

表 11.6 显示了用于执行平移操作的 OnMouseMove 函数。在执行表 11.4 中 OnLButtonDown 的第 17–21 行后，此函数即为我们所需的活动状态。OnMouseMove 的第 09 行检查左键状态，只要检测到的手指运动继续，左键就保持“按下”状态（在 OnLButtonUp 中重置）。第 10 行中递增 m_ShiftX 和 m_ShiftY 创建平移效果，而第 11 行的 RedrawWindow 允许在 OnMouseMove 和 OnDraw 之间循环。每次手指移动时，OnMouseMove 都会重复，因此第 05–08 行更新 dx 和 dy 增量以及当前手指位置（m_SaveX, m_SaveY）。

#### 表 11.6 ZoomDrawView.cpp 中的 OnMouseMove 列表

| 01 | /* This is a listing of OnMouseMove */ |
| 02 | void CZoomDrawView::OnMouseMove(UINT nFlags, CPoint point) |
| 03 | { |
| 04 | // TODO: Add your message handler code here and/or call default |
| 05 | int dx = point.x - m_SaveX; |
| 06 | int dy = point.y - m_SaveY; |
| 07 | m_SaveX = point.x; |
| 08 | m_SaveY = point.y; |
| 09 | if (m_LDown == true) { |
| 10 | m_ShiftX = m_ShiftX + dx; m_ShiftY = m_ShiftY + dy; |
| 11 | RedrawWindow(); |
| 12 | } |
| 13 | CView::OnMouseMove(nFlags, point); |
| 14 | } |

这结束了我们对 ZoomDraw 项目及其缩放和平移复杂性的讨论。读者还需考虑一些剩余细节。OnEditUndo 函数删除最后绘制的线条，其格式与第 5–7 章中之前看到的相同。OnLButtonUp 函数只是重置成员变量 m_LDown。最后，OnGestureTwoFingerTap 函数用于移除缩放和平移，使绘图恢复到默认大小和位置。它通过将 m_ZoomMult 设置为 1 且所有偏移变量设置为零来实现。

### 11.2 手势函数和二维图形

在第 8 章中，我们描述了在图形应用程序中使用类和对象的方法。我们包含了几个项目，说明了创建带有适当成员变量和成员函数的图形类的过程。目的是便于创建、操作和显示二维图形对象。第 8.4 节和第 8.5 节以行星模拟和机器人模拟结束了该章，展示了形状类和面向对象过程的有效性。

此时，我们有机会将触摸屏编程与第 8 章中介绍的类和对象相结合。我们将首先回到第 8.2 节中介绍的类 C2DShapes 的基础，并使用缩放、旋转等手势操作一个简单的形状。随后，我们将对早先的机器人模拟进行触摸控制。

#### 11.2.1 再探类 C2DShapes

类 C2DShapes 在第 8 章中开发，旨在提供创建和操作二维形状的工具。可以通过将二维形状定义为类的对象，然后使用提供的函数来移动、旋转或显示这些对象来利用该类。提供了显示选项，用于显示对象的顶点、基本 2D 形状或填充表示。形状是通过指定对象顶点的坐标来定义的。还提供了派生类，以简化圆形和矩形的创建、操作和显示。我们建议在继续本节之前，简要回顾第 8.1–8.3 节。

第 8 章的材料易于适应触摸屏方法，用于操作和动画化二维形状的对象及其组件。此类的第一个示例可见于项目 Chap11\2_Touch2DShapes。构建并运行程序将显示类似于图 11.3 的启动显示。经过涉及旋转、平移和缩放的少量操作后，您应该能够达到类似于图 11.4 的配置。此项目所需的所有操作函数均在原始类 C2DShapes 中提供，缩放功能除外。对于此示例项目，我们已将缩放操作功能添加到类中并扩展了原始类文件。项目类的修订文件是 TwoDShapes+ZClasses.h。此文件可见于项目文件夹 Chap11\2_Touch2DShapes，并包含 Touch2DShapes 项目中使用的缩放功能。

为了创建缩放函数，我们补充了以下原始 C2DShapes 显示函数：Show2DShape、Show2DPoints 和 Fill2DShape。原始 Show2DShape 函数的列表已在表 8.7 中呈现。在那里可以看到，设备上下文指针是传递给函数的唯一参数。然后，感兴趣的 2D 形状的成员变量用于调用 MoveTo 和 DrawTo 函数以显示 2D 形状。Fill2DShape 和 Show2DPoints 采用类似方法。对于此项目，通过包含额外的成员函数 ZoomShow2DShape、ZoomShow2DPoints 和 ZoomFill2DShape 提供了缩放功能。

表 11.7 显示了函数 ZoomShow2DShape 的列表。在此情况下，第 02 行显示该函数接受变量“Zoom”作为参数，以及设备上下文指针。然后，第 04 行和第 05 行的语句执行 MoveTo 到对象上的第一个点。请注意，此移动包括将对象上第一个点的局部 x 和 y 坐标乘以因子 Zoom。for



启动信息：
触摸输入可用...
屏幕最多可接受 10 个触摸点。

图像将跟随平移手势。
缩放手势将进行捏合或缩放。
旋转手势将围绕第一个触摸点旋转。
双指轻触将重置图像。

![](img/38091df2d0fa8b61e4b8117934be7c84_447_0.png)

图 11.3 Touch2DShapes 的初始显示

![](img/38091df2d0fa8b61e4b8117934be7c84_447_1.png)

图 11.4 缩放、旋转和平移后的 Touch2DShapes

#### 表 11.7 来自 TwoDShapes+ZClasses.h 的 ZoomShow2DShape 清单

```
01 /* This is a listing of ZoomShow2DShape */
02 void C2DShapes::ZoomShow2DShape(CDC* pDC, double Zoom )
03 {
04    pDC->MoveTo(int(m_xBP + Zoom * m_PointArray[0].m_x), int(m_yBP +
05       Zoom * m_PointArray[0].m_y));
06    for (int j = 1; j < m_NumPts; j++)
07    {
08       pDC->LineTo(int(m_xBP + Zoom * m_PointArray[j].m_x), int(m_yBP +
09          Zoom * m_PointArray[j].m_y));
10    }
11    pDC->LineTo(int(m_xBP + Zoom * m_PointArray[0].m_x), int(m_yBP +
12       Zoom * m_PointArray[0].m_y));
13 }
```

第 06–10 行的循环将线条绘制到图形上的其余点，同样将每个局部坐标乘以缩放因子 Zoom。最后，第 11 和 12 行通过绘制一条线返回到其第一个点（包含缩放乘法）来闭合图形。这样一来，对象的大小相对于其基点被放大（或缩小）。请注意，基点位置未经缩放乘法调整，因此这仅作为局部缩放。

另外两个缩放/显示函数 ZoomShow2DPoints 和 ZoomFill2DShape 遵循表 11.7 中 ZoomShow2DShape 所示的编码模式。在本 Touch2DShapes 项目的开发环境中，可按需查看这些函数。我们将继续通过查看表 11.8 所示的 OnNewDocument 函数来探索 Touch2DShapes 的代码。在那里可以看到，与最近的示例一样，我们使用了 JustStarting 变量（第 07 行），然后定义简单图形，方式与第 8 章的演示项目类似。第 08 行声明 PointArray，第 09–13 行用局部图形坐标填充数组。第 14 行使用 PointArray 定义对象 Shape1，第 15 行将 Shape1 移动到窗口坐标中的初始位置 (500, 150)。

我们现在考虑表 11.9 中的 OnDraw 函数，请记住 OnDraw 不仅提供初始显示，而且在发生手势时会不断循环。可以在第 07–11 行看到，我们执行一个启动函数，与之前的触摸示例一样。在此情况下，StartUpDisplay 函数测试触摸屏的可用性，启用 OnGestureRotate 函数，初始化显示变量并提供一些初始提示。启动时，第 09 行将初始图形在其起始位置的副本保存为视图类成员变量。这样，程序运行后（使用 OnGestureTwoFingerTap）可以轻松重置到启动位置。表 11.9 中的第 12 行为项目提供全局旋转功能。响应旋转手势时，旋转角度和旋转中心变量通过 OnGestureRotate 函数定义。同样，第 13 行使用平移操作定义的成员变量提供 Shape1 的差分移动。第 14 行重置增量运动的变量，第 15 和 16 行显示 Shape1，包括与 m_ZoomMult 对应的缩放级别。请注意，Touch2DShapes 项目文件夹中提供的完整 OnDraw 函数包含额外的“注释掉”的函数调用，指向 ZoomFill2DShape 和 ZoomShow2DPoints。您可以使用这些语句轻松尝试其他显示选项。

#### 表 11.8 来自 Touch2DShapesDoc.cpp 的 OnNewDocument 清单

```
01 /* This is a listing of OnNewDocument */
02 BOOL CTouch2DShapesDoc::OnNewDocument()
03 {
04 if (!CDocument::OnNewDocument()) return FALSE;
05 // TODO: add reinitialization code here
06 // (SDI documents will reuse this document)
07 JustStarting = "Yes";
08 CPoint PointArray[10];
09 int NumPoints = 8;
10 PointArray[0].SetPoint(20, 0); PointArray[1].SetPoint(20, 100);
11 PointArray[2].SetPoint(10, 110); PointArray[3].SetPoint(-10, 110);
12 PointArray[4].SetPoint(-20, 100); PointArray[5].SetPoint(-20, 0);
13 PointArray[6].SetPoint(-10, -10); PointArray[7].SetPoint(10, -10);
14 Shape1.Adjust2DShape(NumPoints, PointArray);
15 Shape1.Move(500, 150);
16 return TRUE;
17 }
```

#### 表 11.9 来自 Touch2DShapesView.cpp 的 OnDraw 清单

```
01 /* This is a listing of OnDraw */
02 void CTouch2DShapesView::OnDraw(CDC* pDC)
03 {
04     CTouch2DShapesDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc);    // if(pDoc) return;
06     // TODO: add draw code for native data here
07     if(pDoc->JustStarting == "Yes") {
08         StartUpDisplay();
09         m_SaveShape1 = pDoc->Shape1;
10     }
11     pDoc->JustStarting = "No";
12     pDoc->Shape1.GRotate(m_DeltaAngle, m_RotateCenter.x, m_RotateCenter.y);
13     pDoc->Shape1.IDMove(m_DeltaPoint.x, m_DeltaPoint.y);
14     m_DeltaPoint.x = 0;  m_DeltaPoint.y = 0;  m_DeltaAngle = 0;
15     pDC->SelectObject(&m_BlackPen);
16     pDoc->Shape1.ZoomShow2DShape(pDC, m_ZoomMult);
17 }
```

在执行 Touch2DShapes 项目时，当然会预期发生旋转手势。当检测到旋转手势时，表 11.10 中展示的 OnGestureRotate 函数会与 OnDraw 函数第 13 行所示的 GRotate 调用持续交互。成员变量 m_DeltaAngle 和 m_RotateCenter 在每个周期中由 OnGestureRotate 更新。由于 GRotate 函数的角度旋转是以度为单位建立的，我们使用以度为单位的 m_DeltaAngle，并在表 11.10 中 OnGestureRotate 的第 05 行执行从弧度到度的转换。第 06 行旨在检测旋转手势初期将 m_SavedDblAngle 设置为零，第 07 行在旋转手势进行过程中持续更新角度变化（m_DeltaAngle）。第 08 和 09 行限制 m_DeltaAngle 的幅度以避免虚假运动，然后第 10 行保存当前角度，以便在旋转手势期间用于 OnGestureRotate 的下一个周期。最后，第 11 行将 m_RotateCenter 记录为旋转中心点，第 12 行调用重绘函数。应注意，OnDraw 第 12 行对全局旋转函数 GRotate 的调用会导致每次旋转时 Shape1 的坐标变量值发生变化。因此，在旋转中使用增量角度变化 m_DeltaAngle，而不是使用特定的角度方向。

表 11.9 中 OnDraw 函数的第 13 行与平移函数 OnGesturePan 的交互方式，与刚才讨论的旋转交互非常相似。当检测到平移手势且表 11.11 的 OnGesturePan 函数执行时，表 11.11 的第 04 行使用平移运动来定义位置变化，从而更新成员变量 m_DeltaPoint。然后，第 05 行重绘窗口，允许 OnDraw 执行，表 11.9 中 OnDraw 第 13 行的 IDMove 函数调用在显示前按位置增量调整 Shape1 对象。

为了在此项目中提供可靠的平移运动，我们还编码了消息处理程序 OnMouseMove 以提供平移并相应调整 m_DeltaPoint。这与第 11.1.3 节中关于 ZoomDraw 的讨论遵循相同的思路。在那里，我们提到了将平移手势与触摸屏鼠标移动区分开来的潜在困难。此处提供的 OnMouseMove 函数的操作方式与表 11.6 中显示的 ZoomDraw 函数大致相同。在此情况下，每次鼠标移动都会导致位置变化的计算，然后由第 13 行的 IDMove 调用使用

#### 表 11.10 来自 Touch2DShapesView.cpp 的 OnGestureRotate 清单

```
/* This is a listing of OnGestureRotate */
BOOL CTouch2DShapesView::OnGestureRotate(CPoint ptCenter,
    double dblAngle)
{
    dblAngle = dblAngle * 180 / 3.14156;
    if (abs(dblAngle) < .1) m_SavedDblAngle = 0;
    m_DeltaAngle = dblAngle - m_SavedDblAngle;
    if (m_DeltaAngle > 5) m_DeltaAngle = 5;
    if (m_DeltaAngle < -5) m_DeltaAngle = -5;
    m_SavedDblAngle = dblAngle;
    m_RotateCenter = ptCenter;
    RedrawWindow();
    return TRUE;
}
```





#### 表 11.11 Touch2DShapesView.cpp 中 OnGesturePan 的清单

```
01 /* This is a listing of OnGesturePan */
02 BOOL CTouch2DShapesView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04     m_DeltaPoint = ptTo - ptFrom;
05     RedrawWindow();
06     return TRUE;
07 }
```

OnDraw 用于适当移动 Shape1。我们将此留作读者的练习，请检查 Touch2DShapes 项目的 OnLButtonDown 函数和 OnMouseMove 函数以查看详细信息。

#### 11.2.2 向 MiniRobot 添加触摸屏功能

第 8.5 节的 MiniRobot 项目演示了使用 C2DShapes 类作为创建相当复杂动画的工具。我们创建了各种对象，并开发了将它们链接在一起并提供动画机器人运动的计算。在本节中，我们从原始 MiniRobot 项目开始，添加增强其操作的手势函数。我们建议您在探索下面的触摸屏增强功能之前，先回顾第 8.5 节中的 MiniRobot 开发。

项目文件夹 Chap11\13_TouchMiniRobot 包含修改后的 MiniRobot 项目。如果您单击此文件夹中的 MiniRobot.sln 文件，可以将其导入开发环境，然后生成并执行项目。您会发现原始机器人外观（图 8.9）和原始项目功能保持完好，例如，菜单栏的鼠标单击会激活动画或允许单步执行。此外，现在已添加两项触摸屏功能并可以进行尝试。首先，尝试按压并轻触手势，您会看到起始时机器人基座的中心重新定位到按压点。然后，用两个手指在屏幕上滑动进行平移手势。机器人动画将跟随您向左或向右滑动的平移运动。请注意，此处未包含通过 OnMouseMove 进行的平移（已留作练习）。此时，您会发现两指平移手势最可靠地触发机器人运动。

在开发 MiniRobot 的触摸屏版本时，我们保留了来自 Chap8\5_MiniRobot 的所有原始 MiniRobot 代码。已向 OnDraw 添加了几个启动提示。并且，已将两个手势函数 OnGesturePressAndTap 和 OnGesturePan 添加到项目中。对原始项目的这种直接修改解释了为什么 TouchMiniRobot 文件夹中的文件名继续显示为“MiniRobot”，而不是显示当前文件夹的名称。

OnGesturePressAndTap 和 OnGesturePan 函数均通过“添加函数向导”添加到了 MiniRobot 项目中。它们作为虚函数添加，遵循 CWnd 类中原始函数声明的格式。表 11.12 显示了 OnGesturePressAndTap 函数的清单。该函数仅包含几条语句，第 04 行获取文档指针，然后第 05 行和第 06 行将文档变量 BaseXo 和 BaseYo 设置为按压点的位置。这些变量在动画开始时定位机器人基座的名义起始点。第 07 行重绘窗口。此手势函数仅在发生按压并轻触手势时执行一次，并相应地在程序窗口中重新定位机器人场景，将机器人基座定位到按压点。原始箭头键调整仍然可用于移动场景位置。

#### 表 11.12 MiniRobotView.cpp 中 OnGesturePressAndTap 的清单

```
01 /* This is a listing of OnGesturePressAndTap */
02 BOOL CMiniRobotView::OnGesturePressAndTap(CPoint ptPress, long lDelta)
03 {
04    CMiniRobotDoc* pDoc = GetDocument();
05    pDoc->BaseXo = ptPress.x;
06    pDoc->BaseYo = ptPress.y;
07    RedrawWindow();
08    return TRUE;
09 }
```

OnGesturePan 函数如表 11.13 所示。它通过在平移手势进行时递增变量 MotionParam 来控制动画机器人运动。只要检测到手势，平移手势函数就会持续执行。在每个周期中，它都会递增 MotionParam。在表 11.13 中，第 05 行捕获平移函数当前周期手势运动导致的水平运动变化 dx。然后，变量 dx 在函数末尾的第 11 行用于递增 MotionParam。变量 MotionParam 的范围是从零到五。在由菜单栏上的“启动”项激活的正常动画中，MotionParam 由零驱动到五，每个计时器滴答时由消息处理程序 OnTimer 控制时间步长。当 MotionParam 达到五时，它会重置为零。表 11.13 中所示的 OnGesturePan 函数第 06–10 行的代码在平移手势的控制下将 MotionParam 从零变化到五。更改手势方向会通过将 MotionParam 的增量从正变为负来更改机器人运动的方向。第 06–10 行的 if 语句将 MotionParam 保持在零和五的限制之间。在必要时，第 09 行中 m_Sign 的符号变化会执行方向更改。这发生在第 11 行，其中 MotionParam 增量包括 m_Sign 以及一个缩放乘数（显示为 0.01），用于调整动画速度相对于手势运动速度。

#### 表 11.13 MiniRobotView.cpp 中 OnGesturePan 的清单

```
01 /* This is a listing of OnGesturePan */
02 BOOL CMiniRobotView::OnGesturePan(CPoint ptFrom, CPoint ptTo)
03 {
04 CMiniRobotDoc* pDoc = GetDocument();
05 int dx = ptTo.x - ptFrom.x;
06 if (pDoc->MotionParam > 5) pDoc->MotionParam = 0;
07 if (pDoc->MotionParam < 0) {
08 pDoc->MotionParam = 0;
09 m_Sign = -1 * m_Sign;
10 }
11 pDoc->MotionParam += .01 * m_Sign * dx;
12 RedrawWindow();
13 return TRUE;
14 }
```

### 11.3 在触摸屏环境中显示图表

在第 11.2 节中，我们演示了我们的 C2DShapes 类与手势函数和触摸屏环境的集成。与我们在第 9 章结束介绍材料时一样，我们扩展了类的使用，以使用类结构来绘制和显示图表，操作表示曲线和图表本身的对象。同样，我们现在通过展示手势和触摸屏理念如何与面向对象的图表工具有效结合，来结束对手势和触摸屏功能的讨论。第 11.4 节中的最终示例将演示适用于 Windows 平板电脑应用程序的图表概念。

#### 11.3.1 将 Grapher 项目扩展到触摸屏

本材料使用第 9 章中介绍的类结构。在开始本节之前，您至少会想要简要回顾在那里开发的用于操作和显示图表和曲线的类和函数。我们在第 9 章中讨论的第一个图表项目称为 Grapher。我们已将此项目带入触摸屏环境，使用文件夹 Chap11\4_TouchGrapher 中的演示项目。如果您生成并执行 TouchGrapher，您将看到一个初始图表以及启动信息，确认触摸输入可用，并附带几个可能用户输入的提示。图 11.5 显示了在鼠标单击清除启动信息后的程序窗口及其示例图表。两指轻触和按压并轻触手势将更改图表的显示。缩放手势也处于活动状态，因此捏合或缩放将缩小或扩大图表大小。

由 CGraphics 和 CCurves 类提供的功能已用于图表的交互式和触摸屏显示。

![](img/38091df2d0fa8b61e4b8117934be7c84_456_0.png)

探索项目的第一步是考虑表 11.14 中显示的 OnNewDocument 函数。在此，JustStarting 变量在第 07 行设置为开始添加的第一段代码。第 10–13 行的 for 循环定义了图 11.5 中心处正弦曲线的数据。然后，第 14 行使用该数据来描述 Curve1 对象。类似地，第 16–20 行定义了 Curve 2 对象，它是图 11.5 中的增长正弦曲线。图表本身在 OnNewDocument 的末尾描述，其中第 21 行和第 22 行建立 x 和 y 值的范围，第 23 行在像素坐标中定位和调整图表大小。然后，GraphA 由第 24 行定义为对象。

| 行 | 代码 |
|------|------|
| 01 | /* This is a listing of OnNewDocument */ |
| 02 | BOOL CTouchGrapherDoc::OnNewDocument() |
| 03 | { |
| 04 | if (!CDocument::OnNewDocument()) return FALSE; |
| 05 | // TODO: add reinitialization code here |
| 06 | // (SDI documents will reuse this document) |
| 07 | JustStarting = "Yes"; |
| 08 | double xPlot[500]; double yPlot[500]; |
| 09 | int nPoints = 100; int i; |
| 10 | for (i = 0; i < nPoints; i++) { |
| 11 | xPlot[i] = -250 + 5 * i; |





表 11.14（续）

| 12 | yPlot[j] = 10. * sin(0.05*xPlot[j]); |
| 13 | } |
| 14 | Curve1.AdjustCurve(Npoints, xPlot, yPlot); |
| 15 | Npoints = 300; |
| 16 | for (i = 0; i < Npoints; i++) { |
| 17 | xPlot[i] = -300 + 2 * i; |
| 18 | yPlot[i] = (1 + (.5 * 300) * i) * sin(.25*xPlot[i]); |
| 19 | } |
| 20 | Curve2.AdjustCurve(Npoints, xPlot, yPlot); |
| 21 | double xMin = -400; double xMax = 400; |
| 22 | double yMin = -200; double yMax = 200; |
| 23 | CPoint Origin(150, 300); CSize GraphSize(700, 150); |
| 24 | GraphA.AdjustGraph(Origin, GraphSize, xMin, yMin, xMax, yMax); |
| 25 | return TRUE; |
| 26 | } |

在 OnNewDocument 函数中包含所有详细信息的情况下，表 11.15 的 OnDraw 函数相对简单。启动时对触摸屏功能的测试以及少量提示的显示，通过第 08 行对 StartUpDisplay 的函数调用来处理。第 10 行使用 GraphA 的 ShowGraph 成员函数绘制 GraphA 的框架。第 11 行和第 12 行使用每个曲线的 PlotLines 成员函数将曲线绘制到 GraphA 中。请注意，PlotLines 需要曲线对象的指针作为必需参数。在触摸屏交互中（包括 OnGestureZoom），此 OnDraw 函数可以反复调用，无需任何特殊注意事项。

OnGestureTwoFingerTap 和 OnGesturePressAndTap 函数允许通过触摸手势定位图表。两指轻击会重新定位图表的左下角，而不改变图表的大小。按压并轻击手势通过更改图表的右上角来调整图表大小，同时保持图表左下角的位置不变。这两个函数都相对简单，因为它们调用 CGraphs 类的成员函数来调整图表，然后重绘窗口。任何手势函数都不会导致重复操作。表 11.16 以 OnGesturePressAndTap 函数为例。在这里，您可以看到第 04 行和第 05 行使用文档指针访问 GraphA 的 NewUpRightCorner 函数。x 和 y 参数只是按压并轻击手势的坐标。

#### 表 11.15 TouchGrapherView.cpp 中的 OnDraw 清单

| 01 | /* This is a listing of OnDraw */ |
| 02 | void CTouchGrapherView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 |    CTouchGrapherDoc* pDoc = GetDocument(); |
| 05 |    ASSERT_VALID(pDoc); |
| 06 |    if (!pDoc) return; |
| 07 |    // TODO: add draw code for native data here |
| 08 |    if (pDoc->JustStarting == "Yes") StartUpDisplay(); |
| 09 |    pDoc->JustStarting = "No"; |
| 10 |   pDoc->GraphA.ShowGraph(pDC); |
| 11 |   pDoc->GraphA.PlotLines(pDC, &(pDoc->Curve1)); |
| 12 |   pDoc->GraphA.PlotLines(pDC, &(pDoc->Curve2)); |
| 13 | }

#### 表 11.16 TouchGrapherView.cpp 中的 OnGesturePressAndTap 清单

| 01 | /* This is a listing of OnGesturePressAndTap */ |
| 02 | BOOL CTouchGrapherView::OnGesturePressAndTap(CPoint ptPress,long lDelta) |
| 03 | { |
| 04 |    CTouchGrapherDoc* pDoc = GetDocument(); |
| 05 |    pDoc->GraphA.NewUpRightCorner(ptPress.x, ptPress.y); |
| 06 |    RedrawWindow(); |
| 07 |    return true; |
| 08 | }

OnGestureZoom 函数稍微复杂一些。如前面的示例所示，只要检测到缩放手势，缩放手势函数就会不断循环。并且，为了不断调整图表大小，我们需要在 OnGestureZoom 的每个周期中逐步调整其大小。CGraphs 函数 StretchGraph 提供了这种逐步功能。我们在第 9.2 节中提到过它，用于处理箭头键的输入。在此示例中，表 11.17 显示将 StretchGraph 函数应用于我们的 GraphA，位于第 09 行。它将 ZoomInc 用作 x 和 y 参数，因此图表在高度和宽度上均匀增长。ZoomInc 从第 05 行的 lDelta 定义而来，反映了缩放或捏合操作。第 07 行和第 08 行限制了 OnGestureZoom 任何周期中 ZoomInc 的幅度。第 10 行仅在发生显著缩放时才允许重绘窗口。这是为了限制重绘过程中的闪烁倾向。

#### 表 11.17 TouchGrapherView.cpp 中的 OnGestureZoom 清单

```
/* This is a listing of OnGestureZoom */
BOOL CTouchGrapherView::OnGestureZoom(CPoint ptCenter, long lDelta)
{
    CTouchGrapherDoc* pDoc = GetDocument();
    int ZoomInc = lDelta;
    int ZoomIncLim = 5;
    if (ZoomInc > ZoomIncLim) ZoomInc = ZoomIncLim;
    if (ZoomInc < -ZoomIncLim) ZoomInc = -ZoomIncLim;
    pDoc->GraphA->StretchGraph(ZoomInc, ZoomInc);
    if (abs(ZoomInc) > 1) RedrawWindow();
    return TRUE;
}
```

### 11.4 触摸屏上管理多个图表

我们的最后一个图表示例回到了管理多个图表并允许用户专注于其中任何一个的想法。我们在第 9.3 节中描述了 Grapher+。在本节中，我们介绍了其触摸屏等效版本，我们将其称为 TouchGrapher+。该项目以全屏模式开发，使用与第 10.6.2 节中描述的 Scribble 项目相同的项目选项。项目启动时其窗口被最大化，以填充显示屏，非常适合平板电脑应用程序。它还经过开发，可以轻松使用触摸屏方式操作。同时，它已配置为可轻松兼容鼠标单击和鼠标移动。

您可以在 Chap11\5_TouchGrapher+ 中找到 TouchGrapher+。单击 TouchGrapher+.sln 将其导入开发环境，然后生成并执行它。启动窗口如图 11.6 所示，完美适配平板电脑显示屏。放大的工具栏按钮旨在方便触摸交互。可以用手指轻点来选择要显示的单个图表。

![](img/38091df2d0fa8b61e4b8117934be7c84_460_0.png)

### 图 11.6 TouchGrapher+ 的初始显示

单图表显示模式如图 11.7 所示，图表填充屏幕，并伴有少量提示。图表上方中央是邀请用户滑动屏幕以转到下一个图表的提示。滑动在两个方向上都有效。此外，还有一个带有 "Return" 提示的红色矩形。触摸 Return 将返回完整的六图表阵列。同样，触摸绿色矩形将转到下一个单个图表。该程序通过触摸操作。但鼠标单击也保持活动状态，可以单击红色或绿色矩形，鼠标滑动（按住左键）也会转到下一个图表。在单图表显示中，两指轻击将重新定位图表，按压并轻击将通过移动右上角来重新缩放图表，缩放功能也处于活动状态。

#### 11.4.1 编程 TouchGrapher+ 的策略

我们现在可以查看 TouchGrapher+ 的编程细节，它依赖于第 9 章中首次讨论的 CGraphs 和 CCurves 类所创建的类结构。表 11.18 显示了启动程序的 OnNewDocument 函数。文档类包含来自 CCurves 类的成员变量 Curve1 和 Curve2，以及名为 "Graph" 的图表数组。附加成员变量 "AllGraphs" 标识是使用多图表显示还是单图表显示来填充窗口。在表 11.18 中，第 07 行初始化 AllGraphs，以便多图表显示出现在初始窗口中。在第 08 行和第 09 行的变量声明之后，第 10–14 行中的 for 循环将第一条曲线定义为围绕 y = 10 值的收缩正弦波。然后，第 15–19 行定义了我们在第 11.3 节中见过的增长正弦波。请注意，我们尚未初始化图表数组。这将在文档类函数 GraphUpdate 中完成，稍后将讨论该函数，它会调整图表布局以完美适应当前窗口。

![](img/38091df2d0fa8b61e4b8117934be7c84_461_0.png)

图 11.7 单图表显示... 滑动查看下一个

#### 表 11.18 TouchGrapher+Doc.cpp 中的 OnNewDocument 清单

```
/* This is a listing of OnNewDocument */
BOOL CTouchGrapherDoc::OnNewDocument()
{
if (!CDocument::OnNewDocument()) return FALSE;
// TODO: add reinitialization code here
// (SDI documents will reuse this document
AllGraphs = "Yes";
double xPlot[500]; double yPlot[500];
int Npoints = 300; int i;
for (i = 0; i < Npoints; i++) {
xPlot[i] = -300 + 2 * i;
yPlot[i] = 10 + (1 + (5. / 500) * (300-i)) * sin(1. * xPlot[i]);
}
Curve1.AdjustCurve(Npoints, xPlot, yPlot);
for (i = 0; i < Npoints; i++) {
xPlot[i] = -300 + 2 * i;
yPlot[i] = (1 + (5. / 300) * i) * sin(.25*xPlot[i]);
}
Curve2.AdjustCurve(Npoints, xPlot, yPlot);
return TRUE;
}
```

TouchGrapher+ 的 OnDraw 函数如表 11.19 所示。第 09 行是对 GraphUpdate 的调用。这为第 10–18 行准备了图表数组，以便在选择 AllGraphs 显示时，所有图表都可以适当地绘制到窗口中。第 11–15 行的 for 循环可以看作是在六个图表之间循环，这些图表展示了由 OnNewDocument 定义的 Curve1 和 Curve2 中数据的不同视图。第 16 行和第 17 行为用户提供了简单的提示，以 "touch" 图表来全屏查看。我们将稍后返回讨论 OnDraw 的后半部分，但首先让我们更仔细地查看表 11.20 中可见的 GraphUpdate 函数。

#### 表 11.19 TouchGrapher+View.cpp 中的 OnDraw 清单

| 01 | /* This is a listing of OnDraw */ |
| 02 | void CTouchGrapherView::OnDraw(CDC* pDC) |
| 03 | { |
| 04 |     CTouchGrapherDoc* pDoc = GetDocument(); |
| 05 |     ASSERT_VALID(pDoc); |
| 06 |     if (!pDoc) return; |
| 07 |     // TODO: add draw code for native data here |
| 08 |     CString Buffer; |
| 09 |     pDoc->GraphUpdate(m_SizeX, m_SizeY); |
| 10 |     if (pDoc->AllGraphs == "Yes") { |
| 11 |     for (int i = 0; i < 6; i++) { |
| 12 |     pDoc->Graph[i].ShowGraph(pDC); |
| 13 |     pDoc->Graph[i].PlotLines(pDC, &(pDoc->Curve1)); |
| 14 |     pDoc->Graph[i].PlotLines(pDC, &(pDoc->Curve2)); |
| 15 |     } |
| 16 | Buffer.Format(L"Touch or click a graph to view full screen..."); |





#### 表 11.19（续）

```cpp
17 pDC->TextOut(25, 15, Buffer);
18 }
19 if (pDoc->AllGraphs == "No") {
20 m_FullGraph.ShowGraph(pDC);
21 m_FullGraph.PlotLines(pDC, &(pDoc->Curve1));
22 m_FullGraph.PlotLines(pDC, &(pDoc->Curve2));
23 Buffer.Format(L"Graph Number %d ... swipe for next graph",
24 m_FullGraphNo + 1);
25 pDC->TextOut(m_SizeX / 2 + 100, 50, Buffer);
26 pDC->SelectObject(&m_RedBrush);
27 pDC->Rectangle(m_RedRect);
28 Buffer.Format(L" Return... : ");
29 pDC->SetBkColor(RGB(255, 0, 0));
30 pDC->TextOut(34, 37, Buffer);
31 m_GreenRect.SetRect(m_SizeX - 185, 20, m_SizeX - 25, 70);
32 pDC->SelectObject(&m_GreenBrush);
33 pDC->Rectangle(m_GreenRect);
34 Buffer.Format(L" Next graph... : ");
35 pDC->SetBkColor(RGB(0, 255, 0));
36 pDC->TextOut(m_SizeX - 180, 37, Buffer);
37 }
}
```

#### 表 11.20 来自 TouchGrapher+Doc.cpp 的 GraphUpdate 清单

```cpp
01 /* This is a listing of GraphUpdate */
02 void CTouchGrapherDoc::GraphUpdate(int SizeX, int SizeY)
03 {
04 int GWidth = SizeX / 7; int GHeight = SizeY / 4;
05 CSize GSize(GWidth, GHeight);
06 int CenterGraphX = (SizeX - GWidth) / 2;
07 CPoint GPos(GWidth, int(1.5 * GHeight));
08 Graph[0].AdjustGraph(GPos, GSize, -400, -20, 400, 20);
09 GPos.SetPoint(CenterGraphX, int(1.5 * GHeight));
10 Graph[1].AdjustGraph(GPos, GSize, 0, 20, 400, 20);
11 GPos.SetPoint(SizeX - 2 * GWidth, int(1.5 * GHeight));
12 Graph[2].AdjustGraph(GPos, GSize, 50, -6, 200, 6);
13 GPos.SetPoint(GWidth, SizeY - int(.75 * GHeight));
14 Graph[3].AdjustGraph(GPos, GSize, 0, 6, 200, 18);
15 GPos.SetPoint(CenterGraphX, SizeY - int(.75 * GHeight));
16 Graph[4].AdjustGraph(GPos, GSize, -250, -20, -50, 20);
17 GPos.SetPoint(SizeX - 2 * GWidth, SizeY - int(.75 * GHeight));
18 Graph[5].AdjustGraph(GPos, GSize, -200, 5, -100, 15);
19 }
```

在 GraphUpdate 函数中，参数是当前窗口在 x 和 y 坐标上的大小。这些参数如 OnDraw 第 09 行所示，作为视图类的成员变量 m_SizeX 和 m_SizeY 传递。它们在 OnSize 消息处理程序中更新，当窗口建立或窗口大小发生任何变化时。如图 11.6 所示，图表排列为两行，每行三个。基于大小参数，六个图表的宽度和高度由第 04 行和第 05 行设置为窗口大小的七分之一宽和四分之一高。CSize 对象 GSize 携带此信息。第 06 行设置两行中中心图表的 x 坐标。第 07 行然后使用 CPoint 对象 GPos 定义第一个图表（Graph[0]）左下角的 x 和 y 坐标。第 08 行使用 CGraphs 成员函数 AdjustGraph，利用 GPos、GSize 和图表所需的 x 和 y 刻度来定位和调整 Graph[0] 的大小。在此例中，x 范围从 -400 到 +400，而 y 范围从 -20 到 +20。设置 Graph[0] 后，函数在第 10–18 行以类似方式继续设置 Graph[1] 到 Graph[5]。CPoint 成员函数 SetPoint 用于调整每个图表的 GPos，每个图表的 x 和 y 刻度设置为特定的新值。

基于上述 GraphUpdate 的讨论，OnDraw 函数用于显示图表数组（表 11.19 的第 09–18 行）的操作应该是清楚的。我们现在将考虑表 11.19 第 19–37 行所示的单个图表的显示。此序列从第 19 行开始，适用于文档变量 AllGraphs 已设置为“No”的情况。这发生在消息处理程序 OnLButtonDown 检测到对某个图表的屏幕触摸或鼠标单击之后。OnDraw 的第 20 行显示由屏幕触摸选定的图表。特定图表 m_FullGraph 已在 OnLButtonDown 中定义。第 21 行和第 22 行然后在所选图表上绘制 Curve1 和 Curve2，显示曲线所需的视图。OnDraw 函数的其余部分显示各种用户提示。第 23–25 行显示“滑动查看下一个”提示。第 26–30 行显示红色框和“返回”提示。请注意，第 29 行设置文本的背景颜色，使其为红色并与红色矩形的颜色匹配。第 31–36 行显示绿色矩形和“下一个图表”提示。在此例中，请注意，第 35 行为文本设置匹配的背景颜色。

#### 11.4.2 TouchGrapher+ 中的触摸屏交互

上述 OnDraw 和 GraphUpdate 的讨论解释了图 11.6（图表数组）和图 11.7（单个图表）中显示的两个显示的基础。在本节中，我们将重点管理用户交互，以便为单个显示选择图表，并通过滑动或触摸红色或绿色矩形来更改图表显示。

控制显示之间移动的代码包含在消息处理程序 OnLButtonDown 中，如表 11.21 所示。第 06 行声明了一个 TestRectangle，用于在此函数中测试触摸（或鼠标单击）位置。请注意，此处未区分触摸和鼠标单击，以便该程序的基本操作在触摸模式或鼠标模式下均可用。表 11.21 的第 07–22 行处理在显示图表数组时接收到的触摸或鼠标单击。第 07 行的 if 语句开始 AllGraphs = "Yes" 的代码序列。第 08–21 行的 for 循环遍历数组中的每个图表，测试触摸是否位于某个图表内。第 09–12 行通过查找窗口内被测试图表的左上角和右下角坐标来识别包含该图表的矩形。然后这些坐标在第 13 行的 SetRectangle 函数中使用，并在第 14 行在图表矩形上测试触摸点。第 15–20 行处理为全屏显示准备所选图表。第 16 行将 AllGraphs 设置为 "No"，并将成员变量 m_FullGraphNo 设置为当前图表编号。第 17 行使用此编号将视图类成员变量 m_FullGraph（一个 CGraphs 对象）设置为数组中的当前图表。第 18 行和第 19 行调整图表的位置和大小，以合理填充当前窗口。

#### 表 11.21 来自 TouchGrapher+View.cpp 的 OnLButtonDown 清单

```cpp
/* This is a listing of OnLButtonDown */
void CTouchGrapherView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CTouchGrapherDoc* pDoc = GetDocument();
    CRect TestRectangle; BOOL RectTest;
    if (pDoc->AllGraphs == "Yes") {
    for (int i = 0; i < 6; i++) {
    uint ULX = pDoc->Graph[i].m_xBP;
    int ULY = pDoc->Graph[i].m_YP - pDoc->Graph[i].m_yDisplayLength;
    int LRX = ULX + pDoc->Graph[i].m_xDisplayLength;
    int LRY = pDoc->Graph[i].m_YP;
    TestRectangle.SetRect(ULX, ULY, LRX, LRY);
    RectTest = TestRectangle.PtInRect(point);
    if (RectTest) {
    pDoc->AllGraphs = "No"; m_FullGraphNo = i;
    m_FullGraph = pDoc->Graph[m_FullGraphNo];
    m_FullGraph.MoveGraph(100, m_SizeY - 100);
    m_FullGraph.NewUpRightCorner(m_SizeX - 100, 100);
    }
    }
    if ((pDoc->AllGraphs == "No")) {
    RectTest = m_RedRect.PtInRect(point);
    if (RectTest) pDoc->AllGraphs = "Yes";
    RectTest = m_GreenRect.PtInRect(point);
    if (RectTest) {
    m_FullGraphNo++;
    if (m_FullGraphNo == 6) m_FullGraphNo = 0;
    m_FullGraph = pDoc->Graph[m_FullGraphNo];
    m_FullGraph.MoveGraph(100, m_SizeY - 100);
    m_FullGraph.NewUpRightCorner(m_SizeX - 100, 100);
    }
    m_LeftDown = "Yes"; m_LeftPosition = point; m_SweepX = 0;
    pDoc->UpdateAllViews(NULL);
    CView::OnLButtonDown(nFlags, point);
    }
}
```

在显示单个图表并接收到触摸或鼠标单击的情况下，第 23–34 行处理该输入并考虑在红色或绿色矩形中触摸的可能性。在第 24 行和第 25 行中，如果触摸位于红色矩形内部，则将 AllGraphs 设置为 "Yes"，以便完整的图表数组将再次显示。第 26 行和第 27 行提供对绿色矩形内触摸的测试。对于绿色矩形触摸，第 28 行递增图表编号以移动到下一个图表。第 29 行确保 m_FullGraphNo 不会超过我们的数组大小 6，第 31 行和第 32 行更新新图表的大小和位置以填充显示。对于之前未满足任何测试情况的屏幕触摸，第 35 行为滑动操作做准备，该操作将在单个图表显示中移动到下一个图表。这将在 OnMouseMove 函数生效时被检测到。最后，第 36 行导致执行 OnDraw 以更新显示。

在单个图表显示中使用滑动操作更改图表的可能用途由表 11.22 所示的 OnMouseMove 函数管理。我们将以单指屏幕触摸为例讨论其操作。但请注意，在此上下文中，按住左键的鼠标移动也会激活滑动操作。在 OnMouseMove 函数中，第 07 行检查左键是否按下。当单指接触屏幕时，m_LeftDown 变量将由 OnLButtonDown 函数设置。当第 07 行的 if 语句满足时，OnMouseMove 的完整操作将发生。第 08 行检测手指触摸的水平移动增量，第 09 行更新最新触摸位置。在第 10 行中，图表将以增量方式移动，以便在窗口重绘时显示为位移。然后，第 11 行递增 m_SweepX，用于存储自手指触摸开始以来的总 x 移动量。

当 m_SweepX 达到 100 像素（正或负）时，显示将移动到下一个图表。在此之前，图表图像仅看起来在手指下移动。第 12 行检查 m_SweepX 的大小，并在当前限制 100 时允许更改图表。第 13 行通过确定 m_SweepX 的符号为图表更改做准备，以便第 14 行可以对图表编号进行相应更改。第 15 行和第 16 行检查以将图表编号保持在零到五之间。然后，成员变量 m_FullGraph 由第 17 行设置为 0，以表示要全屏显示的下一个图表。第 18 行和第 19 行为窗口适当调整图表大小，第 20 行将 m_LeftDown 设置为“No”，结束此鼠标移动周期。当然，第 22 行重绘窗口。





#### 表 11.22 TouchGrapher+View.cpp 中 OnMouseMove 的清单

```
01 /* This is a listing of OnMouseMove */
02 void CTouchGrapherView::OnMouseMove(UINT nFlags, CPoint point)
03 {
04 // TODO: Add your message handler code here and/or call default
05 CTouchGrapherDoc* pDoc = GetDocument();
06 int n = 0;
07 if (m_LeftDown == "Yes") {
08 int dx = point.x - m_LeftPosition.x;
09 m_LeftPosition = point;
10 m_FullGraphD.MMoveGraph(dx, 0);
11 m_SweepX = m_SweepX + dx;
12 if (abs(m_SweepX) > 100) {
13 Inc = - m_SweepX / abs(m_SweepX);
14 m_FullGraphNo += Inc;
15 if (m_FullGraphNo == 6) m_FullGraphNo = 0;
16 if (m_FullGraphNo == -1) m_FullGraphNo = 5;
17 m_FullGraph = pDoc->Graph[m_FullGraphNo];
18 m_FullGraph.MoveGraph(100, m_SizeY - 100);
19 m_FullGraph.NewUpRightCorner(m_SizeX - 100, 100);
20 m_LeftDown = "No";
21 }
22 RedrawWindow();
23 }
24 CView::OnMouseMove(nFlags, point);
25 }
```

在单图显示模式下，OnGestureZoom 函数处于活动状态，图表可以进行捏合或缩放。图表的位置也可以通过两指轻点更改图表位置的左下角坐标，以及通过按压轻点更改右上角并调整图表大小来更改。这些函数仅需对原先在表 11.16 中显示的 OnGesturePressAndTap 函数和表 11.17 中显示的 OnGestureZoom 函数进行小幅修改即可工作。

### 11.5 练习

- 1. 在 ZoomDraw 项目中，两指轻点会将绘制的图像返回到原始屏幕位置，显示原点位于窗口的标准左上角。向项目添加按压轻点手势，以将显示原点移动到窗口中心。这样，当 x 和 y 坐标为负值时，便可进行方便的绘制。

- 2. 向 Touch2DShapes 项目添加 OnGesturePressAndTap 函数。按压轻点手势应将图形重新定位到其原始坐标和大小，但旋转 90 度（使其水平而非垂直）。你能使此旋转围绕图形中心而非局部原点进行吗？

- 3. TouchMiniRobot 项目使用 OnGesturePan 函数来控制动画 MiniRobot。根据需要添加鼠标函数（包括 OnMouseMove），以允许通过单指滑动手势也控制动画 MiniRobot。

- 4. 在 TouchGrapher 中，单指触摸不会产生响应。修改 TouchGrapher 项目，使单指触摸在显示中切换 Curve1 的开启和关闭。

- 5. TouchGrapher+ 项目在各种图表上显示两条曲线。使用 OnNewDocument 向曲线集合添加你选择的 Curve3。确保 Curve3 在图表上显示良好。向两个显示窗口添加一个标记为“Curve3”的黄色矩形，并修改项目，使在矩形中轻点或单击会在“所有图表”和单图显示中切换 Curve3 的开启和关闭。

## 附录

### 伴随媒体包

本书的伴随媒体包可从世界科学出版社的网站获取。下载过程在下文 A.1 节中描述。媒体包包含本书中所有示例项目的完整项目文件，以及从示例项目中选取的一系列可执行文件，用以说明本书内容的范围。

示例项目的文件位于名为“AllExampleProjects”的文件夹中。它们在全书中被引用，并提供了编译和构建每个示例项目以获取可执行文件所需的编程代码。每个项目的代码在文本中以教程形式详细讨论。这些示例项目为掌握 Visual C++ 以及编写包含图形和触摸屏功能的有意义程序奠定了基础。

媒体包还包含位于名为“ExampleExecutables_AtoZ”的文件夹中的选定可执行文件。这些可执行文件已以“发布形式”编译和链接，可直接在你的计算机上运行，无论是否安装 Visual C++。它们说明了随着我们逐章推进、每个阶段编程水平逐步提高所取得的进展。

所有示例项目均已针对 Visual C++ 2013 版环境进行更新。基于对早期版本 Visual C++ 十余年的经验，预计媒体包中提供的示例程序将具有向上兼容性，读者也能轻松适应 Visual C++ 新版本发布时带来的适度变化。如果未来版本的 Visual C++ 确实需要对示例项目进行调整，我们打算提供相关信息，并在必要时提供对更新版本项目的访问。有关更新的信息可在世界科学出版社网站上找到，或通过电子邮件联系作者 mayne@buffalo.edu 获取。

### A.1 下载媒体包

要开始获取伴随媒体包的下载过程，请使用网址 http://www.worldscientific.com/r/9435-supp 进入世界科学出版社网站。进入网站后，系统会要求你登录。如果你之前未在世界科学出版社网站注册，则需要进行简单（免费）的注册过程。成功登录并进入《Windows 和图形编程导论，第 2 版》页面后，选择“补充”选项卡。该选项卡包含指向伴随媒体包的直接链接。单击该链接即可下载包含示例项目和示例可执行文件的压缩文件。如果此时要求输入特定访问令牌，你可以使用上述网址。

如果你的计算机自动将下载的文件放在名为“Downloads”的文件夹中，你会希望在解压缩前将压缩文件移动到方便的永久目录。压缩文件名为 book9435_Companion-Media-Pack.zip，解压缩后将生成同名的未压缩文件夹。我们建议将文件夹重命名为“IntroToWindows&GraphicsProgramming2ndEd”，并将此文件夹的永久副本保存在硬盘上，以便始终保持原始形式。在推进本书中的项目时，制作额外的工作副本。

查看 ReadMe 文件后，我们建议你继续探索

### 图 A.1 媒体包内容

![](img/38091df2d0fa8b61e4b8117934be7c84_473_0.png)

可执行文件子文件夹。它按章节组织，并提供可执行文件，帮助你逐章浏览本书的项目。每章的 ReadMe 文件为示例提供了一些用户指南和运行程序的屏幕截图。通过亲自尝试这些示例可执行文件，你可以了解在学习本书章节时应预期的进展。

“AllExampleProjects”子文件夹包含本书中的所有示例项目。项目按章节组织。全书贯穿的教程材料重点在于按章节逐一学习示例项目。关于组织和使用示例项目的更多细节在第 1 章第 1.7 节中介绍。但是，当然，你会希望从第 1 章开头开始，以熟悉 Visual C++ 环境，然后再考虑单个项目文件夹。





## Index

- & (ampersand), 47
- * (contents of), 47
- /*PDC^4/ (in OnDraw), 128
- ::(class/function syntax), 82
- _getch(), 20
- _wtoi(), 263, 284
- ->(member access), 72
- About dialog, 203
- Acceleration calculations, 40, 100
- Accelerator keys, 211
- Add Member Function Wizard, 141
- Add Member Variable Wizard, 140
- Add New Item, 10, 84
- Adding
  - event handlers, 210, 221
  - files, 10
  - member functions, 140
  - member variables, 140
  - message handlers, 133
  - to the menu bar, 213
  - toolbar buttons, 227
- Additional
  - controls, 113
  - console applications, 77
  - MFC applications, 290
- Address function, 34
- Addresses, 47
- Adjusting grid size, 257
- Advanced Features, 119
- Animation, 169, 309, 315
- Application Type, 117
- Application Wizard, 99, 117, 246
- Archiving, 187
- Arcs, 288
- Arrays
  - one-dimensional, 44
  - two-dimensional, 56
- Arrays class, 350
- Arrays of objects, 97
- Arrays of structures, 72
- ASCII code, 131
- atan2(), 288
- Blank Project, 116
- Brushes, 302, 312
- Build
  - build solution, 12, 120
  - clean solution, 12
  - configuration manager, 13
  - rebuild solution, 12, 120
- C/C++ distinction, 77
- C2DPoints, 290
  - on touch screen, 431
- C2DShapes, 295
- Cantilever beam, 361
- CArchive, 187
- CArrays, 350
- CClientDC, 137
- CCurves, 333
- CDC, 128, 130
- CGestureConfig, 388
- CGraphs, 329
  - on touch screen, 441
- Circles, 176, 304
- Class for Textboxes, 343
- Class View window, 5, 87
- Classes, 77
- Clear screen function, 28
- Color as a parameter, 352
- Color bands, 355
- Color buttons, 349
- COLORREF, 219, 354
- Colors window, 228
- Combo boxes, 259
- Companion media pack, 24, 457
- Compounding interest calculation, 37
- Configuration manager, 13, 23
- Console applications, 15, 27
- constructor function, 78
- CPen, 155
- CreateBitmap, 185
- CPoint, 155
- Creating dialogs, 231
- Creating program files
  - console applications, 10
  - MFC applications, 185
- CScrollView, 191
- CSize, 191
- CString
  - class, 130
  - Format(), 130
- CTextBoxes, 343
- Curves class, 333
- Customizing colors, 218
- CView, 120
- CWnd
  - gesture functions, 377
  - RegisterTouchWindow, 403
  - touch functions, 403
- Data members, 78
- Data preparation to plot, 335, 365
- Database support, 119
- Debug configuration, 13, 21, 125
- Debug folder, 17, 21, 125
- Defining pens, 155
- Delete lines, 207
- Derived classes, 93
- device context, 128
- Dialogs
  - creation of, 231
  - dialog classes, 237
  - dialog editor, 234
- Displaying
  - curves, 176
  - lines, 130
  - points, 130
- Document template strings, 119, 246
- Document/view architecture, 99, 100, 146
- Document/view simulation, 99
- Documents
  - document class, 100, 145
  - member functions, 100
  - member variables, 100, 146, 158
- double*, 47
- Drop down menus, 218
- Edit boxes, 236, 259
- Editing toolbar buttons, 228
- Empty constructor function, 82
- Event Handler Wizard, 210
- Files
  - adding, 10
  - extensions, 119, 246
  - formats, 280
  - reading, 187
  - types, 17
  - writing, 187
- FillSolidRect(), 357
- First windows project, 126
- float*, 47
- for loop, 30
- Fonts
  - for output files, 187, 280
  - for printf/scanf, 25
- Font(), 130
- printf(), 26
- Gestures
  - general, 384
  - pan, 402
  - press and tap, 389, 400
  - rotate, 390
  - two finger tap, 389, 400
  - zoom, 379
- GetDocument(), 129
- GetMessageExtraInfo, 392
- GetSystemMetrics, 382
- Global rotation, 299, 308, 436
- Grapher, 328, 335
- Graphers, 338
- Graphics
  - an array of, 338
  - graph class, 328
  - plotting, 334
  - positioning, 329, 337
  - scaling, 329, 337
- Grids for drawing, 183, 257, 411
- GRotate(), 298, 308, 436
- Grouping, radio buttons, 271
- Hello examples, 24
- Hello Worlds World, 126
- Hello World, 7, 18
- Icon customizing, 247
- Inherited classes, 93
- Initializing member variables, 146
- Insert Dialog, 235
- Instance variables, 78
- int*, 47
- Interactive console applications, 30
- iostream, 8
- Keyboard inputs
  - Console applications, 30
  - in Windows, 131
- KeyDown, 133
- KeyStrike examples, 131
- KillTimer(), 174
- Lines
  - drawing, 130
  - storing, 157
- LineTo(), 130
- Local rotations, 298
- LoEnglish units, 190
- LRotate(), 298, 300
- m_, 78
- Mapping modes, 190
- Matrix pointers, 58
- Member access operator, 81
- Member functions, 78
- Menu variables, 78
- Menu bar, 198
- Menu bar editing, 198
- MenuDraw, 198
- Message Box, 139
- Message handlers, 133
- Methods, 78
- MFC
  - Application Wizard, 117
  - shared DLL, 119
  - static library, 119
- MiniRobot project, 315
- MM_LOENGLISH, 190
- MM_TEXT, 190
- Mouse clicks, 151
- Mouse clicks/touch inputs, 391, 428
- Mouse drawing, 151
- Mouse movement, 164, 172
- MouseDraw, 152
- MoveTo(), 130
- Multiple Document Interface, 246
- NearestGridPoint, 186, 413
- New file, 10
- New Project, 9, 116
- Object-oriented, 77
- Objects, 77
- OnDraw(), 126
- OnGesturePan, 402, 427
- OnGesturePressAndTap, 400
- OnGestureRotate, 390
  - enable rotate, 387
- OnGestureTwoFingerTap, 389, 400
- OnGestureZoom, 380
- OnKeyDown, 133
- OnLButtonDown(), 152
- OnNewDocument(), 169
- OnRButtonDown(), 152
- OnSize(), 266
- OnTimer(), 175
- OnTouchInput, 403, 407
- OnTouchInputs, 403, 407
  - TouchArray, 403
- Panning, 402, 427
- Parametric for animation, 317
- Parametric for drawing, 177
- Pens, 155
- Planets
  - basic simulation, 309
  - with graphics and text, 342
- Plotting curves, 333
- Pointers
  - concept, 47
  - for 1D arrays, 49
  - for 2D arrays, 58
  - for objects, 97
  - for structures, 70
  - for variable types, 47
- Points
  - displaying, 130
  - manipulating, 290, 294
- Positioning text labels, 343
- PressAndTap, 400
- Printer output, 189
- printf, 7
- Printing, 189
- private, 80
- Project
  - file types, 17
  - Folder, 15
- Prompts in drop down menus, 207
- Properties
  - of a project, 117
  - of controls, 134
  - of menu bar items, 207
  - of toolbar items, 230
- protected, 80
- public, 80
- Quantizing color, 352
- Radio button dialog, 268
- Reading files, 187
- ReadString(), 284
- Rebuild Solution, 12
- RegisterTouchWindow, 403
- Release configuration, 13, 23, 125
- Release folder, 23, 125
- Repeating calculations, 35, 39
- Resource editing, 198, 248
- Resource View, 198
- (RGB), 155
- Robot animation, 315
  - on touch screen, 438
- Rotate gesture, 390
  - enable rotate, 388
- Rubber-banding, 164
- Scrolling, 190, 278
- SelectObject(), 161, 302
- Serialize function, 187, 280
- SetPixel(), 130
- SetROP2(), 167
- SetScrollSizes, 191, 279
- SetTimer(), 174
- Shortcut keys, 208, 212
- Show colors window, 228
- Simple calculations, 32
- SimpleAnimate, 169
  - on touch screen, 394
- SimpleDraw, 157
- SimpleDrawCir, 176
- Simply supported beam, 371
- Simple document interface, 117
- SnapDraw, 246
- Snap-to-grid, 183, 257, 411
- Solution Building, 17
- Solution Explorer, 5, 86
- Solution File, 15
- Started Visual C++, 4
- Static text box, 236
- Status bar, 236, 209
- String processing, 361
- Structure AddData, 66
- Structure pointer, 70
- Structures, 65
- Test dialog, 272
- Text boxes, 343
- TextOut(), 130
- TODO, 127
- Toolbars
  - prompts, 229
  - Toolbar editing, 201
  - tooltips, 230
- Touch screen programming
  - CWnd functions, 377
  - first example, 375
  - gesture details, 384
  - RegisterTouchWindow, 403
  - swiping, 446
- TwoDObjects, 90
- TwoShapes, 294
- TwoDShapes, 304
- TwoFingerTap, 389, 400
- Update user interface, 224
- UpdateAllViews(), 149
- Vector pointer, 50
- View class
  - concept, 101, 127
  - member functions, 140
  - member variables, 140
- Virtual functions, 93
- Visual C++, 1
- Visual C++ versions, 3, 4
- Visual Studio, 1
- while loop, 28
- Window cascade, 247
- Window tile, 247
- WinMain, 122
- Workspace area, 5
- WriteString(), 283
- Writing files, 187, 282
- Zoom with pan, 425
- Zoom/pinch, 376

## 使用 Visual C++® 进行 Windows® 和图形编程简介

### 随书媒体包

### 第二版

《使用 Visual C++ 进行 Windows 和图形编程（第 2 版）》为学习 Windows 编程提供了一种通俗易懂的方法。本书旨在为包括在职工程师、工程专业学生以及其他对 Windows 编程及其便捷图形功能感兴趣的技术人员介绍 Visual C++。虽然本书面向技术读者，但其中的数学内容较为浅显，大多数对 C++ 编程感兴趣的人都可以读懂。读者将以一种自然的方式了解 Windows 编程；利用面向对象环境、Microsoft Foundation Classes（MFC）以及文档/视图组织方式。Visual C++ 是 Microsoft Visual Studio 的一部分，为从设计到调试的所有阶段提供完整的程序开发支持。

第二版对原书进行了更新，反映了自第一版以来 Visual C++ 和 Windows 环境的发展。书中所有示例项目、图表和文本均已修订，并增加了对触摸屏发展的覆盖。两个关于触摸屏编程的新章节基于本书中发展起来的编程策略。新示例演示了触摸屏操作，并考虑了针对平板电脑环境的编程。

本书的随书媒体包中提供了七十多个示例项目。每个示例项目的结构和代码都以循序渐进的方式进行了详细描述。每章末尾的练习提供了重温和扩展教程示例的机会。媒体包文件包括所有项目的完整程序代码，以及用于处理几何对象和图表的类和函数文件。图形示例只需要标准的 Microsoft 资源，并可以轻松适应各种应用程序。

