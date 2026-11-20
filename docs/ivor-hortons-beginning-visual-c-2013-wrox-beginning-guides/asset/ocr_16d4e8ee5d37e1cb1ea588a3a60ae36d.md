```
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

```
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

# Completing the Mouse Message Handlers

You can now return to the WM_MOUSEMOVE message handler and fill out the details. You can get to it through selecting CSketchView in Class View and double-clicking the handler name, OnMouseMove().