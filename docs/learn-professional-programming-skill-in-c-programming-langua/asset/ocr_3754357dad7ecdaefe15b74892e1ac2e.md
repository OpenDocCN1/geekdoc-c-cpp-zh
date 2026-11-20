# ## The line Functions

The line function is used to draw a line between the two specified points. This function takes four arguments. The first two arguments specify the initial horizontal and vertical positions of the line respectively while the last two arguments specify the final horizontal and vertical positions of the line respectively. Following is the general declaration of the line function:

```
```c
void far line(int x1, int y1, int x2, int y2);
```
```

# ## The lineto Function

The lineto function is used to draw a line from current position to a specified position. This function takes two arguments. The first argument specifies the final horizontal position and the second argument specifies the final vertical position of the line. Following is the general declaration of the lineto function.

```
```c
void far lineto(int x, int y);
```
```

The first argument x specifies the final horizontal position and the second argument y specifies the final vertical position of the line.

# ## The circle Function

This function is used to draw a circle on a specified position of the screen. Following is its general declaration:

```
```c
void far circle(int x, int y, int radius);
```
```

This function takes three arguments. The first argument x specifies the horizontal position of the circle, the second argument y specifies the vertical position of the circle, and the third argument radius specifies the radius of the circle. The distance between the center and the circumference of a circle is called radius. When the radius of a circle increases then its length also increases and vice versa.