

与方法相比，槽的优势在于槽会暴露给 Qt 元对象系统。这意味着槽可以从另一个动态环境中调用，例如在 QScript 模块中运行的 JavaScript，或通过 qDBus 模块通过 D-Bus 调用。如果我们使用自动连接功能（参见第 12.10 节），还需要将槽用作用 QtDesigner 构建的 GUI 的信号处理程序。

### 定义属性

前面介绍过，属性是一个由 getter 和 setter 封装的自描述字段。我们可以使用 qsetProperty 函数在任何类上定义属性。以下是最简单的用法：

```
qsetProperty("property", SubClass)
```

现在可以像访问其他属性一样访问 property；例如：

```
instance <- SubClass()
instance$property    # initially NULL
```

```
NULL
```

```
instance$property <- "value"
instance$property
```

```
[1] "value"
```

不过，Qt 并未将属性实际暴露给动态系统，例如仅理解 Qt 类型的 QScript JavaScript 引擎。要导出属性，必须提供 type 参数，这将在后面介绍。

默认情况下，属性值实际上作为对象中的（私有）字段存储，命名格式为 ".property"。我们可以通过将 getter 和/或 setter 函数分别传递给 read 和/或 write 参数来覆盖默认行为。例如：

```
qsetProperty("checkedProperty", SubClass, write=function(x) {
  if (is(x, "character"))
    stop("'checkedProperty' must be a character vector")
  this$.checkedProperty <- x
})
```

我们利用 setter 覆盖来检查传入值的有效性。如果将 NULL 传递为 write 参数，则属性为只读。我们可能还想覆盖 read 函数，用于属性仅依赖于其他属性或某些外部资源的情况。

要在设置属性时自动发出信号，可以将信号名称传递给 qsetProperty 的 notify 参数：

```
qsetSignal("propertyChanged", SubClass)
qsetProperty("property", SubClass, notify = "propertyChanged")
```

如果类派生自 QObject（如任何小部件），我们可以指定属性的 C++ 类型，以将其暴露给 Qt 元对象系统：

```
qsetProperty("typedProperty", SubClass, type = "QString")
```

```
tail(qproperties(SubClass()), 1)
```

```
typedProperty QString\\x84\\x9c\\x0\\020 TRUE TRUE
```

现在，该类型通过通用 qproperties 函数暴露。指定类型可启用 Qt 属性的所有功能。

## 示例 12.1：工作区对象监视器

Qt 提供 QFileSystemWatcher 类用于监视底层文件系统的更改。在此，我们创建一个类似组件来监视全局工作区的更改。使用 gwidgets（参见示例 4.9），我们实现了观察者模式以通知监听器工作区的更改。使用 Qt，我们可以利用现有的信号框架。本示例仅演示监视器；视图的实现留给示例 15.1。

我们的基本模型继承自 QObject 而非 QWidget，因为它没有图形表示——这项工作留给其视图：

```
qsetClass("WSWatcher", Qt$QObject, function(parent = NULL) {
  super(parent)
  updateVariables()
})
```

我们有两个主要属性：工作区对象列表和每个对象的摘要哈希，我们用它们进行比较。摘要由 digest 包生成，我们加载它：

```
library(digest)
```

我们在属性中存储摘要：

```
qsetProperty("digests", WSWatcher)
```

当添加新对象、删除对象或更改对象时，我们希望向模型的任何视图发出该事件信号。为此，我们定义如下新信号：

```
qsetSignal("objectsChanged", WSWatcher)
```

然后在定义 objects 属性时将此信号名称传递给 `notify` 参数，以便赋值会发出信号：

```
qsetProperty("objects", WSWatcher, notify = "objectsChanged")
```

为监视更改，我们跟踪旧对象的摘要值和名称：

```
qsetProperty("old_digests", WSWatcher)
qsetProperty("old_objects", WSWatcher)
```

我们的类定义了几个方法。我们需要一个方法来更新变量列表。此实现仅将当前工作区对象的摘要与缓存列表进行比较。如果存在差异，我们会更新对象，进而发出变更信号。

```
qsetMethod("updateVariables", WSWatcher, function() {
  x <- sort(ls(envir = .GlobalEnv))
  obs <- sapply(mget(x, .GlobalEnv), digest)
  if((length(obs) != length(digests)) ||
     length(digests) == 0 ||
     any(obs != digests)) {
    this$old_digests <- digests  # old
    this$old_objects <- objects  # update cache
    this$digests <- obs          # emits signal
    this$objects <- x
  }
  invisible()
})
```

为方便该类的任何用户，我们定义了另外两个方法：一个用于指示哪些对象已更改，另一个用于指示哪些对象已添加：

```
qsetMethod("changedVariables", WSWatcher, function() {
  changed <- setdiff(old_digests, digests)
  old_objects[old_digests %in% changed]
})
```

```
qsetMethod("addedVariables", WSWatcher, function() {
  added <- setdiff(digests, old_digests)
  objects[digests %in% added]
})
```

最后，我们按需安排调用更新函数。如果工作区大小适中，使用任务回调是一种合理的策略：

```
watcher <- WSWatcher()  # an instance
addTaskCallback(function(expr, value, ok, visible) {
  watcher$updateVariables()
  TRUE
})
```

另一种替代方案是使用定时器定期调用 updateVariables 方法：

```
timer <- Qt$QTimer()
timer$setSingleShot(FALSE) # or TRUE for run once
qconnect(timer, "timeout", function() watcher$updateVariables())
timer$start(as.integer(3*1000)) # 3 seconds
```

为示例，我们将处理程序连接到 objectsChanged 信号，并期望在工作区中创建 new_object 时调用该处理程序：

```
qconnect(watcher, "objectsChanged", function()
 message("workspace objects were updated"))
new_object <- "The change should be announced"
```

```
workspace objects were updated
```

## 12.9 QWidget 基础

下一节讨论的小部件从基类 QObject 和 QWidget 类继承了许多属性和方法。QObject 类是基类，构成对象层次结构的基础。它实现了事件处理和属性系统。QWidget 类是所有小部件的基类，实现了它们的共享功能。

构造时，小部件不可见，以便可以在幕后配置它们。visible 属性控制小部件是否可见。

```
widget <- Qt$QWidget()
widget$visible
```

```
[1] FALSE
```

show 和 hide 方法分别是使小部件可见和不可见的相应便捷函数。

```
widget$show()
widget$visible
[1] TRUE
widget$hide()
widget$visible
[1] FALSE
```

QWidget 上的 print 有 S3 方法，会调用 show。每当显示小部件时，其所有子项也会变为可见。raise 方法会将窗口提升到窗口堆栈的顶部。

同样，enabled 属性控制小部件是否对用户输入（包括鼠标事件）敏感。

```
button <- Qt$QPushButton("button")
button$enabled <- FALSE
```

同一时间只能有一个小部件拥有键盘焦点。用户通过 Tab 键导航或鼠标单击转移焦点（尽管可以自定义此行为，参见 focusPolicy）。当小部件拥有焦点时，其 focus 属性为 TRUE。该属性为只读；通过调用小部件的 setFocus 方法以编程方式将焦点转移到小部件。

Qt 提供了多种机制供用户查询小部件的用途和用途说明。工具提示作为字符串存储在 toolTip 属性中，当鼠标悬停在小部件上时可能会显示。同样，statusTip 属性保存一个字符串，用于在状态栏中显示而不是在弹出窗口中。最后，Qt 提供了一个“这是什么？”工具，用于响应查询（例如，当小部件有焦点时按下 SHIFT+F1）显示 whatsThis 属性中的文本。

除顶级窗口外，小部件的位置和大小由布局算法自动确定；参见第 13 章。要指定顶级窗口的大小，请操作 size 属性，该属性持有一个 QSize 对象：

```
widget$size <- qsize(400, 400)
# or
widget$resize(400, 400)
widget$show()
```

我们使用 qtbase 包实现的 qsize 便捷函数创建 QSize 对象。resize 方法是另一个便捷快捷方式。我们通常应在显示窗口之前配置窗口大小，因为这有助于窗口管理器将窗口放置在最佳位置。

### 字体

Qt 中的字体由 QFont 类表示。qtbase 包为 QFont 定义了一个名为 qfont 的便捷构造函数。构造函数接受一个系列，例如 helvetica；pointsize，一个整数；weight，一个枚举值，例如 Qt$QFont$Light（或 Normal、DemiBold、Bold 或 Black）；以及字体是否应斜体，作为逻辑值。默认值从应用程序字体获取，由 Qt$qApplication$font() 返回。

例如，我们可以使用以下方式从 Helvetica 系列创建一个 12 点、粗体、斜体字体：

