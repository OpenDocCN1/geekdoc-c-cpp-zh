
JaspersDots程序为游戏窗口使用了一个自定义控件，即我们的DotControl类。清单11.10显示了DotControl类的源代码。

## 清单 11.10：DotControl 类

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
        this.Paint += new PaintEventHandler(this.DotControl_Paint);
        this.MouseDown += new MouseEventHandler(this.DotControl_MouseDown);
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

    private void DotControl_MouseDown(object sender, MouseEventArgs e)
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
                    strResult = "Player 1 wins! ";
                else if (iScore1 < iScore2)
                    strResult = "Player 2 wins! ";
                else
                    strResult = "Tie Game! ";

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

DotControl 类处理两个事件：MouseDown 和 Paint。这些事件的大部分工作由名为 Squares 的辅助类完成。Squares 类的源代码出现在清单 11.11 中。

## 清单 11.11：Squares 类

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
    const int cxDelta = 5;
    const int cyDelta = 5;
    private Square[,] m_asq;

    private Control m_ctrlParent;
    private Brush m_brPlayer1;
    private Brush m_brPlayer2;
    private Brush m_brBackground = new SolidBrush(SystemColors.Window);
    private Brush hbrBlack = new SolidBrush(Color.Black);
    private Point ptFirst = new Point(0, 0);
    Rectangle rc = new Rectangle(0, 0, 0, 0);
    Size szDot = new Size(4, 4);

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
        Rectangle rcTemp = new Rectangle(0, 0, 0, 0);
        Point ptTemp = new Point(0, 0);
        Size szTemp = new Size(0, 0);

        // Set up an array to track squares.
        cxWidth = cxNewWidth;
        cyHeight = cyNewHeight;
        m_asq = new Square[cxWidth, cyHeight];
        if (m_asq == null)
            return false;

        int x, y;
        for (x = 0; x < cxWidth; x++)
        {
            for (y = 0; y < cyHeight; y++)
            {
                m_asq[x, y].iOwner = 0; // No owner.
                int xLeft = cxLeft + x * cxLine;
                int yTop = cyTop + y * cyLine;
                int xRight = cxLeft + (x + 1) * cxLine;
                int yBottom = cyTop + (y + 1) * cyLine;
                int cxTopBottom = cxLine * (2 * cxDelta);
                int cyTopBottom = cyDelta * 2;
                int cxLeftRight = cxDelta * 2;
                int cyLeftRight = cxLine - (2 * cxDelta);

                // Main rectangle
                ptTemp.X = xLeft + 1;
                ptTemp.Y = yTop + 1;
                szTemp.Width = xRight - xLeft - 1;
                szTemp.Height = yBottom - yTop - 1;
                rcTemp.Location = ptTemp;
                rcTemp.Size = szTemp;
                m_asq[x, y].rcMain = rcTemp;

                // Top hit rectangle
                m_asq[x, y].rcTop =
                    new Rectangle(xLeft + cxDelta,
                                  yTop - cyDelta,
                                  cxTopBottom,
                                  cyTopBottom);
                m_asq[x, y].bTop = false;

                // Right hit rectangle
                m_asq[x, y].rcRight =
                    new Rectangle(xRight - cxDelta,
                                  yTop - cyDelta,
                                  cxTopBottom,
                                  cyTopBottom);
                m_asq[x, y].bRight = false;

                // Bottom hit rectangle
                m_asq[x, y].rcBottom =
                    new Rectangle(cxLeft + cxDelta,
                                  yBottom - cyDelta,
                                  cxTopBottom,
                                  cyTopBottom);
                m_asq[x, y].bBottom = false;

                // Left hit rectangle
                m_asq[x, y].rcLeft =
                    new Rectangle(cxLeft - cxDelta,
                                  yTop + cxDelta,
                                  cxLeftRight,
                                  cyLeftRight);
                m_asq[x, y].bLeft = false;
            } // for y
        } // for x
        return true;
    }

    public bool
    SetPlayerBrushes(
        Brush br1,    // Brush color for player 1
        Brush br2     // Brush color for player 2
    )
    {
        m_brPlayer1 = br1;
        m_brPlayer2 = br2;

        return true;
    }

    // ----------------------------------------------------------------
    public void
    FillOneSquare(Graphics g, int x, int y)
    {
        Brush brCurrent = m_brBackground;
        if (m_asq[x, y].iOwner == 1)
            brCurrent = m_brPlayer1;
        else if (m_asq[x, y].iOwner == 2)
            brCurrent = m_brPlayer2;
        g.FillRectangle(brCurrent, m_asq[x, y].rcMain);
    }

    // FillSquares -- Fill owned squares with a player's color.
    //
    public void
    FillSquares(Graphics g)
    {
        int x, y;
        for (x = 0; x < cxWidth; x++)
        {
            for (y = 0; y < cyHeight; y++)
            {
                if (m_asq[x, y].iOwner == 0)
                {
                    FillOneSquare(g, x, y);
                }
            }
        }
    } // method: FillSquares

    // DrawOneLineSet
    //
    public void DrawOneLineSet(Graphics g, int x, int y)
    {
        int xLeft = cxLeft + x * cxLine;
        int yTop = cyTop + y * cyLine;
        int xRight = cxLeft + (x + 1) * cxLine;
        int yBottom = cyTop + (y + 1) * cyLine;

        if (m_asq[x, y].bTop)
            g.DrawLine(penLine, xLeft, yTop, xRight, yTop);
        if (m_asq[x, y].bRight)
            g.DrawLine(penLine, xRight, yTop, xRight, yBottom);
        if (m_asq[x, y].bBottom)
            g.DrawLine(penLine, xRight, yBottom, xLeft, yBottom);
        if (m_asq[x, y].bLeft)
            g.DrawLine(penLine, xLeft, yBottom, xLeft, yTop);
    } // DrawOneLineSet()

    // DrawLines -- Draw lines which have been hit.
    //
    public void DrawLines(Graphics g)
    {
        int x, y;
        for (x = 0; x < cxWidth; x++)
        {
            for (y = 0; y < cyHeight; y++)
            {
                DrawOneLineSet(g, x, y);
            }
        }
    } // DrawLines()

    public void DrawDots(Graphics g)
    {
        // Draw array of dots.
        int x, y;
        for (x = 0; x <= cxWidth; x++)
        {
            for (y = 0; y <= cyHeight; y++)
            {
                ptFirst.X = (cxLeft - 2) + x * cxLine;
                ptFirst.Y = (cyTop - 2) + y * cyLine;
                rc.Location = ptFirst;
                rc.Size = szDot;
                g.FillEllipse(hbrBlack, rc);
            }
        }
    } // DrawDots

    public enum Side
    {
        None,
        Left,
        Top,
        Right,
        Bottom
    }

    //
    // HitTest - Check whether a point hits a line.
    // Return values:
    // 0 = miss
    // 1 = hit a line
    // 2 = hit and completed a square.
    public int HitTest(int xIn, int yIn, int iPlayer)
    {
        int x, y;
        bool bMti1 = false;
        bool bMti2 = false;
        Side sideHit = Side.None;
        for (x = 0; x < cxWidth; x++)
        {
            for (y = 0; y < cyHeight; y++)
            {
                // If already owned, do not check.
                if (m_asq[x, y].iOwner != 0)
                    continue;
                // Otherwise check for lines against point.
                if (m_asq[x, y].rcTop.Contains(xIn, yIn))
                {
```
