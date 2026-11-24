

用户可以单击以展开或折叠树的一部分。这些操作分别触发 row-expanded 和 row-collapsed 信号的发射。

### 示例 9.7：简单的树显示

这里，我们演示了将 GtkTreeView 应用于层次数据显示的方法。我们将使用从 Cars93 数据集中构建的、在示例 9.6 中建立的模型。在该示例中，我们从数据帧定义了一个简单的树存储，包含制造商层级和不同汽车的品牌。下文将该模型称为 tstore。

创建基本视图与之前介绍的矩形数据的视图类似。

```
view <- gtkTreeView()
view$InsertColumnWithAttributes(0, "Make",
                                gtkCellRendererText(), text = 0)
```

```
[1] 1
```

```
view$setModel(model)
```

为演示 GtkTreeView 支持层次模型和平面表格模型，我们将创建一个类似的 RGtkDataFrame 并将其设置到视图上：

```
model <- RGtkDataFrame(Cars93[, "Model", drop=FALSE])
view$setModel(model)
```

## 9.3 基于模型的组合框

在 8.3 节中讨论了基本的组合框用法；在此，我们讨论使用显式数据模型来存储菜单项的更灵活、更复杂的方法。项数据是表格形式的，尽管仅限于单列。因此，GtkTreeModel 仍然是合适的模型，RGtkDataFrame 通常是首选的实现。

要基于用户创建的模型构建 GtkComboBox，应将模型传递给构造函数 gtkComboBox。该模型可以通过 setModel 方法更改或设置，并由 getModel 返回。与 GtkTreeViewColumn 类似，GtkComboBox 实现了 GtkCellLayout 接口，因此将模型值的渲染委托给打包到组合框中的 GtkCellRenderer 实例。

getActiveIter 返回一个列表，包含指向模型中当前选定行的迭代器。如果未选定任何行，列表的 retval 组件为 FALSE。setActiveIter 按迭代器设置当前选定的项。如前所述，getActive 和 setActive 方法的行为与基于 0 的索引类似。

### 示例 9.8：带记忆功能的组合框

本示例使用可编辑的组合框作为 R 帮助系统的简单界面。在此过程中，我们记录用户搜索页面的次数。

我们的组合框模型将是一个带有三列的 `RGtkDataFrame` 实例：函数名、描述访问次数的字符串，以及用于记录访问次数的整数。

```
model <- RGtkDataFrame(data.frame(filename = character(0),
 visits = character(0),
 nvisits = integer(0),
 stringsAsFactors = FALSE))
```

如前一章所介绍，GtkComboBoxEntry 小部件扩展了 GtkComboBox，为用户提供一个用于输入任意值的输入框小部件。要在树模型之上构建组合框输入框，应将模型以及保存文本项标签的列索引传递给 gtkComboBoxEntry 构造函数。无需为显示文本创建单元格渲染器，因为输入框依赖于文本标签并因此强制显示它们。当然，仍然可以为其他模型列添加单元格渲染器。我们使用此模型创建组合框，并将第一列用于文本：

```
combo_box <- gtkComboBoxEntryNewWithModel(model,
 text.column = 0)
```

目前无法将提示信息添加到组合框的下拉元素中，就像对 treeview 所做的那样。相反，我们借鉴流行的 Web 浏览器界面，将关于访问次数的文本信息添加到下拉菜单中。这要求我们打包一个新的单元格渲染器，以配合 gtkComboBoxEntry 小部件提供的原始标签：

```
cell_renderer <- gtkCellRendererText()
combo_box$packStart(cell_renderer)
combo_box$addAttribute(cell_renderer, "text", 1)
cell_renderer['foreground'] <- "gray50"
cell_renderer['ellipsize'] <- "end"
cell_renderer['style'] <- "italic"
cell_renderer['alignment'] <- "right"
```

每次请求帮助页面时都会调用此辅助函数。它首先更新访问信息，选择文本以便下次更轻松地编辑，然后调用帮助。

```
callHelpFunction <- function(combo_box, value) {
 model <- combo_box$getModel()
 ind <- match(value, model[,1, drop=TRUE])
 nvisits <- model[ind, "nvisits"] <- model[ind, "nvisits"]+1
 model[ind, "visits"] <-
   sprintf(ngettext(nvisits, "%s visit", "%s visits"), nvisits)
 ## select for easier editing
 combo_box$getChild()$selectRegion(start = 0, end = -1)
 help(value)
}
gSignalConnect(combo_box, "changed",
  f = function(combo_box, ...) {
    if(combo_box$getActive() >= 0) {
      value <- combo_box$getActiveText()
      callHelpFunction(combo_box, value)
    }
  })
```

当用户在输入框中输入新值时，我们需要检查是否之前访问过该项。如果没有，则将该值添加到我们的模型中。

```
gSignalConnect(combo_box$getChild(), "activate",
  f = function(combo_box, entry, ...) {
    value <- entry$getText()
    if(any(value == combo_box$getModel()[, 1])) {
      model <- combo_box$getModel()
      tmp <- data.frame(filename = value, visits = "",
                        nvisits = 0,
                        stringsAsFactors = FALSE)
      model$appendRows(tmp)
    }
    callHelpFunction(combo_box, value)
  },
  data = combo_box)
```

我们将其放入带有标签的最小 GUI 中：

```
window <- gtkWindow(show = FALSE)
window['border-width'] <- 15
hbox <- gtkHBox(); window$add(hbox)
hbox$packStart(gtkLabel("Help on:"))
hbox$packStart(combo_box, expand = TRUE, fill = TRUE)
#
window$show()
```

另一种方法是使用接下来介绍的 GtkEntry 的补全支持，但我们将其留给读者作为练习。

## 9.4 带补全功能的文本输入框小部件

通常，可能的选项数量太多，无法在组合框中列出。一个例子是基于 Web 的搜索引擎：可能的搜索词虽然已知且数量有限，但太多，无法列出。自动补全文本输入框已成为组合框的替代方案，可以描述为一种动态组合框输入框小部件。当用户输入字符串时，与该字符串部分匹配的内容会显示在从输入框下拉的菜单中。

GtkEntryCompletion 对象在 GTK+ 中实现文本补全。实例通过 gtkEntryCompletion 构造。底层数据库是 GtkTreeModel，例如 RGtkDataFrame，通过 setModel 方法。要将 GtkEntryCompletion 连接到实际的 GtkEntry 小部件，请在 GtkEntry 上调用 setCompletion 方法。text-column 属性指定包含补全候选项的列。

有几个属性可以调整以定制补全功能；我们提及其中一些。将 inline-selection 属性设置为 TRUE 会在滚动补全项时将顶部补全建议内联放置到输入框中；inline-completion 会自动将公共前缀添加到输入框小部件；popup-single-match 是一个逻辑值，指示在单个匹配时是否显示弹出窗口；minimum-key-length 接受一个整数，指定在检查补全之前输入框中所需的字符数（默认值为 1）。

默认情况下，数据模型中以不区分大小写的方式与输入框小部件当前值匹配的行会被显示。可以通过 setMatchFunc 方法设置新的 R 函数来覆盖此匹配函数。该函数的签名为：补全对象、来自输入框小部件的字符串（小写）、指向模型中某行的迭代器，以及可选的用户数据（通过 setMatchFunc 方法的 func.data 参数传递）。此回调应根据该行是否应显示在补全集中而返回 TRUE 或 FALSE。

### 示例 9.9：带补全功能的文本输入框

本示例说明向文本输入框添加文本输入框的步骤。

我们创建一个带有补全数据库的输入框：

```
entry <- gtkEntry(); completion <- gtkEntryCompletion()
entry$setCompletion(completion)
```

我们将使用一个 RGtkDataFrame 实例作为补全模型，为示例选取一个方便的名称列表。我们在补全对象上设置模型和文本列索引，然后设置一些属性以定制补全处理方式：

```
model <- RGtkDataFrame(state.name)
completion$setModel(model)
completion$setTextColumn(0)
completion['inline-completion'] <- TRUE
completion['popup-single-match'] <- FALSE
```

