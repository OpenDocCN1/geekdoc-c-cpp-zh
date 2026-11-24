```
cmd_chunks <- try(parse(text = cmds), silent = TRUE)
if(inherits(cmd_chunks,"try-error")) {
  tkinsert(t, "end", "Error", "errorTag") # add markup tag
}

for(cmd in cmd_chunks) {
  cutoff <- 0.75 * getOption("width")
  dcmd <- deparse(cmd, width.cutoff = cutoff)
  command <-
    paste(getOption("prompt"),
          paste(dcmd, collapse = "\n"),
          getOption("continue"), sep = ")),
    sep = "", collapse = "")
  tkinsert(t, "end", command, "commandTag")
  tkinsert(t, "end", "\n")
  ## output should clear code for errors in eval!
  output <- capture.output(eval(cmd, envir = .GlobalEnv))
  output <- paste(output, collapse = "\n")
  tkinsert(t, "end", output, "outputTag")
  tkinsert(t, "end", "\n")
}
}
```

This is how it can be used.

```
eval_cmd_chunk(txt, "2 + 2; lm(mpg ~ wt, data = mtcars)")
```

# 20.3 Menus

Menu bars and pop-up menus in Tk are constructed with tkm. The parent argument depends on what the menu is to do. A top-level menu bar, such as appears at the top of a window has a top-level window as its parent; a submenu of a menu bar uses the parent menu; and a pop-up menu uses a widget.

The menu widget in Tk has an option to be “torn off.” This feature was at one time common in GUIs but now is rarely seen, so it is recommended that this option be disabled. The tearoff option can be used at construction time to override the default behavior. Otherwise, the following command will do so globally:

```
tcl("option","add","*tearOff", 0) # disable tearoff menus
```

A top-level menu bar is attached to a top-level window using tkconfigure to set the menu option of the window. For the aqua Tk libraries for Mac OS X, this menu will appear on the top menu bar when the window has the focus. For other operating systems, it appears at the top of the