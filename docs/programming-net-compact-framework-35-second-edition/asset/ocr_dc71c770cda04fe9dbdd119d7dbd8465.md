```
Rectangle rcTemp = new Rectangle(0,0,0,0);
Point ptTemp = new Point(0,0);
Size szTemp = new Size(0,0);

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
m_asq[x,y].iOwner = 0; // No owner.
int xLeft = cxLeft + x * cxLine;
int yTop = cyTop + y * cyLine;
int xRight = cxLeft + (x+1) * cxLine;
int yBottom = cyTop + (y+1) * cyLine;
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
m_asq[x,y].rcMain = rcTemp;

// Top hit rectangle
m_asq[x,y].rcTop =
new Rectangle(xLeft + cxDelta,
yTop - cyDelta,
cxTopBottom,
cyTopBottom);
m_asq[x,y].bTop = false;

// Right hit rectangle
m_asq[x,y].rcRight =
new Rectangle(xRight - cxDelta,
yTop - cyDelta,
cxTopBottom,
cyTopBottom);
m_asq[x,y].iHigh = false;
```