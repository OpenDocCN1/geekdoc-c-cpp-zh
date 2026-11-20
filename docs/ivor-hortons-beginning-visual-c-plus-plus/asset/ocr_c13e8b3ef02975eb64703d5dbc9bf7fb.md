This function is of the same form as the one supplied for you in the CSketcherDoc class. All of the data members defined in CElement are supported by the overloaded extraction and insertion operators, and so, everything is done using those operators. Note that you must call the Serialize() member for the CObject class to ensure that the inherited data members are serialized.

For the CLine class, you can code the function as:

```
void CLine::Serialize(CArchive& ar)
{
    CElement::Serialize(ar);    // Call the base class function

    if (ar.IsStoring())
    {
        ar << m_StartPoint      // Store the line start point,
           << m_EndPoint;       // and the end point
    }
    else
    {
        ar >> m_StartPoint      // Retrieve the line start point,
           >> m_EndPoint;       // and the end point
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

For the CCurve class, you have rather more work to do. The CCurve class uses a vector<CPoint> container to store the defining points, and because this is not directly serializable, you must