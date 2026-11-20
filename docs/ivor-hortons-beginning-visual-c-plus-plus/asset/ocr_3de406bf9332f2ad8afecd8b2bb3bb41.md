```
public:
    ~CRectangle(void);
    virtual void Draw(CDC* pDC);      // Function to display a rectangle
    // Constructor for a rectangle object
    CRectangle(const CPoint& start, const CPoint& end, COLORREF aColor);
protected:
    CRectangle(void);      // Default constructor - should not be used
);
```

The no-arg constructor is now protected to prevent its being used externally. The definition of the rectangle becomes very simple — just a constructor, the virtual Draw() function, plus the no-arg constructor in the protected section of the class.

# The CRectangle Class Constructor

The code for the new CRectangle constructor is somewhat similar to that for a CLine constructor:

```
// CRectangle class constructor
CRectangle::CRectangle(const CPoint& start, const CPoint& end, COLORREF aColor)
{
    m_Color = aColor;      // Set rectangle color
    m_PenWidth = 1;      // Set pen width
    // Defines the enclosing rectangle
    m_EnclosingRect = CRect(start, end);
    m_EnclosingRect.NormalizeRect();
}
```

If you modified the CRectangle class definition manually, there is no skeleton definition for the constructor, so you just need to add the definition directly to Elements.cpp. The constructor just stores the color and pen width and computes the enclosing rectangle from the points passed as arguments.

# Drawing a Rectangle

There is a member of the CDC class called Rectangle() that draws a rectangle. This function draws a closed figure and fills it with the current brush. You may think that this isn't quite what you want because you want to draw rectangles as outlines only, but by selecting a NULL_BRUSH that is exactly what you will draw. Just so you know, there's also a function PolyLine(), which draws shapes consisting of multiple line segments from an array of points, or you could have used LineTo() again, but the easiest approach is to use the Rectangle() function:

```
// Draw a CRectangle object
void CRectangle::Draw(CDC* pDC)
{
    // Create a pen for this object and
    // initialize it to the object color and line width of m_PenWidth
    CPen aPen;
    if(!aPen.CreatePen(PS_SOLID, m_PenWidth, m_Color))
```