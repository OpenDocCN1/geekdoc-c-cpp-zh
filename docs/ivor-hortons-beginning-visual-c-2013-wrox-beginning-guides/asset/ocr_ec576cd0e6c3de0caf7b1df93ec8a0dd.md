The data member is supported by the extraction and insertion operators of the `CArchive` object `ar`.
You call the `Serialize()` member of the base class `CElement` to serialize its data members, and this
calls the `Serialize()` member of `CObject`. You can see how serialization cascades through the class
hierarchy.

The `Serialize()` member of the `CRectangle` class is simple:

```
void CRectangle::Serialize(CArchive& ar)
{
  CElement::Serialize(ar); // Call the base class function
  if (ar.IsStoring())
  { // Writing to the file
    ar << m_BottomRight; // Bottom-right point for the rectangle
  }
  else
  { // Reading from the file
    ar >> m_BottomRight;
  }
}
```

This calls the direct base class `Serialize()` function and serializes the bottom-right point for the
rectangle.

The function implementation for the `CCircle` class is identical to that for the `CRectangle` class:

```
void CCircle::Serialize(CArchive& ar)
{
  CElement::Serialize(ar); // Call the base class function
  if (ar.IsStoring())
  { // Writing to the file
    ar << m_BottomRight; // Bottom-right point for the circle
  }
  else
  { // Reading from the file
    ar >> m_BottomRight;
  }
}
```

For the `CCurve` class, you have rather more work to do. The `CCurve` class uses a `vector<CPoint>`
container to store the defining points, and because this is not directly serializable, you must take
care of it yourself. Having serialized the document, this is not going to be terribly difficult. You can
code the `Serialize()` function as follows:

```
void CCurve::Serialize(CArchive& ar)
{
  CElement::Serialize(ar); // Call the base class function
  // Serialize the vector of points
  if (ar.IsStoring())
  {
    ar << m_Points.size(); // Store the point count
    // Now store the points
    for(const auto& Point : m_Points)
      ar << point;
  }
}
```