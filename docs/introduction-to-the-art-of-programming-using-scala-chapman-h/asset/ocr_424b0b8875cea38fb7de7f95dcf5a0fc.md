Java libraries. It is called BasicStroke. The name is a bit misleading though because this one type of Stroke has all the capabilities you are likely to need.

There are several forms that you can use to create a new BasicStroke and they range from a simple adjustment of the width to enabling dotted lines with rounded ends. Here are the different options.

+   - new BasicStroke(width:Float)
+   - new BasicStroke(width:Float, cap:Int, join:Int)
+   - new BasicStroke(width:Float, cap:Int, join:Int, miterlimit:Float)
+   - new BasicStroke(width:Float, cap:Int, join:Int, miterlimit:Float, dash:Array[Float], dashPhase:Float)

While the first one is rather straightforward, some of the settings in the others require some explanation.

The cap value specifies the style in which you want the ends of lines to be handled. There are three options for this value.

+   - BasicStroke.CAP_BUTT
+   - BasicStroke.CAP_ROUND
+   - BasicStroke.CAP_SQUARE

The CAP_BUTT and CAP_SQUARE options both produce a square ending. The difference is that the square-cap style extends the end half the width of the line beyond the endpoint. The CAP_ROUND style puts a circle on the end with a radius that is half the width of the Stroke.

The join style determines how the joints between lines are drawn. To see why this is needed, simply picture two segments as rectangles that have a common midpoint on one edge. If nothing is done to fill it in, there will be a wedge missing. There are three options for how to fill it in.

+   - BasicStroke.JOIN_BEVEL
+   - BasicStroke.JOIN_MITER
+   - BasicStroke.JOIN_ROUND

The JOIN_BEVEL setting simply connects the outer corners with a straight line. The JOIN_ROUND setting fills in the missing piece with a pie piece. The JOIN_MITER setting extends the outer edges until they meet to make a sharp point. One potential problem with the JOIN_MITER option is that if the lines come together at a very small angle, the miter can grow to be very long. This is why you can specify a miter limit to work as a maximum length for the miter.

The longest form of constructing a BasicStroke allows you the ability to make dashed or dotted lines. It takes an Array of Floats that specifies the dashing sequence. The numbers in the array tell how long the line will be drawn, then not-drawn, in a repeating fashion. The dashPhase allows you to have the dashing start somewhere in the middle of the sequence.

To illustrate some of these features, we will add two lines to our sample code. Before the Ellipse2D is drawn we add this line.

```
g.setStroke(new BasicStroke(6f))
```

This will make the line that is used for the ellipse be six pixels across and far more visible. Before the QuadCurve is drawn we insert this line.