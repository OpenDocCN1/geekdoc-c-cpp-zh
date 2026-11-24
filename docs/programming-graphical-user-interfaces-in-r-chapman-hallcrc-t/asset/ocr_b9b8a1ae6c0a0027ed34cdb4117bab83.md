# Transient windows

New windows may be stand-alone top-level windows or may be associated with some other window. For example, a dialog is usually associated with the primary document window. The setTransient-For method specifies the window with which a transient (dialog) window is associated. This hints to the window manager that the transient window should be kept on top of its parent. The position relative to the parent window can be specified with setPosition, which takes a value from the GtkWindowPosition enumeration. Optionally, a dialog can be set to be destroyed with its parent. For example:

```
## create a window and a dialog window
window <- gtkWindow(show = FALSE)
window$setTitle("Top level window")
##
##
dialog <- gtkWindow(show = FALSE)
dialog$setTitle("dialog window")
dialog$setTransientFor(window)
dialog$setPosition("center-on-parent")
dialog$setDestroyWithParent(TRUE)
window$show()
dialog$show()
```

The above code produces a non-modal dialog window from scratch. Due to its transient nature, it can hide parts of the top-level window, but, unlike a modal dialog, it does not prevent that window from receiving events. GTK+ provides a number of convenient high-level dialogs, discussed in Section 7.3, that support modal operation.

# 7.2. Layout containers

Once a top-level window is constructed, it remains to fill the window with the controls that will constitute our GUI. As these controls are graphical, they must occupy a specific region on the screen. The region could be specified as a fixed rectangle. However, as a user interface, a GUI is dynamic and interactive. The size constraints of widgets will change, and the window will be resized. The programmer can ill afford to manage a dynamic layout explicitly. Thus, GTK+ implements automatic layout in the form of container widgets.

# Basics

In GTK+, the widget hierarchy is built when children are added to a parent container. In this example, a window is made the parent of a label:

```
window <- gtkWindow(show=FALSE)
window$setTitle("Hello World")
```