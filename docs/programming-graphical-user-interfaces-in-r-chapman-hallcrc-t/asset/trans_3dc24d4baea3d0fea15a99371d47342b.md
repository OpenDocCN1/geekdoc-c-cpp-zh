

![](img/b954c997605e3b9e63bd4fa3699aae4a_59_0.png)

图 3.3：Rgtk2（顶部）、tcltk（中部）和 qtbase（底部）的按钮布局。虽然每个使用相同的代码，但不同的样式会产生不同的尺寸。

```r
cancel_button <- gbutton("cancel", cont = group)
addSpace(group, 12) # 6 + 12 + 6 pixels
ok_button <- gbutton("ok", cont = group)
visible(window) <- TRUE
```

### 大小调整

ggroup 容器的整体大小通常由其添加到父容器的方式决定。不过，可以通过 size<- 方法分配请求的大小。

对于某些工具包，当参数 use.scrollwindow 指定为 TRUE 时，会向按钮容器添加滚动条，以便维持固定大小。在这种情况下设置请求大小是个好主意。（虽然通常认为当对话框的关键控件可能被隐藏时使用滚动条是个糟糕的主意，但这对于显示数据列表可能很有用。）

## gframe 和 gexpandedgroup 容器

我们简要讨论两个与 ggroup 提供相同接口的小部件。之前的大部分讨论同样适用。

带框容器使用边框和标签在视觉上关联子元素。gframe 构造函数生成它们。在图 3.1 中，用于选择文件的表格嵌套在一个框架中，以向用户指示该做什么。

对于 gframe，第一个参数 text 用于指定标签。以后可以通过 names<- 方法进行调整。可以指定参数 pos 来调整标签的位置，0 表示左侧，1 表示右侧。

## 3. gWidgets：容器小部件

基本带框容器的用法如下：

```r
window <- gwindow("gframe example")
frame <- gframe("gWidgets Examples:", cont = window)
files <- list.files(system.file("Examples", "ch-gWidgets",
package = "ProgGUIinR"))
vars <- gtable(files, cont = frame, expand = TRUE)
```

当子项不需要始终可见时，可展开容器很有用。典型设计涉及一个触发图标及其伴随标签，指示用户点击可以显示或隐藏一些附加信息。8 此类重写了 visible<- 方法，以启动子区域（而非整个容器）的隐藏或显示。此外，可以添加一个处理程序，每当小部件切换状态时都会调用它。

这里展示了如何使模型统计摘要的显示成为可选。

```r
res <- lm(mpg ~ wt, mtcars)
out <- capture.output(summary(res))
##
window <- gwindow("expandedgroup example", visible = FALSE)
exp_group <- gexpandedgroup("Summary", cont = window)
label <- glabel(out, cont = exp_group)
visible(exp_group) <- TRUE
visible(window) <- TRUE # display summary
```

分隔符 虽然不是容器，但 gseparator 小部件可用于在布局中放置水平或垂直线（使用 horizontal=FALSE 参数），以分隔 GUI 的各个部分。

## 3.3 网格布局：glayout 容器

对话框和表单的布局通常在小部件之间采用某种对齐方式。glayout 构造函数提供一个网格容器来实现此目的，使用矩阵表示法指定子项的位置。为了展示其用法，我们可以按如下方式布置一个用于收集信息的简单表单：

```r
window <- gwindow("glayout example", visible = FALSE)
lyt <- glayout(cont = window, spacing = 5)
right <- c(1,0); left <- c(-1,0)
lyt[1,1, anchor = right] <- "name"
lyt[2,1, anchor = left] <- gedit("George Washington",
cont = lyt)

# lyt[2,1, anchor = right] <- "rank"
# lyt[2,2, anchor = left] <- gedit("General", cont = lyt)
#
lyt[3,1, anchor = right] <- "serial number"
lyt[3,2, anchor = left] <- gedit("1", cont = lyt)
visible(window) <- TRUE
```

8. 每个工具包在子小部件折叠后的调整大小方式各不相同，因此如果跨工具包可移植性是一个问题，使用此容器可能会导致布局问题。

添加子项时，除了位于
[<-
调用的左侧外，还应将 glayout 容器指定为小部件的父容器。9 为方便起见，如果右侧是字符串，则会生成一个标签。要在单元格内对齐小部件，会使用 [<-glayout 方法的 anchor 参数。上述示例说明了如何使用它来实现居中平衡。

构造函数有几个参数用于配置容器的外观。每个单元格之间的间距可通过 spacing 参数指定；默认值为 10 像素。上面使用了值 5 来收紧显示。要强制统一单元格大小，可以将 homogeneous 参数指定为 TRUE。默认值为 FALSE。

如所见，子项可以添加到网格的特定行和列。为此，使用 R 的矩阵表示法 [<-
，索引反映按行和列的位置。子项可能跨越多行或多列。相应的索引应为指示此情况的连续索引向量。

[ 方法可用于返回子项。该方法返回单个项目、项目列表或项目矩阵。上述示例中小部件的主要属性可通过以下方式返回：

```r
| sapply(lyt[, 2], svalue)
```

```
[1] "George Washington" "General" "1"
```

## 3.4 分栏容器：gpanedgroup 容器

gpanedgroup 构造函数生成一个容器，该容器有两个子项，中间由用户可用鼠标调整的视觉间隔分隔，以分配它们之间的空间。图 3.1 使用此类容器将文件选择控件与文件显示控件分开。对于此容器，子项默认并排对齐，或者如果 horizontal 参数设为 FALSE，则上下对齐。

要添加子项，在构建每个子小部件时应将容器作为父容器传递。这些可能是其他容器构造函数，这是更复杂布局的典型用法。

此容器的主要属性是分隔条位置，一个 [0,1] 之间的值。可以通过 svalue<- 方法以编程方式配置。0 到 1 之间的值指定分配给最左侧（最顶部）子项的空间比例。此规范仅在包含窗口绘制后才生效，因为百分比基于窗口大小。

图 3.1 中布局代码的简化版本如下

```r
examples <- system.file("Examples", "ch-gWidgets",
package = "ProgGUIinR")
files <- list.files(examples)
#
window <- gwindow("gpanedgroup example", visible = FALSE)
paned <- gpanedgroup(cont = window)
tbl <- gtable(files, cont = paned) # left side
txt_view <- gtext("", cont = paned, expand = TRUE) # right
visible(window) <- TRUE # after drawing
visible(paned) <- 0.33
```

## 3.5 选项卡笔记本：gnotebook 容器

gnotebook 构造函数生成一个选项卡笔记本容器。图 3.1 中的 GUI 使用笔记本容纳不同的文本小部件，每个显示的文件对应一个。

构造函数有几个参数，并非每个工具包都支持所有参数。参数 tab.pos 用于通过分配 1 到 4 的值来指定选项卡的位置，1 表示底部，2 表示左侧，3 表示顶部，4 表示右侧，默认值为 3（与 par 中使用的编号类似）。参数 closebuttons 接受一个逻辑值，指示选项卡是否应带有关闭按钮。在这种情况下，可以使用参数 dontCloseThese 指定按索引哪些选项卡不应可关闭。

### 方法

页面通过笔记本容器的 add 方法添加。额外的 label 参数用于指定选项卡标签。（由于在构建小部件时会隐式调用 add，此参数通常传递给构造函数。）

svalue 方法返回当前激活选项卡的索引，而 svalue<- 可用于切换到指定选项卡。当前显示的选项卡可以使用 dispose 方法移除。要移除不同的选项卡，请将此方法与 svalue<- 结合使用。

