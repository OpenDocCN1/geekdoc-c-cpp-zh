Using tkmenu, we create a top-level menu bar, menu_bar, and attach it to our top-level window. Following that, we make “file” and “edit” submenus.

```
menu_bar <- tkmenu(window)
tkconfigure(window, menu = menu_bar)
#
file_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label = "File", menu = file_menu)
#
edit_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label = "Edit", menu = edit_menu)
```

To these sub-menu bars, we add action items. First we create a command to evaluate the contents of the buffer:

```
tkadd(file_menu, "command", label = "Evaluate buffer",
      command = function() {
        cur_val <- tclvalue(tkget(text_buffer, "1.0", "end"))
        showCmd(cur_val)
      })
```

then a command to evaluate just the current selection:

```
tkadd(file_menu, "command", label = "Evaluate selection",
      state = "disabled",
      command = function() {
        cur_sel <- tclvalue(tkget(text_buffer,
                                  "sel.first", "sel.last"))
        showCmd(cur_sel)
      })
```

and finally, we end the file menu with a separator and quit action:

```
tkadd(file_menu, "separator")
tkadd(file_menu, "command", label = "Quit",
      command = function() tkdestroy(window))
```

The edit menu has an undo and redo item. For illustration purposes, we add an icon to the undo item.

```
img <- system.file("images","up.gif", package = "gWidgets")
tkimage.create("photo", "::img::undo", file = img)
tkadd(edit_menu, "command", label = "Undo",
      image = "::img::undo", compound = "left",
      state = "disabled",
      command = function() tcl(text_buffer, "edit", "undo"))
tkadd(edit_menu, "command", label="Redo", state = "disabled",
      command = function() tcl(text_buffer, "edit", "redo"))
```

For updating the GUI, we want to configure the menu items to reflect whether the current buffer has a selection or can undo or redo. To check