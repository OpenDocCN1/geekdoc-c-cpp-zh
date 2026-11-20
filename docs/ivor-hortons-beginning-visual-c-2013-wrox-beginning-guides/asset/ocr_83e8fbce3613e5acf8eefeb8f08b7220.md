header files available and the contents of stdfax.h will be precompiled. Any of your headers that you do not anticipate changing can be included in stdfax.h to have them precompiled too. You can now add the basic code for the CLine constructor to Line.cpp.

# ## The CLine Constructor

The code for the constructor is as follows:

```
```cpp
// CLine class constructor
CLine::CLine(const CPoint& start, const CPoint& end, COLORREF color) :
    CElement (start, color), m_EndPoint { end } {}
```
```

You initialize the inherited m_StartPoint and m_Color members by calling the CElement base class constructor. The pen width is set to 1 by default in this constructor when you omit the third argument. The m_EndPoint member of CLine is initialized in the initialization list for the constructor. You'll add a bit more code to this later.

# ## Drawing a Line

The CPen object you need to draw lines will be the same for all elements. You could usefully add a function within the CElement class definition to create it:

```
```cpp
// Create a pen
void CreatePen(CPen& aPen)
{
    if(!aPen.CreatePen(PS_SOLID, m_PenWidth, m_Color))
    {
        // Pen creation failed
        AfxMessageBox(_T("Pen creation failed.*"), MB_OK);
        AfxAbort();
    }
}
```
```

This will only be called by derived class objects so you can put the definition in a protected section of the class. Defining the function within the class definition will make it inline. The reference parameter allows the function to modify the aPen object that is defined in the calling function. Calling CreatePen() for a CPen object creates a pen and attaches it to the object. You create a pen of the appropriate color with a line thickness specified by m_PenWidth, and you make sure that the creation works. In the unlikely event that it doesn't, the most likely cause is that you're running out of memory, which is a serious problem. This is almost invariably caused by an error in the program, so you have written the function to call AfxMessageBox(), which is an MFC global function to display a message box, and then call AfxAbort() to terminate the program. The first argument to AfxMessageBox() specifies the message, and the second specifies that it should have an OK button. You can get more information on these functions by placing the cursor within the function name in the Editor window and pressing F1.

Without this function in the base class, you would have to repeat this code in the Draw() function in every derived class.