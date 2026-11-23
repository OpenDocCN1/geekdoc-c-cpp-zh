# TABLE 11.11: System.Drawing.Graphics Methods for Vector Drawing

| Method | Comment |
|---|---|
| DrawEllipse | Draws the outline of an ellipse using a pen |
| DrawLine | Draws a straight line using a pen |
| DrawPolygon | Draws the outline of a polygon using a pen |
| DrawRectangle | Draws the outline of a rectangle using a pen |
| FillEllipse | Fills the interior of an ellipse using a brush |
| FillPolygon | Fills the interior of a polygon using a brush |
| FillRectangle | Fills the interior of a rectangle using a brush |

.NET Compact Framework supports only pens that are 1 pixel wide (unless a programmer drills through to the native GDI drawing support). Other shapes in the table are drawn with a brush. We discussed the three methods for creating brushes earlier in this chapter. Here we’ll cover the creation of pens in this discussion of vector graphics.

The vector methods with names that start with Draw are those that use a pen to draw a line or a set of connected lines. The call to the DrawRectangle method, for example, draws the outline of a rectangle without touching the area inside the line. If you pass a blue pen to the DrawRectangle method, the result is the outline of a rectangle drawn with a blue line. The .NET Compact Framework supports four line-drawing methods.

Vector methods whose names start with Fill, on the other hand, use a brush to fill in the area bounded by the lines. For example, if you pass a red brush to the FillRectangle method, the result is a solid red rectangle. There are three such methods in the .NET Compact Framework for drawing ellipses, polygons, and rectangles.

The Draw and Fill methods complement each other. You could, for example, pass a red brush to the FillRectangle method and pass a blue pen to the DrawRectangle method using the same coordinates that you used to draw the red, filled rectangle. The result would be a two-colored rectangle, with a blue border and a red interior. This type of two-colored figure is natively available in the Windows API. Yet it seems apparent that few programs need to draw two-colored vector figures. That is, no doubt, a factor that contributed to the design of vector drawing in the .NET Framework and the .NET Compact Framework.