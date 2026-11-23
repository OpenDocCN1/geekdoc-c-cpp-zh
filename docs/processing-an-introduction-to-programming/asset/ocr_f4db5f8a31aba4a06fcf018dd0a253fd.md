Next, we'll declare a variable to store the distance between the tip of the mouse pointer and the center of the Circle object. To calculate this distance, we can use Processing's dist() function, which measures the pixel distance between two pixel locations on the canvas. The general form of this function is

```
dist(row1, col1, row2, col2)
```

The dist() function returns the distance between the two pixel locations as a float value. We'll assign this calculated distance to a float variable mouseDistance:

```
void update()
{
  int radius = diameter / 2;
  float mouseDistance = dist(mouseX, mouseY, column, row);
}
```

Both radius and mouseDistance are local variables: they cannot be used outside the update() method. However, as we know, the attribute instance variables—column, row, and diameter—can be used throughout the definition of the Circle class.

We need to determine whether or not this calculated distance between the mouse pointer and the pixel location is less than the radius of the circle. If so, then we know the mouse pointer is over the circle rendered on the canvas for this object. Thus, our if statement begins with

```
if (mouseDistance < radius)
```

If the mouse pointer is over the circle on the canvas, then let's update the pixel location of the Circle object to the current pixel location of the mouse pointer:

```
if (mouseDistance < radius)
{
  column = mouseX;
  row = mouseY;
}
```

Thus, our Circle class definition is now

```
class Circle
{
  int column;
  int row;
  int diameter;
```