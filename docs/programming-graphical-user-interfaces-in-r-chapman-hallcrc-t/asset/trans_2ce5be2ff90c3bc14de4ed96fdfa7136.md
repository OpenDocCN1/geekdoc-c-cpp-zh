

用于属性定义。初始化函数，作为 `.initialize` 参数传递，每当创建类的实例时都会被调用，此时任何属性都尚未设置。它将新创建的类实例作为其唯一参数。

在我们的示例中，下一步是创建 RGtkTransformedScale 的实例，并在 value-changed 信号上注册一个处理程序，该处理程序将使用转换后的值作为 alpha 设置来绘制图表：

```
adj <- gtkAdjustment(0.5, 0.15, 1.00, 0.05, 0.5, 0)
s <- gObject(tform_scale_type, adjustment = adj,
             expr = expression(x^3))
gSignalConnect(s, "value_changed", function(scale) {
  plot(ma_data, col = rgb(0,0,0, scale$getTransformedValue()),
       xlab = "Replicate 1", ylab = "Replicate 2",
       main = "Expression levels of WT at time 0", pch = 19)
})
```

任何 GObject 类的实例都可以使用 gObject 函数创建。对象创建时，expr 属性的值被设置为 R 表达式 x^3。信号处理程序现在调用新的 getTransformedValue 方法，而不是原始版本中的 getValue。ma_data 对象是一个点矩阵，旨在模拟来自微阵实验两个重复的表达值。

我们通过将滑块和图形设备放置在窗口中来完成示例：

```
win <- gtkWindow(show = FALSE)
da <- gtkDrawingArea()
vbox <- gtkVBox()
vbox$packStart(da)
vbox$packStart(s, FALSE)
win$add(vbox)
win$setDefaultSize(400, 400)
#
require(cairoDevice)
asCairoDevice(da)
#
win$showAll()
par(pty = "s")
s$setValue(0.7)
```

## 第三部分

## qtbase 包

## 12.1 Qt 库

Qt 是一个开源的跨平台应用程序框架，或许最以其小部件工具包而闻名。Qt 的功能分为大约十几个模块。我们重点介绍一些更重要和更有趣的模块：

- **核心** 基础实用程序、集合、线程、I/O 等
- **图形界面** 用于图形用户界面的小部件、模型等
- **OpenGL** OpenGL 上的便捷层（例如，2-D 绘图 API）
- **WebKit** 可嵌入的 HTML 渲染器（与 Safari、Chrome 共享）

其他模块包括用于网络、XML、SQL 数据库、SVG 和多媒体的功能。但是，R 包已经提供了其中许多功能。

Qt 的历史始于 1991 年的 Haavard Nord 和 Eirik Chambe-Eng，随后是 Trolltech 公司，直至 2008 年。它现在由诺基亚（一家主要的手机制造商）所有。虽然它最初并非在每个平台上都可作为开源软件使用，但第 4 版普遍根据 GPL 发布。随着 Qt 4.5 的发布，诺基亚还将 Qt 放在 LGPL 下，因此它也可用于专有软件。使用 Qt 开发的流行软件包括通信应用程序 Skype 和 Linux 的 KDE 桌面。RStudio 的桌面版本使用 QtWebKit 小部件在桌面上呈现跨平台 Web 应用程序。本书假设使用 Qt 4.7.3 版本，并应在 4.x 系列的其余版本中保持兼容。

Qt 使用 C++ 开发，并带有需要一种名为 Meta Object Compiler（MOC）的特殊预处理器的扩展。MOC 允许在定义信号、槽（信号处理程序）和属性时使用便捷的语法，这些信号、槽和属性的行为与 GTK+ 的非常相似。

有许多语言提供了与 Qt 的绑定，R 就是其中一种语言。qtbase 包与库的每个模块进行交互。正如其名称所示，qtbase 为许多提供 Qt 高级特殊用途接口的 R 包奠定了基础。qtpaint 包扩展了 qtGraphicsView 画布，以更好地支持交互式统计图形。功能包括：分层缓冲策略、用于将用户操作映射到数据的高效空间查询，以及针对统计图表优化的 OpenGL 渲染器。mosaic 包为 qtpaint 提供了类似于 lattice 包的接口。canvas 包在 qtpaint 基础上构建，提供一组高级交互式图表，其理念类似于 GGobi。qtutils 实现了一些通用实用程序，包括对象浏览器小部件、R 控制台小部件以及基于 qtGraphicsView 的常规 R 图形设备。

虽然 qtbase 尚不如 tcltk 和 Rgtk2 成熟，但我们将其纳入本书，因为 Qt 在 GUI 功能方面与 GTK+ 相比具有优势，并在几个其他方面表现出色，包括其快速图形画布和 WebKit Web 浏览器的集成。此外，Qt 作为一个商业支持的软件包，对其 API [2] 有详尽的文档，包括许多 C++ 示例。然而，C++ 和 Qt 的复杂性可能给 R 用户带来一些挑战。特别是，开发人员应具有扎实的面向对象编程基础，并对内存管理有基本了解。

qtbase 包可从 CRAN 获得。该包依赖于 Qt 框架，可从 http://qt.nokia.com/ 作为二进制安装包获得。在加载 qtbase 之前，如果框架尚未存在，会自动尝试安装它。

[1] 存在 GTK+ WebKit 移植版，但它未随 GTK+ 本身一起提供。

[2] 诺基亚公司。http://doc.qt.nokia.com/.

## 12.2 入门示例

作为使用 qtbase 编程 GUI 的概要，我们展示了一个允许用户输入日期的简单对话框。本示例之后将详细介绍这些概念。

该包可以像任何其他 R 包一样加载：

```
library(qtbase)
```

**构造函数。** 与所有其他工具包一样，Qt 小部件是对象，并且对象是通过构造函数创建的。对于我们的 GUI，我们有四个基本小部件：一个用作容器以容纳其他小部件的小部件、一个标签、一个单行编辑区域和一个按钮。

![](img/b954c997605e3b9e63bd4fa3699aae4a_237_0.png)

图 12.1：从用户处收集日期的示例 GUI 截图。

```
window <- Qt$QWidget()
label <- Qt$QLabel("Date: ")
edit <- Qt$QLineEdit()
button <- Qt$QPushButton("Ok")
```

构造函数不在全局环境中，而是在 Qt 环境中，这是从 qtbase 命名空间导出的一个对象。因此，使用 $ 查找运算符。

Qt 中的小部件具有指定对象状态的各种属性。例如，windowTitle 属性控制顶级小部件的标题：

```
window$windowTitle <- "An example"
```

Qt 对象表示为扩展的 R 环境，每个属性都是环境的成员。上面调用的 $ 函数只是环境的那个函数。

方法调用指示对象执行某些行为。与属性一样，方法可从实例环境访问。例如，QLineEdit 小部件支持输入掩码，可将用户输入限制为特定语法。对于日期，我们可能希望值采用“年-月-日”的形式。这将使用“0000-00-00”指定，如查询 QLineEdit 的帮助页面所示。要设置输入掩码，我们有：

```
edit$setInputMask("0000-00-00")
```

布局管理器 Qt 使用单独的布局管理器对象来组织小部件。这与 Java/Swing 和 tcltk 类似，但与 Rgtk2 不同。布局管理器将在第 13 章中更详细地讨论，但在此示例中，我们将使用网格布局来组织我们的小部件。将子小部件放置到网格中是通过 addWidget 方法完成的，并需要按索引和跨度指定子项将占据的单元格：

```
layout <- Qt$QGridLayout()
```

```
layout$addWidget(label, row = 0, column = 0,
 rowSpan = 1, columnSpan = 1)
layout$addWidget(edit, 0, 1, 1, 1)
layout$addWidget(button, 1, 0, 1, 1)
```

我们需要将布局附加到小部件窗口：

```
window$setLayout(layout)
```

最后，要查看我们的 GUI（图 12.1），必须调用其 show 方法。

```
window$show()
```

### 回调

回调。与其他 GUI 工具包一样，交互性是通过连接到特定信号的回调来实现的。为了响应按钮的单击，程序员使用 qconnect 函数将处理程序附加到 clicked 信号。该函数需要对象、信号名称和处理程序。这里，我们打印“Date”字段中存储的值。

```
handler <- function() print(edit$text)
qconnect(button, "clicked", handler)
```

我们将在 12.6 节中更完整地讨论回调。

### 面向对象支持

QLineEdit 可以验证文本输入，我们希望验证输入的日期。有一些内置验证器。为此，可以使用正则表达式验证器，但要编写足够健壮的表达式会很困难。相反，我们尝试使用 R 的 as.Date 函数将字符串值强制转换为日期，格式为 "%Y-%m-%d"。在 GTK+ 中，验证将由信号处理程序或其他回调实现。但是，由于 C++ 是面向对象的，Qt 期望程序员从 QValidator 派生一个新类，并将实例传递给 QLineEdit 上的 setValidator 方法。

可以使用 qtbase 定义 C++ 类的 R 子类。有关使用类和方法的更多详细信息将在 12.8 节中提供。对于此任务，我们需要扩展 QValidator 并重写其 validate 虚方法。qsetClass 函数定义一个新类：

```
qsetClass("DateValidator", Qt$QValidator,
 function(parent = NULL) {
 super(parent)
 })
```

要重写 validate，我们调用 qsetMethod：

```
qsetMethod("validate", DateValidator, function(input, pos) {
 if (grepl("^[0-9]{4}-[0-9]{2}-[0-9]{2}$", input))
 return(Qt$QValidator$Acceptable)
 else if (is.na(as.Date(input, format="%Y-%m-%d")))
```

