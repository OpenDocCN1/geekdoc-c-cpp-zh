![](bbox=[0.09, 0.11, 0.45, 0.41])

A cell array of labels can also be passed to the pie function; these labels will appear instead of the percentages (shown in Figure 11.7).

```
>> pie([11 14 8 3 1], {'A','B','C','D', 'E', 'F'})
```

# PRACTICE 11.2

A chemistry professor teaches three classes. These are the course numbers and enrollments:

| CH 101 | 111 |
| CH 105 | 52 |
| CH 555 | 12 |

Use subplot to show this information using pie charts: the pie chart on the left should show the percentage of students in each course, and on the right the course numbers. Put appropriate titles on them.

FIGURE 11.6 Pie chart showing percentages

# 11.2 ANIMATION

![](bbox=[0.11, 0.49, 0.45, 0.76])

In this section we will examine a couple of ways to animate a plot. These are visuals, so the results can't really be shown here; it is necessary to type these into MATLAB to see the results.

We'll start by animating a plot of sin(x) with the vectors:

```
>> x = -2*pi : 1/100 : 2*pi;
>> y = sin(x);
```

This results in enough points that we'll be able to see the result using the built-in comet function, which shows the plot by first showing the point (x(1), y(1)), and then moving on to the point (x(2), y(2)), and so on, leaving a trail (like a comet!) of all of the previous points.

FIGURE 11.7 Pie chart with labels from a cell array

```
>> comet(x,y)
```

The end result looks similar to the result of plot(x,y).

Another way of animating is to use the built-in function movie, which displays recorded movie frames. The frames are captured in a loop using the built-in function getframe, and are stored in a matrix. For example, the following script