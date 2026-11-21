

| Event | Description |
| :--- | :--- |
| BackColorChanged | 当 BackColor 属性的值发生更改时发生 |
| Click | 当控件被单击时发生 |
| ControlAdded | 当新控件被添加时发生 |
| ControlRemoved | 当控件被移除时发生 |
| CursorChanged | 当 Cursor 属性值发生更改时发生 |
| DragDrop | 当拖放操作完成时发生 |
| DragEnter | 当对象被拖入控件边界时发生 |
| DragLeave | 当对象已被拖入并移出控件边界时发生 |
| DragOver | 当对象已被拖过控件边界时发生 |
| EnabledChanged | 当 Enabled 属性值发生更改时发生 |
| Enter | 当控件被进入时发生 |
| FontChanged | 当 Font 属性值发生更改时发生 |
| ForeColorChanged | 当 ForeColor 属性值发生更改时发生 |
| GotFocus | 当控件获得焦点时发生 |
| HelpRequested | 当用户请求控件帮助时发生 |
| KeyDown | 当控件有焦点且按下键时发生 |
| KeyPress | 当控件有焦点且按下键时发生 |
| KeyUp | 当控件有焦点且释放键时发生 |
| Leave | 当控件被离开时发生 |
| LocationChanged | 当 Location 属性值发生更改时发生 |
| LostFocus | 当控件失去焦点时发生 |
| MouseDown | 当鼠标指针悬停在控件上且按下鼠标按钮时发生 |
| MouseEnter | 当鼠标指针进入控件时发生 |
| MouseHover | 当鼠标指针悬停在控件上时发生 |
| MouseLeave | 当鼠标指针离开控件时发生 |
| MouseMove | 当鼠标指针在控件上移动时发生 |
| MouseUp | 当鼠标指针悬停在控件上且释放鼠标按钮时发生 |
| MouseWheel | 当控件有焦点且鼠标滚轮移动时发生 |
| Move | 当控件被移动时发生 |
| Resize | 当控件被调整大小时发生 |
| TextChanged | 当 Text 属性值发生更改时发生 |
| VisibleChanged | 当 Visible 属性值发生更改时发生 |

假设你想创建一个项目，当鼠标悬停在 Button 上时执行一组操作，而当鼠标单击时执行另一组操作。图 12-15 显示了在 IDE 中已启动的项目。已采取以下操作：

- 将一个 Button 拖放到窗体上，并将其 Text 设置为“Click me”。
- 向窗体添加了一个 Label，将其 Text 设置为“Hello”，并增大了其 Font。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_571_0.png)

图 12-15 IDE 中 OneButtonTwoEvents 项目的起始界面

当你在 IDE 的窗体上双击 Button 时，会生成一个 Click() 方法的框架，你可以在其中键入命令以更改 Label 的文本和颜色，如下所示：

```
private void button1_Click(object sender, EventArgs e)
{
    label1.Text = "Button was clicked";
    label1.BackColor = Color.CornflowerBlue;
}
```

> 注意 Color.CornflowerBlue 是 C# 预定义的 Color 属性之一。完整列表出现在第 11 章的表 11-5 中。

在设计窗体上选中 Button 后，可以单击屏幕右侧属性窗口中的事件图标。事件图标看起来像一个闪电形状。图 12-16 显示属性窗口显示事件而非属性，并且 Click 事件有关联的方法。

图 12-16 显示事件的属性窗口

如果在属性窗口中滚动浏览列出的事件，可以看到各种各样的事件选项。如果向下滚动到 MouseEnter 并双击，可以看到事件处理程序的代码，如下所示：

```
private void button1_MouseEnter(object sender, EventArgs e)
{
}
```

> 注意 在属性窗口查看事件时，可以通过单击属性图标返回属性列表。该图标位于事件图标的左侧。

你可以在此方法中键入任何想要的语句。例如：

```
private void button1_MouseEnter(object sender, EventArgs e)
{
    label1.Text = "Go ahead";
    button1.BackColor = Color.Red;
}
```

使用这两个新方法运行程序时，可能发生两种不同的事件：

- 当用鼠标进入按钮时（即将鼠标移过按钮），Label 的 Text 更改为 "Go ahead" 且按钮变为红色，如图 12-17 左侧所示。
- 单击按钮后，Label 的 Text 再次更改且 Label 变为蓝色，如图 12-17 右侧所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_573_0.png)

如果检查 Windows 窗体设计器生成的代码，将发现以下两条语句：

```
this.button1.Click += new System.EventHandler(this.button1_Click);
this.button1.MouseEnter += new System.EventHandler
(this.button1_MouseEnter);
```

这些 EventHandler 语句与图 12-14 中 Student 类的语句类似。Click 和 MouseEnter 委托已设置为适当地处理此应用程序的事件。你可以通过从属性列表中选择事件并编写所需的操作语句，使用 IDE 创建这些事件。IDE 会自动正确输入所需的语句，从而为你节省时间。然而，通过了解如何手动创建包含事件的 GUI 程序，你可以更深入地理解事件处理的工作原理。这些知识可帮助你排查问题，并在必要时创建自己的新事件和处理程序。

## 两真一假：处理控件组件事件

1. 在 IDE 中双击控件时生成的默认方法称为过程。
2. 窗体可以包含任意数量的控件，这些控件可能有关联的事件，而单个控件可能能够引发任意数量的事件。
3. 你可以在自动生成的事件方法中键入任何想要的语句。

*谎言是陈述 #1。在 IDE 中双击控件时生成的默认方法称为事件处理程序。*

## 处理鼠标事件

鼠标事件包括用户使用鼠标执行的所有操作，包括单击、指向和拖动。可以通过 MouseEventArgs 类的对象为任何控件处理鼠标事件。用于创建鼠标事件处理程序的委托是 MouseEventHandler。每个鼠标事件处理方法必须有两个参数：一个表示发送方的对象和一个表示事件的对象。根据事件不同，第二个参数的类型是 EventArgs 或 MouseEventArgs。表 12-2 描述了几种常见的鼠标事件，表 12-3 列出了 MouseEventArgs 类的一些属性。

> 注意 MouseEventArgs 类派生自 EventArgs。

| Mouse Event | Description | Event Argument Type |
| :--- | :--- | :--- |
| MouseClick | 当用户在控件边界内单击鼠标时发生 | MouseEventArgs |
| MouseDoubleClick | 当用户在控件边界内双击鼠标时发生 | MouseEventArgs |
| MouseEnter | 当鼠标光标进入控件边界时发生 | EventArgs |
| MouseLeave | 当鼠标光标离开控件边界时发生 | EventArgs |
| MouseDown | 当鼠标在控件边界内且按下鼠标按钮时发生 | MouseEventArgs |
| MouseHover | 当鼠标光标在控件边界内时发生 | MouseEventArgs |
| MouseMove | 当鼠标在控件边界内移动时发生 | MouseEventArgs |
| MouseUp | 当鼠标在控件边界内且释放鼠标按钮时发生 | MouseEventArgs |

表 12-2 常见鼠标事件

> 注意 如果用户按下鼠标但在释放鼠标按钮之前将焦点切换到另一个控件或应用程序，则可能发生 MouseDown 事件而没有相应的 MouseUp 事件。

