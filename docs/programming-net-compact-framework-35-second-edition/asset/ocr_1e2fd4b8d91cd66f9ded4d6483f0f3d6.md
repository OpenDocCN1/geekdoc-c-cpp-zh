```
public void DrawDots (Graphics g)
{
    // Draw array of dots.
    int x, y;
    for (x = 0; x <= cxWidth; x++)
    {
        for (y = 0; y <= cyHeight; y++)
        {
            ptTest.X = (cxLeft - 2) + x * cxLine;
            ptTest.Y = (cyTop - 2) + y * cyLine;
            rc.Location = ptTest;
            rc.Size = szDot;
            g.FillEllipse(HbrBlack, rc);
        }
    }
} // DrawDots
```

```
public enum Side
{
    None,
    Left,
    Top,
    Right,
    Bottom
}
```

```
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
            if (m_asq[x,y].iOwner != 0)
                continue;
            // Otherwise check for lines against point.
            if (m_asq[x,y].rcTop.Contains(xIn, yIn))
            {
```