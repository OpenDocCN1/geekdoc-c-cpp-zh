```
dc.MoveTo(50, 75) ;
dc.LineTo(100, 25) ;
dc.LineTo(150, 25) ;
dc.LineTo(200, 75) ;
dc.LineTo(150, 125) ;
dc.LineTo(100, 175) ;
dc.LineTo(50, 75) ;
```

# 2.4.8 Drawing an Empty Rectangle

Drawing an empty rectangle requires CRect() for its position and size, while Rectangle() displays the rectangle. The rectangle is represented by an object from the MFC's CRect class. Rectangle() only draws the boundaries of the rectangle; it does not color its inner region.

For example, to draw the rectangle in Figure 2.12 with its top left-hand corner coordinates and bottom right-hand corner coordinates at (50,70) and (300,350), respectively, and having a length of 100 pixels and width of 70 pixels:

```
CRect rect;
rect=CRect(50, 70, 150, 140) ;
dc.Rectangle( rect ) ;
```

or

```
CRect rect;
rect=CRect( CPoint(50, 70), CSize(100, 70) ) ;
dc.Rectangle( rect ) ;
```

# 2.4.9 Drawing a Solid-Filled Color Rectangle

A solid-filled color rectangle is drawn in the same manner as drawing an empty rectangle. The function is FillSolidRect() and it requires two arguments: the rectangle specification and its color.

For example, to draw a solid blue rectangle with its top left-hand corner coordinates at (50,70), having a length of 100 pixels and width of 70 pixels:

```
CRect rect;
int color=RGB(0, 0, 200) ;
rect=CRect( CPoint(50, 70), CSize(100, 70) ) ;
dc.FillSolidRect( rect, color ) ;
```

![](bbox=[0.35, 0.75, 0.65, 0.88])

FIGURE 2.12
Drawing a rectangle.