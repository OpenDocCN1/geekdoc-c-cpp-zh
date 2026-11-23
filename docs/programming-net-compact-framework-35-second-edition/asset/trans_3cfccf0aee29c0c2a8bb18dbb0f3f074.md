

```csharp
gBmp.DrawString("At " + e.X.ToString() + ", " + e.Y.ToString(),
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
gBmp.Dispose();
bmpNew.Dispose();
}
```

```csharp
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
            Font, brText, sinX, sinY);
        sinY += cyLine;
        g.DrawString("Bitmap Width = " + bmpDraw.Width,
            Font, brText, sinX, sinY);
        sinY += cyLine;
        if (mitemScale100.Checked)
        {
            g.DrawImage(bmpDraw, (int)sinX, (int)sinY);
        }
        else
        {
            Rectangle rectSrc = new Rectangle(0, 0,
                bmpDraw.Width, bmpDraw.Height);
            int xScaled = 0;
            int yScaled = 0;
            if (mitemScale50.Checked)
            {
                xScaled = bmpDraw.Width / 2;
                yScaled = bmpDraw.Height / 2;
            }
            else if (mitemScale200.Checked)
            {
                xScaled = bmpDraw.Width * 2;
                yScaled = bmpDraw.Height * 2;
            }
            else if (mitemScale400.Checked)
            {
                xScaled = bmpDraw.Width * 4;
                yScaled = bmpDraw.Height * 4;
            }
            Rectangle rectDest = new Rectangle((int)sinX,
                (int)sinY, xScaled, yScaled);
            g.DrawImage(bmpDraw, rectDest, rectSrc,
                GraphicsUnit.Pixel);
        }
    }
    else
    {
        g.DrawString("File: None", Font, brText, sinX, sinY);
    }
}
```

```csharp
private void mitemFileOpen_Click(object sender, EventArgs e)
{
    dlgFileOpen.Filter = "Bitmap (*.bmp)|*.bmp|" +
        "Picture (*.jpg)|*.jpg|" +
        "PNG Files (*.png)|*.png|" +
        "TIF files (*.tif)|*.tif|" +
        "GIF Files (*.gif)|*.gif |" +
        "All Files (*.*)|*.*";

    if (dlgFileOpen.ShowDialog() == DialogResult.OK)
    {
        Bitmap bmpNew = null;
        try
        {
            bmpNew = new Bitmap(dlgFileOpen.FileName);
            bResource = false;
        }
        catch
        {
            MessageBox.Show("Cannot create bitmap from " +
                "File: " + dlgFileOpen.FileName);
            return;
        }

        DisposeBitmap(ref bmpDraw);
        bmpDraw = bmpNew;
        Invalidate();
    }
}
```

```csharp
private void mitemScale_Click(object sender, EventArgs e)
{
    // Clear the checkmark on related items.
    mitemScale50.Checked = false;
    mitemScale100.Checked = false;
    mitemScale200.Checked = false;
    mitemScale400.Checked = false;

    // Set the checkmark on selected menu item.
    ((MenuItem)sender).Checked = true;

    // Request paint to redraw bitmap.
    Invalidate();
}
```

```csharp
private void mitemResourceCup_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("CUP.BMP");
    Invalidate();
}

private void mitemResourceBell_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("BELL.BMP");
    Invalidate();
}

private void mitemResourceSpade_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("SPADE.BMP");
    Invalidate();
}

private void mitemResourceHeart_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("HEART.BMP");
    Invalidate();
}

private void mitemResourceDiamond_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("DIAMOND.BMP");
    Invalidate();
}

private void mitemResourceClub_Click(object sender, EventArgs e)
{
    DisposeBitmap(ref bmpDraw);
    bmpDraw = LoadBitmapResource("CLUB.BMP");
    Invalidate();
}

private Bitmap LoadBitmapResource(string strName)
{
    Assembly assembly = Assembly.GetExecutingAssembly();
    String strRes = "ShowBitmap." + strName;
    Stream stream = assembly.GetManifestResourceStream(strRes);
    Bitmap bmp = null;
    try
    {
        bmp = new Bitmap(stream);
        strResName = strRes;
        bResource = true;
    }
    catch
    {
        stream.Close();
        return bmp;
    }
    return bmp;
}
```

```csharp
private void DisposeBitmap(ref Bitmap bmp)
{
    if (bmp != null)
    {
        bmp.Dispose();
    }
    bmp = null;
}
```

```csharp
// Simplest possible bitmap: Create a bitmap, clear the
// bitmap background, draw the bitmap to the display screen.
private void CreateAndDraw(int x, int y)
{
    // Create a bitmap and a Graphics object for the bitmap.
    Bitmap bmpNew = new Bitmap(100,100);
    Graphics gbmp = Graphics.FromImage(bmpNew);

    // Clear the bitmap background.
    gbmp.Clear(Color.LightGray);

    // Get a Graphics object for the form.
    Graphics g = CreateGraphics();

    // Copy the bitmap to the window at (x,y) location.
    g.DrawImage(bmpNew, x, y);

    // Clean up when we are done.
    g.Dispose();
    gbmp.Dispose();
    bmpNew.Dispose();
}
```

## 11.4 矢量图形

.NET Compact Framework 中可用的矢量绘制方法在表 11.11 中进行了总结（该表此前在本章中作为表 11.4 出现，此处为方便起见再次列出）。如表所示，某些图形是用笔绘制的，笔是用于绘制线条的绘图对象。该

## TABLE 11.11: System.Drawing.Graphics 矢量绘制方法

| 方法 | 注释 |
|---|---|
| DrawEllipse | 使用笔绘制椭圆的轮廓 |
| DrawLine | 使用笔绘制直线 |
| DrawPolygon | 使用笔绘制多边形的轮廓 |
| DrawRectangle | 使用笔绘制矩形的轮廓 |
| FillEllipse | 使用画笔填充椭圆的内部 |
| FillPolygon | 使用画笔填充多边形的内部 |
| FillRectangle | 使用画笔填充矩形的内部 |

.NET Compact Framework 仅支持宽度为 1 像素的笔（除非程序员深入到本机 GDI 绘制支持）。表中的其他图形是使用画笔绘制的。我们在本章前面讨论了创建画笔的三种方法。在此矢量图形讨论中，我们将介绍笔的创建。

名称以 Draw 开头的矢量方法是那些使用笔绘制线条或一组连线的方法。例如，对 DrawRectangle 方法的调用会绘制矩形的轮廓而不触及线条内部的区域。如果将蓝色笔传递给 DrawRectangle 方法，结果是用蓝色线条绘制的矩形轮廓。.NET Compact Framework 支持四种线条绘制方法。

另一方面，名称以 Fill 开头的矢量方法使用画笔填充线条所围成的区域。例如，如果将红色画笔传递给 FillRectangle 方法，结果是一个实心红色矩形。.NET Compact Framework 中有三种这样的方法，用于绘制椭圆、多边形和矩形。

Draw 和 Fill 方法相辅相成。例如，您可以将红色画笔传递给 FillRectangle 方法，并将蓝色笔传递给 DrawRectangle 方法，使用与绘制红色填充矩形时相同的坐标。结果将是一个双色矩形，带有蓝色边框和红色内部。这种双色图形在 Windows API 中原生可用。然而，显然很少有程序需要绘制双色矢量图形。毫无疑问，这是促成 .NET Framework 和 .NET Compact Framework 中矢量绘制设计的一个因素。

