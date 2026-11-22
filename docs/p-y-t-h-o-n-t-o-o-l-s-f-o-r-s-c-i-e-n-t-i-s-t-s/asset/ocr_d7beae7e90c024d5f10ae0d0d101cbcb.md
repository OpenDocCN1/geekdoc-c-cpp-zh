If you're comparing more than a few curves, a single plot can become cluttered and difficult to read. In those cases, you'll want to use separate stacked plots created by the subplot() method. Figure 19-6 describes the syntax for this method, in which four subplots (Axes) are placed in a single Figure container.

![](bbox=[0.22, 0.16, 0.58, 0.37])

# Figure 19-6: Understanding the subplot() method

The subplots will be arranged in a grid, and the first two arguments passed to the subplot() method specify the dimensions of this grid. The first argument represents the number of rows in the grid, the second, the number of columns, and the third argument is the index of the active subplot (highlighted in gray in the figure).

The active subplot is the one you are currently plotting in when you call a method like plot() or scatter(). Unlike most things in Python, the first index is 1, not 0.

Matplotlib uses a concept called the current figure to keep track of which Axes is currently being worked. For example, when you call plt.plot(), pyplot creates a new “current figure” Axes to plot on. That’s why you must press CTRL-ENTER in the console when working on a plot. As soon as you press ENTER, the plot is complete, and a new “current figure” is queued up. When you’re working with multiple subplots, the index argument tells pyplot which subplot represents the “current figure.”

> For convenience, you don’t need to use commas with the subplot() arguments. For example, plt.subplot(223) works the same as plt.subplot(2, 2, 3), although it’s arguably less readable.

Now, let’s plot our sine waves as two separate stacked plots. The process will be to call the subplot() method and alter its active subplot argument to change the current subplot. For each current subplot, the plot() method will post the data specific to that subplot, as follows:

```
In [14]: plt.subplot(2, 1, 1)
...: plt.plot(time, amplitude, label='sine1')
...: plt.legend(loc='upper right')
...:
```