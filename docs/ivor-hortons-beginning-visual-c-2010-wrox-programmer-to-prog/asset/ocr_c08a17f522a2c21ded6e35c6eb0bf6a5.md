In the file Elements.cpp, you must add the following macro at the beginning:

```
IMPLEMENT_SERIAL(CElement, CObject, VERSION_NUMBER)
```

You can define the constant VERSION_NUMBER in the SketcherConstants.h file by adding the lines:

```
// Program version number for use in serialization
const UINT VERSION_NUMBER = 1;
```

You can then use the same constant when you add the macro for each of the other shape classes. For instance, for the CLine class you should add the line,

```
IMPLEMENT_SERIAL(CLine, CElement, VERSION_NUMBER)
```

and similarly for the other shape classes. When you modify any of the classes relating to the document, all you need to do is change the definition of VERSION_NUMBER in the SketcherConstants.h file, and the new version number applies in all your Serialize() functions. You can put all the IMPLEMENT_SERIAL() statements at the beginning of the file if you like. The complete set is:

```
IMPLEMENT_SERIAL(CElement, CObject, VERSION_NUMBER)
IMPLEMENT_SERIAL(CLine, CElement, VERSION_NUMBER)
IMPLEMENT_SERIAL(CRectangle, CElement, VERSION_NUMBER)
IMPLEMENT_SERIAL(CCircle, CElement, VERSION_NUMBER)
IMPLEMENT_SERIAL(Curve, CElement, VERSION_NUMBER)
IMPLEMENT_SERIAL(CText, CElement, VERSION_NUMBER)
```

# The Serialize() Functions for the Shape Classes

You can now implement the Serialize() member function for each of the shape classes. Start with the CElement class:

```
void CElement::Serialize(Archive& ar)
{
    CObject::Serialize(ar);    // Call the base class function

    if (ar.IsStoring())
    {
        << m_PenWidth        // the pen width
        << m_Color           // Store the color,
        << m_EnclosingRect;  // and the enclosing rectangle
    }
    else
    {
        ar >> m_PenWidth     // the pen width
        >> m_Color           // the color.
        >> m_EnclosingRect;  // and the enclosing rectangle
    }
}
```