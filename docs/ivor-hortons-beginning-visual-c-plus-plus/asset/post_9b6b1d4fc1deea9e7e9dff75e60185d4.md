
The code to delete an element is executed only if `m_pSelected` contains a valid address, indicating that there is an element to be deleted. You get a pointer to the document and call the function `DeleteElement()` for the document object; you'll add this member to the CSketchDoc class in a moment. When the element has been removed from the document, you call `UpdateAllViews()` to get all the views redrawn without the deleted element. Finally, you set `m_pSelected` to `nullptr` to indicate that there isn't an element selected.

You can add a declaration for `DeleteElement()` as a public member of the `CSketchDoc` class:

```
class CSketchDoc : public CDocument
{
    // create from serialization only
protected:
    CSketchDoc();
    DECLARE_DYNCREATE(CSketchDoc)

// Attributes
public:

// Operations
public:
    unsigned int GetElementType() const    // Get the element type
    {
        return m_Element;
    }
    COLORREF GetElementColor() const    // Get the element color
    {
        return m_Color;
    }
    void AddElement(CELEMENT* pElement)    // Add an element to the list
    {
        m_ElementList.push_back(pElement);
    }
    std::list<CELEMENT*>::const_iterator begin() const
    {
        return m_ElementList.begin();
    }
    std::list<CELEMENT*>::const_iterator end() const
    {
        return m_ElementList.end();
    }
    CELEMENT* FindElement(const CPoint& point) const;

    void DeleteElement(CELEMENT* pElement);    // Delete an element

    // Rest of the class as before...
};
```

It accepts as an argument a pointer to the element to be deleted and returns nothing. You can implement it in `CSketchDoc.cpp` as the following:

```
// Delete an element from the sketch
void CSketchDoc::DeleteElement(CELEMENT* pElement)
{
    if(pElement)
    {
        m_ElementList.remove(pElement);    // Remove the pointer from the list
        delete pElement;    // Delete the element from the heap
    }
}
```

You shouldn't have any trouble understanding how this works. You use `pElement` with the `remove()` member of the `list<CELEMENT*>` object to delete the pointer from the list, then you delete the element pointed to by the parameter `pElement` from the heap.

That's all you need in order to delete elements. You should now have a Sketcher program in which you can draw in multiple scrolled views, and delete any of the elements in your sketch from any of the views.

## Moving an Element

Moving the selected element is a bit more involved. As the element must move along with the mouse cursor, you must add code to the OnMouseMove() method to provide for this behavior. As this function is also used to draw elements, you need a mechanism for indicating when you're in “move” mode. The easiest way to do this is to have a flag in the view class, which you can call m_MoveMode. If you make it of type BOOL, the Windows API Boolean type, you use the value TRUE for when move mode is on, and FALSE for when it’s off. Of course, you can also define it as the C++ fundamental type, bool, with the values true and false.

You'll also have to keep track of the cursor during the move, so you can add another data member in the view for this. You can call it m_CursorPos, and it will be of type CPoint. Another thing you should provide for is the possibility of aborting a move. To do this, you must remember the first position of the cursor when the move operation started, so you can move the element back when necessary. This is another member of type CPoint, and it is called m_FirstPos. Add the three new members to the protected section of the view class:

```
class CSketcherView: public CScrollView
{
  // Rest of the class as before...

  protected:
  CPoint m_FirstPoint;        // First point recorded for an element
  CPoint m_SecondPoint;       // Second point recorded for an element
  CElement* m_pTempElement;   // Pointer to temporary element
  CElement* m_pSelected;      // Currently selected element
  bool m_MoveMode;            // Move element flag
  CPoint m_CursorPos;         // Cursor position
  CPoint m_FirstPos;          // Original position in a move
  // Rest of the class as before...
};
```

These must also be initialized in the constructor for CSketcherView, so modify it to the following:

```
CSketcherView::CSketcherView()
  : m_FirstPoint(CPoint(0, 0))
  , m_SecondPoint(CPoint(0, 0))
  , m_pTempElement(nullptr)
  , m_pSelected(nullptr)
  , m_MoveMode(false)
  , m_CursorPos(CPoint(0, 0))
  , m_FirstPos(CPoint(0, 0))
{
  // TODO: add construction code here
}
```

The element move process starts when the Move menu item from the context menu is selected.
Now, you can add the code to the message handler for the Move menu item to set up the conditions necessary for the operation:

```
void CSketcherView::OnElementMove()
{
    CClientDC aDC(this);
    OnPrepareDC(aDC);
    GetCursorPos(&m_CursorPos);
    ScreenToClient(&m_CursorPos);
    aDC.DPtoLP(&m_CursorPos);
    m_FirstPos = m_CursorPos;
    m_MoveMode = true;
}
```

You are doing four things in this handler:

- 1. Getting the coordinates of current position of the cursor, because the move operation starts from this reference point.
- 2. Converting the cursor position to logical coordinates, because your elements are defined in logical coordinates.
- 3. Remembering the initial cursor position in case the user wants to abort the move later.
- 4. Setting the move mode on as a flag for the OnMouseMove() handler to recognize.

The GetCursorPos() function is a Windows API function that stores the current cursor position in m_CursorPos. Note that you pass a reference to this function. The cursor position is in screen coordinates (that is, coordinates measured in pixels relative to the upper-left corner of the screen). All operations with the cursor are in screen coordinates. You want the position in logical coordinates, so you must do the conversion in two steps. The ScreenToClient() function (which is an inherited member of the view class) converts from screen to client coordinates, and then you apply the DPtoLP() function member of the aDC object to the result to convert to logical coordinates.

After saving the initial cursor position in m_FirstPos, you set m_MoveMode to true so that the OnMouseMove() handler can deal with moving the element.

Now that you have set the move mode flag, it's time to update the mouse move message handler to deal with moving an element.

## Modifying the WM_MOUSEMOVE Handler

Moving an element only occurs when move mode is on and the cursor is being moved. Therefore, all you need to do in OnMouseMove() is add code to handle moving an element in a block that gets executed only when m_MoveMode is TRUE. The new code to do this is as follows:

```
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    CClientDC aDC(this);
    OnPrepareDC(aDC);
    aDC.DPtoLP(&point);

    // If we are in move mode, move the selected element and return
    if (m_MoveMode)
    {
        MoveElement(aDC, point);    // Move the element
        return;
    }
    // Rest of the mouse move handler as before...
}
```

This addition doesn't need much explaining, really, does it? The if statement verifies that you're in move mode and then calls a function MoveElement(), which does what is necessary for the move. All you have to do now is implement this function.

Add the declaration for MoveElement() as a protected member of the CSketcherView class by adding the following at the appropriate point in the class definition:

```
void MoveElement(CClientDC& aDC, const CPoint& point);    // Move an element
```

As always, you can also right-click the class name in Class View to do this, if you want to. The function needs access to the object encapsulating a device context for the view, aDC, and the current cursor position, point, so both of these are reference parameters. The implementation of the function in the CSketcherView.cpp file is as follows:

```
void CSketcherView::MoveElement(CClientDC& aDC, const CPoint& point)
{
    CSize distance = point - m_CursorPos;    // Get move distance
    m_CursorPos = point;                    // Set current point as last for
                                            // next time

    // If there is an element selected, move it
    if (m_pSelected)
    {
        aDC.SetROP2(R2_NOTXORPEN);
        m_pSelected->Draw(aDC, m_pSelected);    // Draw the element to erase it
        m_pSelected->Move(distance);            // Now move the element
        m_pSelected->Draw(aDC, m_pSelected);    // Draw the moved element
    }
}
```

The distance to move the element that is currently selected is stored locally as a CSize object, distance. The CSize class is specifically designed to represent a relative coordinate position and has two public data members, cx and cy, which correspond to the x and y increments. These are calculated as the difference between the current cursor position, stored in point, and the previous cursor position, saved in m_CursorPos. This uses the subtraction operator, which is overloaded in the CPoint class. The version you are using here returns a CSize object, but there is also a version that returns a CPoint object. You can usually operate on CSize and CPoint objects combined. You save the current cursor position in m_CursorPos for use the next time this function is called, which occurs if there is a further mouse message during the current move operation.

You implement moving an element in the view using the R2_NOTXORPEN drawing mode, because it's easy and fast. This is exactly the same as what you have been using during the creation of
