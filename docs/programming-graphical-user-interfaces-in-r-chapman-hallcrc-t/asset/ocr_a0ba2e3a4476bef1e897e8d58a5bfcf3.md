![](bbox=[0.34, 0.085, 0.62, 0.25])

Figure 4.4: GUI used to collect arguments for a call to mean.default.

**Methods** The currently selected value is returned through the svalue method. If index is TRUE, the index of the selected item is given, if possible. The value can be set by its value through the svalue<- method, or by index if index is TRUE. The [ method returns the items of the data store, and [<is used to assign new values to the data store. The value may be a vector, or a data frame if an icon or tooltip is being assigned. The length method returns the number of possible selections.

The default handler is called when the state of the widget is changed. This is also aliased to addHandlerClicked. When editable is TRUE, then the addHandlerKeystroke method sets a handler to respond to keystroke events.

# Example 4.4: Updating combo boxes

A common feature in many GUIs is to have one combo box update another once a selection is made. The following example employs this design to create a simple GUI for collecting the arguments for computing the mean of a numeric variable (Figure 4.4).

We make use of the functions from the ProgGUIinR package in the following commands to return character vectors of data frame names and numeric variables.

```
avail.DFs <- function() {
c("", "GlobalEnv", ProgGUIinR:::avail_dfs(.GlobalEnv))
}
```

```
get.numeric <- function(where) {
val <- get(where, envir = .GlobalEnv)
ProgGUIinR:::find_vars(val, is.numeric)
}
```

Our layout uses nested groups and a glayout container.

```
window <- gwindow("Find the mean", visible = FALSE)
```