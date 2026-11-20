

![](img/7bdfb16b216e105fe58410de9f72b932_691_0.png)

Fig. 15.25 | 创建 JFrame 以显示圆弧。（第 2 部分，共 2 部分。）

## 15.7 绘制多边形和多段线

多边形是由直线段组成的封闭多边形。多段线是连接点的序列。图 15.26 讨论了绘制多边形和多段线的方法。某些方法需要 Polygon 对象（包 java.awt）。类 Polygon 的构造函数也在图 15.26 中描述。图 15.27–15.28 的应用程序绘制多边形和多段线。

| 方法 | 描述 |
| :--- | :--- |
| **用于绘制多边形的 Graphics 方法** | |
| `public void drawPolygon( int[] xPoints, int[] yPoints, int points )` | 绘制多边形。每个点的 x 坐标在 xPoints 数组中指定，每个点的 y 坐标在 yPoints 数组中指定。最后一个参数指定点的数量。此方法绘制封闭多边形。如果最后一个点与第一个点不同，则通过连接最后一个点和第一个点的线段来封闭多边形。 |
| `public void drawPolyline( int[] xPoints, int[] yPoints, int points )` | 绘制一系列连接的线段。每个点的 x 坐标在 xPoints 数组中指定，每个点的 y 坐标在 yPoints 数组中指定。最后一个参数指定点的数量。如果最后一个点与第一个点不同，则多段线不封闭。 |
| `public void drawPolygon( Polygon p )` | 绘制指定的多边形。 |
| `public void fillPolygon( int[] xPoints, int[] yPoints, int points )` | 绘制填充多边形。每个点的 x 坐标在 xPoints 数组中指定，每个点的 y 坐标在 yPoints 数组中指定。最后一个参数指定点的数量。此方法绘制封闭多边形。如果最后一个点与第一个点不同，则通过连接最后一个点和第一个点的线段来封闭多边形。 |
| `public void fillPolygon( Polygon p )` | 绘制指定的填充多边形。多边形是封闭的。 |

Fig. 15.26 | 用于多边形的 Graphics 方法和类 Polygon 方法。（第 1 部分，共 2 部分。）

| 方法 | 描述 |
| :--- | :--- |
| Polygon 构造函数和方法 | |
| `public Polygon()` | 构造一个新的多边形对象。多边形不包含任何点。 |
| `public Polygon ( int[] xValues, int[] yValues, int numberOfPoints )` | 构造一个新的多边形对象。多边形有 numberOfPoints 条边，每个点由 xValues 中的 x 坐标和 yValues 中的 y 坐标组成。 |
| `public void addPoint( int x, int y )` | 将 x 和 y 坐标对添加到 Polygon。 |

Fig. 15.26 | 用于多边形的 Graphics 方法和类 Polygon 方法。（第 2 部分，共 2 部分。）

```
// Fig. 15.27: PolygonsJPanel.java
// Drawing polygons.
import java.awt.Graphics;
import java.awt.Polygon;
import javax.swing.JPanel;

public class PolygonsJPanel extends JPanel
{
   // draw polygons and polylines
   public void paintComponent( Graphics g )
   {
      super.paintComponent( g ); // call superclass's paintComponent

      // draw polygon with Polygon object
      int[] xValues1 = { 20, 40, 50, 30, 20, 15 };
      int[] yValues1 = { 50, 50, 60, 80, 60, 50 };
      Polygon polygon1 = new Polygon( xValues1, yValues1, 6 );
      g.drawPolygon( polygon1 );

      // draw polylines with two arrays
      int[] xValues2 = { 70, 90, 100, 80, 70, 65, 60 };
      int[] yValues2 = { 100, 100, 110, 110, 130, 110, 90 };
      g.drawPolyline( xValues2, yValues2, 7 );

      // fill polygon with two arrays
      int[] xValues3 = { 120, 140, 150, 190 };
      int[] yValues3 = { 40, 70, 80, 60 };
      g.fillPolygon( xValues3, yValues3, 4 );

      // draw filled polygon with Polygon object
      Polygon polygon2 = new Polygon();
      polygon2.addPoint( 165, 135 );
      polygon2.addPoint( 175, 150 );
      polygon2.addPoint( 270, 200 );
      polygon2.addPoint( 200, 220 );
      polygon2.addPoint( 130, 180 );
      g.fillPolygon( polygon2 );
   } // end method paintComponent
} // end class PolygonsJPanel
```

Fig. 15.27 | 使用 drawPolygon 和 fillPolygon 显示的多边形。（第 1 部分，共 2 部分。）

Fig. 15.27 | 使用 drawPolygon 和 fillPolygon 显示的多边形。（第 2 部分，共 2 部分。）

```
// Fig. 15.28: DrawPolygons.java
// Drawing polygons.

import javax.swing.JFrame;

public class DrawPolygons
{
   // execute application
   public static void main( String[] args )
   {
      // create frame for PolygonsJPanel
      JFrame frame = new JFrame( "Drawing Polygons" );
      frame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );

      PolygonsJPanel polygonsJPanel = new PolygonsJPanel();
      frame.add( polygonsJPanel ); // add polygonsJPanel to frame
      frame.setSize( 280, 270 ); // set frame size
      frame.setVisible( true ); // display frame
   } // end main
} // end class DrawPolygons
```

![](img/7bdfb16b216e105fe58410de9f72b932_693_0.png)

Fig. 15.28 | 创建 JFrame 以显示多边形。

图 15.27 的第 15–16 行创建两个 int 数组，并使用它们来指定 Polygon polygon1 的点。第 17 行的 Polygon 构造函数调用接收数组 xValues1（包含每个点的 x 坐标）、数组 yValues1（包含每个点的 y 坐标）以及 6（多边形中的点数）。第 18 行通过将 polygon1 作为参数传递给 Graphics 方法 drawPolygon 来显示 polygon1。
第 21–22 行创建两个 int 数组，并使用它们来指定一系列连接线段的点。数组 xValues2 包含每个点的 x 坐标，数组 yValues2 包含每个点的 y 坐标。第 23 行使用 Graphics 方法 drawPolyline 显示由参数 xValues2、yValues2 和 7（点数）指定的一系列连接线段。
第 26–27 行创建两个 int 数组，并使用它们来指定多边形的点。
数组 xValues3 包含每个点的 x 坐标，数组 yValues3 包含每个点的 y 坐标。第 28 行通过将两个数组（xValues3 和 yValues3）以及要绘制的点数（4）传递给 Graphics 方法 fillPolygon 来显示一个多边形。

> 常见编程错误 15.1
> 如果传递给方法 drawPolygon 或方法 fillPolygon 的第三个参数中指定的点数大于指定要显示的多边形的坐标数组中的元素数，则会抛出 ArrayIndexOutOfBoundsException。

第 31 行创建没有点的 Polygon polygon2。第 32–36 行使用 Polygon 方法 addPoint 将 x 和 y 坐标对添加到 Polygon。第 37 行通过将 Polygon polygon2 传递给 Graphics 方法 fillPolygon 来显示 Polygon polygon2。

## 15.8 Java 2D API

Java 2D API 为需要进行详细和复杂图形操作的程序员提供了高级的二维图形功能。该 API 包含在包 java.awt、java.awt.image、java.awt.color、java.awt.font、java.awt.geom、java.awt.print 和 java.awt.image.renderable 中用于处理线条艺术、文本和图像的功能。该 API 的功能范围太广，无法在本教科书中全面介绍。如需概览，请参阅 Java 2D 演示（在第 23 章 小程序和 Java Web Start 中讨论）或访问 download.oracle.com/javase/6/docs/technotes/guides/2d/。在本节中，我们将概述几种 Java 2D 功能。

使用 Java 2D API 进行绘图是通过 Graphics2D 引用（包 java.awt）来完成的。Graphics2D 是类 Graphics 的抽象子类，因此它拥有本章前面演示的所有包功能。事实上，每个 paintComponent 方法中用于绘图的实际对象是 Graphics2D 子类的实例，该实例被传递给方法 paintComponent 并通过超类 Graphics 访问。要访问 Graphics2D 功能，我们必须将传递给 paintComponent 的 Graphics 引用（g）转换为 Graphics2D 引用，例如使用如下语句：

```
Graphics2D g2d = ( Graphics2D ) g;
```

接下来的两个示例使用此技术。

## 线条、矩形、圆角矩形、圆弧和椭圆

此示例演示了包 java.awt.geom 中的几种 Java 2D 形状，包括 Line2D.Double、Rectangle2D.Double、RoundRectangle2D.Double、Arc2D.Double 和 Ellipse2D.Double。请注意每个类名的语法。每个类表示一个形状，其尺寸以 double 值指定。每个形状都有一个用 float 值表示的单独版本（例如，Ellipse2D.Float）。在每种情况下，Double 是点左侧指定的类（例如，Ellipse2D）的公共静态嵌套类。要使用静态嵌套类，只需用外部类名限定其名称即可。

在图 15.29–15.30 中，我们绘制 Java 2D 形状并修改其绘图特性，例如更改线条粗细、使用图案填充形状以及绘制虚线。这些只是 Java 2D 提供的众多功能中的一小部分。

