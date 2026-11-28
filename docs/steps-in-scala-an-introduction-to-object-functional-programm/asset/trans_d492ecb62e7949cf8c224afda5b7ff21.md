

![](img/1d93a217ba0f7374acd433e22f6df501_253_0.png)

图 6.20 Options.Default、Options.OkCancel 和 Options.YesNoCancel 的效果。

Method showConfirmation 创建一个窗口。该方法接受多个参数。第二个和第三个参数分别对应将出现在窗口上的文本和将作为其标签出现的文本。第一个参数是父组件，即附加此窗口的组件。最后一个参数是一个图标，可以替换预选的图标。在此情况下，标准图标是一个带有问号的小正方形。通过第四个参数，指定窗口底部出现的一组按钮。还有三个可能的值会影响按钮集合，这些值以及结果如图 6.20 所示。

第五个参数指定应在对话框窗口中显示的图标。除了 Message.Question 之外，还有四个值，其效果如图 6.21 所示。方法 showConfirmation 可能返回的答案有 Result.Yes、Result.Ok、Result.No、Result.Cancel 和 Result.Closed。

本节开头呈现的代码在某种程度上不自然，尽管正确。首先，我们不需要单独定义按钮；其次，没有必要定义任何反应，至少在我们迄今所做的方式中没有必要。相反，我们可以将组件及其行为添加到一个特殊的哈希表中，该哈希表将此类组件映射到约束。该组件是一个按钮，使用替代构造函数创建，该构造函数期望类 Action 的一个实例。然而，在以下代码中，我们间接使用相应 Action 对象的 apply 方法。该方法接受两个参数：一个字符串，即将打印在按钮上的文本；以及一段代码块，每次按下按钮时都会执行该代码块。此外，如下所示，我们修改或添加属性到新构造的按钮。

![](img/1d93a217ba0f7374acd433e22f6df501_254_0.png)

图 6.21 Message.Error、Message.Info、Message.Plain 和 Message.Warning 的效果。

```
layout(new Button(Action("Close Window") {
  import Dialog._
  var s = showConfirmation(mypanel,
                           "Are you sure?",
                           "Close Window",
                           Options.YesNo,
                           Message.Question, null)
  if ( s == Result.Yes )
    exit(0)
}}){ font = new java.awt.Font("Verdana",
                              java.awt.Font.PLAIN, 14)) } = c
```

这里 mypanel 是新构造的 GridBagPanel 的自类型：

```
contents = new GridBagPanel { mypanel =>
```

如上所述，如果 showConfirmation 的最后一个参数为 null，则默认图标装饰窗口。但是，我们可以选择使用不同的图标。如果图标是我们计算机硬盘上的一个文件，则可以按如下方式指定图标：

```
new javax.swing.ImageIcon("question.png")
```

例如，通过将前一个示例中 null 的表达式替换掉，我们可以得到如图 6.22 所示的对话框窗口。

![](img/1d93a217ba0f7374acd433e22f6df501_255_0.png)

图 6.22 带有替代装饰图标的对话框窗口。

![](img/1d93a217ba0f7374acd433e22f6df501_255_1.png)

图 6.23 带有自定义按钮文本的对话框窗口。

如果图标文件位于连接到互联网的远程计算机上，则可以通过让系统解析 URL 并获取文件来使用此图像。以下表达式展示了如何实现：

```
new javax.swing.ImageIcon(
    new java.net.URL(
        "http://ocean1.ee.duth.gr/~apostolo/question.png")))
```

在许多情况下，有必要能够自定义按钮上显示的内容。例如，在为希腊用户构建 GUI 应用程序时，按钮应如图 6.23 所示的对话框窗口那样显示。可以使用方法 showOptions 来创建此类自定义按钮：

```
var options = Array("Ναι", "Όχι")
var s = showOptions(mypanel, "Είστε σίγουρος;",
    "Κλείσιμο Παραθύρου", Options.YesNo,
    Message.Question,
    new javax.swing.ImageIcon("question.png"),
    options, 1)
```

应出现在按钮上的文本存储在一个数组中，该数组作为参数传递给方法 showOptions。事实上，此数组作为方法的第七个参数传递，而最后一个参数的值对应将被高亮显示的按钮（第一个按钮对应数字零，依此类推）。

![](img/1d93a217ba0f7374acd433e22f6df501_256_0.png)

图 6.24 信息性对话框弹出窗口。

![](img/1d93a217ba0f7374acd433e22f6df501_256_1.png)

图 6.25 可获取用户输入的对话框。

当我们只想显示一条消息时，应使用方法 showMessage。如果在 GUI 应用程序中将上述代码替换为以下代码 showMessage(mypanel, "System will shutdown immediately", "System Shutdown", Message.Info, null)，那么当我们按下按钮时，将弹出一个如图 6.24 所示的对话框窗口。

在某些情况下，能够从用户那里获取输入很有用。例如，如果有人编写一个网络诊断工具，需要询问用户输入其网络连接，则可以使用方法 showInput 来获取用户输入。以下代码可用于创建如图 6.25 所示的对话框窗口：

```
val entries = Array("Analog", "ISDN",
    "B-ISDN", "ADSL",
    "SDSL", "VDSL",
    "Cable", "Wireless",
    "T-1 Lines", "T-3 Lines",
    "Satellite")
var s = showInput(mypanel, "Type of Internet Connection",
    "Internet Connection", Message.Question,
    new javax.swing.ImageIcon("question.png"),
    entries, "ADSL")
s match {
  case Some(x) =>
    println("You have a "+x+" Internet connection.")
  case None =>
    println("You have no Internet connection.")
}
```

如果选择了一个值，方法 showInput 返回 Some(v) 值；如果按下 Cancel，则返回 None。条目作为下拉菜单出现，用户可以从中选择一个值。当按下 OK 时，返回该值。方法的最后一个参数是默认值。

在罕见的情况下，可能需要让用户键入响应，而不是从一组可能的答案中选择一个。在这种情况下，只需将第六个参数替换为 null，这样当对话框窗口弹出时，用户可以输入首选值。

## 6.7 菜单

通常，菜单是显示在窗口上的一组选项（例如，作为下拉窗口），用户可以从中做出选择。有几种形式的菜单，在本节中我们将介绍所有不同形式的菜单。

### 6.7.1 单选按钮

单选按钮是一种 GUI 组件，允许用户从预定义的一组选项中只选择一个。假设我们想要创建一组单选按钮。那么，应使用以下代码片段来创建一组单选按钮：

```
val T = new ButtonGroup
val a1 = new RadioButton("a1")
val a2 = new RadioButton("a2")
    ...
val aN = new RadioButton("aN")
val R = List(a1,a2,...,aN)
T.buttons ++= R
T.select(a1)
val L = new BoxPanel(Orientation.Vertical) {
    contents ++= R
}
add(L,c) // or anything else that is suitable
```

这里 BoxPanel 是一个面板，它将内容逐个布局，可以是水平或垂直。在上面的示例代码中，方向是垂直；对于水平方向，必须使用 Orientation.Horizontal。接下来我们需要知道的是如何响应单选按钮组中的用户选择。

![](img/1d93a217ba0f7374acd433e22f6df501_258_0.png)

图 6.26 带有单选按钮组的简单 GUI 应用程序

假设用户在选择单选按钮后必须按下一个普通按钮。那么，以下代码展示了如何精确地编程响应用户选择：

```
layout(new Button(Action("Choose one") {
T.selected.get match {
case 'a1' => ... // action(s) for button a1
. . . . . . . . . . . . . . . . . . . .
case 'aN' => . . . //action(s) for button aN
}
})) = c
```

这里的模式是稳定标识符，即通常是 _路径_（即以标识符结尾的命名类型部分，如 `C.this` 或 `C.super.x`）的模式。应小心确保所有 `a1`,...`aN` 都符合模式的预期类型。作为练习，让我们构建一个带有单选按钮组的简单 GUI 应用程序，如图 6.26 所示。用户做出选择并按下“选择一个团队”按钮后，问题将打印在此按钮正下方。以下代码展示了如何定义按钮：

```
contents = new GridBagPanel {
var c = new Constraints
c.gridwidth = java.awt.GridBagConstraints.REMAINDER
add(label, c)
val myfont = new java.awt.Font("Verdana",
java.awt.Font.PLAIN, 18)
val teams = new ButtonGroup
```

