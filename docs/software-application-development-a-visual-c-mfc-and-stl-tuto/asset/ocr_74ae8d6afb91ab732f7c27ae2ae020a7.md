```
top_right.y = m_ptBlockPosition.y - 1_width*0.5;
bottom_right.x = m_ptBlockPosition.x + 1_width*0.5;
bottom_right.y = m_ptBlockPosition.y + 1_width*0.5;
bottom_left.x = m_ptBlockPosition.x - 1_width*0.5;
bottom_left.y = m_ptBlockPosition.y + 1_width*0.5;

// Create a pen
CPen iPen(PS_SOLID, pen_width, pen_color);

// Set the new pen as the drawing object.
CPen *pOldPen = pDC->SelectObject(&ipen);

// Draw the rectangle, clockwise)
pDC->MoveTo(top_left);
pDC->LineTo(top_right);
pDC->LineTo(bottom_right);
pDC->LineTo(bottom_right);
pDC->LineTo(bottom_left);
pDC->LineTo(top_left);

// Reset the prev. pen
pDC->SelectObject(pOldPen);
}
```

# 3.4.4 DRAWING A TRIANGLE BLOCK

The triangle shape is used for the display of only the triangular Gain block. Add a new public member function to the CBlock class with the prototype: void CBlock::DrawTriangleBlock(CDC *pDC). Edit the code as shown in the following to draw the triangle using the block's position, "m_ptBlockPosition", and the direction, "e_triangle_direction", in which the block is oriented.

```
void CBlock::DrawTriangleBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context" (CDC)
    CPoint A; // vertex A of the equilateral triangle.
    CPoint B; // vertex B of the equilateral triangle that points in the direct of m_eBlockDirection.
    CPoint C; // vertex C of the equilateral triangle.
    double d; // opp side length of a subtriangle with hypotenuse h, and base length 1_width*0.5.
    double h; // hypotenuse of a subtriangle with opp. side length d and base length 1_width*0.5.
    double length; // length of side of triangle
    double width; // width of side of triangle
    double length = m_BlockShape.GetBlockWidth(); // equilateral triangle side length
    EBlockDirection e_triangle_dir = m_BlockShape.GetBlockDirection(); // direction of vertex B

    // Assign vals to subtriangle paras d and h.
    length = 1.0*width; // length of side of triangle
    d = length*0.2887; // d = (length*0.5)*tan(30)
    h = length*0.5773; // h = (length*0.5)*(1/cos(30))

    // Get A, B, and C vertices given triangle block direc.
    switch(e_triangle_dir)
    {
    case e_left: // vertex B pts. to the left
        A.x = m_ptBlockPosition.x + d;
        A.y = m_ptBlockPosition.y + length*0.5;

```