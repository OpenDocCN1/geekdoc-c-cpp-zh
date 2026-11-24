

可以使用 image 选项指定要放置在文本值左侧的图像。最后，我们提到 insert 的 tag 选项，可用于为插入的行指定标签。这允许使用子命令 `ttktreeview` tag configure 来配置背景颜色。此外，我们可以调整项目的前景颜色、字体或图像。

## 列属性

列可以按列单独配置。列可以通过 columns 参数指定的名称或从 1 开始的编号来引用，其中 "#0" 引用树列。列标题可以通过 `ttktreeview` heading 子命令设置。标题类似于按钮小部件，可以是文本、图像或两者兼有。标题的文本位置可以通过 anchor 选项进行定位。例如，此命令将使第一列的文本标题居中：

```
tcl(treeview, "heading", 1, text = "Host", anchor = "center")
```

`ttktreeview` column 子命令可用于调整列的属性，包括列的大小。width 选项用于指定列的像素宽度（默认值较大）；由于小部件可能会调整大小，我们可以通过 minwidth 选项指定最小列宽。当分配给树小部件的空间超过列所请求的空间时，stretch 选项指定为 TRUE 的列会调整大小以填充可用空间。在每个列中，单元格内每个条目的位置由 anchor 选项控制，使用罗盘点（方位点）。

例如，此命令将调整 treeview 的唯一列的属性：

```
tcl(treeview, "column", 1, width = 400, stretch = TRUE, anchor = "w")
```

## 示例 20.3: 用于填充表格的便捷函数

我们将上述命令整合到一个便捷函数中，以便后续使用。以下假设 `m` 是一个字符矩阵。它返回一个包含外部框架和 treeview 对象的列表。

```
populate_rectangular_treeview <- function(parent, m) {
  enc_frame <- ttkframe(parent)
  frame <- ttkframe(enc_frame)
  tkpack(frame, expand = TRUE, fill = "both")
  treeview <- ttkTreeview(
  columns = seq_len(ncol(m)),
  show = "headings")
  addScrollbars(frame, treeview)
  tkpack.propagate(enc_frame, FALSE) # size from frame
}
```

```
## headings ,widths
font_measure <- tcl("font","measure","TkTextFont","0")
charwidth <- as.integer(tclvalue(font_measure))
sapply(seq_len(ncol(m)), function(i) {
  tcl(treeview, "heading", i, text = colnames(m)[i])
  tcl(treeview, "column", i,
       width = 10 + charwidth*max(apply(m, 2, nchar)))
})
tcl(treeview, "column", ncol(m), stretch = TRUE)
## values
if(ncol(m) == 1) m <- as.matrix(paste("", m, " ", sep=""))
apply(m, 1, function(vals)
  tcl(treeview, "insert", "", "end", values = vals))
## return(list(treeview = treeview, frame = enc_frame))
}
```

使用 tkpack.propagate 允许我们通过配置外部框架的大小来控制外部组件的大小。否则，在请求大小的计算中，treeview 小部件将返回由其列宽计算出的宽度。但是，我们使用水平滚动条来避免这种情况。

要使用此功能，我们需要配置可滚动框架小部件的大小。

例如：

```
window <- tktoplevel()
m <- sapply(mtcars, as.character)
a <- populate_rectangular_treeview(window, m)
tkconfigure(a$treeview, selectmode = "extended") # multiple
tkconfigure(a$frame, width = 300, height = 200) # frame size
tkpack(a$frame, expand = TRUE, fill = "both")
```

## 项目 ID

每行都有一个由小部件在添加行时生成的唯一项目 ID。基础 ID 是 ""（这就是之前为矩形数据的 parent 值指定它的原因）。对于矩形显示，所有 ID 的列表可以通过 tktreeview children 子命令找到，我们将在下一节中描述它。这里我们看到它被用于查找根的子项。此外，我们展示了 tktreeview index 命令如何返回行索引。

```
children <- tcl(treeview, "children", "")
(children <- head(as.character(children))) # as.character
```

```
[1] "I001" "I002" "I003" "I004" "I005" "I006"
```

```
sapply(children, function(i) tclvalue(tkindex(treeview, i)))
```

```
I001 I002 I003 I004 I005 I006
"0" "1" "2" "3" "4" "5"
```

## 检索值

`ttk::treeview item` 子命令可用于获取每行存储的值和其他属性。我们指定项目和相应的选项：

```
x <- tcl(treeview, "item", children[1], "-values") # no tkitem
as.character(x)
```

```
[1] "Universidad Nacional de La Plata"
```

从 `item` 命令返回的值可能难以解析，因为 Tcl 会在带有空格的值周围放置大括号。通过 as.character 进行的强制转换在提取各个列方面效果好得多。使用 item 命令的一个可能替代方案是保留原始数据框，并使用项目的索引从原始数据中提取值。

## 移动和删除项目

`ttk::treeview move` 子命令可用于替换子项。与 `insert` 命令一样，需要指定父项以及新子项在现有子项中的位置索引。要移动的项目通过其 ID 引用。`ttk::treeview delete` 和 `ttk::treeview detach` 可用根据其 ID 从显示中移除项目。后者命令允许项目在稍后重新插入。

## 选择

用户可以使用鼠标选择一行或多行，这由 selectmode 选项控制。默认值 "extended" 允许选择多行，"browse" 限制为仅选择单行，如果设置为 none 则无法进行选择。

`ttk::treeview` select 命令将返回当前选择。如果 selectmode 参数设置为 "extended"，当前选择将标记零个、一个或多个项目。如果使用 as.character 转换为字符串，这将是所选项目 ID 的字符向量。此外，set、add、remove 和 toggle 子命令可用于以编程方式调整选择。

例如，要选择前六个子项，我们有：

```
tkselect(treeview, "set", children)
```

要切换选择，我们有：

```
tkselect(treeview, "toggle", tcl(treeview, "children", ""))
```

最后，所选 ID 通过以下方式返回：

```
IDs <- as.character(tkselect(treeview))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_429_0.png)

图 20.2: 使用 tktreeview 显示各种 CRAN 站点。此插图添加了一个类似搜索的框，以筛选显示用于选择的存储库。

## 事件和回调

除了键盘事件 <KeyPress> 和 <KeyRelease>，以及鼠标事件 <ButtonPress>、<ButtonRelease> 和 <Motion> 之外，当选择更改时，会生成虚拟事件 <<TreeviewSelect>>。

在键盘或鼠标事件回调中，可以通过位置识别点击的列和行，如以下示例回调所示。

```
callback_example <- function(w, x, y) {
    col <- as.character(tkidentify(w, "column", x, y))
    row <- as.character(tkidentify(w, "row", x, y))
    ## now do something ...
}
```

## 示例 20.4: 筛选表格

我们通过一个略有改进的用于选择 CRAN 镜像的 GUI 来说明上述内容。这添加了一个文本框，用于筛选可能很大的项目显示，以避免滚动浏览长列表。

```
DF <- getCRANmirrors()[, c(1,2,5,4)]
```

我们使用文本输入小部件，允许用户在输入时填充显示中的值。

```
frame_0 <- ttkframe(frame); tkpack(frame_0, fill = "x")
label <- tklabel(frame_0, text = "filter:")
tkpack(label, side = "left")
filter_var <- tclVar("")
filter_entry <- tkentry(frame_0, textvariable = filter_var)
tkpack(filter_entry, side = "left")
```

treeview 只会显示数据框的前三列，尽管我们存储了包含 URL 的第四列。

