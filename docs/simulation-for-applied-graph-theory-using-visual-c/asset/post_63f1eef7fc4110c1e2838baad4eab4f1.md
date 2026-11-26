
![](img/a8606142bc4a7ea7790e3e66c279b754_34_0.png)

FIGURE 2.7 Organization of Code2A.

```
afx_msg void OnPaint();
DECLARE_MESSAGE_MAP()
};
class CMyWinApp : public CWinApp
{
    public:
    virtual BOOL InitInstance();
};
CMyWinApp MyApplication;
BOOL CMyWinApp::InitInstance(void)
{
    m_pMainWnd = new CCode2A;
    m_pMainWnd->ShowWindow(m_nCmdShow);
    return TRUE;
}
```

```
//Code2A.cpp
#include "Code2A.h"
BEGIN_MESSAGE_MAP(CCode2A, CFrameWnd)
ON_WM_PAINT()
END_MESSAGE_MAP()
CCode2A::CCode2A()
{
    Create(0,L"Code2A: My skeleton Windows");
}
CCode2A::~CCode2A()
{
}
void CCode2A::OnPaint()
{
    CPaintDC dc(this);
    dc.TextOut(100,50,L"Welcome to Windows..." );
}
```

## 2.4 Windows Resources for Text and Graphics

A single point in Windows with its own unique coordinates is represented as a pixel. It follows that all text and graphics objects in Windows are constructed from a group of pixels. For example, a line is produced from a set of successive pixels aligned according to the direction of the line. A circle is obtained from pixels that are equidistant from their center. A rectangle is constructed from two pairs of matching lines. A curve is obtained from the successive placement of pixels whose shape is governed by a mathematical function.

What tools are needed in graphics? Pens, brushes, paints, and so forth, just like what an artist requires. A programmer will need to have previously applied difficult low-level routines using C or the assembly language in order to display graphics in Windows. Obviously, a number of ready-made tools from GDI bypass these tedious steps and cut the development time for displaying graphics on Windows.

Table 2.1 summarizes some of the most common graphical GDI functions in MFC. They include primitive functions for drawing a point, a line, an arc, a circle, an ellipse, a rectangle, and a polygon. The primitives can be applied for drawing most other sophisticated graphics objects. For example, a mathematical curve can be drawn by plotting straight lines between points that are close to each other successively.

### TABLE 2.1 Common Functions for Displaying Graphics in the CDC Class

| Function | Description |
| :--- | :--- |
| Arc() | Draws an arc |
| BitBlt() | Copies a bitmap to the current device context |
| CRect() | Defines the rectangle position and size |
| Ellipse() | Draws an ellipse (including a circle) |
| FillRect() | Fills a rectangular region with the indicated color |
| FillSolidRect() | Creates a rectangle using the specified fill color |
| GetClientRect() | Returns the size of the window to a CRect object |
| GetPixel() | Gets the pixel value at the current position |
| LineTo() | Draws a line to the given coordinates |
| MoveTo() | Sets the current pen position to the coordinates |
| PolyLine() | Draws a series of lines passing through the given points |
| Rectangle() | Draws a rectangle according to the given coordinates |
| RGB() | Creates color from the red, green, and blue palettes |
| SelectObject() | Selects the indicated GDI drawing object |
| SetPixel() | Draws a pixel according to the chosen color |

We list some of the most fundamental text and graphical primitives based on the MFC functions in Table 2.1. The following tasks are discussed, assuming a device context called dc has been created in the program.

### 2.4.1 Setting Up the Device Context

A device context is needed to access resources such as writing text, drawing graphics, and displaying images in the main window. The device context is created as an object from the `CPaintDC` if the function is `OnPaint()` or `CClientDC` if the function is other than `OnPaint()`. The following example creates `dc` as a device context object in the normal `CFrameWnd` window (designated as `this`).

```
CPaintDC dc(this); or CClientDC dc(this).
```

### 2.4.2 Formatted Text Output

By default, text is displayed as a string in Windows. Therefore, any other form of data requires conversion to a string before it can be displayed. The data include common variables: integer, floating-point, and character. In converting to their types, the data are identified according to their identifiers.

Formatted text is a string of message that includes data that have been formatted from their original type in `int`, `double`, and so forth. Text can be formatted for display as a `CString` object according to the identifiers using the function `Format()`. This function allows text to be formatted according to the correct data type using several identifiers in the same manner as the famous C function `printf()`. Table 2.2 lists some of the most common data types supported in `Format()`.

The example in Figure 2.8 illustrates how the data `a` and `x`, whose types are `int` and `double`, respectively, are recognized through their identifiers, formatted as a string, and displayed at (50,85).

| Identifier | Variable Type |
|------------|---------------|
| %c         | char          |
| %s         | char*         |
| %d         | int           |
| %f         | float         |
| %lf        | double        |

```
CString s;
int a=76;
double x=5.275;
s.Format("a is %d, x is %f\n",a,x);
dc.TextOut(50, 85, s);
```

![](img/a8606142bc4a7ea7790e3e66c279b754_36_0.png)

### 2.4.3 Setting the Pen Color

A pen is needed to draw an object with color attributes in Windows. By default, the pen color is black with a default thickness of 1 pixel. A pen can be created by declaring an object from the MFC's CPen class.

For example, the following code segment creates an object called myPen to represent a blue pen with a thickness of 3 pixels, and then selects this pen for drawing:

```
CPen myPen( PS_SOLID, 3, RGB( 0, 0, 200) );
dc.SelectObject( myPen );
```

### 2.4.4 Defining a Point in Windows

A point in Windows is a pixel defined as an object from the class CPoint. The point has two components, the x and y coordinates, which represent the column and row numbers, respectively. The values for the point are integer numbers ranging from 0 to the maximum size of the window.

The following code segment creates a point pt with Windows coordinates of (70,50):

| CPoint pt;<br>pt = CPoint(70,50); | or |
| CPoint pt;<br>pt.x = 70; pt.y = 50; | |

### 2.4.5 Plotting a Point in Windows

A point can be plotted in Windows using MFC's SetPixel(). The point is plotted as a pixel at the indicated Windows location using the current pen color. For example, the following statement plots a pixel at (340,200):

```
dc.SetPixel( 340, 200 );
```

A single pixel may not appear to be visible on the screen, especially if the screen is high resolution. Therefore, in order to improve its visibility, a single point may be represented as a group of connected pixels.

### 2.4.6 Drawing a Line

Drawing a straight line requires moving the pen to the starting point through MoveTo(), and then dragging the pen to the ending point using LineTo(). For example, to draw a straight line from (250,280) to (100,340), as in Figure 2.9:

![](img/a8606142bc4a7ea7790e3e66c279b754_37_0.png)

FIGURE 2.9 Drawing a line.

![](img/a8606142bc4a7ea7790e3e66c279b754_38_0.png)

FIGURE 2.10 Drawing multiple connected lines.

```
dc.MoveTo(250, 280);
dc.LineTo(100, 340);
```

All other shapes involving lines are drawn using the above concept. For example, the following codes draw a track involving six points in the order from start to finish (50,300), (50,340), (130,340), (130,160), and (330,160), and (330,300), as in Figure 2.10:

```
dc.MoveTo(50, 300);
dc.LineTo(50, 340);
dc.LineTo(130, 340);
dc.LineTo(130, 160);
dc.LineTo(330, 160);
dc.LineTo(330, 300);
```

### 2.4.7 Drawing a Polygon

A polygon can be drawn by placing the pen at the starting point through MoveTo(), and then dragging the pen along the other points in the polygon using LineTo().

The following code segment draws a hexagon whose vertices are at (50,75), (100,25), (150,25), (200,75), (150,125), and (100,125), as in Figure 2.11:

![](img/a8606142bc4a7ea7790e3e66c279b754_38_1.png)

FIGURE 2.11 Hexagon constructed from lines.
