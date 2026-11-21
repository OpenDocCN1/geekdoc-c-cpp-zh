The Figure Window initially shows only two faces. Using the rotate icon, the figure can be rotated so the other edges can be seen as shown in Figure 11.29.

# 11.6 PLOT APPLICATIONS

In this section, we will show some examples that integrate plots and many of the other concepts covered to this point in the book. For example, we will have a function that receives an x vector, a function handle of a function used to create the y vector, and a cell array of plot types as strings that will generate the plots, and we will also show examples of reading data from a file and plotting them.

# 11.6.1 Plotting From a Function

The following function generates a Figure Window (seen in Figure 11.30) that shows different types of plots for the same data. The data are passed as input arguments (as an x vector and the handle of a function to create the y vector) to the function, as is a cell array with the plot type names. The function generates the Figure Window using the cell array with the plot type names. It creates a function handle for each using the str2func function.

![](bbox=[0.371, 0.571, 0.822, 0.871])