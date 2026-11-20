```
(std::min)(first.y, second.y),
(std::max)(first.x, second.x),
(std::max)(first.y, second.y));
int width {penWidth == 0 ? 1 : penWidth}; // Inflate rect by at least 1
m_EnclosingRect.InflateRect(width, width);
}
```

The AddSegment() member implementation should be changed to:

```
void CCurve::AddSegment(const CPoint& point)
{
    m_Points.push_back(point); // Add the point to the end

    // Modify the enclosing rectangle for the new point
    int width {m_PenWidth == 0 ? 1 : m_PenWidth}; // Deflate rect by at least 1

    m_EnclosingRect = CRect(std::min(point.x, m_EnclosingRect.left),
                            (std::min)(point.y, m_EnclosingRect.top),
                            (std::max)(point.x, m_EnclosingRect.right),
                            (std::max)(point.y, m_EnclosingRect.bottom));
    m_EnclosingRect.InflateRect(width, width);
}
```

That's got the element classes covered. Now you must alter the rest of Sketcher to use the new element constructors.

# Creating Elements in the View

The last change you need to make is to the CreateElement() member of CSketcherView. Because you have added the pen width as an argument to the constructors for each of the shapes, you must update the calls to the constructors to reflect this. Change the definition of CSketcherView::CreateElement() to the following:

```
std::shared_ptr<CElement> CSketcherView::CreateElement() const
{
    // Get a pointer to the document for this view
    CSketcherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); // Verify the pointer is good

    // Get the current element color
    COLORREF color {static_cast<COLORREF>(pDoc->GetElementColor())};

    int penWidth{pDoc->GetPenWidth()}; // Get current pen width

    // Now select the element using the type stored in the document
    switch(pDoc->GetElementType())
    {
    case ElementType::RECTANGLE:
        return std::make_shared<CRectangle>(m_FirstPoint, m_SecondPoint,
                                            color, penWidth);
```