
tkbind another time will replace the callback. To remove a callback, simply assign a new callback that does nothing.⁶

## Percent substitutions

We cannot pass arbitrary user data to a callback; rather, such values must be found through R's usual scoping rules. However, Tk provides a mechanism called percent substitution to pass information about the event to callbacks bound to the event. The basic idea is that in the Tcl callback, expressions of the type %X, for different characters X, will be replaced by values coming from the event. In tcltk, if the callback function has an argument X, then that variable will correspond to the value specified by %X. The complete list of substitutions is in the bind manual page. Some useful ones are x and X to specify the relative or absolute x-position of a mouse click (the difference can be found through the rootx property of a widget), y and Y for the y-position, k and K for the keycode (ASCII) and key symbol of a <KeyPress> event, and W to refer to the ID of the widget that signaled the event the callback is bound to.

The following trivial example illustrates the steps, whereas Example 17.1 will put these to use.

```
window <- tktoplevel()
button <-
  ttkbutton(window, text = "Click me for the x,y position")
tkpack(button)
tkbind(button, "<ButtonPress-1>", function(w, x, y, X, Y) {
  print(w)      # an ID
  print(c(x, X)) # character class
  print(c(y, Y))
})
```

## The after command

The Tcl command after will execute a command after a certain delay (specified in milliseconds as an integer) while not interrupting the control flow while it waits for its delay. The function is called in a manner like this:

```
ID <- tcl("after", 1000, function() print("1 second passed"))
```

The ID returned by after may be used to cancel the command before it executes. To execute a command repeatedly can be done along the lines of:

```
after_ID <- ""
some_flag <- TRUE
```

This event handling can prevent us from being able to port some Tk code into tcltk. In those cases, we can consider sourcing in Tcl code directly.

```
repeat_call <- function(ms = 100, f) {
after_ID <- tcl("after", ms, function() {
if(someFlag) {
f()
after_ID <<- repeat_call(ms, f)
} else {
tcl("after", "cancel", after_ID)
}
})
}
repeat_call(2000, function() {
print("Running. Set someFlag <- FALSE to stop.")
})
```

## Example 17.1: Drag-and-drop

This relatively involved example shows several different uses of the event framework to implement drag and drop behavior between two widgets. It can certainly be skipped on first reading.

In tcltk much more work is involved with drag and drop, than with Rgtk2 and gqbase, as there is no provided framework.

Here we go through the steps needed to make one widget a drop source and the other a drop target. The basic idea is that when a value is being dragged, virtual events are generated for the widget the cursor is over. If that widget has callbacks listening to these events, then the drag and drop can be processed.

To begin, we create a simple GUI to hold three widgets. We use buttons for drag and drop, but only for convenience. Other widgets would be used in a real application.

```
window <- tktoplevel()
b_drag <- tkbutton(window, text = "Drag me")
b_drop <- tkbutton(window, text = "Drop here")
tkpack(b_drag)
tkpack(tklabel(window, text = "Drag over me"))
tkpack(b_drop)
```

Before beginning, we define three global variables that can be shared among drop sources to keep track of the drag and drop state.

```
.dragging <- FALSE # currently dragging?
.drag_value <- "" # value to transfer
.last_widget_id <- "" # last widget dragged over
```

To set up a drag source, we bind to three events: a mouse-button press, mouse motion, and a button release. For the button press, we set the values of the three global variables.

7 The idea for the example code originated with http://wiki.tcl.tk/416

```
tkbind(b_drag, "<ButtonPress-1>", function(W) {
    .dragging <<- TRUE
    .drag_value <<- as.character(tkcget(W, text = NULL))
    .last_widget_id <<- as.character(W)
})
```

This initiates the dragging immediately. A more common strategy is to record the position of the mouse click and then initiate the dragging after a certain minimal movement is detected.

For mouse motion, we do several things. First we set the cursor to indicate a drag operation. The choice of cursor is a bit outdated. The comment refers to a web page showing how we can put in a custom cursor from an xbm file, but this doesn't work for all platforms (e.g., OS X and Aqua). After setting the cursor, we find the ID of the widget the cursor is hovering over. We use tkwinfo to find the widget containing the x and y-coordinates of the cursor position. We then generate the <<DragOver>> virtual event for this widget, and if this widget is different from the previous “last widget,” we generate the <<DragLeave>> virtual event.

```
tkbind(window, "<B1-Motion>", function(W, X, Y) {
    if(! .dragging) return()
    ## see cursor help page in API for more options
    ## For custom cursors cf. http://wiki.tcl.tk/8674.
    tkconfigure(W, cursor = "coffee_mug") # set cursor
    win <- tkwinfo("containing", X, Y) # widget mouse is over
    if(as.logical(tkwinfo("exists", win))) # does widget exist?
        tkevent.generate(win, "<<DragOver>>")
    ## generate drag leave if we left last widget
    if(as.logical(tkwinfo("exists", win)) &&
        nchar(as.character(win)) > 0 &&
        length(.last_widget_id) > 0) { # if not character(0)
        if(as.character(win) != .last_widget_id)
            tkevent.generate(.last_widget_id, "<<DragLeave>>")
    }
    .last_widget_id <<- as.character(win)
})
```

Finally, if the button is released, we generate the <<DragLeave>> and, most importantly, <<DragDrop>> virtual events for the widget we are over.

```
tkbind(b_drag, "<ButtonRelease-1>", function(W, X, Y) {
    if(! .dragging) return()
    w <- tkwinfo("containing", X, Y)
    if(as.logical(tkwinfo("exists", w))) {
        tkevent.generate(w, "<<DragLeave>>")
        tkevent.generate(w, "<<DragDrop>>")
        tkconfigure(w, cursor = "")
    }
    .dragging <- FALSE
    .last_widget_id <- ""
})
```

To set up a drop target, we bind callbacks for the virtual events generated above to the widget. For the <<DragOver>> event we make the widget active, so that it appears ready to receive a drag value.

```
tkbind(b_drop, "<<DragOver>>", function(W) {
  if (.dragging) {
    tcl(W, "state", "active")
  }
})
```

If the drag event leaves the widget without dropping, we change the state back to not active.

```
tkbind(b_drop, "<<DragLeave>>", function(W) {
  if (.dragging) {
    tkconfigure(w, cursor = "")
    tcl(W, "state", "!active")
  }
})
```

Finally, if the <<DragDrop>> virtual event occurs, we set the widget value to that stored in the global variable .drag_value.

```
tkbind(b_drop, "<<DragDrop>>", function(W) {
  tkconfigure(W, text = .drag_value)
  .drag_value <- ""
})
```

## 18.1 Top-level windows

Top-level windows are created through the tk toplevel constructor. Basic options include the ability to specify the preferred width and height and to specify a menu bar through the menu argument. (Menus will be covered in Section 20.3.)

Other properties can be queried and set through the Tk command wm. This command has several subcommands, leading to tcltk functions with names such as tkwm.title, the function used to set the window title. For all such functions, either the top-level window object, or its ID must be the first argument. In this case, the new title is the second.

### Suppressing the initial drawing

When a top-level window is constructed there is no option for it not to be shown. However, we can use the tclServiceMode function to suspend/resume drawing of any widget through Tk. This function takes a logical value indicating that the updating of widgets should be suspended. We can set the value to FALSE, initiate the widgets, then set to TRUE to display the widgets. To iconify an already drawn window can be done through the tkwm.withdraw function and reversed with the tkwm.deiconify function. Either of these can be useful in the construction of complicated GUIs, as the drawing of the widgets can seem slow. (The same can be done through the tkwm.state function with an option of "withdraw" or "normal".)

### Window sizing

The preferred size of a top-level window can be configured through the width and height arguments of the constructor. Negative values mean the window will not request any size. The absolute size and position of a top-level window in pixels can be queried or specified through the tkwm.geometry function. The geometry is specified as a string, as was described for tkwinfo in Section 17.3. If this string is empty, then the window will resize to accommodate its child components.
