![](bbox=[0.135, 0.092, 0.865, 0.415])

# FIGURE 21.25 Sizing columns within a grid.

Now do the same within the left grid rail. Position the row splitter so that the top row has a height of about 30 pixels. Don't worry about getting this exact; we tweak the sizing a little later.

# Add the List of Images

Drag a list box into the first column, second row. Initially, this list box has a height, width, and margin value set for it. Because we want this control to resize itself based on the size of the column and row that it sits within, we need to change these properties. Make sure the list box is selected within the designer, and then delete any values within the Height and Width properties. You should also set the VerticalAlignment and HorizontalAlignment properties to Stretch. Finally, set the Margin property to 5.

You should now have a design surface that looks something like the window in Figure 21.26.