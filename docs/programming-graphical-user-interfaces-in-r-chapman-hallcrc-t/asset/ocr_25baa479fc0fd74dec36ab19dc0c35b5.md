```
sapply(buttons, centered_box$packStart, expand = FALSE)
##
hbox$packStart(scrolls$unselected_scroll, expand = TRUE)
hbox$packStart(button_box, expand = FALSE)
hbox$packStart(scrolls$selected_scroll, expand = TRUE)
```

Finally, we show the top-level window:

```
window$show()
```

# Toggle cell renderers

Binary data can be represented by a toggle. The gtkCellRendererToggle will create a check box in the cell that will appear checked if the active property is TRUE. If an attribute is defined for the property, then changes in the model will be reflected in the view. More work is required to modify the model in response to user interaction with the view. The activatable attribute for the cell must be TRUE in order for it to receive user input. The programmer then needs to connect to the toggled to update the model in response to changes in the active state.

```
cell_renderer <- gtkCellRendererToggle()
cell_renderer["activatable"] <- TRUE # cell can be activated
cell_renderer["active"] <- TRUE
gSignalConnect(cell_renderer, "toggled", function(w, path) {
    model$active(as.numeric(path) + 1] <- w["active"]
})
```

To render the toggle as a radio button instead of a checkbox, set the radio property to TRUE. Again, the programmer is responsible for implementing the radio-button logic via the toggled signal.

# Example 9.5: Displaying a checkbox column in a treeview

This example demonstrates the construction of a GUI for selecting one or more rows from a data frame. We will display a list of the installed packages that can be upgraded from CRAN, although this code is trivially generalized to any list of choices. The user selects a row by clicking on a checkbox produced by a toggle-cell renderer.

To get the installed packages that can be upgraded, we use some of the functions provided by the utils package.

```
old_packages <-
old.packages()[, c("Package", "Installed", "ReposVer")]
DF <- as.data.frame(old_packages)
```

This function will be called on the selected rows. Here, we simply call install.packages to update the selected packages.

```
doUpdate <- function(old_packages)
install.packages(old_packages$Package)
```