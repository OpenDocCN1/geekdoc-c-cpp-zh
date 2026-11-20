Sketcher is created on the heap we never need to worry about deleting it; this is automatically taken care of by smart pointers. The code automatically rubber-bands the element being created, so it will appear to be attached to the mouse cursor as it moves.

Using the smart pointer to the new element, you call its Draw() member to get the object to draw itself. The address of the CClientDC object is passed as the argument. Because you defined the Draw() function as virtual in the CElement base class, the function for whatever type of element m_pTempElement is pointing to is automatically selected. The new element is drawn normally with the R2_NOTXORPEN mode, because you are drawing it for the first time on a white background.

# Creating an Element

Add the CreateElement() function declaration as a protected member in the Implementation section of the CSketcherView class:

```
class CSketcherView: public CView
{
// Rest of the class definition as before...

// Implementation
// Rest of the class definition as before...

protected:
std::shared_ptr<CElement> CreateElement() const;
// Create a new element on the heap

// Rest of the class definition as before...

};
```

You can either amend the class definition directly by adding the bolded line, or you can right-click on the class name, CSketcherView, in Class View, select Add ➤ Add Function from the context menu, and add the function through the dialog. The function is protected because it is called only from within the view class.

If you added the declaration to the class definition manually, you'll need to add the complete definition for the function to the .cpp file. This is as follows:

```
// Create an element of the current type
std::shared_ptr<CElement> CSketcherView::CreateElement() const
{
// Get a pointer to the document for this view
CSketcherDoc* pDoc = GetDocument();
ASSERT_VALID(pDoc); // Verify the pointer is good

// Get the current element color
COLORREF color {static_cast<COLORREF>(pDoc->GetElementColor())};

// Now select the element using the type stored in the document
switch(pDoc->GetElementType())
{
```