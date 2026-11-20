

## 画刷对象

我们刚才绘制的矩形相当单调。如果能用颜色和/或图案填充它就好了。在 Visual C# 中，区域填充是通过画刷对象完成的。与笔对象类似，画刷就像你用来绘画的画笔一样——只需选择一种颜色。你可以使用 Visual C# 内置的画刷，也可以创建自己的画刷。在本章中，我们只讨论纯色画刷。高级画刷效果将在第 9 章中学习。

在大多数情况下，Visual C# 内置的画刷对象就足够了。Brushes 类提供使用我们之前见过的 141 种内置颜色名称之一进行绘制的画刷对象。引用此类画刷的语法是：Brushes.ColorName

要创建自己的画刷对象（来自 Drawing 命名空间），首先使用以下语句声明画刷：Brush myBrush;

然后使用 SolidBrush 构造函数创建纯色画刷：myBrush = new SolidBrush(color);

其中 color 是新画刷将用于绘制的颜色。此颜色参数可以是内置颜色之一，也可以是使用 FromArgb 函数生成的颜色。

创建后，你可以随时使用画刷对象的 Color 属性更改画刷的颜色。语法是：myBrush.Color = newColor;

其中 newColor 是新指定的颜色。

使用画刷对象完成绘制后，应使用 Dispose 方法将其释放：myBrush.Dispose();

## FillRectangle 方法

FillRectangle 方法将在图形对象中的矩形结构内绘制一个填充的矩形。要填充矩形，你首先创建图形对象。然后使用矩形构造函数创建矩形结构。假设你已创建名为 myGraphics 的图形对象和名为 myRectangle 的矩形结构，使用画刷对象 myBrush 填充矩形的语法是：myGraphics.FillRectangle(myBrush, myRectangle);

使用红色纯色画刷（Brushes.Red），填充占窗体承载图形对象客户区宽度和高度 80% 的矩形的代码是：Graphics myGraphics;

```
Rectangle myRectangle;
myGraphics = this.CreateGraphics();
int left = (int) (0.1 * this.ClientSize.Width);
int top = (int) (0.1 * this.ClientSize.Height);
int width = (int) (0.8 * this.ClientSize.Width);
int height = (int) (0.8 * this.ClientSize.Height);
myRectangle = new Rectangle(left, top, width, height);
myGraphics.FillRectangle(Brushes.Red, myRectangle);
myGraphics.Dispose();
```

这段代码生成的矩形如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_834_0.png)

请注意，FillRectangle 方法会用选定的颜色填充整个区域。如果你之前使用 DrawRectangle 形成了边框区域，填充操作会覆盖掉该边框。如果你想要一个带边框的填充区域，请先执行填充操作，再执行绘制操作。

## DrawEllipse 方法

在 Visual C# 中，可以使用与矩形方法几乎相同的方法绘制椭圆。DrawEllipse 方法将在图形对象中的矩形结构内绘制一个椭圆。要绘制椭圆，你首先创建图形对象。然后使用构造函数创建矩形结构。假设你已创建名为 myGraphics 的图形对象和名为 myRectangle 的矩形结构，使用笔对象 myPen 绘制椭圆的语法是：myGraphics.DrawEllipse(myPen, myRectangle);

使用线宽为 1 的黑色笔（Pens.Black），绘制占窗体承载图形对象客户区宽度和高度 80% 的椭圆的代码是：Graphics myGraphics;

```
Rectangle myRectangle;
myGraphics = this.CreateGraphics();
int left = (int) (0.1 * this.ClientSize.Width);
int top = (int) (0.1 * this.ClientSize.Height);
int width = (int) (0.8 * this.ClientSize.Width);
int height = (int) (0.8 * this.ClientSize.Height);
myRectangle = new Rectangle(left, top, width, height);
myGraphics.DrawEllipse(Pens.Black, myRectangle);
myGraphics.Dispose();
```

这段代码生成的椭圆如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_837_0.png)

## FillEllipse 方法

FillEllipse 方法将在 **图形对象** 中的 **矩形结构** 内绘制一个填充的椭圆。要填充椭圆，你首先创建图形对象。然后创建矩形结构。假设你已创建名为 `myGraphics` 的图形对象和名为 `myRectangle` 的矩形结构，使用画刷对象 `myBrush` 填充椭圆的语法是：`myGraphics.FillEllipse(myBrush, myRectangle);`

使用绿色纯色画刷（Brushes.Green），填充占窗体承载图形对象客户区宽度和高度 80% 的椭圆的代码是：`Graphics myGraphics;`

```
Rectangle myRectangle;
myGraphics = this.CreateGraphics();
int left = (int)(0.1 * this.ClientSize.Width);
int top = (int)(0.1 * this.ClientSize.Height);
int width = (int)(0.8 * this.ClientSize.Width);
int height = (int)(0.8 * this.ClientSize.Height);
myRectangle = new Rectangle(left, top, width, height);
myGraphics.FillEllipse(Brushes.Green, myRectangle);
myGraphics.Dispose();
```

这段代码生成的椭圆如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_840_0.png)

与矩形方法类似，请注意填充操作会擦除绘制操作后可能存在的任何边框。对于带边框的填充椭圆，请先执行填充，再执行绘制。

## 绘制矩形和椭圆

- 启动一个新应用程序。在此应用程序中，我们将在面板控件中绘制和填充随机矩形或椭圆。矩形或椭圆将使用随机颜色填充。向窗体添加一个面板控件、两个单选按钮和三个按钮控件。窗体应如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_843_0.png)

- 设置以下属性：

  - **Form1：**
  - Name frmRectangle
  - FormBorderStyle SingleFixed
  - StartPosition CenterScreen
  - Text 绘制矩形

  - **panel1：**
  - Name pnlDraw
  - BackColor White
  - BorderStyle Fixed3D

  - **radioButton1：**
  - Name rdoRectangle
  - Checked True
  - Text &矩形

  - **radioButton2：**
  - Name rdoEllipse
  - Text &椭圆

  - **button1：**
  - Name btnDraw
  - Text &绘制

  - **button2：**
  - Name btnFill
  - Enabled False
  - Text &填充

  - **button3：**
  - Name btnClear
  - Enabled False
  - Text &清除

完成后，我的窗体如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_844_0.png)

- 窗体级作用域声明：
  ```
  Rectangle myRectangle;
  bool isDrawn = false;
  bool isFilled = false;
  int fillRed, fillBlue, fillGreen;
  Random myRandom = new Random();
  ```

- 在 btnDraw 单击事件方法中使用此代码：private void btnDraw_Click(object sender, EventArgs e)
  ```
  {
    // generate new random rectangle structure
    // rectangle is centered, taking up 20 to 90 percent of each dimension
    int w = (int)
    (pnlDraw.ClientSize.Width * (myRandom.Next(71) + 20) / 100);
    int h = (int)
    (pnlDraw.ClientSize.Height * (myRandom.Next(71) + 20) / 100);
    int l = (int) (0.5 *
    (pnlDraw.ClientSize.Width - w));
    int t = (int) (0.5 * (pnlDraw.ClientSize.Height - h));
    myRectangle = new Rectangle(l, t, w, h);
    isDrawn = true;
    isFilled = false;
    btnDraw.Enabled = false;
    btnFill.Enabled = true;
    btnClear.Enabled = true;
    pnlDraw_Paint(null, null);
  }
  ```

这段代码建立一个新的矩形结构，并绘制矩形或椭圆。

- 在 btnFill 单击事件方法中使用此代码：private void btnFill_Click(object sender, EventArgs e)
  ```
  {
    // fill rectangle or ellipse with brush
    isFilled = true;
    btnDraw.Enabled = false;
    // pick colors at random
    fillRed = myRandom.Next(256);
    fillGreen = myRandom.Next(256);
    fillBlue = myRandom.Next(256);
    pnlDraw_Paint(null, null);
  }
  ```

在此处，会随机选择颜色并填充现有的矩形或椭圆。

- 在 btnClear 单击事件中使用此代码——这将清除图形对象并允许绘制另一个矩形或椭圆：private void btnClear_Click(object sender, EventArgs e)
  ```
  {
    // clear region
    isDrawn = false;
    isFilled = false;
    btnDraw.Enabled = true;
    btnFill.Enabled = false;
    btnClear.Enabled = false;
    pnlDraw_Paint(null, null);
  }
  ```

