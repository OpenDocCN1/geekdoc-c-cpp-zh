```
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
                   val <- as(new.text, model[i, j]$class])
                   model[i,j] <- as(val, "character")
                   model[i, 'dirty'] <- TRUE   # mark dirty
                   model[i, 'edit_color'] <- 'gray70', # change color
                 }, data=list(model=model, column=2))
```

A simple window displays our GUI.