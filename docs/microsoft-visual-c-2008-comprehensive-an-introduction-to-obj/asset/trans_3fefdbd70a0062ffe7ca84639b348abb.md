

诸如 `Labels` 和 `Buttons` 之类的控件没有自己的图形上下文。但是，你可以为 `Control` 创建一个图形上下文。例如，下面的语句为名为 `label1` 的 `Label` 创建一个 `Graphics` 对象：
`Graphics gr1 = label1.CreateGraphics ();`

然后，你可以使用 `gr1` 对象以及 `Graphics` 类中提供的方法在 `Label` 上绘图。本章稍后，当你学习如何在通过 Visual Studio IDE 生成的 `Forms` 中使用 `Graphics` 时，你将使用此技术来获取一个 `Graphics` 对象。

## 两真一假：理解图形上下文和图形对象

- 1. 你可以使用 `OnPaint()` 方法的 `PaintEventArgs` 对象来获取当前 `Form` 的 `Graphics` 对象。
- 2. 当你创建事件处理程序方法来处理绘图任务时，该方法必须是 `Graphics` 类型，并且需要一个 `Pen` 或 `Brush` 类型的参数。
- 3. 你可以通过调用 `Control` 的 `Invalidate()` 方法来强制调用 `OnPaint()`；此方法刷新 `Control` 并隐式重绘其所有图形组件。

## 创建自定义颜色

在第 11 章中，你了解到 C# 在 `Color` 结构中提供了 140 多种预定义颜色。除了 `Color.Black`、`Color.Red` 和 `Color.Blue` 等标准颜色外，`Color` 结构还提供 `LightSkyBlue`、`MediumSeaGreen` 和 `Thistle` 等富有画面感的值。除了预定义颜色外，你还可以通过四个组件（alpha、红、绿、蓝）的组合来创建近 1700 万种自定义颜色。这些组件称为 **ARGB 值**。所有四个 ARGB 组件都是字节，其值范围为 0 到 255。A（即 alpha）值决定颜色的 **不透明度**，即透明度。值 0 表示透明颜色，255 表示完全不透明的颜色。0 到 255 之间的值会导致颜色与任何背景颜色混合，使结果看起来半透明。R、G 和 B 值分别表示颜色中红、绿、蓝的含量。例如，ARGB 值为 255, 255, 0, 0 的颜色是不透明纯红色，ARGB 值为 150, 0, 100, 100 的颜色是半透明的绿蓝色。

要创建自定义颜色，请使用 `FromArgb()` 方法。如果使用三个参数调用它，它们分别表示 `R`、`G` 和 `B` 值，而 `A` 值默认为 255，从而创建不透明颜色。如果使用四个参数调用它，它们分别表示 `A`、`R`、`G` 和 `B` 值。每个值必须在 0 到 255 之间（包含 0 和 255）。

图 16-9 显示了一个应用程序，该程序显示了使用 FromArgb() 方法可以创建的许多（但远非全部）颜色。带阴影的语句在循环中生成新颜色，对 R、G 和 B 参数使用每二十个值中的一个。每种颜色组合都会绘制一条短水平线，长度为 10 像素。每组蓝色组件完成一个周期后，x 坐标将返回 0，y 坐标增加 3。图 16-10 显示了输出；由于本书仅以两种颜色印刷，你无法在此书中充分欣赏其完整效果，但你可以看到，通过在每次循环中微妙地改变颜色的 r、g 和 b 组件，实现了彩虹效果。

```
using System;
using System.Windows.Forms;
using System.Drawing;

public class ColorDemo : Form
{
    public ColorDemo()
    {
        this.Size = new System.Drawing.Size(150, 560);
    }

    protected override void OnPaint(PaintEventArgs e)
    {
        int x = 0, y = 0;
        int r, g, b;
        const int STEP = 20;
        const int LIMIT = 255;
        Graphics gr = e.Graphics;
        for(r = 0; r <= LIMIT; r += STEP)
            for(g = 0; g <= LIMIT; g += STEP)
            {
                for(b = 0; b <= LIMIT; b += STEP)
                {
                    Color color = Color.FromArgb(r, g, b);
                    Pen pen = new Pen(color, 3);
                    Point pt1 = new Point(x, y);
                    Point pt2 = new Point(x += 10, y);
                    gr.DrawLine(pen, pt1, pt2);
                }
                x = 0;
                y += 3;
            }
    }

    public static void Main()
    {
        Application.Run(new ColorDemo());
    }
}
```

图 16-9 ColorDemo 类

![](img/eb7f478c8faf5839c481ed4df6f56c8b_752_0.png)

图 16-10 ColorDemo 程序的执行

## 两真一假：创建自定义颜色

- 1. 除了 C# 的预定义颜色外，你还可以创建数百万种自定义颜色。
- 2. 自定义颜色的组件称为 ARGB 值；所有四个 ARGB 组件都是字节，其值范围为 0 到 255。
- 3. A（即自动）ARGB 值决定颜色的红、绿和蓝组件是否被赋予相同的强度。

错误的陈述是 #3。A（即 alpha）ARGB 值决定颜色的透明度。

## 使用 Brush 对象

Pen 对象用于绘制线条，而 Brush 对象用于为图形形状的内部着色。换句话说，你使用 Brush 创建实心或填充对象。Brush 是一个抽象类；你无法实例化 Brush。相反，你实例化从 Brush 派生的类之一：SolidBrush、HatchBrush、TextureBrush、LinearGradientBrush 和 PathGradientBrush。表 16-3 描述了这些 Brush 的子类。你无法扩展这些类。

| Brush 类派生类 | 说明 |
| :--- | :--- |
| SolidBrush | 绘制纯色 |
| HatchBrush | 类似于 SolidBrush，但你可以从一组预设图案中选择，而不是使用纯色绘制 |
| TextureBrush | 使用纹理（例如图像）进行绘制 |
| LinearGradientBrush | 沿渐变混合两种颜色进行绘制 |
| PathGradientBrush | 基于程序员定义的独特路径，使用混合颜色的复杂渐变进行绘制 |

表 16-3 Brush 子类

SolidBrush 类是最易于使用的。例如，你可以使用以下声明创建一个蓝色的 SolidBrush：

```
SolidBrush blueSolid = new SolidBrush(Color.Blue);
```

然后，你可以使用该画笔填充形状。在下一节中，你将学习如何创建不同形状的详细信息。最简单的方法之一是 FillRectangle()，它创建一个填充矩形。它需要五个参数：一个画笔、矩形左上角的 x 和 y 坐标，以及矩形的宽度和高度。图 16-11 显示了一个创建 SolidBrush 对象并使用它来填充矩形的程序。图 16-12 显示了输出。

```
using System;
using System.Windows.Forms;
using System.Drawing;

public class SolidBrushDemo : Form
{
    public SolidBrushDemo()
    {
        this.Size = new System.Drawing.Size(120, 160);
    }

    protected override void OnPaint(PaintEventArgs e)
    {
        int x = 30;
        int y = 40;
        int width = 50;
        int height = 60;
        Graphics g = e.Graphics;
        SolidBrush brush = new SolidBrush(Color.Blue);
        g.FillRectangle(brush, x, y, width, height);
    }

    public static void Main()
    {
        Application.Run(new SolidBrushDemo());
    }
}
```

图 16-11 SolidBrushDemo 类

![](img/eb7f478c8faf5839c481ed4df6f56c8b_754_0.png)

图 16-12 SolidBrushDemo 程序的输出

HatchBrush 构造函数需要一个样式和两种颜色。可用于 HatchBrush 的样式包括 Horizontal、Vertical、ForwardDiagonal、BackwardDiagonal、LargeGrid、DiagonalCross、Plaid、LargeCheckerboard、DashedHorizontal、ZigZag 和 Percent05。图 16-13 显示了一个程序，该程序创建四个不同的画笔，这些画笔又使用四种不同的 HatchStyle 来创建四个黑白填充矩形。请注意，在第一个带阴影的行中，你必须包含 Drawing2D 类才能使用 HatchStyles。在第二个带阴影的行中，使用其中一种样式创建了一个 HatchBrush。

```
using System;
using System.Windows.Forms;
using System.Drawing;
using System.Drawing.Drawing2D;
public class HatchBrushDemo : Form
{
    public HatchBrushDemo()
    {
        this.Size = new System.Drawing.Size(190, 100);
    }
    protected override void OnPaint(PaintEventArgs e)
    {
        int x = 10;
        int y = 10;
        int width = 30;
        int height = 30;
        const int GAP = 40;
        Graphics g = e.Graphics;
        HatchBrush brush1 = new HatchBrush(HatchStyle.Horizontal, Color.Black, Color.White);
        g.FillRectangle(brush1, x, y, width, height);
        x += GAP;
        HatchBrush brush2 = new HatchBrush(HatchStyle.Vertical, Color.Black, Color.White);
        g.FillRectangle(brush2, x, y, width, height);
        x += GAP;
        HatchBrush brush3 = new HatchBrush(HatchStyle.LargeCheckerBoard, Color.Black, Color.White);
        g.FillRectangle(brush3, x, y, width, height);
        x += GAP;
        HatchBrush brush4 = new HatchBrush(HatchStyle.ZigZag, Color.Black, Color.White);
        g.FillRectangle(brush4, x, y, width, height);
    }
    public static void Main()
    {
        Application.Run(new HatchBrushDemo());
    }
}
```

图 16-13 HatchBrushDemo 类

