
![](img/a15a882028969bf2beb78a417e3d0eec_839_0.png)

## FIGURE 17-1

The Serialize() function in the document object calls the Serialize() function (or uses an overloaded insertion operator) for each of its data members. Where a member is a class object, the Serialize() function for that object serializes each of its data members in turn until eventually, basic data types are written to the file. Because most classes in MFC ultimately derive from CObject, they contain serialization support, so you can almost always serialize MFC class objects.

The data that you'll deal with in the Serialize() member functions of your classes and the application document object are just the data members. The structure of the classes that are involved and any other data necessary to reconstitute your original objects are automatically taken care of by the CArchive object.

Where you derive multiple levels of classes from CObject, the Serialize() function in a class must call the Serialize() member of its direct base class to ensure that the direct base class data members are serialized. Note that serialization doesn't support multiple inheritance, so there can only be one base class for each class defined in a hierarchy.

## How to Implement Serialization for a Class

From the previous discussion, I can summarize the steps that you need to take to add serialization to a class:

- 1. Make sure that the class is derived directly or indirectly from `CObject`.
- 2. Add the `DECLARE_SERIAL()` macro to the class definition (and to the direct base class if the direct base class is not `CObject` or another standard MFC class).
- 3. Declare the `Serialize()` function as a member function of your class.
- 4. Add the `IMPLEMENT_SERIAL()` macro to the file containing the class implementation.
- 5. Implement the `Serialize()` function for your class.

Now let's look at how you can implement serialization for documents in Sketcher.

### APPLYING SERIALIZATION

To implement serialization in Sketcher, you must implement the `Serialize()` function in `CSketcherDoc` so that it deals with all of the data members of that class. You need to add serialization to each of the classes that define objects that may be included in a document. Before you start adding serialization to your classes, you should make some small changes to the program to record when a user changes a sketch document. This isn't essential, but it is highly desirable because it enables the program to guard against the document being closed without saving changes.

### Recording Document Changes

There's already a mechanism for noting when a document changes. It uses an inherited member of the `CSketcherDoc` class, `SetModifiedFlag()`. By calling this function consistently whenever the document changes, you can record the fact that the document has been altered in a data member of the document class object. This causes a prompt to be automatically displayed when you try to exit the application without saving the modified document. The argument to the `SetModifiedFlag()` function is a value of type `BOOL`, and the default value is `TRUE`. When you have occasion to specify that the document was unchanged, you can call this function with the argument `FALSE`.

At present, there are four occasions when you alter a sketch in the document object:

- - When you call the `AddElement()` member of `CSketcherDoc` to add a new element.
- - When you call the `DeleteElement()` member of `CSketcherDoc` to delete an element.
- - When you call `SendToBack()` for the document object.
- - When you move an element.

You can handle these situations easily. All you need to do is add a call to `SetModifiedFlag()` to each of the functions involved in these operations. The definition of `AddElement()` appears in the `CSketcherDoc` class definition. You can extend this to:

```cpp
void AddElement (std::shared_ptr<CElement>& pElement) // Add an element to the list
{
  m_Sketch.push_back(pElement);
  UpdateAllViews (nullptr, 0, pElement.get()); // Tell all the views
  SetModifiedFlag(); // Set the modified flag
}
```

The definition of DeleteElement() is also in the CSketcherDoc definition. You should add one line to it, as follows:

```cpp
void DeleteElement (std::shared_ptr<CElement>& pElement)
{
  m_Sketch.remove(pElement);
  UpdateAllViews (nullptr, 0, pElement.get()); // Tell all the views
  SetModifiedFlag(); // Set the modified flag
}
```

The SendToBack() function needs to have the same line added:

```cpp
void SendToBack (std::shared_ptr<CElement>& pElement)
{
  if(pElement)
  {
    m_Sketch.remove(pElement); // Remove the element from the list
    m_Sketch.push_back(pElement); // Put a copy at the end of the list
    SetModifiedFlag(); // Set the modified flag
  }
}
```

Moving an element occurs in the MoveElement() member function of a view object that is called by the handler for the WM_MOUSEMOVE message, but you only change the document when the left mouse button is pressed. If there's a right-button click, the element is put back to its original position, so you only need to call the SetModifiedFlag() function for the document in the OnButtonDown() function:

```cpp
void CSketcherView::OnLButtonDown(UINT nFlags, CPoint point)
{
  CClientDC aDC(this); // Create a device context
  OnPrepareDC(aDC); // Get origin adjusted
  aDC.DPtoLP(&point); // convert point to Logical
  CSketcherDoc* pDoc (GetDocument()); // Get a document pointer
  if(m_MoveMode)
  { // In moving mode, so drop the element
    m_MoveMode = false; // Kill move mode
    auto pElement(m_pSelected); // Store selected address
    m_pSelected.reset(); // De-select the element
    pDoc->UpdateAllViews(nullptr, 0, pElement.get()); // Redraw all the views
    pDoc->SetModifiedFlag(); // Set the modified flag
  }
  // Rest of the function as before...
}
```

You call the inherited GetDocument() member of the view class to get access to a pointer to the document object and then use this pointer to call the SetModifiedFlag() function.

You now have all the places where you change the sketch. The document object also stores the element type, the element color and the pen width, so you need to track when they change too. Here's how you can update OnColorBlack() for example:

```cpp
void CSketchDoc::OnColorBlack()
{
    m_Color = ElementColor::BLACK;    // Set the drawing color to black
    SetModifiedFlag();                // Set the modified flag
}
```

Add the same statement to each of the handlers for the other colors and the element types. The handler for setting pen width needs to be updated like this:

```cpp
void CSketchDoc::OnPenWidth()
{
    CPenDialog aDlg;                  // Create a local dialog object
    aDlg.m_PenWidth = m_PenWidth;     // Set pen width as that in the document
    if(aDlg.DoModal() == IDOK)        // Display the dialog as modal
    {
        m_PenWidth = aDlg.m_PenWidth; // When closed with OK, get the pen width
        SetModifiedFlag();            // Set the modified flag
    }
}
```

If you build and run Sketcher, and modify a document or add elements to it, you'll now get a prompt to save the document when you exit the program. Of course, the File + Save menu option doesn't do anything yet except clear the modified flag and save an empty file to disk. You must implement serialization to get the document written to disk, and that's the next step.

### Serializing the Document

The first step is to implement the Serialize() function for the CSketchDoc class. Within this function, you must add code to serialize the data members of CSketchDoc. The data members that you have declared in the class are as follows:

```cpp
protected:
ElementType m_Element{ElementType::LINE};    // Current element type
ElementColor m_Color{ElementColor::BLACK};  // Current drawing color
std::list<std::shared_ptr<CElement>> m_Sketch; // A list containing the sketch
int m_PenWidth{};                             // Current pen width
CSize m_DocSize{CSize{3000, 3000}};       // Document size
```

These have to be serialized to allow a CSketchDoc object to be deserialized. You need to insert the statements to store and retrieve these data members in the Serialize() member of the class. However, there is a slight problem. The list<std::shared_ptr<CElement>> object is not serializable because the template is not derived from CObject. In fact, none of the STL containers are serializable, so you always have to take care of serializing STL containers yourself.
