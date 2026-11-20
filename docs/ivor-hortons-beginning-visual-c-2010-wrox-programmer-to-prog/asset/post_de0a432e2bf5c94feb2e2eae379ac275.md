
You can see that there is a call to the base class handler in the skeleton version. This ensures that the base handler is called if you don't add any code here. In this case, you don't need to call the base class handler when you handle the message yourself, although you can if you want to. Whether you need to call the base class handler for a message depends on the circumstances.

Generally, the comment indicating where you should add your own code is a good guide. Where it suggests, as in the present instance, that calling the base class handler is optional, you can omit it when you add your own message-handling code. Note that the position of the comment in relation to the call of the base class handler is also important, as sometimes you must call the base class message handler before your code, and other times afterward. The comment indicates where your code should appear in relation to the base class message handler call.

The handler in your class is passed two arguments: nFlags, which is of type UINT and contains a number of status flags indicating whether various keys are down, and the CPoint object point, which defines the cursor position when the left mouse button was pressed. The UINT type is defined in the Windows API and corresponds to a 32-bit unsigned integer.

The value of nFlags that is passed to the function can be any combination of the following symbolic values:

| FLAG | DESCRIPTION |
| :--- | :--- |
| MK_CONTROL | Corresponds to the control key's being pressed |
| MK_LBUTTON | Corresponds to the left mouse button's being down |
| MK_MBUTTON | Corresponds to the middle mouse button's being down |
| MK_RBUTTON | Corresponds to the right mouse button's being down |
| MK_XBUTTON1 | Corresponds to the first extra mouse button's being down |
| MK_XBUTTON2 | Corresponds to the second extra mouse button's being down |
| MK_SHIFT | Corresponds to the shift key's being pressed |

Being able to detect if a key is down in the message handler enables you to support different actions for the message, depending on what else you find. The value of nFlags may contain more than one of these indicators, each of which corresponds to a particular bit in the word, so you can test for a particular key using the bitwise AND operator. For example, to test for the control key's being pressed, you could write the following:

```
if(nFlags & MK_CONTROL)
// Do something...
```

The expression nFlags & MK_CONTROL will have the value true only if the nFlags variable has the bit defined by MK_CONTROL set. In this way, you can perform different actions when the left mouse button is pressed, depending on whether or not the control key is also pressed. You use the bitwise AND operator here, so corresponding bits are AND-ed together. Don't confuse this operator with the logical and, &&, which would not do what you want here.

The arguments passed to the other two message handlers are the same as those for the OnLButtonDown() function; the code generated for them is as follows:

```
void CSketcherView::OnLButtonUp(UINT nFlags, CPoint point)
{
   // TODO: Add your message handler code here and/or call default

   CView::OnLButtonUp(nFlags, point);
}

void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
   // TODO: Add your message handler code here and/or call default

   CView::OnMouseMove(nFlags, point);
}
```

Apart from the function names, the skeleton code is more or less the same for each.

If you take a look at the end of the code for the CSketcherView class definition, you'll see that three function declarations have been added:

```
// Generated message map functions
protected:
DECLARE_MESSAGE_MAP()
public:
 afx_msg void OnButtonDown(UINT nFlags, CPoint point);
 afx_msg void OnButtonUp(UINT nFlags, CPoint point);
 afx_msg void OnMouseMove(UINT nFlags, CPoint point);
};
```

These identify the functions that you added as message handlers.

Now that you have an understanding of the information passed to the message handlers you have created, you can start adding your own code to make them do what you want.

## Drawing Using the Mouse

For the WM_LBUTTONDOWN message, you want to record the cursor position as the first point defining an element. You also want to record the position of the cursor after a mouse move. The obvious place to store these positions is in the CSketcherView class, so you can add data members to the class for these. Right-click the CSketcherView class name in Class View and select Add ➤ Add Variable from the pop-up. You'll then be able to add details of the variable to be added to the class, as Figure 16-11 shows.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1007_0.png)

FIGURE 16-11

The drop-down list of types includes only fundamental types, so to enter the type as CPoint, you just highlight the type that is displayed by double-clicking it and then enter the type name that you want. The new data member should be protected to prevent direct modification of it from outside the class. When you click the Finish button, the variable will be created and an initial value will be set arbitrarily as 0 in the initialization list for the constructor. You'll need to amend the initial value to CPoint(0, 0), so the code is as follows:

```
// CSketcherView construction/destruction

CSketcherView::CSketcherView()
{
   m_FirstPoint(CPoint(0, 0));
}

// TODO: add construction code here
```

This initializes the member to a CPoint object at position (0,0). You can now add m_SecondPoint as a protected member of type CPoint to the CSketcherView class that stores the next point for an element. You should also amend the initialization list for the constructor to initialize it to CPoint(0, 0).

You can now implement the handler for the WM_LBUTTONDOWN message as follows:

```
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{
   // TODO: Add your message handler code here and/or call default

   m_FirstPoint = point;    // Record the cursor position
}
```

All the handler does is note the coordinates passed by the second argument. You can ignore the first argument in this situation altogether.

You can't complete the WM_MOUSEMOVE message handler yet, but you can have a stab at outlining the code for it:

```
void CSketcherView::OnMouseMove(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    if(nFlags & MK_LBUTTON)    // Verify the left button is down
    {
        m_SecondPoint = point;    // Save the current cursor position

        // Test for a previous temporary element
        // We get to here if there was a previous mouse move
        // so add code to delete the old element
    }
    // Add code to create new element
    // and cause it to be drawn
}
```

It's important to check that the left mouse button is down because you want to handle the mouse move only when this is the case. Without the check, you would be processing the event when the right button was down or when the mouse was moved with no buttons pressed.

After verifying that the left mouse button is down, you save the current cursor position. This is used as the second defining point for an element. The rest of the logic is clear in general terms, but you need to establish a few more things before you can complete the function. You have no means of defining an element — you'll want to define an element as an object of a class, so some classes must be defined. You also need to devise a way to delete an element and get one drawn when you create a new one. A brief digression is called for.

## Getting the Client Area Redrawn

Drawing or erasing elements involves redrawing all or part of the client area of a window. As you've already discovered, the client area gets drawn by the OnDraw() member function of the CSketcherView class, and this function is called when a WM_PAINT message is received by the Sketcher application. Along with the basic message to repaint the client area, Windows supplies information about the part of the client area that needs to be redrawn. This can save a lot of time when you're displaying complicated images because only the area specified actually needs to be redrawn, which may be a very small proportion of the total area.

As you saw in Chapter 13, you can tell Windows that a particular area should be redrawn by calling the Windows API function InvalidateRect(). There is an inherited member of your view class with the same name that calls the Windows API function. The view member function accepts two arguments, the first of which is a pointer to a RECT or CRect object that defines the rectangle in the client area to be redrawn. Passing a null for this parameter causes the whole client area to be
