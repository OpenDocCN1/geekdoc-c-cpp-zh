```
public class DrawPanel extends JPanel
{
private Random randomNumbers = new Random();
private MyLine[] lines; // array of lines

// constructor, creates a panel with random shapes
public DrawPanel()
{
setBackground( Color.WHITE );

lines = new MyLine[ 5 + randomNumbers.nextInt( 5 ) ];

// create lines
for ( int count = 0; count < lines.length; count++ )
{
// generate random coordinates
int x1 = randomNumbers.nextInt( 300 );
int y1 = randomNumbers.nextInt( 300 );
int x2 = randomNumbers.nextInt( 300 );
int y2 = randomNumbers.nextInt( 300 );

// generate a random color
Color color = new Color( randomNumbers.nextInt( 256 ),
randomNumbers.nextInt( 256 ), randomNumbers.nextInt( 256 ) );

// add the line to the list of lines to be displayed
lines[ count ] = new MyLine( x1, y1, x2, y2, color );
} // end for
} // end DrawPanel constructor

// for each shape array, draw the individual shapes
public void paintComponent( Graphics g )
{
super.paintComponent( g );

// draw the lines
for ( MyLine line : lines )
line.draw( g );
} // end method paintComponent
} // end class DrawPanel
```

Fig. 8.19 | Creating random MyLine objects. (Part 2 of 2).

Class TestDraw
Class TestDraw in Fig. 8.20 sets up a new window to display our drawing. Since we're setting the coordinates for the lines only once in the constructor, the drawing does not change if paintComponent is called to refresh the drawing on the screen.

```
// Fig. 8.20: TestDraw.java
// Creating a JFrame to display a DrawPanel.
import javax.swing.JFrame;
```

Fig. 8.20 | Creating a JFrame to display a DrawPanel. (Part 1 of 2).