![](bbox=[0.17, 0.09, 0.88, 0.26])

Figure 15.6: Two easily implemented styles for selecting items from a QListWidget instance: the traditional selection and using check buttons.

**Using check buttons for selection** It is often easier for the user to select multiple items by clicking check buttons next to the desired items. The right figure in Figure 15.6 shows an example. The check box is shown only if we explicitly set the check state of item. The possible values are "Checked", "Unchecked", and "PartiallyChecked". Here, we set all of the items to unchecked to show the check buttons, check the selected items, then turn off selection.

```
items <- sapply(seq(list_widget$count) - 1L, list_widget$item)
sapply(items, qinvoke, "setCheckState", Qt$Qt$Unchecked)
## check selected
selected <- list_widget$selectedItems()
sapply(selected, function(x) x$setCheckState(Qt$Qt$Checked))
## clear selection now
list_widget$selectionModel()$clear()
list_widget$SelectionMode <- Qt$QListWidget$NoSelection
```

To get the selected items, we can iterate over the items, as above, and invoke the checkState method:

```
state <- sapply(items, "qinvoke", "checkState")
head(state, n = 8)      # 2 is checked , 0 not
```

```
[1] 2 2 2 2 2 0 0 0
```

For long lists, this looping will be time consuming. In such cases, it is likely preferable to use QListView, DataFrameModel, and the "Checked-StateRole".