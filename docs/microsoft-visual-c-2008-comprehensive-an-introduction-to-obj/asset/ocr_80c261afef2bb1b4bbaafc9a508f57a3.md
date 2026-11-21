# CREATING SIMPLE ANIMATION

In the next steps, you will create a simple animation of a small rectangle traveling across the screen.

To create an application with animation:

+   1. Open a new file in your text editor and enter the first few lines of a program that will show a traveling rectangle:

```
using System;
using System.Windows.Forms;
using System.Drawing;
using System.Threading;
public class Traveling : Form
{
```

+   2. Declare the constants and variables the program will use. The time, milliseconds, and TIMELIMIT values will control the timing of the movement in the program. The SIZE, MARKER, and GAP constants control the screen and rectangle size and the distance between the rectangles.

```
static Random time = new Random();
static int milliseconds;
const int TIMELIMIT = 50;
const int SIZE = 350;
const int MARKER = 16;
const int GAP = 8;
```

+   3. Add the constructor to set the Frame's size and color:

```
public Traveling()
{
    this.Size = new System.Drawing.Size(SIZE, SIZE);
    this.BackColor = Color.White;
}
```

+   4. Start the OnPaint() method by declaring variables for the x- and y-coordinates, getting a Graphics object, and instantiating a brush:

```
protected override void OnPaint(PaintEventArgs e)
{
    int x = 0, y = 0;
    Graphics gr = e.Graphics;
    SolidBrush brush = new SolidBrush(Color.Black);
```

+   5. Start a nested loop. Painting will continue while the y-coordinate of the image is less than the height of the Frame. An inner loop continues while x is less than the width of the Frame. Execution pauses for a short time to give the viewer's eyes a chance to see the image. Without the pause, the actions would happen so quickly that the user would not be able to discern them. Then, use a white brush to paint a small rectangle in the Frame's background color, increase the x-coordinate slightly, and paint a small rectangle with the same