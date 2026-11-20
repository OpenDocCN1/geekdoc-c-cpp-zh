# # FillPolygon Method

The **FillPolygon** method will draw and fill a polygon. It connects a series of points (**Point** structure) with line segments and, like DrawPolygon, connects the final point with the first point, forming a closed polygon. That polygon is then filled using a specified **Brush** object. For a graphics object `myGraphics`, a brush `myBrush` and a series of points `myPoints`, the syntax is: `myGraphics.FillPolygon(myBrush, myPoints);`

The `myPoints` array is specified in the same manner as DrawLines and DrawPolygon. Once all points are specified, the **FillPolygon** method draws and fills the polygon bounded by the points. At least two points are needed in the point array or an error will occur.

Using a red solid brush (`Brushes.Red`), the **FillPolygon** method with the example point array used earlier (`myPoints`) is: `myGraphics.FillPolygon(Brushes.Red, myPoints);`

![](bbox=[0.45, 0.32, 0.95, 0.57])

This produces on a form (`myGraphics` object):

Notice the FillPolygon method fills the entire region with the selected color. If you had previously used DrawPolygon to form a border region, the fill will blot out that border. If you want a bordered, filled region, do the **fill** operation first, **then** the **draw** operation.