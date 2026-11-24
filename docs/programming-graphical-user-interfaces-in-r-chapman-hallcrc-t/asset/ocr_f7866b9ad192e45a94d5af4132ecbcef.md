R.1 The constructor rGtkDataFrame takes a data frame as an argument. The column classes are important, so even if this data frame is empty, the user should specify the desired column classes upon construction.

An object of class RGtkDataFrame supports the familiar S3 methods [, <-, dim, and as.data.frame. The [<- method does not have quite the same functionality as it does for a data frame. Columns cannot be removed by assigning values to NULL, and column types should not be changed. These limitations are inherent in the design of GTK+: columns cannot be removed from GtkTreeModel, and views expect the data type to remain the same.

# Example 9.1: Defining and manipulating an RGtkDataFrame

The basic data frame methods are similar.

```
data(Cars93, package="MASS")    # mix of classes
model <- rGtkDataFrame(Cars93)
model[1, 4] <-
model[1, 4]    # get value
[1] 12
```

As with a data frame, assignment to a factor must be from one of the possible levels.

The data frame combination functions rbind and cbind are unsupported, as they would create a new data model, rather than modify the model in place. Thus, we should add rows with appendRows and add columns with appendColumns (or sub-assignment, [<).

The setFrame method replaces the underlying data frame.

```
model$setFrame(Cars93[1:5, 1:5])
```

Replacing the data frame is the only way to remove rows, as this is not possible with the conventional data frame sub-assignment interface. Removing columns or changing their types remains impossible. The new data frame cannot contain more columns and rows than the current one.

If the new data frame has more rows or columns, then the appropriate append method should be used first.

# Displaying data as a list or table

GtkTreeView is the primary view of GtkTreeModel. It serves as the list, table, and tree widget in GTK+. A treview is essentially a container of columns, where every column has the same number of rows. If the view has a single column, it is essentially a list. If there are multiple columns,

1As is proved with tcltk, where this is needed.