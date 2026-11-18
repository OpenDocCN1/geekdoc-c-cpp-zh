```
```javascript
// Draw the image based on the current sprite slice
context.drawImage(spriteRecycle, sliceX, sliceY, sliceWidth, sliceHeight, 0, 0,
-> 100, 100);
// Increment the slice of the sprite
sliceX+=100;
// Reset the slice to the first frame if needed
if (sliceX>=spriteRecycle.width) {
sliceX = 0;
}
}
```
```

```
```javascript
// Start the animation by setting an interval
function startAnimation() {
intervalRef = setInterval('animateSprite()',100);
}
```
```

```
```javascript
// Stop the animation by clearing the interval set
function stopAnimation() {
clearInterval(intervalRef);
// erase the canvas with clearRect
context.clearRect(0,0,100,100);
}
```
```

```
```javascript
// call the init function on page load
window.addEventListener('load',init,false);
```
```

```
```html
</script>
</head>
<body>
<h1>Sprite Map Animation with Canvas</h1>
<canvas id="canvas" width="100" height="100">
The canvas element is not supported in this browser.
</canvas>
<br>
<button id="start">Start</button>
<button id="stop">Stop</button>
</body>
</html>
```
```

After the startAnimation function is called when the user clicks the start button,
the function sets an interval for 100 milliseconds to launch the animateSprite
function. This is the heart of the animation timing. Each 100 milliseconds, the
animateSprite function will be called until the stopAnimation function is called
and clears the interval. Each time the animateSprite function is run, a slice of the
recycle image will be displayed. The recycle image is 300 pixels wide and contains