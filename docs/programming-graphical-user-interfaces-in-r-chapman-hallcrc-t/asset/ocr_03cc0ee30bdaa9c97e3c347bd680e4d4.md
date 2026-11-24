be used to specify the initial values in the dialog. The default extension argument can be used to specify a default extension for the file.

It can be convenient to filter the available file types that can be selected, when browsing for files. The filetypes argument is used for this task. However, the file types are specified using Tcl brace-notation, not R code. For example, to filter out various image types, we could use:

```
tkgetOpenFile(filetypes = paste(
    "{jpg files} {.jpg .jpeg} }",
    "{png files} {.png}}",
    "{All files} {*}}", sep = " ") # needs space
```

Extending this pattern is hopefully clear from above.

# Example 19.1: A ‘File’ menu

To illustrate, a simple example for a file menu (Section 20.3) could include:

```
window <- tktoplevel()
tkvm.title(window, "File menu example")
menu_bar <- tkmenu(window)
tkconfigure(window, menu = menu_bar)
file_menu <- tkmenu(menu_bar)
tkadd(menu_bar, "cascade", label="File", menu = file_menu)
tkadd(file_menu, "command", label = "Source file...",
      command = function() {
        file_name <- tkggetOpenFile(filetypes=
            "{{f files} {.R}} {{All files} *}}")
        if(file.exists(file_name) <- as.character(file_name)))
      })
tkadd(file_menu, "command", label = "Save workspace as...",
      command = function() {
        file_name <- tkggetSaveFile(defaultextension = "Rsave")
        if(nchar(file_name) <- as.character(file_name)))
      })
tkadd(file_menu, "command", label="Set working directory...",
      command = function() {
        dir_name <- tchooseDirectory()
        if(nchar(dir_name) <- as.character(dir_name)))
        setwd(dir_name)
      })
```

# Choosing a color

Tk provides the command tk_chooseColor to construct a dialog for selection of a color by RGB value. There are three optional arguments: initial-