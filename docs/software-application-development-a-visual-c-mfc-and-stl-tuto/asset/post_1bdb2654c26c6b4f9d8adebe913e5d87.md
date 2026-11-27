
Now add a new public member function to the CSystemModel class with the prototype: void CSystemModel::DrawSystemModel(CDC *pDC). Edit the function as shown in the following to iterate through the block list calling DrawBlock() on the pointer-to-CBlock.

```cpp
void CSystemModel::DrawSystemModel(CDC *pDC)
{
    // Iterates through the SystemModel lists drawing the stored entities.
    // -- Draw Blocks
    list<CBlock*> :: iterator it_blk; // local iterator
    list<CBlock*> blk_list; // local block list
    blk_list = GetBlockList();
    // Iterate through the list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        (*it_blk)->DrawBlock(pDC); // DrawBlock() called on the
        // ptr-to-CBlock
    }
    // -- Draw Connections (to do)
    /*list<CConnection*> :: iterator it_con; // local iterator
    list<CConnection*> con_list; // local connection list
    con_list = GetConnectionList();
    // Iterate through the list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        (*it_con)->DrawConnection(pDC);
    }
    */
}
```

Now, add a new public member function to the CBlock class with the prototype: void CBlock::DrawBlock(CDC *pDC). This function will be made virtual and needs to be overridden later, but for now edit it as follows. Its contents will be commented out later.

```cpp
void CBlock::DrawBlock(CDC *pDC)
{
    // WARNING! THIS FN WILL BE MADE VIRTUAL AND IS TO BE OVERRIDDEN BY
    // ALL DERIVED CLASSES THAT DRAW OBJS.
    EBlockShape e_blk_shape; // enum block shape: ellipse, rectangle,
    // triangle.
    //AfxMessageBox("\n CBlock::DrawBlock()\n", MB_OK, 0);
    // Get the EBlockShape of the current block via the member obj.
    CBlockShape m_BlockShape;
    e_blk_shape = m_BlockShape.GetBlockShapeType();
    switch(e_blk_shape)
    {
    case e_ellipse:
        DrawEllipseBlock(pDC);
        break;
    case e_rectangle:
        DrawRectangleBlock(pDC);
        break;
    case e_triangle:
        DrawTriangleBlock(pDC);
        break;

    default:
        // Inform user of switch default
        //DrawRectangleBlock(pDC);
        //AfxMessageBox("\n CBlock::DrawBlock(), switch(e_blk_shape)
        default case\n", MB_OK, 0);
        break;
        // end switch
    }
}
```

The developer will notice the call to GetBlockShapeType() in the DrawBlock() function given earlier. Hence, add a public constant member function to the CBlockShape class with the prototype: EBlockShape CBlockShape::GetBlockShapeType(void) const. Edit this function as follows.

```cpp
EBlockShape CBlockShape::GetBlockShapeType() const
{
    return m_eBlockShape;
}
```

## 3.4.2 DRAWING AN ELLIPSE BLOCK

To draw an Ellipse block, used in the drawing of a Sum block, add a new public member function to the CBlock class with prototype: void CBlock::DrawEllipseBlock(CDC *pDC). Edit the function as follows.

```cpp
void CBlock::DrawEllipseBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context" (CDC)
    double l_width = m_BlockShape.GetBlockWidth();
    CPoint bottom_right;
    CPoint top_left;
    // Create a pen
    CPen lpen(PS_SOLID, m_iPenWidth, m_iPenColor);
    // Set the new pen as the drawing obj.
    CPen *pOldPen = pDC->SelectObject(&lpen);
    // Draw the ellipse
    top_left.x = (int) (m_ptBlockPosition.x - l_width*0.5);
    top_left.y = (int) (m_ptBlockPosition.y - l_width*0.5);
    bottom_right.x = (int) (m_ptBlockPosition.x + l_width*0.5);
    bottom_right.y = (int) (m_ptBlockPosition.y + l_width*0.5);
    pDC->Ellipse(top_left.x, top_left.y, bottom_right.x, bottom_right.y);
    // Reset the prev. pen
    pDC->SelectObject(pOldPen);
}
```

The developer will notice that the block width is obtained by a call to GetBlockWidth(). Hence, add a public constant member function to the CBlockShape class, with the prototype: double CBlockShape::GetBlockWidth(void) const. Edit the function as shown in the following.

```cpp
double CBlockShape::GetBlockWidth() const
{
    return m_dBlockWidth;
}
```

The developer will also see that a pen is created using the statement: CPen lpen(PS_SOLID, m_iPenWidth, m_iPenColor). Because "m_iPenWidth" and "m_iPenColor" are new integer variables, they must be added (privately) to the CBlock class. Default initialization of the "m_iPenWidth" and "m_iPenColor" member variables can be done in the CBlock constructor, i.e., "m_iPenWidth = 1", and "m_iPenColor = RGB(0,0,255)".

In addition, the following constant functions need to be added to the CBlock class, int GetBlockWidth() const and int GetPenColor() const, to return the "m_iPenWidth" and "m_iPenColor" variable values, respectively. Edit these functions as follows.

```cpp
int CBlock::GetPenWidth() const
{
    return m_iPenWidth;
}
```

```cpp
int CBlock::GetPenColor() const
{
    return m_iPenColor;
}
```

Note that as "m_iPenWidth" and "m_iPenColor" are both member variables of CBlock, then GetPenWidth() and GetPenColor() do not need to be called prior to the pen creation statement given earlier, since DrawEllipseBlock() is itself a member function of the CBlock class: these accessor functions are added for possible future use.

Note also that the new pen is set as the drawing object as follows, i.e., CPen *pOldPen = pDC->SelectObject(lpen). The Microsoft Developer Network (MSDN) Library Help feature indicates that the return type of the SelectObject() function is a "pointer to the object being replaced" [2]; i.e., "pOldPen" holds a pointer to the previous pen. Later, after all drawing is completed using the new "lpen" object, the old pen is restored through the call: pDC->SelectObject(pOldPen).

## 3.4.3 DRAWING A RECTANGLE BLOCK

The rectangle shape is most commonly used in block drawing, since all but the Sum and Gain blocks are rectangular. Add a new public member function to the CBlock class with prototype: void CBlock::DrawRectangleBlock(CDC *pDC). Edit this function as shown.

```cpp
void CBlock::DrawRectangleBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context"
    // (CDC)
    CPoint top_left;    // top left cnr. of rectangle
    CPoint top_right;   // top right cnr. of rectangle
    CPoint bottom_right; // bottom right cnr. of rectangle
    CPoint bottom_left; // bottom left cnr. of rectangle
    double l_width = m_BlockShape.GetBlockWidth();
    // Assign vals to the cnr. pts.
    top_left.x = m_ptBlockPosition.x - l_width*0.5;
    top_left.y = m_ptBlockPosition.y - l_width*0.5;
    top_right.x = m_ptBlockPosition.x + l_width*0.5;
    top_right.y = m_ptBlockPosition.y - l_width*0.5;
    bottom_right.x = m_ptBlockPosition.x + l_width*0.5;
    bottom_right.y = m_ptBlockPosition.y + l_width*0.5;
    bottom_left.x = m_ptBlockPosition.x - l_width*0.5;
    bottom_left.y = m_ptBlockPosition.y + l_width*0.5;

    // Create a pen
    CPen iPen(PS_SOLID, m_iPenWidth, m_iPenColor);

    // Set the new pen as the drawing object.
    CPen *pOldPen = pDC->SelectObject(&iPen);

    // Draw the rectangle, clockwise.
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

## 3.4.4 DRAWING A TRIANGLE BLOCK

The triangle shape is used for the display of only the triangular Gain block. Add a new public member function to the CBlock class with the prototype: void CBlock::DrawTriangleBlock(CDC *pDC). Edit the code as shown in the following to draw the triangle using the block's position, "m_ptBlockPosition", and the direction, "e_triangle_direction", in which the block is oriented.

```cpp
void CBlock::DrawTriangleBlock(CDC *pDC)
{
    // Note: pDC is a ptr to the device context of "Class Device Context" (CDC)
    CPoint A; // vertex A of the equilateral triangle.
    CPoint B; // vertex B of the equilateral triangle that points in the direct of m_eBlockDirection.
    CPoint C; // vertex C of the equilateral triangle.
    double d; // opp side length of a subtriangle with hypotenuse h, and base length l_width*0.5.
    double h; // hypotenuse of a subtriangle with opp. side length d and base length l_width*0.5.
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
