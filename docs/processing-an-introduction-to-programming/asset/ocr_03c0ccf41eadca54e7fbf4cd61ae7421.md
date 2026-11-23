Thus, to add a diameter parameter to the header of the balloon() function, we write

```
void balloon(int diameter)
```

We now have a parameter variable named diameter that will serve as a place to store a copy of the diameter argument value that will need to be passed to the balloon() function whenever we call this function.

A parameter variable is a local variable. Thus, the scope of a parameter variable is such that we may only use it within the function itself. This means that we can only use this parameter variable diameter inside the balloon() function. Notice that underlining has now appeared in our statement that declared and initialized the diameter variable:

```
int diameter = 20;
```

And an error message has appeared in the Message Area:

# Duplicate local variable diameter

As this error message indicates, now have two local variables named diameter declared inside the same function:

```
void balloon(int diameter)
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

We can delete the statement in the body of the balloon() function that declares and initializes a diameter variable:

```
int diameter = 20;
```

We no longer need this statement because, instead of assigning our diameter variable the same specific value each time, 20, we are now going to be supplying a value for the diameter variable as an argument each time the balloon() function is called. Thus, our program is now