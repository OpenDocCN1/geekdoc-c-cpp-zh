# Visual C++ 与 MFC 编程





![](img/8d750926e7c1e0d6ded8725292a4384d_0_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_0_1.png)


![](img/8d750926e7c1e0d6ded8725292a4384d_0_2.png)


![](img/8d750926e7c1e0d6ded8725292a4384d_14_0.png)

## 第1章: Microsoft Visual C++简介

- Microsoft Visual C++环境
- 可浮动和可停靠窗口
- Visual C++项目和文件
- 帮助

### 1.1 Microsoft Visual C++环境

### 1.1.1 简介

Microsoft Visual C++是一种用于为Microsoft Windows操作系统创建应用程序的编程环境。要使用此电子书，您必须已安装Microsoft Visual C++ 6.0或Microsoft Visual Studio 6.0。

虽然Microsoft Visual C++ .Net以一个价格提供两个编程环境，但在这本书中，我们将使用Microsoft Visual Studio 6.0，并且仅涵盖Microsoft Foundation Class (MFC)库程序。

安装后，要使用编程环境，您必须先打开它。为此，您将单击“开始” -> “(所有)程序” -> “Microsoft Visual Studio 6.0” -> “Microsoft Visual Studio 6.0”。

如果您使用的是版本6，要打开它，您将单击“开始” -> “(所有)程序” -> “Microsoft Visual Studio 6.0” -> “Microsoft Visual C++ 6.0”

| 本书使用->箭头表示菜单请求。 |
| 从现在起，在这本书中，| 表示 |
| 请求示例 | 表示 |
| Edit -> Copy | 单击Edit，然后单击Copy |
| View -> Toolbars -> Custom | 单击View，将鼠标悬停在Toolbars上，然后单击Custom |

### 实践学习：启动Microsoft Visual C++

- 要启动Microsoft Visual C++或Visual Studio，在任务栏上，单击“开始”(所有)程序 -> Microsoft Visual Studio 6.0 -> Microsoft Visual Studio 6.0

![](img/8d750926e7c1e0d6ded8725292a4384d_15_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_16_0.png)

图1: Microsoft Visual Studio IDE

### 1.1.2 集成开发环境

打开Microsoft Visual Studio后，您看到的屏幕称为集成开发环境或IDE。IDE是您用来创建程序的一组工具。Microsoft Visual C++ 6和Microsoft Visual Studio .Net的IDE设计有显著差异。虽然版本6与Microsoft Visual Basic相比具有独特的设计，但Microsoft的编程环境在2002和2003版本中共享相同的外观。

### 1.1.3 标题栏

- 1. 系统图标用于标识您正在使用的应用程序。几乎每个应用程序都有自己的系统图标。系统图标包含其自己的操作列表；例如，它可以用于移动、最小化、最大化或关闭（双击时）窗口。要查看其操作列表，请单击它

![](img/8d750926e7c1e0d6ded8725292a4384d_16_1.png)

- 2. 要看示例，在系统菜单显示时，单击“最小化”。要恢复IDE，在任务栏上，单击Microsoft Visual C++

- 3. 标题栏的主部分显示Microsoft Visual C++。此起始标题在开始时显示，直到您决定创建特定类型的应用程序，然后标题会更改。一旦我们开始一些编程作业，您就会体验到这一点。

- 4. 标题栏的主部分还用于移动、最小化、最大化IDE的顶部区域，或关闭Visual Studio。在标题栏的右侧部分，有三个系统按钮，其作用如下

| 按钮 | 作用 |
|---|---|
| 最小化窗口 | 最小化窗口 |
| 最大化窗口 | 最大化窗口 |
| 还原窗口 | 还原窗口 |
| 关闭窗口 | 关闭窗口 |

### 1.1.4 主菜单

在标题栏下方，有一排位于灰色条上的单词。这称为菜单或主菜单。

> 在此电子书中，表达式“主菜单”指的是IDE顶部的菜单。MSVC表示Microsoft Visual C++，MSVC 6表示Microsoft Visual C++ 6.0，MSVC 7表示Microsoft Visual C++ 2003

要使用菜单，您单击其中一个单词，菜单就会展开。

如果主菜单中缺少某个项，您可以自定义它。

- 1 单击“文件”。您将遇到四种主要类型的菜单。

| 项 | 单击时，独立菜单的行为 |

这取决于单击它之前的操作。在“文件”菜单下，示例包括关闭、全部保存或退出。例如，如果您单击关闭，Microsoft Visual Studio将查明当前文件是否已保存。如果已保存，文件将被关闭；否则，系统会询问您是否要在关闭前保存它

- 2 要看示例，单击“退出”。

- 3 与之前一样启动Microsoft Visual C++

- 4 页面设置...
- 当前无法访问已禁用的菜单。
- 此类菜单取决于另一个操作或其他内容的可用性。
- 要看示例，在主菜单上，单击“窗口”：



![](img/8d750926e7c1e0d6ded8725292a4384d_18_0.png)

- 5. 带有三个点的菜单意味着需要执行中间操作才能应用其指定行为。通常，此菜单会调用一个对话框，用户需要在其中做出决定。例如，在主菜单上，将鼠标定位到“文件”，然后单击“打开工作区”...

- 6. 在对话框中，找到存放已下载练习的文件夹。在“查找范围”组合框中定位并显示 Exercise1 文件夹：

![](img/8d750926e7c1e0d6ded8725292a4384d_18_1.png)

图 2：打开工作区

- 7. 单击 Exercise1，然后单击“打开”。

- 8. 源代码控制 ▼ 带有箭头的菜单包含其下的一组菜单项。位于另一个菜单下的菜单称为子菜单。要使用此类菜单，需将鼠标定位到其上以显示其子菜单。例如，在主菜单上，单击“项目”，并将鼠标定位到“添加到项目”...

![](img/8d750926e7c1e0d6ded8725292a4384d_19_0.png)

- 9. 要关闭菜单，请单击“项目”
- 10. 请注意，在主菜单（以及任何菜单）中，每个单词都有一个字母下划线。示例包括“文件”中的 F、“编辑”中的 E、“视图”中的 V 等。该下划线字母称为访问键。它允许你使用键盘访问相同的菜单项。要使用访问键，菜单应首先获得焦点。按 Alt 或 F10 键可使菜单获得焦点。
- 11. 要查看示例，请按 Alt
- 12. 请注意，菜单中的一项（即“文件”）的边框呈凸起状态。这意味着菜单已获得焦点。
- 13. 按 T，并注意“工具”菜单已展开。
- 14. 当菜单有焦点且你想要关闭它时，可以按 Esc。例如，按 Esc。
- 15. 请注意，“工具”菜单已折叠，但菜单仍保持焦点。
- 16. 按 F，然后按 O。请注意，“打开”对话框显示。
- 17. 要关闭“打开”对话框，请按 Esc
- 18. 某些菜单项上有一个键或一组键，我们称之为快捷键。此键或此组合键允许你使用键盘执行该菜单上的相同操作。如果快捷键只由一个键组成，直接按下即可。如果快捷键由两个键组成，按住第一个键，在按住第一个键的同时按下第二个键一次，然后释放第一个键。某些快捷键是三个键的组合。要应用示例，按住 Ctrl，然后按 O，再释放 Ctrl。
- 19. 请注意，“打开”对话框已打开。要关闭它，请按 Esc

![](img/8d750926e7c1e0d6ded8725292a4384d_19_1.png)

从今往后，在本书中，

| 按键 | 含义 |
|---|---|
| T | 按下 T 键 |
| Alt + G | 按下并释放 Alt。然后按下 G |
| Ctrl + H | 按住 Ctrl。在仍按住 Ctrl 的同时，按下 H 一次。然后释放 Ctrl |
| Ctrl + Shift + E | 按住 Ctrl。然后按住 Shift。按下 E 一次。释放 Ctrl 和 Shift |

> Microsoft Visual C++ 6 与 Microsoft Visual Studio .Net 的一个区别在于，在版本 6 中，菜单栏可以移动到 IDE 的任何部分。要执行此操作，可以单击并按住“文件”菜单左侧的小垂直把手，然后拖动到任意位置。在 2002 和 2003 版本中，菜单栏无法移动。在所有版本中，主菜单均可自定义。这意味着你可以从菜单中添加和删除项。

#### 1.1.5 工具栏

工具栏是由按钮组成的对象。这些按钮提供与（主）菜单相同的功能，只是更快速。在主菜单下，IDE 配备了一个名为“标准工具栏”的对象。例如，要创建新项目，在主菜单上，可以单击“文件” -> “新建” -> “项目”... 另一方面，标准工具栏配备了一个按钮，可更快速地执行相同操作。

默认情况下，标准工具栏位于主菜单下方，但你可以将其放置在 IDE 的任何其他位置。与菜单一样，工具栏可以自定义。

- 1. 单击并拖动标准工具栏上的把手向下和向右：

![](img/8d750926e7c1e0d6ded8725292a4384d_20_0.png)

- 2. 请注意，工具栏已移动。

- 3. 移动后，可以调整工具栏大小。要执行此操作，请将鼠标定位到工具栏的右边框。单击并向左拖动：

![](img/8d750926e7c1e0d6ded8725292a4384d_20_1.png)

- 4. 要将工具栏恢复到其先前位置，请双击其标题栏。

- 5. 如果你右键单击任何工具栏或菜单上的任何按钮，可以获取可用工具栏列表。例如，右键单击一个工具栏并注意列表

- 6. 要关闭菜单，请按 Esc。在本书中，每个工具栏均按其名称引用

- 7. 工具栏配备了可能不熟悉的按钮。仅查看一个按钮并不明显。了解按钮用途的方法是将鼠标定位到其上方。工具提示将弹出并显示几秒钟。例如，将鼠标（不要单击）定位到标准工具栏上从左数的第二个按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_20_2.png)

- 8. 不要单击，将鼠标移动到另一个按钮和其他按钮上

> 从今往后，任何工具栏上的每个按钮都将以其工具提示命名。这意味着，如果工具提示显示“Hungry”，则其按钮将被称为“Hungry 按钮”。如果工具提示显示“Exercises and Assignments”，则其按钮将被称为“Exercises and Assignments 按钮”。如果要求你单击按钮，请将鼠标定位到不同按钮上，直到其中一个显示所引用的名称。

- 9. 要使用工具栏的按钮，请单击它。例如，单击“打开”按钮。请注意，该操作会调用“打开”对话框。

- 10. 按 Esc 关闭“新建项目”对话框。

- 11. 某些按钮右侧带有箭头。此箭头代表一个菜单。要查看示例，请将鼠标定位到“向导栏操作”按钮并单击其右侧的箭头。观察菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_21_0.png)

- 12. 按 Esc 关闭菜单。

- 13. 要通过添加按钮来自定义标准工具栏，请右键单击菜单栏或工具栏上的任何内容，然后单击“自定义”...

- 14. 在“自定义”对话框中，单击“命令”选项卡。

- 15. 在“类别”列表中，选择“文件”

- 16. 在“按钮”组合框下，单击并拖动“新建”按钮。将其定位为标准工具栏上最左侧的按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_21_1.png)

图 3：自定义 IDE 资源

- 17. 释放鼠标

- 18. 要添加另一个工具栏按钮，在“自定义”对话框仍显示的情况下，在主菜单上单击“文件”

- 19. 按住 Ctrl。单击并按住“打开工作区”... 然后将其拖动并定位到标准工具栏上的任何位置

- 20. 释放 Ctrl 并单击“文件”以关闭其菜单

- 21. 在标准工具栏上，单击并拖动“打开工作区”... 将其定位到“新建”按钮的右侧

- 22. 在标准工具栏上，右键单击“打开工作区”并单击“按钮外观”...

- 23. 单击“仅图像”单选按钮。在“图像”部分，单击第 2 列 – 第 4 行的图标

![](img/8d750926e7c1e0d6ded8725292a4384d_22_0.png)

- 24. 在“按钮外观”对话框中单击“确定”

- 25. 在“自定义”对话框上单击“关闭”按钮

#### 1.1.6 工作室窗口

在创建应用程序时，你将使用一组窗口，每个窗口完成特定用途。在某些窗口中，信息以带有 + 或 – 按钮的树形列表组织。要展开列表，可以单击其 + 按钮。要折叠列表，请单击其 – 符号

工作区被分为单独的窗口，默认情况下，这些窗口作为一个整体停靠在一起：

![](img/8d750926e7c1e0d6ded8725292a4384d_23_0.png)

图 4：工作区窗口

“文件视图”选项卡用于显示项目名称及其文件类别。类别组织为文件夹，包括源文件、头文件和资源文件。它们还可以显示其他依赖文件。

“类视图”用于显示项目使用的类、独立函数和变量：



![](img/8d750926e7c1e0d6ded8725292a4384d_24_0.png)

### 图 5: 资源视图

资源视图显示项目中使用的资源的有组织树形列表：

![](img/8d750926e7c1e0d6ded8725292a4384d_24_1.png)

### 图 6: 工作区的资源视图选项卡

### 实践学习：使用 Studio 窗口

- 1. 在工作区中，单击 ClassView 选项卡，如有需要，单击 Exercise 的 + 按钮以展开它
- 2. 注意类名以 C 开头
- 3. 双击 CMainFrame
- 4. 注意这将在代码编辑器中显示 CMainFrame 类的内容
- 5. 还要注意，文件名显示在标题栏上，为 MainFrm.h
- 6. 要显示 CMainFrame 类的源文件，展开该类并双击 OnCreate，以便在代码编辑器中显示其清单：

![](img/8d750926e7c1e0d6ded8725292a4384d_25_0.png)

### 图 7: 源代码编辑器

### 1.2 可浮动和可停靠的窗口

### 1.2.1 描述

当一个对象（称为窗口）可以在屏幕上采用不同的“可粘贴”或浮动位置时，它被称为可停靠。这意味着这样的窗口可以移动并粘贴到另一个窗口上，也可以简单地独立于同一应用程序的其他窗口放置。可停靠的窗口通过存在“握把”来指示这一点，握把是窗口左侧的 3-D 线条或条形。

要移动窗口，请找到其握把。单击并将其拖动到所需方向。停靠窗口是指将其粘贴到 IDE 的一侧或另一个窗口上。为此，请将其握把拖动到所需侧或必要窗口，然后释放鼠标。

### 实践学习：停靠和浮动窗口

- 1. 单击并按住鼠标在工作区上方，拖动到窗口中心

![](img/8d750926e7c1e0d6ded8725292a4384d_26_0.png)

### 图 8: 移动可停靠窗口

- 2. 要将窗口定位到其先前位置，请双击其标题栏

### 1.3 Visual C++ 项目和文件

### 1.3.1 创建新项目

Microsoft Visual C++ 允许创建各种类型的项目，从常规应用程序到复杂库，从 Win32 应用程序到通信模块或多媒体作业。

创建项目有多种可用选项：

- 在主菜单上，可以单击“文件” -> “新建”...
- 创建新项目的快捷键是 Ctrl + N

执行其中任何操作都将显示“新建项目”对话框，您可以在其中选择要创建的项目类型。

### 实践学习：创建 Microsoft Visual C++ 项目

- 1. 在主菜单中，单击“文件” -> “新建”...
- 2. 在“新建”对话框中，单击“项目”选项卡
- 3. 在列表中，单击“Win32 控制台应用程序”
- 4. 在“位置”编辑框中，将文本替换为 C:\MSVC
- 5. 在“名称”编辑框中，键入 Exercise2

![](img/8d750926e7c1e0d6ded8725292a4384d_27_0.png)

### 图 9: 创建新项目 - Exercise1

- 6. 单击“确定”

- 7. 在“Win32 控制台应用程序 – 第 1 步，共 1 步”中，单击“空项目”

![](img/8d750926e7c1e0d6ded8725292a4384d_27_1.png)

### 图 10: Win32 应用程序向导 - Exercise1

- 8. 单击“完成”，然后单击“确定”

### 1.3.2 创建文件

虽然 Visual C++ 中最常用的文件是头文件和源文件，但此 IDE 允许您创建各种其他非本机 C++ 类型的文件。

要创建文件，在主菜单上可以单击“文件” -> “新建”... 这将打开“新建”对话框，您可以在其中选择所需的文件类型并单击“打开”。默认情况下，新文件将在源代码编辑器中打开。如果要以其他方式打开文件，在“新建”对话框中选择文件后，单击“以...打开”组合框的箭头。

### 实践学习：创建 C++ 文件

- 1. 在主菜单上，单击“文件” -> “新建”...
- 2. 确保已选中“文件”选项卡。单击“C++ 源文件”
- 3. 在“名称”编辑框中，键入 Main 并按 Enter
- 4. 在空文件中，键入以下内容：

```cpp
#include <iostream>
#include <string>
using namespace std;
int main()
{
   cout << "Welcome to College Park - Auto Parts\n";
   return 0;
}
```

- 5. 要保存所有内容，在“标准”工具栏上单击“全部保存”按钮

### 1.3.3 将现有文件添加到项目

如果文件已创建并位于单独的文件夹、驱动器、目录或项目中，您可以将其导入并添加到应用程序。当您决定将现有文件添加到项目时，由于 Visual 对可添加的文件类型提供了很大的灵活性，因此由您负责检查文件是否“有效”，尤其是如果该文件既不是使用 MSVC 创建的，也不是在 Visual C++ 中编译的。

如果您从某处复制文件并将其粘贴到包含项目的文件夹中，该文件仍不被视为项目的一部分。您必须显式添加它。在将现有文件添加到项目之前：

- 在主菜单上，可以单击“文件” -> “添加现有项”...
- 在主菜单上，也可以单击“项目” -> “添加现有项”...
- 在“解决方案资源管理器”中，可以右键单击项目名称，将鼠标悬停在“添加”上，然后单击“添加现有项”...

执行其中任何操作都将打开“添加现有项”对话框。这要求您找到该项并将其选中。准备就绪后，要将其添加到项目，请单击“打开”按钮。如果要先打开它，请单击“打开”按钮的箭头并指定如何打开文件。

### 实践学习：将文件添加到项目

- 1. 在主菜单上，单击“项目” -> “添加到项目” -> “文件”...
- 2. 找到包含本书随附练习的文件夹，并在“查找范围”组合框中显示它。
- 3. 在文件列表中，单击 Main.h，然后单击“打开”
- 4. 在工作区的“文件视图”选项卡中，如有需要，展开“头文件”节点。双击 Main.h 以在源代码编辑器中显示它

### 1.3.4 添加类

要向项目添加类，您有多种选择。可以分别创建头文件，然后创建源文件。也可以从任何有效路径导入现有头文件和源文件。

Microsoft Visual C++ 使创建 C++ 类变得容易。执行此操作时，会准备头文件和源文件。会添加（默认）构造函数和析构函数。您可以删除或完全更改提供的构造函数和/或析构函数。此外，Visual C++ 会在源文件中包含头文件的名称，因此您不会忘记执行此操作。

> 注意
> 在本书中，我们将不遵循著名的“匈牙利”命名法，因为似乎没有人能够遵循或跟上它，甚至包括 Microsoft 的程序员。

Visual C++ 中的大多数类名称都以字母 C 开头。虽然这只是一个建议，任何有效的类名都可以正常工作，但为了保持一致性，在本书中，我们将遵循此约定。

要创建新类并将其添加到项目：

- 在主菜单上，可以单击“插入” -> “新建类”...
- 在工作区的“类视图”选项卡中，可以右键单击项目名称，然后单击“新建类”...

执行其中任何操作都将打开“新建类”对话框。在此处，您可以指定要创建的类类型并单击“打开”。随后，系统会要求您为类提供名称。

### 实践学习：创建类

- 1. 要创建新类，在“类视图”选项卡中，右键单击 Exercise2，然后单击“新建类”...
- 2. 在“新建类”对话框的“名称”编辑框中，键入 CPart

![](img/8d750926e7c1e0d6ded8725292a4384d_30_0.png)

### 图 11: 添加 C++ 类

- 3. 单击“确定”

- 4. 要保存所有内容，在“标准”工具栏上单击“全部保存” ![保存图标]

### 1.3.5 打开文件

文件是计算机内存中作为一个实体对齐的一系列计算机位，以构成文档。要打开文件，只需显示“打开”对话框，然后像使用任何其他可用于打开文件的计算机应用程序一样操作即可。

如果您之前创建或打开过文件，Visual C++ 会在其“文件”菜单下保存最近使用 (MRU) 文件列表。要控制可列出的文件最大数量：

> - 如果使用的是 MSVC 6，请显示“选项”对话框并访问其“工作区”属性页。然后更改“最近文件列表包含”编辑框的值
> - 如果使用的是 MSVC 7，请打开“选项”对话框，在“环境”节点下单击“常规”链接。然后，更改第二个“显示”行的值

其打开各种文件类型的功能使您可以查看文字处理文档、电子表格或演示文稿。

打开非“本机” C++ 或 Visual C++ 文件时，其父应用程序的主菜单和工具栏将接管 Visual C++ 环境的顶部区域。这使您可以使用该应用程序的所有功能。例如，您可以打开一个 word



处理文档，并仿佛在创建文档的应用程序中工作一样使用它。以下是在 Visual C++ 中打开的 Microsoft Word 文档：

![](img/8d750926e7c1e0d6ded8725292a4384d_31_0.png)

图 12: 在 Visual Studio 中打开文件

这意味着在 Visual C++ 中，你能查看的文件不仅限于 C++ 文件。虽然你可以打开各种类型的文档，但这并不意味着它们都能轻松显示。其中一些可能需要遵循特定规则。这就是为什么 Visual C++ 的“打开”对话框配备了“以文件类型打开”组合框的原因。例如，打开带有 .rc 扩展名的文件（即资源文件）时，你可以选择自动打开或作为文本文件打开，结果将取决于所选选项而有所不同。

## 实践学习：打开文件

- 1. 要打开新文件，在主菜单上单击“文件” -> “打开”...
- 2. 找到随本书附带的练习，并在“查找范围”组合框中显示 Exercise1 文件夹
- 3. 确保“文件类型”设置为 C++ 文件 (.c, .cpp, .cxx, .tli, .h, .tlh, .inl, .rc) 或“所有文件”。单击 Exercise1 View.cpp，然后单击“打开”
- 4. 要打开另一个文件，在“标准”工具栏上单击“打开”按钮
- 5. 单击 Exercise1.rc
- 6. 单击“以文件类型打开”组合框的箭头，并选择“文本”

![](img/8d750926e7c1e0d6ded8725292a4384d_32_0.png)

图 13: 使用“打开”对话框打开文件

- 7. 单击“打开”
- 8. 注意，该文件已作为文本打开，尽管它是资源文件，与前一个文件一样
- 9. 要关闭文件，使用主菜单，单击“窗口” -> “关闭”
- 10. 要关闭项目，在主菜单上单击“文件” -> “关闭工作区”
- 11. 当询问是否要关闭所有文档时，单击“是”。同时，同意保存 Main.cpp 文件

## 1.3.6 打开现有项目

项目由各种文件组成，并受其创建环境的影响。项目本身是一个文件，但用于“连接”构成其特定应用程序的所有其他文件。

在 Visual C++ 中，你可以打开的项目类型有限制。这并非异常。每个计算机编程项目都是使用特定环境创建的，每个环境都会根据其判断配置和安排其项目。例如，创建 Borland Delphi 项目所需的文件与 Visual C++ 项目不同，Visual C++ 无法使用此类项目。因此，任何尝试打开无法识别的 Delphi 项目都会产生错误。以下是尝试打开 Delphi 项目时出现的消息框：

![](img/8d750926e7c1e0d6ded8725292a4384d_32_1.png)

图 14: Microsoft Visual C++ 消息框

Visual C++ 已配置为轻松打开带有 .dsw 或 .mdp 扩展名的其自身 Visual C++ 项目。此外，你可以打开使用 Visual C++ 创建的 Win32 项目（你可能无法打开使用 Borland C++ Builder 创建的 Win32 项目）。你还可以打开使用早期版本的 Visual C++ 创建的 Visual C++ 和 Win32 项目。

要打开项目，如果你将其用作最近 8 个项目之一，当 Visual Studio 打开并显示“启动页”时，你应该会看到最近使用的 8 个项目列表。然后可以单击它进行打开。与文件一样，Visual Studio 在其“文件”菜单上保留以前项目的列表。因此，要打开以前使用过的项目之一，可以单击“文件” -> “最近的项目”。如果你看到要查找的项目，可以单击它。如果你经常编写大量项目，可能希望增加文件菜单保留的文件和/或项目列表。为此，在主菜单上，可以单击“工具” -> “选项”... 在“选项”对话框中，单击“环境”下的“常规”节点，并设置所需的“显示”编辑框数量：

![](img/8d750926e7c1e0d6ded8725292a4384d_33_0.png)

图 15: “选项”对话框

## 实践学习：打开项目

- 1. 要打开项目，在主菜单上单击“文件”
- 2. 将鼠标定位到“最近的工作区”上，并单击 Exercise2

### 1.4 获取帮助

### 1.4.1 在线帮助

在处理项目时，你通常需要弄清楚如何做某事，有时还需要知道为什么要这样做。这时你就需要帮助了。你可以使用三种主要类型的帮助：在线帮助、Microsoft 帮助和其他帮助。

安装 Microsoft Visual C++ 6 时，它会询问你是否要安装 MSDN 库。这是因为，除了包含 Visual C++ 或 Visual Studio 安装文件的 CD 或 DVD 之外，还会提供额外的 CD，仅用于帮助文件。在某些情况下，帮助文件被打包在额外的 DVD 中。如果你决定安装 MSDN 库，它将作为独立程序安装，但在内部与 Visual Studio 链接。由于此库非常庞大，你可以/应该将其保留在 CD 或 DVD 上，仅在需要时访问。随 Visual Studio 安装的帮助文件构成了所谓的在线帮助。

Microsoft Visual Studio .Net 将其帮助文件与编程环境一起安装，并在“解决方案资源管理器”窗口中为其创建一到三个选项卡。

在 Code Editor 中工作时，若要获取 MFC 类的帮助，请单击该类并按 F1，HTML Help 窗口将显示该主题的帮助。你也可以直接在 HTML Help 窗口或 MSVC .Net 的帮助选项卡中访问在线帮助。

## 实践学习：获取在线帮助

- 1. 打开随本书附带的练习中的 Exercise 应用程序
- 2. 在“类视图”中，双击 CMainFrame 以显示其头文件。
- 3. 在“代码编辑器”窗口中，单击 CFrameWnd 并按 F1
- 4. 注意，将显示 CFrameWnd 类的描述
- 5. 在主菜单上，单击“帮助” -> “索引”...
- 6. 键入 WinMain 并按 Enter

### 1.4.2 其他帮助类型

在 C++ 编程环境中，Microsoft Visual C++ 是互联网上文档最齐全的环境。帮助的主要位置是 MSDN 库网站。除了你在 Visual C++ CD 或 DVD 上获得的信息之外，此 Microsoft 网站会定期更新。

还有许多其他专门针对 Visual C++ 的网站。我们也提供自己的网站以及支持本书的网站。

另一种可用的帮助类型是通过新闻组、同事或朋友。

![](img/8d750926e7c1e0d6ded8725292a4384d_36_0.png)

## 第 2 章：MFC 简介

- Microsoft 基础类库
- 框架基础
- 消息框

### 2.1 Microsoft 基础类库

### 2.1.1 简介

Microsoft 基础类 (MFC) 库提供了一组函数、常量、数据类型和类，以简化为 Microsoft Windows 操作系统创建应用程序。为实现其功能，MFC 被组织为类的层次结构树，其祖先是 **CObject**。虽然你可以为应用程序创建 C++ 类，但你在本书中将使用的大多数类都直接或间接继承自 **CObject**。

### 2.1.2 CObject，祖先类

**CObject** 类奠定了其他类可以在此基础上构建的宝贵基础。使用继承规则，**CObject** 的功能可以透明地应用于其他类，我们将逐步学习。**CObject** 提供的一些功能包括：执行值流式传输以保存或打开文件内容、控制其继承类的动态创建和销毁、检查类变量的有效性等。

你几乎不会在程序中直接使用 **CObject**。相反，你可以创建基于 **CObject** 的自己的类。示例如下：

```
class CStudent : public CObject
{
public:
    CStudent();
    char *Make;
    char *Model;
    int Year;
    int Mileage;
    int Doors;
    double Price;
};
```

### CObject 方法

从 **CObject** 继承类时，你的对象可以利用其父类 **CObject** 的功能。这意味着你将可以使用其方法提供的功能。**CObject** 类的一些方法如下：

**CObject()**: 此构造函数允许你使用 **CObject** 的实例。如果你已创建基于 **CObject** 的类，在声明对象实例时，默认的 **CObject** 构造函数可用，并使你能够访问 **CObject** 方法。

**CObject(const CObject &Src)**: 如果你想复制 **CObject** 派生类的变量以在程序中使用（例如，将其赋值给另一个变量），可以使用继承的复制构造函数。由于对象派生自 **CObject**，编译器将按成员逐个复制该变量。

**Serialize()**: 此方法允许你流式传输对象成员的值。





AssertValid()：此方法用于检查您的类。因为继承的类通常旨在基于父类提供新功能，当您基于 CObject 创建类时，应为您的变量提供检查过程。在这种情况下，您应提供 AssertValid() 方法的自定义实现。例如，您可以使用它来检查无符号 int 变量是否始终为正。

应用程序的对象向操作系统发送消息以指定其需求。MFC 提供一个特殊类来管理这些众多消息。该类称为 CCmdTarget。在处理消息时，我们将再次讨论它。

#### 2.1.3 基本应用程序

要创建一个程序（也称为应用程序），您需要从 MFC 的 CWinApp 派生一个类。CWinApp 代表 Class For A Windows Application（Windows 应用程序类）。

以下是从 CWinApp 派生类的示例：

```
struct CSimpleApp : public CWinApp
{
};
```

由于 CWinApp 类定义在 AFXWIN.H 头文件中，请确保在使用 CWinApp 的地方包含该文件。要使您的应用程序类对应用程序的对象可用且可访问，您必须从它声明一个全局变量，并且您的应用程序只能有一个变量：

```
struct CSimpleApp : public CWinApp
{
};
CSimpleApp theApp;
```

CWinApp 类派生自 CWinThread 类。CWinApp 类提供应用程序所需的所有基本功能。它配备了一个名为 InitInstance() 的方法。要创建应用程序，您必须在自己的类中重写此方法。其语法是：

```
virtual BOOL InitInstance();
```

此方法用于创建应用程序。如果成功，它返回 TRUE 或非零值。如果无法创建应用程序，它返回 FALSE 或 0。以下是实现它的示例：

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance() { return TRUE; }
};
```

根据您的 C++ 知识，请记住该方法也可以这样实现：

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance()
    {
} return TRUE;
};
```

或：

```
struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

BOOL CSimpleApp::InitInstance()
{
    return TRUE;
}
```

#### 实践学习：构建简单应用程序

- 1. 启动 Microsoft Visual Studio 或 Microsoft Visual C++
- 2. 在主菜单上，单击“文件” -> “新建”...
- 3. 在“项目”选项卡中，单击 Win32 Application
   将名称指定为 Windows Fundamentals

![](img/8d750926e7c1e0d6ded8725292a4384d_39_0.png)

图 16：新建项目 - Windows Fundamentals

- 4. 单击“确定”

- 5. 在 Win32 Application – 第 1 步，共 1 步中，单击“空项目”单选按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_40_0.png)

图 17：Win32 应用程序向导 - Windows Fundamentals

- 6. 单击“完成”，然后单击“确定”

- 7. 为确保此应用程序使用 MFC，在主菜单上，单击“项目” -> “设置”...

- 8. 在“项目设置”对话框中，在“常规”选项卡中，在“Microsoft Foundation Classes”组合框中，选择“在共享 DLL 中使用 MFC”。

![](img/8d750926e7c1e0d6ded8725292a4384d_40_1.png)

图 18：窗口框架属性页

- 9. 单击“确定”

- 10. 创建一个 C++ 源文件并将其命名为 Exercise

![](img/8d750926e7c1e0d6ded8725292a4384d_41_0.png)

图 19：添加新项 - Windows Fundamentals

- 11. 单击“打开”

- 12. 要创建应用程序，请按以下方式修改文件：

```
#include <afxwin.h>

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance() { return TRUE; }
};

CSimpleApp theApp;
```

- 13. 要测试应用程序，请按 Ctrl + F5

![](img/8d750926e7c1e0d6ded8725292a4384d_41_1.png)

图 20：Microsoft 开发环境 - 消息框

- 14. 当询问是否要生成项目时，单击“是”

- 15. 将不会出现任何内容，因为我们未定义预期行为

### 2.2 框架基础

#### 2.2.1 简介

窗口的基本功能在名为 **CWnd** 的类中定义。从 **CWnd** 创建的对象必须有一个父级。换句话说，它必须是一个次要窗口，即从另一个现有窗口调用的窗口。

**CWnd** 类派生出一个名为 **CFrameWnd** 的类。该类实际上描述窗口或定义窗口的外观。窗口的描述包括名称、大小、位置等项目。要使用 **CFrameWnd** 类创建窗口，您必须创建一个从 **CFrameWnd** 类派生的类。

![](img/8d750926e7c1e0d6ded8725292a4384d_42_0.png)

图 21：窗口示意图

如同现实世界一样，Microsoft Windows 窗口在显示器屏幕上可以被识别，因为它有一个边框。要创建这样的窗口，您可以使用 **CFrameWnd** 类。**CFrameWnd** 提供多种创建窗口的替代方案。例如，它配备了一个名为 Create() 的方法。Create() 方法使用一组定义完整窗口的参数。

**CFrameWnd::Create()** 方法的语法如下：

```
BOOL Create(
    LPCTSTR lpszClassName,
    LPCTSTR lpszWindowName,
    DWORD dwStyle = WS_OVERLAPPEDWINDOW,
    const RECT& rect = rectDefault,
    CWnd* pParentWnd = NULL,
    LPCTSTR lpszMenuName = NULL,
    DWORD dwExStyle = 0,
    CCreateContext* pContext = NULL );
```

如您所见，创建窗口只需要两个参数，其他参数虽然有价值，但是可选的。

正如您从 C++ 中所学，程序中的每个类都有一个名称。名称让编译器知道要创建哪种对象。类名遵循 C++ 名称的约定。也就是说，它必须是一个以空字符结尾的字符串。Win32 和 MFC 应用程序中使用的许多类对 Visual C++ 编译器来说已经是已知的。如果编译器知道您正在尝试使用的类，您可以将 lpszClassName 指定为 **NULL**。在这种情况下，编译器将使用 **CFrameWnd** 对象的特征作为类名。因此，Create() 成员函数可以按如下方式实现：

```
Create(NULL);
```

计算机中的每个对象都有一个名称。同样，窗口也必须有一个名称。窗口名称作为 Create() 方法的 lpszWindowName 参数指定。在计算机应用程序中，窗口名称是显示在窗口顶部区域的名称。这是用于标识窗口或应用程序的名称。例如，如果窗口显示 Basic Windows Application，则该对象称为“Basic Windows Application 窗口”。以下是一个示例：

```
Create(NULL, "Basic Windows Application");
```

![](img/8d750926e7c1e0d6ded8725292a4384d_43_0.png)

图 22：带有标题栏的窗口框架

在所有窗口中，您都应该指定窗口名称。如果省略它，您的窗口的用户将难以识别它。以下是这样的窗口示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_43_1.png)

图 23：没有标题的窗口框架

#### 2.2.2 对主窗口的引用

创建窗口后，为了让应用程序使用它，您可以使用用于创建窗口的类的指针。在此情况下，即 CFrameWnd 的指针。要使用框架窗口，请将其指针分配给 CWinThread::m_pMainWnd 成员变量。这在您的应用程序的 InitInstance() 实现中完成。

在任何时候，要在程序的任何位置获取 m_pMainWnd 的指针，您可以调用 AfxGetMainWnd() 函数。其语法是：

```
CWnd* AfxGetMainWnd();
```

此函数仅返回一个指向 CWnd 的指针。因为 MFC 的所有窗口对象都基于 CWnd 类，因此此函数可以让您访问应用程序中使用的主类。

### 实践学习：创建简单窗口

- 1. 要为窗口创建框架，请在文件中键入以下内容：

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
    public:
        CSimpleFrame()
        {
            // Create the window's frame
            Create(NULL, "Windows Application");
        }
};

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance()
    {
        // Use a pointer to the window's frame for the application
        // to use the window
        CSimpleFrame *Tester = new CSimpleFrame ();
        m_pMainWnd = Tester;

        // Show the window
        m_pMainWnd->ShowWindow(SW_SHOW);
        m_pMainWnd->UpdateWindow();

        return TRUE;
    }
};
```

```
CSimpleApp theApp;
```

- 2. 保存文件。
- 3. 要在类外部实现方法，请按以下方式修改文件：

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
    public:
        CSimpleFrame();
};

CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application");
}

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

BOOL CSimpleApp::InitInstance()
{



```
// Use a pointer to the window's frame for the application
// to use the window
CSimpleFrame * Tester = new CSimpleFrame ();
m_pMainWnd = Tester;

// Show the window
m_pMainWnd->ShowWindow(SW_SHOW);
m_pMainWnd->UpdateWindow();

return TRUE;
}
```

CSimpleApp theApp;

![](img/8d750926e7c1e0d6ded8725292a4384d_45_0.png)

图 24: Windows 应用程序

- 4. 测试程序
- 5. 要关闭窗口，请单击其系统关闭按钮 X 并返回到 MSVC
- 6. 要使用 CObject::AssertValid() 方法提供检查过程，并使用 CObject::Dump() 方法进行诊断服务，请按如下更改文件：

```
#include <afx.h>
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame();
}

#ifdef _DEBUG
    virtual void AssertValid() const;
    virtual void Dump(CDumpContext& dc) const;
#endif
};

struct CSimpleApp : public CWinApp
{
 BOOL InitInstance();
};

CSimpleFrame::CSimpleFrame()
{
 // Create the window's frame
 Create(NULL, "Windows Application");
}

// Frame diagnostics
#ifdef _DEBUG
void CSimpleFrame::AssertValid() const
{
 CFrameWnd::AssertValid();
}

void CSimpleFrame::Dump(CDumpContext& dc) const
{
 CFrameWnd::Dump(dc);
}
#endif // _DEBUG

BOOL CSimpleApp::InitInstance()
{
 CSimpleFrame *Tester = new CSimpleFrame();
 m_pMainWnd = Tester;

 m_pMainWnd->ShowWindow(SW_SHOW);
 m_pMainWnd->UpdateWindow();

 return TRUE;
}

CSimpleApp theApp;
```

- 7. 测试程序并返回到 MSVC

#### 2.2.3 宏简介

在创建直接或间接派生自 **CObject** 的对象时，例如 **CFrameWnd**，您应让编译器知道您希望对象能够动态创建。为此，请使用 **DECLARE_DYNCREATE** 和 **IMPLEMENT_DYNCREATE** 宏。**DECLARE_DYNCREATE** 宏在类的头文件中提供，并以类名作为参数。示例为 **DECLARE_DYNCREATE(CTheFrame)**。在实现类之前或在其源文件中，使用 **IMPLEMENT_DYNCREATE** 宏，向其传递两个参数：您的类名以及您从中派生的类名。

我们提到，要从应用程序类访问由 **CFrameWnd** 派生的类的框架，必须使用指向框架类的指针。另一方面，如果要从窗口框架访问使用 **CWinApp** 类创建的应用程序，则使用 **AfxGetApp()** 全局函数。

### 实践学习：创建简单窗口

- 1. 要使用动态宏，请按如下更改文件：

```
#include <afx.h>
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame();
    DECLARE_DYNCREATE(CSimpleFrame)

#ifdef _DEBUG
    virtual void AssertValid() const;
    virtual void Dump(CDumpContext& dc) const;
#endif
};

struct CSimpleApp : public CWinApp
{
    BOOL InitInstance();
};

IMPLEMENT_DYNCREATE(CSimpleFrame, CFrameWnd)

CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application");
}
...

CSimpleApp theApp;
```

- 2. 测试应用程序并返回到 MSVC。

#### 2.2.4 Windows 样式

Windows 样式是控制窗口外观、边框、最小化、最大化或调整大小状态等特征的属性。

创建窗口后，要向用户显示它，可以向其应用 WS_VISIBLE 样式。示例如下：

```
Create(NULL, "Windows Application", WS_VISIBLE);
```

窗口顶部有一个称为标题栏的长条。这是我们上面提到过的部分，用于显示窗口名称。该栏通过为样式参数指定 WS_CAPTION 值来添加。示例如下：

```
Create(NULL, "Windows Application", WS_CAPTION);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_48_0.png)

图 25: 框架的标题栏

窗口通过其大小来标识，可以通过其边框看到。边框通过为样式指定 WS_BORDER 值来赋予窗口。如上所示，使用 WS_CAPTION 样式也会为窗口添加边框。

创建带有标题和边框的窗口的快捷方式是使用 WS_OVERLAPPED 样式：

```
Create(NULL, "Windows Application", WS_OVERLAPPED);
```

如您不久将看到，可以将多种样式应用于同一窗口。要组合样式，请使用由符号 | 表示的按位 OR 运算符。例如，如果有一个名为 WS_ONE 的样式，并希望将其与 WS_OTHER 样式组合，可以使用 WS_ONE | WS_OTHER。

标题栏有多种用途。例如，它显示窗口名称。在此示例中，该窗口名为 Window Application。标题栏还允许用户移动窗口。为此，用户可以单击并拖动标题栏的一部分，同时向所需方向移动。

使用窗口后，用户可能希望关闭它。通过使用或添加 WS_SYSMENU 样式即可实现此目的。该样式添加一个带有 X 的按钮，称为系统关闭按钮 X。示例如下：

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_48_1.png)

图 26: 带有系统菜单的框架

窗口显示时，会占据屏幕的某个区域。要访问其他窗口（例如显示隐藏在后面的窗口），用户可以将窗口大小完全缩小并使其从屏幕上消失，而无需关闭窗口。这称为最小化窗口。能够最小化窗口的功能得益于一个名为最小化按钮的系统按钮。要允许此功能，请提供或添加 WS_MINIMIZEBOX 样式：

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_49_0.png)

图 27: 带有最小化按钮的框架

与最小化窗口相反，用户可以更改其大小以占据整个屏幕区域。这称为最大化窗口。此功能通过系统最大化按钮提供。要允许此功能，请提供或添加 WS_MAXIMIZEBOX 样式。

如果使用 WS_SYSMENU 和 WS_MINIMIZEBOX 样式但不使用 WS_MAXIMIZEBOX 样式创建窗口，则最大化按钮将被禁用，用户将无法最大化窗口：

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX);
```

![](img/8d750926e7c1e0d6ded8725292a4384d_49_1.png)

图 28: 带有最大化按钮的框架

另一方面，如果不希望用户能够最小化窗口，请使用 WS_SYSMENU 和 WS_MINIMIZEBOX 但不使用 WS_MAXIMIZEBOX 样式创建窗口：

```
Create(NULL, "Windows Application", WS_VISIBLE | WS_SYSMENU | WS_MAXIMIZEBOX);
```

因此，如果要提供所有三个系统按钮，请提供它们的样式。

您还可以控制窗口启动时是以最小化还是最大化状态出现。要在启动时最小化窗口，请应用 WS_MINIMIZE 样式。另一方面，要在启动时获得最大化窗口，请使用 WS_MAXIMIZE 样式。该样式还为窗口提供边框。如果未指定 WS_CAPTION，可以使用 WS_BORDER 值确保窗口具有边框。

用户可能希望控制的窗口效果之一是其大小。例如，用户可能希望收缩、放大、缩小或调高窗口。为此，用户会将鼠标定位在边框之一上，单击并向所需方向拖动。此操作称为调整窗口大小。要让用户能够更改窗口大小，窗口必须具有称为厚框的特殊边框类型。要提供此边框，请应用或添加 WS_THICKFRAME 样式：

```
Create(NULL, "Windows Application",
           WS_VISIBLE | WS_SYSMENU | WS_MINIMIZEBOX |
           WS_MAXIMIZEBOX | WS_THICKFRAME);
```

由于许多窗口都需要此功能，一种特殊样式可以将它们组合在一起，称为 WS_OVERLAPPEDWINDOW。因此，您可以按如下方式创建可调整大小的窗口：

```
Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW);
```

### 实践学习：构建常规窗口

- 1. 要创建可调整大小的窗口，请按如下更改文件：

```
CSimpleFrame::CSimpleFrame()
{
   // Create the window's frame
   Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW);
}
```

- 2. 测试程序。当窗口出现时，最小化、最大化、还原和调整其大小：

![](img/8d750926e7c1e0d6ded8725292a4384d_50_0.png)

图 29: Windows 应用程序 - 调整大小

- 3. 要关闭窗口，请单击其系统关闭按钮

#### 2.2.5 Windows 位置

要定位显示器屏幕上显示的内容，计算机使用类似于笛卡尔的坐标系，但原点位于屏幕左上角的



屏幕。使用此坐标系，可以通过点到屏幕左上角的水平和垂直距离来定位任何点：

![](img/8d750926e7c1e0d6ded8725292a4384d_51_0.png)

图 30: 窗口原点示例

为管理此类距离，操作系统使用一个由水平和垂直距离表示的点。Win32 库提供一个名为 POINT 的结构，定义如下：

```
typedef struct tagPOINT {
    LONG x;
    LONG y;
} POINT;
```

x 成员变量是从屏幕左边框到该点的距离。y 变量表示从屏幕顶边框到该点的距离。

除了 Win32 的 POINT 结构外，Microsoft Foundation Class (MFC) 库还提供 CPoint 类。它提供与 POINT 结构相同的功能。作为 C++ 类，它添加了定位点所需的更多功能。

CPoint::CPoint() 默认构造函数可用于声明点变量而无需指定其位置。如果你知道点的 x 和 y 坐标，可以使用以下构造函数创建点：

```
CPoint(int X, int Y);
```

#### 2.2.6 窗口大小

虽然点用于定位屏幕上的对象，但每个窗口都有大小。大小提供与对象相关的两个度量。对象的大小可以表示如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_52_0.png)

图 31: 窗口位置示例

对象的宽度（表示为 CX）是从其左边框到右边框的距离，以像素提供。

对象的高度（表示为 CY）是从其顶边框到底边框的距离，以像素给出。

为表示这些度量，Win32 库使用定义如下的 SIZE 结构：

```
typedef struct tagSIZE {
    int cx;
    int cy;
} SIZE;
```

除了 Win32 的 SIZE 结构外，MFC 还提供 CSize 类。该类与 SIZE 具有相同的功能，但添加了 C++ 类的特性。例如，它提供五个构造函数，允许你以任意方式创建大小变量。构造函数如下：

```
CSize();
CSize(int initCX, int initCY);
CSize(SIZE initSize);
CSize(POINT initPt);
CSize(DWORD dwSize);
```

默认构造函数允许你声明值尚不可用的 `CSize` 变量。接受两个参数的构造函数允许你提供宽度和高度来创建 `CSize` 变量。如果你想要另一个 `CSize` 或 `SIZE` 变量，可以使用 `CSize(SIZE initSize)` 构造函数将其值赋给你的变量。你可以使用 `POINT` 或 `CPoint` 变量的坐标来创建和初始化 `CSize` 变量。当我们研究鼠标效果时，将了解可以使用鼠标指针位置的坐标。这些坐标可以帮助你定义 `CSize` 变量。

除了构造函数，`CSize` 类还配备了不同的方法，可用于对 `CSize` 和 `SIZE` 对象执行各种操作。例如，你可以将两个大小相加以获得新大小。你还可以比较两个大小以了解它们是否相同。

#### 2.2.7 窗口尺寸

当窗口显示时，可以根据其相对于显示器边框的位置在屏幕上识别它。窗口也可以通过其宽度和高度来识别。这些特性由 `Create()` 方法的 _rect_ 参数指定或控制。该参数是一个矩形，可以通过 Win32 `RECT` 结构或 MFC 的 `CRect` 类创建。首先，你必须了解 Microsoft Windows 如何表示矩形。

矩形是一个具有四条边或边框的几何图形：顶、右、底和左。窗口也被视为矩形。因此，它可以表示如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_54_0.png)

图 32: 窗口原点和位置示例

Microsoft Windows 将项目表示为一个坐标系，其原点 (0, 0) 位于屏幕左上角。其他所有内容都从该点定位。因此：

- 屏幕左边框到窗口左边框的距离表示左度量
- 屏幕顶边框到窗口顶边框的距离是顶度量。
- 屏幕左边框到窗口右边框的距离表示右度量
- 屏幕顶边框到窗口底边框的距离是底度量。

为表示这些距离，Win32 API 提供一个名为 RECT 的结构，定义如下：

```
typedef struct _RECT {
    LONG left;
    LONG top;
    LONG right;
    LONG bottom;
} RECT, *PRECT;
```

此结构可用于控制窗口在坐标系上的位置。它也可用于控制或指定窗口的尺寸。要使用它，请为每个成员变量指定一个自然数值，并将其变量作为 Create() 方法的 rect 参数传递。示例如下：

```
RECT Recto;
Recto.left = 100;
Recto.top = 120;
Recto.right = 620;
Recto.bottom = 540;
Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW, Recto);
```

除了 Win32 RECT 结构外，MFC 还提供了一种在窗口上表示矩形的替代方法。具体做法如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_55_0.png)

图 33: 窗口位置、原点和大小示例

除了左、顶、右和底度量外，窗口还以其宽度和高度而闻名。宽度是矩形从左到右边框的距离。高度是矩形从顶到底边框的距离。为识别所有这些度量，Microsoft Foundation Classes 库提供一个名为 CRect 的类。该类提供各种构造函数，用于以几乎任何方式表示矩形。CRect 类提供以下构造函数：

```
CRect();
CRect(int l, int t, int r, int b);
CRect(const RECT& srcRect);
CRect(LPCRECT lpSrcRect);
CRect(POINT point, SIZE size);
CRect(POINT topLeft, POINT bottomRight);
```

默认构造函数用于声明尺寸未知的 **CRect** 变量。另一方面，如果你知道矩形的左、顶、右和底度量（如 **RECT** 结构所示），可以使用它们来声明和初始化矩形。同样，你可以分配一个 **CRect**、一个 **RECT**、一个指向 **CRect** 的指针或一个指向 **RECT** 的变量来初始化 **CRect** 实例。

如果你不知道或不想指定窗口的位置和尺寸，可以将 rect 参数的值指定为 _rectDefault_。在这种情况下，编译器将使用其自身的内部值作为该参数。

### 实践学习：控制窗口大小

- 1. 要指定窗口的位置和大小，请按以下方式更改 MainFrm.cpp 文件：

```
CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480));
}
```

- 2. 测试应用程序。查看窗口后，关闭它并返回到编程环境。

#### 2.2.8 窗口父级

许多应用程序由不同的窗口组成，正如我们最终将学到的那样。当应用程序使用各种窗口时，这些对象中的大部分都依赖于某个特定窗口。它可能是创建的第一个窗口，也可能是你指定的另一个窗口。这样的窗口称为父窗口。所有其他窗口都直接或间接依赖于它。

如果你创建的窗口依赖于另一个窗口，可以指定它有一个父窗口。这是通过 **CFrameWnd::Create()** 方法的 _pParentWnd_ 参数完成的。如果窗口没有父窗口，请以 **NULL** 值传递该参数。

### 实践学习：指定窗口的父级

- 1. 要指定当前窗口没有父窗口，请按以下方式更改 Create() 方法：

```
CSimpleFrame::CSimpleFrame()
{
    // Create the window's frame
```





### 2.3 消息框

#### 2.3.1 定义

A message box is a bordered rectangular window that displays a short message to the user. The message can be made of one sentence, various lines, or a few paragraphs. The user cannot change the text but can only read. A message box is created either to inform the user about something or to request his or her decision about an issue. When a dialog box displays from an application, the user must close it before continuing using the application. This means that, as long as the message box is displaying, the user cannot access any other part of the application until the message box is first dismissed.

消息框是一个带边框的矩形窗口，用于向用户显示简短消息。消息可以由一句话、多行或几个段落组成。用户无法修改文本，只能阅读。创建消息框的目的要么是告知用户某事，要么是请求用户就某个问题做出决定。当应用程序显示一个对话框时，用户必须先关闭它才能继续使用应用程序。这意味着，只要消息框正在显示，用户就无法访问应用程序的任何其他部分，直到消息框首先被关闭。

The simplest message box is used to display a message to the user. This type of message box is equipped with only one button, labelled OK. Here is an example:

最简单的消息框用于向用户显示消息。这种类型的消息框只配备一个按钮，标记为 OK。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_57_0.png)

Figure 34: A Simple Message Box

图 34：简单的消息框

A more elaborate or detailed message box can display an icon and/or can have more than one button.

更详细或更复杂的消息框可以显示图标和/或可以有多个按钮。

![](img/8d750926e7c1e0d6ded8725292a4384d_57_1.png)

Figure 35: An Elaborate Message Box

图 35：复杂的消息框

### 2.3.2 创建消息框

To create a message box, the Win32 library provides a global function called MessageBox. Its syntax is:

要创建消息框，Win32 库提供了一个名为 MessageBox 的全局函数。其语法是：

```
int MessageBox(HWND hWnd, LPCTSTR lpText, LPCTSTR lpCaption, UINT uType);
```

If you want to use this version from Win32, because it is defined outside of MFC, you should start it with the scope access operator "::" as follows:

如果要使用 Win32 的这个版本，因为它定义在 MFC 之外，你应该使用作用域访问运算符 "::" 来调用它，如下所示：

```
::MessageBox(...);
```

As we will see shortly, the Win32's MessageBox() function requires a handle (not necessarily difficult to provide but still...), to make the creation of a message a little easier, the CWnd class provides its own version of the MessageBox() function. Its syntax is:

正如我们稍后将看到的，Win32 的 MessageBox() 函数需要一个句柄（不一定难以提供，但仍然……），为了使消息的创建稍微容易一些，CWnd 类提供了其自身版本的 MessageBox() 函数。其语法是：

```
int MessageBox(LPCTSTR lpszText, LPCTSTR lpszCaption = NULL, UINT nType = MB_OK);
```

To still make it easier, Visual C++ (actually a concept called the Framework) provides a function called AfxMessageBox also used to create a message box. Although this function also is global, its scope is limited to MFC applications (this means that you can use the Win32's global MessageBox() function with any compiler used on the Microsoft Windows operating systems but you cannot use the MFC's global AfxMessageBox() function with any compiler other Visual C++). The syntaxes of the AfxMessageBox() function are:

为了进一步简化，Visual C++（实际上是一个称为框架的概念）提供了一个名为 AfxMessageBox 的函数，也用于创建消息框。虽然这个函数也是全局的，但其范围仅限于 MFC 应用程序（这意味着你可以在 Microsoft Windows 操作系统上使用任何编译器配合 Win32 的全局 MessageBox() 函数，但不能使用除 Visual C++ 以外的任何编译器配合 MFC 的全局 AfxMessageBox() 函数）。AfxMessageBox() 函数的语法如下：

```
int AfxMessageBox(LPCTSTR lpszText, UINT nType = MB_OK, UINT nIDHelp = 0); int AFXAPI AfxMessageBox(UINT nIDPrompt, UINT nType = MB_OK, UINT nIDHelp = (UINT) -1);
```

Based on the above functions, a message box can be illustrated as follows:

基于上述函数，消息框可以如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_58_0.png)

Figure 36: Components of a Message Box

图 36：消息框的组件

### 2.3.3 消息框实现

As seen above, you have the choice among three functions to create a message. There is no valid reason that makes one of them better than the other. They do exactly the same thing. The choice will be based on your experience and factors beyond our understanding.

如上所述，你有三个函数可供选择来创建消息。没有有效的理由使其中一个优于另一个。它们做的事情完全相同。选择将基于你的经验和我们无法理解的因素。

If you decide to use the Win32's MessageBox() function, you must specify the handle to the application that created the message box. As we will learn eventually when we study controls, you can get a handle to a (CWnd-derived) control with a call to m_hWnd. For example, if a button on a dialog box initiates the message box, you can start this function as follows:

如果你决定使用 Win32 的 MessageBox() 函数，你必须指定创建消息框的应用程序的句柄。正如我们在学习控件时最终会学到的，你可以通过调用 m_hWnd 来获取（CWnd 派生的）控件的句柄。例如，如果对话框上的按钮启动消息框，你可以如下启动此函数：

```
::MessageBox(m_hWnd ...);
```

We also saw that you can get a pointer to the main window by calling the MFC's global AfxGetMainWnd() function. This function only points you to the application. To get a handle to the application, you can call the same m_hWnd member variable. In this case, the message box can be started with:

我们还看到，你可以通过调用 MFC 的全局 AfxGetMainWnd() 函数来获取主窗口的指针。此函数仅将你指向应用程序。要获取应用程序的句柄，你可以调用相同的 m_hWnd 成员变量。在这种情况下，消息框可以这样启动：

```
::MessageBox(AfxGetMainWnd()->m_hWnd ...);
```

If you are creating a message box but do not want a particular window to own it, pass this hWnd argument as NULL.

如果你正在创建消息框但不希望特定窗口拥有它，请将此 hWnd 参数传递为 NULL。

### 实践学习：使用消息框

- 1. Create a new Win32 Project name it MsgBox
- 1. 创建一个新的 Win32 项目，将其命名为 MsgBox
- 2. Create it as a Windows Application Empty Project
- 2. 将其创建为 Windows 应用程序空项目
- 3. Specify that you want to Use MFC in a Shared DLL
- 3. 指定你希望在共享 DLL 中使用 MFC
- 4. Create a C++ file and name it Exercise
- 4. 创建一个 C++ 文件并将其命名为 Exercise
- 5. In the empty file, initialize the application as follows:
- 5. 在空文件中，按如下方式初始化应用程序：
-     #include <afxwin.h>
-     class CExerciseApp : public CWinApp
-     {
-     public:
-         BOOL InitInstance();
-     };
-     CExerciseApp theApp;
-     BOOL CExerciseApp::InitInstance()
-     {
-         return TRUE;
-     }
- 6. Save All
- 6. 保存全部

### 2.3.4 消息框的消息

For all these functions, the Text argument a null-terminated string. It specifies the text that would be displayed to the user. This argument is required for all these functions. Here is an example that use the CWnd::MessageBox() function:

对于所有这些函数，Text 参数是一个以 null 结尾的字符串。它指定将显示给用户的文本。此参数对所有这些函数都是必需的。以下是使用 CWnd::MessageBox() 函数的示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    MessageBox("The name you entered is not in our records");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_60_0.png)

Figure 37: A Simple Message Box with MessageBox()

图 37：使用 MessageBox() 的简单消息框

If you want to display the message on various lines, you can separate sections with the new line character '\n'. Here is an example:

如果你想在多行上显示消息，可以使用换行符 '\n' 分隔各部分。以下是示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    MessageBox("If you think there is a mistake,\nplease contact HR");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_60_1.png)

Figure 38: A Message's Box on Various Lines

图 38：多行消息框

If the message you are creating is too long to fit on one line, you can separate lines by ending each with a double-quote and starting the next line with a new double-quote. As long as you have not closed the function, the string would be considered as one entity. You can also use string editing and formatting techniques to create a more elaborate message. This means that you can use functions of the C string library to create your message.

如果你创建的消息太长无法在一行中显示，你可以通过以双引号结束每一行并以新双引号开始下一行来分隔行。只要你没有关闭函数，该字符串就会被视为一个整体。你还可以使用字符串编辑和格式化技术来创建更复杂的消息。这意味着你可以使用 C 字符串库的函数来创建消息。

### 实践学习：显示消息

- 1. To prepare a message for the user, in the InitInstance() member function, call the AfxMessageBox() function as follows:
- 1. 要为用户准备消息，请在 InitInstance() 成员函数中按如下方式调用 AfxMessageBox() 函数：

```
#include <afxwin.h>

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};

CExerciseApp theApp;

BOOL CExerciseApp::InitInstance()
{
    CWnd *Msg = new CWnd;
    Msg->MessageBox("The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n" "You can also send an email to humanres@functionx.com");
return TRUE;
}
```

- 2. Test the application
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_61_0.png)

Figure 39: Creating a Multiline Message Box

图 39：创建多行消息框

- 3. Click OK to close the message box and return to MSVC.
- 3. 单击 OK 关闭消息框并返回到 MSVC。

### 2.3.5 消息的标题

The caption of the message box is the text that displays on its title bar. If you create a message box using the **CWnd::MessageBox()** method or the **AfxMessageBox()** function, which allow you to specify only one argument, namely the text to display to the user, which is the value of the _Text_ argument, the title bar of the message box would display the name of the application that "owns" the message box. If you want to display a more meaningful title, specify the second argument.

消息框的标题是显示在其标题栏上的文本。如果使用 **CWnd::MessageBox()** 方法或 **AfxMessageBox()** 函数创建消息框，这些方法/函数允许你仅指定一个参数，即要显示给用户的文本（也就是 _Text_ 参数的值），则消息框的标题栏将显示“拥有”该消息框的应用程序的名称。如果你想显示更有意义的标题，请指定第二个参数。

The _Caption_ argument is a null-terminated string that would display on the title bar of the message box. Here is an example:

_Caption_ 参数是一个以 null 结尾的字符串，将显示在消息框的标题栏上。以下是示例：

```
void CDialog1Dlg::OnBtnClickedBtnMsg1()
{
    // TODO: Add your control notification handler code here
    MessageBox("Due to an unknown internal error, this application will now close.",
               "Regular Warning");
}
```

Although the _Caption_ argument is optional for the **CWnd::MessageBox()** method and the **AfxMessageBox()** function, it is required for the Win32's **MessageBox()** function. Because it is in fact a pointer, you can pass it as **NULL**. In this case, the title bar of the message box would display Error. This caption may not be friendly on most application and could appear frightening to the user. Therefore, unless you are in a hurry, you should strive to provide a friendly and more appropriate title.

虽然 _Caption_ 参数对于 **CWnd::MessageBox()** 方法和 **AfxMessageBox()** 函数是可选的，但对于 Win32 的 **MessageBox()** 函数是必需的。因为它实际上是一个指针，你可以将其传递为 **NULL**。在这种情况下，消息框的标题栏将显示 Error。这个标题在大多数应用程序中可能不够友好，并且可能会让用户感到害怕。因此，除非你很匆忙，否则你应该努力提供一个友好且更合适的标题。

### 实践学习：显示消息的标题

- 1. To display a caption for the message box, change the MessageBox() call as follows:
- 1. 要为消息框显示标题，请按如下方式更改 MessageBox() 调用：

```
BOOL CExerciseApp::InitInstance()
{
    CWnd *Msg = new CWnd;
    Msg->MessageBox("The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n"
                    "You can also send an email to humanres@functionx.com",
)
```





"Failed Logon Attempt");
return TRUE;
}

- 2. 测试应用程序并返回到 MSVC

## 2.3.6 消息框选项

uType 参数用于为消息框提供一些附加选项。首先，它用于显示一个或几个按钮。按钮取决于为该参数指定的值。如果未指定此参数，消息框仅显示 OK。否则，您可以显示带有所选按钮组合的消息框。

要显示一个或多个按钮，uType 参数使用一个控制要显示哪个按钮的常量值。值及其对应的按钮可指定如下：

| 常量 | 按钮 |
| :--- | :--- |
| MB_OK | OK |
| MB_OKCANCEL | OK Cancel |
| MB_ABORTRETRYIGNORE | Abort Retry Ignore |
| MB_YESNOCANCEL | Yes No Cancel |
| MB_YESNO | Yes No |
| MB_RETRYCANCEL | Retry Cancel |
| MB_HELP | Help |

这是一个示例：

```
BOOL Whatever()
{
    MessageBox("Due to an unknown internal error, this application will now close.\n"
    "Do you want to save the file before closing?",
    "Application Warning",
    MB_YESNO);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_62_0.png)

### 图 40：带有各种按钮的消息框

除了按钮之外，消息框还可以显示伴随消息的图标。每个图标通过指定一个常量整数来显示。值及其对应的图标如下：

| 值 | 图标 | 适用情况 |
| :--- | :--- | :--- |
| MB_ICONEXCLAMATION MB_ICONWARNING | ! | 警告用户对应用程序执行的操作 |
| MB_ICONINFORMATION MB_ICONASTERISK | i | 告知用户非关键情况 |
| MB_ICONQUESTION | ? | 询问一个需要回答 Yes 或 No，或 Yes、No 或 Cancel 的问题 |
| MB_ICONSTOP MB_ICONERROR MB_ICONHAND | X | 发生了关键情况或错误。在告知用户操作被终止或拒绝时，此图标合适 |

图标与按钮常量配合使用。要组合这两个标志，请使用按位 OR 运算符 "|"。这是一个示例：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    MessageBox("Due to an unknown internal error, this application will now close.\n"
    "Do you want to save the file before closing?",
    "Regular Warning",
    MB_YESNO | MB_ICONWARNING);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_63_0.png)

### 图 41：带有图标的消息框

当消息框配置为显示多个按钮时，操作系统会设置为决定哪个按钮是默认按钮。默认按钮带有粗边框，以将其与其他按钮区分开。如果用户按下 Enter，消息框的行为将好像用户单击了默认按钮一样。幸运的是，如果消息框有多个按钮，您可以决定哪个按钮是默认按钮。

要指定默认按钮，请将以下常量之一添加到 uType 组合中：

| 值 | 如果消息框有多个按钮，默认按钮将是 |
|---|---|
| MB_DEFBUTTON1 | 第一个按钮 |
| MB_DEFBUTTON2 | 第二个按钮 |
| MB_DEFBUTTON3 | 第三个按钮 |
| MB_DEFBUTTON4 | 第四个按钮 |

要指定默认按钮，请使用按位 OR 运算符 "|" 将所需默认按钮的常量整数与按钮的常量和图标组合。

### 实践学习：使用消息框

- 1. 要在消息框上显示按钮组合，请按如下更改 `InitInstance()` 成员函数：

```
BOOL CExerciseApp::InitInstance()
{
    ::MessageBox(NULL,
    "The username you entered is not in our records.\n"
    "Do you wish to contact Human Resources?",
    "Failed Logon Attempt",
    MB_YESNO);

    return TRUE;
}
```

- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_64_0.png)

### 图 42：创建消息框

- 3. 关闭它并返回到 MSVC

- 4. 要显示带有图标的消息框，请按如下更改 `InitInstance()`：

```
BOOL CExerciseApp::InitInstance()
{
    CWnd *Msg = new CWnd;

    Msg->MessageBox("The credentials you entered are not in our records.\n"
    "What do you want to do? Click:\n"
    "\"Yes|to contact Human Resources.\n"
    "\"No|to close the application\n"
    "\"Cancel|to try again.\n",
    "Failed Logon Attempt",
    MB_YESNOCANCEL | MB_ICONQUESTION);

    return TRUE;
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_65_0.png)

### 图 43：创建复杂的消息框

- 6. 关闭它并返回到 MSVC

## 2.3.7 消息的返回值

使用消息框后，用户必须通过单击其上的按钮来关闭它。单击 OK 通常表示用户已确认消息。单击 Cancel 通常表示用户正在改变对先前执行的操作的主意。单击 Yes 而不是 No 通常表示用户同意正在发生的事情。

实际上，消息框仅显示一条消息和一个或几个按钮。用于创建消息框的函数返回一个自然数，您可以自行使用。返回值本身是一个注册的常量整数，可以是以下值之一：

| 显示的按钮 | 如果用户单击 | 返回值为 |
|---|---|---|
| OK | OK | IDOK |
| OK Cancel | OK | IDOK |
| OK Cancel | Cancel | IDCANCEL |
| Abort Retry Ignore | Abort | IDABORT |
| Abort Retry Ignore | Retry | IDRETRY |
| Abort Retry Ignore | Ignore | IDIGNORE |
| Yes No Cancel | Yes | IDYES |
| Yes No Cancel | No | IDNO |
| Yes No Cancel | Cancel | IDCANCEL |
| Yes No | Yes | IDYES |
| Yes No | No | IDNO |
| Retry Cancel | Retry | IDRETRY |
| Retry Cancel | Cancel | IDCANCEL |

这是一个示例：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    int Answer;

    Answer = MessageBox("Due to an unknown internal error, "
        "this application will now close.\n"
        "Do you want to save the file before closing?",
        "Regular Warning",
        MB_YESNO | MB_ICONWARNING | MB_DEFBUTTON2);

    if (Answer == IDNO)
        return;
}
```

## 第 3 章：Windows 资源

- 资源简介
- 图标
- 菜单基础
- 工具栏
- 加速键
- 版本信息
- 光标
- 字符串表

### 3.1 资源简介

#### 3.1.1 简介

资源是一个文本文件，允许编译器管理诸如图片、声音、鼠标光标、对话框等对象。Microsoft Visual C++ 在用于编程的同一环境中提供了必要的工具，从而使创建资源文件变得特别容易，这意味着您通常不需要使用外部应用程序来创建或配置资源文件。

虽然应用程序可以使用各种相互独立的资源，但这些资源被分组到一个具有 .rc 扩展名的文本文件中。您可以手动创建此文件并填写所有必要部分，但让 Visual C++ 为您创建它更有利。为此，在设计时一次添加或创建一个资源。保存资源后，它会自动添加到 .rc 文件中。为了使程序的其他文件能够识别您的资源，您还必须创建一个通常称为 resource.h 的头文件。此头文件必须提供一个标识每个资源的常量整数，并使其可供任何需要的部分使用。这也意味着您的大部分（如果不是全部）资源都将由标识符表示。

由于资源是不同的实体，它们是一次创建一个的。它们也可以从现有文件导入。大多数资源是通过从“添加资源”对话框中选择所需资源来创建的：

![](img/8d750926e7c1e0d6ded8725292a4384d_69_0.png)

### 图 44：添加资源 - 图标

“添加资源”对话框提供了一个广泛的资源列表，以满足几乎任何需求。不过，如果您看不到所需的资源并且知道可以使用它，可以在执行程序之前手动将其添加到 .rc 文件中。





### 3.1.2 转换资源标识符

标识符是一个常量整数，其名称通常以 ID 开头。虽然在 Win32 编程中你通常可以使用资源的名称作为字符串，但在 MFC 应用程序中，资源通常通过其标识符来引用。为了使标识符名称（被视为字符串）能被 MFC（或 Win32）函数识别，你使用一个名为 MAKEINTRESOURCE 的宏。其语法是：

```
LPTSTR MAKEINTRESOURCE(WORD Identifier);
```

该宏获取资源的标识符并返回一个字符串，该字符串提供给调用它的函数。

严格来说，创建资源文件后，必须将其编译为扩展名为 .res 的新文件。幸运的是，Visual C++ 会自动编译该文件并将其链接到应用程序。

### 实践学习：创建应用程序

- 1. 启动 Microsoft Visual Studio 或 Microsoft Visual C++
- 2. 创建名为 Resources 的新 Win32 项目

![](img/8d750926e7c1e0d6ded8725292a4384d_70_0.png)

- 3. 单击“确定”，并将 Windows 应用程序指定为空项目

![](img/8d750926e7c1e0d6ded8725292a4384d_71_0.png)

- 4. 单击“完成”
- 5. 在“解决方案资源管理器”、“资源视图”或“类视图”中，右键单击 Resources 节点并单击“属性”

![](img/8d750926e7c1e0d6ded8725292a4384d_71_1.png)

- 6. 指定要为应用程序将 MFC 用作共享 DLL，并单击“确定”
- 7. 添加一个新项作为 C++ 文件并将其命名为 Exercise
- 8. 将其内容更改为以下内容：

```
#include <afxwin.h>

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

BOOL CResApp::InitInstance()
{
    return TRUE;
}
```

### 3.2 图标

### 3.2.1 图标概述

图标是窗口上使用的小图片。它主要用于两种场景。在窗口的边框上，它显示在标题栏窗口名称的左侧。在 Windows 资源管理器、桌面、我的电脑或控制面板窗口中，图标用于表示应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_72_0.png)

在窗口上，图标是 16x16 像素大小的图片，以适应标题栏的标准高度。在 Windows 资源管理器或我的电脑等窗口显示中，应用程序可以表示为磁贴或列表。每种显示使用不同大小的图标。因此，图标以两种大小创建，共享相同的名称，但操作系统可以管理该概念。这意味着你有时会为一个图标创建两种设计，一个是 16x16 像素，另一个是 32x32 像素。

图标是由两类颜色组成的图形对象。一类代表设计的艺术性。另一类是用作背景的颜色，以便如果图标放置在另一张图片上方，背景色将被用作透明色，以显示不严格属于图标的部分。实际上，Microsoft Windows 强制规定图标上用作背景的颜色。你会发现图标是什么。

### 3.2.2 图标设计

到目前为止，我们未为窗口指定图标。因此，Visual C++ 为标题栏使用了默认图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_73_0.png)

此图标为 16x16 像素。如果要在标题栏上显示自定义图标，可以将自己的 16x16 像素图标设计为资源。

如果要让应用程序在 Windows 资源管理器或我的电脑的缩略图或磁贴视图中显示大图标，请设计一个 32x32 像素尺寸的图标，并使用与 16x16 像素图标相同的名称。

要创建图标或添加新图标，可以在“解决方案资源管理器”中右键单击项目名，将鼠标移至“添加”并单击“添加资源”。这将显示“添加资源”对话框，你可以在其中双击“图标”。

![](img/8d750926e7c1e0d6ded8725292a4384d_73_1.png)

要设计图标，你使用一组允许绘制线条、曲线、点等的工具。这些工具可从“图形”工具栏获得。每个工具由其工具提示文本调用。要了解工具的名称，请将鼠标悬停在其上几秒钟。

| Tool | Name | Description |
| :--- | :--- | :--- |
| | 矩形选择 | 用作矩形区域选择的轮廓 |
| | 不规则选择 | 用于绘制自由手绘选择，但从起始选择到结束会绘制一个矩形 |
| | 选择颜色 | 用于选择颜色 |
| | 擦除 | 用于擦除区域上的颜色 |
| | 填充 | 用颜色填充一个区域，仅填充相同颜色的相同像素 |
| | 放大 | 放大图片的一个区域 |
| | 铅笔 | 绘制线条 |
| | 画笔 | 用于绘制预定义的线条、小方块或大线条 |
| | 喷枪 | 将颜色分配给图片上的随机像素 |
| | 线条 | 用于绘制一条线 |
| | 曲线 | 在多步过程中绘制一条曲线 |
| | 文本 | 允许绘制文本 |
| | 矩形 | 用于绘制矩形形状，仅指定边框颜色 |
| | 描边矩形 | 绘制一个矩形，边框（笔）使用一种颜色，内部（刷子）使用另一种颜色 |
| | 填充矩形 | 用于绘制一个矩形并用内部颜色填充，同时忽略边框颜色 |
| | 圆角矩形 | 用于绘制圆角矩形形状，仅指定边框颜色 |
| | 描边圆角矩形 | 绘制一个圆角矩形，边框（笔）使用一种颜色，内部（刷子）使用另一种颜色 |
| | 填充圆角矩形 | 用于绘制一个圆角矩形并用内部颜色填充，同时忽略边框颜色 |
| | 椭圆 | 用于绘制椭圆或圆形 |
| | 描边椭圆 | 绘制一个椭圆或圆形，边框（笔）使用一种颜色，内部（刷子）使用另一种颜色 |
| | 填充椭圆 | 用于绘制一个椭圆或圆形并用内部颜色填充，同时忽略边框颜色 |

要使用特定工具，请单击它以选中。然后单击图标。

![](img/8d750926e7c1e0d6ded8725292a4384d_74_0.png)

要设计图标，可以从“颜色”工具栏中选择颜色。因为图标使用背景颜色，默认设置为绿色。默认图标由一个小显示器图标表示。

要使用颜色，首先在“图形”工具栏上选择一个工具，然后单击所需颜色并绘制。

创建图标后，可以将其用于应用程序。有两种解决方案可供使用。MSVC 使用的默认图标称为 AFX_IDI_STD_FRAME。因此，设计图标后，可以简单地将其名称设置为此默认值。

### 实践学习：创建图标

- 1. 要创建图标，在主菜单上单击“项目” -> “插入资源...”
- 2. 在“添加资源”对话框中，单击“图标”
- 3. 单击“新建”
- 4. 在“资源视图”中，右键单击 IDI_ICON1 并单击“属性”。
- 5. 在“属性”窗口中，单击 ID 组合框的箭头并选择 AFX_IDI_STD_FRAME

![](img/8d750926e7c1e0d6ded8725292a4384d_74_1.png)

图 45：添加资源 - 图标

![](img/8d750926e7c1e0d6ded8725292a4384d_75_0.png)

- 6. 在“属性”窗口中，单击“文件名”。键入 diamond 并按 Enter
- 7. 在“图像编辑器”工具栏上，单击“线条工具”按钮
- 8. 在“颜色”窗口中，单击蓝色（第 7 列，第 2 行）
- 9. 在空白绘图区域，从左上角向右数 15 个像素。在第 16 个方框中，单击并向右下方以 45° 角拖动 7 个方框。释放鼠标
- 10. 单击同一个顶部蓝色方框，并向左下方以 45° 角拖动 7 个方框：

![](img/8d750926e7c1e0d6ded8725292a4384d_75_1.png)

- 11. 在第一个下方绘制一个菱形，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_76_0.png)

- 12. 在“颜色”窗口中，单击红色（第 3 列，第 2 行）。
- 13. 绘制与上述对话框相反的图形，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_76_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_76_2.png)

- 14. 使用蓝色和红色，设计其他菱形，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_76_3.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_76_4.png)

- 15. 在“颜色”窗口中，单击白色按钮
- 16. 使用线条工具，绘制四个边框，如下所示：



![](img/8d750926e7c1e0d6ded8725292a4384d_77_0.png)

- 17. 继续使用线条工具和白色，按如下绘制新的白色线条：

![](img/8d750926e7c1e0d6ded8725292a4384d_77_1.png)

- 18. 在图像编辑器工具栏上，单击填充工具按钮。

- 19. 使用白色、红色和蓝色，按如下填充图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_77_2.png)

- 20. 要创建较小的等效图标，在主菜单上，单击 图像 -> 新建图像类型...

- 21. 确保已选中 16x16, 16 Colors，然后单击确定。

- 22. 使用上述相同方法，按如下设计图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_78_0.png)

- 23. 要保存图标，请单击显示图标的窗口的系统关闭按钮 [X]

- 24. 按如下修改 Exercise.cpp 文件：

```cpp
#include <afxwin.h>
#include "ResourceDlg.h"

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        Create(NULL, "Resources Fundamentals");
    }
};

BOOL CResApp::InitInstance()
{
    m_pMainWnd = new CResFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CResApp theApp;
```

- 25. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_78_1.png)

- 26. 关闭窗口并返回到 MSVC

- 27. 创建另一个标识为 IDI_APP_ICO 的图标，并按如下设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_79_0.png)

- 28. 保存全部

### 3.3 菜单基础

### 3.3.1 概述

菜单是用户可以在应用程序上执行的操作列表。列表中的每个项主要是一行上的一个单词或一组单词。不同的菜单项出于不同原因而使用。例如，某些菜单项仅显示一个单词或一组单词。其他一些项显示一个复选标记。这表示该项切换对象的可用性或消失。

当菜单项仅用于导向子菜单时，这样的菜单项称为弹出菜单。弹出菜单有两种类型。如果菜单显示在窗口顶部（即标题栏下方的菜单类型），则顶部的单词（代表菜单类别）是弹出菜单。如果菜单项右侧带有一个箭头（例如“添加项目 >”），这意味着该菜单项有子菜单，那么这样的菜单项也是弹出菜单。弹出菜单仅用于表示子菜单。单击它们不会产生固有操作，除非放置在顶部时，这些菜单项允许打开子菜单。

要创建属于一组的菜单，菜单项之间用一条称为分隔符的水平线分隔。在 MSVC 6 和 MSVC 7 中，分隔符的创建方式不同。

大多数应用程序中有两种主要类型的菜单：主菜单和弹出菜单。

### 3.3.2 主菜单

当菜单承载了用户可以在应用程序上执行的大部分或全部操作时，它被视为主菜单。此类菜单位于其使用所在主窗口的顶部区域。主菜单分为项目类别，每个类别由一个单词表示。以下是一个示例：

文件 编辑 视图 收藏夹 工具 帮助

在 Visual Studio IDE 中，菜单类别包括文件、编辑、视图、项目等。要使用菜单，用户首先单击顶部显示的单词之一。单击后，菜单会展开并显示属于该类别的项目列表。以下是一个示例，其中单击了 WordPerfect 的“视图”菜单并将其展开：

![](img/8d750926e7c1e0d6ded8725292a4384d_80_0.png)

菜单的组织没有严格规则，只有建议。例如，与文件处理相关的操作（如创建新文件、打开现有文件、保存文件、打印打开的文件或关闭文件）通常位于名为“文件”的类别下。同样，与查看事物相关的操作可以列在“视图”菜单下。

### 3.3.3 主菜单设计

创建主菜单有两种方法。你可以使用 Win32 方法，即创建或打开 .rc 文件并按如下创建一个部分：

```
IDR MAINFRAME MENU
BEGIN
    POPUP "&File"
    BEGIN
        MENUITEM "&New",			 IDM_FILENEW
        MENUITEM "&Open",		 IDM_FILEOPEN
        MENUITEM SEPARATOR
        MENUITEM "E&xit",		 IDM_FILEEXIT
    END
    POPUP "&Help"
    BEGIN
        MENUITEM "&About",		 IDM_HELPABOUT
    END
END
```

如果手动创建文件，还必须记得创建或编辑 resource.h 文件，以便为每个菜单指定标识符。另一种方法（我们将采用的方法）是在 Visual Studio 中“可视化”地创建菜单。这样做时，IDE 会在添加和删除项时自动更新 resource.h。

要创建菜单，首先添加类型为 Menu 的资源。要创建显示在主菜单顶部的弹出菜单，请单击顶部项，并在“属性”窗口的“标题”字段中键入所需字符串。此类弹出菜单项不会使用特定标识符。

要创建菜单项，请单击弹出菜单下方的行，提供标识符和标题。弹出菜单的箭头现成可用，你可以使用或忽略它。

## 实践学习：创建主菜单

- 1. 在主菜单上，单击 项目 -> 添加资源...

- 2. 在“添加资源”对话框中，双击“菜单”

- 3. 在资源视图中，单击 IDR_MENU1 将其选中，并将其标识符更改为 IDR_MENU_RES

- 4. 在主窗口中，单击顶部框（在 MSVC .Net 中，它显示“键入此处”），键入 Family 并按 Enter

- 5. 单击 Family 下方的项。键入 Father 并按 Enter

- 6. 键入 Mother 并按 Enter

![](img/8d750926e7c1e0d6ded8725292a4384d_81_0.png)

- 7. 要添加分隔符，请单击 mother 下方的项，键入 - 并按 Enter

- 8. 按如下完成菜单（记得添加下方分隔符）：

![](img/8d750926e7c1e0d6ded8725292a4384d_81_1.png)

- 9. 要移动 Grand-Child 项并将其定位到下方分隔符下，请单击并按住 Grand-Child 上的鼠标，然后向下拖动，直到选择处于所需位置：

![](img/8d750926e7c1e0d6ded8725292a4384d_82_0.png)

- 10. 释放鼠标。

- 11. 要创建另一个主菜单项，请单击 Family 右侧的框，键入 Category 并按 Enter

- 12. 单击 Category 下方的项，键入 Parent 并按 Enter。

- 13. 键入 Child 并按 Enter

- 14. 要移动 Category 菜单并将其定位到 Family 的左侧，请单击并向左拖动 Category

![](img/8d750926e7c1e0d6ded8725292a4384d_82_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_82_2.png)

- 15. 当它定位到 Family 左侧时，释放鼠标。注意弹出菜单及其子菜单已移动。

- 16. 要创建新主菜单项，请单击 Family 右侧的框，键入 Job Functions 并按 Enter

- 17. 单击 Job Functions 下方的框，键入 Level

- 18. 在 Level 仍被选中的情况下，单击 Level 右侧的框

- 19. 键入 Executive 并按 Enter

- 20. 按如下完成弹出菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_83_0.png)

### 图 46：简单菜单

- 21. 要使用新菜单，请打开 Exercise.cpp 文件并按如下更改 CFrameWnd::Create() 方法：

```cpp
#include <afxwin.h>
#include "resource.h"

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        Create(NULL, "Resources Fundamentals",
            WS_OVERLAPPEDWINDOW, CRect(200, 120, 640, 400),
            NULL,
            MAKEINTRESOURCE(IDR_MENU_RES));
    }
};

BOOL CResApp::InitInstance()
{
    m_pMainWnd = new CResFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CResApp theApp;
```

- 22. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_84_0.png)

- 23. 关闭窗口并返回到 MSVC

### 3.4 工具栏

### 3.4.1 概述

工具栏是一种 Windows 控件，允许用户通过单击按钮而不是使用菜单来在窗体上执行某些操作。工具栏提供一组方便的按钮，通过将最易访问的操作作为按钮来简化用户的工作，这样，用户无需执行多个步骤来访问菜单，工具栏上的按钮就可以将此类常见操作更贴近用户。

工具栏通常显示在主菜单下方。它们可以配备按钮，但有时其按钮或某些按钮带有标题。工具栏还可以配备其他类型的控件

### 3.4.2 创建工具栏

要创建工具栏，请从“添加资源”对话框中单击“工具栏”，然后单击“新建”。

工具栏只是一个容器，本身不提供太多功能。要使工具栏高效，你应该为其配备必要的控件。

工具栏上最常用的控件是按钮。添加新工具栏后，它配备了一个灰色按钮。你可以随意开始设计该按钮。一旦开始设计按钮，就会添加一个新按钮。你可以继续设计按钮，直到获得所需数量的按钮。如果设计了按钮但不再需要它，要删除它，请将其从工具栏拖开。两个按钮之间的空间称为分隔符。要在两个按钮之间插入分隔符，请将其中一个稍微拖开。

### 3.5 加速键





#### 3.5.1 访问键

访问键是一个字母，允许用户使用键盘而不是鼠标来更快地执行菜单操作。这通常更快，因为用户不需要将鼠标定位到任何位置，从而减少了执行操作所需的时间。

最基本的访问键允许用户使用按键访问菜单的每个项目。为此，用户必须首先将焦点给予菜单。这是通过按 F10 功能键或 Alt 完成的。一旦菜单获得焦点，你可以提供一个唯一的字母，用户可以按该字母来激活菜单。每个主弹出菜单必须有一个作为访问键的唯一字母。该字母会被下划线标出，以表明它是该特定菜单的访问键。

作为建议，在创建访问键时，使用菜单项的首字母，例如文件、编辑或视图。如果你有另一个以已用字母开头的菜单项，例如文件之后的格式，请使用下一个未使用的字母。这可能会得到文件、编辑、视图、格式、插入、效率。只有同一类别下的项目才应遵循此规则。弹出菜单下的菜单项使用与另一类别独立的访问键。这意味着，在文件下，你可以使用一个以字母 E 作为访问键的子菜单，即使顶部的编辑正在使用它。

要使用访问键，用户按 F10 或 Alt，然后按下带下划线的字母，这将打开菜单类别。然后用户可以单击显示列表中所需的带下划线的字母。

要创建访问键，请在菜单项左侧输入英文和号“&”。

### 实践学习：创建访问键

- 1. 在资源视图中，双击菜单的标识符以显示菜单。
- 2. 右键单击 Category，然后单击 Properties
- 3. 在“标题”框中，单击 Category 左侧，输入 & 并按 Enter
- 4. 使用以下标题完成菜单：

| &类别 | &家庭 | &职位功能 |
|---|---|---|
| &父级 | &父亲 | &级别 |
| &子级 | &母亲 | &高管 |
| | &儿子 | &资深 |
| | &女儿 | &初级 |
| | &孙辈 | &助手 |

- 5. 测试应用程序并返回到 MSVC

#### 3.5.2 快捷键

快捷键是用户按下的一个键或一组键，用于执行原本需要在菜单项上完成的操作。大多数快捷键由同时按下的 Ctrl 键和一个字母键组成。示例包括 Ctrl + N、Ctrl + O 或 Ctrl + D。某些应用程序，例如 Adobe Photoshop 或 Macromedia Flash，仅使用一个键组成的快捷键。

要创建快捷键，请在构成菜单标题的字符串右侧输入 \t，后跟所需的组合。

### 实践学习：创建快捷键

- 1. 在资源视图中，单击 Category，右键单击 Parent，然后单击 Properties
- 2. 在“标题”框中，单击 Parent 右侧，输入 \tCtrl+R
- 3. 同样，将 Child 的快捷键设置为 Ctrl+D

![](img/8d750926e7c1e0d6ded8725292a4384d_86_0.png)

- 4. 测试应用程序并返回到 MSVC

#### 3.5.3 加速器表

加速器表是一个项目列表，表中的每个项目都结合了一个标识符、一个（快捷）键以及一个指定加速键类型的常数。每个项目都是 ACCEL 类的一个变量，其语法如下：

```
typedef struct tagACCEL {
    BYTE fVirt;
    WORD key;
    WORD cmd;
} ACCEL, *LPACCEL;
```

使用一个或多个 ACCEL 类型的变量，你可以创建所需数量的项目。然后声明一个 HACCEL 变量。HACCEL 是 ACCEL 的句柄，用于将加速器表传递给程序。这样将允许编译器将加速器的项目转换为程序可使用的键。

与其他资源一样，加速器表可以在 .rc 文件中手动创建，但 MSVC 通过允许你“可视化”地创建表来简化此过程。

### 实践学习：创建加速器表

- 1. 在 Visual Studio 的主菜单上，单击“插入 -> 资源...”或“项目 -> 添加资源...”

- 2. 在“添加资源”对话框中，双击 Accelerator

- 3. 在“属性”窗口中，单击 ID 组合框的箭头并选择 ID_CATEGORY_PARENT

- 4. 单击“键”框并输入 R

- 5. 确保 Ctrl 复选框已选中或 Ctrl 字段设置为 True。同时，确保 Type 设置为 VIRTKEY

- 6. 同样，为 Child 菜单创建一个加速器项目：

| 标识符 | 修饰键 | 键 | 类型 |
|---|---|---|---|
| ID_CATEGORY_PARENT | Ctrl | R | VIRTKEY |
| ID_CATEGORY_CHILD | Ctrl | D | VIRTKEY |

- 7. 要使用加速器，请按以下方式更改程序：

```
class CResFrame : public CFrameWnd
{
public:
    HACCEL m_hAccel;

    CResFrame()
    {
        m_hAccel = ::LoadAccelerators(AfxGetInstanceHandle(),
        MAKEINTRESOURCE (IDR_ACCELTEST));

        Create(NULL, "Resources Fundamentals",
        WS_OVERLAPPEDWINDOW,
        CRect(200, 120, 640, 400), NULL,
        MAKEINTRESOURCE(IDR_TEST));
    }
};
```

- 8. 测试应用程序并返回到 MSVC

### 3.6 版本信息

### 3.6.1 概述

计算机程序的版本允许获取有关产品的一些信息，例如其官方名称、发行号、拥有其版权的个人或公司、当前发行的年份等。

### 3.6.2 版本信息编辑器

要创建构成版本信息的各个信息片段，可以使用版本信息编辑器。

### 实践学习：创建版本信息

- 1. 在 MSVC 的主菜单上，单击“项目 -> 添加资源”

- 2. 在“添加资源”对话框中，单击“版本”，然后单击“新建”。请注意，系统会为你生成一个完整的文件

- 3. 要更改第一个键，双击顶部的 1, 0, 0, 1 并将其编辑为显示 1, 3, 1, 1

- 4. 双击 PRODUCTVERSION 并输入 1, 2, 2, 3

- 5. 双击 Comments 并输入“此程序主要旨在作为 Windows 资源的入门”

- 6. 要添加新字符串，在窗口中右键单击并单击“新建版本信息块”

| 键 | 值 |
|---|---|
| FILEVERSION | 1, 3, 1, 1 |
| PRODUCTVERSION | 1, 2, 2, 3 |
| FILEFLAGSMASK | 0x17L |
| FILEFLAGS | 0x0L |
| FILEOS | VOS__WINDOWS32 |
| FILETYPE | VFT_APP |
| FILESUBTYPE | VFT2_UNKNOWN |
| 块标题 | |
| Comments | 语言中性 (00000409) |
| CompanyName | 此程序主要旨在作为 Windows 资源的入门 |
| FileDescription | FunctionX, Inc. |
| FileVersion | 资源应用程序 |
| InternalName | 1, 3, 1, 1 |
| LegalCopyright | 资源 |
| LegalTrademarks | 版权所有 (C) 2003 |
| OriginalFilename | Resource.exe |
| PrivateBuild | |
| ProductName | 资源应用程序 |
| ProductVersion | 1, 2, 2, 3 |
| SpecialBuild | |

图 47：版本表

- 7. 保存全部

### 3.7 光标

### 3.7.1 概述

光标是一张小图片，表示鼠标在 Windows 对象上的位置。由于 Windows 是图形操作系统，在安装时，它会创建一组标准或常用的光标。可以通过打开控制面板窗口并双击鼠标图标来查看这些光标。这将打开鼠标属性对话框，你可以在其中单击“指针”选项卡，查看 Windows 安装的标准光标列表：

![](img/8d750926e7c1e0d6ded8725292a4384d_89_0.png)

### 3.7.2 创建和使用光标

Microsoft Windows 为各种场景安装了大量光标。与所有其他资源一样，光标是由一个可传递给需要它的其他文件的常整数安装的。

本质上，光标仅使用两种颜色：黑色和白色。这是因为光标仅用作屏幕上鼠标指针存在或位置的指示器。基于此（限制），你应当发挥创造力。你可以给光标的最小内容是一个形状。这可以是正方形、矩形、圆形、椭圆、三角形或任何你选择的形状。你可以通过用该颜色涂抹来使光标完全黑色。如果你决定使光标完全白色，请确保绘制边框。

在黑色和白色之间，为你提供了两种灰度。实际上，这两种颜色用于为光标提供透明度，以便当鼠标经过文档的某个部分时可以看到背景。

设计光标后，应定义其热点。光标的热点是用于触及鼠标必须触及的特定点以执行鼠标上预期操作的点。热点必须是光标上的一个区域，即一个点，但可以位于该光标的任何位置。你应在光标最直观的部分指定热点。换句话说，用户应该能轻松识别它，因为它否则不可见。





如果你不想显示光标，可以使用 Win32 API ShowCursor() 函数。其语法是：

```
int ShowCursor(BOOL bShow);
```

要隐藏光标，请将参数指定为 FALSE。

## 实践学习：创建光标

- 1. 要创建新光标，在主菜单上，单击 Project -> Add Resource
- 2. 在“插入资源”或“添加资源”对话框中，单击 Cursor，然后单击 New
- 3. 在资源视图中，右键单击光标名称，然后单击 Properties
- 4. 将其 ID 更改为 IDC_APP_CURS，文件名更改为 appcurs.cur
- 5. 在工具箱中，单击 Line 工具并选择黑色
- 6. 按如下设计光标：

![](img/8d750926e7c1e0d6ded8725292a4384d_90_0.png)

- 7. 要定义热点，在编辑器工具栏上，单击 Set Hot Spot 按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_90_1.png)

单击正方形中间：

![](img/8d750926e7c1e0d6ded8725292a4384d_90_2.png)

- 8. 保存全部
- 9. 关闭光标属性窗口。

### 3.8 字符串表

### 3.8.1 描述

字符串表是应用程序中所有对象字符串的列表。当需要通用字符串时，它允许程序的任何部分引用该表。字符串表的优势在于，它可以作为一个中心位置，用于存储或检索应用程序中任何其他对象可能需要的字符串。这些字符串可以包括 Windows 控件的标题或说明文字，以及在函数或控件内部使用的格式化字符串。

### 3.8.2 创建和使用字符串表

安装 Microsoft Visual C++ 时，它还会安装大量可供应用程序使用的现成字符串。大多数情况下，你还需要创建其他或自己的字符串。要创建字符串表，在“添加资源”对话框中，单击 String Table，然后单击 New。表中的每个项目由三个部分组成：标识符、常量自然数和标题。

要添加新项目，可以在字符串表窗口中右键单击并单击 New String。也可以双击窗口中最后一行空白行。也可以按 Insert 键。无论哪种情况，都会显示 String Properties。

你可以键入新 ID，或从 ID 组合框中选择现有 ID。然后在 Caption 框中键入关联的字符串。这样一来，你就创建了一个字符串表：

![](img/8d750926e7c1e0d6ded8725292a4384d_91_0.png)

标识符 ID 是创建资源时使用的同一类型 ID。事实上，字符串表中使用的大多数 ID 都在资源之间共享，我们将在回顾 CFrameWnd::LoadFrame() 方法时了解这一点。

值列包含每个标识符的常量 LONG 整数。使用字符串表窗口时，无需指定此数字；Visual C++ 会自动且独立地创建和管理这些数字。如果你想创建字符串并指定自己的数字，在 MSVC 6 的主菜单上，可以单击 View -> Resource Symbols...

### 图 48：资源符号

在资源符号窗口中，要创建新字符串，单击 New... 按钮以显示新符号对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_92_1.png)

### 图 49：新符号

然后，你可以在 Name 编辑框中键入标识符，在 Value 编辑框中键入所需的数字。总体而言，你只应使用 101 到 127 之间的数字，并避免使用超过 57344 的数字。

要编辑字符串表窗口中的项目，双击所需行以显示带有所选项目的 String Properties 窗口。

### 3.9 创建窗口的其他技术

### 3.9.1 窗口注册和标准资源

迄今为止我们使用的 CFrameWnd::Create() 方法提供了一种快速创建窗口的机制。不幸的是，它无法识别自定义资源。实际上，此方法仅用于创建窗口，而不用于接收资源。正如我们在其语法中所见，其第一个参数 lpszClassName 用于获取已构建的窗口，即资源已指定的窗口。如果你不指定这些资源，即将 lpszClassName 参数传递为 NULL，编译器将为窗口使用内部默认值。这些默认值为：当用户移动或调整窗口大小时可重绘的窗口、窗口主区域的白色背景、箭头光标以及名为 IDI_APPLICATION 的 Windows 扁平图标。

要使用自己的资源，必须先创建然后注册它们。要注册资源，可以调用 AfxRegisterWndClass() 全局函数。其语法是：

```
LPCTSTR AFXAPI AfxRegisterWndClass(UINT nClassStyle,
    HCURSOR hCursor = 0,
    HBRUSH hbrBackground = 0,
    HICON hIcon = 0);
```

如你所见，此函数用于注册窗口样式、光标、背景颜色和图标。在注册窗口样式或样式和资源后，此函数返回一个（常量）字符串，该字符串可以作为 CFrameWnd::Create() 方法的第一个参数传递。

## 实践学习：使用标准资源

- 1. 要使用默认值调用 AfxRegisterWndClass() 函数，请按如下修改 Exercise.cpp 文件：

```
class CResFrame : public CFrameWnd
{
    public:
        CResFrame()
        {
            const char *RWC = AfxRegisterWndClass(NULL, NULL,
                                                (HBRUSH)::GetStockObject(WHITE_BRUSH),
                                                NULL);
            Create(RWC, "Resources Fundamentals", WS_OVERLAPPEDWINDOW,
                   CRect(200, 120, 640, 400), NULL);
        }
};
```

- 2. 测试应用程序
- 3. 查看窗口后，关闭它并返回到 MSVC
- 4. 要使用标准光标和标准图标，请按如下修改 Exercise.cpp 文件：

```
CResFrame()
{
    HCURSOR hCursor;
    HICON hIcon;

    hCursor = AfxGetApp()->LoadStandardCursor(IDC_SIZEALL);
    hIcon   = AfxGetApp()->LoadStandardIcon(IDI_EXCLAMATION);

    const char *RWC = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                            hCursor,
                                            (HBRUSH)GetStockObject(BLACK_BRUSH),
                                            hIcon);
    Create(RWC, "Resources Fundamentals", WS_OVERLAPPEDWINDOW,
           CRect(200, 120, 640, 400), NULL);
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_94_0.png)

- 6. 查看窗口后，关闭它并返回到 MSVC

### 3.9.2 窗口注册和自定义资源

如果标准光标和/或图标不够用，你可以创建自己的。要创建自己的光标，在“添加资源”对话框中显示并选择 Cursor。将显示一个起始但空白的光标。按喜好设计光标。

要使用自定义光标，可以检索其标识符并将其传递给 **CWinApp::LoadCursor()** 方法。其重载形式如下：

```
HCURSOR LoadCursor(LPCTSTR lpszResourceName) const;
HCURSOR LoadCursor(UINT nIDResource) const;
```

要使用自定义图标，可以将其标识符传递给 **CWinApp::LoadIcon()** 方法，其重载形式如下：

```
HICON LoadIcon(LPCTSTR lpszResourceName) const;
HICON LoadIcon(UINT nIDResource) const;
```

调用这些方法之一时，可以直接将标识符作为参数传递。也可以将资源标识符指定为常量字符串。为此，请将图标名称传递给 MAKEINTRESOURCE 宏，该宏将把其标识符转换为字符串。

## 实践学习：使用自定义资源

- 1. 要使用自定义光标和自定义图标，请按如下修改 Exercise.cpp 文件：

```
#include <afxwin.h>
#include "resource.h"

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        HCURSOR hCursor;
        HICON hIcon;

        hCursor = AfxGetApp()->LoadCursor(IDC_APP_CURSORS);
        hIcon = AfxGetApp()->LoadIcon(IDI_APP_ICO);

        const char *RWC = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                              hCursor,
                                              (HBRUSH)GetStockObject(BLACK_BRUSH),
                                              hIcon);
        Create(RWC, "Custom Resources", WS_OVERLAPPEDWINDOW,
               CRect(200, 120, 640, 400), NULL);
    }
};

class CResApp : public CWinApp
{
public:
    BOOL InitInstance()
    {
        m_pMainWnd = new CResFrame;
        m_pMainWnd->ShowWindow(SW_SHOW);
        m_pMainWnd->UpdateWindow();

        return TRUE;
    }
};

CResApp theApp;
```

- 2. 测试应用程序：



![](img/8d750926e7c1e0d6ded8725292a4384d_96_0.png)

- 3. 查看窗口后，关闭它并返回到 MSVC。

### 3.9.3 帧加载

目前为止，为了创建窗口，我们学习了使用 **CFrameWnd::Create()** 方法。由于该方法不识别资源，我们决定在调用 **CFrameWnd::Create()** 方法之前，使用 **AfxRegisterWndClass()** 函数注册所需资源。MFC 库提供了另一种更简单的创建窗口的技术。这是通过使用 **CFrameWnd::LoadFrame()** 方法完成的。

要用一次简单调用创建窗口，首先创建所需资源，即加速器表、菜单、图标、字符串表（以及可能的工具栏）。唯一需要遵循的规则是，所有这些资源必须具有相同的名称。作为习惯，资源使用的通用名称是 IDR_MAINFRAME。

**LoadFrame()** 方法的语法是：

```
BOOL LoadFrame(UINT nIDResource,
                DWORD dwDefaultStyle = WS_OVERLAPPEDWINDOW | FWS_ADDTOTITLE,
                CWnd* pParentWnd = NULL,
                CCreateContext* pContext = NULL );
```

**LoadFrame()** 方法唯一的必需参数是资源共享的标识符。与 **Create()** 方法一样，你可以使用 **LoadFrame()** 来指定窗口的样式。其特性通过 **dwDefaultStyle** 参数指定。如果该窗口有父窗口，可以使用 **pParentWnd** 参数指定。

### 实践学习：加载帧

- 1. 创建名为 **帧加载器** 的新项目，存储在 C:\Programs\MSVC Exercises
  确保将其创建为带有空项目的 Windows 应用程序

- 2. 访问应用程序的设置或属性，指定要将 MFC 用作共享 DLL

- 3. 按如下方式添加新菜单资源：

![](img/8d750926e7c1e0d6ded8725292a4384d_97_0.png)

- 4. 将菜单的 ID 从 IDR_MENU1 更改为 IDR_MAINFRAME，并将资源另存为 FrmMain.rc
  如果使用 VC++ 6.0，将 .rc 文件添加到项目中（项目 -> 添加到项目 -> 文件, Frame Loader.rc）

- 5. 创建标识为 IDR_MAINFRAME 的新图标，并按如下方式设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_97_1.png)

- 6. 创建标识为 IDR_MAINFRAME 的新加速器表，如下所示：

| ID | 修饰键 | 键 | 类型 |
|---|---|---|---|
| ID_PATIENT_RECORDS | Ctrl | D | VIRTKEY |
| ID_PATIENT_BILLS | Ctrl | L | VIRTKEY |
| ID_EMPLOYEE_NEWRECORD | Ctrl | N | VIRTKEY |
| ID_EMPLOYEE_PAYROLL | Ctrl | R | VIRTKEY |
| ID_EMPLOYEE_BENEFITS | Ctrl | T | VIRTKEY |

- 7. 创建字符串表，并添加标识为 IDR_MAINFRAME、标题为“组合资源”的字符串

![](img/8d750926e7c1e0d6ded8725292a4384d_97_2.png)

- 8. 创建新的 C++ 源文件并将其命名为 Main

- 9. 在 Main.cpp 文件中，按如下方式创建应用程序：

```
#include <afxwin.h>
#include "resource.h"

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ()
    {
        LoadFrame(IDR_MAINFRAME);
    }
};

class CMainApp : public CWinApp
{
public:
    BOOL InitInstance()
    {
        m_pMainWnd = new CMainFrame ;
        m_pMainWnd->ShowWindow(SW_SHOW);
        m_pMainWnd->UpdateWindow();

        return TRUE;
    }
};

CMainApp theApp;
```

- 10. 测试应用程序。

## 第 4 章：消息和事件

- 消息简介
- Windows 消息
- 命令消息
- 键盘消息
- 鼠标消息

### 4.1 消息简介

### 4.1.1 概述

你的某些应用程序将由各种对象组成。大多数时候，计算机上同时运行多个应用程序。这两种情况意味着操作系统不断被要求执行某些任务。由于可能会有如此多不可预测的请求，操作系统将由对象来指定它们想要什么、何时想要以及期望什么样的行为或结果。

Microsoft Windows 操作系统无法预测一个对象需要处理什么类型的请求，以及另一个对象需要处理什么类型的任务。为了管理所有这些任务和请求，对象一次发送一条消息给操作系统。因此，Microsoft Windows 被认为是一种消息驱动的操作系统。

消息被分为多个类别，但如前所述，每个对象都有责任决定发送什么消息以及何时发送。因此，我们在此处将回顾的大多数消息都是窗口框架的一部分。其他消息将在必要时进行说明。

一旦控件组合了一条消息，它就必须将其发送到正确的目标，即操作系统。为了发送消息，控件必须创建一个事件。这也被称为触发事件。为了区分两者，消息的名称通常以 WM_ 开头，代表窗口消息。事件的名称通常以 On 开头，表示一个动作。请记住，消息是需要发送的内容。事件是发送消息的动作。

### 4.1.2 消息映射

为了让编译器管理消息，它们应包含在类定义中。消息列表始于一个由 DECLARE_MESSAGE_MAP 宏结束的部分。该部分可以按如下方式创建：

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame();
    DECLARE_MESSAGE_MAP()
};
```

DECLARE_MESSAGE_MAP 宏应提供在类定义的末尾。实际消息（我们将稍后回顾）应列在 DECLARE_MESSAGE_MAP 行的正上方。这只是一条规则。在某些情况下，出于任何原因，你可能希望或需要在 DECLARE_MESSAGE_MAP 行下方提供一条或几条消息。

要实现消息，你应该/必须创建程序正在使用的消息表。此表使用两个界定宏。它以 BEGIN_MESSAGE_MAP 开始，以 END_MESSAGE_MAP 宏结束。BEGIN_MESSAGE_MAP 宏接受两个参数：你的类名和你从中派生类的 MFC 类。示例如下：

```
BEGIN_MESSAGE_MAP(CSimpleFrame, CFrameWnd)
```

与 DECLARE_MESSAGE_MAP 宏类似，END_MESSAGE_MAP 不接受参数。它的工作很简单，即指定消息列表的结束。消息表可以按如下方式创建：

```
#include <afxwin.h>
#include "resource.h"

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    LoadFrame(IDR_MAINFRAME);
}

class CMainApp : public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
END_MESSAGE_MAP()

BOOL CMainApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CMainApp theApp;
```

操作系统接收各种类别的消息。有些来自键盘，有些来自鼠标，还有些来自其他各种来源。例如，有些消息由应用程序本身发送，而其他一些消息由操作系统控制。

### 实践学习：创建消息映射

- 1. 在 C:\Programs\MSVC Exercises 创建一个新的空 Win32 项目，并将其名称设置为消息1

- 2. 指定要在共享 DLL 中使用 MFC

- 3. 创建一个 C++ 文件并将其命名为 Exercise

- 4. 要为窗口创建框架，请在 Exercise.cpp 文件中键入以下内容：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
    CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
END_MESSAGE_MAP()

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 5. 测试应用程序并返回到 MSVC

### 4.2 Windows 消息





## 4.2.1 窗口创建

WM_CREATE: 当一个名为窗口的对象被创建时，创建该对象的框架会发送一个标识为 ON_WM_CREATE 的消息。其语法是：

```
afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
```

此消息调用 CFrameWnd::Create() 方法来创建窗口。为此，它接受一个参数，即指向 CREATESTRUCT 类的指针。CREATESTRUCT 类提供了创建窗口所需的所有信息。它定义如下：

```
typedef struct tagCREATESTRUCT {
    LPVOID    lpCreateParams;
    HANDLE    hInstance;
    HMENU     hMenu;
    HWND      hwndParent;
    int       cy;
    int       cx;
    int       y;
    int       x;
    LONG      style;
    LPCSTR    lpszName;
    LPCSTR    lpszClass;
    DWORD     dwExStyle;
} CREATESTRUCT;
```

此类提供与 WNDCLASS 对象相同类型的信息。在发送 OnCreate() 消息时，类通常在无需您干预的情况下被创建，但在调用它时，您应该检查窗口是否已创建。可以通过检查父类返回的 OnCreate() 消息的结果来完成此操作。如果消息返回 0，则窗口已创建。如果返回 -1，则类未被创建或将被销毁。可以按以下方式完成：

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Create the window and make sure it doesn't return -1
    // (CFrameWnd::OnCreate(lpCreateStruct) == -1)
    return -1;
    // else implied
    return 0;
}
```

要使用此消息，在类定义中输入其语法。在消息映射表中，输入消息名 ON_WM_CREATE()：

```
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
END_MESSAGE_MAP()
```

### 实践学习：创建窗口

- 1. 要创建 ON_WM_CREATE 消息，请按以下方式更改文件：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
        CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Call the base class to create the window
    if (CFrameWnd::OnCreate(lpCreateStruct) == 0)
    {
        // If the window was successfully created, let the user know
        MessageBox("The window has been created!!!");
        // Since the window was successfully created, return 0
        return 0;
    }

    // Otherwise, return -1
    return -1;
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试应用程序并返回到 MSVC

## 4.2.2 窗口的显示状态

WM_SHOWWINDOW: 创建窗口后，需要将其显示。此外，如果窗口之前被隐藏，您可以决定将其显示。另一方面，如果窗口正在显示，出于您认为必要的任何原因，您可能希望将其隐藏。要执行这些操作之一，即显示或隐藏窗口，必须发送 ON_WM_SHOWWINDOW 消息。此消息的语法是：

```
afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
```

使用此消息时，bShow 是一个布尔参数，用于确定要应用到窗口的状态。如果为 TRUE，则需要显示窗口。如果为 FALSE，则必须隐藏窗口。

nStatus 是一个正整数，可以具有以下值之一：

| 值 | 描述 |
| :--- | :--- |
| SW_PARENTCLOSING | 如果发送此消息的窗口是框架，则该窗口正在最小化。如果发送此消息的窗口由另一个窗口托管，则该窗口正在隐藏。 |
| SW_PARENTOPENING | 如果发送此消息的窗口是框架，则该窗口正在还原。如果发送此消息的窗口由另一个窗口托管，则该窗口正在显示 |
| 0 | 该消息是从 CWnd::ShowWindow() 方法发送的 |

### 实践学习：显示窗口

- 1. 要在启动时最大化窗口，请按以下方式更改程序：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
    CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
	// Call the base class to create the window
	if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
		return -1;

	return 0;
}

void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
	CFrameWnd::OnShowWindow(bShow, nStatus);

	// TODO: Add your message handler code here
	ShowWindow(SW_MAXIMIZE);
}

BOOL CExerciseApp::InitInstance()
{
	m_pMainWnd = new CMainFrame ;
	m_pMainWnd->ShowWindow(SW_SHOW);
	m_pMainWnd->UpdateWindow();

	return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试程序并返回到 MSVC

## 4.2.3 窗口激活

**WM_ACTIVATE**: 当计算机上运行两个或多个窗口时，只有一个窗口可以接收用户输入，也就是说，在某一特定时间只有一个窗口可以实际直接使用。这样的窗口有一个标题栏，其颜色在控制面板中标识为“活动窗口”。其他窗口（如果有）显示其标题栏，颜色称为“非活动窗口”：

![](img/8d750926e7c1e0d6ded8725292a4384d_108_0.png)

要管理此设置，窗口在三维坐标系中组织，并按 Z 坐标逐步定位，Z 坐标定义了屏幕上的 (0, 0, 0) 原点（实际上是显示器的左上角），Z 坐标从屏幕指向您。

要使用非活动窗口，必须激活它。为此，可以发送名为 `ON_WM_ACTIVATE` 的消息。此消息的语法是：

```
afx_msg void OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized);
```

此消息确实执行两项操作：它激活您选择的窗口，或将其置于前台，并使其他窗口非活动，或将它们发送到正在被激活的窗口之后。`nState` 参数指定要应用的操作。它是一个可以采用以下值的常量：

| 值 | 描述 |
| :--- | :--- |
| WA_ACTIVE | 用于在不使用鼠标的情况下激活窗口，例如通过按 Alt + Tab |
| WA_INACTIVE | 用于使窗口非活动 |
| WA_CLICKACTIVE | 用于使用鼠标激活窗口 |

如果此消息由正在被激活的窗口发送，`pWndOther` 指定另一个窗口，即正在被停用的窗口。如果此消息由正在被停用的窗口发送，`pWndOther` 指定另一个窗口，即正在被激活的窗口。

如果发送此消息的窗口正在从停用状态恢复，请将 bMinimized 值传递为 TRUE。

调用此消息时，在实现您想要的自定义行为之前，首先调用其来自父类的实现：

```
void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);
    // TODO: Add your message handler code here
}
```

### 实践学习：激活窗口

- 1. 要激活已创建的窗口，请按以下方式更改文件：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    afx_msg void OnActivate(UINT nState, CWnd* pWndOther,
                            BOOL bMinimized);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
    ON_WM_ACTIVATE()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Call the base class to create the window
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    return 0;
}
```





```cpp
void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    //ShowWindow(SW_SHOW);
}
```

```cpp
void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);

    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
        MessageBox("This window has been activated, without the mouse!");
        break;
    case WA_INACTIVE:
        MessageBox("This window has been deactivated and cannot be changed now!");
        break;
    case WA_CLICKACTIVE:
        MessageBox("This window has been activated using the mouse!!!");
        break;
    }
}
```

```cpp
BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}
```

```cpp
CExerciseApp theApp;
```

- 2. 测试应用程序。在其显示期间，打开记事本
- 3. 使用鼠标显示每个窗口。然后使用 Alt+Tab 激活您的窗口

![](img/8d750926e7c1e0d6ded8725292a4384d_111_0.png)

- 4. 返回到 MSVC

## 4.2.4 窗口绘制

WM_PAINT：无论您是刚刚创建了一个窗口还是想要显示它，都必须请求操作系统将其显示出来，展示其外观。要显示这样的窗口，操作系统需要其位置（左和上坐标）及其尺寸（宽度和高度）。这是因为窗口必须被绘制。另外，如果窗口被隐藏在某处（例如在另一个窗口后面）或已最小化，当它重新出现时，操作系统需要对其进行绘制。为此，需要绘制的窗口必须发送一个名为 ON_WM_PAINT 的消息。该消息不返回任何内容，但在其主体中，您可以定义需要绘制什么以及希望如何完成工作。该消息的语法很简单：

```cpp
afx_msg void OnPaint()
```

### 实践学习：使用绘制消息

- 1. 要使用 `WM_PAINT` 消息的结构，请按如下方式修改程序：

```cpp
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    afx_msg void OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized);
    afx_msg void OnPaint();

    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
    ON_WM_ACTIVATE()
    ON_WM_PAINT()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    return 0;
}

void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    //ShowWindow(SW_SHOW);
}

void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);
    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
        MessageBox("This window has been activated, without the mouse!");
        break;
    case WA_INACTIVE:
        MessageBox("This window has been deactivated and cannot be changed now!");
        break;
    case WA_CLICKACTIVE:
        MessageBox("This window has been activated using the mouse!!!");
        break;
    }
}

void CMainFrame::OnPaint()
{
    CFrameWnd::OnPaint();
    MessageBox("The window has been painted<==>");
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();
    return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试应用程序并返回到 MSVC

## 4.2.5 窗口大小调整

WM_SIZE：使用应用程序时，用户可以对窗口执行的操作之一是更改其大小（前提是窗口允许此操作）。此外，如果窗口允许，用户有时可以最小化、最大化或还原窗口。每当发生这些操作之一时，操作系统必须跟踪窗口的大小。当窗口大小发生变化时，窗口会发送 ON_WM_SIZE 消息。其语法是：

```cpp
afx_msg void OnSize(UINT nType, int cx, int cy);
```

nType 参数指定要采取的操作类型。它可以具有以下值之一：

| 值 | 说明 |
|---|---|
| SIZE_MINIMIZED | 窗口已最小化 |
| SIZE_MAXIMIZED | 窗口已最大化 |
| SIZE_RESTORED | 窗口已从最大化或最小化状态还原 |
| SIZE_MAXHIDE | 除此窗口外的另一个窗口已最大化 |
| SIZE_MAXSHOW | 除此窗口外的另一个窗口已从最大化或最小化状态还原 |

cx 参数指定窗口客户区的新宽度。
cy 参数指定窗口客户区的新高度。
要使用此消息，您应先在父类中调用此实现，然后再实现所需的行为。可以按如下方式完成：

```cpp
void CAnyWindow::OnSize(UINT nType, int cx, int cy)
{
    CParentClass::OnSize(nType, cx, cy);
    // TODO: Add your message handler code here
}
```

WM_SIZING：当用户正在更改窗口大小时，会发送一条名为 ON_WM_SIZING 的消息。其语法是：
afx_msg void OnSizing(UINT nSide, LPRECT lpRect);

当用户调整窗口大小时，通常会拖动边框或角落中的一个，方向由用户选择。第一个参数 nSide 指示调整窗口大小时正在移动哪个边。它可以具有以下值之一：

| 值 | 说明 |
|---|---|
| WMSZ_BOTTOM | 底边 |
| WMSZ_BOTTOMLEFT | 左下角 |
| WMSZ_BOTTOMRIGHT | 右下角 |
| WMSZ_LEFT | 左边 |
| WMSZ_RIGHT | 右边 |
| WMSZ_TOP | 上边 |
| WMSZ_TOPLEFT | 左上角 |
| WMSZ_TOPRIGHT | 右上角 |

![](img/8d750926e7c1e0d6ded8725292a4384d_115_0.png)

第二个参数 lpRect 是窗口移动、调整大小或还原后将包围窗口的新矩形。

## 4.2.6 窗口移动

**WM_MOVE**：当窗口已移动时，操作系统需要更新其位置。因此，窗口会发送一条名为 ON_WM_MOVE 的消息。其语法是：

```cpp
afx_msg void OnMove(int x, int y);
```

此消息的第一个参数指定窗口移动后左边框的左侧水平位置。第二个参数表示窗口移动后上边框的垂直位置。如果要发送此消息，应先调用其在父类中的实现

**WM_MOVING**：当用户正在移动窗口时，它（窗口）会发送一条 ON_WM_MOVING 消息。其语法是：

```cpp
afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
```

第一个参数 nSide 是正在移动的窗口的边。它与 ON_WM_MOVE 消息相同。lpRect 是正在移动的窗口的目标尺寸。也就是说，它包含窗口在移动过程中的新尺寸。

### 实践学习：移动窗口

- 1. 要查看移动窗口的效果，请按如下方式更改文件：

```cpp
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
    public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnShowWindow(BOOL bShow, UINT nStatus);
    afx_msg void OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized);
    afx_msg void OnPaint();
    afx_msg void OnSize(UINT nType, int cx, int cy);
    afx_msg void OnMove(int x, int y);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
    CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
    public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_SHOWWINDOW()
    ON_WM_ACTIVATE()
    ON_WM_PAINT()
    ON_WM_SIZE()
    ON_WM_MOVE()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
    return -1;
}

void CMainFrame::OnShowWindow(BOOL bShow, UINT nStatus)
{
    CFrameWnd::OnShowWindow(bShow, nStatus);

    // TODO: Add your message handler code here
    // ShowWindow(SW_SHOW);
}

void CMainFrame::OnActivate(UINT nState, CWnd* pWndOther, BOOL bMinimized)
{
    CFrameWnd::OnActivate(nState, pWndOther, bMinimized);

    // TODO: Add your message handler code here
    switch (nState)
    {
    case WA_ACTIVE:
```





```
MessageBox("This window has been activated, without the mouse");
break;
case WA_INACTIVE:
    MessageBox("This window has been deactivated and cannot be
changed now!");
    break;
case WA_CLICKACTIVE:
    MessageBox("This window has been activated using the mouse!!!");
    break;
}
}

void CMainFrame::OnPaint()
{
    CFrameWnd::OnPaint();

    MessageBox("The window has been painted<==>");
}

void CMainFrame::OnSize(UINT nType, int cx, int cy)
{
    /* CMainFrame::OnSize(nType, cx, cy); */

    // TODO: Add your message handler code here
    char *MsgToShow = new char[20];
    char *MsgCoord = new char[20];

    switch(nType)
    {
    case SIZE_MINIMIZED:
        strcpy(MsgToShow, "Minimized ");
        break;

    case SIZE_MAXIMIZED:
        strcpy(MsgToShow, "Maximized ");
        break;

    case SIZE_RESTORED:
        strcpy(MsgToShow, "Restored ");
        break;

    case SIZE_MAXHIDE:
        strcpy(MsgToShow, "Maximized Not Me ");
        break;

    case SIZE_MAXSHOW:
        strcpy(MsgToShow, "Restored Not Me ");
        break;
    }

    sprintf(MsgCoord, "Left = %d | Top = %d", cx, cy);
    strcat(MsgToShow, MsgCoord);

    MessageBox(MsgToShow);
}
/* 
void CMainFrame::OnMove(int x, int y)
{
    CFrameWnd::OnMove(x, y);

    // TODO: Add your message handler code here
    char *MsgCoord = new char[20];
sprintf(MsgCoord, "Left = %d | Top = %d", x, y);
MessageBox(MsgCoord);
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}
```

- 2. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_118_0.png)

- 3. 返回到 MSVC

## 4.2.7 窗口销毁

WM_DESTROY：一旦窗口已被使用且用户将其关闭，窗口必须向操作系统发送一条消息来销毁它。发送的消息称为 ON_WM_DESTROY，其语法为：

```
afx_msg void OnDestroy();
```

此消息不带任何参数，但你可以使用其主体按需执行任何最后时刻的赋值。例如，你可以使用它来阻止窗口被关闭，或者询问用户是否真的想关闭窗口。

### 4.3 命令消息

### 4.3.1 定义

图形应用程序的主要功能之一是呈现允许用户与机器交互的 Windows 控件和资源。我们将学习的控件示例包括按钮、列表框、组合框等。我们在上一课中介绍的一种资源是菜单。当用户单击这些控件和资源时，它们可以发起自己的消息。源自 Windows 控件或资源的消息称为命令消息。

### 4.3.2 创建命令消息

你可以先声明一个框架方法。示例如下：

```
afx_msg void OnLettGo();
```

然后你可以按需定义该方法：

```
void CMainFrame::OnLettGo()
{
    // Something to do here
}
```

框架允许你将成员函数与命令消息关联。这是通过 ON_COMMAND 宏完成的。其语法：

```
ON_COMMAND(IDentifier, MethodName)
```

该宏的第一个参数 IDentifier 必须是你要与方法关联的菜单项或 Windows 控件的标识符。
第二个参数 MethodName 必须是实现菜单项或 Windows 控件（例如按钮）操作的成员函数名称。
假设你有一个标识为 ID_ACTION_LETTIGO 的菜单项，要将其与上述 OnLettGo() 方法关联。你可以按如下方式使用 ON_COMMAND 宏：

```
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_COMMAND(ID_ACTION_LETTIGO, OnLettGo)
END_MESSAGE_MAP()
```

同样，你可以根据需要创建任意数量的命令消息。

### 4.4 键盘消息

### 4.4.1 简介

![](img/8d750926e7c1e0d6ded8725292a4384d_119_0.png)

键盘是连接到计算机的硬件对象。默认情况下，它用于在控件上输入可识别的符号、字母和其他字符。键盘上的每个键都显示一个符号、一个字母或它们的组合，以指示该键的用途。

用户通常按下一个键，该键会向程序发送一个信号。

会分析该信号以找出其含义。如果获得焦点的程序或控件能够处理该信号，它可能会产生预期的结果。如果程序或控件无法确定该做什么，它会忽略该操作。

每个键都有一个操作系统可以识别的代码。该代码称为虚拟键代码，如下所示：

| 虚拟键 | 用途 | 虚拟键 | 用途 |
| :--- | :--- | :--- | :--- |
| VK_F1 | F1 | VK_F2 | F2 |
| VK_F3 | F3 | VK_F4 | F4 |
| VK_F5 | F5 | VK_F6 | F6 |
| VK_F7 | F7 | VK_F8 | F8 |
| VK_F9 | F9 | VK_F10 | F10 |
| VK_F11 | F11 | VK_F12 | F12 |
| VK_SCROLL | 滚动锁 | VK_SNAPSHOT | 打印屏幕（取决于键盘） |
| VK_PAUSE | 暂停/中断 | VK_TAB | 制表符 |
| VK_BACK | 退格键 | VK_CAPITAL | 大写锁定 |
| VK_SHIFT | Shift | VK_CONTROL | Ctrl |
| VK_MENU | Alt | VK_ESCAPE | Esc |
| VK_RETURN | 回车 | VK_SPACE | 空格键 |
| VK_INSERT | 插入 | VK_HOME | 主页 |
| VK_PRIOR | 向上翻页 | VK_DELETE | 删除 |
| VK_END | 结束 | VK_NEXT | 向下翻页 |
| VK_UP | 向上箭头键 | VK_RIGHT | 向右箭头键 |
| VK_DOWN | 向下箭头键 | VK_LEFT | 向左箭头键 |
| VK_LWIN | 左 Windows 键 | VK_RWIN | 右 Windows 键 |
| VK_APPS | 应用程序键 | | |
| 以下键适用于数字小键盘 | | | |
| VK_NUMLOCK | Num Lock | | |
| VK_NUMPAD0 | 0 | VK_NUMPAD1 | 1 |
| VK_NUMPAD2 | 2 | VK_NUMPAD3 | 3 |
| VK_NUMPAD4 | 4 | VK_NUMPAD5 | 5 |
| VK_NUMPAD6 | 6 | VK_NUMPAD7 | 7 |
| VK_NUMPAD8 | 8 | VK_NUMPAD9 | 9 |
| VK_DIVIDE | / | VK_MULTIPLY | * |
| VK_SUBTRACT | - | VK_ADD | + |
| VK_SEPARATOR | | VK_DECIMAL | . |

实际上还有更多的键，但上述是最常用的。

### 实践学习：介绍键盘消息

- 1. 在 C:\Programs\MSVC Exercises 中创建一个新的空 Win32 项目，并将其名称设置为 Messages2
- 2. 指定你要在共享 DLL 中使用 MFC
- 3. 创建一个 C++ 文件并将其命名为 Exercise
- 4. 要为窗口创建框架，请在 Exercise.cpp 文件中键入以下内容：

```
#include <afxwin.h>
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
    CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    return 0;
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame ;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 5. 测试应用程序并返回到 MSVC

### 4.4.2 按键按下效果

当我们想到键盘时，首先想到的是按下一个键。当键盘按键被按下时，会发送一条名为 WM_KEYDOWN 的消息。其语法为：

```
afx_msg void OnKeyDown( UINT nChar, UINT nRepCnt, UINT nFlags );
```

第一个参数 nChar 指定被按下的键的虚拟代码。

第二个参数 nRepCnt 指定按住键时重复计数的次数。

nFlags 参数指定扫描代码、扩展键标志、上下文代码、前一个键状态标志和转换状态标志。

### 实践学习：发送按键按下消息

- 1. 要尝试 ON_KEYDOWN 消息，请按如下更改文件：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);

    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_KEYDOWN()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    return 0;
}

void CMainFrame::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    switch(nChar)
    {
    case VK_RETURN:
        MessageBox("You pressed Enter");
        break;

    case VK_F1:
        MessageBox("Help is not available at the moment");
        break;

    case VK_DELETE:
        MessageBox("Can't Delete This");
        break;

    default:
        MessageBox("Whatever");
    }
}
```



}
BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();
    return TRUE;
}
CExerciseApp theApp;

- 2. 测试应用程序并返回到 MSVC

## 4.4.3 按键弹起效果

当我们想到键盘时，首先想到的可能是打字，打字包括按下一个键并立即释放。在此过程中，按键被按下然后弹起。当用户释放一个键时，会发送 WM_KEYUP 消息。其语法是：

```
afx_msg void OnKeyUp(UINT nChar, UINT nRepCnt, UINT nFlags);
```

第一个参数 nChar 是按下的键的代码。
第二个参数 nRepCnt 指定按住键时重复计数的次数。
nFlags 参数指定扫描码、扩展键标志、上下文码、之前的键状态标志和过渡状态标志。

### 4.5 鼠标消息

### 4.5.1 简介

鼠标是另一种连接到计算机的对象，允许用户与机器交互。鼠标和键盘各自可以完成一些在另一设备上通常无法实现的任务，并且两者可以以相同的方式完成某些任务。

鼠标配备有两个、三个或更多按钮。当鼠标有两个按钮时，一个通常位于左侧，另一个位于右侧。当鼠标有三个按钮时，一个位于另外两个按钮的中间。鼠标用于选择屏幕上的某个点或位置。一旦用户定位了某个项目（也可能是空白区域、一个字母或一个单词），他或她会将鼠标指针移到其上。要实际使用鼠标，用户会按下左键、中键（如果有）或右键。如果用户按一次左键，此操作称为 Click。如果用户按下右鼠标按钮，此操作称为 Right-Click。如果用户快速连续按两次左键，此操作称为 Double-Click。

### 4.5.2 鼠标按下消息

想象用户已在文档上定位了某个位置或项目，并按下了鼠标按钮之一。在按钮被按下并保持按下状态时，会发送一个按钮按下消息，具体取决于按下了哪个按钮。

如果按下了左鼠标按钮，则会发送一条 **ON_WM_LBUTTONDOWN** 消息。该消息的语法是：

```
afx_msg void OnLButtonDown(UINT nFlags, CPoint point);
```

如果按下了右鼠标按钮，则会发送一条 **ON_WM_RBUTTONDOWN** 消息。其语法是：

```
afx_msg void OnRButtonDown(UINT nFlags, CPoint point);
```

第一个参数 nFlags 指定哪个按钮处于按下状态，或者哪个键盘键和哪个鼠标按钮处于按下状态。它是一个常量整数，可以具有以下值之一：

| 值 | 说明 |
|---|---|
| MK_CONTROL | 按住了 Ctrl 键 |
| MK_LBUTTON | 左鼠标按钮处于按下状态 |
| MK_MBUTTON | 中鼠标按钮处于按下状态 |
| MK_RBUTTON | 右鼠标按钮处于按下状态 |
| MK_SHIFT | 按住了 Shift 键 |

point 参数指定从窗口左边框和上边框到鼠标指针的距离。

### 实践学习：发送鼠标按下消息

- 1. 要尝试鼠标按下效果，请按以下方式修改程序：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
	CMainFrame ();

protected:
	afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
	afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);
	afx_msg void OnLButtonDown(UINT nFlags, CPoint point);

DECLARE_MESSAGE_MAP()
}

CMainFrame::CMainFrame()
{
	// Create the window's frame
	Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
		CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp : public CWinApp
{
public:
	BOOL InitInstance();
};
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
ON_WM_CREATE()
ON_WM_KEYDOWN()
ON_WM_LBUTTONDOWN()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    return 0;
}

void CMainFrame::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    switch(nChar)
    {
    case VK_RETURN:
        MessageBox("You pressed Enter");
        break;
    case VK_F1:
        MessageBox("Help is not available at the moment");
        break;
    case VK_DELETE:
        MessageBox("Can't Delete This");
        break;
    default:
        MessageBox("Whatever");
    }
}

void CMainFrame::OnLButtonDown(UINT nFlags, CPoint point)
{
    char *MsgCoord = new char[20];

    sprintf(MsgCoord, "Left Button at P(%d, %d)", point.x, point.y);
    MessageBox(MsgCoord);
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_126_0.png)

- 3. 返回到 MSVC

### 4.5.3 鼠标弹起消息

按下鼠标按钮后，用户通常会释放它。在释放按钮时，会发送一个按钮弹起消息，具体取决于之前按下的是左键还是右键。

如果正在释放左鼠标按钮，则会发送 ON_WM_LBUTTONUP 消息。其语法是：

```
afx_msg void OnLButtonUp(UINT nFlags, CPoint point);
```

如果正在释放右鼠标按钮，则会发送 ON_WM_RBUTTONUP 消息。其语法是：

```
afx_msg void OnRButtonUp(UINT nFlags, CPoint point);
```

第一个参数 nFlags 指定哪个按钮（右键或中键）处于按下状态，或者哪个键盘键和哪个鼠标按钮之前处于按下状态。它是一个常量整数，可以具有以下值之一：

| 值 | 说明 |
|---|---|
| MK_CONTROL | 按住了 Ctrl 键 |
| MK_MBUTTON | 中鼠标按钮处于按下状态 |
| MK_RBUTTON | 右鼠标按钮处于按下状态 |
| MK_SHIFT | 按住了 Shift 键 |

point 参数指定从窗口 (0, 0) 原点到鼠标指针的距离。

### 实践学习：发送鼠标按下消息

- 1. 要尝试鼠标弹起消息，请按以下方式修改程序：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
public:
    CMainFrame ();

protected:
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    afx_msg void OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags);
    afx_msg void OnButtonDown(UINT nFlags, CPoint point);
    afx_msg void OnButtonUp(UINT nFlags, CPoint point);

    DECLARE_MESSAGE_MAP()
};

CMainFrame::CMainFrame()
{
    // Create the window's frame
    Create(NULL, "Windows Application", WS_OVERLAPPEDWINDOW,
           CRect(120, 100, 700, 480), NULL);
}

class CExerciseApp: public CWinApp
{
public:
    BOOL InitInstance();
};

BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
    ON_WM_KEYDOWN()
    ON_WM_LBUTTONDOWN()
    ON_WM_RBUTTONUP()
END_MESSAGE_MAP()

int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    return 0;
}

void CMainFrame::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    switch(nChar)
    {
    case VK_RETURN:
        MessageBox("You pressed Enter");
        break;

    case VK_F1:
        MessageBox("Help is not available at the moment");
        break;

    case VK_DELETE:
        MessageBox("Can't Delete This");
        break;

    default:
        MessageBox("Whatever");
    }
}

void CMainFrame::OnLButtonDown(UINT nFlags, CPoint point)
{
    char *MsgCoord = new char[20];
    sprintf(MsgCoord, "Left Button at P(%d, %d)", point.x, point.y);
    MessageBox(MsgCoord);
}

void CMainFrame::OnRButtonUp(UINT nFlags, CPoint point)
{
    MessageBox("Right Mouse Button Up");
}

BOOL CExerciseApp::InitInstance()
{
    m_pMainWnd = new CMainFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CExerciseApp theApp;
```

- 2. 执行程序。要测试它，请在窗口中间单击并按住鼠标。
- 3. 然后释放鼠标。请注意，只有在鼠标弹起时，标题栏才会显示新消息。
- 4. 返回到 MSVC

### 4.5.4 双击消息

与按下后简单释放鼠标按钮不同，用户可以使用鼠标执行的经典操作是双击某个对象。执行此操作时，会发送一个双击消息。需要考虑的消息实际上取决于被双击的按钮。

如果使用左鼠标按钮执行了双击，则会发送 WM_LBUTTONDBLCLK 消息，其语法是：

```
afx_msg void OnButtonDblClk(UINT nFlags, CPoint point);
```

如果使用右鼠标按钮执行了该操作，则会发送 WM_RBUTTONDBLCLK 消息。其语法是：

```
afx_msg void OnButtonDblClk(UINT nFlags, CPoint point);
```

在两种情况下，nFlags 参数都指定被双击的按钮。该参数可以具有以下值之一：

| 值 | 说明 |
|---|---|
| MK_CONTROL | 用户双击时按住了 Ctrl 键 |
| MK_LBUTTON | 左鼠标按钮处于按下状态 |





| MK_MBUTTON | 中鼠标按钮已按下 |
| MK_RBUTTON | 右鼠标按钮已按下 |
| MK_SHIFT | 用户双击时按住了 Shift 键 |

The point argument specifies the location of the mouse pointer in x (horizontal) and y (vertical) coordinates.

point 参数指定鼠标指针在 x（水平）和 y（垂直）坐标中的位置。

### 4.5.5 鼠标移动

### 4.5.5 鼠标移动

After pressing one of the mouse buttons, depending on the requirement, the user may not need to immediately release the button. Another action performed with the mouse consists of clicking and holding the mouse button down, then dragging in a chosen direction. This action refers to the mouse moving. When this is done a WM_MOUSEMOVE message is sent. Its syntax is:

按下鼠标按钮之一后，根据要求，用户可能不需要立即释放按钮。另一种鼠标操作包括单击并按住鼠标按钮，然后向选定方向拖动。此操作称为鼠标移动。执行此操作时，会发送 WM_MOUSEMOVE 消息。其语法是：

```
afx_msg void OnMouseMove(UINT nFlags, CPoint point);
```

The nFlags argument specifies what button is held down or what key is pressed in combination with the button that is held down while the mouse pointer is moving. This argument can have one of the following values:

nFlags 参数指定在鼠标指针移动时按下了哪个按钮，或与按住的按钮组合按下了哪个键。该参数可以具有以下值之一：

| Value | While the mouse is moving |
| MK_CONTROL | A Ctrl key is held down |
| MK_LBUTTON | The left mouse button is down |
| MK_MBUTTON | The middle mouse button is down |
| MK_RBUTTON | The right mouse button is down |
| MK_SHIFT | A Shift key was held down |

| 值 | 鼠标移动时 |
| MK_CONTROL | 按住了 Ctrl 键 |
| MK_LBUTTON | 左鼠标按钮已按下 |
| MK_MBUTTON | 中鼠标按钮已按下 |
| MK_RBUTTON | 右鼠标按钮已按下 |
| MK_SHIFT | 按住了 Shift 键 |

The point argument specifies the current location of the mouse pointer in x (horizontal) and y (vertical) coordinates at the time the message is captured.

point 参数指定捕获消息时鼠标指针在 x（水平）和 y（垂直）坐标中的当前位置。

### 4.6 随时消息

## 4.6 随时消息

### 4.6.1 简介

### 4.6.1 简介

The messages we have used so far belong to specific events generated at a particular time by a window. Sometimes in the middle of doing something, you may want to send a message regardless of what is going on. This is made possible by a function called SendMessage(). Actually, there are two SendMessage() versions available.

迄今为止使用的消息属于窗口在特定时间生成的特定事件。有时在做某事的过程中，您可能希望无论正在发生什么都发送一条消息。这是通过名为 SendMessage() 的函数实现的。实际上，有两个可用的 SendMessage() 版本。

The Win32 API version of the SendMessage() function has the following syntax:

SendMessage() 函数的 Win32 API 版本具有以下语法：

```
LRESULT SendMessage(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);
```

The MFC version is carried by the CWnd class and declared as follows:

MFC 版本由 CWnd 类承载，声明如下：

```
LRESULT SendMessage(UINT Msg, WPARAM wParam, LPARAM lParam);
```

Because the Win32 version is considered global, if you want to use it, you must precede it with the scope access operator "::" as in:

由于 Win32 版本被视为全局，如果要使用它，必须用作用域访问运算符 "::" 将其前缀，如下所示：

```
::SendMessage(WhatToDo);
```

The hWnd argument is the object or control that is sending the message. The Msg argument is the message to be sent. The wParam and the lParam values depend on the message that is being sent.

hWnd 参数是发送消息的对象或控件。Msg 参数是要发送的消息。wParam 和 lParam 值取决于正在发送的消息。

### 4.6.2 发送消息

### 4.6.2 发送消息

The advantage of using the SendMessage() function is that, when sending this message, it would target the procedure that can perform the task and this function would return only after its message has been processed. Because this (member) function can sometimes universally be used, that is by any control or object, the application cannot predict the type of message that SendMessage() is carrying. Therefore, (the probable disadvantage is that) you must know the (name or identity of the) message you are sending and you must provide accurate accompanying information (like sending a letter with the right stamp; imagine you send a sexy letter to your grand-mother in Australia about her already dead grand-grand-father who is celebrating his first job while he has just become 5 years old).

使用 SendMessage() 函数的优点是，在发送此消息时，它将定位到可以执行该任务的过程，并且该函数仅在其消息被处理后才返回。由于此（成员）函数有时可以通用使用，即由任何控件或对象使用，因此应用程序无法预测 SendMessage() 正在携带的消息类型。因此，（可能的缺点是）您必须知道您正在发送的（名称或标识的）消息，并且必须提供准确的伴随信息（就像贴上正确邮票寄信一样；想象一下，您给澳大利亚的祖母寄了一封性感信件，内容关于她已故的曾祖父，他正在庆祝第一份工作，而他刚刚满 5 岁）。

In order to send a message using the SendMessage() function, you must know what message you are sending and what that message needs in order to be complete. For example, to change the caption of a window at any time, you can use the WM_SETTEXT message. The syntax to use would be:

要使用 SendMessage() 函数发送消息，您必须知道正在发送什么消息以及该消息需要什么才能完整。例如，要随时更改窗口的标题，可以使用 WM_SETTEXT 消息。要使用的语法如下：

```
SendMessage(WM_SETTEXT, wParam, lParam);
```

Obviously you would need to provide the text for the caption you are trying to change. This string is carried by the lParam argument as a null-terminated string. For this message, the wParam is ignored.

显然，您需要提供要更改的标题的文本。此字符串由 lParam 参数作为以 null 结尾的字符串携带。对于此消息，wParam 被忽略。

### 实践学习：发送消息

### 实践学习：发送消息

- 1. To process a message using the SendMessage() function, change the OnRButtonUp() event as follows:

- 1. 要使用 SendMessage() 函数处理消息，请按如下更改 OnRButtonUp() 事件：

```
void CMainFrame::OnRButtonUp(UINT nFlags, CPoint point)
{
    const char *Msg = "This message was sent";
    SendMessage(WM_SETTEXT, 0, (LPARAM)(LPCTSTR)Msg);
}
```

- 2. Test the application and return to MSVC

- 2. 测试应用程序并返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_132_0.png)

## 第 5 章：文档/视图架构

## 第 5 章：文档/视图架构

- Overview of the Document/View Architecture
- 文档/视图架构概述
- The Single Document Interface
- 单文档界面
- SDI Improvements
- SDI 改进
- The Multiple Document Interface
- 多文档界面
- The AppWizard
- 应用程序向导

## 5.1 文档/视图架构概述

## 5.1 文档/视图架构概述

### 5.1.1 简介

### 5.1.1 简介

The Document/View architecture is the foundation used to create applications based on the Microsoft Foundation Classes library. It allows you to make distinct the different parts that compose a computer program including what the user sees as part of your application and the document a user would work on. This is done through a combination of separate classes that work as an ensemble.

文档/视图架构是用于基于 Microsoft Foundation Classes 库创建应用程序的基础。它允许您区分构成计算机程序的不同部分，包括用户作为应用程序一部分所看到的内容以及用户将要处理的文档。这是通过一组协同工作的独立类组合来完成的。

The parts that compose the Document/View architecture are a frame, one or more documents, and the view. Put together, these entities make up a usable application.

构成文档/视图架构的部分包括框架、一个或多个文档以及视图。将这些实体组合在一起，构成一个可用的应用程序。

### 5.1.2 视图

### 5.1.2 视图

A view is the platform the user is working on to do his or her job. For example, while performing word processing, the user works on a series of words that compose the text. If a user is performing calculations on a spreadsheet application, the interface the user is viewing is made of small boxes called cells. Another user may be in front of a graphic document while drawing lines and other geometric figures. The thing the user is staring at and performing changes is called a view. The view also allows the user to print a document.

视图是用户用来完成工作的平台。例如，在进行文字处理时，用户正在处理构成文本的一系列单词。如果用户正在电子表格应用程序上进行计算，用户正在查看的界面由称为单元格的小方框组成。另一位用户可能正在绘制线条和其他几何图形的图形文档前。用户正在盯着并对其进行更改的东西称为视图。视图还允许用户打印文档。

To let the user do anything on an application, you must provide a view, which is an object based on the CView class. You can either directly use one of the classes derived from CView or you can derive your own custom class from CView or one of its child classes.

要让用户在应用程序上执行任何操作，您必须提供一个视图，它是基于 CView 类的对象。您可以直接使用从 CView 派生的某个类，也可以从 CView 或其子类之一派生自己的自定义类。

### 5.1.3 文档

### 5.1.3 文档

A document is similar to a bucket. It can be used to hold or carry water and that water can be retrieved when needed. For a computer application, a document holds the user's data. For example, after working on a text processor, the user may want to save the file. Such an action creates a document and this document must reside somewhere. In the same way, to use an existing file, the user must locate it, open it, and make it available to the application. These two jobs and many others are handled behind the scenes as a document.

文档类似于一个桶。它可以用来盛水或运水，需要时可以取出该水。对于计算机应用程序，文档保存用户的数据。例如，在使用文本处理器工作后，用户可能想要保存文件。此类操作会创建一个文档，该文档必须位于某个位置。同样，要使用现有文件，用户必须找到它、打开它，并使其可供应用程序使用。这些任务以及许多其他任务都在幕后作为文档来处理。

To create the document part of this architecture, you must derive an object from the CDocument class.

要创建此架构的文档部分，必须从 CDocument 类派生一个对象。

### 5.1.4 框架

### 5.1.4 框架

As its name suggests, a frame is a combination of the building blocks, the structure (in the English sense), and the borders of an item. A frame gives “physical” presence to a window. A frame defines the location of an object with regards to the Windows desktop. A frame provides borders to a window, borders that the user can grab to move, size, and resize the object. The frame is also a type of desk that holds the tools needed on an application.

顾名思义，框架是项目的构建块、结构（英文意义上）和边框的组合。框架为窗口赋予“物理”存在感。框架定义对象相对于 Windows 桌面的位置。框架为窗口提供边框，用户可以抓住这些边框来移动、调整对象的大小。框架也是一种存放应用程序所需工具的“桌面”。

An application cannot exist without a frame. As we saw in previous lessons, to provide a frame to an application, you can derive a class from CFrameWnd.

应用程序不能没有框架而存在。如前几课所见，要为应用程序提供框架，可以从 CFrameWnd 类派生一个类。

### 5.1.5 文档/视图方法

### 5.1.5 文档/视图方法

To create an application, you obviously should start by providing a frame. This can be taken care of by deriving a class from CFrameWnd. Here is an example:

要创建应用程序，您显然应该首先提供一个框架。这可以通过从 CFrameWnd 类派生一个类来完成。示例如下：

```
class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    DECLARE_MESSAGE_MAP()
};
```

To give "physical" presence to the frame of an application, you can declare an OnCreate() method. Here is an example:

要为应用程序的框架赋予“物理”存在感，可以声明一个 OnCreate() 方法。示例如下：

```
class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    DECLARE_MESSAGE_MAP()
};
```

The easiest way you can implement this method is to call the parent class, CFrameWnd, to create the window. As we have seen in the past, if this method returns 0, the frame has been created. It returns -1, this indicates that the window has been destroyed. Therefore, you can create a frame as follows:

实现此方法的最简单方法是调用父类 CFrameWnd 来创建窗口。如前所述，如果此方法返回 0，则表示框架已创建。如果返回 -1，则表示窗口已销毁。因此，您可以按如下方式创建框架：

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Call the base class to create the window
    if( CFrameWnd::OnCreate(lpCreateStruct) == 0 )
        return 0;

    // else is implied
    return -1;
}
```

To allow users to interact with your application, you should provide a document. To do this, you can derive a class from CDocument so you can take advantage of this class. If you do not plan to do anything with the document, you can just make it an empty class. Here is an example:

要允许用户与您的应用程序交互，您应该提供一个文档。为此，您可以从 CDocument 类派生一个类，以便利用该类。如果您不打算对文档执行任何操作，可以将其设为空类。示例如下：

```
class CExerciseDoc : public CDocument
{
    DECLARE_DYNCREATE(CExerciseDoc)
    DECLARE_MESSAGE_MAP()
};
```

Besides the few things we have learned so far, your next big decision may consist on the type of application you want to create. This is provided as a view. The most fundamental class of the view implementations in the MFC is CView. Because CView is an abstract

除迄今所学的少数内容外，您接下来的重大决定可能在于您想要创建的应用程序类型。这是作为视图提供的。MFC 中视图实现的最基本类是 CView。由于 CView 是一个抽象



类，你无法直接在应用程序中使用它。你有两个主要的替代方案。你可以基于 CView（CView 类本身基于 CWnd）派生自己的类，或者你可以使用 MFC 提供的众多视图类之一。可供你使用的类有：

| 类 | 描述 |
|---|---|
| CEditView | 用于基本文本编辑应用程序 |
| CRichEditView | 允许创建执行文本和段落格式的富文档 |
| CScrollView | 提供水平和垂直滚动视图的能力 |
| CListView | 提供可显示项目列表的视图 |
| CTreeView | 允许显示以树形排列的项目列表 |
| CFormView | 用于创建类似对话框但提供文档/视图功能的视图 |
| CDaoRecordView | 提供类似对话框但用于数据库控件的视图 |
| CCtrlView | 为 CEditView、CListView、CTreeView 和 CRichEditView 提供基类支持 |

随着我们深入学习，将根据需要研究这些类。

一旦你有了框架、文档和视图，就可以创建应用程序，迄今为止我们所学的做法是，通过从 CWinApp 派生一个类并重写 InitInstance() 方法。在 InitInstance() 实现中，你必须让编译器知道如何在应用程序中创建文档。为此，你必须提供一个示例文档，称为模板，它定义了构成特定类型应用程序文档的各个部分。这是通过使用从 CDocTemplate 或其派生类之一声明的指针变量来完成的。

### 5.2 单文档接口 (SDI)

### 5.2.1 概述

单文档接口（Single Document Interface，SDI）一词是指只能向用户呈现一个视图的文档。这意味着应用程序一次不能显示多个文档。如果用户想查看当前应用程序的另一种类型的文档，他或她必须启动应用程序的另一个实例。记事本和写字板是 SDI 应用程序的示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_136_0.png)

### 图 50: 作为 SDI 的记事本

记事本只能用于打开一个文档（例如 HTML 文件），要查看另一个文件，用户要么替换当前文档，要么启动另一份记事本副本。

要创建 SDI，Microsoft Visual C++ 提供了 MFC 向导，它提供了应用程序所需的所有基本功能，包括资源和类。

## 5.2.2 创建单文档接口

如前所述，在创建框架、文档和视图后，你可以通过从 CWinApp 派生一个类并重写虚拟 InitInstance() 成员函数来创建应用程序。在 InitInstance() 中，你必须为你的应用程序类型提供一个模板。这是通过使用 CDocTemplate 类型的对象来完成的。

要创建 SDI，CDocTemplate 类提供了 CSingleDocTemplate 类，用于创建仅提供一个视图的应用程序。因此，你可以声明一个指向 CSingleDocTemplate 的指针变量。使用此指针和 new 运算符，使用 CSingleDocTemplate 构造函数来提供模板。CSingleDocTemplate 构造函数的语法是：

```
CSingleDocTemplate(UINT nIDResource,
CRuntimeClass* pDocClass,
CRuntimeClass* pFrameClass,
CRuntimeClass* pViewClass);
```

CSingleDocTemplate 构造函数需要应用程序资源的通用标识符。我们在第 3 课中看到，可以通过使用 IDR_MAINFRAME 作为应用程序大部分或全部主要资源的通用名称来实现。这作为 nIDResource 参数提供。

第二个参数 pDocClass 是你如前所述从 CDocument 派生的类的名称。

第三个参数 pFrameClass 是你从 CFrameWnd 或其子类之一派生的框架类。

pViewClass 参数可以是 MFC CView 派生类。它也可以是你基于 CView 创建的类。

这些参数中的每一个都必须作为指向 CRuntimeClass 的指针传递。这可以通过使用 RUNTIME_CLASS 宏来处理。其语法是：

```
RUNTIME_CLASS(ClassName);
```

你想要使用的每个类都必须作为 ClassName 参数提供。RUNTIME_CLASS 宏反过来返回一个指向 CRuntimeClass 的指针。要有效地使用 RUNTIME_CLASS 宏，你应该确保（每个）类是使用 DECLARE_DYNAMIC、DECLARE_DYNCREATE 或 DECLARE_SERIAL 宏创建和实现的。

要实际创建应用程序以便向用户显示，CWinApp 类配备了 AddDocTemplate() 方法。因此，在创建模板后，将 CSingleDocTemplate 指针传递给 CWinApp::AddDocTemplate() 方法。其语法是：

```
void AddDocTemplate(CDocTemplate *pTemplate);
```

其他一切都取决于你希望应用程序如何为用户提供有用的体验。

## 实践学习：创建文档/视图应用程序

- 1. 如有必要，启动 Microsoft Visual Studio 或 Visual C++

- 2. 创建一个名为 DocView1 的新空 Win32 应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_137_0.png)

### 图 51: 新建项目 - DocView1

- 3. 单击确定

- 4. 指定你要创建一个空文档：

![](img/8d750926e7c1e0d6ded8725292a4384d_138_0.png)

### 图 52: Win32 应用程序向导 - DocView1

- 5. 单击完成

![](img/8d750926e7c1e0d6ded8725292a4384d_138_1.png)

### 图 53: DocView1 属性页

- 6. 指定你将在共享 DLL 中使用 MFC

- 7. 要创建图标，显示添加资源对话框并单击图标

![](img/8d750926e7c1e0d6ded8725292a4384d_139_0.png)

### 图 54: 添加图标资源

- 8. 单击新建

- 9. 按如下设计 32x32 图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_139_1.png)

### 图 55: 图标设计 - DocView1

- 10. 添加一个 16x16 图标并按如下设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_139_2.png)

### 图 56: 图标设计 - DocView2

- 11. 使用属性窗口，将图标的 ID 更改为 IDR_MAINFRAME

- 12. 显示添加资源对话框并双击菜单

- 13. 将菜单的 ID 从 IDR_MENU1 更改为 IDR_MAINFRAME

- 14. 按如下创建菜单项：

![](img/8d750926e7c1e0d6ded8725292a4384d_140_0.png)

- 15. （如果你使用的是 MSVC 5 或 6，请先关闭菜单和图标窗口。系统会要求你保存资源脚本并接受保存。将其另存为 DocView。然后，在主菜单上，单击“项目” -> “添加到项目” -> “文件...”。选择 DocView.rc 文件并单击确定。

- 16. 添加一个名为 Exercise 的新头文件，并在其中按如下创建必要的类：

```cpp
#include <afxext.h>    // For CEditView
#include "resource.h"

class CExerciseApp : public CWinApp
{
    BOOL InitInstance();
    DECLARE_MESSAGE_MAP()
};

class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    DECLARE_MESSAGE_MAP()
};

class CExerciseDoc : public CDocument
{
    DECLARE_DYNCREATE(CExerciseDoc)
    DECLARE_MESSAGE_MAP()
};

class CExerciseView : public CEditView
{
    DECLARE_DYNCREATE(CExerciseView)
    DECLARE_MESSAGE_MAP()
};
```

- 17. 添加一个名为 Exercise 的新源文件，并在其中按如下实现类：

```cpp
#include <afxwin.h>
#include "Exercise.h"

BEGIN_MESSAGE_MAP(CExerciseApp, CWinApp)
END_MESSAGE_MAP()

BOOL CExerciseApp::InitInstance()
{
    CSingleDocTemplate* pDocTemplate;
    pDocTemplate = new CSingleDocTemplate(
        IDR_MAINFRAME,
        RUNTIME_CLASS(CExerciseDoc),
        RUNTIME_CLASS(CMainFrame),
        RUNTIME_CLASS(CExerciseView));
    AddDocTemplate(pDocTemplate);
```

```cpp
CCommandLineInfo cmdInfo;

// Dispatch commands specified on the command line
if (!ProcessShellCommand(cmdInfo))
    return FALSE;

// The one and only window has been initialized, so show and update it.
m_pMainWnd->ShowWindow(SW_SHOW);
m_pMainWnd->UpdateWindow();

return TRUE;
}
```

```cpp
// -- Frame Map -- //
IMPLEMENT_DYNCREATE(CMainFrame, CFrameWnd)
BEGIN_MESSAGE_MAP(CMainFrame, CFrameWnd)
    ON_WM_CREATE()
END_MESSAGE_MAP()
```

```cpp
// -- Document Map -- //
IMPLEMENT_DYNCREATE(CExerciseDoc, CDocument)
BEGIN_MESSAGE_MAP(CExerciseDoc, CDocument)
END_MESSAGE_MAP()
```

```cpp
// -- View Map -- //
IMPLEMENT_DYNCREATE(CExerciseView, CEditView)
BEGIN_MESSAGE_MAP(CExerciseView, CEditView)
END_MESSAGE_MAP()
```

```cpp
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    // Call the base class to create the window
    if (CFrameWnd::OnCreate(lpCreateStruct) == 0)
        return 0;

    return -1;
}
```

```cpp
CExerciseApp theApp;
```

- 18. 测试应用程序



![](img/8d750926e7c1e0d6ded8725292a4384d_142_0.png)

19. 使用其系统关闭按钮关闭它并返回到 MSVC

### 5.3 SDI 改进

### 5.3.1 SDI 改进：应用程序

为了使您的编程体验更快速高效，框架为应用程序中使用的每个类提供了许多其他功能。

应用程序：本书中我们将创建的程序使用 Microsoft Foundation Classes (MFC) 库的类。MFC 类是在称为 DLL 的各种库中创建的。为了在应用程序中使用 MFC 对象而非非 MFC 对象，必须让编译器知道。这是通过指定您要在共享 DLL 中使用 MFC 来完成的，就像我们迄今所做的那样。此外，如果您希望窗口具有 3-D 外观，请调用 Enable3dControls() 方法。如果您不需要 3D 外观，请调用 Enable3dControlsStatic() 方法。处理此问题的最佳方法是让编译器检查您是否允许在共享 DLL 中使用 MFC，然后告诉编译器执行这两个函数中的哪一个。这是在 InitInstance() 方法中使用 #ifdef 预处理器完成的。示例如下：

```
#include <afxwin.h>

class CSimpleFrame : public CFrameWnd
{
public:
    CSimpleFrame()
    {
        // Create the window's frame
        Create(NULL, "Windows Application");
    }
};

class CSimpleApp : public CWinApp
{
public:
    BOOL InitInstance();
};
```

```
BOOL CSimpleApp::InitInstance()
{
    #ifdef _AFXDLL
        Enable3dControls();
    #else
        Enable3dControlsStatic();
    #endif

    CSimpleFrame *Tester = new CSimpleFrame ();
    m_pMainWnd = Tester;

    Tester->ShowWindow(SW_SHOW);
    Tester->UpdateWindow();

    return TRUE;
}
```

```
CSimpleApp theApp;
```

为了使您的应用程序能够创建新文档，CWinApp 类提供了 OnFileNew() 方法。其语法是：

```
afx_msg void OnFileNew();
```

要使用此方法，请创建标识为 ID_FILE_NEW 的菜单项。您还应该为其创建提示，以便该菜单项可以添加到字符串表中。此菜单项传统上且明显地添加到“文件”菜单中。创建此菜单项后，在应用程序源代码的消息表中，使用 ON_COMMAND() 宏调用 CWinApp::OnFileNew() 方法。操作方法如下：

```
BEGIN_MESSAGE_MAP(CExoApp, CWinApp)
    ON_COMMAND(ID_FILE_NEW, CWinApp::OnFileNew)
END_MESSAGE_MAP()
```

CWinApp 还为应用程序提供轻松打开文档的功能。这是使用 OnFileOpen() 方法完成的。同样，它还可以帮助打印文档。以下是摘要：

| 菜单 ID | CWinApp 消息映射 |
|---|---|
| ID_FILE_NEW | ON_COMMAND(ID_FILE_NEW, CWinApp::OnFileNew) |
| ID_FILE_OPEN | ON_COMMAND(ID_FILE_OPEN, CWinApp::OnFileOpen) |
| ID_FILE_PRINT_SETUP | ON_COMMAND(ID_FILE_PRINT_SETUP, CWinApp::OnFilePrintSetup) |

当用户关闭应用程序时，您可能需要执行的最后一项任务之一是检查显示的文档是否为“脏”，即自上次访问以来文档是否已更改。为帮助您完成此操作，只需创建一个标识为 ID_APP_EXIT 的菜单项并相应设置标题，例如我们在之前的实践学习部分中创建的“退出”菜单。为菜单项添加提示始终很有帮助。

这些命令消息在 CWinApp 类中实现，对您的应用程序很有帮助。如果它们的行为无法实现您的目标，您可以编写这些菜单项的自定义实现。

反复使用应用程序时，用户有时可能希望打开上次访问的文档，或者至少查看应用程序中最近打开的文档列表。为提供此功能，请创建名为 ID_FILE_MRU_FILE1 的菜单项，并将其提示设置为诸如“最近文件”之类的字符串。此菜单项通常添加到“文件”菜单中“退出”或“退出”项的上方。最近文件的实际列表存储在随应用程序附带的 INI 文件中。为使此列表可用，您必须在 InitInstance() 方法中调用 CWinApp 类的 LoadStdProfileSettings() 方法。此方法的语法是：

```
void LoadStdProfileSettings(UINT nMaxMRU = _AFX_MRU_COUNT);
```

默认情况下，这允许列表最多显示四个文档名称。此方法接受一个参数，即列表中要显示的文档名称数量。如果您不希望使用默认值 4，请按喜好指定 nMaxMRU 值。

### 实践学习：改进应用程序

- 1. 要为应用程序提供新功能，在资源视图中，将“退出”菜单项的标识符更改为 ID_APP_EXIT，并将其提示设置为“退出应用程序”

- 2. 在“文件”下添加以下菜单项：

![](img/8d750926e7c1e0d6ded8725292a4384d_144_0.png)

| 标题 | ID | 提示 |
| :--- | :--- | :--- |
| &新建...\n&打开...\n&Ctrl+O | ID_FILE_NEW | 创建新文档 |
| | ID_FILE_OPEN | 打开现有文档 |
| 打印设置... | ID_FILE_PRINT_SETUP | 更改打印机和打印选项 |
| - | | |
| 最近文件 | ID_FILE_MRU_FILE1 | 打开此文件 |
| - | | |
| &退出 | ID_APP_EXIT | 退出应用程序；提示保存文档 |

- 3. 为允许应用程序处理文档，请按以下方式更改 InitInstance() 实现：

```
BEGIN_MESSAGE_MAP(CExerciseApp, CWinApp)
ON_COMMAND(ID_FILE_NEW, CWinApp::OnFileNew)
ON_COMMAND(ID_FILE_OPEN, CWinApp::OnFileOpen)
ON_COMMAND(ID_FILE_PRINT_SETUP, CWinApp::OnFilePrintSetup)
END_MESSAGE_MAP()
```

```
BOOL CExerciseApp::InitInstance()
{
#ifdef _AFXDLL
	Enable3dControls();
#else
	Enable3dControlsStatic();
#endif

LoadStdProfileSettings(6);

CSingleDocTemplate* pDocTemplate;
pDocTemplate = new CSingleDocTemplate(
	IDR_MAINFRAME,
	RUNTIME_CLASS(CExerciseDoc),
	RUNTIME_CLASS(CMainFrame),
	RUNTIME_CLASS(CExerciseView));
AddDocTemplate(pDocTemplate);

CCmdLineInfo cmdInfo;
// Dispatch commands specified on the command line
if (!ProcessShellCommand(cmdInfo))
	return FALSE;

m_pMainWnd->ShowWindow(m_nCmdShow);
m_pMainWnd->UpdateWindow();

return TRUE;
}
```

- 4. 测试应用程序并单击各个菜单项

### 5.3.2 SDI 改进：文档

文档实际上是保存文件内容的对象。基于此角色，验证新文件的创建或保存正在保存的文件是它的职责。为执行这些任务和其他任务，CDocument 类提供了各种方法，您可以方便地将其添加到应用程序中，或添加并自定义其行为。

如前所述，为了为用户提供创建新文档的便捷方式，您可以添加 ID_FILE_NEW 菜单标识符，并在 InitInstance() 方法中将其连接到应用程序类。单击此菜单项仅允许启动操作，作为文件内容基础的文档必须知晓并验证此操作。当用户决定创建新文档，或者应用程序打开并即将创建新文档时，您可能希望确保不存在现有文档，或者您可能希望删除现有文档。为处理此问题，CDocument 类提供了虚拟 OnNewDocument() 方法。其语法是：

```
`virtual BOOL OnNewDocument();`
```

当即将创建新文件时，会调用此方法来启动它。如果一切顺利且文件已创建，OnNewDocument() 方法返回 TRUE。如果文件无法初始化，此方法返回 FALSE 或 0。此方法（实际上表现得像一个事件）不会创建新文件。它在即将创建新文件时启动，允许您使其发生或阻止新文件的创建。

新文件创建后，显示为空。此类文档称为“干净”。

我们之前还看到，为了帮助用户打开现有文档，您可以创建标识为 ID_FILE_OPEN 的菜单项，并在 InitInstance() 方法中将其与 CWinApp::OnFileOpen() 方法关联。同样，此菜单项仅提供执行操作的便捷方式。它使文档可供应用程序使用，而非文档本身。一旦用户发起打开现有文件的操作，您可能希望检查文档不仅存在，而且可以打开，并使其内容可供用户使用。此工作可以由 CDocument 类的 OnOpenDocument() 虚拟方法处理。其语法是：

```
virtual BOOL OnOpenDocument(LPCTSTR lpszPathName);
```

此方法通常是由用户在主菜单中单击“文件” -> “打开...”而产生的，表示希望打开文件。启动此操作时，OnOpenDocument() 方法将文件路径作为 lpszPathName 参数检索。如果路径有效，即文件存在，则可以在文件打开之前对其进行检查或执行最后一刻的任务。例如，您可以使用此方法来决定文件内容将如何由文档显示或处理。您还可以使用它来防止用户打开任何文件，或完全防止用户打开任何文件。您还可以使用此方法允许用户打开您的 CDocument 派生类不希望的文件类型。

如果用户已打开现有文件但尚未（还）更改文档中的任何内容，则该文件也称为“干净”。正如我们最终将学到的，有些文件可以更改，有些不允许修改。如果文档允许用户更改，则用户可以根据需要对其进行操作，包括添加、删除或移动项目。一旦用户更改了文档中的任何内容，该文件就称为“脏”。您可能希望跟踪此类更改，以便最终知道文档是否需要保存。为帮助您完成此操作，CDocument 类提供了 SetModifiedFlag() 方法。其语法是：

```
void SetModifiedFlag(BOOL bModified = TRUE);
```

要将文档标记为“干净”或“脏”，请调用 SetModifiedFlag() 方法。如果将 bModified 参数传递为 TRUE，则表示文档已更改。由于 TRUE 常量是其默认值，您也可以简单地调用该方法，即 SetModifiedFlag()。要指定文档为“干净”，请将参数传递为 FALSE。您可以在判断必要时随时调用此方法。例如，如果用户在处理文档时保存了文档但又进行了另一项更改，则在刚保存时可以将其标记为“干净”，如果用户再次更改任何内容，则将其标记为“脏”。随时可以使用 CDocument::IsModified() 方法检查文档是“脏”还是“干净”。其语法是：

```
BOOL IsModified();
```

此方法只需检查文档，以了解自上次访问以来是否已修改。如果文档已修改，此方法将返回 TRUE。如果文档为“干净”，则返回 FALSE。

用户可以对文档执行的另一项操作是将其以电子方式发送给电子邮件收件人。为允许用户将当前文档作为电子邮件附件发送，用户的计算机上必须先安装电子邮件客户端（例如 MS Outlook）。因此，添加一个标识为 ID_FILE_SEND_MAIL 的菜单项。然后，在文档实现的消息表中，添加以下两个宏：



```
BEGIN_MESSAGE_MAP(CTestDoc, CDocument)
ON_COMMAND(ID_FILE_SEND_MAIL, OnFileSendMail)
ON_UPDATE_COMMAND_UI(ID_FILE_SEND_MAIL, OnUpdateFileSendMail)
END_MESSAGE_MAP
```

当用户使用完文档后，需要将其关闭，这可以通过单击系统关闭按钮或使用主菜单（文件 > 退出）来完成。如果用户单击系统关闭按钮，应用程序需要关闭框架。此时，文档将调用 OnCloseDocument() 方法。其语法是：

```
virtual void OnCloseDocument();
```

您可以使用此方法（它实际上表现为一个事件）来决定在关闭框架之前执行什么操作。

当用户决定关闭应用程序时，文档类会检查文件以了解文件是否为“脏”状态。如果文件是脏的，您可能希望询问用户是否保存文档。如前面使用 ID_APP_EXIT 预配置菜单所见，框架可以为您检查此设置。另外，在使用文件时，用户可能希望保存它。如果用户正在处理从驱动器打开的文档，文档可能会在后台立即保存。如果用户正在处理全新文档并决定保存它，您可能需要先检查这是否可行以及为了保存文档需要执行什么操作。

为了帮助用户保存文档，您可以创建一个菜单项。使用文档/视图架构，在 IDR_MAINFRAME 通用资源名称中添加标识符为 ID_FILE_SAVE 的菜单项。就这么简单。此菜单通常位于“文件”菜单下，标题为 &Save。

如果用户希望使用不同的名称和/或不同的位置保存文档，这通常通过从主菜单单击“文件” -> “另存为...”来完成，请创建标识符为 ID_FILE_SAVE_AS 的菜单项。此菜单项通常放置在“文件”主菜单的“保存”下方。如果用户正在处理新文档（之前未保存过），或者用户正在处理标记为只读的文档，或者用户在处理完新文档后决定关闭应用程序，并且用户决定保存文档，则该操作将启动“文件” > “另存为”操作。

当用户决定保存文档时，如果文档是脏的，将向用户显示一个消息框以供决策。如果用户决定保存文档，CDocument 类提供 OnSaveDocument() 方法来验证该操作。此方法的语法是：

```
virtual BOOL OnSaveDocument(LPCTSTR lpszPathName);
```

要保存文档，用户必须指定文档的存放位置。这是通过 lpszPathName 参数传达的。实际上，正如其名称所示，此方法不用于保存文档。它允许您验证保存文档的操作或意愿。例如，如果用户在主菜单上单击“文件” -> “保存”，或者用户正在尝试关闭一个脏文档，您可以使用此方法来检查正在发生的情况或拒绝保存文件。

序列化是将数据存储到驱动器的能力。因此，要实际保存文件，CObject 类为其子类提供 Serialize() 方法。要存储文件的数据，其信息由名为 CArchive 的类持有。在保存文件时，CArchive 对象作为引用传递给 Serialize 方法，该方法会修改其值。

CArchive 用于保存当前文档或打开现有文档。为处理每种情况，它使用两个方法（ReadObject() 和 WriteObject()）。这些方法实际上是使用提取运算符（>> 和 <<）实现的。每当需要在应用程序中执行序列化时，向文档类添加一个名为 Serialize() 的方法，并向其传递 CArchive 对象引用。此方法的语法是：

```
virtual void Serialize(CArchive& ar);
```

此方法的实现可能取决于文档。

## 实践学习：改进文档

- 1. 在资源视图中，在“文件”菜单下添加以下菜单项：

![](img/8d750926e7c1e0d6ded8725292a4384d_148_0.png)

| 标题 | ID | 提示 |
|---|---|---|
| &新建...\Ctrl+N | ID_FILE_NEW | 创建新文档 |
| &打开...\Ctrl+O | ID_FILE_OPEN | 打开现有文档 |
| &&保存(\Ctrl+S | ID_FILE_SAVE | 保存当前文档 |
| 保存 &另存... | ID_FILE_SAVE_AS | 使用新名称或位置保存当前文档 |
| - | | |
| 打印设置... | ID_FILE_PRINT_SETUP | 更改打印机和打印选项 |
| - | | |
| 最近文件 | ID_FILE_MRU_FILE1 | 打开此文件 |
| - | | |
| 退出(&X) | ID_APP_EXIT | 退出应用程序；提示保存文档 |

- 2. 要使用 CDocument 方法，在头文件中，按如下方式向文档添加 OnNewDocument() 函数：

```
class CExerciseDoc : public CDocument
{
DECLARE_DYNCREATE(CExerciseDoc)
virtual BOOL OnNewDocument();
DECLARE_MESSAGE_MAP()
};
```

- 3. 在源文件中，按如下方式实现该方法：

```
BOOL CExerciseDoc::OnNewDocument()
{
    return CDocument::OnNewDocument();
}

CExerciseApp theApp;
```

- 4. 测试应用程序。更改空文件的内容并保存它
- 5. 关闭应用程序并返回到 MSVC。

## 5.3.3 SDI 改进：框架

CWnd::OnCreate() 方法用于创建窗口，通常旨在使用其默认配置的功能来执行此操作。因此，当应用程序显示时，您希望在框架上显示的任何内容，都可以在创建应用程序时完成。因此，框架通常用于创建和显示工具栏、对话栏和状态栏。

创建框架后，如果您想要修改其上的某些内容，可以在创建后但向用户显示之前进行修改。为此，可以使用 CWnd 类的 PreCreateWindow() 方法。其语法是：

```
virtual void PreCreateWindow(CREATESTRUCT& cs);
```

此方法接受 CREATESTRUCT 类的引用，对其进行修改并带有新特性地返回。例如，您可以使用此方法从标题栏中删除最小化和最大化系统按钮，如下所示：

```
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    cs.style &= ~(WS_MAXIMIZEBOX | WS_MINIMIZEBOX);
    return CFrameWnd::PreCreateWindow(cs);
}
```

## 实践学习：改进框架

- 1. 要使用 CWnd::PreCreateWindow() 虚方法，在头文件中按如下方式声明它：

```
class CMainFrame : public CFrameWnd
{
    DECLARE_DYNCREATE(CMainFrame)
    afx_msg int OnCreate(LPCREATESTRUCT lpCreateStruct);
    virtual BOOL PreCreateWindow(CREATESTRUCT& cs);
    DECLARE_MESSAGE_MAP()
};
```

- 2. 要修改启动时窗口的尺寸，按如下方式实现该方法：

```
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
 // cs.style &= ~(WS_MAXIMIZEBOX | WS_MINIMIZEBOX);
 cs.cx = 450; // Change the width
 cs.cy = 390; // Change the height
 return CFrameWnd::PreCreateWindow(cs);
}
```

- 3. 测试应用程序并返回到 MSVC

## 5.3.4 SDI 改进：视图

如前所述，保存文件数据的对象是文档，即 CDocument 类型的对象。为了使用户能够查看此文档，在您的视图派生类中，应声明一个指向文档类的指针。使用的语法是：

```
CDocument* GetDocument() const;
```

实现此方法时，只需要求应用程序返回应用程序中使用的文档类的指针。这可以通过将全局 m_pDocument 变量强制转换为您的文档类来完成：

```
CExerciseDoc* CExerciseView::GetDocument()
{
    return (CExerciseDoc*)m_pDocument;
}
```

您可以在视图类中使用此 GetDocument() 方法来访问文档。例如，视图类可以访问该类的内容

如果要允许用户打印文档，可以添加标识符为 ID_FILE_PRINT 的菜单项。然后，在视图类的消息表中，使用 ON_COMMAND 宏将其与派生类的视图父类关联。可以使用相同的方法允许用户预览文档。此操作的标识符称为 ID_FILE_PRINT_PREVIEW。

### 5.4 多文档界面 (MDI)

### 5.4.1 概述

如果用户可以在不关闭应用程序的情况下在应用程序中打开多个文档，则该应用程序称为多文档界面（MDI）。为提供此功能，应用程序提供充当计算机程序主框架的父框架。在此框架内，应用程序允许创建各自使用自己的框架的视图，从而使其彼此不同。以下是显示为经典 MDI 应用程序的 Microsoft Word 97：



使用 MDI 应用程序时，用户可以创建一个文档，在第一个文档仍然显示时打开另一个，甚至可以创建新文档或打开更多文档。文档沿 3D 坐标系统的 Z 轴堆叠。MDI 文档有两种显示方式。如果一个文档被最大化，则所有文档都被最大化。在这种情况下，应用程序的主菜单会在其右侧显示系统按钮，从而创建两组系统按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_151_1.png)

如果没有文档被最大化，每个文档可以处于两种状态之一：最小化或还原。虽然子文档受限于主框架的边框内，但如果文档被最小化或变为最小化，它会在主框架内显示其按钮。如果文档未被最小化，它会以其原始大小或用户指定的大小显示在主框架内。

用户访问 MDI 中不同文档的主要方式有两种。如果它们被最大化（请记住，如果用户最大化一个文档，其他所有文档也会被最大化），主框架的菜单（在本书中我们始终称其为主菜单）有一个名为 Window 的项目。当访问 Window 菜单项时，它会显示当前打开的文档列表。用户随后可以从该列表中选择：

![](img/8d750926e7c1e0d6ded8725292a4384d_152_1.png)

父框架和子框架的分离允许用户关闭一个子文档或所有文档。这仍然会保留应用程序的主框架，但用户不能将其用作文档。不过，主框架允许用户创建新文档或打开现有文档。

## 5.4.2 创建多文档界面

我们已经提到，MDI 是由一个父框架和至少一个子框架组成的应用程序。因此，要创建 MDI，因为它需要自己的框架，你应首先创建一组共享名为 IDR_MAINFRAME 的公共名称的资源对象。一个基本应用程序应包含一个图标和一个菜单。图标可以按你喜欢的任何方式设计，建议创建一个包含 32x32 和 16x16 版本的图标。由于菜单仅在没有文档可用时使用，它应提供不处理文档的功能。它应允许用户创建新文档、打开现有文档以及退出应用程序。这样的菜单可以包含以下项目：

![](img/8d750926e7c1e0d6ded8725292a4384d_153_0.png)

与第 3 课（我们学习资源时）所做的一样，这两个资源足以创建一个应用程序，因为你可以调用 CFrameWnd::LoadFrame() 方法。要为多文档界面创建框架，必须将你的框架类从 CMDIFrameWnd 派生：

```cpp
BOOL CExercise1App::InitInstance()
{
    // Create a frame for the window
    CMainFrame* pMainFrame = new CMainFrame;
    if (pMainFrame->LoadFrame(IDR_MAINFRAME))
        return FALSE;
    m_pMainWnd = pMainFrame;

    CCommandLineInfo cmdInfo;

    // Dispatch commands specified on the command line
    if (!ProcessShellCommand(cmdInfo))
        return FALSE;

    pMainFrame->ShowWindow(m_nCmdShow);
    pMainFrame->UpdateWindow();

    return TRUE;
}
```

上述代码仅允许为父窗口创建窗口框架。要允许用户通过你的 MDI 与计算机交互，你必须为文档提供一个模板。子文档必须有自己的框架，与父框架不同。要提供此框架，你有两种主要选择。你可以直接使用 CMDIChildWnd 类，也可以从 CMDIChildWnd 派生你自己的类：

```cpp
class CChildFrame : public CMDIChildWnd
{
 DECLARE_DYNCREATE(CChildFrame)

 DECLARE_MESSAGE_MAP()
};
```

与单文档界面应用程序不同，要创建多文档界面 (MDI) 应用程序，你使用 CMultiDocTemplate 类，它与 CSingleDocTemplate 类一样，都派生自 CDocTemplate。因此，你必须使用 new 运算符声明一个指向 CMultiDocTemplate 的指针变量，然后使用其构造函数来初始化模板。CMultiDocTemplate 构造函数的语法是：

```cpp
CMultiDocTemplate(UINT nIDResource,
 CRuntimeClass* pDocClass,
 CRuntimeClass* pFrameClass,
 CRuntimeClass* pViewClass);
```

要使文档与父文档不同，你必须创建一组共享除 IDR_MAINFRAME 以外的公共名称的其他资源。你应该创建的最基本资源是菜单和图标。MDI 应用程序有两种主要类型。

一种应用程序可能只使用某一特定类别的文档，例如仅基于文本的文档。由于基于文本的文档可以包括 ASCII 文本文件、富文本文档 (RTF)、HTML 文件、基于脚本的文档 (JavaScript、VBScript、Perl、PHP 等) 等，因此此类应用程序可以配置为仅打开该类型的文档。要创建此类 MDI 应用程序，在你使用的 CMultiDocTemplate 对象的构造函数中，指定一个 CView 派生类（CEditView、CListView 等）或你从 CView 或其子类之一派生的自己的类。以下是一个示例：

```cpp
BOOL CMultiEditApp::InitInstance()
{
    CMultiDocTemplate* pDocEdit;
    pDocEdit = new CMultiDocTemplate(
        IDR_EDITTYPE,
        RUNTIME_CLASS(CMultiEditDoc),
        RUNTIME_CLASS(CChildFrame),
        RUNTIME_CLASS(CEditView));
    AddDocTemplate(pDocEdit);

    // create main MDI Frame window
    CMainFrame* pMainFrame = new CMainFrame;
    if (!pMainFrame->LoadFrame(IDR_MAINFRAME))
        return FALSE;
    m_pMainWnd = pMainFrame;

    CCommandLineInfo cmdInfo;

    // Dispatch commands specified on the command line
    if (!ProcessShellCommand(cmdInfo))
    {
        return FALSE;
    }
    pMainFrame->ShowWindow(m_nCmdShow);
    pMainFrame->UpdateWindow();

    return TRUE;
}
```

在这种情况下，用户可以创建和/或打开计算机内存允许的尽可能多的文本文件。

你可以创建的另一种 MDI 应用程序将允许用户创建或打开多种类型的文档。要提供此功能，你必须为每种类型的文档指定一个模板。同样，你可以使用多种技术。你可以要求用户在应用程序启动时选择他想要创建的文档类型：

![](img/8d750926e7c1e0d6ded8725292a4384d_155_0.png)

为此，你可以为每种类型的文档创建一个模板，为每个模板使用 CDocMultiDocTemplate 构造函数：

```cpp
BOOL CMultiEdit1App::InitInstance()
{
    CMultiDocTemplate* pDocEdit;
    pDocEdit = new CMultiDocTemplate(
        IDR_EDITTYPE,
        RUNTIME_CLASS(CMultiEditDoc),
        RUNTIME_CLASS(CChildFrame),
        RUNTIME_CLASS(CEditView));
    AddDocTemplate(pDocEdit);

    CMultiDocTemplate* pDocForm;
    pDocForm = new CMultiDocTemplate(
        IDR_FORMTYPE,
        RUNTIME_CLASS(CMultiEditDoc),
        RUNTIME_CLASS(CChildFrame),
        RUNTIME_CLASS(CEmplRecords));
    AddDocTemplate(pDocForm);

    // create main MDI Frame window
    CMainFrame* pMainFrame = new CMainFrame;
    if (!pMainFrame->LoadFrame(IDR_MAINFRAME))
        return FALSE;
    m_pMainWnd = pMainFrame;

    CCommandLineInfo cmdInfo;

    // Dispatch commands specified on the command line
    if (!ProcessShellCommand(cmdInfo))
    {
        return FALSE;
    }
    pMainFrame->ShowWindow(m_nCmdShow);
    pMainFrame->UpdateWindow();

    return TRUE;
}
```

你还可以在应用程序启动时显示一个空主框架，并让用户从主菜单中根据可用类型创建文档。以下是 Borland Image Editor 中的此类菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_156_0.png)

如你所见，创建 MDI 不一定太困难，但可能比 SDI 涉及更多步骤。因此，每当我们需要 MDI 时，除非另有说明，否则我们将使用 AppWizard。

## 5.4.3 Visual C++ AppWizard

Microsoft Visual C++ 提供各种向导来协助你执行某些任务。特别是，要创建应用程序，它提供 AppWizard。AppWizard 提供一系列方便的逐步选择，用于创建各种类型的应用程序，例如 SDI 或 MDI（它提供许多其他应用程序选项）。

## 5.5 AppWizard





## 5.5.1 使用 AppWizard 创建 SDI

要获取创建单文档界面应用程序的帮助，可以使用 Visual C++ AppWizard。具体操作如下：在“新建项目”对话框（MSVC .Net）或“新建”对话框的“项目”属性页（MSVC）中，选择 MFC 应用程序或 MFC AppWizard (exe)，指定名称和位置，然后单击“确定”。在下一个对话框中，必须将应用程序类型指定为“单文档”。你必须做出的决定之一是指定要创建的应用程序的视图，即必须选择 CView 或其子类之一作为基类，然后单击“完成”。MFC 的 AppWizard 提供了各种选项，以尽可能完整地创建一个起始应用程序。我们将在需要时查看这些选项。

## 实践学习：创建 SDI

- 1. 要创建新应用程序，显示“新建”或“新建项目”对话框
- 2. 选择 MFC 应用程序或 MFC AppWizard (exe)
- 3. 将应用程序名称指定为 SDI1

![](img/8d750926e7c1e0d6ded8725292a4384d_157_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_157_1.png)

- 4. 单击“确定”

- 5. 将应用程序类型指定为“单文档”：

![](img/8d750926e7c1e0d6ded8725292a4384d_158_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_158_1.png)

- 6. 将基类指定为 CEditView

![](img/8d750926e7c1e0d6ded8725292a4384d_159_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_159_1.png)

- 7. 单击“完成”
- 8. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_160_0.png)

- 9. 关闭窗口并返回到 MSVC

从现在起，当要求你创建 SDI 时，请参阅本节。

## 5.5.2 使用 AppWizard 创建 MDI

为了减少创建 MDI 所涉及的工作量，可以使用 MFC 的 AppWizard。具体操作如下：在 MFC AppWizard 中，选择“多文档”单选按钮。

如果要创建使用单一文档类型的应用程序，请选择所需的基类。

如果要创建 Windows 资源管理器类型的应用程序，应选择“单文档”应用程序类型，并将项目样式选择为 Windows 资源管理器。然后，在“生成的类”部分或 MFC AppWizard 步骤 6 中，为左侧框架指定一个类，为右侧框架指定另一个基类。一个经典示例是左侧窗格使用 TreeView 类，右侧使用 CListView 类。

如果已创建 SDI，可以通过向应用程序添加 CView 派生类将其更改为多视图应用程序。例如，在 MSVC 6 中，如果你已创建基于树视图的 SDI，并希望为右侧框架创建第二个视图作为窗体，则在类视图中右键单击第一个节点，然后单击“新建窗体”。

![](img/8d750926e7c1e0d6ded8725292a4384d_162_0.png)

## 第 6 章：图形设备接口

- 图形设备接口简介
- 绘图过程
- GDI 线条和形状

### 6.1 图形设备接口简介

### 6.1.1 设备上下文

假设你想画一个橙子。你可以捡起一块石头，在某个地方开始画画。如果你在地板上画，下一场雨很可能会把你的杰作冲走。如果你在别人的墙上画，你可能会面临诉讼。尽管如此，你意识到，除了双手和想象力之外，绘画至少需要两样东西：一个用于绘画的平台和一个用于绘画的工具。

事实上，在工作室绘画和在计算机上绘画有所不同。在现实生活中绘画时，最常见的平台可能是一张纸。然后，你需要一支笔来展示你作品的演变过程。由于一支笔只能拥有或使用一种颜色，具体取决于你的目标，一支笔可能不够，在这种情况下，你最终会拥有相当多的笔。由于人的手有时不够稳定，如果你想画直线，可能需要一把直尺。其他一些工具也可以帮助你更快地绘制几何图形。

设备上下文是统一名称下的一切。它是一个乐团，是绘制所需事物的集合。它包括你绘制的平台、平台的尺寸、你绘图的方向和其他变化、你在平台上绘制所需的工具、颜色，以及各种其他可以完善你想象力的配件。

使用计算机时，你当然无法将工具放在桌面上以便按需使用。为了帮助在 Windows 操作系统上进行绘图，Microsoft 创建了图形设备接口，缩写为 GDI。它是一组类、函数、变量和常量，将你在应用程序上绘图所需的全部或大部分内容归为一组。GDI 作为名为 Gdi.dll 的库提供，并已安装在你的计算机上。

### 6.1.2 获取设备上下文

如前所述，要进行绘图，你至少需要两样东西：一个平台和一个工具。平台允许你知道你正在绘制什么类型的对象以及如何在其上绘制。在 Windows 应用程序中，你通过创建设备上下文来获取此平台。

设备上下文实际上是一个完整的类，它提供执行工作所需的绘图工具。例如，它提供用于选择绘图时使用的工具的函数。它还提供用于绘制文本、线条、形状等的函数。要选择要绘制的平台，即创建设备上下文，MFC 提供了各种类：

CDC：这是 MFC 中用于绘图的最基本类。它提供执行基本绘图步骤所用的所有主要函数。要使用此类，首先从它声明一个变量。然后调用 BeginPaint() 函数，使用 PAINTSTRUCT 类初始化该变量。变量初始化后，你可以使用它进行绘图。使用设备上下文后，调用 EndPaint() 函数来终止绘图。

CPaintDC：与 CDC 对象不同，CPaintDC 在声明 CPaintDC 变量时，会通过调用 BeginPaint() 函数固有地初始化其绘图。使用此类绘图结束后，它会调用 EndPaint() 来终止绘图。

CClientDC：当你想要在窗口的客户区绘图时使用此类。

CMetaFileDC：此类用于创建 Windows 元文件。

## 6.2 绘图过程

### 6.2.1 获取设备上下文

要使用设备上下文进行绘图，必须首先声明 CDC 类的变量。可以按如下方式执行：

```cpp
CDC dc;
```

为此，CView 类提供了一个虚拟成员函数，可用于在程序中执行绘图任务。提供的方法是 OnDraw()，其语法如下：

```cpp
void OnDraw(CDC* pDC) = 0;
```

这意味着每个从 CView 派生的类都必须提供此方法的自己的实现。如果你使用 AppWizard 创建应用程序并选择 CView 派生的基类，AppWizard 会为你定义 OnDraw() 的基本实现。对于基于 CView 的应用程序，这可以是执行大量绘图的好地方。

如你所见，OnDraw() 方法传递一个指向 CDC 的指针。这允许你将 pDC 指针用作变量，并使用它在视图对象上绘图。

声明 CDC 变量或将其作为函数参数接收，会为你提供一个可用的设备上下文 (DC)。此 DC 使用一些默认对象（例如用于绘制最基本点或线条的笔）来初始化绘图。

### 6.2.2 启动设备上下文的形状

为了跟踪各种绘图，设备上下文使用一个坐标系，其原点 (0, 0) 位于桌面左上角：

![](img/8d750926e7c1e0d6ded8725292a4384d_165_0.png)

屏幕上定位的任何内容都基于此原点。此坐标系可以使用水平和垂直测量来获取对象的位置。水平测量基于从原点向右移动的 x 轴：垂直测量使用从原点向下移动的 y 轴：




![](img/8d750926e7c1e0d6ded8725292a4384d_166_0.png)

这意味着，如果您开始绘制某物（例如一条线），它将从原点开始，并一直延伸到您希望它停止的位置。

## 实践学习：开始绘图

启动 Microsoft Visual C++，创建一个名为 GDII 的基于 CView 类的单文档应用程序

## 6.3 GDI 线条和图形

### 6.3.1 线条

线条是两个点的连接。这意味着一条线有起点和终点：

![](img/8d750926e7c1e0d6ded8725292a4384d_167_0.png)

起点和终点是两个不同的点，可以是 POINT、CPoint，或者是 POINT 和 CPoint 值的混合。在现实生活中，绘图前，您应该确定从哪里开始。为帮助您实现这一点，CDC 类提供了 MoveTo() 方法。它有两个版本，如下所示：

```
CPoint MoveTo(int x, int y);
CPoint MoveTo(POINT point);
```

绘图的原点指定为 CPoint 值。您可以将其水平和垂直度量分别作为 x 和 y 提供，也可以将其作为 POINT 或 CPoint 值传递。

要结束线条，请使用 CDC::LineTo() 方法。它有两个版本，声明如下：

```
BOOL LineTo(int x, int y);
BOOL LineTo(POINT point);
```

线条的终点可以通过其水平度量（x）和垂直度量（y）来定义。它也可以作为 POINT 或 CPoint 值提供。线条的最后一个点不属于线条本身。线条在到达该点之前就结束了。

下面是一个示例，绘制一条从坐标 (10, 22) 开始、到 (155, 64) 结束的线条：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->MoveTo(10, 22);
    pDC->LineTo(155, 64);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_168_0.png)

我们已经提到，CDC::MoveTo() 方法用于设置线条的起始位置。使用 LineTo() 时，线条将从 MoveTo() 点开始，一直到 LineTo() 终点。只要您不调用 MoveTo()，任何后续对 LineTo() 的调用都会从上一个 LineTo() 点绘制到新的 LineTo() 点。您可以利用 LineTo() 方法的这一特性来绘制各种线条。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->MoveTo(60, 20);
    pDC->LineTo(60, 122);
    pDC->LineTo(264, 122);
    pDC->LineTo(60, 20);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_168_1.png)

## 实践学习：绘制线条

访问您视图类的 OnPaint 事件，并按如下方式实现：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint( 50, 50), CPoint(670, 50),
                    CPoint(670, 310), CPoint(490, 310),
                    CPoint(490, 390), CPoint(220, 390),
                    CPoint(220, 310), CPoint( 50, 310),
                    CPoint( 50, 50 ) };

    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);
    // Do not call CView::OnPaint() for painting messages
}
```

测试应用程序

### 6.3.2 多段线

多段线是一系列连接的线条。这些线条存储在 POINT 或 CPoint 值的数组中。要绘制多段线，请使用 CDC::Polyline() 方法。其语法如下：

```
BOOL Polyline(LPPOINT lpPoints, int nCount);
```

lpPoints 参数是一个点数组，可以是 POINT 或 CPoint 类型。nCount 参数指定数组的成员数量。执行时，编译器将起始点移动到 lpPoints[0]。第一条线从 lpPoints[0] 绘制到 lpPoints[1]，如下所示：

```
void CExoView::OnDraw(CDC* pDC)
{
   CPoint Pt[] = { CPoint(60, 20), CPoint(60, 122) };
   pDC->MoveTo(Pt[0]);
   pDC->LineTo(Pt[1]);
}
```

要绘制多段线，必须至少有两个点。如果定义了超过两个点，则第一条线之后的每条线都将从前一个点绘制到下一个点，直到包含所有点。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
   CPoint Pt[7];
   Pt[0] = CPoint(20, 50);
   Pt[1] = CPoint(180, 50);
   Pt[2] = CPoint(180, 20);
   Pt[3] = CPoint(230, 70);
   Pt[4] = CPoint(180, 120);
   Pt[5] = CPoint(180, 90);
   Pt[6] = CPoint(20, 90);
   pDC->Polyline(Pt, 7);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_170_0.png)

除了 Polyline() 方法外，CDC 类还提供了 PolylineTo() 成员函数。其语法如下：

```
BOOL PolylineTo(const POINT* lpPoints, int nCount);
```

lpPoints 参数是 POINT 或 CPoint 对象数组的名称。nCount 参数指定图形中将包含的点数。下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[7];

    Pt[0] = CPoint(20, 50);
    Pt[1] = CPoint(180, 50);
    Pt[2] = CPoint(180, 20);
    Pt[3] = CPoint(230, 70);
    Pt[4] = CPoint(180, 120);
    Pt[5] = CPoint(180, 90);
    Pt[6] = CPoint(20, 90);

    pDC->PolylineTo(Pt, 7);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_171_0.png)

尽管 Polyline() 方法从 lpPoints[0] 开始绘制第一条线，但 PolylineTo() 成员函数不控制第一条线的起点。与 LineTo() 方法一样，它只是开始绘制，这意味着它从原点 (0, 0) 开始。出于此原因，如果您想控制 PolylineTo() 绘图的起点，可以使用 MoveTo() 方法：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[7];
    Pt[0] = CPoint(20, 50);
    Pt[1] = CPoint(180, 50);
    Pt[2] = CPoint(180, 20);
    Pt[3] = CPoint(230, 70);
    Pt[4] = CPoint(180, 120);
    Pt[5] = CPoint(180, 90);
    Pt[6] = CPoint(20, 90);
    pDC->MoveTo(20, 30);
    pDC->PolylineTo(Pt, 7);
    pDC->LineTo(20, 110);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_171_1.png)

## 实践学习：绘制多段线

要绘制多段线，请按如下方式更改事件：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint( 50, 50), CPoint(670, 50),
        CPoint(670, 310), CPoint(490, 310),
        CPoint(490, 390), CPoint(220, 390),
        CPoint(220, 310), CPoint( 50, 310),
        CPoint( 50, 50) };

    CPoint PtLine[] = { CPoint( 55, 55), CPoint(665, 55),
        CPoint(665, 305), CPoint(485, 305),
        CPoint(485, 385), CPoint(225, 385),
        CPoint(225, 305), CPoint( 55, 305),
        CPoint(55, 55) };

    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);

    dc.Polyline(PtLine, 9); // Do not call CView::OnPaint() for painting messages
}
```

测试应用程序

### 6.3.3 多段线组

上面的多段线各自被用作单个实体。也就是说，多段线是线条的组合。如果您想在一步中绘制多个多段线，可以使用 CDC::PolyPolyline() 方法。按定义，PolyPolyline() 成员函数用于绘制一系列多段线。其语法如下：

```
BOOL PolyPolyline(const POINT* lpPoints, const DWORD* lpPolyPoints, int nCount);
```

与上面的 PolyLine() 方法类似，lpPoints 参数是 POINT 或 CPoint 值的数组。PolyPolyline() 方法需要知道您要绘制多少条多段线。每条多段线都将使用 lpPoints 值中的点，但在创建点数组时，值必须是递增的。这意味着 PolyPolyline() 不会随机访问它们的值。它将依次检索第一个点、第二个点、第三个点，等等。因此，您的首要职责是决定一条多段线从哪里开始、在哪里结束。好消息（当然这取决于您如何看待）是，多段线不会从上一条线结束的地方开始。每条多段线都有自己的起点和终点。

与 Polyline() 不同，在这里，nCount 参数实际上是您要绘制的形状数量，而不是点数（请记住，每条多段线“知道”或控制其起点和终点）。

lpPolyPoints 参数是一个正整数（unsigned long）数组。该数组的每个成员指定其对应多段线将拥有的顶点（线条）数量。例如，假设您想绘制 M，接着是 L，接着是 Z。字母 M 有 4 条线，但您需要 5 个点来绘制它。字母 L 有 2 条线，您需要 3 个点来绘制它。字母 Z 有 3 条线，因此需要 4 个点来绘制它。您可以将这组线条存储在定义为 { 5, 3, 4 } 的数组中。

下面是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[15];
    DWORD lpPts[] = { 4, 4, 7 };

    // Left Triangle
    Pt[0] = Pt[3] = CPoint(50, 20);
    Pt[1] = CPoint(20, 60);
    Pt[2] = CPoint(80, 60);

    // Second Triangle
    Pt[4] = Pt[7] = CPoint(70, 20);
    Pt[5] = CPoint(100, 60);
    Pt[6] = CPoint(130, 20);

    // Hexagon
    Pt[8] = Pt[14] = CPoint(145, 20);
    Pt[9] = CPoint(130, 40);
    Pt[10] = CPoint(145, 60);
    Pt[11] = CPoint(165, 60);
    Pt[12] = CPoint(180, 40);
    Pt[13] = CPoint(165, 20);

    pDC->PolyPolyline(Pt, lpPts, 3);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_173_0.png)






## 6.3.4 多边形

到目前为止我们使用的折线是通过定义第一条线的起点和最后一条线的终点来绘制的，这两个极端点之间没有关系或连接。多边形是一条封闭的折线。换句话说，它是一条定义使得最后一条线的终点连接到第一条线的起点的折线。

要绘制多边形，可以使用 CDC::Polygon() 方法。其语法是：

```
BOOL Polygon(LPPOINT lpPoints, int nCount);
```

此成员函数使用与 Polyline() 方法相同类型的参数。唯一的区别在于线条组合的绘制方式。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[7];
    Pt[0] = CPoint(20, 50);
    Pt[1] = CPoint(180, 50);
    Pt[2] = CPoint(180, 20);
    Pt[3] = CPoint(230, 70);
    Pt[4] = CPoint(180, 120);
    Pt[5] = CPoint(180, 90);
    Pt[6] = CPoint(20, 90);
    pDC->Polygon(Pt, 7);
}
```

### 实践学习：绘制多边形

要绘制一些多边形，请按以下方式修改程序：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    // TODO: Add your message handler code here
    CPoint PtLine[] = { CPoint(50, 50), CPoint(670, 50),
    CPoint(670, 310), CPoint(490, 310),
    CPoint(490, 390), CPoint(220, 390),
    CPoint(220, 310), CPoint(50, 310),
    CPoint(50, 50) };
    CPoint Bedroom1[] = { CPoint(55, 55), CPoint(175, 55),
    CPoint(175, 145), CPoint(55, 145) };
    CPoint Closets[] = { CPoint(55, 150), CPoint(145, 150),
    CPoint(145, 205), CPoint(55, 205) };
    CPoint Bedroom2[] = { CPoint(55, 210), CPoint(160, 210),
    CPoint(160, 305), CPoint(55, 305) };
    dc.MoveTo(PtLine[0]);
    dc.LineTo(PtLine[1]);
    dc.LineTo(PtLine[2]);
    dc.LineTo(PtLine[3]);
    dc.LineTo(PtLine[4]);
    dc.LineTo(PtLine[5]);
    dc.LineTo(PtLine[6]);
    dc.LineTo(PtLine[7]);
    dc.LineTo(PtLine[8]);

    dc.Polygon(Bedroom1, 4);
    dc.Polygon(Closets, 4);
    dc.Polygon(Bedroom2, 4);
}
// Do not call CView::OnPaint() for painting messages
```

测试应用程序并返回到 MSVC

## 6.3.5 多个多边形

如果要绘制多个多边形，可以使用 CDC::PolyPolygon() 方法，其语法是：

```
BOOL PolyPolygon(LPPOINT lpPoints, LPINT lpPolyCounts, int nCount);
```

与 Polygon() 方法类似，lpPoints 参数是 POINT 或 CPoint 值的数组。PolyPolygon() 方法需要知道您将绘制多少个多边形。每个多边形都使用 lpPoints 值中的点，但在创建点数组时，值必须是递增的。这意味着 PolyPolygon() 不会随机访问 lpPoints 的值。每个多边形都有自己的点集。

与 Polygon() 不同，PolyPolygon() 的 nCount 参数是您要绘制的多边形数量，而不是点的数量。

lpPolyCounts 参数是一个整数数组。该数组的每个成员指定其多边形将具有的顶点（线条）数量。

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[12];
    int lpPts[] = { 3, 3, 3, 3 };

    // Top Triangle
    Pt[0] = CPoint(125, 10);
    Pt[1] = CPoint(95, 70);
    Pt[2] = CPoint(155, 70);

    // Left Triangle
    Pt[3] = CPoint(80, 80);
    Pt[4] = CPoint(20, 110);
    Pt[5] = CPoint(80, 140);

    // Bottom Triangle
    Pt[6] = CPoint(95, 155);
    Pt[7] = CPoint(125, 215);
    Pt[8] = CPoint(155, 155);

    // Right Triangle
    Pt[9] = CPoint(170, 80);
    Pt[10] = CPoint(170, 140);
    Pt[11] = CPoint(230, 110);

    pDC->PolyPolygon(Pt, lpPts, 4);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_176_0.png)

## 6.3.6 矩形和正方形

矩形是由四条边组成四个直角的几何图形。与线条一样，要绘制矩形，必须定义其起始位置和结束位置。这可以如下说明：

![](img/8d750926e7c1e0d6ded8725292a4384d_176_1.png)

矩形的绘制通常从定义为 (X1, Y1) 的点开始，并在另一个点 (X2, Y2) 结束。

要绘制矩形，可以使用 CDC::Rectangle() 方法。其语法是：

```
BOOL Rectangle(int x1, int y1, int x2, int y2);
```

如图和公式所示，矩形从坐标 (x1, y1) 延伸到 (x2, y2)。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Rectangle(20, 20, 226, 144);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_177_0.png)

绘制矩形时，如果 x2 的值小于 x1 的值，则 x2 坐标将标记图形的左侧起始位置。如果 y2 坐标低于 y1，也适用此情况。

要绘制矩形，也可以使用 RECT 或 CRect 对象。使用的语法是：

```
BOOL Rectangle(LPCRECT lprc);
```

在这种情况下，必须先定义一个 RECT 或 CRect 值，并将其作为指针传递给 Rectangle() 方法。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(328, 125, 48, 25);
    pDC->Rectangle(&Recto);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_178_0.png)

正方形是四边相等的矩形。因此，要绘制正方形，在指定 Rectangle() 方法的参数时，请确保 |x1 - x2| = |y1 - y2|。

### 实践学习：绘制矩形

## 6.3.7 带边框的矩形

CDC 类提供了另一个可用于绘制矩形的成员函数。这次您可以控制矩形边框的绘制方式。所使用的方法称为 DrawEdge，其语法是：

```
BOOL DrawEdge(LPRECT lpRect, UINT nEdge, UINT nFlags);
```

lpRect 参数作为指向 RECT 或 CRect 的指针传递，即要绘制的矩形。

nEdge 值指定矩形边框内部和外部的绘制方式。它可以是以下常量的组合：

| 值 | 说明 |
| --- | --- |
| BDR_RAISEDINNER | 内部边框将凸起 |
| BDR_SUNKENINNER | 内部边框将凹陷 |
| BDR_RAISEDOUTER | 外部边框将凸起 |
| BDR_SUNKENOUTER | 外部边框将凹陷 |

这些值可以使用按位 OR 运算符组合。另一方面，您可以改用以下常量：

| 值 | 用途 |
| --- | --- |
| EDGE_DUMP | BDR_RAISEDOUTER \| BDR_SUNKENINNER |
| EDGE_ETCHED | BDR_SUNKENOUTER \| BDR_RAISEDINNER |
| EDGE_RAISED | BDR_RAISEDOUTER \| BDR_RAISEDINNER |
| EDGE_SUNKEN | BDR_SUNKENOUTER \| BDR_SUNKENINNER |

nFlags 值指定将绘制哪些边。它可以具有以下值之一：

| 值 | 说明 |
| --- | --- |
| BF_RECT | 将绘制整个矩形 |
| BF_TOP | 仅绘制顶部边 |
| BF_LEFT | 仅绘制左侧边 |
| BF_BOTTOM | 仅绘制底部边 |
| BF_RIGHT | 仅绘制右侧边 |
| BF_TOPLEFT | 将绘制顶部和左侧边 |
| BF_BOTTOMLEFT | 将绘制底部和左侧边 |
| BF_TOPRIGHT | 将绘制顶部和右侧边 |
| BF_BOTTOMRIGHT | 将绘制底部和右侧边 |
| BF_DIAGONAL_ENDBOTTOMLEFT | 将从右上角到左下角绘制一条对角线 |
| BF_DIAGONAL_ENDBOTTOMRIGHT | 将从左上角到右下角绘制一条对角线 |
| BF_DIAGONAL_ENDTOPLEFT | 将从右下角到左上角绘制一条对角线 |
| BF_DIAGONAL_ENDTOPRIGHT | 将从左下角到右上角绘制一条对角线 |

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(20, 20, 225, 115);
    pDC->DrawEdge(&Recto, BDR_RAISEDOUTER | BDR_SUNKENINNER, BF_RECT);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_179_0.png)

## 6.3.8 椭圆和圆形

![](img/8d750926e7c1e0d6ded8725292a4384d_180_0.png)

椭圆是一条封闭的连续线，其点的位置使得两个正好相对的点到中心点的距离完全相同。它可以如下说明：

由于椭圆可以放入矩形中，在 GDI 编程中，椭圆是相对于其所适配的矩形来定义的。因此，要绘制椭圆，需指定其矩形角点。使用的语法是：

```
BOOL Ellipse(int x1, int y1, int x2, int y2);
```

此方法的参数与 Rectangle() 方法的参数起相同的作用：

![](img/8d750926e7c1e0d6ded8725292a4384d_180_1.png)

以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Ellipse(20, 20, 226, 144);
}
```





![](img/8d750926e7c1e0d6ded8725292a4384d_181_0.png)

像矩形一样，您可以使用能容纳椭圆的 RECT 或 CRect 对象来绘制椭圆。使用的语法如下：

```
BOOL Ellipse(LPCRECT lpRect);
```

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(328, 125, 48, 25);
    pDC->Ellipse(&Recto);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_181_1.png)

圆是一个椭圆，其所有点到中心点的距离相同。

实践学习：绘制椭圆

## 6.3.9 圆角矩形和圆角正方形

如果矩形的角不是直角而是圆角，则该矩形可视为圆角矩形。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_182_0.png)

要绘制此类矩形，可以使用 CDC::RoundRect() 方法。其语法如下：

```
BOOL RoundRect(int x1, int y1, int x2, int y2, int x3, int y3);
BOOL RoundRect(LPCRECT lpRect, POINT point);
```

执行此成员函数时，矩形将从 (x1, y1) 点绘制到 (x2, y2) 点。角将由一个椭圆圆角化，该椭圆的宽度为 x3，高度为 x3。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->RoundRect(20, 20, 275, 188, 42, 38);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_183_0.png)

圆角正方形是角被圆角化的正方形。

实践学习：绘制圆角矩形

## 6.3.10 扇形

扇形是椭圆的一部分，由两条从椭圆中心延伸到椭圆各一侧的直线所界定。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_183_1.png)

要绘制扇形，可以使用 CDC::Pie() 方法，其语法如下：

```
BOOL Pie(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4);
BOOL Pie(LPCRECT lpRect, POINT ptStart, POINT ptEnd);
```

(x1, y1) 点决定表示扇形的椭圆所在矩形的左上角。(x2, y2) 点是该矩形的右下角。

这两点也可以组合在一个 RECT 或 CRect 变量中，并作为 lpRect 值传递。

(x3, y3) 点（也可以作为 lpStart 参数的 POINT 或 CPoint 提供）指定扇形的起始角，默认方向为逆时针。

(x4, y4) 点（或 ptEnd 参数）指定扇形的终点。

为了完成扇形，将从 (x3, y3) 到中心以及从中心到 (x4, y4) 点绘制直线。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Pie(40, 20, 226, 144, 155, 32, 202, 115);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_184_0.png)

## 6.3.11 圆弧

圆弧是椭圆的一部分或一段，即圆弧是不完整的椭圆。因为圆弧必须符合椭圆的形状，它被定义为能放入矩形内，并可如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_184_1.png)

要绘制圆弧，可以使用 CDC::Arc() 方法，其语法如下：

```
BOOL Arc(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4);
```

除了圆弧所在矩形的左边界 (x1, y1) 和右边界 (x2, y2) 之外，圆弧还必须指定其起点和终点。这些附加点设置为图形的 (x3, y3) 和 (x4, y4) 点。基于此，上述圆弧可如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_185_0.png)

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Arc(20, 20, 226, 144, 202, 115, 105, 32);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_185_1.png)

也可以使用圆弧所在矩形的位置和大小来绘制圆弧。此类矩形可以作为 RECT 或 CRect 对象传递给 Arc() 方法。在这种情况下，必须将圆弧的起点和终点定义为两个 POINT 或 CPoint 值。使用的语法如下：

```
BOOL Arc(LPCRECT lpRect, POINT ptStart, POINT ptEnd);
```

下面的示例产生与上述相同的结果：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(20, 20, 226, 144);
    CPoint Pt1(202, 115);
    CPoint Pt2(105, 32);
    pDC->Arc(Recto, Pt1, Pt2);
}
```

除了 Arc() 方法之外，CDC 类还提供用于绘制圆弧的 ArcTo() 成员函数。它也有以下两种语法：

```
BOOL ArcTo(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4);
BOOL ArcTo(LPCRECT lpRect, POINT ptStart, POINT ptEnd);
```

此方法使用与 Arc() 相同的参数。区别在于，虽然 Arc() 从 (x3, y3) 开始绘制，但 ArcTo() 本身不控制绘制起点。它引用当前点，这与 LineTo()（以及 PolyLineTo()）方法完全相同。因此，如果要指定绘制起点，可以在 ArcTo() 之前调用 CDC::MoveTo()。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(20, 20, 226, 144);
    CPoint Pt1(202, 115);
    CPoint Pt2(105, 32);

    pDC->MoveTo(207, 155);
    pDC->ArcTo(Recto, Pt1, Pt2);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_186_0.png)

## 6.3.12 圆弧的方向

下面是我们之前通过调用 Arc() 绘制的圆弧：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Arc(20, 20, 226, 144, 202, 115, 105, 32);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_187_0.png)

您可能会好奇，为什么圆弧被绘制在穿过椭圆中心的垂直线右侧而不是左侧。这是因为圆弧的绘制是从右到左或从下到上进行的，方向与时钟相反。这称为逆时针方向。为了控制这种方向，CDC 类配备了 SetArcDirection() 方法。其语法如下：

```
int SetArcDirection(int nArcDirection);
```

此方法指定 Arc() 方法应从起点到终点遵循的方向。作为 nArcDirection 传递的参数控制此方向。它可以具有以下值：

| 值 | 方向 |
| :--- | :--- |
| AD_CLOCKWISE | 按顺时针方向绘制图形 |
| AD_COUNTERCLOCKWISE | 按逆时针方向绘制图形 |

方向的默认值为 AD_COUNTERCLOCKWISE。因此，如果未指定方向，将使用此值。下面的示例使用与上述相同的值，但方向不同：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->SetArcDirection(AD_CLOCKWISE);

    pDC->Arc(20, 20, 226, 144, 202, 115, 105, 32);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_188_0.png)

在调用 SetArcDirection() 并更改先前方向后，所有绘图都将使用新方向通过 Arc() 或 ArcTo() 绘制圆弧以及其他图形（如弦、椭圆、扇形和矩形）。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->SetArcDirection(AD_COUNTERCLOCKWISE);

    pDC->Arc(20, 20, 226, 144, 202, 115, 105, 32);

    pDC->Arc(10, 10, 250, 155, 240, 85, 24, 48);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_188_1.png)

如果要更改方向，必须使用所需值调用 SetArcDirection()。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->SetArcDirection(AD_COUNTERCLOCKWISE);

    pDC->Arc(20, 20, 226, 144, 202, 115, 105, 32);

    pDC->SetArcDirection(AD_CLOCKWISE);
    pDC->Arc(10, 10, 250, 155, 240, 85, 24, 48);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_189_0.png)

随时可以查找当前使用的方向。这是通过调用 GetArcDirection() 方法完成的。其语法如下：

```
int GetArcDirection() const;
```

此方法将当前圆弧方向作为 AD_CLOCKWISE 或 AD_COUNTERCLOCKWISE 返回。

## 6.3.13 角度圆弧

您可以（也）使用 CDC::AngleArc() 方法绘制圆弧。其语法如下：

```
BOOL AngleArc(int x, int y, int nRadius, float fStartAngle, float fSweepAngle);
```

此成员函数绘制一条连线和一个圆弧。圆弧基于圆而不是椭圆。这意味着圆弧位于正方形内而不是矩形内。作为圆弧基础的圆由其中心位于 C(x, y) 且半径为 nRadius 定义。圆弧从 fStartAngle 角度开始。该角度基于 x 轴且必须为正。也就是说，它必须在 0° 到 360° 之间。如果要指定低于 x 轴的角度，例如 -15°，请使用 360°-15°=345°。最后一个参数 fSweepAngle 是圆弧覆盖的角度区域。

AngleArc() 方法不控制绘制起点。这意味着它从原点开始，除非之前的 MoveTo() 调用指定了绘制的起点。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->MoveTo(52, 28);
    pDC->AngleArc(120, 45, 142, 345, -65);
}
```





## 6.3.14 弦

目前为止我们绘制的弧被视为开放图形，因为它们由一条有起点和终点的线组成（与圆或矩形不同，圆或矩形没有起点和终点）。弦是一条两端由直线连接的弧。换句话说，弦是一条从一侧到另一侧被直线分割的椭圆：

![](img/8d750926e7c1e0d6ded8725292a4384d_190_1.png)

要绘制弦，可以使用 CDC::Chord() 方法。其定义如下：

```
BOOL Chord(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4);
BOOL Chord(LPRECT lpRect, POINT ptStart, POINT ptEnd);
```

x1、y1、x2 和 y2 是圆弦所在矩形的坐标。该矩形也可以定义为 RECT 或 CRect 值。

这些 x3 和 y3 坐标指定包含弦的弧的起点。这些坐标也可以定义为 ptStart 参数。

也可以定义为 ptEnd 的 x4 和 y4 指定弧的终点。

要完成弦，将从 (x3, y3) 到 (x4, y4) 绘制一条直线。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    pDC->Chord(20, 20, 226, 144, 202, 115, 105, 32);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_191_0.png)

## 6.3.15 贝塞尔曲线

贝塞尔线是一种严格基于一组点数量而非椭圆的弧。贝塞尔曲线至少使用四个点进行绘制。四点贝塞尔线可如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_191_1.png)

要绘制这条线（四个点），编译器将从第一个点绘制到第四个点的一条曲线。然后，它会通过将每条中间（半中心）边分别靠近第二个点和第三个点来弯曲曲线，当然不会触碰这两个点。例如，上述贝塞尔曲线可以使用以下四个点绘制：

![](img/8d750926e7c1e0d6ded8725292a4384d_192_0.png)

PolyBezier()：要绘制贝塞尔曲线，CDC 提供了 PolyBezier() 方法。其语法为：

```
BOOL PolyBezier(const POINT* lpPoints, int nCount);
```

lpPoints 参数是 POINT 或 CPoint 值的数组。nCount 参数指定用于绘制线条的点数。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[4] = { CPoint(20, 12), CPoint(88, 246),
                     CPoint(364, 192), CPoint(250, 48) };

    pDC->PolyBezier(Pt, 4);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_192_1.png)

同样，您可以绘制一系列复杂的后续线条。这是通过向数组添加参考点来完成的。为此，您必须每次添加三个点。在根据前四个点绘制第一条曲线后，要绘制下一条线，函数将使用第四个点作为起点。由于贝塞尔线需要 4 个点，您必须再添加三个点。您可以继续每次添加三个点来绘制贝塞尔曲线。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[] = {CPoint(20, 12), CPoint(88, 246),
                   CPoint(364, 192), CPoint(250, 48),
                   CPoint(175, 38), CPoint(388, 192), CPoint(145, 125) };

    pDC->PolyBezier(Pt, 7);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_193_0.png)

**PolyBezierTo()**：CDC::PolyBezier() 方法至少需要四个点来绘制其曲线。这是因为它需要知道从哪里开始绘制。控制曲线起始位置的另一种方法是使用 CDC::PolyBezierTo() 方法。其语法为：

```
BOOL PolyBezierTo(const POINT* lpPoints, int nCount);
```

PolyBezierTo() 方法绘制一条贝塞尔曲线。其第一个参数是指向 POINT 或 CPoint 值数组的指针。此成员函数至少需要三个点。它从当前线开始绘制到第三个点。如果您未指定当前线，它将考虑原点 (0, 0)。第一条和第二条线用于控制曲线。nCount 参数是将被考虑的点数。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CPoint Pt[] = { CPoint(320, 120), CPoint(88, 246), CPoint(364, 122) };

    pDC->PolyBezierTo(Pt, 3);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_194_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_196_0.png)

## 第 7 章：GDI 附件和工具

- 颜色
- 使用颜色绘图
- 位图
- 字体
- 画笔
- 画刷

### 7.1 颜色

### 7.1.1 概述

颜色是增强对象美观外观的最基本对象之一。颜色是添加到对象上的非空间对象，用于修改其某些视觉方面。MFC 库结合 Win32 API 提供了各种操作，您可以利用这些操作来充分发挥颜色的各种方面。

创建颜色使用三个数值。每个值均为 8 位。第一个数称为红色。第二个称为绿色。第三个称为蓝色：

| 颜色 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| 红色 | | | | | | | | |
| 绿色 | | | | | | | | |
| 蓝色 | | | | | | | | |

转换为十进制后，每个数字将产生：

```
2^7 + 2^6 + 2^5 + 2^4 + 2^3 + 2^2 + 2^1 + 2^0
= 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1
= 255
```

因此，在十进制系统中，每个数字的值范围可以是 0 到 255。这三个数字组合起来产生一个单一数字，如下所示：

| 颜色值 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 蓝色 | 蓝色 | 蓝色 | 蓝色 | 蓝色 | 蓝色 | 蓝色 | 蓝色 | 绿色 | 绿色 | 绿色 | 绿色 | 绿色 | 绿色 | 绿色 | 绿色 | 绿色 | 红色 | 红色 | 红色 | 红色 | 红色 | 红色 | 红色 | 红色 |

转换为十进制后，该数字的值为 255 * 255 * 255 = 16581375。这意味着我们可以拥有大约 1600 万种可用颜色。脑海中浮现的问题是：我们如何使用这些颜色，以产生何种效果。

您的计算机显示器具有一个表面，类似于一系列微小的水平线和垂直线。一条水平线与一条垂直线的交点称为像素。该像素保存、承载或显示一种颜色。

![](img/8d750926e7c1e0d6ded8725292a4384d_198_0.png)

由于相互靠近的像素具有不同的颜色，效果是一种奇妙的扭曲，创造出美观的图像。正是通过改变像素的颜色，您才能产生图片和其他图形中看到的颜色变化效果。

### 7.1.2 作为数据类型的颜色

Microsoft Windows 认为颜色是一个 32 位数值。因此，颜色实际上是 32 位的组合：

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 | 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |

最高有效字节（左字节）的位保留给操作系统内部使用，且必须设置为 0。基于此，每种颜色由其红色、绿色和蓝色值的组合来表征。

当三个数字都具有最低值（即 0）时，颜色称为黑色。当数字处于最高值（即 255）时，颜色称为白色。并非所有颜色组合都有名称。事实上，在 MS Windows 编程中，名称非常有限。因此，颜色很少按名称称呼，通常名称取决于使用者。尽管如此，仍有大多数人认识的流行名称。示例包括黑色、白色、红色、绿色、蓝色、黄色。除黑色和白色外，每种颜色都可以有不同的变体。例如，当三个数字具有相同的值但既不是 0 也不是 255 时，当有超过 250 种可能组合时，该颜色称为灰色。有时该组合称为银色（每个值为 192）或灰色（值=128）。

用于表征颜色的 32 位数值在 Microsoft Windows 编程中由 COLORREF 数据类型定义。它可用于声明颜色值。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
}
```





```
COLORREF NewColor;
}
```

声明此类变量时或之后，可以使用 32 位十进制值对其进行初始化。
示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    COLORREF NewColor = 16711935;
}
```

虽然上述数字（16711935）是合法的颜色值，但它并没有太多含义。要创建颜色值，Win32 API 提供了 RGB 宏。其语法是：

```
COLORREF RGB(BYTE byRed, BYTE byGreen, BYTE byBlue);
```

RGB 宏的行为类似于函数，允许您传递三个用逗号分隔的数值。每个值必须在 0 到 255 之间。因此，上述初始化可以按以下方式完成：

```
void CExoView::OnDraw(CDC* pDC)
{
    COLORREF NewColor = RGB(255, 0, 255);
}
```

无论颜色是通过 32 位整数初始化还是使用 RGB 宏，如果您想获取颜色的红、绿、蓝值，可以使用 GetRValue()、GetGValue() 或 GetBValue() 宏来提取每个值。这些宏的语法是：

```
BYTE GetRValue(DWORD rgb);
BYTE GetGValue(DWORD rgb);
BYTE GetBValue(DWORD rgb);
```

每个宏都以 32 位值作为参数 arg。GetRValue() 宏返回 rgb 数字的红色值。GetGValue() 宏返回 rgb 数字的绿色值。GetBValue() 宏返回 rgb 数字的蓝色值。

### 7.1.3 调色板

设备独立性是指应用程序能够在无论绘图在哪个设备上执行的情况下，绘制其预期的图形、文本、形状和显示颜色。处理此问题的一种方法是在操作系统级别管理颜色，以便 Microsoft Windows 可以选择正确的颜色来渲染对象或其部分。在某些情况下，设备（如显示器或打印机）可能需要处理其被要求执行的任务的着色细节。

调色板是设备可以显示的颜色列表。例如，某个设备可能只能处理两种颜色；黑白打印机就是这种情况。另一个设备可能能够使用更多颜色。为了控制这种情况，Microsoft Windows 会跟踪计算机上安装的每个设备的调色板。

调色板有两种类型。默认调色板是操作系统在设备上使用的颜色列表，除非收到其他通知。默认情况下通常有 20 种保留颜色。逻辑调色板是应用程序为特定设备上下文创建的调色板。

## 7.2 使用颜色绘图

### 7.2.1 为像素着色

如上所述，像素是保存颜色的实际对象。尽管它非常小，但您可以访问像素并更改其颜色。像素存储在 [x][y] 值的数组中。事实上，当您尝试访问像素时，系统会要求您为其提供颜色。要更改像素的颜色，可以调用 CDC::SetPixel() 方法。其语法是：

```
COLORREF SetPixel(int x, int y, COLORREF crColor);
COLORREF SetPixel(POINT point, COLORREF crColor);
```

您要访问的像素由其 x 和 y 坐标定义，也可以将 POINT 或 CPoint 对象作为 point 参数来指定。您要指定的颜色是 crColor 参数。

### 7.2.2 带 3-D 效果的矩形

使用颜色，您可以绘制带有 3-D 效果的矩形。为此，CDC 类提供了 Draw3dRect() 方法。其语法是：

```
void Draw3dRect(LPCRECT lpRect,
COLORREF crlTopLeft, COLORREF crlBottomRight);
void Draw3dRect(int x, int y, int cx, int cy,
COLORREF crlTopLeft, COLORREF crlBottomRight);
```

要绘制的矩形可以通过 x、y、cx 和 cy 参数提供其位置和大小。您也可以将其作为指向 RECT 或 CRect 的指针传递给 lpRect 参数。为矩形的顶部和左侧指定颜色作为 crlTopLeft 参数。crlBottomRight 参数保存矩形右侧和底部的颜色。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
 pDC->Draw3dRect(20, 24, 238, 108, RGB(192, 192, 192), RGB(128, 128, 128));
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_201_0.png)

### 7.2.3 绘制文本

默认情况下，CDC 类能够使用预选字体（称为系统字体）绘制文本。要绘制文本，可以使用 CDC::TextOut() 方法。其语法是：

```
virtual BOOL TextOut(int x, int y, LPCTSTR lpszString, int nCount);
```

要使用此方法，必须指定文本的起始位置。该位置从 (0, 0) 原点向右（x）和向下（y）确定。要显示的文本是 lpszString。nCount 值是文本的长度。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->TextOut(50, 42, "Johnny Carson", 13);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_201_1.png)

如果要控制绘制文本所使用的颜色，请使用 CDC::SetTextColor() 方法，其语法是：

```
virtual COLORREF SetTextColor(COLORREF crColor);
```

参数可以作为 COLORREF 变量提供，也可以通过调用 RGB 宏提供。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);
}
```

正如您将在后续关于设备上下文的内容中了解到的，一旦更改了其某个特征，它将保持不变，直到您再次更改它。这类似于拿起勺子开始吃饭。只要您在吃饭，就只能使用那把勺子。如果您想切肉，必须将手中的勺子换成刀。同样，如果您更改了文本颜色并绘制多行文本，所有文本都将使用相同的颜色。如果您想使用不同的颜色，必须再次调用 SetTextColor() 方法来更改颜色。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);

    pDC->SetTextColor(RGB(12, 25, 255));
    pDC->TextOut(50, 80, "The once king of late-night", 27);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_202_0.png)

如果要突出显示文本（即更改其背景），可以调用 CDC::SetBkColor() 方法。其语法是：

```
virtual COLORREF SetBkColor(COLORREF crColor);
```

必须将要使用的颜色作为 crColor 参数提供。如果此方法成功，它会更改接下来要绘制的文本的背景，并返回之前的背景颜色，您可以在以后恢复它。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetTextColor(RGB(255, 25, 2));
    pDC->TextOut(50, 42, "Johnny Carson", 13);

    pDC->SetBkColor(RGB(0, 0, 128));
    pDC->SetTextColor(RGB(128, 255, 255));
    pDC->TextOut(50, 60, "The once king of late-night", 27);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_203_0.png)

如果要了解绘制对象上应用的背景颜色，可以调用 CDC::GetBkColor() 方法。其语法是：

```
COLORREF GetBkColor() const;
```

此成员函数返回用于突出显示文本的颜色（如果文本被突出显示）。文本的突出显示实际上由 CDC::SetBkMode() 方法控制，其语法是：

```
int SetBkMode(int nBkMode);
```

此方法指定是否应用背景颜色。这是由 nBkMode 参数设置的。它可以有两个值之一。如果它是：

- **OPAQUE**: 背景将使用 crColor 值绘制
- **TRANSPARENT**: 不会绘制背景

如果要了解绘制对象应用了什么背景模式，可以调用 CDC::GetBkMode() 方法。其声明如下：

```
int GetBkMode() const;
```

您还可以绘制文本并将其包含在（彩色）矩形中。这可以使用 CDC::ExtTextOut() 方法完成。其语法是：

```
virtual BOOL ExtTextOut(int x, int y, UINT nOptions, LPCRECT lpRect,
LPCTSTR lpszString, UINT nCount, LPINT lpDxWidths);
```

x 和 y 值指定要绘制的文本的第一个字符的位置。
nOptions 参数包含一个常量，用于确定如何绘制矩形。
它可以是：


ETO_OPAQUE: 在这种情况下，由 SetBkColor() 设置的颜色将用于填充矩形。
ETO_CLIPPED: 仅会使用先前由 SetBkColor() 指定的颜色来突出显示文本。

lpRect 是将在文本后绘制的 RECT 或 CRect 矩形。
lpszString 值是要绘制的文本。
nCount 是 lpszString 的字符数。
lpDxWidths 参数是一个整数数组，指定每两个字符之间将使用的空格数量。除非您知道自己在做什么，否则请将此参数设置为 0，在这种情况下，将使用用于分隔字符的常规空格。

示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
	CDC* pDoc = GetDocument();
	ASSERT_VALID(pDoc);

	pDC->SetTextColor(RGB(25, 55, 200));
	pDC->SetBkColor(RGB(128, 255, 255));
	pDC->ExtTextOut(50, 42, ETO_OPAQUE, CRect(20, 288, 128, 42), "Johnny Carson", 13, NULL);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_204_0.png)

## 7.3 位图

### 7.3.1 简介

位图是一系列按地图排列的点（位），当组合在一起时，它们会生成一张图片，该图片可以写入、从中复制、重新排列、更改、操作或作为计算机文件存储。位图用于在图形应用程序、文字处理器、数据库文件或观众演示文稿中显示图片。为了在显示器或打印机等设备上显示其产品，位图持有一些属性并遵循一组规则。

根据位图可以显示的颜色数量，位图有多种类型。首先，位图可以是单色的，在这种情况下每个像素对应 1 位。位图也可以是彩色的。位图可以显示的颜色数量等于 2 的位/像素次方。例如，一个简单的位图仅使用 4 位/像素或 4 bpp，只能处理 2^4 = 16 种颜色。一个需要 8 bpp 的更高级位图可以处理 2^8 = 256 种颜色。位图分为两类，用于控制其在设备上显示的可用性。

设备无关位图 (DIB) 是设计为可加载到任何应用程序或在任何设备上显示并产生相同视觉效果的位图。为了实现这一点，此类位图包含一个颜色表，用于描述在显示位图时位图的颜色应如何应用于像素。DIB 的特性由 BITMAPINFO 结构定义。

设备相关位图 (DDB) 是根据 BITMAP 结构的尺寸创建的位图。

### 7.3.2 位图创建

与其他 GDI 工具不同，创建位图通常涉及更多步骤。例如，您可能希望创建一个位图以在窗口上显示。您可以创建另一个位图来绘制几何区域，在这种情况下，位图将用作画笔。

在将位图作为 GDI 对象创建之前，您首先应该有一个位图。您可以通过定义无符号十六进制数组来实现这一点。此类位图可用于画笔。

要创建和操作位图，MFC 库提供了 CBitmap 类。此类的使用取决于您想要创建的位图类型以及您想如何使用该位图。使用位图的一种方法是在窗口上显示图片。为此，您必须首先有一个图片资源。虽然内置于 Microsoft Visual C++ 的图像编辑器旨在帮助处理常规应用程序资源，但它在处理显示超过 16 种颜色的位图时存在问题。所采用的补救措施是导入您想要使用的位图。一旦您的位图准备就绪，请调用 CBitmap::LoadBitmap() 方法。其语法为：

```cpp
BOOL LoadBitmap(UINT nIDResource);
BOOL LoadBitmap(LPCTSTR lpszResourceName);
```

第一个版本将您想要使用的位图的标识符作为参数。如果位图按其名称识别，您可以使用此方法的第二个版本并提供 lpszResourceName 参数。

在选择新创建的位图对象之前，请分配一块计算机内存来保存位图，然后可以将其复制到实际设备。此工作可由 CDC::CreateCompatibleDC() 方法处理。其语法为：

```cpp
virtual BOOL CreateCompatibleDC(CDC* pDC);
```

此方法采用设备上下文的指针。如果成功，它返回 TRUE 或非零值。如果不成功，它返回 FALSE 或 0。

### 实践学习：加载位图

- 1. 启动新项目并将其命名为 Bitmap1
- 2. 将其创建为基于 CView 的单文档应用程序
- 3. 在类视图中，展开所有内容并访问 CMainFrame::PreCreateWindow() 方法
- 4. 将其代码更改如下：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;

    // The new width of the window's frame
    cs.cx = 480;
    // The new height of the window's frame
    cs.cy = 490;
    // Remove the Untitled thing
    cs.style &= ~FWS_ADDTOTITLE;

    return TRUE;
}
```

- 5. 在资源视图中，显示字符串表并将 IDR_MAINFRAME Caption 更改为 **电话上的女士\n\nBitmap1\n\nBitmap1.Document\n\n位图文档**
- 6. 右键单击任何文件夹并单击 Import...
- 7. 在 Import Resource 对话框中，将 Files of Type 更改为 All Files，并在 Look In 组合框中将文件夹更改为存放本书随附练习的文件夹。
- 8. 选择 lady.bmp

![](img/8d750926e7c1e0d6ded8725292a4384d_206_0.png)

- 9. 单击 Import。位图导入后，您可能会收到一个消息框，单击 OK
- 10. 右键单击新的 IDB_BITMAP1 资源并单击 Properties

- 11. 将其 ID 更改为 IDB_LADY
- 12. 为 CBitmap1View 类添加 WM_PAINT 消息的消息处理程序，并按如下方式实现：

```cpp
void CBitmap1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CBitmap BmpLady;
    CDC MemDCLady;

    // Load the bitmap from the resource
    BmpLady.LoadBitmap(IDB_LADY);
    // Create a memory device compatible with the above CPaintDC variable
    MemDCLady.CreateCompatibleDC(&dc);
    // Select the new bitmap
    CBitmap *BmpPrevious = MemDCLady.SelectObject(&BmpLady);

    // Copy the bits from the memory DC into the current dc
    dc.BitBlt(20, 10, 436, 364, &MemDCLady, 0, 0, SRCCOPY);

    // Restore the old bitmap
    dc.SelectObject(&BmpPrevious);
    // Do not call CView::OnPaint() for painting messages
}
```

- 13. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_207_0.png)

- 14. 返回 MSVC

## 7.4 字体

### 7.4.1 简介

字体是一组可以在设备上下文中绘制以生成消息的符号。字体由艺术家设计，但通常遵循特定模式。例如，为生成英语中可读符号而设计的字体必须由一组预定且商定的符号设计。这些英语符号被分组为一个称为英文字母表的实体。在设计此类字体时，创建的符号必须符合该语言。这也意味着一种字体可能与另一种字体有显著差异，字体不一定是一系列可读符号。

就像计算机中的其他一切一样，字体必须有一个名称。为了适应视觉需求，字体设计为可以采用不同的大小。

### 7.4.2 字体选择

在使用字体在设备上绘制文本之前，字体必须已安装。Microsoft Windows 在安装期间会安装许多字体。为了处理其各种任务，操作系统使用一种称为系统字体的特定字体。这是用于显示应用程序中菜单项和其他资源标签的字体。如果您想在应用程序中使用不同的字体来绘制文本，则必须选择它。

选择字体（以及从现在起我们将使用的任何其他 GDI 对象）相当于指定要使用的 GDI 对象的特性。为此，您必须首先创建对象，除非它已存在。要选择对象，请将其作为指针传递给 CDC::SelectObject() 方法。例如，要选择字体，您将使用的语法是：

```cpp
virtual CFont* SelectObject(CFont* pFont);
```

此方法将您想要使用的字体 pFont 作为参数。它返回先前选择的字体的指针。如果在选择字体时出现问题，该方法返回 NULL。如您所见，您必须首先有一个要选择的字体。

### 7.4.3 字体创建

字体作为 CFont 类的变量创建（当然，您也可以使用 Win32 API 的 HFONT 类）。CFont 类基于 CGdiObject。要声明 CFont 变量，可以使用此类的默认构造函数。这可以轻松地按如下方式完成：

```cpp
CFont NewFont;
```

声明 CFont 变量后，必须对其进行初始化。这可以通过调用 Create 成员函数之一来完成。创建字体的最简单技术是使用 CreatePointFont() 方法。其语法为：

```cpp
BOOL CreatePointFont(int nPointSize, LPCTSTR lpszFaceName, CDC* pDC = NULL);
```

nPointSize 是字体的高度。它作为 1/10 的倍数提供。



此方法需要两个值。字体名称通过 lpszFaceName 值指定。如果您不想指定字体，可以将参数传递为 NULL。如果您有一个可用于将高度值转换为逻辑单位的 CDC 变量。如果您没有此值，请将其设置为 NULL。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont* pFont = pDC->SelectObject(&font);
    pDC->TextOut(20, 18, "Christine", 9);
    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_209_0.png)

要控制绘制文本时应用的颜色，可以调用 CDC::SetTextColor() 方法。例如，上述名称可以按以下方式绘制为蓝色：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont* pFont = pDC->SelectObject(&font);
    pDC->SetTextColor(RGB(0, 125, 250));
    pDC->TextOut(20, 18, "Christine", 9);
    pDC->SelectObject(pFont);
}
```

要产生阴影效果，可以在略有不同的位置添加同一文本的另一副本，并调用 CDC::SetBkMode() 方法。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CFont font;

    font.CreatePointFont(920, "Garamond");
    CFont *pFont = pDC->SelectObject(&font);

    pDC->SetBkMode(TRANSPARENT);

    pDC->SetTextColor(RGB(110, 185, 250));
    pDC->TextOut(26, 24, "Christine", 9);

    pDC->SetTextColor(RGB(0, 0, 255));
    pDC->TextOut(20, 18, "Christine", 9);

    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_210_0.png)

创建字体最完整的方法之一是使用 CFont::CreateFont() 方法。其语法为：

```cpp
BOOL CreateFont(int nHeight,
                int nWidth,
                int nEscapement,
                int nOrientation,
                int nWeight,
                BYTE bItalic,
                BYTE bUnderline,
                BYTE cStrikeOut,
                BYTE nCharSet,
                BYTE nOutPrecision,
                BYTE nClipPrecision,
                BYTE nQuality,
                BYTE nPitchAndFamily,
                LPCTSTR lpszFaceName);
```

nHeight 参数是应用于文本的高度。

nWidth 值是将应用于文本的所需宽度。

nEscapement 是用于定向文本的角度。角度计算为 0.1 的倍数，并逆时针定向。

nOrientation 是文本相对于水平轴的角度定向。

nWeight 用于尝试控制文本的字体粗细，因为它受设计师设置的字体特性影响。它包含从细到重粗显示文本的值。可能的值为：

| 常量 | 值 | 常量 | 值 |
| :--- | :--- | :--- | :--- |
| FW_DONTCARE | 0 | FW_THIN | 100 |
| FW_EXTRALIGHT | 200 | FW_ULTRALIGHT | 200 |
| FW_LIGHT | 300 | | |
| FW_NORMAL | 400 | FW_REGULAR | 400 |
| FW_MEDIUM | 500 | | |
| FW_SEMIBOLD | 600 | FW_DEMIBOLD | 600 |
| FW_BOLD | 700 | | |
| FW_EXTRABOLD | 800 | FW_ULTRABOLD | 800 |
| FW_BLACK | 900 | FW_HEAVY | 900 |

bItalic 指定字体是否斜体（TRUE）或不斜体（FALSE）。

bUnderline 用于对文本加下划线（TRUE）或不加下划线（FALSE）。

cStrikeOut 指定文本是否应加删除线（TRUE）或不加删除线（FALSE）。

nCharSet 指定使用的字符集。可能的值为：

| 常量 | 值 |
| :--- | :--- |
| ANSI_CHARSET | 0 |
| DEFAULT_CHARSET | 1 |
| SYMBOL_CHARSET | 2 |
| SHIFTJIS_CHARSET | 128 |
| OEM_CHARSET | 255 |

nOutPrecision 控制用于评估此函数中高度、宽度和角度所用数值的精度量。它可以具有以下值之一：OUT_CHARACTER_PRECIS、OUT_STRING_PRECIS、OUT_DEFAULT_PRECIS、OUT_STROKE_PRECIS、OUT_DEVICE_PRECIS、OUT_TT_PRECIS、OUT_RASTER_PRECIS

如果某些字符可能绘制在其预定区域之外，则使用 nClipPrecision 指定如何对其进行裁剪。可能使用的值为 CLIP_CHARACTER_PRECIS、CLIP_MASK、CLIP_DEFAULT_PRECIS、CLIP_STROKE_PRECIS、CLIP_ENCAPSULATE、CLIP_TT_ALWAYS、CLIP_LH_ANGLES。

nQuality 指定函数将尝试匹配字体特性的方式。可能的值为 DEFAULT_QUALITY、PROOF_QUALITY 和 DRAFT_QUALITY。

nPitchAndFamily 指定所用字体的类别。它组合了字体所属的间距和系列。间距可以使用 DEFAULT_PITCH、VARIABLE_PITCH 或 FIXED_PITCH 指定。间距通过按位 OR 运算符与以下值之一组合：

| 值 | 说明 |
| :--- | :--- |
| FF_DECORATIVE | 用于装饰性或花哨字体 |
| FF_DONTCARE | 让编译器指定 |
| FF_MODERN | 具有恒定宽度的现代字体 |
| FF_ROMAN | 具有可变宽度的衬线字体 |
| FF_SCRIPT | 类似手写体的字体 |
| FF_SWISS | 具有可变宽度的无衬线字体 |

lpszFaceName 是所用字体的名称。

创建字体后，可以将其选入设备上下文，并例如用于绘制文本。

使用字体后，应将其删除以回收其变量所占用的内存空间。这是通过调用 CGdiObject::DeleteObject() 方法完成的。

示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
  CFont font;
  font.CreateFont(46, 28, 215, 0,
                  FW_NORMAL, FALSE, FALSE, FALSE, ANSI_CHARSET,
                  OUT_DEFAULT_PRECIS, CLIP_DEFAULT_PRECIS, DEFAULT_QUALITY,
                  DEFAULT_PITCH | FF_ROMAN, "Times New Roman");
  CFont *pFont = pDC->SelectObject(&font);
  pDC->TextOut(20, 128, "Euzhan Palcy", 12);
  pDC->SelectObject(pFont);
  font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_213_0.png)

请记住，一旦选择了字体等对象，它将保留在设备上下文中，直到另行通知。例如，如果您已创建并选择了字体，则绘制的任何文本都将遵循该字体的特性。如果您想要另一种字体，必须更改先前选择的字体。

计算机使用默认黑色颜色绘制文本。再次说明，如果您想用不同颜色绘制文本，可以先调用 CDC::SetTextColor() 方法并指定所选颜色。

CFont::CreateFont() 方法用于在一步中指定字体的所有特性。或者，如果您想指定每个字体属性，可以声明一个 LOGFONT 变量并对其进行初始化。它定义如下：

```cpp
typedef struct tagLOGFONT {
    LONG lfHeight;
    LONG lfWidth;
    LONG lfEscapement;
    LONG lfOrientation;
    LONG lfWeight;
    BYTE lfItalic;
    BYTE lfUnderline;
    BYTE lfStrikeOut;
    BYTE lfCharSet;
    BYTE lfOutPrecision;
    BYTE lfClipPrecision;
    BYTE lfQuality;
    BYTE lfPitchAndFamily;
    TCHAR lfFaceName[LF_FACESIZE];
} LOGFONT, *PLOGFONT;
```

这次，您不必为结构体的每个成员提供值，即使提供了，也可以按任意顺序提供值。对于未指定值的任何成员，编译器将使用默认值，但您可能不喜欢某些默认值。因此，您应尽可能指定更多值。

初始化 LOGFONT 变量后，调用 CFont::CreateFontIndirect() 方法。其语法为：

```cpp
BOOL CreateFontIndirect(const LOGFONT* lpLogFont);
```

调用此成员函数时，将 LOGFONT 变量作为指针 lpLogFont 传递。

要选择字体，请调用 CDC::SelectObject() 方法。完成后，您可以随意使用新字体。示例如下：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CFont font;
    LOGFONT LogFont;
    LogFont.lfStrikeOut = 0;
    LogFont.lfUnderline = 0;
    LogFont.lfHeight = 42;
    LogFont.lfEscapement = 0;
    LogFont.lfItalic = TRUE;
    font.CreateFontIndirect(&LogFont);
    CFont *pFont = pDC->SelectObject(&font);
    pDC->TextOut(20, 18, "James Kolowski", 14);
    pDC->SelectObject(pFont);
    font.DeleteObject();
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_214_0.png)

## 7.4.4 字体检索

如果正在显示某些文本并且您想获取该文本的字体属性，可以调用 CDC::GetLogFont() 方法。其语法为：

```cpp
int GetLogFont(LOGFONT * lpLogFont);
```

要获取设备上下文上的当前字体特性，请将 LOGFONT 变量作为指针传递给此方法。执行后，它将带有这些特性的 LOGFONT 参数返回。如果此方法成功，则返回 TRUE 或非零值。如果失败，则返回 FALSE 或 0。

示例如下：

```cpp
void CAboutDlg::OnButton1()
{
    CFont *font;
```




```
LOGFONT LogFont;
font = this->GetFont();
font->GetLogFont(&LogFont);
char StrFont[40];
strcpy(StrFont, LogFont.lfFaceName);
CClientDC dc(this);
dc.TextOut(58, 120, StrFont, strlen(StrFont));
}
```

## 7.5 画笔

### 7.5.1 简介

在上一课中，我们提到，要进行绘制，需要两个主要对象：一个平台和一个工具。到目前为止，我们一直在使用该平台，即设备上下文。我们将主要的设备上下文类介绍为 CDC 类。在绘制时，我们一直在使用 CDC 的指针。现在，我们需要意识到，声明 CDC 变量不仅让我们能够访问设备上下文，还会对其进行初始化。

设备上下文是执行绘制的平台与在其上绘制所需工具的组合。因此，在声明 CDC 变量时，它还会创建并选中一支黑色画笔。这就是我们迄今为止能够绘制直线和其他图形的原因。

### 7.5.2 画笔基础

画笔是一种用于在设备上下文上绘制直线和曲线的工具。在图形编程中，画笔还用于绘制矩形或多边形等几何封闭图形的边框。

为了使其成为高效工具，画笔必须在其被要求绘制的线条上产生一些特性。这些特性可以从绘制的线条宽度到颜色，从应用的图案到线条的可见性级别。为了管理这些属性，微软 Windows 将画笔分为两种类型：装饰性画笔和几何画笔。

当画笔只能用于绘制固定宽度（小于或等于 1 像素）的简单直线时，它被称为装饰性画笔。

当画笔可以具有不同宽度和各种端点样式时，它被称为几何画笔。

### 7.5.3 创建和选择画笔

当你声明 CDC 变量时，它会创建并选中一支能够绘制 1 像素宽黑色直线的画笔。如果你需要更精细的画笔，MFC 提供了 CPen 类。因此，创建画笔的第一步是声明一个 CPen 类型的变量，可以使用默认构造函数，如下所示：

```
CPen NewPen;
```

要创建画笔，必须指定所需特性。可以使用另一个声明如下的 CPen 构造函数：

```
CPen(int nPenStyle, int nWidth, COLORREF crColor);
```

或者，如果你想要使用通过默认构造函数声明的变量，则可以调用 CPen::CreatePen() 方法。其语法为：

```
BOOL CreatePen(int nPenStyle, int nWidth, COLORREF crColor);
```

第二个构造函数和 CreatePen() 方法的参数用于指定画笔应具有的属性：

样式：此特性作为 nPenStyle 参数传递。该参数的可能值如下：

| 值 | 示例 | 说明 |
| :--- | :--- | :--- |
| PS_SOLID | _______ | 连续实线 |
| PS_DASH | - - - - - - | 带有虚线中断的连续线 |
| PS_DOT | ....... | 每隔一个像素有一个点中断的线 |
| PS_DASHDOT | - . - . - . | 交替虚线和点的组合 |
| PS_DASHDOTDOT | - . . - . . | 虚线和双点中断的组合 |
| PS_NULL | | 不可见线 |
| PS_INSIDEFRAME | _______ | 绘制在封闭图形边框内侧的线 |

要指定要创建的画笔类型（装饰性或几何），请使用按位 OR 运算符将上述样式之一与以下之一组合：

- PS_COSMETIC：用于创建装饰性画笔
- PS_GEOMETRIC：用于创建几何画笔

如果你正在创建装饰性画笔，还可以添加（按位 OR）PS_ALTERNATE 样式，以在每隔一个像素处设置画笔。

宽度：nWidth 参数是用于绘制线条或封闭图形边框的宽度。装饰性画笔的宽度只能为 1 像素。如果指定更高的宽度，将被忽略。几何画笔的宽度可以为 1 像素或更多，但线条只能是实线或空线。这意味着，如果你将样式指定为 PS_DASH、PS_DOT、PS_DASHDOT 或 PS_DASHDOTDOT，但设置的宽度高于 1，则线条将按 PS_SOLID 绘制。

颜色：设备上下文中画笔的默认颜色是黑色。如果你想控制颜色，请为 crColor 参数指定所需值。

基于此，使用第二个构造函数，你可以声明并初始化一个 CPen 变量，如下所示：

```
CPen NewPen(PS_DASHDOTDOT, 1, RGB(255, 25, 5));
```

相同的画笔可以使用 CreatePen() 方法创建，如下所示：

```
CPen NewPen;
NewPen.CreatePen(PS_DASHDOTDOT, 1, RGB(255, 25, 5));
```

创建画笔后，可以将其选入所需的设备上下文变量，然后按需使用，例如绘制矩形。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    CPen NewPen;
    NewPen.CreatePen(PS_DASHDOTDOT, 1, RGB(255, 25, 5));
    pDC->SelectObject(&NewPen);
    pDC->Rectangle(20, 22, 250, 125);
}
```

选定画笔后，任何使用画笔进行的绘制都将使用当前选定的画笔。如果你想使用不同的画笔，可以创建新画笔，也可以更改当前画笔的特性。

使用完画笔后，在退出创建它的函数或事件之前，应该释放它并恢复先前选定的画笔。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    CPen NewPen;
    NewPen.CreatePen(PS_DASHDOTDOT, 6, RGB(255, 25, 5));
    CPen* pPen = pDC->SelectObject(&NewPen);
    pDC->Rectangle(20, 22, 250, 125);
    // Restore the previous pen
    pDC->SelectObject(pPen);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_218_0.png)

Win32 API 提供了 LOGPEN 结构，可用于单独指定画笔的每个特性。LOGPEN 结构的创建方式如下：

```
typedef struct tagLOGPEN {
    UINT     lopnStyle;
    POINT    lopnWidth;
    COLORREF lopnColor;
} LOGPEN, *PLOGPEN;
```

要使用此结构，请声明一个 LOGPEN 类型的变量或指针。然后初始化结构的每个成员。如果不这样做，将使用其默认值，且线条将不可见。

lopnStyle 参数遵循我们为第二个构造函数和 CreatePen() 方法的 nPenStyle 参数所审查的相同规则。

lopnWidth 参数作为 POINT 或 CPoint 值提供。仅考虑 POINT::x 或 CPoint::x 值。

lopnColor 参数是一种颜色，可以按照我们为颜色所审查的规则提供。

初始化 LOGPEN 变量后，调用 CPen::CreatePenIndirect() 成员函数来创建画笔。CreatePenIndirect() 方法的语法为：

```
BOOL CreatePenIndirect(LPLOGPEN lpLogPen);
```

LOGPEN 值作为指针传递给此方法。调用后，新画笔即可用，并可以选入设备上下文变量中使用。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen NewPen;
    LOGPEN LogPen;

    LogPen.lopnStyle = PS_SOLID;
    LogPen.lopnWidth = CPoint(1, 105);
    LogPen.lopnColor = RGB(235, 115, 5);

    NewPen.CreatePenIndirect(&LogPen);

    CPen* pPen = pDC->SelectObject(&NewPen);

    pDC->Ellipse(60, 40, 82, 80);
    pDC->Ellipse(80, 20, 160, 125);
    pDC->Ellipse(158, 40, 180, 80);

    pDC->Ellipse(100, 60, 110, 70);
    pDC->Ellipse(130, 60, 140, 70);
    pDC->Ellipse(100, 90, 140, 110);

    // Restore the previous pen
    pDC->SelectObject(pPen);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_219_0.png)

### 7.5.4 获取画笔

如果你想了解设备上下文中当前选定的画笔，可以调用 CPen::GetLogPen() 成员函数。其语法为：

```
int GetLogPen(LOGPEN* pLogPen);
```

要获取当前画笔的特性，请将 LOGPEN 结构的指针传递给此 GetLogPen() 方法。返回的 pLogPen 值将为你提供画笔的样式、宽度和颜色。

## 7.6 画刷

### 7.6.1 简介

画刷是一种用于填充封闭图形或线条内部的绘图工具。画刷的行为就像拿起一桶油漆并将其倒在某个地方。在计算机图形学中，你放置画刷的区域称为画刷原点。该



画笔持有的颜色（或图片）将用于填充整个区域，直到画笔找到由某些规则设定的限制为止。

画笔可以通过其颜色（如果使用）、用于填充区域的图案，或用作画笔的图片（位图）来描述。

要创建画笔，MFC 提供了 CBrush 类。因此，开始时，您可以使用默认构造函数按如下方式声明此类型的变量：

```
CBrush NewBrush;
```

由于画笔可能有多种变体，因此针对您可能需要的各种可能类型的画笔，有不同的成员函数。您可以创建的最简单的画笔是由颜色组成的。

## 7.6.2 实心画笔

如果画笔仅由用于填充封闭形状的颜色组成，则称为实心画笔。要创建实心画笔，可以使用以下构造函数：

```
CBrush(COLORREF crColor);
```

作为 crColor 参数提供的颜色遵循我们之前审查过的颜色规则。

要使用新创建的画笔，可以通过调用 CDC::SelectObject() 将其选入设备上下文。完成此操作后，您绘制的任何封闭形状（椭圆、矩形、多边形）都将使用指定的颜色填充。使用画笔后，您可以将其取消并恢复之前的画笔。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush NewBrush(RGB(250, 25, 5));

    CBrush *pBrush = pDC->SelectObject(&NewBrush);
    pDC->Rectangle(20, 20, 250, 125);

    pDC->SelectObject(pBrush);
}
```

一旦选定画笔，它将用于在其下绘制的所有形状，直到您删除或更改它为止。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush NewBrush(RGB(255, 2, 5));
    CBrush *pBrush;

    CPoint Pt[3];

    // Top Triangle
    Pt[0] = CPoint(125, 10);
    Pt[1] = CPoint(95, 70);
    Pt[2] = CPoint(155, 70);

    pBrush = pDC->SelectObject(&NewBrush);
    pDC->Polygon(Pt, 3);

    // Left Triangle
    Pt[0] = CPoint(80, 80);
    Pt[1] = CPoint(20, 110);
    Pt[2] = CPoint(80, 140);

    pDC->Polygon(Pt, 3);

    // Bottom Triangle
    Pt[0] = CPoint(95, 155);
    Pt[1] = CPoint(125, 215);
    Pt[2] = CPoint(155, 155);

    pDC->Polygon(Pt, 3);

    // Right Triangle
    Pt[0] = CPoint(170, 80);
    Pt[1] = CPoint(170, 140);
    Pt[2] = CPoint(230, 110);

    pDC->Polygon(Pt, 3);

    pDC->SelectObject(pBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_221_0.png)

如果要使用不同的画笔，应该创建一个新画笔。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush BrushGreen(RGB(0, 125, 5));
    CBrush BrushRed(RGB(255, 2, 5));
    CBrush BrushYellow(RGB(250, 255, 5));
    CBrush BrushBlue(RGB(0, 2, 255));
    CBrush *pBrush;

    CPoint Pt[3];

    // Top Triangle
    Pt[0] = CPoint(125, 10);
    Pt[1] = CPoint(95, 70);
    Pt[2] = CPoint(155, 70);

    pBrush = pDC->SelectObject(&BrushGreen);
    pDC->Polygon(Pt, 3);

    // Left Triangle
    Pt[0] = CPoint(80, 80);
    Pt[1] = CPoint(20, 110);
    Pt[2] = CPoint(80, 140);

    pBrush = pDC->SelectObject(&BrushRed);
    pDC->Polygon(Pt, 3);

// Bottom Triangle
// Pt[0] = CPoint(95, 155);
// Pt[1] = CPoint(125, 215);
// Pt[2] = CPoint(155, 155);

pBrush = pDC->SelectObject(&BrushYellow);
pDC->Polygon(Pt, 3);

// Right Triangle
// Pt[0] = CPoint(170, 80);
// Pt[1] = CPoint(170, 140);
// Pt[2] = CPoint(230, 110);

pBrush = pDC->SelectObject(&BrushBlue);
pDC->Polygon(Pt, 3);

pDC->SelectObject(pBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_222_0.png)

如果您使用默认构造函数声明了 CBrush 变量，可以通过调用 CBrush::CreateSolidBrush() 方法使用颜色对其进行初始化。其语法如下：

```
BOOL CreateSolidBrush(COLORREF crColor);
```

此成员函数可以替代第二个构造函数。它接受相同类型的参数，即作为 crColor 的颜色，并产生相同的结果。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
	CExoDoc* pDoc = GetDocument();
	ASSERT_VALID(pDoc);

	CBrush BrushOlive;
	CBrush *pBrush;
}
BrushOlive.CreateSolidBrush(RGB(255, 2, 5));
pBrush = pDC->SelectObject(&BrushOlive);

pDC->Ellipse(20, 20, 226, 144);
pDC->SelectObject(pBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_223_0.png)

## 7.6.3 阴影画笔

阴影画笔是使用绘制的图案定期填充区域的画笔。Microsoft Windows 为此类画笔提供 6 种预设图案。要创建阴影画笔，可以使用以下构造函数：

```
CBrush(int nIndex, COLORREF crColor);
```

如果您使用默认构造函数声明了 CBrush 变量，可以调用 CreateHatchBrush() 成员函数对其进行初始化。此方法的语法如下：

```
BOOL CreateHatchBrush(int nIndex, COLORREF crColor);
```

在这两种情况下，nIndex 参数指定必须用于填充区域的阴影图案。可使用的值为 HS_BDIAGONAL、HS_CROSS、HS_DIAGCROSS、HS_FDIAGONAL、HS_HORIZONTAL 或 HS_VERTICAL。crColor 参数指定应用于绘制图案的颜色。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush brBDiagonal(HS_BDIAGONAL, RGB(0, 0, 255));
    CBrush brCross;
    CBrush brDiagCross(HS_DIAGCROSS, RGB(0, 128, 0));
    CBrush brFDiagonal;
    CBrush brHorizontal(HS_HORIZONTAL, RGB(255, 128, 0));
    CBrush brVertical;

    CBrush *pBrush;
}
pBrush = pDC->SelectObject(&brDiagonal);
pDC->RoundRect(20, 30, 160, 80, 10, 10);
pDC->RoundRect(20, 30, 160, 80, 10, 10);

brDiagonal.CreateHatchBrush(HS_FDIAGONAL, RGB(0, 128, 192));
pBrush = pDC->SelectObject(&brDiagonal);
pDC->RoundRect(180, 30, 320, 80, 10, 10);
pDC->RoundRect(180, 30, 320, 80, 10, 10);

pBrush = pDC->SelectObject(&brDiagCross);
pDC->RoundRect(340, 30, 480, 80, 10, 10);

brVertical.CreateHatchBrush(HS_VERTICAL, RGB(255, 0, 255));
pBrush = pDC->SelectObject(&brVertical);
pDC->RoundRect(20, 120, 160, 170, 10, 10);

pBrush = pDC->SelectObject(&brHorizontal);
pDC->RoundRect(180, 120, 320, 170, 10, 10);

brCross.CreateHatchBrush(HS_CROSS, RGB(200, 0, 0));
pBrush = pDC->SelectObject(&brCross);
pDC->RoundRect(340, 120, 480, 170, 10, 10);

pDC->SetTextColor(RGB(0, 0, 255));
pDC->TextOut(40, 10, "HS_FDIAGONAL", 12);
pDC->SetTextColor(RGB(0, 128, 192));
pDC->TextOut(205, 10, "HS_DIAGONAL", 12);
pDC->SetTextColor(RGB(0, 0, 0));
pDC->TextOut(365, 10, "HS_DIAGCROSS", 12);
pDC->SetTextColor(RGB(255, 0, 255));
pDC->TextOut(55, 110, "HS_VERTICAL", 11);
pDC->SetTextColor(RGB(255, 128, 0));
pDC->TextOut(215, 110, "HS_HORIZONTAL", 13);
pDC->SetTextColor(RGB(200, 0, 0));
pDC->TextOut(370, 100, "HS_CROSS", 8);

pDC->SelectObject(pBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_224_0.png)

## 7.6.4 图案画笔

图案画笔是使用位图或（小）图片来填充区域的画笔。要创建 DDB 位图，可以先创建一个 WORD 值数组。然后调用 CBitmap::CreateBitmap() 方法对其进行初始化。位图准备就绪后，调用 CBrush::CreatePatternBrush() 方法对画笔进行初始化。此成员函数的语法如下：

```
BOOL CreatePatternBrush(CBitmap* pBitmap);
```

定义画笔后，可以将其选入设备上下文并按需使用。例如，可以使用它来填充形状。示例如下：

```
void CCView4View::OnDraw(CDC* pDC)
{
   CCView4Doc* pDoc = GetDocument();
   ASSERT_VALID(pDoc);

   CBitmap Bmp;
   CBrush brBits;
   WORD wBits[] = { 0x00, 0x22, 0x44, 0x88, 0x00, 0x22, 0x44, 0x88,
                    0x22, 0x44, 0x88, 0x00, 0x22, 0x44, 0x88, 0x00,
                    0x44, 0x88, 0x00, 0x22, 0x44, 0x88, 0x00, 0x22,
                    0x88, 0x00, 0x22, 0x44, 0x88, 0x00, 0x22, 0x44 };

   Bmp.CreateBitmap(32, 32, 1, 1, wBits);

   brBits.CreatePatternBrush(&Bmp);
   CBrush* pOldBrush = (CBrush*)pDC->SelectObject(&brBits);

   pDC->Rectangle(20, 20, 400, 400);

   pDC->SelectObject(&Bmp);
}
```

创建图案画笔的另一种技术是使用位图资源。在创建图案之前，必须先有一张图片，这可以通过创建位图来完成。例如，假设您创建了以下位图：

![](img/8d750926e7c1e0d6ded8725292a4384d_225_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_226_0.png)




要基于位图创建画笔，可以使用以下构造函数：

```cpp
CBrush(CBitmap* pBitmap);
```

如果你使用默认构造函数声明了一个 CBrush 变量，可以调用 CBrush::CreatePatternBrush() 成员函数对其进行初始化。其语法是：

```cpp
BOOL CreatePatternBrush(CBitmap* pBitmap);
```

以下是一个示例：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush brPattern;
    CBitmap bmp;
    CBrush *pBrush;

    bmp.LoadBitmap(IDB_BITMAP1); // "C:\\Programs\\woman2.bmp");

    brPattern.CreatePatternBrush(&bmp);

    pBrush = pDC->SelectObject(&brPattern);
    pDC->Rectangle(46, 46, 386, 386);

    pDC->SelectObject(pBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_227_0.png)

## 7.6.5 逻辑画笔

Win32 库提供了 LOGBRUSH 结构，可用于通过指定其特性来创建画笔。LOGBRUSH 定义如下：

```cpp
typedef struct tagLOGBRUSH {
    UINT    lbStyle;
    COLORREF lbColor;
    LONG    lbHatch;
} LOGBRUSH, *PLOGBRUSH;
```

lbStyle 成员变量指定应用于画笔的样式。
lbColor 指定为 COLORREF 值。
lbHatch 值表示画笔上使用的孵化图案。
以下是一个示例：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CBrush *pBrush;
    CBrush brLogBrush;
    LOGBRUSH LogBrush;

    LogBrush.lbStyle = BS_HATCHED;
    LogBrush.lbColor = RGB(255, 0, 255);
    LogBrush.lbHatch = HS_DIAGCROSS;

    brLogBrush.CreateBrushIndirect(&LogBrush);
    pBrush = pDC->SelectObject(&brLogBrush);

    pDC->Rectangle(20, 12, 250, 175);

    pDC->SelectObject(pBrush);
}
```

## 第 8 章：GDI 方向与变换

- 默认坐标系
- 映射模式

### 8.1 默认坐标系

### 8.1.1 简介

在 Microsoft Windows 上绘图时，绘图区域的坐标位于屏幕左上角。屏幕上定位的所有内容都以该点为参考，如第 6 课中所示。该点在笛卡尔坐标系中可表示为 (0,0)，其中水平轴从 (0,0) 向右移动，垂直轴从 (0,0) 向下移动：

![](img/8d750926e7c1e0d6ded8725292a4384d_231_0.png)

此起始原点仅是操作系统的默认坐标系。因此，如果使用以下调用绘制形状，Ellipse(100, -100, 100, 100)，将得到一个圆，其圆心位于屏幕左上角。在这种情况下，只能看到圆的右下 3/4 部分：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    CPen PenBlue;
    // Blue solid pen width = 1
    PenBlue.CreatePen(PS_SOLID, 1, RGB(0, 12, 255));
    CPen *pOld = pDC->SelectObject(&PenBlue);
    pDC->Ellipse(-100, -100, 100, 100);
    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_232_0.png)

同样，你可以使用 CDC 方法之一或创建自己选择的函数来绘制任何想要的几何或非几何图形。例如，以下代码绘制一条垂直线和一条水平线，它们在视图中心相互交叉：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CDocument* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenBlue;
    CPen *pOld;

    PenBlue.CreatePen(PS_SOLID, 1, RGB(0, 12, 255));
    pOld = pDC->SelectObject(&PenBlue);
    pDC->Ellipse(-100, -100, 100, 100);

    CPen PenBlack;
    PenBlack.CreatePen(PS_SOLID, 1, BLACK_PEN);
    pOld = pDC->SelectObject(&PenBlack);

    pDC->MoveTo(220, 0);
    pDC->LineTo(220, 370);
    pDC->MoveTo(0, 160);
    pDC->LineTo(460, 160);

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_233_0.png)

## 8.1.2 更改坐标系

如上所述，默认坐标系的原点设置在屏幕左上部分。水平轴从原点向右正向移动。垂直轴从原点向下移动。为说明这一点，我们将绘制一个圆，其圆心位于原点 (0, 0)，半径为 50 个单位。我们还将绘制一条从原点 (0, 0) 到 (100, 100) 的线：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CDocument* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    // A circle whose center is at the origin (0, 0)
    pDC->Ellipse(-50, -50, 50, 50);

    // A line that starts at (0, 0) and ends at (100, 100)
    pDC->MoveTo(0, 0);
    pDC->LineTo(100, 100);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_233_1.png)

此默认原点对于图形应用程序中执行的大多数（如果不是全部）常规操作都足够。有时，你需要控制坐标系原点的位置。例如，大多数 CAD 应用程序（包括 AutoCAD）都允许用户设置此原点。

MFC 库提供了各种函数来处理绘图区域的坐标位置和范围，包括用于在屏幕上任意位置设置坐标系原点的函数。由于你在设备上下文上绘图，所需做的只是简单调用 CDC::SetViewportOrg() 方法。该方法有两个重载版本，允许你使用 X 和 Y 坐标或定义的点。该方法的语法如下：

```cpp
SetViewportOrg(int X, int Y);
SetViewportOrg(CPoint Pt);
```

调用此成员函数时，只需指定新原点所在的位置。如果使用第二个版本，参数可以是 Win32 POINT 结构或 MFC CPoint 类。为查看此函数的效果，我们将在不更改圆和线的情况下，将原点沿 X 轴正方向移动 200 个单位，沿垂直轴正方向移动 150 个单位。我们的 OnDraw() 方法将如下所示：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetViewportOrg(200, 150);

    // A circle whose center is at the origin (0, 0)
    pDC->Ellipse(-50, -50, 50, 50);

    // A line that starts at (0, 0) and ends at (100, 100)
    pDC->MoveTo(0, 0);
    pDC->LineTo(100, 100);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_234_0.png)

顺便说一句，如你可能已知，可以使用类似以下的代码更改窗口尺寸：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;

    // The new width of the window's frame
    cs.cx = 450;
    // The new height of the window's frame
    cs.cy = 370;

    // Remove the Untitled thing
    cs.style &= ~FWS_ADDTOTITLE;

    return TRUE;
}
```

既然我们知道如何控制原点，我们将把它定位在固定点，向右 320 个单位，向下 220 个单位。我们还可以轻松绘制（笛卡尔）坐标轴：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetViewportOrg(220, 150);

    // Use a red pen
    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CPen *pOld = pDC->SelectObject(&PenRed);

    // A circle whose center is at the origin (0, 0)
    pDC->Ellipse(-100, -100, 100, 100);

    // Use a blue pen
    CPen PenBlue(PS_SOLID, 1, RGB(0, 0, 255));
    pOld = pDC->SelectObject(&PenBlue);

    // Horizontal axis
    pDC->MoveTo(-320, 0);
    pDC->LineTo(320, 0);

    // Vertical axis
    pDC->MoveTo(0, -220);
    pDC->LineTo(0, 220);

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_236_0.png)

如已见，SetViewportOrg() 成员函数可用于更改设备上下文的原点。它还使用轴方向，使水平轴从 (0, 0) 向右正向移动。垂直轴从 (0, 0) 向下正向移动：

![](img/8d750926e7c1e0d6ded8725292a4384d_236_1.png)

为说明这一点，我们将从原点绘制一条 45° 的绿色线：

```cpp
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetViewportOrg(220, 150);

    // Use a red pen
    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CPen *pOld = pDC->SelectObject(&PenRed);

    // A circle whose center is at the origin (0, 0)
    pDC->Ellipse(-100, -100, 100, 100);

    // Use a blue pen
    CPen PenBlue(PS_SOLID, 1, RGB(0, 0, 255));
    pOld = pDC->SelectObject(&PenBlue);
}
```




```
// Horizontal axis
pDC->MoveTo(320, 0);
pDC->LineTo( 320, 0);
// Vertical axis
pDC->MoveTo( 0, 220);
pDC->LineTo( 0, 220);
// An orange pen
CPen PenGreen(PS_SOLID, 1, RGB(64, 128, 128));
pOld = pDC->SelectObject(&PenGreen);
// A diagonal line at 45 degrees
pDC->MoveTo(0, 0);
pDC->LineTo(120, 120);
pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_237_0.png)

如你所见，我们的线并不在 45° 处。它不在第一象限，而是在第四象限。这是因为坐标系统的默认方向。

## 8.2 映射模式

### 8.2.1 映射模式选择

要控制设备上下文中坐标轴的方向，你需要使用 CDC 类的一个名为 SetMapMode() 的成员函数。其语法是：

```
int SetMapMode(int nMapMode);
```

如你即将看到，这个成员函数可以根据参数的值用于做两件事。它可以控制你希望应用程序使用的坐标系统的方向。它还能帮助你使用偏好的单位系统。

这个成员函数的参数是一个指定所用映射模式的常量整数。可能的值为 MM_TEXT、MM_LOENGLISH、MM_HIENGLISH、MM_ANISOTROPIC、MM_HIMETRIC、MM_ISOTROPIC、MM_LOMETRIC 和 MM_TWIPS。

使用的默认映射模式是 MM_TEXT。换句话说，如果你不指定其他模式，你的应用程序将使用该模式。使用此映射模式时，你在 CDC 成员函数中指定的尺寸或测量值将被尊重并保持“原样”。此外，坐标轴的方向使得水平轴从 (0, 0) 向右移动，垂直轴从 (0, 0) 向下移动。例如，上面的 OnDraw() 方法可以重写如下并产生相同的结果：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetMapMode(MM_TEXT);
    pDC->SetViewportOrg(220, 150);

    // Use a red pen
    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CPen *pOld = pDC->SelectObject(&PenRed);

    ... No Change

    pDC->SelectObject(pOld);
}
```

MM_LOENGLISH 与其他一些映射模式（如上文所示，不包括 MM_TEXT）一样，执行两个操作。它改变了垂直轴的方向：正 y 轴将从 (0, 0) 向上移动：

![](img/8d750926e7c1e0d6ded8725292a4384d_238_0.png)

此外，每个测量单位乘以 0.01 英寸，这意味着你提供的每个单位除以 100（unit/100）。这也意味着单位从其声明的度量中减少了百分之一。观察 MM_LOENGLISH 映射模式对上面 OnPaint() 事件的影响：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    pDC->SetMapMode(MM_LOENGLISH);
    pDC->SetViewportOrg(220, 150);
    ... No Change
    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_239_0.png)

如你所见，现在绘制的线条尊重了坐标轴的正负方向，满足了笛卡尔坐标系统的要求。同时，我们使用的长度已被缩短：圆更小，线条更短。

与 MM_LOENGLISH 映射模式类似，MM_HIENGLISH 设置方向使得垂直轴从 (0, 0) 向上移动。此外，与 MM_LOENGLISH 不同，MM_HIENGLISH 映射模式将每个单位按 0.001 英寸的因子缩减。这意味着每个单位除以 1000（1/1000 = 千分之一），这很重要，可以改变图形的显示。其效果如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetMapMode(MM_HIENGLISH);
    pDC->SetViewportOrg(220, 150);

    ... No Change

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_240_0.png)

请注意，我们仍然为线条和圆使用相同的尺寸。

MM_LOMETRIC 映射模式使用与前两种模式相同的坐标轴方向。相比之下，MM_LOMETRIC 将每个单位乘以 0.1 毫米。这意味着每个单位减少了 10%。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetMapMode(MM_LOMETRIC);
    pDC->SetViewportOrg(220, 150);

    ... No Change

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_240_1.png)

MM_HIMETRIC 映射模式使用与上述三种模式相同的坐标轴方向。其单位是通过将每个给定单位乘以 0.01 毫米得到的。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetMapMode(MM_HIMETRIC);
    pDC->SetViewportOrg(220, 150);

    ... No Change

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_241_0.png)

MM_TWIPS 映射模式将每个逻辑单位除以 20。实际上，一个 twip 等于 1/1440 英寸。除了这个单位转换之外，坐标轴的方向使得水平轴从原点 (0, 0) 向右移动，而垂直轴从原点 (0, 0) 向上移动。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    pDC->SetMapMode(MM_TWIPS);
    pDC->SetViewportOrg(220, 150);

    ... No Change

    pDC->SelectObject(pOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_242_0.png)

### 8.2.2 单位和坐标系统选项

我们迄今使用的映射模式允许我们选择坐标轴的方向，尤其是 y 轴。尽管如此，我们无法影响我们在图纸上指定的尺寸的任何转换单位。这是因为这些映射模式中的每一个（MM_TEXT、MM_HIENGLISH、MM_LOENGLISH、MM_HIMETRIC、MM_LOMETRIC 和 MM_TWIPS）都有一组固定的属性，例如其坐标轴的方向以及对提供尺寸使用的转换。

请考虑以下 OnDraw() 方法。它绘制一个带有红色边框和水绿色背景的 200x200 像素正方形。正方形从两个坐标轴负方向的 100x100 像素处开始，并延伸至两个坐标轴正方向的 100x100 像素处。为了更好地说明，该事件还绘制一条从原点 (0, 0) 开始的 45° 对角线：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(200, 200);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_243_0.png)

如你所见，我们只得到了正方形右下角 3/4 的部分，而线条指向时钟的 3 到 6 象限。

假设你希望将原点 (0, 0) 定位在 (220, 150) 点。我们已经看到，你可以使用 CDC::SetViewportOrg() 方法来指定原点（请记住，这个成员函数仅更改坐标系统的原点；它不影响坐标轴的方向，也不控制单位或尺寸）。示例如下（我们没有指定映射模式，因为可以使用 MM_TEXT 作为默认模式）：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen   PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen   *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetViewportOrg(220, 150);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);
}
```





```
pDC->SelectObject(pnOld);
pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_244_0.png)

要控制自己的单位系统、坐标轴方向或应用程序转换应用程序中使用的单位的方式，请使用 MM_ISOTROPIC 或 MM_ANISOTROPIC 映射模式之一。首先要做的是调用 CDC::SetMapMode() 成员函数并指定这两个常数之一（MM_ISOTROPIC 或 MM_ANISOTROPIC）。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_245_0.png)

不应依赖上图。在以 MM_ISOTROPIC（或 MM_ANISOTROPIC）作为参数调用 CDC::SetMapMode() 函数后，不应止步于此：这两种映射模式的目的是让你控制坐标轴的方向和单位的转换。

两种映射模式的区别在于，使用 MM_ISOTROPIC 映射模式时，水平轴上的一个单位等同于垂直轴上的一个单位。MM_ANISOTROPIC 映射模式并非如此，它允许你控制每个轴上单位应如何转换。

因此，在调用 SetMapMode() 并指定 MM_ISOTROPIC（或 MM_ANISOTROPIC）后，必须调用 CDC::SetWindowExt() 成员函数。此方法指定每个新单位将由旧单位系统或默认单位系统乘以多少。CDC::SetWindowExtEx() 成员函数有两个版本，语法如下：

```
CSize SetWindowExt(int cx, int cy);
CSize SetWindowExtEx(SIZE size);
```

如果使用第一个版本，此函数的第一个参数 cx 指定水平轴上每个单位使用的逻辑转换乘数。第二个参数 cy 指定垂直轴上每个单位使用的逻辑转换乘数。

如果已知所需的逻辑宽度和高度（作为 SIZE 结构），可以使用该方法的第二个版本。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);
    pDC->SetWindowExt(640, 640);

    // Draw a square with a red border and an aqua background
    pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_246_0.png)

调用 SetWindowExt() 成员函数后，应调用 SetViewportExt() 方法。其作用是指定所使用设备上下文的水平和垂直单位。它有两个版本，语法如下：

```
CSize SetViewportExt(int cx, int cy);
CSize SetViewportExt(SIZE size);
```

要使用此函数的第一个版本，必须将设备转换单位作为水平轴的 cx 和垂直轴的 cy 提供。

如果已知设备单位转换的宽度/高度组合大小，可以使用该函数的第二个版本并提供此 size 参数。

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CExoDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CPen PenRed(PS_SOLID, 1, RGB(255, 0, 0));
    CBrush BrushAqua(RGB(0, 255, 255));
    CBrush *brOld;
    CPen *pnOld;

    pnOld = pDC->SelectObject(&PenRed);
    brOld = pDC->SelectObject(&BrushAqua);

    pDC->SetMapMode(MM_ISOTROPIC);
    pDC->SetViewportOrg(220, 150);
    pDC->SetWindowExt(640, 640);
    pDC->SetViewportExt(480, -480);

    // Draw a square with a red border and an aqua background
    // pDC->Rectangle(-100, -100, 100, 100);

    CPen BluePen(PS_SOLID, 1, RGB(0, 0, 255));
    pnOld = pDC->SelectObject(&BluePen);

    // Diagonal line at 45 degrees starting at the origin (0, 0)
    pDC->MoveTo(0, 0);
    pDC->LineTo(120, 120);

    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_247_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_248_0.png)

## 第 9 章：字符串

- 字符串基础
- 字符串操作
- 字符串的字符
- CString 类
- 处理单个字符
- 子字符串

### 9.1 字符串基础

#### 9.1.1 以空字符结尾的字符串

字符串是一组可打印的字母或符号。符号可以作为单个字符使用，或者多个符号可以组合成一个单词或句子。符号在计算机内存中以连续方式排列，因此最后一个符号是空字符。示例如下：

| M | a | t | h | e | m | a | t | i | c | s | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|

这样的值称为以空字符结尾的字符串，因为最后一个符号是空终止字符 "\0"。为这种字符串分配空间时，必须提供的空间为其字符数 + 1。

与大多数其他变量一样，要使用字符串，可以先声明一个用于保存它的变量。要声明字符串变量，可以使用 **char** 数据类型并创建一个符号数组。以下是两个示例：

```
char StrName[20];
char *Sentence;
```

初始化这些变量之一的最简单方法是在声明变量时为其赋值。初始化后，此类变量可以用于任何可以利用它的函数中。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = "Euzhan Palcy";
    pDC->TextOut(20, 22, StrName, 12);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_249_0.png)

初始化字符串变量后，变量所持有的字符串称为其值。在上面的示例中，Euzhan Palcy 是 StrName 变量的字符串值，或者简单地说是其值。

编写 Microsoft Windows 应用程序时，也可以使用 **CHAR** 数据类型声明字符串。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    CHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

如果面向国际受众并在应用程序中涉及 Unicode，可以使用 **TCHAR** 数据类型声明字符串：

```
void CExoView::OnDraw(CDC* pDC)
{
    TCHAR *StrName = "Euzhan Palcy";

    pDC->TextOut(20, 22, StrName, 12);
}
```

或者，可以使用 **_TCHAR_** 声明此类变量。通常，要为国际受众初始化以空字符结尾的字符串变量，应使用 **_T_**、**TEXT** 或 **_TEXT_** 宏。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    char *StrName = _T("Euzhan Palcy");

    pDC->TextOut(20, 22, StrName, 12);
}
```

也可以用跨多行的值初始化字符串变量。为此，在创建字符串时，每行以双引号结尾，下一行以另一组双引号开头。示例如下：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    char Sentence[] = "The name you entered is not in our records.\n"
                    "If you think there is a mistake, please contact HR.\n"
                    "You can also send an email to humainres@functionx.com";

    MessageBox(Sentence);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_250_0.png)

#### 9.1.2 标准 string 类

标准模板库 (STL) 提供了一个可用于字符串操作的类。此类称为 **basic_string**，并被类型定义为 **string**。要使用



对于该类，在需要访问它的文件顶部，包含 **string** 库并调用 **std 命名空间**。为此，您可以键入：

```
#include <string>
using namespace std;
```

因此，要使用 STL 的 string 类声明变量，请使用其构造函数之一。例如，您可以按如下方式使用默认构造函数：

```
string FirstName;
```

要初始化字符串变量，可以在括号中提供其值。示例如下：

```
string FullName("Jules Andong");
```

STL 的 **string** 类在 MFC 应用程序中不受原生支持。因此，要使用它，必须将其值转换为以空字符结尾的字符串。为此，string 类提供了 `c_str()` 成员函数。其语法如下：

```
const E *_c_str() const;
```

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    string StrName("Central African Republic");

    pDC->TextOut(20, 22, **StrName.c_str()**, 24);
}
```

### 9.1.3 字符串的长度

字符串的长度是字符串所包含的字符数。要获取使用 **char**、**TCHAR**、**_TCHAR** 或 Win32 API 的某些数据类型声明的字符串的长度，可以使用 **strlen()** 函数。其语法如下：

```
size_t strlen(const char *String);
```

该函数返回 `String` 参数的字符数。示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    char StrName[] = "Euzhan Palcy";
    int Len = **strlen(StrName)**;

    pDC->TextOut(20, 22, StrName, Len);
}
```

要获取使用 **string** 类声明的字符串的长度，请调用 **length()** 成员函数。其语法如下：

```
size_type length() const;
```

您也可以通过调用 size() 方法获得相同的结果，其语法如下：

```
size_type size() const;
```

示例如下：

```
void CExoView::OnDraw(CDC* pDC)
{
    string StrName("Central African Republic");
    int Len = StrName.length();
    pDC->TextOut(20, 22, StrName.c_str(), Len);
}
```

### 9.1.4 字符串格式化

格式化字符串是指在使用（例如显示）字符串之前，告诉编译器如何调整它。假设您按如下方式声明一个以空字符结尾的字符串：

```
char Represents[20];
```

要格式化以空字符结尾的字符串，可以调用 sprintf() 函数。其语法如下：

```
int sprintf(char* Buffer, const char* S, Arguments...);
```

该函数至少需要两个参数，但可以根据需要接受更多参数。第一个参数 Buffer 是一个以空字符结尾的字符串变量：

```
char Represents[20];
sprintf(Represents,
```

要将值显示为 Buffer 变量的一部分，请提供第二个参数，以双引号开头，后跟字符串（如果有），然后是 % 符号，接着是以下字符之一：

| 字符 | 数据类型 | 用途 |
|---|---|---|
| c | char | 单个字符 |
| d | int | 任何有符号十进制整数（int、short） |
| i | int | 任何有符号十进制整数（int、short） |
| o | 有符号整数 | 无符号八进制整数 |
| u | 无符号 | 任何无符号十进制整数（unsigned、unsigned int） |
| x | 无符号 | 任何无符号小写十六进制整数（abcdef） |
| X | 无符号 | 任何无符号大写十六进制整数（ABCDEF） |
| e | double | 用于显示小写指数的有符号值的科学计数法表示 |
| E | double | 用于显示大写指数的有符号值的科学计数法表示 |
| f | double | 带有特定数量小数位数的浮点数表示 |
| g | double | 使用 e 或 f 格式表示的数字 |
| G | double | 使用 E 或 f 格式表示的数字 |
| s | 字符串 | 字符串表示 |
| S | 字符串 | 字符串表示 |

示例如下：

```
char Represents[20];
sprintf(Represents, "%f", );
```

如果要将未格式化的自定义文字作为新字符串的一部分显示，可以在 % 运算符之前或格式字符之后键入任何内容：

```
char Represents[20];
sprintf(Represents, "The number is %f", );
```

如果格式化的是浮点数，可以指定小数点后出现的位数。为此，请在 % 符号右侧键入句点，后跟一个数字。例如，要生成精度为 4 位的数字，请键入：

```
sprintf(Represents, "The number is %.4f", );
```

要创建更长或更高级的字符串，可以根据需要添加任意数量的 % 和字符组合。

S 参数中使用的 % 符号用作占位符，告知编译器该位置需要外部值。要为占位符指定值，请将其作为第三个参数提供。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    char Represents[20];
    double Number = 125.55;
    sprintf(Represents, "The number is %.4f", Number);
}
```

如果创建了多个 % 和字符的组合，可以为每个组合提供一个值，用逗号分隔。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    char FirstName[] = "Ferdinand";
    char LastName[] = "Coly";
    char FullName[40];

    sprintf(FullName, "Full Name: %s %s", FirstName, LastName);
}
```

格式化字符串后，Buffer 参数将保存新字符串。然后可以根据需要使用它。例如，可以将其传递给另一个函数，例如在视图上显示它，如下所示：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    char FirstName[] = "Ferdinand";
    char LastName[] = "Coly";
    char FullName[40];

    sprintf(FullName, "Full Name: %s %s", FirstName, LastName);
    int Len = strlen(FullName);

    pDC->TextOut(20, 20, FullName, Len);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_254_0.png)

### 9.2 字符串操作

### 9.2.1 字符串复制

复制字符串相当于将其所有字符赋值给另一个字符串。复制后，两个字符串的值将相同。要复制以空字符结尾的字符串，可以使用 **strcpy()** 函数。其语法如下：

```
char * strcpy(char * strDestination, const char * strSource);
```

strDestination 参数是目标字符串。strSource 参数保存需要复制的字符串的值。在执行期间，strSource 的值将被赋给 strDestination 变量。执行后，该函数返回一个与 strDestination 具有相同值的另一个字符串。

示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    char Artist[] = _T("Arsene Wendt");
    char Producer[40];

    strcpy(Producer, Artist);

    int Len = strlen(Producer);
    pDC->TextOut(20, 20, Producer, Len);
}
```

要复制 **string** 变量，可以使用赋值运算符。应用于此运算符的主要技术可用于初始化使用默认构造函数声明的字符串变量。示例如下：

```
void CCView1View::OnDraw(CDC* pDC)
{
    CCView1Doc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    // TODO: add draw code for native data here

    string StrName = "Central African Republic";

    int Len = StrName.length();
    pDC->TextOut(20, 22, StrName.c_str(), Len);
}
```

使用赋值运算符，可以将一个 **string** 变量复制到另一个变量中。为此，只需将一个变量赋值给另一个变量。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    string Artist = _T("Arsene Wendt");
    string Producer;

    **Producer = Artist;**

    int Len = Producer.length();
    pDC->TextOut(20, 20, Producer.c_str(), Len);
}
```

除了赋值运算符外，要复制 **string** 变量或将一个字符串的值赋给另一个字符串，还可以使用 **string::assign()** 方法来赋值字符串。它提供了以下各种语法：

- basic_string& assign(const E * s);
- basic_string& assign(const E * s, size_type n);
- basic_string& assign(const basic_string& str, size_type pos, size_type n);
- basic_string& assign(const basic_string& str);
- basic_string& assign(size_type n, E c);
- basic_string& assign(const_iterator first, const_iterator last);

示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    string Artist = _T("Arsene Wendt");





string Producer;
Producer.assign(Artist);
int Len = Producer.length();
pDC->TextOut(20, 20, Producer.c_str(), Len);
}
```

#### 9.2.2 字符串连接

字符串连接是指将一个字符串添加到另一个字符串。要将一个以空字符结尾的字符串添加到另一个字符串，可以使用 `strcat()` 函数。其语法是：

```
char *strcat(char * Destination, const char * Source);
```

`strcat()` 函数接受两个参数。第二个参数 `Source` 是要添加到第一个字符串 `Destination` 右侧的字符串。示例如下：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    static char Msg[] = "This application has performed an illegal operation ";
    strcat(Msg, "and it will be shut down");
    strcat(Msg, "\nDo you want to save the last changes you made to the current file?");
    const char Title[] = "Application Global Error";
    UINT Option = MB_YESNO | MB_ICONSTOP;
    ::MessageBox(NULL, Msg, Title, Option);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_256_0.png)

与 `strcat()` 函数类似，`strncat()` 函数用于将一个字符串追加到另一个字符串。区别在于，`strcat()` 会考虑源字符串的所有字符，而 `strncat()` 函数允许你指定要从源字符串中追加到目标字符串的字符数量。这意味着，如果源字符串有 12 个字符，你可以决定只追加其中指定数量的字符。`strncat()` 函数的语法是：

```
char* strncat(char* Destination, const char* Source, int Number);
```

除了与 `strcat()` 函数相同的参数外，`Number` 参数用于指定从 `Source` 中考虑的字符数量。执行连接时，编译器会从 `Source` 字符串的左到右计数 `Number` 个字符。这些字符将被添加到 `Destination` 字符串的右侧。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    char Make[] = "Ford ";
    int LengthMake = strlen(Make);
    char Model[] = "Explorer";
    int LengthModel = strlen(Model);

    char *Car = strncat(Make, Model, 3);
    int LengthCar = strlen(Car);

    pDC->TextOut(10, 20, Make, LengthMake);
    pDC->TextOut(10, 40, Model, LengthModel);
    pDC->TextOut(10, 60, Car, LengthCar);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_257_0.png)

字符串类提供了添加两个字符串的自身机制。它使用加法运算符。为此，只需将一个字符串值或变量添加到另一个字符串值或变量，并将结果赋给目标字符串变量。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    string Make = "Ford ";
    string Model = "Explorer";

    string Car = Make + Model;
    int LengthCar = Car.length();

    int LengthMake = Make.length();
    int LengthModel = Model.length();

    pDC->TextOut(10, 10, Make.c_str(), LengthMake);
    pDC->TextOut(10, 30, Model.c_str(), LengthModel);
    pDC->TextOut(10, 50, Car.c_str(), LengthCar);
}
```

或者，要添加两个字符串，可以调用 append() 方法。它有多个版本，如下所示：

- basic_string& append(const E *s);
- basic_string& append(const E *s, size_type n);
- basic_string& append(const basic_string& str,
                         size_type pos, size_type n);
- basic_string& append(const basic_string& str);
- basic_string& append(size_type n, E c);
- basic_string& append(const_iterator first, const_iterator last);

在以下示例中，我们使用第一个版本，它接受一个 **字符串** 变量作为参数，并将该参数的值添加到调用它的 **字符串** 变量的右侧。此版本执行后，会修改发出调用的字符串的值：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    string Make = "Ford ";
    string Model = "Explorer";

    string Car = Make.append(Model);
    int LengthCar = Car.length();

    int LengthMake = Make.length();
    int LengthModel = Model.length();

    pDC->TextOut(10, 10, Make.c_str(), LengthMake);
    pDC->TextOut(10, 30, Model.c_str(), LengthModel);
    pDC->TextOut(10, 50, Car.c_str(), LengthCar);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_258_0.png)

如果只想追加特定数量的字符，请使用 append() 方法的第二个版本。

### 9.3 字符串的字符

### 9.3.1 访问字符

如前所述，以空字符结尾的字符串的字符存储在数组中。要访问以空字符结尾的字符串的单个字符，请使用方括号运算符。例如，如果你使用以下方式声明并初始化了一个字符串：

```
char FirstName[] = _T("Arsene");
```

你可以使用 FirstName[2] 访问第三个字符；

strchr() 函数在以空字符结尾的字符串中查找某个字符的第一次出现。其语法是：

```
char* strchr(const char* S, char c);
```

此函数接受两个参数。第二个参数 c 指定要在第一个参数 S（即一个字符串）中查找的字符。如果字符 c 出现在字符串 S 中，则该函数将返回一个新字符串，其值从 c 在 S 中的第一次出现处开始。如果字符 c 未出现在字符串 S 中，则该函数将返回 NULL。

strrchr() 函数从字符串的末尾（右侧）开始检查字符串，并查找某个字符的第一次出现。其语法是：

```
char* strrchr(const char* S, char c);
```

第一个参数是需要检查的字符串。该函数将从右到左扫描字符串 S。一旦在字符串中找到字符 c 的第一次出现，它将返回一个新字符串，其值从该第一次出现处开始。如果字符 c 未出现在字符串 S 中，则该函数将返回 NULL。

### 9.3.2 子字符串

strstr() 函数在另一个字符串中查找子字符串的第一次出现，并将剩余字符串作为新字符串返回。其语法是：

```
char* strstr(const char * Main, const char *Sub);
```

函数的第一个参数是要检查的主字符串。该函数将查找第二个参数（即子字符串 Sub）在主字符串 Main 中的出现情况。如果子字符串 Sub 是主字符串 Main 的一部分，则该函数将返回一个字符串，其值从 Sub 的第一次出现处开始，并将其作为新字符串。如果 Sub 不是主字符串 Main 的一部分，则该函数将返回 NULL 值。

### 9.4 CString 类

### 9.4.1 简介

MFC 库提供了其自身的数据类型和用于字符串操作的类。该类称为 CString。要使用 CString 类声明字符串，可以使用其构造函数之一。要在声明时初始化字符串，可以将字符串传递给以下构造函数之一：

- CString(const unsigned char* psz);
- CString(LPCWSTR lpsz);
- CString(LPCSTR lpsz);

这些构造函数接受以空字符结尾的字符串作为参数。变量声明后，会为其分配一定的内存空间。如果出于任何原因无法分配内存或足够的内存，将发生异常。如果为变量分配的空间大于必要，随时可以通过调用 CString::FreeExtra() 方法来减少它。其语法是：

```
void FreeExtra();
```

### 9.4.2 字符串初始化

因此，要声明并初始化 `CString` 变量，可以使用上述构造函数之一。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Term("Information Superhighway");

    pDC->TextOut(20, 20, Term);
}
```

上述构造函数主要允许你提供以空字符结尾的字符串作为变量的初始值。事实上，你可以先声明一个以空字符结尾的 C 字符串，并将其作为参数传递给构造函数来初始化字符串。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    const char *Ville("Antananarivo");
    CString Capital(Ville);

    pDC->TextOut(10, 20, Ville);
    pDC->TextOut(10, 40, Capital);
}
```

你还可以使用字符串表并指定其值来创建字符串。要为这样的字符串初始化 CString 变量，请调用 CString::LoadString() 方法。其语法是：

```
BOOL LoadString(UINT nID);
```

nID 参数是在字符串表中创建的项目的标识符

### 9.4.3 字符串及其长度

初始化字符串后，它将具有一个表示其字符数量的长度。要获取字符串的长度，可以调用 CString::GetLength() 方法，其语法是：

```
int GetLength() const;
```

无论你使用上述构造函数之一如何声明和初始化 CString 变量，如果要检索变量中存储的值，可以调用 CString::GetBuffer() 方法。其语法是：

```
LPSTR GetBuffer(int nMinBufLength);
```

nMinBufLength 参数指定要从字符串中考虑的最小字符数。示例如下：

```
void CExerciseView::OnDraw(CDC* pDC)
```





```
{
CExerciseDoc* pDoc = GetDocument();
ASSERT_VALID(pDoc);

CString Country("Cote d'Ivoire");
const char * Area = Country.GetBuffer(2);

pDC->TextOut(10, 10, Country);
pDC->TextOut(10, 30, Area);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_261_0.png)

如果要在检索缓冲区时指定要考虑的字符数，请使用 CString::GetBufferSetLength() 方法。其语法是：

```
LPTSTR GetBufferSetLength(int nNewLength);
```

nNewLength 参数指定缓冲区的新长度。

要声明一个只包含单个字符的 CString 变量，请使用以下构造函数：

```
CString(TCHAR ch, int nRepeat = 1);
```

字符可以包含在单引号之间。以下是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
       CExerciseDoc* pDoc = GetDocument();
       ASSERT_VALID(pDoc);

       CString Letter('A');

       pDC->TextOut(20, 22, Letter);
}
```

如果要重复字符多次，可以传递第二个参数 nRepeat，其中包含 ch 字符必须重复的次数。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
       CExerciseDoc* pDoc = GetDocument();
       ASSERT_VALID(pDoc);

       CString Letter('A');
       pDC->TextOut(20, 20, Letter);

       CString Character('$', 25);
       pDC->TextOut(20, 40, Character);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_262_0.png)

### 9.5 使用单个字符

### 9.5.1 字符索引

构成 CString 变量的字符或符号存储在字符数组中。要获取特定位置的字符或符号，可以使用方括号，方式与处理数组相同。之所以可能，是因为 CString 类加载了方括号运算符：

```
TCHAR operator []( int nIndex ) const;
```

与数组一样，CString 值的字符存储在基于 0 的索引中，这意味着第一个字符位于索引 0，第二个字符位于索引 1，以此类推。假设你有一个声明并初始化的字符串如下：

```
CString Capital("Antananarivo");
```

要获取此字符串的第 5 个字符，可以编写：

```
CString Fifth = Capital[4];
```

以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Capital("Antananarivo");
    CString Fifth = Capital[4];

    pDC->TextOut(10, 20, Capital);
    pDC->TextOut(10, 40, Fifth);
}
```

除了方括号之外，要访问字符串中特定位置存储的字符，可以调用 GetAt()。其语法是：

```
TCHAR GetAt( int nIndex ) const;
```

以下是使用它的示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Capital("Antananarivo");
    CString Fifth = Capital.GetAt(4);

    pDC->TextOut(10, 20, Capital);
    pDC->TextOut(10, 40, Fifth);
}
```

#### 9.5.2 字符插入

如前所述，**CString** 值实际上是一个字符数组。这允许你定位字符串中的位置并更改其字符。为此，可以使用 `SetAt()` 方法。其语法是：

```
void SetAt(int nIndex, TCHAR ch);
```

以下是一个示例：

```
#include <afxwin.h>
#include <iostream>
using namespace std;

int main()
{
    CString Object("Wall");

    cout << "Object: " << (LPCTSTR)Object << endl;
    Object.SetAt(1, 'o');
    cout << "Name: " << (LPCTSTR)Object << endl;

    return 0;
}
```

#### 9.5.3 查找字符

扫描字符串包括访问或检查其每个字符。这样做的原因之一是查找可能是字符串一部分的特定字符。

要扫描字符串中的字符，可以调用 **CString::Find()** 方法。它的重载如下：

```
int Find(TCHAR ch) const;
int Find(TCHAR ch, int nStart) const;
```

要在字符串中查找单个字符，请将字符值或变量作为参数传递。在这种情况下，字符串将从最左侧字符向右进行检查。如果要让扫描从某个位置开始而不是从最左侧字符开始，除了要查找的字符外，请将第二个参数作为 `nStart` 传递。如果在字符串中找到该字符，此方法将返回其首次出现的位置。如果要获取字符的最后一次出现，请改为调用 **ReverseFind()**。其语法是：

```
int ReverseFind(TCHAR ch) const;
```

**Find()** 方法的这两个版本用于查找字符串中的特定字符。或者，你可以指定一组字符，并尝试在字符串中找到其中至少一个。此操作使用 **FindOneOf()** 方法执行。其语法是：

```
int FindOneOf(LPCTSTR lpszCharSet) const;
```

*lpszCharSet* 参数作为字符串传递，该字符串是任意顺序的一组字符。如果编译器在字符串中找到 *lpszCharSet* 参数的任何字符，它将返回其位置。如果 *lpszCharSet* 的任何字符都不在字符串中，此方法将返回 –1。

#### 9.5.4 字符标识

每当用户在基于文本的控件中键入字符时，这被称为按键。在执行数据输入时，即使用户同时按下两个键（以输入大写字母或键入特殊字符），一次也只输入一个字符。你可以使用适当的函数来查找用户在应用程序中输入了什么字符。有些函数用于对键盘上的字符类型进行分类。用于这些验证的函数如下：

| 函数 | 含义 |
| :--- | :--- |
| int isalpha(int c); | 如果 c 是字母字符，则返回 true。否则，返回 false |
| int islower(int c); | 如果 c 是小写字母字符，则返回 true。否则，返回 false。 |
| int isupper(int c); | 如果 c 是大写字母字符，则返回 true。否则，返回 false |
| int isdigit(int c); | 如果 c 是数字，则返回 true。否则，返回 false |
| int isxdigit(int c); | 如果 c 是十六进制数字，则返回 true。c 必须是以下字符之一：0、1、2、3、4、5、6、7、8、9、a、b、c、d、e、f、A、B、C、D、E 或 F。否则，返回 false。 |
| int isalnum(int c); | 如果 c 在 0 到 9 之间，或 c 在 a 到 z 之间，或 c 在 A 到 Z 之间，则返回 true。否则，返回 false。 |
| int isascii(int c); | 如果 c 是 ASCII 字符，则返回 true。否则，返回 false |
| int ispunct(int c); | 如果 c 是标点字符，则返回 true。否则，返回 false。 |
| int isprint(int c); | 如果 c 是可打印字符，则返回 true。否则，返回 false。 |
| int isgraph(int c); | 如果 c 是可打印字符且不是空格，则返回 true。 |
| int isspace(int c); | 如果 c 是空格，则返回 true |

#### 9.5.5 删除字符

除了 **CString::SetAt()** 方法之外，你还可以使用 **Replace()** 方法将字符串中的一个字符替换为另一个字符。**Replace()** 方法的语法是：

```
int Replace(TCHAR chOld, TCHAR chNew);
```

**Replace()** 方法替换 *chOld* 参数的每个出现。每当找到它时，它就会用 *chNew* 字符替换它。

### 9.6 子字符串

### 9.6.1 简介

子字符串是另一个字符串的一部分的字符或一组字符。因此，要创建字符串，必须首先有一个字符串作为基础。

在声明和初始化 **CString** 变量时，虽然你可以提供尽可能多的字符，但你可能希望变量实际只保留字符串值的一部分。基于此，在声明 CString 变量时创建子字符串，可以使用以下构造函数：

```
CString(LPCTSTR lpsz, int nLength);
```

使用此构造函数时，请将整个字符串作为以 null 结尾的 lpsz 字符串提供。要指定子字符串变量的字符数，请为 nLength 参数提供一个整数值。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CorVF = "Commonwealth of Virginia";
    CString Sub(CorVF, 12);

    pDC->TextOut(10, 20, Sub);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_265_0.png)

从这个构造函数你可能会意识到，它的子字符串是从字符串的左侧构建并向右开始计数字符的。一旦达到 nLength 个字符数，它就会创建新字符串并忽略 nLength 之后的字符。

如果字符串已经初始化，并且你想要创建由其左侧一些字符组成的子字符串，可以调用 **CString::Left()** 方法。其语法是：

```
CString Left(int nCount) const;
```

此方法从左侧开始计数字符到 nCount 个字符，并返回由这 nCount 个字符组成的新字符串。以下是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
```




```
CString Common = "Commonwealth of Virginia";
CString Sub = Common.Left(12);
pDC->TextOut(10, 20, Sub);
}
```

由于 **Left()** 方法从左侧位置考虑字符，如果您想获取字符串末尾的字符，可以调用 **CString::Right()** 来创建新字符串。其语法是：

```
CString Right(int nCount ) const;
```

这是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString Common = "Commonwealth of Virginia";
    CString Sub = Common.Right(8);

    pDC->TextOut(10, 20, Sub);
}
```

或者，您可以使用字符串中的任意字符范围来创建子字符串。为此，请调用 **CString::Mid()** 方法，其语法如下：

```
CString Mid(int nFirst) const;
CString Mid(int nFirst, int nCount) const;
```

要创建从字符串中任意字符开始的子字符串，请使用第一个版本，其 nFirst 参数指定新字符串的起始位置。在这种情况下，该方法将返回由 nFirst 位置到字符串最后一个字符的字符组成的字符串。

要使用特定数量的字符创建子字符串，请使用第二个版本。nFirst 参数指定新字符串的起始位置。nCount 参数是从主字符串中用于创建新字符串的字符数。

### 9.6.2 查找子字符串

要扫描字符串中的一组字符，可以调用 **CString::Find()** 方法的以下版本：

```
int Find(LPCTSTR lpszSub) const;
int Find(LPCTSTR pstr, int nStart) const;
```

要在字符串中查找子字符串，请将所需的子字符串作为 lpszSub 参数传递。与单个字符一样，您可以通过提供第二个参数 nStart 来指定开始查找的位置，并使用此方法的第四个版本。如果找到子字符串，该方法将返回其第一个字符在字符串中的位置。

如果未找到字符或子字符串，该方法返回 –1。

### 9.6.3 字符和字符串删除

除了 CString(LPCTSTR lpsz, int nLength) 构造函数、Left()、Mid() 和 Right() 方法之外，您还可以使用另一种技术来创建子字符串，即从现有字符串中删除字符。这可以通过调用 CString::Delete() 方法来完成。其语法是：

```
int Delete(int nIndex, int nCount = 1);
```

nIndex 参数指定范围的第一个字符。如果只传递此参数，则只会删除位置 nIndex 处的字符。如果要删除多个字符，请将所需数量作为 nCount 参数传递。如果 nCount 的值高于从 nIndex 位置开始的剩余字符数，则将删除右侧的所有字符。

如果要删除字符串中特定字符的所有出现，可以调用 Remove() 方法。其语法是：

```
int CString::Remove(TCHAR ch);
```

该方法扫描字符串查找 ch 字符。每次找到它时，都会将其删除。此操作区分大小写执行。这意味着只有与 ch 的大小写完全匹配的字符才会被删除。

### 9.6.4 替换字符串出现

除了 CString::SetAt() 方法之外，您还可以使用 Replace() 方法将字符串中的一个字符替换为另一个字符。Replace() 方法的语法如下：

```
int Replace(TCHAR chOld, TCHAR chNew);
int Replace(LPCTSTR lpszOld, LPCTSTR lpszNew);
```

Replace() 方法替换 chOld 参数的每个出现。每次找到它时，都会用 chNew 字符替换它。这是一个示例：

```
void CExerciseDlg::OnMsgBtn()
{
    // TODO: Add your control notification handler code here
    CString Msg("The name you entered is not in our records.\n"
    "If you think there is a mistake, please contact HR.\n"
    "You can also send an email to humanres@functionx.com");
    Msg.Replace("HR", "Human Resources");
    Msg.Replace(".com", ".net");
    MessageBox(Msg, "Failed Logon Attempt");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_268_0.png)

### 9.6.5 字符串格式化

我们之前回顾过的 sprintf() 函数由 C/C++ 语言提供。CString 类提供了用于格式化字符串的自身函数。这是通过 CString::Format() 完成的，其语法如下：

```
void Format(LPCTSTR lpszFormat, ...);
void Format(UINT nFormatID, ...);
```

lParam 参数遵循与之前看到的 sprintf() 函数第二个参数完全相同的规则。nFormatID 参数是一个标识符，可以使用字符串表创建。

第三个及后续参数遵循与 sprintf() 函数 ... 参数相同的规则。本书中有许多 CString::Format() 方法的示例。

虽然 sprintf() 函数和 CString::Format() 方法都遵循 %Character 组合的顺序来格式化消息，但 CString 类提供了一种也可用于格式化字符串的方法，但它允许您按所选顺序列出参数。

这是一个示例：

```
void CExerciseDlg::OnMsgBox()
{
    // TODO: Add your control notification handler code here
    const char *DeptToContact = "Human Resources";
    const char EmailContact[] = "humanres@functionx.net";
    const int StartShift = 8;
    const int EndShift = 6;
    CString Msg;

    Msg.Format("The name you entered is not in our records.\n"
               "If you think there is a mistake, please contact %s "
               "every week day from %d AM to %d PM.\n"
               "You can also send an email to %s.",
               DeptToContact, StartShift, EndShift, EmailContact);

    MessageBox(Msg, "Failed Logon Attempt");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_269_0.png)

### 9.7 字符串操作

### 9.7.1 关于构造字符串

迄今为止我们使用的构造函数旨在声明字符串时对其进行初始化。通常，如果在声明字符串变量时没有初始值，可以使用默认构造函数：

```
CString();
```

默认构造函数用于声明一个可以稍后初始化的空字符串。如果变量已包含值但您希望它为空，可以调用 CString::Empty() 方法。其语法是：

```
void Empty();
```

该方法从字符串变量中删除所有字符（如果有的话）并恢复其使用的内存。如果您认为字符串左侧包含空格，并且这可能会影响对字符串的操作，要删除这些空格，请调用 TrimLeft() 方法，其语法是：

```
void TrimLeft();
```

要删除字符串右侧的空格，请调用 TrimRight() 方法。其语法是：

```
void TrimRight();
```

如果您想查明字符串是否为空，请调用 CString::IsEmpty() 方法。其语法是：

```
BOOL IsEmpty() const
```

如果字符串为空，该方法返回 TRUE。否则，它返回 FALSE。

### 9.7.2 字符串赋值

我们之前看到，可以使用默认构造函数声明空 CString 变量。要初始化它，可以为其分配您选择的字符串值。这是一个示例：

```
void CExoView::OnDraw(CDC* pDC)
{
 CExoDoc* pDoc = GetDocument();
 ASSERT_VALID(pDoc);

 CString Term = "Information Superhighway";

 pDC->TextOut(20, 22, Term);
}
```

### 9.7.3 字符串复制

复制字符串是指将其值提供给另一个字符串。如果您已经有一个已初始化的 CString，并希望将其值复制到另一个 CString 变量中，可以使用以下构造函数：

```
CString(const CString& stringSrc);
```

此构造函数用于声明 CString 变量并为其提供另一个 CString 变量的值。这是一个示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
 CExoDoc* pDoc = GetDocument();
 ASSERT_VALID(pDoc);

 CString Term = "Information Superhighway";
 CString Description(Term);

 pDC->TextOut(20, 22, Description);
}
```

### 9.7.4 字符串及其大小写

在美式英语中，以下字母被称为小写 a、b、c、d、e、f、g、h、i、j、k、l、m、n、o、p、q、r、s、t、u、v、w、x、y、z。它们对应的大写是 A、B、C、D、E、F、G、H、I、J、K、L、M、N、O、P、Q、R、S、T、U、V、W、X、Y、Z。数字 0、1、2、3、4、5、6、7、8、9 以及其他字符被视为“原样”。

要将小写 CString 变量转换为大写，可以调用 MakeUpper() 方法。其语法是：

```
void MakeUpper();
```

执行时，该方法将检查字符串的每个字符。如果字符是小写字母，则将其转换为大写。如果字符已经是大写，则保持大写。如果字符不是字母，则保持不变。另一方面，要将字符串的字符转换为小写，请调用 MakeLower() 方法。其语法是：

```
void MakeLower();
```




如果字符是大写字母，它将被转换为小写。如果字符已经是小写，它将保持小写。数字和其他字符保持“原样”。

### 9.8 String Comparisons

### 9.8.1 Case Sensitivity

字符串比较包括找出两个字符串的值是否相同。要执行此类比较，**CString** 类提供 **Collate()** 方法。其语法是：

```
int Collate(LPCTSTR lpsz) const;
```

调用此方法的字符串将与 _lpsz_ 参数逐字符进行比较，并考虑每个字符组合的大小写。要执行比较，此方法参考用户计算机控制面板中的区域设置，涉及所使用的数字、日期、时间和货币系统。

对于大多数拉丁语言（包括美国英语），比较从左字符开始：

- 如果字符串（调用此方法的字符串）第一个位置（[0]）的字符与另一字符串（_lpsz_ 参数）位置 [0] 处的第一个字符具有相同的 ANSI 值，则该方法跳过此位置，并继续与下一个字符位置进行比较。如果两个字符串对应位置的所有字符在 ANSI 映射上完全相同，则此方法返回 0，表示字符串相等。

- 如果某位置 x 处的字符的 ANSI 值高于另一字符串同一位置 x 处对应字符的 ANSI 值，则该方法返回正值并停止比较。

- 如果某位置 x 处的字符的 ANSI 值低于另一字符串同一位置 x 处对应字符的 ANSI 值，则该方法返回负值并停止比较。

以下是示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CS = "Charles Stanley";
    CString AS = "charles stanley";

    int Result = CS.Collate(AS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Higher than charles Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Charles Stanley and charles Stanley are equal");
    else // if( Result < 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Lower than charles Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_272_0.png)

除了 Collate() 方法外，CString 类还提供 Compare() 方法来执行两个字符串字符的区分大小写比较。其语法是：

```
int Compare(LPCTSTR lpsz) const;
```

此方法将位置 x 处的字符与另一 lpsz 字符串同一位置 x 处的字符进行比较。执行比较所用的方法相同，区别在于 Compare() 方法不参考用户的区域设置。

### 9.8.2 Case Insensitivity

如上所述，Collate() 方法在比较过程中考虑字符的大小写，并参考用户的区域设置。如果您只想进行简单的比较以查找两个字符串是否相同，而不考虑其字符的大小写，可以调用 CString::CollateNoCase() 方法。其语法是：

```
int CollateNoCase(LPCTSTR lpsz) const;
```

此成员函数认为字母表由单一大小写的字符组成，意味着字符 a 与字符 A 完全相同。其他符号和数字被视为“原样”。其执行过程如下：

- 一个字符串在位置 x 处的字符与另一字符串同一位置处的对应字符进行比较。如果两个字符相同，则比较继续进行下一个字符。如果两个字符串在相同位置的所有字符都相同且字符串长度相同，则此方法返回 0，表示字符串相同：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString CS = "Charles Stanley";
    CString AS = "charles Stanley";

    int Result = CS.CollateNoCase(AS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Higher than charles Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Charles Stanley and charles Stanley are equal");
    else // if( Result < 0 )
        pDC->TextOut(10, 20, "Charles Stanley is Lower than charles Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_273_0.png)

- 如果某位置 x 处的字符的有序值高于另一字符串同一位置 x 处对应字符的有序值，则该方法返回正值并停止比较。

- 如果某位置 x 处的字符的有序值低于另一字符串同一位置 x 处对应字符的有序值，则该方法返回负值并停止比较。

以下是示例：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    CExerciseDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    CString YS = "Jeremie Stanley";
    CString IS = "Jeremie Andy";

    int Result = YS.CollateNoCase(IS);

    if( Result > 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley is Higher than Jeremie Stanley");
    else if( Result == 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley and Jeremie Stanley are equal");
    else // If( Result < 0 )
        pDC->TextOut(10, 20, "Jeremy Stanley is Lower than Jeremie Stanley");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_273_1.png)

或者，要对 CString 变量执行不区分大小写的字符串比较，可以使用 CompareNoCase() 方法。其语法是：

```
int CompareNoCase(LPCTSTR lpsz) const;
```

CompareNoCase() 方法在执行比较时不参考用户的区域设置。

除了 CollateNoCase() 和 CompareNoCase() 方法外，CString 类还提供了一种更简单、可能更熟悉的执行值比较的方式。可以对 CString 变量使用布尔运算符 ==、!=、<、<=、>、>= 执行不区分大小写的比较。这些运算符可以应用于两个 CString 变量，或 **CString** 与空终止字符串变量的组合。运算符重载如下：

```
BOOL operator ==( const CString& s1, const CString& s2 );
BOOL operator ==( const CString& s1, LPCTSTR s2 );
BOOL operator ==( LPCTSTR s1, const CString& s2 );
BOOL operator !=( const CString& s1, const CString& s2 );
BOOL operator !=( const CString& s1, LPCTSTR s2 );
BOOL operator !=( LPCTSTR s1, const CString& s2 );
BOOL operator <( const CString& s1, const CString& s2 );
BOOL operator <( const CString& s1, LPCTSTR s2 );
BOOL operator <( LPCTSTR s1, const CString& s2 );
BOOL operator >( const CString& s1, const CString& s2 );
BOOL operator >( const CString& s1, LPCTSTR s2 );
BOOL operator >( LPCTSTR s1, const CString& s2 );
BOOL operator <=( const CString& s1, const CString& s2 );
BOOL operator <=( const CString& s1, LPCTSTR s2 );
BOOL operator <=( LPCTSTR s1, const CString& s2 );
BOOL operator >=( const CString& s1, const CString& s2 );
BOOL operator >=( const CString& s1, LPCTSTR s2 );
BOOL operator >=( LPCTSTR s1, const CString& s2 );
```

这些运算符的工作方式与您处理条件语句时习惯的方式完全相同，只是操作数必须是字符串值。

## 第 10 章：窗口框架特征

- 窗口框架概述
- 窗口创建

### 10.1 Win32 库简介

### 10.1.1 概述

Win32 是一个由数据类型、变量、常量、函数和类（主要是结构）组成的库，可用于为 Microsoft Windows 操作系统创建应用程序。典型应用程序由至少两个对象组成：一个控件和承载控件的宿主对象。

要使用 Microsoft Visual C++ 创建 Win32 应用程序，请显示“新建”（5 和 6 版本）或“新建项目”（7 版本）对话框，并选择 Win32 应用程序（5 和 6）或 Win32 项目（7）项。

就像 C++ 程序始终有 main() 函数一样，Win32 程序使用一个名为 WinMain 的中心函数。该函数的语法是：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow );
```

与 C++ main() 函数不同，WinMain() 函数的参数不是可选的。您的程序需要它们来与操作系统通信。

要使用 Microsoft Foundation Class (MFC) 库创建应用程序，我们已了解可以创建从 CWinApp 派生的类。CWinApp 类实现 WinMain() 函数的角色。为了提供尽可能完整的功能，该类配备了适当的变量和方法。

### 实践学习：探索 Win32 库

- 1. 启动 Microsoft Visual C++ 或 Visual Studio，并显示“新建”对话框及其“项目”属性页（MSVC 6）或“新建项目”对话框（MSVC 7）
- 2. 将项目类型设置为 Win32 应用程序或 Win32 项目
- 3. 将名称设置为 Win32B 并单击“确定”
- 4. 将项目设置为 Windows 应用程序的空项目，并单击“完成”
- 5. 创建名为 Exercise 的 C++ 源文件
- 6. 在空文件中，键入：
```
#include <windows.h>

INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
   return 0;
}
```
- 7. 保存全部





## 10.1.2 框架

与使用“原始”Win32 类和函数创建应用程序不同，文档/视图架构通过提供一种称为框架的机制来简化此过程。框架是一组类、函数和技术，用于用尽可能少的代码行创建尽可能完整的应用程序。为了提供所有这些功能，框架在幕后与 CWinApp 类协作，收集所需的 MFC 类和函数，识别并协调应用程序需要的 Win32 类。这种协调也由一组全局函数实现。这些函数的名称以 Afx... 开头。其中一些函数如下：

- AfxFormatString1
- AfxFormatString2
- AfxMessageBox
- AfxFreeLibrary
- AfxGetApp
- AfxGetAppName
- AfxGetInstanceHandle
- AfxGetMainWnd
- AfxGetResourceHandle
- AfxInitRichEdit
- AfxLoadLib
- AfxMessageBox
- AfxRegisterWndClass
- AfxSocketInit
- AfxSetResourceHandle
- AfxRegisterClass
- AfxBeginThread
- AfxEndThread
- AfxGetThread
- AfxWinInit

到目前为止，我们已经看到，在通过从 CWinApp 派生类创建应用程序后，必须声明应用程序类的全局变量，以便应用程序的其余部分可以使用它。声明该变量的示例是：

```
CExerciseApp theApp;
```

要从应用程序的任何位置获取此变量的指针，请调用 AfxGetApp() 函数。其语法是：

```
CWinApp* AfxGetApp();
```

为了实现 Win32 WinMain() 函数的角色，框架使用其自身的此函数实现，MFC 将其作为 AfxWinInit() 提供。其声明如下：

```
BOOL AFXAPI AfxWinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance, LPTSTR lpcmdLine, int nCmdShow);
```

可以看出，Win32 的 WinMain() 和 MFC 的 AfxWinInit() 函数使用相同的参数。

## 10.1.3 窗口实例

当您启动记事本等应用程序时，据说您已创建该应用程序的一个实例。同样，当您声明一个类的变量时，会创建该类的一个实例并使其可用于项目。WinMain() 函数还允许您创建应用程序的一个实例，称为 WinMain() 函数的 hInstance 参数。该实例作为 HINSTANCE 创建。

CWinApp 类提供一个名为 m_hInstance 的相应实例变量。该变量可让您获取应用程序实例的句柄。或者，要获取应用程序实例的句柄，可以调用 AfxGetInstanceHandle() 全局函数。其语法是：

```
HINSTANCE AfxGetInstanceHandle();
```

此外，要获取应用程序的句柄，可以调用 Win32 API 的 GetWindowLong() 函数。

假设您已打开记事本以查看 HTML 文档的源代码。这据说您有一个记事本实例。想象您想使用记事本打开一个文本文档，而不关闭第一个记事本实例。为此，您必须打开另一份记事本副本。第二份记事本副本是另一个实例。在这种情况下，第一个实例称为先前的实例。对于 Win32 应用程序，先前的实例将是 WinMain() 函数的 hPrevInstance 参数。对于 Win32 应用程序，hPrevInstance 参数始终具有 NULL 值。如果要查找应用程序的先前实例是否已存在，可以调用 CWnd::FindWindow() 方法。其语法是：

```
static CWnd* PASCAL FindWindow(LPCTSTR lpszClassName, LPCTSTR lpszWindowName);
```

如果您创建了窗口，或者它是您确定的窗口（在这种情况下可能是 WNDCLASS 或 WNDCLASSEX 对象），请将其指定为 lpszClassName 参数。如果您不确定其名称，请将此参数设置为 NULL。

lpszWindowName 参数是您要查找的窗口的可能标题。想象您在对话框上放置一个按钮，并希望用户使用该按钮启动记事本，并想象如果记事本已打开，则没有理由创建另一个记事本实例。在以下代码中，当用户单击按钮时，应用程序会检查记事本是否已打开，并相应地显示一条消息：

```
void CFindWindowDlg::OnFindNotepad()
{
    // TODO: Add your control notification handler code here
    CWnd *ExistsAlready = FindWindow(NULL, "Untitled - Notepad");

    if( ExistsAlready )
        AfxMessageBox("An instance of Notepad is already available");
    else
        AfxMessageBox("No instance of Notepad could be found");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_280_0.png)

## 10.1.4 命令行

要执行程序，必须将其路径和可能的其他参数传达给编译器。此信息称为命令行信息，并作为字符串提供。您需要牢记这一点，尽管本书中的所有程序都将在 Visual C++ 中编译。命令行信息作为 WinMain() 函数的 lpCmdLine 参数提供给编译器。在内部，当您执行程序时，Visual C++ 会创建路径并将其传达给编译器。如果要查找用于执行程序的命令行，可以调用 Win32 的 GetCommandLine() 函数。其语法是：

```
LPTSTR GetCommandLine(VOID);
```

此函数不接受参数，但将应用程序的命令行作为以 null 结尾的字符串返回。以下是示例：

```
void CCommandLineDlg::OnBtnCmdLine()
{
    // TODO: Add your control notification handler code here
    char CmdLine[80];
    char CmdResult[80];

    strcpy(CmdLine, GetCommandLine());
    sprintf(CmdResult, "%s", CmdLine);
    m_CommandLine.Format("%s", CmdResult);

    UpdateData(FALSE);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_280_1.png)

## 10.1.5 框架显示选项

WinMain() 函数的 nCmdShow 参数指定当用户尝试打开窗口时是否以及如何显示窗口。这是一个常量值，实际传递给负责显示窗口的函数。

其可能值如下：

| 值 | 说明 |
|---|---|
| SW_SHOW | 显示窗口并使其可见 |
| SW_SHOWNORMAL | 以常规大小显示窗户。在大多数情况下，操作系统会跟踪 Internet Explorer 或我的电脑等窗口上次显示时的最后位置和大小。此值允许操作系统将其还原。 |
| SW_SHOWMINIMIZED | 以最小化状态打开窗口，并将其表示为任务栏上的按钮 |
| SW_SHOWMAXIMIZED | 以最大化状态打开窗口 |
| SW_SHOWMINNOACTIVE | 打开窗口但仅显示其图标。它不会使其处于活动状态 |
| SW_SHOWNA | 与前一个相同 |
| SW_SHOWNOACTIVATE | 检索窗口的先前大小和位置并相应地显示它 |
| SW_HIDE | 用于隐藏窗口 |
| SW_MINIMIZE | 缩小窗口并将其减小为任务栏上的按钮 |
| SW_MAXIMIZE | 最大化窗口以占据整个屏幕区域 |
| SW_RESTORE | 如果窗口已最小化或最大化，则将其还原到先前的位置和大小 |

您可以使用此值的一种方法是将其传递给可用于打开应用程序的 WinExec() Win32 函数。此函数的语法是：

```
UINT WinExec(LPCSTR lpcCmdLine, UINT nCmdShow);
```

lpcCmdLine 参数是一个以 null 结尾的字符串，指定应用程序的名称或其完整路径。

在以下示例中，SW_MAXIMIZE nCmdShow 值被传递给 WinExec() 函数以最大化打开纸牌游戏：

```
void CWindowDlg::OnOpenSolitaire()
{
    WinExec("SOL.EXE", SW_MAXIMIZE);
}
```

## 10.1.6 窗口类初始化

Win32 应用程序是使用 WNDCLASS 或 WNDCLASSEX 类构建的。

WNDCLASS 类定义如下：

```
typedef struct _WNDCLASS {
UINT    style;
```





```
WNDPROC lpfnWndProc;
int cbClsExtra;
int cbWndExtra;
HINSTANCE hInstance;
HICON hIcon;
HCURSOR hCursor;
HBRUSH hbrBackground;
LPCTSTR lpszMenuName;
LPCTSTR lpszClassName;
WNDCLASS, *PWNDCLASS;
```

如果你正在创建 MFC 应用程序，可以在框架构造函数中声明一个 **WNDCLASS** 变量。示例如下：

```
#include <afxwin.h>

// The application class
class CExerciseApp : public CWinApp
{
    public:
        // Used to instantiate the application
        BOOL InitInstance();
};

// The class that displays the application's window
// and gives it "physical" presence (Real Estate)
class CMainFrame : public CFrameWnd
{
    public:
        // The window class will be created in this constructor
        CMainFrame();
};

CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
}

BOOL CExerciseApp::InitInstance()
{
    // Initialize the main window object
    m_pMainWnd = new CMainFrame();

    // Hoping everything is fine, return TRUE
    return TRUE;
}

// The global application object
CExerciseApp theApp;
```

声明 **WNDCLASS** 变量后，编译器会为其分配一定的内存空间，就像对待其他所有变量一样。如果你认为需要的内存超过已分配的量，请将额外字节数赋给 cbClsExtra 成员变量。否则，编译器会将该变量初始化为 0。如果你不需要为 **WNDCLASS** 变量分配额外内存，请用 0 初始化此成员。如果你正在创建 MFC 应用程序，可以省略对 cbClsExtra 成员变量的初始化。否则，可以按如下方式操作：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
}
```

如前所述，创建应用程序相当于为其创建一个实例。要向 WinMain() 函数表明你想为应用程序创建一个实例（即将其作为资源提供），请将 WinMain() 的 hInstance 参数赋给你的 WNDCLASS 变量。如前所述，要获取应用程序的实例，可以调用 AfxGetInstanceHandle()。你可以使用该函数的返回值来初始化 WNDCLASS 对象的 hInstance 成员变量：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

如果你省略此操作，框架将使用应用程序的主实例对其进行初始化。因此，你无需初始化 WNDCLASS::hInstance 变量。

当应用程序已启动并在屏幕上显示时（即已创建应用程序的实例），操作系统会为该应用程序分配一定的内存空间供其使用。如果你认为应用程序的实例需要的内存超过此量，可以请求为其分配额外的内存字节。否则，可以让操作系统处理此实例内存问题，并将 cbWndExtra 成员变量初始化为 0。对于 MFC 应用程序，如果你想指定应用程序实例所需的额外内存量，请以同样的方式赋予所需的数值：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

style 成员变量指定应用于窗口类的主要操作。实际可用的样式是常量值。例如，如果用户移动窗口或更改其大小，你需要重绘窗口以恢复其先前的特征。要水平重绘窗口，可以应用 CS_HREDRAW。同样，要垂直重绘窗口，可以应用 CS_VREDRAW。

样式使用按位或运算符（|）组合。CS_HREDRAW 和 CS_VREDRAW 样式可以组合并赋给 style 成员变量，如下所示：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
}
```

在应用程序运行期间，其控件会定期接收来自用户的指令。当用户单击鼠标按钮或按下键盘按键时就会发生这种情况。这些操作会产生消息，必须将这些消息发送到操作系统以执行某些操作。由于随时可能出现各种不同原因的消息，因此消息会在一个名为窗口过程的全局函数指针中进行处理。要定义此行为，可以创建一个函数指针，也称为回调函数。在这种情况下，函数必须返回一个专门用于窗口过程的 32 位值，称为 LRESULT。函数名称不重要，但必须携带一些使消息相关且完整的必需信息。对于 Win32 应用程序，消息必须提供以下四项信息：

- 发送消息的控件：你在程序中需要的每个对象，就像计算机中的一切一样，都必须有一个名称。操作系统需要此名称来识别每个对象，出于任何原因。Microsoft Windows 上的对象被标识为句柄。对于 Win32 控件，句柄称为 HWND
- 消息类型：发送消息的对象必须让操作系统知道它正在发送什么消息。正如我们在“消息”第 4 课中所见，针对不同情况有各种类型的消息。尽管如此，为了稍微简化问题，我们了解到每条消息都是一个带有特定名称的常量正自然数（unsigned int）。消息标识符作为 UINT 传递
- 附加项：由于消息类型众多，你必须提供两项额外信息来帮助处理消息。这两项取决于消息类型，不同消息类型可能不同。第一个附加项是一个 32 位类型（unsigned int），标识为 WPARAM。第二个附加项是一个 32 位值类型（long），标识为 LPARAM。请记住，对于不同的消息，这两项可能是不同的东西。对于 Win32 应用程序，消息可以在如下定义的函数中传递：

```
LRESULT CALLBACK WindowProcedure(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

对于 Win32 应用程序，hWnd 参数是必需的，因为它指定了哪个 Windows 控件发送了消息。对于 MFC 应用程序，管理控件的类知道是哪个控件发送了消息，这意味着你不需要指定窗口句柄。因此，窗口过程将按如下方式声明，省略 HWND 对象，因为它由发送消息的窗口指定：

```
virtual LRESULT WindowProcedure(UINT message, WPARAM wParam, LPARAM lParam);
```

为了处理消息，并且由于消息可能非常多，窗口过程通常使用 switch 控制语句列出所有必要的消息并逐一处理（其中一些消息是我们在第 4 课中回顾过的）。处理完一条消息后，其 case 必须返回一个值，指示消息是否成功处理以及处理方式。

无论你处理多少条消息，仍会有一些你未处理的消息。这可能是因为它们未被发送，尽管它们是应用程序中使用的 Windows 控件的一部分。如果你没有处理某些消息，你应该/必须让操作系统接管并处理它们。这样做是因为操作系统了解所有消息，并为每条消息都有默认行为或处理方式。因此，你应该/必须返回一个值以使此发生。返回的值通常放在 switch 条件的 default 分支中，并且只需是 DefWindowProc() 函数。对于 Win32 应用程序，其语法如下：

```
LRESULT DefWindowProc(HWND hWnd, UINT uMsg, WPARAM wParam, LPARAM lParam);
```

对于 MFC 应用程序，此函数使用的语法如下：

```
virtual LRESULT DefWindowProc(UINT message, WPARAM wParam, LPARAM lParam);
```

此函数返回给 Windows，表示“有些消息我无法处理。随你如何处理它们”。操作系统将简单地对它们应用默认处理。DefWindowProc() 函数返回的值应与传递给过程的值相同。

你可以处理的最基本消息是确保用户在使用后可以关闭窗口。这可以通过名为 PostQuitMessage() 的函数来完成。其语法如下：

```
VOID PostQuitMessage(int nExitCode);
```

此函数接受一个参数，即 LPARAM 参数的值。要关闭窗口，可以将参数传递为 WM_QUIT。

窗口过程的名称必须赋给 WNDCLASS 变量的 lpfnWndProc 成员变量。

由于我们使用 MFC 以可视化方式构建应用程序，通常不需要定义窗口过程来处理 Windows 消息，除非你使用的控件缺少你认为相关的消息。本书中我们将使用的 Windows 控件具有适用其需要提供的最常规行为的消息和通知。如果你不处理控件的所有消息（这大多数情况下都会发生），则其默认行为是 AfxWndProc 过程的一部分。因此，你可以简单地将其赋给 WNDCLASS 变量的 lpfnWndProc 成员变量：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
}
```





```
WndCls.hInstance = AfxGetInstanceHandle();
}
```

在第 3 课中，我们了解到图标可以用于在“我的电脑”或“Windows 资源管理器”中表示应用程序。要将此小图片分配给您的应用程序，可以使用现有图标或设计自己的图标。为了加快编程速度，Microsoft Windows 安装了几个图标。图标使用 LoadIcon() 函数分配给 hIcon 成员变量。对于 Win32 应用程序，该函数的语法是：

```
HICON LoadIcon(HINSTANCE hInstance, LPCTSTR lpIconName);
```

hInstance 参数是创建图标所在文件的句柄。此文件通常存储在可执行程序的库（DLL）中。如果图标是作为应用程序的一部分创建的，可以使用应用程序的 hInstance。如果使用下面的图标之一，请将此参数设置为 NULL。

lpIconName 是要加载的图标的名称。创建图标资源时，此名称会添加到资源文件中。如果将图标作为资源的一部分添加，则会自动添加；否则，可以在创建资源脚本时手动添加。通常，如果已创建并设计了图标并为其指定了标识符，可以使用 MAKEINTRESOURCE 宏将其传递。

为了加快编程速度，Microsoft Windows 安装了几个可用于应用程序的图标。这些图标具有可作为 lpIconName 参数传递给 LoadIcon() 函数的标识名称。图标如下：

| ID | Picture |
|---|---|
| IDI_APPLICATION | [图标] |
| IDI_INFORMATION | [图标] |
| IDI_ASTERISK | [图标] |
| IDI_QUESTION | [图标] |
| IDI_WARNING | [图标] |
| IDI_EXCLAMATION | [图标] |
| IDI_HAND | [图标] |
| IDI_ERROR | [图标] |

如果设计了自己的图标（应确保设计 32x32 和 16x16 版本，即使为了方便也要如此），要使用它，请将 LoadIcon() 函数的 hInstance 参数指定为应用程序的实例。然后使用 MAKEINTRESOURCE 宏将其标识符转换为以 null 结尾的字符串。可以按以下方式执行：

```
WndCls.hIcon = LoadIcon(hInstance, MAKEINTRESOURCE(IDI_STAPLE));
```

如果创建的是 MFC 应用程序，要使用标准图标，可以调用 CWinApp::LoadIcon() 方法。它有以下两个版本：

```
HICON LoadIcon(LPCTSTR lpszResourceName) const;
HICON LoadIcon(UINT nIDResource) const;
```

可以通过名称指定图标，该名称将作为以 null 结尾的字符串传递给 lpszResourceName。如果已设计图标并为其指定了 ID，可以将此标识符传递给 LoadIcon() 方法。

LoadIcon() 成员函数返回一个 HICON 对象，可以将其分配给 WNDCLASS 对象的 hIcon 成员变量。示例如下：

```
CMainFrame::CMainFrame()
{
    WNDCLASS WndCls;

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
    WndCls.hInstance     = AfxGetInstanceHandle();
    WndCls.hIcon         = LoadIcon(NULL, IDI_WARNING);
}
```

还可以声明一个 HICON 句柄，并使用 CWinApp::LoadStandardIcon() 方法按如下方式初始化它：

```
AfxGetApp()->LoadStandardIcon(StdIcon);
```

光标用于定位文档或屏幕上鼠标指针的位置。要使用光标，请调用 Win32 LoadCursor() 函数。其语法是：

```
HCURSOR LoadCursor(HINSTANCE hInstance, LPCTSTR lpcCursorName);
```

hInstance 参数是创建光标所在文件的句柄。此文件通常存储在可执行程序的库（DLL）中。如果光标是作为应用程序的一部分创建的，可以使用应用程序的 hInstance。如果使用下面的光标之一，请将此参数设置为 NULL。

安装 Microsoft Windows 时，还会安装可在程序中使用的各种标准光标。每个光标都由一个 ID 标识，该 ID 只是一个常量整数。可用的光标如下：

| ID | Picture | Description |
| :--- | :--- | :--- |
| IDC_APPSTARTING | ![](icon) | 用于显示正在进行不确定的操作或应用程序不稳定。 |
| IDC_ARROW | ![](icon) | 此标准箭头是最常用的光标 |
| IDC_CROSS | ![](icon) | 十字准星光标用于各种情况，例如绘图 |
| IDC_HAND | ![](icon) | 手形光标仅在 Windows 2000 中为标准。如果使用的是早期操作系统并需要此光标，可能需要自行创建。 |
| IDC_HELP | ![](icon) | 组合箭头和问号光标用于对窗口对象上的特定项提供帮助时 |
| IDC_IBEAM | ![](icon) | I 形光标用于文本对象以显示插入符位置 |
| IDC_ICON | | 此光标不再使用 |
| IDC_NO | ![](icon) | 此光标可用于指示不稳定的情况 |
| IDC_SIZE | | 此光标不再使用 |
| IDC_SIZEALL | ![](icon) | 指向南、北、东、西的四向箭头光标广泛用于指示对象已选中或准备移动 |
| IDC_SIZENESW | ![](icon) | 东北-西南箭头光标可用于同时调整对象的长度和高度 |
| IDC_SIZENS | ![](icon) | 南北箭头光标可用于缩小或增大对象 |
| IDC_SIZENWSE | ↖ | 西北-东南箭头光标可用于同时调整对象的长度和高度 |
| IDC_SIZEWE | ↔ | 东西箭头光标可用于缩小或放大对象 |
| IDC_UPARROW | ↑ | 垂直箭头光标可用于指示鼠标或插入符的存在 |
| IDC_WAIT | ⌛ | 沙漏光标通常用于指示窗口或应用程序未准备好 |

要使用这些光标之一，如果创建的是 MFC 应用程序，可以调用 CWinApp::LoadCursor() 方法将上述标准光标之一分配给应用程序。该方法有以下两个版本：

```
HCURSOR LoadCursor(LPCTSTR lpszResourceName) const;
HCURSOR LoadCursor(UINT nIDResource) const;
```

可以使用光标的名称来指定它，该名称将作为以 null 结尾的字符串传递给 lpszResourceName。如果已设计光标并为其指定了 ID，可以将此标识符传递给 LoadCursor() 方法。

LoadCursor() 成员函数返回一个 HCURSOR 值。可以将其分配给 WNDCLASS 对象的 hCursor 成员变量。示例如下：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc = AfxWndProc;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
    WndCls.hIcon = LoadCursor(NULL, IDI_WARNING);
    WndCls.hCursor = LoadCursor(NULL, IDC_CROSS);
}
```

还可以使用 AfxGetApp() 函数调用 CWinApp::LoadStandardCursor() 方法。其语法是：

```
HCURSOR LoadStandardCursor(LPCTSTR lpszCursorName) const;
```

要绘制窗口的工作区，必须指定用于填充的颜色。此颜色作为 HBRUSH 创建，并分配给 WNDCLASS 对象的 hbrBackground 成员变量。使用的颜色必须是有效的 HBRUSH，或者可以将已知颜色强制转换为 HBRUSH。Win32 库定义了一系列称为存储对象的颜色。要使用这些颜色之一，请调用 GetStockObject() 函数。例如，要将窗口背景涂成黑色，可以将 BLACK_BRUSH 常量传递给 GetStockObject() 函数，将其强制转换为 HBRUSH，并将结果分配给 hbrBackground。

除存储对象外，Microsoft Windows 操作系统还为其内部使用提供了一系列颜色。这些颜色用于绘制框架、按钮、滚动条、标题栏、文本等的边框。这些颜色已命名（您应该能够从名称中预测其外观或作用）：


COLOR_ACTIVEBORDER, COLOR_ACTIVECAPTION,
COLOR_APPWORKSPACE, COLOR_BACKGROUND, COLOR_BTNFACE,
COLOR_BTNSHADOW, COLOR_BTNTEXT, COLOR_CAPTIONTEXT,
COLOR_GRAYTEXT, COLOR_HIGHLIGHT, COLOR_HIGHLIGHTTEXT,
COLOR_INACTIVEBORDER, COLOR_INACTIVECAPTION, COLOR_MENU,
COLOR_MENUTEXT, COLOR_SCROLLBAR, COLOR_WINDOW,
COLOR_WINDOWFRAME, and COLOR_WINDOWTEXT.

要使用这些颜色之一，请将其强制转换为 HBRUSH 并在其常量上加 1，以绘制窗口的背景：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";

    WndCls.style         = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc   = AfxWndProc;
    WndCls.cbClsExtra    = 0;
    WndCls.cbWndExtra    = 0;
    WndCls.hInstance     = AfxGetInstanceHandle();
    WndCls.hIcon         = AfxGetApp()->LoadStandardIcon(IDI_WARNING);
    WndCls.hCursor       = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.hbrBackground = (HBRUSH)(COLOR_ACTIVECAPTION + 1);
    WndCls.lpszCursor    = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
}
```

要获取系统颜色的值，请调用 GetSysColor() 函数。其语法为：

```
DWORD GetSysColor(int nIndex);
```

nIndex 参数应为系统颜色常量的有效名称，例如 COLOR_ACTIVECAPTION。该函数执行后，将返回 nIndex 颜色的 COLORREF 值。如果为 nIndex 参数提供错误或无法识别的值，则该函数返回 0，而 0 也是一种颜色，因此可能产生意外结果。如果只想考虑现有的有效颜色，请改为调用 GetSysColorBrush() 函数。其语法为：

```
HBRUSH GetSysColorBrush(int nIndex);
```

该函数返回作为 nIndex 传递的系统颜色的颜色值。如果 nIndex 的值无效，则该函数返回 NULL，它不是 0，因此不是一种颜色，从而产生更可预测的结果。

## 实践学习：构建窗口类

- 1. 将文件内容更改为如下所示：

```
#include <windows.h>
//
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
WPARAM wParam, LPARAM lParam);
//
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow )
{
    WNDCLASSEX WndClsEx;
    WndClsEx.cbSize        = sizeof(WNDCLASSEX);
    WndClsEx.style         = CS_HREDRAW | CS_VREDRAW;
    WndClsEx.lpfnWndProc   = WndProc;
    WndClsEx.cbClsExtra    = 0;
    WndClsEx.cbWndExtra    = 0;
    WndClsEx.hInstance     = hInstance;
    WndClsEx.hIcon         = LoadIcon(NULL, IDI_APPLICATION);
    WndClsEx.hCursor       = LoadCursor(NULL, IDC_CROSS);
    WndClsEx.hbrBackground = (HBRUSH)(COLOR_BACKGROUND + 1);
    WndClsEx.lpszClassName = LoadIcon(NULL, IDI_APPLICATION);
    return 0;
}
////////////////////////////////////////////////////////////////////////////
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                         WPARAM wParam, LPARAM lParam)
{
    switch(Msg)
    {
    case WM_DESTROY:
        PostQuitMessage(WM_QUIT);
        break;
    default:
        return DefWindowProc(hWnd, Msg, wParam, lParam);
    }
    return 0;
}
////////////////////////////////////////////////////////////////////////////
```

- 2. 全部保存

## 10.1.7 窗口注册

初始化窗口类后，必须将其提供给将成为应用程序一部分的其他控件。此过程称为注册。如果使用 WNDCLASS 结构创建 Win32 应用程序，要注册窗口类，请调用 RegisterClass()。如果使用 WNDCLASSEX 结构创建窗口类，请调用 RegisterClassEx()。它们的语法为：

```
ATOM RegisterClass(CONST WNDCLASS *lpWndClass);
ATOM RegisterClassEx(CONST WNDCLASSEX *lpwcx);
```

该函数只需将指向 WNDCLASS 或 WNDCLASSEX 的指针作为参数。

如果正在开发 MFC 应用程序，要注册窗口类，请调用 AfxRegisterWndClass() 函数。其语法为：

```
LPCTSTR AFXAPI AfxRegisterWndClass(UINT nClassStyle, HCURSOR hCursor = 0,
                                     HBRUSH hbrBackground = 0, HICON hIcon = 0);
```

该函数需要窗口类、用于指示鼠标位置的光标、用于绘制背景的颜色以及代表应用程序的图标。

这些是用于初始化窗口类的相同值。使用上述初始化的这些值，可以按如下方式注册窗口类：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc = AfxWndProc;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
    WndCls.hIcon = AfxGetApp()->LoadStandardIcon(IDI_WARNING);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.hbrBackground = (HBRUSH)GetStockObject(BLACK_BRUSH);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);

    AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                        WndCls.hbrBackground, WndCls.hIcon);
}
```

## 实践学习：注册窗口

- 1. 在 WinMain() 函数的 return 语句上方，使用 RegisterClassEx() 函数注册类：

```
//-----
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                    LPSTR lpCmdLine, int nCmdShow )
{
    WNDCLASSEX WndClsEx;

    ...

    WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);

    RegisterClassEx(&WndClsEx);

    return 0;
}
//-----
```

- 2. 全部保存

## 10.2 窗口创建

### 10.2.1 主窗口

WNDCLASS 和 WNDCLASSEX 类仅用于初始化应用程序窗口类。要显示窗口，即为用户提供一个可操作的对象，必须创建窗口对象。此窗口是用户与计算机交互所使用的对象。

如果创建 Win32 应用程序，要创建窗口，可以调用 CreateWindow() 或 CreateWindowEx() 函数。它们的语法为：

| HWND CreateWindow( | HWND CreateWindowEx( |
| :--- | :--- |
| LPCTSTR lpClassName, | DWORD dwExStyle, |
| LPCTSTR lpWindowName, | LPCTSTR lpClassName, |
| DWORD dwStyle, | LPCTSTR lpWindowName, |
| int x, | DWORD dwStyle, |
| int y, | int x, |
| int nWidth, | int y, |
| int nHeight, | int nWidth, |
| HWND hWndParent, | int nHeight, |
| HMENU hMenu, | HWND hWndParent, |
| HINSTANCE hInstance, | HMENU hMenu, |
| LPVOID lpParam | HINSTANCE hInstance, |
| ); | LPVOID lpParam |
| | ); |

注册窗口类后，可以简单地调用此函数并指定其参数。示例如下：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow)
{
WNDCLASS WndCls;

...

RegisterClass(&WndCls);

CreateWindow(... );
}
```

如果打算在应用程序中进一步使用窗口，应获取 CreateWindow() 或 CreateWindowEx() 函数的结果，即正在创建的窗口的句柄。为此，可以声明一个 HWND 变量并使用创建函数对其进行初始化。操作方法如下：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow)
{
HWND hWnd;
WNDCLASS WndCls;

...

RegisterClass(&WndCls);

hWnd = CreateWindow(... );
}
```

如果正在开发 MFC 应用程序，可以像迄今所做的那样，从 CFrameWnd 派生一个类。每个可以在计算机屏幕上显示的窗口都基于一个带有名为 Create 的方法的类。此方法的结构因窗口类型而异。尽管如此，由于所有窗口对象都基于 CWnd，CWnd 类提供了所有其他窗口控件所使用的主要功能。

在 MFC 应用程序中创建框架窗口的过程是使用类的构造函数并调用其 Create() 方法。如过去所见，必须创建的主窗口对象是一个框架，因为它使您的应用程序具有存在感。最基本的框架是使用 CFrameWnd 类创建的。我们已了解，这是通过从 CFrameWnd 派生自己的类来完成的。因此，在 CFrameWnd 派生类的构造函数中，调用 Create() 方法。作为第 2 课的提醒，CFrameWnd::Create() 方法的语法如下：

```
BOOL Create(LPCTSTR
            lpszClassName,
            LPCTSTR lpszWindowName,
            DWORD   dwStyle = WS_OVERLAPPEDWINDOW,
            const   RECT& rect = rectDefault,
            CWnd*   pParentWnd = NULL,
            LPCTSTR lpszMenuName = NULL,
            DWORD   dwExStyle = 0,
            CCreateContext* pContext = NULL );
```

如果该方法成功创建窗口，则返回 TRUE。如果失败，则返回 FALSE。

## 实践学习：启动窗口创建

- 1. 声明一个窗口对象的句柄为 HWND，并使用 CreateWindowEx() 函数对其进行初始化：

```
//---------------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    HWND hWnd;
    WNDCLASSEX WndClsEx;

    ...

    RegisterClassEx(&WndClsEx);

    hWnd = CreateWindowEx();

    return 0;
}
//---------------------------------------
```

- 2. 全部保存

### 10.2.2 窗口类名

要创建窗口，必须提供其名称，因为计算机中的其他事物都有名称。在应用程序中将使用两种主要类型的类名。如果


window you are creating is a known type of window, its class is already registered with the operating system. In this case you can provide it. If you are creating your own fresh class, which means you are in charge of its characteristics (properties), then define a null-terminated string as the class' name.

For a Win32 application, the class name of your main window must be provided to the lpszClassName member variable of your WNDCLASS or WNDCLASSEX variable. You can provide the name to the variable or declare a global null-terminated string. The name must also be passed to the lpszClassName argument of either the CreateWindow() or the CreateWindowEx() functions. Here is an example:

If you are creating an MFC application, the class name is passed as the first argument of the CFrameWnd::Create() method. You can use a null terminated string as done for the CreateWindow() or the CreateWindowEx() function. If you have initialized the window class and registered it using AfxRegisterWndClass(), you may have remembered that this function returns a null-terminated string. Therefore, you can pass its return value to the Create() method. This can be done as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;

    . . .

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                               WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, );
}
```

Once an application is created, although you can, you should refrain from ever changing the name of a class. It may take more than simply assigning a new value to the AfxRegisterWndClass() function.

## 实践学习：命名窗口类

- 1. To provide a name for the window being created, declare a null-terminated string variable. Initialize the lpszClassName member variable of your window application and pass it to the CreateWindowEx() function:

```
#include <windows.h>
============================================================
char StrClassName[] = "Win32Exercise";
// ==============================================================
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                         WPARAM wParam, LPARAM
                         lParam);
// ==============================================================
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    HWND     hWnd;
    WNDCLASSEX WndClsEx;

    . . .

    WndClsEx.hbrBackground = (HBRUSH)(COLOR_BACKGROUND + 1);
WndClsEx.lpszClassName = StrClassName;
WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);
RegisterClassEx(&WndClsEx);
hWnd = CreateWindowEx(0,
				StrClassName, );
return 0;
}
////////////////////////////////////////////////////////////
```

- 2. Save All

## 10.2.3 窗口名称

We saw in Lesson 2 that every window should have a name to easily identify it. For a main window, the name displays on the title bar of the frame.

The name is passed as the lpWindowName argument of either the CreateWindow() or the CreateWindowEx() functions. To do this, you can provide a null-terminated string to the argument or declare a global string. Here is an example:

```
const char *ClsName = "WndFund";
const char *WndName = "Application Name";
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam);
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
	LPSTR lpCmdLine, int nCmdShow)
{
	WNDCLASS	WndCls;
	...
	RegisterClass(&WndCls);
	CreateWindow(ClsName, WndName,
}
```

If you are creating an MFC application, to provide a name for the window, pass a null-terminated string as the second argument of the CFrameWnd::Create() method:

```
CMainFrame::CMainFrame()
{
	WNDCLASS WndCls;
	const char *StrWndName = "Application Name";
	...
	const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
														WndCls.hbrBackground, WndCls.hIcon);
	Create(StrClass, StrWndName);
}
```

## 实践学习：设置窗口名称

- 1. To provide a name for the window, declare and initialize a null-terminated string and pass its value as the lpWindowName argument of the CreateWindowEx() function:

```
#include <windows.h>

char StrClassName[] = "Win32Exercise";
char StrWndName[] = "Simple Win32 Application";
// ============================================================
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
WPARAM wParam, LPARAM
lParam);
// ============================================================
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow )
{
HWND hWnd;
WNDCLASSEX WndClsEx;

...

RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0,
StrClassName,
StrWndName, );

return 0;
}
// ============================================================
```

- 2. Save All

## 10.2.4 窗口样式

We had a formal introduction to windows styles in Lesson 2 and we reviewed all necessary styles to apply or not to apply to a main window. Once again, a WS_OVERLAPPEDWINDOW has a caption that displays the window name (if any). It is also equipped with the system menu, a thick frame, a system Minimize button, a system Maximize button, and a system Close button.

For a Win32 application, you can apply the WS_OVERLAPPEDWINDOW style as follows:

```
CreateWindow(ClsName, WndName, WS_OVERLAPPEDWINDOW,
```

For an MFC application, this style can be added as follows:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                                 WndCls.hbrBackground, WndCls.hIcon);

Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW);
}
```

Remember that, to apply a combination of styles, use the bitwise OR operator.

If you are designing a form or a dialog box, you can use the Properties window to visually select the styles you want to apply to the window:

![](img/8d750926e7c1e0d6ded8725292a4384d_297_0.png)

## 实践学习：创建重叠窗口

- 1. To create borders and a title bar for the window, apply the WS_OVERLAPPEDWINDOW style as follows:

```
// WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
//                LPSTR lpCmdLine, int nCmdShow )
{
    ...

    hWnd = CreateWindowEx(0,
                          StrClassName,
                          StrWndName,
                          WS_OVERLAPPEDWINDOW, );

    return 0;
}
// ============================================================
```

- 2. Save all

## 10.2.5 窗口位置和大小

As we learned in Lesson 2, the location of a window is defined by the distance from the left border of the monitor to the window's left border and its distance from the top border of the monitor to its own top border. The size of a window is its width and its height. These can be illustrated for a main window frame as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_298_0.png)

For a Win32 application, the original distance from the left border of the monitor is passed as the x argument to the **CreateWindow()** or the **CreateWindowEx()** function. The distance from top is specified using the y argument. The x and y arguments define the location of the window. The distance from the left border of the monitor to the right border of the window is specified as the nWidth argument. The distance from the top border of the monitor to the lower border of the window is specified with the nHeight value.

If you cannot make up your mind for these four values, you can use the **CW_USEDEFAULT** (when-Creating-the-Window-USE-the-DEFAULT-value) constant for either one or all four arguments. In such a case, the compiler would select a value for the argument.

For an MFC application, when calling the **CFrameWnd::Create()** method, the location and size of the frame window is specified as a RECT or CRect rectangle as we saw in Lesson 2. As done with the **CW_USEDEFAULT** constant, you can let the compiler decide on the rectangle by passing the rect argument as rectDefault. Here is an example:

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
    ...
    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
```





```cpp
WndCls.hbrBackground, WndCls.hIcon);
Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW, rectDefault);
}
```

随时可以通过调用 CWnd::GetWindowRect() 方法来获取矩形的位置和大小。其语法为：

```cpp
void GetWindowRect(LPRECT lpRect) const;
```

要使用此方法，请将 RECT 或 CRect 变量作为 lpRect 传递给它。该方法返回窗口的矩形属性。示例如下：

```cpp
void CMainFrame::OnViewLocationandsize()
{
    // TODO: Add your command handler code here
    CRect Recto;
    GetWindowRect(&Recto);
    char Str[80];
    sprintf(Str, "The window rectangle is:\nLeft: %d\nTop: %d\n%d\nWidth: %d\nHeight: %d", Recto.left, Recto.top, Recto.Width(), Recto.Height());
    MessageBox(Str);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_299_0.png)

如果使用 AppWizard 创建了应用程序，它会为框架设置一个默认矩形（实际上，left 和 top 值是随机选择的）。无论是使用 CFrameWnd::Create() 方法还是 AppWizard 创建了框架，都可以从 PreCreateWindow() 事件重新定义其位置和大小。由于此事件在 CFrameWnd::Create 之后但在窗口显示之前被调用，因此其值会应用到窗口。CWnd::PreCreateWindow() 事件的语法为（此事件从 CWnd 继承，但 CFrameWnd 与任何其他需要它的类一样，会对其进行重写并提供与窗口框架相关的自身功能）：

```cpp
virtual BOOL PreCreateWindow(CREATESTRUCT& cs);
```

此事件以 CREATESTRUCT 对象作为参数。该结构定义如下：

```cpp
typedef struct tagCREATESTRUCT {
    LPVOID lpCreateParams;
    HANDLE hInstance;
    HMENU hMenu;
    HWND hwndParent;
    int      cy;
    int      cx;
    int      y;
    int      x;
    long     style;
    LPCSTR   lpszName;
    LPCSTR   lpszClass;
    DWORD    dwExStyle;
} CREATESTRUCT;
```

可以看到，该结构的成员变量与 Win32 的 CreateWindow() 和 CreateWindowEx() 函数的参数非常相似。其成员变量对应关系如下：

| CREATESTRUCT | CreateWindow 和 CreateWindowEx | 含义 |
|---|---|---|
| x | x | 从显示器左边框到窗口框架左边框的距离 |
| y | y | 从显示器顶边框到窗口框架顶边框的距离 |
| cx | nWidth | 从显示器左边框到窗口框架右边框的距离 |
| cy | nHeight | 从显示器顶边框到窗口框架底边框的距离 |

因此，在 **CFrameWnd::PreCreateWindow()** 事件中，为窗口的位置和大小分配所需值。在以下示例中，窗口的原始尺寸设置为 450x325（宽 x 高）：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;

    // TODO: Modify the Window class or styles here by modifying
    //  the CREATESTRUCT cs
    cs.cx = 450;
    cs.cy = 325;

    return TRUE;
}
```

当然，也可以使用 **PreCreateWindow()** 事件来自定义窗口框架的外观。

创建普通窗口（即重叠窗口）后，它会显示标题栏、系统按钮和边框。如前所述，如果使用 AppWizard 创建了应用程序，窗口可能出现在随机位置，但你可以控制该位置。如果希望窗口位于屏幕中央，请调用 **CWnd::CenterWindow()** 方法。其语法为：

```cpp
void CenterWindow(CWnd* pAlternateOwner = NULL);
```

默认情况下，此方法会将调用者（调用它的窗口）定位在主窗口（也称为所有者）的中间。对于窗口的主框架，所有者将是显示器屏幕。只要窗口由另一个窗口拥有，编译器就可以找到它并相应地定位。因此，可以省略 pAlternateOwner 参数。

应该在创建窗口的事件中调用 CenterWindow() 方法。对于框架，这将是 OnCreate 事件。示例如下：

```cpp
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    // ...
    CenterWindow();
    return 0;
}
```

如果希望调用者相对于另一个窗口居中定位，请获取该窗口的句柄，并将其作为 pAlternateOwner 参数传递。

当窗口在屏幕上显示时，用户可以通过拖动其标题栏来更改其位置。这将更改其 **CREATESTRUCT::x** 或 rect::left 参数。如果不希望用户更改窗口的位置，可以采取的一种措施是阻止鼠标捕获（即获取所有权）标题栏。可以通过调用 Win32 **ReleaseCapture()** 函数来实现。其语法为：

```cpp
BOOL ReleaseCapture(VOID);
```

调用此函数时，访问它的事件将阻止鼠标捕获鼠标所定位的对象。尽管如此，如果函数成功，则返回 TRUE。如果因某种原因失败，则返回 FALSE。因为移动窗口时会发送 **WM_MOVE** 消息，因此可以使用它来调用此函数。示例如下：

```cpp
void CMainFrame::OnMove(int x, int y)
{
    CFrameWnd::OnMove(x, y);
    ReleaseCapture();
    // TODO: Add your message handler code here
}
```

要更改窗口的尺寸，用户可以单击并拖动其边框之一。假设你不希望用户更改窗口大小。如果删除系统按钮和/或系统菜单，用户仍然可以调整其大小。可采用的一种解决方案是在 **WM_SIZE** 事件上调用 **ReleaseCapture()** 函数。这样，每当用户抓住边框并开始拖动时，鼠标就会失去对边框的控制：

```cpp
void CMainFrame::OnSize(UINT nType, int cx, int cy)
{
    CFrameWnd::OnSize(nType, cx, cy);

    ReleaseCapture();
    // TODO: Add your message handler code here
}
```

用户更改窗口大小的另一种方式是将其最小化。如你肯定已经知道，要最小化窗口，用户单击系统最小化按钮 [icon]。如果随时想了解窗口是否已最小化，可以调用 **CWnd::IsIconic()** 方法。其语法为：

```cpp
BOOL IsIconic() const;
```

如果窗口已最小化，此方法返回 TRUE。否则返回 FALSE。

如果不希望用户能够最小化窗口，可以在创建窗口时省略 **WS_MINIMIZEBOX** 样式。

如果希望用户能够最大化窗口，请添加 **WS_MAXIMIZEBOX** 样式。具体做法如下：

```cpp
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";

    ...

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
    WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, StrWndName,
    WS_OVERLAPPED | WS_CAPTION |
    WS_SYSMENU | WS_THICKFRAME |
    WS_MAXIMIZEBOX, rectDefault);
}
```

- 7. 随时可以调用 **CWnd::IsZoomed()** 方法来查找窗口是否已最大化。其语法为：

```cpp
BOOL IsZoomed() const;
```

如果窗口已最大化，此方法返回 TRUE。否则返回 FALSE。

如果使用 AppWizard 创建了应用程序，则所有系统按钮都会添加到框架。如果要删除某个样式，请使用 **CFrameWnd::PreCreateWindow()** 事件。在以下示例中，框架上删除了系统最小化按钮：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if (!CFrameWnd::PreCreateWindow(cs))
        return FALSE;
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs

    cs.style &= ~WS_MINIMIZEBOX;

    return TRUE;
}
```

同样，可以删除系统最大化按钮。

如果允许使用系统按钮，用户可以随意最小化和最大化窗口。为此，除了系统按钮外，用户还可以双击窗口标题栏，或单击其最大化菜单项（可以从窗口的系统图标中单击，也可以在右键单击任务栏上的其按钮后单击）。当窗口最大化时，框架将调整大小以占据整个显示器区域，以左上角为原点。

当用户决定最大化窗口时，框架会发送 **WM_GETMINMAXINFO** 消息，其含义类似于“用户希望我最大化。我该怎么办？”。此消息会产生 **OnGetMinMaxInfo()** 事件。如果应用程序未给出任何特定指令，窗口将被最大化。如果希望在窗口正式最大化之前执行某些操作，可以拦截 **OnGetMinMaxInfo()** 事件。请记住，如果要防止窗口被最小化或最大化，应从其样式中删除最小化（**WS_MINIMIZEBOX**）或最大化（**WS_MAXIMIZEBOX**）按钮。

如果希望控制用户想要最大化时窗口可以具有的最小和/或最大尺寸，请在 **OnGetMinMaxInfo()** 事件中设置所需尺寸。其语法为：

```cpp
afx_msg void OnGetMinMaxInfo(MINMAXINFO FAR* lpMMI);
```

与窗口最大化尺寸相关的信息（包括其可以具有的最大尺寸）存储在名为 MINMAXINFO 的结构中。MINMAXINFO 结构定义如下：

```cpp
typedef struct tagMINMAXINFO {
    POINT ptReserved;
    POINT ptMaxSize;
    POINT ptMaxPosition;
    POINT ptMinTrackSize;
    POINT ptMaxTrackSize;
} MINMAXINFO;
```

**MINMAXINFO** 类型的变量会传递给 **OnGetMinMaxInfo()** 事件。

**ptReserved** 成员变量是保留的，从不使用。

**ptMaxSize** 值是最大宽度和最大高度。要指定此值，可以访问 **ptMaxSize** 点值的 x 成员变量并分配所需值。示例如下：



```cpp
void CMainFrame::OnGetMinMaxInfo(MINMAXINFO FAR* lpMMI)
{
    // TODO: Add your message handler code here and/or call default
    lpMMI->ptMaxSize.x = 450;
    lpMMI->ptMaxSize.y = 925;

    CFrameWnd::OnGetMinMaxInfo(lpMMI);
}
```

ptMaxPosition 成员变量是窗口最大化时的位置。通常，当窗口最大化时，它会从显示器屏幕的左上角开始占据。ptMaxPosition 允许您更改该默认行为。ptMaxPosition.x 是从显示器左边框到最大化窗口左边框的距离。ptMaxPosition.y 是从显示器顶边框到最大化窗口顶边框的距离。

ptMinTrackSize 成员变量是窗口最大化时必须具有的最小尺寸。通常，当窗口框架最大化时，它会占据整个屏幕区域。可以使用此成员变量来控制该尺寸。ptMinTrackSize.x 是最小宽度。ptMinTrackSize.y 是最小高度。

ptMaxTrackSize 成员变量是窗口最大化时必须具有的最大尺寸。ptMaxTrackSize.x 是最大宽度。ptMaxTrackSize.y 是最大高度。

## 实践学习：设置窗口位置和尺寸

- 1. 使用 CW_USEDEFAULT 常量按如下方式将默认位置和尺寸应用于窗口：

```
//-----------------------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    ...

    hWnd = CreateWindowEx(0,
                          StrClassName,
                          StrWndName,
                          WS_OVERLAPPEDWINDOW,
                          CW_USEDEFAULT,
                          CW_USEDEFAULT,
                          CW_USEDEFAULT,
                          CW_USEDEFAULT,
                          CW_USEDEFAULT, );

    return 0;
}
//-----------------------------------------------
```

- 2. 保存所有

### 10.2.6 窗口的父级

如果您创建的窗口有父窗口，请获取其句柄，并将其作为 Win32 应用程序中 CreateWindow() 或 CreateWindowEx() 函数的 hWndParent 参数传递。如果您创建的是应用程序的主窗口，则它没有父窗口。在这种情况下，将 hWndParent 传递为 NULL。

如果您创建的是 MFC 应用程序，请将父窗口的句柄作为 **Create()** 方法的 pParentWnd 参数传递。对于迄今为止创建的主框架，请将此参数指定为 NULL：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
    ...
    Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW, rectDefault, NULL);
}
```

## 实践学习：设置应用程序的父级

- 1. 由于当前窗口没有父窗口或所有者，请将 NULL 常量作为父窗口传递：

/////////////////////////////////////////////////////////////////////////////
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
    LPSTR lpCmdLine, int nCmdShow )
{
    ...
    hWnd = CreateWindowEx(0,
        StrClassName,
        StrWndName,
        WS_OVERLAPPEDWINDOW,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        CW_USEDEFAULT,
        NULL, );
    return 0;
}
/////////////////////////////////////////////////////////////////////////////

- 2. 保存所有

### 10.2.7 窗口的菜单

如果您希望窗口显示菜单，请先创建或设计资源菜单。Visual C++ 提供了一种设计基本菜单的便捷方法。为此，请显示“添加资源”对话框并选择“菜单”。然后添加所需的项目。

创建菜单后，将其名称分配给 Win32 变量的 WNDCLASS 变量的 lpszMenuName 名称。如果您已创建菜单并为其指定了标识符，请使用 MAKEINTRESOURCE 宏将其转换。如果您创建的是子窗口，并且需要在显示该子窗口时显示其特定菜单，请创建其菜单，并将其句柄作为 CreateWindow() 或 CreateWindowEx() 函数的 hMenu 参数传递。否则，将此参数传递为 NULL。

如果您创建的是 MFC 应用程序，并且希望主窗口显示菜单，请按需设计菜单并创建其资源。然后将菜单名称作为 Create() 方法的 lpszMenuName 参数传递。如果您想使用菜单的标识符，请将其 ID 传递给 MAKEINTRESOURCE 宏。可以按如下方式执行此操作：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc = AfxWndProc;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
    WndCls.hIcon = AfxGetApp()->LoadStandardIcon(IDI_WARNING);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.hbrBackground = (HBRUSH)GetStockObject(WHITE_BRUSH);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.lpszMenuName = MAKEINTRESOURCE(IDR_MENU1);

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                               WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW, rectDefault,
           NULL, MAKEINTRESOURCE(IDR_MENU1));
}
```

为确保窗口已创建，可以检查其返回值。

如果 Win32 应用程序的 CreateWindow() 或 CreateWindowEx() 函数成功创建窗口，则它将返回所创建窗口的句柄。您可以使用 `if` 条件语句检查此有效性。示例如下：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow)
{
    HWND hWnd;
    WNDCLASS WndCls;

    ...

    RegisterClass(&WndCls);

    hWnd = CreateWindow(ClsName,
                        WndName,
                        WS_OVERLAPPEDWINDOW,
                        CW_USEDEFAULT,
                        CW_USEDEFAULT,
                        CW_USEDEFAULT,
                        CW_USEDEFAULT,
                        CW_USEDEFAULT,
                        NULL,
                        NULL,
                        hInstance,
                        NULL);

    if( !hWnd ) // If the window was not created,
        return 0; // stop the application
}
```

对于 MFC 应用程序，**Create()** 方法在窗口创建成功时返回 TRUE，否则返回 FALSE。因此，您可以使用 `if` 条件语句来确定窗口是否成功创建。示例如下：

```
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Windows Fundamentals";
    const char *StrClassName;

    WndCls.style = CS_VREDRAW | CS_HREDRAW;
    WndCls.lpfnWndProc = AfxWndProc;
    WndCls.cbClsExtra = 0;
    WndCls.cbWndExtra = 0;
    WndCls.hInstance = AfxGetInstanceHandle();
    WndCls.hIcon = AfxGetApp()->LoadStandardIcon(IDI_WARNING);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.hbrBackground = (HBRUSH)GetStockObject(WHITE_BRUSH);
    WndCls.hCursor = AfxGetApp()->LoadStandardCursor(IDC_CROSS);
    WndCls.lpszMenuName = MAKEINTRESOURCE(IDR_MENU1);
    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
    WndCls.hbrBackground, WndCls.hIcon);

    if( !Create(StrClass, StrWndName, WS_OVERLAPPEDWINDOW, rectDefault,
    NULL, MAKEINTRESOURCE(IDR_MENU1) ) )
    return;
}
```

## 实践学习：完成窗口创建

- 1. 要完成窗口的创建，请按如下方式更改 **WinMain()** 函数：

```
//
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
    LPSTR lpCmdLine, int nCmdShow )
{
    HWND hWnd;
    WNDCLASSEX WndClsEx;

    WndClsEx.cbSize = sizeof(WNDCLASSEX);
    WndClsEx.style = CS_HREDRAW | CS_VREDRAW;
    WndClsEx.lpfnWndProc = WndProc;
    WndClsEx.cbClsExtra = 0;
    WndClsEx.cbWndExtra = 0;
    WndClsEx.hInstance = hInstance;
    WndClsEx.hIcon = LoadIcon(NULL, IDI_APPLICATION);
    WndClsEx.hCursor = LoadCursor(NULL, IDC_CROSS);
    WndClsEx.hbrBackground = (HBRUSH)(COLOR_BACKGROUND + 1);
    WndClsEx.lpszMenuName = NULL;
    WndClsEx.lpszClassName = StrClassName;
    WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);
```





```
RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0,
    StrClassName,
    StrWndName,
    WS_OVERLAPPEDWINDOW,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    NULL,
    NULL,
    hInstance,
    NULL);

if( !hWnd )
    return 0;

}
//--------------------------------
```

- 2. 保存所有

## 10.2.8 窗口显示

一旦窗口已创建且创建成功，您就可以将其显示给用户。这是通过调用 ShowWindow() 函数来完成的。该函数的 Win32 版本具有以下语法：

```
BOOL ShowWindow(HWND hWnd, int nCmdShow);
```

hWnd 参数是您要显示的窗口的句柄。它可以是 CreateWindow() 或 CreateWindowEx() 函数返回的窗口。

nCmdShow 指定窗口必须如何显示。它使用上述 nCmdShow 值之一。

为了在屏幕上显示其存在，窗口必须被绘制。这可以通过调用 UpdateWindow() 函数来完成。其语法是：

```
BOOL UpdateWindow(HWND hWnd);
```

此函数只需要知道哪个窗口需要绘制。该窗口由其句柄指定。

## 实践学习：显示窗口

- 1. 要显示窗口，请按如下方式调用 ShowWindow() 和 UpdateWindow() 函数：

```
//--------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
    LPSTR lpCmdLine, int nCmdShow )
{
    HWND hWnd;
```

```
WNDCLASSEX WndClsEx;

. . .

if( !hWnd )
    return 0;

ShowWindow(hWnd, nCmdShow);
UpdateWindow(hWnd);

return 0;
}
//////////////////////////////////////////////////////////////
```

- 2. 保存所有

## 10.2.9 考虑窗口消息

一旦窗口已创建，用户就可以使用它。这是通过用户使用鼠标单击对象或按键盘上的按键来完成的。窗口发送的消息由应用程序接收。该应用程序必须分析、翻译和解码消息，以了解哪个对象发送了消息以及消息包含什么内容。为此，应用程序使用 GetMessage() 函数。其语法是：

```
BOOL GetMessage(LPMSG lpMsg, HWND hWnd, UINT wMsgFilterMin, UINT wMsgFilterMax);
```

lpMsg 参数是指向 MSG 结构的指针。

hWnd 参数标识哪个窗口发送了消息。如果要处理所有窗口的消息，请将此参数传递为 NULL。

wMsgFilterMin 和 wMsgFilterMax 参数指定将被处理的消息值。如果要考虑所有消息，请将它们各自传递为 0。

MSG 结构定义如下：

```
typedef struct tagMSG {
    HWND    hWnd;
    UINT    message;
    WPARAM  wParam;
    LPARAM  lParam;
    DWORD   time;
    POINT   pt;
} MSG, *PMSG;
```

消息发送后，应用程序使用 TranslateMessage() 函数对其进行分析。其语法是：

```
BOOL TranslateMessage(CONST MSG *lpmsg);
```

此函数以传递给 GetMessage() 函数的 MSG 对象作为参数并对其进行分析。如果此函数成功翻译消息，则返回 TRUE。如果它无法识别和翻译消息，则返回 FALSE。

消息解码后，应用程序必须将其发送到窗口过程。这是使用 **DispatchMessage()** 函数完成的。其语法是：

```
LRESULT DispatchMessage(CONST MSG *lpMsg);
```

此函数也以传递给 **GetMessage()** 并由 **TranslateMessage()** 分析的 **MSG** 对象作为参数。此 DispatchMessage() 函数将 lpMsg 消息发送到窗口过程。窗口过程对其进行处理并返回结果，该结果成为该函数的返回值。通常，当窗口过程接收到消息时，它会与发送消息的控件建立关系并开始处理它。当窗口过程处理完消息时，问题已解决（或中止）。这意味着，当窗口过程返回其结果时，消息不再是问题。因此，您通常（如果有的话）不需要检索 **DispatchMessage()** 函数的结果。

消息的这种翻译和分发是一个持续的过程，只要您的应用程序在运行且有人在使用它，该过程就会继续。因此，应用程序使用 while 循环来持续检查新消息。此行为可以按如下方式实现：

```
while (GetMessage(&Msg, NULL, 0, 0) )
{
   TranslateMessage(&Msg);
   DispatchMessage(&Msg);
}
```

如果 **WinMain()** 函数成功创建应用程序和窗口，它将返回应用程序中使用的 **MSG** 的 **wParam** 值。

## 实践学习：完成应用程序

- 1. 要完成应用程序，请按如下方式完成它：

```
#include <windows.h>
//---------------------------------------
char StrClassName[] = "Win32Exercise";
char StrWndName[] = "Simple Win32 Application";
//---------------------------------------
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                      WPARAM wParam, LPARAM lParam);
//---------------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                    LPSTR lpCmdLine, int nCmdShow )
{
   MSG      Msg;
   HWND     hWnd;
   WNDCLASSEX WndClsEx;

   WndClsEx.cbSize       = sizeof(WNDCLASSEX);
   WndClsEx.style        = CS_HREDRAW | CS_VREDRAW;
   WndClsEx.lpfnWndProc  = WndProc;
   WndClsEx.cbClsExtra   = 0;
   WndClsEx.cbWndExtra   = 0;
   WndClsEx.hInstance    = hInstance;
   WndClsEx.hIcon        = LoadIcon(NULL, IDI_APPLICATION);
   WndClsEx.hCursor      = LoadCursor(NULL, IDC_CROSS);
   WndClsEx.hbrBackground = (HBRUSH)( COLOR_BACKGROUND + 1 );
```

```
WndClsEx.lpszMenuName = NULL;
WndClsEx.lpszClassName = StrClassName;
WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);

RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0,
    StrClassName,
    StrWndName,
    WS_OVERLAPPEDWINDOW,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    CW_USEDEFAULT,
    NULL,
    NULL,
    hInstance,
    NULL);

if (!hWnd )
    return 0;

ShowWindow(hWnd, nCmdShow);
UpdateWindow(hWnd);

while (GetMessage(&Msg, NULL, 0, 0) )
{
    TranslateMessage(&Msg);
    DispatchMessage(&Msg);
}

return 0;
}
```

```
//--------------------------------------
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM lParam)
{
    switch(Msg)
    {
    case WM_DESTROY:
        PostQuitMessage(WM_QUIT);
        break;
    default:
        return DefWindowProc(hWnd, Msg, wParam, lParam);
    }
    return 0;
}
//--------------------------------------
```

- 2. 要测试应用程序，如果您使用的是 MSVC 6，在主菜单上单击 Build -> Set Active Configuration，然后在 Set Active Project Configuration 对话框中单击 Win32B Win32 Release：

![](img/8d750926e7c1e0d6ded8725292a4384d_312_0.png)

如果您使用的是 MSVC 7，在主菜单上单击 Build -> Configuration Manager。在 Configuration Manager 对话框中，单击 Active Solution Configuration 组合框的箭头并选择 Release

![](img/8d750926e7c1e0d6ded8725292a4384d_312_1.png)

- 3. 单击 OK 或 Close
- 4. 执行应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_313_0.png)

- 5. 返回 MSVC 并保存所有内容

## 10.3 迷你框架窗口

### 10.3.1 简介

迷你框架是一个窗口，主要用作伴随另一个窗口（即应用程序的主对象）的浮动对象。它看起来像我们迄今所见的带有边框和客户区的普通框架窗口，但迷你框架窗口被用作工具而不是主窗口。出于此功能，它没有系统最小化和最大化按钮。作为工具窗口，它带有短标题栏，并配备了系统关闭按钮。

### 10.3.2 创建迷你框架窗口

迷你框架窗口基于 CMiniFrameWnd 类。要创建迷你框架窗口，首先声明 CMiniFrameWnd 的变量或指针。您可以使用 AfxRegisterWndClass() 函数定义其类。然后，您可以将该函数的返回值传递给其 Create() 方法。该方法的语法是：

```
virtual BOOL Create(
    LPCTSTR lpszClassName,
    LPCTSTR lpWindowName,
    DWORD dwStyle,
    const RECT& rect,
    CWnd* pParentWnd = NULL,
    UINT nID = 0
);
```

lpClassName 参数应为 AfxRegisterWndClass() 函数返回的值。

lpWindowName 是窗口标题栏中显示的标题。

dwStyle 参数是要应用于窗口的样式。通常，它会使用普通窗口的常规样式，但许多样式无效。例如，无论您


添加最小化和最大化按钮与否，它们都无法显示。你应仅使用以下组合：WS_POPUP | WS_CAPTION | WS_SYSMENU。除了常规窗口样式外，你还应将它们与以下一种或多种特殊样式组合：

- MFS_MOVEFRAME：使用此样式时，如果用户单击并拖动框架的任意一边，框架将开始移动，其反应与用户拖动标题栏相同。如果应用此样式，即使其他样式允许，用户也无法调整框架大小
- MFS_4THICKFRAME：此样式禁止用户调整迷你框架的大小
- MFS_SYNCACTIVE：此样式确保在父窗口激活时激活迷你框架
- MFS_THICKFRAME：这将创建一个粗框架，并在必要时允许用户调整其大小，前提是未使用 MFS_MOVEFRAME
- MFS_BLOCKSYSMENU：这将禁用对系统菜单的访问

rect 参数指定框架窗口的位置和尺寸。

pParentWnd 参数是窗口的 CWnd 父级。此参数不是必需的。

nID 参数是迷你框架窗口的标识符。它不是必需的。

除了 Create() 方法，CMiniFrameWnd 类还提供 CreateEx() 成员函数来创建迷你框架窗口。

以下是示例：

```
void CMiniFrame2Dlg::OnBnClickedMiniframeBtn()
{
    // TODO: Add your control notification handler code here
    CMiniFrameWnd *MFW = new CMiniFrameWnd;
    CString StrClassName = AfxRegisterWndClass(
        CS_HREDRAW | CS_VREDRAW | CS_DBLCLKS,
        LoadCursor(NULL, IDC_ARROW),
        (HBRUSH)GetStockObject(COLOR_BTNFACE+1),
        LoadIcon(NULL, IDI_APPLICATION));

    MFW->CreateEx(0,
        StrClassName,
        "Small Application",
        WS_POPUP | WS_CAPTION | WS_SYSMENU |
        MFS_BLOCKSYSMENU,
        CRect(100, 100, 350, 420));

    MFW->ShowWindow(SW_SHOW);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_316_0.png)

## 第 11 章：Windows 控件简介

- 控件基础
- 父控件
- Windows 控件
- 控件样式和常用属性
- 扩展样式

### 11.1 控件基础

#### 11.1.1 简介

在本书中，Windows 控件（简称控件）是显示内容或作为应用程序一部分，并允许用户与计算机交互的对象。本书将介绍各种类型的控件：

- 文本型控件是主要功能是向用户显示文本或从用户请求文本的对象
- 列表型控件显示项目列表
- 进度型控件用于显示操作的进度
- 静态控件可用于显示颜色、图片或不属于上述类别的其他内容

为了使应用程序尽可能高效，你将根据需要添加控件。许多控件已经可用，你可以简单地自定义其行为和外观。有时你需要为特定任务或更好的外观添加控件。如果没有此类控件，你可能需要自行创建。

控件成为应用程序一部分的主要方式有两种。在设计时（即你直观创建应用程序的时期），你将选择控件并将其放置在宿主上。另一种技术称为运行时，即以编程方式创建控件。在这种情况下，你必须编写所有指定控件外观和行为的代码。

#### 实践学习：控件简介

1. 启动 Visual Studio 或 Visual C++，创建名为 Win32C 的新空 Win32 项目
2. 创建名为 Exercise 的 C++ 源文件，并在其中键入以下内容：

```
////////////////////////////////////////////
#include <windows.h>
//--------------------------------------------
char strClassName[] = "WndCtrls";
char strWndName[]   = "Windows Controls";
//--------------------------------------------
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg,
                         WPARAM wParam, LPARAM lParam);
//--------------------------------------------
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
                   LPSTR lpCmdLine, int nCmdShow )
{
    MSG     Msg;
    HWND    hWnd;
    WNDCLASSEX WndClsEx;
```

| WndClsEx.cbSize | = sizeof(WNDCLASSEX); |
|-----------------|-----------------------|
| WndClsEx.style | = CS_HREDRAW \| CS_VREDRAW; |

```
WndClsEx.lpfnWndProc = WndProc;
WndClsEx.cbClsExtra = 0;
WndClsEx.cbWndExtra = 0;
WndClsEx.hInstance = hInstance;
WndClsEx.hIcon = LoadIcon(NULL, IDI_APPLICATION);
WndClsEx.hCursor = LoadCursor(NULL, IDC_ARROW);
WndClsEx.hbrBackground = (HBRUSH)(COLOR_BTNFACE + 1);
WndClsEx.lpszMenuName = NULL;
WndClsEx.lpszClassName = StrClassName;
WndClsEx.hIconSm = LoadIcon(NULL, IDI_APPLICATION);
RegisterClassEx(&WndClsEx);

hWnd = CreateWindowEx(0, StrClassName, StrWndName,
                      WS_OVERLAPPEDWINDOW ,
                      340, 200,
                      240, 320,
                      NULL, NULL, hInstance, NULL);

ShowWindow(hWnd, nCmdShow);
UpdateWindow(hWnd);

while (GetMessage(&Msg, NULL, 0, 0) )
{
    TranslateMessage(&Msg);
    DispatchMessage(&Msg);
}

return 0;
}
//________________________________________________________________________
LRESULT CALLBACK WndProc(HWND hWnd, UINT Msg, WPARAM wParam, LPARAM
                         lParam)
{
    switch (Msg)
    {
        case WM_DESTROY :
            PostQuitMessage(WM_QUIT);
            break;
        default :
            return DefWindowProc(hWnd, Msg, wParam, lParam);
    }
    return 0;
}
//________________________________________________________________________
```

3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_319_0.png)

4. 关闭它并返回 MSVC

#### 11.1.2 父子窗口关系

在应用程序中，你将处理两种类型的窗口或控件。此处所述的类型由窗口与应用程序中其他窗口的关系定义：

> **父级**：当存在或可能存在依赖于它的其他窗口时，该窗口称为父级。例如，如果你查看 Visual C++ 的工具栏，它配备了按钮。工具箱是按钮的父级。创建父级时，它会“赋予”其他可依赖于它的窗口“生命”。你将使用的最常见父级是窗体和对话框。

> **子级**：当窗口的存在及其可见性依赖于另一个称为其父级的窗口时，该窗口称为子级。创建、激活或显示父级时，它会赋予其子级存在性和可见性。隐藏父级时，也会隐藏其子级。如果父级移动，子级会随之移动。子级在父级内保持其位置和尺寸。销毁父级时，也会销毁其子级（有时此过程并不那么顺畅；父级可能使子级不可用，但父级销毁后子级曾占用的内存空间可能仍在被使用，有时充满垃圾数据，但此类内存在你显式回收之前可能不可用于其他应用程序）。

子控件依赖于父级，因为父级“承载”、“保持”或托管它们。你在应用程序中使用的所有 Windows 控件都是子控件。子窗口也可以是另一个控件的父级。例如，Visual Studio 的标准工具栏是其上按钮的父级。如果关闭或隐藏工具栏，其子级将消失。同时，工具栏是应用程序框架的子级。如果关闭应用程序，工具栏将随其自身子级一起消失。在此示例中，工具栏是框架的子级，但它是其按钮的父级。

> 重要的是要理解，此处讨论的父级和子级是指窗口，而不是类：


- CButton 类基于 CWnd。因此，CWnd 是 CButton 的父类。
- 当按钮放置在窗体上时，该窗体（基于 CView，间接）是按钮的父窗口，而不是其类父类。

如果你正在创建独立窗口，就像我们迄今对框架所做的那样，可以简单地调用其 Create() 方法并定义其特性。这样的类或窗口是充当父级的理想候选者。

### 11.2 父控件

### 11.2.1 定义

当对象的主要工作是承载其他控件时，该对象被称为父级或容器。这是通过向其添加结构来实现的。除了 WNDCLASS 的所有特性外，WNDCLASSEX 结构要求你指定结构的大小，并允许你为应用程序设置一个小图标。

除了 CreateWindow() 函数，Win32 库还提供了可用于创建窗口的 CreateWindowEx() 函数。再次，CreateWindowEx() 函数具有以下语法：

```
HWND CreateWindowEx(
    DWORD dwExStyle,
    LPCTSTR lpClassName,
    LPCTSTR lpWindowName,
    DWORD dwStyle,
    int x,
    int y,
    int nWidth,
    int nHeight,
    HWND hWndParent,
    HMENU hMenu,
    HINSTANCE hInstance,
    LPVOID lpParam
);
```

### 11.2.2 父窗口样式

父对象的角色对其承载的其他控件非常重要。基于此，父窗口必须具备一些有价值的特性。例如，你必须提供关闭父窗口的方式。如果需要，你也可以允许移动父窗口。这通常由用户拖动框架或对话框的标题栏来完成。如果父级是工具箱，你可以使其可停靠，在这种情况下，它可以被移动并定位到框架窗口的各个部分。你也可以允许用户通过拖动对话框等父级的主体来移动它。我们将在学习对话框时回顾父窗口的特性。

## 11.3 Windows 控件

### 11.3.1 简介

要创建控件，可以使用 **CreateWindow()** 或 **CreateWindowEx()** Win32 函数。执行此操作时，必须指定控件的名称。为帮助你完成此操作，Win32 库提供了可用于创建控件的已定义类名。

我们已经看到，在创建窗口时，需要声明其句柄并使用 **CreateWindow()** 或 **CreateWindowEx()** 函数对其进行初始化。如果窗口创建成功，函数将返回一个窗口句柄。如果创建的控件是父级，其句柄可以用作 _hWndParent_ 参数。操作方法如下：

```
HWND hWndParent;

// Create the parent window
hWndParent = CreateWindowEx(0, ClassName, StrWndName,
                            WS_OVERLAPPEDWINDOW,
                            0, 100, 140, 320,
                            NULL, NULL, hInstance, NULL);

// Create a window
CreateWindowEx(0, WndClassName, CaptionOrText,
               ChildStyle, Left, Top, Width, Height,
               hWndParent, NULL, hInstance, NULL);
```

声明父窗口句柄的原因是为了让你以后可以引用它。同样，如果你需要引用应用程序中的任何控件，应该定义其自身的句柄：

```
HWND hWndParent, hWndChild ;

// Create the parent window
hWndParent = CreateWindowEx(0, ClassName, StrWndName,
                            WS_OVERLAPPEDWINDOW,
                            0, 100, 140, 320,
                            NULL, NULL, hInstance, NULL);

// Create a window
hWndChild = CreateWindowEx(0, WndClassName, CaptionOrText,
                           ChildStyle, Left, Top, Width, Height,
                           hWndParent, NULL, hInstance, NULL);
```

### 11.3.2 控件创建选项

为了允许用户与计算机交互，你为应用程序配备必要的控件。控件位于父窗口的客户区中。向应用程序添加控件的最简单技术是从控件工具箱中选取控件并将其定位在父窗口上。为帮助你完成此操作，Visual C++ 在控件工具箱上提供了一系列现成对象：

| Visual C++ 6 控件 | Visual C++ 7 控件 |
|-------------------|-------------------|
| ![](img/8d750926e7c1e0d6ded8725292a4384d_322_0.png) | ![](img/8d750926e7c1e0d6ded8725292a4384d_322_1.png) |

向应用程序添加控件的第二个选项是以编程方式创建它。为此，可以调用 CreateWindow() 或 CreateWindowEx() 函数。

MFC 库中所有可见控件都基于 CWnd 类。该类配备了常规窗口对象所需的所有主要功能。作为所有可见窗口类的父级，它为其他控件提供属性和方法以实现其外观和行为。要使用 CWnd 类，你有多种选择：

- 可以直接从 CWnd 派生一个类
- 可以使用 CWnd 派生的类之一（CView、CFrameWnd 等）
- 可以从 CWnd 派生的类之一派生一个类；例如，可以基于 CStatic 创建一个类
- 可以在应用程序中直接声明一个 CWnd 变量，并使用你选择的类对其进行初始化

要使用已知类创建控件，必须声明控件所基于的类的变量。每个控件都基于特定类，该类直接或间接派生自 CWnd。此类声明的示例如下：

```
void CParentLoader::TodaysMainEvent()
{
    CStatic Label;
}
```

也可以将变量声明为指针。在这种情况下，请确保使用 new 运算符初始化该类。示例如下：

```
void CParentLoader::TodaysMainEvent()
{
    CStatic *Label = new CStatic;
}
}
```

根据继承和多态规则，还可以将指针声明为 **CWnd**，但使用所需的类对其进行初始化。示例如下：

```
void CParentLoader::TodaysMainEvent()
{
    CWnd* Panel = new CStatic;
}
```

声明变量后，可以调用 **CWnd::Create()** 方法来初始化控件。该方法的语法如下：

```
virtual BOOL Create(LPCTSTR lpszClassName, LPCTSTR lpszWindowName,
    DWORD dwStyle, const RECT& rect, CWnd* pParentWnd,
    UINT nID, CCreateContext* pContext = NULL);
```

要创建更高级的控件，可以使用 **CWnd::CreateEx()** 方法。

子窗口对程序其他部分的可用性由创建控件的作用域定义。如果在父类的事件或方法中创建控件，则只能在该事件内部访问它。尝试在外部访问将产生错误。如果要从多个事件或方法访问子窗口或依赖窗口，必须将其全局创建。这通常通过在父类中声明变量或指针来完成。

声明变量后，要对其进行初始化，请调用其 **Create()** 方法。该方法的语法取决于用于创建窗口的类。初始化窗口后，它可能会变为活动状态，具体取决于分配给它的样式或属性。

你可以使用的另一种技术是从控件派生一个类，其行为和外观可以作为你控件的基础。例如，可以按以下方式派生控件：

```
class CColoredLabel : public CStatic
{
public:
    CColoredLabel();
    virtual ~CColoredLabel();

    DECLARE_MESSAGE_MAP();
};
```

像上面的 CColoredLabel 这样的类可让你访问基类的 **公共** 和 **受保护** 属性和方法。要在应用程序中使用新类，请从中声明一个变量并调用 **Create()** 方法。

## 实践学习：控件简介

- 1. 要创建新应用程序，在主菜单上单击 File -> New -> Project...
- 2. 单击 MFC Application。将应用程序 Name 设置为 **控件** 并单击 OK
- 3. 将 **应用程序类型** 设置为 **基于对话框** 并单击 Finish
- 4. 在对话框上，单击 TODO 行并按键盘上的 Delete





+ 5. 按以下方式更改 IDR_MAINFRAME 图标的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_324_0.png)

+ 6. 显示对话框

## 11.3.3 控件的类名

要创建控件，必须指定其名称。为此，您有多种选择。Win32 库提供了已定义的类名，您可以使用这些类名来创建控件。这些类包括：

| 类名 | 描述 |
| :--- | :--- |
| STATIC | 静态控件可用于显示文本、图画或图片 |
| EDIT | 如其名称所示，编辑控件用于向用户显示文本、向用户请求文本，或两者兼用 |
| RichEdit | 与编辑框类似，富编辑控件显示文本、请求文本，或两者兼用。除了编辑控件的所有功能外，此控件还可以显示使用不同颜色或粗细的字符或单词的格式化文本。段落也可以单独对齐。RichEdit 类名用于使用其类的 Release 1.0 功能创建富编辑控件 |
| RICHEDIT_CLASS | 此控件与 RichEdit 类名使用原因相同，但它基于 Release 2.0 提供了更多文本和段落格式功能 |
| LISTBOX | 列表框是一个显示项目（如文本）的控件，每个项目各自占一行 |
| COMBOBOX | 组合框是编辑控件和列表框的组合。它保存一个项目列表，以便当前选择在控件的编辑框部分显示 |
| SCROLLBAR | 滚动条是一个矩形对象，配备一条两端各带箭头的条。它用于在文档上向左向右或向上向下导航 |
| BUTTON | 按钮是用户单击以启动操作的对象 |
| MDICLIENT | 此类名用于为 MDI 应用程序创建子窗口框架 |

要使用这些类之一，您有多种选择。在设计时，在“控件”工具箱中，单击“自定义控件”按钮，然后单击对话框或窗体。将控件放置在宿主上后，这将显示“属性”窗口，允许您直观地设置控件的特性。

在 Visual C++ .Net 中，“属性”窗口默认显示在 IDE 的右下角。

如果您使用“自定义”按钮创建或设计控件，可以在“属性”窗口的“类名”框中键入上述控件所需的名称。

如果您以编程方式创建控件，请将其名称作为字符串传递给 Create() 或 CreateEx() 方法的 lpszClassName 参数。以下示例将启动一个编辑框：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;

    Memo->Create("BUTTON", );
}
```

您还有另一种选择：声明 WNDCLASS 变量并初始化它，或者调用 AfxRegisterWndClass() 函数并传递所需值。如前一课所示，该函数返回一个字符串。您可以将该字符串作为类名传递给 CWnd::Create() 方法。以下是示例：

```
void Whatever()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(
        CS_VREDRAW | CS_HREDRAW,
        LoadCursor(NULL, IDC_CROSS),
        (HBRUSH)GetStockObject(BLACK_BRUSH),
        LoadIcon(NULL, IDI_WARNING));
    First->Create(StrClsName, );
}
```

您还有另一种选择：将类名指定为 NULL。在这种情况下，编译器将使用默认名称：

```
void Whatever ()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, );
}
```

## 实践学习：创建控件

- 1. 在“控件”工具箱中，单击“自定义控件”按钮，然后单击对话框左上角区域（无需精确，放置在任何位置均可）

- 2. 在对话框上，单击自定义控件将其选中
- 3. 在“属性”窗口中，单击“类”框，键入 **Static** 并按 Enter
- 4. 测试应用程序并返回 MSVC

## 11.3.4 控件的窗口名称

窗口名称是控件出现时在控件上显示的默认字符串。在前面的课程中，我们看到该字符串显示为窗口框架或对话框标题栏上的标题。此属性对不同控件有所不同。

要设置控件的默认文本，可以在创建控件时进行设置，也可以随时更改其文本。同样，这可能取决于控件。要在以编程方式创建控件时设置默认文本，请将字符串值作为 Create() 或 CreateEx() 方法的 lpszWindowName 参数传递。以下是示例：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;
    Memo->Create("EDIT", "Voice Recorder", );
}
```

许多（甚至大多数）控件不使用窗口名称。因此，您可以将其传递为 NULL。

## 实践学习：设置标题

- 1. 在对话框上，单击自定义按钮。然后，在“属性”窗口中，删除“标题”字段的内容。然后，在“类”字段中，键入 **ListBox**
- 2. 测试应用程序并返回 MSVC

## 11.4 控件样式和常用属性

## 11.4.1 子窗口

样式是定义控件外观并可设置其行为的特征。不同控件的样式各不相同，尽管它们共享大多数 Windows 控件共有的一些特征。

您将创建的所有控件都需要由另一个控件承载。在设计过程中，一旦将控件定位在对话框或窗体上，它就会自动获得子控件状态。如果您以编程方式创建控件，要指定它是子控件，请将 WS_CHILD 添加到 dwStyle 参数中。以下是示例：

```
void CSecondDlg::OnFirstControl()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(
        CS_VREDRAW | CS_HREDRAW,
        LoadCursor(NULL, IDC_CROSS),
        (HBRUSH)GetStockObject(BLACK_BRUSH),
        LoadIcon(NULL, IDI_WARNING));

    First->Create(StrClsName, NULL, WS_CHILD );
}

void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, NULL, WS_CHILD );
}

void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Memo = new CWnd;

    Memo->Create("EDIT", "Voice Recorder", WS_CHILD );
}

void CSecondDlg::OnFourthControl()
{
    // TODO: Add your control notification handler code here
    CStatic *Label = new CStatic;

    Label->Create("United Nations", WS_CHILD );
}
```

WS_CHILD 样式在 Win32 库中定义如下：

```
#define WS_CHILD 0x40000000L
```

## 11.4.2 可见性

如果您希望在父窗口出现时向用户显示控件，请在设计时将 Visible 属性设置为 True。如果您以编程方式创建控件，请添加 WS_VISIBLE 样式。以下是示例：

```
void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;

    Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE );
}
```

可见性样式定义如下：

```
#define WS_VISIBLE 0x10000000L
```

子样式与可见性样式组合后产生：

4000 0000
| 1000 0000
==========
= 5000 0000

## 实践学习：显示控件

- 1. 确保自定义控件在对话框上被选中后，在“属性”窗口中，将类名设置为 Edit
- 2. 要将子窗口和可见性应用于控件，在“样式”字段中，键入 0x50000000 并按 Enter
- 3. 测试应用程序。在编辑框中，键入一个名称：
- 4. 关闭它并返回 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_328_0.png)

## 11.4.3 可用性

默认情况下，控件创建后即可供用户使用。如果它是非静态控件，用户可能可以选择或更改其值。如果您不希望控件立即可用，但又不想隐藏它，可以禁用它。为此，如果您正在设计控件，可以将其 Disable 属性设置为 True 或选中。如果您以编程方式创建控件，请按以下方式添加 WS_DISABLED 样式：

```
void CSecondDlg::OnSecondControl()
{
    // TODO: Add your control notification handler code here
    CWnd *Second = new CWnd;
    Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_DISABLED, );
}
```

禁用样式定义如下：

```
#define WS_DISABLED 0x80000000L
```

上述组合将产生：

4000 0000
| 1000 0000
==========
| 0800 0000



0x58000000
BOOL EnableWindow(BOOL bEnable = TRUE);

### 实践学习：禁用控件

- 1. 要禁用自定义控件，请将其样式更改为 0x58000000
- 2. 测试应用程序，并尝试再次在编辑框中输入
- 3. 关闭它并返回到 MSVC

## 11.4.4 边框

为控件可以添加的视觉特征之一是绘制其边框。大多数 Microsoft Windows 控件默认具有 3D 外观。其他一些控件必须显式指定边框。要为控件添加边框，在设计时，将其 Border 属性设置为 True。如果以编程方式创建控件，请向其添加 WS_BORDER 样式：

```
void CSecondDlg::OnSecondControl()
{
 // TODO: Add your control notification handler code here
 CWnd *Second = new CWnd;
 Second->Create(NULL, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER, );
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_329_0.png)

边框样式定义为：

```
#define WS_BORDER 0x08000000L
```

要提升此类控件的边框，请将 WS_THICKFRAME 添加到其样式中：

```
BOOL CBordersDlg::OnInitDialog()
{
 CDialog::OnInitDialog();
 // TODO: Add extra initialization here
 CtrlBorders->Create(NULL, NULL,
 WS_CHILD | WS_VISIBLE | WS_THICKFRAME );
 return TRUE; // return TRUE unless you set the focus to a control
 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_330_0.png)

粗框样式定义为

```
#define WS_THICKFRAME 0x00040000L
```

### 实践学习：为控件添加边框

- 1. 将类名更改为 static
- 2. 要为自定义控件添加简单边框，请组合子、可见和粗框样式，使其 Style 字段的值为 0x50040000
- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_330_1.png)

- 4. 关闭它并返回到 MSVC

## 11.4.5 制表符顺序

在使用对话框的控件时，用户可以选择按 Tab 键在一个控件和另一个控件之间导航。此过程遵循一系列可以按递增顺序接收输入的控件。要将控件包含在此序列中，在设计时，将其 Tab Stop 属性设置为 True。

如果以代码方式创建控件，为确保其可以适应制表符顺序，请添加 WS_TABSTOP 样式。示例如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here

    Memo->Create("EDIT", "Voice Recorder",
    WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );

    CWnd *CanTab = new CWnd;

    CanTab->Create("BUTTON", "&Apply",
```

制表符停止样式定义为:
#define WS_TABSTOP 0x00010000L

## 11.5 扩展样式

## 11.5.1 简介

除了控件上使用的上述常规样式和属性外，如果要为窗口添加更多功能，可以使用 CWnd::CreateEx() 方法创建它。它有以下两个版本：

```
BOOL CreateEx(DWORD dwExStyle, LPCTSTR lpszClassName, LPCTSTR lpszWindowName,
DWORD dwStyle, int x, int y, int nWidth, int nHeight,
HWND hWndParent, HMENU nIDorHMenu, LPVOID lpParam = NULL );
```

```
BOOL CreateEx(DWORD dwExStyle, LPCTSTR lpszClassName, LPCTSTR lpszWindowName,
DWORD dwStyle, const RECT& rect, CWnd* pParentWnd,
UINT nID, LPVOID lpParam = NULL);
```

在 Visual C++ 6 中，一些扩展样式位于“属性”窗口的“样式”选项卡上，另一些位于“扩展样式”选项卡中：

![](img/8d750926e7c1e0d6ded8725292a4384d_331_0.png)

在 Visual C++ 7 中，所有样式都列在“属性”窗口的垂直列表中：

![](img/8d750926e7c1e0d6ded8725292a4384d_332_0.png)

## 11.5.2 左对齐文本

基于文本的控件（如静态标签、编辑框或富编辑控件）默认将其文本左对齐。这意味着当控件显示时，其文本从其区域的左侧开始（适用于美国英语和其他基于拉丁文的 Microsoft Windows 版本）。要在允许的控件上将文本左对齐，在设计时，在“文本对齐”组合框中选择 **左对齐** 值。

基于文本的控件的默认文本对齐方式为左对齐。这是因为已将 `WS_EX_LEFT` 扩展样式应用于它。如果要强化此设置，可以将该样式作为 **CreateEx()** 方法的 `dwExStyle` 参数添加。操作方法如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here

    Memo->CreateEx(WS_EX_LEFT, "EDIT", "Voice Recorder",
        WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );
}
```

扩展左文本对齐定义为：

```
#define WS_EX_LEFT 0x00000000L
```

## 11.5.3 右对齐文本

许多基于文本的控件（包括按钮）允许您将文本设置得靠近其限定矩形的右边框。要在设计时执行此操作，请在“文本对齐”组合框中选择 **右对齐** 值。

如果以编程方式创建控件，要将其文本右对齐，请设置或添加 WS_EX_RIGHT 扩展样式。示例如下：

```
void CSecondDlg::OnThirdControl()
{
    // TODO: Add your control notification handler code here
    CWnd *CanTab = new CWnd;
    CanTab->CreateEx(WS_EX_RIGHT, "BUTTON", "Apply",
    WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP, );
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_333_0.png)

扩展右文本对齐定义为：

```
#define WS_EX_RIGHT    0x00001000L
```

### 实践学习：右对齐文本

- 1. 将自定义控件的 Caption 设置为 Leo，并将其 ExStyle 值更改为 0x00001000
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_333_1.png)

- 3. 返回到 MSVC

## 11.5.4 扩展边框

除了 Create() 成员函数的 dwStyle 参数的边框功能外，CreateEx() 方法还提供可应用于控件的其他边框绘制。

**静态边框：** 要使控件具有 3D 外观（尤其是不接收用户输入的控件，例如静态控件），可以向其应用静态边缘。要执行此操作，在设计时，将 Static Edge 属性设置为 True。在运行时，可以设置或添加 WS_EX_STATICEDGE 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* pPanel = new CStatic;
Panel->CreateEx(WS_EX_STATICEDGE, "STATIC", NULL,
WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_334_0.png)

**凹陷边框**：可以进一步下沉控件的边框，使其具有高级 3D 外观。要在设计时应用此效果，请将 Client Edge 属性设置为 True。如果以编程方式创建控件，请添加 `WS_EX_CLIENTEDGE` 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* pPanel = new CStatic;
Panel->CreateEx(WS_EX_CLIENTEDGE, "STATIC", NULL,
WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_334_1.png)

**凸起边框**：当控件的边框超出客户端区域时，控件呈现凸起效果。这会产生左边框和顶边框较亮、右边框和底边框较暗的效果。要应用此属性，在设计时，将 Modal Frame 属性设置为 True，或在运行时添加 `WS_EX_DLGMODALFRAME` 扩展样式。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
CWnd* Panel = new CStatic;
Panel->CreateEx(WS_EX_DLGMODALFRAME, "STATIC", NULL,
    WS_CHILD | WS_VISIBLE, );
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_335_0.png)

要仅提升控件的边框而不包括控件主体，可以组合 WS_EX_CLIENTEDGE 和 WS_EX_DLGMODALFRAME 扩展样式。示例如下：

### 实践学习：扩展控件的边框

- 1. 要创建花哨的静态控件，请删除其 Caption 字段并将其 ExStyle 值更改为 0x201
- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_335_1.png)

- 3. 返回到 MSVC

## 11.5.5 控件位置和尺寸

父窗口的主要角色之一是其承载其他控件的能力。此类控件称为其子控件，因为当父窗口移动时，父窗口会随之携带它们。父窗口还控制子控件的可见性和可用性。这些控件也称为其客户端，因为它们向父窗口请求服务。

控件被限制在父窗口提供的主体区域内。在将其可视化添加到宿主后，控件会在其父窗口的矩形主体中确定位置并占据一定尺寸。此矩形区域的原点位于左上角



父窗口的角落。水平测量从原点向右移动。垂直测量从原点向下移动：

![](img/8d750926e7c1e0d6ded8725292a4384d_336_0.png)

如果以编程方式创建控件，要设置其位置，如果使用 CreateWindow()、CreateWindowEx() 函数或 CreateEx() 方法的第一个版本，请指定父窗口主体左边框到控件左边框的距离值，并传递父窗口主体顶边框到控件顶边框的所需距离值。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd* Panel = new CStatic;

    Panel->CreateEx(NULL, "STATIC", NULL,
                    WS_CHILD | WS_VISIBLE | WS_BORDER,
                    32, 15, );

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_337_0.png)

如果为左距和顶距指定负值，则左边框或顶边框将分别被隐藏。

要设置控件的尺寸，如果使用 CreateWindow()、CreateWindowEx() 函数或 CreateEx() 成员函数的第一个版本，请指定 nWidth 作为宽度、nHeight 作为高度。如果指定的尺寸大于父窗口主体的宽度 - x 或父窗口的高度 - y，则控件的右边框或底边框将分别被隐藏。

要同时指定控件的位置和尺寸，请将 RECT 或 CRect 变量作为 Create() 或 CreateEx() 方法第二个版本的 rect 参数传递。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd* btnApply = new CWnd;
    RECT Recto = {12, 16, 128, 64};
    btnApply->Create("Button", "Apply", WS_CHILD | WS_VISIBLE,
                     Recto, );

    CWnd* btnDismiss = new CWnd;
    btnDismiss->Create("Button", "&Dismiss", WS_CHILD | WS_VISIBLE,
                       CRect(12, 68, 128, 120), );

    CWnd* Panel = new CStatic;
    Panel->CreateEx(WS_EX_DLGMODALFRAME, "STATIC", NULL,
                    WS_CHILD | WS_VISIBLE | WS_BORDER,
                    132, 16, 220, 120 );

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_338_0.png)

## 11.5.6 父窗口关系

在指定要创建的控件是子控件后（通过将控件放置在窗体或对话框上，或使用或添加 WS_CHILD 样式来完成），必须指定哪个窗口是控件的父窗口。控件的父窗口关系在控件放置于宿主时会自动设置：宿主成为父窗口，父窗口负责在关闭时销毁子控件。

如果以编程方式创建控件，可以通过将窗口句柄作为 CreateWindow()、CreateWindowEx() 函数、Create() 或 CreateEx() 成员函数第二个版本的 pParentWnd 参数来指定其父窗口。如果在派生自 CWnd 的父窗口的成员函数或事件中创建控件，可以将此参数作为 this 指针传递。示例如下：

```
void CSecondDlg::OnFirstControl()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
        LoadCursor(NULL, IDC_CROSS),
        (HBRUSH)GetStockObject(BLACK_BRUSH)
        LoadIcon(NULL, IDI_WARNING));
    First->Create(StrClsName, NULL, WS_CHILD | WS_VISIBLE | WS_BORDER,
        CRect(20, 20, 120, 60), this, );
}
```

将父窗口指定为 this 指针表示，当父窗口销毁时，它也会确保子控件被销毁。如果希望应用程序作为控件的父窗口和所有者，请使用 CreateEx() 方法的第一个版本，并将应用程序的句柄作为 hWndParent 参数传递。

## 11.5.7 控件标识

将控件添加到应用程序后，必须对其进行标识。标识符不是字符串，而是用于标识控件的常量整数。因此，它不是控件的名称。

如果刚刚添加了控件，Visual C++ 会分配一个默认标识符。如果控件是静态控件，它将具有 IDC_STATIC 标识符。其他每个控件都会获得一个模仿其类名后跟数字的标识符。例如 IDC_EDIT1。如果添加同一种类的另一个控件，它将获得一个递增数字的标识符。

为了更好地了解每个控件，应更改其 ID 以使其更直观。为此，如果以可视方式添加控件，首先显示“属性”窗口：

![](img/8d750926e7c1e0d6ded8725292a4384d_339_0.png)

标识符可以是单词或十六进制数。分配标识符时必须遵循以下规则：

| 如果决定使用单词 | 如果决定使用十六进制数 |
|---|---|
| - 标识符必须以下划线或字母开头 | - 标识符必须以数字或以下字母之一开头：a、b、c、d、e、f、A、B、C、D、E 或 F |
| - 标识符必须是一个单词 | - 标识符只能包含数字和上述字母，但如果标识符以 0 开头，第二个字符可以是 x 或 X，后跟上述字母和数字，以便转换为十进制时其值在 -32768 到 65535 之间 |
| - 第一个字符之后，标识符可以以任意组合包含字母、下划线和数字 | |
| - 标识符不能包含非字母数字字符 | |
| - 标识符不能包含空格 | |

应遵循以下建议：

- 标识符应全大写
- 标识符最多 30 个字符
- 如果对象是窗体或对话框，其标识符应以 IDD_ 开头，后跟有效名称。示例：IDD_EMPLOYEES 或 IDD_EMPLI_RECORS
- 如果正在创建控件，标识符应以 IDC_ 开头，后跟名称。示例：IDC_ADDRESS 或 IDC_FIRST_NAME
- 如果正在创建静态控件但计划在代码中使用它，（必须）将其标识符更改为更有意义的内容。如果静态控件将保存文本且计划更改该文本，可以使用 IDC_LABEL 对其进行标识。对于用于显示员工图片的静态控件，可以将其标识为 IDC_EMPLI_PICTURE

应用程序中使用的控件的标识符必须列在一个头文件中。此文件通常称为 Resource.h

```
//{{NO_DEPENDENCIES)
// Microsoft Developer Studio generated include file.
// Used by Controls Fundamentals.rc
#define IDD_ABOUTBOX 100
#define IDD_CONTROLSFUNDAMENTALS_FORM 101
#define IDR_MAINFRAME 128
#define IDR_CONTROLTYPE 129
#define IDD_DIALOG1 100
#define IDC_LIST1 1001
#define IDC_SCROLLBAR1 1002
#define IDC_EDIT1 1003
// Next default values for new objects
//
#ifdef APSTUDIO_INVOKED
#ifndef APSTUDIO_READONLY_SYMBOLS
#define _APS_3D_CONTROLS 1
#define _APS_NEXT_RESOURCE_VALUE 130
#define _APS_NEXT_COMMAND_VALUE 32771
#define _APS_NEXT_CONTROL_VALUE 1004
#define _APS_NEXT_SYMED_VALUE 101
#endif
#endif
```

如果以可视方式向应用程序添加控件，它们的标识符会自动添加到此文件中。即使更改控件的标识符，Visual C++ 也会更新此文件。您也可以手动向此文件添加标识符，前提是您知道自己在做什么。

如果使用 CreateWindow() 或 CreateWindowEx() 函数以编程方式创建控件，则不需要指定标识符。如果以编程方式创建控件，可以通过将（随机选择的）十进制或十六进制数作为 Create() 或 CreateEx() 方法第二个版本的 nID 参数来本地设置标识符。示例如下：

```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd* btnApply = new CWnd;
    RECT Recto = { 12, 16, 128, 64};
    btnApply->Create("BUTTON", "&Apply", WS_CHILD | WS_VISIBLE,
    Recto, this, 0x10);
    CWnd* btnDismiss = new CWnd;
    btnDismiss->Create("BUTTON", "&Dismiss", WS_CHILD | WS_VISIBLE,
    CRect(12, 68, 128, 120), this, 258);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```





或者，您可以先在字符串表中创建一个标识符。我们在第 3 课中了解了如何执行此操作。您也可以使用资源符号对话框创建标识符。然后为您的控件使用该标识符。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_341_0.png)

```
BOOL CBordersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CWnd *pBtnDismiss = new CWnd;
    pBtnDismiss->Create("BUTTON", "&Dismiss", WS_CHILD | WS_VISIBLE,
        CRect(12, 68, 128, 120), this, IDC_DISMISS);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

## 实践学习：完成控件

- 1. 若要创建标识符，在资源视图中，右键单击应用程序名称，(MSVC 6) 控件资源 或 (MSVC 7) 控件，然后单击 资源符号...
- 2. 在资源符号对话框中，单击 新建... 按钮
- 3. 将名称设置为 IDC_PANEL。

![](img/8d750926e7c1e0d6ded8725292a4384d_341_1.png)

- 4. 单击 确定，然后单击 关闭
- 5. 在对话框中，单击自定义控件将其选中。在属性窗口中，单击 ID 组合框的箭头并选择 IDC_PANEL
- 6. 测试应用程序并返回到 MSVC

## 第 12 章：基于对话框的窗口

- 对话框简介
- 模式对话框
- 属性表和向导

### 12.1 对话框

### 12.1.1 概述

对话框是一个矩形窗口，其主要作用是承载或容纳其他 Windows 控件。因此，对话框被称为容器。它是用户与计算机交互的主要界面。对话框本身没有任何意义。它承载的控件完成了用户与机器之间对话的角色。以下是一个对话框示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_343_0.png)

对话框具有以下特征：

- 它配备了系统关闭按钮 [X]。作为唯一的系统按钮，此按钮允许用户关闭对话框并忽略用户在对话框上所做的任何操作。
- 它不能最小化、最大化或还原。对话框除了关闭按钮外没有任何其他系统按钮。
- 它通常是模式对话框，在这种情况下，用户在关闭对话框之前不允许继续任何其他操作。
- 它为用户提供了一种关闭或关闭对话框的方式。大多数对话框都有 确定 和 取消 按钮，但这取决于应用程序开发人员。当对话框有 确定 和 取消 按钮时，确定按钮被配置为表现得好像用户按下了 Enter 键。在这种情况下，用户所做的任何操作都将被确认并传输到承载的对话框、窗口或应用程序。按 Esc 键的行为与用户单击了 取消 相同。

## 实践学习：创建应用程序

- 1. 启动 Microsoft Visual C++ 或 Microsoft Visual Studio
- 2. 创建名为 ExoDialog1 的新 Win32 应用程序或 Win32 项目

![](img/8d750926e7c1e0d6ded8725292a4384d_344_0.png)

- 3. 确保在空项目中创建 Windows 应用程序，然后单击 确定 或 完成。
- 4. 如果您使用的是 MSVC 6，在主菜单上单击 项目 -> 设置...；如果您使用的是 MSVC 7，在解决方案资源管理器中右键单击 ExoDialog1 并单击 属性...
- 5. 在属性页中，指定要在共享 DLL 中使用 MFC

![](img/8d750926e7c1e0d6ded8725292a4384d_344_1.png)

- 6. 单击 确定
- 7. 若要创建项目的应用程序类，在主菜单上单击 文件 -> 新建 或 项目 -> 添加新项...
- 8. 在文件属性页或模板部分中，单击 C++ (源) 文件。将文件名设置为 Exercise，然后单击 确定 或 打开。
- 9. 若要创建应用程序，请按如下更改文件：

```
#include <afxwin.h>
class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};
BOOL CExerciseApp::InitInstance()
{
 return TRUE;
}
CExerciseApp theApp;
```

- 10. 保存全部

### 12.1.2 对话框创建

在 MSVC 中创建对话框时，从添加资源对话框中，只需选择 对话框 节点并单击 新建。然后，您可以使用属性窗口操作其特性。

实际上，与大多数或所有其他控件不同，对话框在以编程方式创建之前需要一些准备。虽然大多数其他控件可以轻松添加到宿主中，但对话框在被要求显示之前必须已经“存在”。基于此，对话框可以首先作为文本文件手动创建。这称为资源文件。在此文件中，您为对话框创建一个部分。该部分本身分为多行，每行都有特定用途。

与大多数其他控件一样，对话框必须有标识符。对话框的标识符通常以 IDD_ 开头，其中第二个 D 代表 dialog。对话框标识符的示例是 IDD_SCHOOL_SURVEY。因此，文件中对话框部分可以以以下内容开头：

```
IDD_SCHOOL_SURVEY
```

在设计时，对话框的标识符使用 ID 组合框指定。

在我们介绍控件时，我们了解到 Win32 库提供了一系列用于创建控件的现成类名称。同样，对话框有两种用于创建对话框的类。DIALOG 语句主要用于创建对话框。它已被更新并由 DIALOGEX 名称替换。因此，要在文件中指示您正在创建的部分是用于对话框，请键入 DIALOGEX。示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX
```

## 实践学习：创建对话框

- 1. 若要创建对话框，在主菜单上单击 插入 -> 资源... 或 项目 -> 添加资源...

![](img/8d750926e7c1e0d6ded8725292a4384d_346_0.png)

- 2. 在添加资源对话框中，单击 对话框，然后单击 新建
- 3. 在对话框上单击 确定，并按两次 Delete 键以关闭 确定 和 取消 按钮
- 如果您使用的是 MSVC 6 且属性窗口未显示，右键单击对话框并单击 属性
- 4. 在属性窗口中，选择 IDD_DIALOG1。键入 IDD_EXERCISE_DLG 并按 Enter

### 12.1.3 对话框位置

与其他控件一样，正如我们迄今所回顾的主要特征，对话框必须在应用程序上“物理”定位。由于对话框通常作为其他控件的父级创建，其位置取决于它与父窗口或桌面的关系。对话框的位置由 x 定义，表示从显示器左边框到对话框左边框的距离，由 y 定义，表示从显示器顶边框到对话框顶边框的距离：

```
IDD_SCHOOL_SURVEY DIALOGEX x, y,
```

在设计时，x 值使用属性窗口中的 X Pos 字段设置。y 值使用属性窗口中的 Y Pos 值设置。

如果将这两个尺寸指定为 0，则对话框的左边框和顶边框将被设置，使对象出现在屏幕中央：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0,
```

如果将 x 或 X Pos 属性的值设置为小于或等于 0 的数字，则对话框的左边框将与显示器的左边框对齐。如果将 x 或 X Pos 属性的值设置为高于 0 的数字，则该值将用作从屏幕左边框到对话框左边框的距离（以对话框单位 DLU 为单位）。此情况也适用于 y 值或 Y Pos 属性。

### 12.1.4 对话框尺寸

对话框的尺寸是其宽度和高度。在设计时，要设置所需的宽度，请将鼠标定位到其右边框，直到鼠标指针显示为水平双向箭头 ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)，然后单击并向左或向右拖动。

要设置所需的高度，请将鼠标定位到底部边框，直到鼠标光标显示为垂直双向箭头 ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)，然后单击并向上或向下拖动。

要在一次操作中同时设置宽度和高度，请将鼠标定位到右下角，直到鼠标指针变为西北 – 东南对角线双向箭头 ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)，然后根据需要向上、向下、向左或向右拖动。

在执行这些操作中的任何一种拖动时，您可以参考状态栏右侧部分以获取当前宽度和高度。在资源文件中，对话框的宽度和高度紧随位置值之后。示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
```

此第一行还可以输入其他项，但标识符、DIALOGEX 语句、位置和尺寸是必需的。

![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)
## 实践学习：设置对话框尺寸

- 1. 如果您使用的是 MSVC 6，关闭属性窗口
- 将鼠标定位到对话框右边框，使用水平鼠标光标 ![](img/8d750926e7c1e0d6ded8725292a4384d_347_0.png)
- 2. 单击并按住鼠标。然后向右拖动。同时，观察状态栏上宽度的变化





![](img/8d750926e7c1e0d6ded8725292a4384d_348_0.png)

- 3. 当宽度值达到 250 时，释放鼠标
- 4. 将鼠标定位到对话框右侧边框，使用垂直鼠标光标
- 5. 单击并按住鼠标。然后向右拖动。同时，观察状态栏上高度的变化

![](img/8d750926e7c1e0d6ded8725292a4384d_349_0.png)

- 6. 当高度值达到 150 时，释放鼠标

- 7. 如果你使用的是 MSVC 6，显示“属性”窗口

## 12.1.5 对话框的 Windows 样式

作为 Windows 控件最常用的父级，对话框必须具备一些特性，以使其尽可能高效。对话框的特性（与控件一样）称为其样式。在资源文件中，要指定这些方面，请以 STYLE 关键字开头：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE
```

WS_CAPTION：由于对话框仅用于容纳其他对象，因此应指明其用途。对话框的顶部由一个称为标题栏的水平区域组成。要在对话框上拥有标题栏，必须使用 WS_CAPTION 样式创建它：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION
```

此栏的主区域包含一个单词或一组单词，构成一个称为标题的句子。你可以通过多种方式更改它。在设计时，在“属性”窗口中，更改 **Caption** 字段的值。如果你正在创建资源文件，请以 **CAPTION** 关键字开头新起一行，并将单词或单词组作为以空字符结尾的字符串提供。示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION
CAPTION "School Survey – For Teachers Only"
```

**WS_SYSMENU**：按照惯例，对话框标题栏上仅配备系统 **Close** 按钮 [X]。通过添加 **WS_SYSMENU** 样式即可实现：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU
CAPTION "School Survey – For Teachers Only"
```

**WS_MINIMIZEBOX**：默认情况下省略“最小化”和“最大化”按钮。如果要添加 **Minimize** 按钮 [图标]，在设计时，将“最小化框”属性设置为 True 或选中。这相当于向类添加 **WS_MINIMIZEBOX** 样式。

**WS_MINIMIZE**：如果你创建一个对话框并为其配备“最小化”按钮，以便用户可以将其缩小到任务栏，如果你希望对话框在显示时即被最小化，可以打开资源文件并添加 **WS_MINIMIZE** 样式。具体操作如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX | WS_MINIMIZE
CAPTION "School Survey – For Teachers Only"
```

请记住，只有当系统菜单指示时，对话框才能被最小化。

**WS_MAXIMIZEBOX**：如果要添加 **Maximize** 按钮 [图标]，将“最大化框”属性设置为 True 或选中。这相当于添加 **WS_MAXIMIZEBOX** 样式。

**WS_MAXIMIZE**：如果你创建一个配备“最大化”按钮的对话框，如果你希望对话框在显示时自动最大化，可以向资源文件添加 **WS_MAXIMIZE** 样式。具体操作如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_MINIMIZEBOX | WS_MINIMIZE |
WS_MAXIMIZEBOX | WS_MINIMIZE
CAPTION "School Survey – For Teachers Only"
```

请记住，只有当窗口包含 WS_MAXIMIZEBOX 样式时，才能最大化。

将这两个系统按钮属性之一设置为 True 或选中，或添加 WS_MAXIMIZEBOX 或 WS_MINIMIZEBOX 而不添加另一个，将禁用另一个系统按钮。因此，你可以获得以下组合：

![](img/8d750926e7c1e0d6ded8725292a4384d_351_0.png)

系统菜单 = False
没有系统按钮

系统菜单 = True
最小化框 = False
最大化框 = True
“最小化”按钮已禁用

![](img/8d750926e7c1e0d6ded8725292a4384d_351_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_351_2.png)

系统菜单 = True
最小化框 = True
最大化框 = False
“最大化”按钮已禁用

系统菜单 = True
最小化框 = True
最大化框 = True
“最小化”和“最大化”按钮均已启用

![](img/8d750926e7c1e0d6ded8725292a4384d_351_3.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_352_0.png)

系统菜单 = True
最小化框 = False
最大化框 = False

仅“关闭”按钮可用

BS_BORDER：控件的边框允许你和用户在屏幕上“物理地”定位它。可以通过向控件添加 WS_BORDER 来实现。对于对话框，对象上使用的边框类型由“边框”组合框控制

WS_THICKFRAME：根据 Microsoft Windows 标准和建议，对话框通常使用固定尺寸。这意味着用户不应更改其宽度和/或高度。如果你想让用户能够调整对话框大小，请将其“边框”值更改为“调整大小”。使用这种类型的对象，用户可以将鼠标定位在其边框或角上，单击、按住鼠标并向所需方向拖动，以更改其尺寸。

![](img/8d750926e7c1e0d6ded8725292a4384d_352_1.png)

在资源文件中，也可以通过使用 WS_THICKFRAME 样式创建对话框来实现：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | WS_THICKFRAME
CAPTION "School Survey – For Teachers Only"
```

Thin 值为对话框提供细边框。

WS_POPUP：如果窗口可以在屏幕上显示，则称为弹出窗口。也就是说，可以“物理地”定位它。要创建弹出对话框，在设计时，从“样式”组合框中选择“弹出”。在资源文件中，可以通过添加 WS_POPUP 样式来实现：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP
CAPTION "School Survey – For Teachers Only"
```

如果你不希望对话框上有任何边框，请将其 **Border** 值设置为 **None**。这也会移除标题栏，从而移除系统按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_353_0.png)

这相当于仅使用 **WS_POPUP** 样式：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_POPUP
CAPTION "School Survey – For Teachers Only"
```

**WS_CHILD**：如果窗口的外观取决于另一个窗口的外观，则称为子窗口。我们将放置在对话框上的所有 Windows 控件都是子控件。如在学习属性表和向导时将看到，设计为“嵌入”到属性表或向导中的对话框必须作为子窗口创建。要指定对话框是另一个窗口的子窗口，在设计时，在“样式”组合框中选择“子”值。可以通过添加 **WS_CHILD** 样式来应用此特性。

**WS_OVERLAPPED**：如果窗口具有以下特征，则称为重叠窗口：

- 它带有配备标题和至少一个系统按钮（通常至少是系统“关闭”按钮）的标题栏
- 它带有边框

要获取重叠对话框，在设计时，打开 **Style** 组合框并选择 **Overlapped** 值。这相当于 **WS_OVERLAPPED** 样式。

**WS_OVERLAPPEDWINDOW**：要创建一个配备标题栏、系统菜单、弹出功能和边框的对话框，而不是组合 WS_CAPTION、WS_SYSMENU、WS_POPUP 和 WS_BORDER 样式，请使用 **WS_OVERLAPPEDWINDOW** 值，它将它们全部组合在一起。

## 实践学习：更改对话框样式

- 1. 在“属性”窗口中，删除“标题”字段中的值，将其替换为“Aerobics Exercises”，然后按 Enter
- 2. 单击 **Style** 组合框的箭头，并选择 **Overlapped**

## 12.1.6 对话框样式

DS_CONTEXTHELP：我们已经了解了如何管理标题栏及其系统按钮。如果你正在创建一个严格的对话框（即仅配备系统“关闭”按钮 [X] 的对话框），如果你打算为对话框提供帮助，可以在关闭按钮左侧添加一个上下文敏感帮助按钮。为此，请将其“上下文帮助”属性设置为 True，或使用 DS_CONTEXTHELP 样式创建它：

![](img/8d750926e7c1e0d6ded8725292a4384d_354_0.png)

DS_MODALFRAME：按设计，对话框具有粗边框，即使系统按钮可用，也无法从其边框或角调整大小。对话框的此特性由“边框”属性控制。对话框的默认边框是“对话框框”。这与应用 DS_MODALFRAME 对话框样式相同：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
CAPTION "School Survey – For Teachers Only"
```

DS_3DLOOK：在早期版本的 MS Windows 中（即 Windows NT 3.51），要获得三维外观，需要应用 DS_3DLOOK 样式。此时，此样式已默认添加。

DS_ABSALIGN：之前，在回顾设置对话框位置的技术时，我们提到，如果 x 和 y 值，或 X Pos 和 Y Pos 属性设置为 0，则对话框位于屏幕中央。这是因为，与所有其他可以作为父窗口子级的控件一样，对话框的位置是根据其父级设置的。也就是说，对话框的位置基于其作为另一个窗口（称为父级）的客户端（也称为子级）的能力。此系统称为客户端坐标。如果你正在创建基于对话框的应用程序（即主容器甚至唯一容器是对话框的应用程序），则此类对话框没有父级。在这种情况下，它没有用于定位的引用窗口。因此，它会被定位到屏幕中央。如果你希望对话框的位置基于显示器屏幕，请将其“绝对对齐”属性设置为 True。在资源文件中，可以通过添加 DS_ABSALIGN 样式来实现。此系统称为屏幕坐标。

DS_CENTER：基于你决定使用的坐标系统（屏幕或客户端），当基于对话框的应用程序的对话框出现时，如果你希望对话框在显示器屏幕上居中，即使你正在使用带有 DS_ABSALIGN 样式的屏幕坐标系统，也请将其“居中”属性设置为 True 或选中。这也可以通过添加 DS_CENTER 样式来完成。如果对话框正在参与基于视图的应用程序，如果你将其“居中”属性设置为 True，则它将相对于调用它的窗口居中。




DS_CENTERMOUSE：我们已描述了如何根据所使用的坐标系统和 DS_CENTER 样式控制对话框弹出时的位置。或者，如果您希望根据用户鼠标光标的位置显示对话框，请将其 Center Mouse 属性设置为 True 或选中。在这种情况下，当对话框弹出时，它会查找鼠标指针并定位自身，使鼠标光标位于对话框的中间中心。此功能也可以通过添加 DS_CENTERMOUSE 样式来应用。

字体：要显示其控件，对话框使用名为 MS Shell Dlg 的预定义字体。要在设计时更改它，如果您使用的是 MSVC 6，请单击“属性”窗口“常规”属性页中的“字体”按钮。在 MSVC 7 中，您可以单击“字体(大小)”字段的省略号按钮。字体特性通过 DS_SHELLFONT、DS_SETFONT 和 DS_FIXEDSYS 样式进行管理。资源文件中指定常规字体的部分以 FONT 关键字开头：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
CAPTION "School Survey – For Teachers Only"
FONT
```

FONT 关键字后面跟随使用以下语法的字体特性：

FONT size, name, weight, italic, charset

示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
CAPTION "School Survey – For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

如果您想以编程方式管理 MFC 应用程序对话框上控件的字体、权重和颜色，则必须以编程方式执行此操作。

## 实践学习：使用对话框属性

- 1. 在“属性”窗口中，单击“边框”组合框的箭头并选择“调整大小”
- 2. 单击“居中”复选框或将其设置为 True

## 12.1.7 对话框的扩展窗口样式

Windows 扩展样式用于改善应用程序中对话框的外观或角色。要在资源文件中使用这些样式，请以 EXSTYLE 关键字开始新行：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE
CAPTION "School Survey – For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

WS_EX_TOOLWINDOW：工具窗口是一个主要用于浮动（如工具栏）或附加到另一个窗口框架上的父对象。它有一个显示其标题的短标题栏。它既不能最小化也不能最大化，但可以配备上下文系统菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_356_0.png)

要创建工具窗口，在设计对话框时，选中“工具窗口”复选框或将其设置为 True。也可以通过添加 WS_EX_TOOLWINDOW 扩展样式来应用：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE WS_EX_TOOLWINDOW
CAPTION "School Survey - For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

如果您希望用户能够通过拖动边框或角来调整工具窗口的大小，请在设计时将其 Border 值设置为 Resizing，或使用 WS_THICKFRAME 样式创建它。如果您不希望用户能够调整工具窗口的大小，请在设计时将其 Border 设置为 Thin 或 Dialog Frame。在资源文件中，您也可以通过使用 WS_CAPTION 和 WS_SYSMENU 样式创建它来实现此操作：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow)
{
    HWND    hWnd;
    MSG     Msg;
    WNDCLASSEX WndClsEx;

    ...

    RegisterClassEx(&WndClsEx);

    hWnd = CreateWindowEx(WS_EX_TOOLWINDOW,
                          ClsName,
                          WndName,
                          WS_CAPTION | WS_SYSMENU,
                          ...
                          );
}
```

WS_EX_APPWINDOW：如前所述，没有系统最小化按钮的窗口无法最小化。工具窗口也是如此。此外，默认情况下，工具窗口不会在任务栏上显示按钮。如果您创建的窗口将依赖于主窗口（例如框架），则应保留该默认设置。如果出于任何原因您希望为工具窗口在任务栏上显示按钮，请添加 WS_EX_APPWINDOW 扩展样式。

WS_EX_TOPMOST：如果您希望窗口始终位于另一个或其他窗口之上，您有两种选择。如果您创建的窗口（例如对话框）正在添加到基于框架或基于窗体的应用程序中，并且您希望该窗口始终位于其父窗口之上，请向其添加 WS_VISIBLE 样式，并使用 ShowWindow(SW_SHOW) 显示它。如果您希望窗口无论其应用程序如何，始终位于所有其他窗口之上，请向其添加 WS_EX_TOPMOST 扩展样式。

WS_EX_CLIENTEDGE：当窗口主体相对于其边框下沉时，窗口看起来是凹陷的。要在设计时创建具有凹陷主体的对话框，请选中其“客户端边框”复选框或将其设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_357_0.png)

这等同于应用 WS_EX_CLIENTEDGE 样式

WS_EX_WINDOWEDGE：窗口可以有一个相对于其边框看起来凸起的内部主体。可以通过添加 WS_EX_WINDOWEDGE 样式来创建此类窗口。

WS_EX_STATICEDGE：要在设计时创建带有三维细边框的窗口，请选中其“静态边框”复选框或将其设置为 True。这与添加 WS_EX_STATICEDGE 相同

WS_EX_PALETTEWINDOW：要创建具有凸起边框且始终位于其他窗口之上的对话框（这相当于组合 WS_EX_WINDOWEDGE 和 WS_EX_TOPMOST 样式），请在资源文件中将 WS_EX_PALETTEWINDOW 值添加到 EXSTYLE 行

WS_EX_OVERLAPPEDWINDOW：当窗口呈现下沉边和凸起边的组合时，称为重叠窗口。此类窗口可以通过组合 WS_EX_CLIENTEDGE 和 WS_EX_WINDOWEDGE 样式，或使用 WS_EX_OVERLAPPEDWINDOW 来创建。

WS_EX_ACCEPTFILES：如果您创建的对话框将接受从另一个窗口拖放的文件，请在设计时选中“接受文件”复选框或将其设置为 True。您也可以在资源文件中通过添加 WS_EX_ACCEPTFILES 扩展样式来实现此操作。

## 实践学习：创建最顶层窗口

- 1. 要创建带有细边框的对话框，请选中其 **静态边框** 复选框或将其设置为 True
- 2. 要指示此对话框可以接受拖放的文件，请选中其 **接受文件** 复选框或将其设置为 True

## 12.1.8 创建对话框资源文件

如前所述，对话框除了其创建用于承载的控件外，一无是处。控件列在以 **BEGIN** 关键字开始、以 **END** 关键字结束的部分中。示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE WS_EX_TOOLWINDOW
CAPTION "School Survey - For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
BEGIN
END
```

如果您设计了对话框以及应用程序的第一个对象，则必须在使用前保存它。即使您决定手动将对话框作为文本文件创建，也必须在使用前保存它。在这两种情况下，无论是保存设计的对话框还是文本文件，保存操作都会生成资源文件。该文件应具有 .rc 扩展名。

如果资源文件使用了一些标识符（这是您应用程序中大多数或所有控件的情况），则必须在头文件中列出它们。此文件传统上称为 Resource.h 或 resource.h。每个标识符必须使用以下语法列出：

```
#define Identifier Constant
```

保存资源文件时，Visual C++ 会自动创建资源头文件并将其命名为 resource.h。

保存资源文件后，它仍被视为应用程序外部的文件。如果您使用的是 MSVC 6，必须将其添加到项目中。添加到项目后，您可以继续处理对话框，添加、删除或操作控件。完成这些操作后，如果保存资源，Visual C++ 会自动在资源文件和资源头文件中进行相应更改。

## 实践学习：保存资源文件

- 1. 如果您使用的是 MSVC 7，在“标准”工具栏上单击“全部保存”按钮。如果您使用的是 MSVC 6：
- a. 要保存对话框，请单击包含对话框的窗口的系统“关闭”按钮。
- b. 这将显示一个带有树形视图的窗口，该视图以 Script1 开始。也请关闭其窗口。




## 12.1.9 为对话框创建类

在创建对话框的资源后，必须创建一个用于处理其分配的类。为此，必须从 CDialog 派生一个类。在对话框类的头文件中，定义一个只有一个名为 IDD 的成员的枚举器，并用对话框的标识符对其进行初始化。因为该标识符在资源头文件中列出，所以必须在使用对话框标识符的文件中包含此资源头文件。

### 实践学习：创建对话框的类

- 1. 要为对话框创建类，请打开先前创建的 Exercise.cpp 并添加以下内容：

```
#include <afxwin.h>
#include "afxdlgs.h>
#include "Resource.h"

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};
class CExerciseDlg : public CDialog
{
public:
    enum { IDD = IDD_EXERCISE_DLG };
};
BOOL CExerciseApp::InitInstance()
{
    return TRUE;
}
CExerciseApp theApp;
```

- 2. 保存所有

## 12.1.10 对话框方法

对话框基于 **CDialog** 类。如上所述，在创建对话框时，可以从 **CDialog** 派生一个类。**CDialog** 类本身提供以下三个构造函数：

```
CDialog();
CDialog(UINT nIDTemplate, CWnd* pParentWnd = NULL);
CDialog(LPCTSTR lpszTemplateName, CWnd* pParentWnd = NULL);
```

默认构造函数 **CDialog()** 可用于声明行为尚未知晓或因某种原因尚未定义的变量。在创建类时，还应至少声明一个默认构造函数。

对话框的标识符（如 IDD_DIALOG1）可用作 **CDialog()** 构造函数的第一个参数 _nIDTemplate_，以便从现有资源创建对话框。

如果使用 Win32 模板创建对话框，请将此模板的名称作为字符串传递给 **CDialog()** 构造函数 _lpszTemplateName_。

在实现默认构造函数时，使用类中声明的 IDD 枚举器初始化父 **CDialog** 构造函数。如果对话框有所有者，请将其指定为 pParentWnd 参数。如果将其设置为 **NULL**，则应用程序将用作对话框的父级。

如果使用对话框类为应用程序动态创建对象，最好也声明并定义析构函数。这将用于销毁此类动态对象。

对话框的大多数其他方法取决于我们尚未审查的情况

### 实践学习：创建对话框

- 1. 为对话框类声明默认构造函数和析构函数，并按如下方式实现：

```
class CExerciseDlg : public CDialog
{
    public:
        enum { IDD = IDD_EXERCISE_DLG };
        CExerciseDlg();
        ~CExerciseDlg();
};

CExerciseDlg::CExerciseDlg()
: CDialog(CExerciseDlg::IDD)
{
}

CExerciseDlg::~CExerciseDlg()
{
}
```

- 2. 在使用新类之前，按如下方式声明其变量：

```
BOOL CExerciseApp::InitInstance()
{
    CExerciseDlg Dlg;
    m_pMainWnd = &Dlg;
    return TRUE;
}
```

- 3. 保存所有

### 12.2 模式对话框

## 12.2.1 基于对话框的应用程序

对话框有两种类型：模式和非模式。模式对话框是指用户必须先关闭它，才能访问同一应用程序中的任何其他带框窗口或对话框。

使用对话框的一个场景是创建以对话框为中心的应用程序。在这种情况下，如果应用程序中没有其他窗口，或者所有其他窗口都依赖于这个中心对话框，则必须将其创建为模式对话框。此类应用程序称为基于对话框的应用程序

创建基于对话框的应用程序有两种主要技术：从头开始或使用 Visual C++ 向导之一。在创建对话框资源并从 CDialog 派生类后，可以声明对话框类的变量。要以模式显示对话框应用程序，可以在 **CWinApp::InitInstance()** 方法中调用 **CDialog::DoModal()** 方法。其语法是：

```
virtual int DoModal();
```

此方法本身仅显示模式对话框，不执行其他操作。我们将学习如何使用此方法来查明用户是如何关闭此类对话框的。

### 实践学习：显示模式对话框

- 1. 要以模式显示对话框，请在 `CWinApp` 派生类的 `InitInstance()` 事件中，使用对话框变量调用 `DoModal()` 方法：

```cpp
#include <afxwin.h>
#include <afxdlgs.h>
#include "resource.h"

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CExerciseDlg : public CDialog
{
public:
    enum { IDD = IDD_EXERCISE_DLG };

    CExerciseDlg();
    ~CExerciseDlg();
};

CExerciseDlg::CExerciseDlg()
    : CDialog(CExerciseDlg::IDD)
{
}

CExerciseDlg::~CExerciseDlg()
{
}

BOOL CExerciseApp::InitInstance()
{
    CExerciseDlg Dlg;

    m_pMainWnd = &Dlg;
    Dlg.DoModal();

    return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_363_0.png)

- 3. 关闭它并返回到 MSVC

## 12.2.2 基于对话框的应用程序的 MFC 向导

Microsoft Visual C++ 提供了一种更简单的方法来创建主要基于对话框的应用程序。要使用此技术，请启动新项目并指定要创建 MFC 应用程序。在 MFC 应用程序向导中，将应用程序类型设置为“基于对话框”

### 实践学习：使用向导创建基于对话框的应用程序

- 1. 在主菜单上，单击“文件” -> “新建” -> “项目...”
- 2. 在“新建项目”对话框中，在“模板”列表中，单击“MFC 应用程序”
- 3. 将项目名称设置为 ExoDialog2

![](img/8d750926e7c1e0d6ded8725292a4384d_363_1.png)

- 4. 单击“确定”

- 5. 在“MFC 应用程序向导”对话框中，单击“应用程序类型”，然后在右侧单击“基于对话框”单选按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_364_0.png)

- 6. 单击“用户界面功能”，然后单击“关于框”以删除其复选框

- 7. 在“对话框标题”下，选择文本并将其替换为“对话框练习”

![](img/8d750926e7c1e0d6ded8725292a4384d_364_1.png)

- 8. 单击“高级功能”以查看其内容

- 9. 单击“生成的类”

- 10. 在“生成的类”列表中，单击 CExoDialog2App，然后在“类名”中将文本替换为 **CExerciseApp**

- 11. 在“生成的类”列表中，单击 CExoDialog2Dlg
  - 在“类名”中，将名称替换为 **CExerciseDlg**
  - 在“.h 文件”编辑框中，将文件名替换为 **ExerciseDlg.h**
  - 在“.cpp 文件”编辑框中，将文件名替换为 **ExerciseDlg.cpp**
  - 确保“基类”设置为 **CDialog**

![](img/8d750926e7c1e0d6ded8725292a4384d_365_0.png)

- 12. 单击“完成”
- 13. 测试应用程序并返回到 MSVC

## 12.2.3 应用程序中的模式对话框

某些应用程序需要各种对话框来完成其功能。在这种情况下，您可能需要从一个对话框调用另一个对话框并将其显示为模式。以下是一个示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_365_1.png)

WordPad 的“段落”对话框是一个模式对话框：当它显示时，用户无法使用 WordPad 的任何其他部分，除非先关闭此对象

由于对话框是使用类创建的，您必须做的第一件事是包含要调用的对话框的 CDialog 对象的头文件。

要从另一个窗口调用一个对话框，请选择要从中进行调用的事件（或消息）。声明另一个类的变量，并使用 CDialog::DoModal() 方法将其他对象显示为模式对话框。

从基于框架的应用程序的菜单中调用对话框的方式与从对话框中调用它的方式相同。





## 实践学习：向现有应用程序添加对话框

- 1. 启动一个名为 SDIAndDlg 的新 MFC 应用程序项目
- 2. 将其创建为单文档，然后单击完成
- 3. 若要添加对话框，在主菜单上，单击 项目 -> 添加资源...
- 4. 在添加资源对话框中，双击 对话框
- 5. 若要为新对话框创建类，右键单击它，然后单击 添加类...
- 6. 在 MFC 类向导中，将类名指定为 CExerciseDlg
- 7. 在基类组合框中，选择 CDialog，然后单击完成
- 8. 通过双击 资源视图 选项卡的 菜单 文件夹下的 IDR_MAINFRAME 来显示菜单
- 9. 单击 视图，然后单击其下的第一个空项。键入 - 并按 Enter 以添加分隔符
- 10. 在新分隔符下的菜单项中，键入 &Exercise... 并按 Enter
- 11. 右键单击新的 Exercise 菜单项，然后单击 添加事件处理程序...
- 12. 在 消息类型 中，访问 COMMAND 项。在 类列表 中，单击 CMainFrame。接受 函数处理程序名 然后单击 完成 添加并编辑
- 13. 将文件更改如下：

```cpp
#include "stdafx.h"
#include "SDIAndDlg.h"

#include "MainFrm.h"
#include "ExerciseDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif
...

void CMainFrame::OnViewExercise()
{
// TODO: Add your command handler code here
CExerciseDlg Dlg;
Dlg.DoModal();
}
```

- 14. 执行应用程序。在其主菜单上，单击 视图 -> Exercise...
- 15. 使用对话框后，关闭它并关闭应用程序以返回到 MSVC

### 12.3 属性表和向导

### 12.3.1 属性页简介

在某些应用程序中，您可能希望向对话框添加许多但必要且有用的控件。您可以通过三种主要方式解决此问题：

- 您可能需要大幅增加对话框的宽度和高度。虽然此解决方案有时有效，但可能会产生高度拥挤的对话框这一缺点

- 您可以隐藏一些控件，仅在需要时显示它们，例如响应用户单击按钮。此类应用程序的概念涉及不可预测且不切实际的设计。它最终还需要大量编码

- 第三种解决方案涉及使用属性页

属性页是一个对话框，可以位于另一个对话框的前面或后面。这有助于提供各种“物理上”分组为一个实体的对话框。每个部分由一个选项卡表示。选项卡通常位于顶部区域，每个选项卡用于标识特定页面：

![](img/8d750926e7c1e0d6ded8725292a4384d_367_0.png)

要使用属性页，用户单击其中一个。单击的页面将置于其他页面前面。用户可以单击另一个选项卡以选择不同的页面：

![](img/8d750926e7c1e0d6ded8725292a4384d_367_1.png)

### 12.3.2 创建属性页

属性页是从对话框设计的，必须具有以下特征：

- 样式：子窗口或 WS_CHILD
- 边框：细边框或 WS_POPUP
- 标题栏：启用或 WS_CAPTION
- 系统菜单：禁用或无 WS_SYSMENU
- 可见：禁用或无 WS_VISIBLE
- 禁用：启用或 WS_DISABLED

您可以像这样创建每个属性页，并且大小相同。如果您创建大小不同的对话框，当它们出现时，较高和/或较宽的尺寸将应用于所有其他属性页。

Visual C++ 通过显示 添加资源 对话框，展开 对话框 节点并选择 IDD_PROPPAGE_X 项之一，使创建属性页资源变得容易。

在为属性页添加资源后，与对话框一样，您可以为其添加类。与常规对话框不同，属性页基于 CPropertyPage 类，而 CPropertyPage 类本身基于 CDialog。CPropertyPage 类在 afxdlgs.h 头文件中声明。

## 实践学习：创建属性页

- 1. 使用 MFC AppWizard (exe) 或 MFC 应用程序，启动一个名为 Geometry 的新项目
- 2. 将其创建为基于对话框且无 关于 框，并将 对话框标题 设置为 Quadrilateral

![](img/8d750926e7c1e0d6ded8725292a4384d_368_0.png)

- 3. 将对话框的类名更改为 CQuadrilateral
- 4. 将对话框的头文件名更改为 Quadrilateral.h，源文件名更改为 Quadrilateral.cpp

![](img/8d750926e7c1e0d6ded8725292a4384d_369_0.png)

- 5. 单击完成
- 6. 在对话框上，单击 TODO 并按 Delete 三次，以删除 TODO 行、确定 和 取消 按钮
- 7. 在对话框显示时，访问其属性。将其 ID 更改为 IDD_QUADRILATERAL。如有必要，将其 标题 更改为 Quadrilateral。将其 样式 值更改为 子窗口。将其 边框 更改为 细边框。取消 系统菜单 复选框的选中标记或将其设置为 False。将其 可见 属性设置为 False 或取消其选中标记。如有必要，取消 禁用 复选框的选中标记或将其设置为 False。
- 8. 全部保存
- 9. 从 控件 工具栏，单击 编辑框 按钮 [ab]，然后在对话框中任意位置单击
- 10. 打开对话框的头文件。将其基类更改为 CPropertyPage。将 IDD 的值更改为 IDD_QUADRILATERAL

```cpp
class CQuadrilateral : public CPropertyPage
{
// Construction
public:
CQuadrilateral(CWnd* pParent = NULL); // standard constructor

// Dialog Data
//{{AFX_DATA(CQuadrilateral)
enum { IDD = IDD_QUADRILATERAL };
// NOTE: the ClassWizard will add data members here
//}}AFX_DATA
```

- 11. 按如下方式更改 CQuadrilateral 类的源文件：

```cpp
#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__ ;
#endif
/////////////////////////////////////////////////////////////////////////////
// CQuadrilateral dialog

CQuadrilateral::CQuadrilateral(CWnd* pParent /*=NULL*/)
	: CPropertyPage(CQuadrilateral::IDD)
{
	//{{AFX_DATA_INIT(CQuadrilateral)
	// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

void CQuadrilateral::DoDataExchange(CDataExchange* pDX)
{
	CPropertyPage::DoDataExchange(pDX);
	//{{AFX_DATA_MAP(CQuadrilateral)
	// NOTE: the ClassWizard will add DDX and DDV calls here
	//}}AFX_DATA_MAP
}

BEGIN_MESSAGE_MAP(CQuadrilateral, CPropertyPage)
	//{{AFX_MSG_MAP(CQuadrilateral)
	ON_WM_PAINT()
	ON_WM_QUERYDRAGICON()
	//}}AFX_MSG_MAP
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CQuadrilateral message handlers

BOOL CQuadrilateral::OnInitDialog()
{
	CPropertyPage::OnInitDialog();

	SetIcon(m_hIcon, TRUE);			// Set big icon
	SetIcon(m_hIcon, FALSE);		// Set small icon

	// TODO: Add extra initialization here

	return TRUE;  // return TRUE  unless you set the focus to a control
}

// If you add a minimize button to your dialog, you will need the code below
// to draw the icon.  For MFC applications using the document/view model,
// this is automatically done for you by the framework.

void CQuadrilateral::OnPaint()
{
	if (IsIconic())
	{
		CPaintDC dc(this); // device context for painting
		SendMessage(WM_ICONERASEBKGND, (WPARAM) dc.GetSafeHdc(), 0);
		// Center icon in client rectangle
		int cxIcon = GetSystemMetrics(SM_CXICON);
		int cyIcon = GetSystemMetrics(SM_CYICON);
		CRect rect;
		GetClientRect(&rect);
		int x = (rect.Width() - cxIcon + 1) / 2;
		int y = (rect.Height() - cyIcon + 1) / 2;
		// Draw the icon
		dc.DrawIcon(x, y, m_hIcon);
	}
	else
	{
		CPropertyPage::OnPaint();
	}
}
HCURSOR CQuadrilateral::OnQueryDragIcon()
{
	return (HCURSOR) m_hIcon;
}
```

- 12. 全部保存
- 13. 在主菜单上，单击 插入 -> 资源... (MSVC 6) 或 项目 -> 添加资源... (MSVC 7)
- 14. 在 添加资源 对话框中，单击 对话框 的 + 按钮以展开它
- 15. 单击 IDD_PROPPAGE_LARGE

![](img/8d750926e7c1e0d6ded8725292a4384d_371_0.png)

- 16. 单击 新建
- 17. 删除 TODO 行
- 18. 将新对话框的 ID 更改为 IDD_CIRCULAR，标题更改为 Circular
- 19. 在 控件 工具栏上，单击 滑块 按钮，然后在对话框中任意位置单击
- 20. 如果您使用的是 MSVC 6，右键单击 Circular 对话框，然后单击 类向导。将显示一个消息框。阅读它。选择 创建新类 并单击 确定。





输入 CCircular，并在“基类”组合框中选择 CPropertyPage

![](img/8d750926e7c1e0d6ded8725292a4384d_372_0.png)

单击两次 OK

如果你使用的是 MSVC 7，右键单击对话框，然后单击“添加类”...
将类名键入为 CCircular，并在“基类”组合框中选择 CPropertyPage

![](img/8d750926e7c1e0d6ded8725292a4384d_372_1.png)

单击“完成”

- 21. 添加另一个 IDD_PROPPAGE_LARGE 属性页面。删除其 TODO 行。
- 将其 ID 更改为 IDD_G3D，标题更改为 3-Dimensions

- 22. 在“控件”工具栏上，单击“复选框”按钮，然后单击对话框上的任意位置

- 23. 为 IDD_G3D 对话框创建或添加新类。将其命名为 CGeome3D。将其基于 CPropertyPage 类。

- 24. 按如下方式更改 IDR_MAINFRAME 图标的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_373_0.png)

- 25. 保存全部

## 12.3.3 属性页

要实现其功能，属性页面由一个称为属性页的对象组合在一起并作为一个实体保存。该属性页充当它们的父级。与其他控件一样，我们将看到属性页面必须添加到属性页中。

对于属性页，无需创建资源。属性页基于 CPropertySheet 类，该类不基于 CDialog，但提供与对话框相同的功能。因此，属性页有时被称为对话框。相反，CPropertySheet 基于 CWnd 类。因此，要实现你的属性页面，可以简单地声明一个 CPropertySheet 变量并使用它来显示应用程序，也可以从 CPropertySheet 以编程方式派生一个类。CPropertySheet 类在 afxdlgs.h 头文件中声明。

如果你决定直接使用 CPropertySheet 类，请在需要显示或实例化应用程序的位置为其声明一个变量，这可能位于 CWinApp::InitInstance() 事件中。要显示属性页，请调用其 DoModal() 方法。可以按如下方式执行：

```
BOOL CMyApp::InitInstance()
{
    CPropertySheet MySheet;
    MySheet.DoModal();
}
```

要指定你的属性页面属于属性页，请为每个页面声明一个变量。然后，调用 CPropertySheet::AddPage() 方法来添加每个属性页面。该方法的语法是：

```
void AddPage(CPropertyPage *pPage);
```

该方法获取每个页面的变量，并将其作为属性页的一部分添加。示例如下：

```
BOOL CMyApp::InitInstance()
{
    CPropertySheet MySheet;

    CFirstPage First;
    CSecondPage Second;

    MySheet.AddPage(&First);
    MySheet.AddPage(&Second);

    MySheet.DoModal();
}
```

如果你希望作为类更好地访问属性页，则应从 CPropertySheet 派生自己的类。你将能够使用这些构造函数中的任意一个或组合：

```
CPropertySheet();
CPropertySheet(UINT nIDCaption, CWnd *pParentWnd=NULL, UINT iSelectPage=0);
CPropertySheet(LPCTSTR lpszCaption, CWnd *pParentWnd=NULL, UINT iSelectPage=0);
```

默认构造函数用于与上面声明的 CPropertySheet 变量相同的情况。它允许你创建一个 CPropertySheet 实例，并在以后更改其特性。第二个和第三个构造函数都允许你为属性指定标题。如果要使用第一个，请在字符串表中创建一个带有标识符的字符串，并使用该 ID 作为参数。否则，在使用第二个构造函数声明变量时，可以直接提供一个以空字符结尾的字符串作为参数。

如果要为属性页指定标题，可以调用 CPropertySheet::SetTitle() 方法。其语法是：

```
void SetTitle(LPCTSTR lpszText, UINT nStyle = 0);
```

第一个参数是一个以空字符结尾的字符串，将作为新标题。如果要使标题显示以“Properties for”开头的字符串，请将第二个参数传递为 PSH_PROPTITLE。

## 实践学习：创建属性页

- 1. 在类视图中，右键单击 Geometry，然后单击“新建类”或“添加 -> 添加类”...
- 
- 2. 如果你使用的是 MSVC 6，请将类类型设置为 MFC 类
   如果你使用的是 MSVC 7，请单击 MFC 类，然后单击“打开”
   将类名设置为 CGeometrySheet
- 
- 3. 在“基类”组合框中，选择 CPropertySheet

![](img/8d750926e7c1e0d6ded8725292a4384d_375_0.png)

- 4. 单击“确定”或“完成”

- 5. 按如下方式更改 CGeometryApp 类的源代码：

```
// Geometry.cpp : Defines the class behaviors for the application.
//

#include "stdafx.h"
#include "Geometry.h"
#include "Quadrilateral.h"
#include "GeomeSheet.h"
#include "Circular.h"
#include "Geome3D.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CGeometryApp

BEGIN_MESSAGE_MAP(CGeometryApp, CWinApp)
    //{{AFX_MSG_MAP(CGeometryApp)
    //}}AFX_MSG_MAP
    ON_COMMAND(ID_HELP, CWinApp::OnHelp)
END_MESSAGE_MAP()

/////////////////////////////////////////////////////////////////////////////
// CGeometryApp construction
```

```
CGeometryApp::CGeometryApp()
{
}
/////////////////////////////////////////////////////////////////////////////
// The one and only CGeometryApp object
CGeometryApp theApp;
/////////////////////////////////////////////////////////////////////////////
// CGeometryApp initialization
BOOL CGeometryApp::InitInstance()
{
    AfxEnableControlContainer();
// Standard initialization
#ifdef _AFXDLL
    Enable3dControls();            // Call this when using MFC in a
    shared DLL
#else
    Enable3dControlsStatic();      // Call this when linking to MFC
    statically
#endif
```

```
CGeomeSheet GeoSheet("Geometric Calculations");
CQuadrilateral   Quad;
CCircular        Circ;
CGeome3D         G3D;
GeoSheet.AddPage(&Quad);
GeoSheet.AddPage(&Circ);
GeoSheet.AddPage(&G3D);
```

```
m_pMainWnd = &GeoSheet;
nResponse = GeoSheet.DoModal();
if (nResponse == IDOK)
{
}
else if (nResponse == IDCANCEL)
{
}
// Since the dialog has been closed, return FALSE so that we exit the
//  application, rather than start the application's message pump.
return FALSE;
}
```

- 6. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_377_0.png)

- 7. 返回 MSVC 并关闭项目（MSVC 6: 文件 -> 关闭工作区；MSVC 7: 文件 -> 关闭解决方案）

## 12.3.4 向导页

向导（如同属性页一样）是一系列被视为一个实体的对话框，能够极大地节省可用空间。当组合在一起时，这些对话框被称为向导页。与属性页面一样，向导页可以帮助程序员添加比具有相同尺寸的单个对话框更多的 Windows 控件。虽然属性页面在 z 轴上一个接一个地定位，但向导页的定位方式是：当一个显示时，其他页面完全隐藏。虽然用户可以通过单击属性页面的选项卡将其置于前面并将其他页面移至后面，但向导配备了“后退”或“下一步”等按钮。

向导的创建方法与属性页完全相同。每个涉及的对话框都使用相同的属性创建：

- ?? 样式：子级
- ?? 边框：细线
- ?? 标题栏：是
- ?? 系统菜单：否
- ?? 可见：否
- ?? 已禁用：是

每个页面都基于 CPropertyPage 类。要显示向导，请以与上面属性页面完全相同的方式使用 CPropertySheet 类。唯一的区别是，要使其成为向导，必须在调用 DoModal() 之前调用 CPropertySheet::SetWizardMode() 方法。SetWizardMode() 成员函数的语法是：

```
void SetWizardMode();
```

## 实践学习：创建向导

- 1. 打开“资源管理器”或“我的电脑”，显示包含上一个练习的父文件夹的内容

- 2. 在右侧窗格中，右键单击 Geometry，然后单击“复制”

- 3. 在同一右侧窗格的空白区域右键单击，然后单击“粘贴”

- 4. 将“Geometry 的副本”重命名为 WizardPages

- 5. 打开 WizardPages 项目或解决方案

- 6. 访问 CGeometryApp::InitInstance() 事件并按如下方式更改：

```
BOOL CGeometryApp::InitInstance()
{
    AfxEnableControlContainer();

    // Standard initialization

#ifdef _AFXDLL
    Enable3dControls();            // Call this when using MFC in a shared DLL
#else
    Enable3dControlsStatic();      // Call this when linking to MFC statically
#endif

    CGeomeSheet GeoSheet("Geometric Calculations");

    CQuadrilateral Quad;
    CCircular Circ;
    CGeome3D G3D;

    GeoSheet.AddPage(&Quad);
    GeoSheet.AddPage(&Circ);
    GeoSheet.AddPage(&G3D);

    m_pMainWnd = &GeoSheet;

    GeoSheet.SetWizardMode();

    int nResponse = GeoSheet.DoModal();
    if (nResponse == IDOK)
    {
    }
    else if (nResponse == IDCANCEL)
    {
    }

    // Since the dialog has been closed, return FALSE so that we exit the
    // application, rather than start the application's message pump.
    return FALSE;
}
```

- 7. 测试应用程序





![](img/8d750926e7c1e0d6ded8725292a4384d_379_0.png)

- 8. 返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_380_0.png)

## 第 13 章：控件设计

- 窗体
- 对话框消息和事件
- 浮动窗口
- 控件设计

### 13.1 窗体

### 13.1.1 简介

与对话框一样，窗体是用于承载 Windows 控件以允许用户与计算机交互的主要对象。与对话框一样，窗体本身除了所承载的控件外不代表任何内容。这意味着窗体本身并不提供任何重要功能，但可以配备使其成为其他视图类型的有价值替代方案的特性。

使用窗体时，用户通常与其承载的控件进行交互。这些控件可以放置在窗体上的任何位置。如果控件太多，或者控件的位置使得占用区域大于窗体一次能显示的区域，则窗体将配备滚动条。

窗体使用 **CFormView** 类创建，该类间接从 **CView** 派生，通过 **CScrollView**。

### 13.1.2 窗体创建

向应用程序提供窗体主要有三种方式。

创建窗体最简单的方法是使用应用程序向导。为此，在创建应用程序时，将基类设置为 **CFormView**。将创建一个基于 **CFormView** 类的文档/视图应用程序。向导将创建一个没有边框和标题栏的子窗口（总的来说，你不应尝试更改此窗口的属性）。另外，如果你创建支持数据库的应用程序，应用程序向导将创建一个可用于该数据库的窗体。

如果你已经创建了一个应用程序，例如基于 **CView**，你可以向应用程序添加窗体视图，将应用程序的基类更改为窗体视图，或用窗体视图替换其视图类。如果你向应用程序添加窗体视图，当应用程序启动时，用户将被提示从两个文档中选择一个。

你还有最后一个选择，即从头开始创建基于窗体视图的应用程序，但你几乎不应该这样做。之所以不应该花时间这样做，是因为所涉及的工作量很大，并且不一定能改进你的应用程序。

### 实践学习：创建基于窗体的应用程序

- 1. 显示“新建”或“新建项目”对话框，并指定要使用 MFC 应用程序向导或 MFC 应用程序
- 2. 将项目名称设置为 FormBased1

![](img/8d750926e7c1e0d6ded8725292a4384d_382_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_382_1.png)

- 3. 单击“确定”
- 4. 指定要创建单文档类型的应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_382_2.png)

- 5. 在最后一步中，在基类组合框中选择 CFormView

![](img/8d750926e7c1e0d6ded8725292a4384d_383_0.png)

- 6. 单击“完成”
- 7. 若要显示窗体，在资源视图中，展开“对话框”文件夹并双击 IDD_FORMBASED1_FORM
- 8. 在“属性”窗口中，注意其样式设置为子窗口，边框设置为无
- 9. 按 Ctrl + F5 测试应用程序
- 10. 查看后，返回到 MSVC
- 11. 窗体和对话框上的控件设计

### 13.2 对话框消息和事件

> 在本节中，除非另有说明，术语“对话框”或“基于对话框的对象”是指常规对话框、属性表、属性页或构成窗体的平面对话框窗口。

### 13.2.1 对话框作为控件初始化器

作为 Windows 控件最常用的宿主，对话框必须能够处理不仅涉及其自身存在，还涉及其所持控件的可用性、可见性和行为的消息。例如，如果你创建一个控件并将其放置在对话框上，有时你需要对其进行初始化并赋予初始值。虽然对话框提供构造函数，并且甚至从其父类 CWnd 继承了 WM_CREATE 消息和 PreCreateWindow() 事件，但如果你需要初始化控件，CDialog 对话框及其同类 PropertySheet、CPropertyPage 和窗体提供了一个可用于此目的的特殊事件。

WM_INITDIALOG：在对话框、属性表、属性页或窗体创建后但在此窗口显示之前，WM_INITDIALOG 消息会触发 OnInitDialog() 事件。它相当于其他框架和基于视图的窗口所使用的 PreCreateWindow() 事件。此事件应该是你初始化由基于对话框的对象承载的控件的首选位置。不要在对话框的构造函数中初始化控件。仅使用构造函数为使用 **new** 运算符的动态控件分配内存空间。

如果你创建基于对话框或基于窗体的应用程序，应用程序向导会自动为你生成 **WM_INITDIALOG** 消息。如果你向现有应用程序添加对话框、窗体、属性表或属性页，则此消息可能不会自动添加。你需要手动触发它。实际上，**WM_INITDIALOG** 消息继承自 CDialog 类。因此，你只需重写它。

### 实践学习：生成对话框消息

- 1. 启动一个新的 MFC 应用程序并将其命名为 DialogMessages
- 2. 将其创建为 **单文档** 并单击“完成”
- 3. 若要添加新对象，显示“添加资源”对话框并双击“对话框”
- 4. 将其 ID 更改为 **IDD_DYNAMIC_DLG**，将其 **标题** 更改为 **动态对象**
- 5. 为其添加一个类。将其命名为 **CDynamicDlg** 并基于 **CDialog** 类。单击“完成”
- 6. 为确保可以显示对话框，显示 IDR_MAINFRAME 菜单。在“视图”下，添加一个分隔符。然后添加一个标题为 **&动态...** 的菜单项并按 Enter
- 7. 右键单击“动态”菜单项并单击 **添加事件处理程序...**
- 8. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在类列表中，单击 CMainFrame 然后单击“添加”和“编辑”
- 10. 按如下方式实现该事件：

```cpp
// MainFrm.cpp : implementation of the CMainFrame class
//

#include "stdafx.h"
#include "DialogMessages.h"

#include "MainFrm.h"
#include "DynamicDlg.h"
...

void CMainFrame::OnViewDynamic()
{
    // TODO: Add your command handler code here
    CDynamicDlg Dlg;

    Dlg.DoModal();
}
```

- 11. 测试应用程序并返回到 MSVC
- 12. 单击“类视图”选项卡，如果需要，展开 DynamicMessages 节点。右键单击 CDynamicDlg 并单击“添加变量...”
- 13. 在变量类型组合框中键入 CWnd *，在变量名称编辑框中键入 m_Panel

![](img/8d750926e7c1e0d6ded8725292a4384d_385_0.png)

- 14. 单击“完成”
- 15. 在对话框的构造函数中，使用 new 运算符为动态控件分配内存。然后，在析构函数中，使用 delete 运算符销毁控件：

```
CDynamicDlg::CDynamicDlg(CWnd* pParent = NULL)
 : CDialog(CDynamicDlg::IDD, pParent)
 {
//{{AFX_DATA_INIT(CDynamicDlg)
 m_Panel = NULL;
//}}
}

CDynamicDlg::~CDynamicDlg()
{
 delete m_Panel;
}
```

- 7. 若要为对话框触发 OnInitDialog 事件，在“属性”窗口的组合框中应显示 CDynamicDlg。如果不是，在“类视图”中，单击 CDynamicDlg

在“属性”窗口中，单击“重写”按钮

- 8. 在“属性”窗口中向下滚动并单击 OnInitDialog。单击其箭头并单击 <添加> OnInitDialog

![](img/8d750926e7c1e0d6ded8725292a4384d_386_0.png)

- 9. 按如下方式实现该事件：

```
BOOL CDynamicDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CRect Recto(10, 10, 176, 138);

    m_Panel->Create("STATIC", NULL,
        WS_CHILD | WS_VISIBLE | WS_DLGFRAME,
        Recto, this, 0x166, NULL);

    return TRUE;  // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

- 10. 执行应用程序并使用主菜单显示“动态对象”对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_386_1.png)

- 11. 若要关闭对话框，单击其系统关闭按钮 ❌ 或 ❌。另外，关闭应用程序并返回到 MSVC
- 12. 打开 Geometry 应用程序。如果你没有它，请打开随本书附带的练习中的 Geometry1 应用程序
- 13. 如为上述 CDynamicDlg 类所做的那样，为 CGeomeSheet、CCircular 和 CGeome3D 类添加 OnInitDialog() 事件
- 14. 全部保存





## 13.2.2 其他基于对话框的 Windows 消息

WM_PAINT: 创建对话框后，如果要对其进行绘制或在其上绘制内容（例如更改其背景颜色），请使用 WM_PAINT 消息。如果创建基于对话框或表单的应用程序，此消息由向导自动生成。如果向应用程序添加基于对话框的对象并需要 OnPaint() 事件，则必须自行添加。

WM_CLOSE: 如前所述，常规对话框（包括属性表或向导）的标题栏上都配有系统关闭按钮 X。这允许用户随时关闭它。作为程序员，你的工作之一是控制应用程序，能够预测用户的“错误操作”。例如，假设你创建了一个没有取消按钮但有确定按钮（如最基本的消息框）的基于对话框的对象。如果用户单击系统关闭按钮 X，你可能不知道用户做了什么。当用户单击系统关闭按钮 X 时，WM_CLOSE 消息会触发 OnClose() 事件。重要的是要理解，WM_CLOSE 是消息而不是方法，这意味着它发送消息，而不执行操作。这意味着 OnClose() 事件在用户尝试关闭对话框但对话框实际关闭之前触发。

可以使用 OnClose() 事件来了解用户尝试关闭对话框之前在对话框上执行了哪些操作。还可以使用它来拒绝关闭对话框、向用户发出警告，或执行你认为必要的任何操作。如果在用户尝试关闭对话框时执行某些处理（例如验证某些值），并且仍想关闭对话框，请使用 CDialog::OnClose() 调用父事件处理程序。事实上，如果使用向导生成事件，此行代码会被添加到事件中。如果要有条件地关闭对话框，可以编写条件语句来检查是否写入了某些内容以关闭它。如果不想关闭对话框，请勿调用父 CDialog::OnClose() 事件。

WM_DESTROY: 一旦对话框（实际上任何 (CWnd) 窗口对象）关闭后，就必须将其销毁，以便回收其占用的内存。如果要在对象销毁前执行某些操作，请使用 WM_DESTROY 触发 OnDestroy() 事件。

## 实践学习：触发 Windows 事件

- 1. 打开上面创建的 DialogMessages 应用程序
- 在“类视图”选项卡中，单击 CDynamicDlg 以在“属性”窗口的组合框中显示它。
- 若要访问 WM_CLOSE 消息，请在“属性”窗口中单击“消息”按钮 [icon]

- 2. 单击 WM_CLOSE 项以显示其组合框。单击组合框的箭头，然后单击 <Add> OnClose

- 3. 要防止用户使用系统关闭按钮关闭对话框，请按如下方式实现事件：

```
void CDynamicDlg::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    MessageBox("In order to dismiss this dialog box, "
    "click either OK or Cancel");

    // CDialog::OnClose();
}
```

- 16. 运行应用程序。显示“动态对象”对话框并单击其系统关闭按钮以关闭

![](img/8d750926e7c1e0d6ded8725292a4384d_388_0.png)

- 4. 使用确定或取消按钮关闭对话框。另外，关闭应用程序并返回到 MSVC
-
- 5. 打开 Geometry 应用程序。如果没有，请打开随本书附带的 Geometry1 应用程序
-
- 6. 如同上面为 CDynamicDlg 类所做的那样，为 CQuadrilateral、CCircular 和 CGnome3D 类添加 WM_PAINT 消息
-
- 7. 保存所有

## 13.2.3 控件相关消息

WM_CTLCOLOR: 创建控件后，即可在屏幕上显示它。在任何时候（无论控件显示前还是显示后），如果需要执行某种绘制（例如更改其颜色），可以使用 WM_CTLCOLOR 消息，该消息会触发 OnCtlColor() 事件。

滚动条消息: 如我们在学习滚动条和基于拇指的控件时将了解到的，基于对话框的对象可以配备滚动条，就像基于视图的应用程序的框架一样。我们还将看到，这些控件不处理自己的滚动消息。它们依赖于其宿主。

如果对话框对象配备了一个或两个滚动条，或者其某个控件基于滚动操作，则当用户单击滚动条时，将分别基于 WM_HSCROLL 或 WM_VSCROLL 消息发送 OnHScroll() 或 OnVScroll() 事件。

## 13.3 浮动窗口

### 13.3.1 简介

浮动窗口是应用程序的一部分，表现为半对话框的对象。此类窗口本身不构成应用程序。它用于完成其所属的应用程序。浮动窗口的行为类似于对话框，主要区别在于用户不必关闭浮动窗口即可访问应用程序的其余部分（而模态对话框则必须关闭）。以下是使用浮动窗口的应用程序示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_389_0.png)

不同应用程序中使用了多种类型的浮动窗口。它们包括无模式对话框、工具栏和对话栏。

## 实践学习：介绍浮动窗口

- 1. 启动名为 Floating 的新项目
- 2. 将其创建为单文档，然后单击“完成”

### 13.3.2 无模式对话框

无模式对话框允许用户在对话框显示时访问主应用程序或应用程序的任何其他可能对象。用户可以在不再需要该对象时决定关闭它，或根据需要保持其显示。以下是示例：

WordPad 的“查找”对话框是无模式对话框的示例。尽管它在此图片中显示，但用户仍可以单击并激活背景中的任何窗口。

![](img/8d750926e7c1e0d6ded8725292a4384d_390_0.png)

由于无模式对话框在用户认为必要时关闭，可能会被遗忘，因此操作系统需要确保当其父应用程序关闭时该对象也会关闭，以便释放其内存资源并供其他应用程序使用。基于此，无模式对话框的创建与模态对话框略有不同。

创建无模式对话框有两种主要技术。首先可以声明一个 **DLGTEMPLATE** 变量并“填充”它。该结构定义如下：

```
typedef struct {
DWORD style;
DWORD dwExtendedStyle;
WORD cdit;
short x;
short y;
short cx;
short cy;
short ctl;
} DLGTEMPLATE, *LPDLGTEMPLATE;
```

从变量构建模板后，可以调用 **CDialog::CreateIndirect()** 方法来创建无模式对象。该方法有两个版本，如下所示：

```
BOOL CreateIndirect(LPCDLGTEMPLATE lpDialogTemplate, CWnd* pParentWnd = NULL);
BOOL CreateIndirect(HGLOBAL hDialogTemplate, CWnd* pParentWnd = NULL);
```

由于使用此类对话框涉及大量工作，我们将忽略它。

另一种可使用的技术是先创建对话框资源并将类与其关联。要正式创建无模式对话框并使其成为应用程序的一部分，可以调用 **CDialog** 类的 **Create()** 方法。它提供了两种语法，如下所示：

```
BOOL Create(UINT nIDTemplate, CWnd* pParentWnd = NULL);
BOOL Create(LPCTSTR lpszTemplateName, CWnd* pParentWnd = NULL);
```

与 **CDialog** 构造函数一样，*nIDTemplate* 参数是你在可视化创建对话框资源时使用的标识符。如果使用模板中的对话框，请将其名称指定为 *lpszTemplateName* 参数。要有效使用无模式对话框，必须从另一个窗口调用它。否则，你可以直接创建常规对话框。用于调用对话框的对象也负责关闭它（或“清理”它）。因此，调用无模式对话框的类“拥有”它。这意味着你可以将其指定为 *pParentWnd* 参数。

创建无模式对话框时，声明指向其类的指针。然后调用 **Create()** 方法，传递正在使用的标识符或模板。你可以在将作为其父级的类的构造函数中执行此操作。以下是示例：

```
CDialog5Dlg::CDialog5Dlg(CWnd* pParent = NULL)
: CDialog(CDialog5Dlg::IDD, pParent)
{
    **CCoolMode* Cool = new CCoolMode();**

    **Cool->Create(IDD_DLG_MDLS,this);**
}
```

要正式显示该对象，有多种选项。在设计时创建它时，可以将其 **可见** 属性设置为 True（实际上是在应用 **WS_VISIBLE** 样式）。如果未使其可见，或者无模式对话框在特定时间处于隐藏状态，可以以编程方式显示它。

## 实践学习：使用对话框方法

- 1. 要添加新对话框，请显示“添加资源”对话框并双击“Dialog”
- 2. 单击“确定”按钮并按两次 Delete 键以关闭“确定”和“取消”按钮
- 3. 使用“属性”窗口，将对话框的 ID 更改为 **IDD_DLG_FLOATER**，标题更改为 **浮动器**
- 4. 选中 **可见** 复选框或将其设置为 True
- 5. 选中 **工具窗口** 复选框或将其设置为 True
- 6. 将 **边框** 属性设置为 **可调整大小**
- 7. 为对话框添加一个类。将其命名为 CFloaterDlg，并基于 CDialog 类



![](img/8d750926e7c1e0d6ded8725292a4384d_392_0.png)

- 8. 单击“确定”

- 9. 为防止浮动窗口被关闭，在“类视图”中，单击 CFloaterDlg 将其选中。在“属性”窗口中，单击“消息”按钮。

- 10. 单击 WM_CLOSE 组合框的箭头，并选择列表中的唯一项

- 11. 当用户尝试关闭窗口时，我们将改为隐藏它，因为当父应用程序关闭时窗口将被关闭。因此，按如下方式实现该事件：

```
void CFloaterDlg::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    ShowWindow(FALSE);
    CDialog::OnClose();
}
```

- 12. 显示 MainFrm.h 头文件，并声明名为 Floater 的 CFloaterDlg 变量

```
#pragma once
#include "FloaterDlg.h"

class CMainFrame : public CFrameWnd
{
protected: // create from serialization only
    CMainFrame();
    DECLARE_DYNCREATE(CMainFrame)

// Attributes
public:

// Operations
public:
    CFloaterDlg *Floater;
```

- 13. 显示 MainFrm.cpp 文件，并使用 new 运算符初始化 Floater 变量。然后，使用 OnCreate() 事件创建浮动窗口：

```
CMainFrame::CMainFrame()
{
    // TODO: add member initialization code here
    Floater = new CFloaterDlg;
}
...
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;
    ...
    Floater->Create(IDD_DLG_FLOATER, this);
    return 0;
}
```

- 14. 为了让用户能够显示或隐藏 Floater 窗口，显示 IDR_MAINFRAME 菜单并单击“视图”

- 15. 在“状态栏”菜单项下添加一个分隔符。在新分隔符下方的框中，添加一个标题为 &Floater... 的菜单项，然后按 Enter

- 16. 右键单击 Floater 菜单项，然后单击“添加事件处理程序...”

- 17. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在“类列表”中，单击 CMainFrame，然后单击“添加”和“编辑”

- 18. 按如下方式更改 MainFrm.cpp 文件：

```
void CMainFrame::OnViewFloater()
{
    // TODO: Add your command handler code here
    // Display the window, even if it is already displaying
    Floater->ShowWindow(SW_SHOW);
}
```

- 19. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_394_0.png)

- 20. 返回到 MSVC

## 13.3.3 无模式属性表

与常规对话框一样，属性表可以创建为浮动窗口。无模式属性表不显示“确定”、“取消”或“应用”按钮。它提供可用于更好地管理可用空间的属性页。

无模式属性表的创建方式与模式属性表相同。您可以先创建用作属性页的对话框。这些对话框必须具有与模式属性表相同的特征，并且应为每个对话框创建一个类；一个基于 CPropertyPage 的类。创建页面及其类后，您将需要一个属性表类。您可以直接使用 CPropertySheet 类，或从中派生您自己的类。要以无模式方式显示属性表，请不要调用 DoModal() 方法，而应使用 CPropertySheet::Create() 成员函数。其语法为：

```
BOOL Create(CWnd* pParentWnd = NULL, DWORD dwStyle = (DWORD)-1, DWORD dwExStyle = 0);
```

pParentWnd 参数是拥有属性表的对象。这通常是调用或显示属性表的类。如果将此参数传递为 NULL 值，则桌面拥有属性表。

dwStyle 参数允许您指定用于显示属性表的样式。您可以使用我们为对话框审查过的相同窗口样式。您不必为该参数提供值。在这种情况下，您可以将其传递为 -1。这将通过组合 WS_CAPTION、WS_SYSMENU、DS_MODALFRAME、WS_POPUP、WS_VISIBLE 和 DS_CONTEXT_HELP 样式，为属性表提供带有系统“关闭”按钮的标题栏、边框和边框。

dwExStyle 参数允许您指定要在属性表上使用的扩展样式。如果不传递此参数或将其传递为 0，则属性表将基于默认 WS_EX_DLGMODALFRAME 样式具有一个边框。

### 实践学习：创建浮动属性表

- 1. 显示“添加资源”对话框。展开“对话框”节点，双击 IDD_PROPPAGE_SMALL。删除其 TODO 行。将其 ID 更改为 IDD_SMALL_PAGE，标题更改为 Small。为对话框添加一个类。将其命名为 CSmallPage，并基于 CPropertyPage

- 2. 以同样的方式，添加另一个 IDD_PROPPAGE_SMALL 对话框。删除其 TODO 行。将其 ID 更改为 IDD_MEDIUM_PAGE，标题更改为 Medium。为对话框添加一个类。将其命名为 CMediumPage，并基于 CPropertyPage

- 3. 添加一个名为 CFloatingSheet 且基于 CPropertySheet 的类

- 17. 按如下方式更改头文件：

```
#pragma once

#include "SmallPage.h"
#include "MediumPage.h"

// CFloatingSheet

class CFloatingSheet : public CPropertySheet
{
    DECLARE_DYNAMIC(CFloatingSheet)

public:
    // CFloatingSheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT iSelectPage = 0);
    CFloatingSheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT iSelectPage = 0);
    virtual ~CFloatingSheet();

protected:
    DECLARE_MESSAGE_MAP()

public:
    afx_msg void OnClose();
    CSmallPage pgSmall;
    CMediumPage pgMedium;
};
```

- 4. 在其源文件中，按如下方式添加每个页面：

```
// FloatingSheet.cpp : implementation file
//

#include "stdafx.h"
#include "Floating.h"
#include "FloatingSheet.h"

// CFloatingSheet

IMPLEMENT_DYNAMIC(CFloatingSheet, CPropertySheet)

/*
CFloatingSheet::CFloatingSheet(UINT nIDCaption, CWnd* pParentWnd, UINT iSelectPage)
: CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
{
}
*/

CFloatingSheet::CFloatingSheet(LPCTSTR pszCaption, CWnd* pParentWnd, UINT iSelectPage)
:CPropertySheet(pszCaption, pParentWnd, iSelectPage)
{
    AddPage(&pgSmall);
    AddPage(&pgMedium);
}

CFloatingSheet::~CFloatingSheet()
{
}

BEGIN_MESSAGE_MAP(CFloatingSheet, CPropertySheet)
    ON_WM_CLOSE()
END_MESSAGE_MAP()

// CFloatingSheet message handlers

void CFloatingSheet::OnClose()
{
    // TODO: Add your message handler code here and/or call default
    ShowWindow(FALSE);

    // CPropertySheet::OnClose();
}
```

- 5. 显示 IDR_MAINFRAME 菜单，在“视图”菜单的 Floater 菜单项下，添加一个标题为 Fl&oating 的新项，然后按 Enter

- 6. 右键单击 Floating 菜单项，然后单击“添加事件处理程序...”

- 7. 接受消息类型为 COMMAND。接受建议的函数处理程序名称。在“类列表”中，单击 CMainFrame，然后单击“添加”和“编辑”

- 8. 访问 MainFrm.h 头文件。然后，声明一个指向属性表类的指针，并将其命名为 FSheet：

```
// MainFrm.h : interface of the CMainFrame class

#pragma once

#include "FloatingDlg.h"
#include "FloatingSheet.h"

class CMainFrame : public CFrameWnd
{
protected: // create from serialization only
    CMainFrame();
    DECLARE_DYNCREATE(CMainFrame)

// Attributes
public:

// Operations
public:
    CFloatingDlg *Floater;
    CFloatingSheet *FSheet;
```

- 9. 在 CMainFrame 类的构造函数中，使用 new 运算符初始化 CFloatingSheet 指针：

```
CMainFrame::CMainFrame()
{
    // TODO: add member initialization code here
    Floater = new CFloatingDlg;
    FSheet = new CFloatingSheet("Properties");
}
```

- 10. 在 CMainFrame::OnCreate() 事件中，按如下方式创建并显示属性表：

```
int CMainFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if (CFrameWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    ...

    Floater->Create(IDD_DLG_FLOATER, this);
    FSheet->Create(this,
        WS_CHILD | WS_POPUP | WS_CAPTION |
        WS_SYSMENU | WS_VISIBLE,
        WS_EX_TOOLWINDOW);

    return 0;
}
```

- 11. 按如下方式实现 OnViewFloating() 事件：

```
void CMainFrame::OnViewFloating()
{
    // TODO: Add your command handler code here
    // Display the property sheet, even if it is already displaying
    FSheet->ShowWindow(SW_SHOW);
}
```

- 12. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_397_0.png)

- 13. 返回到 MSVC





## 13.4 控件设计

### 13.4.1 控件选择和添加

用于为应用程序提供功能的控件由名为“控件工具箱”的对象提供。MSVC 6 和 MSVC 7 的控件工具箱均可访问 25 个控件：

![](img/8d750926e7c1e0d6ded8725292a4384d_398_0.png)

更多称为 ActiveX 控件的对象可以被访问并添加到控件工具箱中，但这些额外对象仅对当前应用程序可用。要将 Windows 控件提供给用户，您需要将它们添加到其宿主对象（也称为父窗口）中。为此，您大多从控件工具栏单击所需控件，然后单击宿主上的某个区域。您可以根据需要在对话框上继续添加控件。

如果您想反复添加同一个控件，请按住 Ctrl 键。然后单击控件工具栏上的控件并释放 Ctrl。接着单击宿主上的所需区域。每次单击时，控件都会被添加到窗体或对话框中。添加足够数量的控件后，请再次单击控件工具栏上的控件以取消选中它。您也可以按 Esc 键。

您无法在宿主上选择多个控件进行添加。

您可以使用的另一种可视化添加控件的技术是对其进行“设计”。为此，在从控件工具栏单击控件后，您可以在父窗口上按住鼠标，然后向左、向上、向右或向下拖动。拖动时，您可以参考状态栏右侧部分来查看控件的当前位置和尺寸：

![](img/8d750926e7c1e0d6ded8725292a4384d_399_0.png)

### 13.4.2 使用网格设置控件的位置和大小

为了帮助您在设计时定位正在添加的控件，您可以显示一些引导网格点。为此，您可以单击“切换网格”按钮。在这种情况下，控件可以使用网格作为指南，在父窗口边框内的任意位置定位和调整大小，如上述红色矩形所示。没有控件可以定位在客户区之外。此视图上的点控制控件的位置和位置：

![](img/8d750926e7c1e0d6ded8725292a4384d_399_1.png)

当您单击父窗口主体时，控件的左上角将定位在一个点上，控件的尺寸（宽度和高度）将与其右侧和底部的下一个点对齐。为避免此默认行为，在单击父窗口主体之前，请按住 Alt 键；然后单击并拖动以绘制控件的矩形形状。位置将是您单击的位置，即使您单击了两个点之间。尺寸将在您释放鼠标处停止，即使它位于两个点之间。

在显示网格的父窗口上放置控件后，子控件的边框只能与空白点对齐。网格使用称为对话框单位（DLU）的度量进行分隔。默认情况下，两个垂直对齐的点之间相隔 5 个 DLU 的高度。两个水平对齐的点之间相隔 5 个 DLU 的宽度。如果这些度量过高，您有两个选项可用：

- 放置控件后，为更精确地控制其位置，请按键盘上的向上、向左、向右或向下箭头键。在这种情况下，控件将沿您选择的方向移动一个像素。为控制其大小，请按住 Shift 键。然后按向上或向下箭头键仅移动控件的底部边框；或按向左或向右键移动控件的右侧边框。

- 要修改虚线网格之间的距离，请显示来自布局 (MSVC 6) 或格式 (MSVC 7) 菜单的“引导设置”对话框，然后修改“网格间距”部分中的宽度和/或高度值：

![](img/8d750926e7c1e0d6ded8725292a4384d_400_0.png)

### 13.4.3 不使用网格设置控件的位置和大小

Visual C++ 还允许您在不使用网格的情况下定位控件。如果您不想使用网格，可以将其隐藏。为此，请单击“切换辅助线”按钮 ![切换辅助线按钮图标]，客户区中将出现一个（蓝色虚线）矩形：

![](img/8d750926e7c1e0d6ded8725292a4384d_401_0.png)

这个（蓝色虚线）矩形允许您有效控制可用于控件的区域。要设置可用区域的位置和尺寸，请单击（蓝色虚线）矩形的边框或角之一，并向所需区域拖动。如果控件定位在移动的边框上，控件将相应地重新定位：

![](img/8d750926e7c1e0d6ded8725292a4384d_401_1.png)

设置（蓝色虚线）矩形的位置和区域后，您可以添加控件，但不能将控件移动到该（蓝色虚线）矩形之外。其目的是允许您在（临时）受限区域内设计控件或一组控件。（蓝色虚线）矩形提供了一种有效的对齐控件的方法。使用它之后，如果您想在其外部添加和操作控件，应该显示网格。

### 实践学习：向对话框添加控件

- 1. 创建一个新的基于对话框的应用程序并将其命名为 Dialog11a
- 2. 单击“切换网格”按钮
- 3. 在“控件”窗口中，单击按钮控件，然后在对话框左上角的某个位置单击（无需精确）：

![](img/8d750926e7c1e0d6ded8725292a4384d_402_0.png)

- 4. 在“控件”窗口中，单击编辑框控件 abl
- 5. 在对话框上，在对话框中左侧中间部分按住鼠标（无需精确）
- 6. 向下向右拖动（无需精确）：

![](img/8d750926e7c1e0d6ded8725292a4384d_402_1.png)

- 7. 释放鼠标
- 8. 从“控件”窗口中，单击垂直滚动条控件并释放 Ctrl 键
- 9. 在对话框上，单击对话框未占用区域三次（无需精确）
- 10. 要取消选择垂直滚动条控件，请按 Esc

### 13.4.4 在父窗口上选择控件

要可视化操作控件，您首先需要选择它。要选择控件，只需单击它即可。被选中的控件周围带有 8 个（蓝色）句柄。

要在同一区域选择多个控件，请在对话框上单击并绘制一个围绕所有所需控件的“假”矩形。所选组中的第一个控件带有 8 个（蓝色）句柄，而同一所选组中的其他控件（每个）带有 8 个句柄。

要随机选择控件，请单击其中一个。按住 Shift 或 Ctrl 键。然后单击每个所需控件。

### 实践学习：在父窗口上选择控件

- 1. 打开 Form11a 应用程序
- 2. 如果窗体未显示，在资源视图中，展开 Form11a 资源并展开对话框文件夹。然后双击 IDD_FORM11A_FORM。在窗体上，单击下方的编辑框。请注意，它周围显示 8 个句柄：
- 3. 要选择一组控件，请从对话框左上角部分按住鼠标。然后向下向右拖动，绘制一个包括对话框顶部区域所有三个按钮的矩形：

![](img/8d750926e7c1e0d6ded8725292a4384d_403_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_404_0.png)

- 4. 请注意，所选组中的第一个控件周围有 8 个蓝色句柄：

![](img/8d750926e7c1e0d6ded8725292a4384d_404_1.png)

- 5. 单击对话框上的空白区域以取消全选
- 6. 要随机选择控件，请单击左上角部分的 Button1
- 7. 按住 Shift 键
- 8. 然后单击右下角的滚动条。单击左下角的编辑控件
- 9. 释放 Shift 键

![](img/8d750926e7c1e0d6ded8725292a4384d_405_0.png)

- 10. 单击窗体上的空白区域以取消选择控件

### 13.4.5 控件大小调整

将控件添加到对话框后，它将采用默认大小或您绘制时的大小。为了帮助调整窗体或对话框上控件的大小，Visual C++ 提供了由黑点组成的可视网格。要显示或隐藏网格，请单击“切换网格”按钮。网格点的尺寸以对话框单位（DLU）为单位，默认值设置为 5。要更改此间距，请从布局菜单显示“引导设置”对话框并设置所需值。

要更改控件的大小，请先选择它。然后将鼠标定位在其句柄之一上。鼠标将变为大小调整光标，指示您可以应用的可能大小调整类型。鼠标光标如下：

| 光标 | 描述 |
| :--- | :--- |
| | 沿西北-东南方向移动调整大小的边框 |
| | 缩小或加高控件 |
| | 沿东北-西南方向移动调整大小的边框 |
| | 缩小或放大控件 |

要调整控件大小，即赋予其特定宽度或高度，请将鼠标定位在句柄之一上，并向所需方向拖动。

如果“切换网格”按钮处于按下状态，在这种情况下对话框或窗体将显示网格指示器，控件只能在虚线上移动或调整大小。如果您不想遵循网格指示器，您有两个替代方案。您可以通过“切换辅助线”按钮隐藏网格指示器。另一方面，您可以按住 Alt 键，然后单击控件或其大小调整句柄之一并向所需方向拖动。

要同时调整多个控件的大小，请先选择它们。然后使用对话框工具栏上的以下按钮：

| 按钮 | 名称 | 描述 |
| :--- | :--- | :--- |



| | 设置相同宽度 | 将相同宽度应用于所有选定的控件。使用的宽度将是最后选定的控件的宽度 |
|---|---|---|
| | 设置相同高度 | 将相同高度应用于所有选定的控件。使用的高度将是最后选定的控件的高度 |
| | 设置相同大小 | 将相同宽度和高度应用于所有选定的控件。使用的高度将是最后选定的控件的高度 |

### 实践学习：调整控件大小

- 1. 单击下方的大型编辑框以将其选中。
- 2. 将鼠标定位在下边框的中间控点上：

![](img/8d750926e7c1e0d6ded8725292a4384d_406_0.png)

- 3. 单击并向上拖动，直到引导水平线位于控件中间：

![](img/8d750926e7c1e0d6ded8725292a4384d_406_1.png)

- 4. 释放鼠标
- 5. 打开 Dialog1 lb 应用程序
- 6. 显示对话框并单击切换网格按钮
- 7. 单击顶部的编辑控件。然后按住 Ctrl
- 8. 单击中间的编辑控件，然后单击底部的编辑控件。释放 Ctrl
- 9. 在对话框工具栏上，单击“设置相同宽度”按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_407_0.png)

### 13.4.6 控件位置

你在对话框或窗体上放置的控件会位于其指定位置。大多数时候，这些位置并不实用。你可以将它们移动到你选择的任何位置。

要移动控件，请单击并拖动它，当鼠标光标为十字时，朝所需方向拖动，直到到达预期位置。

要移动一组控件，首先选中它们。然后将选择拖动到所需位置。

为了帮助定位控件，Visual C++ 在对话框工具栏中提供了以下按钮：

| 按钮 | 名称 | 按钮 | 名称 | 按钮 | 名称 |
|---|---|---|---|---|---|
| [icon] | 左对齐 | [icon] | 顶部对齐 | [icon] | 垂直分布 |
| [icon] | 右对齐 | [icon] | 底部对齐 | [icon] | 水平分布 |
| [icon] | 横向分布 | [icon] | 纵向分布 | | |

### 实践学习：移动控件

- 1. 在编辑控件仍被选中的情况下，在对话框工具栏上，单击“下移”按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_408_0.png)

- 2. 单击对话框上的空白区域以取消选择所有内容。
- 3. 单击下方的编辑控件。然后按住 Shift
- 4. 单击中间的编辑控件，然后单击顶部的编辑控件，然后释放 Shift
- 5. 在对话框工具栏上，单击“左对齐”按钮 [icon]

![](img/8d750926e7c1e0d6ded8725292a4384d_408_1.png)

- 6. 保存所有内容并关闭应用程序

### 13.4.7 制表顺序

你添加到窗体或对话框中的控件会按照添加顺序排列。当你在已有其他控件的主机上添加控件时，无论你将新控件放置在哪个部分或区域，它都会按顺序位于现有控件的末尾。如果不修复它，用户将很难在控件之间导航。

控件导航的顺序称为制表顺序。在设计窗体或对话框时，要更改控件的顺序，在主菜单上单击“布局”或“格式”，然后单击“制表顺序”或按 Ctrl + D。

### 实践学习：控制制表顺序

- 1. 在主菜单上，单击“布局”（Visual C++ 6）或“格式”（Visual C++ 7），然后单击“制表顺序”

![](img/8d750926e7c1e0d6ded8725292a4384d_409_0.png)

- 2. 要更改控件的顺序或序列，请单击顶部的编辑控件。注意其顺序会更改为 1
- 3. 单击中间的编辑控件，然后单击下方的编辑控件

![](img/8d750926e7c1e0d6ded8725292a4384d_409_1.png)

- 4. 保存所有内容

![](img/8d750926e7c1e0d6ded8725292a4384d_410_0.png)

## 第 14 章：控件功能

- 控件处理
- 控件管理
- 控件实例和句柄
- 访问控件信息

### 14.1 控件处理

### 14.1.1 简介

关于你的应用程序中每个控件，有两条特别重要的信息。一条是控件中存储的信息，另一条是用户可以对该控件执行的操作或操作类型。在最基本的层面上，在应用程序生命周期的某个时刻，控件持有一个值，这个值可能对你或用户特别感兴趣。另一方面，在与计算机交互时，基于你的应用程序，用户通常会面对各种不同类型的控件，它们执行不同的操作并产生不同的结果。这些是控件的两个特征（它们的值以及用户可以对它们执行的操作），你应该尽可能了解你选择在应用程序中涉及的控件。

### 实践学习：介绍控件变量

- 1. 打开 Geometry 应用程序。如果你没有它，请打开本书随附练习中的 Geometry1 应用程序
- 2. 测试应用程序以确保其正常工作。然后关闭它并返回到 MSVC
- 3. 单击“资源视图”选项卡，展开“对话框”文件夹，然后双击 IDD_QUADRILATERAL。删除对话框上的现有控件
- 4. 在控件工具栏上，单击“自定义控件”按钮，然后在对话框顶部中间区域单击。在“属性”窗口中：将其 ID 更改为 **IDC_LBL_SIDE** 将其标题设置为 **&边** 将类名设置为 **静态**
- 5. 仅使用自定义控件对象，按如下方式设计属性页的其余部分（控件从左到右，然后从上到下列出）：

![](img/8d750926e7c1e0d6ded8725292a4384d_411_0.png)

| ID | 标题 | 类 | 样式 | 扩展样式 |
|---|---|---|---|---|
| IDC_LBL_SSIDE | &边: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_SSIDE | | 编辑 | 0x50810000 | 0x0 |
| IDC_BTN_SCALC | &计算: | 按钮 | 0x50010000 | 0x0 |
| IDC_LBL_SPRM | &周长: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_SPRM | | 编辑 | 0x50810000 | 0x1 |
| IDC_LBL_SAREA | &面积: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_SAREA | | 编辑 | 0x50800000 | 0x1 |
| IDC_LBL_RLENGTH | &长度: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_RLENGTH | | 编辑 | 0x50810000 | 0x0 |
| IDC_LBL_RHEIGHT | &高度: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_RHEIGHT | | 编辑 | 0x50810000 | 0x0 |
| IDC_BTN_RCALC | 计算 | 按钮 | 0x50010000 | 0x0 |
| IDC_LBL_RPRM | P&周长: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_RPRM | | 编辑 | 0x50810000 | 0x1 |
| IDC_LBL_RAREA | A&面积: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_RAREA | | 编辑 | 0x50810000 | 0x1 |

- 6. 全部保存
- 7. 单击对话框上的任意位置以确保其获得焦点。按 Ctrl + A 选择所有控件。按 Ctrl + C 复制选择内容
- 8. 打开 IDD_CIRCULAR 对话框。删除其控件并拖动其右下角以将其大小设置为 320 x 200
- 9. 单击对话框主体中的任意位置。按 Ctrl + V 粘贴选择内容
- 10. 按如下方式更改控件的 ID 和标题（从左到右，从上到下）：

| ID | 标题 | 类 | 样式 | 扩展样式 |
|---|---|---|---|---|
| IDC_LBL_CRADIUS | &半径: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_CRADIUS | | 编辑 | 0x50810000 | 0x0 |
| IDC_BTN_CCALC | &计算 | 按钮 | 0x50010000 | 0x0 |
| IDC_LBL_CCIRC | 圆周&长: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_CCIRC | | 编辑 | 0x50810000 | 0x1 |
| IDC_LBL_CAREA | &面积: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_CAREA | | 编辑 | 0x50800000 | 0x1 |
| IDC_LBL_VRADIUS | 半&径: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_VRADIUS | | 编辑 | 0x50810000 | 0x0 |
| IDC_LBL_HRADIUS | 半&径: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_HRADIUS | | 编辑 | 0x50810000 | 0x0 |
| IDC_BTN_ECALC | 计算 | 按钮 | 0x50010000 | 0x0 |
| IDC_LBL_ECIRC | 圆周&长: | 静态 | 0x50010000 | 0x1 |
| IDC_EDT_ECIRC | | 编辑 | 0x50810000 | 0x1 |
| IDC_LBL_EAREA | 面&积: | 静态 | 0x50010000 | 0x0 |
| IDC_EDT_EAREA | | 编辑 | 0x50810000 | 0x0 |

- 11. 全部保存。以防剪贴板内容发生更改，请单击对话框主体，按 Ctrl + A 并按 Ctrl + C
- 12. 打开 IDD_G3D 对话框。删除其控件并将其大小设置为 320 x 210。然后，单击其主体
- 13. 按 Ctrl + V 粘贴
- 14. 在对话框上选择左侧和右侧的控件组合。将它们复制并粘贴到现有控件下方





15. 按以下方式更改控件的 ID、标题和样式（从左到右，从上到下）：

![](img/8d750926e7c1e0d6ded8725292a4384d_413_0.png)

| ID | Caption | Class | Style | ExStyle |
|---|---|---|---|---|
| IDC_LBL_USIDE | &边: | Static | 0x50010000 | 0x0 |
| IDC_EDT_USIDE | | Edit | 0x50810000 | 0x0 |
| IDC_BTN_UCALC | &计算 | Button | 0x50010000 | 0x0 |
| IDC_LBL_UAREA | &面积: | Static | 0x50010000 | 0x0 |
| IDC_EDT_UAREA | | Edit | 0x50810000 | 0x1 |
| IDC_LBL_UVOL | &体积: | Static | 0x50010000 | 0x0 |
| IDC_EDT_UVOL | | Edit | 0x50800000 | 0x1 |
| IDC_LBL_BLENGTH | &长度: | Static | 0x50010000 | 0x0 |
| IDC_EDT_BLENGTH | | Edit | 0x50810000 | 0x0 |
| IDC_LBL_BHEIGHT | &高度: | Static | 0x50010000 | 0x0 |
| IDC_EDT_BHEIGHT | | Edit | 0x50810000 | 0x0 |
| IDC_LBL_BWIDTH | &宽度 | Static | 0x50010000 | 0x0 |
| IDC_EDT_BWIDTH | | Edit | 0x50810000 | 0x0 |
| IDC_BTN_BCALC | 计算 | Button | 0x50010000 | 0x0 |
| IDC_LBL_BAREA | A&面积: | Static | 0x50010000 | 0x1 |
| IDC_EDT_BAREA | | Edit | 0x50810000 | 0x1 |
| IDC_LBL_BVOL | V&体积: | Static | 0x50010000 | 0x0 |
| IDC_EDT_BVOL | | Edit | 0x50810000 | 0x0 |

16. 完全关闭 MSVC。当询问是否保存时，每次都单击“是”。

### 14.1.2 控件的控件变量：

在向应用程序以可视方式添加控件后，如果要在代码中引用它，可以基于该控件或与其关联声明一个变量。MFC 库允许为应用程序中使用的某些控件声明两种类型的变量：值变量或控件变量。

控件变量是基于管理控件的类的变量。例如，静态控件基于 CStatic 类。因此，如果向应用程序添加了静态控件，并且稍后想要引用它，可以在其父窗口的头文件中声明一个 CStatic 变量。示例如下：

```
class CExchangeDlg : public CDialog
{
    ...
public:
    CStatic stcAdvanced;
};
```

控件变量适用于所有控件。

Visual C++ 程序员习惯将控件变量的名称以 m_ 开头。

### 实践学习：添加控件变量

- 1. 再次打开 MSVC 并打开上面创建的 Geometry 应用程序。如果没有，请打开随本书附带的 Geometry2 应用程序

- 2. 打开 IDD_QUADRILATERAL 对话框并根据需要调整位置和尺寸，或打开随本书附带的 Geometry2 应用程序

- 3. 要声明控件变量，在对话框上，右键单击 Side 右侧的编辑框，然后单击“添加变量...”

![](img/8d750926e7c1e0d6ded8725292a4384d_414_0.png)

- 4. 在“添加成员变量向导”中，在“变量类型”组合框中，在“类别”组合框中选择 CEdit，在“变量名”编辑框中选择 Control，键入 m_SquareSide

![](img/8d750926e7c1e0d6ded8725292a4384d_415_0.png)

- 5. 单击“完成”

- 6. 同样地，为属性页上的每个编辑框添加一个 CEdit 控件变量，并按从上到下的顺序命名为 m_SquarePerimeter、m_SquareArea、m_RectLength、m_RectHeight、m_RectPerimeter 和 m_RectArea。

- 7. 打开 Quadrilateral.h 文件并检查是否已添加变量：

```
// Quadrilateral.h : header file
//

#pragma once
#include "afxwin.h"

// CQuadrilateral dialog
class CQuadrilateral : public CPropertyPage
{
	// Construction
public:
	CQuadrilateral(CWnd* pParent = NULL);	// standard constructor

	// Dialog Data
	enum { IDD = IDD_QUADRILATERAL };

	protected:
	virtual void DoDataExchange(CDataExchange* pDX);	// DDX/DDV support

// Implementation
protected:
	HICON m_hIcon;

// Generated message map functions
	virtual BOOL OnInitDialog();
	afx_msg void OnPaint();
	afx_msg HCURSOR OnQueryDragIcon();
	DECLARE_MESSAGE_MAP()
public:
	// The control variables for the square
	CEdit m_SquareSide;
	CEdit m_SquarePerimeter;
	CEdit m_SquareArea;
	// The control variables for the rectangle
	CEdit m_RectLength;
	CEdit m_RectHeight;
	CEdit m_RectPerimeter;
	CEdit m_RectArea;
};
```

- 8. 全部保存

### 14.1.3 控件的数据交换

声明变量后，必须将其“映射”到它所引用的控件，否则该变量将表现得就像其他变量一样，无法直接访问您想要引用的控件。要指定变量引用哪个控件，必须调用 DDX_Control() 框架函数。该函数的语法如下：

```
void AFXAPI DDX_Control(CDataExchange* pDX, int nIDC, CWnd& rControl);
```

第一个参数 pDX 是指向 CDataExchange 的指针。nIDC 参数是变量将引用的控件的标识符。rControl 参数是您为变量指定的名称。调用此函数的示例如下：

```
DDX_Control(pIDC, IDC_STATIC_ADV, stcAdvanced);
```

实际上，pDX 参数处理映射。它在您的 rControl 变量和 rControl 必须引用的 nIDC 控件之间创建关系。除此之外，pDX 确保两个实体之间可以轻松流动信息。pDX 参数指向的 CDataExchange 类是一个无父类的类，意味着它既不基于 CObject 也不基于 CWnd。

DDX_Control() 函数可以为每个打算映射到控件的变量调用。调用这些函数中的任何一个时，映射必须在 CWnd::DoDataExchange() 事件中执行。其语法如下：

```
virtual void DoDataExchange(CDataExchange* pDX);
```

如您所见，此事件会传递一个 CDataExchange 指针。该指针随后将成为 DDX_Control() 函数的第一个参数。在幕后，这允许对话框（即控件的父级）更好地管理应用程序与控件之间的信息交换。

此回顾有助于了解变量将如何声明并与预定控件关联。在实际中，这项工作通常由 Visual C++ 为您处理，而且也应始终由其处理。当您创建基于对话框的对象（例如对话框、窗体、属性表或属性页）时，CDialog::DoDataExchange() 事件会为您创建并准备就绪。要声明要与控件关联的变量，除非您有充分理由手动操作，否则请使用 MSVC 6 中的 ClassWizard 或 MSVC 7 中的“添加成员变量向导”来添加变量。执行此操作时，向导将为您处理所有映射。

![](img/8d750926e7c1e0d6ded8725292a4384d_416_0.png)

使用向导添加变量并完成变量映射后，如果在头文件中更改了变量名，则必须手动在 DoDataExchange() 事件中更改其名称。

### 实践学习：检查控件变量

- 1. 打开 Quadrilateral.cpp 文件并检查 DoDataExchange 事件：

```
void CQuadrilateral::DoDataExchange(CDataExchange* pDX)
{
    CPropertyPage::DoDataExchange(pDX);
    DDX_Control(pDX, IDC_EDT_SIDE, m_SquareSide);
    DDX_Control(pDX, IDC_EDT_SPRM, m_SquarePerimeter);
    DDX_Control(pDX, IDC_EDT_SRAEA, m_SquareArea);
    DDX_Control(pDX, IDC_EDT_RILENGTH, m_RectLength);
    DDX_Control(pDX, IDC_EDT_RIHEIGHT, m_RectHeight);
    DDX_Control(pDX, IDC_EDT_RPRM, m_RectPerimeter);
    DDX_Control(pDX, IDC_EDT_RAREA, m_RectArea);
}
```

- 2. 全部保存

### 14.1.4 控件的值变量

您可以为控件声明的另一种变量是值变量。并非所有控件都提供值变量。值变量必须能够处理其所引用控件中存储的值的类型。例如，由于基于文本的控件用于处理文本，您可以为其声明基于文本的数据类型。这通常是一个 CString 变量。示例如下：

```
class CExchangeDlg : public CDialog
{
    ...
public:
    CStatic stcAdvanced;
    CString strFullName;
};
```

另一方面，正如我们将学到的，某些控件一次处理可以为 true 或 false 的值，例如复选框，您可以为这些控件声明布尔变量。其他一些控件用于保存数值变量，例如自然数或浮点数。您可以为这些控件声明基于整数或基于浮点数的值变量。其他一些控件不打算保存显式或可识别的数据类型，例如选项卡控件。对于这些控件，没有可用的值变量。对于这些控件，您只能声明控件变量。

声明值变量后，与控件变量一样，必须将其“映射”到预定控件。为此，必须调用适当的框架函数。这些函数根据变量所持有的数据类型进行分类。例如，如果控件保存文本，并且您为其声明了 CString 值变量，则可以调用 DDX_Text() 函数将其映射。DDX_Text() 函数有多种版本，如下所示：

```
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, BYTE& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, short& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, int& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, UINT& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, long& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, DWORD& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, CString& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, float& value );
```





void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, double& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, COleCurrency& value );
void AFXAPI DDX_Text( CDataExchange* pDX, int nIDC, COleDateTime& value );

第一个参数 pDX 是指向 CDataExchange 的指针。第二个参数 nIDC 是你想要引用的控件的标识符。第三个参数 value 是你之前声明的值变量的名称。

如果控件持有有效值，且你需要，可以同时声明控件变量和值变量。示例如下：

```
class CExchangeDlg : public CDialog
{
    ...
public:
    CStatic stcAdvanced;
    CString valAdvanced;
    CString stFullName;
};
```

映射此类变量时，为控件变量调用 DDX_Control()，为值变量单独调用 DDX_X()。由于控件有多种 DDX_ 函数类型，X 代表所引用控件的类型。

与 DDX_Control() 类似，DDX_X() 函数可为每个你打算映射到控件的变量进行调用，此操作在 CWnd::DoDataExchange() 事件中执行。此 CDataExchange 指针作为第一个参数传递给 DDX_X() 函数。该参数允许对话框更新控件所持有的值。

再次强调，避免手动声明和映射值变量。相反，请使用（MSVC 6）类向导或（MSVC 7）添加成员变量向导，添加你想要与基于对话框的对象上的控件关联的变量。

## 实践学习：添加值变量

- 1. 从“资源视图”选项卡打开 IDD_CIRCULAR 对话框，并根据需要调整控件的位置和尺寸

![](img/8d750926e7c1e0d6ded8725292a4384d_418_0.png)

- 2. 若要声明值变量，在对话框上，右键单击顶部 Radius 右侧的编辑框，然后单击“添加变量...”

- 3. 单击“类别”组合框的箭头并选择“值”。在“变量类型”组合框中，如有需要，选择 CString。在“变量名”编辑框中，键入 m_szCircleRadius

![](img/8d750926e7c1e0d6ded8725292a4384d_419_0.png)

- 4. 单击“完成”

- 5. 同样地，为每个编辑框添加一个 CString 值变量。从上到下，依次将它们命名为 m_szCircleCircumference、m_szCircleCircumference、m_szCircleArea、m_szEllipseRadius、m_szEllipseRadius、m_szEllipseCircumference 和 m_szEllipseArea

- 6. 打开 Circular.h 头文件并检查新的值变量

- 7. 同时打开 Circular.cpp 源文件并检查 DoDataExchange() 事件的内容。

### 14.1.5 控件事件处理程序

如我们在介绍消息时所回顾的，事件是由生成的消息导致的操作。由于控件有多种类型，控件上甚至所考虑的窗口类型也有不同类型的消息可用。在将控件添加到应用程序后，无论是通过可视方式添加还是动态创建，你还将决定如何处理用户可在控件上执行的可能操作。

为消息编写事件有多种方式。如果消息是从类发送的，首先在类视图中选择该类。然后，在“属性”窗口中，根据你想要编写的成员函数类型，单击“事件”、“消息”或“重写”按钮。

用户可在控件上执行的最常见操作之一是单击它。接收单击消息的对象范围从静态控件到命令按钮，我们稍后将看到。要为位于基于对话框的对象上的控件生成代码，请显示其父窗口。然后，右键单击控件，在快捷菜单上单击“添加事件处理程序”。这将显示事件处理程序向导，其中包含你配置事件所需设置或选择的所有信息。在为事件指定必要项目后，单击“添加并编辑”。这将带你进入代码编辑器中的新事件，你可以在其中编写事件的其余代码。如果你使用向导生成事件，必要的参数和部分事件代码将提供给你。如果你决定从头编写事件，则需要特别记住事件的参数，否则代码可能根本无法工作。

## 实践学习：生成事件

- 1. 从“资源视图”选项卡显示 IDD_QUADRILATERAL 对话框。在对话框上，右键单击“边”右侧的编辑框，然后单击“添加事件处理程序...”

![](img/8d750926e7c1e0d6ded8725292a4384d_420_0.png)

- 2. 查看编辑框的消息类型。单击“取消”

- 3. 右键单击顶部“计算”控件，然后单击“添加事件处理程序...”

- 4. 阅读并接受向导中设置的所有内容

- 5. 单击“添加并编辑”

- 6. 同样地，为 IDD_QUADRILATERAL、IDD_CIRCULAR 和 IDD_G3D 对话框的所有“计算”控件生成事件

- 7. 保存全部

## 14.2 控件管理

### 14.2.1 控件的标识符

到目前为止，我们已了解为应用程序可视添加或动态创建控件的各种技术。我们还了解到，每个控件都应有标识符。事实上，如果你想避为控件提供标识符，可能需要使用 Win32 API 的 CreateWindow() 或 CreateWindowEx() 函数来创建控件。我们了解到，标识符可以通过“属性”窗口、使用“资源符号”对话框、使用“字符串表”或在动态创建控件时来创建。我们还了解了如何为 MFC 控件声明或添加控件变量。

假设一个带有标识符的控件已添加到对话框，但出于你认为必要的任何原因，你想更改该标识符。为此，你将调用 CWnd::SetDlgCtrlID() 方法。其语法为：

```
int SetDlgCtrlID(int nID);
```

此方法分配或更改调用它的控件的标识符。假设控件的控件变量名为 m_Edition，你可以按如下方式为其分配新标识符：

```
BOOL CDlgControls::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here

    m_Edition.SetDlgCtrlID(0x1882);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果已创建控件且你需要其标识符，可以通过调用 CWnd::GetDlgCtrlID() 方法来查找。其语法为：

```
int GetDlgCtrlID() const;
```

此方法仅返回调用它的控件的标识符。该值以整数形式返回。你将大多使用此方法来查找控件的标识符是否与用户刚刚访问的标识符匹配。

## 实践学习：使用控件标识符

- 1. 启动一个名为 Identification 的新 MFC 应用程序，并将其创建为基于对话框且不带关于框
- 2. 删除 TODO 行、确定按钮和取消按钮
- 3. 从控件工具箱添加四个自定义控件，并在对话框上水平绘制它们，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_421_0.png)

- 4. 将顶部三个自定义控件的类名设置为 ScrollBar
- 5. 将底部自定义控件的类名设置为 `Static` 并将其 `Caption` 更改为 `Burkina Faso`
- 6. 向顶部控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollRed`（如果你使用的是某些版本的 MSVC 7 且类名未选择为 `CScrollBar`，则可能需要手动输入；如果你使用的是 MSVC 6，则只需将类名选择为 `CScrollBar`）
- 7. 向从上往下数第二个控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollGreen`
- 8. 向从上往下数第三个控件添加一个 `CScrollBar 控件变量` 并将其命名为 `m_ScrollBlue`
- 9. 向底部控件添加一个 `CStatic 控件变量`（如果你使用的是某些版本的 MSVC 7 且类名未选择为 `CStatic`，则可以手动输入；如果你使用的是 MSVC 6，则应选择 `CStatic` 类名）并将其命名为 `m_Country`
- 10. 若要更改顶部三个控件的标识符，请访问对话框的 `OnInitDialog()` 事件，并为每个控件调用 `SetDlgCtrlID()` 方法，分别赋予 `1804`、`6255` 和 `42` 的值

```
BOOL CIdentificationDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);         // Set big icon
    SetIcon(m_hIcon, FALSE);        // Set small icon

    // TODO: Add extra initialization here
    m_ScrollRed.SetDlgCtrlID(1804);
    m_ScrollGreen.SetDlgCtrlID(6255);
    m_ScrollBlue.SetDlgCtrlID(42);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 11. 当用户单击其中一个滚动条时，我们需要知道是哪一个被单击了，并相应地显示一条消息
- 使用“消息”按钮 [图标] 为对话框生成 `WM_HSCROLL` 消息以 `<添加>` 一个 `OnHScroll` 事件。
- 12. 按如下方式实现：

```
void CIdentificationDlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    CFont font;

    // Change the font of the label based on which scroll bar was clicked
    if (pScrollBar->GetDlgCtrlID() == 1804 )
    {
        font.CreatePointFont(260, "Garamond");
        m_Country.SetFont(&font);
    }
    else if (pScrollBar->GetDlgCtrlID() == 6255 )
    {
        font.CreatePointFont(220, "Arial");
        m_Country.SetFont(&font);
    }
```



## 14.2.2 客户区

除了标识符之外，我们了解到，要创建控件，必须为其提供“物理”存在。如果你以可视方式添加控件，它会假定你放置它的位置。如果你以编程方式创建控件，则必须在决定其位置和尺寸之前，先了解父窗口为其子项提供了多少空间。

为了为子控件提供父级支持，父窗口会分配一个名为客户区的矩形空间：

![](img/8d750926e7c1e0d6ded8725292a4384d_424_0.png)

你添加的控件局限于父窗口提供的客户区。在向父窗口以可视方式添加控件后，它会在该区域中假定一个位置并占据一定尺寸。矩形客户区的原点位于父窗口的左上角。水平测量从原点向右进行。垂直测量从原点向下进行：

![](img/8d750926e7c1e0d6ded8725292a4384d_424_1.png)

控件只能添加到客户区中。要了解父窗口为其子项提供了多少空间，即获取客户区的尺寸（和屏幕位置），可以调用 CWnd::GetClientRect() 成员函数。其语法是：

```
void GetClientRect(LPRECT lpRect) const;
```

该成员函数以 RECT 或 CRect 变量作为参数，并将客户矩形区域的位置和尺寸存储在其中。在以下示例中，调用 GetClientRect() 函数以获取基于框架的应用程序的视图客户区尺寸，并使用生成的矩形来绘制该区域：

```
void CView1View::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CRect Recto;
    CBrush SelectedBrush(SelectedColor);
    CPen SelectedBlue(PS_SOLID, 1, SelectedColor);

    GetClientRect(&Recto);
    CBrush *pOldBrush = dc.SelectObject(&SelectedBrush);
    CPen *pOldPen = dc.SelectObject(&SelectedBlue);

    dc.Rectangle(Recto);

    dc.SelectObject(pOldBrush);
    // Do not call CView::OnPaint() for painting messages
}
```

控件已定位在客户区上后，要获取其位置和尺寸，可以调用 CWnd::GetWindowRect() 方法。以下是示例：

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
    CRect Recto;
    char LocDim[80];

    m_Panel.GetWindowRect(&Recto);

    sprintf(LocDim, " - Panel Information \\nLeft: %d,"
                    "\\nTop: %d,\\nWidth: %d,\\nHeight: %d",
                    Recto.left, Recto.top, Recto.Width(), Recto.Height());

    MessageBox(LocDim);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_425_0.png)

### 实践学习：使用客户区

- 1. 打开你之前正在使用的 Geometry 应用程序
- 2. 打开 Quadrilateral.cpp 源文件，并按如下方式更改其 OnPaint() 事件：

```
void CQuadrilateral::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    CRect Recto;
    // Create a light green brush
    CBrush BrushLightGreen(RGB(212, 235, 235));
    // Create a navy pen
    CPen PenNavy(PS_SOLID, 1, RGB(0, 0, 128));
    // Create a green brush
    CBrush BrushGreen(RGB(100, 175, 180));
    // Create a dark green pen
    CPen PenGreen(PS_SOLID, 2, RGB(0, 115, 115));
    // Get the location and dimensions of the client rectangle
    GetClientRect(&Recto);
    // Select the light green brush
    CBrush *pOldBrush = dc.SelectObject(&BrushLightGreen);
    // Select the navy pen
    CPen *pOldPen = dc.SelectObject(&PenNavy);
    // Draw a rectangular shape on the left side of the property page
    dc.Rectangle(0, 0, 162, Recto.Height());
    // Select the green brush
    pOldBrush = dc.SelectObject(&BrushGreen);
    // Select the dark green pen
    pOldPen = dc.SelectObject(&PenGreen);
    // Draw the square
    dc.Rectangle(40, 40, 120, 100);
    // Draw the rectangle
    dc.Rectangle(20, 170, 140, 240);
    // Set the back mode to transparent for the text
    dc.SetBkMode(TRANSPARENT);
    // Display initiative labels
    dc.TextOut(60, 105, "Square");
    dc.TextOut(45, 250, "Rectangle");
    // Restore the old GDI tools
    dc.SelectObject(pOldPen);
    dc.SelectObject(pOldBrush);
    if (IsIconic())
    {
    SendMessage(WM_ICONERASEBKGND,
    reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);
    }
    /* Center icon in client rectangle
    int cxIcon = GetSystemMetrics(SM_CXICON);
    int cyIcon = GetSystemMetrics(SM_CYICON);
    CRect rect;
    GetClientRect(&rect);
    int x = (rect.Width() - cxIcon + 1) / 2;
    int y = (rect.Height() - cyIcon + 1) / 2;
```

```
// Draw the icon
dc.DrawIcon(x, y, m_hIcon);
}
else
{
    CPropertyPage::OnPaint();
}
```

- 3. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_427_0.png)

- 4. 关闭应用程序并返回到 MSVC

## 14.2.3 屏幕和客户区坐标

在调用 **GetClientRect()** 或 **GetWindowRect()** 方法来获取控件或其他对象的位置和尺寸时，了解生成矩形的原点非常重要。默认情况下，控件调用的 **GetWindowRect()** 方法返回的矩形，其原点位于显示器的左上角，而不是父窗口的左上角。请考虑以下事件。它获取控件的位置和尺寸，并将其存储在 **CRect** 变量中。然后它绘制一个矩形（本应绘制控件），该矩形位于控件上，且尺寸与控件相等：

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
    CRect Recto;

    m_Panel.GetWindowRect(&Recto);

    CClientDC dc(this);
    CBrush BlueBrush(RGB(0, 128, 192));

    CBrush *pOldBrush = dc.SelectObject(&BlueBrush);
    dc.Rectangle(Recto);
}
```

```
dc.SelectObject(pOldBrush);
}
```

执行程序并将对话框移动到屏幕中间某处，然后单击按钮，结果如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_428_0.png)

将对话框移动到屏幕左上角附近，然后再次单击按钮，结果如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_428_1.png)

这表明，尽管控件是对话框的子项，但 GetWindowRect() 方法返回的矩形是基于屏幕的，而不是基于父窗口的客户区坐标。这不是异常。这样做是有意为之，以便你可以指定要考虑的原点。

如前几课所示，屏幕的原点位于显示器的左上角。这被称为，或者说位置使用的是，屏幕坐标。客户区的原点位于其左上角。这被称为，或者说位置使用的是，客户区坐标。例如，上述 GetWindowRect() 方法使用的原点基于屏幕。如果你希望对 GetClientRect() 或 GetWindowRect() 方法的调用所返回的矩形基于调用它的控件的客户区（即客户区坐标），则可以将原点从屏幕转移到客户区。这可以通过调用 CWnd::ClientToScreen() 方法方便地完成。它的重载如下：

```
void ClientToScreen(LPPOINT lpPoint) const;
void ClientToScreen(LPRECT lpRect) const;
```

如果你请求的位置是一个点，请将其 POINT 或 CPoint 变量传递给 ClientToScreen() 方法。如果你请求的值是一个矩形，请将其 RECT 或 CRect 变量传递给该方法。以下是示例：

```
void CTabDlg::OnBtnInfo()
{
    // TODO: Add your control notification handler code here
}
```





```
CRect Rect;
m_Panel.GetWindowRect(&Rect);
CClientDC dc(this);
CBrush BlueBrush(RGB(0, 128, 192));
CBrush *pOldBrush = dc.SelectObject(&BlueBrush);
ScreenToClient(Rect);
dc.Rectangle(Rect);
dc.SelectObject(pOldBrush);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_429_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_429_1.png)

这次，即使对话框移动，GetWindowRect() 方法也返回相同的矩形。

如果位置和/或尺寸以客户端坐标给出，要将其转换为屏幕坐标，请调用 ScreenToClient() 方法。它的重载形式如下：

```
void ScreenToClient(LPPOINT lpPoint) const;
void ScreenToClient(LPRECT lprcPoint) const;
```

此方法的逻辑与 ClientToScreen() 方法相反。

## 实践学习：使用客户端和屏幕坐标

- 1. 几何应用程序应仍然保持打开。从资源视图选项卡打开 IDD_CIRCULAR 对话框
- 2. 在控件工具箱中，单击图片控件并在对话框左侧绘制一个矩形形状

![](img/8d750926e7c1e0d6ded8725292a4384d_430_0.png)

- 3. 将新控件的 ID 更改为 **IDC_SHP_CIRCULAR** 并为其添加名为 **m_ShapeCircular** 的控件变量

- 4. 访问 CCircular 类的 OnPaint 事件并按如下实现：

```
void CCircular::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    // TODO: Add your message handler code here
    // Do not call CPropertyPage::OnPaint() for painting messages

    // The location and dimension variable for the control
    CRect ShapeRect;
    // Create a cream color brush
    CBrush BrushCream(RGB(255, 230, 205));
    // Create Brush brown brush
    CBrush BrushOrange(RGB(255, 128, 64));
    // Create a brown pen
    CPen PenBrown(PS_SOLID, 2, RGB(128, 0, 0));

    // Get the location and dimension of the control
    m_ShapeCircular.GetWindowRect(&ShapeRect);

    // Convert the location and dimensions to client coordinates
    ScreenToClient(&ShapeRect);

    // Select the cream brush to use
    CBrush *pOldBrush = dc.SelectObject(&BrushCream);
    // Paint the control's background to light blue
    dc.Rectangle(ShapeRect);

    // Select the brown pen to paint
    CPen *pOldPen = dc.SelectObject(&PenBrown);
    // Select an orange brush
    pOldBrush = dc.SelectObject(&BrushOrange);

    // Draw the circle
    dc.Ellipse(40, 30, 120, 110);
    // Draw the ellipse
    dc.Ellipse(20, 170, 140, 240);

    // Set the back mode to transparent for the text
    dc.SetBkMode(TRANSPARENT);
    // Display indicative labels
    dc.TextOut(60, 115, "Circle");
    dc.TextOut(55, 250, "Ellipse");

    // Dismisses the GDI objects and restore the originals
    dc.SelectObject(pOldBrush);
    dc.SelectObject(pOldPen);
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_431_0.png)

- 6. 关闭它并返回到 MSVC

## 14.2.4 窗口：其位置和尺寸

我们已回顾在设计时或运行时指定控件位置和尺寸的各种方法。一旦窗口或控件在屏幕或其受限的客户端区域中定位，它将保留这些属性，除非另有规定。在处理主窗口（如应用程序框架、对话框、属性表或向导）时，用户可以根据需要且如果可能的话在屏幕上移动它。这通常通过拖动标题栏来完成。

当用户抓住窗口的标题栏并开始拖动以移动它时，窗口会发送 WM_MOVING 消息，如第 4 课中所示。WM_MOVING 事件触发 OnMoving() 事件。此事件通常保持原样，因为它允许用户尽可能正常地使用应用程序。OnMoving() 事件的语法如下：

```
afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
```

OnMoving() 事件在窗口移动期间触发。nSide 参数指定正在移动的窗口边。在窗口移动期间，此事件将其位置和尺寸作为 lpRect 成员变量的值返回。

如果你创建某种类型的窗口且不希望用户移动它，可以为 WM_MOVING 消息编写代码。在以下示例中，用户无法移动窗口，因为任何移动尝试都会恢复其位置和尺寸（如果你想在 MSVC 6 中为对话框编写 OnMoving 事件，可能需要手动声明和定义该事件，如下所示）：

```
class CTabDlg : public CDialog
{
// Construction
public:
    CTabDlg(CWnd* pParent = NULL); // standard constructor

...

// Implementation
protected:
    // Generated message map functions
    //{{AFX_MSG(CTabDlg)
    virtual BOOL OnInitDialog();
    afx_msg void OnMoving(UINT nSide, LPRECT lpRect);
    //}}AFX_MSG
    DECLARE_MESSAGE_MAP()
};

...

BEGIN_MESSAGE_MAP(CTabDlg, CDialog)
    //{{AFX_MSG_MAP(CTabDlg)
    ON_WM_MOVING()
    //}}AFX_MSG_MAP
END_MESSAGE_MAP()

...

void CTabDlg::OnMoving(UINT nSide, LPRECT lpRect)
{
    CRect CurRect;

    // Find out the location and the dimensions of the window
    GetWindowRect(&CurRect);

    // You ain't moving nothin'
    lpRect->left = CurRect.left;
    lpRect->top = CurRect.top;
    lpRect->right = CurRect.right;
    lpRect->bottom = CurRect.bottom;
}
```

要以编程方式移动窗口，请调用 CWnd::SetWindowPos() 方法。其语法如下：

```
BOOL SetWindowPos(const CWnd* pWndInsertAfter,
                    int x, int y, int cx, int cy, UINT nFlags);
```

pWndInsertAfter 参数用于指定将在 Z 顺序中位于调用此方法的窗口之上的窗口。如果你有其他窗口的类名或 CWnd 名称，请将其作为 pWndInsertAfter 参数传递。否则，此参数可以具有以下值之一：

| Value | Description |
| :--- | :--- |
| wndBottom | 此窗口将位于所有其他窗口之下，除非它已经位于底部。如果此窗口是最顶层窗口，则不再是。 |
| wndTop | 此窗口将位于所有其他窗口之上，除非它已经位于顶部 |
| wndTopMost | 此窗口将定位于所有其他窗口之上，仿佛它是使用 WS_EX_TOPMOST 扩展样式创建的。换句话说，即使其父窗口被置于其他窗口之下，此特定窗口仍保持在顶部。 |
| wndNoTopMost | 如果此窗口不是最顶层窗口，它将定位于所有其他窗口之上，但最顶层窗口除外。如果此窗口在调用此方法时是最顶层窗口，则不再是最顶层窗口。如果屏幕上有另一个最顶层窗口，则该窗口成为最顶层窗口，而此窗口将定位于其之下。 |

如果你不试图在 Z 顺序中重新定位窗口，请将此参数传递为 NULL 或为 nFlags 参数包含 SWP_NOZORDER 值。

nFlags 参数用于定义如何处理位置参数（x 和 y）和尺寸（cx 和 cy）。这些其他参数的作用如下：

| Argument | Description | 如果 nFlags 具有以下值，则忽略该参数 |
| :--- | :--- | :--- |
| x | 这指定父窗口左边框到此窗口左边框的新距离。这取决于窗口类型和父窗口类型。 | SWP_NOMOVE |
| y | 这指定窗口父窗口顶边框到此窗口顶边框的新距离。这取决于窗口类型和父窗口类型。 | SWP_NOMOVE |
| cx | 这是此窗口的新宽度 | SWP_NOSIZE |
| cy | 该参数是此窗口的新高度 | SWP_NOSIZE |

此外，nFlags 参数可以具有以下值之一，或将上述 nFlags 值之一与以下值组合：

| Value | Description |
| :--- | :--- |
| SWP_DRAWFRAME | 在窗口周围绘制边框 |
| SWP_FRAMECHANGED | 此值向窗口发送 WM_NCCALCSIZE 消息 |
| SWP_HIDEWINDOW | 隐藏此窗口 |
| SWP_NOACTIVATE | 如果 pWndInsertAfter 值指定窗口应重新定位并激活（在窗口要置于另一窗口之上时会这样做），此 |



| | value 允许执行 pWndInsertAfter，但窗口不会被激活 |
|---|---|
| SWP_NOCOPYBITS | 通常，在重新定位窗口后，其控件会恢复到相应的相对位置和尺寸。如果要忽略此验证，请传递此值 |
| SWP_NOOWNERZORDER | 如果传递此值，此方法将不会在 z 坐标中重新定位窗口 |
| SWP_NOREPOSITION | 与 SWP_NOOWNERZORDER 相同 |
| SWP_NOREDRAW | 设置此值时，窗口的客户区不会被重绘 |
| SWP_NOSENDCHANGING | 设置此值时，窗口无法接收 WM_WINDOWPOSCHANGING 消息 |
| SWP_SHOWWINDOW | 显示窗口 |

在以下示例中，名为 m_Panel 的窗口被重新定位和调整大小：

```cpp
void CTestDialog::OnBtnMovePane()
{
    // TODO: Add your control notification handler code here
    m_Panel.SetWindowPos(NULL, 40, 72, 100, 86, SWP_NOZORDER);
}
```

## 14.2.5 窗口的句柄或指针

一旦控件已创建，其标识符已设置，其位置和尺寸已指定，您和您的用户就可以使用它。一方面，用户可以输入值、选择文本、滚动、控制或单击某物。作为程序员，您的工作之一是预测用户可能想要在您的控件上执行的尽可能多的操作，并采取适当措施。我们已经了解到，在代码中引用控件的一种好方法是首先为其提供标识符。您可以采取的另一先决条件是为控件声明并关联控件和/或值变量。有时您可能没有为控件声明控件变量，但有时您需要引用它。一种方法是使用控件的标识符并将其强制转换为相应的类。这可以通过调用 **CWnd::GetDlgItem()** 方法来完成。它有以下两个版本：

```cpp
CWnd* GetDlgItem(int nID) const;
void CWnd::GetDlgItem(int nID, HWND* phWnd) const;
```

通过将 nID 参数作为控件的标识符提供给此方法，您可以获取其类的指针。为此，您可以声明控件类的指针，然后调用 **GetDlgItem()** 方法。因为 GetDlgItem() 返回一个 CWnd 指针，利用继承特性，将此返回值强制转换为控件的类。

## 实践学习：访问窗口的句柄

- 1. Geometry 应用程序应仍然处于打开状态。打开 CGGeom3D 类的 OnClickedBtnUcalc() 事件
- 2. 要获取对话框中编辑框的句柄，请按以下方式实现该事件：

```cpp
void CGGeom3D::OnBnClickedBtnUcalc()
{
    // TODO: Add your control notification handler code here
    // Related Calculations of the cube
}
```

```cpp
CEdit *editCubeSide, *editCubeArea, *editCubeVolume;

editCubeSide = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_UIDSIDE));
editCubeArea = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_UIAREA));
editCubeVolume = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_UIVOL));
}
```

- 3. 按以下方式更改 OnBnClickedBtnCalc 事件的内容：

```cpp
void CGGeom3D::OnBnClickedBtnCalc()
{
    // TODO: Add your control notification handler code here

    // Related Calculations of the box
    CEdit *editBoxLength, *editBoxWidth, *editBoxHeight,
    *editBoxArea, *editBoxVolume;

    editBoxLength = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BLENGTH));
    editBoxWidth = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BHEIGHT));
    editBoxHeight = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BWIDTH));
    editBoxArea = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BAREA));
    editBoxVolume = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BVOL));
}
```

- 4. 全部保存

## 14.2.6 控件的文本

对于程序员来说，控件标识符可能是窗口最重要的属性之一。对于用户来说，情况并非如此。对于基于文本的控件，就用户而言，最重要的部分可能是其文本。例如，如果用户正在填写求职申请表，则字段中输入的文本才是关键。许多控件使用文本。事实上，大多数窗口（如框架或基于对话框的对象）上最明显的项目之一就是它们显示的文本。此文本允许用户识别屏幕上的窗口或对象。

某些控件只允许显示用户可以/必须阅读的文本以使用应用程序。其他一些控件允许用户更改其文本。无论此类文本用于何种目的，您都应对控件显示或接收的文本进行严格控制。

在开始审查控件时，我们看到一些使用文本的控件允许您在设计时更改 Caption 属性。另一方面，在与应用程序交互时，根据各种情况，在某个时刻您可能想要更改窗口或控件正在显示或保持的文本；也就是说，如果控件旨在显示文本。更改窗口或控件的文本可以通过调用 **CWnd::SetWindowText()** 方法来完成。其语法是：

```cpp
void SetWindowText(LPCTSTR lpszString);
```

lpszString 参数是一个以空字符结尾的字符串，包含您要显示的值。可以使用任何可用的有效以空字符结尾的字符串操作对其进行配置。以下示例在显示窗口时更改对话框的标题。文本作为以空字符结尾的字符串传递给该方法：

```cpp
BOOL CDismissDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    SetWindowText("Windows Fundamentals");

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

您可以使用的另一种技术是首先声明一个以空字符结尾的字符串变量，为其赋值，然后将其作为 `lpszString` 参数传递给 `SetWindowText()` 函数。

如果在 MFC 应用程序中使用资源，还可以在字符串表中创建一个全局值，用作窗口名称：

![](img/8d750926e7c1e0d6ded8725292a4384d_436_0.png)

您可以调用此类标识符的字符串，将其存储在 `CString` 变量中，然后将其传递给 `CWnd::SetWindowText()` 方法。以下是一个示例：

```cpp
CMainFrame::CMainFrame()
{
    // Declare a window class variable
    WNDCLASS WndCls;
    const char *StrWndName = "Application Name";

    ...

    const char *StrClass = AfxRegisterWndClass(WndCls.style, WndCls.hCursor,
                                               WndCls.hbrBackground, WndCls.hIcon);

    Create(StrClass, StrWndName);

    CString Str;
    Str.LoadString(IDS_CURAPPNAME);
    SetWindowText(Str);
}
```

要更改窗口名称，而不是调用 `SetWindowText()`，您可以调用 `CWnd::SendMessage()` 方法。由于您要更改文本，消息参数必须是 `WM_SETTEXT`。`wParam` 参数未使用。`lParam` 参数包含将作为窗口名称新值的字符串。必须将字符串强制转换为 `LPARAM`。以下示例允许用户单击菜单项以更改框架窗口的标题：

```cpp
void CMainFrame::OnEditChangeTitle()
{
    // TODO: Add your command handler code here

    char NewTitle[] = "Introduction to Windows Programming";

    SendMessage(WM_SETTEXT, NULL, reinterpret_cast<LPARAM>(NewTitle));
}
```

要检索窗口的名称（请始终记住，窗口的名称不是类的名称）或控件中存储的文本，可以调用 CWnd::GetWindowText() 函数。其语法是：

```cpp
int GetWindowText(LPTSTR lpszStringBuf, int nMaxCount) const;
```

lpszStringBuf 是将存储窗口名称的以空字符结尾的字符串。nMaxCount 是 lpszStringBuf 的最小字符数。如果指定的字符数多于名称本身的字符数，编译器会将此数字减少到字符串的实际长度。因此，提供一个较大的数字是安全的。

## 实践学习：更改控件的文本

- 1. Geometry 应用程序应仍然处于打开状态。要执行窗口文本操作，请按以下方式更改 Quadrilateral.cpp 源文件：

```cpp
// Quadrilateral.cpp : implementation file
//

...

// CQuadrilateral message handlers

BOOL CQuadrilateral::OnInitDialog()
{
    CPropertyPage::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);  // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    m_SquareSide.SetWindowText("0.00");
    m_SquarePerimeter.SetWindowText("0.00");
    m_SquareArea.SetWindowText("0.00");
    m_RectLength.SetWindowText("0.00");
    m_RectHeight.SetWindowText("0.00");
    m_RectPerimeter.SetWindowText("0.00");
    m_RectArea.SetWindowText("0.00");

    return TRUE;  // return TRUE unless you set the focus to a control
}

...

void CQuadrilateral::OnBnClickedBtnScalc()
{
```

- 3. 按以下方式更改 OnBnClickedBtnCalc 事件的内容：

```cpp
void CGGeom3D::OnBnClickedBtnCalc()
{
    // TODO: Add your control notification handler code here

    // Related Calculations of the box
    CEdit *editBoxLength, *editBoxWidth, *editBoxHeight,
    *editBoxArea, *editBoxVolume;

    editBoxLength = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BLENGTH));
    editBoxWidth = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BHEIGHT));
    editBoxHeight = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BWIDTH));
    editBoxArea = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BAREA));
    editBoxVolume = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BVOL));
}
```

- 4. 全部保存





```cpp
// TODO: Add your control notification handler code here
double SquareSide, SquarePerimeter, SquareArea;
char StrSquareSide[10], StrSquarePerimeter[10], StrSquareArea[10];

m_SquareSide.GetWindowText(StrSquareSide, 10);
SquareSide = atof(StrSquareSide);
SquarePerimeter = SquareSide * 4;
SquareArea = SquareSide * SquareSide;

sprintf(StrSquarePerimeter, "%.3f", SquarePerimeter);
sprintf(StrSquareArea, "%.3f", SquareArea);

m_SquarePerimeter.SetWindowText(StrSquarePerimeter);
m_SquareArea.SetWindowText(StrSquareArea);
}
```

```cpp
void CQuadrilateral::OnBnClickedBtnCalc()
{
    // TODO: Add your control notification handler code here

    double RectLength, RectHeight, RectPerimeter, RectArea;
    char StrRectLength[10], StrRectHeight[10],
         StrRectPerimeter[10], StrRectArea[10];

    m_RectLength.GetWindowText(StrRectLength, 10);
    RectLength = atof(StrRectLength);

    m_RectHeight.GetWindowText(StrRectHeight, 10);
    RectHeight = atof(StrRectHeight);

    RectPerimeter = 2 * (RectLength + RectHeight);
    RectArea = RectLength * RectHeight;

    sprintf(StrRectPerimeter, "%.3f", RectPerimeter);
    sprintf(StrRectArea, "%.3f", RectArea);

    m_RectPerimeter.SetWindowText(StrRectPerimeter);
    m_RectArea.SetWindowText(StrRectArea);
}
```

- 2. 按如下方式完成 Geome3D.cpp 源文件的控件事件：

```cpp
// Geome3D.cpp : implementation file
//

...

// CGeome3D message handlers
void CGeome3D::OnBnClickedBtnUcalc()
{
    // TODO: Add your control notification handler code here

    // Related Calculations of the cube
    double CubeSide, CubeArea, CubeVolume;
    CEdit *editCubeSide, *editCubeArea, *editCubeVolume;
    char StrCubeSide[10], StrCubeArea[10], StrCubeVolume[10];

    editCubeSide = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDIT_USIDE));
    editCubeArea = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDIT_UAREA));
    editCubeVolume = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDIT_UVOL));

    editCubeSide->GetWindowText(StrCubeSide, 10);
    CubeSide = atof(StrCubeSide);
    CubeArea = CubeSide * 6;
    CubeVolume = CubeSide * CubeSide * CubeSide;
    sprintf(StrCubeArea, "%.3f", CubeArea);
    sprintf(StrCubeVolume, "%.3f", CubeVolume);
    editCubeArea->SetWindowText(StrCubeArea);
    editCubeVolume->SetWindowText(StrCubeVolume);
}
```

```cpp
void CGeome3D::OnBnClickedBtnBcalc()
{
    // TODO: Add your control notification handler code here

    // Related Calculations of the box
    // double BoxLength, BoxWidth, BoxHeight, BoxArea, BoxVolume;

    CEdit *editBoxLength, *editBoxWidth, *editBoxHeight,
          *editBoxArea, *editBoxVolume;

    char StrLength[10], StrWidth[10], StrHeight[10],
         StrArea[10], StrVolume[10];

    editBoxLength = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BLENGTH));
    editBoxWidth = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BHEIGHT));
    editBoxHeight = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BWIDTH));
    editBoxArea = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BAREA));
    editBoxVolume = reinterpret_cast<CEdit *>(GetDlgItem(IDC_EDT_BVOL));

    editBoxLength->GetWindowText(StrLength, 10);
    editBoxWidth->GetWindowText(StrWidth, 10);
    editBoxHeight->GetWindowText(StrHeight, 10);

    BoxLength = atof(StrLength);
    BoxWidth = atof(StrWidth);
    BoxHeight = atof(StrHeight);

    BoxArea = 2 * ((BoxLength + BoxWidth) +
                   (BoxLength + BoxHeight) +
                   (BoxWidth + BoxHeight));
    BoxVolume = BoxWidth * BoxWidth * BoxHeight;

    sprintf(StrArea, "%.3f", BoxArea);
    sprintf(StrVolume, "%.3f", BoxVolume);
    editBoxArea->SetWindowText(StrArea);
    editBoxVolume->SetWindowText(StrVolume);
}
```

- 3. 运行应用程序。在点击相应按钮之前，通过在“边长”、“长度”和“高度”编辑框中提供数值来测试四边形属性页中的控件。

![](img/8d750926e7c1e0d6ded8725292a4384d_440_0.png)

- 4. 同时测试 3D 属性页的计算。

- 5. 使用完毕后，关闭应用程序并返回 MSVC。

## 14.2.7 控件值更新

您应用程序中使用的控件旨在作为一个整体协同工作，相互交换数据并与承载它们的窗口交换数据。为了使各种操作正常工作，承载控件的基于对话框的对象需要能够更新它们的值。如果您使用控件变量，由于这些控件基于 CWnd，它们可以执行自己的验证。

如果您使用值控件，并且用户必须能够更改对话框控件所持有的值，您可以决定父窗口应如何以及何时更新这些值。可以通过调用 CWnd::UpdateData() 方法来完成。其语法是：

```cpp
BOOL UpdateData(BOOL bSaveAndValidate = TRUE);
```

bSaveAndValidate 参数指定父窗口（通常是基于对话框的对象）是否必须在调用此方法时更新变量的值。此成员变量与拥有控件的对话框的 CDialog::DoDataExchange() 事件协同工作。如果不带参数或使用 TRUE 默认值调用，则表示对话框已准备好与 DoDataExchange() 中映射的变量进行通信。在此类调用后，您可以让用户在控件上执行必要操作。当此方法的 bSaveAndValidate 参数为 FALSE 值时，表示对话框可以接管操作且控件已停止更新其信息。您可以在用户更改控件上的值后单击“提交”或“确定”等按钮时处理此情况。通常，使用 FALSE 参数调用表示对话框正在初始化或重新初始化，这发生在其 OnInitDialog() 事件触发时。

### 实践学习：更新控件数据

- 1. 要查看数据更新示例，请按如下方式实现 Circular.cpp 源文件的事件：

```cpp
// Circular.cpp : implementation file
//

#include "stdafx.h"
#include "Geometry1.h"
#include "Circular.h"

const double PIValue = 3.14159;
// Ccircular dialog

IMPLEMENT_DYNAMIC(CCircular, CPropertyPage)
CCircular::CCircular()
    : CPropertyPage(CCircular::IDD)
    , m_szCircleRadius(_T("0.00"))
    , m_szCircleCircumference(_T("0.00"))
    , m_szCircleArea(_T("0.00"))
    , m_szEllipseRadius1(_T("0.00"))
    , m_szEllipseRadius2(_T("0.00"))
    , m_szEllipseCircumference(_T("0.00"))
    , m_szEllipseArea(_T("0.00"))
{
}

CCircular::~CCircular()
{
}

void CCircular::DoDataExchange(CDataExchange* pDX)
{
    CPropertyPage::DoDataExchange(pDX);
    DDX_Text(pDX, IDC_EDT_CRADIUS, m_szCircleRadius);
    DDX_Text(pDX, IDC_EDT_CCIRC, m_szCircleCircumference);
    DDX_Text(pDX, IDC_EDT_CAREA, m_szCircleArea);
    DDX_Text(pDX, IDC_EDT_VRADIUS, m_szEllipseRadius1);
    DDX_Text(pDX, IDC_EDT_HRADIUS, m_szEllipseRadius2);
    DDX_Text(pDX, IDC_EDT_ECIRCUMFERENCE, m_szEllipseCircumference);
    DDX_Text(pDX, IDC_EDT_EAREA, m_szEllipseArea);
}

BEGIN_MESSAGE_MAP(CCircular, CPropertyPage)
    ON_BN_CLICKED(IDC_BTN_CCALC, OnBnClickedBtnCcalc)
    ON_BN_CLICKED(IDC_BTN_ECALC, OnBnClickedBtnEcalc)
END_MESSAGE_MAP()


// CCircular message handlers

void CCircular::OnBnClickedBtnCcalc()
{
    // TODO: Add your control notification handler code here
    UpdateData();

    double Radius, Circumference, Area;

    Radius = atof(m_szCircleRadius);
    Circumference = Radius * 2 * PIValue;
    Area = Radius * Radius * PIValue;
    m_szCircleCircumference.Format("%.3f", Circumference);
    m_szCircleArea.Format("%.3f", Area);
    UpdateData(FALSE);
}

void CCircular::OnBnClickedBtnEcalc()
{
    // TODO: Add your control notification handler code here
    UpdateData();
    double radius, Radius, Circumference, Area;
    radius = atof(m_szEllipseRadius1);
    Radius = atof(m_szEllipseRadius2);
    Circumference = (radius + Radius) * PIValue;
    Area = radius * Radius * PIValue;
    m_szEllipseCircumference.Format("%.3f", Circumference);
    m_szEllipseArea.Format("%.3f", Area);
    UpdateData(FALSE);
}
```

- 2. 通过更改圆形属性页的值来测试应用程序。

- 3. 使用完毕后，关闭应用程序并返回 MSVC。

## 14.2.8 窗口焦点

如果控件准备好接收用户输入，则称该控件具有焦点。例如，如果文本控件（如编辑框）具有焦点且用户按下字符键，则相应字符将显示在控件中。

控件显示不同的焦点方式。例如，当编辑框具有焦点时，插入符会在其中闪烁：

![](img/8d750926e7c1e0d6ded8725292a4384d_442_0.png)

当按钮具有焦点时，它会在其标题周围显示虚线矩形：

![](img/8d750926e7c1e0d6ded8725292a4384d_442_1.png)

控件接收焦点的两种主要方式：基于用户操作或您的显式请求。要将焦点给予控件，用户通常按 Tab 键，这允许在控件之间导航。要以编程方式将焦点给予控件，请调用 CWnd::SetFocus() 方法。

```cpp
CWnd* SetFocus();
```





此方法将焦点分配给调用它的控件。在以下示例中，当用户单击按钮时，标识为 IDC_EDIT1 的编辑框将获得焦点：

```
void CFormView1View::OnButton2()
{
    // TODO: Add your control notification handler code here
    CButton *btnFirst;

    btnFirst = (CButton *)GetDlgItem(IDC_EDIT1);
    btnFirst->SetFocus();
}
```

一旦控件接收到焦点，它将发送一条 **WM_SETFOCUS** 消息，从而触发 **OnSetFocus()** 事件。**CWnd::OnSetFocus()** 事件的语法是：

```
afx_msg void OnSetFocus(CWnd* pOldWnd);
```

您可以使用此事件在控件接收到焦点时或刚接收到焦点前采取操作。在以下示例中，当编辑框接收到焦点时，将显示一个消息框：

```
void CFormView1View::OnSetFocusEdit3()
{
    // TODO: Add your control notification handler code here
    MessageBox("The Result edit box should not receive focus!!!");
}
```

随时要了解哪个控件拥有焦点，请调用 **CWnd::GetFocus()** 方法。其语法是：

```
static CWnd* GetFocus();
```

此方法返回调用时拥有焦点的控件的句柄。当用户与您的应用程序交互时，焦点会不断变化。出于此原因，您应避免从各种事件或成员函数中使用此方法的返回值。换句话说，请勿全局声明 CWnd 变量或指针，在事件 Event1 中查找哪个控件拥有焦点，然后在另一个事件 Event2 中使用返回值，因为当您到达 Event2 时，Event1 中拥有焦点的控件可能已失去焦点。事实上，持有该控件的对话框或主应用程序可能已失去焦点。因此，请仅在本地使用 **GetFocus()** 方法。

### 14.2.9 窗口的可见性

创建窗口或控件后，为了让用户能够使用它，必须将其设置为可见。正如我们将在其他课程中学到的，关于可见性，窗口分为两类：用户可以看到并与之交互的窗口，以及仅在后台工作且无法显示给用户的不可见控件。

在控件设计和回顾其样式时，我们了解到，可以通过将窗口的 **Visible** 属性设置为 True 或添加 **WS_VISIBLE** 样式来使其显示给用户。

如果未将 **Visible** 属性设置为 True 或未添加 **WS_VISIBLE** 样式，则控件将被隐藏（但可能仍可用）。因此，如果窗口随时处于隐藏状态，您可以通过调用 **CWnd::ShowWindow()** 方法将其显示。其语法是：

```
BOOL ShowWindow(int nCmdShow);
```

此方法用于显示或隐藏 **CWnd** 的任何子窗口。其参数 *nCmdShow* 指定对象的显示或隐藏操作。其可能值如下：

| 值 | 说明 |
| :--- | :--- |
| SW_SHOW | 显示窗口并使其可见 |
| SW_SHOWNORMAL | 以常规大小显示窗口。在大多数情况下，操作系统会跟踪 Internet Explorer 或“我的电脑”等窗口上次显示时的位置和大小。此值允许 OS 将其还原 |
| SW_SHOWMINIMIZED | 以最小化状态打开窗口，并将其表示为任务栏上的按钮 |
| SW_SHOWMAXIMIZED | 以最大化状态打开窗口 |
| SW_SHOWMINNOACTIVE | 打开窗口但仅显示其图标。不使其激活 |
| SW_SHOWNA | 与上述相同 |
| SW_SHOWNOACTIVATE | 检索窗口的先前大小和位置并相应显示 |
| SW_HIDE | 用于隐藏窗口 |
| SW_MINIMIZE | 缩小窗口并将其减为任务栏上的按钮 |
| SW_RESTORE | 如果窗口已最小化或最大化，则将其还原到先前的位置和大小 |

要使用其中一个常量，请将其传递给 **ShowWindow()** 方法。例如，要最小化可最小化的窗口，请使用如下代码：

```
ShowWindow(SW_SHOWMINIMIZED);
```

请记住，此方法用于通过传递适当的常量来隐藏或显示控件，**SW_HIDE** 用于隐藏，**SW_SHOW** 用于显示。以下示例显示在创建时遗漏了 **WS_VISIBLE** 属性的控件：

```
void CSecondDlg::OnFirstControl()
{
    // TODO: Add your control notification handler code here
    CWnd *First = new CWnd;
    CString StrClsName = AfxRegisterWndClass(CS_VREDRAW | CS_HREDRAW,
                                            LoadCursor(NULL, IDC_CROSS),
                                            (HBRUSH)GetStockObject(BLACK_BRUSH),
                                            LoadIcon(NULL, IDI_WARNING));

    First->Create(StrClsName, NULL, WS_CHILD);
    First->ShowWindow(SW_SHOW);
}
```

当使用 **SW_SHOW** 值调用 **ShowWindow()** 方法时，如果控件处于隐藏状态，则将变为可见；如果控件已可见，则不会发生任何变化。同样，当使用 SW_HIDE 参数调用此方法时，控件将被隐藏，无论它是否已处于隐藏状态。

如果要在调用 ShowWindow() 方法之前检查控件的可见性，可以调用 CWnd::IsWindowVisible() 方法。其语法是：

```
BOOL IsWindowVisible() const;
```

如果调用该方法的控件已可见，则此方法返回 TRUE。如果控件隐藏，则该方法返回 FALSE。

### 14.2.10 窗口的可用性

我们了解到，创建控件后，用户可以与其值进行交互，即控件可用。这是因为控件的 Disable 属性通常设置为 False 或未选中。如果用户可以看到控件但无法更改其值，则该控件称为禁用。

出于任何原因，如果控件被禁用，要启用它，可以调用 CWnd::EnableWindow() 方法。事实上，EnableWindow() 方法既可用于启用窗口，也可用于禁用窗口。其语法是：

```
BOOL EnableWindow(BOOL bEnable = TRUE);
```

以下示例禁用名为 Memo 的控件：

```
void CSecondDlg::OnDisableMemo()
{
    // TODO: Add your control notification handler code here
    // Memo->EnableWindow(FALSE);
}
```

调用 EnableWindow() 方法时，如果传递 FALSE 值，则控件将被禁用，无论它是否已处于禁用状态。如果传递 TRUE 常量，则即使它已启用，也会被启用。有时，您可能希望先检查控件是否已启用或禁用。可以通过调用 CWnd::IsWindowEnabled() 来实现。其语法是：

```
BOOL IsWindowEnabled() const;
```

此方法检查调用它的控件。如果控件已启用，则成员函数返回 TRUE。如果控件被禁用，则此方法返回 FALSE。以下是示例：

```
void CSecondDlg::OnDisableMemo()
{
    // TODO: Add your control notification handler code here
    if ( Memo->IsWindowEnabled() == TRUE )
        Memo->EnableWindow(FALSE);
    else if ( Memo->IsWindowEnabled() )
        Memo->EnableWindow();
}
```

以下是上述代码的简化版本：

```
void CSecondDlg::OnDisableMemo()
{
 // TODO: Add your control notification handler code here
 Memo->EnableWindow((Memo->IsWindowEnabled()));
}
```

## 14.3 访问控件的实例和句柄

### 14.3.1 应用程序的实例

使用 WinMain() 函数创建 Win32 应用程序，或使用 CWinApp 类创建 MFC 应用程序时，应用程序启动时会创建一个实例，通常是 WinMain() 函数的 hInstance 参数。同样，使用基于 CWinApp 的类创建 MFC 应用程序时，应用程序启动时也会创建一个实例。有时，您需要引用应用程序的实例。我们已经提到，可以通过调用 CWinApp::m_hInstance 成员变量来实现。或者，对于 MFC 应用程序，可以调用 AfxGetInstanceHandle() 全局函数来获取应用程序实例的句柄。访问方式如下：

```
BOOL CDialog1Dlg::OnInitDialog()
{
 CDialog::OnInitDialog();
 // Set the icon for this dialog. The framework does this automatically
 // when the application's main window is not a dialog
 SetIcon(m_hIcon, TRUE); // Set big icon
 SetIcon(m_hIcon, FALSE); // Set small icon
 // TODO: Add extra initialization here
 HINSTANCE InstanceOfThisApp = AfxGetInstanceHandle();
 return TRUE; // return TRUE unless you set the focus to a control
}
```

### 14.3.2 窗口句柄

在 Win32 应用程序中，我们了解到，创建父窗口时，如果要引用该父控件，应使用 CreateWindow() 或 CreateWindowEx() 函数返回的值（即 HWND 值）。如果创建 MFC 应用程序，通常会调用正在创建的窗口的 Create() 方法。作为 MFC 应用程序所有窗口类的父类，CWnd 提供了一个名为 m_hWnd 的成员变量。其定义如下：

```
HWND m_hWnd;
```

此公共变量被所有基于 CWnd 的类继承，其中包括所有 MFC 窗口对象。因此，m_hWnd 使您可以访问所创建窗口的句柄。例如，CDialog 类基于 CWnd，是 Windows 控件最常用的宿主，可以将其 m_hWnd 变量作为控件的父级。以下是示例：



```cpp
BOOL CClientAreaDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here

	CWnd* stcLogo = new CWnd;
	stcLogo->CreateEx(WS_EX_DLGMODALFRAME, "STATIC", NULL,
		WS_CHILD | WS_VISIBLE | WS_BORDER,
		240, 90, 40, 40, m_hWnd, 0x888);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

同样，要获取应用程序中任何控件的句柄，请访问其 m_hWnd 成员变量。

如果你使用 Win32 API 的 CreateWindow() 或 CreateWindowEx() 函数创建了窗口，或者出于任何原因应用程序中存在 HWND 对象，则可以使用 CWnd::FromHandle() 方法将此类窗口转换为 CWnd 指针。其语法是：

```
static CWnd* PASCAL FromHandle(HWND hWnd);
```

下面是一个示例：

```cpp
BOOL CDialog1Dlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// Set the icon for this dialog. The framework does this automatically
	// when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	HWND ThisWnd;

	ThisWnd = CreateWindow("EDIT", NULL,
		WS_CHILD | WS_VISIBLE | WS_BORDER,
		20, 100, 140, 200, m_hWnd, NULL, AfxGetInstanceHandle(), NULL);

	CWnd* NewWnd;

	NewWnd = CWnd::FromHandle(ThisWnd);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

## 14.4 访问控件

### 14.4.1 检索控件信息

要获取控件的信息，可以调用 **GetWindowLong()** 函数。其语法是：

```
LONG GetWindowLong(HWND hWnd, int nIndex );
```

该函数执行后，将返回一个 **LONG** 值。如果你希望获取指针且正在 64 位环境下工作，请改用 **GetWindowLongPtr()** 函数。其语法是：

```
LONG_PTR GetWindowLongPtr(HWND hWnd, int nIndex);
```

第一个参数 _hWnd_ 是你要查询信息的控件的句柄。_nIndex_ 参数指定你要查找的信息类型。其可能值如下：

| nIndex 值 | | 说明 |
|---|---|---|
| GetWindowLong() | GetWindowLongPtr() | |
| GWL_EXSTYLE | | 用于获取控件使用的扩展样式的信息 |
| GWL_STYLE | | 用于获取控件使用的样式的信息 |
| GWL_WNDPROC | GWLP_WNDPROC | 请记住，窗口过程是一个函数指针。如果此类过程用于处理 _hWnd_ 控件的消息，请使用此常量获取该过程的地址 |
| GWL_HINSTANCE | GWLP_HINSTANCE | 提供对当前应用程序句柄的访问 |
| GWL_HWNDPARENT | GWLP_HWNDPARENT | 此常量可用于获取父窗口的句柄。例如，可以使用它获取托管 _hWnd_ 控件的对话框的句柄。 |
| GWL_ID | GWLP_ID | 提供 _hWnd_ 控件的 ID |
| GWL_USERDATA | GWLP_USERDATA | 提供当前应用程序使用的 32 位值 |

如果 _hWnd_ 参数表示对话框，_nIndex_ 可以使用以下值：

| nIndex 值 | | 说明 |
|---|---|---|
| GetWindowLong | GetWindowLongPtr | |
| DWL_DLGPROC | DWLP_DLGPROC | 提供对话框过程的地址或指针 |
| DWL_MSGRESULT | DWLP_MSGRESULT | 提供对话框过程的返回值 |
| DWL_USER | DWLP_USER | 提供有关应用程序的其他信息 |

调用此函数并指定所需的信息类型后，它将返回一个（常量）值，你可以按需使用。以下是获取应用程序实例句柄的两种方法。第二个示例使用 **GetWindowLong()** 函数：

```cpp
BOOL CDialog1Dlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// Set the icon for this dialog.  The framework does this automatically
	//  when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE);            // Set big icon
	SetIcon(m_hIcon, FALSE);        // Set small icon

	// TODO: Add extra initialization here
	HINSTANCE Instance1 = AfxGetInstanceHandle();
	LONG Instance2 = GetWindowLong(m_hWnd, GWL_HINSTANCE);

	m_Instance1.Format("%d", Instance1);
	m_Instance2.Format("%d", Instance2);
	UpdateData(FALSE);

	return TRUE;  // return TRUE unless you set the focus to a control
}
```

### 14.4.2 更改控件信息

我们已经看到，在创建控件时定义属性、样式和其他特性是多么容易。当用户使用你的应用程序与计算机交互时，你可能需要更改窗口的某些属性。要更改窗口某个方面的值，可以调用 SetWindowLong() 函数。其语法是：

```
LONG SetWindowLong(HWND hWnd, int nIndex, LONG dwNewLong);
```

如果你希望使用指针而不是值，可以使用 SetWindowLongPtr() 函数。其语法是：

```
LONG_PTR SetWindowLongPtr(HWND hWnd, int nIndex, LONG_PTR dwNewLong);
```

hWnd 参数是你要更改其信息的窗口的句柄。nIndex 的值指定你要更改的信息类型。它可以具有以下值：

| nIndex 值 | | 说明 |
|---|---|---|
| GetWindowLong | GetWindowLongPtr | |
| GWL_EXSTYLE | | 允许更改窗口或控件的扩展样式 |
| GWL_STYLE | | 允许更改窗口或控件的样式 |
| GWL_WNDPROC | GWLP_WNDPROC | 允许更改控件的过程 |
| GWL_HINSTANCE | GWLP_HINSTANCE | 更改控件的应用程序实例 |
| GWL_ID | GWLP_ID | 允许更改控件的 ID 值 |
| GWL_USERDATA | GWLP_USERDATA | 提供对与窗口关联的 32 位值的访问，允许对其进行更改 |

如果 hWnd 参数表示对话框，nIndex 参数还可以具有以下值：

| nIndex 值 | | 说明 |
|---|---|---|
| GetWindowLong | GetWindowLongPtr | |
| DWL_DLGPROC | DWLP_DLGPROC | 允许更改对话框的过程 |
| DWL_MSGRESULT | DWLP_MSGRESULT | 允许更改过程的返回值 |
| DWL_USER | DWLP_USER | 允许更改其他信息 |

## 第 15 章：基本控件

- 静态控件
- 动画控件
- 组框
- 命令按钮
- 属性表和向导按钮
- 位图按钮

### 15.1 静态控件

#### 15.1.1 简介

静态控件是一个在无需用户直接干预的情况下向用户显示信息的对象。静态控件可用于显示文本、几何图形或图标、位图或动画等图片。通常，用户无法更改静态控件的值。例如，如果静态控件显示文本，用户无法直接更改它。同样，如果静态控件用于显示图片，用户无法固有地更改该图片。

Visual C++（连同 MFC）提供多种类型的静态控件：图片控件、静态文本控件和组框控件。在当前上下文的严格意义上，要向应用程序添加静态控件，请从“控件”工具栏单击“图片”按钮，然后单击父窗口。要以编程方式创建静态控件，请使用 new 运算符声明一个指向 CStatic 的指针。然后调用其 Create() 方法对其进行初始化。

#### 15.1.2 静态控件属性

要创建静态控件，MFC 库提供了 CStatic 类。与其他控件一样，有多种方法可以创建此控件。在设计期间，你可以将图片控件添加到窗体或对话框中：

![](img/8d750926e7c1e0d6ded8725292a4384d_453_0.png)

图片控件是 MFC 库中最经典的静态控件。要利用静态控件，可以操纵其某些特性。这些特性称为其样式。适用于静态控件的样式有：



彩色边框：
您可以使用黑色、灰色或白色来绘制控件的边框。
设计时，将 Type 指定为 Frame，并使用 Color 组合框相应地设置颜色。这些特性分别设置为 SS_BLACKFRAME、SS_GRAYFRAME 和 SS_WHITEFRAME。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_2.png)

控件将填充为黑色、灰色或白色。这些特性分别基于 SS_BLACKRECT、SS_GRAYRECT 和 SS_WHITERECT 值。设计时，将 Type 组合框设置为 Rectangle，并在 Color 组合框中选择其中一种颜色。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_3.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_4.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_5.png)

静态控件也可用于显示位图。为此，在设计时，将 Type 设置为 Bitmap，并在 Image 组合框中选择一个位图。这些属性通过 SS_ICON 或 SS_BITMAP 控制。

![](img/8d750926e7c1e0d6ded8725292a4384d_454_6.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_454_7.png)

如果要操作静态控件的属性，应将其标识符从 IDC_STATIC 更改为更有意义的名称。

### 实践学习：使用静态控件

- 1. 打开 Geometry 应用程序。如果您没有它，请打开随本书附带的 Geometry3 应用程序
- 2. 在主菜单上，单击 Insert -> Resource 或 Project -> Add Resource...
- 7. 在 Add Resource 对话框中，单击 Import 按钮。
- 8. 找到存放本书练习的文件夹，并在 Look in 组合框中显示其 Pictures 文件夹
- 9. 单击 Geome3D，然后单击 Open
- 10. 在 Resource View 中，使用 Properties 窗口，将位图的 ID 更改为 IDB_GEOME3D
- 11. 显示 IDD_G3D 对话框
- 在 Controls 工具栏上，单击 Picture 按钮，然后单击对话框左上角区域
- 12. 在 Properties 窗口中，将 Type 更改为 Bitmap
- 13. 单击 Image 组合框的箭头并选择 IDB_GEOME3D
- 14. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_455_0.png)

- 15. 关闭对话框并返回到 MSVC

### 15.1.3 图片控件

如果需要为应用程序显示图片，Visual C++ 提供了一个专门用于此目的的控件。为此，您可以使用可从 Insert ActiveX Control 获得的 Microsoft Picture Clip Control。将其添加到应用程序后，使用其 Picture 属性页来指定要显示的图片。

### 实践学习：显示图片

> 注意
> 由于 MSVC 7 处理位图的方式，以下项目在 MSVC 7 中可能无法按预期工作

- 1. 创建一个名为 PictClip 的新基于对话框的应用程序，并将对话框标题设置为 Picture Clip Display
- 2. 删除 TODO 行、OK 按钮和 Cancel 按钮
- 3. 在对话框的任意位置右键单击，然后单击 Insert ActiveX Control...
- 4. 在 Insert ActiveX Control 对话框中，向下滚动并单击 Microsoft Picture Clip Control。(版本 6)：

![](img/8d750926e7c1e0d6ded8725292a4384d_456_0.png)

- 5. 单击 OK
- 6. 如果您使用的是 MSVC 6，请显示 Properties 窗口并单击 Picture 属性页。单击 Browse... 按钮。如果您使用的是 MSVC 7，在 Properties 窗口中，单击 Picture 字段。然后单击省略号按钮 [...]
- 7. 找到包含本书练习的文件夹，并在 Look In 组合框中显示其 Pictures 文件夹
- 8. 单击 GoodDay，然后单击 Open
- 9. 根据需要调整对话框大小并测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_457_0.png)

- 10. 关闭对话框并返回到 MSVC

## 15.2 动画控件

### 15.2.1 概述

动画是一系列组合在一起的图片，用于生成视频片段。它可以用于向用户显示正在进行的任务的进展。这使得此类任务不那么枯燥。例如，复制一张 CD 通常是一个耗时数分钟的长过程。为了让用户知道何时正在执行此类任务，您可以显示一个动画。

Microsoft Windows 提供了一些可用于应用程序的小型动画。这些动画（如同 Visual Studio 或 Visual C++ 的许多其他资源一样）默认未安装。在设置过程中，如有需要，可以安装它们。如果您忘记安装它们且需要它们，请再次运行 Setup 并选择 Add/Remove 按钮。然后单击 Options 检查列表框中的复选框。如果您只想要视频或某些资源，请单击 Graphics 项，然后单击 Change Options，并选择所需的项目。随后，您可以单击 Continue 来安装视频。

如果您需要除提供的动画之外的其他动画，可能需要自行创建。Visual C++ 不是用于创建动画的地方。您可能需要图形软件来完成此操作。

要使用常规动画，视频必须是标准的 Microsoft Windows 音频/视频格式：Audio Video Interleaved 或 AVI。因此，它必须是带有 .avi 扩展名的文件。如果文件同时包含音频和视频，则只会考虑视频部分。

### 实践学习：动画简介

- 1. 创建一个名为 Video1 的新基于对话框的项目
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 &Close

### 15.2.2 动画控件和属性

动画首先源自由外部应用程序创建的 avi 文件。因此，您的应用程序中必须已有要播放的视频。要为应用程序提供动画，在设计时，从 Controls 工具箱中单击 Animate 按钮 [H]，然后单击主机上的所需区域。

要在对话框或窗体上表示动画帧，控件会绘制一个矩形。通常，动画将在该区域内播放。创建动画的人在制作视频时可能没有使用相同的矩形尺寸。因此，当要求播放时，动画的左上角将设置为与您的矩形左上角对应。如果您希望动画在分配的矩形中居中，请将控件的 Center 属性设置为 True。这等同于添加 ACS_CENTER 样式。在此情况下，视频的中心将与矩形的中心匹配，尽管动画可能仍不完全匹配矩形的尺寸。

播放视频时，您可以选择显示视频的原始背景颜色或透视效果。创建视频时，其作者可以使用透明度来允许查看主机的颜色。在此情况下，要在视频播放时显示主机的颜色，请将 Transparent 属性设置为 True。如果您以编程方式创建控件，请添加 ACS_TRANSPARENT 样式。

如果您希望视频在其主机（对话框或窗体）出现后立即开始显示，请将其 Auto Play 属性设置为 True。如果您正在动态创建控件并希望其视频在父级出现时立即播放，请添加 ACS_AUTOPLAY 样式。

### 实践学习：制作视频动画

- 1. 从 Controls 工具箱中单击 Animation 按钮 [H]，并在对话框左上角区域到右中部之间绘制一个矩形

![](img/8d750926e7c1e0d6ded8725292a4384d_458_0.png)

- 2. 使用 Properties 窗口，将 Border 值设置为 False 或取消选中它
- 3. 将 Auto Play、Center 和 Transparent 值设置为 True 或选中它们

- 4. 为 Animator 控件添加一个 (Control) 变量并将其命名为 m_Animator

### 15.2.3 动画方法

Animator 控件基于 CAnimatorCtrl 类。因此，如果您想以编程方式创建动画，必须首先声明 CAnimatorCtrl 类型的变量或指向它的指针。您可以在视图或对话框类中执行此操作。声明变量或指针后，要初始化对象，请调用其 Create() 方法。示例如下：

```
class CControlsDlg : public CDialog
{
// Construction
public:
CControlsDlg(CWnd* pParent = NULL); // standard constructor
~CControlsDlg();
...
private:
CAnimatorCtrl *Player;
};
CControlsDlg::CControlsDlg(CWnd* pParent /*=NULL*/)
: CDialog(CControlsDlg::IDD, pParent)
{
//{{AFX_DATA_INIT(CControlsDlg)
// NOTE: the ClassWizard will add member initialization here
//}}AFX_DATA_INIT
Player = new CAnimatorCtrl;
}
CControlsDlg::~CControlsDlg()
{
delete Player;
}
...
BOOL CControlsDlg::OnInitDialog()
{
CDialog::OnInitDialog();
// TODO: Add extra initialization here
RECT Recto = { 5, 5, 360, 360 };
Player->Create(WS_CHILD | WS_VISIBLE |
ACS_TRANSPARENT | ACS_AUTOPLAY,
Recto, this, 0x1884);
return TRUE; // return TRUE unless you set the focus to a control
// EXCEPTION: OCX Property Pages should return FALSE
}
```

创建控件后，必须提供一个要播放的视频。这是通过使用 CAnimatorCtrl::Open() 方法打开视频文件来完成的。它有两个重载版本，如下所示：



BOOL Open(LPCTSTR lpszFileName);
BOOL Open(UINT nID);

第一个版本期望视频文件的路径。或者，你可以先将文件作为资源添加到项目中，并使用其标识符作为第二个版本的参数。示例如下：

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	// TODO: Add extra initialization here
	RECT rect = { 5, 5, 360, 360 };
	Player->Create(WS_CHILD | WS_VISIBLE | ACS_TRANSPARENT,
		Rect, this, 0x1884);
	Player->Open("res\\clock.AVI");
	return TRUE; // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

如前所述，动画由多张图片组成。每张图片称为一帧。构成动画的帧数会影响其时长。用作动画播放的视频是将这些图片合并在一起的文件。获得视频后，你可以在动画中播放它。如果你希望动画在其父窗口出现时立即开始播放，可以使用 ACS_AUTOPLAY 样式创建它。否则，若要播放动画，可以调用 CAnimateCtrl::Play() 方法。其语法是：

```
BOOL Play(UINT nFrom, UINT nTo, UINT nRep);
```

- nFrom 参数指定要播放的第一帧的索引号。帧存储为从零开始的数组。第一帧是 0，第二帧是 1，依此类推。
- nTo 参数是要从帧列表中播放的最后一帧。如果要播放视频直到结束，请将此参数的值设为 -1。
- nRep 是视频在停止前应播放的次数。如果要让视频一直播放直到你明确决定停止，请将此参数传递为 -1。

假设你有一个长视频或由多张特殊图片组成的视频，如果只想显示视频中的某一特定帧，可以调用 CAnimateCtrl::Seek() 方法，其语法是：

```
BOOL Seek(UINT nTo);
```

此方法可让动画直接跳转到 nTo 帧号。

随时可以通过调用 CAnimateCtrl::Stop() 方法停止视频播放。其语法是：

```
BOOL Stop();
```

此成员函数仅停止动画。

如果在设计时将 Animator 控件添加到对话框、窗体或其他父窗口中，当父窗口超出作用域时，它会随带 Animator 控件一起销毁。

如果动态创建了控件，应确保在父窗口销毁时控件也被销毁。这通常通过 delete 运算符（如上所示）来处理。此外，对于 Animator 控件，使用完毕后，为释放其占用的内存空间，应调用 **CAnimateCtrl::Close()** 方法。其语法是：

```
BOOL Close();
```

## 实践学习：播放视频文件

- 1. 在对话框类的 OnInitDialog() 事件中，使用以下代码行加载视频：
  
  ```
  BOOL CAnimation1Dlg::OnInitDialog()
  {
      CDialog::OnInitDialog();
  
      SetIcon(m_hIcon, TRUE);        // Set big icon
      SetIcon(m_hIcon, FALSE);       // Set small icon
  
      // TODO: Add extra initialization here
  
      m_Animator.Open("C:\\Program Files\\Microsoft Visual Studio\\Common\\Graphics\\Videos\\File1.AVI");
  
      return TRUE;  // return TRUE unless you set the focus to a control
  }
  ```

- 2. 当用户关闭对话框时，为关闭和销毁动画，向对话框添加 WM_CLOSE 消息并按如下方式实现：
  
  ```
  void CAnimation1Dlg::OnClose()
  {
      // TODO: Add your message handler code here and/or call default
      m_Animator.Stop();
      m_Animator.Close();
  
      CDialog::OnClose();
  }
  ```

- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_461_0.png)

- 4. 返回 MSVC

- 5. 为使用户能够暂停视频播放，向对话框添加 WM_RBUTTONDOWN 消息并按如下方式实现：
  
  ```
  void CAnimation1Dlg::OnRButtonDown(UINT nFlags, CPoint point)
  {
      // TODO: Add your message handler code here and/or call default
      m_Animator.Stop();
  }

  CDialog::OnRButtonDown(nFlags, point);
  ```

- 6. 为允许用户恢复播放视频，添加 WM_LBUTTONDBLCLK 消息并按如下方式实现：

```
void CAnimation1Dlg::OnLButtonDblClk(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    m_Animator.Play(0, -1, -1);

    CDialog::OnLButtonDblClk(nFlags, point);
}
```

- 7. 测试应用程序并返回 MSVC

### 15.3 组框

### 15.3.1 简介

组框是一种静态控件，用于设置可见或编程方式的控件组。组框主要在其位置绘制一个矩形框。这会产生一组将被视为整体的控件的印象。然后，组可用于显示一个限制框，该框涵盖对话框或窗体上的某些控件，但如我们在学习单选按钮时将看到的，组框可用于创建一组控件，这些控件应或必须被视为一个实体。

### 15.3.2 组框属性和数据交换

要创建组框，请从“控件”工具箱中单击“组框”按钮，然后单击窗体或对话框上的所需区域。要以编程方式创建组框，请声明一个指向 CWnd 的指针，使用 new 运算符对其进行初始化，并调用 Create() 方法。将类名指定为 STATIC。在大多数情况下，你可以使用组控件而无需在代码中引用它。如果你已将控件可视化地添加到应用程序中，并计划在代码中引用它，则应将其标识符更改为 IDC_STATIC 以外的内容。

如前所述，组框最常见的角色之一是创建由矩形框在视觉上划分的控件组。为指示组代表的内容，组框配备了 Caption 属性，你需为其提供一个字符串。默认情况下，组框标题的文本左对齐。或者，你可以通过在“属性”窗口的“水平对齐”组合框中选择所需值，将其定位为居中或右对齐：

| 默认水平对齐方式：左 | 水平对齐方式：居中 | 水平对齐方式：右 |
|---|---|---|

![](img/8d750926e7c1e0d6ded8725292a4384d_463_0.png)

要以编程方式更改控件的标题，请调用 CWnd::SetWindowText() 方法。

组框的所有其他属性均与 STATIC 控件相同。

### 15.4 命令按钮

### 15.4.1 概述

按钮是一种用于启动操作的 Windows 控件。从用户角度来看，单击按钮时很有用，此时用户将鼠标定位在按钮上并按下鼠标的一个按钮。

> 注意
> MFC 库将各种控件归类为按钮。本节包括命令按钮、单选按钮和复选框。

按钮有多种类型。最常见且使用最广泛的是用户易于识别的矩形对象。在某些编程环境中，这种经典类型称为命令按钮。还有其他控件可充当单击控件，并启动与单击按钮相同的行为。

从程序员角度来看，按钮需要一个宿主，例如对话框。要向对话框添加按钮，请在“工具箱”中单击它，然后单击对话框上的所需位置。

默认情况下，在可视化创建对话框时，Microsoft Visual C++ 会添加两个按钮：确定和取消。如果不需要这些按钮，请单击其中一个并按 Delete 键。

### 15.4.2 命令按钮属性和方法

Windows 应用程序中最常用的按钮是一种矩形控件，显示一个单词或简短句子，指导用户访问、关闭或启动一个操作或一系列操作。在 Visual C++ 应用程序中，此控件使用“控件”工具箱窗口中的 Button 控件实现。因此，要向容器添加按钮，请单击 Button 控件，然后单击宿主（可以是对话框或窗体）。将控件添加到应用程序后，可以使用“属性”窗口设置其属性。

与每个 Windows 控件一样，按钮由其标识符识别。由于按钮是一种控件，按照惯例，其标识符名称以 IDC 开头（C 代表 Control）。

从用户角度来看，按钮重要的只有它显示的消息和执行的操作。按钮上方显示的单词或句子



is its Caption. 默认情况下，向窗体添加按钮后，Caption 属性获得焦点。因此，如果开始输入，标题将被更改。在设计时，可以在“属性”窗口的 Caption 字段中设置所需字符串作为标题。在运行时，要更改按钮的标题，请调用 CWnd::SetWindowText() 方法并将所需字符串作为参数传递。示例如下：

```
BOOL CDialog5Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    m_Submit.SetWindowText("Submit");

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

如果要在不使用关联变量的情况下访问控件的属性，可能需要调用 CWnd::GetDlgItem() 方法。它有以下两个版本：

```
CWnd* GetDlgItem(int nID) const;
void CWnd::GetDlgItem(int nID, HWND* phWnd) const;
```

调用此方法时，第一个版本允许将 CWnd（或派生类）赋值给它。第二个方法返回作为指针传递的窗口句柄。在两种情况下，都必须传递要访问的控件的标识符。使用第一个版本时，如果控件不是 CWnd 对象，必须将其强制转换为其本机类。然后可以操作所选的属性（或属性）。以下示例访问按钮并更改其标题：

```
BOOL CDialog5Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    m_Submit.SetWindowText("Submit");

    CButton *btnWhatElse = reinterpret_cast<CButton*>(GetDlgItem(IDC_BUTTON3));
    btnWhatElse->SetWindowText("What Else?");

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

第二个版本需要指向要访问的子窗口的指针。

最常用的按钮标题是 OK 和 Cancel。

OK 标题用于向用户通知错误、中间情况或对在承载按钮的对话框上执行的操作的确认的对话框。Visual C++ 使添加 OK 按钮变得容易，因为在 Windows 应用程序中，OK 对象具有特殊含义。要使用 OK 按钮，请向窗体添加按钮，并从 ID 组合框中选择 IDOK 标识符。使此常量特别之处在于 MFC 库认识到，当用户单击它时，如果对话框是模态的，则用户正在确认情况。如果此对话框是使用 DoModal() 方法从另一个窗口调用的，则可以查明用户是否单击了 OK，然后可以采取进一步操作。因此，当用户单击 OK 时，对话框会调用 OnOK() 方法。其语法如下：

```
virtual void OnOK();
```

虽然它看起来像一个简单的方法（确实如此），但 OnOK() 方法携带常量值 IDOK，可将其用作 DoModal() 方法的返回值。因此，一步之内，可以使用 DoModal() 方法显示模态对话框并查明用户是否单击了 OK。

当对话框配备 OK 按钮时，应允许用户按 Enter 键并执行 OK 单击。这是通过将“默认按钮”属性设置为 True 或选中来实现的。

Cancel 标题适用于其父级（对话框）会向用户提问或请求后续操作的按钮。创建 Cancel 按钮也很容易，只需向对话框添加按钮，并在 ID 组合框中将 IDCANCEL 选为其标识符。将按钮的标识符设置为 IDCANCEL 还允许用户按 Esc 键关闭对话框。

为 OK 和 Cancel 按钮描述的场景之所以成为可能，前提是编译器能够检查或验证对话框上所做的更改。要使此验证成为可能，在你的类中，必须重载 CWnd::DoDataExchange() 方法。其语法如下：

```
virtual void DoDataExchange(CDataExchange* pDX);
```

此方法由应用程序（框架）在内部使用，以查明自对象显示以来对话框上的数据是否已更改。此方法执行两项操作：它确保控件之间的数据交换，并验证这些控件的值。实际上，它并不固有地执行数据验证，这意味着它不会允许或禁止控件上的值。相反，编译器使用它来创建对话框上控件的表、它们的变量和值，允许其他控件引用它以进行数据交换和验证。如果要查明用户在控件中键入或选择的数据，则必须编写必要的代码。

默认情况下，按钮上的标题位于控件的中间和中心。在设计时，可以使用“属性”窗口上的水平和垂直对齐来控制此位置：

| | 其他？ | |
|---|---|---|
| 其他？ | 其他？ | 其他？ |
| 水平对齐：默认<br>垂直对齐：顶部 | 水平对齐：右 | |
| 水平对齐：左<br>垂直对齐：默认 | 水平对齐：默认或居中<br>垂直对齐：默认或居中 | 水平对齐：右<br>垂直对齐：默认 |
| | 水平对齐：默认<br>垂直对齐：底部 | |

创建控件后，为确保其在宿主控件出现时正确显示，请将其 Visible 属性设置为 True 或选中（默认值）。否则，如果要将其隐藏（例如，等待用户的中间操作），可以将其 Visible 属性设置为 False 或未选中。例如，要显示控件（无论其是否隐藏），请调用 CWnd::ShowWindow() 方法并将 SW_SHOW 作为参数传递：

```
BOOL CDialog5Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);        // Set big icon
    SetIcon(m_hIcon, FALSE);       // Set small icon

    // TODO: Add extra initialization here
    m_Submit.ShowWindow(SW_SHOW);
    return TRUE;  // return TRUE unless you set the focus to a control
}
```

同样，要隐藏控件，请调用它并将 SW_HIDE 常量作为参数传递。

为了让用户能够使用控件（例如单击按钮），控件必须允许这样做。Windows 对象的此特性由 CWnd::EnableWindow() 方法控制。其语法如下：

```
BOOL EnableWindow(BOOL bEnable = TRUE);
```

此方法用于启用或禁用控件。参数 bEnable 的默认值设置为 TRUE，这将显示控件。要禁用控件，请将参数设置为 FALSE。示例如下：

```
void CDialog5Dlg::OnLetItBe()
{
    // TODO: Add your control notification handler code here
    m_Submit.EnableWindow(FALSE);
}
```

### 15.4.3 按钮消息

用户在按钮上执行的最常见操作是单击它。当用户这样做时，按钮会发送 BN_CLICKED 消息。在某些罕见情况下，你也可以要求用户双击按钮。总体而言，当用户单击按钮时，你将处理大部分消息处理。还有其他消息可以通过按钮来处理。

要关闭对话框，可以使用 Win32 API 的 PostQuitMessage() 函数。其语法如下：

```
VOID PostQuitMessage(int nExitCode);
```

此函数接受一个整数参数。该参数可以设置为几乎任何整数值，尽管它应该是 WM_QUIT。示例如下：

```
void CDialog5Dlg::OnBtnClose()
{
    // TODO: Add your control notification handler code here
    PostQuitMessage(125);
}
```

虽然 MFC 为各种控件提供了足够的关联消息，但在某些情况下，你可能需要使用不一定与控件关联的消息。在这种情况下，可以调用 CWnd::SendMessage() 方法。其语法如下：

```
LRESULT SendMessage(UINT message, WPARAM wParam = 0, LPARAM lParam = 0);
```

此方法的第一个参数可以是 Win32 消息或常量。示例包括 WM_CLOSE 或 WM_ACTIVATE。wParam 和 lParam 参数可以是其他 (Win32) 消息。

WinExec() 函数用于运行应用程序。其语法如下：

```
UINT WinExec(LPCSTR lpCmdLine, UINT uCmdShow);
```

lpCmdLine 参数指定要显示的应用程序的名称或路径。uCmdShow 指定应用程序的显示方式。它使用与 CWnd::ShowWindow() 方法相同的值。

## 实践学习：使用按钮

- 1. 创建名为 AppLauncher 的新基于对话框的应用程序
- 2. 在对话框上，删除 TODO 行、OK 按钮和 Cancel 按钮
- 3. 在“控件”窗口中，单击按钮控件 [icon]，然后在对话框的下半部分单击
- 4. 显示按钮的“属性”窗口，并将其标识符更改为 IDC_BTN_CLOSE
- 5. 右键单击按钮，然后单击“添加变量”
- 6. 将变量名设置为 m_BtnClose，并确保变量类型为 CButton





![](img/8d750926e7c1e0d6ded8725292a4384d_468_0.png)

- 7. 单击“完成”

- 8. 在 OnInitDialog() 事件中，将按钮的标题设置为“Close”，如下所示：

```
BOOL CDialog2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);  // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    m_BtnClose.SetWindowText("Close");

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 9. 测试应用程序

- 10. 要关闭对话框，请单击其系统关闭按钮

- 11. 显示对话框。右键单击按钮，然后单击“添加事件处理程序”

![](img/8d750926e7c1e0d6ded8725292a4384d_469_0.png)

- 12. 在“事件处理程序向导”中，确保消息类型设置为 BN_CLICKED，类列表设置为 CDialog2Dlg。然后单击“添加并编辑”按钮

- 13. 如下实现 OnClick 事件：

```
void CDialog2Dlg::OnBnClickedBtnClose()
{
    // TODO: Add your control notification handler code here
    PostQuitMessage(WM_QUIT);
}
```

- 14. 要以编程方式更改对话框的标题，请访问 OnInitDialog() 事件，并将对话框的标题设置为“Application Launcher”，如下所示：

```
BOOL CDialog2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);         // Set big icon
    SetIcon(m_hIcon, FALSE);        // Set small icon

    // TODO: Add extra initialization here
    m_BtnClose.SetWindowText("Close");
    this->SetWindowText("Application Launcher");

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 15. 在对话框左上角区域添加一个新按钮

- 16. 将其 ID 设置为 IDC_BTN_WORDPAD，标题设置为 WordPad

- 17. 双击 WordPad 按钮，并如下实现其 OnClick 事件：

```
void CDialog2Dlg::OnBnClickedBtnWordpad()
{
    // TODO: Add your control notification handler code here
    WinExec("Write.exe", SW_NORMAL);
}
```

- 18. 测试应用程序。当对话框显示时，单击 WordPad 按钮查看其启动情况

- 19. 关闭对话框并返回到 MSVC

### 15.5 属性表和向导按钮

### 15.5.1 属性表按钮

属性表有两种类型：模式属性表和无模式属性表。无模式属性表不显示按钮。

模式属性表配备有命令按钮，用户在页面上选择项目或更改页面控件的值后，可以通过这些按钮做出决定。默认情况下，创建属性表后，它配备有“确定”、“取消”和“应用”按钮。

从设计上讲，作为属性表实现者的 CPropertySheet 类具有一个名为 m_psh 的成员变量。该成员表示 PROPSHEETHEADER 结构，该结构是属性表的 Win32 实现者。使用 m_psh 成员变量的一种方法是，如果应用程序不需要“应用”按钮，则可以隐藏它。否则，该按钮默认在属性表上可用。

以下是 Microsoft Visual Basic 组件对话框中的示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_470_0.png)

在这种经典设计中，按钮的功能通常是标准化的：

- “确定”按钮允许用户验证对属性页控件所做的任何更改，并关闭对话框。例如，如果用户更改了编辑框中的文本并单击“确定”，则调用该对话框的应用程序将有机会确认更改并相应采取行动，属性表将被关闭

- 如果用户单击“取消”，则对属性页控件所做的更改将被丢弃，不予考虑，属性表将被关闭

- 当属性表出现时，属性页上的“应用”按钮处于禁用状态。如果用户更改了属性页控件上的内容，“应用”按钮将变为可用：

![](img/8d750926e7c1e0d6ded8725292a4384d_471_0.png)

“应用”按钮启用后，用户即可使用它。如果用户单击“应用”按钮，1) 对控件所做的任何更改将发送到调用属性表的对象，2) “应用”按钮再次变为禁用状态，3) 对话框保持打开。

此描述符合 Microsoft Windows 操作系统的标准或建议。实际上，您可以完全自由地处理属性表上的按钮：

- 您可以隐藏它们
- 您可以显示它们
- 您可以完全删除（销毁）任何不需要的按钮
- 您可以根据需要添加任意数量的按钮，只要底部区域允许
- 您可以更改按钮的标题

其中一些问题我们已经知道如何处理。我们已经知道，MFC 应用程序的每个控件都有一个标识符。自动添加到属性表的按钮标识如下：ID_OK 对应“确定”按钮，IDCANCEL 对应“取消”按钮，ID_APPLY_NOW 对应“应用”按钮，IDHELP 对应“帮助”按钮。因此，要操作这些按钮中的任何一个，可以调用 CWnd::GetDlgItem() 方法获取所需按钮的句柄，然后按需对其进行操作。假设您已创建了第 13 章中讨论过的 Geometry 应用程序。以下是示例代码，可用于更改按钮的标题、隐藏另一个按钮，或简单地销毁另一个按钮：

```
BOOL CGeomeSheet::OnInitDialog()
{
 BOOL bResult = CPropertySheet::OnInitDialog();

 // TODO: Add your specialized code here
 // Change the caption of the OK button
 CButton *btnOK;
 btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
 btnOK->SetWindowText("Submit");

 // Hide the Apply button
 CButton *btnApply;
 btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
 btnApply->ShowWindow(FALSE);

 // Destroy the Help button
 CButton *btnHelp;
 btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));
 btnHelp->DestroyWindow();
 return bResult;
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_472_0.png)

要添加按钮，请声明一个指向 **CButton** 的指针，并调用其 **Create()** 方法进行初始化。我们已经看到过各种动态创建控件的示例。如果您决定动态创建按钮，需要处理的问题之一是新按钮的位置和可能的大小，这与编程关系不大，而与几何关系更大。以下是示例：

```
BOOL CGeomeSheet::OnInitDialog()
{
 BOOL bResult = CPropertySheet::OnInitDialog();
// TODO: Add your specialized code here
// A pointer to button we will need
CButton *btnApply;
// We will need to location and dimensions of the Apply button
CRect RectApply;

// Get a handle to the Apply button
btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
// Get the location and the dimensions of the Apply button
btnApply->GetWindowRect(&RectApply);

// Convert the location and dimensions to screen coordinates
ScreenToClient(&RectApply);

CButton *Whatever = new CButton;
Whatever->Create("&Whatever", WS_CHILD | WS_VISIBLE,
CRect(6, RectApply.top, 85,
RectApply.top+RectApply.Height()),
this, 0x188);

return bResult;
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_473_0.png)

您需要处理的另一个问题是动态按钮发送的每条消息。

如上图所示，操作一个按钮不会影响其他按钮。例如，如果您销毁了“取消”按钮，“确定”按钮不会向右移动。您需要根据需要自行重新定位任何按钮。

我们已经提到，按照标准和设计，当属性表出现时，“应用”按钮处于禁用状态。一旦用户使任何控件变为“脏”状态，它就应该变为可用状态，也就是说，一旦某个控件（无论是哪个控件）与对话框出现时的状态不同，“应用”按钮即可用。要启用此控件



## 实践学习：操作属性表按钮

以编程方式，一旦控件变为脏状态，请调用 CPropertyPage::SetModified()。其语法为：

void SetModified(BOOL bChanged = TRUE);

当用户修改后，要验证其值的控件会调用此方法。

当用户单击确定按钮时，将触发 CPropertyPage::OnOK() 事件。按设计，控件上的更改将被确认。控件将接收“干净”状态。属性表将关闭。

当用户单击取消按钮时，将触发 CPropertyPage::OnCancel() 事件。按设计，控件上的更改将被忽略。控件值将保持为属性表显示时的样子，前提是用户在属性表打开后之前未单击应用。属性表将关闭。

当用户单击应用按钮时，将触发 CPropertyPage::OnApply() 事件。控件上所做的更改将被确认。属性表将保持打开。

再次强调，这些行为是标准建议的默认行为，但你可以随意更改，不过应保留这些建议，因为你的用户可能更熟悉它们。

- 1. 打开 Geometry 应用程序。如果你没有它，请找到随本书附带的练习并打开 Geometry4 应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_474_0.png)

- 2. 运行应用程序以查看其界面：

- 3. 关闭它并返回到 MSVC

- 4. 要删除“应用”和“帮助”按钮，请调用它们的 DestroyWindow() 方法。然后将“确定”和“取消”按钮移至右侧其他按钮原先所在的位置。为此，请按如下方式实现 OnInitDialog 事件：

```cpp
BOOL CGeomeSheet::OnInitDialog()
{
 BOOL bResult = CPropertySheet::OnInitDialog();

 // TODO: Add your specialized code here
 // A pointer to each button we will need
 CButton *btnOK, *btnCancel, *btnApply, *btnHelp;
 // We will need to location and dimensions of Apply and Help
 CRect RectApply, RectHelp;

 // Get handles to the OK and Cancel buttons
 btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
 btnCancel = reinterpret_cast<CButton *>(GetDlgItem(IDCANCEL));

 // Get a handle to the Apply button
 btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
 // Get the location and the dimensions of the Apply button
 btnApply->GetWindowRect(&RectApply);

 // Get a handle to the Help button
 btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));
 // Get the location and the dimensions of the Help button
 btnHelp->GetWindowRect(&RectHelp);

 // Dismiss the Apply and the Help buttons
 btnApply->DestroyWindow();
 btnHelp->DestroyWindow();

 // Convert the location and dimensions to screen coordinates
 ScreenToClient(&RectApply);
 ScreenToClient(&RectHelp);

 // Put the OK button where the Apply button was
 btnOK->SetWindowPos(NULL, RectApply.left, RectApply.top, 0, 0,
 SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

 // Put the Cancel button where the Help button was
 btnCancel->SetWindowPos(NULL, RectHelp.left, RectHelp.top, 0, 0,
 SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

 return bResult;
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_476_0.png)

- 6. 关闭应用程序并返回到 MSVC

- 7. 为了启用“应用”按钮，我们需要拥有它。

要重新显示“应用”按钮，请按如下方式更改 CGeomeSheet::OnInitDialog() 事件：

```cpp
BOOL CGeomeSheet::OnInitDialog()
{
    BOOL bResult = CPropertySheet::OnInitDialog();

    // TODO: Add your specialized code here
    // A pointer to each button we will need
    CButton *btnOK, *btnCancel, *btnApply, *btnHelp;

    // We will need to location and dimensions of Apply and Help
    CRect RectCancel, RectApply, RectHelp;

    // Get handles to all buttons
    btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
    btnCancel = reinterpret_cast<CButton *>(GetDlgItem(IDCANCEL));
    btnApply = reinterpret_cast<CButton *>(GetDlgItem(ID_APPLY_NOW));
    btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));

    // Get the location and the dimensions of the buttons
    btnCancel->GetWindowRect(&RectCancel);
    btnApply->GetWindowRect(&RectApply);
    btnHelp->GetWindowRect(&RectHelp);

    // Destroy the Help button
    btnHelp->DestroyWindow();

    // Convert the location and dimensions to screen coordinates
    ScreenToClient(&RectCancel);
    ScreenToClient(&RectApply);
    ScreenToClient(&RectHelp);

    // Put the Apply button where the Help button was
    btnApply->SetWindowPos(NULL, RectHelp.left, RectHelp.top, 0, 0,
        SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

    // Put the Cancel button where the Apply button was
    btnCancel->SetWindowPos(NULL, RectApply.left, RectApply.top, 0, 0,
    SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);
    // Put the OK button where the Cancel button was
    btnOK->SetWindowPos(NULL, RectCancel.left, RectCancel.top, 0, 0,
    SWP_NOSIZE | SWP_NOZORDER | SWP_SHOWWINDOW);

    return bResult;
}
```

- 8. 当属性页上任何控件的值发生更改时，我们将启用“应用”按钮。
显示 IDD_QUADRILATERAL 对话框并双击“边”编辑控件。如果你使用的是 MSVC 6，请接受建议的成员函数名称并单击“确定”。按如下方式实现该事件：

```cpp
void CQuadrilateral::OnEnChangeEditSide()
{
// TODO: Add your control notification handler code here
SetModified();
}
```

- 9. 显示 IDD_G3D 对话框并双击“边”编辑框。如果你使用的是 MSVC 6，请接受建议的成员函数名称并单击“确定”

```cpp
void CGeome3D::OnEnChangeEditUside()
{
// TODO: Add your control notification handler code here
SetModified();
}
```

- 10. 测试应用程序并返回到 MSVC

- 11. 使用 MFC AppWizard (exe)(MSVC 6) 或 MFC Application (MSVC 7) 之一，创建一个名为 **合伙行** 的新应用程序

- 12. 将其创建为 **单文档**，不带打印和打印预览

- 13. 按如下方式更改 IDR_MAINFRAME 的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_477_0.png)

- 14. 访问 CMainFrame::PreCreateWindow() 事件，并要从标题栏中删除“未命名”一词，请键入以下内容：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
if( !CFrameWnd::PreCreateWindow(cs) )
return FALSE;
// TODO: Modify the Window class or styles here by modifying
// the CREATESTRUCT cs
cs.style &= ~FWS_ADDTITLE;
return TRUE;
}
```

- 15. 测试应用程序。然后关闭它并返回到 MSVC

- 16. 打开 IDR_MAINFRAME 菜单，并将“文件”下“新建”菜单项的标题更改为 &New...\tCtrl+N

- 17. 显示“添加资源”对话框并展开“对话框”节点。双击 IDD_PROPPAGE_MEDIUM

- 18. 删除其 TODO 行。将其标题更改为“公司窗体”，ID 更改为 IDD_COMPANY_FORMS

- 19. 为新对话框添加一个新类。将其命名为 CCompanyForms 并将其基于 CPropertyPage

- 20. 添加另一个 IDD_PROPPAGE_MEDIUM 对话框。删除其 TODO 行。将其标题更改为“项目”，ID 更改为 IDD_COMPANY_PROJECTS

- 21. 为新对话框添加一个新类。将其命名为 CCompanyProjects 并将其基于 CPropertyPage

- 22. 添加一个名为 CCompanySheet 且基于 CPropertySheet 的新 MFC 类

![](img/8d750926e7c1e0d6ded8725292a4384d_478_0.png)

- 23. 在属性表类的头文件中，删除接受以空字符结尾的字符串的构造函数，并在以下头文件中添加先前创建的属性页类：

```cpp
#pragma once
#include "CompanyForms.h"
#include "CompanyProjects.h"
// CCompanySheet
class CCompanySheet : public CPropertySheet
{
 DECLARE_DYNAMIC(CCompanySheet)
public:
 CCompanySheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT
iSelectPage = 0);

//CCompanySheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT
 iSelectPage = 0);
 virtual ~CCompanySheet();

 protected:
 DECLARE_MESSAGE_MAP()

 public:
 CCompanyForms Forms;
 CCompanyProjects Projects;
 };
```

- 24. 使用构造函数添加每个页面并删除“应用”按钮：

```cpp
CCompanySheet::CCompanySheet(UINT nIDCaption, CWnd* pParentWnd, UINT
 iSelectPage)
 {
 CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
 {
 m_psh.dwFlags |= PSH_NOAPPLYNOW;
 AddPage(&Forms);
 AddPage(&Projects);
 }
 };
```

- 25. 访问字符串表，并将 AFX_IDS_APP_TITLE 的标题更改为“合伙行 - 就业中介”

- 26. 为与 CMainFrame 类关联的 ID_FILE_NEW 菜单标识符添加一个命令 (MSVC 6) 或事件处理程序 (MSVC 7) 事件，并按如下方式实现：

```cpp
// MainFrm.cpp : implementation of the CMainFrame class
 //

 #include "stdafx.h"
 #include "Associates.h"

 #include "MainFrm.h"
 #include "CompanySheet.h"

 #ifdef _DEBUG
 #define new DEBUG_NEW
 #endif

 ...

 // CMainFrame message handlers

 void CMainFrame::OnFileNew()
 {
 // TODO: Add your command handler code here
 CCompanySheet CompSheet(AFX_IDS_APP_TITLE);

 CompSheet.DoModal();
 }
```

- 27. 测试应用程序





![](img/8d750926e7c1e0d6ded8725292a4384d_480_0.png)

- 28. Close it and return to MSVC

- 29. Add an IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to Personal Information and its ID to IDD_PERS_INFO

- 30. Add A New Class for the new dialog box. Name it CPersonalInfo and base it on CPropertyPage

- 31. Add another IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to Education and Experience and its ID to IDD_EDUC_EXP

- 32. Add A New Class for the new dialog box. Name it CEducExperience and base it on CPropertyPage

- 33. Add another IDD_PROPPAGE_LARGE dialog. Delete its TODO line. Change its Caption to New Employee Survey and its ID to IDD_EMPL_SURVEY

- 34. Add A New Class for the new dialog box. Name it CEmpSurvey and base it on CPropertyPage

- 35. Add an OnInitDialog event for each of the classes we have previously added to the application (MSVC 6: display the ClassWizard, select the class such as CCompanyForms in the Object IDs and, in the Messages list, double-click WM_INITDIALOG. MSVC 7: in the Class View, click the class such as CCompanyForms and, in the Properties window, click the Overrides button then, in the OnInitDialog combo box, select the only item in the list)

- 36. Add A New MFC Class named CEmpAppSheet and based on CPropertySheet

- 37. In the header of the new property sheet class, delete the constructor that takes a null-terminated string as argument and add the previously created property page:

```
#pragma once
#include "EducExperience.h"
#include "PersonalInfo.h"
#include "EmpSurvey.h"

// CEmpAppSheet
class CEmpAppSheet : public CPropertySheet
{
DECLARE_DYNAMIC(CEmpAppSheet)

public:
    CEmpAppSheet(UINT nIDCaption, CWnd* pParentWnd = NULL, UINT
    iSelectPage = 0);
    // CEmpAppSheet(LPCTSTR pszCaption, CWnd* pParentWnd = NULL, UINT
    iSelectPage = 0);
    virtual ~CEmpAppSheet();

protected:
    DECLARE_MESSAGE_MAP()

public:
    CPersonalInfo   PersInfo;
    CEduExperience  EduExp;
    CEmplSurvey     Survey;
};
```

- 38. Use the constructor to add each page:

```
CEmpAppSheet::CEmpAppSheet(UINT nIDCaption, CWnd* pParentWnd, UINT
iSelectPage)
:CPropertySheet(nIDCaption, pParentWnd, iSelectPage)
{
    AddPage(&PersInfo);
    AddPage(&EduExp);
    AddPage(&Survey);
}
```

- 39. To start the wizard when the user clicks OK on the property sheet, we will access the OnOK() event of the CCompanyForms class.
If you are using MSVC 6, display the ClassWizard. In the Class Name combo box and in the Object IDs list, select CCompanyForms. In the Messages list, double-click WM_ONOK
If you are using MSVC 7, in the Class View, click CCompanyForms. In the Properties window, click the Overrides button  In the OnOK combo box, select the only item in the list

- 40. Implement it as follows (in reality, the wizard should be displayed based on an item the user had selected in a property page but we have not covered any of the necessary controls that would be used to apply such a behavior):

```
// CompanyForms.cpp : implementation file
//

#include "stdafx.h"
#include "Associates.h"
#include "CompanyForms.h"
#include "EmplAppSheet.h"

...

void CCompanyForms::OnOK()
{
    // TODO: Add your specialized code here and/or call the base class
    CEmpAppSheet EmplSheet(AFX_IDS_APP_TITLE);

    EmplSheet.SetWizardMode();
    EmplSheet.DoModal();

    CPropertyPage::OnOK();
}
```

- 41. Test the application

#### 15.5.2 向导按钮

Like a property sheet, a wizard can be made of one or more pages (it is possible but not practical to have a wizard with only one page). A wizard you have just created may have the Back, Next, Cancel, and Help buttons:

![](img/8d750926e7c1e0d6ded8725292a4384d_482_0.png)

To exploit it, the user would click a Next or Back buttons. The Next button allows the user to access the page that succeeds the current one. The Back button implements the opposite, allowing the user to access the previous page. If the wizard is equipped with a Cancel button, the user can close and dismiss it at any time. This, by default allows you to ignore anything the user did on the wizard.

As with anything else in the world or programming, you should make your wizard intuitive and friendly. For example, on the first page, since there is no reason for the user to access the previous page, you should disable it. On the other hand, when the user gets to the last page, since there is no succeeding page, there is no need for a Next button. Consequently, you should replace it with a Finish button. Fortunately, the display of these buttons is not the most difficult thing to manage on a wizard.

In order to decide what button(s) should be available when a particular page is accessed, generate its **CPropertyPage::OnSetActive()** event. Its syntax is:

```
virtual BOOL OnSetActive();
```

This event fires when a page of your choice is accessed, allowing you to do what you want on the wizard page. One of the actions you can take when a page displays is to decide what button(s) should be displayed on the wizard. The buttons of a wizard are managed through the **CPropertySheet::SetWizardButtons()** method. Its syntax is:

```
void SetWizardButtons(DWORD dwFlags);
```

The dwFlags argument is a constant or a combination of values that defines the buttons to display. The possible values are PSWIZB_BACK for the Back button, PSWIZB_NEXT for the Next button, PSWIZB_FINISH for the Finish button, and PSWIZB_DISABLEDFINISH to disable Finish button disabled.

On the first page, to display the Next button while disabling the Back button, you can pass only the PSWIZB_NEXT value. On the last page, you should display the Back and the Finish buttons. All pages between the first and the last should display the Back and the Next buttons, unless you have a reason to do otherwise.

To add your own button to the wizard, you can use the same approach we saw earlier. Here is an example:

```
CMyWizardSheet::OnInitDialog()
{
    BOOL bResult = CPropertySheet::OnInitDialog();

    CButton *btnWhatever = new CButton;
    btnWhatever->Create("Whatever", WS_CHILD | WS_VISIBLE,
                        CRect(10, 362, 126, 385), this, 0x122);

    return bResult;
}
```

When the user clicks the Back button, the CPropertyPage::OnWizardBack() event fires, giving you the opportunity to do what you judge necessary. Its syntax is:

```
virtual LRESULT OnWizardBack();
```

You should use this event on a page that has the Back button and if this button is enabled. When the user clicks the Next button, the CPropertyPage::OnWizardNext() event fires, allowing you to take appropriate measures. Its syntax is:

```
virtual LRESULT OnWizardNext();
```

You should use this event on a page that has the Next button. When the user clicks the Finish button, the CPropertyPage::OnWizardFinish() event fires. Its syntax is:

```
virtual BOOL OnWizardFinish();
```

This event should be implement when either the user is on the last page that has the Finish button or at any time if the wizard has a permanent Finish button available on all pages.

### 实践学习：实现向导按钮

- 1. Access the events of the CPersonalInfo class and fire its OnSetActive.

- 2. Implement it as follows:

```
BOOL CPersonalInfo::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_NEXT);
    return CPropertyPage::OnSetActive();
}
```

- 3. In the same way, fire the OnSetActive event of the CEduExperience class and implement it as follows:

```
BOOL CEduExperience::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_BACK | PSWIZB_NEXT);
    return CPropertyPage::OnSetActive();
}
```

- 4. Once more fire the OnSetActive event of the CEmpSurvey class and implement it as follows:

```
BOOL CEmpSurvey::OnSetActive()
{
    // TODO: Add your specialized code here and/or call the base class
    CPropertySheet *EmplSheet = reinterpret_cast<CPropertySheet *>(GetParent());
    EmplSheet->SetWizardButtons(PSWIZB_BACK | PSWIZB_FINISH);
    return CPropertyPage::OnSetActive();
}
```

- 5. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_484_0.png)

- 6. Close it and return to MSVC

### 15.6 位图按钮





## 15.6.1 概述

位图按钮是一种在其表面显示图片或图片和文本的按钮。这通常旨在使按钮更加明确。创建位图按钮有两种方式：使用或不使用现有的资源标识符。

位图按钮使用 CBitmapButton 类创建，该类派生自 CButton，而 CButton 又是 CWnd 类的后代。

由于位图按钮实际上是按钮的自定义版本，因此必须首先声明其变量或指针：

```
CBitmapButton *btnMap = new CBitmapButton;
```

使用该变量或指针，可以调用 Create() 方法正式创建按钮。示例如下：

```
BOOL CDialog6Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    ...

    // TODO: Add extra initialization here
    CBitmapButton *btnMap = new CBitmapButton;
    btnMap->Create(NULL, WS_CHILD | WS_VISIBLE,
                   CRect(10,10,100,100), this, IDC_BTN_NEW);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

## 15.6.2 位图按钮实现

不带标识符创建位图按钮被视为从头开始创建。使用现有标识符创建位图按钮更实用，因为您可以轻松使用此类按钮的消息并在代码中引用它。因此，在创建位图按钮之前，可以先将按钮添加到对话框并指定其标识符。要使按钮显示图片，它必须具有 BS_OWNERDRAW 样式。这意味着您应检查或将“所有者绘制”（Owner Draw）选项设置为 True。

从视觉上看，位图按钮最吸引人的方面是其显示的图片。位图可以按照我们为图标回顾的相同工具和说明进行设计。要使按钮具有 3D 或逼真的外观，设计位图时应模拟焦点效果。

因此，应为控件创建一到四个位图。它们的工作原理如下：

- 如果创建一个位图，它将用于按钮的所有点击。由于按钮始终显示相同，应避免仅使用一张图片

- 如果创建两个位图，第一个将作为按钮的常规图片显示。即，当未单击按钮时。第二个将在单击按钮且鼠标按下在按钮上时使用

- 如果创建三个位图，当未访问按钮且另一个控件具有焦点时，将显示第一个。当用户单击按钮且鼠标一直按在按钮上时，将显示第二张图片。当按钮具有焦点但未被使用时，将使用第三个

- 如果创建四个位图，当未访问按钮且另一个控件具有焦点时，将显示第一个。当用户单击按钮且鼠标一直按在按钮上时，将显示第二张图片。当按钮具有焦点但未被使用或按下时，将使用第三个。当按钮被禁用时，将使用第四个

有了这些选项，为了充分利用位图按钮，应努力提供四个位图。创建位图后，可以将其加载到按钮中。这是通过使用 **LoadBitmaps()** 方法完成的。它有两个版本，如下所示：

```
BOOL LoadBitmaps(LPCTSTR lpszBitmapResource,
                         LPCTSTR lpszBitmapResourceSel = NULL,
                         LPCTSTR lpszBitmapResourceFocus = NULL,
                         LPCTSTR lpszBitmapResourceDisabled = NULL );

BOOL LoadBitmaps(UINT nIDBitmapResource,
                         UINT nIDBitmapResourceSel = 0,
                         UINT nIDBitmapResourceFocus = 0,
                         UINT nIDBitmapResourceDisabled = 0 );
```

每个版本都有四个参数。第一个版本将位图作为字符串资源使用，而第二个版本使用资源标识符。

如上所述，可以使用一到四个位图。第一个参数必须指定第一个或默认位图，是必需的。第二个参数是按钮被选中时使用的位图的名称或标识符。第三个用于按钮具有焦点时。最后一个位图用于按钮被禁用时。示例如下：

```
BOOL CDialog6Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    ...

    // TODO: Add extra initialization here
    CBitmapButton *btnMap = new CBitmapButton;

    btnMap->Create(NULL, WS_CHILD|WS_VISIBLE|BS_OWNERDRAW,
                   CRect(10,10,100,100), this, IDC_BTN_NEW);

    btnMap->LoadBitmaps(IDB_BMP_BTN1, IDB_BMP_BTN2, IDB_BMP_BTN3,
                        IDB_BMP_BTN4);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

很有可能您无法在设计按钮和设计位图时使它们的尺寸完全一致。为了调整这些度量，**CBitmapButton** 类配备了 **SizeToContent()** 方法。其语法为：

```
void SizeToContent();
```

当在按钮上调用此方法时，它会将按钮调整为位图的大小。如果某个位图比其他位图更大和/或更高，并且您加载了多个位图，则此方法会将按钮调整为较大或最大以及较高或最高的位图。因此，请务必确保设计的位图具有相同的尺寸。

使用此方法的示例如下：

```
BOOL CDialog6Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // ...

    // TODO: Add extra initialization here
    CBitmapButton *btnMap = new CBitmapButton;

    btnMap->Create(NULL, WS_CHILD|WS_VISIBLE|BS_OWNERDRAW,
                   CRect(10,10,100,100), this, IDC_BTN_NEW);
    btnMap->LoadBitmaps(IDB_BMP_BTN1, IDB_BMP_BTN2,
                        IDB_BMP_BTN3, IDB_BMP_BTN4);
    btnMap->SizeToContent();

    return TRUE; // return TRUE unless you set the focus to a control
}
```

您可能意识到，如果严格使用此方法创建位图按钮，可能无法工作。建议是“子类化”您的按钮类，以便发送到位图按钮的消息能够有效应用。为此使用的函数是 CWnd::SubclassDlgItem() 方法，其语法为：

```
BOOL SubclassDlgItem( UINT nID, CWnd* pParent );
```

第一个参数是现有按钮的资源 ID。第二个参数是承载按钮的控件；这通常是对话框，但也可以是另一个控件容器。

## 实践学习：创建位图按钮

- 1. 继续 Associates 应用程序，
  要添加帮助按钮，在 CCompanyForms 类的构造函数中，按如下方式添加 PSP_HASHELP 标志：

```
CCompanyForms::CCompanyForms()
: CPropertyPage(CCompanyForms::IDD)
{
    m_psp.dwFlags |= PSP_HASHELP;
}
```

- 2. 从随本书附带的资源中，导入以下位图并按如下方式设置它们的 ID

| 文件 | ID | 文件 | ID |
| :--- | :--- | :--- | :--- |
| canceldis.bmp | IDB_CANCEL_DIS | cancelfoc.bmp | IDB_CANCEL_FOC |
| cancelnrm.bmp | IDB_CANCEL_NRM | cancelsel.bmp | IDB_CANCEL_SEL |
| helpdis.bmp | IDB_HELP_DIS | helpfoc.bmp | IDB_HELP_FOC |
| helpnrm.bmp | IDB_HELP_NRM | helpsel.bmp | IDB_HELP_SEL |
| okdef.bmp | IDB_OK_DEF | okdis.bmp | IDB_OK_DIS |
| okfoc.bmp | IDB_OK_FOC | oksel.bmp | IDB_OK_SEL |

- 3. 在 CCompanySheet 类的头文件中，按如下方式声明三个 CBitmapButton 变量：

```
private:
    CBitmapButton btnBmpOK, btnBmpCancel, btnBmpHelp;
};
```

- 4. 使用构造函数加载每个按钮的位图：

```
CCompanySheet::CCompanySheet(UINT nIDCaption, CWnd* pParentWnd, UINT
    SelectPage)
    :CPropertySheet(nIDCaption, pParentWnd, SelectPage)
{
    m_psh.dwFlags |= PSH_NOAPPLYNOW;
    AddPage(&m_Forms);
    AddPage(&m_Projects);

    btnBmpOK.LoadBitmaps(IDB_OK_DEF, IDB_OK_SEL,
        IDB_OK_FOC, IDB_OK_DIS);
    btnBmpCancel.LoadBitmaps(IDB_CANCEL_NRM, IDB_CANCEL_SEL,
        IDB_CANCEL_FOC, IDB_CANCEL_DIS);
    btnBmpHelp.LoadBitmaps(IDB_HELP_NRM, IDB_HELP_SEL,
        IDB_HELP_FOC, IDB_HELP_DIS);
}
```

- 5. 要自定义现有按钮，请按如下方式实现 CCompanySheet 类的 OnInitDialog 事件（大部分代码被使用是因为按钮已默认创建；这意味着我们必须手动更改其样式）：

```
BOOL CCompanySheet::OnInitDialog()
{
    BOOL bResult = CPropertySheet::OnInitDialog();

    // TODO: Add your specialized code here
    // We need a handle to each
    CButton *btnOK, *btnCancel, *btnHelp;

    // Get a handle to each of the existing buttons
    btnOK = reinterpret_cast<CButton *>(GetDlgItem(IDOK));
    btnCancel = reinterpret_cast<CButton *>(GetDlgItem(IDCANCEL));
    btnHelp = reinterpret_cast<CButton *>(GetDlgItem(IDHELP));

    // Get the style of the button(s)
    LONG GWLOK = GetWindowLong(btnOK->m_hWnd, GWL_STYLE);
    LONG GWLCancel = GetWindowLong(btnCancel->m_hWnd, GWL_STYLE);
    LONG GWLHelp = GetWindowLong(btnHelp->m_hWnd, GWL_STYLE);

    // Change the button's style to BS_OWNERDRAW
    SetWindowLong(btnOK->m_hWnd, GWL_STYLE, GWLOK | BS_OWNERDRAW);
    SetWindowLong(btnCancel->m_hWnd, GWL_STYLE, GWLCancel |
        BS_OWNERDRAW);
    SetWindowLong(btnHelp->m_hWnd, GWL_STYLE, GWLHelp |
        BS_OWNERDRAW);

    // Subclass each button
    btnBmpOK.SubclassDlgItem(IDOK, this);
    btnBmpCancel.SubclassDlgItem(IDCANCEL, this);
    btnBmpHelp.SubclassDlgItem(IDHELP, this);

    return bResult;
}
```

- 6. 测试应用程序：





- 7. 使用完毕后，关闭它并返回到 MSVC

## 第 16 章：基于文本的控件

- 标签
- 编辑框
- 富编辑框

### 16.1 标签

### 16.1.1 概述

标签是一种静态控件，用于向用户提供指引。它显示用户无法更改但可以阅读的文本，以便从程序员处获取有关消息的信息，或了解对话框或窗体中另一个控件的用途。窗体或对话框上的大多数控件乍一看并不明显，用户可能不知道它们的用途。因此，你可以为控件分配一个标签，以帮助用户。

### 实践学习：创建基于标签的应用程序

- 1. 启动一个名为 Clarksville Ice Cream 1 的新 MFC 应用程序
- 2. 将应用程序类型设置为单文档
- 3. 取消“打印”和“打印预览”的复选框
- 4. 移除最小化框和最大化框

![](img/8d750926e7c1e0d6ded8725292a4384d_491_0.png)

- 5. 将视图类名更改为 CExerciseView
- 6. 将其头文件更改为 Exercise.h，源文件更改为 Exercise.cpp
- 7. 将基类设置为 CFormView

- 4. 单击“完成”。
- 5. 如果你使用的是 MSVC 7，在资源视图中，展开“对话框”文件夹。单击 TODO 行并按 Delete 键
- 6. 在类视图中，单击视图节点，在“属性”窗口中，单击“重写”按钮
- 7. 单击 OnDraw 以显示其组合框。单击箭头并选择 <Add> OnDraw
- 8. 按如下方式实现：

```
void CExerciseView::OnDraw(CDC* pDC)
{
    // TODO: Add your specialized code here and/or call the base class
    CBrush BrushWhite(RGB(255, 255, 255));
    CPen PenWhite(PS_SOLID, 1, RGB(255, 255, 255));
    CPen PenNavy(PS_SOLID, 2, RGB(0, 64, 128));
    CRect Recto;

    // We need the current width of the client area
    GetClientRect(&Recto);

    // Select a color for the brush and the pen
    CPen *pnOld = pDC->SelectObject(&PenWhite);
    CBrush *brOld = pDC->SelectObject(&BrushWhite);
    // Draw a rectangle
    pDC->Rectangle(0, 0, Recto.Width(), 68);

    // Draw a (heavy) line under the rectangle
    pnOld = pDC->SelectObject(&PenNavy);
    pDC->MoveTo(0, 68);
    pDC->LineTo(Recto.Width(), 68);

    // Restore the GDI tools
    pDC->SelectObject(pnOld);
    pDC->SelectObject(brOld);
}
```

- 9. 访问 **CMainFrame::PreCreateWindow()** 方法并按如下方式更改它，以移除不必要的标题：

```
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if( !CFrameWnd::PreCreateWindow(cs) )
        return FALSE;
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs

    cs.style = WS_OVERLAPPED | WS_CAPTION | FWS_ADDTOTITLE;
    cs.style &= ~WS_THICKFRAME | WS_SYSMENU;
    cs.style &= ~FWS_ADDTOTITLE;

    return TRUE;
}
```

- 10. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_493_0.png)

- 11. 返回到 MSVC

### 16.1.2 绘制标签

在应用程序中，你可以使用两种主要类型的标签。一种标签是你可以添加到窗体或对话框上的绘制文本。我们在第 7 课中学习了如何执行此操作。

### 实践学习：绘制标签

- 1. 要绘制用作标签的文本，请按如下方式更改视图类的 OnDraw() 方法：

```
void CExerciseView::OnDraw(CDC* pDC)
{
// TODO: Add your specialized code here and/or call the base class
// FONT font:
CBrush BrushWhite(RGB(255, 255, 255));
CPen PenWhite(PS_SOLID, 1, RGB(255, 255, 255));
CPen PenNavy(PS_SOLID, 2, RGB(0, 64, 128));
CRect Recto;

// Create a bold font
font.CreateFont(42, 14, 0, 0,
FW_HEAVY, FALSE, FALSE, FALSE, ANSI_CHARSET,
OUT_DEFAULT_PRECIS, CLIP_DEFAULT_PRECIS,
DEFAULT_QUALITY, DEFAULT_PITCH | FF_ROMAN,
"Times New Roman");

CFont *pFont = pDC->SelectObject(&font);
// We need the current width of the client area
GetClientRect(&Recto);

// Create a string label and get its length
const char *lblEmpApp = "Employment Application";
int Len = strlen(lblEmpApp);

GetClientRect(&Recto);

// Select a color for the brush and the pen
CPen *pnOld = pDC->SelectObject(&PenWhite);
CBrush *brOld = pDC->SelectObject(&BrushWhite);

// Draw a rectangle
pDC->Rectangle(0, 0, Recto.Width(), 68);

// Draw a (heavy) line under the rectangle
pnOld = pDC->SelectObject(&PenNavy);
pDC->MoveTo(0, 68);
pDC->LineTo(Recto.Width(), 68);

// We want the text to be transparent
pDC->SetBkMode(TRANSPARENT);

// Draw the label
pDC->SetTextColor(RGB(192, 192, 192));
pDC->TextOut(16, 10, lblEmpApp, Len);
// Draw the label's shadow
pDC->SetTextColor(RGB(0, 0, 255));
pDC->TextOut(10, 8, lblEmpApp, Len);

// Restore the GDI tools
pDC->SelectObject(pFont);
font.DeleteObject();
pDC->SelectObject(pnOld);
pDC->SelectObject(brOld);
}
```

- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_495_0.png)

- 3. 返回到 MSVC

### 16.1.3 静态标签

你可以添加到窗体或对话框的另一种标签是单击“控件”工具栏上的“静态文本”按钮，然后单击主机。静态文本控件基于 CStatic 类。

用户无法直接更改标签的任何方面。出于此原因，你通常不需要关心标签的标识符。事实上，正如我们将在本课中看到的，所有静态类型的控件都有一个名为 IDC_STATIC 的标识符。如果出于任何原因，你想在代码中引用标签，则必须首先将其标识符从 IDC_STATIC 更改为其他内容。

如前所述，标签最重要的方面是它显示的文本。这就是 Caption 属性。如果标签用于标识另一个控件，你可以使用称为访问键的指示器来帮助用户访问该控件。访问键是标签上的一个带下划线的字母，单击它时，将提供对伴随控件的访问权限。要创建访问键，请选择标签上的一个字母，并在其前加上和号字符 '&'。例如 L&etter 将生成 l&etter。当窗体或对话框上有许多访问键时，你应该确保没有两个访问键相同。也就是说，你不应该在各种标签上使用相同的字母，尽管这是允许的。因为你可能忘记遵循此规则，在创建访问键后，你可以要求 Visual Studio 检查访问键重复项。为此，右键单击窗体或对话框，然后单击“检查助记符”：

![](img/8d750926e7c1e0d6ded8725292a4384d_496_0.png)

如果存在重复的访问键，你将收到相应的消息：

![](img/8d750926e7c1e0d6ded8725292a4384d_496_1.png)

如果可能，你应该通过更改其中一个访问键来纠正，而不要使用已存在的访问键。

要使用访问键，用户按下 Alt 和与访问键对应的字母。

标题文本遵循可以采用三个值之一的行对齐方式：左对齐、居中或右对齐。默认情况下，标签的文本左对齐。在设计时，要更改它，请使用“属性”窗口的“样式”属性页中的“对齐文本”组合框选择所需的值。

要为标签应用花哨的外观，可以使用“属性”窗口的扩展样式。

### 实践学习：使用静态标签

- 1. 从资源视图的“对话框”文件夹中，双击 IDD_CLARKSVILLEICECREAM_1 FORM 窗体以将其显示。
- 2. 在“控件”工具栏上，单击“静态文本”，然后单击窗体。
- 3. 在“属性”窗口中，单击“标题”并键入 &雇佣日期：
- 4. 使用静态文本控件，按如下方式完成窗体：

![](img/8d750926e7c1e0d6ded8725292a4384d_497_0.png)

- 5. 测试应用程序并返回到 MSVC

### 16.2 编辑框

### 16.2.1 简介

编辑框是一种 Windows 控件，用于显示文本或从用户处获取文本。为了提供其功能，该控件显示一个框，其背景默认为白色，周围环绕着黑色线条。如果框为空，用户可能需要在其中输入一些字母、数字或其他字符。如果框中包含一些文本，用户应该能够对其进行编辑。另一个编辑框可用于向用户呈现文本，而用户无法更改它。编辑框中显示的文本称为其值。

与大多数其他控件一样，编辑框的作用乍一看并不明显。这就是为什么它应该（始终）由一个定义其目的的标签陪伴。从用户的角度来看，编辑框以离它最近的标签命名。这样的标签通常位于编辑框的左侧或顶部。从程序员的角度来看，编辑框是一个用于各种目的的占位符。例如，你可以根据需要显示或隐藏它。

要创建编辑框，请单击“控件”工具箱中的“编辑框”按钮，然后单击窗体或对话框上的所需区域。





#### 实践学习：创建编辑框

- 1. 显示窗体

- 2. 在“控件”工具栏上，单击“编辑控件”按钮，然后单击“雇佣日期”标签右侧

- 3. 使用编辑控件和其他标签，按如下方式完成窗体：

![](img/8d750926e7c1e0d6ded8725292a4384d_498_0.png)

- 4. 在主菜单上，单击“布局”或“格式”，然后单击“Tab 顺序”

- 5. 单击“雇佣日期”编辑框在其中放置数字 1，并按如下方式排列其余的 Tab 序列：

![](img/8d750926e7c1e0d6ded8725292a4384d_498_1.png)

- 6. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_499_0.png)

- 7. 返回 MSVC

## 16.2.2 编辑控件特性

编辑框是基于 **CEdit** 类的控件。因此，要以编程方式创建编辑框，请使用其（默认）构造函数声明 **CEdit** 类型的变量。要定义此控件的特性，可以调用 **CEdit::Create()** 方法。其语法是：

```
BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);
```

编辑框的内容，即其值，是一个字符串。它可以被视为以 null 结尾的常量（**LPCTSTR**）或 **CString** 值。

与设计期间添加的其他每个控件一样，您应该关注编辑框的标识符。放置在窗体或对话框上的第一个编辑框的标识符为 IDC_EDIT1。第二个将标识为 IDC_EDIT2，以此类推。强烈建议为每个控件赋予有意义且易于理解的标识符。例如，如果编辑框用于接收或显示地址，可以将其标识符设置为 IDC_ADDRESS。如果编辑框用于输入电子邮件地址，可以将其 ID 更改为 IDC_EMAILADDRESS 或 IDC_EMAIL_ADDRESS。标识符最多应包含 30 个字符。请注意，ID 中包含 C，代表 Control。

如果您计划在代码中访问编辑框，应该为其创建一个变量。该变量可以是 **CEdit** 或 **CString** 对象。区别在于，如果您想将控件作为 MFC 类来访问，应将变量创建为 **CEdit** 对象。如果您更关心控件的值（作为字符串），应将变量声明为 **CString**。幸运的是，您可以为同一控件添加两个变量。

对程序员和用户而言，编辑控件最重要的特性可能是它正在显示或可以显示的文本。添加 Edit 控件时，Visual C++ 6 显示“Edit”，Visual C++ 7 显示“Sample edit box”。此文本不是控件的一部分，控件出现时也不显示。它只是一个指示符。

如果用户想要更改编辑框的文本，并且控件允许更改，则必须先单击控件，这会在编辑框中放置一个插入符号。插入符号是一个闪烁的 I 形光标，用于提醒用户知道哪个编辑控件将接收所做的任何更改。这意味着，如果用户开始键入，插入符号所在的编辑控件将显示其值的变化。带有插入符号的编辑框被认为具有焦点。如前所述，用户通过单击编辑框将焦点赋予它。请记住，如果伴随编辑框的标签具有访问键，用户也可以通过按访问键将焦点赋予编辑控件。还要记住，您可以通过调用 SetFocus() 方法以编程方式将焦点赋予编辑控件。

随时可以查找编辑控件中包含的文本，并且可以使用多种技术。我们已经了解了如何通过调用 CWnd::GetDlgItem() 方法获取控件的句柄。调用此方法后，可以使用 CWnd::GetWindowText() 方法查找编辑框中包含的文本。以下是一个示例：

```
void CEditBoxDlg::CreateName()
{
    CEdit *editFirstName, *editLastName, *editFullName;
    CString FirstName, LastName;
    char FullName[40];

    editFirstName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_FIRST_NAME));
    editLastName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_LAST_NAME));
    editFullName = reinterpret_cast<CEdit *>(GetDlgItem(IDC_FULL_NAME));

    editFirstName->GetWindowText(FirstName);
    editLastName->GetWindowText(LastName);

    sprintf(FullName, "%s %s", FirstName, LastName);
    editFullName->SetWindowText(FullName);
}

void CEditBoxDlg::OnButtonDblClk(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CreateName();

    CDialog::OnButtonDblClk(nFlags, point);
}
```

获取编辑控件文本的另一种技术是调用 CWnd::GetDlgItemText() 方法。它提供以下两种语法：

```
int GetDlgItemText( int nID, LPTSTR lpStr, int nMaxCount ) const;
int GetDlgItemText( int nID, CString& rString ) const;
```

nID 参数是要检索其文本的控件的标识符。lpStr 或 rString 是编辑框中文本的返回值。它必须作为字符串变量提供。如果使用以 null 结尾的变量，请传递第三个参数 nMaxCount，该参数指定字符串的最大长度。以下是一个示例：

```
void CFormView1View::OnButton1()
{
    // TODO: Add your control notification handler code here
    CString Edit1, Edit2, Result;

    GetDlgItemText(IDC_EDIT1, Edit1);
    GetDlgItemText(IDC_EDIT2, Edit2);
    Result = Edit1 + " + " + Edit2;

    SetDlgItemText(IDC_EDIT3, Result);
}
```

如前所述，编辑框可用于向用户请求信息。如果要防止用户更改编辑框的值，可以将其设置为只读。这可以通过将 ReadOnly 属性设置为 True 或选中其复选框来完成。要以编程方式执行此操作，请调用 CEdit::SetReadOnly() 方法。

如果编辑框不是“只读”，即它允许用户更改其值，则用户必须先将其设置为焦点。当编辑框具有焦点时，它会显示一个闪烁的插入符号。默认情况下，插入符号是 I 形光标。如果要使用不同的插入符号，有多种选项。您可以通过调用 CWnd::CreateGrayCaret() 方法将插入符号从 I 形光标更改为更宽或更饱满的灰色插入符号。其语法是：

```
void CreateGrayCaret( int nWidth, int nHeight );
```

此方法允许您为灰色闪烁插入符号指定宽度和高度。创建插入符号后，要显示它，请调用 CWnd::ShowCaret() 方法。其语法是：

```
void ShowCaret( );
```

以下是一个示例：

```
BOOL CSolidCaretDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Username.CreateGrayCaret(5, 15);
    m_Username.ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_501_0.png)

上述插入符号显示为灰色。如果要使插入符号完全为黑色，可以调用 **CWnd::CreateSolidCaret()** 方法。其语法是：

```
void CreateSolidCaret( int nWidth, int nHeight );
```

此方法创建一个 nWidth x nHeight 尺寸的矩形插入符号。以下是一个示例：

```
BOOL CSolidCaretDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Username.CreateSolidCaret(5, 15);
    m_Username.ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

要提供设计更好的插入符号，可以调用 **CWnd::CreateCaret()** 方法。其语法是：

```
void CreateCaret(CBitmap* pBitmap);
```

在调用此方法之前，可以先设计一个位图，加载它，然后将其作为 pBitmap 参数传递。初始化和加载位图后，要在编辑框中显示它，请调用 CWnd::ShowCaret() 方法。以下是一个示例：

```
BOOL CDialogCaret::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CEdit* pEditTitle = new CBitmap;
    CBitmap *pBitmap = new CBitmap;

    editBookTitle = reinterpret_cast<CEdit *>(GetDlgItem(IDC_BOOK_TITLE));

    pBitmap->LoadBitmap(IDB_MP_CARET);
    editBookTitle->CreateCaret(pBitmap);
    editBookTitle->ShowCaret();

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_502_0.png)





如果编辑框可编辑且用户开始在其中输入，新字符将显示。用户输入时，插入符从左向右移动（针对美国英语）。用户也可以使用 Backspace、Delete、Home、End 或方向键来回移动插入符。随时可以通过调用 CWnd::GetCaretPos() 方法来获取插入符的当前位置。其语法是：

```
static CPoint PASCAL GetCaretPos();
```

此方法检索调用它的控件中插入符的左（x）和底（y）坐标。这些坐标表示此方法返回的 CPoint 的成员变量。这些度量值相对于控件，而非控件的父级。

这里是一个示例：

```
void CDialogCaret::CaretPosition(void)
{
    CEdit *editBookTitle;
    CStatic *stcCaretPos;
    CPoint CrtPos;
    char Msg[40];

    editBookTitle = reinterpret_cast<CEdit *>(GetDlgItem(IDC_BOOK_TITLE));
    stcCaretPos = reinterpret_cast<CStatic *>(GetDlgItem(IDC_CARET_POS));

    CrtPos = editBookTitle->GetCaretPos();
    sprintf(Msg, "Caret Position: (%d, %d)", CrtPos.x, CrtPos.y);
    stcCaretPos->SetWindowText(Msg);
}
```

```
void CDialogCaret::OnButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    CaretPosition();

    CDialog::OnButtonDown(nFlags, point);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_503_0.png)

如果要隐藏编辑框中显示的字符，可以将 Password 属性设置为 True。要以编程方式实现此功能，请向编辑控件添加 ES_PASSWORD 样式。此样式会使编辑控件显示每个字符，或将每个字符更改为星号。如果您希望为密码样式使用另一个符号，请调用 CEdit::SetPasswordChar() 方法。其语法是：

```
void SetPasswordChar(TCHAR ch);
```

此方法将您要使用的字符作为参数。

如果编辑框配置为显示星号字符，并且您想知道该字符是什么，请调用 CEdit::GetPasswordChar()。其语法是：

```
TCHAR GetPasswordChar() const;
```

此方法不接受参数，但返回用于屏蔽密码配置编辑框字符的符号。

默认情况下，编辑框配置为显示或接收任何字母和非字母字符的文本。字母按其大小写接收并保持原样，包括大写和小写。如果要将编辑框字符转换为大写，请将 Uppercase 属性设置为 True 或以编程方式添加 ES_UPPERCASE 样式。同样，要将字符转换为小写，请在设计时将 Lowercase 属性设置为 True 或以编程方式添加 ES_LOWERCASE 样式。非字母字符不按大小写处理。

如果需要，可以将编辑框配置为仅允许数字字符。这是通过将 Number 属性设置为 True 来完成的。

默认情况下，编辑框中输入的字符从左侧开始定位，这是常规文本的默认设置。您可以通过从 Align Text 组合框中选择所需值，将其值对齐到中心或右侧。这三种对齐模式中的任何一种也可以通过添加 ES_LEFT、ES_CENTER 或 ES_RIGHT 样式以编程方式设置。

如上所述，编辑框的值对您和您的用户都非常重要。如果要检索编辑框的值，请调用 CWnd::GetWindowText() 方法。如果要显示或更改编辑框的文本，请调用 CWnd::SetWindowText() 方法。如我们过去所见，SetWindowText() 接受指向空终止字符串（LPCTSTR）的常量指针，并在编辑框中显示其值。如果您已向编辑控件添加了 CEdit 变量，此方法非常方便。如果您将变量添加为 CString，可以使用 CString::Format() 方法更改或格式化要在编辑框中显示的值。

## 实践学习：配置编辑框

- 1. Clarksville Ice Cream 应用程序应仍然处于打开状态。使用“添加资源”对话框，添加一个新对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_505_0.png)

- 2. 按如下方式设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_505_1.png)

| 控件 | ID | 标题 | 其他属性 |
|---|---|---|---|
| 对话框 | IDD_DLG_ACCOUNT | 员工账户设置 | |
| 静态文本 | | &全名 | |
| 编辑框 | IDC_FULL_NAME | | 只读 = True |
| 静态文本 | | &建议用户名： | |
| 编辑框 | IDC_USERNAME | | 小写 = True |
| 静态文本 | | &密码 | |
| 编辑框 | IDC_PASSWORD | | 密码 = True |
| 静态文本 | | &确认密码 | |
| 编辑框 | IDC_CONF_PASSWORD | | 密码 = True |
| 按钮 | IDC_BTN_VALIDATE | &验证 | |

- 3. 为对话框创建一个类并将其命名为 CAccountDlg

![](img/8d750926e7c1e0d6ded8725292a4384d_506_0.png)

- 4. 显示新对话框，右键单击“建议用户名”编辑框，然后单击“添加变量”

- 5. 将变量名设置为 **m_StrUsername**

- 6. 将其 **类别** 设置为 值

- 7. 将最大字符数设置为 **5**

- 8. 按如下方式向控件添加控件变量和值变量：

| 控件 | ID | 控件变量 | 值变量 | 最大字符数 |
| :--- | :--- | :--- | :--- | :--- |
| 编辑框 | IDC_FULL_NAME | | m_StrFullName | |
| 编辑框 | IDC_USERNAME | m_Username | m_StrUsername | 5 |
| 编辑框 | IDC_PASSWORD | m_Password | m_StrPassword | 14 |
| 编辑框 | IDC_CONF_PASSWORD | | m_StrContPassword | |

- 9. 显示主窗体。

- 10. 在“网站”编辑框下方添加一个按钮，并将其 **标题** 设置为 **Account Setup&p**

- 11. 从左到右、从上到下更改编辑框和按钮的标识符，如下所示：IDC_DATE_HIRED, IDC_EMPLOYEE_NBR, IDC_FIRST_NAME, IDC_MI, IDC_LAST_NAME, IDC_ADDRESS, IDC_SUITE, IDC_CITY, IDC_STATE, IDC_ZIP_CODE, IDC_HOME_PHONE, IDC_WORK_PHONE, IDC_EMAIL_ADDRESS, IDC_WEB_SITE, IDC_BTN_ACCOUNT

- 12. 将“账户设置”按钮的 **禁用** 属性设置为 True

- 13. 将 MI 编辑框的 **大写** 设置为 True

- 14. 按如下方式向控件添加一些 CString 值变量和 CButton 控件变量：

| 控件 | 标识符 | 值变量 | 控件变量 | 最大字符数 |
| :--- | :--- | :--- | :--- | :--- |
| 编辑框 | IDC_FIRST_NAME | m_StrFirstName | | |
| 编辑框 | IDC_MI | m_StrMI | | 1 |
| 编辑框 | IDC_LAST_NAME | m_StrLastName | | |
| 按钮 | IDC_BTN_ACCOUNT | | m_BtnAccount | |

- 15. 向与视图类关联的按钮添加 **BN_CLICKED** 事件处理程序，并按如下方式实现：

```
void CExerciseView::OnBnClickedBtnAccount()
{
    // TODO: Add your control notification handler code here
    // Take over from the application
    UpdateData();

    // Get the full name by appending the last name to the first
    CString FullName = m_StrFirstName + " " + m_StrLastName;
    // Create a temporary username made of the
    // first letter of the first name + the last name
    CString TempUsername = m_StrFirstName.Left(1) + m_StrLastName;
    // Make an attempt to create a username made of 5 letters
    CString SuggestedUsername = TempUsername.Left(5);

    // What if the attempted username is less than 5 characters
    if (TempUsername.GetLength() < 5)
    {
        // Since the username is < 5 characters,
        // add some digits to make it valid
        SuggestedUsername = TempUsername + "1234";
        // now that we have a username with at least 5 letters,
        // Retrieve only the first 5 to create a new username
        SuggestedUsername = SuggestedUsername.Left(5);
    }

    // It is time to access the Employee Account Setup dialog box
    CAccountDlg Dlg;

    // Transfer the full name to the Employee Account Setup dialog box
    Dlg.m_StrFullName.Format("%s", FullName);
    Dlg.m_StrUsername.Format("%s", SuggestedUsername);

    // Display the Employee Account Setup dialog box
    Dlg.DoModal();

    // Hand the operations back to the application
    UpdateData(FALSE);
}
```

- 16. 在当前源文件顶部，包含 AccountDlg.h 头文件

```
#include "stdafx.h"
#include "Clarksville Ice Cream1.h"

#include "ExerciseDoc.h"
#include "ExerciseView.h"
#include "AccountDlg.h"
```

- 17. 测试应用程序并返回到 MSVC

- 18. 打开 Geometry 应用程序。如果您没有它，请打开随本书附带的 Geometry4 应用程序。

- 19. 打开每个 IDD_CIRCULAR 对话框

- 20. 单击顶部的“半径”编辑框。按住 Ctrl 键不放。然后单击其他每个框以选中它们。然后释放 Ctrl

- 21. 在“属性”窗口中，将 Align Text 属性设置为 Right

- 22. 同样，将 IDD_G3D 和 IDD_QUADRILATERAL 对话框中编辑框的 Align Text 属性设置为 Right





- 23. 测试应用程序并返回到 MSVC

### 16.2.3 多行编辑框

默认情况下，编辑框用于显示单行文本。当编辑框可以在多行上显示其文本时，称为多行编辑框。

要创建多行编辑框，请使用与上述单行编辑框相同的 Edit 控件。要设置多行编辑框，请将其 Multiline 属性设置为 True。要在运行时执行此操作，请将 ES_MULTILINE 样式添加到 CEdit。在设计时，为了清楚地表明该控件可以显示多行文本，请增加其高度：

![](img/8d750926e7c1e0d6ded8725292a4384d_508_0.png)

如果用户正在编辑控件中输入文本并按 Enter，则默认控件（通常是按钮）将被激活。此功能对单行编辑框很有价值。如果您正在创建多行编辑框，应允许用户在向控件输入文本时按 Enter。这将防止默认按钮被激活，并将光标移至下一行。要提供此功能，请添加 ES_WANTRETURN 样式，或在设计时将 Want Return 属性设置为 True。

如果编辑控件的文本长于控件一次能显示的长度，则应为其配备滚动条。要执行此操作，请在设计时将 Horizontal 和/或 Vertical Scroll 属性设置为 True。在运行时，添加 WS_HSCROLL 和/或 WS_VSCROLL 属性。

### 实践学习：设计编辑框

- 1. 重新打开 Clarksville Ice Cream 应用程序并显示窗体
- 2. 在窗体底部添加一个 Edit 控件
- 3. 在“属性”窗口中，选中 Multiline 复选框或将其值设置为 True
- 4. 选中 Want Return 复选框或将其值设置为 True
- 5. 选中 Vertical Scroll 复选框或将其值设置为 True
- 6. 选中 Modal Frame 复选框或将其值设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_509_0.png)

- 7. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_509_1.png)

- 8. 关闭应用程序并返回到 MSVC

## 16.2.4 编辑控件消息

为了管理其在窗体或对话框中的角色，编辑控件配备了一些称为通知的消息。这些通知消息如下：

ON_EN_SETFOCUS：此通知的事件名称为 OnSetFocus。当编辑框获得焦点时发送此消息。当用户单击编辑框或之前按 Tab 键将焦点交给控件时会发生这种情况：

```
BEGIN_MESSAGE_MAP(CAdialog3aDlg, CDialog)
//{{AFX_MSG_MAP(CAdialog3aDlg)
ON_WM_SYSCOMMAND()
ON_WM_PAINT()
ON_WM_QUERYDRAGICON()
ON_EN_SETFOCUS(IDC_LAST_NAME, OnSetFocusLastName)
//}}AFX_MSG_MAP
END_MESSAGE_MAP()

...

void CDialog3aDlg::OnSetFocusLastName()
{
    // TODO: Add your control notification handler code here
    m_Message.SetWindowText("The First Name has focus");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_510_0.png)

ON_EN_CHANGE：当用户正在编辑控件中输入文本时，此通知的 OnChange 事件会发生。当用户更改编辑控件的内容时会发生这种情况，它会发送一条消息，指示编辑框的内容已更改。您可以使用此事件实时查看用户在编辑框中执行的操作。例如，如果您创建了一个带有名和姓编辑框的对话框或窗体，可以使用另一个编辑框来显示全名。您可以按如下方式实现编辑框的 OnChange 事件：

```
BEGIN_MESSAGE_MAP(CDialog3aDlg, CDialog)
//{{AFX_MSG_MAP(CDialog3aDlg)
ON_WM_SYSCOMMAND()
ON_WM_PAINT()
ON_WM_QUERYDRAGICON()
ON_EN_SETFOCUS(IDC_LAST_NAME, OnSetFocusLastName)
ON_EN_CHANGE(IDC_FIRST_NAME, OnChangeFirstName)
ON_EN_CHANGE(IDC_LAST_NAME, OnChangeLastName)
//}}AFX_MSG_MAP
END_MESSAGE_MAP()

...

void CDialog3aDlg::OnChangeFirstName()
{
    // TODO: Add your control notification handler code here
    m_FirstName.GetWindowText(m_strFirstName);
    m_LastName.GetWindowText(m_strLastName);
    CString FullName = m_strFirstName + " " + m_strLastName;
    m_FullName.SetWindowText(FullName);
}

void CDialog3aDlg::OnChangeLastName()
{
    // TODO: Add your control notification handler code here
    m_FirstName.GetWindowText(m_strFirstName);
    m_LastName.GetWindowText(m_strLastName);
    CString FullName = m_strFirstName + " " + m_strLastName;
    m_FullName.SetWindowText(FullName);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_511_0.png)

**ON_EN_UPDATE**：OnUpdate() 事件在编辑框的内容更改后但在文本正式显示之前发送。

**ON_EN_MAXTEXT**：为编辑控件添加变量时，可以指定用户可以输入的最大允许字符数。如果用户尝试超过此最大值，将发送 OnMaxtext() 事件。您可以捕获此事件以告知用户问题。如果正确设置了最大字符数，则无需执行任何 "if" 或 "while" 检查。编辑控件会自行处理。

**ON_EN_ERRSPACE**：如果编译器在尝试为控件分配内存空间时遇到问题，将发送 OnErrSpace() 事件。

**ON_EN_KILLFOCUS**：当控件失去焦点时，会发生 OnExit() 事件。对于编辑框，如果控件拥有焦点且用户按 Tab 键，则可能发生这种情况：编辑框将失去焦点。

### 实践学习：使用编辑框通知

- 1. Clarksville Ice Cream 应用程序应仍处于打开状态
     显示 Employee Account Setup 对话框

- 2. 如果您使用的是 MSVC 6，请显示 ClassWizard 对话框的 Message Maps 属性页。然后单击 IDC_USERNAME
     如果您使用的是 MSVC 7，请右键单击 Suggested Username 编辑框并单击 Add Event Handler

- 3. 为 EN_MAXTEXT 消息添加事件处理程序，然后单击 Edit Code 或 Finish

- 4. 按如下方式实现该事件：

```cpp
void CAccountDlg::OnEnMaxtextUsername()
{
    // TODO: Add your control notification handler code here
    MessageBox("A username must have a maximum of 5 characters");
}
```

- 5. 为 Validate 按钮添加事件处理程序，并按如下方式实现：

```cpp
void CAccountDlg::OnBnClickedBtnValidate()
{
    // TODO: Add your control notification handler code here
    UpdateData();

    // In case the user decided to change the username,
    // make sure the username is = 5 characters
    if( m_StrUsername.GetLength() == 5 )
    {
        // Since the username is 5 characters, check the password
        if( m_StrPassword.GetLength() == 0 )
        {
            MessageBox("Blank passwords are not allowed");
            m_Password.SetFocus();
        }
        else if( m_StrPassword == m_StrConfPassword )
        {
            MessageBox("The account is ready\n"
            "To create the account, click Ok\n"
            "To stop the account processing, click Cancel.");
        }
        else if( m_StrPassword != m_StrConfPassword )
        {
            MessageBox("The passwords do not match");
            m_Password.SetWindowText("");
            m_Password.SetFocus();
        }
    }
    // Since the username specified less than 3 characters, display a message
    // accordingly
    // Set the focus to the Username edit box
    else
    {
        MessageBox("A username must have 5 characters");
        m_Username.SetFocus();
    }
    UpdateData(FALSE);
}
```

- 6. 显示主窗体

- 7. 将 Account Setup 按钮的 Disabled 属性设置为 True

- 8. 与 EN_MAXTEXT 的操作类似，为 First Name 编辑框添加 EN_UPDATE 事件处理程序

- 9. 还为 Last Name 编辑框添加 EN_UPDATE 事件处理程序

- 10. 按如下方式实现这两个事件：

```cpp
void CExerciseView::OnUpdateFirstName()
{
    // TODO: Add your control notification handler code here
    // Let the edit boxes take over
    UpdateData();

    // Make sure both the First Name and the Last Name edit boxes are not empty
    // If one of them is, the account cannot be created.
    // In which case, disable the the Account Setup button
    if( (m_FirstName.GetLength() == 0) || (m_LastName.GetLength() == 0) )
        m_BtnAccount.EnableWindow(FALSE);
}
```


else
    m_BtnAccount.EnableWindow(TRUE);

// The dialog box can take over now
UpdateData(FALSE);
}

void CExerciseView::OnEnUpdateLastName()
{
    // TODO: Add your control notification handler code here
    UpdateData();

    if( ( m_FirstName.GetLength() == 0 ) || ( m_LastName.GetLength() == 0 ) )
        m_BtnAccount.EnableWindow(FALSE);
    else
        m_BtnAccount.EnableWindow(TRUE);

    UpdateData(FALSE);
}

- 11. 测试应用程序
- 12. 返回 MSVC

### 16.3 富编辑控件

### 16.3.1 概述

富编辑控件是一个类似于编辑框的 Windows 对象，但可以处理格式化的文本。这意味着它可以显示带有各种字符格式的文本，并可以显示具有不同对齐方式的段落。富编辑控件还可以允许用户更改字符格式并控制段落的对齐方式。

### 16.3.2 富编辑控件

要创建富编辑控件，可以使用“控件”工具栏上的“富编辑”按钮。你也可以使用 CRichEditCtrl 类以编程方式创建此控件。为此，请使用其（默认）构造函数：

```
CRichEditCtrl RichEditor;
```

声明此变量后，可以使用 CRichEditCtrl::Create() 方法定义控件的特征。其语法如下：

```
BOOL Create(DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);
```

dwStyle 参数指定要应用于控件的窗口样式。由于富编辑控件不是容器，它通常位于另一个控件（如窗体或对话框）上。因此，必须应用的主要样式是 WS_CHILD。要向用户显示控件，还应添加 WS_VISIBLE 样式。此主要样式可定义如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE;
```

虽然富编辑控件可以用作单行文本对象，但为了提高效率，你应该使其支持多行。可以通过将 Multiline 属性设置为 True 或添加 ES_MULTILINE 样式来实现。示例如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE | ES_MULTILINE;
```

一旦富编辑控件可以显示多行文本，如果文本长度超过控件可显示的范围，则应为其配备滚动条。可以通过选中“垂直滚动”复选框或将其设置为 True 来提供垂直滚动条。也可以通过添加 WS_VSCROLL 窗口样式以编程方式实现。示例如下：

```
DWORD RichStyle = WS_CHILD | WS_VISIBLE | WS_VSCROLL | ES_MULTILINE;
```

可以通过将“水平滚动”属性设置为 True 来启用水平滚动条。要以编程方式实现此功能，请添加 WS_HSCROLL 窗口样式。

如果不希望用户更改富编辑控件中的文本，可以将“只读”属性设置为 True。也可以通过添加 ES_READONLY 样式来实现此功能。

rect 参数指定控件的位置和尺寸。

pParentWnd 参数是承载富编辑控件的控件。它通常是窗体或对话框。

nID 是富编辑控件的标识符。

### 实践学习：创建富编辑应用程序

- 1. 创建一个名为 Richer 且基于 CFormView 的基于对话框的应用程序类型项目
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 Close
- 4. 在“控件”工具箱中，单击“富编辑”按钮，并从左边框绘制一个矩形，直到 Cancel 按钮的左侧

![](img/8d750926e7c1e0d6ded8725292a4384d_514_0.png)

- 5. 在“属性”窗口中，将其 ID 更改为 IDC_RICHER
- 6. 将以下属性设置为 True：Multiline、Want Return、Vertical Scroll
- 7. 向富编辑控件添加一个控件变量（类型为 CRichEditCtrl），并将其命名为 m_Richer

### 16.3.3 富编辑属性

乍一看，富编辑控件看起来像普通编辑控件。其格式化文本和段落的功能使其与众不同。要更改字母、单词或段落的外观，可以更改其大小、高度或粗细。可以通过调用 CRichEditCtrl::SetSelectionCharFormat() 方法来实现。其语法如下：

```
BOOL SetSelectionCharFormat(CHARFORMAT& cf);
```

这意味着富编辑控件依赖于 Win32 API 的 CHARFORMAT 结构来格式化文本。该结构定义如下：

```
typedef struct _charformat {
    UINT    cbSize;
    DWORD   dwMask;
    DWORD   dwEffects;
    LONG    yHeight;
    LONG    yOffset;
    COLORREF crTextColor;
    BYTE    bCharSet;
    BYTE    bPitchAndFamily;
    TCHAR   szFaceName[LF_FACESIZE];
} CHARFORMAT;
```

要格式化字符，请声明此结构的变量并获取其大小。然后初始化必要的成员变量，忽略不需要的那些。首先，使用要应用的格式类型或要执行的操作类型初始化 dwMask。可能的值如下：

| 值 | 用途 |
|---|---|
| CFM_BOLD | 将字符设置为粗体 |
| CFM_ITALIC | 将字符设置为斜体 |
| CFM_UNDERLINE | 为字符添加下划线 |
| CFM_STRIKEOUT | 为字符添加删除线 |
| CFM_SIZE | 更改字符大小 |
| CFM_CHARSET | 访问字符集 |
| CFM_COLOR | 更改文本颜色 |
| CFM_FACE | 设置字体名称 |
| CFM_OFFSET | 偏移字符 |
| CFM_PROTECTED | 保护字符 |

可以使用 dwEffects 成员变量应用实际文本格式。其可能值为：CFE_AUTOCOLOR、CFE_BOLD、CFE_ITALIC、CFE_STRIKEOUT、CFE_UNDERLINE 和 CFE_PROTECTED。可以根据需要使用按位 OR 运算符组合这些效果。例如，可以将 CFE_BOLD 和 CFE_ITALIC 组合为 CFE_BOLD | CFE_ITALIC，以使文本同时为粗体和斜体。

yHeight 变量用于设置文本的新高度。

yOffset 变量用于创建上标或下标效果。

crTextColor 变量用于设置文本颜色。

bCharSet 变量用于设置 Win32 LOGFONT 结构中定义的字符集值。

bPitchAndFamily 成员变量与 LOGFONT 结构中设置的相同。

szFaceName 变量用于指定要应用于文本的字体名称。

如果要查找应用于字符或文本的格式，请调用 CRichEditCtrl::GetSelectionCharFormat() 方法。其语法如下：

```
DWORD GetSelectionCharFormat(CHARFORMAT& cf) const;
```

此方法返回应用于字符或文本的 CHARFORMAT 结构的 dwMask 类型。

要控制富编辑控件上段落的对齐方式，可以调用 CRichEditCtrl::SetParaFormat() 方法。其语法如下：

```
BOOL SetParaFormat(PARAFORMAT& pf);
```

实际段落格式是使用 Win32 API 的 PARAFORMAT 结构设置的。它创建如下：

```
typedef struct _paraformat {
    UINT cbSize;
    DWORD dwMask;
    WORD wNumbering;
    WORD wReserved;
    LONG dxStartIndent;
    LONG dxRightIndent;
    LONG dxOffset;
    WORD wAlignment;
    SHORT cTabCount;
    LONG rgxTabs[MAX_TAB_STOPS];
} PARAFORMAT;
```

要为此结构定义必要的值，首先声明其变量并检索其大小。这是通过 cbSize 成员变量完成的。其次，使用 dwMask 成员变量指定要执行的格式。例如，要控制段落对齐方式，请使用 PFM_ALIGNMENT 初始化 dwMask。另一方面，如果要设置或删除段落上的项目符号，请使用 PFM_NUMBERING 初始化 dwMask 变量。

wNumbering 成员变量用于应用或删除段落的项目符号。

你需要使用 wReserved。因此，可以忽略它，或将其值设置为 0。

dxStartIndent、dxRightIndent 和 dxOffset 成员变量用于缩进文本。

如果已使用 PFM_ALIGNMENT 初始化 dwMask，则可以使用 wAlignment 指定段落的对齐方式。可能的值如下：


| 值 | 说明 |
| :--- | :--- |
| PFA_LEFT | 段落将左对齐 |
| PFA_CENTER | 段落将居中对齐 |
| PFA_RIGHT | 段落将右对齐 |

cTabCount 和 rgxTabs 成员变量用于控制制表符分隔。

要获取应用于段落的段落格式，可以调用 **CRichEditCtrl::GetParaFormat()** 方法。其语法是：

```
DWORD GetParaFormat(PARAFORMAT& pf) const;
```

此方法返回应用于所选段落的格式。

## 实践学习：使用富编辑属性

- 1. 添加以下 & 按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_517_0.png)

| ID | 标题 |
| :--- | :--- |
| IDC_BTN_BOLD | B |
| IDC_BTN_ITALIC | I |
| IDC_BTN_UNDERLINE | U |
| IDC_BTN_STRIKEOUT | S |
| IDC_BTN_LEFT | < |
| IDC_BTN_CENTER | = |
| IDC_BTN_RIGHT | > |
| IDC_BTN_BULLET | : |

- 2. 为每个按钮添加 BN_CLICKED 事件处理程序，并按如下方式实现事件：

```
void CRicher1Dlg::OnBnClickedBtnBold()
{
    // TODO: Add your control notification handler code here
    CHARFORMAT Cfm;

    m_Richer.GetSelectionCharFormat(Cfm);

    Cfm.cbSize = sizeof(CHARFORMAT);
    Cfm.dwMask = CFM_BOLD;
    Cfm.dwEffects ^= CFE_BOLD;

    m_Richer.SetSelectionCharFormat(Cfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnItalic()
{
    // TODO: Add your control notification handler code here
    CHARFORMAT Cfm;

    m_Richer.GetSelectionCharFormat(Cfm);

    Cfm.cbSize = sizeof(CHARFORMAT);
    Cfm.dwMask = CFM_ITALIC;
    Cfm.dwEffects ^= CFE_ITALIC;

    m_Richer.SetSelectionCharFormat(Cfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnUnderline()
{
    // TODO: Add your control notification handler code here
    CHARFORMAT Cfm;

    m_Richer.GetSelectionCharFormat(Cfm);

    Cfm.cbSize = sizeof(CHARFORMAT);
    Cfm.dwMask = CFM_UNDERLINE;
    Cfm.dwEffects ^= CFE_UNDERLINE;

    m_Richer.SetSelectionCharFormat(Cfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnStrikeout()
{
    // TODO: Add your control notification handler code here
    CHARFORMAT Cfm;

    m_Richer.GetSelectionCharFormat(Cfm);

    Cfm.cbSize = sizeof(CHARFORMAT);
    Cfm.dwMask = CFM_STRIKEOUT;
    Cfm.dwEffects ^= CFE_STRIKEOUT;

    m_Richer.SetSelectionCharFormat(Cfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnLeft()
{
    // TODO: Add your control notification handler code here
    PARAFORMAT Pfm;

    Pfm.cbSize = sizeof(PARAFORMAT);
    Pfm.dwMask = PFM_ALIGNMENT;
    Pfm.wAlignment = PFA_LEFT;

    m_Richer.SetParaFormat(Pfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnCenter()
{
    // TODO: Add your control notification handler code here
    PARAFORMAT Pfm;

    Pfm.cbSize = sizeof(PARAFORMAT);
    Pfm.dwMask = PFM_ALIGNMENT;
    Pfm.wAlignment = PFA_CENTER;

    m_Richer.SetParaFormat(Pfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnRight()
{
    // TODO: Add your control notification handler code here
    PARAFORMAT Pfm;

    Pfm.cbSize = sizeof(PARAFORMAT);
    Pfm.dwMask = PFM_ALIGNMENT;
    Pfm.wAlignment = PFA_RIGHT;

    m_Richer.SetParaFormat(Pfm);
    m_Richer.SetFocus();
}
```

```
void CRicher1Dlg::OnBnClickedBtnBullet()
{
    // TODO: Add your control notification handler code here
    PARAFORMAT Pfm;

    m_Richer.GetParaFormat(Pfm);
    Pfm.cbSize = sizeof(PARAFORMAT);
    Pfm.dwMask = PFM_NUMBERING;

    Pfm.wNumbering = PFN_BULLET;

    m_Richer.SetParaFormat(Pfm);
    m_Richer.SetFocus();
}
```

- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_520_0.png)

- 4. 返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_522_0.png)

## 第 17 章：基于轨道的控件

- 旋转按钮
- 上下控件
- 滑块控件

### 17.1 旋转按钮

### 17.1.1 概述

旋转按钮是一种配备两个相反箭头的 Windows 控件。用户一次单击其中一个箭头，以增加或减少控件的当前值。控件持有的值也称为其位置。旋转按钮的值范围从最小值到最大值。单击向上箭头时，控件的值会增加。如果用户单击并按住鼠标在向上箭头上，控件的值会不断增加，直到达到最大值并停止。当用户单击或按住鼠标在向下箭头上时，则应用相反的行为。

![](img/8d750926e7c1e0d6ded8725292a4384d_523_0.png)

由于旋转按钮仅配备箭头，因此它本身不会显示当前值。因此，此控件通常伴随另一个基于文本的控件（通常是编辑框），用于指示其位置。

![](img/8d750926e7c1e0d6ded8725292a4384d_523_1.png)

我们将创建一个带有大型静态控件和三个旋转按钮的对话框。当旋转按钮更改值时，背景颜色将发生变化：

![](img/8d750926e7c1e0d6ded8725292a4384d_523_2.png)

### 实践学习：介绍旋转按钮

- 1. 创建一个新的基于对话框的应用程序，不带“关于”框，并将其命名为 ColorPreview
- 2. 将对话框标题设置为“Color Preview”并单击“完成”
- 3. 删除 TODO 行和“确定”按钮
- 4. 将“取消”按钮的标题更改为“Close”

- 5. 在“控件”工具栏上，单击“图片”按钮并在对话框上绘制一个矩形对象

- 6. 将其 ID 更改为 IDC_PREVIEW

![](img/8d750926e7c1e0d6ded8725292a4384d_524_0.png)

- 7. 为图片对象添加一个 CStatic 控件变量，并将其命名为 m_Preview

- 8. 在 CColorPreviewDlg 类的头文件中，声明一个名为 PreviewColor 的私有 COLORREF 变量和一个名为 UpdatePreview 的 void 类型成员函数：

```
private:
    COLORREF PreviewColor;
    void UpdatePreview();
};
```

- 9. 在对话框的 OnInitDialog 事件中，按如下方式用灰色初始化 PreviewColor 变量：

```
PreviewColor = RGB(192, 192, 192);
return TRUE; // return TRUE unless you set the focus to a control
}
```

- 10. 在对话框的源文件中，按如下方式实现 UpdatePreview() 方法：

```
void CColorPreviewDlg::UpdatePreview()
{
    CClientDC dc(this); // device context for painting

    // TODO: Add your message handler code here
    CBrush BrushBG(PreviewColor);
    CRect RectPreview;

    m_Preview.GetWindowRect(&RectPreview);
    CBrush *pOldBrush = dc.SelectObject(&BrushBG);

    ScreenToClient(&RectPreview);
    dc.Rectangle(RectPreview);

    dc.SelectObject(pOldBrush);
}
```

- 11. 保存全部

- 12. 要设置预览图片的起始颜色，请访问 CColorPreviewDlg 类的 OnPaint() 事件并按如下方式更改：

```
void CColorPreviewDlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    CRect RectPreview;
    CBrush BrushGray(PreviewColor);

    m_Preview.GetWindowRect(&RectPreview);
    CBrush *pOldBrush = dc.SelectObject(&BrushGray);

    ScreenToClient(&RectPreview);
    dc.Rectangle(&RectPreview);

    dc.SelectObject(pOldBrush);

    if (IsIconic())
    {
        SendMessage(WM_ICONERASEBKGND,
            reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);

        // Center icon in client rectangle
        int cxIcon = GetSystemMetrics(SM_CXICON);
        int cyIcon = GetSystemMetrics(SM_CYICON);
        CRect rect;
        GetClientRect(&rect);
        int x = (rect.Width() - cxIcon + 1) / 2;
        int y = (rect.Height() - cyIcon + 1) / 2;

        // Draw the icon
        dc.DrawIcon(x, y, m_hIcon);
    }
    else
        CDialog::OnPaint();
}
```

- 13. 测试应用程序并返回到 MSVC

### 17.1.2 创建旋转按钮

要在设计时创建旋转按钮，可以单击“控件”工具栏上的“旋转”按钮，然后单击目标主机上的所需区域。

旋转按钮控件基于 CSpinButtonCtrl 类。因此，要以编程方式创建旋转按钮，请声明一个指向 CSpinButtonCtrl 的指针，然后调用其 Create() 方法对其进行初始化。CSpinButtonCtrl::Create() 方法的语法是：

```
BOOL Create( DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID );
```

由于旋转按钮不能作为父窗口，因此必须应用的最小样式是 WS_CHILD。如果希望控件在创建时可见，请添加 WS_VISIBLE 样式。示例如下：



BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSpinButtonCtrl *m_spinCtrl = new CSpinButtonCtrl;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE, CRect(60, 10, 80, 35), this, 0x128);

    return TRUE;  // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}

## 实践学习：创建旋转按钮

下面是我们将要设计的对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_526_0.png)

- 1. 在“控件”工具栏上，单击“编辑框”按钮 [abl]，然后在图片控件下方和对话框左侧单击
- 2. 在“控件”工具栏上，单击“旋转按钮” [spin icon]，然后在对话框上单击 IDC_EDIT1 控件右侧
- 3. 在旋转按钮仍被选中的情况下，按住 Ctrl 键不放。单击先前添加的编辑框，然后释放 Ctrl
- 4. 按 Ctrl + C 复制，按 Ctrl + V 粘贴
- 5. 将新粘贴的两个控件向右移动
- 6. 再次按 Ctrl + V 粘贴，并将新控件移动到其他控件的右侧
- 7. 使用“属性”窗口，将控件的标识符从左到右更改为 IDC_EDIT_RED、IDC_SPIN_RED、IDC_EDIT_GREEN、IDC_SPIN_GREEN、IDC_EDIT_BLUE 和 IDC_SPIN_BLUE

#### 17.1.3 旋转按钮属性

默认情况下，旋转按钮显示向上和向下指向的箭头。如果要使箭头水平方向，请将 Orientation 属性的值从 Vertical（默认值）更改为 Horizontal。如果以编程方式创建控件，请向其添加 UDS_HORZ 样式。示例如下：

```
SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_HORZ,
CRect(60, 10, 80, 35), this, 0x128);
```

我们已经提到，当用户单击或按住控件上某个箭头时，旋转按钮的值会发生变化。同样，如果要允许用户使用键盘的上下箭头键递增或递减控件的值，请在设计时将 Arrow Keys 属性设置为 True，或添加 UDS_ARROWKEYS 样式。

如前所述，旋转按钮无法向用户显示其值。如果要在控件值递增或递减时告知用户该值，可以添加另一个通常是文本的控件，例如编辑框。此控件称为旋转按钮的伙伴窗口。该控件应定位在旋转按钮的水平一侧。添加该新控件后，应让旋转按钮知道伴随控件位于哪一侧（左侧或右侧）。为此，请在 Alignment 属性中选择适当的值。

如果以编程方式创建控件，要将旋转按钮定位到伙伴窗口的左侧边缘，请添加 UDS_ALIGNLEFT 样式。另一方面，如果要将旋转按钮放在伙伴窗口的右侧，请改用 UDS_ALIGNRIGHT 样式。就像在设计时不能同时应用两种样式一样，在运行时，不要同时添加 UDS_ALIGNLEFT 和 UDS_ALIGNRIGHT 样式。

如果要让旋转按钮使用已存在且先前添加的控件作为其伙伴窗口，请将 Auto Buddy 属性设置为 True，或应用 UDS_AUTOBUDDY 样式。在这种情况下，在添加旋转按钮之前刚刚添加到主机的控件将被用作其伙伴。

在指定哪个控件将成为旋转按钮的伙伴窗口后，当用户单击按钮的箭头时，伙伴将显示其当前值。如果要确保伙伴窗口仅显示整数值（无论是十进制还是十六进制），请将 Set Buddy Integer 属性设置为 True。如果以编程方式创建控件，可以添加 UDS_SETBUDDYINT 样式：

```
SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
CRect(60, 10, 80, 35), this, 0x128);
```

当伙伴窗口显示旋转按钮的值且值超过 999 时，如果要使数字用逗号分隔，请将 No Thousands 属性设置为 True。要通过代码应用此属性，请添加 UDS_NOTHOUSANDS 样式。如果不想让千位部分用逗号分隔，请将 No Thousands 属性设置为 False 或省略 UDS_NOTHOUSANDS 样式。

假设你创建一个旋转按钮，并将其值范围指定为 3 到 22，增量为 5。当控件递增到 20 且用户单击向上箭头按钮或按下向上箭头键时，你可以决定递增应停止在 20，或回绕到 22，尽管 22 并非此场景下的有效增量值。控制此行为的能力通过将 Wrap 属性设置为 True 或添加 UDS_WRAP 样式来设置。此行为也适用于值已完全递减的情况。

## 实践学习：设计 UpDown 控件

- 1. 按如下方式安排制表符顺序：

![](img/8d750926e7c1e0d6ded8725292a4384d_528_0.png)

- 2. 单击其中一个旋转按钮将其选中。然后按住 Ctrl 键。单击其他两个旋转按钮将其选中，然后释放 Ctrl
- 3. 在“属性”窗口中，单击 Alignment 组合框的箭头并选择 Right
- 4. 选中 Auto Buddy 复选框或将其值设置为 True
- 5. 选中 Set Buddy Integer 复选框或将其值设置为 True
- 6. 测试应用程序
- 7. 关闭对话框并返回到 MSVC

#### 17.1.4 管理 UpDown 控件的方法

我们已经提到，旋转按钮基于 CSpinButtonCtrl 类。该类配备了一个默认构造函数，用于声明 CSpinButtonCtrl 变量或指针，以及用于初始化控件的 Create() 方法。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    // CSpinButtonCtrl *SpinCtrl = new CSpinButtonCtrl;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
        CRect(60, 10, 80, 35), this, 0x128);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

创建控件后，要指示哪个控件将显示旋转按钮的值，我们看到可以使用 **对齐** 或 **自动伙伴** 属性。如果在设计时未执行此操作，并且要显式指定将充当伙伴窗口的控件名称，可以调用 **CSpinButtonCtrl::SetBuddy()** 方法。其语法为：

```
CWnd* SetBuddy(CWnd* pWndBuddy);
```

*pWndBuddy* 参数是将充当伙伴的新控件。下面的示例将对话框上的现有标签（该标签作为静态文本控件创建并标识为 IDC_SPIN_BUDDY）设置为旋转按钮的伙伴窗口：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSpinButtonCtrl *pSpinCtrl = new CSpinButtonCtrl;
    CStatic *pSpinBuddy;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
                     CRect(60, 10, 80, 35), this, 0x128);

    SpinBuddy = reinterpret_cast<CStatic *>(GetDlgItem(IDC_SPIN_BUDDY));
    SpinCtrl->SetBuddy(SpinBuddy);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果伙伴窗口已设置，并且要查找执行该角色的控件，可以调用 **CSpinButtonCtrl::GetBuddy()** 方法。其语法为：

```
CWnd* GetBuddy() const;
```

此方法返回充当调用它的旋转按钮的伙伴窗口的控件的句柄。

创建旋转按钮后，应执行的最重要操作之一是指定其最小值和最大值。默认范围是 100（最小值）到 0（最大值）。这会导致旋转按钮以递减方式计数。如果不想要这种（奇怪）行为，必须显式设置较低和较高的值。

要设置旋转按钮的最小值和最大值，请调用 **CSpinButtonCtrl::SetRange()** 或 **CSpinButtonCtrl::SetRange32()** 方法。它们的语法为：

```
void SetRange(int nLower, int nUpper);
void SetRange32(int nLower, int nUpper);
```

在这两种情况下，*nLower* 参数保存最小值，*nUpper* 参数指定最大值。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{



```
CDialog::OnInitDialog();

// TODO: Add extra initialization here
CSpinButtonCtrl *pSpinCtrl = new CSpinButtonCtrl;

SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
                 CRect(60, 10, 80, 35), this, 0x128);

SpinCtrl->SetRange(-12, 1244);

return TRUE;  // return TRUE unless you set the focus to a control
              // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果控件已存在，并且您想获取其最小值和最大值，请调用 **CSpinButtonCtrl::GetRange()** 或 **CSpinButtonCtrl::GetRange32()** 方法。可能使用的语法如下：

```
DWORD GetRange() const;
void GetRange(int &lower, int &upper) const;
void GetRange32(int &lower, int &upper) const;
```

根据旋转按钮可处理的值范围，用户可以递增和递减控件的值。默认情况下，值通过加 1 递增，通过加 -1 递减当前值。如果您想以不同的值递增和递减，您有两个主要选项。您可以编写例程来处理此问题，或调用 **CSpinButtonCtrl::SetAccel()** 方法。其语法是：

```
BOOL SetAccel(int nAccel, UDACCEL * pAccel);
```

**SetAccel()** 方法将 UDACCEL 值及其大小作为参数。UDACCEL 类定义如下：

```
typedef struct {
    UINT nSec;
    UINT nInc;
} UDACCEL, FAR *LPUDACCEL;
```

nSec 成员变量是一个半定时器，以指定的秒速率滴答。该结构的 nInc 成员变量定义在 nSec 值过去后要应用的增量值。

SetAccel() 方法的 nAccel 参数是 UDACCEL 类的大小。

在以下示例中，向对话框添加了一个旋转按钮，并为其添加了名为 m_Spin 的控件变量。当用户单击箭头按钮或按下箭头键时，旋转按钮的值将递增 5：

```
BOOL CDlgSpin::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    UDACCEL udAccel;

    int SizeOfAccel = sizeof(UDACCEL);
    udAccel.nSec = 100;
    udAccel.nInc = 5;
    m_Spin.SetAccel(SizeOfAccel, &udAccel);
    m_Spin.SetRange(12, 168);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果已创建旋转按钮，要查找其增量值，可以调用 **CSpinButtonCtrl::GetAccel()** 方法。其语法是：

```
UINT GetAccel(int nAccel, UDACCEL* pAccel) const;
```

通常，旋转按钮的值为十进制整数。或者，如果您希望值以十六进制格式给出，请相应设置范围并调用 **CSpinButtonCtrl::SetBase()** 方法。其语法是：

```
int SetBase (int nBase);
```

使用此方法，如果您希望值为十进制，请将 nBase 参数传递为 10。如果您希望十六进制值，请将参数传递为 16。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();
    // TODO: Add extra initialization here
    CSpinButtonCtrl *pSpinCtrl = new CSpinButtonCtrl;
    CStatic *pSpinBuddy;
    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
    CRect(60, 10, 80, 35), this, 0x128);
    SpinCtrl->SetRange(0x04, 0xFF06);
    SpinCtrl->SetBase(16);
    SpinBuddy = reinterpret_cast<CStatic *>(GetDlgItem(IDC_SPIN_BUDDY));
    SpinCtrl->SetBuddy(SpinBuddy);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_531_0.png)

要查找旋转按钮用于其值的当前基数（十进制或十六进制），请调用 **CSpinButtonCtrl::GetBase()** 方法。其语法：

```
UINT GetBase() const;
```

一旦旋转按钮准备好保存值，其默认值即为使用 `SetRange()` 或 `SetRange32()` 方法指定的最小值。例如，如果您创建一个可保存 15 到 62 之间值的旋转按钮，当控件在启动时显示时，它将假设值为 15。旋转按钮保存的值称为其位置。如果您希望控件具有不同于最小值的值，即保存不同的位置，请调用 `CSpinButtonCtrl::SetPos()` 方法。其语法：

```
int SetPos(int nPos);
```

此方法将旋转按钮的新值作为参数。该值必须在使用 `SetRange()` 或 `SetRange32()` 方法设置的范围内。示例如下：

```
BOOL CSpinDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSpinButtonCtrl *pSpinCtrl = new CSpinButtonCtrl;
    CStatic *pSpinBuddy;

    SpinCtrl->Create(WS_CHILD | WS_VISIBLE | UDS_SETBUDDYINT,
                     CRect(60, 10, 80, 35), this, 0x128);

    SpinCtrl->SetRange(4, 64);
    SpinCtrl->SetBase(10);

    SpinCtrl->SetPos(36);

    SpinBuddy = reinterpret_cast<CStatic *>(GetDlgItem(IDC_SPIN_BUDDY));
    SpinCtrl->SetBuddy(pSpinBuddy);
    SpinBuddy->SetWindowText("4");

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

要探索旋转按钮，用户单击其箭头按钮之一或按下箭头键以增加或减少控件的值。旋转按钮提供的唯一实际内容是它持有的值。由您决定如何处理此类值。这意味着，您需要定期检索控件的当前值并按需处理。要获取旋转按钮的位置，请调用 `CSpinButtonCtrl::GetPos()` 方法。其语法是：

```
int GetPos() const;
```

此方法返回调用方法时旋转按钮的值。

## 实践学习：使用旋转按钮

- 1. 如果您使用的是 MSVC 6，请按 Ctrl + W 访问类向导。单击“成员变量”属性页。单击 IDC_SPIN_RED，然后单击“添加变量...”。如果您使用的是 MSVC 7，在对话框上，右键单击最左侧的旋转按钮，然后单击“添加变量...”

- 2. 将变量名设置为 m_SpinRed

![](img/8d750926e7c1e0d6ded8725292a4384d_533_0.png)

- 3. 单击“确定”或“完成”

- 4. 同样，为 IDC_SPIN_GREEN 控件添加名为 m_SpinGreen 的控件变量，并为 IDC_SPIN_BLUE 控件添加名为 m_SpinBlue 的控件变量

- 5. 对于 MSVC 6，单击“消息映射”属性页。在“成员函数”列表框中，单击 OnInitDialog，然后单击“编辑代码”

在 CColorPreviewDlg 类的 OnInitDialog 事件中，将旋转按钮的范围设置为 (0, 255)，并将其初始值设置为 192

```
BOOL CColorPreviewDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);        // Set big icon
    SetIcon(m_hIcon, FALSE);       // Set small icon

    // TODO: Add extra initialization here
    m_SpinRed.SetRange(0, 255);
    m_SpinGreen.SetRange(0, 255);
    m_SpinBlue.SetRange(0, 255);

    m_SpinRed.SetPos(192);
    m_SpinGreen.SetPos(192);
    m_SpinBlue.SetPos(192);

    PreviewColor = RGB(192, 192, 192);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 6. 执行应用程序。测试旋转按钮并确保其正常工作。然后关闭对话框并返回 MSVC

## 17.1.5 旋转按钮事件

当用户单击旋转按钮的箭头按钮之一，或在控件获得焦点时按下向上或向下箭头键时，操作系统会向旋转按钮的父窗口发送 UDN_DELTAPOS 消息，通知该父窗口控件的位置（值）即将更改。UDN_DELTAPOS 消息触发的事件语法是：

```
OnDeltaPosSpin(NMHDR* pNMHDR, LRESULT* pResult)
```

由于此事件在旋转按钮的值更改之前触发，您可以使用它来检查、验证、允许或拒绝更改。第一个参数 pNMHDR 是 NMHDR 结构值。NMHDR 结构有时用于携带有关消息的信息。其定义如下：

```
typedef struct tagNMHDR {
    HWND hwndFrom;
    UINT idFrom;
    UINT code;
} NMHDR;
```

hwndFrom 成员变量是发送消息的窗口的句柄。idFrom 是发送消息的控件的标识符。code 成员是实际的通知代码。

在实现 UDN_DELTAPOS 消息的事件时，Visual C++ 不使用 NMHDR 参数的值，而是擅自将 pNMHDR 指针强制转换为 NM_UPDOWN 的指针。因此，提供给您的事件如下所示：

```
void CDlgSpin::OnDeltaPosSpinNew(NMHDR* pNMHDR, LRESULT* pResult)
{
    NM_UPDOWN* pNmUpDown = (NM_UPDOWN*)pNMHDR;
    // TODO: Add your control notification handler code here
    *pResult = 0;
}
```

NM_UPDOWN 结构定义如下：

```
typedef struct tag_NM_UPDOWN {
    NMHDR hdr;
    int iPos;
    int iDelta;
} NMUPDOWN, FAR*LPNMUPDOWN;
```

此结构专门用于携带通知信息，即旋转按钮的信息。NM_UPDOWN 结构的第一个成员变量 hdr 是 NMHDR。hdr 本身携带有关正在发送的消息的其他信息，如上所述。iPos 成员变量是旋转按钮当前位置的值。iDelta 成员是将对旋转按钮执行的预期更改。

## 实践学习：使用旋转按钮事件

- 1. 如果您使用的是 MSVC 6，请显示类向导和“消息映射”属性页。单击 IDC_SPIN_RED。在“消息”列表中，双击 UDN_DELTAPOS。





接受建议的函数名称并单击 OK。然后单击 Edit Code...

如果你使用的是 MSVC 7，请单击对话框中最左侧的旋转按钮，在“属性”窗口中单击“控件事件”按钮 ![](image) 单击 UDN_DELTAPOS 组合框的箭头并选择列表中的唯一项

- 2. 按如下方式实现事件：

```cpp
void CColorPreviewDlg::OnDeltaposSpinRed(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

- 3. 以同样的方式，为 IDC_SPIN_GREEN 和 IDC_SPIN_BLUE 控件添加 UDN_DELTAPOS 事件，并按如下方式实现：

```cpp
void CColorPreviewDlg::OnDeltaposSpinGreen(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

```cpp
void CColorPreviewDlg::OnDeltaposSpinBlue(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    int RColor = m_SpinRed.GetPos();
    int GColor = m_SpinGreen.GetPos();
    int BColor = m_SpinBlue.GetPos();

    PreviewColor = RGB(RColor, GColor, BColor);
    UpdatePreview();

    *pResult = 0;
}
```

- 4. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_536_0.png)

- 5. 测试旋转按钮后，关闭对话框并返回到 MSVC

- 6. 现在我们将实现一个利用 UDN_DELTAPOS 消息的 pNMHDR 参数的练习。创建一个名为 SpinEvent 的新基于对话框的应用程序，不包含关于框

- 7. 删除 TODO 行

- 8. 将 Cancel 按钮的标题更改为 Close

- 9. 在对话框左上部分添加一个编辑框控件 ![ab|] 并将其 ID 更改为 IDC_EDIT

- 10. 在编辑框右侧添加一个旋转按钮 ![spin icon] 并仅将其 ID 更改为 IDC_SPIN

![](img/8d750926e7c1e0d6ded8725292a4384d_536_1.png)

- 11. 为编辑框添加一个控件变量并将其命名为 m_Edit

- 12. 为旋转按钮添加一个控件变量并将其命名为 m_Spin

- 13. 与前一个练习中所做的一样，为旋转按钮触发 UDN_DELTAPOS 事件。

- 14. 更改对话框的 OnInitDialog 事件，并按如下方式实现 UDN_DELTAPOS 消息的事件：

```cpp
BOOL CSpinEventDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    m_Spin.SetRange(12, 185);
    m_Edit.SetWindowText("26");
    return TRUE; // return TRUE unless you set the focus to a control
}
```

```cpp
void CSpinEventDlg::OnDeltaposSpin(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMUPDOWN pNMUpDown = reinterpret_cast<LPNMUPDOWN>(pNMHDR);
    // TODO: Add your control notification handler code here
    // Declare a pointer to a CSpinButtonCtrl;
    CSpinButtonCtrl *pSpinner;
    // Get a pointer to our spin button
    pSpinner = reinterpret_cast<CSpinButtonCtrl *>(GetDlgItem(IDC_SPIN));
    // Found out if it is our spin button that sent the message
    // This conditional statement appears useless but so what?
    if( pNMHDR->hwndFrom == pSpinner->m_hWnd )
    {
        // Get the current value of the spin button
        int CurPos = pNMUpDown->iPos;
        // Convert the value to a string
        char StrPos[20];
        sprintf(StrPos, "%d", CurPos);
        // Display the value into the accompanying edit box
        m_Edit.SetWindowText(StrPos);
    }
    *pResult = 0;
}
```

- 15. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_537_0.png)

- 16. 关闭它并返回到 MSVC

### 17.2 上下旋转控件

### 17.2.1 概述

除了旋转按钮之外，Visual C++ 还附带一个提供相同功能的 ActiveX 控件。要使用此对象，可以从“插入 ActiveX 控件”对话框中添加它，其名为 Microsoft 上下旋转控件。如果提供了两个版本，应选择最新版本，通常版本号较高。

Microsoft 上下旋转控件本质上只是一个旋转按钮，但具有真正的可视访问性和快速应用开发 (RAD) 概念。与旋转按钮一样，它配备了两个按钮。每个按钮都有一个显示箭头的小图片（位图）。

我们即将开发的应用程序是为一家 CD 制作小型企业设计的。该公司为自我推广的音乐家和希望销售自己 CD 的小型企业制作光盘。在接收新 CD 订单时，公司收费：

- 每张 CD 20 美元，如果客户订购少于 20 个单位
- 每张 CD 15 美元，如果客户订购最多 50 个单位
- 每张 CD 12 美元，如果客户订购最多 100 个单位
- 每张 CD 8 美元，如果客户订购最多 500 个单位
- 每张 CD 5 美元，适用于超过 500 个单位的任何订单

### 实践学习：使用上下旋转控件

- 1. 创建一个名为 CDPublisher 的新基于对话框的应用程序，并将其标题设置为 Compact Disc Publisher
- 2. 删除 TODO 行和 OK 按钮
- 3. 将 Cancel 按钮的标题更改为 Close
- 4. 向对话框添加一个图片控件。将其 Color 属性设置为 Etched 并选中 Modal Frame 复选框

![](img/8d750926e7c1e0d6ded8725292a4384d_538_0.png)

从左到右的编辑框名称分别为 IDC_EDIT_QTY、IDC_UNITPRICE 和 IDC_TOTALPRICE

- 6. 为 IDC_EDIT_QTY 控件添加一个 CString 变量并将其命名为 m_EditQuantity
- 7. 为 IDC_UNITPRICE 控件添加一个 CString 变量并将其命名为 m_UnitPrice
- 8. 为 IDC_TOTALPRICE 控件添加一个 CString 变量并将其命名为 m_TotalPrice
- 9. 访问 CCDPublisherDlg 类的源代码，并在其构造函数中将编辑框初始化为 1 或 $20.00

```cpp
CCDPublisherDlg::CCDPublisherDlg(CWnd* pParent /*=NULL*/)
: CDialog(CCDPublisherDlg::IDD, pParent)
{
//(AFX_DATA_INIT(CCDPublisherDlg)
m_EditQuantity = _T("");
m_UnitPrice = _T("$20.00");
m_TotalPrice = _T("$20.00");
//)AFX_DATA_INIT
// Note that LoadIcon does not require a subsequent DestroyIcon in Win32
m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}
```

- 10. 全部保存

### 17.2.2 使用上下旋转控件

要向应用程序提供上下旋转控件，请显示“插入 ActiveX 控件”对话框，选择 Microsoft 上下旋转控件 6.0 并单击 OK。如果你计划在代码中引用该控件，可以为其添加变量。执行此操作时，Visual C++ 将创建甚至实现其类，提供其所有代码（头文件和源文件）。你随后会发现，上下旋转控件基于 CUpDown 类，而 CUpDown 类本身基于 CWnd，因此使用 CWnd 属性和方法非常方便。

与旋转按钮一样，上下旋转控件无法向用户显示其值。如果你希望有一个伴随控件来扮演该角色，应将新的上下旋转控件放置在文本型控件（例如编辑框）旁边。你可以选择将上下旋转控件定位在伙伴控件的左侧或右侧。

将上下旋转控件放置在父窗口上后，默认情况下，其箭头按钮向上和向下指。如果你希望箭头向左和向右指，请更改 Orientation 属性的值。

为了更轻松地配置上下旋转控件，你可以以可视方式设置其范围值。最小值使用 Min 编辑框设置，最大值在 Max 编辑框上设置。要以编程方式更改最小值，请调用 SetMin() 方法。同样，最大值可以通过调用 SetMax() 方法更改。示例如下：

```cpp
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
}
```

要获取上下旋转控件的最小值，请调用 GetMin() 方法。要获取上下旋转控件的最大值，请调用 GetMax() 方法。

设置最小值和最大值后，你可以指定应用程序启动时上下旋转控件将保持的初始值。此值使用 Value 编辑框设置，且必须在 (Min, Max) 范围内。要通过代码更改值，请调用 SetValue() 方法并传递所需但有效的值。示例如下：

```cpp
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
```





```
m_UpDown.SetValue(88);
}
```

要获取 UpDown 控件的值，请调用其 GetValue() 方法。

使用 UpDown 控件时，单击其按钮之一，其值将增加或减少 1。如果需要不同的增量值，请使用 Increment 编辑框进行指定。

![](img/8d750926e7c1e0d6ded8725292a4384d_540_0.png)

要以编程方式设置增量值，请调用 SetIncrement() 方法。示例如下：

```
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
    m_UpDown.SetValue(88);
    m_UpDown.SetIncrement(5);
}
```

要了解 UpDown 控件正在使用的增量值，请调用其 GetIncrement() 方法。

## 实践学习：使用 UpDown 控件

- 1. 在对话框中间右键单击，然后单击“插入 ActiveX 控件”

![](img/8d750926e7c1e0d6ded8725292a4384d_541_0.png)

- 2. 单击“确定”

- 3. 将新控件定位到“Number of CDs”编辑框的右侧并调整其大小：

![](img/8d750926e7c1e0d6ded8725292a4384d_541_1.png)

- 4. 使用“属性”窗口，将其 ID 更改为 IDC_QUANTITY

- 5. 将 Min 编辑框的值设置为 1，将 Max 编辑框的值设置为 5000

- 6. 向 UpDown 控件添加变量。您可能会收到一个消息框，通知您需要将控件插入到项目中：

![](img/8d750926e7c1e0d6ded8725292a4384d_541_2.png)

单击“确定”。

![](img/8d750926e7c1e0d6ded8725292a4384d_542_0.png)

再次单击“确定”

将变量名设置为 m_Quantity

![](img/8d750926e7c1e0d6ded8725292a4384d_542_1.png)

- 7. 单击两次“确定”

- 8. 在“类视图”中，展开 CUpDown 并双击它以显示其源代码

## 17.2.3 UpDown 控件事件

UpDown 控件区分其按钮组件。例如，当用户单击向上箭头按钮时，控件会触发 UpClick() 事件。另一方面，当用户单击向下箭头按钮时，控件会发送 DownClick() 事件。这些事件允许您（如果需要）分别处理每个事件。

如果您更关心 UpDown 控件的值，当用户单击其任一按钮时，控件的值会发生变化。一旦控件的值被修改，它就会触发 Change() 事件。

UpDown 控件提供与鼠标相关的附加事件。当鼠标移过此控件时，会触发 MouseMove() 事件。如果用户在控件上按下鼠标按钮，会触发 MouseDown() 事件。当用户释放鼠标按钮时，会触发 MouseUp() 事件。

## 实践学习：配置 UpDown 控件

- 1. 如果您使用的是 MSVC 6，请显示 ClassWizard 和“消息映射”属性页。单击 IDC_QUANTITY。在“消息”部分，双击 Change，单击“确定”，然后单击“编辑代码”。如果您使用的是 MSVC 7，请显示对话框并单击 UpDown 控件。在“属性”窗口中，单击“控件事件”按钮 ![icon]，单击 Change 组合框的箭头，然后选择列表中的唯一项。

- 2. 按如下方式实现该事件：

```
void CCDPublisherDlg::OnChangeQuantity()
{
    // TODO: Add your control notification handler code here
    int Quantity;
    double UnitPrice, TotalPrice;

    Quantity = m_Quantity.GetValue();

    if( Quantity < 20 )
        UnitPrice = 20;
    else if( Quantity < 50 )
        UnitPrice = 15;
    else if( Quantity < 100 )
        UnitPrice = 12;
    else if( Quantity < 500 )
        UnitPrice = 8;
    else
        UnitPrice = 5;

    TotalPrice = Quantity * UnitPrice;

    m_EditQuantity.Format("%d", Quantity);
    m_UnitPrice.Format("$%2.f", UnitPrice);
    m_TotalPrice.Format("$%2.f", TotalPrice);

    UpdateData(FALSE);
}
```

- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_544_0.png)

- 4. 关闭它并返回到 MSVC

### 17.3 滑块控件

### 17.3.1 概述

滑块是一种 Windows 控件，配备一个小条（也称为拇指），沿可见线滑动。滑块有两种类型：水平和垂直。

![](img/8d750926e7c1e0d6ded8725292a4384d_544_1.png)

要使用滑块控件，用户可以向两个方向之一拖动拇指。如果滑块是水平的，用户可以将拇指向左或向右拖动。垂直滑块的拇指可以向上或向下拖动。这会改变拇指的位置。用户还可以单击线上的所需位置，将拇指放置在所需位置。或者，当滑块获得焦点时，用户还可以使用键盘的方向键移动拇指。

滑块配置了一组从最小值到最大值的值。因此，用户可以在该范围内进行选择。可选地，滑块可以配备称为刻度的小指示器：

![](img/8d750926e7c1e0d6ded8725292a4384d_545_0.png)

刻度可以直观地引导用户了解拇指标记的可用位置。滑块可用于让用户指定符合范围的值。当配备刻度时，滑块可用于控制用户在范围内可以选择的精确值，防止用户设置任意所需值。

## 实践学习：介绍滑块

- 1. 启动一个名为 CarInventory1 的新基于对话框的应用程序，不带 About Box，并将对话框标题设置为 Car Inventory

- 2. 按如下方式重新设计 IDR_MAINFRAME 图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_545_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_545_2.png)

- 3. 删除 TODO 行和“确定”按钮

- 4. 将“取消”按钮的标题更改为“关闭”

- 5. 将“关闭”按钮移动到对话框的右下角部分

- 6. 在主菜单上，单击“插入” -> “资源”或“项目” -> “添加资源...”

- 7. 在“添加资源”对话框中，单击“导入...”

- 8. 从随本书附带的资源中，找到 Cars 文件夹，单击 Civic，然后单击“打开”

- 9. 将新位图的 ID 更改为 IDB_CIVIC

- 10. 以同样的方式，导入 Elantra、Escape、Escort、Focus、GrandMarquis、Mystique、Navigator、Sentra 和 Sepia

- 11. 分别将它们的 ID 更改为 IDB_ELANTRA、IDB_ESCAPE、IDB_ESCORT、IDB_FOCUS、IDB_MARQUIS、IDB_MYSTIQUE、IDB_NAVIGATOR、IDB_SENTRA 和 IDB_SEPHIA

- 12. 在对话框中间侧添加一个“图片”控件，并将其 ID 更改为 IDC_PREVIEW

- 13. 将其类型设置为 Bitmap，并将其位图设置为 IDB_CIVIC

- 14. 为图片控件添加控件变量，并将其命名为 m_Picture

- 15. 按如下方式完成对话框设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_546_0.png)

- 16. 从上到下将编辑框的 ID 设置为 IDC_MAKE、IDC_MODEL、IDC_YEAR 和 IDC_DOORS

- 17. 为每个编辑框添加一个值控件，并分别将其命名为 m_Make、m_Model、m_Year 和 m_Doors

- 18. 为了存储对话框上控件的值，在对话框的头文件中，创建一个名为 CListOfCars 的结构体，并在对话框类中为其声明一个私有数组，如下所示：

```
// CarInventory1Dlg.h : header file
//
#pragma once
// A class for each car
struct CListOfCars
{
    CString Make;
    CString Model;
    UINT CarYear;
    UINT Doors;
    UINT CarPicture;
};
// CCarInventory1Dlg dialog
class CCarInventory1Dlg : public CDialog
{
// Construction
public:
    CCarInventory1Dlg(CWnd* pParent = NULL);   // standard constructor
// Dialog Data
enum { IDD = IDD_CARINVENTORY1_DIALOG };

protected:
virtual void DoDataExchange(CDataExchange* pDX); // DDX/DDV support
// Implementation
protected:
HICON m_hIcon;
// Generated message map functions
virtual BOOL OnInitDialog();
afx_msg void OnPaint();
afx_msg HCURSOR OnQueryDragIcon();
DECLARE_MESSAGE_MAP()
private:
CListOfCars Car[10];
};
```

- 19. 要初始化数组，请在 OnInitDialog 事件中键入以下内容：

```
BOOL CCarInventory1Dlg::OnInitDialog()
{
CDialog::OnInitDialog();

// Set the icon for this dialog. The framework does this automatically
// when the application's main window is not a dialog
SetIcon(m_hIcon, TRUE); // Set big icon
SetIcon(m_hIcon, FALSE); // Set small icon

// TODO: Add extra initialization here
Car[0].Make = "Honda";
Car[0].Model = "Civic";
Car[0].CarYear = 1998;
Car[0].Doors = 4;
Car[0].CarPicture = IDB_CIVIC;

Car[1].Make = "Hyundai";
Car[1].Model = "Elantra";
Car[1].CarYear = 1996;
Car[1].Doors = 4;
Car[1].CarPicture = IDB_ELANTRA;

Car[2].Make = "Ford";
Car[2].Model = "Escape";
Car[2].CarYear = 2003;
Car[2].Doors = 5;
Car[2].CarPicture = IDB_ESCAPE;

Car[3].Make = "Ford";
Car[3].Model = "Escort";
Car[3].CarYear = 1997;
Car[3].Doors = 2;
Car[3].CarPicture = IDB_ESCORT;

Car[4].Make = "Mercury";
Car[4].Model = "Grand Marquis";
Car[4].CarYear = 2001;
Car[4].Doors = 4;
```





```
Car[4].CarPicture = IDB_MARQUIS;

Car[5].Make = "Mercury";
Car[5].Model = "Mystique";
Car[5].CarYear = 2000;
Car[5].Doors = 4;
Car[5].CarPicture = IDB_MYSTIQUE;

Car[6].Make = "Lincoln";
Car[6].Model = "Navigator";
Car[6].CarYear = 2003;
Car[6].Doors = 5;
Car[6].CarPicture = IDB_NAVIGATOR;

Car[7].Make = "Nissan";
Car[7].Model = "Sentra";
Car[7].CarYear = 1997;
Car[7].Doors = 2;
Car[7].CarPicture = IDB_SENTRA;

Car[8].Make = "Ford";
Car[8].Model = "Focus";
Car[8].CarYear = 2002;
Car[8].Doors = 4;
Car[8].CarPicture = IDB_FOCUS;

Car[9].Make = "Kia";
Car[9].Model = "Sephia";
Car[9].CarYear = 2003;
Car[9].Doors = 4;
Car[9].CarPicture = IDB_SEPHIA;

return TRUE; // return TRUE unless you set the focus to a control
}
```

- 20. 若要在对话框中显示默认值，请在其 OnPaint() 事件上键入以下内容：

```
void CCcarInventory1Dlg::OnPaint()
{
    CBitmap Bmp;

    Bmp.LoadBitmap(Car[0].CarPicture);

    m_Make.Format("%s", Car[0].Make);
    m_Model.Format("%s", Car[0].Model);
    m_Year.Format("%d", Car[0].CarYear);
    m_Doors.Format("%d", Car[0].Doors);
    m_Picture.SetBitmap(Bmp);
    UpdateData(FALSE);

    if (IsIconic())
    {
        ...
    }
}
```

- 21. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_549_0.png)

- 22. 关闭它并返回到 MSVC

#### 17.3.2 滑块创建

要向应用程序提供滑块，请从“控件”工具箱中单击“滑块”按钮，然后单击对话框或窗体上的所需区域。

要以编程方式创建滑块，请使用 new 运算符声明指向 CSliderCtrl 的指针。要初始化控件，请调用其 Create() 方法。示例如下：

```
BOOL CDlgSlide::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here
	CSliderCtrl *TrackBar = new CSliderCtrl;

	TrackBar->Create(WS_CHILD | WS_VISIBLE,
		CRect(15, 20, 222, 50), this, 0x14);

	return TRUE; // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

## 实践学习：创建滑块

- 1. 在“控件”工具栏上，单击“滑块”按钮，然后单击对话框左下角区域

![](img/8d750926e7c1e0d6ded8725292a4384d_550_0.png)

- 2. 保存全部

#### 17.3.3 滑块属性

在窗体或其他宿主上放置滑块控件后，默认情况下它为水平位置。如果要垂直滑块，请更改 Orientation 属性的值。如果动态创建控件，其默认方向为水平，样式为 TBS_HORZ。如果要垂直滑块，请应用 TBS_VERT 样式：

```
BOOL CDlgSlide::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CSliderCtrl *Taskbar = new CSliderCtrl;

    Taskbar->Create(WS_CHILD | WS_VISIBLE | TBS_VERT,
                    CRect(20, 20, 50, 250), this, 0x14);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

新滑块显示为一条水平或垂直的线，引导用户滑动拇指。沿线滑动拇指时，用户只能设置拇指所在位置的值。或者，如果要让用户能够选择一组值而不仅仅是一个值，在设计时，可以将 Enable Selection 属性设置为 True。这相当于添加 TBS_ENABLESELECTION 样式。配备此样式的滑块在滑块主体中显示一个 3D“整体”：

![](img/8d750926e7c1e0d6ded8725292a4384d_550_1.png)

选择区域允许用户选择一组值。

滑块的拇指可以呈现三种形状之一。默认情况下，它显示为矩形框。或者，可以将其较短的边框之一转换为箭头形状。拇指的形状在设计时由 Point 属性控制。其默认值为 Both，这使其呈矩形形状。通过省略或添加 TBS_BOTH 值可以获得相同的形状。

对于水平滑块，可以通过将 Point 属性更改为 TopLeft 来使拇指的箭头指向左侧。如果滑块为水平，此 Point 值会使拇指箭头朝上：

![](img/8d750926e7c1e0d6ded8725292a4384d_551_0.png)

要使动态创建的水平滑块的拇指向上，请添加 TBS_TOP。如果滑块是垂直的，要使其拇指指向左侧，请向其添加 TBS_LEFT 样式。

如果要使水平滑块的拇指向下，请将 Point 属性设置为 Bottom/Right。此相同值会使垂直滑块的拇指指向右侧：

![](img/8d750926e7c1e0d6ded8725292a4384d_551_1.png)

要以编程方式创建的水平滑块使拇指向上，请添加 TBS_BOTTOM。要使垂直滑块的拇指指向右侧，请向其添加 TBS_RIGHT。

如果要通过控件上的刻度引导用户，在设计时，请将 Tick Marks 属性设置为 True。如果动态创建滑块并希望其显示刻度，只需添加 TBS_VERT 或 TBS_HORZ 样式之一即可使滑块配备刻度。如果根本不想显示刻度，在设计时，请清除 Tick Marks 属性或将其值设置为 False。

刻度位于拇指指向的一侧。如果滑块使用 Point 属性的 Both 值或 TBS_BOTH 样式创建，则刻度将出现在拇指的两侧。

滑块的拇指用于在一个最小值到另一个最小值之间滚动。这些极值范围可以按固定增量划分，以进一步引导用户进行值选择。要显示这些增量的设置位置，在设计时，请将 Auto Ticks 属性设置为 True 或添加 TBS_AUTOTICKS 样式：

![](img/8d750926e7c1e0d6ded8725292a4384d_552_0.png)

## 实践学习：设计轨迹栏

- 1. 在对话框中选中滑块控件后，在“属性”窗口中，将其 ID 更改为 IDC_SLIDER
- 2. 选中其 Auto Ticks 复选框或将其设置为 True
- 3. 选中其 Tick Marks 复选框或将其设置为 True
- 4. 将其 Point 属性设置为 Top/Left

![](img/8d750926e7c1e0d6ded8725292a4384d_552_1.png)

- 5. 将滑块控件的 Tooltips 属性设置为 True
- 6. 为滑块添加控件变量并将其命名为 m_CarSlider
- 7. 测试应用程序并返回到 MSVC

#### 17.3.4 滑块方法

如前所述，滑块控件基于 **CSliderCtrl** 类。因此，我们可以通过声明指向 **CSliderCtrl** 的指针并调用其 **Create()** 方法来动态创建滑块以初始化它。一旦滑块已设计并获得所需样式，就可以以编程方式使用它并向用户提供必要的反馈。

滑块是一个控件，它提供一组值，用户可以使用控件的拇指或单击滑块线在其中导航。通常，您可能需要在控件上配置的第一个方面是指定其限制值。要指定滑块控件的最小值，可以调用 **CSliderCtrl::SetRangeMin()** 方法。其语法是：

```
void SetRangeMin(int nMin, BOOL bRedraw = FALSE);
```

nMin 值是滑块可以假设的新最小值。设置新值后，控件通常会重新绘制。如果不希望控件重新绘制，请传递值为 **FALSE** 的第二个参数。如果控件的最低值已设置且想要知道该值，可以调用 **CSliderCtrl::GetRangeMin()** 方法。其语法是：

```
int GetRangeMin() const;
```

此方法仅返回当用户将拇指拖动到最左侧或最底部时，滑块可以假设的最低值。

要设置滑块控件的最大值，可以调用 **CSliderCtrl::SetRangeMax()** 方法。其语法是：

```
void SetRangeMax(int nMax, BOOL bRedraw = FALSE);
```

nMax 参数保存控件的新最大值。示例如下：

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRangeMin(0);
    m_Slider.SetRangeMax(50);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果控件的最大值之前已设置，可以通过调用 **CSliderCtrl::GetRangeMax()** 方法来查找它。其语法是：

```
int GetRangeMax() const;
```

此方法返回滑块控件可以具有的最高值。

要用一行代码设置滑块的最小值和最大值，可以调用 **CSliderCtrl::SetRange()** 方法。其语法是：



```
void SetRange(int nMin, int nMax, BOOL bRedraw = FALSE);
```

nMin 和 nMax 参数分别保存控件的最小值和最高值。示例如下：

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果控件已正常工作，且你想了解其限制值，可以调用 CSliderCtrl::GetRange() 方法，其语法为：

```
void GetRange(int& nMin, int& nMax) const;
```

该方法返回两个值，即最小值（作为 nMin）和最高值（作为 nMax）。

设置最小值和最高值后，用户可以滑动滑块把手来选择一个值或一个范围。这个值是你最关心的。在滑动滑块把手时，滑块的值称为其位置。在启动时或任何时候，你都可以为滑块把手设置特定位置。这可以通过调用 CSliderCtrl::SetPos() 方法来完成。其语法为：

```
void SetPos(int nPos);
```

nPos 参数保存滑块的新位置。示例如下：

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);
    m_Slider.SetPos(32);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

使用 SetPos() 方法指定的值应在 SetRange() 方法的 nMax – nMin 范围内。如果该值可能超出有效范围，可以调用 CSliderCtrl::VerifyPos() 方法进行检查。其语法为：

```
void VerifyPos();
```

当滑块把手的位置发生变化且你想了解其值时，请调用 CSliderCtrl::GetPos() 方法，其语法为：

```
int GetPos() const;
```

如果滑块控件被指定为允许用户选择一个范围，你可以随时通过调用 **CSliderCtrl::SetSelection()** 方法来定义自己的选定范围。其语法为：

```
void SetSelection(int nMin, int nMax);
```

调用此方法时，请确保指定的 nMin 和 nMax 值满足：nMin 大于滑块的最小值，且 nMax 小于滑块的最高可能值。此外，nMin 的值必须小于 nMax 的值。此关系可说明如下：

Minimum <= nMin < nMax <= Maximum

示例如下：

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Slider.SetRange(0, 50);
    m_Slider.SetPos(32);
    m_Slider.SetSelection(22, 42);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_555_0.png)

如果对滑块执行了选定范围操作，且你想获取选定范围的最小值和最高值，可以调用 **CSliderCtrl::GetSelection()** 方法，其语法为：

```
void GetSelection(int& nMin, int& nMax) const;
```

该方法返回两个值，最小值作为 nMin，最高值作为 nMax。

如果滑块控件配置为显示刻度，可以通过调用 **CSliderCtrl::SetTicFreq()** 方法来指定其频率。其语法为：

```
void SetTicFreq(int nFreq);
```

## 实践学习：使用轨迹栏事件

- 1. 在对话框类的 OnInitDialog 事件中，将滑块的值范围设置为 0 到 9，并将其刻度频率设置为：

```
m_CarSlider.SetRange(1, 10);
m_CarSlider.SetTicFreq(1);

} return TRUE; // return TRUE unless you set the focus to a control
```

- 2. 测试应用程序并返回到 MSVC

#### 17.3.5 滑块事件

滑块控件本身可以发送三个通知消息：

- 当滑块内存耗尽且无法完成任务时，会发送 NM_OUTOFMEMORY 消息
- 当用户在滑块上释放鼠标时，会发送 NM_RELEASECAPTURE 消息
- 如果你想在滑块上绘制某些内容，或想要自定义滑块外观以超出 Visual C++ 提供的范围，则使用 NM_CUSTOMDRAW 消息

就其功能而言，滑块高度依赖于其父窗口。当用户单击滑块或滑块的任何部分（导致其滑动）时，会触发滚动事件。如果滑块是水平的，则会发送 CWnd::OnHScroll() 事件。如果滑块是垂直的，则会发送 CWnd::OnVScroll() 事件。

## 实践学习：滚动滑块控件

- 1. 按如下方式更改对话框类的 OnPaint() 事件：

```
void CCarInventoryDlg::OnPaint()
{
    int CurPos = m_CarSlider.GetPos() - 1;
    CBitmap Bmp;
    Bmp.LoadBitmap(Car[CurPos].CarPicture);
    m_Make.Format("%s", Car[CurPos].Make);
    m_Model.Format("%s", Car[CurPos].Model);
    m_Year.Format("%d", Car[CurPos].CarYear);
    m_Doors.Format("%d", Car[CurPos].Doors);
    m_Picture.SetBitmap(Bmp);
    UpdateData(FALSE);
}
...
```

- 2. 使用 ClassWizard（MSVC 6）或对话框的“消息”按钮，生成 WM_HSCROLL 消息，并按如下方式实现：

```
void CSlider1Dlg::OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    Invalidate();
    CDialog::OnHScroll(nSBCode, nPos, pScrollBar);
}
```

- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_557_0.png)

- 4. 返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_558_0.png)

## 第 18 章：
基于进度的控件

- 计时器
- 进度控件
- 进度条
- 滚动条
- 平面滚动条

### 18.1 计时器

### 18.1.1 概述

计时器是一个非空间对象，它使用来自计算机或应用程序的重复时间间隔。要工作，每经过一个周期，控件就会向操作系统发送一条消息。该消息的大致意思是“我已计数了你要求我计数的次数”。

与计算机上设置的时间不同，计时器部分但很大程度上受你的控制。用户既看不到也不会将计时器作为控件来使用。作为程序员，你决定是否、为何、何时以及如何使用此控件。

## 实践学习：介绍计时器控件

- 1. 启动 MSVC 并创建名为 RandShapes 的新项目
- 2. 将其创建为基于对话框的应用程序，不带“关于”框
- 3. 删除 TODO 行、确定按钮和取消按钮
- 4. 将边框样式设置为“无”
- 5. 在对话框的头文件中，声明两个名为 DlgWidth 和 DlgHeight 的整数变量

```
public:
   int DlgWidth;
   int DlgHeight;
};
```

- 6. 为了使对话框在弹出时占据整个屏幕，请按如下方式更改 OnInitDialog() 事件：

```
BOOL CRandShapesDlg::OnInitDialog()
{
   CDialog::OnInitDialog();

   // Set the icon for this dialog.  The framework does this automatically
   //  when the application's main window is not a dialog
   SetIcon(m_hIcon, TRUE);  // Set big icon
   SetIcon(m_hIcon, FALSE); // Set small icon

   // TODO: Add extra initialization here
   DlgWidth = GetSystemMetrics(SM_CXSCREEN);
   DlgHeight = GetSystemMetrics(SM_CYSCREEN);

   SetWindowPos(&wndTopMost, 0, 0, DlgWidth, DlgHeight, SWP_SHOWWINDOW);

   return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 7. 因为无法关闭没有系统菜单的窗口，为了确保你可以通过移动鼠标来关闭它，请为对话框生成 WM_MOUSEMOVE 消息，并按如下方式实现其 OnMouseMove() 事件：

```
void CRandShapesDlg::OnMouseMove(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    static int MoveCounter = 0;

    if (MoveCounter >= 20 )
    {
        DestroyWindow();
        MoveCounter++;
    }

    CDialog::OnMouseMove(nFlags, point);
}
```

- 8. 要将对话框的背景更改为黑色，请按如下方式更改 OnPaint() 事件：

```
void CRandShapesDlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    CRect ScreenRect;

    GetClientRect(&ScreenRect);
    CBrush BrushBlack(RGB(0, 0, 0));
    CBrush *pOldBrush = dc.SelectObject(&BrushBlack);
    dc.Rectangle(ScreenRect);
    dc.SelectObject(pOldBrush);

    if (IsIconic())
    {
        SendMessage(WM_ICONERASEBKGND,
                    reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);

        // Center icon in client rectangle
        int cxIcon = GetSystemMetrics(SM_CXICON);
        int cyIcon = GetSystemMetrics(SM_CYICON);
        CRect rect;
        GetClientRect(&rect);
        int x = (rect.Width() - cxIcon + 1) / 2;
        int y = (rect.Height() - cyIcon + 1) / 2;

        // Draw the icon
        dc.DrawIcon(x, y, m_hIcon);
    }
    else
        CDialog::OnPaint();
}
```

- 9. 测试应用程序并返回到 MSVC

- 10. 要隐藏光标，请在 OnInitDialog() 事件的末尾，在 return 语句之前，使用 FALSE 参数调用 ShowCursor() 函数。

### 18.1.2 计时器控件

与大多数其他控件不同，MFC 计时器既没有代表它的按钮，也没有类。

要创建计时器，只需调用 CWnd::SetTimer() 方法。其语法为：



UINT SetTimer(UINT nIDEvent, UINT nElapse,
void (CALLBACK EXPORT* lpfnTimer)(HWND, UINT, UINT, DWORD));

此函数调用为您的应用程序创建一个计时器。与其他控件一样，计时器使用一个标识符。该标识符作为 `nIDEvent` 参数传递。如前所述，当计时器被访问时，它开始计数直到达到设定值。一旦达到该值，它停止并重新开始计数。`nElapse` 参数指定计时器在重新开始计数前必须计数的毫秒数。`lpfnTimer` 参数是处理控件定时事件的过程名称。此参数可以设置为 NULL，在这种情况下，定时事件将由 CWnd 负责。

## 实践学习：使用计时器控件

- 1. 要创建计时器，在 OnInitDialog() 事件中，在 return 语句之前，键入 SetTimer(1, 200, 0)；

```
BOOL CRandShapesDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);         // Set big icon
    SetIcon(m_hIcon, FALSE);        // Set small icon

    // TODO: Add extra initialization here
    DlgWidth = GetSystemMetrics(SM_CXSCREEN);
    DlgHeight = GetSystemMetrics(SM_CYSCREEN);

    SetWindowPos(&wndTopMost, 0, 0, DlgWidth, DlgHeight,
                 SWP_SHOWWINDOW);

    SetTimer(1, 200, 0);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 2. 保存全部

## 18.1.3 计时器消息和方法

当计时器被访问或可用时，它开始计数。一旦达到 CWnd::SetTimer() 方法的 nElapse 值，它将向应用程序发送 WM_TIMER 消息。

我们看到，计时器是通过调用 SetTimer() 启动的。当您不再需要计时器时，请调用 CWnd::KillTimer() 方法。其语法是：

```
BOOL KillTimer(int nIDEvent);
```

nIDEvent 参数标识之前通过 SetTimer() 调用创建的计时器。

### 实践学习：使用 OnTimer 事件

- 1. 要生成 OnTimer() 事件，在“类视图”选项卡中，单击 CRandShapesDlg 类。在“属性”窗口中，单击“消息”按钮。

- 2. 单击 WM_TIMER 字段，然后单击其组合框的箭头。选择 <添加> OnTimer，并按如下方式实现该事件：

```
void CRandShapesDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    // ClientDC dc(this);

    int x = (rand() % DlgWidth) + 10;
    int y = (rand() % DlgHeight) + 10;
    CBrush BrushRand(RGB(rand() % 255, rand() % 255, rand() % 255));
    CPen PenRand(PS_SOLID, 1, RGB(rand() % 255, rand() % 255, rand() % 255));

    CBrush *pOldBrush = dc.SelectObject(&BrushRand);
    CPen *pOldPen = dc.SelectObject(&PenRand);

    switch(rand() % 5)
    {
    case 0:
        dc.Ellipse(x, abs(y-200), abs(y-x), y);
        break;

    case 1:
        dc.Rectangle(y, x, abs(y-x), (x+y)%255);
        break;

    case 2:
        dc.RoundRect(y, x, y, x, abs(x-y), x+y);
        break;

    case 3:
        dc.Ellipse(y, x, abs(x-y), x+y);
        break;

    case 4:
        dc.Rectangle(x, y, abs(x-y), x+y);
        break;
    }

    dc.SelectObject(pOldBrush);
    dc.SelectObject(pOldPen);

    CDialog::OnTimer(nIDEvent);
}
```

- 3. 要生成随机种子并隐藏光标，在 OnInitDialog() 事件中，调用 ShowCursor(FALSE) 和 srand()：

```
BOOL CRandShapesDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);        // Set big icon
    SetIcon(m_hIcon, FALSE);       // Set small icon

    // TODO: Add extra initialization here
    DlgWidth = GetSystemMetrics(SM_CXSCREEN);
    DlgHeight = GetSystemMetrics(SM_CYSCREEN);

    SetWindowPos(&wndTopMost, 0, 0, DlgWidth, DlgHeight,
    SWP_SHOWWINDOW);

    ShowCursor(FALSE);

    srand((unsigned)time(NULL));

    SetTimer(1, 200, 0);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 4. 测试应用程序并返回到 MSVC

## 18.1.4 计时器计数器

Win32 库提供了一个特殊函数，用于计算自启动计算机以来发生的特定次数的间隔。此信息或计数器可通过 GetTickCount() 函数获取。其语法是：

```
DWORD GetTickCount(VOID);
```

此函数不接受任何参数。如果操作成功执行（通常都会成功），它将提供自启动计算机以来经过的毫秒数。与计时器控件一样，您如何使用此函数的结果由您决定，并且可以在各种情况下使用。例如，计算机游戏和模拟大量使用此函数。

获取此函数提供的值后，您可以在文本控件中显示它。

## 实践学习：计算计算机的计时器计数

- 1. 启动一个名为 TickCounter 的新 MFC 应用程序
- 2. 将其创建为基于对话框且不带关于框
- 3. 按如下方式更改 IDR_MAINFRAME 图标的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_564_0.png)

以下是我们将设计对话框的方式：

![](img/8d750926e7c1e0d6ded8725292a4384d_564_1.png)

- 4. 向对话框添加一个组框控件，并将其标题设置为 Elapsed Time
- 5. 向组框添加一个长静态文本控件。将其 ID 设置为 **IDC_COMP_TIME**，标题设置为 **这台计算机已开启 XXXXXXXXXXXXXXXXXXXXXXXX**
- 6. 向组框添加另一个静态文本控件。将其 ID 设置为 **IDC_APP_TIME**，标题设置为 **此应用程序已运行 XXXXXXXXXXXXXXXXXXXXXXXX**
- 7. 为 **IDC_COMP_TIME** 标识符添加一个值变量，并将其命名为 **m_CompTime**
- 8. 为 **IDC_APP_TIME** 标识符添加一个值变量，并将其命名为 **m_AppTime**
- 9. 在对话框的头文件中，按如下方式声明一个无符号整数：

```
public:
CString m_CompTime;
CString m_AppTime;
unsigned int CompTime;
};
```

- 10. 要创建计时器控件，在 OnInitDialog() 事件中，调用 SetTimer() 方法并按如下方式初始化 CompTime 变量：

```
BOOL CTickCounterDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);           // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon
    // TODO: Add extra initialization here
    CompTime = GetTickCount();
    SetTimer(1, 100, NULL);
    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 11. 为对话框类生成 WM_TIMER 消息，并按如下方式实现：

```
void CTickCounterDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    unsigned long CurTickValue = GetTickCount();
    unsigned int Difference = CurTickValue - CompTime;
    m_CompTime.Format("This computer has been ON for %d", CurTickValue);
    m_AppTime.Format("This application has been running for %d", Difference);
    UpdateData(FALSE);
    CDialog::OnTimer(nIDEvent);
}
```

- 12. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_565_0.png)

- 13. 测试应用程序后，关闭它并返回到 MSVC
- 14. 为了使值更易于读取，按如下方式更改 OnTimer 事件的代码：

```
void CTickCounterDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    unsigned long CurTickValue = GetTickCount();
    unsigned int Difference = CurTickValue - CompTime;
    unsigned int ComputerHours, ComputerMinutes, ComputerSeconds;
    unsigned int ApplicationHours, ApplicationMinutes, ApplicationSeconds;
    ComputerHours = (CurTickValue / (3600 * 999)) % 24;
    ComputerMinutes = (CurTickValue / (60 * 999)) % 60;
    ComputerSeconds = (CurTickValue / 999) % 60;
    ApplicationHours = (Difference / (3600 * 999)) % 24;
    ApplicationMinutes = (Difference / (60 * 999)) % 60;
    ApplicationSeconds = (Difference / 999) % 60;
    m_CompTime.Format("This computer has been ON for %d hours, %d minutes %d seconds", ComputerHours, ComputerMinutes, ComputerSeconds);
    m_AppTime.Format("This application has been running for %d hours, %d minutes %d seconds", ApplicationHours, ApplicationMinutes, ApplicationSeconds);
    UpdateData(FALSE);
}
```





```
CDialog::OnTimer(nIDEvent);
}
```

- 15. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_566_0.png)

- 16. 测试应用程序后，关闭它

### 18.2 进度控件

### 18.2.1 概述

进度控件用于显示活动的进展，尤其是长时间操作。与标签控件类似，进度控件仅用于向用户显示信息，用户无法直接更改它。

### 实践学习：介绍进度条

- 1. 启动一个名为 PClock 的新 MFC 应用程序
- 2. 将其创建为不带关于框的对话框
- 3. 删除 TODO 行，并按如下方式更改 IDR_MAINFRAME 的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_566_1.png)

- 4. 在对话框左侧添加三个静态文本控件，从上到下的标题分别为 Hours:、Minutes: 和 Seconds:

### 18.2.2 进度条属性

要创建进度控件，在控件工具箱中，可以单击进度按钮 ![]( )，然后在父窗口的所需区域单击。进度控件基于 **CProgressCtrl** 类，可帮助您动态创建控件。

将进度控件添加到宿主后，默认情况下它为水平方向。如果要使进度控件垂直，请检查其 Vertical 属性或将其设置为 True。如果您正在动态创建控件并希望其垂直，请向其添加 PBS_VERTICAL 样式。

进度条在较长或较高的矩形内显示常规小矩形。这个外部矩形充当它们的边框。如果不想要分隔控件的边框，请取消选中默认选中的 Border 属性或将其设置为 False。小矩形彼此分离。如果不想显示小矩形，可以通过检查 Smooth 属性或将其设置为 True 来创建平滑进度条。这相当于添加 PBS_SMOOTH 样式。

### 实践学习：创建进度条

![](img/8d750926e7c1e0d6ded8725292a4384d_567_1.png)

- 1. 从控件工具箱中，单击进度按钮 ![]( )，然后单击 Hours 标签的右侧
- 2. 使用属性窗口，检查其 Smooth 复选框或将其设置为 True
- 3. 将其 ID 更改为 IDC_PRGS_HOURS
- 4. 同样，在 Minutes 标签的右侧添加一个平滑进度条。将其 ID 更改为 IDC_PRGS_MINUTES
- 5. 再次，在 Seconds 静态控件的右侧添加一个平滑进度控件，并将其 ID 更改为 IDC_PRGS_SECONDS
- 6. 在 Hours 进度控件的右侧添加一个静态文本控件，并将其 ID 更改为 IDC_VAL_HOURS
- 7. 在 Minutes 进度条的右侧添加另一个静态文本控件，并将其 ID 更改为 IDC_VAL_MINUTES
- 8. 在 Seconds 进度条的右侧添加另一个静态文本控件，并将其 ID 更改为 IDC_VAL_SECONDS
- 9. 在对话框右上角添加一个静态文本，并将其标题设置为 Time
- 10. 为进度控件添加控件变量，并从上到下分别命名为：m_ProgressHours、m_ProgressMinutes 和 m_ProgressSeconds
- 11. 为 IDC_VAL_HOURS、IDC_VAL_MINUTES 和 IDC_VAL_SECONDS 标识符添加 CString 值变量，并分别命名为 m_ValueHours、m_ValueMinutes 和 m_ValueSeconds
- 12. 测试应用程序并返回 MSVC

### 18.2.3 进度控件方法和事件

如前所述，MFC 进度条基于 **CProgressCtrl** 类。因此，要动态创建进度条，可以使用其构造函数声明指向 **CProgressCtrl** 的变量或指针。要初始化它，请调用其 **Create()** 方法并设置必要的字符。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    return TRUE;  // return TRUE unless you set the focus to a control
}
```

要表达其进展，进度条使用从最小值到最大值的值。这些限制值使用 **CProgressCtrl::SetRange()** 或 **CProgressCtrl::SetRange32()** 方法设置。它们的语法如下：

```
void SetRange(short nLower, short nUpper);
void SetRange32(int nLower, int nUpper);
```

nLower 参数设置控件的最小值。nUpper 参数是控件的最大值。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    Progress->SetRange(1, 100);
    return TRUE;  // return TRUE unless you set the focus to a control
}
```

如果值范围已设置并且您想查找它，可以调用 **CProgressCtrl::GetRange()** 方法。其语法如下：

```
void GetRange(int& nLower, int& nUpper);
```

此成员函数返回两个值：nLower 是控件的当前最小值，而 nUpper 返回为其最大值。

创建进度控件并显示后，它默认采用最小值。控件工作时，通过步进到下一个值不断更改其值。默认情况下，其下一个值设置为 10。如果要指定不同的增量值，请调用 **CProgressCtrl::SetStep()** 方法，其语法如下：

```
int SetStep(int nStep);
```

nStep 参数是设置用于递增进度控件位置的值。设置此值后，当控件进展时，它将按该值递增其值以进入下一步。如果要显式要求它步进到下一个增量值，请调用 **CProgressCtrl::StepIt()** 方法。其语法如下：

```
int StepIt();
```

虽然用户无法直接修改它，但可以通过调用 **CProgressCtrl::SetPos()** 方法更改进度条的值，其语法如下：

```
int SetPos(int nPos);
```

此方法可用于设置控件的初始值，也可随时更改它。示例如下：

```
BOOL CDlgProgress1Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);        // Set big icon
    SetIcon(m_hIcon, FALSE);       // Set small icon

    // TODO: Add extra initialization here
    CProgressCtrl *Progress = new CProgressCtrl;

    Progress->Create(WS_CHILD | WS_VISIBLE, CRect(10, 10, 288, 35), this,0x16);
    Progress->SetRange(1, 100);
    Progress->SetPos(38);

    return TRUE;   // return TRUE unless you set the focus to a control
}
```

控件工作时，如果要查找它持有的值，可以调用 **CProgressCtrl::GetPos()** 方法。其语法如下：

```
int GetPos();
```

此方法返回进度控件的当前位置。

### 实践学习：使用进度条

- 1. 要指定进度控件的初始值，请在 OnInitDialog() 事件中适当设置它们的范围。此外，创建一个计时器控件

```
BOOL CPClockDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// Set the icon for this dialog. The framework does this automatically
	// when the application's main window is not a dialog
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	m_ProgressHours.SetRange(0, 23);
	m_ProgressHours.SetStep(1);
	m_ProgressMinutes.SetRange(0, 59);
	m_ProgressMinutes.SetStep(1);
	m_ProgressSeconds.SetRange(0, 59);
	m_ProgressSeconds.SetStep(1);

	SetTimer(1, 40, NULL);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. 为对话框生成 WM_TIMER 消息并按如下方式实现：

```
void CPClockDlg::OnTimer(UINT nIDEvent)
{
	// TODO: Add your message handler code here and/or call default
	// Get the current time of the computer
	CTime CurTime = CTime::GetCurrentTime();

	// Find the hour, the minute, and the second values of the time
	int ValHours = CurTime.GetHour();
	int ValMinutes = CurTime.GetMinute();
	int ValSeconds = CurTime.GetSecond();

	// Change each Progress bar accordingly
	m_ProgressHours.SetPos(ValHours);
	m_ProgressMinutes.SetPos(ValMinutes);
	m_ProgressSeconds.SetPos(ValSeconds);

	// Display the position of the progress in the right label
	m_ValueHours.Format("%d", m_ProgressHours.GetPos());
	m_ValueMinutes.Format("%d", m_ProgressMinutes.GetPos());
	m_ValueSeconds.Format("%d", m_ProgressSeconds.GetPos());
	UpdateData(FALSE);

	CDialog::OnTimer(nIDEvent);
}
```

- 3. 测试应用程序





![](img/8d750926e7c1e0d6ded8725292a4384d_571_0.png)

- 4. 关闭它并返回到 MSVC

### 18.3 进度条

### 18.3.1 简介

除了进度控件外，Visual C++ 还提供了另外两个面向进度的控件：Microsoft Progress Control 5.0 版和 Microsoft Progress Control 6.0 版，主要区别在于它们能否采用一种或两种方向。

### 实践学习：介绍进度条

- 1. 启动一个名为 BodyMonitor 的新 MFC 应用程序，并将其创建为基于对话框的应用程序
- 2. 删除 TODO 行，并将按钮移动到对话框底部区域

### 18.3.2 创建进度条

要向应用程序添加进度条，请从“插入 ActiveX 控件”对话框中选择所需的控件。对于本课，由于 5.0 版中可用的所有内容在 6.0 版中也可用，我们将使用后者。

将进度条添加到父窗口后，它默认采用水平显示。这由 Orientation 属性控制（5.0 版中不可用），其默认值为 0 – ccOrientationHorizontal。如果要使进度条垂直，请将此属性更改为 1 – ccOrientationVertical 值。

进度条可以采用的值范围是使用 Min 属性设置最小值，使用 Max 字段设置最大值。

### 实践学习：创建进度条

- 1. 在对话框的任意位置右键单击，然后单击“插入 ActiveX 控件”
- 2. 在“插入 ActiveX 控件”对话框的 ActiveX 控件列表中，单击“Microsoft ProgressBar Control，版本 6.0”，然后单击“确定”

![](img/8d750926e7c1e0d6ded8725292a4384d_572_0.png)

- 3. 使用“属性”窗口，将其 Orientation 属性更改为 1 – ccOrientationVertical

- 4. 在对话框上，右键单击 ProgressBar 并单击“复制”。在对话框的任意位置右键单击并单击“粘贴”多次，直到获得 10 个 ProgressBar 控件

- 5. 按如下设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_572_1.png)

- 6. 更改顶部静态文本控件的 ID，并为每个控件添加一个 CString 值变量。此外，设置进度条控件的 ID，并为每个控件添加一个控件变量，如下所示：

| 控件 | 设置的 ID | 标题 | 对齐文本 | 控件变量 | 值变量 |
|---|---|---|---|---|---|
| 静态文本 | IDC_VAL_BLOOD | 000 | 居中 | | m_ValBlood |
| 静态文本 | IDC_VAL_HEART | 000 | 居中 | | m_ValHeart |
| 静态文本 | IDC_VAL_KIDNEY | 000 | 居中 | | m_ValKidney |
| 静态文本 | IDC_VAL_BRAIN | 000 | 居中 | | m_ValBrain |
| 静态文本 | IDC_VAL_LLUNG | 000 | 居中 | | m_ValLLung |
| 静态文本 | IDC_VAL_RLUNG | 000 | 居中 | | m_ValRLung |
| 静态文本 | IDC_VAL_PANCREAS | 000 | 居中 | | m_ValPancreas |
| 静态文本 | IDC_VAL_LIVER | 000 | 居中 | | m_ValLiver |
| 静态文本 | IDC_VAL_BLADDER | 000 | 居中 | | m_ValBladder |
| 静态文本 | IDC_VAL_STOMACH | 000 | 居中 | | m_ValStomach |
| 进度条 | IDC_PRGR_BLOOD | | | | m_Blood |
| 进度条 | IDC_PRGR_HEART | | | | m_Heart |
| 进度条 | IDC_PRGR_KIDNEY | | | | m_Kidney |
| 进度条 | IDC_PRGR_BRAIN | | | | m_Brain |
| 进度条 | IDC_PRGR_LLUNG | | | | m_LLung |
| 进度条 | IDC_PRGR_RLUNG | | | | m_RLung |
| 进度条 | IDC_PRGR_PANCREAS | | | | m_Pancreas |
| 进度条 | IDC_PRGR_LIVER | | | | m_Liver |
| 进度条 | IDC_PRGR_BLADDER | | | | m_Bladder |
| 进度条 | IDC_PRGR_STOMACH | | | | m_Stomach |

- 7. 使用“资源符号”对话框，添加十个新标识符，即 IDT_BLOOD、IDT_HEART、IDT_KIDNEY、IDT_BRAIN、IDT_LLUNG、IDT_RLUNG、IDT_PANCREAS、IDT_LIVER、IDT_BLADDER 和 IDT_STOMACH 资源符号

![](img/8d750926e7c1e0d6ded8725292a4384d_573_0.png)

- 8. 在对话框类的 OnInitDialog() 事件中，创建以下计时器并生成随机种子：

```
BOOL CBodyMonitorDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);  // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    SetTimer(IDT_BLOOD, 650, NULL);
    SetTimer(IDT_HEART, 200, NULL);
    SetTimer(IDT_KIDNEY, 450, NULL);
    SetTimer(IDT_BRAIN, 1000, NULL);
    SetTimer(IDT_LLUNG, 750, NULL);
    SetTimer(IDT_RLUNG, 850, NULL);
    SetTimer(IDT_PANCREAS, 800, NULL);
    SetTimer(IDT_LIVER, 1200, NULL);
    SetTimer(IDT_BLADDER, 550, NULL);
    SetTimer(IDT_STOMACH, 1500, NULL);

    srand(static_cast<unsigned>(time(NULL)));

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 9. 全部保存

### 18.3.3 进度条方法和事件

进度条的值为浮点型，而进度控件大多使用整数。要设置进度条的最小值，请调用其 SetMin() 方法。要设置最大值，请调用 SetMax() 方法。这两个方法期望一个浮点数作为参数。如果这些值已经设置，可以分别通过调用 GetMin() 或 GetMax() 方法来检索它们。

要设置进度条的初始值或随时更改其值，可以调用 SetValue() 方法。此外，随时可以通过调用 GetValue() 方法来检索控件的位置。

因为用户无法更改进度条的值，所以它不会触发与值相关的事件。另一方面，当用户单击控件或将鼠标定位在控件上方时，它为你提供了执行某些操作的能力。如果用户只是将鼠标定位在进度条上方或在其上移动，它会触发 MouseMove() 事件。同时，如果用户在进度条上按下鼠标按钮，它会触发 MouseDown() 事件。当用户释放鼠标时，会发送 MouseUp() 事件。单击进度条会导致它触发 Click() 事件。

### 实践学习：使用 ProgressBar 控件

- 1. 为对话框生成 WM_TIMER 消息，并按如下实现：

```
void CBodyMonitorDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    float Blood = static_cast<float>(rand() % 100);
    float Heart = static_cast<float>(rand() % 100);
    float Kidney = static_cast<float>(rand() % 100);
    float Brain = static_cast<float>(rand() % 100);
    float LeftLung = static_cast<float>(rand() % 100);
    float RightLung = static_cast<float>(rand() % 100);
    float Pancreas = static_cast<float>(rand() % 100);
    float Liver = static_cast<float>(rand() % 100);
    float Bladder = static_cast<float>(rand() % 100);
    float Stomach = static_cast<float>(rand() % 100);

    if (nIDEvent == IDT_BLOOD )
    {
        m_Blood.put_Value(Blood);
        // Make a sound if the value of the heart is too high
        if (Blood > 85 )
    }
    MessageBeep(MB_ICONEXCLAMATION);
    if(nIDEvent == IDT_HEART)
    {
        m_Heart.put_Value(Heart);
    }
    if(nIDEvent == IDT_KIDNEY)
    {
        m_Kidney.put_Value(Kidney);
    }
    if(nIDEvent == IDT_BRAIN)
    {
        m_Brain.put_Value(Brain);
    }
    if(nIDEvent == IDT_LLUNG)
    {
        m_LLung.put_Value(LeftLung);
    }
    if(nIDEvent == IDT_RLUNG)
    {
        m_RLung.put_Value(RightLung);
    }
    if(nIDEvent == IDT_PANCREAS)
    {
        m_Pancreas.put_Value(Pancreas);
    }
    if(nIDEvent == IDT_LIVER)
    {
        m_Liver.put_Value(Liver);
    }
    if(nIDEvent == IDT_BLADDER)
    {
        m_Bladder.put_Value(Bladder);
    }
    if(nIDEvent == IDT_STOMACH)
    {
        m_Stomach.put_Value(Stomach);
    }

    m_ValBlood.Format("%%.f%%", m_Blood.get_Value(), rand()%99);
    m_ValHeart.Format("%%.260", m_Heart.get_Value());
    m_ValKidney.Format("%%.f045", m_Kidney.get_Value());
    m_ValBrain.Format("%%-%%.f", m_Brain.get_Value());
    m_ValLLung.Format("%%-%%f%dd", m_LLung.get_Value(), 2+rand()%9);
    m_ValRLung.Format("%%.2631", m_RLung.get_Value());
    m_ValPancreas.Format("%%.2375", m_Pancreas.get_Value());
    m_ValLiver.Format("%%-1200", m_Liver.get_Value());
    m_ValBladder.Format("%%.247%N32", m_Bladder.get_Value());
    CString sCode;
    switch(rand()%3)
    {
    case 0:
        sCode.Format("%%s", "274");
        break;

    case 1:
        sCode.Format("%%s", "275");
        break;

    case 2:
        sCode.Format("%%s", "276");
        break;
    }

    m_ValStomach.Format("%%.f%s", m_Stomach.get_Value(), sCode);

    UpdateData(FALSE);

    CDialog::OnTimer(nIDEvent);
}
```

- 2. 测试应用程序





- 3. 关闭它并返回到 MSVC

### 18.4 滚动条

### 18.4.1 简介

滚动条是一种控件，允许用户通过单击箭头沿控件的两个方向浏览文档。该控件可以是两个方向之一：水平或垂直。就其功能而言，滚动条由三部分组成：

- 控件两侧各有一个箭头：垂直滚动条为上下箭头，水平滚动条为左右箭头
- 滑块
- 滚动区域

![](img/8d750926e7c1e0d6ded8725292a4384d_576_1.png)

要使用滚动条，用户可以单击其中一个箭头。此操作会将滑块移向被单击的箭头。使用滚动条的另一种方法是单击并按住滑块，然后向所需方向滑动。用户还可以采用的另一种技术是单击滚动区域。

### 18.4.2 在视图和对话框上创建滚动条

滚动条通常应用于两种场景之一。在文档中，视图可以配备一个或两个滚动条。垂直滚动条可以定位在视图的右侧并与框架关联。如果视图无法完整显示其文档，此类滚动条允许用户上下导航。以下是记事本中垂直滚动条的示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_577_0.png)

要提供此滚动条，请使用 WS_VSCROLL 样式创建框架。示例如下：

```
#include <afxwin.h>

class CMainFrame : public CFrameWnd
{
    public:
        CMainFrame()
        {
            // Create the window's frame
            Create(NULL, "Windows Application",
                   WS_OVERLAPPEDWINDOW | WS_VSCROLL,
                   CRect(120, 100, 420, 320));
        }
};

class CSimpleApp : public CWinApp
{
    public:
        BOOL InitInstance()
        {
            m_pMainWnd = new CMainFrame();
        }
};
```

```
// Show the window
m_pMainWnd->ShowWindow(SW_SHOW);
m_pMainWnd->UpdateWindow();

return TRUE;

};
```

```
CSimpleApp theApp;
```

![](img/8d750926e7c1e0d6ded8725292a4384d_578_0.png)

要为框架配备水平滚动条，请使用 WS_HSCROLL 样式创建它：

```
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame()
    {
        // Create the window's frame
        Create(NULL, "Windows Application",
            WS_OVERLAPPEDWINDOW | WS_HSCROLL,
            CRect(120, 100, 420, 320));
    }
};
```

![](img/8d750926e7c1e0d6ded8725292a4384d_578_1.png)

要同时获得两个滚动条，请组合两种样式：

```
class CMainFrame : public CFrameWnd
{
public:
    CMainFrame()
    {
        // Create the window's frame
        Create(NULL, "Windows Application",
            WS_OVERLAPPEDWINDOW |
            WS_VSCROLL | WS_HSCROLL,
            CRect(120, 100, 420, 320));
    }
};
```

假设您使用 AppWizard 创建了应用程序。如果您创建了基于 CView 的应用程序，要添加垂直滚动条，请在 `CView::PreCreateWindow()` 事件中将 WS_VSCROLL 样式添加到 CREATESTRUCT 对象。示例如下：

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_VSCROLL;

    return CView::PreCreateWindow(cs);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_579_0.png)

同样，您可以仅添加 `WS_HSCROLL` 值来仅获取水平滚动条：

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_HSCROLL;

    return CView::PreCreateWindow(cs);
}
```

如果您想要两个滚动条，请组合 WS_VSCROLL 和 WS_HSCROLL 两个值：

```
BOOL CFrame3View::PreCreateWindow(CREATESTRUCT& cs)
{
    // Keep the existing styles but add the WS_VSCROLL value
    cs.style |= WS_VSCROLL | WS_HSCROLL;
    return CView::PreCreateWindow(cs);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_580_0.png)

如果您正在创建对话框并希望为其配备垂直滚动条，请在设计时将其 Vertical Scroll 属性设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_580_1.png)

要为对话框仅配备水平滚动条，请将其 Horizontal Scroll 属性设置为 True。同样，要为对话框提供两个滚动条，请将两个属性都设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_580_2.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_581_0.png)

### 实践学习：介绍滚动条控件

- 1. 启动一个名为 **预览器** 的新 MFC 应用程序

- 2. 将其创建为基于对话框且不带关于对话框

- 3. 将 OK 和 Cancel 按钮移动到对话框的底部区域

- 4. 添加一个图片控件 ![](image) 并在对话框左上角区域绘制一个矩形。将图片的 ID 更改为 **IDC_PREVIEW**

![](img/8d750926e7c1e0d6ded8725292a4384d_581_2.png)

- 5. 为图片控件添加一个 CStatic 控件变量并将其命名为 **m_Preview**

- 6. 在对话框的头文件中，声明三个名为 ColorRed、ColorGreen 和 ColorBlue 的整型变量

- 7. 此外，声明一个类型为 **void** 且名为 **PaintPreviewArea** 的成员函数

```
private:
    int ColorRed;
    int ColorGreen;
    int ColorBlue;
public:
    void PaintPreviewArea(void);
};
```

- 8. 按如下方式实现该方法：

```
void CPreviewerDlg::PaintPreviewArea(void)
{
    CClientDC dc(this);
```

```
CRect RectPreview;
// Create a brush to use
CBrush BrushColor(RGB(ColorRed, ColorGreen, ColorBlue));
// Get the location and dimensions of the picture control
m_Preview.GetWindowRect(&RectPreview);
// Select the brush
CBrush *pOldBrush = dc.SelectObject(&BrushColor);
// Use the client coordinates
ScreenToClient(&RectPreview);
// Draw or update the background of the picture control
dc.Rectangle(&RectPreview);
// Restore the previous brush
dc.SelectObject(pOldBrush);
}
```

- 9. 在源文件中，将每个成员变量初始化为 192

```
CPreviewerDlg::CPreviewerDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CPreviewerDlg::IDD, pParent)
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);

	ColorRed = 192;
	ColorGreen = 192;
	ColorBlue = 192;
}
```

- 10. 保存全部

### 18.4.3 创建滚动条控件

我们已添加到上述视图类中的滚动条由操作系统固有提供，有时可以在很少干预的情况下透明地添加到应用程序的视图中。或者，Visual C++ 提供了两个滚动条控件，您可以将其添加到对话框或窗体中，并放置在您判断必要的任何位置。

要在设计时向对话框或窗体添加垂直滚动条控件，请在控件工具栏上单击垂直滚动条按钮，然后单击主机上的一个区域。同样，要添加水平滚动条控件，请在控件工具栏上单击水平滚动条按钮，然后单击对话框或窗体的主体。

添加控件后，它将采用默认大小。您可以像调整其他控件一样调整其大小。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_583_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_583_1.png)

要动态创建滚动条控件，请使用 new 运算符声明一个指向 CScrollBar 的指针，并调用其 Create() 方法对其进行初始化。示例如下：

```
class CScrollingDlg : public CDialog
{
    // Construction
    public:
        CScrollingDlg(CWnd* pParent = NULL); // standard constructor
        virtual ~CScrollingDlg();

        ...

    // Implementation
    protected:
        // Generated message map functions
        //{{AFX_MSG(CScrollingDlg)
        virtual BOOL OnInitDialog();
        //}}AFX_MSG
        DECLARE_MESSAGE_MAP()

    private:
        CScrollBar *Scroller;
};

...

// ScrollingDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Frame3.h"
#include "ScrollingDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CScrollingDlg dialog
```





```cpp
CScrollingDlg::CScrollingDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CScrollingDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CScrollingDlg)
	// NOTE: the ClassWizard will add member initialization here
	//}}AFX_DATA_INIT
	Scroller = new CScrollBar;
}
```

```cpp
CScrollingDlg::~CScrollingDlg()
{
	delete Scroller;
}
```

//////////////////////////////////////////////////////////
// CScrollingDlg message handlers

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here
	Scroller->Create(WS_CHILD | WS_VISIBLE,
		CRect(200, 15, 320, 148), this, 0x16);

	return TRUE;  // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_584_0.png)

## 实践学习：创建滚动条

- 1. 在“控件”工具箱中，单击“垂直滚动条”按钮，然后在图片控件的右侧单击。将其大小调整为与图片控件相同的高度，并将其 ID 更改为 `IDC_SCROLL_RED`
- 2. 为新滚动条控件添加控件变量，并将其命名为 `m_ScrollRed`
- 3. 在新滚动条下方添加一个静态文本。将其 ID 更改为 `IDC_VAL_RED`。为新标签添加一个 CString 值变量，并将其命名为 `m_ValRed`
- 4. 在现有滚动条右侧添加另一个垂直滚动条
  - 将其 ID 更改为 `IDC_SCROLL_GREEN`
  - 为新滚动条添加控件变量，并将其命名为 `m_ScrollGreen`
- 5. 在新滚动条下方添加一个静态文本
  - 将其 ID 更改为 `IDC_VAL_GREEN`
  - 为新标签添加一个 CString 值变量，并将其命名为 `m_ValGreen`
- 6. 在其他滚动条右侧再添加一个滚动条控件
  - 将其 ID 更改为 `IDC_SCROLL_BLUE`
  - 为其添加控件变量，并将其命名为 `m_ScrollBlue`
- 7. 在新滚动条下方添加一个静态文本
  - 将其 ID 更改为 `IDC_VAL_BLUE`
  - 为新标签添加一个 CString 值变量，并将其命名为 `m_ValBlue`
- 8. 保存全部

![](img/8d750926e7c1e0d6ded8725292a4384d_585_0.png)

#### 18.4.4 滚动条属性

滚动条有两种形式。水平滚动条允许用户向左和向右滚动。垂直滚动条允许上下滚动。Visual C++ 允许您直观地选择所需的滚动条并将其添加到宿主中。如果您以编程方式创建控件，可以添加 SBS_HORZ 样式以获取水平滚动条。这也是默认值，意味着如果您未指定方向，滚动条将为水平。如果您想要垂直滚动条，请添加 SBS_VERT 样式：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here

	Scroller->Create(WS_CHILD | WS_VISIBLE | SBS_VERT,
		CRect(200, 15, 320, 148), this, 0x16);

	return TRUE; // return TRUE unless you set the focus to a control
		// EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_586_0.png)

如前所述，您可以将滚动条控件大小调整为所需的尺寸。如果您以编程方式创建控件，它将采用设计期间分配的大小，或 Create() 方法 rect 参数的 nWidth 和 nHeight 成员。在内部，操作系统为垂直滚动条设置了默认宽度，为水平滚动条设置了默认高度。如果您希望使用这些默认值，有多种选项可供选择。

如果您以可视方式创建滚动条，请更改 Align 属性的值。假设您将滚动条大小调整如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_586_1.png)

如果您将水平滚动条的 Align 属性设置为 Top/Left，它将保留其顶部边框，并将其边框上移以获取操作系统设置的默认高度：

![](img/8d750926e7c1e0d6ded8725292a4384d_586_2.png)

如果您为垂直滚动条选择相同的值，它将保留其左侧边框，并将控件收窄以采用操作系统的默认宽度：

![](img/8d750926e7c1e0d6ded8725292a4384d_587_0.png)

同样，您可以将 **Align** 属性设置为 **Bottom/Right** 值，以保留水平滚动条的底部边框或垂直滚动条的右侧边框，并分别将其大小调整为默认高度或宽度。

如果您以编程方式创建控件，要将水平滚动条大小调整为操作系统已知的默认高度，请将 `SBS_HORZ` 与 `SBS_TOPALIGN` 以及可能的 `SBS_BOTTOMMARGIN` 值组合到其样式中。另一方面，要获取垂直滚动条的默认宽度，除了 `SBS_VERT` 样式外，还需添加 `SBS_LEFTALIGN` 和 `SBS_RIGHTALIGN` 值：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here

    Scroller->Create(WS_CHILD | WS_VISIBLE |
                     SBS_VERT | SBS_LEFTALIGN | SBS_RIGHTALIGN,
                     CRect(200, 15, 320, 148), this, 0x16);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_587_1.png)

我们已经提到，操作系统为水平滚动条保留了默认高度，为垂直滚动条保留了默认宽度。要获取这些默认值并将其应用于滚动条控件，请调用 `GetSystemMetrics()` 函数，并向其传递 `SM_CXVSCROLL` 或 `SM_CXHSCROLL` 值。然后将该值添加到 `Create()` 方法 rect 参数的 x 成员中。示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    int ButtonWidth = GetSystemMetrics(SM_CXHSCROLL);

    Scroller->Create(WS_CHILD | WS_VISIBLE |
        SBS_VERT,
        CRect(200, 15, 200+ButtonWidth, 148), this, 0x16);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

#### 18.4.5 滚动条方法

滚动条基于 **CScrollBar** 类。我们已经知道，要以编程方式创建此控件，可以声明其类的指针并使用其 **Create()** 方法进行初始化。由于滚动条是一个值范围控件，您必须指定其最小值和最大值，滑块可在这两个极值之间导航。要设置滚动条的值范围，可以调用 **CScrollBar::SetScrollRange()** 方法。其语法是：

```
void SetScrollRange(int nMinPos, int nMaxPos, BOOL bRedraw = TRUE);
```

nMinPos 参数指定控件的最小值。nMaxPos 参数是范围的最大值。nMaxPos 与 nMinPos 之间的差值不得大于 32,767。值更改后，您可能希望刷新控件以反映更改。这是默认行为。如果出于某种原因您不希望重绘控件，请将第三个参数传递为 FALSE。

示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    m_Scroller.SetScrollRange(8, 120);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果滚动条的值范围已经设置，并且您想要获取其最小值和最大可能值，请调用 **CScrollBar::GetScrollRange()** 方法。其语法是：

```
void GetScrollRange(LPINT lpMinPos, LPINT lpMaxPos) const;
```

此方法返回两个值，lpMinPos 和 lpMaxPos。示例如下：

```cpp
void CScrollingDlg::OnBtnInInfo()
{
    // TODO: Add your control notification handler code here
    int Min, Max;
    m_Scroller.GetScrollRange(&Min, &Max);
    m_MinValue.Format("%d", Min);
    m_MaxValue.Format("%d", Max);
    UpdateData(FALSE);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_589_0.png)

创建控件并设置最小值和最大值后，其滑块将出现在最小位置。如果您希望它在范围内采用另一个位置，请调用 CScrollBar::SetScrollPos() 方法。其语法是：

```
int SetScrollPos(int nPos, BOOL bRedraw = TRUE);
```

nPos 参数保存滑块的新位置值。该值必须介于 SetScrollRange() 方法的 nMinPos 和 nMaxPos 值之间。设置此值后，您可能需要重绘控件以反映新更改，这是默认行为。如果您不希望重绘控件，请将 FALSE 值作为第二个参数传递。

示例如下：

```cpp
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    Scroller->Create(WS_CHILD | WS_VISIBLE |
                     SBS_VERT | SBS_LEFTALIGN | SBS_RIGHTALIGN,
                     CRect(200, 15, 240, 148), this, 0x16);

    Scroller->SetScrollRange(12, 248);
    Scroller->SetScrollPos(165);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```





如果滚动条控件上滑块的位置发生了变化（这发生在用户滚动期间），你可以通过调用 CScrollBar::GetScrollPos() 方法来获取滑块的当前位置。其语法是：

```
int GetScrollPos() const;
```

此方法返回滚动条上滑块的位置。

要设置滚动条的最小值和最大值以及滑块的初始位置，可以调用 CScrollBar::SetScrollInfo() 方法。其语法是：

```
BOOL SetScrollInfo(LPSCROLLINFO lpScrollInfo, BOOL bRedraw = TRUE);
```

要传递给此方法的新值存储在 SCROLLINFO 变量中。因此，你应首先构建此变量。SCROLLINFO 结构体定义如下：

```
typedef struct tagSCROLLINFO {
    UINT cbSize;
    UINT fMask;
    int nMin;
    int nMax;
    UINT nPage;
    int nPos;
    int nTrackPos;
} SCROLLINFO, *LPSCROLLINFO;
typedef SCROLLINFO CONST *LPCSCROLLINFO;
```

cbSize 成员变量是结构体的字节大小。fMask 值指定你要设置的值的类型。fMask 的可能值如下：

| 值 | 说明 |
|---|---|
| SIF_RANGE | 仅用于设置最小值和最大值 |
| SIF_POS | 仅用于设置滚动滑块的初始位置 |
| SIF_PAGE | 用于设置使用控件时滚动的页面大小 |
| SIF_DISABLENOSCROLL | 用于禁用滚动条 |
| SIF_ALL | 用于执行所有允许的操作 |

nMin 值用于设置滚动条的最小值，而 nMax 指定其最大值。nPage 值保存页面滚动的值。nPos 用于设置滑块的初始位置。如果你正在为滚动条设置值，则必须忽略 nTrackPos 成员变量。

以下是一个示例：

```
BOOL CScrollingDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    SCROLLINFO ScrInfo;

    ScrInfo.cbSize = sizeof(SCROLLINFO);
    ScrInfo.fMask = SIF_ALL;
    ScrInfo.nMin = 25;
    ScrInfo.nMax = 368;
    ScrInfo.nPage = 2;
    ScrInfo.nPos = 186;

    m_Scroller.SetScrollInfo(&ScrInfo);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

如果滚动条已经初始化（即使不是使用 SetScrollInfo() 方法初始化的），要获取其值的信息，可以调用 CScrollBar::GetScrollInfo()。其语法是：

```
BOOL GetScrollInfo(LPSCROLLINFO lpScrollInfo, UINT nMask);
```

此方法返回一个保存滚动条值的 SCROLLINFO 值。SCROLLINFO::fMask 成员变量的可能值如下：

| 值 | 说明 |
|---|---|
| SIF_RANGE | 用于检索最小值和最大值 |
| SIF_POS | 用于检索滚动滑块的当前位置。调用 GetScrollInfo() 方法获取与此掩码关联的值时，滑块不应正在滚动 |
| SIF_PAGE | 用于检索使用控件时滚动的页面大小 |
| SIF_TRACKPOS | 用于在用户滚动时检索滑块的当前位置 |
| SIF_ALL | 用于检索上述所有值 |

## 实践学习：使用滚动条

- 1. 使用 OnInitDialog() 事件，将每个滚动条的范围设置为 (0, 255)，并将其初始值设置为 192

```
BOOL CPviewerDlg::OnInitDialog()
{
CDialog::OnInitDialog();

// Set the icon for this dialog. The framework does this automatically
// when the application's main window is not a dialog
SetIcon(m_hIcon, TRUE); // Set big icon
SetIcon(m_hIcon, FALSE); // Set small icon

// TODO: Add extra initialization here
m_ScrollRed.SetScrollRange(0, 255);
m_ScrollRed.SetScrollPos(63);
m_ScrollGreen.SetScrollRange(0, 255);
m_ScrollGreen.SetScrollPos(63);
m_ScrollBlue.SetScrollRange(0, 255);
m_ScrollBlue.SetScrollPos(63);

return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. 保存全部

#### 18.4.6 滚动条事件

如前所述，要使用滚动条，用户单击其按钮、滑块或滚动区域之一。当用户单击时，滚动条会向其父级或宿主（可以是视图、对话框或窗体）发送一条消息。如果滚动条是水平的，则发送的消息是 WM_HSCROLL，它会触发 OnHScroll() 事件。CWnd 类作为所有 MFC Windows 控件和视图的父类，承载此事件并使其可供可执行滚动的子类（控件）使用。OnHScroll() 事件的语法是：

```
afx_msg void OnHScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar);
```

nSBCode 参数是正在执行的滚动类型。其可能值如下：

| 值 | 说明 | 作用 |
|---|---|---|
| SB_THUMBTRACK | 滑块正在被拖动到特定位置。 | |
| SB_LEFT | 滑块已定位到滚动条的最小值，即最左侧。 | 用于将滑块定位到范围的最低值 |
| SB_LINELEFT | 滑块正在向左滚动，一次一个字符或列。 | 用于减小滑块的位置，通常是将当前值减 1，除非滑块已定位在那里 |
| SB_PAGELEFT | 滑块正在向左滚动，一次一页。 | 引用 SCROLLINFO 值的页面大小，以将当前位置减少一页 |
| SB_PAGERIGHT | 滑块正在向右滚动，一次一页。 | 引用 SCROLLINFO 值的页面大小，以将当前位置增加一页 |
| SB_LINERIGHT | 滑块正在向右滚动，一次一个字符或列。 | 用于增加滑块的位置，通常是加 1，除非滑块已定位在那里 |
| SB_RIGHT | 滑块已定位到滚动条的最大值，即最右侧。 | 用于将滑块定位到范围的最高值，除非滑块已定位在那里 |
| SB_THUMBPOSITION | 绝对位置 | |
| SB_ENDSCROLL | 结束滚动 | 用于确定滚动的结束 |

nPos 参数与 nSBCode 参数的 SB_THUMBTRACK 和 SB_THUMBPOSITION 值配合使用。nPos 的值指定应滚动多少。

pScrollBar 参数可用于标识在此 OnHScroll() 事件中需要处理的特定滚动条控件。

如果你的滚动条控件是垂直的，当用户单击它时，它会发送 WM_VSCROLL 消息，从而触发 OnVScroll() 事件。其语法是：

```
afx_msg void OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar);
```

nSBCode 参数是正在执行的滚动类型。其可能值如下：

| 值 | 说明 | 作用 |
| :--- | :--- | :--- |
| SB_THUMBTRACK | 滑块正在被拖动到特定位置 | |
| SB_UP | 滑块已定位到滚动条的最大值，即最右侧 | 用于将滑块定位到范围的最高值，除非滑块已定位在那里 |
| SB_LINEUP | 滑块正在向上滚动，一次一行 | 用于增加滑块的位置，通常是加 1，除非滑块已定位在那里 |
| SB_PAGEUP | 滑块正在向上滚动，一次一页 | 引用 SCROLLINFO 值的页面大小，以将当前位置增加一页 |
| SB_PAGEDOWN | 滑块正在向下滚动，一次一页 | 引用 SCROLLINFO 值的页面大小，以将当前位置减少一页 |
| SB_LINEDOWN | 滑块正在向下滚动，一次一行 | 用于减小滑块的位置，通常是将当前值减 1，除非滑块已定位在那里 |
| SB_BOTTOM | 滑块已定位到滚动条的最小值，即滚动条的底部 | 用于将滑块定位到范围的最低值 |
| SB_THUMBPOSITION | 绝对位置 | |
| SB_ENDSCROLL | 结束滚动 | 用于确定滚动的结束 |

nPos 参数与 nSBCode 参数的 SB_THUMBTRACK 和 SB_THUMBPOSITION 值配合使用。nPos 的值指定应滚动多少。

pScrollBar 参数可用于标识在此 OnHScroll() 事件中需要处理的特定滚动条控件。

## 实践学习：使用滚动条事件

- 1. 生成对话框的 WM_VSCROLL 消息并按如下实现：

```
void CPreviewerDlg::OnVScroll(UINT nSBCode, UINT nPos, CScrollBar* pScrollBar)
{
    // TODO: Add your message handler code here and/or call default
    int CurPos = pScrollBar->GetScrollPos();

    switch (nSBCode)
    {
    case SB_TOP:
        CurPos = 0;
        break;

    case SB_LINEUP:
        if (CurPos > 0)
```



break;
CurPos--;
case SB_LINEDOWN:
    if (CurPos < 255)
        CurPos++;
    break;
case SB_BOTTOM:
    CurPos = 255;
    break;
case SB_ENDSCROLL:
    break;
case SB_THUMBPOSITION:
    CurPos = nPos;
    break;
case SB_THUMBTRACK:
    CurPos = nPos;
    break;
}
// Set the new position of the thumb (scroll box).
pScrollBar->SetScrollPos(CurPos);
// Update each color based on the positions of the scroll bar controls
ColorRed = 255 - m_ScrollRed.GetScrollPos();
ColorGreen = 255 - m_ScrollGreen.GetScrollPos();
ColorBlue = 255 - m_ScrollBlue.GetScrollPos();
ColorDlg::OnVScroll(nSBCode, nPos, pScrollBar);

- 2. 在 OnInitDialog() 事件中创建计时器，方法如下：

```
SetTimer(1, 40, NULL);
return TRUE; // return TRUE unless you set the focus to a control
}
```

- 3. 为对话框生成 WM_TIMER 消息并按如下方式实现：

```
void CPreviewerDlg::OnTimer(UINT nIDEvent)
{
    // TODO: Add your message handler code here and/or call default
    PaintPreviewArea();
    CDialog::OnTimer(nIDEvent);
}
```

- 4. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_595_0.png)

- 5. 关闭它并返回到 MSVC

### 18.5 平面滚动条

### 18.5.1 概述

除了“控件”工具箱中的常规滚动条控件外，Win32 和 MFC 库还提供了一个更精巧、更友好的对象，称为平面滚动条。该控件提供与上述滚动条相同的功能和特性，但更加友好。

![](img/8d750926e7c1e0d6ded8725292a4384d_595_1.png)

### 18.5.2 平面滚动条属性

要向应用程序添加平面滚动条控件，请在“插入 ActiveX”对话框中双击 Microsoft Flat Scroll Bar Control

![](img/8d750926e7c1e0d6ded8725292a4384d_596_0.png)

当 Microsoft Flat Scroll Bar 控件添加到父窗口后，它显示为平面，其按钮和滑块没有边框。此显示由 Appearance 属性控制，其默认值为 1 - fsbFlat。使用此值时，每个按钮和中央滑块周围会绘制一条简单的线。要添加视觉效果，可以将 Appearance 的值更改为 2 - fsbTrack3D。在这种情况下，当鼠标定位在按钮或滑块上方时，按钮或滑块的边框会凸起，从而创建 3-D 效果：

![](img/8d750926e7c1e0d6ded8725292a4384d_596_1.png)

如果您偏爱经典的 3-D 外观，即按钮和滑块的边框永久凸起，请将 Appearance 设置为 0 - fsb3D。

默认情况下，新添加的平面滚动条控件在其父窗口上水平定向，并显示向左和向右指向的箭头按钮。该控件的方向使用 Orientation 组合框设置。默认值为 1 - cc2OrientationHorizontal。如果您想要垂直滚动条，请将 Orientation 值更改为 0 - cc2OrientationVertical。

与常规滚动条一样，此平面控件在两端各显示一个带箭头的按钮，中间有一个滑块。用户可以单击或按住按钮以向所需方向滚动。平面滚动条控件允许您决定用户可以使用哪个箭头按钮。这可以使用 Arrows 属性来控制。由于用户默认可以向两个方向滚动，因此该属性的值为 0 - cc2Both。如果您不希望用户在水平滚动条上向左滚动或在垂直滚动条上向上滚动，可以将 Arrows 属性设置为 1 - cc2LeftUp。同样，要防止用户在水平滚动条上向右滚动或在垂直滚动条上向下滚动，请将 Arrows 属性设置为 2 - cc2RightDown。

平面滚动条的限制值使用 Min 字段设置最小值，使用 Max 字段设置最大值。该值必须在短整型范围内，从 0 到 32767。Min 值应设置得低于 Max 值。

当新添加的滚动条添加到父窗口后，它会获取其最小值或 Min 值的位置。要设置不同的初始值，请使用 Value 字段。

用户探索滚动条的一种方法是单击其中一个箭头按钮。这会导致中间的滑块向被单击的箭头移动。默认情况下，一次单击对应一个单位，这可能是一行文本。要控制用户单击其中一个箭头按钮或按下箭头键时应增量多少值，请更改 SmallChange 属性的值。

用户使用滚动条的另一种方法是单击箭头按钮和滑块之间，或按 Page Up 或 Page Down。要控制此移动应覆盖多少个单位，请更改 LargeChange 属性的值。

### 18.5.3 平面滚动条方法和事件

Microsoft Scroll Bar Control 基于 CFlatSB 类，而 CFlatSB 类本身又派生自 CWnd。

如果用户单击或按住其中一个箭头按钮进行滚动，平面滚动条会触发 Scroll() 事件

当用户单击或按住其中一个按钮时，滚动条的值会发生变化。如果用户拖动滑块，值也会发生变化。Value 属性的此更改会导致平面滚动条触发 Change() 事件。

![](img/8d750926e7c1e0d6ded8725292a4384d_598_0.png)

## 第 19 章：基于选择的控件

- 单选按钮
- 复选框

### 19.1 单选按钮

### 19.1.1 简介

单选按钮是一个控件，显示为一个（比例较大的）点，周围环绕着一个圆形框 ? 。实际上，单选按钮由一个或多个其他单选按钮伴随，这些按钮作为一个组出现和行为。用户通过仅选择其中一个按钮来决定哪个按钮有效。当他或她单击一个按钮时，其圆形框会填充一个（大）点 : ? 。当选择一个按钮时，（同一）组中的其他单选按钮为空 ? 。用户可以通过单击新选择来选择另一个，这会清除之前的选择。这种选择技术称为互斥。

为了指示单选按钮的用途，每个按钮都伴随一个标签。标签只是一个字符串，可以定位在圆形框的左侧、上方、右侧或下方。

### 实践学习：介绍单选按钮

- 1. 如有必要，启动 Microsoft Visual Studio 或 Visual C++。打开 Clarksville Ice Cream 应用程序。如果您未创建，则创建一个名为 Clarksville Ice Cream 的单文档界面应用程序
- 2. 要添加新对象，请显示“添加资源”对话框并双击 Dialog
- 3. 将对话框的 Caption 更改为 Clarksville Ice Cream – Customer Order
- 4. 将其 ID 更改为 IDD_ICECREAM_ORDER
- 5. 为新对话框添加一个类并将其命名为 CCIceCreamOrderDlg。确保该类基于 CDialog

![](img/8d750926e7c1e0d6ded8725292a4384d_599_0.png)

- 6. 按 Enter
- 7. 显示菜单编辑器，并将 File 下第一个菜单项的 Caption 从 &New|Ctrl+N 更改为 &New Order...Alt+Ctrl+N

![](img/8d750926e7c1e0d6ded8725292a4384d_600_0.png)

- 8. 将其 Prompt 更改为 Process a new ice cream order\nNew

- 9. 为与文档类关联的 New Order 项添加事件处理程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_600_1.png)

- 10. 按如下方式实现事件：

```cpp
#include "stdafx.h"
#include "Clarksville Ice Cream.h"

#include "ExerciseDoc.h"
#include "IceCreamOrderDlg.h"

...

void CExerciseDoc::OnFileNew()
{
   // TODO: Add your command handler code here
   CIceCreamOrderDlg Dlg;

   Dlg.DoModal();
}
```

- 11. 测试应用程序并返回到 MSVC

### 19.1.2 创建单选按钮

由于单选按钮是一组，要创建单选按钮，请在“控件”工具栏上单击“单选按钮”按钮，然后单击主机窗口上的所需区域。同样，添加一个或多个单选按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_601_0.png)

要指示单选按钮属于一个组，您应该（强调）将它们放在一个框架内，最常见的是 Group Box 控件。或者，您可以将它们添加到 Picture frame 中（其他允许但不太可能的框架是 Static 控件或 Animation box）：

![](img/8d750926e7c1e0d6ded8725292a4384d_601_1.png)

Group Box 控件的主要优势，也就是它成为单选按钮最常见容器的原因，是它固有地提供一个标题，您可以使用该标题来指示其单选按钮组的用途。

对您和用户都特别重要的两个属性是标签和控件的状态。标签是指定特定单选按钮用途的文本。标签应足够明确，以便用户能够弄清楚组中某个项的角色。

要更改单选按钮的标签，添加控件后，在“属性”窗口中替换 Caption 字段的值。如果控件已存在，要更改其标题，请调用 CWnd::SetWindowText() 方法。

### 实践学习：创建单选按钮

- 1. 从“控件”工具箱中，单击 Group Box 按钮，然后单击对话框左上角部分。
- 2. 将其 Caption 更改为 Flavor
- 3. 从“控件”工具箱中，单击 Radio Button，然后单击 Flavor 组框内部





- 4. 将其 Caption 更改为 &香草，并将其 ID 更改为 IDC_FLAVORS
- 5. 按如下方式完成对话框的设计（添加单选按钮时，先从 Vanilla 开始，再添加其下方的按钮。然后添加 Container 组框及其单选按钮。接着添加 Ingredient 组框及其单选按钮。最后添加 Scoops 组框及其后的单选按钮。如果不忽略或遗忘此顺序，完成后，显示 Tab Order 并重新排序序列。这是因为在下一节创建组时，我们会牢记此顺序）：

![](img/8d750926e7c1e0d6ded8725292a4384d_602_0.png)

除最后一个 Edit 控件外，此表中的所有控件均为单选按钮

| ID | 标题 | ID | 标题 |
|---|---|---|---|
| IDC_FLAVORS | &香草 | IDC_CONTAINER | 杯&子 |
| IDC_RDO_CREAMOFCOCOA | &可可奶油 | IDC_RDO_CONE | &蛋筒 |
| IDC_RDO_CHOCOLATE | &巧克力碎片 | IDC_RDO_BOWL | 碗& |
| IDC_RDO_BUTTERPECAN | &黄油山核桃 | IDC_INGREDIENT | &无 |
| IDC_RDO_CHUNKBUTTER | &颗粒黄油 | IDC_RDO_MM | &M &M & M |
| IDC_RDO_STRAWVAN | &草莓香草 | IDC_RDO_MIXEDNUTS | 混合&坚果 |
| IDC_RDO_CHOCOCOOKIES | 巧克力饼干 | | |
| IDC_SCOOPS | 一& | | |
| IDC_SCOOPS_TWO | &两 | | |
| IDC_SCOOPS_THREE | &三 | IDC_PRICE | |

- 6. 从随本书提供的资源中导入 cup.bmp 图片。如果您使用的是 MSVC 6，将收到一个消息框。只需单击 OK，将其 ID 更改为 IDB_CUP
- 7. 同样，导入 cone.bmp 图片并将其 ID 更改为 IDB_CONE
- 8. 导入 bowl.bmp 图片并将其 ID 更改为 IDB_BOWL
- 9. 在对话框右侧添加一个 Picture 控件 [图标] 并将其 ID 更改为 IDC_PICTURE
- 10. 将其 Type 设置为 Bitmap，并在其 Image 组合框中选择 IDB_CUP
- 11. 将其 Center Image 属性设置为 True

![](img/8d750926e7c1e0d6ded8725292a4384d_603_0.png)

- 12. 为 Picture 控件添加一个控件变量并将其命名为 m_Picture
- 13. 保存所有

#### 19.1.3 单选按钮属性

如前所述，要选择单选按钮，用户单击它。为了向用户指示某个按钮已被选中，它应在其圆形框中显示一个点。要自动显示此点，请将 **Auto** 属性设置为 True。

将单选按钮添加到宿主时，它会在其圆形框的右侧显示一个文本标签。如果您希望将标签定位在小圆圈的左侧，请将 **Left Text** 属性设置为 True，或在运行时添加 **BS_LEFTTEXT** 样式：

![](img/8d750926e7c1e0d6ded8725292a4384d_603_1.png)

伴随单选按钮的标签是包含在矩形形状中的静态文本。由于单选按钮默认配置为显示一行文本，圆形框位于标签的左侧。如果您计划为标签使用多行文本，请在设计时相应更改控件的矩形区域：

![](img/8d750926e7c1e0d6ded8725292a4384d_603_2.png)

如果以编程方式创建控件，请向 **Create()** 方法指定适当的 *rect* 值。然后，将 Multiline 属性设置为 True，或在运行时添加 **BS_MULTILINE** 样式：

![](img/8d750926e7c1e0d6ded8725292a4384d_604_0.png)

一旦文本能够适应分配的区域，您可以接受标签的默认对齐方式，或按需更改。文本对齐方式通过水平对齐和垂直对齐属性指定。以下是可能的组合：

| Left Text: False Horz Align: Default or Left Vert Align: Top | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |
| --- | --- |
| Left Text: False Horz Align: Default or Left Vert Align: Default or Center | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |
| Left Text: False Horz Align: Default or Left Vert Align: Bottom | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |
| Left Text: True Horz Align: Default or Left Vert Align: Top | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |
| Left Text: True Horz Align: Default or Left Vert Align: Default or Center | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |
| Left Text: True Horz Align: Default or Left Vert Align: Bottom | 让应用程序为您执行所有配置。这也将确保所有依赖库都已安装并准备就绪 |

同样，您可以添加其他单选按钮并分别配置每个。为了和谐，一组中的所有单选按钮应具有相同的设计。

对于用户或程序员来说，单选按钮必须表现为一组的实体。当您向宿主新添加单选按钮时，它们被创建为一组。如果您的窗体或对话框仅由少数单选按钮组成，您可能不需要做太多。如果您计划使用多个单选按钮组，则必须将它们分组。为此，请将组中每个新按钮的 Group 属性设置为 True。

假设您将在对话框中使用两组按钮。添加第一个单选按钮并将其 **Group** 属性设置为 True（选中）或向其样式添加 **WS_GROUP** 值；然后，添加该组的其他单选按钮，但将其 **Group** 属性设置为 False（未选中）或不向其样式添加 **WS_GROUP** 值。

启动新组时，添加一个新单选按钮并将其 **Group** 属性设置为 True（选中）。添加其他单选按钮，其 **Group** 属性设置为 False（未选中）或不带 **WS_GROUP** 样式。

一旦单选按钮属于同一组，如果用户单击一个空的按钮，它将被填充一个大点，而所有其他按钮都变为空。这是这些控件可以呈现的默认和最常见的外观。或者，您可以赋予它们带有 3D 边框的常规命令按钮外观。为此，请将 **Push-Like** 属性设置为 True。当单选按钮显示为命令按钮时，选中的控件显示为按下或向下，而其他控件则向上：

![](img/8d750926e7c1e0d6ded8725292a4384d_605_0.png)

如果您不想要单选按钮的默认 3D 设计，可以通过将 **Flat** 属性设置为 True 使其扁平化。

## 实践学习：配置单选按钮

- 1. 在对话框中，单击 Vanilla 单选按钮，并在“属性”窗口中选中 Group 复选框或将其值设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_605_1.png)

- 2. 同样，检查 Cup、None 和 One 单选按钮的 **Group** 属性，或为它们将此属性设置为 True
- 3. 将所有其他单选按钮的 Group 复选框设置为未选中或 False
- 4. 除了 Flavor 组中的单选按钮外，检查所有其他单选按钮的 Left Text 属性，并将其 **Left Text** 值设置为 True

![](img/8d750926e7c1e0d6ded8725292a4384d_606_0.png)

- 5. 运行应用程序以测试单选按钮
- 6. 关闭对话框并返回到 MSVC

#### 19.1.4 单选按钮方法

作为 Windows 控件，单选按钮基于 CButton 类，该类（如所有其他控件一样）基于 CWnd。就 Win32 和 MFC 库而言，单选按钮首先是一个按钮。因此，要以编程方式创建单选按钮，请使用其默认构造函数声明一个 CButton 变量或指针。与所有其他 MFC 控件一样，CButton 类提供一个 Create() 方法来初始化它。该方法对按钮的语法是：

```
BOOL Create(LPCTSTR lpszCaption, DWORD dwStyle, const RECT& rect, CWnd* pParentWnd, UINT nID);
```

lpszCaption 参数是伴随单选按钮的标签字符串。单选按钮的差异通过 dwStyle 参数设置。单选按钮必须具有 BS_RADIOBUTTON 值。

设置 rect 参数时，为控件提供足够的空间，因为默认情况下，它将被限制在该矩形内且无法显示超出该范围。以下是两个示例：

```
BOOL CDialog2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();
    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);         // Set big icon
    SetIcon(m_hIcon, FALSE);        // Set small icon
}





// TODO: Add extra initialization here
CButton *btnSmall = new CButton;
CButton *btnMedium = new CButton;

btnSmall->Create("&Small",
                 WS_CHILD | WS_VISIBLE | BS_RADIOBUTTON,
                 CRect(130, 40, 200, 50), this, 0x12);

btnMedium->Create("&Medium",
                  WS_CHILD | WS_VISIBLE | BS_RADIOBUTTON,
                  CRect(130, 70, 200, 80), this, 0x14);

return TRUE; // return TRUE unless you set the focus to a control
}

如果希望单选按钮在被选中时其圆圈内填充一个点，并从同一组的其他单选按钮中移除该点，请使用 BS_AUTORADIOBUTTON 样式创建它。

使用单选按钮时，用户会看到这些控件，并被要求选择其中一个。要进行选择，用户必须单击所需的选项。被选中的控件会在其圆圈中填充一个（大）点。要以编程方式更改单选按钮的状态，你有多种选择。

选择单选按钮的最简单方法是调用 CWnd::CheckRadioButton() 方法（实际上，你应作为 CDialog::CheckRadioButton() 调用此方法）。其语法是：

```cpp
void CheckRadioButton(int nIDFirstButton, int nIDLastButton, int nIDCheckButton);
```

要使用此方法，你必须知道涉及的单选按钮的标识符。nIDFirstButton 是组中第一个单选按钮的标识符。nIDLastButton 是组中最后一个单选按钮的标识符。nIDCheckButton 是必须被选中的单选按钮的标识符。示例如下：

```cpp
void CDialog12IDlg::OnBnSelect2()
{
    // TODO: Add your control notification handler code here
    CheckRadioButton(IDC_RADIO1, IDC_RADIO3, IDC_RADIO3);
}
```

要更改单选按钮的状态，可以调用 CButton::SetCheck() 方法。其语法是：

```cpp
void SetCheck(int nCheck);
```

nCheck 值指示如何填充控件的圆圈。要用选择点填充它，请传递值 0。要取消选择单选按钮，请将参数传递为 1。示例如下：

```cpp
void CDialog12IDlg::OnBnSelect2()
{
    // TODO: Add your control notification handler code here
    CButton *btnSecond;
    btnSecond = reinterpret_cast<CButton *>(GetDlgItem(IDC_RADIO2));
    btnSecond->SetCheck(1);
}
```

要查找组中哪个单选按钮被选中，可以调用 **CWnd::GetCheckedRadioButton()**。其语法是：

```cpp
int GetCheckedRadioButton( int nIDFirstButton, int nIDLastButton );
```

调用此方法时，必须将组中第一个单选按钮的标识符指定为 nIDFirstButton，将组中最后一个单选按钮的标识符指定为 nIDLastButton。该方法返回圆圈被填充的单选按钮的标识符。

或者，要查找选定的单选按钮，请调用 **CButton::GetCheck()** 方法。其语法是：

```cpp
int GetCheck() const;
```

如果单选按钮未被选中，此方法返回 0。否则，如果单选按钮被选中，则返回 1。

如果要查找特定单选按钮当前是否被选中，可以调用 **CWnd::IsDlgButtonChecked()** 方法。其语法：

```cpp
UINT IsDlgButtonChecked(int nIDButton) const;
```

调用此方法时，将单选按钮的标识符作为 nIDButton 参数传递。此成员函数将检查单选按钮的状态。如果单选按钮被选中，该方法将返回 1。如果单选按钮未被选中，该方法返回 0。

## 实践学习：选择单选按钮

- 1. 为 IDC_FLAVORS 单选按钮添加一个控件变量，并将其命名为 m_Flavors

![](img/8d750926e7c1e0d6ded8725292a4384d_608_0.png)

- 2. 同样，为 IDC_CONTAINER、IDC_INGREDIENT 和 IDC_SCOOPS 分别添加控件变量，并命名为 m_Container、m_Ingredient 和 m_Scoops

- 3. 为 IDC_PRICE 编辑控件添加一个 CString 值变量，并将其命名为 m_Price

![](img/8d750926e7c1e0d6ded8725292a4384d_609_0.png)

- 4. 当店员即将处理新冰淇淋订单时，某些单选按钮应已被选中，即默认选项。要选择默认单选按钮，请显示对话框的 **OnInitDialog()** 事件并按如下更改：

```cpp
// IceCreamOrderDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Clarksville Ice Cream1.h"
#include "IceCreamOrderDlg.h"

// CIceCreamOrderDlg dialog

IMPLEMENT_DYNAMIC(CIceCreamOrderDlg, CDialog)
CIceCreamOrderDlg::CIceCreamOrderDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CIceCreamOrderDlg::IDD, pParent)
	, m_Price(_T("$2.60"))
{
}

CIceCreamOrderDlg::~CIceCreamOrderDlg()
{
}

void CIceCreamOrderDlg::DoDataExchange(CDataExchange* pDX)
{
	CDialog::DoDataExchange(pDX);
	DDX_Control(pDX, IDC_FLAVORS, m_Flavors);
	DDX_Control(pDX, IDC_RDO_CUP, m_Container);
	DDX_Control(pDX, IDC_IGR_NONE, m_Ingredient);
	DDX_Control(pDX, IDC_SCOOPS_ONE, m_Scoops);
	DDX_Text(pDX, IDC_PRICE, m_Price);
}

BEGIN_MESSAGE_MAP(CIceCreamOrderDlg, CDialog)
END_MESSAGE_MAP()

// CIceCreamOrderDlg message handlers
```

```cpp
BOOL CIceCreamOrderDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    m_Flavors.SetCheck(1);
    m_Container.SetCheck(1);
    m_Ingredient.SetCheck(1);
    m_Scoops.SetCheck(1);

    return TRUE;  // return TRUE unless you set the focus to a control
                  // EXCEPTION: OCX Property Pages should return FALSE
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_610_0.png)

- 6. 返回 MSVC

#### 19.1.5 单选按钮事件

因为单选按钮首先是一种 CButton 类型的控件，当它被单击时，会生成 BN_CLICKED 消息。你可以使用此消息来响应用户的操作。

我们已经提到过，控件可以有两种类型的变量：控件或值。对于单选按钮，你可以声明或添加 CButton 变量或常规 C++ 变量。如果决定像之前的练习中那样使用 CButton 变量，则可以调用必要的方法来利用该类。另一方面，如果你想改用值，则可以仅为组中的第一个单选按钮（即 Group 属性设置为 true 的单选按钮）添加变量。该变量应为整数，例如 int。在这种情况下，组中的每个单选按钮都可以使用数字来引用。组中的第一个单选按钮的索引为 0，第二个为 1，依此类推。

示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_611_0.png)

```cpp
#pragma once

// CControlsDlg dialog

class CControlsDlg : public CDialog
{
    DECLARE_DYNAMIC(CControlsDlg)

public:
    CControlsDlg(CWnd* pParent = NULL);   // standard constructor
    virtual ~CControlsDlg();

// Dialog Data
    enum { IDD = IDD_DLG_CONTROLS };

protected:
    virtual void DoDataExchange(CDataExchange* pDX);    // DDX/DDV support

    DECLARE_MESSAGE_MAP()
public:
    CString m_Value;
    int m_Gender;
    void UpdateChoice();
    afx_msg void OnBnClickedRdoMale();
    afx_msg void OnBnClickedRdoFemale();
    afx_msg void OnBnClickedRdoDontKnow();
};
```

```cpp
// ControlsDlg.cpp : implementation file
//

#include "stdafx.h"
#include "Dialog1.h"
#include "ControlsDlg.h"

// CControlsDlg dialog

IMPLEMENT_DYNAMIC(CControlsDlg, CDialog)
```

```cpp
CControlsDlg::CControlsDlg(CWnd* pParent /*=NULL*/)
    : CDialog(CControlsDlg::IDD, pParent)
    , m_Value(_T(""))
    , m_Gender(0)
{
}

CControlsDlg::~CControlsDlg()
{
}

void CControlsDlg::DoDataExchange(CDataExchange* pDX)
{
    CDialog::DoDataExchange(pDX);
    DDX_Text(pDX, IDC_VALUE, m_Value);
    DDX_Radio(pDX, IDC_RDO_MALE, m_Gender);
}

BEGIN_MESSAGE_MAP(CControlsDlg, CDialog)
    ON_BN_CLICKED(IDC_RDO_MALE, OnBnClickedRdoMale)
    ON_BN_CLICKED(IDC_RDO_FEMALE, OnBnClickedRdoFemale)
    ON_BN_CLICKED(IDC_RDO_DONTKNOW, OnBnClickedRdoDontknow)
END_MESSAGE_MAP()

// CControlsDlg message handlers
void CControlsDlg::UpdateChoice()
{
    UpdateData();
    int Value;

    switch(m_Gender)
    {
    case 0:
        Value = 0;
        break;

    case 1:
        Value = 1;
        break;

    case 2:
        Value = 2;
        break;
    }

    m_Value.Format("%d", Value);

    UpdateData(FALSE);
}

void CControlsDlg::OnBnClickedRdoMale()
{
    // TODO: Add your control notification handler code here
    UpdateChoice();
}

void CControlsDlg::OnBnClickedRdoFemale()
{
    // TODO: Add your control notification handler code here
    UpdateChoice();
}
```





void CControlsDlg::OnBnClickedRdoDontKnow()
{
    // TODO: Add your control notification handler code here
    UpdateChoice();
}

## 实践学习：实现单选按钮

- 1. 当店员单击容器单选按钮时，我们将根据所选容器更改右侧图片。
- 在容器订单对话框类的头文件中，声明一个名为 ContSelected 且类型为 int 的成员变量

```
private:
    int Selected;
};
```

- 2. 生成对话框的 WM_PAINT 消息并按如下方式实现：

```
void CIceCreamOrderDlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting
    // TODO: Add your message handler code here
    // Do not call CDialog::OnPaint() for painting messages
    CBitmap Bmp;
    switch(Selected)
    {
    case 0:
        Bmp.LoadBitmap(IDB_CUP);
        m_Picture.SetBitmap(Bmp);
        break;
    case 1:
        Bmp.LoadBitmap(IDB_CONE);
        m_Picture.SetBitmap(Bmp);
        break;
    case 2:
        Bmp.LoadBitmap(IDB_BOWL);
        m_Picture.SetBitmap(Bmp);
        break;
    }
}
```

- 3. 在对话框上，右键单击 Cup 单选按钮
- 如果您使用的是 MSVC 6，请单击 Events
- 如果您使用的是 MSVC 7，请单击 Add Event Handler

- 4. 将消息类型选择为 BN_CLICKED。接受事件名称为 OnBnClickedContainer

- 5. 如果您使用的是 MSVC 6，请单击 Add Handler，接受名称并单击 Edit Existing
- 如果使用 MSVC 7，请单击 Edit Code

- 6. 同样，为 Cone 和 Bowl 单选按钮添加 BN_CLICKED 事件

- 7. 按如下方式实现事件：

```
void CIceCreamOrderDlg::OnBnClickedContainer()
{
    // TODO: Add your control notification handler code here
    // The first radio button was selected
    Selected = 0;

    // Get the rectangle that holds the picture
    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    // Repaint the picture
    InvalidateRect(&PicArea);
}
```

```
void CIceCreamOrderDlg::OnBnClickedRdoCone()
{
    // TODO: Add your control notification handler code here
    // the second radio button was selected
    Selected = 1;

    // Get the rectangle that holds the picture
    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    // Repaint the picture
    InvalidateRect(&PicArea);
}
```

```
void CIceCreamOrderDlg::OnBnClickedRdoBowl()
{
    // TODO: Add your control notification handler code here
    // The third radio button was selected
    Selected = 2;

    // Get the rectangle that holds the picture
    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    // Repaint the picture
    InvalidateRect(&PicArea);
}
```

- 8. 运行应用程序并测试容器单选按钮

- 9. 要处理订单，请向 CIceCreamOrderDlg 类添加一个新的成员函数。将其类型设置为 void，名称设置为 ProcessOrder

![](img/8d750926e7c1e0d6ded8725292a4384d_614_0.png)

- 10. 按如下方式实现该方法：

```
// This is the central function that the other controls will refer to
```

```
void CIceCreamOrderDlg::ProcessOrder(void)
{
    double PriceFlavor, PriceContainer, PriceIngredient;
    double TotalPrice;

    int ContainerSelected = GetCheckedRadioButton(IDC_CONTAINER, IDC_RDO_BOWL);

    if( ContainerSelected == IDC_CONTAINER )
        PriceContainer = 0.35;
    else if( ContainerSelected == IDC_RDO_CONE )
        PriceContainer = 0.55;
    else if( ContainerSelected == IDC_RDO_BOWL )
        PriceContainer = 0.75;

    int IngredientSelected = GetCheckedRadioButton(IDC_INGREDIENT, IDC_RDO_MIXEDNUTS);

    if( IngredientSelected == IDC_INGREDIENT )
        PriceIngredient = 0.00;
    else if( IngredientSelected == IDC_RDO_MM )
        PriceIngredient = 0.55;
    else if( IngredientSelected == IDC_RDO_MIXEDNUTS )
        PriceIngredient = 0.75;

    int NumberOfScoops = GetCheckedRadioButton(IDC_SCOOPS, IDC_SCOOPS_THREE);
    if( NumberOfScoops == IDC_SCOOPS )
        PriceFlavor = 2.25;
    else if( NumberOfScoops == IDC_SCOOPS_TWO )
        PriceFlavor = 3.50;
    else if( NumberOfScoops == IDC_SCOOPS_THREE )
        PriceFlavor = 4.25;

    TotalPrice = PriceContainer + PriceFlavor + PriceIngredient;

    m_Price.Format("$%.2f", TotalPrice);
    UpdateData( FALSE );
}
```

- 11. 为确保用户单击单选按钮时始终调用新的成员函数，请双击对话框中的每个单选按钮并接受建议的事件名称。当客户下订单并要求将冰淇淋放在蛋筒或杯子中时，由于蛋筒或杯子的大小限制，无法容纳三球冰淇淋。因此，如果店员根据客户的要求选择了 Cone 或 Cup 单选按钮，我们可以禁用 Three 单选按钮。在此过程中，我们必须检查用户之前是否已选择了 Three 单选按钮。如果已选择该按钮，我们应取消选择它并选择 One 单选按钮，以便店员有时间选择 One 或 Two 单选按钮。要实现此行为，请按如下方式更改上述事件：

```
void CIceCreamOrderDlg::OnBnClickedContainer()
{
    // TODO: Add your control notification handler code here
    // The first radio button was selected
    Selected = 0;

    // Get the rectangle that holds the picture
    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    // Repaint the picture
    InvalidateRect(&PicArea);

    CButton *rdoThree;

    rdoThree = reinterpret_cast<CButton *>(GetDlgItem(IDC_SCOOPS_THREE));
    rdoThree->EnableWindow(FALSE);

    // Check whether it is checked
    int CheckedButton = rdoThree->GetCheck();

    // If it is checked
    //( CheckedButton == 1 ) // then select the One radio button
    CheckRadioButton(IDC_SCOOPS, IDC_SCOOPS_THREE, IDC_SCOOPS);

    ProcessOrder();
}
```

```
void CIceCreamOrderDlg::OnBnClickedRdoCone()
{
    // TODO: Add your control notification handler code here
    // The second radio button was selected
    Selected = 1;
    // Let the UpdatePicture() method change the picture

    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    InvalidateRect(&PicArea);

    CButton *rdoThree;

    rdoThree = reinterpret_cast<CButton *>(GetDlgItem(IDC_SCOOPS_THREE));
    rdoThree->EnableWindow(FALSE);

    // Check whether it is checked
    int CheckedButton = rdoThree->GetCheck();

    // If it is checked
    //( CheckedButton == 1 ) // then select the One radio button
    CheckRadioButton(IDC_SCOOPS, IDC_SCOOPS_THREE, IDC_SCOOPS);

    ProcessOrder();
}
```

```
void CIceCreamOrderDlg::OnBnClickedRdoBowl()
{
    // TODO: Add your control notification handler code here
    // The third radio button was selected
    Selected = 2;

    CRect PicArea;
    m_Picture.GetWindowRect(&PicArea);
    InvalidateRect(&PicArea);

    CButton *rdoThree;

    // Get a handle to the Three radio button
    rdoThree = reinterpret_cast<CButton *>(GetDlgItem(IDC_SCOOPS_THREE));

    // Disable the Three radio button
    rdoThree->EnableWindow(TRUE);

    ProcessOrder();
}
```

- 12. 在每个事件中调用上述成员函数。以下是一个示例（为节省打印纸张）：

```
void CIceCreamOrderDlg::OnBnClickedFlavors()
{
    // TODO: Add your control notification handler code here
    ProcessOrder();
}
```

- 13. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_617_0.png)

- 14. 返回 MSVC

### 19.2 复选框

### 19.2.1 简介

复选框是一种 Windows 控件，允许用户将某项的值设置或更改为 true 或 false。该控件显示为一个小方块 □。单击此空方块时，它会被标记为勾选符号 ☑。这两种状态控制复选框为已选中 ☑ 或未选中 □。

与单选按钮一样，复选框不指示其用途。因此，它通常伴随一个显示明确且有用字符串的标签。标签可以放置在方形框的任一部分，具体取决于实现它的程序员。

与实现互斥选择的单选按钮不同，复选框可以单独出现，也可以成组出现。当复选框与其他类似控件一起出现在组中时，它表现出完全独立的行为，并且必须作为其自身实体来实现。这意味着单击复选框不会影响其他控件。

## 实践学习：介绍复选框

- 1. 启动一个名为 FastFood 的新基于对话框的应用程序，并将对话框标题设置为 Fast Food Restaurant – Customer Menu

- 2. 删除 TODO 行

- 3. 按如下方式设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_618_0.png)

| 控件 | ID | 标题 | 其他属性 |
|---|---|---|---|
| 组框 | 不关心 | 面包 | 组 = True |
| 单选按钮 | IDC_BREAD | &圆面包 | 左侧文本 = True |
| 单选按钮 | IDC_ROLL | &卷 | 左侧文本 = True |
| 组框 | 不关心 | 肉 | |
| 单选按钮 | IDC_MEAT | 牛肉&肉饼 | 组 = True 左侧文本 = True |
| 单选按钮 | IDC_GRILLED_CHICKEN | &烤鸡 | 左侧文本 = True |
| 单选按钮 | IDC_CHICKEN_BREAST | &鸡胸肉 | 左侧文本 = True |
| 组框 | 不关心 | 配料 | |

- 4. 按如下方式更改 IDR_MAINFRAME 图标的设计：





- 5. 保存所有

#### 19.2.2 复选框属性

要向应用程序提供复选框，在控件工具箱中，单击 **复选框** 按钮 ![icon]，然后单击对话框或窗体上的所需区域。如果需要不止一个复选框，可以根据需要继续添加。

与单选按钮一样，复选框是一个只有样式不同的按钮。因此，它与单选按钮具有相同的特性。这意味着我们可以简单地避免重复我们为单选控件审阅过的描述。

与单选按钮一样，复选框的伴随标签可以出现在方框的左侧或右侧。此外，可以使用 **水平对齐** 或 **垂直对齐** 属性控制其标签的水平和垂直对齐方式。

我们看到，单选按钮可以显示为带有 3D 边框的常规命令按钮。此功能也适用于复选框。当带有 **推钮式** 属性的复选框处于弹起状态并被单击时，它将保持按下状态，直到再次单击，而不考虑其他控件的外观。请记住，即使复选框出现在组中，它也独立于其他控件行为。

复选框可以处于选中或未选中状态。作为控件，复选框为其外观添加了第三种状态。它不必明确显示为选中或未选中，而可以显示为“半选中”。这被视为第三种状态。要将此行为应用于复选框，请将其 **三态** 属性设置为 True，或向其添加 BS_3STATE 样式：

设置了三态属性或具有 BS_3STATE 样式的复选框，可以显示为选中、未选中或置灰。使用此类复选框时，用户可能需要单击控件三次才能获得所需状态。

## 实践学习：创建复选框

- 1. 向应用程序添加新的对话框资源
- 2. 将其 ID 更改为 IDD_INGREDIENTS，将其 Caption 更改为食材选择。设计方法如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_620_1.png)

- 3. 向对话框添加组框控件并删除其标题
- 4. 在控件工具栏上，单击复选框按钮，然后单击新添加的组框内部
- 5. 将其 ID 更改为 IDC_CHK_LETTUCE，并将其 Caption 更改为 &生菜
- 6. 将其 Left Text 设置为 True 或选中
- 7. 在第一个复选框下方添加另一个复选框。将其 ID 设置为 IDC_CHK_ONION，将其 Caption 设置为 &洋葱，并将其 Left Text 属性设置为 True
- 8. 在第一个复选框下方添加另一个复选框。将其 ID 设置为 IDC_CHK_TOMATO，将其 Caption 设置为 &西红柿，并将其 Left Text 属性设置为 True
- 9. 在第一个复选框下方添加另一个复选框。将其 ID 设置为 IDC_CHK_PICKLES，将其 Caption 设置为 &酸黄瓜，并将其 Left Text 属性设置为 True
- 10. 为基于 CDialog 且名为 CIngredientsDlg 的对话框添加类
- 11. 为每个复选框添加值变量，如下所示：

| ID | 值变量 | ID | 值变量 |
|---|---|---|---|
| IDC_CHK_LETTUCE | m_bLettuce | IDC_CHK_ONION | m_bOnion |
| IDC_CHK_TOMATO | m_bTomato | IDC_CHK_PICKLES | m_bPickles |

- 12. 显示主对话框（客户菜单）
- 13. 在 Ingredients 组框内的顶部区域添加一个复选框
- 14. 将新控件的 ID 设置为 IDC_CHK_REGULARS
- 15. 将其 Caption 更改为 &常规项
- 16. 将其 Left Text 属性设置为 True 或选中
- 17. 将其三态属性设置为 True
- 18. 按如下方式完成对话框的设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_621_0.png)

| 控件 | ID | 标题 | 其他属性 |
|---|---|---|---|
| 组框 | Ingredients | 食材 | |
| 复选框 | IDC_CHK_REGULARS | &常规项 | 左文本 = True |
| 复选框 | IDC_CHK_SWEETENER | &甜味剂 | 左文本 = True |
| 复选框 | IDC_CHK_CHEESE | C&奶酪 | 左文本 = True |
| 复选框 | IDC_CHK_BACON | B&培根 | 左文本 = True |
| 组框 | Don't Care | 选项 | |
| 按钮 | IDC_INGREDIENTS | &食材 | |
| 单选按钮 | IDC_OPTIONS | &蛋黄酱 | 组 = True<br>左文本 = True |
| 单选按钮 | IDC_KETCHUP | &番茄酱 | 左文本 = True |
| 单选按钮 | IDC_MUSTARD | 芥&末 | 左文本 = True |
| 图片 | | | 颜色 = 浮雕<br>模式框 = True |
| 静态文本 | | 总价： | |
| 编辑框 | IDC_TOTAL_PRICE | | 对齐文本 = 右 |

- 19. 为所有非 IDC_STATIC 控件添加控件变量，名称如下：

| ID | 控件变量 | ID | 控件变量 |
|---|---|---|---|
| IDC_BREAD | m_Bread | IDC_MEAT | m_Meat |
| IDC_REGULARS | m_Regulars | IDC_SWEETENER | m_Sweetener |
| IDC_CHEESE | m_Cheese | IDC_BACON | m_Bacon |
| IDC_INGREDIENTS | m_Ingredients | IDC_OPTIONS | m_SweetOptions |
| IDC_TOTAL_PRICE | m_TotalPrice | | |

- 20. 根据目前所学知识，要创建基本三明治，在主对话框类的 OnInitDialog() 事件中，键入以下内容：

```
BOOL CFastFoodDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	...
	// TODO: Add extra initialization here
	m_Bread.SetCheck(1);
	m_Meat.SetCheck(1);
	m_SweetOptions.SetCheck(1);
	m_TotalPrice.SetWindowText("$2.35");
	return TRUE; // return TRUE unless you set the focus to a control
}
```

- 21. 为 Ingredients 按钮添加 BN_CLICKED 事件，并按如下方式实现：

```
// FastFoodDlg.cpp : implementation file
//
#include "stdafx.h"
#include "FastFood1.h"
#include "FastFoodDlg.h"
#include "IngredientsDlg.h"
#ifdef _DEBUG
#define new DEBUG_NEW
#endif
...
void CFastFoodDlg::OnBnClickedBtnIngredients()
{
	// TODO: Add your control notification handler code here
	IngredientsDlg Dlg;
	Dlg.DoModal();
}
```

- 22. 测试应用程序

#### 19.2.3 复选框方法

与单选按钮一样，复选框基于 CButton 类。因此，要以编程方式创建复选框，请使用其构造函数声明 CButton 变量或指针。示例如下：

```
CButton *HotTempered = new CButton;
```

在声明 CButton 变量或指针后，可以调用其 Create() 方法来初始化控件。语法与单选按钮相同。要使按钮成为复选框，其样式必须包含 BS_CHECKBOX 样式。如果希望控件在单击时显示或隐藏复选标记，请使用 BS_AUTOCHECKBOX 样式创建它。

```
BOOL CCheckBoxes::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CButton *chkDay[5];

    chkDay[0] = new CButton;
    chkDay[0]->Create("&Monday", WS_CHILD | WS_VISIBLE |
        BS_AUTOCHECKBOX | BS_LEFTTEXT,
        CRect(20, 40, 140, 55), this, 0x11);

    chkDay[1] = new CButton;
    chkDay[1]->Create("&Tuesday", WS_CHILD | WS_VISIBLE |
        BS_AUTOCHECKBOX | BS_LEFTTEXT,
        CRect(20, 60, 140, 75), this, 0x12);

    chkDay[2] = new CButton;
    chkDay[2]->Create("&Wednesday", WS_CHILD | WS_VISIBLE |
        BS_AUTOCHECKBOX | BS_LEFTTEXT,
        CRect(20, 80, 140, 95), this, 0x13);

    chkDay[3] = new CButton;
    chkDay[3]->Create("&Thursday", WS_CHILD | WS_VISIBLE |
        BS_AUTOCHECKBOX | BS_LEFTTEXT,
        CRect(20, 100, 140, 115), this, 0x14);

    chkDay[4] = new CButton;
    chkDay[4]->Create("&Friday", WS_CHILD | WS_VISIBLE |
        BS_AUTOCHECKBOX | BS_LEFTTEXT,
        CRect(20, 120, 140, 135), this, 0x15);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_623_0.png)

我们已经提到，复选框可以处于三种状态之一：选中、未选中或置灰。如果要将其中一种状态应用于此类复选框，即以编程方式选中、取消选中或使其置灰，可以调用 CWnd::CheckDlgButton() 方法，其语法为：

```
void CheckDlgButton( int nIDButton, UINT nCheck );
```





nIDButton 参数是要修改其状态的复选框的标识符。nCheck 参数是要应用的值。它可以具有以下值之一：

| 状态值 | 说明 |
|---|---|
| BST_UN_CHECKED | 将完全删除复选标记 |
| BST_CHECKED | 按钮将被选中 |
| BST_INDETERMINATE | 控件的方框中将出现一个变暗的选中标记。如果未设置三态属性或未将 BS_3STATE 样式应用于控件，则将忽略此值 |

下面是一个示例，当对话框出现时，它会自动将复选框设置为变暗外观：

```
BOOL CCheckBoxes::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CheckDlgButton(IDC_CHECK_PHYSICAL, BST_INDETERMINATE);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

或者，要更改复选框的状态，可以调用 CButton::SetCheck() 并传递上述状态值之一。对于复选框，要设置变暗的复选标记，下面是一个示例：

```
BOOL CCheckBoxes::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CButton *ChkPhysical = new CButton;
    ChkPhysical = reinterpret_cast<CButton *>(GetDlgItem(IDC_CHECK_PHYSICAL));
    ChkPhysical->SetCheck(BST_INDETERMINATE);
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

要获取复选框的当前状态，可以调用 CWnd::IsDlgButtonChecked() 方法。如果方框中出现复选标记，该方法将返回 1。如果方框为空，该方法返回 0。如果复选框控件具有 BS_3STATE 样式，该方法可以返回 2 以指示方框中出现的复选标记是变暗的。

## 实践学习：实现复选框

- 1. 要显示至少选择了一种甜味剂酱料，请在主（客户菜单）对话框的 OnInitDialog() 事件中调用 CheckDlgButton() 方法。将其传递给 Sweetener 控件的 ID 和 BST_CHECKED 常量

- 2. 要显示三明治默认选择了一些配料，请调用 CheckDlgButton() 方法。将其传递给 Regulars 控件的 ID 和 BST_INDETERMINATE 常量：

```
BOOL CFastFoodDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    ...

    // TODO: Add extra initialization here
    m_Bread.SetCheck(1);
    m_Meat.SetCheck(1);
    m_SweetOptions.SetCheck(1);
    m_TotalPrice.SetWindowText("$2.35");

    CheckDlgButton(IDC_CHK_SWEETENER, BST_CHECKED);
    CheckDlgButton(IDC_CHK_REGULARS, BST_INDETERMINATE);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 3. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_625_0.png)

- 4. 关闭对话框并返回到 MSVC

- 5. 为配料对话框添加 OnInitDialog 事件（如果您使用的是 MSVC 6，请显示 ClassWizard，选择 CIngredientsDlg 类，并在消息列表中双击 WM_INITDIALOG。如果您使用的是 MSVC 7，在类视图中单击 CIngredientsDlg，在属性窗口中单击重写按钮，然后单击 OnInitDialog 组合框的箭头并选择组合框中的唯一项）

- 6. 按如下方式实现该事件：

```
BOOL CIngredientsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CheckDlgButton(IDC_CHK_LETTUCE, BST_CHECKED);
    CheckDlgButton(IDC_CHK_TOMATO, BST_CHECKED);

    return TRUE;  // return TRUE unless you set the focus to a control
              // EXCEPTION: OCX Property Pages should return FALSE
}
```

- 7. 运行程序并单击配料按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_626_0.png)

- 8. 返回到 MSVC

#### 19.2.4 复选框事件

与所有其他 MFC 按钮一样，复选框本机只能发送单击和双击消息。这些消息分别是 BN_CLICKED 和 BN_DOUBLECLICKED，当用户单击或双击控件时产生。如果需要，可以使用父窗口的事件，也可以手动编写消息代码。

## 实践学习：使用复选框消息

- 1. 如果用户完全移除了 Sweetener 控件上的复选标记，这表明客户不希望三明治上有此项。因此，应禁用 Options 组中的单选按钮。当用户单击复选框时，无论该控件是否已被选中，都会发送 BN_CLICKED 消息。因此，在这种情况下，您首先应该做的是检查复选按钮的状态，然后相应地实现行为。显示客户菜单对话框。右键单击 Sweetener 控件

- 2. 如果您使用的是 MSVC 6，请单击 Events；如果您使用的是 MSVC 7，请单击 Add Event Handler

- 3. 如果您使用的是 MSVC 6，请双击 BN_CLICKED。接受建议的名称。单击 OK 并单击 Add And Edit。如果您使用的是 MSVC 7，请确保消息类型设置为 BN_CLICKED，类列表设置为 CFastFoodDlg。然后单击 Add And Edit

- 4. 按如下方式实现该事件：

```
void CFastFoodDlg::OnBnClickedChkSweetener()
{
    // TODO: Add your control notification handler code here
    // Get the state of the Sweetener check box
    int CurState = IsDlgButtonChecked(IDC_CHK_SWEETENER);

    // Get a handle to the radio buttons of the Options group
    CWnd *rdoKetchup, *rdoMustard;
    rdoKetchup = reinterpret_cast<CButton *>(GetDlgItem(IDC_KETCHUP));
    rdoMustard = reinterpret_cast<CButton *>(GetDlgItem(IDC_MUSTARD));

    // If the Sweetener check box is not checked
    if (CurState == 0 )
    {
        // Disable the Options radio buttons
        m_SweetOptions.EnableWindow(FALSE);
        rdoKetchup->EnableWindow(FALSE);
        rdoMustard->EnableWindow(FALSE);
    }
    else
    {
        // Otherwise, enable the Options radio buttons
        m_SweetOptions.EnableWindow(TRUE);
        rdoKetchup->EnableWindow(TRUE);
        rdoMustard->EnableWindow(TRUE);
    }
}
```

- 5. 现在，我们将在配料方面给用户完全或更多的控制权。当 Regulars 复选框根本未被选中时，未选择任何基本配料；当此控件被选中时，所有配料都将添加到三明治中。如果至少选择了一种配料且至少有一种配料未被选中，Regulars 复选框应呈现变暗状态。要实现此功能，首先访问 CIngredientsDlg 类的 OnInitDialog() 事件并删除其复选框的初始化：

```
BOOL CIngredientsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	// TODO: Add extra initialization here
	// CheckDlgButton(IDC_CHK_LETTUCE, BST_CHECKED);
	// CheckDlgButton(IDC_CHK_TOMATO, BST_CHECKED);

	return TRUE; // return TRUE unless you set the focus to a control
	// EXCEPTION: OCX Property Pages should return FALSE
}
```

- 6. 当用户单击配料按钮时，我们将显示配料选择对话框并允许用户选择配料。如果用户单击 OK 以关闭对话框，我们将应用上述场景。访问主对话框的 OnBnClickedBtnIngredients() 事件并按如下方式更改其代码：

```
void CFastFoodDlg::OnBnClickedBtnIngredients()
{
	// TODO: Add your control notification handler code here
	// Check the Ingredients check box state
	int IngredientsState = IsDlgButtonChecked(IDC_CHK_REGULARS);

	// A variable for the Ingredients dialog box
	CIngredientsDlg Dlg;// = new CIngredientsDlg;
	// Before displaying the dialog box, synchronize its
	// check boxes with the state of the Ingredients check box
	// If the Ingredients check box is not checked at all
	// (IngredientsState == 0)
	{
	    // then uncheck all the check boxes of the Ingredients dialog
	    Dlg.m_bLettuce = FALSE;
	    Dlg.m_bOnion = FALSE;
	    Dlg.m_bTomato = FALSE;
	    Dlg.m_bPickles = FALSE;
	} // If the Ingredients check box is checked
	else if( IngredientsState == 1 )
	{
	    // then check all the check boxes of the Ingredients dialog
	    Dlg.m_bLettuce = TRUE;
	    Dlg.m_bOnion = TRUE;
	    Dlg.m_bTomato = TRUE;
	    Dlg.m_bPickles = TRUE;
	} // Since the Ingredients check box appears indeterminate,
	else if( IngredientsState == 2 )
	{
	    // select the lettuce and the tomato
	    Dlg.m_bLettuce = TRUE;
	    Dlg.m_bOnion = FALSE;
	    Dlg.m_bTomato = TRUE;
	    Dlg.m_bPickles = FALSE;
	}
	// Now is the time to display the dialog box:
	// Call the Ingredients Selection dialog box for the user
	// If the user clicked OK when closing the dialog box,
	if( Dlg.DoModal() == IDOK )
	{
	    // if no check box is checked
	    if( (Dlg.m_bLettuce == FALSE) &&
	        (Dlg.m_bOnion == FALSE) &&
	        (Dlg.m_bTomato == FALSE) &&
	        (Dlg.m_bPickles == FALSE) )
	        m_Regulars.SetCheck(0); // then uncheck this one
	    // if all check boxes are checked
	    else if( (Dlg.m_bLettuce == TRUE) &&
	             (Dlg.m_bOnion == TRUE) &&
	             (Dlg.m_bTomato == TRUE) &&
	             (Dlg.m_bPickles == TRUE) )
	        m_Regulars.SetCheck(1); // then check this one
	    else // if at least one check box is checked and at one is unchecked
	        m_Regulars.SetCheck(2); // then set this one as indeterminate
	} // If the user clicked Cancel, don't do nothing
}
```

- 7. 现在我们可以计算三明治的价格。在 CFastFoodDlg 类中，声明一个类型为 void 且名为 EvaluatePrice 的成员函数

```
private:
void EvaluatePrice(void);
};

```





- 8. 按以下方法实现该方法：

```
void CFastFoodDlg::EvaluatePrice(void)
{
    double PriceBread, PriceMeat,
           PriceCheese, PriceBacon, TotalPrice;

    // The price of bread is $0.85
    PriceBread = 0.85;

    // To get the price of the meat, find out what button
    // is selected in the Meat group box
    switch(GetCheckedRadioButton(IDC_MEAT, IDC_CHICKEN_BREAST))
    {
    case IDC_MEAT:
        // The beef patty is $1.50
        PriceMeat = 1.50;
        break;

    case IDC_GRILLED_CHICKEN:
    case IDC_CHICKEN_BREAST:
        // Chicken breast and grilled chicken are $1.80 each
        PriceMeat = 1.80;
        break;

    default: // Why are we adding this?
        PriceMeat = 0.00;
    }

    // There is no extra cost for the Regular ingredients
    // and nothing to add for the sweetener

    // On the other hand,
    // If the customer wants cheese, $0.30 is added to the price
    if( IsDlgButtonChecked(IDC_CHK_CHEESE) == 1 )
        PriceCheese = 0.30;
    else // otherwise, the customer don't want no cheese
        PriceCheese = 0.00;

    // If the customer wants bacon, $0.45 is added to the price
    if( IsDlgButtonChecked(IDC_CHK_BACON) == 1 )
        PriceBacon = 0.45;
    else
        PriceBacon = 0.00;

    // Now, we can calculate the total price
    TotalPrice = PriceBread + PriceMeat + PriceCheese + PriceBacon;
    // Convert the price to a null-terminated string
    char StrTotalPrice[10];
    sprintf(StrTotalPrice, "$%2.2f", TotalPrice);
    // Display the price
    m_TotalPrice.SetWindowText(StrTotalPrice);
}
```

- 9. 为了在用户做出新选择时实时更新价格及其显示，请为 IDC_MEAT、IDC_GRILLED_CHICKEN、IDC_CHICKEN_BREAST、IDC_CHK_CHEESE 和 IDC_CHK_BACON 复选框生成 BN_CLICKED 消息

- 10. 在每个处理程序中，只需调用上述 EvaluatePrice() 方法。以下是两个示例，以节省打印纸张：

```
void CFastFoodDlg::OnBnClickedGrilledChicken()
{
    // TODO: Add your control notification handler code here
    EvaluatePrice();
}
void CFastFoodDlg::OnBnClickedChickenBreast()
{
    // TODO: Add your control notification handler code here
    EvaluatePrice();
}
void CFastFoodDlg::OnBnClickedChkCheese()
{
    // TODO: Add your control notification handler code here
    EvaluatePrice();
}
void CFastFoodDlg::OnBnClickedChkBacon()
{
    // TODO: Add your control notification handler code here
    EvaluatePrice();
}
```

- 11. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_630_0.png)

- 12. 关闭对话框并返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_632_0.png)

## 第 20 章：基于列表的控件

- 列表框

- 组合框

### 20.1 列表框

### 20.1.1 概述

![](img/8d750926e7c1e0d6ded8725292a4384d_633_0.png)

列表框呈现一个可供选择的项目列表。每个项目显示在一行上。用户通过在列表中单击来进行选择。单击后，鼠标落在其上的项目或行会变为高亮，指示该项目是当前选择。一旦选择了某个项目，要进行不同的选择，用户会单击另一个项目。用户还可以按上下箭头键在列表中导航并进行选择。

就项目选择而言，列表框分为两种类型：单选和多选。

使用列表框的主要原因之一是向用户显示项目列表。有时列表会非常大。如果列表长于控件可用空间，操作系统将提供一个滚动条，允许用户上下导航以访问列表中的所有项目。因此，您可以决定在列表中显示多少个项目。

使用列表框的主要原因之一是向用户显示项目列表。有时列表会非常大。如果列表长于控件可用空间，操作系统将提供一个滚动条，允许用户上下导航以访问列表中的所有项目。因此，您可以决定在列表中显示多少个项目。

### 实践学习：介绍列表框

- 1. 启动一个名为 TableWizard 的新 MFC 应用程序
- 2. 将其创建为基于对话框的应用程序，并将对话框标题设置为 Table Wizard
- 3. 在工具箱中，单击组框控件，然后单击对话框左上角区域
- 4. 将其标题更改为 Categories
- 5. 在工具箱中，单击单选按钮控件，然后在对话框的组框中单击
- 6. 将其 ID 更改为 IDC_RDO_BUSINESS，标题更改为 &Business
- 7. 检查单选按钮的 Group 属性，或将此属性设置为 True
- 8. 为 IDC_RDO_BUSINESS 添加 CButton 控件变量，将其命名为 m_SelectBusiness
- 9. 在 Business 控件下方添加另一个单选按钮。将其 ID 更改为 IDC_RDO_PERSONAL，标题更改为 &Personal
- 10. 检查单选按钮的 Group 复选框，或将 Group 属性设置为 True
- 11. 为新单选按钮添加名为 m_SelectPersonal 的 CButton 控件变量
- 12. 取消选中 IDC_RDO_PERSONAL 单选按钮的 **Group** 属性，或将此属性设置为 **False**
- 13. 在工具箱中，单击静态文本按钮 **Aa**，然后单击组框下方的对话框
- 14. 将其 **标题** 更改为 **示例表格**

### 20.1.2 列表框基础知识

要在应用程序中包含列表框，可从控件工具箱单击列表框按钮，然后在父窗口上单击。MFC 列表框基于 **CListBox** 类。新添加的列表框显示为一个带有白色背景的矩形空框。

创建列表框后，用户可以通过单击列表中的项目来选择它。新选中的项目会变为高亮。如果用户单击另一个项目，之前的项目将失去高亮颜色，新项目变为高亮。默认情况下，用户一次只能选择一个项目。选择一个或多个项目的功能由 **选择** 属性控制，其默认值为 **Single**。如果您不希望用户能够从列表中选择任何项目，则有两个主要替代方案。如果将 **选择** 属性设置为 **None**，当用户单击某个项目时，会在项目周围绘制一个矩形，但不会设置高亮颜色。或者，您可以创建带有 **禁用** 属性设置为 **True** 的控件。

如果希望用户能够选择多个项目，在设计时，将 **选择** 属性设置为 **Multiple**。如果以编程方式创建控件，可以通过添加 **LBS_MULTIPLESEL** 样式来提供此功能。当列表框设置为 **多重选择** 时，要选择某个项目，用户会单击它。要选择其他项目，用户可以随后单击。如果用户单击已高亮的项目（即已选中的项目），该项目将被选中，同时失去高亮颜色。用户可以继续使用此功能来构建所需的列表。

Microsoft Windows 允许用户通过鼠标单击和键盘的组合来选择列表框上的项目（实际上也是许多其他基于列表的控件或视图上的项目）。要选择一系列项目，用户可以按住 Shift 键不放。然后单击另一范围中的某个项目并释放 Shift。两次单击之间的所有项目都将被选中。要随机选择项目，用户可以按住 Ctrl 键不放。然后单击每个所需项目，这将创建一系列累积选择。要提供此功能，在设计时，可以将 **选择** 属性设置为 **Extended**。如果以编程方式创建列表框，请向其添加 **LBS_EXTENDEDSEL** 样式。

在构建列表框的项目列表时，默认情况下，项目会按字母顺序重新排列。即使向已创建的列表添加项目，新项目也会被添加到正确的位置。这种排列意味着列表已排序。是否对列表框进行排序由 **LBS_SORT** 样式控制。如果希望项目保持其添加时的位置，请将 **排序** 属性设置为 True。

### 实践学习：创建列表框

- 1. 在工具箱中，单击列表框按钮，然后单击组框下方的对话框。





- 2. 将其 ID 更改为 IDC_SAMPLE_TABLES
- 3. 删除 Sort 属性上的复选框，或将其设置为 False
- 4. 为 IDC_SAMPLE_TABLES 列表框添加控件变量，并将其命名为 m_SampleTables

- 5. 在 CTableWizardDlg 类的头文件中，按如下方式声明两个常量 CString 数组：

```
const CString Business[] = { "Contacts", "Customers", "Employees",
"Products", "Orders", "Suppliers",
"Payments", "Invoices", "Projects",
"Events", "Transactions" };

const CString Personal[] = { "Addresses", "Video Collection",
"Authors", "Books", "Categories",
"Music Collection", "Investments" };
```

- 6. 在类的末尾，按如下方式声明两个私有整数变量：

```
private:
// Variables used to hold the number of items in their respective array
int SizeBusiness;
int SizePersonal;
};
```

- 7. 全部保存

#### 20.1.3 列表框方法

列表框基于 CListBox 类。因此，如果要以编程方式创建列表框，请使用其构造函数声明 CListBox 变量或指针。要初始化控件，请调用其 Create() 方法。示例如下：

```
void CExoListBox1View::OnInitialUpdate()
{
    CFormView::OnInitialUpdate();
    GetParentFrame()->RecalcLayout();
    ResizeParentToFit();

    CListBox *m_SimpleList = new CListBox;
    m_SimpleList->Create(WS_CHILD | WS_VISIBLE | WS_VSCROLL,
    CRect(20, 20, 120, 120), this, 0x118);
```

添加列表框后，可以使用项对其进行“填充”。这是通过调用 CListBox::AddString() 方法完成的。其语法为：

```
int AddString(LPCTSTR lpszItem);
```

此方法期望以空字符结尾的字符串作为参数，并将此参数添加到控件中。要添加更多项，必须为每个所需项调用此方法。示例如下：

```
void CExoListBox1View::OnInitialUpdate()
{
    CFormView::OnInitialUpdate();
    GetParentFrame()->RecalcLayout();
    ResizeParentToFit();

    m_ListOfStudents.AddString("Jules Nsang");
    m_ListOfStudents.AddString("George Young");
    m_ListOfStudents.AddString("Christine Larson");
    m_ListOfStudents.AddString("James Carlin");
    m_ListOfStudents.AddString("Annette Simms");
    m_ListOfStudents.AddString("Ernestine Whitfield");
    m_ListOfStudents.AddString("Paulina Ngono");
    m_ListOfStudents.AddString("Lester Gramms");
    m_ListOfStudents.AddString("Daniela Parent");
    m_ListOfStudents.AddString("Hermine Krantz");
    m_ListOfStudents.AddString("Faustin Nguyen");
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_636_0.png)

列表框的项按从零开始的数组排列。顶部项的索引为零。第二项的索引为 1，以此类推。虽然项似乎被随机添加到列表中，但其新位置取决于列表是否已排序。如果列表已排序，则每个新项将添加到其字母顺序位置。如果列表未排序，则每个项将添加到列表顶部，仿佛它是第一项。其他项随后会被“下移”。如果列表未排序，您可以在所选位置添加项。这是使用 CListBox::InsertString() 方法完成的，其语法为：

```
int InsertString(int nIndex, LPCTSTR lpszItem);
```

lpszItem 参数是要添加到列表的字符串。nIndex 参数指定从零开始列表中的新位置。如果将其传递为 0，则 lpszItem 将成为列表中的第一项。如果将其传递为 -1，则 lpszItem 将添加到列表末尾，除非列表为空。

基于此，要从列表中删除一项，请将其索引传递给 CListBox::DeleteString() 方法。其语法为：

```
int DeleteString(UINT nIndex);
```

例如，要删除列表的第二项，请向此方法传递值 1。如果要删除控件的所有项，请调用 **CListBox::ResetContent()** 方法。其语法为：

```
void ResetContent();
```

此方法仅清除列表框的全部内容。

随时如果要了解列表框包含的项数，请调用 **CListBox::GetCount()** 方法，其语法为：

```
int GetCount() const;
```

此方法仅返回列表中的项数。

创建列表后，您和用户可以使用其项。例如，要选择一项，用户单击它。要以编程方式选择一项，可以调用 **CListBox::SetCurSel()** 方法。其语法为：

```
int SetCurSel(int nSelect);
```

nSelect 参数指定要选择的项。要从列表框中选择第五项，可以将 nSelect 参数的值设置为 4

```
void CExoListBox1View::OnInitialUpdate()
{
    CFormView::OnInitialUpdate();
    GetParentFrame()->RecalcLayout();
    ResizeParentToFit();
    ...
    m_ListOfStudents.SetCurSel(4);
}
```

如果列表中选定了一项，并且您想知道是哪一项，可以调用 **CListBox::GetCurSel()** 方法。其语法为：

```
int GetCurSel() const;
```

## 实践学习：使用列表框方法

- 1. 按如下方式更改 OnInitDialog() 成员函数：

```
BOOL CTableWizardDlg::OnInitDialog()
{
    CDialog::OnInitDialog();
    // Set the icon for this dialog. The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE); // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon
    // TODO: Add extra initialization here
    // Select the Business radio button
    m_SelectBusiness.SetCheck(1);
    // Get the number of items in the array
    SizeBusiness = sizeof(Business) / sizeof(CString);
    SizePersonal = sizeof(Personal) / sizeof(CString);
    // Fill out the Sample Tables list with the Business items
    for(int i = 0; i < SizeBusiness; i++)
    m_SampleTables.AddString(Business[i]);
    // Select the first item in the Sample Tables list box
    m_SampleTables.SetCurSel(0);
    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. 测试您的程序

![](img/8d750926e7c1e0d6ded8725292a4384d_638_0.png)

- 3. 测试对话框后，关闭它并返回到 MSVC。

- 4. 为 IDC_RDO_BUSINESS 单选按钮添加 BN_CLICKED 事件处理程序，并将函数名更改为 OnSelectBusiness

- 5. 为 IDC_RDO_PERSONAL 单选按钮添加 BN_CLICKED 事件处理程序，并将函数名更改为 OnSelectPersonal

- 6. 按如下方式实现这两个事件：

```
void CTableWizardDlg::OnSelectBusiness()
{
    // TODO: Add your control notification handler code here
    // Empty the list
    m_SampleTables.ResetContent();
    // Fill out the list with Business items
    for(int i = 0; i < SizeBusiness; i++)
    m_SampleTables.AddString(Business[i]);
    // Select the first item in the list
    m_SampleTables.SetCurSel(0);
}
void CTableWizardDlg::OnSelectPersonal()
{
    // TODO: Add your control notification handler code here
    // Empty the lists
    m_SampleTables.ResetContent();

    // Fill out the list
    for(int i = 0; i < SizePersonal; i++)
        m_SampleTables.AddString(Personal[i]);

    // Select the first item in the list
    m_SampleTables.SetCurSel(0);
}
```

- 7. 执行程序进行测试。单击单选按钮，并确保 Sample Tables 列表框的内容会根据所选单选按钮而更改。

- 8. 测试对话框后，关闭它并返回到 MSVC。

- 9. 在组框右侧添加一个新的静态文本 A，标题为 Sample Fields

- 10. 在 Sample Fields 标签下添加一个新的列表框。将其 ID 设置为 IDC_SAMPLEFIELDS，并删除其 Sort 属性上的复选框，或将其设置为 False。

![](img/8d750926e7c1e0d6ded8725292a4384d_639_0.png)

- 11. 向 IDC_SAMPLEFIELDS 控件添加 CListBox 控件变量，并将其命名为 m_SampleFields

- 12. 在 CTableWizardDlg 类的头文件中，按如下方式声明其他 CString 数组：

```
const CString Business[] = { "Contacts", "Customers", "Employees",
    "Products", "Orders", "Suppliers",
    "Payments", "Invoices", "Projects",
    "Events", "Transactions" };

const CString Personal[] = { "Addresses", "Video Collection",
    "Authors", "Books", "Categories",
    "Music Collection", "Investments" };

const CString Contacts[] = { "MailingListID", "SocialTitle", "FirstName",
    "MiddleName", "LastName", "Suffix",
    "Nickname", "HomeAddress", "City",
```





```
"StateOrProvince", "PostalCode",
"CountryOrRegion", "HomePhone", "WorkPhone",
"Extension", "MobileNumber", "EmergencyName",
"EmergencyPhone", "Notes" );
```

```
const CString Customers[] = { "CustomerID", "CompanyName",
"CompanyAddress", "CompanyCity",
"CompanyState", "CompanyZIPCode",
"CompanyCountry", "CompanyPhone",
"BillingAddress", "FaxNumber",
"WebSite", "ContactPhone", "ContactEMail" };
```

```
const CString Employees[] = { "EmployeeID", "EmployeeNumber",
"DateHired", "Title", "FirstName",
"MI", "LastName", "Address",
"City", "State", "ZIPCode", "Country",
"HomePhone", "WorkPhone", "Extension",
"CellPhone", "EmergencyName",
"EmergencyPhone", "Comments" };
```

```
const CString Addresses[] = { "AddressID", "FirstName", "LastName",
"MaritalStatus", "Address", "City",
"StateOrProvince", "PostalCode",
"CountryOrRegion", "EmergencyName",
"EmergencyPhone", "Notes" };
```

```
const CString VideoCollection[] = { "VideoID", "VideoTitle",
"CategoryID", "Director", "Rating",
"Length", "VideoReview" };
```

```
const CString Categories[] = { "CategoryID", "Category", "Description" };
```

```
const CString Authors[] = { "AuthorID", "FullName", "Nationality",
"BirthDate", "BirthPlace",
"AliveDead", "Comments" };
```

```
const CString Books[] = { "BookID", "BookTitle", "Author", "CategoryID",
"Publisher", "YearPublished", "NumberOfPages",
"ISBNNumber", "BookReview" };
```

- 13. 在类的私有部分中，添加新的整数变量以保存数组的维度，如下所示：

```
private:
int SizeBusiness;
int SizePersonal;
int SizeContacts;
int SizeEmployees;
int SizeAddresses;
int SizeCustomers;
int SizeVideoCollection;
int SizeCategories;
int SizeAuthors;
int SizeBooks;
};
```

- 14. 访问 TableWizardDlg.cpp 源文件。
为确保“示例字段”列表最初填充正确的字段，
请按如下方式更改 OnInitDialog() 函数：

```
BOOL CTableWizardDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    // Select the Business radio button
    m_SelectBusiness.SetCheck(1);

    // Get the number of items in the array
    SizeBusiness   = sizeof(Business) / sizeof(CString);
    SizePersonal   = sizeof(Personal) / sizeof(CString);
    SizeContacts   = sizeof(Contacts) / sizeof(CString);
    SizeAddresses  = sizeof(Addresses) / sizeof(CString);
    SizeEmployees  = sizeof(Business) / sizeof(CString);
    SizeCustomers  = sizeof(Business) / sizeof(CString);
    SizeVideoCollection = sizeof(VideoCollection) / sizeof(CString);
    SizeCategories = sizeof(Categories) / sizeof(CString);
    SizeAuthors    = sizeof(Authors) / sizeof(CString);
    SizeBooks      = sizeof(Books) / sizeof(CString);

    // Fill out the Sample Tables list with the Business items
    for(int i = 0; i < SizeBusiness; i++)
        m_SampleTables.AddString(Business[i]);

    // Select the first item in the Sample Tables list box
    m_SampleTables.SetCurSel(0);

    // Fill out the Sample Fields list box
    for(int j = 0; j < SizeContacts; j++)
        m_SampleFields.AddString(Contacts[j]);

    // Select the first item in the Sample Fields list box
    m_SampleFields.SetCurSel(0);

    return TRUE;  // return TRUE  unless you set the focus to a control
}
```

- 15. 为确保在选择单选按钮时更新“示例字段”列表，请按如下方式更改 OnSelectBusiness() 和 OnSelectPersonal() 函数：

```
void CTableWizardDlg::OnSelectBusiness()
{
    // TODO: Add your control notification handler code here
    // Empty the list
    m_SampleFields.ResetContent();
    m_SampleFields.ResetContent();

    // Fill out the list with Business items
    for(int i = 0; i < SizeBusiness; i++)
        m_SampleTables.AddString(Business[i]);

    // Select the first item in the list
    m_SampleTables.SetCurSel(0);

    // Fill out the Sample Fields list and select the first item
    for(int i = 0; i < SizeContacts; i++)
    {
        m_SampleFields.AddString(Contacts[i]);
        m_SampleFields.SetCurSel(0);
    }
}

void CTableWizardDlg::OnSelectPersonal()
{
    // TODO: Add your control notification handler code here
    // Empty the lists
    m_SampleTables.ResetContent();
    m_SampleFields.ResetContent();

    // Fill out the list
    for(int i = 0; i < SizePersonal; i++)
        m_SampleTables.AddString(Personal[i]);

    // Select the first item in the list
    m_SampleTables.SetCurSel(0);

    // Fill out the Sample Fields list and select the first item
    for(int j = 0; j < SizeAddresses; j++)
    {
        m_SampleFields.AddString(Addresses[j]);
        m_SampleFields.SetCurSel(0);
    }
}
```

- 16. 测试您的程序并返回到 MSVC

#### 20.1.4 列表框消息和事件

要将列表框用作控件，它必须首先获得焦点。这可以通过第一个项目周围绘制矩形或至少选中某个项目来显示。当列表框获得焦点时，它会发送 LBN_SETFOCUS 通知消息。另一方面，一旦用户单击另一个控件或另一个应用程序，列表框将失去焦点，并相应地发送 LBN_KILLFOCUS 通知消息。

由于单击是列表框上最常执行的操作，当用户单击一个项目时，该项目将被选中。如果用户单击非多选列表框的另一个项目，由于选择即将更改，将发送 LBN_SELCHANGE 通知消息。如果选择被取消，将发送 LBN_SELCANCEL 通知消息。

如果用户双击列表框中的一个项目，将发送 LBN_DBLCLK 通知消息。

## 实践学习：探索列表框

- 1. 当用户单击“示例表格”列表框中的表格时，必须更改“示例字段”列表框的内容，并用所选表格包含的字段填充它。
- 右键单击 IDC_SAMPLE_TABLES 列表框，然后单击“添加事件处理程序”
- 2. 在“消息类型”列表中，单击 LBN_SELCHANGE，并在“类列表”中确保选中了 CTableWizardDlg
- 3. 在“函数处理程序名称”编辑框中，将名称更改为 OnChangeSampleTables

![](img/8d750926e7c1e0d6ded8725292a4384d_643_0.png)

- 4. 单击“添加和编辑”
- 5. 按如下方式实现该函数：

```
void CTableWizardDlg::OnChangeSampleTables()
{
    // TODO: Add your control notification handler code here
    // Before filling out the Sample Fields list box, empty it first
    m_SampleFields.ResetContent();

    // This string variable will identify the selected table
    CString ItemSelected;

    // Get the name of the item selected in the Sample Tables list box
    // and store it in the CString variable declared above
    m_SampleTables.GetText(m_SampleTables.GetCurSel(), ItemSelected);

    // Fill out the Sample Fields list box according to the selected table
    if( ItemSelected == "Contacts" )
    {
        for(int i = 0; i < SizeContacts; i++)
            m_SampleFields.AddString(Contacts[i]);
    }
    else if( ItemSelected == "Customers" )
    {
        for(int i = 0; i < SizeCustomers; i++)
            m_SampleFields.AddString(Customers[i]);
    }
    else if( ItemSelected == "Employees" )
    {
        for(int i = 0; i < SizeEmployees; i++)
            m_SampleFields.AddString(Employees[i]);
    }
    else if( ItemSelected == "Addresses" )
    {
        for(int i = 0; i < SizeAddresses; i++)
            m_SampleFields.AddString(Addresses[i]);
    }
    else if( ItemSelected == "VideoCollection" )
    {
        for(int i = 0; i < SizeVideoCollection; i++)
            m_SampleFields.AddString(VideoCollection[i]);
    }
    else if ( ItemSelected == "Categories" )
    {
        for(int i = 0; i < SizeCategories; i++)
            m_SampleFields.AddString(Categories[i]);
    }
    else if ( ItemSelected == "Authors" )
    {
        for(int i = 0; i < SizeAuthors; i++)
            m_SampleFields.AddString(Authors[i]);
    }
    else if ( ItemSelected == "Books" )
    {
        for(int i = 0; i < SizeBooks; i++)
            m_SampleFields.AddString(Books[i]);
    }
    else // If we didn't create a list for the selected table, show nothing
        m_SampleFields.ResetContent();
    // Select the first item, if any, in the Sample Fields list box
    m_SampleFields.SetCurSel(0);
}
```

- 6. 测试程序。单击不同的单选按钮，并单击“示例表格”列表中的不同表格
- 7. 返回到 MSVC，并按如下方式设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_644_0.png)

- 8. 在对话框右上角添加一个新的静态文本 **Aa**，并将其标题设置为 **所选字段**
- 9. 在“所选字段”标签下添加一个新的列表框 [icon]。





- 10. 将其 ID 更改为 **IDC_SELECTEDFIELDS** 并取消其 Sort 属性的复选标记或将其设置为 False。
- 11. 为 IDC_SELECTEDFIELDS 控件添加 CListBox 控件变量并将其命名为 m_SelectedFields
- 12. 在右侧列表框之间添加一个按钮。将其 ID 设置为 IDC_BTN_SELECTONE，标题设置为 >
- 13. 为 > 按钮添加 CButton 控件变量并将其命名为 m_SelectOne
- 14. 在前一个按钮下方添加另一个按钮。将其 ID 设置为 IDC_BTN_SELECTALL，标题设置为 >>
- 15. 为 >> 按钮添加 CButton 控件变量并将其命名为 m_SelectAll
- 16. 在前一个按钮下方添加另一个按钮。将其 ID 设置为 IDC_BTN_REMOVEONE，标题设置为 <
- 17. 为 < 按钮添加 CButton 控件变量并将其命名为 m_RemoveOne
- 18. 在前一个按钮下方添加另一个按钮。将其 ID 设置为 IDC_BTN_REMOVEALL，标题设置为 <<
- 19. 为 << 按钮添加 CButton 控件变量并将其命名为 m_RemoveAll

- 20. 首先，当对话框打开时，选定字段列表为空，这意味着删除按钮无用。因此，我们应该禁用它们。为此，将以下两行添加到 OnInitDialog() 成员函数中：

```
// Since the Selected Field list box is empty, disable the Remove buttons
m_RemoveOne.EnableWindow(FALSE);
m_RemoveAll.EnableWindow(FALSE);

return TRUE; // return TRUE unless you set the focus to a control
}
```

- 21. 为 > 按钮添加 BN_CLICKED 事件处理程序并将其命名为 OnSelectOne

- 22. 为了能够从示例字段列表框中选择一个项目并将其传输到选定字段列表框，请按如下实现该函数：

```
void CTableWizardDlg::OnSelectOne()
{
    // TODO: Add your control notification handler code here
    // Variable that identifies what item is selected in the sample fields
    CString SourceSelected;

    // Find out what item is selected
    // Store it in the above variable
    m_SampleFields.GetText(m_SampleFields.GetCurSel(), SourceSelected);

    // Add the item to the Selected Fields list box
    m_SelectedFields.AddString(SourceSelected);
}
```

- 23. 为了增强应用程序，我们需要确保用户可以双击示例字段列表框中的一个项目，并获得与单击 > 按钮相同的行为。因此，为 IDC_SAMPLEFIELDS 列表框添加一个 LBN_DBLCLK 并将其命名为 OnDblClkSampleFields

- 24. 按如下实现：

```
void CTableWizardDlg::OnDblClkSampleFields()
{
 // TODO: Add your control notification handler code here
 OnSelectOne();
}
```

- 25. 测试应用程序并返回到 MSVC

- 26. 我们目前面临的一个问题是，用户可以多次选择同一项目，这对于数据库表来说不切实际。因此，当用户选择一个项目时，我们首先需要检查选定字段列表框是否已包含该项目。如果已包含，则不允许添加该项目。我们将很快提供一种替代方案。另外，一旦选定字段列表中至少添加了一个项目，我们就可以启用删除按钮。

Change the content of the OnSelectOne() function as follows:

```
void CTableWizardDlg::OnSelectOne()
{
 // Variable that identifies what item is selected in the sample fields
 CString SourceSelected;

 // Find out what item is selected
 // Store it in the above variable
 m_SampleFields.GetText(m_SampleFields.GetCurSel(), SourceSelected);

 // Find out if the Selected Fields list is empty
 if (m_SelectedFields.GetCount() == 0 )
 {
 // Since the list is empty, add the selected item
 m_SelectedFields.AddString(SourceSelected);
 // Select the newly added item
 m_SelectedFields.SetCurSel(0);
 }
 else // Since the list is not empty
 {
 // Look for the selected item in the Selected Fields list
 int Found = m_SelectedFields.FindString(0, SourceSelected);

 // If the item is not yet in the Selected Fields list, prepare to add it
 // if (Found == -1 )
 {
 // Because there is always an item selected in any of our list,
 // get the index of the currently selected item
 int CurrentlySelected = m_SelectedFields.GetCurSel();

 // Add the new item under the selected one
 m_SelectedFields.InsertString(CurrentlySelected + 1,
 SourceSelected);

 // Select the newly added item
 m_SelectedFields.SetCurSel(CurrentlySelected + 1);
 }
 }

 // Since an item has been selected, enable the Remove buttons
 m_RemoveOne.EnableWindow();
 m_RemoveAll.EnableWindow();
}
```

- 27. 执行程序进行测试。双击示例字段列表框中的各种项目并观察行为。

- 28. 使用后，关闭对话框并返回到 MSVC

- 29. 为 >> 按钮添加 BN_CLICKED 事件处理程序并将其命名为 OnSelectAll

- 30. 我们需要让用户选择示例字段列表中的所有项目并将其复制到选定字段列表中。与之前一样，我们需要避免同一表中字段名称重复。因此，要将项目添加到列表中，请一次选择一个，在选定字段列表中查找它。如果不存在，则添加它。如果已存在，则忽略它并考虑下一个项目。此行为可以在用于遍历数组中项目的 for 循环中执行。按如下实现 OnSelectAll() 事件：

```
void CTableWizardDlg::OnSelectAll()
{
    // TODO: Add your control notification handler code here
    // This string will represent an item in the Sample Fields list
    CString Item;

    // This "for" loop will be used to navigate the Sample Fields list
    for(int i = 0; i < m_SampleFields.GetCount(); i++)
    {
        // Consider an item in the Sample Fields list
        // Store it in the above declared Item variable
        m_SampleFields.GetText(i, Item);

        // Look for the item in the Selected Fields list
        // Make sure you start at the beginning of the list, which is item 0
        int Found = m_SelectedFields.FindString(0, Item);

        // If the item is not yet in the Selected Fields list, prepare to add it
        if( Found == -1 )
        {
            // Add the new item at the end of the Selected Fields list
            m_SelectedFields.AddString(Item);

            // Select the last item of the Selected Fields list
            m_SelectedFields.SetCurSel(m_SelectedFields.GetCount() - 1);
        }
        // Consider the next item
    }

    // Since there is at least one item in the Selected Fields list,
    // enable the Remove buttons
    m_RemoveOne.EnableWindow();
    m_RemoveAll.EnableWindow();
}
```

- 31. 测试您的程序并返回到 MSVC

- 32. 为 < 按钮添加 BN_CLICKED 事件处理程序并将其命名为 OnRemoveOne

- 33. < 按钮的工作原理是从选定字段列表框中删除选定的项目。为此，我们首先需要确保已选择一个项目。之前的所有代码都负责在每个列表中选择一个项目。问题是，这次，选定的项目被删除了。因此，我们有责任选择一个新项目。删除项目后，我们将选择其下方的项目。如果我们删除了列表底部的项目怎么办？在这种情况下，我们将选择列表中的新最后一个项目。

To do this, implement the OnRemoveOne() event as follows:

```
void CTableWizardDlg::OnRemoveOne()
{
    // TODO: Add your control notification handler code here
    // Based on previous code, an item should be selected
    // in the Selected Fields list
    // Get the index of the currently selected item
    int CurrentlySelected = m_SelectedFields.GetCurSel();

    // Remove the item from the list
    m_SelectedFields.DeleteString(CurrentlySelected);

    // Find out whether the list has just been emptied or not
    // If the Selected Fields list is empty,
    if ( m_SelectedFields.GetCount() == 0 )
    {
        // then disable the Remove buttons
        m_RemoveOne.EnableWindow(FALSE);
        m_RemoveAll.EnableWindow(FALSE);
    }
    else // Since the Selected Fields list still contains something
    {
        // Find out if the item that has just been removed was the last in the list
        if( CurrentlySelected == m_SelectedFields.GetCount() )
        {
            // Select the last item in the list
            m_SelectedFields.SetCurSel(m_SelectedFields.GetCount() - 1);
        }
        else // Otherwise
        {
            // Select the item that was above the one that was just deleted
            m_SelectedFields.SetCurSel(CurrentlySelected);
        }
    }
}
```

- 34. 我们还希望用户能够通过双击来删除一个项目。当然，这不仅是可选的，而且还取决于应用程序，因为另一个程序在双击项目时会有不同的行为。为 IDC_SELECTEDFIELDS 列表框添加一个 LBN_DBLCLK 事件处理程序并将其命名为 OnDblClkSelectedFields

- 35. 按如下实现：

```
void CTableWizardDlg::OnDblClkSelectedFields()
{
    // When the user double-clicks an item in the Selected Fields list,
    // behave as if the < button has been clicked
    OnRemoveOne();
}
```

- 36. 测试您的程序并返回到 MSVC

- 37. 为 << 按钮添加 BN_CLICKED 事件处理程序并将其命名为 OnRemoveAll。

- 38. << 按钮用于简单地清空选定字段列表。它不执行任何类型的检查。我们需要做的唯一事情是在选定字段列表清空后禁用删除按钮。因此，按如下实现该函数：



```cpp
void CTableWizardDlg::OnRemoveAll()
{
    // TODO: Add your control notification handler code here
    m_SelectedFields.ResetContent();

    // Since the Selected Fields list is now empty,
    // disable the Remove buttons
    m_RemoveOne.EnableWindow(FALSE);
    m_RemoveAll.EnableWindow(FALSE);
}
```

- 39. 测试你的程序

![](img/8d750926e7c1e0d6ded8725292a4384d_649_0.png)

- 40. 返回到 MSVC。

### 20.2 组合框

### 20.2.1 概述

组合框是一种 Windows 控件，用于保存一组项目。每个项目可以是以空字符结尾的字符串，也可以由位图和字符串组成。组合框与列表框有许多共同特性，但组合框的变体更多。

从外观上看，组合框有两种类型。最常用的组合框由两个部分组成。主部分是一个编辑框。在编辑框的右侧，有一个带有向下箭头的按钮：

![](img/8d750926e7c1e0d6ded8725292a4384d_649_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_650_0.png)

要使用这种类型的组合框，用户会单击向下箭头按钮。这会导致显示一个项目列表。如果用户在列表中找到所需的项目，可以单击它。被单击的项目将成为选择，并出现在组合框的编辑框部分：

![](img/8d750926e7c1e0d6ded8725292a4384d_650_1.png)

如果用户没有找到所需的项目，可以单击向下箭头。在这种情况下，不会进行选择，组合框保持单击按钮之前的状态，无论它之前是否有项目。

![](img/8d750926e7c1e0d6ded8725292a4384d_650_2.png)

如上所述，如果组合框由编辑框和向下箭头组成，则称为“下拉式”或“下拉列表”。另一种类型的组合框称为“简单”。这种类型像列表框一样显示其项目。用户不必单击箭头按钮来显示列表。当简单组合框显示时，用户可以在列表中找到所需的项目并单击它。所选项目将成为编辑部分的值。

与列表框或单选按钮组一样，组合框用于向用户显示一个项目列表以供选择。与一系列单选按钮一样，组合框允许用户从列表中仅选择一个项目。与列表框控件一样，如果项目数量超过分配空间所能容纳的数量，组合框将配备垂直滚动条，无论它是下拉式还是简单类型：

![](img/8d750926e7c1e0d6ded8725292a4384d_650_3.png)

与列表框相比，组合框（尤其是下拉式）的优势在于节省空间，因为它只需要与编辑框和一个小按钮的组合所占用的空间一样大。

### 实践学习：组合框简介

- 1. 启动一个新的 MFC 应用程序并将其命名为 Clarksville Ice Cream
- 2. 将其创建为基于对话框且不带关于框。将对话框标题设置为 Clarksville Ice Cream
- 3. 单击“完成”

#### 20.2.2 组合框属性

要创建组合框，可以单击“控件”工具栏上的“组合框”按钮，然后单击其父窗口。添加组合框后，如果要立即创建其字符串，在“属性”窗口中，单击“数据”字段。要创建项目列表，请输入用分号分隔的项目。

默认情况下，新添加的组合框为下拉式。显示类型由“属性”窗口中的“类型”组合框控制，其默认值为“下拉式”。这在编程上等同于添加 CBS_DROPDOWN 样式。下拉式组合框允许用户在所需字符串不在列表中时输入新值。为此，用户可以单击控件的编辑部分并开始输入。如果用户输入的字符串长度超过编辑框部分的宽度，控件会导致计算机开始发出蜂鸣声，指示用户无法超出分配的长度进行输入。如果你希望用户能够输入长字符串，请选中或将“自动水平滚动”属性设置为 True。如果你以编程方式创建控件，可以通过添加 CBS_AUTOHSCROLL 样式来实现。

如果你不希望用户能够输入新字符串，请将“类型”属性设置为“下拉列表”或使用 CBS_DROPDOWNLIST 样式创建控件。使用这种类型时，无论用户单击编辑部分还是箭头按钮，列表都会下拉。如果用户找到所需值并单击它，列表会收回，新选择将显示在控件的编辑部分中。如果用户在列表中找不到所需项目，可以单击编辑框或箭头按钮。在这种情况下，选择不会更改。如果你希望组合框的列表部分始终显示，就像列表框控件一样，请将“类型”属性设置为“简单”或使用 CBS_SIMPLE 样式创建它。

如上所述，当项目列表太长，无法在列表侧保留的矩形区域内显示时，控件会自动配备垂直滚动条。这是因为其“垂直滚动”复选框或属性会自动被选中或设置为 True。如果你允许或添加此样式，如果列表不太长且可以容纳在矩形内，则不会显示滚动条。如果列表太长且你设置了此属性，则垂直滚动条会自动出现在控件上。如果你坚持显示垂直滚动条，即使矩形足够长可以显示所有项目，请选中“禁用无滚动”复选框或将其设置为 True。在这种情况下，如果矩形可以容纳所有项目，则会在控件上出现一个禁用的垂直滚动条，方法是选中“禁用无滚动”复选框或将其设置为 True，或者使用 WS_HSCROLL 窗口样式创建组合框。基于这种便利性，除非你有充分理由不这样做，否则应始终允许垂直滚动条。

迄今为止我们提到的组合框是由其控件创建的，在这种情况下，组合框负责创建和更新其列表。你可以创建一个依赖其所有者来执行所有相关操作的组合框。这种组合框称为“所有者绘制”。当所有者负责绘制组合框的项目时，它可以按自己的意愿设置每个项目的值。例如，同一列表中的不同项目可以使用不同的字体。它们可以显示不同类型的项目，甚至可以在其行上绘制任何内容。是否将组合框设置为所有者绘制是通过“属性”窗口中的“所有者绘制”组合框指定的。其默认值为“否”。要创建所有项目高度相同的所有者绘制组合框，请将此属性设置为“固定”值。这等同于向动态组合框添加 CBS_OWNERDRAWFIXED 样式。另一方面，如果你希望项目具有不同的高度，请将“所有者绘制”值设置为“可变”或使用 CBS_OWNERDRAWVARIABLE 样式创建控件。

### 实践学习：添加组合框

- 1. 从“控件”工具箱中，单击“组框”按钮并在对话框左侧绘制一个大矩形
- 2. 在“控件”工具箱中，单击“组合框”按钮，然后单击先前添加的组框内部
- 3. 按如下方式设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_652_0.png)

| 控件 | ID | 标题 | 其他属性 |
| :--- | :--- | :--- | :--- |
| 组框 | | 产品 | |
| 静态文本 | | 容器: | |
| 组合框 | IDC_CONTAINER | 容器: | 类型: 下拉列表<br>数据: Cone;Cup; Bowl<br>排序: False |
| 静态文本 | | 配料: | |
| 组合框 | IDC_TOPPING | 配料: | 数据: None;Cookies;Peanuts;M&M<br>排序: False |
| 静态文本 | | 勺数: | |
| 组合框 | IDC_SCOOPS | 勺数: | 数据: One;Two;Three<br>排序: False |
| 组框 | | 风味 | |
| 组合框 | IDC_FLAVORS | | 类型: 简单 |
| 组框 | | 订单摘要 | |
| 静态文本 | | 税率: | |
| 编辑框 | IDC_TAX_RATE | | 文本对齐: 右 |
| 静态文本 | | 小计: | |
| 编辑框 | IDC_SUB_TOTAL | | 文本对齐: 右 |
| 静态文本 | | 税额: | |
| 编辑框 | IDC_TAX_AMOUNT | | 文本对齐: 右 |
| 静态文本 | | 订单总计: | |
| 编辑框 | IDC_ORDER_TOTAL | | 文本对齐: 右 |
| 按钮 | IDC_CALCULATE_BTN | &计算 | |





- 4. 要为控件声明并关联变量，请右键单击 Container 组合框，然后单击 Add Variable
- 5. 在 Category 组合框中，选择 Value
- 6. 在 Variable Type 组合框中，选择 int
- 7. 在 Variable Name 中，键入 m_ScreamValue

![](img/8d750926e7c1e0d6ded8725292a4384d_653_0.png)

- 8. 单击 Finish
- 9. 在对话框中，右键单击 Flavor 组合框，然后单击 Add Variable
- 10. 在 Category 组合框中，接受所选的 Control。在 Variable Name 中，键入 m_Flavors 并按 Enter
- 11. 为其他控件添加以下变量（所有 Value Variables 均为 CString 类型）：

| ID | Control Variable | Value Variable |
|---|---|---|
| IDC_TOPPING | m_Topping | |
| IDC_SCOOPS | m_Scoops | |
| IDC_TAX_RATE | | m_TaxRate |
| IDC_SUB_TOTAL | | m_SubTotal |
| IDC_TAX_AMOUNT | | m_TaxAmount |
| IDC_ORDER_TOTAL | | m_OrderTotal |

- 12. 全部保存

#### 20.2.3 组合框方法

组合框基于 CComboBox 类。因此，如果要动态创建此控件，请使用其默认构造函数声明一个 CComboBox 变量或指向 CComboBox 的指针。要初始化控件，请调用其 Create() 方法。示例如下：

```
BOOL CExerciseDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);    // Set big icon
    SetIcon(m_hIcon, FALSE);   // Set small icon

    // TODO: Add extra initialization here
    CComboBox *Majors = new CComboBox;
    Majors->Create(WS_CHILD | WS_VISIBLE |
            WS_VSCROLL | CBS_DROPDOWNLIST,
            CRect(10, 50, 100, 150), this, 0x1448);
    return TRUE; // return TRUE unless you set the focus to a control
}
```

创建控件后，接下来的操作可能是创建其项。要向组合框添加字符串，可以调用 CComboBox::AddString() 方法，该方法使用与 CListBox::AddString() 成员函数相同的语法。示例如下：

```
BOOL CExerciseDlg::OnInitDialog()
{
        CDialog::OnInitDialog();

        SetIcon(m_hIcon, TRUE);        // Set big icon
        SetIcon(m_hIcon, FALSE);       // Set small icon

        // TODO: Add extra initialization here
        CComboBox *Majors = new CComboBox;

        Majors->Create(WS_CHILD | WS_VISIBLE |
                WS_VSCROLL | CBS_DROPDOWNLIST,
                CRect(10, 50, 100, 150), this, 0x1448);

        Majors->AddString("Accounting");
        Majors->AddString("Art Education");
        Majors->AddString("Finance");
        Majors->AddString("Biology");

        return TRUE; // return TRUE unless you set the focus to a control
}
```

大多数其他方法的实现方式与 CListBox 类相同。

### 实践学习：使用组合框方法

- 1. 要创建风味列表，请在对话框类的 OnInitDialog() 事件中键入以下内容：

```
CClarksvilleIceCream2Dlg::CClarksvilleIceCream2Dlg(CWnd* pParent /*=NULL*/)
        : CDialog(CClarksvilleIceCream2Dlg::IDD, pParent)
        , m_CalculatorValue(0)
        , m_TaxRate(_T("0.00"))
        , m_SubTotal(_T("0.00"))
        , m_TaxAmount(_T("0.00"))
        , m_OrderTotal(_T("0.00"))
{
        m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}
...
```

```
BOOL CClarksvilleIceCream2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    m_Topping.SetCurSel(0);
    m_Scoops.SetCurSel(0);

    m_Flavors.AddString("French Vanilla");
    m_Flavors.AddString("Cream of Cocoa");
    m_Flavors.AddString("Chocolate Chip");
    m_Flavors.AddString("Cherry Coke");
    m_Flavors.AddString("Butter Pecan");
    m_Flavors.AddString("Chocolate Cookie");
    m_Flavors.AddString("Chunky Butter");
    m_Flavors.AddString("Vanilla Strawberry");
    m_Flavors.AddString("Macadamia");
    m_Flavors.AddString("Mint Chocolate");
    m_Flavors.SetCurSel(6);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 2. 全部保存

#### 20.2.4 组合框消息和事件

添加或创建组合框时，会分配一定空间，在应用程序生命周期内，组合框使用一些内存来处理其任务。如果在某一时刻这些处理没有足够内存，组合框将发送 ON_CBN_ERRSPACE 消息。

与任何控件一样，用户要使用组合框，必须先获得焦点。这可以通过用户单击其编辑部分、其列表部分（针对 Simple 组合框）或其向下箭头（针对下拉式组合框）来完成。当组合框获得焦点时，它会发送 ON_CBN_SETFOCUS 消息。

控件获得焦点后，如果用户单击或之前单击了已选定项的组合框编辑侧，且用户开始键入（这将修改已选定项的字符串），则组合框将发送 ON_CBN_EDITCHANGE 消息（请记住，只有当组合框未创建为下拉列表时，用户才能更改字符串）。如果用户完成键入或更改字符串，就在更改后的字符串被验证之前，组合框会发送 ON_CBN_EDITUPDATE 消息。

要从下拉式组合框中选择一项，用户通常单击向下箭头按钮以显示控件的列表。当用户单击该按钮时，在列表显示之前，控件会发送 ON_CBN_DROPDOWN 消息。在此单击和消息之后，下拉式组合框的列表部分将显示，用户必须做出决定：

- 如果用户在列表中找到所需项，则必须让组合框知道。这可以通过高亮显示该项来完成。为此，用户可以单击（使用鼠标）或按箭头键（使用键盘）来指示其选择。当发生高亮显示时，组合框会发送 ON_CBN_SELCHANGE 消息，通知应用程序组合框选择可能即将更改

- 一旦用户找到所需项并可能将其高亮显示，如果使用鼠标，可以单击以选择它。如果使用键盘，在定位到该项后，用户可以按 Enter。单击所需项或在高亮显示的字符串上按 Enter，表示用户已做出确定选择。这会导致控件发送 ON_CBN_SELENDOK 消息，通知应用程序用户已做出决定。

- 如果用户未找到所需项，可能希望在不做出选择的情况下关闭组合框。用户可以通过三种主要方式使选择无效。如果用户单击另一个控件或另一个应用程序，如果列表正在显示，它将收回且不会做出任何选择，即使用户已高亮显示某项。如果用户单击下拉列表类型组合框的编辑框部分或向下按钮，则选择被取消，如果下拉类型的列表正在显示，它将收回。如果用户按 Esc，选择将被取消。这些操作中的任何一种都会导致选择被取消或用户取消选择操作。这会导致组合框发送 ON_CBN_SELENDCANCEL 消息。

一旦用户单击某项或按 Enter 以验证选择，如果组合框不是作为 Simple 创建的，则控件的列表部分将收回以隐藏自身。此时，组合框会发送 ON_CBN_CLOSEUP 消息。

如果用户完成组合框的使用并移动到另一个控件，组合框会发送 ON_CBN_KILLFOCUS 消息，通知应用程序它（组合框）已失去焦点。

### 20.3 图像列表

#### 20.3.1 简介

图像列表是一组大小相同的图片数组。这些图片作为单个图标或位图创建，每个图标或位图可以通过其索引定位。该数组从零开始，意味着第一张图片的索引为 0。第二张图片的索引为 1，依此类推。

图像列表不是传统控件。它不会显示给用户，用户实际上也从未意识到它的存在。它用于补充需要一系列图片来进行自身显示的控件。

### 实践学习：图像列表简介

- 1. 启动新的 MFC 应用程序并将其命名为 AirCraft1
- 2. 基于 CView 将其创建为单文档，不包含初始工具栏，并将主框架标题更改为 Air Craft Review





- 3. 访问 CMainFrame 类的 PreCreateWindow() 事件，并按如下更改：

```cpp
BOOL CMainFrame::PreCreateWindow(CREATESTRUCT& cs)
{
    if (CFrameWnd::PreCreateWindow(cs) )
        return FALSE;
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs
    cs.style &= ~FWS_ADDTITLE;
    cs.cx = 420;
    cs.cy = 280;

    return TRUE;
}
```

- 4. 测试应用程序并返回到 MSVC

#### 20.3.2 图像列表创建

在 MFC 应用程序中，图像列表基于 **CImageList** 类。该对象的创建分为两个主要步骤，这两个步骤不一定相继进行。一方面，你必须拥有构成列表的图片。另一方面，你必须拥有一个 **CImageList** 变量或指针。

最简单的方法可能是先创建图片。有两种类型：掩码或非掩码。非掩码图像列表设计为图片数组，所有图片具有相同的宽度和高度，但图片不必是正方形。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_657_0.png)

掩码图像列表包含两个宽度和高度相同的图片。与非掩码图像列表不同，掩码图像的两张图片通常表示同一幅插图。第一张图片是彩色的，第二张是单色的。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_657_1.png)

要实际创建图像列表，请声明一个 **CImageList** 变量或指针，并调用其 **Create()** 方法之一进行初始化。它提供了多个版本，如下所示：

```cpp
BOOL Create(int cx, int cy, UINT nFlags, int nInitial, int nGrow);
BOOL Create(UINT nBitmapID, int cx, int nGrow, COLORREF crRefMask);
BOOL Create(LPCTSTR lpszBitmapID, int cx, int nGrow, COLORREF crRefMask);
BOOL Create(CImageList& imagelist1, int nImage1,
            CImageList& imagelist2, int nImage2, int dx, int dy);
CImageList& CImageList::pImageList();
```

此方法的第一个版本允许你描述将要创建的图像列表类型。具体方法是指定每张图片的宽度 (cx)、高度 (cy) 以及创建图像列表类型的标志。nInitial 参数是图像列表将包含的图片数量。_nGrow_ 参数表示图像列表可以增长的图片数量。

如果你使用图像编辑器设计了非掩码位图并想要初始化它，请调用 **Create()** 方法的第二个或第三个版本。_nBitmapID_ 参数是位图的标识符。如果你想提供包含图像标识符的字符串，请将其作为 _lpszBitmapID_ 参数传递。_cx_ 值表示每张图片的宽度。_crMask_ 是用于掩码图片透明度的颜色。与该颜色匹配的图片中的每个像素都将变为黑色。使用此 **Create()** 方法的示例如下：

```cpp
BOOL CAnimationDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    CImageList ImgList;

    ImgList.Create(IDB_IMGLIST, 48, 4, RGB(255, 55, 5));

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

此外，或者不使用 **Create()** 方法，你可以调用 **CImageList::Add()** 将位图添加到 **CImageList** 变量。其语法如下：

```cpp
int Add(CBitmap* pbmImage, CBitmap* pbmMask);
int Add(HICON* pbmImage, COLORREF crMask);
int Add(HICON hIcon );
```

_pbmImage_ 参数表示要添加的位图，除非你想添加图标，在这种情况下你将使用第三个版本。_pbmMask_ 参数是将用于掩码图像列表的位图。你也可以使用颜色，在这种情况下，你将把 COLORREF 值作为第二个参数传递给第二个版本。

如果要从图像列表中删除一张图片，请调用 **CImageList::Remove()** 方法。其语法：

```cpp
BOOL Remove(int nImage);
```

_nImage_ 参数是要删除的图片的索引。与删除图片不同，你可以用另一张图片替换它。这是使用 **CImageList::Replace()** 方法完成的，其语法如下：

```cpp
BOOL Replace(int nImage, CBitmap* pbmImage, CBitmap* pbmMask);
BOOL Replace(int nImage, HICON hIcon);
```

一旦图像列表准备就绪，你可以直接在应用程序中使用它，或将其提供给可以使用它的控件。使用图像列表的一种方法是在对话框、窗体或视图上显示其一张或多张图片。为此，你将调用 **CImageList::Draw()** 方法。其语法是：

```cpp
BOOL Draw(CDC* pdc, int nImage, POINT pt, UINT nStyle);
```

第一个参数 pdc 指定你正在绘制的设备上下文。nImage 参数是你要绘制的图片的索引。pt 参数是一个 POINT 或 CPoint 值，指定新图片的位置。nStyle 参数是一个标志，指定图片将如何绘制。

### 实践学习：使用图像列表

- 1. 从随本书附带的 AirCraft 文件夹中导入以下位图，并按如下更改它们的 ID：

| 文件 | ID |
|---|---|
| AH64.bmp | IDB_AH64 |
| AH64SIDE.bmp | IDB_AH64SIDE |
| AK1OWA.bmp | IDB_AK1OWA |
| COMANCHE.bmp | IDB_COMANCHE |

- 2. 在视图类的头文件中，声明一个名为 ImgList 的私有 CImageList 变量

- 3. 在视图类的头文件中，声明另一个名为 nImage 的私有 int 变量

- 4. 在视图类的构造函数中，按如下方式初始化图像列表和 nImage 变量：

```cpp
CAirCraftView::CAirCraftView()
{
    // TODO: add construction code here
    ImgList.Create(400, 180, ILC_COLOR, 4, 1);

    CBitmap Bmp[4];

    Bmp[0].LoadBitmap(IDB_AH64);
    ImgList.Add(&Bmp[0], RGB(0, 0, 0));
    Bmp[1].LoadBitmap(IDB_AH64SIDE);
    ImgList.Add(&Bmp[1], RGB(0, 0, 0));
    Bmp[2].LoadBitmap(IDB_AK1OWA);
    ImgList.Add(&Bmp[2], RGB(0, 0, 0));
    Bmp[3].LoadBitmap(IDB_COMANCHE);
    ImgList.Add(&Bmp[3], RGB(0, 0, 0));

    nImage = 0;
}
```

- 5. 在视图类的 OnPaint() 事件中，通过调用 CImageList::Draw() 方法显示图像，如下所示：

```cpp
void CAirCraftView::OnDraw(CDC* pDC)
{
    CAirCraftDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);

    ImgList.Draw(pDC, nImage, CPoint(255, 255), ILD_NORMAL);
    // TODO: add draw code for native data here
}
```

- 6. 打开 IDR_MAINFRAME 菜单。在 View 菜单的 Status Bar 菜单项下，添加一个分隔符，然后添加一个标题为 &AH64 的新菜单项，并按 Enter

- 7. 右键单击新菜单项，然后单击 Add Event Handler...

- 8. 将消息类型接受为 COMMAND。在类列表中，单击 CAirCraftView。接受函数名。然后单击 Add And Edit，并按如下方式实现事件：

```cpp
void CAirCraftView::OnViewAh64()
{
    // TODO: Add your command handler code here
    nImage = 0;
    Invalidate();
}
```

- 9. 同样，在 View 菜单下，创建一个标题为 &AH64 Side 的新菜单项，并按 Enter

- 10. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewAh64side()
{
    // TODO: Add your command handler code here
    nImage = 1;
    Invalidate();
}
```

- 11. 同样，在 View 菜单下，创建一个标题为 &kiowa 的新菜单项，并按 Enter

- 12. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewAkiowa()
{
    // TODO: Add your command handler code here
    nImage = 2;
    Invalidate();
}
```

- 13. 同样，在 View 菜单下，创建一个标题为 &Commanche 的新菜单项，并按 Enter

- 14. 为新菜单项添加 COMMAND 事件处理程序。将其与视图类关联，并按如下方式实现：

```cpp
void CAirCraftView::OnViewCommanche()
{
    // TODO: Add your command handler code here
    nImage = 3;
    Invalidate();
}
```

- 15. 测试应用程序





![](img/8d750926e7c1e0d6ded8725292a4384d_661_0.png)

- 16. 关闭它并返回到 MSVC

![](img/8d750926e7c1e0d6ded8725292a4384d_662_0.png)

## 第 21 章：树和列表控件

- 树控件
- 树视图
- 列表控件
- 列表视图

### 21.1 树控件

### 21.1.1 概述

树控件是一个显示按物理树状（稍微颠倒）排列的层级项目列表的对象。项目以父子格式显示，以显示属于相互关联类别的项目，例如父到子、子到孙等；或文件夹到子文件夹到文件。以下是一个树列表示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_663_0.png)

树的起始项有时称为根，代表树的开始。虽然大多数树列表只有一个根，但拥有多个根的树列表并不罕见，只要树创建者判断有必要即可。以下是一个示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_663_1.png)

树中属于树的每个项（包括根）称为节点。属于或依赖于另一项的项也可称为叶子。在以下图表中，向下箭头表示“具有以下子项或子项”：

![](img/8d750926e7c1e0d6ded8725292a4384d_664_0.png)

树列表不局限于一对一对应。不仅一个项可以有多个依赖项，而且子项可以在任何类别处停止树。树列表的类别按层级组织。最常用的树具有一个父项。以下是一个表示世界和一些国家的示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_664_1.png)

父项的子项通过属于同一层级来识别，但可以有不同的行为；例如，一个子项可能有另一个子项（或其他子项），而同一层级上的项不一定遵循一套规则。一切通常取决于树设计者。

![](img/8d750926e7c1e0d6ded8725292a4384d_664_2.png)

树列表的概念在 MFC 库中由 **CTreeCtrl** 实现。要在对话框或窗体上创建树列表，在设计时，在控件工具栏上单击“树控件”按钮 [Icon]，然后单击对话框或窗体上的所需区域：

![](img/8d750926e7c1e0d6ded8725292a4384d_665_0.png)

## 图 59：新添加的树控件

或者，要以编程方式创建树列表，请声明一个 CTreeCtrl 变量或指针。要初始化控件，请调用其 Create() 方法。以下是一个示例：

```
private:
    CTreeCtrl *m_TreeSoft;
};

CControlsDlg::CControlsDlg(CWnd* pParent /*=NULL*/)
    : CDialog(CControlsDlg::IDD, pParent)
{
    //{{AFX_DATA_INIT(CControlsDlg)
    // NOTE: the ClassWizard will add member initialization here
    //}}AFX_DATA_INIT
    m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);

    m_TreeSoft = new CTreeCtrl;
}

CControlsDlg::~CControlsDlg()
{
    delete m_TreeSoft;
}

BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE); // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    m_TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP,
        CRect(10, 10, 240, 280), this, 0x1221);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

## 实践学习：创建树列表

- 1. 创建一个名为 CarInventory2 的新基于对话框的 MFC 应用程序（不带关于框），并将对话框标题设置为 Car Inventory
- 2. 将对话框大小调整为 430 x 230
- 3. 在对话框上，删除 TODO 行和 OK 按钮
- 4. 将取消按钮的标题更改为 Close
- 5. 从控件工具箱中单击“树控件”按钮，然后单击对话框左侧区域
- 6. 将其 ID 更改为 IDC_CAR_TREE
- 7. 将其位置设置为 7, 7，尺寸设置为 114 x 216

![](img/8d750926e7c1e0d6ded8725292a4384d_666_0.png)

### 21.1.2 树列表属性

![](img/8d750926e7c1e0d6ded8725292a4384d_666_1.png)

如前所述，树列表旨在显示由根驱动并后跟一个或多个叶子的列表中的项目。项目主要由文本组成。可选地，要在文本左侧显示复选框，请将“复选框”属性设置为 True 或添加 TVS_CHECKBOXES 样式（如果您使用的是 MSVC 6 并且已将“树控件”按钮添加到窗体或对话框，请以文本形式打开资源文件并手动添加此样式，因为它可能在属性窗口中不可用）。

为了引导用户使用树项，控件使用工具提示。如果您需要访问存储在工具提示中的信息，请将“信息提示”属性设置为 True 或添加 TVS_INFOTIP 样式。如果您不想显示工具提示，请将“工具提示”属性设置为 False 或使用 TVS_NOTOOLTIPS 样式创建它。

当节点有子项或叶子时，要显示这一点，您可能希望显示连接这些关系的行。要在设计时执行此操作，请将 **“显示行”** 属性设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_667_0.png)

如果您以编程方式创建控件并希望在相关节点之间显示行，请添加 **TVS_HASLINES** 样式。

![](img/8d750926e7c1e0d6ded8725292a4384d_667_1.png)

具有依赖子项的节点可以显示或隐藏它们。要显示其叶子，节点必须展开。要隐藏其叶子，节点必须折叠。这些操作对用户必须很明显，但应有指示来显示节点是否有依赖项。这可以通过伴随此类节点的按钮来说明。要将这些按钮添加到控件，在设计时，请将 **“显示按钮”** 属性设置为 True。这等效于使用 **TVS_HASBUTTONS** 样式动态创建树列表：

除非您有理由不这样做，否则通常最好同时组合 **“显示按钮”**（或 **TVS_HASBUTTONS**）和 **“显示行”**（或 **TVS_HASLINES**）样式：

![](img/8d750926e7c1e0d6ded8725292a4384d_667_2.png)

要显示哪个项是根，或哪些项扮演树列表的根角色，您可以从根显示一行到子项。要在设计时执行此操作，请将 **“根处显示行”** 属性设置为 True 或添加 **TVS_LINESATROOT** 样式。只有当控件将 **“显示行”** 属性设置为 True 或具有 **TVS_HASLINES** 样式时，根到子项的行才能显示。

![](img/8d750926e7c1e0d6ded8725292a4384d_667_3.png)

使用列表时，用户通常通过单击来选择项。如果您希望鼠标光标在鼠标悬停在节点上时变成指针手形并下划线项，请将 **“跟踪选择”** 属性设置为 True 或使用 **TVS_TRACKSELECT** 样式创建控件。

一旦鼠标指针位于所需项上方，用户可以单击以选择它。

当用户单击另一个控件或另一个应用程序时，所选节点将失去选择，因为树控件将失去焦点。如果您希望树即使在控件失去焦点时也始终显示所选项，请将其 **“始终显示选择”** 属性设置为 True 或使用 TVS_SHOWSELALWAYS 样式创建控件。

除了选择项之外，当节点有子项时，要展开它，用户可以双击节点或单击其按钮（如果可用）。仅选择节点不会展开它。如果您希望所选节点自动展开而无需用户双击或单击其按钮，请将其 Single Expand 属性设置为 True 或使用 TVS_SINGLEEXPAND 样式创建它。

当树控件的项目显示或节点展开时，它们可能会超出控件分配的矩形。发生这种情况时，可能会自动显示垂直和/或水平滚动条。这是因为默认情况下，Scroll 属性设置为 True。如果您不想要任何滚动条，请将 Scroll 属性设置为 False 或使用 TVS_NOSCROLL 样式创建控件。

用户可以对节点执行的另一项操作是更改其文本。如果您想允许此操作，请将控件的 Edit Labels 设置为 True 或向其添加 TVS_EDITLABELS 样式。

可以允许用户通过拖放操作向列表添加项目。如果您想防止此操作，请将 Disable Drag Drop 属性设置为 True 或使用 TVS_DISABLEDRAGDROP 样式创建控件。

## 实践学习：配置树控件

- 1. 在对话框上，单击树控件以选择它。在属性窗口中将“显示按钮”、“显示行”和“根处显示行”属性设置为 True
- 2. 还将“客户端边框”和“模式框”属性设置为 True
- 3. 向树对象添加控件变量并将其命名为 m_CarTree
- 4. 全部保存

### 21.1.3 树控件方法

添加或创建树控件后，您可能希望用必要的项目填充它。控件的每个节点都是 HTREEITEM。要创建新节点，请调用 CTreeCtrl::InsertItem() 方法。它有多个版本。其中之一是：

```
HTREEITEM InsertItem( LPCTSTR lpszItem, HTREEITEM hParent = TVI_ROOT, HTREEITEM hInsertAfter = TVI_LAST );
```

添加项的最简单方法是调用 InsertItem() 方法并以空终止字符串作为参数，因为这是该版本唯一必需的参数。以下是一个示例：

```
BOOL CControlsDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    SetIcon(m_hIcon, TRUE);       // Set big icon
    SetIcon(m_hIcon, FALSE);      // Set small icon

    // TODO: Add extra initialization here
    TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
```





```
TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
TVS_TRACKSELECT;
CRect(10, 20, 100, 0x1221);
TreeSoft->InsertItem("Office Production");
return TRUE; // return TRUE unless you set the focus to a control
}
```

In this case, the item would appear as the root. You can add as many nodes like that and each would appear as a root.

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon
	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
	TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
	TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
	TVS_TRACKSELECT,
	CRect(10, 10, 200, 100), this, 0x1221);
	TreeSoft->InsertItem("Office Production");// TVI_ROOT);
	TreeSoft->InsertItem("Company Management");
	TreeSoft->InsertItem("Software Development");
	TreeSoft->InsertItem("Human Interaction");
	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_669_0.png)

### 图 60：所有项均为根的树列表

When calling this version of the InsertItem() method, if you do not pass the second argument, the node is created as root. This is because the root item has an HTREEITEM value of TVI_ROOT, which is passed as default. You can also pass the second argument as NULL, which would produce the same effect.

The InsertItem() method returns an HTREEITEM value. You can use this value as a parent to a leaf item. This is done by passing it as the second argument when creating a leaf. Here is an example:

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();
	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
	TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
	TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
	TVS_TRACKSELECT,
	CRect(10, 10, 200, 200), this, 0x1221);

	HTREEITEM hTree, hCompany;

	hTree = TreeSoft->InsertItem("Software Production", TVI_ROOT);
	hCompany = TreeSoft->InsertItem("Microsoft", hTree);
	TreeSoft->InsertItem("Office", hCompany);
	TreeSoft->InsertItem("Visual Studio", hCompany);
	TreeSoft->InsertItem("Servers", hCompany);
	hCompany = TreeSoft->InsertItem("Jasc", hTree);
	TreeSoft->InsertItem("Paint Shop Pro", hCompany);
	TreeSoft->InsertItem("Animation Shop", hCompany);
	hCompany = TreeSoft->InsertItem("Lotus", hTree);
	TreeSoft->InsertItem("Notes", hCompany);
	TreeSoft->InsertItem("Smart Office", hCompany);
	hCompany = TreeSoft->InsertItem("Macromedia", hTree);
	TreeSoft->InsertItem("Flash", hCompany);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_670_0.png)

When using the **InsertItem()** method as we have done so far, the items are added in the order of their appearance. Besides creating new nodes, the **InsertItem()** methods also allows you to control the order in which to insert the new item. The new leaf can be added as the first or the last child of a node. To do this, pass a third argument to this version of the **InsertItem()** method and give it the **TVI_FIRST** to be the first child or **TVI_LAST** to be the last child of the current parent node. Consider the following example:

```
BOOL CControlsDlg::OnInitDialog()
{
	CDialog::OnInitDialog();

	SetIcon(m_hIcon, TRUE); // Set big icon
	SetIcon(m_hIcon, FALSE); // Set small icon

	// TODO: Add extra initialization here
	TreeSoft->Create(WS_CHILD | WS_VISIBLE | WS_BORDER | WS_TABSTOP |
                 TVS_HASLINES | TVS_HASBUTTONS | TVS_LINESATROOT |
                 TVS_SINGLEEXPAND | TVS_SHOWSELALWAYS |
                 TVS_TRACKSELECT,
                 CRect(10, 10, 220, 200), this, 0x1221);

	HTREEITEM hTree, hCompany;

	hTree = TreeSoft->InsertItem("Software Production", TVI_ROOT);
	hCompany = TreeSoft->InsertItem("Microsoft", hTree);
	TreeSoft->InsertItem("Office", hCompany);
	TreeSoft->InsertItem("Graphics Manipulation", hCompany, TVI_LAST);
	TreeSoft->InsertItem("Project Management", hCompany);
	TreeSoft->InsertItem("Software Development", hCompany);
	TreeSoft->InsertItem("Operating Systems", hCompany, TVI_FIRST);
	TreeSoft->InsertItem("Software Documentation", hCompany);

	hCompany = TreeSoft->InsertItem("Jasc", hTree);
	TreeSoft->InsertItem("Paint Shop Pro", hCompany);
	TreeSoft->InsertItem("Animation Shop", hCompany);
	hCompany = TreeSoft->InsertItem("Lotus", hTree);
	TreeSoft->InsertItem("Notes", hCompany);
	hCompany = TreeSoft->InsertItem("Smart Office", hCompany);
	hCompany = TreeSoft->InsertItem("Macromedia", hTree);
	TreeSoft->InsertItem("Flash", hCompany);

	return TRUE; // return TRUE unless you set the focus to a control
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_671_0.png)

## 实践学习：配置树控件

- 1. To create the items for the tree control, access the OnInitDialog() event of the CCArInventory2Dlg class and type the following:

```
BOOL CCArInventory2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog. The framework does this automatically
    // when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE); // Set big icon
    SetIcon(m_hIcon, FALSE); // Set small icon

    // TODO: Add extra initialization here
    HTREEITEM hItem, hCar;

    hItem = m_CarTree.InsertItem("Car Listing", TVI_ROOT);

    hCar = m_CarTree.InsertItem("Economy", hItem);
    m_CarTree.InsertItem("BH-733", hCar);
    m_CarTree.InsertItem("SD-397", hCar);
    m_CarTree.InsertItem("JU-538", hCar);
    m_CarTree.InsertItem("D-285", hCar);
    m_CarTree.InsertItem("AK-830", hCar);

    hCar = m_CarTree.InsertItem("Compact", hItem);
    m_CarTree.InsertItem("HG-490", hCar);
    m_CarTree.InsertItem("PE-473", hCar);
    hCar = m_CarTree.InsertItem("Standard", hItem);
    m_CarTree.InsertItem("SO-398", hCar);
    m_CarTree.InsertItem("DF-438", hCar);
    m_CarTree.InsertItem("TS-833", hCar);

    hCar = m_CarTree.InsertItem("Full Size", hItem);
    m_CarTree.InsertItem("PD-304", hCar);

    hCar = m_CarTree.InsertItem("Mini Van", hItem);
    m_CarTree.InsertItem("ID-497", hCar);
    m_CarTree.InsertItem("RU-304", hCar);
    m_CarTree.InsertItem("DK-905", hCar);

    hCar = m_CarTree.InsertItem("SUV", hItem);
    m_CarTree.InsertItem("FF-948", hCar);
    m_CarTree.InsertItem("AD-940", hCar);

    hCar = m_CarTree.InsertItem("Truck", hItem);
    m_CarTree.InsertItem("HD-394", hCar);

    return TRUE; // return TRUE unless you set the focus to a control
}
```

- 2. Execute the program to test the tree control

![](img/8d750926e7c1e0d6ded8725292a4384d_672_0.png)

- 3. Close it and return to MSVC

- 4. Import the cars from the Cars folder that accompany this book and change their IDs accordingly to their file name. An example would be IDB_CIVIC for the civic.mdb

- 5. Design the rest of the dialog box with additional controls as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_673_0.png)

| 控件 | ID | 标题 | 其他属性 |
| :--- | :--- | :--- | :--- |
| 图片 | | | 238 x 216 |
| 静态文本 | | 制造商： | |
| 编辑文本 | IDC_MAKE | | |
| 静态文本 | | 型号： | |
| 编辑文本 | IDC_MODEL | | |
| 静态文本 | | 年份： | |
| 编辑框 | IDC_YEAR | | 对齐文本：右 数字：是 |
| 静态文本 | | 门数： | |
| 编辑框 | IDC_DOORS | | 对齐文本：右 数字：是 |
| 静态文本 | | 里程： | |
| 编辑框 | IDC_MILEAGE | | 对齐文本：右 数字：是 |
| 静态文本 | | 变速器： | |
| 组合框 | IDC_TRANSMISSION | | 类型：下拉列表 数据：自动；手动 |
| 组框 | | 选项 | |
| 复选框 | IDC_AC | 空调 | 左侧文本：是 |
| 复选框 | IDC_AIR_BAGS | 气囊 | 左侧文本：是 |
| 复选框 | IDC_CRUISE_CONTROL | 巡航控制 | 左侧文本：是 |
| 复选框 | IDC_CONVERTIBLE | 敞篷 | 左侧文本：是 |
| 复选框 | IDC_CASSETTE | 磁带 | 左侧文本：是 |
| 复选框 | IDC_CD_PLAYER | CD 播放器 | 左侧文本：是 |
| 图片 | IDC_PICTURE | | 类型：位图 图像：IDB_ESCORT 居中图像：是 尺寸：210x 86 |

- 6. Add a variable to each non-static control as follows:

| ID | 类型 | 名称 | 类型 | 名称 |
| :--- | :--- | :--- | :--- | :--- |
| IDC_MAKE | CString | m_Make | | |
| IDC_MODEL | CString | m_Model | | |



| IDC_YEAR | int | m_Year | | |
| IDC_DOORS | int | m_Doors | | |
| IDC_MILEAGE | long | m_Mileage | | |
| IDC_TRANSMISSION | int | m_Transmission | | |
| IDC_AC | BOOL | m_AC | | |
| IDC_AIR_BAGS | BOOL | m_AirBags | | |
| IDC_CRUISE_CONTROL | BOOL | m_CruiseControl | | |
| IDC_CONVERTIBLE | BOOL | m_Convertible | | |
| IDC_CASSETTE | BOOL | m_Cassette | | |
| IDC_CD_PLAYER | BOOL | m_CDPlayer | | |
| IDC_PICTURE | BOOL | m_Picture | CStatic | m_Picture |

- 7. 保存所有

## 21.1.4 树控件消息

树控件的大多数消息都是通知消息，发送给其父窗口。例如，`NM_CLICK` 消息发送到充当父窗口的对话框或窗体，表示已单击树控件。如果单击是使用右键完成的，则改为发送 `NM_RCLICK` 消息。同样，如果用户双击控件，则发送 `NM_DBLCLK` 消息。如果用户使用右键双击，则发送 `NM_DBCLCLK` 消息。

如前所述，用户有能力展开至少有一个子项的节点。当用户发起会展开节点的操作时，树控件会发送 `TVN_ITEMEXPANDING`。在项展开后，控件会发送 `TVN_ITEMEXPANDED` 消息。

### 实践学习：使用树控件消息

- 1. 在对话框上，右键单击树控件，然后单击“添加事件处理程序”...
- 2. 在“消息类型”列表框中，单击 `TVN_SELCHANGED`。在“类列表”中，确保选中了 CCarInventory2Dlg
- 3. 在“函数处理程序名”中，将名称更改为 `OnCarSelectedChange`，然后单击“添加并编辑”
- 4. 按如下方式实现 OnPaint 和 OnCarSelectedChange 事件：

```
void CCarInventory2Dlg::OnPaint()
{
    CPaintDC dc(this); // device context for painting

    // Change the car picture based on the selected tag
    CTreeCtrl *pTree = reinterpret_cast<CTreeCtrl *>(GetDlgItem(IDC_CAR_TREE));
    HTREEITEM hTree = pTree->GetSelectedItem();

    CString ItemSelected;
    CBitmap Bmp;

    ItemSelected = pTree->GetItemText(hTree);

    if( ItemSelected == "BH-733" )
    {
        Bmp.LoadBitmap(IDB_FOCUS);
        m_Picture.SetBitmap(Bmp);
    }
    else if (ItemSelected == "HD-394")
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }
    else if (ItemSelected == "SD-397")
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }
    else if (ItemSelected == "PD-304")
    {
        Bmp.LoadBitmap(IDB_GRANDMARQUIS);
        m_Picture.SetBitmap(Bmp);
    }
    else
    {
        Bmp.LoadBitmap(IDB_EMPTY);
        m_Picture.SetBitmap(NULL);
    }

    if (IsIconic())
    {
        SendMessage(WM_ICONERASEBKGND,
        reinterpret_cast<WPARAM>(dc.GetSafeHdc()), 0);

        // Center icon in client rectangle
        int cxIcon = GetSystemMetrics(SM_CXICON);
        int cyIcon = GetSystemMetrics(SM_CYICON);
        CRect rect;
        GetClientRect(&rect);
        int x = (rect.Width() - cxIcon + 1) / 2;
        int y = (rect.Height() - cyIcon + 1) / 2;

        // Draw the icon
        dc.DrawIcon(x, y, m_hIcon);
    }
    else
        CDialog::OnPaint();
}

// The system calls this function to obtain the cursor to display while the user drags
// the minimized window.
HCURSOR CCarInventory2Dlg::OnQueryDragIcon()
{
    return static_cast<HCURSOR>(m_hIcon);
}

void CCarInventory2Dlg::OnCarSelectedChange(NMHDR *pNMHDR, LRESULT *pResult)
{
    LPNMTREEVIEW pNMTreeView = reinterpret_cast<LPNMTREEVIEW>(pNMHDR);
    // TODO: Add your control notification handler code here

    *pResult = 0;

    CTreeCtrl *pTree = reinterpret_cast<CTreeCtrl *>(GetDlgItem(IDC_CAR_TREE));
    HTREEITEM hTree = pTree->GetSelectedItem();

    CString ItemSelected;
    CBitmap Bmp;

    ItemSelected = pTree->GetItemText(hTree);

    if( ItemSelected == "BH-733" )
    {
        m_Make.Format("%s", "Ford");
        m_Model.Format("%s", "Focus");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 2804;
        m_Transmission = 1;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = FALSE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "HD-394" )
    {
        m_Make.Format("%s", "Ford");
        m_Model.Format("%s", "F150");
        m_Year = 2002;
        m_Doors = 4;
        m_Mileage = 28845;
        m_Transmission = 0;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "SD-397" )
    {
        m_Make.Format("%s", "Daewoo");
        m_Model.Format("%s", "Lanos");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 94508;
        m_Transmission = 1;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else if( ItemSelected == "PD-304" )
    {
        m_Make.Format("%s", "Mercury");
        m_Model.Format("%s", "Grand Marquis");
        m_Year = 2000;
        m_Doors = 4;
        m_Mileage = 109442;
        m_Transmission = 0;
        m_AC = TRUE;
        m_AirBags = TRUE;
        m_CruiseControl = TRUE;
        m_Convertible = FALSE;
        m_Cassette = TRUE;
        m_CDPlayer = FALSE;
    }
    else
    {
        m_Make.Format("%s", "");
        m_Model.Format("%s", "");
        m_Year = 0;
        m_Doors = 0;
        m_Mileage = 0;
        m_Transmission = 0;
        m_AC = FALSE;
        m_AirBags = FALSE;
        m_CruiseControl = FALSE;
        m_Convertible = FALSE;
        m_Cassette = FALSE;
        m_CDPlayer = FALSE;
    }
    CRect RectPicture;
    m_Picture.GetWindowRect(&RectPicture);
    ScreenToClient(&RectPicture);
    InvalidateRect(&RectPicture);
    UpdateData(FALSE);
}
```

- 5. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_677_0.png)

- 6. 关闭它并返回到 MSVC

## 21.1.5 带位图或图标的树控件

位图可用于增强树控件上项的显示。每个树项都可以配置为在其左侧显示或不显示小图片。为此，可以声明一个 CImageList 变量并向其中添加图片。图像列表准备就绪后，可以调用 **CTreeCtrl::SetImageList()** 方法。其语法是：

```
CImageList* SetImageList(CImageList * pImageList, int nImageListType);
```

第一个参数 _pImageList_ 是指向 CImageList 变量的指针。_nImageListType_ 参数指定将使用的图像列表类型。可能的值为：

| 值类型 | 说明 |
|---|---|
| LVSIL_NORMAL | 图像列表由大图标组成 |
| LVSIL_SMALL | 图像列表由小图标组成 |
| LVSIL_STATE | 图像列表由状态图像组成 |

若要指定树项使用的图片，请调用 **CTreeCtrl::InsertItem()** 方法的以下版本之一：

```
HTREEITEM InsertItem(UINT nMask, LPCTSTR lpszItem, int nImage,
int nSelectedImage, UINT nState,
UINT nStateMask, LPARAM lParam,
HTREEITEM hParent, HTREEITEM hInsertAfter);
```

```
HTREEITEM InsertItem(LPCTSTR lpszItem, int nImage, int nSelectedImage,
HTREEITEM hParent = TVI_ROOT,
HTREEITEM hInsertAfter = TVI_LAST);
```

_nMask_ 参数指定用于设置列表项的值的类型。如前所述，_lpszItem_ 是当前项将显示的文本。

_nImage_ 的值是从图像列表中用于插入项的图像索引。_nSelectedImage_ 的值是在插入的项被选中或获得焦点时将显示的图像索引。

### 实践学习：在树控件上使用图像列表

- 1. 显示“添加资源”对话框并双击“位图”
- 2. 在“属性”中，将其 ID 更改为 IDB_IMGTREE
- 3. 设计如下：
- 4. 在对话框的头文件中，声明一个名为 ImgList 的私有 CImageList 变量
- 5. 要将图片分配给树项，请按如下方式更改对话框的 OnInitDialog() 事件：

![](img/8d750926e7c1e0d6ded8725292a4384d_678_0.png)

```
BOOL CCarInventory2Dlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // Set the icon for this dialog.  The framework does this automatically
    //  when the application's main window is not a dialog
    SetIcon(m_hIcon, TRUE);            // Set big icon
    SetIcon(m_hIcon, FALSE);           // Set small icon

    // TODO: Add extra initialization here
    HTREEITEM hItem, hCar;

    m_Picture.SetBitmap(NULL);
    ImgList.Create(IDB_IMGTREE, 16, 6, RGB(0, 0, 0));
    m_CarTree.SetImageList(&ImgList, TVSIL_NORMAL);

    hItem = m_CarTree.InsertItem("Car Listing", 0, 1, TVI_ROOT);
    hCar = m_CarTree.InsertItem("Economy", 2, 3, hItem);
    m_CarTree.InsertItem("BH-733", 4, 5, hCar); //
    m_CarTree.InsertItem("SD-397*", 4, 5, hCar); //
    m_CarTree.InsertItem("JU-538*", 4, 5, hCar);
    m_CarTree.InsertItem("DI-285", 4, 5, hCar);
    m_CarTree.InsertItem("AK-830*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Compact", 2, 3, hItem);
    m_CarTree.InsertItem("HG-490*", 4, 5, hCar);
    m_CarTree.InsertItem("PE-473*", 4, 5, hCar);
    hCar = m_CarTree.InsertItem("Standard", 2, 3, hItem);
    m_CarTree.InsertItem("SO-388*", 4, 5, hCar);
    m_CarTree.InsertItem("DF-498*", 4, 5, hCar);
    m_CarTree.InsertItem("IS-833*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Full Size", 2, 3, hItem);
    m_CarTree.InsertItem("PD-304*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Mini Van", 2, 3, hItem);
    m_CarTree.InsertItem("ID-497*", 4, 5, hCar);
    m_CarTree.InsertItem("RU-304*", 4, 5, hCar);
    m_CarTree.InsertItem("DK-905*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("SUV", 2, 3, hItem);
    m_CarTree.InsertItem("FE-948*", 4, 5, hCar);
    m_CarTree.InsertItem("AD-940*", 4, 5, hCar);

    hCar = m_CarTree.InsertItem("Truck", 2, 3, hItem);
    m_CarTree.InsertItem("HD-394*", 4, 5, hCar);

    return TRUE;  // return TRUE unless you set the focus to a control
}
```

- 6. 测试应用程序





![](img/8d750926e7c1e0d6ded8725292a4384d_680_0.png)

- 7. 关闭它并返回到 MSVC

### 21.2 树视图

### 21.2.1 概述

树视图是一种基于框架的应用程序，其视图使用树控件的特性。要创建此类应用程序，您可以从头开始并从 CTreeView 派生一个类。或者，您可以使用 MFC 应用程序向导来创建应用程序。

由于树控件基于 CTreeCtrl 类，树视图应用程序使用文档/视图架构来实现其行为，而不是使用对话框。该类仅在应用程序上实现树控件，并提供 CTreeCtrl 类的所有功能。

### 21.2.2 树视图实现

要创建树视图应用程序，您可以创建一个基于窗体的应用程序，在其中放置一个树控件，并执行上面提到的任何操作。或者，您可以从 CTreeView 派生自己的类。相反，MFC 提供了一种更快速、更好的创建树视图的方法，即使用 MFC 应用程序向导，在其中将 CTreeView 选为基类。

我们看到，可以通过调用 CTreeCtrl::Create() 方法以编程方式创建树控件。这允许您定义控件上使用的样式。使用树视图时，可以在视图类的 PreCreateWindow() 事件中指定初始样式。示例如下：

```
BOOL CExoTV2View::PreCreateWindow(CREATESTRUCT& cs)
{
    cs.style |= TVS_HASLINES | TVS_HASBUTTONS |
                TVS_LINESATROOT | TVS_EDITLABELS;

    return CTreeView::PreCreateWindow(cs);
}
```

创建视图后，应对其进行初始化。这通常在视图类的 OnInitialUpdate() 事件中完成。为了利用列表控件的功能，您应获取控制树视图的 CTreeCtrl 类的引用。一旦访问了该引用，您就可以执行使用 CTreeCtrl 变量或指针所能执行的任何操作。下面是创建树视图中几个项目的示例：

```
void CExerciseView::OnInitialUpdate()
{
	CTreeView::OnInitialUpdate();

	CTreeCtrl& trCtrl = GetTreeCtrl();

	HTREEITEM hItem;

	hItem = trCtrl.InsertItem( "Cameroon", 0, 2 );
	trCtrl.InsertItem( "Yaounde", 1, 3, hItem );
	trCtrl.InsertItem( "Douala", 1, 3, hItem );
	trCtrl.InsertItem( "Ebolowa", 1, 3, hItem );
	hItem = trCtrl.InsertItem( "U.S.A.", 0, 2 );
	trCtrl.InsertItem( "Washington, DC", 1, 3, hItem );
	trCtrl.InsertItem( "New York", 1, 3, hItem );
	hItem = trCtrl.InsertItem( "Germany", 0, 2 );
	trCtrl.InsertItem( "Bonn", 1, 3, hItem );
	trCtrl.InsertItem( "Francfort", 1, 3, hItem );
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_681_0.png)

### 21.3 列表控件

### 21.3.1 概述

列表控件由使用四种视图之一来显示项目列表组成。列表通常配备有指示正在显示哪种视图的图标。用于显示项目的四种视图如下：

- 图标：控件使用 32x32 像素大小的图标显示项目列表。当主要目的是提供项目概览时，这是首选视图。

- 小图标：与接下来的另外两种视图类似，它使用 16x16 像素图标显示项目的简化列表。同样，未提供此列表中项目的详细信息。列表按不规则列组织，有些列位于其他列之上。如果列表应排序，则字母顺序从左到右排列。

- 列表：此列表使用小图标，同样按列组织；这一次，列的排列方式是先填满第一列再开始第二列。如果列表已排序，则排序按自上而下的方式排列。

- 报表：此视图显示排列好的项目列，并提供列表开发者所安排的尽可能多的详细信息。

### 21.3.2 列表控件创建

列表控件由 MFC 库中的 CListCtrl 类实现。在设计时，要创建列表控件，请在“控件”工具栏上单击“列表控件”按钮，然后单击对话框或窗体上的所需区域。通常，您应将其尺寸扩展到超出默认分配的大小，因为列表控件通常用于在宽矩形上显示其项目。

要以编程方式创建列表控件，请声明一个指向 CListCtrl 的变量或指针。要初始化控件，请调用其 Create() 方法。示例如下：

```
BOOL CPictureDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    CListCtrl *lstCtrl = new CListCtrl;

    lstCtrl->Create(WS_CHILD | WS_VISIBLE,
                    CRect(10, 10, 320, 280), this, 0x285);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

如前所述，列表控件可以在四种视图之一中显示其项目。要在设计时指定所需视图，请在“属性”窗口中从“视图”组合框中选择一个值。默认值为图标。可能的值如下：

- 图标：要在以编程方式创建控件时获得此值，请添加 LVS_ICON 样式：

![](img/8d750926e7c1e0d6ded8725292a4384d_683_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_683_1.png)

- 小图标：这等同于向动态列表控件添加 LVS_SMALLICON 样式。

- 列表：您可以通过在用代码创建控件时添加 LVS_LIST 样式来获得相同的结果：

![](img/8d750926e7c1e0d6ded8725292a4384d_683_2.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_683_3.png)

- 报表：此视图以明确列显示项目。这等同于添加 LVS_REPORT 样式。

除了常规样式外，Win32 库还为列表控件提供扩展样式。要应用扩展样式，请调用 CListCtrl::SetExtendedStyle() 方法。其语法如下：

```
DWORD SetExtendedStyle(DWORD dwNewStyle);
```

调用此方法时，将所需扩展样式或这些样式的组合作为参数传递。一些值如下：

- LVS_EX_CHECKBOXES：控件的项目将在其左侧显示复选框：

![](img/8d750926e7c1e0d6ded8725292a4384d_684_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_684_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_684_2.png)

- LVS_EX_FULLROWSELECT：此样式允许选择报表视图的整行，而不仅仅是项目：

![](img/8d750926e7c1e0d6ded8725292a4384d_684_3.png)

- LVS_EX_GRIDLINES：报表视图中控件的项目将显示带有分隔项目的水平网格线和分隔列项目或类别的垂直网格线：

![](img/8d750926e7c1e0d6ded8725292a4384d_685_0.png)

- LVS_EX_TRACKSELECT：设置此样式后，如果用户将鼠标悬停在某个项目上几秒钟而不单击，则该项目将自动被选中。

列表控件的项目只能在控件内显示，如果项目太多或项目的总宽度大于控件可显示的宽度，则它将配备垂直滚动条、水平滚动条或两者兼有。如果您希望即使列表项目超出分配的矩形也不显示滚动条，请将 **无滚动** 属性设置为 True，或使用 **LVS_NOSCROLL** 样式创建控件。

创建列表后，用户可以通过单击来选择一个项目。要选择多个项目，用户可以按住 Ctrl 进行随机选择，或按住 Shift 进行范围选择。下面是随机选择的示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_685_1.png)

如果您不希望用户一次能选择多个项目，请将 **单选** 属性设置为 True，或使用 **LVS_SINGLESEL** 样式创建控件。

任何选定的项目都会被高亮显示。当用户单击另一个控件或另一个应用程序时，您可以决定是否希望所选项目仍然显示其选定状态。此特性在设计时由 **始终显示选择** 属性控制。默认情况下，它设置为 False，这意味着当控件失去焦点或其父应用程序被停用时，所选项目不会失去选中状态。否则，您可以将此属性设置为 True，以便即使控件不活动时也指示所选项目。此属性可通过 **LVS_SHOWSELALWAYS** 样式获得。





创建列表时，其项目将按字母顺序排序，以项目文本为参考。即使您稍后添加项目，它们也会按适当顺序插入。此排序功能在设计时由 Sort 组合框控制。默认情况下，列表控件的项目按字母顺序排序，使用 Ascending 值或 LVS_SORTASCENDING 样式。如果您希望它们按逆字母顺序排序，请将此属性设置为 Descending 或使用 LVS_SORTDESCENDING 样式创建控件。

## 21.3.3 列表控件的项目

在可视化添加或动态创建列表控件后，您可能接下来的操作是使用所需项目填充控件。这可以通过调用 CListCtrl::InsertItem() 方法来完成。其语法之一如下：

```
int InsertItem(const LVITEM* pItem);
```

此版本需要 LVITEM 指针作为参数。LVITEM 结构定义如下：

```
typedef struct _LVITEM {
    UINT mask;
    int iItem;
    int iSubItem;
    UINT state;
    UINT stateMask;
    LPTSTR pszText;
    int cchTextMax;
    int iImage;
    LPARAM lParam;
#if (_WIN32_IE >= 0x0300)
    int iIndent;
#endif
} LVITEM, FAR*LPLVITEM;
```

mask 成员变量用于指定要为当前项目设置的值的类型。

iItem 的值指定正在更改的项目的索引。第一个项目的索引为 0，第二个为 1，以此类推。iSubItem 成员变量是当前值的子项目索引。如果当前项是主项，则 iSubItem 存储在基于 0 的数组中。如果它是子项目，则存储在基于 1 的数组中。

pszText 成员变量是将显示为项目的字符串。您可以通过向 cchTextMax 变量赋值来指定此文本的长度。

初始化 LVITEM 变量后，您可以将其传递给 InsertItem() 方法，以将其作为新项目添加到列表中。下面是一个创建项目并以列表视图显示的示例：

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();
    // TODO: Add extra initialization here
    LVITEM lvItem;
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 0;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Sandra C. Anschwitz";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 1;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Roger A. Miller";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 2;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Marie-Julie W. Gross";
    m_List.InsertItem(&lvItem);
    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 3;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Ella Pius Roger";
    m_List.InsertItem(&lvItem);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_687_0.png)

LVITEM 结构的 state 成员变量指定对新项目执行的操作。例如，添加项目后，您可能希望在剪切和粘贴操作之前为其做删除准备，在这种情况下，您会将其值设置为 LVIS_CUT。如果项目涉及拖放操作，可以将其状态值设置为 LVIS_DROPHILIGHTED。要为项目设置焦点，请将其状态值设置为 LVIS_FOCUSED。具有 LVIS_SELECTED 状态值的项目将被选中。

除了 CListCtrl::InsertItem() 方法的上述版本外，CListCtrl 类还提供了另一个版本：

```
int InsertItem(int nItem, LPCTSTR lpszItem);
```

这是早期版本的一个良好简化。nItem 参数是要添加的新项目的索引。与 LVITEM::iItem 成员变量类似，如果该项将是主项，则此参数的值为 0。lpszItem 值是将用于引导当前项目的字符串。

## 21.3.4 报表视图

无论您使用哪个版本，**InsertItem()** 方法都允许您控制控件的图标、小图标或列表视图中将显示的项目。如果您计划以报表视图显示列表（或允许用户在各种视图之间切换），并且希望为每个项目提供更多信息，则必须为每个项目“创建”信息报表。

在列表控件可用的各种视图中，有一种可以显示列。此视图称为报表视图。此视图对列表视图不是必需的，但它是唯一提供列表中项目更详细信息的视图。如果您计划在列表控件上显示该视图，则应创建列。（或者，您可以省略创建列，而是单独提供列标题，这可以使用 **CHeaderCtrl** 类来完成。否则，列表控件为其报表视图提供创建列的方法。）

要创建列表控件的列，可以使用 **CListCtrl::InsertColumn()** 方法。其语法之一如下：

```
int InsertColumn(int nCol, const LVCOLUMN* pColumn);
```

_nCol_ 参数是此调用将创建的列的索引。

_pColumn_ 参数是一个 **LVCOLUMN** 指针。该结构定义如下：

```
typedef struct _LVCOLUMN {
    UINT mask;
    int fmt;
    int cx;
    LPSTR pszText;
    int cchTextMax;
    int iSubItem;
#if (_WIN32_IE >= 0x0300)
    int iImage;
    int iOrder;
#endif
} LVCOLUMN, FAR *LPLVCOLUMN;
```

_mask_ 成员变量用于指定要使用此 **LVCOLUMN** 变量定义的列属性。

_fmt_ 成员变量用于格式化列的文本。例如，它可以用于将列文本对齐到左侧（默认 **LVCFMT_LEFT**）、中心（**LVCFMT_CENTER**）或右侧（**LVCFMT_RIGHT**）。如果您未为此成员变量设置值，则文本将对齐到左侧。如果您计划为此变量设置值，则请为 _mask_ 成员变量添加 **LVCF_FMT** 值。

_cx_ 变量用于指定列文本占用的宽度。如果您未为此属性设置值，则列最初会显得非常窄，以至于其文本无法显示。因此，除非您有充分理由省略它，否则应始终指定此变量的值。如果您计划为此属性设置值，则请向 _mask_ 成员变量添加 **LVCF_WIDTH** 值。

pszText 是将显示为列文本的字符串。与所有其他成员变量一样，此变量不是必需的，但除了限制列标题的矩形之外，此成员可能是列最重要的特征，因为它会告知用户此列的用途。此变量的字符串可以作为以 null 结尾的值提供。与 MFC 应用程序中使用的所有其他字符串一样，此字符串也可以是字符串表项的值。它也可以从字符串数组中检索。要为此成员变量设置值，请向 mask 变量添加 LVCF_TEXT 值。此字符串的长度可以通过向 cchTextMax 成员变量赋值来指定。

初始化 LVCOLUMN 变量后，将其作为 CListCtrl::InsertColumn() 的第二个参数传递。下面是一个示例：

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LVCOLUMN lvColumn;

    int nCol;

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    nCol = m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 100;
    lvColumn.pszText = "Profession";
    m_List.InsertColumn(1, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 80;
    lvColumn.pszText = "Fav Sport";
    m_List.InsertColumn(2, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Hobby";
    m_List.InsertColumn(3, &lvColumn);

    return TRUE; // return TRUE unless you set the focus to a control
                 // EXCEPTION: OCX Property Pages should return FALSE
}
```





![](img/8d750926e7c1e0d6ded8725292a4384d_690_0.png)

The iOrder member variable is used to identify the column addressed by the LVCOLUMN variable.

Besides, or instead of, the above version of the CListCtrl::InsertColumn() method, you can use the following version to create columns for the control:

```
int InsertColumn(int nCol, LPCTSTR lpszColumnHeading, int nFormat = LVCFMT_LEFT,
int nWidth = -1, int nSubItem = -1);
```

This version simplifies the first a little bit. The nCol argument is the index of the column that will be configured. The second argument, lpszColumnHeading, is the string that will be displayed on the column header. It follows the same rules as the LVCOLUMN::pszText member variable.

The optional nFormat argument is used to specify the horizontal alignment of the lpszColumnHeading text. It can be set to LVCFMT_LEFT for left alignment (the default), LVCFMT_CENTER for center alignment, or LVCFMT_RIGHT for right alignment. If you do not specify this argument, the text would be aligned to the left. The nWidth argument is used to set the width of the column header in pixels. If you do not want to specify this argument, pass it at -1. The nSubItem is used to set the index of the sub item used on the current column.

With the columns configured, you must provide a string that will be displayed under a particular column header for an item. To do this, you must first specify which item will use the information you are going to add. The InsertColumn() method returns an integer that is the index of the new item. You can use this returned value to identify the column whose information you are adding. Then to specify a string for each column of the current item, call the CListCtrl::SetItemText() method. Its syntax is:

```
BOOL SetItemText(int nItem, int nSubItem, LPCTSTR lpszText);
```

The nItem argument is the index of the column whose information you are adding. It can be the return value of a previously called InsertColumn(). The pieces of information for each item are stored in a 0-based array. The index of the current sub item is specified using the nSubItem argument. The lpszText is the actual text that will display under the column for the current item.

Here is an example:

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LV_COLUMN lvColumn;

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Profession";
    m_List.InsertColumn(1, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 80;
    lvColumn.pszText = "Fav Sport";
    m_List.InsertColumn(2, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Hobby";
    m_List.InsertColumn(3, &lvColumn);

    LVITEM lvItem;
    int nItem;

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 0;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Sandra C. Anschwitz";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Singer");
    m_List.SetItemText(nItem, 2, "HandBall");
    m_List.SetItemText(nItem, 3, "Beach");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 1;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Roger A. Miller";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Footballer");
    m_List.SetItemText(nItem, 2, "Tennis");
    m_List.SetItemText(nItem, 3, "Teaching");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 2;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Marie-Julie W. Gross";
    nItem = m_List.InsertItem(&lvItem);

    m_List.SetItemText(nItem, 1, "Student");
    m_List.SetItemText(nItem, 2, "Boxing");
    m_List.SetItemText(nItem, 3, "Programming");

    lvItem.mask = LVIF_TEXT;
    lvItem.iItem = 3;
    lvItem.iSubItem = 0;
    lvItem.pszText = "Ella Plus Roger";
    nItem = m_List.InsertItem(&lvItem);
    m_List.SetItemText(nItem, 1, "Architect");
    m_List.SetItemText(nItem, 2, "Ping-Pong");
    m_List.SetItemText(nItem, 3, "Songo");
    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_692_0.png)

## 21.3.5 视图转换

You can create a list control that displays its items in a single view or you allow the user to change from one view to another. As mentioned already, at design time or when programmatically creating the list control, you can set the initial view using either the View combo box to select a view's value or by adding one of the view styles. If you want to display only that initial view, you can stop there. Otherwise, you can provide a means of changing views.

Because the view displayed on a list control is part of its style, in order to programmatically change its view mode, you can first retrieve the control's style using the GetWindowLong() function. The GetWindowLong() function only retrieves the current style of the control. You may need to check it before changing it. This can be done by ANDing the value of the GetWindowLong() function with the LVS_TYPEMASK constant. After checking the view of the control, you can then change its style by calling the SetWindowLong() function. Here is an example:

```
void COthersDlg::OnIconBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_ICON;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnSmallIconBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_SMALLICON;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnListBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_LIST;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

```
void COthersDlg::OnReportBtn()
{
    // TODO: Add your control notification handler code here
    LONG mListStyle = GetWindowLong(m_List.m_hWnd, GWL_STYLE);
    mListStyle &= ~LVS_TYPEMASK;
    mListStyle |= LVS_REPORT;
    SetWindowLong(m_List.m_hWnd, GWL_STYLE, mListStyle);
}
```

## 21.3.6 列表控件和图标

A list control can be configured to display pictures that accompany either the columns, the list items, or both. If you want to display a bitmap on the column, you should declare and initialize a CImageList variable. Then call the CListCtrl::SetImageList() method and pass it as argument. If you plan to do this, and if you are using the first version of the CListCtrl::InsertColumn() method that takes an LV_COLUMN pointer as argument, then add the LVCF_IMAGE value to the mask variable and add the LVCFMT_IMAGE value to the fmt variable. To specify the image that will display on the column header, assign its index to the value of the image variable. Here is an example:

```
BOOL COthersDlg::OnInitDialog()
{
    CDialog::OnInitDialog();

    // TODO: Add extra initialization here
    LV_COLUMN lvColumn;

    CImageList *mImageHeaders = new CImageList;

    mImageHeaders->Create(16, 16, ILC_MASK, 1, 1);
    mImageHeaders->Add(AfxGetApp()->LoadIcon(IDI_UP));
    mImageHeaders->Add(AfxGetApp()->LoadIcon(IDI_ORANGE));

    m_List.SetImageList(mImageHeaders, LVSIL_SMALL);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH | LVCF_IMAGE;
    lvColumn.fmt = LVCFMT_LEFT | LVCFMT_IMAGE;
    lvColumn.cx = 120;
    lvColumn.pszText = "Full Name";
    lvColumn.iImage = 0;
    m_List.InsertColumn(0, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 100;
    lvColumn.pszText = "Profession";
    m_List.InsertColumn(1, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH | LVCF_IMAGE;
    lvColumn.fmt = LVCFMT_LEFT | LVCFMT_IMAGE;
    lvColumn.iImage = 1;
    lvColumn.cx = 80;
    lvColumn.pszText = "Fav Sport";
    m_List.InsertColumn(2, &lvColumn);

    lvColumn.mask = LVCF_FMT | LVCF_TEXT | LVCF_WIDTH;
    lvColumn.fmt = LVCFMT_LEFT;
    lvColumn.cx = 75;
    lvColumn.pszText = "Hobby";
    m_List.InsertColumn(3, &lvColumn);

    return TRUE; // return TRUE unless you set the focus to a control
    // EXCEPTION: OCX Property Pages should return FALSE
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_694_0.png)

To use bitmaps or icons on a list control's items, you should first create bitmaps or icons. If you do not plan to use the Report view and you want to use bitmaps, you can create a long bitmap that will made of small pictures of the same size. Each picture will be used for each item. Normally, each picture should have a size of 16x16 or less. An example would be:

![](img/8d750926e7c1e0d6ded8725292a4384d_694_1.png)

This bitmap is made of 6 pictures of the same dimensions. If you do not plan to use the Report view and you plan to use icons, create each icon with a 16x16 size.





如果你计划在报表视图中显示控件的项目，并且想要使用位图，你可以创建一个长位图，它由相同大小的小图片组成，每张图片将用于每个项目。每张图片的大小应为 32x32。

如果你计划在报表视图和其他视图中显示控件的项目，并且想要使用位图，你应该创建两个长位图。一个将由 16x16 大小的图片组成。这些图片将用于小图标、列表和报表视图。你还应该创建第二个由 32x32 大小图片组成的位图。这些图片将用于列表视图。

创建位图和/或图标后，你应该声明一个指向 `CImageList` 类的变量或指针，并使用 `CImageList::Create()` 方法对其进行初始化。要使图像列表可供列表控件使用，请调用 `CListCtrl::SetImageList()` 方法。其语法是：

```
CImageList* SetImageList(CImageList* pImageList, int nImageList);
```

pImageList 参数是先前初始化的 `CImageList` 变量或指针。nImageList 是一个标志，用于指定图像列表或图标的类型。它可以具有以下值之一：

| 值 | 说明 |
| :--- | :--- |
| LVSIL_NORMAL | 图像列表由大位图或图标组成，通常为 32x32 |
| LVSIL_SMALL | 图像列表由小位图或图标组成，通常为 16x16 |
| LVSIL_STATE | 图像列表由将用作掩码的图片组成 |

要将图片与列表项关联，你可以使用 `CListCtrl::InsertItem()` 方法的以下版本之一：

```
int InsertItem(int nItem, LPCTSTR lpszItem, int nImage);
int InsertItem(UINT nMask, int nItem, LPCTSTR lpszItem, UINT nState, UINT nStateMask, int nImage, LPARAM lParam);
```

nImage 参数是用于该项的图像索引。

nMask 参数与前面介绍的 `LVITEM::mask` 成员变量相同。它仅用于指定需要在项上指定的信息。nState 参数与前面介绍的 `LVITEM::state` 成员变量相同，用于指定对项执行的操作，例如选择它、为其设置焦点、为其剪切和粘贴操作做好准备，或为拖放操作将其高亮显示。nStateMask 参数与 nState 参数配合使用。它用于指定由状态标志定义的将在项上更改或检索的信息的确切类型。

lParam 参数以及 `TVITEM` 结构的 lParam 成员变量用于对项执行特定操作，例如将其涉及排序算法或查找项。

### 21.4 列表视图

### 21.4.1 概述

迄今为止我们使用的文档控件是添加到对话框或窗体中的常规控件。MFC 的文档/视图架构允许你创建更广泛的基于框架的应用程序，其视图是列表控件的实现。这称为列表视图。

列表视图应用程序是基于 CListView 类的程序。创建此类应用程序有多种方法。你可以从头开始。在这种情况下，你将从 CListView 派生一个类。或者，你可以创建一个基于窗体的应用程序，然后添加一个使用部分或整个客户区的列表控件。幸运的是，Visual C++ 为创建列表视图应用程序提供了一个良好的起点。这是通过使用 MFC 应用程序向导完成的。

要创建列表视图，你可以启动一个新的 MFC 应用程序，并在基于类中选择 CListView。如果你打开视图类的头文件，你会注意到它基于 CListView。

### 实践学习：创建基于列表视图的应用程序

- 1. 启动一个新的 MFC 应用程序并将其命名为 Countries1
- 2. 将应用程序类型设置为单文档
- 3. 将主框架标题更改为 Countries Listing
- 4. 删除打印和打印预览选项
- 5. 将基类设置为 CListView

![](img/8d750926e7c1e0d6ded8725292a4384d_696_0.png)

- 6. 单击完成

### 21.4.2 列表视图实现

列表视图只是使用文档/视图架构在基于框架的应用程序上实现列表控件的一种技术。所有功能都源自 CListCtrl 类。因此，要执行任何操作，你应该通过从 CListView 派生一个类来获取底层已可用的 CListCtrl 引用。

基于 **CListView** 创建一个类只能使列表控件可用。你仍然需要对其进行初始化，指定必要的样式或扩展样式，并使用适当的事件按需对其进行配置。

初始化列表视图的最佳位置可能是 **CListView::OnInitialUpdate()** 事件。以下是一个示例：

```
void CExoLVView::OnInitialUpdate()
{
    CListView::OnInitialUpdate();

    CListCtrl& Ctrl = GetListCtrl();
}
```

一旦你获得控制视图的 **CListCtrl** 引用，你就可以使用前面关于列表控件介绍的所有其他内容。例如，要创建列，请调用 **CListCtrl::InsertColumn()** 方法之一。要创建组成列表的项，请调用 **CListCtrl::InsertItem()** 方法之一，并使用 **CListCtrl::SetItemText()** 方法创建子项。位图或图标的使用方式相同。

### 实践学习：配置列表视图

- 1. 要为列表视图创建列并以报表模式显示它，请按如下更改类视图的 OnInitialUpdate() 事件：

```
void CCountriesView::OnInitialUpdate()
{
    CListView::OnInitialUpdate();

    // TODO: You may populate your ListView with items by directly accessing
    // its list control through a call to GetListCtrl()
    CListCtrl& Ctrl = GetListCtrl();

    Ctrl.InsertColumn(0, "Name", LVCFMT_LEFT, 120);
    Ctrl.InsertColumn(1, "Area km2", LVCFMT_CENTER, 80);
    Ctrl.InsertColumn(2, "Population", LVCFMT_LEFT, 120);
    Ctrl.InsertColumn(3, "Capital", LVCFMT_LEFT, 100);
    Ctrl.InsertColumn(4, "Code", LVCFMT_CENTER, 40);
    Ctrl.InsertColumn(5, "Independence", LVCFMT_CENTER, 88);

    Ctrl.SetExtendedStyle(LVS_EX_GRIDLINES | LVS_EX_FULLROWSELECT);

    ModifyStyle(0, LVS_REPORT);
}
```

- 2. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_698_0.png)

- 3. 要填充列表，请按如下更改视图类的 OnInitialUpdate() 事件：

```
void CCountriesView::OnInitialUpdate()
{
	CListView::OnInitialUpdate();

	// TODO: You may populate your ListView with items by directly accessing
	// its list control through a call to GetListCtrl().
	CListCtrl& ICtrl = GetListCtrl();

	ICtrl.InsertColumn(0, "Name", LVCFMT_LEFT, 100);
	ICtrl.InsertColumn(1, "Area km^2", LVCFMT_RIGHT, 80);
	ICtrl.InsertColumn(2, "Population", LVCFMT_RIGHT, 100);
	ICtrl.InsertColumn(3, "Capital", LVCFMT_LEFT, 80);
	ICtrl.InsertColumn(4, "Independence", LVCFMT_RIGHT, 115);
	ICtrl.InsertColumn(5, "Code", LVCFMT_CENTER, 40);

	ICtrl.SetExtendedStyle(LVS_EX_GRIDLINES | LVS_EX_FULLROWSELECT);

	ModifyStyle(0, LVS_REPORT);

	int nItem;

	nItem = ICtrl.InsertItem(0, "Libya");
	ICtrl.SetItemText(nItem, 1, "1,759,540"); ICtrl.SetItemText(nItem, 2, "5,499,074");
	ICtrl.SetItemText(nItem, 3, "Tripoli"); ICtrl.SetItemText(nItem, 4, "24 December 1951");
	ICtrl.SetItemText(nItem, 5, "ly");

	nItem = ICtrl.InsertItem(0, "Senegal");
	ICtrl.SetItemText(nItem, 1, "196,190"); ICtrl.SetItemText(nItem, 2, "10,580,307");
	ICtrl.SetItemText(nItem, 3, "Dakar"); ICtrl.SetItemText(nItem, 4, "4 April 1960");
	ICtrl.SetItemText(nItem, 5, "sn");

	nItem = ICtrl.InsertItem(0, "Cuba");
	ICtrl.SetItemText(nItem, 1, "110,860"); ICtrl.SetItemText(nItem, 2, "11,263,429");
	ICtrl.SetItemText(nItem, 3, "Havana"); ICtrl.SetItemText(nItem, 4, "20 May 1902");
	ICtrl.SetItemText(nItem, 5, "cu");

	nItem = ICtrl.InsertItem(0, "Spain");
	ICtrl.SetItemText(nItem, 1, "504,782"); ICtrl.SetItemText(nItem, 2, "40,217,413");
	ICtrl.SetItemText(nItem, 3, "Plot"); ICtrl.SetItemText(nItem, 4, "");
	ICtrl.SetItemText(nItem, 5, "es");

	nItem = ICtrl.InsertItem(0, "Indonesia");
	ICtrl.SetItemText(nItem, 1, "1,919,440"); ICtrl.SetItemText(nItem, 2, "234,893,453");
	ICtrl.SetItemText(nItem, 3, "Jakarta"); ICtrl.SetItemText(nItem, 4, "17 August 1945");
	ICtrl.SetItemText(nItem, 5, "id");

	nItem = ICtrl.InsertItem(0, "Russia");
```




iCtrl.SetItemText(nItem, 1, "17.075.200"); iCtrl.SetItemText(nItem, 2, "144.526.279");
iCtrl.SetItemText(nItem, 3, "Moscow"); iCtrl.SetItemText(nItem, 4, "24 August 1991");
iCtrl.SetItemText(nItem, 5, "ru");

nItem = iCtrl.InsertItem(0, "Armenia");
iCtrl.SetItemText(nItem, 1, "29.800.00"); iCtrl.SetItemText(nItem, 2, "3.326.448");
iCtrl.SetItemText(nItem, 3, "Yerevan"); iCtrl.SetItemText(nItem, 4, "21 September 1991");
iCtrl.SetItemText(nItem, 5, "am");

nItem = iCtrl.InsertItem(0, "Iran");
iCtrl.SetItemText(nItem, 1, "1 648 000"); iCtrl.SetItemText(nItem, 2, "68.278.826");
iCtrl.SetItemText(nItem, 3, "Tehran"); iCtrl.SetItemText(nItem, 4, "1 April 1979");
iCtrl.SetItemText(nItem, 5, "ir");

nItem = iCtrl.InsertItem(0, "Colombia");
iCtrl.SetItemText(nItem, 1, "1 138.910"); iCtrl.SetItemText(nItem, 2, "41.662.073");
iCtrl.SetItemText(nItem, 3, "Bogota"); iCtrl.SetItemText(nItem, 4, "20 July 1810");
iCtrl.SetItemText(nItem, 5, "co");

nItem = iCtrl.InsertItem(0, "Angola");
iCtrl.SetItemText(nItem, 1, "1 246.700"); iCtrl.SetItemText(nItem, 2, "10.766.471");
iCtrl.SetItemText(nItem, 3, "Luanda"); iCtrl.SetItemText(nItem, 4, "11 November 1975");
iCtrl.SetItemText(nItem, 5, "ao");
}

- 4. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_699_0.png)

- 5. 关闭它并返回到 MSVC
- 6. 为准备视图的显示切换，在视图的头文件中按如下方式声明两个成员函数：
  - public:
  - DWORD GetViewType(void);
  - BOOL SetViewType(DWORD dwViewType);
  - };
- 7. 在视图的源文件中按如下方式实现成员函数：
  - DWORD CCountriesView::GetViewType(void)
  - {
  -     return (GetStyle() & LVS_TYPEMASK);
  - }
  -    
  - BOOL CCountriesView::SetViewType(DWORD dwViewType)
  - {
  - }
  - return (ModifyStyle(LVS_TYPEMASK, dwViewType & LVS_TYPEMASK));

- 8. 从“资源视图”选项卡显示 IDR_MAINFRAME 菜单。在“视图”类别中，在第一个空项添加一个分隔符
- 9. 单击下一个空字段，在“属性”窗口中单击 ID 字段。然后单击其箭头以选择 ID_VIEW_LARGEICON。将其标题设置为 Large &Icons
- 10. 以同样的方式，将下一项的 ID 设置为 ID_VIEW_SMALLICON，并将其标题设置为 &Small Icons
- 11. 以同样的方式，将下一项的 ID 设置为 ID_VIEW_LIST，并将其标题设置为 &List
- 12. 以同样的方式，将下一项的 ID 设置为 ID_VIEW_DETAILS，并将其标题设置为 &Details
- 13. 为允许用户更改视图，右键单击“大图标”菜单项，然后单击“添加事件处理程序...”
- 14. 在“消息类型”列表中，接受 COMMAND 消息。在“类列表”中，单击视图类。在“函数处理程序名称”中，将名称更改为 OnViewLargeIcon
- 15. 单击“添加并编辑”并按如下方式实现消息：
  ```
  void CCountriesView::OnViewLargeIcon()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_ICON )
          SetViewType(LVS_ICON);
  }
  ```
- 16. 以同样的方式，为“小图标”菜单项添加一个事件处理程序。将其 COMMAND 消息与视图类关联。将其名称更改为 OnViewSmallIcon
- 17. 按如下方式实现它：
  ```
  void CCountriesView::OnViewSmallIcon()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_SMALLICON )
          SetViewType(LVS_SMALLICON);
  }
  ```
- 18. 以同样的方式，为“列表”菜单项添加一个事件处理程序。将其 COMMAND 消息与视图类关联，并按如下方式实现：
  ```
  void CCountriesView::OnViewList()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_LIST )
          SetViewType(LVS_LIST);
  }
  ```
- 19. 以同样的方式，为“列表”菜单项添加一个事件处理程序。将其 COMMAND 消息与视图类关联，并按如下方式实现：
  ```
  void CCountriesView::OnViewDetails()
  {
      // TODO: Add your command handler code here
      if (GetViewType() == LVS_REPORT )
          SetViewType(LVS_REPORT);
  }
  ```

- 20. 测试应用程序并返回到 MSVC
- 21. 显示“添加资源”对话框并双击位图
- 22. 在“属性”窗口中，将位图的 ID 更改为 IDB_LARGE，并将其尺寸更改为 320x32
- 23. 按如下方式设计位图，或从随本书附带的资源中导入 Large.bmp 文件：

![](img/8d750926e7c1e0d6ded8725292a4384d_701_0.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_701_1.png)

- 24. 添加另一个位图。将其 ID 更改为 IDB_SMALL，并将其尺寸更改为 160x32
- 25. 按如下方式设计位图，或从随本书附带的资源中导入 small.bmp 位图：

![](img/8d750926e7c1e0d6ded8725292a4384d_701_2.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_701_3.png)

- 26. 在视图类的头文件中，声明名为 m_Large 和 m_Small 的两个 CImageList 变量
  ```
  protected:
  CImageList m_Large;
  CImageList m_Small;
  ```

  // Generated message map functions

  ```
  protected:
  ```

  ```
  };
  DECLARE_MESSAGE_MAP()
  ```

- 27. 要使用新位图，请按如下方式更改视图类的 OnInitialUpdate() 事件：
  ```
  void CCountriesView::OnInitialUpdate()
  {
  	CListView::OnInitialUpdate();

  	// TODO: You may populate your ListView with items by directly accessing
  	// its list control through a call to GetListCtrl().
  	CListCtrl& Ctrl = GetListCtrl();

  	ICtrl.InsertColumn(0, "Name", LVCFMT_LEFT, 100);
  	ICtrl.InsertColumn(1, "Area km2", LVCFMT_RIGHT, 80);
  	ICtrl.InsertColumn(2, "Population", LVCFMT_RIGHT, 100);
  	ICtrl.InsertColumn(3, "Capital", LVCFMT_LEFT, 80);
  	ICtrl.InsertColumn(4, "Independence", LVCFMT_RIGHT, 115);
  	ICtrl.InsertColumn(5, "Code", LVCFMT_CENTER, 40);

  	ICtrl.SetExtendedStyle(LVS_EX_GRIDLINES | LVS_EX_FULLROWSELECT);

  	ModifyStyle(0, LVS_REPORT);

  	m_Small.Create(IDB_SMALL, 16, 0, RGB(226, 174, 87));
  	m_Large.Create(IDB_LARGE, 32, 0, RGB(192, 192, 192));

  	ICtrl.SetImageList(&m_Small, LVSIL_SMALL);
  	ICtrl.SetImageList(&m_Large, LVSIL_NORMAL);

  	int nItem;

  	nItem = ICtrl.InsertItem(0, "Libya", 8);
  	ICtrl.SetItemText(nItem, 1, "1,759,540"); ICtrl.SetItemText(nItem, 2, "5,499,074");
  	ICtrl.SetItemText(nItem, 3, "Tripoli"); ICtrl.SetItemText(nItem, 4, "24 December 1951");
  	ICtrl.SetItemText(nItem, 5, "ly");

  	nItem = ICtrl.InsertItem(0, "Senegal", 7);
  	ICtrl.SetItemText(nItem, 1, "196,190"); ICtrl.SetItemText(nItem, 2, "10,580,307");
  	ICtrl.SetItemText(nItem, 3, "Dakar"); ICtrl.SetItemText(nItem, 4, "4 April 1960");
  	ICtrl.SetItemText(nItem, 5, "sn");

  	nItem = ICtrl.InsertItem(0, "Cuba", 6);
  	ICtrl.SetItemText(nItem, 1, "110,860"); ICtrl.SetItemText(nItem, 2, "11,263,429");
  	ICtrl.SetItemText(nItem, 3, "Havana"); ICtrl.SetItemText(nItem, 4, "20 May 1902");
  	ICtrl.SetItemText(nItem, 5, "cu");

  	nItem = ICtrl.InsertItem(0, "Spain", 5);
  	ICtrl.SetItemText(nItem, 1, "504,782"); ICtrl.SetItemText(nItem, 2, "40,217,413");
  	ICtrl.SetItemText(nItem, 3, "Pilot"); ICtrl.SetItemText(nItem, 4, "");
  	ICtrl.SetItemText(nItem, 5, "es");

  	nItem = ICtrl.InsertItem(0, "Indonesia", 4);
  	ICtrl.SetItemText(nItem, 1, "1,919,440"); ICtrl.SetItemText(nItem, 2, "234,893,453");
  	ICtrl.SetItemText(nItem, 3, "Jakarta"); ICtrl.SetItemText(nItem, 4, "17 August 1945");
  	ICtrl.SetItemText(nItem, 5, "id");

  	nItem = ICtrl.InsertItem(0, "Russia", 9);
  	ICtrl.SetItemText(nItem, 1, "17,075,200"); ICtrl.SetItemText(nItem, 2, "144,526,278");
  	ICtrl.SetItemText(nItem, 3, "Moscow");   ICtrl.SetItemText(nItem, 4, "24 August 1991");
  	ICtrl.SetItemText(nItem, 5, "ru");

  	nItem = ICtrl.InsertItem(0, "Armenia", 1);
  	ICtrl.SetItemText(nItem, 1, "29,800");   ICtrl.SetItemText(nItem, 2, "3.326 448");
  	ICtrl.SetItemText(nItem, 3, "Yerevan");   ICtrl.SetItemText(nItem, 4, "21 September 1991");
  	ICtrl.SetItemText(nItem, 5, "am");

  	nItem = ICtrl.InsertItem(0, "Iran", 3);
  	ICtrl.SetItemText(nItem, 1, "1 648 000");   ICtrl.SetItemText(nItem, 2, "68,278,826");
  	ICtrl.SetItemText(nItem, 3, "Tehran");   ICtrl.SetItemText(nItem, 4, "1 April 1979");
  	ICtrl.SetItemText(nItem, 5, "ir");

  	nItem = ICtrl.InsertItem(0, "Colombia", 2);
  	ICtrl.SetItemText(nItem, 1, "1,138,910");   ICtrl.SetItemText(nItem, 2, "41,662,073");
  	ICtrl.SetItemText(nItem, 3, "Bogota");   ICtrl.SetItemText(nItem, 4, "20 July 1810");
  	ICtrl.SetItemText(nItem, 5, "co");

  	nItem = ICtrl.InsertItem(0, "Angola", 0);
  	ICtrl.SetItemText(nItem, 1, "1,246,700");   ICtrl.SetItemText(nItem, 2, "10,766,471");
  	ICtrl.SetItemText(nItem, 3, "Luanda");   ICtrl.SetItemText(nItem, 4, "11 November 1975");
  	ICtrl.SetItemText(nItem, 5, "ao");
  }
  ```

- 28. 测试应用程序并返回到 MSVC




## 第 22 章：自定义库

- 树控件
- 树视图
- 列表控件
- 列表视图

### 22.1 库简介

#### 22.1.1 概述

库是一组函数、类或其他资源，可供需要已实现实体的程序使用，而无需了解这些函数、类或资源是如何创建或如何工作的。尽管库看起来像是一个完整的程序，但在严格意义上，它不是。例如，它不能被普通用户执行，也不能执行自己的程序。库使程序员可以轻松使用由其他人或公司创建的函数、类或资源，并信任这些外部来源是可靠且高效的。尽管创建或实现库的问题可能看起来令人生畏，但绝非如此。库只有两个困难方面：1）你为什么需要库？你想在库中放入什么？如你所见，我们提到的这两个“困难”方面与编程无关。我们也可以说，这两个问题我们都没有答案：这取决于你。我们在这里要做的是展示如何创建库，而不是为什么。我们还将展示如何将内容包含在库中。我们不会定义为什么你应该把这个函数而不是那个函数放入库中，因为根据我们的经验，这始终取决于程序员、项目或参与应用程序开发的一群人。

#### 22.1.2 库的特性

库的创建和运作方式与普通程序相同，使用函数或其他资源并与其他程序通信。为了实现其功能，库包含其他程序为完成其功能所需的函数。同时，库可能使用其他程序不需要的一些函数。出于这个原因，你将在库中创建或包含两种类型的函数。内部函数是仅由库本身使用的函数：使用库的程序（也称为库的客户端）不需要访问这些函数。外部函数是库的客户端可以访问的函数。

在你的程序中将要处理的库有两大类：静态库和动态库。创建每种库的过程差异最大，不一定是它们的功能。即便如此，创建每一类库都有各种技术（再次，我们坚持指出，创建库的过程将是你任务中最不困难的部分）。

Microsoft Visual C++ 6 已经为创建或配置库提供了各种选项。Visual C++ .Net 更进一步，提供了更多选择和改进。可用的类型包括静态库、Win32 动态链接库 (DLLs) 和 MFC DLLs。

### 22.2 通用静态库

#### 22.2.1 简介

静态库是一个包含函数、类或资源的文件，外部程序可以使用这些内容来补充其功能。要使用库，程序员需要创建指向它的链接。项目可以是控制台应用程序、Win32 应用程序或 MFC 应用程序。库文件的扩展名为 lib。

#### 22.2.2 创建静态库

要创建静态库，可以打开“新建项目”对话框，并将 Win32 Project 选择为应用程序类型。在 Win32 应用程序向导中，在“应用程序类型”部分选择“静态库”单选按钮。还可使用以下选项：

- 如果不选中“预编译头”选项，将为你创建一个空项目
- 如果选中“预编译头”选项，向导将为项目生成 StdAfx.h 头文件和 StdAfx.cpp 源文件。这样你可以在 StdAfx.h 中包含常用头文件，并在项目的每个文件中省略这些常用头文件。在必要时，编译器将从 StdAfx.h 中检索所需的头文件

在为静态库奠定基础后，你可以添加将成为库一部分的函数、类和/或资源。

#### 实践学习：创建静态库

- 1. 如有需要，启动 Microsoft Visual Studio 并显示“新建项目”对话框
- 2. 在“项目类型”列表中，确保选择 Visual C++ Projects 节点。在“模板”列表中，单击 Win32 Project。在“名称”编辑框中，将内容替换为 BusMath

![](img/8d750926e7c1e0d6ded8725292a4384d_706_0.png)

- 3. 单击“确定”
- 4. 在 Win32 应用程序向导中，单击“应用程序设置”。在“应用程序类型”部分，单击“静态库”

![](img/8d750926e7c1e0d6ded8725292a4384d_707_0.png)

- 5. 单击“完成”
- 6. 要添加头文件，在主菜单上单击“项目” -> “添加新项...”。在“添加新项 – BusMath”对话框中，在“模板”列表中，单击“头文件 (.h)”。将“名称”编辑框的内容替换为 bmcalc，然后单击“打开”
- 7. 在空文件中，声明以下函数：

```
#ifndef _BUSINESSMATH_H_
#define _BUSINESSMATH_H_

double Min(const double *Numbers, const int Count);
double Max(const double *Numbers, const int Count);
double Sum(const double *Numbers, const int Count);
double Average(const double *Numbers, const int Count);
long GreatestCommonDivisor(long Nbr1, long Nbr2);

#endif   // _BUSINESSMATH_H_
```

- 8. 要添加源文件，在主菜单上单击“项目” -> “添加新项...”。在“添加新项 – BusMath”对话框的“模板”列表中，单击“源文件 (.cpp)”。将“名称”编辑框的内容替换为 bmcalc，然后单击“打开”
- 9. 按如下方式实现函数：

```
#include "StdAfx.h"
#include "bmcalc.h"

double Min(const double *Nbr, const int Total)
{
    double Minimum = Nbr[0];

    for(int i = 0; i < Total; i++)
        if( Minimum < Nbr[i] )
            Minimum = Nbr[i];

    return Minimum;
}

double Max(const double *Nbr, const int Total)
{
    double Maximum = Nbr[0];

    for(int i = 0; i < Total; i++)
        if( Maximum < Nbr[i] )
            Maximum = Nbr[i];

    return Maximum;
}

double Sum(const double *Nbr, const int Total)
{
    double S = 0;

    for(int i = 0; i < Total; i++)
        S = S + Nbr[i];

    return S;
}

double Average(const double *Nbr, const int Total)
{
    double avg, S = 0;

    for(int i = 0; i < Total; i++)
        S = S + Nbr[i];
    avg = S / Total;

    return avg;
}

long GreatestCommonDivisor(long Nbr1, long Nbr2)
{
    while( true )
    {
        Nbr1 = Nbr1 % Nbr2;
        if( Nbr1 == 0 )
            return Nbr2;

        Nbr2 = Nbr2 % Nbr1;
        if( Nbr2 == 0 )
            return Nbr1;
    }
}
```

- 10. 要创建库，在主菜单上单击“生成” -> “生成 BusMath”
- 11. 要为控制台应用程序准备测试，显示“新建项目”对话框。在“项目类型”中，单击 Visual C++ Projects，并在“模板”列表中单击 Win32 Project。在“名称”编辑框中，键入 BusMathTest1 并按 Enter
- 12. 在 Win32 应用程序向导中，单击“应用程序设置”。在“应用程序类型”部分，单击“Windows 应用程序”单选按钮。在“其他选项”部分，单击“空项目”复选框

![](img/8d750926e7c1e0d6ded8725292a4384d_709_0.png)

- 13. 单击“完成”
- 14. 创建一个新的 C++ 源文件（“项目” -> “添加新项...” -> “C++ 文件 (.cpp)”），并将其命名为 Exercise
- 15. 打开 Windows 资源管理器或“我的电脑”
- 16. 找到包含上述项目的文件夹：BusMath。打开其 Debug 文件夹并复制 BusMath.lib 文件。显示 BusMathTest1 文件夹的内容并打开其中的 BusMathTest1 文件夹。注意它包含 Exercise.cpp。将 BusMath.lib 文件粘贴到包含 Exercise.cpp 的同一文件夹中
- 17. 从 BusMath 项目复制 bmcalc.h 头文件。仍在 Windows 资源管理器或“我的电脑”中，将 bmcalc.h 粘贴到包含 BusMath.lib 和 Exercise.cpp 的同一文件夹中
- 18. 返回 Visual Studio，要将库添加到当前项目，在主菜单上单击“项目” -> “添加现有项”。在“文件类型”组合框中，选择“所有文件”
- 19. 在文件列表中，单击 BusMath.lib

![](img/8d750926e7c1e0d6ded8725292a4384d_709_1.png)

- 20. 单击“打开”
- 21. 在空的 Exercise.cpp 文件中键入以下内容：

```cpp
#include <iostream>
#include "bmcalc.h"
using namespace std;
```





```
int main()
{
    double Numbers[] = { 12.55, 94.68, 8.18, 60.37, 104.502, 75.05 };
    int Count = sizeof(Numbers) / sizeof(double);

    double Total = Sum(Numbers, Count);
    double Avg = Average(Numbers, Count);
    double Low = Min(Numbers, Count);
    double High = Max(Numbers, Count);

    cout << "Characteristics of the list";
    cout << "\nMinimum: " << Low;
    cout << "\nMaximum: " << High;
    cout << "\nTotal: " << Total;
    cout << "\nAverage: " << Avg << endl;

    return 0;
}
```

- 22. 测试应用程序：

列表特性
最小值: 8.18
最大值: 104.502
总计: 355.332
平均值: 59.222
按任意键继续

- 23. 关闭它并返回到 MSVC
- 24. 若要使用 GUI 应用程序测试库，请显示“新建项目”对话框。在“项目类型”列表中，确保选中了“Visual C++ 项目”。在“模板”列表中，单击“MFC 应用程序”
- 25. 在“名称”编辑框中，键入 BusMathTest2 并按 Enter
- 26. 将应用程序类型设置为“基于对话框”。将对话框标题设置为“商业数学”并取消选中“关于框”复选框。单击“完成”
- 27. 在 Windows 资源管理器或“我的电脑”中，依次将 BusMath 项目中的 BusMath.lib 和 bmcalc.h 文件复制到主 BusMathTest2 文件夹内的 BusMathTest2 文件夹中
- 28. 删除“确定”按钮，并按如下所示设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_710_0.png)

| 控件 | ID | 标题 |
|---|---|---|
| 静态文本 | | 数字 &1: |
| 编辑框 | IDC_NUMBER1 | |
| 静态文本 | | 数字 &2: |
| 编辑框 | IDC_NUMBER2 | |
| 按钮 | IDC_CALCULATE | 计算(&C) |
| 静态文本 | | 最大公约数: |
| 编辑框 | IDC_GCD | |
| 按钮 | IDCANCEL | 关闭(&C) |

- 29. 为 IDC_NUMBER1 控件添加一个值变量，并将其命名为 m_Number1
- 30. 为 IDC_NUMBER2 控件添加一个值变量，并将其命名为 m_Number2
- 31. 为 IDC_GCD 控件添加一个值变量，并将其命名为 m_GCD
- 32. 若要将库添加到当前项目，在主菜单上单击“项目” -> “添加现有项目...”，然后选择 BusMath.lib
- 33. 在对话框上，双击“计算”按钮，并按如下所示实现其 OnClick 事件：

```
// BusMathTest2Dlg.cpp : implementation file
//

#include "stdafx.h"
#include "BusMathTest2.h"
#include "BusMathTest2Dlg.h"
#include ".\busmathtest2dlg.h"

#include "bmcalc.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif

// CBusMathTest2Dlg dialog

CBusMathTest2Dlg::CBusMathTest2Dlg(CWnd* pParent /*=NULL*/)
	: CDialog(CBusMathTest2Dlg::IDD, pParent)
	, m_Number1(_T("0"))
	, m_Number2(_T("0"))
	, m_GCD(_T("0"))
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CBusMathTest2Dlg::OnBnClickedCalculate()
{
	// TODO: Add your control notification handler code here
	int Nbr1, Nbr2, Result;

	UpdateData(TRUE);

	Nbr1 = atoi(m_Number1);
	Nbr2 = atoi(m_Number2);
	Result = GreatestCommonDivisor(Nbr1, Nbr2);

	m_GCD.Format("%d", Result);

	UpdateData(FALSE);
}
```

- 34. 测试应用程序。示例如下：

![](img/8d750926e7c1e0d6ded8725292a4384d_712_0.png)

- 35. 关闭它并返回到 MSVC

### 22.3 MFC 静态库

### 22.3.1 简介

MFC 静态库是包含 MFC 函数或类的库文件。此类库本机支持 MFC 字符串（例如 CString、CTime 等）、列表以及任何其他 C/C++ 或 MFC 全局函数。由于此库是 MFC 类型，因此只能由基于 MFC 的应用程序使用。

### 22.3.2 创建 MFC 静态库

若要创建 MFC 静态库，请在“新建项目”对话框中选择 Win32 项目。然后，在 Win32 应用程序向导中，在“应用程序类型”部分选择“静态库”单选按钮，并在“添加支持”部分单击 MFC 复选框。有以下两个选项可用：

- 如果不选择“预编译头”单选按钮，将创建一个空项目
- 如果选择“预编译头”单选按钮，向导将为项目生成 StdAfx.h 头文件和 StdAfx.cpp 源文件。向导还将在 StdAfx.h 头文件中包含 afx.h 和 afxwin.h 文件。你仍可以在 StdAfx.h 中添加任何必要的头文件

### 实践学习：创建静态 MFC 库

- 1. 若要启动新项目，在主菜单上单击“文件” -> “新建...”
- 2. 在“新建”对话框中，单击“项目”属性页
- 3. 在列表中，单击“Win32 静态库”
- 4. 在“项目名称”编辑框中，键入 MFCExt

![](img/8d750926e7c1e0d6ded8725292a4384d_713_0.png)

- 5. 单击“确定”

![](img/8d750926e7c1e0d6ded8725292a4384d_713_1.png)

- 6. 在“Win32 静态库 - 第 1 步，共 1 步”中，单击两个复选框，然后单击“完成”，再单击“确定”
- 7. 若要添加新头文件，在主菜单上单击“文件” -> “新建...”
- 8. 在“新建”对话框的“文件”属性页中，单击“C/C++ 头文件”。在“文件名”编辑框中，键入 mfcextent 并单击“确定”
- 9. 在空文件中，键入以下内容：

```
#ifndef MFCEXT_H_
#define MFCEXT_H_

namespace MFCExtensions
{
    BOOL    IsNatural(const CString Str);
    BOOL    IsNumeric(const CString Str);
    int     StringToInt(const CString Str);
    double  StringToFloat(const CString Str);
}
#endif // MFCEXT_H
```

- 10. 若要添加新源文件，在主菜单上单击“文件” -> “新建...”。在“新建”对话框的“文件”属性页中，单击“C++ 源文件”。在“文件名”编辑框中，键入 mfcextent 并单击“确定”
- 11. 在空文件中，键入以下内容：

```
#include "stdafx.h"
#include "mfcextent.h"

namespace MFCExtensions
{
 BOOL IsNatural(const CString Str)
 {
 // Check each character of the string
 // If a character at a certain position is not a digit,
 // then the string is not a valid natural number
 for(int i = 0; i < Str.GetLength(); i++)
 {
 if( Str[i] < '0' || Str[i] > '9' )
 return FALSE;
 }

 return TRUE;
 }

 BOOL IsNumeric(const CString Str)
 {
 // Make a copy of the original string to test it
 CString WithoutSeparator = Str;
 // Prepare to test for a natural number
 // First remove the decimal separator, if any
 WithoutSeparator.Replace(".", "");

 // If this number were natural, test it
 // If it is not even a natural number, then it can't be valid
 if( IsNatural(WithoutSeparator) == FALSE )
 return FALSE; // Return Invalid Number

 // Set a counter to 0 to counter the number of decimal separators
 int NumberOfSeparators = 0;

 // Check each character of the original string
 for(int i = 0; i < Str.GetLength(); i++)
 {
 // If you find a decimal separator, count it
 if( Str[i] == '.' )
 NumberOfSeparators++;
 }

 // After checking the string and counting the decimal separators
 // If there is more than one decimal separator,
 // then this cannot be a valid number
 if( NumberOfSeparators > 1 )
 return FALSE; // Return Invalid Number
 else // Otherwise, this appears to be a valid decimal number
 return TRUE;
 }

int StringToInt(const CString Str)
{
    // First check to see if this is a valid natural number
    BOOL IsValid = IsNatural(Str);

    // If this number is valid, then convert it
    if( IsValid == TRUE )
        return atoi(Str);
    else
    {
        // Return 0 to be nice
        return 0;
    }
}

double StringToFloat(const CString Str)
{
    // First check to see if this is a valid number
    BOOL IsValid = IsNumeric(Str);

    // If this number is valid, then convert it
    if( IsValid == TRUE )
        return atof(Str);
    else
    {
        // Return 0 to be nice
        return 0;
    }
}
```

- 12. 若要创建库，在主菜单上单击“生成” -> “生成 MFCExt.lib”
- “输出”窗口将指示已创建带有 .lib 扩展名的文件

![](img/8d750926e7c1e0d6ded8725292a4384d_715_0.png)

### 22.3.3 MFC 静态库测试

与上面看到的常规静态库一样，可以在控制台应用程序或图形应用程序中使用 MFC 静态库。主要区别在于应用程序必须能够使用 MFC。因此，在创建应用程序时，请指定将在共享 DLL 或静态 DLL 中使用 MFC。

### 实践学习：测试 MFC 静态库

- 1. 若要启动新应用程序，在主菜单上单击“文件” -> “新建...”
- 2. 在“新建”对话框的“项目”选项卡中，单击“MFC 应用程序向导”。在“项目名称”编辑框中，键入 MFCExtTest 并单击“确定”





- 3. 将项目类型设置为基于对话框，然后单击“下一步”

- 4. 取消“关于框”复选框的选中。将标题设置为 MFC 扩展库，然后单击“完成”，再单击“确定”

- 5. 按如下所示设计对话框：

![](img/8d750926e7c1e0d6ded8725292a4384d_716_0.png)

| 控件 | ID | 标题 | 其他属性 |
| :--- | :--- | :--- | :--- |
| 静态文本 | | 数字 1: | |
| 静态控件 | IDC_NUMBER1 | | 文本对齐: 右 |
| 静态文本 | | 数字 2: | |
| 编辑控件 | IDC_NUMBER2 | | 文本对齐: 右 |
| 按钮 | IDC_CALCULATE | 计算 | 默认按钮: 是 |
| 静态文本 | | 结果: | |
| 编辑控件 | IDC_RESULT | | 文本对齐: 右 |
| 按钮 | IDCANCEL | 关闭 |

- 6. 按 Ctrl + W 打开类向导。在“成员变量”选项卡中，为每个编辑框添加变量，如下所示：

![](img/8d750926e7c1e0d6ded8725292a4384d_716_1.png)

- 7. 使用 Windows 资源管理器或“我的电脑”，将先前创建的库文件夹中的 MFCExt.lib 和 mfcextent.h 文件复制到当前项目文件夹中（lib 和 h 文件位于不同文件夹，但应将其粘贴到当前项目的主文件夹中）

- 8. 要将库包含在当前项目中，在主菜单上单击“项目” -> “添加到项目” -> “文件”...

- 9. 将“文件类型”更改为库文件 (.lib)。选择 MFCExt.lib 文件，然后单击“确定”

- 10. 显示对话框。双击“计算”按钮。接受建议的函数名，然后单击“确定”

- 11. 按如下所示实现事件：

```cpp
// MFCExTestDlg.cpp : implementation file
//

#include "stdafx.h"
#include "MFCExTestDlg.h"
#include "MFCExTestDlg.h"

#include "mfcxtent.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMFCExTestDlg dialog

CMFCExTestDlg::CMFCExTestDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMFCExTestDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CMFCExTestDlg)
	m_Number1 = _T("0.00");
	m_Number2 = _T("0.00");
	m_Result = _T("0.00");
	//}}AFX_DATA_INIT
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CMFCExTestDlg::OnCalculateBtn()
{
	// TODO: Add your control notification handler code here
	double Number1, Number2, Result;

	UpdateData();

	// Evaluate the content of each operand edit box
	if (MFCExtensions::IsNumeric(m_Number1) == TRUE )
	{
		Number1 = MFCExtensions::StringToFloat(m_Number1);
	}
	else
	{
		AfxMessageBox("Invalid Number");
		Number1 = 0.00;
	}

	if (MFCExtensions::IsNumeric(m_Number2) == TRUE )
	{
		Number2 = MFCExtensions::StringToFloat(m_Number2);
	}
	else
	{
		AfxMessageBox("Invalid Number");
		Number2 = 0.00;
	}
	Result = Number1 + Number2;
	m_Result.Format("% .2f", Result);
	UpdateData(FALSE);
}
```

- 12. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_718_0.png)

### 22.4 Win32 DLL

### 22.4.1 简介

Win32 DLL 是一个库，可供运行在 Microsoft Windows 计算机上的程序使用。作为一个普通库，它由分组在一个文件中的函数和/或其他资源组成。DLL 缩写代表动态链接库。这意味着，与静态库不同，DLL 允许程序员决定其他应用程序何时以及如何链接到此类库。例如，DLL 允许不同的应用程序根据需要和情况使用其库。事实上，在不同编程环境中创建的应用程序可以使用存储在某个特定 DLL 中的函数或资源。出于这个原因，应用程序会动态链接到该库。

创建 DLL 与创建任何其他应用程序一样，作为一个项目。该项目必须至少包含一个文件。根据您的经验，您可能知道每个 C++ 程序都包含 main() 函数，每个 Win32 应用程序都包含 WinMain() 函数。这些函数被称为入口点，因为编译器始终将这些函数作为应用程序的起点来查找。同样，Win32 DLL 必须包含一个入口点函数。最常用作入口点的函数称为 DllMain。与使用 main() 的 C++ 程序不同，与使用 WinMain() 的 Win32 应用程序不同，DLL 可以有不同的函数作为入口点，但必须有一个入口点。在生成 DLL 时，您需要将入口点告知编译器。

创建 DLL 时，必须提供一种方式供外部应用程序访问 DLL 中包含的函数或资源。主要有两种方法：使用一条语句指示特定函数将被导出，或创建一个随 DLL 附带的其他特殊配置文件。

### 22.4.2 DLL 基础

我们已提到，DLL 是作为包含至少一个源文件的项目创建的，该源文件应提供一个入口点。创建 DLL 后，将生成并分发它，以便其他程序可以使用它。在生成时，必须创建一个随 DLL 附带的库文件。其他程序将使用此库文件来导入 DLL 中可用的内容：

![](img/8d750926e7c1e0d6ded8725292a4384d_719_0.png)

创建导入库后，它包含有关每个可用函数在 DLL 中所在位置的信息，并可以定位它。当应用程序需要使用 DLL 中包含的函数时，它会将请求提交给导入库。导入库会在 DLL 中检查该函数。如果函数存在，客户端程序可以使用它。如果不存在，库会将此信息告知应用程序，应用程序将显示错误。

通常，导入库是在生成 DLL 时创建的，但您必须提供一种机制供编译器创建它。主要有两种方法。您可以使用一种调用约定，使编译器能够检测哪些函数将对 DLL 的客户端可访问。在这种情况下，这些函数中的每一个都将以 `__declspec` 修饰符开头。在创建 DLL 时，`__declspec` 修饰符必须将 `dllexport` 关键字作为参数。

函数不必包含在包含入口点的主文件中；以这种方式包含可能只是方便。

### 实践学习：创建 DLL

- 1. 要启动新项目，在主菜单上单击“文件” -> “项目”...

- 2. 在“新建项目”对话框中，在“项目类型”列表中选择 Visual C++。在“模板”列表中，单击“Win32 项目”

- 3. 在“名称”编辑框中，键入 MomentOfInertia

![](img/8d750926e7c1e0d6ded8725292a4384d_720_0.png)

- 4. 单击“确定”

- 5. 在“Win32 应用程序向导”中，在左侧框架中单击“应用程序设置”。在“应用程序类型”部分，单击“DLL”单选按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_720_1.png)

- 6. 单击“完成”

- 7. 按如下所示更改 MomentOfInertia.cpp 文件的内容：

```cpp
// MomentOfInertia.cpp : Defines the entry point for the DLL application.
//

#include "stdafx.h"

// Calculation of the moment of inertia
// Rectangle
extern "C" __declspec(dllexport)double MOIRectangle(double b, double h);
// Semi-Circle
extern "C" __declspec(dllexport)double MOISemiCircle(double r);
// Triangle
extern "C" __declspec(dllexport)double MOITriangle(double b, double h, int);

BOOL APIENTRY DllMain( HANDLE hModule,
                       DWORD  ul_reason_for_call,
                       LPVOID lpReserved
)
{
return TRUE;
}
double MOIRectangle(double b, double h)
{
return b * h * h / 3;
}
double MOISemiCircle(double r)
{
const double PI = 3.14159;
return r * r * r * r * PI / 8;
}
double MOITriangle(double b, double h, int)
{
return b * h * h / 12;
}
```

- 8. 要创建 DLL，在主菜单上单击“生成” -> “生成 MomentOfInertia”

- 9. 打开 Windows 资源管理器并打开当前项目的 Debug 文件夹。注意，已创建一个带 dll 扩展名的文件和一个带 lib 扩展名的文件

### 22.4.3 Win32 DLL 测试

自然，在将 DLL 分发到其他应用程序之前，您应该对其进行测试，以确保其行为符合预期。为了使应用程序能够使用 DLL，它必须能够定位其 dll 和 lib 文件。最简单的方法是将这些文件直接复制并粘贴到客户端项目中。在某些情况下，DLL 及其库需要位于系统目录中。要使 DLL 对应用程序可用，必须将 DLL 导入到应用程序中。虽然有多种方法可以做到这一点，但最简单的方法是使用主菜单将其添加到项目中，即单击“项目” -> “添加现有项...”，然后选择 lib 文件。

我们已提到，在创建 DLL 时，应为每个将在 DLL 外部访问的函数使用 __declspec(dllexport) 修饰符。在使用 DLL 的项目中，每个将被访问的函数都必须使用 __declspec(dllimport) 修饰符进行声明。

### 实践学习：测试 DLL

- 1. 要启动新项目，显示“新建项目”对话框

- 2. 在“项目类型”中，单击“Visual C++ 项目”。在“模板”中，单击“MFC 应用程序”

- 3. 在“名称”编辑框中，键入 MOITest 并按 Enter

- 4. 在“MFC 应用程序向导”中，创建基于对话框且不带“关于框”的应用程序，并将对话框标题设置为“Moment Of Inertia DLL 测试”

- 5. 单击“完成”




6. 打开 Windows 资源管理器或我的电脑。找到包含 MomentOfInertia 项目的文件夹

7. 选中并复制 MomentOfInertia.dll 和 MomentOfInertia.lib 两个文件

![](img/8d750926e7c1e0d6ded8725292a4384d_722_0.png)

8. 找到包含当前新项目的文件夹，然后粘贴 dll 和 lib 文件：

![](img/8d750926e7c1e0d6ded8725292a4384d_722_1.png)

9. 返回 MSVC，在主菜单上单击“项目 -> 添加现有项...”

10. 在“添加现有项”对话框中，将“文件类型”更改为“所有文件”

11. 在文件列表中，单击 MomentOfInertia.lib

![](img/8d750926e7c1e0d6ded8725292a4384d_723_0.png)

- 12. 单击“打开”

- 13. 删除对话框上的 TODO 行。添加一个新按钮。将其标题更改为 MOI Test

- 14. 双击新按钮以启动其 BN_CLICKED 消息

- 15. 按如下方式实现：

```
// MOITestDlg.cpp : implementation file
//
#include "stdafx.h"
#include "MOITest.h"
#include "MOITestDlg.h"
#include ".\moi testdlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif

// Calculation of the moment of inertia
// Rectangle
extern "C" __declspec(dllimport)double MOIRectangle(double b, double h);
// Semi-Circle
extern "C" __declspec(dllimport)double MOISemiCircle(double r);
// Triangle
extern "C" __declspec(dllimport)double MOITriangle(double b, double h, int);
// CMOITestDlg dialog

CMOITestDlg::CMOITestDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMOITestDlg::IDD, pParent)
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CMOITestDlg::OnBnClickedButton1()
{
	// TODO: Add your control notification handler code here
	double MOI = MOIRectangle(3.25, 2.65);
	char Sentence[40];
	sprintf(Sentence, "Moment of Inertia: %.3f", MOI);
	MessageBox(Sentence);
}
```

- 16. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_724_0.png)

- 17. 关闭对话框并返回 MSVC

### 22.5 DLL 模块定义文件

### 22.5.1 定义文件基础

我们提到过，dll 必须提供一种导入其函数并使其可供客户端应用程序使用的方法。我们在上面学习了如何通过在至少一个函数前加上 `__declspec(dllexport)` 修饰符来帮助编译器创建导入库。Microsoft Windows 允许另一种技术。与在函数前加上修饰符不同，您可以改为添加一个称为模块定义文件的另一个对象。

定义文件是扩展名为 `.def` 的文本文件。它必须至少包含两个部分。第一部分由一行组成。它以 LIBRARY 关键字开头，后跟 DLL 的名称。您指定的名称必须与提供给其他应用程序使用的 DLL 的名称相同。第二部分以 EXPORTS 关键字开头，包含将要导出的函数列表。

在以下练习中，我们将创建一个可用于计算惯性矩的 DLL，使用以下插图和公式：

| 形状 | 图示 | 公式 |
| :--- | :--- | :--- |
| 矩形 | [带有 X、Y 轴和 b、h 尺寸的矩形图] | \( I_x = \frac{bh^3}{3} \)<br>\( I_y = \frac{hb^3}{3} \)<br>\( I_{xc} = \frac{bh^3}{12} \)<br>\( I_{yc} = \frac{hb^3}{12} \) |
| 半圆 | [带有半径 R 的半圆图] | \( I_{xc} = 0.110R^4 \)<br>\( I_{yc} = I_x = \frac{\pi R^4}{8} \) |
| 三角形 | [带有底边 b 和高 h 的三角形图] | \( I_{xc} = \frac{bh^3}{36} \)<br>\( I_x = \frac{bh^3}{12} \) |

### 实践学习：创建定义 DLL

- 1. 若要启动新应用程序，请打开“新建项目”对话框，并在“项目类型”列表中单击 Visual C++ 项目

- 2. 在“模板”列表中，单击 Win32 项目。在“名称”框中，键入 MomentInertia 并按 Enter

- 3. 在 Win32 应用程序向导中，单击“应用程序设置”。单击 DLL 单选按钮，然后单击“完成”

- 4. 若要添加头文件，在主菜单上单击“项目 -> 添加新项...”

- 5. 在“添加新项”对话框中，单击“头文件 (.h)”。在“名称”编辑框中，键入 MomentOfInertia 并按 Enter

- 6. 在空文件中，键入以下内容：

```
// MomentOfInertia.cpp : Defines the entry point for the DLL application.
//
#pragma once
```

- 7. 若要添加随附源文件，请显示“添加新项”对话框并选择 C++ 文件 (.cpp)。在“名称”编辑框中，键入 MomentOfInertia 并按 Enter

- 8. 在空文件中，键入以下内容：

```
#include "stdafx.h"
#include "MomentOfInertia.h"

const double PI = 3.14159;

// Rectangle
double MOIRectX(double b, double h)
{
	return b * h * h / 3;
}
double MOIRectY(double b, double h)
{
	return h * b * b / 3;
}
double MOIRectCX(double b, double h)
{
	return b * h * h * h / 12;
}
double MOIRectCY(double b, double h)
{
	return h * b * b * b / 12;
}

// Circle
double MOICircleXC(double r)
{
	return PI * r * r * r * r / 4;
}
double MOICircleYC(double r)
{
	return PI * r * r * r * r / 4;
}

// Semi-Circle
double MOISemiCircleX(double r)
{
    return r * r * r * r * PI / 8;
}
double MOISemiCircleXC(double r)
{
    return 0.110 * r * r * r * r;
}
double MOISemiCircleYC(double r)
{
    return MOISemiCircleX(r);
}

// Triangle
double MOITriangleX(double b, double h, int)
{
    return b * b * h * h / 12;
}
double MOITriangleXC(double b, double h, int)
{
    return b * b * h * h / 36;
}
```

- 9. 若要添加定义文件，请再次显示“添加新项”对话框。在“模板”列表中，单击“模块定义文件 (.def)”

- 10. 在“名称”编辑框中，键入 MomentInertia 并按 Enter

- 11. 按如下方式更改文件：

```
LIBRARY MomentInertia

EXPORTS
MOIRectX
MOIRectY
MOIRectXC
MOIRectYC

MOICircleXC
MOICircleYC

MOISemiCircleX
MOISemiCircleXC
MOISemiCircleYC;

MOITriangleX
MOITriangleXC
```

- 12. 若要创建 DLL，在主菜单上单击“生成 > 生成 MomentInertia”

### 22.5.2 定义文件 DLL 的用法

虽然我们提到过，您可以创建定义文件以获取导入库，但您不必使用它，当然也可以使用。我们上面使用的技术使编译器知道您需要导入库。这意味着您可以利用定义文件的至少两种不同方式（如我们已经指出的，DLL 最困难的方面基于决策，而不是如何创建库）。

再次说明，您可以在 DLL 的客户端应用程序中使用 dll 和 lib 文件，就像我们已经做的那样。如果您不想使用定义文件，则必须为客户端应用程序提供一种机制，以定位包含在您的 DLL 中的函数。这一次，您也可以采用不同的方法来做到这一点。当客户端应用程序想要使用函数时，它可以在将调用该函数的文件中声明该函数。声明作为正常的 C++ 函数声明完成。函数必须按其在 DLL 中出现的方式列出。这就是为什么您应该（老实说，您必须）始终为 DLL 提供文档：其他人或公司不应花费时间来预测或猜测您的 DLL 用途或包含内容。在以下示例中，名为 Number() 的函数从 main() 被调用。该函数仅被声明，但未定义，因为这已在 DLL 中处理：

```
#include <iostream>
using namespace std;

double Number();

int main()
{
    double Nbr = Number();

    cout << "Number: " << Nbr << endl;

    return 0;
}
```

另一种技术是包含包含 DLL 中函数定义的头文件。这意味着，除了 dll 和 lib 文件之外，如果您分发库，还必须分发头文件（前提是您不分发 def 文件，尽管您可以同时分发两者。）

### 实践学习：使用模块定义 DLL

- 1. 若要启动新应用程序，请显示“新建项目”对话框并选择 MFC 应用程序

- 2. 在“名称”编辑框中，键入 MOIDefTest 并按 Enter

- 3. 在 MFC 应用程序向导中，创建基于对话框且没有关于框的应用程序，并将对话框标题设置为“DLL 定义文件测试”

- 4. 单击“完成”

- 5. 打开 Windows 资源管理器或我的电脑。找到包含 MomentInertia 项目的文件夹

- 6. 选中并复制 MomentInertia.dll 和 MomentInertia.lib 两个文件

- 7. 找到包含当前新项目的文件夹，然后粘贴 dll 和 lib 文件

- 8. 返回 MSVC，在主菜单上单击“项目 -> 添加现有项...”

- 9. 在“添加现有项”对话框中，将“文件类型”更改为“所有文件”

- 10. 在文件列表中，单击 MomentInertia.lib

- 11. 单击“打开”

- 12. 删除对话框上的 TODO 行。添加一个新按钮。将其标题更改为 Moment Of Inertia

- 13. 双击新按钮以启动其 BN_CLICKED 消息




- 14. 按如下实现：

```cpp
// MOIDefTestDlg.cpp : implementation file
//
#include "stdafx.h"
#include "MOIDefTest.h"
#include "MOIDefTestDlg.h"
#include ".\moidefTestDlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif

double MOIRectX(double b, double h);
// CMOIDefTestDlg dialog

CMOIDefTestDlg::CMOIDefTestDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMOIDefTestDlg::IDD, pParent)
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CMOIDefTestDlg::OnBnClickedButton1()
{
	// TODO: Add your control notification handler code here
	double MOI = MOIRectX(3.25, 2.15);
	char Sentence[40];

	sprintf(Sentence, "Moment of Inertia: %.3f", MOI);
	MessageBox(Sentence);
}
```

![](img/8d750926e7c1e0d6ded8725292a4384d_729_0.png)

- 15. 测试应用程序
- 16. 关闭对话框并返回到 MSVC
- 17. 要使用头文件，返回到 Windows 资源管理器或我的电脑
- 18. 找到包含 MomentInertia 项目的文件夹并复制 MomentOfInertia.h 头文件
- 19. 将 MomentOfInertia.h 文件粘贴到包含当前项目的文件夹中
- 20. 按如下更改上述文件：

```cpp
#include "stdafx.h"
#include "MOIDefTest.h"
#include "MOIDefTestDlg.h"
#include ".\moidefTestDlg.h"
#include "MomentOfInertia.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif

// CMOIDefTestDlg dialog

CMOIDefTestDlg::CMOIDefTestDlg(CWnd* pParent /*=NULL*/)
: CDialog(CMOIDefTestDlg::IDD, pParent)
{
    m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}
```

- 21. 测试应用程序。然后关闭它并返回到 MSVC

## 索引

| 术语 | 页码 |
|------|------|
| % | 242 |

### A

| 术语 | 页码 |
|------|------|
| ACCEL | 81 |
| 加速键 | 80 |
| 加速键表 | 81 |
| 可访问的 | 79 |
| ACS_AUTOPLAY | 444, 446 |
| ACS_CENTER | 444 |
| ACS_TRANSPARENT | 444 |
| 激活 | 80 |
| 添加资源 | 64 |
| 添加/删除 | 443 |
| 优势 | 32 |
| AFX_IDL_STD_FRAME | 69 |
| AfxGetApp() | 43 |
| AfxGetMainWnd() | 39 |
| AfxMessageBox() | 54 |
| AfxRegisterWndClass() | 88, 312 |
| AFXWIN.H | 33 |
| 活动的 | 310 |
| Alt | 15, 80 |
| 替代的 | 76 |
| 外观 | 304, 309 |
| 应用程序 | 43, 64 |
| 应用程序 | 32 |
| 应用程序 | 12 |
| 区域 | 308 |
| 参数 | 51, 85 |
| 方向键 | 617 |
| 升序 | 670 |
| AssertValid() | 33 |
| 音频视频交错 | 443 |
| 音频/视频 | 443 |
| 自动播放 | 444 |
| 可用性 | 14, 310 |
| AVI | 443 |
| 轴 | 47 |

### B

| 术语 | 页码 |
|------|------|
| 背景 | 88 |
| 位运算的 | 44 |
| 黑色 | 84 |
| BN_CLICKED | 611 |
| BN_DOUBLECLICKED | 611 |
| 边框 | 341 |
| 底部 | 49, 51 |
| 中断 | 305 |
| BS_3STATE | 604, 605 |
| BS_AUTOCHECKBOX | 608 |
| BS_CHECKBOX | 608 |
| 内置类 | |
| CPoint | 47 |
| CSize | 48 |
| 内置结构 | |
| POINT | 47 |
| 按钮 | 59, 79 |
| BUTTON | 311 |
| 按钮 | |
| 关闭 | 44 |
| 热点 | 85 |
| 最小化 | 44 |
| 新建项目 | 17 |

### C

| 术语 | 页码 |
|------|------|
| 候选 | 307 |
| 标题 | 80, 337 |
| 笛卡尔 | 46 |
| 情况 | 305 |
| 类别 | 304 |
| 类别 | 17 |
| 类别 | 80 |
| cbClsExtra | 305 |
| CBS_AUTOHSCROLL | 635 |
| CBS_DROPDOWN | 635 |
| CBS_DROPDOWNLIST | 635 |
| cbSize | 304 |
| CButton | 607 |
| cbWndExtra | 305 |
| CCmdTarget | 33 |
| CCreateContext | 310 |
| CD | 30 |
| CDialog | 347 |
| 居中 | 444 |
| CFrameWnd | 30, 38 |
| Create() | 88 |
| 字符 | 239 |
| 特性 | 307 |
| 检查 | 33 |
| 检查过程 | 33 |
| 类视图 | 18 |
| 类 | 32 |
| 类 | |
| ACCEL | 81 |
| 剪辑 | 443 |
| CListCtrl | 666 |
| 关闭 | 14 |
| CObject | 32 |
| 折叠 | 18 |
| 颜色 | 304 |
| 组合框 | 635 |
| COMBOBOX | 311 |
| 普通的 | 86 |
| 公司 | 82 |
| 编译器 | 38, 64, 81 |
| 计算机 | 46, 239 |
| 连续的 | 239 |
| 常量 | 64 |
| 常量 | 32 |
| 构造函数 | 32, 47 |
| 容器 | 79, 307 |
| 内容 | 32 |
| 控件 | 51, 304 |
| 控制面板 | 83 |
| 控件 | |
| 动画 | 444 |
| 组合框 | 635 |
| 组框 | 617 |
| 列表框 | 618 |
| 单选按钮 | 617 |
| 控件样式 | |
| ACS_AUTOPLAY | 444, 446 |
| ACS_CENTER | 444 |
| ACS_TRANSPARENT | 444 |
| BS_3STATE | 605 |
| BS_AUTOCHECKBOX | 608 |
| BS_CHECKBOX | 608 |
| 组合框 | |
| CBS_AUTOHSCROLL | 635 |
| CBS_DROPDOWN | 635 |
| CBS_DROPDOWNLIST | 635 |
| LBS_MULTIPLESEL | 618 |
| 列表框 | |
| LBS_EXTENDEDSEL | 618 |
| LVS_ICON | 667 |
| LVS_LIST | 667 |
| LVS_NOSCROLL | 669 |
| LVS_REPORT | 667 |
| LVS_SHOWSELALWAYS | 669 |
| LVS_SINGLESEL | 669 |
| LVS_SMALLICON | 667 |
| LVS_SORTASCENDING | 670 |
| 坐标系 | 46 |
| 复制 | 32 |
| 复制 | 14 |
| 拷贝构造函数 | 32 |
| 版权 | 82 |
| 角 | 444 |
| CPoint | 46, 447 |
| CPoint() | 47 |
| CreateWindow() | 307 |
| 创建 | 32 |
| 创造性的 | 84 |
| Ctrl | 618 |
| 当前版本 | 82 |
| 光标 | 83 |
| 光标 | 64 |
| 自定义的 | 89 |
| 自定义控件 | 312 |
| 自定义 | 17 |
| 剪切 | 14 |
| CWnd | 38 |
| GetClientRect() | 411 |
| CheckDlgButton() | 608 |
| CX | 48 |
| CY | 48 |

### D

| 术语 | 页码 |
|------|------|
| 数据类型 | 32 |
| 数据类型 | |
| char | 239 |
| LPTSTR | 65 |
| 声明 | 309 |
| DECLARE_DYNCREATE | 42 |
| 默认 | 305 |
| 默认按钮 | 59 |
| 定义 | |
| 加速键 | 81 |
| 访问键 | 80 |
| 动画 | 443 |
| 复选框 | 602 |
| 子 | 306 |
| 组合框 | 633 |
| 光标 | 83 |
| 高度 | 51 |
| 热点 | 84 |
| 标识符 | 65 |
| 列表框 | 617 |
| 列表控件 | 665 |
| 菜单分隔符 | 79 |
| 消息框 | 53 |
| 父 | 306 |
| 快捷键 | 80 |
| 字符串表 | 86 |
| 工具栏 | 79 |
| 版本 | 82 |
| 宽度 | 51 |
| Windows 资源 | 64 |
| DefWindowProc() | 305 |
| 删除 | 310 |
| 依赖的 | 310 |
| 派生 | 42, 309 |
| 描述 | 38 |
| 描述 | 32 |
| 对话框 | 53 |
| 对话框 | 64 |
| 对话框 | |
| 添加新项 | 37 |




- 添加资源 64

- 自定义 18

- 项目设置 37

- 资源符号 87

- Win32 应用程序向导 34

- 尺寸 51

- 讨论 306

- DispatchMessage() 305

- 显示 304

- 距离 48, 50

- 可停靠的 307

- 向下 617

- 下拉列表 635

- 下拉列表 635

- DVD 30

- dwDefaultStyle 91

- dwExStyle 307

- DWORD 307

- dwStyle 307, 310

- 动态的 32

### E

- 编辑 75

- EDIT 311

- 高效的 79, 304

- 回车 30

- 环境 64

- 环境 12

- 配备 79

- 错误 310

- Esc 15

- 事件 310

- 事件
  - BN_DOUBLECLICKED 611

- 演变 443

- 示例 75

- 存在 306

- 退出 14

- 展开 18

- 扩展 64

- 扩展
  - .avi 443

- 外部的 64

### F

- F1 30

- F10 15, 80

- FALSE 33

- 功能 32

- 文件 75

- 文件处理 75

- 窗体 306

- 格式化 86

- 基础 310

- 四 49

- 框架 306

- 框架 54

- 框架函数
  - AfxGetMainWnd() 55
  - AfxMessageBox() 54
  - AfxRegisterWndClass() 91

- 函数 304

- 功能 32, 47, 309

- 函数 32

### G

- 垃圾 306

- 几何的 49

- GetClientRect() 411

- GetMessage() 305

- 图形 443

- 握柄 16

### H

- 句柄 308

- hbrBackground 305

- hCursor 305

- 头文件 64

- 头文件 18

- 高度 48

- 帮助 30

- hIcon 305

- hIconSm 305

- hInstance 304, 307

- HINSTANCE 304, 307

- hMenu 307

- HMENU 307

- 水平的 47

- 水平对齐 604

- 主机 307, 444

- 热点 84

- hPrevInstance 304

- HTML 帮助 30

- HWND 304

- hWndParent 307

### I

- 图标 307

- IDABORT 61

- IDCANCEL 61

- 标识符 65, 76

- IDI_APPLICATION 88

- IDIGNORE 61

- IDNO 61

- IDOK 61

- IDRETRY 61

- IDYES 61

- IMPLEMENT_DYNCREATE 42

- 独立的 307

- 索引 30

- 指示器 84

- 信息 82

- 继承 32, 310

- 初始化 309

- InitInstance() 33

- 实例 32

- int 307

- 整数 64

- 集成开发环境 13

- 直观的 84

- 项目 304

### J

- 作业 307

### K

- 键盘 80

- 键 80

### L

- 左 49, 51

- 库 32, 47, 307

- 库 12

- 行 76

- 列表框 443

- 列表框 618

- 列表控件 665

- 基于列表的 304

- LISTBOX 311

- 定位 47

- 位置 38, 47, 49

- 位置 305

- lpszClassName 307

- LPCTSTR 307

- lpfnWndProc 305

- lpParm 307

- LPSTR 304

- lpszClassName 312

- lpszMenuName 305

- lpszWindowName 38

- LPTSTR 65

- LPVOID 307

- lpWindowName 307

- LVS_SHOWSELALWAYS 669

- LVS_SORTASCENDING 670

- LVS_SORTDESCENDING 670

### M

- m_hWnd 55

- m_pMainWnd 39

- 宏 42

- 宏
  - MAKEINTRESOURCE 65

- 主 304

- 主菜单 74

- MAKEINTRESOURCE 65

- 管理 64

- 最大化 45

- 最大化框 338

- 最大化窗口 45

- MDICLIENT 311

- 度量 48

- 成员 32

- 内存 239, 306

- 菜单 74

- 菜单
  - 自定义 17
  - 调试 17
  - 消息框 17

- Microsoft 开发环境 37

- 消息 33

- 消息
  - BN_CLICKED 611

- 方法 38

- 方法
  - Create() 39

- MFC 12

- MFC 类
  - CButton 306
  - CCmdTarget 33
  - CFrameWnd 38, 309
    - Create() 38, 52, 88, 91
    - LoadFrame() 91
  - CListBox 618
  - CListCtrl 666
  - CObject 32
    - AssertValid() 33
    - Serialize() 32
  - CStatic 309
  - CView 306, 309
  - CWinApp 33
    - InitInstance() 33
    - LoadCursor() 89
    - LoadIcon() 89
  - CWndInThread 33
  - m_pMainWnd 39
  - CWnd 38, 306
  - CheckDlgButton() 608

- MFC 函数
  - AfxRegisterWndClass() 88, 91

- MFC 库类
  - CDialog 347

- MFC 类
  - CButton 607

- Microsoft 12

- Microsoft 开发环境 13

- Microsoft 基础类 12

- Microsoft 基础类 (MFC) 32, 47

- Microsoft Windows 32

- 最小化 13, 44

- 最小化框 337

- 最小值 84

- 监视器 38, 46, 49




### M
- 鼠标 64, 80
- 鼠标 83
- 移动 307
- MSDN 库 30
- MSG 304
- 多重选择 618
- 互斥 603

### N
- 名称 38
- 导航 617
- nCheck 609
- nCmdShow 304
- 必要的 79
- 新符号 87
- 新闻组 30
- nFrom 446
- nHeight 307
- nIDButton 609
- nRep 446
- nTo 446
- NULL 38
- 空终止 38
- nDefinition 239
- nWidth 307

### O
- 对象 32, 304
- 对象 64
- 正式名称 82
- 联机帮助 30
- 打开解决方案 14
- 打开 32
- 操作系统 47
- 操作系统 32
- 操作系统 109
- 运算符 44, 309
- 选项 309
- 选项 443
- OR 44
- 原点 50
- 重叠 340
- 重载 89

### P
- 父级 32
- 父级关系 307
- 部件 64
- 粘贴 14
- pContext 310
- 执行 79
- 人员 82
- 图片 304
- 图片框 446
- 图片 64, 443
- 像素 48
- POINT 47
- 指针 83
- 多态 310
- 弹出 339
- 弹出菜单 76
- 位置 84
- 正的 33
- 拥有 307
- PostQuitMessage() 305
- pParentWnd 52, 91
- 精确的 312
- 存在 84
- 质数 307
- 进程 81
- 生成 443
- 产品 82
- 程序 64
- 编程 12
- 基于进度的 304
- 项目 75
- 项目
  - Clarksville Ice Scream 2 634
  - 控件 310
  - 练习1 22
  - MsgBox 55
  - 资源 65
  - 表向导 617
  - Win32C 304
  - Windows 基础 34
- 属性 309
- 属性 80
  - 自动播放 444
  - 边框 341
  - 居中 444
  - 组合框
    - 自动水平滚动 635
    - 数据 635
    - 类型 635
  - 禁用 618
  - 水平对齐 604
  - 列表框
    - 选择 618
  - 列表控件
    - 无滚动 669
    - 始终显示选择 669
    - 单选 669
    - 排序 670
  - 推送式 604
  - 透明 444
  - 三态 604, 605
  - 垂直对齐 604
- 受保护的 310
- 公共的 310
- 推送式 604

### R
- rc 64
- 恢复 306
- 矩形 49, 310
- 矩形 49
- rectDefault 52
- 重做 14
- RegisterClassEx() 305
- 关系 306
- 发行版本号 82
- 请求 304
- 请求 12
- 资源文件 18
- 资源视图 19
- resource.h 76
- 返回 64, 305
- 返回 33
- RichEdit 311
- RICHEDIT_CLASS 311
- 右侧 49, 51
- 角色 307
- 规则 75
- 规则 310

### S
- 全部保存 14
- 保存 32
- 作用域 310
- 屏幕 38, 46
- SCROLLBAR 311
- 秒 68
- 节 74, 312
- 分隔符 239
- 分隔符 79
- Serialize() 32
- 系列 443
- 形状 84
- Shift 618
- 快捷键 80
- 显示 304
- 始终显示选择 669
- ShowCursor() 85
- ShowWindow() 305
- 简单 634
- 单个 618
- 单选 669
- 大小 38, 48, 307
- 解决方案资源管理器 18, 30
- 声音 64
- 源文件 18
- 空格 306, 617
- sprintf() 242
- 正方形 602
- 标准光标 83
- 开始 12
- 静态 304
- STATIC 311
- 流 32
- 流式 32
- 严格 75
- 字符串 38
- 字符串 239
  - 定义 86
  - 字符串表 86
- 结构 51, 307
- 样式 310
- 样式 340
- 样式
  - BS_3STATE 604
  - WS_BORDER 44
  - WS_MAXIMIZE 45
  - WS_MAXIMIZEBOX 45
  - WS_MINIMIZE 45
  - WS_MINIMIZEBOX 45
  - WS_OVERLAPPED 44
  - WS_SYSMENU 44
  - WS_THICKFRAME 46
  - WS_VISIBLE 43
- 建议 75
- 开关 305
- 符号 44
- 符号 239
- 语法 38
- 系统 44
- 系统按钮
  - 关闭 14
  - 最大化 14
  - 最小化 14
  - 还原 14
- 系统图标 13
- 系统菜单 338

### T
- 任务 304, 443
- 任务栏 12
- 技术 308
- 基于文本的 304
- 时间 80
- 标题栏 44, 307
- 工具提示 17
- 工具栏 306
- 工具栏
  - 定义 16
  - 标准 16
- 顶部 49, 51
- 翻译 81
- TranslateMessage() 305
- 透明度 84
- 透明 444
- 三态 604, 605
- TRUE 33



### U

- UINT 305
- 撤销 14
- 无符号整型 33
- 向上 617
- UpdateWindow() 305
- 左上角 444
- 在共享 DLL 中使用 MFC 37
- 用户 304
- uType 58

### V

- 有效性 32
- 有价值的 307
- 变量 32, 47, 309
- 变量 32
- 版本 82
- 版本信息编辑器 82
- 垂直 47
- 垂直对齐 604
- 视频 443
- 视图 75
- 可见性 306
- 可见 309
- Visual C++ 12, 54
- Visual Studio 12
- Visual Studio IDE 75

### W

- 网站 30
- 白色 84, 88
- 宽度 48
- Win32 38, 47

### Win32 函数

- CreateWindow() 307
- MessageBox() 54
- RegisterClassEx() 305
- ShowCursor() 85

### Win32 结构

- POINT 48
- Windows 12
- WinMain 30
- WM_DESTROY 305
- WNDCLASS 307
- WNDCLASSEX 307
- WordPerfect 75
- WPARAM 305
- WS_BORDER 44
- WS_CAPTION 43
- WS_MAXIMIZE 45
- WS_MAXIMIZEBOX 45
- WS_MINIMIZE 45
- WS_OVERLAPPED 44
- WS_OVERLAPPEDWINDOW 305
- WS_SYSMENU 44
- WS_THICKFRAME 46
- WS_VISIBLE 43

### X

- x 47, 307

### Y

- y 47, 307
- 年 82
