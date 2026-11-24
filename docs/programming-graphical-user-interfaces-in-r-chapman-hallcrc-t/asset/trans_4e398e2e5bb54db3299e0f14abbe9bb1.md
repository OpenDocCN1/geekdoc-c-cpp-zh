

![](img/b954c997605e3b9e63bd4fa3699aae4a_274_0.png)

![](img/b954c997605e3b9e63bd4fa3699aae4a_274_1.png)

![](img/b954c997605e3b9e63bd4fa3699aae4a_274_2.png)

图 14.2: Qt 为输入对话框提供了三个静态构造函数，使从用户那里收集整数、选择或文本变得简单直接。

```
dialog$setDefaultButton(Qt$QMessageBox$Cancel)
##
if(dialog$exec() == Qt$QMessageBox$Ok())
print("Ok")
```

## 输入对话框

QInputDialog 类提供了一种从用户那里收集信息的便捷方式，在一定意义上是 QMessageBox 的逆操作。可能的输入模式包括从列表中选择值或输入文本或数字。默认情况下，输入对话框由一个输入控件、一个图标和两个按钮组成：“确定”和“取消”（图 14.2）。

与 QMessageBox 类似，我们可以通过调用静态便捷方法或构造实例并在显示前对其进行配置来显示 QInputDialog。我们演示前一种方法，用于请求文本输入的对话框：

```
text <- Qt$QInputDialog$getText(parent = NULL,
    title = "Gather text",
    label = "Enter some text")
```

返回值是输入的字符串，如果用户取消了对话框，则为 NULL。其他参数允许我们指定初始文本并覆盖输入模式，例如，用于密码样式的输入。

我们也可以显示一个用于整数输入的对话框。这里，我们要求用户输入 1 到 10 之间的偶数整数：

```
even_integer <- Qt$QInputDialog$getInt(parent = NULL,
    title = "Gather integer",
    label = "Enter an integer from 1 to 10",
    value = 0, min = 2, max = 10, step = 2)
```

数字使用带边界的旋转框选择。要请求实数值，请改用 Qt$QInputDialog$getDouble。

最后一种输入类型是从选项列表中选择一个选项：

![](img/b954c997605e3b9e63bd4fa3699aae4a_275_0.png)

图 14.3: 对话框按钮框及其在 Mac OS X 和 Linux 下的实现。

```
item <- Qt$QInputDialog$getItem(parent = NULL,
                      title = "Select item",
                      label = "Select a letter",
                      items = LETTERS, current = 17)
```

对话框包含一个填充了大写字母的组合框。初始选择是基于 0 的索引 17，即字母 "R"。将返回所选字符串。
QInputDialog 有许多选项无法通过静态便捷方法之一指定。这些选项标志列在 QInputDialog$QInputDialogOption 枚举中，包括隐藏“确定”和“取消”按钮以及使用列表小部件而不是组合框来选择项目。如果需要此类控制，我们必须显式构造一个对话框实例，对其进行配置，执行它，并检索所选项目。

```
dialog <- Qt$QInputDialog()
dialog$setWindowTitle("Select item")
dialog$setLabelText("Select a letter")
dialog$setComboBoxItems(LETTERS)
dialog$setTextValue(LETTERS[18])
dialog$setOptions(Qt$QInputDialog$UseListViewForComboBoxItems)
```

```
if (dialog$exec())
  print(dialog$textValue())
```

```
[1] "Q"
```

## 按钮框

在讨论自定义对话框之前，我们首先介绍 QDialogButtonBox 实用程序，以一种一致且跨平台的方式排列对话框按钮。对话框通常具有因桌面环境而异的标准按钮位置。QDialogButtonBox 是一个按钮容器，它根据平台约定排列其子项。我们将一些标准按钮放入按钮框中：

```
btn_box <- Qt$QDialogButtonBox(Qt$QDialogButtonBox$Ok |
Qt$QDialogButtonBox$Cancel |
Qt$QDialogButtonBox$Help)
```

图 14.3 显示了按钮在两种不同操作系统上的显示方式。要指示所需的按钮，我们传递 QDialogButtonBox$StandardButton 枚举中的标志组合。每个标准按钮代码都隐含一个默认标签和角色，取自 QDialogButtonBox$ButtonRole 枚举。在上面的示例中，我们添加了一个标准 Ok 按钮，标签为“OK”（取决于语言），角色为 AcceptRole。Cancel 按钮具有适当的标签和 CancelRole 作为其角色。图标也会显示，具体取决于平台和主题。使用标准按钮的好处包括便利性、标准化、平台一致性和标签的自动翻译。

要响应用户输入，我们可以直接连接到给定按钮上的 clicked 信号。然而，连接到高级按钮框信号之一通常更方便，这些信号包括：accepted，当单击具有 AcceptRole 或 YesRole 的按钮时发出；rejected，当单击具有 RejectRole 或 NoRole 的按钮时发出；helpRequested；或者 clicked，当单击任何按钮时发出。对于最后一个信号，回调会传递按钮对象。

```
qconnect(btn_box, "accepted", function() message("accepted"))
qconnect(btn_box, "rejected", function() message("rejected"))
qconnect(btn_box, "helpRequested", function() message("help"))
qconnect(btn_box, "clicked",
function(button) message(button$text))
```

第一个添加了 AcceptRole 角色的按钮被设为默认按钮。要覆盖此设置，需要使用 addButton 添加默认按钮，并在返回的按钮对象上设置 default 属性。

## 自定义对话框

Qt 中的每个对话框都继承自 QDialog，我们可以利用它来构建自己的自定义对话框。一种方法是构造 QDialog 的实例并将任意小部件添加到其布局中。但是，我们建议另一种方法：扩展 QDialog 或其派生类之一，并在子类中实现自定义功能。这更正式地封装了自定义对话框的状态和行为。我们通过构造一个请求用户输入日期的对话框来演示子类方法。我们首先定义我们的类及其构造函数：

```
qsetClass("DateDialog", Qt$QDialog,
function(parent = NULL) {
super(parent=parent)
setWindowTitle("Choose a date")
```

![](img/b954c997605e3b9e63bd4fa3699aae4a_277_0.png)

图 14.4: 一个自定义对话框，嵌入了带有 QDialog 实例的日期选择小部件。

```
this$calendar <- Qt$QCalendarWidget()
#
btn_box <-
Qt$QDialogButtonBox(Qt$QMessageBox$Cancel |
Qt$QMessageBox$Ok)
qconnect(btn_box, "accepted",
function() {
this$setResult(Qt$QMessageBox$Ok)
})
qconnect(btn_box, "rejected",
function() this$close())
#
layout <- Qt$QVBoxLayout()
supply(list(calendar, btn_box), layout$addWidget)
setLayout(layout)
)
```

我们的对话框由一个日历组成，由 QCalendarWidget 实现，以及一组由 QDialogButtonBox 组织的响应按钮。日历作为实例上的字段存储，以便在请求时检索所选日期。

我们定义一个获取当前选定日期的方法：

```
qsetMethod("selectedDate", DateDialog,
function(x) calendar$selectedDate$toString())
```

DateDialog 可以像任何其他 QDialog 一样执行：

```
date_dialog <- DateDialog()
if (date_dialog$exec())
message(date_dialog$selectedDate())
```

## 向导

QWizard 实现了一个向导——一个多页对话框，引导用户完成顺序的、可能是分支的过程。向导由页面组成，每个页面都有一个一致的界面，通常包括用于在页面之间前后移动的按钮。QWizard 的外观和感觉与平台约定一致。

我们创建一个向导对象并设置其标题：

```
wizard <- Qt$QWizard()
wizard$setWindowTitle("A wizard")
```

每个页面由 QWizardPage 表示。我们创建一个用于请求用户年龄的页面，并将页面添加到向导中：

```
get_age_page <- Qt$QWizardPage(wizard)
get_age_page$setTitle("What is your age?")
layout <- Qt$QFormLayout()
get_age_page$setLayout(layout)
layout$addRow("Age", age <- Qt$QLineEdit()))
wizard$addPage("get_age_page")
```

添加了两个更多页面：

```
get_toys_page <- Qt$QWizardPage(wizard)
get_toys_page$setTitle("What toys do you like?")
layout <- Qt$QFormLayout()
get_toys_page$setLayout(layout)
layout$addRow("Toys", toys <- Qt$QLineEdit()))
wizard$addPage("get_toys_page")
```

```
get_games_page <- Qt$QWizardPage(wizard)
get_games_page$setTitle("What games do you like?")
layout <- Qt$QFormLayout()
get_games_page$setLayout(layout)
layout$addRow("Games", games <- Qt$QLineEdit()))
wizard$addPage("get_games_page")
```

最后，我们通过调用其 exec 方法运行向导：

```
response <- wizard$exec()
if (response)
message(toys$text)
```

## 文件和目录选择对话框

QFileDialog 默认允许用户使用平台原生文件对话框选择文件和目录。与其他对话框一样，有静态方法可用于创建带有标准选项的对话框。这些是 "getOpenFileName",

