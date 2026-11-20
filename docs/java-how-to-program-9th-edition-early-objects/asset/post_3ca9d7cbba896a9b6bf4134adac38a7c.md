
The application of Figs. 15.18–15.19 demonstrates drawing a variety of lines, rectangles, three-dimensional rectangles, rounded rectangles and ovals. In Fig. 15.18, line 17 draws a red line, line 20 draws an empty blue rectangle and line 21 draws a filled blue rectangle. Methods fill3DRect (line 24) and drawRoundRect (line 25) draw rectangles with rounded corners. Their first two arguments specify the coordinates of the upper-left corner of the bounding rectangle—the area in which the rounded rectangle will be drawn. The upper-left corner coordinates are not the edge of the rounded rectangle, but the coordinates where the edge would be if the rectangle had square corners. The third and fourth arguments specify the width and height of the rectangle. The last two arguments determine the horizontal and vertical diameters of the arc (i.e., the arc width and arc height) used to represent the corners. Figure 15.20 labels the arc width, arc height, width and height of a rounded rectangle. Using the same value for the arc width and arc height produces a quarter-circle at each corner. When the arc width, arc height, width and height have the same values, the result is a circle. If the values for width and height are the same and the values of arcWidth and arcHeight are 0, the result is a square.

```java
// Fig. 15.18: LinesRectsOvalsPanel.java
// Drawing lines, rectangles and ovals.
import java.awt.Color;
import java.awt.Graphics;
import javax.swing.JPanel;

public class LinesRectsOvalsPanel extends JPanel
{
   // display various lines, rectangles and ovals
   public void paintComponent( Graphics g )
   {
      super.paintComponent( g ); // call superclass's paint method

      this.setBackground( Color.WHITE );

      g.setColor( Color.RED );
      g.drawLine( 5, 30, 380, 30 );

      g.setColor( Color.BLUE );
      g.drawRect( 5, 40, 90, 55 );
      g.fillRect( 100, 40, 90, 55 );

      g.setColor( Color.CYAN );
      g.fill3DRect( 155, 40, 90, 55, true );
      g.drawRoundRect( 290, 40, 90, 55, 20, 20 );

      g.setColor( Color.GREEN );
      g.draw3DRect( 5, 100, 90, 55, true );
      g.fill3DRect( 100, 100, 90, 55, false );

      g.setColor( Color.MAGENTA );
      g.drawOval( 195, 100, 90, 55 );
      g.fillOval( 290, 100, 90, 55 );
   } // end method paintComponent
} // end class LinesRectsOvalsPanel
```

Fig. 15.18 | Drawing lines, rectangles and ovals.

```java
// Fig. 15.19: LinesRectsOvals.java
// Drawing lines, rectangles and ovals.
import java.awt.Color;
import javax.swing.JFrame;
import javax.swing.JPanel;

public class LinesRectsOvals
{
   // execute application
   public static void main( String[] args )
   {
      // create frame for LinesRectsOvalsPanel
      // create JFrame
      JFrame frame = new JFrame( "Drawing lines, rectangles and ovals" );
      frame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );

      LinesRectsOvalsPanel linesRectsOvalsPanel = new LinesRectsOvalsPanel();
      linesRectsOvalsPanel.setBackground( Color.WHITE );
      frame.add( linesRectsOvalsPanel ); // add panel to frame
      frame.setSize( 400, 210 ); // set frame size
      frame.setVisible( true ); // display frame
   } // end main
} // end class LinesRectsOvals
```

![](img/7bdfb16b216e105fe58410de9f72b932_687_0.png)

Fig. 15.19 | Creating JFrame to display lines, rectangles and ovals.

![](img/7bdfb16b216e105fe58410de9f72b932_687_1.png)

Fig. 15.20 | Arc width and arc height for rounded rectangles.

Methods draw3DRect (line 28) and fill3DRect (line 29) take the same arguments. The first two specify the top-left corner of the rectangle. The next two arguments specify width and height of the rectangle, respectively. The last argument determines whether the rectangle is raised (true) or lowered (false). The three-dimensional effect of draw3DRect appears as two edges of the rectangle in the original color and two edges in a slightly darker color. The three-dimensional effect of fill3DRect appears as two edges of the rectangle in the original drawing color and the fill and other two edges in a slightly darker color. Raised rectangles have the original drawing color edges at the top and left of the rectangle. Lowered rectangles have the original drawing color edges at the bottom and right of the rectangle. The three-dimensional effect is difficult to see in some colors.

Methods drawOval and fillOval (Fig. 15.18, lines 32–33) take the same four arguments. The first two specify the top-left coordinate of the bounding rectangle that contains the oval. The last two specify the width and height of the bounding rectangle, respectively. Figure 15.21 shows an oval bounded by a rectangle. The oval touches the center of all four sides of the bounding rectangle. (The bounding rectangle is not displayed on the screen.)

![](img/7bdfb16b216e105fe58410de9f72b932_688_0.png)

Fig. 15.21 | Oval bounded by a rectangle.

## 15.6 Drawing Arcs

An arc is drawn as a portion of an oval. Arc angles are measured in degrees. Arcs sweep (i.e., move along a curve) from a starting angle through the number of degrees specified by their arc angle. The starting angle indicates degrees where the arc begins. The arc angle specifies the total number of degrees through which the arc sweeps. Figure 15.22 illustrates two arcs. The left set of axes shows an arc sweeping from zero degrees to approximately 110 degrees. Arcs that sweep in a counterclockwise direction are measured in positive degrees. The set of axes on the right shows an arc sweeping from zero degrees to approximately –110 degrees. Arcs that sweep in a clockwise direction are measured in negative degrees. Note the dashed boxes around the arcs in Fig. 15.22. When drawing an arc, we specify a bounding rectangle for an oval. The arc will sweep along part of the oval. Graphics methods drawArc and fillArc for drawing arcs are summarized in Fig. 15.23.

![](img/7bdfb16b216e105fe58410de9f72b932_689_0.png)

Fig. 15.22 | Positive and negative arc angles.

| Method | Description |
| :--- | :--- |
| `public void drawArc( int x, int y, int width, int height, int startAngle, int arcAngle )` | Draws an arc relative to the bounding rectangle’s top-left x- and y-coordinates with the specified width and height. The arc segment is drawn starting at startAngle and sweeps arcAngle degrees. |
| `public void fillArc( int x, int y, int width, int height, int startAngle, int arcAngle )` | Draws a filled arc (i.e., a sector) relative to the bounding rectangle’s top-left x- and y-coordinates with the specified width and height. The arc segment is drawn starting at startAngle and sweeps arcAngle degrees. |

Fig. 15.23 | Graphics methods for drawing arcs.

Figures 15.24–15.25 demonstrate the arc methods of Fig. 15.23. The application draws six arcs (three unfilled and three filled). To illustrate the bounding rectangle that helps determine where the arc appears, the first three arcs are displayed inside a red rectangle that has the same x, y, width and height arguments as the arcs.

```java
// Fig. 15.24: ArcsPanel.java
// Drawing arcs.
import java.awt.Color;
import java.awt.Graphics;
import javax.swing.JPanel;

public class ArcsPanel extends JPanel
{ // draw rectangles and arcs
   public void paintComponent( Graphics g )
   {
      super.paintComponent( g ); // call superclass's paintComponent
```

Fig. 15.24 | Arcs displayed with drawArc and fillArc. (Part 1 of 2.)

```java
   // start at 0 and sweep 360 degrees
   g.setColor( Color.RED );
   g.drawRect( 15, 35, 80, 80 );
   g.setColor( Color.BLACK );
   g.drawArc( 15, 35, 80, 80, 0, 360 );

   // start at 0 and sweep 110 degrees
   g.setColor( Color.RED );
   g.drawRect( 100, 35, 80, 80 );
   g.setColor( Color.BLACK );
   g.drawArc( 100, 35, 80, 80, 0, 110 );

   // start at 0 and sweep -270 degrees
   g.setColor( Color.RED );
   g.drawRect( 185, 35, 80, 80 );
   g.setColor( Color.BLACK );
   g.drawArc( 185, 35, 80, 80, 0, -270 );

   // start at 0 and sweep 360 degrees
   g.fillArc( 15, 120, 80, 40, 0, 360 );

   // start at 270 and sweep -90 degrees
   g.fillArc( 100, 120, 80, 40, 270, -90 );

   // start at 0 and sweep -270 degrees
   g.fillArc( 185, 120, 80, 40, 0, -270 );
} // end method paintComponent
} // end class ArcsPanel
```

Fig. 15.24 | Arcs displayed with drawArc and fillArc. (Part 2 of 2.)

```java
// Fig. 15.25: DrawArcs.java
// Drawing arcs.

import javax.swing.JFrame;

public class DrawArcs
{
   // execute application
   public static void main( String[] args )
   {
      // create frame for ArcsPanel
      JFrame frame = new JFrame( "Drawing Arcs" );
      frame.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );

      ArcsPanel arcsPanel = new ArcsPanel(); // create ArcsPanel
      frame.add( arcsPanel ); // add arcsPanel to frame
      frame.setSize( 300, 210 ); // set frame size
      frame.setVisible( true ); // display frame
   } // end main
} // end class DrawArcs
```

Fig. 15.25 | Creating JFrame to display arcs. (Part 1 of 2).
