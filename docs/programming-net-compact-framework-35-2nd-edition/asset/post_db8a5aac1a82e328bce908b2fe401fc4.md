

```
// Pen from a system color
Pen penCtrl = new Pen(SystemColors.ControlDark);

// Pen from a named color
Pen penRed = new Pen(Color.Red);

// Pen from an RGB value
Pen penBlue = new Pen(Color.FromArgb(0, 0, 255));
```

## 11.4.2 A Game: JaspersDots

While writing this book, we watched Paul's son, Jasper, playing a paper-and-pencil game with one of his friends. They were having so much fun that we decided to write a .NET Compact Framework version. The game was Dots, which may be familiar to some readers. In this two-person game, players take turns connecting dots that have been drawn in a grid. A player is awarded a point for drawing the last line that creates a box. We named our version of the game JaspersDots, in honor of Paul's son. The playing board for this game is drawn entirely with the following vector graphics methods:

- FillEllipse
- FillRectangle
- DrawLine
- DrawRectangle

This program provides extensive use of various Graphics objects including colors, pens, and brushes.

Figure 11.6 shows the New Game dialog box. Each player enters a name and picks a color to use for claimed squares. The default board size is 8 x 8, which can be overridden in the New Game dialog box (the maximum board size is 11 x 9).

The New Game dialog box is a simple dialog box drawn with regular controls, with one small enhancement: This dialog handles a Paint event, which draws a selection rectangle around each player's currently selected color. The set of available colors is drawn with Panel controls, five for each player. Listing 11.8 shows the source code for the event handlers for responding to the Click event for each set of Panel controls and to the Paint event for the New Game dialog box.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_645_0.png)

FIGURE 11.6: New Game Dialog Box for the JaspersDots Program

## LISTING 11.8: Paint and Click Event Handlers for the New Game Dialog Box

```
private void
Panel1_Click(object sender, EventArgs e)
{
    if (sender == (object)panel1)
        iColor1 = 0;
    else if (sender == (object)panel2)
        iColor1 = 1;
    else if (sender == (object)panel3)
        iColor1 = 2;
    else if (sender == (object)panel4)
        iColor1 = 3;
    else if (sender == (object)panel5)
        iColor1 = 4;

    // Redraw the window.
    Invalidate();
}

private void
Panel2_Click(object sender, EventArgs e)
{
    if (sender == (object)panelA)
        iColor2 = 0;
    else if (sender == (object)panelB)
        iColor2 = 1;
    else if (sender == (object)panelC)
        iColor2 = 2;
    else if (sender == (object)panelD)
        iColor2 = 3;
    else if (sender == (object)panelE)
        iColor2 = 4;
    // Redraw the window.
    Invalidate();
}

private void
GameNewDialog_Paint(object sender, PaintEventArgs e)
{
    Panel panel = panel1;
    // Player 1
    // What is the current player 1 panel?
    switch(Color1)
    {
    case 0:
        panel = panel1;
        break;
    case 1:
        panel = panel2;
        break;
    case 2:
        panel = panel3;
        break;
    case 3:
        panel = panel4;
        break;
    case 4:
        panel = panel5;
        break;
    }
    clr1 = panel.BackColor;

    // Draw a rectangle around the color selected by player 1.
    Pen penBlack = new Pen(Color.Black);
    Rectangle rc = new Rectangle(panel.Left - 3,
        panel.Top - 3,
        panel.Width + 5,
        panel.Height + 5);
    e.Graphics.DrawRectangle(penBlack, rc);
    rc.Inflate(1, 1);
    e.Graphics.DrawRectangle(penBlack, rc);
    rc.Inflate(1, 1);
    e.Graphics.DrawRectangle(penBlack, rc);

    // Player 2
    //
    // What is the current player 2 panel?
    switch(iColor2)
    {
    case 0:
        panel = panelA;
        break;
    case 1:
        panel = panelB;
        break;
    case 2:
        panel = panelC;
        break;
    case 3:
        panel = panelD;
        break;
    case 4:
        panel = panelE;
        break;
    }
    clr2 = panel.BackColor;

    // Draw a rectangle around the color selected by player 2.
    rc = new Rectangle(panel.Left - 3,
        panel.Top - 3,
        panel.Width + 5,
        panel.Height + 5);
    e.Graphics.DrawRectangle(penBlack, rc);
    rc.Inflate(1, 1);
    e.Graphics.DrawRectangle(penBlack, rc);
    rc.Inflate(1, 1);
    e.Graphics.DrawRectangle(penBlack, rc);
}
```

There is a bug in Visual Studio .NET that affects C# programmers. The bug is that supported events for certain controls do not appear in the Designer. You can, however, add an event handler manually. Inside the Visual Studio code editor, you type the control name, the event name, and the += operator, and IntelliSense helps by providing the rest.

In our JaspersDots game, we found that the Designer did not support the Click event for Panel controls. To create Click event handlers for the Panel controls in the New Game dialog box, we manually typed in event handler names, which IntelliSense completed for us. The resulting code appears in Listing 11.9.

## LISTING 11.9: Adding Event Handlers Manually

```
// Set up the Click handler for player 1 panels.
// Note: The Designer does not support this
// so we have to do it manually.
panel1.Click += new System.EventHandler(this.Panel1_Click);
panel2.Click += new System.EventHandler(this.Panel1_Click);
panel3.Click += new System.EventHandler(this.Panel1_Click);
panel4.Click += new System.EventHandler(this.Panel1_Click);
panel5.Click += new System.EventHandler(this.Panel1_Click);

// Set up the Click handler for player 2 panels.
// Note: The Designer does not support this
// so we have to do it manually.
panelA.Click += new System.EventHandler(this.Panel2_Click);
panelB.Click += new System.EventHandler(this.Panel2_Click);
panelC.Click += new System.EventHandler(this.Panel2_Click);
panelD.Click += new System.EventHandler(this.Panel2_Click);
panelE.Click += new System.EventHandler(this.Panel2_Click);
```

Figure 11.7 shows an example of the JaspersDots game in play. Each dot is drawn with a call to the FillEllipse method that is drawn in a bounding rectangle that is 4 pixels by 4 pixels. Players draw lines by clicking in the area between dots, and when a hit is detected a line is drawn by calling the DrawLine method. A player's claimed boxes are drawn with calls to the FillRectangle method.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_648_0.png)

Figure 11.7: JaspersDots with a Game under Way

The JaspersDots program uses a custom control for the game window, our DotControl class. Listing 11.10 shows the source code to the DotControl class.

## Listing 11.10: The DotControl Class

```
public class DotControl : System.Windows.Forms.Control
{
    private FormMain formParent;
    private Brush m_brPlayer1;
    private Brush m_brPlayer2;
    private Squares sq;

    public DotControl(FormMain form)
    {
        formParent = form;

        formParent.Controls.Add(this);
        this.Paint += new
            PaintEventHandler(this.DotControl_Paint);
        this.MouseDown += new
            MouseEventHandler(this.DotControl_MouseDown);

        this.Left = 0;
        this.Top = 64;
        this.Width = 240;
        this.Height = 240;

        sq = new Squares(this);
    }

    public bool SetGridSize(int cxWidth, int cyHeight)
    {
        return sq.SetGridSize(cxWidth, cyHeight);
    }

    public bool SetPlayerColors(Color clr1, Color clr2)
    {
        m_brPlayer1 = new SolidBrush(clr1);
        m_brPlayer2 = new SolidBrush(clr2);

        return sq.SetPlayerBrushes(m_brPlayer1, m_brPlayer2);
    }

    private void
    DotControl_MouseDown(object sender, MouseEventArgs e)
    {
        // Check result.
        int iResult = sq.HitTest(e.X, e.Y,
            formParent.CurrentPlayer);

        // Click on the available line, no score.
        if (iResult == 1)
        {
            formParent.NextPlayer();
        }

        // Click on the available line, score.
        if (iResult == 2)
        {
            int iScore1 = sq.GetScore(1);
            formParent.DisplayScore(1, iScore1);
            int iScore2 = sq.GetScore(2);
            formParent.DisplayScore(2, iScore2);

            int count = sq.Height * sq.Width;
            if (iScore1 + iScore2 == count)
            {
                string strResult = null;

                if (iScore1 > iScore2)
                    strResult = "Player 1 wins !";
                else if (iScore1 < iScore2)
                    strResult = "Player 2 wins !";
                else
                    strResult = "Tie Game ! ";

                MessageBox.Show(strResult, "JaspersDots");
            }
        }
    }

    private void DotControl_Paint(object sender, PaintEventArgs e)
    {
        // Fill squares which players now own.
        sq.FillSquares(e.Graphics);

        // Draw lines which players have selected.
        sq.DrawLines(e.Graphics);

        // Draw dots in grid.
        sq.DrawDots(e.Graphics);
    }
} // class
```
