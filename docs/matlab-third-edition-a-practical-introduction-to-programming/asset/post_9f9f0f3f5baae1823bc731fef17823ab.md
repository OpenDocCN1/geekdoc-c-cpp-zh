
If the transpose of the matrix is printed, however, using the three %d conversion characters, the matrix is printed as it appears when created.

```
>> fprintf('%d %d %d\n', mat') % Note the transpose
5 9 8
4 1 10
```

For vectors and matrices, even though formatting cannot be specified, the disp function may be easier to use in general than fprintf because it displays the result in a straightforward manner. For example,

```
>> mat = [15 11 14; 7 10 13]
mat =
 15   11   14
  7   10   13
```

```
>> disp(mat)
 15   11   14
  7   10   13
```

```
>> vec = 2:5
vec =
 2   3   4   5
```

```
>> disp(vec)
 2   3   4   5
```

Note that when loops are covered in Chapter 5, formatting the output of matrices will be easier. For now, however, disp works well.

## 3.4 SCRIPTS WITH INPUT AND OUTPUT

Putting all of this together now, we can implement the algorithm from the beginning of this chapter. The following script calculates and prints the area of a circle. It first prompts the user for a radius, reads in the radius, and then calculates and prints the area of the circle based on this radius.

```
circle10.m
% This script calculates the area of a circle
% It prompts the user for the radius
%
% Prompt the user for the radius and calculate
% the area based on that radius
fprintf('Note: the units will be inches.\n')
radius = input('Please enter the radius: ');
area = pi * radius^2;
%
% Print all variables in a sentence format
fprintf('For a circle with a radius of %.2f inches.\n', radius)
fprintf('the area is %.2f inches squared\n',area)
```

Executing the script produces the following output:

```
>> circle10
>> the units will be inches.
Please enter the radius: 3.9
For a circle with a radius of 3.90 inches,
the area is 47.78 inches squared
```

Note that the output from the first two assignment statements (including the input) is suppressed by putting semicolons at the end. That is usually done in scripts, so that the exact format of what is displayed by the program is controlled by the fprintf functions.

## PRACTICE 3.3

Write a script to prompt the user separately for a character and a number, and print the character in a field width of 3 and the number left-justified in a field width of 8 with 3 decimal places. Test this by entering numbers with varying widths.

## 3.5 SCRIPTS TO PRODUCE AND CUSTOMIZE SIMPLE PLOTS

MATLAB has many graphing capabilities. Customizing plots is often desired, and this is easiest to accomplish by creating a script rather than typing one command at a time in the Command Window. For that reason, simple plots and how to customize them will be introduced in this chapter on MATLAB programming.

The help topics that contain graph functions include graph2d and graph3d. Typing help graph2d would display some of the two-dimensional graph functions, as well as functions to manipulate the axes and to put labels and titles on the graphs. The Search Documentation under MATLAB Graphics also has a section “2-D and 3-D Plots”.

### 3.5.1 The Plot Function

For now, we'll start with a very simple graph of one point using the plot function.

The following script, plotonepoint, plots one point. To do this, first values are given for the x and y coordinates of the point in separate variables. The point is plotted using a red star (*). The plot is then customized by specifying the minimum and maximum values on first the x and then y axes. Labels are then put on the x-axis, the y-axis, and the graph itself using the functions xlabel, ylabel, and title. (Note: there are no default labels for the axes.)

All of this can be done from the Command Window, but it is much easier to use a script. The following shows the contents of the script plotonepoint that accomplishes this. The x coordinate represents the time of day (e.g., 11 a.m.) and the y coordinate represents the temperature (e.g., in degrees Fahrenheit) at that time.

```
plotonepoint.m

% This is a really simple plot of just one point!
% Create coordinate variables and plot a red '*'
x = 11;
y = 48;
plot(x,y,'r*')

% Change the axes and label them
axis([9 12 35 55])
xlabel('Time')
ylabel('Temperature')

% Put a title on the plot
title('Time and Temp')
```

In the call to the axis function, one vector is passed. The first two values are the minimum and maximum for the x-axis, and the last two are the minimum and maximum for the y-axis. Executing this script brings up a Figure Window with the plot (see Figure 3.2).

To be more general, the script could prompt the user for the time and temperature, rather than just assigning values. Then, the axis function could be used based on whatever the values of x and y are, as in the following example:

```
axis([x-2 x+2 y-10 y+10])
```

In addition, although they are the x and y coordinates of a point, variables named time and temp might be more mnemonic than x and y.

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_85_0.png)

FIGURE 3.2 Plot of one data point

### PRACTICE 3.4

Modify the script plotonepoint to prompt the user for the time and temperature, and set the axes based on these values.

To plot more than one point, x and y vectors are created to store the values of the (x,y) points. For example, to plot the points

- (1,1)
- (2,5)
- (3,3)
- (4,9)
- (5,11)
- (6,8)

first an x vector is created that has the x values (as they range from 1 to 6 in steps of 1, the colon operator can be used) and then a y vector is created with the y values. The following will create (in the Command Window) x and y vectors and then plot them (see Figure 3.3).

```
>> x = 1:6;
>> y = [1 5 3 9 11 8];
>> plot(x,y)
```

Note that the points are plotted with straight lines drawn in between. Also, the axes are set up according to the data; for example, the x values range from 1 to 6 and the y values from 1 to 11, so that is how the axes are set up.

Also, note that in this case the x values are the indices of the y vector (the y vector has six values in it, so the indices iterate from 1 to 6). When this is the case it is not necessary to create the x vector. For example,

```
>> plot(y)
```

will plot exactly the same figure without using an x vector.

![](img/3b93cb4d1f6d35d306ed3d0318c4ec24_86_0.png)

FIGURE 3.3 Plot of data points from vectors

### 3.5.1.1 Customizing a Plot: Color, Line Types, Marker Types

Plots can be done in the Command Window, as shown here, if they are really simple. However, many times it is desired to customize the plot with labels, titles, and so on, so it makes more sense to do this in a script. Using the help function for plot will show the many options such as the line color and colors. In the previous script plotonepoint, the string 'r*' specified a red star for the point type. The LineSpec, or line specification, can specify up to three different properties in a string, including the color, line type, and the symbol or marker used for the data points.

- The possible colors are:
- b blue
- c cyan
- g green
- k black
- m magenta
- r red
- w white
- y yellow

Either the single character listed above or the full name of the color can be used in the string to specify the color. The plot symbols, or markers, that can be used are:

- o circle
- d diamond
- h hexagram
- p pentagram
- + plus
- . point
- s square
- * star
- d down triangle
- v down triangle
- ^ left triangle
- > right triangle
- < left triangle
- ^ up triangle
- x x-mark

Line types can also be specified by the following:

- -- dashed
- -. dash dot
- : dotted
- - solid

If no line type is specified, a solid line is drawn between the points, as seen in the last example.

### 3.5.2 Simple Related Plot Functions

Other functions that are useful in customizing plots include clf, figure, hold, legend, and grid. Brief descriptions of these functions are given here; use help to find out more about them.

clf clears the Figure Window by removing everything from it.

figure creates a new, empty Figure Window when called without any arguments. Calling it as figure(n) where n is an integer is a way of creating and maintaining multiple Figure Windows, and of referring to each individually.

hold is a toggle that freezes the current graph in the Figure Window, so that new plots will be superimposed on the current one. Just hold by itself is a toggle, so calling this function once turns the hold on, and then the next time turns it off. Alternatively, the commands hold on and hold off can be used.

legend displays strings passed to it in a legend box in the Figure Window in order of the plots in the Figure Window

grid displays grid lines on a graph. Called by itself, it is a toggle that turns the grid lines on and off. Alternatively, the commands grid on and grid off can be used.

Also, there are many plot types. We will see more in Chapter 11, but another simple plot type is a bar chart.

For example, the following script creates two separate Figure Windows. First, it clears the Figure Window. Then, it creates an x vector and two different y vectors (y1 and y2). In the first Figure Window, it plots the y1 values using a bar chart. In the second Figure Window, it plots the y1 values as black lines, puts hold on so that the next graph will be superimposed, and plots the y2 values as black circles. It also puts a legend on this graph and uses a grid. Labels and titles are omitted in this case as it is generic data.

```
plot2figs.m
% This creates 2 different plots, in 2 different
% Figure Windows, to demonstrate some plot features
clf
x = 1:5; % Not necessary
y1 = [ 2 11 6 9 3];
y2 = [ 4 5 8 6 21];
% Put a bar chart in Figure 1
figure(1)
bar(x,y1)
% Put plots using different y values on one plot
% with a legend
figure(2)
plot(x,y1,'k')
hold on
plot(x,y2,'ko')
grid on
legend('y1','y2')
```
