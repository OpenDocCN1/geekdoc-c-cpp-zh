```
```r
frame_1 <- ttkframe(frame)
tkpack(frame_1, expand = TRUE, fill = "both")
treeview <- tktkreeview(frame_1, columns = 1:ncol(DF),
             displaycolumns = 1:(ncol(DF) - 1),
             show = "headings", # not "tree"
             selectmode = "browse") # single selection
addScrollbars(frame_1, treeview)
```
```

We configure the column widths and titles as follows:

```
```r
widths <- c(100, 75, 400)  # hard coded
nns <- names(DF)
for (i in 1:3) {
  tcl(treeview, "heading", i, text = nns[i])
  tcl(treeview, "column", i, width = widths[i],
      stretch = TRUE, anchor = "w")
}
```
```

The treeview widget does not do filtering internally. As such we will replace all the values when filtering. This following helper function is used to fill in the widget with values from a data frame.

```
```r
fillTable <- function(treeview, DF) {
  children <- as.character(tcl(treeview, "children", ""))
  for(i in children)
    tcl(treeview, "delete", i)    # out with old
  shade <- c("none", "gray")
  for(i in seq_len(nrow(DF)))
    tcl(treeview, "insert", "", "end", tag = shade[i %% 2],
        text = "",
        values = unlist(DF[i,]))    # in with new
  tktag.configure(treeview, "gray", background = "gray95")
}
```
```

The initial call populates the table from the entire data frame.

```
```r
fillTable(treeview, DF)
```
```

The filter works by grepping the user input against the host value. We bind to <KeyRelease> (and not <KeyPress>) so we capture the last keystroke.

```
```r
cur_ind <- 1:nrow(DF)
tkbind(filter_entry, "<KeyRelease>", function(W, K) {
  val <- tclvalue(tkget(W))
  pass_vals <- apply(DF, 1, function (...) 
    paste(..., collapse = " "))
  ind<- grep(val, pass_vals)
}
```
```

2The model-view-controller architecture of GTK+ and Qt, makes this task easier as it allows for an intermediate proxy model.