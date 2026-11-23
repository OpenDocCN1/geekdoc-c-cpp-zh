
As with other elements, the width and height attributes are also available as properties on the DOM element object and may be changed at any time. The entire element may be styled using CSS as well, and the element is invisible until it is styled or drawn upon.

To begin drawing on a canvas, you need to retrieve a drawing context. A reference to a drawing context is retrieved using the getContext() method and passing in the name of the context. For example, passing “2d” retrieves a 2D context object:

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext) {
    var context = drawing.getContext("2d");
    //more code here
}
```

When using the <canvas> element, it’s important to test for the presence of the getContext() method. Some browsers create default HTML element objects for elements that aren’t officially part of HTML. In that case, the getContext() method would not be available even though drawing would contain a valid element reference.

Images created on a <canvas> element can be exported using the toDataURL() method. This method accepts a single argument, the MIME type format of the image to produce, and is applicable regardless of the context used to create the image. For example, to return a PNG-formatted image from a canvas, use the following:

![](img/aa3758c8bb399783ef1ddf650540c2c3_593_0.png)

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext) {
    //get data URI of the image
    var imgURI = drawing.toDataURL("image/png");
    //display the image
    var image = document.createElement("img");
    image.src = imgURI;
    document.body.appendChild(image);
}
```

By default, browsers encode the image as PNG unless otherwise specified. Firefox and Opera also support JPEG encoding via “image/jpeg”. Because this method was added later in the process, it was adopted in later versions of supporting browsers, including Internet Explorer 9, Firefox 3.5, and Opera 10.

> The toDataURL() method throws an error if an image from a different domain is drawn onto a canvas. More details are available later in this chapter.

## THE 2D CONTEXT

The 2D drawing context provides methods for drawing simple 2D shapes such as rectangles, arcs, and paths. The coordinates in a 2D context begin at the upper-left of the <canvas> element, which is considered point (0,0). All coordinate values are calculated in relation to that point, with x increasing to the right and y increasing toward the bottom. By default, the width and height indicate how many pixels are available in each direction.

## Fills and Strokes

There are two basic drawing operations on the 2D context: fill and stroke. Fill automatically fills in the shape with a specific style (color, gradient, or image) while stroke colors only the edges. Most of the 2D context operations have both fill and stroke variants, and how they are displayed is based on a couple of properties: fillStyle and strokeStyle.

Both properties can be set to a string, a gradient object, or a pattern object, and both default to a value of "#000000". A string value indicates a color defined using one of the various CSS color formats: name, hex code, rgb, rgba, hsl, or hsla. For example:

```
var drawing = document.getElementById("drawing");

//make sure <canvas> is completely supported
if (drawing.getContext){
    var context = drawing.getContext("2d");
    context.strokeStyle = "red";
    context.fillStyle = "#0000ff";
}
```

This code sets the strokeStyle to "red" (a named CSS color) and fillStyle to "#0000ff" (also known as blue). All drawing operations involving stroke and fill will use these styles until the properties are changed again. These properties can also be set to a gradient or a pattern, both of which are discussed later in this chapter.

## Drawing Rectangles

The only shape that can be drawn directly on the 2D drawing context is the rectangle. There are three methods for working with rectangles: fillRect(), strokeRect(), and clearRect(). Each of these methods accepts four arguments: the x-coordinate of the rectangle, the y-coordinate of the rectangle, the width of the rectangle, and the height of the rectangle. Each of these arguments is considered to be in pixels.

The fillRect() method is used to draw a rectangle that is filled with a specific color onto the canvas. The fill color is specified using the fillStyle property, for example:

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext()) {
  var context = drawing.getContext("2d");
  /*
   * Based on Mozilla's documentation:
   * http://developer.mozilla.org/en/docs/Canvas_tutorial:Basic_usage
   */
  //draw a red rectangle
  context.fillStyle = "#ff0000";
  context.fillRect(10, 10, 50, 50);
  //draw a blue rectangle that's semi-transparent
  context.fillStyle = "rgba(0,0,255,0.5)";
  context.fillRect(30, 30, 50, 50);
}
```

This code first sets the fillStyle to red and draws a rectangle located at (10,10) that's 50 pixels tall and wide. Next, it sets the fillStyle to a semitransparent blue color using rgba() format and draws another rectangle that overlaps the first. The result is that you can see the red rectangle through the blue rectangle (see Figure 15-1).

The strokeRect() method draws a rectangle outline using the color specified with the strokeStyle property. Here is an example:

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext()) {
  var context = drawing.getContext("2d");
  /*
   * Based on Mozilla's documentation:
   * http://developer.mozilla.org/en/docs/Canvas_tutorial:Basic_usage
   */
  //draw a red outlined rectangle
  context.strokeStyle = "#ff0000";
  context.strokeRect(10, 10, 50, 50);
  //draw a blue outlined rectangle that's semi-transparent
  context.strokeStyle = "rgba(0,0,255,0.5)";
  context.strokeRect(30, 30, 50, 50);
}
```

This code also draws two rectangles that overlap; however, they are just outlines rather than filled rectangles (see Figure 15-2).

![](img/aa3758c8bb399783ef1ddf650540c2c3_596_0.png)

FIGURE 15-2

> The size of the stroke is controlled by the lineWidth property, which can be set to any whole number. Likewise, a lineCap property describes the shape that should be used at the end of lines ("butt", "round", or "square") and lineJoin indicates how lines should be joined ("round", "bevel", or "miter").

You can erase an area of the canvas by using the clearRect() method. This method is used to make an area of the drawing context transparent. By drawing shapes and then clearing specific areas, you are able to create interesting effects, such as cutting out a section from another shape. Here is an example:

![](img/aa3758c8bb399783ef1ddf650540c2c3_596_1.png)

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext) {
    var context = drawing.getContext("2d");

    /*
     * Based on Mozilla's documentation:
     * http://developer.mozilla.org/en/docs/Canvas_tutorial:Basic_usage
     */

    //draw a red rectangle
    context.fillStyle = "#FF0000";
    context.fillRect(10, 10, 50, 50);

    //draw a blue rectangle that's semi-transparent
    context.fillStyle = "rgba(0,0,255,0.5)";
    context.fillRect(30, 30, 50, 50);

    //clear a rectangle that overlaps both of the previous rectangles
    context.clearRect(40, 40, 10, 10);
}
```

Here, two filled rectangles overlap one another and then a small rectangle is cleared inside of that overlapping area. Figure 15-3 shows the result.

![](img/aa3758c8bb399783ef1ddf650540c2c3_597_0.png)

FIGURE 15-3

## Drawing Paths

The 2D drawing context supports a number of methods for drawing paths on a canvas. Paths allow you to create complex shapes and lines. To start creating a path, you must first call beginPath() to indicate that a new path has begun. After that, the following methods can be called to create the path:

- arc(x, y, radius, startAngle, endAngle, counterclockwise)—Draws an arc centered at point (x,y) with a given radius and between startAngle and endAngle (expressed in radians). The last argument is a Boolean indicating if the startAngle and endAngle should be calculated counterclockwise instead of clockwise.
- arcTo(x1, y1, x2, y2, radius)—Draws an arc from the last point to (x2,y2), passing through (x1,y1) with the given radius.
- bezierCurveTo(c1x, c1y, c2x, c2y, x, y)—Draws a curve from the last point to the point (x,y) using the control points (c1x,c1y) and (c2x,c2y).
- lineTo(x, y)—Draws a line from the last point to the point (x,y).
- moveTo(x, y)—Moves the drawing cursor to the point (x,y) without drawing a line.
- quadraticCurveTo(cx, cy, x, y)—Draws a quadratic curve from the last point to the point (x,y) using a control point of (cx,cy).
- rect(x, y, width, height)—Draws a rectangle at point (x,y) with the given width and height. This is different from strokeRect() and fillRect() in that it creates a path rather than a separate shape.

Once the path has been created, you have several options. To draw a line back to the origin of the path, you can call closePath(). If the path is already completed and you want to fill it with fillStyle, call the fill() method. Another option is to stroke the path by calling the stroke() method, which uses strokeStyle. The last option is to call clip(), which creates a new clipping region based on the path.

As an example, consider the following code for drawing the face of a clock without the numbers:

![](img/aa3758c8bb399783ef1ddf650540c2c3_597_1.png)

```
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext()) {
    var context = drawing.getContext("2d");
    //start the path
    context.beginPath();
    //draw outer circle
```
