![](bbox=[0.356, 0.113, 0.642, 0.218])

FIGURE 2.13
Drawing an ellipse.

# 2.4.10 Drawing an Ellipse

It follows that an ellipse is drawn in the same manner as in drawing a rectangle, using the function Ellipse(). For example, the following code segment draws the ellipse in Figure 2.13, whose top left-hand and bottom right-hand coordinates are (50,100) and (250,200), respectively:

```
```cpp
CRect rect;
rect=CRect (50, 100, 250, 200);
dc.Ellipse (rect);
```
```

or

```
```cpp
CRect rect;
rect=CRect (CPoint (50, 100), CSize (200, 100));
dc.Ellipse (rect);
```
```

# 2.4.11 Drawing a Circle

A circle is an ellipse whose x and y radii are the same. Therefore, the same function Ellipse() can be used to draw a circle.

Figure 2.14 shows a circle with its center at (100,150) and with a radius of 50 pixels. In drawing this circle, simple deductions produce (50,100) and (150,200) as its top left-hand and bottom right-hand coordinates, respectively. Therefore, the code segment becomes

![](bbox=[0.356, 0.683, 0.642, 0.853])

FIGURE 2.14
Drawing a circle.