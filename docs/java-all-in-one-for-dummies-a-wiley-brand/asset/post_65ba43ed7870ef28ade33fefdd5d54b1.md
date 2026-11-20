
![](img/a7a3ea72276c112c1453bb006c12f3e8_860_0.png)

Figure 2-2: A bunch of shapes.

## Creating lines

The most basic type of shape is a line, created with the Line2D.Float class. To create a line, you specify the x and y coordinates of the start and end of the line, as in this example:

```
Shape line1 = new Line2D.Float(0, 0, 100, 200);
```

This code creates a line that goes from (0, 0) to (100, 200).

The Line2D.Float class has an alternative constructor that accepts Point2D objects for its parameters. Point2D is also an abstract class with inner classes named Float and Double, so you must use Point2D.Float or Point2D.Double to create a Point2D object. Here's the same line created with Point2D objects:

```
Point2D start = new Point2D.Float(0, 0);
Point2D end = new Point2D.Float(100, 200);
Shape line1 = new Line2D.Float(start, end);
```

The grid lines in Figure 2-2 were drawn by line shapes inside for loops, like this:

```
for (int i = 0; i < getSize().width; i += 10)
    g2.draw(new Line2D.Float(i, 0, i, getSize().height));
for (int i = 0; i < getSize().height; i += 10)
    g2.draw(new Line2D.Float(0, i, getSize().width, i));
```

The first for loop draws the vertical lines, and the second draws the horizontal lines.

## Creating rectangles

A rectangle requires an (x, y) starting point, a width, and a height. Here's the code that creates the first rectangle shown in Figure 2-2 earlier in this chapter:

```
Shape rect1 = new Rectangle2D.Float(10, 10, 60, 80);
```

Here the rectangle starts at (10, 10). Its width is 60, and its height is 80.

Java 2D also provides a RoundRectangle2D class that lets you create rectangles with rounded corners. The constructor for this class takes two additional parameters that specify the width and height of the arc used to draw the corners. Here's the rounded rectangle in the middle of the first row of shapes shown in Figure 2-2:

```
Shape round1 = new RoundRectangle2D.Float(110, 10, 80, 80, 10, 10);
```

Here, the corners are rounded with an arc whose height and width are both 10.

You can create some interesting shapes by using unequal values for the arc's width and height. Here's the code for the third shape in the first row of Figure 2-2:

```
Shape round2 = new RoundRectangle2D.Float(210, 10, 60, 80, 50, 75);
```

Here the arc's width is 50 and its height is 75.

## Creating ellipses

An ellipse is a round shape that fits within a rectangular area. Thus, the constructor for the Ellipse2D.Float class is similar to the Rectangle2D.Float constructor. Here's an example that creates an ellipse where the bounding rectangle is square:

```
Shape ellipse1 = new Ellipse2D.Float(10, 110, 80, 80);
```

Note that if the bounding rectangle happens to be a square, the ellipse is a circle. This one is the first shape shown in the second row of Figure 2-2.

Here's the code for the second ellipse in the figure:

```
Shape ellipse2 = new Ellipse2D.Float(110, 110, 80, 40);
```

This ellipse fits inside a rectangle whose width is 80 and height is 40. Thus the ellipse is short and wide, kind of like me. If I ate a little less and exercised a little more, maybe I'd look more like the third ellipse, created with this code:

```
Shape ellipse3 = new Ellipse2D.Float(210, 110, 40, 80);
```

## Creating arcs

Another useful type of shape is an arc, which is a segment of an ellipse. To create an arc, you supply the bounding rectangle that contains the ellipse. Here are the parameters you need to specify:

- The starting angle for the arc: This angle is expressed in degrees. 0 is due east (or 3:00 o’clock high, as they say in the movies).
- The extent: The extent is an angle that represents how much of the ellipse the arc spans. This angle, too, is specified in degrees.

The important thing to know is that the arc travels counterclockwise from the starting point. If you specify 0 as the starting point and 90 as the extent, the arc travels from 3:00 o’clock to 12:00 o’clock high.

- The arc type: Choose one of the following:
  - Arc2D.OPEN indicates that you want to draw just the arc itself.
  - Arc2D.CHORD means that you want to draw the arc and then connect the ends with a straight line to create a closed shape.
  - Arc2D.PIE means that you want to use straight lines to connect the ends to the center of the ellipse, thereby creating a shape that looks like a piece of pie.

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

## Looking at the ShapeMaker program

Now that you’ve seen how to create a variety of shapes, you’re ready to take a glance at Listing 2-2, which draws the shapes shown in Figure 2-2 earlier in this chapter.

This program relies on a very useful technique for any program that works with more than a few shapes. Instead of creating and drawing each shape separately in the paint method, the program stores the shapes in an ArrayList object of type Shape. The shapes are created in the PaintComponent constructor, so the code that creates the shapes is executed only once. Then, in the paint method, an enhanced for loop is used to draw each shape in the ArrayList. This technique is especially handy for programs that let the user draw shapes. Each time the user draws a new shape, you just add the shape to the ArrayList. Then, whenever the paint method is called, all the shapes are drawn.

## Listing 2-2. The ShapeMaker Program

```
import javax.swing.*;
import java.awt.event.*;
import java.awt.*;
import java.awt.geom.*;
import java.util.*;

public class ShapeMaker extends JFrame
{
    public static void main(String [] args)
    {
        new ShapeMaker();
    }

    public ShapeMaker()
    {
        this.setSize(100, 100);
        this.setTitle("Shape Maker");
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        this.add(new PaintSurface(), BorderLayout.CENTER);
        this.setVisible(true);
    }

    private class PaintSurface extends JComponent
    {
        ArrayList<Shape> shapes = new ArrayList<Shape>();
        Point startDrag, endDrag;
        Point found = null;

        public PaintSurface()
        {
            Shape s;

            // a rectangle
            s = new Rectangle2D.Float(10, 10, 60, 80);
            shapes.add(s);

            // a rounded rectangle
            s = new RoundRectangle2D.Float(110, 10, 80, 10, 10);
            shapes.add(s);

            // a rounded rectangle
            s = new RoundRectangle2D.Float(210, 10, 60, 80, 50, 75);
            shapes.add(s);

            // a circle
            s = new Ellipse2D.Float(10, 110, 80, 80);
            shapes.add(s);

            // an ellipse
            s = new Ellipse2D.Float(110, 110, 80, 40);
            shapes.add(s);

            // another ellipse
            s = new Ellipse2D.Float(210, 110, 40, 80);
            shapes.add(s);

            // an arc
            s = new Arc2D.Float(10, 210, 80, 80, 90, 90, Arc2D.OPEN);
            shapes.add(s);

            // another arc
            s = new Arc2D.Float(110, 210, 80, 80, 0, 180, Arc2D.CHORD);
            shapes.add(s);

            // another arc
            s = new Arc2D.Float(210, 210, 80, 45, 90, 90, Arc2D.PIE);
            shapes.add(s);
        }

        public void paint(Graphics g)
        {
            Graphics2D g2 = (Graphics2D)g;

            // turn on antialiasing
            g2.setRenderingHint(
                RenderingHints.KEY_ANTIALIASING,
                RenderingHints.VALUE_ANTIALIAS_ON);

            // draw background grid
            g2.setPaint(Color.LIGHT_GRAY);
            for (int i = 0; i < getSize().width; i += 10)
                for (int j = 0; j < getSize().height; j += 10)
                    g2.draw(new Line2D.Float(i, 0, i, getSize().height));
            for (int i = 0; i < getSize().height; i += 10)
                g2.draw(new Line2D.Float(0, i, getSize().width, i));

            // draw all the shapes in the array list
            g2.setColor(Color.BLACK);
            g2.setStroke(new BasicStroke(2));
            for (Shape s : shapes)
                g2.draw(s);
        }
    }
}
```

## Filling Shapes

To fill a shape with a solid color, first call the setColor method to set the fill color. Then call the fill method to fill the shape, as in this example:

```
g2.setColor(Color.RED);
g2.fill(rect1);
```

Here the fill color is set to RED, and then the shape named rect1 is filled.
