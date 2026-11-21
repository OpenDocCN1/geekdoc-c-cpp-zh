# # 11.7 SAVING AND PRINTING PLOTS

Once any plot has been created in a Figure Window, there are several options for saving it, printing it, and copying and pasting it into a report. When the Figure Window is open, choosing Edit and then Copy Figure will copy the Figure Window so that it can then be pasted into a word processor. Choosing File and then Save As allows you to save in different formats, including common image types, such as .jpg, .tif, and .png. Another option is to save it as a fig file, which is a Figure file type used in MATLAB. If the plot was not created programmatically, or the plot properties have been modified using the plot tools icon, choosing File and then Generate Code will generate a script that will re-create the plot.

Choosing File and then Print allows you to print the file on a connected printer. The print command can also be used in MATLAB programs. The line

```
print
```

in a script will print the current Figure Window using default formats. Options can also be specified (see the Documentation page on print for the options). Also, by specifying a filename, the plot is saved to a file rather than printed. For example, the following would save a plot as a .tif file with 400 dots per inch in a file named 'plot.tif':

```
print -dtiff -r400 plot.tif
```

# ## Explore Other Interesting Features

There are many built-in plot functions in MATLAB, and many ways to customize plots. Use the Help facility to find them. Here are some specific suggestions for functions to investigate.

+   - Investigate the peaks function, and the use of the resulting matrix as a test for various plot functions.
+   - Investigate how to show confidence intervals for functions using the errorbar function.
+   - Find out how to set limits on axes using xlim, ylim, and zlim.
+   - The plotyy function allows y axes on both the left and the right of the graph. Find out how to use it, and how to put different labels on the two y axes.
+   - Investigate how to use the gtext and ginput functions.
+   - Investigate the 3D functions meshc and surfc, which put contour plots under the mesh and/or surface plots.
+   - Investigate using the datetick function to use dates to label tick lines. Note that there are many options!