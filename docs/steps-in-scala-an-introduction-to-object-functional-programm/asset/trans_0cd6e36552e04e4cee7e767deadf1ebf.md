

```
val answer_buttons = new BoxPanel(Orientation.Horizontal) {
 contents.append(true_button, Swing.BStrut(20), false_button)
}
```

## 练习 6.11 所有组件和子面板都排列在 GridBagPanel 中。编写代码将所有这些组件排列在面板中。

我们需要处理的最后一件事是当用户按下任一按钮时应该发生什么。在接下来的代码中，我们使用了一种不同的编码技术，以表明应该进行实验，而不必死记硬背本章中介绍的所有编程惯用法，除非，当然，这绝对必要：

```
listenTo(true_button, false_button)
reactions += {
 case ButtonClicked(b) =>
 if ( b.eq(true_button) ) {
 if ( quiz(country) == capital )
 answer_label.text = "Correct answer!"
 else
 answer_label.text = "Wrong answer!"
 }
 else if ( b.eq(false_button) ) {
 if ( quiz(country) == capital )
 answer_label.text = "Wrong answer!"
 else
 answer_label.text = "Correct answer!"
 }
} // of new FlowPanel
```

## 练习 6.12 添加一个标签，显示玩家给出了多少个正确答案和多少个错误答案。

特别是对于组合框，可以使用图像而不是字符串。图 6.29 所示的简单 GUI 应用程序演示了在组合框中使用图像。由于创建此类组合框并不直接，我们将详细说明为创建类似组合框应采取的措施。

首先，我们必须指定如何加载图像。如以下代码片段所示，我们使用 ImageIcon 的实例来创建图标，并使用在 SimpleGUIApplication 中定义的方法 resourceFromClassloader 来检索存储在图像文件中的图形数据。该方法将字符串转换为 java.net.URL 的实例，ImageIcon 可以使用该实例。如果出于某种不可预见的原因，包含图像的文件不在预期的

![](img/1d93a217ba0f7374acd433e22f6df501_266_0.png)

图 6.29 使用带图像的组合框的简单 GUI 应用程序。

位置，我们需要包含一个回退机制以防止程序崩溃。这正是组合框的构建成为 try 表达式一部分的原因：

```
import javax.swing.{Icon, ImageIcon}
...
val icon_menu = new FlowPanel {
  val icons = try {
    List(new ImageIcon(
      ResourceFromClassLoader(
        "images/apples.jpg")),
    ...
  } catch {
    case _ =>
      println("Couldn't load images for combo box")
      List(Swing.EmptyIcon)
  }
}
```

对象 Swing.EmptyIcon 表示无图像，即没有内容和尺寸的图像。但是，为了绝对确定我们的应用程序不必使用回退机制，我们可以像下面所示一样将图像包含在最终的 .jar 文件中：

```
$ scalac comboIcons.scala
$ jar cvf comboIcons.jar *.class images
```

以下代码使用图标初始化组合框：

```
val iconBox = new ComboBox(icons) {
  renderer =
    new ListView.AbstractRenderer[Icon, Label](new Label) {
    def configure(list: ListView[_], isSelected: Boolean,
        hasFocus: Boolean, icon: Icon,
        index: Int) {
        component.icon = icon
        list.selectionBackground = java.awt.Color.green
        component.xAlignment = Alignment.Center
        if ( isSelected )
            component.border =
                Swing.LineBorder(list.selectionBackground, 3)
        else
            component.border = Swing.EmptyBorder(3)
    }
}
```

如预期，当用户单击组合框上显示的图像时，会出现一个下拉菜单。当用户将鼠标移到菜单上时，图像会被高亮显示。ComboBox 的“字段”渲染器是 ListView 类型的 Renderer，后者是 ListView.AbstractRenderer 的超类。这个“字段”用于设置此组合框项的渲染器。我们使用的渲染器提供一个负责项渲染的组件，并假设合理的默认设置。方法 configure 可用于指定鼠标悬停时图像应如何显示。“字段” selectionBackground 用于存储显示图像的下拉菜单的背景颜色。同样，selectionForeground 用于存储同一下拉菜单的前景颜色。方法 Swing.LineBorder 以特定颜色绘制一条线作为边框，该颜色可以是用户指定的或系统指定的（即，有两个构造函数）。请注意，对于 Swing.EmptyBorder 有

```
EmptyBorder(w) ≡ EmptyBorder(w, w, w, w).
```

接下来要做的是将组合框添加到应用程序的面板中，并指定当用户从组合框中选择时应该发生什么。应该牢记，这与组合框的外观无关：

```
contents += iconBox
reactions += {
    case SelectionChanged('iconBox') =>
    likes.text = "So you like " +
    fruits(iconBox.selection.index) + "!"
}
listenTo(iconBox.selection)
}
```

标签 likes 用于显示消息“ So you like....”。将定义标签的代码集成到 GUI 应用程序中很容易，读者应该不会有问题。

组合框不是唯一带图标的组件，也可以创建带图标的标签。例如，以下定义创建一个带图像而不是文本的标签：

```
val L = new Label("",
   new ImageIcon(
   resourceFromClassloader("I.jpg")),
   Alignment.Center)
```

尽管当前版本的 Scala 不支持创建带图标的按钮，但定义一个创建带图像按钮的新类仍然非常容易。定义此类类的最简单方法是创建 Button 类的子类。以下定义展示了如何做到这一点：

```
class ImageButton(icon: javax.swing.Icon ) extends Button {
   override lazy val peer: javax.swing.JButton =
   new javax.swing.JButton(icon) with SuperMixin
}
```

请记住，所有 GUI 相关类实际上都是 Java JFC/Swing 类的包装器，因此，特质 SuperMixin 用于将某些调用从 peer 重定向到包装器并返回。

如果我们用以下代码替换图 6.1 中显示的创建按钮的代码

```
val close_button =
   new ImageButton(new ImageIcon(
   resourceFromClassLoader("close_button2.jpg")))
```

那么结果将看起来像图 6.30 所示的窗口。

![](img/1d93a217ba0f7374acd433e22f6df501_268_0.png)

图 6.30 一个带有图像而非文本按钮的简单 GUI 应用程序。

## 练习 6.13 类 javax.swing.JButton 可以按此顺序接受一个字符串和一个图标，以创建带图标和伴随文本的按钮。定义一个 Scala 类来创建此类按钮并测试其可用性。

## 6.7.4 构建带菜单栏和菜单的文本编辑器

任何非平凡的 GUI 应用程序都有一个菜单栏，即提供多个菜单的栏。通常，每个菜单都是一个下拉窗口，为用户提供若干（不同）选择。类 Frame 定义了“字段” menuBar，应使用它来定义菜单栏。通常，可以在方法 top 内像下面这样定义菜单栏：

```
menuBar = new MenuBar
```

菜单栏由单个菜单组成，每个单独菜单由菜单项组成。接下来的几个命令展示了如何定义新菜单以及如何添加菜单项：

```
val aMenu = new Menu("Sample Menu")
aMenu.contents += new MenuItem("Entry A")
aMenu.contents += new Separator
aMenu.contents += new MenuItem("Entry B")
```

如预期，字符串参数是每个菜单和菜单项的相应标题。类 Separator 创建一条分隔菜单项的水平线。在最一般的情况下，构造函数接受方向值，而默认值为 Orientation.Horizontal。一个简单的编辑器（参见图 6.31）是

![](img/1d93a217ba0f7374acd433e22f6df501_269_0.png)

图 6.31 Scala 中的一个简单编辑器。

