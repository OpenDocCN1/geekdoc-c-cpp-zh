while known and finite in number, are too numerous to list. The auto-completion text entry has emerged as an alternative to a combo box and might be described as a sort of dynamic combo-box entry widget. When a user enters a string, partial matches to the string are displayed in a menu that drops down from the entry.

The GtkEntryCompletion object implements text completion in GTK+. An instance is constructed with gtkEntryCompletion. The underlying database is a GtkTreeModel, like RGtkDataFrame, via the setModel method. To connect a GtkEntryCompletion to an actual GtkEntry widget, call the setCompletion method on GtkEntry. The text-column property specifies the column containing the completion candidates.

There are several properties that can be adjusted to tailor the completion feature; we mention some of them. Setting the property inline-selection to TRUE will place the top completion suggestion to the entry inline as the completions are scrolled through; inline-completion will automatically add the common prefix to the entry widget; popup-single-match is a logical indicating whether a pop up is displayed on a single match; minimum-key-length takes an integer specifying the number of characters needed in the entry before completion is checked (the default is 1).

By default, the rows in a data model that match the current value of the entry widget in a case insensitive manner are displayed. This matching function can be overridden by setting a new R function through the setMatchFunc method. The signature of this function is the completion object, the string from the entry widget (lowercase), an iterator pointing to a row in the model, and, optionally user data that is passed through the func.data argument of the setMatchFunc method. This callback should return TRUE or FALSE depending on whether that row should be displayed in the set of completions.

# Example 9.9: Text entry with completion

This example illustrates the steps to add a text entry to a text entry.

We create an entry with a completion database:

```
entry <- gtkEntry(); completion <- gtkEntryCompletion()
entry$setCompletion(completion)
```

We will use a RGtkDataFrame instance for our completion model, taking a convenient list of names for our example. We set the model and text column index on the completion object and then set some properties to customize how the completion is handled:

```
model <- rGtkDataFrame(state.name)
completion$setModel(model)
completion$setTextColumn(0)
completion['inline-completion'] <- TRUE
completion['popup-single-match'] <- FALSE
```