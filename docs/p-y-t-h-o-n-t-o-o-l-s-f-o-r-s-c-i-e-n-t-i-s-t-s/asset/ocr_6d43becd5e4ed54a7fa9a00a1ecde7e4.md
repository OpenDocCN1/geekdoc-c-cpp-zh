To read more about subplot_mosaic() and other multipaneling options, see the sections “Working with Multiple Figures and Axes” at https://matplotlib.org/stable/tutorials/introductory/usage.html#pxh-gln-tutorials-introduction-usage-py and “Arranging Multiple Axes in a Figure” at https://matplotlib.org/stable/tutorials/intermediate/arranging_axes.html.

# Insetting Plots

An inset plot—that is, a plot within a plot—is useful for showing greater detail in part of an enclosing plot, a different treatment of the same data, the geographical location of the data, and so on. An inset plot is like a subplot, but it’s built using a different technique.

To make an inset, you first make a Figure object and then add Axes to it using the add_axes() method. Enter the following code in the console or in Notebook; ignore the imports if you’ve already executed them in your current session:

```
In [41]: import numpy as np

In [42]: import matplotlib.pyplot as plt

In [43]: %matplotlib inline

In [44]: x = np.arange(0, 25)

In [45]: y = x**3
```

Now, set up the Figure and Axes objects. In this case, ax2 represents the inset plot:

```
In [46]: fig = plt.figure()
    ...:     ax1 = fig.add_axes([0, 0, 1.0, 1.0])
    ...:     ax2 = fig.add_axes([0.1, 0.6, 0.4, 0.3])
    ...:
```

The arcane-looking list passed to the add_axes() method represents the Axes rect parameter. This defines the dimensions of the rectangular Axes object. The values range from 0 to 1 and represent, respectively, the left, bottom, width, and height of the rectangle.

Now make the main plot and the inset:

```
...:     # Main plot
...:     ax1.plot(x, y, 'k-*')
...:     ax1.set_xlabel('x')
...:     ax1.set_ylabel('y')
...:
...:     # Inset plot
...:     ax2.plot(x, np.sin(y), 'r-*')
...:     ax2.set_xlabel('x')
...:     ax2.set_ylabel('y')
...:     ax2.set_title('Sine of Y')
```