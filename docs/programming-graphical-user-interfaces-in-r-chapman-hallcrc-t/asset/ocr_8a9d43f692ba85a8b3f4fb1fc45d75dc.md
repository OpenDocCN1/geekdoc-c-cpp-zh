```
sapply(values, function(i) {
radio_button <- ttkradiobutton(frame, variable = var,
text = i, value = i,
command = callback)
tkpack(radio_button, side = "top", anchor = "w")
})
```

# Entry widgets

The ttkentry constructor provides a single-line text-entry widget. The widget can be associated with a Tcl variable at construction to facilitate getting and setting the displayed values through its argument textvariable. The width of the widget can be adjusted at construction time through the width argument. This takes a value for the number of characters to be displayed, assuming average-width characters. The text alignment can be set through the justify argument taking values of "left" (the default), "right", and "center". For gathering passwords, the argument show can be used, such as with show="*", to show asterisks in place of all the characters. The following constructs a basic example.

```
txt_var <- tclVar("initial value")
entry <- ttkentry(window, textvariable = txt_var)
tkpack(entry)
```

We can get and set values using the Tcl variable.

```
tclvalue(txt_var)
```

```
[1] "initial value"
```

```
tclvalue(txt_var) <- "set value"
```

The get command can also be used.

```
tkget(entry)
```

```
<Tcl> set value
```

# Indices

The entry widget uses an index to record the different positions within the entry box. This index can be a number (0-based), an x-coordinate of the value (0x), or one of the values "end" or "insert" to refer to the end of the current text and the insert point as set to the keyboard or mouse. The mouse can also be used to make a selection. In this case, the indices "sel.first" and "sel.last" describe the selection.

With indices, we can insert text with the tkentry insert command.

```
tkinsert(entry, "end", "new text")
```