
![](img/b954c997605e3b9e63bd4fa3699aae4a_178_0.png)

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

## Manipulating view columns

The GtkTreeView widget is essentially a collection of columns. Columns are added to the treeview with the methods insertColumn or, as shown above, insertColumnWithAttributes. A column can be moved with the moveColumnAfter method, and removed with the removeColumn method. The getColumns method returns a list containing all of the treeview columns.

There are several properties for controlling the behavior and dimensions of a GtkTreeView instance. The property “resizable” determines whether the user can resize a column by dragging with the mouse. The size properties “width”, “min-width”, and “fixed-width” control the size. The visibility of the column can be adjusted through the setVisible method.

## Additional features

Treeviews have several special features, including sorting, incremental search, and drag-and-drop reordering. Sorting is discussed in Section 9.1. To turn on searching, enable-search should be TRUE (the default) and the search-column property should be set to the column to be searched. The treeview will pop up a search box when the user types control-f. To designate an arbitrary text entry widget as the search box, call setSearchEntry. The entry can be placed anywhere in the GUI. Columns are always reorderable by drag and drop. Reordering rows through drag-and-drop is enabled by the reorderable property.

## Aesthetic properties

GtkTreeView is capable of rendering some visual guides. The rules-hint, if TRUE, will instruct the theme to draw rows in alternating colors. To show grid lines, set enable-grid-lines to TRUE.

## Accessing GtkTreeModel

Although RgtkDataFrame provides a familiar interface for manipulating the data in a GtkTreeModel, it is often necessary to interact directly with the GTK+ API, such as when using another type of data model or interpreting user selections. There are two primary ways to index into the rows of a tree model: paths and iterators.

To index directly into an arbitrary row, a GtkTreePath is appropriate. For a table, a tree path is essentially the row number, 0-based; for a tree it is a sequence of integers referring to the offspring index at each level. The sequence of integers can be expressed as either a numeric vector or a string, using gtkTreePathNewFromIndices or gtkTreePathNewFromString, respectively. For a flat table model, there is only one integer in the sequence:

```
second_row <- gtkTreePathNewFromIndices(1)
```

Referring to a row in a hierarchy is slightly more complex:

```
abc_path <- gtkTreePathNewFromIndices(c(0, 2, 1))
abc_path <- gtkTreePathNewFromString("0:2:1")
```

In the above, both paths refer to the second child of the third child of the first top-level node. To recover the integer or string representation of the path, use getIndices or toString, respectively.

## Iterators

The second means of row indexing is through an iterator, GtkTreeIter, which is better suited for traversing a model. An iterator is a programming object used to traverse through some data, such as a text buffer or table of values. Iterators are typically transient, in the sense that they are invalidated when their source is modified. An iterator is often updated by reference, behavior that is atypical in R programming.

While a tree path is an intuitive, transparent row index, an iterator is an opaque index that is efficiently incremented. It is probably most common for a model to be accessed in an iterative manner, so all of the data-accessor methods for GtkTreeModel expect GtkTreeIter, not GtkTreePath. The GTK+ designers imagined that the typical user would obtain an iterator for the first row and visit each row in sequence:

```
iter <- model$getIterFirst()
manufacturer <- character()
while(iter$retval) {
  manufacturer <- c(manufacturer, model$get(iter$iter, 0)[[1]])
  iter$retval <- model$iterNext(iter$iter)
}
```

In the above, we recover the manufacturer column from the Cars93 data frame. Whenever a GtkTreeIter is returned by a GtkTreeModel, the return value in R is a list of two components: retval, a logical indicating whether the iterator is valid, and iter, the pointer to the underlying C data structure. The call to get also returns a list, with an element for each column index passed as an argument. The method iterNext updates the passed iterator in place, i.e., by reference, to point to the next row. Thus, no new iterator is returned. This is unfamiliar behavior in R. Instead, the method returns a logical value indicating whether the iterator is still valid, i.e., FALSE is returned if no next row exists.

It is clear that the above usage is designed for languages like C, where multiple return values are conveniently passed by reference parameters. This iterator design also prevents the use of the apply functions (R's iterators), which are generally preferred over the while loop for reasons of performance and clarity. An improvement would be to obtain the number of children, generate the sequence of row indices, and access the row for each index:

```
nrows <- model$iterNChildren(NULL)
manufacturer <- sapply(seq(nrows) - 1L, function(i) {
  iter <- model$iterNthChild(NULL, i)
  model$get(iter$iter, 0)[[1]]
})
```

Here we use NULL to refer to the virtual root node that sits above the rows in our table. Unfortunately, this usage too is neither intuitive nor fast, so the benefits of RgtkDataFrame should be obvious.

## Converting between paths and iterators

We can convert between paths and iterators. The method getIter on GtkTreeModel returns an iterator for a path. A shortcut from the string representation of the path to an iterator is getIterFromString. The path pointed to by an iterator is returned by getPath.

One final point: GtkTreeIter is created and managed by the model, while GtkTreePath is model independent. It is not possible to use iterators across models or even across modifications to a model. After a model changes, an iterator is invalid. A tree path may still point to a valid row, though it will not in general be the same row from before the change. To refer to the same row across tree-model changes, GtkTreeRowReference is used.

## Selection

There are multiple modes of user interaction with a treeview: if the cells are not editable, then selection is the primary mode. A single click selects the value, and a double click is often used to initiate an action. If the cells are editable, then a double click or a click on an already selected row will initiate editing of the content. Editing of cell values is a complex topic and is handled by derivatives of GtkCellRenderer, see Section 9.1. Here, we limit our discussion to selection of rows.

GTK+ provides the class GtkTreeSelection to manage row selection. Every treeview has a single instance of GtkTreeSelection, returned by the getSelection method.

The usage of the selection object depends on the selection mode, i.e., whether multiple rows may be selected. The mode is configured with the setMode method, with values from GtkSelectionModel, including "multiple" for allowing more than one row to be selected and "single" for limiting selections to a single row, or none. For example, we create a view and limit it to single selection:

```
model <- rGtkDataFrame(mtcars)
view <- gtkTreeView(model)
selection <- view$getSelection()
selection$setMode("single")
```

When only a single selection is possible, the method getSelected returns the selected row as a list, with components retval to indicate success, model pointing to the tree model, and iter representing an iterator to the selected row in the model. If our treeview is shown and a selection made, this code will return the value in the first column:

```
selected <- selection$getSelected()
with(selected, model$getValue(iter, 0)$value)
```

[1] 21.4

When multiple selection is permitted, then the method getSelectedRows returns a list with the model and retval, a list of tree paths.

To respond to a selection, connect to the changed signal on GtkTreeSelection. Upon a selection, this handler will print the selected values in the first column:
