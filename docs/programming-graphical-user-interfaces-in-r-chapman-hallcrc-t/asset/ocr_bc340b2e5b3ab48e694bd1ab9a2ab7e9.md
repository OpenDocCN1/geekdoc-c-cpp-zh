The data is specified through the items argument. This value may be a data frame, matrix, or vector. Vectors and matrices are coerced to data frames, with stringsAsFactors=FALSE. The data is presented in a tabular form, with column headers derived from the names attribute of the data frame (but no row names). The items argument can be a 0-row data frame, but the column classes must match the eventual data to be used.

To illustrate, a widget to select from the available data frames in the global environment can be generated with:

```
window <- gwindow("gtable example")
DFs <- gtable(DGuiRln:: :avail_dfs()), cont = window)
```

Often the table widget is added to a box container with the argument expand=TRUE. Otherwise, the size of the widget should be specified through size=. This size can be a list of components width and height (pixel widths). As well, the component columnWidths can be used to specify the column widths. (Otherwise a heuristic is employed.)

**Icons** The icon.FUN argument can be used to place a stock icon in a left-most column. This argument takes a function of a single argument – the data frame being shown – and should return a character vector of stock icon names, one for each row.

**Selection** Users can select by case (row) – not by observation (column) – from this widget. The actual value returned by a selection is controlled by the constructor's argument chosencol, which specifies which column's value will be returned for the given index, as the user can specify only the row. The multiple argument can be specified to allow the user to select more than one row.

**Methods** The svalue method will return the currently selected value. If the argument index is specified as TRUE, then the selected row index (or indices) will be returned. These refer to the data store, not the visible data, when filtering is being used (below). The argument drop specifies whether just the chosen column's value is returned (the default) or, if specified as FALSE, the entire row is.

The underlying data store is referenced by the [ method. (That is matrix-like access is supported, but not list-like.) Indices can be used to access a slice. Values can be set using the [<method, but be warned that this method is not as flexible as assigning to a data frame. The underlying toolkit may not like to change the type of data displayed in a column or reduce the number of columns displayed, so when updating a column do not assume some underlying coercion, as can happen with R's data frames. (This is why the initial items, even if specified through