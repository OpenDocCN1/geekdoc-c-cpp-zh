+   1) The flow of execution jumps to the balloon() function.
+   2) The balloon-drawing statements in the body of the balloon() function are performed.
+   3) The flow of execution returns to the point from which the balloon() function was called.

The first call to the balloon() function produces the first balloon:

```
void setup()
{
  size(200, 200);
  balloon(); <---
  balloon();
  balloon();
}
<---
void balloon()
{
  int lineLength = 50;
  int diameter = 20;
  int column = int(random(width));
  int row = int(random(height));
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

![](bbox=[0.383, 0.719, 0.615, 0.891])