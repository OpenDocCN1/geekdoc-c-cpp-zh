

## U

UML：统一建模语言。一种用于表示需求和设计的标准、图形化手段。

一元运算符：只接受一个操作数的运算符，例如 `a++`，与二元运算符（接受两个操作数，例如 `a + b`）相对。

无符号：只能保存正值的变量类型。

用例：描述程序将如何被使用。

## V

变量：可用于存储值的命名内存位置。

虚函数：C++ 实现多态的一种方式。这允许你将派生对象视为基对象。

v-table：跟踪各个对象中创建的虚函数的内部机制。

## W

瀑布模型：一种在产品传递到下一阶段之前完成每个阶段的方法。每个阶段都是离散且自包含的。这可以应用于软件开发或任何项目（包括建造房屋或汽车等等）。

空白：空格、制表符和换行符。

## APPENDIX C

### 本书的网站

本书拥有一个网站，提供源代码文件、读者问题的解答以及更多帮助。

如果对本书涵盖的任何主题不清楚，请访问本书网站 http://cplusplus.cadenhead.org 以获取帮助。

本书网站提供以下内容：

- 错误更正和澄清：当错误被带到我的注意时，它们会在网站上附带更正后的文本以及任何其他可能有帮助的材料进行描述。
- 读者问题的解答：如果读者有本书问答部分未涵盖的问题，许多问题会在网站上呈现。
- 本书24小时内你创建的所有程序所需的源代码、类文件和资源。
- 示例 C++ 程序：本书中介绍的一些程序的可运行版本可在网站上获取。
- 每小时末尾建议的活动的解答，包括源代码。
- 本书中提到的网站的更新链接：如果书中提到的网站已更改地址且我知道新链接，我会在此处提供。

你也可以通过访问本书网站给我发送电子邮件。点击任何页面上的 Feedback 链接。

> —Rogers Cadenhead

本页故意留空

## APPENDIX D

### 在 Windows 上使用 MinGW C++ 编译器

本书适用于支持 C++14（C++ 编程语言的当前版本）的任何编程工具或集成开发环境（IDE）。如果你已经拥有 Microsoft Visual Studio 或 C++ Builder 等 IDE，并且知道它支持 C++14，你可以使用它，并立即停止阅读本附录。

对于想要学习 C++ 的 Windows 用户来说，一个流行且免费的选择是 GCC 编译器，它是该语言开源编程工具包的一部分。GCC 适用于 Windows、Mac OS 和 Linux，是一组在命令窗口而非图形用户界面中使用的程序。你可以在任何喜欢的文本编辑器中编辑程序，然后键入命令以使 C++ 编译器和链接器创建程序的可执行代码。

GCC 包含在 MinGW 中，MinGW 是一组称为 Minimalist GNU for Windows 的程序。在本附录中，你将学习如何下载、安装和设置 MinGW 以在 Windows 计算机上工作。

### 下载 MinGW-w64

Windows 上最新版本的 MinGW 是 MinGW-64，可以从该项目的 Sourceforge 仓库 http://sourceforge.net/projects/mingw-w64 下载。该网站包含大量文件，包括高级程序员可以检查和修改的源代码，但你只需要该程序的 Windows 主安装文件。

点击导航栏中的 Files 链接（该导航栏还包括 Summary、Support 和 Wiki 等链接）。

将打开一个列出项目文件夹和文件的页面。在顶部附近，应该有一行写着“Looking for the latest version?”，后面跟着文本为 Download Official MinGW-w64 installer 的链接。点击此链接。MinGW-64 下载应在几秒钟后自动开始。

(如果找不到此链接，请尝试 http://sourceforge.net/projects/mingw-w64/files/latest/download?source=files。)

此下载是一个安装向导。运行它以开始安装软件。

向导会向你展示 Version、Architecture 和 Build Revision 等设置选项。作为 MinGW-w64 的新用户，你可以单击 Next 以接受这些设置的默认值。

系统会要求你选择一个用于存储软件的目标文件夹。与其使用默认值，不如选择更好的方案：在 Destination folder 文本字段中键入 `C:\MinGW\`，如图 D.1 所示。（这假设 `C:\` 是你的主驱动器，如大多数 Windows 用户一样。）

![](img/c6e027e41207f35531fd98ccb36ed4fe_443_0.png)

图 D.1 为 MinGW 选择文件夹。

单击 Next 在所选文件夹中安装软件。此过程由进度条跟踪，完成后单击 Finish 关闭向导。

软件安装完成后，你必须手动配置 Path，这是一个 Windows 环境变量。

### 设置 Path 环境变量

MinGW 工具在命令窗口中使用。为了使这些命令正常工作，Windows 必须知道 GCC 编译器和其他工具的位置。

这些工具位于项目主文件夹内的 bin 子文件夹中。

如果选择 `C:\MinGW` 作为主文件夹，则工具位于 `C:\MinGW\mingw32\bin`。

此文件夹必须包含在 Path 中，Path 是一个包含文件夹列表的环境变量。Windows 在你键入命令时使用 Path 来定位程序。

控制面板中有一个 Environment Variables 对话框。

在 Windows 10 上，按以下步骤设置 Path 变量：

1. 在任务栏的搜索框中输入 environment。搜索结果列表将出现在框上方。
2. 顶部搜索结果之一是 Enter environment variables for your account。点击此结果。System Properties 对话框将打开。
3. 单击 Environment Variables 按钮。将打开一个标题为该名称的对话框。
4. 在 System Variables 窗格中，向下滚动并选择 Path，然后单击 System Variables 窗格下方的 Edit 按钮。Edit Environment Variables 对话框将出现。
5. Edit Environment Variables 对话框列出了 Path 中的所有文件夹。要添加新文件夹，请单击 New 按钮。列表底部将打开一个条目，如图 D.2 所示。

![](img/c6e027e41207f35531fd98ccb36ed4fe_445_0.png)

图 D.2 编辑 Path 系统变量。

### 将 MinGW 添加到 Path

6. 输入 MinGW 工具的位置 `C:\MinGW\mingw32\bin`，然后按 Enter。此文件夹将添加到列表底部。
7. 因为你的计算机上可能有旧版本的 GCC，因此最好将其移到顶部。选择 `C:\MinGW\mingw32\bin` 并反复单击 Move Up 按钮，直到它成为列表中的第一个项目。
8. 单击 OK 关闭对话框，单击 OK 关闭 Environment Variables 对话框，单击 OK 关闭 System Variables 对话框。

MinGW 的位置已添加到你的 path 中。继续进行“Testing Your Installation”部分。

在较早版本的 Windows 上，按以下步骤设置 Path 变量：

1. 在“开始”菜单上，右键单击 Computer 或 My Computer，然后从弹出的菜单中选择 Properties。
2. 单击 Advanced system settings 链接。System Properties 对话框将打开。
3. 单击 Environment Variables 按钮。Environment Variables 对话框将打开。
4. 在 System Variables 窗格中，向下滚动直到看到 Path 项目。
5. 选择 Path，然后单击 System Variables 窗格下方的 Edit 按钮。
6. Edit System Variable 对话框将打开（图 D.3）。

![](img/c6e027e41207f35531fd98ccb36ed4fe_446_0.png)

图 D.3 编辑 Path 系统变量。

7. 在 Variable Value 字段中，将光标移到最左侧。
8. 在该光标位置，输入 MinGW 工具的位置 `C:\MinGW\mingw32\bin`，然后单击 OK。

这会将 MinGW 添加到你的 path 中。

更改 path 后，关闭当前打开的任何命令窗口，然后打开一个新窗口。

### 测试你的安装

MinGW 需要使用命令窗口来编译 C++ 程序、运行它们以及处理其他任务。

