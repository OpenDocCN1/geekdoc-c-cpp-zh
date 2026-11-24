
```
selection <- Qt$QItemSelection(model$index(3, 0),
model$index(10, 0))
selection_model$select(selection,
Qt$QItemSelectionModel$Select)
```

We have selected items 4 to 11. Multiple ranges can be added to the QItemSelection object by repeatedly calling its select method.

Querying a selection in a table view is essentially the same as for the list view, except we can request indices representing entire rows or columns. In this example, we are interested in the rows, where the user has selected:

```
selection_model <- table_view$selectionModel()
apply(selection_model$selectedRows(), qinvoke, "row")
```

```
list()
```

We invoke the row method on each returned QModelIndex object to get the row indices.

When we are setting the selection, there are conveniences for selecting an entire row or column. We select the first row of the table:

```
table_view$selectRow(0)
```

Selecting a range of rows is very similar to selecting a range of list items, except we need to add the "Rows" selection flag:

```
selection_model$select(selection,
Qt$QItemSelectionModel$Select | Qt$QItemSelectionModel$Rows)
```

## 15.6 Sorting and filtering

One of the benefits of the MVC design is that models can serve as proxies for other models. Two common applications of proxy models are sorting and filtering. Decoupling the sorting and filtering from the source model avoids modifying the original data. The filtering and sorting is dynamic, in the sense that no data is actually stored in the proxy. The proxy delegates to the child model, while mapping indices between the filtered and unfiltered (or sorted and unsorted) coordinate space. Thus, there is little cost in memory.

Qt implements both sorting and filtering in a single class: QSortFilterProxyModel. After constructing an instance and specifying the child model, the proxy model can be handed to a view like any other model:

```
proxy_model <- Qt$QSortFilterProxyModel()
proxy_model$setSourceModel(model)
table_view$setModel(proxy_model)
list_view$setModel(proxy_model)
```

¹In RQt2 there are separate proxy models for sorting and filtering, cf. Section 9.1.

Our views will now draw data through the proxy, rather than from the original model.

Both table views and tree views provide interfaces for the user to sort the underlying model. The user clicks on a column header to sort by the corresponding column. Clicking multiple times toggles the sort order. This behavior is enabled by setting the sortingEnabled property:

```
table_view$sortingEnabled <- TRUE
```

Since the sort occurs in the model, both the table view and list view display the sorted data. The sort has been applied to both the table and list view. It is also possible to sort programmatically by calling the sort method, passing the index of the sort column. We sort our data by the "mpg" variable:

```
proxy_model$sort(1) # mpg in column 2 of model
```

The built-in sorting logic understands basic data types such as strings and numbers. Customizing the sorting requires overriding the lessThan virtual method in a new class.

QSortFilterProxyModel supports filtering by row. The column indicated by the filterKeyColumn property is matched against a string pattern. Only rows with a matching value in the key column are allowed past the filter. The pattern is a QRegExp, which supports several different syntax forms, including: fixed strings, wild cards (globs), and regular expressions. For example, we can filter for cars made by Mercedes:

```
proxy_model$filterKeyColumn <- 0
proxy_model$filterRegExp <- Qt$QRegExp("^Merc*")
```

This approach should satisfy the majority of use cases. To achieve more complex filtering, including filtering of columns, subclassing is necessary.

It is also possible to hide rows and columns at the view by calling setColumnHidden or setRowHidden. For example, we hide the "Price" column (column 5):

```
table_view$setColumnHidden(5 - 1L, TRUE)
```

It is common for different views to display different types of information, which translates to different sets of columns. For row filtering, the proxy model approach is usually preferable to hiding view rows, as the filtering will apply to all views of the data.

## 15.7 Decorating items

Thus far, we have considered only the display of plain text in item views. To move beyond this, the model needs to communicate extra rendering information to the view. With GTK+, this information is stored in extra columns, which are mapped to visual properties. Unlike GTK+, however, Qt does not require every cell in a column to have the same rendering strategy or even the same type of data. Thus, Qt stores rendering information at the item level. An item is actually a collection of data elements, each with a unique role identifier. The mapping of roles to visual properties depends on the QItemDelegate associated with the item. The default item delegate, QStyledItemDelegate, understands most of the standard roles listed in the Qt::ItemDataRole enumeration, selectively listed in Table 15.7.

For example, when we create a DataFrameModel, the default behavior to associate the data-frame values with the Qt$DisplayRole. QStyledItemDelegate (and its extension RTextFormattingDelegate) convert the value to a string for display. Other control aspects like the background and foreground colors, the font, and the decorative icon, if any.

### DataFrameModel roles

DataFrameModel instances support role-specific values for each item, provided “useRoles = TRUE” is passed to the constructor. It is then up to the programmer to indicate the mapping from a data-frame column to a column and role in the model. The mapping is encoded in the column names. Each column name should have the syntax “[.NAME] [.ROLE]”, where “NAME” indicates the column name in the model² and “ROLE” refers to a value in Qt::ItemDataRole, without the “Role” suffix. If the column name does not contain a period (i.e., there is no “ROLE”), the display role is assumed.

For example, to customize the row names, we could shade the background of the first column, the makes and models, in gray:

```
mtcars_id <- cbind(makeAndModel=rownames(mtcars), mtcars)
model <- qtDataFrameModel(mtcars_id, useRoles = TRUE)
qdataFrame(model).$makeAndModel.background <-
list(qcolor("gray"))
```

In the above, we store a list of QColor instances in our data frame.³

The set of supported data types for each role depends on the delegate. For delegates derived from QStyledItemDelegate, see the documentation for that class. Due to implicit conversion in the internals of Qt, the number of possible inputs is much greater than those explicitly documented. For example, the “background” role demonstrated above formally accepts a QBrush object, while implicit conversion allows types such as QColor and QGradient.

²NAME can refer to multiple columns, if separated by periods, or all columns if omitted.
³Storing objects other than atomic vectors in a data frame requires some care, which we avoid here. If we had added that column in a call to “data.frame” or cbind, it would have been necessary to wrap the list with I() in order to prevent coercion of the list to a data frame.

![](img/b954c997605e3b9e63bd4fa3699aae4a_313_0.png)

Figure 15.2: Example decorating cell items using role specification of DataFrameModel.

It is possible for a single data frame column to specify the values for a particular role across multiple model columns. This is useful, for example, when modifying the font uniformly across several columns of interest. Here, we bold the "mpg" and "hp" columns:

```
qdataFrame(model).$mpg.qp.font <- list(qfont(weight = Qt$QFont$Bold))
```

After these modifications, the model can be passed to a view, as in Figure 15.2.

```
view <- Qt$QTableView()
view$setModel(model)
view$verticalHeader()$hide() # hide default row names
```

If the "NAME" component is omitted, the role will apply to all columns for which a role of the same type has not already been specified. Here, we change the foreground color for all cells:

```
qdataFrame(model)$foreground <- list(qcolor("darkgray"))
```

### Roles in other models

For models other than DataFrameModel, we set data for a specific role by passing the optional role argument to the model's setData method. The value of role defaults to "EditRole", meaning that the data is in an editable form, i.e., it is treated as input from the user.

Here, we show how to create a list view and set the background of the first item to yellow:

```
list_model <- Qt$QStringListModel(rownames(mtcars))
list_model$setData(list_model$index(0, 0), "yellow", Qt$Qt$BackgroundRole)
list_view <- Qt$QListView()
list_view$setModel(list_model)
```
