# Creating arcs

Another useful type of shape is an arc, which is a segment of an ellipse. To create an arc, you supply the bounding rectangle that contains the ellipse. Here are the parameters you need to specify:

+   The starting angle for the arc: This angle is expressed in degrees. 0 is due east (or 3:00 o’clock high, as they say in the movies).

+   The extent: The extent is an angle that represents how much of the ellipse the arc spans. This angle, too, is specified in degrees.

The important thing to know is that the arc travels counterclockwise from the starting point. If you specify 0 as the starting point and 90 as the extent, the arc travels from 3:00 o’clock to 12:00 o’clock high.

+   The arc type: Choose one of the following:

+   Arc2D.OPEN indicates that you want to draw just the arc itself.

+   Arc2D.CHORD means that you want to draw the arc and then connect the ends with a straight line to create a closed shape.

+   Arc2D.PIE means that you want to use straight lines to connect the ends to the center of the ellipse, thereby creating a shape that looks like a piece of pie.

Here’s an example that creates the first arc shown in Figure 2-2:

```
Shape arc1 = new Arc2D.Float(10, 210, 80, 80, 90, 90, Arc2D.OPEN);
```

The second arc is created with this statement:

```
Shape arc1 = new Arc2D.Float(110, 210, 80, 80, 0, 180, Arc2D.CHORD);
```

Finally, the third arc (the pie slice) is created by this statement:

```
Shape arc1 = new Arc2D.Float(210, 210, 45, 180, 45, 90, Arc2D.PIE);
```

# Looking at the ShapeMaker program

Now that you’ve seen how to create a variety of shapes, you’re ready to take a glance at Listing 2-2, which draws the shapes shown in Figure 2-2 earlier in this chapter.

This program relies on a very useful technique for any program that works with more than a few shapes. Instead of creating and drawing each shape separately in the paint method, the program stores the shapes in an ArrayList object of type Shape. The shapes are created in the PaintComponent