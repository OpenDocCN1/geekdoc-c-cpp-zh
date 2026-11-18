So, if you use several of the effects available on the square you drew earlier with fillRect, you can get a rather fetching purple square with a purple shadow (see Listing 6.3). For any of the effects that employ color, such as strokeStyle, fillStyle, and shadowColor, you do not have to use an RGBA format for your colors but can use hex values or HSLa as well. It is important to note, though, that all the styles and effects must be done using the fillRect method, since the fillRect method is what then tells the canvas context to render the shape, and once rendered, the shape is complete. Since the shape is displayed on the canvas through individual pixels, there is no way to change the shape after drawing it. Instead, you would need to redraw the shape to modify it, as you will learn later in the chapter.

# Listing 6.3 Styling the Square

```
<canvas id="canvas" width="640" height="480"></canvas>
<script>
var canvas = document.getElementById('canvas').getContext('2d');
canvas.shadowOffsetX = 10;
canvas.shadowOffsetY = 10;
canvas.shadowBlur = 10;
canvas.shadowColor = 'rgba(200, 0, 200, .3)';
canvas.fillStyle = 'rgba(200, 0, 200, 1)';
canvas.fillRect(0, 100, 100, 100);
</script>
```

With the color code choices available, colors can include the opacity setting, which can be extremely handy for creating the looks of layered images. Listing 6.3 used a semi-transparent shadow RGBA value to get the most desirable shadow effect.

There are two other methods for drawing rectangles: clearRect(pos-x, pos-y, width, height) and strokeRect(pos-x, pos-y, width, height). The clearRect method will clear the pixels in the given rectangle area. This will remove any pixel changes in the area, setting the area back to the default transparent state. As you will learn later in this chapter, using the clearRect method will be extremely helpful in animation and can be used to clear the entire canvas by using the canvas dimensions for the width and height or to clear just a particular area. strokeRect, in combination with lineWidth, will draw a stroke at the coordinates and the width and height you set. Using a combination of these shapes and effects, as in Listing 6.4, will create an even more unique image.

# Listing 6.4 More Styling Options

```
var canvas = document.getElementById('canvas').getContext('2d');
canvas.shadowOffsetX = 10;
canvas.shadowOffsetY = 10;
canvas.shadowBlur = 10;
canvas.shadowColor = 'rgba(200, 0, 200, .3)';
```