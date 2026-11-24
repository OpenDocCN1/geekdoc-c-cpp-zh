

![](img/b954c997605e3b9e63bd4fa3699aae4a_378_0.png)

图 18.1: 使用 tpack 在小部件之间添加填充的各种方式。盒子容器的 padding 选项会为所有小部件在空腔周围添加填充。tpack 的 pady 选项会在每个小部件边框的顶部和底部添加填充。tpack 的 ipady 选项会在每个子部件边框的顶部和底部内部添加填充（在 Mac OS X 下会破坏主题）。

```
tpack(frame, expand = TRUE, fill = "both")
#
x <- strsplit("Lorem ipsum dolor sit amet ...", "\\s")[[1]]
labels <- lapply(x, function(i) tklabel(frame, text = i))
sapply(labels, function(i) tpack(i, side = "left"))
#
rotateLabel <- function() {
  children <- as.character(tkpack("slaves", frame))
  tkpack.forget(children[[1]])
  tpack(children[[1]], after = children[length(children)],
        side = "left")
}
```

我们可以使用 after 命令在后台执行此操作，但这里我们只是在阻塞循环中旋转值：

```
for(i in 1:20) {rotateLabel(); Sys.sleep(1)}
```

## 在子部件周围指定空间

除了帧容器的 padding 选项外，还可以使用 ipadx、ipady、padx 和 pady 选项在子部件指示器周围添加空间。图 18.1 中有一个示例。在上述选项中，x 和 y 分别表示左侧空间和上下空间。i 代表内部填充，即子部件在边框内侧边或顶部/底部保留的填充，padx 是用于在子部件边框周围添加的外部填充。值可以是单个数字或一对数字，用于非对称填充。

此示例代码展示了如何使用 tpack "configure" 子命令轻松在 frame 帧的所有子部件周围添加填充。

```
all_children <- as.character(tkwinfo("children", frame))
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_379_0.png)

图 18.2: anchor 参数通过罗盘方向指定。

```
sapply(all_children, tkpack.configure, padx = 10, pady = 5)
```

空腔模型。如 Tk 文档中所述，打包算法基于将 slave 放置到名为“空腔”的矩形未分配空间中。我们使用更友好的术语“子部件”和“盒子”来描述这一点。当子部件被放置在盒子内部（例如顶部）时，分配给子部件的空间是矩形空间，其宽度由盒子的宽度给出，高度为子部件请求的高度加上两倍的 ipady 值（如果指定了两个数字，则为两者之和）。然后打包器再次从请求大小加上 x 和 y 的 ipad 值来选择子部件的尺寸。这两个空间当然可能具有不同的尺寸。默认情况下，子部件将在分配空间内沿盒子边缘居中放置，两侧（如果有）留有空白空间。

anchor、expand、fill 参数 当盒子中的空间多于子部件请求的空间时，还有其他选项。anchor 选项可用于通过指定一个有效的罗盘点（例如“n”或“se”）将子部件锚定在盒子中的某个位置，在子部件周围留出空白空间（图 18.2）。另一种方法是让一个或多个小部件扩展以填充可用空间。每个设置 expand 为 TRUE 打包的子部件都会以均匀的方式分配额外空间。fill 选项用于基于盒子中可用的空腔（而不是子部件的请求大小）来确定子部件的大小。fill 选项可以是“x”、“y”或“both”。前两个仅在一个方向上扩展子部件的大小，后者在两个方向上扩展。

## 示例 18.2: tkpack 的 expand/fill 选项

图 18.3 显示了在指定 pack=TRUE 时“fill”不同值的示例。遵循 Walsh[13] 的示例，我们使用以下代码创建了图像：

![](img/b954c997605e3b9e63bd4fa3699aae4a_380_0.png)

图 18.3: 具有 expand=TRUE 但不同 fill 值的类似布局。通过扩展分配给顶部和底部按钮的空间填充垂直区域，因为它们分别使用 side 设置为 "top" 和 "bottom" 添加，而左侧和右侧按钮在水平方向上扩展，因为它们使用 sides "left" 和 "right" 添加。不同的 fill 值指导按钮以不同方式占用此分配空间。

```
window <- tktoplevel()
tkwm.title(window, "Expand/Fill arguments")
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
##
pack_btn <- function(txt, ...)
    ttkpack(button <- ttkbutton(frame, text = txt), ...)
##
pack_btn("Top", side="top", expand=TRUE, fill="both")
pack_btn("Bottom", side="bottom", expand=TRUE, fill="both")
pack_btn("Left", side="left", expand=TRUE, fill="both")
pack_btn("Right", side="right", expand=TRUE, fill="both")
```

修改 fill 样式很容易。例如，

```
children <- as.character(tkwinfo("children", frame))
sapply(children, tkpack.configure, fill = "none")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_381_0.png)

图 18.4: 使用 tkpack 选项的演示，展示了使用 side 和 padx 选项创建对话框按钮的效果。

### 空间不足

当顶级窗口没有足够空间来满足其子部件的综合大小请求时，某些小部件会被遮挡，或者我们可以调整顶级窗口的大小。当组件被遮挡时，先打包的组件在大小请求中具有最高优先级。

要强制重新计算顶级窗口的大小，可以使用空字符串调用 wm geometry 子命令：

```
tkwm.geometry(window, "")
```

可以通过子部件（例如 button）检索上述顶级窗口 window：

```
tkinfo("top-level", button)
```

### propagate

在示例 20.3 中，我们定义了一个创建表格小部件的便捷函数。在那里，我们调用了 pack propagate 子命令。这防止查询子部件来计算大小请求。在示例中，这很有用，因为使用的滚动条应取决于父部件请求的大小，而不是底层表格小部件。

## 示例 18.3: 打包对话框按钮

此示例展示了如何打包操作按钮，例如在创建对话框时。

第一个示例仅使用 tkpack，除了 side 参数外没有任何参数，以指示按钮是从左到右打包，而不是从上到下。

```
frame_1 <- ttkLabelFrame(frame, text="plain vanilla")
tkpack(frame_1, expand = TRUE, fill = "x")
l <- function(f)
  list(ttkbutton(f, text="cancel"), ttkbutton(f, text="ok"))
sapply(list(frame_1), tkpack, side = "left")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_382_0.png)

图 18.5: 简单对话框示例。

通常按钮是右对齐的。一种方法是使用 side 值为“right”进行打包。这展示了如何使用空白扩展标签来占用左侧空间。

```
frame_2 <- tklabelframe(frame, text = "push to right")
tkpack(frame_2, expand = TRUE, fill = "x")
tkpack(tklabel(frame_2, text = " "), expand = TRUE, fill = "x", side = "left")
sapply(l(frame_2), tkpack, side = "left")
```

最后，我们添加一些填充以符合 Apple 的设计规范，即此类按钮应有 12 像素的间距。

```
frame_3 <- tklabelframe(frame, text="push right with space")
tkpack(frame_3, expand = TRUE, fill = "x")
tkpack(tklabel(frame_3, text = " "), expand=TRUE, fill="x", side = "left")
sapply(l(frame_3), tkpack, side = "left", padx = 6)
```

## 示例 18.4: 非模态对话框

此示例展示了如何使用窗口、帧、标签、按钮、图标、打包和绑定来创建非模态对话框。

虽然它不是作为函数编写的，但我们预留了如果它是函数时会传入的值。

```
title <- "message dialog"
message <- "Do you like tcltk so far?"
parent <- NULL
tkimage.create("photo", "::img::tclLogo",
file = system.file("images","tclp.gif",
package = "ProgGUIinR"))
```

主顶级窗口被赋予标题，然后在创建 GUI 时被撤回。

```
window <- tktoplevel()
tkwm.title(window, title)
tkwm.state(window, "withdrawn")
frame <- ttkframe(window, padding = c(3, 3, 12, 12))
tkpack(frame, expand = TRUE, fill = "both")
```

