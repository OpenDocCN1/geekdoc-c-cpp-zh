**27.** Create a **rectangle** object, and use the **axis** function to change the axes so that you can see the rectangle easily. Change the **Position**, **CurveColor**, **LineStyle**, and **LineWidth**. Experiment with different values for the Curvature.

**28.** Write a function that will plot **cos(x)** for x values ranging from $-\pi$ to $\pi$ in steps of 0.1, using black stars (*). It will do this three times across in one Figure Window, with varying line widths. *(Note* Even if individual points are plotted rather than a solid line, the line width property will change the size of these points.) If no arguments are passed to the function, the line widths will be 1, 2, and 3. If on the other hand, an argument is passed to the function, it is a multiplier for these values (e.g., if 3 is passed, the line widths will be 3, 6, and 9). The line widths will be printed in the titles on the plots.

**29.** Write a script that will create the rectangle (shown in Figure 11.33) with a curved rectangle inside it and text inside that. The axes and dimensions of the Figure Window should be as shown here (you should approximate locations based on the axes shown in this figure). The font size for the string is 20. The curvature of the inner rectangle is [0.5, 0.5].

**30.** Write a script that will display rectangles with varying curvatures and line widths, as shown in Figure 11.34. The script will, in a loop, create a $2 \times 2$ subplot showing rectangles. In all, both the x and y axes will go from 0 to 1.4. Also, in all, the lower left corner of the rectangle will be at (0.2, 0.2), and the length and width will both be 1. The line width, 1, is displayed at the title of each plot. The curvature will be [0.2, 0.2] in the first plot, then [0.4, 0.4], [0.6, 0.6], and finally [0.8, 0.8]. Recall that the **subplot** function numbers the elements rowwise.

![](bbox=[0.2, 0.6, 0.62, 0.88])

**FIGURE 11.33** Nested rectangles with text box