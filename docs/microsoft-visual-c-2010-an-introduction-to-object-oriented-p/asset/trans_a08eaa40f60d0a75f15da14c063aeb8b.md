

你已经使用 IDE 创建了一些事件处理方法。这些方法是在你在 IDE 中双击控件时生成的默认事件。例如，你为 Button 创建了 Click() 方法，为 LinkLabel 创建了 LinkClicked() 方法。一个 Form 可以包含任意数量的可能带有关联事件的控件。此外，单个控件可能能够引发任意数量的事件。例如，除了创建 Button 的默认 Click 事件外，你可能希望在用户鼠标悬停在按钮上时定义各种操作。表 13-1 仅列出了控件可用的众多事件中的一部分；任何控件都可能引发其中的许多事件。

假设你想创建一个项目，当鼠标悬停在按钮上时执行的一组操作与鼠标单击时不同。图 13-15 显示了在 IDE 中已启动的一个项目。已执行以下操作：

- 将 Form 的大小调整为 225, 150。
- 将一个 Button 拖放到 Form 上，并将其 Text 设置为“单击我”。
- 向 Form 添加了一个 Label1，将其 Text 设置为“你好”，并增大了其 Font。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_646_0.png)

### 图 13-15 IDE 中 OneButtonTwoEvents 项目的启动

当你在 IDE 中双击 Form 上的 Button 时，会生成一个 Click() 方法的框架，你可以在其中键入命令以更改 Label 的文本和颜色，如下所示：

```
private void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Button was clicked";
    label1.BackColor = Color.CornflowerBlue;
}
```

Color.CornflowerBlue 是 C# 预定义的 Color 属性之一。完整列表在第 12 章的表 12-5 中。

在设计表单上选中 Button 后，可以单击屏幕右侧属性窗口中的事件图标。事件图标看起来像一个闪电符号。图 13-16 显示属性窗口显示事件而不是属性，并且 Click 事件有关联的方法。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_647_0.png)

### 图 13-16 显示事件的属性窗口

如果在属性窗口中滚动浏览列出的事件，可以看到多种多样的事件选项。如果向下滚动到 MouseEnter 并双击，可以在 Form1.cs 文件中查看事件处理程序的代码，如下所示：

在属性窗口中查看事件时，可以通过单击属性图标返回属性列表。该图标位于事件图标的左侧。

```
private void button1_MouseEnter(object sender, EventArgs e)
{
}
```

你可以在此方法中键入任何想要的语句。例如：

```
private void button1_MouseEnter(object sender, EventArgs e)
{
    label1.Text = "Go ahead";
    button1.BackColor = Color.Red;
}
```

运行带有这两个新方法的程序时，可能会发生两种不同的事件：

- 当用鼠标进入按钮时（即将鼠标移过按钮），Label 的 Text 将更改为“请继续”，按钮变为红色，如图 13-17 左侧所示。
- 单击按钮后，Label 的 Text 会再次更改，Label 变为蓝色，如图 13-17 右侧所示。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_648_0.png)

### 图 13-17 鼠标进入按钮和单击按钮后的 OneButtonTwoEvents 程序

如果检查 Windows 窗体设计器生成的代码，将发现以下两条语句：

```
this.button1.Click += new System.EventHandler
    (this.button1_Click);
this.button1.MouseEnter += new System.EventHandler
    (this.button1_MouseEnter);
```

这些 EventHandler 语句与图 13-14 中 Student 类的语句类似。Click 和 MouseEnter 委托已设置为适当地处理此应用程序的事件。你可以

观看视频“处理控件组件事件”。

你也可以通过从属性列表中选择事件并编写所需的操作语句，使用 IDE 来创建这些事件。IDE 会自动正确输入所需的语句，从而为你节省时间。但是，通过了解如何手动创建包含事件的 GUI 程序，你可以更深入地了解事件处理的工作原理。这些知识可以帮助你排查问题，并在必要时创建自己的新事件和处理程序。

## 处理控件组件事件

- 1. 在 IDE 中双击控件时生成的默认方法称为过程。
- 2. 一个 Form 可以包含任意数量的可能带有关联事件的控件，并且单个控件可能能够引发任意数量的事件。
- 3. 你可以在自动生成的事件方法中键入任何想要的语句。

错误的陈述是 #1。在 IDE 中双击控件时生成的默认方法称为事件处理程序。

## 处理鼠标和键盘事件

用户可以通过多种方式与 GUI 应用程序交互。最常见的策略无疑是使用鼠标或在键盘上输入。鼠标和键盘事件相似之处在于，每个鼠标或键盘事件处理方法都必须有两个参数：一个表示发送方的对象和一个保存事件信息的对象。

## 处理鼠标事件

鼠标事件包括用户使用鼠标执行的所有操作，包括单击、指向和拖动。可以通过 MouseEventArgs 类的对象为任何控件处理鼠标事件。用于创建鼠标事件处理程序的委托是 MouseEventHandler。根据事件不同，事件处理方法中第二个参数的类型是 EventArgs 或 MouseEventArgs。表 13-2 描述了几种常见的鼠标事件，表 13-3 列出了 MouseEventArgs 类的一些属性。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_650_0.png)

> MouseEventArgs 类继承自 EventArgs。

| 鼠标事件 | 描述 | 事件参数类型 |
|---|---|---|
| MouseClick | 当用户在控件边界内单击鼠标时发生 | MouseEventArgs |
| MouseDoubleClick | 当用户在控件边界内双击鼠标时发生 | MouseEventArgs |
| MouseEnter | 当鼠标光标进入控件边界时发生 | EventArgs |
| MouseLeave | 当鼠标光标离开控件边界时发生 | EventArgs |
| MouseDown | 当鼠标在控件边界内时按下鼠标按钮时发生 | MouseEventArgs |
| MouseHover | 当鼠标光标在控件边界内时发生 | MouseEventArgs |
| MouseMove | 当鼠标在控件边界内移动时发生 | MouseEventArgs |
| MouseUp | 当鼠标在控件边界内时释放鼠标按钮时发生 | MouseEventArgs |

表 13-2 常见鼠标事件

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_650_1.png)

> 如果用户按下鼠标但在释放鼠标按钮之前将焦点切换到另一个控件或应用程序，则可能会发生 MouseDown 事件而没有相应的 MouseUp 事件。

| MouseEventArgs 属性 | 描述 |
|---|---|
| Button | 指定触发事件的鼠标按钮；值可以是 Left、Right、Middle 或 none |
| Clicks | 指定鼠标单击的次数 |
| X | 发生事件的控件上事件发生处的 x 坐标 |
| Y | 发生事件的控件上事件发生处的 y 坐标 |

表 13-3 MouseEventArgs 类的属性

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_650_2.png)

MouseClick 和 Click 是独立的事件。Click 事件采用 EventArgs 参数，而 MouseClick 采用 MouseEventArgs 参数。例如，如果你定义 Click 事件，则没有 MouseEventArgs 类的属性。

图 13-18 包含一个带有名为 clickLocationLabel 的单个 Label 的 Form，该 Label 随用户继续在其上单击鼠标而变化。该图显示了 Label 如何响应一系列用户单击而变化。最初，Label 为空（即默认的 Text 属性已被删除且未替换），但以下代码已添加到 Form.cs 文件中：

```
private void Form1_MouseClick(object sender, MouseEventArgs e)
{
    clickLocationLabel.Text += "\nClicked at " + e.X +
    ", " + e.Y;
}
```

每次在 Form 上单击鼠标时，Label 都会追加一行新内容，其中包含“单击于”以及单击在 Form 上发生处的 x 和 y 坐标位置。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_651_0.png)

### 图 13-18 响应单击的 Form

当程序员在 IDE 的事件列表中为 Form1 选择 MouseClick() 事件时，Designer.cs 文件中会生成以下代码。此代码实例化 MouseClick 委托。

```
this.MouseClick += new System.Windows.Forms.MouseEventHandler
(this.Form1_MouseClick);
```

## 处理键盘事件

键盘事件（也称为按键事件）在用户按下和释放键盘按键时发生。表 13-4 列出了一些常见的键盘事件。与鼠标事件的工作方式类似，

