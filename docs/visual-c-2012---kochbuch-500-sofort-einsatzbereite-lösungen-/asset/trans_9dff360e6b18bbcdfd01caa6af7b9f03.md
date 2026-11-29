

- 依次单击 HTML Help Workshop 左侧（垂直）工具栏上的倒数第二个按钮（“保存项目、内容和索引文件”）和最后一个按钮（“保存所有项目文件并编译”）。在日志窗口（右侧）中，您可以确认成功：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_815_0.png)

- 选择“查看已编译文件”（顶部工具栏上的倒数第二个按钮），这样您就可以在单个帮助窗口中查看第一个帮助页面，并通过您创建的链接在其他页面之间移动。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_815_1.png)

- 要创建目录，请打开“内容”页面，确认选项“创建新内容文件”，并将其另存为项目目录中的 Test.hhc。

- 单击“插入标题”按钮（左侧，从上往下数第二个）。

- 将条目标题设置为“Mein Garten”。在“路径或 URL”对话框中单击“编辑”按钮，上方设置项目文件 test.hhp，下方通过“浏览”按钮设置页面 allgemein.htm。

- 单击“插入页面”按钮（左侧，从上往下数第三个）。对话框“要在开头插入吗？”选择“否”。

- 以同样的方式为第一个子页面分配 HTML 文件。

- 对所有其他子页面重复相同的操作。始终在主窗口中使用“插入页面”按钮开始。此处不要使用“添加”按钮，否则会导致编译器错误！

退出 HTML Help Workshop 后，双击编译后的帮助文件 test.chm 打开帮助。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_816_0.png)

添加索引文件 (Index.hhk) 的操作与添加内容文件类似。这次，通过“插入关键字”按钮打开索引页面。

以类似的方式（通过“编辑”按钮）将各个关键字分配给相应的 htm 页面。

## R266 将帮助文件集成到 Visual C# 应用程序中

资深 Windows 程序员最初会寻找惯常的 HelpContextID 属性却一无所获，感到相当沮丧。Visual Studio 不再支持此前的常规做法。取而代之的是，您会发现两个新控件和一个 Help 对象，它们承担了所有先前的任务。

以前一示例中的帮助文件为例

- ▶ R265 编程帮助文件

我们将向您展示操作方法。

### 界面

首先根据下图设计界面。除了可见组件外，还在窗体中添加 HelpProvider 和 MainMenu 组件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_817_0.png)

随后创建包含以下条目的帮助菜单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_817_1.png)

### 源代码（帮助菜单）

> **注意:** 将前一示例中的帮助文件复制到应用程序的 \bin\Debug 目录中。

借助 Help 对象（您无法创建其实例），可以从应用程序中调用 HTML 帮助文件或单个 HTML 页面。主要用途应该是上述的“帮助”菜单项，几乎没有哪个应用程序会缺少它。

隐藏在“内容”、“索引”和“搜索”菜单项背后的例程，可以使用 ShowHelp 方法来实现：

显示选项卡页面：目录、索引、搜索：

```csharp
private void MenuItem3_Click(object sender, EventArgs e)
{
    Help.ShowHelp(this, "garten.chm", HelpNavigator.Index);
}
```

```csharp
private void MenuItem4_Click(object sender, EventArgs e)
{
    Help.ShowHelp(this, "garten.chm", HelpNavigator.Find);
}
```

显示带有预定义关键字的索引：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    Help.ShowHelp(this, "garten.chm", HelpNavigator.KeywordIndex, "Rosen");
}
```

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_818_0.png)

### 源代码（弹出帮助）

使用 ShowPopup 方法，可以无需先编写帮助文件，就为任意控件轻松实现简单的帮助提示。

### 示例：显示弹出帮助：

```csharp
Help.ShowPopup(this, "Geben Sie hier Ihren Wunschgehalt ein!", new Point(100, 20));
```

唉，我们的弹出窗口到底弹出在哪里？

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_818_1.png)

帮助显示在离实际操作区域很远的地方。因此需要进行改进。多亏了新的 PointToScreen 方法，繁琐的坐标转换可以快速实现。

### 示例：将显示位置转换为屏幕坐标

```csharp
private void button3_Click(object sender, EventArgs e)
{
    Help.ShowPopup(this, "Geben Sie hier Ihr Wunschgehalt ein!",
        textBox1.PointToScreen(new Point(100, 20)));
}
```

现在一切都按预期运行了：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_819_0.png)

### 源代码（HelpProvider）

您一定也曾想过，如何为单个控件分配特定的帮助主题。即使仔细研究属性列表，也找不到相关线索——完全没有帮助支持的迹象。解决办法是一个相当不起眼的控件，在运行时不可见：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_819_1.png)

使用 HelpProvider 控件，您可以为窗体启用或实现帮助支持。只需将相应组件从工具箱拖入 Windows 窗体。目前看起来没什么特别之处，但请看一下任意输入控件（例如 TextBox）的属性。在“杂项”关键字下，会突然出现一些新属性，其含义不言而喻：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_819_2.png)

但在建立关联之前，您应通过 HelpProvider 的 HelpNameSpace 属性（URL）将帮助文件与其连接。

要为窗体启用简单的帮助支持，只需将窗体属性 ShowHelp 设置为 HelpProvider（True）即可。

如果要为单个输入控件分配帮助主题，则操作稍微复杂一些。

选择相应的控件（textBox2），并分配下图中指定的属性：

| 属性 | 值 |
|---|---|
| AutoCompleteCustomSource | (集合) |
| AutoCompleteMode | None |
| AutoCompleteSource | None |
| HelpKeyword（helpProvider1） | 玫瑰 |
| HelpNavigator（helpProvider1） | KeywordIndex |
| HelpString（helpProvider1） | |
| ShowHelp（helpProvider1） | True |

或者，您也可以通过 HTML 文件名选择单个 HTML 页面：

| 属性 | 值 |
|---|---|
| HelpKeyword（helpProvider1） | rosen.htm |
| HelpNavigator（helpProvider1） | AssociateIndex |
| HelpString（helpProvider1） | |
| KeyPreview | False |

## R267 使用替代帮助 IDE

如果您觉得此前描述的帮助编程过于复杂和繁琐，那么在阅读完前面示例中所有详细说明后，我们有一个好消息要告诉您。要么您投入几百欧元购买商业帮助开发系统（例如 HelpStudio 或 RoboHELP），要么稍微降低要求，使用免费的 HelpMaker。

下载地址如下：

链接: http://www.sofpedia.com/get/Authoring-tools/Help-e-book-creators/HelpMaker.shtml

除了便捷的项目管理外，该工具还能帮您省去编写各个帮助页面（关键字等）的大量工作。如下图所示，程序中还集成了一个完整的文本编辑器，因此您不需要其他工具。

