```
{
  // Pen creation failed
  AfxMessageBox(_T("Pen creation failed drawing a rectangle"), MB_OK);
  AfxAbort();
}

// Select the pen
CPen* pOldPen = pDC->SelectObject(&aPen);
// Select the brush
CBrush* pOldBrush = (CBrush*)pDC->SelectStockObject(NULL_BRUSH);

// Now draw the rectangle
pDC->Rectangle(m_EnclosingRect);

pDC->SelectObject(pOldBrush);   // Restore the old brush
pDC->SelectObject(pOldPen);     // Restore the old pen
}
```

After setting up the pen and the brush, you simply pass the whole rectangle directly to the Rectangle() function to get it drawn. All that remains to do is to clear up afterward and restore the device context's old pen and brush.

# The CCircle Class

The interface of the CCircle class is no different from that of the CRectangle class. You can define a circle solely by its enclosing rectangle, so the class definition is as follows:

```
// Class defining a circle object
class CCircle: public CElement
{
public:
  // Circle(void);
  virtual void Draw(CDC* pDC);   // Function to display a circle

  // Constructor for a circle object
  CCircle(const CPoint& start, const CPoint& end, COLORREF aColor);

protected:
  CCircle(void);                 // Default constructor - should not be used
};
```

You have defined a public constructor that creates a circle from two points, and the no-arg constructor is protected to prevent its being used externally. You have also added a declaration for the draw function to the class definition.

# Implementing the CCircle Class

As discussed earlier, when you create a circle, the point at which you press the left mouse button is the center, and after you move the cursor with the left button down, the point at which you release the button is a point on the circumference of the final circle. The job of the constructor is to convert these points into the form used in the class to define a circle.