

图 48-15 显示了运行此示例的结果。

本示例演示了如何使用 Graphics.DrawString() 方法绘制文本项。DrawString() 方法有多个重载，其中三个在此处演示。不同的重载需要指定要显示的文本、字符串应使用的字体，以及用于构成每个字符的各种线条和曲线的画笔。其余参数也有几种可选方案。不过，一般来说，可以指定 Point（或等效的两个数字）或 Rectangle。

如果指定 Point，则文本将从该 Point 的左上角开始，并简单地向右延伸。如果指定 Rectangle，则 Graphics 实例将在该矩形内布局字符串。如果文本无法在矩形边界内显示，则会被截断（参见图 48-15 中的第四行文本）。向 DrawString() 传递矩形意味着绘制过程会花费更长时间，因为 DrawString() 需要确定在哪里换行，但结果可能看起来更好——前提是字符串能放入矩形中！

本示例还展示了构建字体的几种方法。你始终需要包含字体名称及其大小（高度）。你还可以选择传入各种样式来修改文本的绘制方式（粗体、下划线等）。

![](img/70ec1e507fa16a933b9a183760a019c9_1565_0.png)

图 48-15

## 字体和字体系列

字体描述了每个字母应如何显示。选择合适的字体并在文档中提供合理的字体多样性，是提高可读性的重要因素。

大多数人如果被要求说出一种字体，可能会提到 Arial 或 Times New Roman（如果是 Windows 用户）或 Times 或 Helvetica（如果是 Mac OS 用户）。事实上，这些根本不是字体——它们是字体系列。字体系列从通用术语上告诉你文本的视觉样式，是应用程序整体外观的关键因素。我们中的大多数人都能识别最常见字体系列的样式，即使我们并未有意识到这一点。

实际字体类似于 Arial 9 磅斜体。换句话说，除了字体系列外，还会指定文本的大小和其他修改。这些修改可能包括文本是否为粗体、斜体、下划线，或以小写大写字母（SMALL CAPS）或上标形式（如 abc 上标 abc）显示，这在技术上称为样式，尽管在某种程度上，这个术语具有误导性，因为视觉外观在很大程度上也由字体系列决定。

文本大小通过指定其高度来度量。高度以磅为单位——这是一个传统单位，代表 1/72 英寸（0.351 毫米）。因此，10 磅字体中的字母大约高 1/7 英寸，即 3.5 毫米。然而，你无法在一英寸的垂直屏幕或纸张空间内容纳七行 10 磅文本，因为还需要考虑行间距。

> 严格来说，度量高度并非那么简单，因为必须考虑几种不同的高度。例如，有高字母（如 A 或 F）的高度（当我们谈论高度时所指的就是这个）、字母（如 A 或 N）上任何重音符号占据的额外高度（内部行距），以及字母（如 y 和 g）的尾部在基线下方所需的额外高度（下伸度）。不过，在本章中我们不必担心这个问题。当你指定字体系列和主高度时，这些次要高度会自动确定。

在处理字体时，你还可能会遇到一些常用于描述特定字体系列的其他术语：

- 衬线字体系列在构成字符的许多线条末端带有“脚”（这些小横线称为衬线）。Times New Roman 是此类字体的经典示例。
- 相比之下，无衬线字体系列没有这些“脚”。无衬线字体的良好示例包括 Arial 和 Verdana。缺乏“脚”往往使文本呈现出直截了当、醒目的外观，因此无衬线字体常用于重要文本。
- TrueType 字体系列是通过以精确的数学方式表达构成字符的曲线形状来定义的字体系列。这意味着同一定义可用于计算如何绘制系列中任何大小的字体。如今，你可能使用的几乎所有字体都是 TrueType 字体。Windows 3.1 时代的一些较旧字体系列是通过为每种字体大小单独指定每个字符的位图来定义的，但现在不鼓励使用这些字体。

Microsoft 提供了在选择或操作字体时需要处理的两个主要类：

- System.Drawing.Font
- System.Drawing.FontFamily

你已经了解了 Font 类的主要用途。当要绘制文本时，需实例化一个 Font 对象并将其传递给 DrawString() 方法，以指示文本应如何绘制。FontFamily 实例用于表示一个字体系列。

例如，如果你知道想要某种类型的字体（衬线、无衬线或 TrueType），但对具体哪种字体没有偏好，可以使用 FontFamily 类。静态属性 GenericSerif、GenericSansSerif 和 GenericMonospace 返回满足这些条件的默认字体：

```csharp
FontFamily sansSerifFont = FontFamily.GenericSansSerif;
```

但是，如果你在编写专业应用程序，则需要以更复杂的方式选择字体。很可能，你会实现绘制代码，使其检查可用的字体系列并选择合适的一个，例如，从首选字体列表中选取第一个可用的字体。此外，如果你希望应用程序非常用户友好，那么列表中的首选项很可能是你上次运行软件时使用的字体。通常，如果你处理的是最流行的字体系列，例如 Arial 和 Times New Roman，则是安全的。但是，如果你尝试使用不存在的字体显示文本，结果并不总是可预测的。你很可能会发现，Windows 只是替换为标准系统字体，该字体对系统来说非常容易绘制，但看起来并不悦目——如果它出现在你的文档中，则可能会给人留下软件质量较差的印象。

你可以使用名为 InstalledFontCollection 的类来查找系统上可用的字体，该类位于 System.Drawing.Text 命名空间中。该类实现了一个名为 Families 的属性，它是系统上可用字体的数组：

```csharp
InstalledFontCollection instFont = new InstalledFontCollection();
FontFamily[] families = instFont.Families;
```

```csharp
foreach (FontFamily family in families)
{
    // do processing with this font family
}
```

## 枚举字体系列示例

在本节中，你将通过一个名为 EnumFontFamilies 的快速示例，该示例列出系统上可用的所有字体系列，并使用合适的字体（该字体系列的 12 磅常规版本）显示每个系列的名称来对其进行说明。图 48-16 显示了运行 EnumFontFamilies 的结果。

![](img/70ec1e507fa16a933b9a183760a019c9_1567_0.png)

图 48-16

当然，你得到的结果将取决于你计算机上安装的字体。

对于本示例，你将创建一个名为 ListFonts 的标准 C# Windows 应用程序。首先，添加一个要搜索的额外命名空间。你将使用 InstalledFontCollection 类，该类定义在 System.Drawing.Text 中。

```csharp
using System.Drawing;
using System.Drawing.Text;
using System.Windows.Forms;
```

然后，向 Form1 类添加以下常量：

```csharp
private const int margin = 10;
```

margin 是文本与文档边缘之间左边距和上边距的大小——它防止文本出现在客户端区域的边缘。

这是一种快速简便地展示字体系列的方法；因此，代码比较粗糙，在许多情况下并不符合实际应用中应有的做法。例如，此处对文档大小硬编码了估计值 (200, 1500)，并将 Form 窗口的 AutoScroll 属性设置为 true，以便使用 Visual Studio 2010 属性窗口。通常，你需要滚动要显示的文本，以计算需要多少空间来调整文本大小，以便下一节。

以下是 OnPaint() 方法：

```csharp
protected override void OnPaint(PaintEventArgs e)
{
    base.OnPaint(e);
    int verticalCoordinate = margin;
    InstalledFontCollection instFont = new InstalledFontCollection();
    FontFamily[] families = instFont.Families;
    e.Graphics.TranslateTransform(AutoScrollPosition.X,
        AutoScrollPosition.Y);
    foreach (FontFamily family in families)
    {
        if (family.IsStyleAvailable(FontStyle.Regular))
        {
            Font f = new Font(family.Name, 10);
            Point topLeftCorner = new Point(margin, verticalCoordinate);
            verticalCoordinate += f.Height;
            e.Graphics.DrawString(family.Name, f,
                Brushes.Black, topLeftCorner);
            f.Dispose();
        }
    }
}
```

代码下载 ListFonts.sln

在此代码中，你首先使用 InstalledFontCollection 对象获取一个包含所有可用字体系列详细信息的数组。对于每个系列，你实例化一个 10 磅 Font。你使用一个简单的

