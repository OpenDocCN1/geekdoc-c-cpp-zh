
You can handle these three situations easily. All you need to do is add a call to `SetModifiedFlag()` to each of the functions involved in these operations. The definition of `AddElement()` appears in the `CSketchDoc` class definition. You can extend this to:

```cpp
void AddElement(CElement* pElement) // Add an element to the list
{
   m_ElementList.push_back(pElement);
   SetModifiedFlag(); // Set the modified flag
}
```

You can get to the definition of `DeleteElement()` in `CSketchDoc` by clicking the function name in the Class View pane. You should add one line to it, as follows:

```cpp
void CSketchDoc::DeleteElement(CElement* pElement)
{
   if(pElement)
   {
      m_ElementList.remove(pElement); // Remove the pointer from the list
      delete pElement; // Delete the element from the heap
      SetModifiedFlag(); // Set the modified flag
   }
}
```

Note that you must only set the flag if `pElement` is not `nullptr`, so you can't just stick the function call anywhere.

In a view object, moving an element occurs in the `MoveElement()` member called by the handler for the `WM_MOUSEMOVE` message, but you only change the document when the left mouse button is pressed. If there's a right-button click, the element is put back to its original position, so you only need to add the call to `SetModifiedFlag()` function for the document to the `OnLButtonDown()` function, as follows:

```cpp
void CSketchView::OnLButtonDown(UINT nFlags, CPoint point)
{
   CClientDC aDC(this); // Create a device context
   OnPrepareDC(aDC); // Get origin adjusted
   aDC.DPtoLP(&point); // convert point to Logical

   if(m_MoveMode)
   {
      // In moving mode, so drop the element
      m_MoveMode = false; // Kill move mode
      m_pSelected = nullptr; // De-select the element
      GetDocument()->UpdateAllViews(0); // Redraw all the views
      GetDocument()->SetModifiedFlag(); // Set the modified flag
      return;
   }
   // Rest of the function as before...
}
```

You call the inherited `GetDocument()` member of the view class to get access to a pointer to the document object and then use this pointer to call the `SetModifiedFlag()` function. You now have all the places where you change the document covered.

If you build and run Sketcher, and modify a document or add elements to it, you’ll now get a prompt to save the document when you exit the program. Of course, the File ➞ Save menu option doesn’t do anything yet except clear the modified flag and save an empty file to disk. You must implement serialization to get the document written away to disk properly, and that’s the next step.

## Serializing the Document

The first step is the implementation of the Serialize() function for the CSketchDoc class. Within this function, you must add code to serialize the data members of CSketchDoc. The data members that you have declared in the class are as follows:

```cpp
protected:
    int m_PenWidth;          // Current pen width
    CSize m_DocSize;         // Document size
    ElementType m_Element;   // Current element type
    COLORREF m_Color;        // Current element color
    std::list<CElement*> m_ElementList; // List of elements in the sketch
```

These are the data members that have to be serialized to allow a CSketchDoc object to be deserialized. All that’s necessary is to insert the statements to store and retrieve these five data members in the Serialize() member of the class. However, there is a slight problem. The list<CElement*> object is not serializable because the template is not derived from CObject. In fact, none of the STL containers are serializable, so you always have to take care of serializing STL containers yourself.

All is not lost, however. If you can serialize the objects that the pointers in the container point to, you will be able to reconstruct the container when we want to read it back.

> NOTE The MFC does define container classes such as CList that are serializable. However, if you used these in Sketcher, you would not learn about how you can make a class serializable.

You can implement serialization for the document object with the following code:

```cpp
void CSketchDoc::Serialize(CArchive& ar)
{
    if (ar.IsStoring())
    {
        ar << m_Color          // Store the current color
           << static_cast<int>(m_Element) // the current element type as an integer
           << m_PenWidth      // and the current pen width
           << m_DocSize;      // and the current document size

        ar << m_ElementList.size(); // Store the number of elements in the list

        // Now store the elements from the list
        for(auto iter = m_ElementList.begin(); iter != m_ElementList.end(); ++iter)
        {
            ar << *iter;          // Store the element
        }
    }
    else
    {
        int elementType(0);       // Stores element type
        ar >> m_Color             // Retrieve the current color
           >> elementType         // Retrieve the current type as an integer
           >> m_PenWidth          // and the current pen width
           >> m_DocSize;          // and the current document size

        m_Element = static_cast<ElementType>(elementType);

        size_t elementCount(0);   // Count of number of elements
        CElement* pElement(nullptr); // Element pointer
        ar >> elementCount;       // retrieve the element count
        // Now retrieve all the elements and store in the list
        for(size_t i = 0 ; i < elementCount ; ++i)
        {
            ar >> pElement;
            m_ElementList.push_back(pElement);
        }
    }
}
```

For three of the data members, you just use the extraction and insertion operators that are overloaded in the `CArchive` class. This works for the data member `m_Color`, even though its type is `COLORREF`, because type `COLORREF` is the same as type `long`. The `m_Element` member is of type `ElementType`, and the serialization process won't handle this directly. However, an `enum` type is an integer type, so you can cast it to an integer for serialization, and then just deserialize it as an integer before casting the value back to `ElementType`.

For the list of elements, `m_ElementList`, you first store the count of the number of elements in the list in the archive, because you will need this to be able to read the elements back. You then write the elements from the list to the archive in the `for` loop. You use the `<<` operator to write `*iter`, which is a pointer of type `CElement*`, to the archive. The serialization mechanism will recognize that `*iter` is a pointer and take care of writing the element pointed to by `*iter` to the archive.

The `else` clause for the `if` deals with reading the document object back from the archive. You use the extraction operator to retrieve the first four members from the archive in the same sequence that they were written. The element type is read into the local integer variable, `elementType`, and then stored in `m_Element` as the correct type.

You read the number of elements recorded in the archive and store it locally in `elementCount`. Finally, you use `elementCount` to control the `for` loop that reads the elements back from the archive and stores them in the list. Note that you don't need to do anything special to take account of the fact that the elements were originally created on the heap. The serialization mechanism takes care of restoring the elements on the heap automatically.

In case you are wondering where the `list<CElement*>` object comes from when you are deserializing an object, it will be created by the serialization process using the default constructor for the `CSketchDoc` class. This is how the basic document object and its uninitialized data members get created. Like magic, isn't it?

That's all you need for serializing the document class data members, but serializing the elements from the list causes the Serialize() functions for the element classes to be called to store and retrieve the elements themselves, so you also need to implement serialization for those classes.

## Serializing the Element Classes

All the shape classes are serializable because you derived them from their base class, CElement, which, in turn, is derived from CObject. The reason that you specified CObject as the base for CElement was solely to get support for serialization. Make sure that the default constructor is actually defined for each of the shape classes. The deserialization process requires that this constructor be defined.

You can now add support for serialization to each of the shape classes by adding the appropriate macros to the class definitions and implementations, and adding the code to the Serialize() function member of each class to serialize its data members. You can start with the base class, CElement, where you need to modify the class definition as follows:

```cpp
class CElement: public CObject
{
DECLARE_SERIAL(CElement)
protected:
    int m_PenWidth;        // Pen width
    COLORREF m_Color;      // Color of an element
    CRect m_EnclosingRect; // Rectangle enclosing an element

public:
    virtual ~CElement();   // Virtual draw operation
    virtual void Draw(CDC* pDC, CElement* pElement=0) {} // Move an element
    virtual void Move(const CSize& aSize) {}
    CRect GetBoundingRect() const; // Get the bounding rectangle for an element
    virtual void Serialize(CArchive& ar); // Serialize function for the class

protected:
    CElement(void);        // Here to prevent it being called
};
```

You add the DECLARE_SERIAL() macro and a declaration for the virtual function Serialize(). You already have the default constructor that was created by the Application Wizard. You changed it to protected in the class, although it doesn't matter what its access specification is as long as it appears explicitly in the class definition. It can be public, protected, or private, and serialization still works. If you forget to include a default constructor in a class, though, you'll get an error message when the IMPLEMENT_SERIAL() macro is compiled.

You should add the DECLARE_SERIAL() macro to each of the derived classes CLine, CRectangle, CCircle, CCurve, and CText, with the relevant class name as the argument. You should also add a declaration for the Serialize() function as a public member of each class.
