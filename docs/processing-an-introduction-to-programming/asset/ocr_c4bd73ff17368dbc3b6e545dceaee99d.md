```
void setup()
{
  size(200, 200);
  balloon(75, 100, 30);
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

Notice that the order in which the arguments are listed is important, because these values are assigned to the parameter variables in the same order:

+   1) The first argument, 75, is assigned to the first parameter variable, column.
+   2) The second argument, 100, is assigned to the second parameter variable, row.
+   3) The third argument, 30, is assigned to the third parameter variable, diameter.

Let's once again trace the flow of execution that results when we run this program. Processing automatically calls the setup() function, once, and the statements in the setup() function are performed in order. After the call to the size() function in the first statement, the second statement calls the balloon() function. At this point, the flow of execution jumps to the balloon() function, and a copy of each value in the argument list is stored in the corresponding parameter variable:

```
void balloon(int column, int row, int diameter)
{
  int lineLength = 50;
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

The statements in the body of the balloon() function are now performed.

As a result, a balloon is drawn at pixel column 75 and pixel row 50 with a diameter of 30 pixels: