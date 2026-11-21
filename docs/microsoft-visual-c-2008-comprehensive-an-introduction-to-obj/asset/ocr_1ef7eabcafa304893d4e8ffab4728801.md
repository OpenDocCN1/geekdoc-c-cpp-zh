**TIP**
Technically, a rectangle is a polygon; you could draw a rectangle with the DrawPolygon() method

# UNDERSTANDING POLYGONS

**A polygon** is a multisided shape. The `DrawLines()` method allows you to draw a series of connected lines, but the shape is not necessarily closed. In contrast, when you use the `DrawPolygon()` (or `FillPolygon()`) method, the shape is closed. If the start point and last point are different when you use `DrawPolygon()` or `FillPolygon()`, the endpoints are connected, so that a closed shape is produced. Each of these methods uses an array of `Point` objects to produce its outline.

**NOTE**
Although their names are very similar, the `DrawLine()` and `DrawLines()` methods accomplish different tasks.

For example, Figure 16-20 shows a program that creates a form, sets its size, and sets the background color to dark blue. The `OnPaint()` method declares an array of `Point` objects, and two int arrays that hold a series of x- and y-point values. These integer values are then loaded into the `Point` array.

```
using System;
using System.Windows.Forms;
using System.Drawing;
using System.Drawing.Drawing2D;
public class PolygonDemo : Form
{
   public PolygonDemo()
   {
      this.Size = new System.Drawing.Size(160, 160);
      this.BackColor = Color.DarkBlue;
   }
   protected override void OnPaint(PaintEventArgs e)
   {
      const int SIZE = 11;
      Point[] points = new Point[SIZE];
      int[] xPoints = { 42, 52, 72, 52, 60, 40, 15, 28, 9, 32, 42};
      int[] yPoints = { 38, 62, 68, 68, 80, 105, 85, 102, 75, 58, 60, 38};
      for(int x = 0; x < SIZE; ++x)
      points[x] = new Point(xPoints[x], yPoints[x]);
      Graphics g = e.Graphics;
      HatchBrush brush = new HatchBrush(HatchStyle.Percent05,
      Color.Black, Color.White);
      g.FillPolygon(brush, points);
   }
   public static void Main()
   {
      Application.Run(new PolygonDemo());
   }
}
```

Figure 16-20 The PolygonDemo class