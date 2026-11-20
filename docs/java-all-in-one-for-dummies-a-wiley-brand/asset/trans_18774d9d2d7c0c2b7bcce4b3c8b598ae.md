

## 为精灵图制作动画

在某些情况下，精灵图可能关联一系列图像。如果精灵图是你游戏世界中走来走去的小人，你可能有几张代表他向左或向右行走，或以小步移动各个阶段的图像。然后你可以将这些图像放入数组，并使用索引变量来跟踪应绘制哪张图像。

无论精灵图长什么样，在 Java 中为其制作动画的基本技术都是相同的：

- 1. 定期重绘绘图组件。
- 2. 每次重绘绘图组件时，为精灵图计算新位置，并在新位置绘制精灵图。

处理此过程步骤 1 有多种方法。最简单的是使用 Timer 类，你在第 III 册的第 5 章中学习过该类。Timer 类允许你创建一个 Timer 对象，该对象以固定间隔生成事件，并允许你设置监听器来处理这些事件。

假设你想创建一个球，让它在组件上移动，从组件左侧开始，一直移动到右侧。以下是使用 Timer 类实现此功能的步骤概要：

- 1. 创建绘制球的组件。
  通常，该组件可以直接扩展 JComponent。
- 2. 在 paint 方法中，重新计算每个动画形状的位置，然后绘制它。
- 3. 创建绘图组件的实例，并将其添加到框架或小应用程序中。
- 4. 创建一个 Timer 对象，以定期间隔调用绘图组件的 repaint 方法。

通常，你将计时器设置为每隔 10 或 20 毫秒运行一次。绘图组件的 repaint 方法会自动调用 paint 方法，该方法将球重新绘制到新位置。

- 5. 要启动动画，请调用 Timer 对象的 start 方法。

## 创建动画小应用程序

听起来足够简单？清单 4-1 展示了几个动画移动球的小应用程序版本中的第一个。图 4-1 显示了该小应用程序在小应用程序查看器中运行时的效果。

![](img/a7a3ea72276c112c1453bb006c12f3e8_894_0.png)

## 清单 4-1：BallRoom 小应用程序

```
import java.applet.*;
import java.awt.*;
import java.awt.swing.*;
import java.awt.geom.*;

public class BallRoom extends JApplet
{
    public static final int WIDTH = 350;
    public static final int HEIGHT = 300;

    private PaintSurface canvas;

    public void init()
    {
        this.setSize(WIDTH, HEIGHT);
        canvas = new PaintSurface();
        this.add(canvas, BorderLayout.CENTER);

        Timer t = new Timer(20,
            e -> {canvas.repaint(); });
        t.start();
    }
}

class PaintSurface extends JComponent
{
    int x_pos = 0;    // the starting X position
    int y_pos = 150;  // the starting Y position
    int d = 20;       // the diameter of the ball

    public void paint(Graphics g)
```

## 清单 4-1（续）

```
{
Graphics2D g2 = (Graphics2D) g;
g2.setRenderingHint(
RenderingHints.KEY_ANTIALIASING,
RenderingHints.VALUE_ANTIALIAS_ON);
x_pos += 1; // move ball right one pixel
Shape ball = new Ellipse2D.Float(
x_pos, y_pos, d, d);
g2.setColor(Color.RED);
g2.fill(ball);
}
```

以下段落描述了该程序的关键部分：

- → 6 BallRoom 类扩展 JApplet 并定义两个名为 WIDTH 和 HEIGHT 的 public static 常量。这些常量用于设置球在其中动画的组件的大小。它还定义一个名为 canvas 的 PaintSurface 变量，该变量用作绘制动画球的画布。

- → 13 启动小应用程序时会调用 init 方法。它设置小应用程序的大小，创建 PaintSurface 类的新实例（球在其中动画），并将该实例添加到小应用程序中。接下来，它创建一个 Timer 对象，该对象每隔 20 毫秒调用 canvas 对象的 paint 方法。

- → 26 PaintSurface 类扩展 JComponent。为该类定义的实例变量定义了动画球的特征：球在组件上的 x 和 y 位置以及球的直径。

- → 32 每当 PaintSurface 组件需要重绘时（每隔 20 毫秒），就会调用 paint 方法。paint 方法首先将图形上下文转换为 Graphics2D 对象并开启抗锯齿。接下来，它通过向 x 位置加 1 来计算球的新位置。然后，它创建一个 Shape 对象，以当前 x_pos 和 y_pos 位置以及 d 变量指定的宽度和高度，将球表示为椭圆。最后，它设置颜色并通过调用 fill 方法绘制球。

## 理解双缓冲

如果你以前研究过动画和游戏编程，可能听说过一种称为双缓冲的技术，它是生成平滑、无闪烁动画所必需的。使用双缓冲时，你不会直接将形状绘制到组件上。相反，你会创建一个名为缓冲区的屏幕外图像对象，并将形状绘制到其中。然后，当所有形状都绘制完成后，你将整个缓冲区图像传输到组件上。

幸运的是，你在 Swing 组件上进行的任何绘图都会自动双缓冲。在 Swing 出现之前，你必须手动执行双缓冲：创建一个 Image 对象，然后创建一个图形上下文，以便可以向 Image 写入内容。然而，使用 Swing 时，你不需要做任何特殊操作即可使用双缓冲。

如果出于某种原因（也许只是想看看它对应用程序动画的改善程度）想要关闭双缓冲，可以通过为正在绘制的组件调用 setDoubleBuffered 方法来实现，如下所示：

```
this.setDoubleBuffered(false);
```

## 让球弹跳

清单 4-1 中所示的程序说明了为精灵图制作动画的程序的基本框架。然而，它动画的球并不有趣：它只是沿直线飞过屏幕，从右侧边缘消失，再也不可见。要使其更有趣，球应该朝不同方向移动，并从组件边缘弹回，以便保持可见。

要让球沿非水平（或垂直）线移动并从墙壁弹回，诀窍是为每个动画周期计算球的新 (x, y) 位置。这个问题至少有两种基本方法：

- 最真实的方法是跟踪球的两个变量：它移动的角度和速度。然后，你可以使用高中三角函数来计算每个周期球的新 (x, y) 位置。如果球碰到边缘之一，你需要计算球的新角度。（你可能需要一些正弦和余弦，也许还需要平方根或对数之类的东西。我不确定；我数学没学好。）

- 更简单的方法是存储两个变量——称为 x_speed 和 y_speed——它们分别表示球在每个动画周期内水平和垂直移动的距离。这种方法要简单得多，因为它不需要比加法更复杂的数学运算。对于每个动画周期，只需将 x_speed 加到 x 位置，将 y_speed 加到 y 位置。如果球碰到左侧或右侧边缘，则对 x_speed 取负以反转球的水平方向；如果球碰到顶部或底部边缘，则对 y_speed 取负以反转球的垂直方向。结果是球从墙壁上相当逼真地弹回。

要为球添加弹跳功能，你需要添加一些实例变量并稍微修改 paint 方法。结果的 PaintSurface 类如清单 4-2 所示。（该类与清单 4-1 中所示的 BallRoom 类配合使用。由于 BallRoom 类未更改，我在此处省略了它，以便你专注于 PaintSurface 类的更改。）

## 清单 4-2：PaintSurface 类的弹跳版本

```
class PaintSurface extends JComponent
{
    int x_pos = 0;
    int y_pos = 0;
    int x_speed = 1;
    int y_speed = 2;
    int d = 20;
    int width = BallRoom.WIDTH;
    int height = BallRoom.HEIGHT;

    public void paint(Graphics g)
    {
        Graphics2D g2 = (Graphics2D)g;
        g2.setRenderingHint(
            RenderingHints.KEY_ANTIALIASING,
            RenderingHints.VALUE_ANTIALIAS_ON);
        if ((x_pos < 0 || x_pos > width - d))
        if (y_pos < 0 || y_pos > height - d)
        y_speed = -y_speed;
        x_pos += x_speed;
        y_pos += y_speed;
        Shape ball = new Ellipse2D.Float(
            x_pos, y_pos, d, d);
        g2.setColor(Color.RED);
        g2.fill(ball);
    }
}
```

以下段落描述了该类的关键元素：

- → 3 对于 PaintSurface 类的此版本，实例变量跟踪球的 x 和 y 位置及速度，以及其直径和绘图表面的高度和宽度。

- → 17 此 if 语句检查球是否碰到左侧墙壁（x 位置小于 0）或右侧墙壁（x 位置大于组件宽度减去球的直径）。因此，x 速度被反转。（你必须在右侧墙壁上考虑球的直径，因为 x 位置指示球左侧的位置，并且你希望球在其右侧碰到右侧墙壁时弹回。）

- → 19 此 if 语句将相同逻辑应用于 y 速度，以查看球是否碰到顶部或底部墙壁。

