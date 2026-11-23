```
void setup()
{
  size(150, 200);
}

void draw()
{
  ellipse(mouseX, mouseY, 30, 30);
}

void mousePressed()
{
  background(200, 200, 200);
}
```

Now, when we run this program, circles are drawn wherever we move the mouse pointer over the canvas, as before:

![](bbox=[0.4, 0.4, 0.58, 0.56])

However, now, whenever we press the mouse button, the mousePressed() function is called. At this point, the flow of execution jumps to the mousePressed() function, and its call to the background() function is performed. Thus, all the pixels on the canvas are reset to the color specified in the call to the background() function. Afterward, the performance of the mousePressed() function is complete, so the flow of execution returns to the draw() function. Processing then resumes its repeated calling of the draw() function, so the repeated drawing of a circle at the current position of the mouse pointer starts all over again:

![](bbox=[0.4, 0.74, 0.58, 0.91])