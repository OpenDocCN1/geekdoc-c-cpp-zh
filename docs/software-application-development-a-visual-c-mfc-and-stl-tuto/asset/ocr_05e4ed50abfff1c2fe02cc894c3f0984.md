```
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
```

The developer will notice the call to GetBlockShapeType() in the DrawBlock() function given earlier. Hence, add a public constant member function to the CBlockShape class with the prototype: EBlockShape CBlockShape::GetBlockShapeType(void) const. Edit this function as follows.

```
EBlockShape CBlockShape::GetBlockShapeType() const
{
    return m_eBlockShape;
}
```

# 3.4.2 DRAWING AN ELLIPSE BLOCK

To draw an Ellipse block, used in the drawing of a Sum block, add a new public member function to the CBLock class with prototype: void CBLock::DrawEllipseBlock(CDC *pDC). Edit the function as follows.

```
void CBLock::DrawEllipseBlock(CDC *pDC)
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