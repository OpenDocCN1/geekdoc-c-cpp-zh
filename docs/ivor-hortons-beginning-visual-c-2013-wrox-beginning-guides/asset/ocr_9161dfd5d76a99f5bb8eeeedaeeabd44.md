A further point to consider is how you are to calculate the enclosing rectangle. You can define this by getting the minimum-x and minimum-y pair from all the defining points to establish the upper-left corner of the rectangle, and the maximum-x and maximum-y pair for the bottom right. The easiest way of generating the enclosing rectangle is to compute it initially in the constructor based on the first two points and then re-compute it incrementally in the AddSegment() function as points are added to the curve.

Add an #include directive for the vector header to Curve.h. You can modify the CCurve class definition to the following:

```
class CCurve : public CElement
{
public:
    virtual ~CCurve();
    virtual void Draw(CDC* pDC) override; // Function to display a curve

    // Constructor for a curve object
    CCurve(const CPoint& first, const CPoint& second, COLORREF color);

    void AddSegment(const CPoint& point); // Add a segment to the curve

protected:
    std::vector<CPoint> m_Points; // Points defining the curve
    CCurve(); // Default constructor - should not be used
};
```

You can add the definition for the constructor in Curve.cpp:

```
// Constructor for a curve object
CCurve::CCurve(const CPoint& first, const CPoint& second, COLORREF color) :
    CElement {first, color}
{
    // Store the second point in the vector
    m_Points.push_back(second);
    m_EnclosingRect = CRect {
        (std::min)(first.x, second.x), (std::min)(first.y, second.y),
        (std::max)(first.x, second.x), (std::max)(first.y, second.y)};
    m_EnclosingRect.InflateRect(m_PenWidth, m_PenWidth);
}
```

The constructor receives the first two defining points as arguments so it defines a curve with only one segment. The first point is stored in the m_StartPoint member by the CElement constructor. The second point is stored in the vector, m_Points. I’m sure you recall that the push_back() function adds an element to the end of a vector. You use the std::min() and std::max() template functions in the creation of the enclosing rectangle so you’ll need an #include directive for the algorithm header in Curve.cpp.

You can define the Draw() function for a curve like this:

```
// Draw a curve
void CCurve::Draw(CDC* pDC)
{
```