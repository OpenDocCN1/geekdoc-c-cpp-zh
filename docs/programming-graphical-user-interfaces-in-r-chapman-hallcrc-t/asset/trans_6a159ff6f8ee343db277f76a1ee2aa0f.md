

惯例，我们添加了一个框架，以便尊重任何主题。

如果父窗口非空且可见，则对话框会设置为相对于父窗口的临时窗口。父窗口不必是顶级窗口，因此使用 tkwinfo 来查找父窗口的顶级窗口。对于 Mac OS X，我们使用 notify 属性使 dock 图标跳动，直到鼠标进入窗口区域。

```
if (is.null(parent)) {
parent_window <- tkwinfo("toplevel", parent)
if (as.logical(tkwinfo("viewable", parent_window))) {
tkwm.transient(window, parent)
## have fun with OS X
if (as.character(tcl("tk", "windowingsystem")) == "aqua") {
tcl("wm", "attributes", parent_window, notify = TRUE)
tkbind(parent_window, "<Enter>", function()
tcl("wm", "attributes", parent_window,
notify = FALSE)) # stop bounce
}
}
}
```

我们将为对话框使用标准布局，左侧放置图标，中间是消息，右侧是按钮。我们将图标打包到框架的左侧，

```
label <- tklabel(frame, image = "::img::tclLogo", padding=5)
tkpack(label, side = "left")
```

将使用嵌套框架来布局消息区域和按钮区域。由于 tkpack 的默认行为是从上到下打包，因此未指定 side 参数。

```
frame_1 <- tkframe(frame)
tkpack(frame_1, expand = TRUE, fill = "both")
#
m <- tklabel(frame_1, text = message)
tkpack(m, expand = TRUE, fill = "both")
```

按钮有自己的框架，因为它们是水平排列的。

```
frame_2 <- tkframe(frame_1)
tkpack(frame_2)
```

"OK" 按钮的回调函数会打印一条消息，然后销毁窗口。

```
ok_callback <- function() {
print("That's great")
tkdestroy(window)
}
ok_button <- tkbutton(frame_2, text = "OK",
command = ok_callback)
```

```
cancel_button <- ttkbutton(frame_2, text = "Cancel",
 command = function() tkdestroy(window))
#
tkpack(ok_button, side = "left", padx = 12) # give some space
tkpack(cancel_button)
```

由于两个按钮的交互行为一致，我们将绑定到 TButton 类，而不是分别绑定到每个按钮。第一个绑定会在按下回车键时调用按钮命令；后两个绑定会在焦点位于按钮上时高亮显示该按钮。

```
tkbind("TButton", "<Return>", function(W) tcl(W, "invoke"))
tkbind("TButton", "<FocusIn>", function(W)
tcl(W, "state", "active"))
tkbind("TButton", "<FocusOut>", function(W)
tcl(W, "state", "!active"))
```

现在我们将对话框从隐藏状态恢复，固定其大小，并将初始焦点设置在 "OK" 按钮上。

```
tkwm.state(window, "normal")
tkwm.resizable(window, FALSE, FALSE)
tkfocus(ok_button)
```

## 网格

tkgrid 几何管理器用于在行和列中对齐子部件。在最简单的用法中，像这样的命令

```
tkgrid(child1, child2, ..., childn)
```

将把 n 个子部件放置在新行中，列从 1 到 n。如果需要，可以通过 row 和 column 选项指定特定的行和列。行和列的计数从 0 开始。可以通过 rowspan 和 colspan 选项使用 2 或更大的整数来指定跨多行和多列。这些选项及其他选项可以通过 tkgrid.configure 函数进行调整。

### tkgrid.rowconfigure 和 tkgrid.columnconfigure 命令

当受管理的容器大小调整时，网格管理器会查询分配给每行和每列的权重，以确定如何分配额外空间。分配基于比例，而非指定的大小。权重通过 tkgrid.rowconfigure 和 tkgrid.columnconfigure 函数的 weight 选项进行配置。权重是 0 到 1 之间的值。如果只有两行，第一行权重为 1/2，第二行权重为 1，那么第二行分配的额外空间是第一行的两倍。还必须指定特定的行或列。同样，行和列的引用是从 0 开始，而不是

![](img/b954c997605e3b9e63bd4fa3699aae4a_385_0.png)

常见的 R 风格的 1。要为第一行指定权重 1，可以使用如下命令：

```
tkgrid.rowconfigure(parent, 0, weight = 1)
```

### sticky 选项

tkpack 命令具有 anchor、expand 和 fill 选项，用于控制当可用空间超过子部件请求时的行为。tkgrid 的 sticky 选项结合了这些功能。其值是指南针点 "n"、"e"、"w" 和 "s" 的组合。指定 "ns" 会使子部件“粘附”在提供的空洞的顶部和底部，类似于 tkpack 的 fill="y" 选项。值为 "news" 会使子部件向所有方向扩展，类似于 expand=TRUE, fill="both"。

### 内边距

与 tkpack 类似，tkgrid 具有 ipadx、ipady、padx 和 pady 选项，用于在子部件周围提供内部和外部空间。

### 大小

函数 tkgrid.size 将返回由网格管理的指定父容器的列数和行数。在尝试通过 row 和 column 选项定位子部件时，这可能很有用。

### 移除

要从父容器中移除子部件，可以使用 tkgrid.forget 函数，并将子部件对象作为其参数。

## 示例 18.5：使用 tkgrid 创建工具栏

Tk 没有工具栏部件。这里我们使用 tkgrid 来展示如何以不受大小调整影响的方式将工具栏添加到顶级窗口。我们首先将一个框架打包到顶级窗口中。

```
window <- tkToplevel(); tkwm.title(window, "Toolbar example")
frame <- tkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
```

我们的示例有两个主要容器：一个用于容纳工具栏按钮，另一个用于容纳主内容。

```
tool_bar_frame <- tkframe(frame, padding = 0)
content_frame <- tkframe(frame, padding = 4)
```

tkgrid 几何管理器用于将工具栏放置在顶部，内容框架放置在下方。sticky 和权重的选择确保如果窗口大小调整，工具栏不会垂直调整大小。

```
tkgrid(tool_bar_frame, row = 0, column = 0, sticky = "we")
tkgrid(content_frame, row = 1, column = 0, sticky = "news")
tkgrid.rowconfigure(frame, 0, weight = 0)
tkgrid.rowconfigure(frame, 1, weight = 1)
tkgrid.columnconfigure(frame, 0, weight = 1)
#
txt <- "Lorem ipsum dolor sit amet... # sample text
tkpack(ttklabel(content_frame, text = txt))
```

现在要向工具栏添加一些按钮。我们首先展示如何为按钮创建一个新样式（ToolBar.TButton），稍微修改主题按钮以设置字体和内边距，并在操作系统允许的情况下消除边框。

```
tcl("ttk::style", "configure", "Toolbar.TButton",
    font = "helvetica 12", padding = 0, borderwidth = 0)
```

这个 make_icon 函数从 gWidgets 包中查找存储图标并将其添加到按钮。

```
make_icon <- function(parent, stock_name, command = NULL) {
  icon_file <- system.file("images",
    paste(stock_name,".gif",sep = "."),
    package = "gWidgets")
  if(nchar(icon_file) == 0) {
    b <- ttkbutton(parent, text = stock_name, width = 6)
  } else {
    icon_name <- paste(":img::",stock_name, sep = "")
    tkimage.create("photo", icon_name, file = icon_file)
    b <- ttkbutton(parent, image = icon_name,
      style = "Toolbar.TButton", text=stock_name,
      compound = "top", width = 6)
    if(!is.null(command))
      tkconfigure(b, command = command)
  }
  return(b)
}
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_387_0.png)

## 图 18.7：展示各种布局的月历。

为进行说明，我们打包了一些图标。这里我们使用 tkpack。我们不使用 tkpack 和 tkgrid 来管理同一父容器的子部件，但这些是 tool_bar_frame 的子部件，而不是 frame 的子部件。

```
apply(c("ok", "quit", "cancel"), function(i) tkpack(make_icon(tool_bar_frame, i), side = "left"))
```

这两个绑定会在鼠标悬停在按钮上时更改按钮的状态：

```
setState <- function(w, state) tcl(w, "state", state)
tkbind("TButton", "<Enter>", function(w) setState(w, "active"))
tkbind("TButton", "<Leave>", function(w) setState(w, "active"))
```

如果希望将上述内容限制为仅工具栏按钮，可以检查按钮的样式，如下所示：

```
function(w) {
if(as.character(tkcget(w, "-style")) == "Toolbar.TButton")
cat("... do something for toolbar buttons ...")
}
```

## 示例 18.6：使用 tkgrid 布局日历

本示例展示如何使用网格布局创建一个简单的日历。（tcltk 中没有此类标准部件。）我们使用 ProgGUIinR 包的一些数据函数。一旦确定了适当的行和列，tkgrid 的实际使用就很简单了。

```
make_month <- function(parent, year, month) {
## add headers
days <- c("S","M","T","W","Th","F","S")
sapply(1:7, function(i) {

