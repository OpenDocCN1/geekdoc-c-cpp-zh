

![](img/b954c997605e3b9e63bd4fa3699aae4a_141_0.png)

图 7.4: 笔记本中自定义选项卡的简单示意图。这些选项卡包含关闭按钮。

## 示例 7.2: 添加带关闭按钮的页面

许多网页浏览器中的笔记本有一个熟悉的元素，即选项卡关闭按钮。以下定义了一个新方法 insertPageWithCloseButton，它将使用标准关闭图标。回调通过 data 参数同时传递笔记本和页面，以便可以删除正确的页面。

```
gtkNotebookInsertPageWithCloseButton <-
function(object, child, label.text="", position=-1) {
  icon <- gtkImage(pixbuf =
  object$renderIcon("gtk-close", "button", size = "menu"))
  closeButton <- gtkButton()
  closeButton$setImage(icon)
  closeButton$setRelief("none")
  ##
  label <- gtkHBox()
  label$packStart(gtkLabel(label.text))
  label$packEnd(closeButton)
  ##
  gSignalConnect(closeButton, "clicked", function(button) {
    index <- object$pageNum(child)
    object$removePage(index)
  })
  object$insertPage(child, label, position)
}
```

以下是其用法的简单演示：

```
window <- gtkWindow()
notebook <- gtkNotebook(); window$add(notebook)
notebook$insertPageWithCloseButton(gtkButton("hello"),
label.text = "page 1")
notebook$insertPageWithCloseButton(gtkButton("world"),
label.text = "page 2")
```

## 可滚动窗口

GtkExpander 和 GtkNotebook 小部件支持高效利用屏幕空间。但是，当小部件始终太大而无法适应 GUI 时，需要部分显示。GtkScrolledWindow 通过为用户提供滚动条来支持这一点，用户可以调整单个子项的可见区域。GtkScrollbar 的范围、步长和位置由 GtkAdjustment 的实例控制，就像滑块和旋转按钮一样。可滚动窗口最常用于潜在的大型小部件，如表格视图，以及显示图像和图形时。

我们的示例将在可滚动窗口中嵌入一个 R 图形设备，并允许用户放大和缩小，并拖动滚动条来平移视图。首先，我们使用 cairoDevice 包创建一个 R 图形设备

```
library(cairoDevice)
device <- gtkDrawingArea()
device$setSizeRequest(600, 400)
asCairoDevice(device)
```

然后将其嵌入可滚动窗口中：

```
scrolled <- gtkScrolledWindow()
scrolled$addWithViewport(device)
```

可滚动窗口中的小部件必须知道如何仅显示其自身的一部分，即它必须是可滚动的。一些小部件，包括 GtkTreeView 和 GtkTextView，具有原生滚动支持。其他小部件，如我们的 GtkDrawingArea，必须嵌入在代理 GtkViewport 中。GtkScrolledWindow 的便捷方法 addWithViewport 允许程序员跳过 GtkViewport 步骤。

接下来，我们定义一个用于缩放图表的函数：

```
zoomPlot <- function(x = 2.0) {
  allocation <- device$getAllocation()$allocation
  device$setSizeRequest(allocation$width * x,
                        allocation$height * x)
  updateAdjustment <- function(adjustment) {
    adjustment$setValue(x * adjustment$getValue() +
                        (x - 1) * adjustment$getPageSize()/2)
  }
  updateAdjustment(scrolled$getHadjustment())
  updateAdjustment(scrolled$getVadjustment())
}
```

该函数从设备获取当前大小分配，按 x 进行缩放，并请求新大小。然后它滚动窗口以保持中心点。每个滚动条的状态由 GtkAdjustment 表示。我们更新水平和垂直调整的值以滚动窗口。调整的值对应于窗口的左/上位置，因此在缩放值后，我们按页面大小的一半进行调整。

我们有按键事件，因此按 + 键放大，按 - 键缩小：

```
gSignalConnect(scrolled, "key-press-event",
                   function(scrolled, event) {
                     key <- event[["keyval"]]
                     if (key == GDK_plus)
                       zoomPlot(2.0)
                     else if (key == GDK_minus)
                       zoomPlot(0.5)
                     TRUE
                   })
```

尽管名为可滚动窗口，但它不是顶级窗口。因此，它需要添加到顶级窗口中：

```
win <- gtkWindow(show = FALSE)
win$add(scrolled)
win$showAll()
```

最后，查看器中显示了一个基本散点图：

```
plot(mpg ~ hp, data = mtcars)
```

属性 hscrollbar-policy 和 vscrollbar-policy 决定何时绘制滚动条。默认情况下，它们始终绘制。GtkPolicyType 枚举中的 "automatic" 值仅在需要时绘制滚动条，即当子小部件请求的空间超过可分配空间时。setPolicy 方法允许一次性设置两者。

## 分割容器

gtkHPaned 和 gtkVPaned 构造函数创建容纳两个子小部件的容器，水平或垂直排列，并由显示句柄的分隔符分隔，允许用户调整子组件之间的空间分配。我们在此仅演示水平窗格 GtkHPaned，这不失一般性。

首先，我们构建一个 GtkHPaned 实例：

```
paned <- gtkHPaned()
```

可以用两种不同的方式添加两个子项。最简单的方法是分别调用 add1 和 add2 来添加第一个和第二个子项。

```
paned$add1(gtkLabel("Left (1)"))
paned$add2(gtkLabel("Right (2)"))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_144_0.png)

图 7.5: 使用 gtkTable 容器进行布局的基本对话框。

这将容器配置为允许两个子项都缩小，但只有第二个小部件可以扩展。这种配置适用于带有主小部件和左侧侧边窗格的 GUI。pack1 和 pack2 方法提供了更多灵活性，它们带有参数来指定子项是否应扩展（"resize"）和/或"缩小"。此处我们添加子项，使两者都可以扩展和缩小：

```
paned$pack1(gtkLabel("Left (1)"), resize = TRUE, shrink=TRUE)
paned$pack2(gtkLabel("Right (2)"), resize = TRUE, shrink=TRUE)
```

添加子项后，可以通过 getChild1 和 getChild2 方法从容器中检索它们。可以使用 setPosition 方法设置句柄的屏幕位置。属性 min-position 和 max-position 可用于将百分比转换为屏幕位置。当句柄位置更改时，会发出 move-handle 信号。

## 表格布局

GtkTable 是一个用于以表格（或网格）格式布局对象的容器。它不适用于显示表格数据。该容器将其空间划分为网格单元格，子小部件可以占用一个或多个单元格。行或列内的空间分配遵循与盒子布局类似的逻辑。GtkTable 最常见的用例是表单布局，我们将在示例中演示：

## 示例 7.3: 对话框布局

本示例展示了如何在对话框中布局表单，并注意小部件的对齐方式以及它们如何响应窗口大小调整。

我们的表单布局将需要三行两列：

```
table <- gtkTable(rows = 3, columns = 2, homogeneous = FALSE)
```

默认情况下，单元格可以具有不同的大小。这可以通过向构造函数传递 "homogeneous = TRUE" 来覆盖，这将强制所有单元格具有相同的大小。

我们构建将放置在表单中的小部件：

```
size_label <- gtkLabel("Sample size:")
size_combo <- gtkComboBoxEntryNew()
sapply(c(5, 10, 15, 30), size_combo$appendText)
##
diag_label <- gtkLabel("Diagnostic:")
diag_radio <- gtkVBox()
radiogp <- list()
radiogp$stat <- gtkRadioButton(label = "t-statistic")
radiogp$mean <- gtkRadioButton(radiogp, label = "mean")
radiogp$median <- gtkRadioButton(radiogp, label = "median")
sapply(radiogp, diag_radio$packStart)
##
submit_vbox <- gtkVBox()
submit_vbox$packEnd(gtkButton("Run simulation"), expand=FALSE)
```

我们将标签右对齐，紧贴其对应的输入小部件，这些输入小部件左对齐：

```
size_label['xalign'] <- 1
diag_label['xalign'] <- 1; diag_label['yalign'] <- 0
diag_align <- gtkAlignment(xalign = 0)
diag_align$add(diag_radio)
```

标签通过 GtkLabel 继承的 GtkMisc 功能进行对齐。带有单选按钮的 GtkVBox 不支持此功能，因此我们将其嵌入在 GtkAlignment 实例中。我们将诊断标签对齐到其单元格的顶部；否则，它将垂直居中。单选按钮左对齐，紧贴标签（参见图 7.5）。

子小部件通过 GtkTable 实例的 attach 方法添加。子项可以跨越多个单元格。参数 left.attach 和 right.attach 分别指定子项的左列和右列，即其水平边界。类似地，top.attach 和 bottom.attach 定义垂直边界。默认情况下，小部件将扩展并填充可用空间，就像将 expand 和 fill 作为 TRUE 传递给 packStart 一样（参见第 7.2 节）。默认情况下，子项之间没有填充。可以通过向 attach 指定其他参数来覆盖调整大小行为和填充。

以下将组合框、单选按钮及其标签附加到表格：

