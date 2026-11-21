

## 收集用户输入

完成本章后，您将能够：

- 使用 Menu 和 MenuItem 类为 Microsoft Windows Presentation Foundation (WPF) 应用程序创建菜单。
- 当用户单击菜单命令时，响应菜单事件并执行处理。
- 使用 ContextMenu 类创建上下文相关的弹出菜单。
- 通过代码操作菜单，并创建动态菜单。
- 在应用程序中使用 Windows 通用对话框提示用户输入文件名。
- 构建可利用多线程提高响应能力的 WPF 应用程序。

在第 23 章“Windows Presentation Foundation 简介”中，您了解了如何创建由一系列控件和事件组成的简单 WPF 应用程序。许多专业的基于 Microsoft Windows 的应用程序也提供包含命令和选项的菜单，使用户能够执行与应用程序相关的各种任务。在本章中，您将学习如何使用 Menu 控件创建菜单并将其添加到窗体。您将了解当用户单击菜单上的命令时如何响应。您将学习如何创建内容根据当前上下文而变化的弹出菜单。最后，您将了解作为 WPF 库一部分提供的通用对话框类。使用这些对话框类，您可以以快速、简便且熟悉的方式提示用户输入常用项目，例如文件和打印机。

### 菜单指南和样式

如果您查看大多数基于 Windows 的应用程序，会注意到菜单栏上的某些项目往往反复出现在同一位置，并且这些项目的内容通常是可预测的。例如，“文件”菜单通常是菜单条上的第一个项目，在该菜单上您通常会找到创建新文档、打开现有文档、保存文档、打印文档和退出应用程序的命令。

> **注意** 术语 *文档* 是指应用程序操作的数据。在 Microsoft Office Excel 中，它是工作表；在第 22 章中您创建的 Bellringers 应用程序中，它可能是新成员的详细信息。

这些命令出现的顺序在不同应用程序中通常是相同的；例如，“退出”命令始终是“文件”菜单上的最后一个命令。“文件”菜单上可能还有其他特定于应用程序的命令。

应用程序通常包含一个“编辑”菜单，其中包含“剪切”、“粘贴”、“清除”和“查找”等命令。菜单栏上通常还有一些其他特定于应用程序的菜单，但同样，惯例规定最后一个菜单是“帮助”菜单，其中包含访问应用程序帮助系统的途径以及包含应用程序版权和许可详细信息的“关于”信息。在设计良好的应用程序中，大多数菜单都是可预测的，并有助于确保应用程序易于学习和使用。

> **提示** Microsoft 在 Microsoft 网站 http://msdn2.microsoft.com/en-us/library/Aa286531.aspx 上发布了一整套构建直观用户界面的指南，包括菜单设计。

### 菜单和菜单事件

WPF 提供 Menu 控件作为菜单项的容器。Menu 控件为定义菜单提供了基本外壳。与 WPF 的大多数方面一样，Menu 控件非常灵活，因此您可以定义由几乎任何类型的 WPF 控件组成的菜单结构。您可能熟悉包含可单击以执行命令的文本项的菜单。WPF 菜单还可以包含按钮、文本框、组合框等等。您可以使用设计视图窗口中的 XAML 窗格定义菜单，也可以使用 Microsoft Visual C# 代码在运行时构建菜单。布局菜单只是故事的一半。当用户单击菜单上的命令时，用户期望有事情发生！您的应用程序通过捕获菜单事件并执行代码来响应命令，这与处理控件事件的方式非常相似。

### 创建菜单

在以下练习中，您将使用 XAML 窗格为 Middleshire Bell Ringers Association 应用程序创建菜单。您将在本章后面了解如何通过代码操作和创建菜单。

### 创建应用程序菜单

- 1. 如果 Microsoft Visual Studio 2010 未运行，请启动它。
- 2. 打开位于“文档”文件夹中 \Microsoft Press\Visual CSharp Step By Step(Chapter 23)\BellRingers 文件夹中的 BellRingers 解决方案。这是您在第 22 章中构建的应用程序的副本。
- 3. 在设计视图窗口中显示 MainWindow.xaml 文件。
- 4. 从工具箱中，将“所有 WPF 控件”部分的 DockPanel 控件拖动到窗体上的任意位置。（确保将其放置在窗体上，而不是窗体上的某个控件上。）在“属性”窗口中，将 DockPanel 的 Width 属性设置为 Auto，将 HorizontalAlignment 属性设置为 Stretch，将 VerticalAlignment 属性设置为 Top，并将 Margin 属性设置为 0。

> **注意** 将 Margin 属性设置为 0 与将其设置为 0, 0, 0, 0 相同。

DockPanel 控件应出现在窗体顶部，占据窗体的全部宽度。（它将覆盖“名”、“姓”、“钟楼”和“队长”用户界面元素。）

DockPanel 控件是一种面板控件，您可以使用它来控制放置在其上的其他控件的排列，例如您在第 22 章中遇到的 Grid 和 StackPanel 控件。您可以将菜单直接添加到窗体，但最好将其放置在 DockPanel 上，因为这样您可以更轻松地操作菜单及其在窗体上的位置。例如，如果您想将菜单放置在底部或一侧，可以通过在设计时或运行时执行代码来移动面板，从而轻松地将整个菜单重新定位到窗体上的其他位置。

- 5. 从工具箱中，将“所有 WPF 控件”部分的 Menu 控件拖动到 DockPanel 控件上。在“属性”窗口中，将 DockPanel.Dock 属性设置为 Top，将 Width 属性设置为 Auto，将 HorizontalAlignment 属性设置为 Stretch，并将 VerticalAlignment 属性设置为 Top。

Menu 控件显示为 DockPanel 顶部的一条灰色条。如果您在 XAML 窗格中检查 DockPanel 和 Menu 控件的代码，它们应如下所示：

```
<DockPanel Height="100" HorizontalAlignment="Stretch" Margin="0"
Name="dockPanel1" VerticalAlignment="Top" Width="Auto">
<Menu Height="23" Name="menu1" Width="Auto" DockPanel.Dock="Top"
VerticalAlignment="Top">
</DockPanel>
```

HorizontalAlignment 属性不出现在 XAML 代码中，因为值“Stretch”是此属性的默认值。

> **注意** 在本章中，XAML 窗格中的行显示为分行和缩进，以便适合打印页面。

- 6. 单击窗体上的 Menu 控件。在“属性”窗口中，找到 Items 属性。该属性的值显示为 (Collection)。Menu 控件包含一组 MenuItem 元素。当前，菜单没有菜单项，因此该集合为空。单击值旁边的省略号按钮 (...)。

将出现“集合编辑器：项目”对话框，如下图所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_510_0.png)

- 7. 在“集合编辑器：项目”对话框中，单击 Add。将创建一个新的 MenuItem 元素并显示在对话框中。在“属性”窗格中，将 Header 属性设置为 _File（包括前导下划线）。

MenuItem 元素的 Header 属性指定菜单项显示的文本。字母前面的下划线 (_) 在用户按下 Alt 键和下划线后面的字母时，可快速访问该菜单项（在此示例中，Alt+F 对应“File”）。这是另一种常见约定。在运行时，当用户按下 Alt 键时，File 开头的 F 会出现下划线。不要在任何菜单上多次使用同一访问键，因为这会让用户（可能还有应用程序）感到困惑。

- 8. 再次单击 Add。在“属性”窗格中，将第二个 MenuItem 元素的 Header 属性设置为 _Help，然后单击 OK 关闭对话框。

- 9. 在 XAML 窗格中，检查 Menu 控件的定义。它应如下所示（新项目以粗体显示）：

```
<Menu Height="22" Name="menu1" Width="Auto" DockPanel.Dock="Top"
VerticalAlignment="Top" HorizontalAlignment="Stretch" >
<MenuItem Header="File" />
<MenuItem Header="Help" />
</Menu>
```

