

作为使用属性页浏览文件的替代方法，您可以在将 Windows Media Player 添加到窗体时创建的对象上直接分配文件。该对象的默认名称是 axWindowsMediaPlayer1。如果您不更改此对象的 Name 属性，则分配名为 business.mid 的文件的语句可能是：

```
axWindowsMediaPlayer1.URL = "C:\\C#\\Chapter.16\\business.mid";
```

当然，您的路径可能不同。您可能会从属性名称 URL 推断，也可以将 Web 地址分配给该属性。

## 两真一假：向应用程序添加 Windows Media Player

- 1. C# 程序可以在 iPod 等专用设备上播放音频片段，但不能在大多数个人计算机上播放。
- 2. 您可以使用 Windows Media Player 检索和播放使用各种声音格式的声音文件，包括 wav 和 midi。
- 3. Windows Media Player 控件可以从 IDE 的工具箱中检索；如果不存在，您可以添加它。

## 亲自动手

## 创建包含颜色和形状的窗体

在接下来的步骤中，您将使用两种不同的形状创建一个显示各种颜色的窗体。在创建程序时，您将操作屏幕图形的 x 坐标和 y 坐标。输出将让您了解可以在 C# 程序中创建的各种颜色。

要创建包含颜色和形状的窗体：

- 1. 在文本编辑器中打开一个新文件，并输入从 Form 派生的 ColorsAndShapes 类所需的前几条语句：

```
using System;
using System.Windows.Forms;
using System.Drawing;
public class ColorsAndShapes : Form
{
```

- 2. 声明类将使用的变量和常量，包括定义每个新列或行开始时 x 坐标和 y 坐标增加量的常量 (INC)、窗体的宽度和高度 (FRAMEWIDTH 和 FRAMEHEIGHT)、将绘制形状的最大 x 坐标 (MAXDRAW)，以及定义绘图形状和用于绘制它们的画笔的变量。

```
const int INC = 30;
const int FRAMEWIDTH = 440;
const int FRAMEHEIGHT = FRAMEWIDTH + 150;
const int MAXDRAW = FRAMEWIDTH - INC * 2;
Rectangle rec = new Rectangle(0, 0, 20, 20);
SolidBrush brush = new SolidBrush(Color.Black);
```

- 3. 创建类构造函数，用于设置窗体的大小：

```
public ColorsAndShapes()
{
    this.Size = new System.Drawing.Size(FRAMEWIDTH, FRAMEHEIGHT);
}
```

- 4. 开始重写父类版本的 OnPaint() 方法，声明将保存颜色红、绿、蓝分量的整数。添加常量以指示每个连续图像中每个红、绿、蓝分量的增加量。值 60 是任意选择的，仅将红、绿、蓝值增加 1 或 2 会创建太多颜色，其中许多颜色彼此无法区分。

```
protected override void OnPaint(PaintEventArgs e)
{
    int r, g, b;
    const int STEP = 60;
    const int LIMIT = 255;
    Graphics gr = e.Graphics;
```

- 5. 使用三个嵌套循环继续 OnPaint() 方法，分别更改将应用于颜色的红、绿、蓝分量。使用 FromArgb() 方法设置颜色，并将其分配给画笔对象。绘制一个圆，增加绘图的 x 坐标，绘制一个正方形，并再次增加 x 坐标。如果 x 坐标接近行尾，则将 x 坐标重新设置为 0 并增加 y 坐标以开始新行。为方法添加右花括号。

```
for(r = 0; r <= LIMIT; r += STEP)
for(g = 0; g <= LIMIT; g += STEP)
{
    for(b = 0; b <= LIMIT; b += STEP)
    {
        Color color = Color.FromArgb(r, g, b);
        brush.Color = color;
        gr.FillEllipse(brush, rec);
        rec.X += INC;
        gr.FillRectangle(brush, rec);
        rec.X += INC;
        if(rec.X >= MAXDRAW)
        {
            rec.X = 0;
            rec.Y += INC;
        }
    }
}
}
```

- 6. 添加显示窗体的 Main() 方法，并为类添加右花括号：

```
public static void Main()
{
    Application.Run(new ColorsAndShapes());
}
}
```

- 7. 将文件另存为 ColorsAndShapes.cs。编译并运行它。图 16-33 显示输出，在您的屏幕上会比在这本双色书中更有趣。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_772_0.png)

图 16-33 ColorsAndShapes 程序的执行

- 8. 通过更改红、绿、蓝颜色值的步进值以及每个循环周期中增加的 x 坐标和 y 坐标的值，来试验该应用程序。

## 创建简单动画

在接下来的步骤中，您将创建一个小矩形在屏幕上移动的简单动画。

要创建带有动画的应用程序：

- 1. 在文本编辑器中打开一个新文件，并输入将显示移动矩形的程序的前几行：

```
using System;
using System.Windows.Forms;
using System.Drawing;
using System.Threading;
public class Traveling : Form
{
```

- 2. 声明程序将使用的常量和变量。time、milliseconds 和 TIMELIMIT 值将控制程序中移动的时序。SIZE、MARKER 和 GAP 常量控制屏幕和矩形的大小以及矩形之间的距离。

```
static Random time = new Random();
static int milliseconds;
const int TIMELIMIT = 50;
const int SIZE = 350;
const int MARKER = 16;
const int GAP = 8;
```

- 3. 添加构造函数以设置窗体的大小和颜色：

```
public Traveling()
{
    this.Size = new System.Drawing.Size(SIZE, SIZE);
    this.BackColor = Color.White;
}
```

- 4. 开始 OnPaint() 方法，声明 x 坐标和 y 坐标的变量，获取 Graphics 对象，并实例化画笔：

```
protected override void OnPaint(PaintEventArgs e)
{
    int x = 0, y = 0;
    Graphics gr = e.Graphics;
    SolidBrush brush = new SolidBrush(Color.Black);
```

- 5. 开始一个嵌套循环。当图像的 y 坐标小于窗体高度时，绘制将继续。当 x 小于窗体宽度时，内层循环将继续。执行将暂停一小段时间，以便观众的眼睛有机会看到图像。如果没有暂停，操作将发生得太快，用户将无法分辨它们。然后，使用白色画笔在窗体的背景颜色中绘制一个小矩形，稍微增加 x 坐标，并在略微新的位置绘制一个相同尺寸的小矩形。因为形状的 x 坐标持续增加，所以形状看起来正在从左向右穿过屏幕移动。

```
while (y <= SIZE)
{
    while(x <= SIZE)
    {
        milliseconds = time.Next(TIMELIMIT);
        Thread.Sleep(milliseconds);
        brush.Color = Color.White;
        gr.FillRectangle(brush, x, y, MARKER, MARKER);
        x += GAP;
        brush.Color = Color.Black;
        gr.FillEllipse(brush, x, y, MARKER, MARKER);
    }
}
```

- 6. 当 x 坐标达到窗体宽度后，增加 y 坐标，以便下一组形状在窗体上略低一些。创建第二个循环，使形状看起来正在从右向左穿过屏幕移动。

```
y += GAP;
while(x >= -GAP)
{
    milliseconds = time.Next(TIMELIMIT);
    Thread.Sleep(milliseconds);
    brush.Color = Color.White;
    gr.FillRectangle(brush, x, y, MARKER, MARKER);
    x -= GAP;
    brush.Color = Color.Black;
    gr.FillEllipse(brush, x, y, MARKER, MARKER);
}
y += GAP;
```

- 7. 为外部 while 循环添加右花括号，并为 OnPaint() 方法添加另一个右花括号。

- 8. 为程序添加 Main() 方法，并为类添加右花括号：

```
public static void Main()
{
    Application.Run(new Traveling());
}
```

- 9. 将文件另存为 Traveling.cs。编译并运行程序。您会看到一个小形状从左向右穿过屏幕移动，向下移动一点，然后从右向左移动。交叉运动将持续进行，直到形状到达窗体底部。关闭窗体。

- 10. 通过增加或减少暂停时间或绘制形状之间的间隙，来试验 Traveling 类。还要更改窗体的背景颜色并观察效果。

