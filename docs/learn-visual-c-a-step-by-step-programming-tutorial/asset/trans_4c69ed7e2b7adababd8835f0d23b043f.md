

客户端尺寸，ClientSize.Width 和 ClientSize.Height 表示承载图形对象的控件的“图形”区域。由于边框空间，它们与 Width 和 Height 属性不同。

ClientSize.Width 小于 Width，ClientSize.Height 小于 Height。例如，你将无法在窗体对象的标题栏区域进行绘制。

客户端坐标中的点将由笛卡尔对 (x, y) 表示。在图中，请注意 x（水平）坐标从左到右运行，从 0 开始，延伸到 ClientSize.Width - 1。y（垂直）坐标从上到下，从 0 开始，到 ClientSize.Height - 1 结束。所有测量值均为整数，单位为像素。稍后，我们将看到如何使用任何我们想要的坐标系统。

## 颜色

颜色在 Visual C# 应用程序中起着重要作用。我们在设计一些之前的应用程序时已经见过颜色。在设计时，我们为不同的控件选择了背景颜色（BackColor 属性）和前景颜色（ForeColor 属性）。此类选择是通过在属性窗口中选择所需属性来完成的。一旦选定，将出现一个可自定义颜色的调色板供你选择。

我们要学习的大多数图形方法都将使用笔和画刷对象（我们很快就会介绍这些对象）。笔对象和画刷对象都有 Color 参数，用于指定它们绘制或填充的颜色。与控件颜色属性不同，这些颜色无法在设计时选择。必须在代码中定义。我们该怎么做呢？我们将采用两种方法：（1）使用内置颜色和（2）创建颜色。

Visual C# 中内置的颜色由 Color 结构（来自 Drawing 命名空间）指定。颜色的指定方式为：Color.ColorName

其中 ColorName 是保留的颜色名称。有很多很多颜色名称（我数了 141 个）。要查看列表，请查阅 Color 结构的联机帮助，单击 Members。有 BlanchedAlmond、Linen、NavajoWhite、PeachPuff 和 SpringGreen 等颜色。你不需要记住这些名称。每当你在代码窗口中输入单词 Color，后跟一个点（.），IDE 的 Intellisense 功能就会弹出一个颜色选择列表。只需从列表中选择即可完成颜色规范。不过，你需要记住 BlanchedAlmond 和 Linen 之间的区别！就我个人而言，正如我可爱的妻子所证明的，我只能区分几种颜色（我是个蓝、红、黄色的人）。

如果出于某种原因，Color 结构提供的选择不符合你的需求，有一种方法允许你创建超过 1600 万种不同的颜色。该方法（FromArgb）与 Color 结构配合使用。指定颜色的语法为：Color.FromArgb(red, green, blue)

其中 red、green 和 blue 是相应原色强度的整数度量。这些度量范围从 0（最低强度）到 255（最高强度）。例如，Color.FromArgb(255, 255, 0) 将生成黄色。抱歉，但我无法告诉你创建 PeachPuff 应该使用什么值。

使用 Color 结构为图形方法指定颜色很容易。无论何时需要颜色，只需使用内置颜色之一或 FromArgb 方法。这些表示颜色的技术不仅限于为图形方法提供颜色。它们可以在 Visual C# 要求颜色的任何地方使用；例如，BackColor 和 ForeColor 属性也可以（在运行时）使用这些技术进行设置。例如，要将窗体背景颜色更改为 PeachPuff，请使用：this.BackColor = Color.PeachPuff；

如果你想允许用户在运行时更改颜色，接下来将介绍的 ColorDialog 控件是一个非常有用的工具。

## ColorDialog 控件

### 在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_799_0.png)

### 窗体下方（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_799_1.png)

ColorDialog 控件是一个预配置的对话框，允许用户从调色板中选择颜色并将自定义颜色添加到该调色板中。它与你在其他 Windows 应用程序中看到的对话框相同。所选颜色可用于设置控件属性或选择图形对象和方法所需的颜色。

### ColorDialog 属性：

- **Name** 获取或设置颜色对话框的名称（我通常将此控件命名为 dlgColor）。
- **AllowFullOpen** 获取或设置一个值，该值指示用户是否可以使用对话框定义自定义颜色。
- **AnyColor** 获取或设置一个值，该值指示对话框是否在基本颜色集中显示所有可用颜色。
- **Color** 指示所选颜色。
- **CustomColors** 获取或设置对话框中显示的自定义颜色集。
- **FullOpen** 获取或设置一个值，该值指示打开对话框时用于创建自定义颜色的控件是否可见。
- **SolidColorOnly** 获取或设置一个值，该值指示对话框是否将用户限制为仅选择纯色。

### ColorDialog 方法：

- **ShowDialog** 显示对话框。返回值指示用户单击了哪个按钮（OK 或 Cancel）。

要使用 ColorDialog 控件，我们像添加任何控件一样将其添加到应用程序中。它将出现在窗体下方的托盘中。添加后，我们设置一些属性。然后，我们编写代码以在需要时显示对话框。用户随后进行选择并关闭对话框。此时，我们使用所选的 Color 属性来执行我们的任务。

ShowDialog 方法用于显示 ColorDialog 控件。对于名为 dlgColor 的控件，适当的代码是：dlgColor.ShowDialog();

显示的对话框如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_800_0.png)

用户通过做出相关选择来选择颜色。完成后，单击 **OK** 按钮。此时，**Color** 属性可供使用。可以单击 **Cancel** 以取消颜色更改。ShowDialog 方法返回单击的按钮。如果单击 OK，则返回 **DialogResult.OK**；如果单击 Cancel，则返回 **DialogResult.Cancel**。

### ColorDialog 控件的典型用法：

- 设置 **Name** 属性（可能更改有关显示哪些颜色选项的默认值）。
- 使用 **ShowDialog** 方法显示对话框。
- 在代码的适当位置使用 **Color** 属性。

## Pen 对象

如前所述，我们要学习的许多图形方法都需要一个 **Pen** 对象。这个虚拟笔就像你用来书写和绘图的笔一样。你可以选择笔的颜色、宽度和样式。你可以使用 Visual C# 中内置的笔，也可以创建自己的笔。

在许多情况下，Visual C# 中内置的笔对象就足够了。**Pens** 类将绘制一条 1 像素宽的线，颜色由你选择（Intellisense 将显示供选择的列表）。如果所选颜色是 **ColorName**（141 个内置颜色名称之一），则引用此类笔的语法为：**Pens.ColorName**

要创建自己的 **Pen** 对象（在 Drawing 命名空间中），首先使用以下语句声明笔：`Pen myPen;`

然后使用 **Pen** 构造函数创建笔：`myPen = new Pen(color, width);`

其中 **color** 是新笔将绘制的颜色，**width** 是所绘制线条的整数宽度（以像素为单位）。此笔将绘制实线。**color** 参数可以是内置颜色之一，也可以是使用 **FromArgb** 函数生成的颜色。使用笔构造函数的一些重载版本，你可以创建能够绘制虚线和其他线条样式的笔。有关详细信息，请查阅联机帮助。

创建后，你可以随时使用笔对象的 **Color** 和 **Width** 属性更改颜色和宽度。语法是：`myPen.Color = newColor;` `myPen.Width = newWidth;`

此处，**newColor** 是新指定的颜色，**newWidth** 是新的整数笔宽度。

使用笔对象完成绘图后，应使用 **Dispose** 方法将其释放：`myPen.Dispose();`

