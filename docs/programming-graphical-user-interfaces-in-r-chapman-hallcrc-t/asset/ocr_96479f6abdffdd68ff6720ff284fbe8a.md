Table 4.1: Table of constructors for control widgets in gWidgets. Most, but not all, are implemented for each toolkit.

| Constructor | Description |
|---|---|
| glabel | A text label. |
| gbutton | A button to initiate an action. |
| gcheckbox | A checkbox. |
| gcheckboxgroup | A group of checkboxes. |
| gradio | A radio button group. |
| gcombobox | A drop-down list of values, possibly editable. |
| gtable | A table (vector or data frame) of values for selection. |
| gslider | A slider to select from a sequence value. |
| gspinbutton | A spinbutton to select from a sequence of values. |
| gedit | Single line of editable text. |
| gtext | Multiline text edit area. |
| ghtml | Display text marked up with HTML. |
| gdf | Data frame viewer and editor. |
| gtree | A display for hierarchical data. |
| gimage | A display for icons and images. |
| ggraphics | A widget containing a graphics device. |
| gsvg | A widget to display SVG files. |
| gfilebrowse | A widget to select a file or directory. |
| gcalendar | A widget to select a date. |
| gaction | A reusable definition of an action. |
| gmenubar | Add a menu bar to a top-level window. |
| gtoolbar | Add a toolbar to a top-level window. |
| gstatusbar | Add a status bar to a top-level window. |
| gtoolitip | Add a tooltip to a widget. |
| gseparator | A widget to display a horizontal or vertical line. |

```
lyt[3, 2] <-
  gbutton("ok", cont = lyt, handler =
    function(h,...) {
      x <- as.numeric(c(svalue(nr), svalue(nc)))
      par(mfrow = x)
      dispose(child)
    }
  ))
```

The button label is its main property and can be queried or set with svalue or svalue<-. Most GUIs will make a button insensitive to user input if the button's action is not currently permissible. Toolkits draw such buttons in a greyed-out state. As with other components, the enabled<- method can set or disable whether a widget can accept input.