approach. Thus, the verbosity of the object-oriented style has much to do with the fact that you can do more with it, and people generally take advantage of this.

Methods available in the pyplot approach have an equivalent in the object-oriented style. Unfortunately, the method names are often different. For example, title() in pyplot becomes set_title(), and xticks() becomes set_xticks(). This is one reason why it's good to pick one approach and stick with it.

Some of the more common methods for making object-oriented plots are listed in Table 19-3. You can find additional methods, such as for making box plots, violin plots, and more, at https://matplotlib.org/stable/plot_types/index.html and the Matplotlib gallery, referenced previously in this chapter on page 538.

# Table 19-3: Useful Object-Oriented Methods for Creating Plots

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

# Table 19-4: Useful Object-Oriented Methods for Working with Figure Objects

| Method | Description | Example |
|---|---|---|
| add_subplot | Add or retrieve an Axes | ax = fig.add_subplot(2, 2, 1) |
| close() | Close a figure | plt.close(fig2) |
| colorbar | Add a colorbar to an Axes | fig.colorbar(image, ax=ax) |
| constrained_layout | Auto-adjust fit of subplots | fig, ax = plt.subplots(constrained_layout=True) |