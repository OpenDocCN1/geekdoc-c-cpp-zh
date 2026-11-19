# 10.2 Regions and QDockWidgets

Any class that derives from QMainWindow has dock window regions, one on each of the four sides of the central widget, as shown in Figure 10.6. These regions are used for attaching secondary windows, also called dock windows, to the central widget.

![](bbox=[0.28, 0.24, 0.72, 0.44])

FIGURE 10.6 QMainWindow Regions

A QDockWidget can be thought of as an envelope for another widget. It has a title bar and a content area to contain the other widget. Depending on how its attributes are set, a QDockWidget can be undocked (so that it “floats”), resized, closed, dragged to a different location, or docked to the same or to a different dock widget by the end user. It’s okay to have several dockwidgets occupying the same dock region.

The QMainWindow correctly creates slidable QSplitters between the central widget and the QDockWidgets. The two principal QMainWindow functions for managing the dock widget regions are

+   1. setCentralWidget(QWidget*), which establishes the central widget
+   2. addDockWidget(Qt::DockWidgetAreas, QDockWidget*), which adds the given QDockWidget to the specified dock window region

Dock windows are important in integrated development environments because different tools or views are needed in different situations. Each dock window is a widget that can be “plugged” into the main window quite easily with the docking mechanism, as shown in Figure 10.7.