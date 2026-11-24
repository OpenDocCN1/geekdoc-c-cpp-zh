

该包还提供了函数 `tclArray` 来存储 Tcl 变量数组。常规列表方法 `[` 和 `$` 及其赋值形式也可用于数组，但值仅通过名称引用，而非索引：

```
x <- tclArray()      # no init
x$one <- 1; x[[2]] <- 2   # $<- and [[<-
x[[1]]             # no match by index
```

```
NULL
```

```
names(x)          # the stored names
```

```
[1] "2" "one"
```

```
x[['?']]            # match by name, not index
```

```
<Tcl> 2
```

## 命令

在按钮的定义中我们看到了：

```
button <- ttkbutton(button_frame, text = "Click")
#
handler <- function() {
  msg <- sprintf("Hello %s", tclvalue(text_var))
  print(msg)
}
tkconfigure(button, command = handler)
```

按钮小部件用于启动某些操作或命令，command 选项用于指定此内容。这可以作为函数或表达式给出，尽管我们仅说明前者。命令通过在按钮上单击并释放鼠标、在按钮获得焦点时按空格键，或调用小部件的 ttkbutton invoke 子命令来触发。

command 选项适用于许多小部件，但它不是调用函数的唯一方式，因为 Tk 还允许我们绑定到各种类型的事件（例如，按钮单击）。有关 tcltk 中回调的更多内容将在第 17.4 节中解释。

## 主题

如前所述，较新的主题小部件具有一个样式，该样式根据小部件的状态确定其绘制方式。将样式属性与小部件分离，而不是为每个小部件构建设置这些属性，这使得更改 GUI 的外观变得更加容易，也更容易维护代码。一组样式构成一个主题。可用的主题取决于系统。默认主题允许 GUI 具有操作系统的原生外观和感觉。（对于较旧的 Tk 小部件，情况绝非如此）。

在我们的示例中，顶级窗口通过以下命令在其内部立即打包了一个框架：

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
tkpack(frame, expand = TRUE, fill = "both")
```

tkpack 的参数设置为使框架扩展并填充顶级窗口分配的所有空间。由于顶级窗口不是主题小部件，不这样做可能会留下奇怪的视觉效果，请参见图 17.2。

![](img/b954c997605e3b9e63bd4fa3699aae4a_360_0.png)

图 17.2：主题对话框与非主题对话框的比较。非主题对话框（右侧）不使用内部 ttkframe，除了没有填充外，颜色也不匹配。

没有内置命令来返回主题，因此我们使用 .Tcl 调用适当的 names 子命令：

```
.Tcl("ttk::style theme names")
```

```
<Tcl> clam alt default classic
```

use 子命令用于设置主题：

```
.Tcl("ttk::style theme use clam")
```

## 主题小部件的状态

主题小部件（具有 ttk 构造函数的小部件）具有一个状态，用于确定在绘制小部件时应用哪个样式。这些状态可以通过 state 命令调整，并通过 instate 命令查询。例如，要查看按钮小部件 b 是否具有焦点，我们有：

```
as.logical(tcl(button, "instate", "focus"))
```

```
[1] FALSE
```

要将小部件设置为对用户输入不敏感，我们有：

```
tcl(button, "state", "disabled") # not sensitive
```

```
<Tcl> !disabled
```

状态是位，可以通过在值前加 ! 来取反：

```
tcl(button, "state", "!disabled") # sensitive again
```

```
<Tcl> disabled
```

完整的状态列表在 ttk::widget 的手册页中。

主题的编写将不予介绍，但在示例 18.5 中我们展示了如何为按钮创建新样式。该主题在 Roseman 的 Tk 教程中有详细介绍。

## 窗口属性和状态：tkwinfo

对于小部件，函数 tkget 用于获取其选项的值。如果它是主题小部件，则实例命令返回其状态值。

要查询小部件所在窗口的值，使用 tkwinfo 函数。当小部件被映射时，它们渲染到的“窗口”具有属性，例如类或大小。tcltk 提供了一些子命令，但绝非穷尽。相反，可以将子命令作为参数传递给 tkwinfo。如果子命令的 API 形式为

```
winfo subcommand_name window
```

tkwinfo 的规范顺序相同（小部件不是第一个参数）。例如，标签的类³由 class 子命令返回：

```
tkwinfo("class", label)
```

```
<Tcl> TLabel
```

在此示例中，窗口（即 label）可以作为 R 对象或通过其字符 ID 指定。这很有用，因为某些函数的返回值是 ID。例如，children 子命令返回 ID。下面的 as.character 函数将这些强制转换为 ID 向量。

```
(children <- tkwinfo("children", window))
```

```
<Tcl> .4.1 .4.2
```

```
sapply(as.character(children), function(i) tkwinfo("class", i))
```

³小部件的类更像是一个属性，不应与面向对象意义上的 class 混淆。类在内部用于绑定和样式。

```
$'.4.1'
<Tcl> TButton
```

```
$'.4.2'
<Tcl> TButton
```

有几种可能的子命令。这里列出其中几个。`tkwinfo` geometry 子命令以 width x height + x + y 的形式返回小部件窗口的位置和大小；子命令 `tkwinfo` height、`tkwinfo` width、`tkwinfo` x 或 `tkwinfo` y 可用于仅返回这些部分。`tkwinfo` exists 命令如果窗口存在则返回 1（TRUE），否则返回 0；`tkwinfo` ismapped 子命令如果窗口当前被映射（绘制）则返回 1 或 0；`tkwinfo` viewable 子命令类似，但它检查所有父窗口是否也被映射。

为了遍历小部件层次结构，我们可以使用 `tkwinfo` parent 子命令，它返回组件的直接父级；`tkwinfo` toplevel，它返回顶级窗口的 ID；以及 `tkwinfo` children，如果对象是容器（例如顶级窗口），它返回所有直接子组件的 ID。

## 颜色和字体

颜色和字体通常通过主题指定，但有时希望对其进行自定义。

标签颜色可以通过其 foreground 属性设置。颜色可以通过名称指定（用于常见颜色），或通过 Web 编程中常见的十六进制 RGB 值指定。

```
tconfigure(label, foreground = "red")
tkconfigure(label, foreground = "#00aa00")
```

要查找十六进制 RGB 值，可以使用 `rgb` 函数从 [0,1] 的强度创建 RGB 值。`R` 函数 `col2rgb` 可以将命名颜色转换为 RGB 值。`as.hexmode` 函数将以十六进制表示法显示整数。

在示例 19.2 中，我们展示了如何修改样式（而不是 foreground 选项）来更改输入小部件中的文本颜色。

## 字体

字体比颜色稍微复杂一些。Tk 8.5 版本遵循集中样式选项的做法，以保持一致性、易于维护代码和易于主题化，这使得更改单个小部件的字体属性变得更加困难。要为标签设置字体，而不是指定字体属性，我们使用预定义的字体名称配置字体选项，例如

```
tconfigure(label, font = "TkFixedFont")
```

### 表 17.1：主题定义的标准字体名称。

| 标准字体名称 | 描述 |
|---|---|
| TkDefaultFont | 所有未另行指定的 GUI 项目的默认字体 |
| TkTextFont | 文本小部件的字体 |
| TkFixedFont | 等宽字体 |
| TkMenuFont | 菜单栏字体 |
| TkHeadingFont | 列标题的字体 |
| TkCaptionFont | 标题字体（对话框） |
| TkSmallCaptionFont | 较小的标题字体 |
| TkIconFont | 图标和文本字体 |

“TkFixedFont”值是标准字体名称之一，在此情况下用于使用等宽字体。标准名称的完整列表在表 17.3 中提供。每个主题相应地设置这些默认值。

## 使用 tkfont.create

tkfont.create 函数可用于创建新字体，如以下命令所示：

```
tkfont.create("our_font", family = "Helvetica", size = 12,
weight = "bold")
```

```
<Tcl> our_font
```

```
tkconfigure(label, font = "our_font")
```

由于字体系列取决于系统，只有“Courier”、“Times”和“Helvetica”保证存在。函数 tkfont.families 返回安装中可用字体系列的列表。图 17.3 显示了 Mac OS X 机器上一些可用字体系列的显示。详情请参见示例 20.7。

tkfont.create 的参数是可选的。size 参数指定像素大小。weight 参数可用于指定“bold”或“normal”。此外，slant 参数可用于指定 roman（正常）或“italic”。最后，underline 和 overstrike 可以设置为 TRUE 或 FALSE 值。

## 字体度量

平均字符大小在设置某些组件的宽度和高度时很重要。（例如，文本小部件以行而非像素指定其高度。）可以使用 tkfont.measure 和 tkfont.metrics 查找这些大小。尽管比例字体的平均文本大小有所不同，但通常使用 M 字符的大小。

```
font_measure <- tcl("font", "measure", "TkTextFont", "M")
font_width <- as.integer(tclvalue(font_measure))
```

