

## 使用窗体布局

- 1. 设置 Anchor 属性可使控件在用户调整容器大小时，与容器边缘保持固定距离。
- 2. 设置 Dock 属性可将控件附加到容器边缘，以便在调整容器大小时控件大小不变。
- 3. 窗体具有 Padding 属性，用于指定停靠控件与窗体边缘之间的距离。

错误的陈述是 #2。设置 Dock 属性可将控件附加到容器边缘，以便在调整容器大小时控件随之拉伸。

## 向窗体添加 MenuStrip

在 Windows 环境中使用的许多程序都包含一个**菜单条**，它是出现在窗体或窗口标题栏下方的常规选项的水平列表。单击菜单条中的某项时，可能会启动一个操作。更常见的是，你会看到一个包含更具体选项的列表框。这些选项中的每一个都可能启动一个操作或导向另一个菜单。例如，Visual Studio IDE 包含一个以 File、Edit 和 View 选项开头的水平主菜单条。你使用过具有类似菜单的字处理、电子表格和游戏程序。

你可以将 **MenuStrip 控件**对象添加到创建的任何窗体中。使用 Visual Studio IDE，可以通过从工具箱将 MenuStrip 拖动到窗体上，将其添加到窗体中。这会在窗体顶部（标题栏正下方）创建一个水平菜单栏。该条横跨窗体宽度，并包含一个“Type here”文本框。单击文本框时，可以输入菜单项。新文本框会出现在第一个文本框的下方和右侧，如图 12-31 所示。每次添加菜单项时，都会创建新框，以便你查看下一个选项的位置。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_600_0.png)

如果在工具箱中看不到 MenuStrip，请单击“菜单和工具栏”组将其显示出来。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_600_1.png)

你可以单击设计屏幕底部的 MenuStrip 图标来查看和更改 MenuStrip 的属性。例如，你可能想要更改 MenuStrip 的 Font 或 BackColor。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_601_0.png)

### 图 12-31 带有 MenuStrip 的窗体

图 12-32 的左侧显示了一个 MenuStrip，程序员在其中输入了 Font，并在其下方输入了 Large 和 Small。Font 右侧和 Small 下方有新框可用。图的右侧显示，程序员继续输入了 Color 及其下方的三个选项。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_601_1.png)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_601_2.png)

### 图 12-32 程序员输入内容时包含 MenuStrip 的窗体

- 如果可能，主菜单选择应为单个单词。这样，用户就不会错误地认为单个菜单项代表多个项。

- 如果在每个主菜单项前的唯一字母前加上 & 符号，则用户可以按 Alt 和该字母来激活菜单选择，而不仅仅是用鼠标单击。例如，如果有两个选项 Green 和 Gray，你可能希望输入 &Green 和 &Gray，以便用户可以输入 Alt+G 选择 Green，输入 Alt+R 选择 Gray。

当你双击 MenuStrip 中的条目时，会生成一个 Click() 方法。例如，如果你在菜单中单击 Font 下的 Large，则生成的方法是 largeToolStripMenuItem_Click()，如下所示：

```
private void largeToolStripMenuItem_Click(object sender, EventArgs e)
{
}
```

与你学过的所有其他控件一样，你可以在方法中编写任何想要的代码语句。例如，假设已将名为 helloLabel 的 Label 拖动到窗体上。如果选择 Large 菜单选项应导致标签使用更大的字体，你可以按如下方式编写方法：

```
private void largeToolStripMenuItem_Click(object sender, EventArgs e)
{
    helloLabel.Font = new Font("Courier New", 34);
}
```

添加此方法后，窗体的运行情况如图 12-33 所示。如果标签以小字体显示，且用户单击 Large 菜单选项，则字体会更改。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_602_0.png)

### 图 12-33 执行 MenuStripDemo 程序

你可以在本章末尾的练习中处理此程序中的其他菜单项。

用户期望菜单选项按常规顺序出现。例如，用户期望主菜单最左侧的选项是 File，并期望 Exit 选项出现在 File 下方。同样，如果应用程序包含 Help 选项，用户期望在主菜单右侧找到它。设计自己的主菜单时，应遵循这些惯例。

> 观看视频“使用 MenuStrip”。

## 向窗体添加 MenuStrip

- 1. 单击菜单条中的某项时，最常见的结果是启动一个操作。
- 2. 使用 Visual Studio IDE 将 MenuStrip 控件对象拖动到窗体上时，MenuStrip 会水平添加到窗体顶部，位于标题栏正下方。
- 3. MenuStrip 的默认事件是 Click()。

错误的陈述是 #1。单击菜单条中的某项时，你可能会启动一个操作。更常见的是，你会看到一个包含更具体选项的列表框。

## 使用其他控件

如果你检查 Visual Studio IDE 或搜索 Visual Studio 文档，将会发现许多本章未介绍的其他控件。如果你在主菜单上单击 Project，然后单击 Add New Item，可以向项目中添加额外的窗体、文件、控件和其他元素。未来将开发新的控件和容器，你甚至可能设计自己的新控件。尽管如此，所有控件都将包含属性和方法，而你扎实的 C# 基础将使你能够有效地使用新控件。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_603_0.png)

下一步中的屏幕图像代表典型的 Visual Studio 环境。根据安装时选择的选项，你的屏幕可能看起来不同。

## 亲自动手

### 向窗体添加标签并更改其属性

在接下来的步骤中，你将开始创建 Bailey's Bed and Breakfast 应用程序。主窗体允许用户选择两个套房之一，并发现每个选择相关的设施和价格。你将先在窗体上放置两个标签，并设置其中的几个属性。

### 创建带有标签的窗体：

- 1. 打开 Microsoft Visual Studio。选择 New Project 和 Windows Forms Application。在 New Project 窗口底部附近，单击 Name 文本框，并将默认名称替换为 BedAndBreakfast。确保 Location 字段包含你想要存储项目的文件夹。请参见图 12-34。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_604_0.png)

图 12-34 BedAndBreakfast 应用程序的 New Project 窗口

- 2. 单击 OK。设计屏幕打开。屏幕中央的空白窗体有一个空标题栏。单击窗体。屏幕右下角包含一个列出窗体属性的 Properties 窗口。（如果看不到 Properties 窗口，可以在主菜单上单击 View，然后单击 Properties Window。另一种选择是键入 Ctrl+W，然后键入 P。）在 Properties 列表中，单击 Name 属性，并将窗体的 Name 更改为 BaileysForm。单击 Text 属性，并将其更改为 Bailey's Bed and Breakfast。

如果看不到 Toolbox，请单击屏幕左侧的 Toolbox 选项卡，并通过单击图钉将其固定到屏幕上。或者，可以从主菜单选择 View，然后单击 Toolbox。

- 3. 从屏幕左侧的工具箱中，将 Label1 拖动到窗体上。将 Label1 的 Name 更改为 welcomeLabel，并将 Text 属性更改为 Welcome to Bailey's。拖动并调整标签大小，使其靠近图 12-35 中 Label1 的位置。（如果你更愿意在 Properties 列表中手动设置标签的 Location 属性，则 Location 应为 60, 30。）

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_605_0.png)

图 12-35 BedAndBreakfast 项目中放置在窗体上的 Label1

- 4. 在 Properties 列表中找到 Font 属性。当前，它列出的默认字体为 Microsoft Sans Serif，8.25 pt。注意 Font 属性名称右侧的省略号（三个点）。（你可能需要在属性中单击才能看到按钮。）单击省略号以显示 Font 对话框。进行选择以将字体更改为 Microsoft Sans Serif，18 磅，粗体。单击 OK。当你放大 Label1 的 Font 时，它离窗体右边缘太近。拖动 Label1 以将其 Location 属性更改为大约 20, 30，或在 Properties 窗口中键入新的 Location 值。

- 5. 将第二个 Label1 拖动到窗体上第一个标签的下方，然后将其 Name 属性设置为 rateLabel，Text 属性设置为 Check our rates。将其 Location 更改为大约 80, 80，Font 更改为 Microsoft Sans Serif，12 磅，常规。

