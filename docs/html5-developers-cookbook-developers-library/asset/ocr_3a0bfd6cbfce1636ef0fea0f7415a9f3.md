```
} else {
    yPos += 12;
}
// Add the text to the canvas
context.fillText('(' + *lineSpacing+', '+*yLineSpacing+')', xPos,yPos);
}
}
```

```
// on page load initialize the bar chart
window.addEventListener('load',showGrid,false);
```

```
<script>
</head>
<body>
<h1>Canvas Grid System</h1>
<canvas id="canvas" width="600" height="400">
The Canvas HTML element is not supported by your browser.
Please run this page in a different browser.
</canvas>
</body>
</html>
```

We will not go into too much detail here about the actual line, point, or text drawing because these shape-drawing methods and effects will be described later in the chapter. The key here is to understand the process that occurs when you want to draw on a canvas. In this recipe, you have created a canvas element in the HTML, which is 600 pixels wide by 400 pixels high. In addition, the canvas element has been styled to have a border and background color set. When the code is run in your browser, you will see this border and the background color. Since the canvas is transparent by default and the code draws lines, points, and text only on the canvas, the background style color will show through.

When the page loads, the showGrid function will be triggered. The first thing you need to do in the recipe is to get a reference to the canvas element and then get the canvas's context to be used to draw on. Once you have the context, you can set some basic settings such as the line width with context.lineWidth and the color to be used with context.strokeStyle. Then you set the spacing for your grid lines to 100, set the initial starting coordinate of 0,0, and determine the number of horizontal and vertical lines that will need to be drawn. Using this information, the code then draws all the horizontal lines by moving the position down the canvas every 100 pixels and drawing a line across the canvas. After completing the horizontal lines, the code draws the vertical lines from left to right, drawing each line from the top of the canvas to the bottom of the canvas. Remember that for the y orientation, the top is 0 and increases as you go down.