To allow the user to initiate the action, we create a button and assign a callback. We pass in the view, rather than the model, in case the model would be recreated by the doUpdate call. In a real application, once a package is upgraded it would be removed from the display.

```
button <- gtkButton("Update packages")
gSignalConnect(button, "clicked", function(button, data) {
  view <- data
  model <- view$getModel()
  old_packages <-
    model[model[, ncol(model)], -ncol(model), drop = FALSE]
  doUpdate(old_packages)
}, data=view)
```

Our basic GUI places the view into a box container that also holds the button to initiate the action.

```
window <- gtkWindow(show = FALSE)
window$setTitle("Installed packages that need upgrading")
window$setSizeRequest(300, 300)
vbox <- gtkVBox(); window$add(vbox)
scrolled_window <- gtkScrolledWindow()
vbox$packStart(scrolled_window, expand = TRUE, fill = TRUE)
scrolled_window$add(view)
scrolled_window$setPolicy("automatic", "automatic")
vbox$packStart(button, expand = FALSE)
window$show()
```

# Progress cell renderers

To communicate progress within a cell visually, both progress bars and spinner animations are supported. These modes correspond to GtkCellRendererProgress and GtkCellRendererSpinner, respectively.

In the case of GtkCellRendererProgress, its value property takes a value between 0 and 100 indicating the amount finished, with a default value of 0. Values out of this range will be signaled by an error message. For example,

```
cell_renderer <- gtkCellRendererProgress()
cell_renderer["value"] <- 50
```

For indicating progress in the absence of a definite end point, GtkCellRendererSpinner is more appropriate. The spinner is displayed when the active property is TRUE. Increment the pulse property to drive the animation.

# Overriding attribute mappings

The default behavior for mapping model values to a renderer property is simple: values are extracted from the