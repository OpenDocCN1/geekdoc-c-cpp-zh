```
```
// Bottom hit rectangle
m_asq[x,y].rcBottom =
    new Rectangle(xLeft + cxyDelta,
        yBottom - cxyDelta,
        cxTopBottom,
        cyTopBottom);
m_asq[x,y].bBottom = false;

// Left hit rectangle
m_asq[x,y].rcLeft =
    new Rectangle(xLeft - cxyDelta,
        yTop + cxyDelta,
        cxLeftRight,
        cyLeftRight);
m_asq[x,y].bLeft = false;
} // for y
} // for x

return true;
}
```
```

```
```
public bool
SetPlayerBrushes(
    Brush br1,      // Brush color for player 1
    Brush br2       // Brush color for player 2
    )
{
    m_brPlayer1 = br1;
    m_brPlayer2 = br2;
}
return true;
}
```
```

```
```
////////////////////////////////////////////////
public void
FillOnesquare(Graphics g, int x, int y)
{
    Brush brCurrent = m_brBackground;
    if (m_asq[x,y].iOwner == 1)
        brCurrent = m_brPlayer1;
    else if (m_asq[x,y].iOwner == 2)
        brCurrent = m_brPlayer2;
    g.FillRectangle(brCurrent, m_asq[x,y].rcMain);
}
continues
continued
// FillSquares -- Fill owned squares with a player's color.
//
```
```