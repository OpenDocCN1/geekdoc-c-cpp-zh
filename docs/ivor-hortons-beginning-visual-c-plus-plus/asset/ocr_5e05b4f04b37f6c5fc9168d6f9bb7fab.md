You then delete the element object and reset `m_pTempElement` to null. The new element is then created and drawn. This combination automatically rubber-bands the shape being created, so it appears to be attached to the cursor position as the cursor moves. You must not forget to reset the pointer `m_pTempElement` back to `nullptr` in the `WM_LBUTTONUP` message handler after you create the final version of the element.

If there is no temporary element, this is the first time through the `OnMouseMove()` handler and you need to create a temporary element. To create a new element, you call a view member function, `CreateElement()`. (You’ll define the `CreateElement()` function as soon as you have finished this handler.) This function will create an element using the two points stored in the current view object, with the color and type specification stored in the document object, and return the address of the element. You store the pointer to the new element that is returned in `m_pTempElement`.

Using the pointer to the new element, you call its `Draw()` member to get the object to draw itself. The address of the `CClientDC` object is passed as the argument. Because you defined the `Draw()` function as virtual in the `CElement` base class, the function for whatever type of element `m_pTempElement` is pointing to is automatically selected. The new element is drawn normally with the `R2_NOTXORPEN` mode, because you are drawing it for the first time on a white background.

# Creating an Element

You should add the `CreateElement()` function as a `protected` member to the Operations section of the `CSketchView` class:

```
class CSketchView: public CView
{
    // Rest of the class definition as before...

    // Operations
    public:

    protected:
        CElement* CreateElement(void) const; // Create a new element on the heap

    // Rest of the class definition as before...

};
```

To do this, you can either amend the class definition directly by adding the bolded line, or you can right-click on the class name, `CSketchView`, in Class View, select Add ➤ Add Function from the context menu, and add the function through the dialog that is displayed. The function is protected because it is called only from inside the view class.

If you added the declaration to the class definition manually, you’ll need to add the complete definition for the function to the .cpp file. This is as follows:

```
// Create an element of the current type
CElement* CSketchView::CreateElement(void) const
{
    // Get a pointer to the document for this view
    CSketchDoc* pDoc = GetDocument();
```