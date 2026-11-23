Because Processing's built-in mouseX and mouseY variables are both of type int, they may be used as arguments in a call to our balloon() function. For example, we can write

```
balloon(mouseX, mouseY, 30);
```

Let's insert a draw() function into our program, and let's place this call to the balloon() function inside the body of the draw() function:

```
void setup()
{
  size(200, 200);
}

void draw()
{
  balloon(mouseX, mouseY, 30);
}
```

```
void balloon(int column, int row, int diameter)
{
  int lineLength = 50;

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

Now, when we run this program, each time the draw() function is performed, it calls the balloon() function. Thus, with each repetition of the draw() function, a balloon is drawn on the canvas at the current position of the mouse pointer:

![](bbox=[0.37, 0.66, 0.61, 0.82])

Next, let's insert a call to the background() function inside the draw() function: