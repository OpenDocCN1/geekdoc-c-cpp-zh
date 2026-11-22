For more on Markdown, see “Adding Text with a Markdown Cell” on page 102.

# Adding Code and Making Plots

You could easily run the simulator code in a single cell, but for the sake of the narrative, let’s spread it over multiple cells. Creating modular programs like this has its advantages. For example, you can isolate the imports and data loads in the first cell, so you don’t need to rerun them every time you make a change in subsequent cells.

Start by adding a new cell using the “+” from the notebook toolbar (Figure 6-8). New cells are automatically code cells, so you’re ready to start coding. The first step is to import the libraries needed to build the simulation:

```
%matplotlib inline
import numpy as np
from matplotlib import pyplot as plt
plt.style.use('dark_background')
```

This code starts with a magic command that makes Matplotlib plot inline. This means that it will plot to an output cell within the notebook. The next two lines import NumPy and Matplotlib. The final line selects Matplotlib’s dark theme for plots, so our white stars will have a black background. Execute the cell by pressing SHIFT-ENTER, which runs the cell and adds a new code cell below, or click the triangular “play” icon (▶) in the toolbar (Figure 6-8).

Now define a generic function that creates a list of x, y, z coordinates arrayed in a spherical volume. In the new cell, enter the following:

```
def spherical_coords(num_pts, radius):
    """Return list of uniformly distributed points in a sphere."""
    position_list = []
    for _ in range(num_pts):
        coords = np.random.normal(0, 1, 3)
        coords *= radius
        position_list.append(list(coords))
    return position_list
```

The function takes as arguments the number of points (num_pts) and the radius of the sphere (radius). This determines the size of the cluster and how many stars it contains. You then create an empty list to hold the coordinates and loop through the number of points, each time drawing three random values from a normal distribution with a mean of 0 and a standard deviation of 1. These three values will represent the x, y, z coordinates of a star. Multiplying the coordinates by the radius stretches or shrinks the size of the cluster. At the end of each loop, you append the coordinates to the list and end the function by returning the list.