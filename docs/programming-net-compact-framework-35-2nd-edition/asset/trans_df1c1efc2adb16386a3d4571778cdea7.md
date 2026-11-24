

### 11.3.4.3 绘制位图的一部分并更改图像大小

DrawImage 方法的第三个重载版本允许选择位图的一部分进行绘制，并且该部分可以拉伸（或缩小）以匹配目标表面上的指定大小。当然，没有任何东西要求图像更改大小：如果目标矩形的宽度和高度与源矩形的宽度和高度相同，则不会发生大小更改。DrawImage 方法的此版本定义如下：

```
public void DrawImage(
    Image image,
    Rectangle destRect,
    Rectangle srcRect,
    GraphicsUnit srcUnit);
```

### 11.3.4.4 绘制位图的一部分并更改图像大小和透明度

DrawImage 方法的最终版本为位图绘制添加了一个新功能。它在绘制位图时启用透明度。从某种意义上说，此功能打破了我们对栅格图形的定义。你可能记得，我们将栅格图形称为操作像素数组的那些操作。此定义隐含的意思是所有操作都是矩形的。因此，能够绘制栅格操作且仅触及绘图表面上非矩形像素集的能力，某种程度上是一种异端邪说（就像在显示屏上拥有非矩形窗口，或者深夜编码会话而不订购大量不健康食品一样）。我们希望读者能接受这一变化，而不必失眠。我们当然很高兴打破先前将几乎所有栅格图形限制在矩形像素数组这个枯燥世界中的枷锁。这个惊人的新功能可通过 DrawImage 方法的以下版本使用：

```
public void DrawImage(
    Image image,
    Rectangle destRect,
    int srcX,
    int srcY,
    int srcWidth,
    int srcHeight,
    GraphicsUnit srcUnit,
    ImageAttributes imageAttr);
```

凭借其八个参数，DrawImage 方法的此版本是 .NET Compact Framework 支持的最复杂的一个。也许这个版本在功能上与其他版本相匹配是合适的：它可以按原始大小绘制整个位图，按原始大小绘制位图的一部分，以及按不同大小绘制位图的一部分。

使此版本与众不同的是最后一个参数，即对 ImageAttributes 对象的引用。在桌面上，此类支持在将位图绘制到表面时可应用的各种颜色调整。.NET Compact Framework 版本要简单得多，实际上只有一个属性：颜色键。颜色键定义了表示图像透明部分的颜色范围。换句话说，任何与颜色键匹配的颜色都是 DrawImage 方法调用*不会*复制的颜色。颜色键设置通过两个方法控制：SetColorKey 定义透明范围，ClearColorKey 禁用透明范围。

图 11.3 显示了透明度工作的示例。一个 100 x 100 的位图首先在窗口原点处不带透明度绘制。然后使用支持透明度的 DrawImage 方法版本将同一位图绘制三次。颜色键设置为浅灰色，这对应于椭圆外部的颜色（椭圆内部设置为黄色）。清单 11.6 显示了代码，这是一个 MouseDown 事件的处理程序，我们用它来创建示例。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_633_0.png)

图 11.3：四次对 DrawImage 方法的调用，其中三次启用了透明度

### 清单 11.6：绘制带透明度位图的事件处理程序

```
bool bFirstTime = true;

private void
FormMain_MouseDown(object sender, MouseEventArgs e)
{
    // Get a Graphics object for the form.
    // Graphics g = CreateGraphics();

    // Create a bitmap and a Graphics object for the bitmap.
    Bitmap bmpNew = new Bitmap(100, 100);
    Graphics gbmp = Graphics.FromImage(bmpNew);

    // Clear the bitmap background.
    gbmp.Clear(Color.LightGray);

    // Create some drawing objects.
    Pen penBlack = new Pen(Color.Black);
    Brush brBlack = new SolidBrush(Color.Black);
    Brush brYellow = new SolidBrush(Color.Yellow);

    // Draw onto the bitmap.
    gbmp.FillEllipse(brYellow, 0, 0, 98, 98);
    gbmp.DrawEllipse(penBlack, 0, 0, 98, 98);
    gbmp.DrawString("At " + e.X.ToString() + ", " + e.Y.ToString(),
        Font, brBlack, 40, 40);

    // Copy the bitmap to the window at the MouseDown location.
    if (bFirstTime)
    {
        // Copy without transparency.
        g.DrawImage(bmpNew, e.X, e.Y);
        bFirstTime = false;
    }
    else
    {
        // Copy the bitmap using transparency.
        Rectangle rectDest = new Rectangle(e.X, e.Y, 100, 100);
        ImageAttributes imgatt = new ImageAttributes();
        imgatt.SetColorKey(Color.LightGray, Color.LightGray);
        g.DrawImage(bmpNew, rectDest, 0, 0, 99, 99,
            GraphicsUnit.Pixel, imgatt);
    }

    // Clean up when we are done.
    g.Dispose();
    gbmp.Dispose();
    bmpNew.Dispose();
}
```

## 11.3.5 示例程序：ShowBitmap

我们的位图绘制示例程序展示了我们一直在讨论的几种位图特性。该程序可以打开文件并创建位图。支持多种格式，包括标准 Windows DIB (.bmp) 文件以及一些压缩图像文件格式，例如 GIF (.gif) 文件、JPEG (.jpg) 文件和 PNG (.png) 文件。图 11.4 显示了 ShowBitmap 程序，其中包含 Chandler（The Paul Yao Company 办公室的比格犬）的 JPEG 图像。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_635_0.png)

图 11.4：ShowBitmap 显示缩放至 50% 的 JPEG 文件

![](img/bf92d391bea708e23aaa0fb3cdafba5b_635_1.png)

图 11.5：ShowBitmap 显示来自资源的位图

Paul Yao Company)。此图像按 50% 缩放绘制，该效果通过选择适当的 DrawImage 方法版本实现。我们的示例程序包含一组作为嵌入资源绑定到程序文件的位图文件（请参阅清单 11.7）。与所有类型的资源一样，资源数据在我们显式加载资源之前不会加载到内存中。在此程序中，当用户在程序的资源菜单上选择一个项目时，我们会加载资源。图 11.5 显示了从标识为 ShowBitmap.CUP.BMP 的资源中读取的位图资源，按其原始大小的 400% 绘制。

### 清单 11.7：ShowBitmap.cs 的源代码

```
using System.Reflection; // Needed for Assembly
using System.IO; // Needed for Stream
using System.Drawing.Imaging; // Needed for ImageAttributes
// ...
private Bitmap bmpDraw;
bool bFirstTime = true;
bool bResource = false;
string strResName;
// Draw a bitmap using transparency where the MouseDown
// event is received.
private void
FormMain_MouseDown(object sender, MouseEventArgs e)
{
#if false
CreateAndDraw(e.X, e.Y);
#endif
// Get a Graphics object for the form.
Graphics g = CreateGraphics();
// Create a bitmap and a Graphics object for the bitmap.
Bitmap bmpNew = new Bitmap(100, 100);
Graphics gbmp = Graphics.FromImage(bmpNew);
// Clear the bitmap background.
gbmp.Clear(Color.LightGray);
// Create some drawing objects.
Pen penBlack = new Pen(Color.Black);
Brush brBlack = new SolidBrush(Color.Black);
Brush brYellow = new SolidBrush(Color.Yellow);
// Draw onto the bitmap.
gbmp.FillEllipse(brYellow, 0, 0, 98, 98);
gbmp.DrawEllipse(penBlack, 0, 0, 98, 98);
gbmp.DrawString("At " + e.X.ToString() + ", " + e.Y.ToString(),
    Font, brBlack, 40, 40);

// Copy the bitmap to the window at the MouseDown location.
if (bFirstTime)
{
    // Copy without transparency.
    g.DrawImage(bmpNew, e.X, e.Y);
    bFirstTime = false;
}
else
{
    // Copy the bitmap using transparency.
    Rectangle rectDest = new Rectangle(e.X, e.Y, 100, 100);
    ImageAttributes imgatt = new ImageAttributes();
    imgatt.SetColorKey(Color.LightGray, Color.LightGray);
    g.DrawImage(bmpNew, rectDest, 0, 0, 99, 99,
        GraphicsUnit.Pixel, imgatt);
}

// Clean up when we are done.
g.Dispose();
gbmp.Dispose();
bmpNew.Dispose();
}

private void FormMain_Paint(object sender, PaintEventArgs e)
{
    Graphics g = e.Graphics;
    float sinX = 10.0F;
    float sinY = 10.0F;
    SizeF szfText = g.MeasureString("X", Font);
    float cyLine = szfText.Height;

    Brush brText = new SolidBrush(SystemColors.WindowText);
    if (bmpDraw != null)
    {
        if (bResource)
        {
            g.DrawString("Resource: " + strResName,
                Font, brText, sinX, sinY);
        }
        else
        {
            g.DrawString("File: " + dlgFileOpen.FileName,
                Font, brText, sinX, sinY);
        }
    sinY += cyLine;

    g.DrawString("Bitmap Height = " + bmpDraw.Height,
```

