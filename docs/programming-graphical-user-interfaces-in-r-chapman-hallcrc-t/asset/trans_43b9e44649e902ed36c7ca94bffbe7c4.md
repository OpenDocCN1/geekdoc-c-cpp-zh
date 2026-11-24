

## 14.8 单行文本

如前示例所示，用于输入或显示单行文本的小部件由 QLineEdit 类提供：

```
edit <- Qt$QLineEdit("Initial contents")
```

text 属性保存当前值：

```
edit$text
```

```
[1] "Initial contents"
```

这里我们选择文本，以便在用户开始输入时覆盖初始内容：

```
edit$setSelection(start = 0, length = nchar(edit$text))
```

```
edit$selectedText
```

```
[1] "Initial contents"
```

如果 dragEnabled 为 TRUE，则选定的文本可以拖放到相应的目标上。

默认情况下，行编辑器显示输入的字符。echoMode 属性指定了其他可用的回显模式。例如，QLineEdit$Password 模式将表现为密码输入，仅回显星号。

在 Qt 4.7 及更高版本中，我们可以指定占位符文本，当输入框为空且未聚焦时，该文本会填充在其中。通常，此文本向用户指示输入框的预期内容：

```
edit$text <- ""
edit$setPlaceholderText("Enter some text here")
```

当用户提交编辑（通常通过按回车键）且输入已验证时，会发出 editingFinished 信号：

```
qconnect(edit, "editingFinished", function() {
  message("Entered text: ", edit$text, "")
})
```

要响应任何编辑而无需等待其提交，需要连接到 textEdited 信号。新输入的文本将传递给回调函数。

selectionChanged 信号报告选择变化。

### 完成

使用 QCompleter 框架，当文本输入到 QLineEdit 中时，可以显示可能单词的列表以供补全。

### 示例 14.2：实现 Qt 类和方法的补全

本示例展示了补全如何帮助探索 Qt 库的类和命名空间。表单布局排列了两个行编辑小部件——一个用于收集类名，另一个用于方法和属性名称。请参见图 14.8，查看此小部件示例嵌入到网页中的情况。

```
class_browser <- Qt$QWidget()
layout <- Qt$QFormLayout()
class_browser$setLayout(layout)
layout$addRow("Class name", class_edit <- Qt$QLineEdit())
layout$addRow("Method name", method_edit <- Qt$QLineEdit())
```

接下来，我们为类条目构建补全器，列出 "Qt" 环境的组件，并附带 1s：

```
class_completer <- Qt$QCompleter(ls(Qt))
class_edit$setCompleter(class_completer)
```

方法的补全取决于类。因此，我们在类名编辑完成后更新补全：

```
qconnect(class_edit, "editingFinished", function() {
  class_name <- class_edit$text()
  if(class_name == "") return()
  class_object <- get(class_name, envir = Qt)
  if(!is.null(class_object)) {
    method_completer <- Qt$QCompleter(ls(class_object()))
    method_edit$setCompleter(method_completer)
  }
})
```

### 掩码和验证

QLineEdit 提供了多种限制和验证用户输入的方法。maxLength 属性限制允许字符的数量。除此之外，还有两种验证输入的机制：掩码和 QValidator。输入掩码便于将输入限制为简单模式。例如，我们可以强制输入符合美国社会安全号码的模式：

```
edit$InputMask <- "999-99-9999"
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_291_0.png)

图 14.7：用于收集 read.csv 调用参数的对话框。

有关输入掩码格式的完整说明，请参阅 QLineEdit 的 API 文档。

如示例 12.2 所示，QValidator 是一种更通用的验证机制，其中小部件中的值在提交前由验证器进行检查。

### 示例 14.3：用于调用 read.csv 的对话框

在以下示例中，我们说明了本章讨论的一些小部件和对话框，该示例收集通过 read.csv 将文件导入 R 所需的参数。图 14.7 显示了完成的 GUI。我们使用表单布局来组织控件，但首先需要定义它们。

我们使用下面的命名列表来存储控件：

```
controls <- list()
controls$file <- Qt$QPushButton("click to select...")
##
controls$header <- Qt$QCheckBox()
controls$header$setChecked(TRUE)    # no name
##
controls$sep <- Qt$QComboBox()
controls$sep$addItems(sprintf("%s", c("'", '"', ";", ",", "\\t")))
controls$sep$setEditable(TRUE)
##
controls$quote <- Qt$QLineEdit(""")
##
controls$fill <- Qt$QCheckBox()
controls$fill$setChecked(TRUE)
```

列表的名称将成为相应控件关联的标签。文件选择了一个按钮，我们稍后将使用它打开文件选择对话框。否则，控件与 read.csv 的参数之间有相当明显的映射。

为了说明单选按钮，我们使用一组单选按钮来选择注释字符参数。这里我们将容器存储在列表中，并创建一个单独的（全局）变量来保存单选按钮小部件本身。

```
controls$comment.char <- Qt$QGroupBox() # container
comment.char <- lapply(sprintf("%s", c("", "#", "%")),
Qt$QRadioButton, controls$comment.char)
comment.char[[1]]$setChecked(TRUE)
## manage
comment.char.bg <- Qt$QButtonGroup()
apply(comment.char, comment.char.bg$addButton)
## layout
layout <- Qt$QVBoxLayout()
controls$comment.char$setLayout(layout)
apply(comment.char, layout$addWidget)
```

变量名使用一个简单的行编辑小部件，我们向其中添加了一个说明性占位符。我们还使用当前全局工作区变量名填充其自动补全数据库。

```
controls$name <- Qt$QLineEdit("")
controls$name$setPlaceholderText("Variable name to store data")
completer <- Qt$QCompleter(ls(.GlobalEnv))
controls$name$setCompleter(completer)
```

表单布局很快就能完成，因为我们可以遍历列表组件：

```
form_layout <- Qt$QFormLayout()
maply(form_layout$addRow, names(controls), controls)
```

对话框按钮框确保与操作系统惯例保持一致。

```
button_box <-
Qt$QDialogButtonBox(Qt$QMessageBox$Cancel |
Qt$QMessageBox$Ok)
```

我们使用一个简单的小部件来布局表单和按钮。

```
window <- Qt$QWidget()
window$windowTitle <- "Read csv file"
window$setLayout(window_layout <- Qt$QVBoxLayout())
window_layout$addWidget(form_layout)
window_layout$addWidget(button_box)
```

此时，小部件已设置并布局完成。我们转向添加交互性的任务。首先，单击文件按钮时，应打开文件选择对话框。如果文件加载成功，我们会更改按钮上的标签以指示选择，并使用全局 `filename` 来存储值。

```
filename <- NULL
qconnect(controls$file, "clicked", function() {
    name_filter <- "CSV file (*.csv);; All files (*.*)"
    filename <<- Qt$QFileDialog$getOpenFileName(window,
        "Select a CSV file...", getwd(), name_filter)
    if(!is.null(filename)) {
        SetVariableText(val, filename)
        controls$file$setText(basename(filename))
    }
})
```

我们连接到对话框按钮框上的信号。rejected 回调仅隐藏对话框。accepted 回调更复杂。在检查已选择文件和变量名后，我们通过各种方式从对话框收集值。这些值存储在下面的列表 `args` 中。最后，收集参数后，我们执行对 `read.csv` 的调用。

```
qconnect(button_box, "rejected", function() window$hide())
qconnect(button_box, "accepted", function() {
    if(!is.null(filename) && nchar(controls$name$text) > 0) {
        args <- list(file=filename,
            header=controls$header$checked,
            sep=controls$sep$currentText,
            quote=controls$quote$text,
            fill=controls$fill$checked
        )
        args$comment.char <- comment.char.bg$checkedButton()$text
        val <- do.call("read.csv", args)
        assign(controls$name$text, val, .GlobalEnv)
        window$hide()
    } else {
        Qt$QMessageBox$warning(parent = window,
            title = "Warning!",
            text = "You need to select a file and variable name")
    }
})
```

