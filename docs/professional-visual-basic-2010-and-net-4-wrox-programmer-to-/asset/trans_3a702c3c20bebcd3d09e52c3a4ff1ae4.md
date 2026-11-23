

## 摘要

本章介绍了提供给 Visual Basic 世界的一项更出色的功能。Visual Studio 2010 和 .NET 4 是构建高级服务的绝佳组合，可将你的应用程序提升到分布式级别。

虽然并非详尽无遗，但本章大致概述了 WCF 框架的基础知识。当你开始更深入地研究该技术时，你会发现其强大且可扩展的功能。

## 第三部分

### 智能客户端应用程序

- 第 14 章：Windows Forms
- 第 15 章：高级 Windows Forms
- 第 16 章：结合 WPF 和 Windows Forms 的用户控件
- 第 17 章：WPF 桌面应用程序
- 第 18 章：Expression Blend 3
- 第 19 章：Silverlight

## Windows Forms

### 本章你将学到的内容

- 如何构建 Windows Forms 应用程序
- 如何控制窗体的启动和组织
- Windows Forms 中可用的重要控件以及如何利用其功能
- 特殊控件和组件系列的用法，例如扩展提供程序、常用对话框和 ToolStrip
- 各种编程场景的编程技巧

Windows Forms 是 .NET Framework 的一部分，用于为本地应用程序创建用户界面，通常称为 Win32 客户端。从 Visual Basic 2005 或 Visual Basic 2008 迁移到 Visual Basic 2010 时，Windows Forms 不会发生变化。因此，Visual Studio 2010 中 Windows Forms 使用的版本号仍为 2.0。

由于 Windows Presentation Foundation (WPF) 的出现，Windows Forms 的变化速度正在放缓。今后，你可以期望 WPF 继续创新，但 Windows Forms 不会有太多创新。然而，这并不意味着你应该放弃 Windows Forms 或不愿在其中编写程序。与 WPF 相比，Windows Forms 仍有许多优势。

这些优势包括更完整的控件集以及成熟、易于使用的设计器。与 WPF 相比，Windows Forms 的开发速度通常更快。当然，WPF 也有其自身的优势。这些优势在第 17 章中讨论，该章介绍了 WPF。

第 14 章对 Windows Forms 的某些方面进行了更高级的探讨。在掌握本章中关键功能的基本知识后，你将准备好进入该章中的更高级概念。

### System.Windows.Forms 命名空间

你已经了解了如何在 .NET Framework 中使用命名空间来组织相关类。Windows Forms 类使用的主要命名空间是 System.Windows.Forms。该命名空间中的类包含在 System.Windows.Forms.dll 程序集中。

如果在 VS.NET 中选择 Windows Forms 应用程序项目或 Windows Forms 控件库项目，默认会添加对 System.Windows.Forms.dll 的引用。在某些其他情况下，例如创建将与控件一起使用的库，你需要手动添加该引用。（有关在 Windows Forms 中创建控件的更多信息，请参见第 15 章。）

### 使用窗体

在 Windows Forms 中，通过使用窗体在桌面上创建窗口。因此，窗体是应用程序界面的外部容器。

窗体只是 Windows Forms 中的一种特殊类。基于继承，类会成为窗体。它必须在其继承树中包含 System.Windows.Forms 类，这会导致窗体具有窗体所需的行为和对象接口。

创建窗体的首选技术是使用 New 关键字创建实例，就像处理任何其他类一样。典型代码如下所示：

```
Dim f As New Form1
f.Show()
```

### 设置启动窗体

如果在 Visual Studio 中创建新的 Windows Forms 应用程序，默认情况下它将包含名为 Form1 的窗体类。项目属性将设置为使用该窗体作为应用程序的启动窗体——也就是说，它将是应用程序启动时显示的初始窗体。

要更改启动窗体，请打开项目的“属性”对话框。使用“项目属性”菜单执行此操作。你也可以通过在“解决方案资源管理器”中右键单击项目名称，并从上下文菜单中选择“属性”来调用该窗口。图 14-1 显示了 Windows Forms 应用程序的“属性”对话框。

![](img/855329d412afe94041d9d66af91073f1_585_0.png)

图 14-1

如果“属性”菜单项未出现在“项目”菜单下，请打开“解决方案资源管理器”（Ctrl+Alt+L），突出显示项目名称（它将以粗体字体显示），然后再试一次。

“启动”下拉列表将包含应用程序中可用的窗体。在此下拉列表中选择窗体将导致该窗体成为应用程序启动时显示的第一个窗体。

你也可以使用此对话框指定其他启动任务，例如显示启动画面。要控制这些其他选项，必须选中标记为“启用应用程序框架”的复选框。

### 通过 Sub Main 显示窗体

如果你不希望使用默认方式加载 Windows Forms 应用程序，可以在代码中显式控制启动过程。例如，你可能需要在加载第一个窗体之前运行身份验证逻辑。

要控制启动过程，首先在代码模块中创建一个名为 `Sub Main` 的空子例程。如果你的项目尚未包含代码模块，可能需要创建一个。代码模块在第 2 章中讨论。

在项目属性对话框中取消选中标记为“启用应用程序框架”的复选框。启动窗口的下拉列表将把其标签更改为“启动对象”，并将包含一个新条目：Sub Main。

最后，为 `Sub Main` 创建逻辑。典型逻辑如下所示：

```
Sub Main()
    ' Do start up work here
    Dim f As New Form1
    f.ShowDialog()
End Sub
```

请注意，在创建 `Sub Main` 逻辑时，你不使用先前的技术通过 `Show` 方法显示窗体。对窗体的对象引用会立即超出作用域。窗体会短暂出现，然后应用程序将终止。相反，在 `Sub Main` 中，你的逻辑应使用 Application 对象的 `Run` 方法来加载启动窗体。

### 关于 Application 类的更多信息

`Application` 类包含许多有助于管理 Windows Forms 应用程序的共享方法和属性。除了前面显示的 `Run` 方法外，`Application` 类还有一个用于结束应用程序的 `Exit` 方法，以及一个用于导致应用程序关闭并立即重新启动的 `Restart` 方法。

`Application` 类还具有用于管理应用程序的有用事件。例如，当应用程序即将关闭时，`ApplicationExit` 事件会触发。

### 窗体的启动位置

通常，你希望窗体在首次出现时位于屏幕中央。当你设置 `StartPosition` 属性时，VB.NET 会自动为你完成此操作。表 14-1 显示了设置及其含义。

| STARTPOSITION 值 | 效果 |
|---|---|
| Manual | 显示窗体，位置由窗体的 `Location` 属性定义的值确定 |
| CenterScreen | 显示窗体，位于屏幕中央 |
| WindowsDefaultLocation | 显示窗体，位于窗口的默认位置 |
| WindowsDefaultBounds | 显示窗体，位于窗口的默认位置，并使用窗口的默认边界大小 |
| CenterParent | 显示窗体，位于其所有者窗体中央 |

### 窗体边框

Windows Forms 中的窗体有多种边框选项。`FormBorderStyle` 属性用于设置边框选项，选项会影响用户操作窗体的方式。`FormBorderStyle` 可用的选项包括以下内容：

- None — 无边框，用户无法调整窗体大小
- FixedSingle — 单个 3D 边框，用户无法调整窗体大小
- Fixed3D — 3D 边框，用户无法调整窗体大小
- FixedDialog — 对话框样式，用户无法调整窗体大小
- Sizeable — 与 FixedSingle 相同，但用户可以调整窗体大小
- FixedToolWindow — 单个边框，用户无法调整窗体大小
- SizeableToolWindow — 单个边框，用户可以调整窗体大小

这些选项各自对窗体标题栏中出现的按钮有不同的影响。有关详细信息，请查看 `FormBorderStyle` 属性的帮助主题。

### 始终置顶 — TopMost 属性

某些窗体需要始终保持可见，即使没有焦点，例如浮动工具栏和教程窗口。在 Windows Forms 中，窗体有一个名为 `TopMost` 的属性。将其设置为 `True`，即可使窗体即使没有焦点也能覆盖其他窗体。

请注意，`TopMost` 设置为 `True` 的窗体位于所有应用程序之上，而不仅仅是承载应用程序之上。如果你需要窗体仅位于应用程序中其他窗体之上，则此功能由拥有窗体提供。

### 拥有窗体

与 `TopMost` 属性类似，拥有窗体会浮动在应用程序之上，但不会干扰应用程序的使用。示例是查找和替换框。但是，拥有窗体并不位于所有窗体之上，仅位于其所有者窗体之上。

当窗体由另一个窗体拥有时，它会随所有者窗体一起最小化和关闭。拥有窗体永远不会显示在其所有者窗体后面，但不会阻止其所有者窗体获得焦点并被使用。但是，如果你想单击拥有窗体覆盖的区域，则必须先将拥有窗体移开。

一个窗体一次只能有一个“所有者”。如果已由 Form1 拥有的窗体被添加到 Form2 的拥有窗体集合中，则该窗体不再由 Form1 拥有。

有两种方法可以使窗体由另一个窗体拥有。可以在所有者窗体中进行设置，也可以在拥有窗体中进行设置。

### AddOwnedForm 方法

在所有者窗体中，可以使用 `AddOwnedForm` 方法使另一个窗体成为拥有窗体。以下代码使 Form2 的实例由 Form1 拥有。此代码将位于 Form1 的某个位置，通常放在显示 Form2 实例到屏幕上的行之前：

```
Dim frm As New Form2
Me.AddOwnedForm(frm)
```

### Owner 属性

也可以在拥有窗体中设置此关系。这是通过窗体的 `Owner` 属性完成的。以下是可在 Form2 内部工作的方法，用于使其由作为参数传递给函数的窗体拥有：

