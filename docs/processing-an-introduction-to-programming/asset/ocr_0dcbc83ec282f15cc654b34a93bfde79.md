Notice that Processing does not give us an error message when we instruct it to draw points, lines, or shapes that extend beyond the edges of the canvas. This provides a considerable degree of convenience and flexibility as we experiment with drawing. We are even permitted to use negative numbers when we wish to specify pixel columns and/or pixel rows that are outside the visible canvas.

Note that there is not a function in Processing for drawing circle. However, we can easily draw a circle using the ellipse() function simply by specifying the ellipse's width and height to be the same number of pixels. For example, the following program draws a circle with a diameter of 50 pixels in the center of the canvas:

```
```processing
size(150, 200);
ellipse(75, 100, 50, 50);
```
```

![](bbox=[0.42, 0.305, 0.575, 0.455])

Select File > Save to save this program. We will continue working with it in the next section.

# Drawing Triangles: The triangle() Function

Let's learn about another basic shape function that Processing provides: the triangle() function.

The triangle() function allows us to draw a triangle simply by specifying three pixel locations on the canvas, each one corresponding to one of the three vertices (corner points) of that triangle.

For example, let's change the second line of our Drawing program to the following:

```
```processing
size(150, 200);
triangle(0, 0, 0, 60, 90, 75);
```
```

When we run our program, we see the following:

![](bbox=[0.42, 0.72, 0.575, 0.87])

Processing draws this particular triangle because the first and second arguments we supply to the triangle() function