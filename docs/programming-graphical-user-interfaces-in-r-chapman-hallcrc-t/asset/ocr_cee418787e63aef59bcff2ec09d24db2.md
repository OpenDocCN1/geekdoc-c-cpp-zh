```
tkwait.window(window)
tkconfigure(button, text = ellipsis())
))
```

Our main GUI for a character or factor item then has three widgets: labels for the name and %in% operator and a button.

```
FilterItemCharacter$methods(make_gui = function(parent) {
  pass.vals <- <sort(unique(as.character(x)))
  cur_vals <- < pass_vals
  ## label, ineq, val
  l_width <- max(sapply(names(list_ref$DF), nchar))
  label <- tklabel(parent, text = nm,
                   width = l_width)
  ##
  in_label <- tklabel(parent, text = "%in%")
  ##
  button <- ttkbutton(parent, text = ellipsis(),
                      command = .self$select_values_dialog)
  ##
  sapply(list(label, in_label), tkpack,
         side = "left", padx = 5)
  tkpack(button,
         expand = TRUE, fill = "x", side = "left")
  callSuper(parent)
})
```

We leave it as an exercise for the reader to add a subclass for logical variables or date variables.

# Editable tables of data

There is no native widget for editing the cells of tabular data, as is provided by the edit method for data frames. The tktable widget (http://tktable.sourceforge.net/) provides such an add-on to the base Tk. We don't illustrate its usage here, as we keep to the core set of functions provided by Tk. An interface for this Tcl package is provided in the tcltk2 package (tk2edit). The gdf function of gWidgetstcltk is based on this.

# Hierarchical data

Specifying tree-like or hierarchical data is nearly identical to specifying rectangular data for the tktreeview widget. The widget provides column #0 to display this extra structure. If an item, except the root, has children, a trigger icon to expand the tree is shown. This is in addition to any text and/or an icon that is specified. Children are displayed in an indented