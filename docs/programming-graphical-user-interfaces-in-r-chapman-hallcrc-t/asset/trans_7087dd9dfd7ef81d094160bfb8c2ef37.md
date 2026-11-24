

![](img/b954c997605e3b9e63bd4fa3699aae4a_40_0.png)

图 2.1: gWidgets 包可与不同的操作系统和不同的 GUI 工具包协同工作。这显示，使用 RGtk2、tcltk、qtbase 包为某个工具包编写的相同代码。此外，gWidgetsWWW 包用于右下角的图形。

hard drive for files matching a user-specified pattern.1 The first line loads the package; the others will be described in the following.

```
require(gWidgets)
options(guiToolkit="RGtk2")
##
window <- gwindow("File search", visible=FALSE)
paned <- gpanedgroup(cont = window)
## label and file selection widget
group <- ggroup(cont = paned, horizontal = FALSE)
glabel("Search for: filename.", cont = group, anchor=c(-1,0))
txt_pattern <- gedit("", initial.msg = "Possibly wildcards",
                     cont = group)
##
glabel("Search in:", cont = group, anchor = c(-1,0))
start_dir <- gfilebrowse(text = "Select a directory ...",
                         quote = FALSE,
## A button to initiate the search
type = "selectdir", cont = group)
search_button <- gbutton("Search", cont = group)
addSpring(group)

## Area for output
frame <- gframe("Output:", cont = paned, horizontal = FALSE)
search_results <- gtext("", cont = frame, expand = TRUE)
size(search_results) <- c(350, 200)

## add interactivity
addHandlerChanged(search_button, handler = function(h,...) {
  pattern <- glob2rx(svalue(txt_pattern))
  file_names <- dir(svalue(start_dir), pattern,
                    recursive = TRUE)
  if(length(file_names)) {
    svalue(search_results) <- file_names
  } else
    galert("No matching files found", parent = window)
})

## display GUI
visible(window) <- TRUE
```

1Many thanks to Richie Cotton for suggesting this example and its follow-up in Example 4.5.

![](img/b954c997605e3b9e63bd4fa3699aae4a_41_0.png)

图 2.2: 用于查找匹配模式文件的简单 GUI。此 GUI 使用分组窗格将搜索控件与结果分开。

This example shows several different widgets being used to construct a GUI, as seen in Figure 2.2. For example, on the left is a text-entry widget (gedit), a directory-browsing widget (gfilebrowse) and a button (gbutton). On the right is a multiline text widget (gtext) in a framed container (gframe).

## 2.1 构造函数

The widgets are all produced by calling the appropriate constructor. In the gwidgets API most of these constructors have the following basic form:

```
gnome(some_arguments, handler = NULL, action = NULL,
container = NULL, ..., toolkit = guiToolkit())
```

where some_arguments varies depending on the object being made. We discuss now the common arguments.

In the example above, we can see that the gwindow constructor, for a top-level window, has two arguments passed in, an unnamed one for a window title and a value for the visible property, whereas the gpanedgroup constructor takes all the default arguments except for the parent container.

**The handler and action arguments** The handler and action arguments are used to pass in event handlers. We discuss those in Section 2.3.

**The container argument** A top-level window does not have a parent container, but the other GUI components do. In gWidgets, for the sake of portability, the parent container is passed to the widget constructor through the container argument, as is done in all the other constructors. This argument name can always be abbreviated cont. The ... arguments are used to pass layout information to the parent container. This nesting defines the GUI layout, a topic taken up in Chapter 3.

**The ... argument** Not only is the ... mechanism used to pass in arguments to the add method of the parent container, it may also used to pass in additional values to the constructor in the toolkit package. Some toolkits allow additional functionality beyond that specified in the basic API. Any documentation for these additional arguments appears in the toolkit package.

**The toolkit argument** The toolkit argument is usually not specified. It is there to allow the user to mix toolkits within the same R session, but in practice this can cause problems due to competing event loops. The default for the toolkit argument is to call guiToolkit. This function will check whether a toolkit has been specified, or if only one is available. If neither case is so, then a menu will be provided for the user to choose one. In our example we have called

```
options(guiToolkit = "RGtk2")
```

to explicitly set the toolkit.

**Side effects** The constructors produce one of three general types of widgets:

- Containers: such as the top-level window window, the panned group panned, or the frame frame (Table 3.1)
- Components: such as the unnamed labels the edit area txt_pattern, or the button search_button (Tables 4.1 and 5.1)
- Dialogs: such as galert and gfilebrowse (Table 2.4)

## 2.2 方法

In addition to creating a GUI object, most gWidgets constructors also return a useful R object. This is an S4 object of a certain class, containing two components: toolkit and widget. (Modal dialogs do not return an object, as the dialog will be destroyed before the constructor returns. Instead, their constructors return values reflecting the user response to the dialog.)

GUI objects have a state determined by one or more of their properties. In gWidgets, many properties are set at the time of construction. However, there are also several methods to adjust these properties for gWidgets objects.

Depending on the class of the object, the gWidgets package provides methods for the familiar S3 generics [, [<-, dim, length, names, names<-, dimnames, dimnames<- and update.

In our example, we see two cases of the use of generic methods defined by gWidgets. The call

```
svalue(txt_pattern)
```

demonstrates the most used new generic svalue, that is used to get the main property of the widget. For the object txt_pattern, the main property is the text, for the button and label widgets this property is the label. The svalue<- assignment method is used to set this property programmatically. We see the call

```
svalue(search_results) <- file_names
```

to update the text for the multi-line text widget search_results.

For the selection widgets (of which there are none in our example), there is a natural mapping between vectors or data frames, and the data to be selected. In this case, the user may want the value selected or the index of the selected value. The index=TRUE argument of svalue may be specified to refer to values by their index.

For these selection widgets the familiar [ and [< methods refer to the underlying data to be selected from.

2 We are a bit imprecise about the term “method” here. The gWidgets methods call further methods in the underlying toolkit interface, which we think of as a single method call. An actual S4 object has a slot for the toolkit and the widget created by the toolkit interface to dispatch on.

```
visible(window) <- TRUE
```

sets the visibility property of the top-level window. In our example, the gwindow constructor passed visible=FALSE to suppress an initial drawing, making this call to visible<- necessary to show the GUI. The visible<- generic has different interpretations for the various widgets.

Some other methods to adjust the widget's underlying properties are font<-, to adjust a font of an object; size and size<- to query and set the size of a widget; and enabled<-, to adjust whether a widget is sensitive to user input.

## 底层工具包小部件

The gWidgets API provides just a handful of generic functions for manipulating an object's properties compared to the number of methods typically provided by a GUI toolkit for a similar object. Although this simplicity makes gWidgets easier to work with, one may wish to access the underlying toolkit object to take advantage of a richer API. In most cases, the getToolkitWidget will provide that object. For convenience, the method $ is implemented to call a method on the underlying toolkit widget, and the methods [[]] and [<– are implemented to inspect and set properties of the underlying widget. We will not illustrate here though, as we try to stay toolkit-agnostic in our examples.

## 2.3 事件处理程序

In our example, the search button is created with:

```
search_button <- gbutton("Search", cont = group)
```

However, without doing more work, this button will not initiate an action. For that we need to add an event handler, or callback, to be called when an event occurs. For our example, our event is a button click, and the action we want consists of several steps: turning our pattern into a regular expression, searching for the specified pattern, and presenting the results. In our example, this is done through:

```
addHandlerChanged(search_button, handler = function(h,...) {
pattern <- glob2rx(svalue(txt_pattern))
file_names <- dir(start_dir, pattern, recursive=TRUE)
if(length(file_names))
svalue(search_results) <- file_names
else
galert("No matching files found", parent = window)
})
```

Callbacks in gWidgets have a common signature (h,...). The first argument is a list with components obj, to pass in the receiver of the event

