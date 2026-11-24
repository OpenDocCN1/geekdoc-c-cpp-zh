![](bbox=[0.125, 0.085, 0.8, 0.385])

Notice that the alignment of the image seems to be based on the geometric line of the spiral rather than the line rendered with a width of 25 pixels. This causes areas at the top, left, and right sides to be shaved off. The problem can be fixed with the Transform property of ImageBrush, but that's a little too advanced for this chapter.

You may have noticed that ImageBrush derives from TileBrush. That heritage might suggest that you could repeat bitmap images horizontally and vertically to tile a surface, but doing so is not supported by the Windows Runtime.

Any curve that you can define with parametric formulas, you can render with Polyline. But if the complex curves you need are arcs (that is, curves on the circumference of an ellipse), cubic Bézier splines (the standard sort), or quadratic Bézier splines (which have only one control point), you don't need to use Polyline. These curves are all supported with the Path element.

Path defines just one property on its own called Data, of type Geometry, a class defined in Windows.UI.Xaml.Media. In the Windows Runtime, Geometry and related classes represent pure analytic geometry. The Geometry object defines lines and curves using coordinate points, and the Path renders those lines with a particular stroke brush and thickness.

The most powerful and flexible Geometry derivative is PathGeometry. The content property of PathGeometry is named Figures, which is a collection of PathFigure objects. Each PathFigure is a series of connected straight lines and curves. The content property of PathFigure is Segments, a collection of PathSegment objects. PathSegment is the parent class to LineSegment, PolylineSegment, BezierSegment, PolyBezierSegment, QuadraticBezierSegment, PolyQuadraticBezierSegment, and ArcSegment.

Let's display the word HELLO by using Path and PathGeometry:

```
Project HelloVectorGraphics | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
```