![](bbox=[0.33, 0.08, 0.63, 0.32])

# Figure 12.4 A pattern fill on a canvas

We can also create a CanvasGradient object to use as our fillStyle. To create a CanvasGradient, we call one of two methods: createLinearGradient() or createRadialGradient(); then we add one or more color stops to the gradient.

createLinearGradient's x0 and y0 represent the starting location of the gradient. x1 and y1 represent the ending location.

Let's try creating a gradient in the third canvas element. To create a gradient that begins at the top of the canvas and blends the color down to the bottom, we'd define our starting point at the origin (0,0), and our ending point 200 pixels down from there (0,200):

```
function drawGradient() {
var canvas = document.getElementById("demo3");
var context = canvas.getContext("2d");
context.strokeStyle = "red";
var gradient = context.createLinearGradient(0, 0, 0, 200);
}
```

Next, we specify our color stops. The color stop method is simply addColorStop().

The offset is a value between 0 and 1. An offset of 0 is at the start of the gradient, and an offset of 1 is at the end of the gradient. The color is a string value that, as with the fillStyle, can be a color name, a hexadecimal color value, an rgb() value, or an rgba() value.