# ## 15.2 Displaying lists

It is often desirable to display a list of items, usually as text. A single column QTableView approximates this but also includes row and column headers, by default. Also, the two-dimensional API of QTableView is more complicated than needed for a one-dimensional list. For these and other reasons, Qt provides QListView for displaying a single column from a QAbstractItemModel as a list. We can use DataFrameModel to display the first column from a data frame (or anything coercible into a data frame) quickly:

```
```
model <- qdataFrameModel(rownames(mtcars))
view <- Qt$QListView()
view$setModel(model)
```
```

By default, QListView displays the first column from the model, although the column index can be customized.

Using a data model allows us to share data between multiple views. For example, we could view a data frame as a table using a QTableView and also display the row identifiers in a separate list:

```
```
mtcars_id <- cbind(makeAndModel = rownames(mtcars), mtcars)
model <- qdataFrameModel(mtcars_id)
table_view <- Qt$QTableView()
table_view$setModel(model)
##
list_view <- Qt$QListView()
list_view$setModel(model)
```
```

Now, when we resort the model, both views will be updated:

```
```
DF <- qdataFrame(model)
qdataFrame(model) <- DF[order(DF$mpg), ]
```
```

# ### The QStringListModel class

When the list items are not associated with a data frame, they may be conveniently represented as a character vector. In this case, DataFrameModel is not very appropriate, as the character vector will be coerced to a data frame. Instead, consider QStringListModel from Qt. In qtbase, QStringList refers to a character vector. We demonstrate the use of QStringListModel to populate a list view from a character vector:

```
```
model <- Qt$QStringListModel(rownames(mtcars))
list_view <- Qt$QListView()
list_view$setModel(model)
```
```

Now we can retrieve the values as a character vector with the stringList method, rather than as a data frame:

```
```
head(model$stringList())
```
```