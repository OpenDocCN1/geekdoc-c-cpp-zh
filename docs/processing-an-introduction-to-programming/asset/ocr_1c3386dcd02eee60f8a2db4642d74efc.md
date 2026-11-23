As a result, when we run this program, the edges around our shapes are much more visible:

![](bbox=[0.44, 0.115, 0.56, 0.185])

Next, let's place a call to the `stroke()` function at the beginning of our program that sets the stroke color to red:

```
stroke(255, 0, 0);
strokeWeight(5);
rect(10, 15, 40, 70);
ellipse(65, 50, 55, 70);
```

Thus, before we draw our shapes, we are now making changes to *two* stroke settings: the stroke **color** and the stroke **weight**. As a result, when we run our program, we see that each of our shapes is now drawn with a red stroke around it that has a thickness of 5 pixels:

![](bbox=[0.44, 0.415, 0.56, 0.495])

Remember, the changing of a drawing property stays in effect for any shapes that are drawn *afterward*. Thus, in the current program, any stroking—that is, the drawing of points, line segments, or shape edges—that takes place *after* this call to the `stroke()` function will also be red in color and 5 pixels in thickness. This is why *both* the rectangle and the ellipse have been drawn with the specified stroke weight and stroke color.

Processing also provides the `noStroke()` function to turn off the drawing of edges around shapes. This function does not have any parameters. Thus, the general form of a call to this function is

```
noStroke();
```

To illustrate, let's change the call to the `stroke()` function at the beginning of our program to a call to the `noStroke()` function:

```
noStroke();
strokeWeight(5);
rect(10, 15, 40, 70);
ellipse(65, 50, 55, 70);
```

As a result, when we run our program, neither the rectangle nor the ellipse has an edge drawn around it: