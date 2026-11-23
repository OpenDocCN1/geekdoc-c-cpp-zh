Running this code results in the drawing displayed in Figure 15-12.

Radial gradients are a little bit more difficult to work with because of the complexities of their creation, but generally you'll end up using the same center for both starting circle and ending circle and just altering the radii of the circles for more basic effects.

![](bbox=[0.8, 0.1, 0.95, 0.2])

FIGURE 15-12

# Patterns

Patterns are simply repeating images that may be used to fill or stroke a shape. To create a new pattern, call the createPattern() method and pass in two arguments: an HTML <img> element and a string indicating how the image should be repeated. The second argument is the same as the values for the CSS background-repeat property: "repeat", "repeat-x", "repeat-y", and "no-repeat". For example:

```
var image = document.images[0],
    pattern = context.createPattern(image, "repeat");

//draw a rectangle
context.fillStyle = pattern;
context.fillRect(10, 10, 150, 150);
```

![](bbox=[0.1, 0.36, 0.15, 0.42])

2DFillRectPatternExample01.htm

Keep in mind that, like gradients, a pattern actually starts at point (0,0) on the canvas. Setting the fill style to a pattern means revealing the pattern in the specified location rather than starting to draw at that position. This code results in a page that looks like Figure 15-13.

The first argument to createPattern() can also be a <video> element or another <canvas> element.

![](bbox=[0.65, 0.5, 0.95, 0.65])

FIGURE 15-13

# Working with Image Data

One of the more powerful aspects of the 2D context is the ability to retrieve raw image data using the getImageData() method. This method accepts four arguments: the left and top position of the first pixel whose data should be retrieved, and the pixel width and the pixel height to retrieve. For instance, to get image data for a 50 by 50 area starting at (10,5), use the following:

```
var image = context.getImageData(10, 5, 50, 50);
```

The returned object is an instance of ImageData. Each ImageData object contains just three properties: width, height, and data. The data property is an array that contains the raw pixel information for the image. Each pixel is actually represented as four items in the data array, one each for red, green, blue, and alpha. So the data for the first pixel is contained in items 0 through 3, such as:

```
var data = imageData.data,
    red = data[0],
```