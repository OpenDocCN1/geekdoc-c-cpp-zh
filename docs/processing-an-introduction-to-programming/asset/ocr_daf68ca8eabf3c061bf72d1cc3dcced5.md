Currently, there is a mismatch between the argument list in our call of the balloon() function and the parameter list in the header of our balloon() function definition. Specifically, the argument list in the function call is empty, but the parameter list in the function definition contains the declaration of the diameter variable:

```
void setup()
{
  size(200, 200);

  balloon();

}
void balloon(int diameter)
{
  int lineLength = 50;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength );
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

We need to change our call to the balloon() function so that our argument list matches the parameter list. The balloon() function now expects a single int value to be passed to it as an argument each time the function is called. Thus, we will supply 40 as an argument in our call of the balloon() function:

```
void setup()
{
  size(200, 200);

  balloon(40);

}
```

Once we make this change, the underlining and the error message disappear because the argument list in our function call now matches the parameter variable list defined in the function header.