transformation matrix is initialized with default values that cause all drawing operations to be applied directly as they are described. Applying transformations to the drawing context causes operations to be applied using a different transformation matrix and thus produces a different result.

The transformation matrix can be augmented by using any of the following methods:

+   > `rotate(angle)`—Rotates the image around the origin by *angle* radians.

+   > `scale(scaleX, scaleY)`—Scales the image by a multiple of *scaleX* in the x dimension and by *scaleY* in the y dimension. The default value for both *scaleX* and *scaleY* is 1.0.

+   > `translate(x, y)`—Moves the origin to the point (x, y). After performing this operation, the coordinates (0,0) are located at the point previously described as (x, y).

+   > `transform(m1_1, m1_2, m2_1, m2_2, dx, dy)`—Changes the transformation matrix directly by multiplying by the matrix described as this:

```
m1_1 m1_2 dx
m2_1 m2_2 dy
0    0    1
```

+   > `setTransform(m1_1, m1_2, m2_1, m2_2, dx, dy)`—Resets the transformation matrix to its default state and then calls `transform()`.

Transformations can be as simple or as complex as necessary. For example, it may be easier to draw the hands on the clock in the previous example by translating the origin to the center of the clock and then drawing the hands from there. Consider the following:

![](bbox=[0.05, 0.53, 0.09, 0.59])

```
var drawing = document.getElementById("drawing");

//make sure <canvas> is completely supported
if (drawing.getContext(){

var context = drawing.getContext("2d");

//start the path
context.beginPath();

//draw outer circle
context.arc(100, 100, 99, 0, 2 * Math.PI, false);

//draw inner circle
context.arc(100, 100, 94, 0, 2 * Math.PI, false);

//translate to center
context.translate(100, 100);

//draw minute hand
context.moveTo(0, 0);
context.lineTo(0, -85);

//draw hour hand
```