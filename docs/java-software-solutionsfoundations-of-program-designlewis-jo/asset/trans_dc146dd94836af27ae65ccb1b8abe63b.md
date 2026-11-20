

## 使用 Web 执行小应用程序

为了使小应用程序能够通过 Web 传输并由浏览器执行，它必须在超文本标记语言（HTML）文档中被引用。HTML 文档包含指定格式说明并识别文档中要包含的特殊媒体类型的标记。Java 程序被视为一种特定的媒体类型，就像文本、图形和声音一样。

HTML 标记用尖括号括起来。以下是一个小应用程序标记的示例：

```
<applet code="Einstein.class" width="350" height="175">
</applet>
```

该标记规定，存储在文件 Einstein.class 中的字节码应通过网络传输并在想要查看此特定 HTML 文档的机器上执行。小应用程序标记还指示小应用程序的宽度和高度。

还有其他标记可以用于在 HTML 文件中引用小应用程序，包括 <object> 标记和 <embed> 标记。根据万维网联盟（W3C）的规定，<object> 标记实际上是应该使用的标记。但是，浏览器对 <object> 标记的支持不一致。目前，最可靠的解决方案是使用 <applet> 标记。

请注意，小应用程序标记引用的是 Einstein 小应用程序的字节码文件，而不是源代码文件。在小应用程序可以通过 Web 传输之前，必须将其编译为字节码格式。然后，如图 2.11 所示，可以使用 Web 浏览器加载该文档，浏览器将自动解释并执行小应用程序。

![](img/1efaab5d34a978460f04ec9facb45c1a_122_0.png)

图 2.11 Java 翻译和执行过程，包括小应用程序

## 自测问题（答案见附录 N）

- SR 2.42 Java 应用程序和 Java 小应用程序有什么区别？
- SR 2.43 小应用程序的 paint 方法何时被调用？
- SR 2.44 以下 HTML 小应用程序标记有什么问题？请解释。

```
<applet code="DrawHouse.java" width="400" height="300">
</applet>
```

## 2.9 绘制图形

Java 标准类库提供了许多类，让我们能够呈现和操作图形信息。Graphics 类是所有此类处理的基础。

### Graphics 类

Graphics 类定义在 java.awt 包中。它包含各种方法，允许我们绘制图形，包括线条、矩形和椭圆。图 2.12 列出了 Graphics 类的一些基本绘图方法。请注意，这些方法还允许我们绘制圆形和正方形，它们分别是椭圆和矩形的特定类型。我们将在本书后面的适当位置讨论 Graphics 类的其他绘图方法。

> 关键概念
> 大多数图形可以绘制为填充（不透明）或未填充（作为轮廓）。

Graphics 类的方法允许我们指定是否希望图形填充或未填充。未填充的图形仅显示图形的轮廓，其余部分透明（您可以看到任何底层图形）。填充的图形在其边界之间是实心的，并覆盖任何底层图形。

所有这些方法都依赖于本章前面讨论过的 Java 坐标系。请记住，点 (0, 0) 在左上角，因此向右移动时 x 值增大，向下移动时 y 值增大。在可见区域外绘制的任何图形都不会显示。

> 关键概念
> 边界矩形用于定义椭圆等曲线图形的位置和大小。

Graphics 绘图方法中的许多方法都不言自明，但有些需要进一步讨论。例如，由 drawOval 方法绘制的椭圆由左上角的坐标以及指定边界矩形宽度和高度的尺寸来定义。带有曲线的图形，如

| 方法 | 描述 |
|------|------|
| `void drawLine (int x1, int y1, int x2, int y2)` | 从点 (x1, y1) 绘制一条线到点 (x2, y2)。 |
| `void drawRect (int x, int y, int width, int height)` | 绘制一个矩形，左上角为 (x, y)，尺寸为宽度和高度。 |
| `void drawOval (int x, int y, int width, int height)` | 绘制一个椭圆，由左上角为 (x, y)、尺寸为宽度和高度的矩形限定。 |
| `void drawString (String str, int x, int y)` | 在点 (x, y) 处绘制字符串 str，向右延伸。 |
| `void drawArc (int x, int y, int width, int height, int startAngle, int arcAngle)` | 沿由 x、y、宽度和高度定义的矩形限定的椭圆绘制一段弧。弧从 startAngle 开始，延伸由 arcAngle 定义的距离。 |
| `void fillRect (int x, int y, int width, int height)` | 与其 draw 对应方法相同，但使用当前前景色填充。 |
| `void fillOval (int x, int y, int width, int height)` | |
| `void fillArc (int x, int y, int width, int height, int startAngle, int arcAngle)` | |
| `Color getColor ()` | 返回此图形上下文的前景色。 |
| `void setColor (Color color)` | 将此图形上下文的前景色设置为指定颜色。 |

图 2.12 Graphics 类的一些方法

> **关键概念**
> 弧是椭圆的一段，从特定的起始角度开始，并延伸由弧角指定的距离。

如椭圆等，通常由包围其周边的矩形来定义。图 2.13 描绘了椭圆的边界矩形。

弧可以被视为椭圆的一段。要绘制弧，我们指定弧所属的椭圆以及我们感兴趣的椭圆部分。弧的起点

![](img/1efaab5d34a978460f04ec9facb45c1a_125_0.png)

### 图 2.13 椭圆及其边界矩形

由起始角度定义，弧的终点由弧角定义。弧角不指示弧在哪里结束，而是指示其范围。起始角度和弧角以度为单位测量。起始角度的原点是一条穿过椭圆中心的假想水平线，可称为 0°，如图 2.14 所示。

每个图形上下文都有一个当前前景色，在绘制图形或字符串时使用。每个可绘图表面都有一个背景色。前景色使用 Graphics 类的 setColor 方法设置，背景色使用我们正在绘制的组件（例如小应用程序）的 setBackground 方法设置。

清单 2.11 显示了一个名为 Snowman 的小应用程序。它使用各种绘图和颜色方法绘制一个带有雪人的冬季场景。请仔细查看代码，了解每个图形是如何绘制以创建整体图像的。

请注意，雪人图形基于两个名为 MID 和 TOP 的常量值，它们定义了雪人的中点（从左到右）和顶部

![](img/1efaab5d34a978460f04ec9facb45c1a_125_1.png)

![](img/1efaab5d34a978460f04ec9facb45c1a_125_2.png)

### 图 2.14 由椭圆、起始角度和弧角定义的弧

### 清单 2.11

```
//********************************************************
//  Snowman.java       Author: Lewis/Loftus
//
//  Demonstrates basic drawing methods and the use of color.
//********************************************************

import javax.swing.JApplet;
import java.awt.*;

public class Snowman extends JApplet
{
   //------------------------------------------------------
   //  Draws a snowman.
   //------------------------------------------------------
   public void paint (Graphics page)
   {
      final int MID = 150;
      final int TOP = 50;

      setBackground (Color.cyan);

      page.setColor (Color.blue);
      page.fillRect (0, 175, 300, 50);   // ground

      page.setColor (Color.yellow);
      page.fillOval (-40, -40, 80, 80);  // sun

      page.setColor (Color.white);
      page.fillOval (MID-20, TOP, 40, 40);   // head
      page.fillOval (MID-35, TOP+35, 70, 50); // upper torso
      page.fillOval (MID-50, TOP+80, 100, 60); // lower torso

      page.setColor (Color.black);
      page.fillOval (MID-10, TOP+10, 5, 5);   // left eye
      page.fillOval (MID+5, TOP+10, 5, 5);    // right eye

      page.drawArc (MID-10, TOP+20, 20, 10, 190, 160); // smile

      page.drawLine (MID-25, TOP+60, MID-50, TOP+40); // left arm
      page.drawLine (MID+25, TOP+60, MID+55, TOP+60); // right arm

      page.drawLine (MID-20, TOP+5, MID+20, TOP+5); // brim of hat
      page.fillRect (MID-15, TOP-20, 30, 25);   // top of hat
   }
}

