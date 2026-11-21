![](bbox=[0.32, 0.12, 0.84, 0.44])

# FIGURE 15.14 Random interpolated value

18. The distance (in miles) and speed of a car (in miles per hour) are measured at several points along a highway and are to be stored in a file and then read into a variable called tripdata. For example, tripdata MIGHT contain:

| 1 | 44 |
| 10 | 45 |
| 50 | 65 |
| 100 | 60 |
| 150 | 55 |

It may be assumed that there are two columns; the first is the distance, and the second is the speed. It may not be assumed that the number of rows is known. The algorithm is:

+   - Create the data file and load it into a matrix variable, then separate the data into two vectors.
+   - Fit a straight line to the data.
+   - Plot the data points and the line on the same graph, with appropriate labels on the axes (not just 'x' and 'y').

19. Write a function that will receive x and y vectors representing data points. The function will create, in one Figure Window, a plot showing these data points as circles and also in the top part a second-order polynomial that best fits these points and on the bottom a third-order polynomial. The top plot will have a line width of 3 and will be a grey color. The bottom plot will be blue, and have a line width of 2. For example, the Figure Window might look like Figure 15.15.