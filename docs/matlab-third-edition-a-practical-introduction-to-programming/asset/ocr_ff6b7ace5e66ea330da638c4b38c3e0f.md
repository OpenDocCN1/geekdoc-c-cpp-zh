Running this script will produce two separate Figure Windows. If there are no other active Figure Windows, the first, which is the bar chart, will be in the one titled “Figure 1” in MATLAB. The second will be in “Figure 2”. See Figure 3.4 for both plots.

Note that the first and last points are on the axes, which makes them difficult to see. That is why the `axis` function is used frequently, as it creates space around the points so that they are all visible.

# PRACTICE 3.5

Modify the `plot2figs` script using the `axis` function so that all points are easily seen.

The ability to pass a vector to a function and have the function evaluate every element of the vector can be very useful in creating plots. For example, the following script displays graphically the difference between the sin and cos functions:

```
sinconcs.m
% This script plots sin(x) and cos(x) in the same Figure Window
% for values of x ranging from 0 to 2*pi
clf
x = 0: 2*pi/40: 2*pi;
y = sin(x);
plot(x,y,'ro')
hold on
y = cos(x);
plot(x,y,'b+')
legend('sin','cos')
xlabel('x')
ylabel('sin(x) or cos(x)')
title('sin and cos on one graph')
```

The script creates an x vector, iterating through all of the values from 0 to 2*pi in steps of 2*pi/40 gives enough points to get a good graph. It then finds the sine of each value, and plots these points using red circles. The command hold on freezes this in the Figure Window so the next plot will be superimposed. Next, it finds the cosine of each x value and plots these points using blue plus symbols (+). The legend function creates a legend; the first string is paired with the first plot and the second string with the second plot. Running this script produces the plot seen in Figure 3.5.

Note that instead of using hold on, both functions could have been plotted using one call to the plot function:

```
plot(x,sin(x),'ro',x,cos(x),'b+')
```