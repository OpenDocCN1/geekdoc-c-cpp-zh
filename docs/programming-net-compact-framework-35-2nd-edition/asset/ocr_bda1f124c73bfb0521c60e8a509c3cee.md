The DotControl class handles two events: MouseDown and Paint. Most of the work for these events is done by a helper class named Squares. The source code for the Squares class appears in Listing 11.11.

# LISTING 11.11: The Squares Class

```
public class Squares
{
    public int Width
    {
        get { return cxWidth; }
    }
    public int Height
    {
        get { return cyHeight; }
    }

    private int cxLeft = 15;
    private int cyTop = 15;
    private int cxWidth;
    private int cyHeight;
    const int cxLine = 20;
    const int cyLine = 20;
    const int cxBelta = 5;
    private Square [,] m_sqa;

    private Control m_ctrlParent;
    private Brush m_BrPlayer1;
    private Brush m_BrPlayer2;
    private Brush m_BrBackground = new _
        SolidBrush(SystemColors.Window);
    private Brush mbrBlack = new SolidBrush(Color.Black);
    private Point ptTest = new Point(0,0);
    Rectangle rc = new Rectangle(0, 0, 0, 0);
    private Size Size = new Size(4,4);

    Pen penLine = new Pen(Color.Black);

    public Squares(Control ctrlParent)
    {
        m_ctrlParent = ctrlParent;
    } // Squares()

    public bool SetGridSize(
        int cxNewWidth, // Width of array.
        int cyNewHeight // Height of array.
    )
    {
        // Temporary scratch space
    }
```