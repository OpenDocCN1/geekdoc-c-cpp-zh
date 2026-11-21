> NOTE: Many of the methods in Table 16-4 have additional overloaded versions. In particular, many have versions that accept floating-point values for the parameters instead of integers. Also, in general, if a method takes four parameters representing x- and y-coordinates, width, and height, you should expect that an overloaded version of the method also exists, and that it accepts a Rectangle object.

# UNDERSTANDING ELLIPSES

An **ellipse** is an oval shape. Technically, it is a curve for which every point is the same total distance from two fixed points called **foci**. In the program in Figure 16-15, the shaded statements draw an ellipse and a rectangle using the same x- and y-coordinates and the same width and height.

```
using System;
using System.Windows.Forms;
using System.Drawing;
using System.Drawing.Drawing2D;
public class EllipseDemo : Form
{
   public EllipseDemo()
   {
      this.Size = new System.Drawing.Size(100, 140);
   }
   protected override void OnPaint(PaintEventArgs e)
   {
      int x = 10;
      int y = 10;
      int width = 80;
      int height = 60;
      Graphics g = e.Graphics;
      SolidBrush brush = new SolidBrush(Color.Black);
      Pen pen = new Pen(Color.Blue, 2);
      g.FillEllipse(brush, x, y, width, height);
      g.DrawRectangle(pen, x, y, width, height);
   }
   public static void Main()
   {
      Application.Run(new EllipseDemo());
   }
}
```

Figure 16-15 The EllipseDemo class

The output of the EllipseDemo class in Figure 16-16 shows that when you draw an ellipse, it touches all the sides of a rectangle with the same dimensions. When you just draw an ellipse without a rectangle, of course, you do not see the rectangle that creates the bounds.

![](bbox=[0.62, 0.77, 0.75, 0.88])

Figure 16-16 Execution of the EllipseDemo program

> NOTE: When you draw an ellipse with the same width and height, it is a circle.