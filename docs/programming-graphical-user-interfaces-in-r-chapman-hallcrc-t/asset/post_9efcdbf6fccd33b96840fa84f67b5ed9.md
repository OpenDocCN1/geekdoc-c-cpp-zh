
![](img/b954c997605e3b9e63bd4fa3699aae4a_187_0.png)

Figure 9.4: A treeview used to gather arguments for a call to title.

```
cell_renderer['editable'] <- TRUE
gSignalConnect(cell_renderer, "edited",
               f=function(cell_renderer, path, newtext, user.data) {
                 i <- as.numeric(path) + 1
                 j <- user.data$column
                 model <- user.data$model
                 model[i, j] <- newtext
               },
               data=list(model=store, column=1))
```

Before using editable cells to create a data frame editor, we should see if the editor provided by the gtkDFEdit in the RGtk2Extras package satisfies the requirements.

Users may expect that once a cell is edited, the next cell is then set up to be edited. In order to do this, we must advance the cursor and activate editing of the next cell. For GtkTreeView, this is implemented by the setCursor method.

## Example 9.3: Using a table to gather arguments

This example shows one way to gather arguments or options using an editable cell in a table, rather than a separate text-entry widget. Tables can provide compact entry areas in a familiar interface.

For this example we collect values for arguments to the title function. We first create a data frame with the argument name and default value, along with some additional values:

```
opts <- c("main", "sub", "xlab", "ylab", "line", "outer")
DF <- data.frame(option = opts,
                 value = c("", "", "", "", "0", "FALSE"),
                 class = c(rep("character", 4), "integer", "logical"),
                 edit_color = rep("gray95", 6),
                 dirty = rep(FALSE, 6),
                 stringsAsFactors = FALSE)
```

Unfortunately, we need to coerce the default values to character, in order to store them in a single column. We preserve the class in the class column, for coercion later. The edit_color and dirty columns are related to editing and explained later.

Now we create our model and configure the first column:

```
model <- gtkTreeDataFrame(DF)
view <- gtkTreeView(model)
##
cell_renderer <- gtkCellRendererText()
cell_renderer['background'] <- 'gray80'
view$InsertColumnWithAttributes(position = -1,
                                title = "Option",
                                cell = cell_renderer,
                                text = 1 - 1)
```

The first column has a special background color, specified below, which indicates that the cells are not editable. The second column is editable and has a background color that is state dependent and indicates whether a cell has been edited (The xlab column in Figure 9.4):

```
cell_renderer <- gtkCellRendererText()
cell_renderer['editable'] <- TRUE
view$InsertColumnWithAttributes(position = -1,
                                title = "Value",
                                cell = cell_renderer,
                                text = 2 - 1,
                                background = 4 - 1
                                )
```

To attach the view to the model, we connect the cell renderer to the edited signal. Here we use the class value to format the text and then set the background color and dirty flag of the entry. The latter allows us to easily find the values which were edited.

```
gSignalConnect(cell_renderer, "edited",
                 function(cell_renderer, path, new.text, user.data) {
                   model <- user.data$model
                   i <- as.numeric(path) + 1; j <- user.data$column
                   val <- as(new.text, model[i, j]$class)
                   model[i,j] <- as(val, "character")
                   model[i, 'dirty'] <- TRUE   # mark dirty
                   model[i, 'edit_color'] <- 'gray70' # change color
                 }, data=list(model=model, column=2))
```

A simple window displays our GUI.

```
window <- gtkWindow(show=FALSE)
window[["title"]] <- "Option editor"
window$setSizeRequest(300,500)
scrolled_window <- gtkScrolledWindow()
window$add(scrolled_window)
scrolled_window$add(view)
window$show()
```

Implementing this dialog into a GUI requires writing a function to map the model values into the appropriate call to the title function. The dirty flag makes this easy, but this is a task we do not pursue here. Instead we add a bit of extra detail by providing a tooltip.

### Tooltips

For this example, our function has built-in documentation. Below, we use an internal function from the helpr package to extract the description for each of the arguments. We leave this in a list, descs, for later lookup.

```
require(helpr, quietly=TRUE)
package <- "graphics"; topic <- "title"
rd <- helpr:::parse_help(helpr:::pkg_topic(package, topic),
package = package)
descs <- rd$params$args
names(descs) <- sapply(descs, function(i) i$param)
```

For many widgets, adding a tooltip is as easy as calling setTooltipText. However, it is more complicated in a treeview, as each cell should get a different tip. To add tooltips to the treeview we first indicate that we want tooltips, then connect to the query-tooltip signal:

```
view["has-tooltip"] <- TRUE
gSignalConnect(view, "query-tooltip",
function(view, x, y, key_mode, tooltip, user.data) {
out <- view$getTooltipContext(x, y, key_mode)
if(!out$retval) {
model <- view$getModel()
i <- as.numeric(out$path$toString()) + 1
val <- model[i, "option"]
txt <- descs[[val]]$desc
txt <- gsub("<code>", "<b>", txt) # no code in Pango
tooltip$setMarkup(txt)
}
out$retval
})
```

It is important to note that we are calling internal routines of a package still under active development, which in turn relies on volatile features of R. In general, such practice can lead to maintenance headaches. The purpose of this example is only to provide a natural demonstration of tooltips on a treeview.

Within this callback we check to see if we have the appropriate context (we are in a row), then, if so, use the path to find the description to set in the tooltip. The descriptions use HTML for markup, but the tooltip uses only Pango. As the code tag is not Pango, we change to a bold tag using gsub.

## Combo and spin cell renderers

GtkCellRendererCombo and GtkCellRendererSpin allow editing a text cell with a combo box or spin button, respectively. Populating the combo-box menu requires specifying two properties: model and text-column. The menu items are retrieved from the GtkTreeModel given by model at the column index given by text-column. If has-entry is TRUE, a combo box entry is displayed.

```
cell_renderer <- gtkCellRendererCombo()
model <- rGtkDataFrame(state.name)
cell_renderer["model"] <- model
cell_renderer["text-column"] <- 0
cell_renderer["editable"] <- TRUE   # needed
```

The spin button editor is configured by setting a GtkAdjustment on the adjustment property.

The changed signal is emitted when an item is selected in the combo box. The spin cell renderer inherits the edited signal from GtkCellRendererText.

## Pixbuf cell renderers

To display an image in a cell, GtkCellRendererPixbuf is appropriate. The image is specified through one of these properties: stock-id, a stock identifier; icon-name, the name of a themed icon; or pixbuf, an actual GdkPixbuf object, holding an image in memory. Using a list, we can store a GdkPixbuf in a data.frame, and thus an RGtkDataFrame. This is demonstrated in the next example.

## Example 9.4: A variable selection widget

This example shows how to create a GUI for selecting variables from a data frame. The GUI is based on two lists. The left one indicates the variables that can be selected, and the right shows the variables that have been selected. An icon, indicating the variable type, is placed next to the variable name (Figure 9.5). A similar mechanism is part of the SPSS model specification GUI of Figure 1.4. For illustration purposes we use the Cars93 data set.

```
DF <- get(data(Cars93, package="MASS"))
```

First, we render an icon for each variable. The make_icon function from the ProggGUIinR package creates an icon as a grid object, which we render with cairoDevice:
