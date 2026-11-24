```
file_name <- "http://www.omegahat.org/RXML/shortIntro.html"
doc <- htmlTreeParse(file_name, useInternalNodes = TRUE,
                     error = function (...) {})
root <- xmlRoot(doc)
```

Our GUI is primitive, with just a treview instance added.

```
treview <- tktreeview(frame, displaycolumns = "#all",
                      columns = 1)
addScrollbars(frame, treview)
```

We configure our column headers and set a minimum width below. Recall that the tree column is designated "#0".

```
tcl(treview, "heading", "#0", text = "Name")
tcl(treview, "column", "#0", minwidth = 20)
tcl(treview, "heading", 1, text = "value")
tcl(treview, "column", 1, minwidth = 20)
```

To map the tree-like structure of the XML document into the widget, we define the following function to add to the treview instance recursively. We add to the value column (through the values option) only when the node does not have children. We use do.call, as a convenience, to avoid constructing two different calls to the insert subcommand.

```
insertChild <- function(treview, node, parent = "") {
  l <- list(treview, "insert", parent, "end",
            text = xmlName(node))
  children <- xmlChildren(node)
  if(length(children) == 0)    # add in values
    values <- paste(xmlValue(node), sep = ",", collapse = " ")
  l$values <- as.tclObj(values)  # avoid split on spaces
}
tree_path <- do.call("tcl", l)
if(length(children))
  for(i in children) insertChild(treview, i, tree_path)
}
insertChild(treview, root)
```

At this point, the GUI will allow us to explore the markup structure of the XML file. We continue this example to show two things of general interest, but that are really artificial for this example.

Drag and drop First, we show how we might introduce drag and drop to rearrange the rows. We begin by defining two global variables that store the row that is being dragged and a flag to indicate whether a drag event is ongoing.

```
.selected_id <- ""    # globals
.dragging <- FALSE
```