are paper, talk, and poster, which are just versions of the notebook parameter scaled by different values. Using the talk argument ensures that the plot labels are easy to read. To better increase readability, manually set the figure size to 7" x 7".

Next, call pandas' plotting.radviz() method ②. This method accepts only one categorical column, called the class_column, which in this case will be species. The rest of the DataFrame columns are assumed to be numerical, so we must remove the island and gender columns, which don't contain numerical data. You could do this by creating a copy of the DataFrame, but because we need only this revised DataFrame for plotting, we'll temporarily delete the columns, using the drop() method, while passing the DataFrame to the radviz() method.

The drop() method takes two arguments: the column names as a list, and the axis number, where 0 = row and 1 = column. Unless you pass an inplace=True argument, the DataFrame will be changed for only the current operation.

Because we're not plotting with seaborn, we need to remind pandas of the color scheme we're using and then change the marker style and transparency to make over-posted points easier to see. Moving the legend to the side also helps. Notice how we're able to mix in seaborn (sns) and Matplotlib's plt.plot (plt) with pandas plotting. This is because both seaborn and pandas are built on top of Matplotlib.

You should see the plot depicted in Figure 20-22.

![](bbox=[0.24, 0.49, 0.72, 0.76])

Figure 20-22. Radviz plot for the penguins dataset

In the plot, the Gentoo data points form a distinct cluster skewed toward body mass and flipper length. The similarly sized Chinstrap and Adelie penguins are distinguished mainly by bill length, which “pulls” the Chinstrap points to the right of center.