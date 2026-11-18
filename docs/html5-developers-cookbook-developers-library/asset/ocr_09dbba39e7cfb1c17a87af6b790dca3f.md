```
```
// Variable holders for the beta and gamma values
var tempBeta = 0;
var tempGamma = 0;
```
```

```
```
// The canvas location and center variables
var canvasX;
var canvasY;
var canvasXCenter;
var canvasYCenter;
```
```

```
```
// Initialize the canvas object references and orientation event handler
function init() {
    // Grab references to the canvas objects and their contexts
    cvsBackground = document.getElementById('background');
    ctyXBackground = ctsBackground.getContext('2d');
    cvsBubble = document.getElementById('bubble');
    ctsBubble = cvsBubble.getContext('2d');
    cvsCircle = document.getElementById('circle');
    ctyXCircle = cvsCircle.getContext('2d');
    cvsCircle = cvsCircle.getContext('2d');
```
```

```
```
// Set the canvas coordinates and center coordinates
canvasX = parseInt(cvsBackground.offsetLeft);
canvasY = parseInt(cvsBackground.offsetTop);
canvasXCenter = parseInt(cvsBackground.width/2);
canvasYCenter = parseInt(cvsBackground.height/2);
```
```

```
```
// Draw the bubble level background
ctxBackground.fillStyle='#C00';
ctxBackground.beginPath();
ctxBackground.arc(canvasXCenter,canvasYCenter,50,0,Math.PI*2,true);
ctxBackground.closePath();
ctxBackground.fill();
```
```

```
```
// Draw the bubble
ctxBubble.fillStyle='#0FF';
ctxBubble.beginPath();
ctxBubble.arc(canvasXCenter,canvasYCenter,10,0,Math.PI*2,true);
ctxBubble.closePath();
ctxBubble.fill();
```
```

```
```
// Draw the center circle to designate level
ctxCircle.strokeStyle='#FFF';
ctxCircle.lineWidth='5';
ctxCircle.beginPath();
ctxCircle.arc(canvasXCenter,canvasYCenter,20,0,Math.PI*2,true);
ctxCircle.closePath();
ctxCircle.stroke();
```
```