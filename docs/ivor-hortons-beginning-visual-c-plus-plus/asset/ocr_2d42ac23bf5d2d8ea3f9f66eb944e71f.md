The Draw() function has to provide for a curve with an arbitrary number of points. Once the pen has been set up, the first step is to move the current position in the device context to the first point in the vector, m_Points. Line segments for the curve are drawn in the for loop. A LineTo() operation moves the current position to the end of the line it draws, and each call of the function here draws a line from the current position to the next point in the vector. In this way, you draw all the segments that make up the curve in sequence.

You can implement the AddSegment() function like this:

```
// Add a segment to the curve
void CCurve::AddSegment(const CPoint& point)
{
   m_Points.push_back(point);      // Add the point to the end

   // Modify the enclosing rectangle for the new point
   m_EnclosingRect = CRect(min(point.x, m_EnclosingRect.left),
                           min(point.y, m_EnclosingRect.top),
                           max(point.x, m_EnclosingRect.right),
                           max(point.y, m_EnclosingRect.bottom));
}
```

You add the point that is passed to the function to the end of the vector and adjust the enclosing rectangle by ensuring the top-left point is the minimum x and y, and the bottom-right is the maximum x and y.

# Completing the Mouse Message Handlers

You can now come back to the WM_MOUSEMOVE message handler and fill out the details. You can get to it through selecting CSketchView in the Class View and double-clicking the handler name, OnMouseMove().

This handler is concerned only with drawing a succession of temporary versions of an element as you move the cursor because the final element is created when you release the left mouse button. You can therefore treat the drawing of temporary elements to provide rubber-banding as being entirely local to this function, leaving the final version of the element that is created to be drawn by the OnDraw() function member of the view. This approach results in the drawing of the rubber-banded elements being reasonably efficient because it won't involve the OnDraw() function that ultimately is responsible for drawing the entire document.

You can execute this approach very easily with the help of a member of the CDC class that is particularly effective in rubber-banding operations: SetROP2().

# Setting the Drawing Mode

The SetROP2() function sets the drawing mode for all subsequent output operations in the device context associated with a CDC object. The “ROP” bit of the function name stands for Raster Operation, because the setting of drawing modes applies to raster displays. In case you’re wondering what SetROP1() is — it doesn’t exist. The function name stands for Set Raster Operation to, not the number two!

The drawing mode determines how the color of the pen that you use for drawing is to combine with the background color to produce the color of the entity you are displaying. You specify the drawing mode with a single argument to the function that can be any of the following values: