If you want to save the code, you can create this project in the Spyder text editor or Jupyter Notebook rather than in the console. You've already played with Matplotlib in these applications in Chapters 4, 5, and 6. If you're working in Jupyter Notebook, all of the code that defines a plot should be contained in the same cell.

To start, if you haven't done so already, import NumPy and Matplotlib:

```
```python
In [16]: import numpy as np
```
```

```
```python
In [17]: import matplotlib.pyplot as plt
```
```

Now, call GridSpec to create a 3x3 grid and assign the resulting object to a variable named gs, for grid spec. In the console, use CTRL-ENTER after this statement, as we'll now start defining the subplots:

```
```python
In [18]: gs = plt.GridSpec(3, 3)
```
```

The previous code creates a grid with three rows and three columns. To place a subplot within this grid, you index the gs object. Unlike with the subplot() method, indexes start with 0, rather than 1.

Figure 19-10 shows the subplot locations along with their grid indexes. To place the upper-left subplot (to hold the histogram, as illustrated in Figure 19-9), use gs[0, :2]. This references the first row [0] and columns one and two [:-2]. Thus, the subplot spans the first two columns of row one. Likewise, gs[:2, 2] spans the first two rows of column three, and gs[2, 1] places that subplot in the center of row three.

![](bbox=[0.22, 0.52, 0.75, 0.77])

Figure 19-10: Subplots for the sketch in Figure 19-9 with their GridSpec indexes annotated

Before building a subplot in the summary figure, you'll need to specify its grid location using the indexes in Figure 19-10. Let's do this now for the