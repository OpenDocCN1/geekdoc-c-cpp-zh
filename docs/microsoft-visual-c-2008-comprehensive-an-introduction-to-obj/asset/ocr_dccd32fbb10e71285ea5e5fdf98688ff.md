![](bbox=[0.203, 0.106, 0.582, 0.393])

Figure 18-13 The Polygon drawn by the code in Figure 18-12

# »TWO TRUTHS AND A LIE: CREATING LINES, RECTANGLES, ELLIPSES, AND POLYGONS

+   1. You can use the Connect class to draw a line between two points; the coordinates of the points are named a, b and x, y.
+   2. You can create Ellipses and Rectangles in WPF by defining their Width and Height properties.
+   3. When you create a Polygon, you create a set of points and a line is drawn to join them.

# UNDERSTANDING BRUSHES AND COLOR

In the C# code in Figure 18-12, you see the following statements:

```
aPolygon.Stroke = Brushes.Black;
aPolygon.Fill = Brushes.Yellow;
```

The Brushes class contains named values that represent colors and that correspond to the ones you learned about in Chapters 11 and 16; for example, Pink, Green, and Blue.

In the XAML code in Figure 18-12, you see the following statements:

```
Stroke="Black"
StrokeThickness="3"
Fill="Yellow"
```