# PRACTICE 2.5

Modify the script using the axis function so that all points are easily seen.

The ability to pass a vector to a function and have the function evaluate every element of the vector can be very useful in creating plots. For example, the following script graphically displays the difference between the sin and cos functions:

```
```
% This script plots sin(x) and cos(x) in the same Figure Window
% for values of x ranging from 0 to 2*pi

clf
x = 0: 2*pi/40: 2*pi;
y = sin(x);
plot(x,y,'r-o')
hold on
y = cos(x);
plot(x,y,'b+')
legend('sin', 'cos')
xlabel('x')
ylabel('sin(x) or cos(x)')
title('sin and cos on one graph')
```
```

The script creates an x vector, iterating through all of the values from 0 to 2*pi in steps of 2*pi/40 giving enough points to get a good graph. It then finds the sine of each x value, and plots these points using red circles. The command hold on freezes this in the Figure Window so the next plot will be superimposed.

Next, it finds the cosine of each x value and plots these points using blue plus symbols (+). The legend function creates a legend; the first string is paired with the first plot, and the second string with the second plot. Running this script produces the plot seen in Figure 2.4.

# PRACTICE 2.6

Write a script that plots exp(x) and log(x) for values of x ranging from 0.5 to 2.5.

# 2.6 INTRODUCTION TO FILE INPUT/OUTPUT (LOAD AND SAVE)

In many cases, input to a script will come from a data file that has been created by another source. Also, it is useful to be able to store output in an external file that can be manipulated and/or printed later. In this section,