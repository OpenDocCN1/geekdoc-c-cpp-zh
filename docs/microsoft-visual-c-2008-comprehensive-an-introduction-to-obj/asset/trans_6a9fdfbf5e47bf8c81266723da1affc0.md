

图 11-34 显示了一个 MenuStrip，程序员在其中键入了 Font，其下方是 Large 和 Small。Font 右侧和 Small 下方有新的框可用。图 11-35 显示程序员继续输入了 Color 及其下方的三个选项。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_530_0.png)

图 11-34 包含少量条目的 MenuStrip 的窗体

> 注意
> 如果可能，您的菜单选择应为单个单词。这样，用户就不会误以为某个菜单项代表多个项目。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_530_1.png)

图 11-35 包含更多条目的 MenuStrip 的窗体

> 注意
> 如果在每个菜单项的唯一字母前加上与符号 (&)，则用户可以按 Alt 和该字母来选择菜单项，而不仅仅是用鼠标单击。

当您双击 MenuStrip 中的条目时，将生成一个 Click() 方法。例如，如果您单击图 11-36 所示菜单中的 Large，则生成的方法是 largeToolStripMenuItem_Click()，如下所示：

```
private void largeToolStripMenuItem_Click
    (object sender, EventArgs e)
{
}
```

与您学过的所有其他控件一样，您可以在方法中编写任何喜欢的代码语句。例如，假设一个名为 helloLabel 的 Label 已被拖放到窗体上。如果选择 Large 菜单选项应导致标签使用更大的字体，您可以按如下方式编写该方法：

```
private void largeToolStripMenuItem_Click
(object sender, EventArgs e)
{
    helloLabel.Font = new Font("Courier New", 34);
}
```

添加此方法后，窗体的运行情况如图 11-36 所示。如果 Label 以小字体显示，而用户单击 Large 菜单选项，则字体会发生变化。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_531_0.png)

图 11-36 执行 MenuStripDemo 程序

> 注意
> 您可以在本章末尾的练习中处理此程序中的其他菜单项。

> 提示
> 用户期望菜单选项按常规顺序出现。例如，用户期望主菜单最左侧的选项是 File，并期望 Exit 选项出现在 File 下方。同样，如果应用程序包含 Help 选项，用户期望在主菜单右侧找到它。设计自己的主菜单时，应遵循这些惯例。

## 两真一假：向窗体添加 MenuStrip

- 1. 单击菜单栏中的某个项时，最常见的结果是启动一个操作。
- 2. 使用 Visual Studio IDE 将 MenuStrip 控件对象拖放到窗体上时，MenuStrip 会水平添加到窗体顶部，位于标题栏下方。
- 3. MenuStrip 的默认事件是 Click()。

## 使用其他控件

如果您检查 Visual Studio IDE 或搜索 Visual Studio 文档，将发现许多本章未介绍的其他控件。如果单击主菜单上的 Project，然后单击 Add New Item，可以向项目添加额外的窗体、文件、控件和其他元素。未来将开发新的控件和容器，您甚至可以设计自己的新控件。尽管如此，所有控件都将包含属性和方法，而您扎实的 C# 基础将使您能够有效地使用新控件。

## 亲自动手

## 向窗体添加标签并更改其属性

在接下来的步骤中，您将开始为 Bailey's Bed and Breakfast 创建一个应用程序。主窗体允许用户选择两个套房中的一个，并发现每个选择相关的便利设施和价格。您将首先在窗体上放置两个 Label，并设置它们的几个属性。

创建带有 Label 的窗体：

- 1. 打开 Microsoft Visual Studio。您可能可以使用桌面快捷方式，也可以单击“开始”按钮，指向“所有程序”，然后单击您已安装的 C# 版本（例如，Microsoft Visual C# Express Edition）。
- 2. 单击菜单栏上的 File，然后单击 New Project。将出现 New Project 窗口。在窗口的 Templates 下，单击 Windows Forms Application。在 New Project 窗口底部附近，单击 Name 文本框并将默认名称替换为 BedAndBreakfast。请参见图 11-37。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_532_0.png)

图 11-37 BedAndBreakfast 应用程序的 New Project 窗口

> 注意
> 接下来步骤中的屏幕图像反映了典型的 Visual Studio 环境。根据您在 Visual Studio 中选择的选项，您的屏幕可能会有所不同。

- 3. 单击 OK。设计屏幕将出现。屏幕中央的空白窗体有一个空标题栏。单击窗体。屏幕右下角包含一个 Properties 窗口，列出了窗体的属性。（如果看不到 Properties 窗口，可以单击主菜单上的 View，然后单击 Properties Window。另一种方法是按 Ctrl+W，然后按 P。）

- 4. 在 Properties 列表中，单击 Name 属性并将窗体的 Name 更改为 BaileysForm。单击 Text 属性并将其更改为 Bailey's Bed and Breakfast。按 Enter；屏幕中央窗体的标题将更改为 Bailey's Bed and Breakfast。（请参见图 11-38。）

![](img/eb7f478c8faf5839c481ed4df6f56c8b_533_0.png)

图 11-38 修改了 Text 属性的窗体

- 5. 在设计屏幕左侧，Toolbox 包含可添加到窗体的组件列表，包括 Buttons、CheckBoxes、Labels 和许多其他组件。单击 Label 并将一个 Label 拖放到窗体上。释放鼠标按钮后，Label 将出现在窗体上并包含默认文本 "label1"。在屏幕右侧的 Properties 下，确保列表框显示您正在查看 label1 的属性。如果不是，请单击设计屏幕窗体上的 label1。

> 注意 如果看不到 Toolbox，请单击屏幕左侧的 Toolbox 选项卡，并通过单击图钉将其固定到屏幕上。或者，可以从主菜单选择 View，然后单击 Toolbox。

- 6. 将 label1 的 Name 更改为 welcomeLabel，并将 Text 属性更改为 Welcome to Bailey's，然后按 Enter；窗体上 Label 的文本将更改。拖动并调整 Label 的大小，使其位置接近图 11-39 中 Label 的位置。（如果您更愿意在 Properties 列表中手动设置 Label 的 Location 属性，则 Location 应为 60, 30。）

![](img/eb7f478c8faf5839c481ed4df6f56c8b_534_0.png)

图 11-39 BedAndBreakfast 项目中放置在窗体上的 Label

- 7. 确保 Properties 列表仍显示 welcomeLabel 的属性；如果不是，请单击设计屏幕上的 Label。在 Properties 列表中找到 Font 属性。当前，它列出的默认字体为：Microsoft Sans Serif，8.25 pt。注意 Font 属性名称右侧的省略号（三个点）。（您可能需要在属性中单击才能看到按钮。）单击省略号以显示 Font 对话框。进行选择以将字体更改为 Microsoft Sans Serif，18 磅，斜体。单击 OK。当您放大 Label 的 Font 时，它离窗体右边缘太近。拖动它以将其 Location 属性更改为大约 30, 25，或在 Properties 窗口中键入新的 Location 值。

- 8. 将第二个 Label 拖放到窗体上第一个 Label 的下方，然后将其 Name 属性设置为 rateLabel，Text 属性设置为 Check our rates。将其 Location 更改为大约 80, 80，Font 更改为 Microsoft Sans Serif，12 磅，常规。

- 9. 使用以下任一方法保存项目：单击菜单栏上的 File，然后单击 Save All；单击 Save All 按钮（类似一叠软盘）；或按 Ctrl+Shift+S。项目名称（BedAndBreakfast）应已出现在对话框中。您可以浏览要保存项目的位置。例如，可以选择 Student Disk 上的 Chapter.11 文件夹。

- 10. 单击菜单栏上的 Debug，然后单击 Start Without Debugging，或按 Ctrl+F5。窗体将出现，如图 11-40 所示。

