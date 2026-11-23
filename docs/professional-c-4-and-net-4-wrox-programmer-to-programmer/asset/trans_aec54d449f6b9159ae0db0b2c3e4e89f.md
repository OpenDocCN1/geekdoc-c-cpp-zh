

如果你查看方法中的前三行代码，可以看到 Button 和 TextBox 控件已被实例化。注意控件被赋予的名称，textBox1 和 button1。默认情况下，设计器使用控件的名称并在名称后添加一个整数值。当你添加另一个按钮时，设计器会添加名称 button2，以此类推。通常，你会更改这些名称以适应你的应用程序。

下一行是 SuspendLayout 和 ResumeLayout 一对的一部分。SuspendLayout() 暂时挂起控件首次初始化时发生的布局事件。在方法末尾，会调用 ResumeLayout() 方法将事物恢复正常。此过程可用于优化窗体初始化，通过在设置过程中避免重绘屏幕。在带有许多控件的复杂窗体中，InitializeComponent() 方法可能会变得非常大。

要更改控件的属性值，可以按 F4，或从“视图”菜单中选择“属性”窗口。“属性”窗口使你能够修改控件或组件的大多数属性。当在“属性”窗口中进行更改时，InitializeComponent() 方法会被重写以反映新的属性值。例如，如果在“属性”窗口中将 Text 属性更改为 My Button，则 InitializeComponent() 将包含以下代码：

```
// button1
//
this.button1.Location = new System.Drawing.Point(77, 137);
this.button1.Name = "button1";
this.button1.Size = new System.Drawing.Size(75, 23);
this.button1.TabIndex = 0;
this.button1.Text = "My Button";
this.button1.UseVisualStyleBackColor = true;
```

> 如果你使用的编辑器不是 Visual Studio .NET，则希望在设计中包含一个 InitializeComponent() 类型的函数。将所有这些初始化代码放在一个位置有助于保持构造函数简洁，更不用说，如果你有多个构造函数，可以确保初始化代码从每个构造函数中调用。

## 类层次结构

理解层次结构的重要性在自定义控件的设计和构建过程中变得明显。如果你的自定义控件是当前控件的派生类——例如，带有一些附加属性和方法的文本框——则需要从文本框控件继承，然后重写并添加属性和方法以满足你的需求。但是，如果你创建的控件与 .NET Framework 包含的任何控件都不匹配，则需要从三个基控制类之一继承——如果需要自动缩放功能，则为 Control 或 ScrollableControl；如果控件需要作为其他控件的容器，则为 ContainerControl。

本章余下部分将探讨其中许多类——它们如何协同工作，以及如何用于构建外观专业的客户端应用程序。

## 控件类

System.Windows.Forms 命名空间有一个特定的类，它是几乎每个创建的控件和窗体的基类。这个类就是 System.Windows.Forms.Control 类。Control 类实现了创建用户所见显示的核心功能。Control 类派生自 System.ComponentModel.Component 类。Component 类为 Control 类提供了必要的基础结构，以便它可以被放置在设计器曲面上并被另一个对象包含。Control 类为从它派生的类提供了大量功能列表。列表太长，无法在此逐一列举，因此本节将介绍 Control 类提供的更重要的项目。本章稍后，当你查看基于 Control 类的特定控件时，将在一些示例代码中看到属性和方法。以下小节按功能对方法和属性进行分组，以便相关项目可以一起查看。

## 大小和位置

控件的大小和位置由 Height、Width、Top、Bottom、Left 和 Right 属性以及互补的 Size 和 Location 属性决定。区别在于，Height、Width、Top、Bottom、Left 和 Right 都以单个整数作为其值。Size 采用 Size 结构作为其值，Location 采用 Point 结构作为其值。Size 和 Point 结构是 X,Y 坐标的封装版本。Point 通常与位置相关，而 Size 是对象的高度和宽度。Size 和 Point 位于 System.Drawing 命名空间中。两者非常相似，因为它们都提供一个 X,Y 坐标对，但也具有用于轻松比较和转换的重载运算符。例如，你可以将两个 Size 结构相加。对于 Point 结构，Addition 运算符被重载，因此你可以将 Size 结构添加到 Point 并获得一个新的 Point 作为返回值。这相当于向位置添加距离并获得新位置。如果你需要动态创建窗体或控件，这非常有用。

Bounds 属性返回一个表示控件区域的 Rectangle 对象。该区域包括滚动条和标题栏。Rectangle 也是 System.Drawing 命名空间的一部分。ClientSize 属性是一个 Size 结构，表示控件的客户端区域，不包括滚动条和标题栏。

PointToClient 和 PointToScreen 方法是方便的转换方法，它们接受一个 Point 并返回一个 Point。PointToClient 接受表示屏幕坐标的 Point，并将其转换为基于当前客户端对象的坐标。这对于拖放操作很有用。PointToScreen 则正好相反——它接受客户端对象的坐标并将其转换为屏幕坐标。RectangleToScreen 和 RectangleToClient 方法使用 Rectangle 结构而不是 Point 来执行相同的功能。

Dock 属性确定控件将停靠到父控件的哪个边。DockStyle 枚举值用作属性值。该值可以是 Top、Bottom、Right、Left、Fill 或 None。Fill 将控件的大小设置为与父控件的客户端区域匹配。

Anchor 属性将控件的一个边缘固定到父控件的边缘。这与停靠不同，因为它不将边缘设置到父控件，而是将边缘的当前距离设置为常量。例如，如果你将控件的右边缘固定到父控件的右边缘，并且父控件大小发生变化，则控件的右边缘将保持与父控件右边缘相同的距离。Anchor 属性接受 AnchorStyles 枚举的值。这些值为 Top、Bottom、Left、Right 和 None。通过设置这些值，你可以使控件随父控件大小变化而动态调整大小。这样，当用户调整窗体大小时，按钮和文本框就不会被截断或隐藏。

Dock 和 Anchor 属性与 Flow 和 Table 布局控件（本章稍后讨论）配合使用，使你能够创建非常复杂的用户窗口。对于带有许多控件的复杂窗体，调整窗口大小可能很困难。这些工具大大简化了该过程。

## 外观

与控件外观相关的属性是 BackColor 和 ForeColor，它们接受 System.Drawing.Color 对象作为值。BackgroundImage 属性接受基于 Image 的对象作为值。System.Drawing.Image 类是一个抽象类，用作 Bitmap 和 Metafile 类的基类。BackgroundImageLayout 属性使用 ImageLayout 枚举来设置图像在控件上的显示方式。有效值为 Center、Tile、Stretch、Zoom 和 None。

Font 和 Text 属性用于处理文本的显示。要更改 Font，你需要创建一个 Font 对象。创建 Font 对象时，需要指定字体名称、大小和样式。

## 用户交互

用户交互最好描述为控件创建和响应的各种事件。一些更常见的事件包括 Click、DoubleClick、KeyDown、KeyPress、Validate 和 Paint。

鼠标事件——Click、DoubleClick、MouseDown、MouseUp、MouseEnter、MouseLeave 和 MouseHover——涉及鼠标与控件的交互。如果你同时处理 Click 和 DoubleClick 事件，那么每次捕获 DoubleClick 事件时，Click 事件也会被引发。如果处理不当，这可能导致不希望的结果。此外，Click 和 DoubleClick 接收 EventArgs 作为参数，而 MouseDown 和 MouseUp 事件接收 MouseEventArgs。MouseEventArgs 包含多个有用信息，例如被单击的按钮、按钮被单击的次数、鼠标滚轮的棘轮数（鼠标滚轮上的缺口）以及鼠标的当前 X 和 Y 坐标。如果你需要访问其中任何信息，则必须处理 MouseDown 或 MouseUp 事件，而不是 Click 或 DoubleClick 事件。

键盘事件的工作方式类似：所需信息的量决定了要处理的事件。对于简单情况，KeyPress 事件接收 KeyPressEventArgs。这包含 KeyChar，它是表示按下的键的 char 值。Handled 属性用于确定是否已处理该事件。如果将 Handled 属性设置为 true，则该事件不会传递以进行进一步处理。对于更复杂的情况，你需要改为处理 KeyDown 和 KeyUp 事件，因为 KeyDown 或 KeyUp 事件更适合处理此情况。它们都接收 KeyEventArgs。KeyEventArgs 中的属性包括是否按下了 Ctrl、Alt 或 Shift 键。KeyCode 属性返回 Keys 枚举值，用于标识按下的键。与 KeyPressEventArgs.KeyChar 属性不同，KeyCode 属性告诉你键盘上的每个键，而不仅仅是字母数字键。KeyData 属性返回 Keys 值，并还会设置修饰键。修饰键与该值进行 OR 运算。这告诉你还按下了 Shift 键或 Ctrl 键。KeyValue 属性是 Keys 枚举的 int 值。Modifiers 属性包含表示按下的修饰键的 Keys 值。如果选择了多个，则将这些值一起 OR 运算。按键事件按以下顺序引发：

- 1. KeyDown
- 2. KeyPress
- 3. KeyUp

Validating、Validated、Enter、Leave、GotFocus 和 LostFocus 事件都涉及控件获得焦点（或变为活动状态）或失去焦点。当用户使用 Tab 键进入控件或使用鼠标选择控件时会发生这种情况。Enter、Leave、GotFocus 和 LostFocus 在功能上似乎非常相似。GotFocus 和 LostFocus 事件是较低级别的事件，与 WM_SETFOCUS 和 WM_KILLFOCUS Windows 消息相关联。通常，如果可能，应使用 Enter 和 Leave 事件。Validating 和 Validated 事件在控件验证时引发。这些事件接收 CancelEventArgs。通过此方式，你可以通过将 Cancel 属性设置为 true 来取消后续事件。如果你有自定义验证代码且验证失败，可以将 Cancel 设置为 true，这样控件就不会失去焦点。Validating 在验证期间发生；Validated 在验证后发生。这些事件引发的顺序如下：

- 1. Enter
- 2. GotFocus
- 3. Leave
- 4. Validating
- 5. Validated
- 6. LostFocus

了解这些事件的顺序很重要，以免无意中创建递归情况。例如，尝试从控件的 LostFocus 事件设置控件的焦点会创建一个循环，导致用户无法退出你的应用程序。

