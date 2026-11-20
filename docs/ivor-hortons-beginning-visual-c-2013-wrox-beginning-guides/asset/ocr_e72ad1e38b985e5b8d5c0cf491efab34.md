serializable. However, you can cast it to type COLORREF, which is serializable because type COLORREF is the same as type long. The m_Element member is of type ElementType, and the serialization process won't handle this directly either. However, you can cast it to an integer for serialization, and then just deserialize it as an integer before casting the value back to ElementType.

For the list of elements, m_Sketch, you first store the count of the number of elements in the list because you will need this to be able to read the elements back. You then write the element pointers that are contained in the shared_ptr objects from the list to the archive in the for loop. Something remarkable happens as a result. The serialization mechanism recognizes that the objects pointed to will be required to reconstruct the document, and will take care of writing those to the archive.

The else clause for the if deals with reading the document object back from the archive. You use the extraction operator to retrieve the first four members from the archive in the same sequence that they were written. The color and element type are read into the local integer variables, color and elementType, and then stored in the m_Color and m_Element members as the correct type.

You read the number of elements recorded in the archive and store it locally in elementCount. Finally, you use elementCount to control the for loop that reads the elements back from the archive and stores them in the list. Note that you don't need to do anything special to take account of the fact that the elements were originally created on the heap. The serialization mechanism takes care of restoring the elements on the heap automatically; all you need to do is pass the pointer for each element to the shared_ptr<CElement> constructor.

In case you are wondering where the list<shared_ptr<CElement>> object comes from when you are deserializing an object, it will be created by the serialization process using the default constructor for the CSketcherDoc class. This is how the basic document object and its uninitialized data members get created. Like magic, isn't it?

That's all you need for serializing the document class data members, but serializing elements from the list causes the Serialize() functions for the element classes to be called to store and retrieve the elements themselves, so you also need to implement serialization for those classes.

# Serializing the Element Classes

All the element classes are serializable in principle because their base class, CElement, is derived from CObject. You specified CObject as the base for CElement solely to get support for serialization. Make sure that the default constructor is defined for each of the element classes. The deserialization process requires that this constructor be defined.

You can add support for serialization to each of the element classes by adding the appropriate macros to the class definitions and implementations, and adding the code to the Serialize() member function of each class to serialize its data members. You can start with the base class, CElement, where you need to modify the class definition as follows:

```
class CElement: public CObject
{
DECLARE_SERIAL(CElement)
protected:
  CPoint m_StartPoint;   // Element position
  int m_PenWidth;        // Pen width
```