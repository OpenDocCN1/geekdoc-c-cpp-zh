

button1.Text = "Draw Line";
lineThere = false;
}
}

应用这些更改后运行应用程序。尝试绘制和清除线条。图形应该是持久的，这意味着线条在应该存在时会存在，不应该存在时不会存在。这个小图形示例的最后一个版本保存在 LearnVCS/VCS Code/Class 8 文件夹的 GraphicsDemo 文件夹中。

因此，要使用持久图形，你需要做一些工作。完成该工作后，请确保你确实拥有持久图形。执行类似于我们在此示例中进行的检查。Visual C# 环境使这些检查变得非常容易。更改并立即查看这些更改的效果非常简单。需要检查的一个特定位置是确保图形对象的初始加载显示正确。有时，Paint 事件在首次调用时会导致错误结果。

而且，虽然在 Visual C# 应用程序中包含 Paint 事件需要额外编码，但它也有将所有图形操作集中在一个方法中的优势。这通常有助于简化代码修改和维护的任务。我发现，持久图形问题让我更深入地审视自己的代码。最终，我编写出更好的代码。我相信你会发现你的应用程序也是如此。

## 示例 8-6

## 绘制线条

- 启动一个新应用程序。在此应用程序中，我们将使用 DrawLine 在面板控件中绘制随机线段。向窗体添加一个面板控件和两个按钮控件。窗体应如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_818_0.png)

- 设置以下属性：

Form1:

| 属性 | 值 |
|------|-----|
| Name | frmLine |
| FormBorderStyle | SingleFixed |
| StartPosition | CenterScreen |
| Text | 绘制线条 |

panel1:

| 属性 | 值 |
|------|-----|
| Name | pnlDraw |
| BackColor | 白色 |
| BorderStyle | Fixed3D |

button1:

| 属性 | 值 |
|------|-----|
| Name | btnDraw |
| Text | &绘制线条 |

button2:

| 属性 | 值 |
|------|-----|
| Name | btnClear |
| Text | &清除线条 |

完成后，我的窗体如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_819_0.png)

- 我们定义一个 EndPoint 类（EndPoint.cs）来跟踪绘制的每个线段：

```csharp
class Endpoint
{
    public int X;
    public int Y;
}
```

- 返回窗体代码窗口。窗体级作用域声明：int numberPoints = 0;

```csharp
const int maxPoints = 50;
Random myRandom = new Random();
Endpoint[] LineEnds = new Endpoint[maxPoints];
```

- 在 btnDraw Click 事件方法中使用此代码：private void btnDraw_Click(object sender, EventArgs e)

```csharp
{
    // add new random point to line array and redraw
    // create two points first time through
    do
    {
        LineEnds[numberPoints] = new Endpoint();
        LineEnds[numberPoints].X = myRandom.Next(pnlDraw.ClientSize.Width);
        LineEnds[numberPoints].Y = myRandom.Next(pnlDraw.ClientSize.Height);
        numberPoints += 1;
    }
    while (numberPoints < 2);
    pnlDraw_Paint(null, null);
    // no more clicks if maxpoints exceeded
    if (numberPoints == maxPoints)
    {
        btnDraw.Enabled = false;
    }
}
```

每次单击按钮，都会向数组中添加一个新点以进行绘制。

- 在 btnClear Click 事件中使用此代码——这将清除图形对象并允许绘制新线段：private void btnClear_Click(object sender, EventArgs e)

```csharp
{
 // clear region
 numberPoints = 0;
 btnDraw.Enabled = true;
 pnlDraw_Paint(null, null);
}
```

- 在 pnlDraw Paint 事件中使用此代码。此代码绘制由 X 和 Y 数组定义的线段：private void pnlDraw_Paint(object sender, PaintEventArgs e)

```csharp
// create graphics object and connect points in x, y arrays
Graphics myGraphics;
Pen myPen;
myGraphics = pnlDraw.CreateGraphics();
myPen = new Pen(Color.Blue, 3);
if (numberPoints != 0)
{
    for (int i = 1; i < numberPoints; i++)
    {
        myGraphics.DrawLine(myPen, LineEnds[i - 1].X, LineEnds[i - 1].Y, LineEnds[i].X, LineEnds[i].Y);
    }
}
else
{
    myGraphics.Clear(pnlDraw.BackColor);
}
myPen.Dispose();
myGraphics.Dispose();
```

- 保存并运行应用程序（保存在 LearnVCS/VCS Code\Class 8 文件夹的 Example 8-6 文件夹中）。尝试绘制（多次单击“绘制线条”）和清除随机线段。请注意，图形是持久的。尝试遮挡窗体以证明这一点。这是我绘制的一些线段：

## 绘制线条

![](img/da3db8c23c9184c7b36b2733f0aad18a_821_0.png)

## 矩形结构

我们现在开始研究二维图形方法。这些方法包括绘制矩形、椭圆和扇形的方法。这些方法中的每一个都在图形对象中使用边界矩形来指定绘图区域。此矩形由 Rectangle 结构（来自 Drawing 命名空间）指定。结构类似于对象；它具有属性和方法。结构与对象之间的一个区别是，你不需要释放创建的任何结构。

### 矩形结构属性：

| 属性 | 描述 |
|------|-----|
| Bottom | 获取矩形右下角的 y 坐标 |
| Height | 获取或设置矩形的宽度 |
| Left | 获取矩形左上角的 x 坐标 |
| Right | 获取矩形右下角的 x 坐标 |
| Top | 获取矩形左上角的 y 坐标 |
| Width | 获取或设置矩形的高度 |
| X | 获取或设置矩形左上角的 x 坐标 |
| Y | 获取或设置矩形左上角的 y 坐标 |

所有相对测量值（Bottom、Left、Right、Top、X、Y）都相对于图形对象。

![](img/da3db8c23c9184c7b36b2733f0aad18a_824_0.png)

图示显示了所有内容：

仅可在运行时更改 X、Y、Width 和 Height。

创建矩形结构包含两个步骤。我们首先使用标准语句在 Drawing 命名空间中声明结构：Rectangle myRectangle;

此语句的位置取决于作用域。若要实现方法级作用域，请将其放在方法中。若要实现窗体级作用域，请将其与其他窗体级声明放在一起。声明后，使用 Rectangle 构造函数创建结构：myRectangle = new Rectangle(left, top, width, height);

其中 left、top、width 和 height 是所需的整数测量值（以像素为单位）。

你可以在代码中通过更改任意四个属性来移动和调整矩形大小：

```csharp
myRectangle.X = newX;
myRectangle.Y = newY;
myRectangle.Width = newWidth;
myRectangle.Height = newHeight;
```

其中 newX、newY、newWidth 和 newHeight 表示相应属性的新值。

## DrawRectangle 方法

DrawRectangle 方法将在图形对象中的矩形结构内绘制矩形。要绘制矩形，你首先需要创建图形对象。然后使用刚刚定义的构造函数创建矩形结构。假设你已创建名为 myGraphics 的图形对象和名为 myRectangle 的矩形结构，则使用笔对象 myPen 绘制矩形的语法是：

```csharp
myGraphics.DrawRectangle(myPen, myRectangle);
```

使用线宽为 1 的黑色笔（Pens.Black），绘制占据窗体承载图形对象客户区 80% 宽度和高度的矩形的代码是：

```csharp
Graphics myGraphics;
Rectangle myRectangle;
myGraphics = this.CreateGraphics();
int left = (int)(0.1 * this.ClientSize.Width);
int top = (int)(0.1 * this.ClientSize.Height);
int width = (int)(0.8 * this.ClientSize.Width);
int height = (int)(0.8 * this.ClientSize.Height);
myRectangle = new Rectangle(left, top, width, height);
myGraphics.DrawRectangle(Pens.Black, myRectangle);
myGraphics.Dispose();
```

此代码生成以下矩形：

![](img/da3db8c23c9184c7b36b2733f0aad18a_828_0.png)

