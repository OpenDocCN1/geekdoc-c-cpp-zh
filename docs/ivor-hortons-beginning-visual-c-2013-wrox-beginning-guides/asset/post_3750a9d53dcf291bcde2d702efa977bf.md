
```cpp
m_pTempElement->Draw(aDC);        // Now draw it
    return;                       // We are done
}
else
{
    // If we get to here it's not a curve so
    // redraw the old element so it disappears from the view
    aDC.SetROP2(R2_NOTXORPEN);    // Set the drawing mode
    m_pTempElement->Draw(aDC);    // Redraw the old element to erase it
}

// Create a temporary element of the type and color that
// is recorded in the document object, and draw it
m_pTempElement = CreateElement();
m_pTempElement->Draw(aDC);
}
```

The first line of code creates a local CClientDC object. The this pointer that you pass to the constructor identifies the current view object, so the CClientDC object is a device context that corresponds to the client area of the current view. This object has all the drawing functions you need because they are inherited from the CDC class.

A previous temporary element exists if m_pTempElement is not nullptr. You want to do different things depending on whether or not m_pTempElement points to a curve, so you need to check for this. The shared_ptr<T> type supports conversion to type bool so you can use it in an if expression. You call the GetElementType() function for the document object to get the current element type. If the current element type is ElementType::CURVE, you cast m_pTempElement to type shared_ptr<CCurve> so you can call the AddSegment() function for the object to add the next segment to the curve. You must use a special conversion, to convert a smart pointer. This can be static_pointer_cast, dynamic_pointer_cast or const_pointer_cast, which are equivalent to static_cast, dynamic_cast, and const_cast for ordinary pointers. dynamic_pointer_cast checks that the cast is valid at runtime. These operations are defined by function templates in the memory header and in the std namespace. Finally, you draw the curve and return. You must add an #include for Curve.h to CSketcherView.cpp. You'll be referring to the other element classes in the view class eventually so you can include the headers for the other three element classes too.

When the current element exists, but is not a curve, you redraw the old element after calling the SetROP2() function of the aDC object to set the mode to R2_NOTXORPEN. This erases the old element on the display. There is no need to reset m_pTempElement because you will replace the pointer it contains after the if statement.

The code after the if statement is executed when there is a temporary element that is not a curve, or when there is no temporary element. In either case you want to create a new element of the current type and color and draw it normally. You create the new element and store its address in m_pTempElement by calling the CreateElement() member of CSketcherView. This replaces the current smart pointer that m_pTempElement contains. In our case, the smart pointer to the previous element will be destroyed along with the element object to which it points. If m_pTempElement contains nullptr, then that will be replaced by the new smart pointer. Even though our object representing Sketcher is created on the heap we never need to worry about deleting it; this is automatically taken care of by smart pointers. The code automatically rubber-bands the element being created, so it will appear to be attached to the mouse cursor as it moves.

Using the smart pointer to the new element, you call its Draw() member to get the object to draw itself. The address of the CClientDC object is passed as the argument. Because you defined the Draw() function as virtual in the CElement base class, the function for whatever type of element m_pTempElement is pointing to is automatically selected. The new element is drawn normally with the R2_NOTXORPEN mode, because you are drawing it for the first time on a white background.

## Creating an Element

Add the CreateElement() function declaration as a protected member in the Implementation section of the CSketcherView class:

```cpp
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

You can either amend the class definition directly by adding the bolded line, or you can right-click on the class name, CSketcherView, in Class View, select Add > Add Function from the context menu, and add the function through the dialog. The function is protected because it is called only from within the view class.

If you added the declaration to the class definition manually, you'll need to add the complete definition for the function to the .cpp file. This is as follows:

```cpp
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
case ElementType::RECTANGLE:
    return std::make_shared<CRectangle>(m_FirstPoint, m_SecondPoint, color);
case ElementType::CIRCLE:
    return std::make_shared<CCircle>(m_FirstPoint, m_SecondPoint, color);
case ElementType::CURVE:
    return std::make_shared<CCurve>(m_FirstPoint, m_SecondPoint, color);
case ElementType::LINE:
    return std::make_shared<CLine>(m_FirstPoint, m_SecondPoint, color);
default:
    // Something's gone wrong
    AfxMessageBox(_T("Bad Element code"), MB_OK);
    AfxAbort();
    return nullptr;
}
```

You first get a pointer to the document object by calling GetDocument(), as you've seen before. For safety, you use the ASSERT_VALID() macro to ensure that a good pointer is returned. In the debug version of your application, this macro calls the AssertValid() member of the object, which is specified as the argument to the macro. This checks the validity of the current object, and if the pointer is nullptr or the object is defective in some way, an error message is displayed. In the release version of your application, the ASSERT_VALID() macro does nothing.

You cannot use the ElementColor enumerator that the GetElementColor() function returns as a color value when you create an element because it's the wrong type. However, the numerical value of each enumerator is a COLORREF color value so you can cast an enumerator to type COLORREF to get the color value. The switch statement selects the element to be created based on the type returned by GetElementType(). In the unlikely event that the type is not an ElementType enumerator, you display a message box and end the program.

## Dealing with WM_LBUTTONUP Messages

The WM_LBUTTONUP message completes the process of creating an element. The job of this handler is to pass the final version of the element to the document object, and then to clean up the view object data members. You can add an STL container object in the CSketcherDoc class to store elements. You will also need a document class function that you can call when you want to add an element. It's likely that you will want to delete elements from the document at some point. A vector<> would be faster but I'll use a list container here for the experience because you use a vector container to store the points for a curve. Add the following protected data member to CSketcherDoc:

```cpp
std::list<std::shared_ptr<CElement>> m_Sketch; // A list containing the sketch
```

Sketch elements are created on the heap so you can store smart pointers to elements rather than the elements themselves. Add #include directives for the list and memory headers and Element.h to CSketcherDoc.h. When the document object is destroyed, m_Sketch will also be destroyed along with all the elements pointed to by the smart pointers it contains.

Add the following function definitions to the Implementation section of the CSketcherDoc class as public members:

```cpp
// Add a sketch element
void AddElement(std::shared_ptr<CElement>& pElement)
{
    m_Sketch.push_back(pElement);
}

// Delete a sketch element
void DeleteElement(std::shared_ptr<CElement>& pElement)
{
    m_Sketch.remove(pElement);
}
```

The first function adds the smart pointer for an element that you pass as the argument to the list, m_Sketch. The second removes the pointer from the list, which will also delete the element from the heap. You will implement the UI mechanism for deleting sketch elements in the next chapter.

You can now implement the OnButtonUp() handler. Add the following lines to the function definition in CSketcherView.cpp:

```cpp
void CSketcherView::OnButtonUp(UINT nFlags, CPoint point)
{
    // Make sure there is an element
    if(m_pTempElement)
    {
        // Add the element pointer to the sketch
        GetDocument()->AddElement(m_pTempElement);
        InvalidateRect(&m_pTempElement->GetEnclosingRect());
        m_pTempElement.reset();    // Reset the element pointer
    }
}
```

The if statement verifies that m_pTempElement is not nullptr before processing it. It's always possible that the user could press and release the left mouse button without moving the mouse, in which case, no element would have been created. As long as there is an element, the pointer to the element is passed to the document object function that adds it to the sketch. Finally, the m_pTempElement pointer is reset, ready for the next time the user draws an element.

## DRAWING A SKETCH

All the elements that make up a sketch are safely stored in the document object. You now need a way to display the sketch in the view. The OnDraw() function in CSketcherView will do this. Obviously, it will need access to the data for a sketch that is owned by the document object, and ideally this should happen without the document object exposing it to external modification. One way to achieve this is for the document object to make const iterators available. The iterator type name
