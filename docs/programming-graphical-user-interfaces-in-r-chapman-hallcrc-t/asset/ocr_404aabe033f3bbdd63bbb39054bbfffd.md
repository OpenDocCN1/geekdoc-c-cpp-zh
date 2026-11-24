The full API for GTK+ is quite large, and complete documentation of it is beyond our scope. However, the GTK+ documentation is algorithmically converted into the R help format during the generation of RGtk2. This allows the programmer to refer to the appropriate documentation within an R session without having to consult a web page, such as http://library.gnome.org/devel/gtk/stable/, which lists the C API of the stable version of GTK+.

In this chapter, we give an overview of how RGtk2 maps the GTK+ API, including its classes, constructors, methods, properties, signals, and enumerations, to an R-level API that is relatively familiar to, and convenient for, an R user.

# ## 6.1 Synopsis of the RGtk2 API

Constructing a GUI with RGtk2 generally proceeds by constructing a widget and then configuring it by calling methods and setting properties. Handlers are connected to signals, and the widget is combined with other widgets to form the GUI. For example:

```
button <- gtkButton("Click Me")
button["image"] <- gtkImage(stock = "gtk-apply",
size = "button")
gSignalConnect(button, "clicked", function(button) {
message("Hello World!")
})
##
window <- gtkWindow(show = FALSE)
window$add(button)
window$showAll()
```

Once one understands the syntax and themes of the above example, it is only a matter of reading through the proceeding chapters and the documentation to discover all of the widgets and their features. The rest of this chapter will explain these basic components of the API.

# ## 6.2 Objects and classes

In any toolkit, all widget types have functionality in common. For example, they are all drawn on the screen in a consistent style. They can be hidden and shown again. To formalize this relationship and to simplify implementation by sharing code between widget, GTK+, like many other toolkits, defines an inheritance hierarchy for its widget types. In the parlance of object-oriented programming, each type is represented by a class.

For specifying the hierarchy, GTK+ relies on GObject, a C library that implements a class-based, single-inheritance, object-oriented system. A GOb-