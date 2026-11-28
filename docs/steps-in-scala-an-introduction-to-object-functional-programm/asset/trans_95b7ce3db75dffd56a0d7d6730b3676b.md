
文档中的位置由“field”点表示。如果模式匹配器找到与模式匹配的单词，则我们将光标移动到该单词开始的位置。否则，我们必须通知用户没有匹配项。菜单项“查找下一项”更容易实现：

```
menu_edit.contents += new MenuItem(Action("Find Next") {
  if (m != null && m.find())
    editor.caret.dot = m.start()
  else
    m = null
})
```

如果用户在模式匹配器未初始化时选择此菜单项，则必须确保程序不会崩溃。这就是我们需要确保 m 不等于 null 的原因。通过给光标着色可以获得更好的效果：

```
editor.peer.setCaretColor(java.awt.Color.blue)
```

此外，我们可以使用高亮显示，但这需要大量的 Java 编程，因此我们跳过它。

## 练习 6.16
假设用户将输入简单单词而非正则表达式。使用方法 indexOf 实现搜索机制（参见第 2.14 节）。

我们已定义所有菜单，并已定义将保存文本的文本区域，剩下的就是将所有内容组合在一起。好消息是，对于菜单栏无需做任何特殊处理：定义后它们会自动包含在应用程序中。因此，我们需要一个仅包含文本区域的组件。但我们需要一个允许用户水平和垂直滚动的容器。ScrollPane 是一个组件，最多只能包含一个可滚动的组件（即，滚动有意义）：

```
contents = new ScrollPane { contents = editor }
```

## 练习 6.17
使用适当的对话框实现帮助菜单。

最后我们想说的是，如果我们希望文本编辑器具备“复制粘贴感知”能力，则需要在最终代码中至少包含以下命令：

```
var transferHandler = new javax.swing.TransferHandler("")
editor.peer.setDragEnabled(true)
```

## 6.8 选项卡

选项卡是一种导航小部件，在最简单的情况下，允许用户在包含 GUI 组件的页面集之间切换。使用选项卡的真正好处是用户不必打开许多不同的窗口——他们只需为每个窗口打开一个新选项卡。图 6.32 显示了一个带有选项卡的简单 GUI 应用程序。

### 6.8.1 简单选项卡

图 6.32 所示的应用程序包含五个选项卡，每个选项卡显示一张图片。每个选项卡都是 TabbedPane.Page，同时也是 TabbedPane 实例的成员。整个选项卡结构放置在 GridPanel 中：

```
contents = new GridPanel(1,1) {
  val tabs = new TabbedPane {
    import TabbedPane._
  }
  pages += new Page("River in Summer", picture3)
  ......
  contents += tabs
}
```

在此示例中，我们使用标签来显示图片。因此，每张图片只是一个标签。为了实现这一点，我们加载图片（如前所述），并将其设为“field”图标的值：

```
var picture3 = new FlowPanel {
  val pic = new Label
  pic.icon = new ImageIcon(
    resourceFromClassloader("pic3.jpg"))
  contents += pic
}
```

![](img/1d93a217ba0f7374acd433e22f6df501_276_0.png)

图 6.32 带有选项卡的简单 GUI 应用程序。

对象 TabbedPane.pages 是类似数组的结构，用于保存选项卡，并可用于追加、删除和插入选项卡。运算符 += “追加”一个选项卡；方法 InsertAt 接受两个参数——一个整数和一个选项卡——并在特定位置插入选项卡；方法 remove 接受一个整数并删除与其参数对应位置的选项卡；最后，方法 length 返回类实例中存储的选项卡数量。

### 6.8.2 用户可丢弃的选项卡

通常，任何带有选项卡的应用程序都允许用户操作选项卡。因此，构建带有可丢弃选项卡的应用程序要有用得多，类似于图 6.33 所示的应用程序。该示例是对 Oracle 网站上“Swing 教程”中所展示示例的重写。此应用程序不包含插入选项卡的功能，但正如我们将看到的，一旦定义了用户可丢弃的选项卡，添加此功能几乎微不足道。

如上文所述，可以更改选项卡面板（即，通过删除选项卡）。然而，缺少的是用于删除和/或插入选项卡的 GUI 组件。通常，提供此功能的应用程序包括用于插入选项卡的菜单项以及用于删除选项卡的选项卡标题上的按钮。为了拥有此按钮，我们需要重新设计一个新组件来替换

![](img/1d93a217ba0f7374acd433e22f6df501_277_0.png)

图 6.33 带有可自定义“提示”的选项卡应用程序。

默认标题组件。第一部分并不困难，但如果无法替换标题组件，则几乎毫无用处。幸运的是，类 javax.swing.JTabbedPane 中定义的方法 setTabComponentAt 可用于设置负责渲染特定选项卡标题的组件。图 6.34 显示了定义此类组件的类的骨架。此

```
class ButtonTabComponent(val pane: TabbedPane)
    extends FlowPanel(FlowPanel.Alignment.Left) {
  opaque = false
  val label = new Label( // title of tab
    border = EmptyBorder(0,0,0,5)
    text = pane.pages.apply(pane.pages.length-1).title
  )
  val button = new TabButton(Action(""" {
    val i = pane.peer.indexOfTabActionComponent(
      ButtonTabComponent.this.peer)
    if (i != -1) {
      pane.pages.remove(i) // remove tab
    }
  })
  contents += label
  contents += button
  border = EmptyBorder(2,0,0,0)
  class TabButton extends Button {
    def this(a: Action) = {
      this()
      action = a
    }
    .........
    override def paintComponent(g: java.awt.Graphics) {
    .........
    }
    listenTo(Mouse.moves)
    reactions += {
      case MouseEntered(c,_,_) => .........
      case MouseExited(c,_,_) => .........
    }
    listenTo(Mouse.clicks)
    reactions += {
      case MousePressed(c, _, _, _, _) => .........
    }
  }
}
```

图 6.34 定义可用于渲染选项卡标题的组件的类的骨架。

这个类非常有趣，因为它有一个非平凡的主构造函数，包含一个内部定义，并展示了如何处理鼠标事件。尽管我们已经解释了如何处理鼠标事件，但我们没有提供展示如何处理发生在特定组件上的鼠标事件的示例。

类 ButtonTabComponent 定义了一个包含两个其他组件的组件：一个标签和一个按钮。标签用于显示选项卡的标题，而按钮则供想要关闭特定选项卡的用户使用。标签从选项卡面板中最后插入的选项卡的标题获取其文本：

```
text = pane.pages.apply(pane.pages.length-1).title
```

按钮带有一个由 paintComponent 绘制的“X”标记。每次创建此类的新实例时，都会执行以下命令：

```
val mysize   = 17
preferredSize = (mysize, mysize)
tooltip    = "close this tab"
border     = "EtchedBorder"
rolloverEnabled = true
peer.setUI(new javax.swing.plaf.basic.BasicButtonUI())
peer.setContentAreaFilled(false)
peer.setFocusable(false)
```

“field”提示可以设置为显示组件的“提示”。类 javax.swing.JPanel 的方法 setUI 设置渲染组件的外观和感觉类实例。术语外观和感觉是指所有组件的独特平台无关外观和标准行为。如果类 javax.swing.AbstractButton 中定义的方法 setContentAreaFilled 的参数为 true，则将绘制组件的内容区域。否则，按钮将是透明的。类 java.awt.Component 中定义的方法 setFocusable 控制组件是否可聚焦。“field” rolloverEnabled 的值决定是否会发生滚动效果。滚动效果的一个示例是鼠标悬停时会变化的图像。在我们的情况中，滚动效果将是按钮上“X”标记的颜色变化。类的定义通过重新定义方法 paintComponent 完成：

```
override def paintComponent(g: java.awt.Graphics) {
super.paintComponent(g)
val g2 = g.asInstanceOf[java.awt.Graphics2D]
```
