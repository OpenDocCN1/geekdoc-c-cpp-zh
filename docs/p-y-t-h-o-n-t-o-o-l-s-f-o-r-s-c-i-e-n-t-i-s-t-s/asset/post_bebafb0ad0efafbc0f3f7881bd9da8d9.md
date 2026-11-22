
| Method | Description | Example |
|---|---|---|
| set_xticklabels | Set x-axis labels after calling set_ticks() | labels = ['a', 'b', 'c', 'd'] ax.set_xticklabels(labels) |
| set_yticklabels | Set y-axis labels after calling set_ticks() | ax.set_yticklabels([1, 2, 3, 4]) |
| tick_params | Change ticks, labels, and grid | ax.tick_params(labelcolor='red') |
| twinx | New y-axis with shared x-axis | ax.twinx() |
| twiny | New x-axis with shared y-axis | ax.twiny() |
| set_xlabel() | Set label for x-axis | ax.set_xlabel("text", loc='left') |
| set_ylabel() | Set label for y-axis | ax.set_ylabel("text", loc='top') |
| set_xlim() | Set limits of x-axis | ax.set_xlim(-5, 5) |
| set_ylim() | Set limits of y-axis | ax.set_ylim(0, 10) |
| set_xscale() | Set the x-axis scale | ax.set_xscale("log") |
| set_yscale() | Set the y-axis scale | ax.set_yscale("linear") |
| text | Add text to the Axes | ax.text(x, y, "text") |
| xaxis.grid() | Add x-axis grid lines | ax.xaxis.grid(True, which='major') |
| yaxis.grid() | Add y-axis grid lines | ax.yaxis.grid(True, which='minor') |

As mentioned in the pyplot section, the code examples in all these tables represent simple cases. Most methods take many arguments, letting you fine tune your plots with respect to properties like font style and size, line widths and colors, rotation angles, exploded views, and much more. To learn more, visit the Matplotlib documentation at https://matplotlib.org/.

## Working with Subplots

Like the pyplot approach, the object-oriented style supports the use of subplots (see "Working with Subplots" on page 345). Although there are multiple ways to assign subplots to Figure and Axes objects, the plt.subplots() method is convenient and returns a NumPy array that lets you select subplots using standard indexing or with unique names such as axs[0, 0] or ax1. Another benefit is that you can preview the subplots' geometry prior to plotting any data.

> The object-oriented method for creating subplots is spelled subplots, whereas the pyplot approach uses subplot.

Calling plt.subplots() with no arguments generates a single empty plot (Figure 19-18). Technically, this produced a 1x1 AxesSubplot object.

```
In [32]: fig, ax = plt.subplots()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_595_0.png)

Figure 19-18: Empty plot produced using the subplots() method of the object-oriented style

Producing multiple subplots is like the plt.subplot() method, only without an index argument for the active subplot. The first argument indicates the number of rows, the second specifies the number of columns. By convention, multiple Axes are given the plural name, axes, rather than ax so as to avoid confusion with a single instance of Axes.

Passing the plt.subplots() method two arguments lets you control the number of subplots and their geometry. The following code generates the 2x2 grid of subplots shown in Figure 19-19 and stores a list of two AxesSubplot objects in the axs variable:

```
In [33]: fig, axs = plt.subplots(2, 2)
   ...: axs
Out[33]:
array([[<AxesSubplot:>, <AxesSubplot:>],
       [<AxesSubplot:>, <AxesSubplot:>]], dtype=object)
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_595_1.png)

Figure 19-19: Four subplots in a 2x2 arrangement

To activate a subplot, you can use its index. In this example, we plot on the second subplot in the first row, producing Figure 19-20:

```
In [34]: fig, axs = plt.subplots(2, 2)
...: axs[0, 1].plot([1, 2, 3]);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_596_0.png)

Figure 19-20: Plotting using subplot index [0, 1]

Alternatively, you can name and store the subplots individually by using tuple unpacking for multiple Axes. Each row of subplots will need to be in its own tuple. You can then select a subplot using a name, versus a less-readable index. The following code reproduces Figure 19-20:

```
In [35]: fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2)
...: ax2.plot([1, 2, 3]);
```

Finally, the subplots() method takes additional keywords, including figure keywords, that let you do things like share an axis among plots, adjust the figure size and layout, and so on (Figure 19-21):

```
In [36]: fig, axs = plt.subplots(ncols=2,
... nrows=2,
... sharex=True,
... sharey=True,
... figsize=(6, 4),
... tight_layout=True)
```

For more on these keywords, see the method's documentation at https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html.

![](img/3b0a354c7b79ca72ad906e36596b24ff_597_0.png)

Figure 19-21: A 2x2 grid of subplots that share x- and y-axes

## Building Multipanel Displays Using GridSpec

The matplotlib.gridspec module (described in "Building Multipanel Displays Using GridSpec" on page 549) also works with the object-oriented style. Let's use it now to reproduce the Martian multipanel display in Figure 19-14. This will let you directly compare the pyplot and object-oriented approaches.

### Reconstructing the Martian Multipanel Display

To start fresh, restart the kernel in an open console (Kernel ▸ Restart Current Kernel) or exit and reopen the console. If you're restarting, use CTRL-L to clear the window. To restart in Jupyter Notebook, use Kernel ▸ Restart & Clear Output.

Now, import NumPy and Matplotlib and set up a 3x3 grid using GridSpec. In the console, press CTRL-ENTER after line In [39] to prevent generation of the plot (in Notebook, use ENTER):

```
In [37]: import numpy as np
```

```
In [38]: import matplotlib.pyplot as plt
```

```
In [39]: fig = plt.figure()
...: gs = fig.add_gridspec(3, 3)
...
```

Next, build the histogram subplot. Name it ax1 and position it using the grid indexes in Figure 19-10:

```
...: ax1 = fig.add_subplot(gs[0, :2])
...: ax1.set_title(' Goethite Distribution Location 1')
...: ax1.hist(np.random.normal(0.22, 0.02, size=500), bins=5)
```

Continuing to use CTRL-ENTER in the console, build the contour map, as follows:

```
...: ax2 = fig.add_subplot(gs[1, :2])
...: ax2.set_title('Goethite Concentration Location 1')
...: ax2.annotate('o-Sample A', xy=(1.3, 2.6))
...: x, y = np.ogrid[0:3, 0:0.1], np.arange(0, np.arange(0, 3, 0.1)
...: X, Y = np.meshgrid(x, y)
...: Z = np.absolute(np.cos(X * 2 + y) * 2 + np.sin(Y + 3))
...: contour_map = ax2.contourf(X, Y, Z, cmap='Greys')
...: fig.colorbar(contour_map)
...
```

Next, we'll build the scatterplot located in the upper-right corner of the display:

```
...: ax3 = fig.add_subplot(gs[:2, 2])
...: ax3.set_title('Loci Goe-Hem Ratio')
...: ax3.set_xlabel('Hematite mg')
...: ax3.set_ylabel('Goethite mg')
...: ax3.scatter(np.random.normal(3, 1, 30),
...: np.random.uniform(1, 30, 30))
...
```

Add the code for the pie wedge labels and the gaps between pie wedges. This reduces code duplication because these variables are the same for all the charts:

```
...: labels = ['Goethite', 'Hematite', 'Jarosite']
...: explode = [0.1, 0.1, 0.2]
...
```

Finish the charts and then call the Figure object's tight_layout() method to prevent the plots from crowding one another. Generate the display by pressing ENTER or SHIFT-ENTER in the console, and CTRL-ENTER in Jupyter Notebook:

```
...: ax4 = fig.add_subplot(gs[2, 0])
...: ax4.set_title('Sample A')
...: sizes = [35, 55, 10]
...: ax4.pie(sizes, labels=labels, explode=explode)
...
...: ax5 = fig.add_subplot(gs[2, 1])
...: ax5.set_title('Sample B')
...: sizes = [35, 45, 20]
...: ax5.pie(sizes, labels=labels, explode=explode)
...
...: ax6 = fig.add_subplot(gs[2, 2])
...: ax6.set_title('Sample C')
...: sizes = [35, 35, 30]
...: ax6.pie(sizes, labels=labels, explode=explode)
...
...: fig.tight_layout();
```

Note that the main changes from the pyplot approach are some method names, such as `set_title()` for `title()`, and the use of subplot names. The resulting display should be identical to Figure 19-14, except for some variations in the randomly generated data.

To change the width and height of the subplots, refer to the section “Changing the Width and Height of the Subplots” on page 554. This task works the same for both plotting approaches.

The `matplotlib.gridspec` module gives you a lot of control over the placement of subplots in multipanel displays. As always with Python, however, there are multiple ways to do the same thing, and we’ll look at one of these alternatives next.

## Higher-Level Alternatives to GridSpec

The Matplotlib library includes some higher-level alternatives to using GridSpec. With the `subplot_mosaic()` method, for example, you can lay out your grid using logical names like `upper left` and `right`. You then can use these to index the axis objects, as follows:

```
In [40]: fig, axs = plt.subplot_mosaic([['left', 'upper right'],
 ...: ['left', 'lower right']],
 ...: figsize=(4.5, 3.5),
 ...: tight_layout=True)
 ...: axs['upper right'].set_title('upper right')
```

This produces the display in Figure 19-22. The subplots are laid out in the order in which they are assigned in line In [40].

![](img/3b0a354c7b79ca72ad906e36596b24ff_599_0.png)

Figure 19-22: Subplots created using the plt.subplot_mosaic() method
