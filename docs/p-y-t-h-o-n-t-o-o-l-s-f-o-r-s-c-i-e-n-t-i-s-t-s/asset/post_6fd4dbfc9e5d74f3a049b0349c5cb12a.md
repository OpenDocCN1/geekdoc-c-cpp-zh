
The Matplotlib import statement stays the same regardless of the plotting approach:

```
In [22]: import matplotlib.pyplot as plt
```

```
In [23]: import numpy as np
```

Now, regenerate the dataset with NumPy:

```
In [24]: data = np.arange(5, 10)
```

To start using the object-oriented style, enter the following and press CTRL+ENTER in the console:

```
In [25]: fig, ax = plt.subplots()
```

As soon as you see this line of code in a program, you know you're dealing with the object-oriented style. The plt.subplots() method creates a Figure instance and a set of subplots (a NumPy array of Axes objects). If a number of subplots is not specified, a single subplot is returned by default. Because two objects are returned, you need to unpack the results to two variables, called fig and ax by convention. Remember that, with the pyplot approach, these two entities are created behind the scenes.

To display the plot, add the following line and then press ENTER:

```
...: ax.plot(data);
```

This produces the plot in Figure 19-16, which is identical to the one in Figure 19-3.

![](img/3b0a354c7b79ca72ad906e36596b24ff_589_0.png)

Figure 19-16: A simple line plot generated using the object-oriented style

Because you assigned the plot to a fig variable, you can regenerate it by simply entering fig in the console:

```
In [26]: fig
```

The object-oriented plotting style really isn't mysterious. The key is to assign the Figure and Axes objects created by pyplot to variables. You'll no longer get the benefit of the automated features of pyplot, but in return you open the door to a host of object attributes and methods for customizing plots.

## Creating and Manipulating Plots with the Object-Oriented Style

To better understand the object-oriented style, let's use it to re-create the catenary example from "Creating and Manipulating Plots with pyplot Methods" on page 542. To demonstrate some of the style's enhanced functionality, we'll force the y-axis to pass through the center of the plot.

If you're using the Qt console, restart the kernel now. Then, import NumPy and Matplotlib and regenerate the catenary data:

```
In [27]: import numpy as np

In [28]: import matplotlib.pyplot as plt

In [29]: x = np.arange(-5, 5, 0.1)

In [30]: y = np.cosh(x)
```

To create a single plot, enter the following and then press CTRL-ENTER (in the console):

```
In [31]: fig, ax = plt.subplots()
```

Next, call the Axes object's set() method and pass it keyword arguments for a title, axis labels, and axis limits. This is a convenience method that lets you set multiple properties at once rather than calling specific methods for each. You can use either a single line that wraps, or press ENTER after each comma to produce a more readable vertical stack, as follows:

```
...: ax.set(title='A Catenary',
...:     xlabel='Horizontal Distance',
...:     ylabel='Height',
...:     xlim=(-8, 8.1),
...:     ylim=(0, 60))
```

Now let's move the y-axis to the center of the chart instead of along the side. In Matplotlib, spines are the lines connecting the axis tick marks and noting the boundaries of the area containing the plotted data. The default position for these is around a plot with the ticks and labels along the left and bottom margins (see Figure 19-16). But spines can also be placed at arbitrary positions. With the object-oriented style, we can accomplish this using the set_position() method of the Spine subclass.

The following code first moves the left (y) axis to the 0 value on the x-axis. Then, the line width is set to 2 so that the axis stands out a bit from the background grid that we're going to use later:

```
...: ax.spines.left.set_position('zero')
...: ax.spines.left.set_linewidth(2)
```

The following line turns off the right boundary of the plot by setting its color to none:

```
...: ax.spines.right.set_color('none')
```

The next three lines repeat this overall process for the bottom axis and top axis, respectively:

```
...: ax.spines.bottom.set_position('zero')
...: ax.spines.bottom.set_linewidth(2)
...: ax.spines.top.set_color('none')
```

To finish the plot, add the background grid and call the plot method, passing in the x and y data and setting the line width to 3 and the color to black ('k'):

```
...: ax.grid()
...: ax.plot(x, y, lw=3, color='k');
```

This produces the plot in Figure 19-17.

![](img/3b0a354c7b79ca72ad906e36596b24ff_591_0.png)

Figure 19-17: The line plot of a catenary built using the object-oriented style

If you omit the code related to the spines, you can reproduce the plot in Figure 19-4 with essentially the same amount of code as used by the pyplot approach. Thus, the verbosity of the object-oriented style has much to do with the fact that you can do more with it, and people generally take advantage of this.

Methods available in the pyplot approach have an equivalent in the object-oriented style. Unfortunately, the method names are often different. For example, title() in pyplot becomes set_title(), and xticks() becomes set_xticks(). This is one reason why it's good to pick one approach and stick with it.

Some of the more common methods for making object-oriented plots are listed in Table 19-3. You can find additional methods, such as for making box plots, violin plots, and more, at https://matplotlib.org/stable/plot_types/index.html and the Matplotlib gallery, referenced previously in this chapter on page 538.

### Table 19-3: Useful Object-Oriented Methods for Creating Plots

| Method | Description | Example |
|---|---|---|
| bar | Make a bar chart | ax.bar(x, height) |
| barh | Make a horizontal bar chart | ax.barh(x, height) |
| contour | Draw a contour map | ax.contour(X, Y, Z) |
| contourf | Draw a filled contour map | ax.contourf(X, Y, Z, cmap='Greys') |
| hist | Make a 2D histogram | ax.hist(x, bins) |
| pie | Display a pie chart | ax.pie([8, 80, 9], labels=['A', 'B', 'C']) |
| plot | Plot data as lines/markers | ax.plot(x, y, 'r--') # Red crosses |
| polar | Make a polar plot | fig, ax = plt.subplots(subplot_kw={'projection': 'polar'}) ax.plot(theta, r, 'bo') # Blue dots |
| scatter | Make a scatterplot | ax.scatter(x, y, marker='o') |
| stem | Plot vertical lines to y coordinate | ax.stem(x, y) |

Common methods for working with Figure and Axes objects are listed in Tables 19-4 and 19-5, respectively. In many cases, these work like the pyplot methods in Table 19-2, though the method names might be different.

### Table 19-4: Useful Object-Oriented Methods for Working with Figure Objects

| Method | Description | Example |
|---|---|---|
| add_subplot | Add or retrieve an Axes | ax = fig.add_subplot(2, 2, 1) |
| close() | Close a figure | plt.close(fig2) |
| colorbar | Add a colorbar to an Axes | fig.colorbar(image, ax=ax) |
| constrained_layout | Auto-adjust fit of subplots | fig, ax = plt.subplots(constrained_layout=True) |
| gca | Get the current Axes instance on the current figure | fig.gca() |
| savefig | Save as .jpg, .png, .pdf, and so on | fig.savefig('filename.jpg') |
| set_size_inches | Set Figure size in inches | fig.set_size_inches(6, 4) |
| set_dpi | Set Figure dots per inch | fig.set_dpi(200) # Default is 100. |
| show | Show plot run from terminal or when interactive mode is off | plt.show() |
| subplots | Create Figure with Axes | fig, ax = plt.subplots(2, 2) |
| suptitle | Add a super title to a Figure | fig.suptitle('text') |
| tight_layout | Auto-adjust subplots fit | fig.tight_layout() |

### Table 19-5: Useful Object-Oriented Methods for Working with Axes Objects

| Method | Description | Example |
|---|---|---|
| annotate | Add text and arrows to Axes | ax.annotate('text', xy=(5, 2)) |
| axis | Get or set axis properties | ax.axis([xmin, xmax, ymin, ymax]) |
| axhline | Add a horizontal line | ax.axhline(y_loc, lw=5) |
| axvline | Add a vertical line | ax.axvline(x_loc, lw=3, c='red') |
| grid | Add grid lines | ax.grid() |
| imshow | Display data as on image | pic = plt.imread('img.png') ax.imshow(pic, cmap='gray') |
| legend | Place a legend on the Axes | ax.plot(data, label='Data') ax.legend() |
| loglog | Use log scaling on each axis | ax.loglog() |
| minorticks_on | Display minor ticks on axis | ax.yaxis.get_ticklocs(minor=True) ax.minorticks_on() |
| minorticks_off | Remove minor ticks from axis | plt.minorticks_off() |
| semilogx | Use log scaling on x-axis | ax.semilogx() |
| semilogy | Use log scaling on y-axis | ax.semilogy() |
| set | Set multiple properties at once | ax.set(title, ylabel, xlim, alpha) |
| set_title() | Set the Axes title | ax.set_title('text', loc='center') |
| set_xticks() | Set x-axis tick marks | xticks = np.arange(0, 100, 10) ax.set_xticks(xticks) |
| set_yticks() | Set y-axis tick marks | yticks = np.arange(0, 100, 10) ax.set_yticks(yticks) |
