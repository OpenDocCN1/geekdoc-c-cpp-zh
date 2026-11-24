
"getOpenFileNames", "getExistingDirectory", 和 "getSaveFileName"。

要打开一个文件名，我们会有：

```
filename <- Qt$QFileDialog$getOpenFileName(NULL,
"Open a file...", getwd())
```

它们都以父组件、标题和目录作为初始参数。其他参数允许我们设置过滤器等。对于基本用途，它们几乎和 R 的 file.choose() 函数一样易于使用。如果选中了文件，filename 将包含文件的完整路径；否则它将为 NULL。

要允许多选，请调用该方法的复数形式：

```
filenames <- Qt$QFileDialog$getOpenFileNames(NULL,
"Open file(s)...", getwd())
```

要选择用于保存的文件名，我们有：

```
filename <- Qt$QFileDialog$getSaveFileName(NULL,
"Save as...", getwd())
```

要选择目录，

```
dirname <- Qt$QFileDialog$getExistingDirectory(NULL,
"Select directory", getwd())
```

要按文件扩展名指定过滤器，我们使用“名称过滤器”。名称过滤器的形式为 Description (*.ext *.ext2)，不带逗号，这将匹配扩展名为 .ext 或 .ext2 的文件。可以通过用两个分号分隔多个过滤器来使用。例如，这将是 R 用户的自然过滤器：

```
name_filter <- paste("R files (*.R *.Rdata)",
"Sweave files (*.Rnw)",
"All files (*.*)",
sep=";")
```

filenames <- Qt$QFileDialog$getOpenFileNames(NULL,
"Open file(s)...", getwd(), name_filter)

尽管静态函数提供了大部分功能，但要完全配置对话框，可能需要显式构造和操作对话框实例。静态方法中不可用的选项示例包括历史记录（之前选中的文件名）、侧边栏快捷方式 URL 以及基于低级文件属性（如权限）的过滤器。

### 示例 14.1：文件对话框

我们构建一个用于打开 R 相关文件的对话框，使用上面选择的目录名作为历史记录：

```
dialog <- Qt$QFileDialog(NULL, "Choose an R file", getwd(),
name_filter)
dialog$fileMode <- Qt$QFileDialog$ExistingFiles
dialog$setHistory(dirname)
```

对话框的执行方式与其他对话框相同。要获取指定的文件，请调用 selectedFiles：

```
if(dialog$exec())
print(dialog$selectedFiles())
```

### 其他选择器

Qt 提供了几种用于选择特定类型项目的其他对话框类型。这些包括用于选择颜色的 QColorDialog 和用于选择字体的 QFontDialog。这些特殊情况的对话框在此不再进一步讨论。

## 14.2 标签

如前面许多示例所示，Qt 中的基本标签是 QLabel 类的实例。Qt 中的标签是显示静态文本和图像的主要方式。文本标签最常见，构造函数接受一个文本字符串，可以是纯文本，也可以是用于富文本的 HTML。这里我们使用 HTML 来显示红色文本：

```
label <- Qt$QLabel("<font color="red">Red</font>")
```

默认情况下，QLabel 会猜测字符串是富文本还是纯文本。在上面的示例中，富文本格式是从标记中识别出来的。textFormat 属性可以覆盖此行为。

标签文本存储在 text 属性中。与文本布局相关的属性包括对齐方式、缩进（以像素为单位）、边距和自动换行。

## 14.3 按钮

如我们所见，Qt 中的普通按钮由 QPushButton 创建，它从 QAbstractButton（按钮的通用基类）继承了大部分功能。我们创建一个简单的“Ok”按钮：

```
button <- Qt$QPushButton("Ok")
```

与其他小部件一样，按钮可以被禁用，以便用户无法按下它：

```
button$enabled <- FALSE
```

这对于防止用户尝试执行不适用于应用程序当前状态的命令很有用。Qt 会更改渲染小部件（包括图标）以指示禁用状态。

### 信号

单击或以其他方式调用推送按钮时，通常会执行某个命令。QAbstractButton 类提供了 clicked 信号（按钮被激活时），以及 pressed 和 released 信号来跟踪按钮的按下和释放。例如，要用简单消息响应，我们可以有：

```
qconnect(button, "clicked", function() message("Ok clicked") )
```

### 图标和位图

按钮通常会装饰一个图标，作为按钮用途的视觉指示器。QIcon 类表示图标。可以为不同的大小和显示模式（正常、禁用、激活、选中）定义图标；然而，这通常不是必需的，因为 Qt 会根据需要调整图标。如我们所见，Qt 会自动将适当的图标添加到对话框中的标准按钮。直接使用 QPushButton 时，没有这种便利。对于我们的“Ok”按钮，我们可以从文件添加一个图标：

```
icon_file <- system.file("images/ok.gif", package="gWidgets")
button$icon <- Qt$QIcon(icon_file)
```

但是，一般来说，这与当前样式不一致。相反，我们需要从 QStyle 获取图标：

```
style <- Qt$QApplication$style()
button$icon <- style$standardIcon(Qt$QStyle$SP_DialogOkButton)
```

QStyle::StandardPixmap 枚举列出了样式应提供的所有可能图标。在上面的示例中，我们传递了对话框中“Ok”按钮的键。

我们也可以从 QPixmap 对象中的图像数据创建 QIcon。QPixmap 以高效于屏幕显示的方式存储图像。我们可以从文件加载位图，或创建空白图像并使用 Qt 绘图 API（本书不讨论）在其上绘制。另外，使用 qtutils 包，我们可以使用 R 图形引擎绘制位图。例如，以下代码使用 ggplot2 生成表示直方图的图标。首先，我们创建 Qt 图形设备（参见第 14.10 节）并使用 grid 绘制图标：

```
require(qtutils)
device <- QT()
grid::grid.newpage()
grid::grid.draw(ggplot2:::GeomHistogram$icon())
```

QPixmap 不应与 QImage 混淆，QImage 针对图像操作进行了优化，或者与基于矢量的 QPicture 混淆。

接下来，我们创建空白位图并将设备渲染到附加到位图的绘图上下文中：

```
pixmap <- Qt$QPixmap(device$sizeToSize())
pixmap$fill()
painter <- Qt$QPainter()
painter$begin(pixmap)
device$render(painter)
painter$end()
```

最后，我们在按钮中使用图标：

```
button <- Qt$QPushButton("Histogram")
button$setIcon(Qt$QIcon(pixmap))
```

## 14.4 复选框

QCheckBox 类实现了复选框。与 QPushButton 类一样，QCheckBox 扩展了 QAbstractButton。因此，QCheckBox 继承了 clicked、pressed 和 released 信号，并添加了 stateChanged 信号。

我们使用以下代码创建一个复选框以供演示：

```
checkbox <- Qt$QCheckBox("Option")
```

checked 属性指示按钮是否被选中：

```
checkbox$checked
```

```
[1] FALSE
```

有时，复选框具有既非选中也非未选中的不确定状态很有用。要启用此功能，请将 tristate 属性设置为 TRUE。在这种情况下，我们需要调用 checkState 方法来确定状态，因为它不再是布尔值，而是来自 Qt::CheckState 枚举。

每当按钮的选中状态发生变化时，就会发出 stateChanged 信号：

```
qconnect(checkbox, "stateChanged", function(state) {
  if (state == Qt$Qt$Checked)
    message("checked")
})
```

参数来自 Qt::CheckState 枚举；它不是逻辑向量。

### 复选框组

复选框和其他类型的按钮通常自然地分组为逻辑单元。框架小部件 QGroupBox 适用于以视觉方式表示这种分组。但是，QGroupBox 可以容纳任何类型的小部件，因此它没有按钮组的高级概念。QButtonGroup 对象（不是小部件）通过在幕后正式化按钮分组来填补这一空白。

为了演示（图 14.5），我们将构建一个按因子水平过滤数据集的界面。常见的设计是让每个因子水平对应组中的一个复选按钮。在我们的示例中，我们取 MASS 包的 Cars93 数据集中的 cylinders 变量。首先，我们创建 QGroupBox 作为按钮的容器：

```
window <- Qt$QWidget()
group_box <- Qt$QGroupBox("Cylinders:")
layout <- Qt$QVBoxLayout()
window$setLayout(layout)
```

接下来，我们创建按钮组：

```
btn_group <- Qt$QButtonGroup()
btn_group$setExclusive <- FALSE
```

默认情况下，按钮是互斥的，如单选按钮组。我们通过将 exclusive 属性设置为“FALSE”来禁用上述行为。

我们为“Cylinders”变量的每个水平添加一个按钮，同时添加到按钮组和组框小部件的布局中：

```
data(Cars93, package="MASS")
cylinders <- levels(Cars93$Cylinders)
sapply(seq_along(cylinders), function(i) {
    button <- Qt$QCheckBox(sprintf("%s Cylinders", cylinders[i]))
    layout$addWidget(button)
    btn_group$addButton(button, i)
})
