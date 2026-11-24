Many applications have a central window that typically contains a menu bar, toolbar, an application-specific area, and a status bar at the bottom. This is known as an application window and is implemented by the QMainWindow widget. Although any widget in Qt might serve as a top-level window, QMainWindow has explicit support for a menu bar, toolbar and status bar, and also provides a framework for dockable windows.

To demonstrate the QMainWindow framework, we will create a simple spreadsheet application (Figure 16.1). First, we construct a QMainWindow object:

```
main_window <- Q$QMainWindow()
```

The region between the toolbar and status bar, known as the central widget, is completely defined by the application. We wish to display a spreadsheet, i.e., an editable table:

```
data(mtcars)
model <- qdataFrameModel(mtcars, editable = TRUE)
table_view <- Q$QTableView()
```

![](bbox=[0.15, 0.65, 0.85, 0.85])

Figure 16.1: An example of a GUI with menu, tool, and status bars, along with dockable windows, constructed using a QMainWindow instance.