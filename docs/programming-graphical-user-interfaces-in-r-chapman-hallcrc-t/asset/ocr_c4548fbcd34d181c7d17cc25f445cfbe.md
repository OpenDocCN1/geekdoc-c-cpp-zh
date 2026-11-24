![](bbox=[0.156, 0.092, 0.818, 0.23])

Figure 20.3: A dialog for subsetting a data frame. The example introduces a reference class to contain an unknown number of items, all of which are instances of an item class.

```
if(length(ind) == 0) ind <- 1:nrow(DF)
fillTable(treeview, DF[ind,])
)
```

This binding is for capturing a user's selection through a double-click event. In the callback, we set the CRAN option then withdraw the window.

```
tkbind(treeview, "<Double-Button-1>", function(w, x, y) {
  sel <- as.character(tcl(w, "identify", "row", x, y))
  vals <- tcl(w, "item", sel, "values")
  URL <- as.character(vals)[4]
  repos <- getOption("repos") # not tclvalue
  repos["CRAN"] <- gsub("/$", "", URL[1L])
  options(repos = repos)
  tkwm.withdraw(tkwinfo("toplevel", w))
})
```

# Example 20.5: A dialog for subsetting a data frame

This longish example creates a framework for showing a list of similar items whose length is uncertain. There are several uses of such a framework. For example, a GUI for formulas might have items given by terms between + values, or a GUI for ggplot2 might have items that represent individual levels of a plot. Here we use the framework to create a dialog for the subset argument of the subset function.3 That argument combines an arbitrary number of statements that produce logical values to produce a logical index for a data frame. For our framework, each item will produce one of these logical statements, and our list will hold the items.

To implement this, we first create a FilterList class. Our class has a few properties: DF to hold the data frame; 1 to hold the list items; id to

3The authors' would like to thank Liviu Andronic for ideas related to this example.