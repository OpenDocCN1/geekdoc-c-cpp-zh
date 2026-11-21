
plot2figs.m
% This creates 2 different plots, in 2 different
% Figure Windows, to demonstrate some plot features
clf
x = 1:5; % Not necessary
y1 = [ 2 11 6 9 3] ;
y2 = [ 4 5 8 6 2] ;
% Put a bar chart in Figure 1
figure(1)
bar(x,y1)
% Put plots using different y values on one plot
% with a legend
figure(2)
plot (x,y1,'k')
hold on
plot (x,y2,'ko')
grid on
legend ('y1','y2')

Running this script will produce two separate Figure Windows. If there are no other active Figure Windows, the first, which is the bar chart, will be in the one titled “Figure 1” in MATLAB. The second will be in “Figure 2.” See Figure 2.3 for both plots.

Note that the first and last points are on the axes, which makes them difficult to see. That is why the axis function is frequently used, as it creates space around the points so that they are all visible.

![](img/bc8d48fdf2085fada03ec857f02d9145_75_0.png)

FIGURE 2.3 (a) Bar chart produced by script. (b) Plot produced by script, with a grid and legend.

## PRACTICE 2.5

Modify the script using the axis function so that all points are easily seen.

The ability to pass a vector to a function and have the function evaluate every element of the vector can be very useful in creating plots. For example, the following script graphically displays the difference between the sin and cos functions:

```
sin_cos.m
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

The script creates an x vector, iterating through all of the values from 0 to 2*pi in steps of 2*pi/40 gives enough points to get a good graph. It then finds the sine of each x value, and plots these points using red circles. The command hold on freezes this in the Figure Window so the next plot will be superimposed.

Next, it finds the cosine of each x value and plots these points using blue plus symbols (+). The legend function creates a legend; the first string is paired with the first plot, and the second string with the second plot. Running this script produces the plot seen in Figure 2.4.

## PRACTICE 2.6

Write a script that plots exp(x) and log(x) for values of x ranging from 0.5 to 2.5.

## 2.6 INTRODUCTION TO FILE INPUT/OUTPUT (LOAD AND SAVE)

In many cases, input to a script will come from a data file that has been created by another source. Also, it is useful to be able to store output in an external file that can be manipulated and/or printed later. In this section,

![](img/bc8d48fdf2085fada03ec857f02d9145_77_0.png)

### FIGURE 2.4 Plot of sin and cos in one Figure Window with a legend

we will demonstrate which are the simplest methods used to read from an external data file and also to write to an external data file.

There are basically three different operations, or modes, on files. Files can be:

- read from
- written to
- appended to

Writing to a file means writing to a file, from the beginning. Appending to a file is also writing, but starting at the end of the file rather than the beginning. In other words, appending to a file means adding to what was already there.

There are many different file types, which use different filename extensions. For now, we will keep it simple and just work with .dat or .txt files when working with data, or text, files. There are several methods for reading from files and writing to files; we will for now use the load function to read and the save function to write to files. More file types and functions for manipulating them will be discussed in Chapter 9.

> **Note**
> If the file already exists, the save function will overwrite the file. Remember that save always begins writing from the beginning of a file.

### 2.6.1 Writing data to a file

The save function can be used to write data from a matrix to a data file, or to append to a data file. The format is:

```
save filename matrixvariablename -ascii
```

The "-ascii" qualifier is used when creating a text or a data file. Use the following to create a matrix and then saved the values of the matrix variable to a data file called testfile.dat:

```
>> mymat = rand(2,3)
mymat =
   0.4565   0.8214   0.6154
   0.0185   0.4447   0.7919
```

```
>> save testfile.dat mymat -ascii
```

This creates a file called testfile.dat that stores the numbers:

```
0.4565   0.8214   0.6154
0.0185   0.4447   0.7919
```

The type command can be used to display the contents of the file; note that scientific notation is used:

```
>> type testfile.dat
4.5646767e-001 8.2140716e-001 6.1543235e-001
1.8503643e-002 4.4470336e-001 7.9193704e-001
```

### 2.6.2 Appending data to a data file

Once a text file exists, data can be appended to it. The format is the same as the preceding, with the addition of the qualifier “-append.” For example, the following creates a new random matrix and appends it to the file that was just created:

```
>> mat2 = rand(3,3)
mat2 =
0.9218 0.4057 0.4103
0.7382 0.9355 0.8936
0.1763 0.9169 0.0579
>> save testfile.dat mat2 -ascii -append
```

This results in the file testfile.dat containing the following:

```
0.4565 0.8214 0.6154
0.0185 0.4447 0.7919
0.9218 0.4057 0.4103
0.7382 0.9355 0.8936
0.1763 0.9169 0.0579
```

> **Note**
> Although technically any size matrix could be appended to this data file, to be able to read it back into a matrix later there would have to be the same number of values in every row (or, in other words, the same number of columns).

## PRACTICE 2.7

Prompt the user for the number of rows and columns of a matrix, create a matrix with that many rows and columns of random numbers, and write it to a file.

### 2.6.3 Reading from a file

Once a file has been created (as in the preceding), it can be read into a matrix variable. If the file is a data file, the load function will read from the file filename.ext (e.g., the extension might be .dat) and create a matrix with the same name as the file. For example, if the data file testfile.dat had been created as shown in the previous section, this would read from it, and store the result in a matrix variable called testfile:

```
>> clear
>> load testfile.dat
>> who
Your variables are:
testfile
>> testfile
testfile =
 0.4565   0.8214   0.6154
 0.0185   0.4447   0.7919
 0.9218   0.4057   0.4103
 0.7382   0.9355   0.8936
 0.1763   0.9169   0.0579
```

The load command works only if there are the same number of values in each line, so that the data can be stored in a matrix, and the save command only writes from a matrix to a file. If this is not the case, lower-level file I/O functions must be used; these will be discussed in Chapter 9.

### Example: Load from a file and plot the data

As an example, a file called `timtemp.dat` stores two lines of data. The first line is the times of day, the second line is the recorded temperature at each of those times. The first value of 0 for the time represents midnight. For example, the contents of the file might be:

| 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 |
|---|---|---|---|---|---|---|---|
| 55.5 | 52.4 | 52.6 | 55.7 | 75.6 | 77.7 | 70.3 | 66.6 |

The following script loads the data from the file into a matrix called `timtemp`. It then separates the matrix into vectors for the time and temperature, and then plots the data using black star (*) symbols.

```
timtemp.m
% This reads time and temperature data for an afternoon
% from a file and plots the data

load timtemp.dat

% The times are in the first row, temps in the second row
time = timtemp(1,:);
temp = timtemp(2,:);

% Plot the data and label the plot
plot(time,temp,'k*')
xlabel('Time')
ylabel('Temperature')
title('Temperatures one afternoon')
```

Running the script produces the plot seen in Figure 2.5.

To create the data file, the Editor in MATLAB can be used; it is not necessary to create a matrix and save it to a file. Instead, just enter the numbers in a new file, and Save As `timtemp.dat`.
