

ab.X = (int)abFloat.X;
ab.Y = (int)abFloat.Y;
Point ab2 = Point.Truncate(abFloat);
Point ab3 = Point.Round(abFloat);
Point ab4 = Point.Ceiling(abFloat);
// but conversion back to PointF is implicit
PointF abFloat2 = ab;

你可能在想单位是如何度量的。默认情况下，GDI+ 将单位解释为屏幕（或打印机，无论图形设备是什么）上的像素。这是 Graphics 对象方法查看作为参数传递的任何坐标的方式。例如，点 new Point(20,10) 表示屏幕上 20 个像素宽和 10 个像素高。通常这些像素是从窗口客户区的左上角开始度量的，就像之前的示例中一样。但是，情况并不总是如此。例如，在某些情况下，你可能希望相对于整个窗口（包括其边框）的左上角进行绘制，甚至相对于屏幕的左上角进行绘制。但是，在大多数情况下，你可以假设自己正在客户区内工作。否则，你可以假设自己谈论的是相对于客户区左上角的像素。

你将在后面详细了解这个主题——在本章中，在检查滚动之后，当我们讨论正在使用的三种不同坐标系统——世界坐标、页面坐标和设备坐标时。

## Size 和 SizeF

与 Point 和 PointF 类似，大小有两种类型。Size 结构体用于 int 类型。如果你需要使用 float 类型，则可以使用 SizeF。否则，Size 和 SizeF 是相同的。本节重点介绍 Size 结构体。

在很多方面，Size 结构体与 Point 结构体相同。它有两个整数属性，分别表示水平和垂直距离。主要区别在于，这些属性不再命名为 x 和 y，而是名为 Width 和 Height。你可以使用以下代码表示前面的图表：

```
Size ab = new Size(20,10);
Console.WriteLine("Moved {0} across, {1} down", ab.Width, ab.Height);
```

虽然 Size 在数学上表示的内容与 Point 完全相同，但在概念上，它旨在以略有不同的方式使用。当谈论某物的位置时使用 Point，而当谈论某物的大小时使用 Size。但是，因为 Size 和 Point 关系非常密切，甚至在这两者之间支持转换：

```
Point point = new Point(20, 10);
Size size = (Size) point;
Point anotherPoint = (Point) size;
```

例如，考虑你之前绘制的矩形，其左上角坐标为 (0,0)，大小为 (50,50)。这个矩形的大小是 (50,50)，可以用一个 size 实例表示。右下角也在 (50,50)，但会用一个 point 实例表示。为了看清区别，假设你在不同位置绘制该矩形，使其左上角坐标位于 (10,10)：

```
dc.DrawRectangle(bluePen, 10,10,50,50);
```

现在右下角位于坐标 (60,60)，但大小保持不变，仍为 (50,50)。

加法运算符已为 Point 和 Size 结构体重载，因此可以将 Size 添加到 Point 结构体，结果是另一个 Point 结构体：

```
static void Main(string[] args)
{
    Point topLeft = new Point(10,10);
    Size rectangleSize = new Size(50,50);
    Point bottomRight = topLeft + rectangleSize;
    Console.WriteLine("topLeft = " + topLeft);
    Console.WriteLine("bottomRight = " + bottomRight);
    Console.WriteLine("Size = " + rectangleSize);
}
```

这段代码作为名为 PointsAndSizes 的简单控制台应用程序运行，产生图 48-4 所示的输出。

![](img/70ec1e507fa16a933b9a183760a019c9_1548_0.png)

图 48-4

请注意，此输出还显示了 Point 和 Size 中如何重写了 ToString() 方法，以 (X, Y) 格式显示值。

还可以从 Point 结构体中减去一个 Size 以生成一个 Point 结构体，并且可以将两个 Size 结构体相加，生成另一个 Size。但是，无法将一个 Point 结构体添加到另一个 Point 结构体。Microsoft 决定相加 Point 结构体没有意义，因此选择不为 + 运算符提供任何允许此操作的重载。

你还可以显式将 Point 转换为 Size 结构体，反之亦然：

```
Point topLeft = new Point(10, 10);
Size s1 = (Size)topLeft;
Point p1 = (Point)s1;
```

使用此转换，s1.Width 被赋予 topLeft.X 的值，s1.Height 被赋予 topLeft.Y 的值。因此，s1 包含 (10,10)，p1 最终将存储与 topLeft 相同的值。

## Rectangle 和 RectangleF

这些结构体表示矩形区域（通常是屏幕上的区域）。与 Point 和 Size 类似，此处仅考虑 Rectangle 结构体。RectangleF 基本相同，只是表示尺寸的属性都使用 float，而 Rectangle 使用 int。

可以将 Rectangle 结构体视为由一个表示矩形左上角的点和一个表示其大小的 Size 结构体组成。它的一个构造函数实际上将 Point 结构体和 Size 结构体作为参数。你可以通过重写 DrawShapes 示例中绘制矩形的早期代码来看到这一点：

```
Graphics dc = e.Graphics;
Pen bluePen = new Pen(Color.Blue, 3);
Point topLeft = new Point(0, 0);
Size howBig = new Size(50, 50);
Rectangle rectangle = new Rectangle(topLeft, howBig);
dc.DrawRectangle(bluePen, rectangle);
```

此代码还使用 Graphics.DrawRectangle() 的另一个重载，该重载将 Pen 和 Rectangle 结构体作为其参数。

你还可以通过分别提供左上角水平坐标、左上角垂直坐标、宽度和高度，并按此顺序作为单独的数字来构造 `Rectangle` 结构体：

```
Rectangle rectangleA = new Rectangle(0, 0, 50, 50);
```

Rectangle 提供了许多读写属性，用于以不同组合设置或提取其尺寸。有关详细信息，请参见下表。

| 属性 | 说明 |
| :--- | :--- |
| int Left | 左侧边缘的 x 坐标 |
| int Right | 右侧边缘的 x 坐标 |
| int Top | 顶部的 y 坐标 |
| int Bottom | 底部的 y 坐标 |
| int X | 与 Left 相同 |
| int Y | 与 Top 相同 |
| int Width | 矩形的宽度 |
| int Height | 矩形的高度 |
| Point Location | 左上角 |
| Size Size | 矩形的大小 |

请注意，这些属性并非全部独立。例如，设置 `Width` 也会影响 `Right` 的值。

## Region

Region 表示屏幕上具有某些复杂形状的区域。例如，图 48-5 中的阴影区域可以用 Region 表示。

![](img/70ec1e507fa16a933b9a183760a019c9_1549_0.png)

图 48-5

如你所想象，初始化 `Region` 实例的过程本身相当复杂。广义上讲，你可以通过指示组成区域的简单形状，或指示你在沿区域边缘描边时所走的路径来完成此操作。如果你需要处理与此类似的区域，值得在 SDK 文档中查找 `Region` 类。

## 关于调试的说明

你现在即可进行一些更高级的绘制类型。但是，首先，我们想就调试说几句话。如果你尝试在本章示例中设置断点，那么你会注意到，调试绘制例程不像调试程序的其他部分那么简单，因为进入和离开调试器通常会导致 `Paint` 消息发送到你的应用程序。因此，在 `OnPaint()` 重写中设置断点可能会导致你的应用程序不断地重复绘制自身，因此基本上无法做其他任何事情。

典型场景如下：你想弄清楚为什么应用程序显示内容不正确，因此在 `OnPaint()` 事件中设置了一个断点。如预期，应用程序命中你的断点，调试器介入，此时你的开发环境 MDI 窗口来到前台。你很可能已将开发环境设置为全屏显示，以便更轻松地查看所有调试信息，这意味着它始终完全隐藏你正在调试的应用程序。

