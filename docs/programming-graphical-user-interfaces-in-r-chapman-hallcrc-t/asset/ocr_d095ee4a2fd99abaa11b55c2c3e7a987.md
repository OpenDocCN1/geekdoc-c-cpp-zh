```
<Tcl> !disabled
```

The states are bits and can be negated by prefixing the value with !:

```
tcl(button, "state", "!disabled") # sensitive again
```

```
<Tcl> disabled
```

The full list of states is in the manual page for ttk::widget.

The writing of themes will not be covered, but in Example 18.5 we show how to create a new style for a button. This topic is covered in some detail in the Tk tutorial by Roseman.

# Window properties and state: tkwinfo

For a widget, the function tkget is used to get the values of its options. If it is a themed widget, the instance command returns its state values.

To query the values of the containing window of the widget the tkwinfo function is used. When widgets are mapped, the “window” they are rendered to has properties, such as class or size. There are a few subcommands provided to tcltk, but by no means is this exclusive. Rather, one can pass in the subcommand as an argument to tkwinfo. If the subcommand’s API is of the form

```
winfo subcommand_name window
```

the specification to tkwinfo is in the same order (the widget is not the first argument). For instance, the class³ of a label is returned by the class subcommand:

```
tkwinfo("class", label)
```

```
<Tcl> TLabel
```

The window, in this example label, can be specified as an R object, or by its character ID. This is useful, as the return value of some functions is the ID. For instance, the children subcommand returns IDs. Below the as.character function will coerce these into a vector of IDs.

```
(children <- tkwinfo("children", window))
```

```
<Tcl> .4.1 .4.2
```

```
sapply(as.character(children), function(i) tkwinfo("class", i))
```

³The class of a widget is more like an attribute and should not be confused with class in the object-oriented sense. The class is used internally for bindings and styles.