
You must also modify two lines of code at the beginning of the SketcherView.cpp file that refer to the base class for CSketcherView. You need to replace CView with CScrollView as the base class:

```
IMPLEMENT_DYNCREATE(CSketcherView, CScrollView)
BEGIN_MESSAGE_MAP(CSketcherView, CScrollView)
```

However, this is still not quite enough. The new version of the view class needs to know some things about the area you are drawing on, such as the size and how far the view is to be scrolled when you use the scroller. This information has to be supplied before the view is first drawn. You can put the code to do this in the OnInitialUpdate() function in the view class.

You supply the information required by calling a function that is inherited from the CScrollView class: SetScrollSizes(). The arguments to this function are explained in Figure 17-3.

![](img/285328c3dc38864544b261ce1963585c_1058_0.png)

FIGURE 17-3

Scrolling a distance of one line occurs when you click on the up or down arrow on the scroll bar; a page scroll occurs when you click the scrollbar itself. You have an opportunity to change the mapping mode here. MM_LOENGLISH would be a good choice for the Sketcher application, but first get scrolling working with the MM_TEXT mapping mode because there are still some difficulties to be uncovered. (Mapping modes were introduced in Chapter 16.)

To add the code to call SetScrollSizes(), you need to override the default version of the OnInitialUpdate() function in the view. You access this in the same way as for the OnUpdate() function override — through the Properties window for the CSketcherView class. After you have added the override, just add the code to the function where indicated by the comment:

```
void CSketcherView::OnInitialUpdate()
{
  CView::OnInitialUpdate();

  // Define document size
  CSize DocSize(20000,20000);

  // Set mapping mode and document size
  SetScrollSizes(MM_TEXT, DocSize, CSize(500,500), CSize(50,50));
}
```

This maintains the mapping mode as MM_TEXT and defines the total extent that you can draw on as 20,000 pixels in each direction. It also specifies a page scroll increment as 500 pixels in each direction and a line scroll increment as 50 pixels, because the defaults would be too large.

This is enough to get the scrolling mechanism working after a fashion. Build the program and execute it with these additions, and you'll be able to draw a few elements and then scroll the view. However, although the window scrolls OK, if you try to draw more elements with the view scrolled, things don't work as they should. The elements appear in a different position from where you draw them and they're not displayed properly. What's going on?

## Logical Coordinates and Client Coordinates

The problem is the coordinate systems you're using — and that plural is deliberate. You've actually been using two coordinate systems in all the examples up to now, although you may not have noticed. As you saw in the previous chapter, when you call a function such as LineTo(), it assumes that the arguments passed are logical coordinates. The function is a member of the CDC class that defines a device context, and the device context has its own system of logical coordinates. The mapping mode, which is a property of the device context, determines what the unit of measurement is for the coordinates when you draw something.

The coordinate data that you receive along with the mouse messages, on the other hand, has nothing to do with the device context or the CDC object — and outside of a device context, logical coordinates don't apply. The points passed to the OnLButtonDown() and OnMouseMove() handlers have coordinates that are always in device units — that is, pixels — and are measured relative to the upper left corner of the client area. These are referred to as client coordinates. Similarly, when you call InvalidateRect(), the rectangle is assumed to be defined in terms of client coordinates.

In MM_TEXT mode, the client coordinates and the logical coordinates in the device context are both in pixels, and so they're the same — as long as you don't scroll the window. In all the previous examples, there was no scrolling, so everything worked without any problems. With the latest version of Sketcher, it all works fine until you scroll the view, whereupon the logical coordinates origin (the 0,0 point) is moved by the scrolling mechanism, so it's no longer in the same place as the client coordinates origin. The units for logical coordinates and client coordinates are the same here, but the origins for the two coordinates systems are different. This situation is illustrated in Figure 17-4.

The left side shows the position in the client area where you draw, and the points that are the mouse positions defining the line. These are recorded in client coordinates. The right side shows where the line is actually drawn. Drawing is in logical coordinates, but you have been using client coordinate values. In the case of the scrolled window, the line appears displaced because the logical origin has been relocated.

This means that you are actually using the wrong values to define elements in the Sketcher program, and when you invalidate areas of the client area to get them redrawn, the rectangles passed to the function are also wrong — hence, the weird behavior of the program. With other mapping modes, it gets worse, because not only are the units of measurement in the two coordinate systems different, but the y axes also may be in opposite directions!

![](img/285328c3dc38864544b261ce1963585c_1060_0.png)

## Dealing with Client Coordinates

Consider what needs to be done to fix the problem. There are two things you may have to address:

- You need to convert the client coordinates that you got with mouse messages to logical coordinates before you can use them to create elements.
- You need to convert a bounding rectangle that you created in logical coordinates back to client coordinates if you want to use it in a call to InvalidateRect().

These amount to making sure you always use logical coordinates when using device context functions, and always use client coordinates for other communications about the window. The functions you have to apply to do the conversions are associated with a device context, so you need to obtain a device context whenever you want to convert from logical to client coordinates or vice versa. You can use the coordinate conversion functions of the CDC class inherited by CClientDC to do the work.

The new version of the OnLButtonDown() handler incorporating this is as follows:

```
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{
    CClientDC aDC(this);       // Create a device context
    OnPrepareDC(&aDC);         // Get origin adjusted
    aDC.DPtoLP(&point);        // Convert point to logical coordinates
    m_FirstPoint = point;      // Record the cursor position
    SetCapture();              // Capture subsequent mouse messages
}
```

You obtain a device context for the current view by creating a CClientDC object and passing the pointer this to the constructor. The advantage of CClientDC is that it automatically releases the device context when the object goes out of scope. It's important that device contexts are not retained, as there are a limited number available from Windows and you could run out of them.

If you use CClientDC, you're always safe.

As you're using CScrollView, the OnPrepareDC() member function inherited from that class must be called to set the origin for the logical coordinate system in the device context to correspond with the scrolled position. After you have set the origin by this call, you use the function DPtoLP(), which converts from Device Points to Logical Points, to convert the point value that passed to the handler to logical coordinates. You then store the converted point, ready for creating an element in the OnMouseMove() handler.

The new code for the OnMouseMove() handler is as follows:

```
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    CClientDC aDC(this);       // Device context for the current view
    OnPrepareDC(&aDC);         // Get origin adjusted
    aDC.DPtoLP(&point);        // Convert point to logical coordinates
    if ((nFlags&MK_LBUTTON) && (this==GetCapture()))
    {
        m_SecondPoint = point; // Save the current cursor position
    }
    // Rest of the function as before...
}
```

The code for the conversion of the point value passed to the handler is essentially the same as in the previous handler, and that's all you need here for the moment. The last function that you must change is easy to overlook: the OnUpdate() function in the view class. This needs to be modified to the following:

```
void CSketcherView::OnUpdate(CView* pSender, LPARAM lHint, CObject* pHint)
{
    // Invalidate the area corresponding to the element pointed to
    // if there is one, otherwise invalidate the whole client area
    if(pHint)
    {
        CClientDC aDC(this);       // Create a device context
        OnPrepareDC(&aDC);         // Get origin adjusted
        // Get the enclosing rectangle and convert to client coordinates
        CRect aRect = static_cast<CElement*>(pHint)->GetBoundRect();
        aDC.LPtoDP(&aRect);
        InvalidateRect(aRect);     // Get the area redrawn
    }
}
```
