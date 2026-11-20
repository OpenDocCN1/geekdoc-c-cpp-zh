You call the inherited GetDocument() member of the view class to get access to a pointer to the document object and then use this pointer to call the SetModifiedFlag() function.

You now have all the places where you change the sketch. The document object also stores the element type, the element color and the pen width, so you need to track when they change too. Here's how you can update OnColorBlack() for example:

```
```cpp
void CSketchDoc::OnColorBlack()
{
    m_Color = ElementColor::BLACK;    // Set the drawing color to black
    SetModifiedFlag();                // Set the modified flag
}
```
```

Add the same statement to each of the handlers for the other colors and the element types. The handler for setting pen width needs to be updated like this:

```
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
```

If you build and run Sketcher, and modify a document or add elements to it, you'll now get a prompt to save the document when you exit the program. Of course, the File + Save menu option doesn't do anything yet except clear the modified flag and save an empty file to disk. You must implement serialization to get the document written to disk, and that's the next step.

# Serializing the Document

The first step is to implement the Serialize() function for the CSketchDoc class. Within this function, you must add code to serialize the data members of CSketchDoc. The data members that you have declared in the class are as follows:

```
```cpp
protected:
ElementType m_Element{ElementType::LINE };    // Current element type
ElementColor m_Color{ ElementColor::BLACK };  // Current drawing color
std::list<std::shared_ptr<CElement>> m_Sketch; // A list containing the sketch
int m_PenWidth{};                             // Current pen width
CSize m_DocSize{ CSize{ 3000, 3000 } };       // Document size
```
```

These have to be serialized to allow a CSketchDoc object to be deserialized. You need to insert the statements to store and retrieve these data members in the Serialize() member of the class. However, there is a slight problem. The list< std::shared_ptr<CElement>> object is not serializable because the template is not derived from CObject. In fact, none of the STL containers are serializable, so you always have to take care of serializing STL containers yourself.