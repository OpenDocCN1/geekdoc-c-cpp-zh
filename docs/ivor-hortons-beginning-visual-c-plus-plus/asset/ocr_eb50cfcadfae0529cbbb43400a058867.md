Because you are creating CElement class objects in the view class member functions, and you refer to the CElement class in defining the data member that points to a temporary element, you should add a #include directive for Elements.h to SketchView.h, immediately following the #pragma once directive.

# The CElement Class

You can now start to fill out the element class definitions. You’ll be doing this incrementally as you add more and more functionality to the Sketcher application — but what do you need right now? Some data items, such as color, are clearly common to all types of element, so you can put those in the CElement class so that they are inherited in each of the derived classes; however, the other data members in the classes that define specific element properties will be quite disparate, so you’ll declare these members in the particular derived class to which they belong.

Thus, the CElement class will contain only virtual functions that are replaced in the derived classes, plus data and function members that are the same in all the derived classes. The virtual functions will be those that are selected automatically for a particular object through a pointer. You could use the Add Member Wizard you used previously to add these members to the CElement class, but modify the class manually, for a change. For now, you can modify the CElement class definition to the following:

```
class CElement: public CObject
{
protected:
    int m_PenWidth;        // Pen width
    COLORREF m_Color;      // Color of an element

public:
    virtual ~CElement();   //
    virtual void Draw(CDC* pDC) () // Virtual draw operation
    CRect GetBoundRect() const;   // Get the bounding rectangle for an element

protected:
    CElement();            // Here to prevent it being called
};
```

I have changed the access for the constructor from public to protected to prevent it from being called from outside the class. At the moment, the members to be inherited by the derived classes are a data member storing the color, m_Color, a member storing the pen width, and a member function that calculates the rectangle bounding an element, GetBoundRect(). This function returns a value of type CRect that is the rectangle bounding the shape.

You also have a virtual Draw() function that is implemented in the derived classes to draw the particular object in question. The Draw() function needs a pointer to a CDC object passed to it to provide access to the drawing functions that you saw earlier that allow drawing in a device context.

You might be tempted to declare the Draw() member as a pure virtual function in the CElement class — after all, it can have no meaningful content in this class. This would also force its definition in any derived class. Normally, you would do this, but the CElement class inherits a facility from CObject called serialization that you’ll use later for storing objects in a file, and this requires that it