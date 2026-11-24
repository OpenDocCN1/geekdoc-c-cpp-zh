# 4. gWidgets: Control Widgets

a 0-row data frame, need to be of the correct class.) To replace the data store, the [< - can be used, as with obj[] <- new_data_frame. The methods names and names<- refer to the column headers, and dim and length the underlying dimensions of the data store.

To update the list of data frames in our DFs widget, we can define a function such as the following:

```
updateDfs <- function() {
  DFs[] <- ProgGUIinR:::avail_dfs()
}
```

Handlers Selection is done through a single click. The addHandlerClick method can be used to assign a handler to a change of selection event. The default handler, addHandlerDoubleclick, will assign a handler for a double-click event. Also of interest are the addHandlerRightclick and add3dMousePopupMenu methods for assigning handlers to right-click events.

To add a handler to the data-frame selection widget above, we could have:

```
addHandlerDoubleclick(DFs, handler = function(h,...) {
  val <- svalue(h$obj)
  print(summary(get(val, envir = .GlobalEnv))) # some action
})
```

# Example 4.6: Collapsing factors

A somewhat tedious task in R is the recoding or collapsing of factor levels. This example provides a GUI to facilitate this. In Section 3.1 we provided a function to wrap this GUI within a modal dialog.

We will use a reference class, as it allows us to couple the main method and the widgets without worrying about scoping issues. For formatting purposes, we define the methods individually, then piece them together.

Our initialization call simply stores the values and then passes on the call to make the GUI.

```
initialize <- function(fac, cont = gwindow()) {
  old <- as.character(fac)
  make_gui(cont)
  callSuper()
}
```

This make_gui function does the hard work. (Figure 4.6 shows a screenshot.) We have just two widgets, placed in a paned group. The one on the left is a table that displays two columns: the old values and the collapsed or recoded values. The widget on the right is a combo box for entering a