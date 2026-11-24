7. Write a Rectangle method called intersect: that takes a rectangle as an argument and returns a rectangle representing the overlapping area between the two rectangles. For example, given the two rectangles shown in Figure 8.10, the method should return a rectangle whose origin is at (400, 420), whose width is 50, and whose height is 60.

If the rectangles do not intersect, return one whose width and height are zero and whose origin is at (0, 0).

![](bbox=[0.283, 0.263, 0.632, 0.415])

Figure 8.10 Intersecting rectangles

8. Write a method for the Rectangle class called draw that draws a rectangle using dashes and vertical bar characters. The following code sequence

```
Rectangle *myRect = [Rectangle alloc] init];
[myRect setWidth: 10 andHeight: 3];
[myRect draw];
[myRect release];
```

would produce the following output:

![](bbox=[0.183, 0.645, 0.277, 0.702])

> **Note**
> You should use printf to draw your characters, since NSLog will display a new line each time it's called.