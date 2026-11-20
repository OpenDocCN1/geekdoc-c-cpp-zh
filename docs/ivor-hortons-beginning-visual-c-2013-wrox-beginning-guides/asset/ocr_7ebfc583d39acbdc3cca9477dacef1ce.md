The first version accepts the x- and y-coordinates as separate arguments. The second accepts one argument of type POINT. This is a structure that is defined as:

```
typedef struct tagPOINT
{
    LONG x;
    LONG y;
} POINT;
```

The coordinates are the x and y members of the struct and are of type LONG, which is a type defined in the Windows API as a 32-bit signed integer. You may prefer to use a class instead of a structure, in which case, you can use a CPoint object anywhere that a POINT object can be used. The CPoint class has data members x and y of type LONG, and using CPoint objects has the advantage that the class also defines functions that operate on both CPoint and POINT objects. This may seem weird because CPoint would seem to make POINT objects obsolete, but remember that the Windows API was built before the MFC was around, and POINT objects are used in the Windows API and have to be dealt with sooner or later. I'll use CPoint objects in examples, so you'll see some of the functions in action.

The MoveTo() function returns a CPoint object that specifies the current position as it was before the move. You might think this is a little odd, but consider the situation in which you want to move to a new position, draw something, and then move back. You may not know the current position before the move, and it is lost after the move occurs, so returning the position as it was before the move makes sure it's available if you need it.

# Drawing Lines

You can follow the call to MoveTo() in the OnDraw() function with a call to the LineTo() function, which draws a line in the client area from the current position to the point specified by the arguments, as illustrated in Figure 14-3.

![](bbox=[0.09, 0.62, 0.64, 0.82])

FIGURE 14-3

The CDC class defines two versions of the LineTo() function that have the following prototypes:

```
BOOL LineTo(int x, int y); // Draw a line to position x,y
BOOL LineTo(POINT aPoint); // Draw a line to position defined by aPoint
```