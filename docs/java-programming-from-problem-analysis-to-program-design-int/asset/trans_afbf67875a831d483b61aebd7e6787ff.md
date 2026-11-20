

以下递归方法实现了该算法：

```
public static void decToBin(int num, int base)
{
    if (num == 0)
        System.out.print(0);
    else if (num > 0)
    {
        decToBin(num / base, base);
        System.out.print(num % base);
    }
}
```

图 13-8 跟踪以下语句的执行：

decToBin(13, 2);

其中 num 为 13，base 为 2。

![](img/385f0ac1812333f7bf8ea10e955cbe13_927_0.png)

### 图 13-8 decToBin(13, 2) 的执行

因为调用 5 中的 if 语句成立，该调用输出 0。第二个输出由调用 4 生成，输出 1；第三个输出由调用 3 生成，输出 1；第四个输出由调用 2 生成，输出 0；第五个输出由调用 1 生成，输出 1。因此，以下语句的输出：

```
decToBin(13, 2);
```

是：

01101

以下 Java 程序测试方法 decToBin：

```
//////////////////////////////////////////
// Author: D.S. Malik
//
// Recursion: Program - Decimal to Binary
// This program uses recursion to find the
// binary representation of a nonnegative integer.
//////////////////////////////////////////
import java.util.*;
public class DecimalToBinary
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      int decimalNum;
      int base;
      base = 2;
      System.out.print("Enter a nonnegative integer in "
         + "decimal: ");
      decimalNum = console.nextInt();
      System.out.println();
      System.out.print("Decimal " + decimalNum + " = ");
      decToBin(decimalNum, base);
      System.out.println(" binary");
   }
   public static void decToBin(int num, int base)
   {
      if (num == 0)
         System.out.print(0);
      else if (num > 0)
      {
         decToBin(num / base, base);
         System.out.print(num % base);
      }
   }
}
```

示例运行：（在此示例运行中，用户输入处于阴影背景中。）
请输入一个十进制非负整数：57
十进制 57 = 0111001 二进制

## 编程示例：西尔宾斯基垫

绘制山脉、树木和云朵等自然场景的形状时，图形程序员通常使用与分形几何相关的特殊数学工具，称为**分形**。分形几何本身是数学领域的一个主要研究方向。“分形”一词由数学家本华·曼德布罗特在 20 世纪 70 年代中期提出。曼德布罗特因发展系统的分形几何而受到赞誉，该几何描述了自然界中许多看似复杂的形式。一种称为自相似分形的分形是一种几何形状，其中某些模式重复出现，有时在不同的比例和方向下。曼德布罗特被公认为第一个证明分形在数学和自然界的各个地方出现的人。

由于分形中各个位置出现某些模式，编写绘制分形程序的一种方便且有效的方法是使用递归。本节描述一种称为**西尔宾斯基垫**的特殊分形。

假设你有如图 13-9(a) 所示的三角形 ABC。现在分别确定边 AB、AC 和 BC 的中点 P、Q 和 R。接下来，绘制直线 PQ、QR 和 PR。这会创建三个三角形 APQ、BPR 和 CRQ，如图 13-9(b) 所示，它们的大小与三角形 ABC 相似。现在，在每个三角形 APQ、BPR 和 CRQ 上重复查找边中点并通过这些中点绘制直线的过程，如图 13-9(c) 所示。图 13-9(a) 称为阶数（或级别）为 0 的西尔宾斯基垫，图 13-9(b) 称为阶数（或级别）为 1 的西尔宾斯基垫，图 13-9(c) 称为阶数（或级别）为 2 的西尔宾斯基垫，图 13-9(d) 显示了阶数（或级别）为 3 的西尔宾斯基垫。

![](img/385f0ac1812333f7bf8ea10e955cbe13_930_0.png)

### 图 13-9 各阶（级）西尔宾斯基垫

**输入：** 指示西尔宾斯基垫级别的非负整数。

**输出：** 显示给定阶数西尔宾斯基垫的三角形形状。

问题如前所述。最初，我们指定第一个三角形的坐标，然后绘制三角形。我们使用类 Point 来存储点的 x-y 坐标。（类 Point 是预定义的 Java 类，包含在 java.awt 包中。）我们还使用方法 drawLine（如第 12 章所述）来绘制两点之间的直线。

对于每个三角形，我们需要三个类 Point 的对象来存储三角形的顶点，以及三个额外的对象来存储每条边的中点。由于我们经常需要查找直线的中点，因此我们编写了方法 midPoint，它返回直线中点的坐标。其定义如下：

```
private Point midPoint(Point pOne, Point pTwo)
{
    Point mid = new Point( (pOne.x + pTwo.x) / 2,
                           (pOne.y + pTwo.y) / 2 );

    return mid;
}
```

绘制西尔宾斯基垫的递归算法如下：
**基本情况：** 如果级别为 0，则绘制第一个三角形。
**递归情况：** 如果级别大于 0，则对于西尔宾斯基垫中的每个三角形，查找边的中点并通过这些点绘制直线。

假设 p1、p2 和 p3 是三角形的三个顶点，lev 表示要绘制的西尔宾斯基垫的层数。以下方法实现了绘制西尔宾斯基垫的递归算法：

```
private void drawSierpinski(Graphics g, int lev,
                            Point p1, Point p2, Point p3)
{
    Point midP1P2;
    Point midP2P3;
    Point midP3P1;

    if (lev > 0)
    {
        g.drawLine(p1.x, p1.y, p2.x, p2.y);
        g.drawLine(p2.x, p2.y, p3.x, p3.y);
        g.drawLine(p3.x, p3.y, p1.x, p1.y);

        midP1P2 = midPoint(p1, p2);
        midP2P3 = midPoint(p2, p3);
        midP3P1 = midPoint(p3, p1);

        drawSierpinski(g, lev - 1, p1, midP1P2, midP3P1);
        drawSierpinski(g, lev - 1, p2, midP2P3, midP1P2);
        drawSierpinski(g, lev - 1, p3, midP3P1, midP2P3);
    }
}
```

以下程序清单提供了绘制给定阶数西尔宾斯基垫的完整算法。请注意，该程序使用输入对话框获取用户输入。

## 完整程序清单

```
//****************************************************************
// Author: D.S. Malik
// Program: Drawing a Sierpinski Gasket
// Given the order of a Sierpinski Gasket, this program
// draws a Sierpinski Gasket of that order.
//****************************************************************

import java.awt.*;
import javax.swing.*;

public class SierpinskiGasket extends JApplet
{
   int level = 0;

   public void init()
   {
      String levelStr = JOptionPane.showInputDialog
                         ("Enter the recursion depth: ");

      level = Integer.parseInt(levelStr);
   }

   public void paint(Graphics g)
   {
      Point pointOne = new Point(60, 160);
      Point pointTwo = new Point(220, 160);
      Point pointThree = new Point(140, 20);

      drawSierpinski (g, level, pointOne, pointTwo,
                      pointThree);
   }

   private void drawSierpinski (Graphics g, int lev,
                                Point p1, Point p2, Point p3)
   {
      Point midP1P2;
      Point midP2P3;
      Point midP3P1;

      if (lev > 0)
      {
         g.drawLine(p1.x, p1.y, p2.x, p2.y);
         g.drawLine(p2.x, p2.y, p3.x, p3.y);
         g.drawLine(p3.x, p3.y, p1.x, p1.y);

         midP1P2 = midPoint (p1, p2);
         midP2P3 = midPoint (p2, p3);
         midP3P1 = midPoint (p3, p1);

         drawSierpinski(g, lev - 1, p1, midP1P2, midP3P1);
         drawSierpinski(g, lev - 1, p2, midP2P3, midP1P2);
         drawSierpinski(g, lev - 1, p3, midP3P1, midP2P3);
      }
   }
   private Point midPoint(Point pOne, Point pTwo)
   {
       Point mid = new Point( (pOne.x + pTwo.x) / 2,
               (pOne.y + pTwo.y) / 2 );
       return mid;
   }
}
```

示例运行：图 13-10 显示了一个示例运行。在此示例运行中，用户输入是在输入对话框中输入的。

![](img/385f0ac1812333f7bf8ea10e955cbe13_933_0.png)

### 图 13-10 递归深度为 4 生成阶数为 3 的西尔宾斯基垫

## 快速复习

- 1. 通过将问题归约为其自身的更小版本来解决问题的过程称为递归。
- 2. 递归定义使用其自身的更小版本来定义问题。
- 3. 每个递归定义都有一个或多个基本情况。

