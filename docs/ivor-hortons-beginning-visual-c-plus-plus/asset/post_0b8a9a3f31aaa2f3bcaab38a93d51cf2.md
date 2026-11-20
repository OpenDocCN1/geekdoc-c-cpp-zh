
The first version accepts the x and y coordinates as separate arguments. The second accepts one argument of type POINT, which is a structure defined as follows:

```cpp
typedef struct tagPOINT
{
    LONG x;
    LONG y;
} POINT;
```

The coordinates are members of the `struct` and are of type `LONG` (which is a type defined in the Windows API as a 32-bit signed integer). You may prefer to use a class instead of a structure, in which case, you can use objects of the class `CPoint` anywhere that a `POINT` object can be used. The class `CPoint` has data members `x` and `y` of type `LONG`, and using `CPoint` objects has the advantage that the class also defines functions that operate on `CPoint` and `POINT` objects. This may seem weird because `CPoint` would seem to make `POINT` objects obsolete, but remember that the Windows API was built before MFC was around, and `POINT` objects are used in the Windows API and have to be dealt with sooner or later. I'll use `CPoint` objects in examples, so you'll have an opportunity to see some of the member functions in action.

The return value from the `MoveTo()` function is a `CPoint` object that specifies the current position as it was *before* the move. You might think this a little odd, but consider the situation in which you want to move to a new position, draw something, and then move back. You may not know the current position before the move, and after the move occurs, it is lost, so returning the position before the move makes sure it's available to you if you need it.

## Drawing Lines

You can follow a call to `MoveTo()` in the `OnDraw()` function with a call to the function `LineTo()`, which draws a line in the client area from the current position to the point specified by the arguments to the `LineTo()` function, as illustrated in Figure 16-3.

![](img/285328c3dc38864544b261ce1963585c_992_0.png)

The `CDC` class also defines two versions of the `LineTo()` function that have the following prototypes:

```cpp
BOOL LineTo(int x, int y); // Draw a line to position x,y
BOOL LineTo(POINT aPoint); // Draw a line to position defined by aPoint
```

This offers you the same flexibility in specifying the argument to the function as with `MoveTo()`. You can use a `CPoint` object as an argument to the second version of the function. The function returns `TRUE` if the line was drawn and `FALSE` otherwise.

When the `LineTo()` function is executed, the current position is changed to the point specifying the end of the line. This enables you to draw a series of connected lines by just calling the `LineTo()` function for each line. Look at the following version of the `OnDraw()` function:

```cpp
void CSketcherView::OnDraw(CDC* pDC)
{
    CSketcherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    if (!pDoc)
        return;

    pDC->MoveTo(50, 50);    // Set the current position
    pDC->LineTo(50, 200);   // Draw a vertical line down 150 units
    pDC->LineTo(150, 200);  // Draw a horizontal line right 100 units
    pDC->LineTo(150, 50);   // Draw a vertical line up 150 units
    pDC->LineTo(50, 50);    // Draw a horizontal line left 100 units
}
```

If you plug this code into the Sketcher program and execute it, it will display the document window shown in Figure 16-4. Don't forget to uncomment the parameter name.

![](img/285328c3dc38864544b261ce1963585c_993_0.png)

FIGURE 16-4

The four calls to the LineTo() function draw the rectangle shown counterclockwise, starting with the upper-left corner. The first call uses the current position set by the MoveTo() function; the succeeding calls use the current position set by the previous LineTo() function call. You can use this method to draw any figure consisting of a sequence of lines, each connected to the previous line. Of course, you are also free to use MoveTo() to change the current position at any time.

## Drawing Circles

You have a choice of several function members in the CDC class for drawing circles, but they're all designed to draw ellipses. As you know from high-school geometry, a circle is a special case of an ellipse, with the major and minor axes equal. You can, therefore, use the member function Ellipse() to draw a circle. Like other closed shapes supported by the CDC class, the Ellipse() function fills the interior of the shape with a color that you set. The interior color is determined by a brush that is selected into the device context. The current brush in the device context determines how any closed shape is filled. There are two versions of the Ellipse() function:

```cpp
BOOL Ellipse(int x1, int y1, int x2, int y2);
BOOL Ellipse(LPCRECT lpRect);
```

The first version draws an ellipse bounded by the rectangle defined by the points x1,y1, and x2,y2. In the second version, the ellipse is defined by a RECT object that is pointed to by the argument to the function. The function also accepts a pointer to an object of the MFC class CRect, which has four public data members: left, top, right, and bottom. These correspond to the x and y coordinates of the upper-left and lower-right points of the rectangle, respectively. The CRect class also provides a range of function members that operate on CRect objects, and we shall be using some of these later. The Ellipse() function returns TRUE if the operation was successful and FALSE if it was not.

With either function, the ellipse that is drawn extends up to, but does not include, the right and bottom sides of the rectangle. This means that the width and height of the ellipse are x2–x1 and y2–y1, respectively.

MFC provides the CBrush class that you can use to define a brush. You can set the color of a CBrush object and also define a pattern to be produced when you are filling a closed shape. If you want to draw a closed shape that isn't filled, you can select a null brush in the device context, which leaves the interior of the shape empty. I'll come back to brushes a little later in this chapter.

Another way to draw circles that aren't filled is to use the Arc() function, which doesn't involve brushes. This has the advantage that you can draw any arc of an ellipse, rather than the complete curve. There are two versions of this function in the CDC class, declared as follows:

```cpp
BOOL Arc(int x1, int y1, int x2, int y2, int x3, int y3, int x4, int y4);
BOOL Arc(LPCRECT lpRect, POINT startPt, POINT endPt);
```

In the first version, (x1,y1) and (x2,y2) define the upper-left and lower-right corners of a rectangle enclosing the complete curve. If you make these coordinates into the corners of a square, the curve drawn is a segment of a circle. The points (x3,y3) and (x4,y4) define the start and end points of the segment to be drawn. The segment is drawn counterclockwise. If you make (x4,y4) identical to (x3,y3), you'll generate a complete, apparently closed curve, although it will not, in fact, be closed.

In the second version of Arc(), the enclosing rectangle is defined by a RECT object, and a pointer to this object is passed as the first argument. The POINT objects startPt and endPt in the second version of Arc() define the start and end of the arc to be drawn, respectively.

Here's some code that exercises both the Ellipse() and Arc() functions:

```cpp
void CSketcherView::OnDraw(CDC* pDC)
{
  CSketcherDoc* pDoc = GetDocument();
  ASSERT_VALID(pDoc);
  if (!pDoc)
     return;

  pDC->Ellipse(50,50,150,150);          // Draw the 1st (large) circle

  // Define the bounding rectangle for the 2nd (smaller) circle
  CRect rect(250,50,300,100);
  CPoint start(275,100);                // Arc start point
  CPoint end(250,75);                   // Arc end point
  pDC->Arc(rect, start, end);           // Draw the second circle
}
```

Note that you used a CRect class object instead of a RECT structure to define the bounding rectangle, and that you used CPoint class objects instead of POINT structures. You'll also be using CRect objects later, but they have some limitations, as you'll see. The Arc() and Ellipse() functions do not require a current position to be set, as the position and size of the arc are completely defined by the arguments you supply. The current position is unaffected by the drawing of an arc or an ellipse — it remains exactly wherever it was before the shape was drawn. Now, try running Sketcher with this code in the OnDraw() function. You should get the results shown in Figure 16-5.

![](img/285328c3dc38864544b261ce1963585c_995_0.png)

FIGURE 16-5

Try resizing the borders. The client area is automatically redrawn as you cover or uncover the arcs in the picture. Remember that screen resolution affects the scale of what is displayed. The lower the screen resolution you're using, the larger and farther from the upper-left corner of the client area the arcs will be.

## Drawing in Color

Everything that you've drawn so far has appeared on the screen in black. Drawing always uses a pen object that has a color and a thickness, and you've been using the default pen object that is provided in a device context. You're not obliged to do this, of course — you can create your own pen with a given thickness and color. MFC defines the class CPen to help you do this.

All closed curves that you draw are filled with the current brush in the device context. As mentioned earlier, you can define a brush as an instance of the class CBrush. Take a look at some of the features of CPen and CBrush objects.

### Creating a Pen

The simplest way to create a pen object is first to declare an object of the CPen class:

```cpp
CPen aPen;    // Declare a pen object
```
