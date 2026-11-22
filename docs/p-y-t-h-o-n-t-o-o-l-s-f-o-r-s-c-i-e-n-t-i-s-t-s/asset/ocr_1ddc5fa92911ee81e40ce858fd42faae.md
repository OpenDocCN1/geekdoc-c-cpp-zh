The object-oriented plotting style really isn't mysterious. The key is to assign the Figure and Axes objects created by pyplot to variables. You'll no longer get the benefit of the automated features of pyplot, but in return you open the door to a host of object attributes and methods for customizing plots.

# Creating and Manipulating Plots with the Object-Oriented Style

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