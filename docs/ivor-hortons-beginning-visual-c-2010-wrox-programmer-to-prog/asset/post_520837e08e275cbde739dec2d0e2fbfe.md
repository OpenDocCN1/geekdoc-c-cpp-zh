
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

## The Serialize() Functions for the Shape Classes

You can now implement the Serialize() member function for each of the shape classes. Start with the CElement class:

```
void CElement::Serialize(CArchive& ar)
{
    CObject::Serialize(ar);    // Call the base class function

    if (ar.IsStoring())
    {
        ar << m_PenWidth        // the pen width
        ar << m_Color           // Store the color,
        ar << m_EnclosingRect;  // and the enclosing rectangle
    }
    else
    {
        ar >> m_PenWidth     // the pen width
        >> m_Color           // the color.
        >> m_EnclosingRect;  // and the enclosing rectangle
    }
}
```

This function is of the same form as the one supplied for you in the CSketcherDoc class. All of the data members defined in CElement are supported by the overloaded extraction and insertion operators, and so, everything is done using those operators. Note that you must call the Serialize() member for the CObject class to ensure that the inherited data members are serialized.

For the CLine class, you can code the function as:

```
void CLine::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function

    if (ar.IsStoring())
    {
        ar << m_StartPoint    // Store the line start point,
           << m_EndPoint;     // and the end point
    }
    else
    {
        ar >> m_StartPoint    // Retrieve the line start point,
           >> m_EndPoint;     // and the end point
    }
}
```

Again, the data members are all supported by the extraction and insertion operators of the CArchive object ar. You call the Serialize() member of the base class CElement to serialize its data members, and this calls the Serialize() member of CObject. You can see how the serialization process cascades through the class hierarchy.

The Serialize() function member of the CRectangle class is simple:

```
void CRectangle::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function
}
```

This only calls the direct base class Serialize() function because the class has no additional data members.

The CCircle class doesn't have additional data members beyond those inherited from CElement, either, so its Serialize() function also just calls the base class function:

```
void CCircle::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function
}
```

For the CCurve class, you have rather more work to do. The CCurve class uses a vector<CPoint> container to store the defining points, and because this is not directly serializable, you must take care of it yourself. Having serialized the document, this is not going to be terribly difficult. You can code the Serialize() function as follows:

```
void CCurve::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function
    // Serializing the vector of points
    if (ar.IsStoring())
    {
        ar << m_Points.size();    // Store the point count
        // Now store the points
        for(size_t i = 0 ; i < m_Points.size() ; ++i)
            ar << m_Points[i];
    }
    else
    {
        size_t nPoints(0);
        ar >> nPoints;            // Stores number of points
        // Now retrieve the points
        CPoint point;
        for(size_t i = 0 ; i < nPoints ; ++i)
        {
            ar >> point;
            m_Points.push_back(point);
        }
    }
}
```

You first call the base class Serialize() function to deal with serializing the inherited members of the class. Storing the contents of the vector is basically the same as the technique you used for serializing the document. You first write the number of elements to the archive, then the elements themselves. The CPoint class is serializable, so it takes care of itself. Reading the points back is equally straightforward. You just store each object read from the archive in the vector, m_Points, in the for loop. The serialization process uses the no-arg constructor for the CCurve class to create the basic class object, so the vector<CPoint> member is created within this process.

The last class for which you need to add an implementation of Serialize() to Elements.cpp is CText:

```
void CText::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function
    if (ar.IsStoring())
    {
        ar << m_String;        // Store the text string
    }
    else
    {
        ar >> m_String;        // Retrieve the text string
    }
}
```

After calling the base class function, you serialize the m_String data member using the insertion and extraction operators for ar. The CString class, although not derived from CObject, is still fully supported by CArchive with these overloaded operators.

## EXERCISING SERIALIZATION

That's all you have to do to implement the storing and retrieving of documents in the Sketcher program! The Save and Open menu options in the file menu are now fully operational without adding any more code. If you build and run Sketcher after incorporating the changes I've discussed in this chapter, you'll be able to save and restore files and be automatically prompted to save a modified document when you try to close it or exit from the program, as shown in Figure 19-2.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1180_0.png)

FIGURE 19-2

The prompting works because of the SetModifiedFlag() calls that you added everywhere you updated the document. If you click the Yes button in the screen shown in Figure 19-2, you'll see the File > Save As dialog box shown in Figure 19-3.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1181_0.png)

FIGURE 19-3

This is the standard dialog box for this menu item under Windows. If yours looks a little different, it's probably because you are using a different version of the Windows operating system from mine. The dialog is all fully working, supported by code supplied by the framework. The file name for the document has been generated from that assigned when the document was first opened, and the file extension is automatically defined as .skp. The application now has full support for file operations on documents. Easy, wasn't it?

## PRINTING A DOCUMENT

It's time to take a look at how you can print a sketch. You already have a basic printing capability implemented in the Sketcher program, courtesy of the Application Wizard and the framework. The File ▶ Print, File ▶ Print Setup, and File ▶ Print Preview menu items all work. Selecting the File ▶ Print Preview menu item displays a window showing the current Sketcher document on a page, as shown in Figure 19-4.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1181_1.png)

FIGURE 19-4

Whatever is in the current document is placed on a single sheet of paper at the current view scale. If the document's extent is beyond the boundary of the paper, the section of the document off the paper won't be printed. If you select the Print button, this page is sent to your printer.
