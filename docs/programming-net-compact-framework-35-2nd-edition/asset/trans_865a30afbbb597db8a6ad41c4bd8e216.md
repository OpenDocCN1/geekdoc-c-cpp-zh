

```
Brush brText = new SolidBrush(SystemColors.WindowText);
e.Graphics.DrawString("Simple Draw String", Font, brText,
    xDraw, yDraw);

// Highlight origin.
int x = (int)xDraw;
int y = (int)yDraw;
Pen penBlack = new Pen(Color.Black);
e.Graphics.DrawLine(penBlack, x, y, x-8, y);
e.Graphics.DrawLine(penBlack, x, y, x, y-8);
}
```

在此示例中，文本绘制在 (10,10) 处，即分配给 xDraw 和 yDraw 变量的坐标。第二个参数指定要使用的字体；在此代码中，我们使用 formMain 窗体的 Font 属性。在后续示例中，我们将展示几种对文本外观进行完全控制的方法。

我们的程序调用 DrawLine 方法绘制两条线——一条水平、一条垂直——它们在 (10,10) 处相交。这两条线的交点显示了默认的文本对齐方式，即绘制文本的左上角。

.NET Compact Framework 支持其他对齐方式，我们将在本章后面展示。此功能让你可以执行诸如在数据列上居中字符串或在图形图像中居中文本标签等操作。本章的 TextAlign 示例展示了所有九种可能的对齐方式。

## 12.2 字体选择

我们现在将注意力转向字体主题。字体选择是控制文本外观的主要方式。Windows CE 支持两种基本字体方法：位图字体和 TrueType（也称为 OpenType，出于 PostScript 兼容性）字体。给定平台可以支持这两种字体类型中的一种，但不能同时支持。支持哪种的决定由平台创建者做出，应用程序无法更改。某些平台支持位图字体以尽量减少操作系统映像的大小。支持 TrueType 字体的好处包括能够绘制可缩放字体和能够绘制旋转文本。

Windows 移动设备上有哪些字体支持？Windows Mobile Professional（Pocket PC）支持 TrueType 字体，并内置了以下字体：Tahoma、Courier New 和 Bookdings。Windows Mobile Standard（Smartphone）也支持 TrueType 字体，并内置了单一字体：Segoe Condensed。

### 12.2.1 控件的 Font 属性

内置控件使用字体。如图 12.2 所示，你在 Visual Studio 提供的设计器的“属性”窗口中，在设计时选择控件的字体。需注意：设计器无法知道你的 Windows Mobile 设备上安装了哪些字体，因此它会提供一个最佳猜测。例如，在使用 Smartphone 的 SDK 时，你会看到两种字体可供选择：Nina 和 Segoe Condensed。这是一个相当不错的猜测，因为 Nina 是旧版 Smartphone 上的字体名称，而另一个名称则用于较新版本。

但是，给定设备可能拥有比这些更多的字体。例如，你可以通过将字体文件复制到 \Windows\Fonts 文件夹来向 Windows Mobile 设备添加字体。如果在安装应用程序时安装新字体，你可以列出这些字体以供控件使用。只需记住，Visual Studio 无法知道你安装了哪些特定字体。

Windows CE 中的字体支持（与桌面 Windows 类似）使用一种有时称为字体映射的过程。该过程接收字体请求，并尝试将该请求映射到系统中实际存在的字体。当字体名称或字体系列存在且请求的大小可用时，该过程效果最佳。当这些条件中任何一项未满足时，该过程会失败；在这种情况下，此功能有时被称为字体错配。解决方案是确保你请求设备上可用的字体名称和大小。

如 SimpleDrawString 示例程序所示，你可以通过访问窗体或控件的 Font 属性，在窗体或控件中进行绘图。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_665_0.png)

图 12.2: 在 Visual Studio 窗体设计器中选择控件字体

以下是演示此操作的代码行：

```
e.Graphics.DrawString("Simple Draw String", Font, brText,
xDraw, yDraw);
```

Font 属性是读写属性，因此你可以在运行时使用本章讨论的任何字体创建技术来修改控件的字体。

### .NET Compact Framework 控件不支持环境属性

熟悉桌面 .NET Framework 的程序员可能会注意到，.NET Compact Framework 控件不支持环境属性的概念。在桌面上，如果未为控件本身指定该属性，控件将使用父控件的环境属性。桌面 .NET Framework 中控件的以下属性是环境属性：BackColor、Cursor、Font 和 ForeColor。

内置的 .NET Compact Framework 控件不支持环境属性。这意味着，例如，如果你想为一组控件选择新字体，不能简单地更改该组控件父控件中选定的字体。相反，你必须为每个单独的控件更改字体。

### 12.2.2 枚举字体

你可以通过名称创建字体，只需在 Font 构造函数中指定名称即可。通过枚举 InstalledFontCollection 对象的成员来获取可用字体列表。我们在 FontPicker 示例中说明了字体枚举。

### 12.2.3 示例程序：FontPicker

图 12.3 显示了 FontPicker 示例程序。该程序允许你通过指定字体名称、所需大小以及（通过菜单选择）字体样式来选择字体。TextBox 控件使用生成的字体显示文本。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_667_0.png)

### 图 12.3: FontPicker 程序的输出，包含可用字体示例

### 清单 12.2: FontPicker 示例中的字体创建代码

```
private void SetFont()
{
    int iFont = cboxFont.SelectedIndex;
    int iSize = cboxSize.SelectedIndex;
    if (iFont != -1 && iSize != -1)
    {
        string strFont = (string)cboxFont.Items[iFont];
        string strSize = (string)cboxSize.Items[iSize];
        iSize = int.Parse(strSize);
        FontStyle fs;
        if (m_FontStyle == "Regular")
            fs = FontStyle.Regular;
        else if (m_FontStyle == "Bold")
            fs = FontStyle.Bold;
        else if (m_FontStyle == "Italic")
            fs = FontStyle.Italic;
        else if (m_FontStyle == "Strikeout")
            fs = FontStyle.Strikeout;
        else
            fs = FontStyle.Underline;
        // Create a new font.
        Font font = new Font(strFont, (float)iSize, fs);
        // Connect font to textbox
        textSample.Font = font;
    }
}
```

### 12.2.4 示例程序：RotateText

RotateText 示例通过创建旋转字体来绘制旋转文本。该程序具有多种输出样式，如图 12.4 和 12.5 所示。图 12.4 显示一行以 45 度旋转的文本。图 12.5 显示一个扇叶——一系列从同一绘图点扩展开来的旋转文本绘图。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_668_0.png)

图 12.4: 一行旋转文本

![](img/bf92d391bea708e23aaa0fb3cdafba5b_668_1.png)

图 12.5: 旋转文本的扇叶

字体旋转通过使用 TrueType 字体实现，TrueType 字体目前是所有 Windows Mobile 设备（包括标准版（Smartphone）和专业版（Pocket PC））的标准。

清单 12.3 展示了从 RotateText 程序中摘录的片段，包括用于绘制旋转文本的 Paint 事件处理程序和其他核心部分。

### 清单 12.3: 旋转文本支持元素的 RotateText 片段

```
public partial class formMain : Form
{
    float m_xDraw;
    float m_yDraw;
    int m_degTextRotate;
    bool m_bDrawFanBlade;

    public formMain()
    {
        InitializeComponent();

        // Calculate center of client area.
        m_xDraw = (float)ClientRectangle.Right / 2;
        m_yDraw = (float)(2 * ClientRectangle.Bottom / 3);

        // Initialize degree of rotation.
        m_degTextRotate = 0;

        // Initialize drawing flag.
        m_bDrawFanBlade = false;
    }
```

