The fillRect() method is used to draw a rectangle that is filled with a specific color onto the canvas. The fill color is specified using the fillStyle property, for example:

```
```javascript
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext(){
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
```

This code first sets the fillStyle to red and draws a rectangle located at (10,10) that's 50 pixels tall and wide. Next, it sets the fillStyle to a semitransparent blue color using rgba() format and draws another rectangle that overlaps the first. The result is that you can see the red rectangle through the blue rectangle (see Figure 15-1).

The strokeRect() method draws a rectangle outline using the color specified with the strokeStyle property. Here is an example:

```
```javascript
var drawing = document.getElementById("drawing");
//make sure <canvas> is completely supported
if (drawing.getContext(){
  var context = drawing.getContext("2d");
  /*
   * Based on Mozilla's documentation:
   * http://developer.mozilla.org/en/docs/Canvas_tutorial:Basic_usage
   */
  //draw a red outlined rectangle
  context.strokeStyle = "#ff0000";
  context.strokeRect(10, 10, 50, 50);
  //draw a blue outlined rectangle that's semi-transparent
```
```

2DFillRectExample01.htm

![](bbox=[0.73, 0.5, 0.9, 0.62])

FIGURE 15-1