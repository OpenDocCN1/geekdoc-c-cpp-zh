
![](img/b954c997605e3b9e63bd4fa3699aae4a_294_0.png)

Figure 14.8: An example of QWebView holding an embedded widget within a web page.

## 14.9 QWebView widget

The QtWebKit module provides a Qt-based implementation of the cross-platform WebKit API. The standards support is comparable to that of other WebKit implementations like Safari and Chrome. This includes HTML version 5, JavaScript and SVG. The JavaScript engine, provided by the QtScript module, allows bridging JavaScript and R, which will not be discussed. The widget QWebView allows QtWebKit to render web pages in a GUI.

This is the basic usage:

```
webview <- Qt$QWebView()
webview$load(Qt$QUrl("http://www.r-project.org"))
```

A web browser typically provides feedback on the URL loading process. The signals loadStarted, loadProgress, and loadFinished are provided for this purpose. History information is stored in a QWebHistory object, retrieved by calling history on the web view. This could be used for implementing a "Back" button.

Embedding Qt widgets. A unique feature of QtWebKit is the ability to embed Qt widgets into a web page (Figure 14.8). This is one mechanism for constructing hybrid web/desktop applications. Widget embedding is implemented through the standard HTML "object" tag. We can register a plug-in, manifested as a QWidget, for a particular MIME type, specified through the "type" attribute of the "object" element.

For example, we might have the following simple HTML:

```
html <- readLines(out <- textConnection(""
<html xmlns="http://www.w3.org/1999/html">
<body>
<h1>Qt class browser embedded into a QWebView</h1>
Search for a class:<br/>
<object type="application/x-qt-class-browser" width="500"
        height="100"/>
</body>
</html>
")); close(out)
html <- paste(html, collapse = "\n")
```

For our plug-in, we use the class browser widget, constructed in Example 14.2. To provide the plug-in, we need to implement a custom QWebPluginFactory:

```
qsetClass("RPluginFactory", Qt$QWebPluginFactory)
```

The factory has two duties: describing its available plug-ins and creating a plug-in, in the form of a QWidget, for a given MIME type. The plugins method returns a list of plug-in descriptions:

```
qsetMethod("plugins", RPluginFactory, function () {
  plugin <- Qt$QWebPluginFactory$Plugin()
  plugin$setName("Class Browser")
  mimeType <- Qt$QWebPluginFactory$MimeType()
  mimeType$setName("application/x-qt-class-browser")
  plugin$setMimeTypes(list(mimeType))
  list(plugin)
})
```

Our factory provides a single plug-in, with a single MIME type that matches the type of the "object" element in the HTML. The create method constructs the actual QWidget corresponding to the plug-in:

```
qsetMethod("create", RPluginFactory,
  function(mime_type, url, arg_names, arg_vals) {
    if (mime_type == "application/x-qt-class-browser")
      class_browser
    else Qt$QWidget()
  })
```

If the MIME type does not match our plug-in, we simply return an empty widget.

Finally, we need to enable plug-ins, register our factory, and load the HTML:

```
globalSettings <- Qt$QWebSettings$globalSettings()
globalSettings$setAttribute(Qt$QWebSettings$PluginsEnabled,
  TRUE)
webview$page()$setPluginFactory(RPluginFactory())
webview$setHtml(html)
```

## 14.10 Embedding R graphics

The qtutils package includes a Qt-based graphics device, written by Deepayan Sarkar. We make a simple scatterplot:

```
library(qtutils)
qt.device <- Qt()
plot(mpg ~ hp, data = mtcars)
```

The "qtDevice" object may be shown directly or embedded within a GUI. For example, we might place it in a notebook of multiple plots:

```
notebook <- Qt$QTabWidget()
notebook$addTab(qt.device, "Plot 1")
print(notebook)
```

The device provides a context menu with actions for zooming, exporting and printing the plot. We can execute an action programmatically by extracting the action from "qtDevice" and activating it.

To increase performance at a slight cost of quality, we could direct the device to leverage hardware acceleration through OpenGL. This requires passing "opengl = TRUE" to the qt constructor:

```
qt_opengl_device <- Qt(opengl = TRUE)
```

Even without the help of OpenGL, the device is faster than most other graphics devices, in particular cairoDevice, due to the general efficiency of Qt graphics.

Internally, the device renders to a QGraphicsScene. Every primitive drawn by R becomes an object in the scene. Nothing is rasterized to pixels until the scene is displayed on the screen. This presents the interesting possibility of programmatically manipulating the graphical primitives after they have been plotted; however, this is beyond our scope. See Example 14.3 for a way to render the scene to an off-screen QPixmap for use as an icon.

## 14.11 Drag-and-drop

Some Qt widgets, such as those for editing text, natively support basic drag-and-drop activities. For other situations, it is necessary to program against the low-level drag-and-drop API presented here. A drag-and-drop event consists of several stages: the user selects the object that initiates the drag event, drags the object to a target, and finally drops the object on the target. For our example, we will enable the dragging of text from one label to another, following the Qt tutorial. Example 15.2 has a more realistic example.

### Initiating a drag

We begin by setting up a label to be a drag target:

```
qsetClass("DragLabel", QLabel,
    function(text = "", parent = NULL) {
        super(parent)
        setText(text)
        setAlignment(Qt$Qt$AlignCenter)
        setMinimumSize(200, 200)
    }
)
```

When a drag-and-drop sequence is initiated, the source, i.e., the widget receiving the mouse press event, needs to encode a chosen graphical object as MIME data. This might be as an image, text, or other data type. This occurs in the mousePressEvent of the source:

```
qsetMethod("mousePressEvent", DragLabel, function(event) {
    mime.data <- Qt$QMimeData()
    mime.data$setText(text)

    drag <- Qt$QDrag(this)
    drag$setMimeData(mime.data)

    drag$exec()
})
```

We store the text in a QMimeData and pass it to the QDrag object, which represents the drag operation. The drag object is given this as its parent, so that drag is not garbage collected when the handler returns. Finally, calling the exec method is necessary to initiate the drag. It is also possible to call setPixmap to set a pixmap to represent the object as it is being dragged to its target.

### Handling a drop

Implementing a label as a drop target is a bit more work, as we customize its appearance. Our basic constructor follows:

```
qsetClass("DropLabel", QLabel,
    function(text="", parent=NULL) {
        super(parent)
        setText(text)
        this$acceptDrops <- TRUE

        this$bgrole <- backgroundRole()
        this$alignment <- Qt$Qt$AlignCenter
        setMinimumSize(200, 200)
        this$autoFillBackground <- TRUE
        clear()
    }
)
```

The important step is to allow the widget to receive drops by setting acceptDrops to TRUE. The other settings ensure that the label fills a minimal amount of space and draws its background. The background role is preserved so that we can restore it later, after applying highlighting.

First, we define a couple of utility methods:

```
qsetMethod("clear", DropLabel, function() {
    setText(this$orig.text)
    setBackgroundRole(this$bgrole)
})
qsetMethod("setText", DropLabel, function(text) {
    this$orig.text <- text
    super("setText", text) # next method
})
```

The clear method is used to restore the label to an initial state. The background role is remembered in the constructor, and the setText override saves the original text.

When the user drags an object over our target, we need to verify that the data is of an acceptable type. This is implemented by the dragEnterEvent handler:

```
qsetMethod("dragEnterEvent", DropLabel, function(event) {
    mime_data <- event$mimeData()
    if (mime_data$hasImage() || mime_data$hasHtml() ||
        mime_data$hasText()) {
        super("setText", "Drop Text Here")
        setBackgroundRole(Qt$QPalette$Highlight)
        event$acceptProposedAction()
    }
})
```

If the data type is acceptable, we accept the event. This changes the mouse cursor, indicating that a drop is possible. A secondary role of this handler is to indicate that the target is receptive to drops; we highlight the background of the label and change the text. To undo the highlighting, we override the dragLeaveEvent method:

```
qsetMethod("dragLeaveEvent", DropLabel, function(event) {
    clear()
})
```
