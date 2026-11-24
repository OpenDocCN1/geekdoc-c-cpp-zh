```
display_role.numeric <- function(x, row)
sprintf("%.2f", x[row])
display_role.integer <- function(x, row)
sprintf("%d", x[row])
```

We see that numeric values are formatted to have decimal points. The data is still stored in its native form; a string is returned only for display. An alternative approach would be to provide the raw data and rely on RTextFormattingDelegate to display the numeric values according to the current R configuration. However, the above approach generalizes basic numeric formatting.

Our data method has this basic structure (we avoid showing the cases for all the different roles):

```
qsetMethod("data", DfModel, function(index, role) {
row <- index$row()
col <- index$column() + 1

if(role == Qt$Qt$DisplayRole) {
if(row > 0)
display_role(DF[,col], row)
else
names(DF)[col]
} else if(role == Qt$Qt$EditRole) {
if(row > 0)
as.character(DF[row, col])
else
names(DF)[col]
} else
NULL
})
```

To allow the user to edit the values we need to override the flags method to return ItemIsEditable in the flag, so that any views are aware of this ability:

```
qsetMethod("flags", DfModel, function(index) {
if(!index$isValid())
return(Qt$Qt$ItemIsEnabled)
else {
current_flags <- super("flags", index)
return(current_flags | Qt$Qt$ItemIsEditable)
}
})
```

To edit cells we also need to implement a method to set the data once edited. Since the data method provides a string for the edit role, setData