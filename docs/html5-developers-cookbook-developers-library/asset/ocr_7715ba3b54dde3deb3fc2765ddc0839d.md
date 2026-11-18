# Listing 6.13 Using Image Cropping with Sprite Maps

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>6.13 Sprite Slice Animation</title>
<style>
#canvas {
    /* Place border on our canvas */
    border:1px solid #03F;
}
</style>
<script>
// canvas and context variables for drawing
var canvas;
var context;

// Image holder for our animation
var spriteRecycle = new Image();

// Sprite image frame variables
var sliceX = 0;
var sliceY = 0;
var sliceWidth = 100;
var sliceHeight = 100;

// animation variable
var intervalRef;

// initialize the canvas
function init() {
    // Set the button handlers
    var btnStart = document.getElementById('start');
    var btnStop = document.getElementById('stop');
    btnStart.addEventListener('click', startAnimation, false);
    btnStop.addEventListener('click', stopAnimation, false);

    // Retrieve reference to the canvas and context
    canvas = document.getElementById('canvas');
    context = canvas.getContext('2d');

    // Assign the source of our image
    spriteRecycle.arc = 'recycle_sprite.png';
}

// Animate image based on slice
function animateSprite() {
```