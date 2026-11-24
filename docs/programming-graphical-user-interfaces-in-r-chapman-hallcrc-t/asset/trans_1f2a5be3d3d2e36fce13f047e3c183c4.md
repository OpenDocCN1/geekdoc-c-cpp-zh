

![](img/b954c997605e3b9e63bd4fa3699aae4a_268_0.png)

图 13.3: 一个示例，其中笔记本用于在 QWebView 实例中显示各种帮助页面。

```
options("browser" = function(url) openPage(url))
)
```

此类唯一的新方法是一个用于打开页面的方法。url 值由 R 的帮助系统生成。

```
setMethod("openPage", HelpBrowser, function(url) {
  tokens <- strsplit(url, "/")[[1]]
  tab_title <- sprintf("%s", tokens[length(tokens)-2],
                       tokens[length(tokens)])
  webview <- Qt$QWebView()
  webview$setUrl(Qt$QUrl(url))
  this$currentIndex <- addTab(webview, tab_title)
})
```

图 13.3 是通过以下调用创建的：

```
help_browser <- HelpBrowser()
help_browser$windowTitle <- "Help Browser example"
help_browser$show()
help_browser$raise()
##
options("help_type"="html")
help("mean")
help("boxplot")
```

通用小部件堆叠 有时，拥有一个一次只显示一个子小部件的小部件很有用，类似于 QTabWidget，但没有选项卡。无法隐藏 QTabWidget 的选项卡。相反，我们应该使用 QStackedWidget，它堆叠其子项，以便只有堆栈顶部的小部件可见。用户无法在子项之间切换；必须以编程方式完成。实际布局由 QStackedLayout 管理，如果只需要布局，则应直接使用它，例如，作为子布局。

## 13.8 滚动区域

有时小部件太大无法适应布局，因此必须部分显示。此时滚动条允许用户调整小部件的可见部分。经常变得太大的小部件包括表格、列表和文本编辑窗格。这些继承自 QAbstractScrollArea，因此无需用户特别关注即可原生提供滚动条。偶尔，我们面对的是缺乏此类支持的小部件，因此需要显式地将小部件嵌入 QScrollArea。这在显示图形和图像时经常发生。为了演示，我们将创建一个简单的可缩放图像查看器。用户可以放大和缩小，并使用滚动条在图像上平移。首先，我们将图像放在标签中并将其添加到标签区域：

```
image <- Qt$QLabel()
image$pixmap <- Qt$QPixmap("someimage.png")
scroll_area <- Qt$QScrollArea()
scroll_area$setWidget(image)
```

接下来，我们定义一个用于放大图像的函数：

```
zoomImage <- function(x = 2.0) {
    image$resize(x * image$pixmap$size())
    updateScrollBar <- function(sb) {
        sb$value <- x * sb$value + (x - 1) * sb$pageStep / 2
    }
    updateScrollBar(scroll_area$horizontalScrollBar())
    updateScrollBar(scroll_area$verticalScrollBar())
}
```

值得注意的是，我们使用 * 函数缩放像素图的大小，qtbase 将其转发到 QSize 对象上的相应方法。更新滚动条也有些棘手，因为它们的值对应于左上角，而我们希望保持中心点不变。我们将调用 zoomImage 函数的接口留给感兴趣的读者作为练习。

滚动区域的几何特征是，在滚动条末端之间的角落有一个空白空间。要在角落放置小部件，请将其传递给 setCornerWidget 方法。

## 13.9 分割窗口

QSplitter 是一个分割窗格小部件，一个在其子项之间拆分空间的容器，带有可拖动的分隔符以调整空间分配的平衡。

与 GTK+ 中的 GtkPaned 不同，子窗格的数量没有限制。我们使用 addWidget 添加三个：

```
splitter <- Q$QSplitter()
splitter$addWidget(Q$QLabel("One"))
splitter$addWidget(Q$QLabel("Two"))
splitter$addWidget(Q$QLabel("Three"))
```

方向可以通过 setOrientation 动态调整。

```
splitter$setOrientation(Qt$Qt$Vertical)
```

除了使用鼠标调整空间分配外，我们还可以通过 setSizes 方法以编程方式调整大小：

```
splitter$setSizes(c(100L, 200L, 300L))
```

如果需要，我们可以连接到 splitterMoved 信号。回调接收移动的句柄位置及其索引。

本章介绍了 Qt 提供的一些基本对话框和小部件。连同布局，这些构成了大多数用户界面的基础。下一章将介绍通常充当独立数据模型视图的更复杂的小部件。

## 14.1 对话框

Qt 实现了常规的高级对话框，包括用于打印、选择文件、选择颜色以及最有用的向用户发送简单消息和输入请求的对话框。我们首先介绍消息和输入对话框。随后讨论 Qt 中用于实现自定义对话框和向导的基础架构。最后，我们简要介绍一些其余的高级对话框，例如文件选择器。

### 消息对话框

Qt 中的所有对话框都派生自 QDialog。消息对话框 QMessageBox 向用户传达文本消息。对话框底部有一组按钮，每个按钮代表一种可能的响应。通常，消息类型由图标指示。如果有额外详细信息，对话框提供让用户查看它们的选项。

Qt 提供两种创建消息框的方式（图 14.1）。最简单的方法是调用静态便捷方法来发布常见类型的消息，包括警告和简单问题。稍后描述的替代方法涉及多个步骤，以牺牲便利性为代价提供更多控制。这里我们采用简单路径来呈现警告对话框：

```
response <- Qt$QMessageBox$warning(parent = NULL,
title = "Warning!", text = "Warning message...")
```

此调用将阻塞程序流程，直到用户响应，并返回被单击按钮的标准标识符。每种按钮类型对应一种固定的响应类型。标准按钮/响应代码列在 QMessageBox::StandardButton 枚举中。在此例中，只有一个按钮，"QMessageBox$Ok"。该对话框是模态的，这意味着用户在响应之前无法与“父”窗口交互。如果父项为 NULL，如本例所示，则所有窗口的输入都被阻塞。指定父项会自动将对话框定位在其父项附近，如果父项被销毁，对话框也会被销毁。其他参数指定可用的按钮/响应和默认响应。我们依赖于这些的默认值。

![](img/b954c997605e3b9e63bd4fa3699aae4a_272_0.png)

图 14.1: 消息对话框。左侧使用便捷静态方法创建，右侧使用 QMessageBox 方法创建，包含更多细节。

为了更好地控制对话框的外观和行为，我们可以采取更循序渐进的路径。这里，我们构建一个 QMessageBox 实例。在构建时可以指定多个属性。以下是构建警告对话框的示例：

```
dialog <- Qt$QMessageBox(icon = Qt$QMessageBox$Warning,
         title = "Warning",
         text = "Warning text...",
         buttons = Qt$QMessageBox$Ok,
         parent = NULL)
```

此调用引入了 icon 属性，它是 QMessageBox::Icon 枚举中的代码，用于标识标准的可主题化图标。图标还暗示消息类型，就像按钮暗示响应类型一样。我们还需要使用 "buttons" 参数指定可能的响应。

我们的对话框已经足够完整可以显示。但是，我们有机会指定更多属性。其中最有用的两个是 informativeText 和 detailedText：

```
dialog$informativeText <- "Less important warning information"
```

```
dialog$detailedText <- "Extra details most do not care to see"
```

两者都提供逐级详细的额外文本信息。informativeText 将呈现为相对于实际消息文本的次要内容。要显示 detailedText，用户需要与对话框中的控件交互。一个示例是警告的堆栈跟踪。

指定所需属性后，将显示对话框。显示对话框的方法取决于对话框是否应为模态。模态对话框使用 exec 方法显示。

```
dialog$exec() # returns response code
```

[1] 1024

正如其名称所暗示的，exec 执行一个循环，将阻塞直到用户响应。与静态便捷方法一样，返回值指示按钮/响应。

要呈现非模态对话框，我们首先需要注册响应监听器，因为响应将异步到达：

```
qconnect(dialog, "finished", function(response) {
 dialog$close()
})
```

有几个信号指示用户响应，包括 "finished"、"accepted" 和 "rejected"。最通用的是 "finished"，它将按钮/响应代码作为其唯一参数传递。

最后，我们使用以下命令显示、提升和激活对话框：

```
dialog$show()
dialog$raise()
dialog$activateWindow()
```

模态对话框可以是窗口模态（Qt$Qt$WindowModal），其中对话框阻止对其祖先窗口的所有访问，或应用程序模态（Qt$Qt$ApplicationModal），默认值，其中所有窗口都被阻塞。要指定模态类型，请调用 setWindowModality。

总结一下，我们展示一个支持多个响应的通用消息框：

```
dialog <- Qt$QMessageBox()
dialog$windowTitle <- "[This space for rent]"
dialog$text <- "This is the main text"
dialog$informativeText <- "This should give extra info"
dialog$detailedText <- "And this provides\neven more detail"
dialog$icon <- Qt$QMessageBox$Critical
dialog$standardButtons <- Qt$StandardButtons$Cancel - Qt$QMessageBox$Ok
## 'Cancel' instead of 'OK' is the default
```

