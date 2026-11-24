```
gnome(some_arguments, handler = NULL, action = NULL,
container = NULL, ..., toolkit = guiToolkit())
```

where some_arguments varies depending on the object being made. We discuss now the common arguments.

In the example above, we can see that the gwindow constructor, for a top-level window, has two arguments passed in, an unnamed one for a window title and a value for the visible property, whereas the gpanedgroup constructor takes all the default arguments except for the parent container.

**The handler and action arguments** The handler and action arguments are used to pass in event handlers. We discuss those in Section 2.3.

**The container argument** A top-level window does not have a parent container, but the other GUI components do. In gWidgets, for the sake of portability, the parent container is passed to the widget constructor through the container argument, as it done in all the other constructors. This argument name can always be abbreviated cont. The ... arguments are used to pass layout information to the parent container. This nesting defines the GUI layout, a topic taken up in Chapter 3.

**The ... argument** Not only is the ... mechanism used to pass in arguments to the add method of the parent container, it may also used to pass in additional values to the constructor in the toolkit package. Some toolkits allow additional functionality beyond that specified in the basic API. Any documentation for these additional arguments appears in the toolkit package.

**The toolkit argument** The toolkit argument is usually not specified. It is there to allow the user to mix toolkits within the same R session, but in practice this can cause problems due to competing event loops. The default for the toolkit argument is to call guiToolkit. This function will check whether a toolkit has been specified, or if only one is available. If neither case is so, then a menu will be provided for the user to choose one. In our example we have called

```
options(guiToolkit = "RGtk2")
```

to explicitly set the toolkit.

**Side effects** The constructors produce one of three general types of widgets: