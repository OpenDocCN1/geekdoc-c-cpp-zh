
if(any(ind))
  plot(MPG.city ~ Weight, data = Cars93[ind,])
else
  plot.new()
}

We now add a handler to be called whenever one of our combo boxes is changed. This handler simply calls both our update functions.

```
callback <- function(h, ...) {
  update_data_frame()
  update_graphic()
}
sapply(widget_list, addHandlerChanged, handler = callback)
```

For the data display we wish to allow the user to view individual cases by clicking on a row of the table. The following will do so.

```
addHandlerClicked(tbl, handler = function(h,...) {
  update_graphic()
  ind <- svalue(h$obj, index = TRUE)
  points(MPG.city ~ Weight, cex = 2, col = "red", pch = 16,
         data = Cars93[ind,])
})
```

We could also use the addHandlerChanged method to add a handler to call when the user drags out a region in the graphics device, but leave this for the interested reader.

Finally, we draw the GUI with an initial graphic:

```
visible(window) <- TRUE
update_graphic()
```

### 5.2 A data frame editor

The gdf constructor returns a widget for editing data frames. The intent is for each toolkit to produce a widget at least as powerful as the data.entry function. The implementations differ between toolkits, with some offering much more. We describe what is in common below: 1

1 For gWidgetstcltk, there is no native widget for editing tabular data, so the tktable add-on widget is used (tktable.sourceforge.net). A warning will be issued if this is not installed. Again, as with grapheR, a widget under gWidgetstcltk is slower, but can load a moderately sized data frame.

For gWidgetsRGtk2 there is also the gdfedit widget which can handle very large data sets and has many improved usability features. The gWidgets function merely wraps the gtkDFedit function from RGtk2Extras. This function is not exported by gWidgets, so the toolkit package must be loaded before use.

```
window <- gwindow("gdf example")
DF <- gdf(mtcars, cont = window)
## ... do some edits ...
new_data_frame <- DF[] # store changes
```

Some toolkits render columns differently for different data types, and some toolkits use character values for all the data, so values must be coerced back when transferring to R values. As such, column types are important. Even if one is starting with a 0-row data frame, the columns types should be defined as desired. Also, factors and character types may be treated differently, although they may render in a similar manner.

**Methods** The svalue method will return the selected values or selected indices if index=TRUE is given. The svalue<- method is used to specify the selection by index. This is a vector or row indices, or for some toolkits a list with components rows and columns indicating the selection to mark. The [ and [<- methods can be used to extract and set values from the data frame by index. As with gtable, these are not as flexible as for a data frame. In particular, it may not be possible to change the type of a column, or add new rows or columns through these methods. Using no indices, as in the above example with df[], will return the current data frame. The current data frame can be completely replaced when no indices are specified in the replacement call.

There are also several methods defined that follow those of a data frame: dimnames, dimnames<-, names, names<-, and length.

The following methods can be used to assign handlers: addHandlerChanged (cell changed), addHandlerClicked, addHandlerDoubleclick. Some toolkits also have addHandlerColumnClicked, addHandlerColumnDoubleclick, and addHandlerColumnRightclick implemented.

The gdfnotebook constructor produces a notebook that can hold several data frames to edit at once.

### 5.3 Workspace browser

A workspace browser is constructed by gvarbrowser, providing a means to browse and select the objects in the current global environment. This workspace browser uses a tree widget to display the items and their named components.

The svalue method returns the name of the currently selected value using the $-notation to refer to child elements. One can call svalue on this string to get the corresponding R object.

The default handler object calls do.call on the object for the function specified by name through the action argument. (The default is to print

## 5. gWidgets: R-specific Widgets

a summary of the object). This handler is called on a double click. A single click is used for selection. One can pass in other handler functions if desired.

The update method will update the list of items being displayed. This can be time consuming. Some heuristics are employed to do this automatically, if the size of the workspace is modest enough. Otherwise it can be done programmatically.

### Example 5.2: Using drag-and-drop with gWidgets

We use the drag-and-drop features to create a means to plot variables from the workspace browser. Our basic layout is fairly simple. We place the workspace browser on the left, and on the right have a graphic device and few labels to act as drop targets.

```
window <- gwindow("Drag-and-drop example")
group <- ggroup(cont = window)
workspace_browser <- gvarbrowser(cont = group)
nested_group <- ggroup(horizontal = FALSE, cont = group,
                      expand = TRUE)
ggraphics(cont = nested_group)
xlabel <- glabel("", cont = nested_group)
ylabel <- glabel("", cont = nested_group)
clear <- gbutton("Clear", cont = nested_group)
```

We create a function to initialize the interface.

```
init_txt <- "<Drop %s variable here>"
initUI <- function(...) {
  svalue(xlabel) <- sprintf(init_txt, "x")
  svalue(ylabel) <- sprintf(init_txt, "y")
  enabled(ylabel) <- FALSE
}
initUI() # initial call
```

Separating this out allows us to link it to the clear button.

```
addHandlerClicked(clear, handler = initUI)
```

Next, we write a function to update the user interface. As we didn't abstract out the data from the GUI, we need to figure out which state the GUI is currently in by consulting the text in each label.

```
updateUI <- function(...) {
  if(grepl(svalue(xlabel), sprintf(init_txt, "x"))) {
    # none set
    enabled(ylabel) <- FALSE
  } else if (grepl(svalue(ylabel), sprintf(init_txt, "y"))) {
    # x, not y
    enabled(ylabel) <- TRUE
    x <- eval(parse(text = svalue(xlabel)), envir=.GlobalEnv)
    plot(x, xlab = svalue(xlabel))
  } else {
    enabled(ylabel) <- TRUE
    x <- eval(parse(text = svalue(xlabel)), envir=.GlobalEnv)
    y <- eval(parse(text = svalue(ylabel)), envir=.GlobalEnv)
    plot(x, y, xlab = svalue(xlabel), ylab = svalue(ylabel))
  }
}
```

Now we add our drag-and-drop information. Drag-and-drop support in gWidgets is implemented through three methods: one to set a widget as a drag source (addDropSource), one to set a widget as a drop target (addDropTarget), and one to call a handler when a drop event passes over a widget (addDropMotion).

The addDropSource method needs a widget and a handler to call when a drag-and-drop event is initiated. This handler should return the value that will be passed to the drop target. The default value is that returned by calling svalue on the object. In this example we don't need to set this, as gvarbrowser already calls this with a drop data being the variable name using the dollar sign notation for child components.

The addDropTarget method is used to allow a widget to receive a dropped value and to specify a handler to call when a value is dropped. The dropdata component of the first argument of the callback, h, holds the drop data. In our example below we use this to update the receiver object, either the x or y label.

```
dropHandler <- function(h, ...) {
  svalue(h$obj) <- h$dropdata
  updateUI()
}
addDropTarget(xlabel, handler = dropHandler)
addDropTarget(ylabel, handler = dropHandler)
```

The addDropMotion registers a handler for when a drag event passes over a widget. We don't need this for our GUI.

### 5.4 Help browser

The ghelp constructor produces a widget for showing help pages using a notebook container. Although R now has excellent ways to dynamically view help pages through a web browser (in particular the helppr package and the standard built-in help page server) this widget provides a light-weight alternative that can be embedded in a GUI.

To add a help page, the add method is used, where the value argument describes the desired page. This can be a character string containing the
