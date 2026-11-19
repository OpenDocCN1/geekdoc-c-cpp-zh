

这个示例偏函数将作用于 Int，但仅当参数为 1 或 2 时才有定义。

当我们使用更多的 case 选项及其执行的模式匹配时，这会更加有用。特别是对于 GUI，能够匹配不同类型更为重要。如果 case 包含一个以小写字母开头的名称，它将使用该名称作为变量名来存储匹配的值。

```scala
{
case v => println(v) // this will happen for everything
}
```

使用你一贯用来指定函数参数类型和 case 类字段类型的冒号语法，你也可以指定 case 中的命名值必须具有特定类型。

```scala
{
case i:Int => println("Partial functions called on an Int "+i)
case d:Double => println("Partial functions called on a Double "+d)
case s:String => println("String ="+s)
}
```

这个示例偏函数仅针对 Int、Double 和 String 定义。如果传入任何其他类型，它将失败。如果使用这些类型之一调用它，它会将该值赋给名称 i、d 或 s，然后打印相应的输出。

## 11.3.2 发布者和反应器

scala.swing 库中让用户与 GUI 交互的模型基于称为 Publisher 和 Reactor 的类型。其思想是 GUI 中的组件是 Publisher。当它们上发生某事时，我们称之为 EVENT。Publisher 会发布该事件。可以在 Reactor 中设置代码来关注特定的 Publisher，然后它可以以适当的方式响应这些事件。有一种称为 Event 的类型表示 GUI 中可能发生的事情。Event 有许多不同的子类型，它们属于 scala.swing.event 包。

如上文所示，你不需要为 Buttons 做这个，因为创建 Button 时，有简单的语法来提供将要执行的代码。不过，并非所有东西都这么简单。对于许多组件，有几种不同的可能事件你可能会响应，或者在交互发生时你需要知道其他信息。

为了了解这一点，请考虑 ListView 的示例。食谱书 GUI 中放置了两个这样的组件。当用户在 ListView 中点击某个内容时，程序需要能够在其他字段中显示相应的信息。为了说明这是如何工作的，我们将从一个只包含 ListView 和 TextField 的更简单示例开始。当用户从 ListView 中选择一个项目时，文本字段应设置为点击内容的值。可以使用以下代码设置此示例。

```scala
import scala.swing._
import scala.swing.event._

val options = "A list of words".split(" ")
val list = new ListView(options)
val field = new TextField

val frame = new MainFrame {
  title = "First GUI"
  contents = new BorderPanel {
    layout += (list -> BorderPanel.Position.Center)
    layout += (field -> BorderPanel.Position.South)
  }
  size = new Dimension(500, 500)
}

frame.visible = true
```

为了使其交互，我们需要告诉 frame 监听 ListView 中的 selection Publisher，然后给它一个偏函数来处理我们感兴趣的事件。

可以通过在构建 frame 的代码块中添加以下文本来实现。

```scala
listenTo(list.selection)
reactions += {
  case e: SelectionChanged =>
    field.text = list.selection.mkString("; ")
}
```

第一行代码让 frame 监听 selection Publisher。如果你后来决定不再监听，可以在 frame 上调用 deafTo。之后，一个偏函数被添加到 frame 的 reactions 中，它有一个 case 来处理 SelectionChanged 事件。ListView 的 selection 字段中有一个名为 items 的集合，包含从 ListView 中选定的所有项目。这是一个集合，因为 ListView 允许一次选择多个项目。字段的文本被设置为所有项目，用分号分隔。

SelectionChanged 类型是 scala.swing.event 包的一部分。这个包中有大量不同的事件类型，用于 GUI 中可能发生的各种事情。列表足够长，因此不会在此列出。读者可以查看 Scala API 以了解不同事件的列表。我们将在本章中为食谱书示例介绍其中几个。

通常，你用于 reactions 的偏函数会有多个 case。这个示例只是不需要那样。

## 11.3.3 助记符

将键盘快捷键放入 GUI 中通常很有帮助，这样用户就可以执行某些命令而无需使用鼠标。这些快捷键被称为 MNEMONICS，scala.swing 中具有简单交互模式的不同组件（如 Buttons、MenuItems 和 CheckBoxes）有一个名为 mnemonic 的成员，可以将其设置为你希望人们使用的按键。以下示例演示如何向短菜单添加助记符。

```scala
menuBar = new MenuBar {
  contents += new Menu("File") {
    mnemonic = Key.F
    contents += new MenuItem(Action("Exit")(exit(0))) {
      mnemonic = Key.X
    }
  }
}
```

可以将此添加到上面创建的简单 GUI 中，以添加一个可以用 Alt-F 打开的“File”菜单，以及一个在菜单打开时按“X”即可执行的“Exit”项。

## 11.4 文件选择器

GUI 库中至少还有一个值得指出的选项，因为它被频繁使用，即文件选择器对话框。许多程序的菜单中都有“Open”和“Save”选项。选择这些选项时，程序通常会弹出一个对话框，允许用户浏览目录结构并选择文件。你可以编写自己的对话框来做到这一点，但这需要花费大量精力，而且这是如此常见的任务，以至于已被添加到库中。

FileChooser 类型用于显示文件选择对话框。你可以创建一个新的 FileChooser，带有或不带有用于起始目录的单个参数。如果省略起始目录，它将使用默认目录开始。FileChooser 中有三个以“show”开头的不同方法，可用于弹出对话框：showDialog、showOpenDialog、showSaveDialog。这三个方法都接受一个第一个参数：你希望对话框弹出其上的 Component。如果为该参数传递 null，对话框将出现在屏幕中央。showDialog 方法还接受第二个参数，即将显示在确认按钮上的 String。这些方法将返回以下值之一：FileChooser.Result.Approve、FileChooser.Result.Cancel 或 FileChooser.Result.Error。如果返回 Approve，则 FileChooser 将在 selectedFile 和 selectedFiles 成员中具有有效值。

为了帮助理解这一点，请考虑在上一节创建的菜单中添加“Open”选项的以下示例。可以通过在菜单栏块中添加以下代码将此选项添加到菜单中。

```scala
contents += new MenuItem(Action("Open")(openFile)) {
  mnemonic = Key.O
}
```

为了使其工作，我们需要一个 openFile 函数。可以按以下方式定义，并放置在 list 和 field 的声明之后、frame 的声明之前。

```scala
def openFile {
  val chooser = new FileChooser
  if (chooser.showOpenDialog(list) == FileChooser.Result.Approve) {
    list.listData = Source.fromFile(chooser.selectedFile).getLines.toList
  }
}
```

此代码创建一个 FileChooser 并显示打开对话框。如果用户选择一个文件，则使用该文件打开一个 Source，并将该 Source 中的行转换为一个 List，该 List 被设置为 ListView 的数据。

## 11.5 表格

Swing 中较复杂的 GUI 元素之一是 Table。这个名称很好地描述了该元素的功能。它呈现了一个用户可以交互的二维数据单元格网格。虽然 scala.swing.Table 类型可以轻松提供基本功能，但 java.swing.Table 类型可以做很多事情，需要你深入原始 Java 库。因此，本节专门介绍此组件。

创建 scala.swing.Table 时，有三种传递参数的选项。你可以用两个 Int 参数告诉它表格中有多少行和多少列。这将创建一个指定大小的简单表格，所有元素均为空白。你可以通过在 REPL 中输入类似以下的代码来尝试。

```scala
val frame = new Frame {
  title = "Table Test"
  contents = new Table(3, 4)
}
frame.visible = true
```

此代码将弹出一个带有 Table 的窗口，包含 3 行 4 列，所有单元格均为空白。此示例使用 Frame 而不是 MainFrame，因为它旨在在 REPL 中执行。如果使用 MainFrame，关闭窗口时，整个 REPL 将终止。

你也可以传入参数 rowData: Array[Array[Any]]，columnNames: Seq[...]。这将创建一个与 rowData 大小相同并以这些值开头的表格。请记住，从图 7.1 中，Any 是 Scala 中的一种类型，可以表示任何其他类型。你的 Table 不必包含 String 数据。它们可以更加复杂，但我们不会在这里深入探讨所有这些细节。第二个参数是一个序列，包含你希望出现在列顶部用于标记列的值。这些标签仅当表格嵌套在 ScrollPane 中时才会出现。

要测试这是如何工作的，请尝试在 REPL 中输入以下内容。

```scala
val data = Array(Array(1, 2, "hi"), Array(3, 4, "bye"))
val colHeads = Seq("Num", "Num", "Word")
val frame = new Frame {
  title = "Table Test"
  contents = new Table(data, colHeads)
}
frame.visible = true
```

这将弹出一个小窗口，包含一个有两行三列的 Table。请注意，此版本中列标题不会出现。要获取列标题，请将设置 Frame 内容的代码行更改为以下内容。

```scala
contents = new ScrollPane(new Table(data, colHeads))
```

现在当你使 Frame 可见时，你会得到一个更大的窗口，包含相同的表格，只是现在列标题可见了。

构建 Table 的第三种方式根本不传递任何参数。如果选择此选项，你需要做更多的设置工作，因此目前我们将专注于其他选项。

如果你使用上述示例在 REPL 中操作过 Table，你可能会发现可以选择单元格、使用箭头键移动，甚至

