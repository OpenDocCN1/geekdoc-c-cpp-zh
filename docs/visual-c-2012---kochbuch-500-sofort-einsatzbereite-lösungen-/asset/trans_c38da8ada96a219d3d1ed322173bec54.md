

new Rectangle(10, 10, 180, 120));
g.DrawRectangle(new Pen(Color.Black), new Rectangle(10, 10, 180, 120));
}
}
}

### 测试

结果如下：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_963_0.png)

> 提示：如果要确定生成的行数和列数，可以使用 MeasureString 方法。

## R307 输出带制表符的文本

对于输出表格等，仍然推荐使用制表符。本示例展示了如何正确使用它们。

### 界面

这里也是仅一个 Windows 窗体。

### 源代码

```
public partial class Form1 : Form
{
    private void Form1_Paint(object sender, PaintEventArgs e)
    {
        Graphics g = e.Graphics;
    }
    Schrift erzeugen:
    Font myFont = new Font("Arial", 12, FontStyle.Bold);
```

创建带制表符的数组并将其存储到 StringFormat 中：

```
StringFormat sFormat = new StringFormat();
sFormat.SetTabStops(2, new float[] { 75, 190 });
```

生成标题：

```
string s = "\t" + Math.Sin(i) + "\t" + Math.Cos(i);
g.DrawString(s, myFont, Brushes.Black,
new RectangleF(10, 0, this.Width, 120), sFormat);
```

输出十行：

```
for (int i = 0; i < 10; i++)
{
 s = i.ToString() + "\t" + Math.Sin(i).ToString() + "\t" +
 Math.Cos(i).ToString();
 g.DrawString(s, myFont, Brushes.Black,
 new RectangleF(10, i*15 + 5, this.Width, 120), sFormat);
}
}
```

### 测试

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_964_0.png)

## R308 获取已安装的字体

在应用程序中大量使用各种字体之前，应检查这些字体是否已在用户处安装。本示例列出所有已安装的字体，并可选地显示一个示例。

### 界面

一个 Windows 窗体、一个 ListBox 和一个 PictureBox（参见运行时视图）。

### 源代码

```
using System.Drawing.Text;

public partial class Form1 : Form
{
    InstalledFontCollection ifc = new InstalledFontCollection();

    ListBox füllen:
    private void Form1_Load(object sender, EventArgs e)
    {
        foreach (FontFamily ff in ifc.Families)
        {
            listBox1.Items.Add(ff.Name);
        }
    }

    Den selektierten Font darstellen:
    private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
    {
        Font f = new Font(listBox1.SelectedItem.ToString(), 30, FontStyle.Bold);
        Graphics g = pictureBox1.CreateGraphics();
        g.Clear(Color.White);
        g.DrawString(listBox1.SelectedItem.ToString(), f, Brushes.Black, new PointF(10, 5));
    }
}
```

### 测试

启动后列表已填充，单击条目时将显示相应的字体：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_965_0.png)

## R309 设置 JPEG 压缩

也许你也曾感到困扰，虽然可以轻松以 JPEG 格式保存图片，但起初似乎没有设置压缩率的选项。

### 示例：以 JPEG 格式保存图形

```
pictureBox1.Image.Save("Bild.jpg", ImageFormat.jpeg);
```

仔细查看的人会在 Save 方法的众多重载中找到适合我们任务的候选项：

### 语法：Image.Save (String, ImageCodecInfo, EncoderParameters);

本示例说明了操作过程。

### 界面

一个 Windows 窗体、一个 PictureBox、一个 Combobox 和一个 Button 即可（参见运行时视图）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_966_0.png)

### 源代码

```
using System.Drawing.Imaging;

public partial class Form1 : Form
{
    private void button1_Click(object sender, EventArgs e)
    {
```

由于架构通用，使用起来并不完全简单。首先，我们必须从可能的编码器列表中确定 JPEG 编码器：

```
ImageCodecInfo myImageCodecInfo = null;
foreach (ImageCodecInfo codec in ImageCodecInfo.GetImageEncoders())
    if (codec.MimeType == "image/jpeg") myImageCodecInfo = codec;
EncoderParameters myParameter = new EncoderParameters();
```

设置参数：

```
myParameter.Param[0] = new EncoderParameter(System.Drawing.Imaging.Encoder.Quality,
    comboBox1.SelectedIndex * 25 + 25);
```

最后，我们使用编码器和参数保存 JPEG 图形：

```
pictureBox1.Image.Save("Bild.jpg", myImageCodecInfo, myParameter);
    }
}
```

### 测试

下图显示了 25% 质量（明显伪影，几乎无细节）与 75% 质量（两幅图均大幅放大）的对比。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_967_0.png)

## R310 遮罩图形

对于图形动画的播放，通常不需要矩形对象（精灵），而是需要已抠图的图形，即背景透明。

有两种方法可供选择：

- 你使用 GIF 或 PNG 格式，并在此处（在绘图程序中）定义透明背景。使用 GDI+ 读取此类文件时，输出时也会考虑透明度。

- 你使用定义的颜色（例如紫色）填充背景，并在运行时才释放图形。

> 提示：请使用无损压缩格式（GIF、PNG、BMP），否则压缩伪影会导致遮罩模糊不清。

- 变体 1 与使用 DrawImage 等的正常播放无不同，因此我们不再赘述。

- 变体 2 需要一些前期准备工作。

### 示例：已抠图的图形，背景填充了紫色

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_968_0.png)

### 界面

一个 Windows 窗体，其中显示任意背景图形（BackgroundImage），以及两个按钮。

将带有定义透明度的图形和带有抠图背景的图形分别作为资源添加到项目中（项目 | 属性）。

### 源代码

```
public partial class Form1 : Form
{

```

在程序本身中，我们首先加载图形，然后可以使用 MakeTransparent 方法移除“背景”。为此，我们读取其中一个紫色像素的颜色：

```
private void button1_Click(object sender, EventArgs e)
{
    Bitmap bmp1 = Properties.Resources._2;
    Graphics g = this.CreateGraphics();
    bmp1.MakeTransparent(bmp1.GetPixel(2, 2));
```

### 图形输出：

```
g.DrawImage(bmp1, 150, 80);
g.Dispose();
}
```

带透明背景的变体：

```
private void button2_Click(object sender, EventArgs e)
{
    Bitmap bmp1 = Properties.Resources._1;
    Graphics g = this.CreateGraphics();
    g.DrawImage(bmp1, 110, 80);
    g.Dispose();
}
```

### 测试

在背景图形上叠加图像：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_969_0.png)

## R311 控制图形的透明度

若要淡入或淡出图像，无需另起炉灶。GDI+ 提供了内置功能，可通过所谓的 Alpha 通道控制透明度（在前一个示例中，背景的透明度设置为 100%）。

### 界面

一个 Windows 窗体、一个 TrackBar 以及作为资源嵌入的图形。将 TrackBar 的最大值设置为 100。

### 源代码

```
using System.Drawing.Imaging;

public partial class Form1 : Form
{
    private Bitmap bmp;
    public Form1()
    {
        InitializeComponent();
    }

    Das Flackern unterbinden:
    SetStyle(ControlStyles.UserPaint, true);
    SetStyle(ControlStyles.AllPaintingInWmPaint, true);
    SetStyle(ControlStyles.DoubleBuffer, true);

    Bild aus den Ressourcen laden:
    bmp = GDI_Samples.Properties.Resources._80080003558;

    Das Bild zeichnen:
    protected override void OnPaint(PaintEventArgs e)
    {
    }

    Der Bitmap werden neue Attribute (eine ColorMatrix) zugewiesen:
    ImageAttributes iattr = new ImageAttributes();
    ColorMatrix m = new ColorMatrix();

    Hier wird die Transparenz festgelegt:
    m.Matrix33 = trackBar1.Value / 100f;
    iattr.SetColorMatrix(m);

    Leider ist die benötigte Überladung der DrawImage-Methode etwas umfangreich:
    e.Graphics.DrawImage(bmp, new Rectangle(0, 0, bmp.Width, bmp.Height), 0, 0,
    bmp.Width, bmp.Height, GraphicsUnit.Pixel, iattr);
    }

    Zu guter Letzt müssen wir noch die Bildaktualisierung erzwingen:
    private void trackBar1_Scroll(object sender, EventArgs e)
    {
        this.Invalidate();
    }
}
```

