degrees each time you move the image. As shown earlier, the rotate effect is used to rotate the context of the drawing. In this example, you will save the default canvas context and then rotate the context, draw the image, and finally restore the context. In this manner and with the combination of these methods, the code in Listing 6.14 will create the illusion that the gear image is rolling across the screen.

+   1. Create the page in Listing 6.14 with the style and body tags for the canvas.
+   2. Add the global variable definitions, init function, and window.addEventListener event handler.
+   3. Add the moveGear function, which rotates, moves, and draws the gear image.

# Listing 6.14 Moving and Rotating an Image

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>Listing 6.14 Moving Gear</title>
<style>
#canvas {
  /* apply a simple border to the canvas */
  border:1px solid #03F;
}
</style>
<script>
// canvas and context reference variables for drawing
var canvas;
var context;

// the gear image reference
var gear = new Image();

// the current x position of the image
var xpos;

// The animation variables
var stepCounter; // counter for the current step
var stepDegrees; // how much to rotate each step
var stepDistance; // how far to move image each step
var stepSpeed; // how fast to rotate and move the image
var stepsPullRevolution; // how many steps in a full rotation

// initialize the board width and height
function init() {
  canvas = document.getElementById("canvas");
  context = canvas.getContext("2d");
```