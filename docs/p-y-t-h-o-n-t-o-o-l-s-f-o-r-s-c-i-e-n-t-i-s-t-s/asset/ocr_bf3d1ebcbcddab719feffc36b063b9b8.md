![](bbox=[0.245, 0.065, 0.885, 0.375])

# Figure 16-11: Bill depth versus bill length, colored by species and sized by body mass

In Figure 16-12, we've used the drop-down menus to change out both the data and size parameters. As you can see, this is a great way to interactively explore and familiarize yourself with a dataset without generating lots of plots.

![](bbox=[0.245, 0.525, 0.885, 0.805])

# Figure 16-12: Bill length versus body mass, colored by species and sized by flipper length

A key point here is that the code references the DataFrame to make a HoloViews Points element. This object is basically the DataFrame plus knowledge of what goes on the x- and y-axes. This makes the DataFrame plotable. But unlike plot objects in other libraries, the hv.Points element holds