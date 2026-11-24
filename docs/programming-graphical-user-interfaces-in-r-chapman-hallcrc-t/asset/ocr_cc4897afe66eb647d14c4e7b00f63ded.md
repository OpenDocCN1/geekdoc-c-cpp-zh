```
window <- toplevel()
tkwm.title(window, "Simple dialog")
##
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
##
nested_frame <- ttkframe(frame); tkpack(nested_frame)
##
label <- tklabel(nested_frame, text = "Enter your name:")
tkpack(label, side = "left")
##
text_var <- tclVar("")
entry <- tkentry(nested_frame, textvariable = text_var)
tkpack(entry)
##
button_frame <- ttkframe(frame)
tkpack(button_frame, anchor = "ne")
button <- ttkbutton(button_frame, text = "Click")
tkpack(button, side = "right")
##
handler <- function() {
  msg <- sprintf("Hello %s", tclvalue(text_var))
  print(msg)
}
tkconfigure(button, command = handler)
```

In the above, the first block defines a top-level window and the second an underlying frame container. We then define and place three widgets – a label, entry widget, and button – into a frame. Finally, we add a callback to respond when the button is clicked.

# 17.2 Interacting with Tcl

As the example above makes clear, using tcltk does not necessarily require knowing anything about the underlying Tk or Tcl workings, though it can be useful to have a rough sense of these technologies and how tcltk interfaces with them. As such, we give a quick overview.

Although both are scripting languages, the basic syntax of Tcl is unlike that of R. For example a simple string assignment would be made at tclsh, the Tcl shell with (using % as a prompt):

```
% set x {hello world}
hello world
```

Unlike R, in which braces are used to form blocks, this example shows how Tcl uses braces instead of quotes to group the words as a single string. The