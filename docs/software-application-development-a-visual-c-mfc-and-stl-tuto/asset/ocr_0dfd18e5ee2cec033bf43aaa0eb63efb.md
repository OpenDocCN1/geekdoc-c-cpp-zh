![](bbox=[0.11, 0.08, 0.89, 0.24])

# FIGURE 11.11 Moving a group of items: (a) block diagram items enclosed by a dotted rectangular rubber band and (b) diagram translated to the right using the mouse left-click-drag-release sequence.

Now, when the user runs the application, a rectangular rubber band region may be drawn from the initial point of the left-click event to the current point of the mouse cursor; when the user releases the left mouse button, a dotted rectangle appears, indicating the initial rubber band rectangular selection. Upon clicking within the rubber band region and moving the mouse cursor, the dotted rectangle then follows the mouse cursor. Diagram entities may then be selected and moved conventionally as a group. Figure 11.11a indicates two blocks, two connections, and a connection bend point, enclosed by a dotted rubber band region on the left side of the palette. The user may then click within the dotted-bordered region and move the enclosed items to a different location on the palette as shown in Figure 11.11b.

The developer will notice a conditional statement involving the flag-like variable, “manual_rect”, in the function TrackMultipleItems() as shown in the following code excerpt (the ellipsis, “...”, denotes omitted and unchanged code).

```
```cpp
int CDiagramEngDoc::TrackMultipleItems(CPoint point, CWnd *pWnd)
{
...
// Create a temporary rectangle indicating where the initial
// CRectTracker rectangle was.
// This is done, since the temporary CRectTracker rectangle
// disappears upon fn exit.
if(manual_rect) // Manually create a red, dotted lined rectangle
{
CPen lpen(PS_DOT, 1, RGB(255,0,0)); // create a pen
CPen *pOldpPen = dc.SelectObject(&lpen); // create a copy
dc.SetROP2(R2_NOTXORPEN); // make the rectangle transparent
dc.Rectangle(m_mRectTracker.m_rectTopLeft.x,
m_mRectTracker.m_rectTopLeft.y, m_mRectTracker.m_rectBottomRight.x,
m_mRectTracker.m_rectBottomRight.y, m_mRectTracker.m_rectBottomRight.y);
// create the rectangle using the m_RectTracker object cords.
dc.SelectObject(pOldPen); // reset the old pen
}
else // Use the default black dotted lined rectangle
{
m_mRectTracker.m_nStyle = CRectTracker::dottedLine;
m_mRectTracker.Draw(&dc);
}
...
}
```
```