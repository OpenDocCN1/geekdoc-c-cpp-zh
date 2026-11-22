This produces the plot in Figure 19-28.

![](bbox=[0.26, 0.09, 0.7, 0.31])

Figure 19-28: The new plotting parameters set with a convenience function

If you want to use a style for only a specific block of code, the style package provides a context manager for limiting your changes to a specific scope. For more on this, see “Temporary Styling” at https://matplotlib.org/stable/tutorials/introductory/customizing.html.

# Creating and Using a Style File

You can save changes to the Matplotlib default style in a file. This lets you standardize plots for a report or presentation and share the customization within a project team. It also reduces code redundancy and complexity by letting you preset certain plot parameters and encapsulate them in an external file.

Let’s create a simple style file that sets some standards for plots, such as the figure size and resolution, use of a background grid, and the typeface and size to use for titles, axes labels, and tick labels. In the Spyder text editor, or any text editor, enter the following:

```
# scientific_style.mplstyle
figure.figsize: 4, 3 # width & height in inches
figure.dpi: 200 # dots per inch
axes.grid: True
font.family: Times New Roman
axes.titlesize: 24
axes.labelsize: 20
tick.labelsize: 16
ytick.labelsize: 16
```

> NOTE For guidance on creating style files, use the matplotlibrc file on your computer, mentioned previously. You can also find a copy at https://matplotlib.org/stable/tutorials/introductory/customizing.html.