
for (i=9; i<11; i++)
{
    pDC->LineTo(pt_array[i]);
}
pDC->LineTo(pt_array[13]);
for (i=14; i<16; i++)
{
    pDC->LineTo(pt_array[i]);
}
pDC->LineTo(pt_array[12]);
pDC->LineTo(pt_array[11]);
pDC->LineTo(pt_array[8]);
// Pseudo text pts
pen_color = RGB(120,120,120);
CPen new_pen(PS_SOLID, pen_width, pen_color);
pDC->SelectObject(&new_pen);
pDC->MoveTo(pt_array[16]);
pDC->LineTo(pt_array[17]);
pDC->MoveTo(pt_array[18]);
pDC->LineTo(pt_array[19]);
// Declare and create the brush, and fill in the ellipse: green dot
pDC->SelectObject(&pen);
pen_color = RGB(0, 255, 0);
CBrush ISolidBrush(pen_color);
CBrush *pOldBrush = pDC->SelectObject(&ISolidBrush);
pDC->Ellipse(dot_top_left.x, dot_top_left.y, dot_bottom_right.x,
    dot_bottom_right.y);
// Reset the prev. pen and brush
pDC->SelectObject(pOldPen);
pDC->SelectObject(pOldBrush);
}

## 3.6.1.9 CSignalGeneratorBlock::DrawBlock()

Add a public virtual member function to the CSignalGeneratorBlock class with the prototype, virtual void CSignalGeneratorBlock::DrawBlock(CDC *pDC), and edit it as follows.

```
void CSignalGeneratorBlock::DrawBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context"
    (CDC)
    int i;
    int pen_color;    // color of pen
    int pen_width;    // width of pen
    double pi = PI;   // pi rounded
    double width;     // width of block
    double degree;    // angle theta in degrees
    double radian;    // angle theta in radians
    CPoint fn1[361];   // function 1 of theta (sin)
    CPoint fn2[361];  // function 2 of theta (cos)
    CPoint blk_posn;  // local blk_posn var. that is assigned
    m_ptBlockPosition of CBlock
    // AfxMessageBox("\n CSignalGeneratorBlock::DrawBlock() \n", MB_OK, 0);
    // Get CBlock and CBlockShape vars.
}
```

```
blk_posn = GetBlockPosition();
width = GetBlockShape().GetBlockWidth();
// Generate functional eval of pts for sine and cosine curves
for(i=0; i<361; i++)
{
    degree = i;
    radian = (pi/180)*degree;
    fn1[i].x = ((degree - 180)/360)*width; // ((degree - 180)/360)
    scales the angle val bw. [-0.5,0.5]
    fn1[i].y = sin(radian) * (-0.4)*width; // (-0.4)*width scales
    the curve the right way around
    fn2[i].x = ((degree - 180)/360)*width; // ((degree - 180)/360)
    scales the angle val bw. [-0.5,0.5]
    fn2[i].y = cos(radian) * (-0.4)*width; // (-0.4)*width scales the
    curve the right way around
}
// Add the blk posn to the pts.
for(i=0; i<361; i++)
{
    fn1[i].x = blk_posn.x + fn1[i].x;
    fn1[i].y = blk_posn.y + fn1[i].y;
    fn2[i].x = blk_posn.x + fn2[i].x;
    fn2[i].y = blk_posn.y + fn2[i].y;
}
// Chain up to CBlock for primitive drawing
CBlock::DrawRectangleBlock(pDC);
// Create a pen
pen_width = GetPenWidth();
//pen_color = GetPenColor();
pen_color = RGB(0,255,0); // green
CPen iPen(PS_SOLID, pen_width, pen_color);
// Create a new pen
pen_color = RGB(255,0,0); // red
CPen iNew_pen(PS_SOLID, pen_width, pen_color);
// Set the new pen as the drawing object.
CPen *pOldPen = pDC->SelectObject(&iPen);
// Draw the sine curve
pDC->MoveTo(fn1[0]);
for(i=1; i<361; i++)
{
    pDC->LineTo(fn1[i]);
}
// Draw the cosine curve
pDC->SelectObject(&iNew_pen); // select the pen that's red.
pDC->MoveTo(fn2[0]);
for(i=1; i<361; i++)
{
    pDC->LineTo(fn2[i]);
}
// Reset the prev. pen
pDC->SelectObject(pOldPen);
}
```

## 3.6.1.10 CSubsystemBlock::DrawBlock()

Add a public virtual member function to the CSubsystemBlock class, with the prototype, virtual void CSubsystemBlock::DrawBlock(CDC *pDC), and edit it as follows.

```
void CSubsystemBlock::DrawBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context"
    // (CDC)
    int i;
    int pen_color;        // color of pen
    int pen_width;        // width of pen
    double width;
    CPoint pt_array[18];  // array of CPoints to draw the block graphics
    CPoint blk_posn;      // local blk_posn var. that is assigned
    m_ptBlockPosition of CBlock
    // AfxMessageBox("\n CSubsystemBlock::DrawBlock() \n", MB_OK, 0);
    // Get CBlock and CBlockShape vars.
    blk_posn = GetBlockPosition();
    width = GetBlockShape().GetBlockWidth();
    // Pt arrays coords.
    pt_array[0].x = -0.4*width;
    pt_array[0].y = -0.4*width;
    pt_array[1].x = -0.1*width;
    pt_array[1].y = pt_array[0].y;
    pt_array[2].x = pt_array[1].x;
    pt_array[2].y = -0.1*width;
    pt_array[3].x = pt_array[0].x;
    pt_array[3].y = pt_array[2].y;
    pt_array[4].x = 0.1*width;
    pt_array[4].y = 0.1*width;
    pt_array[5].x = 0.4*width;
    pt_array[5].y = pt_array[4].y;
    pt_array[6].x = pt_array[5].x;
    pt_array[6].y = 0.4*width;
    pt_array[7].x = pt_array[4].x;
    pt_array[7].y = pt_array[6].y;
    pt_array[8].x = pt_array[7].x;
    pt_array[8].y = -0.25*width;
    pt_array[9].x = 0.25*width;
    pt_array[9].y = pt_array[8].y;
    pt_array[10].x = pt_array[9].x;
    pt_array[10].y = 0.1*width;
    pt_array[11].x = 0.1*width;
    pt_array[11].y = 0.25*width;
    pt_array[12].x = -0.25*width;
    pt_array[12].y = pt_array[11].y;
    pt_array[13].x = pt_array[12].x;
    pt_array[13].y = -0.1*width;
    pt_array[14].x = pt_array[0].x;
    pt_array[14].y = -0.25*width;
    pt_array[15].x = -0.5*width;
    pt_array[15].y = pt_array[14].y;
    pt_array[16].x = pt_array[5].x;
    pt_array[16].y = 0.25*width;
    pt_array[17].x = 0.5*width;
    pt_array[17].y = pt_array[16].y;
    // Add the blk posn to the pts*width.
    for(i=0; i<18; i++)
    {
        pt_array[i].x = blk_posn.x + pt_array[i].x;
        pt_array[i].y = blk_posn.y + pt_array[i].y;
    }
    // Chain up to CBlock for primitive drawing
    CBlock::DrawRectangleBlock(pDC);
    // Create a pen
    pen_width = GetPenWidth();
    pen_color = GetPenColor();
    CPen lpen(PS_SOLID, pen_width, pen_color);
    // Create a new pen
    pen_color = RGB(0,255,0); // green
    CPen lnewpen(PS_SOLID, pen_width, pen_color);
    // Set the new pen as the drawing obj.
    CPen *pOldPen = pDC->SelectObject(&lpen);
    // Draw the i/o blocks
    pDC->MoveTo(pt_array[0]);
    for(i=1; i<4; i++)
    {
        pDC->LineTo(pt_array[i]);
    }
    pDC->LineTo(pt_array[0]);
    pDC->MoveTo(pt_array[4]);
    for(i=4; i<8; i++)
    {
        pDC->LineTo(pt_array[i]);
    }
    pDC->LineTo(pt_array[4]);
    // Draw the connecting wires
    pDC->SelectObject(&lnewpen); // select the pen that's red.
    pDC->MoveTo(pt_array[8]);
    pDC->LineTo(pt_array[9]);
    pDC->LineTo(pt_array[10]);
    pDC->MoveTo(pt_array[11]);
    pDC->LineTo(pt_array[12]);
    pDC->LineTo(pt_array[13]);
    pDC->MoveTo(pt_array[14]);
    pDC->LineTo(pt_array[15]);
    pDC->MoveTo(pt_array[16]);
    pDC->LineTo(pt_array[17]);
    // Reset the prev. pen
    pDC->SelectObject(pOldPen);
}
```

## 3.6.1.11 CSubsystemInBlock::DrawBlock()

Add a public virtual member function to the CSubsystemInBlock class with the prototype, virtual void CSubsystemInBlock::DrawBlock(CDC *pDC), and edit it as follows.

```
void CSubsystemInBlock::DrawBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context"
    (CDC)

    int i;

    int pen_color;        // color of pen
    int pen_width;        // width of pen
    double width;
    CPoint pt_array[18];  // array of CPoints to draw the block graphics
    CPoint blk_posn;      // local blk_posn var. that is assigned
    m_ptBlockPosition of CBlock

    //AfxMessageBox("\n CSubsystemInBlock::DrawBlock()\n", MB_OK, 0);

    // Get CBlock and CBlockShape vars.
    blk_posn = GetBlockPosition();
    width = GetBlockShape().GetBlockWidth();

    // Pt arrays coords.
    pt_array[0].x = -0.4*width;
    pt_array[0].y = -0.4*width;
    pt_array[1].x = -0.1*width;
    pt_array[1].y = pt_array[0].y;
    pt_array[2].x = pt_array[1].x;
    pt_array[2].y = -0.1*width;
    pt_array[3].x = pt_array[0].x;
    pt_array[3].y = pt_array[2].y;
    pt_array[4].x = 0.1*width;
    pt_array[4].y = 0.1*width;
    pt_array[5].x = 0.4*width;
    pt_array[5].y = pt_array[4].y;
    pt_array[6].x = pt_array[5].x;
    pt_array[6].y = 0.4*width;
    pt_array[7].x = pt_array[3].x;
    pt_array[7].y = pt_array[6].y;
    pt_array[8].x = -0.1*width;
    pt_array[8].y = -0.25*width;
    pt_array[9].x = 0.25*width;
    pt_array[9].y = pt_array[8].y;
    pt_array[10].x = pt_array[9].x;
    pt_array[10].y = 0.1*width;
    pt_array[11].x = 0.1*width;
    pt_array[11].y = 0.25*width;
    pt_array[12].x = -0.25*width;
    pt_array[12].y = pt_array[11].y;

    // modified from CSubsystemBlock::DrawBlock() to be on side of
    // "input" triangle
    pt_array[13].x = pt_array[12].x;
    pt_array[13].y = -(0.1+0.075)*width;
    // end modification

    pt_array[14].x = pt_array[0].x;
    pt_array[14].y = -0.25*width;
    pt_array[15].x = -0.5*width;
    pt_array[15].y = pt_array[14].y;
    pt_array[16].x = pt_array[5].x;
    pt_array[16].y = 0.25*width;
}
```
