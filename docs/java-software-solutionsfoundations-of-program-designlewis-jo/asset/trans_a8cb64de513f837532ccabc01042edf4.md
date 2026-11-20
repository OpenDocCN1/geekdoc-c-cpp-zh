

## 清单 12.6 续

```
if (order >= MIN && order <= MAX)
{
    orderLabel.setText ("Order: " + order);
    drawing.setOrder (order);
    repaint();
}
}
```

## 显示

![](img/1efaab5d34a978460f04ec9facb45c1a_631_0.png)

分形图像在由清单 12.7 中所示的 KochPanel 类定义的画布上绘制。paint 方法对递归方法 drawFractal 进行初始调用。paint 方法中对 drawFractal 的三次调用代表构成阶数为 1 的 Koch 分形的等边三角形的原始三条边。

## 清单 12.7

```
//********************************************************
// KochPanel.java Author: Lewis/Loftus
//
// Represents a drawing surface on which to paint a Koch Snowflake.
//********************************************************
import java.awt.*;
import javax.swing.JPanel;
public class KochPanel extends JPanel
{
 private final int PANEL_WIDTH = 400;
 private final int PANEL_HEIGHT = 400;
 private final double SQ = Math.sqrt(3.0) / 6;
 private final int TOPX = 200, TOPY = 20;
 private final int LEFTX = 60, LEFTY = 300;
 private final int RIGHTX = 340, RIGHTY = 300;
 private int current; // current order
 //--------------------------------------------------
 // Sets the initial fractal order to the value specified.
 //--------------------------------------------------
 public KochPanel (int currentOrder)
 {
 current = currentOrder;
 setBackground (Color.black);
 setPreferredSize (new Dimension(PANEL_WIDTH, PANEL_HEIGHT));
 }
 //--------------------------------------------------
 // Draws the fractal recursively. Base case is an order of 1 for
 // which a simple straight line is drawn. Otherwise three
```

## 清单 12.7 续

```
// intermediate points are computed, and each line segment is
// drawn as a fractal.
//-----------------------------------------------------------
public void drawFractal (int order, int x1, int y1, int x5, int y5,
                         Graphics page)
{
   int deltaX, deltaY, x2, y2, x3, y3, x4, y4;

   if (order == 1)
      page.drawLine (x1, y1, x5, y5);
   else
   {
      deltaX = x5 - x1;   // distance between end points
      deltaY = y5 - y1;

      x2 = x1 + deltaX / 3;   // one third
      y2 = y1 + deltaY / 3;

      x3 = (int) ((x1+x5)/2 + SQ * (y1-y5));   // tip of projection
      y3 = (int) ((y1+y5)/2 + SQ * (x5-x1));

      x4 = x1 + deltaX * 2/3;   // two thirds
      y4 = y1 + deltaY * 2/3;

      drawFractal (order-1, x1, y1, x2, y2, page);
      drawFractal (order-1, x2, y2, x3, y3, page);
      drawFractal (order-1, x3, y3, x4, y4, page);
      drawFractal (order-1, x4, y4, x5, y5, page);
   }
}
//-----------------------------------------------------------
// Performs the initial calls to the drawFractal method.
//-----------------------------------------------------------
public void paintComponent (Graphics page)
{
   super.paintComponent (page);

   page.setColor (Color.green);

   drawFractal (current, TOPX, TOPY, LEFTX, LEFTY, page);
   drawFractal (current, LEFTX, LEFTY, RIGHTX, RIGHTY, page);
   drawFractal (current, RIGHTX, RIGHTY, TOPX, TOPY, page);
}
```

## 清单 12.7 续

```
//---------------------------------------------
// Sets the fractal order to the value specified.
//---------------------------------------------
public void setOrder (int order)
{
   current = order;
}

//---------------------------------------------
// Returns the current order.
//---------------------------------------------
public int getOrder ()
{
   return current;
}
}
```

变量 current 表示要绘制的分形的阶数。对 drawFractal 的每次递归调用都将阶数减 1。递归的基本情况发生在分形的阶数为 1 时，这会导致参数指定的坐标之间形成一条简单的线段。

如果分形的阶数高于 1，则会计算三个附加点。结合参数，这些点形成修改后分形的四条线段。图 12.8 显示了转换过程。

基于原始线段两个端点的位置，会计算出位于两者之间三分之一处和三分之二处的点。计算凸起尖端处的点 <x3, y3> 更为复杂，并使用一个包含多种几何关系的简化常数。确定三个新点的计算实际上与绘制分形所使用的递归技术无关，因此我们在此不讨论这些计算的细节。

Koch 雪花的一个有趣的数学特征是它具有无限的周长但有限的面积。随着分形阶数的增加，周长呈指数级增长，数学极限为无穷大。然而，一个足以包围 Koch 雪花二阶分形的矩形足以容纳所有更高阶的分形。该形状的面积永远受到限制，但其周长会变得无限长。

![](img/1efaab5d34a978460f04ec9facb45c1a_635_0.png)

### 图 12.8 Koch 雪花每条线段的转换

## 自测问题（答案见附录 N）

- SR 12.16 TiledPictures 程序的基本情况是什么？
- SR 12.17 什么是分形？它与递归有什么关系？

## 关键概念总结

- 递归是一种编程技术，其中方法会调用自身。能够进行递归编程的关键在于能够以递归的方式思考。
- 任何递归定义都必须包含一个非递归部分，称为基本情况，这使得递归最终能够结束。
- 数学问题和公式通常以递归方式表达。
- 对方法的每次递归调用都会创建新的局部变量和参数。
- 对递归处理进行仔细跟踪可以深入了解其用于解决问题的方式。
- 递归是解决某些问题最优雅、最合适的方式，但对于其他问题，它不如迭代解法直观。
- 汉诺塔问题的解法具有指数复杂度，效率非常低。然而，该解法的实现非常简短且优雅。
- 分形是一种以递归方式自然定义的几何形状。

## 练习

访问 www.myprogramminglab.com 在线完成许多练习并获得即时反馈。

- EX 12.1 编写有效 Java 标识符的递归定义（参见第 1 章）。
- EX 12.2 编写 xy（x 的 y 次幂）的递归定义，其中 x 和 y 为整数且 y > 0。
- EX 12.3 编写 i * j（整数乘法）的递归定义，其中 i > 0。用整数加法定义乘法过程。例如，4 * 7 等于 7 将自身相加 4 次。
- EX 12.4 编写斐波那契数的递归定义。斐波那契数是一整数序列，其中每个数都是前两个数之和。序列中的前两个数是 0 和 1。解释为什么通常不会使用递归来解决这个问题。

- EX 12.5 修改本章中显示的计算 1 到 N 之间整数之和的方法。使新版本符合以下递归定义：1 到 N 的和等于 1 到 (N/2) 的和加上 (N/2 + 1) 到 N 的和。使用 N=7 跟踪你的解法。

- EX 12.6 编写一个递归方法，使用本章给出的定义返回 N!（N 的阶乘）的值。解释为什么通常不会使用递归来解决这个问题。

- EX 12.7 编写一个递归方法来反转字符串。解释为什么通常不会使用递归来解决这个问题。

- EX 12.8 为本章中的 MazeSearch 程序设计或生成一个新迷宫并重新运行程序。用你的新迷宫说明处理过程，给出尝试但失败的路径、从未尝试过的路径以及最终解决方案的示例。

- EX 12.9 标注本章中 SolveTowers 程序输出的各行，以显示递归步骤。

- EX 12.10 制作一张图表，显示使用以下数量的磁盘解决汉诺塔谜题所需的移动次数：2、3、4、5、6、7、8、9、10、15、20 和 25。

- EX 12.11 构建阶数为 N 的 Koch 雪花使用多少条线段？制作一张图表，显示阶数 1 到 9 的 Koch 雪花由多少条线段组成。

## 编程项目

访问 www.myprogramminglab.com 在线完成许多编程项目并获得即时反馈。

- PP 12.1 设计并实现第 5 章中 PalindromeTester 程序的递归版本。

- PP 12.2 设计并实现一个程序，实现欧几里得算法以查找两个正整数的最大公约数。最大公约数是能同时整除两个值且不产生余数的最大整数。

![](img/1efaab5d34a978460f04ec9facb45c1a_637_0.png)

