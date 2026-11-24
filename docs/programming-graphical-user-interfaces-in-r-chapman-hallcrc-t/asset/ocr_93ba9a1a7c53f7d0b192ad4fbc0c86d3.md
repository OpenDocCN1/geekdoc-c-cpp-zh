We implement a method similar to the insertColumn method but specific to our task. Since we may add a new column, we call the “begin” and “end” methods to notify any views.

```
qsetMethod("addColumn", DFModel, function(name, value) {
  DF <- this$DF
  if (name %in% names(DF)) {
    return(setColumn(min(which(name == names(DF))), value))
  }
  beginInsertColumns(Qt$QModelIndex(),
    columnCount(), columnCount())
  DF[[name]] <- value
  this$DF <- DF
  endInsertColumns()
  return(TRUE)
})
```

To demonstrate our model, we construct an instance and set it on a view:

```
model <- DFModel(mtcars)
view <- Qt$QTableView()
view$setModel(model)
```

Finally, we customize the view by defining the edit triggers and hiding the row and column headers:

```
trigger_flag <- Qt$QAbstractItemView$DoubleClicked |
  Qt$QAbstractItemView$SelectedClicked |
  Qt$QAbstractItemView$EditKeyPressed
view$setEditTriggers(trigger_flag)
view$verticalHeader()$setHidden(TRUE)
view$horizontalHeader()$setHidden(TRUE)
```

# 15.13 Implementing custom views

Thus far, we have discussed the application of QAbstractItemView for viewing items in a QAbstractItemModel. This is the canonical model/view approach in Qt. The role of a QAbstractItemView is to display each item in a model, more or less simultaneously. Sometimes it is useful to view an individual item from a model in a simple widget like a label or even an editing widget, such as a line edit or spin box. For example, a GUI for entering records into a database might want to associate each of its widgets with a column in the model, one row at a time.

(The QDataWidgetMapper class facilitates this by associating a column (or row) in a model with a property on a widget. By default, the user