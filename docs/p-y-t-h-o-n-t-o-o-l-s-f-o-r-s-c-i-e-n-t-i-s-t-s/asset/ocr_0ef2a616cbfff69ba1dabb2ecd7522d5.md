# Creating and Manipulating Plots with pyplot Methods

Despite being considered a simpler approach than the object-oriented style, pyplot can still produce some very elaborate plots. To demonstrate, let's use some pyplot methods to create a more sophisticated plot than the one shown in Figure 19-3.

A catenary is the shape that a chain assumes when it's hung from both of its ends. It's a common shape in nature and architecture, examples being a square sail under wind pressure and the famous Gateway Arch in St. Louis, Missouri. You can generate a catenary by entering the following code in the console window, where cosh(x) represents the hyperbolic cosine of the x values:

```
In [6]: import numpy as np
In [7]: x = np.arange(-5, 5, 0.1)
In [8]: y = np.cosh(x)
```

Now, let's plot the catenary using a black line with a width of 3 and add a title, axis labels, limits to the axis values, and a background grid. Be sure to use CTRL-ENTER after the first six lines to prevent premature generation of the plot. After the last line, you can press ENTER.

```
In [9]: plt.title('A Catenary')
    ...: plt.xlabel('Horizontal Distance')
    ...: plt.ylabel('Height')
    ...: plt.xlim(-8, 8)
    ...: plt.ylim(0, 60)
    ...: plt.plot(x, y, lw=3, color='k');
```

For the line color, 'k' represents the single character shorthand notation for "black." You can see more color choices at https://matplotlib.org/stable/tutorials/colors/colors.html and more on plt() parameters at https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html. Your output should look like Figure 19-4.

In Matplotlib, the elements rendered on a figure canvas, such as a title, legend, or line, are called Artist objects. Standard graphical objects, like rectangles circles, and text, are referred to as primitive Artists. The objects that hold the primitives, like the Figure, Axes, and Axis objects, are called container Artists.