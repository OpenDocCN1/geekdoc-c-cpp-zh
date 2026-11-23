**mouseX** Stores the current canvas pixel column location of the tip of the mouse pointer

**mouseY** Stores the current canvas pixel row location of the tip of the mouse pointer

Notice that the last letters in these variable names are capitalized: mouseX and mouseY. Let's try using the mouseX and mouseY variables. For example, we can change the call to the ellipse() function in our program so that it instead uses these two variables to specify the location of the circle that is drawn each time the draw() function is called:

Let's try using the mouseX and mouseY variables. For example, we can change the call to the ellipse() function in our program so that it instead uses these two variables to specify the location of the circle that is drawn each time the draw() function is called:

```
void setup()
{
size(150, 200);
}
```

```
void draw()
{
ellipse(mouseX, mouseY, 30, 30);
}
```

When we run our program, circles are now drawn wherever we move the mouse pointer over the canvas:

![](bbox=[0.41, 0.56, 0.58, 0.65])

Save the Circles program. We will return to it later in this chapter.

# Animating the Balloon with the draw() Function

Let's try using the draw() function and the mouseX and mouseY variables in our balloon-drawing program. Return to the BalloonDraw program. Select File > Save As and resave this program as BalloonMove.

![](bbox=[0.41, 0.81, 0.58, 0.89])