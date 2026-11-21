# # Advanced Plotting Techniques

+   histogram | animation | object-oriented
+   stem plot | plot properties | programming
+   pie chart | object | parent/children
+   area plot | object handle | core objects
+   bin | graphics primitives | text box

+   11.1 Plot Functions ......... 347
+   11.2 Animation .............. 354
+   11.3 3D Plots ............... 355
+   11.4 Customizing Plots ...... 359
+   11.5 Handle Graphics and Plot Properties ... 360
+   11.6 Plot Applications ...... 372
+   11.7 Saving and Printing Plots ............ 377

In Chapter 3, we introduced the use of the function plot in the MATLAB® software to get simple, two-dimensional (2D) plots of x and y points represented by two vectors, x and y. We have also seen some functions that allow customization of these plots. In this chapter we will explore other types of plots, ways of customizing plots, and some applications that combine plotting with functions and file input. Additionally, animation, three-dimensional (3D) plots, and graphics properties will be introduced.

In the latest versions of MATLAB, the PLOTS tab can be used to very easily create advanced plots. The method is to create the variables in which the data are stored and then select the PLOTS tab. The plot functions that can be used are then highlighted; simply clicking the mouse on one will plot the data using that function and open the Figure Window with that plot. For example, by creating x and y variables, and highlighting them in the Workspace Window, the 2D plot types will become visible. If, instead, x, y, and z variables are highlighted, the 3D plot types will become available. These are extremely fast methods for users to create plots in MATLAB. However, as this text focuses on programming concepts, the programmatic methodologies will be explained in this chapter.

# ## 11.1 PLOT FUNCTIONS

So far, we have used plot to create 2D plots and bar to create bar charts. We have seen how to clear the Figure Window using clf, and how to create and number