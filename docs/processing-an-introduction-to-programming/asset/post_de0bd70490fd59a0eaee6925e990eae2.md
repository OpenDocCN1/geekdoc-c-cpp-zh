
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

```
void setup()
{
  size(200, 200);
  balloon(40);
}

void balloon(int diameter)
{
  int lineLength = 50;
  int column = int( random(width) );
  int row = int( random(height) );
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

Let's trace the flow of execution that results when we run this program. Processing automatically calls the setup() function, and the statements that it contains are performed in sequential order. The first statement in the setup() function is a call to the size() function, which generates a 200-pixel by 200-pixel canvas:

![](img/d1536b76dc9068b304a24b0563beff53_415_0.png)

The next statement in the setup() function is a call to the balloon() function. At this point, the flow of execution jumps to the balloon() function, and a copy of the value that we supplied as an argument—in this case, 40—is also passed along and stored in the diameter parameter variable. We can visualize this as

```
void setup()
{
   size(200, 200);
   balloon(40);
}
void balloon(int diameter)
{
   int lineLength = 50;
   int column = int( random(width) );
   int row = int( random(height) );
   line(column, row, column, row + lineLength);
   fill(255, 0, 0);
   ellipse(column, row, diameter, diameter);
}
```

The statements in the balloon() function are now performed in sequential order. The last statement in the balloon() function is a call to the ellipse() function that makes use of the value stored in the diameter parameter variable to draw the circle portion of the balloon. We can visualize this as

```
void balloon(int diameter)
{
   int lineLength = 50;
   int column = int( random(width) );
   int row = int( random(height) );
   line(column, row, column, row + lineLength);
   fill(255, 0, 0);
   ellipse(column, row, diameter, diameter);
}
```

Thus, the circle that is drawn in a randomly chosen location by the balloon() function has a diameter equal to the argument that we supplied in the function call, 40 pixels:

![](img/d1536b76dc9068b304a24b0563beff53_417_0.png)

Now that all the statements in the body of the balloon() function have been performed, the flow of execution returns to the point from which this function was called. We can visualize this return as

```
void setup()
{
  size(200, 200);

  balloon(40); <--
}
```

```
void balloon(int diameter)
{
  int lineLength = 50;

  int column = int( random(width) );
  int row = int( random(height) );

  line( column, row, column, row + lineLength );
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

Flow of execution returns to the point from which the function was called.

Because the statements in the body of the setup() function have all been performed, the execution of this program is now complete.

By adding a parameter, we made our balloon() function more versatile in that we are now able to specify the diameter of the balloon that is drawn. Save the BalloonDraw program. We will continue with it in the next section.

## Adding Multiple Parameters to a Function

Suppose that we would also like the balloon() function to draw the balloon at a specified pixel location rather than at a randomly chosen one. For this, we need to add two more parameter variables to our function header to specify the pixel column and pixel row where we would like the center of the balloon's circle to be. When there are multiple parameter variables, they are listed, separated by commas, in the function header. In this list, we must specify the type of each parameter variable, even if some of these parameter variables are of the same type. Thus, in the balloon() function's header, we insert the following:

```
void balloon(int column, int row, int diameter)
```

However, once we make these changes, underlining appears in the following statements in our balloon() function:

```
int column = int( random(width) );
int row = int( random(height) );
```

If we click on these underlined portions of our code, we see that the corresponding error messages are, respectively,

# Duplicate local variable column

and

# Duplicate local variable row

Once again, we have the problem of two local variables being declared with the same name in the same function.

```
void balloon(int column, int row, int diameter)
{
  int lineLength = 50;

  int column = int( random(width) );
  int row = int( random(height) );

  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

When we call the balloon() function, we will now supply a specific pixel location to this function using the new column and row parameter variables that we have defined in the balloon() function header:

```
void balloon(int column, int row, int diameter)
```

We should no longer declare these two local variables and assign them random values. We need to delete these two statements in the body of the balloon() function:

```
int column = int( random(width) );
int row = int( random(height) );
```

Thus, our program is now

```
void setup()
{
  size(200, 200);
  balloon(40);
}

void balloon(int column, int row, int diameter)
{
  int lineLength = 50;
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

However, underlining has once again appeared in the call to the balloon() function in the setup() function:

```
void setup()
{
  size(200, 200);
  balloon(40);
}
```

The error message corresponding to this underlining reads

> The function balloon() expects parameters like "balloon(int, int, int)"

As we have learned, the list of arguments that we supply in a function call must always match the list of parameters in the function definition in three ways:

- 1) The number of arguments
- 2) The order of the arguments
- 3) The type of each argument

We currently have a *mismatch* between the *argument list* in our function call and the *parameter list* in the function header:

```
void setup()
{
  size(200, 200);
  balloon(40);
}
```

![](img/d1536b76dc9068b304a24b0563beff53_420_0.png)

```
void balloon(int column, int row, int diameter)
{
  int lineLength = 50;
  line(column, row, column, row + lineLength);
  fill(255, 0, 0);
  ellipse(column, row, diameter, diameter);
}
```

We can resolve this mismatch simply by specifying *three int* values for the *argument list* in our function call. For example, to draw a circle with its center at pixel column 75 and pixel row 100 with a diameter of 30 pixels, we can write

```
void setup()
{
  size(200, 200);
  balloon(75, 100, 30);
}
```

Notice that, like the parameter variables in the parameter list, the arguments in the argument list are also separated by *commas*. When we make these changes, the underlining in our call to *balloon()* function disappears. This is because we no longer have a mismatch between the argument list in our function call and the parameter list in the function header:
