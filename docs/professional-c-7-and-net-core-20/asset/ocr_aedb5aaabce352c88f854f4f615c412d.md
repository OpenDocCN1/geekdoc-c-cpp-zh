and 130,46. The following LineSegment uses the ending point of the Bézier curve and draws a line to 120,110 (code file Geometries/MainPage.xaml):

```
<Path Canvas.Left="0" Canvas.Top="0" Fill="Red" Stroke="Blue"
    StrokeThickness="2.5">
    <Path.Data>
        <GeometryGroup>
            <PathGeometry>
                <PathFigure StartPoint="70,40" IsClosed="True">
                    <PathFigure.Segments>
                        <BezierSegment Point1="90,37" Point2="130,46"
                            Point3="150,63" />
                        <LineSegment Point="120,110" />
                        <BezierSegment Point1="100,95" Point2="70,90"
                            Point3="45,91" />
                    </PathFigure.Segments>
                </PathFigure>
            </PathGeometry>
        </GeometryGroup>
    </Path.Data>
</Path>
<Path Canvas.Left="0" Canvas.Top="0" Fill="Green" Stroke="Blue"
    StrokeThickness="2.5">
    <Path.Data>
        <GeometryGroup>
            <PathGeometry>
                <PathFigure StartPoint="160,70">
                    <PathFigure.Segments>
                        <BezierSegment Point1="175,85" Point2="200,99"
                            Point3="215,100" />
                        <LineSegment Point="255,148" />
                        <BezierSegment Point1="174,150" Point2="142,140"
                            Point3="129,115" />
                        <LineSegment Point="160,70" />
                    </PathFigure.Segments>
                </PathFigure>
            </PathGeometry>
        </GeometryGroup>
    </Path.Data>
</Path>
```

Other than the BezierSegment and LineSegment elements, you can use ArcSegment to draw an elliptical arc between two points. With PolyLineSegment you can define a set of lines; PolyBezierSegment consists of multiple Bézier curves. QuadraticBezierSegment defines a quadratic Bezier curve, and PolyQuadraticBezierSegment consists of multiple quadratic Bézier curves.

# Geometries Using Path Markup

Earlier in this chapter you saw a use of path markup with the Path shape. Using path markup, behind the scenes a speedy drawing with StreamGeometry gets created. XAML for UWP apps creates figures and segments. Programmatically, you can define the figure by creating lines, Bézier curves, and arcs. With XAML, you can use path markup syntax. You can use path markup with the Data property of the Path class. Special characters define how the points are connected. In the following example, M marks the start point, L is a line command to the point specified, and Z is the Close command

![](bbox=[0.75, 0.79, 0.92, 0.93])

FIGURE 35-4