![](bbox=[0.26, 0.09, 0.75, 0.22])

Figure 9.1: A GtkTreeView instance shown with a scrolled window.

Displaying the entire Cars93 data frame is not much different. Here, we reconstruct the view, inserting a view column for every column in the data frame, i.e., the model.

```
view <- gtkTreeView(model)
  mapply(view$insertColumnWithAttributes ,
         position = -1,
         title = colnames(model),
         cell = list(gtkCellRendererText()),
         text = seq_len(ncol(model)) - 1
       )
```

Figure 9.1 shows the view within a scrollable window:

```
window <- gtkWindow()
window$setTitle("Tabular view of data frame")
scrolled_window <- gtkScrolledWindow()
window$add(scrolled_window)
scrolled_window$add(view)
```

# Manipulating view columns

The GtkTreeView widget is essentially a collection of columns. Columns are added to the treview with the methods insertColumn or, as shown above, insertColumnWithAttributes. A column can be moved with the moveColumnAfter method, and removed with the removeColumn method. The getColumns method returns a list containing all of the treview columns.

There are several properties for controlling the behavior and dimensions of a GtkTreeView instance. The property “resizable” determines whether the user can resize a column by dragging with the mouse. The size properties “width”, “min-width”, and “fixed-width” control the size. The visibility of the column can be adjusted through the setVisible method.

# Additional features

Treeviews have several special features, including sorting, incremental search, and drag-and-drop reordering. Sorting is discussed in Section 9.1. To turn on searching, enable-search should be TRUE