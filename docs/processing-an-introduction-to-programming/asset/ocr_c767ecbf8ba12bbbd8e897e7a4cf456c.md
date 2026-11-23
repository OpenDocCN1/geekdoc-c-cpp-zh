Processing also includes a similar void function named keyPressed(). As the name suggests, any time a key is pressed while the canvas window is selected as the active window, Processing will call the keyPressed() function a single time. At this point, the flow of execution jumps to the keyPressed() function, and the statements in its body are performed. The flow of execution then returns to the draw() function. Processing then resumes its repeated calling of the draw() function.
For example, if we change our program to use the keyPressed() function, then the blanking of the canvas using the background() function will instead take place when we press a key:

```
void setup()
{
  size(150, 200);
}

void draw()
{
  ellipse(mouseX, mouseY, 30, 30);
}

void keyPressed()
{
  background(200, 200, 200);
}
```

To learn more about other options related to the mouse and keyboard, see the Mouse and Keyboard entries in the Input section of Processing's Reference.
Save and close the Circles program.

# Summary

In this chapter, we learned about creating our own void functions, which do not return a value.

+   • To create our own void functions in Processing, we need to be in active mode.
+   • Active mode includes the special void function setup(), which is automatically called once by Processing as soon as we start running our program.
+   • A function is created by defining its header and its body.
+   • A void function that we create is called in the same manner in which we call Processing's built-in void functions.
+   • A function can be reused by calling the function multiple times.