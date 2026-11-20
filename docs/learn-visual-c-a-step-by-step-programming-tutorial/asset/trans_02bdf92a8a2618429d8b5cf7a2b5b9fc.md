

## 示例 9-2

### 黑板（重访）

- 1. 在这里，我们将修改黑板示例，使图形持久化。这样，你就永远不会丢失你的杰作！修改很简单。加载示例 9-1。

- 2. 我们需要更改面板图形对象的构建方式。这在 frmBlackboard Load 事件中完成（新增和/或修改的代码已着色）：

```
private void frmBlackboard_Load(object sender, EventArgs e) {
    // establish color choices
    lblGray.BackColor = Color.Gray;
    lblBlue.BackColor = Color.Blue;
    lblGreen.BackColor = Color.LightGreen;
    lblCyan.BackColor = Color.Cyan;
    lblRed.BackColor = Color.Red;
    lblMagenta.BackColor = Color.Magenta;
    lblYellow.BackColor = Color.Yellow;
    lblWhite.BackColor = Color.White;
    // set up graphics object and drawing pen
    leftColor = Color.Gray;
    lblLeftColor.BackColor = leftColor;
    rightColor = Color.White;
    lblRightColor.BackColor = rightColor;
    // create objects
    pnlDraw.BackgroundImage = new Bitmap(pnlDraw.ClientSize.Width,
    pnlDraw.ClientSize.Height, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
    blackboard =
    Graphics.FromImage(pnlDraw.BackgroundImage);
    myPen = new Pen(leftColor);
}
```

- 3. 在 mnuFileNew Click 事件中开始新绘图时，必须生成新的位图和图形对象（新增代码已着色）：

```
private void mnuFileNew_Click(object sender, EventArgs e) {
    // Make sure user wants to start over
    if (MessageBox.Show("Are you sure you want to start a new drawing?", "New Drawing",
    MessageBoxButtons.YesNo, MessageBoxIcon.Question) == DialogResult.Yes) {
    pnlDraw.BackgroundImage = new Bitmap(pnlDraw.ClientSize.Width,
    pnlDraw.ClientSize.Height, System.Drawing.Imaging.PixelFormat.Format24bppRgb);
    blackboard =
    Graphics.FromImage(pnlDraw.BackgroundImage);
    }
}
```

- 4. 每个绘图方法后都需要刷新对象。在 pnlDraw MouseMove 和 pnlDraw MouseUp 事件中需要刷新（新增代码已着色）：

```
private void pnlDraw_MouseMove(object sender, MouseEventArgs e) {
    // if drawing, connect previous point with new point
    if (drawingOn)
    {
        blackboard.DrawLine(myPen, xPrevious, yPrevious, e.X, e.Y);
        pnlDraw.Refresh();
        xPrevious = e.X;
        yPrevious = e.Y;
    }
}
```

```
private void pnlDraw_MouseUp(object sender, MouseEventArgs e) {
    // if left or button released,connect last point and turn drawing off if (drawingOn &&
    (e.Button == MouseButtons.Left || e.Button == MouseButtons.Right)) {
        blackboard.DrawLine(myPen, xPrevious, yPrevious, e.X, e.Y);
        pnlDraw.Refresh();
        drawingOn = false;
    }
}
```

仅需这些更改。保存（保存在 LearnVCS\VCS Code\Class 9 文件夹中的示例 9-2 文件夹）并运行应用程序。尝试绘图。一旦黑板上有几条线（不同颜色），将程序最小化为图标。恢复应用程序。你的图片还在！图形是持久的。但是，你也应该注意绘图过程较慢，线条看起来更锯齿状。这种性能下降是由于维护位图对象所需的资源造成的。

喜欢挑战的人的挑战 – 添加打开和保存选项，允许你加载和保存绘制的图片（你将在问题 9-1 中有机会这样做）。

## 更多图形方法

在第 8 章，我们学习了图形对象、矩形结构和许多绘图方法。我们学习了如何绘制线条、矩形、椭圆和扇形。我们学习了如何将这些绘图元素纳入折线图、柱状图和饼图的方法中。Visual C# 中的 GDI+ 非常庞大，提供了许多图形方法。

在这里，我们将介绍一些可在应用程序中使用的更多图形方法。我们学习如何绘制连接的线段、多边形和填充多边形。我们研究连接曲线、封闭曲线和填充封闭曲线。并且，我们了解非实心画刷对象以及如何将文本添加到图形对象中。

此处的绘图步骤与第 8 章中遵循的步骤完全相同：

- 创建 **Graphics** 对象
- 创建 **Pen** 对象和 **Brush** 对象
- 使用绘图方法向 Graphics 对象绘图
- 使用完 Pen 和 Brush 对象后释放它们
- 使用完 Graphics 对象后释放它

在学习新方法之前，我们先看看另一个图形结构，**Point** 结构。

### Point 结构

我们将查看通过连接点来绘制线段和曲线段的图形方法。这些方法使用一种称为 **点结构** 的概念来定义每个连接点。该结构与第 8 章中学习的矩形结构类似。点结构只有两个属性：X，水平坐标，和 Y，垂直坐标。

创建 **点** 结构涉及两个步骤。我们首先使用标准语句声明结构：**Point myPoint;**

此语句的位置取决于作用域。若要实现方法级作用域，请将其放在方法中。若要实现窗体级作用域，请将其与其他窗体级声明放在一起。声明后，使用 **Point** 构造函数创建结构：**myPoint = new Point(x, y);**

其中 x 和 y 是所需的坐标（以像素为单位）。

你可以随时在代码中更改结构的属性：**myPoint.X = newX; myPoint.Y = newY;**

其中 **newX** 和 **newY** 表示相应属性的新值。

大多数时候，我们使用点结构数组。这样我们可以为绘图目的定义许多点。要声明一个包含 30 个这样的点的数组，我们使用：**Point[] myPoints = new Point[30];**

要更改此数组中元素 15 的坐标，我们使用：**myPoints[15].X = newX; myPoints[15].Y = newY;**

### DrawLines 方法

我知道你已经在问：“我们在第 8 章中不是已经看过 DrawLines 方法了吗？”不，我们看过的是 DrawLine，而不是 DrawLines。DrawLine 方法用线段连接两个点。DrawLines 方法用一系列线段连接一个点数组。连接的点使用 Point 结构指定。该方法在先前创建的图形对象上操作（对所需控件使用 CreateGraphics 方法，或使用与持久图形讨论过的 FromImage 方法）。如果该对象是 myGraphics 并且我们使用笔对象 myPen，连接点数组 myPoints 的语法是：myGraphics.DrawLines(myPen, myPoints);

让我们看看如何开发数组 myPoints。

首先需要知道数组中会有多少个点。使用点结构的图形方法假设数组是从零开始的。因此，如果数组中有 numberPoints 个点，则使用以下方式定义维度：Point[] myPoints = new Point[numberPoints];

然后，在代码中指定数组中每个点的 x 和 y 坐标（int 值）。指定所有点后，DrawLines 方法从数组的第 0 个元素开始，依次连接点，直到第 numberPoints - 1 个元素结束。

例如，假设我们有 5 个点要用线段连接。首先，将数组维度设为 5：Point[] myPoints = new Point[5];

```
Then assign values to each set of coordinates (no specific values are applied here): myPoints[0].X = x0; myPoints[0].Y = y0;
myPoints[1].X = x1; myPoints[1].Y = y1;
myPoints[2].X = x2; myPoints[2].Y = y2;
myPoints[3].X = x3; myPoints[3].Y = y3;
myPoints[4].X = x4; myPoints[4].Y = y4;
```

当有许多点时，此赋值通常以某种循环形式进行。

使用线宽为 1 的黑色笔 (Pens.Black)，使用此数组 (myPoints) 的 DrawLines 方法为：myGraphics.DrawLines(Pens.Black, myPoints);

这会在窗体（myGraphics 对象）上生成：

![](img/da3db8c23c9184c7b36b2733f0aad18a_937_0.png)

DrawLines 连接给定点数组中的每个点。

