```
tcl(notebook, "select", 0)        # select by index
tcl(notebook, "forget", page1_label) # "forget" removes a page
tcl(notebook, "add", page1_label)    # can be managed again.
```

The notebook state can be manipulated through the keyboard, provided traversal is enabled. This can be done through

```
tcl("ttk::notebook::enableTraversal", notebook)
```

If enabled, the shortcuts such as control-tab to move to the next tab are implemented. If new pages are added or inserted with the option underline, which takes an integer value (0-based) specifying which character in the label is underlined, then a keyboard accelerator is added for that letter.

**Bindings** Beyond the usual events, the notebook widget also generates a <<NotebookTabChanged>> virtual event after a new tab is selected.

The notebook container in Tk has a few limitations. For instance, there is no graceful management of too many tabs, as there is with GTK+; as well there is no easy way to implement close icons, as in Qt.