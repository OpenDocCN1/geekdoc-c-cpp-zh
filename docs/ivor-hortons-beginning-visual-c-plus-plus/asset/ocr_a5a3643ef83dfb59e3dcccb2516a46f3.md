be possible for an instance of the `CElement` class to be created. A class with a pure virtual function member is an abstract class, and instances of an abstract class can't be created. If you want to use MFC's serialization capability for storing objects, your classes mustn't be abstract. You must also supply a no-arg constructor for a class to be serializable.

> **NOTE** Note that serialization is a general term for writing objects to a file. Serialization in a C++/CLI application will work differently from serialization in the MFC.

You might also be tempted to declare the `GetBoundRect()` function as returning a *pointer* to a `CRect` object — after all, you're going to pass a pointer to the `InvalidateRect()` member function in view class; however, this could lead to problems. You'll be creating the `CRect` object as local to the function, so the pointer would be pointing to a nonexistent object on return from the `GetBoundRect()` function. You could get around this by creating the `CRect` object on the heap, but then, you'd need to take care that it's deleted after use; otherwise, you'd be filling the heap with `CRect` objects — a new one for every call of `GetBoundRect()`.

# The CLine Class

You can amend the definition of the `CLine` class to the following:

```
class CLine : public CElement
{
public:
    //CLine(void);
    virtual void Draw(CDC* pDC); // Function to display a line

    // Constructor for a line object
    CLine(const CPoint& start, const CPoint& end, COLORREF aColor);

protected:
    CPoint m_StartPoint; // Start point of line
    CPoint m_EndPoint; // End point of line

    CLine(void); // Default constructor should not be used
};
```

The data members that define a line are `m_StartPoint` and `m_EndPoint`, and these are both declared to be `protected`. The class has a `public` constructor that has parameters for the values that define a line, and the no-arg default constructor has been moved to the `protected` section of the class to prevent its use externally. The first two constructor parameters are `const` references to avoid copying the `CPoint` objects when a `CLine` object is being created.

# Implementing the CLine Class

You add the implementation of the member functions to the `Elements.cpp` file that was created by the Class Wizard when you created the `CElement` class. The `stdafx.h` file was included in this file to make the definitions of the standard system header files available. You're now ready to add the constructor for the `CLine` class to the `Elements.cpp` file.