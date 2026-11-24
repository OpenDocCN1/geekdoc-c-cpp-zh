

"width" 和 "height"。窗口本身是通过 "window" 选项添加的。示例展示了如何添加一个框架小部件。

## 项目和标签

tkcanvas.create 函数返回一个项目 ID。这可以用于在后续阶段引用该项目。可选地，标签可用于将项目分组到常见组中。创建项目时，"tags" 选项可与 tkcreate 一起使用，或可使用 tkcanvas addtag 子命令。调用 tkaddtag(canvas, tagName, "withtag", item) 会将标签 "tagName" 添加到由 tkcreate 返回的项目中。（"withtag" 是几种搜索规范之一。）同样，如果通过鼠标单击添加标签，则可使用调用 tkaddtag(w, tagName, "closest", x, y)，其中 w、x 和 y 来自百分比替换。标签可通过 tkcanvas dtag tag 子命令删除。

可以通过标签或项目 ID 对项目调用多个子命令。例如，tkcanvas itemcget 和 tkcanvas itemconfigure 子命令允许我们获取和设置给定项目的选项。tkcanvas delete tag_or_ID 子命令可用于删除项目。项目可以移动和缩放，但不能旋转。tkcanvas move tag_or_ID x y 子命令实现增量移动（其中 x 和 y 指定以像素为单位的水平和垂直偏移量）。子命令 tkcanvas tag_or_ID [coordinates] 允许我们重新指定项目的坐标。tkcanvas scale 命令用于重新缩放项目。除窗口对象外，项目可以通过 tkcanvas raise item_or_ID 子命令提升到其他项目之上。

## 绑定

通常，可以通过 tkbind 为画布整体指定绑定。然而，绑定也可以通过子命令 tkcanvas bind tag_or_ID event function（或使用 tkitembind）设置在特定项目上。这允许将绑定放置在共享标签名称的项目上，而无需对所有项目进行绑定。仅鼠标、键盘或虚拟事件可以具有此类绑定。

## 示例 20.7：使用画布创建可滚动框架

本示例展示了如何使用画布小部件创建一个盒子容器，当添加的项目超过显示区域所能容纳的数量时，该容器会滚动。基本思路是使用 tkcanvas create window 子命令将配备滚动条的框架添加到画布中。

<Configure> 事件有两个绑定。第一个更新画布小部件的滚动区域以包含整个画布，画布会随着向框架中添加项目而增长。第二个绑定确保当画布小部件调整大小时子窗口具有适当的宽度。高度不进行调整，因为这是由滚动控制的。

6 本示例修改自 http://mail.python.org/pipermail/python-list/1999-June/005180.html 中的一个示例。

```
scrollable_frame <- function(parent, width=300, height=300) {
  canvas_widget <-
    tkcanvas(parent,
             borderwidth = 0, highlightthickness = 0,
             width = width, height = height)
  addScrollbars(parent, canvas_widget)
  #
  frame <- ttkframe(canvas_widget, padding = c(0,0,0,0))
  frame_id <- tkcreate(canvas_widget, "window", 0, 0,
                       anchor = "nw", window = frame)
  tkitemconfigure(canvas_widget, frame_id, width = width)
  ## update scroll region
  tkbind(frame, "<Configure>", function() {
    bbox <- tcl(canvas_widget, "bbox", "all")
    tcl(canvas_widget, "config", scrollregion = bbox)
  })
  ## adjust "window" width when canvas is resized.
  tkbind(canvas_widget, "<Configure>", function(W) {
    width <- as.numeric(tkwinfo("width", W))
    frame_width <- as.numeric(tkwinfo("width", frame))
    if(frame_width != width)
      tkitemconfigure(canvas_widget, frame_id, width = width)
  })
  return(frame)
}
```

要使用此功能，我们按如下方式创建一个简单的 GUI：

```
window <- tktoplevel()
tkwm.title(window, "Scrollable frame example")
frame <- ttkframe(window)
tkpack(frame, expand = TRUE, fill = "both")
scroll_frame <- scrollable_frame(frame, 300, 300)
```

要显示可用字体集合，需要一个小部件或容器，可能显示数百个相似的值。可滚动框架很好地服务于此目的（参见图 17.3）。以下展示了如何向框架添加一个标签，其字体与标签文本相同。可用字体由 tkfont.families 返回。

```
# font_families <- as.character(tkfont.families())
## skip odd named ones
font_families <- font_families[grep("^[[:alpha:]]",
                                    font_families)]
for(i in seq_along(font_families)) {
  font_name <- sprintf(":font::%s", i)
  try(tkfont.create(font_name, family = font_families[i],
                    size = 14),
      silent = TRUE)
  l <- tklabel(scroll_frame, text = font_families[i],
               font = font_name)
  tkpack(l, side = "top", anchor = "w")
}
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_447_0.png)

图 20.5：使用 tkgrid 组织的显示中嵌入迷你图的示例。使用 tkcanvas 小部件显示图形。

## 示例 20.8：使用画布对象显示迷你图

Edward Tufte 在其著作《优美的证据》[11]中，主张使用迷你图——小型、强烈、简单的数据词——在有限的可视空间中展示大量数据。本示例展示了如何使用 tkcanvas 对象通过线条对象显示迷你图。7 本示例还使用 tkgrid 以表格形式布局信息。我们本可以花更多时间对数值进行格式化并提取数据下载，但将此类改进留作练习。

```
ml <- function(label) { # save some typing
  if (is.numeric(label))
    label <- sprintf("%.2f", label)
  tklabel(frame, text = label, justify = "right")
}
```

此函数只是缩短了我们对 tklabel 的调用。我们使用全局框架（一个 tkframe）作为父级。

我们首先制作表格标题以及顶部分隔线。

```
tkgrid(ml(""), ml("2000-01-01"), ml("-- until --"),
       ml("today"), ml("low"), ml("high"))
tkgrid(ttkseparator(frame), row = 1, columnspan = 5,
       sticky = "we")
```

此函数向表格添加一个迷你图。这里的迷你图只是一个线条项目，但需要进行一些工作，以将值缩放以适应分配的空间。7 sparkTable 包为文档和网页创建迷你图。

[11] Edward R. Tufte. 《优美的证据》. Graphics Press, 2006.

本示例使用股票市场值，因为我们可以方便地使用 tseries 包中的 get.hist.quote 函数来获取有趣的数据。

```
add_sparkline <- function(label, symbol = "MSFT") {
  width <- 100; height = 15    # fix width, height
  y <- get.hist.quote(instrument=symbol, start = "2000-01-01",
                      quote = "C", provider = "yahoo",
                      retclass = "zoo")$Close
  min <- min(y); max <- max(y)
  ##
  start <- y[1]; end <- tail(y,n = 1)
  rng <- range(y)
  ##
  spark_line_canvas <- tkcanvas(frame,
                                width=width, height = height)
  x <- 0:(length(y)-1) * width/length(y)
  if(diff(rng) != 0) {
    y1 <- (y - rng[1])/diff(rng) * height
    y1 <- height - y1 # adjust to canvas coordinates
  } else {
    y1 <- height/2 + 0 * y
  }
  ## make line with: pathName create line x1 y1... xn yn
  l <- list(spark_line_canvas, "create","line")
  apply(seq_along(x), function(i) {
    l[[2*i + 2]] <- c(x[i])
    l[[2*i + 3]] <- c(y1[i])
  })
  do.call("tcl", l)
  tkgrid(ml(label),ml(start), spark_line_canvas,
         ml(end), ml(min), ml(max), pady = 2, sticky = "e")
}
```

然后我们可以按如下方式向表格添加一些行：

```
add_sparkline("Microsoft", "MSFT")
add_sparkline("General Electric", "GE")
add_sparkline("Starbucks", "SBUX")
```

## 示例 20.9：捕获鼠标移动

本示例是随 tcltk 包附带的 tkcanvas.R 演示的精简版。该示例显示带有回归线的散点图。用户可以移动点并查看这对散点图的影响。这里我们专注于在画布小部件上移动对象。我们假设在变量 canvas 中有这样一个小部件。

