# 16.6 Dockable widgets

QMainWindow supports window docking. There is a dock area for each of the four sides of the window (top, bottom, left, and right). If a widget is assigned to a dock area, the user may, by default, drag the widget between the docking areas. If multiple widgets are placed into the same area, they are grouped into a tabbed notebook. Dragging a docked widget to a location outside of a dock area will convert the widget into a top-level window.

For example, we could add an R-graphics device as a dockable widget. The first step is to wrap the widget in a QDockWidget:

```
library (qtui)
device <- QT ()
dock <- Qt$QDockWidget("Device 1")
dock$setWidget(device)
```

The string passed to the QDockWidget constructor is an optional label/title for the docked window.

By default, the dock widget is closable, movable and floatable. This is adjustable through the features property. For example, we could disable closing of the graphics device:

```
dock$features <- Qt$QDockWidget$DockWidgetMovable |
Qt$QDockWidget$DockWidgetFloatable
```

The allowedAreas property specifies the valid docking areas for a dock widget. By default, all are allowed.

After configuring the dock widget, we add it to the main window, in the left docking area:

```
main_window$addDockWidget(Qt$Qt$LeftDockWidgetArea, dock)
```

A second graphics device could be added with the first, on a separate page of a tabbed notebook:

```
device2 <- QT ()
dock2 <- Qt$QDockWidget("Device 2", device2)
main_window$addDockWidget(dock, dock2)
```

To make dock2 a top-level window instead, we could set the floating property to "TRUE":

```
dock2$floating <- TRUE
```