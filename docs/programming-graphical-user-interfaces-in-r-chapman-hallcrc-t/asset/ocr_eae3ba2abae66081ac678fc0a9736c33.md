# # RGtk2: Windows, Containers, and Dialogs

This chapter covers top-level windows, dialogs, and the container objects provided by GTK+.

# ## 7.1 Top-level windows

As we saw in our “Hello World” example, top-level windows are constructed by the `gtkWindow` constructor. This function has the argument `type` to specify the type of window to create. The default is a top-level window, which we will always use, as the alternative is for pop-ups, which are meant for internal use, e.g., for implementing menus. The second argument is `show`, which by default is `TRUE`, indicating that the window should be shown. If set to `FALSE`, the window, like other widgets, can later be shown by calling its `show` method. The `showAll` method will also show any child components. These can be reversed with `hide` and `hideAll`.

As with all objects, windows have several properties. The window title is stored in the title property. As usual, this property can be accessed via the “get” and “set” methods `getTitle` and `setTitle`, or using the `[` function. To illustrate, the following sets up a new window with a title.

```
window <- gtkWindow(show=FALSE)    # use default type
window$setTitle("Window title")    # set window title
window['title']                    # or use getTitle
```

```
[1] "Window title"
```

```
window$setDefaultSize(250,300)    # 250 wide, 300 high
window$show()                      # show window
```

**Window size** The initial size of the window can be set with the `setDefaultSize` method, as shown above, which takes a width and height argument specified in pixels. This specification allows the window to be resized but must be made before the window is drawn, as the window then falls under control of the window manager. The `setSizeRequest` method