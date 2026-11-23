The graphical output shows only the shape of the graph and does not indicate any units along the x- and y-axes. In this diagram, the values of x vary from -2π to 2π, and the values of y extend from -1 to 1. The plot function called by the client would need to include these ranges as parameters, which means that the call that produces this output would look something like this, assuming the appropriate definition of the constant PI:

```
plot(sin, -2 * PI, 2 * PI, -1, 1);
```

The interesting parameter here is the first argument, which is the name of the function you want to plot. In this example, the function is the trigonometric function sin from the <cmath> library.

If plot is designed in a general way, however, it should be possible to plot a different function by changing the first argument. For example, the call

```
plot(sqrt, 0, 4, 0, 2);
```

should plot the sqrt function on a graph that extends from 0 to 4 along the x-axis and from 0 to 2 along the y-axis, as follows:

![](bbox=[0.37, 0.45, 0.79, 0.64])

At the same time, the first argument to plot can't be any function at all. It wouldn't make sense, for example, to use a string function, because graphical plots on an x-y grid make sense only for functions that apply to numbers. What's more, it also wouldn't make sense to call plot with a numeric function that takes several arguments. The function that appears as the first argument must be a function that takes a real number (presumably a double) and returns one as well. Thus, you can say that the first argument to plot must be an instance chosen from the general class of functions that map one double into another double.