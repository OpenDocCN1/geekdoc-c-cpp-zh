

![](img/b954c997605e3b9e63bd4fa3699aae4a_162_0.png)

图 8.6: 使用 GtkAssistant 编程的安装向导。这是第四页，允许配置对 install.packages 的调用选项。

```r
assistant <- gtkAssistant(show=FALSE)
assistant$setSizeRequest(500, 500)
gSignalConnect(assistant, "cancel",
    function(assistant) assistant$destroy())
```

我们的页面将动态计算。这里我们使用盒子容器填充页面，并指定它们各自的类型：

```r
pages <- lapply(1:5, gtkVBox, spacing=5, homogeneous = FALSE)
page.types <- c("intro", rep("confirm", 3), "summary")
lapply(pages, gtkAssistantAppendPage, object = assistant)
lapply(pages, gtkAssistantSetPageType, object = assistant,
    type = page.types)
```

我们为每个页面自定义一个侧边徽标。

```r
image <- gdkPixbuf(filename = imagefile("rgtk-logo.gif"))[[1]]
lapply(pages, gtkAssistantSetPageSideImage, object=assistant,
    pixbuf = image)
```

当页面即将被调用时，会发出 prepare 信号。在我们的处理程序中，我们检查它是否有子项。如果没有，我们会调用一个函数来惰性创建页面。这些函数存储在一个列表中，以便我们可以通过索引引用它们。

```r
populate_page <- list()
gSignalConnect(assistant, "prepare",
function(assistant, page, data) {
page.no <- which(sapply(pages, identical, page))
if(!length(page$getChildren()))
populate_page[[page.no]]()
})
```

虽然我们没有展示如何创建 CRAN 选择页面（有关类似构造，请参见示例 9.5），但我们调用 SetForwardPageFunc 来设置一个函数，如果不需要该页面，则跳过该页面，即，如果镜像已被选中。回调函数仅根据前一个页面返回一个整数，表示下一个页面编号。

```r
assistant$setForwardPageFunc(function(page_index, data) {
if(page_index == 0 && have_CRAN())
2L
else
as.integer(page_index + 1)
}, data=NULL)
```

我们有一些脚本全局变量，允许我们在页面之间传递数据：

```r
CRAN_package <- NA
install_options <- list() #type, dependencies, lib
```

我们现在展示如何填充一些页面。初始屏幕只是一个带有欢迎消息的标签。

```r
populate_page[[1]] <- function() {
assistant$setPageTitle(pages[[1]], "Install a CRAN package")
pages[[1]]$packStart(label <- gtkLabel())
pages[[1]]$packStart(gtkLabel(), expand=TRUE) # a spring
label$setMarkup(paste(
"<span font="x-large">Install a CRAN package</span>",
"This wizard will help you install a package from",
"<b>CRAN</b>. If you have not already specified a",
"CRAN repository, you will be prompted to do so.",
sep="\n"))
assistant$setPageComplete(pages[[1]], TRUE)
}
```

我们跳过显示选择 CRAN 站点和包的页面，这些页面将在即将介绍的 GtkTreeView 类中展示。在第四页（有关实现，请参见图 8.6）中，是从 CRAN 获取的包摘要，并让用户有机会为 install.packages 函数配置一些选项。

## 8. RGtk2: 基本组件

```r
populate_page[[4]] <- function() {
assistant$setPageTitle(pages[[4]], "Install a CRAN package")
##
get_desc <- function(pkgname) {
  o <- "http://cran.r-project.org/web/packages/%s/%s"
  x <- readLines(sprintf(o, pkgname, "DESCRIPTION"))
  f <- tempfile(); cat(paste(x, collapse="\n"), file=f)
  read.dcf(f)
}
desc <- get_desc(CRAN_package)
##
label <- gtkLabel()
label$setLineWrap(TRUE)
label$setWidthChars(40)
label$setMarkup(paste(
  sprintf("Install package: <b>%s</b>", desc[1,'Package']),
  "\n",
  sprintf("%s", gsub("\\n", " ", desc[1,'Description'])),
  sep="\n"))
##
pages[[4]]$packStart(label)
##
table <- gtkTable()
pages[[4]]$packStart(table, expand=FALSE)
pages[[4]]$packStart(gtkLabel(), expand=TRUE)
##
combo <- gtkComboBoxNewText()
pkg_types <- c("source", "mac.binary", "mac.binary.leopard",
  "win.binary", "win64.binary")
sapply(pkg_types, combo$appendText)
combo$setActive(which(getOption("pkgType") == pkg_types)-1)
gSignalConnect(combo, "changed", function(combo, ...) {
  cur <- 1L + combo$getActive()
  install_options[['type']] <- pkg_types[cur]
})
table$attachDefaults(gtkLabel("Package type:"), 0, 1, 0, 1)
table$attachDefaults(combo, 1, 2, 0, 1)
##
checkButton <- gtkCheckButton()
checkButton$setActive(TRUE)
gSignalConnect(checkButton, "toggled", function(ck_btn) {
  install_options$dependencies <- ck_btn$getActive()
})
table$attachDefaults(gtkLabel("Install dependencies"),
  0, 1, 1, 2)
table$attachDefaults(checkButton, 1, 2, 1, 2)
##
file_chooser <- gtkFileChooserButton("Select directory ...",
    "select-folder")
file_chooser$setFilename(.libPaths()[[1]])
gSignalConnect(file_chooser, "selection-changed",
    function(file_chooser) {
        dir <- file_chooser$getFilename()
        install_options[['lib']] <- dir
    })
table$attachDefaults(gtkLabel("Where"), 0, 1, 2, 3)
table$attachDefaults(file_chooser, 1, 2, 2, 3)
## align labels to right and set spacing
lapply(table$getChildren(), function(child) {
    widget <- child$getWidget()
    if(is(widget, "GtkLabel")) widget["xalign"] <- 1
})
table$setColSpacing(0L, 5L)
##
assistant$setPageComplete(pages[[4]], TRUE)
}
```

我们的最后一页，安装所选包的页面，自然应为 progress 类型，但没有办法中断安装包的流程以更新页面。更好的应用程序需要重新实现 install.packages 功能。相反，我们仅在包安装尝试完成后设置一条消息。

```r
populate_page[[5]] <- function() {
    assistant$setPageTitle(pages[[5]], "Done")
    install_options$pkgs <- CRAN_package
    out <- try(do.call("install.packages", install_options),
        silent=TRUE)
    label <- gtkLabel(); pages[[5]]$packStart(label)
    if(!inherits(out, "try-error")) {
        label$setMarkup(sprintf("Package %s was installed.",
            CRAN_package))
    } else {
        label$setMarkup(paste(sprintf("Package %s, failed install.",
            CRAN_package),
            paste(out, collapse="\n"),
            sep="\n"))
    }
    assistant$setPageComplete(pages[[5]], FALSE)
}
```

最后，我们填充第一页并调用助手的 show 方法：

```r
populate_page[[1]]()
assistant$show()
```

### 8.6 嵌入 R 图形

cairoDevice 包是一个基于 Cairo 图形库的 R 图形设备。它支持 alpha 混合和抗锯齿，并通过 getGraphicsEvent 函数报告用户事件。RGtk2 和 cairoDevice 通过 asCairoDevice 函数集成。如果将 GtkDrawingArea、GdkDrawable、Cairo 上下文或 GtkPrintContext 传递给 asCairoDevice，将初始化一个 R 图形设备，其绘图目标为该对象。对于在 GUI 中仅显示图形，GtkDrawingArea 是最佳选择。

这是最简单的用法：

```r
library(cairoDevice)
device <- gtkDrawingArea()
asCairoDevice(device)
##
window <- gtkWindow(show=FALSE)
window$add(device)
window$showAll()
plot(mpg ~ hp, data = mtcars)
```

在上面的示例中，我们创建 GtkDrawingArea，将其强制转换为基于 Cairo 的图形设备，然后将其放置在窗口中。示例 7.4 进一步将绘图区域嵌入到滚动窗口中，以支持缩放和平移。

对于更复杂的用例，例如在 R 图形上方或下方合成图层，应传递一个离屏 GdkDrawable，例如 GdkPixmap，或一个 Cairo 上下文。离屏绘图在显示时可以与其他图像合成。示例 8.5 通过将设备指向位图来生成一个图标。最后，将 GtkPrintContext 传递给 asCairoDevice 允许通过 GTK+ 打印对话框打印 R 图形。

### 示例 8.11：打印 R 图形

本示例将展示如何使用 GTK+ 的打印支持来打印 R 图表。

打印操作由 GtkPrintOperation 封装：

```r
print_op <- gtkPrintOperation()
```

打印操作可以执行多种不同的操作：直接打印、通过对话框打印、显示打印预览和导出到文件。在执行任何此类操作之前，我们需要实现将文档渲染为打印形式。这是通过连接到 draw-page 信号来完成的。处理程序会传递一个 GtkPrintContext，其中包含目标 Cairo 上下文。通常，人们会调用 Cairo 函数来渲染文档，这超出了我们的范围。但是，在此示例中，我们可以将上下文直接传递给 cairoDevice 来渲染 R 图表：

```r
gSignalConnect(print_op, "draw-page",
               function(print_op, context, page_nr) {
                   asCairoDevice(context)
                   plot(mpg ~ wt, data = mtcars)
               })
```

最后一步是运行操作以执行可用操作之一。在此示例中，我们启动打印对话框：

```r
print_op$run(action = "print-dialog", parent = NULL)
```

当用户确认对话框时，会调用 draw-page 处理程序，并将渲染的页面发送到打印机。

### 示例 8.12：RGtk2 中的 manipulate 包

RStudio™ 是一个出色的 R IDE，无论在其支持的任何操作系统上运行还是通过 Web 浏览器运行，都提供类似的界面。伴随 IDE 的是一个名为 manipulate 的 R 包，它提供了一种方便的方法来为绘图创建简单的图形界面。由于 RStudio 利用 Web 技术渲染其小部件且没有公共接口，该包不提供给非 RStudio 用户使用。真遗憾。本示例展示了如何使用 RGtk2 提供类似的界面。在示例中，我们大量借用了 manipulate 代码（该代码根据 AGPL 许可证发布）。虽然我们在此不展示完整代码，但 ProgGUIinR 包包含了所有代码。

manipulate 包使用环境来存储状态等。在这里，我们使用引用类，因为它们允许更结构化的编程接口。

manipulate 的典型用法（图 8.7）如下，来自 manipulate 帮助页面的示例：

```r
manipulate(## expression
           plot(cars, xlim = c(x.min, x.max), type = type,
                axes = axes, ann = label),
           ## controls
           x.min = slider(0, 15),
           x.max = slider(15, 30, initial = 25),
           type = picker("p", "l", "b", "c", "o", "h", "s"),
           axes = checkbox(TRUE, label = "Draw Axes"),
```

