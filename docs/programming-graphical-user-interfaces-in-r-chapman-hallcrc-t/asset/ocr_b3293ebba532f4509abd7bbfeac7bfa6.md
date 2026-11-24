```
```
qconnect(df_combo_box, "activated(int)", function(ind) {
  this$dataFrame <- df_combo_box$currentText
})
})
```
```

This utility populates the combo box with a list of data frames, keeping the selected data frame if still valid.

```
```
qsetMethod("updateDataSets", VariableSelector, function() {
  current_text <- df_combo_box$currentText
  df_combo_box$clear()
  DFs <- ProgGUIinR::.avail_dfs(.GlobalEnv)
  if(length(DFs)) {
    this$df_combo_box$addItems(DFs)
    if(is.null(current_text) || !current_text %in% DFs) {
      this$df_combo_box$currentIndex <- -1
      this$dataFrame <- NULL
    } else {
      this$df_combo_box$currentIndex <-
        which(current_text == DFs)
      this$dataFrame <- current_text
    }
  }
})
```
```

The data frame is stored in the following call to qsetProperty. We overwrite the underlying write method to also update our model for the variable list, as well.

```
```
qsetProperty("dataFrame", VariableSelector,
  write = function(DF) {
    if (is.null(DF))
      DF <- data.frame()
    else if (is.character(DF))
      DF <- get(DF, .GlobalEnv)
    ##
    model <- variable_list$model()
    icons <- lapply(DF, getIcon)
    qdataFrame(model) <-
      data.frame(variable=names(DF),
                 variable.decoration=I(icons))
    this$dataFrame <- DF
    dataFrameChanged()
  })
```
```

When the property is written, the variable selector will emit this signal:

```
```
qsetSignal("dataFrameChanged", VariableSelector)
```
```