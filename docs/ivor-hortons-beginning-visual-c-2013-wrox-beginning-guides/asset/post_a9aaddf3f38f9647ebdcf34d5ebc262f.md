
You save a copy of m_pSelected in pOldSelected before you check for a selected element. You then store the smart pointer returned by the FindElement() function for the document object in m_pSelected.

If pOldSelected and m_pSelected are equal, then either they both contain the address of the same element or they are both nullptr. If they both contain a valid address, the element will already have been highlighted last time around. If they are both nullptr, nothing is highlighted and nothing needs to be done. Thus, in either case, you do nothing.

Thus, you want to do something only when m_pSelected is not equal to pOldSelected. If m_pSelected is not nullptr, you need to get it redrawn, so you call UpdateAllViews() with the first argument as nullptr to get all views updated, and the third argument as m_pSelected.get() to identify the region to be updated. If pOldSelected is also not nullptr, you must un-highlight the old element by updating its area in the same way. The updating of each view will be done by its OnUpdate() member, which will invalidate the rectangle enclosing the element. Only the currently active view will have element highlighting active.

## Drawing Highlighted Elements

You still need to arrange that the highlighted element is actually drawn highlighted. Somewhere, the m_pSelected pointer must be passed to the draw function for each element. The only place to do this is in the OnDraw() function for the view object:

```
void CSketcherView::OnDraw(CDC* pDC)
{
   CSketcherDoc* pDoc = GetDocument();
   ASSERT_VALID(pDoc);
   if (!pDoc)
      return;

   // Draw the sketch
   for (const auto pElement : *pDoc)
   {
      if (!pDC->RectVisible(pElement->GetEnclosingRect())) // Element visible?
         pElement->Draw(pDC, m_pSelected); // Yes, draw it.
   }
}
```

You need to change only one line. The second argument to the Draw() function call for an element is the address of the element to be highlighted.

## Exercising the Highlights

This is all that's required for the highlighting to work all the time. It wasn't trivial but, on the other hand, it wasn't terribly difficult. You can build and execute Sketcher to try it out. Any time there is an element under the cursor, the element is drawn in magenta. This makes it obvious which element the context menu is going to act on before you right-click the mouse, and means that you know in advance which context menu will be displayed.

## Implementing Move and Delete

The next step is to code in the bodies of the handlers in the view class for the Move and Delete menu items that you added earlier. You can add the code for Delete first because that's the simpler of the two.

### Deleting an Element

The code that you need in the OnElementDelete() handler in the CSketchView class to delete the currently selected element is simple:

```
void CSketchView::OnElementDelete()
{
    if(m_pSelected)
    {
        GetDocument()->DeleteElement(m_pSelected);    // Delete the element
        m_pSelected.reset();
    }
}
```

The code to delete an element is executed only if m_pSelected is not nullptr, indicating that there is an element to be deleted. You get a pointer to the document and call the function DeleteElement() for the document object. You have already added this function to CSketchDoc. When the element has been removed from the document, you call reset() for the smart pointer to change its pointer to nullptr.

That's all you need in order to delete elements. You should now have a Sketcher program in which you can draw in multiple scrolled views, and delete any of the elements in your sketch from any of the views.

### Moving an Element

Moving the selected element is a bit more involved. The element should move along with the mouse cursor, so you need to add code to the OnMouseMove() method to provide for this behavior. Because this message handler is also used to draw elements, you need a mechanism for indicating when you're in “move” mode. The easiest way to do this is to have a flag in the view class, which you can call m_MoveMode. You can define it as type bool, with the value false indicating that move mode is not in effect.

You'll also have to keep track of the cursor during the move, so you can add another data member in the view class for this. You can call it m_CursorPos, and it will be of type CPoint. Another thing you should provide for is the possibility of aborting a move. For this you must remember the position of the cursor when the move operation started, so you can move the element back when necessary. This is another member of type CPoint, and it is called m_FirstPos. Add the three new members to the protected section of the view class:

```
class CSketchView: public CScrollView
{
    // Rest of the class as before...

protected:
    CPoint m_FirstPoint;        // First point recorded for an element
    CPoint m_SecondPoint;       // Second point recorded for an element
    CPoint m_CursorPos;         // Cursor position
    CPoint m_FirstPos;          // Original position in a move
    std::shared_ptr<CElement> m_pTempElement;
    std::shared_ptr<CElement> m_pSelected;  // Records element under the cursor
    bool m_MoveMode {false};    // Move element flag

};
// Rest of the class as before...
};
```

The element move process starts when the Move menu item from the context menu is selected. You can add the code to the message handler for the Move menu item to set up the conditions necessary for the operation:

```
void CSketchView::OnElementMove()
{
    CClientDC aDC(this);
    OnPrepareDC(aDC);             // Set up the device context
    GetCursorPos(&m_CursorPos);   // Get cursor position in screen coords
    ScreenToClient(&m_CursorPos); // Convert to client coords
    m_FirstPos = m_CursorPos;     // Convert to logical
    m_FirstPoint = m_CursorPos;   // Remember first position
    m_MoveMode = true;            // Start move mode
}
```

You are doing four things in this handler:

- 1. You get the coordinates of the current mouse cursor position because the move operation starts from this reference point.
- 2. You convert the cursor position to logical coordinates because your elements are defined in logical coordinates.
- 3. You record the initial cursor position in case the user wants to abort the move later.
- 4. You set m_MoveMode to true. This is a flag for the OnMouseMove() handler to recognize move mode.

The GetCursorPos() function is a Windows API function that stores the current cursor position in m_CursorPos. Note that you pass a pointer to this function. The cursor position is in screen coordinates (i.e., coordinates measured in pixels relative to the upper-left corner of the screen). All operations with the mouse cursor are in screen coordinates. You want the cursor position in logical coordinates, so you must do the conversion in two steps. The ScreenToClient() function is inherited from CWnd in the view class. It converts a CPoint or CRect argument from screen to client coordinates. You apply the DPtoLP() function member of the aDC object to m_CursorPos, which is now in client coordinates, to convert it to logical coordinates. Now that you have set the move mode flag, you can update the mouse move message handler to deal with moving an element.

## Modifying the WM_MOUSEMOVE Handler to Move an Element

Moving an element only occurs when move mode is on and the cursor is being moved. Therefore, all you need in OnMouseMove() is a block of code to handle moving an element that gets executed only when m_MoveMode is true. The new code to do this is as follows:

```
void CSketchView::OnMouseMove(UINT nFlags, CPoint point)
{
    CClientDC aDC(this);        // DC is for this view
    OnPrepareDC(&aDC);          // Get origin adjusted

    aDC.DPtoLP(&point);          // Convert point to logical coordinates

    // If we are in move mode, move the selected element
    if (m_MoveMode)
    {
        MoveElement(aDC, point); // Move the element
    }
    else if ((nFlags & MK_LBUTTON) && (this == GetCapture()))
    {
        // Rest of the mouse move handler as before...
    }
}
```

This addition doesn't need much explaining, really, does it? When m_MoveMode is true you're in move mode so you call the MoveElement() function that does what is necessary for the move. If m_MoveMode is false, everything continues as before. All you have to do now is implement MoveElement().

Add the declaration for MoveElement() as a protected member of CSketchView by adding the following at the appropriate point in the class definition:

```
void MoveElement(CClientDC& aDC, const CPoint& point); // Move an element
```

As always, you can also right-click the class name in Class View to do this. The function needs access to the device context object for the view, aDC, and the current cursor position, point, so both of these are reference parameters. The basic implementation of the function in the SketchView.cpp file is:
