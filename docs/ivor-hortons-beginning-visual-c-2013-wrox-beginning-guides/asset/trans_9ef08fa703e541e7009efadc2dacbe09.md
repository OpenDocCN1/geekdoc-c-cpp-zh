

```cpp
// Create a pen for this object and initialize it
CPen aPen;
CreatePen(aPen);

CPen* pOldPen = pDC->SelectObject(&aPen); // Select the pen

// Now draw the curve
pDC->MoveTo(m_StartPoint);
for (const auto& point : m_Points)
    pDC->LineTo(point);

pDC->SelectObject(pOldPen); // Restore the old pen
```

The Draw() function has to provide for a curve with an arbitrary number of points. Once the pen has been set up, the first step is to move the current position in the device context to m_StartPoint. Line segments for the curve are drawn in the for loop, one segment for each point in the vector. A LineTo() operation moves the current position to the end of the line it draws, so each function call draws a line from the current position to the next point in the vector. In this way, you draw all the segments that make up the curve.

You can implement the AddSegment() function like this:

```cpp
// Add a segment to the curve
void CCurve::AddSegment(const CPoint& point)
{
    m_Points.push_back(point); // Add the point to the end

    // Modify the enclosing rectangle for the new point
    m_EnclosingRect.DeflateRect(m_PenWidth, m_PenWidth);
    m_EnclosingRect = CRect((std::min)(point.x, m_EnclosingRect.left),
                            (std::min)(point.y, m_EnclosingRect.top),
                            (std::max)(point.x, m_EnclosingRect.right),
                            (std::max)(point.y, m_EnclosingRect.bottom));
    m_EnclosingRect.InflateRect(m_PenWidth, m_PenWidth);
}
```

You add point to the vector and adjust the enclosing rectangle by ensuring the top-left point is the minimum x and y, and the bottom-right is the maximum x and y. The enclosing rectangle for the complete curve is the rectangle corresponding to the minimum x and y of all the defining points for the left-top corner, and the maximum of all the point coordinates for bottom right. You then want to inflate the resulting rectangle by the pen width. For this reason, you must reduce m_EnclosingRect by the pen width before you find the coordinates of the top-left and bottom-right corners. Otherwise you will not end up with the correct rectangle. Calling the DeflateRect() member of CRect does the opposite of InflateRect(), so this is just what you want.

## Completing the Mouse Message Handlers

You can now return to the WM_MOUSEMOVE message handler and fill out the details. You can get to it through selecting CSketchView in Class View and double-clicking the handler name, OnMouseMove().

Except when creating a CCurve element, this handler is concerned with drawing a succession of temporary elements as you move the cursor, and the final element is created when you release the mouse button. You can therefore treat the drawing of temporary elements as being entirely local to this function, leaving the final version of an element to be drawn by the OnDraw() member of the view. With this approach, drawing the temporary elements will be reasonably efficient because it won't involve the OnDraw() member of CSketchView that draws the entire document.

You can implement this very easily with the help of a CDC class member that is particularly useful in rubber-banding operations: the SetROP2() function.

## Setting the Drawing Mode

Calling SetROP2() sets the drawing mode for all subsequent output operations in the device context associated with a CDC object. The “ROP” bit of the function name stands for Raster OPeration, because the setting of drawing modes applies to raster displays. In case you’re wondering what SetROP1() is — it doesn’t exist. The whole function name stands for Set Raster OPeration to, not Set Raster OPeration 2!

The drawing mode determines how the color of the pen combines with the background color in the window to produce the color of the entity that you will see. You specify the drawing mode with a single argument to the SetROP2() function that can be any of the following values:

| 绘制模式 | 效果 |
|---|---|
| R2_BLACK | 所有绘制均为黑色。 |
| R2_WHITE | 所有绘制均为白色。 |
| R2_NOP | 绘制操作不执行任何操作。 |
| R2_NOT | 绘制为屏幕颜色的反色。这确保输出始终可见，因为它使用与背景相反的颜色进行绘制。 |
| R2_COPYPEN | 绘制为画笔颜色。如果你未设置模式，这是默认绘制模式。 |
| R2_NOTCOPYPEN | 绘制为画笔颜色的反色。 |
| R2_MERGENOT | 绘制为将画笔颜色与背景颜色的反色进行 OR 运算所产生的颜色。 |
| R2_MASKPENNOT | 绘制为将画笔颜色与背景颜色的反色进行 AND 运算所产生的颜色。 |
| R2_MERGENOTPEN | 绘制为将背景颜色与画笔颜色的反色进行 OR 运算所产生的颜色。 |
| R2_MASKNOTPEN | 绘制为将背景颜色与画笔颜色的反色进行 AND 运算所产生的颜色。 |
| R2_MERGEPEN | 绘制为将背景颜色与画笔颜色进行 OR 运算所产生的颜色。 |
| R2_NOTMERGEPEN | 绘制为 R2_MERGEPEN 颜色的反色。 |
| R2_MASKPEN | 绘制为将背景颜色与画笔颜色进行 AND 运算所产生的颜色。 |
| R2_NOTMASKPEN | 绘制为 R2_MASKPEN 颜色的反色。 |
| R2_XORPEN | 绘制为将画笔和背景颜色进行异或运算所产生的颜色。结果是由存在于画笔和背景颜色中但不同时存在于两者中的 RGB 组件组成的颜色。 |
| R2_NOTXORPEN | 绘制为 R2_XORPEN 颜色的反色。 |

These symbols are predefined values of type `int`. There are a lot of options here, but the one that can work some magic for us is the last of them, `R2_NOTXORPEN`.

When you set the mode as `R2_NOTXORPEN`, the first time you draw on the default white background, the element is drawn normally in the pen color. If you draw the same element overwriting the first, the element disappears. This is because the color for the element as it appears on the screen is produced by exclusive OR-ing the pen color with itself, which results in a white element on a white background. You can see more clearly why this happens by working through an example.

White is formed from equal proportions of the maximum intensities for red, green, and blue, 255,255,255, so each component value has all bits 1. For simplicity I’ll represent red as 1,1,1 — the three values represent the RGB components of the color. In the same scheme, I’ll define red as 1,0,0 instead of 255,0,0. These combine as follows:

| | R | G | B |
|---|---|---|---|
| 背景—白色，窗口背景颜色 | 1 | 1 | 1 |
| 画笔—红色 | 1 | 0 | 0 |
| 异或后—产生红色的补色 | 0 | 1 | 1 |
| 非异或后—产生红色，即绘制颜色 | 1 | 0 | 0 |

So, the first time you draw a red line on a white background, it comes out red, as the last line in the table indicates. If you now draw the same line a second time, overwriting the existing line, the background pixels you are writing over are red. The resultant drawing color works out as follows:

| | R | G | B |
|---|---|---|---|
| 背景—红色，即你上次绘制的像素 | 1 | 0 | 0 |
| 画笔—红色 | 1 | 0 | 0 |
| 异或后—产生黑色 | 0 | 0 | 0 |
| 非异或后—产生白色，即窗口背景颜色 | 1 | 1 | 1 |

As the last line indicates, the line appears in white, and because the window background is white, the line disappears.

You need to choose the right background color for this technique to work. You should be able to see that drawing with a white pen on a red background is not going to work too well, as the first time you draw something, it is red and, therefore, invisible. The second time, it appears as white. If you draw on a black background, things appear and disappear as on a white background, but they are not drawn in the pen color you choose.

## Coding the OnMouseMove() Handler

You can now add the code to create an element after a mouse move message. Because you are going to draw the element in the handler function, you need to create a device context that you can draw in. The most convenient class to use for this is CClientDC, which is derived from CDC. An object of this type automatically takes care of destroying the device context for you when you are done, so you can create a CClientDC object, use it, and forget it. You can create a CClientDC object by passing a pointer to the window for which you want a device context to the CClientDC constructor. The device context that it creates corresponds to the client area of the window, so if you pass a pointer to the view, you'll get exactly what you want.

The logic for drawing an element is a little complicated. You can draw a shape using the R2_NOTXORPEN mode as long as the shape is not a curve. When a curve is being created, you don't want to draw a new curve each time the mouse moves. You just want to extend the curve by adding a new segment. This means you must treat creating a curve as a special case. You also want to delete any previous temporary element, but only when it is not a curve. Here's how you can implement that:

```cpp
void CSketchView::OnMouseMove(UINT nFlags, CPoint point)
{
    // Define a Device Context object for the view
    CClientDC aDC(this); // DC is for this view
    if(nFlags & MK_LBUTTON) // Verify the left button is down
    {
        m_SecondPoint = point; // Save the current cursor position
        if(m_pTempElement)
        {
            // An element was created previously
            if((ElementType::CURVE == GetDocument()->GetElementType()) // A curve?
            { // We are drawing a curve so add a segment to the existing curve ->
            std::dynamic_pointer_cast<CCurve>(m_pTempElement)->AddSegment(m_SecondPoint);
```

