```
// Fig. 6.11: DrawSmiley.java
// Demonstrates filled shapes.
import java.awt.Color;
import java.awt.Graphics;
import javax.swing.JPanel;

public class DrawSmiley extends JPanel
{
   public void paintComponent( Graphics g )
   {
      super.paintComponent( g );

      // draw the face
      g.setColor( Color.YELLOW );
      g.fillOval( 10, 10, 200, 200 );

      // draw the eyes
      g.setColor( Color.BLACK );
      g.fillOval( 55, 65, 30, 30 );
      g.fillOval( 135, 65, 30, 30 );

      // draw the mouth
      g.fillOval( 50, 110, 120, 60 );

      // "touch up" the mouth into a smile
      g.setColor( Color.YELLOW );
      g.fillRect( 50, 110, 120, 30 );
      g.fillOval( 50, 120, 120, 40 );
   } // end method paintComponent
} // end class DrawSmiley
```

Fig. 6.11 | Drawing a smiley face using colors and filled shapes.

The import statements in lines 3–5 of Fig. 6.11 import classes Color, Graphics and JPanel. Class DrawSmiley (lines 7–30) uses class Color to specify drawing colors, and uses class Graphics to draw.

Class JPanel again provides the area in which we draw. Line 14 in method paintComponent uses Graphics method setColor to set the current drawing color to Color.YELLOW. Method setColor requires one argument, the color to set as the drawing color. In this case, we use the predefined object Color.YELLOW.

Line 15 draws a circle with diameter 200 to represent the face—when the width and height arguments are identical, method fillOval draws a circle. Next, line 18 sets the color to Color.Black, and lines 19–20 draw the eyes. Line 23 draws the mouth as an oval, but this is not quite what we want.

To create a happy face, we’ll “touch up” the mouth. Line 26 sets the color to Color.YELLOW, so any shapes we draw will blend in with the face. Line 27 draws a rectangle that’s half the mouth’s height. This “erases” the top half of the mouth, leaving just the bottom half. To create a better smile, line 28 draws another oval to slightly cover the upper portion of the mouth. Class DrawSmileyTest (Fig. 6.12) creates and displays a JFrame containing the drawing. When the JFrame is displayed, the system calls method paintComponent to draw the smiley face.