

```r
label <- ttkLabel(parent, text = days[i])
tkgrid(label, row = 0, column = i - 1, sticky = "")
})
## add days
sapply(seq_len(ProgGUIinR:::days.in.month(year, month)),
       function(day) {
         label <- ttkLabel(parent, text = day)
         row <- ProgGUIinR:::week.of.month(year, month, day)
         col <- ProgGUIinR:::day.of.week(year, month, day)
         tkgrid(label, row = 1 + row, column = col,
                sticky = "e")
       })
}
```

接下来，我们希望将日历小部件集成到一个界面中，该界面允许用户逐月滚动，起始于：

```r
year <- 2000; month <- 1
```

我们的基本布局将使用盒子布局，包含用于逐步控件的嵌套布局和另一个用于容纳日历小部件的布局。

```r
window <- tktoplevel()
frame <- ttkFrame(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both", side = "top")
c_frame <- ttkFrame(frame)
cal_frame <- ttkFrame(frame)
tkpack(c_frame, fill = "x", side = "top")
tkpack(cal_frame, expand = TRUE, anchor = "n")
```

我们的逐步控件通过水平布局进行打包。我们使用锚点和 expand=TRUE 来保持箭头在边缘，并在容器调整大小时保持显示当前月份的标签居中。

```r
previous_button <- ttkLabel(c_frame, text = "<")
next_button <- ttkLabel(c_frame, text = ">")
current_month <- ttkLabel(c_frame)
##
tkpack(previous_button, side = "left", anchor = "w")
tkpack(current_month, side = "left", anchor = "center",
       expand = TRUE)
tkpack(next_button, side = "left", anchor = "e")
```

set_month 函数首先删除之前的日历容器，然后重新定义一个容器来容纳月度日历。然后它添加一个新的月度日历以匹配年份和月份。对 make_month 的调用创建日历。在添加子组件后打包框架，使 GUI 看起来更加灵敏。

```r
set_month <- function() {
  tkpack.forget(cal_frame)
  cal_frame <- ttkFrame(frame)
  make_month(cal_frame, year, month)
  tkconfigure(current_month,
              text = sprintf("%s %s", month.abb[month], year))
  tkpack(cal_frame)
}
set_month()  # initial calendar
```

箭头标签用于滚动，因此我们将相应的命令绑定到 Button-1 事件。这展示了如何使用全局变量 month 和 year 绑定递减月份和年份的操作。

```r
tkbind(previous_button, "<Button-1>", function() {
  if(month > 1) {
    month <<- month - 1
  } else {
    month <<- 12; year <<- year - 1
  }
  set_month()
})
```

我们的日历是静态的，但如果我们想为鼠标单击添加交互性，可以按如下方式进行绑定：

```r
tkbind("TLabel", "<Button-1>", function(W) {
  day <- as.numeric(tkcget(W, "-text"))
  if(!is.na(day))
    print(sprintf("You selected: %s/%s/%s", month, day, year))
})
```

## 18.4 其他容器

Tk 提供了几个其他基本容器。这里我们描述分栏窗口和笔记本。

### 分栏窗口

分栏窗口由函数 tkpanedwindow 构建，带有用于控制各个窗格大小的分隔条。除了使用 width 和 height 设置请求的宽度或高度之外，主要选项是 orient，其值为 "vertical"（默认值）或 "horizontal"。这指定了子组件的堆叠方式，与分隔条的绘制方向相反。

返回的对象可以用作父容器，尽管我们不使用几何管理器来管理这些对象。相反，使用 add 命令添加子组件。例如：

![](img/b954c997605e3b9e63bd4fa3699aae4a_390_0.png)

图 18.8：Mac OS X 下的基本笔记本。

```r
window <- tktoplevel()
tkwm.title(window, "Panned window example")
paned <- tkpanedwindow(window, orient = "horizontal")
tkpack(paned, expand = TRUE, fill = "both")
left <- tklabel(paned, text = "left")
right <- tklabel(paned, text = "right")
#
tkadd(paned, left, weight = 1)
tkadd(paned, right, weight = 2)
```

调整大小时，子组件之间的空间分配由其关联的权重决定，权重指定为整数。默认使用均匀权重。与 GTK+ 不同，这里允许超过两个子组件。

### 忘记（Forget）

子命令 `tkpanedwindow forget` 可用于取消管理子组件。对于分栏窗口，我们没有便捷函数，因此调用如下：

```r
tcl(paned, "forget", right)
tkadd(paned, right, weight = 2) ## how to add back
```

### 分隔条位置

两个子组件之间的分隔条可通过子命令 `tkpanedwindow sashpos` 进行调整。需要指定分隔条的索引，因为可能有多个。计数从 0 开始。sashpos 的值以分栏窗口的像素宽度（或高度）为单位。宽度可以按如下方式返回和使用：

```r
width <- as.integer(tkwinfo("width", paned)) # or "height"
tcl(paned, "sashpos", 0, floor(0.75*width))
```

```
<Tcl> 54
```

### 笔记本

选项卡式笔记本容器由 `ttknotebook` 构造函数生成。笔记本页面可以通过 `ttknotebook` 的 add 子命令添加，或通过 ttknotebook 的 insert 子命令在某个页面之后插入。后者需要指定标签 ID，如下所述。通常，子组件将是用于容纳更复杂布局的容器。选项卡标签通过 text 和（可选的）image 选项进行配置，类似于 tklabel；如果给出 image，其位置由 compound 决定。子组件在笔记本页面内的位置通过 sticky 选项进行操作，类似于 tktgrid，值通过罗盘点指定。可以使用 padding 选项在子组件周围添加额外的填充。

### 标签标识符

笔记本的许多命令都需要指定所需的选项卡。可以通过索引（从 0 开始）给出；通过值 "current" 或 "end"；通过添加到选项卡的子对象（作为 R 对象或 ID）；或以 "x,y" 形式的 x-y 坐标给出（可能通过绑定找到）。

为了说明，如果 notebook 是 ttknotebook 对象，则这些命令将添加页面（参见图 18.8）：

```r
icon_file <- system.file("images", paste("help", "gif", sep="."), package = "gWidgets")
icon_name <- "::tcl::helpIcon"
tkimage.create("photo", icon_name, file = icon_file)
#
page2_label <- tklabel(notebook, text = "Page 2")
tkadd(notebook, page2_label, sticky = "nswe", text="label 2",
image = icon_name, compound = "right")
## put page 1 label first (a tabID of 0; use tclinsert
page1_label <- tklabel(notebook, text = "Page 1")
tclinsert(notebook, 0, page1_label, sticky = "nswe",
text = "label 1")
```

有几个有用的子命令可用于从笔记本对象提取信息。例如，index 用于返回页面索引（从 0 开始），tabs 用于返回页面 ID，select 用于选择显示的页面，forget 用于从笔记本中删除页面。（无法在选项卡上放置关闭图标）。除了 tabs，这些命令都需要指定标签 ID。

```r
tcl(notebook, "index", "current") # current page for tabID
```

```
<Tcl> 1
```

```r
length(as.character(tcl(notebook,"tabs"))) # number of pages
```

```
[1] 2
```

```r
tcl(notebook, "select", 0)        # select by index
tcl(notebook, "forget", page1_label) # "forget" removes a page
tcl(notebook, "add", page1_label)    # can be managed again.
```

只要启用了遍历，就可以通过键盘操作笔记本状态。可以通过以下方式完成：

```r
tcl("ttk::notebook::enableTraversal", notebook)
```

如果启用，则会实现 control-tab 等快捷键以移动到下一个选项卡。如果添加或插入新页面时使用了 underline 选项（接受整数值，从 0 开始，指定标签中哪个字符下划线），则会为该字母添加键盘加速键。

### 绑定

除了常规事件外，笔记本小部件在选择新选项卡后还会生成 <<NotebookTabChanged>> 虚拟事件。

Tk 中的笔记本容器有一些局限性。例如，没有优雅地管理过多选项卡的机制，不像 GTK+ 那样；同样，也没有像 Qt 那样轻松实现关闭图标的方法。

