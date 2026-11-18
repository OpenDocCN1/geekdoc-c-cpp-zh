use an image to fill the background of a shape. First, the image is passed that you want displayed; then a pattern variable is created with the image. Then a shape is drawn, using coordinates and a size. The fill style of the shape is then assigned to the pattern that was created, as shown here:

```
var canvasImage = new Image();
function createImagePattern(){
    var pattern = canvas.createPattern(canvasImage, 'repeat');
    canvas.rect(0, 0, 640, 480);
    canvas.fillStyle = pattern;
    canvas.fillRect(0, 0, pattern);
    canvas.fill();
};
canvasImage.addEventListener('load',createImagePattern,false);
canvasImage.src = 'images/html5-logo.png';
```

The repeat Parameter can have the following values:

+   - repeat: Repeats the pattern horizontally and vertically
+   - repeat-x: Repeats the pattern horizontally
+   - repeat-y: Repeats the pattern vertically
+   - no-repeat: Does not repeat the pattern

# INTERMEDIATE RECIPE:
Animating a Sprite Map

Since the drawImage method can be used to crop a source image and draw the resulting subimage onto the canvas, you can use the same effect to animate sprite maps by cycling through the frames of the sprite image. On a set interval, the drawImage method is called to render a new frame of the source image each time, thus creating an animation. In this recipe, you will use a simple sprite map of three frames to animate a recycle icon. Each time the drawImage is called, the frame moves to the next frame. After reaching the last frame, the frame is moved back to the first frame of the source image. To create this example, use the following steps and Listing 6.13:

+   1. Create the page in Listing 6.13 with the style and body tags for the canvas and including the buttons to start and stop the animation.
+   2. Add the global variable definitions, init function, and window.addEventHandler event handler.
+   3. Add the animateSprite function, which draws the cropped image.
+   4. Add the startAnimation and stopAnimation functions, which are tied to the start and stop animation buttons.