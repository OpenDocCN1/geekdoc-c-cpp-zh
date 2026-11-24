# ## 14.10 Embedding R graphics

The qtutils package includes a Qt-based graphics device, written by Deepayan Sarkar. We make a simple scatterplot:

```
library(qtutils)
qt.device <- Qt()
plot(mpg ~ hp, data = mtcars)
```

The "qtDevice" object may be shown directly or embedded within a GUI. For example, we might place it in a notebook of multiple plots:

```
notebook <- Qt$QTabWidget()
notebook$addTab(qt_device, "Plot 1")
print(notebook)
```

The device provides a context menu with actions for zooming, exporting and printing the plot. We can execute an action programmatically by extracting the action from "qtDevice" and activating it.

To increase performance at a slight cost of quality, we could direct the device to leverage hardware acceleration through OpenGL. This requires passing "opengl = TRUE" to the qt constructor:

```
qt_opengl_device <- Qt(opengl = TRUE)
```

Even without the help of OpenGL, the device is faster than most other graphics devices, in particular cairoDevice, due to the general efficiency of Qt graphics.

Internally, the device renders to a QGraphicsScene. Every primitive drawn by R becomes an object in the scene. Nothing is rasterized to pixels until the scene is displayed on the screen. This presents the interesting possibility of programmatically manipulating the graphical primitives after they have been plotted; however, this is beyond our scope. See Example 14.3 for a way to render the scene to an off-screen QPixmap for use as an icon.

# ## 14.11 Drag-and-drop

Some Qt widgets, such as those for editing text, natively support basic drag-and-drop activities. For other situations, it is necessary to program against the low-level drag-and-drop API presented here. A drag-and-drop event consists of several stages: the user selects the object that initiates the drag event, drags the object to a target, and finally drops the object on the target. For our example, we will enable the dragging of text from one label to another, following the Qt tutorial. Example 15.2 has a more realistic example.