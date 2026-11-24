rest. It would be impractical to place a tool item for each action in a static toolbar. GTK+ provides a tool palette widget, which leaves the configuration of a multi-row toolbar to the user, as one solution. The tool items are organized into collapsible groups, and the grouping is customizable through drag-and-drop.

GtkToolPalette is a container of GtkToolItemGroup widgets, each of which is a container of tool items and implements GtkToolShell, like GtkToolbar. We begin our brief example by creating two groups of tool items:

```
```
file_group <- gtkToolItemGroup("File")
file_group$add(gtkToolButton(stock.id = "gtk-open"))
file_group$add(save_action$createToolItem())
help_group <- gtkToolItemGroup("Help")
help_group$add(help_action$createToolItem())
```
```

The groups are then added an instance of GtkToolPalette:

```
```
palette <- gtkToolPalette()
palette$add(file_group)
palette$add(help_group)
```
```

Finally, we can programmatically collapse a group:

```
```
help_group$setCollapsed(TRUE)
```
```

# 10.4 Status reporting

# Status bars

In GTK+, a status bar is constructed through the gtkStatusbar function. Status bars must be placed at the bottom of top-level windows. A status bar keeps various stacks of messages for display. Stacks and messages are associated with a context ID, which represents a message source. It is required to register each context ID against a string description. The visibility depends on the ordering of the global stack, while the context ID allows the status bar to maintain a separate message stack for each part of an application, without worry of interference between components.

To display a message, we push it onto the top of the global stack, as well as a context stack, through the push method, which expects an integer value for context.id and a message. To pop a message from a context stack, pass the context ID to the pop method. If the message was on top of the global stack, the next message down becomes visible.

Below, we create a status bar, register a context for I/O-related messages, display the message, and then pop it to restore the original state:

```
```
statusbar <- gtkStatusbar()
```
```