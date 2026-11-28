

作为演示菜单使用的理想示例，因此，我们将解释如何构建此类应用程序。

首先需要处理的是定义用于编辑和显示文本的组件。为此，最佳选择是 TextArea：

```scala
val editor = new TextArea {
  font = new java.awt.Font("UM Typewriter",
    java.awt.Font.PLAIN, 12)

  columns = 40
  rows = 20
  editable = true
  text = ""
}
```

使用编辑器时，需要能够打开文件、修改其内容，然后保存所做的更改。文件选择器提供了导航文件系统的功能，并可以从列表中选择文件或目录，或输入文件或目录的名称。以下是如何定义文件选择器：

```scala
val file_IO = new FileChooser(new java.io.File(".")) {
  fileSelectionMode = FileChooser.SelectionMode.FilesOnly
}
```

构造函数的参数是文件系统导航开始的默认目录。显而易见，用户只能选择文件而不能选择目录。其他可能的值是 FileChooser.SelectionMode.DirectoriesOnly 和 FileChooser.SelectionMode.FilesAndDirectories。我们可以使用文件选择器来实现文件菜单中 Open 菜单项的预期功能：

```scala
menu_file.contents += new MenuItem(Action("Open") {
  import io._
  if (file_IO.showOpenDialog(menuBar) ==
    FileChooser.Result.Approve) {
    currentFile = file_IO.selectedFile
    editor.text = new String
    for (line <- Source.fromFile(currentFile).getLines)
      editor.append(line)
    backup = editor.text
  }
})
```

首先，我们使用类 Action 来编程菜单项的行为。接下来，我们使用 FileChooser.showOpenDialog 对话框允许用户选择要打开的文件。响应 FileChooser.Result.Approve 表示用户已成功选择文件。响应 FileChooser.Result.Cancel 和 FileChooser.Result.Error 分别用于检查用户是否未选择文件（例如，按下了取消按钮）或是否发生了错误。方法 selectedFile 返回用户选择的 File。类 Source 提供输入文件的可迭代表示，这就是为什么我们能够在 for 推导中使用文件的原因。方法 getLines 返回字符串迭代器，即允许遍历一系列元素的结构，在我们的例子中，这些元素是输入文件的行（包括行结束字符）。方法 Source.fromFile 从（包括）File 等创建迭代器。成员 backup 是用户定义的，用于检查自上次保存操作以来内容是否已被修改。

编程 Save 菜单项的行为更为复杂。我们需要区分两种不同的情况：一种是文本区域的内容之前未保存过（即，用户已输入内容），另一种是用户打开文件以进行修改。第一种情况可以通过以下代码片段处理：

```scala
menu_file.contents += new MenuItem(Action("Save") {
  if (currentFile == null) {
    if (file_IO.showSaveDialog(menuBar) ==
      FileChooser.Result.Approve) {
      currentFile = file_IO.selectedFile
      var out =
        new java.io.OutputStreamWriter(
          new java.io.BufferedOutputStream(
            new java.io.FileOutputStream(currentFile)))
      backup = editor.text
      out.write(backup); out.flush(); out.close()
    }
  }
})
```

用户定义的成员 currentFile 保存一个 File 实例，对应已打开的文件或程序刚刚保存数据的文件。如果 currentFile 为 null，则用户必须选择将存储数据的输出文件。这是通过 FileChooser.showSaveDialog 完成的，其参数是调用该方法的组件的父组件。

### 练习 6.14

如果用户选择一个现有文件，代码会在不询问的情况下覆盖现有文件！纠正代码的这一缺陷。（提示：使用类 File 的 exists() 方法，该方法检查由类实例表示的文件是否存在。）

如果 currentFile 不为 null，则程序将数据保存到该成员存储的文件中：

```scala
else {
    var out =
        new java.io.OutputStreamWriter(
            new java.io.BufferedOutputStream(
                new java.io.FileOutputStream(currentFile)))
    backup = editor.text
    out.write(backup); out.flush(); out.close()
}
```

当用户选择 New 时，程序必须处理文本区域的当前内容（如果有）：

```scala
menu_file.contents += new MenuItem(Action("New") {
    check_on_exit(1)
})
```

用户定义的方法 check_on_exit 检查存储在文本区域中的文本是否已保存到文件中。如果不是这样，则会弹出一个对话框窗口，询问用户是否要保存文件。根据用户的响应，程序保存内容、丢弃内容，或仿佛什么都没发生一样继续。此功能的实现如下：

```scala
def check_on_exit(oper : Int) = {
    if (backup != editor.text) {
        import Dialog._
        var s = showConfirmation(menuBar,
            "File is not saved,\n would you like to save it?",
            "Save File", Options.YesNoCancel,
            Message.Question, null)
        if (s == Result.Yes) {
            if (file_IO.showSaveDialog(menuBar) ==
                FileChooser.Result.Approve) {
                currentFile = file_IO.selectedFile
                var out =
                    new java.io.OutputStreamWriter(
                        new java.io.BufferedOutputStream(
                            new java.io.FileOutputStream(currentFile)))
                backup = editor.text
                out.write(backup); out.flush(); out.close()
            }
            cleanUp(oper) // remember: oper is the only argument of this method
        } else if (s == Result.No)
            cleanUp(oper)
    }
}
```

方法 cleanUp 的定义如下：

```scala
def cleanUp(oper: Int) = {
    currentFile = null
    if (oper == 0)
        exit(0)
    else {
        editor.text = ""
        backup = ""
    }
}
```

现在我们可以轻松实现 Exit 菜单项：

```scala
menu_file.contents += new MenuItem(Action("Exit") {
    check_on_exit(0)
})
```

### 练习 6.15

实现 Close 菜单项的功能。

打印文本区域的内容非常简单：

```scala
menu_file.contents += new MenuItem(Action("Print") {
    editor.peer.print()
})
```

实现 Edit 菜单（包括 Find 和 Find Next 菜单项）更为复杂但并不困难。当然，必须牢记我们正在构建一个简单的编辑器，而不是功能齐全的编辑工具。为了使搜索足够通用，我们选择使用正则表达式。由于 Find Next 的功能取决于 Find 的结果，我们定义了以下两个字段，以便实现这两个菜单项行为的代码可以访问：

```scala
var p : java.util.regex.Pattern = null
var m : java.util.regex.Matcher = null
```

允许用户输入要搜索的单词（模式）的最简单方法是使用一个条目列表为空且没有初始选择的 showInput 对话框：

```scala
menu_edit.contents += new MenuItem(Action("Find") {
    val s = showInput(menuBar,
        "Search text for:",
        "Search text for a word",
        Message.Plain, Swing.EmptyIcon,
        Nil, "")
```

if ((s.isDefined) && (s.get.length > 0)) {

如果 s 不等于 None，方法 isDefined 返回 true。在我们想要检查选项值是否为 None 的情况下，应使用 isEmpty。方法 get 返回特定选项的值。由于我们确定 s 不为 None，因此没有理由使用模式匹配来获取其值。但是，如果我们不确定选项值是否为 None，并且坚持不使用模式匹配，则最好使用 getOrElse。如果选项值非空，此方法返回该值，否则返回其求值后的参数。既然我们确定用户已输入“单词”，我们就准备模式匹配器以开始搜索存储在文本区域中的文本：

```scala
search_text = s.get
p = Pattern.compile(search_text)
m = p.matcher(editor.text)
if (m.find()) {
    editor.caret.dot = m.start()
} else showMessage(menuBar, "Pattern not found!",
    "String not found",Message.Info, null)
}
```

对象 caret 是围绕实现文档视图中位置（大致是用户可见的文档部分）的想法的 Java 类的包装器，可以在其中插入内容。通常，我们可以说 caret 是光标及其

