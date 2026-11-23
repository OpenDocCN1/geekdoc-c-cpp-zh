```
void setup()
{
  size(200, 200);

  balloon();
  balloon();

  balloon(); <--
}
         |
         v
void balloon()
{
  int lineLength = 50;
  int diameter = 20;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

![](bbox=[0.38, 0.55, 0.61, 0.71])

As we can see, because the `setup()` function contains three calls to the `balloon()` function, three randomly located balloons are drawn on the canvas each time we run this program.

Another way to generate multiple balloons is by enclosing a single call to the `balloon()` function inside a `for` statement. We can then select the number of balloons that will be drawn (e.g., five) simply by setting the loop condition in the heading of the `for` statement: